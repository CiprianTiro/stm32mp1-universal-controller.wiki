# Scenes and Automations

> **Implemented in
> [#47](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/47)**
> (2026-10-02), verified on the DK2 with a real WiZ bulb and a real Shelly
> Plug S Gen3: scenes run from the touchscreen and the PC, an automation
> triggered by the plug, timed automations firing on the exact minute,
> switching automations off and on, and the log.

What turns a remote control into a hub. Everything runs **on the hub**
(`backend_daemon/src/automations.rs`): no internet needed, only a correct
clock.

- A **scene** is a named list of steps, run on request: "Movie" = TV on,
  hall light at 20 %, blind closed. From the touchscreen, the app, the
  cloud, or an automation.
- An **automation** is: **when** one of its triggers happens, **if** all
  its conditions hold, **do** its steps (or run a scene).

## 🧩 The format

Saved in `automations.json` next to the device registry (`store.rs`:
checksum, previous copy). Every save is checked exactly as the hub would
run it; a mistake comes back as a sentence ("step 2: there's no device
\"lamp-9\"").

### Scene

```jsonc
{
  "id": "movie",              // optional when saving: made from the name
  "name": "Movie",
  "steps": [
    { "device": "lg-tv-webos", "capability": "switch", "value": { "on": true } },
    { "device": "hall",        "capability": "dimmer", "value": { "level": 20 } },
    { "device": "blind",       "capability": "cover",  "action": "close" }
  ]
}
```

A **step** is one of:

| Step | Meaning |
|---|---|
| `{"device", "capability", "value"}` | a command, exactly like a tap on the device's card ([[Device-Model]]) |
| `{"device", "capability", "action", "args"?}` | an action (a cover's open/close/stop, a remote's button) |
| `{"scene": "<id>"}` | run a scene (automations only: scenes can't run scenes) |

Steps run one after the other. A failed step doesn't stop the rest (the
lights still go off if the TV doesn't answer), but a device that failed is
skipped for the rest of that run, so an unplugged bulb costs one timeout
and one line in the log, not one per step.

### Automation

```jsonc
{
  "id": "evening",
  "name": "Evening",
  "enabled": true,
  "triggers":   [ { "type": "sun", "event": "sunset", "offset_min": -15 } ],
  "conditions": [ { "type": "state", "device": "lg-tv-webos", "capability": "switch", "field": "on", "is": false } ],
  "steps":      [ { "scene": "cozy" } ]
}
```

**Triggers** (any one starts it):

| `type` | Fields | Fires |
|---|---|---|
| `time` | `at` `"HH:MM"`, `days`? (`["mon", …, "sun"]`, none = every day) | at that minute, hub time zone |
| `sun` | `event` `sunrise` / `sunset`, `offset_min` (−180…180), `days`? | at sunrise/sunset ± minutes (needs the location) |
| `state` | `device`, `capability`, `field`, `to`?, `from`? | when that value **changes** (to / from: only that change) |
| `threshold` | `device`, `capability`, `field`, `above` **or** `below` | when a number **crosses** the limit: once per crossing, not on every report while it stays there |

**Conditions** (all must hold at that moment):

| `type` | Fields | Holds |
|---|---|---|
| `time` | `after`?, `before`? (`"HH:MM"`), `days`? | inside the window; across midnight too (after 22:00, before 06:00) |
| `sun` | `is`: `day` / `night` | between sunrise and sunset, or not |
| `state` | `device`, `capability`, `field`, `is` | the device's value is that |
| `value` | `device`, `capability`, `field`, `above`?, `below`? | the number is in the range |

A **field** is a path into the capability's state: `on`, `level`,
`power_w`, `position`, `readings.temperature.value`. Numbers compare as
numbers (1 = 1.0).

Limits: 100 scenes, 100 automations, 50 steps each, 10 triggers and 10
conditions.

## 🔁 Loop protection

An automation must never keep itself running, or a ring of them each
other:

1. A device an automation just changed doesn't trigger **that**
   automation again for 5 s.
2. A change caused by an automation that triggers another one is one more
   link in a chain; after **5 links** the chain stops ("stopped: 5
   automations triggered each other in a row (a loop?)").
3. An automation that runs **more than 10 times in a minute** is switched
   off, and the log says why.

Tested with four automations flipping two switches forever (a on → b on →
a off → b off → …): the ring is stopped after 5 links.

## 🔐 Unlocking

#77's unlock rule holds here too: a step that unlocks must say
`{"state": "unlocked", "confirmed": true}`, so an automation can only
unlock a door where the person wrote that in, explicitly. "Save current
state" never captures a lock.

## ⏰ Time, sunrise and sunset

- Time and sun triggers are checked at the start of every minute, in the
  hub's **time zone** (Settings → Time zone).
- Only while the clock is **NTP-synced** (`adjtimex`, the same check
  `mqtt.rs` uses): the DK2 has no battery-backed clock, so after a power
  cut without internet it starts with a wrong date, and "07:30" would
  happen at a random moment. The journal says "the clock isn't synced
  (no NTP yet): time and sun triggers wait".
- Sunrise and sunset need the hub's **location** (Settings → Location, or
  `hub_ws.py <hub> set-location 44.43 26.10`). Computed on the hub with
  the NOAA solar formulas, within a minute or two of the almanac (tested
  for Bucharest in June and December, and polar night at Tromsø, where
  there is no sunrise). Without a location, sun triggers can't be saved.

## 📝 The log

The last **200** runs: when, what, why ("07:30", "Shelly plug:
switch.on is true", "touchscreen", "cloud", "run now"), ok or what
failed. Kept **in memory only**: it's for "what happened today", and
saving it would cost a flash write per run. Lost at a restart.

## 🖥️ On the touchscreen

| Where | What |
|---|---|
| Devices page | a row of **scene buttons** (2 on the touchscreen, 5 on a monitor) + **Scenes** |
| Settings → **Scenes** | the list: **Run**, **Delete** (asks once), **Save current state as a scene**: pick devices, each saved as it is now ("On, 30 %, 2700 K"), then name it |
| Settings → **Automations** | the list with a one-line summary ("At 07:30, Mon–Fri → Cozy"), on/off, **Run now**, **Delete**, **Log**, **New automation** |
| New automation | the simple editor: **when** (time with days / sunrise / sunset ± minutes / a device turns on / off) → **which scene** → **name** (suggested, editable) |
| Settings → **Location** | latitude, longitude, typed on the keyboard |

The screen's editor makes the common kinds only. Conditions, thresholds,
several steps: with the app (#48) or `hub_ws.py` (JSON), and then listed,
switched and run on the screen like the others.

## 🔌 Protocol

| Request | Reply |
|---|---|
| `{"action":"list_automations"}` | `{"type":"automations","scenes":[…],"automations":[…]}` |
| `{"action":"save_scene","scene":{…}}` | `automations` (all, afterwards) |
| `{"action":"capture_scene","name":"Cozy","devices":["wiz-light"]}` | `automations`: "save current state" |
| `{"action":"delete_scene","id":"cozy"}` | `automations`; refused if an automation runs it |
| `{"action":"run_scene","id":"cozy"}` | `ack` once done, or `error` with what failed |
| `{"action":"save_automation","automation":{…}}` | `automations` |
| `{"action":"delete_automation","id":"evening"}` | `automations` |
| `{"action":"set_automation_enabled","id":"evening","enabled":false}` | `automations` |
| `{"action":"run_automation","id":"evening"}` | `ack` / `error`: its steps now, without triggers or conditions |
| `{"action":"get_automation_log"}` | `{"type":"automation_log","entries":[{"at":1790937179,"kind":"scene","id","name","cause","ok","detail"?}]}` |
| `{"action":"set_settings","latitude":44.43,"longitude":26.1}` | `settings` |

After `subscribe` also: `automations_changed` (list again) and
`automation_ran` `{entry}`. From the PC: `tools/hub_ws.py <hub>
automations | save-scene | run-scene | save-automation | enable-automation
| disable-automation | run-automation | delete-… | log | set-location`.

## ☁️ From the cloud

The named shadow **`hub-scenes`** (next to the devices', see
[[Cloud-MQTT]]) reports the scenes as a list:

```json
{"state": {"reported": {"scenes": [{"id": "cozy", "name": "Cozy"}]}}}
```

Setting **desired** `{"run": "cozy"}` runs it; the report afterwards
clears the request. A request still pending when the hub (re)connects is
**cleared, not run**: a scene asked for hours ago shouldn't switch the
lights now. The id `hub-scenes` is reserved: no device may have it.

## ✅ Decisions (2026-10-02)

1. **Full editing in the Flutter app** moves to #48; this issue delivers
   the whole protocol (and `hub_ws.py`), and the simple editor on the
   screen.
2. **Location** as latitude/longitude in the hub settings.
3. **Log in memory**, last 200.
4. **Scenes from the cloud** included (named shadow `hub-scenes`).
5. Saving checks steps against the devices **as they are now** (a
   command a tap would be refused is refused here too); a device removed
   later makes that step fail at run time, said in the log.
