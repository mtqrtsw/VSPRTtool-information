# VSPRTtool-information

Repository lưu trữ thông tin về `VinSupportTool` trên VOS 4.0 (hệ điều hành tùy biến Android của VinSmart).

>[!CAUTION]
>  **Tuyên bố miễn trừ:** Repository này không liên kết với VinSmart/VinGroup. Nội dung chỉ nhằm mục đích nghiên cứu, không cung cấp công cụ hay hướng dẫn cụ thể nhằm vượt bảo mật/khóa bootloader của thiết bị.

## Tổng quan

VinSmart là hãng sản xuất điện thoại Việt Nam, đã ngừng hoạt động mảng di động. Trên các máy chạy VOS 4.0, bootloader bị khóa và không có cách chính thức để mở khóa.

Trong VOS 4.0 có một ứng dụng ẩn tên `VinSupportTool`, dùng cho nhân viên kỹ thuật VinSmart để chẩn đoán và xử lý lỗi phần mềm. Ứng dụng được kích hoạt bằng mã qua bàn phím quay số `*#*#8564#*#*`.

>[!NOTE]
>Thông tin trong repo chủ yếu dựa trên quan sát và suy luận cá nhân, có thể không hoàn toàn chính xác. Nếu có thắc mắc hoặc phát hiện sai sót, vui lòng mở một [Issue](../../issues).

## Các mục trong công cụ

`VinSupportTool` có một số tùy chọn debug mở, và một số tùy chọn bị khóa yêu cầu nhập mã OTP dùng một lần. Chưa xác định được liệu các tùy chọn này có gửi yêu cầu nào đến máy chủ VinSmart hay không.

Hình ảnh chi tiết có thể tìm thấy tại [đây](./img)

## Khái quát về cơ chế OTP

Mã OTP dùng để mở khóa các tùy chọn trên được tạo dựa trên thời gian hệ thống (theo giờ GMT), làm tròn theo khối 5 phút, sau đó được băm bằng MD5 và so khớp với giá trị người dùng nhập vào.

Repository này **không** công bố mã nguồn đầy đủ hay công cụ tạo mã OTP, hoặc bất cứ hình thức hướng dẫn cụ thể nào.

## Đóng góp

Nếu bạn có thông tin, tài liệu, hoặc chỉnh sửa cho repository, hãy mở Pull Request hoặc Issue.

## Giấy phép

Repository được cấp phép dưới giấy phép Apache-2.0 — xem file [LICENSE](./LICENSE).
