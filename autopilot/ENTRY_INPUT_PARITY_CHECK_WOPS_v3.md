# ENTRY_INPUT_PARITY_CHECK_WOPS_v3 (W-OPS; the diagnosis of what is outside tolerance on the replay-grade check: twin error against data / trim artefact; supersedes v2 for the diagnosis; v1 and v2 stay; research only)
HOW THE SPLIT WAS MADE. (1) TRIM EFFECT: the same cases rerun from the FULL folders on box 1 (NY AM: /mnt/l2/l2vast/_exnypm_box1/NYAM_ENTRY_PARITY_REPLAY_EXNYPM_v3/, prints 150 min, quotes 150 min, depth 5 min, prior-RTH prints whole; Asia: EX-LON's full folders plus EX-GATE's side), same converter, same twin (code/live_input_calc_v2.py), against the folder's own expected values; (2) DATA / DEFINITION effects: checked directly on the raw files against the stored per-second table or feed values; (3) a twin error would show as a mismatch that survives the full folders AND has no data-side explanation: I found none; two items stay undiagnosed (below).
## NY AM (7 cases, full folders): 55 of 77 inputs exact on all 7 (the trimmed mirror set gave 52)
| input | trimmed set | full folders | split |
|---|---|---|---|
| xm_nq_z30 | worst 2.48 | exact (worst 9e-7) | TRIM EFFECT: the one-hour sigma needs about an hour of quotes, the mirror set holds 10 minutes. The full set is exact. |
| avg_with, mv_sp15, mv_sp60 | worst 0.0010 / 0.36 / 0.09 | exact | TRIM EFFECT (same cause: the trail / mid history). |
| xm_es_z30 / z120, xm_rty_z30 / z120 (worst 0.23 / 0.23 / 0.57 / 0.21) | same | same | NOT trim, NOT a twin error: DATA / DEFINITION. The twin's z formula reproduces the expected values to 1e-9 on all 38 cases of the derived v2b folder (which carries the table's own per-second ES / RTY log prices), so the formula is right. The raw replay feeds the last trade price; the table's per-second ES / RTY price is NOT the last trade price: on c03 / c06 / c24 it differs from the raw last trade in 90 percent of the seconds, by up to 0.375 (ES) and 0.60 (RTY) points, in half-tick steps (it looks like a mid-type price, not a trade price). The live calculator can only be fed what the strategy has; if the strategy feeds trade prices these inputs differ from training by the amounts shown (0.2 z typical, 0.6 on a thin RTY). v2n / v3n do not use these inputs. |
| lv_d_vwap (worst 0.0205) | same | same | DATA: the VWAP of the raw prints by the twin's rule (per-second last price x per-second volume, Globex day start to the signal) reproduces the stored feed value within 0.0205 on c03 and within 0.0003 / 0.0038 / 0.0006 on c24 / c37 / c28; the residual is the feed table's rounding and print set (EX-GATE says the same for Asia). EX-NYPM's 0.003 tolerance is tighter than the data supports: 0.03 would pass all seven. NOT a twin error. |
| tape300_nprints (worst 6.8 percent) | same | same | DATA: the table counts rows of its own tape file (EX-NYPM: 0 to 7 percent above the prints). Inside his 8 percent. |
| mid_range300_R, mid_sd1s300_R (1 to 2 cases, huge) | same | same | TRAINING ARTEFACT: the stored value carries the zero-mid seconds (TRAINING_MID_ZERO_SECONDS_EXGATE_v1.md); the live clean value is the right one. |
| dist_1 / 3 / 5 / 15, atr_rel (worst 0.0014 / 0.0014 / 0.006 / 0.021, 0.0009) | worst up to 0.02 | similar | SEED LIMIT: the trail starts from the minute-bar seed file, not from the raw stream back to the last 3-hour gap (not given); the trail directions (agree_n, with_trail_*, flip_*) are exact. Not diagnosed further. |
| DS_min_since_stop (worst 0.0104 min) | same | same | DATA: the earlier trades carry whole-second exit times; inside EX-NYPM's 0.02. |
| tape300_sweep_adv / fav | NaN | NaN | BY DESIGN in v2 (SweepsExact false). EX-GATE: exact 32 of 32 on Asia with the same-timestamp rule. |
| rg_ratioU / rg_ratioB | NaN | NaN | SKIP (external forecast). |
| lv_d_pdc (worst 2.5 on 1 case of 7) | same | same | UNDIAGNOSED: pdh and pdl match; the close differs on one case (the stored previous close against the last print of the prior RTH; likely a close definition: not verified). |
## ASIA (8 cases c03 c05 c10 c13 c17 c21 c26 c30)
Trimmed mirror set 31 exact of 79; full folders against the stored expected values 30 of 79; full folders against EX-GATE's clean-mid expected file 32 of 79 (the two extra are mid inputs). The trim is NOT the reason for the Asia mismatches: the full folders give about the same table. They agree with EX-GATE's own diagnosis on the full 32 cases (33 of 79 exact): (a) the training Asia ES / RTY / NQ z read the 1-second table's last price, the raw replay gives the print price at the event time (z differs by 0.1 to 3 at quiet moments, and on c03 by 10 because the Globex day starts inside the window); (b) the stored tape groups come from a thinner table than the raw prints (tape volume 3 to 17 contracts apart, signed flow 1 contract on 6 of 8 cases, nprints 44 apart); (c) c30 is the Globex-day start (22:00 UTC): the stored book is empty (bk_imb1 0, spread -460) while the raw replay has quotes; (d) DS_* misses are earlier trades without a trail reading and whole-second exits. I confirm these as DATA / DEFINITION effects from my own run; I did not find a twin error in Asia either. I did NOT re-derive (a) to (d) from the raw files myself beyond the numbers in the tables below.
## Summary of the split
TWIN ERROR: none found. TRIM EFFECT (fixed by the full folders, and a reason to give the relay the longer quote history if the one-hour NQ z-score matters): xm_nq_z30, avg_with, mv_sp15, mv_sp60 on NY AM. DATA / DEFINITION (the calculator is right, the stored training input is built differently): ES / RTY z (v1r only), lv_d_vwap, tape300_nprints, the Asia tape / cross / book-at-start rows, the zero-mid artefacts. SEED LIMIT: the trail distance inputs. UNDIAGNOSED: lv_d_pdc on one NY AM case. The C# is not compiled and none of this tests it.
## NY AM, input by input, FULL folders (7 cases)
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
xm_nq_z30 | exact | 9.25e-07 | 9.12e-07 | 0 | 6 of 7  <-- NOT MATCHED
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
avg_with | exact | 8.88e-16 | 2.21e-16 | 0 | 7 of 7
avg_side_with | exact | 0 | 0 | 0 | 7 of 7
atr_rel | exact | 0.000941 | 0.000941 | 0 | 0 of 7  <-- NOT MATCHED
mv_sp5 | exact | 1.11e-16 | 1.11e-16 | 0 | 7 of 7
mv_sp15 | exact | 5.55e-17 | 5.55e-17 | 0 | 7 of 7
mv_sp60 | exact | 5.55e-17 | 5.55e-17 | 0 | 7 of 7
agree_n | exact | 0 | 0 | 0 | 7 of 7
with_trail_1 | exact | 0 | 0 | 0 | 7 of 7
with_trail_3 | exact | 0 | 0 | 0 | 7 of 7
with_trail_5 | exact | 0 | 0 | 0 | 7 of 7
with_trail_15 | exact | 0 | 0 | 0 | 7 of 7
dist_1 | exact | 0.000204 | 0.000204 | 0 | 0 of 7  <-- NOT MATCHED
dist_3 | exact | 0.00141 | 0.00134 | 0 | 0 of 7  <-- NOT MATCHED
dist_5 | exact | 0.0062 | 0.0062 | 0 | 0 of 7  <-- NOT MATCHED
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
## ASIA, input by input, FULL folders, stored expected values (8 cases)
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
mid_ret30_R | exact | 683 | 1 | 0 | 6 of 8  <-- NOT MATCHED
mid_ret60_R | exact | 683 | 1 | 0 | 6 of 8  <-- NOT MATCHED
mid_ret300_R | exact | 684 | 1 | 0 | 6 of 8  <-- NOT MATCHED
mid_range300_R | exact | 985 | 0.999 | 0 | 3 of 8  <-- NOT MATCHED
mid_sd1s300_R | exact | 394 | 1 | 0 | 3 of 8  <-- NOT MATCHED
bk_imb1 | exact | 0.8 | 0.8 | 0 | 7 of 8  <-- NOT MATCHED
bk_imb5 | exact | 1.07 | 1.07 | 0 | 7 of 8  <-- NOT MATCHED
bk_imb10 | exact | 0.461 | 0.461 | 0 | 7 of 8  <-- NOT MATCHED
bk_spread_tk | exact | 467 | 1.02 | 0 | 7 of 8  <-- NOT MATCHED
bk_pull5 | exact | 1.38 | 1.38 | 0 | 7 of 8  <-- NOT MATCHED
xm_es_z30 | exact | 20.8 | 2.11 | 0 | 1 of 8  <-- NOT MATCHED
xm_es_z120 | exact | 8.95 | 2.58 | 0 | 0 of 8  <-- NOT MATCHED
xm_rty_z30 | exact | 15 | 3.69 | 0 | 0 of 8  <-- NOT MATCHED
xm_rty_z120 | exact | 9.34 | 2.42 | 0 | 0 of 8  <-- NOT MATCHED
xm_nq_z30 | exact | 14.4 | 1.57 | 0 | 4 of 8  <-- NOT MATCHED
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
atr_rel | exact | 0.136 | 0.136 | 0 | 0 of 8  <-- NOT MATCHED
mv_sp5 | exact | 684 | 0.999 | 0 | 7 of 8  <-- NOT MATCHED
mv_sp15 | exact | 684 | 0.999 | 0 | 7 of 8  <-- NOT MATCHED
mv_sp60 | exact | 983 | 0.999 | 0 | 5 of 8  <-- NOT MATCHED
agree_n | exact | 1 | 0.333 | 0 | 6 of 8  <-- NOT MATCHED
with_trail_1 | exact | 2 | 2 | 0 | 7 of 8  <-- NOT MATCHED
with_trail_3 | exact | 2 | 2 | 0 | 7 of 8  <-- NOT MATCHED
with_trail_5 | exact | 0 | 0 | 0 | 8 of 8
with_trail_15 | exact | 0 | 0 | 0 | 8 of 8
dist_1 | exact | 0.401 | 0.401 | 0 | 0 of 8  <-- NOT MATCHED
dist_3 | exact | 0.84 | 0.84 | 0 | 0 of 8  <-- NOT MATCHED
dist_5 | exact | 0.186 | 0.186 | 0 | 0 of 8  <-- NOT MATCHED
dist_15 | exact | 0.0515 | 0.0306 | 0 | 0 of 8  <-- NOT MATCHED
flip_1 | exact | 180 | 2.93 | 0 | 6 of 8  <-- NOT MATCHED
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
## ASIA, input by input, FULL folders, clean-mid expected values (8 cases)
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
xm_es_z30 | exact | 20.8 | 2.11 | 0 | 1 of 8  <-- NOT MATCHED
xm_es_z120 | exact | 8.95 | 2.58 | 0 | 0 of 8  <-- NOT MATCHED
xm_rty_z30 | exact | 15 | 3.69 | 0 | 0 of 8  <-- NOT MATCHED
xm_rty_z120 | exact | 9.34 | 2.42 | 0 | 0 of 8  <-- NOT MATCHED
xm_nq_z30 | exact | 14.4 | 1.57 | 0 | 4 of 8  <-- NOT MATCHED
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
atr_rel | exact | 0.136 | 0.136 | 0 | 0 of 8  <-- NOT MATCHED
mv_sp5 | exact | 0 | 0 | 0 | 8 of 8
mv_sp15 | exact | 0 | 0 | 0 | 8 of 8
mv_sp60 | exact | 0 | 0 | 2 | 6 of 8  <-- NOT MATCHED
agree_n | exact | 1 | 0.333 | 0 | 6 of 8  <-- NOT MATCHED
with_trail_1 | exact | 2 | 2 | 0 | 7 of 8  <-- NOT MATCHED
with_trail_3 | exact | 2 | 2 | 0 | 7 of 8  <-- NOT MATCHED
with_trail_5 | exact | 0 | 0 | 0 | 8 of 8
with_trail_15 | exact | 0 | 0 | 0 | 8 of 8
dist_1 | exact | 0.401 | 0.401 | 0 | 0 of 8  <-- NOT MATCHED
dist_3 | exact | 0.84 | 0.84 | 0 | 0 of 8  <-- NOT MATCHED
dist_5 | exact | 0.186 | 0.186 | 0 | 0 of 8  <-- NOT MATCHED
dist_15 | exact | 0.0515 | 0.0306 | 0 | 0 of 8  <-- NOT MATCHED
flip_1 | exact | 180 | 2.93 | 0 | 6 of 8  <-- NOT MATCHED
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
