# 🚀 Cách sử dụng / How to Use

Pilo Masterkit cung cấp giao diện dòng lệnh (CLI) mạnh mẽ để khởi tạo không gian làm việc cho AI Agent của bạn. Bạn có thể sử dụng chế độ tương tác (Interactive) hoặc truyền tham số trực tiếp (Non-interactive).

## 1. Khởi tạo nhanh (Quick Start)

### Chế độ tương tác (Khuyên dùng / Recommended)
Chế độ này sẽ hiển thị một trình hướng dẫn (Wizard) từng bước để bạn lựa chọn loại sản phẩm, nền tảng triển khai và ngôn ngữ.

```bash
npx @heyai-rules/pilo-masterkit@latest init
```

### Chế độ phi tương tác (Non-interactive)
Dành cho việc thiết lập nhanh hoặc tích hợp vào CI/CD pipeline.

**Cài đặt theo Stack cụ thể:**
```bash
npx @heyai-rules/pilo-masterkit@latest --stack=typescript,python --ai=claude --locale=en
```

**Cài đặt đầy đủ (Full installation):**
```bash
npx @heyai-rules/pilo-masterkit@latest --profile all
```

## 2. Tương tác với AI Agent (Slash Commands)

Sau khi cài đặt, bạn có thể điều khiển AI Agent bằng các lệnh Slash (Slash Commands). 

**Ví dụ một luồng làm việc tiêu chuẩn:**
1. Bắt đầu tính năng mới: Gõ `/plan` để AI lập kế hoạch.
2. Thực thi code: Gõ `/create` hoặc `/tdd` để AI bắt đầu viết code.
3. Kiểm tra lỗi: Gõ `/debug` nếu gặp vấn đề.
4. Đánh giá mã nguồn: Gõ `/code-review` để AI kiểm tra lại chất lượng code.

> [!IMPORTANT]  
> Để xem toàn bộ danh sách lệnh chi tiết, vui lòng truy cập trang **[Các Nhóm quy tắc / Rule Groups](Rule-Groups)**.

---
<table style="width:100%;">
  <tr>
    <td align="left"><b>⬅️ Trước:</b> <a href="Home">Trang chủ / Home</a></td>
    <td align="right"><b>Tiếp theo:</b> <a href="Rule-Groups">Các Nhóm quy tắc / Rule Groups</a> ➡️</td>
  </tr>
</table>


