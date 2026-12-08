# Báo cáo cá nhân Day 22 OMS

- **Họ và tên**: Hoàng Hải Đăng
- **MSSV**: 2A202603189
- **Vai trò**: Người D — Gán độc lập lần hai OMS trên `w08`, `w11`, `w13`, `w15`, `w17` và Pose 17 trên `w08`, `w13`, `w20`, bàn giao cho Reviewer

## Phần việc phụ trách

- **Phạm vi ảnh**:
  - **OMS (5 ảnh)**: `w08` (`d22_wa08.jpg`), `w11` (`d22_wa11.jpg`), `w13` (`d22_wa13.jpg`), `w15` (`d22_wa15.jpg`), `w17` (`d22_wa17.jpg`).
  - **Pose 17 (3 ảnh)**: `w08` (`d22_wa08.jpg`), `w13` (`d22_wa13.jpg`), `w20` (`d22_wa20.jpg`).
- **Loại nhãn & nhóm việc**:
  - Gán độc lập lần hai từ ảnh gốc trên CVAT (không mở XML của người gán lần một cho đến khi export xong), sau đó bàn giao cho Reviewer (Người E) đối chiếu.
  - OMS: gán box `person` (`seat`, `age`, `belt`, `can_review`), `child_seat` (`seat`), `item` (`seat`) và cờ `occluded` theo seat map `zoe_rear_v1` (`S3`, `S4`, `S5`).
  - Pose 17: gán skeleton 17 điểm (`1`–`17` theo trái/phải của ảnh) kèm thuộc tính `seat` khớp với box `person` và trạng thái `visible` / `occluded` / `outside`.

## Đóng góp và kiểm chéo

- Hoàn thành bản gán độc lập lần hai (OMS 5 ảnh và Pose 17 3 ảnh) theo đúng guideline và bàn giao file XML export (`CVAT for images 1.1`) cho Reviewer (Người E) để đối chiếu với bản gán của Người B (`w08`, `w20`) và Người C (`w11`, `w13`, `w15`, `w17`).
- Phối hợp kiểm chéo với Reviewer khi đối chiếu các điểm khác biệt giữa hai lượt gán (vị trí `seat`, trạng thái `belt`, `age`/`can_review`, scope Pose 17).
- **Ca cụ thể đã giải quyết (`d22_wa15.jpg`)**: Khi đối chiếu bản gán độc lập của tôi (`work/dang_oms.xml`) với bản `before` của Người C trên `d22_wa15.jpg`, phát hiện hai bất đồng quan trọng: (1) box `child_seat` ở ghế `S5` của bản `before` (`[536.3, 179.4, 847.4, 633.0]`) kéo rộng lên cả phần tựa đầu xe cố định khiến IoU giữa hai lượt chỉ đạt `0,77`; (2) người lớn ở `S3` bản `before` để `belt=unknown`, trong khi ảnh gốc thấy rõ dây đỏ thả thẳng sau vai trên trụ C (`belt=not_fastened`). Sau khi kiểm tra ảnh gốc cùng Reviewer (Nguyễn Thiên Phúc), nhóm chốt thu gọn box `child_seat` S5 theo bản của tôi (`[553.8, 216.2, 815.6, 634.6]`) và cập nhật `belt=not_fastened` cho `S3` trong `exports/after/oms.xml`.

## Bằng chứng

- **Ảnh phụ trách**: `d22_wa08.jpg`, `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg`, `d22_wa20.jpg` (đối chiếu manifest tại `qc/pack_manifest.jsonl`).
- **Bằng chứng đối chiếu & review**:
  - Bản gán độc lập bàn giao nội bộ cho Reviewer: `work/dang_oms.xml` (5 ảnh, 14 box; IoU đối chiếu đạt `0,88–0,98` trên `wa08`, `wa11`, `wa13`, `wa17` và `0,77` trên `child_seat` `wa15` trước khi thu gọn) và `work/dang_pose.xml` (3 ảnh, 4 skeleton; khớp hoàn toàn `15 vis / 1 occ / 1 out` trên `wa13`, hỗ trợ đối chiếu `wa08` và `wa20`).
  - Mã annotation liên quan đã chốt ở bản cuối `exports/after/oms.xml`: `2e0451039b057f52-b1` (`wa08`), `a227a59d85cedf62-b2` (`wa13`), `74ee075b719f8332-b2` (`wa15`), `1de5b86e08166adf-b3` (`wa17`), `693a2f20979fcd5f-b3` (`wa20`).
  - Dòng ghi nhận trong `qc/review_log.csv`: các mục `d22_wa08.jpg`, `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg`, `d22_wa20.jpg` và mục *Before/after và ca khó* trong `report/team/group_report.md`.
