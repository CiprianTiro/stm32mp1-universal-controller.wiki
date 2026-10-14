# Cloud Sync: MQTT, mTLS and the Device Shadow

How `backend_daemon` talks to the cloud
([#26](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/26)):
who the board says it is, which topics it uses, where its per-device
identity lives, how it survives the cloud going away, and a real bug the
outage tests found. Code: `linux_a7/backend_daemon/src/mqtt.rs`. Dev broker
and scripts: `tools/mqtt-dev-broker/` (its README has the full command list).
Companion to [[A7-Software-Architecture]] (where `mqtt.rs` sits) and
[[M4-Firmware]] (the other end of the LED).

Status as of 2026-09-23: **running against AWS IoT Core** (eu-central-1,
thing `dk2-01`), verified end to end on the DK2 in both directions. It was
first developed against a local Mosquitto broker that mimics AWS (mTLS, AWS
topic names, per-device access rules); switching was a config change on the
board, no code change. Real AWS then exposed one bug the dev broker couldn't
(see "Clearing desired" below). Since
[#29](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/29)
every report also carries the hub's health (`system` section).

## 🧭 The shape of it

```
                    TLS 1.3, port 8883, both sides show a certificate
 DK2 (thing "dk2-01") ◀══════════════════════════════════════▶ broker
  backend_daemon/mqtt.rs                                       (AWS IoT Core; Mosquitto for dev)
   │  hub health:  $aws/things/dk2-01/shadow/update                 (classic shadow, hourly + on alarm, #108)
   │  per device:  $aws/things/dk2-01/shadow/name/<id>/update       (named shadow, on change)
   │  listens:     $aws/things/dk2-01/shadow/name/+/update/delta    commands
   │               $aws/things/dk2-01/shadow/name/+/get/accepted    pending commands after reconnect
   │               $aws/things/dk2-01/shadow/name/+/delete/accepted a device's shadow was deleted
   │
   ├── state.rs   generic devices ("lamp-1", ...), a property bag each
   └── rpmsg.rs   the real LED, reported as device "ld7"
```

Decisions (DoD item 1):

| Question | Choice | Why |
|---|---|---|
| Which broker | **AWS IoT Core** as the target; a local Mosquitto for development | Most widely used managed IoT broker; has a free tier; its Device Shadow is exactly the "device twin" this project wanted |
| Own topics or the broker's shadow? | **AWS Device Shadows** replace the hand-rolled `hub/devices/state` + `hub/commands` from #15 | The shadow service stores desired vs. reported state and computes the difference, including commands sent while the board was offline. Rebuilding that ourselves would be reinventing it. |
| One shadow or one per device? | **One named shadow per device** + the classic shadow for the hub itself ([#31](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/31); #26 started with all devices in one map) | AWS then knows each device as a separate item: listed in the console, deletable there, commands per device, and a change to one lamp only sends that lamp's few bytes |
| Authentication | **Mutual TLS**, one X.509 certificate per board, no passwords | What AWS IoT requires anyway; a leaked certificate affects one board, not the fleet |
| Identity | MQTT client ID = thing name (`dk2-01`); dev broker: also the certificate CN, AWS: the certificate attached to the thing | The broker's access rules key on it, so a board can only use its own topics |

## 📄 The shadows: one per device (#31)

```
Thing dk2-01
├── Classic Shadow      {"state":{"reported":{"system":{...}}}}        the hub's health (#29)
├── Named shadow ld7    {"state":{"reported":{"on":true}}}              the real LED
└── Named shadow lamp-1 {"state":{"reported":{"on":true,"brightness":80}}}
```

The console lists them under **Things → dk2-01 → Device Shadows**: that's
the hub's device list.

| What happens | What the board does |
|---|---|
| A device changes (touchscreen, LAN, cloud) | Publishes **only that device's** named shadow, within ~1 s |
| Nothing changes | Devices aren't repeated; only the classic `system` report goes out, **hourly** (`MQTT_REPORT_INTERVAL`), or at once on an alarm (see [Cost](#-cost-staying-at-000-108)) |
| Only a device's **readings** change (watts, temperature, a cleaning vacuum's battery) | Held back: at most one report per device every **6 h** (`MQTT_READINGS_INTERVAL`); any other change sends at once with the latest readings (#108) |
| (Re)connect | Sends every device, **asks each shadow for pending commands** (`get`), deletes shadows of devices removed while offline, and removes the old `devices` map from the classic shadow (one-time migration from #26/#29) |
| Delta on `name/<id>/update/delta` | Turns each `desired.capabilities.<cap>` into a command through `control.rs` (same checks as the touchscreen; `ld7` → M4), then reports and clears `desired`. Since #34, see [[Device-Model]] |
| **Shadow deleted in AWS** (console) | Removes the device from the hub: gone from the touchscreen and LAN clients too |
| **Device removed on the LAN** (`remove_device`) | Deletes its named shadow in AWS |
| `ld7`'s shadow deleted in AWS | It's hardware and can't be removed: logs it and recreates the shadow |
| Device id not valid as a shadow name | Refused by `ws.rs` with a clear error. AWS allows `a-z A-Z 0-9 - _ :`, max 64; `/`, spaces, `+`/`#` would break the topic |

**How the board knows what to send** (`mqtt.rs` → `reporting_task`, the
only place that publishes): it remembers what it last sent per device
(`published`) and, whenever something may have changed, compares that with
what the hub has now (`shadow::changes`): new or changed → report, gone →
delete. So nothing has to tell it *which* device changed. All topic/JSON
logic is in `shadow.rs`, pure functions with unit tests.

Two races that had to be closed (both are explained in the code comments):
- **Cloud deletes a device**: the reporting task removes it from `state.rs`
  **itself and waits for confirmation** before doing anything else. Otherwise
  a publish triggered in between (e.g. the LED changing) could still see the
  device and recreate its shadow.
- **Our own delete echoes back**: AWS confirms every delete on
  `delete/accepted`, also the ones the board made. The board recognises its
  own (the device is already out of `published`) and ignores it.

Also note: after a board reconnects, "applying desired state" can appear
2–3× for one offline command. That's the delta (triggered by the reconnect
report) plus the `get/accepted` answer, and it's harmless because
applying the same state twice changes nothing.

**Across restarts (#33):** devices are saved on `/usr/local` (see
[[A7-Software-Architecture]], "Persistent device registry"), so they come
back after a restart. That leaves one gap: a device removed while AWS
was unreachable, followed by a restart before reconnecting. AWS can only
*list* a thing's named shadows through its HTTPS API, not over MQTT, so
the board can't ask "which shadows exist?". So `mqtt.rs` saves that list
itself (`shadows.json`: the ids it has published). At start those ids are
put back into `published`, and the first sync after connecting deletes
every shadow whose device is gone (`mqtt: fan was removed, deleting its
shadow`). `ld7` is left out, since it's hardware and its shadow is never stale.
Verified on the DK2 by blocking the AWS endpoint in `/etc/hosts`, removing a
device, restarting, and unblocking. Shadows created *before* #33 aren't in the
list; delete those once by hand in the console.

The dashboard's Devices table still lists a deleted device: it's built from
the log history (last reported state), not from AWS. The console
(Things → dk2-01 → Device Shadows) is the real list.
- **`ld7` is special.** It is the board's real LED, and its truth is
  whatever the M4 says, not a stored value. So it isn't in `state.rs`:
  - `rpmsg.rs` writes every M4-confirmed LED state into a Tokio **`watch`
    channel**, a single slot holding the latest value that other tasks can
    read and be woken on when it changes;
  - `mqtt.rs` adds `ld7` to each report from that slot, and turns an `ld7`
    delta into an RPMsg `SetLed` command;
  - `ui_layer` re-reads the LED state once a second, so a command from the
    cloud also appears on the touchscreen.

  Net effect: tapping the screen shows up in the cloud within ~150 ms, and a
  cloud command switches the physical LED within ~150 ms.

### Clearing `desired` after a command (bug found on real AWS)

AWS **keeps** `desired` in the shadow until someone deletes it, and sends a
new delta whenever `reported` differs from it. So after the cloud once said
"ld7 on", turning the LED off on the touchscreen made AWS immediately send
"turn it on" again: the old command overrode local control forever. The dev
broker has no shadow service, so it could never show this.

Fix: after carrying out a delta, the board's report also deletes
`desired` (in a shadow update, `null` means "delete"). Per device shadow:

```json
{"state":{"reported":{"on":true},"desired":null}}
```

This is AWS's documented pattern for devices that can also be changed
locally. `desired` is now only non-empty while a command is in flight.

## 🩺 Health telemetry: the `system` section (#29)

Every report also includes the hub's own health, read by `health.rs` straight
from `/proc`, `/sys` and `statvfs` (no `top`/`df` processes):

| Field | Meaning | Source |
|---|---|---|
| `cpu_percent` | Both cores, busy share **since the previous report** (`null` in the very first one) | two `/proc/stat` readings |
| `memory.used_percent`, `available_mb` | Based on `MemAvailable`, not `MemFree` (Linux's disk cache counts as available) | `/proc/meminfo` |
| `temperature_c` | SoC die sensor (`cpu-thermal`) | `/sys/class/thermal/thermal_zone0/temp` |
| `disk.rootfs_used_percent`, `userfs_used_percent` | Same formula as `df`'s Use% | `statvfs("/")`, `statvfs("/usr/local")` |
| `uptime_s` | Seconds since boot. **Drops to ~0 after every reboot**, so it's a reboot detector | `/proc/uptime` |
| `device_count` | Devices the hub manages (`state.rs` + `ld7`) | the report itself |
| `local_clients` | WebSocket clients connected at that moment (touchscreen UI, phones) | counter in `ws.rs` |
| `m4` | Cortex-M4 state, e.g. `running`, `offline` | `/sys/class/remoteproc/remoteproc0/state` |
| `version` | Daemon version, baked in at compile time | `Cargo.toml` |

A value that can't be read becomes `null`; it never blocks the report.
Verified on the DK2 against AWS on 2026-09-23 (values cross-checked with
`free`, `df`, `top` on the board; a LAN `update_device` appeared in AWS
within the same second).

Gotcha while testing: `local_clients` counts clients **at the moment the
report is built**. A script that connects, sends one message and closes
right away is usually gone by then, so only long-lived clients (the UI, an
open phone app) show up.

## 💶 Cost: staying at $0.00 (#108)

**What AWS bills** (Billing → Bills, Oct 1–14 2026, before the change:
$0.32 + $0.05 tax, everything in *IoT, EU (Frankfurt)*):

| Line | Count | Cost |
|---|---|---|
| Device Shadow operations ($1.50/M) | 83,760 | $0.13 |
| Messages ($1.20/M, per 5 KB) | 95,596 | $0.11 |
| Rules triggered + actions ($0.18/M each) | 82,946 each | $0.02 |
| Connection minutes ($0.096/M) | 6,986 | $0.00 |

CloudWatch, S3 and Glue were $0.00. **MQTT keep-alive pings are not billed**
(AWS pricing page), so the 30 s keep-alive stays. Each report to a shadow
costs one message + one shadow update + one rule trigger and action: about
**$3 per million**. For the invoice to round to $0.00 the hub has to stay
under roughly **1,500 reports a month** (~50 a day).

**Where they came from:** measured with the hub's own count (see below):

| Source | Before | Now |
|---|---|---|
| Hub health (classic shadow) | every 10 s (~260k/month) | hourly + at once on an alarm |
| Shelly plug: watts/voltage/current change on every poll | every ~10 s (~250k/month) | ≤ 4 a day |
| Roborock while cleaning: battery, minutes | every 5 s | ≤ 4 a day (state changes still instant) |
| Room sensor: temperature, humidity | every minute | ≤ 4 a day |

**The rules** (`mqtt.rs`, `shadow.rs`, `health.rs`):

* **Instant, as before:** everything a person or an automation changes
  (on/off, brightness, colour, volume, thermostat target/mode, vacuum
  started/docked/error), online/offline, name, room, devices added/removed.
* **Readings, at most every 6 h per device** (`MQTT_READINGS_INTERVAL`,
  seconds): the `sensor` and `energy` capabilities, a vacuum's `battery`,
  `minutes`, `parts`, `totals`, a climate device's `current` temperature
  (`shadow::READING_CAPABILITIES` / `READING_FIELDS`). They ride along with
  any instant report, so they're often fresher.
* **Hub health hourly** (`MQTT_REPORT_INTERVAL`, seconds), and at once
  (checked locally every 30 s, `health::Significant`) when: the M4 stops or
  starts, the SoC goes above 75 °C or back below 70 °C (a gap, so it
  doesn't flap), the rootfs or userfs reaches 90 %, or the device count
  changes. A new network link or a restart reconnects, and every reconnect
  reports anyway.
* **Only the cloud's copy is paced.** The touchscreen, the wall panel, the
  phone on the LAN and automations get every reading live.

Back to the old behaviour for debugging, in `/etc/default/backend-daemon`:
`MQTT_REPORT_INTERVAL=10` and `MQTT_READINGS_INTERVAL=1`.

**Watching it:** once an hour the hub logs what it sent, per shadow:

```
journalctl -u backend-daemon | grep "mqtt: sent in the last"
mqtt: sent in the last 60 min: 9 (hub 1, wiz-light 4, shelly-plug 2, ...)
```

A device that shows up with dozens per hour is the next thing to look at.

## 📈 Graphs in AWS: the CloudWatch dashboard

The shadow page only shows the latest JSON. For graphs over time, every
report is copied into **CloudWatch Logs** and graphed from there with
queries. Set up entirely in the console (eu-central-1), no code on the board:

```
board ──report──▶ AWS IoT shadow ──update/accepted──▶ IoT Rule ──▶ CloudWatch Logs ──▶ dashboard "Hub-dk2-01"
```

**Why logs rather than one CloudWatch metric per value:** the Rule stores
the *whole* report and never has to change. A field added to the board later
(a new `system` value, a new device) is stored automatically and can be
graphed by just adding a widget, including data recorded before anyone thought
of graphing it. Log volume: one health report an hour since #108 (was every
10 s, ~260 MB/month), far inside the free 5 GB. In the widget queries,
`bin(1h)` now fits the health data better than `bin(1m)`.
The trade-off: alarms ("email me above 70 °C") need an extra *metric filter*
on the log group (not set up yet).

**1. Log group:** CloudWatch → Logs → Log groups → Create:
`/iot/dk2/shadow-reports`, retention **1 month** (keeps the cost bounded).

**2. IoT Rule:** IoT Core → Message routing → Rules → Create
`shadow_reports_to_logs`, SQL version `2016-03-23`:
```sql
SELECT state.reported AS reported, topic(3) AS thing
FROM '$aws/things/+/shadow/update/accepted'
WHERE isUndefined(state.reported.system) = false
```
- `update/accepted`: only reports AWS actually accepted into the shadow.
- `+` and `topic(3)`: any thing, and each log entry records which one sent
  it (`thing`), so the same Rule works for a fleet.
- The `WHERE` drops messages without `system`, e.g. a `desired` command
  typed in the console, so they don't show up as gaps in the graphs.

Action: **CloudWatch logs** → the log group above, IAM role: *Create new
role* `iot-to-cloudwatch-logs`, batch mode off.

**2b. Second IoT Rule for the device shadows (#31):**
`device_shadows_to_logs`, same log group, **existing** role
`iot-to-cloudwatch-logs`:
```sql
SELECT state.reported AS reported, topic(3) AS thing, topic(6) AS device
FROM '$aws/things/+/shadow/name/+/update/accepted'
WHERE isUndefined(state.reported) = false
```
`topic(6)` is the device name (`$aws/things/dk2-01/shadow/name/`**`lamp-1`**`/...`).
Device entries only appear when a device changes, since devices aren't
repeated on the timer. Each report becomes its own
log stream with a random name (`shadow_reports_to_logs-<n>`). That's normal
for this action; queries read across all of them.

**3. Dashboard widgets** (Logs → Log Analytics, formerly *Logs Insights*;
pick the log group, write the query, Run, then **Actions → Add to
dashboard**). In the new Log Analytics editor, line 1 (`SOURCE ...`) is
generated from the log-group picker; the queries below go after it.

| Widget | Type | Query |
|---|---|---|
| CPU & memory (%) | Line | `filter thing = "dk2-01" \| stats avg(reported.system.cpu_percent) as CPU_percent, avg(reported.system.memory.used_percent) as Memory_percent by bin(1m)` |
| Temperature (°C) | Line | `filter thing = "dk2-01" \| stats avg(reported.system.temperature_c) as Temperature_C by bin(1m)` |
| Hub status | Table ("View data"), 30m | `filter thing = "dk2-01" and ispresent(reported.system.uptime_s) \| sort @timestamp desc \| limit 1 \| fields reported.system.uptime_s as Uptime_s, reported.system.device_count as Devices, reported.system.local_clients as Clients, reported.system.m4 as M4, reported.system.disk.rootfs_used_percent as Rootfs_percent` |
| Devices | Table ("View data"), 1w | `filter thing = "dk2-01" and ispresent(device) \| stats latest(reported.name) as Name, latest(reported.capabilities.switch.on) as On, latest(reported.capabilities.dimmer.level) as Level, max(@timestamp) as Last_change by device` (since #34; before: `latest(reported.on)`) |

Temperature gets its own graph because its scale (~50) would flatten the
percentages. The Devices table uses a long time range (1w) because a device
that hasn't changed recently still has to show up; it lists the last known
state, so a device deleted since then stays listed until it ages out.

Gotcha: Logs Insights flattens JSON into leaf fields
(`reported.system.uptime_s`), so `ispresent(reported.system)` (an object)
is never true; test a leaf field instead. And `cpu_percent` is the two
**Cortex-A7** cores (Linux's `/proc/stat`). Linux can't see inside the M4. On the dashboard: set auto-refresh (▼ next to the refresh
button → 1 minute), and **Save**: autosave is off by default.

First observations (2026-09-23): memory flat at ~17.5 %, CPU ~0.3 % idle,
SoC 48–49 °C. CPU and temperature spiked together at the moment a new daemon
was deployed, and once more ~13 min later with no deploy. That's worth
watching for a pattern (a timer?) now that it's visible.

## 🔐 Identity and configuration live on the board, not in the image

Every unit runs the identical image. What makes a board *this* board is
stored on the eMMC's **`userfs`** partition, mounted at `/usr/local`:

```
/usr/local/etc/universal-controller/
├── backend-daemon.env        MQTT_BROKER_HOST=..., MQTT_THING_NAME=dk2-01
└── mqtt/                     (mode 700)
    ├── ca.crt                who signed the broker's certificate
    ├── device.crt            this board's certificate
    └── device.key            (mode 600) its private key
```

- `backend-daemon.service` reads the env file with
  `EnvironmentFile=-...` (the `-` means "fine if missing": no file = cloud
  sync off, everything local still works). It uses `Wants=usr-local.mount`,
  not `Requires=`, so a storage problem can never take the local UI down.
- `/usr/local` survives rootfs updates (RAUC, #16) and stays writable once the
  rootfs becomes read-only (#18). Stretch goal not done: keeping the key in
  OP-TEE secure storage.
- **`make flash-hw` keeps userfs** (#56), so the identity survives a
  reflash. Only `FULL_FLASH=1 make flash-hw` wipes it; then either
  `make restore-userfs` (backup taken automatically before flashing) or
  re-run `provision_board.sh`. See [[Flashing-Guide]].

### Gotcha: the filesystems were far smaller than their partitions

Found while setting up the above. Bitbake builds each filesystem image just
big enough for its contents, and flashing writes it as-is into a much bigger
partition. The rest of the partition is simply unused:

| | Partition | Filesystem as flashed | Result |
|---|---|---|---|
| rootfs `/` | 3 GB | ~147 MB | **95% full** |
| userfs `/usr/local` | ~10 GB | ~3 MB | room for little more than the certificates |

Fix (`recipes-core/base-files/base-files_%.bbappend`): both `fstab` lines
carry **`x-systemd.growfs`**. On boot, systemd grows each ext4 to fill its
partition while it's mounted, and does nothing once it's already full size.
Flashing stays fast because the image files stay small. After the fix: `/` is
3.8 GB (4% used) and `/usr/local` is 11 GB. **Note for #18:** growing needs a
writable filesystem, so once `/` is read-only its growfs must go and the
image needs a fixed size instead.

## 🔁 Behaving well when the cloud is gone

| Rule | How |
|---|---|
| Local control never depends on the cloud | `mqtt.rs` is its own task; the touchscreen → `ws.rs` → `rpmsg.rs` → M4 path doesn't pass through it |
| Retry, but politely | Exponential backoff 1 → 2 → 4 … capped at **60 s** |
| Log changes, not attempts | A line for "connected", and one per *different* error. A 2-minute outage logs 3 lines in total |
| Don't fail TLS on a wrong clock | The DK2 has no battery-backed clock and boots with an old date, which makes every certificate look "not yet valid". `mqtt.rs` waits up to 60 s for NTP (kernel `adjtimex` `STA_UNSYNC` flag) before connecting |
| Catch commands sent while offline | On every connect, it publishes to `shadow/get`; AWS answers on `get/accepted` with any pending delta (the dev broker can't, see below) |

### 🐞 Bug found by the outage test: deaf after a long outage

**Symptom:** stop the broker for more than ~100 s and start it again. The
board reconnects and keeps reporting, but ignores every command until the
daemon restarts.

**Cause:** rumqttc's outgoing request queue holds 10 requests and is only
emptied while connected. The 10-second reports kept being queued during the
outage, so after ~100 s it was full. On reconnect, the board's
re-subscribe to `update/delta` didn't fit, and because it was called as
`let _ = client.try_subscribe(..)`, the failure vanished without a log line.
It also meant the cloud first got a batch of stale reports.

**Fix:** reports are only queued while connected (a shared `AtomicBool`
set by the event loop), a failed subscribe is logged instead of ignored,
and one fresh report is sent right after each reconnect.

**Lesson:** `let _ =` on a `Result` is a decision that the error doesn't
matter. For a subscribe request, it very much did.

## 🧪 How it was verified (DK2 + dev broker, 2026-09-23)

| Test | Result |
|---|---|
| Local tap → reported to the cloud | ✅ ~150 ms |
| Cloud delta → physical LED + screen | ✅ ~150 ms |
| LED control with the broker stopped | ✅ every command answered |
| Log lines during a 2-min outage | ✅ 3 |
| Cloud command after a 130 s outage | ✅ (failed before the fix above) |
| First report after reconnect is current | ✅ |
| Connect without a client certificate | ✅ rejected |
| Plaintext port 1883 | ✅ closed |
| `dk2-01` reading / forging `dk2-02` topics | ✅ blocked by the broker's access rules |

## 🧰 Dev broker cheat sheet

```bash
cd tools/mqtt-dev-broker
./gen_certs.sh <PC-IP> && ./gen_certs.sh <PC-IP> operator   # once
docker compose up -d                                        # broker on :8883
./provision_board.sh stm32mp1.local <PC-IP>                 # once per board (kept across flashes)

X="docker exec uc-mqtt-dev-broker"
H="-h 127.0.0.1 -p 8883 --cafile /mosquitto/certs/ca.crt"
O="--cert /mosquitto/certs/operator.crt --key /mosquitto/certs/operator.key"
$X mosquitto_sub $H $O -t '$aws/things/dk2-01/shadow/#' -v            # watch
$X mosquitto_pub $H $O -t '$aws/things/dk2-01/shadow/name/ld7/update/delta' \
   -m '{"state":{"on":true}}'                                          # command
$X mosquitto_pub $H $O -t '$aws/things/dk2-01/shadow/name/lamp-1/delete/accepted' \
   -m '{}'                                        # pretend the cloud deleted lamp-1
```

**⚠️ Mosquitto is only a relay, not a shadow service.** On AWS you would
write `desired` to `shadow/update` and AWS would generate `update/delta` and
answer on `update/accepted`. Mosquitto does neither, so with the dev broker:
listen on `shadow/#` (nothing ever appears on `update/accepted`), and send
commands straight to `update/delta`.

## ☁️ AWS IoT Core setup (done 2026-09-23)

**In the console** (IoT Core, region eu-central-1):
1. **Security → Policies → Create policy** `dk2-shadow-policy`. It allows
   only the shadow actions the board needs, for **its own** thing (version 2,
   with the named-shadow lines from #31; edit via *Edit active version* →
   *Set as active* → *Save as new version*):
   ```json
   {"Version":"2012-10-17","Statement":[
    {"Effect":"Allow","Action":"iot:Connect","Resource":"arn:aws:iot:*:*:client/${iot:Connection.Thing.ThingName}"},
    {"Effect":"Allow","Action":"iot:Publish","Resource":[
      "arn:aws:iot:*:*:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/update",
      "arn:aws:iot:*:*:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/get",
      "arn:aws:iot:*:*:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/name/*/update",
      "arn:aws:iot:*:*:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/name/*/get",
      "arn:aws:iot:*:*:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/name/*/delete"]},
    {"Effect":"Allow","Action":"iot:Subscribe","Resource":[
      "arn:aws:iot:*:*:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/shadow/update/delta",
      "arn:aws:iot:*:*:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/shadow/get/accepted",
      "arn:aws:iot:*:*:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/shadow/name/*/update/delta",
      "arn:aws:iot:*:*:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/shadow/name/*/get/accepted",
      "arn:aws:iot:*:*:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/shadow/name/*/delete/accepted"]},
    {"Effect":"Allow","Action":"iot:Receive","Resource":[
      "arn:aws:iot:*:*:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/update/delta",
      "arn:aws:iot:*:*:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/get/accepted",
      "arn:aws:iot:*:*:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/name/*/update/delta",
      "arn:aws:iot:*:*:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/name/*/get/accepted",
      "arn:aws:iot:*:*:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/name/*/delete/accepted"]}
   ]}
   ```
   `${iot:Connection.Thing.ThingName}` = "whichever thing is connected", so
   one policy serves every board and each one only reaches its own shadows.
   It only works because the MQTT client ID equals the thing name. If the
   policy doesn't allow a subscription, AWS drops the whole connection:
   "connected" followed by an immediate disconnect in the log means check
   the policy first.
2. **Things → Create single thing** `dk2-01`, **auto-generate certificate**,
   attach the policy, and download the device certificate, the **private key
   (offered only once)** and `AmazonRootCA1.pem`.
3. The endpoint (`<id>-ats.iot.eu-central-1.amazonaws.com`) is under
   **Connect → Domain configurations** (`iot:Data-ATS`), or run
   `aws iot describe-endpoint --endpoint-type iot:Data-ATS` in CloudShell.

**On the PC / board:** copy the files into `tools/mqtt-dev-broker/certs/aws/`
(git-ignored) as `ca.crt`, `dk2-01.crt` and `dk2-01.key`, then:
```bash
CERTS_DIR=certs/aws ./tools/mqtt-dev-broker/provision_board.sh stm32mp1.local <endpoint>
```
(Without `CERTS_DIR` and with the PC's IP, the same script switches back to
the dev broker.) Note that AWS certificates don't carry the thing name
(the CN is just "AWS IoT Certificate"); AWS links certificate → thing
when you attach it.

**Testing from the console:** **Test → MQTT test client**:
- Subscribe to `$aws/things/dk2-01/shadow/#` to see every report, plus
  AWS's own `update/accepted` and `update/documents` answers.
- Publish to `$aws/things/dk2-01/shadow/name/ld7/update`:
  `{"state":{"desired":{"on":true}}}`. AWS computes the delta and the LED
  switches. `{"state":{"desired":null}}` wipes a pending command.
- **Things → dk2-01 → Device Shadows** lists the devices; select one →
  **Delete** removes it from the hub. **Classic Shadow** shows `system`.
- Offline test (verified): stop `backend-daemon`, publish a `desired`, start
  it again: the LED switches within a second of reconnecting.

### Gotcha: the ISP's DNS didn't know the new endpoint

Right after creating it, the board failed with `failed to lookup address
information: Name or service not known`. Cloudflare and Google resolved the
endpoint fine; the ISP's resolver (handed out by the router) kept a cached
"no such name", probably from a lookup made before the endpoint existed.

Permanent fix, in the image:
- `recipes-core/resolved-public-dns`: a `resolved.conf.d` drop-in with
  `DNS=1.1.1.1 8.8.8.8 ...` as **global** servers, used alongside the
  router's. (`FallbackDNS=` would not have helped: it is only used when no
  DNS server is known at all, and DHCP always provides some.)
- `recipes-core/systemd/systemd_%.bbappend`: `RESOLV_CONF = "stub-resolv"`,
  so `/etc/resolv.conf` points to resolved's stub at `127.0.0.53`. Poky's
  default ("uplink") lists the raw servers, and programs only ever try the
  first three, so the router's DNS would never be used, and a network that
  blocks public DNS would break. Through the stub, resolved asks **all**
  servers and returns the **first successful** answer.

## 🧯 Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `failed to lookup address information` for the AWS endpoint | DNS (see the DNS gotcha above) | Check `resolvectl query <endpoint>`; image without the DNS fix: `resolvectl dns end0 1.1.1.1` until reboot |
| LED switches back right after a local tap | Stale `desired` in the AWS shadow (daemon older than the "clearing desired" fix) | Publish `{"state":{"desired":null}}` once; update the daemon |
| `system` fields `null` | That source doesn't exist (e.g. QEMU: no thermal zone, no M4) | Expected |
| `mqtt: MQTT_BROKER_HOST not set, cloud sync disabled` | No env file (new board, or `FULL_FLASH=1`) | `make restore-userfs`, or run `provision_board.sh` |
| `cannot read .../device.crt` | Certificates missing | Run `provision_board.sh` |
| TLS errors right after boot | Clock not synced yet | Normally handled by the NTP wait; check `timedatectl` |
| TLS "certificate not valid for name" | PC's IP changed since `gen_certs.sh` | Delete `certs/server.*`, re-run `gen_certs.sh <new-IP>`, restart broker |
| Nothing on `update/accepted` | Dev broker has no shadow service | Listen on `shadow/#` instead |
| Delta sent to `shadow/update` does nothing | Same | Publish to `update/delta` |
| Screen tap not in the shadow | Old daemon without `ld7` support | Rebuild/redeploy `backend-daemon` |
| `df -h /` shows ~150 MB | Image without the growfs fix | Rebuild + reflash; check `systemctl status systemd-growfs-root` |
