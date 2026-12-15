# ENTRY_INPUT_PARITY_CHECK_WOPS_v2 (W-OPS; independent check of EX-GATE's live input calculator on the REPLAY-GRADE mirror sets; supersedes the replay part of ENTRY_INPUT_PARITY_CHECK_WOPS_v1.md, which stays for the derived-folder result; research only)
WHAT WAS RUN. My harness twin (page ENTRY_INPUT_PARITY_HARNESS_WOPS_v4.md) converted the MIRROR sets (the trimmed folders on the mirror: see the case lists on the two package rows) into events with my own converter and replayed them through code/live_input_calc_v2.py (sweeps rule, SweepsExact false: both sweep inputs NaN, so they show as not matched here; EX-GATE reports them exact 32 of 32 on the raw Asia replay with the exact rule). Every input is compared with the folder's own expected value: exact = 1e-9 relative, NaN must match NaN, NO tolerance applied (EX-NYPM's tolerances are listed below, so read the table against them). The sets are TRIMMED (prints 65 min, quotes 10 min, depth 70 s, prior RTH = summary + last 90 min): the one-hour inputs that read a longer quote history (the NQ one-hour z-score xm_nq_z30, the mid_* inputs over 300 s only partly) are therefore limited by the trim, not by the calculator.
RESULT, NY AM (7 cases c03 c06 c08 c13 c24 c28 c37; 77 inputs): 52 of 77 inputs match exactly on every one of the 7 cases. Not matched, with the reason where I know it: tape300_nprints (EX-NYPM tolerance 8 percent: my worst 6.8 percent, inside it); the sweep counts (NaN by design in v2); xm_es_z30 / xm_es_z120 / xm_rty_z120 (worst abs 0.23 / 0.23 / 0.21, inside EX-NYPM's 0.25 tolerance), xm_rty_z30 (0.57: outside it) and xm_nq_z30 (worst 2.5: limited by the 10-minute quotes of the trim); lv_d_vwap (worst 0.0205 points: outside EX-NYPM's 0.003 tolerance), lv_d_pdh / pdl / pdc differ on 1 of 7 cases (the prior RTH is a summary plus 90 min in this set); rg_ratioU / rg_ratioB (SKIP); the trail distances and speeds (dist_*, mv_sp15 / 60, atr_rel, avg_with: at most 0.36) although the trail directions (agree_n, with_trail_*, flip_*) match on all 7: my trail seed is the minute-bar file turned into synthetic quotes; DS_min_since_stop (5 of 7 exact; worst 0.0104 min, inside EX-NYPM's 0.02 tolerance). WHAT THIS ADDS over the derived-folder result (41 of 77): S1_er20, S2_range2R, lv_d_onh / onl / rth_hi / rth_lo, S6 to S9, the tape and book inputs and the desk-state counts are exact on the raw replay.
RESULT, ASIA (8 cases c03 c05 c10 c13 c17 c21 c26 c30; 79 inputs): 31 of 79 inputs match exactly on every one of the 8 cases (EX-GATE reports 33 of 79 on all 32 cases of the full raw replay: consistent). Many tape / book / cross inputs do not match in Asia; part of it is what EX-GATE states (the Asia tape table is thinner than the raw prints: tape300_vol / nprints / big20 are not comparable), part is my comparison against expected_inputs_79.csv (the stored training values) instead of expected_inputs_79_clean_mid.csv for the eight mid inputs. I have NOT diagnosed the rest; the page does not claim the calculator is wrong or right on them.
NOT VERIFIED BY ME: the C# (neither the calculator nor the harness is compiled on the research box); the cases not in the mirror sets; any input I did not exercise (see the tables).
## NY AM replay, input by input
```
PARITY HARNESS RESULT (python twin, merged from 7 shards): 7 cases, 77 inputs
input | tolerance | worst abs diff | worst rel diff | NaN mismatches | entries matched
S3_sess_min | exact | 7.11e-15 | 1.12e-16 | 0 | 7 of 7
hour_et | exact | 0 | 0 | 0 | 7 of 7
minute_et | exact | 0 | 0 | 0 | 7 of 7
weekday | exact | 0 | 0 | 0 | 7 of 7
DS_n_before | exact | 0 | 0 | 0 | 7 of 7
DS_stops_before | exact | 0 | 0 | 0 | 7 of 7
DS_min_since_stop | exact | 0.0104 | 0.00363 | 0 | 5 of 7  <-- NOT MATCHED
DS_pnl_before_R | exact | 2.5e-16 | 2.5e-16 | 0 | 7 of 7
DS_open_same | exact | 0 | 0 | 0 | 7 of 7
DS_open_opp | exact | 0 | 0 | 0 | 7 of 7
tape30_signed | exact | 2.78e-17 | 2.78e-17 | 0 | 7 of 7
tape60_signed | exact | 3.47e-18 | 3.47e-18 | 0 | 7 of 7
tape300_signed | exact | 6.94e-18 | 6.94e-18 | 0 | 7 of 7
tape300_vol | exact | 0 | 0 | 0 | 7 of 7
tape300_nprints | exact | 317 | 0.0684 | 0 | 0 of 7  <-- NOT MATCHED
tape300_big20_share | exact | 1.73e-18 | 1.73e-18 | 0 | 7 of 7
tape300_sweep_adv | exact | 0 | 0 | 7 | 0 of 7  <-- NOT MATCHED
tape300_sweep_fav | exact | 0 | 0 | 7 | 0 of 7  <-- NOT MATCHED
tape_volrate_60_1800 | exact | 1.78e-15 | 2.04e-16 | 0 | 7 of 7
mid_ret30_R | exact | 2.78e-17 | 2.78e-17 | 0 | 7 of 7
mid_ret60_R | exact | 1.39e-17 | 1.39e-17 | 0 | 7 of 7
mid_ret300_R | exact | 2.22e-16 | 2.22e-16 | 0 | 7 of 7
mid_range300_R | exact | 511 | 0.999 | 0 | 6 of 7  <-- NOT MATCHED
mid_sd1s300_R | exact | 41.7 | 1 | 0 | 5 of 7  <-- NOT MATCHED
bk_imb1 | exact | 5.55e-17 | 5.55e-17 | 0 | 7 of 7
bk_imb5 | exact | 5.55e-17 | 5.55e-17 | 0 | 7 of 7
bk_imb10 | exact | 5.55e-17 | 5.55e-17 | 0 | 7 of 7
bk_spread_tk | exact | 0 | 0 | 0 | 7 of 7
bk_pull5 | exact | 5.55e-17 | 5.55e-17 | 0 | 7 of 7
xm_es_z30 | exact | 0.229 | 0.193 | 0 | 0 of 7  <-- NOT MATCHED
xm_es_z120 | exact | 0.226 | 0.22 | 0 | 0 of 7  <-- NOT MATCHED
xm_rty_z30 | exact | 0.568 | 0.429 | 0 | 0 of 7  <-- NOT MATCHED
xm_rty_z120 | exact | 0.209 | 0.0698 | 0 | 0 of 7  <-- NOT MATCHED
xm_nq_z30 | exact | 2.48 | 0.584 | 0 | 0 of 7  <-- NOT MATCHED
lv_d_pdh | exact | 0 | 0 | 1 | 6 of 7  <-- NOT MATCHED
lv_d_pdl | exact | 0 | 0 | 1 | 6 of 7  <-- NOT MATCHED
lv_d_pdc | exact | 2.5 | 0.116 | 0 | 6 of 7  <-- NOT MATCHED
lv_d_onh | exact | 0 | 0 | 0 | 7 of 7
lv_d_onl | exact | 0 | 0 | 0 | 7 of 7
lv_d_vwap | exact | 0.0205 | 0.00957 | 0 | 0 of 7  <-- NOT MATCHED
lv_d_rth_hi | exact | 0 | 0 | 0 | 7 of 7
lv_d_rth_lo | exact | 0 | 0 | 0 | 7 of 7
rg_ratioU | exact | 0 | 0 | 7 | 0 of 7  <-- NOT MATCHED
rg_ratioB | exact | 0 | 0 | 7 | 0 of 7  <-- NOT MATCHED
S1_er20 | exact | 2.78e-17 | 2.78e-17 | 0 | 7 of 7
S2_range2R | exact | 5.55e-17 | 5.55e-17 | 0 | 7 of 7
S6_flow30 | exact | 0 | 0 | 0 | 7 of 7
S7_flow60 | exact | 0 | 0 | 0 | 7 of 7
S8_flow300 | exact | 0 | 0 | 0 | 7 of 7
S9_volrate | exact | 2.22e-16 | 1.51e-16 | 0 | 7 of 7
risk0_pts | exact | 0 | 0 | 0 | 7 of 7
target_R | exact | 1.11e-16 | 1.11e-16 | 0 | 7 of 7
side | exact | 0 | 0 | 0 | 7 of 7
avg_with | exact | 0.000969 | 0.000969 | 0 | 6 of 7  <-- NOT MATCHED
avg_side_with | exact | 0 | 0 | 0 | 7 of 7
atr_rel | exact | 0.000874 | 0.000874 | 0 | 0 of 7  <-- NOT MATCHED
mv_sp5 | exact | 1.11e-16 | 1.11e-16 | 0 | 7 of 7
mv_sp15 | exact | 0.359 | 0.359 | 0 | 0 of 7  <-- NOT MATCHED
mv_sp60 | exact | 0.0917 | 0.0917 | 0 | 0 of 7  <-- NOT MATCHED
agree_n | exact | 0 | 0 | 0 | 7 of 7
with_trail_1 | exact | 0 | 0 | 0 | 7 of 7
with_trail_3 | exact | 0 | 0 | 0 | 7 of 7
with_trail_5 | exact | 0 | 0 | 0 | 7 of 7
with_trail_15 | exact | 0 | 0 | 0 | 7 of 7
dist_1 | exact | 0.0031 | 0.0031 | 0 | 0 of 7  <-- NOT MATCHED
dist_3 | exact | 0.00131 | 0.00127 | 0 | 0 of 7  <-- NOT MATCHED
dist_5 | exact | 0.00745 | 0.00745 | 0 | 0 of 7  <-- NOT MATCHED
dist_15 | exact | 0.0206 | 0.0195 | 0 | 1 of 7  <-- NOT MATCHED
flip_1 | exact | 0 | 0 | 0 | 7 of 7
flip_3 | exact | 0 | 0 | 0 | 7 of 7
flip_5 | exact | 0 | 0 | 0 | 7 of 7
flip_15 | exact | 0 | 0 | 0 | 7 of 7
bkk_KO-NK2 | exact | 0 | 0 | 0 | 7 of 7
bkk_NY-EMA | exact | 0 | 0 | 0 | 7 of 7
bkk_NY-OFI | exact | 0 | 0 | 0 | 7 of 7
bkk_konma04 | exact | 0 | 0 | 0 | 7 of 7
bkk_konmc01 | exact | 0 | 0 | 0 | 7 of 7
```
## ASIA replay, input by input
```
PARITY HARNESS RESULT (python twin, merged from 8 shards): 8 cases, 79 inputs
input | tolerance | worst abs diff | worst rel diff | NaN mismatches | entries matched
S3_sess_min | exact | 0 | 0 | 0 | 8 of 8
hour_et | exact | 0 | 0 | 0 | 8 of 8
minute_et | exact | 0 | 0 | 0 | 8 of 8
weekday | exact | 0 | 0 | 0 | 8 of 8
DS_n_before | exact | 0 | 0 | 0 | 8 of 8
DS_stops_before | exact | 2 | 1 | 0 | 6 of 8  <-- NOT MATCHED
DS_min_since_stop | exact | 32.8 | 0.563 | 0 | 5 of 8  <-- NOT MATCHED
DS_pnl_before_R | exact | 4.44e-16 | 1.51e-16 | 0 | 8 of 8
DS_open_same | exact | 0 | 0 | 0 | 8 of 8
DS_open_opp | exact | 0 | 0 | 0 | 8 of 8
tape30_signed | exact | 1 | 1 | 0 | 2 of 8  <-- NOT MATCHED
tape60_signed | exact | 1 | 1 | 0 | 2 of 8  <-- NOT MATCHED
tape300_signed | exact | 1 | 1 | 0 | 1 of 8  <-- NOT MATCHED
tape300_vol | exact | 16 | 16 | 0 | 2 of 8  <-- NOT MATCHED
tape300_nprints | exact | 44 | 0.978 | 0 | 0 of 8  <-- NOT MATCHED
tape300_big20_share | exact | 0 | 0 | 0 | 8 of 8
tape300_sweep_adv | exact | 0 | 0 | 8 | 0 of 8  <-- NOT MATCHED
tape300_sweep_fav | exact | 0 | 0 | 8 | 0 of 8  <-- NOT MATCHED
tape_volrate_60_1800 | exact | 10 | 10 | 0 | 1 of 8  <-- NOT MATCHED
mid_ret30_R | exact | 1.1 | 1.1 | 0 | 7 of 8  <-- NOT MATCHED
mid_ret60_R | exact | 1.1 | 1.1 | 0 | 7 of 8  <-- NOT MATCHED
mid_ret300_R | exact | 1.1 | 0.876 | 0 | 7 of 8  <-- NOT MATCHED
mid_range300_R | exact | 0.822 | 0.645 | 0 | 6 of 8  <-- NOT MATCHED
mid_sd1s300_R | exact | 0.0242 | 0.0242 | 0 | 6 of 8  <-- NOT MATCHED
bk_imb1 | exact | 0.8 | 0.8 | 0 | 7 of 8  <-- NOT MATCHED
bk_imb5 | exact | 1.07 | 1.07 | 0 | 7 of 8  <-- NOT MATCHED
bk_imb10 | exact | 0.461 | 0.461 | 0 | 7 of 8  <-- NOT MATCHED
bk_spread_tk | exact | 467 | 1.02 | 0 | 7 of 8  <-- NOT MATCHED
bk_pull5 | exact | 1.38 | 1.38 | 0 | 7 of 8  <-- NOT MATCHED
xm_es_z30 | exact | 20.8 | 2.11 | 2 | 1 of 8  <-- NOT MATCHED
xm_es_z120 | exact | 8.95 | 2.58 | 2 | 0 of 8  <-- NOT MATCHED
xm_rty_z30 | exact | 15 | 3.69 | 2 | 0 of 8  <-- NOT MATCHED
xm_rty_z120 | exact | 9.34 | 2.42 | 2 | 0 of 8  <-- NOT MATCHED
xm_nq_z30 | exact | 14.5 | 1.58 | 0 | 0 of 8  <-- NOT MATCHED
lv_d_pdh | exact | 7.25 | 0.0253 | 0 | 7 of 8  <-- NOT MATCHED
lv_d_pdl | exact | 7.25 | 0.0344 | 0 | 7 of 8  <-- NOT MATCHED
lv_d_pdc | exact | 7.25 | 1.26 | 0 | 7 of 8  <-- NOT MATCHED
lv_d_onh | exact | 0 | 0 | 1 | 7 of 8  <-- NOT MATCHED
lv_d_onl | exact | 0 | 0 | 1 | 7 of 8  <-- NOT MATCHED
lv_d_vwap | exact | 0.141 | 0.0225 | 1 | 0 of 8  <-- NOT MATCHED
lv_d_rth_hi | exact | 0 | 0 | 0 | 8 of 8
lv_d_rth_lo | exact | 0 | 0 | 0 | 8 of 8
rg_ratioU | exact | 0 | 0 | 6 | 2 of 8  <-- NOT MATCHED
rg_ratioB | exact | 0 | 0 | 6 | 2 of 8  <-- NOT MATCHED
S1_er20 | exact | 0 | 0 | 0 | 8 of 8
S2_range2R | exact | 0 | 0 | 0 | 8 of 8
S6_flow30 | exact | 0 | 0 | 0 | 8 of 8
S7_flow60 | exact | 0 | 0 | 0 | 8 of 8
S8_flow300 | exact | 0 | 0 | 0 | 8 of 8
S9_volrate | exact | 0.0355 | 0.0355 | 0 | 2 of 8  <-- NOT MATCHED
risk0_pts | exact | 0 | 0 | 0 | 8 of 8
target_R | exact | 0 | 0 | 0 | 8 of 8
side | exact | 0 | 0 | 0 | 8 of 8
avg_with | exact | 0.342 | 0.296 | 0 | 0 of 8  <-- NOT MATCHED
avg_side_with | exact | 0 | 0 | 0 | 8 of 8
atr_rel | exact | 0.126 | 0.126 | 0 | 0 of 8  <-- NOT MATCHED
mv_sp5 | exact | 0 | 0 | 0 | 8 of 8
mv_sp15 | exact | 0.206 | 0.206 | 0 | 2 of 8  <-- NOT MATCHED
mv_sp60 | exact | 0.0521 | 0.0521 | 2 | 3 of 8  <-- NOT MATCHED
agree_n | exact | 1 | 0.333 | 0 | 6 of 8  <-- NOT MATCHED
with_trail_1 | exact | 2 | 2 | 0 | 7 of 8  <-- NOT MATCHED
with_trail_3 | exact | 2 | 2 | 0 | 7 of 8  <-- NOT MATCHED
with_trail_5 | exact | 0 | 0 | 0 | 8 of 8
with_trail_15 | exact | 0 | 0 | 0 | 8 of 8
dist_1 | exact | 0.393 | 0.393 | 0 | 0 of 8  <-- NOT MATCHED
dist_3 | exact | 0.84 | 0.84 | 0 | 0 of 8  <-- NOT MATCHED
dist_5 | exact | 0.17 | 0.17 | 0 | 0 of 8  <-- NOT MATCHED
dist_15 | exact | 0.0906 | 0.0538 | 0 | 0 of 8  <-- NOT MATCHED
flip_1 | exact | 180 | 1.46 | 0 | 5 of 8  <-- NOT MATCHED
flip_3 | exact | 720 | 0.856 | 0 | 6 of 8  <-- NOT MATCHED
flip_5 | exact | 300 | 0.0482 | 0 | 7 of 8  <-- NOT MATCHED
flip_15 | exact | 0 | 0 | 0 | 8 of 8
bkk_AS-FADE | exact | 0 | 0 | 0 | 8 of 8
bkk_AS-PNF | exact | 0 | 0 | 0 | 8 of 8
bkk_AS-RSI | exact | 0 | 0 | 0 | 8 of 8
bkk_KO-FADE | exact | 0 | 0 | 0 | 8 of 8
bkk_KO-FIB | exact | 0 | 0 | 0 | 8 of 8
bkk_KO-RVWB | exact | 0 | 0 | 0 | 8 of 8
bkk_KO-V3B16 | exact | 0 | 0 | 0 | 8 of 8
```
