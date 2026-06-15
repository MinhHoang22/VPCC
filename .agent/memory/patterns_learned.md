# 💾 Patterns Learned & Code Guidelines - NotaryOS

Tài liệu này lưu trữ các bài học kinh nghiệm, code patterns chuẩn hóa và cách sửa các lỗi lặp đi lặp lại trong quá trình phát triển NotaryOS.

---

## 💡 PATTERN-0001: Khởi tạo Client Gemini AI (google-genai SDK)

- **Vấn đề**: Sử dụng sai SDK cũ gây lỗi runtime.
- **Giải pháp**: Luôn import từ `@google/genai` và khởi tạo như sau:

```typescript
// ĐÚNG:
import { GoogleGenAI } from '@google/genai';
const ai = new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY });

// SAI (Tránh dùng):
// import { GoogleGenerativeAI } from '@google/generative-ai';
```

---

## 💡 PATTERN-0002: Kiểm tra kiểu dữ liệu trong SQL Triggers

- **Vấn đề**: Database trigger tự động lưu kho số bị crash nếu dữ liệu cột `status` chưa được cập nhật chính xác sang `HOAN_THANH`.
- **Giải pháp**: Luôn bổ sung kiểm tra điều kiện `NEW.status = 'HOAN_THANH' AND OLD.status != 'HOAN_THANH'` để trigger chỉ kích hoạt đúng 1 lần duy nhất khi hoàn tất hồ sơ.

---

## 💡 PATTERN-0003: Render File Word Mẫu trên Edge Function

- **Vấn đề**: Đọc file trực tiếp từ đĩa cục bộ trên Edge Function gây lỗi file not found.
- **Giải pháp**: Luôn lưu file mẫu `.docx` vào Supabase Storage bucket `document_templates`, sau đó tải về dưới dạng Binary Buffer (`ArrayBuffer`) để nạp vào Pizzip.
