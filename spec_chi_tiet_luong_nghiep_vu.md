Dưới đây là toàn bộ nội dung tài liệu đã được trích xuất hoàn chỉnh từ file ghi âm quầy số 6. Tôi để định dạng text sạch không nằm trong hộp code để anh dễ dàng bôi đen và copy luôn trên điện thoại hoặc máy tính:

THIẾT KẾ GIAO DIỆN & TÍNH NĂNG CHI TIẾT (HỆ THỐNG NOTARY CRM)
Tài liệu đặc tả tính năng hệ thống tập trung hoàn toàn vào các yêu cầu sửa đổi từ cuộc họp quầy nghiệp vụ số 6

PHẦN I: KIẾN TRÚC MÀN HÌNH & HỆ THỐNG MENU ĐIỀU HƯỚNG (NAVIGATION MAP)
Giao diện làm việc tập trung của nhân viên văn phòng công chứng được tổ chức thành thanh Menu điều hướng cố định chứa 4 nút bấm lớn để chuyển đổi nhanh các phân hệ. Cụm thông tin bổ trợ (Logo văn phòng, Avatar tài khoản, Nút đăng xuất) được gom gọn riêng vào góc phải màn hình để tối ưu diện tích thao tác:

1. MÀN HÌNH DỊCH VỤ (Services Dashboard): Màn hình cốt lõi dùng hằng ngày, hiển thị trực quan toàn bộ các dịch vụ của văn phòng dưới dạng các ô chức năng lớn để nhân viên chọn luồng xử lý siêu tốc.

2. QUẢN LÝ HỒ SƠ (Cases Management): Bộ lọc trạng thái quản lý tiến độ, phê duyệt hồ sơ điện tử và thực hiện đóng gói lưu trữ số.

3. QUẢN LÝ KHÁCH HÀNG & ĐỐI TÁC (CRM): Danh mục phân loại dữ liệu khách hàng vãng lai, khách Doanh nghiệp và Đối tác trung gian (Môi giới/Ngân hàng).

4. CẤU HÌNH BIỂU PHÍ (Fees Settings): Khu vực quản lý khung phí nhà nước và cấu hình danh mục phụ phí phát sinh nội bộ.

PHẦN II: THIẾT KẾ GIAO DIỆN & LUỒNG TÍNH NĂNG CHI TIẾT (UI/UX CHUẨN)
1. Phân Hệ Giao Diện Dịch Vụ (Services Dashboard)
Màn hình mặc định hiển thị giao diện dạng các khối (Card/Icon) lớn, rõ ràng. Nhân viên có thể thao tác chọn nhanh dịch vụ bằng một lần click, tốc độ xử lý nhanh tương tự như thao tác trên màn hình cảm ứng của máy bán hàng hoặc cây ATM. Các dịch vụ được phân chia thành 2 nhóm lớn trên màn hình:

Nhóm 1.1: Nhóm Dịch Vụ Nhanh (Sao y bản chính / Chứng thực chữ ký / Dịch thuật)
Luồng Sao y bản chính siêu tốc tại quầy:
Bước 1 (Chọn nhanh loại giấy tờ): Khi nhân viên click vào icon "Sao y", màn hình ngay lập tức hiển thị một danh sách (Grid) gồm 10 loại giấy tờ phổ biến nhất (CCCD, Hộ chiếu, Bằng tốt nghiệp, Giấy khai sinh, Đăng ký kết hôn...). Nhân viên chỉ cần click chọn loại giấy tờ tương ứng trong 0.2 giây. Nếu là loại giấy tờ lạ, nhân viên bấm nút [Khác] để gõ tay tên tài liệu.

Bước 2 (Form nhập liệu & Định danh tối giản): Màn hình hiển thị form tinh gọn. Nhân viên quét tài liệu để AI tự điền hoặc chỉ cần xin nhanh Họ tên và Số điện thoại của khách để nhập vào. Hệ thống thiết kế hai ô này lên đầu giao diện để định danh khách hàng cũ/mới dựa trên số điện thoại đã lưu lịch sử, không ép buộc nhập các thông tin nhân thân chi tiết khác để tránh gây chậm trễ tại quầy.

Bước 3 (Bảng tính chi phí một sổ): Form tích hợp ô nhập số lượng bản sao và số trang tài liệu. Hệ thống tự động nhân tiền theo khung giá có sẵn. Giao diện thiết kế một nút [+ Phụ phí] để nhân viên click thêm các khoản phát sinh (Photo, in ấn tăng thêm, phí xử lý nhanh) và hiển thị tổng tiền cuối cùng. Nhân viên bấm nút [In Hóa Đơn] để xuất trực tiếp biên lai thu tiền.

Luồng Chứng thực chữ ký / Chữ ký người dịch (Luồng tư vấn & Lưu vết):
Bối cảnh: Khách đến quầy thường cần tư vấn trước, chưa có hồ sơ ngay hoặc hồ sơ phức tạp cần xử lý theo lịch hẹn của nhiều người tham gia (Ví dụ: cha mẹ dẫn con cái đến ký giấy tờ, hẹn ngày quay lại).

Thiết kế luồng màn hình:

Màn hình tư vấn ban đầu (Chưa có hồ sơ): Nhân viên chọn luồng chứng thực chữ ký, nếu khách chưa có hồ sơ, nhân viên chọn nút [Khác - Chưa có tài liệu]. Form hiển thị ô nhập nhanh Số điện thoại và Họ tên để tạo dữ liệu hẹn trước.

Giao diện thiết lập Quy trình chăm sóc (Workflow): Nhân viên tích chọn nút [Áp dụng quy trình chăm sóc]. Màn hình hiển thị danh sách các bước nhắc hẹn (Ví dụ: Bước 1 - Ngày thứ hai gọi điện nhắc khách chuẩn bị giấy tờ; Bước 2 - Ngày thứ ba gửi định vị văn phòng và hướng dẫn đường đi). Nhân viên có thể bấm chọn [Giao cho chính tôi] hoặc chọn tên nhân viên khác xử lý luồng nhắc hẹn này. Hồ sơ được lưu ở trạng thái "Chờ xử lý" để theo dõi lịch hẹn trên Dashboard.

Màn hình tiếp nhận trực tiếp (Đã có hồ sơ): Khi khách đến làm việc chính thức, nhân viên chỉ cần gõ lại SĐT để gọi ngược hồ sơ hẹn cũ ra, hệ thống tự điền thông tin chủ thể. Giao diện mở vùng tải lên file văn bản cần chứng thực chữ ký và tích hợp bảng chiết tính đa mục phí (Phí photo tài liệu kèm theo, phí chứng thực lời chứng, phụ phí dịch vụ ngoài quầy) rồi bấm in hóa đơn thu tiền.

Luồng Dịch vụ Dịch thuật:
Giao diện tiếp nhận hiển thị form nhập ngôn ngữ nguồn, ngôn ngữ đích, tệp tin cần dịch và thời gian khách hẹn lấy bản dịch. Thư ký nghiệp vụ bấm nút phân phối file cho Cộng tác viên xử lý dịch thuật từ xa và nhận thông báo realtime trên màn hình làm việc ngay khi CTV nộp file thành phẩm trên Portal.

Nhóm 1.2: Nhóm Dịch vụ Hợp đồng Giao dịch (Bất động sản, Nhà đất, Thừa kế, Ủy quyền...)
Mục tiêu: Giao diện hỗ trợ tối đa khâu rà soát, rào cản checklist ngăn chặn an toàn cứng và phân khu quản lý chủ thể.

Mô tả tính năng trên màn hình:

Giao diện Phân loại Hợp đồng nhanh: Menu hiển thị các nút chức năng chọn nhanh nhóm dịch vụ nhà đất: [Chuyển nhượng], [Cho tặng], [Thừa kế], [Ủy quyền].

Form nhập liệu Chủ thể Động: Giao diện render khu vực nhập thông tin tách biệt theo cấu trúc hợp đồng. Nhân viên click [Thêm Chủ thể Bên A], lựa chọn danh xưng tương ứng (Chủ tài sản, Người đại diện, Người được ủy quyền) -> AI tự động bóc tách dữ liệu OCR điền vào các trường thông tin. Nhân viên có thể click thêm nhiều người vào cùng một phân khu nếu là tài sản chung đồng sở hữu. Cơ chế tương tự được áp dụng cho Bên B.

Màn hình Đối chiếu & Quy trách nhiệm (Review Case): Thiết kế giao diện chia làm 2 cột: Cột trái hiển thị danh sách toàn bộ tài liệu scan gốc đính kèm (CCCD các bên, Sổ đỏ, Đăng ký kết hôn, Giấy xác nhận độc thân) phân loại rõ ràng theo tab Bên A/Bên B. Cột phải hiển thị nội dung dự thảo văn bản hợp đồng tổng hợp. Thư ký được phép biên tập, sửa lỗi OCR sai trực tiếp tại màn hình này, mọi thao tác sửa đổi ký tự đều được lưu vết chi tiết (giá trị trước/sau, người sửa) để quy trách nhiệm hậu kiểm.

Khóa Checklist Minh chứng Ngăn chặn (UCHI Proof): Giao diện thiết kế mục Checklist nghiệp vụ an toàn chặn cứng luồng xử lý văn bản. Để tích chọn hoàn thành checklist "Kiểm tra tình trạng ngăn chặn trên hệ thống UCHI", thư ký bắt buộc phảI bấm nút [Tải file/Chụp màn hình minh chứng] để upload ảnh bằng chứng thực tế chứng minh đã tra cứu hệ thống ngăn chặn, tránh việc nhân viên tích bừa bỏ qua quy trình.

2. Phân Hệ Quản Lý Hồ Sơ Giao Dịch (Cases Management)
Màn hình Dashboard quản trị giúp đồng bộ tiến độ thời gian thực giữa các bộ phận trong văn phòng (Lễ tân -> Thư ký soạn thảo -> Kế toán -> Công chứng viên):

Bộ lọc Trạng thái Tiến độ: Hiển thị danh sách hồ sơ phân loại theo: Chờ xử lý (Lịch hẹn tư vấn), Đang soạn thảo, Chờ ký kết, Hoàn thành.

Màn hình Phê duyệt & Chụp hình Webcam của CCV: Màn hình làm việc tối giản dành cho Công chứng viên. Sau khi CCV rà soát toàn bộ hồ sơ số và văn bản hợp đồng cuối cùng, CCV bấm nút phê duyệt -> Hệ thống tự động kích hoạt tính năng bật Webcam chụp ảnh chân dung xác thực trực tiếp tại bàn làm việc để lưu lại hình ảnh minh chứng khách hàng có mặt ký tên điểm chỉ và có đầy đủ năng lực hành vi dân sự tại thời điểm công chứng.

Đóng gói số Hồ sơ tự động trọn đời: Khi CCV xác nhận chụp ảnh và bấm Hoàn thành, hệ thống tự động kích hoạt luồng đóng gói tự động: Gom file tài liệu gốc, file ảnh webcam xác thực, file văn bản hợp đồng bản in, file quét các trang có chữ ký/dấu vân tay sau khi đóng dấu giấy hoàn chỉnh, sắp xếp có cấu trúc thư mục rõ ràng và cấp mã số lưu trữ định danh duy nhất phục vụ tra cứu trích lục.

3. Phân Hệ CRM Quản Lý Khách Hàng & Đối Tác Trung Gian (Broker CRM)
Quản lý Đối tác (Môi giới/Ngân hàng): Giao diện CRM phân tách rõ nhóm Khách vãng lai và nhóm Môi giới/Đối tác trung gian dắt khách. Khi lễ tân tiếp nhận hồ sơ, hệ thống có ô check-box [Hồ sơ từ môi giới], cho phép nhân viên gõ nhanh SĐT môi giới để gắn ID đối tác vào hồ sơ giao dịch.

Tương tác tự động: Khi CCV kết thúc hồ sơ, hệ thống tự động gửi file hợp đồng mờ kèm lời cảm ơn đến Zalo/SMS của khách hàng, đồng thời tự động bắn một tin nhắn báo trạng thái hoàn thành kèm tích lũy sản lượng cho Môi giới để văn phòng có chính sách chiết khấu, chăm sóc đối tác mang lại nguồn khách lâu dài.

4. Phân Hệ Quản Lý Biểu Phí & Tài Chính Một Sổ (Fees Settings)
Chiết tính biểu phí tự động: Giao diện cho phép nhân viên gõ nhanh giá trị tài sản nhà nước và giá trị giao dịch, hệ thống tự động chạy thuật toán so sánh lấy số lớn nhất (max) để áp khung tỷ lệ % lũy tiến tính phí công chứng tự động. Giao diện hiển thị nút [+ Dòng phụ phí] (Phí photo, in ấn bản cứng, phí ký ngoài giờ/ngoài trụ sở) để kế toán kết xuất ra tổng hóa đơn thu tiền một sổ, đồng bộ dữ liệu xuất hóa đơn điện tử chống thất thoát tài chính.