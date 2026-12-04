# Kế Hoạch Chia Việc Song Song Cho 4 Người — Nhóm `N04` (Phiên `D20-AI20k`)

> Mục tiêu: Mọi người chạy song song từ đầu đến cuối trên đúng **7 clip bắt buộc** trong `submission/session.md` (`clip_086` overlap + `clip_004`, `clip_011`, `clip_023`, `clip_152`, `clip_164`, `clip_421`), chỉ **hợp nhất ở bước cuối** để chạy script tổng hợp và nộp bài.

---

## Bước khởi động chung (3 phút đầu — thống nhất nhanh rồi tách ra làm ngay)

1. Dùng `submission/session.md` (đã tạo cho nhóm `N04`, phiên `D20-AI20k`).
2. Chốt nhanh **4–5 lớp Road v2.0** sẽ gán (gợi ý: `lane`, `road_curb`, `traffic_light`, `traffic_sign`, `road_arrow`) và **5 Rule ID** nháp (`R-N04-1` … `R-N04-5`).
3. Sau phút thứ 3, **4 người tách ra làm độc lập 100%**, không cần chờ nhau.

---

## Phân công song song 4 người

### Người 1 (`Tuan-Bach`) — Annotator 1 (Gán độc lập + Pre-label)
1. **Task 2 (Pre-label)**: Chọn 1 clip riêng có pre-label `YOLOE-26s-seg` (ví dụ `clip_023` hoặc `clip_011`), review trong CVAT, xuất XML gốc + XML đã sửa vào `submission/prelabel/`, chạy `svmlab.prelabel_acceptance` → `submission/prelabel_report.md`.
2. **Task 3 (Round 1)**: Gán độc lập overlap clip **`clip_086`** (50 frame, Track mode), xuất `v0` vào `submission/cvat_export/v0/N04_clip_086_tuanbach.xml`.
3. **3 clip riêng đầu**: Gán độc lập `clip_004`, `clip_011`, `clip_023`, xuất bản cuối vào `submission/cvat_export/v1/`.
4. **Task 6 (Round 2)**: Cập nhật `clip_086` theo `guideline_v1` (nếu có CR duyệt), xuất `v1` vào `submission/cvat_export/v1/N04_clip_086_tuanbach.xml`.

### Người 2 (`huongvu208`) — Annotator 2 (Gán độc lập + Ca khó ban đầu)
1. **Task 1 (Gán thử)**: Gán thử 3 frame đầu của `clip_086`, ghi nhanh ≥ 3 ca khó ban đầu gửi vào `submission/edge_cases.csv`.
2. **Task 3 (Round 1)**: Gán độc lập overlap clip **`clip_086`** trên task CVAT riêng (không xem bài `Tuan-Bach`), xuất `v0` vào `submission/cvat_export/v0/N04_clip_086_huongvu.xml`.
3. **3 clip riêng còn lại**: Gán độc lập `clip_152`, `clip_164`, `clip_421`, xuất bản cuối vào `submission/cvat_export/v1/`.
4. **Task 6 (Round 2)**: Cập nhật `clip_086` theo `guideline_v1`, xuất `v1` vào `submission/cvat_export/v1/N04_clip_086_huongvu.xml`.

### Người 3 (`hungnv0903`) — Guideline Owner + CR + Slide
1. **Hồ sơ nền**: Hoàn thiện `TEAM.md` (điền `Level học`), cập nhật `submission/clip_metadata.csv` (lọc 7 clip bắt buộc từ `clip_metadata.csv`).
2. **Task 1**: Soạn hoàn chỉnh `submission/guideline_v0.pdf` (≤ 1 trang).
3. **Task 5**: Tổng hợp `submission/edge_cases.csv` (≥ 5 ca), gửi ≥ 3 CR lên form của Coach, ghi trạng thái vào `submission/cr_ids.txt` (hoặc `cr_form.csv`), viết `submission/guideline_v1.pdf` và `submission/changelog.md`.
4. **Task 7**: Dựng sẵn khung **5 slide** `submission/present.pdf` (chừa ô trống cho số liệu IAA/Gold/QC để điền ở bước hợp nhất).

### Người 4 (`huudang-de`) — Reviewer / QA + Script Runner
1. **Kiểm tra máy & Script**: Đã chạy xanh `check_setup.py` và `scripts/selftest.py`.
2. **Chuẩn bị Phiếu QC 2**: Tạo sẵn `submission/qc2_sheet.csv` (khung 60+ dòng chia đều cho 7 clip: `clip_086`, `clip_004`, `clip_011`, `clip_023`, `clip_152`, `clip_164`, `clip_421`).
3. **Kiểm cuốn chiếu (Rolling QA)**: `Tuan-Bach` hoặc `huongvu208` xong clip riêng nào → `huudang-de` chạy `svmlab.check_tracks` và điền QC ngay cho clip đó.
4. **Phân xử `team-gold`**: Ngay khi có 2 bản `v1` của `clip_086`, tạo task mới trên CVAT, nhập 1 bản làm nền, đối chiếu sửa thành `N04_clip_086_team-gold.xml`.

---

## Bước hợp nhất cuối giờ (15 phút cuối)

`huudang-de` chủ trì, 3 thành viên còn lại hỗ trợ điền số liệu:
1. Gom toàn bộ XML vào `submission/cvat_export/v0/` và `v1/`.
2. Chạy làm sạch & đo tự động:
   ```powershell
   py -m svmlab.cvat_video scrub submission
   py -m svmlab.iaa_video submission/cvat_export/v0/N04_clip_086_tuanbach.xml submission/cvat_export/v0/N04_clip_086_huongvu.xml --v1 submission/cvat_export/v1/N04_clip_086_tuanbach.xml submission/cvat_export/v1/N04_clip_086_huongvu.xml --out submission/iaa_report.md
   py -m svmlab.gold_compare --gold submission/cvat_export/v1/N04_clip_086_team-gold.xml submission/cvat_export/v1/N04_clip_086_tuanbach.xml submission/cvat_export/v1/N04_clip_086_huongvu.xml --qc submission/qc2_sheet.csv --qc-exports submission/cvat_export/v1 --team N04 --session-report submission/session.md --out submission/gold_report.md
   ```
3. `hungnv0903` + `huudang-de` điền số liệu vào `iaa_report.md` (Phân tích bất đồng), `decision.md` (`✓ Release` / `⏸ Hold` / `↻ Rework`), và hoàn tất 5 slide `present.pdf`.
4. Cả nhóm điền `exit_ticket_retro.md` (hoặc form lớp).
5. Chạy `py -m svmlab.session verify --team N04 --code D20-AI20k --pool data/pool.txt --submission submission` → xanh → `git add`, `commit`, `push` và nộp link LMS.
