# Báo cáo cá nhân Day 22 OMS — Nguyễn Việt Quang

- Họ tên: **Nguyễn Việt Quang**
- MSSV: **2A202603056**
- GitHub: `quangts2531`
- Nhóm: T012 — L2A — ca sáng (`class-a`)
- Vai trò: Reviewer/QC
- Ngày ghi nhận: 09/12/2026
- Trạng thái: đã review nguồn cá nhân, XML nhóm before/after, checker, compare và verify; hồ sơ nhóm vẫn **Hold** vì mismatch belt wa11 và các mục QC còn mở.

## Phạm vi phụ trách

Theo phân công trong [README](../../README.md), tôi phụ trách đối chiếu các lượt gán OMS/pose, ghi nhận bất đồng, điền phiếu QC và review log, chạy checker cho các nguồn có sẵn, rồi đề xuất Release, Hold hoặc Rework.

- OMS: `d22_wa01.jpg`–`d22_wa20.jpg`.
- Pose 17 điểm: wa01, wa03, wa04, wa05, wa08, wa09, wa13 và wa20.
- Nguồn được review: XML cá nhân Khôi và Giang, handoff OMS/pose độc lập của Mạnh, handoff OMS wa11–wa20 của Bùi Thị Thường (`viewer1102`), noisy prelabel và JPEG gốc từ pack class-a.

## Công việc đã thực hiện

1. Đọc hướng dẫn, rubric, seat map, manifest và quy định nộp. Cài pack class-a, xác nhận checksum đủ 20 ảnh và xem trực tiếp ảnh gốc; không dùng noisy prelabel làm nhãn cuối.
2. Tạo [kế hoạch review/QC](../../plan.md), lập [review log](../../qc/review_log.csv) và [phiếu QC](../../qc/qc_form.csv), cập nhật báo cáo nhóm cùng các ghi nhận kiểm chéo liên quan.
3. Chạy checker cho các XML cá nhân/noisy và rà từng cảnh báo, lỗi cấu trúc cùng các bất đồng trên ảnh. Với các handoff trùng phạm vi, chuẩn hóa và so sánh box theo ảnh, lớp và seat; những khác biệt chưa thể chốt được giữ open.
4. Đối chiếu trực tiếp pose của Giang và Mạnh ở wa08/wa13/wa20, ghi ID điểm có khác trạng thái hoặc tọa độ vào review log.
5. Tiếp nhận và review handoff OMS của Bùi cho wa11–wa20. So sánh trực tiếp với Mạnh ở wa11/wa13/wa15/wa17 và ghi sai khác vào review log.
6. Kiểm XML nhóm before/after; đối chiếu đủ 20 ảnh OMS, 8 ảnh pose, checker/compare và liên kết person-pose; review cập nhật wa08 của Giang và đề xuất **Hold** vì belt wa11 chưa khớp quyết định reviewer, còn mục QC open và chưa có gold class-a từ Coach.

## Phát hiện review theo ảnh

### wa01–wa05 — phần Khôi

- **wa01:** OMS không có bất đồng cần sửa. Khôi đặt ID 4–5 ở vùng tai bị tóc che với trạng thái `occluded`; Reviewer kiểm overlay và xác nhận vị trí phù hợp.
- **wa02:** box person S5 đã mở rộng đến `xbr=960`, bao gồm bàn tay còn thấy ở mép ảnh; Reviewer kiểm overlay và xác nhận.
- **wa03:** OMS person S3/S5 đã bỏ `occluded`; Reviewer xác nhận cắt bởi mép khung không tự nó là che khuất. Skeleton S3 đã gỡ vì ID 1–5 `outside`; skeleton S5 còn lại đã sửa mắt IDs 2–3 thành `visible`, tai IDs 4–5 thành `occluded`. Reviewer kiểm overlay và xác nhận các điểm phù hợp.
- **wa04:** pose tai IDs 4–5 đã đặt `occluded` tại vị trí còn suy được; Reviewer kiểm overlay và xác nhận. `R_PENDING` còn lại là cảnh báo OMS dự kiến do `can_review=true`.
- **wa05:** ảnh tăng sáng cho thấy child_seat trống S3, không thấy person. Khôi xác nhận box (0,365)–(384,639); Reviewer chấp nhận biên/seat, kiểm thấy box trong OMS after nhóm và đóng mục. Không sửa XML.

### wa08–wa10 và pose của Giang

- **wa08 OMS:** so sánh Giang/Mạnh cho thấy box person gần trùng. Reviewer xác nhận `occluded=0` adult S5. Giang bổ sung so sánh ghế booster xanh với d22_d03/d22_wa16: ghế không có harness tích hợp, dây 3 điểm rủ sau ghế và vùng vai-ngực trẻ không có dây chéo. Ảnh gốc/crop và GUIDELINE hỗ trợ `belt=not_fastened`; OMS after nhóm đã có giá trị này. `can_review=true` giữ nguyên.
- **wa08 pose:** Mạnh và Giang đồng thuận child S3 IDs1/2 `occluded`; crop xác nhận đầu cúi và tóc che vùng mắt. Reviewer chấp nhận ID1 `(268,324)`, ID2 `(281,312)`, cùng ID7 `occluded` và ID12 `visible`. Các giá trị đã có trong `exports/after/pose.xml` sau commit `4a6bd3e`. Adult S5 IDs6/7/12/13 và IDs14–17 outside cũng đã xác nhận; skeleton vẫn IN_SCOPE.
- **wa09:** kiểm ảnh xác nhận child_seat trống S3, person S5 và skeleton S5 đạt IN_SCOPE với 6 điểm visible và ID đầu visible. Đã ghi confirmed cho nhận định này.
- **wa10:** xác nhận thùng carton S3 và balo S5 là hai item riêng, mỗi vật có box riêng; ghi confirmed.

### wa11–wa20 — noisy prelabel, Mạnh và Bùi

- Checker noisy prelabel wa11–wa20 báo 10 ảnh/19 box, 3 ERROR và 1 REVIEW: wa11 `E_SEAT_LAYOUT`, wa12/wa19 thiếu belt (`E_SCHEMA`), wa14 `R_DUP_SEAT`. Đây là kết quả của prelabel, không phải bản nộp.
- **wa11:** noisy prelabel gán seat S1 và thiếu người S5. Mạnh và Bùi đều có person S3/S5; box S3 gần trùng (IoU 0.991). Box S5 cũng gần trùng (IoU 0.985), nhưng belt khác: Mạnh `unknown`, Bùi `not_fastened`. Reviewer xem ảnh/GUIDELINE và chốt `belt=unknown` vì mặt trước ngực và đường dây vai–hông bị khuất; giữ `can_review=false`. Tuy nhiên OMS after nhóm vẫn ghi `not_fastened`; mismatch đã được ghi thành một dòng open riêng. Không sửa XML theo chỉ đạo giữ nguyên OMS.
- **wa12:** noisy prelabel thiếu belt ở S3 và gán một person S5. Handoff Bùi có person adult S3 (`belt=unknown`, `can_review=true`) cùng item S5. Ảnh tăng sáng cho thấy adult S3 và thùng carton S5. OMS after nhóm giữ đúng adult S3, `can_review=true`, belt `unknown` và item S5; `R_PENDING` là cảnh báo dự kiến.
- **wa13:** Bùi và Mạnh đều có person child S3, child_seat S3 và item S5. IoU tương ứng 0.988, 0.929 và 0.806; thuộc tính trùng. Pose S3 IN_SCOPE; Reviewer chấp nhận ID12 occluded theo after Mạnh (tay/yếm che tâm hông). Person và pose cùng ảnh/seat trong XML nhóm after.
- **wa14:** noisy prelabel có hai box person gần trùng trên một adult S3; handoff Bùi và OMS after nhóm giữ một box. Reviewer xác nhận người/box trên ảnh.
- **wa15:** hai handoff và OMS after có person child S5 cùng child_seat S5. IoU person S3=0.987, child S5=0.948 và child_seat S5=0.908; thuộc tính trùng. Belt/harness vẫn open vì thiếu căn cứ ảnh.
- **wa17:** hai handoff và OMS after có person child S3 cùng child_seat S3/S5. IoU person S3=0.958, seat S3=0.969, seat S5=0.974; thuộc tính trùng. Belt/harness vẫn open vì thiếu căn cứ ảnh.
- **wa18:** noisy prelabel thiếu person child S3; OMS after có person S3 cùng child_seat S3/S5 theo handoff Bùi. Reviewer xác nhận person/seat; belt/harness vẫn open.
- **wa19:** noisy prelabel gán túi xách S3 thành person; handoff Bùi và OMS after nhóm ghi `item`, Reviewer xác nhận ảnh/box. Belt của person S5 chưa đủ bằng chứng để chốt.
- **wa20:** pose Giang là person S5, IN_SCOPE; OMS after có person child S5 và child_seat S5 cùng ghế trống S3. Reviewer chấp nhận ID13 occluded theo after Mạnh vì tay che tâm hông; OMS/pose cùng ảnh/seat trong bản nhóm.

## Kết quả checker

| Nguồn | Ảnh | Box | Skeleton | ERROR | REVIEW |
|---|---:|---:|---:|---:|---:|
| OMS cá nhân Khôi after | 5 | 7 | 0 | 0 | 1 (`R_PENDING` wa04) |
| Pose cá nhân Khôi after | 4 | 0 | 3 | 0 | 0 |
| OMS cá nhân Giang after QC | 5 | 9 | 0 | 0 | 1 (`R_PENDING` wa08) |
| Pose cá nhân Giang after QC | 4 | 0 | 5 | 0 | 0 |
| OMS độc lập Mạnh | 5 | 14 | 0 | 0 | 4 (`R_PENDING`) |
| Pose độc lập Mạnh | 3 | 0 | 4 | 0 | 0 |
| OMS Mạnh after QC | 5 | 14 | 0 | 0 | 4 (`R_PENDING`) |
| Pose Mạnh after QC | 3 | 0 | 4 | 0 | 0 |
| OMS handoff Bùi | 10 | 24 | 0 | 0 | 6 (`R_PENDING` wa12/13/15/17/18/20) |
| Noisy prelabel wa11–wa20 | 10 | 19 | 0 | 3 | 1 (`R_DUP_SEAT`) |
| OMS nhóm before | 20 | 39 | 0 | 0 | 8 (`R_PENDING` wa04/08/12/13/15/17/18/20) |
| Pose nhóm before | 8 | 0 | 8 | 0 | 0 |
| OMS nhóm after | 20 | 40 | 0 | 0 | 8 (`R_PENDING` wa04/08/12/13/15/17/18/20) |
| Pose nhóm after | 8 | 0 | 8 | 0 | 0 |

Checker xác nhận các lỗi/cảnh báo cấu trúc trong phạm vi tệp được chạy; nó không xác nhận độ chính xác nhãn so với gold. Với wa12, `R_PENDING` trên person adult S3 vẫn xuất hiện và được giữ làm cảnh báo review dù `can_review=true` đã được chốt; các child có `can_review=true` cũng cần giữ ngữ cảnh trên bản cuối.

### Kiểm bộ nhóm before và after

Commit `6037185` thêm `exports/before/oms.xml` và `exports/before/pose.xml`. OMS before có đủ 20 ảnh/39 box; pose before có đúng 8 ảnh/8 skeleton. Cả hai normalize/check thành công, đúng frame 960×640, không có ERROR và không có metadata CVAT ở root. Tám skeleton đều có person OMS cùng ảnh và cùng seat.

Đối chiếu từng đối tượng cho thấy OMS before trùng chính xác với handoff Khôi wa01–wa05, Giang wa06–wa10 và Bùi wa11–wa20; pose before trùng với Khôi wa01–wa05 và Giang wa08/wa09/wa13/wa20. OMS wa11/13/15/17 cũng được so với Mạnh. Riêng belt S5 wa11 khác (`unknown` ở Mạnh, `not_fastened` ở Bùi); Reviewer đã chốt `unknown` cho OMS after. XML before và hai handoff cá nhân vẫn giữ nguyên.

Commit `3a5c5b5` bổ sung OMS/pose after nhóm. OMS after có 20 ảnh/40 box; pose after có 8 ảnh/8 skeleton. Compare before/after cho thấy OMS tăng một box (child_seat wa05), pose giữ 8 skeleton. Tám skeleton after đều khớp đúng một person OMS theo ảnh+seat. `verify-submission` xác nhận cấu trúc/schema và liên kết pose-person; `strip-metadata` báo 0 XML cần sửa. OMS after giữ `can_review=false` wa11, `can_review=true` wa12 và thuộc tính wa12 như đã chốt, nhưng belt wa11 vẫn `not_fastened` trái quyết định `unknown` của Reviewer.

## Phiếu QC, review log và đề xuất

- [Phiếu QC](../../qc/qc_form.csv) có đủ 8 mục, bằng chứng và reviewer; 7 câu trả lời `yes`, Mục 5 về belt trả lời `no` do mismatch wa11 và các belt/harness chưa đủ căn cứ.
- [Review log](../../qc/review_log.csv) có 44 dòng dữ liệu: 7 open, 6 fixed, 29 confirmed và 2 ignored. Các mục open cụ thể là belt/harness wa13/wa15/wa17/wa18/wa19/wa20 và tích hợp quyết định belt wa11 vào OMS after.
- Báo cáo nhóm hiện ghi **Hold**. Bốn XML before/after đã có và được checker/compare/verify; wa05 đã confirmed theo Khôi.
- Repo không có gold class-a do Coach cung cấp. Vì vậy tôi không tính hoặc ghi `n_bad`, `n`, accuracy hay tỷ lệ lỗi gold.

## Lịch sử và bằng chứng

Các commit GitHub của tài khoản `quangts2531` ghi lại phần việc chính:

- `0fef927` — lập kế hoạch review, ghi nhận review class-a/Hold, tạo QC form và cập nhật review log cùng báo cáo Khôi/Giang/nhóm.
- `fd0dd51` — bổ sung review OMS/pose độc lập của Mạnh vào hồ sơ nhóm, lưu XML và QC evidence để đối chiếu. Việc tạo lượt gán độc lập là đóng góp của Mạnh; phần của tôi là tiếp nhận, kiểm tra và ghi review.
- `201a370` — Mạnh cập nhật handoff after theo phản hồi QC, gồm belt wa11 và pose wa08/13/20; Reviewer kiểm một phần pose wa08 child S3 khi chưa có đủ căn cứ. Sau đó Giang bổ sung đối chiếu ảnh/crop và reviewer đóng IDs1/2.
- `9d0e0e6` — merge `origin/main` và giải quyết xung đột trên nhánh `2A202603056`; commit này đã được đẩy lên nhánh.
- `7bc0628` — merge pull request #5 của nhánh `2A202603056`.
- `ac2d054` — merge PR #8 của Khôi; Reviewer kiểm lại bản OMS/pose after và cập nhật trạng thái theo ảnh cùng kết quả checker.
- `6037185` — thêm XML OMS/pose nhóm before; Reviewer đã kiểm cấu trúc, phạm vi, liên kết pose-person và đối chiếu nguồn cá nhân.
- `3a5c5b5` — thêm XML OMS/pose nhóm after; Reviewer đã chạy checker/compare, kiểm 8 liên kết person-pose và `verify-submission`.
- `b912f0a` — Khôi xác nhận box child_seat wa05; Reviewer đóng mục tương ứng trong review log, không sửa XML.
- `4a6bd3e` — Giang cập nhật handoff after wa08 belt/pose và pose after nhóm; Reviewer xác nhận belt child S3 `not_fastened` và pose IDs1/2 `occluded` theo ảnh/crop.

Sau commit Giang, Reviewer chạy checker cho handoff after của Giang: OMS 5 ảnh/9 box/0 ERROR/1 REVIEW; pose 4 ảnh/5 skeleton/0 ERROR/0 REVIEW. Pose nhóm after checker vẫn 8 ảnh/8 skeleton/0 ERROR/0 REVIEW; compare pose before/after và `verify-submission` đã chạy lại. Validator vẫn báo cấu trúc/schema đạt, đồng thời yêu cầu review pose coverage/QC evidence/reports.

Tệp tham chiếu: [plan](../../plan.md), [review log](../../qc/review_log.csv), [QC form](../../qc/qc_form.csv), [báo cáo nhóm](group_report.md), [báo cáo Khôi](2A202603024_LeTuanKhoi.md), [báo cáo Giang](2A202603073_NguyenTruongGiang.md), [báo cáo Mạnh](2A202603079_PhamDucManh.md), [báo cáo Bùi](2A202603136_BuiThiThuong.md).

Các lệnh checker dùng lại từ thư mục gốc repo (đã chạy trên bộ before/after):

```bash
python -m oms_lab normalize --input exports/personal/viewer1102/oms.xml --manifest work/images.jsonl --out work/viewer1102
python -m oms_lab check --input work/viewer1102 --out reports/viewer1102 --config config/lab.yaml
python -m oms_lab normalize --input exports/personal/2A202603024/after/oms.xml --manifest work/images.jsonl --out work/2A202603024-after-oms
python -m oms_lab check --input work/2A202603024-after-oms --out reports/2A202603024-after-oms --config config/lab.yaml
```

## Ghi nhận công cụ hỗ trợ

Tôi dùng Codex/ChatGPT để đọc lịch sử repo, chuẩn hóa và so sánh XML, chạy checker, xem overlay ảnh, ghi lại bằng chứng QC và soạn báo cáo. Các nhận định được đối chiếu với JPEG gốc; các mục còn thiếu bằng chứng hoặc có bất đồng được giữ open. Tôi không tạo nhãn gold hoặc suy ra điểm số khi chưa có dữ liệu Coach.
