# Firmware Architecture, Security, Data Flow and Privacy Transparency

**Copyright holder:** DINH DUC LOC  
**Developer / Maintainer:** [nemoforge](https://github.com/nemoforge)  
**Copyright:** © 2025–2026 DINH DUC LOC. All rights reserved for independently owned proprietary first-party components only. Third-party licenses and previously granted rights remain unaffected.

**Authoritative Baseline:** `Hiveton H5000M Custom Rust Firmware — R13.2.3-final Community Edition` (`1.0.0-r13.2.3-final`)  
**Accepted Firmware Source Commit:** `d8573f4b1ddca9183f7841887a82a33d63944260` (Git tag `v1.0.0-r13.2.3-final`)  
**Base Platform:** ImmortalWrt `v25.12.2` (`4fc16f2985a358bd43bb522e43f05395fcbd6ed5`) · Linux `6.12.103` (`aarch64_cortex-a53`)  
**Packaged Release Artifacts Inspected:**
- Sysupgrade: `immortalwrt-25.12.2-mediatek-filogic-hiveton_h5000m-squashfs-sysupgrade.bin` (`21,955,398 B`, SHA-256 `02741762496e8677f4d12fb7be05517b6b115e0da545d1022d907de86966ea63`)
- RAMBoot FIT: `immortalwrt-25.12.2-mediatek-filogic-hiveton_h5000m-initramfs-rust-ui.bin` (`50,128,264 B`, SHA-256 `6ae86da700639967aa8b30cd1b75df7abc36052476c919b850a5755418b058d0`)

> **Scope & Honesty Statement:** The project’s technical and privacy findings are reported on the basis of inspection of the accepted source tree (`d8573f4`), the exact unpacked SquashFS and RAMBoot CPIO images above, the 227-APK manifest, the 422-component CycloneDX SBOM, and documented live validation on the test unit and controlled pilot authorization. Where runtime observation has not been performed (for example, full packet capture on a live WAN uplink), that boundary is stated explicitly.

---

## 1. Complete Firmware Architecture

The firmware replaces LuCI, `uhttpd`, and proprietary `HiGoROS` daemons with a privilege-separated Rust control plane and an offline React 19 SPA running on top of standard ImmortalWrt `v25.12.2` core services (`procd`, `ubus`, `uci`, `netifd`, `firewall4`, `dnsmasq-full`, `odhcpd`, `wpad-openssl`, `logd`, `sysntpd`, `rpcd`).

### 1.1 Subsystem Mapping (Inspected Source & Packaged Paths)

Source paths below identify implementation components in the inspected development tree; proprietary first-party source is not included in the public distribution. Packaged paths refer to the router filesystem.

| Subsystem | Source Path(s) | Packaged Router Artifact(s) | Role |
|---|---|---|---|
| **Base OS & Kernel** | `PLATFORM_LOCK.json`, `configs/h5000m-clean-baseline.packages`, `configs/rc4.4-extra.packages` | Linux `6.12.103`, `227` pinned APKs (`0` LuCI, `0` HiGoROS) | Networking, `mt7996e` Wi-Fi 7, `cdc_ether`/`qmi_wwan`/`option` 5G USB, `pwmfan`, `mtk-wdt`, `safexcel`, `nftables` |
| **Rust HTTPS API** | `backend/crates/h5000m-api/src/{main,router,auth,tls,ipc_client}.rs` | `/usr/bin/h5000m-api` (`3.95 MB`, static-PIE, `procd`/`ujail`, uid/gid `450`, `CAP_NET_BIND_SERVICE` only) | LAN-only HTTPS TLS 1.3 (`:443`) + HTTP `:80 -> 308`, WebSocket telemetry, Argon2id/RBAC/CSRF, SPA asset server |
| **Rust System Daemon** | `backend/crates/h5000m-sysd/src/{main,ipc_server,wifi_safety,esim,connectivity,failover,firmware,thermal,txn,uci,sms_webhook}.rs` | `/usr/sbin/h5000m-sysd` (`4.20 MB`, static-PIE, `root`, `/run/h5000m/sysd.sock` `0660`) | Typed IPC handler (`SO_PEERCRED`, zero arbitrary shell), UCI transactions (`60s` rollback), Wi-Fi CalFree/DFS policy, Dual-WAN failover, SQM/WG/DNS/DoH, signed Sysupgrade & encrypted backups |
| **Rust HAL** | `backend/crates/h5000m-hal/src/{traits,linux_system,linux_net_wifi_modem,linux_thermal}.rs` | Statically linked into `h5000m-sysd` | Direct `/proc`, `/sys`, netlink (`RTNETLINK`, `NETLINK_SOCK_DIAG`), `ubus`, `iw`/`iwinfo`, `tc`, AT serial (`/dev/ttyUSB2`) probes |
| **Thermal Fail-Safe Guard** | `backend/crates/h5000m-thermal-guard/src/main.rs` | `/usr/sbin/h5000m-thermal-guard` (`398 KB`, static-PIE, zero network, zero Tokio) | Monitors `/run/h5000m/thermal.heartbeat`; forces `pwm1=255` + kernel `step_wise` on crash/hang/`>=75°C` |
| **Pre-Boot Wi-Fi Guard** | `overlay/etc/init.d/h5000m-wifi-guard`, `overlay/lib/wifi/mac80211.uc` | `/etc/rc.d/S18h5000m-wifi-guard` (runs before `S19wpad`/`S20network`) | Enforces radios `disabled='1'` on fresh boot, validates CalFree/regulatory/DFS/TX-cap policy fail-closed |
| **Offline React Web UI** | `frontend/src/{App,api,routing,types,i18n,presenters,hardwareState,memory}.ts*`, `frontend/src/views/*.tsx`, `frontend/src/utils/esimQr.worker.ts` | `/usr/share/h5000m-ui/` (`35` static files, zero CDN, zero Node.js on router) | 13 lazy-loaded views, VI/EN localization, dark/light themes, local Web Worker GSMA SGP.22 QR decoder |
| **eSIM Engine (`lpac`)** | `third_party_sources/lpac-v2.3.0.tar.gz`, `patches/lpac-v2.3.0-h5000m-tls.patch` | `/usr/bin/lpac` (`135 KB`, standalone subprocess invoked by `h5000m-sysd`) | ISO 7816-4 AT APDU (`AT+CCHO`/`CGLA`/`CSIM`) & TLS/SSRF-hardened SM-DP+ client |

### 1.2 Architecture & Data-Flow Diagrams

#### Diagram 1 — Complete Firmware Architecture
```mermaid
flowchart TD
    UI["React 19 SPA (35 local files, /usr/share/h5000m-ui)"]
    API["h5000m-api (uid 450, procd/ujail, CAP_NET_BIND_SERVICE)"]
    SYSD["h5000m-sysd (root, SO_PEERCRED, typed IPC, ConfigTxnManager)"]
    HAL["h5000m-hal (/proc, /sys, netlink, ubus, iw, tc, AT serial)"]
    TG["h5000m-thermal-guard (independent watchdog, 0 network)"]
    LPAC["/usr/bin/lpac (isolated subprocess, stdin secrets, pinned TLS)"]
    OS["ImmortalWrt 25.12.2 Services (netifd, firewall4, dnsmasq, odhcpd, wpad, sysntpd)"]
    KERN["Linux 6.12.103 (MT7987A, mt7996e, RM520N-GL USB3, RTL8221B, eMMC, pwmfan, mtk-wdt)"]

    UI -->|"HTTPS TLS 1.3 (:443) & WSS /api/v1/ws/telemetry"| API
    API -->|"Typed JSON over /run/h5000m/sysd.sock (0660)"| SYSD
    SYSD --> HAL
    SYSD -->|"Subprocess (on explicit Admin action)"| LPAC
    SYSD -->|"Monotonic heartbeat (/run/h5000m/thermal.heartbeat)"| TG
    HAL --> OS
    HAL --> KERN
    OS --> KERN
    TG -->|"Fail-safe pwm1=255 + step_wise"| KERN
    LPAC -->|"AT APDU (/dev/ttyUSB2)"| KERN
```

#### Diagram 2 — Frontend-to-Backend Communication
```mermaid
sequenceDiagram
    participant B as Browser (LAN Client)
    participant A as h5000m-api (br-lan:443)
    participant S as h5000m-sysd (sysd.sock)
    participant K as Linux / UCI / ubus

    B->>A: GET / (HTTPS TLS 1.3)
    A-->>B: Static SPA bundle (/usr/share/h5000m-ui, CSP self-only)
    B->>A: POST /api/v1/auth/login (username, password)
    A->>A: Verify Argon2id hash (/etc/h5000m/state/auth.json)
    A-->>B: Set-Cookie (HttpOnly; SameSite=Strict; Secure) + csrf_token
    B->>A: PUT /api/v1/... (Cookie + X-CSRF-Token)
    A->>S: SysdRequest JSON (SO_PEERCRED uid/gid=450)
    S->>K: Atomic UCI txn / ubus reload / netlink
    K-->>S: Verified runtime state
    S-->>A: SysdResponse JSON
    A-->>B: HTTP 200 JSON (or 4xx/502 with auto-rollback)
    B->>A: WSS /api/v1/ws/telemetry (Same-Origin + Cookie)
    A-->>B: 2s live telemetry frames (revoked 4401 on logout)
```

#### Diagram 3 — Authentication & Authorization Boundaries
```mermaid
flowchart LR
    WAN["WAN (eth1) / 5G (usb0)"] -.->|"Blocked by br-lan bind & firewall4"| API
    LAN["LAN Client (eth0 / br-lan)"] -->|"HTTPS :443 (HTTP :80 -> 308)"| API["h5000m-api"]
    API -->|"Unauthenticated"| PUB["GET /api/v1/health, /api/v1/auth/status, /api/v1/auth/login, /api/v1/auth/setup*"]
    API -->|"Authenticated Viewer"| VIEW["Read-only operational GET routes (all mutations & secrets blocked 403)"]
    API -->|"Authenticated Admin + CSRF"| ADM["Full configuration, txn, diagnostics, backup, sysupgrade"]
    ADM -->|"RAMBoot mode?"| RB{"ramboot_mode == true"}
    RB -->|"Yes"| BLK["Hard-block 403: Sysupgrade, Factory Reset, Backup Restore, SSH enable, USB mount, SIM NVRAM write"]
    RB -->|"No (Persistent eMMC)"| EXEC["Authorized execution via h5000m-sysd"]
```

#### Diagram 4 — Local Data-Processing Flow
```mermaid
flowchart TD
    IN["Local Inputs: Admin UI, /proc, /sys, netlink, ubus, AT serial"] --> PROC["h5000m-sysd + h5000m-hal (In-RAM processing)"]
    PROC -->|"Volatile runtime state (0 flash wear)"| TMP["/run/h5000m/ (tmpfs): heartbeat, sockets, failover state, setup_token.json"]
    PROC -->|"Explicit Admin UCI commits (persistent mode only)"| OVL["/overlay (F2FS on mmcblk0p5): /etc/config/*, /etc/h5000m/state/auth.json, /etc/h5000m/tls/"]
    PROC -->|"In-memory ring buffer"| LOG["logd (RAM ring buffer) & audit log"]
    PROC -.->|"NEVER written"| PROT["Protected eMMC: boot0, boot1, GPT, p1 u-boot-env, p2 factory, p3 fip"]
```

#### Diagram 5 — External Network Communication
```mermaid
flowchart LR
    R["Hiveton H5000M Router"]
    R -->|"Standard OS (default enabled)"| ISP["ISP / Carrier: DHCP/DHCPv6, DNS, Cellular 4G/5G Registration"]
    R -->|"Standard OS (default enabled)"| NTP["NTP Pool (sysntpd UDP/123): time.apple.com, time1.google.com, time.cloudflare.com, pool.ntp.org"]
    R -->|"Failover active (default enabled, configurable)"| PROBE["ICMP Health Probes: 1.1.1.1, 8.8.8.8"]
    R -->|"Optional (OFF by default, Admin opt-in)"| OPT["User-Configured Services: DoH (https-dns-proxy), DDNS (Cloudflare/DuckDNS/Custom), SMS Webhook, WireGuard Peer, eSIM SM-DP+"]
    R -.->|"No developer endpoint identified"| DEV["Developer / Analytics / Ad / Auto-Update Servers (NONE)"]
```

#### Diagram 6 — SIM & eSIM Communication Boundaries
```mermaid
flowchart LR
    UI["/sim-esim UI (offline QR decode via local Web Worker)"] -->|"HTTPS + Admin + CSRF"| API["h5000m-api"]
    API -->|"Typed IPC"| SYSD["h5000m-sysd (esim.rs)"]
    SYSD -->|"AT Commands (/dev/ttyUSB2, never cdc-wdm0)"| MOD["Quectel RM520N-GL"]
    MOD -->|"Slot 1 (default active)"| S1["USIM 1 (Physical SIM)"]
    MOD -->|"Slot 2 (reversible diagnostic or explicit switch)"| S2["USIM 2 (eUICC)"]
    SYSD -->|"Subprocess lpac (stdin secrets, SSRF-blocked, pinned IP, TLS verified)"| SMDP["Carrier SM-DP+ Server (ONLY on explicit Admin download/action)"]
```

---

## 2. Complete Data Inventory & Privacy Matrix

No actual private identifiers, credentials, or keys are published. The architecture processes router administration data locally and forwards normal network traffic. No developer-directed collection or transmission was identified within the inspected scope; standard and optional external communications are described in Section 4.

| # | Data Category | Source | Purpose | Responsible Component | Local Storage | Retention | Access Permissions | Sensitive / PII? | Leaves Router? | External Destination (if any) | User Control & Deletion |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **Admin / Viewer Usernames** | First-Boot Setup / Admin UI | Local RBAC login | `h5000m-api` | `/etc/h5000m/state/auth.json` | Persistent (`/overlay`) or volatile (RAMBoot) | `0600 h5000m-api:h5000m` | Low | **No** | None | Password/account management; Factory Reset scrubs `auth.json` |
| 2 | **Password Hashes** | First-Boot Setup / Password change | Argon2id (`19 MiB`, `2` iter, `1` lane) auth verification | `h5000m-api` | `/etc/h5000m/state/auth.json` | Persistent or volatile | `0600 h5000m-api:h5000m` | **Yes** | **No** | None | Password change; Factory Reset scrubs |
| 3 | **Auth Sessions** | `POST /api/v1/auth/login` | Session state (`1800s` idle / `43200s` max) | `h5000m-api` | Process RAM only | Until logout, expiry, or reboot | Process memory only (`HttpOnly` cookie) | **Yes** | **No** | None | Logout / Logout-All (revokes WS `4401`) / Reboot |
| 4 | **CSRF Tokens** | Login / Setup session | Cross-site request forgery protection | `h5000m-api` | Process RAM only | Session lifetime | Process memory / response header | **Yes** | **No** | None | Invalidated on logout / expiry |
| 5 | **TLS Cert & Private Key** | First boot (`tls.rs`, ECDSA P-256) | Local HTTPS TLS 1.3 transport | `h5000m-api` | `/etc/h5000m/tls/server.{crt,key}` | Persistent or volatile | `0700` dir / `0600` key (`h5000m-api`) | **Yes** (key) | Cert shown to LAN clients; **private key never leaves** | LAN HTTPS clients (public cert only) | Factory Reset regenerates fresh keypair |
| 6 | **Wi-Fi SSIDs & Passphrases** | Admin `/wifi` config | WPA2/WPA3-SAE AP operation | `h5000m-sysd`, `wpad` | `/etc/config/wireless` | Persistent or volatile | `root` (`0600` UCI) | **Yes** | SSID broadcast only when radio enabled; **key never leaves** | Local RF (when enabled by Admin) | Edit/disable in `/wifi`; Factory Reset |
| 7 | **MAC Addresses** | NICs, ARP/FDB, DHCP clients | L2 switching, client list, deterministic Wi-Fi MAC (`11_fix_wifi_mac`) | Kernel, `netifd`, `h5000m-hal` | Kernel RAM / `/tmp/dhcp.leases` | Volatile | `root` / Admin API | Moderate | Router WAN MAC sent on L2 WAN link | Upstream ISP/gateway L2 | Ephemeral in RAM; cleared on reboot |
| 8 | **IP Addresses** | DHCP, static config, WAN/5G | L3 routing, firewall, NAT | Kernel, `netifd`, `dnsmasq`, `odhcpd` | Kernel RAM / `/etc/config/network` | Config persistent; runtime volatile | `root` / Admin API | Moderate | WAN/5G IP used in normal Internet packets | User's Internet destinations | Edit `/network`; Factory Reset |
| 9 | **DHCP Leases** | LAN clients | IPv4/IPv6 address assignment & client table | `dnsmasq`, `odhcpd` | `/tmp/dhcp.leases` (`tmpfs`) | Lease TTL / cleared on reboot | `root` / Admin API | Moderate | **No** | None | Cleared on reboot / lease expiry |
| 10 | **DNS Config & Queries** | LAN clients, Admin `/network` & `/firewall` | Name resolution, blocklist, SafeSearch, optional DoH | `dnsmasq-full`, `https-dns-proxy` | `/etc/config/dhcp`, `/etc/dnsmasq.d/`, RAM cache | Config persistent; cache volatile | `root` / Admin API | Moderate | DNS queries sent to upstream resolver | ISP DNS or user-selected DoH resolver | Configurable in `/network` & `/firewall`; RAM cache clears on reboot |
| 11 | **Network Statistics** | `/proc/net/dev`, `nf_conntrack`, `debugfs/mtk_ppe` | Dashboard charts & acceleration verification | `h5000m-hal` | Kernel RAM only | Volatile | Admin/Viewer API | Low | **No** | None | Cleared on reboot |
| 12 | **Firewall Rules & Logs** | Admin `/firewall`, `nftables` | Packet filtering & port forwarding | `firewall4`, `logd` | `/etc/config/firewall`, `logd` RAM ring | Rules persistent; logs RAM-only | `root` / Admin API | Low | **No** | None | Edit `/firewall`; logs clear on reboot |
| 13 | **System & Audit Logs** | `procd`, kernel, `h5000m-sysd` | Troubleshooting & admin accountability | `logd`, `h5000m-sysd` | RAM ring buffer (`logd` + in-memory audit) | Volatile (not written to eMMC) | Admin API (`/api/v1/logs`, `/api/v1/audit`) | Low–Moderate | **No** | None | Cleared on reboot |
| 14 | **Diagnostic Outputs** | Admin `/diagnostics` (ping/traceroute/DNS) | On-demand troubleshooting | `h5000m-sysd` | Transient response only | Not stored on disk | Admin API | Low | Only probe packets to user-entered target | User-specified target host | Never persisted |
| 15 | **IMEI** | `RM520N-GL` AT query | Hardware/modem identification | `h5000m-hal` | Modem hardware only (read into RAM) | Not saved to eMMC | Admin API | **Yes** | Standard cellular network signaling by modem | User's mobile carrier only | Read-only hardware attribute |
| 16 | **IMSI** | Active SIM via `RM520N-GL` | Mobile subscriber registration | `RM520N-GL`, `h5000m-hal` | SIM card only (read into RAM) | Not saved to eMMC | Admin API | **Yes** | Standard cellular network signaling by modem | User's mobile carrier only | Remove SIM / disable modem |
| 17 | **ICCID** | Active SIM / eUICC | SIM/profile identification | `RM520N-GL`, `lpac`, `h5000m-hal` | SIM/eUICC hardware only | Not saved to eMMC | Admin API | **Yes** | Only during carrier/SM-DP+ operations | User's mobile carrier / SM-DP+ | Remove SIM / delete eSIM profile |
| 18 | **EID** | `USIM 2` eUICC (`lpac`) | eSIM chip identification | `h5000m-sysd` (`esim.rs`), `lpac` | eUICC hardware + volatile diagnostic cache | RAM cache invalidated on reboot/modem change | Admin API (redacted in logs/evidence) | **Yes** | Sent to carrier SM-DP+ ONLY during Admin eSIM download | User-chosen carrier SM-DP+ | Volatile cache clears on reboot |
| 19 | **eSIM Profiles** | `USIM 2` eUICC (`lpac`) | Cellular eSIM profile storage | eUICC chip, `lpac` | Inside eUICC secure element (not eMMC) | Persistent on eUICC | Admin API (requires explicit slot & action) | **Yes** | Only on explicit Admin download/enable/delete | User-chosen carrier SM-DP+ | Explicit Admin enable/disable/delete |
| 20 | **Cellular RF / Cell Info** | `RM520N-GL` (band, RSRP/RSRQ/SINR, PLMN) | Signal display & optional cell lock | `h5000m-hal` | Volatile RAM (cell lock in modem NVRAM if set) | Volatile (cell lock persistent in modem) | Admin/Viewer API | Low–Moderate | **No** | None | Clear cell lock in `/cellular` |
| 21 | **VPN Credentials (WireGuard)** | Admin `/wireguard` | Encrypted VPN tunnel | `h5000m-sysd`, `wireguard` | `/etc/config/network` | Persistent or volatile | `root` (`0600` UCI; redacted in backups) | **Yes** | Only WireGuard public key/handshake with user peer | User-configured VPN peer | Edit/delete in `/wireguard`; Factory Reset |
| 22 | **Configuration Backups** | Admin `/admin` (Schema v2 `.h5bk`) | Portable encrypted backup/restore | `h5000m-sysd` (`firmware.rs`) | Volatile `/tmp` until downloaded by Admin | Deleted/cleared on reboot | `0640` tmpfs; AES-256-GCM + Argon2id encrypted with user passphrase; secrets redacted where configured | **Yes** | Downloaded ONLY to Admin's browser over LAN HTTPS | Admin's local computer only | Never auto-uploaded; Admin controls file |

---

## 3. No Unauthorized Telemetry or Tracking — Inspection Findings

Direct forensic inspection of the accepted source baseline (`d8573f4`) **and** the exact unpacked `R13.2.3-final` SquashFS (`21,955,398 B`) and RAMBoot CPIO (`1,975` entries) verified:

1. **Web UI (`/usr/share/h5000m-ui/`, `35` files):**
   - `0` analytics SDKs, `0` advertising libraries, `0` tracking pixels, `0` browser fingerprinting scripts, `0` external CDN/font links.
   - All `fetch()` and `WebSocket` calls use same-origin relative paths (`/api/v1/...`, `/api/v1/ws/telemetry`).
   - The only `http(s)://` strings in the packaged UI bundle are XML/SVG/MathML namespace URIs, Tailwind license comment, React minified error reference URL, and the DDNS input placeholder `https://dyndns.example.com/update?ip=`.
2. **Packaged Rust Binaries (`/usr/bin/h5000m-api`, `/usr/sbin/h5000m-sysd`, `/usr/sbin/h5000m-thermal-guard`):**
   - `h5000m-api` (`3.95 MB`): `0` outbound external URLs or developer endpoints.
   - `h5000m-thermal-guard` (`398 KB`): `0` URLs and `0` network sockets.
   - `h5000m-sysd` (`4.20 MB`): Contains **only** user-configurable/opt-in service endpoints:
     - Optional DoH presets (`cloudflare-dns.com`, `dns.google`, `dns.quad9.net`, `dns.nextdns.io` — `https-dns-proxy` **disabled by default**).
     - Optional DDNS APIs (`api.cloudflare.com`, `www.duckdns.org`, or user custom HTTPS URL — **disabled by default**).
     - Optional SMS webhook (user HTTPS URL — **disabled by default**, SSRF-hardened).
     - Dual-WAN failover ICMP probes (`1.1.1.1`, `8.8.8.8` — user-configurable in `/etc/config/h5000m`).
   - **Zero** crash-report uploaders, **zero** usage telemetry, **zero** hidden C2 channels, and **zero** automatic firmware update checkers (upgrades are strictly manual Admin uploads).
3. **Third-Party Runtime Packages & Default Configs (Full Honest Disclosure):**
   - `227` pinned ImmortalWrt APKs contain **zero** LuCI, `uhttpd`, `HiGoROS`, `collectd`, `nlbwmon`, or telemetry packages; `/etc/crontabs/` is empty (`[]`).
   - **Standard OS NTP (`S98sysntpd`, enabled by default):** `/bin/config_generate` configures `time.apple.com`, `time1.google.com`, `time.cloudflare.com`, and `pool.ntp.org` (UDP/123) so the router (which has no battery-backed RTC) can synchronize system time.
   - **Upstream `miniupnpd` default file (`/etc/config/upnpd`):** Packaged with `option enabled 0`, `option use_stun 0`, and **no** `/etc/rc.d/S*miniupnpd` symlink (disabled by default). For complete transparency, the upstream ImmortalWrt default file contains the inactive config line `option stun_host stun.miwifi.com` (never contacted while `enabled=0` and `use_stun=0`).
   - **Build-time vs. Runtime distinction:** External URLs in `PLATFORM_LOCK.json`, `configs/repositories.h5000m`, and `scripts/setup-dev.sh` are strictly **build-time host workstation** sources and are never contacted by the running router.

---

## 4. External Network Communication Register

| Category | Trigger | Protocol / Port | Destination | Data Transmitted | Required / Optional | Default State | User Controls | Security Protection | Author Receives Data? |
|---|---|---|---|---|---|---|---|---|---|
| **DHCP / DHCPv6 Client** | WAN (`eth1`) or 5G (`usb0`) link up | UDP `67/68`, `546/547` | ISP / Carrier gateway | MAC/DUID, lease requests | Required for dynamic WAN/5G | **Enabled** | `/network` (switch to static/PPPoE) | Standard RFC DHCP on WAN zone | **No** |
| **DNS Resolution** | LAN/router DNS lookups | UDP/TCP `53` | ISP DNS or user-configured upstream | Domain names queried | Required for Internet | **Enabled** | `/network`, `/firewall` | Local `dnsmasq` cache, blocklist, SafeSearch | **No** |
| **DNS over HTTPS (DoH)** | Explicit Admin opt-in | HTTPS TCP `443` | User-selected provider (Cloudflare, Google, Quad9, NextDNS, custom) | Encrypted DNS queries | Optional | **Disabled** | `/firewall` (enable/disable, provider) | TLS encrypted (`https-dns-proxy`) | **No** |
| **DNS over TLS (DoT)** | Not run as client; `force_dns` intercepts LAN port `853` when DoH enabled | TCP `853` | Intercepted locally when DoH active | None initiated by router | Optional | **Disabled** | `/firewall` | Prevents DoH bypass when enabled | **No** |
| **NTP Time Sync** | Boot & periodic (`S98sysntpd`) | UDP `123` | `time.apple.com`, `time1.google.com`, `time.cloudflare.com`, `pool.ntp.org` | Standard NTP timestamps | Required (no hardware RTC) | **Enabled** | UCI `system.ntp` | Unprivileged `ntp` user; `enable_server=0` | **No** |
| **Cellular Registration** | Modem powered with active SIM | 4G LTE / 5G NR radio | User's mobile carrier | IMSI/IMEI/standard 3GPP signaling | Required for 5G | **Enabled** (when SIM present) | `/cellular` (APN, band/cell lock) | 3GPP carrier encryption | **No** |
| **eSIM SM-DP+** | Explicit Admin download/action | HTTPS TCP `443` | Carrier SM-DP+ host from activation code | GSMA SGP.22 EID/profile exchange | Optional | **Disabled** (manual only) | `/sim-esim` (Admin + CSRF) | `lpac` TLS verify + IP pinning + SSRF block + stdin secrets | **No** |
| **WireGuard VPN** | Explicit Admin config | UDP (user port) | User-configured VPN peer IP/host | Encrypted tunnel packets | Optional | **Disabled** | `/wireguard` | Noise_IKpsk2 / ChaCha20-Poly1305 | **No** |
| **Dual-WAN Failover Probes** | Periodic (`10s` default) when failover enabled | ICMP Echo | `1.1.1.1`, `8.8.8.8` (configurable) | Minimal ICMP echo packets | Optional | **Enabled** | `/network` (enable/disable, targets, interval) | Strict `ValidHost` validation, RAM-only route switch | **No** |
| **DDNS Updates** | Explicit Admin config / manual sync | HTTPS TCP `443` | Cloudflare / DuckDNS / user custom URL | WAN IP & user domain/token | Optional | **Disabled** | `/network` | HTTPS-only, SSRF private-IP block, no arbitrary redirects | **No** |
| **SMS Webhook** | Explicit Admin config + incoming SMS | HTTPS TCP `443` | User-configured HTTPS URL | Incoming SMS payload | Optional | **Disabled** | `/cellular` | HTTPS-only, SSRF block, no arbitrary redirects | **No** |
| **Firmware Updates** | Manual Admin file upload only | LAN HTTPS `:443` only | **None (0 external update servers)** | None sent externally | Manual only | **No auto-update** | `/admin` (Admin + password + phrase) | Dual Ed25519 + `fwtool`/`ucert` verification | **No** |

---

## 5. Local-First Privacy Architecture Verification

| Intended Privacy Property | Status | Verification Basis |
|---|---|---|
| Local Web UI (`/usr/share/h5000m-ui/`) | **VERIFIED** | `35/35` static files verified in SquashFS & live test-unit operation |
| Local Authentication (Argon2id `auth.json`) | **VERIFIED** | Inspected `auth.rs` & live login/RBAC tests on the test unit |
| Local Configuration Management (UCI + 60s txn) | **VERIFIED** | Inspected `txn.rs`, `uci.rs`, `ipc_server.rs` & live tests |
| Local Hardware Management (Thermal, eMMC, Wi-Fi, Modem) | **VERIFIED** | Inspected `h5000m-hal` & live test-unit telemetry |
| Local Diagnostic Processing | **VERIFIED** | Inspected `ipc_server.rs` (`run_net_diag`); no external upload |
| No Required Developer Cloud Account | **VERIFIED** | Zero cloud auth code or remote account endpoints in source/binary |
| No External CDN Dependency | **VERIFIED** | `verify-firmware-offline.sh` Gate 5 + full SquashFS UI URL scan |
| No Mandatory Analytics Service | **VERIFIED** | Full source, 227-APK manifest, and packaged binary URL scan |
| No Mandatory Developer Telemetry | **VERIFIED** | Full source, binary string scan, and `/etc/rc.d/S*` audit |
| No Hidden Advertising | **VERIFIED** | Zero ad libraries or third-party scripts in `frontend/package-lock.json` & bundle |
| No Developer-Controlled Surveillance Mechanism | **None identified within inspected scope** | Within inspected source (`d8573f4`), 227 APKs, and packaged images |

---

## 6. Backdoor & Unauthorized Access Transparency

Targeted inspection of `d8573f4` source and packaged `R13.2.3-final` images verified the following security boundaries (within the inspected scope — no software can be claimed 100% free of all undiscovered vulnerabilities):

- **Default Accounts & Hardcoded Credentials:** `0` hardcoded passwords. `/etc/shadow` locks `root:!:...` and `h5000m-api:!:...`.
- **Admin Provisioning & WPS Setup:** First-boot setup requires either (a) single `1–5s` physical WPS press on verified isolated direct-Ethernet `eth0` (`direct_eth_wps_v3` with `carrier_changes` epoch, `brforward`/neighbor single-host check, zero-contention `409` latch, `120s` TTL), (b) local 3.3V UART0 128-bit CSPRNG token (`30m` TTL), or (c) optional owner pre-provisioned hash outside Git. Setup closes permanently (`409`) once `auth.json` exists.
- **SSH / Dropbear:** Disabled by default (`enable='0'`, `PasswordAuth='off'`, `RootPasswordAuth='off'`, zero `S19dropbear`, `TCP 22` verified closed live). Opt-in Admin enablement allows OpenSSH public-key auth on LAN only and is blocked in RAMBoot.
- **WAN Administration Exposure:** `h5000m-api` binds strictly to LAN `br-lan:443` / `:80`; `firewall4` WAN zone drops unsolicited inbound traffic; `X-Forwarded-For` is ignored in favor of TCP `ConnectInfo<SocketAddr>`.
- **API Authorization, CSRF, Sessions & TLS:** Strict Admin vs Viewer RBAC, constant-time `X-CSRF-Token`, `HttpOnly; SameSite=Strict; Secure` cookies, `1800s` idle / `43200s` max lifetime, immediate WebSocket `4401` revocation, brute-force lockout, and TLS 1.3 (`rustls` + `ring`, ECDSA P-256).
- **Privileged Daemon & Remote Execution:** `/run/h5000m/sysd.sock` (`0660`, `SO_PEERCRED` uid/gid check) accepts only `#[serde(deny_unknown_fields)]` typed `SysdRequest` enums; zero arbitrary shell endpoint (`Command::new` argv arrays only).
- **Firmware Updates & RAMBoot Restrictions:** Dual-layer Ed25519 + `fwtool`/`ucert`/`usign` verification (vendor key `b908d025dcb9d731` removed and blocked by Gate 7), root-only `/run/h5000m/verified` sealing, Admin password + `UPGRADE-H5000M` confirmation; RAMBoot hard-blocks persistent writes (`HTTP 403`, `0` eMMC sectors written verified live).
- **Privileged Diagnostics & Embedded Keys:** Diagnostic AT commands are disabled by default (`diagnostic_at_enabled='0'`). Zero private keys exist in the Git repo or packaged images (only public verification keys `firmware.pub` and `f06ed19d44db1a83`).
- **Listening Services (`/etc/rc.d/S*`):** Only standard ImmortalWrt core services (`dnsmasq`, `odhcpd`, `rpcd`, `ubusd`, `wpad`, `sysntpd`) and `h5000m-{wifi-guard,sysd,thermal-guard,api}` are enabled; `dropbear`, `https-dns-proxy`, and `miniupnpd` are disabled by default.

---

## 7. Source-to-Binary Transparency & Runtime Verification Boundaries

- **Provenance Chain:** Frozen Git tag `v1.0.0-r13.2.3-final` (`d8573f4`) -> `build-provenance.json` (`git_dirty: false`) -> `227/227` SHA-256-pinned APKs (`immortalwrt-25.12.2-mediatek-filogic-hiveton_h5000m.manifest`) -> `422/422` licensed components (`sbom-cyclonedx.json`) -> verified byte-identical Sysupgrade (`02741762...`, Ed25519 + `ucert` VALID) & RAMBoot FIT (`6ae86da7...`, Ed25519 VALID).
- **What HAS Been Verified at Runtime:**
  - **Automated Live RAMBoot Evidence on the Test Unit:** `9/9` automated config/safety/USIM 2/non-RF checks PASS (`35/35` UI parity, `TCP 22` closed, `0` eMMC writes, `5/5` acceleration IDs, `USIM 2` eUICC + auto-restore to `USIM 1`, isolated Wi-Fi IP modes preserving `br-lan`, 160 MHz/DFS capability & negative-control validation).
  - **Owner-Confirmed Manual Live Wi-Fi Acceptance (Distinct from Automated Evidence):** The owner has separately confirmed manual **Wi-Fi RF, 160 MHz, and MLO PASS** during hands-on device operation. This manual acceptance is preserved and explicitly distinguished from automated scripted RF/DFS CAC/throughput regression (which has not yet been executed as an automated evidence suite).
  - **Offline Isolated & Browser Verification:** `bwrap` + `qemu-aarch64` packaged black-box tests (`8/8` PASS) and Playwright Chromium/Firefox UI regression (`0` console errors, `0` external network requests in Web UI).
  - **Controlled Persistent Pilot:** Authorized on the test unit only; post-flash automated verification is pending.
- **Explicit Runtime Observation Limitations (NOT Falsely Claimed):**
  - **Live WAN/5G Packet Capture (`tcpdump`/`pcap`) Remains Untested:** No live WAN/5G packet capture observing every outbound startup/idle packet on an Internet-connected `R13.2.3-final` router has been performed. All privacy and no-telemetry conclusions in this document are strictly limited to the actual inspected source (`d8573f4`), packaged `R13.2.3-final` SquashFS/RAMBoot images, 227-APK manifest, and documented test scope.

---

## 8. Legal & Responsible Use Statement

This firmware is designed solely for lawful router administration, LAN/WAN/5G/Wi-Fi connectivity, network security, diagnostics, and personal non-commercial operation on compatible hardware.

Users are responsible for complying with all applicable laws in their jurisdiction, including data protection and privacy laws, telecommunications and radio-spectrum regulations (TX power, DFS, authorized channels/countries), intellectual property laws, and computer security laws. For users operating in **Vietnam**, relevant legal frameworks include (without limitation) the **Law on Cybersecurity**, **Law on Cyberinformation Security**, **Law on Telecommunications**, **Law on Radio Frequency** (and applicable MIC/BTTTT technical regulations such as QCVN 65 / Circular 08 on unlicensed 2.4/5 GHz radio parameters), **Law on Intellectual Property**, and applicable **Personal Data Protection** regulations (including Decree 13/2023/ND-CP and subsequent statutory enactments).

**Disclaimer:** References to legal frameworks are descriptive, not an assessment of current applicable law. Technical transparency in this document is **not** a formal legal compliance opinion, regulatory certification (no FCC/CE/VN-MIC/SRRC certification is claimed), or guarantee of universal compliance across all jurisdictions.

---

## 9. Concluding Security & Privacy Transparency Matrix

| Area | Verification Status | Evidence Reference | Relevant Source / Packaged Component | Inspection Method | Remaining Limitations |
|---|---|---|---|---|---|
| **Developer Telemetry** | **VERIFIED (None Found)** | documented live validation, SquashFS/binary audit | `h5000m-{api,sysd,thermal-guard}`, `/usr/share/h5000m-ui/`, `227` APKs | Source grep, binary URL scan, APK manifest audit | No full live WAN `pcap` on `R13.2.3-final` |
| **Advertising** | **VERIFIED (None Found)** | `frontend/package-lock.json`, SBOM | `/usr/share/h5000m-ui/` | Dependency & bundle URL scan | None within inspected bundle |
| **Tracking / Fingerprinting** | **VERIFIED (None Found)** | Playwright audit, SquashFS UI scan | `frontend/src/`, `/usr/share/h5000m-ui/` | Source + bundle inspection | None within inspected bundle |
| **Mandatory Cloud Accounts** | **VERIFIED (None)** | documented live validation, `auth.rs` | `h5000m-api/src/auth.rs` | Source + live RAMBoot login | None |
| **External CDN Usage** | **VERIFIED (Zero CDN)** | `verify-firmware-offline.sh` Gate 5 | `/usr/share/h5000m-ui/` | Automated gate + URL regex scan | None |
| **Credential Transmission** | **VERIFIED (LAN HTTPS Only)** | `auth.rs`, `tls.rs`, `router.rs` | `h5000m-api` (`br-lan:443`) | Source + live TLS 1.3 verification | Self-signed cert relies on TOFU fingerprint check |
| **Personal-Data Transmission** | **VERIFIED (User-Initiated / Standard OS Only)** | Section 2 & Section 4 | `netifd`, `dnsmasq`, `lpac`, `sms_webhook.rs`, `connectivity.rs` | Source + config audit | Carrier/ISP/DoH/VPN/DDNS receive normal service data when used |
| **Diagnostic Uploads** | **VERIFIED (None)** | `ipc_server.rs`, `DiagnosticsView.tsx` | `h5000m-sysd` | Source + binary URL scan | None |
| **Remote Administration** | **VERIFIED (LAN-Only Default)** | `main.rs`, `dropbear`, `firewall` | `h5000m-api`, `/etc/config/dropbear` | Source + packaged config + live `TCP 22` closed | Admin can manually enable LAN key-only SSH in persistent mode |
| **Hidden Accounts** | **VERIFIED (None)** | Packaged `/etc/passwd`, `/etc/shadow` | SquashFS `etc/passwd`, `etc/shadow` | Direct unpacked rootfs inspection | None |
| **Unauthorized Background Services** | **VERIFIED (None)** | Packaged `/etc/rc.d/S*`, `/etc/crontabs/` | `29` standard/project `S*` services, `0` crontabs | Direct unpacked rootfs inspection | Inactive `upnpd` default file notes `stun.miwifi.com` (`enabled=0`, `use_stun=0`) |
| **Local Data Processing** | **VERIFIED** | Sections 1–2 | `h5000m-sysd`, `h5000m-hal`, `h5000m-api` | Source + live test-unit validation | None |
| **Encryption** | **VERIFIED** | `tls.rs`, `auth.rs`, `firmware.rs` | TLS 1.3 (`ring`), Argon2id, AES-256-GCM backups, Ed25519/`ucert` | Source + `test_firmware_artifacts.py` + live TLS 1.3 | `cargo-audit` offline blocked  |
| **Third-Party Communications** | **VERIFIED (Documented)** | Section 4 | `sysntpd`, `dnsmasq`, `https-dns-proxy`, `lpac`, `wireguard`, `RM520N-GL` | Source + packaged config + manifest audit | Live WAN `pcap` not yet captured on `R13.2.3-final` |
| **Known Privacy / Compliance Limitations** | **DOCUMENTED** | Sections 3, 7, 8 | NTP pool defaults, failover `1.1.1.1`/`8.8.8.8` probes, carrier/ISP metadata, untested live WAN `pcap` | Forensic audit | User can reconfigure NTP/failover/DNS; live WAN `pcap` optional future check |

**Summary Conclusion:** *No unauthorized developer telemetry, tracking, advertising, hidden accounts, or covert external communication mechanisms were identified within the inspected source code (`d8573f4`), packaged `R13.2.3-final` Sysupgrade and RAMBoot firmware images, 227-APK manifest, and documented test scope.*
