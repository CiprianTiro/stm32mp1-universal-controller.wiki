# IR LED Strips

> **Implemented in
> [#85](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/85)**
> (2026-10-03), verified on the DK2 with the test LED strip (44-key NEC
> remote) through the IR blaster: on/off, the three colours, "red while off"
> (on first, then red), brightness −/+ from two buttons taught with
> meaningless names ("brig up", "brri down": recognised by their codes
> `0x5C`/`0x5D`), the card's chips and switch on the touchscreen. Every
> command confirmed in 0.3–0.8 s.

A cheap RGB LED strip with an infrared remote, behind the hub's
[[IR-Blaster]], is by default **a remote**: a grid of buttons. Marked as a
**light**, it becomes a light like the others: an **on/off switch**, its
**colours as chips**, **brightness − / +** on its card, in scenes and
automations, and in the cloud.

The other way, a strip that **really** talks to the hub (real brightness,
any colour, state that's always right), is to replace its little IR
controller with an ESP32 running WLED: see
[below](#-replacing-the-controller-with-an-esp32--wled).

## 💡 Making it a light

| How | When |
|---|---|
| Its **Remote** page → **Light…** → **Use as a light** | any IR device with taught buttons |
| By itself | after **Add from the code library** with a set from **LED lights** |
| `python3 tools/hub_ws.py <hub> ir-light <id> on [GRB]` | from the PC |

The same page shows what it found, e.g. "On its card: on/off, 3 colours,
brightness − / +". Switched off again, the card shows only the remote, and
the `switch` and `color` capabilities go away (also from the cloud
shadow).

## 🔎 Which button does what

For every button, first match wins (`backend_daemon/src/ir_light.rs`):

1. **Its name**: what you called it when teaching, or what the code
   library calls it. Case, spaces and punctuation don't matter.

   | Role | Names |
   |---|---|
   | on | On, Power on, Light on, LED on |
   | off | Off, Power off, Light off, LED off |
   | on/off toggle | Power, Pwr, On/Off |
   | brighter | Brighter, Bright up, Brightness +, Light +, Light up, Dimmer + |
   | dimmer | Dimmer, Darker, Dim, Bright down, Brightness −, Light − |
   | colours | Red/R, Green/G, Blue/B, White/W, Yellow, Orange, Dark orange, Light orange, Pink, Magenta, Purple, Violet, Lavender, Cyan, Aqua, Turquoise, Teal, Light blue, Light green, Lime, Warm white, Cold white, … |

   "Up" / "Down" alone don't count: they could be arrow keys.

2. **Its code**, for a button whose name says nothing ("Key 7"), when the
   buttons are one of the two **standard strip remotes** (at least 3 of
   its main keys among them):

   | Remote | NEC address | Keys |
   |---|---|---|
   | 44 keys | `0x00` | Power `0x40`, brighter `0x5C`, dimmer `0x5D`, 4×5 colour keys (top row `0x58 0x59 0x45 0x44`) |
   | 24 keys | `0xEF00` | On `0x03`, Off `0x02`, brighter `0x00`, dimmer `0x01`, 4×5 colour keys (`0x04`…`0x17`) |

   Names come first on purpose: the 44-key remotes don't agree on which of
   `0x58` / `0x59` / `0x45` is red, green and blue. The code library has
   two variants, and the test strip's remote is a third: Red `0x59`, Green
   `0x45`, Blue `0x58`.

3. **The standard Power key** (`0x40`) is the on/off toggle even if it's
   named otherwise (the library's "Led Remote" set calls it "Off"), when
   nothing else could switch the light on.

A switch needs **on + off**, or a **toggle**. Brightness needs **both**
directions.

## 🎨 Colours and the colour order

The `color` capability gets a **palette**: the colours the strip can
really show, one per colour button.

```json
"color": {"hex": "#FF0000", "palette": ["#FF0000", "#00FF00", "#0000FF"]}
```

- The card shows them as **chips**, the current one ringed. A tap sends
  that colour.
- **Any colour may be asked for** (an automation, the app, the cloud): the
  hub presses the button whose colour is **nearest** and reports that
  colour. A white temperature ("2700 K") picks the nearest white.
- **A strip that's off** ignores colour buttons, so the hub switches it on
  first (two presses, 0.3 s apart).

**Colour order.** Cheap strips are often wired with two colours swapped,
so the remote's Green shows red. (The test strip looked like that in #82,
but only because the code library's names for its codes were wrong: with
the buttons taught by their real labels it shows the right colours.) On the
**Light…** page, answer "What does the strip show for the remote's Red,
Green, Blue?" (e.g. **Green Red Blue**). The palette then shows the
colours you'll **really** see, and picking red presses the button that
gives red. It's saved in the device's config as `colour_order`, one of
`RGB RBG GRB GBR BRG BGR`.

**The hardware fix:** unplug the strip's power supply, then swap the two
wires (R and G here) where the strip meets the controller (screw terminal
or the 4-pin plug: `+12V`, then the three colours). Then set the colour
order back to **Red Green Blue**.

## 🤔 The state is a guess

IR goes one way: the strip never says what it's doing. The hub
**remembers what it last sent**:

- on / off / a colour from the card, a scene, an automation;
- also a press of those buttons on its **Remote** page (Power flips the
  remembered state).

**Using the original remote** makes the hub's idea wrong until the next
command from the hub. With a Power **toggle** (44-key remotes), "turn on"
when the hub thinks it's already on does nothing. Tap the switch twice, or
press Power on the Remote page. [#84](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/84)
will make the blaster's receiver follow the original remote.

Brightness has no level for the same reason: −/+ are **steps**, not a %
bar.

## 🔌 Protocol

| What | Shape |
|---|---|
| Mark as a light | action `remote` `light` `{"enabled": true, "order"?: "GRB"}` → `{"switch": true, "colors": 3, "brightness": false}` |
| Switch, colour | the usual commands: `switch` `{"on": true}`, `color` `{"hex": "#FF8000"}` |
| Brightness step | action `remote` `press` `{"button": <remote.brightness.up / down>}` |
| `remote.brightness` | `{"up": "Brighter", "down": "Dimmer"}`, only while it's a light with both buttons |
| `color.palette` | the colours it can show; only the device sets it (a client's command keeps it) |
| Config | `light`: `"on"` / `"off"`; `colour_order` |

The `light` action works while the blaster is offline (it only changes the
hub's own data). Switch and colour need the blaster.

## 🔁 Replacing the controller with an ESP32 + WLED

The IR controller is the strip's weak part: one-way, a fixed set of
colours, steps instead of brightness. **WLED** (free firmware for ESP32)
makes the same strip a real two-way light: any colour, brightness in %,
effects, and it reports its state. The hub already supports it: the
**WLED light** template (HTTP, [#40](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/40))
and **WLED over MQTT** ([[Hub-Device-Services]]).

### Which strip do you have?

| Strip | Wires | What drives it |
|---|---|---|
| **Analog RGB** (most IR strips, 12 V) | 4: `+12V`, R, G, B | 3 MOSFETs switching each colour to ground (PWM) |
| **Addressable** (WS2812B, SK6812, 5 V or 12 V) | 3: `+V`, `DIN`, `GND` | one data pin; every LED its own colour |

The IR strip in this project is **analog RGB**.

### Parts (analog RGB)

| Part | Note |
|---|---|
| ESP32 dev board | any, e.g. the spare ESP32-S3 |
| 3 × logic-level N-channel MOSFET | e.g. **IRLZ44N** (TO-220) or **AO3400** (SMD); "logic level" = fully on at 3.3 V |
| 3 × 220 Ω | gate resistors |
| 3 × 10 kΩ | gate pull-downs: the strip stays dark while the ESP32 boots |
| 12 V → 5 V buck converter | e.g. MP1584, to power the ESP32 from the strip's supply |
| The strip's 12 V supply | enough for the strip: ~0.6 A per metre at full white for a 5050 RGB strip |

Ready-made alternative: an analog WLED controller with the MOSFETs
already on it (e.g. QuinLED-An-Penta, or the small RGB boxes sold with
WLED pre-installed). Then skip the wiring.

### Wiring

**Unplug the 12 V supply first.**

```
12V supply +  ───────────────┬──────────────────── strip +12V (common anode)
                             └── buck IN+  → buck OUT 5V → ESP32 5V
12V supply −  ── GND ── buck IN− ── ESP32 GND ── all three MOSFET sources

ESP32 GPIO 16 ──220Ω──┬── gate  MOSFET R   drain ── strip R
                      └──10k── GND
ESP32 GPIO 17 ──220Ω──┬── gate  MOSFET G   drain ── strip G
                      └──10k── GND
ESP32 GPIO 18 ──220Ω──┬── gate  MOSFET B   drain ── strip B
                      └──10k── GND
```

- GPIO 16/17/18 work on a classic ESP32. On an ESP32-S3 avoid the
  strapping pins (0, 3, 45, 46) and the PSRAM/flash pins; 4, 5, 6 work.
- **All grounds together**: the supply's, the buck's, the ESP32's, the
  MOSFET sources'.
- The old IR controller is no longer needed (keep it for its remote's
  codes, see [[IR-Blaster]]).

### Flashing and setting up WLED

1. Open **https://install.wled.me** in Chrome or Edge (it uses Web
   Serial), connect the ESP32 by USB, **Install**.
2. The ESP32 opens a WiFi network **WLED-AP** (password `wled1234`).
   Join it; the page at `4.3.2.1` asks for your home WiFi.
3. On WLED's page: **Config → LED Preferences → LED outputs**: type
   **PWM RGB**, pins **16, 17, 18** (in R, G, B order), and save.
   **Swapped colours?** Swap the pin numbers here instead of the wires.
4. Check the colours from WLED's own page.

### Adding it to the hub

- **Devices → + → WLED light**: the hub finds it on the network (mDNS);
  pick it, name it, done. Switch, dimmer, colour. Changes made in WLED's
  own app show on the hub at once (WebSocket).
- Or **WLED light (MQTT)** ([[Hub-Device-Services]]) if it should report
  through the hub's broker.

Then remove the old IR device from the hub (its details → **Remove**).

## ✅ Decisions (2026-10-03)

1. **Marked, not guessed**: a device is a light only when someone says so
   (or picks an LED set from the library). A TV's IR remote has Red,
   Green, Blue and Power buttons too.
2. **Names before codes**: the standard remotes disagree among themselves
   on the colour keys; the person sees the labels.
3. **Brightness as steps** on the remote (`remote.brightness`), not a
   `dimmer` with a made-up level.
4. **Palette on `color`**: fixed colours are shown as chips. Any colour can
   still be asked for (scenes, the cloud) and gives the nearest one. The
   colour wheel stays in [#41](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/41).
5. **Colour order as a setting** (the issue #85 note), plus the hardware
   fix documented.
