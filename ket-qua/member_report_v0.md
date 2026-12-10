# Báo cáo điểm yếu v0 · Nhóm Ratdenghi (`K5-L2`)

- **Nguồn:** `ket-qua/audit_log_r1.csv` (`40` dòng audit hợp lệ: `36` dòng ở lượt 3, `4` dòng ở lượt 2; phân bố: `L5 = 27`, `L3 = 6`, `L4 = 4`, `L2 = 3`, `L1 = 0` do chưa có K1/K2) và `ket-qua/audit_report_r1.json`.
- **Tổng số hộp sau lượt T (`r1_L*_T.csv`):** `Tran (L1) = 76`, `Sang (L2) = 70`, `Mai (L3) = 97`, `Tien (L4) = 69`, `Trinh (L5) = 74` (tổng `386` hộp).

## Bảng 1 · Mã lỗi × tác giả

Số chính là lỗi do tác giả (`nguon_loi = T`, khớp `audit_report_r1.json`); số trong ngoặc là tổng dòng audit của phần việc đó gồm cả lỗi kế thừa từ pre-label (`PL`) hoặc `K1`.

| Tác giả (Phần) | `E1` | `E2` | `E3` | `E4` | `E5` | `E6` | `E7` | `E8` | Tổng (`T`) | Tổng dòng phần việc |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `Tran` (`L1`) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **0** | `0` *(chưa có K1/K2)* |
| `Sang` (`L2`) | 0 | 0 | 0 | 0 | 0 | 0 (3) | 0 | 0 | **0** | `3` *(1 K1, 2 K2)* |
| `Mai` (`L3`) | 0 | 0 (1) | 0 | 0 | 0 | 2 (5) | 0 | 0 | **2** | `6` *(4 PL, 2 T)* |
| `Tien` (`L4`) | 0 | 1 (2) | 0 | 0 | 2 (2) | 0 | 0 | 0 | **3** | `4` *(1 PL, 3 T)* |
| `Trinh` (`L5`) | 0 (3) | 1 (5) | 2 (2) | 0 | 0 | 0 (5) | 0 (1) | 2 (11) | **5** | `27` *(22 PL, 5 T)* |
| **Tổng** | **0 (3)** | **2 (8)** | **2 (2)** | **0** | **2 (2)** | **2 (13)** | **0 (1)** | **2 (11)** | **10** | **40** |

## Bảng 2 · Lỗi bị bỏ lọt × người kiểm (K1 bỏ, K2 mới bắt)

Số liệu `Tổng bỏ lọt` khớp trực tiếp `loi_con_ton_sau_k1` trong `audit_report_r1.json` (ánh xạ K1 theo `schedule.csv`); `Gây thêm` đếm các dòng có `nguon_loi = K1`.

| Người kiểm K1 (Kiểm phần) | `E1` | `E2` | `E3` | `E4` | `E5` | `E6` | `E7` | `E8` | Tổng bỏ lọt | Gây thêm (`K1`) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `Sang` (`L1`) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **0** *(chưa K1)* | 0 |
| `Mai` (`L2`) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **0** | 2 *(ca #18527 xóa nhầm, K2 khôi phục)* |
| `Tien` (`L3`) | 0 | 1 | 0 | 0 | 0 | 5 | 0 | 0 | **6** | 0 |
| `Trinh` (`L4`) | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | **2** | 0 |
| `Tran` (`L5`) | 3 | 5 | 1 | 0 | 0 | 5 | 1 | 11 | **26** | 0 |
| **Tổng** | **3** | **6** | **1** | **0** | **2** | **10** | **1** | **11** | **34** | **2** |

## Mỗi người một điểm yếu, một hành động đo được ở Vòng 2

| Thành viên | Điểm yếu (có số liệu Vòng 1) | Hành động đo được ở Vòng 2 | Chỉ số V1 → Mục tiêu V2 (cùng đơn vị) |
| --- | --- | --- | --- |
| `Tran` (`TV1`) | Khi làm `K1` ở `L5` bỏ lọt `26/74` hộp (`3.51` lỗi / 10 hộp), tập trung ở `11` ca `E8` (`occluded`) và `5` ca `E2`. | Soi camera cho mọi xe bị che khuất để gán `occluded=1` và chạy cổng QC `checks.py` (`R_DAY`) trước khi lưu lượt kiểm. | Lỗi bỏ lọt `K1`: **`3.51` → `≤ 1.00`** lỗi / 10 hộp (giảm `E2 + E8` bỏ lọt từ `16` xuống `≤ 4`). |
| `Sang` (`TV2`) | `L2` phát sinh `2` ca tranh chấp xóa nhầm `E6` ở lượt kiểm (`0.29` ca / 10 hộp trên `70` hộp `r1_L2_T`), và `checks.py` V1 có `233` cờ `R_CENTER_OFFSET` chưa khớp audit. | Đối chiếu ảnh camera trước khi xóa hộp nghi `E6`, đồng thời chạy cổng QC `checks.py` (tách `R_DAY`/`R_SIZE`/`R_GHOST`) trước khi chuyển lượt. | Ca xóa nhầm `E6` (`nguon_loi=K1`) trên `L2`: **`2` → `0`** ca; số cờ `R_DAY + R_SIZE` tồn sau `T` là **`0`**. |
| `Mai` (`TV3`) | `L3` còn `5` lỗi hộp ma `E6` (`0.52` lỗi / 10 hộp trên `97` hộp `r1_L3_T`), trong đó `2` ca `nguon_loi=T`. | Kiểm lại toàn bộ hộp thưa điểm (`< 12` điểm) bằng ảnh camera trước khi lưu bản `T` và chạy `R_GHOST` + `R_PTS`. | Lỗi `E6` trên `L3`: **`0.52` (`5` ca) → `≤ 0.11` (`≤ 1` ca)** / 10 hộp. |
| `Tien` (`TV4`) | `L4` còn `3` lỗi `nguon_loi=T` (`2` `E5` bỏ sót `≤ 30 m` + `1` `E2` trên `69` hộp = `0.43` lỗi / 10 hộp); khi làm `K1` ở `L3` bỏ lọt `6/97` hộp (`0.62` / 10 hộp). | Quét cụm điểm chưa có hộp trong `≤ 30 m` (bắt `E5`), chạy `checks.py` (`R_DAY`, `R_GHOST`) trước khi lưu `T` và khi kiểm `K1`. | Lỗi `T` (`E2 + E5`) trên `L4`: **`0.43` (`3` ca) → `0.00` (`0` ca)** / 10 hộp; bỏ lọt `K1`: **`0.62` → `≤ 0.25`** / 10 hộp. |
| `Trinh` (`TV5`) | `L5` có `5` lỗi `nguon_loi=T` (`2` `E3`, `2` `E8`, `1` `E2` trên `74` hộp = `0.68` / 10 hộp); khi làm `K1` ở `L4` bỏ lọt `2` ca `E5` (`0.29` / 10 hộp). | Dùng `checks.py` (`R_SIZE`, `R_DAY`) kiểm kích thước Đơn A (`±5% / ±10%`) & đáy hộp trước khi lưu `T`, soi cụm `≤ 30 m` khi làm `K1`. | Lỗi `T` trên `L5`: **`0.68` (`5` ca) → `≤ 0.14` (`≤ 1` ca)** / 10 hộp; bỏ lọt `K1`: **`0.29` (`2` ca) → `0.00`**. |

## Lỗi lặp lại cả nhóm → Đề xuất đổi quy tắc đã gửi (`ket-qua/cr_form.csv`)

| Mã lỗi | Số lần (`audit_log_r1.csv`) | Quy tắc liên quan (`v0`) | Mã đề xuất đổi quy tắc | Trạng thái trong `cr_form.csv` |
| :---: | :---: | --- | :---: | --- |
| `E6` | `13` (`5` L5, `5` L3, `3` L2) | `[R-RDN-03]` Thưa điểm & hộp ma | `CR-02` | `cho_duyet` |
| `E8` | `11` (`11` L5) | `[R-RDN-02]` Thuộc tính `occluded` | `CR-01` | `cho_duyet` |
| `E2` | `8` (`5` L5, `2` L4, `1` L3) | `[R-RDN-05]` Đáy chạm mặt đường | `CR-03` | `cho_duyet` |
| `E1` | `3` (`3` L5) | `[R-RDN-04]` Hướng đầu (`yaw`) | `CR-04` | `cho_duyet` |

## Lưu ý

Báo cáo này là phản hồi nghề nghiệp dựa trên số liệu audit nhằm cải thiện quy trình ở Vòng 2, **không dùng để xếp hạng cá nhân**.
