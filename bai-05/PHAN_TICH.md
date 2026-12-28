# Phân tích lỗi: máy gom đơn đứng yên khi tra mã tuyến

## 1. Chạy tay find_route(routes, "TD-11"), giới hạn 5 vòng

| Vòng | lo | hi | mid | routes[mid] | Quyết định | Độ dài đoạn |
|---|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | Q1-07 | `lo = mid = 2` | 6 -> 4 |
| 2 | 2 | 5 | 3 | Q3-02 | `lo = mid = 3` | 4 -> 3 |
| 3 | 3 | 5 | 4 | TD-05 | `lo = mid = 4` | 3 -> 2 |
| 4 | 4 | 5 | 4 | TD-05 | `lo = mid = 4` | 2 -> 2 |
| 5 | 4 | 5 | 4 | TD-05 | `lo = mid = 4` | 2 -> 2 |

Độ dài đoạn ở hai vòng cuối không giảm vì đoạn vẫn được giữ nguyên ở `4..5`.

## 2. Câu hỏi soát lỗi trả lời "không"

Câu hỏi “đoạn có ngắn đi ít nhất một phần tử sau mỗi vòng chưa tìm thấy không?” trả lời là không, bắt đầu từ vòng 4. Dòng gây lỗi là `lo = mid` trong nhánh `routes[mid] < route`. Khi chưa tìm thấy, phần tử `mid` đã xét và phải bị loại khỏi đoạn bằng `lo = mid + 1`.

## 3. Lỗi thứ hai (tra AA-00)

Nếu chỉ sửa dòng tìm được ở câu 2, tra `AA-00` vẫn có thể đứng yên ở nhánh lớn hơn:

| Vòng | lo | hi | mid | routes[mid] | Quyết định |
|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | Q1-07 | `hi = mid = 2`, đoạn chưa chắc thu hẹp |
| 2 | 0 | 2 | 1 | Q1-01 | `hi = mid = 1` |
| 3 | 0 | 1 | 0 | BT-02 | `hi = mid = 0` |
| 4 | 0 | 0 | 0 | BT-02 | `hi = mid = 0` |
| 5 | 0 | 0 | 0 | BT-02 | `hi = mid = 0` |

Dòng lỗi thứ hai là `hi = mid`; phải đổi thành `hi = mid - 1` để loại phần tử đang xét.

Sau khi sửa cả hai dòng, tra `AA-00` dừng sau 3 vòng:

| Vòng | lo | hi | mid | routes[mid] | Quyết định |
|---|---|---|---|---|---|
| 1 | 0 | 5 | 2 | Q1-07 | `hi = 1` |
| 2 | 0 | 1 | 0 | BT-02 | `hi = -1` |
| 3 | 0 | -1 | — | — | trả `None` |

## 4. Vì sao Q1-07, BT-02 và Q1-01 không bị treo

`Q1-07` được tìm thấy ngay ở vòng đầu; `BT-02` và `Q1-01` nằm trong nhánh thu hẹp và cũng được tìm thấy trước khi đi đến trạng thái đứng yên. Vì vậy đợt kiểm thử trước không lộ lỗi khi nó kết thúc ở tuyến tìm thấy, thay vì tiếp tục tra tuyến ở đoạn phía cuối.

## 5. Vì sao hàm sau khi sửa luôn dừng

Khi tìm thấy, hàm trả về vị trí ngay. Khi `routes[mid] < route`, `lo = mid + 1` loại phần tử `mid` và mọi phần tử trước nó. Khi `routes[mid] > route`, `hi = mid - 1` loại phần tử `mid` và mọi phần tử sau nó. Vì mỗi vòng chưa tìm thấy làm độ dài `hi - lo + 1` giảm ít nhất một phần tử, cuối cùng `lo > hi` và hàm trả `None`.

## 6. Số vòng nhiều nhất với 500 tuyến

Tìm kiếm nhị phân cần nhiều nhất `ceil(log2(501)) = 9` vòng so sánh. Thực tế nếu mã được tìm thấy sớm, số vòng ít hơn.

## 7. Độ phức tạp

Thời gian: `O(log n)`. Bộ nhớ phụ: `O(1)`.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]`, tìm `Q1-01` | `None` | `None` |
| `["Q1-01"]`, tìm `AA-00` | `None` | `None` |
| `["Q1-01"]`, tìm `ZZ-99` | `None` | `None` |
| `["Q1-01", "Q1-07"]`, tìm từng tuyến | `0`, `1` | `0`, `1` |
| Danh sách 6 tuyến, tìm `BT-02` (tuyến đầu) | `0` | `0` |
| Danh sách 6 tuyến, tìm `TD-11` (tuyến cuối) | `5` | `5` |
| Danh sách 6 tuyến, tìm `Q2-04` | `None` | `None` |
| Danh sách 6 tuyến, tìm `AA-00` | `None` | `None` |
