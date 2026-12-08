# Báo cáo cá nhân Day 22 OMS — Nguyễn Trọng Hùng (2A202603146)

## Phần việc phụ trách

- **Họ tên / MSSV:** Nguyễn Trọng Hùng — `2A202603146`
- **Gói đề:** Ca sáng (`class-a`, seat map `zoe_rear_v1`, băng ghế sau gồm `S3`, `S4`, `S5`).
- **Phạm vi ảnh & loại nhãn:** Rà soát và sửa nhãn **OMS** (`person`, `child_seat`, `item`) trên **10 ảnh có prelabel** từ `d22_wa11.jpg` đến `d22_wa20.jpg` (không làm Pose).
- **Nhóm việc thực hiện:**
  - Tạo task CVAT local (`class-a-hung-oms`) bằng bộ nhãn `config/cvat_oms_labels.json` trên đúng 10 ảnh gốc của ca sáng.
  - Đối chiếu `data/prelabels/work_noisy.xml` trực tiếp trên từng ảnh và theo `docs/GUIDELINE.md`, gán bằng `Shape`, kiểm tra tự động bằng `oms_lab normalize` và `oms_lab check`.
  - Xuất XML định dạng `CVAT for images 1.1` (không kèm ảnh) thành `hung_oms_before.xml` bàn giao riêng cho trưởng nhóm (Dũng) ghép `exports/before/oms.xml`, kèm danh sách ca khó/ảnh tối cần lưu ý khi review.
  - Phối hợp đối chiếu mã ghế trên 2 ảnh có Pose (`d22_wa13.jpg` và `d22_wa20.jpg`) với Trại và kiểm chéo kết quả ghép `AFTER` (Mục 4) cho Dũng.

## Đóng góp và kiểm chéo

- **Xử lý lỗi schema và prelabel trên 10 ảnh (`d22_wa11.jpg`–`d22_wa20.jpg`):**
  - Sửa lỗi layout `E_SEAT_LAYOUT` trên `d22_wa11.jpg` (`seat=S1` → `S3`) và bổ sung box `person` ghế `S5` bị bỏ sót.
  - Sửa 2 lỗi `E_SCHEMA` thiếu thuộc tính `belt` trên `d22_wa12.jpg` (`S3`) và `d22_wa19.jpg` (`S5`).
  - Xóa box `person` trùng ghế (`R_DUP_SEAT`) trên `d22_wa14.jpg` (`S3`).
  - Đổi 3 đồ vật bị prelabel gán nhầm thành `person` về đúng lớp `item`: thùng carton trên `d22_wa12.jpg` (`S5`), túi xách màu đen trong vùng tối trên `d22_wa16.jpg` (`S3`) và ba lô đỏ trên `d22_wa19.jpg` (`S3`).
  - Xử lý toàn bộ **5 ca trẻ em** để không bỏ sót trẻ và không bị lỗi `R_CHILD_REVIEW_FLAG`: bổ sung `person` (`age=child`, `can_review=true`) trong `child_seat` trên `d22_wa13.jpg` (`S3`), `d22_wa17.jpg` (`S3`), `d22_wa18.jpg` (`S3`), `d22_wa20.jpg` (`S5`); sửa `age=adult` → `child` + bật `can_review=true` và bổ sung `child_seat` bị sót trên `d22_wa15.jpg` (`S5`).
- **Ca điển hình đã phát hiện và giải quyết:**
  - Trên **`d22_wa20.jpg`** (ảnh nằm trong phạm vi Pose 17), bản prelabel `work_noisy.xml` chỉ có 2 `child_seat` ở `S3` và `S5` nhưng bỏ sót hoàn toàn bé trai ngồi ở `S5`. Sau khi bổ sung box `person` (`age=child`, `can_review=true`), trong bước tự kiểm trước khi gửi trưởng nhóm đã phát hiện thuộc tính `seat` đang để mặc định `S3` và sửa kịp thời thành **`S5`** để khớp với ghế trẻ và skeleton Pose của Trại.
- **Phối hợp & kiểm chéo:**
  - Đối chiếu mã ghế `person` trên `d22_wa13.jpg` (`S3`) và `d22_wa20.jpg` (`S5`) với Trại để đảm bảo đồng bộ giữa `oms.xml` và `pose.xml`.
  - Nhận kiểm chéo phần ghép `AFTER` (Mục 4) cho trưởng nhóm (Dũng), kiểm tra đủ 10 ảnh `w11–w20`, khớp ghế và không còn lỗi `ERROR`.

## Bằng chứng

- **Kết quả checker trên `data/prelabels/work_noisy.xml` trước khi sửa:** `10 ảnh, 19 box, 3 ERROR, 1 REVIEW` (`reports/noisy/issues.csv`):
  - `E_SEAT_LAYOUT`: `d22_wa11.jpg` (`865da63d190cf090-b1`, `S1`).
  - `E_SCHEMA` (missing `belt`): `d22_wa12.jpg` (`aa8c7f45444d6f79-b2`), `d22_wa19.jpg` (`d040befb22eec86a-b2`).
  - `R_DUP_SEAT`: `d22_wa14.jpg` (`16596c5ce08d9d01-b1|16596c5ce08d9d01-b2`, `S3`).
- **Kết quả checker trên bản `hung_oms_before.xml` xuất từ CVAT local:** `10 ảnh, 24 box, 0 ERROR, 5 REVIEW` (chỉ còn đúng 5 cảnh báo `R_PENDING` do đã bật `can_review=true` trên 5 trẻ):
  - `d22_wa13.jpg` (`a227a59d85cedf62-b2`, `S3`), `d22_wa15.jpg` (`74ee075b719f8332-b3`, `S5`), `d22_wa17.jpg` (`1de5b86e08166adf-b3`, `S3`), `d22_wa18.jpg` (`a9386ad6dd959ee4-b1`, `S3`), `d22_wa20.jpg` (`693a2f20979fcd5f-b1`, `S5`).
- **Tài liệu và công cụ tham khảo:** Sử dụng tài liệu `STUDENT_LAB.md`, `docs/GUIDELINE.md`, `SUBMISSION.md` của repo đề và công cụ checker `oms_lab`; có dùng trợ lý AI để giải thích lệnh CLI và đọc kết quả checker, đồng thời tự thao tác vẽ và kiểm tra toàn bộ 10 ảnh trên CVAT local trước khi xuất bàn giao.
