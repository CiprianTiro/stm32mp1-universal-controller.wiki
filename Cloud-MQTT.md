# Cloud Sync: MQTT, mTLS and the Device Shadow

How `backend_daemon` talks to the cloud
([#26](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/26)):
who the board says it is, which topics it uses, where its per-device
identity lives, how it survives the cloud going away, and a real bug the
outage tests found. Code: `linux_a7/backend_daemon/src/mqtt.rs`. Dev broker
and scripts: `tools/mqtt-dev-broker/` (its README has the full command list).
Companion to [[A7-Software-Architecture]] (where `mqtt.rs` sits) and
[[M4-Firmware]] (the other end of the LED).

Status as of 2026-09-23: verified end to end on the DK2 against a local
Mosquitto broker that mimics AWS IoT Core (mTLS, AWS topic names, per-device
access rules). **AWS IoT Core itself is not connected yet**. Switching to
it is a config change on the board, no code change (see the last section).

## 🧭 The shape of it

```
                    TLS 1.3, port 8883, both sides show a certificate
 DK2 (thing "dk2-01") ◀══════════════════════════════════════▶ broker
  backend_daemon/mqtt.rs                                       (Mosquitto now, AWS IoT Core later)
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
| Identity | Certificate Common Name = MQTT client ID = thing name (`dk2-01`) | The broker's access rules key on it, so a board can only use its own topics |

## 📄 The shadow document

Everything the board owns sits under one `devices` key:

```json
reported: {"state":{"reported":{"devices":{"ld7":{"on":true},"lamp-1":{"on":false}}}}}
delta:    {"version":7,"state":{"devices":{"ld7":{"on":false}}}, ...}
```

- The board publishes `reported` **every 10 s**, **immediately when the LED
  changes**, **right after every (re)connect**, and right after applying a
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

## ☁️ Switching to AWS IoT Core (next step)

No code change. In the AWS console: create a Thing `dk2-01`, let AWS
generate its certificate, and attach a policy allowing only
`$aws/things/dk2-01/shadow/*`. On the board: Amazon's root CA as `ca.crt`,
the Thing's certificate and key as `device.crt` / `device.key`, and
`MQTT_BROKER_HOST=<account>-ats.iot.<region>.amazonaws.com`. This is also the
first real test of the parts the dev broker can't imitate: AWS computing the
delta, and `get/accepted` delivering commands sent while offline.

## 🧯 Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `mqtt: MQTT_BROKER_HOST not set, cloud sync disabled` | No env file (e.g. just flashed) | Run `provision_board.sh` |
| `cannot read .../device.crt` | Certificates missing | Run `provision_board.sh` |
| TLS errors right after boot | Clock not synced yet | Normally handled by the NTP wait; check `timedatectl` |
| TLS "certificate not valid for name" | PC's IP changed since `gen_certs.sh` | Delete `certs/server.*`, re-run `gen_certs.sh <new-IP>`, restart broker |
| Nothing on `update/accepted` | Dev broker has no shadow service | Listen on `shadow/#` instead |
| Delta sent to `shadow/update` does nothing | Same | Publish to `update/delta` |
| Screen tap not in the shadow | Old daemon without `ld7` support | Rebuild/redeploy `backend-daemon` |
| `df -h /` shows ~150 MB | Image without the growfs fix | Rebuild + reflash; check `systemctl status systemd-growfs-root` |
