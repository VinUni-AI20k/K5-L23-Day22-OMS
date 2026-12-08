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
- **qc/review_log.csv** hiện có 33 dòng: 25 open, 6 confirmed và 2 ignored; reviewer là quangts2531. JPEG gốc đã được cài và xem trực tiếp. Đã bổ sung lượt độc lập của Mạnh (11 tệp được lấy nguyên trạng từ origin/main) và review bằng ảnh/overlay. Chỉ wa08 có OMS lượt đầu để đối chiếu hai người; wa11/13/15/17 thiếu OMS lượt đầu, wa20 thiếu OMS độc lập. Các mục open chờ người gán áp dụng vào bản nhóm hoặc đầu vào còn thiếu.
- Repo hiện chỉ có các XML cá nhân trong **exports/personal/**; chưa có bộ XML nhóm ở **exports/before/** và **exports/after/**.
- **qc/qc_form.csv** đã được tạo với đủ 8 câu, bằng chứng và Reviewer. Cả 8 câu trả lời hiện là **no**, phản ánh các lỗi đã thấy và việc chưa có XML nhóm cuối; đây là phiếu QC trạng thái hiện tại, chưa phải chấp thuận bàn giao.
- **TEAM.md** hiện xác định 3 thành viên (Khôi, Giang, Mạnh), trong khi bài yêu cầu 4–5 người. README có nhắc `viewer1102` sửa OMS wa11–wa20 nhưng chưa có tên/MSSV để gắn tài khoản với roster. Đã sao chép báo cáo và QC evidence cá nhân của Mạnh cùng các XML độc lập; vẫn thiếu ít nhất thành viên thứ tư và OMS nhóm.
- Đã cài pack class-a, kiểm tra checksum đủ 20 JPEG và xem ảnh wa01–wa20. Với wa11–wa20, **work_noisy.xml** chỉ là prelabel, không phải nhãn cuối. Mạnh đã bàn giao OMS độc lập cho wa11/wa13/wa15/wa17; reviewer xác nhận bằng ảnh các sửa quan trọng ở wa11/wa13/wa15/wa17, nhưng thiếu OMS lượt đầu để đo bất đồng và thiếu XML nhóm để ghép. wa12/wa14/wa16/wa18/wa19/wa20 vẫn cần nhãn OMS cuối.
- Checker riêng cho noisy prelabel wa11–wa20 báo 10 ảnh, 19 box, 3 ERROR, 1 REVIEW: wa11 `E_SEAT_LAYOUT`; wa12 và wa19 `E_SCHEMA` thiếu belt; wa14 `R_DUP_SEAT`. Không dùng các prelabel này làm bản nộp.
- Reviewer đã xem trực tiếp các nhãn cá nhân có sẵn và pose cần review. Những yêu cầu sửa còn mở được nêu theo ảnh trong review log; chưa có bản cập nhật của người gán để xác nhận đã sửa.

## 2. Ưu tiên xử lý theo mức độ

### P0 — Chốt dữ liệu có nguy cơ bỏ sót người

- [x] **wa13:** đã xem ảnh gốc; xác nhận trẻ sơ sinh trong child_seat S3 và skeleton đủ scope. Prelabel thiếu person; OMS độc lập Mạnh đã thêm person S3 age=child/can_review=true. Chưa có OMS lượt đầu hoặc XML nhóm để xác nhận ghép.
- [x] **wa20:** đã xem ảnh gốc; xác nhận trẻ trong child_seat S5, ghế S3 trống và skeleton S5 đủ scope. Không có OMS lượt đầu/độc lập hoặc XML nhóm cho wa20; cần OMS cuối có person S5 age=child/can_review=true.
- [ ] Chưa thể đối chiếu đủ hai lượt OMS wa13/wa20 hoặc bản OMS nhóm cuối: Mạnh có person S3 cho wa13, nhưng thiếu lượt đầu/viewer1102 và không có OMS wa20.
- [ ] Nếu một trong hai trẻ vẫn thiếu hoặc bị gán nhầm ở bản cuối, ghi rõ bằng chứng và chuyển đề xuất sang Rework; rubric coi bỏ sót hoặc gán sai trẻ trong gold là điều kiện Rework.
- [ ] Thu đủ OMS/pose lượt đầu của nhóm và đối chiếu wa11/13/15/17 với lượt Mạnh; sau đó giữ nguyên nguồn và lưu bản nhóm đầu tiên vào **exports/before/** trước khi sửa.

### P1 — Giải quyết các dòng review đang mở và bất đồng

- [x] **wa08 — review hai lượt OMS:** đã đối chiếu Giang/Mạnh và ảnh. Person child S3, adult S5 và seat đúng; box người gần trùng, nhưng adult S5 khác cờ `occluded` (Giang=1, Mạnh=0), reviewer nghiêng về 0. Belt/harness trẻ chưa đủ căn cứ; ghi open chờ ghép bản nhóm.
- [x] Phần XML cá nhân Giang ở wa08 có person child S3 với can_review=true; checker báo R_PENDING dự kiến, 0 ERROR. Ảnh đã được xem; cần người gán xác nhận belt/harness trước khi đóng mục.
- [x] **wa09:** ảnh gốc đã được xem, xác nhận child_seat trống S3 và person S5; pose S5 có 6 điểm visible và ID 5 visible. Log ghi confirmed cho nhận định này.
- [x] Phần pose Giang ở wa09 đạt IN_SCOPE theo checker: 6 điểm visible và ID 5 là điểm đầu visible; vị trí các điểm và vùng tối đã được kiểm bằng ảnh.
- [x] **wa10:** ảnh gốc đã được xem; xác nhận thùng carton S3 và balo tối S5 là hai item riêng, mỗi vật có box riêng. Log ghi confirmed.
- [x] XML cá nhân Giang có hai box item riêng cho wa10 (S3 và S5), checker không báo lỗi cấu trúc; chưa xác nhận vật thể bằng ảnh.
- [x] **wa05:** ảnh gốc tăng sáng đã được xem; có child_seat trống ở S3 nhưng OMS Khôi chưa có box. Không thấy person. Đã để open và yêu cầu thêm child_seat; chưa chuyển ignored.
- [x] Đã xem lại wa01, wa03 và wa04 trực tiếp. Đã ghi rõ yêu cầu sửa wa02 box bị cụt tay, wa03 skeleton S3 ngoài scope/occluded OMS cần xem lại, và trạng thái tai/đầu pose wa01, wa03 S5, wa04. Giữ open đến khi có bản sửa.
- [x] Đã review các XML độc lập Mạnh và so sánh với ảnh/prelabel ở wa08/11/13/15/17 (OMS), wa08/13/20 (pose); so sánh trực tiếp hai lượt OMS chỉ làm được ở wa08 do thiếu OMS lượt đầu cho wa11/13/15/17. Pose hai lượt đã được đối chiếu đủ và ghi từng bất đồng còn mở trong review log.
- [x] Đã xem toàn bộ 20 ảnh gốc và đối chiếu nhãn hiện có (wa01–wa10 cá nhân, wa11–wa20 noisy prelabel, thêm OMS độc lập Mạnh ở wa08/11/13/15/17). Các chỗ lệch đã ghi log; thiếu OMS lượt đầu ở wa11/13/15/17 và bản nhóm cuối để chốt.

## 3. Chuẩn bị đầu vào và bảo toàn bản gốc

- [x] Xác nhận gói class-a và tiền tố ảnh d22_wa. Manifest có 20 ảnh split=work cùng 10 ảnh demo/calibration; phần Khôi đang review gồm wa01–wa05.
- [x] Cài JPEG gốc từ pack class-a; installer xác nhận đủ 20 ảnh theo manifest/checksum. Đã xem trực tiếp ảnh wa01–wa20, gồm vùng tối sau khi tăng sáng tạm để xem; ảnh tăng sáng chỉ dùng kiểm tra, không thay ảnh gốc.
- [x] Các frame trong mọi XML cá nhân và noisy prelabel đã normalize đều có kích thước 960×640 khớp manifest; nguồn ảnh trực tiếp trong task CVAT chưa kiểm được vì task không truy cập được trong phiên review.
- [ ] Xác nhận ảnh dùng trong CVAT là JPEG gốc của gói lớp, giữ nguyên tên và kích thước. Nếu kích thước XML khác manifest, xuất lại từ task dùng ảnh gốc.
- [ ] Kiểm tra quyền xem/sửa task CVAT của người gán và Reviewer trước khi bắt đầu review.
- [ ] Nhận XML OMS đầu tiên cho đủ 20 ảnh và XML pose đầu tiên cho đủ 8 ảnh; kiểm tra đúng định dạng CVAT for images 1.1.
- [x] Đã nhận và lưu nguyên trạng các XML OMS độc lập wa08/11/13/15/17 và pose wa08/13/20 của Mạnh, kèm report/QC evidence; nguồn origin/main được giữ nguyên. Đã chạy checker và so ảnh; đối chiếu đủ hai lượt OMS vẫn thiếu ở bốn ảnh ngoài wa08.
- [x] Các XML cá nhân Khôi/Giang và XML độc lập Mạnh lưu riêng trong `exports/personal/`; prelabel gốc giữ ở `data/prelabels/`. Lượt review không ghi đè XML nguồn.
- [ ] Xuất/copy bản nhóm đầu tiên vào **exports/before/oms.xml** và **exports/before/pose.xml**; bảo đảm đây là bản trước khi Reviewer sửa.
- [x] Đã rà danh sách stage và working tree: không có JPEG, zip, prelabel hoặc thông tin đăng nhập. Giữ dữ liệu lớp ngoài các tệp được theo dõi.

## 4. Review OMS cho 20 ảnh

### 4.1 Kiểm đủ đối tượng và box

- [x] Đã duyệt trực tiếp cả 20 ảnh gốc, gồm vùng tối wa05/wa09 và wa11–wa20. Checker cấu trúc không tự phát hiện bỏ sót đối tượng; reviewer ghi thiếu sót của nhãn/prelabel wa05, wa11, wa13, wa17, wa18 và wa20 vào review log. Lượt Mạnh sửa một phần ở wa11/13/17, chưa có bản nhóm để xác nhận. Đối chiếu nhãn cuối nhóm còn chờ XML nhóm.
- [x] Đã kiểm độ đầy đủ person trên mọi nhãn hiện có: OMS độc lập Mạnh sửa thiếu person wa11 S5, wa13 S3, wa17 S3; noisy prelabel vẫn thiếu person wa18 S3 và wa20 S5. Chưa có OMS lượt đầu/nhóm cuối để xác nhận các sửa đã được ghép.
- [x] Đã kiểm child_seat kể cả ghế trống; phát hiện wa05 thiếu box child_seat S3 trong OMS Khôi. Các điểm cần chốt trên bản cuối vẫn open do chưa có XML nhóm.
- [x] Đã rà item hiện có trên ảnh: wa10 có carton S3 và balo S5 tách riêng; wa19 có túi xách S3 bị gán person và cần đổi class. Checker không báo `R_SMALL_ITEM` cho các bộ hiện có.
- [x] Đã xem các box cá nhân, noisy prelabel và OMS độc lập Mạnh trên ảnh; ghi rõ box wa02 bị cụt tay, child_seat wa05 thiếu box, noisy wa11 thiếu person/seat sai (Mạnh sửa trong lượt độc lập), wa14 trùng box và các lỗi còn lại. Cờ `occluded` wa03 còn yêu cầu người gán xem lại. Bản cuối nhóm chưa có.
- [x] Đã chạy checker trên XML Khôi/Giang, noisy prelabel và Mạnh: không có `E_BBOX`; noisy prelabel báo wa11 `E_SEAT_LAYOUT`, wa12/wa19 `E_SCHEMA` thiếu belt. Đã ghi log; chưa có OMS lượt đầu/nhóm wa11–wa20 để xác nhận các sửa cuối.
- [x] Phần Khôi wa01–wa05: checker đã xác nhận 6 box trong 5 ảnh không có ERROR cấu trúc hoặc tọa độ; ảnh đã được xem trực tiếp và các yêu cầu sửa/kiểm lại ghi trong log.
- [x] Phần Giang trong XML cá nhân: checker đã xác nhận 9 box trên 7 ảnh không có ERROR cấu trúc/tọa độ; ảnh đã được xem trực tiếp và các mục còn nghi vấn ghi trong log.
- [x] Đã đối chiếu trực quan các nhãn OMS cá nhân đang có với ảnh gốc: wa01–wa05 và wa06–wa10. Phát hiện và ghi các mục cần sửa/đối chiếu trong review log; chưa kiểm được bản cuối nhóm.
- [x] Đã xem ảnh wa11–wa20, noisy prelabel và OMS độc lập Mạnh: wa11 seat S1/missing S5 đã được sửa trong independent; wa13/wa17 đã thêm person child, wa15 chuyển sang child/can_review và thêm child_seat S5. wa12, wa14, wa18, wa19, wa20 và ghép bản cuối vẫn cần xử lý.

### 4.2 Kiểm thuộc tính OMS

- [x] Đã rà seat của các nhãn theo seat map S3/S4/S5; noisy prelabel wa11 gán S1 không hợp lệ (`E_SEAT_LAYOUT`), còn OMS độc lập Mạnh đặt person tại S3/S5 phù hợp ảnh. Chờ OMS nhóm ghép.
- [x] Đã rà trường hợp nhiều person cùng seat ở wa14: ảnh có một adult S3 nhưng noisy prelabel vẽ hai box person gần trùng, không phải adult bế trẻ; yêu cầu giữ một box.
- [x] Đã đối chiếu age/can_review: wa04/wa08 và các child trong handoff Mạnh bật cờ đúng; noisy prelabel wa12/wa15 ghi adult/can_review=false, Mạnh sửa wa15 thành child/can_review=true, wa12 vẫn chờ annotator xác nhận.
- [x] Đã kiểm belt theo ảnh cho nhãn hiện có; wa08 harness chưa đủ căn cứ, wa11 S5 trong handoff Mạnh dùng belt=unknown, wa12/wa19 noisy prelabel thiếu thuộc tính belt gây `E_SCHEMA`. Không tự suy belt từ cờ occluded.
- [x] Đã áp dụng quy tắc không dùng `occluded` làm bằng chứng belt đã thắt; câu hỏi belt/harness wa08 và wa12/wa19 được ghi rõ trong log.
- [x] Đã xác nhận từ tài liệu repo rằng belt chưa có gold adjudicate đủ để báo accuracy; không chạy metrics hoặc tự đưa số.
- [x] Đã kiểm thuộc tính/schema trên XML Khôi/Giang, noisy prelabel và Mạnh; lỗi/câu hỏi gồm seat wa11 (đã sửa trong independent), belt wa11/wa12/wa19 và age/can_review wa12/wa15 (wa15 được sửa trong independent). Chưa có OMS nhóm cuối wa11–wa20.
- [x] Phần Giang trong XML cá nhân: các thuộc tính OMS có mặt và qua kiểm tra schema/seat của checker; đã đối chiếu ảnh, câu hỏi còn lại về belt/harness wa08 được ghi open.
- [x] Đã kiểm bằng mắt các thuộc tính OMS của XML cá nhân hiện có và ghi bất đồng/câu hỏi còn lại (wa02, wa03, wa08); với wa11–wa20 đã đối chiếu thêm XML độc lập Mạnh ở wa08/11/13/15/17; các ảnh còn lại chỉ có noisy prelabel chờ OMS nhóm.

### 4.3 Xử lý cờ checker

- [x] Đã rà cảnh báo trẻ: wa04/wa08/wa13/wa15/wa17 có `can_review=true`; Mạnh xác nhận các `R_PENDING` này là dự kiến. Noisy wa12 vẫn cần người gán xác nhận age/cờ. Không có `R_CHILD_REVIEW_FLAG` trong checker hiện có.
- [x] Đã adjudicate `R_PENDING` wa04/08/13/15/17 là cảnh báo dự kiến do child `can_review=true`; ghi lý do trong log, không coi là ERROR.
- [x] Đã xem `R_DUP_SEAT` wa14: hai box gần trùng cùng một adult, không phải người lớn bế trẻ; ghi yêu cầu deduplicate.
- [x] Các checker hiện có không báo `R_CHILD_DRIVER`; seat S1 không quan sát được và lỗi S1 wa11 đã được ghi riêng là `E_SEAT_LAYOUT`.
- [x] Các checker hiện có không báo `R_SMALL_ITEM`; wa10 item boxes đủ rõ, còn wa19 là lỗi class, không phải quyết định bỏ item nhỏ.

## 5. Review Pose 17

Danh sách pose-required của class-a là wa01, wa03, wa04, wa05, wa08, wa09, wa13 và wa20.

- [x] Đã kiểm phạm vi các tệp pose cá nhân: Khôi có 4 ảnh wa01/03/04/05, Giang có 4 ảnh wa08/09/13/20, đúng 8 tên pose-required khi ghép. OMS nguồn hiện chia thành Khôi wa01–05, Giang wa06–10 và noisy wa11–20; chưa phải XML nhóm.
- [x] Đã ghép pose và OMS theo ảnh+seat: khớp ở wa01, wa03 S5, wa04, wa08, wa09; wa03 S3 không đủ scope. Mạnh có person S3 cùng seat với pose wa13; wa20 chưa có OMS độc lập. Chưa có OMS nhóm cuối để xác nhận hai liên kết.
- [x] Checker cấu trúc xác nhận mỗi skeleton hiện có đúng 17 ID duy nhất; các checker pose cá nhân không báo `E_POSE_IDS`.
- [x] Đã kiểm bằng mắt tọa độ visible trên tất cả skeleton hiện có; các lệch cần sửa tập trung ở wa01 tai, wa03 S3/S5 và wa04 tai, đã ghi theo ID điểm trong review log.
- [x] Đã kiểm trạng thái outside/occluded trên các skeleton: wa01 ID 4–5, wa03 S5 ID 2–5 và wa04 ID 4–5 đang outside dù đầu còn trong ảnh; yêu cầu chuyển trạng thái/đặt điểm theo ảnh. Các ID ngoài khung khác được giữ outside.
- [x] Đã áp dụng quy tắc scope: các skeleton khác đạt IN_SCOPE; wa03 S3 có 6 visible, 3 occluded, 8 outside nhưng ID 1–5 đều outside nên OUT_OF_SCOPE.
- [x] Đã ghi ca không đủ scope wa03 S3, giữ box OMS và yêu cầu gỡ skeleton; không tự suy khớp đầu bị khuất/cắt khỏi ảnh.
- [x] Đã rà các ca pose trong log bằng overlay có đánh số ID: wa01, wa03 S3/S5, wa04, wa08, wa09, wa13 và wa20. Các sửa đổi và liên kết OMS còn thiếu đều ghi trong log.
- [x] Đã kiểm bằng mắt các pose cá nhân hiện có; checker chỉ kiểm cấu trúc ID, trạng thái, tọa độ cơ bản và cảnh báo scope. Repo không có pose gold cho toàn bộ 17 điểm để Reviewer tuyên bố PCK đầy đủ. Cần kiểm lại sau khi người gán sửa.
- [x] Phần Khôi: checker đã xác nhận cấu trúc 3 skeleton trước review và 4 skeleton sau review không có ERROR về ID/trạng thái/tọa độ. Đây chưa phải xác nhận vị trí keypoint bằng mắt.
- [x] Phần Giang: checker xác nhận 5 skeleton có ID/trạng thái/tọa độ hợp lệ; 5/5 IN_SCOPE. Reviewer đã kiểm vị trí bằng ảnh; wa08 belt/harness và liên kết OMS wa13/wa20 còn chờ.
- [ ] Ghép pose wa13/wa20 với OMS nhóm cuối: independent Mạnh có person S3 ở wa13, nhưng chưa có OMS viewer1102/lượt đầu; wa20 vẫn chưa có OMS. Cần person cùng ảnh+seat (wa13 S3, wa20 S5).
- [x] Phần Khôi wa03, skeleton S3: đã xem ảnh và xác nhận đầu người S3 bị cắt khỏi mép trái. Bản after có 6 điểm visible nhưng ID 1–5 outside, OUT_OF_SCOPE; đã yêu cầu gỡ skeleton khỏi bản cuối và giữ box OMS.
- [x] Đã xem trực tiếp và ghi sửa theo ID cho các skeleton Khôi wa01/wa03/wa04 và Giang wa08/wa09/wa13/wa20; sau khi người gán cập nhật vẫn cần review lại bản pose cuối.

## 6. Hoàn tất phiếu QC 4

- [x] Tạo **qc/qc_form.csv** theo mẫu; giữ đúng thứ tự cột item,question,answer,evidence,reviewer.
- [x] Điền đủ 8 dòng một lần mỗi mục; câu trả lời chỉ dùng yes/no/N/A, mỗi dòng có bằng chứng và Reviewer.
- [x] **Mục 1 — Person:** trả lời no; ghi noisy prelabel thiếu person ở wa11/wa13/wa17/wa18/wa20; lượt Mạnh đã thêm wa11 S5, wa13 S3, wa17 S3, nhưng wa18/20 và OMS nhóm cuối chưa xác nhận.
- [x] **Mục 2 — Child seat:** trả lời no; ghi child_seat trống S3 wa05 chưa có box trong OMS Khôi.
- [x] **Mục 3 — Seat:** trả lời no; noisy prelabel wa11 gán S1 sai; lượt Mạnh sửa thành person S3/S5 khớp ảnh, chờ ghép OMS cuối.
- [x] **Mục 4 — Age/can_review:** trả lời no; wa15 được Mạnh sửa thành child/can_review=true, nhưng wa12 và bản OMS nhóm cuối vẫn cần xác minh.
- [x] **Mục 5 — Belt:** trả lời no; wa12/wa19 noisy prelabel thiếu belt; Giang/Mạnh wa08 đều ghi not_fastened nhưng harness chưa đủ căn cứ; Mạnh wa11 S5 ghi unknown và cần xác nhận.
- [x] **Mục 6 — Item:** trả lời no; ghi túi xách S3 wa19 bị prelabel thành person.
- [x] **Mục 7 — Box/occluded:** trả lời no; ghi box wa02 cụt bàn tay và cờ occluded wa03 cần xử lý.
- [x] **Mục 8 — Export:** trả lời no; ghi thiếu bốn XML nhóm before/after, chưa đủ phạm vi để strip-metadata/verify.
- [x] Lý do và tác động của câu trả lời no được ghi trong từng dòng; đề xuất hiện tại là Hold. Cần cập nhật phiếu sau khi có XML cuối và kiểm lại bằng chứng trước bàn giao.
- [x] Đã gọi validator của repo cho `qc/qc_form.csv` và `qc/review_log.csv`; đủ 8 câu, cột, trạng thái, tên ảnh manifest và reviewer.

## 7. Hoàn tất review log và chốt sửa

- [x] Dùng đúng tiêu đề/cột image,issue,status,reason,reviewer; lưu UTF-8 CSV, phân tách bằng dấu phẩy hoặc chấm phẩy. Đã đọc lại CSV sau chỉnh sửa, không có dòng sai số cột.
- [x] Với lỗi checker hiện có, đã lấy `file_name` chính xác từ `issues.csv` của các lượt check cá nhân/noisy: wa11, wa12, wa14, wa19 và wa04/wa08; tên ảnh trong log khớp manifest.
- [x] Rà và mở rộng log lên 33 dòng. Đã cập nhật wa08/11/13/15/17 theo độc lập Mạnh, thêm ba R_PENDING và bốn bất đồng pose theo ID; wa12/14/18/19/20 cùng các sửa XML nhóm vẫn open.
- [x] Đã đặt trạng thái theo bằng chứng hiện có: 2 ignored, 6 confirmed, 25 open. Open ghi rõ bất đồng, sửa chưa ghép hoặc đầu vào còn thiếu; cần cập nhật sau bản cuối.
- [x] wa13/wa20: log ghi pose S3/S5 IN_SCOPE; OMS độc lập Mạnh đã thêm person child/can_review ở wa13 S3, còn wa20 chưa có OMS. Cả hai cần xác nhận liên kết trong bản cuối.
- [x] Các dòng Reviewer đã kiểm đều ghi `quangts2531`; validator của repo đã chấp nhận tên ảnh, trạng thái và đủ cột.
- [x] Đã ghi REVIEW `R_PENDING` wa04/wa08/wa13/wa15/wa17, `R_DUP_SEAT` wa14 và bất đồng independent pose/OMS có bằng chứng vào log. Wa08 có OMS hai lượt; các OMS độc lập khác thiếu lượt đầu.
- [x] Phần Khôi: ghi các yêu cầu sửa/chưa thể chốt vào review log với trạng thái open và reviewer quangts2531; ảnh đã xem nhưng chưa có bản sau sửa để xác nhận.
- [x] Phần Giang: cập nhật các dòng wa08–wa10, wa13 và wa20 bằng kết quả cấu trúc và ảnh; giữ open khi cần sửa hoặc thiếu OMS cuối.
- [x] Còn 25 dòng open và mỗi dòng có lý do/đầu việc; đã đề xuất Hold, không Release.

## 8. Chạy checker, so sánh và lưu kết quả

Chạy sau khi đã có đủ export nhóm trước và sau review, từ thư mục gốc repo:

    python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
    python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
    python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
    python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
    python -m oms_lab compare --before reports/before --after reports/after --out reports/compare

- [x] Đã mở summary/issues của mọi lượt có sẵn (Khôi before/after, Giang, noisy prelabel, Mạnh) và kiểm từng ERROR/REVIEW trên ảnh. Reports cho XML nhóm before/after chưa có để mở.
- [x] Khôi OMS: before/after đều 5 ảnh, 6 box, 0 pose, 0 ERROR, 1 REVIEW (`R_PENDING` wa04). Khôi pose: before 4 frame/3 skeleton, after 4 frame/4 skeleton, 0 ERROR/0 REVIEW.
- [x] Đã compare riêng Khôi OMS và pose: OMS không đổi; pose after thêm skeleton wa03 S3. Hình học và scope đã kiểm trực tiếp, S3 out of scope; đây không phải compare nhóm.
- [x] Giang OMS: 5 ảnh, 9 box, 0 ERROR, 1 REVIEW wa08. Giang pose: 4 frame, 5 skeleton, 0 ERROR/0 REVIEW; 5/5 IN_SCOPE, tọa độ đã kiểm bằng ảnh. Đã so sánh độc lập wa08 với Mạnh; các khác biệt đang ở log.
- [x] Noisy prelabel wa11–wa20: đã normalize/check riêng; kết quả 10 ảnh, 19 box, 0 pose, 3 ERROR và 1 REVIEW. ERROR: wa11 `E_SEAT_LAYOUT`, wa12 `E_SCHEMA` thiếu belt, wa19 `E_SCHEMA` thiếu belt; REVIEW: wa14 `R_DUP_SEAT`. Đây là kiểm tra prelabel để tìm điểm cần sửa, không phải kết quả bản cuối.
- [x] Đã mở `summary.json`/`issues.csv` của các lượt Khôi, Giang, noisy và Mạnh; review từng lỗi/cảnh báo bằng ảnh. Kết quả checker OMS Mạnh: 5 ảnh/14 box/0 ERROR/4 REVIEW; pose Mạnh: 3 ảnh/4 skeleton/0 ERROR/0 REVIEW; bản nhóm before/after chưa có.
- [ ] Sửa mọi ERROR về schema, tọa độ box, seat layout, ID pose hoặc hình học pose trong bản sau review.
- [x] Các REVIEW hiện có đã được adjudicate theo bằng chứng: `R_PENDING` wa04/08/13/15/17 là cảnh báo dự kiến do child/can_review=true; wa14 `R_DUP_SEAT` là hai box trùng adult cần dedupe. Đã ghi lý do; chưa xác nhận bản cuối đã sửa.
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
- [ ] Bổ sung đủ 4–5 thành viên và phần việc trong **TEAM.md**; xác nhận mỗi MSSV có đúng một báo cáo cá nhân, file báo cáo không còn là mẫu.
- [x] Đã thay mẫu **report/team/group_report.md** bằng báo cáo trạng thái tạm thời gồm seat map/dataset, kết quả hiện có, các vấn đề cần xử lý, phân công hiện biết và lệnh checker đã chạy; ghi rõ Hold và các đầu vào còn thiếu.
- [x] Đã bổ sung kết quả kiểm chéo trực tiếp vào báo cáo cá nhân Khôi và Giang, liên kết yêu cầu sửa/ca đã xác nhận với review log.
- [ ] Cập nhật báo cáo nhóm thành bản bàn giao cuối sau khi có before/after nhóm, QC form và danh sách đủ thành viên; hiện chưa có đủ bằng chứng để viết phần so sánh hai lượt.
- [x] Đã rà stage/worktree: stage hiện có `plan.md` và `qc/review_log.csv`; QC form cùng ba báo cáo reviewer đang ở working tree. Không có JPEG, zip hoặc prelabel trong danh sách stage. `plan.md` là tài liệu reviewer, không thuộc danh sách nộp trong SUBMISSION.md; trạng thái stage hiện hữu được giữ nguyên.
- [ ] Rà và stage bộ nộp cuối sau khi có đủ bốn XML nhóm, roster và QC đạt; giữ ảnh lớp, zip, prelabel và tệp calibration riêng ngoài fork.

## 10. Quy tắc đề xuất Release / Hold / Rework

- [ ] Xin Coach cung cấp kết quả đối chiếu gold của đúng class-a để có n_bad, n, tỷ lệ lỗi box và accuracy thuộc tính được chấm. Checker cấu trúc không thay thế phép chấm gold.
- [ ] Đề xuất **Rework** nếu tỷ lệ lỗi box trên 10%, có ít nhất 3 đơn vị cùng kiểu lỗi, hoặc gold có trẻ bị bỏ sót/gán nhầm adult/lớp khác.
- [x] Đã đề xuất **Hold** theo điều kiện hiện có: thiếu XML nhóm/bằng chứng export, phiếu QC hiện có 8 câu trả lời no và còn 25 mục open. Không suy ra tỷ lệ lỗi/gold khi chưa có gold.
- [ ] Chỉ đề xuất **Release** khi tỷ lệ lỗi box không quá 5%, mọi thuộc tính được chấm đạt ít nhất 98%, review log đã được xử lý và hồ sơ QC đủ bằng chứng.
- [x] Báo cáo ghi đây là đề xuất Reviewer `quangts2531`; Coach là người xác nhận gold/điểm và quyết định bàn giao cuối.
- [x] Báo cáo nhóm nêu giới hạn: ảnh render SVIRO, không có trẻ thật; belt chưa được gold adjudicate; pose gold không bao phủ đủ 17 điểm.
- [x] Đề xuất **Hold**: ảnh gốc đã xem, QC đủ 8 câu nhưng đều no; thiếu XML nhóm before/after, roster mới xác định 3 thành viên và còn 25 mục open. Chưa có gold Coach nên chưa thể tính tỷ lệ lỗi hoặc chốt Rework/Release.

## Tiêu chí hoàn tất checklist

- [ ] Hai bản trước review và hai bản sau review đúng phạm vi; bản cuối không còn ERROR chưa xử lý.
- [x] Cả 8 câu QC có câu trả lời, Reviewer và bằng chứng; 25 mục open trong review log đều nêu lý do và phần cần xử lý.
- [x] Các cảnh wa08, wa09, wa10, wa11, wa13, wa15, wa17, wa20 đã được xem trực tiếp trong handoff/ảnh; wa08/11/13/15/17/20 còn việc ghép hoặc thuộc tính, wa09/10 đã xác nhận.
- [x] Báo cáo nhóm nêu Hold, phân biệt checker với gold và không đưa số điểm chưa được Coach cung cấp.
- [ ] verify-submission hoàn tất và đủ hồ sơ nhóm theo SUBMISSION.md.

## Trạng thái review phần Khôi

- [x] Đã đọc hai cặp XML cá nhân, báo cáo cá nhân, manifest, seat map và review log của nhánh remote **2A202603024/annotator-a**, cùng handoff độc lập Mạnh.
- [x] Đã chạy checker cho riêng phần cá nhân wa01–wa05 và ghi kết quả cấu trúc vào review log.
- [x] JPEG gốc wa01–wa05 đã cài và xem trực tiếp. Kết luận và yêu cầu sửa từng ảnh được ghi trong review log; wa05 có child_seat trống S3 cần box OMS.
- [ ] Chờ Khôi cập nhật OMS/pose theo các yêu cầu log; sau đó kiểm lại bản cuối và chỉ đóng mục khi sửa đã xác nhận.
- [x] Đã xác nhận checkout hiện tại là **2A202603056**; các chỉnh sửa plan và review log đang nằm trong working tree của nhánh này.
- [ ] Chuyển các cập nhật cần thiết sang nhánh remote **2A202603024/annotator-a** sau khi hoàn tất review; chưa commit hoặc push.

## Trạng thái review phần Giang

- [x] Đã chạy checker trên XML Giang và Mạnh; ghi kết quả wa08–wa10/13/20 và đối chiếu độc lập pose wa08/13/20 vào review log.
- [x] JPEG gốc wa08–wa20 đã xem; wa08 child/can_review đúng nhưng belt/harness cần chốt, wa09/10 xác nhận; Mạnh thêm person wa13/17 và xác nhận child wa15 trong lượt độc lập; wa20 vẫn thiếu OMS.
- [ ] Cần OMS nhóm cuối (và OMS đầu viewer1102 nếu có) để xác nhận wa13 S3/wa20 S5 có person cùng ảnh/seat; Mạnh đã có person S3 ở wa13 nhưng wa20 chưa có OMS.
