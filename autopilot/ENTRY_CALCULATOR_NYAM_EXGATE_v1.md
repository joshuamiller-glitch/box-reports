# ENTRY_CALCULATOR_NYAM_EXGATE_v1 (EX-GATE, 23:10Z; the NY AM live input calculator: what is proven, what is not; research only)
## STATUS (read first)
- code/live_input_calc.py = the PYTHON TWIN, run and proven on the 38 NY AM parity entries (EX-NYPM's NYAM_ENTRY_PARITY_EXNYPM_v2b) and, for the levels, on 5 of them replayed from a full print stream (4 days of NQ prints). code/LiveInputCalc.cs = its line-for-line C# 5 translation (pages LIVE_INPUT_CALC_CS_EXGATE_v1_part01-02.md): NOT COMPILED (no mono / mcs / dotnet on either machine). The relay compiles it and sends errors back; I fix them within minutes.
- The agreed interface is kept (OnNqPrint, OnNqQuote, OnNqDepth, OnOtherPrint, OnTradeClosed, Inputs, Names) plus three extensions: OnTradeOpened (desk state counts open trades), OnTradeClosedEx (adds the 'exited at the stop' flag), and the public properties TrueFlow, RangeU, RangeB. The call list and restart replay windows: ENTRY_CALCULATOR_CALL_LIST_EXGATE_v1.md.
- Names / order = the 77 inputs of bundle_entry_NYAM_v1r (manifest order); NaN where the pack expects NaN.
## What the twin reproduces (harness code/live_input_parity.py; per-second arrays of the parity folder turned into events; 38 cases; exact = within 1e-9)
EXACT on all 38 cases (56 inputs): S3_sess_min, hour_et, minute_et, weekday, DS_n_before, DS_stops_before, DS_pnl_before_R, DS_open_same, DS_open_opp, tape30 / 60 / 300_signed, tape300_vol, tape300_big20_share, mid_ret30 / 60 / 300_R, bk_imb1 / 5 / 10, bk_spread_tk, bk_pull5, xm_es / rty z30 / z120 and xm_nq_z30 (to 3e-11), S1_er20, S2_range2R, risk0_pts, target_R, side, avg_with, avg_side_with, atr_rel, mv_sp5 / 15 / 60, agree_n, with_trail_1 / 3 / 5 / 15, dist_1 / 3 / 5 / 15, flip_1 / 3 / 5 / 15, the five bkk_ one-hots. The twin's own minute bars of the mid agree with the file's (2,184 bars, worst difference 0.125 points).
NOT exact, and why (none is a twin error):
| input | result | cause |
|---|---|---|
| DS_min_since_stop | 27 of 38 exact; worst 0.0225 min (1.35 s) | the parity file's exit_ns is entry_ns + exit_second (whole seconds); the training value uses the true exit time. The twin keeps the exit time at 100 ns resolution. |
| tape300_nprints | 0 of 38; table / twin ratio median 1.004, worst 1.03 | the training n_prints array counts rows of the tape files; where files overlap it double counts; volume and the other tape inputs are exact. Cannot be reproduced; the input carries nothing. |
| tape_volrate_60_1800 | 4 of 38; worst 0.011 | the parity prints file starts 1,800 s before the signal; the 1,800-label window needs 1,801 s (first label missing). Exact with a full print stream (EX-NYPM's replay folder). |
| tape300_sweep_adv / fav | 0 of 38 (SKIP) | the training counters come from the box book feed; the twin's detector (same-side prints within 1 ms touching two prices) is the closest causal version, correlated only roughly: the relay should feed NaN (the retrained pack v2n has no sweep inputs). |
| mid_range300_R, mid_sd1s300_R | 37 of 38 | one case (c37) has a ZERO mid second in the training array (a missing-second artifact): the training value 511 R; the twin gives 0.32 R. The twin is right; the training table is wrong on that entry. |
| lv_d_* in the harness | not testable there (no day of prints) | tested separately: 5 entries replayed from 4 days of prints (levels_test): lv_d_pdh, pdl, pdc, onh, onl, rth_hi, rth_lo EXACT on 5 of 5; lv_d_vwap within 0.003-0.11 points (training VWAP uses the 1-second table's volume of all instruments). |
| S6, S7, S8, S9 | 33 of 38 | the 5 misses are the five known artifact entries whose training value is 0.0 (the table build missed the October tape extension files); the other 33 are exact 'as trained' (side if any buyer print, else 0.0); set TrueFlow = true for the real signed flow. |
| rg_ratioU / rg_ratioB | skip | the options-conditioned forecast is not computable from prints: set RangeU / RangeB if the relay has the forecast, else NaN; the group-drop test says they carry nothing. |
| xm_es / rty z | exact in the harness (it feeds the 1-second table's mid as the 'print') | live feeds LAST PRINTS: the difference from the quote-mid training value is 0.01-0.2 z on EX-NYPM's raw replay (his c01 run); tolerance 0.25 z. |
## Time rules the twin enforces (same as the training builder)
Labels = ceil of the time to the second; the state at label L includes events with time <= L; tape / mid / book / cross / levels read labels <= signal second - 1; trails, the 200-bar SMA, the ATR and the move speeds read the mid at the label = signal second; the clock inputs read signal + 1 s; the trail bars are the minute bars of the per-second mid aggregated to 1 / 3 / 5 / 15 minutes on UTC multiples, a bar being used only when its end <= the signal minute start, the trail reset after a gap of at least 3 hours, ATR 70 x 1.5 (Wilder), the reading NaN when the last finished bar ended more than bar + 900 s before the signal minute.
## Inputs the relay can skip or feed as NaN tonight
Sweeps (2), range ratios (2), and ES / RTY z (4) if RTY is not fed (the retrained pack bundle_entry_NYAM_v2n has none of these 8 inputs: 69 inputs; see ENTRY_PACKS_V2N_EXGATE_v1.md). tape300_nprints is nearly exact only up to the file-overlap double count; DS_* is an approximation of the bare-replay value (managed exits differ).
## Per-input table (harness; 38 cases)
| S3_sess_min | 0 | 38 of 38 |
| hour_et | 0 | 38 of 38 |
| minute_et | 0 | 38 of 38 |
| weekday | 0 | 38 of 38 |
| DS_n_before | 0 | 38 of 38 |
| DS_stops_before | 0 | 38 of 38 |
| DS_min_since_stop | 0.0225 | 11 of 38 |
| DS_pnl_before_R | 4.44e-16 | 38 of 38 |
| DS_open_same | 0 | 38 of 38 |
| DS_open_opp | 0 | 38 of 38 |
| tape30_signed | 0 | 38 of 38 |
| tape60_signed | 0 | 38 of 38 |
| tape300_signed | 0 | 38 of 38 |
| tape300_vol | 0 | 38 of 38 |
| tape300_nprints | 317 | 0 of 38 |
| tape300_big20_share | 0 | 38 of 38 |
| tape300_sweep_adv | 400 | 0 of 38 |
| tape300_sweep_fav | 422 | 0 of 38 |
| tape_volrate_60_1800 | 0.0108 | 4 of 38 |
| mid_ret30_R | 0 | 38 of 38 |
| mid_ret60_R | 0 | 38 of 38 |
| mid_ret300_R | 0 | 38 of 38 |
| mid_range300_R | 511 | 37 of 38 |
| mid_sd1s300_R | 41.7 | 37 of 38 |
| bk_imb1 | 0 | 38 of 38 |
| bk_imb5 | 0 | 38 of 38 |
| bk_imb10 | 2.22e-16 | 38 of 38 |
| bk_spread_tk | 0 | 38 of 38 |
| bk_pull5 | 0 | 38 of 38 |
| xm_es_z30 | 3.8e-10 | 38 of 38 |
| xm_es_z120 | 1.96e-10 | 38 of 38 |
| xm_rty_z30 | 5.43e-10 | 38 of 38 |
| xm_rty_z120 | 3.78e-10 | 38 of 38 |
| xm_nq_z30 | 2.59e-10 | 38 of 38 |
| lv_d_pdh | 1e+09 | 0 of 38 |
| lv_d_pdl | 1e+09 | 0 of 38 |
| lv_d_pdc | 1e+09 | 0 of 38 |
| lv_d_onh | 1e+09 | 0 of 38 |
| lv_d_onl | 1e+09 | 0 of 38 |
| lv_d_vwap | 196 | 0 of 38 |
| lv_d_rth_hi | 381 | 1 of 38 |
| lv_d_rth_lo | 234 | 0 of 38 |
| rg_ratioU | 1e+09 | 1 of 38 |
| rg_ratioB | 1e+09 | 1 of 38 |
| S1_er20 | 0 | 38 of 38 |
| S2_range2R | 0 | 38 of 38 |
| S6_flow30 | 1 | 33 of 38 |
| S7_flow60 | 1 | 33 of 38 |
| S8_flow300 | 1 | 33 of 38 |
| S9_volrate | 1.53 | 33 of 38 |
| risk0_pts | 0 | 38 of 38 |
| target_R | 0 | 38 of 38 |
| side | 0 | 38 of 38 |
| avg_with | 0 | 38 of 38 |
| avg_side_with | 0 | 38 of 38 |
| atr_rel | 0 | 38 of 38 |
| mv_sp5 | 0 | 38 of 38 |
| mv_sp15 | 0 | 38 of 38 |
| mv_sp60 | 0 | 38 of 38 |
| agree_n | 0 | 38 of 38 |
| with_trail_1 | 0 | 38 of 38 |
| with_trail_3 | 0 | 38 of 38 |
| with_trail_5 | 0 | 38 of 38 |
| with_trail_15 | 0 | 38 of 38 |
| dist_1 | 0 | 38 of 38 |
| dist_3 | 0 | 38 of 38 |
| dist_5 | 0 | 38 of 38 |
| dist_15 | 0 | 38 of 38 |
| flip_1 | 0 | 38 of 38 |
| flip_3 | 0 | 38 of 38 |
| flip_5 | 0 | 38 of 38 |
| flip_15 | 0 | 38 of 38 |
| bkk_KO-NK2 | 0 | 38 of 38 |
| bkk_NY-EMA | 0 | 38 of 38 |
| bkk_NY-OFI | 0 | 38 of 38 |
| bkk_konma04 | 0 | 38 of 38 |
| bkk_konmc01 | 0 | 38 of 38 |
