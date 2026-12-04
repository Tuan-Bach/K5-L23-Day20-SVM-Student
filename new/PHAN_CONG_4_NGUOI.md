# Kế Hoạch Chia Việc Song Song Cho 4 Người (Không Ai Phải Chờ Ai)

> Mục tiêu: Mọi người chạy song song từ đầu đến cuối trên `clip_092` (và bộ clip được phân), chỉ **hợp nhất (consolidate) ở bước cuối** để chạy script tổng hợp và nộp bài.

---

## Bước khởi động chung (3 phút đầu — thống nhất nhanh rồi tách ra làm ngay)

1. Chạy `svmlab.session assign` để lấy `submission/session.md`.
2. Chốt nhanh **4–5 lớp Road v2.0** sẽ gán (gợi ý cho `clip_092`: `traffic_light`, `traffic_sign`, `lane`, `road_curb`, `road_arrow`) và **5 Rule ID** nháp (`R-TEAM-1` … `R-TEAM-5`).
3. Sau phút thứ 3, **4 người tách ra làm độc lập 100%**, không cần chờ nhau.

---

## Phân công song song 4 người

### Người 1 (`Tuan-Bach`) — Annotator 1 (Gán độc lập + Pre-label)
*Làm từ đầu đến cuối, không chờ ai:*
1. **Task 2 (Pre-label)**: Lấy XML pre-label `clip_092` (2 track `YOLOE-26s-seg`), review trong CVAT, xuất XML gốc + XML đã sửa vào `submission/prelabel/`, chạy `svmlab.prelabel_acceptance` → ra `submission/prelabel_report.md`.
2. **Task 3 (Round 1)**: Gán độc lập `clip_092` (50 frame, Track mode), xuất `v0` vào `submission/cvat_export/v0/N04_clip_092_tuanbach.xml`.
3. **Clip riêng (3 clip)**: Gán độc lập 3 clip riêng đầu tiên được phân, xuất bản cuối vào `submission/cvat_export/v1/`.
4. **Task 6 (Round 2)**: Cập nhật `clip_092` theo `guideline_v1` (nếu có CR duyệt), xuất `v1` vào `submission/cvat_export/v1/N04_clip_092_tuanbach.xml`.

### Người 2 (`huongvu208`) — Annotator 2 (Gán độc lập + Ca khó ban đầu)
*Làm song song hoàn toàn với `Tuan-Bach`:*
1. **Task 1 (Gán thử)**: Gán thử 3 frame đầu của `clip_092`, ghi nhanh ≥ 3 ca khó ban đầu gửi vào file nháp `edge_cases.csv`.
2. **Task 3 (Round 1)**: Gán độc lập `clip_092` trên task CVAT riêng (không xem bài `Tuan-Bach`), xuất `v0` vào `submission/cvat_export/v0/N04_clip_092_huongvu.xml`.
3. **Clip riêng (3 clip)**: Gán độc lập 3 clip riêng còn lại được phân, xuất bản cuối vào `submission/cvat_export/v1/`.
4. **Task 6 (Round 2)**: Cập nhật `clip_092` theo `guideline_v1`, xuất `v1` vào `submission/cvat_export/v1/N04_clip_092_huongvu.xml`.

### Người 3 (`hungnv0903`) — Guideline Owner + CR + Slide
*Làm song song từ đầu, không phải đợi gán xong mới làm:*
1. **Hồ sơ nền**: Điền `TEAM.md`, `submission/clip_metadata.csv` (lấy dòng `clip_092` và các clip được phân).
2. **Task 1**: Soạn hoàn chỉnh `submission/guideline_v0.pdf` (≤ 1 trang).
3. **Task 5**: Tổng hợp `submission/edge_cases.csv` (≥ 5 ca), gửi ≥ 3 CR lên form của Coach, theo dõi trạng thái để ghi `submission/cr_ids.txt` (hoặc `cr_form.csv`), viết `submission/guideline_v1.pdf` và `submission/changelog.md`.
4. **Task 7**: Dựng sẵn khung **5 slide** `submission/present.pdf` (chỉ chừa ô trống cho các con số IAA/Gold/QC để điền ở bước hợp nhất).

### Người 4 (`huudang-de`) — Reviewer / QA + Script Runner
*Chuẩn bị hạ tầng kiểm thử trước, nhận file đến đâu kiểm đến đó:*
1. **Kiểm tra máy & Script**: Chạy `check_setup.py`, `scripts/selftest.py`, chuẩn bị sẵn bộ lệnh `scrub`, `check_tracks`, `iaa_video`, `gold_compare`, `session verify`.
2. **Chuẩn bị Phiếu QC 2**: Tạo sẵn `submission/qc2_sheet.csv` (khung 60+ dòng chia đều cho 7 clip bắt buộc).
3. **Kiểm cuốn chiếu (Rolling QA)**: `Tuan-Bach` hoặc `huongvu208` xong clip riêng nào → `huudang-de` chạy `svmlab.check_tracks` và điền QC ngay cho clip đó (không dồn cuối giờ).
4. **Phân xử `team-gold`**: Ngay khi có 2 bản `v1` của `clip_092`, tạo task mới trên CVAT, nhập 1 bản làm nền, đối chiếu sửa thành `N04_clip_092_team-gold.xml`.

---

## Bước hợp nhất cuối giờ (15 phút cuối)

`huudang-de` chủ trì, 3 thành viên còn lại hỗ trợ điền số liệu:
1. Gom toàn bộ XML vào `submission/cvat_export/v0/` và `v1/`.
2. Chạy làm sạch & đo tự động:
   ```powershell
   py -m svmlab.cvat_video scrub submission
   py -m svmlab.iaa_video submission/cvat_export/v0/N04_clip_092_tuanbach.xml submission/cvat_export/v0/N04_clip_092_huongvu.xml --v1 submission/cvat_export/v1/N04_clip_092_tuanbach.xml submission/cvat_export/v1/N04_clip_092_huongvu.xml --out submission/iaa_report.md
   py -m svmlab.gold_compare --gold submission/cvat_export/v1/N04_clip_092_team-gold.xml submission/cvat_export/v1/N04_clip_092_tuanbach.xml submission/cvat_export/v1/N04_clip_092_huongvu.xml --qc submission/qc2_sheet.csv --qc-exports submission/cvat_export/v1 --team N04 --session-report submission/session.md --out submission/gold_report.md
   ```
3. `hungnv0903` + `huudang-de` điền số liệu vào `iaa_report.md` (Phân tích bất đồng), `decision.md` (`✓ Release` / `⏸ Hold` / `↻ Rework`), và hoàn tất 5 slide `present.pdf`.
4. Cả nhóm điền `exit_ticket_retro.md` (hoặc form lớp).
5. Chạy `py -m svmlab.session verify --team N04 --code D20-AI20k --pool data/pool.txt --submission submission` → xanh → `git add`, `commit`, `push` và nộp link LMS.
