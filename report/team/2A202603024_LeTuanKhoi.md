# Báo cáo cá nhân Day 22 OMS — Lê Tuấn Khôi

## Phần việc phụ trách

- OMS: `d22_wa01.jpg`–`d22_wa05.jpg`.
- Pose: `d22_wa01.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`, `d22_wa05.jpg`.

## Đóng góp và kiểm chéo

- Đã tạo hai task cá nhân trên CVAT local. Người phụ trách đã review và sửa box OMS trên task #55.
- `wa05` rất tối và hiện không có box; người phụ trách nhận định không có đối tượng, nhưng đã ghi review để xác minh vùng tối. Task pose #56 có skeleton nháp cho `wa01`, `wa03`, `wa04`, cần kiểm từng điểm và scope người bên trái `wa03`.
- Chưa có kết quả kiểm chéo của reviewer; các mục cần xác minh được ghi trong `qc/review_log.csv`.

## Bằng chứng

- CVAT local: task OMS #55 và pose #56.
- Bản xuất cá nhân tạm trong `exports/personal/2A202603024/` đã bỏ metadata CVAT; chưa phải bốn XML nộp của nhóm.
- Checker cá nhân: 5 ảnh, 6 box, 3 skeleton, 0 ERROR, 1 REVIEW (`R_PENDING` ở `d22_wa04.jpg`). Kết quả này không xác nhận vị trí các điểm pose.
