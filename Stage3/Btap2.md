BÀI TẬP: THIẾT KẾ WIREFRAME MÀN HÌNH HỒ SƠ HỘI VIÊN
1. Khung màn hình và lưới
- Kích thước Desktop: 1440px.
- Lưới gồm 12 cột, lề trái/phải 80px, rãnh 24px.
- Cột trái chiếm 4 cột: Tóm tắt hồ sơ.
- Cột phải chiếm 8 cột: Xác thực hồ sơ và quyền lợi.
- Padding trong thẻ: 24px.
- Khoảng cách giữa các trường nhập: 16px.
- Khoảng cách giữa các khối lớn: 48px.
- Chiều cao ô nhập và nút: 48px.
2. Nội dung Wireframe
2.1. Khối tóm tắt hồ sơ
- Ảnh đại diện: 120 × 120px.
- Họ tên: Nguyễn Văn An.
- Mã hội viên: TV001.
- Đối tượng: Học sinh, sinh viên.
- Trạng thái: Chưa gửi xác thực.
2.2. Khối xác thực hồ sơ
Trạng thái 1: Chưa gửi
- Nhãn trạng thái: Chưa gửi.
- Ngày sinh: 15/03/2008.
- Giải thích: Ngày sinh được dùng để kiểm tra điều kiện xem phim T18.
- Tải ảnh thẻ HSSV.
- Định dạng: JPG, PNG, dung lượng dưới 5MB. Ảnh phải rõ họ tên và không bị mất góc thẻ.
- Nút chính: Gửi xác thực.
- Nút phụ: Xem điều khoản.
Trạng thái 2: Chờ duyệt
- Nhãn trạng thái: Chờ duyệt.
- Thông báo: Hồ sơ đã được gửi thành công và đang chờ nhân viên kiểm tra.
- Nút hành động: Xem hồ sơ.
- Chưa được áp dụng ưu đãi HSSV.
Trạng thái 3: Đã xác thực
- Nhãn trạng thái: Đã xác thực.
- Thông báo: Hồ sơ của bạn đã được xác thực thành công.
- Nút hành động: Xem thông tin.
- Được áp dụng ưu đãi HSSV theo quy định.
Trạng thái 4: Cần bổ sung
- Nhãn trạng thái: Cần bổ sung.
- Thông báo: Ảnh thẻ bị mờ, không đọc rõ họ tên. Vui lòng tải ảnh khác rõ hơn.
- Nút hành động: Tải lại ảnh.
- Hồ sơ chưa được xác thực nên chưa được áp dụng ưu đãi.
2.3. Khối quyền lợi hội viên
1. Ưu đãi HSSV: Giảm 20% giá vé cơ bản từ Thứ Hai đến Thứ Sáu. Không áp dụng cuối tuần.
2. Ghế VIP: Phụ thu 15.000đ/ghế, không được giảm giá.
3. Phim T18: Cần kiểm tra giấy tờ và xác nhận đủ 18 tuổi theo ngày sinh.
3. Kiểm tra bản nháp AI
Nội dung bản nháp	Lỗi phát hiện	Heuristic
Sinh viên được giảm 25% giá vé mọi ngày trong tuần.	Sai mức giảm, đúng phải là 20%; không áp dụng cuối tuần.	#1
Lỗi 403: dữ liệu ảnh không hợp lệ.	Thông báo khó hiểu, không nói rõ ảnh sai ở đâu và cách sửa.	#9

Ngoài ra, cần ghi rõ định dạng ảnh và dung lượng ngay cạnh vùng tải ảnh để tránh khách gửi sai tệp.
4. Prompt AI theo công thức C.R.A.F.T
C – Context (Bối cảnh):

Website rạp chiếu phim có chương trình ưu đãi HSSV. Sinh viên được giảm 20% giá vé cơ bản từ Thứ Hai đến Thứ Sáu. Cuối tuần không áp dụng giảm giá. Ảnh thẻ phải là JPG hoặc PNG, dung lượng dưới 5MB, nhìn rõ họ tên và không mất góc thẻ.

R – Role (Vai trò):

Bạn là người viết nội dung cho giao diện website đặt vé xem phim.

A – Action (Nhiệm vụ):

Viết lại nhãn quyền lợi HSSV và thông báo khi ảnh thẻ bị từ chối.

F – Format (Định dạng):
- Nhãn quyền lợi: tối đa 70 ký tự.
- Thông báo từ chối: tối đa 100 ký tự.
- Ghi số ký tự của từng nội dung.
T – Tone (Giọng điệu):

Ngắn gọn, dễ hiểu, thân thiện, không dùng từ ngữ kỹ thuật khó hiểu.
Kết quả AI sau khi kiểm tra
Nội dung	Kết quả	Số ký tự
Nhãn quyền lợi	Giảm 20% giá vé cơ bản từ Thứ Hai đến Thứ Sáu.	49
Thông báo từ chối	Ảnh thẻ bị mờ, không đọc rõ họ tên. Vui lòng tải ảnh khác rõ hơn.	67

Cả hai nội dung đều đạt giới hạn ký tự và đúng quy định.
5. Kiểm tra điều kiện ngày sinh T18
Giả sử ngày hiện tại là 20/11/2026.

Hội viên A:
- Ngày sinh: 15/03/2008.
- Tuổi: 18 tuổi 8 tháng.
- Kết quả: Đủ điều kiện xem phim T18.
Hội viên B:
- Ngày sinh: 02/12/2008.
- Tuổi: 17 tuổi 11 tháng.
- Kết quả: Chưa đủ điều kiện xem phim T18.
- Ngày đủ 18 tuổi: 02/12/2026.
6. Ghi chú Heuristic
Heuristic #1 – Hiển thị trạng thái hệ thống

Hiển thị rõ bốn trạng thái hồ sơ: Chưa gửi, Chờ duyệt, Đã xác thực và Cần bổ sung. Mỗi trạng thái có nhãn và thông báo riêng để khách dễ theo dõi.

Heuristic #5 – Phòng ngừa lỗi

Ghi rõ định dạng JPG, PNG và dung lượng dưới 5MB ngay cạnh vùng tải ảnh. Giúp khách kiểm tra trước khi gửi hồ sơ.

Heuristic #9 – Nhận diện và khắc phục lỗi

Khi hồ sơ bị từ chối, cần nói rõ lý do và hướng xử lý. Ví dụ ảnh bị mờ thì yêu cầu khách tải ảnh khác rõ hơn, thay vì chỉ hiển thị mã lỗi.
7. Thông số thiết kế
Thành phần	Kích thước
Khung Desktop	1440px
Lề trái/phải	80px
Lưới	12 cột
Rãnh cột	24px
Padding thẻ	24px
Khoảng cách trường nhập	16px
Khoảng cách khối lớn	48px
Ô nhập và nút	Cao 48px

Cỡ chữ:
- Tiêu đề màn hình: 32px.
- Tiêu đề khối: 24px, đậm.
- Nội dung: 16px.
- Ghi chú: 12px.
Màu sắc:
- Chữ chính: #212121.
- Chữ phụ: #595959.
- Viền ô nhập và nút: #757575.
- Nền: #FFFFFF.
- Nền trạng thái phụ: #E0E0E0.