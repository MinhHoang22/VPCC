# HƯỚNG DẪN KỸ THUẬT CHI TIẾT: PHÂN RÃ CÔNG VIỆC & GIẢI PHÁP CÔNG NGHỆ
### DỰ ÁN: HỆ THỐNG NOTARYOS CRM & AI ASSISTANT

Tài liệu này phân rã chi tiết các đầu việc kỹ thuật từ bản dựng base, đề xuất công nghệ và kiến trúc xử lý cụ thể cho từng tính năng phức tạp (OCR, Auto-fill Word, Tính phí, Webcam, Lưu trữ).

---

## 1. GIẢI PHÁP AI OCR (BÓC TÁCH GIẤY TỜ VIỆT NAM)
Để bóc tách thông tin từ ảnh chụp/PDF của **CCCD** và **Sổ Đỏ**, chúng ta có 2 hướng tiếp cận kỹ thuật chính:

### 🚀 Phương án Khuyên dùng: Sử dụng Multimodal LLM (Gemini 1.5 Flash / Pro API)
Thay vì dùng các thư viện OCR truyền thống (chỉ trả về text thô rồi phải tự viết regex tách tên, số rất dễ lỗi), chúng ta sử dụng khả năng đọc ảnh và xuất JSON có cấu trúc (Structured Outputs) của Gemini API.

* **Cơ chế hoạt động:**
  1. Frontend gửi ảnh CCCD/Sổ Đỏ lên Supabase Edge Function (hoặc Backend Node.js).
  2. Backend gọi API Gemini với chế độ `responseSchema` (định nghĩa định dạng JSON mong muốn).
  3. Gemini trả về JSON chuẩn sạch 100%.

* **Định nghĩa Schema cho CCCD (Ví dụ trong Node.js/Typescript):**
  ```typescript
  const cccdSchema = {
    type: "object",
    properties: {
      citizen_id: { type: "string", description: "Số căn cước công dân gồm 12 chữ số" },
      full_name: { type: "string", description: "Họ và tên viết in hoa" },
      birthday: { type: "string", description: "Ngày sinh định dạng YYYY-MM-DD" },
      address: { type: "string", description: "Nơi thường trú" },
      expiry_date: { type: "string", description: "Ngày hết hạn thẻ" }
    },
    required: ["citizen_id", "full_name", "birthday", "address"]
  };
  ```

* **Định nghĩa Schema cho Sổ Đỏ:**
  ```typescript
  const redbookSchema = {
    type: "object",
    properties: {
      land_lot_number: { type: "string", description: "Số thửa đất" },
      map_sheet_number: { type: "string", description: "Số tờ bản đồ" },
      land_address: { type: "string", description: "Địa chỉ thửa đất" },
      area: { type: "number", description: "Diện tích thửa đất tính bằng m2" },
      purpose: { type: "string", description: "Mục đích sử dụng đất" },
      expiry: { type: "string", description: "Thời hạn sử dụng" },
      book_number: { type: "string", description: "Số phát hành GCN (chữ đỏ trang 1) hoặc Số vào sổ cấp GCN" }
    },
    required: ["land_lot_number", "map_sheet_number", "land_address", "area"]
  };
  ```

---

## 2. GIẢI PHÁP AUTO-FILL MẪU HỢP ĐỒNG WORD (.DOCX)
Chúng ta cần sinh ra file Word hợp đồng thực tế từ mẫu `.docx` đã thiết kế sẵn các thẻ (tag) như `{ten_chong_ban}`, `{cccd_chong_ban}`, `{thua_dat_so}`...

* **Công nghệ sử dụng:** Thư viện **`docxtemplater`** (Dành cho Node.js/JavaScript) kết hợp với **`pizzip`** để đọc nén file zip/docx.
* **Quy trình xử lý trên Backend (Node.js/Supabase Edge Function):**
  1. Tải file template `.docx` từ Supabase Storage xuống bộ nhớ đệm dưới dạng binary.
  2. Nạp file vào `docxtemplater`.
  3. Truyền object dữ liệu (đã lấy từ cơ sở dữ liệu `profiles` và `cases`) vào hàm render:
     ```javascript
     const PizZip = require('pizzip');
     const Docxtemplater = require('docxtemplater');
     
     // Đọc file mẫu
     const zip = new PizZip(contentOfDocxTemplate);
     const doc = new Docxtemplater(zip, {
         paragraphLoop: true,
         linebreaks: true,
     });
     
     // Truyền dữ liệu động
     doc.render({
         ten_chong_ban: "TRẦN VĂN B",
         cccd_chong_ban: "038090005678",
         ten_vo_ban: "LÊ THỊ C",
         cccd_vo_ban: "001192009876",
         thua_dat_so: "245",
         to_ban_do_so: "18",
         dia_chi_dat: "Xã Tây Tựu, Quận Bắc Từ Liêm, Hà Nội"
     });
     
     // Xuất file mới
     const buf = doc.getZip().generate({ type: 'nodebuffer' });
     // Upload file buf này lên Supabase Storage bucket `case_documents`
     ```

---

## 3. THUẬT TOÁN TÍNH PHÍ CÔNG CHỨNG TỰ ĐỘNG (THÔNG TƯ 257)
Dưới đây là hàm JavaScript chuẩn dùng để tính phí công chứng lũy tiến dựa trên giá trị tài sản (Max của Giá hợp đồng và Giá nhà nước):

```javascript
function calculateNotaryFee(value) {
    if (value <= 100000000) { // Dưới 100 triệu
        return Math.max(50000, value * 0.0005); // Tối thiểu 50k hoặc 0.05%
    } else if (value <= 1000000000) { // Từ 100 triệu đến 1 tỷ
        return 100000 + (value - 100000000) * 0.0006; // 100k + 0.06% phần vượt
    } else if (value <= 3000000000) { // Từ 1 tỷ đến 3 tỷ
        return 1000000 + (value - 1000000000) * 0.0006; // 1 triệu + 0.06% phần vượt
    } else if (value <= 5000000000) { // Từ 3 tỷ đến 5 tỷ
        return 2200000 + (value - 3000000000) * 0.0005; // 2.2 triệu + 0.05% phần vượt
    } else if (value <= 10000000000) { // Từ 5 tỷ đến 10 tỷ
        return 3200000 + (value - 5000000000) * 0.0004; // 3.2 triệu + 0.04% phần vượt
    } else if (value <= 100000000000) { // Từ 100 tỷ trở xuống
        return 5200000 + (value - 10000000000) * 0.0003; // 5.2 triệu + 0.03% phần vượt
    } else { // Trên 100 tỷ
        return Math.min(70000000, 32200000 + (value - 100000000000) * 0.0002); // Tối đa 70 triệu
    }
}

// Ví dụ test:
// console.log(calculateNotaryFee(2000000000)); // Kết quả: 1.600.000đ (Đúng barem)
```

---

## 4. TÍCH HỢP WEBCAM XÁC THỰC LÀM BẰNG CHỨNG PHÁP LÝ
Để CCV chụp ảnh khách hàng tại quầy:

* **Frontend (React):** Sử dụng thư viện **`react-webcam`**.
  * Chụp ảnh và chuyển đổi sang dạng `Base64` hoặc `Blob`.
  * Upload trực tiếp tệp ảnh lên Supabase Storage bucket `case_photos`.
* **Mã nguồn mẫu React:**
  ```jsx
  import React, { useRef, useCallback } from 'react';
  import Webcam from 'react-webcam';

  const WebcamCapture = ({ onCapture }) => {
    const webcamRef = useRef(null);

    const capture = useCallback(() => {
      const imageSrc = webcamRef.current.getScreenshot(); // Trả về Base64 string
      onCapture(imageSrc);
    }, [webcamRef, onCapture]);

    return (
      <div className="flex flex-col items-center">
        <Webcam
          audio={false}
          ref={webcamRef}
          screenshotFormat="image/jpeg"
          className="rounded-lg border-2 border-slate-700"
        />
        <button onClick={capture} className="btn-primary mt-4">
          Chụp ảnh xác thực ký lăn tay
        </button>
      </div>
    );
  };
  ```

---

## 5. ĐÓNG GÓI HỒ SƠ SỐ LƯU TRỮ (SUPABASE TRIGGER)
Khi trạng thái hồ sơ đổi sang `HOAN_THANH`, chúng ta cần gom mọi file đính kèm lại để dễ tìm kiếm.

* **Giải pháp:** Viết một **Database Trigger** hoặc **Supabase Edge Function** thực hiện:
  1. Truy vấn tất cả các bảng liên quan: `case_checklists` (lấy screenshot UCHI), `case_fees` (lấy hóa đơn), và Storage bucket (lấy file hợp đồng `.docx`, ảnh webcam).
  2. Tạo chuỗi mã lưu kho `archive_code` tự động theo định dạng năm + số thứ tự.
  3. Ghi mảng JSON chứa link các file này vào bảng `digital_archives`.

---

## 6. DANH SÁCH CÔNG VIỆC CẦN LÀM (TASK BACKLOG)

Dưới đây là bảng phân rã các Task kỹ thuật cụ thể theo phân quyền:

| Phân hệ / Task | Loại công việc | Mô tả kỹ thuật | Trạng thái |
| :--- | :--- | :--- | :--- |
| **Database Setup** | Backend / SQL | Chạy script SQL khởi tạo các bảng `profiles`, `cases`, `checklists`, `fees`, `digital_archives` trên Supabase. | `Chờ làm` |
| **OCR Service** | AI / Backend | Cấu hình Supabase Edge Function gọi Gemini API để phân tích ảnh CCCD/Sổ Đỏ ra JSON. | `Chờ làm` |
| **Lễ Tân - UI** | Frontend / React | Code vùng kéo thả tải file, gọi API OCR, thiết kế form hiển thị rỗng và tự điền khi quét xong. | `Chờ làm` |
| **Admin Dashboard** | Frontend / React | Hiển thị danh sách hồ sơ mới, thực hiện chức năng gán Thư ký xử lý qua API. | `Chờ làm` |
| **Thư Ký - UI** | Frontend / React | Code giao diện Split-Screen. Tích hợp nút upload ảnh UCHI, điền hợp đồng và tính phí. | `Chờ làm` |
| **Auto-fill Service** | Backend / Node | Viết script Node.js sử dụng `docxtemplater` để điền dữ liệu động vào file mẫu Word. | `Chờ làm` |
| **CCV Approval - UI** | Frontend / React | Thiết kế Modal phê duyệt, gọi `react-webcam` để chụp ảnh khách hàng, cập nhật status. | `Chờ làm` |
| **Archiving Trigger** | Backend / Postgres | Viết Postgres Trigger tự động đóng gói danh sách tài liệu sang bảng `digital_archives`. | `Chờ làm` |
| **CTV Portal** | Frontend / React | Thiết kế trang riêng cho CTV: Đồng hồ đếm ngược, tải file gốc, upload file bản dịch. | `Chờ làm` |
