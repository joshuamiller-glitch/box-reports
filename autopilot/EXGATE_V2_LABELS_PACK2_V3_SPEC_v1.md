# EXGATE V2 pack-2 labels v3 (ladder columns) and per-fold labels v1

Files (serverC, /mnt/l2/l2vast/_exgate_v157/; lead box /mnt/l2 is 100% full so not copied):
- V2_LABELS_PACK2_{ASIA,NYPM,NYAM,LONDON}_v3.parquet = the _v2 file plus two columns, `ladder_q`, `v_sell_ladder`. All other columns unchanged.
- V2_PERFOLD_LABELS_{ASIA,NYPM,NYAM,LONDON}_v1.parquet, PERFOLD_THRESHOLDS_EXGATE_v1.csv (copy in outputs/).

## Which arithmetic each column uses
- `v_sell_third`, `v_sell_half`, `v_sell_two_thirds` (pack 1 and pack 2): ENGINE open-lot arithmetic (fp3o): sell_third = max(1,min(open-1,int(open/3))), half = max(1,int(open/2)), two_thirds = max(1,min(open-1,int(open*2/3))), on lots OPEN at that row.
- `ladder_q` = max(1, min(open-1, q0//3)) where q0 = INITIAL lots; 0 when open < 2 (never the last lot).
- `v_sell_ladder` = ladder_q lots x 20 $/pt x side x (fill price - bare exit price); NaN when ladder_q = 0. This is the value of ONE ladder sale at that row, in the pack-2 history state (lots open as they are after earlier actions). On the first ladder sale of a bare trade (open = initial) ladder_q equals the third-sale q only when int(initial/3) = int(open/3), which is true then; later (second sale) open is smaller so ladder_q differs from sell_third.
- Engine proof (fp3p, actions ladder_pay / ladder_protect, once each): initial 9: 9->6, 6->3; 8: 8->6, 6->4; 5: 5->4, 4->3; 3: 3->2, 2->1; 2: 2->1 only (cap blocks second sale). Arithmetic table (not in the Sept sample): 7: 7->5, 5->3 ... q=2 then 2; 4: q=1 then 1.
- Calibration: engine ~ 1.00 x tape - $30..45 per act (EXGATE_V2_ACT_COST_v1.csv); labels are hindsight, no costs applied.

## Per-fold re-cut
Folds = ET entry calendar month index among 29 months mod 5 (as EX-LON / EX-NYPM). Thresholds and m_hat for fold k use only the other four folds' rows. Extra row `fwd_2026H2` trains on rows before 2026-07.
Result (PERFOLD_THRESHOLDS): C1 p75 and C2 p75/p90 move by 0-2 units across folds (NYPM C2 p75 17-18, NYAM 21-22, Asia fixed 4/7), so per-fold thresholds are close to pooled; the forward-chained row differs by 1 unit at most. Per-bucket m_hat means move up to 0.1 R in London (fold 3: bucket max 0.17 vs 1.0 in others: one London bucket is populated by fold-3 months only), so use the per-fold `m_hat_fold` column rather than pooled m_hat. Columns in the per-fold files: fold, c1_imb_above_p75_fold, c2_fold, c2_p75_fold, m_hat_fold, v_rest_absdev_fold.
Note: month = entry ET month for all sessions (EX-NYPM stated this; EX-LON's definition for Asia/London not confirmed).
Pack-page line: "label thresholds pooled over the history (not per fold): drift table LABEL_THRESHOLD_DRIFT_BY_QUARTER_EXGATE_v1.csv; per-fold alternative PERFOLD_THRESHOLDS_EXGATE_v1.csv".

CORRECTION 2026-12-14: Asia and London per-fold files re-cut with EX-LON fold (secin_meta_AW/LW, night label) as V2_PERFOLD_LABELS_{ASIA,LONDON}_v2.parquet and PERFOLD_THRESHOLDS_EXGATE_v2_ASIA_LONDON.csv; 0 unmatched rows. The _v1 Asia/London per-fold files use the ET entry month and should not be used with EX-LON folds. NYPM/NYAM _v1 unchanged.
