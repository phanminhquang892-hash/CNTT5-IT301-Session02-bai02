# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả hợp lệ | Khi nhập sai hoặc bảng rỗng |
|---|---|---|---|
| 1 | Cách xem (chuỗi) | Bảng gốc hoặc bảng xếp hạng giảm dần, bằng nhau giữ thứ tự | Chưa có nhân viên nào nếu bảng rỗng |
| 2 | Mã và doanh số (chuỗi) hoặc mã cần xóa | Nhân viên đã cập nhật hoặc đã xóa | Lỗi: Không có nhân viên <MÃ> hoặc Lỗi: Doanh số phải là số nguyên dương, bảng giữ nguyên |
| 3 | Không cần nhập thêm | Nhân viên cao nhất và thấp nhất, bằng nhau lấy người đứng trước | Chưa có nhân viên nào |
| 4 | Cách thống kê và ngưỡng KPI (chuỗi) | Số người đạt KPI (>= ngưỡng) hoặc trung bình có 1 chữ số thập phân, dùng dấu phẩy | Lỗi: Ngưỡng KPI phải là số nguyên dương hoặc Chưa có nhân viên nào |
| Menu chính, menu phụ | Lựa chọn (chuỗi) | Thực hiện chức năng hoặc thoát | Menu phụ: Lựa chọn không hợp lệ; menu chính: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5 |

## 2. Luồng chương trình

- Tạo bảng nhân viên mẫu
- In menu và nhập lựa chọn
- Thực hiện chức năng đã chọn, nếu sai thì báo lỗi
- Quay lại menu, chọn 5 thì in lời chào và thoát

## 3. Xếp hạng: sort() hay sorted()

- sort() sắp xếp trực tiếp trên bảng gốc
- sorted() tạo bảng mới, tốn thêm O(n) bộ nhớ
- Cả hai giữ thứ tự của người có doanh số bằng nhau, khi sắp xếp Python có thể dùng O(n) bộ nhớ tạm
- Chọn sorted() vì không làm đổi thứ tự bảng gốc

## 4. Cao nhất và thấp nhất trong một lượt

Lấy người đầu làm cao nhất và thấp nhất, duyệt bảng rồi cập nhật khi gặp doanh số lớn hơn hoặc nhỏ hơn, nếu bằng nhau thì giữ người cũ

| Cách | Big-O thời gian | Bộ nhớ phụ |
|---|---|---|
| Một lượt duyệt | O(n) | O(1) |
| Sắp xếp rồi lấy đầu, cuối | O(n log n) | O(n) khi dùng sorted() |

Chọn một lượt duyệt vì nhanh hơn và không cần tạo bảng mới
