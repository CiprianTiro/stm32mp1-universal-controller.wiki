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
| `template` | Which template created it (#40): see [[Device-Templates]]. |
| `source` | Where the device's truth lives (below). |
| `config` | Hardware only (#40): the adapter's plain settings from setup, e.g. `{"host": "192.168.1.139", "mac": "b8d61a6b33ac"}`. Never secrets; not in the cloud shadow. Absent when empty. |
| `identity` | Hardware only (#40): what stays the same when its IP changes (a MAC, a UUID). Absent when none. |
| `online` | Hardware only (#40): `"online"`, `"offline"` or `"unauthorized"` (it refuses the hub: pair it again). Absent while not known. Only describes the hub's current run; never saved, but in the cloud shadow. Read-only: set by the device's adapter. |
| `favourite` | #95: starred, shown under **Favourites** on the screens. Saved and in the cloud shadow; absent when false. Set with `update_device_info`. |
| `capabilities` | At least one. |

Any screen draws a device from its capabilities alone, with no
device-specific code: `switch` → toggle, `dimmer` → level bar, `color` → swatch,
`sensor` → readings. The touchscreen's device list works exactly like this.

### Capabilities

| Capability | State | Rules | Used by, e.g. |
|---|---|---|---|
| `switch` | `{"on": true}` | — | lamps, plugs, relays, TV power |
| `dimmer` | `{"level": 0..100}` | 0–100 | dimmable lamps, LED strips, blinds |
| `color` | `{"hex": "#FF8800"}` **or** `{"kelvin": 2700}` | exactly one; hex `#RRGGBB`; kelvin 1000–10000. #85: `"palette": ["#FF0000", …]` (max 32) = the only colours it can show (an IR strip); set by the device only, any colour asked for gives the nearest | bulbs, LED strips |
| `sensor` | `{"readings": {"temperature": {"value": 21.5, "unit": "°C"}}}` | names 1–32 chars, unit ≤ 16, finite value; **read-only** for clients | thermometers, Zigbee sensors |
| `media` (#40, #44) | `{"volume": 12, "muted": false, "input": "TV", "inputs": [{"id": "TV", "label": "Live TV"}, {"id": "HDMI_1", "label": "HDMI 1"}], "app": {"id": "com.webos.app.livetv", "label": "Live TV"}, "channel": {"id": "…", "number": "5", "name": "Pro TV"}}` | volume 0–100; `input` ≤ 64 chars, `""` = none of the inputs (an app); `inputs`, `app` (what's on screen) and `channel` (only while watching TV) come from the device and are **ignored in commands** (send volume, muted, input). Apps and channels are *chosen* with actions (below). | TVs (power is `switch`) |
| `remote` (#44) | `{"buttons": ["UP", "DOWN", "OK", …], "keyboard": true}` | **read-only**: the device says which buttons it has (names from the hub's list, the same for every brand: `UP DOWN LEFT RIGHT OK BACK HOME MENU EXIT INFO VOLUME_UP VOLUME_DOWN MUTE CHANNEL_UP CHANNEL_DOWN PLAY PAUSE STOP REWIND FAST_FORWARD 0–9 RED GREEN YELLOW BLUE`) and whether text can be typed into it. Buttons are *pressed* with actions. With `"learn": true` (#42) the buttons are **taught** and may have any name ("Power", "Brighter"; 1–24 characters, at most 100 buttons). #85: `"brightness": {"up", "down"}` names an IR light's brightness step buttons ([[IR-LED-Strips]]). | TVs; IR blaster devices (#42, `learn: true`) |

| `cover` (#77) | `{"position": 40, "moving": "stopped", "can_position": true}` | `position` 0 (closed) – 100 (open), `null` = not known; `moving` `opening` / `closing` / `stopped` and `can_position` come **from the device**. A client sends `{"position": N}`, and only to a cover with `can_position`; every cover is opened / closed / stopped with **actions** (below). | blinds, shutters, curtains, garage doors |
| `climate` (#77) | `{"mode": "cool", "target": 22.5, "current": 26.1, "fan": "auto", "modes": ["off", "heat", "cool", "auto", "dry"], "fans": ["auto", "low", "high"], "min": 16, "max": 30, "step": 0.5}` | modes from `off heat cool auto dry fan`, fans from `auto quiet low medium high turbo`; `target` in °C within `min`–`max`. `modes`, `fans`, `min`, `max`, `step` and `current` (the room's temperature, absent if not measured) come **from the device**; a client sends `mode`, `target` and optionally `fan` (left out = unchanged), checked against what the device offers | air conditioners, heat pumps, thermostats |
| `lock` (#77) | `{"state": "locked"}` | `locked`, `unlocked`, `jammed`, `unknown` (the last two only from the device). **Unlocking needs `"confirmed": true`** in the command: see The unlock rule. | door locks |
| `energy` (#77) | `{"power_w": 40.2, "energy_kwh": 1.234, "voltage_v": 230.1, "current_a": 0.18}` | only `power_w` required; numbers, only power may be negative (an inverter, a meter feeding the grid); **read-only** for clients | metering plugs (the Shelly plug), energy meters, inverters, EV chargers |

`vacuum` (#45), `camera` (#43) come with their devices. Adding a
capability in `device.rs` takes a state struct, `impl Capability` (name,
settable, `check`, and `from_client` if parts of it only come from the
device), a field in `Capabilities`, and one line in `set_capability`.
Nothing else changes. Clients ignore capabilities they don't know, so an
older screen or app keeps working when a new one appears.

**Commands keep what only the device knows (#77).** A client's command is
merged with the current state first: a climate command keeps the device's
modes, range and room temperature; a cover command keeps `moving` and
`can_position`. A client can't widen a range or claim a cover is moving.

### 🔐 The unlock rule (#77)

Opening a door must never happen by accident: a stray tap, a confused
automation, a replayed cloud message. So:

- A command that **unlocks** must say `{"state": "unlocked", "confirmed":
  true}`. Every client asks the person first ("Unlock Front door?") and
  only then sends it; the hub refuses an unlock without it, whoever sends
  it (touchscreen, app, cloud). `confirmed` is never stored.
- **Locking** needs no confirmation (it's the safe direction).
- **Automations (#47) never unlock** unless the person allowed it for that
  lock, explicitly.
- On the touchscreen, Unlock turns the card into "Unlock Front door?
  Cancel / Unlock"; unanswered, the question goes away after 10 s.

### Source: where the truth is

| `source` | Meaning |
|---|---|
| `virtual` | The hub's own record *is* the device (test devices, devices whose driver doesn't exist yet). Commands change it directly. |
| an adapter's id: `m4-led`, `wled`, `lg-webos` (#40) | Hardware, run by that adapter ([[Device-Templates]]). A command goes to the device first; the state changes to what the device **confirms**. `m4-led` (the board's LED LD7) is built in: can't be removed or added. |

Registries from before #40 said `m4_led`; it's read as `m4-led`. Clients
can only **add** `virtual` devices by hand (`add_device`); hardware is
added with the wizard (below).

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
| `{"action":"hello"}` | `{"type":"hello","protocol":2,"capabilities":["switch","dimmer","color","sensor","media","remote","cover","climate","lock","energy"]}` |
| `{"action":"list_devices"}` | `{"type":"devices","devices":[ ...device... ]}` (sorted by id) |
| `{"action":"get_device","id":"lamp-1"}` | `{"type":"device","device":{...}}`, or `"device":null` if unknown |
| `{"action":"add_device","device":{...}}` | `{"type":"device","device":{...}}` |
| `{"action":"update_device_info","id":"lamp-1","name":"Desk lamp","room":"Office","favourite":true}` (all optional; `favourite` #95) | `{"type":"device","device":{...}}` |
| `{"action":"remove_device","id":"lamp-1"}` | `{"type":"ack"}` (a hardware device's adapter stops and its secrets are deleted) |
| `{"action":"command","id":"lamp-1","capability":"dimmer","value":{"level":30}}` | `{"type":"device","device":{...}}` (the device afterwards) |
| `{"action":"device_action","id":"tv","capability":"remote","name":"press","args":{"button":"UP"}}` (#44) | `{"type":"action_result","result":{…}}`: see Actions below |
| `{"action":"subscribe"}` | `{"type":"ack"}`, then events |
| `{"action":"get_settings"}` | `{"type":"settings","mode":"dark","accent":"sky","density":"comfortable","time_zone":"UTC","latitude":44.43,"longitude":26.1}` (#39; latitude/longitude #47, absent until set) |
| `{"action":"set_settings","mode":"light","time_zone":"Europe/Bucharest"}` (any of them, only those change) | `{"type":"settings",...}` (all, afterwards) |
| Scenes and automations (#47): `list_automations`, `save_scene`, `capture_scene`, `run_scene`, `delete_scene`, `save_automation`, `set_automation_enabled`, `run_automation`, `delete_automation`, `get_automation_log` | see [[Automations]]; events `automations_changed`, `automation_ran` |

**Replies come in order, but nothing waits for a slow device.** A command
or action to hardware can take seconds (an unplugged WLED: 5 s until
"can't reach"; waking a TV: up to 30 s; a wizard's pairing step: a
minute). Those run in the background (up to 32 per connection): other
requests are carried out meanwhile, and events keep coming, so another
device reacts at once (its `device_changed` arrives immediately). The
**replies** still come in the order of the requests, so a client can
match them by order. Cloud commands (AWS) don't wait for each other either.

**Actions (#44).** One-off requests that change no state by themselves
(pressing a button; asking for a list); any state change they cause comes
as a `device_changed` event. Checked by the hub before the device sees
them (an unknown button or a device without the capability is refused
with a sentence). Virtual devices have none, except a cover's open /
close / stop (#77), which a virtual cover plays out at once (position 100
/ 0 / unchanged), so the card can be tried without a motor.

| Capability | `name` | `args` | `result` |
|---|---|---|---|
| `remote` | `press` | `{"button": "UP"}` (one of the device's `buttons`) | `{}` |
| `remote` | `type` | `{"text": "stranger things"}` (1–256 chars): into the TV's active text field | `{}` |
| `remote` | `delete` | `{"count": 1}` (1–256): characters before the cursor | `{}` |
| `remote` | `submit` | – : the keyboard's Enter | `{}` |
| `remote` | `learn` (#42, `learn: true` only) | `{"button": "Power", "timeout_s"?: 5-60}`: a new name adds a button, an existing one is taught again. Answers once the original remote's button was pressed | `{"code": {…}}` |
| `remote` | `forget` (#42) | `{"button": "Power"}` | `{}` |
| `remote` | `rename` (#42) | `{"button": "Power", "to": "On/Off"}` | `{}` |
| `remote` | `library` (#82, `learn: true` only) | `{}`, or `{"type": "tv"}` | `{"types": [{"id", "name"}]}`, or `{"brands": [{"name", "sets"}]}` (the IR code library, [[IR-Blaster]]) |
| `remote` | `finder` (#82) | `{"type": "tv", "brand"?: "LG"}` (`""`: every brand) | `{"candidates": [{"button", "sets": [{"id", "name", "brand", "button", "check", "alike"}]}]}`: remotes grouped by their test button's code, most common first |
| `remote` | `try` (#82) | `{"type", "set", "button"}` | `{}` once one button of a library remote was sent (not stored) |
| `remote` | `use_set` (#82) | `{"type", "set"}` | `{"added": N}`: the remote's buttons added after the device's own (TV-like types get standard names) |
| `remote` | `light` (#85, `learn: true` only) | `{"enabled": true, "order"?: "GRB"}` | `{"switch", "colors", "brightness"}`: used as a light; `switch`/`color` come and go with it ([[IR-LED-Strips]]) |
| `media` | `apps` | – | `{"apps": [{"id": "netflix", "label": "Netflix"}, …]}` |
| `media` | `launch` | `{"app": "netflix"}` | `{}` |
| `media` | `channels` | `{"query"?: "pro", "offset"?: 0, "limit"?: 100}` (limit ≤ 500) | `{"channels": [{"id","number","name"}, …], "total": 7}`: one page of the matching channels |
| `media` | `tune` | `{"channel": "<id from channels>"}` | `{}` |
| `cover` (#77) | `open`, `close`, `stop` | – | `{}`: the movement then shows as `device_changed` (`moving`, then the new `position`) |

**The channel search** works the same for every TV: digits find channel
**numbers** starting with them (the exact one first); any text finds
**names** containing it, ignoring case and accents ("stiri" finds
"Știri"). A TV can have thousands of channels, so a client gets pages;
`total` says how many match. Opening the list (no query, offset 0) makes
the hub fetch it from the TV again.

**Adding devices (#40).** The hub runs the wizard; a client draws the
current step and sends answers. One session per connection (a new start
replaces it), forgotten after 10 minutes without an answer. Full
background on [[Device-Templates]].

| Request | Reply |
|---|---|
| `{"action":"list_found"}` | `{"type":"found","devices":[{"template":"wled","name":"WLED-Desk","address":"192.168.1.139","values":{"host":"…","mac":"…"},"identity":"…"}]}`: found on the LAN, not added yet |
| `{"action":"discover_now"}` | `{"type":"ack"}`: a search round now (the list changes later: `found_changed`) |
| `{"action":"list_templates"}` | `{"type":"templates","templates":[{"id":"wled","name":"WLED light","category":"lighting","description":"…","variants":[{"id":"guided","label":"Find it automatically"},…],"can_reauth":false,"can_reconfigure":true}]}`, sorted by category, then name |
| `{"action":"wizard_start","template":"wled","variant":"advanced"}` (`variant` optional: default the first); or `"found":"192.168.1.139"` (a device from `list_found`: its discover step is skipped) | `wizard_step` |
| `{"action":"wizard_answer","session":"…","values":{…}}` | the next `wizard_step`, or `wizard_error` (the step stays) |
| `{"action":"wizard_back","session":"…"}` | the previous `wizard_step` (answers kept) |
| `{"action":"wizard_finish","session":"…","name":"Desk strip","room":"Office"}` | `{"type":"device","device":{…}}`: added, its adapter running |
| `{"action":"wizard_cancel","session":"…"}` | `{"type":"ack"}` |
| `{"action":"wizard_reauth","device":"lg-tv-webos"}` | `wizard_step`: "pair again" for an existing device |
| `{"action":"wizard_reconfigure","device":"wled-6b33ac"}` | `wizard_step`: "change settings" |

**`wizard_step`**: `{"type":"wizard_step","session":"…","template":"wled","variant":"guided","number":1,"step":"…", …}`,
plus, by `step`:

| `step` | Extra fields | The client answers (`values`) |
|---|---|---|
| `info` | `text`, `image`? | `{}` |
| `discover` | `found`: `[{"address","name"}]` | `{"found":"<address>"}`, or `{}` = search again (the step comes back refreshed) |
| `form` | `fields`: `[{"id","type","label","hint","required","choices"?,"value"?}]` (`value`: prefilled, never for `secret`) | `{"<id>": value, …}` |
| `choice` | `field` (as above, `type` `choice`) | `{"<id>": value}` |
| `confirm_on_device` | `hint`, `hints`, `timeout_s` | `{}` **at once**; the reply comes when the person confirmed on the device (or the time ran out). Show the hint and a countdown meanwhile. |
| `code_from_device` | `field` | `{"<id>": code}` |
| `test` | – | `{}` **at once**; show "Testing…" until the reply |
| `name` | `name`, `room` (suggested), `summary` ("WLED 16.0.1") | → `wizard_finish` with name and room |
| `save` | `device` (its name), `summary` | → `wizard_finish` (name/room not needed) |

**`wizard_error`**: `{"type":"wizard_error","session":"…","field":"host","message":"Address: an IP address like 192.168.1.50, or a name like wled.local.","detail":"…"}`
(`field` and `detail` optional). `message` is for people; `detail` is the
technical cause. A `session` of `""` means it never started (unknown type,
device gone).

The wizard is allowed on both doors: a paired phone may add devices.

**Events** (after `subscribe`):

| Event | When |
|---|---|
| `{"type":"device_changed","device":{...}}` | added, or anything about it changed |
| `{"type":"device_removed","id":"lamp-1"}` | removed (locally or by deleting its AWS shadow) |
| `{"type":"events_lost"}` | the client fell > 64 events behind: call `list_devices` again |
| `{"type":"settings_changed","mode":...,"accent":...,"density":...,"time_zone":...}` | the hub's settings changed, from any client (#39) |
| `{"type":"found_changed"}` | the "found on your network" list changed (#40): call `list_found` |

A command that changes nothing (a lamp that's already on, set to on) is
answered but produces **no event** and no flash write. **Recommended client
start:** `subscribe`, *then* `list_devices`, so nothing that changes in
between is missed. That's what the touchscreen does.

**`command`** replaces the capability's whole state. Examples:

```json
{"action":"command","id":"ld7","capability":"switch","value":{"on":true}}
{"action":"command","id":"bulb","capability":"color","value":{"hex":"#FF0000"}}
{"action":"command","id":"bulb","capability":"color","value":{"kelvin":2700}}
{"action":"command","id":"lg-tv-webos","capability":"media","value":{"volume":10,"muted":false,"input":"TV"}}
```

A command to hardware that can't carry it out fails with the reason, e.g.
"can't reach 192.168.1.139: …", "The TV is off. Switch it on first.", "The
TV can't be controlled: it needs to be paired again."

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
`on`/`off`, `rename`, `remove`, `watch` for live events; since #40 `found`,
`discover`, `templates`, and the wizard step by step: `add-device`,
`reconfigure`, `pair-again`; since #44 `press <id> <BUTTON>`, `type <id>
'<text>'` and `action <id> <capability> <name> ['<args>']`).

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

**Since #40:** a card whose device isn't online is dimmed, with the reason
under its name ("Offline", "Needs pairing again" + a **Pair again**
button). A TV card has a volume bar, Mute, and a button per input (Live
TV, HDMI 1…), what's on screen ("Live TV • 5 Pro TV") and a **Remote**
button (#44): Home/Back/Menu, arrows and OK, volume, mute, channel ±,
media keys, **Apps**, **Channels** (search + "show more") and a
**Keyboard** for the TV's text fields. Tapping a device's name opens its
details: Change settings, Pair again, Remove. **+** in the header, or the "new devices found" banner,
opens Add a device (see [[Device-Templates]]).

**Accented names render:** the software renderer only draws characters
embedded at build time. `theme.slint`'s `Glyphs` lists the accented Latin
letters (Latin-1, Latin Extended-A, Romanian `ș ț`) and `° • € ...` so names
like `Café` / `Bucătărie` and units like `°C` show correctly. Cyrillic, CJK
and emoji still don't.
