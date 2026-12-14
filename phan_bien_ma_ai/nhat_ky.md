# Nhật ký giữ - sửa - loại bỏ: trang Trạm sạc để bàn Tổ Ong H6

Họ tên: Nguyễn Vũ Long
Lớp: CNTT3

Mỗi dòng là một đoạn mã bạn đã soát. Ít nhất 5 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc số đo bạn đọc được: tên mục của script, thông báo của trình kiểm, bề rộng ở chế độ thiết bị, điều thấy ở thẻ Elements.

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
| --- | --- | --- | --- |
| `<html lang="vi">` (dòng 2) | Giữ | Nội dung tiếng Việt, khai báo đúng ngôn ngữ | Script: mục "Phần tử gốc html có lang" đạt; trình kiểm không báo gì về dòng 2 |
| `<p>Mở hộp, bạn sẽ thấy:`(dòng 19) | Sửa | Thiếu phần đóng thẻ </p> | Script kiểm tra báo lỗi và phải tự tìm, không thấy được trong trình duyệt vởi HTML sẽ tự đóng thẻ <p> lại nhưng cấu trúc DOM bên dưới sẽ có sự khác biệt nhỏ tùy thuộc vào thẻ bị thiếu |
| `<h4>Cổng sạc</h4>` (dòng 27) | Sửa | Nhảy cấp h2 -> h4 | Script kiểm tra báo lỗi, |
| `</p>` (dòng 25) | Bỏ | Thẻ đóng </p> không khớp với thẻ mở nào | Script kiểm tra báo lỗi, nhưng thẻ </p> không khớp với thẻ mở nào sẽ tự động được HTML bỏ qua |
| `<p><a href="https://example.com/to-ong-h6/dat-mua" target="_blank" rel="noopener">Mở trang đặt mua</a></p>` (dòng 67) | Giữ | Đường dẫn dẫn đến trang web trong tab mới, không ảnh hướng đến trang web hiện tại | Script: Liên kết nào cũng có href, chữ bấm; mở tab mới thì kèm rel="noopener": đạt; trình kiểm không báo gì về dòng 67 |

## Công cụ nào thấy vấn đề nào

| Vấn đề | Script | Trình kiểm W3C | Chế độ thiết bị 390 px | Thẻ Elements |
|---|---|---|---|---|
| width ảnh không được căn chỉnh để hiển thị phù hợp trong chế độ thiết bị 390px àm cần phải xoay ngang màn hình/vuốt thanh ngang để xem hết nội dung| không | không | thấy | không |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: ...
- Đề xuất tôi giữ, và cách tôi kiểm chứng: ...
- Đề xuất tôi loại, và vì sao: ...
