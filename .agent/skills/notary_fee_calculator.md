# 💡 Skill: Hàm Tính Phí Công Chứng Lũy Tiến (Thông Tư 257)

## 1. Giới thiệu
Biểu phí công chứng đối với các giao dịch tài sản được quy định lũy tiến theo giá trị tài sản. Hệ thống phải so sánh và lấy mức giá trị lớn nhất giữa:
1. Giá trị giao dịch thỏa thuận trên Hợp đồng (`contract_value`).
2. Giá trị đất/nhà quy định theo khung giá nhà nước (`land_value`).

---

## 2. Mã Nguồn Hàm Tính Phí (TypeScript)

```typescript
/**
 * Tính toán phí công chứng lũy tiến theo quy định tại Thông tư 257/2016/TT-BTC
 * @param value Giá trị tính phí (Max của Giá hợp đồng và Giá nhà nước)
 * @returns Phí công chứng phải nộp (đơn vị: VNĐ)
 */
export function calculateNotaryFee(value: number): number {
    if (value <= 100000000) { // Dưới hoặc bằng 100 triệu
        return Math.max(50000, value * 0.0005); // Tối thiểu 50.000đ hoặc 0.05%
    } 
    
    if (value <= 1000000000) { // Từ trên 100 triệu đến 1 tỷ
        // 100.000đ + 0.06% của phần vượt 100 triệu
        return 100000 + (value - 100000000) * 0.0006;
    } 
    
    if (value <= 3000000000) { // Từ trên 1 tỷ đến 3 tỷ
        // 1.000.000đ + 0.06% của phần vượt 1 tỷ
        return 1000000 + (value - 1000000000) * 0.0006;
    } 
    
    if (value <= 5000000000) { // Từ trên 3 tỷ đến 5 tỷ
        // 2.200.000đ + 0.05% của phần vượt 3 tỷ
        return 2200000 + (value - 3000000000) * 0.0005;
    } 
    
    if (value <= 10000000000) { // Từ trên 5 tỷ đến 10 tỷ
        // 3.200.000đ + 0.04% của phần vượt 5 tỷ
        return 3200000 + (value - 5000000000) * 0.0004;
    } 
    
    if (value <= 100000000000) { // Từ trên 10 tỷ đến 100 tỷ
        // 5.200.000đ + 0.03% của phần vượt 10 tỷ
        return 5200000 + (value - 10000000000) * 0.0003;
    } 
    
    // Trên 100 tỷ: 32.200.000đ + 0.02% của phần vượt 100 tỷ
    // Khống chế mức trần tối đa là 70.000.000đ một hồ sơ
    const rawFee = 32200000 + (value - 100000000000) * 0.0002;
    return Math.min(70000000, rawFee);
}
```

---

## 3. Ví Dụ Nghiệp Vụ Thực Tế

### Case 1: Chuyển nhượng quyền sử dụng đất trị giá 2.500.000.000đ
- `land_value` (Giá nhà nước): `1.500.000.000` VNĐ.
- `contract_value` (Giá hợp đồng): `2.500.000.000` VNĐ.
- Giá trị tính phí: `Max(1.5 tỷ, 2.5 tỷ) = 2.500.000.000` VNĐ.
- Phân tích lũy tiến:
  - Nằm trong khung 1 tỷ đến 3 tỷ.
  - Phí = `1.000.000đ + (2.500.000.000 - 1.000.000.000) * 0.0006 = 1.000.000 + 900.000 = 1.900.000` VNĐ.
- Kết quả: Phí công chứng phải thu là **`1.900.000` VNĐ**.
