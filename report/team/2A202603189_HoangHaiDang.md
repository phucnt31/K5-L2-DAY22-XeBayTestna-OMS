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
- **Ca cụ thể đã giải quyết**: `[CẦN BỔ SUNG SAU KHI REVIEW — ghi tên ảnh, bất đồng giữa bản gán của Người D và Người B/C, và cách đã thống nhất với Reviewer]`

## Bằng chứng

- **Ảnh phụ trách**: `d22_wa08.jpg`, `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg`, `d22_wa20.jpg` (đối chiếu manifest tại `qc/pack_manifest.jsonl`).
- **Bằng chứng đối chiếu & review** *(bổ sung sau khi export và review xong)*:
  - `[CẦN BỔ SUNG: tên file XML gán độc lập / mã annotation liên quan ở exports/before/ và exports/after/]`
  - `[CẦN BỔ SUNG: dòng log tương ứng trong qc/review_log.csv và mục Before/after trong report/team/group_report.md]`
