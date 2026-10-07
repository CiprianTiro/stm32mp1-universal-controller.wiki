# Cameras

> **Implemented in
> [#43](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/43)**,
> folded into
> [#74](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/74)
> (merged 2026-10-07, PR #100). Verified on the DK2 with the project's Tapo
> C200 (RTSP Camera Account, ONVIF): pictures, live video, pan/tilt.
> The Tapo's own settings (privacy, motion, night vision) are on
> [[Vendor-Accounts]].

**The constraint:** the STM32MP157 has **no video decoder**. Every frame
shown on the hub is decoded in software by the two Cortex-A7 cores. So the
hub shows **pictures** by default and **live video** only while someone
watches it on the camera's page; full-quality video is the **phone app's**
job: it gets the stream URL and plays the camera directly, decoding in
hardware. **No video ever goes through a cloud, and the hub records
nothing** (recording, if wanted, is the camera's own microSD card).

## ➕ Adding a camera

| Template | For | Setup |
|---|---|---|
| **IP camera (RTSP)** (`rtsp-camera`) | any RTSP/ONVIF camera: Tapo, Reolink, Hikvision, Dahua… | **guided**: address, stream path, port, user, password · **advanced**: the whole `rtsp://` URL |
| **ESP32-CAM** (`esp32-cam`) | boards running the CameraWebServer example | found by a port probe (port 81, Espressif MAC), or the address typed in |

User name and password are stored as **secrets** and percent-encoded into
the URL (a password with `@` or `:` works). Pick the camera's **small
stream** as the path (Tapo `/stream2`, Reolink `/h264Preview_01_sub`,
Hikvision `/Streaming/Channels/102`): the hub finds the HD one next to it
by itself (below).

**Tapo:** create a **Camera Account** in the Tapo app (in the camera's
advanced settings) and turn on third-party compatibility; that account,
not the Tapo account, is the RTSP/ONVIF login.

## 🖼️ Pictures (the default)

`camera.rs`, `Snapshots`. While the camera's page is open, the screen asks
for a picture every 2 s (a new request only after the last one came).

* **RTSP:** `ffmpeg` decodes **only the key frames** (`-skip_frame
  nokey`: one full picture every 1–2 s; the frames between are skipped
  undecoded) and writes them as JPEG, at most 1280 px wide.
* **From the HD stream:** the small stream looks blurry; key frames of
  the HD stream, scaled down, are much sharper and still affordable (one
  every 1–2 s). `hd_of()` knows the naming of Tapo, Reolink, Hikvision and
  Dahua; if HD gives no picture, the small stream is used for good.
* **ESP32-CAM:** one HTTP GET of `/capture`: a JPEG, nothing to decode.
* **Only while someone looks:** ffmpeg starts at the first request and
  stops 30 s after the last.

**Measured:** ~5 % CPU on the DK2 (Tapo C200).

## ▶️ Live video on the hub's screen

The **Live** button on the camera's page.

```
camera ──RTSP──▶ ffmpeg (nice 10) ──raw RGB──▶ backend_daemon ──WebSocket──▶ ui_layer ──▶ screen
                 decodes every frame,          keeps only the                shows each frame
                 scales to the picture         newest frame                  the moment it comes
```

* ffmpeg decodes **every frame** of the small stream and outputs **raw
  RGB already at the picture's size** (scaled, letterboxed): nothing to
  encode in between, nothing to decode in the UI.
* Only the **newest** frame is kept at each stage: a frame the screen had
  no time for is replaced, so the picture never lags behind.
* ffmpeg runs at **nice 10**: the UI and the hub always come first; the
  video gets what's left.
* It stops 5 s after the page closes or Live is turned off. One stream
  from the camera at a time: pictures pause while Live plays (a Tapo
  refuses a second stream).

**Measured (2026-10-07, Tapo C200 small stream = 1280×720 at 20 fps,
picture 436×244):** **20 frames/s shown**, every frame the camera sends.
ffmpeg ~36 % CPU, ui_layer ~14 %, backend_daemon ~5 %; ~39 % of the two
cores still idle. Both sides log the rate every 10 s while Live plays:

```bash
ssh root@<hub> 'journalctl -u backend-daemon -u ui-layer --since "-2min" | grep "frames/s"'
```

`... from ffmpeg` below the camera's rate = decoding can't keep up;
`... shown` well below that = the screen can't.

> **Bugs found on hardware (2026-10-06/07), each one making Live choppy:**
> 1. **JPEG per frame:** the first version encoded every frame as JPEG
>    and decoded it again in the UI: both cores busy, 0.83× real time.
>    → raw RGB at the screen's size.
> 2. **Resampling 20 → 15 fps:** the filter dropped every 4th frame, so
>    motion jumped at that beat although "15 frames/s" came. The Tapo's
>    "small" stream turned out to be 1280×720 at 20 fps. → frames at the
>    camera's own rate.
> 3. **A 50 ms poll:** the UI picked frames up on a 50 ms timer; 15–20 fps
>    frames on a 50 ms grid are shown for uneven times. → the connection
>    thread wakes the UI the moment a frame comes.
> 4. **nice 10 silently refused:** `backend-daemon.service`'s system-call
>    filter (`~@resources`) blocks `setpriority`. → allowed again
>    (`SystemCallFilter=setpriority`): without `CAP_SYS_NICE` a process
>    can only *lower* its own priority.
> 5. Fewer copies of each 1.1 MB frame (from ~6 to ~4).

## 🕹️ ONVIF: pan/tilt, presets, motion

`onvif.rs`, with the same user and password, for cameras that offer ONVIF
(Tapo on port 2020; Reolink, Hikvision, Dahua on 80). A camera without
ONVIF simply doesn't get these.

* **Pan/tilt:** the D-pad on the camera's page; each tap is one nudge
  (ContinuousMove, then Stop).
* **Presets:** the positions saved in the camera, as chips.
* **Motion:** kept subscribed to (PullPoint); reported as a `sensor`
  reading `motion` (1 / 0), so automations can use it ([[Automations]]).

WS-Security digest login (the password is never sent); the camera's clock
is asked first, as the digest must match it.

## 📱 For apps

The `camera` capability's `stream` action hands an app the stream URLs
(HD and small, with the credentials) over the local, paired connection
([[Local-Security]]); the app plays the camera directly on the LAN.

## 🔒 Security notes

* ffmpeg runs as `backend_daemon`'s child inside its sandbox
  ([[Hardening]]); the stream URL with its password is in ffmpeg's
  arguments, which only `hubd` (and root) can see (`ProtectProc=invisible`).
* RTSP over **TCP** only: no UDP ports to open in the firewall.
* The image's ffmpeg is cut down (`ffmpeg_%.bbappend`: RTSP/HTTP input,
  H.264/HEVC/MJPEG decoders, MJPEG encoder; ~4 MB).
