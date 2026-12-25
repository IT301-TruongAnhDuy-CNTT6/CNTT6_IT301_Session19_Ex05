# Phân tích lỗi: máy gom đơn đứng yên khi tra mã tuyến

## 1. Chạy tay find_route(routes, "TD-11"), giới hạn 5 vòng

Với `routes = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]`, mã hiện tại bắt đầu với `lo = 0`, `hi = 5`. Độ dài đoạn được tính bằng `hi - lo + 1`.

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn |
|---|---:|---:|---:|---|---|---:|
| 1 | 0 | 5 | 2 | Q1-07 | Q1-07 < TD-11 nên `lo = mid = 2` | 4 |
| 2 | 2 | 5 | 3 | Q3-02 | Q3-02 < TD-11 nên `lo = mid = 3` | 3 |
| 3 | 3 | 5 | 4 | TD-05 | TD-05 < TD-11 nên `lo = mid = 4` | 2 |
| 4 | 4 | 5 | 4 | TD-05 | Cập nhật `lo = mid = 4`, nên `lo` không đổi | 2 |
| 5 | 4 | 5 | 4 | TD-05 | Cập nhật `lo = mid = 4`, nên `lo` không đổi | 2 |

Ở vòng 4 và vòng 5, `lo`, `hi`, `mid` không thay đổi. Mã `TD-11` không được tìm thấy vì chương trình cứ xét lại `TD-05`.

## 2. Câu hỏi soát lỗi trả lời "không"

Câu hỏi 3 của Lesson 03: đoạn từ `lo` đến `hi` có ngắn đi ít nhất một phần tử sau mỗi vòng chưa tìm thấy không? Câu trả lời là **không**, bắt đầu từ vòng 4. Khi đoạn còn hai phần tử (`lo = 4`, `hi = 5`), `mid = (4 + 5) // 2 = 4`, tức `mid == lo`. Dòng `lo = mid` giữ nguyên `lo = 4`, khiến độ dài đoạn vẫn là 2. Dòng gây lỗi là `lo = mid` ở nhánh `routes[mid] < route`; phải bỏ luôn phần tử giữa đã xét bằng cách dùng `lo = mid + 1`.

## 3. Lỗi thứ hai (tra AA-00)

Chỉ sửa dòng ở câu 2 thành `lo = mid + 1`, giữ nguyên tạm thời dòng `hi = mid`, rồi chạy `find_route(routes, "AA-00")`:

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn |
|---|---:|---:|---:|---|---|---:|
| 1 | 0 | 5 | 2 | Q1-07 | Q1-07 > AA-00 nên `hi = mid = 2` | 3 |
| 2 | 0 | 2 | 1 | Q1-01 | Q1-01 > AA-00 nên `hi = mid = 1` | 2 |
| 3 | 0 | 1 | 0 | BT-02 | BT-02 > AA-00 nên `hi = mid = 0` | 1 |
| 4 | 0 | 0 | 0 | BT-02 | BT-02 > AA-00 nên `hi = mid = 0` | 1 |
| 5 | 0 | 0 | 0 | BT-02 | BT-02 > AA-00 nên `hi = mid = 0` | 1 |

Hàm **không dừng**. Lỗi thứ hai là dòng `hi = mid` ở nhánh `routes[mid] > route`. Khi đoạn chỉ còn một phần tử, `mid = lo = hi = 0`, nên `hi = mid` không làm đoạn ngắn đi. Phải đổi thành `hi = mid - 1` để loại phần tử giữa đã xét.

## 4. Vì sao Q1-07, BT-02, Q1-01 không bị treo

Ba mã này được tìm thấy trước khi cần tiếp tục thu hẹp đoạn theo nhánh gây lỗi. `Q1-07` nằm ngay tại `mid = 2` ở vòng đầu nên trả về 2. Với `BT-02`, lần lượt xét `Q1-07`, `Q1-01`, rồi gặp đúng `BT-02` và trả về 0. Với `Q1-01`, lần đầu xét `Q1-07`, nhánh `hi = mid` đưa `hi` về 2; lần sau `mid = 1` và tìm thấy nên trả về 1. Vì đã tìm thấy và `return` ngay, các vòng lặp không đi tới tình huống biên làm hai biến đứng yên.

## 5. Vì sao hàm sau khi sửa luôn dừng

Sau khi sửa, nếu `routes[mid] < route` thì cập nhật `lo = mid + 1`, loại ít nhất vị trí `mid` cùng các phần tử trước nó khỏi đoạn tìm kiếm. Nếu `routes[mid] > route` thì cập nhật `hi = mid - 1`, loại ít nhất vị trí `mid` cùng các phần tử sau nó. Do đó, mỗi vòng chưa tìm thấy làm độ dài đoạn `hi - lo + 1` giảm ít nhất 1. Độ dài đoạn là số nguyên không âm khi còn phần tử và không thể giảm mãi; cuối cùng `lo > hi`, điều kiện `while lo <= hi` sai và hàm trả về `None`. Nếu tìm thấy mã, hàm kết thúc sớm bằng `return mid`.

## 6. Số vòng nhiều nhất với 500 tuyến

Với 500 tuyến, số vòng nhiều nhất là **9 vòng**. Mỗi vòng tìm kiếm nhị phân loại bỏ ít nhất khoảng một nửa đoạn còn lại. Có thể tính giới hạn là `ceil(log2(500 + 1)) = 9`; vì vậy sau tối đa 9 lần xét, đoạn tìm kiếm rỗng hoặc đã tìm thấy mã.

## 7. Độ phức tạp

- **Thời gian:** `O(log n)` với `n` là số tuyến, vì mỗi vòng thu hẹp đoạn tìm kiếm còn tối đa khoảng một nửa.
- **Bộ nhớ phụ:** `O(1)`, vì hàm chỉ sử dụng các biến `lo`, `hi`, `mid` và không tạo cấu trúc dữ liệu phụ có kích thước phụ thuộc vào `n`.

## 8. Bộ dữ liệu thử

Các kết quả thật dưới đây được chạy với hàm sau khi đã sửa cả hai dòng cập nhật biên.

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `routes = []`, tìm `Q1-01` | `None` | `None` |
| `routes = ["Q1-01"]`, tìm `AA-00` (nhỏ hơn) | `None` | `None` |
| `routes = ["Q1-01"]`, tìm `ZZ-99` (lớn hơn) | `None` | `None` |
| `routes = ["Q1-01", "Q1-07"]`, lần lượt tìm `Q1-01`, `Q1-07` | `[0, 1]` | `[0, 1]` |
| `routes = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]`, tìm `BT-02` (đầu list) | `0` | `0` |
| Cùng list trên, lần lượt tìm `TD-11` (cuối list), `Q2-04` (không có) | `[5, None]` | `[5, None]` |
