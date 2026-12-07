# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Trước khi gọi `route.insert(1, "Chợ Lớn")`, sau 3 lần `append`: `_size = 3`, `_capacity = 4`, `_data = ["Đón khách", "Bến Thành", "Sân bay", None]`.

Mã cũ chạy vòng dịch `for j in range(1, 3)` (đi từ trái sang phải):

| Vòng (j) | Lệnh gán | `_data` sau vòng |
|---|---|---|
| `j = 1` | `self._data[2] = self._data[1]` (`"Bến Thành"`) | `["Đón khách", "Bến Thành", "Bến Thành", None]` |
| `j = 2` | `self._data[3] = self._data[2]` (`"Bến Thành"`) | `["Đón khách", "Bến Thành", "Bến Thành", "Bến Thành"]` |

Sau vòng lặp, `self._data[1] = "Chợ Lớn"` và `self._size = 4` -> `["Đón khách", "Chợ Lớn", "Bến Thành", "Bến Thành"]`.

Vòng làm mất `"Sân bay"`: **vòng đầu tiên (`j = 1`)**, vì nó sao chép `_data[1]` đè trực tiếp lên `_data[2]` (nơi đang lưu `"Sân bay"`) trước khi `"Sân bay"` kịp được chuyển sang ô `3`.

## 2. Vòng dịch đúng chiều; chạy tay lại

Phải dịch ngược **từ phải sang trái** (từ phần tử cuối `self._size - 1` lùi về `index`):

```python
for j in range(self._size - 1, index - 1, -1):
    self._data[j + 1] = self._data[j]
    self.moves += 1
```

Chạy tay lại `route.insert(1, "Chợ Lớn")` trên `_data = ["Đón khách", "Bến Thành", "Sân bay", None]` (`_size = 3`):

| Vòng (j) | Lệnh gán | `_data` sau vòng | `moves` |
|---|---|---|---|
| `j = 2` | `self._data[3] = self._data[2]` (`"Sân bay"`) | `["Đón khách", "Bến Thành", "Sân bay", "Sân bay"]` | `1` |
| `j = 1` | `self._data[2] = self._data[1]` (`"Bến Thành"`) | `["Đón khách", "Bến Thành", "Bến Thành", "Sân bay"]` | `2` |

Gán `self._data[1] = "Chợ Lớn"`, tăng `self._size = 4` -> `_data = ["Đón khách", "Chợ Lớn", "Bến Thành", "Sân bay"]`. Số tham chiếu dịch: **`2`**.

## 3. Vì sao lần chèn thứ hai báo IndexError

- Trước lần chèn thứ hai (`route.insert(-1, "Quận 3")`), lộ trình đã có **`_size = 4`** và **`_capacity = 4`** — mảng `_data` đã đầy toàn bộ 4 ô (`0..3`), không còn ô trống nào.
- Mã hiện tại không kiểm tra `if self._size == self._capacity: self._resize(2 * self._capacity)` trước khi dịch. Khi vòng dịch chạy tới `j = 3` và thực hiện `self._data[j + 1] = self._data[j]` tức ghi vào `self._data[4]` (vượt quá chỉ số lớn nhất `3`), Python báo **`IndexError: list assignment index out of range`**.

## 4. Chỉ số âm

- **Mã hiện tại xử lý `index = -1` thế nào:** Mã cũ chỉ kiểm tra `if index > self._size`, hoàn toàn không chuẩn hóa `index < 0`. Khi gọi `insert(-1, ...)`, `range(-1, self._size)` bắt đầu từ `j = -1`: vòng `j = -1` thực hiện `self._data[0] = self._data[-1]` (ghi đè phần tử cuối vào đầu mảng), làm hỏng toàn bộ dữ liệu phía sau, rồi sau đó còn sập vì `IndexError` khi mảng đầy.
- **Theo đặc tả (giống `list.insert`):**
  - Khi `index < 0`, cộng thêm `self._size`. Với lộ trình 4 điểm (`_size = 4`), `index = -1` thành `-1 + 4 = 3` (chèn ngay trước điểm cuối đang ở chỉ số `3`).
  - Với `index = -99` (`< -_size`): `-99 + 4 = -95 < 0`, cần kẹp về **`0`** (chèn vào đầu lộ trình).

## 5. Số tham chiếu phải dịch; Big-O

Với lộ trình đang có `6` điểm (`len = 6`), số tham chiếu dịch bằng `len - index`:

| Chèn vào | Số tham chiếu dịch |
|---|---|
| `0` | `6` |
| `2` | `4` |
| `len` (`6`) | `0` |

**Độ phức tạp thời gian của `insert` (với `n` điểm):**
- **Trường hợp xấu nhất:** **`O(n)`** — khi chèn vào đầu (`index = 0`, phải dịch cả `n` tham chiếu) hoặc khi mảng đầy cần `_resize` (chép `n` tham chiếu sang mảng mới gấp đôi sức chứa).
- **Trường hợp tốt nhất:** **`O(1)`** — khi chèn vào cuối (`index >= n`, không phải dịch tham chiếu nào) và mảng còn chỗ trống (không cần `_resize`). *(Tính theo chi phí khấu hao khi chèn cuối liên tiếp vẫn là `O(1)` amortized.)*

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng `Route()`, gọi `insert(0, "A")` | `["A"]`, `len = 1`, `moves = 0` | `["A"]`, `len = 1`, `moves = 0` |
| Chèn khi đầy: `["A", "B"]` (`_capacity = 2`), `insert(0, "X")`, `insert(0, "Y")` | `["Y", "X", "A", "B"]`, `len = 4` (tự mở rộng sức chứa) | `["Y", "X", "A", "B"]`, `len = 4` |
| Chỉ số âm: `["A", "B", "C"]`, `insert(-1, "X")`, `insert(-99, "Y")` | `["Y", "A", "B", "X", "C"]` | `["Y", "A", "B", "X", "C"]` |
| Chỉ số vượt: `["A", "B", "C"]`, `insert(99, "Z")` | `["A", "B", "C", "Z"]`, `moves = 0` | `["A", "B", "C", "Z"]`, `moves = 0` |
