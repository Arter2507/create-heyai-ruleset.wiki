# 🏗️ Kiến trúc / Architecture

Pilo Masterkit được thiết kế với kiến trúc module hóa, giúp dễ dàng tích hợp vào bất kỳ dự án nào mà không làm thay đổi mã nguồn gốc của bạn.

## 1. Luồng hoạt động (Workflow Architecture)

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

## 2. Cấu trúc thư mục sinh ra (Generated Workspace)

Khi chạy lệnh khởi tạo, Pilo sẽ tự động tạo ra một cấu trúc thư mục "sạch" và sẵn sàng làm việc:

- **`docs/tasks/`**: Quản lý các task đang thực hiện.
- **`docs/plans/`**: Kế hoạch phát triển dài hạn.
- **`PILO_WIKI.md`**: Wiki tự động sinh chứa các lệnh slash phù hợp với Stack và Deploy của bạn.
- **Tệp Cấu hình Động (Dynamic AI Host Files)**: Sinh ra file `GEMINI.md`, `CLAUDE.md` hoặc `AGENTS.md` bản địa hóa 100% (Anh/Việt) chứa các Personalized Triggers.

---
<div align="justify">
  <b>⬅️ Trước:</b> <a href="Customization">Tùy chỉnh / Customization</a> | <b>Tiếp theo:</b> <a href="Coding-Standards">Tiêu chuẩn Code / Coding Standards</a> <b>➡️</b>
</div>