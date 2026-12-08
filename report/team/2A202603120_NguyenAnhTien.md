# Báo cáo cá nhân Day 22 OMS

- **Họ tên**: Nguyễn Anh Tiến
- **MSSV**: `2A202603120`
- **Vai trò**: Người A — Annotator OMS + Pose (Nhóm ảnh trống 1)

## Phần việc phụ trách

- **OMS (Task `class-a-Ratdenghi-OMS`, Job 1)**: Gán nhãn mới hoàn toàn cho 5 ảnh trống `d22_wa01.jpg` – `d22_wa05.jpg` với các lớp `person`, `child_seat` và thuộc tính `seat` (`S3`, `S5`), `age`, `belt`, `can_review`, `occluded` theo seat map `config/seat_maps/zoe_rear.json`.
- **Pose 17 điểm (Task `class-a-Ratdenghi-Pose`, Job 1)**: Gán skeleton 17 điểm trên phạm vi 4 ảnh `d22_wa01.jpg`, `d22_wa03.jpg`, `d22_wa04.jpg`, `d22_wa05.jpg` (quy ước ID chẵn bên phải ảnh, ID lẻ bên trái ảnh, điểm ngoài khung đặt `outside=1`, thuộc tính `seat` khớp với box `person`).

## Đóng góp và kiểm chéo

- **Hỗ trợ setup & kiểm tra chung**:
  - Tham gia calibration 4 ảnh `d22_c01`–`d22_c04` cùng nhóm để thống nhất quy tắc `seat`, `belt`, `can_review` và Pose 17 điểm.
  - Khởi tạo 2 task CVAT (`class-a-Ratdenghi-OMS` với segment size 5 và `class-a-Ratdenghi-Pose` với segment size 4), nạp `config/cvat_oms_labels.json`, `config/cvat_pose_labels.json` và upload `data/prelabels/work_noisy.xml` cho phần việc `w11`–`w20`.
  - Cài đặt môi trường `.venv`, chạy `pytest -q` (33 passed), `oms_lab install-pack` cho gói `class-a`, `oms_lab preflight` và chạy `normalize` + `check` trên `exports/before/`.
- **Ca khó đã giải quyết**:
  - **`d22_wa05.jpg`**: Ảnh rất tối ở góc dưới bên trái; sau khi kiểm tra kỹ xác định có 1 `child_seat` (`S3`, `occluded=1`) và 1 `person` (`S3`, `age=child`, `belt=unknown`, `can_review=true`, `occluded=1`). Do em bé nằm quay ngược trong ghế sơ sinh, không thấy mốc đầu (ID 1–5) và có dưới 6/17 điểm `visible` nên kết luận **chưa đủ scope Pose** — giữ nguyên box OMS và không vẽ skeleton.
  - **`d22_wa04.jpg`**: Gán `child_seat` (`S3`, `occluded=1`) và `person` (`S3`, `age=child`, `belt=not_fastened`, `can_review=true`, `occluded=0`), kèm skeleton 17 điểm đầy đủ.

## Bằng chứng

- **Tệp export**: `exports/before/oms.xml`, `exports/before/pose.xml`
- **Kết quả tự kiểm (`reports/before/issues.csv`)**:
  - Cả 5 ảnh `d22_wa01.jpg` – `d22_wa05.jpg` đạt **0 `ERROR`**.
  - Có 2 cảnh báo `R_PENDING` (`REVIEW`) hợp lệ trên `d22_wa04.jpg` (`7fceb871ac636a18-b2`) và `d22_wa05.jpg` (`ccd364e53932983f-b2`) do đã bật `can_review=true` cho đối tượng `child` đúng quy định trong `docs/GUIDELINE.md`.
- **Lệnh kiểm tra đã chạy**:
  ```powershell
  python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
  python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
  ```
