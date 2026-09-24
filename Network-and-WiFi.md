# Network and WiFi

How the hub gets online: Ethernet, WiFi, the automatic fallback between
them, and setting up WiFi on the touchscreen. Issue
[#61](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/61).
The setup hotspot and BLE setup (for a hub with nobody at its screen) are
[#36](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/36).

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
- **Hub name conflicts (avahi).** Once, avahi decided `stm32mp1.local` was
  taken and renamed the hub `stm32mp1-2.local`, which broke everything that
  uses the name. `systemctl restart avahi-daemon` restores it. It hasn't
  happened again with both links up, but avahi is known to struggle with one
  machine on the same network twice. Watch for it.
