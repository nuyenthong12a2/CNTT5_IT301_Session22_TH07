# Phân tích lỗi: bộ đối chiếu của tính năng ghép hai dịch vụ

## 1. brute với bộ 2

Bộ 2 là `[480]`, voucher 960. Vòng trong của bản cũ chạy `range(i, len(prices))`, nên có lúc `j == i`. Hàm cộng `480 + 480` từ cùng một dịch vụ và trả `(0, 0)`, trong khi đáp án đúng là `None`. Vì vậy `find_hash` trả đúng mà vẫn bị báo sai.

Cách sửa: vòng trong chạy `range(i + 1, len(prices))`.

## 2. Bộ 5: hai cặp đúng

Bộ 5 là `[400, 100, 500, 200]`, voucher 600, có hai cặp đúng là `(0, 3)` và `(1, 2)`. `brute` duyệt theo `i` nên trả `(0, 3)`. `find_hash` duyệt theo `j` nên gặp `(1, 2)` trước. So bằng `==` thì một đáp án đúng bị coi là sai. Cần kiểm tra tính hợp lệ của kết quả thay vì so hai kết quả với nhau.

Bộ 4 cũng gặp lỗi này: với voucher 730 có hai cặp `(1, 5)` (320 + 410) và `(2, 3)` (480 + 250). `brute` trả `(1, 5)`, còn `find_hash` và `adjacent_only` trả `(2, 3)`.

## 3. Ba điều kiện của một cặp hợp lệ

| Điều kiện | Kết quả sai bị loại (ví dụ) |
|---|---|
| Hai vị trí nằm trong list: `0 <= i` và `j < len(prices)` | `(1, 4)` với list 4 phần tử; `(-1, 1)` với `[300, 300]` |
| Hai vị trí khác nhau, đúng thứ tự: `i < j` | `(0, 0)`, `(3, 0)` |
| Tổng đúng bằng voucher: `prices[i] + prices[j] == budget` | `(0, 1)` với `[400, 100, 500, 200]`, 600 (tổng 500) |

Với `(-1, 1)`, Python vẫn đọc được `prices[-1]` và tổng vẫn đúng, nên phải chặn vị trí âm một cách tường minh.

## 4. Trường hợp không có cặp

Khi `result` là `None`, `is_valid` gọi `brute` để xác nhận thật sự không có cặp nào. Nếu có cặp mà hàm trả `None` thì là sai. Ngược lại, khi không có cặp mà hàm trả một cặp bất kỳ, cặp đó sẽ không qua được ba điều kiện ở mục 3.

## 5. adjacent_only sau khi sửa

`adjacent_only` chỉ còn sai ở bộ 6: `[100, 500, 300, 400]`, voucher 500. Cặp đúng là `(0, 3)` (100 + 400), hai vị trí không kề nhau, nên hàm trả `None`. Ở bộ 4 và 5, nó trả cặp kề nhau có tổng đúng nên được chấp nhận.

## 6. Hai bộ dữ liệu bổ sung

| Bộ | Đáp án đúng | Mục đích |
|---|---|---|
| `([300, 500], 600)` | `None` | Bắt lỗi ghép một giá với chính nó (300 + 300) |
| `([250, 100, 350, 250], 500)` | `(0, 3)` | Hai giá trùng nhau đứng xa nhau; `adjacent_only` trả `None` nên bị bắt |

## 7. Chi phí của bộ đối chiếu

Gọi `n` là số giá trong một bộ, `m` là số bộ.

- `brute`: thời gian O(n²), bộ nhớ phụ O(1).
- `is_valid`: O(1) khi `result` là một cặp; O(n²) trong trường hợp xấu nhất khi `result` là `None`.
- `cross_check`: chi phí chạy `func` trên `m` bộ, cộng thêm tối đa O(m · n²) để kiểm tra.

Chi phí này chấp nhận được vì bộ đối chiếu chỉ chạy trên dữ liệu nhỏ.

## 8. Kết quả cross_check sau khi sửa

| Hàm | Các bộ sai |
|---|---|
| `find_hash` | Không có (đạt mọi bộ) |
| `adjacent_only` | 6 |