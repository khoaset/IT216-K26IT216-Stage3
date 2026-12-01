BÀI TẬP: THIẾT KẾ WIREFRAME MÀN HÌNH CHỌN GHẾ XEM PHIM
1. Khung màn hình và lưới
- Kích thước Desktop: 1440 × 900px.
- Lưới 12 cột, lề trái/phải 80px, rãnh 24px.
- Sơ đồ ghế chiếm 8 cột bên trái.
- Bảng tóm tắt chiếm 4 cột bên phải.
- Khoảng cách sử dụng: 8px, 16px, 24px, 32px, 48px.
2. Nội dung Wireframe
Thông tin phim:
- Tên phim: Hành Trình Cuối Cùng (32px).
- Phân loại: T18.
- Suất chiếu: 19:30 - Thứ Ba, 01/12/2026.
- Cảnh báo: Phim chỉ dành cho người từ đủ 18 tuổi trở lên. Vui lòng xác nhận trước khi tiếp tục.
- Hộp kiểm: Tôi xác nhận đã đủ 18 tuổi.
Sơ đồ ghế:

Gồm 3 hàng D, E, F, mỗi hàng 8 ghế. Ghế F08 là ghế VIP, có ký hiệu V.
- Ghế trống: nền trắng, viền xám.
- Ghế đang chọn: nền đen, chữ trắng.
- Ghế đã bán: nền xám, có ký hiệu X.
Kích thước ghế 32 × 32px, khoảng cách 8px.

Bảng tóm tắt:
- Danh sách ghế đã chọn.
- Chọn đối tượng: Người lớn / HSSV.
- Giá vé cơ bản.
- Phụ thu VIP hoặc ưu đãi HSSV.
- Tổng tiền (24px, chữ đậm).
- Nút Tiếp tục thanh toán (cao 48px).
3. Ba kịch bản kiểm thử
Kịch bản 1: Thứ Ba, phim T18, ghế VIP F08
Nội dung	Số tiền
Giá vé	90.000đ
Phụ thu VIP	+15.000đ
Tổng tiền	105.000đ

Đã tích xác nhận đủ 18 tuổi, nút thanh toán được mở.

Kịch bản 2: Thứ Tư, phim T13, ghế D05
Nội dung	Số tiền
Giá vé	90.000đ
Ưu đãi HSSV	-18.000đ
Tổng tiền	72.000đ

Không cần xác nhận độ tuổi.

Kịch bản 3: Thứ Bảy, phim P, ghế E05
Nội dung	Số tiền
Giá vé	110.000đ
Ưu đãi HSSV	Không áp dụng cuối tuần
Tổng tiền	110.000đ

4. Prompt AI theo C.R.A.F.T
C – Context: Thiết kế nội dung cho website đặt vé xem phim.

R – Role: Bạn là người viết nội dung UI/UX.

A – Action: Viết nhãn nút thanh toán và câu cảnh báo phim T18.

F – Format: Nhãn nút tối đa 32 ký tự, cảnh báo tối đa 120 ký tự. Ghi số ký tự.

T – Tone: Ngắn gọn, thân thiện, dễ hiểu.

Kết quả AI:
Nội dung	Phương án	Ký tự
Nhãn nút	Tiếp tục thanh toán	19
Nhãn nút	Xác nhận và đặt vé	18
Cảnh báo	Phim chỉ dành cho người từ đủ 18 tuổi trở lên. Vui lòng xác nhận trước khi tiếp tục.	85
Cảnh báo	Bạn cần đủ 18 tuổi để xem phim này. Hãy xác nhận độ tuổi trước khi đặt vé.	76

Chọn sử dụng:
- Nút: Tiếp tục thanh toán.
- Cảnh báo: Phim chỉ dành cho người từ đủ 18 tuổi trở lên. Vui lòng xác nhận trước khi tiếp tục.
Giải thích giá:
- HSSV: Giảm 20% giá vé cơ bản từ Thứ Hai đến Thứ Sáu.
- VIP: Phụ thu 15.000đ/ghế, không được giảm giá.
5. Ghi chú Heuristic
Heuristic #1 – Hiển thị trạng thái: Phân biệt rõ ghế trống, ghế đang chọn và ghế đã bán. Khi chọn ghế, bảng tóm tắt và tổng tiền cập nhật theo.

Heuristic #5 – Phòng ngừa lỗi: Phim T18 yêu cầu xác nhận đủ 18 tuổi. Chưa tích hộp kiểm thì nút thanh toán bị khóa.

Heuristic #9 – Xử lý lỗi: Nếu ghế vừa được người khác đặt, hiển thị:

"Ghế F08 không còn khả dụng. Ghế này vừa được khách khác đặt trước. Vui lòng chọn ghế khác."

Có nút Chọn ghế khác để khách quay lại chọn ghế.
6. Thông số thiết kế
Thành phần	Quy cách
Khung Desktop	1440 × 900px
Lề	80px
Lưới	12 cột
Rãnh cột	24px
Ô ghế	32 × 32px
Khoảng cách ghế	8px
Padding cảnh báo	16px
Padding bảng giá	24px
Nút thanh toán	Cao 48px

Cỡ chữ:
- Tên phim: 32px.
- Tổng tiền: 24px, đậm.
- Nội dung: 16px.
- Ghi chú: 12px.
Màu sắc:
- Chữ chính: #212121.
- Chữ phụ: #595959.
- Viền ghế trống: #757575.
- Ghế đã bán: #E0E0E0.
- Nền: #FFFFFF.
7. Phép tính tổng tiền
- Kịch bản 1: 90.000 + 15.000 = 105.000đ.
- Kịch bản 2: 90.000 - 18.000 = 72.000đ.
- Kịch bản 3: 110.000đ (không giảm giá cuối tuần).