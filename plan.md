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
- **qc/review_log.csv** hiện có 38 dòng dữ liệu: 19 open, 6 fixed, 11 confirmed và 2 ignored; 33 dòng Reviewer `quangts2531` và 5 ghi nhận handoff của Giang. Khôi after: OMS 5 ảnh/7 box/0 ERROR/1 REVIEW (`R_PENDING` wa04), pose 4 ảnh/3 skeleton/0 ERROR/0 REVIEW. Mạnh có handoff after mới tại commit `201a370`: OMS 5 ảnh/14 box/0 ERROR/4 REVIEW, pose 3 ảnh/4 skeleton/0 ERROR/0 REVIEW. Chưa có XML nhóm before/after.
- Repo hiện chỉ có các XML cá nhân trong **exports/personal/**; chưa có bộ XML nhóm ở **exports/before/** và **exports/after/**.
- **qc/qc_form.csv** đã được tạo với đủ 8 câu, bằng chứng và Reviewer. Cả 8 câu trả lời hiện là **no**, phản ánh các lỗi đã thấy và việc chưa có XML nhóm cuối; đây là phiếu QC trạng thái hiện tại, chưa phải chấp thuận bàn giao.
- **TEAM.md** hiện có 5 thành viên: Khôi, Giang, Mạnh, Bùi Thị Thường (`viewer1102`) và Nguyễn Việt Quang (`quangts2531`); báo cáo cá nhân của cả năm người có trong `report/team/`. Thông tin định danh đã được ghi cho cả nhóm.
- Đã cài pack class-a, kiểm tra checksum đủ 20 JPEG và xem ảnh wa01–wa20. Với wa11–wa20, **work_noisy.xml** vẫn chỉ là prelabel. Handoff OMS Bùi có đủ wa11–wa20; handoff độc lập Mạnh mới nhất là commit `201a370`, gồm after OMS/pose và phản hồi QC. Wa11 belt S5 vẫn bất đồng giữa hai handoff; `can_review` wa11/wa12 đã chốt. Bùi và Mạnh đều có person wa13 S3; Bùi có person wa20 S5; chưa ghép vào XML nhóm.
- Checker riêng cho noisy prelabel wa11–wa20 báo 10 ảnh, 19 box, 3 ERROR, 1 REVIEW: wa11 `E_SEAT_LAYOUT`; wa12 và wa19 `E_SCHEMA` thiếu belt; wa14 `R_DUP_SEAT`. Không dùng các prelabel này làm bản nộp.
- Reviewer đã xem trực tiếp các nhãn cá nhân, gồm handoff after của Mạnh và Bùi wa11–wa20. Đã chấp nhận quyết định pose Mạnh cho wa08 adult S5 IDs 6/7/12/13, wa13 S3 ID12 và wa20 S5 ID13; ở wa08 child S3 chấp nhận IDs 7/12, còn IDs 1/2 để open do ảnh không đủ rõ. Chưa có XML nhóm sau adjudication để xác nhận đã ghép.

## 2. Ưu tiên xử lý theo mức độ

### P0 — Chốt dữ liệu có nguy cơ bỏ sót người

- [x] **wa13:** đã xem ảnh gốc; xác nhận trẻ sơ sinh trong child_seat S3 và skeleton đủ scope. Handoff Bùi và lượt độc lập Mạnh đều có person S3 (`age=child`, `can_review=true`); box người có IoU 0.988 và thuộc tính trùng. Chưa có XML nhóm để xác nhận ghép.
- [x] **wa20:** đã xem ảnh gốc; xác nhận trẻ trong child_seat S5, ghế S3 trống và skeleton S5 đủ scope. Handoff Bùi có person S5 (`age=child`, `can_review=true`) cùng child_seat S5; chưa có XML nhóm để xác nhận ghép.
- [ ] Ghép và xác nhận OMS nhóm cuối wa13/wa20: handoff Bùi có person cùng seat với pose; Mạnh cũng có person wa13 S3. Chưa có XML nhóm để xác nhận đã ghép.
- [ ] Nếu một trong hai trẻ vẫn thiếu hoặc bị gán nhầm ở bản cuối, ghi rõ bằng chứng và chuyển đề xuất sang Rework; rubric coi bỏ sót hoặc gán sai trẻ trong gold là điều kiện Rework.
- [ ] Thu đủ OMS/pose lượt đầu của nhóm và đối chiếu wa11/13/15/17 với lượt Mạnh; sau đó giữ nguyên nguồn và lưu bản nhóm đầu tiên vào **exports/before/** trước khi sửa.

### P1 — Giải quyết các dòng review đang mở và bất đồng

- [x] **wa08 — review hai lượt OMS:** đã đối chiếu Giang/Mạnh và ảnh. Person child S3, adult S5 và seat đúng; box người gần trùng. Reviewer xác nhận adult S5 `occluded=0` của Mạnh phù hợp ảnh. Belt/harness trẻ chưa đủ căn cứ; bất đồng belt và việc ghép vào bản nhóm vẫn open.
- [x] Phần XML cá nhân Giang ở wa08 có person child S3 với can_review=true; checker báo R_PENDING dự kiến, 0 ERROR. Ảnh đã được xem; cần người gán xác nhận belt/harness trước khi đóng mục.
- [x] **wa09:** ảnh gốc đã được xem, xác nhận child_seat trống S3 và person S5; pose S5 có 6 điểm visible và ID 5 visible. Log ghi confirmed cho nhận định này.
- [x] Phần pose Giang ở wa09 đạt IN_SCOPE theo checker: 6 điểm visible và ID 5 là điểm đầu visible; vị trí các điểm và vùng tối đã được kiểm bằng ảnh.
- [x] **wa10:** ảnh gốc đã được xem; xác nhận thùng carton S3 và balo tối S5 là hai item riêng, mỗi vật có box riêng. Log ghi confirmed.
- [x] XML cá nhân Giang có hai box item riêng cho wa10 (S3 và S5), checker không báo lỗi cấu trúc; chưa xác nhận vật thể bằng ảnh.
- [x] **wa05:** ảnh tăng sáng cho thấy child_seat trống S3, không thấy person. Khôi đã thêm box (0,365)-(384,639); Reviewer kiểm overlay, box bao vùng ghế nhìn thấy nhưng biên trong vùng tối chưa đủ rõ để đóng. Giữ open; chưa có XML nhóm cuối.
- [x] Sau PR #8 của Khôi, Reviewer đã kiểm lại wa01–wa04: pose wa01 ID 4–5, wa03 S5 IDs 2–5 và wa04 IDs 4–5 phù hợp ảnh; OMS wa02 xbr=960 và occluded wa03 S3/S5=0 phù hợp. Các mục này đã chuyển fixed; wa05 vẫn open về biên box.
- [x] Đã review XML after độc lập Mạnh (commit `201a370`) và handoff Bùi. So sánh OMS trực tiếp ở wa08 và wa11/13/15/17; wa11 S5 còn bất đồng belt, các thuộc tính khác ở wa13/15/17 trùng. Pose after Mạnh được xem lại: chấp nhận adult S5 wa08 IDs 6/7/12/13 và wa13/20 ID hông theo trạng thái occluded; wa08 child S3 IDs 1/2 còn open.
- [x] Đã xem toàn bộ 20 ảnh gốc và các nhãn hiện có: wa01–wa10 cá nhân, noisy prelabel wa11–wa20, OMS cá nhân Bùi wa11–wa20 và lượt độc lập Mạnh. Các chỗ lệch đã ghi log; XML nhóm cuối vẫn chưa có để chốt.

## 3. Chuẩn bị đầu vào và bảo toàn bản gốc

- [x] Xác nhận gói class-a và tiền tố ảnh d22_wa. Manifest có 20 ảnh split=work cùng 10 ảnh demo/calibration; phần Khôi đang review gồm wa01–wa05.
- [x] Cài JPEG gốc từ pack class-a; installer xác nhận đủ 20 ảnh theo manifest/checksum. Đã xem trực tiếp ảnh wa01–wa20, gồm vùng tối sau khi tăng sáng tạm để xem; ảnh tăng sáng chỉ dùng kiểm tra, không thay ảnh gốc.
- [x] Các frame trong mọi XML cá nhân và noisy prelabel đã normalize đều có kích thước 960×640 khớp manifest; nguồn ảnh trực tiếp trong task CVAT chưa kiểm được vì task không truy cập được trong phiên review.
- [ ] Xác nhận ảnh dùng trong CVAT là JPEG gốc của gói lớp, giữ nguyên tên và kích thước. Nếu kích thước XML khác manifest, xuất lại từ task dùng ảnh gốc.
- [ ] Kiểm tra quyền xem/sửa task CVAT của người gán và Reviewer trước khi bắt đầu review.
- [ ] Nhận XML OMS đầu tiên cho đủ 20 ảnh và XML pose đầu tiên cho đủ 8 ảnh; kiểm tra đúng định dạng CVAT for images 1.1.
- [x] Đã nhận và lưu nguyên trạng các XML OMS độc lập wa08/11/13/15/17 và pose wa08/13/20 của Mạnh, kèm report/QC evidence; nguồn origin/main được giữ nguyên. Đã chạy checker và so ảnh; đối chiếu đủ hai lượt OMS vẫn thiếu ở bốn ảnh ngoài wa08.
- [x] Các XML cá nhân Khôi/Giang, độc lập Mạnh và OMS handoff của Bùi lưu riêng trong `exports/personal/`; prelabel gốc giữ ở `data/prelabels/`. Lượt review không ghi đè XML nguồn.
- [ ] Xuất/copy bản nhóm đầu tiên vào **exports/before/oms.xml** và **exports/before/pose.xml**; bảo đảm đây là bản trước khi Reviewer sửa.
- [x] Đã rà danh sách stage và working tree: không có JPEG, zip, prelabel hoặc thông tin đăng nhập. Giữ dữ liệu lớp ngoài các tệp được theo dõi.

## 4. Review OMS cho 20 ảnh

### 4.1 Kiểm đủ đối tượng và box

- [x] Đã duyệt trực tiếp cả 20 ảnh gốc, gồm vùng tối wa05/wa09 và wa11–wa20. Handoff Bùi wa11–wa20 đã qua checker và được xem bằng overlay; các điểm còn mở về belt wa11 và đối chiếu độc lập wa13/15/17; `can_review` wa11/wa12 đã chốt và liên kết wa20 được ghi trong review log. Đối chiếu nhãn cuối nhóm còn chờ XML nhóm.
- [x] Đã kiểm độ đầy đủ person trên các nguồn hiện có: Mạnh và Bùi đều có person ở wa11 S5, wa13 S3, wa17 S3; Bùi có person ở wa18 S3 và wa20 S5. Noisy prelabel vẫn thiếu một số person; XML nhóm cuối chưa có để xác nhận đã ghép.
- [x] Đã kiểm child_seat kể cả ghế trống; Khôi thêm child_seat S3 wa05 trong OMS after. Reviewer đã kiểm ảnh tăng sáng và overlay; biên vẫn open vì vùng tối khó xác nhận. Chưa có XML nhóm cuối.
- [x] Đã rà item hiện có trên ảnh: wa10 có carton S3 và balo S5 tách riêng; wa19 có túi xách S3 bị gán person và cần đổi class. Checker không báo `R_SMALL_ITEM` cho các bộ hiện có.
- [x] Đã xem các box cá nhân, noisy prelabel, Mạnh và Bùi trên ảnh; box wa02 `xbr=960` và occluded wa03 S3/S5=0 đã được kiểm và đánh dấu fixed; box wa05 còn open về biên. Noisy wa11 thiếu person/seat sai, wa14 trùng box và các mục còn lại vẫn ghi trong review log. So sánh viewer/Mạnh cho thấy belt S5 wa11 khác nhau; Bùi wa12 có adult `can_review=true` đã chốt. XML nhóm cuối chưa có.
- [x] Đã chạy checker trên XML Khôi/Giang, noisy prelabel, Mạnh và Bùi: không có `E_BBOX` trên các lượt kiểm hiện có. Noisy prelabel báo wa11 `E_SEAT_LAYOUT`, wa12/wa19 `E_SCHEMA` thiếu belt; Bùi có 6 `R_PENDING` (wa12/13/15/17/18/20). Chưa có OMS nhóm để xác nhận các sửa cuối.
- [x] Phần Khôi wa01–wa05: checker trước đây ghi nhận 6 box; bản after mới có 7 box/5 ảnh, 0 ERROR và 1 REVIEW. Reviewer kiểm ảnh các cập nhật mới; wa05 còn open về biên child_seat.
- [x] Phần Giang trong XML cá nhân: checker đã xác nhận 9 box trên 7 ảnh không có ERROR cấu trúc/tọa độ; ảnh đã được xem trực tiếp và các mục còn nghi vấn ghi trong log.
- [x] Đã đối chiếu trực quan các nhãn OMS cá nhân đang có với ảnh gốc: wa01–wa05 và wa06–wa10. Phát hiện và ghi các mục cần sửa/đối chiếu trong review log; chưa kiểm được bản cuối nhóm.
- [x] Đã xem ảnh wa11–wa20, noisy prelabel, Mạnh và handoff Bùi. Bùi có person ở wa11/13/15/17/18/20 và item S5 wa12; checker báo 0 ERROR, 6 REVIEW. Wa11 belt S5 còn khác biệt; `can_review=true` wa12 đã chốt. Các nguồn vẫn cần ghép và kiểm trên bản nhóm cuối.

### 4.2 Kiểm thuộc tính OMS

- [x] Đã rà seat của các nhãn theo seat map S3/S4/S5; noisy prelabel wa11 gán S1 không hợp lệ (`E_SEAT_LAYOUT`), còn handoff Mạnh/Bùi đặt person tại S3/S5 phù hợp ảnh ở các frame đã so. Chờ OMS nhóm ghép.
- [x] Đã rà trường hợp nhiều person cùng seat ở wa14: ảnh có một adult S3 nhưng noisy prelabel vẽ hai box person gần trùng, không phải adult bế trẻ; yêu cầu giữ một box.
- [x] Đã đối chiếu age/can_review: wa04/wa08 và child ở wa13/15/17/18/20 có cờ review. Bùi và Mạnh cùng ghi wa15 là child/can_review=true; handoff Bùi wa12 là adult S3 với `can_review=true`, đã chốt theo quyết định ngày 09/12/2026.
- [x] Đã kiểm belt theo ảnh cho nhãn hiện có; wa08 harness chưa đủ căn cứ, wa11 S5 khác giữa Bùi (`not_fastened`) và Mạnh (`unknown`), wa12/wa19 noisy prelabel thiếu belt gây `E_SCHEMA`. Bùi wa12 adult S3 dùng `belt=unknown`; không tự suy belt từ cờ occluded.
- [x] Đã áp dụng quy tắc không dùng `occluded` làm bằng chứng belt đã thắt; câu hỏi belt/harness wa08 và wa12/wa19 được ghi rõ trong log.
- [x] Đã xác nhận từ tài liệu repo rằng belt chưa có gold adjudicate đủ để báo accuracy; không chạy metrics hoặc tự đưa số.
- [x] Đã kiểm thuộc tính/schema trên XML Khôi/Giang, noisy prelabel, Mạnh và Bùi; lỗi/câu hỏi gồm seat wa11, belt wa11/wa12/wa19; `can_review=true` trên adult S3 wa12 đã chốt. Wa15 child/can_review=true trùng ở hai handoff. Chưa có OMS nhóm cuối wa11–wa20.
- [x] Phần Giang trong XML cá nhân: các thuộc tính OMS có mặt và qua kiểm tra schema/seat của checker; đã đối chiếu ảnh, câu hỏi còn lại về belt/harness wa08 được ghi open.
- [x] Đã kiểm bằng mắt các thuộc tính OMS của XML cá nhân hiện có và ghi bất đồng/câu hỏi còn lại (wa02, wa03, wa08, belt wa11/wa12); với wa11/13/15/17 đã đối chiếu trực tiếp handoff Bùi và Mạnh. Handoff Bùi bao phủ wa11–wa20; vẫn cần XML nhóm để xác nhận.

### 4.3 Xử lý cờ checker

- [x] Đã rà cảnh báo trẻ: checker Bùi báo `R_PENDING` ở wa12/13/15/17/18/20. Wa13/15/17/18/20 là child với `can_review=true`; wa12 là adult S3 với cờ true đã được chốt; `R_PENDING` vẫn là cảnh báo checker. Không có `R_CHILD_REVIEW_FLAG` trong checker hiện có.
- [x] Đã adjudicate `R_PENDING` wa04/08/13/15/17 là cảnh báo dự kiến do child `can_review=true`; ghi lý do trong log, không coi là ERROR.
- [x] Đã xem `R_DUP_SEAT` wa14: hai box gần trùng cùng một adult, không phải người lớn bế trẻ; ghi yêu cầu deduplicate.
- [x] Các checker hiện có không báo `R_CHILD_DRIVER`; seat S1 không quan sát được và lỗi S1 wa11 đã được ghi riêng là `E_SEAT_LAYOUT`.
- [x] Các checker hiện có không báo `R_SMALL_ITEM`; wa10 item boxes đủ rõ, còn wa19 là lỗi class, không phải quyết định bỏ item nhỏ.

## 5. Review Pose 17

Danh sách pose-required của class-a là wa01, wa03, wa04, wa05, wa08, wa09, wa13 và wa20.

- [x] Đã kiểm phạm vi các tệp pose cá nhân: Khôi có 4 ảnh wa01/03/04/05, Giang có 4 ảnh wa08/09/13/20, đúng 8 tên pose-required khi ghép. OMS nguồn hiện có Khôi wa01–05, Giang wa06–10, Bùi wa11–20 và lượt độc lập Mạnh; chưa phải XML nhóm.
- [x] Đã ghép pose và OMS theo ảnh+seat: khớp ở wa01, wa03 S5, wa04, wa08, wa09, wa13 S3 và wa20 S5; wa03 S3 không đủ scope. Handoff Bùi cung cấp person wa13/20 cùng seat với pose; chưa có OMS nhóm cuối để xác nhận hai liên kết sau khi ghép.
- [x] Checker cấu trúc xác nhận mỗi skeleton hiện có đúng 17 ID duy nhất; các checker pose cá nhân không báo `E_POSE_IDS`.
- [x] Đã kiểm bằng mắt tọa độ visible trên các skeleton Khôi trước và sau cập nhật. Các sửa ID tai wa01/wa04 và mắt/tai wa03 S5 được kiểm overlay, đánh dấu fixed; skeleton S3 wa03 đã gỡ vì OUT_OF_SCOPE.
- [x] Đã kiểm trạng thái outside/occluded trên các skeleton Khôi. Bản after hiện đặt tai wa01/wa04 là `occluded`, mắt wa03 S5 `visible`, tai wa03 S5 `occluded`; Reviewer kiểm overlay và đánh dấu các sửa này fixed. Các ID ngoài khung khác được giữ outside.
- [x] Đã áp dụng quy tắc scope: trước cập nhật, skeleton S3 wa03 có ID 1–5 outside nên OUT_OF_SCOPE dù có 6 visible; Khôi đã gỡ skeleton này khỏi after, giữ box OMS.
- [x] Đã kiểm ca không đủ scope wa03 S3: head bị cắt và ID 1–5 outside. Bản after đã gỡ skeleton S3, giữ box OMS; Reviewer xác nhận phù hợp và đánh dấu fixed.
- [x] Đã rà các ca pose trong log bằng overlay có đánh số ID: wa01, wa03 S3/S5, wa04, wa08, wa09, wa13 và wa20. Các sửa đổi và liên kết OMS còn thiếu đều ghi trong log.
- [x] Đã kiểm bằng mắt các pose cá nhân hiện có và overlay các sửa mới của Khôi. Checker chỉ kiểm cấu trúc ID, trạng thái, tọa độ cơ bản và cảnh báo scope; repo không có pose gold cho toàn bộ 17 điểm để Reviewer tuyên bố PCK đầy đủ.
- [x] Phần Khôi: checker bản after xác nhận 3 skeleton trên 4 ảnh, không có ERROR/REVIEW; checker không xác nhận độ chính xác vị trí keypoint.
- [x] Phần Giang: checker xác nhận 5 skeleton có ID/trạng thái/tọa độ hợp lệ; 5/5 IN_SCOPE. Reviewer đã kiểm vị trí bằng ảnh; wa08 belt/harness và liên kết OMS wa13/wa20 còn chờ XML nhóm.
- [ ] Ghép pose wa13/wa20 với OMS nhóm cuối: handoff Bùi và pose Giang cùng ghi seat S3 ở wa13, S5 ở wa20; cần giữ person cùng ảnh+seat trong XML nhóm và kiểm lại sau khi ghép.
- [x] Phần Khôi wa03, skeleton S3: đã gỡ skeleton khỏi bản after vì ID 1–5 outside và đầu bị cắt; Reviewer đã xác nhận bằng ảnh, giữ box OMS và đánh dấu fixed.
- [x] Đã xem trực tiếp pose Khôi sau PR #8: wa01 ID 4–5, wa03 S5 IDs 2–5 và wa04 IDs 4–5 được kiểm overlay và đánh dấu fixed; bản nhóm cuối vẫn cần ghép/review.

## 6. Hoàn tất phiếu QC 4

- [x] Tạo **qc/qc_form.csv** theo mẫu; giữ đúng thứ tự cột item,question,answer,evidence,reviewer.
- [x] Điền đủ 8 dòng một lần mỗi mục; câu trả lời chỉ dùng yes/no/N/A, mỗi dòng có bằng chứng và Reviewer.
- [x] **Mục 1 — Person:** trả lời no; noisy prelabel thiếu person ở một số ảnh, nhưng handoff Bùi và Mạnh bổ sung các trường hợp wa11/13/15/17/18/20. Chưa xác nhận toàn bộ trong OMS nhóm cuối.
- [x] **Mục 2 — Child seat:** trả lời no; box child_seat S3 wa05 đã có và được Reviewer xem, nhưng biên trong vùng tối còn open và chưa có XML nhóm cuối đủ 20 ảnh.
- [x] **Mục 3 — Seat:** trả lời no; noisy prelabel wa11 gán S1 sai; handoff Bùi và Mạnh có person S3/S5 khớp ảnh, chờ ghép OMS cuối.
- [x] **Mục 4 — Age/can_review:** trả lời no; wa15 child/can_review=true trùng ở hai handoff; wa12 adult S3 có `can_review=true` đã chốt; XML nhóm cuối chưa có để xác nhận ghép.
- [x] **Mục 5 — Belt:** trả lời no; wa12/wa19 noisy prelabel thiếu belt; wa08 harness chưa đủ căn cứ; wa11 S5 khác giữa Bùi (`not_fastened`) và Mạnh (`unknown`), cần xác nhận.
- [x] **Mục 6 — Item:** trả lời no; noisy prelabel wa19 gán túi S3 sai class; handoff Bùi gán item S3, cần ghép và kiểm lại trong XML nhóm.
- [x] **Mục 7 — Box/occluded:** trả lời no; sửa wa02/wa03 trên bản cá nhân Khôi đã được Reviewer xác nhận fixed. Box wa05 còn open về biên; các handoff khác chưa được ghép/kiểm trong XML nhóm cuối.
- [x] **Mục 8 — Export:** trả lời no; ghi thiếu bốn XML nhóm before/after, chưa đủ phạm vi để strip-metadata/verify.
- [x] Lý do và tác động của câu trả lời no được ghi trong từng dòng; đề xuất hiện tại là Hold. Cần cập nhật phiếu sau khi có XML cuối và kiểm lại bằng chứng trước bàn giao.
- [x] Đã gọi validator của repo cho `qc/qc_form.csv` và `qc/review_log.csv`; đủ 8 câu, cột, trạng thái, tên ảnh manifest và reviewer.

## 7. Hoàn tất review log và chốt sửa

- [x] Dùng đúng tiêu đề/cột image,issue,status,reason,reviewer; lưu UTF-8 CSV, phân tách bằng dấu phẩy hoặc chấm phẩy. Đã đọc lại CSV sau chỉnh sửa, không có dòng sai số cột.
- [x] Với lỗi checker hiện có, đã lấy `file_name` chính xác từ `issues.csv` của các lượt check cá nhân/noisy: wa11, wa12, wa14, wa19 và wa04/wa08; tên ảnh trong log khớp manifest.
- [x] Rà log 38 dòng dữ liệu. Đã cập nhật kết quả Khôi và phản hồi after của Mạnh; 6 mục fixed, 11 confirmed, 19 open và 2 ignored. Các mục open vẫn nêu bất đồng, biên wa05 hoặc đầu vào/ghép XML còn thiếu.
- [x] Trạng thái hiện tại: 2 ignored, 11 confirmed, 6 fixed, 19 open. Open ghi rõ bất đồng, biên wa05 chưa chốt hoặc đầu vào còn thiếu.
- [x] wa13/wa20: pose và OMS cá nhân Bùi cùng ghi person child ở S3/S5; wa13 còn có Mạnh độc lập. Pose ID12 wa13 và ID13 wa20 đã được review theo đề xuất occluded của Mạnh; liên kết vẫn cần xác nhận lần cuối trong XML nhóm.
- [x] 33 dòng của Reviewer ghi `quangts2531`; 5 dòng còn lại ghi nhận handoff Giang. Cấu trúc CSV đã được đọc lại sau khi cập nhật; cần chạy lại validator nộp cuối sau khi có bốn XML nhóm.
- [x] Đã ghi REVIEW `R_PENDING` wa04/wa08/wa12/wa13/wa15/wa17/wa18/wa20, `R_DUP_SEAT` wa14 và bất đồng independent pose/OMS có bằng chứng vào log. Wa11 còn khác belt giữa hai lượt; wa12 `can_review=true` đã chốt, còn cảnh báo `R_PENDING` được ghi nhận.
- [x] Phần Khôi: ghi các yêu cầu sửa/chưa thể chốt vào review log với trạng thái open và reviewer quangts2531; ảnh đã xem nhưng chưa có bản sau sửa để xác nhận.
- [x] Phần Giang: cập nhật các dòng wa08–wa10, wa13 và wa20 bằng kết quả cấu trúc và ảnh; giữ open khi cần sửa hoặc thiếu OMS cuối.
- [x] Còn 19 dòng open; mỗi dòng có lý do/đầu việc. Đã đề xuất Hold, không Release.

## 8. Chạy checker, so sánh và lưu kết quả

Chạy sau khi đã có đủ export nhóm trước và sau review, từ thư mục gốc repo:

    python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
    python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
    python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
    python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
    python -m oms_lab compare --before reports/before --after reports/after --out reports/compare

- [x] Đã mở summary/issues của mọi lượt có sẵn (Khôi before/after, Giang, noisy prelabel, Mạnh, Bùi) và kiểm checker findings trên ảnh. Reports cho XML nhóm before/after chưa có để mở.
- [x] Khôi OMS: before 5 ảnh/6 box; after 5 ảnh/7 box; cả hai 0 ERROR, before không có REVIEW và after có 1 REVIEW (`R_PENDING` wa04). Khôi pose: before 4 frame/3 skeleton, after 4 frame/3 skeleton, cả hai 0 ERROR/0 REVIEW.
- [x] Đã so before/after riêng Khôi: OMS after mở rộng wa02 tới xbr=960, bỏ occluded hai person wa03 và thêm child_seat wa05. Pose after gỡ skeleton S3 wa03, sửa keypoint wa01/wa03 S5/wa04; Reviewer xác nhận các sửa wa01–wa04, còn biên wa05 open. Đây không phải compare nhóm.
- [x] Giang OMS: 5 ảnh, 9 box, 0 ERROR, 1 REVIEW wa08. Giang pose: 4 frame, 5 skeleton, 0 ERROR/0 REVIEW; 5/5 IN_SCOPE, tọa độ đã kiểm bằng ảnh. Đã so sánh độc lập wa08 với Mạnh; các khác biệt đang ở log.
- [x] Noisy prelabel wa11–wa20: đã normalize/check riêng; kết quả 10 ảnh, 19 box, 0 pose, 3 ERROR và 1 REVIEW. ERROR: wa11 `E_SEAT_LAYOUT`, wa12 `E_SCHEMA` thiếu belt, wa19 `E_SCHEMA` thiếu belt; REVIEW: wa14 `R_DUP_SEAT`. Đây là kiểm tra prelabel để tìm điểm cần sửa, không phải kết quả bản cuối.
- [x] Đã mở `summary.json`/`issues.csv` của các lượt Khôi, Giang, noisy, Mạnh và Bùi; review checker findings bằng ảnh. Cả OMS Mạnh ban đầu và after: 5 ảnh/14 box/0 ERROR/4 REVIEW; Pose: 3 ảnh/4 skeleton/0 ERROR/0 REVIEW. Bản nhóm before/after chưa có.
- [x] Đã chạy checker riêng cho handoff Bùi: 10 ảnh, 24 box, 0 pose, 0 ERROR, 6 REVIEW (`R_PENDING` wa12/13/15/17/18/20). Năm dòng child được giữ như cảnh báo review; wa12 là adult S3 với `can_review=true` đã chốt. Checker mới cho OMS after cá nhân Khôi: 5 ảnh/7 box/0 ERROR/1 REVIEW (`R_PENDING` wa04); pose after: 4 ảnh/3 skeleton/0 ERROR/0 REVIEW. Biên wa05 vẫn open.
- [ ] Sửa mọi ERROR về schema, tọa độ box, seat layout, ID pose hoặc hình học pose trong bản sau review.
- [x] Đã phân loại REVIEW ở các handoff: `R_PENDING` trên child wa04/08/13/15/17/18/20 là cảnh báo chờ QC dự kiến; viewer wa12 có `R_PENDING` trên adult S3; `can_review=true` đã chốt, còn việc ghép XML nhóm cần kiểm lại. `R_DUP_SEAT` wa14 thuộc noisy prelabel và yêu cầu dedupe; bản nhóm cuối chưa có để kiểm lại.
- [x] Đã dùng compare cho phần Khôi before/after và đối chiếu thay đổi pose wa03 bằng ảnh. Compare tổng OMS/pose của nhóm vẫn chờ bốn XML nhóm.
- [x] Không chạy metrics vì repo không có gold riêng do Coach cung cấp; không tự bịa `n_bad`, `n` hoặc độ chính xác.
- [x] Đã ghi lệnh và kết quả checker vào báo cáo nhóm; ảnh lớp/zip/prelabel không nằm trong danh sách stage.

## 9. Chốt XML nhóm và kiểm bài nộp

- [ ] Xuất **exports/after/oms.xml** với đủ 20 ảnh bài làm; XML không chứa skeleton.
- [ ] Xuất **exports/after/pose.xml** với đúng 8 ảnh pose-required; XML không chứa box OMS.
- [ ] Bảo đảm **exports/before/oms.xml** và **exports/before/pose.xml** là bản đầu tiên trước review, cũng đủ phạm vi tương ứng.
- [ ] Kiểm mỗi pose cuối có person box cùng ảnh và cùng seat trong OMS cuối. verify-submission kiểm liên kết này, nhưng Reviewer vẫn cần xác nhận độ đầy đủ pose bằng mắt.
- [ ] Chạy **python -m oms_lab strip-metadata** sau lần export cuối để bỏ metadata CVAT khỏi cả bốn XML; nếu export lại, chạy lại lệnh này.
- [ ] Chạy **python -m oms_lab verify-submission**; xử lý lỗi thiếu file, sai manifest, sai tên/kích thước ảnh, CSV thiếu cột/dòng, schema hoặc metadata.
- [x] Đã chạy thử `verify-submission`; lệnh dừng ở thiếu `exports/after/oms.xml`. Cần chạy lại sau khi có đủ bốn XML; lần thử này chưa xác nhận hồ sơ nộp.
- [x] **TEAM.md** có 5 thành viên (Khôi, Giang, Mạnh, Bùi Thị Thường và Nguyễn Việt Quang); cả năm MSSV đều có báo cáo cá nhân tương ứng.
- [x] Đã thay mẫu **report/team/group_report.md** bằng báo cáo trạng thái tạm thời gồm seat map/dataset, kết quả hiện có, các vấn đề cần xử lý, phân công hiện biết và lệnh checker đã chạy; ghi rõ Hold và các đầu vào còn thiếu.
- [x] Đã bổ sung kết quả kiểm chéo trực tiếp vào báo cáo cá nhân Khôi và Giang, liên kết yêu cầu sửa/ca đã xác nhận với review log.
- [ ] Cập nhật báo cáo nhóm thành bản bàn giao cuối sau khi có before/after nhóm, QC form và danh sách đủ thành viên; hiện chưa có đủ bằng chứng để viết phần so sánh hai lượt.
- [x] Bản Khôi mới nhất được merge ở commit `ac2d054` (PR #8). Checker outputs được tạo dưới `work/` và `reports/` đang ignore; không thêm ảnh lớp, zip hoặc prelabel vào Git. `plan.md` là tài liệu reviewer, không thuộc danh sách nộp theo SUBMISSION.md.
- [ ] Rà và stage bộ nộp cuối sau khi có đủ bốn XML nhóm, roster và QC đạt; giữ ảnh lớp, zip, prelabel và tệp calibration riêng ngoài fork.

## 10. Quy tắc đề xuất Release / Hold / Rework

- [ ] Xin Coach cung cấp kết quả đối chiếu gold của đúng class-a để có n_bad, n, tỷ lệ lỗi box và accuracy thuộc tính được chấm. Checker cấu trúc không thay thế phép chấm gold.
- [ ] Đề xuất **Rework** nếu tỷ lệ lỗi box trên 10%, có ít nhất 3 đơn vị cùng kiểu lỗi, hoặc gold có trẻ bị bỏ sót/gán nhầm adult/lớp khác.
- [x] Đã đề xuất **Hold** theo điều kiện hiện có: thiếu XML nhóm/bằng chứng export, phiếu QC hiện có 8 câu trả lời no và còn 23 mục open. Không suy ra tỷ lệ lỗi/gold khi chưa có gold.
- [ ] Chỉ đề xuất **Release** khi tỷ lệ lỗi box không quá 5%, mọi thuộc tính được chấm đạt ít nhất 98%, review log đã được xử lý và hồ sơ QC đủ bằng chứng.
- [x] Báo cáo ghi đây là đề xuất Reviewer `quangts2531`; Coach là người xác nhận gold/điểm và quyết định bàn giao cuối.
- [x] Báo cáo nhóm nêu giới hạn: ảnh render SVIRO, không có trẻ thật; belt chưa được gold adjudicate; pose gold không bao phủ đủ 17 điểm.
- [x] Đề xuất **Hold**: ảnh gốc đã xem, QC đủ 8 câu nhưng đều no; thiếu XML nhóm before/after, còn 23 mục open. Roster hiện có 5 thành viên. Chưa có gold Coach nên chưa thể tính tỷ lệ lỗi hoặc chốt Rework/Release.

## Thông tin cần xác nhận từ bốn thành viên

Họ tên, MSSV, GitHub, vai trò và báo cáo cá nhân của bốn người hiện đã có trong `TEAM.md`/`report/team/`. Chỉ cần xin các cập nhật và quyết định còn thiếu dưới đây; không gán `viewer1102` cho người khác ngoài Bùi Thị Thường.

| Thành viên | Nguồn đã có | Cần xác nhận hoặc bàn giao tiếp |
|---|---|---|
| Lê Tuấn Khôi | OMS/pose cá nhân wa01–wa05, PR #8 đã sửa và được Reviewer kiểm; checker OMS 5 ảnh/7 box/0 ERROR/1 REVIEW, pose 4 ảnh/3 skeleton/0 ERROR/0 REVIEW. | Xác nhận rõ hơn biên box child_seat wa05 và ghép bản after vào XML nhóm. |
| Nguyễn Trường Giang | OMS/pose wa06–wa10, pose wa08/wa09/wa13/wa20, báo cáo | Belt/harness wa08 vẫn cần căn cứ để chốt; reviewer đã adjudicate một phần bất đồng pose theo handoff after Mạnh. Cần kiểm XML pose nhóm sau ghép. |
| Phạm Đức Mạnh | OMS/pose độc lập wa08/11/13/15/17, QC evidence, báo cáo; after mới ở commit `201a370` | Reviewer đã xác nhận belt unknown của box độc lập wa11 và một số pose: wa08 adult S5 IDs 6/7/12/13, wa13 ID12, wa20 ID13; wa08 child S3 IDs 1/2 còn open. Cần ghép XML vào bản nhóm. |
| Bùi Thị Thường (`viewer1102`) | OMS wa11–wa20, báo cáo; checker 10 ảnh/24 box/0 ERROR/6 REVIEW | Đã chốt `can_review=false` ở wa11 và `can_review=true` trên adult S3 wa12; không đổi XML OMS. Bất đồng belt wa11 S5 với Mạnh còn open; handoff person wa13 S3/wa20 S5 cần ghép vào bản nhóm. |

- [ ] Nhóm chỉ định người ghép và bàn giao `exports/before/oms.xml`, `exports/before/pose.xml` từ lượt đầu đã thống nhất; không dựng bản before bằng cách tự chọn giữa các handoff.
- [ ] Sau khi adjudicate các mục mở, người ghép xuất `exports/after/oms.xml` và `exports/after/pose.xml`; Reviewer kiểm lại ảnh, các liên kết person/seat và checker trước khi đóng review log.

## Tiêu chí hoàn tất checklist

- [ ] Hai bản trước review và hai bản sau review đúng phạm vi; bản cuối không còn ERROR chưa xử lý.
- [x] Cả 8 câu QC có câu trả lời, Reviewer và bằng chứng; 19 dòng open, 6 fixed, 11 confirmed, 2 ignored trong review log.
- [x] Các cảnh wa08–wa20 trong phạm vi review đã được xem qua nguồn cá nhân/prelabel; belt wa11 S5, wa08 child S3 IDs 1/2, ghép wa13/15/17/20 và bản XML nhóm còn cần xử lý; `can_review` wa11/wa12 đã chốt. Wa09/10 đã xác nhận.
- [x] Báo cáo nhóm nêu Hold, phân biệt checker với gold và không đưa số điểm chưa được Coach cung cấp.
- [ ] verify-submission hoàn tất và đủ hồ sơ nhóm theo SUBMISSION.md.

## Trạng thái review phần Khôi

- [x] Đã đọc hai cặp XML cá nhân, báo cáo cá nhân, manifest, seat map và review log của nhánh remote **2A202603024/annotator-a**, cùng handoff độc lập Mạnh.
- [x] Đã chạy checker cho riêng phần cá nhân wa01–wa05 và ghi kết quả cấu trúc vào review log.
- [x] JPEG gốc wa01–wa05 đã cài và xem trực tiếp. Kết luận và yêu cầu sửa từng ảnh được ghi trong review log; wa05 có child_seat trống S3 cần box OMS.
- [x] Đã kiểm bản Khôi cập nhật trong PR #8 (`ac2d054`): các sửa wa01–wa04 đã xác nhận; box wa05 vẫn open về biên. Checker OMS/pose after không có ERROR; XML nhóm cuối chưa có để kiểm ghép.
- [x] Đã xác nhận checkout hiện tại là **2A202603056**; cập nhật mới nhất của Khôi đã merge ở commit `ac2d054`. Các thay đổi reviewer trong lượt rà này còn nằm trong working tree.
- [ ] Chưa chuyển các cập nhật review sang nhánh remote **2A202603024/annotator-a**; chờ nhóm xác nhận phần nào cần áp dụng ở nhánh người gán.

## Trạng thái review phần Giang

- [x] Đã chạy checker trên XML Giang và Mạnh; ghi kết quả wa08–wa10/13/20 và đối chiếu độc lập pose wa08/13/20 vào review log.
- [x] JPEG gốc wa08–wa20 đã xem; wa08 belt/harness cần chốt, wa09/10 xác nhận; OMS Bùi wa11–wa20 và after OMS/pose Mạnh đã được kiểm. Đã chốt can_review=false ở wa11, true ở wa12; reviewer đã chấp nhận một phần pose Mạnh, còn wa08 child IDs 1/2 và belt wa11 S5 đang mở.
- [ ] Cần XML OMS nhóm cuối để xác nhận wa13 S3/wa20 S5 ghép với pose. Bùi đã có person cùng seat ở cả hai handoff; wa20 không có lượt độc lập Mạnh.
