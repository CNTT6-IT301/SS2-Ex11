# Phân tích – Bài 11: Giảm giá hàng loạt

## 1. Phân tích Input/Output

| Hàm | Đầu vào | Trường hợp thường | Gian hàng trống `[]` | percent ngoài 1..90 (0, 91, 95, -5) |
|---|---|---|---|---|
| `discounted_price(price, percent)` | `price`: int, `percent`: int | Trả về int: giá sau giảm, làm tròn xuống nghìn, tối thiểu 1000 | Không áp dụng | `ValueError("Phần trăm giảm phải từ 1 đến 90.")` |
| `apply_discount_in_place(prices, percent)` | `prices`: list int, `percent`: int | Sửa ngay trên `prices`, trả về `None` | Không làm gì, trả về `None` | `ValueError` ở phần tử đầu tiên, list chưa bị sửa |
| `discounted_copy(prices, percent)` | `prices`: list int, `percent`: int | Trả về list mới cùng thứ tự, `prices` giữ nguyên | Trả về `[]` | `ValueError`, không trả list nào |
| `total_after_discount(prices, percent)` | `prices`: list int, `percent`: int | Trả về int: tổng giá sau giảm | Trả về `0` | `ValueError` |

Các bẫy còn lại:
- Bẫy 2 (làm tròn xuống): 99.000đ giảm 15% là 84.150đ, trả về 84000.
- Bẫy 3 (giá sàn): 1.500đ giảm 15% là 1.275đ, làm tròn xuống 1000, vẫn hợp lệ. Nếu ra 0 thì nâng lên 1000.
- Bẫy 4: `discounted_copy` tạo list mới bằng `result = []` rồi `append`, không gán `result = prices`, nên `prices` giữ nguyên.
- Bẫy 5: `apply_discount_in_place` trả về `None`, nên không viết `prices = apply_discount_in_place(...)`.

## 2. Thiết kế giải pháp

Công thức giá sau giảm, chỉ dùng số nguyên:

```
new_price = price * (100 - percent) // 100000 * 1000
new_price = max(new_price, 1000)
```

Chia nguyên cho 100 (phần trăm) rồi cho 1000 (nghìn đồng) gộp thành chia nguyên cho 100000, sau đó nhân lại 1000.

Kiểm tra với giảm 15% (hệ số 85):
- 259.000đ: 259000 * 85 = 22.015.000, // 100000 = 220, * 1000 = 220.000
- 99.000đ: 99000 * 85 = 8.415.000, // 100000 = 84, * 1000 = 84.000
- 1.500đ: 1500 * 85 = 127.500, // 100000 = 1, * 1000 = 1.000, max(1000, 1000) = 1.000

## 3. Hình bộ nhớ

`apply_discount_in_place(prices, 15)`: có 1 list.

```
Trước:  prices ──► [259000, 99000, 1490000, 1500]
Sau:    prices ──► [220000, 84000, 1266000, 1000]   (vẫn là list đó, giá trị bị ghi đè)
```

`discounted_copy(prices, 15)`: có 2 list.

```
prices ──► [259000, 99000, 1490000, 1500]    (giữ nguyên)
result ──► [220000, 84000, 1266000, 1000]    (list mới, trả về cho nơi gọi)
```

`total_after_discount(prices, 15)`: có 1 list.

```
prices ──► [259000, 99000, 1490000, 1500]    (giữ nguyên)
total  ──► 1571000                            (một số int, không phải list)
```

## 4. Kiểm tra percent ở đầu discounted_price

- Với gian hàng 200.000 sản phẩm, `discounted_copy` gọi `discounted_price` 200.000 lần nên phép kiểm tra percent chạy 200.000 lần.
- Không đổi Big-O: mỗi lần kiểm tra là O(1), nhân n lần vẫn là O(n).
- Nếu percent sai, `apply_discount_in_place` không để lại list giảm giá một nửa. `percent` là một giá trị chung cho mọi sản phẩm, nên `discounted_price` báo `ValueError` ngay ở phần tử đầu tiên, trước khi ghi bất kỳ giá trị nào vào `prices`.

## 5. Độ phức tạp (n là số sản phẩm)

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `discounted_price` | O(1) | O(1) |
| `apply_discount_in_place` | O(n) | O(1) |
| `discounted_copy` | O(n) | O(n) |
| `total_after_discount` | O(n) | O(1) |

- Với gian hàng 200.000 sản phẩm, chỉ `discounted_copy` tạo thêm 200.000 phần tử.
- Màn hình "Áp dụng" không dùng lại `discounted_copy` rồi gán đè (`prices = discounted_copy(...)`) vì:
  - Vẫn tạo thêm 200.000 phần tử, bộ nhớ phụ O(n), trong khi đề yêu cầu không tạo thêm list nào.
  - Gán `prices = ...` trong hàm chỉ đổi tên `prices` cục bộ sang list mới, list giá của gian hàng ở nơi gọi vẫn là giá cũ nên không được áp dụng.
