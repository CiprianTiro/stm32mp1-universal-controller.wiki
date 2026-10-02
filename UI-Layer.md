# UI Layer: Slint on DRM/KMS (touchscreen or HDMI monitor)

The hub's GUI (`linux_a7/ui_layer`,
[#14](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/14)):
how it draws and reads input with no window system, how it moves to an HDMI
monitor and adapts its layout
([#38](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/38)),
why it's built with a different Rust toolchain than the rest of the image,
and the hardware bugs found bringing it up on the DK2. Companion to [[A7-Software-Architecture]]
(where `ui_layer` sits in the process split) and [[M4-Firmware]] (the other
end of the LED button).

## 🧩 What it does today

The home screen shows every device as a **tile**: a clock at the top, scene
chips, filter chips (what's on, rooms, favourites), and the bottom bar
(Home, Scenes, Automations, Settings). A device's full controls, drawn from
its capabilities (toggle, level bar, colours, readings; see
[[Device-Model]]), are one tap away. See
[Home screen for many devices](#-home-screen-for-many-devices-95). The board
LED LD7 is one of them. Tapping its toggle sends
`{"action":"command","id":"ld7","capability":"switch","value":{"on":true}}` to
`backend_daemon`'s WebSocket (`ws://127.0.0.1:8080/ws`), which forwards
`LED ON` to the M4 over RPMsg; the M4 drives LD7 and confirms, and the
backend pushes a `device_changed` event back to the screen. The UI never
flips its own toggle; it only shows what the daemon confirms, per the
"dumb UI" rule in [[A7-Software-Architecture]]. (Before #34 this was one
LED button using `set_led`, polled every second.)

```
touch panel ─┐
USB mouse   ─┼─libinput─▶ ui_layer ──WebSocket──▶ backend_daemon ──RPMsg──▶ M4 ──GPIO──▶ LD7
USB keyboard ┘              │                         ws.rs / rpmsg.rs
                            └──▶ /dev/dri/card0 (Slint KMS backend, software renderer)
                                   ├─ DSI-1: touchscreen 480x800
                                   └─ HDMI-A-1: monitor 1280x720 @ 60 Hz (when connected)
```

Runs as `ui-layer.service` (user `hubui`, see [[Hardening]]), restarts on
failure after 2 s. Hardware image only: QEMU has no display or touch panel.

### Remotes: a TV's and an IR device's (#44, #42)

A device with the `remote` capability opens a **Remote** page, from its
controls page's **Remote** button (#95; the tile's **›**) or the first row
of its details page. There are two kinds:
- **TV** (`remote.slint`, page 12): a fixed layout (D-pad, volume, channels),
  apps, channel search, keyboard.
- **IR blaster device** (`ir_remote.slint`, page 13, when `remote.learn` is
  true): the **taught buttons** as a grid (3 columns on the touchscreen,
  more on a monitor), **+ Teach a button** (name it, then press it on the
  original remote), **Edit buttons** (Rename, Teach again, Delete with a
  second tap). A red line explains when the blaster is offline or needs
  pairing again. See [[IR-Blaster]].

The Remote button needs the device switched **on** only if it has a
`switch` the hub really knows (a TV's remote does nothing while it's off).
An IR device's remote always works, also when it's used as a light (#85):
its on/off is only what the hub last sent.

**Secret fields in the wizard** (passwords, a blaster's pairing code) have a
**Show / Hide** switch on the right of the field. They start hidden on every
step.

## 🏠 Home screen for many devices (#95)

> **Implemented in
> [#95](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/95)**
> (2026-10-03), verified on the DK2 touchscreen with the real devices.

Until #95 the home screen was one long list of full cards: with a dozen
devices the 480x800 touchscreen showed 3-4 of them, each with all its
sliders and buttons. The new screen follows the wall-panel dashboards
(Apple Home on an iPad, Google Nest Hub, Home Assistant wall panels): what's
on at a glance, one tap to switch, the details one more tap away.

| Touchscreen 480x800 | Lights that are on | A device's controls |
|---|---|---|
| ![](images/ui-95/480x800-devices.png) | ![](images/ui-95/480x800-devices-lights.png) | ![](images/ui-95/480x800-controls.png) |

| Monitor 1280x720 | Light preset (emerald) |
|---|---|
| ![](images/ui-95/1280x720-devices.png) | ![](images/ui-95/480x800-devices-light-emerald-comfortable.png) |

**From the top:**

| Part | What it does |
|---|---|
| Clock | time and "Good evening • Friday 2 October", in the hub's time zone (`zones::clock`, checked every 2 s, redrawn only when the minute changes) |
| **+** and the network | round icon buttons: add a device; the WiFi signal (or ethernet / hotspot / offline icon) opens the network page |
| Scene chips | every scene, ▶ = run it; scroll sideways when there are many |
| Filter chips | summaries first, only when there's something to say: **`3 on`** (lights on; then **Turn all off**), **`1.86 kW`** (devices that meter power, biggest first), **`2 offline`** (red outline); then **All**, **Favourites**, one per room, **No room** |
| Tiles | 2 per row on the touchscreen, 3 at 800x600, 4 wider; under room headings on **All** |
| Bottom bar | Home, Scenes, Automations, Settings (the current one on an accent pill) |

**A tile** (`ui/tiles.slint`, built by `src/tiles.rs`):
- an **icon by kind**: light, LED strip, plug, TV, blind, climate, lock,
  sensor, remote, switch. Chosen from the capabilities and the template's
  category (a lamp and a plug are both "a switch");
- the **name**, and **one line of state**: "On • 42 %", "On • 1.86 kW",
  "40 % open", "Cool to 22.5 °C • 26.1 °C", "21.5 °C • 48 % • seen 3 min
  ago", "Locked", "4 buttons", or why it can't be used ("Offline", "Needs
  pairing again", in red, the tile dimmed);
- **while on, tinted in its own colour** (a light's colour or white
  temperature, else the accent), its icon on a filled circle with dark or
  white on top, whichever is readable (perceived brightness). The colour
  fades in and out (180 ms);
- a **level bar** along the bottom edge (a light's brightness while on, a
  blind's position) and a small **★** on favourites.

**Taps:** the tile = its main action (on/off, if it has one and is
reachable); the **›** = its controls. Devices without on/off (sensor, blind,
lock, IR remote) open their controls on a tap; a lock is never unlocked by a
tile tap.

**The controls page** (page 20): back, **★** (favourite), **ⓘ** (the
details page). A hero card with the icon glowing in the device's colour,
name, state, room and a **big power button**. Dimmable lights get a **big
brightness slider** (`BigLevel`, filled in the light's colour; slide
anywhere). Then everything else the old card had (colour chips, remote,
media, cover, climate, lock, readings): the same `DeviceRow`, in
`in-sheet` mode without its name, switch and level. Remote and Details
opened from here come back here (`device-back`).

**Favourites** are saved on the hub (`Device.favourite`, set with
`update_device_info {id, favourite}`), so every screen and the app share
them, and they're in the cloud shadow. The first time any exist, the
screen starts on the Favourites chip.

**Only what changed is redrawn.** `DeviceRows` (`main.rs`) keeps the grid's
shape (headings and tile ids per row); a device update replaces only the
tiles that differ, and the chip bar's labels in place ("1.86 kW" -> "1.9
kW"). The grid is rebuilt only when tiles appear, disappear or move, or the
filter or the column count changes.

**Tested on the PC.** `tools/ui_preview` now includes `ws_client.rs` and
`tiles.rs` and builds the tiles from sample devices in backend_daemon's own
JSON (the DK2's test devices, and a blind, AC, lock, battery sensor); `cargo
test` there runs `tiles.rs`'s tests (state lines, kinds, chips, grouping,
readable text on a tint).

### ⚡ Icons: images, not paths

The first version drew the ~20 icons as Slint `Path` elements (vector
curves). On the DK2 that cost **~10 % CPU while idle**: the software
renderer rasterizes a Path again on every frame, and every device update
(the plug's watts every 10 s) redraws the page; about 1 s of CPU per
redraw. With the icons blanked: **0 %**. Now they're SVG files
(`ui/icons/*.svg`) that the build rasterizes once at 48x48, drawn as images
with `colorize` (the theme's colour): **0 % idle** again (0.3 s of CPU per
minute), the same as without icons.

### 🐛 Fixed on the way (found while testing #95)

| What | Why | Fix |
|---|---|---|
| The Add page offered **one** WLED of two | mDNS sightings expire after 15 min; WLED answers a browse once, and the hub browsed once at start, so 15 min after a restart both were gone. The one still listed was the ESP knocking on the MQTT broker with its old login | `discovery.rs` browses mDNS again every round (5 min) and on "Search again": a new browse reports the daemon's cache at once and asks the network again. Checked: still both after 16 min |
| **Back did nothing** in the add wizard, picked from "found on your network" | That session starts at the test step: the hub has no earlier step and answers "this is the first step", shown as a small error | No step to go back to: Back leaves the wizard |
| Back on the **name step** after a passed test did nothing | Back landed on the test step, which runs by itself, passed, and led forward again | Going back skips steps that run by themselves (test, waiting for the device) |
| Back stuck after the backend restarted mid-setup | The answer to Back never came | On a lost connection the wizard says so and Back leaves at once |

### Early start and the welcome screen (#59)

The service starts at the very beginning of boot (`DefaultDependencies=no`,
plus `Conflicts=`/`Before=shutdown.target` so it's still stopped cleanly).
It doesn't wait for `backend-daemon`, `/usr/local` or the network; it
handles each of those itself:

- **Display:** `display::wait_for_display_driver` checks every 50 ms which
  driver owns `/dev/dri/card0` (`/sys/class/drm/card0/device/driver`),
  until it's no longer the stand-in `simple-framebuffer` (simpledrm, which
  holds U-Boot's boot image) but the real `stm32-display`, **and** the UI
  may open it (udev sets the node's `video` group a moment after the driver
  appears; see [[Hardening]]). Gives up after 60 s and uses whatever there is.
- **Touch panel, mouse, keyboard:** libinput (inside Slint) watches udev,
  so devices that appear later (the touch panel's driver loads with the
  display's; a USB mouse plugged in any time) are picked up by themselves.
- **Backend:** until the first successful connection, `app.slint` shows
  `WelcomeScreen`: the same picture as the boot image (`ui/images/welcome.png`,
  generated by `tools/welcome/make_welcome.py`) plus three dots. A Slint
  `Timer` moves them every 400 ms, so only those few pixels are redrawn, not
  a 60 fps animation competing with the rest of the boot for CPU. After 30 s
  without the backend the text becomes "Still starting… (hub service not
  answering)".
- **Losing the connection later** is a different state (`ever-connected`
  stays true): the normal screen shows "Connection to the hub lost,
  reconnecting…" and disables the button. The welcome screen never comes
  back.

The whole UI now uses the welcome screen's dark colors
(`Palette.color-scheme = dark`), so there's no jump from dark to bright.

## 🖼️ Drawing without a window system

| File | Job |
|---|---|
| `src/display.rs` | Waits for the real display driver, picks the output (monitor or touchscreen) and its mode, notices a monitor being plugged in/out |
| `src/pointer.rs` | Draws the mouse pointer (the software renderer doesn't; see #38 below) and ignores the dark touch panel while on the monitor |
| `src/ws_client.rs` | Synchronous `tungstenite` client on its own thread, reconnects every 2 s |
| `src/main.rs` | Slint's own event loop, plus a 50 ms timer that picks up the daemon's updates and a 1 s one that watches for a monitor |
| `ui/app.slint` | The screen itself; embeds DejaVuSans, so no system fonts are needed |

Slint's **`backend-linuxkms`** drives the display through DRM/KMS
(`/dev/dri/card0`) with plain "dumb" buffers and page flips synchronized to
the display's refresh, and reads all input through **libinput**
(`backend-linuxkms-noseat`: devices opened directly, `hubui` is in group
`input`, no logind/libseat). Rendering is still the CPU-only
`renderer-software`. No GPU driver is involved.

Until #38 the UI drew into the legacy framebuffer `/dev/fb0` by hand
(`fb_platform.rs`) and read the touch panel through evdev (`touch_input.rs`);
see "History" below for what that taught us. The move was forced by HDMI:
the kernel ties `/dev/fb0` to **one** output at boot (the touchscreen), so a
monitor could never get a picture.

## 🦀 Why it's built with a different Rust than the rest of the image

Slint 1.18 needs **rustc ≥ 1.85** (edition 2024, via its `parley`/`fontique`
/`icu4x` font stack). Yocto scarthgap's Poky ships **rustc 1.75**, and
upgrading it means either re-bootstrapping rustc inside Poky or moving the
whole Yocto release (risking `meta-st-stm32mp` BSP compatibility).

**Decision:** `ui_layer` is compiled by a modern **rustup toolchain (1.97.1)
installed in the yocto-builder container image** (`yocto_layers/Dockerfile`),
and only *linked* with Yocto's own C cross-compiler, so the binary still
matches the image's glibc exactly. `backend_daemon` is unaffected — it still
uses Yocto's Rust via `inherit cargo`.

`recipes-core/ui-layer/ui-layer.bb` therefore does **not** `inherit cargo`.
Its `do_compile`:
- wraps `${CC}` + `${LDFLAGS}` in a small script, because cargo wants the
  linker as one executable path and Yocto's `${CC}` is a command plus flags;
- sets per-target `CARGO_TARGET_*_LINKER`, `CC_*`, `CFLAGS_*`, so host
  build scripts get the host gcc and target code gets the ARM one;
- points `bindgen` at the ARM sysroot via `BINDGEN_EXTRA_CLANG_ARGS_*` —
  otherwise clang reads the x86_64 host headers (the container gets
  `libclang-dev` for this);
- for libinput (#38): `inherit pkgconfig`, `DEPENDS += "libinput
  libxkbcommon udev"`, `RDEPENDS += "xkeyboard-config"` (the keyboard layout
  *data*, which nothing detects automatically), `PKG_CONFIG_ALLOW_CROSS=1`,
  and the rustup toolchain on `PATH`: `libudev-sys`'s build script runs a
  bare `rustc` and crashes if it isn't found;
- builds with `-C target-cpu=cortex-a7` (NEON for the software renderer)
  and `--remap-path-prefix` (keeps build paths out of the binary, which
  Yocto's `[buildpaths]` QA check flags);
- `do_compile[network] = "1"` + `cargo build --locked`: cargo downloads
  crates itself (cached in the container's `~/.cargo`), pinned by
  `Cargo.lock`. Trade-off accepted: this recipe can't build offline.

### Things that don't work, so you don't retry them

- **Cross-compiling on the host with Yocto's gcc.** Yocto's native tools
  are built against its "uninative" loader, with the interpreter path
  hardcoded to the *container's* `/home/builder/workspace/...` — they
  can't run on the host at all (`linker ... not found`, although the file
  exists). Build inside the container: `bitbake ui-layer`.
- **`RUST_FONTCONFIG_DLOPEN=1`.** `fontique` (Slint's system-font lookup)
  links libfontconfig, which isn't in the sysroot. The env var switches
  only `yeslogic-fontconfig-sys` to runtime `dlopen`, not `fontique` —
  the two disagree and `fontique` fails to compile. The fix is fontique's
  own feature, enabled through a direct dependency in `Cargo.toml`:
  ```toml
  fontique = { version = "0.11", default-features = false, features = ["fontconfig-dlopen"] }
  ```
  If libfontconfig is absent at runtime, fontique just finds no system
  fonts — harmless, since the font is embedded.
- **`cargo bitbake`** (for the old crate list) chokes on Slint's `dep:`
  feature syntax — moot now that the recipe no longer lists crates.

## 📜 History: the `/dev/fb0` years (#14–#37)

These sections describe the hand-written framebuffer and evdev code that #38
replaced. Kept because the lessons (and the numbers) still apply.

### 🐛 Bugs found on real hardware

The screen came up blank or garbled, then the button did nothing. Three
separate bugs, found by dumping the framebuffer to a PNG
(`ssh root@board cat /dev/fb0 > fb.raw`, decode as 16-bit RGB565) and
inspecting the process (`/proc/<pid>/wchan`):

1. **The UI never drew anything.** evdev opens devices in *blocking* mode,
   so `fetch_events()` slept until the next touch — inside the same loop
   that draws. `wchan` showed `evdev_read`. Anything visible on screen was
   leftover framebuffer content. Fix: `device.set_nonblocking(true)`.
2. **Rows are padded.** The screen is 480 px wide (960 bytes), but each
   row occupies **1024 bytes** (`/sys/class/graphics/fb0/stride`) — the
   display controller aligns rows. Using 480 as the row stride shears the
   image diagonally. `linuxfb`'s `map()` makes the same assumption and maps
   too little memory (768,000 instead of 819,200 bytes). Fix:
   `fb_platform.rs` reads the stride from sysfs and maps `stride × height`
   itself with `memmap2`.
3. **Taps landed at (0, 0).** The touch driver sends each touch as one
   evdev frame in the order `BTN_TOUCH=1, ABS_X, ABS_Y, SYN_REPORT` —
   finger-down *before* its coordinates. Acting on each event as it
   arrived put every press in the top-left corner, never on the button.
   Fix: collect the whole frame and dispatch press/move/release only at
   `SYN_REPORT`, keeping the last position across polls (a release
   carries no coordinates).

Touch calibration needed nothing: the panel reports X 0–479, Y 0–799, the
same as the screen, with no axis swap (logged at startup, see
`journalctl -u ui-layer`).

### 🖼️ No half-drawn frames: a hidden buffer (found in #34)

Slint draws a frame in layers (a row's background, a toggle's track, its
knob, the anti-aliased edges), touching the same pixels several times. The
display controller reads the framebuffer about 60 times a second, whenever it
likes. As long as Slint drew **straight into the framebuffer**, the screen
sometimes showed a half-drawn frame, visible on the DK2 as flickering pixels
while a toggle's knob slid across.

Now every frame is drawn into a hidden buffer (`FbRenderer::back`, same
layout as the framebuffer, ~800 KB), and only the **finished, changed
rectangles** (which `render()` returns) are copied to the screen, one
`memcpy` per line. The screen never sees an in-between state. What's left
is that the copy isn't synchronized with the display's refresh (no vsync
with plain fbdev); a tear during that short copy is possible in theory but
wasn't visible. Since #38 Slint's KMS backend flips whole buffers in sync
with the display's refresh, so tearing is gone by construction.

### ⚡ CPU usage: the loop must always sleep (found in #31)

Tapping the button quickly made the dashboard's CPU graph jump. Measured per
process on the board (exact `/proc/<pid>/stat` time, 2 s samples, while
tapping as fast as possible):

| | Before | After the fix |
|---|---|---|
| `ui-layer` | **up to 50% of the board** (one whole A7 core) | 5-10% |
| `backend-daemon` (M4 + encrypted MQTT to AWS) | ≤ 0.7% | ≤ 0.9% |

For comparison, 5 LED changes per second driven over the LAN WebSocket (the
full M4 → RPMsg → daemon → TLS → AWS path, but no touch/redraw) cost the
daemon only **0.6%**, so the cloud path was never the problem.

**Cause:** the main loop only slept when *no* animation was running:
```rust
if !window.has_active_animations() { std::thread::sleep(...) }
```
Slint's standard `Button` plays a short press animation on every tap. While
it runs, the loop didn't sleep at all and redrew as fast as the CPU allowed,
thousands of times a second for a display that shows 60 frames per second.
With fast tapping an animation is almost always running.

**Fix** (`src/main.rs`): always sleep, `FRAME` = 16 ms (60 fps) during
animations, otherwise until Slint's next timer but at most one frame (so
touch is still picked up within ~16 ms). The press effect looks identical.

Still visible while tapping: the whole-board total is higher than UI +
daemon (10-23% vs. ~9%). That's the **kernel** working for the taps (touch
panel interrupts, copying redrawn pixels to the display), not counted in
either process. Normal for a touchscreen, and only while someone is tapping.

Since #38 Slint's own event loop does this pacing (it renders only when
something changed, at most once per display refresh). Measured again in #38
below.

## 🖥️ HDMI monitor and screen sizes (#38)

### One screen at a time: the monitor takes over

The DK2's display controller (LTDC) has **one** output channel: it drives
either the touchscreen (DSI) or HDMI (through a SiI9022 bridge chip), never
both. Rule: **a connected monitor takes over**; unplug it and the UI is back
on the touchscreen.

- At start, `display::choose_output` opens `/dev/dri/card0`, asks every
  output for its modes (a *forced* probe: the kernel's first look at boot
  found the monitor but no modes), and sets `SLINT_DRM_OUTPUT` (+
  `SLINT_DRM_MODE`) for Slint. It then closes the device again: the first
  opener becomes the "DRM master", the one program allowed to change the
  screen, and that has to be Slint.
- Every second the UI reads `/sys/class/drm/card0-HDMI-A-1/status` (the HDMI
  chip reports plugging by itself). On a change it **restarts itself in
  place** with `exec()`: same process id, no systemd delay, ~0.3 s.
  `exec` of the real path (`/usr/bin/ui-layer`), not `/proc/self/exe`,
  or `ps`/`systemctl` show it as `exe`.
- While on the monitor, **touches are ignored**: the touchscreen is dark but
  its panel still works, and Slint would turn a finger on it into a click on
  the monitor (`pointer.rs`, via Slint's libinput event hook).
- Known cosmetic effect: during that ~0.3 s the kernel's fallback
  framebuffer (fbdev emulation, `CONFIG_DRM_FBDEV_EMULATION`, still enabled
  from #14) shows the boot image. Turning that option off would make the gap
  black; not done, judged not worth a kernel change.

### What the monitor can show: 720p

The LTDC's pixel clock is **PLL4 (594 MHz) divided by a whole number**, so the
kernel keeps only modes whose clock is (nearly) reachable. Measured with a
Dell P3223QE (4K) — `echo 0x4 > /sys/module/drm/parameters/debug`, then
`echo detect > /sys/class/drm/card0-HDMI-A-1/status` logs why each mode is
dropped:

| Mode | Needs | Reachable | Result |
|---|---|---|---|
| 1280x720 @ 60 | 74.25 MHz | 594 / 8 = 74.25 | ✅ used |
| 800x600 @ 60 | 40 MHz | 594 / 15 = 39.6 | ✅ fallback |
| 640x480, 1024x768 | 25.2 / 65 MHz | 24.75 / 66 | ❌ `CLOCK_LOW` |
| 1920x1080 and up | ≥ 148.5 MHz | — | ❌ `CLOCK_HIGH` (above the LTDC's limit) |

**1080p isn't possible on this SoC.** A 32" monitor scales 720p to full
screen. The monitor also offers 1280x720 at **50 Hz** (European TV); Slint
compares only the size and took that one, so `display.rs` picks the largest
mode *and then* the highest refresh rate (every animation at 60 instead of
50 fps). The active mode: `grep mode: /sys/kernel/debug/dri/0/state`.

### Mouse, keyboard — and a pointer we draw ourselves

Slint reads touch, mouse and keyboard through libinput. With the
**software** renderer it never *draws* the mouse pointer (only its GPU
renderers do): the mouse worked, invisibly. `pointer.rs` sees each libinput
event first (`BackendSelector::with_libinput_event_hook`, Slint feature
`unstable-libinput-09`), does exactly the same arithmetic Slint does (start
in the middle, add up movements, keep on screen), and `app.slint` draws a
12x19 arrow (`ui/images/pointer.png`, made by `tools/pointer/make_pointer.py`)
at that spot, on top of everything. It hides when the touchscreen is touched.

### One layout per screen width

| Touchscreen 480x800 | Monitor 800x600 | Monitor 1280x720 |
|---|---|---|
| ![](images/ui-38/480x800-devices.png) | ![](images/ui-38/800x600-devices.png) | ![](images/ui-38/1280x720-devices.png) |
| 2 tiles per row | 3 tiles per row | 4 tiles per row |

- `app.slint` computes `tile-columns` from the window's width (< 600 px:
  2, < 1000 px: 3, else 4; until #95 it was 1/2/3 full cards).
  `main.rs`'s `DeviceRows` splits the tiles into rows of that many (Slint's
  layouts can't wrap a list), each row its own model, so switching a lamp
  still updates only its tile. Every tile gets exactly `1/columns` of the
  width: stretching shared out only the *spare* width, and (in #38) a card
  with a slider came out wider than one without.
- The scene buttons and filter chips are one row each that scrolls
  sideways when it doesn't fit, and the bottom bar spreads over the whole
  width.
- List and form pages (Network, Settings, Paired devices, WiFi password,
  country, pairing) are centred at most **760 px** wide
  (`Theme.content-max-width`, about a phone held sideways):

  | Touchscreen | Monitor |
  |---|---|
  | ![](images/ui-38/480x800-network.png) | ![](images/ui-38/1280x720-network.png) |

- One shared page header (`ui/common.slint`: `PageHeader`, `HeaderButton`)
  replaced two copies whose standard `Button` stretched over half a
  monitor. Colors, fonts and the remaining standard buttons: #39.
- Touch targets stay 48 px everywhere: comfortable with a mouse at 720p on a
  32" screen too, so no scaling.

These pictures come from **`tools/ui_preview`**, a PC-only tool that
compiles the very same `app.slint` with the same software renderer and
renders every page to PNG at any size, with sample data. No board needed:

```bash
cargo run --release --manifest-path tools/ui_preview/Cargo.toml -- /tmp/preview            # 480x800, 800x600, 1280x720
cargo run --release --manifest-path tools/ui_preview/Cargo.toml -- /tmp/preview 1024x600   # any size
```

### Performance (measured on the DK2, #38)

CPU time of the `ui-layer` process from `/proc/<pid>/stat`; the load test
switches LD7 20 times in 21 s over the LAN API (each switch animates a
toggle). The worst case is a full-screen redraw every frame:
`SLINT_DEBUG_PERFORMANCE=refresh_full_speed,console /usr/bin/ui-layer`.

| | Touchscreen 480x800 | Monitor 1280x720 |
|---|---|---|
| Idle | 0.45% of one core | **0.45%** |
| 20 toggle animations in 21 s | 9.2% | **12.6%** |
| Full-screen redraw every frame | — | **60 fps** (the display's limit), ~38% of the board |
| Memory (RSS) | 7.8 MB | 7.8 MB |

The monitor has 2.4x the pixels, yet interaction costs only about a third
more: Slint redraws only what changed. Even the worst case (a page switch
redraws everything) takes under one 60 Hz frame.

**GPU path evaluated, not adopted.** Slint could render with femtovg on the
Vivante GPU (ST's `galcore` + `libEGL`/`libGLESv2`/`libgbm`, all on the
board). Not worth it: the software renderer already meets the budget
(idle ≈ 0, interaction bounded, 60 fps worst case); a proprietary driver
fault would mean a black screen; and the sandbox would have to allow
`/dev/galcore` and, typically, writable+executable memory
(`MemoryDenyWriteExecute=yes` would go). The only thing it would give for
free is the mouse pointer, which we draw anyway.

## 🔄 Dev loop

Faster than a reflash for UI-only changes (since #38):
```bash
make deploy-ui        # bitbake ui-layer in the container, copy binary + unit, restart
make deploy-backend   # the same for backend_daemon
```
(`yocto_layers/deploy_app.sh`. Only the binary and its systemd unit are
copied; new *libraries* need a real `make build-hw` + `make flash-hw`
([[Flashing-Guide]]) — the board has no package manager.)

Layout work doesn't need the board at all: `tools/ui_preview` (above).

`cargo check` on the PC needs the libinput/udev/xkbcommon development
files since #38; without them, a stub is enough for type checking:
```bash
mkdir -p /tmp/pc && printf 'Name: libudev\nDescription: stub\nVersion: 255\nLibs: -ludev\nCflags:\n' > /tmp/pc/libudev.pc
PKG_CONFIG_PATH=/tmp/pc cargo check        # in linux_a7/ui_layer
```

### Type-checking the UI on the PC

The UI crate can't **link** on the PC (it needs the board's libinput and
libudev), but `cargo check` only compiles. Stub `pkg-config` files are enough
for that:

```bash
mkdir -p /tmp/fake-pc && for lib in libudev libinput; do
  printf 'Name: %s\nDescription: stub\nVersion: 250\nLibs: -l%s\nCflags:\n' $lib ${lib#lib} > /tmp/fake-pc/$lib.pc
done
cd linux_a7/ui_layer && PKG_CONFIG_PATH=/tmp/fake-pc cargo check
```

It catches Slint and Rust errors in seconds, instead of a bitbake build.
Together with `tools/ui_preview` (renders every page to PNG), most UI work
can be checked before `make deploy-ui`.
