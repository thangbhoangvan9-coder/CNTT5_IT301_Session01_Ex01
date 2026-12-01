# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

Với danh sách 4 đơn (`len(orders) = 4`), điều kiện vòng lặp `i < len(orders) - 1` thành `i < 3`.
→ Biến `i` chỉ chạy các giá trị: **0, 1, 2**.
→ **Đơn ở vị trí 3 (đơn cuối cùng, DH1004) không bao giờ được xét**.

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 0 | 1 | DH0901 (Đã giao) | Không trùng, i tăng thành 1 |
| 2 | 1 | 1 | DH0902 (Đã hủy) | Gặp `continue`, **i KHÔNG tăng** |
| 3 | 1 | 1 | DH0902 (Đã hủy) | Gặp `continue`, **i KHÔNG tăng** |
| ... | 1 | 1 | DH0902 (Đã hủy) | Lặp vô hạn |

**Vì sao vòng lặp không dừng:** Khi gặp đơn "Đã hủy" (DH0902), lệnh `continue` ở dòng 11 bỏ qua lệnh `i += 1` ở dòng 15. Do đó `i` giữ nguyên giá trị 1, vòng lặp `while i < 2` (vì `len(week) - 1 = 2`) luôn đúng, chương trình đứng yên mãi.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

**Dòng lệnh gây ra vấn đề:** `continue` ở dòng 11 (khi `orders[i]["status"] == "Đã hủy"`).

**Cách viết lại:** Luôn tăng `i` ở **mọi** lượt lặp, dùng cấu trúc `if-else` thay vì `continue`:

```python
while i < len(orders):
    checked += 1  # Đếm mọi đơn được đọc (kể cả đã hủy)
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1
```

Hoặc tách rõ ràng hơn:
```python
while i < len(orders):
    checked += 1
    if orders[i]["status"] == "Đã hủy":
        i += 1
        continue
    if orders[i]["code"] == code:
        return i, checked
    i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không

**Trong mã hiện tại: KHÔNG.** Biến `checked` chỉ tăng ở dòng 12, nằm **sau** lệnh `continue`. Do đó đơn "Đã hủy" không được đếm vào `checked`.

**Theo yêu cầu:** "Số đơn đã xét: mỗi đơn được đọc tính là 1, kể cả đơn bị bỏ qua." → **Phải đếm cả đơn đã hủy.**

## 5. Tra mã DH0902 phải trả về gì

**Phải trả về:** `(None, 3)`

**Vì sao không được trả về vị trí 1:** Quy tắc nghiệp vụ: "đơn có trạng thái 'Đã hủy' coi như không có". Nghĩa là đơn đã hủy được bỏ qua hoàn toàn, không tồn tại trong kết quả tìm kiếm. Dù nó ở vị trí 1 trong list, nhưng logic nghiệp vụ coi như nó không có → trả về `None` cho vị trí.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

- **Trường hợp tốt nhất (best case):** **1** đơn đã xét. Xảy ra khi đơn cần tìm là **đơn đầu tiên** (vị trí 0) và không phải đơn đã hủy.
- **Trường hợp xấu nhất (worst case):** **n** đơn đã xét (với n là tổng số đơn). Xảy ra khi:
  - Mã không có trong danh sách, HOẶC
  - Mã cần tìm là **đơn cuối cùng** (vị trí n-1) và không phải đơn đã hủy.
  - (Lưu ý: nếu đơn cuối là "Đã hủy" thì worst case vẫn là n vì vẫn phải duyệt hết n đơn để kết luận không tìm thấy)

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `today`, tìm `"DH1002"` (vị trí 1) | `(1, 2)` | `(1, 2)` |
| Mã không có | `today`, tìm `"DH9999"` | `(None, 4)` | `(None, 4)` |
| Danh sách rỗng | `[]`, tìm `"DH1001"` | `(None, 0)` | `(None, 0)` |
