# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập | In từng hóa đơn kèm số thứ tự và dòng Điểm: <p> - Hạng: <hạng> | Lịch sử rỗng in: Chưa có hóa đơn nào. |
| 2 | Số tiền hóa đơn (str -> int) | Đã thêm hóa đơn <tiền>. Điểm mới: <p>. (dưới 10.000đ được 0 điểm, đúng 10.000đ được 1 điểm) | Ngoài 1.000-5.000.000 hoặc không phải số nguyên in: Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000 (lịch sử giữ nguyên) |
| 3 | Ngưỡng tiền (str -> int) | Có <k> hóa đơn từ <ngưỡng> trở lên. (bằng ngưỡng vẫn tính) | Không phải số nguyên dương in: Lỗi: Ngưỡng phải là số nguyên dương; lịch sử rỗng đếm ra 0 |
| 4 | Không cần nhập | Hóa đơn lớn nhất: <tiền> | Lịch sử rỗng in: Chưa có hóa đơn nào. |
| Menu | Lựa chọn 1-5 (str) | Chạy đúng chức năng; chọn 5 in Cảm ơn quý khách. Hẹn gặp lại! rồi dừng | Nhập sai (chữ, số ngoài 1-5, để trống...) in: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. rồi hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo lịch sử hóa đơn mẫu bằng make_bills().
2. Lặp vô hạn (while True):
   - In menu chính 1-5 và đọc lựa chọn từ người dùng.
   - Chọn 1: gọi show_history() để in danh sách hóa đơn, tính tổng điểm bằng total_points() và xếp hạng bằng tier().
   - Chọn 2: nhập số tiền, gọi add_bill() để kiểm tra và thêm vào cuối lịch sử; thành công thì tính lại điểm mới rồi in ra, sai thì bắt ValueError và in "Lỗi: <thông báo>".
   - Chọn 3: nhập ngưỡng, kiểm tra số nguyên dương; nếu đúng thì gọi count_big() đếm số hóa đơn >= ngưỡng và in kết quả.
   - Chọn 4: gọi largest() tìm hóa đơn lớn nhất; nếu là None thì báo chưa có hóa đơn, ngược lại in số tiền lớn nhất.
   - Chọn 5: in lời cảm ơn rồi break để kết thúc.
   - Nhập khác 1-5: báo lựa chọn không hợp lệ và quay lại menu.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| total_points | Danh sách rỗng (len == 0) trả về 0 | bills[0] // 10000 + total_points(bills[1:]) | Mỗi lần gọi cắt bỏ phần tử đầu nên độ dài giảm đi 1, chắc chắn về 0 |
| count_big | Danh sách rỗng (len == 0) trả về 0 | Nếu bills[0] >= threshold trả 1 + count_big(bills[1:], threshold), ngược lại trả count_big(bills[1:], threshold) | Mỗi lần gọi độ dài danh sách giảm đi 1, chắc chắn về 0 |
| largest | Danh sách rỗng trả None; có 1 phần tử trả bills[0] | Gọi rest_largest = largest(bills[1:]), rồi so sánh bills[0] với rest_largest để trả số lớn hơn | Mỗi lần gọi độ dài giảm đi 1, chắc chắn về 1 (hoặc 0 nếu ban đầu rỗng) |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):
- total_points([45000, 120000, 59000]) = 4 + total_points([120000, 59000])
- total_points([120000, 59000]) = 12 + total_points([59000])
- total_points([59000]) = 5 + total_points([])
- total_points([]) = 0 (cơ sở)
- Quay ngược lên: 5 + 0 = 5 -> 12 + 5 = 17 -> 4 + 17 = 21. Kết quả cuối cùng là 21 điểm.

## 4. Hội viên có 5.000 hóa đơn

