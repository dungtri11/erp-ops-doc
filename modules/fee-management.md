# Quản lý Học phí

## Mô tả

Module quản lý học phí của học viên, bao gồm tạo, nộp và hủy học phí.

---

## 1. Tạo học phí (Fee List)

### Mục đích

Khởi tạo hóa đơn học phí cho học viên.

### Các bước thực hiện

1. Truy cập **Fee List**
2. Nhập thông tin cần thiết:
   - Thông tin học viên
   - Chương trình học
   - Số tiền
   - Số ca học (slots)
   - Thông tin khác

### Trường hợp đặc biệt

Với những lớp đặc biệt cần thay đổi số ca và số tiền linh hoạt:

- Có thể tùy chỉnh giá trị `slots` và `Amount` sao cho phù hợp
- **Lưu ý:** Hạn chế tạo thêm Fee Structure trừ khi thực sự cần thiết

---

## 2. Nộp học phí (Submit Fee)

### Mục đích

Xác nhận học viên đã nộp học phí và cập nhật số ca học.

### Các bước thực hiện

1. Chọn Fee cần xác nhận
2. Nhấn **Submit**
3. Hệ thống tự động xử lý

### Quy trình tự động

Sau khi học phí được nộp (Submit):

- `remain_slots` của học viên được **tự động cập nhật**
- Số ca tăng tương ứng với số ca trong học phí

### ⚠️ Lưu ý quan trọng

- Số ca sẽ cập nhật **ngay sau khi nộp học phí** (Submit Fee)
- **KHÔNG phụ thuộc** vào việc tạo Payment Entry

---

## 3. Hủy học phí (Cancel Fee)

### Mục đích

Hủy bỏ học phí đã tạo và hoàn tác số ca học.

### Các bước thực hiện

1. Chọn Fee cần hủy
2. Nhấn **Cancel**
3. Xác nhận hủy bỏ

### Quy trình tự động

Sau khi học phí bị hủy:

- `remain_slots` của học viên được **tự động hoàn tác**
- Số ca giảm tương ứng với số ca trong học phí đã hủy

### Lưu ý

- Thao tác hủy không thể hoàn tác
- Kiểm tra kỹ trước khi hủy học phí
