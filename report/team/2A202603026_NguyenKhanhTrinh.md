# Báo cáo cá nhân Day 22 OMS

- Họ tên: Nguyễn Khánh Trình
- MSSV: 2A202603026
- Vai trò: Người B

## Phần việc phụ trách

Tôi phụ trách Người B trong nhóm XeBayTestna, ca sáng (`class-a`).

- **OMS, gán từ ảnh trống** (`prelabel=none`) trên 5 ảnh `d22_wa06`–`d22_wa10` (`w06`–`w10`) trong task OMS.
  Loại nhãn: `person` (seat, age, belt, can_review), `child_seat` (seat, kể cả ghế trống), `item` (seat), cờ `occluded`.
- **Pose 17 điểm** trên 4 ảnh `d22_wa08`, `d22_wa09`, `d22_wa13`, `d22_wa20` trong task Pose.
  Mỗi người đủ scope có một skeleton 17 ID, thuộc tính `seat` trùng box `person` bên OMS.
- Ảnh có gán độc lập lần hai: `w08` (OMS và Pose), `w13`, `w20` (Pose), do Người D gán để Reviewer đối chiếu.

## Đóng góp và kiểm chéo

Đóng góp cụ thể:

- Gán OMS cho `d22_wa06`–`d22_wa10` theo seat map `zoe_rear_v1`: chỉ dùng S3 (trái ảnh), S4 (giữa), S5 (phải ảnh), xác định ghế theo vị trí hông.
- Gán `belt` theo bằng chứng nhìn thấy: `fastened` chỉ khi thấy dây chéo vai–hông, `not_fastened` khi không thấy dây ở vùng quan sát được, `unknown` khi thiếu căn cứ.
- Gán pose trên 4 ảnh, đánh ID theo ảnh (ID chẵn bên phải ảnh, ID lẻ bên trái ảnh), điểm ngoài ảnh hoặc không suy được đặt `outside`.
- Thống nhất seat của người trên `d22_wa13` (S3, trẻ trên ghế trẻ) và `d22_wa20` (S5, trẻ trên ghế trẻ) với box OMS do Người C sửa, trước khi gán pose.
- Không mở bản gán của Người D trên `w08` cho đến khi cả hai đã export.

Kiểm chéo cho thành viên khác:

- [Cần điền: phần đã kiểm cho thành viên khác, ví dụ ảnh/box đã soát lại]

Một ca đã giải quyết:

- [Cần điền: tên ảnh, vấn đề gặp phải, căn cứ quyết định và kết quả]

## Bằng chứng

- Ảnh OMS phụ trách: `d22_wa06`, `d22_wa07`, `d22_wa08`, `d22_wa09`, `d22_wa10` trong `exports/before/oms.xml` và `exports/after/oms.xml`.
- Ảnh Pose phụ trách: `d22_wa08`, `d22_wa09`, `d22_wa13`, `d22_wa20` trong `exports/before/pose.xml` và `exports/after/pose.xml`.
- Box liên kết với pose (từ `exports/before/oms.xml` hiện tại):
  - `d22_wa13`: `person` seat S3, `age=child`, `can_review=true`.
  - `d22_wa20`: `person` seat S5, `age=child`, `can_review=true`.
- Kết quả checker: `reports/before/issues.csv`, `reports/after/issues.csv` — [Cần điền: số lỗi/cảnh báo trên ảnh của tôi]
- Bất đồng với bản gán độc lập của Người D trên `w08`, `w13`, `w20`: xem `qc/review_log.csv` — [Cần điền: số dòng liên quan]
