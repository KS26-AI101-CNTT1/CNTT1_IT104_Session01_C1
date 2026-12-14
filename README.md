# CNTT1_IT104_Session01_C1

1. Phần đầu trang (<head>)

• Tiêu đề tab trình duyệt (<title>): Nhìn góc trên cùng bên trái của ảnh mẫu, tên tab hiển thị chính xác là Góc đồ cũ sinh viên.

• Các thẻ bắt buộc: Đảm bảo có đủ <meta charset="UTF-8"> (đặt ngay đầu <head>), <meta name="viewport" content="width=device-width, initial-scale=1.0"> và <title>Góc đồ cũ sinh viên</title>.

2. Chi tiết từng vùng nội dung (<body>)

Bạn giữ nguyên từng dấu chấm, dấu phẩy và chữ hoa/thường như trong ảnh mẫu:

• Vùng 1: Dùng thẻ <h1> cho dòng chữ: Bán xe đạp cũ

• Vùng 2: Dùng thẻ <img> đặt ngay dưới <h1>:

• src="images/xe-dap.png"

• alt: Mô tả đúng nội dung ảnh (ví dụ: "Xe đạp phổ thông màu xanh lá").

• width="320" và height="240" (giúp giữ đúng tỷ lệ 4:3 từ ảnh gốc 400 x 300 px mà không làm vỡ giao diện trên màn hình 390 px).

• Vùng 3: Dùng thẻ <p> cho cả dòng Mã tin: XD-07, trong đó chỉ bọc thẻ <b> quanh mã XD-07 (không bọc chữ Mã tin:).

• Vùng 4: Dùng thẻ <p> cho đoạn mô tả: Xe đạp phổ thông màu xanh lá, đã đi hai năm, vừa thay lốp.

• Vùng 5: Dùng thẻ <p> cho dòng Giá: 650.000 đồng. Chỉ nhận tiền mặt., trong đó bọc thẻ <strong> quanh cụm Chỉ nhận tiền mặt. (lưu ý dấu chấm nằm trong hoặc ngoài thẻ đều hiển thị giống nhau, nhưng bọc cả cụm Chỉ nhận tiền mặt. sẽ nhấn mạnh trọn vẹn câu cảnh báo).

• Vùng 6: Gồm 2 phần tách biệt:

• Câu dẫn đặt trong thẻ <p>: Người mua xe trước của mình nhận xét:

• Lời nhận xét bên dưới dùng thẻ <blockquote> (bên trong có thể đặt thẻ <p> hoặc viết trực tiếp): Xe nhẹ, phanh ăn, đi học rất ổn. (Trình duyệt sẽ tự động thụt lề trái cho thẻ <blockquote> giống hệt ảnh mẫu).

• Vùng 7: Dùng thẻ <p> cho cả câu Điểm hẹn xem xe: sân sau ký túc xá khu B. Xem bản đồ điểm hẹn:

• Bọc thẻ <a> quanh cụm từ cuối đoạn là Xem bản đồ điểm hẹn.

• Thuộc tính của thẻ <a> này gồm: href="https://example.com", target="_blank", và rel="noopener".

• Vùng 8: Dùng một thẻ <p> riêng biệt, bên trong chứa thẻ <a> bọc dòng chữ Xem các tin khác của góc đồ cũ:

• Thuộc tính của thẻ <a> này chỉ có: href="https://example.com" (không có target="_blank" để mở ngay trong tab hiện tại).
