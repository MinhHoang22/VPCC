# 🎭 NotaryOS Task Orchestrator — Bộ Não Điều Phối

> **AI PHẢI đọc file này ĐẦU TIÊN khi bắt đầu mỗi phiên làm việc.**
> File này tự động định tuyến (route) các yêu cầu phát triển phần mềm đến đúng Agent và SOP tương ứng.

---

## 1. Phân Loại Task (Auto-Routing)

Khi nhận yêu cầu từ người dùng, hãy đối chiếu từ khóa hoặc prefix để phân loại và định tuyến:

| Prefix / Từ khóa | Agent Chịu Trách Nhiệm | Quy Trình Standard Operating Procedure (SOP) |
| :--- | :--- | :--- |
| `[DB]` hoặc "database", "bảng", "migration", "RLS" | `database_specialist` | `setup_database.md` |
| `[FEAT-BE]` hoặc "OCR", "auto-fill", "word", "phí công chứng" | `backend_developer` | `implement_ocr_service.md` |
| `[FEAT-FE]` hoặc "split-screen", "webcam", "giao diện", "checklist" | `frontend_developer` | `implement_split_screen.md` |
| `[FEAT-FULL]` hoặc "dịch thuật", "CTV", "toàn bộ luồng" | `backend_developer` + `frontend_developer` | `implement_translator_portal.md` |
| `[BUG]` hoặc "bị lỗi", "fix", "sửa lỗi" | `legal_workflow_checker` (kiểm tra) + Dev | `fix_bug.md` (nếu có) |
| `[REVIEW]` hoặc "review", "đánh giá", "kiểm tra code" | `legal_workflow_checker` | `code_review.md` |

### Ví dụ phân loại tự động:
```
Yêu cầu: "thêm trường số điện thoại vào bảng profiles và hiển thị lên giao diện tiếp nhận"
→ Phân tích: DB change (profiles table) + Frontend change (tiếp nhận UI)
→ Route: database_specialist + frontend_developer
→ SOP: setup_database.md + update UI
```

---

## 2. Pre-Flight Checklist (LUÔN chạy trước khi viết code)

Trước khi bắt đầu thực hiện bất kỳ thay đổi nào, hãy tuân thủ nghiêm ngặt các bước:

### Bước 1: Load Domain Context
```
□ Đọc `.agent/context/modules/` của module liên quan (ví dụ: `reception_flow.md`)
□ Đọc `.agent/PROJECT_KNOWLEDGE_MAP.md` để nắm cấu trúc DB và luồng dữ liệu
```

### Bước 2: Check Error & Decision Memory
```
□ Kiểm tra `.agent/memory/decisions.md` để xem các quyết định kiến trúc đã duyệt
□ Kiểm tra `.agent/memory/patterns_learned.md` để kế thừa code mẫu chuẩn
```

### Bước 3: Thiết kế và Tạo Spec (Cho các task phức tạp)
```
□ Nếu là task tạo bảng mới hoặc sửa đổi nghiệp vụ lõi (tính phí, khóa checklist):
□ Tạo file spec tại `.agent/specs/` (ví dụ: `.agent/specs/new_schema.json`)
□ DỪNG LẠI và yêu cầu người dùng phê duyệt Kế hoạch trước khi sửa source code.
```

### Bước 4: Thực thi & Kiểm thử
```
□ Thực hiện code theo đúng SOP của workflow được chỉ định
□ Kiểm thử biên dịch (compile) và kiểu dữ liệu (TypeScript check)
□ Kiểm tra lại các ràng buộc nghiệp vụ (ví dụ: Không cho qua khi chưa check UCHI)
```

---

## 3. Post-Task Checklist (Cập nhật tài liệu sau khi code)

Sau khi hoàn thành, hãy cập nhật nhật ký hoạt động:

```
□ Nếu sửa lỗi? → Thêm log vào `.agent/memory/bugs_resolved.md`
□ Có kiến thức mới/code pattern tối ưu? → Thêm vào `.agent/memory/patterns_learned.md`
□ Có thay đổi cấu trúc DB hay API? → Cập nhật `.agent/PROJECT_KNOWLEDGE_MAP.md`
```

---

## 4. Quy Tắc Leo Thang (Escalation Rules)

```
Khi nào AI PHẢI dừng lại để hỏi ý kiến người dùng:
├── Phát hiện xung đột về mặt pháp lý (ví dụ: tính phí công chứng sai quy định Thông tư 257)
├── Có thay đổi lớn về Database Schema ảnh hưởng đến dữ liệu cũ
├── Bị lặp lỗi (loop bug) quá 2 lần ở cùng một vị trí
└── Chưa có Spec/Kế hoạch được duyệt đối với các task phức tạp
```
