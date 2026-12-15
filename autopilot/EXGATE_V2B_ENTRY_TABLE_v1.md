# EXGATE_V2B_ENTRY_TABLE_v1 (EX-GATE; relay order 1030Z, V2b entry sizing: labels and inputs at the signal second; research only; no dollars, no R, no pack)
Files (serverC /mnt/l2/l2vast/_exgate_v157/; not on box 1): EXGATE_V2B_ENTRY_TABLE_{ASIA,LONDON,NYPM,NYAM}_v1.parquet. Builder /mnt/l2/l2vast/_fwd1207/entry_table.py (about 25 s per session). ONE ROW PER BARE TRADE (the V2 bare replay, K15 cell with the fixed rules removed; the same trades as V2_TRADE_OUTCOMES): Asia 7,147, London 2,854, NY PM 2,681, NY AM 4,394.
## Keys and identity
session, book (display name as in the V2 files), entry_ns, sig_ns (the signal time, ns; every input is read strictly before it), side (+1 / -1), month (ET entry month), trading_day, hour_et, minute_et, weekday, risk0_pts (the original stop distance), target_pts, target_R (NaN = no target).
## The four labels (bare replay, the exit price counted as a final row; V2_TRADE_OUTCOMES)
lab_full_stop = the trade ends at the original stop (exit class Stop); lab_straight_stop = ends at the stop AND its best open result never reached +0.2 R; lab_half_target = reached 0.5 of its Target (reached_half_level; NaN where there is no target); lab_target = the Target filled (exit class Target; NaN where there is no target). Also carried for the read-out (NOT inputs): exit_class, best_R, bare_R.
## Folds and splits
fold_month = month index (2024-07 = 0, 2025-11 absent) mod 5 of the ENTRY ET month (EX-NYPM's definition; entries of the last June night take their night-label month); fold_exlon = EX-LON's session-night fold (Asia, London only; NaN for NY); bydate_test = 0 / 1: the chronological 60 / 40 split of the session's trades by entry time, the first 60% = 0 (train), the last 40% = 1 (test); the split dates are in the counts below (Asia 2026-03-30, London 2026-03-03, NY PM 2025-12-16, NY AM 2026-02-19). roll_day = trades on a roll day (flagged, not dropped: drop them in the fit as in V2).
## Input columns: all known at or before the signal second (max timestamp offset per group is in the checks below; every offset is <= 0)
1. FIXED SIZER'S OWN INPUTS (the committee's competitors' inputs, as in EX-NYPM's parity script walkback_parity_audit_msize_wops.py): S1_er20 (Kaufman efficiency ratio over 20 five-minute NQ closes ending before the signal), S2_range2R (range of the last two completed 1-minute bars / R), S3_sess_min (minutes since the session open: Asia 18:00 ET, London 02:00, NY AM 08:30, NY PM 12:00), S6_flow30, S7_flow60, S8_flow300 (side-signed aggressor volume imbalance of the NQ prints in the 30 / 60 / 300 s before sig_ns, from the print tape: exact), S9_volrate (volume rate of the last 60 s over the last 1,800 s, capped at 10).
2. DESK STATE (DS_n_before, DS_stops_before, DS_min_since_stop, DS_pnl_before_R, DS_open_same, DS_open_opp, DS_max_ts_offset_s): computed from the BARE REPLAY'S earlier trades of the same trading day of the session. Guard: only trades ENTERED before sig_ns count; a trade's stop / result counts only if it had EXITED at or before sig_ns (its exit time is used only for that test, never its later path); open_same / open_opp = earlier trades still open at the signal (entered before it, exit time after it: a status known at the signal). Nothing from this trade's own replay. It is an approximation of the live desk state (the live desk runs under the live management, the bare replay under no rules).
3. RANGE STATE (lv_d_pdh, lv_d_pdl, lv_d_pdc, lv_d_onh, lv_d_onl, lv_d_vwap, lv_d_rth_hi, lv_d_rth_lo, lv_roll from the levels feed; rg_used_pts, rg_t_in_sess_s, rg_ratioU, rg_ratioB from the range feed): the last feed row at or before sig_s - 1. lv_last_row_s and rg_last_row_s are the row times used.
4. LAST 300 s OF NQ TAPE before the signal (per-second tables, seconds sig_s - 300 .. sig_s - 1; bucket end labels): tape30_signed, tape60_signed, tape300_signed (side-signed aggressor volume imbalance), tape300_vol, tape300_nprints, tape300_big20_share, tape300_big5_share (volume in prints of 20 / 5 or more contracts), tape300_sweep_adv, tape300_sweep_fav (sweeps against / for the side), tape_volrate_60_1800, mid_ret30_R, mid_ret60_R, mid_ret300_R (side-signed mid return in R), mid_range300_R, mid_sd1s300_R.
5. BOOK AND CROSS AT sig_s - 1: bk_imb1, bk_imb5, bk_imb10, bk_spread_tk, bk_pull5 (NaN when the book is stale: more than 5 s); xm_es_z30, xm_es_z120, xm_since_es, xm_rty_z30, xm_rty_z120, xm_since_rty, xm_nq_z30 (as the V2 cross inputs; NaN when stale).
6. AUDIT COLUMNS (not features): max_second_used, max_bar_end_s, max_print_ts_ns, lv_last_row_s, rg_last_row_s, DS_max_ts_offset_s, inputs_ok (1 when the per-second window exists).
## REFERENCE ONLY columns (the lead's guard 2; NOT inputs for the members)
ref_lots_entry (the entry lots after the fixed sizer chain: ER / choppy sizers, pair half, risk gates) and ref_mlog_* (book7, mLOT, mSIGQ, mREG, lots_in, lots_out, atr_rel, dA: the choppy-market sizer's own log row, joined on the signal second when unique). They are the fixed-rule sizer's OUTPUT at entry and are there as the COMPARISON row (what the fixed sizer did on the same trade): the log row was written by the engine with whatever the sizer used at the signal and I cannot see its inputs, so no member may train on them. The K15 base cells run the sizer neutral (thr 0.0, lo = hi = 1.0), so ref_lots_entry mainly carries the pair-half and gate sizing.
## Leak guards (printed by the builder; all passed)
(1) every desk / range state column is the state known at the signal (above); nothing from this trade's own path after the fill. (2) the sizer's own lots / mlog fields are labelled ref_ and are comparison only. (3) per-column max timestamp offsets are below. (4) no label-derived column among the inputs (the labels and exit_class / best_R / bare_R are separate, listed above as not inputs).
## Counts, base rates and checks per session
fold_month still NaN: 0 rows whose entry month is outside 2024-07..2026-12 (filled from the night label where available)
fold_month still NaN: 0 rows whose entry month is outside 2024-07..2026-12 (filled from the night label where available)
fold_month still NaN: 0 rows whose entry month is outside 2024-07..2026-12 (filled from the night label where available)
fold_month still NaN: 0 rows whose entry month is outside 2024-07..2026-12 (filled from the night label where available)

## ASIA: 7147 rows, 94 columns; months 202406 .. 202612; by-date split (60/40 chronological): test = entry on or after 2026-03-30 (4288 train rows / 2859 test rows); roll-day rows flagged: 53; folds: fold_month counts {0.0: 1300, 1.0: 1482, 2.0: 1607, 3.0: 1445, 4.0: 1313}; fold_exlon counts {0: 1302, 1: 1499, 2: 1574, 3: 1462, 4: 1310}
Labels (finite counts / base rate; all rows | by-date train | by-date test | last six months entry >= 2026-07):
| question | finite rows | base rate all | train | test | last six months |
|---|---|---|---|---|---|
| lab_full_stop | 7147 | 0.250 | 0.193 | 0.336 | 0.355 |
| lab_straight_stop | 7147 | 0.096 | 0.079 | 0.121 | 0.135 |
| lab_half_target | 6075 | 0.486 | 0.431 | 0.565 | 0.560 |
| lab_target | 6075 | 0.175 | 0.136 | 0.232 | 0.229 |
Base rates per book and side (n >= 30 rows): full stop / straight-to-stop / half target / target
| book | side | n | full stop | straight-to-stop | reaches 0.5 target | reaches target |
|---|---|---|---|---|---|---|
| AS-FADE | -1 | 1115 | 0.215 | 0.100 | 0.576 | 0.166 |
| AS-FADE | +1 | 1069 | 0.239 | 0.109 | 0.576 | 0.164 |
| AS-PNF | -1 | 526 | 0.300 | 0.093 | nan | nan |
| AS-PNF | +1 | 546 | 0.244 | 0.088 | nan | nan |
| AS-RSI | -1 | 217 | 0.161 | 0.065 | 0.581 | 0.175 |
| AS-RSI | +1 | 285 | 0.077 | 0.049 | 0.505 | 0.102 |
| KO-FADE | -1 | 182 | 0.220 | 0.082 | 0.302 | 0.143 |
| KO-FADE | +1 | 189 | 0.217 | 0.106 | 0.317 | 0.106 |
| KO-FIB | -1 | 632 | 0.573 | 0.190 | 0.277 | 0.127 |
| KO-FIB | +1 | 633 | 0.556 | 0.182 | 0.264 | 0.106 |
| KO-RVWB | -1 | 658 | 0.082 | 0.035 | 0.584 | 0.290 |
| KO-RVWB | +1 | 698 | 0.056 | 0.023 | 0.564 | 0.223 |
| KO-V3B16 | -1 | 171 | 0.187 | 0.058 | 0.550 | 0.327 |
| KO-V3B16 | +1 | 226 | 0.106 | 0.049 | 0.412 | 0.186 |
Input coverage (non-NaN share, lowest ten): ref_mlog_atr_rel 0.000, ref_mlog_dA 0.000, ref_mlog_book7 0.000, ref_mlog_mLOT 0.000, ref_mlog_mSIGQ 0.000, ref_mlog_mREG 0.000, ref_mlog_lots_in 0.000, ref_mlog_lots_out 0.000, lv_d_rth_hi 0.047, lv_d_rth_lo 0.047
Anti-leak checks: {"max_second_used_lt_sig": true, "max_print_ts_lt_sig_ns": true, "max_bar_end_le_sig": true, "levels_row_lt_sig": true, "no_label_columns_in_inputs": true, "all_offsets_le_0": true}; NaN-label masks: target-less rows 1072 of 7147 (labels c and d are NaN there)
Max timestamp offsets (seconds relative to the signal, per input group; all must be <= 0): {"per-second tables (tape*, mid_*, bk_*, xm_*; bucket end second)": -1.0, "print tape (S6_flow30, S7_flow60, S8_flow300, S9_volrate; last print used)": -0.0, "1-minute bars (S1_er20, S2_range2R; end of the last bar used)": 0.0, "levels feed (lv_*; time of the feed row used)": -1.0, "range feed (rg_*; time of the feed row used)": -1.0, "desk state (DS_*; latest entry or exit time used)": 0.0, "S3_sess_min, calendar columns, entry meta (no time after the signal: the session clock at the signal)": 0.0}

## LONDON: 2854 rows, 94 columns; months 202407 .. 202612; by-date split (60/40 chronological): test = entry on or after 2026-03-03 (1712 train rows / 1142 test rows); roll-day rows flagged: 2; folds: fold_month counts {0: 640, 1: 612, 2: 504, 3: 495, 4: 603}; fold_exlon counts {0: 640, 1: 612, 2: 504, 3: 495, 4: 603}
Labels (finite counts / base rate; all rows | by-date train | by-date test | last six months entry >= 2026-07):
| question | finite rows | base rate all | train | test | last six months |
|---|---|---|---|---|---|
| lab_full_stop | 2854 | 0.082 | 0.070 | 0.102 | 0.110 |
| lab_straight_stop | 2854 | 0.047 | 0.036 | 0.065 | 0.066 |
| lab_half_target | 1543 | 0.698 | 0.663 | 0.752 | 0.732 |
| lab_target | 1543 | 0.378 | 0.332 | 0.449 | 0.450 |
Base rates per book and side (n >= 30 rows): full stop / straight-to-stop / half target / target
| book | side | n | full stop | straight-to-stop | reaches 0.5 target | reaches target |
|---|---|---|---|---|---|---|
| LO-BOND | -1 | 644 | 0.026 | 0.017 | nan | nan |
| LO-BOND | +1 | 667 | 0.037 | 0.025 | nan | nan |
| LO-CRUDE | -1 | 369 | 0.049 | 0.041 | 0.707 | 0.255 |
| LO-CRUDE | +1 | 426 | 0.045 | 0.035 | 0.725 | 0.251 |
| kolnb09 | -1 | 320 | 0.228 | 0.097 | 0.722 | 0.556 |
| kolnb09 | +1 | 428 | 0.194 | 0.107 | 0.645 | 0.477 |
Input coverage (non-NaN share, lowest ten): ref_mlog_book7 0.000, ref_mlog_mLOT 0.000, ref_mlog_mSIGQ 0.000, ref_mlog_mREG 0.000, ref_mlog_lots_in 0.000, ref_mlog_lots_out 0.000, ref_mlog_atr_rel 0.000, ref_mlog_dA 0.000, lv_d_rth_hi 0.013, lv_d_rth_lo 0.013
Anti-leak checks: {"max_second_used_lt_sig": true, "max_print_ts_lt_sig_ns": true, "max_bar_end_le_sig": true, "levels_row_lt_sig": true, "no_label_columns_in_inputs": true, "all_offsets_le_0": true}; NaN-label masks: target-less rows 1311 of 2854 (labels c and d are NaN there)
Max timestamp offsets (seconds relative to the signal, per input group; all must be <= 0): {"per-second tables (tape*, mid_*, bk_*, xm_*; bucket end second)": -1.0, "print tape (S6_flow30, S7_flow60, S8_flow300, S9_volrate; last print used)": -0.0, "1-minute bars (S1_er20, S2_range2R; end of the last bar used)": 0.0, "levels feed (lv_*; time of the feed row used)": -1.0, "range feed (rg_*; time of the feed row used)": -1.0, "desk state (DS_*; latest entry or exit time used)": 0.0, "S3_sess_min, calendar columns, entry meta (no time after the signal: the session clock at the signal)": 0.0}

## NYPM: 2681 rows, 94 columns; months 202407 .. 202612; by-date split (60/40 chronological): test = entry on or after 2025-12-16 (1608 train rows / 1073 test rows); roll-day rows flagged: 3; folds: fold_month counts {0: 594, 1: 570, 2: 532, 3: 522, 4: 463}
Labels (finite counts / base rate; all rows | by-date train | by-date test | last six months entry >= 2026-07):
| question | finite rows | base rate all | train | test | last six months |
|---|---|---|---|---|---|
| lab_full_stop | 2681 | 0.269 | 0.241 | 0.309 | 0.323 |
| lab_straight_stop | 2681 | 0.112 | 0.101 | 0.127 | 0.119 |
| lab_half_target | 1731 | 0.586 | 0.566 | 0.615 | 0.616 |
| lab_target | 1731 | 0.407 | 0.371 | 0.458 | 0.477 |
Base rates per book and side (n >= 30 rows): full stop / straight-to-stop / half target / target
| book | side | n | full stop | straight-to-stop | reaches 0.5 target | reaches target |
|---|---|---|---|---|---|---|
| KO-NPA04 | -1 | 397 | 0.332 | 0.154 | 0.632 | 0.456 |
| KO-NPA04 | +1 | 392 | 0.375 | 0.156 | 0.653 | 0.457 |
| NP-BOND | -1 | 167 | 0.000 | 0.000 | nan | nan |
| NP-BOND | +1 | 171 | 0.000 | 0.000 | nan | nan |
| NP-DELTA | -1 | 403 | 0.320 | 0.134 | 0.499 | 0.342 |
| NP-DELTA | +1 | 539 | 0.321 | 0.132 | 0.570 | 0.384 |
| NP-DOW | -1 | 291 | 0.189 | 0.072 | nan | nan |
| NP-DOW | +1 | 321 | 0.262 | 0.097 | nan | nan |
Input coverage (non-NaN share, lowest ten): ref_mlog_book7 0.000, ref_mlog_mLOT 0.000, ref_mlog_mSIGQ 0.000, ref_mlog_mREG 0.000, ref_mlog_lots_in 0.000, ref_mlog_lots_out 0.000, ref_mlog_atr_rel 0.000, ref_mlog_dA 0.000, rg_ratioU 0.667, rg_ratioB 0.667
Anti-leak checks: {"max_second_used_lt_sig": true, "max_print_ts_lt_sig_ns": true, "max_bar_end_le_sig": true, "levels_row_lt_sig": true, "no_label_columns_in_inputs": true, "all_offsets_le_0": true}; NaN-label masks: target-less rows 950 of 2681 (labels c and d are NaN there)
Max timestamp offsets (seconds relative to the signal, per input group; all must be <= 0): {"per-second tables (tape*, mid_*, bk_*, xm_*; bucket end second)": -1.0, "print tape (S6_flow30, S7_flow60, S8_flow300, S9_volrate; last print used)": -0.0, "1-minute bars (S1_er20, S2_range2R; end of the last bar used)": 0.0, "levels feed (lv_*; time of the feed row used)": -1.0, "range feed (rg_*; time of the feed row used)": -1.0, "desk state (DS_*; latest entry or exit time used)": -0.159, "S3_sess_min, calendar columns, entry meta (no time after the signal: the session clock at the signal)": 0.0}

## NYAM: 4394 rows, 94 columns; months 202407 .. 202612; by-date split (60/40 chronological): test = entry on or after 2026-02-19 (2636 train rows / 1758 test rows); roll-day rows flagged: 1; folds: fold_month counts {0: 872, 1: 943, 2: 918, 3: 898, 4: 763}
Labels (finite counts / base rate; all rows | by-date train | by-date test | last six months entry >= 2026-07):
| question | finite rows | base rate all | train | test | last six months |
|---|---|---|---|---|---|
| lab_full_stop | 4394 | 0.283 | 0.260 | 0.317 | 0.327 |
| lab_straight_stop | 4394 | 0.122 | 0.113 | 0.134 | 0.144 |
| lab_half_target | 3357 | 0.692 | 0.665 | 0.727 | 0.724 |
| lab_target | 3357 | 0.536 | 0.503 | 0.582 | 0.565 |
Base rates per book and side (n >= 30 rows): full stop / straight-to-stop / half target / target
| book | side | n | full stop | straight-to-stop | reaches 0.5 target | reaches target |
|---|---|---|---|---|---|---|
| KO-NK2 | -1 | 215 | 0.079 | 0.056 | 0.753 | 0.660 |
| KO-NK2 | +1 | 236 | 0.093 | 0.055 | 0.805 | 0.686 |
| NY-BOLL | +1 | 248 | 0.129 | 0.089 | 0.718 | 0.536 |
| NY-EMA | -1 | 116 | 0.310 | 0.190 | 0.741 | 0.612 |
| NY-EMA | +1 | 118 | 0.237 | 0.102 | 0.839 | 0.695 |
| NY-FIB | -1 | 486 | 0.305 | 0.117 | 0.644 | 0.389 |
| NY-FIB | +1 | 405 | 0.284 | 0.133 | 0.578 | 0.358 |
| NY-NODE | -1 | 267 | 0.438 | 0.131 | nan | nan |
| NY-NODE | +1 | 206 | 0.442 | 0.184 | nan | nan |
| NY-OFI | -1 | 197 | 0.624 | 0.162 | nan | nan |
| NY-OFI | +1 | 367 | 0.512 | 0.169 | nan | nan |
| konma04 | -1 | 592 | 0.230 | 0.115 | 0.688 | 0.590 |
| konma04 | +1 | 512 | 0.254 | 0.135 | 0.650 | 0.527 |
| konmc01 | -1 | 200 | 0.125 | 0.065 | 0.765 | 0.625 |
| konmc01 | +1 | 229 | 0.157 | 0.109 | 0.729 | 0.581 |
Input coverage (non-NaN share, lowest ten): ref_mlog_book7 0.000, ref_mlog_mLOT 0.000, ref_mlog_mSIGQ 0.000, ref_mlog_mREG 0.000, ref_mlog_lots_in 0.000, ref_mlog_lots_out 0.000, ref_mlog_atr_rel 0.000, ref_mlog_dA 0.000, rg_ratioU 0.726, rg_ratioB 0.726
Anti-leak checks: {"max_second_used_lt_sig": true, "max_print_ts_lt_sig_ns": true, "max_bar_end_le_sig": true, "levels_row_lt_sig": true, "no_label_columns_in_inputs": true, "all_offsets_le_0": true}; NaN-label masks: target-less rows 1037 of 4394 (labels c and d are NaN there)
Max timestamp offsets (seconds relative to the signal, per input group; all must be <= 0): {"per-second tables (tape*, mid_*, bk_*, xm_*; bucket end second)": -1.0, "print tape (S6_flow30, S7_flow60, S8_flow300, S9_volrate; last print used)": -0.0, "1-minute bars (S1_er20, S2_range2R; end of the last bar used)": 0.0, "levels feed (lv_*; time of the feed row used)": -1.0, "range feed (rg_*; time of the feed row used)": -1.0, "desk state (DS_*; latest entry or exit time used)": -0.014, "S3_sess_min, calendar columns, entry meta (no time after the signal: the session clock at the signal)": 0.0}
## Notes for the read-out
- The base rates move over time: by-date test (last 40%) has much higher full-stop and target rates than the train part (Asia full stop 0.19 train / 0.34 test; straight-to-stop 0.08 / 0.12), so a held-out number must be read with the by-date split next to the interleaved folds, as the order says; a model must beat the book + side baseline INSIDE each split.
- The target-less books (e.g. AS-PNF in Asia) have lab_half_target and lab_target NaN; mask with np.isfinite.
- Roll-day rows: drop them from fits and scores (flag roll_day), as in V2.
- Baseline for the read-out: book + side only (the table carries both).
