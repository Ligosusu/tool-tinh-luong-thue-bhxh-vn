# Tính Lương Net — gross sang net Việt Nam

Bộ tính lương chạy trực tiếp trong trình duyệt, không cài đặt và không gửi dữ liệu lương ra ngoài. Ứng dụng hiển thị phần bảo hiểm bắt buộc, giảm trừ gia cảnh, thu nhập tính thuế, từng bậc thuế TNCN và lương net ước tính.

## Cách sử dụng

1. Mở `index.html` trong trình duyệt web.
2. Nhập lương gross theo tháng.
3. Nhập căn cứ đóng BHXH/BHYT và căn cứ đóng BHTN theo bảng lương/hồ sơ của đơn vị. Mặc định các trường này bằng gross; hãy sửa nếu căn cứ thực tế thấp hơn, khác nhau hoặc đã chịu giới hạn đóng.
4. Nhập số người phụ thuộc đáp ứng điều kiện giảm trừ. Ứng dụng cập nhật kết quả ngay; có thể nhấn **Tính lương thực nhận** để tính lại.
5. Xem bảng chi tiết và phần phân bổ thuế theo từng bậc.

## Công thức và thông số mặc định

Công cụ giả định người lao động Việt Nam cư trú, nhận lương chịu thuế bằng gross trong kỳ tính thuế năm 2026 và tham gia đầy đủ bảo hiểm bắt buộc. Phần người lao động đóng được tính là BHXH 8% trên căn cứ BHXH/BHYT, BHYT 1,5% trên cùng căn cứ, và BHTN 1% trên căn cứ BHTN.

Thu nhập tính thuế tháng = gross − BHXH − BHYT − BHTN − 15.500.000 đồng giảm trừ bản thân − 6.200.000 đồng cho mỗi người phụ thuộc đủ điều kiện; mức âm được tính bằng 0. Biểu thuế lũy tiến tháng là 5% đến 10 triệu đồng; 10% phần trên 10 đến 30 triệu; 20% phần trên 30 đến 60 triệu; 30% phần trên 60 đến 100 triệu; và 35% phần trên 100 triệu. Lương net ước tính = gross − tổng bảo hiểm − thuế TNCN.

## Phạm vi và lưu ý

Ứng dụng không tự xác định mức tiền lương làm căn cứ bảo hiểm, trần BHXH/BHYT/BHTN, trường hợp miễn tham gia, các khoản thu nhập miễn thuế, giảm trừ đặc thù, làm thêm, bảo hiểm bổ sung hoặc tình trạng thuế không cư trú. Người dùng cần nhập đúng căn cứ thực tế theo hồ sơ và chính sách đang áp dụng. Đây là công cụ ước tính, không thay thế tư vấn chuyên môn, bảng lương chính thức hoặc quyết toán thuế.

## Nguồn pháp lý

- [Luật Thuế thu nhập cá nhân số 109/2025/QH15, bản PDF trên Cổng Thông tin điện tử Chính phủ](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/01/luat109-2025.pdf): Điều 8–10 quy định thu nhập tính thuế tiền lương, biểu thuế tháng 5 bậc, giảm trừ 15,5 triệu đồng/tháng cho người nộp thuế và 6,2 triệu đồng/tháng cho mỗi người phụ thuộc. Điều 29 quy định luật có hiệu lực từ 01/07/2026 và quy định về tiền lương/công của cá nhân cư trú áp dụng từ kỳ tính thuế năm 2026.
- [Cổng thông tin BHXH tỉnh Nghệ An — tỷ lệ đóng bảo hiểm năm 2025](https://nghean.baohiemxahoi.gov.vn/tintuc/Pages/tin-tu-bhxh-viet-nam.aspx?CateID=0&ItemID=7426): nêu phần người lao động Việt Nam đóng BHXH 8%, BHYT 1,5%, BHTN 1% và tổng cộng 10,5%.

## Tệp trong repository

- `index.html` — ứng dụng và toàn bộ giao diện/logic.
- `README.md` — hướng dẫn, công thức và nguồn tham khảo.
