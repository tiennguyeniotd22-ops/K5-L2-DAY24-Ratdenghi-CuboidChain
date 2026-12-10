# TEAM · Day 24

- Mã nhóm: Ratdenghi
- Lớp: K5-L2

Dùng bí danh hoặc mã vai. Điền lịch theo từng vòng. T là tác giả, K1 và K2 là hai người kiểm khác nhau.

| Phần việc | T | K1 vòng 1 | K2 vòng 1 | K1 vòng 2 | K2 vòng 2 |
| --- | --- | --- | --- | --- | --- |
| L1 | Tran | Sang | Mai | Mai | Sang |
| L2 | Sang | Mai | Tien | Tien | Mai |
| L3 | Mai | Tien | Trinh | Trinh | Tien |
| L4 | Tien | Trinh | Tran | Tran | Trinh |
| L5 | Trinh | Tran | Sang | Sang | Tran |

| Trách nhiệm | Thành viên |
| --- | --- |
| Guideline và mã lỗi | Tran |
| Gom audit và snapshot | Mai (audit), Trinh (kiểm tên snapshot) |
| Sprint script | Sang |
| Nghiệm thu QC 5 | Tien |
| Điều phối, lịch chuyền và Git | Trinh |

Mỗi người ghi một việc đã làm và một thay đổi sẽ thử ở vòng 2. Đưa phần tự đánh giá và số liệu vào báo cáo riêng của nhóm.

| Thành viên | Việc đã làm | Thay đổi sẽ thử ở vòng 2 |
| --- | --- | --- |
| Tran | Soan guideline_v0.md; lam T L1 (Task 18: giu 76/209 hop, chi phi sua 44.5, tiet kiem 41.4%); kiem K2 L4 (2 ca E5) va K1 L5. | Chay cong QC checks.py (R_DAY, R_SIZE) truoc khi chuyen luot va doi chieu camera cho moi hop nghi ngo E6/E8 de giam loi day E2 va occluded E8. |
| Sang | Làm T L2 (s02f12/s02f17/s02f22/s02f26/s02f45/s02f52), fix 4 cuboid bị nghiêng (rx/ry!=0), rà frame L2 và xuất snapshot r0/r1_T; chuẩn bị checks.py (thêm luật overlap/center/heading). | Chạy checks.py + script_eval trên snapshot T/K1, dùng danh sách cờ để rà lại đáy/kích thước/hướng trước khi lưu và ghi rõ cờ đã xử lý. |
| Mai | | |
| Tien | Làm T L4 (Task 37: 73→71 hộp, chi phí sửa 8.8, tiết kiệm 87.6%); kiểm K1 L3 (6 ca) & K2 L2 (2 ca); thêm rule_ghost (R_GHOST) vào checks.py và chuẩn bị QC 5. | Quét cụm điểm ≤ 30 m bắt E5 và chạy cổng QC checks.py (R_DAY, R_GHOST) trước khi lưu để giảm E5 (2 ca) và E2 (1 ca) trên L4 về 0, giảm bỏ lọt K1 xuống ≤ 0.25/10 hộp. |
| Trinh | | |
