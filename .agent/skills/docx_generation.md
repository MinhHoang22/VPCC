# 💡 Skill: Sinh Hợp Đồng Word Tự Động (docxtemplater)

## 1. Giới thiệu
Hướng dẫn cách tải file biểu mẫu Word (`.docx`) từ Supabase Storage, điền thông tin khách hàng và thông tin tài sản bằng `docxtemplater` + `pizzip`, sau đó tải file kết quả ngược lên storage.

---

## 2. Thư viện sử dụng
Cài đặt các gói phụ thuộc trên Backend (Node.js):
```bash
npm install pizzip docxtemplater
```

---

## 3. Mã Nguồn Mẫu (Backend Node.js)

```javascript
const PizZip = require('pizzip');
const Docxtemplater = require('docxtemplater');
const { createClient } = require('@supabase/supabase-js');

const supabase = createClient(process.env.SUPABASE_URL, process.env.SUPABASE_SERVICE_ROLE_KEY);

async function generateContractFromTemplate(caseId, templatePath) {
    // 1. Tải file template .docx từ Supabase Storage
    const { data: fileData, error: downloadError } = await supabase
        .storage
        .from('document_templates')
        .download(templatePath);

    if (downloadError) throw downloadError;
    const arrayBuffer = await fileData.arrayBuffer();
    const buffer = Buffer.from(arrayBuffer);

    // 2. Load file vào Pizzip
    const zip = new PizZip(buffer);
    const doc = new Docxtemplater(zip, {
        paragraphLoop: true,
        linebreaks: true,
    });

    // 3. Lấy thông tin chi tiết của case từ database
    const { data: caseInfo, error: dbError } = await supabase
        .from('cases')
        .select(`
            id,
            profiles (full_name, citizen_id, birthday, address),
            case_checklists (uchi_screenshot_url)
        `)
        .eq('id', caseId)
        .single();

    if (dbError) throw dbError;

    // 4. Định nghĩa dữ liệu truyền vào file Word
    const templateData = {
        ten_chong_ban: caseInfo.profiles.full_name,
        cccd_chong_ban: caseInfo.profiles.citizen_id,
        ngay_sinh_chong: caseInfo.profiles.birthday,
        dia_chi_chong: caseInfo.profiles.address,
        // (Thêm thông tin bên mua và thông tin tài sản tương tự)
        thua_dat_so: "245",
        to_ban_do_so: "18",
        dia_chi_dat: "Xã Tây Tựu, Quận Bắc Từ Liêm, Hà Nội"
    };

    // 5. Thay thế các tags trong template và Render
    doc.render(templateData);

    // 6. Xuất buffer của file mới sinh
    const renderedBuffer = doc.getZip().generate({ type: 'nodebuffer' });

    // 7. Upload file Word kết quả lên bucket case_documents
    const outputPath = `cases/${caseId}/hop_dong_chuyen_nhuong.docx`;
    const { error: uploadError } = await supabase
        .storage
        .from('case_documents')
        .upload(outputPath, renderedBuffer, {
            contentType: 'application/vnd.openxmlformats-officedocument.wordprocessingml.document',
            upsert: true
        });

    if (uploadError) throw uploadError;

    return outputPath;
}
```
