# Hub Device Services

> **Implemented in
> [#72](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/72)**
> (2026-10-02, PR #94). Verified on the DK2 with real devices: a Tasmota
> ESP32-S3 (switch, then battery sensor in deep sleep), WLED 16.0.1 on the
> same board, a Shelly Plug S Gen3 (webhooks) and a WiZ bulb (pushes).

Until #72 the hub always **called** its devices: it polled the WiZ bulb
every 5 s, the Shelly every 10 s. These services add the other direction,
**devices that tell the hub themselves**:

| Service | For | Where |
|---|---|---|
| Local MQTT broker | Tasmota, WLED's MQTT mode, ESPHome, DIY | Mosquitto, ports 1883 / 8883 |
| Webhooks | anything that can call a URL (Shelly actions, Tasmota rules, buttons) | `webhooks.rs`, port 8780 |
| WiZ pushes | WiZ lights | `adapters/wiz.rs`, UDP 38900 |
| Battery devices | sensors that wake, report, sleep | template `"power": "battery"` |
| New device waiting | a device knocking on the broker without a login | inbox ("found on your network") |

## 📨 The local MQTT broker

**Mosquitto 2.0.22** (meta-networking), its own service with the hub's
config (`recipes-connectivity/mosquitto/`): no anonymous logins,
persistence off, logs to the journal **and** as MQTT messages on
`$SYS/broker/log/…` (only the hub may read them).

- **Port 1883, plain MQTT, home network only.** WLED and normal Tasmota
  builds can't do TLS. Someone listening on the home network could read
  those devices' messages, but not act as another device (see logins).
- **Port 8883, MQTT over TLS** with the hub's own certificate (the same
  one as the LAN API), for devices that can (ESPHome).
- Runs as user `mosquitto` from the start (upstream's unit starts as root
  and drops privileges), sandboxed: `systemd-analyze security` **1.2 OK**.

**Logins and rules** are owned by `backend_daemon/src/broker.rs`:

- Every device gets **its own login**, made by the add-device wizard. The
  hub logs in as `hub`.
- Mosquitto only ever sees **hashes**: `passwd` lines
  `user:$7$101$<salt>$<hash>` (PBKDF2-HMAC-SHA512, 101 rounds, 12-byte
  salt; exactly `mosquitto_passwd`'s format, tested against Python's
  `hashlib`). The device's password itself is its device secret.
- `acl`: **each device may only use its own topics** (from its template:
  Tasmota `tele/<topic>/#` and `stat/<topic>/#` write, `cmnd/<topic>/#`
  read). Verified: a second login publishing on another device's topic is
  dropped by the broker.
- Every name and topic written into those files is checked (`valid_user`,
  `valid_topic`): a newline in a topic can't add a rule of its own.
- Files: `/usr/local/etc/universal-controller/broker/` (setgid folder,
  owned `hubd:mosquitto`, files 0640, the hub's own password in
  `hub.secret` 0600, which Mosquitto can't read). After a change,
  `hub-helper broker-reload` makes Mosquitto re-read them.
- **A removed device's login goes too** (`Broker::prune`, after every
  removal and hourly). Logins younger than 30 min are spared: the wizard
  makes them before the device exists.

Known: Mosquitto 2.0.22 warns that `passwd`/`acl` aren't owned by user
`mosquitto` ("future versions will refuse"). Not changed on purpose:
having root `chown` files in a folder `hubd` can write is a symlink hole.
When a Mosquitto release enforces it, the files move to a folder only
Mosquitto and a small root step touch.

## 🧩 The generic MQTT adapter (`"adapter": "mqtt"`)

Like the generic HTTP adapter (#75), a device type needs **only a
template**: an `mqtt` block says which topics carry its state and how it's
commanded. See [[Device-Templates]] for the format. Shipped:

| Template | Device | Capabilities |
|---|---|---|
| `tasmota-switch` | Tasmota relay / plug | switch |
| `tasmota-sensor-battery` | Tasmota sensor in deep sleep | sensor (DS18B20, AM2301, SHT3x, BME280; WiFi signal) |
| `wled-mqtt` | WLED in MQTT mode | switch, dimmer, colour |

How it behaves (all from the board tests):

- **State arrives by itself**: a change in WLED's own page reached the hub
  in under 1.5 s.
- **Online/offline** from the device's last will (Tasmota `LWT`, WLED
  `status`). The broker keeps those as *retained*: a device task that
  starts later (a hub restart) still gets them, from the broker's
  last-message cache.
- **Commands wait for the device's own answer** (5 s). An answer
  repeating the same value counts. A command that's **already in effect**
  is confirmed at once, because WLED answers nothing when nothing changes.
  If the task hasn't heard from the device yet, it uses the state the hub
  saved.

### Adding one

The wizard's steps for these templates:

1. **Form:** a topic, e.g. `kitchen_plug`.
2. **"Making the device's own login…":** the adapter action
   `mqtt_login`.
3. **Info:** what to type into the device: host, port, user, **password
   (shown once)**, topic. Info texts may show collected values as
   `{name}`, and `{secret.name}` for a value the hub just made.
4. **Test:** waits (up to 90 s) until the device connects.

## 🔔 Webhooks

Every device can get **one secret address**:
`http://<hub>:8780/hook/<token>` (`hub_ws.py <hub> webhook <id>`, request
`webhook_url`).

- **The token:** 32 random characters, kept as the device's secret
  (removed with the device).
- **A call (GET or POST)** makes the hub **read that device's state at
  once**: a "refresh" signal to its task (`DeviceHandle::refresh`; the HTTP
  and WiZ adapters have one). A call changes nothing by itself.
- **Answers:** 204, or 404 (unknown or removed), or 429 (more than 10
  calls in 10 s).
- **Plain HTTP on the home network:** the same reasoning as port 1883.

**Shelly:** two webhooks on the plug (`Webhook.Create`, events
`switch.on` / `switch.off`) pointing at its address. A press on the plug's
button showed on the hub in **0.3 s** (before: up to 10 s, the next poll).

## 💡 WiZ pushes

A WiZ light the hub has **registered** with (`registration`, sent every
20 s, with the hub's address and MAC) sends `syncPilot` to the hub's UDP
port **38900** on every change: the WiZ app, its schedule, a command.

- **One listener** serves every light; pushes are matched to lights by
  MAC.
- **Polling** slows to every 30 s while pushes arrive (it's only a safety
  net), and goes back to every 5 s if they stop.
- **Measured:** a change made outside the hub showed in **0.3–0.5 s**.

## 🔋 Battery devices

A template with `"power": "battery"` and `"report_interval_s"`:

- **Every message counts as "seen"**: the device's `last_seen` (Unix
  seconds; runtime only, not saved, not in the cloud shadow). The card
  says **"seen 3 min ago"**.
- **Its "goodbye" when falling asleep** (last will "Offline") is **not**
  offline.
- **Offline is declared only after 3 missed reports.**
- **Verified:** the Tasmota board with `DeepSleepTime 60` stayed online
  for minutes of sleep/wake cycles. "Seen" reset at every wake-up, and
  values arrived each time.

## 🙋 New device waiting

A device knocking on the broker **without a valid login** shows up in
Mosquitto's log (`$SYS/broker/log/…`, which only the hub reads):

```
New connection from 192.168.1.145:55402 on port 1883.
Client DVES_B0AECC disconnected, not authorised.
```

`broker.rs` turns that into an announcement `{address, client_id,
client_kind}` for discovery. Templates with
`{"method": "device_announce", "match": {"client_kind": "DVES"}}`
(Tasmota's client IDs start with `DVES_`, WLED's with `WLED-`) then offer
it in the **"found on your network"** inbox; one tap starts the wizard.
The entry expires after 15 min. **Verified** with a fake `DVES_TEST01`
knocking from the PC.

## 🔥 Firewall

All on every interface **except the setup hotspot** (`uap0`); see
[[Hardening]]:

| Port | For |
|---|---|
| tcp 1883, 8883 | the MQTT broker |
| tcp 8780 | webhooks |
| udp 38900 | WiZ pushes |

When a mobile-data uplink arrives (#55), these rules must also exclude
that interface.

## ✅ Decisions (2026-10-02)

1. **Mosquitto as its own service,** not a broker inside the backend: it's
   battle-tested, and per-user passwords and access lists are built in.
2. **Plain MQTT on the home network** next to TLS: the devices that matter
   most can't do TLS; per-device logins keep one device from acting as
   another.
3. **Webhooks only trigger a re-read**, they never set state: an attacker
   who guessed a token could only make the hub look.
4. **WLED test without a strip:** WLED runs fine on a bare ESP32 board.
