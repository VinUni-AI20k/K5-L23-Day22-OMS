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
- **qc/review_log.csv** hiện có 21 dòng: 17 open, 2 confirmed và 2 ignored; reviewer là quangts2531. JPEG gốc hiện đã được cài từ pack và xem trực tiếp. Các mục open là lỗi/cần sửa trên XML cá nhân hoặc yêu cầu kiểm tra nhãn cuối; không đóng khi chưa có bản sửa và XML nhóm.
- Repo hiện chỉ có các XML cá nhân trong **exports/personal/**; chưa có bộ XML nhóm ở **exports/before/** và **exports/after/**.
- **qc/qc_form.csv** đã được tạo với đủ 8 câu, bằng chứng và Reviewer. Cả 8 câu trả lời hiện là **no**, phản ánh các lỗi đã thấy và việc chưa có XML nhóm cuối; đây là phiếu QC trạng thái hiện tại, chưa phải chấp thuận bàn giao.
- **TEAM.md** mới điền 2 thành viên, trong khi bài yêu cầu nhóm 4–5 người. README có phân công `viewer1102` sửa OMS wa11–wa20 nhưng chưa có tên/MSSV trong TEAM.md. Báo cáo nhóm đã được điền thành báo cáo trạng thái tạm thời, nhưng chưa thể chốt đối chiếu before/after hoặc bàn giao; báo cáo cá nhân của Khôi và Giang hiện có nội dung.
- Đã cài pack class-a, kiểm tra checksum đủ 20 JPEG và xem ảnh wa01–wa20. Với wa11–wa20 chỉ có **work_noisy.xml** làm prelabel có lỗi, không phải nhãn cuối; các vấn đề quan sát được đã ghi open trong review log để đối chiếu với bản cuối.
- Checker riêng cho noisy prelabel wa11–wa20 báo 10 ảnh, 19 box, 3 ERROR, 1 REVIEW: wa11 `E_SEAT_LAYOUT`; wa12 và wa19 `E_SCHEMA` thiếu belt; wa14 `R_DUP_SEAT`. Không dùng các prelabel này làm bản nộp.
- Reviewer đã xem trực tiếp các nhãn cá nhân có sẵn và pose cần review. Những yêu cầu sửa còn mở được nêu theo ảnh trong review log; chưa có bản cập nhật của người gán để xác nhận đã sửa.

## 2. Ưu tiên xử lý theo mức độ

### P0 — Chốt dữ liệu có nguy cơ bỏ sót người

- [x] **wa13:** đã xem ảnh gốc; xác nhận có trẻ sơ sinh trong child_seat S3 và skeleton S3 đủ scope. Prelabel không có person box; đã ghi yêu cầu kiểm/thêm person age=child, can_review=true vào bản OMS cuối.
- [x] **wa20:** đã xem ảnh gốc; xác nhận trẻ trong child_seat S5, ghế S3 trống và skeleton S5 đủ scope. Prelabel không có person box; đã ghi yêu cầu kiểm/thêm person age=child, can_review=true vào bản OMS cuối.
- [ ] Chưa thể đối chiếu wa13/wa20 với hai lượt OMS hoặc bản OMS nhóm cuối vì các XML đó chưa được bàn giao.
- [ ] Nếu một trong hai trẻ vẫn thiếu hoặc bị gán nhầm ở bản cuối, ghi rõ bằng chứng và chuyển đề xuất sang Rework; rubric coi bỏ sót hoặc gán sai trẻ trong gold là điều kiện Rework.
- [ ] Thu đủ hai bản gán độc lập trước khi đối chiếu; giữ nguyên các bản nguồn và lưu bản nhóm đầu tiên vào **exports/before/** trước khi sửa.

### P1 — Giải quyết các dòng review đang mở và bất đồng

- [ ] **wa08:** đối chiếu OMS độc lập và ảnh gốc; kiểm person trẻ S3, can_review=true, thuộc tính belt theo dây nhìn thấy, person người lớn S5, và hai skeleton pose. Ghi nhận R_PENDING nếu cờ review đang bật; đây là mục cần người kiểm xem, không phải lỗi cần xóa bằng cách tắt cờ.
- [x] Phần XML cá nhân Giang ở wa08 có person child S3 với can_review=true; checker báo R_PENDING dự kiến, 0 ERROR. Ảnh đã được xem; cần người gán xác nhận belt/harness trước khi đóng mục.
- [x] **wa09:** ảnh gốc đã được xem, xác nhận child_seat trống S3 và person S5; pose S5 có 6 điểm visible và ID 5 visible. Log ghi confirmed cho nhận định này.
- [x] Phần pose Giang ở wa09 đạt IN_SCOPE theo checker: 6 điểm visible và ID 5 là điểm đầu visible; vị trí các điểm và vùng tối đã được kiểm bằng ảnh.
- [x] **wa10:** ảnh gốc đã được xem; xác nhận thùng carton S3 và balo tối S5 là hai item riêng, mỗi vật có box riêng. Log ghi confirmed.
- [x] XML cá nhân Giang có hai box item riêng cho wa10 (S3 và S5), checker không báo lỗi cấu trúc; chưa xác nhận vật thể bằng ảnh.
- [x] **wa05:** ảnh gốc tăng sáng đã được xem; có child_seat trống ở S3 nhưng OMS Khôi chưa có box. Không thấy person. Đã để open và yêu cầu thêm child_seat; chưa chuyển ignored.
- [x] Đã xem lại wa01, wa03 và wa04 trực tiếp. Đã ghi rõ yêu cầu sửa wa02 box bị cụt tay, wa03 skeleton S3 ngoài scope/occluded OMS cần xem lại, và trạng thái tai/đầu pose wa01, wa03 S5, wa04. Giữ open đến khi có bản sửa.
- [ ] Đối chiếu độc lập OMS ở wa08, wa11, wa13, wa15, wa17; đối chiếu độc lập pose ở wa08, wa13, wa20. Với từng ảnh, ghi bất đồng và bằng chứng, kể cả khi hai lượt giống nhau.
- [ ] Xem lại mọi bất đồng ở các ảnh còn lại trong cả 20 ảnh, không chỉ ảnh được gán độc lập lần hai.

## 3. Chuẩn bị đầu vào và bảo toàn bản gốc

- [x] Xác nhận gói class-a và tiền tố ảnh d22_wa. Manifest có 20 ảnh split=work cùng 10 ảnh demo/calibration; phần Khôi đang review gồm wa01–wa05.
- [x] Cài JPEG gốc từ pack class-a; installer xác nhận đủ 20 ảnh theo manifest/checksum. Đã xem trực tiếp ảnh wa01–wa20, gồm vùng tối sau khi tăng sáng tạm để xem; ảnh tăng sáng chỉ dùng kiểm tra, không thay ảnh gốc.
- [ ] Xác nhận ảnh dùng trong CVAT là JPEG gốc của gói lớp, giữ nguyên tên và kích thước. Nếu kích thước XML khác manifest, xuất lại từ task dùng ảnh gốc.
- [ ] Kiểm tra quyền xem/sửa task CVAT của người gán và Reviewer trước khi bắt đầu review.
- [ ] Nhận XML OMS đầu tiên cho đủ 20 ảnh và XML pose đầu tiên cho đủ 8 ảnh; kiểm tra đúng định dạng CVAT for images 1.1.
- [ ] Nhận các bản gán độc lập riêng của wa08, wa11, wa13, wa15, wa17 (OMS) và wa08, wa13, wa20 (pose). Chỉ mở để so sánh sau khi cả hai lượt đã export.
- [ ] Lưu nguyên các bản nhận được ở vùng làm việc không đưa lên fork public; không ghi đè bản trước review.
- [ ] Xuất/copy bản nhóm đầu tiên vào **exports/before/oms.xml** và **exports/before/pose.xml**; bảo đảm đây là bản trước khi Reviewer sửa.
- [ ] Không đưa JPEG lớp, zip lớp, prelabel, ảnh calibration bổ sung hoặc thông tin đăng nhập lên fork public. Chỉ giữ bằng chứng và tệp bài nộp được yêu cầu.

## 4. Review OMS cho 20 ảnh

### 4.1 Kiểm đủ đối tượng và box

- [ ] Duyệt từng ảnh wa01–wa20 bằng ảnh gốc, xem toàn khung và các vùng tối/che khuất; checker không tự phát hiện người hoặc vật bị bỏ sót.
- [ ] Xác nhận mọi người nhìn thấy có box person, bao gồm trẻ sơ sinh/trẻ nhỏ; không suy ra có người chỉ vì một ghế trẻ trống.
- [ ] Xác nhận mọi child_seat nhìn thấy đều có box, kể cả ghế/nôi đang trống.
- [ ] Xác nhận item có ý nghĩa và đủ căn cứ; không gán các bộ phận cố định của xe. Item có cạnh ngắn dưới 20 px cần review thủ công theo cờ R_SMALL_ITEM, không tự động xóa.
- [ ] Kiểm box ôm phần nhìn thấy, không kéo box qua phần bị che hoặc ngoài ảnh; xác nhận cờ occluded đúng với ảnh.
- [ ] Kiểm box không rỗng, không đảo tọa độ, không vượt kích thước ảnh; xử lý mọi E_BBOX và E_SCHEMA.
- [x] Phần Khôi wa01–wa05: checker đã xác nhận 6 box trong 5 ảnh không có ERROR cấu trúc hoặc tọa độ; ảnh đã được xem trực tiếp và các yêu cầu sửa/kiểm lại ghi trong log.
- [x] Phần Giang trong XML cá nhân: checker đã xác nhận 9 box trên 7 ảnh không có ERROR cấu trúc/tọa độ; ảnh đã được xem trực tiếp và các mục còn nghi vấn ghi trong log.
- [x] Đã đối chiếu trực quan các nhãn OMS cá nhân đang có với ảnh gốc: wa01–wa05 và wa06–wa10. Phát hiện và ghi các mục cần sửa/đối chiếu trong review log; chưa kiểm được bản cuối nhóm.
- [x] Đã xem ảnh wa11–wa20 cùng noisy prelabel để nêu yêu cầu sửa cụ thể: thiếu person ở wa13/wa17/wa18/wa20; box người thiếu hoặc seat sai ở wa11; box trùng wa14; cần kiểm age wa12/wa15; nhãn túi xách wa19 sai class. Chưa xác nhận chúng đã được xử lý trong bản cuối.

### 4.2 Kiểm thuộc tính OMS

- [ ] Kiểm seat theo vị trí hông người/đối tượng và seat map: S3 trái, S4 giữa, S5 phải. S1/S2 là lỗi layout (E_SEAT_LAYOUT).
- [ ] Khi có từ hai person cùng seat, xác minh có phải người lớn bế trẻ hay không. Trường hợp người lớn bế trẻ là hợp lệ: giữ cả hai person, ghi lý do; R_DUP_SEAT là cảnh báo review.
- [ ] Kiểm age theo căn cứ ảnh/guideline, không chỉ đoán theo kích thước pixel. Với person đã xác định là trẻ, bắt buộc bật can_review=true; nếu tuổi chưa đủ căn cứ, ghi rõ cần xác minh.
- [ ] Kiểm belt theo dây thực sự nhìn thấy: dây chéo vai–hông mới là fastened; không thấy dây trong vùng quan sát được thì not_fastened; thiếu căn cứ thì unknown.
- [ ] Không dùng occluded của box làm bằng chứng rằng belt đã thắt. R_BELT_OCC hoặc vùng dây bị che phải được Reviewer xem bằng ảnh.
- [ ] Không tuyên bố belt đạt độ chính xác số học từ gold: tài liệu repo ghi gold chưa có belt được người adjudicate; belt phải có bằng chứng kiểm thủ công.
- [ ] Kiểm mỗi person có đủ seat, age, belt, can_review; enum phải đúng schema. can_review thiếu là lỗi schema.
- [x] Phần Giang trong XML cá nhân: các thuộc tính OMS có mặt và qua kiểm tra schema/seat của checker; đã đối chiếu ảnh, câu hỏi còn lại về belt/harness wa08 được ghi open.
- [x] Đã kiểm bằng mắt các thuộc tính OMS của XML cá nhân hiện có và ghi bất đồng/câu hỏi còn lại (wa02, wa03, wa08); với wa11–wa20 chỉ ghi nhận vấn đề của noisy prelabel để người gán đối chiếu bản cuối.

### 4.3 Xử lý cờ checker

- [ ] Với R_CHILD_REVIEW_FLAG, kiểm lại tuổi. Nếu đúng là trẻ, bật can_review=true; nếu không phải trẻ, sửa age theo bằng chứng. Sau khi bật cờ, R_PENDING có thể còn lại và cần được ghi nhận là đã xem.
- [ ] Với R_PENDING, ghi kết luận xác nhận/không xác nhận, bằng chứng ảnh và lý do; không coi riêng cờ này là ERROR.
- [ ] Với R_DUP_SEAT, ghi lý do nếu là người lớn bế trẻ; nếu không hợp lý, sửa nhãn/seat theo ảnh.
- [ ] Với R_CHILD_DRIVER, kiểm tra lại tuổi và seat; camera này không quan sát S1.
- [ ] Với R_SMALL_ITEM, quyết định giữ, sửa hoặc bỏ theo ảnh và guideline; ghi rõ quyết định trong log.

## 5. Review Pose 17

Danh sách pose-required của class-a là wa01, wa03, wa04, wa05, wa08, wa09, wa13 và wa20.

- [ ] Xác nhận task và XML pose có đúng 8 ảnh trên, không thiếu hoặc thêm ảnh; OMS vẫn có đủ 20 ảnh.
- [ ] Với mỗi người đủ scope, kiểm có skeleton riêng mang nhãn person và thuộc tính seat khớp box OMS ở cùng ảnh. Dùng cặp ảnh + seat để nối, không dùng shape_id giữa task CVAT.
- [ ] Kiểm skeleton có đúng 17 ID, mỗi ID 1–17 xuất hiện đúng một lần; ID 1 là mũi, ID chẵn là bên phải ảnh, ID lẻ là bên trái ảnh.
- [ ] Kiểm từng tọa độ visible trực tiếp trên ảnh. Điểm occluded chỉ đặt khi còn căn cứ vị trí; ngoài khung hoặc không thể suy ra thì dùng outside.
- [ ] Kiểm cờ outside=1 cho điểm ngoài khung; tọa độ của điểm outside bị bỏ qua. Không để điểm ngoài khung thành visible tại tọa độ giả.
- [ ] Áp dụng scope: cần tối thiểu 6 điểm visible và ít nhất một mốc đầu ID 1–5 visible hoặc occluded. Nếu có mốc đầu nhưng dưới 6 điểm visible, giữ UNCERTAIN_SCOPE, ghi lý do và xin quyết định; không xóa box OMS.
- [ ] Nếu người không đủ scope, ghi ảnh, seat, điểm nhìn thấy và căn cứ không vẽ skeleton; không tự suy vị trí khớp bị che.
- [ ] Rà kỹ các ca pose được log nêu: wa01, wa03 (người S3 và S5), wa04 (trẻ S3), wa08 (trẻ S3 và người lớn S5), wa09 (người lớn S5), wa13 (trẻ sơ sinh S3), wa20 (trẻ S5).
- [x] Đã kiểm bằng mắt các pose cá nhân hiện có; checker chỉ kiểm cấu trúc ID, trạng thái, tọa độ cơ bản và cảnh báo scope. Repo không có pose gold cho toàn bộ 17 điểm để Reviewer tuyên bố PCK đầy đủ. Cần kiểm lại sau khi người gán sửa.
- [x] Phần Khôi: checker đã xác nhận cấu trúc 3 skeleton trước review và 4 skeleton sau review không có ERROR về ID/trạng thái/tọa độ. Đây chưa phải xác nhận vị trí keypoint bằng mắt.
- [x] Phần Giang: checker xác nhận 5 skeleton có ID/trạng thái/tọa độ hợp lệ; 5/5 được phân loại IN_SCOPE theo quy tắc. Vị trí các khớp vẫn cần xem ảnh.
- [ ] Với pose wa13 và wa20, ghép seat với OMS cuối của viewer1102; các XML OMS hiện có chưa chứa hai ảnh này.
- [x] Phần Khôi wa03, skeleton S3: đã xem ảnh và xác nhận đầu người S3 bị cắt khỏi mép trái. Bản after có 6 điểm visible nhưng ID 1–5 outside, OUT_OF_SCOPE; đã yêu cầu gỡ skeleton khỏi bản cuối và giữ box OMS.
- [x] Đã xem trực tiếp các skeleton cá nhân có sẵn: wa01/wa03/wa04 của Khôi và wa08/wa09/wa13/wa20 của Giang. Đã ghi các trạng thái/điểm cần sửa ở wa01, wa03 S3/S5, wa04; tọa độ sau sửa chưa được kiểm vì chưa có bản pose cuối.

## 6. Hoàn tất phiếu QC 4

- [x] Tạo **qc/qc_form.csv** theo mẫu; giữ đúng thứ tự cột item,question,answer,evidence,reviewer.
- [x] Điền đủ 8 dòng một lần mỗi mục; câu trả lời chỉ dùng yes/no/N/A, mỗi dòng có bằng chứng và Reviewer.
- [x] **Mục 1 — Person:** trả lời no; ghi wa11 thiếu person S5 trên prelabel và wa13/wa17/wa18/wa20 thiếu person child trên prelabel, chờ OMS nhóm cuối.
- [x] **Mục 2 — Child seat:** trả lời no; ghi child_seat trống S3 wa05 chưa có box trong OMS Khôi.
- [x] **Mục 3 — Seat:** trả lời no; ghi prelabel wa11 gán S1 không có trong seat map.
- [x] **Mục 4 — Age/can_review:** trả lời no; ghi wa12/wa15 cần xác minh age/can_review theo ảnh.
- [x] **Mục 5 — Belt:** trả lời no; ghi thiếu thuộc tính belt ở prelabel wa12/wa19 và câu hỏi belt/harness wa08.
- [x] **Mục 6 — Item:** trả lời no; ghi túi xách S3 wa19 bị prelabel thành person.
- [x] **Mục 7 — Box/occluded:** trả lời no; ghi box wa02 cụt bàn tay và cờ occluded wa03 cần xử lý.
- [x] **Mục 8 — Export:** trả lời no; ghi thiếu bốn XML nhóm before/after, chưa đủ phạm vi để strip-metadata/verify.
- [x] Lý do và tác động của câu trả lời no được ghi trong từng dòng; đề xuất hiện tại là Hold. Cần cập nhật phiếu sau khi có XML cuối và kiểm lại bằng chứng trước bàn giao.
- [x] Đã gọi validator của repo cho `qc/qc_form.csv` và `qc/review_log.csv`; đủ 8 câu, cột, trạng thái, tên ảnh manifest và reviewer.

## 7. Hoàn tất review log và chốt sửa

- [x] Dùng đúng tiêu đề/cột image,issue,status,reason,reviewer; lưu UTF-8 CSV, phân tách bằng dấu phẩy hoặc chấm phẩy. Đã đọc lại CSV sau chỉnh sửa, không có dòng sai số cột.
- [ ] Với mọi lỗi từ checker, lấy đúng file_name từ reports/before/issues.csv hoặc reports/after/issues.csv; cột image phải là tên ảnh gốc trong manifest.
- [x] Rà 21 dòng log hiện có. Ngoài các ca wa01–wa10 và wa13/wa20, đã thêm vấn đề nhìn thấy trên noisy prelabel wa11, wa12, wa14, wa15, wa17, wa18 và wa19; tất cả đều còn open chờ XML OMS cuối.
- [ ] Cập nhật mỗi dòng sau khi kiểm ảnh và bản cuối: fixed khi nhãn đã được sửa; ignored khi xác nhận không có vấn đề cần gán; confirmed khi nhận định/vấn đề được xác nhận và có lý do xử lý; để open chỉ khi chưa giải quyết và nêu ảnh hưởng đến bàn giao.
- [ ] Với các mục wa13/wa20, ghi rõ person trẻ đã được thêm/sửa hay còn thiếu; kết nối bằng chứng OMS với seat của skeleton.
- [ ] Ghi quangts2531 ở cột reviewer cho những dòng mà Reviewer này đã trực tiếp kiểm/chốt. Giữ tên người báo lỗi trong phần reason nếu cần, không nhận thay phần kiểm của người khác.
- [ ] Ghi thêm mọi bất đồng độc lập và các REVIEW còn lại có quyết định thủ công. Nếu không có vấn đề, vẫn giữ header và nêu kết quả đối chiếu trong báo cáo nhóm.
- [x] Phần Khôi: ghi các yêu cầu sửa/chưa thể chốt vào review log với trạng thái open và reviewer quangts2531; ảnh đã xem nhưng chưa có bản sau sửa để xác nhận.
- [x] Phần Giang: cập nhật các dòng wa08–wa10, wa13 và wa20 bằng kết quả cấu trúc và ảnh; giữ open khi cần sửa hoặc thiếu OMS cuối.
- [ ] Xác nhận không còn dòng open trước khi đề xuất Release; nếu còn dòng mở, ghi rõ lý do và đề xuất Hold hoặc yêu cầu xử lý tiếp.

## 8. Chạy checker, so sánh và lưu kết quả

Chạy sau khi đã có đủ export nhóm trước và sau review, từ thư mục gốc repo:

    python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
    python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
    python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
    python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
    python -m oms_lab compare --before reports/before --after reports/after --out reports/compare

- [ ] Kiểm summary.json và issues.csv của cả hai lượt; xem từng ERROR và REVIEW trên ảnh thay vì chỉ đọc tổng số.
- [x] Phần export cá nhân Khôi: đã normalize/check riêng hai XML trước và hai XML after, không quét đè thư mục cha có thư mục con after. Before: 5 ảnh, 6 box, 3 skeleton, 0 ERROR, 1 REVIEW. After: 5 ảnh, 6 box, 4 skeleton, 0 ERROR, 1 REVIEW (wa04 R_PENDING).
- [x] Phần Khôi: OMS XML trước/sau giống hệt nhau; pose after có thêm skeleton S3 ở wa03. Đã chạy lệnh compare cho hai kết quả checker cá nhân: before 5 ảnh/6 box/3 pose/0 ERROR/1 REVIEW; after 5 ảnh/6 box/4 pose/0 ERROR/1 REVIEW. Chưa phải compare toàn bộ bài nhóm.
- [x] Phần Giang: đã normalize/check riêng XML OMS và pose cá nhân. Kết quả: 7 ảnh, 9 box, 5 skeleton, 0 ERROR, 1 REVIEW ở wa08; pose wa08 (2 skeleton), wa09, wa13 và wa20 đều IN_SCOPE theo checker.
- [x] Noisy prelabel wa11–wa20: đã normalize/check riêng; kết quả 10 ảnh, 19 box, 0 pose, 3 ERROR và 1 REVIEW. ERROR: wa11 `E_SEAT_LAYOUT`, wa12 `E_SCHEMA` thiếu belt, wa19 `E_SCHEMA` thiếu belt; REVIEW: wa14 `R_DUP_SEAT`. Đây là kiểm tra prelabel để tìm điểm cần sửa, không phải kết quả bản cuối.
- [ ] Sửa mọi ERROR về schema, tọa độ box, seat layout, ID pose hoặc hình học pose trong bản sau review.
- [ ] Với mỗi REVIEW còn lại, ghi trong review log/báo cáo là đã xác nhận, đã xử lý hay còn cần Coach quyết định. REVIEW không tự động đồng nghĩa ERROR.
- [ ] Dùng compare để xem thay đổi tổng số ảnh/box/pose và lỗi; tự đối chiếu ảnh để xác nhận hình học, vì lệnh compare chỉ so sánh summary.
- [ ] Không chạy lệnh metrics khi chưa có gold riêng do Coach cung cấp. Repo học viên không có gold của lớp; không tự bịa n_bad/n hoặc độ chính xác.
- [ ] Ghi lại lệnh chạy và kết quả cần thiết trong báo cáo nhóm; không đưa các ảnh/manifest dữ liệu lớp ngoài phạm vi cho phép lên fork.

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
- [ ] Nếu chưa đến Rework, đề xuất **Hold** khi tỷ lệ lỗi trên 5% đến 10%, có thuộc tính được chấm dưới 98%, còn thiếu bằng chứng QC hoặc còn vấn đề chưa chốt.
- [ ] Chỉ đề xuất **Release** khi tỷ lệ lỗi box không quá 5%, mọi thuộc tính được chấm đạt ít nhất 98%, review log đã được xử lý và hồ sơ QC đủ bằng chứng.
- [ ] Ghi rõ đây là đề xuất Reviewer dựa trên bằng chứng hiện có; Coach là người xác nhận điểm/gold và quyết định bàn giao cuối.
- [ ] Nêu trong báo cáo các hạn chế đúng theo repo: dữ liệu là ảnh render SVIRO, không có trẻ thật; belt chưa được gold adjudicate; pose gold không bao phủ đủ 17 điểm.
- [x] Đề xuất tạm thời cho hồ sơ hiện có là **Hold**: ảnh gốc đã được xem nhưng thiếu XML nhóm trước/sau, phiếu QC và đủ thành viên; còn 17 mục open trong review log. Chưa có gold của Coach nên chưa thể đưa ra tỷ lệ lỗi hoặc kết luận Release/Rework.

## Tiêu chí hoàn tất checklist

- [ ] Hai bản trước review và hai bản sau review đúng phạm vi; bản cuối không còn ERROR chưa xử lý.
- [ ] Cả 8 câu QC có câu trả lời, người kiểm và bằng chứng; review log phản ánh trạng thái thật và không còn mục mở không được giải thích.
- [ ] Các cảnh cần ưu tiên wa08, wa09, wa10, wa13, wa20 đã được nhìn trực tiếp trên ảnh và có kết luận rõ.
- [ ] Báo cáo nhóm nêu quyết định có căn cứ, phân biệt kết quả checker với kết quả gold; không đưa ra số điểm chưa được Coach cung cấp.
- [ ] verify-submission hoàn tất và đủ hồ sơ nhóm theo SUBMISSION.md.

## Trạng thái review phần Khôi

- [x] Đã đọc hai cặp XML cá nhân, báo cáo cá nhân, manifest, seat map và review log của nhánh remote **2A202603024/annotator-a**.
- [x] Đã chạy checker cho riêng phần cá nhân wa01–wa05 và ghi kết quả cấu trúc vào review log.
- [x] JPEG gốc wa01–wa05 đã cài và xem trực tiếp. Kết luận và yêu cầu sửa từng ảnh được ghi trong review log; wa05 có child_seat trống S3 cần box OMS.
- [ ] Chờ Khôi cập nhật OMS/pose theo các yêu cầu log; sau đó kiểm lại bản cuối và chỉ đóng mục khi sửa đã xác nhận.
- [x] Đã xác nhận checkout hiện tại là **2A202603056**; các chỉnh sửa plan và review log đang nằm trong working tree của nhánh này.
- [ ] Chuyển các cập nhật cần thiết sang nhánh remote **2A202603024/annotator-a** sau khi hoàn tất review; chưa commit hoặc push.

## Trạng thái review phần Giang

- [x] Đã chạy checker trên XML cá nhân sẵn có và ghi kết quả cấu trúc cho các mục wa08–wa10, wa13 và wa20 vào review log.
- [x] JPEG gốc đã cài và xem trực tiếp; wa08 child được xác nhận nhưng belt/harness cần người gán đối chiếu, wa09 và wa10 đã xác nhận, wa13/wa20 là ca thiếu person trong prelabel và cần OMS cuối.
- [ ] Cần XML OMS cuối của viewer1102 để xác nhận pose wa13 S3 và wa20 S5 có person box cùng ảnh/cùng seat.
