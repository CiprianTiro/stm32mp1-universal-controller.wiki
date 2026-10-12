# Local Security: Pairing and Encrypted Connections

Who may control the hub from the home network, and how that's enforced.
Issue [#35](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/35);
the whole picture is on [[Security-Plan]] (layer 7).

**Before #35**, anyone on the LAN could connect to `ws://<hub>:8080`, with no
password and no encryption, and switch devices or read their state.

## 🚪 Two doors

| Door | Who | Rules |
|---|---|---|
| `ws://127.0.0.1:8080/ws` | the hub's own touchscreen UI (and other programs **on** the hub) | Bound to loopback only: **not reachable from the LAN at all** (connection refused). Trusted: everything allowed. |
| `wss://<hub>:8443/ws` | phone app, `tools/hub_ws.py`, any LAN client | TLS with the hub's own certificate. **Nothing** but `hello` / `pair` / `auth` until the client has paired or logged in. |

Some actions exist **only** at the hub's own door, even for paired clients:
changing the WiFi, scanning neighbours' networks (#61), starting a pairing,
listing and removing paired devices. From the LAN they get "only allowed
from the hub's own screen".

## 🤝 Pairing (once per phone or PC)

```
hub screen: Settings → Paired devices → Pair a new device
            shows QR code + "212 570" (valid 2 min, once)
client:     connects to wss://<hub>:8443, sends {"action":"pair","code":"212570","client_name":"..."}
hub:        right code → new client, answers {"type":"paired","client_id","token","hub_fingerprint"}
client:     keeps token + fingerprint; from now on {"action":"auth","token":"..."} after connecting
```

- **The QR code** is for the phone app (#48), which scans it with the camera.
  It contains `uchub://pair?host=<ip>&port=8443&code=<code>&fp=<sha256 of the hub
  certificate>`. The 6 digits under it are the fallback, for typing (e.g.
  `hub_ws.py`).
- **Over Bluetooth** (#36): the phone app can do the same pairing over Bluetooth
  while the code is shown, together with the WiFi setup; the code is proven
  with SPAKE2 instead of being sent. See [[Network-and-WiFi]], "Bluetooth setup".
- **Pair once.** The client keeps its key. Pairing again is only needed after
  the device was removed on the hub, the app was reinstalled / a new phone,
  or the hub's `/usr/local` was wiped (a normal reflash keeps it, #56).
- **Keys don't expire.** Control stays with the owner through **Remove**. The
  list shows when each device was last seen, so forgotten ones stand out.

## 🔐 Why it holds

| Attack | What stops it |
|---|---|
| Guessing the pairing code | A code only exists after someone taps "Pair" **on the hub**; lives 2 min; works once; 5 wrong codes end the pairing (restart at the hub); each failed attempt is answered only after 1 s; 3 failures close the connection. 5 guesses out of 1,000,000 = 1 in 200,000 per tap at the hub. |
| Reusing (replaying) a code | Single use: "this code was already used". |
| Guessing a key | 256 random bits (`ring`, the kernel's random generator). |
| Stealing keys from the hub's files | The hub stores only **SHA-256 hashes** of the keys (`clients.json`), so a copied file can't be used to log in. |
| Timing attacks on the comparison | Codes and key hashes are compared in constant time. |
| Eavesdropping on the LAN | TLS (rustls). Keys only ever travel inside it. |
| A fake hub (man in the middle) | The client **pins** the hub's certificate fingerprint from pairing. A different certificate: "STOP … Nothing was sent." With the QR code the fingerprint comes from the hub's screen, which an attacker on the network can't fake. When typing the code, the client shows the fingerprint for comparing by eye (trust on first use otherwise). |
| A lost phone | **Remove** on the hub: refused from then on, and its **open connections are closed at once**. |
| Idle anonymous connections | Must pair or log in within 30 s, or they're closed. |

Failed attempts are logged with the client's IP address, never with the code or key.

## 📜 The hub's certificate

Made by the hub itself on first start (there's no domain to get a public
certificate for, and it must work offline): ECDSA P-256, created with the
`rcgen` crate, stored on userfs:

```
/usr/local/etc/universal-controller/tls/   (700)
├── hub.key   (600)
└── hub.crt
```

Its validity dates are rcgen's defaults and deliberately don't matter:
clients check the pinned fingerprint, not dates or an authority. **If these
files are lost, every client must pair again** (the fingerprint changes).
That's why they live on userfs, which survives reflashing. The backend logs
the fingerprint at start (`tls: hub certificate fingerprint ...`).

## 📁 Where it lives

| File | Content |
|---|---|
| `/usr/local/var/lib/universal-controller/clients.json` | paired clients: id, name, **hash** of the key, created, last seen (store.rs: checksummed, power-loss safe) |
| `/usr/local/etc/universal-controller/tls/` | the hub's key and certificate |
| PC: `~/.config/universal-controller/hubs.json` (600) | `hub_ws.py`'s key and pinned fingerprint per hub |

`last_seen` is written to the flash at most once an hour per client.

## 🧪 Using it from the PC

```bash
python3 tools/hub_ws.py stm32mp1.local pair       # once: type the code from the hub's screen
python3 tools/hub_ws.py stm32mp1.local list       # from then on: wss + pinned certificate + key
python3 tools/hub_ws.py stm32mp1.local on ld7
```

The hub-only actions go through an SSH tunnel to the hub's own door:
```bash
ssh -N -L 18080:127.0.0.1:8080 root@stm32mp1.local &
python3 tools/hub_ws.py localhost:18080 start-pairing
python3 tools/hub_ws.py localhost:18080 clients
python3 tools/hub_ws.py localhost:18080 revoke <client-id>
```

**Verified on the DK2 (2026-09-24):** pairing from the touchscreen, the typed
code, commands with the saved key, port 8080 unreachable from the LAN,
Remove → login refused. Verified on the PC: wrong code with attempts left,
code replay refused, open connection closed on Remove, a swapped hub
certificate stopped by the pinning, the rendered QR code decoding to the
right content.

## 🔭 Later

- Keys in **OP-TEE secure storage** instead of files (#50).
- **Permissions per client** (e.g. a guest phone that can only switch lights).
  Today every paired client can do everything except the hub-only actions.
- Control from **outside the home** (#49): through AWS with user accounts,
  building on this pairing.

**Wall panels (#106)** pair the same way, as kind `panel`: no camera, so the panel shows the hub's certificate to compare **before** sending the code. See [[Wall-Panel]].
