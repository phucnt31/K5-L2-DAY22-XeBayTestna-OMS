# Báo cáo cá nhân Day 22 OMS

- **Họ tên:** Nguyễn Thiên Phúc
- **MSSV:** `2A202603339`
- **Vai trò:** Người E — Reviewer & Trưởng nhóm điều phối bài nộp

## Phần việc phụ trách

- Thiết lập môi trường làm việc (`.venv`, cài dependency, chạy `pytest`, `preflight`), cài đặt gói ảnh ca sáng `class-a-student` (`d22_wa01.jpg`–`d22_wa20.jpg`) và giữ nguyên `qc/pack_manifest.jsonl`.
- Thống nhất seat map `zoe_rear_v1` (`S3`, `S4`, `S5`) và quy ước calibration trên 4 ảnh `d22_c01`–`d22_c04` cùng cả nhóm.
- Gom và gộp bản gán lần đầu (OMS 20 ảnh từ Người A, B, C; Pose 8 ảnh từ Người A, B) thành `exports/before/oms.xml` và `exports/before/pose.xml`.
- Chạy checker (`normalize`, `check`, `compare`), đối chiếu bản `before` với bản gán độc lập của Người D (5 ảnh OMS `w08, w11, w13, w15, w17` và 3 ảnh Pose `w08, w13, w20`), rà soát trực tiếp 20/20 ảnh gốc trên CVAT và hoàn thiện `exports/after/oms.xml`, `exports/after/pose.xml`.
- Hoàn thiện phiếu QC 4 (`qc/qc_form.csv`), nhật ký review (`qc/review_log.csv`), báo cáo nhóm (`report/team/group_report.md`), chạy `strip-metadata`, `verify-submission` và bàn giao tag `day22-submission`.

## Đóng góp và kiểm chéo

- **Kiểm chéo toàn bộ 20 ảnh OMS và 8 ảnh Pose:**
  - Phát hiện và sửa lỗi gán nhầm thuộc tính `seat=S3` trên 3 skeleton người ngồi bên phải (`S5`) trong `pose.xml` ở `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa20.jpg` (khắc phục lỗi không khớp box OMS).
  - Kiểm tra ảnh gốc và bật `can_review=true` cho 3 box trẻ em báo `R_CHILD_REVIEW_FLAG` ở bản `before` (`d22_wa04.jpg`, `d22_wa05.jpg`, `d22_wa08.jpg`), đồng thời xác nhận 5 ca trẻ em khác (`d22_wa13`, `wa15`, `wa17`, `wa18`, `wa20`).
  - Đối chiếu bản độc lập của Người D (`work/dang_oms.xml`, `work/dang_pose.xml`): chốt thu gọn box `child_seat` S5 (từ `[536.3, 179.4, 847.4, 633.0]` sang `[553.8, 216.2, 815.6, 634.6]` để không ăn lên tựa đầu xe, tránh lỗi IoU < 0,85) và chốt `belt=not_fastened` cho người lớn S3 trên `d22_wa15.jpg`.
  - Xác minh hai ca khó về scope Pose: `d22_wa05.jpg` (trẻ sơ sinh trong nôi ngược tối, không có mốc đầu và < 6 điểm visible → không vẽ skeleton, giữ nguyên box OMS) và `d22_wa09.jpg` (`R_SCOPE` / `UNCERTAIN_SCOPE`: 4 visible, 2 occluded ở S5).
- **Một ca cụ thể đã giải quyết:**
  - **`d22_wa16.jpg`:** Trong `work_noisy.xml`, hộp ở S3 (`[155.0, 315.0, 386.0, 529.0]`) bị gán nhầm là `person` (`belt=fastened`). Ở bản `before`, hộp này bị xóa trắng do vùng S3 rất tối. Khi review và tăng sáng ảnh kiểm tra, tôi phát hiện đó là một túi xách màu đen đặt trên ghế S3 nên đã bổ sung lại box `item` (`seat=S3`) vào `exports/after/oms.xml` và ghi nhận đầy đủ trong `qc/review_log.csv`.

## Bằng chứng

- Bản trước và sau review: `exports/before/oms.xml`, `exports/before/pose.xml`, `exports/after/oms.xml`, `exports/after/pose.xml`.
- Kết quả checker:
  - `reports/noisy/issues.csv`: `n_images=10, n_boxes=19, n_error=3, n_review=1`.
  - `reports/before/issues.csv`: `n_images=20, n_boxes=40, n_poses=9, n_error=0, n_review=9` (gồm 3 `R_CHILD_REVIEW_FLAG`, 5 `R_PENDING`, 1 `R_SCOPE`).
  - `reports/after/issues.csv`: `n_images=20, n_boxes=41, n_poses=9, n_error=0, n_review=9` (0 `ERROR`, 0 `R_CHILD_REVIEW_FLAG`, 8 `R_PENDING` đã xác nhận trên ảnh và 1 `R_SCOPE` `bfbfd55b1e3ce714-p1` có giải trình).
- Hồ sơ QC và báo cáo: `qc/qc_form.csv`, `qc/review_log.csv`, `qc/pack_manifest.jsonl`, `report/team/group_report.md`.
