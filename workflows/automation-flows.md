# Quy trình Tự động hóa

## Tổng quan

Tài liệu này mô tả các quy trình tự động trong hệ thống quản lý học viên.

---

## 1. Quy trình Đăng ký Chương trình

```
[Tạo học viên] 
    ↓
[Gán vào Program] 
    ↓
[Student Resources tự động tạo]
    └─ Program: <tên program>
    └─ Remain Slots: 0
```

**Kết quả:** Học viên được đăng ký với số ca ban đầu = 0

---

## 2. Quy trình Nộp Học phí

```
[Tạo Fee]
    ↓
[Submit Fee] 
    ↓
[Tự động cập nhật remain_slots]
    └─ remain_slots += fee.slots
```

**Lưu ý quan trọng:**

- Số ca cập nhật ngay sau Submit Fee
- KHÔNG phụ thuộc vào Payment Entry

---

## 3. Quy trình Hủy Học phí

```
[Chọn Fee]
    ↓
[Cancel Fee]
    ↓
[Tự động hoàn tác remain_slots]
    └─ remain_slots -= fee.slots
```

---

## 4. Quy trình Điểm danh

```
[Mở Course Schedule]
    ↓
[Tick Attendance cho học viên]
    ↓
[Submit buổi học]
    ↓
[Tự động tạo Student Attendance]
    ↓
[Tự động trừ remain_slots]
    └─ remain_slots -= 1
    ↓
[Kiểm tra ngưỡng]
    ├─ Nếu < ngưỡng → [Gửi thông báo]
    └─ Nếu >= ngưỡng → [Không làm gì]
```

---

## 5. Quy trình Hủy Điểm danh

```
[Chọn Student Attendance]
    ↓
[Cancel Attendance]
    ↓
[Tự động hoàn tác remain_slots]
    └─ remain_slots += 1
```

---

## Sơ đồ Tổng quan: Luồng Số ca (Slots)

```
                     ┌─────────────────┐
                     │  Tạo học viên   │
                     └────────┬────────┘
                              │
                     ┌────────▼────────┐
                     │  Gán Program    │
                     │ (slots = 0)     │
                     └────────┬────────┘
                              │
         ┌────────────────────┼────────────────────┐
         │                    │                    │
    ┌────▼─────┐       ┌──────▼──────┐     ┌──────▼──────┐
    │ Submit   │       │   Cancel    │     │   Điểm      │
    │   Fee    │       │    Fee      │     │   danh      │
    │ (+slots) │       │  (-slots)   │     │  (-slots)   │
    └────┬─────┘       └──────┬──────┘     └──────┬──────┘
         │                    │                    │
         │                    │              ┌─────▼──────┐
         │                    │              │  Kiểm tra  │
         │                    │              │  ngưỡng    │
         │                    │              └─────┬──────┘
         │                    │                    │
         │                    │              ┌─────▼──────┐
         │                    │              │    Gửi     │
         │                    │              │  thông báo │
         └────────────────────┴──────────────┴────────────┘
                              │
                     ┌────────▼────────┐
                     │  remain_slots   │
                     │   (cập nhật)    │
                     └─────────────────┘
```

---

## Các điểm tự động hóa chính

| Hành động              | Tự động hóa                        | Phụ thuộc                      |
| ------------------------- | -------------------------------------- | -------------------------------- |
| Gán Program              | Tạo Student Resources (slots=0)       | Student đã tồn tại           |
| Submit Fee                | Cập nhật remain_slots                | Không phụ thuộc Payment Entry |
| Cancel Fee                | Hoàn tác remain_slots                | -                                |
| Submit Course Schedule    | Tạo Student Attendance                | Có học viên được tick      |
| Tạo Student Attendance   | Trừ remain_slots + Kiểm tra ngưỡng | -                                |
| Cancel Student Attendance | Hoàn tác remain_slots                | -                                |
