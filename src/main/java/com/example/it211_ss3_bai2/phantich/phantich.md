1. Các thành phần của HTTP Request
Method:
* POST
->Dùng để gửi dữ liệu lên server nhằm tạo mới tài nguyên

URL:
* /api/sanpham
* Đây là endpoint API dùng để thao tác với tài nguyên “sản phẩm”

Headers:
Host: example.com
* Xác định tên domain của server nhận request
* Bắt buộc trong HTTP

Body:
Dữ liệu JSON gửi lên server

2. Các thành phần của HTTP Response
Status Line:
* Phiên bản HTTP: HTTP/1.1
* Mã trạng thái: 201
* Thông điệp trạng thái: Created

Headers:
* Thời gian server gửi phản hồi

Body: Thông tin sản phẩm sau khi được tạo thành công, 
Mã trạng thái 201 thuộc nhóm thành công

3. Mã 4** được trả về vì mã 4** là mã lỗi
4. khi server lỗi thì mã 5** được trả về

