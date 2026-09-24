# Network and WiFi

How the hub gets online: Ethernet, WiFi, the automatic fallback between
them, and setting up WiFi on the touchscreen. Issue
[#61](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/61).
The setup hotspot and Bluetooth setup (for a hub with no network at all) are
[#36](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/36),
further down this page.

## 🧭 Who does what

```
touchscreen ──WebSocket (127.0.0.1)──▶ backend_daemon network.rs ──control socket──▶ wpa_supplicant ──▶ wlan0
                                              │ reads /proc/net/route, /sys/class/net
systemd-networkd: DHCP on end0 (Ethernet) and wlan0 (WiFi)
kernel routing:   default route metric 10 (end0) beats 20 (wlan0)
```

- **wpa_supplicant** joins the WiFi network and keeps it joined (reconnects
  after an outage, rejoins at boot). Unit: `wpa_supplicant@wlan0`, with a
  drop-in from the `hub-wifi` recipe.
- **systemd-networkd** gets an address over DHCP on whichever link is up.
- **The kernel's routing table picks the link.** No script decides anything.
- **backend_daemon's `network.rs`** only *talks to* wpa_supplicant (scan,
  connect, forget, country) and *reads* the kernel's view for the status.
  No shell commands.

## 🔀 Cable and WiFi together

| Situation | What happens |
|---|---|
| Cable in, WiFi set up | Both connected, two IPs. Traffic uses the cable (metric 10 < 20); WiFi waits as a hot spare. |
| Cable pulled | The cable's routes disappear; traffic moves to WiFi at once (WiFi is already connected, so no joining or DHCP wait). |
| Cable back | Traffic moves back to the cable. |
| WiFi never set up | As before #61: cable only. |

IPv6 routes from router advertisements default to metric 1024 on every link,
so `25-wlan.network` sets WiFi's to 2048 to keep it second for IPv6 too.

**AWS reconnects within a second of a switch.** The MQTT connection is tied
to the old link's address, so it's dead after the switch, but nothing tells
the socket. MQTT would only notice when a keep-alive went unanswered:
**measured 45 s**. Sending MQTT's own disconnect doesn't help, because that
message goes into the same dead connection and waits. So `network::watch_uplink`
checks the default route once a second, and on a change the MQTT loop drops
the connection locally (`EventLoop::clean()`, which also queues unconfirmed
messages again) and reconnects over the new link. Verified both ways on the
DK2: `mqtt: connected` in the same second as the switch.

## 📱 Setting up WiFi on the touchscreen

Main screen, top right: the network button (`Ethernet` / `WiFi` + signal bars
/ `Offline`) → the network page (status, nearby networks, scan) → tap a
network → password page with an on-screen keyboard (`Show` to check the
password, `Done` to connect) → "Connected to …", or the error (`wrong
password`, `network not found`). An open network connects without the
password page. `Forget …` removes the saved network; `Country: …` changes the
WiFi country (below).

- **Only one network is saved.** A hub stays where it is. A new network is
  only saved once it actually connected, so a wrong password leaves the old
  setting untouched.
- **2.4 GHz only.** The DK2's WiFi chip (BCM43430) can't see 5 GHz networks,
  such as a router's `…_5…` network.
- **Only the hub itself may change the WiFi.** `wifi_scan`, `wifi_connect`,
  `wifi_forget` and `set_wifi_country` are refused for any client not on
  `127.0.0.1` ("only allowed from the hub's own screen"), even for paired
  clients (#35, see [[Local-Security]]). `get_network_status` works for
  every logged-in client.
- **The on-screen keyboard is our own** (`ui/keyboard.slint`): Slint's text
  fields expect a real keyboard or an OS on-screen keyboard, and the hub has
  neither.

## 🌍 The WiFi country

WiFi channels are regulated per country. Out of the box the chip runs in
**world mode**, which is legal everywhere (channels 1–11). Routers announce
their country in their beacons (element 7 of the raw data wpa_supplicant's
`BSS` command returns as `ie=`), so **the first scan adopts the most common
country** if none is set yet. That's only a hint: on the test bench, every
router, including the Romanian ISP's, announced `DE`. Within a region it
doesn't matter (all EU countries allow channels 1–13); for the rest, the
network page shows the country and lets the user change it. A country the
user sets is never overridden by a scan. It's stored in wpa_supplicant's own
config file, next to the saved network.

## 🔐 Where the WiFi settings live

```
/usr/local/etc/universal-controller/wifi/    (mode 700)
└── wpa_supplicant.conf                      (mode 600: saved network incl. password, country)
```

On userfs, like the MQTT identity: per board, kept across reflashes (#56),
and writable once the rootfs is read-only (#18). `hub-wifi-init` (run before
wpa_supplicant) creates an empty one on a new board.

**Gotcha: the password file came out world-readable.** wpa_supplicant's
`SAVE_CONFIG` writes a new `.tmp` file and renames it into place, so the
file gets the *service's* umask, and the default 022 gave `-rw-r--r--`. Fixed
with `UMask=0077` in the drop-in, plus a `chmod 600` in `hub-wifi-init`.
wpa_supplicant also doesn't fsync the file; `network.rs` does that after
every save.

## 🧪 Testing from the PC

`tools/hub_ws.py` has the network commands. The WiFi-changing ones only work
from the hub itself, so tunnel through SSH (the connection then arrives from
`127.0.0.1` on the board):

```bash
ssh -N -L 18080:127.0.0.1:8080 root@stm32mp1.local     # terminal 1, leave open
python3 tools/hub_ws.py stm32mp1.local net              # status (paired clients, #35)
python3 tools/hub_ws.py localhost:18080 wifi-scan
python3 tools/hub_ws.py localhost:18080 wifi-connect <ssid> '<password>'
python3 tools/hub_ws.py localhost:18080 wifi-forget
python3 tools/hub_ws.py localhost:18080 wifi-country RO
```

On the board: `wpa_cli -i wlan0 status`, `cat /proc/net/route` (two default
routes when both links are up), `journalctl -u backend-daemon | grep -E "network|mqtt"`.

## ⚠️ Known limits

- **Network names with characters beyond the embedded font set show gaps.**
  The software renderer only carries the glyphs of characters written in the
  `.slint` files (found when the password dots were invisible in a PC render;
  fixed for `•` with a literal placeholder). A name like `Café` would show its
  `é` as a gap. Its fix belongs to the UI sprint (#38/#39).

## 🏷️ The hub's name follows the link (avahi, fixed in #36)

`stm32mp1.local` is announced by avahi. With the cable **and** WiFi on the same
home network, the hub has two addresses there (`.130` and `.136`). Announcing
the name on both, avahi hears its own announcement from the other interface
with the **other** address, takes it for another device using the same name,
and renames the hub **`stm32mp1-2.local`**. Everything using `stm32mp1.local`
then fails. It happened now and then since #61, and reproducibly when the WiFi
reconnected while the cable was in.

The fix: the name is announced on **one interface only, the one carrying
traffic**. When the uplink changes, `network::watch_uplink` →
`follow_avahi` writes `/run/hub-avahi/avahi-daemon.conf` (the stock config
plus `allow-interfaces=<uplink>`) and restarts avahi. That means about a
second without the name, only when the link changes. An avahi drop-in
(`hub-avahi-start`) starts avahi with that file when it exists. Verified: the name
resolves to `.136` with the cable out and to `.130` with it in, with no rename.

## 📶 The setup hotspot (#36)

For a hub with **no network at all** (no cable, no WiFi yet), where the
touchscreen isn't enough (or isn't there).

| When | Opens |
|---|---|
| No cable and **no saved WiFi** (a new hub) | by itself after **~20 s** without network |
| A WiFi is saved but unreachable (router still booting after a power cut) | by itself after **3 min** continuously without network |
| Network page → **Setup hotspot** | at once (and **Stop hotspot** closes it; it then stays closed until the next start of the daemon) |

- Name **`UC-Setup-XXXX`** (the last 4 hex digits of the WiFi MAC), WPA2 with a
  **fresh 12-character password every time** (no look-alike characters).
  Only the hub's own screen shows it, with a QR code in the standard
  `WIFI:T:WPA;S:…;P:…;;` form that phone cameras join directly. LAN
  clients get the status without the password.
- On the hotspot, **`http://192.168.4.1`** (any address there) shows the setup
  page: the networks the hub sees, a password field, Connect. It only answers
  phones **on** the hotspot (`192.168.4.0/24`), escapes every network name, and
  has no router or DNS behind it (phones mark it "no internet" and keep mobile
  data for the rest).
- **One radio, one channel.** The chip can run the hotspot and a WiFi connection
  at the same time, **on the same channel only**:
  - chosen network on the hotspot's channel: the hotspot **stays open** during
    the attempt, and the page shows the result after a few seconds;
  - on another channel: the hotspot closes for the attempt, and comes back **with the
    same password** if it failed (the phone may jump to a known network in
    between; rejoin, and the page shows why);
  - the automatic check keeps the hotspot on the WiFi's channel at all times.
- The "Joining…" page asks `/status` every 2 s with a tiny script, and keeps
  asking while the phone is away (a page reload would stop after the first
  failed load).
- Pieces: `hub-hotspot.service` (not enabled; the backend starts it),
  `hub-hotspot-if` (creates `uap0` next to `wlan0`), `26-hotspot.network`
  (`192.168.4.1/24`, networkd's own DHCP server), `hostapd` (from meta-oe),
  and `backend_daemon/src/hotspot.rs`.

**Gotchas found on the DK2:**

| Symptom | Cause | Fix |
|---|---|---|
| Phone joins, gets an address, page times out | `uap0`'s MAC was set by hand; Linux announced it, the **chip's firmware kept its own**, and unicast frames to the hub were dropped (broadcasts like DHCP still worked) | leave the MAC to the driver |
| Hotspot "dead", phone keeps rejoining, card flickers | hotspot reopened on the default channel 6 while the WiFi was reconnecting, then the WiFi came back on 3: two channels | reopen on the WiFi's channel (wait for it after a failed attempt), pass the channel explicitly when moving |
| Phone offers to download `connect.txt` | reloading `/connect` sent a GET, answered with an empty "method not allowed" | every GET shows the page |

## 🔵 Bluetooth setup (#36)

For the phone app (#48): it sends the WiFi details over Bluetooth **and gets
paired (#35) in the same step**, so it can continue over `wss://` right away.

- The hub is **only visible over Bluetooth while a pairing code is on its
  screen** (Settings → Paired devices → Pair a new device), plus up to a
  minute for a setup that started then. Otherwise the radio is off.
- **Security in the protocol, not Bluetooth's pairing** (LE "Just Works" doesn't
  stop someone in the middle): **SPAKE2** derives a key from the code on the
  screen **without sending the code**. A listener learns nothing; a fake app
  or fake hub gets one guess per attempt, no offline guessing, and every
  attempt counts against the pairing's 5 tries (counted at the start, since
  the exchange itself tells whether a guess was right). The details then go
  **AES-256-GCM** encrypted. Same approach as Matter.
- The app checks the hub's confirm value **before sending anything secret**:
  a wrong code stops with "Nothing secret was sent".
- Protocol (GATT service `7f1c0000-5a3b-4c6e-9d2a-1b3c5d7e9f00`, write RX,
  read TX; framed `[type][len16][payload]`), full detail in
  `backend_daemon/src/ble.rs`:
  1. `0x01` SPAKE2 message A → hub: message B + HMAC confirm
  2. `0x02` AES-GCM `{ssid, password, client_name}` → hub: AES-GCM `{client_id, token, hub_fingerprint}`
  3. hub: `0x03` AES-GCM `{"wifi": "joined"}` / `{"wifi": "failed", "error"}`
- **Test client / reference for the app:** `tools/ble_setup.py` (bleak, spake2,
  cryptography). It asks for the code, WiFi and password, then finds the hub and
  saves the LAN key in `~/.config/universal-controller/hubs.json`, so
  `hub_ws.py` works right after. Python's `spake2` and the Rust crate were
  checked to derive identical keys.
- Build notes: `bluer` (BlueZ over D-Bus) with `dbus` feature `vendored` (builds
  the small libdbus client from source, so nothing to install on the PC or in
  Yocto). **`uuid` is pinned to 1.10**: 1.20 pulls `getrandom` 0.3 → `wit-bindgen`,
  which uses Rust edition 2024 and which Yocto's Cargo 1.75 **can't even read**,
  although it's never compiled for the board. After such a change, run
  `bitbake -c clean backend-daemon`, since old crates stay in the vendor folder.
- Bug found: the first version switched Bluetooth off the moment the app was
  paired, while it was still reading the answer ("Unlikely Error"). Now
  Bluetooth stays on for the setup (60 s, +15 s after the WiFi result).

**Verified on the DK2 (2026-09-24/25):** hotspot opened by hand and
automatically (20 s on a new hub), wrong and right password from a phone,
Bluetooth setup from the PC (paired + joined WiFi), wrong code stopped before
sending anything.
