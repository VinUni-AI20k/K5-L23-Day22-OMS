# Báo cáo cá nhân Day 22 OMS — Lê Tuấn Khôi

## Phần việc phụ trách

- OMS: `d22_wa01.jpg`–`d22_wa05.jpg`.
- Pose: `d22_wa01.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`, `d22_wa05.jpg`.

## Đóng góp và kiểm chéo

- Đã tạo hai task cá nhân trên CVAT local. Người phụ trách đã review và sửa box OMS trên task #55.
- Theo phản hồi Quang, đã mở rộng box `wa02`, kiểm và bỏ cờ `occluded` hai người `wa03`, gỡ skeleton S3 ngoài scope và sửa các điểm tai/mắt được nêu. Box `child_seat` S3 `wa05` đã được bổ sung và người phụ trách xác nhận seat.
- Các vị trí tai bị che là vị trí suy ra. Sau khi Khôi cập nhật PR #8, Reviewer đã kiểm overlay các điểm pose và OMS wa02/wa03; box wa05 vẫn mở để xác nhận rõ hơn biên trong ảnh tối.
- Khôi xác nhận biên box và seat S3 ở `wa05` không cần sửa; giữ bản OMS after hiện có. Reviewer cần chốt trạng thái QC.
- Sau đó Khôi bổ sung box `person` child S3 và skeleton ở `wa05` trong CVAT; box có `belt=unknown` và `can_review=true`. XML after cá nhân và nhóm đã được cập nhật. Skeleton có 4 điểm visible và mốc đầu occluded nên `UNCERTAIN_SCOPE`; Quang cần quyết định scope và kiểm tọa độ.
- Reviewer `quangts2531` đã đối chiếu bản cập nhật với ảnh wa01–wa05 và ghi trạng thái theo từng yêu cầu trong `qc/review_log.csv`. Các thay đổi đã kiểm được đánh dấu `fixed`; wa05 vẫn open.

## Bằng chứng

- CVAT local: task OMS #55 và pose #56.
- Bản xuất trước và sau chỉnh sửa lần lượt ở `exports/personal/2A202603024/` và `exports/personal/2A202603024/after/`; đã bỏ metadata CVAT và chưa phải bốn XML nộp của nhóm.
- Checker cá nhân sau bổ sung: 5 ảnh, 8 box, 4 skeleton, 0 ERROR, 3 REVIEW. Checker không thay cho kiểm tra vị trí bằng ảnh hay xác định scope pose.

## Phản hồi kiểm chéo của Reviewer

Reviewer đã xem ảnh gốc và đối chiếu với XML cá nhân sau cập nhật Khôi trong PR #8 (merge commit `ac2d054`). Trạng thái các thay đổi đã được cập nhật vào review log:

- **wa01:** ID 4–5 của pose được đặt ở vùng tai bị tóc che với trạng thái `occluded`; Reviewer kiểm overlay và xác nhận phù hợp. OMS không có bất đồng cần sửa.
- **wa02:** box person S5 đã mở rộng từ `xbr=948` tới `xbr=960`; Reviewer kiểm ảnh xác nhận bàn tay còn thấy ở mép ảnh được bao gồm.
- **wa03:** `occluded=0` đã đặt cho hai person OMS S3/S5. Skeleton S3 đã gỡ vì đầu bị cắt khỏi mép trái và ID 1–5 outside. Pose S5 đã sửa mắt IDs 2–3 thành `visible` và tai IDs 4–5 thành `occluded`; Reviewer kiểm overlay và xác nhận phù hợp.
- **wa04:** pose tai IDs 4–5 đã đặt `occluded` tại vị trí còn suy được; Reviewer kiểm overlay và xác nhận phù hợp. `R_PENDING` còn lại là cảnh báo OMS dự kiến do `can_review=true`.
- **wa05:** Reviewer trước đó nhận định child_seat S3 trống và giữ biên box open vì ảnh tối; Khôi sau đó bổ sung person child S3. Cần Quang đối chiếu lại người, biên ghế và scope pose trên ảnh.

Các mục wa01–wa04 nêu trên được đánh dấu `fixed` riêng trong review log. Mục wa05 vẫn open để Reviewer chốt; box S3 đã có trong XML OMS after của nhóm.
