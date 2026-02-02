Title: Tự động hóa quá trình quản lý số ca học của học viên

Quản lý học viên:

+ Tạo học viên (Student List): Nhập thông tin cần thiết
+ Thêm học viên vào chương trình (Program Enrollment): Gán Student với Program -> Student Resources tự động thêm 1 row với program đã gán với remain slots = 0

Quản lý học phí:

- Tạo học phí (Fee List): Nhập thông tin cần thiết (Với những lớp đặc biệt cần thay đổi số ca và số tiền linh hoạt thì có thể tùy chỉnh giá trị slots và Amount sao cho phù hợp. Hạn chế tạo thêm Fee Structure trừ khi cần thiết)
- Nộp học phí (submit Fee): Học phí sau khi được nộp thì sẽ tự động cập nhật remain slots của học viên. (Lưu ý: số ca sẽ cập nhật ngay sau khi nộp học phí - Submit Fee, và không phụ thuộc vào tạo Payment Entry)
- Hủy học phí (cancel Fee): Học phí sau khi bị hủy thì sẽ tự động hoàn tác remain slots của học viên.

Quản lý điểm danh:

- Điểm danh học viên (Course Schedule): Thực hiện điểm danh bằng cách tick chọn Attendance ở list Students sau đó thực hiện submit buổi học -> Student Attendance sẽ tự động được tạo dựa vào trạng thái điểm danh của từng học viên
- Trừ ca điểm danh (tự động) (Student Attendance): Hệ thống sẽ tự động trừ số ca (remain slots) của program tương ứng và thực hiện check số buổi còn lại xem có vượt quá ngưỡng không -> gửi thông báo nếu có
- Hủy điểm danh (cancel Student Attendance): Sau khi hủy điểm danh sẽ hoàn tác lại remain slots của học viên
