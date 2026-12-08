# Báo cáo cá nhân Day 22 OMS — Lê Tuấn Khôi

## Phần việc phụ trách

- OMS: `d22_wa01.jpg`–`d22_wa05.jpg`.
- Pose: `d22_wa01.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`, `d22_wa05.jpg`.

## Đóng góp và kiểm chéo

- Đã tạo hai task cá nhân trên CVAT local. Người phụ trách đã review và sửa box OMS trên task #55.
- Người phụ trách xác nhận `wa05` không có đối tượng cần gán. Đã kiểm và sửa pose; task #56 hiện có 4 skeleton, gồm cả người bên trái `wa03`.
- Reviewer `quangts2531` đã kiểm trực tiếp ảnh wa01–wa05. Kết quả và trạng thái từng mục ở `qc/review_log.csv`; các yêu cầu sửa cụ thể được tóm tắt bên dưới.

## Bằng chứng

- CVAT local: task OMS #55 và pose #56.
- Bản xuất trước và sau chỉnh sửa lần lượt ở `exports/personal/2A202603024/` và `exports/personal/2A202603024/after/`; đã bỏ metadata CVAT và chưa phải bốn XML nộp của nhóm.
- Checker bản mới: 5 ảnh, 6 box, 4 skeleton, 0 ERROR, 1 REVIEW (`R_PENDING` ở `d22_wa04.jpg`). Kết quả này không xác nhận vị trí các điểm pose.

## Phản hồi kiểm chéo của Reviewer

Reviewer đã xem ảnh gốc và đối chiếu với XML cá nhân. Đây là các yêu cầu cần Khôi sửa/đối chiếu; chưa được xác nhận trên bản cập nhật:

- **wa01:** OMS không có bất đồng cần sửa. Pose: ID 4–5 (tai) đang `outside` dù đầu còn trong ảnh; đổi trạng thái theo vị trí tai bị tóc che.
- **wa02:** box person S5 kết thúc tại `xbr=948`, trong khi bàn tay còn thấy tới mép ảnh `x=960`; mở rộng box tới phần nhìn thấy.
- **wa03:** giữ box OMS cho người S3 dù không đủ scope pose; gỡ skeleton S3 vì đầu bị cắt khỏi mép ảnh và các ID 1–5 đều `outside`. Với person S3/S5, xem lại `occluded=1` vì bị cắt bởi mép ảnh không tự nó có nghĩa là occluded. Pose S5 có đầu trong ảnh nhưng ID 2–5 đang `outside`; gán lại trạng thái/điểm mắt và tai theo ảnh.
- **wa04:** person child và child_seat cùng S3 phù hợp; giữ `can_review=true`, vì vậy `R_PENDING` là cảnh báo đã dự kiến. Pose ID 4–5 là tai bị đệm ghế che, không nên để `outside` nếu còn suy được vị trí.
- **wa05:** ảnh tối nhưng kiểm tra tăng sáng thấy child_seat trống tại S3; OMS hiện thiếu box `child_seat`. Không thấy person; không cần skeleton.

Các mục này đang open trong review log cho tới khi có XML sau sửa và Reviewer kiểm lại.
