# Guideline v0 · Nhóm Ratdenghi (`K5-L2`)

- **Phiên bản:** `v0` (áp dụng Vòng 1, `SEED = 33`) · **Phụ trách:** Trân (`TV1` · Guideline Owner)
- **Định dạng CVAT:** Cuboid **Shape** thẳng đứng (`rx = ry = 0`), không Track/nội suy, hệ tọa độ `x` trái / `y` sau / `z` lên.

## 1. Năm lớp VF cố định & Bảng 4.3 (mẫu chuẩn, mét)

| Lớp | Dài `l` (m) | Rộng `w` (m) | Cao `h` (m) | Quy ước ranh giới nhanh |
| --- | :---: | :---: | :---: | --- |
| `Car` | `3.8–5.3` | `1.7–2.1` | `1.4–2.1` | Sedan, hatchback, SUV, MPV không thùng hàng rời |
| `Truck` | `2.0–16.0` | `1.5–2.6` | `0.8–4.1` | Xe bán tải có thùng hở, xe tải, van chở hàng chuyên dụng |
| `Bus` | `10.0–18.5` | `2.5–3.1` | `3.0–3.5` | Xe khách thân dài `≥ 10.0 m` (lưu ý Bus VF rộng `~2.90 m`) |
| `Cyclist` | `1.6–3.5` | `0.5–1.5` | `1.4–2.0` | v0: 1 hộp gộp người + xe 2 bánh đang có người điều khiển |
| `Pedestrian` | `0.3–0.9` | `0.3–0.9` | `0.9–1.95` | Người đi bộ độc lập, không gắn với xe 2 bánh |

## 2. Quy tắc gán & kiểm đo được (`Rule ID`)

- **`[R-RDN-01]` Phạm vi & chế độ:** Chỉ gán và kiểm cuboid có tâm trong bán kính ngang `≤ 50.0 m`; mọi cuboid phải ở chế độ **Shape** từng frame (`rx = ry = 0`), không tạo Track.
- **`[R-RDN-02]` Thuộc tính che khuất (`occluded`):** Bật `occluded = 1` khi vật bị che khuất `≥ 15–20%` diện tích/khung thân trên camera hoặc cụm LiDAR; ngược lại đặt `0`. Vẫn giữ đủ kích thước thật theo Bảng 4.3, không cắt ngắn hộp theo phần nhìn thấy.
- **`[R-RDN-03]` Thưa điểm & hộp ma:** Gán vật khi có `≥ 5` điểm LiDAR trong hộp hoặc thấy rõ vật thật trên camera trong `≤ 50.0 m`. Xóa hộp có `< 5` điểm không thấy trên camera, trùng đất/cây/tường, hoặc hộp trùng cùng vật có `BEV-IoU > 0.30`.
- **`[R-RDN-04]` Hướng đầu (`yaw`):** Đối chiếu ảnh camera (đèn pha = đầu, đèn hậu = đuôi; xe đỗ quy ước theo đầu xe). Sai lệch phải `≤ 30°`; lệch `30°–90°` tính `E1` (`chinh`), lệch `> 90°` (ngược đầu) tính `E1` (`nang`).
- **`[R-RDN-05]` Đáy chạm mặt đường, kích thước & tâm:** Hạ nguyên khung ở view **Side** (không kéo riêng cạnh đáy) sao cho `|z_bottom - z_ground| ≤ 0.30 m` (mục tiêu Gold `≤ 0.20 m`); kích thước `l, w, h` nằm trong Bảng 4.3 `± 15%`; tâm lệch cụm điểm `≤ 0.30 m`.
- **`[R-RDN-06]` Ranh giới Car / Truck & Cyclist:** Phân biệt xe gia đình không thùng (`Car`) với bán tải/van hàng (`Truck`) dựa vào thùng hở/khoang hàng; xe đạp/xe máy không có người điều khiển không gán `Cyclist`.

## 3. Bảng mã lỗi chuẩn (`E1`–`E8`, chưa bổ sung `E9`–`E10`)

| Mã | Tên lỗi | Tiêu chí nhận ra (đo được) | Mức mặc định |
| :---: | --- | --- | :---: |
| `E1` | Sai hướng | Ngược đầu lệch `> 90°` (`nang`); lệch `30°–90°` (`chinh`) | `nang` / `chinh` |
| `E2` | Sai đáy `z` | Đáy hở hoặc chìm `> 0.30 m` so với mặt đường `z_ground` | `chinh` |
| `E3` | Sai kích thước | `l`, `w` hoặc `h` lệch `> 15%` hoặc ngoài Bảng 4.3 `± 15%` | `chinh` |
| `E4` | Sai lớp | Nhầm `Pedestrian ↔ Cyclist` (`nang`); nhầm `Car/Truck/Bus` (`chinh`) | `nang` / `chinh` |
| `E5` | Thiếu vật | Vật đủ điểm hoặc rõ trên camera thiếu hộp (`≤ 30 m` = `nang`; `> 30–50 m` = `chinh`) | `nang` / `chinh` |
| `E6` | Hộp ma | `< 5` điểm không có vật thật, trùng mặt đất/cây/tường, hoặc hộp trùng | `chinh` |
| `E7` | Lệch tâm | Kiểm mắt: tâm lệch `> 0.30 m` khỏi cụm điểm (Gold: `BEV-IoU ∈ [0.50, 0.70)`) | `chinh` |
| `E8` | Sai `occluded` | Đặt `0/1` sai quy tắc che khuất `≥ 15–20%` | `nhe` |

## 4. Kiểm soát thay đổi quy tắc

Mọi đề xuất sửa hoặc thêm quy tắc sau `v0` phải gửi qua `ket-qua/cr_form.csv` kèm `rule_id`, `clip_frame` và số liệu từ `audit_log_r1.csv`; chỉ áp dụng vào `guideline_v1.md` khi có trạng thái `da_duyet` từ Coach.
