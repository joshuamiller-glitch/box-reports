# ENTRY_CALCULATOR_ASIA_RAW_REPLAY_EXGATE_v1 (EX-GATE; the Asia twin run on EX-LON's raw-event replay ENTRY_ASIA_PARITY_REPLAY_v3; research only)
Run: code/live_input_parity_asia_raw.py RAW_DIR V2C_DIR 1 with the twin code/live_input_calc_v2.py (SweepsExact = true). Events: raw mbp-10 NQ prints (aggressor), top-of-book quotes, per-level depth updates, ES / RTY prints, Globex-day and prior-RTH prints from EX-LON's folder; desk trades, 1-minute bars and the trail seed bars from my side folder /mnt/l2/l2vast/_exgate_box1/par/ENTRY_ASIA_PARITY_REPLAY_v3_EXGATE/ (expected_inputs_79.csv = stored training values; expected_inputs_79_clean_mid.csv = the mid inputs with the mid carried forward, used for the eight mid columns below). The trail seed is the file mid_minute_bars_since_last_reset.csv (the raw stream back to the last 3-hour gap is NOT given). Not compiled C#: this is the Python twin.
## Result (32 cases)
- Sweeps: tape300_sweep_adv / fav EXACT 32 of 32 against the stored training counter with the same-timestamp rule (ns timestamps; this is the first test of EX-NYPM's rule on the Asia cases).
- Exact (1e-9) on all 32: the clock inputs, DS_open_opp, S2_range2R, risk0_pts, target_R, side, avg_side_with, atr_rel, mv_sp5, mv_sp15, agree_n, with_trail_1/3/5/15, flip_1/3/5/15, the seven bkk_, lv_d_rth_hi, lv_d_rth_lo. 29 to 32 of 32: mid_ret (c30 is the exception) and mid_range / mid_sd (c03, c07, c30: the window starts before the Globex day start or the clean-mid reference differs), bk_* (31), lv_d_pdh / pdl / pdc / onh / onl (28-31).
- Within a stated tolerance (differences are source differences, not twin logic): xm_es_z30 15 of 32 (within 0.25 z), z120 23, xm_rty_z30 10, z120 19, xm_nq_z30 27; tape30 / 60 / 300_signed 28 / 28 / 30 of 32 (within 0.02); tape300_vol 29 (within 10 contracts; the stored table volume is 3-17 above the raw prints on the others); tape_volrate_60_1800 30 (0.05); lv_d_vwap 31 (0.2 pts; 0 exact: the stored vwap is rounded to the 1-second table); S9_volrate and tape300_nprints are loose here (tolerance 4 / 60) and are not exact.
- Source differences, not twin errors: (a) the training Asia ES / RTY / NQ z read the 1-second table's last price, the raw replay gives the print price at the event time: z differs by 0.1-3 at quiet moments (c03: 14.0 against 4.75 because the Globex day starts inside the window: the window then holds the old-day price); (b) the stored tape groups come from the thinner table (3-17 contracts more than the raw prints in some cases); (c) c30 (Wednesday 22:00:01 UTC, the Globex day start): the stored bk_imb1 = 0 and bk_spread_tk = -460 (no book at the start), the raw replay has the first quotes (0.8 and 7 ticks); mid_ret30 / range differ (-0.28 against 0.82 R: the window is before the start); (d) the DS_* misses are c25 and c32 (earlier trades without a trail reading are missing from the desk list); DS_min_since_stop uses the whole-second exit of the file; (e) c20 S1_er20 stored NaN; c22 avg_with / dist_* stored zero-mid artefact; S6-S8 26 of 32, S9: the six late-October cases are stored 0.0.
- Quote duplicates at the file joins (c08, c18, c20, c24, EX-LON): no visible effect on the bk_* inputs of those cases (all four are exact in the bk_* columns).
- rg_ratioU / rg_ratioB: skip (8 of 32 by chance).
## Per-input table
| input | worst abs difference | entries matched (<= 1e-9 relative) |
|---|---|---|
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
| tape30_signed | 1 | 19 of 32 |
| tape60_signed | 1 | 15 of 32 |
| tape300_signed | 1 | 5 of 32 |
| tape300_vol | 17 | 6 of 32 |
| tape300_nprints | 48 | 1 of 32 |
| tape300_big20_share | 0.000315 | 25 of 32 |
| tape300_sweep_adv | 0 | 32 of 32 |
| tape300_sweep_fav | 0 | 32 of 32 |
| tape_volrate_60_1800 | 10 | 2 of 32 |
| mid_ret30_R | 1.1 | 31 of 32 |
| mid_ret60_R | 1.1 | 31 of 32 |
| mid_ret300_R | 1.1 | 31 of 32 |
| mid_range300_R | 0.822 | 29 of 32 |
| mid_sd1s300_R | 0.0456 | 29 of 32 |
| bk_imb1 | 0.8 | 31 of 32 |
| bk_imb5 | 1.07 | 31 of 32 |
| bk_imb10 | 0.461 | 31 of 32 |
| bk_spread_tk | 467 | 31 of 32 |
| bk_pull5 | 1.38 | 31 of 32 |
| xm_es_z30 | 20.8 | 3 of 32 |
| xm_es_z120 | 8.95 | 1 of 32 |
| xm_rty_z30 | 1e+09 | 3 of 32 |
| xm_rty_z120 | 1e+09 | 1 of 32 |
| xm_nq_z30 | 14.4 | 25 of 32 |
| lv_d_pdh | 1e+09 | 29 of 32 |
| lv_d_pdl | 1e+09 | 29 of 32 |
| lv_d_pdc | 1e+09 | 28 of 32 |
| lv_d_onh | 1e+09 | 31 of 32 |
| lv_d_onl | 1e+09 | 31 of 32 |
| lv_d_vwap | 1e+09 | 0 of 32 |
| lv_d_rth_hi | 0 | 32 of 32 |
| lv_d_rth_lo | 0 | 32 of 32 |
| rg_ratioU | 1e+09 | 8 of 32 |
| rg_ratioB | 1e+09 | 8 of 32 |
| S1_er20 | 1e+09 | 31 of 32 |
| S2_range2R | 0 | 32 of 32 |
| S6_flow30 | 1 | 26 of 32 |
| S7_flow60 | 1 | 26 of 32 |
| S8_flow300 | 1 | 26 of 32 |
| S9_volrate | 3.82 | 3 of 32 |
| risk0_pts | 0 | 32 of 32 |
| target_R | 0 | 32 of 32 |
| side | 0 | 32 of 32 |
| avg_with | 492 | 31 of 32 |
| avg_side_with | 0 | 32 of 32 |
| atr_rel | 0 | 32 of 32 |
| mv_sp5 | 0 | 32 of 32 |
| mv_sp15 | 0 | 32 of 32 |
| mv_sp60 | 1e+09 | 28 of 32 |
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
