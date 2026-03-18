
# Hướng dẫn sử dụng / How to Use 🛠️

Chào mừng bạn đến với quy trình thiết lập **heyai-ruleset**. Chỉ với vài bước đơn giản, bạn sẽ nâng cấp trợ lý AI của mình từ một người viết code thông thường thành một **Staff-level Engineer** thực thụ.

## 🚀 Bước 1: Khởi tạo (Initialization)

Di chuyển đến thư mục gốc (root) của dự án bạn đang phát triển và chạy lệnh sau trong Terminal:

```bash
npx @heyai-rules/heyai-ruleset@latest
````

### Điều gì xảy ra sau khi chạy lệnh?

Công cụ CLI sẽ tự động quét dự án và tạo thư mục `.heyai/` chứa các tệp chỉ dẫn đã được tối ưu hóa:

  * **rules.md**: Các nguyên tắc cốt lõi về logic và thái độ làm việc.
  * **architecture.md**: Quy định về cấu trúc Folder, Atomic Design và Clean Architecture.
  * **tech-stack.md**: Các tiêu chuẩn kỹ thuật riêng cho React, TypeScript và Tailwind.

-----

## 🤖 Bước 2: Tích hợp vào AI Agent (Integration)

Tùy thuộc vào công cụ bạn đang sử dụng, hãy làm theo hướng dẫn dưới đây:

### 1\. Đối với Cursor / Windsurf / VS Code AI

Bộ quy tắc sẽ tự động được nhận diện nếu nằm trong file `.cursorrules` hoặc `.codeiumrules`.

  * **Mẹo:** Bạn có thể nhắc AI: *"Hãy đọc các quy tắc trong thư mục .heyai để bắt đầu tác vụ này."*

### 2\. Đối với Google AI Studio / Claude / ChatGPT

Nếu bạn sử dụng giao diện Web:

1.  Mở file `.heyai/system_instruction.md`.
2.  Sao chép toàn bộ nội dung.
3.  Dán vào phần **System Instruction** (Chỉ dẫn hệ thống) của phiên làm việc mới.

-----

## 📈 Bước 3: Quy trình làm việc tiêu chuẩn (Standard Workflow)

Để đạt hiệu quả cao nhất (Staff-level Efficiency), hãy yêu cầu AI tuân thủ 4 bước sau:

1.  **Plan (Lập kế hoạch)**: Trước khi code, AI phải cập nhật `tasks/todo.md`. Bạn cần duyệt kế hoạch này để tránh AI đi sai hướng.
2.  **Execute (Thực thi)**: AI viết mã nguồn theo các module nhỏ lẻ (dưới 200 dòng/file).
3.  **Verify (Xác minh)**: AI tự kiểm tra: *"Code này có gây Memory Leak không? Có lỗi bảo mật không? Đã chạy Build thử chưa?"*.
4.  **Learn (Đúc kết)**: Sau mỗi lần bạn chỉnh sửa hoặc góp ý, hãy bảo AI: *"Cập nhật bài học này vào `tasks/lessons.md`"*.

-----

## ⚠️ Lưu ý quan trọng (Pro Tips)

  * **Icons & UI**: AI được lệnh **không sử dụng SVG cứng**. Nếu AI vi phạm, hãy nhắc nó kiểm tra lại Nhóm quy tắc số 5.
  * **Mất bộ nhớ (Memory Loss)**: Nếu AI bắt đầu quên các thiết lập trước đó, hãy yêu cầu nó đọc lại file `tasks/session_memory.md`.
  * **Bảo mật**: Mọi yêu cầu kết nối mạng (Network) hoặc xóa file quan trọng, AI **bắt buộc** phải hỏi ý kiến bạn trước khi thực hiện.

-----

## 🎨 Tùy chỉnh (https://www.google.com/search?q=Customization)

Nếu dự án của bạn có các yêu cầu đặc biệt về màu sắc (Cosmic Theme) hoặc thư viện riêng, hãy xem hướng dẫn tại:
👉 **[Tùy chỉnh AI Agent / Customizing your AI Agent](https://www.google.com/search?q=Customization)**

-----

### Các điểm nổi bật kỹ thuật:
* **Phân tách công cụ**: Hỗ trợ cả AI Editor (như Cursor) và các Web Chat (như Claude/Gemini).
* **Quy trình 4 bước**: Định hướng người dùng cách "điều khiển" AI theo đúng tư duy Staff Engineer (Plan -> Execute -> Verify -> Learn).
* **Cảnh báo thực tế**: Nhắc nhở về các lỗi phổ biến của AI như nhúng SVG cứng hay mất ngữ cảnh.

[⬅️ Quay lại Trang chủ](https://www.google.com/search?q=Home) | [Tiếp theo: 7 Nhóm quy tắc ➡️](https://www.google.com/search?q=Rule-Groups)
