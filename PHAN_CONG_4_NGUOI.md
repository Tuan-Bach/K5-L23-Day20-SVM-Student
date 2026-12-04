
# Hướng Dẫn Chi Tiết Từng Bước Cho 4 Thành Viên — Nhóm `N04` (Phiên `D20-AI20k`)

> **Mỗi người làm phần của mình theo từng bước đánh số bên dưới**, xong bước nào tích `[x]` bước đó rồi push lên GitHub. Không cần đợi nhau!

---

## Quy ước chung trước khi bấm CVAT (đọc 1 phút)

- **5 lớp cả nhóm thống nhất gán** (bỏ qua xe, người, và các lớp khác):
  1. `lane` (polyline)
  2. `road_curb` (polyline)
  3. `traffic_light` (rectangle — nhớ đổi thuộc tính `color`: `red` / `yellow` / `green` / `off` / `unknown` đúng frame đèn đổi màu)
  4. `traffic_sign` (rectangle — chọn `group`: `prohibitory` / `mandatory` / `warning` / `information` / `supplementary` / `other`)
  5. `road_arrow` (polygon — điền `direction`)
- **Mẹo CVAT dễ nhìn**: Bấm `F2` → `Workspace` → bật **Always show object details**, tích `Label` và `Attributes`.
- **Cách xuất file XML đúng chuẩn (bắt buộc làm đúng 4 bước này)**:
  1. Trong Task CVAT, bấm **Actions → Export task dataset**.
  2. Chọn định dạng **CVAT for video 1.1** *(không chọn CVAT for images)*.
  3. Tắt **Save images** (nếu có) → tải file `.zip` về.
  4. Giải nén lấy `annotations.xml` và **đổi tên đúng mẫu** rồi bỏ vào thư mục tương ứng trong `submission/`.

---

## 1. `Tuan-Bach` (Annotator 1 — Gán nhãn & Pre-label)

Bạn phụ trách **4 clip**: `clip_086` (chung), `clip_004`, `clip_011`, `clip_023`.

- [x] **Bước 1 — Kéo code mới nhất về máy**:
  ```bash
  git pull origin main
  ```
- [x] **Bước 2 — Task 2: Review Pre-label trên `clip_023`** *(hoặc `clip_011`)*:
  1. Nhận XML pre-label mẫu từ Coach (hoặc model `YOLOE-26s-seg` trên CVAT), lưu bản **gốc** vào `submission/prelabel/N04_clip_023_model.xml`.
  2. Tạo Task video `clip_023` trên CVAT, nạp XML pre-label vào (`Actions → Upload annotations → CVAT for video 1.1`).
  3. Mở danh sách Track, kiểm tra **tối đa 10 track đầu** (giữ nguyên / sửa khung-thuộc tính / xóa track sai / vẽ thêm track bị sót).
  4. Xuất XML sau khi sửa (**CVAT for video 1.1**) → lưu thành `submission/prelabel/N04_clip_023_review.xml`.
  5. Chạy lệnh tạo báo cáo (sửa `--reviewed-ids` theo ID track trong file `_model.xml`):
     ```powershell
     py -m svmlab.prelabel_acceptance --prelabel submission/prelabel/N04_clip_023_model.xml --corrected submission/prelabel/N04_clip_023_review.xml --model "YOLOE-26s-seg" --reviewed-ids "0,1" --out submission/prelabel_report.md
     ```
  6. Mở `submission/prelabel_report.md`, viết thêm tối đa 3 ví dụ track bị sót (`missed`) kèm số frame.
- [x] **Bước 3 — Task 3: Gán độc lập Vòng 1 (`v0`) trên `clip_086`**:
  1. Tạo Task video riêng tên `N04_clip_086_tuanbach` với file `clip_086.mp4` (**Track mode**, gán đủ **50 frame**).
  2. **Không** xem bài của `hungvu208`. Gán xong xuất XML → lưu vào `submission/cvat_export/v0/N04_clip_086_tuanbach.xml`.
  3. **Push ngay lên GitHub** để `huudang-de` đo đồng thuận `v0`:
     ```bash
     git add submission/prelabel/ submission/prelabel_report.md submission/cvat_export/v0/N04_clip_086_tuanbach.xml
     git commit -m "Tuan-Bach: add prelabel and clip_086 v0"
     git push origin main
     ```
- [x] **Bước 4 — Gán 3 clip riêng (`clip_004`, `clip_011`, `clip_023`)**:
  1. Tạo 3 Task video trên CVAT, gán đủ **50 frame** cho từng clip.
  2. Xuất từng file vào `submission/cvat_export/v1/`:
     - `submission/cvat_export/v1/N04_clip_004_tuanbach.xml`
     - `submission/cvat_export/v1/N04_clip_011_tuanbach.xml`
     - `submission/cvat_export/v1/N04_clip_023_tuanbach.xml`
  3. Xong clip nào push clip đó lên GitHub ngay để `huudang-de` kiểm QC luôn.
- [ ] **Bước 5 — Task 6: Gán Vòng 2 (`v1`) trên `clip_086`**:
  1. Đọc `submission/guideline_v1.pdf` của `hungnv0903` (các quy tắc mới đã được duyệt).
  2. Sửa lại task `N04_clip_086_tuanbach` trên CVAT theo quy tắc mới, xuất lại XML → lưu vào `submission/cvat_export/v1/N04_clip_086_tuanbach.xml` rồi push lên GitHub.

---

## 2. `hungvu208` (Annotator 2 — Gán nhãn & Ca khó ban đầu)

Bạn phụ trách **4 clip**: `clip_086` (chung), `clip_152`, `clip_164`, `clip_421`.

- [x] **Bước 1 — Kéo code mới nhất về máy**:
  ```bash
  git pull origin main
  ```
- [ ] **Bước 2 — Task 1: Gán thử 3 frame tìm ca khó ban đầu**:
  1. Mở `clip_086.mp4` trên CVAT, xem thử frame 0, 25, 49.
  2. Tìm **3 chỗ khó quyết định** (ví dụ: vạch mờ, biển báo bị che khuất, đèn giao thông chói sáng) → nhắn hoặc ghi vào `submission/edge_cases.csv` (ghi rõ `clip_086`, số frame, mô tả ngắn) để `hungnv0903` tổng hợp.
- [x] **Bước 3 — Task 3: Gán độc lập Vòng 1 (`v0`) trên `clip_086`**:
  1. Tạo Task video riêng tên `N04_clip_086_hungvu` với file `clip_086.mp4` (**Track mode**, gán đủ **50 frame**).
  2. **Không** xem bài của `Tuan-Bach`. Gán xong xuất XML → lưu vào `submission/cvat_export/v0/N04_clip_086_hungvu.xml`.
  3. **Push ngay lên GitHub**:
     ```bash
     git add submission/cvat_export/v0/N04_clip_086_hungvu.xml
     git commit -m "hungvu208: add clip_086 v0"
     git push origin main
     ```
- [x] **Bước 4 — Gán 3 clip riêng (`clip_152`, `clip_164`, `clip_421`)**:
  1. Tạo 3 Task video trên CVAT, gán đủ **50 frame** cho từng clip.
  2. Xuất từng file vào `submission/cvat_export/v1/`:
     - `submission/cvat_export/v1/N04_clip_152_hungvu.xml`
     - `submission/cvat_export/v1/N04_clip_164_hungvu.xml`
     - `submission/cvat_export/v1/N04_clip_421_hungvu.xml`
  3. Xong clip nào push clip đó lên GitHub ngay.
- [ ] **Bước 5 — Task 6: Gán Vòng 2 (`v1`) trên `clip_086`**:
  1. Đọc `submission/guideline_v1.pdf`, sửa lại task `N04_clip_086_hungvu` trên CVAT.
  2. Xuất lại XML → lưu vào `submission/cvat_export/v1/N04_clip_086_hungvu.xml` rồi push lên GitHub.
- [ ] **Bước 6 — Cuối buổi**: Điền phần mẫu `submission/exit_ticket_retro.md` (3 câu tự chấm + 3 câu retro) hoặc form của lớp.

---

## 3. `hungnv0903` (Guideline Owner + CR + Slide)

Bạn **không cần gán video**, tập trung vào **tài liệu quy tắc, đề xuất (CR) và 5 slide**.

- [x] **Bước 1 — Kéo code & hoàn thiện hồ sơ nền**:
  1. Mở `TEAM.md`, điền dòng `Level học:` (`L2` hoặc `L3`).
  2. Mở `submission/clip_metadata.csv`, chép thông tin của **7 clip nhóm N04** (`clip_086`, `clip_004`, `clip_011`, `clip_023`, `clip_152`, `clip_164`, `clip_421`) từ file `clip_metadata.csv` ở thư mục gốc vào.
- [x] **Bước 2 — Task 1: Viết `guideline_v0.pdf` (tối đa 1 trang)**:
  1. Mở `submission/guideline_v0.md`, điền đủ:
     - Vì sao chọn 5 lớp (`lane`, `road_curb`, `traffic_light`, `traffic_sign`, `road_arrow`).
     - Viết **5 quy tắc** có mã `R-N04-1` … `R-N04-5` theo mẫu:
       `[R-N04-1] Khi <tình huống>, thì <lớp/thuộc tính> phải <cách gán>, đạt <tiêu chí đo được>.`
  2. Xuất file `submission/guideline_v0.md` thành **`submission/guideline_v0.pdf`** (giữ đúng 1 trang) và push lên GitHub.
- [x] **Bước 3 — Task 5: Tổng hợp ca khó & Gửi đề xuất CR**: *(đã lập `edge_cases.csv` 5 ca, `cr_form.csv` 3 CR `CR-N04-01..03` đang `chờ duyệt`, `guideline_v1.pdf`, `changelog.md` — nhớ gửi 3 CR này lên form Coach để lấy ít nhất 1 CR `đã duyệt`)*
  1. Điền đủ **≥ 5 ca khó** vào `submission/edge_cases.csv` (lấy 3 ca từ `hungvu208` + 2 ca từ báo cáo bất đồng `iaa_v0` của `huudang-de`), mỗi dòng phải có `clip`, `frame`, `Rule ID`.
  2. Gửi **≥ 3 đề xuất (CR)** lên form của Coach (mỗi CR ghi rõ mã CR, Rule ID, clip/frame, quy tắc cũ và đề xuất mới). **Tuyệt đối không sửa guideline miệng nếu chưa qua form (bị trừ 5 điểm).**
  3. Ghi trạng thái từng CR (`đã duyệt` / `chờ duyệt` / `từ chối`) vào **`submission/cr_ids.txt`** (mỗi dòng: `CR-01 - đã duyệt - Coach`) hoặc `submission/cr_form.csv`.
  4. Tạo **`submission/guideline_v1.pdf`** (chỉ áp dụng các CR đã duyệt; nếu chưa CR nào được duyệt thì giữ nội dung v0) và điền **`submission/changelog.md`** (mỗi dòng kèm CR ID; nếu chưa áp dụng CR nào ghi `Chưa áp dụng thay đổi`).
- [x] **Bước 4 — Task 7: Làm sẵn khung 5 slide (`submission/present.pdf`)**: *(đã có khung, cuối buổi điền thêm số liệu IAA/Gold/QC)*
  - Slide 1: 7 clip được phân + kết quả Pre-label (tỷ lệ accept/edit/delete).
  - Slide 2: Quy trình & phân vai 4 người.
  - Slide 3: Bảng số liệu đồng thuận `v0 → v1` (lấy từ `iaa_report.md`).
  - Slide 4: 2 edge case tiêu biểu + kết quả gửi/duyệt CR.
  - Slide 5: Quyết định cuối (`✓ Release` / `⏸ Hold` / `↻ Rework`) + 1 bài học rút ra.
  - Lưu thành **`submission/present.pdf`** và push lên GitHub.

---

## 4. `huudang-de` (Reviewer / QA + Script + Tổng hợp nộp bài)

Bạn phụ trách **kiểm tra lỗi, phân xử bản chuẩn `team-gold`, chạy script đo và nộp bài**.

- [x] **Bước 1 — Chuẩn bị Phiếu QC 2 trước (`submission/qc2_sheet.csv`)**: *(đã điền 54/60 nhãn cho 6 clip riêng, còn ≥ 6 nhãn `clip_086`)*
  - Tạo sẵn khung 60+ dòng chia cho 7 clip bắt buộc (mỗi clip ~9 dòng ở đầu/giữa/cuối clip) để lát chỉ cần điền `frame`, `track_id`, `qc_code`, `severity`, `Rule ID`.
- [x] **Bước 2 — Đo IAA Vòng 1 (`v0`) ngay khi `Tuan-Bach` & `hungvu208` push `clip_086` v0**:
  ```powershell
  git pull origin main
  py -m svmlab.check_tracks submission/cvat_export/v0/N04_clip_086_tuanbach.xml
  py -m svmlab.check_tracks submission/cvat_export/v0/N04_clip_086_hungvu.xml
  py -m svmlab.iaa_video submission/cvat_export/v0/N04_clip_086_tuanbach.xml submission/cvat_export/v0/N04_clip_086_hungvu.xml --out iaa_v0.md
  ```
  - Mở `iaa_v0.md`, chọn 3 chỗ bất đồng lớn nhất gửi `hungnv0903` làm CR.
- [x] **Bước 3 — Kiểm cuốn chiếu các clip riêng**: *(đã chạy `check_tracks` cả 6 clip riêng, còn mở CVAT xác nhận các dòng gợi ý QCV-21/23/24)*
  - Cứ `Tuan-Bach` hoặc `hungvu208` push xong clip riêng nào vào `submission/cvat_export/v1/`, chạy ngay `py -m svmlab.check_tracks <file.xml>` để bắt lỗi `QCV-21..24` và điền vào `submission/qc2_sheet.csv` (tổng ≥ 60 nhãn hợp lệ trên cả 7 clip).
- [x] **Bước 4 — Task 6: Tạo `team-gold` cho `clip_086`**: *(đã xuất `N04_clip_086_team-gold.xml` và điền đủ 63/60 nhãn trong `qc2_sheet.csv`)*
  1. Khi có 2 file `v1` (`N04_clip_086_tuanbach.xml` và `N04_clip_086_hungvu.xml`), tạo **Task mới** trên CVAT với `clip_086.mp4`.
  2. Bấm `Actions → Upload annotations → CVAT for video 1.1`, nạp 1 file `v1` làm nền.
  3. Đối chiếu 2 bản theo `guideline_v1`, sửa các chỗ lệch thành bản chuẩn rồi xuất ra **`submission/cvat_export/v1/N04_clip_086_team-gold.xml`**.
- [ ] **Bước 5 — Hợp nhất & Nộp bài (15 phút cuối)**:
  ```powershell
  py -m svmlab.cvat_video scrub submission
  py -m svmlab.iaa_video submission/cvat_export/v0/N04_clip_086_tuanbach.xml submission/cvat_export/v0/N04_clip_086_hungvu.xml --v1 submission/cvat_export/v1/N04_clip_086_tuanbach.xml submission/cvat_export/v1/N04_clip_086_hungvu.xml --out submission/iaa_report.md
  py -m svmlab.gold_compare --gold submission/cvat_export/v1/N04_clip_086_team-gold.xml submission/cvat_export/v1/N04_clip_086_tuanbach.xml submission/cvat_export/v1/N04_clip_086_hungvu.xml --qc submission/qc2_sheet.csv --qc-exports submission/cvat_export/v1 --team N04 --session-report submission/session.md --out submission/gold_report.md
  ```
  - Điền mục **Phân tích bất đồng** trong `submission/iaa_report.md`.
  - Điền `submission/decision.md` (dòng `Quyết định:` ghi đúng `✓ Release`, `⏸ Hold` hoặc `↻ Rework` khớp `gold_report.md` kèm số liệu).
  - Chạy kiểm tra gói nộp:
    ```powershell
    py -m svmlab.session verify --team N04 --code D20-AI20k --pool data/pool.txt --submission submission
    ```
  - Xanh hết → `git add -- TEAM.md submission/` → `git commit -m "Nop bai Day 20 - N04"` → `git push origin main` → Cả 4 người nộp **cùng link repo fork Public** lên LMS.
