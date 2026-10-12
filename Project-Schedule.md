# Project Schedule & Sprint Milestones

Status as of 2026-10-12. Every task is a GitHub issue with its own Definition
of Done; this page is the map. The agreed order of everything still open is in
**[Order of the remaining work](#-order-of-the-remaining-work)** below. There is **no fixed deadline**: the roadmap
(Sprints 4-9) is planned to be done properly rather than fast.

## 🗺️ Overview

| Sprint | Theme | Status |
| :--- | :--- | :--- |
| **1** | Yocto base image, QEMU, test automation, custom layer, key-only SSH | ✅ Done |
| **2** | Network boot, Rust toolchain, `backend_daemon` skeleton, M4 on Zephyr, RPMsg | ✅ Done |
| **3** | WebSocket server, Slint touchscreen UI, cloud MQTT (AWS IoT, mTLS, shadows), health telemetry | 🟡 Mostly done: RAUC (#16) and verified boot (#18) open |
| **4** | Foundation: persistent devices, device model, LAN security, network setup, hardening | ✅ Done |
| **5** | UI base: any screen size, design system | ✅ Done |
| **6** | Adding devices: wizard + templates, M4 relays/LED strips, ESP32 IR blaster, camera, TV, vacuum, Zigbee, automations | 🟡 Mostly done: M4 relays (#41) and Zigbee (#46) wait for hardware; device follow-ups open |
| **7** | Flutter mobile app: LAN, then remote via AWS; Raspberry Pi wall panel | 🟡 In progress: app written, being brought into the repo |
| **8** | Security & maintenance: OP-TEE secrets, signed M4 firmware, threat model, backup, closing the chip | 🔴 Not started |
| **9** | Mobile-data uplink (LTE) + isolated device hotspot | 🔴 Not started |

## ✅ Sprints 1-3: done

| Issue | Task | Closed |
| :--- | :--- | :--- |
| [#1](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/1) | Base Yocto layer environment for the STM32MP157F-DK2 | 2026-06-01 |
| [#2](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/2) | OS image on QEMU | 2026-06-01 |
| [#3](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/3) | Automated local test execution | 2026-09-17 |
| [#6](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/6) | Custom software-defined layer | 2026-09-21 |
| [#7](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/7) | Network boot (TFTP + NFS): [[Network-Boot]] | 2026-09-21 |
| [#8](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/8) | Key-only root SSH on hardware: [[Flashing-Guide]] | 2026-09-21 |
| [#9](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/9) | meta-rust + Cortex-A7 cross toolchain | 2026-09-21 |
| [#10](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/10) | `backend_daemon` skeleton (Tokio + systemd) | 2026-09-22 |
| [#11](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/11) | M4 Hello World on Zephyr: [[M4-Firmware]] | 2026-09-22 |
| [#12](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/12) | RPMsg IPC between A7 and M4 | 2026-09-22 |
| [#13](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/13) | Axum WebSocket server | 2026-09-22 |
| [#15](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/15) | rumqttc MQTT client | 2026-09-22 |
| [#17](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/17) | Zephyr instead of FreeRTOS (superseded: Zephyr from the start) | 2026-09-22 |
| [#14](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/14) | Slint GUI on `/dev/fb0`: [[UI-Layer]] | 2026-09-23 |
| [#26](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/26) | Production MQTT: AWS IoT Core, mTLS, device shadow: [[Cloud-MQTT]] | 2026-09-23 |
| [#29](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/29) | Health telemetry + CloudWatch dashboard: [[Cloud-MQTT]] | 2026-09-23 |
| [#31](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/31) | One named shadow per device (list/delete devices from AWS) | 2026-09-23 |

Still open from Sprint 3 (they fit best alongside Sprint 8):
- [#16](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/16) RAUC A/B partition layout + OTA update verification
- [#18](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/18) Verified boot + read-only rootfs (open-mode secure boot, dm-verity; see its scope comment)

## 🧱 Sprint 4: Foundation

Everything later builds on these.

| Issue | Task |
| :--- | :--- |
| [#33](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/33) | Persistent device registry on `/usr/local` (power-loss safe, checksum + fallback copy) |
| [#34](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/34) | Capability-based device model + WebSocket protocol v2 |
| [#35](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/35) | LAN pairing, authentication, encrypted local connections (`wss`) |
| [#36](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/36) | Network setup without internet: WiFi client, setup hotspot, BLE provisioning |
| [#37](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/37) | Daemon and OS hardening (least privilege, firewall, audits) |

## 🎨 Sprint 5: UI base

Before many screens exist, so nothing gets built twice.

| Issue | Task |
| :--- | :--- |
| [#38](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/38) | Responsive UI for any screen size (touchscreen, HDMI monitor) |
| [#39](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/39) | Design system and theme presets |

## ➕ Sprint 6: Adding devices

| Issue | Task |
| :--- | :--- |
| [#40](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/40) | **Add-device wizard framework and device templates** (the core of this sprint) |
| [#41](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/41) | M4 I/O ports: relays and LED strips on a fixed pinout |
| [#42](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/42) | ESP32 IR blaster add-on (firmware, secure pairing, IR code library) |
| [#43](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/43) | Camera template (RTSP / Tapo) within the hub's CPU budget |
| [#44](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/44) | TV template (LG webOS; extensible) |
| [#45](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/45) | Robot vacuum template (Roborock / Xiaomi) |
| [#46](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/46) | Zigbee via USB coordinator |
| [#47](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/47) | Automations and scenes |

Own hardware first (M4 ports, ESP32 IR blaster): fully under our control, so the
wizard/template framework can be proven before third-party devices.

## 📱 Sprint 7: Mobile app (Flutter)

Flutter was chosen (2026-09-24) over a web app because it can use **Bluetooth**
on both Android and iOS, which enables setting up a brand-new hub from the phone.

| Issue | Task |
| :--- | :--- |
| [#48](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/48) | Flutter app on the LAN: discovery, pairing, control, wizard, BLE setup |
| [#49](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/49) | Remote access via AWS (Cognito user accounts, per-user authorization) |
| [#106](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/106) | Wall panel mode: the touchscreen UI on a second screen, as a paired LAN client |
| [#107](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/107) | Raspberry Pi 3B+ wall panel image (Yocto + meta-raspberrypi, low heat) |

## 🔐 Sprint 8: Security & maintenance

See [[Security-Plan]] for how these fit together.

| Issue | Task |
| :--- | :--- |
| [#50](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/50) | Secrets in OP-TEE secure storage |
| [#51](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/51) | Signed Cortex-M4 firmware verified before loading |
| [#52](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/52) | Threat model, fuzzing, security review |
| [#53](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/53) | Configuration backup and restore |
| [#54](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/54) | Close the device (burn secure-boot keys into OTP): **irreversible, final step** |

## 📶 Sprint 9: Connectivity

| Issue | Task |
| :--- | :--- |
| [#55](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/55) | Mobile-data uplink (prepaid LTE) + isolated device hotspot |

## 🧭 Order of the remaining work

Agreed 2026-10-12. Based on what each issue depends on and what hardware is
already at hand.

**1. Now (no hardware needed, unblocks later work)**
1. [#48](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/48) Flutter app: bring it into the repo, test against the hub, finish.
   First, because [#106](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/106) builds on the same LAN pairing path.
2. [#106](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/106) then [#107](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/107): Raspberry Pi 3B+ wall panel.
3. [#49](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/49) remote access from the app via AWS.
4. [#53](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/53) backup and restore, before the work that reflashes the board a lot ([#16](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/16), [#18](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/18)).

**2. Quick wins, in between (about a day each)**
[#68](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/68) SSH host keys across flashes, [#88](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/88) IR blaster WiFi from the device page,
[#67](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/67) sandbox avahi / wpa_supplicant / bluetooth / hostapd.

**3. Devices already owned**
[#84](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/84) then [#83](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/83) (hearing the original remote, then air conditioners with
state assumed), [#86](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/86) temperature/humidity module (GY-SHT21 + spare ESP32-S3),
[#101](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/101) / [#103](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/103) vendor logins, [#102](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/102) Tapo C200 login (parked; try the
Third-Party Compatibility toggle first), [#71](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/71) WiFi onboarding.

**4. Needs hardware first**
[#41](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/41) relay module + LED strip, [#46](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/46) Zigbee USB coordinator, [#79](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/79) Matter
device then a Thread radio, [#81](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/81) a BLE thermometer, [#80](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/80) a CC1101 board.

**5. Security and updates (late, once features settle)**
[#16](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/16) RAUC → [#18](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/18) verified boot → [#51](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/51) signed M4 firmware →
[#87](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/87) signed IR blaster firmware / secure boot / flash encryption → [#52](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/52) threat model and review.

**6. Last**
[#50](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/50) OP-TEE secrets, [#55](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/55) LTE uplink + device hotspot, and finally
[#54](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/54) burning the secure-boot keys into OTP (**irreversible**).

## 🧩 Dependency path (simplified)

```mermaid
graph LR
    R["#33 registry"] --> C["#34 device model"]
    C --> A["#35 pairing/auth"]
    A --> N["#36 network setup"]
    A --> H["#37 hardening"]
    C --> RESP["#38 responsive UI"] --> T["#39 themes"]
    C --> W["#40 wizard + templates"]
    R --> W
    W --> DEV["#41-#46 devices"]
    C --> AUTO["#47 automations"]
    A --> APP["#48 Flutter app"]
    N --> APP
    W --> APP
    T --> APP
    APP --> REM["#49 remote via AWS"]
    A --> PANEL["#106 panel mode"] --> PI["#107 Pi panel image"]
    RESP --> PANEL
    A --> TEE["#50 OP-TEE secrets"] --> M4S["#51 signed M4 fw"]
    B18["#18 verified boot"] --> M4S
    M4S --> CLOSE["#54 close chip"]
    B16["#16 RAUC"] --> CLOSE
    N --> LTE["#55 LTE + hotspot"]
```
