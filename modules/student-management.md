# Quản lý Học viên

## Mô tả
Module quản lý thông tin học viên và đăng ký chương trình học.

---

## 1. Tạo học viên (Student List)

### Mục đích
Khởi tạo hồ sơ học viên mới trong hệ thống.

### Các bước thực hiện
1. Truy cập **Student List**
2. Nhập thông tin cần thiết:
   - Thông tin cá nhân
   - Thông tin liên hệ
   - Thông tin khác

### Kết quả
- Học viên được tạo thành công trong hệ thống
- Sẵn sàng để gán vào chương trình học

---

## 2. Thêm học viên vào chương trình (Program Enrollment)

### Mục đích
Đăng ký học viên vào một chương trình học cụ thể.

### Các bước thực hiện
1. Truy cập **Program Enrollment**
2. Chọn Student cần gán
3. Chọn Program tương ứng
4. Xác nhận đăng ký

### Quy trình tự động
Khi gán Student với Program:
- **Student Resources** tự động thêm 1 row mới
- Program được gán tương ứng
- `remain_slots = 0` (khởi tạo ban đầu)

### Lưu ý
- Học viên cần được tạo trước khi đăng ký chương trình
- Số ca học (slots) ban đầu là 0, cần nộp học phí để cập nhật
