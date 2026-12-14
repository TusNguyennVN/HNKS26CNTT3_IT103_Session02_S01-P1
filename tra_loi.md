# 1. Bảng dự đoán kết quả truy cập

| Địa chỉ | Ai mở được | Trình duyệt hiện gì | Vì sao |
| --- | --- | --- | --- |
| A | Chỉ máy có tệp ở đúng đường dẫn đó | Trên máy Vy hiện trang "Đăng ký phòng tự học"; trên máy các bạn khác hiện trang báo lỗi không tìm thấy tệp | Dùng giao thức file:/// trỏ tới tệp cục bộ trên ổ D cá nhân, không qua mạng |
| B | Bất kỳ ai có thiết bị kết nối Internet | Trang "Đăng ký phòng tự học" | Dùng https:// kết nối tới máy chủ và trỏ đúng tệp index.html |
| C | Không ai mở được trang đăng ký | Trang báo lỗi 404 Not Found | Sai tên tệp indx.html thay vì index.html nên máy chủ không tìm thấy tài nguyên |

# 2. Ba phần của địa chỉ B

> https://kytucxa.example/phong-tu-hoc/index.html

- https:// (Giao thức): Quy định cách thức giao tiếp và mã hóa dữ liệu giữa trình duyệt với máy chủ
- kytucxa.example (Tên miền): Giúp trình duyệt tra cứu địa chỉ IP (qua DNS) để kết nối tới đúng máy chủ lưu trang web
- /phong-tu-hoc/index.html (Đường dẫn): Chỉ định vị trí thư mục và tên tệp cụ thể mà trình duyệt yêu cầu máy chủ trả về 

# 3. Kết quả tự kiểm địa chỉ file:///

- Mã lỗi hiển thị: ERR_FILE_NOT_FOUND
 
# 4. Địa chỉ dán lên bảng tin

Chọn B https://kytucxa.example/phong-tu-hoc/index.html vì địa chỉ này trỏ chính xác tới tệp đã đưa lên máy chủ trực tuyến, giúp mọi sinh viên có Internet đều truy cập được