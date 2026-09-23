# UI Layer: Slint on `/dev/fb0`

The touchscreen GUI (`linux_a7/ui_layer`,
[#14](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/14)):
how it draws and reads touch with no window system, why it's built with a
different Rust toolchain than the rest of the image, and the hardware bugs
found bringing it up on the DK2. Companion to [[A7-Software-Architecture]]
(where `ui_layer` sits in the process split) and [[M4-Firmware]] (the other
end of the LED button).

## 🧩 What it does today

One screen, one button: "LED is OFF" / "Turn ON". Tapping it sends
`{"action":"set_led","on":true}` to `backend_daemon`'s WebSocket
(`ws://127.0.0.1:8080/ws`), which forwards `LED ON` to the M4 over RPMsg;
the M4 drives LD7 and replies with the LED's state, which flows back to the
screen. The UI never flips its own label — it only shows what the daemon
confirms, per the "dumb UI" rule in [[A7-Software-Architecture]].

```
touch panel ──evdev──▶ ui_layer ──WebSocket──▶ backend_daemon ──RPMsg──▶ M4 ──GPIO──▶ LD7
   /dev/input/event1      │                         ws.rs / rpmsg.rs
                          └──▶ /dev/fb0 (Slint software renderer)
```

Runs as `ui-layer.service` (starts after `backend-daemon`, restarts on
failure after 2 s). Hardware image only — QEMU has no display or touch panel.

## 🖼️ Drawing without a window system

| File | Job |
|---|---|
| `src/fb_platform.rs` | Slint's CPU-only `renderer-software` draws straight into `/dev/fb0`'s memory-mapped pixels (RGB565) |
| `src/touch_input.rs` | Reads the `EP0110M09` touch panel from evdev, turns it into Slint pointer events |
| `src/ws_client.rs` | Synchronous `tungstenite` client on its own thread, reconnects every 2 s |
| `src/main.rs` | One plain loop: timers → touch → daemon updates → draw → sleep |
| `ui/app.slint` | The screen itself; embeds DejaVuSans, so no system fonts are needed |

Why not Slint's `backend-linuxkms`: it wants a full DRM/KMS + GPU stack.
`renderer-software` plus two small hand-written files is simpler and has no
extra dependencies.

**Kernel prerequisite:** `/dev/fb0` only exists with
`CONFIG_DRM_FBDEV_EMULATION=y` — the DK2's display driver (`stm` DRM +
`panel-otm8009a`) worked all along, but ST's default kernel config doesn't
expose it as a framebuffer. Added as a kernel config fragment in
`recipes-kernel/linux/`. On the board:
```
/sys/class/graphics/fb0/name           stmdrmfb
/sys/class/graphics/fb0/virtual_size   480,800
/sys/class/graphics/fb0/bits_per_pixel 16
/sys/class/graphics/fb0/stride         1024     <- not 960! see below
```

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
- points `bindgen` (used by `linuxfb` for `<linux/fb.h>`) at the ARM
  sysroot via `BINDGEN_EXTRA_CLANG_ARGS_*` — otherwise clang reads the
  x86_64 host headers (the container gets `libclang-dev` for this);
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

## 🐛 Bugs found on real hardware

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

## ⚡ CPU usage: the loop must always sleep (found in #31)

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

Lesson for #38 (bigger screens): measure before and after. At 1080p the
software renderer handles ~5x more pixels, and the frame cap is what keeps
interaction cost bounded.

## 🔄 Dev loop

Faster than a reflash for UI-only changes:
```bash
# build inside the container
cd yocto_layers && docker compose run --rm -T yocto-builder bash -c \
  'source poky/oe-init-build-env build >/dev/null && bitbake ui-layer'
# deploy the binary
ssh root@stm32mp1.local systemctl stop ui-layer
scp build/tmp/work/cortexa7t2hf-neon-vfpv4-poky-linux-gnueabi/ui-layer/1.0/image/usr/bin/ui-layer \
    root@stm32mp1.local:/usr/bin/
ssh root@stm32mp1.local systemctl start ui-layer
```
`cargo check` on the host still works for quick compile checks (native,
not ARM). For the whole system: `make build-hw` + `make flash-hw`
([[Flashing-Guide]]).
