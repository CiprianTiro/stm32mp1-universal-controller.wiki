# Network Boot (TFTP + NFS): the 0-Second Dev Loop

Implements Sprint 2 - Task 5 ([#7](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/7)). Companion to [[Flashing-Guide]] — read that first if you haven't flashed the board at least once. **This page is dev-loop scaffolding, not something that ships** — see [[Boot-Chain]] for why production always boots from eMMC.

## 🧠 The idea

TFTP/NFS can't be the *first* thing a blank board boots from — see [[Boot-Chain]]. But once TF-A + U-Boot already exist on eMMC (i.e. you've flashed once), you can repoint U-Boot's saved `bootcmd` so that instead of reading the kernel and rootfs from eMMC, it fetches them from your dev machine over the LAN every power-cycle. Nothing gets written to eMMC anymore after that — you just edit files on the host and power-cycle the board to see the change. No more flip-switches-and-USB-DFU cycle for every code change.

**What stays on eMMC, untouched:** TF-A (FSBL) and U-Boot (SSBL) — the BootROM can only ever load the very first stage from physical storage or USB DFU, there's no such thing as booting the bootloader itself over network. The old `bootfs`/`rootfs`/`vendorfs`/`userfs` partitions from your last flash also stay physically on eMMC, just dormant — nothing reads or writes them while netboot is active.

**What's fetched over the network on every reset:** kernel `uImage` + device tree via TFTP into RAM; the root filesystem via NFS, mounted live and read-write from your host's disk.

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

Hand yourself ownership so future syncs don't need `sudo`:
```bash
sudo chown -R $USER:$USER /srv/tftp /srv/nfs/stm32mp1-rootfs
```

## 🔌 2. Board setup: repoint U-Boot (one-time per flash)

Connect serial (`picocom -b 115200 /dev/ttyACM0`), power-cycle, hit a key at `Hit any key to stop autoboot` to land at `STM32MP>`.

**⚠️ Don't guess this from generic U-Boot tutorials — ST's env has its own quirks, confirmed by reading this board's actual `printenv`:**
- The stock `bootcmd=run bootcmd_stm32mp` **hard-resets `boot_targets` back to `mmc0` every time** it detects an MMC boot device (which is always, on this board) — so editing `boot_targets` alone does nothing; you have to replace `bootcmd` itself to bypass that logic.
- Real addresses from this board's env: `kernel_addr_r=0xc2000000`, `fdt_addr_r=0xc6000000` — don't reuse generic `0xc4000000`-style values from other STM32MP1 guides.
- `serverip` gets reset to the router's IP (`192.168.1.1`, from DHCP's `next-server`) every time `dhcp` runs — it has to be force-set to your dev machine's IP *after* `dhcp`, not before.
- The kernel is a legacy `uImage` (self-describing header), not a raw `Image` — boot with `bootm`, not `booti`.

```
setenv netboot 'dhcp; setenv serverip 192.168.1.141; tftp ${kernel_addr_r} uImage; tftp ${fdt_addr_r} stm32mp157f-dk2.dtb; setenv bootargs console=${console},${baudrate} root=/dev/nfs nfsroot=${serverip}:/srv/nfs/stm32mp1-rootfs,tcp,v3 ip=dhcp rw; bootm ${kernel_addr_r} - ${fdt_addr_r}'
setenv bootcmd 'run netboot'
saveenv
run bootcmd
```
(Replace `192.168.1.141` with your own dev machine's actual LAN IP if different.)

## 🔄 3. The day-to-day loop

```bash
sudo apt install expect   # one-time, powers the automated serial step below
make build-hw
make sync-netboot
```
That's it — no serial cable babysitting, no USB, no CubeProgrammer, no boot-switch flipping.

`sync-netboot` runs `yocto_layers/sync_netboot.sh`, which:
1. Extracts the new `uImage`/dtb into `/srv/tftp` and `rsync --delete`s the new rootfs into `/srv/nfs/stm32mp1-rootfs` (this deletes anything you hand-edited directly in the NFS export for a quick one-off test — intentional, the script's job is to make the export match your actual build output).
2. Calls `yocto_layers/apply_netboot_env.sh`, which **re-pushes §2's U-Boot env automatically over serial** using `expect` — reboots the board over SSH if it's already reachable, otherwise prompts you to power-cycle it, catches the `Hit any key to stop autoboot` window (only ~1s, since `bootdelay=1`), and runs the exact `setenv`/`saveenv` sequence from §2 for you.

This is also what makes reflashing mid-dev-loop painless (see §5) — `sync-netboot` re-applies the env every single time it runs, whether or not `make flash-hw` wiped it since the last sync, so you never have to remember which state the board is in.

If `expect` isn't installed, or `/dev/ttyACM0` isn't present, `apply_netboot_env.sh` skips itself with a warning instead of failing the sync — host files still get updated, you'd just fall back to running §2's commands by hand that one time.

## ⚠️ 4. Gotchas actually hit while setting this up

**SSH host key warning after switching to netboot, or after any `sync-netboot`/re-extract.** Expected, not an attack: the NFS-exported rootfs is a *different filesystem instance* than the one on eMMC, and SSH host keys are generated fresh on a filesystem's first boot (same `OpenSSH Key Generation` systemd service you'd see in any boot log), not baked into the build. Different instance → different random key.
```bash
ssh-keygen -f ~/.ssh/known_hosts -R stm32mp1.local
```
Once generated for a given NFS export, the key persists across power-cycles (same files on disk every boot) — you'll only hit this again after a fresh `tar -x` of that export, since `sync-netboot`'s `rsync` preserves existing files it isn't explicitly replacing... except `/etc/ssh/ssh_host_*_key` **is** part of the rootfs tarball's contents at extraction time, so re-running `sync-netboot` after a rebuild also regenerates it (new tarball extraction → keys absent → regenerated on next boot). Expect this warning after every `sync-netboot`, not just the first switch.

**`tar: Cannot open ... No such file or directory`** — the extraction commands above use paths relative to `yocto_layers/build/tmp/deploy/images/stm32mp1/`; run them from that directory or use absolute paths, not from `~/Downloads` or wherever your shell happens to be.

## ⏮️ 5. Reverting to normal eMMC boot

Netboot is dev-only scaffolding — go back to this before flashing anything you intend to demo or hand off:
```
setenv bootcmd 'run bootcmd_stm32mp'
saveenv
```

**This also happens automatically, whether you mean it to or not:** `make flash-hw` erases the `u-boot-env` partition on every run (`Opt = PED` in the flash layout — ST deliberately wipes the saved environment on every full flash, a safety default so a reflashed board is never silently dependent on netboot). So reflashing mid-development resets you to eMMC boot too. `flash_hw.sh` never re-applies netboot on its own — only `make sync-netboot` does (via `apply_netboot_env.sh`), so a plain `make flash-hw` is always a clean return to production boot; if you then want netboot back, `make sync-netboot` redoes §2 for you automatically.
