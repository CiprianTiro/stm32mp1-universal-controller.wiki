# Wall Panel

A **second touchscreen** for the hub, on another machine: the same UI as the
hub's own screen (`ui_layer`), controlling the hub over the home network.
First target: a Raspberry Pi 3B+ with the official 7" display.

| Issue | What | Status |
|---|---|---|
| [#106](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/106) | **Panel mode** in `ui_layer` (this page) | Done, verified on the DK2 |
| [#107](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/107) | The Raspberry Pi image (Yocto, low heat) | Next |
| [#110](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/110) | Audio: a Bluetooth speaker + AirPlay on the Pi | After #107 |

The DK2 stays the **only hub**: devices, automations and the cloud live
there. A panel is one more paired client, like a phone ([[Mobile-App]]).

## 🔀 Two modes, one program

| | `local` (default) | `panel` |
|---|---|---|
| Where | The DK2's own screen | Any other Linux machine with a screen |
| Connects to | `ws://127.0.0.1:8080/ws` (the hub's own door) | `wss://<hub>:8443/ws` (the LAN door, [[Local-Security]]) |
| Trust | Loopback: everything allowed | TLS, the hub's certificate **pinned**; the panel's own key (`auth`) before anything else |
| Chosen by | nothing set | `UI_MODE=panel` in the `ui-layer` systemd unit |

Code: `linux_a7/ui_layer/src/panel.rs` (connection, pairing, finding hubs),
`src/ws_client.rs` (`Target::Local` / `Target::Panel`),
`ui/panel.slint` (the panel's pages).

## 🤝 Connecting a panel to the hub

1. On the **hub's** screen: Settings → Paired devices → **Pair a new device**.
   It shows a 6-digit code and the certificate (`06e8 3dde 9c01 1d4b`).
2. On the **panel**: "Connect to a hub" lists the hubs on the network (mDNS
   `_uchub._tcp`, see below), or *Type an address*.
3. Tap the hub. The panel connects and shows **the hub's certificate**.
   It must be the same as on the hub's screen.
4. Type the code → **Pair**.

**Why the certificate is shown before the code is sent:** a panel has no
camera for the QR code, so it can't get the fingerprint the way a phone
does. Comparing it by eye first means that a machine pretending to be the
hub (it would show another certificate) never gets the code. The code is
then sent on a connection **pinned** to exactly that certificate, and the
hub's answer must name the same one.

From then on the panel only talks to that certificate. A different one is
**refused** and the banner says so ("the hub's certificate changed … not
trusted. If the hub was reset, pair this panel again"), never trusted
silently.

**What the panel keeps:** `/var/lib/ui-layer/panel.json` (systemd
`StateDirectory=ui-layer`, mode 0700; the file 0600, owned by `hubui`):
the hub's address and name, its certificate's SHA-256, the panel's client
id and key. Written once, renamed into place (never half-written on a power
cut).

**On the hub:** the panel appears in Paired devices as
"Wall panel (<its hostname>)", kind `panel` (backend `auth.rs`; clients
paired before #106 are `app`). **Remove** it there to lock it out: its
open connection closes at once, and on reconnecting the hub refuses its
key. The panel forgets the pairing and shows "The hub removed this
panel… Connect it again". On the panel itself: Settings → **This panel**
→ *Unpair this panel*.

## 🙈 What a panel doesn't show

The hub only allows some things from its own screen (backend ws.rs
`local_only`), so a panel hides them:

| Hidden on a panel | Why |
|---|---|
| Settings → Network, the network icon at the top | The hub's WiFi and hotspot are changed on the hub |
| Settings → Paired devices, pairing | Who may control the hub is decided on the hub |
| A camera's **Live** video | The hub decodes video only for its own screen; a panel shows the stills (every 2 s) |

Settings → **This panel** replaces them: which hub, its address and
certificate, connected or why not, *Unpair this panel*. Everything else
(devices, remotes, wizard, scenes, automations, accounts, appearance,
time zone, location) works as on the hub.

## 🔎 Finding hubs (mDNS)

One DNS question for `_uchub._tcp.local` (PTR), sent to 224.0.0.251:5353
from an ordinary port. That's a "legacy unicast" query: avahi on the hub
answers straight back with the SRV and A records, so the panel needs **no
mDNS daemon**. ~100 lines in `panel.rs` with unit tests (name compression,
a missing address record, garbage and pointer loops). The hub announces
itself with `hub-wifi`'s `uchub.service`, the same announcement the phone
app uses.

## 🔒 Sandbox

`ui-layer.service` allows only `localhost` (`IPAddressAllow=localhost`). A
panel also needs its LAN and the mDNS group:

```ini
[Service]
Environment=UI_MODE=panel
IPAddressAllow=192.168.1.0/24 224.0.0.251
```

The Pi image (#107) gets its own unit with this built in. The hub's own
screen keeps the strict one.

## 🧪 Testing

| What | How |
|---|---|
| Unit tests | `cargo test --manifest-path tools/ui_preview/Cargo.toml panel` (mDNS parsing, fingerprints, the key file's permissions); backend `auth::tests::panels_are_told_apart_from_apps` |
| Against a real hub, from a PC | `cargo test --manifest-path tools/ui_preview/Cargo.toml real_hub -- --ignored --nocapture`: finds the hub, reads its certificate, connects pinned, checks the LAN door asks for a key, and that a wrong pin is refused |
| On the DK2 itself (2026-10-12) | The DK2's screen as a panel of its own hub, through the LAN door (see below) |

**Trying panel mode on the DK2** (no Pi needed). The hub's screen becomes
the panel, so start the pairing first; the code stays valid 2 minutes:

1. Hub screen: Settings → Paired devices → Pair a new device (note code +
   certificate).
2. `ssh root@stm32mp1.local 'mkdir -p /etc/systemd/system/ui-layer.service.d && printf "[Service]\nEnvironment=UI_MODE=panel\nIPAddressAllow=192.168.1.0/24 224.0.0.251\n" > /etc/systemd/system/ui-layer.service.d/panel-test.conf && systemctl daemon-reload && systemctl restart ui-layer'`
3. Pair on the screen.
4. Back to normal: `ssh root@stm32mp1.local 'rm /etc/systemd/system/ui-layer.service.d/panel-test.conf && systemctl daemon-reload && systemctl restart ui-layer'`

**Verified (2026-10-12):** found by mDNS, certificate compared, paired
(`"Wall panel (stm32mp1)" paired as c-5bba397e`), devices controlled from
the panel with the iPhone app following live, hub-only parts hidden; removed
on the hub → the panel showed "The hub removed this panel" and forgot its
key.
