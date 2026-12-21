# Phân tích và thiết kế: soát vé Lotte Cinema

## 1. Input / Output

Dữ liệu sử dụng gồm dict tickets lưu mã vé -> ghế theo thứ tự bán và set scanned lưu các mã vé đã quét. Ban đầu có 8 vé, chưa có khách nào vào phòng.

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Quét vé | Mã vé (chuỗi) | Mời vào, ghế F07. | Lỗi: Vé LT1001 đã quét, ghế F07; Lỗi: Vé không thuộc suất chiếu này: LT2001 |
| 2. Hoàn vé | Mã vé (chuỗi) | Đã hoàn vé, ghế H10 được mở bán lại. | Lỗi: Vé đã quét, không hoàn được; Lỗi: Vé không thuộc suất chiếu này: LT1005 |
| 3.1. Số khách đã vào | Chọn 1 trong menu thống kê | Đã vào 2/7 khách (ví dụ) | Khi chưa có ai vào thì k = 0. Sau khi hoàn vé hợp lệ, n giảm |
| 3.2. Vé chưa vào | Chọn 2 trong menu thống kê | Chưa vào: LT1002 (F08), LT1004 (G02), ... | Nếu không còn vé chưa quét thì in Chưa vào: không có |
| 4. Thoát | Chọn 4 | Đã vào 2/7 khách. Đóng cửa phòng chiếu! | Không có |

### Trường hợp biên

- Quét mã lt1001 hoặc có khoảng trắng hai đầu vẫn là LT1001. Quét lần hai báo lỗi kèm ghế, không tăng số khách.
- Vé suất khác, chuỗi rỗng và vé đã hoàn không nằm trong tickets nên báo không thuộc suất chiếu này.
- Hoàn vé đã quét bị từ chối, không xóa vé khỏi tickets hay scanned.
- Hoàn vé chưa quét làm tổng số vé giảm, số khách đã vào không đổi. Danh sách chưa vào bỏ qua vé đã hoàn.
- Khi mọi vé còn lại đã quét, danh sách chưa vào là list rỗng. Nếu cả suất không còn vé, thống kê là Đã vào 0/0 khách, không chia cho 0.
- Menu phụ sai: Lựa chọn không hợp lệ. Menu chính sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.
- Suất lớn: dùng dict và set để tra trực tiếp theo mã, không duyệt các vé khi quét. Bộ kiểm tra thử 50.000 lượt quét trên 100.000 vé trong 2 giây.

## 2. Luồng chương trình

1. Tạo tickets bằng make_show() và scanned là set rỗng.
2. In menu chính, đọc lựa chọn.
3. Nếu chọn 1 hoặc 2, nhập mã vé, bỏ khoảng trắng hai đầu và chuyển thành chữ hoa.
   - Quét vé: kiểm tra mã có thuộc suất chiếu, kiểm tra chưa quét, thêm mã vào scanned, trả về ghế.
   - Hoàn vé: kiểm tra mã có tồn tại và chưa quét, xóa mã khỏi tickets, trả về ghế.
4. Nếu chọn 3, đọc menu phụ:
   - Chọn 1: lấy len(scanned) và len(tickets).
   - Chọn 2: duyệt tickets theo thứ tự bán, lấy các mã không có trong scanned; in không có nếu list rỗng.
   - Chọn khác: báo lựa chọn không hợp lệ.
5. Nếu chọn 4: in thống kê và thoát khỏi vòng lặp.
6. Nếu menu chính sai thì báo lỗi. Nếu hàm nghiệp vụ báo ValueError, main bắt lỗi và in Lỗi: rồi tiếp tục vòng lặp.

Các hàm nghiệp vụ không trực tiếp gọi input() hay print(), chỉ xử lý dữ liệu và trả kết quả.

## 3. Sau từng thao tác

Bảng sau gồm đoạn màn hình mẫu và các lượt tiếp theo trong kịch bản kiem_tra.py. Set không có thứ tự, các phần tử được ghi dưới đây để dễ theo dõi.

| Thao tác | scanned | Số vé của suất | Kết quả |
|---|---|---|---|
| Ban đầu | set() | 8 | Chưa có khách vào |
| Quét LT1001 | {LT1001} | 8 | Ghế F07 |
| Quét lại lt1001 | {LT1001} | 8 | Lỗi vé đã quét, ghế F07 |
| Quét LT2001 | {LT1001} | 8 | Lỗi vé không thuộc suất |
| Quét lt1003 | {LT1001, LT1003} | 8 | Ghế G01 |
| Hoàn LT1005 | {LT1001, LT1003} | 7 | Ghế H10 mở bán lại |
| Hoàn LT1003 | {LT1001, LT1003} | 7 | Lỗi vé đã quét, không hoàn được |
| Thống kê số khách | {LT1001, LT1003} | 7 | Đã vào 2/7 khách |
| Thống kê chưa vào | {LT1001, LT1003} | 7 | LT1002 (F08), LT1004 (G02), LT1006 (H11), LT1007 (A01), LT1008 (A02) |
| Chọn thống kê 9 | {LT1001, LT1003} | 7 | Lựa chọn không hợp lệ |
| Quét LT1005 đã hoàn | {LT1001, LT1003} | 7 | Lỗi vé không thuộc suất |
| Chọn menu chính 8 | {LT1001, LT1003} | 7 | Lựa chọn không hợp lệ |
| Thoát | {LT1001, LT1003} | 7 | Đã vào 2/7 khách. Đóng cửa phòng chiếu! |

## 4. Dict, set và Big-O

Dict phù hợp để lưu vé của suất chiếu vì cần tìm ghế theo mã vé, xóa vé và giữ thứ tự thêm vé. Set phù hợp để lưu vé đã quét vì chỉ cần ghi nhận mã đã vào, không lưu giá trị ghế lần nữa. Set không chứa mã trùng và kiểm tra mã tồn tại nhanh.

Nếu lưu vé đã quét trong list, mỗi lần kiểm tra mã có thể phải duyệt hết list, càng nhiều vé thì càng chậm. Với set và dict, tra cứu trung bình O(1) theo mã.

Gọi n là số vé còn thuộc suất chiếu, k là số vé đã quét.

| Hàm | Thời gian trung bình | Bộ nhớ phụ | Giải thích |
|---|---|---|---|
| scan | O(1) | O(1) | Tra mã bằng dict, kiểm tra và thêm vào set |
| refund | O(1) | O(1) | Tra mã bằng dict, kiểm tra trong set, xóa khóa khỏi dict |
| arrived_line | O(1) | O(1) | len của dict và set không cần duyệt |
| not_arrived | O(n) | O(n-k) | Duyệt từng vé theo thứ tự dict, kiểm tra set, tạo list kết quả |

Các độ phức tạp trên tính theo số vé, coi mã vé có độ dài hữu hạn cố định. Trường hợp va chạm băm xấu có thể làm tra dict/set chậm hơn, nhưng trung bình vẫn O(1). not_arrived phải duyệt n vé để giữ thứ tự bán, không thể lấy thứ tự từ set.
