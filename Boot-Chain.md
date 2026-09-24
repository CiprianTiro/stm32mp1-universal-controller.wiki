# DK2 Boot Chain: Flashing vs. Network Boot

## 🔍 Two ways onto the board

TFTP is **not** a flashing mechanism — U-Boot has to already be running on the board before it can fetch anything over the network, so a bootloader has to land on the board's own storage first, by a separate one-time step.

* **Flash once:** write TF-A + U-Boot + kernel + rootfs to the board's storage — a microSD card via `dd`/`bmaptool`, or onboard eMMC via USB DFU + STM32CubeProgrammer (full step-by-step: [[Flashing-Guide]]). Persists across power cycles.
* **Network boot, on demand** (Sprint 2 - Task 5, [#7](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/7), full procedure: [[Network-Boot]]): once a bootloader already exists on the board, `make netboot` tells U-Boot, for that one boot only, to fetch the kernel + dtb over TFTP and mount the rootfs over NFS from the host — entirely in RAM, nothing saved to the board's environment. Every rebuild just updates files on the host, and any normal power-cycle in between boots eMMC production, unaffected.

Order matters: **flash once → confirm a serial login prompt → switch to network boot** for the rest of development.

## 🗺️ Startup routine

```mermaid
graph TD
    Host1["💻 Host: Yocto build"] -->|"dd/bmaptool (SD) or\nUSB DFU + STM32CubeProgrammer (eMMC)"| Storage["💾 Board Storage\nmicroSD / eMMC"]

    Power["🔌 Power On"] --> BootROM["BootROM\nfixed boot-pin scan"]
    Storage -.->|"supplies TF-A + U-Boot + env"| BootROM
    BootROM --> TFA["TF-A — FSBL\nDDR init, secure boot"]
    TFA --> UBoot["U-Boot — SSBL\nreads saved env: bootcmd"]

    UBoot -->|"bootcmd = local"| Local["Local Boot\nmount rootfs from storage"]
    Storage -.->|"rootfs partition"| Local

    UBoot -.->|"run netboot (RAM only,\nbootcmd untouched)"| Net["Network Boot\nDHCP → TFTP + NFS"]
    HostNet["💻 Host: tftpd-hpa +\nnfs-kernel-server"] -.->|"Image + dtb (TFTP)\nrootfs rw (NFS)"| Net

    Local --> Kernel["Linux Kernel\nImage + dtb in RAM"]
    Net -.-> Kernel
    Kernel --> Systemd["systemd init"]

    Systemd --> Sshd["sshd\nkey-only root ✅"]
    Systemd -.-> Backend["backend_daemon\nRust + Tokio"]
    Systemd -.-> Remoteproc["remoteproc →\nM4 firmware"]
    Backend <-.->|"RPMsg / OpenAMP"| Remoteproc

    classDef done fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b1b1b;
    classDef planned fill:#f5f5f5,stroke:#757575,stroke-width:1.5px,stroke-dasharray:5 5,color:#1b1b1b;
    classDef netboot fill:#fff3e0,stroke:#e65100,stroke-width:2px,stroke-dasharray:5 5,color:#1b1b1b;

    class Sshd done;
    class Backend,Remoteproc planned;
    class Net,HostNet netboot;
```

**Legend:** green = working today (ST's stock boot chain, plus key-only root SSH). Grey dashed = planned Rust/M4 work, not yet built ([#10](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/10), [#11](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/11), [#12](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/12)). Orange dashed = the network-boot path ([#7](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/7)) — note it never touches board storage; only `BootROM` → `TF-A` → `U-Boot` do, which is exactly why TFTP can't be the initial flashing step.

## 🔐 Application layer: startup, isolation, and trust

**It does not start from U-Boot.** U-Boot's job ends the moment it jumps to the kernel — it has no concept of userspace. The real chain is:

```
U-Boot → kernel boots → kernel execs PID 1 (systemd) → systemd starts units in dependency order → the app is one of those units
```

`backend_daemon` and the Slint UI each get packaged with their own systemd `.service` unit by their bitbake recipe ([#10](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/10), [#12](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/12)), `WantedBy=multi-user.target` (or the graphical equivalent), so they launch automatically every boot with no manual step. The same goes for the Cortex-M4: `m4-firmware.service` loads and starts the Zephyr firmware via `remoteproc` before `backend_daemon` comes up ([[M4-Firmware]]).

**"Is the app the only process running?"** No — and that's not the right goal on Linux. There's always a real process tree underneath: kernel threads, `systemd`, `journald`, `udevd`, `sshd`. Trying to force a single process fights the OS, which is exactly why the M4 side runs a bare RTOS instead for genuine single-purpose determinism. The actual goal is **minimal, not singular**: no unused daemons, nothing else drawing to `/dev/fb0`, no `getty` competing for the display — the app is the only thing the *user* sees, even though the OS underneath is doing its normal thing quietly.

**Layers protecting it, since there's no single answer to "not hacked":**

| Layer | What it does | Status |
| :--- | :--- | :--- |
| Minimal image + key-only SSH | Shrinks attack surface; no `debug-tweaks`, no password root | ✅ Done |
| Systemd sandboxing | App unit runs as a dedicated non-root user with `NoNewPrivileges=true`, `ProtectSystem=strict`, `ProtectHome=true`, `PrivateTmp=true`, a trimmed `CapabilityBoundingSet=` (only `/dev/rpmsgX` / `/dev/fb0` via udev group rules) | Planned with [#10](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/10) |
| RAUC bundle signing | Update channel itself is untrusted unless signed with the trusted key | Planned, [#16](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/16) |
| Verified (secure) boot | BootROM → TF-A → U-Boot → kernel each verify the next stage's signature against an OTP-fused root of trust; **provisioning OTP fuses is irreversible per board** | Planned, [#18](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/18) |
| Read-only rootfs | Root mounts read-only with a small writable overlay for logs/state, so nothing persists across reboot even if something got in | Planned, [#18](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/18) |

## ⏱️ From power-on to the UI (#59)

What the screen shows, and why:

| Kernel time | Screen | What's happening |
|---|---|---|
| (before 0) | **Welcome image** (house icon, "Universal Controller", "Starting…") | U-Boot shows `splash_portrait.bmp` from bootfs as the boot menu's background. |
| 0 – ~11.7 s | same image | The kernel keeps U-Boot's framebuffer through a stand-in driver, **simpledrm** (`/dev/fb0` = `simpledrmdrmfb`), so the picture stays up. |
| ~11.7 s | same picture **+ moving dots** | udev loads the real display driver (**stm**, `stmdrmfb`), which resets the panel and replaces `/dev/fb0`. The UI, already running and waiting for exactly this, draws its welcome screen within ~0.1 s. |
| ~15 s | normal screen | backend_daemon answers the UI's WebSocket. |

The boot image has no dots on purpose: a picture can't animate, and dots
that stand still for 10 s look like a frozen boot. They appear, already
moving, when the UI takes over.

**Measured on the DK2 (normal reboot), before → after #59:**

| | Before | After |
|---|---|---|
| Kernel | 5.4 s | 3.2 s (`quiet`) |
| UI on screen | 22.0 s | **11.7 s** |
| Backend ready | 21.7 s | 14.8 s |
| Boot finished | 22.5 s | 15.9 s |

**What changed, and where:**
- **Welcome image:** `tools/welcome/make_welcome.py` draws the design once
  (Pillow): the BMPs for U-Boot (`meta-universal-controller/recipes-bsp/u-boot/
  u-boot-stm32mp-splash/`, installed through a `.bbappend` in place of ST's
  logo) and `welcome.png` for the UI. Change the design there, never by
  editing the images.
- **Boot menu wait 2 s → 1 s** (`stm32mp-extlinux.bbappend`,
  `UBOOT_EXTLINUX_TIMEOUT = "1"`, in tenths of a second, rounded up to whole
  seconds). ⚠️ **Never `0`:** the menu has a `menu title`, which makes U-Boot
  treat it as interactive, and a timeout of 0 then means *wait for input
  forever*, so the board would only boot with someone at the serial console.
- **`quiet`** on the kernel command line: boot messages no longer go out over
  the 115200-baud serial console (the kernel waits for each line).
  `dmesg`/`journalctl -k` still have every line.
- **ui-layer starts first thing** (`DefaultDependencies=no`), not after the
  whole base system. It needs neither `/usr/local` nor the network: it waits
  for the real display driver itself and keeps retrying the touch panel and
  the backend. See [[UI-Layer]].
- **ofono and rpcbind** (telephony, NFS helper) are still installed but no
  longer started (`SYSTEMD_AUTO_ENABLE = "disable"` bbappends); LTE (#55)
  can switch ofono back on.

**The first boot after a flash is slow on purpose:** systemd-growfs grows
the freshly flashed rootfs (~150 MB) to the whole 4 GB partition. That took
36 s and held up `/usr/local`, so the backend came up at ~49 s. It's a
one-time cost. Compare reboots with reboots.

### Gotcha: ST's partition splitter kept deleted files in the image

Found while disabling ofono/rpcbind: they kept starting. ST's
`image_types-stsplitpartitions.bbclass` copies the finished rootfs into
`${WORKDIR}/splitted_rootfs` with `cp -ar`, and that folder is **never
emptied between builds**. New files arrive, but anything *removed* from the
image stays there and keeps being flashed (here: the old "enable" links).
Fixed in `universal-controller-image.bb` with
`do_image_stsplitpartitions[cleandirs]`, which empties the `splitted_*`
folders before every image. If a removed file ever "comes back" on the
board, check the flashed image rather than the rootfs folder:
`debugfs -R "ls -l /path" .../universal-controller-image-stm32mp1.splitted-rootfs.ext4`.

## 🏁 First-boot sequence, step by step

1. **Build.** `./run_build.sh hardware` produces TF-A, U-Boot, the FIP, kernel `Image`, device trees (including `stm32mp157f-dk2.dtb`), the rootfs, and a FlashLayout `.tsv`.
2. **Flash once.** Write the SD card image with `dd`/`bmaptool`, or `make flash-hw` over USB DFU for eMMC — see [[Flashing-Guide]] for the full procedure, boot-switch table, and common errors.
3. **First boot.** BootROM → TF-A → U-Boot (local `bootcmd`) → kernel → systemd. Confirm a login prompt over the serial debug port — [#6](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/6)'s remaining DoD. Note: root has no console password by design ([[Flashing-Guide]] §5) — the serial console is for watching boot logs, not logging in.
4. **Verify SSH.** Confirm key-only root login over the network works and password auth is rejected — [#8](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/8).
5. **Switch to network boot.** Set up TFTP/NFS on the host once, then run `make netboot` after any rebuild to boot it over the LAN instead of reflashing — [#7](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/7), step-by-step in [[Network-Boot]].
