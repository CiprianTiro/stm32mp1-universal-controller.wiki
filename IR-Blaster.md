# IR Blaster (#42)

The hub's own **IR blaster add-on**: an ESP32-S3 with IR LEDs and an IR
receiver, placed **right next to one device** that has an infrared remote (an
LED strip, a projector, a fan, audio). In the hub it **is** that device
("LED strip", "Astronaut"), with a remote whose buttons you teach by pressing
them on the original remote.

Wiring, parts and pinouts: [[IR-Blaster-Hardware]].
Issue and checklist: [#42](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/42).

> **Status (2026-10-01): #42 done.** Verified on the DK2: a new blaster is
> set up from the touchscreen (WiFi over Bluetooth, pairing, test), you teach
> it buttons and press them; it controls an **LG TV**, an IR LED strip and an
> NEC projector. The rest of the checklist moved to follow-up issues: see
> [What's left](#whats-left).

## 📱 Using it

1. **Plug in the blaster**, within a few metres of the hub. A new one (or
   one whose BOOT button was held for 5 s) waits for setup over Bluetooth
   as `PROV_IRB_xxxx`.
2. On the hub: **Add device → Other → IR remote device → New blaster (set
   up over Bluetooth)**.
3. Enter the **pairing code**, e.g. `5MCN-WM19-04CH-Q2GT` (on the blaster's
   label, or type `pairing` in its console), the **WiFi name** (the hub's
   own is filled in; it must be **2.4 GHz**) and the **WiFi password**.
   **Show** in a secret field displays what you type; small letters are fine.
4. **"Setting up the blaster…"** (~20 s): the hub sends the WiFi over
   Bluetooth, the blaster joins, and the hub pairs with it over the WiFi,
   with the same code. If several blasters wait, the hub tries each: only
   the right one accepts the code.
5. The test runs; then name it after the device ("LED strip") and **Add**.

   A blaster that's **already on the WiFi** (set on its console with
   `wifi "Network" password`): **Already on the WiFi: find it** instead,
   pick "IR blaster xxxx", enter the code.
6. Open the device → **Remote** → **+ Teach a button**: type a name
   ("Power"), then press that button on the original remote, once and close
   to the blaster. "Learned "Power"" and the button appears.
7. **Tap a button** to send it. **Edit buttons** has Rename, Teach again and
   Delete.

**Another WiFi** (new router, new password): hold the blaster's **BOOT
button for 5 s** (or `wifi forget` on its console), then run **New blaster**
again with the new network. The hub must be able to reach that network. For
a blaster already added, the wizard ends with "already added as …": that's
expected, it's the same blaster, and it comes back online with its buttons.
A "Change WiFi" entry on the device page is planned ([#88](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/88)).

**One blaster per device, placed close to it.** IR is like shouting in a
room: every device that sees the light and knows the code reacts. Many cheap
remotes share codes: the astronaut's **Power** (`NEC 0x00/0x45`) is a
**colour** on the LED strip. A blaster next to its own device, pointing at
it, avoids that.

## 🧱 The pieces

```
touchscreen / app ──ws──► backend_daemon ──mutual TLS, port 7443──► ESP32 blaster ──IR──► device
                           │ adapters/ir_blaster.rs                  │ firmware_ir_blaster/
                           └ ir_codes.rs: the learned codes          └ learns from the original remote
```

| Part | Where | What |
|---|---|---|
| Firmware | `firmware_ir_blaster/` (ESP-IDF v6.0.3, C) | IR send/learn (RMT), WiFi, identity, TLS server, protocol |
| Protocol | `firmware_ir_blaster/PROTOCOL.md` | mDNS name, pairing, messages, code format: the reference for both sides |
| Adapter | `backend_daemon/src/adapters/ir_blaster.rs` | wizard pairing + test, the device's connection task |
| Codes store | `backend_daemon/src/ir_codes.rs` | which button sends which code, per device |
| Template | `backend_daemon/templates/ir-blaster.json` | **new:** code + WiFi → `provision_ble` → test; **on the WiFi:** discover (mDNS) → code → test |
| WiFi over Bluetooth | `backend_daemon/src/adapters/esp_prov/` | Espressif's provisioning, client side: `srp.rs` (SRP6a), `pb.rs` (protobuf), `ble.rs` (bluer), `mod.rs` (session, WiFi, status) |
| Remote capability | `device.rs`, `remote` with `learn: true` | taught button names; actions learn / forget / rename ([[Device-Model]]) |
| Touchscreen | `ui_layer/ui/ir_remote.slint` (page 13) | the buttons grid, teaching, editing |
| Test tools | `firmware_ir_blaster/tools/hub_sim.py`, `cargo test ir_blaster::tests::live` | play the hub from a PC; the hub's code against a real blaster |

**Why the codes live on the hub**, not the blaster: a blaster can be replaced
or reset, and a new one only needs pairing, not re-teaching every button. The
hub's backups include them. They're not in the device's config either: a raw
code (AC remotes) is several KB, while config values are at most 256
characters and go to every client and the cloud. Clients only ever see the
**button names**.

## 🔧 Firmware

**Why ESP-IDF and not Zephyr** (the checklist prefers Zephyr): Zephyr v4.4.2
has no driver for the ESP32's **RMT** peripheral, the hardware that sends and
measures IR pulses, and the checklist allows ESP-IDF for exactly that case.
ESP-IDF also brings what later steps need: secure boot v2, flash encryption,
signed OTA, mDNS, BLE provisioning.

| File | What |
|---|---|
| `main.c` | start-up, serial console |
| `ir_tx.c` / `ir_rx.c` | RMT send (38 kHz carrier, 33 % duty) / receive (1 MHz, frame ends after 20 ms silence) |
| `ir_nec.c` | NEC encode/decode (the most common protocol: LG TVs, LED strips) |
| `ir_service.c` | one owner of the IR hardware: one send at a time, **echo** detection (our own LEDs heard by our receiver are never taken as a remote press), noise filter |
| `identity.c` | key, certificate, pairing code, the paired hub (NVS) |
| `wifi.c` | joins the network, reconnects with back-off |
| `provision.c` | WiFi setup over Bluetooth (Espressif `network_provisioning`, security 2); the BOOT button (5 s = forget WiFi) |
| `hub_link.c` | mDNS, TLS server, pairing, requests, "heard" events |
| `code_json.c` | codes ↔ JSON (`nec` or `raw`) |

```bash
make build-ir        # compile
make flash-ir        # build + flash + console (Ctrl+] quits)
make monitor-ir      # console only
```

Connect through the board's **COM** port ([[IR-Blaster-Hardware]], board
notes). Console commands: `status`, `wifi <name> <password>` / `wifi forget`,
`pairing`, `unpair`, `factory-reset yes`, `nec <address> <command>
[repeats]`, `replay`, `last`, `duty <10-50>`, `ledtest [1-5]`.

**Receiving, what the filters do.** On a breadboard the receiver adds blips of
100–200 µs, enough to cut a 9 ms NEC leader in two. Pulses under 200 µs are
joined back into their neighbours (no IR protocol goes below ~250 µs), and
unrecognised frames under 8 marks are dropped as noise. The CHQ1838 makes
marks shorter than nominal (340–550 µs for NEC's 560), so NEC bit marks get
±50 % tolerance.

**Flash layout** (`partitions.csv`): two 4 MB app slots (`ota_0`/`ota_1`)
from the start, for signed updates later, plus `nvs_keys` for encrypted NVS.
Changing the layout later would need a full erase.

## 🔐 Security

| | How |
|---|---|
| Identity | On first start the blaster **generates its own ECDSA P-256 key on the chip**, a self-signed certificate, and an 80-bit **pairing code** (Crockford base32, `XXXX-XXXX-XXXX-XXXX`). Kept until `factory-reset`, so a printed label stays valid |
| Connection | **Mutual TLS, pinned both ways.** The hub connects with its own identity certificate (`tls.rs`, the one the app pins too). The blaster checks it against the hub it paired with, and the hub checks the blaster's against the fingerprint it pinned |
| Pairing | Both sides compute HMAC-SHA256 with the code as key, over **both certificates' fingerprints as seen in this TLS connection** ([PROTOCOL.md](https://github.com/CiprianTiro/stm32mp1-universal-controller/blob/main/firmware_ir_blaster/PROTOCOL.md)). The code is never sent. A machine in the middle has different certificates, so its proofs can't match. 5 wrong codes lock pairing until the blaster restarts |
| Refusals | Unpaired: only `hello`/`pair` answered. Paired: a hub with another certificate is cut off right after the handshake. Verified on the bench |
| On the hub | The pairing code is a **secret** (hub-only file, never to clients or the cloud); the pinned fingerprint is plain config |
| WiFi over Bluetooth | Espressif's **security 2**: SRP6a (3072-bit, SHA-512) with user `wifiprov` and the **pairing code** as password, then AES-256-GCM with a counting nonce. The code isn't sent; a listener learns nothing, an impostor gets one guess per attempt. Verified: a wrong code is refused by the blaster's proof check (`Failed to authenticate client proof`), the right one works right after it. The **WiFi password is not stored on the hub**: the wizard forgets all `wifi_*` values once the blaster has them, and "Change settings" never shows them. The blaster doesn't log it either |

**Different from the checklist's wording:** it says "the hub issues the ESP32
its own certificate/key". Instead the blaster makes its key itself and both
sides pin each other. That's the same protection, and the private key
never leaves the chip. **Still open:** secure boot v2 and flash encryption
(the key is in plain NVS until then), signed OTA ([[Security-Plan]] row 10).

## 🧪 Testing

- **Unit tests** (in `cargo test`): NEC encode/decode, the codes store,
  the remote capability's rules, pairing proofs. The expected proofs were
  computed independently with Python's `hmac`, so the C firmware, Python and
  Rust agree on PROTOCOL.md's formula.
- **From a PC, without the hub:** `tools/hub_sim.py <ip> hello | pair CODE |
  nec 0x00 0x40 | learn | listen | unpair` plays the hub's part.
- **The hub's real code against a real blaster** (unpaired first):

  ```bash
  HUB_TLS_DIR=/tmp/irb-test-hub IRB_HOST=192.168.1.143 IRB_CODE=XXXX-XXXX-XXXX-XXXX \
    cargo test ir_blaster::tests::live -- --ignored --nocapture
  ```

  It pairs, runs the test step, starts a device task, learns (press a button
  when asked), presses it, renames it, presses again 3 s later, forgets it,
  and unpairs.
- **WiFi over Bluetooth:**
  - SRP6a: a test vector made with **Espressif's own Python client** from
    fixed inputs; the Rust client matches it byte for byte (`srp.rs`). The
    protobuf bytes are checked against Espressif's generated Python classes.
  - The whole exchange against a **simulated ESP32** (`esp_prov/mod.rs`):
    right code, wrong code, wrong WiFi password, network not found, no
    answer.
  - Espressif's tool from a PC, for the firmware alone:
    `IDF_PATH=~/esp/esp-idf python managed_components/espressif__network_provisioning/tool/esp_prov/esp_prov.py --transport ble --service_name PROV_IRB_xxxx --sec_ver 2 --sec2_username wifiprov --sec2_pwd CODE --ssid NAME --passphrase PASS`
    (a venv with `bleak protobuf cryptography`).
  - The **hub's Bluetooth code against a real blaster** (after `wifi forget`):
    `IRB_CODE=… WIFI_SSID=… WIFI_PASS=… cargo test esp_prov::ble::tests::live -- --ignored --nocapture`
    → ~16 s from scan to "connected".
- **Screens:** `tools/ui_preview` renders the IR remote page's views
  (`ir-remote*`, `ir-edit`, `ir-name`, `ir-waiting`, `wizard-code*`,
  `wizard-provision`).

Measured: a send over WiFi is confirmed in **~108 ms** (the IR frame itself is
~100 ms). Range with two LEDs at ~65 mA: **1–2 m** to a small projector,
more to the LED strip.

## 🐛 Things that cost time

| What | Why | Fix |
|---|---|---|
| LED weak, projector didn't react | The board's `5Vin` pin is an **input** until the `IN-OUT` pads are bridged; a multimeter still shows 4.4 V from a leak | Bridge `IN-OUT` ([[IR-Blaster-Hardware]]) |
| Strip toggled only once in a test | Two presses 0.15 s apart: strips ignore a repeat that fast; also a hand-held board misses the receiver | Pause between presses; put the blaster down |
| `replay` sent garbage | Our own LEDs' echo was saved as "last frame" | Echoes (while/150 ms after sending) are never saved |
| Build: `json` / `mdns` unknown | ESP-IDF v6 moved cJSON and mDNS to the component registry | `main/idf_component.yml` |
| Build: `mbedtls_x509write_crt_*` undeclared | `MBEDTLS_X509_CREATE_C` is off by default | `sdkconfig.defaults` |
| Build: `mbedtls_md_hmac` undeclared | Private in Mbed TLS 4 (PSA-based) | `psa_mac_compute` |
| App 965 KB in a 1 MB slot | WiFi + TLS | the 4 MB slots above |
| Remote button greyed out | The card enabled it only when the device is "on"; an IR device has no on/off state | enabled without a switch; Remote row on the details page |
| Bluetooth setup: "no service" after a failed attempt | **BlueZ caches a device's services**; after an interrupted session the cached copy was empty | `ble.rs`: on a missing service, remove the device from BlueZ and scan again (by hand: `bluetoothctl remove <mac>`) |
| Chip halts with Bluetooth + WiFi | Sharing the radio needs WiFi power saving; ESP-IDF stops the chip if it's off while Bluetooth runs | "no power saving" only after Bluetooth setup ended |
| A test expected the wrong bytes | A nested protobuf length counted by hand (8 instead of 9) | expected bytes taken from Espressif's Python classes, not written by hand |

## What's left

#42 is closed; its open checklist points are follow-up issues, in the planned order:
1. [#82](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/82) **Code library** (Flipper IRDB) and the **code finder** for lost remotes.
2. [#83](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/83) **AC / heat pump** full-state protocols → `climate` (needs #77).
3. [#84](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/84) **Original remote updates the hub**: the blaster already sends
   `heard` events; the hub only logs them.
4. [#85](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/85) LED strips: on/off/colour mapped onto `switch`/`color`; the
   WLED alternative documented.
5. [#86](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/86) Optional **temperature sensor** (SHT21 on GPIO8/9).
6. [#87](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/87) **Signed OTA** from the hub; **secure boot v2 + flash encryption**.
7. [#88](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/88) **"Change WiFi"** on an added blaster's details page (only the
   Bluetooth part, keeping the device and its buttons). Later: a label with
   the pairing code as text + QR code.

Finished for #42 on 2026-10-01: parts list + schematic **in the repo**
(`firmware_ir_blaster/hardware/`) and the LG TV test.

