TUẦN 1: THIẾT LẬP NỀN TẢNG, DATABASE & TIẾP NHẬN HỒ SƠ (WEB MVP)
User Story 1: Tiếp nhận và Quét thông tin khách hàng trên Web
"Là lễ tân/thư ký, tôi muốn tải lên ảnh giấy tờ của khách để hệ thống tự động kiểm tra xem khách đã có data chưa, nếu chưa thì tạo mới."
* Task 1.1 (Database - Supabase):
    * Tạo bảng profiles (id, full_name, citizen_id, phone, birthday, address, created_at). Khóa chính là id (uuid), đặt citizen_id (Số CCCD) là unique để check trùng.
* Task 1.2 (AI - OCR Web service):
    * Cấu hình Agent trích xuất text (OCR) từ file ảnh/PDF của CCCD hoặc Hộ chiếu. Trả về định dạng JSON: {full_name, citizen_id, birthday, address}.
* Task 1.3 (Frontend - React Web Responsive):
    * Code màn hình Web "Tiếp nhận hồ sơ" sử dụng Tailwind CSS, hỗ trợ co giãn khi mở trên điện thoại.
    * Gồm 1 khu vực Drag-and-Drop (Kéo và thả file ảnh giấy tờ) sử dụng thư viện react-dropzone để upload tài liệu lên, và 1 form nhập liệu bằng thư ký nếu muốn chỉnh sửa.
    * Khi bấm nút "Kiểm tra/Khởi tạo", gọi RPC function trên Supabase để check citizen_id. Nếu có sẵn, tự động đổ data vào form; nếu chưa, tạo profile mới.
User Story 2: Khởi tạo và Phân phối Hồ sơ giao dịch
"Là Trưởng văn phòng, tôi muốn tạo một hồ sơ công chứng mới từ màn hình Web của tôi và chỉ định thư ký xử lý."
* Task 2.1 (Database - Supabase):
    * Tạo bảng cases (id, client_id, assigned_to, status, service_type, created_at). Khóa ngoại assigned_to liên kết với bảng auth.users của Supabase. Trạng thái status dùng enum (CHO_CHECK, DANG_SOAN, CHO_KY, HOAN_THANH).
* Task 2.2 (Frontend - React Web):
    * Lập màn hình Dashboard dạng bảng (Table) responsive hiển thị danh sách hồ sơ cho Trưởng văn phòng. Có nút "Tạo hồ sơ", hiển thị Modal chọn service_type và Dropdown chọn Thư ký xử lý. Khi bấm "Xác nhận", tạo một row vào bảng cases với trạng thái CHO_CHECK.
🗓️ TUẦN 2: QUY TRÌNH KIỂM TRA, BIỂU MẪU HỢP ĐỒNG & TÍNH PHÍ TỰ ĐỘNG
User Story 3: Checklist Nghiệp vụ bắt buộc & Đối chiếu đa màn hình trên Web
"Là thư ký, tôi muốn vừa nhìn tài liệu gốc vừa tích chọn checklist trên màn hình Web mở rộng để được chuyển sang bước soạn hợp đồng."
* Task 3.1 (Database - Supabase):
    * Tạo bảng case_checklists (case_id, check_uchi, check_cccd_expiry, check_matching, updated_at) kiểu dữ liệu boolean, mặc định false.
* Task 3.2 (Frontend - Web Layout):
    * Thiết kế giao diện chia đôi màn hình (Split-screen) bằng CSS Grid/Flexbox của Tailwind:
        * Bên trái: Trình xem file (PDF/Image Viewer) hiển thị tài liệu gốc được lấy từ Supabase Storage.
        * Bên phải: Danh sách 3 checkbox nghiệp vụ bắt buộc (Check UCHI, hạn CCCD, trùng khớp thông tin).
    * Nút "Tiến tới Soạn thảo" mặc định bị disabled. Chỉ kích hoạt khi cả 3 checkbox được tích và update thành công lên case_checklists.
User Story 4: Tự động đổ dữ liệu vào Hợp đồng Mẫu & Tính phí tự động
"Là thư ký, tôi muốn chọn biểu mẫu trên Web để hệ thống tự điền dữ liệu và tính toán mức phí công chứng tức thì."
* Task 4.1 (Backend & AI):
    * Tạo Supabase Storage bucket document_templates để lưu trữ các file Word mẫu công chứng phổ biến của văn phòng.
    * Cấu hình Agent: Lấy dữ liệu từ bảng profiles theo case_id, tự động điền (Auto-fill) vào các thẻ (tags) có sẵn trong file Word mẫu, lưu file kết quả vào bucket case_documents.
* Task 4.2 (Database & API tính phí):
    * Tạo bảng case_fees (case_id, land_value, contract_value, total_fee).
    * Viết Supabase Edge Function tính phí: Lấy giá đất Nhà nước quy định nhân với diện tích để ra land_value, lấy contract_value do thư ký nhập tay. So sánh giá trị nào cao hơn để áp công thức tính tỷ lệ % phí công chứng và lưu vào total_fee.
* Task 4.3 (Frontend - Web UI):
    * Thư ký chọn Dropdown Mã mẫu hợp đồng, nhập ô "Giá trị hợp đồng". Ấn nút "Xác nhận & Tính phí", hệ thống gọi Edge Function và hiển thị kết quả total_fee kèm nút "Xuất hóa đơn".
📑 TUẦN 3: HOÀN THIỆN LUỒNG PHÊ DUYỆT & ĐÓNG GÓI HỒ SƠ ĐIỆN TỬ
User Story 5: Phê duyệt hồ sơ & Nhắc nhở lưu hình ảnh qua Webcame
"Là Công chứng viên, tôi muốn phê duyệt hồ sơ trên Web và được hệ thống nhắc nhở bật Webcame chụp ảnh trực tiếp tại quầy."
* Task 5.1 (Frontend - Web):
    * Màn hình xử lý của Công chứng viên. Khi bấm nút "Phê duyệt & Đóng dấu", hệ thống hiển thị một Modal cảnh báo bắt buộc chụp ảnh lưu trữ khách hàng.
    * Sử dụng thư viện react-webcam để gọi trực tiếp Webcame của máy tính/laptop tại quầy để chụp ảnh khách hàng. Ảnh chụp xong upload thẳng lên Supabase Storage bucket case_photos. Upload thành công mới cập nhật status của case sang HOAN_THANH.
User Story 6: Tự động đóng gói Hồ sơ lưu điện tử
"Là hệ thống, tôi muốn tự động đóng gói toàn bộ tài liệu thành một bộ hồ sơ số khi trạng thái chuyển thành Hoàn thành."
* Task 6.1 (Backend - Supabase Edge Function):
    * Viết database trigger chạy khi status của hồ sơ chuyển sang HOAN_THANH.
    * Hàm này tự động gom các link tài liệu gốc, file hợp đồng đã điền dữ liệu, và ảnh chụp từ webcam (case_photos) của case_id đó.
    * Insert một dòng mới vào bảng digital_archives (id, case_id, archive_code, file_paths_json, archived_at), tự sinh mã archive_code theo quy tắc để phục vụ việc tìm kiếm nhanh trên Web sau này.
🧪 TUẦN 4: LIÊN KẾT LUỒNG WEB (END-TO-END), FIX BUG & TRIỂN KHAI VẬN HÀNH
User Story 7: Chạy thử toàn bộ luồng Web và Đưa vào vận hành
"Là nhân viên văn phòng, tôi muốn trải nghiệm luồng xử lý trên nền tảng Web thật mượt mà, đồng bộ dữ liệu ngay lập tức giữa các máy tính."
* Task 7.1 (Testing & Bug fixing - Toàn đội ngũ):
    * Liên kết luồng Frontend Web và Backend. Chạy thử nghiệm quy trình khép kín: Lễ tân tạo hồ sơ -> Thư ký check UCHI, AI tạo hợp đồng và tính phí -> Công chứng viên duyệt, chụp ảnh webcam -> Hệ thống tự đóng gói bộ lưu trữ bản mềm.
    * Tập trung xử lý các lỗi responsive giao diện trên các kích thước màn hình khác nhau (đặc biệt là giao diện chia đôi màn hình ở Tuần 2) và kiểm tra phân quyền truy cập giữa các tài khoản (Lễ tân, Thư ký, Công chứng viên).
* Task 7.2 (Deployment & Go-Live):
    * Deploy Frontend Web lên Vercel hoặc Netlify (rất nhanh đối với React web). Cấu hình môi trường Production trên Supabase và bàn giao địa chỉ URL trang web cho văn phòng công chứng sử dụng chính thức.