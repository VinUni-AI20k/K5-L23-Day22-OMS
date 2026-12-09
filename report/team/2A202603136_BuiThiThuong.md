# Báo cáo cá nhân Day 22 OMS — Bùi Thị Thường

## Phần việc phụ trách

- Sửa prelabel box OMS cho 10 ảnh từ `d22_wa11.jpg` đến `d22_wa20.jpg` của nhóm T012 (ca sáng, `class-a`).
- Dùng CVAT local để đối chiếu box và thuộc tính với ảnh gốc, seat map và guideline. Phần phụ trách không bao gồm vẽ pose.

## Đóng góp và kiểm chéo

- Rà các box `person`, `child_seat` và `item`, kiểm mã ghế và thuộc tính trên box người. Ở `d22_wa15.jpg`, box người của bé và box ghế trẻ đều là `S5`. Box bé có `age=child` và `can_review=true`; box ghế có `occluded=1` vì bé che một phần đệm ghế.
- Đối chiếu thuộc tính `seat` giữa XML OMS và XML pose của Nguyễn Trường Giang (commit `6a0d682`): `d22_wa13.jpg` cùng là `S3`, `d22_wa20.jpg` cùng là `S5`. Lượt kiểm này chỉ xác nhận mã ghế, không đánh giá tọa độ các điểm pose.

## Bằng chứng

- [XML OMS cá nhân](../../exports/personal/viewer1102/oms.xml), commit `5b72013`: 10 ảnh, 24 box, định dạng CVAT for images 1.1, đã bỏ metadata CVAT. Đây là phần bàn giao trước review, không phải XML nộp chung của nhóm.

## Kết luận review bổ sung — 09/12/2026

- Ở `d22_wa11.jpg`, chốt `can_review=false` cho các person trong handoff.
- Ở `d22_wa12.jpg`, chốt `can_review=true` cho person adult S3. Cảnh báo `R_PENDING` của checker được giữ làm cảnh báo review theo quyết định này.
- Các giá trị trên đã có trong XML OMS bàn giao; không chỉnh sửa XML theo kết luận này. Việc ghép và kiểm tra trên XML nhóm vẫn đang chờ.
