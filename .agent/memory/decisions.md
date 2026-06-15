# 💾 Architectural Decisions (ADR) - NotaryOS

Tài liệu này lưu trữ các quyết định kỹ thuật và kiến trúc cốt lõi đã được thống nhất cho dự án NotaryOS.

---

## 🏛️ ADR-0001: Sử dụng Gemini 1.5 API (google-genai) làm giải pháp OCR chính

- **Trạng thái**: Đã phê duyệt (Approved)
- **Bối cảnh**: Cần trích xuất dữ liệu có cấu trúc từ CCCD và Sổ Đỏ Việt Nam với độ chính xác cao mà không cần viết các bộ parser phức tạp (regex).
- **Quyết định**: Sử dụng Gemini 1.5 Flash API kết hợp với tính năng `responseSchema` (Structured Outputs) để bóc tách thông tin thẳng ra định dạng JSON sạch.
- **Hệ quả**: Giảm thiểu 90% lỗi trích xuất dữ liệu, tối ưu hóa tốc độ phản hồi dưới 3 giây. Sử dụng SDK mới `@google/genai` thay cho các gói cũ.

---

## 🏛️ ADR-0002: Sử dụng Pizzip & Docxtemplater để sinh file Word hợp đồng

- **Trạng thái**: Đã phê duyệt (Approved)
- **Bối cảnh**: Hệ thống cần tự động đổ thông tin khách hàng và tài sản vào các biểu mẫu hợp đồng công chứng phức tạp của văn phòng (.docx).
- **Quyết định**: Sử dụng thư viện `pizzip` kết hợp `docxtemplater` để thay thế các thẻ tags động dạng `{ten_chong_ban}` trực tiếp trên file Word gốc.
- **Hệ quả**: Giữ nguyên được định dạng, font chữ và căn lề phức tạp của các biểu mẫu pháp lý gốc, tránh hiện tượng vỡ layout khi xuất file.

---

## 🏛️ ADR-0003: Khóa cứng Checklist An toàn Pháp lý (Hard Locks)

- **Trạng thái**: Đã phê duyệt (Approved)
- **Bối cảnh**: Tránh rủi ro Thư ký nghiệp vụ bỏ sót bước đối chiếu hoặc quên không tra cứu ngăn chặn tài sản trên hệ thống tư pháp UCHI.
- **Quyết định**: Thiết lập cơ chế kiểm soát cứng (Hard lock) tại giao diện Thư ký. Khóa tất cả các nút bấm tiếp theo (Sinh hợp đồng, tính phí) cho đến khi 3 checkbox checklist được tích chọn và file ảnh kết quả check UCHI được tải lên thành công.
- **Hệ quả**: Đảm bảo 100% hồ sơ công chứng được kiểm duyệt pháp lý an toàn tuyệt đối.

---

## 🏛️ ADR-0004: Chụp Webcam xác thực khách hàng làm bằng chứng ký

- **Trạng thái**: Đã phê duyệt (Approved)
- **Bối cảnh**: CCV cần bằng chứng pháp lý chứng minh các bên giao dịch trực tiếp ký và lăn tay tại bàn làm việc của văn phòng công chứng.
- **Quyết định**: Tích hợp camera tại quầy qua thư viện `react-webcam`. Khi CCV duyệt hồ sơ, hệ thống bắt buộc chụp ảnh và upload lên lưu trữ trước khi chuyển trạng thái sang `HOAN_THANH`.
- **Hệ quả**: Có bằng chứng không thể chối bỏ trong trường hợp có tranh chấp kiện tụng sau này.
