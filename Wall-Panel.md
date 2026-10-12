# Wall Panel

A **second touchscreen** for the hub, on another machine: the same UI as the
hub's own screen (`ui_layer`), controlling the hub over the home network.
First target: a Raspberry Pi 3 (the project's is a **Model B**, Rev 1.2) with the official 7" display.

| Issue | What | Status |
|---|---|---|
| [#106](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/106) | **Panel mode** in `ui_layer` (this page) | Done, verified on the DK2 |
| [#107](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/107) | The Raspberry Pi image (Yocto, low heat) + the landscape home screen | Done (heat measurements with a heatsink: follow-up) |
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

## 🍓 The Raspberry Pi image (#107)

**One image, nothing else on it:** power on → the hub's UI in panel mode.
No desktop, no X/Wayland, no GPU stack, no package manager; the only
service on the network is SSH (development image, key only).

| | |
|---|---|
| Build | `cd yocto_layers && ./run_build.sh rpi` → `build-rpi/tmp/deploy/images/raspberrypi3/panel-image-raspberrypi3.rootfs.wic.bz2` |
| Machine | `raspberrypi3` (**32-bit**): the same ARMv7 Rust target as the DK2, less memory per process on 1 GB; the Cortex-A53 runs it natively |
| Layers | poky, meta-oe/python/networking, **meta-raspberrypi** (scarthgap, submodule), meta-universal-controller |
| Settings | `meta-universal-controller/conf/rpi-panel.inc` (pulled in by run_build.sh): config.txt, what's masked out (ST's U-Boot/kernel appends, the M4), image type |
| Shared | Downloads and sstate with the DK2 build: the first Pi build reused most of it (same `cortexa7` tune family) |
| Recipes | `panel-image` (the image), `ui-layer-panel` (the panel drop-in), `panel-network`, `panel-hardening`, `panel-tuning` |

**First build, once:** the Raspberry Pi kernel's git repository is huge
(12.4 M objects) -- about an hour to fetch and unpack the first time,
then cached.

### Writing the SD card

Raspberry Pi Imager doesn't take `.wic.bz2`: repack it as `.img.gz`
(`bzcat panel-image-raspberrypi3.rootfs.wic.bz2 | gzip > wall-panel.img.gz`),
then Imager → *Use custom*. Answer **No** to "OS customisation" (that's
Raspberry Pi OS's).

### Network

* **Ethernet:** nothing to do (DHCP).
* **WiFi:** a file `wifi.txt` on the card's `boot` partition (FAT, any
  computer can write it):
  ```
  ssid=MyNetwork
  password=my secret
  country=RO
  ```
  At the next start `panel-wifi-import` turns it into
  `/etc/wpa_supplicant/wpa_supplicant-wlan0.conf` (root only, the
  password hashed) and **deletes** `wifi.txt`. The Pi 3 Model B's WiFi
  firmware is `linux-firmware-rpidistro-bcm43430` (the 3B+'s is bcm43455;
  both are in the image).

### How the picture sits: `panel.txt`

The official display mounted with its ribbon on top shows the picture
upside down; and the DK2's sizes are a little big on 7". Defaults (the
`10-panel.conf` drop-in): **rotated 180°** (`SLINT_KMS_ROTATION=180`, with
the touch flipped to match in config.txt: `dtoverlay=vc4-kms-dsi-7inch,invx,invy`)
and **scale 0.8** (`SLINT_SCALE_FACTOR`). Override without rebuilding in
`/boot/panel.txt` on the card, e.g. `SLINT_SCALE_FACTOR=1.0` (the UI waits
for `/boot` to be mounted).

### Heat

The panel ran hot to the touch. What the image does:

| Measure | Where |
|---|---|
| CPU at most **1 GHz** (`arm_freq=1000`), **600 MHz at rest** (`arm_freq_min`), `ondemand` governor | rpi-panel.inc, panel-tuning |
| No 3D: `gpu_mem=64`, the UI draws in software and only when something changes | rpi-panel.inc, Slint |
| **Bluetooth off** (`disable-bt`) until the speaker (#110) | rpi-panel.inc |
| **Screen rests:** dimmed after 1 min without a touch, off after 5 min; a touch on the dark screen only wakes it (doesn't also press) | ui_layer `backlight.rs`, udev rule (panel-tuning) |
| The SoC temperature and throttling flags under Settings → This panel | ui_layer `panel.rs` |

**Measured (2026-10-12/13, Pi 3 Model B, no heatsink, powered from a PC's
USB port -- undervoltage, `get_throttled 0x50005`):** idle **55-63 °C**,
CPU 97 % idle at 600 MHz, the UI at 0 % CPU. The heat is the board's own
(~2 W at rest; the 3B's SoC has no metal cover): software is already
idle. Safe (it throttles at 80-85 °C), but too hot to hold a finger on.
**Next:** a stick-on heatsink kit for the Pi 3 (12×13×5 mm on the SoC,
14×9×6 mm on the USB/Ethernet chip; expect 8-10 °C less) and a proper
**5 V 3 A** supply -- then the before/after measurements (follow-up).

## 🖼️ The landscape home screen (#107)

On a landscape screen (the panel; an HDMI monitor on the DK2) the home
screen is laid out for a wall; the DK2's portrait touchscreen is unchanged.

* **Left:** a clock card -- the greeting with a sun or moon, the time
  (96 px), the date, then the room's **temperature as a headline** and its
  humidity (a starred sensor first) -- and the **scenes**, two small
  tiles per row ("All ›" opens the Scenes page). A green dot in the card's
  corner: the hub is connected (red "Offline" when not).
* **Right:** **Categories | Rooms**, then a card for each category you
  have devices in (Lights "3 on", Climate "21.5-26.1 °C", Security
  "Locked" / "Front door unlocked", Media, Power "1.86 kW", Blinds,
  Cleaning, Other) or for each room ("2 on • 21.5 °C"). Red outline:
  something offline or unlocked. Top right: **Scenes, Automations,
  Settings** as round buttons, and **+** (a dot when a new device was
  found). No menu bar: every other page has a round Back.
* **A card opened:** its devices as big tiles, in **pages** (no
  scrolling: swipe, or tap the dots), each with its room and the **›**
  to its controls; tap = on/off, hold = controls. Lights: **All off**.
* **A light's controls:** a tall brightness **pill** in the light's own
  colour that changes the light **while the finger moves** (every 150 ms
  at most), eight colours and Warm / Neutral / Daylight whites -- like
  the phone app.

Code: `ui/app.slint` (`wide`), `ui/tiles.slint` (CategoryGrid, paged
TileGrid), `ui/home.slint` (SceneTile, PillLevel), `src/tiles.rs`
(`categories`, `room_cards`, `climate`), `src/zones.rs` (`clock_card`).

## 🛠️ Updating a panel during development

No reflash: build just the UI for the Pi and copy it over SSH --
```
docker compose exec -T yocto-builder bash -c "cd /home/builder/workspace && source poky/oe-init-build-env build-rpi && bitbake ui-layer"
scp build-rpi/tmp/work/*/ui-layer/1.0/image/usr/bin/ui-layer root@<panel>:/usr/bin/ui-layer && ssh root@<panel> systemctl restart ui-layer
```
It lives on the card until the next image is written. Real updates over
the network, with a fallback: #16 (RAUC).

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
