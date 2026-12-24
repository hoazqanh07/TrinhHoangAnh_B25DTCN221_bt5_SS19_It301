# Phân tích lỗi: thứ tự gọi khách lên xe

## 1. Chạy tay mã hiện tại

| Vòng | app còn lại | counter còn lại | Cặp so sánh | result |
|---|---|---|---|---|
| 1 | `[("07:05","V512"), ("07:20","V430"), ("08:00","V601")]` | `[("07:05","V108"), ("07:40","V220"), ("09:10","V305")]` | `("07:05","V512") <= ("07:05","V108")` → `False` | `["V108"]` |
| 2 | `[("07:05","V512"), ("07:20","V430"), ("08:00","V601")]` | `[("07:40","V220"), ("09:10","V305")]` | `("07:05","V512") <= ("07:40","V220")` → `True` | `["V108", "V512"]` |
| 3 | `[("07:20","V430"), ("08:00","V601")]` | `[("07:40","V220"), ("09:10","V305")]` | `("07:20","V430") <= ("07:40","V220")` → `True` | `["V108", "V512", "V430"]` |
| 4 | `[("08:00","V601")]` | `[("07:40","V220"), ("09:10","V305")]` | `("08:00","V601") <= ("07:40","V220")` → `False` | `["V108", "V512", "V430", "V220"]` |
| 5 | `[("08:00","V601")]` | `[("09:10","V305")]` | `("08:00","V601") <= ("09:10","V305")` → `True` | `["V108", "V512", "V430", "V220", "V601"]` |

Sau vòng `while`, `app` rỗng `[]`, `counter` còn `[("09:10", "V305")]`:
- Vòng `for` thứ nhất: `for time, code in app:` duyệt `app` (đã rỗng) → không thêm gì.
- Vòng `for` thứ hai: `for time, code in app:` vẫn duyệt `app` (đã rỗng) → không thêm gì, bỏ sót `("09:10", "V305")`.

## 2. Lỗi cùng giờ đặt

- Điều kiện `app[0] <= counter[0]` so cả tuple `(giờ đặt, mã vé)`.
- Khi giờ đặt bằng nhau (`"07:05" == "07:05"`), Python so tiếp mã vé: `"V512" <= "V108"` là `False`, nên nhánh `else` chạy và lấy `V108` (quầy) trước `V512` (ứng dụng).
- Cách sửa: chỉ so giờ đặt bằng `app[i][0] <= counter[j][0]`.

## 3. Lỗi bỏ sót khách

- Dòng `for time, code in app:` thứ hai bị lặp (nhầm từ `counter` thành `app`), nên phần còn lại của `counter` không được nối vào `result`, khiến `V305` bị bỏ lại.
- Lỗi này không lộ ra khi `counter` hết vé trước `app`, vì lúc đó phần dư nằm ở `app` và vòng `for` đầu tiên đã thêm hết.

## 4. Lỗi sửa list vào và cách dùng chỉ số

- Mã cũ gọi `app.pop(0)` và `counter.pop(0)` làm rút trực tiếp phần tử khỏi hai list gốc. Sau 5 vòng lặp, `app` bị rút hết còn `0`, `counter` bị rút 2 lần còn `1` (chính là `("09:10", "V305")` chưa kịp xét).
- Viết lại vòng lặp bằng hai chỉ số `i`, `j` (không sửa list vào):

```python
i = 0
j = 0
while i < len(app) and j < len(counter):
    if app[i][0] <= counter[j][0]:
        result.append(app[i][1])
        i += 1
    else:
        result.append(counter[j][1])
        j += 1
while i < len(app):
    result.append(app[i][1])
    i += 1
while j < len(counter):
    result.append(counter[j][1])
    j += 1
```

- `pop(0)` chậm vì mỗi lần xóa đầu list dài `n`, Python phải dịch chuyển `n - 1` phần tử còn lại sang trái, tốn $O(n)$ bước.

## 5. Lỗi ứng với bước nào

- **Lỗi 1 (`app[0] <= counter[0]` so cả mã vé):** bước **B2** (so sánh sai tiêu chí).
- **Lỗi 2 (`pop(0)` làm mất dữ liệu gốc và tốn $O(n)$):** bước **B1** (thiếu chỉ số `i`, `j`) và bước **B3/B4** (rút phần tử thay vì tăng `i += 1`, `j += 1`).
- **Lỗi 3 (lặp `for time, code in app:` hai lần):** bước **B5** (quên nối phần còn lại của `counter`).

## 6. Số phép so sánh và độ phức tạp

- Trên kịch bản mẫu, hàm thực hiện **5 phép so sánh** giờ đặt:
  1. `"07:05" <= "07:05"` → lấy `V512`
  2. `"07:20" <= "07:05"` → lấy `V108`
  3. `"07:20" <= "07:40"` → lấy `V430`
  4. `"08:00" <= "07:40"` → lấy `V220`
  5. `"08:00" <= "09:10"` → lấy `V601` (dừng `while`, nối `V305`)
- Độ phức tạp thời gian: $O(n + m)$, với $n = \text{len}(\text{app})$ và $m = \text{len}(\text{counter})$.

## 7. Nếu đổi quy định cùng giờ

Chỉ cần sửa đúng 1 ký tự: đổi `<=` thành `<` (`app[i][0] < counter[j][0]`).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Một nguồn rỗng: `app=[]`, `counter=[("08:00","V01"),("08:15","V02")]` | `["V01", "V02"]`, `len(app)=0`, `len(counter)=2` | `["V01", "V02"]`, `len(app)=0`, `len(counter)=2` |
| Cùng giờ ở đầu hai list: `app=[("07:00","V900")]`, `counter=[("07:00","V100")]` | `["V900", "V100"]`, `len(app)=1`, `len(counter)=1` | `["V900", "V100"]`, `len(app)=1`, `len(counter)=1` |
| Quầy còn nhiều vé khi ứng dụng hết: `app=[("07:00","V1")]`, `counter=[("07:30","V2"),("08:00","V3"),("08:30","V4")]` | `["V1", "V2", "V3", "V4"]`, `len(app)=1`, `len(counter)=3` | `["V1", "V2", "V3", "V4"]`, `len(app)=1`, `len(counter)=3` |
| Ứng dụng còn nhiều vé khi quầy hết: `app=[("07:30","V2"),("08:00","V3"),("08:30","V4")]`, `counter=[("07:00","V1")]` | `["V1", "V2", "V3", "V4"]`, `len(app)=3`, `len(counter)=1` | `["V1", "V2", "V3", "V4"]`, `len(app)=3`, `len(counter)=1` |
