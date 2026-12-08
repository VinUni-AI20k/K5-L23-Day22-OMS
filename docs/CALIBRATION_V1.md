# Calibration v1 & Hướng dẫn gán nhãn — Day 22 OMS (Nhóm SongDai · `class-b`)

Tài liệu thống nhất nội bộ của nhóm trước khi gán nhãn bộ ảnh bài làm `d22_wb01.jpg`–`d22_wb20.jpg` (ca chiều `class-b`, seat map `zoe_rear_v1`).

---

## 1. Kết quả Calibration v1 (4 ảnh mẫu `d22_c01`–`d22_c04`)

> **Lưu ý chung:** Các ảnh tối (`d22_c02`, `d22_c04`, `d22_wb01`–`d22_wb03`) bắt buộc kéo **Image Settings → Brightness / Gamma** trong CVAT lên trước khi gán để không bỏ sót người/trẻ hoặc `item` tối màu.

| Ảnh | Đối tượng & Lớp | Seat | Thuộc tính OMS chuẩn | Quy ước thống nhất |
|---|---|---|---|---|
| `d22_c01.jpg` | `child_seat` + `person` (em bé nằm nôi ngược chiều) | `S3` | `person`: `age=child`, `belt=not_fastened` (hoặc `unknown` nếu dây nôi che), **`can_review=true`** | `child_seat` và `person` cùng `S3` là bình thường. `S4`, `S5` trống. |
| `d22_c02.jpg` | `person` (người lớn áo sọc) | `S3` | `person`: `age=adult`, `belt=not_fastened` (dây đỏ treo nguyên trên cột trái), `can_review=false` | Vệt sáng dưới sàn là ánh nắng/bệ ghế, **không** gán `item`. `S4`, `S5` trống. |
| `d22_c03.jpg` | `child_seat` (nôi **trống**, không có trẻ) | `S3` | `child_seat`: `seat=S3` | **Ghế trẻ trống VẪN PHẢI vẽ box `child_seat`**, không vẽ `person`. `S4`, `S5` trống. |
| `d22_c04.jpg` | `item` (túi tối màu bên trái) + `child_seat` + `person` (trẻ bên phải) | `S3` (`item`) · `S5` (`child_seat`, `person`) | `person`: `age=child`, `belt=unknown` (vùng ngực quá tối), **`can_review=true`** | Phải tăng Brightness mới thấy rõ `item` trên `S3` và trẻ trên `S5`. |

---

## 2. Tóm tắt Guideline cốt lõi (`docs/GUIDELINE.md`)

### 2.1 Seat map (`zoe_rear_v1` — camera hàng ghế sau)
- **`S3`**: ghế bên **trái ảnh** · **`S4`**: ghế **giữa** (thường trống, chỉ dùng khi hông đặt giữa) · **`S5`**: ghế bên **phải ảnh**.
- **`S1`, `S2`**: hàng ghế trước (`not_present`) → **tuyệt đối không gán** (báo `E_SEAT_LAYOUT`).
- Xác định `seat` theo **vị trí hông đặt lên bệ ghế**, không tính theo đầu hoặc tay.

### 2.2 Lớp & Thuộc tính OMS
- Box ôm sát **phần nhìn thấy** (không vẽ nốt phần bị che khuất). Ngưỡng chấm IoU với gold: cạnh ngắn `>= 50 px` cần **IoU >= 0.85**, `20–50 px` cần **IoU >= 0.70**.
- **`person`**:
  - `seat`: `S3` / `S4` / `S5`
  - `age`: `adult` / `child` (trẻ trên ghế trẻ / nôi). **Mọi box `age=child` BẮT BUỘC bật `can_review=true`** (nếu tắt sẽ bị flag `R_CHILD_REVIEW_FLAG`).
  - `belt`: `fastened` (chỉ khi thấy rõ dây chéo vai–hông), `not_fastened` (vùng ngực quan sát được không thấy dây, hoặc thấy dây treo nguyên trên cột), `unknown` (che khuất / quá tối không đủ căn cứ).
  - Cờ `occluded` (CVAT): bật khi thân/mặt bị che một phần (ví dụ quai nôi che mặt ở `d22_wb05.jpg`).
- **`child_seat`**: `seat` (`S3` / `S4` / `S5`). Ghế trống vẫn gán box.
- **`item`**: `seat` (`S3` / `S4` / `S5` / `floor` / `other`). Không gán bộ phận cố định của xe (dây an toàn treo cột, tựa đầu, cửa xe).
- **Ngoại lệ:** 2 `person` cùng ghế báo review — nếu là người lớn bế trẻ thì **hợp lệ**, giữ cả 2 box (trẻ là `child`, bật `can_review=true`).

### 2.3 Pose 17 (chỉ 8 ảnh: `wb01, wb03, wb04, wb05, wb08, wb09, wb13, wb20`)
- **ID 1–17 theo TRÁI/PHẢI ẢNH** (không theo giải phẫu, không 0-based):
  - **`1`**: mũi
  - **Số CHẴN (`2, 4, 6, 8, 10, 12, 14, 16`)** = **BÊN PHẢI ẢNH** (mắt, tai, vai, khuỷu, cổ tay, hông, gối, cổ chân)
  - **Số LẺ (`3, 5, 7, 9, 11, 13, 15, 17`)** = **BÊN TRÁI ẢNH**
- **Trạng thái điểm:** `visible` (±5 px), `occluded` (che nhưng còn căn cứ ±20 px), `outside` (ra ngoài khung ảnh như cổ chân bị cắt, hoặc không thể suy ra — checker bỏ qua tọa độ).
- Thuộc tính **`seat`** của skeleton phải trùng `seat` của box `person` tương ứng.
- **Scope:** cần `>= 6/17` điểm `visible` và `>= 1` mốc đầu (`1–5`) `visible`/`occluded`.

### 2.4 Lỗi chết người theo `RUBRIC.md`
- **Bỏ sót trẻ em** hoặc **gán sai trẻ thành `adult`** → **auto Rework**.
- **Không** nộp nguyên `work_noisy.xml` chưa sửa.

---

## 3. Phân công công việc (Khiêm · Thiên · Đức Anh)

### 3.1 Phân công gán nhãn chính & QC

| Thành viên | Vai trò | OMS lần 1 (20 ảnh) | Pose lần 1 (8 ảnh) | Gán độc lập lần 2 (Overlap) | Việc khác |
|---|---|---|---|---|---|
| **Khiêm (P1)** | Host & QC Lead | Job 1 (`wb01`–`wb05`, ảnh trống) | Job 1 (`wb01, wb03, wb04, wb05`) | OMS: `wb11, wb15, wb17` · Pose: `wb08` | Tạo task CVAT, export XML, chạy `normalize`/`check`/`compare`/`strip-metadata`/`verify-submission`, chốt `qc_form.csv`, `review_log.csv`, `group_report.md`, tag nộp |
| **Thiên (P2)** | Annotator OMS trống + Pose | Job 2 (`wb06`–`wb10`, ảnh trống) | Job 2 (`wb08, wb09, wb13, wb20`) | OMS: `wb13` | Sửa lỗi sau review phần Job 2, viết báo cáo cá nhân `<MSSV>_<HoTen>.md` |
| **Đức Anh (P3)** | Annotator Prelabel + Reviewer | Job 3–4 (`wb11`–`wb20`, sửa `work_noisy.xml`) | — | OMS: `wb08` · Pose: `wb13, wb20` | Sửa 4 lỗi có sẵn + soi kỹ từng ảnh `wb11`–`wb20`, cùng P1 đối chiếu overlap & điền `review_log.csv`, viết báo cáo cá nhân `<MSSV>_<HoTen>.md` |

### 3.2 Ma trận Overlap độc lập (0 trùng người)
> Người gán lần 2 phải gán trên **task/ảnh trống riêng**, **không mở XML lần 1** cho tới khi cả hai đã export.

- **OMS (5 ảnh):** `wb08` (P2 → **P3**), `wb11` (P3 → **P1**), `wb13` (P3 → **P2**), `wb15` (P3 → **P1**), `wb17` (P3 → **P1**).
- **Pose (3 ảnh):** `wb08` (P2 → **P1**), `wb13` (P2 → **P3**), `wb20` (P2 → **P3**).

### 3.3 Các lỗi đã phát hiện sẵn trong `work_noisy.xml` (Job 3–4 của Đức Anh)
- `d22_wb11.jpg`: `E_SEAT_LAYOUT` — `seat S1 is not_present on this camera` → đổi sang mã ghế hợp lệ (`S3`/`S5`).
- `d22_wb12.jpg`: `E_SCHEMA` — `missing belt` → bổ sung thuộc tính `belt`.
- `d22_wb19.jpg`: `E_SCHEMA` — `missing belt` → bổ sung thuộc tính `belt`.
- `d22_wb14.jpg`: `R_DUP_SEAT` — 2 người cùng ghế `S3` → mở ảnh kiểm chứng (người lớn bế trẻ hay gán nhầm ghế).
- **Quan trọng:** Prelabel còn có lỗi ẩn (thiếu người, sai hộp, thiếu `child_seat`, thiếu `can_review`) mà checker không tự bắt — bắt buộc kiểm từng ảnh `wb11`–`wb20` bằng mắt.

---

## 4. Lưu ý kỹ thuật trước khi nộp (`verify-submission`)

1. **Cảnh báo `TEAM.md`:** Lệnh `python -m oms_lab verify-submission` kiểm tra bảng thành viên phải có **4 hoặc 5 MSSV khác nhau** và mỗi MSSV có đúng 1 file `report/team/<MSSV>_<HoTen>.md`. Nếu nhóm có thêm thành viên thứ 4 thì điền đủ vào `TEAM.md` (nếu nhóm chỉ có 3 người, báo sớm với Coach để xác nhận ngoại lệ trước khi nộp).
2. **Không commit media/tệp rác:** giữ nguyên `.gitignore` (không push `d22_w*.jpg`, `*.zip`, `work/`, `reports/`, `data/prelabels/`).
3. **Trước commit cuối:** Host chạy bắt buộc `python -m oms_lab strip-metadata` → `python -m oms_lab verify-submission` → gắn tag `day22-submission`.
