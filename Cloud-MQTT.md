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
   │  publishes:  $aws/things/dk2-01/shadow/update        {"state":{"reported":{...}}}
   │  listens:    $aws/things/dk2-01/shadow/update/delta  {"state":{...what to change...}}
   │              $aws/things/dk2-01/shadow/get/accepted  (AWS only: the full shadow)
   │
   ├── state.rs   generic devices ("lamp-1", ...), a property bag each
   └── rpmsg.rs   the real LED, reported as device "ld7"
```

Decisions (DoD item 1):

| Question | Choice | Why |
|---|---|---|
| Which broker | **AWS IoT Core** as the target; a local Mosquitto for development | Most widely used managed IoT broker; has a free tier; its Device Shadow is exactly the "device twin" this project wanted |
| Own topics or the broker's shadow? | **AWS's classic Device Shadow** replaces the hand-rolled `hub/devices/state` + `hub/commands` from #15 | The shadow service stores desired vs. reported state and computes the difference, including commands sent while the board was offline. Rebuilding that ourselves would be reinventing it. |
| Authentication | **Mutual TLS**, one X.509 certificate per board, no passwords | What AWS IoT requires anyway; a leaked certificate affects one board, not the fleet |
| Identity | MQTT client ID = thing name (`dk2-01`); dev broker: also the certificate CN, AWS: the certificate attached to the thing | The broker's access rules key on it, so a board can only use its own topics |

## 📄 The shadow document

Everything the board owns sits under one `devices` key:

```json
reported: {"state":{"reported":{"devices":{"ld7":{"on":true},"lamp-1":{"on":false}}}}}
delta:    {"version":7,"state":{"devices":{"ld7":{"on":false}}}, ...}
```

- The board publishes `reported` **every 10 s** (`MQTT_REPORT_INTERVAL` in
  the env file overrides it), **immediately when any device changes** (the
  LED, or a `state.rs` device changed over the LAN WebSocket, #29), **right after every (re)connect**, and right after applying a
  delta. The cloud keeps showing a delta until the board reports that it has
  caught up.
- A `delta` is merged into `state.rs` exactly like a WebSocket
  `update_device` would be.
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

Fix: after carrying out a delta, the board's report also deletes those
entries from `desired` (in a shadow update, `null` means "delete this key"):

```json
{"state":{"reported":{"devices":{"ld7":{"on":true}}},"desired":{"devices":{"ld7":null}}}}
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
of graphing it. Cost: ~1 KB per 10 s ≈ 260 MB/month, inside the free 5 GB.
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
role* `iot-to-cloudwatch-logs`, batch mode off. Each report becomes its own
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
| Latest status | Table ("View data") | `filter thing = "dk2-01" \| sort @timestamp desc \| limit 1 \| fields reported.system.uptime_s as Uptime_s, reported.system.device_count as Devices, reported.system.local_clients as Clients, reported.system.m4 as M4, reported.system.disk.rootfs_used_percent as Rootfs_percent, reported.devices.ld7.on as LED_on` |

Temperature gets its own graph because its scale (~50) would flatten the
percentages. On the dashboard: set auto-refresh (▼ next to the refresh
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
- **A full `make flash-hw` rewrites userfs**, so the identity has to be put
  back afterwards: `tools/mqtt-dev-broker/provision_board.sh stm32mp1.local <PC-IP>`.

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
./provision_board.sh stm32mp1.local <PC-IP>                 # after every flash

X="docker exec uc-mqtt-dev-broker"
H="-h 127.0.0.1 -p 8883 --cafile /mosquitto/certs/ca.crt"
O="--cert /mosquitto/certs/operator.crt --key /mosquitto/certs/operator.key"
$X mosquitto_sub $H $O -t '$aws/things/dk2-01/shadow/#' -v            # watch
$X mosquitto_pub $H $O -t '$aws/things/dk2-01/shadow/update/delta' \
   -m '{"state":{"devices":{"ld7":{"on":true}}}}'                     # command
```

**⚠️ Mosquitto is only a relay, not a shadow service.** On AWS you would
write `desired` to `shadow/update` and AWS would generate `update/delta` and
answer on `update/accepted`. Mosquitto does neither, so with the dev broker:
listen on `shadow/#` (nothing ever appears on `update/accepted`), and send
commands straight to `update/delta`.

## ☁️ AWS IoT Core setup (done 2026-09-23)

**In the console** (IoT Core, region eu-central-1):
1. **Security → Policies → Create policy** `dk2-shadow-policy`. It allows
   only the four shadow actions the board needs, for **its own** thing:
   ```json
   {"Version":"2012-10-17","Statement":[
    {"Effect":"Allow","Action":"iot:Connect","Resource":"arn:aws:iot:*:*:client/${iot:Connection.Thing.ThingName}"},
    {"Effect":"Allow","Action":"iot:Publish","Resource":[
      "arn:aws:iot:*:*:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/update",
      "arn:aws:iot:*:*:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/get"]},
    {"Effect":"Allow","Action":"iot:Subscribe","Resource":[
      "arn:aws:iot:*:*:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/shadow/update/delta",
      "arn:aws:iot:*:*:topicfilter/$aws/things/${iot:Connection.Thing.ThingName}/shadow/get/accepted"]},
    {"Effect":"Allow","Action":"iot:Receive","Resource":[
      "arn:aws:iot:*:*:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/update/delta",
      "arn:aws:iot:*:*:topic/$aws/things/${iot:Connection.Thing.ThingName}/shadow/get/accepted"]}
   ]}
   ```
   `${iot:Connection.Thing.ThingName}` = "whichever thing is connected", so
   one policy serves every board and each one only reaches its own shadow.
   It only works because the MQTT client ID equals the thing name.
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
- Publish to `$aws/things/dk2-01/shadow/update`:
  `{"state":{"desired":{"devices":{"ld7":{"on":true}}}}}`. AWS computes the
  delta and the LED switches. `{"state":{"desired":null}}` wipes all
  pending commands.
- **Things → dk2-01 → Device Shadows → Classic Shadow** shows the current
  document, including `system`.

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
| `mqtt: MQTT_BROKER_HOST not set, cloud sync disabled` | No env file (e.g. just flashed) | Run `provision_board.sh` |
| `cannot read .../device.crt` | Certificates missing | Run `provision_board.sh` |
| TLS errors right after boot | Clock not synced yet | Normally handled by the NTP wait; check `timedatectl` |
| TLS "certificate not valid for name" | PC's IP changed since `gen_certs.sh` | Delete `certs/server.*`, re-run `gen_certs.sh <new-IP>`, restart broker |
| Nothing on `update/accepted` | Dev broker has no shadow service | Listen on `shadow/#` instead |
| Delta sent to `shadow/update` does nothing | Same | Publish to `update/delta` |
| Screen tap not in the shadow | Old daemon without `ld7` support | Rebuild/redeploy `backend-daemon` |
| `df -h /` shows ~150 MB | Image without the growfs fix | Rebuild + reflash; check `systemctl status systemd-growfs-root` |
