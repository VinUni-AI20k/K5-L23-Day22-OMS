# Báo cáo cá nhân Day 22 OMS

- Họ tên: **Phạm Đức Mạnh**
- MSSV: **2A202603079**
- GitHub: `Payjack123`
- Nhóm: T012 — L2A — ca sáng (`class-a`)
- Ngày ghi nhận: 08/12/2026
- Trạng thái: đã chuẩn bị bản gán độc lập và hồ sơ bàn giao; chờ reviewer đối chiếu với lượt gán đầu.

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

Kết quả checker cho phạm vi cá nhân:

| Bản gán | Số ảnh | Box | Skeleton | ERROR | REVIEW |
|---|---:|---:|---:|---:|---:|
| OMS độc lập | 5 | 14 | 0 | 0 | 4 |
| Pose độc lập | 3 | 0 | 4 | 0 | 0 |

Bốn mục `R_PENDING` của OMS tương ứng bốn box trẻ đã bật `can_review=true` theo guideline. Bản Pose có 52 điểm `visible`, 12 điểm `occluded` và 4 điểm `outside`; cả bốn skeleton thỏa điều kiện scope của checker. Kết quả trên xác nhận định dạng và các quy tắc máy kiểm được, chưa xác nhận độ chính xác nhãn so với gold.

Các ca cần giải thích khi bàn giao:

| Ảnh và annotation CVAT | Quyết định trong bản độc lập | Nội dung cần reviewer đối chiếu |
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

**Đối chiếu hai lượt:** chưa thực hiện trong hồ sơ này. Reviewer cần nhận cả hai bản đã export, xác nhận các bất đồng, điền review log và chốt nhãn vào bản `after` của nhóm. Những dòng trên là ghi chú của bản độc lập, chưa phải bất đồng đã xác nhận với người gán đầu. Chưa có quyết định Release/Hold/Rework cho hồ sơ nhóm.

## Bằng chứng

- [Task OMS 36](http://localhost:8080/tasks/36), [job OMS 39](http://localhost:8080/tasks/36/jobs/39).
- [Task Pose 37](http://localhost:8080/tasks/37), [job Pose 40](http://localhost:8080/tasks/37/jobs/40).
- Hai XML độc lập trong repo: [OMS](../../exports/personal/2A202603079/oms.xml) và [Pose](../../exports/personal/2A202603079/pose.xml). Đây là phạm vi cá nhân để đối chiếu; bản chính của nhóm cần đủ 20 ảnh OMS và 8 ảnh Pose.
- Kết quả checker: [tóm tắt OMS](../../qc/personal/2A202603079/oms_summary.json), [các mục OMS](../../qc/personal/2A202603079/oms_issues.csv), [tóm tắt Pose](../../qc/personal/2A202603079/pose_summary.json), [các mục Pose](../../qc/personal/2A202603079/pose_issues.csv).
- Ghi chú có ID annotation và trạng thái từng điểm: [OMS](../../qc/personal/2A202603079/oms_provenance.json), [Pose](../../qc/personal/2A202603079/pose_provenance.json).
- [Các mục đề xuất review](../../qc/personal/2A202603079/review_candidates.csv) đang để mở và chờ người kiểm xác nhận; chưa phải review log đã chốt của nhóm.
- [Đối chiếu với CVAT](../../qc/personal/2A202603079/verification.json) ghi nhận hai bản export khớp nhãn đang lưu khi chuẩn bị hồ sơ. Gói nội bộ `Payjack123_handoff.zip` có cùng hai XML, các bằng chứng trên và `manifest.json` chứa SHA-256 của từng tệp.

Lệnh chạy lại từ gốc repo trong môi trường Python của bài lab:

```text
python -m oms_lab normalize --input exports/personal/2A202603079/oms.xml --manifest qc/pack_manifest.jsonl --out work/independent/Payjack123/oms_normalized
python -m oms_lab check --input work/independent/Payjack123/oms_normalized --out reports/independent/Payjack123/oms --config config/lab.yaml --fail-on-confirmed-errors
python -m oms_lab normalize --input exports/personal/2A202603079/pose.xml --manifest qc/pack_manifest.jsonl --out work/independent/Payjack123/pose_normalized
python -m oms_lab check --input work/independent/Payjack123/pose_normalized --out reports/independent/Payjack123/pose --config config/lab.yaml --fail-on-confirmed-errors
```

Nguồn tham khảo: [guideline nhãn](../../docs/GUIDELINE.md), [đề bài](../../STUDENT_LAB.md), [hướng dẫn nộp](../../SUBMISSION.md), [quy tắc sử dụng công cụ](../../RULES.md). Dữ liệu SVIRO / DFKI, giấy phép CC BY-NC-SA 4.0 theo [quy định dữ liệu](../../docs/DATA_USAGE.md). ChatGPT được dùng để hỗ trợ gán nhãn, giải thích quyết định và tạo hồ sơ; cần đối chiếu ảnh khi review.
