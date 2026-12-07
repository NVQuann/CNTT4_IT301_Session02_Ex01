# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

Điều kiện i < len(orders) - 1 = i < 3 nên i chỉ nhận 0, 1, 2. Đơn ở vị trí 3 DH1004, đơn cuối không bao giờ được xét

## 2. Bảng chạy tay lần tra DH0903

Danh sách tuần trước có 3 đơn, điều kiện lặp là `i < 2`

| Lượt | i   | checked | Đơn đang xét     | Ghi chú                                       |
| ---- | --- | ------- | ---------------- | --------------------------------------------- |
| 1    | 0   | 1       | DH0901 (Đã giao) | Không khớp, `i += 1` nên `i` thành 1          |
| 2    | 1   | 1       | DH0902 (Đã hủy)  | `continue`, bỏ qua `checked += 1` và `i += 1` |
| 3    | 1   | 1       | DH0902 (Đã hủy)  | `i` vẫn bằng 1, lặp lại như lượt 2            |

Vì sao vòng lặp không dừng: từ lượt 2 `continue` nhảy về đầu vòng lặp trước khi chạy `i += 1`, nên `i` luôn bằng 1 và điều kiện `1 < 2` luôn đúng

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

Lệnh `continue` trong nhánh đơn đã hủy làm bỏ qua `i += 1`. Viết lại: bỏ `continue`, đưa điều kiện đơn hủy vào `if`, đặt `i += 1` ở cuối thân vòng lặp

```python
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không

Không, vì `continue` chạy trước `checked += 1`, sửa bằng cách đặt `checked += 1` ngay đầu thân vòng lặp

## 5. Tra mã DH0902 phải trả về gì

Phải trả về `(None, 3)`, đơn đã hủy coi như không có nên không được trả về vị trí 1; cả 3 đơn đều đã được đọc nên số đơn đã xét là 3

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

- Tốt nhất: 1 đơn, khi mã cần tìm nằm ở vị trí đầu tiên và không bị hủy
- Xấu nhất: n đơn, khi mã ở đơn cuối, không có trong danh sách, hoặc khớp nhưng đơn đã hủy

## 7. Ba bộ dữ liệu thử

| Bộ             | Dữ liệu                       | Kết quả mong đợi | Kết quả sau khi sửa |
| -------------- | ----------------------------- | ---------------- | ------------------- |
| Mã có          | `find_order(today, "DH1004")` | `(3, 4)`         | `(3, 4)`            |
| Mã không có    | `find_order(today, "DH9999")` | `(None, 4)`      | `(None, 4)`         |
| Danh sách rỗng | `find_order([], "DH1001")`    | `(None, 0)`      | `(None, 0)`         |
