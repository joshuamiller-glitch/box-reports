# ENTRY_CALCULATOR_ASIA_EXGATE_v1 (EX-GATE, 23:20Z; the Asia live input calculator: twin result on the 32 Asia parity entries; research only)
Code: the same class as NY AM: LiveInputCalc("ASIA") in LiveInputCalc.cs / LiveInputCalc_v2.cs (pages LIVE_INPUT_CALC_CS_EXGATE_v1 / v2), twin code/live_input_calc.py / _v2.py; Names = the 79 inputs of bundle_entry_AS_v1r (order = the manifest); session open 18:00 ET for S3_sess_min. NOT compiled (no mono on the box). Harness: code/live_input_parity.py PARITY_DIR c ASIA on ASIA_ENTRY_PARITY_EXGATE_v2c (32 real entries, the seven books, Aug-Oct 2026).
## Result: 45 of 79 inputs exact on all 32 cases; 13 more exact on 28-31 of 32; every remaining difference is a data-side artefact or an input to skip. No twin error found.
Exact on all 32: S3_sess_min, hour_et, minute_et, weekday, DS_open_opp, tape30 / 60 / 300_signed, mid_ret30 / 60 / 300_R, mid_range300_R, mid_sd1s300_R, bk_imb1 / 5 / 10, bk_spread_tk, bk_pull5, S2_range2R, risk0_pts, target_R, side, atr_rel, agree_n, with_trail_1 / 3 / 5 / 15, flip_1 / 3 / 5 / 15, mv_sp5 / 15 / 60, avg_side_with, the seven bkk_ one-hots. (The mid inputs are compared with the mid carried forward: the Asia training array holds zero-mid seconds, see TRAINING_MID_ZERO_SECONDS_EXGATE_v1.md; the twin gives the real values.)
## The differences, by cause
| input(s) | cases that differ | cause (not a twin error) |
|---|---|---|
| DS_min_since_stop | 22 of 32 differ by up to the exit-second rounding of the file (and the two Sunday cases below) | the parity file's exit time is entry + exit_second (whole seconds); the twin keeps 100 ns. |
| DS_n_before / stops / open_same (and pnl) | 2 of 32 (c25, c32: Sunday-evening entries, weekday 6) | the stored values count earlier entries of the same trading day from the FULL V2b table; the parity file lists only entries that have a trail reading, and the first hours after the Sunday open have none: earlier trades are missing from the harness input. The live strategy reports its own trades, so it is not affected. |
| xm_es / rty z30 / z120, xm_nq_z30 | 8-12 of 32 (the first hours of a session, mostly Sunday opens) | the harness replays only 3,700 s: ES / RTY / NQ prices carried from before the window (across the weekend gap) are missing, so the twin returns NaN where the training arrays carried the old price. The live calculator must be restored with the last ES / RTY / NQ price (call list: replay the last 65 minutes AND keep the last price since the previous session). On c03 the differences are 0.2-6 z at the session's first minutes for the same reason. |
| tape300_vol, tape_volrate_60_1800 | 2 of 32 each; worst 11 contracts / 0.002 | the first label of the window is outside the 1,800 s prints file / the session starts inside the window. |
| tape300_big20_share, tape300_nprints | most cases | the Asia tape table (prints) holds fewer prints than the 1-second table the training read (Asia hours: the table misses volume); the harness feeds the per-second volume as two bucket prints, so the count and the 20-contract share cannot be tested. They are exact in NY AM (38 cases). |
| tape300_sweep_adv / fav | skip | see ENTRY_CALCULATOR_CALL_LIST_EXGATE_v2.md (exact only with us / ns timestamps). |
| lv_d_* | not in this harness | levels need a day of prints: tested on NY AM (5 of 5 exact); the Asia levels are the same code. |
| S6-S9 | 26 of 32 (S9 3 of 32) | the 6 misses are the six October entries whose stored value is 0.0 (the late-October tape files were missing in the table build); S9 reads 1,800 s and the prints file starts at 1,800 s (first label missing). |
| S1_er20 | 1 of 32 (c20) | the training has NaN (a gap of 1-minute bars at the Sunday open); the twin has the bars from the file. |
| avg_with / dist_1..15 | 1 of 32 (c22) | the training value has a ZERO mid at the signal second (492 R); the twin gives 0.7 R. Training artifact. |
| rg_ratioU / rg_ratioB | skip | no forecast (NaN). |
## Inputs the relay can skip or feed NaN
Same list as NY AM: the two sweep inputs unless the timestamps are exact; ES / RTY z (4) if they cannot be fed; the two range ratios; and tape300_nprints (a double count in the training array). The retrained pack bundle_entry_AS_v2n (71 inputs) has none of the 8 sweeps / ES-RTY / range inputs.
## Per-input table (32 cases)
| S3_sess_min | 0 | 32 of 32 |
| hour_et | 0 | 32 of 32 |
| minute_et | 0 | 32 of 32 |
| weekday | 0 | 32 of 32 |
| DS_n_before | 13 | 30 of 32 |
| DS_stops_before | 6 | 30 of 32 |
| DS_min_since_stop | 976 | 10 of 32 |
| DS_pnl_before_R | 3.91 | 30 of 32 |
| DS_open_same | 3 | 30 of 32 |
| DS_open_opp | 0 | 32 of 32 |
| tape30_signed | 0 | 32 of 32 |
| tape60_signed | 0 | 32 of 32 |
| tape300_signed | 0 | 32 of 32 |
| tape300_vol | 11 | 30 of 32 |
| tape300_nprints | 1.8e+03 | 0 of 32 |
| tape300_big20_share | 0.425 | 7 of 32 |
| tape300_sweep_adv | 82 | 1 of 32 |
| tape300_sweep_fav | 101 | 1 of 32 |
| tape_volrate_60_1800 | 0.00173 | 30 of 32 |
| mid_ret30_R | 0 | 32 of 32 |
| mid_ret60_R | 0 | 32 of 32 |
| mid_ret300_R | 0 | 32 of 32 |
| mid_range300_R | 0 | 32 of 32 |
| mid_sd1s300_R | 0 | 32 of 32 |
| bk_imb1 | 0 | 32 of 32 |
| bk_imb5 | 0 | 32 of 32 |
| bk_imb10 | 1.94e-16 | 32 of 32 |
| bk_spread_tk | 0 | 32 of 32 |
| bk_pull5 | 0 | 32 of 32 |
| xm_es_z30 | 1e+09 | 24 of 32 |
| xm_es_z120 | 1e+09 | 24 of 32 |
| xm_rty_z30 | 1e+09 | 20 of 32 |
| xm_rty_z120 | 1e+09 | 20 of 32 |
| xm_nq_z30 | 1e+09 | 28 of 32 |
| lv_d_pdh | 1e+09 | 2 of 32 |
| lv_d_pdl | 1e+09 | 2 of 32 |
| lv_d_pdc | 1e+09 | 1 of 32 |
| lv_d_onh | 140 | 4 of 32 |
| lv_d_onl | 173 | 2 of 32 |
| lv_d_vwap | 72.9 | 1 of 32 |
| lv_d_rth_hi | 0 | 32 of 32 |
| lv_d_rth_lo | 0 | 32 of 32 |
| rg_ratioU | 1e+09 | 8 of 32 |
| rg_ratioB | 1e+09 | 8 of 32 |
| S1_er20 | 1e+09 | 31 of 32 |
| S2_range2R | 0 | 32 of 32 |
| S6_flow30 | 1 | 26 of 32 |
| S7_flow60 | 1 | 26 of 32 |
| S8_flow300 | 1 | 26 of 32 |
| S9_volrate | 3.44 | 3 of 32 |
| risk0_pts | 0 | 32 of 32 |
| target_R | 0 | 32 of 32 |
| side | 0 | 32 of 32 |
| avg_with | 492 | 31 of 32 |
| avg_side_with | 0 | 32 of 32 |
| atr_rel | 0 | 32 of 32 |
| mv_sp5 | 0 | 32 of 32 |
| mv_sp15 | 0 | 32 of 32 |
| mv_sp60 | 0 | 32 of 32 |
| agree_n | 0 | 32 of 32 |
| with_trail_1 | 0 | 32 of 32 |
| with_trail_3 | 0 | 32 of 32 |
| with_trail_5 | 0 | 32 of 32 |
| with_trail_15 | 0 | 32 of 32 |
| dist_1 | 492 | 31 of 32 |
| dist_3 | 492 | 31 of 32 |
| dist_5 | 492 | 31 of 32 |
| dist_15 | 492 | 31 of 32 |
| flip_1 | 0 | 32 of 32 |
| flip_3 | 0 | 32 of 32 |
| flip_5 | 0 | 32 of 32 |
| flip_15 | 0 | 32 of 32 |
| bkk_AS-FADE | 0 | 32 of 32 |
| bkk_AS-PNF | 0 | 32 of 32 |
| bkk_AS-RSI | 0 | 32 of 32 |
| bkk_KO-FADE | 0 | 32 of 32 |
| bkk_KO-FIB | 0 | 32 of 32 |
| bkk_KO-RVWB | 0 | 32 of 32 |
| bkk_KO-V3B16 | 0 | 32 of 32 |
