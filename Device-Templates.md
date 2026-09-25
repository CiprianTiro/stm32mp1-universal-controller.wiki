# Device Templates: adding any kind of device

> **DRAFT — design proposal for
> [#40](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/40),
> under review. Nothing here is implemented yet.** Once agreed, this page
> becomes the "how to write a template" guide the DoD asks for. Open
> questions are collected at the end.

How the hub learns a new kind of device without new screens: a **template**
(data) describes the device type and its setup; an **adapter** (code)
speaks its protocol; the **wizard** turns the template into setup screens,
on the touchscreen and in the phone app alike. Built against the setup
patterns P1–P6 of [[Device-Catalog]].

## 🧱 Three pieces

```
  template (JSON, data)            adapter (Rust, code)             device (instance)
  ─────────────────────            ────────────────────             ─────────────────
  "WLED light"                     "wled": speaks WLED's            "Kitchen strip"
  capabilities: switch,            HTTP/WebSocket API               id kitchen-strip
    dimmer, color          ──────▶ setup actions (test,     ──────▶ template: wled
  discovery: mdns _wled._tcp       pair, login...)                  config: {host: 192.168.1.50}
  setup steps: discover → test     runtime: state, commands,        secrets: (none)
                                   health                           capabilities + online
```

| | What it is | Who writes it | Cost of a new one |
|---|---|---|---|
| **Template** | one JSON file per device *type* | anyone, no Rust | a file |
| **Adapter** | one Rust module per *protocol family* | developers | code + tests |
| **Device** | one entry in the registry per *real device* | the wizard | – |

A new Shelly model = a new template for the existing adapter. A new brand
with its own protocol = an adapter + a template.

## 📄 Template format (version 1)

Shipped in the image at `/usr/share/universal-controller/templates/*.json`
(read-only; one file per template, loaded and checked at start — a broken
template is logged and skipped, never fatal).

```jsonc
{
  "format": 1,                        // the template FORMAT version (this page)
  "id": "wled",                       // unique, [a-z0-9-]
  "version": 1,                       // this template's own version
  "name": "WLED light",               // shown in the wizard
  "category": "lighting",             // see Categories
  "description": "LED strips and lamps running WLED (ESP8266/ESP32).",
  "adapter": "wled",                  // which adapter (code) runs it
  "adapter_config": {},               // fixed settings for the adapter, e.g. {"protocol": "miio"}
  "capabilities": ["switch", "dimmer", "color"],
  "inputs": [ /* the values setup collects, see Inputs */ ],
  "discovery": [ /* how to find it on the LAN, see Discovery */ ],
  "setup": [ /* one or more variants of steps, see Setup */ ],
  "errors": { /* plain-language messages per error kind, optional */ },
  "defaults": { "name": "LED strip", "room": "" }
}
```

**Categories** (the wizard's first menu): `lighting`, `plugs`, `media`,
`climate`, `covers`, `cameras`, `vacuums`, `sensors`, `locks`, `energy`,
`other`.

### Inputs

Everything setup collects, declared once, used by steps by `id`. Each value
ends up in the device's **config** (plain) or its **secrets** (never shown
again, never logged — see Secrets).

| Field | Meaning |
|---|---|
| `id` | name the adapter sees, e.g. `host` |
| `type` | `text`, `number`, `secret`, `choice`, `toggle` |
| `label`, `hint` | what the form shows |
| `required` | default `true` |
| `validate` | rules, below |
| `choices` | for `choice`: `[{"value": "miio", "label": "Xiaomi app"}, ...]` |
| `default` | pre-filled value |

**Validation rules** (checked in the backend, so the phone app gets the
same checks): `pattern` — one of `host` (IP or hostname), `ipv4`, `email`,
`digits`, `hex`, or a regular expression; `min_length` / `max_length`;
`min` / `max` (numbers). A failed rule shows the input's `hint` next to the
field.

### Discovery

How to pre-fill a device found on the LAN. Each entry fills inputs from
what was found (`{address}`, `{port}`, `{name}`, `{txt.<key>}`,
`{header.<name>}`).

| `method` | Finds | Example |
|---|---|---|
| `mdns` | devices announcing a service | `{"method": "mdns", "service": "_wled._tcp", "fill": {"host": "{address}", "name": "{name}"}}` |
| `ssdp` | UPnP devices | `{"method": "ssdp", "search": "urn:lge-com:service:webos-second-screen:1", "fill": {"host": "{address}"}}` |
| `udp_broadcast` | devices answering a probe | WiZ, Tapo, Tuya |
| `ws_discovery` | ONVIF cameras | Tapo, Reolink |

The wizard's `discover` step runs every entry for a few seconds and shows
one pick-list, **devices already added marked as such**, plus "Not listed?
Enter it by hand" (the advanced variant).

### Setup

One or more **variants** (the "guided vs advanced" lesson: same device,
two ways in); each a list of **steps**. After the last step the wizard
always asks for **name and room** — templates don't repeat that.

```jsonc
"setup": [
  { "id": "guided",   "label": "Find it automatically", "steps": [ ... ] },
  { "id": "advanced", "label": "Enter the address",     "steps": [ ... ] }
]
```

**Step types** — each exists for a setup pattern:

| `type` | Shows | For | Key fields |
|---|---|---|---|
| `info` | text (+ optional image) and "Next" | all (preparation: "switch the TV on") | `text`, `image` |
| `discover` | the pick-list above | P1–P4 | – |
| `form` | fields | P2 (passwords), advanced variants | `fields: [input ids]` |
| `confirm_on_device` | a waiting screen with hints and a countdown; the adapter runs an action that succeeds when the user confirms on the device | **P3** (LG/Samsung TV, Hue button, Roomba) | `action`, `hint`, `hints` (rotated while waiting), `timeout_s` |
| `code_from_device` | a field for a code the device shows, then the adapter's action | P3 (Sony/Android TV PIN) | `action`, `field` |
| `vendor_login` | email + password, then a one-time code if the vendor asks, then a pick-list of the account's devices | **P4/P5** (Tapo, Roborock, EZVIZ) | `action` (`login`), `otp_action`, `list_action` |
| `choice` | one choice changing what follows | several protocols per category (Roborock miIO vs TCP) | `field`, `then: {value: [steps]}` |
| `test` | "Testing…", then OK with the current state, or a plain-language error | all | – (adapter's `probe`) |

An adapter **action** receives the inputs collected so far, may take time
(a `confirm_on_device` action waits for the user), and returns new values
— e.g. the LG TV's `pair` returns `client_key`, stored as a secret.

### Errors in plain language

Adapters fail with an **error kind**; the wizard shows a sentence, not a
stack trace. Built-in sentences, overridable per template:

| Kind | Default text |
|---|---|
| `unreachable` | "The hub can't reach the device. Is it on and on the same network?" |
| `refused` | "The device refused the login. Check the password." |
| `timeout` | "No answer in time. Try again." |
| `not_confirmed` | "The device wasn't confirmed. Accept the prompt on it and try again." |
| `unsupported` | "This device (or its firmware) isn't supported by this template." |
| `vendor` | "The vendor's service said: {message}" |

```jsonc
"errors": { "not_confirmed": "Accept the \"Universal Controller\" prompt on the TV with its remote, then try again." }
```

## 🔒 Secrets

Inputs of type `secret` and secrets an adapter returns (the TV's
`client_key`, a vendor token) are stored **apart from the registry**:
`/usr/local/etc/universal-controller/secrets/secrets.json`, owned by `hubd`,
mode 600, written with `store.rs` (checksum, previous copy). They're
**never logged, never sent to any client** — the API is write-only for
them — and never in the device JSON the cloud sees. The device only holds a
reference. #50 moves this one file into OP-TEE secure storage; nothing else
changes then.

## ⚙️ Adapter interface (backend_daemon)

```rust
/// One protocol family: "m4-led", "wled", "lg-webos", ...
trait Adapter {
    fn id(&self) -> &'static str;

    /// Setup: a named action a step asks for ("pair", "login", "list").
    /// Gets the inputs so far, returns values to add (plain or secret).
    async fn action(&self, name: &str, inputs: &Inputs) -> Result<Values, SetupError>;

    /// Setup's `test` step and a first look: can we talk to it, and what's
    /// its state right now?
    async fn probe(&self, config: &Config, secrets: &Secrets) -> Result<Capabilities, SetupError>;

    /// Runtime: start the device's own task (see below).
    fn start(&self, device: DeviceId, config: Config, secrets: Secrets, hub: HubLink) -> DeviceHandle;
}
```

**At run time every real device has its own task** — the way the M4 LED
already works (`control::run_led_driver`): it keeps the connection (a
WebSocket to the TV, to WLED), reports state changes into `state.rs`, takes
commands from `control.rs` (which routes by the device's adapter), and
reports **health**: the device gets an `online` field (`true`, `false`,
`"unauthorized"` — e.g. the TV's key was revoked), shown greyed-out on the
screen. Reconnecting with backoff is the task's job; a dead device never
blocks others.

**Changes to the existing model:**
- `source` (today `virtual` / `m4_led`) becomes the adapter's id
  (`virtual`, `m4-led`, `wled`, `lg-webos`, …); existing registries are
  converted on load.
- A device gains `config` (the adapter's plain settings: host, …) and
  `online`.
- **New capability `media`** for the TV: `{"volume": 0-100, "muted": bool,
  "input": "HDMI_1"}` (power stays `switch`, as device.rs already planned).
  The other catalog capabilities (`cover`, `climate`, `vacuum`, `camera`,
  `lock`, `energy`) arrive with their first device.

## 🧙 The wizard: backend-driven

The **backend runs the wizard session** (which step, what's collected,
validation, calling the adapter); the touchscreen and the phone app only
**render the current step** and send answers. So the logic exists once,
and the phone app (#48) needs no per-device code at all.

| Request | Reply |
|---|---|
| `list_templates` | `templates` — id, name, category, description |
| `wizard_start {template, variant?}` | `wizard_step {session, step, …}` |
| `wizard_answer {session, values}` | the next `wizard_step`, or `wizard_error {field?, message}` |
| `wizard_back {session}` | the previous step |
| `wizard_finish {session, name, room}` | `device {…}` (added) |
| `wizard_cancel {session}` | `ack` |

Events during long steps: `wizard_progress {session, message}`
(discovery results arriving; hints while waiting for a TV prompt).
Sessions expire after 10 minutes of inactivity. Only one wizard at a time
per client.

**On the touchscreen:** Devices → "+ Add device" → category → device type →
(variant) → the steps → test → name and room → done, the new card
appears. Every step type is one generic Slint component.

## 📝 Reference templates

### M4 LED (built in — no setup)
```jsonc
{ "format": 1, "id": "m4-led", "version": 1, "name": "Board LED", "category": "lighting",
  "adapter": "m4-led", "capabilities": ["switch"], "builtin": true, "setup": [] }
```
`builtin`: created automatically, can't be added or removed — what
`control.rs` does today, now declared as data. #41's relays and LED strips
follow the same pattern (`m4-relay`, `m4-ledstrip`).

### WLED (P1: discover, test, done)
```jsonc
{ "format": 1, "id": "wled", "version": 1, "name": "WLED light", "category": "lighting",
  "adapter": "wled", "capabilities": ["switch", "dimmer", "color"],
  "inputs": [ { "id": "host", "type": "text", "label": "Address", "hint": "The IP address shown in the WLED app, e.g. 192.168.1.50", "validate": { "pattern": "host" } } ],
  "discovery": [ { "method": "mdns", "service": "_wled._tcp", "fill": { "host": "{address}", "name": "{name}" } } ],
  "setup": [
    { "id": "guided",   "label": "Find it automatically", "steps": [ { "type": "discover" }, { "type": "test" } ] },
    { "id": "advanced", "label": "Enter the address",     "steps": [ { "type": "form", "fields": ["host"] }, { "type": "test" } ] }
  ],
  "defaults": { "name": "LED strip" } }
```

### LG webOS TV (P3: confirm on the TV, secret key)
```jsonc
{ "format": 1, "id": "lg-webos-tv", "version": 1, "name": "LG TV (webOS)", "category": "media",
  "adapter": "lg-webos", "capabilities": ["switch", "media"],
  "inputs": [
    { "id": "host", "type": "text", "label": "TV address", "validate": { "pattern": "host" } },
    { "id": "mac",  "type": "text", "label": "TV MAC address (to switch it on)", "required": false, "validate": { "pattern": "^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$" } }
  ],
  "discovery": [ { "method": "ssdp", "search": "urn:lge-com:service:webos-second-screen:1", "fill": { "host": "{address}", "name": "{header.DLNADeviceName.lge.com}" } } ],
  "setup": [ { "id": "guided", "label": "Find the TV", "steps": [
      { "type": "info", "text": "Switch the TV on and keep its remote at hand." },
      { "type": "discover" },
      { "type": "confirm_on_device", "action": "pair", "timeout_s": 60,
        "hint": "A prompt appears on the TV: accept it with the remote.",
        "hints": ["Can't see it? The TV may be on another input — press Home.", "Still nothing? Check the TV is on the same network as the hub."] },
      { "type": "test" } ] } ],
  "errors": { "not_confirmed": "The TV didn't get the OK. Accept the \"Universal Controller\" prompt with the remote, then try again." },
  "defaults": { "name": "TV", "room": "Living room" } }
```
The adapter's `pair` action returns `client_key` → stored as a secret; the
MAC (read from the TV after pairing if not given) enables Wake-on-LAN,
since a TV that's off has no network API.

## 🛡️ Firewall

Replies to our own discovery probes arrive as **unicast from the device**
to the hub's probe port. For SSDP (multicast out, unicast back) and
WS-Discovery, connection tracking doesn't recognise them as replies: the
default-deny firewall ([[Hardening]]) would drop them. The discovery
service sends from **fixed source ports**, and `hub-firewall.nft` allows
replies from the LAN to exactly those ports. mDNS already works (5353 is
open).

## ❓ Open questions for review

1. **Reference devices for the DoD:** M4 LED + WLED + LG TV (instead of
   the M4 relay and ESP32 IR, which depend on #40 themselves). The `m4-relay`
   template is written as a sketch for #41; the IR blaster's pairing is
   designed in #42.
2. **Secrets:** a separate `hubd`-only file now, OP-TEE in #50.
3. **`media` capability** shape: `volume`, `muted`, `input` for now (apps,
   channels, playback later)?
4. **Wizard runs in the backend** (shared by screen and phone) rather than
   each UI stepping through the template itself.
5. **Templates only from the image** for now (no uploading from the app);
   a user template folder can come later.

## 🗺️ Implementation plan (after review)

1. Template format + loader + checks (`templates.rs`), the three templates,
   unit tests.
2. Adapter interface; move the M4 LED onto it (no behaviour change).
3. Wizard sessions + protocol; secrets store.
4. Discovery service (mDNS, SSDP) + firewall rules.
5. WLED adapter, end to end on the touchscreen.
6. LG webOS adapter + `media` capability (screen: volume, mute, input).
7. Wizard screens (generic step components), the "+ Add device" flow.
8. Board test with the real WLED and TV, wiki, DoD.
