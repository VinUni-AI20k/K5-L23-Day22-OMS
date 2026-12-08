# Báo cáo cá nhân Day 22 OMS — Nguyễn Việt Quang

- Họ tên: **Nguyễn Việt Quang**
- MSSV: **2A202603056**
- GitHub: `quangts2531`
- Nhóm: T012 — L2A — ca sáng (`class-a`)
- Vai trò: Reviewer/QC
- Ngày ghi nhận: 08/12/2026
- Trạng thái: đã thực hiện review các nguồn cá nhân hiện có; hồ sơ nhóm vẫn **Hold** do chưa có bốn XML nhóm before/after và còn mục QC mở.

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
6. Đề xuất **Hold** vì chưa có XML nhóm before/after, còn mục QC open và chưa có gold class-a từ Coach để tính kết quả chấm.

## Phát hiện review theo ảnh

### wa01–wa05 — phần Khôi

- **wa01:** OMS không có bất đồng cần sửa. Pose ID 4–5 là tai còn trong ảnh nhưng bị tóc che; yêu cầu sửa trạng thái/điểm theo ảnh.
- **wa02:** box person S5 dừng ở `xbr=948` trong khi bàn tay còn thấy tới mép ảnh `x=960`; yêu cầu mở rộng box.
- **wa03:** giữ box OMS cho người S3 nhưng gỡ skeleton S3 vì các ID 1–5 đều `outside`, nên pose không đủ scope. Xem lại cờ `occluded` của người S3/S5; pose S5 cần sửa IDs 2–5 theo mắt/tai còn thấy.
- **wa04:** person child và child_seat S3 phù hợp; `R_PENDING` là cảnh báo dự kiến do `can_review=true`. Pose ID 4–5 (tai) cần sửa theo vị trí còn suy được.
- **wa05:** ảnh tăng sáng cho thấy child_seat trống S3, không thấy person. Khôi đã thêm box nháp trong OMS after cá nhân; checker ghi nhận 7 box/5 ảnh, 0 ERROR và 1 REVIEW. Biên box/seat vẫn cần QC xác nhận và chưa được ghép vào XML nhóm.

### wa08–wa10 và pose của Giang

- **wa08 OMS:** so sánh Giang/Mạnh cho thấy box person gần trùng. Adult S5 khác cờ `occluded` (Giang=1, Mạnh=0); belt/harness trẻ chưa đủ căn cứ để kết luận. Hai mục vẫn open chờ người gán xác nhận và ghép bản nhóm.
- **wa08 pose:** ghi bất đồng trạng thái của trẻ S3 ở IDs 1, 2, 7, 12; người lớn S5 ở IDs 6, 7, 12, 13. Hai lượt thống nhất IDs 14–17 của người lớn S5 là `outside`.
- **wa09:** kiểm ảnh xác nhận child_seat trống S3, person S5 và skeleton S5 đạt IN_SCOPE với 6 điểm visible và ID đầu visible. Đã ghi confirmed cho nhận định này.
- **wa10:** xác nhận thùng carton S3 và balo S5 là hai item riêng, mỗi vật có box riêng; ghi confirmed.

### wa11–wa20 — noisy prelabel, Mạnh và Bùi

- Checker noisy prelabel wa11–wa20 báo 10 ảnh/19 box, 3 ERROR và 1 REVIEW: wa11 `E_SEAT_LAYOUT`, wa12/wa19 thiếu belt (`E_SCHEMA`), wa14 `R_DUP_SEAT`. Đây là kết quả của prelabel, không phải bản nộp.
- **wa11:** noisy prelabel gán seat S1 và thiếu người S5. Mạnh và Bùi đều có person S3/S5; box S3 gần trùng (IoU 0.991). Box S5 cũng gần trùng (IoU 0.985), nhưng belt khác: Mạnh `unknown`, Bùi `not_fastened`. Ảnh cho thấy người S5 cúi; chưa đủ căn cứ chốt belt.
- **wa12:** noisy prelabel thiếu belt ở S3 và gán một person S5. Handoff Bùi có person adult S3 (`belt=unknown`, `can_review=true`) cùng item S5. Ảnh tăng sáng cho thấy adult S3 và thùng carton S5; checker báo `R_PENDING` do adult S3 bật `can_review`. Cần Bùi xác nhận cờ review/thuộc tính trước khi ghép.
- **wa13:** Bùi và Mạnh đều có person child S3, child_seat S3 và item S5. IoU tương ứng 0.988, 0.929 và 0.806; thuộc tính trùng. Pose S3 IN_SCOPE; pose ID 12 (hông) giữa hai lượt khác `visible`/`occluded`, cần người gán chốt.
- **wa14:** noisy prelabel có hai box person gần trùng trên một adult S3; giữ một box trong bản nhóm cuối.
- **wa15:** hai handoff đều ghi person child S5 và child_seat S5. IoU person S3=0.987, child S5=0.948 và child_seat S5=0.908; thuộc tính trùng.
- **wa17:** hai handoff đều có person child S3 và child_seat S3/S5. IoU person S3=0.958, seat S3=0.969, seat S5=0.974; thuộc tính trùng.
- **wa18:** noisy prelabel thiếu person child S3; handoff Bùi đã có person S3 cùng child_seat S3/S5. Cần xác nhận đã ghép vào bản nhóm.
- **wa19:** noisy prelabel gán túi xách S3 thành person và thiếu belt trên person S5. Handoff Bùi gán item S3; cần kiểm bản nhóm cuối.
- **wa20:** pose Giang là person S5, IN_SCOPE; handoff Bùi có person child S5 và child_seat S5 cùng ghế trống S3. Pose ID 13 (hông) khác trạng thái giữa hai lượt; OMS nhóm cuối vẫn cần ghép và xác nhận.

## Kết quả checker

| Nguồn | Ảnh | Box | Skeleton | ERROR | REVIEW |
|---|---:|---:|---:|---:|---:|
| OMS cá nhân Khôi after | 5 | 7 | 0 | 0 | 1 (`R_PENDING` wa04) |
| OMS cá nhân Giang | 5 | 9 | 0 | 0 | 1 (`R_PENDING` wa08) |
| Pose cá nhân Giang | 4 | 0 | 5 | 0 | 0 |
| OMS độc lập Mạnh | 5 | 14 | 0 | 0 | 4 (`R_PENDING`) |
| Pose độc lập Mạnh | 3 | 0 | 4 | 0 | 0 |
| OMS handoff Bùi | 10 | 24 | 0 | 0 | 6 (`R_PENDING` wa12/13/15/17/18/20) |
| Noisy prelabel wa11–wa20 | 10 | 19 | 0 | 3 | 1 (`R_DUP_SEAT`) |

Checker xác nhận các lỗi/cảnh báo cấu trúc trong phạm vi tệp được chạy; nó không xác nhận độ chính xác nhãn so với gold. Với wa12, `R_PENDING` trên person adult S3 vẫn cần adjudication; các child có `can_review=true` là cảnh báo review cần giữ ngữ cảnh trên bản cuối.

## Phiếu QC, review log và đề xuất

- [Phiếu QC](../../qc/qc_form.csv) có đủ 8 mục, bằng chứng và reviewer; cả 8 câu trả lời hiện là `no` vì chưa có XML nhóm cuối và còn các vấn đề cần xác nhận.
- [Review log](../../qc/review_log.csv) hiện có 38 dòng dữ liệu: 29 open, 7 confirmed và 2 ignored. Trạng thái confirmed/ignored chỉ áp dụng cho nhận định từng dòng, không xác nhận cả bộ XML nhóm.
- Báo cáo nhóm hiện ghi **Hold**. Chưa có `exports/before/oms.xml`, `exports/before/pose.xml`, `exports/after/oms.xml` hoặc `exports/after/pose.xml` của nhóm.
- Repo không có gold class-a do Coach cung cấp. Vì vậy tôi không tính hoặc ghi `n_bad`, `n`, accuracy hay tỷ lệ lỗi gold.

## Lịch sử và bằng chứng

Các commit GitHub của tài khoản `quangts2531` ghi lại phần việc chính:

- `0fef927` — lập kế hoạch review, ghi nhận review class-a/Hold, tạo QC form và cập nhật review log cùng báo cáo Khôi/Giang/nhóm.
- `fd0dd51` — bổ sung review OMS/pose độc lập của Mạnh vào hồ sơ nhóm, lưu XML và QC evidence để đối chiếu. Việc tạo lượt gán độc lập là đóng góp của Mạnh; phần của tôi là tiếp nhận, kiểm tra và ghi review.
- `9d0e0e6` — merge `origin/main` và giải quyết xung đột trên nhánh `2A202603056`; commit này đã được đẩy lên nhánh.
- `7bc0628` — merge pull request #5 của nhánh `2A202603056`.

Tệp tham chiếu: [plan](../../plan.md), [review log](../../qc/review_log.csv), [QC form](../../qc/qc_form.csv), [báo cáo nhóm](group_report.md), [báo cáo Khôi](2A202603024_LeTuanKhoi.md), [báo cáo Giang](2A202603073_NguyenTruongGiang.md), [báo cáo Mạnh](2A202603079_PhamDucManh.md), [báo cáo Bùi](2A202603136_BuiThiThuong.md).

Các lệnh checker dùng lại từ thư mục gốc repo:

```bash
python -m oms_lab normalize --input exports/personal/viewer1102/oms.xml --manifest work/images.jsonl --out work/viewer1102
python -m oms_lab check --input work/viewer1102 --out reports/viewer1102 --config config/lab.yaml
python -m oms_lab normalize --input exports/personal/2A202603024/after/oms.xml --manifest work/images.jsonl --out work/2A202603024-after-oms
python -m oms_lab check --input work/2A202603024-after-oms --out reports/2A202603024-after-oms --config config/lab.yaml
```

## Ghi nhận công cụ hỗ trợ

Tôi dùng Codex/ChatGPT để đọc lịch sử repo, chuẩn hóa và so sánh XML, chạy checker, xem overlay ảnh, ghi lại bằng chứng QC và soạn báo cáo. Các nhận định được đối chiếu với JPEG gốc; các mục còn thiếu bằng chứng hoặc có bất đồng được giữ open. Tôi không tạo nhãn gold hoặc suy ra điểm số khi chưa có dữ liệu Coach.
