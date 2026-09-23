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

## 🏁 First-boot sequence, step by step

1. **Build.** `./run_build.sh hardware` produces TF-A, U-Boot, the FIP, kernel `Image`, device trees (including `stm32mp157f-dk2.dtb`), the rootfs, and a FlashLayout `.tsv`.
2. **Flash once.** Write the SD card image with `dd`/`bmaptool`, or `make flash-hw` over USB DFU for eMMC — see [[Flashing-Guide]] for the full procedure, boot-switch table, and common errors.
3. **First boot.** BootROM → TF-A → U-Boot (local `bootcmd`) → kernel → systemd. Confirm a login prompt over the serial debug port — [#6](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/6)'s remaining DoD. Note: root has no console password by design ([[Flashing-Guide]] §5) — the serial console is for watching boot logs, not logging in.
4. **Verify SSH.** Confirm key-only root login over the network works and password auth is rejected — [#8](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/8).
5. **Switch to network boot.** Set up TFTP/NFS on the host once, then run `make netboot` after any rebuild to boot it over the LAN instead of reflashing — [#7](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/7), step-by-step in [[Network-Boot]].
