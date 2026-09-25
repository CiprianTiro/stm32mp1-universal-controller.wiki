# Device Templates: adding any kind of device

> **Design for
> [#40](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/40)
> — decided 2026-09-25, being implemented.** Parts marked *(later)* are in
> the format already but built in follow-up issues. This page becomes the
> "how to write a template" guide the DoD asks for.

How the hub learns a new kind of device without new screens: a **template**
(data) describes the device type and its setup; an **adapter** (code)
speaks its protocol; the **wizard** turns the template into setup screens,
on the touchscreen and in the phone app alike. Built against the setup
patterns P1–P6 of [[Device-Catalog]].

## 🔎 How the established hubs do it (and what we took)

| System | Device support | What we took |
|---|---|---|
| **Home Assistant** | Python per brand + `manifest.json`; server-side "config flows" drawn by the web UI | **backend-driven setup steps**; **discovery matchers declared as data**, one central discovery service; **passive DHCP** discovery (#73); **IP auto-update** on rediscovery; **re-auth** and **reconfigure** flows; tests against simulated devices |
| **Homey** | JS apps + JSON "driver compose" with **standard pair views** | setup steps as data built from standard step types |
| **openHAB** | Java bindings, XML thing types | the **"Found on your network" inbox** |
| **SmartThings Edge** | sandboxed Lua drivers on the hub | *not taken (yet)*: a sandbox is overkill while all adapters are ours; per-device tasks already isolate failures |
| **Matter** | standard device types + commissioning | *later, its own issue* |

Not taken either: running Home Assistant itself on the hub — Python,
hundreds of MB, one process for all integrations: wrong for this SoC and for
#37's least-privilege design.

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
  "defaults": { "name": "LED strip", "room": "" },

  // How it behaves on the network (the seven questions of Device-Catalog):
  "identity": "{txt.mac}",            // what stays the same when the IP changes (MAC, serial, UUID)
  "connection": "hub",                // who connects: "hub" | "device_mqtt" | "device_webhook" | "multicast" | "cloud"
  "power": "mains",                   // "mains" | "battery" (+ "report_interval_s": 300)
  "tls": "none",                      // "none" | "ca" (normal certificates) | "tofu" (self-signed: trust once, then pin)
  "wake": "none",                     // "none" | "wol" (Wake-on-LAN, for devices gone when off)
  "reauth": []                        // step ids to repeat when access is revoked/expired (see Re-pairing)
}
```

| Field | Why it exists |
|---|---|
| `identity` | **IP addresses change** (DHCP). The device is recognised by this value (filled from discovery or an adapter action) and found again at its new address — by mDNS name, or by a network scan for its MAC. |
| `connection` | Most devices are reached by the hub; some **connect to the hub** (MQTT, webhooks — needs the hub device services), **broadcast** their state, or live **in a vendor cloud**. |
| `power` | **Battery devices sleep**: they report every `report_interval_s` and are shown as "last seen 3 min ago", never as offline just for sleeping. |
| `tls` | Devices with a **self-signed certificate** (newer LG TVs, Hue, Android TV): `tofu` stores the certificate's fingerprint at setup, and a later different certificate is refused (as the phone app pins the hub's). |
| `wake` | **Gone when switched off** (a TV has no network API when off): `wol` sends a Wake-on-LAN packet to the stored MAC for "switch on". IR (#42) is the fallback. |
| `reauth` | **Access revoked or expired** (the TV's key deleted on the TV, a vendor token expired): the device shows as `unauthorized` with a "Pair again" button that runs only these steps. |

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
| `network_scan` | devices that **announce nothing**: hosts on the hub's subnet, recognised by the manufacturer part of their MAC (IEEE table) | `{"method": "network_scan", "manufacturers": ["Espressif"]}` |
| `port_probe` | hosts answering on a device's known port | `{"method": "port_probe", "port": 6668}` (Tuya) |
| `device_announce` | devices that **connect to the hub** themselves (MQTT, webhook) and show up as "new device waiting" | Tasmota, ESPHome over MQTT |
| `cloud_list` | the devices in a vendor account (after `vendor_login`) | Roborock, EZVIZ |

**Background discovery and the inbox:** the discovery service runs every
template's matchers **all the time, gently** (a pass every few minutes, and
on demand), and keeps a list of what it found. A device matching a template
and not added yet appears in **"Found on your network"** on the Devices
page: adding it is a tap — the template is known, the inputs pre-filled.
A device already added that shows up at a **new address** (same identity)
simply gets its address updated. Browsing categories stays as the way in
for anything not found.

The wizard's `discover` step runs every entry for a few seconds and shows
one pick-list, **devices already added marked as such**, plus "Not listed?
Enter it by hand" (the advanced variant). When nothing is found, it says
why that may be: *"Is the device on a guest or separate IoT network? The hub
can only find devices on its own network — enter the address by hand."*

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
| `provision_softap` | "Hold the button until the light blinks", then the hub joins the device's own hotspot, hands over the home WiFi (name + password, 2.4 GHz only) and waits for the device to appear on the home network | factory-fresh WiFi devices (Shelly, WLED/ESPHome, Tuya AP mode) | `ssid_pattern` (e.g. `"WLED-AP*"`), `action` |
| `provision_ble` | the same, over Bluetooth (the DK2's BLE) | Espressif BLE provisioning, vendor BLE setups | `service_uuid`, `action` |
| `smartconfig` | the WiFi password broadcast for the device to catch — **with a warning** (anyone nearby can decode it); only when a device offers nothing else | Tuya EZ mode, Espressif SmartConfig | `flavour` |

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

## 🔧 Reconfigure

Changing a device's settings without deleting it (a new address typed by
hand, a changed password): **"Reconfigure"** runs the template's `form`
fields again, pre-filled, then the `test` step. Same device, same id.

## 🔁 Re-pairing

A device whose access stops working (the adapter reports `unauthorized`) is
shown greyed out with **"Pair again"**. That runs a short wizard made only
of the template's `reauth` steps (e.g. the TV's `confirm_on_device`), using
the device's stored config — no new device, same id, name, room and cloud
shadow.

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

**The adapter toolkit** — shared building blocks, so an adapter is mostly
protocol logic: HTTP(S) client, WebSocket client, raw TCP/UDP, MQTT client,
Wake-on-LAN, TLS with trust-on-first-use, SOAP/XML later. #40 starts it
with what WLED and the TV need.

**Changes to the existing model:**
- `source` (today `virtual` / `m4_led`) becomes the adapter's id
  (`virtual`, `m4-led`, `wled`, `lg-webos`, …); existing registries are
  converted on load.
- A device gains `config` (the adapter's plain settings: host, …),
  `identity`, `online` (`true` / `false` / `"unauthorized"`) and, for
  battery devices, `last_seen`.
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
  "discovery": [ { "method": "mdns", "service": "_wled._tcp", "fill": { "host": "{address}", "name": "{name}", "mac": "{txt.mac}" } } ],
  "identity": "{mac}",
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
  "identity": "{mac}", "tls": "tofu", "wake": "wol", "reauth": ["pair"],
  "defaults": { "name": "TV", "room": "Living room" } }
```
The adapter's `pair` action returns `client_key` → stored as a secret; the
MAC (read from the TV after pairing if not given) is its **identity** and
enables **Wake-on-LAN**, since a TV that's off has no network API. Newer
TVs only accept the secure port (3001) with a **self-signed** certificate:
`tofu` pins it. Deleting the hub from the TV's device list revokes the key:
the TV shows as `unauthorized`, and **Pair again** repeats only `pair`.

## 🛡️ Firewall

Replies to our own discovery probes arrive as **unicast from the device**
to the hub's probe port. For SSDP (multicast out, unicast back) and
WS-Discovery, connection tracking doesn't recognise them as replies: the
default-deny firewall ([[Hardening]]) would drop them. The discovery
service sends from **fixed source ports**, and `hub-firewall.nft` allows
replies from the LAN to exactly those ports. mDNS already works (5353 is
open).

## ✅ Decisions (2026-09-25)

1. **Reference devices:** M4 LED + WLED + LG TV (the DoD's M4 relay and
   ESP32 IR depend on #40 themselves; their templates are proven in #41/#42).
2. **Secrets:** a separate `hubd`-only file now, OP-TEE in #50.
3. **`media` capability:** `volume`, `muted`, `input` (+ power as `switch`);
   apps, channels, playback later.
4. **The wizard runs in the backend**, drawn by any client.
5. **Templates only from the image** for now.
6. **SmartConfig:** supported as the last option, with a warning (#71).

## 🗺️ Implementation plan (after review)

1. Template format (all fields above, including the ones built later) +
   loader + checks (`templates.rs`), the three templates, unit tests.
2. Adapter interface; move the M4 LED onto it (no behaviour change).
3. Secrets store (+ redaction in logs).
3b. Wizard sessions + protocol: steps, validation, plain-language errors,
   re-pairing, reconfigure.
4. Discovery service (mDNS, SSDP) driven by the templates' matchers,
   running in the background; the inbox; IP auto-update by identity;
   firewall rules for discovery replies.
5. Adapter toolkit (HTTP, WebSocket, WoL, TLS trust-on-first-use); WLED
   adapter + a simulated WLED for tests; end to end on the touchscreen.
6. LG webOS adapter + a simulated TV; `media` capability (screen: volume,
   mute, input), Wake-on-LAN, re-pairing.
7. Touchscreen: the "Found on your network" inbox, "+ Add device",
   generic step screens, TV controls.
8. Board test with the real WLED and TV, wiki, DoD.

**Built later, on this format:** WiFi onboarding [#71](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/71)
(`provision_softap`, `provision_ble`, `smartconfig`), hub device services
[#72](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/72) (MQTT broker, webhooks, multicast, battery devices),
Discovery+ [#73](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/73) (`network_scan`, `port_probe`), vendor accounts
[#74](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/74) (`vendor_login`, OAuth, Tapo/Roborock/EZVIZ adapters). See [[Device-Catalog]]'s coverage table.
