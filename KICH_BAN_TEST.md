# Kịch bản kiểm thử — Hệ thống quản lý nhà hàng

## 1. Mục đích

Tài liệu này mô tả 17 kịch bản kiểm thử các chức năng chính của hệ thống:
quản lý thực đơn, quản lý bàn, gọi món, thanh toán và thống kê doanh thu.

## 2. Chuẩn bị trước khi kiểm thử

- Chạy chương trình từ thư mục gốc bằng lệnh `python main.py`.
- Sao lưu `data/menu.json` và `data/orders.json` trước khi kiểm thử.
- Với các kịch bản cần dữ liệu ban đầu cụ thể, chuẩn bị hoặc khôi phục dữ liệu
  phù hợp trước khi chạy.
- Sau khi kiểm thử, khôi phục các tệp dữ liệu đã sao lưu nếu cần.

> Mã món mới được sinh dựa trên mã lớn nhất đang có. Dữ liệu hiện tại đã có
> `M011`, vì vậy món mới tiếp theo thường nhận mã `M012`. Nếu chạy trên bộ dữ
> liệu chỉ có `M001` đến `M010`, mã mới sẽ là `M011`.

## 3. Danh sách kịch bản kiểm thử

| # | Chức năng | Thao tác kiểm thử | Kết quả mong đợi | Kết quả |
|---|---|---|---|---|
| 1 | Thực đơn | Thêm món “Bánh flan”, nhóm Khai vị, giá 20.000đ | Món được thêm vào thực đơn với mã kế tiếp. Với dữ liệu hiện tại, mã dự kiến là `M012`. | v |
| 2 | Thực đơn | Thử thêm món với giá `-5000`, sau đó thử nhập giá không phải số như `abc` | Hệ thống báo giá không hợp lệ; chương trình không dừng đột ngột. | v |
| 3 | Thực đơn và gọi món | Ngừng bán món `M004`, sau đó thử gọi món `M004` | Hệ thống báo món đã ngừng phục vụ và không thêm món vào hóa đơn. | v |
| 4 | Bàn | Mở hóa đơn cho bàn 1 | Hóa đơn được tạo; bàn 1 chuyển sang trạng thái đang phục vụ. | v |
| 5 | Bàn | Mở hóa đơn cho bàn 1 lần nữa khi bàn đang phục vụ | Hệ thống báo bàn đang phục vụ; không tạo hóa đơn thứ hai cho cùng bàn. | v |
| 6 | Bàn | Nhập số bàn `99` khi mở hoặc thao tác với bàn | Hệ thống báo số bàn không hợp lệ; chương trình vẫn tiếp tục chạy. | v |
| 7 | Bàn | Chuyển hóa đơn từ bàn 1 sang bàn 5, trong đó bàn 5 đang trống | Bàn 1 trở về trống; bàn 5 chuyển sang đang phục vụ và giữ hóa đơn đã chuyển. | v |
| 8 | Bàn và gọi món | Mở hóa đơn cho bàn 2 và bàn 5; thêm cùng một món vào cả hai hóa đơn; gộp bàn 2 vào bàn 5 | Số lượng món trùng được cộng dồn ở bàn 5; bàn 2 trở về trống. | v |
| 9 | Gọi món | Trên một hóa đơn đang mở, gọi `M004` số lượng 2 rồi gọi thêm `M004` số lượng 1 | Hóa đơn chỉ có một dòng `M004` với số lượng 3. | v |
| 10 | Gọi món | Bớt món trong hóa đơn cho đến khi số lượng còn 0 | Dòng món bị xóa khỏi hóa đơn; tổng tiền được tính lại. | v |
| 11 | Thanh toán | Tạo hóa đơn có tạm tính 145.000đ và áp dụng giảm giá 10% | Tiền giảm là 14.500đ; tổng thanh toán là 130.500đ. | v |
| 12 | Thanh toán | Nhập mức giảm giá 150% | Hệ thống báo mức giảm giá phải nằm trong khoảng 0–100%; hóa đơn không nhận mức giảm sai. | v |
| 13 | Thanh toán | Mở hóa đơn nhưng chưa gọi món, sau đó chọn thanh toán | Hệ thống báo không thể thanh toán hóa đơn chưa có món; hóa đơn chưa được ghi vào lịch sử. | v |
| 14 | Thanh toán | Tạo hóa đơn có món và thanh toán bình thường | Hóa đơn được in và lưu vào `data/orders.json`; bàn được trả về trạng thái trống. | v |
| 15 | Thống kê | Sau khi thanh toán, xem doanh thu của ngày thanh toán | Doanh thu trong ngày phản ánh đúng tổng tiền của các hóa đơn đã thanh toán trong ngày đó. | v |
| 16 | Thống kê | Xem danh sách món bán chạy sau khi đã có hóa đơn thanh toán | Các món được xếp theo số lượng đã bán từ cao xuống thấp. | v |
| 17 | Lưu trữ | Sau khi thanh toán, thoát chương trình, chạy lại và xem lịch sử hóa đơn | Hóa đơn đã thanh toán vẫn còn trong lịch sử và có thể tra cứu lại. | v |

## 4. Ghi chú khi chạy

- Các kịch bản cần hóa đơn phải được chuẩn bị bằng cách mở bàn và gọi món trước.
- Kịch bản 8 cần cả bàn nguồn và bàn đích đều đang phục vụ. Nên gọi cùng một
  món ở cả hai bàn để kiểm tra việc cộng dồn số lượng.
- Kịch bản 11 cần tổng tiền món trước giảm giá đúng 145.000đ.
- Kịch bản 15 phụ thuộc vào một hóa đơn đã thanh toán trong ngày kiểm thử.
- Trạng thái bàn và hóa đơn chưa thanh toán chỉ được lưu trong bộ nhớ; không nên
  thoát chương trình giữa các kịch bản cần sử dụng những dữ liệu này.
