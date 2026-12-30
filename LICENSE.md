# Proprietary Firmware End-User License Agreement and Intellectual Property Protection Policy
# Thỏa Thuận Cấp Phép Người Dùng Cuối Firmware Độc Quyền và Chính Sách Bảo Vệ Sở Hữu Trí Tuệ

> **Distribution Model for Independently Owned First-Party Components / Mô Hình Phân Phối Cho Thành Phần Do Tác Giả Tự Phát Triển Độc Lập:**  
> **Free to Use — Non-Commercial — Proprietary — All Rights Reserved**  
> **Miễn Phí Sử Dụng — Phi Thương Mại — Độc Quyền — Bảo Lưu Mọi Quyền**
>
> **Important Legal Notice / Lưu Ý Pháp Lý Quan Trọng:** This document applies **only** to original, independently owned first-party components of the project. It does **not** override, restrict, or supersede any rights granted by upstream open-source or third-party licenses (see Section 7 and [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md)). The copyright holder is identified in Section 1. Qualified legal review and fulfillment of all applicable third-party redistribution obligations remain necessary before continuing public distribution. / Chủ sở hữu bản quyền được ghi tại Mục 1. Việc rà soát pháp lý chuyên môn và thực hiện đầy đủ các nghĩa vụ phân phối lại của bên thứ ba vẫn cần được hoàn tất trước khi tiếp tục phân phối công khai.

---

## 1. Copyright Notice & Ownership Scope / Thông Báo Bản Quyền & Phạm Vi Sở Hữu

- **Copyright Holder / Chủ Sở Hữu Bản Quyền:** DINH DUC LOC
- **Developer Identity / Danh Tính Nhà Phát Triển:** `nemoforge` *(Git development identifier: `H5000M Firmware Project`)*
- **Project Name / Tên Dự Án:** Hiveton H5000M Custom Rust Firmware *(descriptive hardware reference only; see Section 4)*
- **Official Firmware Identity / Định Danh Firmware Chính Thức:** `R13.2.3-final Community Edition` (`1.0.0-r13.2.3-final`, source baseline commit `d8573f4b1ddca9183f7841887a82a33d63944260`, tag `v1.0.0-r13.2.3-final`)
- **Copyright Years / Năm Bản Quyền:** `© 2025–2026 DINH DUC LOC. All Rights Reserved.`

### Ownership Classification / Phân Loại Quyền Sở Hữu

| Component Category / Nhóm Thành Phần | Legal Ownership / Quyền Sở Hữu | Governing License / Giấy Phép Điều Chỉnh |
|---|---|---|
| **Original First-Party Rust Backend** (`backend/crates/h5000m-{protocol,hal,sysd,api,thermal-guard}`), **Original First-Party React Frontend** (`frontend/src/`, `frontend/dev/`), **Original UI Designs & Visual Assets**, **Original Build/Verification/Bootstrap Scripts** (`scripts/`, `tests/`), **Original Root Documentation** (`README.md`, `AGENTS.md`, `STRUCTURE.md`, `LICENSE.md`), **Original Project Branding** | Independently owned by the Copyright Holder *(first-party Cargo `license-file = "../LICENSE.md"`, `publish = false`, OpenWrt `PKG_LICENSE:=LicenseRef-H5000M-Proprietary`, and `scripts/generate-sbom.py` aligned for future releases; frozen `R13.2.3-final @ d8573f4` artifacts preserved unchanged)* | **This `LICENSE.md` (Proprietary — Non-Commercial — All Rights Reserved)** |
| **First-Party Patches & Modifications to Upstream Copyleft Software** (`patches/preinit/`, `patches/f021-source-backports/`, `patches/lpac-v2.3.0-h5000m-tls.patch`, `overlay/lib/preinit/05_set_preinit_iface`, `overlay/lib/wifi/mac80211.uc`) | First-party modifications derived from upstream open-source works | **Upstream copyleft license applies** (`GPL-2.0-only` for OpenWrt/ImmortalWrt/Linux derivatives; `AGPL-3.0-only` / `LGPL-2.1-only` for `lpac` patches) |
| **ImmortalWrt `v25.12.2` & Linux Kernel `6.12.103`** | Upstream ImmortalWrt, OpenWrt, and Linux kernel contributors | `GPL-2.0-only` and respective upstream OSS licenses |
| **MediaTek Drivers & Binary Firmware Blobs** (`mt7996e`, `kmod-mt7992-23-firmware`, `eip197-mini-firmware`, `mt7987-2p5g-phy-firmware`) & **`wireless-regdb-2026.09.03`** | MediaTek / Ralink / OpenWrt `mt76` / Linux `wireless-regdb` authors | `ISC` (`wireless-regdb`), `BSD-3-Clause-Clear` / Ralink-MediaTek binary firmware license (`mt7992`), MediaTek proprietary firmware terms (`eip197`, `mt7987-phy`) |
| **`lpac` (`v2.3.0`) & eUICC Libraries** | ESTKME TECHNOLOGY LIMITED & upstream contributors | `AGPL-3.0-only` (`src/`, `driver/`, `utils/`), `LGPL-2.1-only` (`euicc/`), `MIT` (`cjson/`) |
| **Rust Crates (`backend/Cargo.lock`) & JS/TS Runtime Packages (`frontend/package-lock.json`)** | Respective upstream crate/package authors | `MIT`, `Apache-2.0`, `ISC`, `BSD-3-Clause`, `BSD-2-Clause`, `Zlib`, `0BSD`, `Unicode-3.0`, etc. (422 components audited in `sbom-cyclonedx.json`) |

No ownership is claimed over any third-party intellectual property, upstream software, hardware trademarks, or third-party binary firmware. Nothing in this document retroactively revokes any rights validly granted under any prior license.

---

## 2. Limited End-User Permission / Quyền Sử Dụng Giới Hạn Cho Người Dùng Cuối

**English:** Subject to compliance with this Agreement, the Copyright Holder grants you a limited, revocable (for breach), non-exclusive, non-transferable, non-sublicensable, **personal and non-commercial** license to:
1. Download official firmware images published by the Copyright Holder;
2. Install and execute the official firmware on compatible Hiveton H5000M hardware that you own or are authorized to administer;
3. Use the firmware's intended router management, networking, security, and diagnostic features for personal, non-commercial purposes;
4. Maintain necessary personal backup copies of the official firmware and your own device configurations; and
5. Receive and install official updates if and when made available by the Copyright Holder.

Downloading, installing, or using the firmware does **not** transfer any ownership or title in the Copyright Holder's intellectual property.

**Tiếng Việt:** Với điều kiện tuân thủ Thỏa Thuận này, Chủ Sở Hữu Bản Quyền cấp cho bạn quyền sử dụng có giới hạn, không độc quyền, không thể chuyển nhượng, không được cấp phép lại, chỉ phục vụ mục đích **cá nhân và phi thương mại** để:
1. Tải về bản firmware chính thức do Chủ Sở Hữu Bản Quyền phát hành;
2. Cài đặt và vận hành firmware chính thức trên phần cứng Hiveton H5000M tương thích thuộc quyền sở hữu hoặc quyền quản trị hợp pháp của bạn;
3. Sử dụng các chức năng quản trị router, mạng, bảo mật và chẩn đoán đúng mục đích cho nhu cầu cá nhân, phi thương mại;
4. Lưu giữ bản sao lưu cá nhân cần thiết của firmware chính thức và cấu hình thiết bị của riêng bạn; và
5. Nhận và cài đặt các bản cập nhật chính thức khi được Chủ Sở Hữu Bản Quyền cung cấp.

Việc tải về, cài đặt hoặc sử dụng firmware **không** chuyển giao quyền sở hữu trí tuệ đối với các thành phần độc quyền của Chủ Sở Hữu Bản Quyền.

---

## 3. Prohibited Activities (Proprietary First-Party Components Only) / Hành Vi Bị Cấm (Chỉ Áp Dụng Thành Phần Độc Quyền Của Tác Giả)

**English:** For independently owned proprietary first-party components — and **strictly to the maximum extent permitted by applicable law** — you may **not**, without prior written permission from the Copyright Holder:
- Copy or reproduce proprietary source code, binaries, or UI assets beyond permitted personal installation and backup;
- Redistribute, republish, mirror for commercial gain, or repackage proprietary components;
- Modify, translate, adapt, or create derivative works from proprietary components;
- Reverse engineer, decompile, disassemble, or extract proprietary implementation details;
- Sublicense, rent, lease, sell, resell, or commercially exploit proprietary components;
- Distribute proprietary components as white-label, OEM, paid firmware bundles, or incorporate them into commercial hardware/software products or paid installation services.

**Mandatory Legal Exceptions:** Nothing in this Section restricts activities expressly permitted by mandatory applicable law (including statutory interoperability, lawful backup, or applicable security research rights where protected by law) or any rights granted under third-party open-source licenses (Section 7).

**Tiếng Việt:** Đối với các thành phần độc quyền thuộc sở hữu độc lập của Tác Giả — và **trong phạm vi tối đa được pháp luật hiện hành cho phép** — bạn **không được phép** thực hiện các hành vi sau khi chưa có sự đồng ý bằng văn bản của Chủ Sở Hữu Bản Quyền:
- Sao chép mã nguồn, tệp nhị phân hoặc tài nguyên giao diện độc quyền vượt quá phạm vi cài đặt và sao lưu cá nhân được phép;
- Phân phối lại, đăng tải lại, hoặc đóng gói lại trái phép thành phần độc quyền;
- Sửa đổi, chuyển thể hoặc tạo tác phẩm phái sinh từ thành phần độc quyền;
- Dịch ngược (reverse engineer), biên dịch ngược (decompile), giải mã hợp ngữ (disassemble) hoặc trích xuất chi tiết triển khai độc quyền;
- Cấp phép lại, bán, bán lại, khai thác thương mại, phân phối có thu phí, đóng nhãn trắng (white-label / OEM), hoặc tích hợp vào sản phẩm/dịch vụ thương mại.

**Ngoại Lệ Pháp Lý Bắt Buộc:** Không có điều khoản nào trong Mục này hạn chế các quyền được pháp luật bắt buộc cho phép (như quyền tương thích hệ thống, sao lưu hợp pháp hoặc nghiên cứu bảo mật trong phạm vi pháp luật bảo vệ) hoặc các quyền được cấp theo giấy phép mã nguồn mở của bên thứ ba (Mục 7).

---

## 4. Author Attribution & Brand Protection / Ghi Nhận Tác Giả & Bảo Vệ Thương Hiệu

**English:** Without prior written authorization, no party may:
- Remove, obscure, or alter legitimate copyright notices, license notices, or author attribution in proprietary materials;
- Replace the original author's identity with another person or entity, misrepresent authorship, or claim ownership of the original project;
- Rebrand proprietary firmware builds for redistribution, impersonate official maintainers, or publish unofficial builds disguised as official releases;
- Use the Copyright Holder's original project logos, trade dress, or branding without written permission, or falsely claim official certification or endorsement.

**Third-Party Trademarks:** **Hiveton**, **MediaTek**, **Filogic**, **Quectel**, **Realtek**, **ImmortalWrt**, **OpenWrt**, **Linux**, **Rust**, **React**, **WireGuard**, and **Wi-Fi** are trademarks or registered trademarks of their respective owners. The Copyright Holder claims **no ownership** of any third-party trademark; all references in this project are purely descriptive to identify hardware compatibility and upstream software.

**Tiếng Việt:** Khi chưa có văn bản cho phép, không tổ chức/cá nhân nào được:
- Gỡ bỏ, che khuất hoặc sửa đổi thông báo bản quyền, thông báo giấy phép hoặc thông tin ghi nhận tác giả hợp lệ trong tài liệu/mã độc quyền;
- Thay thế danh tính tác giả gốc bằng danh tính khác, mạo nhận quyền tác giả hoặc tự nhận sở hữu dự án gốc;
- Đổi nhãn hiệu firmware độc quyền để phân phối lại, mạo danh người duy trì chính thức hoặc phát hành bản sửa đổi không chính thức dưới danh nghĩa bản phát hành chính thức;
- Sử dụng biểu trưng/thương hiệu riêng của Chủ Sở Hữu Bản Quyền khi chưa được phép hoặc tuyên bố sai lệch về chứng nhận/bảo trợ chính thức.

**Nhãn Hiệu Bên Thứ Ba:** `Hiveton`, `MediaTek`, `Filogic`, `Quectel`, `Realtek`, `ImmortalWrt`, `OpenWrt`, `Linux`, `Rust`, `React`, `WireGuard` và `Wi-Fi` là nhãn hiệu của các chủ sở hữu tương ứng. Chủ Sở Hữu Bản Quyền **không tuyên bố sở hữu** bất kỳ nhãn hiệu bên thứ ba nào; mọi trích dẫn chỉ mang tính mô tả tương thích phần cứng và phần mềm thượng nguồn.

---

## 5. Commercial Licensing / Cấp Phép Thương Mại

**English:** Any commercial use of independently owned proprietary first-party components requires a separate written commercial license from the Copyright Holder. Restricted commercial uses include: selling firmware images or pre-flashed commercial bundles containing proprietary components, paid installation/provisioning services relying on proprietary components, OEM/white-label distribution, commercial product integration, or subscription-based resale. These restrictions apply **only** to proprietary first-party components and do **not** restrict commercial use of third-party open-source components where their respective licenses permit commercial use.

**Tiếng Việt:** Mọi hình thức sử dụng thương mại đối với các thành phần độc quyền thuộc sở hữu độc lập của Tác Giả đều phải có thỏa thuận cấp phép thương mại riêng bằng văn bản từ Chủ Sở Hữu Bản Quyền (bao gồm bán firmware, bán kèm thiết bị thương mại, dịch vụ cài đặt thu phí dùng thành phần độc quyền, phân phối OEM/nhãn trắng, tích hợp thương mại hoặc bán lại dạng thuê bao). Hạn chế này **không** áp dụng cho các thành phần mã nguồn mở bên thứ ba mà giấy phép gốc của chúng cho phép sử dụng thương mại.

---

## 6. Official Firmware Distribution & Authenticity / Phân Phối Chính Thức & Xác Thực Tính Toàn Vẹn

- Official firmware images are identified exclusively by their published **SHA-256 digests** (`SHA256SUMS.txt`) and **Ed25519 / `ucert` cryptographic signatures** verified against the official public key in `overlay/etc/h5000m/firmware.pub` (`3f06009005298194da14cdf33d5ad950dec5d5c35b6adeaafba853205dc26bf8`, usign key ID `f06ed19d44db1a83`).
- Unofficial or modified images must **not** be misrepresented as official releases and are neither authenticated nor endorsed by the Copyright Holder.
- **Clarification:** Cryptographic signing establishes release authenticity and integrity only; it is **not** intended to, and does not, cancel or restrict any user's lawful modification or redistribution rights over third-party open-source components under their respective licenses.

---

## 7. Third-Party Open-Source License Precedence / Ưu Tiên Hiệu Lực Của Giấy Phép Mã Nguồn Mở Bên Thứ Ba

**English:** **In the event of any conflict between this `LICENSE.md` and the license of any third-party component, the applicable third-party license strictly prevails for that component.** Nothing in this Agreement shall:
- Remove, limit, or impair any rights granted under **GPL-2.0**, **GPL-3.0**, **AGPL-3.0** (including AGPL-3.0 Section 13 remote network interaction source obligations for modified `lpac`), **LGPL-2.1 / LGPL-3.0**, **MIT**, **ISC**, **Apache-2.0**, **BSD**, or any other applicable open-source license;
- Restrict lawful copying, modification, or redistribution of third-party open-source components;
- Prevent legally required corresponding source-code disclosure; or
- Waive or limit mandatory statutory user rights.

Complete third-party notices, verbatim Ralink/MediaTek binary firmware notices, and AGPL-3.0 §13 corresponding source references are maintained in **[`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md)** and `dist/r13.2.3-final-custom-firmware/sbom-cyclonedx.json`.

**Tiếng Việt:** **Nếu có bất kỳ xung đột nào giữa `LICENSE.md` này với giấy phép của bất kỳ thành phần bên thứ ba nào, giấy phép bên thứ ba tương ứng sẽ được ưu tiên áp dụng tuyệt đối cho thành phần đó.** Không có điều khoản nào trong Thỏa Thuận này được phép:
- Tước bỏ hoặc hạn chế quyền theo **GPL-2.0**, **GPL-3.0**, **AGPL-3.0** (bao gồm nghĩa vụ cung cấp mã nguồn tương ứng theo Điều 13 AGPL-3.0 đối với `lpac` đã vá), **LGPL**, **MIT**, **ISC**, **Apache-2.0**, **BSD** hoặc giấy phép mã nguồn mở hợp lệ khác;
- Ngăn cản việc phân phối lại hợp pháp hoặc công bố mã nguồn tương ứng bắt buộc theo luật;
- Xóa bỏ các quyền theo luật định của người dùng.

---

## 8. Warranty Disclaimer & Limitation of Liability / Từ Chối Bảo Hành & Giới Hạn Trách Nhiệm

**English:** To the maximum extent permitted by applicable law:
- The firmware is provided **"AS IS"** and **"AS AVAILABLE"**, without warranties of any kind (express, implied, or statutory), including implied warranties of merchantability, fitness for a particular purpose, non-infringement, or uninterrupted/error-free operation.
- **Hardware & Recovery Responsibility:** The Hiveton H5000M uses single-slot GPT eMMC storage without A/B rollback. You are solely responsible for verifying hardware compatibility, maintaining backups, and following installation/recovery procedures.
- **Lawful Radio & Network Compliance:** No commercial FCC, CE, VN-MIC, or SRRC certification is claimed. You are solely responsible for complying with applicable radio spectrum, TX power, DFS, telecommunications, and network security laws in your jurisdiction.
- **Limitation of Liability:** Except where prohibited by mandatory law (such as non-excludable consumer protection statutes, gross negligence, or willful misconduct where applicable), the Copyright Holder shall not be liable for any indirect, incidental, special, consequential, or punitive damages, hardware bricking, loss of data, or network downtime arising from use or inability to use the firmware.

**Tiếng Việt:** Trong phạm vi tối đa pháp luật cho phép, firmware được cung cấp theo nguyên trạng (**"AS IS"**), không kèm bất kỳ cam kết bảo hành nào về tính không gián đoạn hay tương thích tuyệt đối. Người dùng tự chịu trách nhiệm về kiểm tra tương thích phần cứng, sao lưu dữ liệu, khôi phục thiết bị, và tuân thủ pháp luật về tần số vô tuyến điện, công suất phát, DFS, viễn thông và an toàn mạng tại quốc gia sở tại. Chủ Sở Hữu Bản Quyền không chịu trách nhiệm đối với thiệt hại gián tiếp, hỏng phần cứng hoặc mất dữ liệu phát sinh từ việc sử dụng firmware, **ngoại trừ các trường hợp trách nhiệm bắt buộc không thể loại trừ theo quy định pháp luật bảo vệ người tiêu dùng hiện hành**.

---

## 9. Termination / Chấm Dứt Giấy Phép

Your rights under this Agreement with respect to **independently owned proprietary first-party components** terminate automatically if you materially breach Sections 2, 3, 4, or 5. Upon termination, you must cease unauthorized use or distribution of proprietary components. **Termination of this Agreement does not revoke or affect any independent rights you hold under third-party open-source licenses.**

Quyền sử dụng các **thành phần độc quyền của Tác Giả** theo Thỏa Thuận này tự động chấm dứt nếu bạn vi phạm nghiêm trọng Mục 2, 3, 4 hoặc 5. **Việc chấm dứt Thỏa Thuận này không tước bỏ các quyền độc lập bạn có theo giấy phép mã nguồn mở của bên thứ ba.**

---

## 10. Legal Accuracy & Pre-Publication Review Notice / Tính Chính Xác Pháp Lý & Lưu Ý Rà Soát Trước Khi Phát Hành Công Khai

- Enforceability of specific provisions (including reverse-engineering restrictions and liability limitations) varies by jurisdiction; if any provision is held unenforceable, the remaining provisions continue in full force.
- **Pre-Publication Items Requiring Owner Action & Professional Legal Review:**
  1. The copyright holder is identified in Section 1 as DINH DUC LOC (developer identity: `nemoforge`). The copyright holder should confirm the exact legal spelling, ownership and authority to license the independently owned first-party components, and obtain qualified legal review. / Chủ sở hữu bản quyền được ghi tại Mục 1 là DINH DUC LOC (danh tính nhà phát triển: `nemoforge`). Chủ sở hữu cần xác nhận cách ghi tên pháp lý, quyền sở hữu và thẩm quyền cấp phép đối với các thành phần tự phát triển độc lập, đồng thời thực hiện rà soát pháp lý chuyên môn.
  2. **Legacy Metadata & Prior Rights:** Local Git configuration and author history alone do not establish whether earlier copies were distributed or licensed to other parties. First-party `backend/Cargo.toml` (`license-file = "../LICENSE.md"`, `publish = false`), `openwrt-packages/*/Makefile` (`PKG_LICENSE:=LicenseRef-H5000M-Proprietary`), and `scripts/generate-sbom.py` are now aligned with this `LICENSE.md` for future releases; frozen `R13.2.3-final @ d8573f4` artifacts remain byte-for-byte untouched. Nothing in this document retroactively revokes any rights validly granted under earlier `Apache-2.0 OR MIT` metadata or any other applicable prior license, whether a copy was distributed publicly or privately.
  3. **Mandatory Upstream Redistribution Blockers Before Public Binary Release:**
     - `AGPL-3.0-only` §13 (`lpac`): **Ready locally** — `third_party_sources/lpac-v2.3.0.tar.gz`, `patches/lpac-v2.3.0-h5000m-tls.patch`, and `scripts/build-lpac-aarch64.sh` are self-contained in the repository and must accompany any public or networked binary distribution.
     - `GPL-2.0-only` / `LGPL-2.1-only` (Linux `6.12.103`, ImmortalWrt `v25.12.2`, and 227 pinned APKs including F-021 `musl`/`ucode` patches): **Not yet self-contained for public binary release** — prior to public binary distribution, the publisher must host the Complete Corresponding Source archive (GPL-2.0 §3(a)) or accompany binaries with a valid 3-year written source offer naming a fulfillment contact (GPL-2.0 §3(b)); pointing only to upstream GitHub URLs is insufficient.
     - MediaTek binary firmware blobs (`eip197-mini-firmware`, `mt7987-2p5g-phy-firmware`, `kmod-mt7992-23-firmware`): Confirm upstream MediaTek/ImmortalWrt binary redistribution terms (verbatim Ralink/MediaTek notice for `kmod-mt7992-23-firmware` is already preserved in [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md)).
