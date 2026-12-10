# Báo cáo điểm yếu v0 · Nhóm Ratdenghi (`K5-L2`)

- **Nguồn:** `ket-qua/audit_log_r1.csv` (`59` dòng audit hợp lệ: `42` dòng ở lượt 3, `17` dòng ở lượt 2; phân bố: `L5 = 27`, `L1 = 19`, `L3 = 6`, `L4 = 4`, `L2 = 3`) và `ket-qua/audit_report_r1.json`.
- **Tổng số hộp sau lượt T (`r1_L*_T.csv`):** `Tran (L1) = 76`, `Sang (L2) = 70`, `Mai (L3) = 97`, `Tien (L4) = 69`, `Trinh (L5) = 74` (tổng `386` hộp; còn `369` hộp sau `K2`).

## Bảng 1 · Mã lỗi × tác giả (`audit_report_r1.json`)

Số chính là lỗi do tác giả (`nguon_loi = T`); số trong ngoặc là tổng dòng audit của phần việc đó gồm cả lỗi kế thừa từ pre-label (`PL`) hoặc `K1`.

| Tác giả (Phần) | `E1` | `E2` | `E3` | `E4` | `E5` | `E6` | `E7` | `E8` | Tổng (`T`) | Tổng dòng phần việc |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `Tran` (`L1`) | 0 | 3 (14) | 0 | 0 | 0 | 0 (5) | 0 | 0 | **3** | `19` *(16 PL, 3 T)* |
| `Sang` (`L2`) | 0 | 0 | 0 | 0 | 0 | 0 (3) | 0 | 0 | **0** | `3` *(2 PL, 1 K1)* |
| `Mai` (`L3`) | 0 | 0 (1) | 0 | 0 | 0 | 2 (5) | 0 | 0 | **2** | `6` *(4 PL, 2 T)* |
| `Tien` (`L4`) | 0 | 1 (2) | 0 | 0 | 2 (2) | 0 | 0 | 0 | **3** | `4` *(1 PL, 3 T)* |
| `Trinh` (`L5`) | 0 (3) | 1 (5) | 2 (2) | 0 | 0 | 0 (5) | 0 (1) | 2 (11) | **5** | `27` *(22 PL, 5 T)* |
| **Tổng** | **0 (3)** | **5 (22)** | **2 (2)** | **0** | **2 (2)** | **2 (18)** | **0 (1)** | **2 (11)** | **13** | **59** |

## Bảng 2 · Lỗi bị bỏ lọt × người kiểm (`K1` bỏ, `K2` mới bắt)

Số liệu khớp trực tiếp `loi_con_ton_sau_k1` trong `ket-qua/audit_report_r1.json` (theo `schedule.csv`); `Gây thêm` đếm các dòng có `nguon_loi = K1`.

| Người kiểm K1 (Kiểm phần) | `E1` | `E2` | `E3` | `E4` | `E5` | `E6` | `E7` | `E8` | Tổng bỏ lọt | Gây thêm (`K1`) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `Sang` (`L1`) | 0 | 6 | 0 | 0 | 0 | 0 | 0 | 0 | **6** | 0 |
| `Mai` (`L2`) | 0 | 0 | 0 | 0 | 0 | 1 *(PL #18327)* | 0 | 0 | **1** | 1 *(#18527 xóa nhầm, K2 khôi phục)* |
| `Tien` (`L3`) | 0 | 1 | 0 | 0 | 0 | 5 | 0 | 0 | **6** | 0 |
| `Trinh` (`L4`) | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | **2** | 0 |
| `Tran` (`L5`) | 3 | 5 | 1 | 0 | 0 | 5 | 1 | 11 | **26** | 0 |
| **Tổng** | **3** | **12** | **1** | **0** | **2** | **11** | **1** | **11** | **41** | **1** |

## Mỗi người một điểm yếu, một chỉ số chuẩn V1 → Mục tiêu V2 (cùng đơn vị)

Mỗi thành viên dùng **cùng một thước đo định lượng** (`lỗi / 10 hộp`) để đối chiếu trực tiếp ở `member_report_v1.md`.

| Thành viên | Điểm yếu có số liệu ở Vòng 1 | Hành động đo được ở Vòng 2 | Chỉ số đo chính (`v1` → `mục tiêu v2`) |
| --- | --- | --- | --- |
| `Tran` (`TV1`) | Khi làm `K1` ở `L5` bỏ lọt `26/74` hộp (`3.51` lỗi / 10 hộp), chủ yếu `11` ca `E8` và `5` ca `E2`; tác giả `L1` còn `3` `E2`. | Chạy cổng QC `checks.py` (`R_DAY`, `R_SIZE`) và đối chiếu camera trước khi chốt lượt kiểm `K1` (`L4`). | Lỗi bỏ lọt `K1` / 10 hộp `r*_T`: **`3.51` → `1.00`** |
| `Sang` (`TV2`) | Khi làm `K1` ở `L1` bỏ lọt `6/76` hộp `E2` (`0.79` lỗi / 10 hộp) ở vùng `0.30 < \|dz\| < 0.45 m`. | Chạy `checks.py` (`R_DAY`, `R_SIZE`) trước khi lưu lượt kiểm `K1` (`L5`) để bắt hết các hộp lệch đáy `> 0.30 m`. | Lỗi bỏ lọt `K1` / 10 hộp `r*_T`: **`0.79` → `0.20`** |
| `Mai` (`TV3`) | Khi làm tác giả `T` ở `L3` tạo `2/97` lỗi `E6` (`0.21` lỗi / 10 hộp); đồng thời ở `K1` `L2` xóa nhầm `#18527`. | Soát toàn bộ hộp thưa điểm (`< 12` điểm) qua ảnh camera và `R_GHOST` + `R_PTS` trước khi xuất bản `T`. | Lỗi tác giả `T` (`nguon_loi = T`) trên `L3` / 10 hộp `r*_T`: **`0.21` → `0.00`** |
| `Tien` (`TV4`) | Khi làm tác giả `T` ở `L4` còn `3/69` lỗi `nguon_loi = T` (`2` `E5` + `1` `E2` = `0.43` lỗi / 10 hộp). | Quét cụm điểm `≤ 30 m` bắt `E5` và chạy cổng QC `checks.py` (`R_DAY`, `R_SIZE` Đơn A) trước khi xuất bản `T`. | Lỗi tác giả `T` (`nguon_loi = T`) trên `L4` / 10 hộp `r*_T`: **`0.43` → `0.00`** |
| `Trinh` (`TV5`) | Khi làm tác giả `T` ở `L5` còn `5/74` lỗi `nguon_loi = T` (`2` `E3`, `2` `E8`, `1` `E2` = `0.68` lỗi / 10 hộp). | Kiểm kích thước Đơn A (`R_SIZE`) và đáy `z` (`R_DAY`) bằng `checks.py` + đối chiếu camera `occluded` trước khi xuất `T`. | Lỗi tác giả `T` (`nguon_loi = T`) trên `L5` / 10 hộp `r*_T`: **`0.68` → `0.14`** |

## Lỗi lặp lại cả nhóm → Đề xuất đổi quy tắc đã gửi (`ket-qua/cr_form.csv`)

| Mã lỗi | Số lần (`audit_log_r1.csv`) | Quy tắc liên quan (`v0`) | Mã đề xuất | Trạng thái `cr_form.csv` |
| :---: | :---: | --- | :---: | :---: |
| `E2` | `22` (`14` L1, `5` L5, `2` L4, `1` L3) | `[R-RDN-05]` Đáy chạm mặt đường | `CR-03` | `cho_duyet` |
| `E6` | `18` (`5` L1, `5` L3, `5` L5, `3` L2) | `[R-RDN-03]` Thưa điểm & hộp ma | `CR-02` | `cho_duyet` |
| `E8` | `11` (`11` L5) | `[R-RDN-02]` Thuộc tính `occluded` | `CR-01` | `cho_duyet` |
| `E1` | `3` (`3` L5) | `[R-RDN-04]` Hướng đầu (`yaw`) | `CR-04` | `cho_duyet` |

## Lưu ý

Báo cáo này là phản hồi nghề nghiệp dựa trên số liệu audit nhằm cải thiện quy trình ở Vòng 2, **không dùng để xếp hạng cá nhân**.
