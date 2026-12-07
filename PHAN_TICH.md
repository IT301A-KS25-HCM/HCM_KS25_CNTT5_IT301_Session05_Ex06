# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Trước khi chèn: `_size = 3`, `_capacity = 4`, `_data = [Đón khách, Bến Thành, Sân bay, None]`.
Gọi `insert(1, "Chợ Lớn")` nên vòng lặp là `range(1, 3)`, tức j = 1 rồi j = 2.

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| j = 1 | `_data[2] = _data[1]` | [Đón khách, Bến Thành, **Bến Thành**, None] |
| j = 2 | `_data[3] = _data[2]` | [Đón khách, Bến Thành, Bến Thành, **Bến Thành**] |
| Sau vòng lặp | `_data[1] = "Chợ Lớn"` | [Đón khách, **Chợ Lớn**, Bến Thành, Bến Thành] |

Vòng làm mất "Sân bay": **vòng đầu tiên (j = 1)**. Lệnh `_data[2] = _data[1]` ghi "Bến Thành" đè lên ô 2 khi "Sân bay" chưa được dịch sang ô 3. Đến vòng j = 2, ô 2 đã là "Bến Thành" nên chỉ chép thêm một bản "Bến Thành" nữa.

`moves` vẫn bằng 2, đúng số lần dịch. Vì vậy chỉ kiểm tra `moves` thì không phát hiện được lỗi, phải kiểm tra cả nội dung `stops()`.

## 2. Vòng dịch đúng chiều; chạy tay lại

```python
for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1
```

j đi từ `_size` xuống `index + 1`. Ô `_size` đang trống nên lần ghi đầu không làm mất gì; từ đó về sau, ô sắp bị ghi luôn là ô đã được chép sang phải.

Chạy lại `insert(1, "Chợ Lớn")` với `_size = 3`, j = 3 rồi j = 2:

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| j = 3 | `_data[3] = _data[2]` | [Đón khách, Bến Thành, Sân bay, **Sân bay**] |
| j = 2 | `_data[2] = _data[1]` | [Đón khách, Bến Thành, **Bến Thành**, Sân bay] |
| Sau vòng lặp | `_data[1] = "Chợ Lớn"` | [Đón khách, **Chợ Lớn**, Bến Thành, Sân bay] |

Số lần dịch: **2**, đúng công thức n − i = 3 − 1 = 2. Không mất điểm nào.

## 3. Vì sao lần chèn thứ hai báo IndexError

Lúc gọi `insert(-1, "Quận 3")`: **`_capacity = 4`, `_size = 4`**, vùng lưu trữ đã đầy, chỉ có các ô 0 đến 3.

`insert` không kiểm tra đầy và không gọi `_resize` như `append`. Ở vòng cuối j = 3, lệnh `_data[j + 1] = _data[j]` ghi vào `_data[4]`, là ô không tồn tại, nên báo `IndexError: list assignment index out of range`.

Lỗi này không phải do chỉ số âm: chèn vào chỉ số 0 khi đang đầy cũng báo `IndexError`.

Cách sửa: mở rộng trước khi dịch.

```python
if self._size == self._capacity:
    self._resize(2 * self._capacity)
```

## 4. Chỉ số âm

**`index = -1`, mã hiện tại:** không đổi chỉ số âm thành chỉ số thật, chỉ chặn `index > _size`. Vòng lặp thành `range(-1, _size)`, bắt đầu từ j = -1. Lệnh đầu tiên là `_data[0] = _data[-1]`; Python hiểu `_data[-1]` là ô cuối của **vùng lưu trữ**, nên điểm đầu bị ghi đè.

- Khi đầy (kịch bản của đề, `_size = 4`): "Đón khách" bị đè trước, cả 4 ô thành "Bến Thành", rồi mới báo `IndexError`.
- Khi còn chỗ (`_size = 3`, `_capacity = 4`): không báo lỗi nhưng kết quả là `[None, None, None, "Quận 3"]`, mất toàn bộ lộ trình.

**`index = -1`, theo đặc tả:** phải thành `_size + index = _size − 1`. Với `_size = 4` là chỉ số **3**, tức chèn ngay trước điểm cuối.

**`index = -99`:** mã hiện tại đọc `_data[-99]` ngay ở vòng đầu nên báo `IndexError: list index out of range`. Theo đặc tả, -99 nhỏ hơn -len nên phải thành chỉ số **0** (chèn đầu).

Cách sửa:

```python
if index < 0:
    index = max(0, index + self._size)
elif index > self._size:
    index = self._size
```

## 5. Số tham chiếu phải dịch; Big-O

Lộ trình 6 điểm (n = 6), số tham chiếu dịch = n − i:

| Chèn vào | Số tham chiếu dịch |
|---|---|
| 0 | 6 − 0 = 6 |
| 2 | 6 − 2 = 4 |
| len | 6 − 6 = 0 |

- **Xấu nhất: O(n)**, khi chèn vào đầu, phải dịch cả n tham chiếu. Nếu đúng lúc đầy thì thêm n lần chép của `_resize`, tổng 2n, vẫn là O(n).
- **Tốt nhất: O(1)**, khi chèn vào cuối và còn chỗ, không dịch tham chiếu nào. Nếu chèn cuối đúng lúc đầy thì riêng lần đó tốn O(n) để mở rộng, nhưng do mở rộng gấp đôi nên chi phí khấu hao của chèn cuối vẫn là O(1).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng: `[]`, `insert(0, "A")` | `["A"]`, len = 1, dịch 0 | Đạt |
| Chèn khi đầy: `["A", "B"]` (`_size = _capacity = 2`), `insert(0, "X")` | `["X", "A", "B"]`, `_capacity = 4`, dịch 2 | Đạt |
| Chỉ số âm: `["A", "B", "C"]`, `insert(-1, "X")` | `["A", "B", "X", "C"]`, dịch 1 | Đạt |
| Chỉ số âm nhỏ hơn -len: `["A", "B", "C"]`, `insert(-99, "Y")` | `["Y", "A", "B", "C"]`, dịch 3 | Đạt |
| Chỉ số vượt: `["A", "B", "C"]`, `insert(99, "Z")` | `["A", "B", "C", "Z"]`, dịch 0 | Đạt |

Sau khi sửa, `python lo_trinh.py` in đúng 4 dòng kết quả của đề và `pytest -q` báo 4 passed.
