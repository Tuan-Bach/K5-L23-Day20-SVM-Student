# Checklist Thực Hành & Nộp Bài Day 20 — Xưởng Nhãn Video Road/SVM

> Tổng hợp từ [README.md](README.md), [lab/AGENTS.md](lab/AGENTS.md), [SUBMISSION.md](SUBMISSION.md), [Rubric.md](Rubric.md), [data/README.md](data/README.md) và [AGENTS.md](AGENTS.md).
> Thời lượng: 240 phút (14:00–18:00) · Thang điểm: 100 · Hạn nộp: **23:59 giờ Việt Nam (ICT) cùng ngày lab**.

---

## 1. Chuẩn bị trước buổi & Bước 0 (Setup)

- [ ] **Chọn hình thức & nhận mã**: Đăng ký làm **nhóm (4–5 người)** (ví dụ mã `N03`) hoặc **cá nhân (`--solo`)** (ví dụ mã `C017`, ghép nhóm đối chiếu 2–3 bạn trên overlap clip).
- [ ] **Cài môi trường**: Đảm bảo đã cài Git và Python 3.10+.
- [ ] **Fork & Clone repo (Public)**:
  - Nhóm: Fork repo về tài khoản nhóm trưởng, đặt tên `K5-<Level>-DAY20-TenNhom-SVM` (Public).
  - Cá nhân: Fork đặt tên `K5-<Level>-DAY20-<MaCaNhan>-SVM` (Public).
  - Clone về máy và kiểm tra `git remote -v` trỏ đúng tới fork của mình.
- [ ] **Chạy kiểm tra máy**:
  - Windows (PowerShell): `py check_setup.py` và `py scripts\selftest.py`
  - macOS/Linux: `python3 check_setup.py` và `python3 scripts/selftest.py`
  - Đảm bảo thấy `Selftest xanh`.
- [ ] **Chuẩn bị dữ liệu Coach cấp**:
  - Chép các clip đã tải vào `data/clips/` (giữ nguyên tên file).
  - Đặt danh sách clip Coach phát tại `data/pool.txt`.
  - **Không** commit clip video, ảnh chứa mặt/biển số rõ, `.env` hay thông tin cá nhân lên GitHub.
- [ ] **Thiết lập CVAT**:
  - Vào **Project → Labels → Raw**, dán nội dung từ `cvat/labels.json`.
  - Bật hiển thị chữ cho nhãn/thuộc tính: `Settings (F2) → Workspace → Always show object details` (tích `Label` và `Attributes`).

---

## 2. Đầu buổi: Phân clip theo Session Code

- [ ] **Chờ Coach đọc mã phiên** (không tự đoán, không tạo task CVAT trước giờ bắt đầu vì hệ thống kiểm tra thời gian tạo task).
- [ ] **Chạy lệnh phân clip** (thêm `--solo` nếu làm cá nhân, thay `N03` bằng mã của bạn):
  - PowerShell:
    ```powershell
    $sessionCode = Read-Host 'Mã phiên'
    py -m svmlab.session assign --team N03 --code $sessionCode --pool data/pool.txt --clips-dir data/clips --out submission/session.md
    ```
  - macOS/Linux:
    ```bash
    python3 -m svmlab.session assign --team N03 --code "$session_code" --pool data/pool.txt --clips-dir data/clips --out submission/session.md
    ```
- [ ] Kiểm tra `submission/session.md` đã ghi nhận: **1 overlap clip** + **6 clip riêng** (cá nhân: **3 clip riêng đầu bắt buộc**) + **2 clip stretch** (tùy chọn). Giữ nguyên file này.
- [ ] Điền [TEAM.md](TEAM.md): Level học, hình thức, mã nhóm/cá nhân, tài khoản GitHub, vai vòng 1 → vòng 2 và phần việc từng thành viên (cá nhân ghi thêm thông tin nhóm đối chiếu).
- [ ] Tạo `submission/clip_metadata.csv` từ `templates/clip_metadata.csv` (ghi nguồn, giấy phép, cách làm mờ/bỏ âm thanh theo thông tin Coach cấp).

---

## 3. Thực hiện theo 7 Task

### Task 1 · Guideline v0 (20′) — *12 điểm (cùng v1)*
- [ ] Chọn **4–5 lớp phần tử đường** (trong 9 lớp Road v2.0, **không** gán xe hoặc người) và giải thích lý do chọn; dùng thống nhất cho cả vòng 1 và vòng 2.
- [ ] Viết **5 quy tắc** có `Rule ID` theo khuôn:
  `[R-<NHÓM>-<số>] Khi <kịch bản>, thì <lớp | thuộc tính | hình học> phải <hành vi>, đạt <tiêu chí đo được>.`
- [ ] Gán thử 3 frame, ghi log ca khó ban đầu (`edge-case log ≥ 3 dòng`).
- [ ] Soạn `guideline_v0` theo `templates/guideline_v0.md` (**tối đa 1 trang**) và xuất thành `submission/guideline_v0.pdf`.

### Task 2 · Pre-label (20′)
- [ ] Chọn **1 clip riêng** được phân có nguồn pre-label từ Coach (lấy XML pre-label gốc hoặc chạy model Coach chỉ định). Đặt tên task CVAT đúng mã clip (ví dụ `clip_07`) và giữ nguyên tên file video.
- [ ] Lưu bản XML pre-label gốc vào `submission/prelabel/`.
- [ ] Mở danh sách track trong CVAT, review **tối đa 10 track đầu** theo thứ tự ID: giữ nguyên (`accept`), sửa (`edit`), xóa (`delete`), hoặc thêm đối tượng bỏ sót (`missed`) trong phần đã xem.
- [ ] Xuất XML đã sửa (**CVAT for video 1.1**, tắt **Save images**) và lưu vào `submission/prelabel/`.
- [ ] Chạy script tạo báo cáo (lấy `--reviewed-ids` từ **XML pre-label gốc**, bỏ cờ này nếu đã review toàn bộ):
  ```powershell
  py -m svmlab.prelabel_acceptance --prelabel submission/prelabel/N03_clip_07_model.xml --corrected submission/prelabel/N03_clip_07_review.xml --model "Nguồn Coach cấp" --reviewed-ids "0,1,2" --out submission/prelabel_report.md
  ```
- [ ] Bổ sung giải thích cho tối đa **3 ví dụ missed** (kèm clip/frame) trong `submission/prelabel_report.md`.

### Task 3 · Round 1 — Gán độc lập (35′)
- [ ] Tạo task video riêng cho từng annotator (2–3 người) trên **overlap clip**, dùng **Track mode**, gán đủ **50 frame** (10s, 5fps).
- [ ] Gán độc lập trên overlap clip trước khi trao đổi; tiếp tục gán các clip riêng được phân.
- [ ] Chú ý giữ ổn định Track ID và đổi màu `traffic_light` đúng frame (không để flicker giả).
- [ ] Xuất overlap clip vòng 1 theo định dạng **CVAT for video 1.1** (tắt **Save images**), giải nén `annotations.xml` và đổi tên thành `team_clip_annotator.xml` (ví dụ `N03_clip_07_an.xml`) vào `submission/cvat_export/v0/`.
- [ ] Chạy `svmlab.check_tracks` để rà soát lỗi ID switch, flicker, nhảy hình học (> 10 px), vòng đời track (`QCV-21`…`QCV-24`) và xóa nếu lỡ có nhãn xe/người.

### Task 4 · Đo đồng thuận IAA v0 (20′) — *13 điểm (cùng v1)*
- [ ] Chạy `svmlab.iaa_video` trên các file XML v0 của overlap clip:
  ```powershell
  py -m svmlab.iaa_video submission/cvat_export/v0/N03_clip_07_an.xml submission/cvat_export/v0/N03_clip_07_binh.xml --out iaa_v0.md
  ```
- [ ] Kiểm tra đủ các chỉ số: F1 theo lớp, độ lệch polyline, Cohen's kappa, Krippendorff α (CI 95%), ID switch, flicker.
- [ ] Mở CVAT cùng frame trên 2 bản gán để tìm và ghi nhận **tối đa 3 ca bất đồng** (hoặc số ca thực tế nếu ít hơn 3) kèm clip, frame, nhãn mỗi người gán.

### Task 5 · Triage, Đề xuất (CR) & Guideline v1 (20′) — *15 điểm*
- [ ] Phân loại bất đồng theo 3 nhóm: **(A)** 1 người sai · **(B)** quy tắc mơ hồ · **(C)** khung hình quá khó. Chỉ B và C mới dẫn đến sửa guideline.
- [ ] Lập `submission/edge_cases.csv` (từ `templates/edge_cases.csv`):
  - Nhóm: **ít nhất 5 ca** có clip, frame, `Rule ID` và bằng chứng.
  - Cá nhân (`--solo`): **ít nhất 3 ca**.
- [ ] Gửi đề xuất thay đổi quy tắc (**CR**) qua form/kênh Coach công bố (**tuyệt đối không sửa guideline miệng — bị trừ 5 điểm**):
  - Nhóm: **ít nhất 3 CR** (cần **≥ 1 CR được duyệt**).
  - Cá nhân: **ít nhất 2 CR** (cần **≥ 1 CR được duyệt**).
- [ ] Theo dõi phản hồi của Coach và lưu `submission/cr_ids.txt` (mỗi dòng: `CR ID - trạng thái - người duyệt/nơi xem`) hoặc `submission/cr_form.csv`.
- [ ] Cập nhật `submission/guideline_v1.pdf` (chỉ áp dụng CR **đã duyệt**; nếu chưa có CR nào được duyệt thì giữ nội dung v0).
- [ ] Điền `submission/changelog.md` (từ `templates/changelog.md`), mỗi thay đổi phải có `CR ID` (nếu chưa áp dụng CR nào, ghi `Chưa áp dụng thay đổi`).

### Task 6 · Round 2, Tạo Team-Gold, QA & Quyết định (25′) — *40 điểm (QA 15 + Nhãn 25)*
- [ ] **Xuất v1 độc lập**: Giữ đúng annotator và bí danh như v0 trên overlap clip, sửa theo guideline v1 rồi xuất từng bản độc lập vào `submission/cvat_export/v1/` (đủ 50 frame).
- [ ] **Xuất các clip riêng bắt buộc**: Lưu 1 XML cuối cho mỗi clip riêng vào `submission/cvat_export/v1/` (đủ 50 frame).
- [ ] **Tạo `team-gold` trên overlap clip**:
  - Đổi vai Reviewer/QA, tạo **task mới** trong cùng project với overlap clip (50 frame).
  - `Actions → Upload annotations` (**CVAT for video 1.1**) lấy 1 bản v1 làm bản khởi đầu.
  - Đối chiếu các bản v1 độc lập theo rule hiện hành, chỉnh sửa để tạo bản chuẩn rồi export thành `team_clip_team-gold.xml` (ví dụ `N03_clip_07_team-gold.xml`) vào `submission/cvat_export/v1/`.
- [ ] **Làm sạch metadata XML** (chạy trên thư mục `submission` đã sao chép XML, giữ bản gốc ở máy):
  ```powershell
  py -m svmlab.cvat_video scrub submission
  ```
- [ ] **Chạy `check_tracks`** trên các file XML v1 và xác nhận ứng viên lỗi trong CVAT trước khi ghi vào phiếu QC:
  ```powershell
  py -m svmlab.check_tracks submission/cvat_export/v1/N03_clip_07_an.xml
  ```
- [ ] **Điền Phiếu QC 2 (`submission/qc2_sheet.csv`)**:
  - Nguồn kiểm: bản cuối của mỗi clip riêng bắt buộc + bản `team-gold` của overlap clip.
  - Lấy mẫu **≥ 60 nhãn hợp lệ** trên tất cả clip bắt buộc (mỗi clip có nhãn phải có ít nhất 1 mẫu; gợi ý ~8 nhãn/clip + 4 nhãn bù).
  - Xác định nhãn bằng `clip,frame,track_id`. Nhãn đạt để trống `qc_code` và `severity`. Nhãn lỗi điền đủ `qc_code`, `severity` (`QCV-21/22/24` là `chính`, `QCV-23` là `nhẹ`) và `Rule ID`.
  - Nếu nhãn đang kiểm còn bất đồng vì CR `chờ duyệt`, điền `ambiguous_pending=yes`.
- [ ] **Chạy báo cáo IAA 2 vòng (`submission/iaa_report.md`)** và điền mục **Phân tích bất đồng** (tối đa 3 ca):
  ```powershell
  py -m svmlab.iaa_video submission/cvat_export/v0/N03_clip_07_an.xml submission/cvat_export/v0/N03_clip_07_binh.xml --v1 submission/cvat_export/v1/N03_clip_07_an.xml submission/cvat_export/v1/N03_clip_07_binh.xml --out submission/iaa_report.md
  ```
- [ ] **Chạy so sánh Gold & Quyết định (`submission/gold_report.md`)**:
  ```powershell
  py -m svmlab.gold_compare --gold submission/cvat_export/v1/N03_clip_07_team-gold.xml submission/cvat_export/v1/N03_clip_07_an.xml submission/cvat_export/v1/N03_clip_07_binh.xml --qc submission/qc2_sheet.csv --qc-exports submission/cvat_export/v1 --team N03 --session-report submission/session.md --out submission/gold_report.md
  ```
- [ ] **Viết Memo Quyết định (`submission/decision.md`)** (5 dòng theo `templates/decision.md`):
  - Dòng `Quyết định:` ghi đúng **icon + chữ**: `✓ Release`, `⏸ Hold`, hoặc `↻ Rework`, khớp với `gold_report.md` và kèm số liệu QC cụ thể.

### Task 7 · Trình bày & Sau buổi (10′ chuẩn bị + 45′ present) — *20 điểm (Slide 10 + Exit/Retro 10)*
- [ ] Tạo `submission/present.pdf` gồm **đúng 5 slide** kèm số liệu cụ thể:
  1. Clip & pre-label (tỷ lệ accept/edit/delete)
  2. Quy trình & phân vai
  3. Đồng thuận v0 → v1
  4. 2 edge case + form CR và kết quả duyệt
  5. Quyết định + 1 bài học
- [ ] Hoàn thành **Exit ticket (3 câu tự chấm) + Retro (3 câu)** vào `submission/exit_ticket_retro.md` (hoặc form lớp nếu Coach thu qua form).

---

## 4. Kiểm tra toàn bộ & Nộp bài

- [ ] **Chạy kiểm tra gói nộp hoàn chỉnh** (thêm `--exit-ticket-in-form` nếu nộp exit ticket qua form):
  ```powershell
  $sessionCode = Read-Host 'Mã phiên'
  py -m svmlab.session verify --team N03 --code $sessionCode --pool data/pool.txt --submission submission
  ```
- [ ] Rà soát danh sách file trong `submission/`:
  - `session.md`
  - `guideline_v0.pdf`, `guideline_v1.pdf`
  - `changelog.md`
  - `cvat_export/v0/` (các XML v0 độc lập)
  - `cvat_export/v1/` (các XML v1 độc lập + `team-gold` + XML cuối mỗi clip riêng)
  - `iaa_report.md` (đã điền Phân tích bất đồng)
  - `prelabel_report.md` và thư mục `prelabel/` (XML gốc + XML đã sửa)
  - `edge_cases.csv`
  - `cr_ids.txt` hoặc `cr_form.csv`
  - `qc2_sheet.csv`
  - `gold_report.md`
  - `decision.md`
  - `clip_metadata.csv`
  - `exit_ticket_retro.md` (nếu không nộp qua form)
  - `present.pdf`
- [ ] **Kiểm bảo mật & riêng tư trước khi push**: Không có clip video, ảnh mặt/biển số, `.env`, MSSV, email, link nội bộ. Không đưa `*.xml` vào `.gitignore`.
- [ ] **Commit & Push lên nhánh `main` của fork Public**:
  ```powershell
  git add -- TEAM.md submission/
  git diff --cached --name-only
  git commit -m "Nộp bài Day 20"
  git push -u origin main
  ```
- [ ] **Nộp link trên LMS**: Mở fork ở cửa sổ ẩn danh để chắc chắn là **Public** và có đủ `TEAM.md` + `submission/`. Từng thành viên tự đăng nhập LMS và dán **cùng link fork** của nhóm.

---

## 5. Tra cứu nhanh: Ngưỡng chỉ số & Quy tắc trừ điểm

| Hạng mục | Ngưỡng / Quy tắc |
|---|---|
| **Khớp nhãn (F1)** | Box/Polygon: IoU ≥ 0,5 (Hungarian) · Polyline: độ lệch ≤ 20 px (đạt chuẩn Day 11: ≤ 5 px) |
| **Điểm F1 (Tiêu chí 5)** | Tuyến tính từ 0 điểm (F1 = 0,50) → 15 điểm (F1 = 0,85), tính trung bình các annotator v1 so với `team-gold` |
| **Cohen's kappa** | ≥ 0,8: tốt · < 0,6: cần sửa quy tắc |
| **Krippendorff α** | ≥ 0,800: tin dùng · 0,667–0,800: chỉ thăm dò · < 0,667: không dùng |
| **Thứ tự ra quyết định** | 1) ≥ 1 lỗi nặng → `↻ Rework` → 2) Phiếu lỗi/thiếu Rule ID → sửa & chạy lại → 3) < 60 nhãn hoặc sót clip → kiểm thêm → 4) Lỗi chính > 5% → `↻ Rework` → 5) Còn nhãn `ambiguous_pending` → `⏸ Hold` → 6) Còn lại → `✓ Release` |
| **Lỗi hay bị trừ điểm** | **−5 điểm** mỗi kết luận không có số liệu cụ thể (tối đa −10) · **−5 điểm** nếu đổi quy tắc không qua form CR |
