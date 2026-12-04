# Báo cáo pre-label

- Model: YOLOE-26s-seg
- Pre-label: N04_clip_023_model.xml (8 track)
- Đã sửa: N04_clip_023_review.xml (4 track)
- Đã review: 8/8 track pre-label

| Accept | Edit | Delete | Missed |
|---|---|---|---|
| 1 (12%) | 0 (0%) | 7 (88%) | 3 |

Tỉ lệ accept / edit / delete tính trên số track pre-label đã review.
Missed là số track chỉ có trong bản đã sửa. Số này phản ánh các track bỏ sót mà nhóm đã bổ sung.

> Tỉ lệ edit bằng 0: bạn đã mở xem từng track chưa? Giữ nguyên lỗi của model làm đồng thuận cao giả.

## Model bỏ sót (dài nhất trước, chọn tối đa 3 điểm cho báo cáo)

| Track | Lớp | Frame | Số frame |
|---|---|---|---|
| #1 | lane | f0–f49 | 50 |
| #3 | road_curb | f14–f49 | 36 |
| #2 | traffic_light | f20–f49 | 30 |

## Chi tiết theo track

| Trạng thái | Track model | Track đã sửa | Lớp | Lý do sửa |
|---|---|---|---|---|
| accept | 2 | 0 | traffic_sign | — |
| delete | 0 | — | traffic_sign | — |
| delete | 1 | — | traffic_sign | — |
| delete | 3 | — | traffic_sign | — |
| delete | 4 | — | traffic_sign | — |
| delete | 5 | — | traffic_sign | — |
| delete | 6 | — | traffic_sign | — |
| delete | 7 | — | traffic_sign | — |

## Giải thích 3 ví dụ bỏ sót (missed)

1. **`#1 lane` (`clip_023`, `f0–f49`, 50 frame):** Vạch tim đường nét đứt màu vàng (`position=L1, style=dashed, color=yellow, kind=single`). `YOLOE-26s-seg` open-vocabulary chủ yếu được huấn luyện trên vật thể dạng hộp nên không tách được vạch kẻ đường mảnh dạng polyline trên mặt đường đô thị Việt Nam.
2. **`#3 road_curb` (`clip_023`, `f14–f49`, 36 frame):** Mép bó vỉa bên phải phân định mặt đường và vỉa hè, nhiều đoạn bị xe đỗ sát lề che một phần và có bóng cây đổ lên nên model bỏ sót hoàn toàn.
3. **`#2 traffic_light` (`clip_023`, `f20–f49`, 30 frame):** Đèn tín hiệu giao thông màu đỏ ở xa giữa đường, kích thước nhỏ và nền nhiều dây điện/cổng chào trang trí nên điểm tin cậy của model rơi dưới ngưỡng lọc.
