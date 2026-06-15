# 💡 Skill: Tích Hợp Gemini AI OCR (google-genai SDK)

## 1. Giới thiệu
Tài liệu này hướng dẫn cách gọi API Gemini để bóc tách thông tin từ ảnh chụp/PDF của CCCD và Sổ Đỏ bằng thư viện SDK mới nhất: `google-genai`.

---

## 2. Cấu hình & Khởi tạo (Node.js / TypeScript)

> [!WARNING]
> Không sử dụng thư viện cũ `@google/generative-ai`. Hãy sử dụng `@google/genai` (Google GenAI SDK chính thức).

```typescript
import { GoogleGenAI, Type } from '@google/genai';

// Khởi tạo client
const ai = new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY });
```

---

## 3. Schema bóc tách CCCD Việt Nam

Để đảm bảo kết quả trả về là JSON sạch, chúng ta định nghĩa schema cấu trúc cho Gemini:

```typescript
const cccdResponseSchema = {
  type: Type.OBJECT,
  properties: {
    citizen_id: { 
      type: Type.STRING, 
      description: "Số định danh cá nhân / Số CCCD gồm 12 chữ số" 
    },
    full_name: { 
      type: Type.STRING, 
      description: "Họ tên viết in hoa đầy đủ dấu" 
    },
    birthday: { 
      type: Type.STRING, 
      description: "Ngày sinh định dạng YYYY-MM-DD" 
    },
    address: { 
      type: Type.STRING, 
      description: "Địa chỉ thường trú ghi trên mặt sau của thẻ" 
    },
    expiry_date: { 
      type: Type.STRING, 
      description: "Ngày hết hạn của thẻ định dạng YYYY-MM-DD" 
    }
  },
  required: ["citizen_id", "full_name", "birthday", "address"]
};
```

---

## 4. Hàm Gọi API Bóc Tách OCR (CCCD & Sổ Đỏ)

```typescript
async function performOcr(fileBuffer: Buffer, mimeType: string, isRedBook: boolean) {
  const modelName = 'gemini-1.5-flash';
  
  // Chuyển đổi file sang định dạng part của Gemini API
  const filePart = {
    inlineData: {
      data: fileBuffer.toString('base64'),
      mimeType: mimeType
    }
  };

  const schema = isRedBook ? redBookResponseSchema : cccdResponseSchema;
  const prompt = isRedBook 
    ? "Hãy đọc cuốn Sổ Đỏ/Sổ Hồng này và trích xuất thông tin thửa đất, diện tích và số phát hành GCN." 
    : "Hãy đọc ảnh chụp thẻ Căn cước công dân này và trích xuất thông tin cá nhân của chủ thẻ.";

  const response = await ai.models.generateContent({
    model: modelName,
    contents: [filePart, prompt],
    config: {
      responseMimeType: "application/json",
      responseSchema: schema,
      temperature: 0.1 // Để độ sáng tạo thấp để OCR chính xác hơn
    }
  });

  return JSON.parse(response.text);
}
```

---

## 5. Schema bóc tách Sổ Đỏ (Red Book Schema)

```typescript
const redBookResponseSchema = {
  type: Type.OBJECT,
  properties: {
    land_lot_number: { type: Type.STRING, description: "Số thửa đất" },
    map_sheet_number: { type: Type.STRING, description: "Số tờ bản đồ" },
    land_address: { type: Type.STRING, description: "Địa chỉ thửa đất" },
    area: { type: Type.NUMBER, description: "Diện tích thửa đất tính bằng m2 (chỉ lấy số)" },
    purpose: { type: Type.STRING, description: "Mục đích sử dụng đất" },
    book_number: { type: Type.STRING, description: "Số phát hành GCN hoặc số vào sổ cấp GCN" }
  },
  required: ["land_lot_number", "map_sheet_number", "land_address", "area"]
};
```
