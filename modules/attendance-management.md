# Quản lý Điểm danh

## Mô tả

Module quản lý điểm danh học viên và tự động trừ số ca học.

---

## 1. Điểm danh học viên (Course Schedule)

### Mục đích

Ghi nhận sự hiện diện của học viên trong buổi học.

### Các bước thực hiện

1. Truy cập **Course Schedule**
2. Chọn buổi học cần điểm danh
3. Trong list **Students**, tick chọn **Attendance** cho từng học viên
   - ✓ Tick = Có mặt
   - ✗ Không tick = Vắng mặt
4. Nhấn **Submit** để xác nhận buổi học

### Quy trình tự động

Sau khi Submit buổi học:

- **Student Attendance** tự động được tạo dựa vào trạng thái điểm danh của từng học viên
- Mỗi học viên được tick sẽ có 1 bản ghi Student Attendance tương ứng

---

## 2. Trừ ca điểm danh - Tự động (Student Attendance)

### Mục đích

Tự động trừ số ca học và cảnh báo khi số ca sắp hết.

### Quy trình tự động

Hệ thống sẽ tự động thực hiện:

1. **Trừ số ca học**

   - Giảm `remain_slots` của program tương ứng
   - Số ca giảm theo số buổi học đã điểm danh
2. **Kiểm tra số buổi còn lại**

   - So sánh với ngưỡng cảnh báo
   - Xác định xem có vượt quá ngưỡng không
3. **Gửi thông báo (nếu có)**

   - Thông báo khi số ca sắp hết
   - Thông báo khi số ca đã hết

### Lưu ý

- Quá trình này hoàn toàn tự động
- Không cần can thiệp thủ công
- Đảm bảo theo dõi thông báo để không bỏ lỡ cảnh báo

---

## 3. Hủy điểm danh (Cancel Student Attendance)

### Mục đích

Hủy bỏ điểm danh và hoàn tác số ca học.

### Các bước thực hiện

1. Truy cập **Student Attendance**
2. Chọn bản ghi điểm danh cần hủy
3. Nhấn **Cancel**
4. Xác nhận hủy bỏ

### Quy trình tự động

Sau khi hủy điểm danh:

- `remain_slots` của học viên được **tự động hoàn tác**
- Số ca tăng lại tương ứng với buổi học đã hủy

### Lưu ý

- Chỉ hủy điểm danh khi có sai sót trong quá trình điểm danh
- Thao tác hủy cần được kiểm tra kỹ lưỡng
- Đảm bảo không lạm dụng chức năng này
