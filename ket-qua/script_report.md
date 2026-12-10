# Báo cáo Đánh giá Script `checks.py` · Nhóm Ratdenghi (`K5-L2`)

## 1. Cấu trúc luật trong `ket-qua/checks.py` (7 luật)

| Mã luật | Mã lỗi | Ngưỡng & logic kiểm tra | Ghi chú nâng cấp Vòng 2 |
| :--- | :---: | :--- | :--- |
| `R_DAY` | `E2` | Tính `ground_z` ở vùng vành ngoài `(l+4, w+4)` (bách phân vị thứ 5, `≥ 12` điểm); gắn cờ khi `\|(z - h/2) - ground_z\| > 0.30 m`. | Giữ chuẩn `0.30 m` theo `guideline_v1.md`. |
| `R_SIZE` | `E3` | So sánh `(l, w, h)` với Bảng 4.3 VF. | Siết theo Đơn A cho hộp `≤ 30.0 m`: `±5%` (`Car/Truck/Bus`) và `±10%` (`Cyclist/Pedestrian`); hộp `> 30–50 m` giữ `±15%`. |
| `R_PTS` | `E6` | Đếm điểm LiDAR trong hộp; gắn cờ khi `< 5` điểm. | Giữ nguyên để rà hộp quá thưa hoặc mất vật. |
| `R_OVERLAP` | `E6` | Tính `BEV-IoU` giữa hai hộp lân cận; gắn cờ khi `> 0.30`. | Giữ nguyên tránh hộp đè trùng. |
| `R_GHOST` | `E6` | Bắt hộp ở tâm ego `(0, 0)` (`d < 1.5 m`), hoặc hộp `≥ 5` điểm nhưng số điểm cao hơn `ground_z + 0.25 m` chỉ đạt `< 4` điểm hoặc `< 25%`. | Thêm mới sau V1 để bắt hộp ma sát mặt đất / dải cây / ego `(0,0)`. |
| `R_CENTER_OFFSET` | `E7` | Chỉ xét hộp `≥ 20` điểm có độ phủ cụm điểm `≥ 55%` chiều dài/rộng và trung điểm cụm lệch tâm `> max(0.55, 0.25*l)` hoặc `> max(0.45, 0.25*w)`. | Khắc phục lỗi V1 (V1 dùng `median` gây >200 báo nhầm ở xe chỉ quét 1 mặt). |
| `R_HEADING_SPREAD` | `E1` | Kiểm tra phương chính cụm điểm xe `Car/Truck/Bus` (`≥ 20` điểm) so với góc `yaw`. | Giữ nguyên từ V1. |

---

## 2. Kết quả chạy `scripts/script_eval.py` (cả 5 phần việc `L1`–`L5`)

### 2.1 Tổng hợp Vòng 1 vs Vòng 2

| Chỉ số tổng hợp | Vòng 1 (`script_eval_r1.json`) | Vòng 2 (`script_eval_r2.json`) | Thay đổi V1 → V2 |
| --- | :---: | :---: | :---: |
| Số snapshot đánh giá (`T` & `K1` cả 5 phần) | `10` | `10` | Giữ đủ `10/10` |
| Tổng lỗi audit so được (`audit_so_duoc`) | `56` | `18` | Giảm `67.9%` lỗi còn tồn |
| Audit ngoài mẫu (`audit_ngoai_mau`) | `E5: 2`, `E6: 1` *(tổng 3)* | `0` | Hết ca ngoài mẫu |
| Tổng cờ script phát ra (`co`) | `167` | `26` | Giảm `84.4%` nhiễu cờ |
| Số ca khớp audit (`khop`) | `31` | `18` | — |
| **Recall** (`khop / audit_so_duoc`) | **`0.554`** (`31 / 56`) | **`1.000`** (`18 / 18`) | **`+0.446`** |
| **Precision tối thiểu** (`khop / co`) | **`0.186`** (`31 / 167`) | **`0.692`** (`18 / 26`) | **`+0.506`** (`3.72×`) |

*Ghi chú `audit_ngoai_mau` ở Vòng 1:* `E5: 2` (vật thiếu hộp trong `L4` chưa có `box_id` trong `r1_L4_K1.csv`) và `E6: 1` (`L2 s02f52 #18527` ở lượt 3 bị `K1` xóa khỏi `r1_L2_K1.csv` trước khi `K2` khôi phục nên không còn ID trong `r1_L2_K1.csv`).

### 2.2 Chi tiết theo mã lỗi & theo luật

| Mã lỗi | V1: Audit / Cờ / Khớp | V1 Recall / Precision | V2: Audit / Cờ / Khớp | V2 Recall / Precision | Ghi chú |
| :---: | :---: | :---: | :---: | :---: | --- |
| `E1` | `3 / 0 / 0` | `0.000` / `null` (`0` cờ) | `0 / 0 / 0` | — | Cần camera phân biệt đầu/đuôi ở V1. |
| `E2` | `22 / 98 / 21` | `0.955` (`21/22`) / `0.214` (`21/98`) | `12 / 15 / 12` | `1.000` (`12/12`) / `0.800` (`12/15`) | Cổng QC V2 xử lý dứt điểm cờ `R_DAY`. |
| `E3` | `2 / 52 / 2` | `1.000` (`2/2`) / `0.038` (`2/52`) | `6 / 7 / 6` | `1.000` (`6/6`) / `0.857` (`6/7`) | V1 bắt sớm các hộp vượt chuẩn Đơn A trước khi audit ghi nhận. |
| `E6` | `17 / 17 / 8` | `0.471` (`8/17`) / `0.471` (`8/17`) | `0 / 4 / 0` | `null` (`0` audit) / `0.000` (`0/4`) | `4` cờ V2 thuộc `2` ca lặp `T/K1` (`#3198`, `#4084`), là báo nhầm do nền vỉa hè cao hơn mặt đường. |
| `E7` | `1 / 0 / 0` | `0.000` / `null` (`0` cờ) | `0 / 0 / 0` | — | Ca `E7` ở `L5` đã được xử lý từ V1. |
| `E8` | `11 / 0 / 0` | `0.000` / `null` (`0` cờ) | `0 / 0 / 0` | — | Thuộc tính `occluded` chỉ xác minh qua camera. |

- **Theo luật (Vòng 1 → Vòng 2):**
  - `R_DAY`: `21/98 = 0.214` → `12/15 = 0.800`
  - `R_SIZE`: `2/52 = 0.038` → `6/7 = 0.857`
  - `R_GHOST`: `4/8 = 0.500` → `0/4 = 0.000`
  - `R_PTS`: `4/9 = 0.444` → `0` cờ ở Vòng 2 (đã sạch hộp `< 5` điểm từ `r2_*_T`).

---

## 3. Ví dụ thực tế: Bắt trúng (`khop_audit = 1`) & Báo nhầm (`khop_audit = 0`)

### 3.1 Ba ví dụ bắt trúng (`≤ 3` ca)
1. **Bắt trúng `E3` theo Đơn A (`R_SIZE`):** `r2_L4_T.csv` · `s04f37` · `#13641` (`Truck`, `d = 7.93 m`, `6405` điểm) có chiều rộng `w = 2.76 m`, vượt ngưỡng Đơn A `±5%` (`2.6 × 1.05 = 2.73 m`). `K1` (`Tran`) thu về `2.73 m`, khớp audit dòng `L4`.
2. **Bắt trúng `E2` sai đáy (`R_DAY`):** `r2_L5_T.csv` · `s05f00` · `#3898` (`Car`, `d = 11.89 m`, `1363` điểm) có `z_bottom = -1.588 m` so với `ground_z = -2.115 m` (`dz = +0.527 m > 0.30 m`). `K1` (`Sang`) hạ đáy về `dz = +0.240 m` giữ nguyên nóc xe.
3. **Bắt trúng hộp ma tâm ego `(0, 0)` (`R_GHOST`):** `r1_L1_T.csv` · `s01f20` · `#2483` (`Car`, `d = 0.41 m` ngay tâm cảm biến ego). `R_GHOST` phát hiện hộp ma tại `(0,0)` và `K1` xóa ở Vòng 1.

### 3.2 Hai ví dụ báo nhầm (`≤ 2` ca)
1. **Báo nhầm `R_GHOST` do vỉa hè/bờ dốc nâng `ground_z`:** `r2_L5_T.csv` · `s05f14` · `#4084` (`Cyclist`, `d = 15.66 m`, `43` điểm). Đây là người đi xe đạp thật bị che khuất (`occluded=1`), nhưng vật bao quanh vỉa hè khiến `ground_z` tính ra `-0.755 m` nên `ground_z + 0.25 = -0.505 m` chỉ giữ `3/43` điểm phía trên dù đây là vật thật. Người kiểm giữ nguyên hộp sau khi chỉnh đáy `z`.
2. **Báo nhầm `R_GHOST` tại đoạn đường dốc:** `r2_L3_K1.csv` · `s03f22` · `#3198` (`Car`, `d = 26.05 m`, `63–87` điểm). Do dốc/tường chắn xung quanh (`out_z` 5% = `-1.863 m`, 50% = `+2.49 m`), `ground_z` cao hơn đáy xe đang xuống dốc nên `rule_ghost` gắn nhầm `E6`; kiểm trên điểm cụm thực tế xác nhận xe thật và giữ lại hộp.
