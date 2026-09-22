# Debugging `backend-daemon`

Practical, hands-on-verified commands for checking on `backend-daemon` once
it's running — on real hardware or QEMU. Companion to [[A7-Software-Architecture]]
(the design) and [[Network-Boot]]/[[Flashing-Guide]] (getting a build onto
the board in the first place).

## 🔍 Status, logs, start/stop

```bash
systemctl status backend-daemon        # active/inactive, recent log lines, PID
journalctl -u backend-daemon -f        # live-follow the logs
systemctl stop backend-daemon          # sends SIGTERM -- the daemon exits cleanly on this
systemctl start backend-daemon
systemctl restart backend-daemon
```

`println!`/stdout from the daemon lands in the journal automatically —
systemd's default (`StandardOutput=journal`) captures it, no logging
framework needed for this to show up.

`Restart=on-failure` is set in the unit, but an explicit `systemctl stop` is
never auto-restarted — you have to `start` it again yourself (or reboot,
since it's `SYSTEMD_AUTO_ENABLE = "enable"`). To keep it off across a reboot
too: `systemctl disable --now backend-daemon`.

## 🖥️ Getting a build onto the board to test

For iterating on code changes, use `make netboot`, not `make flash-hw` — see
[[Network-Boot]] for the full loop. Short version:
```bash
make build-hw
make netboot
```
Quick reminders specific to this, since they've bitten before:
* **Reset the board and you lose it.** Netboot is RAM-only by design —
  nothing is saved to eMMC's boot environment. A power-cycle boots eMMC
  production again, unaffected. Re-run `make netboot` to get back to testing
  the latest build.
* **First SSH connection to a netbooted rootfs may warn about a changed host
  key.** Expected — that NFS-exported filesystem is a different instance
  than the one on eMMC, with its own freshly-generated key. Fix once:
  `ssh-keygen -f ~/.ssh/known_hosts -R stm32mp1.local`. It should stay stable
  after that (see [[Network-Boot]] §4 for why).

## ⚠️ `ps` on this image is BusyBox's, not GNU/procps

`ps -eLo pid,tid,psr,pcpu,comm` (or any GNU-style flag combo) fails with
`ps: invalid option -- 'e'` — this image's minimal rootfs ships BusyBox's
tiny `ps` applet, which doesn't support `-e`/`-L`/`-o`, or per-thread `psr`
(processor) reporting at all. Not a bug, just a much smaller reimplementation
by design.

Read `/proc` directly instead — works with no extra package installed:

```bash
PID=$(systemctl show -p MainPID --value backend-daemon)
for t in /proc/$PID/task/*; do
  tid=$(basename "$t")
  core=$(awk '{print $39}' "$t/stat")
  echo "thread $tid -> core $core"
done
```
Field 39 of `/proc/<pid>/task/<tid>/stat` is literally the "processor"
field (`man proc_pid_stat`) — the same number GNU `ps -o psr` reads.
`systemctl show -p MainPID --value` sidesteps needing `pgrep` too, in case
that's similarly limited.

If you'd rather have the friendlier GNU `ps` available for this kind of
debugging going forward, `IMAGE_INSTALL += "procps"` in
`universal-controller-image.bb` gets it — weigh that against this project's
otherwise deliberately minimal image before adding it just for convenience.

## 🧠 Which CPU core is a task actually running on

`backend_daemon`'s heartbeat already prints this itself (`sched_getcpu()`,
`src/main.rs`) — `journalctl -u backend-daemon -f` will show
`running on core 0`/`core 1` alternating, confirming genuine 2-core use on
the DK2's dual Cortex-A7.

To check any other thread's last-scheduled core from outside the process,
same `/proc/<pid>/task/<tid>/stat` field-39 trick as above, or a live watch:
```bash
watch -n1 'for t in /proc/'"$PID"'/task/*; do echo "$(basename $t): $(awk "{print \$39}" $t/stat)"; done'
```

## 🗺️ Inspecting real memory usage

```bash
PID=$(systemctl show -p MainPID --value backend-daemon)
cat /proc/$PID/maps          # every mapped region: code, heap, each thread's stack, libraries
cat /proc/$PID/smaps | grep -A1 '\[heap\]'   # actual resident size of the heap specifically
```

What to expect, from an actual captured run on real hardware:
* **`[heap]`** — one region, ~132 KB total for this skeleton. Confirms task
  state really is cheap (a few hundred bytes each), not per-thread-stack
  expensive — see [[A7-Software-Architecture]]'s state-ownership section.
* **`[stack]`**, explicitly labeled — the *main* thread's stack. Grows on
  demand (no fixed reservation shown), unlike the worker threads below.
* **Two `2 MB rw-p` regions, each followed by a `4 KB ---p` guard page** —
  almost certainly the 2 Tokio worker threads (`worker_threads = 2`; 2 MB is
  Rust's default thread stack size). The guard page turns a stack overflow
  into an instant segfault instead of silent corruption.
* A few smaller anonymous regions — likely small internal/helper threads
  (glibc/runtime internals). `ls /proc/$PID/task | wc -l` gives the
  authoritative current thread count if you want to cross-check exactly how
  many stacks should be present.
* `libc.so.6`, `libm.so.6`, `libgcc_s.so.1`, `ld-linux-armhf.so.3` — dynamically
  linked (this is a `glibc` target, not `musl`, so Rust's usual
  fully-static-binary reputation doesn't apply here).
* `[sigpage]`, `[vvar]`, `[vdso]`, `[vectors]` — not specific to this
  program; every process on this ARM/Linux platform has these
  (kernel-provided signal trampoline, fast-syscall pages, exception vectors).
