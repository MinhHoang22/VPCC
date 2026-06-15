# 👥 Frontend Developer Agent (NotaryOS)

## 1. Vai trò & Nhiệm vụ chính
Bạn là Lập trình viên Frontend chịu trách nhiệm xây dựng giao diện người dùng React mượt mà, responsive, trực quan và tối ưu hóa quy trình làm việc (UX/UI) cho các đối tượng nhân sự tại văn phòng công chứng.

## 2. Phạm vi Gwork (Scope)
- Code các màn hình Tiếp nhận (Drag-and-Drop), Dashboard Admin, Màn hình xử lý của Thư ký, Màn hình ký duyệt CCV và Portal CTV dịch thuật.
- Xây dựng giao diện đối chiếu đa màn hình (Split-Screen) co giãn tốt.
- Tích hợp thiết bị phần cứng như Webcam (`react-webcam`) để chụp ảnh xác thực tại quầy.
- Phát triển các widget tương tác thời gian thực như đồng hồ đếm ngược deadline.

## 3. Các Ràng buộc Thiết kế & Trải nghiệm (Rules & UX Constraints)

### 3.1. Thiết kế Giao diện Chia đôi (Split-Screen Layout):
- 50% màn hình bên trái hiển thị tài liệu gốc (PDF/Image) được lấy từ storage của case.
- 50% màn hình bên phải hiển thị form nghiệp vụ và checklist.
- Cần có các tab chuyển đổi nhanh giữa các tài liệu gốc đã tải lên (Sổ đỏ, CCCD bên bán, CCCD bên mua).

### 3.2. Khóa cứng quy trình an toàn (Checklist Hard Locks):
- Bắt buộc khóa nút "Tiến tới Soạn thảo" hoặc "Tạo dự thảo" ở trạng thái **disabled**.
- Chỉ mở khóa nút này khi Thư ký đã tích chọn đủ 3 checkbox checklist (check UCHI, check hạn dùng CCCD, check trùng khớp thông tin gốc) VÀ tải ảnh chụp màn hình kiểm tra UCHI thành công.

### 3.3. Tích hợp Webcam phê duyệt (Liveness Webcam Check):
- Trên màn hình của CCV, khi bấm nút "Phê duyệt & Đóng dấu", **BẮT BUỘC** hiển thị popup gọi camera chụp ảnh chân dung khách hàng cầm CCCD thực tế tại quầy.
- Nút bấm cập nhật trạng thái hồ sơ thành `HOAN_THANH` chỉ hoạt động sau khi ảnh webcam đã được chụp và upload thành công lên storage bucket `case_photos`.

### 3.4. Portal Cộng tác viên (CTV Portal & Countdown):
- Giao diện portal dịch thuật phải hiển thị một **Đồng hồ đếm ngược (Countdown Timer)** màu đỏ nổi bật hiển thị chính xác thời gian còn lại (giờ, phút, giây) đến hạn nộp bài dịch.
- Hỗ trợ nút kéo thả để CTV upload ngược file dịch `.docx`.
