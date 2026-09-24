# A7 Software Architecture

Detailed design for the two Rust processes on the Cortex-A7 side — how they're
split, how they talk to each other, and why. Complements the high-level
overview on [[Home]]; this page is the module-level detail behind it.

Status as of 2026-09-24 (updated): see the paragraph below for the original
build-up; since then `health.rs` (hub health in the cloud, #29) and
`shadow.rs` (one AWS named shadow per device, #31) and `store.rs` (the
persistent device registry, #33, see below) were added, and the next
steps (capability-based device model, LAN
pairing/authentication for the Flutter app) are planned in [[Project-Schedule]].

Status as of 2026-09-22: `state.rs` and `ws.rs` are both implemented and
verified end-to-end — locally (`cargo test`, and a real external WebSocket
client exercising every message type including disconnect/reconnect), and
through the full Yocto/QEMU pipeline. [#10](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/10)
(backend_daemon skeleton) and [#13](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/13)
(Axum WebSocket server) are both done, as are `mqtt.rs` ([#15](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/15))
and `rpmsg.rs` ([#12](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/12)).
`ui_layer` ([#14](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/14))
runs on the board and toggles LD7 end to end — see [[UI-Layer]]. `mqtt.rs`
was then made production-shaped ([#26](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/26):
mTLS, AWS Device Shadow, LD7 synced to the cloud as `ld7`) — see [[Cloud-MQTT]]. Device support (camera, vacuum, TV, or otherwise) is
intentionally general-purpose, not prioritized by category, and has no issue
filed yet — this page covers the platform layer adapters will plug into
later, not the adapters themselves.

## 🧩 Process split

```mermaid
graph TD
    subgraph BD ["backend_daemon — Tokio, one process, 2 worker threads"]
        direction TB
        Main["main.rs\nspawn subsystems, await shutdown"]
        State["state.rs\nHubState actor"]
        WS["ws.rs\nAxum WebSocket server (#13)"]
        MQTT["mqtt.rs\nRumqttc, mTLS, AWS shadows (#15, #26, #31)"]
        SHADOW["shadow.rs\nshadow topics/JSON (#31)"]
        HEALTH["health.rs\nCPU, memory, temp... (#29)"]
        RPMSG["rpmsg.rs\nM4 link (#12)"]
    end

    UI["ui_layer — Slint GUI, separate process\nrenders to /dev/fb0 (#14)"]

    Mobile["📱 LAN / mobile client\n(Flutter app planned, #48)"]
    Cloud["☁️ Cloud: AWS IoT Device Shadow\n(dev: local Mosquitto)"]
    M4["Cortex-M4 firmware, Zephyr (#11)"]

    Mobile <-->|WebSocket| WS
    UI -->|"WebSocket, ws://127.0.0.1 — same protocol as Mobile"| WS
    MQTT <--> Cloud
    RPMSG <-->|RPMsg / OpenAMP| M4

    WS --> State
    MQTT --> State
    RPMSG --> State
    RPMSG -.->|"LED state (watch channel)"| MQTT
    SHADOW --- MQTT
    HEALTH --> MQTT

    classDef done fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b1b1b;
    classDef planned fill:#f5f5f5,stroke:#757575,stroke-width:1.5px,stroke-dasharray:5 5,color:#1b1b1b;
    class Main,State,WS,MQTT,RPMSG,UI,SHADOW,HEALTH done;
```

Two independent processes, matching the Makefile's `build-a7` target:

| Process | Role | Framework |
| :--- | :--- | :--- |
| `linux_a7/backend_daemon` | The hub — owns every external connection (devices, mobile/LAN, cloud, M4) and all application state | Tokio (async) |
| `linux_a7/ui_layer` | Touchscreen GUI, deliberately "dumb" — renders whatever state the daemon sends, forwards touch input back, holds no state of its own | Slint, `/dev/fb0` |

Runtime is pinned explicitly: `#[tokio::main(worker_threads = 2)]`, matching
the DK2's physical Cortex-A7 core count (650-800 MHz per `cpu0_opp_table` in
the kernel DT) rather than relying on Tokio's auto-detect — same result
today, but documents the intent instead of it looking accidental.

## 🗂️ State ownership: actor, not Mutex

`state.rs` owns `HubState` exclusively. Every other task — device tasks (once
device-adapter work exists), `ws.rs`, `mqtt.rs`, `rpmsg.rs` — holds a cloned
`mpsc::Sender<Msg>` and only ever *sends messages* to read or write state,
never touches `HubState` directly. A read that needs an answer carries a
`oneshot::Sender` for the reply.

Chosen over `Arc<Mutex<HubState>>`:
* No lock is ever held across an `.await` — one slow task can't stall
  everyone else waiting on the same lock.
* No deadlock surface — there's exactly one owner.
* The message enum is a self-documenting list of everything anyone is
  allowed to do to hub state.

One actor for *all* hub state, not one per device — same total memory either
way, but N actors means N extra tasks/channels for no benefit at this scale
(tens of devices, not thousands).

`Semaphore` is reserved for a different problem — bounding concurrent
CPU-bound work later (e.g. capping simultaneous video decode operations; the
STM32MP157 has no hardware video decoder, only a Vivante GPU for 3D/
compositing, so decode is a real CPU cost, not a config option). It isn't a
state-sharing mechanism and isn't part of this design today.

### What actually gets copied, and when — a common mix-up worth being precise about

Easy to assume "opening a new WebSocket connection copies the actor's
data" — it doesn't. Two genuinely different things happen, at different
times, and only one of them touches real device data:

* **On connect:** `ws.rs` clones the actor's `mpsc::Sender<Msg>` handle for
  that connection's own task. This is a *cheap handle* — a ticket that lets
  this one connection drop messages into the actor's mailbox — not a copy
  of `HubState`. The `HashMap` of device data never moves and is never
  touched just because a socket opened. `main.rs` creates exactly one
  `(state_tx, state_rx)` pair at startup; `state_rx` (the only way to ever
  pull a message out of the mailbox) goes to `state::run` and nowhere
  else — `state_tx` is what gets cloned, repeatedly, cheaply, by every
  connection and every future subsystem (`mqtt.rs`, `rpmsg.rs`) that needs
  to talk to state.
* **On a query:** only when a client actually sends `GetDevice`/
  `GetAllDevices` does `state.rs` do a narrow `.clone()` of *just the data
  asked for*, and send that back over that one request's own `oneshot`
  reply channel. This is a real copy of real data — but small, on-demand,
  and scoped to exactly what was asked, not "the whole actor" and not
  triggered by connecting.

Verified concretely: two separate WebSocket connections were opened
back-to-back against a running `backend_daemon` (`connection 1` sets a
device's state and disconnects; `connection 2` reconnects and asks for it)
— the second connection saw the first connection's update, proving the data
lives in the one shared actor and was never duplicated per-connection.

## 💾 Persistent device registry (`store.rs`, #33)

The actor's map is still the one live copy, but since #33 it's also saved to
the `userfs` partition, so devices survive a restart, a reboot and a power
cut:

```
/usr/local/var/lib/universal-controller/     (mode 700, files 600)
├── devices.json        the registry (latest copy)
├── devices.json.prev   the copy before it (fallback)
├── shadows.json(.prev) which AWS shadows exist (see Cloud-MQTT)
└── *.bad               a copy found damaged at start, kept for inspection
```

Override the folder with `HUB_DATA_DIR=...` (e.g. when running the daemon on
the PC).

**File format:** one header line, then JSON:
```
UCSTORE schema=1 len=67 crc32=67a86d74
{
  "lamp-1": { "on": true },
  ...
}
```
- `schema`: the payload's layout version. When the capability model (#34)
  changes it, the loader converts old files instead of rejecting them.
- `len`: catches a file cut short by a power loss.
- `crc32`: catches accidental damage (a torn write, a bad flash cell). It
  does **not** stop deliberate tampering, because anyone who edits the file can
  recompute it. That's what signatures are for (see [[Security-Plan]]).
  Hand-written in `store.rs` (15 lines, checked against the standard test
  value) rather than a new crate, to keep the bitbake crate list unchanged.

**Saving, power-loss safe** (`Store::save`):
1. Write the complete new copy to `devices.json.tmp`, `fsync` it.
2. Rename the current copy to `.prev`, but only if it's intact, so a copy
   that went bad can never push a good `.prev` out.
3. Rename `.tmp` to `devices.json`.
4. `fsync` the directory: a rename changes the directory, and without this the
   rename itself could be lost at power-off.

A rename swaps a file in one step, so wherever the power goes, one complete,
checksummed copy exists. A cut during step 1 leaves a broken `.tmp`, which is
ignored. A cut between steps 2 and 3 leaves no `devices.json` but a good
`.prev`, which is loaded.

**Loading** (at start, before the actor runs): latest copy, else `.prev`.
Every outcome is logged:

| Log line | Meaning |
|---|---|
| `store: no device registry yet ... starting empty` | First start (or userfs wiped). |
| `state: N device(s) loaded` | Normal. |
| `store: WARNING ... latest copy unusable (checksum mismatch ...) -- using the PREVIOUS copy` | Damage detected; the latest copy is now `devices.json.bad`. The last change may be lost. |
| `store: ERROR ... no usable copy ... starting EMPTY` | Both copies damaged, both kept as `*.bad`. |

"Unusable" also covers a correct checksum with content this daemon can't
read (a newer `schema`), so a downgrade never misreads a newer file.

**Who writes, and when:** `state.rs` encodes the whole registry after every
*real* change (setting a lamp that's already on to "on" costs no write) and
hands it to a writer task over a `watch` channel. That channel only holds the
latest value, so a burst of changes during one slow `fsync` ends in one more
write, not one per change. There's also only one writer, so an older state can
never overwrite a newer one. The `fsync`s run in `spawn_blocking`, never on
the async worker threads. The file is sorted by device id, so saving the same
devices twice gives identical bytes.

**Verified on the DK2 (2026-09-24):** devices survive `reboot` and pulling the
power right after a change. A one-character change to `devices.json` was
detected (`checksum mismatch`), the file moved to `.bad`, and `.prev` loaded.

**Adding devices by hand** until the add-device wizard exists:
`tools/hub_ws.py`, a small client for the WebSocket API:
```bash
python3 tools/hub_ws.py stm32mp1.local set lamp-1 on=true brightness=80
python3 tools/hub_ws.py stm32mp1.local list
python3 tools/hub_ws.py stm32mp1.local remove lamp-1
```

## 🔌 Local IPC: `ui_layer` ↔ `backend_daemon`

`ui_layer` connects to `ws.rs`'s Axum WebSocket server as an ordinary local
client (`ws://127.0.0.1:PORT`) — the same protocol a phone or LAN browser
uses, not a separate Unix-socket/custom-framing protocol. One server
implementation to build and maintain, and the touchscreen and any mobile
client see the identical state-update stream by construction. Implemented
at `ws://127.0.0.1:8080/ws`; since #34 it speaks protocol v2 (devices with
capabilities, commands, pushed events), see [[Device-Model]].

## ⚙️ CPU-bound work

Tokio's scheduler is cooperative — nothing preempts a task that's actually
computing, not even something more urgent. Anything CPU-heavy (decode,
hashing, heavy parsing) goes through `tokio::task::spawn_blocking`, which
runs it on Tokio's separate blocking-thread pool instead of the 2 async
worker threads, so it can't starve device I/O or the RPMsg link.

## 🔀 Two different concurrency models, on purpose

| | `backend_daemon` (A7) | M4 firmware, Zephyr ([#11](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/11)) |
| :--- | :--- | :--- |
| Scheduling | Cooperative — tasks run until they voluntarily hit an `.await` that isn't ready; never forcibly interrupted | Preemptive, priority-based — a real RTOS timer tick can interrupt a running task mid-instruction |
| Task memory | Heap-allocated state machine per task (compiler-generated, since state must survive across separate `poll()` calls) | Dedicated, statically-sized stack per task, no heap — standard embedded practice (deterministic timing, no fragmentation risk) |
| Why | I/O-bound: juggling many slow network connections cheaply is exactly what cooperative async suits | Hard-real-time: the entire reason this SoC has a separate M4 core is so deterministic work never has to fight Linux scheduling for it |

Not an inconsistency — `backend_daemon` is explicitly *not* the hard-real-time
path, RPMsg ([#12](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/12))
is the only coupling between the two.

## 📋 Open / deliberately deferred

| Item | Status |
| :--- | :--- |
| Device-adapter design (camera, vacuum, TV, etc.) | No issue filed yet — general-purpose by intent, not designed here |
| Graceful shutdown (a `broadcast` channel telling subsystems to stop cleanly) | Deferred until `backend_daemon` has real subsystems to shut down |
