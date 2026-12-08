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

- Đối chiếu thuộc tính `seat` của các box `person` trên `d22_wa13.jpg` (`S3`, trẻ em) và `d22_wa20.jpg` (`S5`, trẻ em) do Người C (Trịnh Vinh Khánh) sửa trước khi đồng bộ sang task Pose; phối hợp với Reviewer (Nguyễn Thiên Phúc) và Người D (Hoàng Hải Đăng) rà soát các bất đồng Pose trên `d22_wa08.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg`.

Một ca đã giải quyết:

- **`d22_wa08.jpg` và `d22_wa09.jpg`:** Ở bản `before`, box trẻ em S3 trên `d22_wa08.jpg` (`2e0451039b057f52-b2`) bị báo `R_CHILD_REVIEW_FLAG`, các skeleton ngồi bên phải (`d22_wa08`, `d22_wa09`, `d22_wa20`) bị để mặc định `seat=S3` thay vì `S5`, và người lớn cúi sát mép phải trên `d22_wa09.jpg` (`bfbfd55b1e3ce714-p1`) bị báo `R_SCOPE` (`4 visible, 2 occluded`). Sau khi đối chiếu ảnh gốc và bản độc lập của Người D cùng Reviewer, nhóm đã bật `can_review=true` cho trẻ `wa08` (`2e0451039b057f52-b1`), sửa đúng `seat=S5` cho cả 3 skeleton, và xác nhận `d22_wa09.jpg` thuộc `UNCERTAIN_SCOPE` kèm bằng chứng trong `qc/review_log.csv`.

## Bằng chứng

- Ảnh OMS phụ trách: `d22_wa06`, `d22_wa07`, `d22_wa08`, `d22_wa09`, `d22_wa10` trong `exports/before/oms.xml` và `exports/after/oms.xml`.
- Ảnh Pose phụ trách: `d22_wa08`, `d22_wa09`, `d22_wa13`, `d22_wa20` trong `exports/before/pose.xml` và `exports/after/pose.xml`.
- Box liên kết với pose (trong `exports/after/oms.xml`):
  - `d22_wa08`: `person` seat `S3` (`2e0451039b057f52-b1`, `age=child`, `can_review=true`) và `person` seat `S5` (`age=adult`).
  - `d22_wa09`: `person` seat `S5` (`age=adult`, pose `bfbfd55b1e3ce714-p1` thuộc `UNCERTAIN_SCOPE`).
  - `d22_wa13`: `person` seat `S3` (`a227a59d85cedf62-b2`, `age=child`, `can_review=true`).
  - `d22_wa20`: `person` seat `S5` (`693a2f20979fcd5f-b3`, `age=child`, `can_review=true`).
- Kết quả checker trên phần ảnh phụ trách:
  - `reports/before/issues.csv`: `0 ERROR`, `2 REVIEW` (`R_CHILD_REVIEW_FLAG` `2e0451039b057f52-b2` trên `d22_wa08.jpg` và `R_SCOPE` `bfbfd55b1e3ce714-p1` trên `d22_wa09.jpg`).
  - `reports/after/issues.csv`: `0 ERROR`, `0 R_CHILD_REVIEW_FLAG`; còn `R_PENDING` đã xác nhận trên `d22_wa08.jpg` (`2e0451039b057f52-b1`) và `R_SCOPE` có giải trình trên `d22_wa09.jpg` (`bfbfd55b1e3ce714-p1`).
- Bất đồng với bản gán độc lập của Người D trên `w08`, `w13`, `w20`: xem `qc/review_log.csv` (các dòng `d22_wa08.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg` — tổng 4 dòng liên quan) và mục Before/after trong `report/team/group_report.md`.
