# 💾 Resolved Bugs Log - NotaryOS

Tài liệu này dùng để ghi nhận các lỗi đã tìm thấy và cách khắc phục tương ứng để tránh lặp lại lỗi cũ.

---

## 🛠️ BUG-0001: Lỗi Null Reference khi tính phí công chứng trên giá trị rỗng

- **Triệu chứng**: Giao diện bị crash khi người dùng nhập chuỗi trống hoặc chữ cái vào ô "Giá trị hợp đồng".
- **Nguyên nhân**: Hàm tính toán chưa thực hiện sanitize và parse giá trị đầu vào về dạng số (`number`).
- **Khắc phục**: 
  - Đảm bảo thực hiện chuyển đổi giá trị trước khi so sánh: `const parsedValue = Number(value.toString().replace(/[^0-9]/g, '')) || 0;`.
  - Bổ sung validate kiểm tra giá trị đầu vào lớn hơn 0.
