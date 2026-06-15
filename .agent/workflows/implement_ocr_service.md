# 🔄 SOP: Tích Hợp Dịch Vụ AI OCR (implement_ocr_service.md)

> **Mục đích**: Hướng dẫn từng bước cho Backend & Frontend Developer xây dựng hoàn thiện tính năng bóc tách giấy tờ tùy thân và sổ hồng bằng Gemini API.

---

## BƯỚC 1: Xây Dựng Giao Diện Tiếp Nhận (Frontend Dropzone)
1. Cài đặt thư viện: `npm install react-dropzone`.
2. Tạo component kéo thả ảnh/PDF CCCD hoặc Sổ Đỏ.
3. Thiết lập các trạng thái hiển thị:
   - Trạng thái rỗng: Hiện các ô dropzone, form thông tin bị khóa.
   - Trạng thái tải lên: Khi chọn file, kích hoạt loading spinner màu xanh kèm chữ: **`"AI đang phân tích và bóc tách dữ liệu..."`** (Tối thiểu 1.5 giây).
   - Trạng thái hoàn thành: Hiện form đã điền đầy đủ dữ liệu từ OCR.

---

## BƯỚC 2: Xây Dựng Edge Function Xử Lý OCR (Backend)
1. Cấu hình Supabase Edge Function hoặc API Endpoint Node.js nhận `multipart/form-data` chứa file ảnh.
2. Cài đặt SDK chính thức mới: `@google/genai` (Không dùng gói cũ generativeai).
3. Viết mã nguồn khởi tạo `new GoogleGenAI({ apiKey })` và gọi `generateContent`:
   - Chỉ định `responseMimeType: "application/json"`.
   - Nạp schema cấu trúc dữ liệu tương ứng từ `.agent/specs/cccd_ocr_schema.json` hoặc `.agent/specs/so_do_ocr_schema.json`.
4. Trả về kết quả JSON sạch cho Frontend.

---

## BƯỚC 3: Xử Lý Logic CRM & Tự Động Điền (Auto-fill)
1. Frontend nhận JSON trả về từ API OCR.
2. Gọi hàm check trùng khách hàng: Gửi `citizen_id` vừa nhận diện lên bảng `profiles` kiểm tra.
   - Nếu tồn tại: Điền tự động (Auto-fill) thông tin cũ vào form, đồng thời hiển thị cảnh báo: **`"Phát hiện khách hàng cũ quay lại! Tự động liên kết lịch sử giao dịch."`**.
   - Nếu chưa có: Mở khóa các ô nhập liệu cho phép thư ký sửa đổi trước khi tạo mới.

---

## BƯỚC 4: Tính Toán & Cảnh Báo Hết Hạn CCCD
1. Lấy ngày sinh (`birthday`) và ngày hết hạn (`expiry_date`) từ kết quả OCR.
2. Viết hàm kiểm tra các mốc tuổi đổi thẻ CCCD của Việt Nam (25, 40, 60 tuổi):
   ```javascript
   function checkCccdValidity(birthday, expiryDate) {
       const today = new Date();
       const birthDate = new Date(birthday);
       const expDate = new Date(expiryDate);
       
       const age = today.getFullYear() - birthDate.getFullYear();
       
       if (expDate <= today) return "EXPIRED";
       if ([25, 40, 60].includes(age)) return "NEEDS_RENEWAL";
       return "VALID";
   }
   ```
3. Nếu trạng thái trả về là `EXPIRED` hoặc `NEEDS_RENEWAL`, hiển thị cảnh báo đỏ trên giao diện tiếp nhận và khóa không cho phép CCV phê duyệt hồ sơ giấy tờ này.
