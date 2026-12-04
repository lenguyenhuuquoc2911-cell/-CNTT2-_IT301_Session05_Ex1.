# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không nhập thêm từ bàn phím, lấy trực tiếp danh sách lịch sử hóa đơn hiện có (list) | In từng hóa đơn kèm số thứ tự và dòng tổng kết ở cuối: Điểm: <p> - Hạng: <hạng> (mỗi hóa đơn được số tiền // 10000 điểm, dưới 10.000đ được 0 điểm) | Nếu lịch sử đang rỗng thì in: Chưa có hóa đơn nào. |
| 2 | Nhập số tiền hóa đơn (str biểu diễn số nguyên từ 1.000 đến 5.000.000) | Thêm số tiền vào cuối danh sách lịch sử và in: Đã thêm hóa đơn <tiền>. Điểm mới: <p>. | Nếu nhập dưới 1.000, lớn hơn 5.000.000, số thực, chữ hoặc bỏ trống thì giữ nguyên lịch sử và in: Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000 |
| 3 | Nhập ngưỡng tiền cần đếm (str biểu diễn số nguyên dương) | Đếm số hóa đơn có số tiền lớn hơn hoặc bằng ngưỡng (bằng ngưỡng vẫn tính) và in: Có <k> hóa đơn từ <ngưỡng> trở lên. (nếu lịch sử rỗng thì ra 0 hóa đơn) | Nếu ngưỡng nhập là 0, số âm, số thực, chữ hoặc bỏ trống thì in: Lỗi: Ngưỡng phải là số nguyên dương |
| 4 | Không nhập thêm từ bàn phím, duyệt đệ quy trên danh sách lịch sử hiện có (list) | Tìm hóa đơn có giá trị lớn nhất mà không dùng hàm max() và in: Hóa đơn lớn nhất: <tiền> | Nếu lịch sử đang rỗng thì hàm trả về None và màn hình in: Chưa có hóa đơn nào. |
| Menu | Nhập lựa chọn chức năng từ 1 đến 5 (str) | Chạy chức năng 1 đến 4 tương ứng rồi lặp lại menu; chọn 5 thì in: Cảm ơn quý khách. Hẹn gặp lại! và dừng chương trình | Nhập chữ, số ngoài khoảng 1-5, số thập phân hoặc bấm Enter trống thì in: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và hỏi lại |

## 2. Luồng chương trình

- Bước 1: Khi khởi chạy, chương trình gọi hàm make_bills() để lấy bản sao danh sách 6 hóa đơn mẫu ban đầu.
- Bước 2: Vào vòng lặp chính, hiển thị menu 5 chức năng của Highlands Coffee và đọc chuỗi lựa chọn của thu ngân (cắt bỏ khoảng trắng thừa hai đầu).
- Bước 3: Kiểm tra giá trị lựa chọn để rẽ nhánh xử lý:
  - Chọn 1: Gọi show_history(bills). Nếu danh sách rỗng thì in thông báo chưa có hóa đơn; ngược lại duyệt in từng hóa đơn kèm số thứ tự, tính tổng điểm bằng hàm đệ quy total_points(bills), xác định hạng thẻ qua tier(points) và in dòng kết quả điểm cùng hạng thẻ.
  - Chọn 2: Hỏi số tiền hóa đơn mới, gọi add_bill(bills, amount_text) trong khối try...except ValueError. Nếu hợp lệ thì nối hóa đơn vào cuối danh sách, tính lại tổng điểm mới và in thông báo thành công; nếu sai định dạng hoặc ngoài khoảng cho phép thì bắt lỗi và in thông báo lỗi.
  - Chọn 3: Gọi count_menu(bills), hỏi ngưỡng số tiền, kiểm tra ngưỡng phải là số nguyên dương; nếu hợp lệ thì gọi hàm đệ quy count_big(bills, threshold) và in số lượng hóa đơn đạt ngưỡng, nếu sai thì in thông báo lỗi.
  - Chọn 4: Gọi hàm đệ quy largest(bills). Nếu kết quả là None (lịch sử rỗng) thì báo chưa có hóa đơn, ngược lại in ra giá trị hóa đơn lớn nhất.
  - Chọn 5: In câu chào tạm biệt và dùng break thoát khỏi vòng lặp để kết thúc chương trình.
  - Nhập khác 1 đến 5: In thông báo lựa chọn không hợp lệ và quay lại Bước 2.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| total_points | Nếu danh sách bills rỗng thì trả về 0 | Lấy điểm của hóa đơn đầu tiên (bills[0] // 10000) cộng với tổng điểm của phần danh sách còn lại: total_points(bills[1:]) | Mỗi lần gọi đệ quy danh sách bills[1:] lại bớt đi 1 phần tử ở đầu nên kích thước giảm dần về 0 và chắc chắn chạm trường hợp cơ sở danh sách rỗng |
| count_big | Nếu danh sách bills rỗng thì trả về 0 | Kiểm tra hóa đơn đầu tiên bills[0] >= threshold (đúng được 1, sai được 0) rồi cộng với count_big(bills[1:], threshold) | Danh sách truyền vào lời gọi tiếp theo luôn ngắn hơn danh sách hiện tại 1 phần tử nên sau hữu hạn bước sẽ rỗng và dừng lại |
| largest | Nếu danh sách bills rỗng trả về None; nếu danh sách chỉ có đúng 1 phần tử thì trả về bills[0] | Gọi đệ quy tìm số lớn nhất của phần còn lại max_rest = largest(bills[1:]), sau đó so sánh bills[0] với max_rest để trả về giá trị lớn hơn | Mỗi bước tách bỏ 1 phần tử ở đầu nên độ dài danh sách giảm dần cho tới khi còn đúng 1 phần tử và dừng ở trường hợp cơ sở |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):
- Gọi đi xuống:
  - total_points([45000, 120000, 59000]) = (45000 // 10000) + total_points([120000, 59000]) = 4 + total_points([120000, 59000])
  - total_points([120000, 59000]) = (120000 // 10000) + total_points([59000]) = 12 + total_points([59000])
  - total_points([59000]) = (59000 // 10000) + total_points([]) = 5 + total_points([])
  - total_points([]) chạm trường hợp cơ sở và trả về 0
- Trả kết quả ngược lên:
  - total_points([59000]) trả về 5 + 0 = 5
  - total_points([120000, 59000]) trả về 12 + 5 = 17
  - total_points([45000, 120000, 59000]) trả về 4 + 17 = 21

## 4. Hội viên có 5.000 hóa đơn

- Khi hội viên có 5.000 hóa đơn, cả ba hàm đệ quy total_points, count_big và largest đều sẽ bị sập và báo lỗi RecursionError: maximum recursion depth exceeded.
- Lý do:
  - Mỗi lần tách 1 phần tử đầu và gọi đệ quy cho phần còn lại bills[1:], chương trình phải mở một khung gọi hàm mới trên ngăn xếp (call stack). Với 5.000 hóa đơn, hàm cần mở tới 5.001 tầng đệ quy lồng nhau, vượt xa giới hạn độ sâu đệ quy mặc định của Python (khoảng 1.000 tầng).
  - Ngoài ra, phép cắt lát danh sách bills[1:] ở mỗi tầng đều tạo ra một bản sao danh sách mới ngắn hơn 1 phần tử, khiến tổng bộ nhớ tiêu tốn cho cả 5.000 tầng tăng lên mức O(n^2) (tức khoảng 5.000 * 5.000 / 2 = 12,5 triệu phần tử bản sao), gây lãng phí lớn về bộ nhớ và thời gian chạy.