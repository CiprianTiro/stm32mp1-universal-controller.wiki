# Vendor Accounts

> **Implemented in
> [#74](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/74)**
> (merged 2026-10-07, PR #100), with the robot vacuum
> ([#45](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/45))
> and the camera ([#43](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/43),
> see [[Cameras]]) folded in. Verified on the DK2 with the project's
> Roborock S7, two EZVIZ T30-10B plugs and the Tapo C200.

Some devices can't be set up from the LAN alone: the key the hub needs
lives in the **maker's account** (pattern **P4**: log in once, then local),
or the maker's cloud is the **only** way to reach the device (pattern
**P5**: cloud only). The patterns are explained on [[Device-Catalog]].

| Vendor | Pattern | What the account gives | Day to day | Without internet |
|---|---|---|---|---|
| **Roborock** (Roborock app) | P4 | the vacuum's `local_key` | LAN, TCP 58867 | ✅ works (except the map) |
| **Roborock / Xiaomi** (Mi Home app) | P4 | the miIO `token` (typed in for now, [#103](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/103)) | LAN, UDP 54321 | ✅ works |
| **EZVIZ** plugs (T30) | P5 | a session | EZVIZ's cloud | ❌ marked "needs internet" |
| **Tapo** cameras, settings | P4 | the account password **is** the camera's local login | LAN, HTTPS 443 | ✅ (blocked by new firmware, [#102](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/102)) |

## 👤 Signing in

Adding such a device runs the wizard's **`vendor_login`** step
([[Device-Templates]]), one step with three screens:

1. **Account**: email and password, or a tap on an account the hub is
   already signed in to ("Use me@example.com").
2. **Code**: when the vendor asks for one (Roborock always emails a code;
   EZVIZ when two-step verification is on). Skipped when the adapter says
   the login needs none.
3. **Pick**: the account's devices (`cloud_list`); the one found on the
   LAN is picked by itself.

**Saved accounts** (`accounts.rs`). An account is signed in to **once**:
the next device from it is a tap, and all its devices share one session,
renewed once for all of them. **Settings → Accounts** lists them; **Sign
out** forgets one (its devices then show "unauthorized" and need **Pair
again**). From the PC:

```bash
python3 tools/hub_ws.py <hub> accounts
python3 tools/hub_ws.py <hub> sign-out ezviz:me@example.com
```

**What's kept, and where.** Only the vendor's **session** (tokens, keys),
never the password: the wizard forgets the password right after the login
step. Sessions live in the secrets file (`secrets.rs`: only `hubd` can read
it, never logged, never sent to a client or the cloud), under the reserved
entry `@accounts`, one value per account id `<adapter>:<email>`. A device
made from an account has `"account": "<id>"` in its config.

**Expired or revoked.** An adapter renews its session itself when the
vendor allows it (EZVIZ). When the vendor refuses (password changed,
session revoked, a vacuum reset with a new key), the device shows
**unauthorized**, and **Pair again** runs the login once more (the
template's `reauth`). Verified 2026-10-06: a signed-out Roborock account,
re-paired from the touchscreen, the map working again.

**HTTPS to the clouds** (`adapters/cloud.rs`): checked like a browser does,
against the image's CA list (`ca-certificates`) and the host name. Never
"accept anything": a login sends a password. Every request has a timeout
and a size limit.

**All three APIs are unofficial**: the ones the vendors' own apps use,
followed from open-source projects (credited per adapter below). They can
change without notice; when one breaks, the device shows unauthorized or
offline, nothing else on the hub is affected.

**OAuth "device code" login** (a link and a code opened on the phone, the
hub never sees a password): none of these three vendors offers it. Moved to
[#101](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/101),
with the first vendor that does (tado, Home Connect).

## 🤖 Roborock (vacuum)

**Setup.** Add a device → Vacuums → **Roborock vacuum** → which app it's
paired with (a `choice`):

* **Roborock app** → the Roborock account: email → Roborock emails a
  6-digit code → the account's vacuums, each with its `local_key`. The
  hub never sees the Roborock password (the code login needs none). The
  vacuum's address comes from its own UDP broadcasts on port 58866
  (`udp_listen` discovery; a firewall rule lets them in, not on the
  hotspot).
* **Mi Home app** → the miIO token, typed in (from a token extractor).
  Fetching it from the Xiaomi account:
  [#103](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/103)
  (Xiaomi logins often ask for a captcha).

**Day to day it's local** (`roborock_proto.rs`, the "1.0" protocol on TCP
58867, AES with the local key): status every few seconds while it cleans,
and the vacuum pushes state and battery changes itself. It keeps working
without internet.

**What the hub shows** (capability `vacuum`, [[Device-Model]]): state,
battery, **Start / Pause / Stop / Home / Find**, suction (fan), water flow
and mop mode, **room cleaning** (rooms named in the Roborock app, renamable
on the hub), consumables (filter, brushes, sensors) with **reset**, totals
(cleanings, area, hours) and quiet hours.

**The map is cloud only, and opt-in.** The vacuum uploads its map to
Roborock; even the Roborock app downloads it from there. With **Show the
map** on at setup, the hub fetches it over Roborock's MQTT broker
(`roborock_map.rs`: `get_map_v1` with a one-time nonce, AES-CBC + gzip
answer, the "RRMap" format), packs it small (a whole flat is a few KB) and
the touchscreen draws it: walls, rooms in colours, the dock, the path and
where the vacuum is, refreshed every 10 s while it moves.

> **Bug found on hardware (2026-10-06): "NotAuthorized" on the map.** The
> session was fine (Roborock's web API still accepted it): Roborock's MQTT
> broker **rate-limits connections** per credentials and answers a new one
> with NotAuthorized. The hub had opened a connection per map. Now one
> connection is kept per vacuum (closed after 60 s unused), and a refusal
> backs off 15 min, doubling up to 6 h.

Followed from python-roborock (protocol, login, map) and
vacuum-map-parser-roborock (map format, Apache-2.0); miIO from
python-miio.

### Decision: native Rust, no Python libraries (#45)

Decided 2026-10-03: every vendor protocol is written in **Rust inside
`backend_daemon`**, following the Python projects as references; nothing
is shelled out to python-roborock / pytapo / pyEzvizApi.

* **Security:** the Python libraries pull a large dependency tree into
  the image (and onto a box holding vendor sessions); the Rust adapters
  run inside `backend-daemon`'s sandbox ([[Hardening]]), use the hub's own
  checked HTTPS client and secrets store, and never log a secret.
* **Size and CPU:** no Python runtime on the 512 MB board.
* **Cost:** each protocol is re-implemented and must follow the vendor's
  changes by hand. Accepted: the protocols are small, and each adapter
  credits its source.

## 🔌 EZVIZ (plugs, cloud only)

The T30 plugs have **no local API**: the EZVIZ app itself switches them
through EZVIZ's servers, so the hub does the same (`ezviz.rs`, followed
from pyEzvizApi). The template is marked `cloud: true`, and the
touchscreen shows **"needs internet"** on these plugs.

* **Login:** email + password (sent as MD5, as the app does); a code when
  two-step verification is on; an account in another region is followed
  there. Accounts created with **"Sign in with Google"** have no EZVIZ
  password: set one in the EZVIZ app first.
* **Session:** renewed by the hub when it expires; several plugs of one
  account share the newest session.
* **What the hub shows:** on/off; **power now (W)** and **energy today /
  last 12 months (kWh)** on the T30-10B (found in the EZVIZ app's own plug
  screen, not in pyEzvizApi); the plug's own **options**: status light,
  and power recovery (on again after a power cut).

> **Bug found on hardware (2026-10-06): "offline, but it works".** At boot
> the hub has no DNS for a few seconds; the first cloud call failed and the
> plug was marked offline for up to 5 minutes. Now retried after 5 s
> (doubling), and any successful switch marks it online. Back online ~8 s
> after boot.

## 📷 Tapo cameras (settings)

A Tapo camera's own HTTPS API on the LAN (the one the Tapo app uses) is
logged in to as `admin` with the **Tapo account password**: not the
"Camera Account" set in the app for video, a different one. So it's P4
without any cloud: the password is the local credential, and the only
vendor password the hub keeps (`tapo.rs`, followed from pytapo).

* **What the hub shows:** on/off = **privacy mode** (lens covered, no
  video, no recording); options **motion detection**, **alarm on motion**,
  **status LED**, **night vision** (auto / on / off).
* **Lockout-safe:** 10 failed logins lock the camera for 30 minutes. The
  login's first answer carries a proof (`device_confirm`) the hub checks
  itself, so a wrong password is caught **before** any counted attempt.
  `tools/tapo_check.py` does the same check from the PC.
* **Certificate:** self-signed, pinned at setup, re-pinned after a
  firmware update if the camera passes the password proof.

Verified 2026-10-04 (settings read and changed from the touchscreen).
**Then the camera updated its firmware the same day** and has refused the
login since: its certificate became X.509 v1 with RSA-1024 (fixed: the
hub verifies those itself), but the login proof no longer matches any
password. Parked in
[#102](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/102).
**Video is not affected**: it uses the RTSP Camera Account ([[Cameras]]).

## ➕ Adding another vendor

1. A template with a `vendor_login` step (`templates/*.json`,
   [[Device-Templates]]); `cloud: true` if it's P5.
2. An adapter (`adapters/<vendor>.rs`) answering the step's setup
   actions: `send_code` (if the vendor emails/texts one), `login`
   (→ a session), `list_devices` (→ the pick list); then its task uses
   the session from the account (`Hub::cloud_session`) and reports
   `Health::Unauthorized` when the vendor refuses it.
3. HTTPS through `adapters/cloud.rs`; secrets only through `secrets.rs`.
4. Document here what's local and what's cloud.
