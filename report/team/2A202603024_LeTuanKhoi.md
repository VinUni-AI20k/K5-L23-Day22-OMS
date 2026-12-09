# Báo cáo cá nhân Day 22 OMS — Lê Tuấn Khôi

## Phần việc phụ trách

- OMS: `d22_wa01.jpg`–`d22_wa05.jpg`.
- Pose: `d22_wa01.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`, `d22_wa05.jpg`.

## Đóng góp và kiểm chéo

- Đã tạo hai task cá nhân trên CVAT local. Người phụ trách đã review và sửa box OMS trên task #55.
- Theo phản hồi Quang, đã mở rộng box `wa02`, kiểm và bỏ cờ `occluded` hai người `wa03`, gỡ skeleton S3 ngoài scope và sửa các điểm tai/mắt được nêu. Box `child_seat` S3 `wa05` đã được bổ sung và người phụ trách xác nhận seat.
- Các vị trí tai bị che là vị trí suy ra; nhờ Quang kiểm lại tọa độ, biên box `wa05` và xác nhận các thay đổi trong `qc/review_log.csv`.

## Bằng chứng

- CVAT local: task OMS #55 và pose #56.
- Bản xuất trước và sau chỉnh sửa lần lượt ở `exports/personal/2A202603024/` và `exports/personal/2A202603024/after/`; đã bỏ metadata CVAT và chưa phải bốn XML nộp của nhóm.
- Checker bản mới: 5 ảnh, 7 box, 3 skeleton, 0 ERROR, 1 REVIEW (`R_PENDING` ở `d22_wa04.jpg`). Kết quả này không xác nhận vị trí box hoặc điểm pose.
