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
| Guideline và mã lỗi | Tran (TV1 · Guideline Owner — `guideline_v0.md`, `guideline_v1.md`, `cr_form.csv`) |
| Sprint script | Sang (TV2 · Script Lead — `checks.py`, `script_eval_r1/r2.json`, `flags_eval_r1/r2.csv`, `script_report.md`) |
| Gom audit và báo cáo thành viên | Mai (TV3 · Audit Lead — `audit_log_r1/r2.csv`, `audit_report_r1/r2.json`, `member_report_v0/v1.md`) |
| Nghiệm thu QC 5 và đối chiếu Gold | Tien (TV4 · QA Lead — `qc5.csv`, `qc5-frames.csv`, `decision.md`, `gold_report.md`) |
| Điều phối, lịch chuyền, snapshot, slide và Git | Trinh (TV5 · Ops / Coordinator & Git Lead — `session.md`, `TEAM.md`, `schedule.csv`, `schedule_r2.csv`, `snapshots/*.csv`, `present.pdf`) |

Mỗi người ghi một việc đã làm và một thay đổi sẽ thử ở vòng 2. Đưa phần tự đánh giá và số liệu vào báo cáo riêng của nhóm.

| Thành viên | Việc đã làm | Thay đổi sẽ thử ở vòng 2 |
| --- | --- | --- |
| Tran | Soạn `guideline_v0.md`, `guideline_v1.md` (Đơn A) và tổng hợp `cr_form.csv`; làm T L1 (Task 18: giữ 76/209 hộp ở V1, 71 hộp V2); kiểm K1 L5 & K2 L4 (V1), K1 L4 & K2 L5 (V2). | Chạy cổng QC `checks.py` (`R_DAY`, `R_SIZE`) trước khi chuyển lượt và đối chiếu camera cho mọi hộp nghi ngờ E6/E8 để giảm lỗi đáy E2 và `occluded` E8. |
| Sang | Phụ trách Script Lead (`checks.py` 7 luật + Đơn A, `script_eval_r1/r2.json`, `flags_eval_r1/r2.csv`, `script_report.md`); làm T L2 (Task 21: 70→69 hộp V1/V2, sửa 4 cuboid nghiêng `rx/ry!=0`); kiểm K1 L1 & K2 L5 (V1), K1 L5 & K2 L1 (V2). | Chạy `checks.py` + `script_eval` trên snapshot T/K1, dùng danh sách cờ để rà lại đáy/kích thước/hướng trước khi lưu và ghi rõ cờ đã xử lý. |
| Mai | Phụ trách Audit Lead (`audit_log_r1/r2.csv`, `audit_report_r1/r2.json`, `member_report_v0/v1.md`); làm T L3 (Task 20: 97→89 hộp V1, 88 hộp V2); kiểm K1 L2 & K2 L1 (V1), K1 L1 & K2 L2 (V2). | Đối chiếu điểm LiDAR & ảnh camera cho mọi hộp `<12` điểm để giảm E6 (từ 2 ca T xuống 0) và kiểm chặt đáy E2 + Đơn A bằng `checks.py` trước khi chốt bản. |
| Tien | Phụ trách QA Lead (khóa snapshot v1, nghiệm thu QC 5 `seed = 33`, `qc5.csv`, `qc5-frames.csv`, `decision.md`, `gold_report.md`); làm T L4 (Task 37: 73→71 hộp V1, 70 hộp V2); kiểm K1 L3 & K2 L2 (V1), K1 L2 & K2 L3 (V2); đóng góp luật `rule_ghost` trong sprint T4. | Quét cụm điểm `≤ 30 m` bắt E5 và chạy cổng QC `checks.py` (`R_DAY`, `R_SIZE` Đơn A, `R_GHOST`) trước khi lưu để giữ E2+E5 tác giả = 0 và giảm bỏ lọt K1 `≤ 0.25/10` hộp. |
| Trinh | Phụ trách Ops & Git Lead (`session.md`, `TEAM.md`, `schedule.csv`, `schedule_r2.csv`, kiểm đủ 35 snapshot `snapshots/*.csv`, tổng hợp `present.pdf`, kiểm `labkit` & soát Git); làm T L5 (Task 32: 74→69 hộp V1, 70 hộp V2); kiểm K1 L4 & K2 L3 (V1), K1 L3 & K2 L4 (V2). | Dùng `checks.py` (`R_DAY`, `R_SIZE`) kiểm đáy `z` và kích thước Đơn A trước khi lưu bản T để giảm lỗi tác giả trên L5 và kiểm sót khi làm K1 trên L3. |

> **Phân công hoàn tất hồ sơ theo 5 vai cố định:** Cả 5 thành viên (`Tran`, `Sang`, `Mai`, `Tien`, `Trinh`) thực hiện đủ 3 lượt `T → K1 → K2` ở cả Vòng 1 (`schedule.csv`) và Vòng 2 (`schedule_r2.csv`, đổi chỗ `K1 ↔ K2`). Sản phẩm chuyên trách được bàn giao đúng 5 vai cố định: `Tran` (Guideline Owner: `guideline_v0/v1.md`, `cr_form.csv`), `Sang` (Script Lead: `checks.py`, `script_eval_r1/r2.json`, `flags_eval_r1/r2.csv`, `script_report.md`), `Mai` (Audit Lead: `audit_log_r1/r2.csv`, `audit_report_r1/r2.json`, `member_report_v0/v1.md`), `Tien` (QA Lead: khóa snapshot v1, QC 5 `seed = 33`, `qc5.csv`, `qc5-frames.csv`, `decision.md`, `gold_report.md`), `Trinh` (Ops & Git Lead: `session.md`, `TEAM.md`, `schedule*.csv`, kiểm tên `snapshots/*.csv`, `present.pdf`, `labkit` và soát Git trước khi nộp).
