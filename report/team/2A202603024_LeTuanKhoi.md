# Báo cáo cá nhân Day 22 OMS — Lê Tuấn Khôi

## Phần việc phụ trách

- OMS: `d22_wa01.jpg`–`d22_wa05.jpg`.
- Pose: `d22_wa01.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`, `d22_wa05.jpg`.

## Đóng góp và kiểm chéo

- Đã tạo hai task cá nhân trên CVAT local. Người phụ trách đã review và sửa box OMS trên task #55.
- QC phát hiện thiếu `child_seat` ở `wa05`; đã thêm box nháp S3, còn chờ QC xác nhận biên và seat. QC cũng yêu cầu sửa box `wa02`, skeleton S3 `wa03` và keypoint `wa01`, `wa03`, `wa04`; chi tiết cần xử lý được ghi trong `qc/review_log.csv`.
- Reviewer `quangts2531` đã kiểm trực tiếp ảnh wa01–wa05 và XML cá nhân. Các phát hiện, yêu cầu sửa và trạng thái hiện tại được ghi trong `qc/review_log.csv`; chưa xác nhận các yêu cầu đã được áp dụng vào bản cập nhật.

## Bằng chứng

- CVAT local: task OMS #55 và pose #56.
- Bản xuất trước và sau chỉnh sửa lần lượt ở `exports/personal/2A202603024/` và `exports/personal/2A202603024/after/`; đã bỏ metadata CVAT. Bản sau hiện cần sửa theo QC và chưa phải XML nộp của nhóm.
- Checker bản mới: 5 ảnh, 7 box, 4 skeleton, 0 ERROR, 1 REVIEW (`R_PENDING` ở `d22_wa04.jpg`). Kết quả này không xác nhận vị trí box hoặc điểm pose.

## Phản hồi kiểm chéo của Reviewer

Reviewer đã xem ảnh gốc và đối chiếu với XML cá nhân. Các mục sau vẫn cần Khôi sửa hoặc đối chiếu trên bản cập nhật:

- **wa01:** OMS không có bất đồng cần sửa. Pose: ID 4–5 (tai) còn trong khung nhưng bị tóc che; sửa trạng thái/điểm theo ảnh thay vì để `outside`.
- **wa02:** box person S5 kết thúc tại `xbr=948`, trong khi bàn tay còn thấy tới mép ảnh `x=960`; mở rộng box tới phần nhìn thấy.
- **wa03:** giữ box OMS cho người S3 dù pose không đủ scope; gỡ skeleton S3 vì đầu bị cắt khỏi mép trái và ID 1–5 đều `outside`. Với person S3/S5, xem lại `occluded=1` vì bị cắt bởi mép ảnh không tự nó có nghĩa là occluded. Pose S5 có đầu trong ảnh nhưng ID 2–5 đang `outside`; gán lại trạng thái/điểm mắt và tai theo ảnh.
- **wa04:** person child và child_seat cùng S3 phù hợp; giữ `can_review=true`, vì vậy `R_PENDING` là cảnh báo đã dự kiến. Pose ID 4–5 là tai bị đệm ghế che; sửa trạng thái theo ảnh thay vì để `outside` nếu còn suy được vị trí.
- **wa05:** ảnh tối nhưng kiểm tra tăng sáng thấy child_seat trống tại S3. Box nháp đã được thêm trong CVAT; QC cần xác nhận biên box và seat. Không thấy person; không cần skeleton.

Các mục này vẫn open trong review log cho tới khi có XML sau sửa và Reviewer kiểm lại.
