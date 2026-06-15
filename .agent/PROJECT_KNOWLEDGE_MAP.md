# 🗺️ NotaryOS Project Knowledge Map — Bản Đồ Logic Hệ Thống

> **Mục đích**: Lưu trữ toàn bộ kiến trúc tổng thể, cấu trúc cơ sở dữ liệu, vòng đời trạng thái của hồ sơ (Case) và phân hệ của NotaryOS.

---

## 1. Kiến Trúc Hệ Thống (Architecture Overview)

```
                            ┌────────────────────────┐
                            │      React Frontend    │ (Tailwind CSS, Split-screen UI)
                            │   (Kiosk, Staff, CCV)  │
                            └───────────┬────────────┘
                                        │ HTTPS (REST / RPC / Storage)
                   ┌────────────────────┴────────────────────┐
                   ▼                                         ▼
     ┌───────────────────────────┐             ┌───────────────────────────┐
     │      Supabase BaaS        │             │      Gemini AI OCR        │
     │                           │             │       (1.5 Flash)         │
     │ - Tables: profiles, cases │             │  - CCCD OCR Extraction    │
     │ - Storage: templates,     │             │  - Sổ Đỏ OCR Extraction   │
     │   documents, photos       │             └───────────────────────────┘
     │ - Trigger: Auto-Archiver  │
     └───────────────────────────┘
```

### Phân vai và Quyền hạn trên Hệ thống:
1. **Lễ tân (Receptionist):** Quét CCCD/Sổ Đỏ, nhập thông tin, khởi tạo hồ sơ (`CHO_CHECK`).
2. **Thư ký nghiệp vụ (Secretary):** Kiểm tra UCHI, thực hiện checklist, chạy AI Auto-fill hợp đồng, tính phí công chứng.
3. **Công chứng viên (CCV):** Phê duyệt dự thảo, kích hoạt webcam chụp ảnh ký lăn tay tại quầy, hoàn tất hồ sơ (`HOAN_THANH`).
4. **Trưởng văn phòng (Admin):** Xem Dashboard trạng thái thời gian thực, phân phối hồ sơ cho Thư ký xử lý.
5. **Cộng tác viên (CTV) dịch thuật:** Portal riêng, nhận tài liệu, xem đồng hồ đếm ngược (countdown) và upload bản dịch hoàn chỉnh.

---

## 2. Vòng Đời Trạng Thái Hồ Sơ (Case Lifecycle)

```
 [Lễ Tân tạo] ──► CHO_CHECK ──► DANG_SOAN ──► CHO_KY ──► HOAN_THANH [Trigger Đóng Gói]
                    │             │             │
                    ▼             ▼             ▼
             (Chờ phân phối) (Thư ký xử lý) (CCV phê duyệt)
```

| Trạng thái (Status) | Ý nghĩa nghiệp vụ | Điều kiện chuyển tiếp (Transition Rules) |
| :--- | :--- | :--- |
| **`CHO_CHECK`** | Hồ sơ được khởi tạo bởi Lễ tân hoặc Khách hàng quét QR. | Tự động tạo sau khi quét OCR giấy tờ. Chờ Admin gán Thư ký. |
| **`DANG_SOAN`** | Thư ký nghiệp vụ đang xử lý kiểm tra an toàn và soạn thảo. | Admin phân công cho 1 Thư ký nghiệp vụ cụ thể. |
| **`CHO_KY`** | Đã hoàn tất dự thảo hợp đồng, kiểm tra UCHI và tính phí. | Thư ký phải tích đủ 3 checkbox checklist nghiệp vụ an toàn. |
| **`HOAN_THANH`** | Công chứng viên đã ký duyệt hồ sơ giấy và lưu kho số. | CCV phải kích hoạt webcam chụp ảnh xác thực khách hàng tại quầy. |

---

## 3. Cấu Trúc Cơ Sở Dữ Liệu (Supabase Postgres)

Xem chi tiết SQL khởi tạo tại `.agent/context/modules/database_schema.md`. Dưới đây là các bảng chính:

1. **`profiles`**: Thông tin cá nhân khách hàng (citizen_id là UNIQUE để check trùng lặp).
2. **`cases`**: Thông tin chi tiết hồ sơ giao dịch (`status`, `service_type`, `assigned_to`).
3. **`case_checklists`**: Lưu vết an toàn pháp lý (`check_uchi`, `check_cccd_expiry`, `check_matching`, `uchi_screenshot_url`).
4. **`case_fees`**: Thông tin giá trị hợp đồng, giá đất nhà nước, phí công chứng lũy tiến (`total_fee`), link hóa đơn (`invoice_url`).
5. **`digital_archives`**: Đóng gói hồ sơ số tự động khi hoàn thành (`archive_code`, `file_paths_json`).
6. **`translators`**: Danh sách cộng tác viên dịch thuật bên ngoài.
7. **`translation_tasks`**: Nhiệm vụ dịch thuật được gán, file gốc, file dịch, deadline, trạng thái (`status`: ASSIGNED, TRANSLATING, COMPLETED, OVERDUE).

---

## 4. Danh Sách Các Trang Giao Diện (Frontend Routes Map)

* **`/reception`**: Giao diện Lễ tân tiếp nhận hồ sơ, drag-and-drop OCR CCCD & Sổ đỏ.
* **`/admin/dashboard`**: Dashboard phân phối việc của Trưởng văn phòng.
* **`/secretary/cases`**: Danh sách hồ sơ của Thư ký.
* **`/secretary/cases/[id]`**: Giao diện Split-screen đối chiếu tài liệu & xử lý checklist, soạn thảo, tính phí.
* **`/ccv/cases/[id]`**: Giao diện phê duyệt của Công chứng viên, tích hợp webcam.
* **`/translator/portal`**: Giao diện Portal dành riêng cho CTV dịch thuật với countdown timer.
