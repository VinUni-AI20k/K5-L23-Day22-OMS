# Báo cáo cá nhân Day 22 OMS — Lê Tuấn Khôi

## Phần việc phụ trách

- OMS: `d22_wa01.jpg`–`d22_wa05.jpg`.
- Pose: `d22_wa01.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`, `d22_wa05.jpg`.

## Đóng góp và kiểm chéo

- Đã tạo hai task cá nhân trên CVAT local. Người phụ trách đã review và sửa box OMS trên task #55.
- Người phụ trách xác nhận `wa05` không có đối tượng cần gán. Đã kiểm và sửa pose; task #56 hiện có 4 skeleton, gồm cả người bên trái `wa03`.
- Chưa có kết quả kiểm chéo của reviewer; các mục cần xác minh được ghi trong `qc/review_log.csv`.

## Bằng chứng

- CVAT local: task OMS #55 và pose #56.
- Bản xuất trước và sau chỉnh sửa lần lượt ở `exports/personal/2A202603024/` và `exports/personal/2A202603024/after/`; đã bỏ metadata CVAT và chưa phải bốn XML nộp của nhóm.
- Checker bản mới: 5 ảnh, 6 box, 4 skeleton, 0 ERROR, 1 REVIEW (`R_PENDING` ở `d22_wa04.jpg`). Kết quả này không xác nhận vị trí các điểm pose.
