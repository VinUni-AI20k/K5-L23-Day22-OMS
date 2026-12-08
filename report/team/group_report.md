# Báo cáo nhóm Day 22 OMS — trạng thái review

> Bản tạm thời của Reviewer. Chưa đủ tệp và thành viên để xem đây là hồ sơ bàn giao cuối. Kết luận hiện tại: **Hold**.

## Seat map và bộ dữ liệu

Nhóm T012 làm gói `class-a`, L2A ca sáng, gồm 20 ảnh `d22_wa01.jpg`–`d22_wa20.jpg`; danh sách pose-required gồm wa01, wa03, wa04, wa05, wa08, wa09, wa13 và wa20. `work/images.jsonl` có 20 ảnh split=work cùng 10 ảnh demo/calibration. Seat map trong repo có S3 bên trái, S4 ở giữa, S5 bên phải; S1/S2 không nằm trong vùng quan sát.

JPEG gốc được cài từ pack lớp và khớp manifest/checksum đủ 20 ảnh. Ảnh, zip và prelabel được giữ ngoài các tệp Git được theo dõi. Bản `data/prelabels/work_noisy.xml` chỉ là prelabel khởi tạo cho wa11–wa20, có lỗi có chủ ý và không phải bản nộp.

## Before/after và ca khó

Chưa có `exports/before/` hoặc `exports/after/` cho cả nhóm nên chưa thể xác nhận bản sau review. Ngoài XML Khôi/Giang, nhánh hiện có handoff độc lập OMS/pose của Mạnh và OMS wa11–wa20 của Bùi Thị Thường (`viewer1102`), cùng báo cáo cá nhân của cả hai. Reviewer đã chạy checker và kiểm ảnh các nguồn này; kết quả như sau:

- Khôi, wa01–wa05: OMS before 5 ảnh/6 box, after 5 ảnh/7 box; cả hai 0 ERROR/1 REVIEW (`R_PENDING` wa04). Bản after có box nháp child_seat S3 wa05, cần QC xác nhận biên/seat. Pose before có 4 frame/3 skeleton, after có 4 frame/4 skeleton, đều 0 ERROR/0 REVIEW; thêm skeleton wa03 S3 nhưng `OUT_OF_SCOPE` vì cả ID 1–5 outside. Đã yêu cầu gỡ skeleton này, sửa tai wa01/wa04 và mắt/tai wa03 S5, xem lại `occluded` wa03 và mở rộng box wa02 tới phần tay ở mép ảnh.
- Giang: OMS cá nhân có 5 ảnh/9 box/0 ERROR/1 REVIEW (`R_PENDING` wa08); pose có 4 frame/5 skeleton/0 ERROR/0 REVIEW, cả 5 skeleton IN_SCOPE. Ảnh xác nhận child_seat trống và person S5 ở wa09; hai item tách riêng ở wa10. Ảnh wa13 có trẻ sơ sinh trong child_seat S3, wa20 có trẻ trong child_seat S5; noisy prelabel OMS thiếu person ở cả hai nên OMS cuối phải có person cùng seat với pose.
- Checker riêng prelabel wa11–wa20: 10 ảnh, 19 box, 3 ERROR và 1 REVIEW. Lỗi gồm seat S1 không hợp lệ ở wa11, thiếu thuộc tính belt ở wa12 và wa19, cùng box person trùng ở wa14.
- OMS độc lập Mạnh: 5 ảnh/14 box/0 ERROR/4 REVIEW (`R_PENDING` wa08, wa13, wa15, wa17); pose: 3 ảnh/4 skeleton/0 ERROR/0 REVIEW. Reviewer kiểm ảnh xác nhận Mạnh sửa wa11 thành person S3/S5 (S5 belt=unknown), thêm person child wa13 S3 và wa17 S3, đồng thời chuyển wa15 sang child/can_review=true và thêm child_seat S5. Đây là nội dung trong lượt độc lập; chưa có OMS lượt đầu cho wa11/13/15/17 để so sánh, cũng chưa có XML nhóm cuối để xác nhận đã ghép.
- OMS Bùi (`viewer1102`): 10 ảnh/24 box/0 ERROR/6 REVIEW (`R_PENDING` wa12/13/15/17/18/20). So trực tiếp với Mạnh ở wa11/13/15/17: box wa13/15/17 có thuộc tính trùng; wa11 S5 khác belt (`not_fastened` ở Bùi, `unknown` ở Mạnh). Wa12 có person adult S3 với `can_review=true`, cần Bùi xác nhận. Handoff Bùi có person cùng seat với pose ở wa13 S3/wa20 S5; chưa có XML nhóm cuối để xác nhận ghép.
- So sánh OMS trực tiếp ở wa08: person child S3 và adult S5 có box gần trùng giữa Giang/Mạnh; cờ `occluded` của adult S5 khác nhau (1/0), reviewer nghiêng về 0. `R_PENDING` cho trẻ là cảnh báo dự kiến do `can_review=true`; belt/harness chưa đủ căn cứ chốt.
- Pose độc lập được so sánh trực tiếp với Giang tại wa08/13/20. Bất đồng về trạng thái/điểm wa08 S3 IDs 1,2,7,12; wa08 S5 IDs 6,7,12,13; wa13 S3 ID 12; wa20 S5 ID 13 đã ghi riêng trong log, cần người gán chốt trước khi ghép.
- Các lỗi prelabel wa12 (`E_SCHEMA` thiếu belt), wa14 (`R_DUP_SEAT`), wa19 (`E_SCHEMA` thiếu belt/class túi sai) vẫn cần xác nhận trên bản nhóm. Handoff Bùi đã có person ở wa18 S3 và wa20 S5, nhưng chưa có OMS nhóm cuối để xác nhận các sửa đã được ghép. Những mục open ghi bằng chứng và việc cần làm trong `qc/review_log.csv`.

Các kiểm tra cấu trúc không xác nhận độ chính xác tọa độ pose. Các phát hiện chưa được đóng là yêu cầu sửa/đối chiếu, không phải bằng chứng bản cuối đã được sửa.

Theo `docs/DECISIONS.md`, ảnh là ảnh render SVIRO, không phải trẻ thật; belt chưa được adjudicate theo gold từng ảnh và pose gold không bao phủ đủ cả 17 điểm. Vì repo không có gold class-a cho học viên, báo cáo này không đưa ra `n_bad`, `n`, tỷ lệ lỗi hoặc accuracy.

## QC và quyết định bàn giao

`qc/review_log.csv` có 38 mục: 29 open, 7 confirmed và 2 ignored (33 dòng Reviewer và 5 ghi nhận handoff của Giang). Các trạng thái confirmed/ignored chỉ áp dụng đúng nhận định từng dòng; không có nghĩa XML nhóm đã đạt. `qc/qc_form.csv` có đủ 8 câu và bằng chứng; cả 8 câu trả lời vẫn là `no` vì chưa có XML nhóm cuối. Cần cập nhật lại sau khi sửa và review bản cuối.

Đề xuất hiện tại là **Hold**. `TEAM.md` có 5 thành viên và báo cáo cá nhân tương ứng, nhưng chưa có XML nhóm before/after hoặc kết quả gold của Coach. Vì vậy chưa thể tính tỷ lệ lỗi gold hoặc đề xuất Release/Rework theo điểm. Reviewer: `quangts2531`.

## Phân công và lệnh chạy lại

`TEAM.md` hiện ghi Khôi, Giang, Mạnh (MSSV 2A202603079), Bùi Thị Thường (MSSV 2A202603136, GitHub `viewer1102`) và Nguyễn Việt Quang (MSSV 2A202603056, GitHub `quangts2531`), tổng cộng 5 thành viên; báo cáo cá nhân của cả năm đã có. Phân công và handoff Bùi wa11–wa20 đã được ghi nhận; vẫn thiếu XML OMS/pose nhóm before/after để chốt kết quả chung.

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
