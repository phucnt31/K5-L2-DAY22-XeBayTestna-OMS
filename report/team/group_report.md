# Báo cáo nhóm Day 22 OMS — Nhóm XeBayTestna

## Seat map và bộ dữ liệu

- **Lớp và ca học:** K5 — Level L2, ca sáng (`class-a`).
- **Mã gói đề:** `class-a-student`, gồm **20 ảnh bài làm** `d22_wa01.jpg`–`d22_wa20.jpg` (kích thước `960×640`, kiểm toàn vẹn SHA-256 và lưu manifest tại [`qc/pack_manifest.jsonl`](../../qc/pack_manifest.jsonl)):
  - **10 ảnh trống (`prelabel=none`):** `d22_wa01.jpg`–`d22_wa10.jpg` (trong đó `w01, w03, w04, w05, w08, w09` có yêu cầu Pose 17).
  - **10 ảnh sửa từ prelabel nhiễu (`data/prelabels/work_noisy.xml`):** `d22_wa11.jpg`–`d22_wa20.jpg` (trong đó `w13, w20` có yêu cầu Pose 17).
  - **8 ảnh Pose 17 (`pose_required=true`):** `d22_wa01`, `d22_wa03`, `d22_wa04`, `d22_wa05`, `d22_wa08`, `d22_wa09`, `d22_wa13`, `d22_wa20`.
  - **4 ảnh calibration (không nộp):** `d22_c01.jpg`–`d22_c04.jpg` được cả nhóm thống nhất quy ước trước khi gán.
- **Seat map áp dụng:** [`config/seat_maps/zoe_rear.json`](../../config/seat_maps/zoe_rear.json) (`zoe_rear_v1`, camera `sviro_zoe_rear` nhìn hàng ghế sau Renault Zoe):
  - `S1` (ghế lái), `S2` (ghế phụ): `not_present` — không nhìn thấy, tuyệt đối không gán.
  - `S3` (trái ảnh), `S4` (giữa băng sau), `S5` (phải ảnh): `observable` — mã ghế xác định theo vị trí hông.
- **Nguồn dữ liệu & giấy phép:** Bộ ảnh tổng hợp cabin **SVIRO / DFKI** phát hành theo giấy phép **CC BY-NC-SA 4.0** (chi tiết tại [`data/licenses/SVIRO.md`](../../data/licenses/SVIRO.md) và [`docs/DATA_USAGE.md`](../../docs/DATA_USAGE.md)). Toàn bộ ảnh JPEG gói lớp, `work_noisy.xml` và các file tạm cục bộ được giữ ngoài fork public.

## Before/after và ca khó

### 1. Tổng hợp kết quả checker trước và sau review

| Phiên bản | Ảnh | Boxes | Poses | `ERROR` | `REVIEW` | Ghi chú |
|---|---:|---:|---:|---:|---:|---|
| `work_noisy.xml` (prelabel `w11`–`w20`) | 10 | 19 | 0 | 3 | 1 | `E_SEAT_LAYOUT` (`wa11` S1), `E_SCHEMA` thiếu `belt` (`wa12`, `wa19`), `R_DUP_SEAT` (`wa14`) |
| `exports/before/` (lần gán đầu) | 20 | 40 | 9 | 0 | 9 | 3 `R_CHILD_REVIEW_FLAG` (`wa04`, `wa05`, `wa08`), 5 `R_PENDING`, 1 `R_SCOPE` (`wa09`), 3 skeleton sai `seat=S3` thay vì `S5` |
| `exports/after/` (bản chốt cuối) | 20 | 41 | 9 | 0 | 9 | 0 `ERROR`, 0 `R_CHILD_REVIEW_FLAG`, 8 `R_PENDING` đã xác nhận ảnh gốc, 1 `R_SCOPE` (`wa09`) có bằng chứng; bổ sung 1 `item` bị sót ở `wa16` |

### 2. Bất đồng khi đối chiếu bản độc lập của Người D và cách Reviewer xử lý

Người D (Hoàng Hải Đăng) gán độc lập từ ảnh gốc trên **5 ảnh OMS (`w08, w11, w13, w15, w17`)** và **3 ảnh Pose (`w08, w13, w20`)** trước khi đối chiếu với bản `before`:

- **Độ nhất quán box OMS:** Phần lớn cặp box khớp cao (IoU `0,88–0,98` trên `wa08`, `wa11`, `wa13`, `wa17` và box `person` trên `wa15`).
- **`d22_wa15.jpg` (bất đồng viền box & dây an toàn):**
  - Box `child_seat` S5 bản `before` (`[536.3, 179.4, 847.4, 633.0]`) kéo rộng lên cả phần tựa đầu cố định của xe (IoU với Người D chỉ đạt `0,77`). Reviewer mở ảnh đối chiếu với cùng mẫu ghế xanh ở `wa16`/`wa18`/`wa20`, quyết định thu gọn theo bản Người D (`[553.8, 216.2, 815.6, 634.6]`).
  - Người lớn S3 bản `before` gán `belt=unknown`, Người D gán `belt=not_fastened`. Mở ảnh thấy dây an toàn màu đỏ thả thẳng đứng sau vai trái trên trụ C → chốt `belt=not_fastened`.
- **`d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa20.jpg` (lỗi thuộc tính `seat` trên Pose):**
  - Cả bản `before` và bản độc lập của Người D để mặc định `seat=S3` cho skeleton người ngồi phía bên phải ảnh (`x ≈ 670–716`). Reviewer đã đổi đúng về `seat=S5` khớp với box `person` trong `exports/after/oms.xml`.
- **`d22_wa08.jpg` & `d22_wa20.jpg` (trạng thái khớp Pose):** Trên `wa08`, trẻ S3 cúi đầu tạo khác biệt giữa `occluded` và `visible` (`11 vis / 6 occ` bản trước vs `16 vis / 1 out` bản Người D); trên `wa13` hai lượt khớp hoàn toàn (`15 vis / 1 occ / 1 out`); trên `wa20` chỉ lệch 1 điểm `occluded`. Tất cả skeleton đã được kiểm tra đúng quy ước ID 1–17 theo trái/phải của ảnh (không có cặp chẵn/lẻ bị đảo).
- **`d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa17.jpg` (cờ `occluded`):** Lệch giữa `occluded=1` (Người C) và `0` (Người D). Reviewer kiểm ảnh và giữ `occluded=1` tại các đối tượng chạm biên ảnh (`wa11` S3) hoặc bị trẻ che một phần (`wa13`/`wa17` `child_seat`).
- **Ca khó phát hiện thêm khi Reviewer soi toàn bộ 20 ảnh:**
  - **`d22_wa16.jpg`:** Prelabel gán nhầm túi xách màu đen ở S3 thành `person`, bản `before` đã xóa trắng do bóng tối che khuất. Khi tăng sáng kiểm tra, Reviewer phát hiện rõ túi xách đặt trên ghế S3 và bổ sung lại box `item` (`[155.0, 315.0, 386.0, 529.0]`, `seat=S3`) vào `exports/after/oms.xml`.
  - **`d22_wa04.jpg`, `d22_wa05.jpg`, `d22_wa08.jpg`:** Đã xác nhận cả 3 đều là trẻ ngồi trên ghế trẻ em và bật `can_review=true` (xóa sạch 3 cảnh báo `R_CHILD_REVIEW_FLAG` từ bản `before`: `7fceb871ac636a18-b2`, `ccd364e53932983f-b2`, `2e0451039b057f52-b1`).
  - **`d22_wa14.jpg`:** Xác nhận chỉ có 1 người lớn ở S3, xóa box trùng `R_DUP_SEAT` (`16596c5ce08d9d01-b1|-b2`) từ prelabel.

### 3. Các ca Pose không đủ scope / `UNCERTAIN_SCOPE` (kèm bằng chứng)

- **`d22_wa05.jpg` (S3, trẻ sơ sinh trong nôi ngược — không vẽ skeleton):** Khi tăng sáng ảnh chỉ thấy bàn chân và cẳng chân trẻ trong bóng tối; toàn bộ các mốc đầu (ID `1`–`5`) bị che khuất hoàn toàn và số điểm nhìn thấy dưới 6. Theo guideline, không đủ điều kiện scope Pose nên không vẽ skeleton nhưng vẫn giữ nguyên box OMS (`ccd364e53932983f-b2`, `age=child`, `can_review=true`).
- **`d22_wa09.jpg` (S5, người lớn cúi sát mép phải — `R_SCOPE` / `UNCERTAIN_SCOPE`, mã `bfbfd55b1e3ce714-p1`):** Người ngồi ở S5 cúi rạp về sát biên phải ảnh, chỉ quan sát được 1 mốc đầu (tai) cùng `4` điểm `visible` và `2` điểm `occluded` (`11` điểm `outside`). Giữ nguyên box OMS và ghi nhận lý do trong `qc/review_log.csv`.
- **`d22_wa03.jpg` (S3, người lớn cúi sâu):** Bản `before` có `5` điểm `visible`; sau khi Reviewer rà lại ảnh gốc đã cập nhật đủ `6` điểm `visible` trên các mốc quan sát được ở bản `after`.

## QC và quyết định bàn giao

- **Phiếu QC 4:** [`qc/qc_form.csv`](../../qc/qc_form.csv) — trả lời đủ 8/8 mục là `yes` kèm bằng chứng tên ảnh, mã box/skeleton và tên người kiểm.
- **Nhật ký review:** [`qc/review_log.csv`](../../qc/review_log.csv) — ghi nhận 18 dòng xử lý đầy đủ toàn bộ lỗi prelabel, cảnh báo checker, bất đồng gán độc lập và ca khó.
- **Quyết định đề xuất của nhóm:** **Release**
  - **Căn cứ:**
    1. Bản cuối `exports/after/oms.xml` (20 ảnh, 41 box) và `exports/after/pose.xml` (8 ảnh, 9 skeleton) đạt **0 `ERROR`** trên checker và qua kiểm tra cấu trúc `verify-submission`.
    2. Toàn bộ **8/8 ca trẻ em** (`wa04`, `wa05`, `wa08`, `wa13`, `wa15`, `wa17`, `wa18`, `wa20`) đã được đối chiếu ảnh gốc, không bỏ sót trẻ, không nhầm sang người lớn và đều bật `can_review=true` (0 `R_CHILD_REVIEW_FLAG`).
    3. Đối chiếu độc lập với Người D trên 5 ảnh OMS và 3 ảnh Pose cho độ đồng thuận cao; các bất đồng (`wa15` viền `child_seat` & `belt`, `wa08`/`wa09`/`wa20` `seat` của Pose) và lỗi sót `item` (`wa16`) đều đã được sửa trước khi xuất bản cuối.
    4. Hai ca Pose đặc biệt (`wa05` thiếu scope, `wa09` `UNCERTAIN_SCOPE`) đều có bằng chứng rõ ràng từ ảnh gốc.

## Phân công và lệnh chạy lại

- **Danh sách thành viên & phân công:** Xem [`TEAM.md`](../../TEAM.md) và 5 báo cáo cá nhân trong `report/team/`:
  - Trần Ngọc Quân (`2A202603250`): [`2A202603250_TranNgocQuan.md`](2A202603250_TranNgocQuan.md)
  - Nguyễn Khánh Trình (`2A202603026`): [`2A202603026_NguyenKhanhTrinh.md`](2A202603026_NguyenKhanhTrinh.md)
  - Trịnh Vinh Khánh (`2A202603220`): [`2A202603220_TrinhVinhKhanh.md`](2A202603220_TrinhVinhKhanh.md)
  - Hoàng Hải Đăng (`2A202603189`): [`2A202603189_HoangHaiDang.md`](2A202603189_HoangHaiDang.md)
  - Nguyễn Thiên Phúc (`2A202603339`): [`2A202603339_NguyenThienPhuc.md`](2A202603339_NguyenThienPhuc.md)

- **Lệnh chạy lại kiểm tra (từ thư mục gốc repo trong `.venv`):**

```powershell
# 1. Cài đặt và kiểm tra môi trường
python -m pytest -q
python -m oms_lab preflight --config config/lab.yaml
python -m oms_lab install-pack --pack "../class-a-student"

# 2. Chuẩn hóa và kiểm tra prelabel nhiễu (tham chiếu)
python -m oms_lab normalize --input data/prelabels/work_noisy.xml --manifest work/images.jsonl --out work/noisy
python -m oms_lab check --input work/noisy --out reports/noisy --config config/lab.yaml

# 3. Chuẩn hóa, kiểm tra và so sánh before / after
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare

# 4. Xóa metadata CVAT và kiểm tra toàn bộ bài nộp
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
