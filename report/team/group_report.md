# Báo cáo nhóm Day 22 OMS — trạng thái review

> Bản tạm thời của Reviewer. Chưa đủ tệp và thành viên để xem đây là hồ sơ bàn giao cuối. Kết luận hiện tại: **Hold**.

## Seat map và bộ dữ liệu

Nhóm T012 làm gói `class-a`, L2A ca sáng, gồm 20 ảnh `d22_wa01.jpg`–`d22_wa20.jpg`; danh sách pose-required gồm wa01, wa03, wa04, wa05, wa08, wa09, wa13 và wa20. `work/images.jsonl` có 20 ảnh split=work cùng 10 ảnh demo/calibration. Seat map trong repo có S3 bên trái, S4 ở giữa, S5 bên phải; S1/S2 không nằm trong vùng quan sát.

JPEG gốc được cài từ pack lớp và khớp manifest/checksum đủ 20 ảnh. Ảnh, zip và prelabel được giữ ngoài các tệp Git được theo dõi. Bản `data/prelabels/work_noisy.xml` chỉ là prelabel khởi tạo cho wa11–wa20, có lỗi có chủ ý và không phải bản nộp.

## Before/after và ca khó

Chưa có `exports/before/` hoặc `exports/after/` cho cả nhóm, nên chưa thể so sánh hai lượt gán độc lập hoặc xác nhận bản sau review. Các kết quả hiện có chỉ thuộc XML cá nhân:

- Khôi, wa01–wa05: before có 5 ảnh, 6 box, 3 skeleton, 0 ERROR, 1 REVIEW; after có 5 ảnh, 6 box, 4 skeleton, 0 ERROR, 1 REVIEW (`R_PENDING` wa04). OMS trước/sau giống nhau; skeleton mới ở wa03 S3 là `OUT_OF_SCOPE` vì không có mốc đầu visible/occluded. Đã yêu cầu gỡ skeleton này, sửa các trạng thái keypoint wa01/wa03 S5/wa04, xem lại cờ `occluded` wa03, mở rộng box wa02 tới phần tay thấy ở mép ảnh và thêm `child_seat` trống S3 ở wa05.
- Giang: XML cá nhân có 7 ảnh, 9 box, 5 skeleton, 0 ERROR, 1 REVIEW (`R_PENDING` wa08). Ảnh xác nhận child_seat trống và person S5 ở wa09; hai item tách riêng ở wa10. Ảnh wa13 có trẻ sơ sinh trong child_seat S3, wa20 có trẻ trong child_seat S5; prelabel thiếu person ở cả hai nên OMS cuối phải có person cùng seat với pose.
- Checker riêng prelabel wa11–wa20: 10 ảnh, 19 box, 3 ERROR và 1 REVIEW. Lỗi gồm seat S1 không hợp lệ ở wa11, thiếu thuộc tính belt ở wa12 và wa19, cùng box person trùng ở wa14. Đối chiếu ảnh còn thấy person S5 chưa có box ở wa11; cần kiểm age/can_review wa12 và wa15; thiếu person child ở wa17 và wa18; túi xách S3 bị gán class person ở wa19; trẻ S5 thiếu person ở wa20. Các mục này được ghi open trong `qc/review_log.csv`, chờ OMS cuối.
- wa08 trẻ S3 được xác nhận là child và `can_review=true`; belt/harness chưa đủ căn cứ để chốt. Checker `R_PENDING` là mục cần reviewer xác nhận, không phải ERROR.

Các kiểm tra cấu trúc không xác nhận độ chính xác tọa độ pose. Các phát hiện chưa được đóng là yêu cầu sửa/đối chiếu, không phải bằng chứng bản cuối đã được sửa.

## QC và quyết định bàn giao

`qc/review_log.csv` có 21 mục: 17 open, 2 confirmed và 2 ignored. Các trạng thái confirmed/ignored chỉ áp dụng đúng nhận định từng dòng; không có nghĩa toàn bộ ảnh hoặc XML nhóm đã đạt. `qc/qc_form.csv` có đủ 8 câu và bằng chứng; cả 8 câu trả lời là `no` theo trạng thái hiện tại, vì đã thấy lỗi cụ thể và chưa có XML nhóm cuối để xác nhận đạt. Cần cập nhật lại sau khi sửa và review bản cuối.

Đề xuất hiện tại là **Hold**. Chưa có đủ hai lượt OMS/pose của nhóm, bốn XML before/after, roster đủ 4–5 thành viên hoặc kết quả gold của Coach. Vì vậy chưa thể tính tỷ lệ lỗi gold hoặc đề xuất Release/Rework theo điểm. Reviewer: `quangts2531`.

## Phân công và lệnh chạy lại

`TEAM.md` hiện ghi Khôi (OMS wa01–wa05; pose wa01/wa03/wa04/wa05) và Giang (OMS wa06–wa10; pose wa08/wa09/wa13/wa20), tổng cộng 2 thành viên. README giao `viewer1102` sửa OMS wa11–wa20, nhưng TEAM.md chưa có tên/MSSV để xác nhận vai trò này; cần bổ sung roster 4–5 thành viên và các tệp bàn giao còn thiếu trước khi chốt phân công.

Khi nhận đủ XML nhóm, chạy từ thư mục gốc repo:

```bash
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```

`verify-submission` đã được gọi nhưng dừng ở thiếu `exports/after/oms.xml`; vì chưa có XML nhóm nên `strip-metadata` chưa chạy. Bộ kiểm riêng của repo xác nhận CSV QC và review log đúng schema. Không chạy metrics khi chưa được Coach cung cấp gold riêng.
