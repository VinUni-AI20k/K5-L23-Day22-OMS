# Báo cáo cuối cùng của Reviewer — Day 22 OMS (Hold)

> Báo cáo trạng thái hiện tại; chưa xác nhận gói sẵn sàng Release. Đề xuất **Hold**: còn các mục belt/harness, mismatch belt wa11 và cần Reviewer kiểm person/scope pose mới bổ sung ở wa05.

## Phạm vi và dữ liệu

Nhóm T012 làm gói `class-a`, L2A ca sáng, gồm 20 ảnh `d22_wa01.jpg`–`d22_wa20.jpg`. Pose-required gồm wa01, wa03, wa04, wa05, wa08, wa09, wa13 và wa20. `work/images.jsonl` có 20 ảnh split=work cùng 10 ảnh demo/calibration. Seat map hàng sau có S3 bên trái, S4 ở giữa, S5 bên phải; S1/S2 không nằm trong vùng quan sát.

JPEG gốc được cài từ pack lớp và khớp manifest/checksum đủ 20 ảnh. Ảnh, zip và prelabel được giữ ngoài các tệp Git được theo dõi. `data/prelabels/work_noisy.xml` là prelabel wa11–wa20, không phải bản nộp.

## Bản nhóm before và after

Commit `6037185` bổ sung `exports/before/oms.xml` (20 ảnh/39 box) và `exports/before/pose.xml` (8 ảnh/8 skeleton). Commit `3a5c5b5` bổ sung `exports/after/oms.xml` và `exports/after/pose.xml`. Toàn bộ bốn XML đúng phạm vi và không có ERROR từ checker.

| Bộ kiểm tra | Before | After |
|---|---:|---:|
| OMS | 20 ảnh, 39 box, 0 ERROR, 8 REVIEW | 20 ảnh, 41 box, 0 ERROR, 9 REVIEW |
| Pose | 8 ảnh, 8 skeleton, 0 ERROR, 0 REVIEW | 8 ảnh, 9 skeleton, 0 ERROR, 1 REVIEW |

OMS after thêm child_seat và person child S3 ở wa05; pose after thêm skeleton cho người này. Các thay đổi khác so với before: person wa02 mở box đến `xbr=960`; person wa03 S3/S5 và adult S5 wa08 chuyển `occluded=0`. Commit `4a6bd3e` của Giang đổi child S3 wa08 ID1 thành `(268,324) occluded`; các ID1/2/7/12 trong pose nhóm hiện theo kết quả review.

Tám skeleton trước đó đã được Reviewer đối chiếu với box cùng ảnh/seat. Skeleton wa05 mới bổ sung cùng seat S3 với box person; còn cần Reviewer xác nhận người, tọa độ và scope. `verify-submission` kiểm tra cấu trúc/schema và liên kết pose-person, không thay cho kiểm tra bằng mắt.

## Các kiểm tra và quyết định theo ảnh

- **wa05:** Reviewer đã chấp nhận biên box child_seat S3 `(0,365)-(384,639)` theo xác nhận của Khôi. Sau lượt review đó Khôi bổ sung person child S3 và skeleton; skeleton có 4 điểm visible và mốc đầu occluded (`UNCERTAIN_SCOPE`). Cần Reviewer kiểm lại nhận định trước đó và quyết định scope.
- **wa08 child S3 belt:** Giang đối chiếu ghế booster xanh trống ở d22_d03/d22_wa16: mẫu ghế không có harness tích hợp. Trên wa08, dây 3 điểm rủ sau ghế và vùng vai-ngực của trẻ nhìn rõ nhưng không có dây chéo. Reviewer kiểm ảnh/crop theo GUIDELINE và confirmed `belt=not_fastened`, khớp OMS after; `can_review=true` giữ nguyên.
- **wa08 child S3 pose:** crop xác nhận đầu cúi và tóc che vùng mắt; Giang và Mạnh đồng thuận IDs1/2 là `occluded`. Reviewer confirmed ID1 `(268,324)`, ID2 `(281,312)`, cùng ID7 `occluded` và ID12 `visible`; after pose đã tích hợp. Skeleton vẫn IN_SCOPE.
- **Handoff after của Giang:** OMS checker 5 ảnh/9 box/0 ERROR/1 REVIEW (`R_PENDING` wa08); pose checker 4 ảnh/5 skeleton/0 ERROR/0 REVIEW, 5/5 IN_SCOPE.
- **wa02/wa03/wa08 adult:** các cập nhật box/occluded được kiểm bằng ảnh; OMS after giữ các giá trị đã xác nhận.
- **wa12:** OMS after có adult S3 (`can_review=true`, `belt=unknown`) và item S5. Quyết định `can_review=true` được giữ; `R_PENDING` là REVIEW dự kiến.
- **wa13/wa20:** person child S3/S5 và skeleton cùng ảnh/seat đều có trong after. Person/seat và các keypoint pose đã review; wa13 ID12 và wa20 ID13 được chấp nhận là `occluded` theo overlay.
- **wa14/wa19:** noisy prelabel có person trùng ở wa14 và phân loại sai túi S3 ở wa19. OMS after đã giữ một person wa14 và item wa19; Reviewer xác nhận qua handoff/ảnh. Belt của person S5 wa19 vẫn chưa đủ căn cứ.
- **wa11:** Reviewer adjudicate belt S5 là `unknown` theo ảnh/GUIDELINE vì mặt trước ngực và đường dây vai–hông bị khuất; `can_review=false` được giữ. Tuy nhiên `exports/after/oms.xml` hiện vẫn ghi `belt=not_fastened`. Đây là mismatch duy nhất giữa quyết định reviewer và nội dung after đã xác định; chưa sửa XML theo chỉ đạo không thay đổi OMS.
- **Các belt/harness còn mở:** wa13, wa15, wa17, wa18, wa19 và wa20. Handoff ghi `not_fastened`, nhưng bằng chứng ảnh hiện có chưa đủ để Reviewer xác nhận trạng thái dây. Không suy trạng thái belt từ `occluded`.

Checker noisy prelabel wa11–wa20 báo 10 ảnh/19 box, 3 ERROR và 1 REVIEW: wa11 `E_SEAT_LAYOUT`, wa12/wa19 thiếu belt (`E_SCHEMA`), wa14 `R_DUP_SEAT`. Đây là lỗi prelabel, không phải lỗi của OMS after.

## Phiếu QC và review log

`qc/review_log.csv` có 45 dòng dữ liệu: 8 open, 6 fixed, 29 confirmed và 2 ignored. Các mục open gồm belt/harness wa13/wa15/wa17/wa18/wa19/wa20, áp dụng quyết định belt wa11 và kiểm person/scope pose mới ở wa05.

`qc/qc_form.csv` có đủ 8 câu và bằng chứng; các câu trả lời của Reviewer được ghi trước khi bổ sung person/pose wa05 và cần được kiểm lại theo bản hiện tại. Mục 5 về belt đang là `no` vì mismatch wa11 và các ca belt/harness chưa đủ căn cứ.

## Kết luận và đầu vào còn thiếu

Đề xuất **Hold**. Để đóng review cần:

1. Reviewer đã chốt belt S5 wa11 là `unknown`, nhưng giữ nguyên OMS after theo chỉ đạo không thay đổi OMS. Vì vậy mismatch được ghi nhận và QC vẫn Hold; không tự sửa XML trong báo cáo này.
2. Căn cứ ảnh đủ rõ hoặc adjudication có lý do theo GUIDELINE cho belt/harness wa13/wa15/wa17/wa18/wa19/wa20.
3. Reviewer kiểm person mới và `UNCERTAIN_SCOPE` của pose wa05 trước khi chốt QC.
4. Coach cung cấp gold class-a nếu cần tính `n_bad`, `n`, tỷ lệ lỗi hoặc quyết định Release/Rework theo ngưỡng. Repo hiện không có gold class-a nên báo cáo không tự đưa số.
5. Kiểm tra ảnh nguồn và quyền thành viên bằng phiên CVAT đã xác thực.

## Thành viên và kết quả kiểm tra

`TEAM.md` ghi Khôi, Giang, Mạnh (2A202603079), Bùi Thị Thường (2A202603136, GitHub `viewer1102`) và Nguyễn Việt Quang (2A202603056, GitHub `quangts2531`). Báo cáo cá nhân của cả năm thành viên có trong `report/team/`.

`verify-submission` trả về: cấu trúc và final annotation schema hợp lệ; pose coverage, QC evidence và reports cần review. Đây không phải xác nhận Release. Không chạy metrics khi chưa có gold.

Commit `4a6bd3e` cập nhật handoff OMS/pose after của Giang và tích hợp thay đổi pose wa08 vào `exports/after/pose.xml`. Reviewer đã xem lại ảnh/crop và đóng hai dòng QC wa08 tương ứng; OMS wa08 đã khớp quyết định belt, không cần sửa. Sau cập nhật, pose after checker vẫn 8 ảnh/8 skeleton/0 ERROR/0 REVIEW; compare pose và `verify-submission` đã chạy lại.

Các lệnh đã dùng từ thư mục gốc repo:

```bash
python -m oms_lab normalize --input exports/before/oms.xml --manifest work/images.jsonl --out work/group-before-oms
python -m oms_lab check --input work/group-before-oms --out reports/group-before-oms --config config/lab.yaml
python -m oms_lab normalize --input exports/before/pose.xml --manifest work/images.jsonl --out work/group-before-pose
python -m oms_lab check --input work/group-before-pose --out reports/group-before-pose --config config/lab.yaml
python -m oms_lab normalize --input exports/after/oms.xml --manifest work/images.jsonl --out work/group-after-oms
python -m oms_lab check --input work/group-after-oms --out reports/group-after-oms --config config/lab.yaml
python -m oms_lab normalize --input exports/after/pose.xml --manifest work/images.jsonl --out work/group-after-pose
python -m oms_lab check --input work/group-after-pose --out reports/group-after-pose --config config/lab.yaml
python -m oms_lab compare --before reports/group-before-oms --after reports/group-after-oms --out reports/group-compare-oms
python -m oms_lab compare --before reports/group-before-pose --after reports/group-after-pose --out reports/group-compare-pose
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```

Reviewer: `quangts2531`.
