# Device Model and Protocol v2

How the hub describes devices, and the WebSocket protocol every client
(touchscreen, Flutter app, `tools/hub_ws.py`) uses. Issue
[#34](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/34).
**This page is the contract the Flutter app (#48) is built against.**

## 🧱 A device is built from capabilities

A device describes **what it can do**, as a set of small, reusable
**capabilities**, each with typed state:

```json
{
  "id": "lamp-1",
  "name": "Desk lamp",
  "room": "Office",
  "template": "dimmable-light",
  "source": "virtual",
  "capabilities": {
    "switch": { "on": true },
    "dimmer": { "level": 80 }
  }
}
```

| Field | Meaning |
|---|---|
| `id` | Stable id, 1–64 of `A-Z a-z 0-9 - _ :`. Also the device's AWS shadow name. |
| `name` | What people call it, 1–64 characters, no control characters. |
| `room` | Optional (empty = no room), ≤ 64 characters. |
| `template` | Which template created it (#40); informative only. |
| `source` | Where the device's truth lives (below). |
| `capabilities` | At least one. |

Any screen draws a device from its capabilities alone, with no
device-specific code: `switch` → toggle, `dimmer` → level bar, `color` → swatch,
`sensor` → readings. The touchscreen's device list works exactly like this.

### Capabilities

| Capability | State | Rules | Used by, e.g. |
|---|---|---|---|
| `switch` | `{"on": true}` | — | lamps, plugs, relays, TV power |
| `dimmer` | `{"level": 0..100}` | 0–100 | dimmable lamps, LED strips, blinds |
| `color` | `{"hex": "#FF8800"}` **or** `{"kelvin": 2700}` | exactly one; hex `#RRGGBB`; kelvin 1000–10000 | bulbs, LED strips |
| `sensor` | `{"readings": {"temperature": {"value": 21.5, "unit": "°C"}}}` | names 1–32 chars, unit ≤ 16, finite value; **read-only** for clients | thermometers, Zigbee sensors |

`media`, `vacuum`, `camera_stream` and `ir_remote` come with their devices
(#42–#45). Adding a capability in `device.rs` takes a state struct, `impl
Capability` (name, settable, `check`), a field in `Capabilities`, and one
line in `set_capability`. Nothing else changes.

### Source: where the truth is

| `source` | Meaning |
|---|---|
| `virtual` | The hub's own record *is* the device (test devices, devices whose driver doesn't exist yet). Commands change it directly. |
| `m4_led` | The board's LED LD7. A command goes to the M4 first; the state changes to what the M4 **confirms**. Built in: can't be removed or added by hand. |

More sources arrive with their drivers (Zigbee #46, ESP32 IR #42). Clients
can only **add** `virtual` devices; hardware appears through its driver.

## 🔌 Protocol v2 (`wss://<hub>:8443/ws`)

Since #35 LAN clients connect over TLS and must **pair** once and **log in**
(`auth`) on every connection before anything else works; see
[[Local-Security]]. The touchscreen uses `ws://127.0.0.1:8080/ws` on the hub
itself.

JSON text messages. The client sends `{"action": ...}`; the server answers
**each request, in order**, with `{"type": ...}`. After `subscribe`, the
server also **pushes events** at any time. Tell replies and events apart
by `type`. Any refused request gets `{"type":"error","message":"..."}`, with
a message a person can act on.

| Request | Reply |
|---|---|
| `{"action":"hello"}` | `{"type":"hello","protocol":2,"capabilities":["switch","dimmer","color","sensor"]}` |
| `{"action":"list_devices"}` | `{"type":"devices","devices":[ ...device... ]}` (sorted by id) |
| `{"action":"get_device","id":"lamp-1"}` | `{"type":"device","device":{...}}`, or `"device":null` if unknown |
| `{"action":"add_device","device":{...}}` | `{"type":"device","device":{...}}` |
| `{"action":"update_device_info","id":"lamp-1","name":"Desk lamp","room":"Office"}` (both optional) | `{"type":"device","device":{...}}` |
| `{"action":"remove_device","id":"lamp-1"}` | `{"type":"ack"}` |
| `{"action":"command","id":"lamp-1","capability":"dimmer","value":{"level":30}}` | `{"type":"device","device":{...}}` (the device afterwards) |
| `{"action":"subscribe"}` | `{"type":"ack"}`, then events |
| `{"action":"get_settings"}` | `{"type":"settings","mode":"dark","accent":"sky","density":"comfortable","time_zone":"UTC"}` (#39) |
| `{"action":"set_settings","mode":"light","time_zone":"Europe/Bucharest"}` (any of the four, only those change) | `{"type":"settings",...}` (all four, afterwards) |

**Events** (after `subscribe`):

| Event | When |
|---|---|
| `{"type":"device_changed","device":{...}}` | added, or anything about it changed |
| `{"type":"device_removed","id":"lamp-1"}` | removed (locally or by deleting its AWS shadow) |
| `{"type":"events_lost"}` | the client fell > 64 events behind: call `list_devices` again |
| `{"type":"settings_changed","mode":...,"accent":...,"density":...,"time_zone":...}` | the hub's settings changed, from any client (#39) |

A command that changes nothing (a lamp that's already on, set to on) is
answered but produces **no event** and no flash write. **Recommended client
start:** `subscribe`, *then* `list_devices`, so nothing that changes in
between is missed. That's what the touchscreen does.

**`command`** replaces the capability's whole state. Examples:

```json
{"action":"command","id":"ld7","capability":"switch","value":{"on":true}}
{"action":"command","id":"bulb","capability":"color","value":{"hex":"#FF0000"}}
{"action":"command","id":"bulb","capability":"color","value":{"kelvin":2700}}
```

Typical refusals: `tv has no capability "dimmer"`, `dimmer level must be
0-100, got 150`, `unknown field 'colour', expected one of 'switch',
'dimmer', 'color', 'sensor'`, `"sensor" is read-only: its values come from
the device`, `ld7 is built into the hub and can't be removed`, `no answer
from the M4`.

The network actions (`get_network_status`, `wifi_*`, `set_wifi_country`)
are on [[Network-and-WiFi]]; the settings (design preset, time zone) on
[[Design-System]]. v1's `get_all_devices`, `update_device`,
`set_led` and `get_led_state` no longer exist.

**From the command line:** `tools/hub_ws.py` (`list`, `add`, `set`,
`on`/`off`, `rename`, `remove`, and `watch` for live events).

## 🧭 One door for every command

```
touchscreen / app ──ws.rs──┐
                           ├──▶ control.rs ──▶ device.rs rules ──▶ virtual: state.rs
AWS delta ────────mqtt.rs──┘                                  └──▶ m4_led: M4, then state.rs (confirmed)
state.rs ──▶ events (ws.rs subscribers), cloud bell (mqtt.rs), registry file (store.rs)
```

- **`device.rs`**: the model and the rules. Pure and unit-tested.
- **`control.rs`**: the one door. It checks every command for every device
  (so hardware never even receives an invalid one), then routes it by
  `source`. It also holds the LED's driver, which creates `ld7` if missing and
  records every state the M4 reports, whoever switched it.
- **`state.rs`**: the actor that owns the devices. It re-applies the rules
  as a second line, refuses client changes to hardware (only the driver's
  confirmed reports), and emits events.

## ☁️ In AWS

Each named shadow reports the device without `id` (the shadow's name) and
`source`:

```json
{"state":{"reported":{"name":"Desk lamp","room":"Office","template":"dimmable-light",
  "capabilities":{"switch":{"on":true},"dimmer":{"level":80}}}}}
```

A cloud command is a desired change to capabilities, for example
`{"state":{"desired":{"capabilities":{"switch":{"on":true}}}}}`. It goes
through `control.rs` like a tap on the screen. Anything else in `desired`
(e.g. a pre-#34 `{"on": false}`) is logged and ignored. Refused or not,
`desired` is cleared afterwards, so AWS doesn't re-send it forever.

**Old keys are cleaned out:** AWS *merges* reports, so the pre-#34 top-level
`on` / `brightness` / `level` would stay in every shadow. The first report
per device after each connect sets them to `null` (= delete).

## 🔄 Migration from the old format

The registry file's `schema` (#33) went from 1 to 2. On start, a schema-1
registry (`{"lamp-1": {"on": true, "brightness": 80}}`) is converted per
device:

| Old property | Becomes |
|---|---|
| `"on": true/false` | `switch` |
| `"brightness"` or `"level"`, 0–100 | `dimmer` |
| anything else | dropped, logged (`state: lamp-1 converted ..., without: speed`) |

The name becomes the id (rename it afterwards), `template` becomes `migrated`,
`source` becomes `virtual`. A device with nothing convertible is left out, with
a log line. The file is rewritten as schema 2 on the next change; the old
one then remains as `devices.json.prev`. Verified on the DK2 (2026-09-24):
`lamp-1` and `tv` converted, `ld7` added as a device, old shadow keys gone
in AWS, cloud command on `ld7` switched the real LED.

## 🖥️ Touchscreen

The main screen is a generic device list (`ui/devices.slint`), sorted by
room then name, updated by events only (no polling). Tapping a toggle or
releasing the level bar sends a `command`; the row changes when the
backend confirms. The level bar keeps the released value on screen until
the confirmation arrives (or 2 s pass, if the command was refused), which
avoids a visible jump back. On a device that also has a `switch`, the level
bar is greyed out and ignores touches while it's off (it still shows the
level it will turn on with). That's a rule of the screen only; the protocol
still accepts a level change while off, so an app or automation can preset it.

**Accented names render:** the software renderer only draws characters
embedded at build time. `theme.slint`'s `Glyphs` lists the accented Latin
letters (Latin-1, Latin Extended-A, Romanian `ș ț`) and `° • € ...` so names
like `Café` / `Bucătărie` and units like `°C` show correctly. Cyrillic, CJK
and emoji still don't.
