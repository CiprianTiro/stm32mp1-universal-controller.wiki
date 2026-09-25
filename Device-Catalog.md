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

## 📚 By category

### Lighting
| Device | Local protocol | Discovery | Pattern |
|---|---|---|---|
| WLED (ESP LED controllers) | HTTP JSON + WebSocket | mDNS `_wled._tcp` | P1 |
| Philips WiZ | UDP JSON, port 38899 | UDP broadcast | P1 |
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
| Shelly Gen2+ | JSON-RPC over HTTP/WebSocket | mDNS `_shelly._tcp` | P1/P2 |
| Shelly Gen1 | HTTP REST + CoIoT | mDNS | P1/P2 |
| Tasmota / ESPHome (DIY) | HTTP, MQTT / ESPHome native API | mDNS `_esphomelib._tcp` | P1 / P2 |
| Sonoff | eWeLink LAN (encrypted) / DIY mode REST 8081 | mDNS `_ewelink._tcp` | P4 / P1 |
| TP-Link Kasa | TCP 9999 (old) / KLAP (new) | UDP broadcast | P1 / P4 |
| TP-Link Tapo plugs & bulbs | KLAP / secure passthrough | UDP broadcast | P4 |
| Meross | local HTTP, key from cloud | mDNS | P4 |
| **EZVIZ T30 plugs** | none local (cloud API only) | – | P5 |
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
| ONVIF / RTSP cameras | RTSP stream + ONVIF control | WS-Discovery | P2 |
| **Tapo C-series** | RTSP/ONVIF (camera account); settings with the Tapo account password | WS-Discovery | P2 + P4 |
| Reolink, Hikvision, Dahua | HTTP API + RTSP | WS-Discovery | P2 |
| ESP32-CAM | HTTP MJPEG / own firmware | mDNS | P1 |
| Ring, Nest, Arlo, Blink | cloud | – | P5 |

### Robot vacuums
| Device | Local protocol | Pattern |
|---|---|---|
| **Roborock** | miIO UDP 54321 (token) *or* Roborock TCP 58867 (local key) — both keys from the cloud | P4 (two protocols, one category) |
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

**Not WiFi, covered elsewhere:** Zigbee (#46), IR via the ESP32 add-on
(#42), the M4's wired relays and LED strips (#41), BLE sensors/locks.

## 🧩 Capabilities this list needs

Today: `switch`, `dimmer`, `color`, `sensor` ([[Device-Model]]). The
catalog also needs **`media`** (power, volume, mute, input, playback),
**`cover`** (position, open/close/stop), **`climate`** (mode, target
temperature, fan), **`vacuum`** (start/stop/dock, status), **`camera`**
(stream, snapshot), **`lock`**, **`energy`** (power W, energy kWh).

## 🧪 Test devices in the project

| Pattern | Device | Used for |
|---|---|---|
| P1 | WLED on ESP32 boards | #40 reference (mDNS, color) |
| P2 + P4 | Tapo camera | camera adapter (later) |
| P3 | LG webOS TV | #40 reference (SSDP, confirm on TV, secret) |
| P4 | Roborock vacuum | vacuum adapter (later) |
| P5 | EZVIZ T30B plug | vendor-login step, cloud adapter (later) |
| – | M4 LED (built in) | #40 reference (built-in hardware) |
| – | ESP32-CAM boards | camera work (#43) |
| P6 | *(Tapo P110M, when Matter comes)* | Matter issue |

## 📈 Adapter priority

1. **Tier 1** — local, common, cheap to build: WLED/ESPHome, Shelly, WiZ,
   ONVIF/RTSP cameras, LG TV.
2. **Tier 2** — cloud-fetched key or a harder protocol: Tapo, Roborock,
   Tuya, Hue, Samsung / Android TV.
3. **Tier 3** — Matter (one adapter, many brands; its own issue), then
   cloud-only (P5) where nothing local exists.
