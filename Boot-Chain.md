# DK2 Boot Chain: Flashing vs. Network Boot

## 🔍 Two ways onto the board

TFTP is **not** a flashing mechanism — U-Boot has to already be running on the board before it can fetch anything over the network, so a bootloader has to land on the board's own storage first, by a separate one-time step.

* **Flash once:** write TF-A + U-Boot + kernel + rootfs to the board's storage — a microSD card via `dd`/`bmaptool`, or onboard eMMC via USB DFU + STM32CubeProgrammer. Persists across power cycles.
* **Network boot, every boot** (Sprint 2 - Task 5, [#7](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/7)): once a bootloader already exists on the board, reconfigure U-Boot's saved environment *once* to fetch the kernel + dtb over TFTP and mount the rootfs over NFS from the host. Nothing is written to the board's storage again — every rebuild just updates files on the host.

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

    UBoot -.->|"bootcmd = netboot"| Net["Network Boot\nDHCP → TFTP + NFS"]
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

## 🏁 First-boot sequence, step by step

1. **Build.** `./run_build.sh hardware` produces TF-A, U-Boot, the FIP, kernel `Image`, device trees (including `stm32mp157f-dk2.dtb`), the rootfs, and a FlashLayout `.tsv`.
2. **Flash once.** Write the SD card image with `dd`/`bmaptool`, or use STM32CubeProgrammer over USB DFU for eMMC.
3. **First boot.** BootROM → TF-A → U-Boot (local `bootcmd`) → kernel → systemd. Confirm a login prompt over the serial debug port — [#6](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/6)'s remaining DoD.
4. **Verify SSH.** Confirm key-only root login over the network works and password auth is rejected — [#8](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/8).
5. **Switch to network boot.** Set up TFTP/NFS on the host and reconfigure U-Boot's env once, so every later rebuild skips re-flashing entirely — [#7](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/7).
