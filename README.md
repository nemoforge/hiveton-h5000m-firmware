# Hiveton H5000M Custom Rust Firmware

Clean-room, zero-LuCI custom firmware for the **Hiveton H5000M** 5G + Wi-Fi 7 router (**MediaTek MT7987A / MT7992 + MT7976C / Quectel RM520N-GL**), built on **ImmortalWrt 25.12.2 (Linux 6.12.103)** with a privilege-separated **Rust** control plane and an offline **React 19 + TypeScript** Web UI.

---

## 1. Project Overview

### Purpose & Design Philosophy
The stock Hiveton H5000M firmware ships with proprietary vendor daemons (`HiGoROS`), closed kernel modules (`mt_wifi.ko`), legacy LuCI/uhttpd web stacks, and weak default security posture. This project replaces the entire management stack with an auditable, clean-room architecture built on open upstream Linux `6.12` drivers and Rust:

- **Privilege-separated Rust control plane:** An unprivileged LAN-only HTTPS server (`h5000m-api`) running inside OpenWrt `procd`/`ujail` communicates with a privileged hardware/system daemon (`h5000m-sysd`) exclusively over a typed Unix Domain Socket (`SO_PEERCRED` + allowlisted JSON enum — zero arbitrary shell execution).
- **Independent thermal fail-safe:** A standalone minimal watchdog (`h5000m-thermal-guard`) monitors `h5000m-sysd`'s monotonic heartbeat and forces `100%` PWM fan speed (`pwm1=255`) + kernel `step_wise` fallback on crash, hang, or over-temperature.
- **Zero bloat / 100% offline:** Zero LuCI, zero `uhttpd`, zero `HiGoROS` runtime dependency, zero external CDN/font links, and zero Node.js runtime on the router.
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
| **Live Acceptance Status (`H5000M-A`)** | **Automated Non-RF/Config/USIM 2/Safety: LIVE PASS (`9/9`)** · **Owner-Confirmed Manual Wi-Fi RF, 160 MHz & MLO: PASS (manual acceptance)** · Automated scripted RF/DFS CAC/throughput, IPv6 client, traffic-based acceleration & eSIM profile ops: **Not yet automated / Pending** |
| **Deployment Status** | **Gate C Controlled Production Pilot Authorized on `H5000M-A` Only** (owner-confirmed eMMC flash; automated post-flash persistent verification script ready at `scripts/verify-persistent-pilot.py`; `H5000M-B` excluded) |
| **General Availability (GA)** | **NOT APPROVED (`NOT_GA`)** |

### Official Signed Artifacts (`dist/`)

#### 1. Ephemeral RAMBoot FIT Image (Zero eMMC Writes)
- **Path:** `dist/r13.2.3-final-ramboot-initramfs/immortalwrt-25.12.2-mediatek-filogic-hiveton_h5000m-initramfs-rust-ui.bin`
- **Signature:** `dist/r13.2.3-final-ramboot-initramfs/immortalwrt-25.12.2-mediatek-filogic-hiveton_h5000m-initramfs-rust-ui.bin.sig`
- **Size:** `50,128,264` bytes (`0x02fce588`)
- **MD5:** `2c9cf710343229710320a0f49201a3ca`
- **SHA-256:** `6ae86da700639967aa8b30cd1b75df7abc36052476c919b850a5755418b058d0`

#### 2. Persistent Sysupgrade Image
- **Path:** `dist/r13.2.3-final-custom-firmware/immortalwrt-25.12.2-mediatek-filogic-hiveton_h5000m-squashfs-sysupgrade.bin`
- **Signature:** `dist/r13.2.3-final-custom-firmware/immortalwrt-25.12.2-mediatek-filogic-hiveton_h5000m-squashfs-sysupgrade.bin.sig`
- **Size:** `21,955,398` bytes (`0x014f0346`)
- **MD5:** `043bc31c12c5b64da5ac1d624cdd8e0a`
- **SHA-256:** `02741762496e8677f4d12fb7be05517b6b115e0da545d1022d907de86966ea63`
- **Companion Release Files:** `SHA256SUMS.txt`, `build-provenance.json`, `sbom-cyclonedx.json`, `immortalwrt-25.12.2-mediatek-filogic-hiveton_h5000m.manifest`, `THIRD_PARTY_LICENSES.md`.

### Offline Checksum & Signature Verification

```bash
# Verify SHA-256 manifests
(cd dist/r13.2.3-final-custom-firmware && sha256sum -c SHA256SUMS.txt)
(cd dist/r13.2.3-final-ramboot-initramfs && sha256sum -c SHA256SUMS.txt)

# Run full 8-gate offline image & dual-layer signature verification (fwtool/ucert + Ed25519)
bash scripts/verify-firmware-offline.sh \
  dist/r13.2.3-final-custom-firmware/immortalwrt-25.12.2-mediatek-filogic-hiveton_h5000m-squashfs-sysupgrade.bin \
  dist/r13.2.3-final-custom-firmware/immortalwrt-25.12.2-mediatek-filogic-hiveton_h5000m.manifest \
  dist/r13.2.3-final-custom-firmware/immortalwrt-25.12.2-mediatek-filogic-hiveton_h5000m-squashfs-sysupgrade.bin.sig \
  overlay/etc/h5000m/firmware.pub
```

Project Ed25519 public verification key (`overlay/etc/h5000m/firmware.pub`, usign key ID `f06ed19d44db1a83`):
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

### Repository Structure

```text
h5000m-firmware/
├── README.md                     # Project overview, portable setup, build, installation, safety & licensing
├── AGENTS.md                     # AI coding agent technical operating manual
├── LICENSE.md                    # Bilingual (EN/VI) proprietary EULA, IP protection & third-party precedence
├── STRUCTURE.md                  # Firmware architecture, security boundaries, data flow & privacy transparency
├── THIRD_PARTY_LICENSES.md       # Third-party OSS licenses, AGPL-3.0 §13 & MediaTek binary firmware notices
├── PLATFORM_LOCK.json            # Pinned ImmortalWrt 25.12.2 / Linux 6.12.103 / ImageBuilder lock
├── backend/                      # Rust workspace (5 crates: api, sysd, hal, protocol, thermal-guard)
├── frontend/                     # React 19 + TypeScript + Tailwind Web UI + mock/live dev plugins
├── overlay/                      # Rootfs overlay (init.d, hotplug, rc.button, uci-defaults, regulatory.db, lpac)
├── openwrt-packages/             # OpenWrt package Makefiles (h5000m-{api,sysd,ui,base-config})
├── patches/                      # Preinit eth0 patch, F-021 musl/ucode backports, lpac TLS/AT patch
├── configs/                      # Active package lists, 227-APK SHA-256 pins, Zero-LuCI repos, regdb provenance
├── third_party_sources/          # Cached upstream lpac-v2.3.0.tar.gz (AGPL-3.0 §13 corresponding source)
├── scripts/                      # Portable WSL2/Ubuntu bootstrap, export/import migration, env validator & single build entry point
│   ├── setup-wsl.ps1             # Windows PowerShell 5.1 non-destructive WSL2 + Ubuntu bootstrap
│   ├── setup-dev.sh              # Idempotent Ubuntu dev bootstrap (essential / full / test)
│   ├── check-env.sh              # Read-only PASS/WARNING/FAIL environment validator
│   ├── export-project.sh         # Portable project export (development, offline, private, history, complete)
│   ├── import-project.sh         # Verified project import (checksum/AEAD/path-safety checks + check-env)
│   ├── dependencies.lock.json    # Machine-readable host & toolchain dependency lock
│   ├── build-firmware.sh         # Single authoritative firmware build entry point (signed or --unsigned)
│   └── ...                       # Rust/frontend/lpac builders, SBOM, ucert, offline & pilot verifiers
├── tests/                        # Reusable artifact, SBOM, packaging repro, WS security & Playwright suites
└── dist/                         # Official R13.2.3-final release artifacts (gitignored)
    ├── r13.2.3-final-custom-firmware/
    └── r13.2.3-final-ramboot-initramfs/
```

---

## 6. Portable Development Environment & Build Instructions

Exact verified versions, lockfile references, and external checksums are tracked in **[`scripts/dependencies.lock.json`](scripts/dependencies.lock.json)** and **[`PLATFORM_LOCK.json`](PLATFORM_LOCK.json)**.

### Supported Host OS & Hardware Requirements
- **Windows Host (Recommended):** Windows 10 (build `>= 19041`) or Windows 11 x64 with hardware virtualization (Intel VT-x / AMD-V), Windows PowerShell `5.1+`, and **WSL2**.
- **Linux Environment:** **Ubuntu 24.04 LTS** or **Ubuntu 26.04 LTS** (`x86_64`) inside WSL2 (or native Linux `x86_64`). Reference workstation verified on Ubuntu `26.04.1 LTS`, WSL2 kernel `6.18.58.1`, Rust `1.100.1`, Node `v26.13.1`, Python `3.14.3`.
- **Resources:** Minimum `4 GiB` RAM / `12 GiB` free Linux ext4 disk; recommended `8+ GiB` RAM, `4+` CPU cores, and `25+ GiB` free Linux ext4 disk.
- **Critical Filesystem Rule:** Always clone and build inside the **native Linux ext4 filesystem** (e.g., `~/projects/h5000m-firmware`) — **never** under `/mnt/c/` (Windows DRVFS breaks Linux permissions and severely degrades OpenWrt/Rust build performance).

### Step 1 — Fresh Windows & WSL2 Setup (PowerShell 5.1)
From Windows PowerShell (non-destructive; preserves all existing WSL distributions and never disables Windows security):

```powershell
# Read-only audit of Windows build, virtualization, WSL2, and existing distributions
powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts\setup-wsl.ps1 -CheckOnly

# Enable required Windows features (run in Administrator PowerShell only if WSL2 is not yet active)
powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts\setup-wsl.ps1 -EnableFeatures -DistroName Ubuntu-24.04

# Optional custom installation path (where supported by your WSL version)
powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts\setup-wsl.ps1 -DistroName Ubuntu-24.04 -InstallLocation D:\WSL\Ubuntu-24.04
```

If Windows requests a restart after enabling `Microsoft-Windows-Subsystem-Linux` / `VirtualMachinePlatform`, reboot and re-run `scripts\setup-wsl.ps1 -DistroName Ubuntu-24.04`.

### Step 2 — Clone Repository on Linux ext4 & Bootstrap Ubuntu Environment
Open your WSL2 Ubuntu terminal (`wsl -d Ubuntu-24.04`) and run:

```bash
mkdir -p "$HOME/projects" && cd "$HOME/projects"
git clone <REPO_URL> h5000m-firmware
cd h5000m-firmware

# 1. Essential build tools (Rust + aarch64-unknown-linux-musl, Node.js, Python3+cryptography, AArch64 GCC, packaging tools)
bash scripts/setup-dev.sh --mode essential

# 2. Full environment + pinned ImmortalWrt v25.12.2 source & SHA-256-verified official ImageBuilder
bash scripts/setup-dev.sh --mode full --prepare-upstream

# 3. Optional QEMU AArch64, Bubblewrap, and Playwright browser testing tools
bash scripts/setup-dev.sh --mode test --install-playwright
```

*(Pass `--dry-run` to preview every action before installing. `setup-dev.sh` never runs as root directly, never creates private signing keys, and never builds or flashes firmware automatically.)*

### Step 3 — Validate Environment

```bash
bash scripts/check-env.sh --mode essential
# Or check full / test readiness (add --require-signing-keys only when preparing signed releases):
bash scripts/check-env.sh --mode full
```

### Step 4 — Build Firmware (Single Authoritative Entry Point)

```bash
# Run Rust & Frontend unit/lint quality gates
(cd backend && cargo fmt --all -- --check && cargo clippy --workspace --all-targets --offline -- -D warnings && cargo test --workspace --offline -- --test-threads=1)
(cd frontend && npx tsc --noEmit && npm test -- --run)

# Unsigned developer test build on a clean workstation (NO private signing keys required; outputs to dist/dev-unsigned-*)
# IMPORTANT: OFFLINE_PINNED_ONLY=0 produces an unpinned developer test build — it is NOT equivalent
# to the validated official 227-APK reproducible release build!
bash scripts/build-firmware.sh --full --unsigned

# Signed official reproducible release build (requires authorized keys + all 227/227 SHA-256-pinned APKs
# including the 13 locally compiled F-021 musl/ucode APKs; OFFLINE_PINNED_ONLY=1 default)
SOURCE_DATE_EPOCH="$(git log -1 --format=%ct)" bash scripts/build-firmware.sh --full
```

*(Optional `lpac` rebuild from cached `third_party_sources/lpac-v2.3.0.tar.gz`: `bash scripts/build-lpac-aarch64.sh` with `TC` pointing to the ImmortalWrt AArch64 musl GCC 14.3.0 toolchain.)*

> **Honest Reproducibility Boundary:** Dual-umask (`022` vs `077`) byte-for-byte reproducibility of Sysupgrade and RAMBoot FIT images is verified on the reference workstation (`Ubuntu 26.04.1` / `Rust 1.100.1` / `227` pinned APKs). Clean-workstation cross-host bit-for-bit reproducibility across different Ubuntu/Rust releases has not yet been independently tested.

### Frontend Local Development Modes (No Hardware Required for Mock Mode)

```bash
cd frontend
npm run dev:mock         # Full Vite HMR against realistic mocked H5000M APIs (all 13 views)
npm run dev:fetch-cert   # Fetch & pin live router TLS cert to frontend/.dev-router-cert.pem
npm run dev:live         # Vite HMR proxied to https://192.168.1.1 (read-only guard by default)
```

### Portable Project Export, Workstation Migration & Disaster Recovery

Use **`scripts/export-project.sh`** and **`scripts/import-project.sh`** to migrate the entire project to a new Windows/WSL2 computer (even offline with **zero Git remote configured**) without manually tracking hidden directories, ignored dependencies, signing keys, or recovery backups.

#### Choosing an Export Profile

| Profile | Contents | Secrets Included? | Typical Use |
|---|---|---|---|
| `development` | Verified Git bundle (`main` + `v1.0.0-r13.2.3-final`), official signed `R13.2.3-final` `dist/` images + signatures/SBOM, and all **13** locally compiled patched F-021 APKs + SHA-256 manifests | **No (0 private keys)** | Lightweight migration; run `setup-dev.sh --mode full --prepare-upstream` on the new host |
| `offline` | Everything in `development` **plus** official ImageBuilder tarball (`1.0 GB`), all **227/227** SHA-256-pinned ImmortalWrt APKs, `upstream/immortalwrt` (`v25.12.2`), and the AArch64 musl GCC 14.3.0 toolchain for `lpac` rebuilds | **No (0 private keys)** | Air-gapped / fully reproducible 227-APK official rebuild migration |
| `private` | **Authenticated-encrypted (`H5ENC01`, AES-256-GCM + PBKDF2-HMAC-SHA256 600k)** archive of `.local-private/` (production signing keys, backup decryption key, `H5000M-A` Gate C encrypted complete backup bundle, `H5000M-B` Gate A1 partition backup, stock recovery images) | **Yes (encrypted)** | Owner-only signing identity & hardware recovery transfer |
| `history` | **Authenticated-encrypted (`H5ENC01`, AES-256-GCM)** archive of external historical reports (`01..103`), evidence JSONs, and audit records (`$H5000M_ARCHIVE_DIR`) | **Yes (encrypted)** | Optional audit & historical research preservation |
| `complete` | Separates `offline` (`public-dev/`), `private` (`private-encrypted/`), and `history` (`history-encrypted/`) with independent manifests & SHA-256 lists | **Separated** | Complete single-command workstation migration & backup |

#### Step-by-Step Migration to a New Windows / WSL2 Computer

1. **Export on the Source Workstation (choose a destination outside the repository):**
   ```bash
   # Lightweight non-secret development export (~48 MiB compressed)
   bash scripts/export-project.sh --profile development --dest "$HOME/h5000m-export-dev"

   # Full offline build + encrypted private + encrypted history export (prompts securely for passphrase)
   bash scripts/export-project.sh --profile complete --dest "$HOME/h5000m-export-complete"
   ```
   - Never pass encryption passphrases via CLI arguments and **never store the decryption passphrase beside the encrypted archive** (keep it in an offline password manager or physical vault).
   - Never upload `private-encrypted/` or `history-encrypted/` to public cloud or Git hosting. Any future Git remote (if ever created by the owner) should remain **private by default**.

2. **Prepare the New Windows Computer & Install WSL2:**
   - Copy the export folder onto the new machine (e.g., via encrypted external SSD/USB).
   - Run `scripts\setup-wsl.ps1` in Windows PowerShell 5.1 (see Step 1 above) to verify/enable WSL2 and install Ubuntu 24.04/26.04 LTS.

3. **Import Development (or Offline) Assets onto Native Linux ext4:**
   ```bash
   # Copy export into WSL2 Linux filesystem or reference it from /mnt/<drive>, then import onto Linux ext4:
   bash /path/to/export/import-project.sh --src /path/to/export --dest "$HOME/projects/h5000m-firmware"
   # (Or if cloning scripts first: bash scripts/import-project.sh --src <EXPORT_DIR> --dest "$HOME/projects/h5000m-firmware")
   ```
   - `import-project.sh` verifies `SHA256SUMS.txt` and `MANIFEST.json`, rejects unsafe tar paths/symlinks, refuses `/mnt/c/` targets, restores full Git history (`main` + `v1.0.0-r13.2.3-final`), verifies both official `R13.2.3-final` firmware SHA-256 hashes + Ed25519 signatures, restores all 13 F-021 APKs (and all 227 pinned APKs + ImageBuilder + `upstream/` + `lpac` toolchain if importing `offline`/`complete`), and runs `scripts/check-env.sh`.
   - Without `--authorize-private-restore`, production signing keys are **not** required or restored; you can immediately develop, test, and run `--unsigned` developer builds.

4. **Restore Private Signing & Recovery Assets Securely (Owner Only, Explicit Authorization):**
   ```bash
   bash "$HOME/projects/h5000m-firmware/scripts/import-project.sh" \
     --src /path/to/export/private-encrypted \
     --dest "$HOME/projects/h5000m-firmware" \
     --authorize-private-restore
   ```
   - Prompts for the passphrase via hidden terminal input, verifies the AES-256-GCM authentication tag before extraction, restores `.local-private/` with strict `0700`/`0600`/`0400` permissions, verifies the signing public key matches `overlay/etc/h5000m/firmware.pub`, and **never** auto-generates replacement signing keys.
   - To restore historical reports separately outside Git: pass `--restore-history "$HOME/h5000m-research-archive"`.

5. **Bootstrap Host Packages, Validate & Resume Development:**
   ```bash
   cd "$HOME/projects/h5000m-firmware"
   bash scripts/setup-dev.sh --mode full --prepare-upstream   # Skip --prepare-upstream if imported from 'offline'/'complete'
   (cd frontend && npm ci)
   bash scripts/check-env.sh --mode full                      # Add --require-signing-keys if private assets were restored
   ```

> **Honest Disaster-Recovery Inventory (`.local-private/`, `~480 MB`):** Contains production Ed25519/`usign`/`ucert` signing keys, backup decryption key, stock recovery images (`immortalwrt-hiveton-h5000m-20251231.bin`, `HiGoROS-H5000M.bin`), the **stream-verified `H5000M-A` Gate C encrypted complete backup bundle** (`177,753,376 B`, SHA-256 `235b9391...`, containing both the exact `7,818,182,656 B` raw eMMC user-area image `68f317dc...` and all `27/27` Gate A1 files), and the **`H5000M-B` `33/33`-verified Gate A1 partition backup** (`boot0`, `boot1`, GPT, `u-boot-env`, `factory`, `fip`, `kernel`, `rom_squashfs`, `config_backup_sysupgrade.tar.gz`). **Confirmed Missing Assets (Recovery Limitation):** The monolithic `7.82 GB` raw eMMC user-area image for `H5000M-B` (`23de088f...`, covering raw `F2FS /overlay` blocks) and the pre-built signed `R12.2 Final` fallback sysupgrade (`e75cb196...`) are no longer present on this workstation (removed during earlier cleanup of `~/h5000m-backups-private`). Keep an independent off-device copy of the encrypted `private` export and store its decryption passphrase separately.

---

## 7. Installation, Upgrade & Recovery

> **Warning — Single-Slot GPT Storage:** The Hiveton H5000M uses a single-slot 5-partition GPT eMMC layout (`p4 kernel`, `p5 rootfs`) with no A/B rollback. Always keep a verified stock eMMC backup before flashing persistent firmware, use reliable power (UPS preferred), and **never** modify `boot0`, `boot1`, `GPT`, `p1 u-boot-env`, `p2 factory`, or `p3 fip`.

### Ephemeral RAMBoot (Recommended First — Zero eMMC Writes)
1. Connect Ethernet to **Port 1 (`eth1` — WAN/Failsafe)** and assign static IP `192.168.1.100/24` on your computer.
2. Enter U-Boot Web Failsafe (hold **Reset >= 3 s** on power-on, or select `Start Web failsafe` via 3.3V UART0) and verify `http://192.168.1.1/version`.
3. Open `http://192.168.1.1/initramfs.html` (**LOAD INITRAMFS**), upload `*-initramfs-rust-ui.bin`, confirm Size `50128264` and MD5 `2c9cf710343229710320a0f49201a3ca`, and click **Boot**.
4. Move Ethernet to **Port 0 (`eth0` — LAN)** with DHCP enabled and open `https://192.168.1.1/`. All eMMC writes remain hard-blocked (`0` sectors written).

### Clean Persistent Installation via U-Boot Web Failsafe (Recommended Initial Install / Major Migration)
1. Enter U-Boot Web Failsafe on `eth1` (`192.168.1.100/24`) and verify `/version`.
2. Open **`http://192.168.1.1/index.html`** (`FIRMWARE UPDATE` — never use `uboot.html`, `bl2.html`, `gpt.html`, or `simg.html`).
3. Upload `*-squashfs-sysupgrade.bin`, verify **Size `21955398`** and **MD5 `043bc31c12c5b64da5ac1d624cdd8e0a`**, then click **Update** and wait 60–120 s without removing power.
   - U-Boot `BL33` writes `root` to `p5`, zeros `512 KiB` after SquashFS (guaranteeing a clean F2FS `/overlay` migration), writes `kernel` to `p4` with readback verification, and leaves `boot0`/`boot1`/`GPT`/`p1..p3` untouched.
4. Move Ethernet to **`eth0` (LAN)** with DHCP and open `https://192.168.1.1/`.

### First-Boot Admin Setup (Zero Hardcoded Passwords)
- **Channel 1 — Single Physical WPS Press (`direct_eth_wps_v3`, No UART):** Connect **one computer directly to `eth0`** (point-to-point cable, no switch/other LAN hosts). Open `https://192.168.1.1/`, verify the self-signed TLS fingerprint, click **Start WPS Confirmation**, then press and hold the physical **WPS button for 1–5 seconds** (1–3 s recommended) and release within 120 s. Create your Admin account (minimum 12 characters with upper, lower, and digit).
- **Channel 2 — Local 3.3V UART0 Console Token:** On first boot, `h5000m-sysd` prints a single-use 128-bit CSPRNG token (30-minute TTL) to `/dev/console` (`115200 8N1`). Switch to the **UART Token** tab in the Setup UI.
- **Channel 3 — Pre-Provisioned Hash (Custom Builds):** Use `scripts/provision-owner-setup-token.sh` to inject a SHA-256-only `owner_provisioning.json` stored strictly outside Git.

### Subsequent Persistent Upgrades (Web UI Sysupgrade)
1. In **Administration**, download an off-device **Encrypted Schema v2 (`.h5bk`) backup** first *(router-side pre-upgrade snapshots live in volatile `/tmp` and do not survive reboot)*.
2. Upload both `*-squashfs-sysupgrade.bin` and its detached `*.bin.sig`, verify SHA-256, choose keep-config or clean flash (`-n`), enter confirmation phrase `UPGRADE-H5000M` + Admin password, and wait 60–120 s.

### Implementation vs. Live-Verification Status

| Area | Implemented & Offline-Verified | Live Hardware-Verified (`H5000M-A`) |
|---|---|---|
| Core OS, Rust API/Sysd/Thermal Guard, 35/35 Web UI, TLS 1.3, RBAC, CSRF, WS revocation | Yes | **LIVE PASS** (RAMBoot) |
| Dual-WAN Ethernet + 5G Failover/Failback, SQM CAKE, WireGuard, Encrypted DNS, 24h Soak | Yes | **LIVE PASS** (R12.2 baseline); `R13.2.3-final` inherits unchanged datapath |
| 5/5 Acceleration Identities & Kernel Telemetry Probes | Yes | **LIVE PASS** (identities & idle probes); active offload counters under traffic **Pending** |
| eSIM Device-vs-Slot Schema & Reversible `USIM 2` eUICC Detection + Auto-Restore | Yes | **LIVE PASS** (detection + auto-restore); profile download/enable/delete **Pending separate auth** |
| Wi-Fi 7 CalFree Enablement, IP Distribution Modes & 160 MHz / DFS Config Validation | Yes | **Automated Non-RF Config & `br-lan` Isolation: LIVE PASS** · **Owner-Confirmed Manual Live Wi-Fi RF, 160 MHz & MLO: PASS (manual acceptance)** · Automated scripted RF/DFS CAC/throughput suite: **Not yet executed** |
| Persistent eMMC Deployment (`R13.2.3-final`) | Yes | **Gate C Pilot Authorized (`H5000M-A` only)**; owner-confirmed eMMC flash; automated post-flash verification script ready (`scripts/verify-persistent-pilot.py`) |

### Emergency Recovery
- **60-Second Auto-Rollback:** Unconfirmed LAN/WAN/Firewall/Wi-Fi transactions automatically revert after 60 s.
- **Factory Reset:** Hold physical **Reset >= 10 s** (persistent mode only) or use **Administration -> Factory Reset** (`RESET-H5000M`).
- **U-Boot Web Failsafe (`eth1`):** Hold **Reset >= 3 s** on power-on, connect `eth1` (`192.168.1.100/24`), and flash a verified sysupgrade or stock recovery image at `http://192.168.1.1/index.html`.
- **3.3V UART0 Console (`115200 8N1`, no flow control):** Provides U-Boot (`MT7987>`) and Linux console access. Note: on `H5000M-A` (`U-Boot 2025.07 May 14 2026`), use `reset` or `bootmenu` rather than bare `boot` from `MT7987>`.

---

## 8. Safety & Known Limitations

1. **Dedicated Dual-Band Wi-Fi Antennas Required (`RISK-054`):** Keep Wi-Fi RF disabled until proper 2.4/5 GHz Wi-Fi antennas are installed. External antenna gain is not hardware-measurable (`antenna_gain_verified=false`; conducted TX power is capped to `min(regdb_eirp - declared_gain_dbi, 20 dBm)`, default 5 dBi planning margin). No commercial FCC/CE/VN-MIC/SRRC certification is claimed.
2. **5 GHz 160 MHz & Foreground DFS CAC:** Live `mt7996e` capability reporting on `H5000M-A` confirms `background_radar_supported = false`. Enabling 5 GHz 160 MHz or DFS channels executes mandatory **foreground IEEE 802.11h CAC** (~60 s, up to 600 s on weather radar channels) during which the 5 GHz SSID is temporarily offline.
3. **IPv6 Uplink Dependency:** Wi-Fi `IPv6`-only mode provides global IPv6 Internet only when the active WAN (`wan6`) or 5G (`modem6`) uplink supplies a global unicast prefix/route; otherwise clients receive local addresses only and the UI reports `wan_ipv6_scope` truthfully.
4. **Traffic-Dependent Acceleration Verification:** `nftables_flow_offloading`, `mt7987_ppe_hw_offload` (`flow_offloading_hw=0` by default pending controlled `eth0 <-> eth1` benchmarks), `mt76_wed_wifi_offload` (WED disabled by default), and `safexcel_crypto_engine` require eligible live traffic to transition from `no_traffic`/`inactive` to `verified`.
5. **TCP BBR `INET_DIAG` Telemetry Limitation (`RISK-057`, Low):** `tcp_bbr.ko` and `sysctl net.ipv4.tcp_congestion_control = bbr` operate normally, but `CONFIG_INET_DIAG=m` / `CONFIG_INET_TCP_DIAG=m` are compiled as loadable modules and optional `kmod-inet-diag` is absent from the 227-APK manifest. `/acceleration` therefore reports `tcp_bbr = unverifiable (inet_diag_unavailable)` honestly until `kmod-inet-diag` is added in a future release.
6. **eSIM Profile Management:** Reversible `USIM 2` eUICC discovery and automatic restoration to `USIM 1` are live-verified on `H5000M-A`, while active `USIM 2` profile download, enable, disable, and delete remain pending separate owner authorization.
7. **Hardware Variants & Untested Restoration:** Unit `H5000M-B` has a pre-existing hardware MT7992 PCIe fault (`0000:7992 header type 7f`) and no 5G modem (both reported honestly as absent), plus a different eMMC SKU (`008G70`) and GPT `factory`/`fip` offsets (`2 MiB`/`4 MiB` vs `4 MiB`/`2 MiB` on `H5000M-A`). Destructive full-raw eMMC restoration remains untested on physical hardware.
8. **Offline Supply-Chain Tooling:** `npm audit --omit=dev --offline` passes with 0 vulnerabilities; `cargo-audit` requires an online RustSec database or CI environment.

---

## 9. Development & Contribution

- Develop directly from the authoritative `main` branch (`v1.0.0-r13.2.3-final` baseline). Do not create parallel firmware trees or proliferate versioned wrappers for minor fixes.
- Keep backend Rust API models (`backend/crates/h5000m-protocol/src/models.rs`), frontend TypeScript contracts (`frontend/src/types.ts`), presenters (`frontend/src/presenters.ts`), and `vi`/`en` translations (`frontend/src/i18n.ts`) strictly synchronized.
- Before committing, run Rust `fmt`/`clippy`/`test`, frontend `tsc`/`vitest`/`build`, and applicable tests in `tests/`.
- AI coding agents must read **[`AGENTS.md`](AGENTS.md)** before making changes.

---

## 10. Licensing, Intellectual Property & Privacy Transparency

- **First-Party Proprietary End-User License & IP Protection:** Independently owned first-party components (Rust backend, React frontend, UI assets, scripts, documentation, and original project branding) are governed by **[`LICENSE.md`](LICENSE.md)** (**Free to Use — Non-Commercial — Proprietary — All Rights Reserved**, bilingual English/Vietnamese). First-party Cargo (`license-file = "../LICENSE.md"`, `publish = false`), OpenWrt package (`PKG_LICENSE:=LicenseRef-H5000M-Proprietary`), and future SBOM metadata are aligned with `LICENSE.md` without retroactively revoking any prior validly granted rights; the copyright-holder legal name placeholder in `LICENSE.md` Section 1 must be completed by the owner prior to public distribution.
- **Third-Party Open-Source License Precedence:** Nothing in `LICENSE.md` restricts or overrides upstream open-source rights (`GPL-2.0-only` Linux kernel & ImmortalWrt, `AGPL-3.0-only` §13 / `LGPL-2.1-only` / `MIT` `lpac` with corresponding source ready locally in `third_party_sources/lpac-v2.3.0.tar.gz` + `patches/lpac-v2.3.0-h5000m-tls.patch` + `scripts/build-lpac-aarch64.sh`, `ISC` `wireless-regdb-2026.09.03`, `Apache-2.0` `jsqr@1.4.0`, and unmodified MediaTek/Ralink binary firmware blobs). Prior to any public binary release, GPL-2.0 §3(a)/(b) corresponding source/written offer for Linux/ImmortalWrt and MediaTek firmware redistribution terms must be finalized (see **[`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md)**).
- **Architecture, Security & Privacy Transparency:** See **[`STRUCTURE.md`](STRUCTURE.md)** for the complete component architecture, 6 data-flow diagrams, 22-category local data inventory, external network communication register, and evidence-backed privacy/security verification findings. Privacy conclusions are strictly bounded to inspected source (`d8573f4`), packaged `R13.2.3-final` images, and verified runtime scope (**live WAN packet capture (`pcap`) remains untested**).
# hiveton-h5000m-firmware
