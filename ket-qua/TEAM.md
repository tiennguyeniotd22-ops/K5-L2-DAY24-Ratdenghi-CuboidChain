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
| Mai | Làm T L3 (s03f11/18/22/32/49/59, 97→89 hộp ở V1), kiểm K1 L2 và tổng hợp audit_log_r1.csv, flags_eval_r1.csv cho nhóm. | Đối chiếu điểm LiDAR & ảnh camera cho mọi hộp <12 điểm để giảm E6 (từ 2 ca T xuống 0) và kiểm chặt đáy E2 + Đơn A bằng checks.py trước khi chốt bản. |
| Tien | Làm T L4 (Task 37: 73→71 hộp V1, 70 hộp V2), kiểm K1 L3 (6 ca) & K2 L2 (2 ca), nâng cấp checks.py (R_GHOST + Đơn A + giảm báo nhầm R_CENTER_OFFSET) và phụ trách QC 5. | Quét cụm điểm ≤ 30 m bắt E5 và chạy cổng QC checks.py (R_DAY, R_SIZE Đơn A, R_GHOST) trước khi lưu để giữ E2+E5 tác giả = 0 và giảm bỏ lọt K1 ≤ 0.25/10 hộp. |
| Trinh | Điều phối lịch chuyền (schedule.csv, schedule_r2.csv) & Git nhóm; làm T L5 (V1 74→69 hộp; V2 r2_L5_T.csv đã sửa sạch 8 ca kích thước Đơn A về 70 hộp). | Dùng checks.py (R_DAY, R_SIZE) kiểm đáy z và kích thước Đơn A trước khi lưu bản T để giảm lỗi tác giả trên L5 và kiểm sót khi làm K1 trên L3. |

> **Ghi chú minh bạch tiến độ cuối giờ (10/12 · 23:20–23:55 UTC+7):** Tác giả các phần việc L1–L5 đã hoàn thành bản T/V1 (`r2_L4_T.csv` của Tien, `r2_L5_T.csv` của Trinh) trước khi nghỉ; các lượt kiểm K1/K2 còn lại, chạy `checks.py`, tổng hợp `audit_log_r2.csv`, nghiệm thu QC 5 (`seed = 33`), cập nhật báo cáo và tạo `present.pdf` được QA Lead (`Tien`) hoàn tất thay nhóm trước hạn nộp 23:59 để đảm bảo hồ sơ nhóm đầy đủ và khớp số liệu thật.
