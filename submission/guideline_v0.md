# Guideline v0 · Nhóm N04 · Road v2.0 · Ngày 04/12/2026

> Tối đa một trang. Xuất PDF khi nộp (`submission/guideline_v0.pdf`). Chỉ gán phần tử đường; tuyệt đối không gán xe, người.

## 1. Lớp cốt lõi (5 lớp) và lý do

Dùng thống nhất 5 lớp dưới đây cho cả hai vòng trên 7 clip bắt buộc trong `submission/session.md` (overlap `clip_086` + 6 clip riêng `clip_004`, `clip_011`, `clip_023`, `clip_152`, `clip_164`, `clip_421`; gồm 5/7 clip ban ngày, 2/7 clip ban đêm):

| Lớp | Kiểu | Thuộc tính bắt buộc | Vì sao chọn (theo clip của nhóm) |
|---|---|---|---|
| `lane` | polyline | `position` (`L1/R1/L2/R2/other`), `style` (`solid/dashed`), `color` (`white/yellow/other`), `kind` (`single/double`) | Phần tử chính của overlap clip `clip_086` (ban đêm) và xuất hiện trên toàn bộ 7 clip đường đô thị / lối lên cầu |
| `road_curb` | polyline | — | Phần tử chính của 2/6 clip riêng (`clip_004` ngày, `clip_152` đêm), phân định ranh giới mặt đường – vỉa hè |
| `traffic_light` | rectangle | `color` (mutable: `red/yellow/green/off/unknown`), `type` (`vehicle/pedestrian/beacon`) | Phần tử chính của 2/6 clip riêng (`clip_011`, `clip_023`) và dùng đo flicker / kappa đổi màu theo frame |
| `traffic_sign` | rectangle | `group` (`prohibitory/mandatory/warning/information/supplementary/other`) | Phần tử chính của 2/6 clip riêng (`clip_164`, `clip_421`, gồm cả pre-label `YOLOE-26s-seg`) và dùng đo kappa `group` |
| `road_arrow` | polygon | `direction` (`straight/left/right/straight_left/straight_right/u_turn/other`) | Phần tử chính của `clip_011` (`road_arrow / traffic_light`), hoàn thiện độ phủ 7/7 clip bắt buộc |

## 2. Năm quy tắc quan trọng nhất cho video

1. **ID ổn định:** `[R-N04-1] Khi phần tử thuộc 5 lớp cốt lõi xuất hiện liên tục qua các frame, thì annotator phải dùng Track mode giữ nguyên một track_id duy nhất, đạt 0 ID switch ngoài nguyên nhân kết thúc track.`
   - Ví dụ dương (frame …) · Ví dụ âm (frame …) · Nguồn: Road v2.0 · Phiên bản: v0
2. **Khi bị che:** `[R-N04-2] Khi phần tử bị xe hoặc vật cản che khuất một phần nhưng vẫn xác định được hình dạng hoặc hướng tuyến, thì phải bám sát phần còn nhìn thấy (hoặc nội suy hợp lý) và giữ nguyên track_id, đạt IoU ≥ 0,5 (box/polygon) hoặc độ lệch polyline ≤ 5 px.`
   - Ví dụ dương (frame …) · Ví dụ âm (frame …) · Nguồn: Road v2.0 · Phiên bản: v0
3. **Khi nào kết thúc một track:** `[R-N04-3] Khi phần tử đi ra khỏi khung hình hoặc bị che hoàn toàn từ 3 frame liên tiếp trở lên (hoặc vạch đường/lề mờ hẳn do ánh sáng đêm trên clip_086/clip_152), thì phải kết thúc track tại frame nhìn rõ cuối cùng, đạt 0 khung outside dư thừa.`
   - Ví dụ dương (frame …) · Ví dụ âm (frame …) · Nguồn: Road v2.0 · Phiên bản: v0
4. **Khi nào bắt đầu track mới:** `[R-N04-4] Khi phần tử mới đi vào khung hình đạt kích thước đủ nhận diện (box ≥ 15×15 px, polyline ≥ 20 px) hoặc xuất hiện lại sau khi đã kết thúc track theo R-N04-3, thì phải khởi tạo track_id mới, đạt thống nhất khởi đầu giữa các annotator.`
   - Ví dụ dương (frame …) · Ví dụ âm (frame …) · Nguồn: Road v2.0 · Phiên bản: v0
5. **Thuộc tính đổi theo thời gian:** `[R-N04-5] Khi traffic_light chuyển pha đèn, thì thuộc tính color phải đổi đúng tại frame chuyển màu và mỗi pha phải kéo dài ≥ 3 frame (nếu không nhìn rõ do lóa đêm/xa chọn unknown), đạt 0 lỗi flicker.`
   - Ví dụ dương (frame …) · Ví dụ âm (frame …) · Nguồn: Road v2.0 · Phiên bản: v0

## 3. Ca chưa rõ (để ngỏ, ghi vào `edge_cases.csv`)

- `clip_086` / `clip_152` (ban đêm): vạch kẻ `lane` hoặc `road_curb` bị lóa đèn xe ngược chiều/mờ không rõ `style` hoặc `color`.
- `clip_164` / `clip_421`: cụm nhiều biển báo chồng sát hoặc biển phụ dưới biển chính (`traffic_sign.group` gộp hay tách).
- `clip_011` / `clip_023`: đèn tín hiệu ở khoảng cách xa hoặc bị che một nửa (`traffic_light.color` chuyển sang `unknown` ở ngưỡng pixel nào).
