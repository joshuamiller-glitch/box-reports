# EVERY_SECOND_INPUT_RECIPES_PACK41_LONDON_EXLON_v1 (EX-LON, 15 Dec 2026; the 41 inputs the LONDON pack_v1_60s_r3 packs read; research only)
## THE ANSWERS FIRST
1. MISSING INPUTS (the relay's question). TRAINING: the LINEAR member replaced a missing RAW input by 0.0 BEFORE the standardiser; the TREE member (path) got NaN and used the default direction stored in each split (LightGBM missing handling; the tree JSON has default_left and the missing type); the STATE member never has a missing input. The r2 test files did NOT follow this (the linear member got NaN and gave no answer; the test vectors were zero-filled for the trees too): r2 is WRONG as shipped; r3 folders (bundle_every_second_{AS,LO}_manage_pack_v1_60s_r3 and _nostate_r3) follow the training rule: sequences and vectors keep blank cells where an input is undefined, the linear member imputes 0.0 on the raw input (model_linear.json key `impute`), the path member passes NaN to the trees. Manifest key `missing_rule` replaces `missing_value`.
2. WHERE INPUTS ARE UNDEFINED (per book, below): opT, pkT, gbT, T_over_R are undefined only for a book with no target; F1..F6 are NaN when a 1-minute bar is missing at either of the two bar times. At those rows ALL three members answer (the linear member with 0.0 imputed): the vote is NOT 'path + state only'.
3. THE veto COLUMN: 1 when a LET_IT_RUN veto test is true by the S-th-largest rule among the voters that answered, whether or not a rung was otherwise true; new column veto_blocked = 1 when the veto was true AND a PAY / PROTECT condition would otherwise have held. (In r2 the column was 0 on some rows where the odds cleared the line because of the NaN linear output.)

## Per-book table of undefined inputs (share of per-second rows with the input NaN; 0 = defined everywhere)
| book | trades | rows | target defined (trades) | median stop points | median target points | inputs with NaN share > 0 (share of rows) |
|---|---|---|---|---|---|---|
| LO-BOND | 1311 | 6604472 | 0 of 1311 | 120.0 | nan | opT 1.0000; pkT 1.0000; gbT 1.0000; T_over_R 1.0000; F1_es5 0.0020; F2_es2 0.0020; F3_rty5 0.0194; F4_ym5 0.0126; F5_j65 0.0235; F6_esnq5 0.0021 |
| LO-CRUDE | 796 | 2110389 | 796 of 796 | 90.0 | 30.0 | F1_es5 0.0015; F2_es2 0.0015; F3_rty5 0.0152; F4_ym5 0.0129; F5_j65 0.0246; F6_esnq5 0.0018 |
| kolnb09 | 749 | 2786664 | 749 of 749 | 60.0 | 40.0 | F3_rty5 0.0147; F4_ym5 0.0106; F5_j65 0.0305 |

LONDON LO-BOND has NO TARGET (the event files carry no target for B2: 1,311 of 1,311 trades): opT, pkT, gbT, T_over_R are NaN on EVERY row of that book in training, in the cells and in the pack; progress = opR for it. If live supplies a target for LO-BOND the inputs would differ from training: the strategy must send NaN there.

## stop_dist_stops: pack proxy against training
London: mean absolute difference 0.0064 over 978,281 sampled decision rows (median 0.0042, p95 0.0229, p99 0.0417, max 0.875; 0.63 % of rows differ by more than 0.05). The pack and the parity files use opR - stop_now_R (= 1 + opR in the bare state); training used the engine value at the decision row (the engine price at the decision row, not the per-second last print). The state replay in the packs does not depend on it beyond the path / linear input.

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
autopilot/EVERY_SECOND_PARITY_EXLON_PACK_LO_v1/ (SHA256SUMS inside): trades.csv, prints.csv (raw NQ prints from the fill print), minute_bars.csv, inputs_every_second.csv (43 columns: tix, t, the 36 model inputs, then stop_dist_stops, openR, bestR, progress, lots_open_share, stop_now_R; every second to the exit). Example: LONDON trade tix 1855, the first three seconds at 17 digits:
```
tix,t,opT,pkT,gbT,opR,pkR,wR,age_s,T_over_R,side,bookc,et_min_cont,tosess_end,N1_pbR,N2_sec_best,N3_dstopR,N4_chg30R,N5_chg60R,N10_half_done,N11_lots_share,F1_es5,F2_es2,F3_rty5,F4_ym5,F5_j65,F6_esnq5,N6_d30,N7_d60,N8_pace30,N9_big30,N12_rng60R,chg10R,flow300,uw_s,closes_against,dist_to_low_s,stop_dist_stops,openR,bestR,progress,lots_open_share,stop_now_R
1855,0,0.0083333333333333332,0.0083333333333333332,0,0.0041666666666666666,0.0041666666666666666,0,0,0.5,-1,8,1568,382,0,0,1.0041666666666667,-0,-0,0,1,-0.033620979491200131,-0.0037345483063777607,-0.040180006428802706,-0.032260145815854457,-0.021947472382755073,0.0058463132549091412,1,1,10,0,0,-0,1,0,0,0,1.0041666666666667,0.0041666666666666666,0.0041666666666666666,0.0083333333333333332,1,-1
1855,1,0.0083333333333333332,0.0083333333333333332,0,0.0041666666666666666,0.0041666666666666666,0,1,0.5,-1,8,1568.0166666666667,381.98333333333329,0,0,1.0041666666666667,-0,-0,0,1,-0.033620979491200131,-0.0037345483063777607,-0.040180006428802706,-0.032260145815854457,-0.021947472382755073,0.0058463132549091412,1,1,10,0,0,-0,1,0,0,1,1.0041666666666667,0.0041666666666666666,0.0041666666666666666,0.0083333333333333332,1,-1
1855,2,0.0041666666666666666,0.0083333333333333332,0.0041666666666666666,0.0020833333333333333,0.0041666666666666666,0,2,0.5,-1,8,1568.0333333333333,381.9666666666667,0.0020833333333333333,1,1.0020833333333334,-0.0020833333333333333,-0.0020833333333333333,0,1,-0.033620979491200131,-0.0037345483063777607,-0.040180006428802706,-0.032260145815854457,-0.021947472382755073,0.0058463132549091412,1,1,10,0,0.0020833333333333333,-0.0020833333333333333,1,0,0,2,1.0020833333333334,0.0020833333333333333,0.0041666666666666666,0.0041666666666666666,1,-1
```
NO-TARGET variant of the same trade (LO-BOND as in training and in the packs: opT, pkT, gbT, T_over_R blank): inputs_every_second_NOTARGET_tix1855.csv in the same folder; its other columns are identical.
