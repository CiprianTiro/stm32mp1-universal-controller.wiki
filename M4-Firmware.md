# M4 Firmware: Zephyr, `remoteproc`, and Threading

How the Cortex-M4 side actually works, how the A7 controls it today, and
what Zephyr's concurrency model gives you on that core. Companion to
[[A7-Software-Architecture]] (the A7 process split this is the counterpart
to) and [[Debugging-Backend-Daemon]] (the equivalent doc for the Rust side).
Covers [#11](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/11)
— Hello World, verified on real hardware, not QEMU (qemuarm64 has no M4 to
emulate).

## 🧩 What exists today

`firmware_m4/` is a [T2-topology](https://docs.zephyrproject.org/latest/develop/west/workspaces.html)
Zephyr application — its own `west.yml` pins Zephyr `v4.4.2`, rather than
vendoring the multi-GB Zephyr tree into this repo (same reasoning as keeping
`poky` etc. out of hand-written directories, via a west workspace instead of
a submodule). Board target: `stm32mp157c_dk2` — this is Zephyr's upstream
name, but it matches our F-variant DK2 exactly (same M4 core, same RAM/flash
carveouts, same 4" MIPI-DSI touch panel); the C/F difference is A7-side
security features only, invisible to the M4. See `firmware_m4/README.md`
for the one-time toolchain setup.

The app itself (`firmware_m4/src/main.c`) is deliberately minimal: it
toggles the on-board LED (`led0`/LD7) and prints an incrementing counter
once a second. No IPC yet — that's [#12](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/12).
Its only job right now is proving the whole chain works end to end: `west`
build → `remoteproc` load/start → observable activity → clean stop/start.

## 🔄 How the A7 actually controls the M4

There's no "communication" yet in the RPMsg sense — what exists today is
the A7 acting as the M4's bootloader and supervisor, nothing more:

1. The M4 has **no flash of its own**. Linux's `remoteproc` framework
   copies your built ELF's loadable segments into the M4's carveout RAM
   (`RETRAM` 64 KB + `MCUSRAM` 320 KB, memory-mapped and visible to both
   cores at different addresses — see the board's Zephyr docs for the exact
   mapping table).
2. It then releases the M4 from reset via a register in the RCC
   (reset/clock controller) that only the A7 can touch.
3. That's the entire mechanism behind:
   ```bash
   cp zephyr.elf /lib/firmware/rproc-m4-fw   # name comes from the board's DT
   echo start > /sys/class/remoteproc/remoteproc0/state
   echo stop  > /sys/class/remoteproc/remoteproc0/state   # clean, no A7 reboot needed
   ```
4. The only visibility into the M4 right now is **read-only**: the default
   console (`CONFIG_RAM_CONSOLE`, not a wired UART — see
   `stm32mp157c_dk2_defconfig`) writes into a shared-memory ring buffer that
   Linux exposes via debugfs:
   ```bash
   cat /sys/kernel/debug/remoteproc/remoteproc0/trace0
   # *** Booting Zephyr OS build v4.4.2 ***
   # M4 heartbeat: 0
   # M4 heartbeat: 1
   # ...
   watch -n1 cat /sys/kernel/debug/remoteproc/remoteproc0/trace0   # to watch it live
   ```

**What's missing:** any way for `backend_daemon` to send the M4 a command,
or for the M4 to push a real message back. [#12](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/12)
adds that — a proper bidirectional channel using **virtio rings in shared
memory** (the actual RPMsg payload path) plus the **IPCC hardware mailbox**
(a real peripheral — each core can interrupt the other to signal "new data
available" instead of either side polling). Until then, the M4 is deaf and
mute except for that trace log.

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
  (GPIO edge, ADC ready, the IPCC mailbox once #12 lands) preempts whatever
  thread is running, with bounded, predictable latency. This is the actual
  reason the project has an M4 at all.

`firmware_m4/src/main.c` currently has no explicit threads — just the
implicit main thread Zephyr always runs `int main(void)` as. Real thread
usage starts once there's something worth reacting to asynchronously
(an RPMsg message arriving, most likely) — that shape of work belongs to
[#12](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/12),
not the Hello World stage.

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

**printk + rebuild/redeploy** — the loop actually used to build and verify
this Hello World. Add `printk()` calls, `west build`, `scp zephyr.elf` to
`/lib/firmware/rproc-m4-fw`, `echo start`, read `trace0`. Fast, no extra
tooling, good for most logic bugs.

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
