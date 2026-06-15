# 📖 Hướng Dẫn Sử Dụng Multi-Agent System — Prompt Cookbook (NotaryOS)

> **Tài liệu hướng dẫn dành cho Nhà phát triển (User) để ra lệnh cho AI.**
> Copy các mẫu prompt bên dưới, thay thế thông tin trong ngoặc vuông `[...]` và gửi cho AI.

---

## 1. Setup / Thay Đổi Cấu Trúc Database (`[DB]`)

### Khi nào dùng?
Cần tạo bảng mới, thêm trường thông tin (column), thiết lập Row Level Security (RLS) hoặc tạo database trigger trên Supabase.

### Prompt Mẫu
```
[DB] Thiết lập bảng [TÊN BẢNG] trong Supabase

Yêu cầu:
- Schema: [các trường, kiểu dữ liệu, khóa chính, khóa ngoại]
- RLS: [quyền truy cập cho các vai trò Lễ tân, Thư ký, CCV, CTV]
- Trigger/Function: [nếu có, ví dụ tự động đóng gói khi status đổi thành HOAN_THANH]

Đọc kỹ .agent/context/modules/database_schema.md trước khi làm.
```

---

## 2. Phát Triển Tính Năng Backend / AI OCR (`[FEAT-BE]`)

### Khi nào dùng?
Cần xây dựng Edge Function gọi Gemini API để bóc tách thông tin CCCD/Sổ Đỏ hoặc sinh file Word tự động.

### Prompt Mẫu
```
[FEAT-BE] Viết service OCR bóc tách tài liệu [CCCD hoặc Sổ Đỏ]

Yêu cầu:
- Sử dụng SDK mới: `google-genai` (Client: `genai.Client()`)
- Sử dụng cấu hình responseSchema để trả về JSON chuẩn
- API Endpoint: [đường dẫn API]
- Lưu kết quả vào bảng: [tên bảng]

Tham khảo code mẫu tại .agent/skills/ocr_gemini.md.
```

---

## 3. Thiết Kế Giao Diện Frontend (`[FEAT-FE]`)

### Khi nào dùng?
Cần thiết kế giao diện Tiếp nhận, Split-Screen đối chiếu, Dashboard CCV, hoặc tích hợp Webcam.

### Prompt Mẫu
```
[FEAT-FE] Thiết kế giao diện [TÊN MÀN HÌNH]

Yêu cầu:
- Layout: [Split-screen 50/50, Table list, Modal popup]
- Công nghệ: React, Tailwind CSS, [react-webcam / react-dropzone]
- Ràng buộc: [Ví dụ: khóa nút Soạn thảo khi chưa tích đủ 3 checkbox checklist]

Xem các pattern chuẩn tại .agent/skills/ui_components.md (nếu có) hoặc .agent/context/modules/ secretary_workflow.md.
```

---

## 4. Phát Triển Toàn Bộ Tính Năng Full-Stack Dịch Thuật (`[FEAT-FULL]`)

### Khi nào dùng?
Xây dựng tính năng phân hệ dịch thuật đồng bộ từ tiếp nhận hồ sơ, gán CTV đến đếm ngược deadline trên portal CTV.

### Prompt Mẫu
```
[FEAT-FULL] Phát triển phân hệ Dịch thuật Công chứng (CTV Portal)

Yêu cầu:
- DB: Tạo bảng translators và translation_tasks
- BE: API giao việc, API nộp bản dịch, cron check deadline gửi cảnh báo
- FE: Giao diện Portal CTV (Trần Thảo) hiển thị Countdown Timer
- State: ASSIGNED → TRANSLATING → COMPLETED/OVERDUE

Đọc kỹ tài liệu quy trình luồng tại .agent/context/modules/translation_portal.md.
```

---

## 5. Sửa Lỗi Nghiệp Vụ Pháp Lý hoặc Kỹ Thuật (`[BUG]`)

### Khi nào dùng?
Hệ thống cho phép tạo hợp đồng khi chưa kiểm tra UCHI, hoặc tính sai phí công chứng lũy tiến.

### Prompt Mẫu
```
[BUG] Lỗi [MÔ TẢ LỖI]

Triệu chứng: [chi tiết lỗi]
Tác động nghiệp vụ: [ảnh hưởng đến an toàn pháp lý / trải nghiệm người dùng]
Cách tái hiện (Reproduce): [các bước tái hiện]
Yêu cầu: Kiểm tra quy trình checklist và áp dụng sửa đổi.

Đọc kỹ .agent/memory/bugs_resolved.md trước khi sửa.
```
