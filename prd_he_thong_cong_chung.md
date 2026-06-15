# PRODUCT REQUIREMENT DOCUMENT (PRD)

## TÊN DỰ ÁN: HỆ THỐNG QUẢN LÝ KHÁCH HÀNG (CRM) & TRỢ LÝ AI CHO VĂN PHÒNG CÔNG CHỨNG

---

## 1. TỔNG QUAN DỰ ÁN (PROJECT OVERVIEW)

### 1.1. Bối cảnh (Background)
Vận hành tại các Văn phòng Công chứng (VPCC) hiện nay phụ thuộc rất nhiều vào thao tác thủ công của Thư ký nghiệp vụ và Công chứng viên (CCV). Quy trình từ tiếp nhận hồ sơ, tra cứu ngăn chặn tài sản (UCHI), soạn thảo văn bản từ biểu mẫu mẫu, tính phí công chứng đến lưu trữ tài liệu đều có nhiều lỗ hổng: dễ sai lệch thông tin cá nhân/tài sản, rủi ro ký nhầm tài sản bị ngăn chặn, và thất lạc dữ liệu khách hàng vãng lai.

### 1.2. Mục tiêu hệ thống (Objectives)
* **Số hóa dữ liệu khách hàng:** Quản lý thông tin khách hàng tập trung (CRM), nhận diện và liên kết lịch sử giao dịch khi khách quay lại.
* **Tự động hóa soạn thảo & OCR:** Sử dụng trí tuệ nhân tạo (AI OCR) để bóc tách thông tin từ giấy tờ tùy thân (CCCD, Hộ chiếu) và Sổ đỏ/Sổ hồng, tự động điền (Auto-fill) vào các mẫu hợp đồng và lời chứng.
* **Kiểm soát rủi ro nghiêm ngặt:** Đảm bảo an toàn pháp lý bằng quy trình khóa cứng checklist (kiểm tra UCHI, xác minh CCCD) và lưu vết bằng chứng trực quan qua Webcam.
* **Hỗ trợ nghiệp vụ phụ:** Quản lý luồng cộng tác viên (CTV) dịch thuật và tự động hóa tính phí công chứng theo luật định.

---

## 2. PHÂN QUYỀN & ĐỐI TƯỢNG SỬ DỤNG (USER ROLES & PERSONAS)

Hệ thống được thiết kế phân quyền rõ rệt gồm 5 vai trò:

| Vai trò (Role) | Mô tả công việc | Quyền hạn trên hệ thống |
| :--- | :--- | :--- |
| **Lễ tân (Receptionist)** | Tiếp đón khách hàng đầu vào | Quét giấy tờ tùy thân, khởi tạo hồ sơ mới, tra cứu nhanh thông tin khách hàng cũ. |
| **Thư ký nghiệp vụ (Secretary)** | Xử lý hồ sơ, soạn thảo văn bản | Tiếp nhận hồ sơ được giao, thực hiện checklist, kiểm tra UCHI, soạn hợp đồng bằng AI, tính phí, gửi khách duyệt. |
| **Công chứng viên (CCV)** | Phê duyệt hợp đồng, ký chứng thực | Xem lại hồ sơ, duyệt hợp đồng, kích hoạt webcam chụp ảnh khách tại quầy, bấm hoàn thành hồ sơ. |
| **Trưởng văn phòng (Admin)** | Quản trị vận hành | Quản lý nhân sự, phân phối hồ sơ thủ công, cấu hình biểu mẫu mẫu, xem báo cáo doanh thu và năng suất. |
| **Cộng tác viên (CTV) dịch thuật** | Thực hiện biên dịch tài liệu | Nhận hồ sơ dịch thuật được phân công, tải file gốc, upload file dịch đã hoàn thành, theo dõi deadline. |

---

## 3. QUY TRÌNH LUỒNG CÔNG VIỆC CHÍNH (KEY USER JOURNEY)

### 3.1. Luồng hồ sơ Công chứng hợp đồng đất đai (Case chuyển nhượng)
```mermaid
sequenceDiagram
    participant LT as Lễ Tân
    participant TK as Thư Ký
    participant CCV as Công Chứng Viên
    participant HT as Hệ thống (Supabase)
    
    LT->>HT: 1. Quét CCCD/Sổ đỏ -> Tạo hồ sơ (CHO_CHECK)
    Admin->>HT: 2. Giao hồ sơ cho Thư ký cụ thể
    TK->>HT: 3. Check UCHI & Tích checklist an toàn -> Lưu vết bằng chứng
    TK->>HT: 4. Chọn mẫu hợp đồng + Nhập giá trị -> AI Auto-fill & Tính phí
    TK->>LT: 5. In bản nháp cho khách hàng soát lỗi
    CCV->>HT: 6. Mở webcam chụp ảnh khách hàng -> Nhấn phê duyệt (HOAN_THANH)
    HT->>HT: 7. Trigger: Tự động đóng gói tệp tin vào digital_archives
```

---

## 4. CHI TIẾT YÊU CẦU CHỨC NĂNG (PRODUCT REQUIREMENTS)

### 4.1. Module 1: CRM & Tiếp Nhận Hồ Sơ
* **Yêu cầu chức năng:**
  * Cho phép tải lên hoặc kéo thả (Drag-and-Drop) ảnh/PDF giấy tờ (CCCD 2 mặt, Sổ đỏ/Sổ hồng).
  * Gọi API AI OCR để trích xuất:
    * *Với CCCD:* Số CCCD (`citizen_id`), Họ tên, Ngày sinh, Địa chỉ thường trú.
    * *Với Sổ đỏ:* Số thửa, Tờ bản đồ, Địa chỉ thửa đất, Diện tích, Số phát hành.
  * Tự động gọi hàm tìm kiếm trong cơ sở dữ liệu dựa trên `citizen_id` của khách hàng:
    * Nếu đã tồn tại: Điền tự động thông tin cũ vào form, cho phép cập nhật nếu có thay đổi.
    * Nếu chưa tồn tại: Tạo bản ghi khách hàng mới (`profiles`).
  * Cảnh báo độ tuổi và hạn sử dụng của CCCD (dựa trên các mốc đổi thẻ 25, 40, 60 tuổi).

### 4.2. Module 2: Dashboard Phân Phối Hồ Sơ
* **Yêu cầu chức năng:**
  * Màn hình danh sách hồ sơ thời gian thực dành cho Admin/Trưởng văn phòng.
  * Hiển thị trạng thái hồ sơ theo các bước (`CHO_CHECK`, `DANG_SOAN`, `CHO_KY`, `HOAN_THANH`).
  * Modal phân phối: Admin chọn 1 hồ sơ chưa phân phối, chọn Thư ký nghiệp vụ xử lý từ dropdown, hệ thống cập nhật trường `assigned_to` và gửi thông báo real-time tới Thư ký đó.

### 4.3. Module 3: Giao diện Soạn Thảo & Checklist Nghiệp vụ
* **Yêu cầu chức năng:**
  * **Giao diện Split-Screen:** 50% màn hình bên trái hiển thị File PDF/Ảnh gốc của khách hàng; 50% màn hình bên phải hiển thị checklist nghiệp vụ và form soạn thảo hợp đồng.
  * **Checklist bắt buộc:**
    * 3 mục kiểm tra an toàn: (1) Kiểm tra ngăn chặn trên UCHI; (2) Kiểm tra hạn CCCD; (3) Kiểm tra đối chiếu giấy tờ gốc.
    * Thư ký phải tích đủ cả 3 mục mới được mở khóa tính năng soạn thảo/tính phí.
    * Yêu cầu đính kèm tệp tin chụp màn hình kết quả tìm kiếm UCHI để làm bằng chứng pháp lý.
  * **AI Auto-fill:** Thư ký chọn loại biểu mẫu hợp đồng từ dropdown, hệ thống gửi yêu cầu cấu trúc dữ liệu khách hàng + thông tin tài sản vào file Word (`.docx`) mẫu, tạo ra file hợp đồng hoàn thiện lưu vào Supabase Storage.

### 4.4. Module 4: Báo Phí & Xuất Hóa Đơn Tự Động
* **Yêu cầu chức năng:**
  * Form tính phí gồm: Ô nhập "Giá trị giao dịch trên hợp đồng", Ô nhập "Giá trị đất theo quy định của nhà nước" (hoặc tự động tra cứu theo đường nếu có DB giá đất).
  * Hàm tự động so sánh lấy giá trị lớn nhất: `Gia_Tri_Tinh_Phi = Max(Gia_Hop_Dong, Gia_Nha_Nuoc)`.
  * Áp dụng bảng tính phí lũy tiến theo Thông tư 257/2016/TT-BTC để tính ra `total_fee` (Phí công chứng).
  * Tích hợp cổng Hóa đơn điện tử để click "Xuất hóa đơn" phát hành hóa đơn điện tử tự động và gửi link hóa đơn cho KH qua Zalo.

### 4.5. Module 5: Phê Duyệt & Đóng Gói Lưu Trữ
* **Yêu cầu chức năng:**
  * Giao diện dành riêng cho Công chứng viên (CCV) hiển thị hồ sơ trạng thái `CHO_KY`.
  * Nút "Ký duyệt & Đóng dấu" khi bấm sẽ hiển thị Modal gọi camera trực tiếp thông qua API webcam của thiết bị (`react-webcam`).
  * Thực hiện chụp ảnh khách hàng trực tiếp tại quầy cầm CCCD. Ảnh lưu vào bucket `case_photos`.
  * Sau khi ảnh lưu thành công, hệ thống đổi trạng thái case sang `HOAN_THANH` và kích hoạt Database Trigger:
    * Gom toàn bộ file đính kèm liên quan đến case (file quét đầu vào, file hợp đồng đã ký, file hóa đơn, ảnh webcam).
    * Tạo mã lưu trữ điện tử tự sinh (`archive_code`) theo định dạng `[YYYY]-[MÃ_DỊCH_VỤ]-[SỐ_THỨ_TỰ]`.
    * Lưu cấu trúc lưu trữ này vào bảng `digital_archives` phục vụ việc tìm kiếm nhanh.

### 4.6. Module 6: Phân hệ Dịch Thuật
* **Yêu cầu chức năng:**
  * Quản lý danh sách CTV dịch thuật bên ngoài (Họ tên, SĐT, Ngôn ngữ chuyên ngành).
  * Khi tạo case dịch thuật, Thư ký gán CTV xử lý và đặt hạn nộp bài (deadline).
  * CTV có giao diện portal riêng để đăng nhập, xem danh sách bài dịch được giao, tải file gốc về dịch, và tải file dịch (`.docx`) ngược lên hệ thống.
  * Hệ thống tự động đếm ngược thời gian và gửi tin nhắn cảnh báo khi sắp hết hạn.

---

## 5. THIẾT KẾ CƠ SỞ DỮ LIỆU (DATABASE SCHEMA - SUPABASE POSTGRESQL)

Dưới đây là mã SQL khởi tạo cấu trúc dữ liệu chuẩn để đưa vào AI Studio thiết lập Database:

```sql
-- 1. BẢNG KHÁCH HÀNG (PROFILES / CLIENTS)
CREATE TABLE profiles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    full_name VARCHAR(255) NOT NULL,
    citizen_id VARCHAR(50) UNIQUE NOT NULL, -- Số CCCD/Hộ chiếu
    phone VARCHAR(20),
    birthday DATE,
    address TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
);

-- 2. BẢNG QUẢN LÝ HỒ SƠ (CASES)
CREATE TYPE case_status AS ENUM ('CHO_CHECK', 'DANG_SOAN', 'CHO_KY', 'HOAN_THANH');
CREATE TABLE cases (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    client_id UUID REFERENCES profiles(id) ON DELETE RESTRICT,
    assigned_to UUID, -- Liên kết tới auth.users của Supabase (Thư ký xử lý)
    service_type VARCHAR(100) NOT NULL, -- Ví dụ: SAO_Y, CHUNG_THUC, CHUYEN_NHUONG, DICH_THUAT
    status case_status DEFAULT 'CHO_CHECK' NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
);

-- 3. BẢNG CHECKLIST NGHIỆP VỤ BẮT BUỘC
CREATE TABLE case_checklists (
    case_id UUID PRIMARY KEY REFERENCES cases(id) ON DELETE CASCADE,
    check_uchi BOOLEAN DEFAULT FALSE NOT NULL,         -- Đã check hệ thống UCHI
    check_cccd_expiry BOOLEAN DEFAULT FALSE NOT NULL,  -- Đã check thời hạn giấy tờ tùy thân
    check_matching BOOLEAN DEFAULT FALSE NOT NULL,     -- Đã check đối chiếu thực tế trùng khớp
    uchi_screenshot_url TEXT,                          -- Link ảnh chụp màn hình check UCHI làm bằng chứng
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
);

-- 4. BẢNG TÍNH PHÍ CÔNG CHỨNG
CREATE TABLE case_fees (
    case_id UUID PRIMARY KEY REFERENCES cases(id) ON DELETE CASCADE,
    land_value NUMERIC(15, 2) DEFAULT 0,              -- Giá trị đất nhà nước quy định
    contract_value NUMERIC(15, 2) DEFAULT 0,          -- Giá trị giao dịch trên hợp đồng
    total_fee NUMERIC(15, 2) DEFAULT 0,               -- Tổng phí công chứng phải thu
    invoice_url TEXT,                                 -- Link hóa đơn điện tử
    created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
);

-- 5. BẢNG LƯU TRỮ HỒ SƠ ĐIỆN TỬ
CREATE TABLE digital_archives (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    case_id UUID REFERENCES cases(id) ON DELETE RESTRICT,
    archive_code VARCHAR(100) UNIQUE NOT NULL,         -- Mã lưu trữ tự sinh
    file_paths_json JSONB NOT NULL,                    -- Danh sách các đường dẫn file tài liệu lưu trữ
    archived_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
);

-- 6. BẢNG QUẢN LÝ CỘNG TÁC VIÊN DỊCH THUẬT
CREATE TABLE translators (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    full_name VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    email VARCHAR(100),
    languages TEXT[],                                  -- Các ngôn ngữ dịch thuật (ví dụ: ['ENG', 'JPN'])
    created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
);

-- 7. BẢNG CHI TIẾT CÔNG VIỆC DỊCH THUẬT
CREATE TABLE translation_tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    case_id UUID REFERENCES cases(id) ON DELETE CASCADE,
    translator_id UUID REFERENCES translators(id) ON DELETE SET NULL,
    source_file_url TEXT NOT NULL,                     -- File gốc cần dịch (PDF/Ảnh)
    translated_file_url TEXT,                          -- File bản dịch đã hoàn thành (.docx)
    deadline TIMESTAMP WITH TIME ZONE,
    status VARCHAR(50) DEFAULT 'ASSIGNED' NOT NULL,    -- ASSIGNED, TRANSLATING, COMPLETED, OVERDUE
    completed_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
);
```

---

## 6. YÊU CẦU PHI CHỨC NĂNG (NON-FUNCTIONAL REQUIREMENTS)

### 6.1. Bảo mật và Quyền riêng tư (Security & Privacy)
* **Mã hóa dữ liệu:** Toàn bộ thông tin cá nhân của khách hàng (đặc biệt là số CCCD, ảnh quét) phải được truyền qua kết nối HTTPS bảo mật.
* **RLS (Row Level Security):** Áp dụng chính sách bảo mật dòng trên Supabase để đảm bảo CTV dịch thuật chỉ xem được những task dịch thuật được gán cho họ, không xem được thông tin các case đất đai hay tài chính khác của văn phòng.

### 6.2. Hiệu năng & Khả dụng (Performance & Usability)
* **Thời gian phản hồi OCR:** API nhận diện OCR từ file ảnh giấy tờ tùy thân không được vượt quá **3 giây** cho mỗi trang tài liệu.
* **Độ tương thích (Responsiveness):** Phần mềm hoạt động mượt mà trên trình duyệt Web máy tính (dành cho Thư ký và CCV thao tác chính) và trên điện thoại di động (dành cho Lễ tân chụp ảnh giấy tờ nhanh tại quầy).
