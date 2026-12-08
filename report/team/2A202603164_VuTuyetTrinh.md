# Báo cáo cá nhân Day 22 OMS

- Họ tên: Vũ Tuyết Trinh
- MSSV: 2A202603164
- Vai trò: D, gán độc lập lần 2 và đối chiếu bất đồng
- Ca: sáng (`class-a`), ảnh `d22_wa*`

## Phần việc phụ trách

- **OMS gán độc lập lần 2:** 5 ảnh `d22_wa08`, `d22_wa11`, `d22_wa13`, `d22_wa15`, `d22_wa17`, gồm các lớp `person`, `child_seat`, `item`, thuộc tính `seat`, `age`, `belt`, `can_review` và cờ `occluded`.
- **Pose 17 điểm gán độc lập lần 2:** 3 ảnh `d22_wa08` (2 người), `d22_wa13`, `d22_wa20`.
- Gán trong 2 task CVAT riêng là `class-a-Ratdenghi-OMS-indep` và `class-a-Ratdenghi-Pose-indep`. Hai task này không nạp `work_noisy.xml`. Mình không mở bản của Tiến, Mai, Sang cho đến khi đã export xong bản của mình.
- Lượt gán bắt đầu từ prelabel do AI (Claude) tạo, đã được Coach cho phép. Mình chỉnh lại từng box và từng keypoint trên CVAT. So với prelabel, mình xóa 1 box (`child_seat` S5 ở `wa13`) và dời hoặc đổi trạng thái phần lớn keypoint ở cả 4 skeleton.
- Bản độc lập qua `normalize` và `check` với 0 ERROR. 4 REVIEW còn lại đều là cờ `can_review` trên box trẻ em, đúng theo guideline.

## Đóng góp và kiểm chéo

So bản độc lập của mình với bản của Mai (OMS `w08`, pose `w08`, `w13`, `w20`) và bản của Sang (OMS `w11`, `w13`, `w15`, `w17`). Mỗi bất đồng được đối chiếu lại trên ảnh đã tăng sáng và theo `docs/GUIDELINE.md`. Kết quả có 16 mục trong review log: 10 `fixed`, 5 `ignored`, 1 `open`.

**Lỗi đã sửa trên bản của nhóm:**
- `d22_wa11` S5: bản C gán `child_seat`, nhưng ảnh là một người lớn áo trắng. Đã đổi thành `person` adult S5. Đây là lỗi prelabel sai lớp chưa được sửa.
- `d22_wa13` S3 và `d22_wa17` S3: bản C thiếu `person` trẻ trong ghế trẻ. Đã thêm `age=child`, `can_review=true`.
- `d22_wa15` S5: bản C thiếu `child_seat` và trẻ đang để `can_review=false`. Đã thêm ghế và bật cờ.
- `d22_wa08`: bản B để `occluded=0` cho `child_seat` S3 và người lớn S5 dù box chạm mép dưới. Đã đổi thành `1` theo gold demo D3.
- `d22_wa20` pose: bản B gán skeleton `seat=S3`, nhưng bé ngồi S5. Đã sửa để skeleton nối được với box `person` S5.
- `d22_wa08` pose người lớn S5: gối nằm ngoài khung nên đổi thành `outside`; hông bị tay và áo che nên đổi thành `occluded`; vai và khuỷu bên phải ảnh lệch 40–84 px nên chỉnh lại.

**Chỗ mình sai, giữ bản của bạn:** ở `d22_wa13` có mặt bé (ID1–3), khuỷu ID8 và cổ chân ID16; ở `d22_wa08` có tai ID4 và vai ID7. Tăng sáng hoặc phóng to thì thấy rõ bản B đúng.

**Ca đã giải quyết:** ở `d22_wa13`, vùng sáng có dạng tựa ghế ở S5 trông như một ghế nâng (booster). Đối chiếu kỹ trên ảnh thì đó là vệt nắng từ kính sau chiếu lên tựa ghế, nên mình không gán `child_seat`. Bản C cũng không gán, hai bản khớp nhau.

**Ca còn mở:** `belt` của người lớn S5 ở `d22_wa08`. Bản B gán `not_fastened`, bản của mình gán `unknown`. Guideline ghi không thấy dây thì `not_fastened`, còn gold demo D3 dùng `unknown`. Mình đã chuyển cho Trân chốt.

**Ngoài phạm vi:** báo Trân rằng `pose-A` không có skeleton ở `d22_wa05`.

## Bằng chứng

- `qc/review_log.csv`: các dòng có `reviewer=Trinh`, ghi ảnh, bất đồng, trạng thái và lý do.
- `exports/after/oms.xml` và `exports/after/pose.xml`: các ảnh `d22_wa08`, `d22_wa11`, `d22_wa13`, `d22_wa15`, `d22_wa17`, `d22_wa20` sau khi áp các sửa ở trên.
- Lệnh tự kiểm bản độc lập (chạy trên máy, không nộp vì bản độc lập nằm trong `work/`):

  ```text
  python -m oms_lab normalize --input work/independent --manifest work/images.jsonl --out work/indep_norm
  python -m oms_lab check --input work/indep_norm --out reports/indep --config config/lab.yaml
  ```

- Công cụ trên máy: script so bản độc lập với bản nhóm, gồm IoU box, thuộc tính và khoảng cách từng keypoint so với ngưỡng ±5 px cho điểm visible và ±20 px cho điểm occluded. Script nằm trong thư mục `work/` và không nộp.
