
# PHÂN TÍCH BÀI 6 – LỖI CHÈN ĐIỂM DỪNG GRABCAR

## 1. Phân tích lỗi vòng dịch

Ban đầu:
```python
["Đón khách", "Bến Thành", "Sân bay"]
```

Mảng có capacity = 4, size = 3.

Chèn "Chợ Lớn" vào index 1.

Mã cũ chạy vòng dịch từ đầu đến cuối:

| Lượt | j | Thao tác | _data |
|---|---|---|---|
| 1 | 1 | data[2] = data[1] | Đón khách, Bến Thành, Bến Thành, None |
| 2 | 2 | data[3] = data[2] | Đón khách, Bến Thành, Bến Thành, Bến Thành |

"Sân bay" bị mất ngay ở lượt đầu vì data[2] bị ghi đè.

## 2. Sửa vòng dịch

Phải dịch từ cuối về đầu:

```python
for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1
```

Chạy lại:

| Lượt | j | Thao tác |
|---|---|---|
| 1 | 3 | data[3] = data[2] |
| 2 | 2 | data[2] = data[1] |

Sau khi chèn:
```python
["Đón khách", "Chợ Lớn", "Bến Thành", "Sân bay"]
```

Số lần dịch: 2.

## 3. Nguyên nhân IndexError

Sau lần chèn đầu:
- size = 4
- capacity = 4

Vùng lưu trữ đã đầy.

Lần chèn thứ hai, mã cũ không mở rộng mảng trước khi dịch nên truy cập vượt chỉ số hợp lệ và gây IndexError.

Cách sửa: nếu size == capacity thì gọi _resize(capacity * 2).

## 4. Xử lý chỉ số âm

Mã cũ giữ nguyên index = -1, không chuyển về chỉ số hợp lệ.

Theo đặc tả:
- index = -1: chèn trước điểm cuối, tương đương size - 1.
- index = -99: chèn đầu, tương đương 0.

Công thức:
```python
if index < 0:
    index = max(0, self._size + index)
```

Nếu index lớn hơn size thì chuyển thành size.

## 5. Số tham chiếu phải dịch

Với lộ trình có 6 điểm:

| Vị trí chèn | Số tham chiếu dịch |
|---|---:|
| Index 0 | 6 |
| Index 2 | 4 |
| Index 6 (cuối) | 0 |

Độ phức tạp:
- Tốt nhất: O(1), khi chèn cuối và không cần mở rộng.
- Xấu nhất: O(n), khi chèn đầu hoặc phải mở rộng mảng.

## 6. Bốn bộ dữ liệu kiểm thử

| Trường hợp | Đầu vào | Kết quả mong đợi |
|---|---|---|
| Lộ trình rỗng | [], insert(0, "A") | ["A"] |
| Chèn khi đầy | ["A","B","C","D"], insert(2,"X") | ["A","B","X","C","D"] |
| Chỉ số âm | ["A","B","C"], insert(-1,"X") | ["A","B","X","C"] |
| Chỉ số vượt | ["A","B"], insert(99,"X") | ["A","B","X"] |

## 7. Kết luận

Đã sửa phương thức insert:
- Dịch phần tử từ phải sang trái.
- Mở rộng capacity khi mảng đầy.
- Xử lý đúng chỉ số âm và chỉ số vượt giới hạn.
- Đếm chính xác số tham chiếu được dịch.
- Không sử dụng list.insert hoặc cắt list trên _data.
