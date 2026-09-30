# Security Plan

How the hub is meant to be protected, what's already in place, and which
issue delivers the rest. Written 2026-09-24 from the roadmap planning.

## 🎯 The goal, stated honestly

No connected device can be made "impossible to hack". The realistic goal is
**defense in depth**:
- several **independent** layers, so breaking one isn't enough;
- **detecting** tampering instead of silently running modified code;
- being able to **update** quickly and safely when a weakness is found.

The STM32MP157**F** is a good base for this: the "F" variant has the crypto
engine and secure-boot support.

## 🧮 CRC vs. signatures

Both are used, for different threats:

| Threat | Right tool | Why |
| :--- | :--- | :--- |
| **Accidental corruption**: power cut during a write, a bad flash cell | Checksums/CRC, journaling filesystems, atomic writes, A/B slots with fallback | Cheap and good at catching random errors |
| **Deliberate tampering**: someone modifies the software or data | **Cryptographic signatures and hashes** (secure boot, dm-verity, signed updates) | A CRC can simply be recomputed by an attacker. A signature can only be made with a private key that never leaves the build machine |

Example: the device registry (#33) gets a checksum plus a fallback copy
(corruption), while the root filesystem gets dm-verity (tampering, #18).

## 🧱 The layers

| # | Layer | Mechanism | Status |
| :--- | :--- | :--- | :--- |
| 1 | **Boot chain** | Secure boot: ROM → signed TF-A → signed FIP/U-Boot → signed kernel. Key hash in OTP fuses | #18 (open mode first), #54 (fuses, final) |
| 2 | **System integrity** | Read-only rootfs + **dm-verity** (signed hash tree; one changed byte = read error, not modified code) | #18 |
| 3 | **M4 firmware** | Loaded into RAM by Linux on every boot → verified signature before start (OP-TEE) | #51 |
| 4 | **Updates** | RAUC: only signed bundles accepted; A/B slots roll back a broken or interrupted update | #16 |
| 5 | **Secrets** | AWS key, pairing keys, credentials, WiFi passwords in **OP-TEE secure storage** (encrypted, bound to this chip) | #50 (today: files on `/usr/local`, mode 600) |
| 6 | **Cloud** | mTLS with per-device X.509 certificate; AWS policy lets each board reach only its own shadows; certificate revocable | ✅ #26, #31 |
| 7 | **Local network** | Pairing with a code/QR shown on the hub screen, per-client keys (only hashes stored, revocable), `wss://` with pinned hub certificate, touchscreen on loopback only | ✅ #35, see [[Local-Security]] |
| 8 | **Running system** | Services as unprivileged users, systemd sandboxing, nftables default-deny, SSH off in production, key-only root SSH in dev | ✅ #37, see [[Hardening]] (key-only SSH ✅ #8) |
| 9 | **Code** | Rust (no buffer overflows / use-after-free), `cargo audit`/`cargo deny`, fuzzing of every parser of outside input | Rust ✅; audits ✅ #37 (`make audit`, [[Hardening]]); fuzzing #52 |
| 10 | **Add-on devices** | ESP32: key made on the chip, pairing code proved by HMAC over both certificates, **mutual TLS pinned both ways**; secure boot v2 + flash encryption, signed OTA | mutual TLS + pairing ✅, WiFi over Bluetooth with SRP6a (the same code) ✅ #42 (see [[IR-Blaster]]); secure boot, flash encryption, OTA: #42 (open) |
| 11 | **Process** | Threat model document, review checklist, findings tracked as issues | #52 |

## ⚠️ Irreversible step: closing the chip

Burning the secure-boot key hash into the OTP fuses (#54) **cannot be
undone**. A wrong key or a missing signature bricks the board. Therefore:
1. everything proven in **open mode** first (#18, #16, #51);
2. key backups made and verified;
3. done on a **spare board** first;
4. the main board only if actually wanted.

## 🔗 Related
- [[Local-Security]]: pairing, keys, `wss://`, certificate pinning (#35)
- [[Cloud-MQTT]]: mTLS, AWS policy, per-device shadows
- [[Flashing-Guide]]: key-only root SSH
- [[Project-Schedule]]: where each issue sits in the roadmap
