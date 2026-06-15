# 🔄 SOP: Khởi Tạo & Cấu Hình Cơ Sở Dữ Liệu (setup_database.md)

> **Mục đích**: Hướng dẫn từng bước cho Database Specialist triển khai và xác minh cấu trúc DB cho NotaryOS trên Supabase.

---

## BƯỚC 1: Chạy Script SQL Khởi Tạo Bảng & Quan Hệ
1. Đăng nhập vào Supabase Dashboard hoặc sử dụng migration CLI.
2. Truy cập **SQL Editor** và thực hiện chạy script SQL mẫu định nghĩa tại `.agent/context/modules/database_schema.md` (hoặc PRD Section 5).
3. Xác minh các ràng buộc khóa ngoại:
   - `cases.client_id` → `profiles.id` (RESTRICT)
   - `case_checklists.case_id` → `cases.id` (CASCADE)
   - `case_fees.case_id` → `cases.id` (CASCADE)

---

## BƯỚC 2: Cấu Hình RLS (Row Level Security)
Thiết lập chính sách bảo mật dòng để kiểm soát truy cập cho nhân viên văn phòng và CTV dịch thuật:

```sql
-- Kích hoạt RLS cho các bảng nghiệp vụ
ALTER TABLE cases ENABLE ROW LEVEL SECURITY;
ALTER TABLE case_checklists ENABLE ROW LEVEL SECURITY;
ALTER TABLE translation_tasks ENABLE ROW LEVEL SECURITY;

-- Tạo policy cho Thư ký và CCV (quyền toàn bộ trên cases)
CREATE POLICY staff_all_cases ON cases 
    FOR ALL 
    TO authenticated 
    USING (auth.uid() = assigned_to OR auth.jwt() ->> 'role' = 'ccv');

-- Tạo policy riêng biệt cho CTV dịch thuật (chỉ xem tasks được giao)
CREATE POLICY translator_select_tasks ON translation_tasks 
    FOR SELECT 
    TO authenticated 
    USING (translator_id = (SELECT id FROM translators WHERE email = auth.email()));
```

---

## BƯỚC 3: Tạo PL/pgSQL Function & Trigger Tự Động Lưu Trữ Số
Thiết lập trigger tự động đóng gói hồ sơ sang bảng `digital_archives` khi status chuyển thành `HOAN_THANH`:

```sql
CREATE OR REPLACE FUNCTION archive_completed_case()
RETURNS TRIGGER AS $$
DECLARE
    client_cccd VARCHAR(50);
    archive_code_gen VARCHAR(100);
    doc_paths JSONB;
BEGIN
    IF NEW.status = 'HOAN_THANH' AND OLD.status != 'HOAN_THANH' THEN
        -- 1. Lấy CCCD của khách hàng
        SELECT citizen_id INTO client_cccd FROM profiles WHERE id = NEW.client_id;
        
        -- 2. Sinh mã lưu trữ tự động
        archive_code_gen := TO_CHAR(NOW(), 'YYYY') || '-' || NEW.service_type || '-' || LPAD(NEW.id::text, 6, '0');
        
        -- 3. Đóng gói danh sách file liên quan (mô phỏng mảng JSON chứa các path)
        doc_paths := json_build_array(
            'cases/' || NEW.id || '/so_do.pdf',
            'cases/' || NEW.id || '/cccd_khach.pdf',
            'cases/' || NEW.id || '/hop_dong_completed.docx',
            'cases/' || NEW.id || '/uchi_screenshot.png',
            'case_photos/' || NEW.id || '/webcam_signing.jpg'
        )::jsonb;

        -- 4. Ghi nhận vào digital_archives
        INSERT INTO digital_archives (case_id, archive_code, file_paths_json, archived_at)
        VALUES (NEW.id, archive_code_gen, doc_paths, NOW());
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Gắn trigger vào bảng cases
CREATE TRIGGER trigger_archive_case
    AFTER UPDATE ON cases
    FOR EACH ROW
    EXECUTE FUNCTION archive_completed_case();
```

---

## BƯỚC 4: Xác Minh & Kiểm Thử Cấu Trúc (Verification)
1. Thử tạo mới profile khách hàng có trùng `citizen_id` $\rightarrow$ Hệ thống bắt buộc phải báo lỗi trùng UNIQUE.
2. Cập nhật trạng thái một `case` sang `HOAN_THANH` $\rightarrow$ Kiểm tra bảng `digital_archives` có tự động sinh dòng dữ liệu mới và mã `archive_code` tương ứng không.
3. Sử dụng tài khoản CTV dịch thuật truy cập $\rightarrow$ Đảm bảo không thể đọc dữ liệu của bảng `cases` hay `case_fees`.
