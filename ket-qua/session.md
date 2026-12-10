# Session · Day 24 · CuboidChain

- Mã nhóm: Ratdenghi
- Lớp: K5-L2
- Ngày lab: 2026-12-10
- Số thành viên: 5 (N = 5, 6·N = 30 frame)

## Gói frame

- SEED: 33
- Nguồn danh sách: nhóm tự chọn (Coach cho phép), lưu tại `local/frames.txt` (không commit)
- Quy tắc chọn: phần việc L<n> lấy 6 frame ngẫu nhiên trong `sequence_0<n>` bằng `random.Random(33)`, hai frame cách nhau ≥ 4, bỏ các frame thưa trong `SPARSE_FRAMES` của `scripts/vf_common.py`, đánh số `f00`–`f59` theo thứ tự thời gian của tệp LiDAR
- SHA256 danh sách frame (in trên stderr của `session.py`): `ba637a8577a04264f557687bbfef847abbe7c8d73f4bec429dab29dfcb8d3b97`
- Thay đổi ở L4 (10/12/2026): bộ ban đầu là `s04f02 s04f32 s04f37 s04f42 s04f48 s04f55`. Tien đã gán nhãn và xuất snapshot vòng 1 trên `s04f23 s04f37 s04f41 s04f48 s04f55 s04f59` (bộ frame cũ, trước khi nhóm đổi danh sách), nên lịch L4 được sửa theo các frame đã làm thật. SHA256 trước khi sửa: `68056d1c15cb965094f1a5afad127c281ce5f9888d3d51d3fce59453c5a399a4`

| Phần việc | Frame |
| --- | --- |
| L1 | s01f03 s01f07 s01f15 s01f20 s01f44 s01f49 |
| L2 | s02f12 s02f17 s02f22 s02f26 s02f45 s02f52 |
| L3 | s03f11 s03f18 s03f22 s03f32 s03f49 s03f59 |
| L4 | s04f23 s04f37 s04f41 s04f48 s04f55 s04f59 |
| L5 | s05f00 s05f05 s05f14 s05f30 s05f40 s05f48 |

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
| L1 | Tran | 18 |
| L2 | Sang | 21 |
| L3 | Mai | 20 |
| L4 | Tien | 37 |
| L5 | Trinh | 32 |
