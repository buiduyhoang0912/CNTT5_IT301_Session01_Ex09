# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | Chuỗi thời điểm "HH:MM" (str) | Số nguyên giờ từ 0 đến 23 | Thừa khoảng trắng vẫn trả về giờ; sai định dạng hoặc ngoài khoảng trả về None |
| `count_by_hour(times)` | Danh sách các chuỗi thời điểm (list) | (list 24 số nguyên, số dòng lỗi) | Thừa khoảng trắng vẫn đếm vào giờ; dòng lỗi tăng biến lỗi thêm 1; rỗng trả về ([0]*24, 0) |
| `peak_hour_message(times)` | Danh sách các chuỗi thời điểm (list) | "Giờ cao điểm: HH:00 - HH:59 (X đơn). Bỏ qua Y dòng lỗi." | Bằng nhau chọn giờ sớm hơn; giờ 1 chữ số thêm 0 phía trước; không có đơn hợp lệ trả về "Chưa có đơn hàng hợp lệ. Bỏ qua Y dòng lỗi." |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử
Một ngày chỉ có cố định 24 giờ (0 đến 23) và ta chỉ cần biết số lượng đơn theo từng giờ chứ không cần lưu từng đơn, nên dùng 24 ô đếm là đủ.

| Giờ | Số đơn |
|---|---|
| 9 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

## 3. Các bước kiểm tra trong parse_hour
Bước 1: Xóa khoảng trắng hai đầu bằng strip().
Bước 2: Kiểm tra độ dài phải đúng 5 ký tự và ký tự ở vị trí 2 phải là dấu :.
Bước 3: Kiểm tra 2 ký tự giờ và 2 ký tự phút đều là chữ số.
Bước 4: Chuyển 2 phần sang số nguyên int.
Bước 5: Kiểm tra giờ từ 0 đến 23 và phút từ 0 đến 59, đúng thì trả về giờ, sai thì trả về None.

Phải kiểm tra độ dài và dấu : trước khi gọi int() để tránh lỗi ValueError làm dừng chương trình khi gặp chuỗi sai như "ab:cd", "12-30", hoặc nhận nhầm dấu + như "+9:05".

## 4. Mã giả của peak_hour_message
Gọi counts, invalid_count = count_by_hour(times)
Đặt best_hour = 0, max_orders = 0
Cho hour chạy từ 0 đến 23:
  Nếu counts[hour] > max_orders thì gán max_orders = counts[hour] và best_hour = hour
Nếu max_orders == 0 thì trả về "Chưa có đơn hàng hợp lệ. Bỏ qua <invalid_count> dòng lỗi."
Ngược lại trả về "Giờ cao điểm: <best_hour 2 chữ số>:00 - <best_hour 2 chữ số>:59 (<max_orders> đơn). Bỏ qua <invalid_count> dòng lỗi."

Để đảm bảo chọn khung giờ sớm hơn khi bằng nhau, vòng lặp duyệt từ 0 đến 23 và dùng điều kiện lớn hơn hẳn (>), nên các giờ sau có số đơn bằng nhau sẽ không ghi đè best_hour.

## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(1) | O(1) |
| `count_by_hour` | O(n) | O(1) |
| `peak_hour_message` | O(n) | O(1) |

So với cách lưu tất cả các giờ rồi sắp xếp:
Cách lưu hết rồi sắp xếp tốn O(n log n) thời gian và O(n) bộ nhớ, dễ tốn RAM khi có hàng trăm nghìn đơn. Cách 24 ô đếm chỉ duyệt 1 lần nên nhanh hơn với O(n) thời gian và chỉ tốn O(1) bộ nhớ.

## 6. Thêm khung giờ vắng nhất
Chỉ cần duyệt lại mảng 24 ô đếm từ 0 đến 23, tìm giờ có counts[hour] > 0 nhỏ nhất (dùng dấu < để ưu tiên giờ sớm hơn nếu bằng nhau) rồi ghép thêm vào câu thông báo.
Độ phức tạp không đổi (vẫn là O(n) thời gian và O(1) bộ nhớ phụ) vì duyệt thêm 24 ô chỉ tốn O(1).
