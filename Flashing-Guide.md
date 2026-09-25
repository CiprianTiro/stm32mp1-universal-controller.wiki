# Flashing the DK2: Step-by-Step Procedure

This page is the practical companion to [[Boot-Chain]] — that page explains *why* flashing has to happen before network boot; this page is the exact sequence of steps to actually do it, including the gotchas that aren't obvious from STM32CubeProgrammer's UI.

## 🎚️ 1. Boot mode switches (SW1)

The DK2 only exposes 2 of the 3 STM32MP1 boot pins on its SW1 switch (`BOOT1` is hardwired to 0, NOR isn't populated):

| Mode | BOOT2 | BOOT0 |
| :--- | :---: | :---: |
| **Recovery** (USB DFU — required for flashing) | 0 | 0 |
| NOR (not supported on DK2) | 0 | 1 |
| Reserved | 1 | 0 |
| **SD/eMMC boot** (normal operation) | 1 | 1 |

* Before flashing: set SW1 to **0 / 0**, connect the board to your PC over USB, then power-cycle it. The board's BootROM enumerates as a USB DFU device (STM32CubeProgrammer/CLI shows it as `Device ID 0x500`) waiting for a stage-1 loader.
* After flashing: set SW1 back to **1 / 1** and power-cycle, so it boots the image you just wrote from eMMC instead of waiting on USB again.
* Leave the microSD slot empty when booting in `1/1` mode — the ROM code tries the SDMMC peripheral generically, and a card in the slot takes priority over the onboard eMMC.

## 🚀 2. Recommended: `make flash-hw`

Once the board is in recovery mode and connected over USB:

```bash
make build-hw     # if you haven't already, or rebuilt since the last flash
make flash-hw
```

`make build-hw` builds **the whole system**: the Cortex-M4 Zephyr firmware
first (`make build-m4`, on the host), then the Yocto image (kernel,
`backend_daemon`, `ui_layer`, plus that M4 firmware and the service that
starts it at boot). So one full flash leaves the board completely up to
date, M4 included.

> **Only changed the M4 firmware?** Skip all of this — no switches, no
> USB, no reboot. With the board running and on the network:
> ```bash
> make flash-m4
> ```
> builds the firmware, copies it over SSH and restarts the M4 in seconds.
> See [[M4-Firmware]].

> **Only changed the UI or the backend?** The same idea, in a few minutes:
> ```bash
> make deploy-ui        # or: make deploy-backend
> ```
> rebuilds just that app, copies it (binary + systemd unit) over SSH and
> restarts it. New libraries still need a full flash. See [[UI-Layer]].

> **Start with the board running normally** (SW1 still in `1/1`, on the
> network). `flash-hw` first backs up `/usr/local` from it; only switch SW1 to
> recovery mode when the script asks. Otherwise the backup is skipped
> (`board not reachable, no backup taken`), and the flash itself still works.

This runs `yocto_layers/flash_hw.sh`, which:
0. **Backs up `/usr/local/etc` and `/usr/local/var`** (board identity + device
   registry) over SSH to `yocto_layers/userfs-backups/<date-time>/userfs.tar.gz`
   on the PC. Git-ignored and readable only by you, because it contains the device's
   private key. 5 s timeout, no password prompt: an unreachable board just
   means no backup.
1. `cd`s into `yocto_layers/build/tmp/deploy/images/stm32mp1` — the flash layout's `.tsv` references binaries (`arm-trusted-firmware/…`, `fip/…`) with paths relative to *this* directory, not to the `.tsv`'s own folder, so the working directory has to be set correctly before invoking the CLI.
2. Finds `STM32_Programmer_CLI` (checks `PATH`, falls back to the default STM32CubeProgrammer install location).
3. Prompts you to confirm SW1 is in recovery mode and the board is plugged in.
4. Runs `STM32_Programmer_CLI -c port=usb1 -w <FlashLayout>-keep-userfs.tsv`, which writes every partition — bootloader stages (`fsbl-boot`, `fip-boot`, `fsbl1`, `fsbl2`, `fip-a`, `fip-b`) and the filesystems (`bootfs`, `vendorfs`, `rootfs`) — in one pass, **except `userfs`**. There's no diffing against what's already on the eMMC, so bootloader and rootfs always stay in sync.

   **Why userfs is skipped (#56):** `/usr/local` holds what makes a board
   *this* board: the AWS certificate/key, `backend-daemon.env`, and the
   device registry. None of it is in the image. The script flashes a copy of
   the layout where the userfs line's first column is changed from `P`
   (program) to `PE` (create the partition, leave it empty, i.e. don't write
   anything into it), with the image column set to `none`. The existing
   contents stay. A brand-new board gets an empty partition, which the fstab
   option `x-systemd.makefs` formats on first boot. Verified on the DK2
   (2026-09-24): a marker file, the MQTT connection and the devices all
   survived a reflash.

   **To wipe it on purpose** (e.g. to test a fresh board):
   `FULL_FLASH=1 make flash-hw`. The backup from step 0 is still taken, and
   `make restore-userfs` puts it back (stops the daemon, unpacks the newest
   backup onto the board, starts the daemon). An older backup:
   `./yocto_layers/restore_userfs.sh yocto_layers/userfs-backups/<date-time>/userfs.tar.gz`.
5. Clears the stale SSH host key for `stm32mp1.local` from `~/.ssh/known_hosts` (see §5) — every reflash regenerates a fresh host key, so without this step `ssh` refuses to connect with a "REMOTE HOST IDENTIFICATION HAS CHANGED" warning.
6. Reminds you to flip SW1 back to `1/1` and power-cycle.

By default it flashes the `optee` (trusted boot) variant. To flash a different one:
```bash
./yocto_layers/flash_hw.sh extensible   # or: fastboot, fastboot-opteemin, opteemin, deleteall
```

## 🖱️ 3. Manual GUI procedure (STM32CubeProgrammer)

Useful for one-off troubleshooting, or if you need to inspect the partition table interactively.

1. Open STM32CubeProgrammer, select **USB** as the connection type, click **Connect**. With SW1 in recovery mode (`0/0`) and the board powered, it should show **Connected** and report `Device ID 0x500`.
2. Go to **Memory & File editing → Partitions → Open file**, and select the flash layout:
   ```
   yocto_layers/build/tmp/deploy/images/stm32mp1/flashlayout_universal-controller-image/optee/FlashLayout_sdcard_stm32mp157f-dk2-optee.tsv
   ```
3. **⚠️ Gotcha:** the **Binaries path** field at the bottom defaults to the `.tsv`'s own folder (`.../optee/`), which is wrong — the referenced binaries actually live one level up. Click **Browse** and set it to:
   ```
   yocto_layers/build/tmp/deploy/images/stm32mp1
   ```
   Skipping this step fails with `Error: File does not exist: .../optee/arm-trusted-firmware/tf-a-...-programmer-usb.stm32` followed by `Error: TSV flashing service failed`.
4. Click **Download** (top-right of the partitions table, becomes active once a valid `.tsv` + binaries path are set).
5. Note: the generic **Erasing & Programming** tab in the left sidebar stays greyed out for STM32MP1 targets — that's expected, it's built for single-binary flashing on plain STM32 MCUs and doesn't understand GPT/eMMC layouts. The Partitions panel above is the correct (and only) path for MPU targets.

## 🔌 4. Connecting after a flash

1. Flip SW1 to `1/1`, power-cycle.
2. **Serial console** (works immediately, no network needed): the ST-Link's virtual COM port shows up as `/dev/ttyACM0` on the host.
   ```bash
   picocom -b 115200 /dev/ttyACM0   # or minicom/screen, 115200 8N1, no flow control
   ```
   This confirms the board booted and lets you watch kernel/systemd logs, but **you cannot log in as `root` here** — see §5.
3. **SSH** (the actual way in): connect Ethernet, wait ~10-20s for DHCP + Avahi, then:
   ```bash
   ssh root@stm32mp1.local
   ```

4. **Cloud identity:** nothing to do after a normal `make flash-hw`, because
   `/usr/local` is kept (§2). Only on a brand-new board or after
   `FULL_FLASH=1` is cloud sync off until you run `make restore-userfs`, or
   provision it from scratch:
   ```bash
   CERTS_DIR=certs/aws tools/mqtt-dev-broker/provision_board.sh stm32mp1.local <AWS-endpoint>
   ```
   On first boot, systemd also grows `/` and `/usr/local` to fill their
   partitions (`df -h / /usr/local` should show ~3.8 GB and ~11 GB). Details: [[Cloud-MQTT]].

## 🔐 5. Why serial login fails, and how SSH auth actually works

The hardware build (`yocto_layers/build/conf/local.conf`) explicitly clears `EXTRA_IMAGE_FEATURES`, disabling `debug-tweaks`. On this image, **root has no password at all** — not blank, genuinely locked — so typing `root` + any password (or none) at the `login:` prompt always returns `Login incorrect`. This is intentional hardening, not a bug.

The only way in as root is SSH public-key auth:
* `yocto_layers/meta-universal-controller/recipes-core/ssh-root-key/ssh-root-key.bb` bakes a maintainer public key into `root/.ssh/authorized_keys` at image build time.
* `yocto_layers/meta-universal-controller/recipes-connectivity/openssh/openssh_%.bbappend` forces `PermitRootLogin prohibit-password` in `sshd_config` on hardware builds, so SSH password auth is refused too — key-only, no exceptions.
* Since every reflash writes a fresh rootfs, `sshd` regenerates a new host key on first boot every time. `make flash-hw` clears the old cached entry automatically (§2); doing it manually otherwise is:
  ```bash
  ssh-keygen -f ~/.ssh/known_hosts -R stm32mp1.local
  ```

## 🧾 6. Verifying the board is running what you actually built

The login banner (`Poky ... 5.0.18`) is just the distro version and won't change build-to-build. The reliable way to prove it is checksumming a partition against your local build artifact — but **not `rootfs`**: it's mounted `rw` (`/proc/mounts` shows `rw,relatime`) and gets written to on every single boot (`/etc/machine-id`, the SSH host key, logs), so it diverges from the pristine build the moment the board boots even once. That's a dead end, not a typo to fix.

Use **`bootfs`** instead (kernel `Image` + device trees) — U-Boot reads it directly from the raw partition, Linux userspace never mounts `/boot` (it's empty on target), so it stays byte-identical to what you flashed:

```bash
# Local (from yocto_layers/build/tmp/deploy/images/stm32mp1/):
sha256sum universal-controller-image-stm32mp1.splitted-bootfs.ext4

# On the board — the eMMC is /dev/mmcblk1 on the DK2, and its GPT partitions are
# already exposed as separate device nodes (check with `cat /proc/partitions`,
# lsblk isn't installed on this image). bootfs is mmcblk1p8, sized exactly
# 65536 1024-byte blocks — matches the local .ext4 size exactly, no offset math needed:
ssh root@stm32mp1.local "dd if=/dev/mmcblk1p8 bs=1024 count=65536 status=none | sha256sum"
```
A match is byte-for-byte proof for the boot chain. A quicker (non-conclusive) sanity check is comparing `uname -a`'s kernel build timestamp against when you last ran `bitbake`.

## 🧯 Troubleshooting quick reference

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `No STM32 target found`, `Error activating device IO` | Leftover from a UART/ST-Link connection attempt before the board enumerated over USB DFU | Ignore if a later `Device ID 0x500` / `Connected` line follows in the log |
| `Erasing & Programming` tab greyed out | Expected for STM32MP1 — that tab is MCU-only | Use the Partitions panel instead |
| `Error: File does not exist: .../arm-trusted-firmware/tf-a-...stm32` | Binaries path pointed at the `.tsv`'s own folder instead of `images/stm32mp1` | See §3 step 3 |
| `stm32mp1 login: root` → `Login incorrect` | Root has no password on hardware builds by design | Use SSH with the baked-in key instead (§5) |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` on `ssh` | Every reflash regenerates the board's SSH host key | `make flash-hw` does this automatically now; otherwise `ssh-keygen -R stm32mp1.local` |
| `dd: failed to open '/dev/mmcblk2'` | Wrong eMMC device name assumed | On the DK2 it's `/dev/mmcblk1` — confirm with `cat /proc/partitions` on target (no `lsblk` on this image) |
| Checksum of `rootfs` partition never matches the local `.ext4` | `rootfs` is mounted `rw` and mutates every boot (`machine-id`, SSH host key, logs) | Checksum `bootfs` instead (§6) — it's never mounted by Linux, so it stays static |
| UI shows "not connected" / LED button returns an M4 error after boot | M4 firmware not running | `systemctl status m4-firmware` on the board; `cat /sys/class/remoteproc/remoteproc0/state` should say `running` (see [[M4-Firmware]]) |
| `ssh: Could not resolve hostname stm32mp1.local` | mDNS didn't resolve (client-side `nss-mdns` missing, or board not on network yet) | Check Ethernet link, or find the IP via router DHCP leases / `arp-scan --localnet` |
