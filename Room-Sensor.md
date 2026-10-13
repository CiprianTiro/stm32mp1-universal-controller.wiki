# Room Sensor (#86)

The hub's own **temperature and humidity sensor**: an ESP32-S3 with a small
I2C sensor on a short cable, placed where the room's air is. In the hub it's
a `sensor` device with **temperature and humidity, new every minute**. The
home screen shows it under the clock.

Issue and checklist: [#86](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/86).
In the repo: `firmware_sensor/` (README, PROTOCOL.md, hardware/README.md).

> **Status (2026-10-13):** working on the DK2. Set up from the touchscreen
> over Bluetooth, paired, readings every minute on the hub and on the home
> screen. The sensor reacts to a heat source as it should. #86 done. No
> calibration needed: the HDC1080 is factory-calibrated (±0.2 °C typ.). A
> comparison against a reference thermometer, to check the placement, is
> optional and wasn't done.

## 📱 Using it

1. **Plug in the sensor** within a few metres of the hub. A new one (or one
   whose BOOT button was held for 5 s) waits for setup over Bluetooth as
   `PROV_THS_xxxx`.
2. On the hub: **Add device → Room sensor → New sensor (set up over
   Bluetooth)**.
3. Enter the **pairing code** (the sensor's console: `pairing`), the **WiFi
   name** (filled in, must be 2.4 GHz) and the **WiFi password**.
4. "Setting up the sensor…": WiFi over Bluetooth, then pairing over the WiFi
   with the same code. The test step shows the first reading:
   *"Room sensor ths-7ce8b1b0aecc, firmware 0.1.0 — hdc1080: 24.1 °C"*.
5. Name it ("Temperatura"), pick the room, **Add**.

A sensor **already on the WiFi** can be added with **Already on the WiFi:
find it** instead. Only use it while the sensor really is on the WiFi: the
hub remembers what it saw on the network, and a sensor that was there a few
minutes ago but now waits for Bluetooth setup gives "couldn't reach the
sensor" (it happened on the bench).

**Temperature correction:** the device has one setting, −2 to +1 °C in half
degrees. If the sensor reads a constant amount too high or too low next to a
thermometer you trust, set it here. The hub applies it to every reading.

**Which temperature the home screen shows:** only room sensors and
thermostats count. A Shelly plug also reports a temperature, but it's its
own electronics' (~45 °C). With several sensors, **star** the one to show.

## 🔌 Hardware

Four jumper wires, no other parts (the breakout board has the pull-ups).
Full guide: `firmware_sensor/hardware/README.md`.

| Sensor pin | Board pin (YD-ESP32-S3 N16R8) |
|---|---|
| VIN | **3V3** (never 5V: ESP32 pins aren't 5 V tolerant) |
| GND | GND |
| SDA | GPIO **8** |
| SCL | GPIO **9** |

**Placement:** the sensor **below** the board (heat rises), on a 10–20 cm
cable, in free air: not touching the board, not in a closed case with it.
Away from radiators, windows and the sun.

### Which chip is on the board

The firmware searches the bus at start and uses the first sensor that
answers. Nothing to configure.

| Chip | Address | Notes |
|---|---|---|
| Sensirion SHT3x (SHT30/31/35) | 0x44 / 0x45 | CRC on every value |
| Aosong AHT20 (AHT21/25) | 0x38 | calibrates itself on first use |
| **TI HDC1080** | 0x40 | told apart from the SHT21 by its ID registers |
| Sensirion SHT21, HTU21D, Si7021 | 0x40 | CRC, "no hold" commands |

**Lesson from the bench:** the board sold as **"GY-SHT21"** carried a **TI
HDC1080**, not an SHT21. Both use address 0x40, so the chip was "found",
but it refused the SHT21's measure command. A raw I2C command on the console
asked it who it was: `i2c 0x40 w FE r 2` → `54 49` ("TI"), `i2c 0x40 w FF r
2` → `10 50` (HDC1080). Now both are supported. If a sensor is found but
measuring fails, that's the way to find out what's really there.

**Second lesson:** FreeRTOS counts time in 10 ms ticks, and a "wait 20 ms"
can end after ~11 ms (the current tick is already partly over). The
HDC1080 needs ~13 ms to measure, so one read in a few failed. All waits in
the driver now add one tick, so they're never shorter than asked.

## 🌡️ Keeping it cool

An ESP32 with WiFi on is a small heater, and a sensor next to it reads that
warmth. So the sensor firmware:

* runs the CPU at **80 MHz** instead of 160 (it does almost nothing);
* lets the WiFi **sleep between the router's beacons** (modem sleep). The
  hub's messages arrive ~0.1–0.3 s later, irrelevant for a sensor. The IR
  blaster keeps WiFi fully awake, because IR must go out at once;
* leaves the **PSRAM off**;
* measures only **once a minute**, so the sensor chip doesn't warm itself.

## 🧩 Firmware: shared with the IR blaster

The sensor is set up and reached **exactly like the [[IR-Blaster]]**: WiFi
over Bluetooth with the pairing code, pairing with the same code, mutual TLS
pinned both ways, one JSON line per message. Instead of copying that code,
#86 moved it into a shared ESP-IDF component, `firmware_common/uc_addon/`:

| File | What |
|---|---|
| `uc_addon.h` | what makes an add-on a blaster or a sensor: its **names** and its WiFi power saving (below) |
| `identity.c` | key, certificate, pairing code, the paired hub (NVS) |
| `wifi.c` | joins the network, reconnects; power saving per add-on |
| `provision.c` | WiFi setup over Bluetooth; BOOT held 5 s = forget WiFi |
| `hub_link.c` | mDNS, the TLS server, `hello` / `pair` / `ping` / `unpair`; every other request goes to the add-on's own code through three hooks (`handle`, `poll`, `session_changed`) |
| `addon_console.c` | console `status`, `wifi`, `pairing`, `unpair`, `factory-reset` |

Each add-on describes itself once at start (`uc_addon_init`):

| | IR blaster | Room sensor |
|---|---|---|
| device id | `irb-<mac>` | `ths-<mac>` |
| mDNS service | `_uc-irblaster._tcp` | `_uc-sensor._tcp` |
| Bluetooth setup | `PROV_IRB_xxxx`, service `1f2b9c64-…` | `PROV_THS_xxxx`, service `0395185a-…` |
| pairing proof label | `uc-irb-pair-v1` | `uc-ths-pair-v1` |
| WiFi power saving | none (answers at once) | modem sleep (less heat) |
| own requests | `send`, `learn`, event `heard` (`ir_link.c`) | `read`, event `reading` (`sensor_link.c`) |

Different names mean the hub never mistakes one for the other, and a
pairing proof made for one kind is never valid for another. **The blaster
kept its old names**, so a blaster paired before #86 keeps working with the
hub without a reflash.

The hub side is shared the same way: `adapters/addon.rs` (connect, pair,
Bluetooth setup, test step) is used by `ir_blaster.rs` and `room_sensor.rs`.

The sensor's protocol: `firmware_sensor/PROTOCOL.md`. A reading:

```json
{"event": "reading", "sensor": "hdc1080", "temperature": 24.33, "humidity": 70.8, "age_s": 0}
```

## 🛠️ Build, flash, console

```bash
make build-sensor      # compile
make flash-sensor      # build + flash + console (Ctrl+] quits); IR_PORT=/dev/ttyACM1 for another port
make monitor-sensor    # console only
```

Through the board's **COM** port. Console: `read` (measure now), `i2cscan`
(what answers on the bus), `i2c <address> [w <hex bytes>] [wait <ms>] [r
<count>]` (talk to a chip by hand), plus the shared `status`, `wifi`,
`pairing`, `unpair`, `factory-reset yes`.

## ✅ Tested

| What | Result |
|---|---|
| Sensor found, readings | HDC1080 at 0x40, 8 reads in a row OK after the wait fix |
| New sensor over Bluetooth from the touchscreen | WiFi set, paired, test step, device added |
| Readings on the hub | every minute, same values as the sensor's console |
| Home screen climate | the room sensor, not the Shelly's internal temperature |
| Reacts to heat | yes: rises next to a heat source |
| Hub tests | 314 pass (pairing proofs unchanged for the blaster, kinds' proofs differ, correction, readings) |
| Against a reference thermometer | not done (optional: only checks the placement; the chip is factory-calibrated) |
| IR blaster on the shared firmware | builds; **not reflashed/verified yet** (the installed blaster was offline) |

## What's left

* Optional: a 30-minute comparison against a reference thermometer, in the
  sensor's final place (`firmware_sensor/hardware/README.md`, "Verifying").
* Reflash the IR blaster with the shared firmware and re-test it.
* Later, maybe: deep sleep between readings for a battery-powered sensor
  (now it's USB-powered and always connected).
