# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm                        | Đầu vào (kiểu dữ liệu)                 | Trả về khi hợp lệ                                            | Trả về trong các bẫy                                                                                  |
| -------------------------- | -------------------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| `parse_hour(text)`         | `text`: chuỗi                          | Số nguyên từ 0 đến 23                                        | `None` nếu sai định dạng, thiếu số 0, giờ ngoài 0–23, phút ngoài 0–59 hoặc không phải chuỗi           |
| `count_by_hour(times)`     | `times`: danh sách các chuỗi thời điểm | Tuple gồm list 24 số đếm và số dòng lỗi                      | Dòng lỗi được bỏ qua, tăng bộ đếm lỗi; danh sách rỗng trả về 24 số 0 và 0 lỗi                         |
| `peak_hour_message(times)` | `times`: danh sách các chuỗi thời điểm | Chuỗi thông báo giờ có nhiều đơn nhất, số đơn và số dòng lỗi | Nếu nhiều giờ bằng nhau, chọn giờ sớm hơn; nếu không có đơn hợp lệ, thông báo chưa có đơn hàng hợp lệ |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

Mỗi đơn chỉ cần đóng góp 1 vào ô tương ứng với giờ đặt hàng. Không cần lưu thời điểm của từng đơn vì kết quả chỉ cần biết tổng số đơn trong từng giờ. Số ô luôn cố định là 24, không phụ thuộc số đơn
| Giờ | Số đơn |
|---|---|
| 09 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

## 3. Các bước kiểm tra trong parse_hour

Kiểm tra đầu vào có phải chuỗi không
Dùng strip() để bỏ khoảng trắng ở hai đầu
Kiểm tra chuỗi có đúng 5 ký tự không
Kiểm tra ký tự ở vị trí thứ 3 là dấu :
Kiểm tra 4 ký tự còn lại đều là chữ số
Chuyển phần giờ và phút sang số nguyên
Kiểm tra giờ từ 0 đến 23 và phút từ 0 đến 59
Hợp lệ thì trả về giờ, nếu không thì trả về None

## 4. Mã giả của peak_hour_message

Gọi count_by_hour(times) để lấy 24 ô đếm và số dòng lỗi
Khởi tạo giờ cao điểm chưa có, số đơn cao nhất bằng 0
Duyệt giờ từ 0 đến 23
Nếu số đơn của giờ hiện tại lớn hơn số đơn cao nhất thì cập nhật giờ và số đơn cao nhất
Dùng điều kiện > thay vì >= để giữ giờ xuất hiện trước, tức giờ sớm hơn, khi số đơn bằng nhau
Nếu không tìm được giờ có đơn thì trả về thông báo chưa có đơn hợp lệ
Ngược lại, định dạng giờ thành hai chữ số và trả về thông báo cao điểm kèm số dòng lỗi

## 5. Độ phức tạp

| Hàm                 | Thời gian                                            | Bộ nhớ phụ              |
| ------------------- | ---------------------------------------------------- | ----------------------- |
| `parse_hour`        | O(1) với chuỗi thời điểm có độ dài cố định           | O(1)                    |
| `count_by_hour`     | O(n)                                                 | O(1), chỉ dùng 24 ô đếm |
| `peak_hour_message` | O(n), gồm một lần đếm và tối đa 24 bước tìm cao điểm | O(1)                    |

So với cách lưu tất cả các giờ rồi sắp xếp:

Cách lưu và sắp xếp cần O(n log n) thời gian và O(n) bộ nhớ phụ
Cách 24 ô đếm chỉ cần O(n) thời gian và O(1) bộ nhớ phụ
Cách 24 ô đếm duyệt danh sách một lần, không lưu lại từng đơn và không cần sắp xếp

## 6. Thêm khung giờ vắng nhất

Duyệt 24 ô đếm, chỉ xét các giờ có số đơn lớn hơn 0
Khởi tạo số đơn thấp nhất chưa có, sau đó cập nhật khi gặp số nhỏ hơn
Dùng điều kiện < thay vì <= để nếu bằng nhau thì giữ giờ sớm hơn
Độ phức tạp không thay đổi vì chỉ thêm tối đa 24 bước duyệt, thời gian vẫn O(n) và bộ nhớ phụ vẫn O(1)
