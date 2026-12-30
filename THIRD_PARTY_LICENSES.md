# Third-Party Licenses & Redistribution Notices — Hiveton H5000M Custom Rust Firmware

**Copyright holder:** DINH DUC LOC  
**Developer / Maintainer:** [nemoforge](https://github.com/nemoforge)  
**Copyright:** © 2025–2026 DINH DUC LOC. All rights reserved for independently owned proprietary first-party components only. Third-party licenses and previously granted rights remain unaffected.

This document summarizes the licensing obligations for first-party code and third-party components shipped in **Hiveton H5000M Custom Rust Firmware (`1.0.0-r13.2.3-final`)**.
For the machine-readable 422-component inventory, see `sbom-cyclonedx.json` in the [release assets](https://github.com/nemoforge/hiveton-h5000m-firmware/releases/tag/v1.0.0-r13.2.3). Implementation paths below refer to the development tree, not necessarily files in the public documentation repository.

## 1. First-Party Source Code & Licensing Boundary

- **Independently Owned First-Party Components** (`backend/crates/h5000m-{protocol,hal,sysd,api,thermal-guard}`, `frontend/`, `scripts/`, `tests/`, root documentation, and original project branding): governed by **[LICENSE.md](LICENSE.md)** (*Free to Use — Non-Commercial — Proprietary — All Rights Reserved*) to the extent independently owned and legally eligible. First-party metadata in `backend/Cargo.toml` (`license-file = "../LICENSE.md"`, `publish = false`), `openwrt-packages/*/Makefile` (`PKG_LICENSE:=LicenseRef-H5000M-Proprietary`), and `scripts/generate-sbom.py` has been aligned for future releases without retroactively revoking any rights validly granted under prior metadata. The frozen `R13.2.3-final @ d8573f4` firmware artifacts and original SBOM remain unchanged.
- **First-Party Patches to Upstream Copyleft Works** (`patches/preinit/`, `patches/f021-source-backports/`, `patches/lpac-v2.3.0-h5000m-tls.patch`, `overlay/lib/preinit/05_set_preinit_iface`, `overlay/lib/wifi/mac80211.uc`): governed by their respective upstream copyleft licenses (`GPL-2.0-only` / `AGPL-3.0-only` / `LGPL-2.1-only`, as applicable).
- **Vendor Extraction:** No binaries, kernel modules, web assets, scripts, or calibration files extracted from proprietary `HiGoROS` or vendor `mt_wifi.ko` were identified in the inspected distribution.
- The copyright holder claims no ownership of third-party intellectual property. All original third-party notices, rights and obligations remain applicable.

## 2. Linux Kernel & ImmortalWrt Userspace (`GPL-2.0-only` & Mixed OSS)

- **Linux Kernel `6.12.103`** (`GPL-2.0-only`) and **227 Pinned ImmortalWrt `v25.12.2` APKs** (`GPL-2.0`, `GPL-2.0-only`, `LGPL-2.1`, `BSD-3-Clause`, `ISC`, `MIT`, `Apache-2.0`, `MPL-2.0`):
  - Upstream reference commit pinned in `PLATFORM_LOCK.json`: `immortalwrt/immortalwrt @ 4fc16f2985a358bd43bb522e43f05395fcbd6ed5` (`v25.12.2`).
  - Backported `musl`/`ucode` patches (CVE-2026-107891 / F-021) are maintained in `patches/f021-source-backports/` (`BACKPORT_PATCHES.sha256`). The release GPL modification archive includes project modifications but is not by itself the complete corresponding source.
  - **Public Binary Distribution Readiness (`NOT YET SELF-CONTAINED`):** Complete Corresponding Source for the shipped GPL/LGPL components, including applicable configurations, modifications and build materials, remains to be made available through a method permitted by each applicable license. For GPL-2.0, this includes the corresponding-source distribution option under §3(a), or a compliant written offer under §3(b) where applicable, valid for at least three years. An upstream repository link alone is not proof of compliance. LGPL-specific requirements must also be satisfied.

## 3. `lpac` eUICC Utility (`AGPL-3.0-only` §13 / `LGPL-2.1-only` / `MIT`)

- **Packaged Binary:** `overlay/usr/bin/lpac` (`v2.3.0-h5000m-tls`, SHA-256 `53c089f4926e8ae576866535acd41296170ca46df611d6b674aa9be990a45c49`).
- **Upstream Source:** `estkme-group/lpac` `v2.3.0`, pinned tarball cached at `third_party_sources/lpac-v2.3.0.tar.gz` (SHA-256 `661dffbd1e9e5732dab4a0bb0a9837d4906c8c66bd748bda262fe3e8d3e420f6`).
- **Audited Subdirectory Licenses (`lpac-2.3.0/REUSE.toml`, Copyright 2023–2025 ESTKME TECHNOLOGY LIMITED, Hong Kong):**
  - `src/**`, `driver/**`, `utils/**`: `AGPL-3.0-only`
  - `euicc/**`: `LGPL-2.1-only` (upstream dual `LGPL-2.1-only OR LicenseRef-ESTKME-Commercial`)
  - `cjson/**`, build/docs: `MIT` (`dlfcn-win32/` excluded on Linux)
- **Project Patch:** `patches/lpac-v2.3.0-h5000m-tls.patch` (SHA-256 `267e6691e6c529aeb8e62171cbaec62ec63de1ff9be13f4685ab3b6838fec9af`), built by `scripts/build-lpac-aarch64.sh`.
- **AGPL-3.0 §13 Obligation:** `lpac` is executed as a standalone OS subprocess by `h5000m-sysd` (not linked into Rust crates). The project maintains its upstream tarball, patch and build script and has prepared `lpac-v2.3.0-h5000m-tls-corresponding-source.tar.gz` in the release assets. Complete corresponding-source obligations for binary distribution and applicable remote network interaction must be met; archive availability alone does not establish full compliance.

## 4. `wireless-regdb` (`ISC`)

- **Packaged Files:** `overlay/lib/firmware/regulatory.db` (SHA-256 `7e236caecd939c8ec98be4870bf30422f28ffef2565a38aaaa2d9ddabd0c2641`) & `regulatory.db.p7s` (SHA-256 `50332f0db09b8bcc719235ec4985c27377f2cc2f42abb7b5dcf951866c5a888a`).
- **Source:** Unmodified Linux kernel upstream `wireless-regdb-2026.09.03` (`ISC`), CMS PKCS#7 verified against `CN=wens` (`configs/wireless-regdb-provenance.json`).

## 5. MediaTek / Ralink Binary Firmware Blobs

- **`kmod-mt7992-23-firmware`** (`mt7992_*_23.bin`, `mt7992_eeprom_23_2i5i.bin`, OpenWrt `mt76` commit `39c960c3ada558b4c2e7915772483d3731573d09`):
  - OpenWrt package metadata declares `BSD-3-Clause-Clear`; upstream `openwrt/mt76/firmware/LICENSE` governs the binary blobs. The supplied notice excerpt states:
    > Copyright (c) 2014, Ralink, A MediaTek Company. All rights reserved.
    > Redistribution and use in binary form, without modification, are permitted provided that the following conditions are met:
    > - Redistributions must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
    > - Neither the name of Ralink, A MediaTek Company nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.
    > - Reverse engineering, decompilation, or disassembly of this software is not permitted.
    > - Limited patent license for OSI-approved open-source operating systems; provided "AS IS" without warranty of any kind.
  - This excerpt is not a replacement for the complete original notice, conditions and disclaimer; the exact applicable upstream license must accompany distribution.
- **`eip197-mini-firmware` (`LicenseRef-MediaTek-EIP197-Firmware`) & `mt7987-2p5g-phy-firmware` (`LicenseRef-MediaTek-PHY-Firmware`):**
  - Packaged unmodified by ImmortalWrt `v25.12.2`. Actual redistribution permissions and required notices must be confirmed before public binary distribution, including free community distribution. Packaging by an upstream project alone does not establish permission for further redistribution.

## 6. Frontend Runtime & Rust Crate Dependencies

- **Frontend runtime** (`frontend/package-lock.json`, bundled locally inside `/usr/share/h5000m-ui/`, zero CDN):
  - `react@19.3.1`, `react-dom@19.3.1`, `scheduler@0.28.0`, `uqr@0.1.3` (`MIT`)
  - `lucide-react@1.91.0` (`ISC`)
  - `jsqr@1.4.0` (`Apache-2.0`) — bundled inside the local Web Worker (`esimQr.worker-*.js`) for offline GSMA SGP.22 QR decoding.
- **Rust crate dependencies** (`backend/Cargo.lock`): The documented SBOM audit reports `0` missing SPDX license expressions (`MIT`, `Apache-2.0`, `ISC`, `BSD-3-Clause`, `BSD-2-Clause`, `Zlib`, `Unicode-3.0`, `0BSD`, `Unlicense`). Preserve all applicable license texts, attribution, and notices.

## 7. Distribution Status

This document is a licensing inventory, not legal clearance. The corresponding-source and MediaTek redistribution issues above remain unresolved in the supplied project records. Complete the required source distribution and notices before making firmware binaries publicly available. See [LICENSE.md](LICENSE.md) for proprietary licensing boundaries and preservation of prior rights.
