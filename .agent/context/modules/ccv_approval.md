# 📖 Module Context: Phê Duyệt & Lưu Trữ Số (CCV Approval & Archiving)

## 1. Tổng Quan Nghiệp Vụ
Công chứng viên (CCV) là người chịu trách nhiệm pháp lý cao nhất, thực hiện ký duyệt và đóng dấu hồ sơ. Để đảm bảo tính xác thực và chống chối bỏ trách nhiệm, CCV bắt buộc phải chụp ảnh khách hàng tại quầy trước khi đóng hồ sơ số.

---

## 2. Quy Trình Phê Duyệt & Webcam (CCV Approval Flow)

- CCV truy cập danh sách hồ sơ ở trạng thái `CHO_KY`.
- Xem lại dự thảo hợp đồng Word đã được sinh tự động.
- Khi CCV bấm nút **"Phê duyệt & Đóng dấu"**:
  - Giao diện mở ra Modal bắt buộc gọi API Webcam (`react-webcam`) của máy tính.
  - CCV yêu cầu khách hàng cầm CCCD gốc và đứng trước camera.
  - CCV bấm **"Chụp ảnh xác thực ký lăn tay"** để chụp ảnh trực tiếp tại bàn ký.
  - Ảnh chụp được lưu dưới dạng file và upload trực tiếp lên Supabase Storage bucket `case_photos`.
  - Chỉ khi ảnh được lưu thành công trên storage, hệ thống mới mở khóa và thực hiện đổi trạng thái case sang **`HOAN_THANH`**.

---

## 3. Tự Động Đóng Gói Lưu Trữ Số (Auto-Archiving Trigger)

Khi trạng thái hồ sơ được cập nhật thành `HOAN_THANH`, cơ sở dữ liệu Supabase kích hoạt một **Postgres Database Trigger**:

### 3.1. Gom tài liệu liên quan:
Trigger thực hiện truy vấn và thu thập toàn bộ các liên kết tài liệu thuộc hồ sơ (`case_id`):
- File quét Sổ Đỏ gốc (`so_do.pdf`)
- File quét CCCD các bên mua/bán (`cccd_ban.pdf`, `cccd_mua.pdf`)
- Ảnh chụp màn hình kết quả kiểm tra UCHI (`uchi_screenshot.png`)
- Bản hợp đồng Word đã sinh tự động (`hop_dong_completed.docx`)
- Ảnh chụp webcam xác thực khi ký (`webcam_signing.jpg`)

### 3.2. Sinh mã lưu trữ tự động (`archive_code`):
Mã lưu trữ điện tử được sinh tự động theo quy tắc:
`[NĂM_HIỆN_TẠI]-[MÃ_LOẠI_DỊCH_VỤ]-[SỐ_THỨ_TỰ_TỰ_TĂNG]`
Ví dụ: `2026-CN-0012` (Năm 2026, Chuyển Nhượng, Hồ sơ thứ 12).

### 3.3. Tạo bản ghi digital_archives:
Tạo bản ghi mới trong bảng `digital_archives` chứa mã `archive_code` và mảng JSON `file_paths_json` lưu trữ liên kết của toàn bộ 5 tệp tin trên.
