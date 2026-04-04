# 🤖 Pilo Masterkit

  <p><b>The ultimate AI Coding Assistant standardizer and workspace initializer.</b></p>

[![NPM version](https://img.shields.io/npm/v/@heyai-rules/pilo-masterkit.svg?style=for-the-badge&color=blue)](https://www.npmjs.com/package/@heyai-rules/pilo-masterkit)
[![Latest Release](https://img.shields.io/badge/Release-v2.2.0-orange.svg?style=for-the-badge)](https://github.com/Arter2507/pilo-masterkit/releases)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg?style=for-the-badge)](https://opensource.org/licenses/Apache-2.0)

</div>

---

## 🎯 Mục đích dự án / Project Purpose

`Pilo Masterkit` biến một AI Coding Assistant thông thường thành **Đội ngũ Đặc nhiệm AI (AI Task Force)** có kỷ luật. Công cụ này thiết lập "não bộ" tập trung ngay tại môi trường phát triển của bạn, giải quyết vấn đề mất ngữ cảnh, áp dụng các lệnh chuẩn hóa, quy tắc phát triển nghiêm ngặt và hệ thống thiết kế chất lượng cao.

## ✨ Tính năng chính / Key Features

- **Môi trường Làm việc Sạch (Project Context Initializer)**: Tự động khởi tạo cấu trúc thư mục sẵn sàng làm việc (`docs/tasks`, `docs/plans`,...).
- **Tệp Cấu hình Động (Dynamic AI Host Files)**: Sinh ra file `GEMINI.md`, `CLAUDE.md` hoặc `AGENTS.md` bản địa hóa 100%.
- **Giao diện CLI v2.2**: Trình hướng dẫn tương tác với 8 loại sản phẩm, nền tảng triển khai và trigger cá nhân hóa.
- **Wiki Tự động (Auto-Generated Wiki)**: `PILO_WIKI.md` được tạo tự động với các lệnh slash phù hợp Stack và Deploy của bạn.
- **Nền tảng Triển khai (Deployment Target)**: Chọn Vercel, GitHub Pages, Docker hoặc Tùy chọn — Agent sẽ tối ưu hóa theo.
- **Song ngữ 100% (Bilingual Support)**: Toàn bộ CLI, AI hosts và tài liệu hỗ trợ Tiếng Anh và Tiếng Việt.

## 🏗️ Kiến trúc luồng làm việc / Workflow Architecture

```mermaid
graph TD
    A["Start: npx @heyai-rules/pilo-masterkit"] --> B[Interactive CLI v2.2]
    B --> C{Select Parameters}
    C -->|Language| D[EN / VI]
    C -->|Product Type| E["Landing Page / Webapp / Cross-Platform / Desktop / Mobile / API / SDK / Research"]
    C -->|Deploy Target| F["Vercel / GitHub Pages / Docker / Custom"]
    C -->|Agent Name| G["Personalized Triggers"]
    D & E & F & G --> H[Generate Workspace + PILO_WIKI.md]
    H --> I["AI Task Force Ready"]
```
---
<div align="right">
  <b>Tiếp theo:</b> <a href="How-to-Use">Cách sử dụng / How to Use</a> ➡️
</div>