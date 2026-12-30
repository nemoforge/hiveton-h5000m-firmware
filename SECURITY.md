# Security Policy — Hiveton H5000M Custom Rust Firmware

**Copyright holder:** DINH DUC LOC  
**Developer / Maintainer:** [nemoforge](https://github.com/nemoforge)  
**Copyright:** © 2025–2026 DINH DUC LOC. All rights reserved for independently owned proprietary first-party components only. Third-party licenses and previously granted rights remain unaffected.

## Supported Release

| Version | Public Release Tag | Internal Firmware Identity | Status |
|---|---|---|---|
| `v1.0.0-r13.2.3` | `v1.0.0-r13.2.3` | `1.0.0-r13.2.3-final` (`d8573f4`) | Active (Pre-GA / Controlled Pilot) |

---

## Security Architecture Highlights

- **Privilege Separation:** Unprivileged `h5000m-api` (`procd`/`ujail`, `CAP_NET_BIND_SERVICE` only, LAN `br-lan:443` bind) communicates with privileged `h5000m-sysd` via a typed `SO_PEERCRED`-verified Unix Domain Socket (`/run/h5000m/sysd.sock`) without an arbitrary shell execution interface.
- **Zero Default Credentials:** No hardcoded passwords identified in the inspected firmware. `/etc/shadow` locks `root:!:`. First-boot setup supports direct-Ethernet physical WPS confirmation (`direct_eth_wps_v3`) or a local 3.3V UART0 128-bit CSPRNG token.
- **Transport, Auth & Sessions:** TLS 1.3 (`rustls` + `ring`, ECDSA P-256), Argon2id password hashing, Admin/Viewer RBAC, constant-time `X-CSRF-Token`, `HttpOnly; SameSite=Strict; Secure` session cookies, brute-force lockout, and immediate WebSocket `4401` revocation on logout/password change.
- **LAN-Only Administration:** Web API binds to LAN `br-lan`; WAN inbound management is blocked by `firewall4`; Dropbear SSH is disabled by default (opt-in LAN public-key authentication only in persistent mode).
- **Signed Firmware Updates:** The custom firmware upgrade implementation uses dual-layer verification (`fwtool`/`ucert`/`usign` + detached Ed25519 signature against `firmware.pub`) with root-only TOCTOU sealing before flashing. Stock upgrade interfaces may enforce different trust policies; do not bypass validation.
- **RAMBoot eMMC Isolation:** RAMBoot mode blocks persistent flash, backup-restore, SSH enablement, and USB mount operations (`HTTP 403`). Zero eMMC writes were observed in the documented RAMBoot test scope.
- **SSRF & Subprocess Hardening:** DDNS, SMS webhooks, and `lpac` eSIM SM-DP+ operations implement HTTPS-only transport, private-IP SSRF blocking, disabled redirects, and stdin secret passing.

---

## Verifying Official Downloads

Before booting or flashing any release image:

1. Verify SHA-256 digests against the release `SHA256SUMS.txt`.
2. Verify the detached Ed25519 `.sig` file against the trusted official public key `firmware.pub` (`3f06009005298194da14cdf33d5ad950dec5d5c35b6adeaafba853205dc26bf8`, usign key ID `f06ed19d44db1a83`).
3. Confirm the U-Boot Web Failsafe displayed Size and MD5 before clicking **Boot** or **Update**:
   - RAMBoot FIT: `50128264` bytes · MD5 `2c9cf710343229710320a0f49201a3ca`
   - Sysupgrade: `21955398` bytes · MD5 `043bc31c12c5b64da5ac1d624cdd8e0a`

MD5 is included only for comparison with the bootloader upload display, not as a substitute for SHA-256 or signature verification.

---

## Reporting a Vulnerability

The project maintainer is DINH DUC LOC (nemoforge).

If you discover a security vulnerability in this firmware:

1. **Do not** open a public GitHub Issue containing exploit details or sensitive device identifiers.
2. Use GitHub's private vulnerability reporting (**Security → Advisories → Report a vulnerability**) on `nemoforge/hiveton-h5000m-firmware` if enabled, or contact the repository maintainer privately through an available channel.
3. Include:
   - Firmware version (`1.0.0-r13.2.3-final`) and boot mode (RAMBoot or Persistent).
   - Affected subsystem or endpoint and minimal reproduction steps.
   - Redacted logs/evidence (never include passwords, session cookies, private keys, or unredacted IMEI/IMSI/ICCID/EID values).

No software can be guaranteed 100% free of undiscovered vulnerabilities; security assessments in [STRUCTURE.md](STRUCTURE.md) are strictly scoped to the inspected source, packaged firmware images, and verified test scope. Full live WAN/5G packet capture remains untested.

See [LICENSE.md](LICENSE.md) for applicable first-party terms and preservation of mandatory statutory and third-party license rights.
