# 📖 Module Context: Phân Hệ Dịch Thuật & CTV (Translation Portal)

## 1. Tổng Quan Nghiệp Vụ
Phân hệ Dịch thuật Công chứng được xây dựng để xử lý các tài liệu nước ngoài. Điểm đặc trưng là sự tham gia của Cộng tác viên dịch thuật (CTV) làm việc từ xa. Hệ thống cần quản lý tiến độ, deadline và cung cấp cổng thông tin (Portal) riêng cho CTV.

---

## 2. Luồng Nghiệp Vụ Biên Dịch (Translation Flow)

### 2.1. Tiếp nhận và Phân công (Thư ký):
- Lễ tân tải tài liệu nước ngoài lên hệ thống, chọn cặp ngôn ngữ (ví dụ: Tiếng Anh sang Tiếng Việt).
- Thư ký mở hồ sơ dịch thuật, chọn một Cộng tác viên từ danh sách `translators` (ví dụ: *Trần Thảo - Chuyên dịch tiếng Anh*).
- Thư ký thiết lập **Thời hạn hoàn thành (Deadline)** (ví dụ: *17:00 ngày hôm nay*).
- Bấm "Giao việc dịch thuật" $\rightarrow$ Hệ thống chuyển trạng thái hồ sơ sang `DANG_DICH` và tạo nhiệm vụ trong bảng `translation_tasks`.

### 2.2. Portal dành cho Cộng tác viên (CTV Portal):
- CTV đăng nhập vào tài khoản của mình trên hệ thống.
- Giao diện hiển thị danh sách các nhiệm vụ biên dịch được gán.
- Đối với mỗi nhiệm vụ, giao diện **BẮT BUỘC** hiển thị một **Đồng hồ đếm ngược (Countdown Timer)** màu đỏ hiển thị thời gian còn lại trực quan (Ví dụ: `Còn lại: 02 giờ 15 phút 30 giây`).
- CTV tải tài liệu gốc (scan bằng đại học, giấy khai sinh...) về máy để dịch.
- Sau khi dịch xong, CTV upload file bản dịch dạng Word (`.docx`) ngược lên hệ thống và bấm **"Nộp bản dịch"**.
- Trạng thái nhiệm vụ chuyển sang `CHO_DUYET`.

### 2.3. Nghiệm thu & Trả kết quả:
- Thư ký nhận thông báo bản dịch đã nộp, tải file Word về kiểm tra định dạng và soát lỗi.
- In bản dịch trình CCV ký chứng thực chữ ký người dịch.
- Sau khi CCV duyệt hoàn thành (`HOAN_THANH`), hệ thống tự động kích hoạt Zalo OA gửi tin nhắn thông báo cho khách hàng:
  **`"Tài liệu dịch thuật của quý khách đã hoàn thành. Quý khách có thể đến nhận kết quả và thanh toán lệ phí."`**
