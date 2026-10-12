# Mobile App (Flutter)

The phone app for Android and iOS, from one Flutter codebase in
[`mobile_app/`](https://github.com/CiprianTiro/stm32mp1-universal-controller/tree/main/mobile_app).
Issue [#48](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/48).
It talks to the hub **on the home network only**: no cloud, no vendor
account. Remote access through AWS comes with
[#49](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/49).

Flutter was chosen (2026-09-24) over a web app because it can use
**Bluetooth** on both Android and iOS. That's what makes setting up a brand-new
hub from the phone possible.

## 🧭 What it does

| | |
|---|---|
| **Finds the hub** | mDNS: the hub announces `_uchub._tcp` on port 8443 (`hub-wifi`'s `uchub.service`, avahi). The app also finds the hub again by itself when its IP changes. If mDNS is blocked on your network: *⋮ → Change hub address*. |
| **Pairs** ([[Local-Security]]) | Scan the QR code on the hub's screen, or type the 6-digit code after comparing the certificate fingerprint. The key is kept in the iOS Keychain / Android Keystore. The hub's certificate is pinned (SHA-256) and checked on every connection **before** anything is sent. |
| **First-time setup** (#36) | Over Bluetooth, for a hub with no WiFi yet: SPAKE2 with the code on the hub's screen, then AES-256-GCM. Sends the WiFi details and pairs in the same step. |
| **Devices** ([[Device-Model]]) | Controls built from the capabilities alone, live (`subscribe`). A capability this app version doesn't know is shown read-only, never hidden. |
| **Add a device** ([[Device-Templates]]) | The hub's wizard, drawn step by step from what the hub sends: found on the network, every template, *Pair again*, *Change settings*. Includes the **vendor account login** (Roborock, EZVIZ, Tapo): an account already saved on the hub is one tap, no password. |
| **Scenes and automations** ([[Automations]]) | Run scenes, save the current state as a scene; the full automation editor (every trigger, condition and step) and the log. |
| **Hub settings** | Look (dark / light / auto, accent, density), time zone and location, and the **vendor accounts** the hub is signed in to (sign out). |
| **Look** ([[Design-System]]) | `mobile_app/assets/tokens.json` is a **symlink** to the hub's `linux_a7/ui_layer/ui/tokens.json`: the app follows the preset chosen on the hub. |

### Per device type

| Capability | In the app |
|---|---|
| `switch`, `dimmer`, `color`, `cover`, `climate`, `lock` | Toggle, slider, colour swatches and white temperatures, open/stop/close + position, target and mode, lock / unlock (unlock asks first) |
| `media` + `remote` | Volume, mute, inputs; **Apps** (launch) and **Channels** (search by number or name, paged by the hub); remote buttons laid out like a remote, typing on the TV |
| `vacuum` (#74) | State and battery; start / pause / dock / stop / find it; suction, mopping water and mop route; **clean chosen rooms** 1-3 times; the **map** (zoom, refreshed every 10 s while it cleans); parts' life with *reset after replacing*; lifetime totals |
| `camera` (#43, #74) | A picture from the hub every 3 s (a key frame of the stream: cheap for the hub), pan / tilt and saved positions; *Video* shows the stream address for a player app such as VLC |
| `options` (#74) | A device's own settings: switches (privacy mode, status LED...) and choices (night vision auto / on / off) |
| `sensor`, `energy` | Readings; power, energy, voltage, current |
| IR device (#99) | **Powered by**: the plug that powers it, *off also cuts the power*, start delay, and learning what it draws off and on (with a plug that measures) |

Left for [#109](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/109):
camera video **inside** the app, and setting up IR remotes (learning buttons,
code library, code finder). Both stay on the hub's screen for now.

## 🏗️ How it's built

```
lib/
  hub/        hub_connection.dart  wss + pinned certificate, requests and replies
              hub_store.dart       the hub's state for the screens (devices, scenes, settings), reconnects
              hub_discovery.dart   mDNS (_uchub._tcp)
              credentials.dart     token + fingerprint in the Keychain / Keystore
              device.dart          a device as the hub sends it (capabilities + config)
  ble/        ble_setup.dart, spake2.dart   first-time setup over Bluetooth (ble.rs)
  screens/    home, device, wizard, pairing, BLE setup, automations, hub settings
  widgets/    capability_controls.dart (+ device_extras.dart: vacuum, camera, options, TV lists),
              hero_controls.dart, power_link.dart
  demo/       demo_hub.dart        a fake hub in the app (--dart-define=DEMO=true)
```

**The hub is the single source of truth.** Nothing changes on screen before
the hub confirms it: every request answers with the device as the hardware
reports it; a refused one shows the hub's reason. New device types and wizard
steps come from the hub, so most hub changes need **no app update**. A wizard
step the app doesn't know says so instead of guessing.

**Local-only requests:** some requests only work on the hub's own screen
(changing its WiFi, pairing and removing clients, the touchscreen's camera
video). The app doesn't offer them. See [[Local-Security]].

## 🔨 Build and run

Flutter **3.38** (stable). CI (`.github/workflows/mobile_app.yml`) analyzes,
tests and builds the Android APK on every pull request that touches the app,
and keeps the APK as a build artifact for 14 days.

```sh
cd mobile_app
flutter pub get
flutter analyze && flutter test
flutter run                      # a connected phone
flutter build apk --release      # Android
```

### iPhone

Needs a Mac with Xcode, and an Apple ID (a free one works; the app then
expires after 7 days).

1. `cd mobile_app && flutter pub get && cd ios && pod install && cd ..`
2. Open `ios/Runner.xcworkspace` in Xcode → Runner → *Signing & Capabilities*:
   pick your team; change the bundle id if Xcode refuses it.
3. On the iPhone: Settings → Privacy & Security → **Developer Mode** on (it
   restarts).
4. `flutter run` with the iPhone connected and unlocked. The first time:
   Settings → General → VPN & Device Management → trust your profile.
5. Allow **Local Network** when the app asks: without it, it can't find or
   reach the hub.

**iOS 27:** with the UIScene lifecycle, the Flutter engine only exists once
the scene connects. Plugins register in
`didInitializeImplicitFlutterEngine` (`ios/Runner/AppDelegate.swift`);
registering them at launch crashed (`flutter_secure_storage` got a nil
registrar).

## 🧪 Tests

| File | What |
|---|---|
| `test/widget_test.dart` | Pairing QR code, fingerprints, typed addresses, the device model, design tokens, controls built from capabilities |
| `test/hub_features_test.dart` | Against a fake hub (`HubStore.startDemo`, every request recorded): vacuum (actions sent), vacuum map decoding, options, a camera without pictures, *Powered by*, the vendor-login wizard (saved account → pick a device) |
| `test/spake2_test.dart` | SPAKE2 byte for byte against python-spake2, HKDF (RFC 5869) |
| `test/ble_setup_test.dart` | The whole Bluetooth setup against a fake hub speaking `ble.rs` |
| `test/automations_test.dart` | Automations as the wiki describes them |

**Verified on hardware (2026-10-12):** iPhone (iOS 27) against the DK2:
found by mDNS and paired, devices controlled, scenes run from the app, the
Roborock map fetched through the saved account, and **first-time setup over
Bluetooth**: paired and joined the home WiFi in 4 s (all seen in the hub's
log).

## 🐛 Bugs found

* **The hub wasn't announced.** avahi refused `uchub.service`
  (`XML_ParseBuffer() failed at line 5: not well-formed`): its comment
  contained `--`, which XML doesn't allow inside a comment. Checked from a PC
  with a one-packet mDNS query: `_uchub._tcp` answered by the hub after the
  fix.
* **The app was behind the hub.** It was written before #74 and #99:
  vacuums, cameras and options showed as read-only cards, and adding a
  Roborock / EZVIZ / Tapo-cloud device stopped at "needs a newer app". Caught
  up the same day, see the table above.
* **Cloud logins timed out in the app** after 45 s, while the hub allows up
  to 80 s (four requests of 20 s). The vendor-login step now waits 100 s.
* **Back in the wizard seemed to do nothing** when the previous step runs by
  itself (a test, waiting for the device): it ran again and led forward.
  Back now skips such steps, as on the hub's screen (#95).
* **"Wrong password" in Bluetooth setup.** The hub's log showed the Bluetooth
  part working (paired) and the router refusing the key
  (`4-Way Handshake failed`): the password had been mistyped. Hardened anyway:
  the WiFi name and password fields take exactly what's typed (no
  suggestions, no iOS smart quotes or dashes, also with the password shown),
  and a space at either end gets a warning. A failed attempt still leaves its
  pairing on the hub: remove it under Settings → Paired devices.
