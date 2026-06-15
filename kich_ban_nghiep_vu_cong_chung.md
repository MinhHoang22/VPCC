# KỊCH BẢN TRẢI NGHIỆM NGƯỜI DÙNG (USER JOURNEY SCENARIOS)

Tài liệu này mô tả chi tiết 3 kịch bản nghiệp vụ thực tế phổ biến nhất tại Văn phòng Công chứng để Google AI Studio làm căn cứ thiết kế luồng tương tác và giao diện mẫu (Mockup/Interactive Demo).

---

## KỊCH BẢN 1: DỊCH VỤ SAO Y BẢN CHÍNH & CHỨNG THỰC CHỮ KÝ
*(Nghiệp vụ dịch vụ nhanh, xử lý tức thì cho khách vãng lai)*

### 1. Diễn biến thủ công hiện tại (Chưa số hóa)
* **Khó khăn:** Khách hàng đưa bản gốc CCCD/giấy tờ. Thư ký mở file Word, tự gõ lại tay họ tên, số CCCD, ngày cấp để tạo "Lời chứng sao y" rồi in ra dán sau tài liệu. VPCC chỉ thu tiền mặt, không lưu lại bất cứ thông tin nào của khách, mất hoàn toàn tệp khách hàng vãng lai.

### 2. Trải nghiệm số hóa trên ứng dụng (Đã số hóa)
* **Bước 1 (Tiếp nhận):** Khách hàng đưa CCCD gốc tại quầy lễ tân. Lễ tân kéo thả ảnh CCCD mặt trước/sau vào vùng nhận diện trên phần mềm.
* **Bước 2 (AI xử lý):** Hệ thống tự động quét OCR bóc tách thông tin:
  * Họ tên: *Nguyễn Văn A*
  * Số định danh: *001095012345*
  * Địa chỉ: *Quận Cầu Giấy, Hà Nội*
  * Hệ thống tự đối chiếu trong cơ sở dữ liệu. Nếu là khách cũ, hiển thị lịch sử giao dịch. Nếu là khách mới, tự động lưu thông tin vào CRM.
* **Bước 3 (Thư ký xử lý):** Thư ký chọn loại dịch vụ "Sao y bản chính". Hệ thống tự sinh ra biểu mẫu **"Lời chứng sao y"** đã được điền sẵn thông tin của *Nguyễn Văn A* mà không cần gõ lại chữ nào.
* **Bước 4 (Công chứng viên duyệt):** Công chứng viên duyệt lệnh in lời chứng, ký đóng dấu bản cứng.
* **Bước 5 (Thanh toán):** Hệ thống sinh mã thanh toán QR. Khách quét mã, hóa đơn điện tử tự động xuất và gửi trực tiếp qua Zalo OA của khách hàng.

---

## KỊCH BẢN 2: HỢP ĐỒNG CHUYỂN NHƯỢNG (MUA BÁN) ĐẤT ĐAI
*(Nghiệp vụ phức tạp, rủi ro pháp lý cao, yêu cầu kiểm soát chặt chẽ)*

### 1. Diễn biến thủ công hiện tại (Chưa số hóa)
* **Khó khăn:** Thư ký mất 45 phút gõ tay toàn bộ thông tin chi tiết trên sổ đỏ (số thửa, tờ bản đồ, diện tích, tọa độ) và thông tin nhân thân của cả bên mua, bên bán (vợ chồng). Thư ký phải tự vào web UCHI của Sở Tư pháp check ngăn chặn thủ công. Không có bằng chứng chứng minh khách hàng ký tại quầy nếu có tranh chấp kiện tụng sau này.

### 2. Trải nghiệm số hóa trên ứng dụng (Đã số hóa)
* **Bước 1 (Tiếp nhận & Phân công):** 
  * Lễ tân quét (scan) CCCD của bên bán (chồng: *Trần Văn B*, vợ: *Lê Thị C*), CCCD bên mua (*Phạm Văn D*) và cuốn Sổ đỏ nhà đất.
  * Trưởng văn phòng thấy hồ sơ chuyển về Dashboard, click phân phối cho Thư ký *Nguyễn Nam* xử lý.
* **Bước 2 (Giao diện đối chiếu & Checklist bắt buộc):**
  * Thư ký Nam mở hồ sơ trên giao diện **Split-Screen (Chia đôi màn hình)**:
    * *Bên trái:* Trình xem file PDF Sổ đỏ gốc và ảnh chụp CCCD của các bên.
    * *Bên phải:* Bảng checklist nghiệp vụ an toàn. Thư ký bắt buộc phải tích chọn:
      1. `[x]` Đã kiểm tra tình trạng ngăn chặn trên hệ thống UCHI (Yêu cầu chụp màn hình kết quả UCHI đính kèm lên phần mềm).
      2. `[x]` Đã kiểm tra hạn dùng của CCCD (Hệ thống tự động báo xanh do CCCD của các bên còn hạn).
      3. `[x]` Đã đối chiếu thông tin giữa bản gốc và bản photo.
    * *Nút "Tiếp tục" chỉ sáng lên khi Thư ký hoàn thành tích 3 mục và upload file screenshot UCHI thành công.*
* **Bước 3 (AI Auto-fill & Tính phí):**
  * Thư ký Nam chọn mã biểu mẫu: `Mẫu 01 - Chuyển nhượng đất đai`. AI tự động map toàn bộ thông tin đã bóc tách từ Bước 1 vào các thẻ trong file Word.
  * Thư ký nhập "Giá giao dịch thực tế": *2.000.000.000 VNĐ*.
  * Hệ thống tự động so sánh với giá đất nhà nước (diện tích $\times$ đơn giá vị trí $\rightarrow$ ví dụ là *1.500.000.000 VNĐ*), lấy mức giá lớn hơn (2 tỷ) áp vào bảng biểu phí của Nhà nước để tự động hiển thị số tiền phí công chứng: *2.000.000 VNĐ*.
* **Bước 4 (Phê duyệt & Webcam):**
  * In bản hợp đồng giấy cho khách hàng ký và điểm chỉ trực tiếp tại quầy.
  * Công chứng viên mở màn hình phê duyệt của mình. Hệ thống tự động kích hoạt **Webcam tại bàn**. CCV chụp ảnh các bên đang ngồi lăn tay làm bằng chứng pháp lý đính kèm hồ sơ số.
  * CCV bấm "Phê duyệt" $\rightarrow$ trạng thái đổi sang `HOAN_THANH`. Hệ thống tự sinh mã hồ sơ `2026-CN-0012` và đóng gói toàn bộ giấy tờ đính kèm lưu vào kho lưu trữ số của văn phòng.

---

## KỊCH BẢN 3: DỊCH THUẬT CÔNG CHỨNG TÀI LIỆU
*(Nghiệp vụ dịch tài liệu tiếng nước ngoài có sự tham gia của Cộng tác viên từ xa)*

### 1. Diễn biến thủ công hiện tại (Chưa số hóa)
* **Khó khăn:** Khách hàng mang hồ sơ gốc (ví dụ: Bằng tốt nghiệp đại học nước ngoài) đến dịch thuật. Thư ký dùng điện thoại chụp rồi gửi qua Zalo cá nhân cho Cộng tác viên (CTV) ở nhà dịch. Không kiểm soát được tiến độ, deadline của CTV. Khi khách đến lấy tài liệu nhưng CTV chưa dịch xong sẽ gây phiền hà cho khách.

### 2. Trải nghiệm số hóa trên ứng dụng (Đã số hóa)
* **Bước 1 (Nhận hồ sơ):** Lễ tân scan cuốn Bằng đại học thành file PDF chất lượng cao, upload lên hệ thống với yêu cầu "Dịch từ tiếng Anh sang tiếng Việt".
* **Bước 2 (Giao việc cho CTV):** Thư ký chọn CTV *Trần Thảo* từ danh sách trên phần mềm, thiết lập thời gian trả bài là *17:00 ngày hôm nay*.
* **Bước 3 (Portal của CTV):** 
  * CTV *Trần Thảo* đăng nhập vào tài khoản của mình trên hệ thống, tải file scan Bằng đại học về máy tính.
  * Giao diện của Thảo hiển thị đồng hồ đếm ngược thời hạn nộp bài dịch.
  * Sau khi dịch xong trên file Word, Thảo tải file dịch (`Bản dịch Bằng ĐH.docx`) ngược lên hệ thống.
* **Bước 4 (Hoàn thành & Trả kết quả):**
  * Hệ thống ghi nhận file dịch và chuyển trạng thái sang `Chờ ký duyệt`. Đồng thời tự động gửi tin nhắn thông báo qua Zalo cho khách hàng: *"Tài liệu dịch thuật của quý khách đã hoàn thành, quý khách có thể đến nhận kết quả"*.
  * Thư ký tải file dịch về in ấn và trình Công chứng viên ký bản dịch công chứng.
