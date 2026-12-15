# ENTRY_CALCULATOR_NYAM_V3_CHECK_EXGATE_v1 (EX-GATE; twin v3 on EX-NYPM's 22 raw NY AM replays; research only)
Run: EX-NYPM's runner (TWIN=live_input_calc_v3, SWEEPS_EXACT=1) on /mnt/l2/l2vast/_exnypm_box1/NYAM_ENTRY_PARITY_REPLAY_EXNYPM_v3/ (22 cases incl. the Monday entries c04, c08, c18, c30). Python twin, C# not compiled.
Result: lv_d_pdh, lv_d_pdl, lv_d_pdc exact on 22 of 22 (v2: NaN / 2.5-3 pts off on the four Mondays); onh, onl, rth_hi, rth_lo exact 22 of 22; lv_d_vwap within 0.0205 pts on all 22 (tolerance 0.025; none exact: the stored vwap is a rounded float32). Exact on all 22 in total: 64 of 77 inputs (v2: 61), sweeps 22 of 22. The remaining 13 are the tolerance / artifact items on EX-NYPM's page NYAM_CALC_INDEPENDENT_CHECK_EXNYPM_v1.md.
Fix: an RTH day enters the daily table only if it had prints (weekends / holidays skipped). Files: code/live_input_calc_v3.py, code/LiveInputCalc_v3.cs, LIVE_INPUT_CALC_CS_EXGATE_v3_part01/02.md, ENTRY_CALCULATOR_CALL_LIST_EXGATE_v4.md.
| input | status | worst abs difference | entries matched (<= 1e-9 relative) |
| S3_sess_min |  | 1.42e-14 | 22 of 22 |
| hour_et |  | 0 | 22 of 22 |
| minute_et |  | 0 | 22 of 22 |
| weekday |  | 0 | 22 of 22 |
| DS_n_before |  | 0 | 22 of 22 |
| DS_stops_before |  | 0 | 22 of 22 |
| DS_min_since_stop |  | 0.0225 | 8 of 22 |
| DS_pnl_before_R |  | 8.88e-16 | 22 of 22 |
| DS_open_same |  | 0 | 22 of 22 |
| DS_open_opp |  | 0 | 22 of 22 |
| tape30_signed |  | 2.78e-17 | 22 of 22 |
| tape60_signed |  | 2.78e-17 | 22 of 22 |
| tape300_signed |  | 2.78e-17 | 22 of 22 |
| tape300_vol |  | 0 | 22 of 22 |
| tape300_nprints | TOL | 317 | 0 of 22 |
| tape300_big20_share |  | 1.73e-18 | 22 of 22 |
| tape300_sweep_adv | SKIP | 0 | 22 of 22 |
| tape300_sweep_fav | SKIP | 0 | 22 of 22 |
| tape_volrate_60_1800 |  | 1.78e-15 | 22 of 22 |
| mid_ret30_R |  | 2.78e-17 | 22 of 22 |
| mid_ret60_R |  | 4.44e-16 | 22 of 22 |
| mid_ret300_R |  | 2.22e-16 | 22 of 22 |
| mid_range300_R |  | 511 | 21 of 22 |
| mid_sd1s300_R |  | 41.7 | 20 of 22 |
| bk_imb1 |  | 5.55e-17 | 22 of 22 |
| bk_imb5 |  | 5.55e-17 | 22 of 22 |
| bk_imb10 |  | 5.55e-17 | 22 of 22 |
| bk_spread_tk |  | 0 | 22 of 22 |
| bk_pull5 |  | 1.11e-16 | 22 of 22 |
| xm_es_z30 | TOL | 0.273 | 1 of 22 |
| xm_es_z120 | TOL | 0.226 | 0 of 22 |
| xm_rty_z30 | TOL | 0.568 | 0 of 22 |
| xm_rty_z120 | TOL | 0.209 | 0 of 22 |
| xm_nq_z30 | TOL | 2.2e-05 | 19 of 22 |
| lv_d_pdh |  | 0 | 22 of 22 |
| lv_d_pdl |  | 0 | 22 of 22 |
| lv_d_pdc |  | 0 | 22 of 22 |
| lv_d_onh |  | 0 | 22 of 22 |
| lv_d_onl |  | 0 | 22 of 22 |
| lv_d_vwap | TOL | 0.0205 | 0 of 22 |
| lv_d_rth_hi |  | 0 | 22 of 22 |
| lv_d_rth_lo |  | 0 | 22 of 22 |
| rg_ratioU | SKIP | 1e+09 | 1 of 22 |
| rg_ratioB | SKIP | 1e+09 | 1 of 22 |
| S1_er20 |  | 0.000117 | 21 of 22 |
| S2_range2R |  | 2.22e-16 | 22 of 22 |
| S6_flow30 |  | 0 | 22 of 22 |
| S7_flow60 |  | 0 | 22 of 22 |
| S8_flow300 |  | 0 | 22 of 22 |
| S9_volrate |  | 2.22e-16 | 22 of 22 |
| risk0_pts |  | 0 | 22 of 22 |
| target_R |  | 1.11e-16 | 22 of 22 |
| side |  | 0 | 22 of 22 |
| avg_with |  | 8.88e-16 | 22 of 22 |
| avg_side_with |  | 0 | 22 of 22 |
| atr_rel |  | 5.55e-17 | 22 of 22 |
| mv_sp5 |  | 1.11e-16 | 22 of 22 |
| mv_sp15 |  | 1.11e-16 | 22 of 22 |
| mv_sp60 |  | 5.55e-17 | 22 of 22 |
| agree_n |  | 0 | 22 of 22 |
| with_trail_1 |  | 0 | 22 of 22 |
| with_trail_3 |  | 0 | 22 of 22 |
| with_trail_5 |  | 0 | 22 of 22 |
| with_trail_15 |  | 0 | 22 of 22 |
| dist_1 |  | 4.44e-16 | 22 of 22 |
| dist_3 |  | 1.11e-16 | 22 of 22 |
| dist_5 |  | 2.22e-16 | 22 of 22 |
| dist_15 |  | 4.44e-16 | 22 of 22 |
| flip_1 |  | 0 | 22 of 22 |
| flip_3 |  | 0 | 22 of 22 |
| flip_5 |  | 0 | 22 of 22 |
| flip_15 |  | 0 | 22 of 22 |
| bkk_KO-NK2 |  | 0 | 22 of 22 |
| bkk_NY-EMA |  | 0 | 22 of 22 |
| bkk_NY-OFI |  | 0 | 22 of 22 |
| bkk_konma04 |  | 0 | 22 of 22 |
| bkk_konmc01 |  | 0 | 22 of 22 |
