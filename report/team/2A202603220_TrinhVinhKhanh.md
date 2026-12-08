# Báo cáo cá nhân Day 22 OMS

## Phần việc phụ trách

Tôi phụ trách Người C: sửa nhãn OMS (box người, thuộc tính ghế, tuổi, dây an toàn) trên 10 ảnh `d22_wa11`–`d22_wa20` (`w11`–`w20`) của ca sáng. 


Nhiệm vụ bắt đầu từ nhãn khởi tạo `data/prelabels/work_noisy.xml` và kết quả là bản export `exports/before/oms.xml`.

Loại nhãn đã làm: `person` (seat, age, belt, can_review), `child_seat` (seat), và kiểm tra cờ occluded theo guideline.

## Đóng góp và kiểm chéo

Đóng góp cụ thể:

- Chạy checker trên nhãn khởi tạo, xác định 3 lỗi ERROR (`E_SEAT_LAYOUT` ở `d22_wa11`, `E_SCHEMA` thiếu `belt` ở `d22_wa12` và `d22_wa19`) và 1 cảnh báo REVIEW `R_DUP_SEAT` ở `d22_wa14`.
- Sửa các lỗi trên trong CVAT, export và kiểm lại. Kết quả sau sửa: `n_error: 0`, `n_review: 5`, không còn `R_DUP_SEAT`.
- Xử lý 5 ca trẻ em (`d22_wa13`, `wa15`, `wa17`, `wa18`, `wa20`): xác nhận có căn cứ, bật `can_review`, ghi vào `qc/review_log.csv`.
- Đối chiếu lại `d22_wa14` để xác nhận hai box cùng ghế S3 là một người bị vẽ hai lần. Đã kiểm tra và xóa 1 box bị trùng

Một ca đã giải quyết:

- `d22_wa14`: hai box `16596c5ce08d9d01-b1` và `-b2` có tọa độ gần như trùng nhau (chênh dưới 5 px), cùng ghế S3, cùng `belt: unknown`. Sau khi mở ảnh, chỉ có một người, đã xóa một box. Checker không còn báo `R_DUP_SEAT`.

## Bằng chứng

- Tên ảnh và log: `reports/noisy/issues.csv` (lần kiểm nhãn khởi tạo) và `reports/before/issues.csv` (sau sửa).
- Kết quả kiểm nhãn khởi tạo: `n_images: 10, n_boxes: 19, n_error: 3, n_review: 1`.
- Kết quả sau sửa lần đầu: `n_images: 10, n_boxes: 23, n_error: 0, n_review: 5` (5 cảnh báo `R_PENDING` trên `d22_wa13`, `wa15`, `wa17`, `wa18`, `wa20`).
- Box ID đã xử lý: `865da63d190cf090-b1` (wa11), `aa8c7f45444d6f79-b2` (wa12), `d040befb22eec86a-b2` (wa19), `16596c5ce08d9d01-b1/-b2` (wa14), và các box trẻ: `a227a59d85cedf62-b3` (wa13), `74ee075b719f8332-b1` (wa15), `1de5b86e08166adf-b3` (wa17), `a9386ad6dd959ee4-b3` (wa18), `693a2f20979fcd5f-b1` (wa20).
- File ghi nhận quyết định: `qc/review_log.csv`.
- Các file export: `exports/before/oms.xml`.