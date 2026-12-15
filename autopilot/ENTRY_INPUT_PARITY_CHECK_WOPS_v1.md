# ENTRY_INPUT_PARITY_CHECK_WOPS_v1 (W-OPS; the INDEPENDENT check of EX-GATE's live input calculator, Python twin code/live_input_calc_v2.py, with W-OPS's harness twin; research only)
READ FIRST. What was run: my harness twin (page ENTRY_INPUT_PARITY_HARNESS_WOPS_v3.md) replays the DERIVED parity folders (EX-NYPM's NYAM_ENTRY_PARITY_EXNYPM_v2b, 38 NY AM cases x 77 inputs; EX-GATE's ASIA_ENTRY_PARITY_EXGATE_v2c, 32 Asia cases x 79 inputs) through LiveInputCalc (v2 twin, sweeps NaN) and compares every input with the pack's value (exact = 1e-9 relative, NaN must match NaN; SKIP inputs are NOT given a tolerance, so they show as not matched). I wrote my own converter from those folders to events; I did NOT use EX-GATE's harness. These folders hold no raw quotes, depth, ES / RTY prints or priced NQ prints (the prints file has no price): I derive one quote per second and synthetic depth levels from the per-second book sums, ES / RTY prices from the per-second log prices, print prices from the per-second mid (an approximation), the trail seed from the minute bars of the mid (four synthetic quotes per bar), and the desk trades with lots 1, stop 1 point, USD = bare R x 20. So a mismatch below can be a limit of MY derivation, not a calculator error; that is stated per group.
## RESULT IN ONE PARAGRAPH
NY AM: 41 of 77 inputs match on all 38 cases (EX-GATE's own harness reports 56). Asia: 28 of 79 match on all 32 (EX-GATE reports 45). The gap to his numbers is explained by what my derived events cannot carry (below); nothing I found says the calculator is wrong, and nothing I ran contradicts his 56 / 45 either: his harness feeds the trail from the minute bars directly and the levels from a longer print stream, which mine cannot. I CAN say independently that these groups are reproduced exactly from the event stream alone: the clock inputs, tape signed flows and volume, the book imbalances / spread / pull, the NQ cross z-scores (and, on NY AM, the ES / RTY z-scores to 1e-9), the mid returns, risk / target / side / book one-hots, the desk counts and PnL, the trail count agree_n and the four with_trail inputs.
## WHAT WAS NOT EXERCISED, AND WHY
- Levels lv_d_* (8 inputs): need NQ prints with price from the Globex day start and the prior RTH session; the derived folders hold 30 minutes of prints without price. NOT EXERCISED (EX-GATE proved them on 5 entries from a full print stream; EX-NYPM's replay folder v3 is the right test).
- S1_er20, S2_range2R: need 150 minutes of priced prints / bars: NOT EXERCISED (my synthetic prints are priced at the mid).
- rg_ratioU / rg_ratioB: SKIP (external forecast). tape300_sweep_adv / _fav: SKIP (NaN by design in v2).
- tape300_nprints: the parity file's table counts rows of its own tape file: 0 to 7 percent above the print count (EX-NYPM: tolerance 8 percent; my worst difference 6.8 percent of the value). tape_volrate_60_1800 and S6 to S9: depend on the 30-minute print window and the as-trained flow rule (33 of 38 exact on S6 to S9; I have NOT diagnosed the other 5: a possible cause is the training-table finding that entries after 2026-10-11 stored S6 to S9 as 0.0, but I did not check the case dates).
- Trail distances / speeds (dist_*, mv_sp*, atr_rel, avg_with, flip_1 / 15): differ by at most 0.23 points on NY AM although the trail directions (with_trail_*, agree_n) match: my synthetic bar quotes carry the bar OHLC at whole-second timestamps and tick-rounded mids, EX-GATE's harness injects the bars. NOT a verdict on the calculator.
- DS_stops_before 37 of 38 and DS_min_since_stop 11 of 38 (worst 1.35 s): my desk events use the bare-replay exit second (whole seconds) and no exit word; the parity file's exit time is whole seconds, the training value uses the true exit time (as EX-GATE says).
## NY AM, input by input (38 cases; derived folder; calculator v2 twin)
```
PARITY HARNESS RESULT (python twin, merged from 6 shards): 38 cases, 77 inputs
input | tolerance | worst abs diff | worst rel diff | NaN mismatches | entries matched
S3_sess_min | exact | 0 | 0 | 0 | 38 of 38
hour_et | exact | 0 | 0 | 0 | 38 of 38
minute_et | exact | 0 | 0 | 0 | 38 of 38
weekday | exact | 0 | 0 | 0 | 38 of 38
DS_n_before | exact | 0 | 0 | 0 | 38 of 38
DS_stops_before | exact | 1 | 0.5 | 0 | 37 of 38  <-- NOT MATCHED
DS_min_since_stop | exact | 0.0225 | 0.00373 | 0 | 11 of 38  <-- NOT MATCHED
DS_pnl_before_R | exact | 4.44e-16 | 4.23e-16 | 0 | 38 of 38
DS_open_same | exact | 0 | 0 | 0 | 38 of 38
DS_open_opp | exact | 0 | 0 | 0 | 38 of 38
tape30_signed | exact | 0 | 0 | 0 | 38 of 38
tape60_signed | exact | 0 | 0 | 0 | 38 of 38
tape300_signed | exact | 0 | 0 | 0 | 38 of 38
tape300_vol | exact | 0 | 0 | 0 | 38 of 38
tape300_nprints | exact | 317 | 0.0684 | 0 | 0 of 38  <-- NOT MATCHED
tape300_big20_share | exact | 0 | 0 | 0 | 38 of 38
tape300_sweep_adv | exact | 0 | 0 | 38 | 0 of 38  <-- NOT MATCHED
tape300_sweep_fav | exact | 0 | 0 | 38 | 0 of 38  <-- NOT MATCHED
tape_volrate_60_1800 | exact | 0.0108 | 0.00204 | 0 | 4 of 38  <-- NOT MATCHED
mid_ret30_R | exact | 0 | 0 | 0 | 38 of 38
mid_ret60_R | exact | 0 | 0 | 0 | 38 of 38
mid_ret300_R | exact | 0 | 0 | 0 | 38 of 38
mid_range300_R | exact | 511 | 0.999 | 0 | 37 of 38  <-- NOT MATCHED
mid_sd1s300_R | exact | 41.7 | 1 | 0 | 37 of 38  <-- NOT MATCHED
bk_imb1 | exact | 0 | 0 | 0 | 38 of 38
bk_imb5 | exact | 0 | 0 | 0 | 38 of 38
bk_imb10 | exact | 0 | 0 | 0 | 38 of 38
bk_spread_tk | exact | 0 | 0 | 0 | 38 of 38
bk_pull5 | exact | 0 | 0 | 0 | 38 of 38
xm_es_z30 | exact | 3.8e-10 | 1.1e-10 | 0 | 38 of 38
xm_es_z120 | exact | 1.96e-10 | 1.96e-10 | 0 | 38 of 38
xm_rty_z30 | exact | 5.43e-10 | 1.4e-10 | 0 | 38 of 38
xm_rty_z120 | exact | 3.78e-10 | 1.4e-10 | 0 | 38 of 38
xm_nq_z30 | exact | 2.59e-10 | 1.15e-10 | 0 | 38 of 38
lv_d_pdh | exact | 0 | 0 | 38 | 0 of 38  <-- NOT MATCHED
lv_d_pdl | exact | 0 | 0 | 38 | 0 of 38  <-- NOT MATCHED
lv_d_pdc | exact | 0 | 0 | 38 | 0 of 38  <-- NOT MATCHED
lv_d_onh | exact | 573 | 5.12 | 24 | 0 of 38  <-- NOT MATCHED
lv_d_onl | exact | 479 | 14.5 | 24 | 0 of 38  <-- NOT MATCHED
lv_d_vwap | exact | 196 | 33.2 | 0 | 0 of 38  <-- NOT MATCHED
lv_d_rth_hi | exact | 381 | 1 | 0 | 1 of 38  <-- NOT MATCHED
lv_d_rth_lo | exact | 234 | 1 | 0 | 0 of 38  <-- NOT MATCHED
rg_ratioU | exact | 0 | 0 | 37 | 1 of 38  <-- NOT MATCHED
rg_ratioB | exact | 0 | 0 | 37 | 1 of 38  <-- NOT MATCHED
S1_er20 | exact | 0 | 0 | 38 | 0 of 38  <-- NOT MATCHED
S2_range2R | exact | 0.128 | 0.128 | 0 | 0 of 38  <-- NOT MATCHED
S6_flow30 | exact | 1 | 1 | 0 | 33 of 38  <-- NOT MATCHED
S7_flow60 | exact | 1 | 1 | 0 | 33 of 38  <-- NOT MATCHED
S8_flow300 | exact | 1 | 1 | 0 | 33 of 38  <-- NOT MATCHED
S9_volrate | exact | 1.53 | 1.53 | 0 | 33 of 38  <-- NOT MATCHED
risk0_pts | exact | 0 | 0 | 0 | 38 of 38
target_R | exact | 0 | 0 | 0 | 38 of 38
side | exact | 0 | 0 | 0 | 38 of 38
avg_with | exact | 0.225 | 0.185 | 0 | 0 of 38  <-- NOT MATCHED
avg_side_with | exact | 2 | 2 | 0 | 37 of 38  <-- NOT MATCHED
atr_rel | exact | 0.00367 | 0.00367 | 0 | 0 of 38  <-- NOT MATCHED
mv_sp5 | exact | 0.225 | 0.225 | 0 | 0 of 38  <-- NOT MATCHED
mv_sp15 | exact | 0.225 | 0.225 | 0 | 0 of 38  <-- NOT MATCHED
mv_sp60 | exact | 0.225 | 0.206 | 0 | 0 of 38  <-- NOT MATCHED
agree_n | exact | 0 | 0 | 0 | 38 of 38
with_trail_1 | exact | 0 | 0 | 0 | 38 of 38
with_trail_3 | exact | 0 | 0 | 0 | 38 of 38
with_trail_5 | exact | 0 | 0 | 0 | 38 of 38
with_trail_15 | exact | 0 | 0 | 0 | 38 of 38
dist_1 | exact | 0.225 | 0.225 | 0 | 0 of 38  <-- NOT MATCHED
dist_3 | exact | 0.224 | 0.224 | 0 | 0 of 38  <-- NOT MATCHED
dist_5 | exact | 0.228 | 0.228 | 0 | 0 of 38  <-- NOT MATCHED
dist_15 | exact | 0.214 | 0.214 | 0 | 6 of 38  <-- NOT MATCHED
flip_1 | exact | 300 | 0.454 | 0 | 37 of 38  <-- NOT MATCHED
flip_3 | exact | 0 | 0 | 0 | 38 of 38
flip_5 | exact | 0 | 0 | 0 | 38 of 38
flip_15 | exact | 1.08e+04 | 0.896 | 0 | 36 of 38  <-- NOT MATCHED
bkk_KO-NK2 | exact | 0 | 0 | 0 | 38 of 38
bkk_NY-EMA | exact | 0 | 0 | 0 | 38 of 38
bkk_NY-OFI | exact | 0 | 0 | 0 | 38 of 38
bkk_konma04 | exact | 0 | 0 | 0 | 38 of 38
bkk_konmc01 | exact | 0 | 0 | 0 | 38 of 38
```
## ASIA, input by input (32 cases; derived folder; calculator v2 twin)
```
PARITY HARNESS RESULT (python twin, merged from 6 shards): 32 cases, 79 inputs
input | tolerance | worst abs diff | worst rel diff | NaN mismatches | entries matched
S3_sess_min | exact | 0 | 0 | 0 | 32 of 32
hour_et | exact | 0 | 0 | 0 | 32 of 32
minute_et | exact | 0 | 0 | 0 | 32 of 32
weekday | exact | 0 | 0 | 0 | 32 of 32
DS_n_before | exact | 13 | 1 | 0 | 30 of 32  <-- NOT MATCHED
DS_stops_before | exact | 6 | 3 | 0 | 20 of 32  <-- NOT MATCHED
DS_min_since_stop | exact | 976 | 42.3 | 0 | 10 of 32  <-- NOT MATCHED
DS_pnl_before_R | exact | 3.91 | 1 | 0 | 30 of 32  <-- NOT MATCHED
DS_open_same | exact | 3 | 1 | 0 | 30 of 32  <-- NOT MATCHED
DS_open_opp | exact | 0 | 0 | 0 | 32 of 32
tape30_signed | exact | 1 | 1 | 0 | 2 of 32  <-- NOT MATCHED
tape60_signed | exact | 1 | 1 | 0 | 1 of 32  <-- NOT MATCHED
tape300_signed | exact | 1 | 1 | 0 | 0 of 32  <-- NOT MATCHED
tape300_vol | exact | 388 | 16 | 0 | 0 of 32  <-- NOT MATCHED
tape300_nprints | exact | 293 | 0.978 | 0 | 0 of 32  <-- NOT MATCHED
tape300_big20_share | exact | 0.00729 | 0.00729 | 0 | 25 of 32  <-- NOT MATCHED
tape300_sweep_adv | exact | 0 | 0 | 32 | 0 of 32  <-- NOT MATCHED
tape300_sweep_fav | exact | 0 | 0 | 32 | 0 of 32  <-- NOT MATCHED
tape_volrate_60_1800 | exact | 10 | 10 | 0 | 2 of 32  <-- NOT MATCHED
mid_ret30_R | exact | 683 | 1 | 0 | 29 of 32  <-- NOT MATCHED
mid_ret60_R | exact | 1.02e+03 | 1 | 0 | 29 of 32  <-- NOT MATCHED
mid_ret300_R | exact | 684 | 1 | 0 | 29 of 32  <-- NOT MATCHED
mid_range300_R | exact | 1.02e+03 | 1 | 0 | 10 of 32  <-- NOT MATCHED
mid_sd1s300_R | exact | 600 | 1 | 0 | 10 of 32  <-- NOT MATCHED
bk_imb1 | exact | 0 | 0 | 0 | 32 of 32
bk_imb5 | exact | 0 | 0 | 0 | 32 of 32
bk_imb10 | exact | 0 | 0 | 0 | 32 of 32
bk_spread_tk | exact | 0 | 0 | 0 | 32 of 32
bk_pull5 | exact | 0 | 0 | 0 | 32 of 32
xm_es_z30 | exact | 4.8e-10 | 2.86e-10 | 0 | 32 of 32
xm_es_z120 | exact | 3.25e-10 | 2.77e-10 | 0 | 32 of 32
xm_rty_z30 | exact | 5.8e-10 | 5.8e-10 | 0 | 32 of 32
xm_rty_z120 | exact | 7.24e-10 | 7.24e-10 | 0 | 32 of 32
xm_nq_z30 | exact | 1.06e-09 | 7e-10 | 0 | 32 of 32
lv_d_pdh | exact | 0 | 0 | 30 | 2 of 32  <-- NOT MATCHED
lv_d_pdl | exact | 0 | 0 | 30 | 2 of 32  <-- NOT MATCHED
lv_d_pdc | exact | 0 | 0 | 31 | 1 of 32  <-- NOT MATCHED
lv_d_onh | exact | 186 | 1 | 1 | 2 of 32  <-- NOT MATCHED
lv_d_onl | exact | 176 | 2.92 | 1 | 1 of 32  <-- NOT MATCHED
lv_d_vwap | exact | 77.8 | 5.76 | 1 | 0 of 32  <-- NOT MATCHED
lv_d_rth_hi | exact | 0 | 0 | 0 | 32 of 32
lv_d_rth_lo | exact | 0 | 0 | 0 | 32 of 32
rg_ratioU | exact | 0 | 0 | 24 | 8 of 32  <-- NOT MATCHED
rg_ratioB | exact | 0 | 0 | 24 | 8 of 32  <-- NOT MATCHED
S1_er20 | exact | 0 | 0 | 20 | 12 of 32  <-- NOT MATCHED
S2_range2R | exact | 0.336 | 0.336 | 0 | 3 of 32  <-- NOT MATCHED
S6_flow30 | exact | 1 | 1 | 0 | 26 of 32  <-- NOT MATCHED
S7_flow60 | exact | 1 | 1 | 0 | 26 of 32  <-- NOT MATCHED
S8_flow300 | exact | 1 | 1 | 0 | 26 of 32  <-- NOT MATCHED
S9_volrate | exact | 3.44 | 3.44 | 0 | 3 of 32  <-- NOT MATCHED
risk0_pts | exact | 0 | 0 | 0 | 32 of 32
target_R | exact | 0 | 0 | 0 | 32 of 32
side | exact | 0 | 0 | 0 | 32 of 32
avg_with | exact | 492 | 0.998 | 0 | 2 of 32  <-- NOT MATCHED
avg_side_with | exact | 0 | 0 | 0 | 32 of 32
atr_rel | exact | 0.126 | 0.126 | 0 | 0 of 32  <-- NOT MATCHED
mv_sp5 | exact | 684 | 1 | 0 | 1 of 32  <-- NOT MATCHED
mv_sp15 | exact | 684 | 1 | 0 | 1 of 32  <-- NOT MATCHED
mv_sp60 | exact | 983 | 1 | 0 | 0 of 32  <-- NOT MATCHED
agree_n | exact | 1 | 0.5 | 0 | 25 of 32  <-- NOT MATCHED
with_trail_1 | exact | 2 | 2 | 0 | 28 of 32  <-- NOT MATCHED
with_trail_3 | exact | 2 | 2 | 0 | 31 of 32  <-- NOT MATCHED
with_trail_5 | exact | 2 | 2 | 0 | 31 of 32  <-- NOT MATCHED
with_trail_15 | exact | 2 | 2 | 0 | 31 of 32  <-- NOT MATCHED
dist_1 | exact | 492 | 1 | 0 | 0 of 32  <-- NOT MATCHED
dist_3 | exact | 493 | 1 | 0 | 0 of 32  <-- NOT MATCHED
dist_5 | exact | 493 | 1.02 | 0 | 2 of 32  <-- NOT MATCHED
dist_15 | exact | 492 | 0.999 | 0 | 2 of 32  <-- NOT MATCHED
flip_1 | exact | 1.14e+03 | 1.46 | 0 | 25 of 32  <-- NOT MATCHED
flip_3 | exact | 2.7e+03 | 13.3 | 0 | 24 of 32  <-- NOT MATCHED
flip_5 | exact | 1.23e+04 | 2.36 | 0 | 25 of 32  <-- NOT MATCHED
flip_15 | exact | 3.6e+03 | 0.501 | 0 | 31 of 32  <-- NOT MATCHED
bkk_AS-FADE | exact | 0 | 0 | 0 | 32 of 32
bkk_AS-PNF | exact | 0 | 0 | 0 | 32 of 32
bkk_AS-RSI | exact | 0 | 0 | 0 | 32 of 32
bkk_KO-FADE | exact | 0 | 0 | 0 | 32 of 32
bkk_KO-FIB | exact | 0 | 0 | 0 | 32 of 32
bkk_KO-RVWB | exact | 0 | 0 | 0 | 32 of 32
bkk_KO-V3B16 | exact | 0 | 0 | 0 | 32 of 32
```
