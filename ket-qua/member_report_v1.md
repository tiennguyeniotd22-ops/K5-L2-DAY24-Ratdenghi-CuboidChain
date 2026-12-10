# Báo cáo Tiến bộ Thành viên v1 (Vòng 2) · Nhóm Ratdenghi (`K5-L2`)

- **Nguồn:** `ket-qua/audit_log_r2.csv` (`18` dòng audit hợp lệ: `14` dòng ở lượt 2, `4` dòng ở lượt 3; phân bố: `L5 = 6`, `L2 = 5`, `L3 = 5`, `L1 = 1`, `L4 = 1`) và `ket-qua/audit_report_r2.json`.
- **Tổng số hộp ở Vòng 2 (`r2_L*_T.csv` → `r2_L*_K2.csv`):** `L1 = 71 → 71`, `L2 = 69 → 69`, `L3 = 88 → 88`, `L4 = 70 → 70`, `L5 = 70 → 70` (tổng `368` hộp trong `≤ 50 m`, `267` hộp trong `≤ 30 m`).
- **Quy tắc áp dụng ở Vòng 2:** Áp dụng siết **Đơn A** (`≤ 30.0 m`; kích thước `±5%` Car/Truck/Bus, `±10%` Cyclist/Pedestrian) trong `guideline_v1.md` và `checks.py`. Các đề xuất `CR-01`..`CR-04` trong `cr_form.csv` vẫn giữ trạng thái `cho_duyet`.

---

## Bảng 1 · Mã lỗi × tác giả ở Vòng 2 (`audit_report_r2.json`)

| Tác giả (Phần) | `E1` | `E2` | `E3` | `E4` | `E5` | `E6` | `E7` | `E8` | Tổng (`T`) | Tổng dòng phần việc |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `Tran` (`L1`) | 0 | 0 | 1 (1) | 0 | 0 | 0 | 0 | 0 | **1** | `1` *(1 T)* |
| `Sang` (`L2`) | 0 | 0 (3) | 0 (2) | 0 | 0 | 0 | 0 | 0 | **0** | `5` *(5 PL)* |
| `Mai` (`L3`) | 0 | 1 (3) | 0 (2) | 0 | 0 | 0 | 0 | 0 | **1** | `5` *(4 PL, 1 T)* |
| `Tien` (`L4`) | 0 | 0 | 1 (1) | 0 | 0 | 0 | 0 | 0 | **1** | `1` *(1 T)* |
| `Trinh` (`L5`) | 0 | 3 (6) | 0 | 0 | 0 | 0 | 0 | 0 | **3** | `6` *(3 PL, 3 T)* |
| **Tổng** | **0** | **4 (12)** | **2 (6)** | **0** | **0** | **0** | **0** | **0** | **6** | **18** |

## Bảng 2 · Lỗi bị bỏ lọt × người kiểm ở Vòng 2 (`K1` bỏ, `K2` mới bắt)

| Người kiểm K1 (Kiểm phần V2) | `E1` | `E2` | `E3` | `E4` | `E5` | `E6` | `E7` | `E8` | Tổng bỏ lọt | Gây thêm (`K1`) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `Mai` (`L1`) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **0** | 0 |
| `Tien` (`L2`) | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | **1** | 0 |
| `Trinh` (`L3`) | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | **1** | 0 |
| `Tran` (`L4`) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **0** | 0 |
| `Sang` (`L5`) | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | **2** | 0 |
| **Tổng** | **0** | **3** | **1** | **0** | **0** | **0** | **0** | **0** | **4** | **0** |

---

## Bảng 3 · Đối chiếu tiến bộ 5 thành viên V1 → Mục tiêu → V2 (cùng đơn vị)

Tất cả chỉ số dùng đúng đơn vị (`lỗi / 10 hộp` tại bản `r*_T`) đã định nghĩa trong `member_report_v0.md`. Tỷ lệ đạt mục tiêu tính theo công thức `RUBRIC.md`: $\text{clip}\!\left(\frac{v_2 - v_1}{\text{mục\_tiêu} - v_1}, 0, 1\right)$.

| Thành viên | Thước đo (cùng đơn vị) | V1 (`v1`) | Mục tiêu V2 (`mục_tiêu`) | V2 (`v2`) | Mức đạt mục tiêu |
| --- | --- | :---: | :---: | :---: | :---: |
| `Tran` (`TV1`) | Lỗi bỏ lọt `K1` / 10 hộp `r*_T` | `3.51` *(26/74 L5)* | `1.00` | **`0.00`** *(0/70 L4)* | **`1.000`** (`100.0%`) |
| `Sang` (`TV2`) | Lỗi bỏ lọt `K1` / 10 hộp `r*_T` | `0.79` *(6/76 L1)* | `0.20` | **`0.29`** *(2/70 L5)* | **`0.847`** (`84.7%`) |
| `Mai` (`TV3`) | Lỗi tác giả `T` trên `L3` / 10 hộp `r*_T` | `0.21` *(2/97 L3)* | `0.00` | **`0.11`** *(1/88 L3)* | **`0.476`** (`47.6%`) |
| `Tien` (`TV4`) | Lỗi tác giả `T` trên `L4` / 10 hộp `r*_T` | `0.43` *(3/69 L4)* | `0.00` | **`0.14`** *(1/70 L4)* | **`0.674`** (`67.4%`) |
| `Trinh` (`TV5`) | Lỗi tác giả `T` trên `L5` / 10 hộp `r*_T` | `0.68` *(5/74 L5)* | `0.14` | **`0.43`** *(3/70 L5)* | **`0.463`** (`46.3%`) |

- **Trung bình tỷ lệ đạt mục tiêu của cả 5 thành viên:** `(1.000 + 0.847 + 0.476 + 0.674 + 0.463) / 5 = 0.692` (**69.2%**).
- **Điểm cải thiện quy trình nhóm tham chiếu theo công thức `RUBRIC.md`:** `7 × 0.692 = 4.84 / 7.00` điểm.

---

## Ba kết luận có số liệu (không xếp hạng cá nhân)

1. **Tổng lỗi tồn audit cả nhóm giảm `69.5%` từ Vòng 1 xuống Vòng 2:** Tổng dòng lỗi ghi nhận trên toàn chuỗi giảm từ **`59`** ca (`V1`: `13` lỗi tác giả, `41` lỗi tồn sau `K1`, `1` ca `K1` gây thêm) xuống còn **`18`** ca (`V2`: `6` lỗi tác giả, `4` lỗi tồn sau `K1`, `0` ca gây thêm), trong đó toàn bộ lỗi nghiêm trọng `E1` (`3 → 0`), `E5` (`2 → 0`), `E6` (`18 → 0`) và `E8` (`11 → 0`) đều đã được dọn sạch trước `r2_*_K2`.
2. **Đơn A làm lộ `6` ca lệch kích thước `E3` và `12` ca lệch đáy `E2`, nhưng đều được cổng `checks.py` khóa hết ở `K1`/`K2`:** Khi siết dung sai xuống `±5% / ±10%` trong `≤ 30 m`, số lỗi `E3` phát hiện tăng từ `2` (`V1`) lên `6` (`V2`, ví dụ `#13641 Truck w=2.76 m > 2.73 m` ở `L4`), chứng tỏ bước chuyển kiểm tra tự động `R_SIZE` + `R_DAY` đã bù đắp rủi ro khi thay đổi chuẩn khách hàng (`recall = 18/18 = 100%`).
3. **Cần duy trì bước quét `checks.py` ngay trước khi tác giả nộp `T` để xóa nốt `6` lỗi tác giả ở Vòng 2:** Trên `3/6` lỗi tác giả của `L5` (`E2` ở `#4084`, `#4085`, `#4003`) và `1/6` của `L4` (`E3` `#13641`), nếu mỗi tác giả chạy `python ket-qua/checks.py ...` ngay trước khi lưu bản `T` thay vì chờ sang lượt `K1`, cả `6` lỗi tác giả (`100%` số ca V2) đều có thể bị chặn sớm ngay tại nguồn.

*Lưu ý: Báo cáo này đánh giá quy trình gán/kiểm của từng phần việc theo số liệu thực tế; tuyệt đối không dùng để xếp hạng cá nhân.*
