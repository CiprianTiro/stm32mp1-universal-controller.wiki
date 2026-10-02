# Hardening: least privilege, firewall, audits (issue #37)

Defense in depth for the running hub. Rust already rules out memory-corruption
bugs; this page covers the rest: **what each program is allowed to do**, **what
the network can reach**, and **whether any dependency has a known
vulnerability**. If some part were ever compromised, the damage stays inside
the few things that part really needs.

Layer 8 ("Running system") and the audit half of layer 9 ("Code") of the
[[Security-Plan]].

---

## The checklist

Run through this after any change to services, ports, dependencies or the image.

| # | Check | How | Expected |
|---|---|---|---|
| 1 | No known vulnerable crates | `make audit` (PC) | `✅ No known vulnerabilities, all licenses allowed.` |
| 2 | Services not running as root | `ps \| grep -E 'backend-daemon\|ui-layer'` (board; busybox `ps` has no `-o`) | user `hubd` for backend-daemon, `hubui` for ui-layer |
| 3 | Sandboxing score | `systemd-analyze security backend-daemon ui-layer` (board, dev image) | both **OK** (see scores below) |
| 4 | Firewall loaded | `systemctl is-active hub-firewall` + `nft list ruleset` | `active`, table `inet hub` with `policy drop` |
| 5 | Only the expected ports reachable | `nmap -Pn -p- stm32mp1.local` (PC), on the Ethernet AND the WiFi address | dev: `22`, `8443`; production: `8443` only |
| 6 | Kernel settings | `sysctl kernel.kptr_restrict net.ipv4.conf.all.accept_redirects` | `2`, `0` |
| 7 | Production image has no SSH | `make build-hw-prod`, then check the rootfs / port 22 | no `sshd`, port 22 closed |
| 8 | Everything still works | UI, LED, pairing, WiFi, hotspot, Bluetooth setup, cloud sync | as before |
| 9 | No sandbox denials | `journalctl -b \| grep -iE 'denied\|EACCES\|EPERM\|SIGSYS'` (board, after 8) | nothing |

New service, port or device? Update the unit's sandbox, the firewall
(`hub-firewall.nft`) and this page in the same change.

---

## 1. Least privilege: who runs as what

Before #37 everything ran as **root**. Now:

| Program | User | Extra groups | Why those groups |
|---|---|---|---|
| `backend-daemon` | `hubd` | `rpmsg` | `/dev/rpmsg0` (the M4 / LEDs) belongs to group `rpmsg` |
| `ui-layer` | `hubui` | `video`, `input` | `/dev/dri/card0` (display, since #38; `/dev/fb0` before) is `video`, `/dev/input/event*` (touch, mouse, keyboard) is `input` |
| `hub-helper` | root | – | the 4 things that need root (below) |

No udev rules were needed: ST's rules already give the device nodes those
groups. Both users are system accounts without home folder or login shell.

### What backend_daemon needed root for, and what replaced it

| Needed root for | Now |
|---|---|
| `/dev/rpmsg0` | group `rpmsg` |
| wpa_supplicant's control socket (WiFi scan/join) | `ctrl_interface=... GROUP=hubd` in the WiFi config (`hub-wifi-init` fixes older configs); its own reply sockets in `/run/backend-daemon/` (systemd `RuntimeDirectory=`) |
| port 80 for the setup page | exactly one capability: `CAP_NET_BIND_SERVICE` |
| `systemctl start/stop hub-hotspot`, `systemctl restart avahi-daemon`, fsync of the root-only WiFi config | **hub-helper** (below) |
| its files on `/usr/local` | owned by `hubd` (tmpfiles rule, applied before every start) |

### hub-helper: the smallest possible root

A socket (`/run/hub-helper.sock`, only root and group `hubd` may connect) where
systemd starts a tiny shell script per request. It reads **one word** and knows
exactly four: `hotspot-start`, `hotspot-stop`, `avahi-restart`, `wifi-sync`. No
arguments, nothing passed on, so nothing to inject into. Even a fully taken-over
backend_daemon can only open/close the hotspot, restart avahi, or flush one
file. The helper itself has **no capabilities** and no network
(`PrivateNetwork=yes`). It only needs uid 0 to talk to systemd.

Why not polkit (the "normal" way to let a user start services): it's a whole
extra daemon with a JavaScript rule engine, which is more code running as root.

Rust side: `linux_a7/backend_daemon/src/helper.rs`. Other side:
`recipes-core/backend-daemon/files/hub-helper.sh`.

### Files on /usr/local

`backend-daemon-tmpfiles.conf` hands `mqtt/`, `tls/` and
`var/lib/universal-controller/` to `hubd`, **before every start** (not only at
boot). It also opens up the parent folders (`/usr/local/var`,
`/usr/local/var/lib`: `0755`). On the DK2 they had been created root-only
back when the daemon ran as root, so `hubd` owned its folder but couldn't
get to it (found in the board test, see below). Provisioning copies the MQTT identity as root, and a board updated from
an older image has everything owned by root. `systemd-tmpfiles`' `Z` never
follows symbolic links (a plain `chown -R` would). The `wifi/` folder stays
root's: it holds the WiFi passwords, and backend_daemon can't read them.

---

## 2. systemd sandboxing

Every setting in the units has a comment explaining it. Summary:

| Setting | backend-daemon | ui-layer | Meaning |
|---|---|---|---|
| `User=` | hubd | hubui | not root |
| `NoNewPrivileges`, `RestrictSUIDSGID` | ✅ | ✅ | can never gain privileges |
| `CapabilityBoundingSet` | `CAP_NET_BIND_SERVICE` | *(none)* | root's powers it keeps |
| `ProtectSystem=strict` | ✅ | ✅ | whole filesystem read-only… |
| `ReadWritePaths` | its data + TLS folders on /usr/local | – | …except these |
| `RuntimeDirectory` | backend-daemon, hub-hotspot, hub-avahi | – | its folders in /run |
| `ProtectHome`, `ProtectProc=invisible` | ✅ | ✅ | no /home, other processes invisible |
| `PrivateTmp` | ✅ | *see below* | own /tmp |
| `ProtectKernel*`, `ProtectControlGroups`, `ProtectHostname` | ✅ | ✅ | kernel/system settings untouchable |
| `ProtectClock` | *see below* | ✅ | |
| `DevicePolicy=closed` + `DeviceAllow` | *see below* | `char-drm`, `char-input` (#38; `char-fb` before) | only the display and input devices |
| `IPAddressDeny=any` + `IPAddressAllow=localhost` | – | ✅ | the UI can't reach the network at all |
| `RestrictAddressFamilies` | UNIX, INET, INET6, NETLINK | UNIX, INET, INET6, NETLINK (#38: libinput hears about plugged-in input devices from udev) | socket kinds |
| `SystemCallFilter` | `@system-service` minus `@privileged @resources` | same | allowed system calls |
| `MemoryDenyWriteExecute`, `LockPersonality`, `RestrictNamespaces`, `RestrictRealtime` | ✅ | ✅ | no injected code, no containers |

Deliberate exceptions (each commented in the unit):

* **ui-layer has no `PrivateTmp`**: it would make the UI wait for
  `systemd-tmpfiles-setup`, i.e. the whole filesystem setup. That's exactly the
  boot delay #59 removed. It isn't needed either: with `ProtectSystem=strict`,
  `/tmp` is read-only for the UI.
* **backend-daemon has no device allow-list and no `ProtectClock`**:
  `/dev/rpmsg0` appears only after the M4 starts and its driver (`rpmsg_char`)
  is a module loaded then, so a start-time allow-list wouldn't know it.
  `ProtectClock=yes` silently adds such an allow-list (for the RTC). The clock
  is still protected: no `CAP_SYS_TIME`, and `~@privileged` blocks the
  clock-setting calls.

### `systemd-analyze security` scores

Exposure level from 0 (locked down) to 10 (unrestricted):

| Unit | Before #37 | After #37 |
|---|---|---|
| backend-daemon.service | 9.4 UNSAFE | **1.9 OK** |
| ui-layer.service | 9.4 UNSAFE | **1.4 OK** |
| hub-helper@.service (new) | – | **1.3 OK** |

(Measured on the board, dev image: `systemd-analyze security <unit>`. The same
numbers come from the PC with `systemd-analyze security --offline=true
<unit file>`.)

---

## 3. Firewall (nftables)

`recipes-core/hub-hardening/files/hub-firewall.nft`, loaded by
`hub-firewall.service` **before** any network interface comes up
(`Before=network-pre.target`). There's never a moment on the network without
it.

**Default deny inbound**. Only these are open:

| Port | What | Where |
|---|---|---|
| tcp 8443 | LAN API (`wss://`, paired clients only) | all interfaces |
| udp 5353 | mDNS (`stm32mp1.local`) | all interfaces |
| tcp 80, udp 67 | setup page + DHCP of the setup hotspot | **only `uap0`**, i.e. only while the hotspot is open |
| tcp 22 | SSH | **dev image only** (`hub-hardening-ssh`) |

Plus replies to connections the hub opened itself (MQTT, DNS, NTP, DHCP),
ICMPv6 (IPv6 doesn't work without it), and ping limited to 5/s. **Forwarding
is off** (the hub isn't a router, so nothing passes from the hotspot to the home
network). **Outgoing** isn't restricted by the firewall; the UI is cut off per
service (`IPAddressDeny=`).

Anything else is dropped silently. Unicast drops are logged, at most 5 a
minute. NetBIOS name lookups (udp 137/138) are dropped *without* logging:
home routers send them to every device every few seconds, and they'd be most
of the log.

```sh
nft list ruleset                        # the rules + the drop counter
journalctl -k | grep hub-firewall       # a sample of what was dropped
systemctl reload hub-firewall           # after editing /etc/hub-firewall/hub.nft
```

One `inet` table covers IPv4 **and** IPv6, so no IPv6 path can be forgotten. ST's
kernel had nftables but none of its address families. The fragment
`recipes-kernel/linux/files/nftables.cfg` adds them.

If the rules ever failed to load, the unit fails visibly
(`systemctl --failed`) and the hub stays usable, without the firewall. The
services behind it still require pairing/TLS.

---

### Opened by #72 (hub device services)

All on every interface except the setup hotspot `uap0`:

| Port | For |
|---|---|
| tcp 1883 | MQTT, plain |
| tcp 8883 | MQTT, TLS |
| tcp 8780 | webhooks |
| udp 38900 | WiZ pushes |

UDP 50191, from #75, carries the UDP broadcast discovery answers. The
local broker (Mosquitto) runs as its own user, sandboxed:
`systemd-analyze security mosquitto` = **1.2 OK**, the lowest of the hub's
services (hub-helper 1.3, ui-layer 1.4, backend-daemon 1.9; 2026-10-02).
Details: [[Hub-Device-Services]].

## 4. Kernel settings (sysctl)

`/usr/lib/sysctl.d/90-hub-hardening.conf`:

| Setting | Before → after | Why |
|---|---|---|
| `kernel.kptr_restrict` | 0 → 2 | kernel addresses hidden (the first thing an exploit needs) |
| `kernel.dmesg_restrict` | 0 → 1 | kernel log for root only |
| `kernel.sysrq` | 16 → 0 | no magic SysRq |
| `net.ipv4/ipv6 …accept_redirects` | 1 → 0 | no ICMP redirects (man-in-the-middle trick) |
| `net.ipv4 …send_redirects` | 1 → 0 | the hub isn't a router |
| `…accept_source_route` | → 0 | no sender-chosen routes |
| `net.ipv4.icmp_echo_ignore_broadcasts` | → 1 | no broadcast-ping amplification |
| `fs.protected_regular`, `fs.protected_fifos` | → 2 | no /tmp link tricks |

Not set: strict `rp_filter`. With the cable and WiFi on the same network (#61),
replies may legitimately arrive on the "other" interface.

---

## 5. Production image without SSH

| Image | Build / flash | SSH | systemd-analyze |
|---|---|---|---|
| `universal-controller-image` (dev) | `make build-hw` / `make flash-hw` | key-only root (as before) | ✅ |
| `universal-controller-image-prod` | `make build-hw-prod` / `make flash-hw-prod` | **none**: no sshd, no key, port closed | – |

The production image `require`s the dev one and only removes those packages.
What's tested on dev is what ships. On a production board, `make flash-m4` and
the extra userfs backup of `flash-hw` don't work (they use SSH). `/usr/local`
is kept by the flash anyway.

---

## 6. Dependency audits

```sh
make audit
```

For `linux_a7/backend_daemon` and `linux_a7/ui_layer`:

* **`cargo audit`**: every crate in `Cargo.lock` against the RustSec
  vulnerability database (downloaded fresh each run).
* **`cargo deny`** (policy: `linux_a7/deny.toml`): the same advisories; yanked
  crates; abandoned crates we use directly; **licenses** (only permissive ones +
  GPL-3.0); crates only from crates.io; duplicate versions reported.

Install once on the PC: `cargo install --locked cargo-audit cargo-deny`.

**Result at #37: 0 known vulnerabilities** (backend 196 crates, UI 518).

What it took. The first run found **5 vulnerabilities** in the backend:

| Crate | Advisories | Fix |
|---|---|---|
| `rustls-webpki` 0.102.8 | RUSTSEC-2026-0049, -0098, -0099, -0104 | rustls 0.22 → 0.23 (tokio-rustls 0.26), rumqttc 0.24 → 0.25.1 **patched** |
| `time` 0.3.41 | RUSTSEC-2026-0009 | → 0.3.55 (rcgen 0.14), which needs Rust ≥ 1.88 |

Two structural changes came out of it:

1. **backend_daemon is no longer built with Poky's Rust 1.75.** It uses the same
   rustup toolchain as ui_layer (`Dockerfile`, now 1.97.1). Stuck on 1.75, fixes
   like `time` 0.3.47 (needs 1.88) could never be taken. The recipe no longer
   carries a 170-line `crate://` list, and Cargo.lock no longer needs the
   `version = 3` edit.
2. **`backend_daemon/patched/rumqttc`**: rumqttc's latest release still requires
   `rustls-webpki` 0.102. The copy differs from crates.io in that **one version
   number** (see its `PATCHED.md`). Only what the build compiles is kept
   (`src/`, `Cargo.toml`, `README.md`). Delete it once upstream releases a fix.

Remaining warnings (not failures): `rustls-pemfile` unmaintained (inside
rumqttc), `bincode`/`memmap` unmaintained (inside Slint's dependencies), a few
duplicate versions.

---

## 7. Verified on the board (2026-09-25)

DK2, dev image, after `make flash-hw`:

| Check | Result |
|---|---|
| Users | backend-daemon uid `hubd` (+`rpmsg`), ui-layer uid `hubui` (+`video`, `input`) |
| Scores | 1.9 / 1.4 / 1.3 (table above) |
| Port scan, all 65,535 TCP ports, Ethernet + WiFi address | open: **22, 8443**; everything else silently dropped (8080 is loopback-only) |
| Firewall | `hub-firewall` active, `policy drop`, drop counter counting |
| Functional | UI, LED (M4), pairing (existing key + new code), WiFi scan/join, Bluetooth setup, setup hotspot (phone), cloud shadow command from the AWS console: all OK |
| Sandbox denials | none |
| Boot | UI drawing at **12.8 s** after kernel start (11.7 s before #37, see [[Boot-Chain]]) |

### Found by the board test, and fixed

| Problem | Cause | Fix |
|---|---|---|
| Backend started with **no devices and no paired clients** | `/usr/local/var{,/lib}` were `0700 root` (created when the daemon was root); `hubd` couldn't pass through them | tmpfiles now sets the parent folders to `0755` |
| …and it treated "permission denied" as a **damaged file**: would have moved the good copies aside and saved an empty list over them | `store.rs` counted every read error except "not found" as damage | new `Load::Unreadable`: nothing is touched, the daemon exits with a clear message, systemd retries |
| UI crashed once per boot, restarted 3 s later | the UI opened `/dev/fb0` in the moment between the real driver taking over and udev giving the node group `video` | the UI's wait for the display driver also waits until fb0 can be opened. (A systemd dependency on `dev-fb0.device` wouldn't do: the stand-in simpledrm fb0 satisfies it too early) |
| Every kernel line twice in the journal | busybox `klogd` fed the kernel log into journald, which reads it itself | busybox syslogd/klogd removed from the image (`VIRTUAL-RUNTIME_base-utils-syslog = ""`, set by `run_build.sh`). Two fewer root daemons |
| Firewall log full of NetBIOS drops | the router asks every 15 s | dropped without logging (section 3) |

Note: the journal lives in RAM (`/run`), so a reboot erases it. Read a test's
log **before** rebooting.

### Not done in #37 (follow-ups)

* `avahi-daemon` (9.6) and `wpa_supplicant@wlan0` (9.6) run with their upstream
  units, unsandboxed; `bluetooth` is 6.0. Candidates for drop-in hardening: #67.
* SSH host keys are regenerated on every flash (they live on the rootfs), so
  the PC warns about a changed key each time (`ssh-keygen -R stm32mp1.local`).
  Keeping them on `/usr/local` would fix that: #68.
