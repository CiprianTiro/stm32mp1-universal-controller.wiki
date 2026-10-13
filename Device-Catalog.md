# Device Catalog: what the hub can talk to

Which WiFi/LAN devices a hub like this can realistically control, grouped
by **how they're found, how they're paired, and whether they work without
the vendor's cloud**. Written for
[#40](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/40)
(the add-device wizard): the template format is designed against this list,
and every adapter written later starts here. See [[Device-Templates]] for
how a device type is described, and [[Device-Model]] for capabilities.

> Protocol details are from general knowledge, 2026-09. Vendors change them
> (TP-Link and Tuya tightened their local protocols in recent firmware):
> **check the current docs and a real device when writing an adapter.**

## 🧭 The six setup patterns

Every device falls into one of these. The wizard's step types exist to
express them — not the brands.

| # | Pattern | What the user does | Examples |
|---|---|---|---|
| **P1** | Open local API | nothing: it's found on the LAN | WLED, WiZ, LIFX, Roku, Shelly (default), Kasa (old firmware) |
| **P2** | Local credential | types a password set on the device | ONVIF/RTSP cameras (Tapo camera account), Shelly with password, Hikvision, Reolink, ESPHome encryption key |
| **P3** | Confirm on the device | presses a button / accepts a prompt on the device, or reads a code off it | LG/Samsung TV (prompt), Sony / Android TV (PIN on screen), Hue (link button), Nanoleaf (hold power), Roomba (HOME), IKEA Dirigera |
| **P4** | Vendor account, then local | logs in once (email + password, maybe a one-time code); then local control | Tapo camera settings, Roborock/Xiaomi (token), Tuya/Smart Life (local key), Tapo/Kasa plugs (KLAP), Meross, Midea |
| **P5** | Cloud only | logs in; everything goes through the vendor | EZVIZ plugs, Nest, Ring, Arlo, ecobee, tado, Home Connect, LG ThinQ, SmartThings |
| **P6** | Standard ecosystem | scans the device's QR / types its setup code; one adapter covers many brands | **Matter**, HomeKit (HAP) |

**P5 goes against "works without internet"**: last priority, and never the
only way to control something important. **P6 (Matter)** is strategic —
one adapter, hundreds of brands — and big enough for its own issue.

### Status (2026-10-07, after #74)

| Pattern | Framework (wizard, steps, secrets) | Devices working |
|---|---|---|
| **P1** | ✅ | **WLED**, **WiZ** and **Shelly Plug S Gen3** (all verified on real devices). [#75](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/75) ✅ added UDP broadcast + multicast discovery, UDP/TCP helpers and the **generic HTTP adapter**: a simple HTTP device needs only a template (the Shelly has no Rust of its own). Other P1 protocols (LIFX, Yeelight, Govee, old Kasa) need their adapter, on that toolkit |
| **P2** | ✅ (`secret` inputs, `form` step) | **RTSP/ONVIF cameras** (Tapo C200 verified: pictures, live video, pan/tilt, motion), ESP32-CAM; [[Cameras]] |
| **P3** | ✅ (`confirm_on_device`, `code_from_device`, pair again, TLS pinning, Wake-on-LAN) | **LG webOS TV** (verified, OLED48A1) |
| **P4, P5** | ✅ `vendor_login` (email + password, one-time code, pick), saved accounts, Pair again ([#74](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/74)) | **Roborock** S7 (P4, local; map opt-in from the cloud), **EZVIZ T30-10B** (P5, with consumption), **Tapo** camera settings (P4; refused by new firmware, [#102](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/102)); [[Vendor-Accounts]]. OAuth device code: [#101](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/101); Xiaomi token: [#103](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/103) |
| **P6** | – | [#79](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/79): Matter controller, WiFi then Thread |

## 🔌 Connecting over WiFi: the seven questions

The patterns above answer only *how a device is authenticated at setup*.
Reaching **every** WiFi device means answering seven questions — the
template format ([[Device-Templates]]) has a field or step for each answer.

| # | Question | Possible answers |
|---|---|---|
| 1 | **How does it get onto the WiFi?** | already on it (vendor app) · **hotspot provisioning** (the device opens its own hotspot, the hub joins and hands over the WiFi details: Shelly, WLED/ESPHome first boot, Tuya AP mode, Tapo) · **BLE provisioning** (Espressif standard, newer Tapo/Govee) · **SmartConfig / EZ mode** (the WiFi password broadcast in packet sizes — decodable by anyone nearby) · WPS button · set on the device's own menu (TVs) |
| 2 | **How is it found?** | mDNS · SSDP · vendor UDP broadcast · WS-Discovery · **network scan + manufacturer from the MAC** (for devices announcing nothing) · **port probe** (known ports: Tuya 6668, Kasa 9999) · the vendor account's device list · **it announces itself to the hub** · manual IP (always the fallback) |
| 3 | **Who starts the connection?** | hub asks, device answers (HTTP) · hub keeps a connection open (WebSocket, TCP, event stream) · **device connects to the hub** (MQTT to a broker on the hub, webhooks, OCPP) · **device broadcasts its state** (LIFX, Shelly CoIoT) · through the vendor's cloud |
| 4 | **Which protocol?** | HTTP(S)/REST/JSON-RPC/SOAP · WebSocket · raw TCP/UDP · CoAP · MQTT · RTSP/RTP · ONVIF · SIP (doorbells) · Telnet · Modbus TCP · Cast · HomeKit HAP · UPnP/DLNA · SNMP · Wake-on-LAN — adapter internals, served by a shared toolkit |
| 5 | **How does it authenticate?** | none · password / HTTP basic/digest · token typed by the user · confirm on the device / PIN on its screen / button press · key from the vendor cloud · **self-signed TLS** (trust on first use, then pin) · **expiring or revoked access** (re-pair) · vendor login with one-time code · cloud OAuth · captcha (**can't be automated**) |
| 6 | **Is it always awake?** | mains-powered, always there · **battery devices that sleep** (wake, report, sleep: sensors, doorbells — must report to the hub, never "offline" just for sleeping) · **gone when switched off** (TVs, receivers: Wake-on-LAN, IR as fallback) |
| 7 | **What's the network in between?** | same subnet (normal) · **IP address changes** (DHCP: a stable identity is needed) · another subnet/VLAN ("IoT network": no discovery, manual IP) · guest WiFi with client isolation (unreachable) · 2.4 GHz-only devices (matters when provisioning) · the **hub's own WiFi** as a separate device network |

### How each answer gets covered

| # | What | How | When | Test device |
|---|---|---|---|---|
| 1 | Hotspot provisioning | step `provision_softap` (the hub leaves the home WiFi for ~30 s) | [#71](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/71) | WLED/ESPHome first boot |
| 1 | BLE provisioning | step `provision_ble` (Espressif protocol; vendor ones with their adapters) | [#71](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/71) | ESP32 + ESP-IDF example |
| 1 | SmartConfig | step `smartconfig`, only when nothing else exists, with a warning | [#71](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/71) | ESP32 + example |
| 1 | WPS, device menu | `info` step | #40 | – |
| 2 | mDNS, SSDP | discovery service | **#40** | WLED, LG TV |
| 2 | UDP broadcast | same service, from UDP 50191 | **[#75](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/75)** ✅ | WiZ bulb |
| 2 | WS-Discovery | same service | not needed so far: cameras are found by the network scan / port probe ([#73](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/73)) | Tapo camera |
| 2 | Network scan, MAC manufacturer, port probe, re-find by MAC | `network_scan`, `port_probe` ([[Device-Templates]] Discovery) | **[#73](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/73)** ✅ | the LAN: WLED, Shelly, LG TV, Tapo camera seen as TP-Link |
| 2, 3 | Device announces itself / connects to the hub | hub services: MQTT broker, webhook receiver (+ firewall) | [#72](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/72) | WLED over MQTT, Tasmota/ESPHome |
| 3 | Hub → device | per-device adapter task | **#40** | WLED, LG TV |
| 3 | Device broadcasts | multicast listeners (`udp_multicast`) | **[#75](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/75)** ✅ | simulated (no device yet) |
| 3, 5 | Vendor cloud, 2FA, OAuth | `vendor_login` ✅; OAuth device-code login: [#101](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/101) | **[#74](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/74)** ✅ ([[Vendor-Accounts]]) | EZVIZ, Roborock, Tapo camera |
| 4 | Protocols | adapter toolkit: HTTP, WebSocket (plain and TLS-pinned), Wake-on-LAN, MAC from ARP **(#40)**; UDP request, TCP lines/frames, generic HTTP adapter (**[#75](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/75)** ✅) | grows | – |
| 5 | Self-signed TLS | `tls: "tofu"`, fingerprint stored with the device | **#40** (newer LG TVs) | LG TV |
| 5 | Revoked / expired access | `online: "unauthorized"` + `reauth` steps | **#40** | LG TV |
| 6 | Sleeping battery devices | `power: "battery"`, `report_interval_s` → "last seen" | [#72](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/72) | ESP32 in deep sleep |
| 6 | Gone when off | `wake: "wol"`; IR (#42) as fallback | **#40** | LG TV |
| 7 | IP changes | stable `identity` (MAC/serial/UUID), found again at the new address | **#40** | WLED, LG TV |
| 7 | VLAN, guest WiFi | manual IP: the discover step always offers "Enter the address" | **#40** | – |
| 7 | 2.4 GHz only | hint while provisioning | [#71](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/71) | – |
| 7 | Hub's own device WiFi (`uap0`) | optional, not scheduled | – | – |

## 📚 By category

### Lighting
| Device | Local protocol | Discovery | Pattern |
|---|---|---|---|
| WLED (ESP LED controllers) | HTTP JSON + WebSocket | mDNS `_wled._tcp` | P1 |
| Philips WiZ | UDP JSON, port 38899 | UDP broadcast | P1 ✅ `wiz` |
| LIFX | binary UDP 56700 | UDP broadcast | P1 |
| Yeelight | TCP JSON 55443 ("LAN control" on in its app) | multicast 1982 | P1 |
| Govee | UDP multicast ("LAN control" on in its app) | multicast | P1 |
| Philips Hue (bridge) | HTTPS REST v2 + event stream | mDNS `_hue._tcp` | P3 |
| Nanoleaf | REST | mDNS `_nanoleafapi._tcp` | P3 |
| IKEA Dirigera (hub) | local REST | mDNS | P3 |
| Tuya / Smart Life | encrypted TCP 6668 | UDP 6666/6667 | P4 |

### Plugs, switches, relays, covers, energy
| Device | Local protocol | Discovery | Pattern |
|---|---|---|---|
| Shelly Gen2+ | JSON-RPC over HTTP/WebSocket | mDNS `_shelly._tcp` | P1/P2 (Plug S Gen3 ✅ template only, generic `http`; with a password: later) |
| Shelly Gen1 | HTTP REST + CoIoT | mDNS | P1/P2 |
| Tasmota / ESPHome (DIY) | HTTP, MQTT / ESPHome native API | mDNS `_esphomelib._tcp` | P1 / P2 |
| Sonoff | eWeLink LAN (encrypted) / DIY mode REST 8081 | mDNS `_ewelink._tcp` | P4 / P1 |
| TP-Link Kasa | TCP 9999 (old) / KLAP (new) | UDP broadcast | P1 / P4 |
| TP-Link Tapo plugs & bulbs | KLAP / secure passthrough | UDP broadcast | P4 |
| Meross | local HTTP, key from cloud | mDNS | P4 |
| **EZVIZ T30 plugs** | none local (cloud API only) | – | P5 ✅ (#74, [[Vendor-Accounts]]) |
| Somfy TaHoma (blinds) | local API ("developer mode") | mDNS | P2/P3 |
| Shelly EM, Fronius/SMA inverters | HTTP / Modbus TCP | – | P1 |
| Wallboxes | OCPP (charger connects to the hub) | – | P2 |

### Media
| Device | Local protocol | Discovery | Pattern |
|---|---|---|---|
| **LG webOS TV** | SSAP over WebSocket 3000/3001; Wake-on-LAN for power-on | SSDP | P3 |
| Samsung Tizen TV | WebSocket remote 8001/8002 | SSDP | P3 |
| Sony Bravia | REST + IRCC | SSDP | P2 / P3 |
| Android TV / Google TV | Android TV Remote v2 (TLS) | mDNS | P3 |
| Roku | ECP REST 8060 | SSDP | P1 |
| Chromecast | Cast v2 (TLS 8009) | mDNS `_googlecast._tcp` | P1 |
| Sonos | UPnP/SOAP 1400 | SSDP | P1 |
| Denon/Marantz, Yamaha MusicCast, Bose SoundTouch | Telnet / HTTP | SSDP / mDNS | P1 |
| Kodi | JSON-RPC | mDNS | P1/P2 |

### Cameras (limited by the SoC having no video decoder, see #43)
| Device | Local protocol | Discovery | Pattern |
|---|---|---|---|
| ONVIF / RTSP cameras | RTSP stream + ONVIF control | WS-Discovery | P2 ✅ (`rtsp-camera`) |
| **Tapo C-series** | RTSP/ONVIF (camera account); settings with the Tapo account password | network scan (TP-Link MAC) | P2 ✅ + P4 (#74, [[Cameras]]) |
| Reolink, Hikvision, Dahua | HTTP API + RTSP | WS-Discovery | P2 |
| ESP32-CAM | HTTP MJPEG / own firmware | port probe (81) | P1 ✅ (`esp32-cam`) |
| Ring, Nest, Arlo, Blink | cloud | – | P5 |

### Robot vacuums
| Device | Local protocol | Pattern |
|---|---|---|
| **Roborock** | miIO UDP 54321 (token) *or* Roborock TCP 58867 (local key) — both keys from the cloud | P4 ✅ TCP verified on an S7 (#74, [[Vendor-Accounts]]); miIO token typed in, Xiaomi login [#103](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/103) |
| Xiaomi, Dreame | miIO | P4 |
| iRobot Roomba | local MQTT/TLS 8883 | P3 (hold HOME) |
| Ecovacs | cloud | P5 |

### Climate, locks, other
| Device | Local protocol | Pattern |
|---|---|---|
| Daikin AC (WiFi adapter) | HTTP | P1/P2 |
| Gree / Ewpe AC | UDP 7000, AES, bind handshake | P1 |
| Midea AC (and relabels) | LAN v3, token+key from cloud | P4 |
| Xiaomi / Philips purifiers | miIO / encrypted CoAP | P4 / P1 |
| Nest, ecobee, tado, Netatmo, Sensibo | cloud (ecobee also HomeKit) | P5 (P6) |
| Nuki (with Bridge) | local HTTP, token | P3 |
| PCs, NAS | Wake-on-LAN + ping presence | P1 |
| Anything MQTT | the hub's broker | P2 |
| Home Connect, Miele, LG ThinQ, SmartThings appliances | cloud | P5 |

**Not WiFi, covered elsewhere:** see "Every way the hub reaches devices"
below.

## 🗺️ Every way the hub reaches devices (plan, 2026-09-28)

The goal: as close to **every device a household has** as possible. Each
way in is one issue; together they leave out only Z-Wave (rare here; a USB
stick like Zigbee's could add it later).

| Way | Covers | Issue |
|---|---|---|
| WiFi / LAN, local (P1–P3) | WLED ✅ (HTTP and MQTT), LG TV ✅, WiZ ✅ (with pushes), Shelly plug ✅ (template only, webhooks), Tasmota ✅ (MQTT, template only, incl. battery/deep sleep), ESPHome, Yeelight… | #40 ✅, #44 ✅, [#75](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/75) ✅ |
| **IR** (ESP32 blaster) | anything with an IR remote: TVs, AC / heat pumps (full state), heaters, fans, LED strips, audio; with or without the original remote (code finder) | [#42](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/42): learned buttons ✅, verified on an LG TV ([[IR-Blaster]]); code library + finder ✅ [#82](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/82) (LED strip, LG TV found without remote); AC [#83](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/83): open |
| **Room sensor** (own ESP32 add-on) | temperature + humidity where the room's air is (SHT3x, AHT20, HDC1080, SHT21) | [#86](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/86): working, set up over Bluetooth ([[Room-Sensor]]); reference-thermometer check open |
| **Zigbee** (USB coordinator) | thousands of cheap sensors, bulbs, plugs, switches, blinds | [#46](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/46) |
| **Matter** (WiFi, then Thread) | every new certified device, any brand | [#79](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/79) |
| Vendor accounts (P4 / P5) | Tapo camera, Roborock, EZVIZ, Tuya / Smart Life | [#74](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/74) ✅ (+ #43 camera, #45 vacuum; [[Vendor-Accounts]], [[Cameras]]); follow-ups [#101](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/101)–[#103](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/103) |
| **433 MHz radio** (ESP32 + CC1101 add-on) | RF remote sockets, blinds, doorbells, fans, RF LED-strip remotes, 433 MHz sensors | [#80](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/80) |
| **Bluetooth LE** (the DK2's own radio) | BLE thermometers (Xiaomi, SwitchBot, Govee), plant sensors, BLE plugs, locks | [#81](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/81) |
| Wired on the hub (M4) | relays, LED strips | [#41](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/41) |
| Getting devices onto WiFi, battery devices, silent devices | onboarding, MQTT broker, network scan | [#71](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/71), [#72](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/72), [#73](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/73) |

**Order of work:** #77 capabilities (no hardware) ✅ → #42 IR ✅ → #82 IR code library ✅ → #75 P1 ✅ →
#46 Zigbee → #47 automations ✅ → #79 Matter → #74 accounts (+ #43, #45) ✅ → #99 "powered by" →
#80 433 MHz, #81 BLE → #41 wired, #71–#73. The test hardware for each is
in the table below.

## 🧩 Capabilities this list needs

Today: `switch`, `dimmer`, `color`, `sensor`, **`media`** (volume, mute,
input since #40; the app on screen and the channel since #44),
**`remote`** (buttons, keyboard; #44), and since
[#77](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/77)
**`cover`** (position, open/close/stop), **`climate`** (mode, target
temperature, fan), **`lock`** (with the unlock rule) and **`energy`**
(power W, energy kWh, voltage, current), plus device **actions** (press a
button, list and search channels, launch an app, open/close/stop a cover)
([[Device-Model]]). The cards for all of them are drawn from the
capability alone. Real devices for cover / climate / lock come with their
adapters; `energy` is already used by the Shelly plug. Still needed:
the color picker in #41. Added with #74: **`vacuum`** (start/stop/dock,
status, modes, rooms, consumables, map), **`camera`** (snapshot, stream,
live video, pan/tilt, presets) and **`options`** (a device's own on/off and
choice settings: EZVIZ status light, Tapo night vision).

## 🧪 Test devices in the project

| Pattern | Device | Used for |
|---|---|---|
| P1 | WLED on ESP32 boards | #40 reference (mDNS, color): ✅ verified |
| P2 + P4 | Tapo camera (C200) | #74: pictures, live, ONVIF ✅ verified; settings ✅ then refused by new firmware (#102) |
| P3 | LG webOS TV (OLED48A1, webOS 6) | #40 reference (SSDP, confirm on TV, secret, TLS pinning, Wake-on-LAN): ✅ verified |
| P4 | Roborock vacuum (S7) | #74: ✅ verified (local control, rooms, map) |
| P5 | EZVIZ T30-10B plugs ×2 | #74: ✅ verified (switch, consumption, options) |
| – | M4 LED (built in) | #40 reference (built-in hardware): ✅ on the adapter interface |
| – | ESP32-CAM boards | camera work (#43) |
| P6 | *(to order: Tapo P110M; for Thread a USB Thread radio + a Thread device)* | Matter, #79 |
| IR | ESP32-S3 N16R8 ×2, CHQ1838 receiver, 2N2222, IR LEDs (owned); wiring + soldered add-on board: [[IR-Blaster-Hardware]] | #42 |
| P1 | WiZ colour bulbs ×3 (ESP25_SHRGB_01), Shelly Plug S Gen3 (owned): #75 ✅ verified. *(optional)* ESP32-C3 + SHT31 (Tasmota), Yeelight | #75 |
| Zigbee | *(to order)* SONOFF ZBDongle-E, SNZB-02D sensor, IKEA TRÅDFRI colour bulb, metering plug | #46 |
| Thread | *(to order)* nRF52840 Dongle, Aqara W100 / Eve Weather | #79 |
| 433 MHz | *(to order)* ESP32 + CC1101, a remote socket set | #80 |
| BLE | *(to order)* Xiaomi LYWSD03MMC ×1–2 | #81 |
| wired | *(to order)* 4-ch relay module, WS2815/WS2812B strip + 74AHCT125 | #41 |

## 📈 Adapter priority

1. **Tier 1** — local, common, cheap to build: WLED/ESPHome, Shelly, WiZ,
   ONVIF/RTSP cameras, LG TV.
2. **Tier 2** — cloud-fetched key or a harder protocol: Tapo, Roborock,
   Tuya, Hue, Samsung / Android TV.
3. **Tier 3** — Matter (one adapter, many brands; its own issue), then
   cloud-only (P5) where nothing local exists.
