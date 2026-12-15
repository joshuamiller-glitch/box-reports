NOTE (first line): AS_v1 sums were stale: do not use v1. The Asia parity folder is EVERY_SECOND_PARITY_EXLON_PACK_AS_v2 (same files, fresh SHA256SUMS). This page replaces ..._ASIA_EXLON_v1.md.

# EVERY_SECOND_INPUT_RECIPES_PACK41_ASIA_EXLON_v1 (EX-LON, 15 Dec 2026; the 41 inputs the ASIA pack_v1_60s_r3 packs read; research only)
## THE ANSWERS FIRST
1. MISSING INPUTS (the relay's question). TRAINING: the LINEAR member replaced a missing RAW input by 0.0 BEFORE the standardiser; the TREE member (path) got NaN and used the default direction stored in each split (LightGBM missing handling; the tree JSON has default_left and the missing type); the STATE member never has a missing input. The r2 test files did NOT follow this (the linear member got NaN and gave no answer; the test vectors were zero-filled for the trees too): r2 is WRONG as shipped; r3 folders (bundle_every_second_{AS,LO}_manage_pack_v1_60s_r3 and _nostate_r3) follow the training rule: sequences and vectors keep blank cells where an input is undefined, the linear member imputes 0.0 on the raw input (model_linear.json key `impute`), the path member passes NaN to the trees. Manifest key `missing_rule` replaces `missing_value`.
2. WHERE INPUTS ARE UNDEFINED (per book, below): opT, pkT, gbT, T_over_R are undefined only for a book with no target; F1..F6 are NaN when a 1-minute bar is missing at either of the two bar times. At those rows ALL three members answer (the linear member with 0.0 imputed): the vote is NOT 'path + state only'.
3. THE veto COLUMN: 1 when a LET_IT_RUN veto test is true by the S-th-largest rule among the voters that answered, whether or not a rung was otherwise true; new column veto_blocked = 1 when the veto was true AND a PAY / PROTECT condition would otherwise have held. (In r2 the column was 0 on some rows where the odds cleared the line because of the NaN linear output.)

## Per-book table of undefined inputs (share of per-second rows with the input NaN; 0 = defined everywhere)
| book | trades | rows | target defined (trades) | median stop points | median target points | inputs with NaN share > 0 (share of rows) |
|---|---|---|---|---|---|---|
| AS-FADE | 2184 | 7446860 | 2184 of 2184 | 45.0 | 45.0 | F1_es5 0.0154; F2_es2 0.0082; F3_rty5 0.1401; F4_ym5 0.0988; F5_j65 0.0893; F6_esnq5 0.0166 |
| AS-PNF | 1072 | 10568082 | 1072 of 1072 | 45.0 | 45.0 | F1_es5 0.0081; F2_es2 0.0052; F3_rty5 0.1255; F4_ym5 0.0795; F5_j65 0.0714; F6_esnq5 0.0089 |
| AS-RSI | 502 | 2772724 | 502 of 502 | 60.0 | 60.0 | F1_es5 0.0006; F2_es2 0.0004; F3_rty5 0.1306; F4_ym5 0.0770; F5_j65 0.0546; F6_esnq5 0.0009 |
| KO-FADE | 371 | 3979138 | 371 of 371 | 60.0 | 120.0 | F1_es5 0.0029; F2_es2 0.0030; F3_rty5 0.1767; F4_ym5 0.0985; F5_j65 0.0498; F6_esnq5 0.0045 |
| KO-FIB | 1265 | 8754506 | 1265 of 1265 | 30.0 | 120.0 | F1_es5 0.0017; F2_es2 0.0016; F3_rty5 0.1478; F4_ym5 0.0884; F5_j65 0.0614; F6_esnq5 0.0026 |
| KO-RVWB | 1356 | 7289139 | 1356 of 1356 | 60.0 | 60.0 | F1_es5 0.0030; F2_es2 0.0028; F3_rty5 0.1274; F4_ym5 0.0754; F5_j65 0.0570; F6_esnq5 0.0038 |
| KO-V3B16 | 397 | 2324154 | 397 of 397 | 60.0 | 60.0 | F1_es5 0.0032; F2_es2 0.0032; F3_rty5 0.1354; F4_ym5 0.0674; F5_j65 0.0457; F6_esnq5 0.0035 |

ASIA AS-PNF has NO TARGET in the event files (tgt blank on 1,073 of 1,073 trades). My Asia build FILLED target = stop points (45) for it, so in training and in the pack opT = opR, pkT = pkR, gbT = N1_pbR and T_over_R = 1.0 for AS-PNF (no NaN); all other Asia books have their own target. If the strategy has no target for AS-PNF it must send target = stop (45 points) for these four inputs to match training. London LO-BOND was NOT filled (NaN): the two sessions were built differently; said here plainly.

## stop_dist_stops: pack proxy against training
Asia: mean absolute difference 0.0124 over 2,604,132 sampled decision rows (median 0.0056, p95 0.0500, p99 0.0958, max 1.967; 4.6 % of rows differ by more than 0.05). The pack and the parity files use opR - stop_now_R (= 1 + opR in the bare state); training used the engine value at the decision row (the engine price at the decision row, not the per-second last print). The state replay in the packs does not depend on it beyond the path / linear input.

## The 41 inputs (36 model inputs + 5 state inputs)
| # | input | recipe | arithmetic (short) | missing | member rule |
|---|---|---|---|---|---|
| 1 | opT | v1b section 2 (first bullet) | op x R / Tg; NaN when the book has no target | undefined: trees NaN | trees NaN; linear 0.0 |
| 2 | pkT | v1b section 2 | pk x R / Tg; NaN when no target | undefined: trees NaN | trees NaN; linear 0.0 |
| 3 | gbT | v1b section 2 | (pk - op) x R / Tg; NaN when no target | undefined: trees NaN | trees NaN; linear 0.0 |
| 4 | opR | v1b section 2 | s x (px - entry_px) / R (stops), per-second last-print grid | never | - |
| 5 | pkR | v1b section 2 | running max of max(fav, 0), fav from per-second hi / lo | never | - |
| 6 | wR | v1b section 2 | running max of the adverse excursion (also feeds dist_to_low_s) | never | - |
| 7 | age_s | v1b section 2 | t = seconds since the fill PRINT (float) | never | - |
| 8 | T_over_R | v1b section 2 | Tg / R (static); NaN when no target | undefined: trees NaN | trees NaN; linear 0.0 |
| 9 | side | v1b section 2 | +1 long / -1 short (static) | never | - |
| 10 | bookc | v1b section 2 (map) / London page section 2 | AS-PNF 2, AS-RSI 3, KO-FADE 4, AS-FADE 5, KO-V3B16 6, KO-FIB 0, KO-RVWB 1, LO-CRUDE 7, LO-BOND 8, kolnb09 9, other 9 (static) | never | - |
| 11 | et_min_cont | v1b section 0b (Asia) / London page section 1 | (hrc + t/3600) x 60, hrc = hr0 + 24 if hr0 < 12; hr0 from the entry_utc ET wall clock, whole minutes | never | - |
| 12 | tosess_end | v1b section 0b (Asia) / London page section 1 | Asia max(0, (26 - (hrc + t/3600)) x 60); London max(0, (8.5 - (hr0 + t/3600)) x 60) | never | - |
| 13 | N1_pbR | v1b section 2 | pk - op | never | - |
| 14 | N2_sec_best | v1b section 2 | t - ib, ib = last row at which the running best was set or tied | never | - |
| 15 | N3_dstopR | v1b section 2 | 1 + op (proxy for the distance to the original stop) | never | - |
| 16 | N4_chg30R | v1b section 2 | s x (px[t] - px[max(0, t-30)]) / R | never | - |
| 17 | N5_chg60R | v1b section 2 | same with 60 | never | - |
| 18 | N10_half_done | v1b section 2 | bare trades in these packs: 0 on every row (no half sale in the bare replay) | never | - |
| 19 | N11_lots_share | v1b section 2 | bare trades in these packs: 1 on every row | never | - |
| 20 | F1_es5 | v1b section 2 (F bullet) | s x percent change of the ES 1-min close over 5 bars, bar start floor((D-61)/60) x 60; both bars must exist; instrument_id change = 0 | undefined: NaN when a bar is missing | NaN when a bar is missing |
| 21 | F2_es2 | v1b section 2 | same, ES, 2 bars | undefined: NaN when a bar is missing | NaN when a bar is missing |
| 22 | F3_rty5 | v1b section 2 | same, RTY, 5 bars | undefined: NaN when a bar is missing | NaN when a bar is missing |
| 23 | F4_ym5 | v1b section 2 | same, YM, 5 bars | undefined: NaN when a bar is missing | NaN when a bar is missing |
| 24 | F5_j65 | v1b section 2 | same, 6J, 5 bars | undefined: NaN when a bar is missing | NaN when a bar is missing |
| 25 | F6_esnq5 | v1b section 2 | s x (ES 5-bar percent change - NQ 5-bar percent change) | undefined: NaN when a bar is missing | NaN when a bar is missing |
| 26 | N6_d30 | v1b section 2 | s x sum(sv over rows t-29..t) / max(sum(tv), 1), 0 if no volume | never | - |
| 27 | N7_d60 | v1b section 2 | same over 60 rows | never | - |
| 28 | N8_pace30 | v1b section 2 | min(10, (n30/30) / max(n300/300, 1e-12)) if n300 > 0 else 0 | never | - |
| 29 | N9_big30 | v1b section 2 | volume share of prints with size >= 10 over 30 rows | never | - |
| 30 | N12_rng60R | v1b section 2 | (max hi - min lo over rows t-59..t) / R | never | - |
| 31 | chg10R | v1b section 1 | s x (px[t] - px[max(0, t-10)]) / R | never | - |
| 32 | flow300 | v1b section 1 | s x S / max(V, 1) over rows t-299..t (S signed volume, V total volume; 0 if V = 0) | never | - |
| 33 | uw_s | v1b section 1 | seconds under water in a row (0 at or above entry) | never | - |
| 34 | closes_against | v1b section 1 | count of completed age-minutes closing against the trade | never | - |
| 35 | dist_to_low_s | v1b section 1 | t - j, j = last row at which the adverse extreme was set or tied | never | - |
| 36 | stop_dist_stops | NEW (pack input) | PACK: opR - stop_now_R in R (bare trade: 1 + opR). TRAINING used the engine working-stop distance at the decision row / risk0 (EX-GATE V2 label column); difference measured below | never | - |
| 37 | openR | NEW (alias) | = opR (the verifier / windows use this name) | never | - |
| 38 | bestR | NEW (alias) | = pkR | never | - |
| 39 | progress | NEW (state-member axis) | opR / T_over_R when T_over_R > 0, else opR (divisor 1.0 when the target is undefined) | never | - |
| 40 | lots_open_share | NEW (state input) | lots open now / lots at the fill (1.0 until a sale) | never | - |
| 41 | stop_now_R | NEW (state input) | working stop in R from the entry (-1 original; 0, -0.25, -0.5 after a stop move; the packs never move it) | never | - |

Recipes are in autopilot/EVERY_SECOND_INPUT_RECIPES_EXLON_v1b.md (Asia base; sections 0, 0b, 1, 2, 3 hold rule) and EVERY_SECOND_INPUT_RECIPES_LONDON_EXLON_v1.md (London clock inputs and bookc). The hold rule on a no-print second is v1b section 3.

## Parity folder (raw prints in, 41 inputs out at 17 significant digits)
autopilot/EVERY_SECOND_PARITY_EXLON_PACK_AS_v2/ (SHA256SUMS inside): trades.csv, prints.csv (raw NQ prints from the fill print), minute_bars.csv, inputs_every_second.csv (43 columns: tix, t, the 36 model inputs, then stop_dist_stops, openR, bestR, progress, lots_open_share, stop_now_R; every second to the exit). Example: ASIA trade tix 3630, the first three seconds at 17 digits:
```
tix,t,opT,pkT,gbT,opR,pkR,wR,age_s,T_over_R,side,bookc,et_min_cont,tosess_end,N1_pbR,N2_sec_best,N3_dstopR,N4_chg30R,N5_chg60R,N10_half_done,N11_lots_share,F1_es5,F2_es2,F3_rty5,F4_ym5,F5_j65,F6_esnq5,N6_d30,N7_d60,N8_pace30,N9_big30,N12_rng60R,chg10R,flow300,uw_s,closes_against,dist_to_low_s,stop_dist_stops,openR,bestR,progress,lots_open_share,stop_now_R
3630,0,-0.033333333333333333,0,0.033333333333333333,-0.033333333333333333,0,0.033333333333333333,0,1,1,3,1242,318.00000000000006,0.033333333333333333,0,0.96666666666666667,0,0,0,1,0.035889460461779876,0.027911798716062641,0.071732795337364763,0.031394357985381482,0.043465662126918048,-0.016551788950991408,-1,-1,10,0,0.012500000000000001,0,-1,1,0,0,0.96666666666666667,-0.033333333333333333,0,-0.033333333333333333,1,-1
3630,1,-0.029166666666666667,0,0.029166666666666667,-0.029166666666666667,0,0.041666666666666664,1,1,1,3,1242.0166666666667,317.98333333333335,0.029166666666666667,1,0.97083333333333333,0.0041666666666666666,0.0041666666666666666,0,1,0.035889460461779876,0.027911798716062641,0.071732795337364763,0.031394357985381482,0.043465662126918048,-0.016551788950991408,-0.63636363636363635,-0.63636363636363635,10,0,0.020833333333333332,0.0041666666666666666,-0.63636363636363635,2,0,0,0.97083333333333333,-0.029166666666666667,0,-0.029166666666666667,1,-1
3630,2,-0.029166666666666667,0,0.029166666666666667,-0.029166666666666667,0,0.041666666666666664,2,1,1,3,1242.0333333333333,317.96666666666681,0.029166666666666667,2,0.97083333333333333,0.0041666666666666666,0.0041666666666666666,0,1,0.035889460461779876,0.027911798716062641,0.071732795337364763,0.031394357985381482,0.043465662126918048,-0.016551788950991408,-0.63636363636363635,-0.63636363636363635,10,0,0.020833333333333332,0.0041666666666666666,-0.63636363636363635,3,0,1,0.97083333333333333,-0.029166666666666667,0,-0.029166666666666667,1,-1
```
