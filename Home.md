# Project Overview: Embedded Control Hub

## 🎯 1. Project Goals and Motivation
This project focuses on the development of an Hardware Controller utilizing an Asymmetric Multiprocessing (AMP) architecture. Built upon the STM32MP157F-DK2, the system bridges application-level operations with real-time edge processing.

The core motivation is to aggregate fragmented hardware control units into a single consolidated system-on-module (SoM) solution capable of local user interaction, low-latency mobile orchestration, secure cloud telemetry synchronization, and bulletproof field updates.

### Key Engineering Pillars
* **Deterministic Real-Time Control:** The ARM Cortex-M4 coprocessor operates independently to handle low-level device drivers, high-speed sensor polling, and critical safety logic without interference from OS scheduling delays.
* **Rich Application Interface:** The dual-core ARM Cortex-A7 cluster hosts a custom embedded Linux distribution providing a localized Graphical User Interface (GUI) and network communication stacks.
* **Robust Cloud & Mobile Connectivity:** Integration of highly scalable WebSocket servers for immediate local mobile control, alongside enterprise MQTT clients for remote cloud state tracking ("Device Twins").
* **High Availability & Fault Tolerance:** Implementation of an isolated, cryptographic A/B system partition layout to guarantee safe, remote Over-The-Air (OTA) firmware deployment without the risk of field bricking.

### System Design Architecture
```mermaid
graph TD
    %% Controlled top-to-bottom layout to fit within strict narrow boundaries
    
    %% --- EXTERNAL NETWORKS SECTION ---
    subgraph Net ["☁️ External Network Interfaces"]
        Cloud["Cloud IoT Infrastructure<br>(AWS/Azure Core / RAUC Deployer)"]
        Mobile["📱 Mobile Application (Flutter)<br>(Low-Latency Controller)"]
    end

    %% --- CORTEX-A7 SUBSYSTEM ---
    subgraph A7 ["💻 Cortex-A7 Cluster (OpenSTLinux)"]
        direction TB
        OTA["🔒 RAUC Update Daemon"]
        WS["🌐 Axum WebSocket Engine"]
        UI["📺 Slint GUI Framebuffer"]
    end

    %% --- INTER-PROCESSOR BRIDGE ---
    IPC["🔄 OpenAMP / RPMsg IPC Layer<br>(Shared Memory /dev/ nodes)"]

    %% --- CORTEX-M4 SUBSYSTEM ---
    subgraph M4 ["⚡ Cortex-M4 Coprocessor (C)"]
        M4_Logic["🔌 Hardware Drivers & Real-Time Safety Logic"]
    end

    %% --- INTERACTION ROUTING ---
    Cloud <===> |"MQTT / HTTPS"| OTA
    Mobile <===> |"Wi-Fi / BLE"| WS
    
    OTA --- WS --- UI
    UI <===> IPC
    IPC <===> M4_Logic

    %% --- CLEAN INDUSTRIAL COLOR SCHEME ---
    classDef default font-family:'Segoe UI',Arial,sans-serif,font-size:12px;
    
    style Net fill:#fafafa,stroke:#90a4ae,stroke-width:2px;
    style A7 fill:#fff3e0,stroke:#e65100,stroke-width:2px;
    style M4 fill:#efebe9,stroke:#5d4037,stroke-width:2px;
    style IPC fill:#eceff1,stroke:#37474f,stroke-width:1.5px;
```

## 🛠️ 2. Target Build System
* **Build System:** Yocto Project
* **Layer Ecosystem:** STMicroelectronics' official **OpenSTLinux** distribution ecosystem (`meta-st-stm32mp`). 
* **Rationale:** Since this is a production-intent real project requiring complex asymmetric multiprocessing (AMP) driver configurations, native hardware acceleration for graphics, and secure system updating infrastructure, Buildroot's flat layout is insufficient. Yocto provides the robust customization needed for building enterprise-grade, deterministic board support packages (BSPs).

---

## 📟 3. Hardware Platform Selected
* **Platform:** STMicroelectronics STM32MP157F-DK2 Discovery Kit.
* **Architecture:** Dual-core ARM Cortex-A7 (running at 800 MHz) + ARM Cortex-M4 dedicated coprocessor (running at 209 MHz).
* **Peripherals Utilized:** Onboard MIPI DSI display, Wi-Fi/Bluetooth module, Ethernet port, hardware crypto accelerators, and standard IO expansions (SPI, I2C, UART, PWM) routed exclusively to the M4 core.
* **Build System Support:** Fully supported out of the box by ST's upstream BSP layers. Reference hardware parameters can be audited via the [ST STM32MP157F-DK2 Official Documentation](https://www.st.com/en/evaluation-tools/stm32mp157f-dk2.html).

---

## 🔄 Coprocessor Software Strategy: Zephyr RTOS

**Updated 2026-09-22:** the Cortex-M4 software stack is built directly on **Zephyr RTOS** from the start, using Zephyr's native Device Tree configuration, unified driver model, and OpenAMP/rpmsg sample support ([#11](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/11)) — not the originally-planned two-phase FreeRTOS-prototype-then-Zephyr-migration path (the earlier migration task, [#17](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/17), is now closed as superseded).

**Rationale:** bringing up the OpenAMP/RPMsg inter-processor link is the hardest, least-familiar part of the AMP side — doing that work once, directly on Zephyr, avoids repeating it after a later migration. The tradeoff accepted: ST's first-party FreeRTOS + HAL + STM32CubeMX reference examples for this exact board are more thoroughly documented than Zephyr's STM32MP1 support, so this path leans more on Zephyr's own upstream OpenAMP samples rather than board-specific vendor examples.

Hello World (#11) and RPMsg IPC (#12) are both verified working on real hardware — build/deploy commands, the `remoteproc` boot mechanism, the RPMsg protocol and device discovery, the threading model, and two real bugs (a device-tree gotcha and a silent IPM-payload rejection) that each cost a full rebuild cycle: [[M4-Firmware]].

---

## 📂 4. Open Source Projects & Packages Intended for Use
To accelerate deployment while maintaining strict security and memory-safety standards, the following open-source frameworks will be integrated via custom BitBake recipes:
* **[RAUC (Robust Auto-Update Controller)](https://github.com/rauc/rauc):** An integrated client-side system update daemon designed specifically for embedded Linux setups requiring rock-solid, A/B partition rolling updates.
* **[Tokio Async Runtime (Rust)](https://github.com/tokio-rs/tokio):** A performance-focused, asynchronous event-driven platform for the Rust programming language, utilized to drive our concurrent backend worker daemons on the Cortex-A7.
* **[Axum / Tungstenite (Rust)](https://github.com/tokio-rs/axum):** Lightweight, high-throughput networking crates used to stand up the local WebSocket interface handling real-time mobile application traffic.
* **[Rumqttc (Rust)](https://github.com/bytebeamio/rumqttc):** A robust, memory-safe MQTT client implementation used for synchronization with Cloud IoT core device twins.

---

## 📝 5. Previous Course Content & Assignment Integration
While this implementation is scaled as an enterprise controller, it applies core competencies built across previous course units:
* **Custom Character Driver Subsystem:** Integrating previous course design paradigms to instantiate virtual character drivers (`/dev/`) within userspace to handle low-level device configuration buffers.
* **Advanced Memory Structures & Ring Buffers:** Leveraging localized circular lock-free queues to capture high-throughput device logging information without blocking asynchronous operations.
* **Systemd Lifecycle Control:** Authoring robust systemd service unit configurations to control init sequences, boot priorities, and automated fault recovery states for the local server and interface daemons.

---

## 🚀 6. New Content
Besides the already given information, the following technologies outside the standard syllabus boundaries will be engineered:
* **Asymmetric Multiprocessing (AMP) Lifecycle Framework:** Utilizing Linux's kernel-level `remoteproc` driver mechanism along with the `OpenAMP` runtime library to safely load, start, and manage firmware running on the isolated Cortex-M4 coprocessor.
* **RPMsg Inter-Processor Communication (IPC):** Developing a custom communication serialization protocol built over virtualized ring buffers (`VirtIO`) to allow lock-free communication between Linux userspace and raw hardware execution lines.
* **Redundant A/B Partition Layout with U-Boot Integration:** Writing custom partition layouts to split storage media (eMMC/MicroSD) into isolated boot configurations (`slot A` and `slot B`). This allows safe field operating system switches controlled directly by U-Boot fallback scripts.

---

## 🗄️ 7. Source Code & Repository Organization
To maintain a clean tracking environment for development, all project elements are unified under a mono-repository structure with distinct subdirectories mapping to the hardware's heterogeneous architecture:

* **Main Repository (Build Hub & Documentation):** `https://github.com/CiprianTiro/stm32mp1-universal-controller`
  * This repository hosts the master documentation Wiki, issue tracking, and the system software stacks.
* **Directory Structural Layout:**
  * `yocto_layers/` : Contains custom bitbake recipes, network configurations, and the toolchain recipes required to compile Rust binaries (`meta-rust`) for the target Cortex-A7 architecture.
  * `firmware_m4/` : Contains the Cortex-M4 coprocessor workspace implemented in **C** (Zephyr RTOS drivers and OpenAMP configuration endpoints).
  * `linux_a7/` : Contains the application layer running on embedded Linux.
    * `linux_a7/backend_daemon/` : Written in **Rust**. The central engine controlling data orchestration, OpenAMP `/dev/` node polling, the WebSocket server, and cloud connectivity lines.
    * `linux_a7/ui_layer/` : Embedded user interface utilizing the **Slint (Rust)** framework running directly over the Linux framebuffer (`/dev/fb0`) for maximum memory safety and low-overhead performance.
* **Project Tracking Board Platform:** `https://github.com/users/CiprianTiro/projects/1/views/1`
  * Hosted at the user profile level to manage agile sprints, milestones, and issues seamlessly.

---

## 👥 8. Team Members and High-Level Roles
* **[Ciprian Tironeac] - Lead Embedded Systems Engineer:** Responsible for the complete end-to-end implementation of the project scope. This includes custom Yocto BSP layer compilation, configuring the dual-core OpenAMP IPC interface, designing the local user interface, spinning up the backend Rust WebSocket architecture, and managing the project's Agile lifecycle delivery parameters.

---

## 🗓️ 9. Project Tracking
* **Master Schedule & Roadmap** (Sprints 1-9, all issues, dependency graph): [[Project-Schedule]]
* **A7 Software Architecture (process split, actor-based state, local IPC design):** [[A7-Software-Architecture]]
* **M4 Firmware** (Zephyr RTOS, `make flash-m4`, boot-time start, RPMsg LED protocol, threading model, debugging): [[M4-Firmware]]
* **Security Plan** (defense in depth, CRC vs. signatures, what's done and which issue delivers the rest): [[Security-Plan]]
* **Cloud Sync: MQTT** (mTLS per-device certificates, AWS Device Shadow shape, dev Mosquitto broker, provisioning, outage behaviour, the "deaf after outage" bug): [[Cloud-MQTT]]
* **UI Layer** (#95 home screen: clock, scene and filter chips, device tiles, controls page, favourites, bottom bar; Slint on DRM/KMS, HDMI monitor takes over at 720p, layouts per screen size, mouse/keyboard, `make deploy-ui`, why it uses a newer Rust than Yocto's, bugs found on hardware): [[UI-Layer]]
* **Debugging `backend-daemon`** (status/logs, `ps` on BusyBox, checking CPU core, memory mapping): [[Debugging-Backend-Daemon]]
* **DK2 Boot Chain (flashing vs. network boot):** [[Boot-Chain]]
* **Device Model and Protocol v2** (capabilities, validation, the WebSocket API the app uses, AWS shadow format, migration): [[Device-Model]]
* **Mobile App** (#48: Flutter for iPhone and Android, finding and pairing with the hub, every device type, the wizard with vendor logins, scenes and automations, building for iPhone, tests): [[Mobile-App]]
* **Wall Panel** (#106: the UI on a second screen as a paired LAN client, pairing by comparing the certificate, what a panel hides, mDNS, trying it on the DK2): [[Wall-Panel]]
* **Local Security** (pairing with code/QR, per-client keys, `wss://`, certificate pinning, Remove): [[Local-Security]]
* **Device Templates** (#40: template format, setup step types, adapters, the backend-driven wizard, secrets): [[Device-Templates]]
* **Hub Device Services** (#72: the local MQTT broker with per-device logins, the generic MQTT adapter for Tasmota/WLED, webhooks, WiZ pushes, battery devices, "new device waiting"): [[Hub-Device-Services]]
* **Scenes and Automations** (#47: scenes, triggers/conditions/steps, loop protection, sunrise/sunset, the log, the touchscreen editor, running scenes from the cloud): [[Automations]]
* **Vendor Accounts** (#74: signing in once, saved accounts, Roborock vacuum + map, EZVIZ cloud plugs, Tapo camera settings, native Rust decision): [[Vendor-Accounts]]
* **Cameras** (#43: RTSP/ONVIF and ESP32-CAM, pictures from key frames, live video on the hub's screen with measured CPU, pan/tilt, motion): [[Cameras]]
* **Device Catalog** (what WiFi/LAN devices the hub can talk to, the six setup patterns, local vs cloud, test devices, adapter priority): [[Device-Catalog]]
* **IR Blaster** (#42: add it, teach buttons; firmware, protocol, pairing and mutual TLS, testing, what's left): [[IR-Blaster]]
* **Room Sensor** (#86: temperature/humidity add-on, which chip is on the board (a "GY-SHT21" that was an HDC1080), keeping it cool, the firmware shared with the IR blaster): [[Room-Sensor]]
* **IR LED Strips** (#85: an IR strip as a light: switch, colour chips, brightness steps, colour order; replacing its controller with ESP32 + WLED): [[IR-LED-Strips]]
* **IR Blaster Hardware** (#42: ESP32-S3 breadboard schematic, parts, which leg is which, checks before power-up): [[IR-Blaster-Hardware]]
* **Design System** (design tokens in `tokens.json`, light/dark/auto + accent + density presets, the hub's time zone, what the Flutter app must match): [[Design-System]]
* **Hardening** (services as their own users, systemd sandboxing and scores, nftables firewall, production image without SSH, `make audit`, the re-test checklist): [[Hardening]]
* **Network and WiFi** (Ethernet/WiFi fallback, WiFi setup on the touchscreen, WiFi country, where the password lives): [[Network-and-WiFi]]
* **Flashing Procedure (step-by-step, `make build-hw` + `make flash-hw`, troubleshooting):** [[Flashing-Guide]]
* **Network Boot (TFTP/NFS dev loop, `make netboot`):** [[Network-Boot]]
* **Live Agile Kanban Board:** [Agile Sprint Kanban Platform](https://github.com/users/CiprianTiro/projects/1)
    * *Note: Please ensure you are logged into GitHub to view the project tracking pipelines across Sprint 1, 2, and 3 deliverables.*