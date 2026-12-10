# Session · Day 24 · CuboidChain

- Mã nhóm: Ratdenghi
- Lớp: K5-L2
- Ngày lab: 2026-12-10
- Số thành viên: 5 (N = 5, 6·N = 30 frame)

## Gói frame

- SEED: 33
- Nguồn danh sách: nhóm tự chọn (Coach cho phép), lưu tại `local/frames.txt` (không commit)
- Quy tắc chọn: phần việc L<n> lấy 6 frame ngẫu nhiên trong `sequence_0<n>` bằng `random.Random(33)`, hai frame cách nhau ≥ 4, đánh số `f00`–`f59` theo thứ tự thời gian của tệp LiDAR
- SHA256 danh sách frame (in trên stderr của `session.py`): `a5525bd699e9ea9426b889b154e6dfe2df563c4f48259df717af17912eab448e`

| Phần việc | Frame |
| --- | --- |
| L1 | s01f04 s01f19 s01f26 s01f33 s01f40 s01f57 |
| L2 | s02f03 s02f07 s02f15 s02f35 s02f43 s02f48 |
| L3 | s03f03 s03f12 s03f17 s03f22 s03f26 s03f55 |
| L4 | s04f23 s04f37 s04f41 s04f48 s04f55 s04f59 |
| L5 | s05f00 s05f05 s05f14 s05f30 s05f46 s05f57 |

## Thành viên và vai cố định

Bí danh dùng thống nhất trong lịch và nhật ký (không dấu, cùng thứ tự ở cả hai vòng): `Tran Sang Mai Tien Trinh`.

| Số | Bí danh | Vai cố định |
| --- | --- | --- |
| 1 | Tran | Guideline Owner |
| 2 | Sang | Script Lead |
| 3 | Mai | Audit Lead |
| 4 | Tien | QA Lead |
| 5 | Trinh | Ops / Coordinator & Git Lead |

## Lịch chuyền

- Vòng 1: `python scripts/session.py local/frames.txt Tran Sang Mai Tien Trinh --out ket-qua/schedule.csv` (K1 = người kế tiếp, K2 = người sau đó)
- Vòng 2: `python scripts/session.py local/frames.txt Tran Sang Mai Tien Trinh --round 2 --out ket-qua/schedule_r2.csv` (giữ T và frame, đổi K1 ↔ K2)

## Task CVAT

| Phần việc | Máy tác giả | Task ID |
| --- | --- | --- |
| L1 | Tran | |
| L2 | Sang | |
| L3 | Mai | |
| L4 | Tien | |
| L5 | Trinh | |
