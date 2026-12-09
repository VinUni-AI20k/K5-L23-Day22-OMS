# Báo cáo cá nhân Day 22 OMS

- Họ tên: **Phạm Đức Mạnh**
- MSSV: **2A202603079**
- GitHub: `Payjack123`
- Nhóm: T012 — L2A — ca sáng (`class-a`)
- Ngày ghi nhận: 08/12/2026
- Trạng thái: handoff after đã cập nhật; Reviewer đã kiểm một phần quyết định pose và belt. XML nhóm chưa được ghép/chốt.

## Phần việc phụ trách

Tôi phụ trách lượt gán độc lập lần hai trên ảnh gốc của gói `class-a-student.zip`. Hai task được tạo riêng cho lượt này để giữ bản độc lập cho reviewer `quangts2531` đối chiếu.

| Loại nhãn | Ảnh phụ trách | Task / job | Sản phẩm |
|---|---|---|---|
| OMS | `d22_wa08.jpg`, `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg` | Task 36 / job 39 | `oms_independent.xml`: 5 ảnh, 14 box |
| Pose 17 điểm | `d22_wa08.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg` | Task 37 / job 40 | `pose_independent.xml`: 3 ảnh, 4 skeleton, 68 ID điểm |

Bản OMS gồm 8 `person` (4 người lớn và 4 trẻ), 5 `child_seat` và 1 `item`. Bản Pose gồm hai skeleton tại S3 và S5 trên `wa08`, một skeleton tại S3 trên `wa13`, một skeleton tại S5 trên `wa20`.

Áp dụng seat map Zoe hàng sau: S3 bên trái ảnh, S4 ở giữa, S5 bên phải ảnh; không gán S1/S2 trên camera này. Seat được xác định theo vị trí hông. Pose dùng ID 1–17 theo phía ảnh: ID chẵn 2–16 ở bên phải ảnh, ID lẻ 3–17 ở bên trái ảnh, ID 1 là mũi.

## Đóng góp và kiểm chéo

Tôi tạo hai task độc lập trong CVAT, cung cấp gói ảnh ca sáng và yêu cầu ChatGPT hỗ trợ gán nhãn, kiểm tra, xuất XML và chuẩn bị hồ sơ. ChatGPT trực tiếp quan sát ảnh để đặt box/điểm, điền thuộc tính và lưu nhãn qua API CVAT. Việc sử dụng AI được ghi rõ tại đây và trong ghi chú nguồn gốc của gói bàn giao; tôi chưa ghi nhận xác nhận kiểm duyệt của reviewer.

Các bước đã thực hiện với hỗ trợ của ChatGPT:

1. Kiểm tra 20 JPEG của gói lớp theo SHA-256 và kích thước trong manifest; xác nhận các ảnh dùng trong hai task khớp pixel với JPEG gốc.
2. Kiểm tra hai task bắt đầu trống, đúng danh sách ảnh và cấu hình labels của repo. Không mở nhãn của lượt gán đầu, `work_noisy.xml` hoặc gold để tạo lượt gán độc lập này.
3. Gán và kiểm tra trực quan 14 box OMS, gồm ghế trẻ trống và túi xách; gán 4 skeleton theo scope của guideline và đặt trạng thái từng điểm.
4. Xuất từ CVAT ở định dạng **CVAT for images 1.1**, bỏ khối `<meta>`, đối chiếu XML với các đối tượng đã lưu trên CVAT và chạy checker của repo.
5. Chuẩn bị hai XML cùng ghi chú và các mục cần reviewer xác nhận trong gói bàn giao nội bộ.

Kết quả checker cho lượt độc lập ban đầu:

| Bản gán | Số ảnh | Box | Skeleton | ERROR | REVIEW |
|---|---:|---:|---:|---:|---:|
| OMS độc lập | 5 | 14 | 0 | 0 | 4 |
| Pose độc lập | 3 | 0 | 4 | 0 | 0 |

Bốn mục `R_PENDING` của OMS tương ứng bốn box trẻ đã bật `can_review=true` theo guideline. Bản Pose có 52 điểm `visible`, 12 điểm `occluded` và 4 điểm `outside`; cả bốn skeleton thỏa điều kiện scope của checker. Kết quả trên xác nhận định dạng và các quy tắc máy kiểm được, chưa xác nhận độ chính xác nhãn so với gold.

Các ca được ghi nhận trong lượt độc lập ban đầu, giữ để đối chiếu:

| Ảnh và annotation CVAT | Quyết định trong bản độc lập ban đầu | Nội dung cần reviewer đối chiếu |
|---|---|---|
| `wa08`, box 6068, S3 | `age=child`, `can_review=true` | Xác nhận tuổi và bằng chứng dây an toàn |
| `wa08`, skeleton 6081, S3 | Các điểm 1, 3, 5, 7, 12 là `occluded` | Đầu cúi và tay che một số mốc; kiểm vị trí suy được và cờ che khuất |
| `wa08`, skeleton 6082, S5 | Điểm 14–17 là `outside`; điểm 4, 12, 13 là `occluded` | Đầu gối/cổ chân ngoài vùng quan sát; hông và tai khuất cần đối chiếu |
| `wa11`, box 6071, S5 | `belt=unknown` | Người cúi sang cửa phải, không thấy đủ vùng ngực và đường dây để kết luận |
| `wa13`, box 6073 và 6074 | Trẻ S3 bật `can_review`; túi xách là `item` tại S5 | Kiểm nhãn tuổi, biên box túi gồm cả quai và phân biệt dây quần áo với dây an toàn |
| `wa13`, skeleton 6083, S3 | Điểm 5, 12 là `occluded`; hai cổ chân vẫn trong ảnh | Kiểm tai khuất, vùng hông bị tay che và vị trí cổ chân |
| `wa15`, box 6077, S5 | `age=child`, `can_review=true` | Xác nhận tuổi, seat và bằng chứng dây an toàn |
| `wa17`, box 6079 và 6080 | Trẻ S3 bật `can_review`; ghế trẻ trống S5 vẫn có box | Kiểm đủ đối tượng và biên box ghế trống |
| `wa20`, skeleton 6084, S5 | Điểm 4, 13 là `occluded`; các điểm đầu gối/cổ chân trong ảnh | Kiểm tai khuất, hông bị tay che và seat khớp box OMS của bản chính |

**Phản hồi QC ngày 08/12/2026:** đã đọc review log/báo cáo QC tại commit `1effb29`, so sánh XML đã export của Giang/Bùi, xem lại JPEG gốc và cập nhật trực tiếp job Pose 40 với hỗ trợ ChatGPT. Lượt ban đầu được tạo độc lập; việc xem nhãn lượt đầu chỉ diễn ra sau khi các bên đã export.

- **wa11 S5:** giữ belt=unknown cho box 6071 vì không thấy đủ vùng ngực phía trước/đường dây. QC đã có dòng confirmed cho lựa chọn này; việc chốt giữa hai handoff khi ghép nhóm vẫn do reviewer thực hiện.
- **wa08 S3:** ID 2 đổi occluded; ID 12 đổi visible tại (308,422); IDs 1,7 giữ occluded và chỉnh tọa độ. Tinh chỉnh thêm tọa độ khuất của IDs 3,5.
- **wa08 S5:** đưa vai IDs 6/7 tới (796,316)/(602,320), visible; hông IDs 12/13 tới (734,488)/(645,492), visible. Giữ IDs 14–17 outside.
- **wa13 S3 ID 12** và **wa20 S5 ID 13:** giữ occluded do bàn tay/vùng phủ che tâm khớp, kèm lý do để QC kiểm lại.

Handoff sau phản hồi nằm trong `exports/personal/2A202603079/after/`. Box/skeleton giữ nguyên số lượng; Pose hiện có **54 visible, 10 occluded, 4 outside**, đủ 68 ID và bốn skeleton IN_SCOPE. Checker vẫn ghi OMS **0 ERROR/4 REVIEW**, Pose **0 ERROR/0 REVIEW**. Các ID đối tượng CVAT được giữ nguyên.

Xem [phản hồi QC](../../qc/personal/2A202603079/after/qc_response.md) để đọc từng ID và bảng trước/sau. Ngày 09/12/2026, Reviewer đã xem lại overlay: chấp nhận `occluded=0` cho adult S5 wa08; chấp nhận pose wa08 S5 IDs 6/7/12/13, wa08 child S3 IDs 7/12, wa13 S3 ID12 và wa20 S5 ID13 theo trạng thái/tọa độ trong after. Riêng wa08 child S3 IDs 1/2 vẫn open vì vùng mặt không đủ rõ. Các quyết định đã được ghi vào [review log nhóm](../../qc/review_log.csv); XML nhóm vẫn cần được ghép và kiểm, nên trạng thái Hold chưa đổi.

## Bằng chứng

- [Task OMS 36](http://localhost:8080/tasks/36), [job OMS 39](http://localhost:8080/tasks/36/jobs/39).
- [Task Pose 37](http://localhost:8080/tasks/37), [job Pose 40](http://localhost:8080/tasks/37/jobs/40).
- XML ban đầu: [OMS](../../exports/personal/2A202603079/oms.xml), [Pose](../../exports/personal/2A202603079/pose.xml). Bản bàn giao hiện tại: [OMS after](../../exports/personal/2A202603079/after/oms.xml), [Pose after](../../exports/personal/2A202603079/after/pose.xml). Bản chính nhóm vẫn cần 20 ảnh OMS/8 ảnh Pose.
- Checker sau phản hồi: [OMS summary](../../qc/personal/2A202603079/after/oms_summary.json), [OMS issues](../../qc/personal/2A202603079/after/oms_issues.csv), [Pose summary](../../qc/personal/2A202603079/after/pose_summary.json), [Pose issues](../../qc/personal/2A202603079/after/pose_issues.csv).
- Ghi chú sau phản hồi có ID và trạng thái từng điểm: [OMS](../../qc/personal/2A202603079/after/oms_provenance.json), [Pose](../../qc/personal/2A202603079/after/pose_provenance.json).
- [Các mục đề xuất review ban đầu](../../qc/personal/2A202603079/review_candidates.csv) được giữ làm lịch sử. Xem [phản hồi hiện tại](../../qc/personal/2A202603079/after/qc_response.md), [quyết định từng ID](../../qc/personal/2A202603079/after/followup_decisions.json); review log nhóm do reviewer cập nhật sau duyệt.
- [Đối chiếu sau sửa với CVAT](../../qc/personal/2A202603079/after/verification.json) ghi nhận XML khớp nhãn đang lưu. Gói Payjack123_handoff.zip dùng bản sau phản hồi, kèm XML ban đầu, bằng chứng và manifest.json chứa SHA-256.

Lệnh chạy lại từ gốc repo trong môi trường Python của bài lab:

```text
python -m oms_lab normalize --input exports/personal/2A202603079/after/oms.xml --manifest qc/pack_manifest.jsonl --out work/independent/Payjack123/after/oms
python -m oms_lab check --input work/independent/Payjack123/after/oms --out reports/independent/Payjack123/after/oms --config config/lab.yaml --fail-on-confirmed-errors
python -m oms_lab normalize --input exports/personal/2A202603079/after/pose.xml --manifest qc/pack_manifest.jsonl --out work/independent/Payjack123/after/pose
python -m oms_lab check --input work/independent/Payjack123/after/pose --out reports/independent/Payjack123/after/pose --config config/lab.yaml --fail-on-confirmed-errors
```

Nguồn tham khảo: [guideline nhãn](../../docs/GUIDELINE.md), [đề bài](../../STUDENT_LAB.md), [hướng dẫn nộp](../../SUBMISSION.md), [quy tắc sử dụng công cụ](../../RULES.md). Dữ liệu SVIRO / DFKI, giấy phép CC BY-NC-SA 4.0 theo [quy định dữ liệu](../../docs/DATA_USAGE.md). ChatGPT được dùng để hỗ trợ gán nhãn, giải thích quyết định và tạo hồ sơ; cần đối chiếu ảnh khi review.
