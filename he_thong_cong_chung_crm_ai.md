# TÀI LIỆU TOÀN DIỆN: HỆ THỐNG CRM & TRỢ LÝ AI CHO VĂN PHÒNG CÔNG CHỨNG

Tài liệu này tổng hợp toàn bộ định hướng mục tiêu, bản đồ quy trình nghiệp vụ số hóa, lộ trình phát triển và kế hoạch thực thi chi tiết của dự án xây dựng hệ thống quản lý và hỗ trợ công chứng.

---

## PHẦN I: TỔNG QUAN & MỤC TIÊU HỆ THỐNG

Hệ thống được thiết kế nhằm tối ưu hóa toàn diện vận hành của văn phòng công chứng dựa trên hai trụ cột cốt lõi:
1. **Hệ thống Quản lý và Chăm sóc khách hàng (CRM):** Số hóa và lưu vết toàn bộ hành trình trải nghiệm của khách hàng từ lúc tiếp nhận, thực hiện dịch vụ, đến chăm sóc tự động sau giao dịch. Mục tiêu là duy trì kết nối, giữ chân khách hàng cũ và giảm thiểu tối đa việc phụ thuộc vào các cá nhân nhân sự riêng lẻ.
2. **Hệ thống Trợ lý Soạn thảo (AI Assistant):** Ứng dụng trí tuệ nhân tạo để tự động hóa khâu OCR (trích xuất thông tin giấy tờ), đối chiếu thông tin pháp lý, tính phí công chứng tự động và tự động điền (autofill) dữ liệu vào các biểu mẫu hợp đồng theo quy chuẩn. Giúp giải phóng sức lao động, giảm thiểu sai sót cho thư ký nghiệp vụ.

---

## PHẦN II: BẢN ĐỒ QUY TRÌNH NGHIỆP VỤ SỐ HÓA (9 BƯỚC)

Dưới đây là hành trình số hóa khép kín từ khi khách hàng tương tác đầu tiên cho tới khi kết thúc dịch vụ và chăm sóc sau dịch vụ:

### Bước 1: Khởi Tạo Hồ Sơ & Tiếp Nhận
* **Nhiệm vụ:** Tiếp nhận hồ sơ từ các nguồn khác nhau (Khách trực tiếp, gửi trước qua thư ký, công chứng viên).
* **Số hóa:**
  * Tạo ngay mã hồ sơ (ID hồ sơ) và mã khách hàng (ID khách hàng) dựa trên việc quét căn cước công dân (CCCD) hoặc hộ chiếu.
  * Nếu khách hàng đã từng thực hiện giao dịch trước đó, hệ thống sẽ tự động đối chiếu số giấy tờ/số điện thoại để liên kết toàn bộ dữ liệu lịch sử cũ.
  * Tại quầy lễ tân: Hỗ trợ cấp số thứ tự, lễ tân nhập thông tin hoặc cung cấp mã QR để khách tự quét và điền thông tin cơ bản bằng điện thoại cá nhân nhằm giảm tải cho quầy.

### Bước 2: Phân Phối Hồ Sơ
* **Nhiệm vụ:** Trưởng văn phòng phân phối công việc cho Công chứng viên (CCV) và Thư ký nghiệp vụ phù hợp.
* **Số hóa:** Hệ thống cung cấp giao diện dashboard trực quan để Trưởng văn phòng chủ động phân công thủ công dựa trên năng lực chuyên môn, trạng thái tải công việc thực tế của từng nhân sự đối với từng nhóm loại hồ sơ.

### Bước 3: Kiểm Tra Dữ Liệu Hồ Sơ (Checklist Bắt Buộc)
* **Nhiệm vụ:** Thư ký nghiệp vụ bắt buộc phải kiểm tra tính pháp lý ban đầu của hồ sơ.
* **Số hóa (Tính năng kiểm soát cứng):** Để đảm bảo quy trình chặt chẽ và không bỏ sót các bước nghiệp vụ an toàn, thư ký bắt buộc phải tích chọn đầy đủ checklist trước khi hệ thống cho phép chuyển sang bước tiếp theo:
  * [ ] Kiểm tra tình trạng ngăn chặn trên hệ thống dữ liệu công chứng UCHI.
  * [ ] Kiểm tra thời hạn hiệu lực của CCCD/Hộ chiếu.
  * [ ] Đối chiếu trùng khớp thông tin giữa mặt trước và mặt sau của giấy tờ.
  * [ ] Kiểm tra tình trạng hôn nhân/Hợp đồng ủy quyền liên quan (nếu có).

### Bước 4: Soạn Thảo & Đối Chiếu Hồ Sơ (Lõi Hỗ Trợ AI)
* **Nhiệm vụ:** Thư ký xử lý văn bản dựa trên từng loại dịch vụ cụ thể (Sao y bản chính, Chứng thực chữ ký, Dịch thuật, Hợp đồng giao dịch).
* **Số hóa:**
  * **Giao diện đa màn hình (Split-screen):** Chia màn hình làm hai phần, một bên là tài liệu gốc (ảnh/PDF) để tiện đối chiếu trực tiếp, một bên là trình soạn thảo văn bản.
  * **AI Auto-fill:** Thư ký chọn mã biểu mẫu công chứng chuẩn (ví dụ: `mẫu 01A1` cho chuyển nhượng quyền sử dụng đất), AI tự động đổ dữ liệu đã OCR ở Bước 1 vào các trường tương ứng (Bên A, Bên B, thông tin tài sản).
  * **Nghiệp vụ dịch thuật:** Hệ thống quản lý trạng thái tài liệu dịch (phân phối cho cộng tác viên nào, thời hạn deadline trả bài, cập nhật file hoàn thành) và tự động thông báo trạng thái qua Zalo/Email cho khách hàng khi có kết quả.

### Bước 5: Báo Phí & Thu Phí Công Chứng
* **Nhiệm vụ:** Tính toán phí công chứng theo khung nhà nước và phụ phí dịch vụ.
* **Số hóa:**
  * AI tự động định vị thửa đất/tuyến đường để tra cứu bảng giá đất của Nhà nước, đề xuất mức phí công chứng tạm tính (Áp dụng công thức chuẩn: So sánh giá trị hợp đồng và giá đất nhà nước, lấy giá trị cao hơn làm căn cứ áp tỷ lệ % tính phí).
  * Cho phép nhập tay các phụ phí phát sinh (Ký ngoài giờ, ký ngoài trụ sở, dịch vụ nhanh,...).
  * Tích hợp trực tiếp với phần mềm hóa đơn điện tử để xuất hóa đơn ngay khi hoàn tất thanh toán (Đảm bảo quy tắc tài chính một sổ rõ ràng).

### Bước 6: Khách Hàng Kiểm Tra Văn Bản
* **Nhiệm vụ:** Khách hàng đọc và rà soát lại thông tin dự thảo.
* **Số hóa:** Hỗ trợ xuất file dự thảo nhanh qua màn hình phụ cho khách hàng kiểm tra tại quầy hoặc gửi qua Zalo/Email. Thư ký cập nhật nhanh các chỉnh sửa bổ sung trực tiếp trên hệ thống trước khi in ấn bản cứng chính thức.

### Bước 7: Ký & Kiểm Tra Sau Cùng
* **Nhiệm vụ:** Khách hàng ký tên, điểm chỉ (lăn tay); Công chứng viên thực hiện ký và đóng dấu hồ sơ.
* **Số hóa:** Hệ thống đưa ra cảnh báo nhắc nhở CCV kiểm tra lại toàn bộ chữ ký, dấu vân tay và năng lực hành vi dân sự của các bên trước khi nhấn phê duyệt hoàn thành hồ sơ trên hệ thống.

### Bước 8: Phát Hành & Lưu Trữ Hồ Sơ Điện Tử
* **Nhiệm vụ:** Trả hồ sơ giấy cho khách và thực hiện lưu trữ hồ sơ nghiệp vụ của văn phòng.
* **Số hóa:** Thư ký quét (scan) các trang bổ sung sau ký (chữ ký, dấu vân tay, lời chứng của CCV) để hoàn thiện hồ sơ điện tử. AI sẽ tự động phân loại, sắp xếp các tài liệu theo cấu trúc chuẩn (Giấy tờ tài sản -> Giấy tờ nhân thân bên A -> Nhân thân bên B -> Hợp đồng đã đóng dấu) và sinh mã lưu trữ tự động phục vụ tra cứu.

### Bước 9: Chăm Sóc Khách Hàng Tự Động
* **Nhiệm vụ:** Giữ mối liên kết với khách hàng sau dịch vụ.
* **Số hóa:** Tự động kích hoạt luồng gửi tin nhắn cảm ơn, khảo sát chất lượng dịch vụ qua tài khoản Zalo OA của văn phòng. Lên lịch nhắc hẹn định kỳ hoặc gửi thông tin pháp luật cập nhật tự động dựa theo phân loại dịch vụ của khách hàng.

---

## PHẦN III: LỘ TRÌNH PHÁT TRIỂN (3 GIAI ĐOẠN)

Hệ thống được phát triển theo mô hình cuốn chiếu nhằm tối ưu nguồn lực và nhanh chóng đưa vào vận hành thực tế:

```mermaid
graph TD
    G1[Giai đoạn 1: Nền tảng & CRM MVP] --> G2[Giai đoạn 2: Lõi AI & Dịch thuật]
    G2 --> G3[Giai đoạn 3: Tự động hóa nâng cao & CRM]
```

### Giai đoạn 1: Xây dựng Nền tảng & Phân hệ CRM Cơ bản (MVP)
* **Trọng tâm:** Số hóa thông tin khách hàng vãng lai làm dịch vụ đơn giản (Sao y, chứng thực chữ ký) nhằm tránh thất thoát dữ liệu khách hàng.
* **Hạng mục chính:**
  * Quản lý thông tin hồ sơ khách hàng (Định danh bằng CCCD/Số điện thoại).
  * Dashboard quản lý danh sách hồ sơ và phân phối thủ công cho Trưởng văn phòng.
  * Hỗ trợ quét OCR tài liệu cơ bản, điền thông tin vào lời chứng sao y/chứng thực mẫu.
  * Kết nối cổng xuất hóa đơn điện tử (Viettel/FPT).

### Giai đoạn 2: Lõi AI - Trợ lý Soạn thảo Hợp đồng & Nghiệp vụ Dịch thuật
* **Trọng tâm:** Tự động hóa khâu mất nhiều thời gian nhất của thư ký là soạn thảo hợp đồng phức tạp và đối chiếu thông tin gốc.
* **Hạng mục chính:**
  * Giao diện đối chiếu đa màn hình (Split-screen).
  * Công cụ AI Auto-fill điền dữ liệu theo mã mẫu hợp đồng thiết lập sẵn.
  * Ràng buộc nghiệp vụ cứng bằng Checklist bắt buộc qua hệ thống.
  * Phân hệ quản lý Dịch thuật (Giao diện cộng tác viên, quản lý deadline, nộp/nhận bản dịch).

### Giai đoạn 3: Tự động hóa Nâng cao, Kiểm soát & Chăm sóc Khách hàng
* **Trọng tâm:** Hoàn thiện trải nghiệm khép kín, tự động hóa đầu cuối và tăng cường chăm sóc, kiểm soát chất lượng.
* **Hạng mục chính:**
  * Số hóa lưu trữ thông tin: Tự động sắp xếp, gộp file và gắn mã lưu trữ.
  * Liên kết tự động số công chứng với hệ thống cơ sở dữ liệu ngăn chặn UCHI.
  * CRM chăm sóc tự động qua kênh Zalo OA.
  * Giao diện Kiosk QR tại quầy để khách tự nhập thông tin ban đầu.

---

## PHẦN IV: KẾ HOẠCH TRIỂN KHAI CHI TIẾT THEO TUẦN (WEB MVP)

Kế hoạch 4 tuần tập trung hoàn thiện phiên bản Web MVP, thiết lập luồng cơ sở dữ liệu và các tính năng cốt lõi nhất.

### 🗓️ TUẦN 1: THIẾT LẬP NỀN TẢNG, DATABASE & TIẾP NHẬN HỒ SƠ

#### User Story 1: Tiếp nhận và Quét thông tin khách hàng trên Web
* **Mô tả:** *"Là lễ tân/thư ký, tôi muốn tải lên ảnh giấy tờ của khách để hệ thống tự động kiểm tra xem khách đã có dữ liệu chưa, nếu chưa thì khởi tạo mới."*
* **Các Task chi tiết:**
  * **Task 1.1 (Database - Supabase):** Thiết lập bảng `profiles` gồm các trường: `id` (uuid, khóa chính), `full_name`, `citizen_id` (số CCCD, đặt UNIQUE), `phone`, `birthday`, `address`, `created_at`.
  * **Task 1.2 (AI - OCR Web Service):** Xây dựng module trích xuất văn bản (OCR) từ ảnh/PDF chụp CCCD/Hộ chiếu. Đầu ra định dạng JSON chuẩn: `{full_name, citizen_id, birthday, address}`.
  * **Task 1.3 (Frontend - React Responsive):**
    * Code màn hình "Tiếp nhận hồ sơ" responsive bằng Tailwind CSS.
    * Tích hợp vùng kéo thả file (Drag-and-Drop) bằng thư viện `react-dropzone`.
    * Xây dựng form nhập liệu thông tin. Khi bấm "Kiểm tra/Khởi tạo", gọi RPC function trên Supabase kiểm tra `citizen_id`. Nếu trùng khớp lịch sử giao dịch thì tự động điền ngược dữ liệu vào form; nếu không thì tạo mới profile khách hàng.

#### User Story 2: Khởi tạo và Phân phối Hồ sơ giao dịch
* **Mô tả:** *"Là Trưởng văn phòng, tôi muốn tạo một hồ sơ công chứng mới từ màn hình Web của tôi và chỉ định thư ký xử lý."*
* **Các Task chi tiết:**
  * **Task 2.1 (Database - Supabase):** Tạo bảng `cases` gồm các trường: `id` (khóa chính), `client_id` (FK liên kết bảng `profiles`), `assigned_to` (FK liên kết bảng `auth.users`), `status` (enum: `CHO_CHECK`, `DANG_SOAN`, `CHO_KY`, `HOAN_THANH`), `service_type` (Loại dịch vụ), `created_at`.
  * **Task 2.2 (Frontend - React Web):** Tạo màn hình Dashboard dạng bảng (Table) dành cho Trưởng văn phòng. Thiết lập nút "Tạo hồ sơ", mở ra Modal cho phép chọn loại dịch vụ (`service_type`) và chọn Thư ký xử lý (`assigned_to`). Sau khi tạo, bản ghi ghi vào bảng `cases` với trạng thái mặc định là `CHO_CHECK`.

---

### 🗓️ TUẦN 2: QUY TRÌNH KIỂM TRA, BIỂU MẪU HỢP ĐỒNG & TÍNH PHÍ TỰ ĐỘNG

#### User Story 3: Checklist Nghiệp vụ bắt buộc & Đối chiếu đa màn hình trên Web
* **Mô tả:** *"Là thư ký, tôi muốn vừa nhìn tài liệu gốc vừa tích chọn checklist trên màn hình Web mở rộng để được chuyển sang bước soạn hợp đồng."*
* **Các Task chi tiết:**
  * **Task 3.1 (Database - Supabase):** Thiết lập bảng `case_checklists` lưu vết trạng thái gồm các trường boolean: `case_id` (khóa chính, FK liên kết bảng `cases`), `check_uchi` (mặc định false), `check_cccd_expiry` (mặc định false), `check_matching` (mặc định false), `updated_at`.
  * **Task 3.2 (Frontend - Web Layout):** 
    * Thiết kế giao diện chia đôi màn hình (Split-screen) bằng CSS Grid hoặc Flexbox.
    * Bên trái hiển thị file gốc (PDF hoặc ảnh) lấy từ Supabase Storage.
    * Bên phải hiển thị 3 checkbox bắt buộc tương ứng với 3 nghiệp vụ an toàn.
    * Nút "Tiến tới Soạn thảo" sẽ bị khóa (disabled). Chỉ khi thư ký tích đủ 3 mục và cập nhật thành công lên database thì nút này mới được kích hoạt.

#### User Story 4: Tự động đổ dữ liệu vào Hợp đồng Mẫu & Tính phí tự động
* **Mô tả:** *"Là thư ký, tôi muốn chọn biểu mẫu trên Web để hệ thống tự điền dữ liệu và tính toán mức phí công chứng tức thì."*
* **Các Task chi tiết:**
  * **Task 4.1 (Backend & AI):** 
    * Khởi tạo Supabase Storage bucket tên `document_templates` để lưu các mẫu văn bản gốc.
    * Cấu hình Agent AI lấy thông tin người dùng từ bảng `profiles` theo `case_id` để tự động điền vào các thẻ trường thông tin tương ứng trong file Word mẫu, lưu trữ bản hợp đồng kết quả vào bucket `case_documents`.
  * **Task 4.2 (Database & API tính phí):**
    * Tạo bảng `case_fees` gồm: `case_id` (khóa chính), `land_value`, `contract_value`, `total_fee`.
    * Viết Supabase Edge Function tính phí: Lấy giá đất Nhà nước theo tọa độ/vị trí nhân với diện tích để ra `land_value`. Nhận giá trị `contract_value` do thư ký nhập. So sánh hai giá trị này, lấy số lớn hơn áp vào công thức tính biểu phí quy định của Nhà nước để ra `total_fee`.
  * **Task 4.3 (Frontend - Web UI):** Tích hợp dropdown chọn mã mẫu hợp đồng, input nhập "Giá trị hợp đồng". Khi bấm nút "Xác nhận & Tính phí", gọi Edge Function tính toán hiển thị `total_fee` kèm nút "Xuất hóa đơn".

---

### 🗓️ TUẦN 3: HOÀN THIỆN LUỒNG PHÊ DUYỆT & ĐÓNG GÓI HỒ SƠ ĐIỆN TỬ

#### User Story 5: Phê duyệt hồ sơ & Nhắc nhở lưu hình ảnh qua Webcam
* **Mô tả:** *"Là Công chứng viên, tôi muốn phê duyệt hồ sơ trên Web và được hệ thống nhắc nhở bật Webcam chụp ảnh trực tiếp tại quầy."*
* **Các Task chi tiết:**
  * **Task 5.1 (Frontend - Web):**
    * Giao diện phê duyệt của Công chứng viên. Khi click nút "Phê duyệt & Đóng dấu", hiển thị Modal yêu cầu bắt buộc chụp hình trực tiếp khách hàng để lưu trữ.
    * Sử dụng thư viện `react-webcam` để tích hợp chụp ảnh trực tiếp từ camera của máy tính làm việc tại quầy. Ảnh chụp xong upload lên Supabase Storage bucket `case_photos`. Upload ảnh thành công thì hệ thống mới cho phép cập nhật trạng thái hồ sơ sang `HOAN_THANH`.

#### User Story 6: Tự động đóng gói Hồ sơ lưu điện tử
* **Mô tả:** *"Là hệ thống, tôi muốn tự động đóng gói toàn bộ tài liệu thành một bộ hồ sơ số khi trạng thái chuyển thành Hoàn thành."*
* **Các Task chi tiết:**
  * **Task 6.1 (Backend - Supabase Edge Function):**
    * Thiết lập Database Trigger chạy khi cột `status` trong bảng `cases` cập nhật thành `HOAN_THANH`.
    * Hàm trigger tự động gom các liên kết tài liệu gốc, tệp hợp đồng đã được điền thông tin, và ảnh chụp từ webcam tương ứng với `case_id`.
    * Tạo bản ghi mới vào bảng `digital_archives` gồm: `id` (khóa chính), `case_id`, `archive_code` (mã hồ sơ số tự sinh theo quy chuẩn), `file_paths_json` (mảng chứa các đường dẫn file tài liệu liên quan), `archived_at`.

---

### 🗓️ TUẦN 4: LIÊN KẾT LUỒNG WEB (END-TO-END), FIX BUG & TRIỂN KHAI VẬN HÀNH

#### User Story 7: Chạy thử toàn bộ luồng Web và Đưa vào vận hành
* **Mô tả:** *"Là nhân viên văn phòng, tôi muốn trải nghiệm luồng xử lý trên nền tảng Web thật mượt mà, đồng bộ dữ liệu ngay lập tức giữa các máy tính."*
* **Các Task chi tiết:**
  * **Task 7.1 (Testing & Sửa lỗi):**
    * Kiểm thử liên kết luồng khép kín (End-to-End): Tiếp nhận hồ sơ -> Thư ký check lỗi, AI sinh hợp đồng & tính phí -> Công chứng viên duyệt, chụp ảnh webcam lưu trữ -> Đóng gói hồ sơ số tự động.
    * Sửa lỗi giao diện Responsive trên đa thiết bị (đặc biệt là giao diện chia đôi màn hình ở Tuần 2) và kiểm tra phân quyền bảo mật giữa các nhóm tài khoản (Lễ tân, Thư ký, Công chứng viên).
  * **Task 7.2 (Deployment & Vận hành):**
    * Triển khai phần Frontend của ứng dụng lên Vercel hoặc Netlify.
    * Thiết lập và kiểm tra các cấu hình môi trường bảo mật trên Supabase Production.
    * Bàn giao link sản phẩm chạy chính thức cho văn phòng công chứng đưa vào áp dụng thực tế.
