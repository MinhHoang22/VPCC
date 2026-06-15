# PROMPT GỬI GOOGLE AI STUDIO (COPY & PASTE)

Dưới đây là prompt chi tiết bằng tiếng Việt để bạn dán vào khung chat của Google AI Studio (kèm theo dự án có mã nguồn hiện tại của bạn). Prompt này hướng dẫn mô hình tích hợp đầy đủ hệ thống Đăng nhập, tải ảnh CCCD thật & quét OCR, và gọi camera webcam thực tế.

```text
Hãy nâng cấp toàn bộ mã nguồn HTML hiện tại của dự án để tạo ra một bản demo cực kỳ chân thực ("như thật"), tích hợp các API trình duyệt thực tế (đăng nhập theo vai trò, quét OCR ảnh thật và chụp ảnh webcam thật). Cụ thể hãy thực hiện các yêu cầu sau:

1. Thêm màn hình Đăng nhập (Login Screen) sang trọng:
   - Khi mới load ứng dụng, hiển thị một màn hình đăng nhập phủ kín (Overlay). Thiết kế theo phong cách tối sang trọng (Dark mode + Glassmorphic), có logo NotaryOS phát sáng, form nhập Email và Mật khẩu.
   - Bên dưới form, hiển thị bảng "Tài khoản Demo" gồm các nút/thẻ cho từng vai trò: Lễ Tân, Thư Ký, Công Chứng Viên, Admin, CTV Dịch Thuật. Khi click vào thẻ vai trò nào, hệ thống tự động điền Email/Mật khẩu tương ứng và cho phép nhấn "Đăng nhập" để vào vai trò đó (hoặc đăng nhập nhanh).
   - Khi đăng nhập thành công, ẩn màn hình login đi và hiển thị dashboard tương ứng.
   - Trên Header ở góc phải, hiển thị User Profile: Ảnh đại diện (avatar), Tên, Email và Badge vai trò đang đăng nhập. Click vào đây mở menu xổ xuống có nút "Đăng xuất" để quay lại màn hình Login.
   - Thiết kế một nút nhỏ "Chuyển nhanh vai trò (Demo Panel)" ở chân trang hoặc thanh công cụ nhỏ ẩn để người dùng test nhanh mà không cần đăng xuất liên tục.

2. Thực tế hóa tính năng tải CCCD và chạy OCR tự động bằng Tesseract.js:
   - Thay đổi các vùng tải tài liệu (CCCD, Sổ Đỏ, UCHI) thành các thẻ <input type="file" accept="image/*"> thực tế. Khi click vào vùng kéo thả, cho phép người dùng chọn ảnh thật của họ từ máy tính.
   - Nhúng thư viện Tesseract.js từ CDN: <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>.
   - Khi người dùng tải ảnh CCCD lên:
     - Hiển thị ảnh preview thật của họ trong hộp upload.
     - Hiển thị hiệu ứng laser chạy dọc ảnh và hiển thị tiến trình quét thực tế (%) từ thư viện OCR.
     - Chạy Tesseract OCR trực tiếp trên trình duyệt để trích xuất chữ. Tự động bóc tách: số CCCD (chuỗi 12 số liên tiếp), Họ tên (dòng chữ viết hoa gần từ "Họ tên" hoặc "Full name"), Ngày sinh (DD/MM/YYYY), và Địa chỉ. Điền dữ liệu bóc tách được vào form.
     - Vẽ một canvas đè lên ảnh preview hiển thị các khung xanh (bounding boxes) ở những chỗ nhận diện được chữ để tạo cảm giác AI đang phân tích trực tiếp.
     - Lưu ảnh này vào trạng thái hệ thống. Ở giao diện Thư ký (Secretary), tab "CCCD Bên Bán" phải hiển thị chính bức ảnh thực tế mà người dùng vừa tải lên thay vì ảnh mock tĩnh.

3. Tích hợp Camera Webcam thật để xác thực Liveness (CCV Panel):
   - Trong modal phê duyệt của Công Chứng Viên, sử dụng HTML5 Webcam API (navigator.mediaDevices.getUserMedia) để mở camera thật của máy tính.
   - Truyền stream camera vào thẻ <video autoplay playsinline> hiển thị trực tiếp khuôn mặt người dùng.
   - Vẽ khung lưới định vị khuôn mặt màu xanh lá kèm các thông tin giả lập (Biometric Match: 98.7%, Liveness: PASS).
   - Khi bấm "Chụp Ảnh & Phê Duyệt": chụp lại frame hình hiện tại từ webcam qua <canvas>, lưu dưới dạng Data URL, đóng luồng camera để giải phóng tài nguyên.
   - Bức ảnh chụp thật này sẽ được hiển thị trực tiếp trong phần log JSON ở bước đóng gói hồ sơ số cuối cùng (digital_archives) của modal hoàn thành để người dùng nhìn thấy chính gương mặt mình trong hồ sơ lưu trữ.

4. Nâng cấp Thẩm mỹ & Hiệu ứng chuyển động:
   - Thêm hệ thống Toast Notifications ở góc màn hình để báo trạng thái hoạt động (ví dụ: "Đăng nhập thành công", "Đang quét OCR...", "Đã xác thực liveness", v.v.).
   - Thiết kế lại giao diện tối màu (Dark mode) với các đường viền phát sáng nhẹ, hover effects mượt mà, layout split-screen cân đối.

Hãy viết lại toàn bộ mã nguồn của file HTML này để tích hợp các tính năng trên một cách mượt mà và trực quan nhất.
```
