# Guideline v1 · Nhóm Ratdenghi (`K5-L2`)

- **Phiên bản:** `v1` (áp dụng Vòng 2, `SEED = 33`) · **Phụ trách:** Trân (`TV1` · Guideline Owner)
- **Định dạng CVAT:** Cuboid **Shape** thẳng đứng (`rx = ry = 0`), không Track/nội suy, hệ tọa độ `x` trái / `y` sau / `z` lên.

## 1. Năm lớp VF cố định & Bảng 4.3 (mẫu chuẩn, mét · siết theo Đơn A)

| Lớp | Dài `l` (m) | Rộng `w` (m) | Cao `h` (m) | Dung sai kích thước `v1` (Đơn A) |
| --- | :---: | :---: | :---: | :---: |
| `Car` | `3.8–5.3` | `1.7–2.1` | `1.4–2.1` | `± 5%` |
| `Truck` | `2.0–16.0` | `1.5–2.6` | `0.8–4.1` | `± 5%` |
| `Bus` | `10.0–18.5` | `2.5–3.1` | `3.0–3.5` | `± 5%` |
| `Cyclist` | `1.6–3.5` | `0.5–1.5` | `1.4–2.0` | `± 10%` |
| `Pedestrian` | `0.3–0.9` | `0.3–0.9` | `0.9–1.95` | `± 10%` |

## 2. Quy tắc gán & kiểm đo được (`Rule ID`)

- **`[R-RDN-01]` Phạm vi & chế độ (Đơn A):** Chỉ gán và kiểm cuboid có tâm trong bán kính ngang **`≤ 30.0 m`**; mọi cuboid phải ở chế độ **Shape** từng frame (`rx = ry = 0`), không tạo Track. *(Các hộp ngoài `30.0 m` thuộc diện không xét theo Đơn A.)*
- **`[R-RDN-02]` Thuộc tính che khuất (`occluded`):** Bật `occluded = 1` khi vật bị che khuất `≥ 15–20%` diện tích/khung thân trên camera hoặc cụm LiDAR; ngược lại đặt `0`. Giữ đủ kích thước thật theo Bảng 4.3, không cắt ngắn hộp. *(Bổ sung từ `CR-01` khi được duyệt: đối chiếu từng camera với các xe bị che một phần bởi xe khác/cây.)*
- **`[R-RDN-03]` Thưa điểm & hộp ma:** Gán vật khi có `≥ 5` điểm LiDAR trong hộp hoặc thấy rõ vật thật trên camera trong `≤ 30.0 m`. Xóa hộp có `< 5` điểm không thấy trên camera, trùng đất/cây/tường, hộp ngay tâm ego `(0, 0)`, hoặc hộp trùng cùng vật có `BEV-IoU > 0.30`. *(Bổ sung từ `CR-02` khi được duyệt: kiểm ảnh camera với cụm điểm sát dải cây/bụi cây.)*
- **`[R-RDN-04]` Hướng đầu (`yaw`):** Đối chiếu ảnh camera (đèn pha = đầu, đèn hậu = đuôi; xe đỗ quy ước theo đầu xe). Sai lệch phải `≤ 30°`; lệch `30°–90°` tính `E1` (`chinh`), lệch `> 90°` (ngược đầu) tính `E1` (`nang`). *(Bổ sung từ `CR-04` khi được duyệt: với xe bị che khuất, đối chiếu chiều làn đường và camera trước/sau.)*
- **`[R-RDN-05]` Đáy chạm mặt đường, kích thước & tâm:** Hạ nguyên khung ở view **Side** (không kéo riêng cạnh đáy) sao cho `|z_bottom - z_ground| ≤ 0.30 m` (mục tiêu Gold `≤ 0.20 m`); kích thước `l, w, h` nằm trong Bảng 4.3 theo dung sai Đơn A (`± 5%` với Car/Truck/Bus; `± 10%` với Cyclist/Pedestrian); tâm lệch cụm điểm `≤ 0.30 m`. *(Bổ sung từ `CR-03` khi được duyệt: chạy cổng QC `checks.py` trước khi xuất snapshot chuyền lượt.)*
- **`[R-RDN-06]` Ranh giới Car / Truck & Cyclist:** Phân biệt xe gia đình không thùng (`Car`) với bán tải/van hàng (`Truck`) dựa vào thùng hở/khoang hàng; xe đạp/xe máy không có người điều khiển không gán `Cyclist`.

## 3. Bảng mã lỗi chuẩn (`E1`–`E8`)

| Mã | Tên lỗi | Tiêu chí nhận ra (đo được) | Mức mặc định |
| :---: | --- | --- | :---: |
| `E1` | Sai hướng | Ngược đầu lệch `> 90°` (`nang`); lệch `30°–90°` (`chinh`) | `nang` / `chinh` |
| `E2` | Sai đáy `z` | Đáy hở hoặc chìm `> 0.30 m` so với mặt đường `z_ground` | `chinh` |
| `E3` | Sai kích thước | `l`, `w` hoặc `h` ngoài Bảng 4.3 `± 5%` (`Car/Truck/Bus`) hoặc `± 10%` (`Cyclist/Pedestrian`) | `chinh` |
| `E4` | Sai lớp | Nhầm `Pedestrian ↔ Cyclist` (`nang`); nhầm `Car/Truck/Bus` (`chinh`) | `nang` / `chinh` |
| `E5` | Thiếu vật | Vật đủ điểm hoặc rõ trên camera thiếu hộp trong `≤ 30 m` (`nang`) | `nang` |
| `E6` | Hộp ma | `< 5` điểm không có vật thật, trùng mặt đất/cây/tường, hộp ego `(0,0)` hoặc hộp trùng | `chinh` |
| `E7` | Lệch tâm | Kiểm mắt: tâm lệch `> 0.30 m` khỏi cụm điểm (Gold: `BEV-IoU ∈ [0.50, 0.70)`) | `chinh` |
| `E8` | Sai `occluded` | Đặt `0/1` sai quy tắc che khuất `≥ 15–20%` | `nhe` |

## 4. Changelog `v0 → v1`

| Mục | Nguồn | Nội dung thay đổi | Trạng thái |
| --- | --- | --- | --- |
| Phạm vi `≤ 30.0 m` | Đơn A (Khách hàng / Coach) | Thu hẹp bán kính gán & kiểm từ `≤ 50.0 m` xuống `≤ 30.0 m` ở `[R-RDN-01]` và `E5` | Đã áp dụng theo Đơn A |
| Siết kích thước `±5% / ±10%` | Đơn A (Khách hàng / Coach) | Giảm dung sai từ `±15%` xuống `±5%` (`Car/Truck/Bus`) và `±10%` (`Cyclist/Pedestrian`) ở `[R-RDN-05]` và `E3` | Đã áp dụng theo Đơn A |
| `CR-01` (`[R-RDN-02]`) | `cr_form.csv` (`Tran`) | Bắt buộc đối chiếu camera để gán `occluded=1` (từ 11 ca `E8` tồn sau K1 ở L5) | Chờ Coach duyệt (`cho_duyet` → chỉ áp dụng chính thức khi `da_duyet`) |
| `CR-02` (`[R-RDN-03]`) | `cr_form.csv` (`Tran`) | Bắt buộc kiểm camera với cụm cây/bụi cây & xóa hộp tâm ego `(0,0)` | Chờ Coach duyệt (`cho_duyet` → chỉ áp dụng chính thức khi `da_duyet`) |
| `CR-03` (`[R-RDN-05]`) | `cr_form.csv` (`Tran`) | Bắt buộc chạy cổng QC `checks.py` (`R_DAY`) trước khi xuất snapshot chuyền lượt | Chờ Coach duyệt (`cho_duyet` → chỉ áp dụng chính thức khi `da_duyet`) |
| `CR-04` (`[R-RDN-04]`) | `cr_form.csv` (`Tran`) | Đối chiếu chiều làn & camera trước/sau với xe bị che khi chốt `yaw` | Chờ Coach duyệt (`cho_duyet` → chỉ áp dụng chính thức khi `da_duyet`) |
