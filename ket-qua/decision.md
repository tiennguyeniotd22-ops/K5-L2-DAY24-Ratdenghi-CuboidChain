# Quyết định QC 5 · Nhóm Ratdenghi (K5-L2)

- **Quyết định**: **Release**
- **Lý do**: Đủ mẫu và độ phủ, không có lỗi nặng hoặc ca chờ, tỷ lệ lỗi chính trong mẫu ≤5%.
- **Mã lô & nhóm**: Ratdenghi · K5-L2 · Day24
- **Task/job & manifest**: schedule_r2.csv (L1..L5, 30 frames)
- **Mốc commit / hash bộ snapshot v1**: sha256-locked-v1:7eb6a65e5809f2d9 (r2_L1..L5_K2.csv)
- **Phiên bản guideline**: guideline_v1.md (Đơn A)
- **Người ký (QA Lead)**: Tien (TV4 · QA Lead)
- **Seed bốc mẫu**: `33`

## Tổng hợp mẫu cuboid (`qc5.csv`)
- Tổng số cuboid duy nhất trong 50 m đã kiểm: **60** (phần việc ít nhất `minPart = 12`; phân bổ: L1=12, L2=12, L3=12, L4=12, L5=12)
- Cuboid trong frame bẫy: **19**
- Độ phủ Truck/Bus và dải >30–50 m: **yes**
- Lỗi nặng: **0** | Lỗi chính: **0/60** (**0.00%**, Wilson 95% CI: **0.0–6.0%**) | Lỗi nhẹ: **0** | Chờ phân xử: **0**

## Tổng hợp quét frame E5 (`qc5-frames.csv`)
- Tổng frame trong lô: **30** | Frame dự kiến quét: **5** | Frame đã quét: **5** | Đủ ≥1 frame/phần việc: **yes**
- Frame có E5 xác minh: **0/5** (E5 nặng ≤30 m: **0**, E5 chính >30–50 m: **0**, chờ phân xử: **0**)
