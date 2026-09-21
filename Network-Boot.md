# Network Boot (TFTP + NFS): the Fast Dev Loop

Implements Sprint 2 - Task 5 ([#7](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/7)). Companion to [[Flashing-Guide]] — read that first if you haven't flashed the board at least once. **This page is dev-loop scaffolding, not something that ships** — see [[Boot-Chain]] for why production always boots from eMMC.

## 🧠 The idea

TFTP/NFS can't be the *first* thing a blank board boots from — see [[Boot-Chain]]. But once TF-A + U-Boot already exist on eMMC (i.e. you've flashed once), you can ask U-Boot, at any single boot, to fetch the kernel and rootfs from your dev machine over the LAN instead of from eMMC. You edit files on the host, then trigger one netboot to see the change — no flip-switches-and-USB-DFU cycle for every code change.

**Important design point: this is RAM-only, every time.** Nothing is ever written to eMMC's saved U-Boot environment (`bootcmd`) — not even a "set it up once" step. `apply_netboot_env.sh` sets a `netboot` variable and runs it immediately, in the same U-Boot session, then never calls `saveenv`. That means:
- **Every normal power-cycle or reset boots eMMC production, unaffected.** There's no persisted state to accidentally leave the board in.
- **A failed TFTP/NFS boot (server down, bad path, whatever) never strands the board.** It just fails that one boot attempt; the next power-cycle boots eMMC normally again. No `make flash-hw` needed to recover.
- The tradeoff: netboot isn't "sticky" across reboots like an earlier version of this workflow was. Each time you want it, you re-run `make netboot` — which you're already doing after every build anyway.

**What stays on eMMC, untouched:** TF-A (FSBL), U-Boot (SSBL), and the saved environment itself — the BootROM can only ever load the very first stage from physical storage or USB DFU, there's no such thing as booting the bootloader itself over network. The old `bootfs`/`rootfs`/`vendorfs`/`userfs` partitions from your last flash also stay physically on eMMC, just dormant whenever a netboot is in progress.

**What's fetched over the network for a netboot:** kernel `uImage` + device tree via TFTP into RAM; the root filesystem via NFS, mounted live and read-write from your host's disk.

## 🖥️ 1. Host setup (one-time)

```bash
sudo apt update
sudo apt install tftpd-hpa nfs-kernel-server rpcbind
```

Kernel/dtb aren't deployed as loose files by bitbake — they're only packed inside `universal-controller-image-stm32mp1.splitted-bootfs.tar.xz`, alongside a `uImage -> uImage-<version>` symlink. Extract both:
```bash
sudo mkdir -p /srv/tftp
cd yocto_layers/build/tmp/deploy/images/stm32mp1
tar -xJf universal-controller-image-stm32mp1.splitted-bootfs.tar.xz -C /srv/tftp ./uImage ./uImage-* ./stm32mp157f-dk2.dtb
```
Confirm `/etc/default/tftpd-hpa` has `TFTP_DIRECTORY="/srv/tftp"`.

Extract the full rootfs (not the split one — use `universal-controller-image-stm32mp1.rootfs.tar.xz`) for NFS export:
```bash
sudo mkdir -p /srv/nfs/stm32mp1-rootfs
sudo tar -xJf universal-controller-image-stm32mp1.rootfs.tar.xz -C /srv/nfs/stm32mp1-rootfs --numeric-owner
```
Add to `/etc/exports`:
```
/srv/nfs/stm32mp1-rootfs 192.168.1.0/24(rw,sync,no_root_squash,no_subtree_check)
```
(Adjust the subnet to match your actual LAN — `192.168.1.0/24` was this project's dev network.)

```bash
sudo exportfs -ra
sudo systemctl restart tftpd-hpa nfs-kernel-server rpcbind
sudo ufw allow 69/udp                                    # only if ufw is active
sudo ufw allow from 192.168.1.0/24 to any port nfs
sudo ufw allow from 192.168.1.0/24 to any port 111
```

**Don't `chown` these directories to yourself to dodge `sudo` on later syncs — it won't work and isn't needed.** The rootfs tarball contains real root-owned, restrictive-permission content (`/root/.ssh` at mode `700`, systemd's `credstore`/`credstore.encrypted` at mode `000`, etc.). Reproducing that ownership on every rebuild fundamentally requires root, no matter who owns the parent directory — `make netboot`'s sync step (`netboot.sh`) already runs its `tar`/`rsync` into `/srv/nfs` with `sudo` internally for exactly this reason, and will prompt you for your password when it gets there.

## 🔌 2. What a netboot actually does on the board

You never type these by hand in normal use — `make netboot` automates all of it over serial via `apply_netboot_env.sh`. Documented here so you know what's happening, and so you can run it manually if `expect`/serial automation isn't available.

Connect serial (`picocom -b 115200 /dev/ttyACM0`), power-cycle, hit a key at `Hit any key to stop autoboot` to land at `STM32MP>`.

**⚠️ Don't guess this from generic U-Boot tutorials — ST's env has its own quirks, confirmed by reading this board's actual `printenv`:**
- The stock `bootcmd=run bootcmd_stm32mp` **hard-resets `boot_targets` back to `mmc0` every time** it detects an MMC boot device (which is always, on this board) — which is exactly why this workflow never edits `bootcmd`/`boot_targets` at all; it just runs a separate `netboot` command directly, in the same session, and leaves the stock `bootcmd` alone.
- Real addresses from this board's env: `kernel_addr_r=0xc2000000`, `fdt_addr_r=0xc6000000` — don't reuse generic `0xc4000000`-style values from other STM32MP1 guides.
- `serverip` gets reset to the router's IP (`192.168.1.1`, from DHCP's `next-server`) every time `dhcp` runs — it has to be force-set to your dev machine's IP *after* `dhcp`, not before.
- The kernel is a legacy `uImage` (self-describing header), not a raw `Image` — boot with `bootm`, not `booti`.

```
setenv netboot 'dhcp; setenv serverip 192.168.1.141; tftp ${kernel_addr_r} uImage; tftp ${fdt_addr_r} stm32mp157f-dk2.dtb; setenv bootargs console=${console},${baudrate} root=/dev/nfs nfsroot=${serverip}:/srv/nfs/stm32mp1-rootfs,tcp,v3 ip=dhcp rw; bootm ${kernel_addr_r} - ${fdt_addr_r}'
run netboot
```
(Replace `192.168.1.141` with your own dev machine's actual LAN IP if different.)

Notice there's no `setenv bootcmd` and no `saveenv` — `netboot` only ever exists as a RAM variable for that one U-Boot session. Power-cycle again with no serial intervention and the board boots eMMC via the stock, never-touched `bootcmd`.

## 🔄 3. The day-to-day loop

```bash
sudo apt install expect   # one-time, powers the automated serial step below
make build-hw
make netboot
```
No serial cable babysitting, no USB, no CubeProgrammer, no boot-switch flipping — just expect a `sudo` password prompt partway through.

`make netboot` runs `yocto_layers/netboot.sh`, which:
1. Extracts the new `uImage`/dtb into `/srv/tftp` and `sudo rsync --delete`s the new rootfs into `/srv/nfs/stm32mp1-rootfs` (this deletes anything you hand-edited directly in the NFS export for a quick one-off test — intentional, the script's job is to make the export match your actual build output). The `sudo` here is required, not optional — see §1.
2. Calls `yocto_layers/apply_netboot_env.sh`, which **pushes §2's commands over serial and runs them immediately**, using `expect` — reboots the board over SSH if it's already reachable, otherwise prompts you to power-cycle it, catches the `Hit any key to stop autoboot` window (only ~1s, since `bootdelay=1`), and runs the `setenv`/`run netboot` sequence from §2 for you. Nothing is saved to eMMC.

Board switches (`SW1`) stay in their **normal boot position** for all of this — the automation talks to U-Boot over the serial console during a real boot, not USB DFU. DFU/recovery mode (`BOOT2=0, BOOT0=0`) is only for `make flash-hw`.

If `expect` isn't installed, or `/dev/ttyACM0` isn't present, `apply_netboot_env.sh` skips itself with a warning instead of failing the sync — host files still get updated, you'd just fall back to running §2's commands by hand that one time.

## ⚠️ 4. Gotchas actually hit while setting this up

**`sudo` prompt appears mid-`make netboot`, at the rootfs sync step.** Expected — see §1. `netboot.sh` needs root to reproduce the rootfs tarball's real ownership (`/root/.ssh` at `700`, credstore at `000`) when writing into `/srv/nfs`. A plain non-root `rsync` there fails with `Operation not permitted` / `Permission denied` on those paths (error code 23) — that's not a broken export, it just means the script (or you, running it manually) needs `sudo`.

**SSH host key warning the *first* time you switch to netboot.** Expected, not an attack: the NFS-exported rootfs is a *different filesystem instance* than the one on eMMC, and SSH host keys are generated fresh on a filesystem's first boot (same `OpenSSH Key Generation` systemd service you'd see in any boot log), not baked into the build. Different instance → different random key.
```bash
ssh-keygen -f ~/.ssh/known_hosts -R stm32mp1.local
```
`netboot.sh` deliberately excludes `etc/ssh/ssh_host_*` from its rsync (`--exclude`, which also protects those files from `--delete`), so whatever host keys are already sitting in `/srv/nfs/stm32mp1-rootfs` from the first sync are never overwritten by a later rebuild. That makes the board's SSH identity stable across every future `make netboot` — you should only ever need `ssh-keygen -R` once, not after every sync. (If you ever *do* want fresh keys, e.g. after wiping `/srv/nfs` entirely, just delete the `ssh_host_*` files from the export by hand and let the next boot regenerate them.)

**`make netboot` "succeeds" but the board still runs the old binary.** Check the actual file content, not just whether the script exited 0 — `netboot.sh`'s `rsync` used to run without `--checksum`, and Yocto's reproducible builds stamp every file with the same fixed mtime (`SOURCE_DATE_EPOCH`) on every rebuild. If a recompiled binary also happens to land at the same byte size (easy for a small change), `rsync`'s default quick-check (mtime + size only) sees "unchanged" and silently skips copying it — indefinitely, no matter how many times you rebuild. `netboot.sh` now always passes `--checksum` to force a real content comparison. If you ever see this again with a hand-rolled sync command, that flag is the fix.

**Two things can't both hold `/dev/ttyACM0` at once.** If you have a `picocom`/`minicom` session open on the board's serial console in another terminal, `apply_netboot_env.sh`'s `expect` automation will race it for bytes — you'll see garbled, interleaved boot output and the "Hit any key to stop autoboot" match will likely time out even though the board booted fine. Close any other serial session before running `make netboot`; reopen it afterward once the board's up.

**`tar: Cannot open ... No such file or directory`** — the extraction commands in §1 use paths relative to `yocto_layers/build/tmp/deploy/images/stm32mp1/`; run them from that directory or use absolute paths, not from `~/Downloads` or wherever your shell happens to be.

## ⏮️ 5. Going back to normal eMMC boot

Nothing to do — this is the whole point of the RAM-only design. Since `apply_netboot_env.sh` never calls `saveenv` or touches `bootcmd`, the very next power-cycle (with no serial script running) already boots eMMC production normally, exactly as flashed. There's no "revert" step, and `make flash-hw` was never the way back either — it just happens automatically on every reboot you don't explicitly netboot.
