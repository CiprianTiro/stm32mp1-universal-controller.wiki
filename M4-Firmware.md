# M4 Firmware: Zephyr, `remoteproc`, and Threading

How the Cortex-M4 side actually works, how the A7 controls and now talks to
it, and what Zephyr's concurrency model gives you on that core. Companion to
[[A7-Software-Architecture]] (the A7 process split this is the counterpart
to) and [[Debugging-Backend-Daemon]] (the equivalent doc for the Rust side).
Covers [#11](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/11)
(Hello World), [#12](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/12)
(RPMsg IPC) and the M4 side of [#14](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/14)
(LED control from the touchscreen, boot-time start) — all verified on real
hardware, not QEMU (qemuarm64 has no M4 to emulate).

## 🧩 What exists today

`firmware_m4/` is a Zephyr application; its `west.yml` pins Zephyr
`v4.4.2`. It's built against a separate, ordinary Zephyr workspace
(default `~/zephyrproject`, at that same version) rather than vendoring the
multi-GB Zephyr tree into this repo. Board target: `stm32mp157c_dk2` — this
is Zephyr's upstream name, but it matches our F-variant DK2 exactly (same M4
core, same RAM/flash carveouts, same 4" MIPI-DSI touch panel); the C/F
difference is A7-side security features only, invisible to the M4. See
`firmware_m4/README.md` for the one-time workspace setup.

> **Don't run `west init -l firmware_m4` inside the repo** (an earlier
> README said to). It makes the repo root a second, empty west workspace
> that shadows `~/zephyrproject`, and `make build-m4` then fails with
> `unknown command "build"`.

Since #14 the firmware is **purely reactive**: no heartbeat, no periodic
anything. It waits for LED commands from the A7 over RPMsg and drives
`led0` (LD7) — see §"RPMsg" below. (#11's heartbeat — toggle LD7 + print a
counter every second — did its job proving the build → load → start → stop
chain, and was removed once real commands existed, so the LED only ever
changes when asked.)

## 🛠️ Build and deploy

All from the repo root:

| Command | What it does |
|---|---|
| `make build-m4` | Builds only the firmware → `firmware_m4/build/zephyr/zephyr.elf`. Doesn't touch the board. |
| `make flash-m4` | **Day-to-day loop.** Builds, copies the ELF to the running board over SSH, restarts the M4. Seconds, no USB, no boot switches, no reboot. |
| `make build-hw` | Builds everything: runs `build-m4` first, then the Yocto image, which packages that ELF. |
| `make flash-hw` | Flashes the full image (M4 firmware included) — see [[Flashing-Guide]]. |

`make flash-m4` targets `stm32mp1.local`; use
`make flash-m4 BOARD_HOST=<ip>` if mDNS doesn't resolve on your network.
The copied ELF survives reboots; the next `make flash-hw` replaces it.

**Why the image build needs a host step:** Zephyr's SDK lives on the host,
not in the Yocto container, so bitbake never *compiles* the firmware. The
`m4-firmware` recipe only *packages* the ELF `build-m4` produced —
`docker-compose.yml` mounts `firmware_m4/` read-only into the container for
that. This is why `build-hw` depends on `build-m4`.

## 🔄 How the A7 boots and supervises the M4

Separate from the RPMsg *data* link below (§"RPMsg"), this is the A7 acting
as the M4's bootloader and supervisor:

1. The M4 has **no flash of its own**. Linux's `remoteproc` framework
   copies your built ELF's loadable segments into the M4's carveout RAM
   (`RETRAM` 64 KB + `MCUSRAM` 320 KB, memory-mapped and visible to both
   cores at different addresses — see the board's Zephyr docs for the exact
   mapping table).
2. It then releases the M4 from reset via a register in the RCC
   (reset/clock controller) that only the A7 can touch.
3. That's the entire mechanism behind:
   ```bash
   echo -n rproc-m4-fw > /sys/class/remoteproc/remoteproc0/firmware  # file in /lib/firmware
   echo start > /sys/class/remoteproc/remoteproc0/state
   echo stop  > /sys/class/remoteproc/remoteproc0/state   # clean, no A7 reboot needed
   ```
   At boot this is done by **`m4-firmware.service`** (from the
   `m4-firmware` recipe, `recipes-core/m4-firmware/`), ordered before
   `backend-daemon`. It waits up to ~10 s for `remoteproc0` to appear (the
   driver can still be probing early in boot), then starts
   `/lib/firmware/rproc-m4-fw`. By hand: `systemctl restart m4-firmware`.
   ST's own `st-m4firmware-load.service` is present in the image but
   disabled — it's hardcoded to ST's demo firmware
   (`*_OpenAMP_TTY_echo.elf`), so it can't load ours.
4. The only visibility into the M4 right now is **read-only**: the default
   console (`CONFIG_RAM_CONSOLE`, not a wired UART — see
   `stm32mp157c_dk2_defconfig`) writes into a shared-memory ring buffer that
   Linux exposes via debugfs:
   ```bash
   cat /sys/kernel/debug/remoteproc/remoteproc0/trace0
   # *** Booting Zephyr OS build v4.4.2 ***
   # Starting application threads!
   # rpmsg-raw: endpoint ready, LED starts OFF
   watch -n1 cat /sys/kernel/debug/remoteproc/remoteproc0/trace0   # to watch it live
   ```

The RAM-console trace is still the only *supervisory* visibility (boot
messages, crashes) — actual data now flows over RPMsg instead, covered next.

## ⚠️ The device tree gotcha that ate an entire rebuild cycle

`remoteproc0` **does not exist by default.** `meta-st-stm32mp` builds a
`stm32mp157f-dk2-m4-examples.dtb` with the M4 reserved-memory/remoteproc
nodes, but the board's default boot label (`OpenSTLinux`, via `FDTDIR /`)
boots the plain `stm32mp157f-dk2.dtb` instead — the M4-enabled tree is only
reachable as a non-default u-boot extlinux menu entry unless you change it.

Fixed via `run_build.sh`, injected into `local.conf`:
```
UBOOT_EXTLINUX_DEFAULT_LABEL:rootfs = "stm32mp157f-dk2-m4-examples"
```
**The override key is the label's internal token (`rootfs`), not the
`OpenSTLinux` text it displays in the boot menu** — that's only a
`UBOOT_EXTLINUX_MENU_DESCRIPTION`, and ST's own layer has a *commented-out
example* using a board-name-shaped key (`:stm32mp157c-dk2`) that doesn't
match anything either — a varflag from a different mechanism entirely, not
a real override. Copy the `rootfs` form, not ST's own comment.

Second trap, worse: after fixing the key correctly, **two consecutive full
rebuilds produced byte-identical, still-wrong output.** BitBake's static
dependency scanner can't see a `d.getVar('SOME_VAR:%s' % dynamic_string)`
call — the override name is only known at runtime — so it never added
`UBOOT_EXTLINUX_DEFAULT_LABEL:rootfs` as a task input dependency. Every
downstream task's hash stayed identical to the previous (wrong) build, so
`do_rootfs` kept getting *restored from sstate* instead of re-executing,
even though `local.conf` was genuinely correct. Fix: force past the stale
cache explicitly, recipe by recipe, since the chain of silently-stale hashes
runs through more than one recipe:
```bash
bitbake -c cleansstate stm32mp-extlinux        # the recipe that renders the file
bitbake stm32mp-extlinux
bitbake -c cleansstate universal-controller-image   # do_rootfs itself, separately
make build-hw
```
Verify without touching hardware — read the built image directly:
```bash
debugfs -R "cat /boot/mmc0_extlinux/stm32mp157f-dk2_extlinux.conf" \
  yocto_layers/build/tmp/deploy/images/stm32mp1/universal-controller-image-stm32mp1.rootfs.ext4
# DEFAULT stm32mp157f-dk2-m4-examples    <- confirm this, not "DEFAULT OpenSTLinux"
```

## 📨 RPMsg: the actual A7↔M4 link (#12)

Built on OpenAMP's low-level API (`rpmsg_create_ept`/`rpmsg_send`/manual
vdev+vring setup), following Zephyr's own `samples/subsys/ipc/openamp_rsc_table`
sample near-verbatim — the only sample with board files proven for
`stm32mp157c_dk2` (Zephyr's newer high-level `ipc_service` API has no board
support to build on here). Needs an extra board overlay resizing `mcusram`
to 256 KB and carving out a 64 KB `mcusram3` region for the shared-memory
ring buffers (`firmware_m4/boards/stm32mp157c_dk2.overlay`) — copied from
that sample too, not invented, since getting carveout addresses/sizes wrong
is silent corruption, not a build error.

**Endpoint name: `rpmsg-raw`.** That's not arbitrary — it's the specific
channel name Linux's in-tree `rpmsg_char` driver auto-binds to
(`drivers/rpmsg/rpmsg_char.c`'s `rpmsg_chrdev_id_table`), so a plain
`/dev/rpmsgN` shows up for userspace to open directly, with no custom
kernel driver needed (unlike ST's own `rpmsg-client-sample`/`rpmsg-tty`
sample channels, each of which needs its own dedicated kernel module).

**Protocol (#14)** — one text request per RPMsg message, one text reply
per request (RPMsg frames each write as one message, so no delimiters):

| Request (A7 → M4) | Reply (M4 → A7) |
|---|---|
| `LED ON` | `LED ON` |
| `LED OFF` | `LED OFF` |
| `LED STATUS` | `LED ON` or `LED OFF` (unchanged) |
| anything else | `ERR: unknown command` |

The reply always states the LED's *resulting* state, so the A7 never has to
guess. (#12's v0 protocol — `ping n` → `ACK <n>: ...` — was only there to
prove the link, and was replaced.)

`linux_a7/backend_daemon/src/rpmsg.rs` discovers the device dynamically via
`/sys/class/rpmsg/rpmsgN/name` rather than hardcoding a number — which
`/dev/rpmsgN` this ends up being depends on boot order, not something to
assume stays fixed. It opens the device lazily, on the first command.

**M4 restarts recreate the device.** Restarting the M4 (`make flash-m4`,
`systemctl restart m4-firmware`) makes the kernel remove and recreate
`/dev/rpmsgN`. A handle `backend_daemon` opened earlier then points at the
dead channel and fails with `Broken pipe` on next use. `rpmsg.rs` handles
this: if a handle opened *before* the current command fails, it reopens the
device and retries once. Safe because all three commands are idempotent.
Without the retry, the first tap after every M4 restart showed an error.

### The bug that took three rebuild cycles to find

M4-side logs showed complete success at every step — `rpmsg_create_ept`
returned 0, a valid address, `support_ns=1`, the mailbox kick fired — yet
Linux never created the channel device, not even unbound. Every plausible
code-review theory (channel name, thread priority/stack size, thread
ordering, stale kernel state from an earlier test) turned out wrong when
tested directly.

What actually found it: **bisecting against Zephyr's own unmodified
sample**, which worked first try on the same hardware. Built it as-is → its
`rpmsg-client-sample`/`rpmsg-tty` channels appeared correctly on Linux.
Renamed just the channel string to `rpmsg-raw`, nothing else → still
worked, ruling out the name. Progressively trimmed toward the target
design (one thread, one channel, heartbeat bolted on, then the project's
own `prj.conf`/`CMakeLists.txt`) → still worked at every step, right up
until swapping in the full rewritten `main.c` → broke. That isolated it to
one specific difference between the rewrite and the original.

Root cause: `CONFIG_IPM_MAX_DATA_SIZE=0` on this board — STM32's IPCC
mailbox is a pure doorbell, it can signal an ID but carries no data
payload. The rewritten `mailbox_notify()` unconditionally called
`ipm_send(ipm_handle, 0, id, &id, 4)` (a 4-byte payload); the sample's
version calls it through an `IPM_SEND` macro that expands to
`ipm_send(ipm_handle, 0, id, NULL, 0)` whenever `CONFIG_IPM_MAX_DATA_SIZE`
isn't positive — a distinction lost when the notify callback got rewritten
by hand instead of kept verbatim. The oversized payload was silently
rejected by the IPM driver, so the notify call returned "success" on the M4
side while Linux's `virtio_rpmsg_bus` was never actually interrupted — the
NS announcement (and every later message) sat acknowledged-but-undelivered
in the vring forever. Fix:
```c
#if CONFIG_IPM_MAX_DATA_SIZE > 0
	ipm_send(ipm_handle, 0, id, &id, 4);
#else
	ipm_send(ipm_handle, 0, id, NULL, 0);
#endif
```
**Lesson for future OpenAMP/RPMsg work on this board:** when copying from a
proven vendor sample, callback bodies that look like "just an IPM send"
often encode a real hardware constraint (here: zero-payload mailbox) behind
what reads like boilerplate — verify by testing against the unmodified
original before assuming a rewrite is behavior-preserving, rather than
code-reviewing the diff for meaning that isn't visible in the diff itself.

## 🧵 Threading model: single core, real preemption

The M4 is **one physical core** — "multiple threads" here means
*concurrency* (priority-preempted, time-sliced on that one core), never
*parallelism*. Only one instruction stream ever executes at a given instant
on the M4 itself (parallelism in this project only exists across the A7's
two cores, or between the A7 and M4 as separate cores entirely).

Two layers stack on top of each other:

* **Threads** — Zephyr's "thread" is the same concept FreeRTOS calls a
  "task": a schedulable unit with its own static, compile-time-sized stack
  (no heap — deterministic timing over flexibility, per
  [[A7-Software-Architecture]]'s M4 section) and a priority. A timer tick
  drives *real* context switches — a higher-priority thread preempts a
  lower one immediately. Two ways to create one:
  ```c
  // Static, compile-time — the common embedded pattern
  K_THREAD_DEFINE(my_thread_id, STACK_SIZE, my_thread_entry,
                   NULL, NULL, NULL, PRIORITY, 0, 0);

  // Dynamic, at runtime
  k_tid_t tid = k_thread_create(&my_thread_data, my_stack, STACK_SIZE,
                                  my_thread_entry, NULL, NULL, NULL,
                                  PRIORITY, 0, K_NO_WAIT);
  ```
  Lower priority number = higher priority; negative priorities are
  cooperative-only (never preempted, must yield explicitly), non-negative
  are preemptible. Threads coordinate via the usual RTOS primitives —
  `k_sem`, `k_mutex`, `k_msgq`, `k_fifo`, `k_pipe`.
* **Interrupts (ISRs)** — sit above every thread. A hardware interrupt
  (GPIO edge, ADC ready, the IPCC mailbox — now actually in use, see
  "RPMsg" below) preempts whatever thread is running, with bounded,
  predictable latency. This is the actual reason the project has an M4 at
  all.

`firmware_m4/src/main.c` runs two threads: an RPMsg management thread
(owns the vdev/vring setup, pumps mailbox-notify events) and a responder
thread (owns the `rpmsg-raw` endpoint, parses each `LED ...` command, sets
the GPIO, sends the reply) — split so a slow responder can never stall the
notify pump other future endpoints would share. `K_PRIO_COOP(8)`/
`K_PRIO_COOP(7)` respectively — lower number wins, so the responder preempts
the management thread. The implicit main thread just configures the LED
GPIO, starts those two, and returns.

### Don't confuse this with Tokio "tasks" on the A7

Same word, genuinely different mechanism. A Tokio task
(`tokio::spawn` in `backend_daemon`) is **not** an OS thread — it's a
green/async task, cooperatively multiplexed onto a small fixed pool of real
OS threads (`worker_threads = 2`). It only yields at an `.await` point;
nothing preempts it if it's actually computing — which is exactly why
CPU-bound work on the A7 has to go through `spawn_blocking` instead of
running inline (see [[A7-Software-Architecture]]).

| | Zephyr thread (M4) | Tokio task (A7) |
|---|---|---|
| Scheduling | Preemptive, timer-tick-driven | Cooperative, yields at `.await` |
| Stack | Own static stack, fixed size | Shares a pool of OS thread stacks |
| Preempted mid-computation? | Yes | No — runs to the next `.await` |
| Real-time guarantee | Yes, bounded latency | No — that's the whole reason the M4 exists |

## 🐛 Debugging

**printk + `make flash-m4`** — add `printk()` calls, run `make flash-m4`,
read `trace0` on the board. Fast, no extra tooling, good for most logic
bugs. Test the protocol without the UI (from the host; or simply `python3 tools/hub_ws.py stm32mp1.local on ld7`):
```bash
python3 -c "
import asyncio, websockets, json
async def m():
    async with websockets.connect('ws://stm32mp1.local:8080/ws') as w:
        await w.send(json.dumps({'action': 'command', 'id': 'ld7', 'capability': 'switch', 'value': {'on': True}}))
        print(await w.recv())   # {\"type\":\"device\",\"device\":{\"id\":\"ld7\",...}}
asyncio.run(m())"
```

**Real breakpoint debugging (documented, not yet exercised on this repo)** —
the M4 has no flash and is booted by Linux, not by a debugger, so you
*attach* non-invasively to firmware already running via `remoteproc` rather
than letting the debugger reset/load it (a debugger-driven reset would
break the AMP boot sequence Linux already performed):
```bash
# firmware already running via remoteproc (echo start already done)
west attach
```
This uses the board's `openocd.cfg`, which explicitly disables the A7 debug
ports and targets only the M4 (`stm32mp15x.cm4`) over the board's on-board
ST-LINK/V2.1 — so it can't step on Linux running concurrently on the A7.
Requires `openocd` (`apt install openocd`, not yet installed as of this
writing) plus the same board-support files already used for building.
