# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem đơn | Không | Danh sách và tổng số đơn | Chưa có đơn nào. |
| Nhận đơn | Mã, số tiền (chuỗi) | Thêm đơn MOI | Mã hoặc số tiền không hợp lệ (chưa cài đặt) |
| Hủy đơn | Mã đơn (chuỗi) | Số đơn đã hủy | Không có đơn đang chờ (chưa cài đặt) |
| Bỏ đơn hủy | Không | Số đơn bỏ, số đơn còn | Danh sách rỗng: bỏ 0 đơn |
| Gộp trùng | Không | Số đơn gộp, số đơn còn | Chỉ gộp mã trùng liền nhau |
| Đảo thứ tự | Không | Đã đảo thứ tự danh sách. | Rỗng hoặc một đơn: giữ nguyên |
| Thoát | 5 | Đã chốt danh sách đơn. Tạm biệt! | Menu sai: báo lựa chọn không hợp lệ |

## 2. Luồng chương trình

Tạo danh sách mẫu, in menu, đọc lựa chọn. Nếu chọn 1 thì xem đơn; chọn 4 thì mở menu dọn; chọn 5 thì thoát. Các lựa chọn khác được xử lý trong vòng lặp. Nhận và hủy đơn chưa hoàn thành.

## 3. Chạy tay compact

Chỉ số bắt đầu từ 0. Chỉ số ghi và số lần gán trong bảng là giá trị sau bước, số lần gán tính lũy kế. Viết tắt mã PC1001 thành 1001, tương tự các mã khác. Mỗi lần đổi chỗ tính hai lần gán vào list.

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| 0 | 1 | 1001, 1002, 1003, 1003, 1004, 1005, 1005, 1005, 1006 | 0 |
| 1 | 1 | 1001, 1002, 1003, 1003, 1004, 1005, 1005, 1005, 1006 | 0 |
| 2 | 2 | 1001, 1003, 1002, 1003, 1004, 1005, 1005, 1005, 1006 | 2 |
| 3 | 3 | 1001, 1003, 1003, 1002, 1004, 1005, 1005, 1005, 1006 | 4 |
| 4 | 3 | 1001, 1003, 1003, 1002, 1004, 1005, 1005, 1005, 1006 | 4 |
| 5 | 4 | 1001, 1003, 1003, 1005, 1004, 1002, 1005, 1005, 1006 | 6 |
| 6 | 5 | 1001, 1003, 1003, 1005, 1005, 1002, 1004, 1005, 1006 | 8 |
| 7 | 6 | 1001, 1003, 1003, 1005, 1005, 1005, 1004, 1002, 1006 | 10 |
| 8 | 7 | 1001, 1003, 1003, 1005, 1005, 1005, 1006, 1002, 1004 | 12 |

Kết quả: 7 đơn MOI, 12 lần gán. Hai đơn HUY nằm cuối, thứ tự các đơn MOI không đổi.

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| remove trong vòng lặp | Có thể phải dịch gần n phần tử mỗi lần xóa; tổng O(n²) | O(n²) |
| Dồn tại chỗ | Mỗi đơn được duyệt một lần, tối đa 2n lần gán | O(n) |

`del orders[k:]` chỉ thực hiện một lần, xóa phần đuôi, không dịch các đơn giữ lại. Chi phí xóa đuôi tối đa O(n), nên tổng vẫn O(n).
