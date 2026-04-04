# 🎛️ Tùy chỉnh / Customization

Pilo Masterkit được thiết kế để hoàn toàn có thể mở rộng và tùy chỉnh theo nhu cầu riêng của dự án hoặc tổ chức của bạn.

## 1. Tự tạo Slash Command của riêng bạn

Hệ thống lệnh của Pilo không bị đóng cứng. AI Agent được thiết lập để đọc các file workflow tương ứng mỗi khi bạn gọi một lệnh slash.

> [!TIP]
> **Pro Tip**: Agent sẽ tự động đọc file workflow tương ứng trong thư mục `.agent/workflows/` mỗi khi bạn gọi lệnh slash. 
> 
> **Cách tạo lệnh mới:** Bạn hoàn toàn có thể tự tạo lệnh mới bằng cách thêm một file `.md` (ví dụ: `my-custom-command.md`) vào thư mục `.agent/workflows/`. Sau đó, bạn chỉ cần gõ `/my-custom-command` trong khung chat với AI.

``` 
* Có thể dùng `/skill-creator` để tự tạo skill / kĩ năng mới phụ thuộc vào dự án của bạn *
```

## 2. PILO_WIKI.md Tự động

Khi bạn chạy lệnh khởi tạo `npx @heyai-rules/pilo-masterkit init`, dự án của bạn sẽ tự động sinh ra một file **`PILO_WIKI.md`**.
- File này chứa danh sách các lệnh được **may đo riêng (tailored)** cho Stack công nghệ và Nền tảng Deploy mà bạn đã chọn.
- Bạn có thể chỉnh sửa file này để team của bạn có một tài liệu tham khảo nội bộ chuẩn xác nhất.

## 3. Tùy chỉnh AI Host Files

Pilo Masterkit hỗ trợ tạo file cấu hình cho nhiều nền tảng AI khác nhau:
- `GEMINI.md` (Dành cho Google Gemini)
- `CLAUDE.md` (Dành cho Anthropic Claude)
- `AGENTS.md` (Dành cho các AI Coding Assistant chung như Cursor, Copilot, Windsurf...)

Các file này được sinh ra hoàn toàn bằng ngôn ngữ bạn chọn (Anh/Việt) và chứa các **Personalized Triggers** (Tên gọi riêng của Agent). Bạn có thể mở các file này ra và thêm bớt các "System Prompt" đặc thù của công ty bạn vào đó.

---
<div align="justify">
  <b>⬅️ Trước:</b> <a href="Rule-Groups">Các Nhóm quy tắc / Rule Groups</a> | <b>Tiếp theo:</b> <a href="Architecture">Kiến trúc / Architecture</a> <b>➡️</b>
</div>