# 📖 Module Context: Tiếp Nhận & OCR (Reception Flow)

## 1. Tổng Quan Nghiệp Vụ
Màn hình tiếp nhận tại quầy Lễ tân là cửa ngõ đầu tiên của NotaryOS CRM. Nhiệm vụ chính là quét giấy tờ tùy thân của khách hàng (CCCD/Hộ chiếu) và tài liệu tài sản (Sổ Đỏ/Sổ Hồng), bóc tách dữ liệu tự động để lưu trữ hoặc truy vấn nhanh thông tin khách hàng cũ.

---

## 2. Các Trạng Thái Giao Diện (UI States)

### 2.1. Trạng thái Trống (Empty State)
- Khi chọn loại giao dịch `Chuyển nhượng đất đai`, toàn bộ các ô nhập liệu (Họ tên bên bán, CCCD bên bán, Họ tên bên mua, CCCD bên mua, thông tin thửa đất, diện tích) phải ở trạng thái **trống rỗng (Empty)** và các ô này bị khóa không cho nhập tay hoặc ở trạng thái chờ.
- Hiển thị các ô kéo thả file (Dropzone) tương ứng để tải lên tài liệu gốc.

### 2.2. Trạng thái Loading OCR (OCR Processing State)
- Khi Lễ tân kéo thả ảnh/PDF Sổ đỏ hoặc bấm nút "Quét/OCR Sổ Đỏ", giao diện phải hiển thị hiệu ứng xoay tròn (loading spinner) với thông điệp: **`"AI đang phân tích và bóc tách dữ liệu Sổ Đỏ..."`** trong thời gian tối thiểu **1.5 giây** để mô phỏng tiến trình xử lý.

### 2.3. Trạng thái Điền Dữ Liệu Tự Động (Filled State)
- Sau khi loading kết thúc, các trường dữ liệu tương ứng trên form phải tự động được điền (Auto-fill) các giá trị đã bóc tách:
  - Thửa đất số: `245`
  - Tờ bản đồ số: `18`
  - Địa chỉ đất: `Xã Tây Tựu, Quận Bắc Từ Liêm, Hà Nội`
  - Diện tích: `120` m²

---

## 3. Quy Tắc Nghiệp Vụ Quan Trọng

### 3.1. Truy vấn check trùng hồ sơ khách hàng cũ (CRM Lookup):
- Khi quét xong CCCD của khách, hệ thống sẽ thực hiện truy vấn cơ sở dữ liệu `profiles` dựa vào số `citizen_id` (được trích xuất từ OCR).
- Nếu tìm thấy khách hàng cũ: Tự động điền thông tin cũ vào form tiếp nhận, hiển thị lịch sử các giao dịch công chứng trước đó để nhân viên nắm bắt.
- Nếu là khách hàng mới: Tạo hồ sơ khách hàng mới trong hệ thống.

### 3.2. Cảnh báo thời hạn CCCD Việt Nam:
- Theo Luật Căn cước công dân Việt Nam, thẻ CCCD phải được đổi khi công dân đủ **25 tuổi, 40 tuổi và 60 tuổi**.
- Hệ thống phải tự động tính toán tuổi của khách hàng dựa vào ngày sinh (`birthday`) trích xuất từ OCR và ngày hiện tại.
- Nếu thời điểm hiện tại rơi vào năm khách hàng đổi thẻ (25, 40, 60 tuổi) hoặc thẻ đã quá hạn sử dụng (`expiry_date` < ngày hiện tại), giao diện phải hiển thị cảnh báo đỏ nổi bật: **`"Cảnh báo: CCCD của khách hàng sắp hoặc đã hết hạn hiệu lực theo quy định tuổi đổi thẻ!"`**.
