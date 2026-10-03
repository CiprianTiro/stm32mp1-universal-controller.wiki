# Device Templates: adding any kind of device

> **Implemented in
> [#40](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/40)**
> (2026-09-28), verified on the DK2 with a real WLED (ESP32) and a real LG
> TV (OLED48A1, webOS 6). Parts marked *(later)* are in the format already
> but built in the follow-up issues named there.
>
> **Completed for P1 in
> [#75](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/75)**
> (2026-10-02): UDP broadcast and multicast discovery, `match`, the UDP/TCP
> toolkit, the WiZ adapter and the **generic HTTP adapter** (a device
> described by its template only). Verified with a real WiZ bulb and a real
> Shelly Plug S Gen3.
>
> **Writing a template?** See the section **✍️ How to write a template** near the end.

How the hub learns a new kind of device without new screens: a **template**
(data) describes the device type and its setup; an **adapter** (code)
speaks its protocol; the **wizard**, run by the hub, turns the template into
setup steps that the touchscreen and the phone app simply draw. Built
against the setup patterns P1–P6 of [[Device-Catalog]].

## 🔎 How the established hubs do it (and what we took)

| System | Device support | What we took |
|---|---|---|
| **Home Assistant** | Python per brand + `manifest.json`; server-side "config flows" drawn by the web UI | **backend-driven setup steps**; **discovery matchers declared as data**, one central discovery service; **IP auto-update** on rediscovery; **re-auth** and **reconfigure** flows; tests against simulated devices; its LG webOS message formats (aiowebostv) |
| **Homey** | JS apps + JSON "driver compose" with **standard pair views** | setup steps as data built from standard step types |
| **openHAB** | Java bindings, XML thing types | the **"Found on your network" inbox** |
| **SmartThings Edge** | sandboxed Lua drivers on the hub | *not taken (yet)*: a sandbox is overkill while all adapters are ours; per-device tasks already isolate failures |
| **Matter** | standard device types + commissioning | *later, its own issue* |

Not taken either: running Home Assistant itself on the hub. Python,
hundreds of MB, one process for all integrations: wrong for this SoC and
for #37's least-privilege design.

## 🧱 Three pieces

```
  template (JSON, data)            adapter (Rust, code)             device (instance)
  ─────────────────────            ────────────────────             ─────────────────
  "WLED light"                     "wled": speaks WLED's            "Kitchen strip"
  capabilities: switch,            HTTP/WebSocket API               id kitchen-strip
    dimmer, color          ──────▶ setup: probe, actions    ──────▶ template: wled
  discovery: mdns _wled._tcp       runtime: one task per            config: {host, mac}
  setup steps: discover → test     device (state, commands,         secrets: (none)
                                   online/offline)                  capabilities + online
```

| | What it is | Who writes it | Cost of a new one |
|---|---|---|---|
| **Template** | one JSON file per device *type* | anyone, no Rust | a file |
| **Adapter** | one Rust module per *protocol family* | developers | code + a simulator + tests |
| **Device** | one entry in the registry per *real device* | the wizard | – |

Another WLED controller or LG TV = nothing new at all. A new model of a
supported protocol with other capabilities = a new template. A new brand
with its own protocol = an adapter + a template.

**Adapters in this build:** `m4-led` (the board's LED, built in), `wled`,
`lg-webos`, `ir-blaster`, `wiz`, and `http`, the **generic HTTP adapter**,
which runs whatever a template's `http` block describes (see below). A
template naming an adapter the hub doesn't have is skipped at start, with
the reason in the log.

A simple device with an HTTP + JSON API therefore needs **no adapter at
all**: only a template. `shelly-plug-gen3.json` is the example.

## 📄 Template format (version 1)

In the repo: `linux_a7/backend_daemon/templates/*.json`. On the hub:
`/usr/share/universal-controller/templates/` (read-only, from the image).
Each file is loaded and **checked at start** (`templates.rs`): a broken
template is logged and skipped, never fatal, and the others still load.
The journal says `templates: N loaded` and why any were skipped.

```jsonc
{
  "$comment": "free text, the only extra field allowed",
  "format": 1,                        // the template FORMAT version (this page)
  "id": "wled",                       // unique, 1-40 of [a-z0-9-]; stored in every device it creates
  "version": 1,                       // this template's own version, from 1
  "name": "WLED light",               // shown in the wizard
  "category": "lighting",             // see Categories
  "description": "LED strips and lamps running WLED (ESP8266 / ESP32).",
  "adapter": "wled",                  // which adapter (code) runs it
  "adapter_config": {},               // fixed settings copied into every device's config, e.g. {"protocol": "miio"}
  "capabilities": ["switch", "dimmer", "color"],
  "builtin": false,                   // part of the hub itself (the board LED): no setup, can't be added/removed
  "inputs": [ /* the values setup collects, see Inputs */ ],
  "discovery": [ /* how to find it on the LAN, see Discovery */ ],
  "setup": [ /* one or more variants of steps, see Setup */ ],
  "errors": { /* own sentences per error kind, optional */ },
  "defaults": { "name": "LED strip", "room": "" },

  // How it behaves on the network (the seven questions of Device-Catalog):
  "identity": "{mac}",                // what stays the same when the IP changes, filled from collected values
  "connection": "hub",                // "hub" | "device_mqtt" | "device_webhook" | "multicast" | "cloud"
  "power": "mains",                   // "mains" | "battery" (+ "report_interval_s": 300)
  "tls": "none",                      // "none" | "ca" | "tofu" (self-signed: trust once, then pin)
  "wake": "none",                     // "none" | "wol" (Wake-on-LAN, for devices gone when off)
  "reauth": [],                       // adapter actions to repeat when access is revoked (see Pair again)

  "http": { /* adapter "http" only: the device's API, see The generic HTTP adapter */ }
}
```

Every field name is checked: a typo (`"discovry"`) is refused with a
message, not silently ignored.

| Field | Why it exists |
|---|---|
| `identity` | **IP addresses change** (DHCP). The device is recognised by this value, and discovery updates its address when it shows up elsewhere. It also stops the same device being added twice. Placeholders are filled from the values setup collected (inputs, discovery `fill`, what the test step learned). Empty = no identity: the device is only known by its address. |
| `connection` | Most devices are reached by the hub. Some **connect to the hub** (MQTT, webhooks: *later*, #72), **broadcast** their state, or live **in a vendor cloud** (*later*, #74). |
| `power` | **Battery devices sleep**: shown as "last seen 3 min ago", never as offline just for sleeping (*later*, #72). |
| `tls` | A **self-signed certificate** (newer LG TVs, Hue, Android TV): `tofu` = the adapter keeps the certificate's fingerprint from setup and refuses a different one later. The LG adapter implements it. |
| `wake` | **Gone when switched off** (a TV's network sleeps in standby): `wol` = the adapter wakes it with a Wake-on-LAN packet to its MAC. |
| `reauth` | **Access revoked** (the hub removed from the TV's list, a factory reset): the device shows "Needs pairing again", and **Pair again** runs only the steps with these actions. |

**Categories** (the Add page groups by them): `lighting`, `plugs`, `media`,
`climate`, `covers`, `cameras`, `vacuums`, `sensors`, `locks`, `energy`,
`other`.

**Capabilities** a template may list: those of [[Device-Model]] (`switch`,
`dimmer`, `color`, `sensor`, `media`). New ones come with their device
categories.

### Inputs

Everything setup collects, declared once and used by steps by `id`. Each
value ends up in the device's **config** (plain) or its **secrets** (type
`secret`: never shown again, never logged; see Secrets).

| Field | Meaning |
|---|---|
| `id` | the name the adapter sees, e.g. `host`; 1-40 of `[a-z0-9_]` |
| `type` | `text`, `number`, `secret`, `choice`, `toggle` |
| `label`, `hint` | what the form shows |
| `required` | default `true` |
| `validate` | rules, below |
| `choices` | for `choice` only: `[{"value": "miio", "label": "Xiaomi app"}, ...]` |
| `default` | pre-filled value |

**Validation**, done by the hub (so the touchscreen and the phone app get
exactly the same checks), with a sentence naming the field:

| Rule | Meaning |
|---|---|
| `"pattern": "host"` | an IPv4 address or a host name, optionally `:port` (`192.168.1.50`, `wled.local`). `192.168.1.300` is refused, not taken for a name. |
| `"pattern": "ipv4"` | an IPv4 address |
| `"pattern": "email"` | an e-mail address |
| `"pattern": "digits"` / `"hex"` | only 0-9 / 0-9 A-F |
| `"pattern": "mac"` | a MAC in any usual form; **stored normalised** as `aa:bb:cc:dd:ee:ff` |
| `min_length`, `max_length` | characters (at most 256 anyway) |
| `min`, `max` | for `number` |

Named patterns instead of regular expressions: every template gets the same
tested rule for "an address", and the hub needs no regex engine.

### Discovery

How to find devices of this type on the LAN and pre-fill their inputs. Each
entry's `fill` maps an input (or an extra value like `mac`, `uuid`) to what
was found: `{address}`, `{port}`, `{name}`, `{uuid}`, `{txt.<key>}` (mDNS
TXT records), `{header.<Name>}` (SSDP headers and text UDP packets,
case-insensitive), `{json.<path>}` (a JSON UDP answer, e.g.
`{json.result.mac}`; list items by index, `{json.list.0}`).

| `method` | Finds | Status |
|---|---|---|
| `mdns` | devices announcing a service: `{"method": "mdns", "service": "_wled._tcp", "fill": {"host": "{address}", "mac": "{txt.mac}"}}` | ✅ |
| `ssdp` | UPnP devices: `{"method": "ssdp", "search": "urn:lge-com:service:webos-second-screen:1", "fill": {"host": "{address}", "uuid": "{uuid}"}}` | ✅ |
| `udp_broadcast` | devices answering a UDP probe (WiZ, LIFX, old Kasa): `{"method": "udp_broadcast", "port": 38899, "probe": "{\"method\":\"getPilot\",\"params\":{}}", "fill": {"host": "{address}", "mac": "{json.result.mac}"}}` | ✅ #75 |
| `udp_multicast` | devices announcing themselves to a multicast group, the hub only listens (Yeelight: `"group": "239.255.255.250", "port": 1982`) | ✅ #75 (no template uses it yet) |
| `ws_discovery` | ONVIF cameras | *later*, with the camera template (#43) |
| `network_scan` | devices that **announce nothing**, by the maker in their MAC address: `{"method": "network_scan", "manufacturers": ["TP-Link"], "fill": {"host": "{address}", "mac": "{mac}"}}`; values `{address}`, `{mac}` (`aa:bb:..`), `{mac_hex}` (`aabb..`), `{manufacturer}`, `{interface}` | ✅ [#73](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/73) (no template uses it alone yet) |
| `port_probe` | of the scanned hosts (optionally only some `manufacturers`), those answering on TCP `port`; with `get`, that page's JSON reply as `{json.<path>}`: `{"method": "port_probe", "port": 80, "manufacturers": ["Espressif"], "get": "/json/info", "match": {"json.brand": "WLED"}, "fill": {"host": "{address}", "name": "{json.name}", "mac": "{json.mac}"}}` | ✅ [#73](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/73): WLED, Shelly plug, LG TV |
| `device_announce` | a device knocking on the hub's MQTT broker without a login: `{"method": "device_announce", "match": {"client_kind": "DVES"}, "fill": {"name": "{client_id}"}}`; values `{address}`, `{client_id}`, `{client_kind}` (the client ID up to its first `_` or `-`) | ✅ #72 ([[Hub-Device-Services]]) |
| `cloud_list` | the devices in a vendor account | *later*, [#74](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/74) |

**`match`** (on every method but `ws_discovery` and `cloud_list`): values a
sighting must have to be **this** template's device, compared as text.
Every Shelly answers the mDNS service `_shelly._tcp`; the plug template
only takes the plugs:

```jsonc
{ "method": "mdns", "service": "_shelly._tcp",
  "match": { "txt.app": "PlugSG3" },
  "fill":  { "host": "{address}", "shelly_id": "{name}" } }
```

**The discovery service** (`discovery.rs`) runs every template's matchers
in the background: mDNS browses and multicast groups are listened to all
the time; SSDP searches and UDP broadcast probes go out every 5
minutes, and at once when a screen asks (`discover_now`: opening the Add
page, "Search again"). What it finds, minus devices already added, is the
**"Found on your network" inbox**: a banner on the Devices page and the
top of the Add page, one tap to add. Entries not seen for 15 minutes are
dropped; so every search round (5 min) and "Search again" browse mDNS
**again** (#95): a device announces itself once, and a single browse at
start lost it from the list 15 min later. An added device seen at a **new address** (same identity) gets
its address updated and its adapter restarted: no "device lost" after a
router restart.

**UDP broadcast** goes to the broadcast address of **every** network the
hub is on (`192.168.1.255` for `192.168.1.x/24`, the hotspot's too), not
`255.255.255.255`, which leaves through one interface only. An answer
belongs to the probe sent to the port it comes **from** (a WiZ bulb
answers from 38899).

**Firewall:** SSDP and UDP broadcast answers come back as unicast **from the
device's address**, not the one asked (a multicast group, a broadcast
address), so connection tracking doesn't recognise them as replies. The
hub always sends SSDP searches from **UDP 50190** (`discovery::SSDP_PORT`)
and UDP probes from **UDP 50191** (`discovery::UDP_PORT`), both opened in
`hub-firewall.nft`; keep them equal. mDNS uses 5353, open already. A
template with `udp_multicast` needs its port opened there too.

#### Network scan and port probe (#73)

For devices that **announce nothing** (a camera, a plug with its vendor's
firmware, a WLED with mDNS switched off). `netscan.rs`, in two steps:

1. **Who is there.** Every device on the hub's network must answer ARP
   ("who has 192.168.1.50?"), or nothing could reach it. The kernel asks
   that by itself whenever we send a packet to an address it doesn't know
   yet, and keeps the answers in its neighbour table, which any program
   can read (`/proc/net/arp`). So the hub sends one 1-byte UDP packet to
   port 9 ("discard") of every address of its subnet, waits 3 s, reads
   the table. **No raw socket, no ping, no root**: `backend_daemon` needs
   no new permission ([[Hardening]]). A second pass goes to the addresses
   that didn't answer: an ESP32 in WiFi power save slept through all
   three ARP questions of the first one on the home LAN.
2. **Who made it.** The first 3 bytes of a MAC are the maker's OUI.
   `oui.rs` looks them up in `oui_table.rs`, a trimmed copy of the IEEE
   list (36 smart-home vendors, ~3100 blocks, ~25 KB), **generated** by
   `tools/gen_oui.py` -- run it again per release (its header says how).
   It's the maker of the **network chip**: a Tuya plug, a Sonoff and a
   WLED all say "Espressif". A random per-network MAC (phones) says
   `private address`.
3. **What is it** (`port_probe`): only the scanned hosts of the wanted
   makers get a TCP connect to the port, 8 at a time, 1.5 s timeout; with
   `get`, a GET of that page, whose JSON reply `match` checks.

**Gentle on the network** -- a hub must never look like an attacker's
port scanner: only the hub's own subnet (a /22 at most, else its own
/24; never the setup hotspot `uap0`), one packet every 10 ms (a /24 takes
~11 s with both passes), **only when asked** (`discover_now`: the
wizard's search, "Search again" -- never on the 5-minute timer), at most
once a minute whoever asks.

**One device, found two ways** (the TV by SSDP with its UUID and by its
port 3000) is **one** inbox entry: the one with an identity wins, and a
device's own announcement (its mDNS name "WLED-dk2wled") wins over a
probe's ("WLED").

**Re-find by MAC.** Every 5 minutes the hub reads the neighbour table (no
packet sent): an **online** device's MAC is kept in its config as `mac`
(once); an **offline** device whose MAC (config `mac`, or an identity
that is a MAC) is at another address gets that address and its adapter
restarted. Not in the table: the network is swept, at most every 30
minutes (a device that is simply switched off would otherwise make the
hub sweep forever). **Guard:** some WiFi repeaters answer ARP for
everyone behind them with their own MAC; a MAC at more than one address,
or at an address another added device has, is never learned or followed.
Verified on the DK2: a WLED given a new address by a router reservation
was followed within 20 s of the next check:
`discovery: led-strip (MAC b8:d6:1a:6b:33:ac) moved from 192.168.1.144 to 192.168.1.150, following it`.

**Who is on the network:** `network_hosts` over the WebSocket
(`python3 tools/hub_ws.py <board> hosts`) lists the neighbour table with
makers, no packet sent -- for a person looking for a device by hand.

**On the dev PC:** `cargo test live_scan -- --ignored --nocapture` sweeps
the PC's own networks and prints who answered.

**On the dev PC:** `cargo test live_discovery -- --ignored --nocapture`
runs mDNS (WLED, Shelly), SSDP (LG) and the WiZ probe against the real LAN
and prints what answered. A PC firewall like `ufw` may drop the UDP
answers for the reason above; the board is the real test.

### Setup

One or more **variants**: the same device, several ways in ("Find it
automatically" / "Enter the address"). Each is a list of **steps**. After
the last step the wizard always asks for **name and room**; templates don't
repeat that.

```jsonc
"setup": [
  { "id": "guided",   "label": "Find it automatically", "steps": [ ... ] },
  { "id": "advanced", "label": "Enter the address",     "steps": [ ... ] }
]
```

**Step types:**

| `type` | The screen shows | For | Fields | Status |
|---|---|---|---|---|
| `info` | text and "Next" | preparation ("switch the TV on") | `text`, `image` | ✅ |
| `discover` | found devices of this type to tap, "Search again", and the template's other variants ("Enter the address") | P1–P4 | – | ✅ |
| `form` | fields, typed on the on-screen keyboard | P2 (passwords), advanced variants | `fields: [input ids]` | ✅ |
| `choice` | one choice; the answer picks which steps follow | several protocols per category | `field`, `then: {value: [steps]}` | ✅ |
| `confirm_on_device` | a hint, hints that change every 8 s, and a countdown, while the adapter's action waits for the person to confirm on the device | **P3** (TV prompt, Hue button) | `action`, `hint`, `hints`, `timeout_s` (5-600, default 60) | ✅ |
| `code_from_device` | a field for a code the device shows, then the adapter's action | P3 (Sony / Android TV PIN) | `action`, `field` | ✅ |
| `test` | "Testing the connection…", then on, or a plain-language error with "Try again" | all | – (the adapter's `probe`) | ✅ |
| `vendor_login` | account login, one-time code, the account's devices | P4/P5 | `action`, `otp_action`, `list_action` | *later*, #74 |
| `provision_ble` | a hint and a countdown while the adapter's action sets the device's WiFi over Bluetooth (the IR blaster's also pairs it). Inputs named `wifi_*` are forgotten right after the step, and "Change settings" leaves out the fields of a way in that has this step | onboarding | `service_uuid`, `action`, `hint` | ✅ #42 ([[IR-Blaster]]) |
| `provision_softap`, `smartconfig` | putting a factory-fresh device on the home WiFi | onboarding | see #71 | *later*, #71 |

Templates using a *later* step type load fine but aren't offered in the
wizard yet.

An adapter **action** gets the values collected so far, may take long (a
`confirm_on_device` action waits for the person), and returns new values,
plain or secret: the LG TV's `pair` returns its `client_key` (secret), the
certificate fingerprint and the MAC.

The **test** step asks the adapter's `probe`: is the device there, is it
the kind the template says, what does it tell about itself (a MAC for the
identity, its own name, a summary like "WLED 16.0.1" or "LG OLED48A13LA").
It also refuses a device that is **already added** ("already added, as
Kitchen strip"), by identity, or by address without one.

The **name** suggested at the end: the device's own name, else the name it
was found under, else the template's `defaults.name`. Machine-made network
names (`wled-6b33ac`) are skipped.

### Errors in plain language

Adapters fail with an **error kind**; the wizard shows a sentence and, below
it, the technical detail. Built-in sentences, overridable per template:

| Kind | Default text |
|---|---|
| `unreachable` | "The hub can't reach the device. Is it on and on the same network?" |
| `refused` | "The device refused the login. Check the password." |
| `timeout` | "No answer in time. Try again." |
| `not_confirmed` | "The device wasn't confirmed. Accept the prompt on it and try again." (also when `timeout_s` runs out) |
| `unsupported` | "This device (or its firmware) isn't supported by this device type." |
| `vendor` | "The vendor's service said: {message}" |

```jsonc
"errors": { "not_confirmed": "The TV didn't get the OK. Accept the \"Universal Controller\" prompt with the remote, then try again." }
```

A refused *field* (a mistyped address) opens the keyboard on that field.

## 🌐 The generic HTTP adapter (`"adapter": "http"`)

Many simple devices have a local HTTP API with JSON answers: Shelly,
Tasmota, DIY ESP firmware. Instead of a Rust adapter each, the template
describes the API in an `http` block and `adapters/http_generic.rs` carries
it out. It **polls** (every `poll_s`); devices that push changes or speak
anything more complex keep adapters of their own (WLED, the LG TV).

```jsonc
"http": {
  "poll_s": 10,                                   // read the state this often, 2-3600 (default 10)
  "state": [                                      // GET each one; take the values at these JSON paths
    { "path": "/rpc/Switch.GetStatus?id=0",
      "read": {
        "switch.on": "output",
        "energy.power_w": "apower",
        "energy.energy_kwh": { "path": "aenergy.total", "scale": 0.001 },
        "sensor.temperature": { "path": "temperature.tC", "unit": "°C" }
      } }
  ],
  "commands": {                                   // one request per settable capability
    "switch": { "path": "/rpc/Switch.Set?id=0&on={on}" }
  },
  "probe": {                                      // the test step (optional)
    "path": "/shelly",
    "require": { "auth_en": "false" },            // must hold, or "not this device"
    "values":  { "shelly_id": "id", "mac": "mac" },// learned from the answer (identity)
    "name":    "name",                            // the device's own name
    "summary": "Shelly {model}, firmware {ver}"   // the "OK" line; {…} are paths
  }
}
```

| Part | Rules |
|---|---|
| JSON paths | dot-separated keys and list indexes: `aenergy.total`, `lights.0.ison` |
| `read` targets | `switch.on`, `dimmer.level` (0-100), `color.hex` (`"FF8800"` or `"#FF8800"`), `sensor.<reading>` (any name, with `unit` and `scale`), `energy.power_w` / `energy_kwh` / `voltage_v` / `current_a` (#77; `scale` for other units: Wh → kWh is `0.001`). Lenient: an "on" may be `true`, `1`, `"ON"`; a number may be text. |
| `commands` | `method` (`GET` default, `POST`, `PUT`), `path`, optional JSON `body`. Placeholders: switch `{on}`, dimmer `{level}`, color `{hex}` `{r}` `{g}` `{b}` (a white temperature arrives as its RGB), plus any of the device's settings (`{host}`, an input). |
| `bool` | how `{on}` is written: `["OFF", "ON"]` for Tasmota (default `false` / `true`) |
| body values | a string that is exactly one placeholder (`"{level}"`) becomes the value itself, a number or true/false; other strings get text substituted |
| path values | %-encoded, so a setting with a space or `&` can't break the URL |
| confirmation | after a command, the state is read again: what the device then says is the reply. The command's own answer may be anything (JSON, "OK", nothing). |
| `probe` | without one, reading the state is the test |

**Checked at load**, like everything else: an `http` block only with
adapter `http` (and required by it); every capability read by some request
and every settable one with a command; no capability the adapter can't run
(`media`, `remote`); placeholders that nobody fills (`{level}` in a switch
command) refused; paths starting with `/`; unknown fields refused.

Example of a POST API (from the adapter's tests):

```jsonc
"commands": {
  "switch": { "method": "POST", "path": "/api/set", "body": { "power": "{on}" }, "bool": ["OFF", "ON"] },
  "dimmer": { "method": "POST", "path": "/api/set", "body": { "light": { "bri": "{level}" } } },
  "color":  { "method": "POST", "path": "/api/set", "body": { "light": { "rgb": [ "{r}", "{g}", "{b}" ] } } }
}
```

Not yet: devices with a password (HTTP digest/basic auth), push updates,
actions. They come when a device needs them.

## 📨 The generic MQTT adapter (`"adapter": "mqtt"`, #72)

For devices that talk to the hub's own MQTT broker ([[Hub-Device-Services]]):

```jsonc
"mqtt": {
  "user": "tasmota-{topic}",                       // the device's login name (lower-cased, made safe)
  "acl": [                                          // the ONLY topics its login may use
    { "access": "write", "topic": "tele/{topic}/#" },
    { "access": "write", "topic": "stat/{topic}/#" },
    { "access": "read",  "topic": "cmnd/{topic}/#" }
  ],
  "online": { "topic": "tele/{topic}/LWT", "online": "Online", "offline": "Offline" },
  "state": [                                        // "$" = the whole payload; else a JSON path into it
    { "topic": "stat/{topic}/POWER",  "read": { "switch.on": "$" } },
    { "topic": "tele/{topic}/STATE",  "read": { "switch.on": "POWER" } }
  ],
  "commands": {
    "switch": { "topic": "cmnd/{topic}/POWER", "payload": "{on}", "bool": ["OFF", "ON"] }
  },
  "refresh": { "topic": "cmnd/{topic}/STATE", "payload": "" }   // sent at start: "tell me your state"
}
```

- **Reads and command placeholders** are the http block's: `scale` also
  works for `dimmer.level` (WLED's 0-255 brightness:
  `"scale": 0.392157`).
- **`{level255}`:** the dimmer's level as 0-255, for devices counting that
  way.
- **Checked at load:** topics must be valid MQTT topics once filled, and
  placeholders must be settings or the command's own values.
- **Setup:** a `form` for the topic, a `confirm_on_device` with action
  `mqtt_login` (it makes the login), an `info` showing `{mqtt_host}`,
  `{mqtt_port}`, `{mqtt_user}`, `{secret.mqtt_password}`, `{topic}`, then
  `test` (it waits until the device connects).
- **Battery devices:** `"power": "battery"` and `"report_interval_s"`
  make the adapter treat "goodbye" as asleep, and offline only after 3
  missed reports.
- **Templates:** `tasmota-switch`, `tasmota-sensor-battery`, `wled-mqtt`.

**Info texts** may show values collected so far as `{name}`, and
`{secret.name}` for a secret the hub just made (shown once, e.g. a
device's MQTT password).

## 🔧 Change settings and 🔁 Pair again

Both work on an **existing** device: same id, name, room and cloud shadow
afterwards. From the device's details page (tap its name on the Devices
page), or `tools/hub_ws.py <hub> reconfigure <id>` / `pair-again <id>`.

- **Change settings** shows every field of the template's forms, filled in
  with the current values (secret fields empty: left empty = keep), then
  the `test` step. It saves only if the test passes, and refuses a
  **different** device at the new address ("That's another device, not
  Strip. To use it, add it as a new device.").
- **Pair again** runs only the steps whose action is in `reauth` (the TV's
  prompt), then the test. A device shown "Needs pairing again" has the
  button right on its card.

Both end with a "save" step; the new config and secrets are stored and the
adapter restarts with them.

## 🔒 Secrets

Inputs of type `secret` and secrets an adapter returns (the TV's
`client_key`) are stored **apart from the registry**:
`/usr/local/etc/universal-controller/secrets/secrets.json`, owned by `hubd`,
the folder mode 700, written with `store.rs` (checksum, previous copy).
They're **never logged** (`Secret` prints as `***`), **never sent to any
client** (the API is write-only for them; fields never come back filled),
and never in the device JSON or the cloud shadow. Removing a device deletes
its secrets. #50 moves this one file into OP-TEE secure storage.

## ⚙️ Adapter interface (backend_daemon)

```rust
/// One protocol family: "m4-led", "wled", "lg-webos", ... (adapters/mod.rs)
pub trait Adapter: Send + Sync {
    fn id(&self) -> &'static str;
    /// Devices that are part of the hub itself (the LED), created at start.
    fn builtin_devices(&self) -> Vec<Device> { vec![] }
    /// Run time: start this device's own task.
    fn start(&self, device: &Device, hub: Hub) -> DeviceHandle;
    /// Setup's test step: reachable? the right kind? what it says about itself.
    fn probe<'a>(&'a self, values: &'a SetupValues) -> BoxFuture<'a, Result<Probe, SetupError>>;
    /// A named setup action ("pair"): new values, plain or secret.
    fn action<'a>(&'a self, name: &'a str, values: &'a SetupValues) -> BoxFuture<'a, Result<SetupValues, SetupError>>;
}
```

(`BoxFuture`: an async answer through a trait object; `async fn` in a trait
can't be called through `dyn Adapter`.)

**At run time every hardware device has its own task.** It keeps the
connection, reports every state change, carries out commands and reports
**reachability**. Through `Hub` it may:

| `Hub::` | For |
|---|---|
| `report(id, capability, value)` | the device's real state (what it confirmed) |
| `set_online(id, Health)` | `online` / `offline` / `unauthorized` (only changes are passed on) |
| `secrets(id)`, `store_secrets(id, …)` | its own secrets (the TV renews its key) |
| `store_config(id, key, value)` | a setting it learned by itself (the TV's MAC), without a restart |

Rules every adapter follows (each one learned on the real devices):

- **Report the state before `online`**, so a screen never shows "online"
  with the values from before an outage.
- **A command's reply comes after the device confirmed.** `control.rs`
  reads the device back and answers the client with it.
- **Reconnect with backoff**; a dead device never blocks another (its task
  is its own). A removed device's task ends (its command channel closes);
  a changed config restarts it.
- **Keep-alive counts every frame**, pongs included: a quiet but healthy
  device must not look dead.

**The toolkit** (`adapters/net.rs`), so an adapter is mostly protocol
logic: `http_json` (HTTP/1.1 with JSON, 5 s timeout, 256 KB limit),
`ws_connect` / `ws_open` (WebSocket, plain or TLS with a pinned
certificate; `ws_open_sized` for devices that send big messages by design,
up to 16 MB), `wake_on_lan`, `mac_from_arp` (a device's MAC from the
kernel's ARP table). Every error has a kind (unreachable, timeout, …) for
the wizard. `adapters/channels.rs`: the channel search and paging every
TV adapter shares.

Added in #75:

| Helper | For |
|---|---|
| `http_request` | the same as `http_json`, any reply (a command answered with "OK" or XML) |
| `udp_request(host, port, payload, tries, accept)` | one UDP request/answer. The socket is **connected** to the device, so only its datagrams arrive (and the firewall sees a reply). Sent up to `tries` times, 1 s each: UDP loses packets. `accept` skips answers to something else (a late answer to an earlier try). Only for requests that are safe to repeat. |
| `TcpClient` | a TCP connection exchanging whole messages: `Framing::Lines("\r\n")` (Yeelight) or `Framing::Length32` (4-byte length + data: old Kasa). `send`, `receive(wait)` (`None` = nothing in time), `request(msg, accept)`. Every step has a timeout; a message over 256 KB is refused. No adapter uses it yet. |

**Actions** (#44): besides commands (set a state), a task receives
`DeviceCmd::Action` (press a button, list the channels…), already checked
by `device::check_action`; it answers with the action's result.
`DeviceCmd::refuse` answers either kind with an error (a device that's
off). The action list and its rules are on [[Device-Model]].

**Online status:** a hardware device's `online` field (`"online"`,
`"offline"`, `"unauthorized"`; absent while not known, and for virtual
devices). It describes this run of the hub only: never saved to the flash
(so a flapping device costs no writes), but sent to screens and the cloud
shadow. Screens dim a device that isn't online and say why.

## 🧙 The wizard: backend-driven

The **hub runs the wizard** (`wizard.rs`): which step, what's collected,
validation, calling the adapter, creating the device. The touchscreen and
the phone app only **draw the current step** and send answers, so the logic
exists once and the phone app (#48) needs no per-device code. One session
per connection; a new start replaces it; forgotten after 10 minutes without
an answer. The messages are on [[Device-Model]].

**On the touchscreen:** Devices → **+** (or the "found" banner) → Add a
device (found devices first, then the types by category) → the steps →
test → name and room → back on the Devices page, the new card there. One
Slint page (`ui/wizard.slint`) draws every step type; `ui_layer/src/setup.rs`
keeps what's typed between two messages.

**From the terminal:** `tools/hub_ws.py <hub> found`, `templates`,
`add-device <template> [found=<address> | <variant>]`,
`reconfigure <id>`, `pair-again <id>`, `remove <id>`.

## 📝 The reference devices

All templates are in `linux_a7/backend_daemon/templates/`.

### Board LED (built in, `m4-led`)

`"builtin": true`, no inputs, discovery or setup. Created at start if
missing, can't be removed. #41's relays and LED strips will follow the
same pattern.

### WLED (P1: find it, test, done) — `wled.json`

Found by mDNS `_wled._tcp`; identity `{mac}` (from mDNS `txt.mac`, or from
the test step). The adapter reads `/json/state`, then keeps WLED's
WebSocket `/ws` open for live changes (made in the WLED app, by a button),
falling back to polling if WLED refuses it. Commands are `POST /json/state`
with `"v": true`, whose reply is the confirmation. Dimmer 0-100 % ↔ WLED
0-255; level 0 = off. Kelvin → RGB, remembered, reported back as kelvin.
Offline after 40 s without an answer to its pings.

Learned on the real ESP: WLED greets a new WebSocket client with its full
state. Read after a command, that greeting undid the command ("off"
reported as on), so it's taken while connecting, before any command runs.

### LG webOS TV (P3: accept on the TV) — `lg-webos-tv.json`

Found by SSDP; identity `{uuid}`. Pairing (`confirm_on_device`, action
`pair`): the hub connects to `wss://<tv>:3001` (`ws://:3000` only for old
TVs, only on first contact), accepts the self-signed certificate once and
keeps its fingerprint (`tls: tofu`), and registers. The TV asks "Allow?",
the person accepts with the remote, and the TV sends a key, stored as the
secret `client_key`. The TV's MAC is read from the TV, or from the ARP
table if the TV doesn't say.

At run time: power (`switch`), and `media`: volume, mute, input, the app
on screen and, while watching TV, the channel. Inputs are **Live TV** (the
TV's channels, which are the Live TV app, not one of its inputs) and its
HDMI/AV ports. And the **remote** (#44): buttons go over the TV's second
WebSocket (the "pointer input socket", its address from
`networkinput/getPointerInputSocket`, the same pinned certificate; opened
when needed, again after 30 s idle), text through the TV's `ime` service,
apps through `listLaunchPoints` / `launcher`, channels through
`getChannelList` / `openChannel` (the hub keeps the list for search and
paging) and `getCurrentChannel` (followed while Live TV is on). "On" = Wake-on-LAN, re-sent every second
until the TV answers (≤ 30 s); the reply comes once the TV reports it's
really on (after waking it first says standby). "Off" = `system/turnOff`,
then the hub lets go and waits 10 s. While off, the TV is shown off but
online, since the hub can wake it. If the TV no longer accepts the key or
shows another certificate, it's **unauthorized** and the hub stops
connecting (each attempt would pop up a prompt) until **Pair again**.

Learned on the real TV: pongs weren't counted as life (a drop every 60 s);
"on" right after "off" hit the shutting-down TV; the reply to "on" came
while the TV still said standby; `connectionmanager/getinfo` gave no MAC;
channels weren't an input. All fixed, each with a test.

Learned in #44:
- **The TV grants only the permissions asked for at pairing** ("401
  insufficient permissions" otherwise). #40 asked for a trimmed list; the
  hub now asks for Home Assistant's full list, and a refused request says
  "pair it again". A TV paired with an older list needs **Pair again**
  once.
- **The channel list is one message**: 365 KB for ~400 channels. Over the
  WebSocket's size limit the whole connection drops, so the TV's main
  connection allows 16 MB.
- **Following the channel** must restart on every new connection, and be
  asked for again while Live TV starts up: right after waking, the TV
  refuses it (every 5 s, up to a minute).

### WiZ light (P1 over UDP) — `wiz.json`

Found by **UDP broadcast** (`getPilot` to port 38899; `match`
`json.method = getPilot`); identity `{mac}`. The `wiz` adapter speaks WiZ's
JSON over UDP: `getPilot` every 5 s (UDP has no connection, and no push
without a registration) and after every command as its confirmation,
`setPilot` for commands, `getSystemConfig` for the test step ("WiZ
ESP25_SHRGB_01, firmware 1.33.0"). Dimmer: WiZ takes 10-100 %, so 1-9 is
sent as 10; 0 = off. Colour: `r`/`g`/`b`, or a real white from the bulb's
white LEDs (`temp`, 2200-6500 K). While a scene plays (set in the WiZ app)
the colour isn't reported.

Needs: the bulb on the WiFi (WiZ app, once) and **"Allow local
communication"** on in the WiZ app's settings (the template's `timeout`
sentence says so). Each request is tried 3 times.

### Shelly Plug S Gen3 (P1, template only) — `shelly-plug-gen3.json`

Run by the **generic HTTP adapter**: no Rust of its own. Found by mDNS
`_shelly._tcp` with `match` `txt.app = PlugSG3`; identity `{shelly_id}`:
the mDNS name (`shellyplugsg3-d885ac1fb048`) is the same id the test step
reads from `/shelly`, so IP auto-update works. State from
`/rpc/Switch.GetStatus?id=0` every 10 s: `switch`, `energy` (power,
voltage, current, energy in kWh; since #77, template version 2 -- before,
these were `sensor` readings) and a `sensor` with the plug's temperature. Command:
`/rpc/Switch.Set?id=0&on={on}`. The test step refuses a plug with a
password set (`auth_en`), with a sentence saying how to remove it.

Learned on the real plug (firmware 1.7.3): it has **Matter** on as well
(`"matter": true`), which changes nothing for its local API; the box says
"Matter", the model is still S3PL-00112EU (`app` PlugSG3).

## ✍️ How to write a template

For a device whose **protocol the hub already speaks** (an adapter
exists). A new protocol needs an adapter first (next section).

1. **Pick the adapter** that speaks the device's protocol (`wled`,
   `lg-webos`, `wiz`). Its module comment in `adapters/` says which inputs
   it reads (`host`, …), which actions it offers (`pair`) and which
   capabilities it can report. A device with a plain **HTTP + JSON** API
   needs no adapter: use `http` and describe the API in an `http` block
   (see The generic HTTP adapter; copy `shelly-plug-gen3.json`).
2. **Copy the closest template** from `linux_a7/backend_daemon/templates/`
   to `<your-id>.json`. Give it a new `id` (1-40 of `a-z 0-9 -`), `version: 1`,
   a `name` and `description` people understand, and its `category`.
3. **Capabilities:** only what the device really has. The adapter reports
   just these (a white-only WLED strip: leave out `color`).
4. **Inputs:** what setup needs to collect. Use `"pattern": "host"` for
   addresses, `type: "secret"` for passwords (they go to the secrets file).
   Mark optional ones `"required": false`.
5. **Discovery:** if the device announces itself, a matcher that `fill`s the
   inputs (`"host": "{address}"`) and the identity's value (`"mac":
   "{txt.mac}"`), and a `match` if other devices answer the same way. Find
   what it announces with `avahi-browse -art`, or add it to
   `discovery::tests::live_discovery` and run that.
6. **Identity:** a value that survives an IP change: `{mac}`, `{uuid}`, a
   serial. Without one, the device is only known by its address.
7. **Setup:** a `guided` variant (`discover` → … → `test`) when there's
   discovery, and an `advanced` one (`form` → … → `test`) so it can always be
   entered by hand. Add `info` for preparation, `confirm_on_device` /
   `code_from_device` if the adapter pairs, `choice` for several protocols.
   Always end with `test`.
8. **Errors:** your own sentence for the kinds your device makes likely
   (`not_confirmed` for a prompt).
9. **Check it:** `cd linux_a7/backend_daemon && cargo test templates` loads
   every template in the repo with the same checks as the hub. A mistake
   comes back as a sentence, e.g. `variant "advanced": a step uses input
   "hots", which isn't declared`.
10. **Try it:** `make deploy-backend` copies the templates to the board.
    `journalctl -u backend-daemon | grep templates` shows it loaded (or why
    not). Then add a device with it, on the touchscreen or with
    `tools/hub_ws.py <hub> add-device <your-id>`.

Templates only come from the image for now (no uploading at run time).

### A new protocol: writing an adapter

1. `adapters/<name>.rs` implementing `Adapter` (see above); `adapters/mod.rs`
   `pub mod`; register it in `main.rs`'s `Registry::new(vec![...])`.
2. Use the toolkit (`net.rs`); keep the protocol mapping (device JSON ↔
   capabilities) in pure functions with unit tests.
3. **A simulator** (`adapters/<name>_sim.rs`, `#[cfg(test)]`): a small fake
   device on 127.0.0.1 that behaves like the real one (`wled_sim.rs`,
   `lg_sim.rs`). Test the whole adapter against it: connect, commands,
   changes pushed from outside, going offline, setup.
4. An `#[ignore]`d **live test** against the real device
   (`WLED_HOST=… cargo test wled::tests::live -- --ignored`).
5. **Add every new `.rs` file to `backend-daemon.bb`'s `SRC_URI`**: the
   recipe lists the sources one by one, and the board build fails without
   it (test-only simulators aren't needed there).
6. A template for it (above).

## ✅ Decisions (2026-09-25, and during the build)

1. **Reference devices:** board LED + WLED + LG TV. The DoD's M4 relay and
   ESP32 IR depend on #40 themselves; their templates come with #41/#42.
2. **Secrets:** a separate `hubd`-only file now, OP-TEE in #50.
3. **`media` capability:** `volume`, `muted`, `input` (+ the device's
   `inputs`); power stays `switch`. Apps, channels, remote buttons: #44.
4. **The wizard runs in the backend**, drawn by any client.
5. **Templates only from the image** for now.
6. **SmartConfig:** supported as the last option, with a warning (#71).
7. **`online` as three strings** (`online` / `offline` / `unauthorized`)
   rather than `true` / `false` / a string: one type is simpler for the
   Slint and Flutter clients.
8. **P1 completed in #75:** UDP discovery, UDP/TCP toolkit, and a generic
   HTTP adapter (commands described in the template, no Rust) for simple
   devices. The template-only device is a **Shelly Plug S Gen3** (owned)
   rather than the Gen1 / Tasmota first planned; WiZ polls instead of
   registering for pushes (one more open port, renewed every few seconds).
9. **Actions are generic (#44):** one `device_action` request for every
   one-off thing a device can do (a remote's button, a list), checked in
   one place, so the IR blaster (#42), vacuums (#45) and blinds (#77) reuse
   it rather than each getting its own requests.
10. **Long lists stay on the hub (#44):** a TV's channels are searched and
    paged by the hub; clients get pages, never the whole list.

**Built later, on this format:** WiFi onboarding [#71](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/71),
hub device services [#72](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/72),
Discovery+ [#73](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/73),
vendor accounts [#74](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/74),
complete P1 [#75](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/75),
TV remote [#44](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/44),
IR blaster [#42](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/42)
(`ir-blaster.json`: discover by mDNS → `code_from_device` pairing code →
test; buttons taught afterwards on the remote screen, see [[IR-Blaster]]).
See [[Device-Catalog]]'s coverage table.
