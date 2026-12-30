# Phân tích lỗi: gộp lịch nhiều bến

## 1. Chạy tay mã hiện tại với ba bến


| k | Hai list đem trộn                                                                                         | result sau vòng                              |
| - | ----------------------------------------------------------------------------------------------------------- | --------------------------------------------- |
| 1 | result cũ (đang trỏ tới schedules[0]): ["05:30", "09:15", "22:00"] và schedules[1]: ["06:00", "13:00"] | ["05:30", "06:00", "09:15", "13:00", "22:00"] |

## 2. Các giá trị k theo số bến


| Số bến | range(1, len(schedules) - 1) | Các giá trị k   |
| -------- | ---------------------------- | ------------------ |
| 1        | range(1, 0)                  | không có (rỗng) |
| 2        | range(1, 1)                  | không có (rỗng) |
| 3        | range(1, 2)                  | 1                  |
| 4        | range(1, 3)                  | 1, 2               |

## 3. Lỗi làm đổi lịch gốc

Khi chỉ có một bến, len(schedules) = 1 nên range(1, 0) rỗng; vòng lặp không chạy lần nào và hàm trả về đúng result = schedules[0]; đây là cùng một list với only, không phải bản sao; vì vậy board và only cùng trỏ tới một list nên lệnh board.append("21:00") làm only cũng có thêm "21:00"

Khi có từ ba bến trở lên, vòng lặp chạy ít nhất một lần nên result được gán lại bằng list mới do merge trả về, không còn chia sẻ với list gốc; vì thế kịch bản ba bến không bị đổi lịch gốc

Lưu ý: với đúng hai bến, mã cũ vẫn có range(1, 1) rỗng nên cũng trả về schedules[0] và vẫn bị lỗi alias; câu "không bị khi có từ hai bến trở lên" chỉ đúng từ ba bến trở lên với mã cũ

## 4. Lỗi ngày nghỉ lễ và giá trị khởi đầu đúng

Dòng gây IndexError là:

result = schedules[0]
Khi schedules = [], chỉ số 0 không tồn tại nên phát sinh IndexError: list index out of range

Chọn result = [] và trộn lần lượt với mọi bến:

def merge_all(schedules):
    result = []
    for k in range(len(schedules)):
        result = merge(result, schedules[k])
    return result
Cách này xử lý cả ba lỗi:

- schedules rỗng: vòng lặp không chạy, trả về [], không truy cập schedules[0]
- Vòng lặp đi hết range(len(schedules)) nên bến cuối luôn được trộn
- result bắt đầu bằng list mới và mọi lần gán sau đều là list mới do merge trả về, nên không bao giờ chia sẻ list với bến nào; thêm chuyến vào kết quả không làm đổi lịch gốc

## 5. Các lần gọi merge sau khi sửa


| Lần | left                                          | right                       | Kết quả                                                                | Số phép so sánh |
| ---- | --------------------------------------------- | --------------------------- | ------------------------------------------------------------------------ | ------------------ |
| 1    | []                                            | ["05:30", "09:15", "22:00"] | ["05:30", "09:15", "22:00"]                                              | 0                  |
| 2    | ["05:30", "09:15", "22:00"]                   | ["06:00", "13:00"]          | ["05:30", "06:00", "09:15", "13:00", "22:00"]                            | 4                  |
| 3    | ["05:30", "06:00", "09:15", "13:00", "22:00"] | ["07:00", "10:30", "23:00"] | ["05:30", "06:00", "07:00", "09:15", "10:30", "13:00", "22:00", "23:00"] | 7                  |

Tổng số phép so sánh: 0 + 4 + 7 = 11

## 6. Số phép so sánh của trộn lần lượt

Giả sử mỗi bến có m chuyến và có k bến; ở lần trộn thứ i (i >= 2), result đang dài (i - 1)m, trộn với bến dài m; số phép so sánh nhiều nhất của một lần trộn hai list dài a và b là a + b - 1, nên lần thứ i tốn nhiều nhất:

(i - 1)m + m - 1 = i*m - 1
Lần thứ nhất trộn [] với bến đầu tốn 0 phép so sánh; tổng nhiều nhất:

sum(i = 2..k) (i*m - 1) = m * (k(k + 1)/2 - 1) - (k - 1)
- k = 3, m = 50: 50 * (6 - 1) - 2 = 250 - 2 = 248 phép so sánh
- k = 30, m = 50: 50 * (465 - 1) - 29 = 23200 - 29 = 23171 phép so sánh

Cách trộn lần lượt có độ phức tạp O(k^2 * m) = O(nk) với n = k*m là tổng số chuyến

## 7. So với nối rồi Merge sort

Nối mọi list thành một list tốn O(n) (với n = k*m là tổng số chuyến), sau đó Merge sort tốn O(n log n) thời gian và O(n) bộ nhớ phụ; tổng thể là O(n log n)

Trộn lần lượt tốn O(nk) (cụ thể xấp xỉ m*k^2/2), nên nối rồi Merge sort tốt hơn khi số bến k lớn, tức nhiều bến nhưng mỗi bến ít chuyến, vì mỗi vòng trộn lần lượt phải quét lại toàn bộ phần đã gộp; khi k nhỏ (ít bến), trộn lần lượt tốt hơn vì tận dụng được các list đã xếp sẵn, không phải sắp xếp lại từ đầu và ít phép so sánh hơn; đặc biệt với một bến thì không cần sắp xếp gì thêm

## 8. Bộ dữ liệu thử


| Dữ liệu                                        | Kết quả mong đợi | Kết quả sau khi sửa |
| ------------------------------------------------ | -------------------- | ---------------------- |
| [] (không bến)                                 | []                   | []                     |
| [["08:00", "20:00"]] (một bến)                 | ["08:00", "20:00"]   | ["08:00", "20:00"]     |
| [["06:00"], ["05:00"]] (hai bến)                | ["05:00", "06:00"]   | ["05:00", "06:00"]     |
| [["05:00"], [], ["06:00"]] (bến rỗng ở giữa) | ["05:00", "06:00"]   | ["05:00", "06:00"]     |
