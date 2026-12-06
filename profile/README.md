<!-- SPDX-License-Identifier: Apache-2.0 -->

<div align="center">

<img src="https://raw.githubusercontent.com/SIU-Sirocco-2026/.github/main/profile/assets/org-banner.png?v=0.2.4" alt="SIU Sirocco Banner" width="100%" />

<h3>Đội sinh viên Trường Đại học Quốc tế Sài Gòn (SIU) phát triển nền tảng headless Sirocco Core và hệ sinh thái ứng dụng nghiệp vụ tích hợp qua HTTP.</h3>

<p>
  <img src="https://img.shields.io/badge/Architecture-1_Core_%2B_2_Apps-0B556B?style=flat-square" alt="Architecture 1 Core + 2 Apps" />
  <a href="https://core.salgo.io.vn"><img src="https://img.shields.io/badge/Trang_giới_thiệu-core.salgo.io.vn-0F766E?style=flat-square" alt="Trang giới thiệu Sirocco Core" /></a>
  <a href="https://schoolops.salgo.io.vn"><img src="https://img.shields.io/badge/Live_Demo-SchoolOps-6A142D?style=flat-square" alt="Live Demo SchoolOps" /></a>
  <a href="https://ecotrack.salgo.io.vn"><img src="https://img.shields.io/badge/Live_Demo-Eco--Track-116D4A?style=flat-square" alt="Live Demo Eco-Track" /></a>
  <img src="https://img.shields.io/badge/Sirocco_Core-v0.2.4-0E7490?style=flat-square" alt="Sirocco Core v0.2.4" />
  <img src="https://img.shields.io/badge/Core_Site-v0.1.0-0F766E?style=flat-square" alt="Core Site v0.1.0" />
  <img src="https://img.shields.io/badge/SchoolOps-v0.2.4-6A142D?style=flat-square" alt="SchoolOps v0.2.4" />
  <a href="https://github.com/SIU-Sirocco-2025/Eco-Track/releases/tag/v2.0.1"><img src="https://img.shields.io/badge/Eco--Track-v2.0.1-116D4A?style=flat-square" alt="Eco-Track v2.0.1" /></a>
  <img src="https://img.shields.io/badge/License-Apache--2.0_%26_GPL--3.0-1F6FEB?style=flat-square" alt="License" />
</p>

</div>

---

## Kiến trúc hệ sinh thái 1 Core · 2 ứng dụng độc lập

Mỗi ứng dụng sở hữu kho mã nguồn, giao diện và cơ sở dữ liệu nghiệp vụ riêng, kết nối với **Sirocco Core** qua HTTP để dùng chung định danh SSO, quản lý danh tính hai tầng, bộ máy quy trình BPMN, bản ghi cấu trúc và lưu trữ tệp có kiểm dịch.

<div align="center">
  <img src="https://raw.githubusercontent.com/SIU-Sirocco-2026/.github/main/profile/assets/org-ecosystem-architecture.svg" alt="Kiến trúc khối chức năng hệ sinh thái SIU Sirocco 2026" width="100%" />
</div>

## Trình diễn trực quan

<div align="center">
  <img src="https://raw.githubusercontent.com/SIU-Sirocco-2026/.github/main/profile/assets/sirocco-ecosystem-demo.gif" alt="Trình diễn Sirocco Core kết nối cùng SchoolOps và Eco-Track" width="94%" />
</div>

## Các dự án, bản chạy thực tế và bản phát hành

| Dự án | Vai trò trong hệ sinh thái | Bản chạy thực tế (VPS) | Bản phát hành | Trạng thái kho |
| --- | --- | --- | --- | --- |
| [**Sirocco Core**](https://github.com/SIU-Sirocco-2026/sirocco-core) | Nền tảng headless cung cấp SSO OIDC, quản lý danh tính hai tầng (`/api/identity-admin`), Gateway phân quyền, Flowable BPMN, bản ghi cấu trúc và lưu trữ tệp kiểm dịch ClamAV. | [core.salgo.io.vn](https://core.salgo.io.vn) · [SSO OIDC Realm `sirocco`](https://auth.salgo.io.vn/realms/sirocco/.well-known/openid-configuration) | [`v0.2.4`](https://github.com/SIU-Sirocco-2026/sirocco-core/releases/tag/v0.2.4) · Apache-2.0 | **Công khai** (`SIU-Sirocco-2026/sirocco-core`) |
| [**Website Sirocco Core**](https://github.com/SIU-Sirocco-2026/sirocco-core-site) | Trang giới thiệu nền tảng Sirocco Core, minh họa kiểm dịch/đối soát, sơ đồ kiến trúc độc lập và video giới thiệu 35 giây (`sirocco-core-site`, 0 phụ thuộc npm khi dựng). | [core.salgo.io.vn](https://core.salgo.io.vn) | [`v0.1.0`](https://github.com/SIU-Sirocco-2026/sirocco-core-site/releases/tag/v0.1.0) · Apache-2.0 | **Công khai** (`SIU-Sirocco-2026/sirocco-core-site`) |
| [**Sirocco SchoolOps**](https://github.com/SIU-Sirocco-2026/sirocco-schoolops) | Ứng dụng vận hành cơ sở vật chất trường học (G01 v4), hồ sơ an toàn hạn chế theo ACL (G03), cổng quản trị kiến trúc góc vuông chuẩn WCAG AA (`/admin.html`) và danh mục 67 phòng SIU đối chiếu (130 bản ghi phòng gồm lưu trữ/demo) · 536 thiết bị mô phỏng. | [schoolops.salgo.io.vn](https://schoolops.salgo.io.vn) · [Quản trị](https://schoolops.salgo.io.vn/admin.html) | [`v0.2.4`](https://github.com/SIU-Sirocco-2026/sirocco-schoolops/releases/tag/v0.2.4) · Apache-2.0 | **Công khai** (`SIU-Sirocco-2026/sirocco-schoolops`) |
| [**Eco-Track**](https://github.com/SIU-Sirocco-2025/Eco-Track) | Hệ thống quan trắc &amp; dự báo chất lượng không khí TP.HCM (OpenAQ v3, LSTM 24h, NGSI-LD), tích hợp xác minh số đo PM2.5 (`review-v2`) qua Core. | [ecotrack.salgo.io.vn](https://ecotrack.salgo.io.vn) · [Review](https://ecotrack.salgo.io.vn/sirocco/review) · [API Docs](https://ecotrack.salgo.io.vn/api/docs) | [`v2.0.1`](https://github.com/SIU-Sirocco-2025/Eco-Track/releases/tag/v2.0.1) · GPL-3.0 | **Công khai** (`SIU-Sirocco-2025/Eco-Track`) |

## Bốn trụ cột kiến trúc

| Trụ cột | Thiết kế thực thi | Kết quả xác minh |
| --- | --- | --- |
| **Phân tách tầng Headless** | SchoolOps dùng PostgreSQL riêng; Eco-Track dùng MongoDB riêng; website giới thiệu tách riêng kho tĩnh `sirocco-core-site`; Core chỉ giữ Identity, Flowable, bản ghi theo namespace và tệp kiểm dịch. | Không trộn UI hay bảng dữ liệu nghiệp vụ vào Core |
| **Cắm/rút ứng dụng &amp; Quản trị danh tính hai tầng** | Connector v2 (`CORE_CONNECTOR_MODE=scoped`), `Client ID` giới hạn scope (`workflow.*`, `records.*`, `objects.*`, `identity.manage`), tách quyền admin ứng dụng khỏi quyền admin Core, đọc chéo trả `HTTP 404`. | Đạt kiểm thử tích hợp PostgreSQL cô lập và 2 ứng dụng chạy song song |
| **Kiểm dịch tệp trước khi dùng** | Tải lên vùng cách ly SeaweedFS → ClamAV quét → `promoteWithReceipt()` trả 5 trường `VerifiedScanReceipt` kèm SHA-256. | Tệp chưa sạch bị chặn trước bước nghiệm thu G01 và `review-v2` |
| **Đối soát &amp; Tái lập** | Outbox/journal giữ `operationId` khi mất phản hồi; mỗi bản phát hành kèm `SOURCE-REVISION`, `SHA256SUMS`, SBOM CycloneDX và kiểm toán phụ thuộc (`0` lỗ hổng). | 58 unit test Core + 55 E2E / unit &amp; script tests SchoolOps + 2 test build Core Site + unit OIDC/outbox Eco-Track |

## Khám phá mã nguồn và Cộng đồng

- **Trang giới thiệu nền tảng:** [core.salgo.io.vn](https://core.salgo.io.vn)
- **Các kho công khai OLP 2026:** [Sirocco Core (`v0.2.4`)](https://github.com/SIU-Sirocco-2026/sirocco-core) · [Website Sirocco Core (`v0.1.0`)](https://github.com/SIU-Sirocco-2026/sirocco-core-site) · [Sirocco SchoolOps (`v0.2.4`)](https://github.com/SIU-Sirocco-2026/sirocco-schoolops) · [Eco-Track (`v2.0.1`)](https://github.com/SIU-Sirocco-2025/Eco-Track)
- **Danh sách kho trong tổ chức:** [github.com/orgs/SIU-Sirocco-2026/repositories](https://github.com/orgs/SIU-Sirocco-2026/repositories)
- **Quy chuẩn cộng đồng:** [Hướng dẫn đóng góp](https://github.com/SIU-Sirocco-2026/.github/blob/main/CONTRIBUTING.md) · [Quy tắc ứng xử](https://github.com/SIU-Sirocco-2026/.github/blob/main/CODE_OF_CONDUCT.md) · [Chính sách bảo mật](https://github.com/SIU-Sirocco-2026/.github/blob/main/SECURITY.md) · [Giấy phép Apache-2.0](https://github.com/SIU-Sirocco-2026/.github/blob/main/LICENSE).
