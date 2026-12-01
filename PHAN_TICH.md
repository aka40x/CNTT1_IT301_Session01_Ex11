# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về / báo lỗi trong các bẫy |
|---|---|---|---|
| `discounted_price(price, percent)` | `price: int`, `percent: int` | `int`, bội của 1.000, tối thiểu 1.000 | `percent` ngoài 1..90: `ValueError`; làm tròn ra 0: trả 1000 |
| `apply_discount_in_place(prices, percent)` | `prices: list[int]`, `percent: int` | `None`, `prices` bị sửa | `[]`: `None`; `percent` sai và list khác rỗng: `ValueError`, list giữ nguyên |
| `discounted_copy(prices, percent)` | `prices: list[int]`, `percent: int` | `list[int]` mới, đúng thứ tự | `[]`: `[]`; `percent` sai và list khác rỗng: `ValueError`; list gốc không đổi |
| `total_after_discount(prices, percent)` | `prices: list[int]`, `percent: int` | `int` là tổng giá sau giảm | `[]`: `0`; `percent` sai và list khác rỗng: `ValueError` |

Bẫy 5: không viết `prices = apply_discount_in_place(prices, 15)` vì `prices` sẽ thành `None`.

## 2. Công thức làm tròn xuống đến nghìn đồng

`max(price * (100 - percent) // 100000 * 1000, 1000)`

| Giá gốc | Giảm 15% | Sau làm tròn |
|---|---|---|
| 259.000 | 220.150 | 220.000 |
| 99.000 | 84.150 | 84.000 |
| 1.500 | 1.275 | 1.000 |

## 3. Hình các list trong bộ nhớ sau mỗi hàm

`apply_discount_in_place`: 1 list
```
prices ──► [220000, 84000, 1266000, 1000]
```

`discounted_copy` (`preview = ...`): 2 list
```
prices  ──► [259000, 99000, 1490000, 1500]
preview ──► [220000, 84000, 1266000, 1000]
```

`total_after_discount` (`total = ...`): 1 list
```
prices ──► [259000, 99000, 1490000, 1500]
total  ──► 1571000
```

## 4. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `discounted_price` | O(1) | O(1) |
| `apply_discount_in_place` | O(n) | O(1) |
| `discounted_copy` | O(n) | O(n) |
| `total_after_discount` | O(n) | O(1) |

Với 200.000 sản phẩm, chỉ `discounted_copy` tạo thêm list 200.000 phần tử.

Vì sao màn hình "Áp dụng" không dùng discounted_copy rồi gán đè:
`prices[:] = discounted_copy(prices, percent)` vẫn phải tạo một list tạm 200.000 phần tử, tốn bộ nhớ phụ O(n), trái yêu cầu. Còn `prices = discounted_copy(...)` bên trong hàm chỉ đổi biến cục bộ, list của gian hàng không đổi.

## 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không

- Trong `discounted_copy` với 200.000 sản phẩm, phép kiểm tra chạy 200.000 lần.
- Mỗi lần là O(1), nên tổng vẫn là O(n), Big-O không đổi.
- Phần trăm sai không làm list giảm giá một nửa: lần gọi đầu tiên đã báo lỗi trước khi `prices[0]` được gán. `percent` giống nhau ở mọi vòng lặp.