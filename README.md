# Hiveton H5000M Custom Rust Firmware

**Copyright holder:** DINH DUC LOC  
**Developer / Maintainer:** [nemoforge](https://github.com/nemoforge)  
**Copyright:** © 2025–2026 DINH DUC LOC. All rights reserved for independently owned proprietary first-party components only. Third-party licenses and previously granted rights remain unaffected.

Clean-room, zero-LuCI custom firmware for the **Hiveton H5000M** 5G + Wi-Fi 7 router (**MediaTek MT7987A / MT7992 + MT7976C / Quectel RM520N-GL**), built on **ImmortalWrt 25.12.2 (Linux 6.12.103)** with a privilege-separated **Rust** control plane and an offline **React 19 + TypeScript** Web UI.

---

## 1. Project Overview

### Purpose & Design Philosophy
Stock firmware variants may include proprietary vendor daemons (`HiGoROS`), closed kernel modules (`mt_wifi.ko`), and LuCI/uhttpd web stacks. This project replaces the entire management stack with an auditable, clean-room architecture built on open upstream Linux `6.12` drivers and Rust:

- **Privilege-separated Rust control plane:** An unprivileged LAN-only HTTPS server (`h5000m-api`) running inside OpenWrt `procd`/`ujail` communicates with a privileged hardware/system daemon (`h5000m-sysd`) exclusively over a typed Unix Domain Socket (`SO_PEERCRED` + allowlisted JSON enum — zero arbitrary shell execution).
- **Independent thermal fail-safe:** A standalone minimal watchdog (`h5000m-thermal-guard`) monitors `h5000m-sysd`'s monotonic heartbeat and forces `100%` PWM fan speed (`pwm1=255`) + kernel `step_wise` fallback on crash, hang, or over-temperature.
- **Locally hosted management UI:** Zero LuCI, zero `uhttpd`, zero `HiGoROS` runtime dependency, zero external CDN/font links, and zero Node.js runtime on the router.
- **Truthful hardware telemetry & fail-closed safety:** Capabilities, calibration states, acceleration counters, IPv6 uplink scopes, and SIM/eSIM states are reported directly from live kernel/hardware probes — never fabricated.

### Technology Stack

| Layer | Implementation |
|---|---|
| Base OS & Kernel | ImmortalWrt `25.12.2` Stable (`4fc16f2985a358bd43bb522e43f05395fcbd6ed5`) · Linux `6.12.103` (`aarch64_cortex-a53`) |
| Wireless & Network Stack | Upstream `mt7996e` (`mt76`), `wpad-openssl`, `netifd`, `firewall4`/`nftables`, `dnsmasq-full`, `odhcpd`, `https-dns-proxy`, `wireguard`, `tc-tiny` (CAKE SQM) |
| Regulatory Database | Clean upstream `wireless-regdb-2026.09.03` (CMS PKCS#7 verified, restores legal DFS & EIRP ceilings) |
| Backend (Router Binaries) | Static-PIE AArch64 musl Rust: `h5000m-api` (`axum`, `rustls` + `ring` TLS 1.3, Argon2id), `h5000m-sysd`, `h5000m-thermal-guard` |
| eSIM / eUICC Engine | Cross-compiled `lpac v2.3.0-h5000m-tls` invoked strictly as an isolated OS subprocess (TLS + SSRF + AT APDU hardened) |
| Frontend (Static Assets) | React 19 + TypeScript + Tailwind CSS + Lucide icons + local Web Worker (`jsqr` / `uqr`), bundled into `/usr/share/h5000m-ui/` |

---

## 2. Official Release

| Field | Authoritative Value |
|---|---|
| **Official Edition** | **R13.2.3-final Community Edition** |
| **Firmware Version** | `1.0.0-r13.2.3-final` |
| **Authoritative Source Commit** | `d8573f4b1ddca9183f7841887a82a33d63944260` (Git tag: `v1.0.0-r13.2.3-final`) |
| **Base Platform / Kernel** | ImmortalWrt `25.12.2` · Linux `6.12.103` (`mediatek/filogic`, board `hiveton,h5000m`) |
| **Live Acceptance Status (the test unit)** | **Automated Non-RF/Config/USIM 2/Safety: LIVE PASS (`9/9`)** · **Owner-Confirmed Manual Wi-Fi RF, 160 MHz & MLO: PASS (manual acceptance)** · Automated scripted RF/DFS CAC/throughput, IPv6 client, traffic-based acceleration & eSIM profile ops: **Not yet automated / Pending** |
| **Deployment Status** | **Controlled Production Pilot on the test unit only** (owner-reported eMMC flash; automated post-flash persistent verification pending) |
| **General Availability (GA)** | **NOT APPROVED (`NOT_GA`)** |

### Official Signed Artifacts — [GitHub Release](https://github.com/nemoforge/hiveton-h5000m-firmware/releases/tag/v1.0.0-r13.2.3)

#### 1. Ephemeral RAMBoot FIT Image (Zero eMMC Writes)
- **Download filename:** `immortalwrt-25.12.2-mediatek-filogic-hiveton_h5000m-initramfs-rust-ui.bin`
- **Signature:** `immortalwrt-25.12.2-mediatek-filogic-hiveton_h5000m-initramfs-rust-ui.bin.sig`
- **Size:** `50,128,264` bytes (`0x02fce588`)
- **MD5:** `2c9cf710343229710320a0f49201a3ca`
- **SHA-256:** `6ae86da700639967aa8b30cd1b75df7abc36052476c919b850a5755418b058d0`

#### 2. Persistent Sysupgrade Image
- **Download filename:** `immortalwrt-25.12.2-mediatek-filogic-hiveton_h5000m-squashfs-sysupgrade.bin`
- **Signature:** `immortalwrt-25.12.2-mediatek-filogic-hiveton_h5000m-squashfs-sysupgrade.bin.sig`
- **Size:** `21,955,398` bytes (`0x014f0346`)
- **MD5:** `043bc31c12c5b64da5ac1d624cdd8e0a`
- **SHA-256:** `02741762496e8677f4d12fb7be05517b6b115e0da545d1022d907de86966ea63`
- **Companion Release Files:** `SHA256SUMS.txt`, `build-provenance.json`, `sbom-cyclonedx.json`, `immortalwrt-25.12.2-mediatek-filogic-hiveton_h5000m.manifest`, `THIRD_PARTY_LICENSES.md`.

### Offline Checksum & Signature Verification

Download the release assets from the [official release](https://github.com/nemoforge/hiveton-h5000m-firmware/releases/tag/v1.0.0-r13.2.3). In a Linux or WSL terminal, from the directory containing the downloaded assets:

```bash
sha256sum -c SHA256SUMS.txt
```

Compare the individual image SHA-256 digests with the values above. Verify detached Ed25519 signatures using a compatible verifier and the trusted project public key; a checksum alone does not establish authenticity. MD5 is provided only for comparison with the U-Boot upload display.

Project Ed25519 public verification key (`firmware.pub`, usign key ID `f06ed19d44db1a83`):
`3f06009005298194da14cdf33d5ad950dec5d5c35b6adeaafba853205dc26bf8`

---

## 3. Hardware Support (`hiveton,h5000m`)

| Subsystem | Hardware Component | Support & Notes |
|---|---|---|
| **SoC & RAM** | MediaTek MT7987A (Filogic 860, Quad Cortex-A53) · 1 GiB DDR (~982 MiB OS-recognized) | Full support; `mtk-wdt` hardware watchdog active |
| **Ethernet** | `eth0`: Realtek RTL8221B 2.5GbE (LAN `br-lan`) · `eth1`: MediaTek integrated 2.5GbE (WAN & U-Boot Web Failsafe) | `eth0` EEE/TX-LPI disabled by default for RTL8221B stability; `bridger` configured safely |
| **Wi-Fi 7** | MediaTek MT7992 + MT7976C BE5040 iFEM (2T2R 2.4 GHz + 3T3R 5 GHz, PCIe `14c3:7992`, `mt7996e`) | CalFree production EEPROM (`mt7992_eeprom_23_2i5i.bin` + 29-byte on-die eFuse iCal merge + TSSI closed loop); unique non-template MAC derived via `11_fix_wifi_mac`; radios disabled by default on first boot |
| **Cellular & eSIM** | Quectel RM520N-GL 5G modem (USB 3.0 `5 Gbps`, ECM/QMI/MBIM/NCM + AT) | Live `USIM 1` (physical SIM) & `USIM 2` (eUICC detected via reversible diagnostic); `AT+CCHO`/`CGLA`/`CSIM` + `lpac` |
| **Storage** | 8 GB single-slot 5-partition GPT eMMC (`008G30` / `008G70`, `7,818,182,656 B`) | `p4 kernel` (32 MiB hard ceiling) + `p5 rootfs` (SquashFS + F2FS `/overlay`); `boot0`/`boot1`/`GPT`/`p1..p3` strictly untouched |
| **Thermal & Fan** | 2-pin PWM fan (`pwmfan`, no tachometer) + CPU, PHY (`RTL8221B`), Wi-Fi (`mt76`), and modem temp sensors | Single-authority coordinated cooling + independent `h5000m-thermal-guard` (`>= 75°C -> 100% PWM`); reports no-RPM sensor honestly |
| **Buttons & LEDs** | `wps` (GPIO 0), `reset` (GPIO 1), `wlan-2ghz` (GPIO 3), `wlan-5ghz` (GPIO 4) | WPS single `1–5s` press for direct-Ethernet setup; Reset `>= 10s` for persistent factory reset; LED night schedule |

---

## 4. Feature Overview

The offline Web UI serves 13 lazy-loaded views with complete **Vietnamese (`vi`)** and **English (`en`)** localization and dark/light themes:

- **Dashboard (`/dashboard`):** Live system telemetry via WebSocket + REST, accurate `/proc/meminfo` memory breakdown (`Available` vs `Used` vs `Free`/cache/slab), thermal/fan control summary, NTP sync state, and uplink health.
- **Network Topology (`/topology`) & Connected Clients (`/clients`):** Live visual WAN/5G/LAN/Wi-Fi topology, DHCP leases, client blocking, and Wake-on-LAN.
- **Network & WAN (`/network`):** Dual-WAN Ethernet (`wan`/`wan6`) + 5G Cellular (`modem`/`modem6`) automatic failover/failback (zero-flash RAM route switching), DHCP/DNS, SQM CAKE QoS, DDNS (SSRF-hardened HTTPS), and UPnP (`miniupnpd-nftables`, disabled by default).
- **Wi-Fi 6/7 (`/wifi`):** 2.4 GHz (20/40 MHz) & 5 GHz (20/40/80/160 MHz EHT160), IEEE 802.11h DFS with occupied-bandwidth validation, Wi-Fi 7 MLO (`802.11be`), Guest Wi-Fi with VLAN/firewall isolation, per-band IP distribution mode (`IPv4`, `IPv6`, `IPv4/IPv6 Dual Stack` with isolated `wlan_2g`/`wlan_5g` bridges preserving `br-lan`), WPA2/WPA3-SAE + PMF, channel survey, QR sharing, and scheduling.
- **5G Cellular (`/cellular`) & SIM/eSIM (`/sim-esim`):** Modem registration, NR5G-NSA/LTE band telemetry, cell locking, APN/PDP/quota configuration, SMS inbox/forwarding, USSD, device-vs-slot eSIM status, reversible `USIM 2` diagnostic probe with automatic slot restoration, offline GSMA SGP.22 QR decoding (local Web Worker), and SM-DP+ profile actions.
- **Security (`/firewall`) & VPN (`/wireguard`):** `firewall4`/`nftables` zones, port forwarding, Encrypted DNS (DoH via `https-dns-proxy`), DNS blocklist & SafeSearch, and WireGuard VPN peers/keys.
- **Hardware & Thermal (`/hardware`) & Acceleration (`/acceleration`):** Hardware compatibility matrix, interactive fan curves, eMMC health/wear monitoring, USB storage management, LED night mode, and 5 kernel-verified acceleration features (`nftables_flow_offloading`, `mt7987_ppe_hw_offload`, `mt76_wed_wifi_offload`, `tcp_bbr`, `safexcel_crypto_engine`).
- **Diagnostics (`/diagnostics`) & Administration (`/admin`):** Ping/traceroute/DNS/runtime diagnostics, audit logs, SSH key-only management (disabled by default), encrypted Schema v2 (`AES-256-GCM` + Argon2id) configuration backup/restore, dual-signed Sysupgrade, and factory reset.

---

## 5. Architecture

```text
Browser (HTTPS TLS 1.3 :443, WSS /api/v1/ws/telemetry, HTTP :80 -> 308)
   │
   ▼
h5000m-api  (unprivileged uid/gid 450 inside procd/ujail, CAP_NET_BIND_SERVICE only)
   │  Serves React 19 SPA (/usr/share/h5000m-ui/) + REST/WS API + Argon2id/RBAC/CSRF
   │  Length-prefixed typed JSON over /run/h5000m/sysd.sock (0660, SO_PEERCRED)
   ▼
h5000m-sysd (privileged root daemon, zero arbitrary shell, ConfigTxnManager 60s rollback)
   ├── h5000m-hal  ──► Linux 6.12.103 (/sys, /proc, netlink, ubus, uci, iw, tc, AT serial)
   ├── lpac        ──► Subprocess eUICC APDU/HTTPS (pinned TLS, SSRF-blocked)
   └── Heartbeat   ──► /run/h5000m/thermal.heartbeat ◄── h5000m-thermal-guard (fail-safe PWM 255)
```

### Public Repository & Distribution

This repository distributes documentation, signed firmware binaries, verification metadata and applicable open-source materials. Independently owned proprietary first-party source is maintained separately. Source archives generated automatically by GitHub describe the public repository at its release tag; they are not necessarily the complete corresponding source for the firmware.

---

## 6. Downloads & Source Availability

See the [official GitHub release](https://github.com/nemoforge/hiveton-h5000m-firmware/releases/tag/v1.0.0-r13.2.3) for firmware images and companion assets. See [LICENSE.md](LICENSE.md) and [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) for the scope of proprietary licensing, prior rights, and open-source obligations. The available GPL modification archive and lpac source package do not by themselves establish complete corresponding-source compliance for all shipped components. Outstanding source and binary redistribution obligations must be resolved before public binary distribution.

---

## 7. Installation, Upgrade & Recovery

> **Warning — Single-Slot GPT Storage:** The Hiveton H5000M uses a single-slot 5-partition GPT eMMC layout (`p4 kernel`, `p5 rootfs`) with no A/B rollback. Always keep a verified stock eMMC backup before flashing persistent firmware, use reliable power (UPS preferred), and **never** modify `boot0`, `boot1`, `GPT`, `p1 u-boot-env`, `p2 factory`, or `p3 fip`.

### Ephemeral RAMBoot (Recommended First — Zero eMMC Writes)
1. Connect Ethernet to **Port 1 (`eth1` — WAN/Failsafe)** and assign static IP `192.168.1.100/24` on your computer.
2. Enter U-Boot Web Failsafe (hold **Reset >= 3 s** on power-on, or select `Start Web failsafe` via 3.3V UART0) and verify `http://192.168.1.1/version`.
3. Open `http://192.168.1.1/initramfs.html` (**LOAD INITRAMFS**), upload `*-initramfs-rust-ui.bin`, confirm Size `50128264` and MD5 `2c9cf710343229710320a0f49201a3ca`, and click **Boot**.
4. Move Ethernet to **Port 0 (`eth0` — LAN)** with DHCP enabled and open `https://192.168.1.1/`. Persistent write operations are blocked in RAMBoot; zero eMMC writes were observed in the documented test scope.

### Clean Persistent Installation via U-Boot Web Failsafe (Recommended Initial Install / Major Migration)
1. Enter U-Boot Web Failsafe on `eth1` (`192.168.1.100/24`) and verify `/version`.
2. Open **`http://192.168.1.1/index.html`** (`FIRMWARE UPDATE` — never use `uboot.html`, `bl2.html`, `gpt.html`, or `simg.html`).
3. Upload `*-squashfs-sysupgrade.bin`, verify **Size `21955398`** and **MD5 `043bc31c12c5b64da5ac1d624cdd8e0a`**, then click **Update** and wait 60–120 s without removing power.
   - U-Boot `BL33` writes `root` to `p5`, zeros `512 KiB` after SquashFS (guaranteeing a clean F2FS `/overlay` migration), writes `kernel` to `p4` with readback verification, and leaves `boot0`/`boot1`/`GPT`/`p1..p3` untouched.
4. Move Ethernet to **`eth0` (LAN)** with DHCP and open `https://192.168.1.1/`.

### Stock LuCI / HiGoROS Migration (Not Live-Verified)

Static analysis indicates conditional compatibility with stock LuCI and the inspected HiGoROS version. Vendor signature enforcement may reject the project signing key. These paths are not physically verified for this release. Do not force an upgrade or bypass validation. Use U-Boot Web Recovery if rejected.

### First-Boot Admin Setup (Zero Hardcoded Passwords)
- **Channel 1 — Single Physical WPS Press (`direct_eth_wps_v3`, No UART):** Connect **one computer directly to `eth0`** (point-to-point cable, no switch/other LAN hosts). Open `https://192.168.1.1/`, verify the self-signed TLS fingerprint, click **Start WPS Confirmation**, then press and hold the physical **WPS button for 1–5 seconds** (1–3 s recommended) and release within 120 s. Create your Admin account (minimum 12 characters with upper, lower, and digit).
- **Channel 2 — Local 3.3V UART0 Console Token:** On first boot, `h5000m-sysd` prints a single-use 128-bit CSPRNG token (30-minute TTL) to `/dev/console` (`115200 8N1`). Switch to the **UART Token** tab in the Setup UI.

### Subsequent Persistent Upgrades (Web UI Sysupgrade — Implemented, Live Migration Pending)
1. In **Administration**, download an off-device **Encrypted Schema v2 (`.h5bk`) backup** first *(router-side pre-upgrade snapshots live in volatile `/tmp` and do not survive reboot)*.
2. Upload both `*-squashfs-sysupgrade.bin` and its detached `*.bin.sig`, verify SHA-256, choose keep-config or clean flash (`-n`), enter confirmation phrase `UPGRADE-H5000M` + Admin password, and wait 60–120 s.

### Implementation vs. Live-Verification Status

| Area | Implemented & Offline-Verified | Live Hardware-Verified (the test unit) |
|---|---|---|
| Core OS, Rust API/Sysd/Thermal Guard, 35/35 Web UI, TLS 1.3, RBAC, CSRF, WS revocation | Yes | **LIVE PASS** (RAMBoot) |
| Dual-WAN Ethernet + 5G Failover/Failback, SQM CAKE, WireGuard, Encrypted DNS, 24h Soak | Yes | **LIVE PASS** (R12.2 baseline); `R13.2.3-final` inherits unchanged datapath |
| 5/5 Acceleration Identities & Kernel Telemetry Probes | Yes | **LIVE PASS** (identities & idle probes); active offload counters under traffic **Pending** |
| eSIM Device-vs-Slot Schema & Reversible `USIM 2` eUICC Detection + Auto-Restore | Yes | **LIVE PASS** (detection + auto-restore); profile download/enable/delete **Pending separate auth** |
| Wi-Fi 7 CalFree Enablement, IP Distribution Modes & 160 MHz / DFS Config Validation | Yes | **Automated Non-RF Config & `br-lan` Isolation: LIVE PASS** · **Owner-Confirmed Manual Live Wi-Fi RF, 160 MHz & MLO: PASS (manual acceptance)** · Automated scripted RF/DFS CAC/throughput suite: **Not yet executed** |
| Persistent eMMC Deployment (`R13.2.3-final`) | Yes | **Controlled pilot authorized on the test unit only**; owner-reported eMMC flash; automated post-flash verification pending |

### Emergency Recovery
- **60-Second Auto-Rollback:** Unconfirmed LAN/WAN/Firewall/Wi-Fi transactions automatically revert after 60 s.
- **Factory Reset:** Hold physical **Reset >= 10 s** (persistent mode only) or use **Administration -> Factory Reset** (`RESET-H5000M`).
- **U-Boot Web Failsafe (`eth1`):** Hold **Reset >= 3 s** on power-on, connect `eth1` (`192.168.1.100/24`), and flash a verified sysupgrade or stock recovery image at `http://192.168.1.1/index.html`.
- **3.3V UART0 Console (`115200 8N1`, no flow control):** Provides U-Boot (`MT7987>`) and Linux console access. Note: on the test unit (`U-Boot 2025.07 May 14 2026`), use `reset` or `bootmenu` rather than bare `boot` from `MT7987>`.

---

## 8. Safety & Known Limitations

1. **Dedicated Dual-Band Wi-Fi Antennas Required :** Keep Wi-Fi RF disabled until proper 2.4/5 GHz Wi-Fi antennas are installed. External antenna gain is not hardware-measurable (`antenna_gain_verified=false`; conducted TX power is capped to `min(regdb_eirp - declared_gain_dbi, 20 dBm)`, default 5 dBi planning margin). No commercial FCC/CE/VN-MIC/SRRC certification is claimed.
2. **5 GHz 160 MHz & Foreground DFS CAC:** Live `mt7996e` capability reporting on the test unit confirms `background_radar_supported = false`. Enabling 5 GHz 160 MHz or DFS channels executes mandatory **foreground IEEE 802.11h CAC** (~60 s, up to 600 s on weather radar channels) during which the 5 GHz SSID is temporarily offline.
3. **IPv6 Uplink Dependency:** Wi-Fi `IPv6`-only mode provides global IPv6 Internet only when the active WAN (`wan6`) or 5G (`modem6`) uplink supplies a global unicast prefix/route; otherwise clients receive local addresses only and the UI reports `wan_ipv6_scope` truthfully.
4. **Traffic-Dependent Acceleration Verification:** `nftables_flow_offloading`, `mt7987_ppe_hw_offload` (`flow_offloading_hw=0` by default pending controlled `eth0 <-> eth1` benchmarks), `mt76_wed_wifi_offload` (WED disabled by default), and `safexcel_crypto_engine` require eligible live traffic to transition from `no_traffic`/`inactive` to `verified`.
5. **TCP BBR `INET_DIAG` Telemetry Limitation :** `tcp_bbr.ko` and `sysctl net.ipv4.tcp_congestion_control = bbr` operate normally, but `CONFIG_INET_DIAG=m` / `CONFIG_INET_TCP_DIAG=m` are compiled as loadable modules and optional `kmod-inet-diag` is absent from the 227-APK manifest. `/acceleration` therefore reports `tcp_bbr = unverifiable (inet_diag_unavailable)` honestly until `kmod-inet-diag` is added in a future release.
6. **eSIM Profile Management:** Reversible `USIM 2` eUICC discovery and automatic restoration to `USIM 1` are live-verified on the test unit, while active `USIM 2` profile download, enable, disable, and delete remain pending separate owner authorization.
7. **Hardware Variants & Untested Restoration:** Hardware and eMMC layouts may differ between units. Destructive full-raw eMMC restoration remains untested on physical hardware.
8. **Offline Supply-Chain Tooling:** `npm audit --omit=dev --offline` passes with 0 vulnerabilities; `cargo-audit` requires an online RustSec database or CI environment.

---

## 9. Maintenance & Feedback

The project is maintained by DINH DUC LOC (nemoforge). Report general issues using the repository issue tracker; report security vulnerabilities privately as described in [SECURITY.md](SECURITY.md). Do not include private device identifiers or credentials.

---

## 10. Licensing, Intellectual Property & Privacy Transparency

- **First-Party Proprietary End-User License & IP Protection:** Independently owned first-party components (Rust backend, React frontend, UI assets, scripts, documentation, and original project branding) are governed by **[`LICENSE.md`](LICENSE.md)** (**Free to Use — Non-Commercial — Proprietary — All Rights Reserved**, bilingual English/Vietnamese). First-party Cargo (`license-file = "../LICENSE.md"`, `publish = false`), OpenWrt package (`PKG_LICENSE:=LicenseRef-H5000M-Proprietary`), and future SBOM metadata are aligned with `LICENSE.md` without retroactively revoking any prior validly granted rights; the copyright holder is identified in `LICENSE.md` Section 1 as DINH DUC LOC (developer identity: nemoforge).
- **Third-Party Open-Source License Precedence:** Nothing in `LICENSE.md` restricts or overrides upstream open-source rights (`GPL-2.0-only` Linux kernel & ImmortalWrt, `AGPL-3.0-only` §13 / `LGPL-2.1-only` / `MIT` `lpac` with corresponding source ready locally in `third_party_sources/lpac-v2.3.0.tar.gz` + `patches/lpac-v2.3.0-h5000m-tls.patch` + `scripts/build-lpac-aarch64.sh`, `ISC` `wireless-regdb-2026.09.03`, `Apache-2.0` `jsqr@1.4.0`, and unmodified MediaTek/Ralink binary firmware blobs). Prior to any public binary release, GPL-2.0 §3(a)/(b) corresponding source/written offer for Linux/ImmortalWrt and MediaTek firmware redistribution terms must be finalized (see **[`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md)**).
- **Architecture, Security & Privacy Transparency:** See **[`STRUCTURE.md`](STRUCTURE.md)** for the complete component architecture, 6 data-flow diagrams, 22-category local data inventory, external network communication register, and evidence-backed privacy/security verification findings. Privacy conclusions are strictly bounded to inspected source (`d8573f4`), packaged `R13.2.3-final` images, and verified runtime scope (**live WAN packet capture (`pcap`) remains untested**).
