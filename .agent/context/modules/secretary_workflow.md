# 📖 Module Context: Quy Trình Thư Ký (Secretary Workflow)

## 1. Tổng Quan Nghiệp Vụ
Thư ký nghiệp vụ là người trực tiếp xử lý hồ sơ. Quy trình làm việc của Thư ký được thiết kế theo giao diện chia đôi màn hình (Split-Screen) để vừa kiểm tra đối chiếu tài liệu gốc, vừa thực hiện checklist an toàn pháp lý, soạn thảo văn bản và tính phí.

---

## 2. Giao Diện Split-Screen (Chia Đôi Màn Hình)

- **Bên Trái (File Viewer):**
  - Hiển thị tài liệu gốc đã tải lên ở bước tiếp nhận dưới dạng PDF/Ảnh chất lượng cao.
  - Hỗ trợ các Tab chuyển đổi nhanh giữa các tài liệu:
    `[Sổ Đỏ Gốc]` | `[CCCD Chồng Bán]` | `[CCCD Vợ Bán]` | `[CCCD Bên Mua]`
- **Bên Phải (Nghiệp Vụ & Hồ Sơ):**
  - **Phần 1: Checklist an toàn pháp lý (Bắt buộc).**
  - **Phần 2: Soạn thảo hợp đồng (AI Auto-fill).**
  - **Phần 3: Tính toán phí công chứng lũy tiến.**

---

## 3. Khóa Cứng Quy Trình (Safety Hard Locks)

Hệ thống phải đảm bảo tính an toàn tối đa cho giao dịch. Thư ký nghiệp vụ **KHÔNG THỂ** bấm nút "Tiến tới Soạn thảo" hoặc "Sinh hợp đồng" nếu chưa hoàn thành các điều kiện checklist an toàn sau:

1. **`check_uchi`**: Phải tích chọn xác nhận tài sản không bị ngăn chặn trên hệ thống dữ liệu tư pháp UCHI.
2. **`uchi_screenshot_url`**: **BẮT BUỘC** phải tải lên ảnh chụp màn hình kết quả tìm kiếm trên UCHI để làm bằng chứng pháp lý đính kèm. Nút checkbox UCHI chỉ được mở khi đã upload file thành công.
3. **`check_cccd_expiry`**: Hệ thống tự động báo xanh nếu ngày sinh và ngày cấp CCCD còn hiệu lực. Thư ký tích xác nhận.
4. **`check_matching`**: Tích xác nhận đã đối chiếu giấy tờ gốc cầm trên tay của khách hàng.

---

## 4. AI Auto-fill & Tính Phí Lũy Tiến (Thông Tư 257)

Sau khi hoàn thành checklist, phần Soạn thảo và Tính phí sẽ được mở khóa:

### 4.1. Soạn Thảo Tự Động:
- Thư ký chọn loại biểu mẫu (ví dụ: `Mẫu 01 - Chuyển nhượng đất đai`).
- Bấm nút "Bóc Tách & Auto-fill" $\rightarrow$ AI gọi dịch vụ template điền tự động dữ liệu khách hàng từ `profiles` và thông tin thửa đất đã OCR vào các vị trí tương ứng trên file mẫu Word (`.docx`).

### 4.2. Tính Phí Công Chứng Lũy Tiến:
- Thư ký nhập:
  - Giá trị giao dịch trên hợp đồng (`contract_value`).
  - Giá đất quy định của nhà nước (`land_value`).
- Hệ thống tự động lấy giá trị lớn nhất: `Gia_Tri_Tinh_Phi = Max(contract_value, land_value)`.
- Áp dụng bảng tính lũy tiến của Thông tư 257/2016/TT-BTC:
  - Dưới 100 triệu: 0.05% (tối thiểu 50k).
  - Từ 100 triệu đến 1 tỷ: 100k + 0.06% phần vượt 100 triệu.
  - Từ 1 tỷ đến 3 tỷ: 1 triệu + 0.06% phần vượt 1 tỷ.
  - Từ 3 tỷ đến 5 tỷ: 2.2 triệu + 0.05% phần vượt 3 tỷ.
  - Từ 5 tỷ đến 10 tỷ: 3.2 triệu + 0.04% phần vượt 5 tỷ.
  - Từ 10 tỷ đến 100 tỷ: 5.2 triệu + 0.03% phần vượt 10 tỷ.
  - Trên 100 tỷ: 32.2 triệu + 0.02% phần vượt 100 tỷ (tối đa 70 triệu).
- Hiển thị kết quả tổng phí `total_fee` lập tức lên màn hình kèm tùy chọn thanh toán và nút xuất hóa đơn.
- Thư ký bấm "Ký nháy & Trình CCV" để đẩy hồ sơ sang trạng thái `CHO_KY`.
