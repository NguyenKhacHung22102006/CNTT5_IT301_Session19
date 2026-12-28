# Phân tích lỗi: cước giao theo khối lượng

## 1. Bảng tra chín kiện

| Khối lượng (g) | bisect_right | bisect_left | Cước mã hiện tại | Cước đúng |
|---|---|---|---|---|
| 350 | 0 | 0 | 22.000 | 22.000 |
| 500 | 1 | 0 | 27.000 | 22.000 |
| 501 | 1 | 1 | 27.000 | 27.000 |
| 1.000 | 2 | 1 | 33.000 | 27.000 |
| 2.000 | 3 | 2 | 45.000 | 33.000 |
| 5.000 | 4 | 3 | 60.000 | 45.000 |
| 7.200 | 4 | 4 | 60.000 | 60.000 |
| 0 | 0 | 0 | 22.000 | Khối lượng không hợp lệ: 0 |
| -50 | 0 | 0 | 22.000 | Khối lượng không hợp lệ: -50 |

## 2. Vì sao kiện 500 g lên mức trên

`bisect_right(LIMITS, 500)` chèn `500` sau phần tử bằng `500` trong `LIMITS`, nên trả vị trí `1`. `FEES[1]` là 27.000 đồng, trong khi ngưỡng 500 g thuộc mức đầu với cước 22.000 đồng.

## 3. Vì sao kiểm thử trước không lộ lỗi

350 g và 501 g nằm trong khoảng không trùng ngưỡng nên cả hai hàm tra đều trỏ đúng mức; 7.200 g lớn hơn ngưỡng cuối cũng không sai. Đợt kiểm thử cũ chủ yếu dùng các giá trị lẻ nên không thử đúng các ngưỡng; hai khối lượng không dương cũng không bị chặn.

## 4. Chọn bisect_left hay bisect_right

Với giá trị bằng ngưỡng thuộc mức thấp hơn/khoảng phía trước, dùng `bisect_left`. Với quy tắc xếp loại "bằng ngưỡng thuộc mức cao hơn", dùng `bisect_right`.

## 5. Chặn khối lượng không dương

Thiếu dòng kiểm tra `weight <= 0` trước tra bảng. Dòng này phải đặt ngay đầu `shipping_fee`, trước `bisect_left`, vì đoạn `LIMITS` không chứa giá trị không dương và không có mức cước hợp lệ cho khối lượng không dương.

## 6. Nếu đổi quy tắc

Nếu "từ 500 g trở lên tính 27.000 đồng", đúng bằng ngưỡng thuộc mức cao hơn, dùng `bisect_right`; kiện 500 g sẽ được `FEES[1] = 27000` đồng.

## 7. Độ phức tạp

Với `k` mức cước, tra bằng `bisect_left` có độ phức tạp thời gian `O(log k)`, nhanh hơn chuỗi `if … elif` có `O(k)` ở trường hợp kiểm tra nhiều nhánh. Bộ nhớ phụ là `O(1)`.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| 1 g | 22.000 | 22.000 |
| 500 g | 22.000 | 22.000 |
| 501 g | 27.000 | 27.000 |
| 1.000 g | 27.000 | 27.000 |
| 1.001 g | 33.000 | 33.000 |
| 2.000 g | 33.000 | 33.000 |
| 2.001 g | 45.000 | 45.000 |
| 5.000 g | 45.000 | 45.000 |
| 5.001 g | 60.000 | 60.000 |
| 7.200 g | 60.000 | 60.000 |
| 0 g | Khối lượng không hợp lệ: 0 | Khối lượng không hợp lệ: 0 |
| -50 g | Khối lượng không hợp lệ: -50 | Khối lượng không hợp lệ: -50 |
