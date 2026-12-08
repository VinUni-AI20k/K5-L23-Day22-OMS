# Phản hồi QC — Phạm Đức Mạnh / Payjack123

- MSSV: 2A202603079; ca sáng class-a; nhóm T012; ngày cập nhật 08/12/2026.
- Phản hồi có ChatGPT hỗ trợ xem ảnh, đối chiếu XML, sửa CVAT và soạn ghi chú theo yêu cầu của Phạm Đức Mạnh.
- Đã đọc QC tại commit `1effb29`, đối chiếu XML đã export của Giang/Bùi. Bản độc lập ban đầu tại commit `9bbdb84` và các đường dẫn XML gốc được giữ nguyên.
- Trạng thái: **handoff sau phản hồi đã cập nhật; chờ quangts2531 kiểm lại và chốt bản nhóm**. Không tự đóng các dòng trong review log nhóm.

## Belt wa11 S5 — giữ unknown

Box CVAT **6071** giữ **belt=unknown**. Người cúi sát cửa phải; ảnh chủ yếu cho thấy lưng, vai và mặt ngoài cánh tay. Vùng ngực phía trước và đường dây vai–hông không quan sát đủ. Không thấy dây trên lưng/tay áo không chứng minh được dây không thắt ở mặt trước. Theo guideline, thiếu bằng chứng dùng unknown; not_fastened cần vùng liên quan quan sát được mà không thấy dây.

[Review log](../../../review_log.csv) đã có một dòng **confirmed** cho lựa chọn unknown của box 6071. Dòng đối chiếu rộng hơn với Bùi (not_fastened) vẫn open để reviewer quyết định khi ghép bản nhóm. Phía Mạnh xác nhận đề xuất **giữ unknown**, không đổi để khớp lượt khác khi ảnh chưa đủ bằng chứng.

## Quyết định các mốc pose QC yêu cầu

Tọa độ trên JPEG gốc 960 × 640, ID theo phía ảnh.

| Ảnh / seat | ID | Bản độc lập ban đầu | Bản sau phản hồi QC | Căn cứ |
|---|---:|---|---|---|
| wa08 / S3 | 1 | occluded (268,334) | **occluded (268,324)** | Đầu cúi, tóc che phần trên mặt; chưa xác định chắc đầu mũi visible. Dời tọa độ suy được khỏi vùng cằm. |
| wa08 / S3 | 2 | visible (281,327) | **occluded (281,313)** | Vị trí mắt phải ảnh dưới tóc; chi tiết tối thấp hơn trên mặt không đủ xác nhận là mắt nhìn rõ. |
| wa08 / S3 | 7 | occluded (254,347) | **occluded (244,350)** | Đầu và tay giơ lên che tâm vai trái ảnh; suy tâm theo gốc cánh tay. |
| wa08 / S3 | 12 | occluded (302,415) | **visible (308,422)** | Tâm hông phải ảnh ở vùng quần nhìn thấy, ngoài phần bàn tay phủ trên đùi. |
| wa08 / S5 | 6 | visible (786,296) | **visible (796,316)** | Đưa từ gần cổ vào tâm đầu cánh tay, phù hợp nhận xét QC. |
| wa08 / S5 | 7 | visible (587,302) | **visible (602,320)** | Điểm cũ quá cao và lệch trái; đưa vào tâm đầu cánh tay. |
| wa08 / S5 | 12 | occluded (716,450) | **visible (734,488)** | Gốc đùi/quần nhìn thấy, không bị tay hoặc vật khác che; bóng tối, quần áo thường không tự tạo occluded. |
| wa08 / S5 | 13 | occluded (633,466) | **visible (645,492)** | Đưa từ vùng eo cao xuống tâm hông/gốc đùi quan sát được. |
| wa13 / S3 | 12 | occluded (281,544) | **giữ occluded (281,544)** | Bàn tay/vùng yếm phủ tâm hông; còn căn cứ suy vị trí từ thân và đùi. |
| wa20 / S5 | 13 | occluded (652,430) | **giữ occluded (652,430)** | Bàn tay đi qua hông; không dùng vùng quần lộ cạnh đó thay cho tâm khớp bị che. |

Tinh chỉnh thêm tọa độ khuất wa08 S3: ID 3 thành (258,315), ID 5 thành (232,306), đều giữ occluded. Tổng **10 ID thay đổi tọa độ hoặc trạng thái**; vẫn đủ 4 skeleton/68 ID. IDs **14–17 của adult wa08 S5 vẫn outside**, thống nhất hai lượt và dòng confirmed của QC.

Còn **bốn trạng thái khác lượt đầu** mà phía Mạnh đề xuất giữ occluded: wa08 S3 IDs **1,7**; wa13 S3 ID **12**; wa20 S5 ID **13**. Đây là phản hồi người gán kèm căn cứ, chưa thay cho phê duyệt QC. Các tọa độ khác giữa hai lượt được ghi đầy đủ trong bảng so sánh; chênh lệch giữa hai người không phải độ chính xác theo gold.

## Handoff cập nhật

- [OMS after](../../../../exports/personal/2A202603079/after/oms.xml): 5 ảnh/14 box, giữ belt wa11 S5 unknown và các box khác.
- [Pose after](../../../../exports/personal/2A202603079/after/pose.xml): 3 ảnh/4 skeleton/68 ID; **54 visible, 10 occluded, 4 outside**.
- Bản ban đầu: [OMS](../../../../exports/personal/2A202603079/oms.xml), [Pose](../../../../exports/personal/2A202603079/pose.xml).
- [Quyết định JSON](followup_decisions.json), [phản hồi CSV](followup_response.csv), [so sánh trước](pose_comparison_before.csv), [so sánh sau](pose_comparison_after.csv).
- [Tóm tắt OMS](oms_summary.json), [tóm tắt Pose](pose_summary.json), [đối chiếu CVAT](verification.json).

Checker sau sửa: **OMS 0 ERROR/4 REVIEW**, **Pose 0 ERROR/0 REVIEW**; bốn skeleton IN_SCOPE. Native export đã đối chiếu với dữ liệu CVAT. Đây là kết quả cấu trúc, không xác nhận vị trí mốc so với gold.

Gói Payjack123_handoff.zip dùng XML sau phản hồi, kèm bản trước review và ghi chú này. Reviewer chọn các quyết định khi ghép vào XML nhóm, kiểm lại các mục mở và cập nhật review log. Phản hồi cá nhân này không thay đổi trạng thái Hold của nhóm.
