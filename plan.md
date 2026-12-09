# Kế hoạch chi tiết Reviewer và QC — Day 22 OMS

**Nhóm/ca:** T012, L2A ca sáng, gói class-a
**Phạm vi ảnh:** d22_wa01.jpg–d22_wa20.jpg; pose trên 8 ảnh được chỉ định
**Reviewer theo README:** quangts2531
**Mục tiêu:** đối chiếu các lượt gán độc lập, chốt nhãn cuối, hoàn thiện bằng chứng QC và đưa ra đề xuất bàn giao có căn cứ.

> Tích vào ô chỉ khi có bằng chứng hoàn thành trong ảnh, CVAT, tệp đầu ra hoặc báo cáo. Các mục đã tích bên dưới đều ghi rõ phạm vi; mục chưa tích vẫn đang chờ xử lý.

## 1. Kết quả đọc repo và trạng thái hiện tại

- README giao Reviewer việc đối chiếu hai lượt gán, xử lý bất đồng, điền phiếu QC và review log, chạy checker, rồi đề xuất Release, Hold hoặc Rework.
- Seat map Zoe hàng sau chỉ có S3 (trái ảnh), S4 (giữa) và S5 (phải ảnh). S1 và S2 không nhìn thấy trên camera. Không suy seat chỉ từ tâm box nếu vùng đó nằm sát ranh seat.
- Bộ nộp cần hai XML trước review, hai XML sau review, manifest gói, phiếu QC đủ 8 câu, review log, báo cáo nhóm và một báo cáo cho mỗi MSSV. OMS có đủ 20 ảnh; pose có đúng 8 ảnh pose-required.
- **qc/pack_manifest.jsonl** đã có dữ liệu gói class-a. Giữ nguyên file này; không thay bằng manifest khác.
- **qc/review_log.csv** hiện có 44 dòng dữ liệu: 7 open, 6 fixed, 29 confirmed và 2 ignored; 39 dòng Reviewer `quangts2531` và 5 ghi nhận handoff của Giang. OMS after nhóm ở commit `3a5c5b5`: 20 ảnh/40 box/0 ERROR/8 REVIEW. Pose after được Giang cập nhật ở commit `4a6bd3e`: 8 skeleton/0 ERROR/0 REVIEW. Compare pose đã chạy lại sau cập nhật; OMS 39→40 box và pose giữ 8 skeleton. `verify-submission` chạy lại, cấu trúc/schema và liên kết pose-person qua; validator vẫn yêu cầu review QC evidence/reports. `strip-metadata` báo 0 file cần sửa. Còn mismatch wa11 và belt các ảnh khác.
- Commit `6037185` bổ sung **exports/before/oms.xml** và **exports/before/pose.xml**. OMS before có 20 ảnh/39 box/0 ERROR/8 REVIEW (`R_PENDING` wa04/08/12/13/15/17/18/20); pose before có 8 ảnh/8 skeleton/0 ERROR/0 REVIEW. Hai XML không có metadata CVAT ở root. OMS before khớp chính xác theo từng đối tượng với handoff Khôi wa01–05, Giang wa06–10 và Bùi wa11–20; pose before khớp với Khôi wa01–05 và Giang wa08/09/13/20. Tám skeleton đều có person OMS cùng ảnh+seat trong bản before. `can_review=false` ở wa11 và `can_review=true` ở wa12 giữ đúng quyết định trước đó.
- `exports/after/oms.xml` và `exports/after/pose.xml` hiện có. OMS after thêm child_seat S3 wa05; so với before còn mở box wa02 tới xbr=960 và đặt `occluded=0` cho person wa03 S3/S5, wa08 adult S5. Pose after giữ đúng 8 skeleton và tích hợp sửa Khôi cùng các trạng thái wa08/13/20 đã review. Wa11 S5 là ngoại lệ: after vẫn ghi `belt=not_fastened` trong khi Reviewer đã chốt `unknown`; chưa sửa XML theo chỉ dẫn giữ nguyên OMS.
- **qc/qc_form.csv** có đủ 8 câu, bằng chứng và Reviewer. Hiện 7 câu là **yes**; Mục 5 vẫn **no** vì còn belt/harness chưa adjudicate và OMS after wa11 chưa mang quyết định `unknown`. Đây là phiếu QC trạng thái hiện tại, chưa phải chấp thuận bàn giao.
- **TEAM.md** hiện có 5 thành viên: Khôi, Giang, Mạnh, Bùi Thị Thường (`viewer1102`) và Nguyễn Việt Quang (`quangts2531`); báo cáo cá nhân của cả năm người có trong `report/team/`. Thông tin định danh đã được ghi cho cả nhóm.
- Đã cài pack class-a, kiểm tra checksum đủ 20 JPEG và xem ảnh wa01–wa20. Với wa11–wa20, **work_noisy.xml** vẫn chỉ là prelabel. Handoff OMS Bùi có đủ wa11–wa20; handoff độc lập Mạnh mới nhất là commit `201a370`, gồm after OMS/pose và phản hồi QC. Reviewer đã chốt belt S5 wa11 là `unknown`; `can_review` wa11/wa12 đã chốt. OMS/pose nhóm after hiện đã ghép, nhưng OMS after chưa áp dụng quyết định belt wa11.
- Checker riêng cho noisy prelabel wa11–wa20 báo 10 ảnh, 19 box, 3 ERROR, 1 REVIEW: wa11 `E_SEAT_LAYOUT`; wa12 và wa19 `E_SCHEMA` thiếu belt; wa14 `R_DUP_SEAT`. Không dùng các prelabel này làm bản nộp.
- Reviewer đã xem trực tiếp các nhãn cá nhân, gồm handoff after của Mạnh, Bùi wa11–wa20 và cập nhật mới của Giang. Đã xác nhận belt child S3 wa08 là `not_fastened` và pose IDs1/2 là `occluded` theo ảnh/crop; các giá trị đã có trong XML nhóm after. Các liên kết person/seat wa13/20, person wa17/18, deduplicate wa14 và phân loại item wa19 cũng đã kiểm. Còn mismatch belt wa11 và belt/harness wa13/15/17/18/19/20.

## 2. Ưu tiên xử lý theo mức độ

### P0 — Chốt dữ liệu có nguy cơ bỏ sót người

- [x] **wa13:** đã xem ảnh gốc; xác nhận trẻ sơ sinh trong child_seat S3 và skeleton đủ scope. Handoff Bùi và lượt độc lập Mạnh đều có person S3 (`age=child`, `can_review=true`); box người có IoU 0.988 và thuộc tính trùng. OMS after nhóm có person S3 và pose cùng ảnh/seat.
- [x] **wa20:** đã xem ảnh gốc; xác nhận trẻ trong child_seat S5, ghế S3 trống và skeleton S5 đủ scope. OMS after nhóm có person S5 (`age=child`, `can_review=true`) cùng child_seat S5 và pose cùng ảnh/seat.
- [x] Đã kiểm OMS/pose after nhóm: đủ person cùng seat cho wa13/20; cả 8 skeleton đều có đúng một person OMS cùng ảnh+seat.
- [x] Đã kiểm bản after hiện tại: trẻ wa13 S3 và wa20 S5 đều có person cùng seat với pose; chưa thấy trường hợp thiếu/gán nhầm trong hai ảnh này. Điều kiện Rework nếu gold phát hiện bỏ sót hoặc gán sai trẻ vẫn chờ kết quả gold của Coach.
- [x] Đã nhận bộ OMS/pose nhóm lượt đầu trong commit `6037185`, kiểm tra đủ 20 ảnh OMS và 8 ảnh pose, rồi đối chiếu wa11/13/15/17 với lượt Mạnh. OMS before đúng bằng các handoff Khôi/Giang/Bùi theo phạm vi; pose before đúng bằng nguồn Khôi/Giang. Chưa sửa XML nguồn.

### P1 — Giải quyết các dòng review đang mở và bất đồng

- [x] **wa08 — review hai lượt OMS:** đã đối chiếu Giang/Mạnh, ảnh và XML after nhóm. Person child S3, adult S5 và seat đúng; box người gần trùng. Reviewer xác nhận adult S5 `occluded=0` của Mạnh và belt child S3 `not_fastened` phù hợp bằng chứng ảnh/GUIDELINE.
- [x] Phần XML cá nhân Giang ở wa08 có person child S3 với `can_review=true`; checker báo `R_PENDING` dự kiến, 0 ERROR. Đã xác nhận booster xanh không có harness tích hợp, dây xe rủ phía sau và vùng vai-ngực trẻ không có dây chéo; belt `not_fastened` được confirmed, cờ review giữ nguyên.
- [x] **wa09:** ảnh gốc đã được xem, xác nhận child_seat trống S3 và person S5; pose S5 có 6 điểm visible và ID 5 visible. Log ghi confirmed cho nhận định này.
- [x] Phần pose Giang ở wa09 đạt IN_SCOPE theo checker: 6 điểm visible và ID 5 là điểm đầu visible; vị trí các điểm và vùng tối đã được kiểm bằng ảnh.
- [x] **wa10:** ảnh gốc đã được xem; xác nhận thùng carton S3 và balo tối S5 là hai item riêng, mỗi vật có box riêng. Log ghi confirmed.
- [x] XML cá nhân Giang có hai box item riêng cho wa10 (S3 và S5), checker không báo lỗi cấu trúc; ảnh đã xác nhận balo S5 riêng với carton S3 và nhận định đã confirmed.
- [x] **wa05:** ảnh tăng sáng cho thấy child_seat trống S3, không thấy person. Khôi xác nhận box (0,365)-(384,639); Reviewer chấp nhận biên/seat, xác nhận box đó có trong OMS after nhóm và đóng mục. Không sửa XML.
- [x] Sau PR #8 của Khôi, Reviewer đã kiểm lại wa01–wa04: pose wa01 ID 4–5, wa03 S5 IDs 2–5 và wa04 IDs 4–5 phù hợp ảnh; OMS wa02 xbr=960 và occluded wa03 S3/S5=0 phù hợp. Các mục này đã chuyển fixed; wa05 cũng đã confirmed theo xác nhận của Khôi.
- [x] Đã review XML after độc lập Mạnh (commit `201a370`), handoff Bùi và cập nhật Giang. Reviewer chốt belt S5 wa11 là `unknown`; belt child S3 wa08 là `not_fastened`; các thuộc tính khác ở wa13/15/17 trùng giữa handoff. Pose wa08 child S3 IDs1/2 `occluded`, IDs7 `occluded`, 12 `visible` đã kiểm crop và cập nhật trong XML nhóm after; các pose adult wa08 và hông wa13/20 cũng đã đối chiếu.
- [x] Đã xem toàn bộ 20 ảnh gốc và các nhãn hiện có: wa01–wa10 cá nhân, noisy prelabel wa11–wa20, OMS cá nhân Bùi wa11–wa20 và lượt độc lập Mạnh. Đã kiểm XML nhóm after; các bất đồng chưa đủ căn cứ và lệch quyết định wa11 vẫn được ghi open.

## 3. Chuẩn bị đầu vào và bảo toàn bản gốc

- [x] Xác nhận gói class-a và tiền tố ảnh d22_wa. Manifest có 20 ảnh split=work cùng 10 ảnh demo/calibration; phần Khôi đang review gồm wa01–wa05.
- [x] Cài JPEG gốc từ pack class-a; installer xác nhận đủ 20 ảnh theo manifest/checksum. Đã xem trực tiếp ảnh wa01–wa20, gồm vùng tối sau khi tăng sáng tạm để xem; ảnh tăng sáng chỉ dùng kiểm tra, không thay ảnh gốc.
- [x] Các frame trong mọi XML cá nhân và noisy prelabel đã normalize đều có kích thước 960×640 khớp manifest; đã kiểm tra lại CVAT: server đang trả trang ứng dụng, nhưng chưa đọc được dữ liệu task khi API yêu cầu đăng nhập.
- [ ] Xác nhận trực tiếp trong task CVAT rằng mọi ảnh dùng đúng JPEG gốc của gói lớp. `/tasks/39` và `/tasks/40` trả HTTP 200, nhưng `/api/tasks/39` và `/api/tasks/40` trả HTTP 401 vì phiên command line chưa có thông tin đăng nhập; do đó chưa xác minh được ảnh nguồn trong task.
- [ ] Trước thao tác CVAT tiếp theo, xác nhận quyền xem/sửa task cho người gán và Reviewer. API task trả HTTP 401 trong phiên command line; chưa xem được màn hình task/thành viên hoặc quyền của họ.
- [x] Đã nhận `exports/before/oms.xml` (20 ảnh, 39 box) và `exports/before/pose.xml` (8 ảnh, 8 skeleton); normalize/check thành công theo manifest. Cả hai là CVAT for images 1.1, đúng tên/kích thước frame và không có metadata root.
- [x] Đã nhận và lưu nguyên trạng các XML OMS độc lập wa08/11/13/15/17 và pose wa08/13/20 của Mạnh, kèm report/QC evidence; nguồn origin/main được giữ nguyên. Đã chạy checker và so ảnh; đối chiếu đủ hai lượt OMS vẫn thiếu ở bốn ảnh ngoài wa08.
- [x] Các XML cá nhân Khôi/Giang, độc lập Mạnh và OMS handoff của Bùi lưu riêng trong `exports/personal/`; prelabel gốc giữ ở `data/prelabels/`. Lượt review không ghi đè XML nguồn.
- [x] Đã có bản nhóm đầu tiên tại **exports/before/oms.xml** và **exports/before/pose.xml** trong commit `6037185`. So chữ ký đối tượng cho thấy nội dung trùng chính xác các nguồn cá nhân dùng để ghép; checker không báo ERROR. Không ghi đè các XML này.
- [x] Đã rà danh sách stage và working tree: không có JPEG, zip, prelabel hoặc thông tin đăng nhập. Giữ dữ liệu lớp ngoài các tệp được theo dõi.

## 4. Review OMS cho 20 ảnh

### 4.1 Kiểm đủ đối tượng và box

- [x] Đã duyệt trực tiếp cả 20 ảnh gốc, gồm vùng tối wa05/wa09 và wa11–wa20, cùng crop wa08 mới cập nhật. Handoff Bùi wa11–wa20 đã qua checker và được xem bằng overlay; Reviewer chốt belt S5 wa11 là `unknown` và child S3 wa08 là `not_fastened`. Còn cần căn cứ cho belt/harness wa13/wa15/wa17/wa18/wa19/wa20. `can_review` wa11/wa12 đã chốt; liên kết wa13/wa20 đã xác nhận trong OMS/pose after nhóm.
- [x] Đã kiểm độ đầy đủ person trên OMS after nhóm: person S5 wa11, S3 wa13/wa17/wa18 và S5 wa20 có mặt; các liên kết person/pose wa13/20 khớp. Noisy prelabel vẫn được giữ riêng làm prelabel, không phải đầu ra.
- [x] Đã kiểm child_seat kể cả ghế trống; box child_seat S3 wa05 trong OMS after nhóm là (0,365)-(384,639). Khôi xác nhận biên, Reviewer chấp nhận và đóng review log; không sửa XML.
- [x] Đã rà item hiện có trên ảnh: wa10 có carton S3 và balo S5 tách riêng; wa19 túi S3 được handoff viewer1102 đổi thành item và Reviewer xác nhận. OMS after nhóm có item wa19; belt person S5 wa19 vẫn open. Checker không báo `R_SMALL_ITEM`.
- [x] Đã kiểm các box trên nguồn cá nhân và OMS after nhóm; box wa02 `xbr=960`, occluded wa03 S3/S5=0, occluded adult wa08 S5 và box wa05 được xác nhận. OMS after nhóm qua checker không ERROR. Các quyết định belt chưa chốt được giữ trong review log.
- [x] Đã chạy checker trên XML Khôi/Giang, noisy prelabel, Mạnh, Bùi và OMS after nhóm: không có `E_BBOX` ở đầu ra nhóm. Noisy prelabel báo wa11 `E_SEAT_LAYOUT`, wa12/wa19 `E_SCHEMA` thiếu belt; OMS after nhóm có 8 `R_PENDING` (wa04/08/12/13/15/17/18/20). Belt wa11 chưa khớp quyết định review.
- [x] Phần Khôi wa01–wa05: checker OMS after cá nhân có 7 box/5 ảnh, 0 ERROR và 1 REVIEW. Reviewer xác nhận các cập nhật; wa05 đã confirmed theo Khôi và khớp box trong OMS after nhóm.
- [x] Phần Giang trong XML cá nhân: checker đã xác nhận 9 box trên 7 ảnh không có ERROR cấu trúc/tọa độ; ảnh đã được xem trực tiếp và các mục còn nghi vấn ghi trong log.
- [x] Đã đối chiếu trực quan nhãn OMS cá nhân wa01–wa10 và OMS after nhóm với ảnh gốc; các mục còn cần xử lý được ghi trong review log.
- [x] Đã xem ảnh wa11–wa20, noisy prelabel, Mạnh, handoff Bùi và OMS after nhóm. OMS after nhóm có person wa11/13/15/17/18/20 và item S5 wa12; checker báo 0 ERROR, 8 REVIEW. Reviewer chốt belt S5 wa11 là `unknown`; `can_review=true` wa12 đã chốt và được giữ trong after.

### 4.2 Kiểm thuộc tính OMS

- [x] Đã rà seat của nhãn OMS after theo seat map S3/S4/S5; noisy prelabel wa11 gán S1 không hợp lệ (`E_SEAT_LAYOUT`), còn OMS after đặt person ở S3/S5 phù hợp ảnh. OMS after không còn lỗi seat-layout.
- [x] Đã rà trường hợp nhiều person cùng seat ở wa14: ảnh có một adult S3 nhưng noisy prelabel vẽ hai box gần trùng. Handoff Bùi giữ một box; OMS after nhóm đã deduplicate còn một box và Reviewer xác nhận.
- [x] Đã đối chiếu age/can_review: wa04/wa08 và child ở wa13/15/17/18/20 có cờ review. Bùi và Mạnh cùng ghi wa15 là child/can_review=true; handoff Bùi wa12 là adult S3 với `can_review=true`, đã chốt theo quyết định ngày 09/12/2026.
- [x] Đã rà belt theo ảnh và ghi riêng các ca chưa đủ căn cứ: trẻ wa13/15/17/18/20 trong handoff ghi `not_fastened` nhưng harness/belt chưa được xác nhận; wa19 S5 cũng chưa đủ bằng chứng. Reviewer chốt `not_fastened` cho child S3 wa08 sau khi xác nhận mẫu booster không có harness và không thấy dây chéo trên vùng thân rõ; belt S5 wa11 là `unknown` vì vùng ngực/đường dây bị khuất. Wa12/wa19 noisy prelabel thiếu belt gây `E_SCHEMA`. Không suy belt từ cờ occluded.
- [x] Đã áp dụng quy tắc không dùng `occluded` làm bằng chứng belt đã thắt. Review log ghi các ca belt/harness; wa08 đã adjudicate `not_fastened`, wa11 đã adjudicate `unknown` nhưng OMS after chưa khớp, và wa13/wa15/wa17/wa18/wa19/wa20 vẫn open.
- [x] Đã xác nhận từ tài liệu repo rằng belt chưa có gold adjudicate đủ để báo accuracy; không chạy metrics hoặc tự đưa số.
- [x] Đã kiểm thuộc tính/schema trên XML Khôi/Giang, noisy prelabel, Mạnh, Bùi và OMS after nhóm; lỗi/câu hỏi gồm seat wa11 prelabel và belt/harness wa13/wa15/wa17/wa18/wa19/wa20. `can_review` wa11/wa12 đã chốt; belt wa08 đã confirmed `not_fastened`; belt S5 wa11 đã chốt `unknown` nhưng XML after chưa khớp; age/can_review wa13/15/17/18/20 và liên kết pose-person đã kiểm trên after.
- [x] Phần Giang trong XML cá nhân: các thuộc tính OMS có mặt và qua kiểm tra schema/seat; bằng chứng ảnh/crop bổ sung xác nhận child S3 wa08 không thắt belt, đã confirmed trong review log.
- [x] Đã kiểm bằng mắt thuộc tính OMS của các XML cá nhân và OMS after nhóm; box/occluded wa02/wa03/wa08 cùng item wa19 đã đối chiếu. Belt child S3 wa08 confirmed `not_fastened`; belt wa11 S5 đã chốt `unknown`, nhưng after vẫn ghi `not_fastened`. Belt/harness wa13/wa15/wa17/wa18/wa19/wa20 còn open.

### 4.3 Xử lý cờ checker

- [x] Đã rà cảnh báo trẻ: checker Bùi báo `R_PENDING` ở wa12/13/15/17/18/20. Wa13/15/17/18/20 là child với `can_review=true`; wa12 là adult S3 với cờ true đã được chốt; `R_PENDING` vẫn là cảnh báo checker. Không có `R_CHILD_REVIEW_FLAG` trong checker hiện có.
- [x] Đã rà `R_PENDING` trên các XML cá nhân và XML nhóm after: các cảnh báo child có `can_review=true` được giữ như REVIEW dự kiến; wa12 là adult S3 nhưng `can_review=true` đã chốt. Không tính REVIEW là ERROR.
- [x] Đã xem `R_DUP_SEAT` wa14: hai box gần trùng cùng một adult, không phải người lớn bế trẻ. Handoff Bùi đã deduplicate còn một box; Reviewer xác nhận trên ảnh, XML nhóm after chưa có để kiểm sau ghép.
- [x] Các checker hiện có không báo `R_CHILD_DRIVER`; seat S1 không quan sát được và lỗi S1 wa11 đã được ghi riêng là `E_SEAT_LAYOUT`.
- [x] Các checker hiện có không báo `R_SMALL_ITEM`; wa10 item boxes đủ rõ, còn wa19 là lỗi class, không phải quyết định bỏ item nhỏ.

## 5. Review Pose 17

Danh sách pose-required của class-a là wa01, wa03, wa04, wa05, wa08, wa09, wa13 và wa20.

- [x] Đã kiểm phạm vi các tệp pose cá nhân: Khôi có 4 ảnh wa01/03/04/05, Giang có 4 ảnh wa08/09/13/20, đúng 8 tên pose-required khi ghép. OMS nguồn hiện có Khôi wa01–05, Giang wa06–10, Bùi wa11–20 và lượt độc lập Mạnh; XML nhóm before đã có riêng, còn handoff cá nhân không phải XML after.
- [x] Đã ghép pose và OMS theo ảnh+seat: khớp ở wa01, wa03 S5, wa04, wa08, wa09, wa13 S3 và wa20 S5; wa03 S3 không đủ scope. Handoff Bùi cung cấp person wa13/20 cùng seat với pose; OMS/pose after nhóm đã xác nhận hai liên kết.
- [x] Checker cấu trúc xác nhận mỗi skeleton hiện có đúng 17 ID duy nhất; các checker pose cá nhân không báo `E_POSE_IDS`.
- [x] Đã kiểm bằng mắt tọa độ visible trên các skeleton Khôi trước và sau cập nhật. Các sửa ID tai wa01/wa04 và mắt/tai wa03 S5 được kiểm overlay, đánh dấu fixed; skeleton S3 wa03 đã gỡ vì OUT_OF_SCOPE.
- [x] Đã kiểm trạng thái outside/occluded trên các skeleton Khôi. Bản after hiện đặt tai wa01/wa04 là `occluded`, mắt wa03 S5 `visible`, tai wa03 S5 `occluded`; Reviewer kiểm overlay và đánh dấu các sửa này fixed. Các ID ngoài khung khác được giữ outside.
- [x] Đã áp dụng quy tắc scope: trước cập nhật, skeleton S3 wa03 có ID 1–5 outside nên OUT_OF_SCOPE dù có 6 visible; Khôi đã gỡ skeleton này khỏi after, giữ box OMS.
- [x] Đã kiểm ca không đủ scope wa03 S3: head bị cắt và ID 1–5 outside. Bản after đã gỡ skeleton S3, giữ box OMS; Reviewer xác nhận phù hợp và đánh dấu fixed.
- [x] Đã rà các ca pose trong log bằng overlay có đánh số ID: wa01, wa03 S3/S5, wa04, wa08, wa09, wa13 và wa20. Cập nhật wa08 IDs1/2/7/12 và liên kết OMS/pose sau ghép đã kiểm; các bất đồng còn lại ghi trong log.
- [x] Đã kiểm bằng mắt các pose cá nhân hiện có và overlay các sửa mới của Khôi. Checker chỉ kiểm cấu trúc ID, trạng thái, tọa độ cơ bản và cảnh báo scope; repo không có pose gold cho toàn bộ 17 điểm để Reviewer tuyên bố PCK đầy đủ.
- [x] Đã kiểm 8 skeleton trong cả `exports/before/pose.xml` và `exports/after/pose.xml`: mỗi skeleton có đúng một person OMS cùng ảnh và seat tương ứng trong file OMS cùng bộ.
- [x] Phần Khôi: checker bản after xác nhận 3 skeleton trên 4 ảnh, không có ERROR/REVIEW; checker không xác nhận độ chính xác vị trí keypoint.
- [x] Phần Giang: checker xác nhận 5 skeleton có ID/trạng thái/tọa độ hợp lệ; 5/5 IN_SCOPE. Reviewer đã kiểm vị trí bằng ảnh/crop; liên kết OMS wa13/wa20 đã kiểm trong XML nhóm after. Wa08 IDs1/2/7/12 được adjudicate và XML after tích hợp.
- [x] Ghép pose wa13/wa20 với OMS nhóm after: Bùi và pose Giang cùng ghi seat S3 ở wa13, S5 ở wa20; hai liên kết được giữ trong XML nhóm và kiểm lại sau khi ghép.
- [x] Phần Khôi wa03, skeleton S3: đã gỡ skeleton khỏi bản after vì ID 1–5 outside và đầu bị cắt; Reviewer đã xác nhận bằng ảnh, giữ box OMS và đánh dấu fixed.
- [x] Đã xem trực tiếp pose Khôi sau PR #8: wa01 ID 4–5, wa03 S5 IDs 2–5 và wa04 IDs 4–5 được kiểm overlay và đánh dấu fixed; pose wa01–wa05 cũng có trong XML nhóm after và qua checker.

## 6. Hoàn tất phiếu QC 4

- [x] Tạo **qc/qc_form.csv** theo mẫu; giữ đúng thứ tự cột item,question,answer,evidence,reviewer.
- [x] Điền đủ 8 dòng một lần mỗi mục; câu trả lời chỉ dùng yes/no/N/A, mỗi dòng có bằng chứng và Reviewer.
- [x] **Mục 1 — Person:** trả lời yes; đã kiểm độ đầy đủ person trên OMS after nhóm, gồm các person được bổ sung so với noisy prelabel wa11/13/17/18/20.
- [x] **Mục 2 — Child seat:** trả lời yes; box child_seat S3 wa05 ở (0,365)-(384,639) được Khôi xác nhận, Reviewer chấp nhận và thấy trong OMS after nhóm.
- [x] **Mục 3 — Seat:** trả lời yes; OMS after qua checker không ERROR, seat S1 sai của noisy wa11 không còn trong after và các seat S3/S5 được kiểm theo ảnh.
- [x] **Mục 4 — Age/can_review:** trả lời yes; `can_review=false` wa11 và `true` wa12 cùng các cờ child đã kiểm và giữ trong OMS after; `R_PENDING` là REVIEW dự kiến.
- [x] **Mục 5 — Belt:** trả lời no; wa08 child S3 đã confirmed `not_fastened`; wa11 S5 đã adjudicate `unknown` nhưng OMS after chưa áp dụng (còn `not_fastened`); wa13/wa15/wa17/wa18/wa19/wa20 vẫn thiếu căn cứ đủ để đóng belt/harness.
- [x] **Mục 6 — Item:** trả lời yes; carton/balo wa10 và túi S3 wa19 là item riêng, được xác nhận trong ảnh và OMS after nhóm.
- [x] **Mục 7 — Box/occluded:** trả lời yes; các sửa wa02/wa03/wa08 được kiểm; box wa05 đã được Khôi xác nhận và Reviewer đóng; OMS after không ERROR.
- [x] **Mục 8 — Export:** trả lời yes; đủ bốn XML, OMS after 20 ảnh/40 box và pose after 8 ảnh/8 skeleton, 0 ERROR; compare, strip-metadata và verify-submission đã chạy.
- [x] QC form ghi 7 câu yes và Mục 5 no; đề xuất hiện tại vẫn Hold vì mismatch belt wa11 và các mục belt/harness khác đang mở.
- [x] Đã gọi validator của repo cho `qc/qc_form.csv` và `qc/review_log.csv`; đủ 8 câu, cột, trạng thái, tên ảnh manifest và reviewer.

## 7. Hoàn tất review log và chốt sửa

- [x] Dùng đúng tiêu đề/cột image,issue,status,reason,reviewer; lưu UTF-8 CSV, phân tách bằng dấu phẩy hoặc chấm phẩy. Đã đọc lại CSV sau chỉnh sửa, không có dòng sai số cột.
- [x] Với lỗi checker hiện có, đã lấy `file_name` chính xác từ `issues.csv` của các lượt check cá nhân/noisy: wa11, wa12, wa14, wa19 và wa04/wa08; tên ảnh trong log khớp manifest.
- [x] Rà log 44 dòng dữ liệu. Đã cập nhật kết quả Khôi, phản hồi after Mạnh, handoff Bùi/Giang và kiểm nhóm after: 6 fixed, 29 confirmed, 7 open, 2 ignored. Các mục open gồm belt/harness wa13/15/17/18/19/20 và mismatch áp dụng belt wa11.
- [x] Trạng thái hiện tại: 2 ignored, 29 confirmed, 6 fixed, 7 open. Wa05 đã confirmed; XML nhóm after đã có và được kiểm.
- [x] wa13/wa20: person child và pose tương ứng hiện cùng ảnh/seat trong OMS/pose after nhóm; pose ID12 wa13 và ID13 wa20 được review theo đề xuất occluded của Mạnh.
- [x] 39 dòng của Reviewer ghi `quangts2531`; 5 dòng còn lại ghi nhận handoff Giang. Cấu trúc CSV đã được đọc lại sau khi cập nhật.
- [x] Đã ghi REVIEW `R_PENDING` wa04/wa08/wa12/wa13/wa15/wa17/wa18/wa20, `R_DUP_SEAT` wa14 và bất đồng independent pose/OMS có bằng chứng vào log. Wa11 có decision `unknown` confirmed nhưng after còn `not_fastened`; wa12 `can_review=true` confirmed.
- [x] Phần Khôi: sau PR #8, wa01–wa04 fixed theo ảnh và wa05 được Khôi xác nhận, Reviewer confirmed. OMS/pose after nhóm đã được kiểm riêng.
- [x] Phần Giang: cập nhật các dòng wa08–wa10, wa13 và wa20 bằng kết quả cấu trúc và ảnh; wa08 belt và pose đã adjudicate/confirmed, wa13/20 liên kết đã kiểm trong after.
- [x] Còn 7 dòng open; mỗi dòng có ảnh, handoff, lý do và đầu việc cụ thể. Đã đề xuất Hold, không Release.

## 8. Chạy checker, so sánh và lưu kết quả

Các lệnh đã chạy cho cả bộ before và after, từ thư mục gốc repo:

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

- [x] Đã mở summary/issues của các lượt cá nhân/noisy (Khôi before/after, Giang, Mạnh, Bùi) và kiểm checker findings trên ảnh. Checker nhóm before: OMS 20 ảnh/39 box/0 ERROR/8 REVIEW; pose 8 ảnh/8 skeleton/0 ERROR/0 REVIEW. Checker nhóm after: OMS 20 ảnh/40 box/0 ERROR/8 REVIEW (`R_PENDING` wa04/08/12/13/15/17/18/20); pose 8 ảnh/8 skeleton/0 ERROR/0 REVIEW. Reports before/after lưu dưới `reports/` (ignored).
- [x] Khôi OMS: before 5 ảnh/6 box; after 5 ảnh/7 box; cả hai 0 ERROR, before không có REVIEW và after có 1 REVIEW (`R_PENDING` wa04). Khôi pose: before 4 frame/3 skeleton, after 4 frame/3 skeleton, cả hai 0 ERROR/0 REVIEW.
- [x] Đã so before/after riêng Khôi: OMS after mở rộng wa02 tới xbr=960, bỏ occluded hai person wa03 và thêm child_seat wa05. Pose after gỡ skeleton S3 wa03, sửa keypoint wa01/wa03 S5/wa04; Reviewer xác nhận các sửa wa01–wa04 và wa05 theo Khôi. Đây không phải compare nhóm.
- [x] Giang after QC: OMS 5 ảnh/9 box/0 ERROR/1 REVIEW (`R_PENDING` wa08); pose 4 ảnh/5 skeleton/0 ERROR/0 REVIEW. Cả 5 skeleton IN_SCOPE; wa08 belt và pose đã review bằng ảnh/crop, wa13/20 liên kết đã kiểm trong XML nhóm after.
- [x] Noisy prelabel wa11–wa20: đã normalize/check riêng; kết quả 10 ảnh, 19 box, 0 pose, 3 ERROR và 1 REVIEW. ERROR: wa11 `E_SEAT_LAYOUT`, wa12 `E_SCHEMA` thiếu belt, wa19 `E_SCHEMA` thiếu belt; REVIEW: wa14 `R_DUP_SEAT`. Đây là kiểm tra prelabel để tìm điểm cần sửa, không phải kết quả bản cuối.
- [x] Đã mở `summary.json`/`issues.csv` của các lượt Khôi, Giang, noisy, Mạnh, Bùi và nhóm before/after; review checker findings bằng ảnh. OMS Mạnh ban đầu và after: 5 ảnh/14 box/0 ERROR/4 REVIEW; pose: 3 ảnh/4 skeleton/0 ERROR/0 REVIEW. Nhóm after đã chạy checker riêng.
- [x] Đã chạy checker riêng cho handoff Bùi: 10 ảnh, 24 box, 0 ERROR, 6 REVIEW (`R_PENDING` wa12/13/15/17/18/20). Checker OMS after cá nhân Khôi: 5 ảnh/7 box/0 ERROR/1 REVIEW (`R_PENDING` wa04); pose after: 4 ảnh/3 skeleton/0 ERROR/0 REVIEW. Box wa05 đã được Khôi xác nhận và Reviewer accepted.
- [x] Checker before/after không phát hiện ERROR về schema, tọa độ box, seat layout hoặc ID pose; các mục belt chưa chốt được giữ trong review log, không bị xem là checker ERROR.
- [x] Đã phân loại REVIEW trên OMS after nhóm: `R_PENDING` wa04/08/12/13/15/17/18/20 là cảnh báo dự kiến do `can_review=true`; wa14 duplicate đã được deduplicate. Không có ERROR.
- [x] Đã dùng compare cho Khôi và compare nhóm before/after. Nhóm OMS: 39→40 box; nhóm pose giữ 8 skeleton; cả hai before/after đều 0 ERROR.
- [x] Không chạy metrics vì repo không có gold riêng do Coach cung cấp; không tự bịa `n_bad`, `n` hoặc độ chính xác.
- [x] Đã ghi lệnh và kết quả checker vào báo cáo nhóm; ảnh lớp/zip/prelabel không nằm trong danh sách stage.

## 9. Chốt XML nhóm và kiểm bài nộp

- [x] Đã nhận và kiểm **exports/after/oms.xml** với đủ 20 ảnh bài làm; XML không chứa skeleton.
- [x] Đã nhận và kiểm **exports/after/pose.xml** với đúng 8 ảnh pose-required; XML không chứa box OMS.
- [x] Đã kiểm **exports/before/oms.xml** và **exports/before/pose.xml**: đủ phạm vi 20/8 ảnh, normalize/check thành công; các đối tượng khớp nguồn cá nhân đã ghép.
- [x] Đã kiểm mỗi pose after có đúng một person box cùng ảnh và cùng seat trong OMS after; 8/8 skeleton khớp. `verify-submission` cũng kiểm tra liên kết pose-person.
- [x] Đã chạy `python -m oms_lab strip-metadata`; kết quả báo 0 file XML cần sửa. Nếu XML được export/sửa lại, cần chạy lại.
- [x] Đã chạy **python -m oms_lab verify-submission**; kiểm tra cấu trúc/schema và liên kết pose-person thành công. Validator nhắc QC evidence/report cần review; đây không phải xác nhận release.
- [x] **TEAM.md** có 5 thành viên (Khôi, Giang, Mạnh, Bùi Thị Thường và Nguyễn Việt Quang); cả năm MSSV đều có báo cáo cá nhân tương ứng.
- [x] Đã thay mẫu **report/team/group_report.md** bằng báo cáo trạng thái Reviewer gồm seat map/dataset, kết quả before/after, QC, các vấn đề còn mở, phân công và lệnh checker đã chạy; ghi rõ Hold và đầu vào còn thiếu.
- [x] Đã cập nhật kết quả kiểm chéo và QC hiện tại vào báo cáo Reviewer và báo cáo nhóm; các kết luận gắn với review log. Wa11 là mismatch đã ghi rõ giữa quyết định reviewer và OMS after.
- [x] Hoàn tất báo cáo cuối Reviewer ở trạng thái **Hold**, ghi rõ mismatch wa11, sáu mục belt/harness còn open, giới hạn CVAT/gold và đầu vào cần để tiếp tục. Đây là báo cáo chốt trạng thái hiện tại; đóng QC và báo cáo Release/Rework vẫn chờ các đầu vào tương ứng.
- [x] Bản Khôi mới nhất được merge ở commit `ac2d054` (PR #8). Checker outputs được tạo dưới `work/` và `reports/` đang ignore; không thêm ảnh lớp, zip hoặc prelabel vào Git. `plan.md` là tài liệu reviewer, không thuộc danh sách nộp theo SUBMISSION.md.
- [ ] Rà và stage bộ nộp cuối sau khi xử lý mismatch wa11 và đóng các mục QC còn mở; hai XML after và roster đã có. Giữ ảnh lớp, zip, prelabel và tệp calibration riêng ngoài fork.

## 10. Quy tắc đề xuất Release / Hold / Rework

- [ ] Xin Coach cung cấp kết quả đối chiếu gold của đúng class-a để có n_bad, n, tỷ lệ lỗi box và accuracy thuộc tính được chấm. Checker cấu trúc không thay thế phép chấm gold.
- [ ] Đề xuất **Rework** nếu tỷ lệ lỗi box trên 10%, có ít nhất 3 đơn vị cùng kiểu lỗi, hoặc gold có trẻ bị bỏ sót/gán nhầm adult/lớp khác.
- [x] Đã đề xuất **Hold** theo điều kiện hiện có: wa11 after chưa khớp quyết định reviewer và belt/harness wa13/15/17/18/19/20 còn open; QC có 7 yes/1 no và còn 7 mục open. Không suy ra tỷ lệ lỗi/gold khi chưa có gold.
- [ ] Chỉ đề xuất **Release** khi tỷ lệ lỗi box không quá 5%, mọi thuộc tính được chấm đạt ít nhất 98%, review log đã được xử lý và hồ sơ QC đủ bằng chứng.
- [x] Báo cáo ghi đây là đề xuất Reviewer `quangts2531`; Coach là người xác nhận gold/điểm và quyết định bàn giao cuối.
- [x] Báo cáo nhóm nêu giới hạn: ảnh render SVIRO, không có trẻ thật; belt chưa được gold adjudicate; pose gold không bao phủ đủ 17 điểm.
- [x] Đề xuất **Hold**: ảnh gốc đã xem, QC đủ 8 câu (7 yes/1 no); cả bốn XML đã checker/compare/verify, nhưng còn wa11 mismatch và 7 mục open. Roster hiện có 5 thành viên. Chưa có gold Coach nên chưa thể tính tỷ lệ lỗi hoặc chốt Rework/Release.

## Tình trạng handoff và việc còn cần từ bốn thành viên

Họ tên, MSSV, GitHub, vai trò và báo cáo cá nhân của bốn người hiện đã có trong `TEAM.md`/`report/team/`. Bảng dưới ghi nhận cập nhật mới nhất hiện có và phần handoff còn thiếu; không gán `viewer1102` cho người khác ngoài Bùi Thị Thường.

| Thành viên | Nguồn đã có | Cần xác nhận hoặc bàn giao tiếp |
|---|---|---|
| Lê Tuấn Khôi | OMS/pose cá nhân wa01–wa05, PR #8 đã sửa và được Reviewer kiểm; checker OMS 5 ảnh/7 box/0 ERROR/1 REVIEW, pose 4 ảnh/3 skeleton/0 ERROR/0 REVIEW. Khôi đã xác nhận box wa05 và Reviewer đóng mục. | Không còn thiếu xác nhận từ Khôi cho wa05. |
| Nguyễn Trường Giang | OMS/pose wa06–wa10, pose wa08/wa09/wa13/wa20; after cập nhật ở commit `4a6bd3e`; báo cáo | Đã cung cấp căn cứ cho belt child S3 wa08 (`not_fastened`) và cập nhật pose IDs1/2; Reviewer kiểm ảnh/crop, confirmed cả hai. Liên kết wa13/wa20 đã kiểm trong XML nhóm after. |
| Phạm Đức Mạnh | OMS/pose độc lập wa08/11/13/15/17, QC evidence, báo cáo; after mới ở commit `201a370` | Reviewer chốt `belt=unknown` cho S5 wa11 theo ảnh/GUIDELINE; đồng thuận với pose wa08 child S3 IDs1/2 `occluded` của Giang; các pose adult S5 IDs6/7/12/13, wa13 ID12, wa20 ID13 đã review. |
| Bùi Thị Thường (`viewer1102`) | OMS wa11–wa20, báo cáo; checker 10 ảnh/24 box/0 ERROR/6 REVIEW | Đã chốt `can_review=false` ở wa11 và `can_review=true` trên adult S3 wa12; không đổi XML handoff. Belt S5 wa11 được Reviewer chốt `unknown`, nhưng OMS after nhóm còn `not_fastened`; person wa13 S3/wa20 S5 đã được ghép và kiểm. |

- [x] Đã nhận bản ghép lượt đầu tại `exports/before/oms.xml` và `exports/before/pose.xml`; đối chiếu theo từng đối tượng cho thấy nội dung ghép đúng bằng nguồn Khôi/Giang/Bùi theo phạm vi. Không dựng lại hoặc chỉnh bản before.
- [x] Người ghép đã xuất `exports/after/oms.xml` và `exports/after/pose.xml`; Reviewer kiểm ảnh, 8 liên kết person/seat, checker và compare. Còn cần xử lý các mục belt/harness open và mismatch wa11 trước khi đóng review log.

## Tiêu chí hoàn tất checklist

- [x] Hai bản before và hai bản after đúng phạm vi; checker báo 0 ERROR cho cả bốn file. Còn các mục review semantic được ghi riêng.
- [x] Cả 8 câu QC có câu trả lời, Reviewer và bằng chứng; 7 dòng open, 6 fixed, 29 confirmed, 2 ignored trong review log.
- [x] Các cảnh wa08–wa20 đã được xem qua nguồn cá nhân/prelabel và XML after; belt wa08 child S3 đã confirmed `not_fastened`, pose wa08 child IDs1/2 đã confirmed `occluded`; belt wa11 S5 đã adjudicate `unknown` nhưng chưa áp dụng ở after. Belt/harness wa13/wa15/wa17/wa18/wa19/wa20 còn open; `can_review` wa11/wa12 đã chốt. Wa05/wa09/wa10 đã xác nhận.
- [x] Báo cáo nhóm nêu Hold, phân biệt checker với gold và không đưa số điểm chưa được Coach cung cấp.
- [x] Đã chạy `verify-submission`; schema/cấu trúc và liên kết pose-person hợp lệ. Đã kiểm hiện diện các tệp nhóm yêu cầu trong SUBMISSION.md. Validator vẫn báo cần review pose coverage/QC evidence/reports, nên bộ hồ sơ được xác nhận đủ tệp nhưng chưa đủ điều kiện Release.

## Trạng thái review phần Khôi

- [x] Đã đọc hai cặp XML cá nhân, báo cáo cá nhân, manifest, seat map và review log của nhánh remote **2A202603024/annotator-a**, cùng handoff độc lập Mạnh.
- [x] Đã chạy checker cho riêng phần cá nhân wa01–wa05 và ghi kết quả cấu trúc vào review log.
- [x] JPEG gốc wa01–wa05 đã cài và xem trực tiếp. Kết luận từng ảnh được ghi trong review log; Khôi xác nhận box child_seat S3 wa05 và Reviewer đã đóng mục.
- [x] Đã kiểm bản Khôi cập nhật trong PR #8 (`ac2d054`): các sửa wa01–wa04 đã xác nhận; box wa05 được Khôi xác nhận, Reviewer accepted. Checker OMS/pose after không có ERROR; XML nhóm after đã được kiểm riêng.
- [x] Đã xác nhận checkout hiện tại là **2A202603056**; cập nhật mới nhất của Khôi đã merge ở commit `ac2d054`. Các sửa đổi trước của Reviewer nằm trong commit hiện tại; phần rà soát bổ sung này còn ở working tree.
- [x] Đã xác nhận cập nhật review nằm trên working tree nhánh Reviewer `2A202603056`. Chưa chuyển sang nhánh remote **2A202603024/annotator-a** vì chưa có yêu cầu chuyển và đó là nhánh làm việc của thành viên khác; trạng thái này được giữ làm handoff, không xem là thiếu dữ liệu review.

## Trạng thái review phần Giang

- [x] Đã chạy checker trên XML Giang và Mạnh; ghi kết quả wa08–wa10/13/20 và đối chiếu độc lập pose wa08/13/20 vào review log.
- [x] JPEG gốc wa08–wa20 đã xem; wa09/10 xác nhận; OMS Bùi wa11–wa20, after OMS/pose Mạnh, cập nhật Giang và OMS/pose after nhóm đã được kiểm. Đã chốt can_review=false ở wa11, true ở wa12; belt wa08 child S3=`not_fastened`; pose wa08 IDs1/2=`occluded`. Belt wa11=`unknown` nhưng after chưa đồng bộ. Còn mở belt/harness wa13/wa15/wa17/wa18/wa19/wa20.
- [x] OMS after nhóm xác nhận wa13 S3/wa20 S5 cùng seat với pose; không còn thiếu XML merge cho hai liên kết này.

## Đầu vào còn thiếu để đóng các mục open

Các kiểm tra có thể làm từ repo, handoff cá nhân, ảnh và XML nhóm after đã được làm, gồm Khôi after, Mạnh after, các liên kết person/seat, wa14 deduplicate, wa18 thiếu person và wa19 đổi sang item. Các mục dưới đây cần quyết định/căn cứ còn thiếu; không được dựng bằng cách chọn tùy ý từ XML cá nhân:

| Task / ảnh | Đã xác nhận | Còn thiếu để hoàn tất |
|---|---|---|
| OMS/pose nhóm before (20/8 ảnh) | Có tại `exports/before/`; checker OMS 20 ảnh/39 box/0 ERROR/8 REVIEW và pose 8 ảnh/8 skeleton/0 ERROR/0 REVIEW. Nội dung khớp chính xác các handoff cá nhân đã ghép; 8/8 skeleton có person OMS cùng ảnh+seat. | Không còn thiếu đầu vào before. Giữ nguyên hai file; nếu nhóm xác nhận nguồn/phiên bản khác thì cần ghi rõ, không sửa âm thầm. |
| OMS/pose nhóm after, compare và verify | Hai XML after có đủ phạm vi; checker OMS 20 ảnh/40 box/0 ERROR/8 REVIEW, pose 8 ảnh/8 skeleton/0 ERROR/0 REVIEW; 8/8 liên kết pose-person khớp; compare, strip-metadata và `verify-submission` đã chạy. | Chỉ chạy lại nếu XML thay đổi; xử lý mismatch wa11 và các mục review semantic còn mở trước bàn giao. |
| wa05 child_seat S3 | Box (0,365)-(384,639) có trong OMS after nhóm; Khôi xác nhận biên và Reviewer confirmed. | Không còn thiếu đầu vào cho wa05. |
| wa08 OMS child S3 belt/harness | Giang đối chiếu mẫu booster xanh trong d22_d03/d22_wa16; ghế không có harness, dây 3 điểm rủ sau ghế và vùng vai-ngực không có dây chéo. Reviewer xem lại wa08, confirmed `not_fastened`; OMS after đã khớp. | Đã hoàn tất, không còn thiếu đầu vào wa08 belt. |
| wa08 pose child S3 IDs 1/2 | Giang/Mạnh đồng thuận IDs1/2 `occluded`; crop xác nhận tóc che vùng mắt và đầu cúi; after pose ghi ID1=(268,324), ID2=(281,312), cùng ID7/12 đã review. | Đã hoàn tất, không còn thiếu căn cứ cho IDs1/2. |
| wa11 S5 belt | Reviewer đã chốt `unknown` theo ảnh/GUIDELINE vì mặt trước ngực và đường dây vai–hông bị khuất; `can_review=false` vẫn giữ nguyên. OMS after hiện còn `not_fastened`. | Người phụ trách XML after cần đồng bộ `belt=unknown` theo quyết định đã chốt; không sửa XML before/handoff cá nhân trong lần review này. |
| wa12 OMS | `can_review=true` và `belt=unknown` theo handoff Bùi; OMS after nhóm giữ adult S3 cùng item S5 và đúng thuộc tính. | Không còn thiếu đầu vào wa12; `R_PENDING` được giữ là cảnh báo checker dự kiến. |
| wa13/15/17/18/20 belt/harness | OMS after có person/seat; handoff hiện có ghi `not_fastened`, nhưng ảnh chưa đủ rõ để Reviewer kết luận trạng thái dây. | Với từng ảnh, cần căn cứ nhìn thấy đủ harness/đường belt hoặc adjudication có lý do theo GUIDELINE (ví dụ `unknown` khi vùng cần thiết bị khuất). |
| wa19 S5 belt | Handoff Bùi có `not_fastened`; wa19 túi S3 đã được sửa thành `item` và xác nhận trên ảnh. | Bằng chứng rõ về dây xe trên person S5 để chốt belt; dây xanh nhìn thấy là phần yếm/quần áo, chưa chứng minh trạng thái belt. |
| CVAT task source/access | Server `localhost:8080` hoạt động; trang `/tasks/39` và `/tasks/40` trả HTTP 200. | API `/api/tasks/39` và `/api/tasks/40` trả HTTP 401 trong phiên command line chưa đăng nhập. Cần phiên CVAT đã xác thực để kiểm tra nguồn JPEG và quyền thành viên; hiện chưa thể kết luận hai mục này. |
| Gold/Rework/Release | Checker và QC cá nhân đã chạy; không có gold class-a trong repo. | Coach cung cấp gold/kết quả chấm class-a (`n_bad`, `n` và thuộc tính được chấm). Chưa thể đề xuất Rework/Release theo ngưỡng khi thiếu dữ liệu đó. |
