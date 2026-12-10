# Script report (vòng 1)

## Phạm vi đo
- Chạy: script_eval.py round 1 trên schedule_L2L4.csv (L2, L4) vì chỉ có 1_L2_T/K1 và 1_L4_T/K1.
- Snapshot đã chạy: 1_L2_T.csv, r1_L2_K1.csv, r1_L4_T.csv, r1_L4_K1.csv.
- Audit dùng: ket-qua/audit_log_r1.csv (7 dòng; 4 dòng có box_id so được; 2 dòng E5 thiếu box_id và 1 dòng E6 (#18527 khôi phục, không còn trong snapshot K1) nằm ngoài mẫu so khớp, udit_ngoai_mau={E5:2,E6:1}).

## Kết quả (từ script_eval_r1.json)
- Tổng: audit_so_duoc=4, co=252, khop=2, recall=0.5, precision_toi_thieu=0.008.
- Theo mã lỗi:
  - E2: audit=2, co=11, khop=2, recall=1.0, precision_toi_thieu=0.182 (R_DAY bắt đúng 2 ca đáy cao ở L4).
  - E6: audit=2, co=0, khop=0, recall=0.0, precision_toi_thieu=null (2 ca xóa hộp ma ở L2 do K1/K2 ghi; luật điểm<5 không bắt được 2 hộp này).
  - E3: audit=0, co=8, recall/khop không có mẫu audit; precision_toi_thieu=0.0 (cờ chưa được audit xác nhận).
  - E7: audit=0, co=233, precision_toi_thieu=0.0 (R_CENTER_OFFSET quá nhạy, nhiều cờ).
- Theo luật: R_DAY co=11 khop=2 (0.182); R_SIZE co=8 khop=0; R_CENTER_OFFSET co=233 khop=0.

## Nhận xét
- Cờ đúng (theo audit): R_DAY khớp 2/2 lỗi E2 đã audit ở L4 (đáy lệch >0.3m).
- Cờ nhầm/ chưa xác nhận: R_CENTER_OFFSET sinh 233 cờ, chưa có audit khớp -> cần mở bằng ev_viz.py trước khi kết luận cờ nhầm; hiện là cận dưới precision.
- Bỏ sót: E6 recall=0 (2/2 ca audit L2 không bị luật R_PTS bắt) — cần luật E6 mạnh hơn (ít điểm + gần mặt đất/hộp trùng/cảnh xa) hoặc ngưỡng phù hợp.
- Hạn chế đo: chưa có audit/snapshot vòng 1 của L1/L3/L5; E5 không có box_id nên không nằm trong mẫu recall tự động.

## Vòng 2
- Chưa chạy (chưa có udit_log_r2.csv, schedule_r2.csv, snapshot 2_*_T/K1). Cần bổ sung rồi chạy script_eval.py --round 2 để có script_eval_r2.json và lags_eval_r2.csv.
