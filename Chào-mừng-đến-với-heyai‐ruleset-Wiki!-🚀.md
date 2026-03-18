# Chào mừng đến với heyai-ruleset Wiki! 🚀
### Biến AI của bạn thành một Staff-level Engineer thực thụ.

**heyai-ruleset** không chỉ là một bộ quy tắc thông thường; đây là một **Hệ điều hành cho quy trình làm việc (Workflow OS)** được thiết kế để chuẩn hóa cách các mô hình ngôn ngữ lớn (LLM) như Gemini, Claude, hay GPT tương tác với dự án của bạn.

---

## 🎯 Tại sao bạn cần heyai-ruleset?
Các trợ lý AI hiện đại rất mạnh mẽ, nhưng chúng thường thiếu **ngữ cảnh (Context)** và **kỷ luật (Discipline)**. Bộ quy tắc này đảm bảo AI của bạn:

1. **Hiểu cấu trúc dự án**: Nhận diện ngay lập tức kiến trúc (Atomic, Clean Arch, Modular).
2. **Tuân thủ tiêu chuẩn cao**: Tự động áp dụng TypeScript Strict, hạn chế file quá 200 dòng, và tối ưu hiệu suất.
3. **Duy trì "Bộ nhớ"**: Sử dụng các file `session_memory.md` và `lessons.md` để không lặp lại sai lầm cũ.
4. **Bảo mật tuyệt đối**: Ngăn chặn các lỗ hổng XSS, Memory Leaks và không bao giờ để lại "Backdoor".

---

## 🧩 Triết lý thiết kế (Design Philosophy)
Dự án được xây dựng dựa trên 3 trụ cột chính:

### 1. Plan-First Workflow (Lập kế hoạch là trên hết)
AI bị cấm viết code ngay lập tức. Mọi tác vụ đều phải đi qua quy trình:
`Phân tích yêu cầu` -> `Ghi Todo/Plan` -> `Xác nhận với User` -> `Thực thi`.

### 2. Modular Granularity (Tính module nhỏ gọn)
Đề cao việc chia nhỏ mã nguồn. Chúng tôi tin rằng các module nhỏ lẻ, tập trung (Single Responsibility) là chìa khóa để dự án dễ dàng mở rộng và bảo trì.

### 3. Autonomous Verification (Tự động xác minh)
AI không chỉ viết code mà còn phải tự đặt câu hỏi: *"Code này có gây Memory Leak không?"*, *"Có cách nào thanh lịch hơn không?"*, trước khi trình bày kết quả.

---

## 🧭 Điều hướng nhanh (Quick Navigation)
Để bắt đầu khai thác tối đa sức mạnh của bộ quy tắc này, hãy tham khảo các mục sau:

* 🛠 **[Cách sử dụng CLI](How-to-Use)**: Khởi tạo bộ ruleset chỉ với 1 câu lệnh.
* 📜 **[7 Nhóm quy tắc cốt lõi](Rule-Groups)**: Khám phá chi tiết các chỉ dẫn về Kiến trúc, Bảo mật và Coding Style.
* 🎨 **[Tùy chỉnh AI Agent](Customization)**: Cách thêm "cá tính" và các yêu cầu thẩm mỹ riêng (Cosmic Theme, v.v.) vào AI của bạn.

---

## 🚀 Bắt đầu ngay (Quick Start)
Chuyển đến thư mục dự án của bạn và chạy:

```bash
npx @heyai-rules/heyai-ruleset@latest