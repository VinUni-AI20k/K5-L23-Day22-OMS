# Nhóm Day 22 OMS

## Thông tin nhóm

- Tên nhóm: T018 (theo tên fork; chờ nhóm xác nhận).
- Level: chờ xác nhận L2/L3 theo LMS. Ca sáng: class-a (người dùng đã xác nhận).
- Mã gói đề: class-a-student.zip; ảnh d22_wa01.jpg–d22_wa20.jpg.
- URL fork: https://github.com/TienVinh03/K5-L23-Day22-T018-OMS

Đây là phân công đề xuất cho 5 người, gồm chủ fork và 4 tài khoản trong ảnh Manage access. Chưa phải xác nhận công việc đã hoàn thành. Điền họ tên và MSSV thật trước khi nộp; không dùng GitHub username thay MSSV.

## Thành viên

| STT | Họ tên | MSSV | Vai trò và phần việc |
|---:|---|---|---|
| 1 | Hoàng Nam | | A — OMS w01–w05; pose w01, w03, w04, w05; báo cáo cá nhân. GitHub: hoangnam312. |
| 2 | Nguyễn Mạnh Dũng | | B — OMS w06–w10; pose w08, w09, w13, w20; báo cáo cá nhân. GitHub: ngmanhdunggg. |
| 3 | Hoàng Quốc Mạnh | 2A202603219 | C — sửa prelabel OMS w11–w20 theo ảnh; phối hợp B để seat của pose khớp box; báo cáo cá nhân. GitHub: quocmanh0502. |
| 4 | Khởi Văn (chờ họ tên đầy đủ) | | D — gán OMS độc lập w08, w11, w13, w15, w17; pose độc lập w08, w13, w20; bàn giao hai bản cho reviewer; báo cáo cá nhân. GitHub: khoivancw. |
| 5 | Chủ fork TienVinh03 (chờ họ tên) | 2A202603269 | E — đề xuất trưởng nhóm/reviewer: setup, quyền CVAT, seat map, lưu before, chạy checker, QC 8 mục, review log, tổng hợp after và báo cáo nhóm, kiểm hồ sơ nộp; báo cáo cá nhân. |

Giữ các cột của bảng để lệnh tự kiểm đối chiếu MSSV. Nhóm 4 người để trống hàng số 5. Mỗi thành viên nộp một [báo cáo cá nhân](report/team/MSSV_HoTen.md). Trưởng nhóm kiểm danh sách thành viên, báo cáo và tag trước khi nộp.

## Phạm vi ảnh và cách phối hợp

`w01` là `d22_wa01.jpg` ở ca sáng hoặc `d22_wb01.jpg` ở ca chiều. Giữ nguyên tên và kích thước JPEG; chỉ dùng một gói đúng ca.

- Cả nhóm đọc [guideline](docs/GUIDELINE.md) và thống nhất trên 4 ảnh calibration `d22_c01`–`d22_c04` trước khi gán bài. Calibration không nộp.
- Cách làm đã chốt: mỗi thành viên dùng CVAT riêng, export XML rồi push vào fork để E tổng hợp và kiểm. Không cần CVAT chung. Mỗi máy lấy gói class-a của lớp và dùng cùng labels trong config/.
- OMS: A tạo task cho w01–05, B cho w06–10, C cho w11–20; labels từ `config/cvat_oms_labels.json`. A/B tự gán từ ảnh trống. C upload `data/prelabels/work_noisy.xml` để sửa trên đúng 10 ảnh w11–20.
- Pose: A tạo task cho w01, w03, w04, w05; B cho w08, w09, w13, w20. Dùng labels từ `config/cvat_pose_labels.json`. Kiểm tra tên ảnh thay vì dựa vào image id do CVAT tự tạo.
- Máy đã chuẩn bị 4 ZIP ảnh cục bộ trong `work/cvat-upload/`: `class-a-T018-OMS.zip` (20 ảnh), `class-a-T018-Pose.zip` (8 ảnh), `class-a-T018-OMS-independent.zip` (5 ảnh) và `class-a-T018-Pose-independent.zip` (3 ảnh). Dùng hai bộ independent cho D; không upload prelabel vào các task độc lập. Các ZIP không thuộc hồ sơ public.
- D dùng task riêng cho hai lượt gán độc lập. Không mở XML, prelabel hoặc kết quả của người gán lần đầu cho các ảnh gán độc lập trước khi cả hai bên đã export. Giữ bản độc lập cục bộ dưới `work/independent/` cho đến khi cả hai bên hoàn tất export; sau đó có thể bàn giao trong thư mục độc lập theo quy ước bên dưới.
- E tổng hợp các XML lượt đầu theo tên ảnh, kiểm đủ OMS 20 ảnh/Pose 8 ảnh và lưu thành `exports/before/oms.xml`, `exports/before/pose.xml` trước khi đối chiếu/sửa. Giữ nguyên bản before làm bằng chứng; không tái tạo before từ kết quả đã sửa.
- Reviewer đối chiếu hai lượt với ảnh gốc, ghi bất đồng và lý do vào `qc/review_log.csv`. Thành viên sửa trong CVAT riêng rồi bàn giao XML after; E tổng hợp thành `exports/after/oms.xml` và `exports/after/pose.xml`. Mọi export dùng CVAT for images 1.1, không kèm ảnh.
- Mỗi người tự ghi đóng góp thực tế trong báo cáo `<MSSV>_<HoTen>.md`; E tổng hợp đủ 4 mục trong báo cáo nhóm. Mẫu QC đang để trống, phải trả lời bằng kiểm tra thật.

## Bàn giao XML qua Git

| Thành viên | Thư mục lượt đầu | Tệp và phạm vi cần có |
|---|---|---|
| Nam | `exports/members/hoangnam312/before/` | `oms.xml`: w01–05; `pose.xml`: w01, w03, w04, w05 |
| Dũng | `exports/members/ngmanhdunggg/before/` | `oms.xml`: w06–10; `pose.xml`: w08, w09, w13, w20 |
| Mạnh | `exports/members/quocmanh0502/before/` | `oms.xml`: w11–20 |
| Văn | `exports/independent/khoivancw/` | `oms.xml`: w08, w11, w13, w15, w17; `pose.xml`: w08, w13, w20. Chỉ push sau khi các bên đã export độc lập. |

Sau review, A/B/C đặt XML mới vào thư mục `after/` song song với `before/` của mình. Mỗi thành viên làm nhánh riêng và chỉ sửa file thuộc phần mình; E quản lý hai thư mục nộp cuối `exports/before/` và `exports/after/`.

Trước push, bỏ khối `<meta>` của XML bàn giao vì có thể chứa thông tin tài khoản. Có thể dùng hàm có sẵn của repo cho từng tệp; ví dụ với OMS lượt đầu của Nam (đổi đường dẫn cho tệp của mình):

```powershell
& .\.venv\Scripts\python.exe -c "from pathlib import Path; from oms_lab.xmlio import cvat_xml_without_metadata; p=Path('exports/members/hoangnam312/before/oms.xml'); cleaned=cvat_xml_without_metadata(p); p.write_bytes(cleaned) if cleaned is not None else None"
```

Khi tổng hợp, ghép theo tên JPEG và giữ kích thước/nhãn/tọa độ; kiểm trùng/thiếu ảnh và đánh lại image id duy nhất trong mỗi XML cuối. Không nối nguyên văn nhiều file XML, không trộn nhãn độc lập vào kết quả chính, không normalize toàn bộ `exports/` vì sẽ đọc lặp các bản bàn giao. Chỉ chạy checker trên hai thư mục cuối theo lệnh bên dưới. Giữ nguyên các bản nguồn để truy lại đóng góp.

## Trình tự trong 4 giờ

| Mốc | Việc và bàn giao |
|---|---|
| 0–45 phút | Cả nhóm calibration; từng người cài đúng gói và tạo task CVAT riêng theo phạm vi ảnh; E chốt quy ước bàn giao XML. |
| 45–150 phút | A/B/C gán lượt đầu song song với D gán độc lập; E chuẩn bị QC, nhận XML qua Git và tổng hợp before khi đủ. |
| 150–210 phút | E chủ trì review, A/B/C sửa phần mình, D giải thích bất đồng; hoàn thiện QC/log, export after và chạy so sánh. |
| 210–240 phút | Mỗi người hoàn tất báo cáo; E kiểm hồ sơ, chuẩn bị commit/tag; mỗi người nộp cùng URL fork lên LMS cá nhân. |

## Môi trường và lệnh chạy trên Windows

Repo dùng Python >=3.10. Theo đề, ưu tiên CVAT do lớp cấp; người dùng đã chốt mỗi thành viên dùng CVAT riêng và bàn giao XML qua Git. Trên máy trưởng nhóm, CVAT Docker cục bộ `http://localhost:8080` đã kiểm HTTP 200, phiên bản 2.74.1; máy còn một CVAT khác ở cổng 8081 (2.81.0). Giữ đúng gói class-a, tên ảnh, labels và định dạng export giữa các máy. Chạy các lệnh từ gốc repo; dùng Python trong `.venv` để không phụ thuộc chính sách Activate.ps1 của PowerShell.

Đã tạo `.venv` Python 3.11.9, cài requirements, chạy bộ test thành công, qua preflight/schema, kiểm SHA-256 và kích thước đủ 20 JPEG, và chạy thử normalize/check trên demo D3 với 0 ERROR, 2 REVIEW. Gói class-a đã được install-pack cài vào `data/images/`; manifest bài làm nằm ở `qc/pack_manifest.jsonl`. Phiên bản thư viện thực tế lưu cục bộ tại `work/requirements-installed.txt`. Đây là kiểm tra môi trường, chưa phải kết quả gán nhãn bài làm. Chưa tạo task/kiểm quyền tài khoản CVAT.

```powershell
# Mỗi thành viên tạo môi trường riêng sau khi clone fork (chỉ làm lần đầu).
python -m venv .venv
& .\.venv\Scripts\python.exe -m pip install --no-cache-dir -r requirements.txt
& .\.venv\Scripts\python.exe -m pytest -q
& .\.venv\Scripts\python.exe -m oms_lab preflight --config config/lab.yaml

# Chỉ chạy sau khi có gói đúng ca. Thay đường dẫn bằng thư mục chứa data/ đã giải nén.
& .\.venv\Scripts\python.exe -m oms_lab install-pack --pack "DUONG_DAN_THU_MUC_GOI_DUNG_CA"

# Chạy khi đã có đủ export before và after từ CVAT.
& .\.venv\Scripts\python.exe -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
& .\.venv\Scripts\python.exe -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
& .\.venv\Scripts\python.exe -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
& .\.venv\Scripts\python.exe -m oms_lab check --input work/after --out reports/after --config config/lab.yaml --fail-on-confirmed-errors
& .\.venv\Scripts\python.exe -m oms_lab compare --before reports/before --after reports/after --out reports/compare
& .\.venv\Scripts\python.exe -m oms_lab strip-metadata
& .\.venv\Scripts\python.exe -m oms_lab verify-submission
```

`preflight` chỉ kiểm tài nguyên cục bộ; không chứng minh đã cài gói 20 ảnh hay truy cập được CVAT. Checker không phát hiện hết người bị bỏ sót và không thay người kiểm ảnh.

## Git, quyền truy cập và hồ sơ nộp

- Theo ảnh người dùng cung cấp, `khoivancw` và `quocmanh0502` còn Pending Invite. Hai thành viên cần nhận lời mời GitHub; quyền CVAT được kiểm riêng trong workspace lớp.
- Mỗi người dùng CVAT trên máy mình; không cần cấu hình truy cập mạng giữa các máy. Quyền GitHub dùng để bàn giao XML đã bỏ metadata và báo cáo, quyền CVAT do từng người kiểm trên hệ thống mình dùng.
- Mỗi người clone cùng fork và làm nhánh riêng; bàn giao vào thư mục riêng theo bảng ở trên để tránh sửa đè. E quản lý 4 XML cuối và file tổng hợp; từng người sửa báo cáo cá nhân của mình.
- Không commit ảnh lớp, ZIP, prelabel, bản độc lập trong work/, gold hoặc thông tin đăng nhập. Giữ nguyên demo/calibration có sẵn trong starter.
- Cần đủ: 4 XML before/after, `qc/pack_manifest.jsonl` do install-pack tạo, 2 CSV QC/review, TEAM có MSSV thật, báo cáo nhóm và đúng một báo cáo cho mỗi MSSV.
- Fork phải public; đối chiếu tên repo với mẫu `K5-<Level>-DAY22-<TenNhom>-OMS` trong [SUBMISSION.md](SUBMISSION.md). Chuỗi `L23` trong tên hiện tại chưa xác nhận được level L2/L3 trên LMS.
- Khi hồ sơ đã được kiểm và nhóm chốt bản nộp, tạo/push tag `day22-submission`. Mỗi người nộp cùng URL fork trên LMS; chỉ gửi thêm SHA nếu LMS yêu cầu. Hạn nộp theo LMS/Coach.
- Công cụ AI được dùng để đọc đề, giải thích lệnh, thiết lập môi trường và đề xuất phân công; nhãn, bằng chứng QC và quyết định bàn giao do nhóm trực tiếp kiểm trên ảnh và chịu trách nhiệm.
