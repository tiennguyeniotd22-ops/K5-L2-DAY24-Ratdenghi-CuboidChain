# Báo cáo Đối chiếu Gold Ẩn (T8) · Nhóm Ratdenghi (`K5-L2` · Day 24)

> **Trạng thái đối chiếu Gold:** **`[CHỜ COACH MỞ ĐÁP ÁN GOLD ẨN CUỐI BUỔI ĐỂ CHẠY scripts/gold_score.py]`**  
> *Tuân thủ bảo mật (`RULES.md`, `SUBMISSION.md`): Tuyệt đối KHÔNG lưu dữ liệu Gold thô (BIN/PCD/CSV/JSON Gold) hay tự suy đoán/bịa số liệu Gold ẩn trong fork Public. Các số liệu dưới đây ghi đầy đủ **phần đã đo thật từ hồ sơ khóa `v1`** và giữ bảng đối chiếu Gold sẵn sàng điền khi Coach công bố.*

---

## 1. Thông tin khóa lô & Manifest đối chiếu

- **Nhóm / Lớp:** Ratdenghi (`K5-L2`)
- **Bộ snapshot `v1` đã khóa đủ 5 phần việc (`L1`–`L5`):** `ket-qua/snapshots/r2_L{1..5}_K2.csv` (`368` hộp `≤ 50.0 m`; `267` hộp `≤ 30.0 m`)
- **Hash SHA-256 bộ `r2_L1..L5_K2.csv`:** `7eb6a65e5809f2d9`
- **Danh sách `30` frame (`seed = 33`, `L1`–`L5`):** SHA256 `ba637a8577a04264f557687bbfef847abbe7c8d73f4bec429dab29dfcb8d3b97` *(theo `ket-qua/session.md` và `schedule_r2.csv`)*
- **Quyết định QC 5 (`ket-qua/decision.md`):** **`Release`** (`60/60` hộp đạt `0.00%` lỗi chính, `0` lỗi nặng, Wilson 95% CI: `0.0–6.0%`; `5/5` frame quét `E5` sạch).

---

## 2. Bảng tổng hợp Gold ẩn (Chờ Coach chiếu tại T8)

### 2.1 Chất lượng theo lớp & F1 có trọng số (`BEV-IoU ≥ 0,50`)

*(Cột `Số hộp v1` ghi số liệu thực tế từ `r2_L{1..5}_K2.csv`; các cột Gold sẽ cập nhật ngay khi Coach mở đáp án Gold ẩn).*

| Lớp VF | Số hộp Gold | Số hộp `v1` (`≤ 50 m` / `≤ 30 m`) | TP | FP | FN | Precision | Recall | F1 theo lớp |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `Car` | `[CHỜ COACH MỞ GOLD]` | `303` / `212` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` |
| `Truck` | `[CHỜ COACH MỞ GOLD]` | `11` / `9` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` |
| `Bus` | `[CHỜ COACH MỞ GOLD]` | `5` / `3` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` |
| `Cyclist` | `[CHỜ COACH MỞ GOLD]` | `33` / `30` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` |
| `Pedestrian` | `[CHỜ COACH MỞ GOLD]` | `16` / `13` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` | `[CHỜ]` |
| **Tổng / F1 có trọng số** | **`[CHỜ]`** | **`368` / `267`** | **`[CHỜ]`** | **`[CHỜ]`** | **`[CHỜ]`** | — | — | **`[CHỜ COACH MỞ GOLD]`** |

$$\text{Điểm F1} = 15 \times \operatorname{clip}\!\left(\frac{\text{F1}_{\text{trọng số}} - 0{,}50}{0{,}85 - 0{,}50},\ 0,\ 1\right) \quad \rightarrow \quad \text{[CHỜ COACH MỞ GOLD]} / 15$$

### 2.2 Độ chính xác hình học & hướng đầu so với Gold

| Chỉ số hình học | Ngưỡng chuẩn (`RUBRIC.md`) | Kết quả nhóm | Điểm quy đổi |
| --- | --- | --- | :---: |
| Số ca ngược đầu (`yaw` lệch `> 90°`) | `0 → 4đ`, `1 → 3đ`, `2 → 1đ`, `≥ 3 → 0đ` | `[CHỜ COACH MỞ GOLD]` | `[CHỜ]` / 4 |
| Sai số đáy `z` trung bình | `≤ 0,20 m` | `[CHỜ COACH MỞ GOLD]` m *(nội bộ V2: 100% hộp có `ground_z` đạt `\|dz\| ≤ 0,30 m`)* | `[CHỜ]` / 4 |
| Sai số kích thước tương đối lớn nhất TB | `≤ 15%` (Đơn A: `±5% / ±10%` trong `≤ 30 m`) | `[CHỜ COACH MỞ GOLD]` % *(nội bộ V2: `0/267` vi phạm Đơn A)* | (gộp chung với đáy) |
| Số cặp `BEV-IoU ∈ [0,50; 0,70)` (`E7`) | Theo dõi riêng hình học | `[CHỜ COACH MỞ GOLD]` | — |

---

## 3. Chuyển tiếp giữa các lượt kiểm (`T → K1` và `K1 → K2`, từ nhật ký nội bộ)

*(Số liệu đối chiếu trực tiếp từ `audit_log_r1.csv` = `59` dòng và `audit_log_r2.csv` = `18` dòng; các cột so với Gold ẩn `bat_that / gay_them / bo_lot` sẽ khớp cùng `scripts/gold_score.py` khi Coach mở Gold).*

| Cặp chuyển tiếp | Vòng 1 (Số ca đã bắt trên audit) | Vòng 2 (Số ca đã bắt trên audit) | Đối chiếu Gold (`bat_that` / `gay_them` / `bo_lot`) |
| --- | :---: | :---: | --- |
| `T → K1` (`luot = 2`) | `17` ca bắt thật ở `K1` *(và `1` ca xóa nhầm `#18527`)* | `14` ca bắt thật ở `K1` *(`0` ca gây thêm)* | `[CHỜ COACH MỞ GOLD]` *(nội bộ: `31` sửa thật, `1` gây thêm ở V1)* |
| `K1 → K2` (`luot = 3`) | `41` ca tồn sau `K1` + `1` ca khôi phục `#18527` | `4` ca tồn sau `K1` (`L2`: `1`, `L3`: `1`, `L5`: `2`) | `[CHỜ COACH MỞ GOLD]` *(nội bộ: `46` ca sửa/khôi phục ở `K2`)* |
| **Tổng cộng** | **`59` dòng** (`41` tồn sau K1) | **`18` dòng** (`4` tồn sau K1) | **Tổng lỗi giảm `69.5%` (`59 → 18`), tồn sau K1 giảm `90.2%` (`41 → 4`)** |

---

## 4. Hiệu suất gán & kiểm và biến động số hộp `≤ 30 m` (`T8`)

- **Công thức hiệu suất (`docs/lab-day24.html` §9.3):**
  $$\text{Hiệu suất (cuboid/giờ)} = \frac{\text{cuboid\_v1} \times 60}{\text{total\_minutes\_r1\_r2}}$$
- **Số liệu thực đo của nhóm:**
  - `cuboid_v1`: **`368`** hộp (`≤ 50 m`), trong đó **`267`** hộp nằm trong vùng Đơn A (`≤ 30 m`).
  - `total_minutes_r1_r2`: ước lượng thực tế trên cả 2 vòng = **`165` phút** *(~`110` phút gán/kiểm Vòng 1 cho 5 phần + ~`55` phút chỉnh Đơn A, rà `checks.py`, QC 5 Vòng 2)*.
  - **Hiệu suất quy đổi:** $\frac{368 \times 60}{165} \approx \mathbf{133{,}8\text{ cuboid/giờ}}$ (hoặc tính riêng vùng Đơn A `≤ 30 m`: `97,1` cuboid/giờ).
- **Đếm hộp trước và sau trong bán kính `≤ 30 m` (và tổng `≤ 50 m`):**
  - **Trước (`r0` pre-label PointPillars `r0_L{1..5}.csv`):** **`503`** hộp (`≤ 30 m`) | tổng **`754`** hộp (`≤ 50 m`).
  - **Sau Vòng 1 (`v0` = `r1_L{1..5}_K2.csv`):** **`267`** hộp (`≤ 30 m`) | tổng **`369`** hộp (`≤ 50 m`) → đã lọc bỏ **`236`** hộp nhiễu/hộp ma/trùng trong `≤ 30 m` (`385` hộp trên toàn `≤ 50 m`).
  - **Sau Vòng 2 (`v1` = `r2_L{1..5}_K2.csv`):** **`267`** hộp (`≤ 30 m`) | tổng **`368`** hộp (`≤ 50 m`) → giữ nguyên toàn bộ **`267`** vật thật trong `≤ 30 m` và loại nốt **`1`** hộp ma `1` điểm (`s03f32 #3222` sau khi kiểm lọc kỹ, tổng `0` chênh lệch mất vật thật trong `≤ 30 m` so với `v0`).

---

## 5. Ba nhận xét có số liệu (cơ sở nội bộ `V1 → V2`, sẵn sàng bổ sung Gold khi công bố)

1. **Giảm sâu lỗi tồn và sạch `100%` cờ tự động ở bản khóa `v1` (`r2_L{1..5}_K2.csv`):** So với Vòng 1 (`59` lỗi audit, `41` lỗi lọt qua `K1`), Vòng 2 giảm còn **`18`** lỗi audit (**`-69,5%`**) và chỉ còn **`4`** lỗi lọt qua `K1` (**`-90,2%`**), trong đó các nhóm lỗi nặng `E1` (`3 → 0`), `E5` (`2 → 0`), `E6` (`18 → 0`) và `E8` (`11 → 0`) đều về **`0`**. Các chỉ số F1/BEV-IoU đối chiếu Gold ẩn đang chờ Coach công bố để điền chính xác.
2. **Thao tác kiểm dễ gây sai nếu thiếu đối chiếu chéo (`K1` gây thêm ở Vòng 1 và cách phòng tránh):** Tại Vòng 1 `L2` (`s02f52 #18527 Car`, `38.7 m`), `K1` đã xóa nhầm `1` xe thật khi chỉ nhìn cụm điểm thưa mà không đối chiếu lại camera; `K2` phải khôi phục lại hộp này. Bài học là luôn đối chiếu ảnh camera (theo `[R-RDN-03]`) và chạy `checks.py` trước khi xóa bất kỳ cuboid nào ở Vòng 2 — nhờ đó số ca `K1` gây thêm ở Vòng 2 giảm từ **`1 → 0`** ca (`0/18`).
3. **Lỗi kế thừa từ pre-label (`r0`) mà cả hai vòng cần cổng tự động để chặn đồng thuận sai:** Có tới **`45/59`** (`76,3%`) lỗi ở Vòng 1 và **`12/18`** (`66,7%`) lỗi ở Vòng 2 bắt nguồn từ `nguon_loi = PL` (điển hình như `4` hộp tâm ego `(0, 0)` ở `L1` hay `3` hộp `E2` lệch đáy `+0,37..+0,53 m` tồn từ `r0_L5.csv` ở `#3898`, `#3936`, `#3938`). Việc đưa `checks.py` làm cổng kiểm tra bắt buộc giúp `recall` tăng từ **`0,554`** (`31/56`) lên **`1,000`** (`18/18`), chặn tình trạng người gán và người kiểm cùng giữ nguyên hộp lệch từ `r0`.
