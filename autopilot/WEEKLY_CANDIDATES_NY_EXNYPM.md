**RETRACTED NY AM ROWS (13 Dec): the NY AM results in this file used the opening-range input built from bars AFTER the entry (look-ahead for entries 09:30-10:00). With a causal rebuild the NYAM tighten_pre -0.5R desk-state cell is LOW -96.1k / MEDIUM -65.2k (K10 table) instead of +22.5k / +55.0k. Do NOT use any NYAM desk-state / range row in this file or its K15 replays. NY PM rows are unaffected by the leak (entries at or after 12:00).**

# NY widening pass (EX-NYPM, 13 Dec 2026): exact K10 step tables v3H+v3, rolling 2026 months + last 8 weeks, HL6, vote 2 of 3. Per action: base (the ny_v5-type team re-run in this script) vs widened variants; gain = exact $ over the rolling 2026 months; months+ = months with a gain > 0 / months with an act; last8 = acts/exact $ (fit without the last 8 weeks).
Variants: shallow (ET depth 5, LGBM 4 leaves, ridge 100), deep (ET depth 12, LGBM 15 leaves), seeds3 (3 seeds each of ET and LGBM averaged), mono (LGBM monotone: up in opT/opR/pkT/pkR, down in wR/gbT), logit (ridge member replaced by regularised logistic on gain>0), small (14 inputs: opT pkT gbT opR pkR wR age_s T_over_R N1 N3 N10 et_min N4 N8), small_shallow. Rule: a candidate counts only if gain >= base AND last8 gain >= base AND months+ ratio better than base at the same dial.

## NYAM take
| variant | LOW gain | LOW months+ | LOW last8 | MEDIUM gain | MEDIUM months+ | MEDIUM last8 | acts L/M |
|---|---|---|---|---|---|---|---|
| base | 14975 | 9/9 | 3/4495 | 15960 | 8/11 | 7/2925 | 26/55 |
| shallow | 4455 | 6/8 | 3/1625 | 11355 | 7/10 | 5/755 | 22/48 |
| deep | 5475 | 6/8 | 3/-1680 | 8380 | 6/10 | 5/3075 | 21/45 |
| seeds3 | 11600 | 8/9 | 4/1300 | 14785 | 8/11 | 7/2925 | 26/56 |
| mono | 12675 | 9/9 | 2/2170 | 14745 | 8/11 | 6/600 | 24/56 |
| logit | 7760 | 8/8 | 2/1145 | 21210 | 9/9 | 6/1935 | 17/48 |
| small | 15490 | 9/11 | 3/4495 | 11985 | 9/11 | 5/7015 | 32/50 |
| small_shallow | 9265 | 6/10 | 2/3555 | 4670 | 5/11 | 6/4255 | 26/46 |

## NYAM tighten_post
| variant | LOW gain | LOW months+ | LOW last8 | MEDIUM gain | MEDIUM months+ | MEDIUM last8 | acts L/M |
|---|---|---|---|---|---|---|---|
| base | 1425 | 6/11 | 1/300 | 16605 | 8/11 | 4/1920 | 33/77 |
| shallow | 9245 | 7/11 | 2/670 | 15950 | 7/11 | 7/135 | 49/79 |
| deep | 7175 | 6/10 | 1/300 | 19060 | 7/11 | 4/2760 | 37/72 |
| seeds3 | 5025 | 7/11 | 1/300 | 15855 | 8/11 | 5/2350 | 40/75 |
| mono | 5310 | 6/11 | 1/300 | 17415 | 8/11 | 4/1530 | 37/73 |
| logit | -3470 | 6/10 | 0/0 | 4455 | 6/11 | 4/1395 | 35/76 |
| small | 5290 | 6/11 | 3/670 | 5460 | 5/11 | 4/840 | 42/79 |
| small_shallow | 6070 | 5/11 | 3/315 | 13900 | 6/11 | 6/-1315 | 48/79 |

## NYPM take
| variant | LOW gain | LOW months+ | LOW last8 | MEDIUM gain | MEDIUM months+ | MEDIUM last8 | acts L/M |
|---|---|---|---|---|---|---|---|
| base | 4770 | 6/7 | 1/-300 | 16405 | 7/10 | 1/-300 | 13/26 |
| shallow | 2395 | 5/9 | 0/0 | 12935 | 7/11 | 1/-300 | 17/29 |
| deep | 1890 | 4/6 | 0/0 | 5120 | 7/11 | 1/-300 | 7/22 |
| seeds3 | 7475 | 7/9 | 0/0 | 13530 | 6/10 | 2/-330 | 16/26 |
| mono | 3355 | 7/9 | 1/-300 | 18160 | 8/10 | 1/-300 | 14/24 |
| logit | 4210 | 5/6 | 0/0 | 15770 | 7/10 | 0/0 | 12/25 |
| small | 3130 | 4/5 | 0/0 | 6615 | 6/10 | 1/-300 | 10/24 |
| small_shallow | 2425 | 5/8 | 0/0 | 7555 | 5/10 | 0/0 | 15/29 |

## NYPM tighten_post
| variant | LOW gain | LOW months+ | LOW last8 | MEDIUM gain | MEDIUM months+ | MEDIUM last8 | acts L/M |
|---|---|---|---|---|---|---|---|
| base | 6770 | 5/9 | 0/0 | 730 | 6/11 | 0/0 | 18/35 |
| shallow | 9940 | 5/7 | 0/0 | 6095 | 5/10 | 1/0 | 16/32 |
| deep | 6430 | 4/8 | 0/0 | 2435 | 6/10 | 0/0 | 16/33 |
| seeds3 | 6040 | 5/10 | 0/0 | 3970 | 6/11 | 2/1200 | 19/36 |
| mono | 6920 | 5/9 | 0/0 | 840 | 6/10 | 1/0 | 18/33 |
| logit | 4290 | 6/9 | 0/0 | 1920 | 6/11 | 0/0 | 23/34 |
| small | 4575 | 3/7 | 0/0 | 10635 | 6/10 | 1/0 | 12/30 |
| small_shallow | 4105 | 4/9 | 0/0 | 5495 | 4/10 | 1/0 | 17/32 |

## Candidates under the rule (variant vs base at the same dial)
- NYAM tighten_post shallow @ LOW: gain 9245 vs 1425, months+ 7/11 vs 6/11, last8 670 vs 300
- NYAM tighten_post deep @ LOW: gain 7175 vs 1425, months+ 6/10 vs 6/11, last8 300 vs 300
- NYAM tighten_post seeds3 @ LOW: gain 5025 vs 1425, months+ 7/11 vs 6/11, last8 300 vs 300
- NYPM take mono @ MEDIUM: gain 18160 vs 16405, months+ 8/10 vs 7/10, last8 -300 vs -300
- NYPM tighten_post shallow @ LOW: gain 9940 vs 6770, months+ 5/7 vs 5/9, last8 0 vs 0
- NYPM tighten_post deep @ MEDIUM: gain 2435 vs 730, months+ 6/10 vs 6/11, last8 0 vs 0
- NYPM tighten_post mono @ MEDIUM: gain 840 vs 730, months+ 6/10 vs 6/11, last8 0 vs 0
- NYPM tighten_post small @ MEDIUM: gain 10635 vs 730, months+ 6/10 vs 6/11, last8 0 vs 0

Caution: 10-50 acts per cell, so differences of a few thousand dollars are within noise; the cells to carry to the weekly retrain list are those above. Nothing here is bundled (no bundle before the 06:00Z freeze); exact rows at K15 are still required before any ship.

## Pass-1 challenger lead (before the half, NYPM; EX-GATE K15 replay, EXGATE_REPLAY_NYPM_pre_challengers_v1.txt)
- NYPM cut_half x boosted classifier on "ends in a full stop" at LOW: K15 income +14.7k (2026) / +21.3k (32w) / +8.6k (13w) / -6.9k (8w); full stops before the half 156 -> 80; worst day -25.3k -> about -24k, largest loss unchanged. LEAD: carry to the weekly retrain with its own last-8-weeks fit replay. Other three cells (stop -0.25R classifier, stop -0.5R kNN, cut_half kNN): no read.

## Pass-2 leads (EX-NYPM, 13 Dec 2026; exact K10, rolling 2026; every one is negative or thin on the last 8 weeks, none has a K15 replay yet except where noted)
- NYPM tighten_pre -0.25R, per-book boosted classifier "ends in a full stop": LOW +31.8k / MEDIUM +30.9k (months+ 8/11, 7/11); flag file NY_CHALLENGER_FLAGS_NYPM_tighten_pre_025_stopclf_perbook_EXNYPM_v1.csv; K15 replay requested from EX-GATE.
- NYPM cut_half per-book classifier +18.3k / +4.3k; NYPM tighten_pre -0.5R per-book classifier +13.1k / +6.8k; NYAM tighten_pre -0.5R per-book kNN +16.5k / +1.5k (replays requested).
- NYPM tighten_post per-book kNN "does acting beat holding": LOW +12.7k / MEDIUM +8.4k vs v5 +5.5k / +1.5k; last 8 weeks +1.2k.

## NYPM cut_half classifier, OPTION bundle_allsession_ny_v6 (13 Dec 2026)
Built as an option, not the default: see NYPM_CUT_HALF_OPTION_V6_EXNYPM.md. Final-fit classifier (three identical copies), LOW, panel OFF unless Josh turns it on. EX-GATE K15 replay of the rolling-month models: +14.7k / +21.3k / +8.6k / -6.9k; the final fit has no replay of its own: first weekly-retrain item to replay it.

## EX-GATE K15 replay of the per-book pre-half leads (EXGATE_REPLAY_NY_perbook_challengers_v1.txt; income 2026 / 32w / 13w / 8w; largest loss unchanged)
- NYAM stop -0.5R, per-book kNN: LOW +2.6k / +44.9k / +18.5k / +20.1k (full stops before the half 469 -> 420; 2026 worst day -39.0k -> -44.1k); MEDIUM -59.1k / +12.2k / +41.3k / +2.7k. Only cell positive in both recent windows, but 2026 and worst day are worse: LEAD, no seat.
- NYPM stop -0.25R per-book classifier: LOW +61.1k / +51.7k / -8.7k / -18.6k (156 -> 102); MEDIUM +46.6k / +16.8k / -25.6k / -24.7k. NYPM cut_half per-book: LOW +29.9k / +23.5k / -12.8k / -20.4k. NYPM stop -0.5R per-book: LOW +28.9k / +48.4k / -10.6k / -21.1k. All NY PM per-book cells are negative over 13w and 8w: no seat; weekly-retrain items.

## NYPM cut_half + tape readings (stopclfTX), EX-GATE K15 replay (EXGATE_REPLAY_NYPM_TX_challengers_v1.txt; 2026 / 32w / 13w / 8w; largest loss unchanged)
- cut_half LOW +32.9k / +28.0k / +3.2k / -4.8k (full stops before the half 156 -> 80; worst day -25.3k -> -23.7k); MEDIUM +37.5k / +37.4k / -10.4k / -19.8k. Best pre-half cell so far; only cell positive in 2026, 32w and 13w at LOW with the smallest 8w loss. Needs 10 tape inputs (TX_sv10, TX_sv30, TX_sv60, TX_sv180, TX_volratio30, TX_n30, TX_max30, TX_absorb60, TX_sweep30, TX_sv30_share; code/ex_nypm_bundle/tape2.py) that the live sidecar does not carry today: a seat needs a live tape recipe and parity first.
- stop -0.25R LOW +18.3k / +16.0k / +2.8k / -24.6k; stop -0.5R LOW -8.4k / +31.4k / -13.1k / -42.6k (2026 worst day worse): no seat.

## Seed sensitivity of the NYPM cut_half classifier (EX-NYPM, 13 Dec 2026; exact K10 rolling 2026 incl. Dec, LOW / MEDIUM)
Seeds 0 / 1 / 2 (early stopping auto, HistGradientBoosting turns it on above 10,000 rows): LOW +14.7k / +9.0k / +18.4k, MEDIUM +17.8k / +14.5k / +22.4k; fixed 120 iterations without early stopping: LOW +10.8k, MEDIUM +18.5k. Positive in all four runs, spread about +-5k around +13k at LOW, 7 of 12 to 9 of 12 months positive; last 8 weeks -7.7k in every run. The +14.7k is not a lucky seed, but the level is +9k to +18k. The v6 final fit used a random seed and early stopping (the threshold moved between two builds): a future build should fix early_stopping=False and a seed.

## Seed sensitivity of the NY take models (EX-NYPM, 13 Dec 2026; 3 seeds of the ET + LightGBM + ridge team, expanding fit, HL6, rolling 2026 incl. Dec, exact K10)
- NYAM_take (shipped dial LOW): LOW +15.0k / +14.3k / +8.5k (months positive 9/9, 8/9, 7/8); MEDIUM +16.0k / +13.3k / +9.9k. Positive in every seed.
- NYPM_take (shipped dial MEDIUM): MEDIUM +16.4k / +13.4k / +16.6k (7/10, 7/10, 9/10); LOW +4.8k / +6.8k / +6.0k. Stable across seeds.
Both live take sets are not a single-seed artefact.

## NYPM cut_half + tape readings, 3-seed average score: EX-GATE K15 replay (EXGATE_REPLAY_NYPM_TX3seeds_cut_half_v1.txt; 2026 / 32w / 13w / 8w; largest loss unchanged)
- LOW (171 acts): +35.6k / +30.7k / +5.9k / -2.1k; full stops before the half 156 -> 79; worst day -25.3k -> -23.7k; days below half stay 165.
- MEDIUM (295 acts): +43.6k / +43.5k / -4.4k / -13.7k; full stops 156 -> 52; 13w worst day -18.4k -> -13.4k; days below half 165 -> 159.
- Better than the single seed in every window at both dials. Strongest pre-half candidate so far; the only one positive over 2026, 32w and 13w at LOW with a small 8w row (-2.1k). Needs the 10 tape inputs live (TAPE_RECIPE_EXNYPM_v1.md) and a fixed-seed, 3-copy-average build; no bundle until the relay decides it can compute the readings.

## EX-GATE K15 replay of the pass-4 files (EXGATE_REPLAY_NYAM_newkinds_NYPM_TX3s_v1.txt; 2026 / 32w / 13w / 8w; worst day, largest loss and full stops before the half unchanged)
- NYAM take change-point on top of WL05: LOW +20.9k / +5.3k / +3.3k / -1.2k; MEDIUM +28.8k / +6.2k / +2.2k / +0.9k (baseline NYAM take LOW +2.0k / +1.2k / +1.2k / 0). Better than the live take in every window except 8w. Lead for the weekly retrain: needs a fixed-form scoring recipe (per-step winner-path mean and covariance tables).
- NYAM tighten_post change-point: LOW +3.9k / +3.4k / +3.3k / -0.7k; MEDIUM +7.9k / +7.4k / +3.3k / -0.7k. Small, positive. NYAM offline RL: LOW +2.0k / +2.0k / +1.0k / 0, MEDIUM -1.7k / +2.5k / +3.7k / -0.7k: no read.
- NYPM tighten_pre tape (3-seed file equals the single-seed file): -0.25R LOW +18.3k / +16.0k / +2.8k / -24.6k, MEDIUM +34.1k / +21.5k / -44.1k / -75.3k; -0.5R negative at both dials: no seat.

## NY AM change-point take, 3-draw check (fixed training ends; EX-NYPM, 13 Dec 2026)
Basis: EXACT per-step engine table, K10 (K15 chain replay is EX-GATE's). Setting picked on: dial quantiles on TRAINING scores only; the cell itself was one of about 100 looked at on the 2026 months (selection effect possible). Each draw fits the winner-path model and thresholds once on rows up to its end and flags only later months (different test spans, not comparable to each other):
- end 2025-12 (test 2026-01..12): LOW +18.5k (8/10 months positive), MEDIUM +13.5k.
- end 2026-03 (test 2026-04..12): LOW +20.1k (7/7), MEDIUM +29.1k.
- end 2026-06 (test 2026-07..12): LOW +13.0k (4/4), MEDIUM +12.6k.
Positive in all three draws at both dials. Files: NY_CHALLENGER_FLAGS_NYAM_take_changepoint_end{2025-12,2026-03,2026-06}_EXNYPM_v1.csv.

## EX-GATE K15 replay of the NY AM change-point take 3 draws (EXGATE_REPLAY_NYAM_take_changepoint_3draws_v1.txt; NY AM on top of WL05, exact engine; 2026 / 32w / 13w / 8w; acts in brackets; worst day, largest loss, full stops before the half unchanged)
- end 2025-12: LOW +24.0k / +8.2k / +3.4k / -1.1k (49); MEDIUM +26.1k / +3.6k / +3.1k / +1.9k (85).
- end 2026-03: LOW +7.9k / +5.8k / +3.3k / -1.2k (19); MEDIUM +11.1k / +8.4k / +5.1k / +0.9k (55).
- end 2026-06: LOW +4.6k / +4.6k / +3.3k / -1.2k (12); MEDIUM +3.5k / +3.5k / +3.1k / +1.9k (28).
MEDIUM is positive in every draw and window; LOW is positive in 2026, 32w and 13w (8w -1.1k to -1.2k). Test spans differ across draws. Live take baseline LOW +2.0k / +1.2k / +1.2k / 0. Verdict: the best NY AM take lead; weekly retrain item with the recipe CHANGEPOINT_TAKE_RECIPE_EXNYPM_v1.md; MEDIUM looks the safer dial.

## NYAM tighten_pre -0.5R + desk-state / session-range inputs, 3-seed average: EX-GATE K15 replay (EXGATE_REPLAY_NYAM_tighten_pre_deskrange3seeds_v1.txt; NY AM on top of WL05; income 2026 / 32w / 13w / 8w)
- LOW (372 acts): +61.6k / +108.2k / +90.9k / +109.3k; MEDIUM (660): -23.1k / +28.7k / +89.4k / +89.9k. Full stops before the half 469 -> 335 (LOW) / 269 (MEDIUM); days below half 166 -> 156 / 153.
- Worst day gets WORSE over 2026 (-38.3k -> -54.6k at both dials) and over 13w (-26.9k -> -37.3k LOW, -47.1k MEDIUM); 8w improves (-21.8k -> -15.6k LOW, -19.1k MEDIUM); largest loss unchanged. K10 full-engine check: LOW +55.0k / +91.7k / +60.1k / +71.3k, worst day -28.1k -> -39.4k.
- Reading: the one-act step-table sum (K10 LOW +22.5k) is not additive in the full engine (day halts and loss budgets change what the other books do): the exact replay row is the one to quote, WITH the worse worst day beside the income. LOW is the stronger dial in the replay (MEDIUM -23.1k over 2026). Drawdown-first reading: fewer full stops (469 -> 335) but a deeper worst day: LEAD, not a seat; worst-night trace requested.

## NYAM tighten_pre -0.5R desk-state: book-excluded variants (EX-GATE K15 replay EXGATE_REPLAY_NYAM_deskrange_noNODE_variants_v1.txt; WL05; 2026 / 32w / 13w / 8w; base worst day -38.3k / 13w -26.9k / 8w -21.8k; largest loss -14.6k unchanged)
LABEL: noNODE and noNODEOFI were picked AFTER seeing the worst nights of the same 2026 months (setting picked on the test months; cells looked at +2): in-sample, not candidates.
- noNODE LOW (299 acts) -137.4k / -41.9k / +54.1k / +70.8k, worst day -42.3k / -34.9k / -24.3k / -15.6k, full stops 469 -> 376; MEDIUM (534) -137.0k / -90.2k / +68.8k / +57.9k.
- noNODE+OFI LOW (201) -111.2k / -59.8k / +66.2k / +73.6k, worst day -37.1k / -34.9k / -24.3k / -18.0k, full stops 404; MEDIUM (357) -140.9k / -127.8k / +74.4k / +66.9k.
- Full file LOW +61.6k / +108.2k / +90.9k / +109.3k, worst day -54.6k / -37.3k / -37.3k / -15.6k.
Reading: the NODE and OFI flags carry the 2026 income AND the worse worst day; keeping them out turns 2026 income negative (-137k, -111k) and removes only part of the worst-day excess. No free lunch.
Training-only version (the one that can count): file ..._bookgate_trainonly_EXNYPM_v1.csv drops a book's flags in month M when that book's flag net over months BEFORE M (from 2025-01) is negative. K10 step-table read: LOW -4.5k (ungated +23.4k), MEDIUM +25.5k (ungated +58.9k), last 8 weeks LOW +5.6k / MEDIUM +25.0k: the training-only gate does NOT improve the table reading. Replay requested; cells looked at +1.

## Training-only book gate on the NYAM desk-state stop: EX-GATE K15 replay (EXGATE_REPLAY_NYAM_deskrange_bookgate_trainonly_v1.txt; cells +1; WL05; 2026 / 32w / 13w / 8w; largest loss -14.6k unchanged)
LOW (148 acts): -28.2k / +28.3k / -15.2k / -6.3k, worst day -38.3k -> -43.4k (2026), full stops 469 -> 412; MEDIUM (477): -209.9k / -88.6k / +54.9k / +54.4k, full stops 345. Negative in 2026 at both dials, does not beat the ungated file (LOW +61.6k / +108.2k / +90.9k / +109.3k): FAILS as a candidate. The desk-state stop remains a LEAD with a worst-day cost; the book gate does not rescue it.

## EX-GATE K15 replay of the v4 milder-action files (EXGATE_REPLAY_NY_v4_milder_actions_v1.txt; NY AM on WL05, NY PM plain; worst day 2026 / 13w / 8w first, then income 2026 / 32w / 13w / 8w; largest loss unchanged; base worst day NY AM -38.3k / -26.9k / -21.8k, NY PM -25.3k / -18.4k / -12.6k)
- NY PM cut two thirds, LOW: worst day -24.6k / -17.9k / -12.6k (better, better, unchanged); income +53.5k / +58.2k / +27.5k / +4.8k: FIRST CELL POSITIVE IN EVERY WINDOW with no worse worst day. MEDIUM: worst day -22.4k / -14.6k / -14.6k, income +15.9k / +23.7k / -15.5k / -37.7k.
- NY PM cut a third, LOW: worst day -25.4k / -18.1k / -12.6k; income +24.0k / +28.0k / +13.0k / +2.4k; full stops 156 -> 83. MEDIUM +2.6k / +9.0k / -7.7k / -18.8k.
- NY AM stop -0.75R: LOW worst day -63.5k / -39.6k / -16.4k, income +167.7k / +198.8k / +129.5k / +110.5k, full stops 469 -> 318; MEDIUM worst day -65.3k / -54.0k / -17.7k, income +95.7k / +95.1k / +74.1k / +90.3k. Most income of any cell but the worst worst day (worse than the -0.5R file): not a seat.
- NY AM cut a third: LOW worst day -34.7k / -29.2k / -17.2k, income +3.9k / -0.7k / -5.8k / +3.0k: flat, no use.
Seat requirement for NYPM cut two thirds: the model reads 13 desk-state / session-range inputs (DS_*, RG_*) the live sidecar does not carry: a live recipe (what the other books of the session did, NQ session range / VWAP / opening range / prior-day levels) plus parity cases is needed first; and a final-fit 3-seed bundle with fixed seeds.

## NYPM cut two thirds / cut a third, causal inputs, three training ends: EX-GATE K15 replay (EXGATE_REPLAY_NYPM_cut_fractions_v2_3ends_v1.txt; plain NY PM base; causal check yes with the N3 caveat; worst day 2026 / 13w / 8w first, base -25.3k / -18.4k / -12.6k; income 2026 / 32w / 13w / 8w; full stops before the half base 156; largest loss unchanged; the three ends are not comparable)
- Cut two thirds LOW: end 2025-12 worst day -22.4k / -17.2k / -14.0k, stops 79, income +32.6k / +51.0k / +29.7k / +10.1k; end 2026-03 -24.6k / -17.2k / -12.6k, stops 97, +37.8k / +33.5k / 0.0k / -9.7k; end 2026-06 -25.3k / -18.4k / -12.6k, stops 113, +50.5k / +50.5k / +38.1k / +15.7k. MEDIUM mostly negative recently.
- Cut a third LOW: end 2025-12 +13.3k / +24.6k / +14.3k / +5.0k (stops 79); end 2026-03 +17.6k / +15.4k / -1.7k / -4.9k (97); end 2026-06 +25.7k / +25.7k / +18.3k / +7.8k (113, worst day unchanged).
Reading: at LOW both cuts are positive over 2026 and 32w in all three ends and over 13w and 8w in two of three; full stops fall 30-50 percent; the worst day is never worse by more than $100. LEAD (weaker than the first-generation row, which used invalid K10-dollar inputs: +53.5k / +58.2k / +27.5k / +4.8k). Needs the live recipe for the 13 inputs before any bundle.

## NYPM cut_half / stop -0.25R / stop -0.5R, causal inputs, three training ends: EX-GATE K15 replay (EXGATE_REPLAY_NYPM_causal_v2_cuthalf_stops_3ends_v1.txt; plain NY PM base; causal check yes with N3 caveat; worst day 2026 / 13w / 8w base -25.3k / -18.4k / -12.6k; base full stops 156; largest loss unchanged; income 2026 / 32w / 13w / 8w)
- Cut half LOW: end 2025-12 worst day -23.6k / -17.8k / -12.5k, stops 79, +23.1k / +37.0k / +22.8k / +8.3k; end 2026-03 -25.3k / -17.8k / -12.6k, stops 97, +28.0k / +24.4k / +1.0k / -6.3k; end 2026-06 -25.3k / -18.4k / -12.6k, stops 113, +37.5k / +37.5k / +28.0k / +11.3k. MEDIUM negative recently.
- Stop -0.25R LOW: +8.8k / +35.4k / +47.5k / -5.2k; +46.1k / +35.0k / +6.4k / -14.1k; +62.2k / +62.2k / +32.4k / -14.7k; MEDIUM negative everywhere.
- Stop -0.5R LOW: -16.1k / +15.9k / +27.3k / -8.0k; +6.8k / -13.5k / -26.0k / -38.3k; +46.9k / +46.9k / +10.7k / -33.2k; MEDIUM negative everywhere.
Reading: at LOW only the cuts survive the recent-window test (cut half, cut a third, cut two thirds); both stop forms are negative over the last 8 weeks in every end and at MEDIUM. Cut two thirds LOW remains the best on the worst-day column (never worse by more than $100) with full stops 156 -> 79 / 97 / 113.

## NYPM cut fractions with the 6 desk-state inputs only: EX-GATE K15 replay (EXGATE_REPLAY_NYPM_desk6only_3ends_v1.txt; plain base; causal yes; worst day 2026 base -25.3k; full stops base 156; income 2026 / 32w / 13w / 8w)
- Cut two thirds LOW: end 2025-12 worst day -23.4k, stops 81, +3.9k / +38.0k / +3.7k / -2.3k; end 2026-03 -23.4k, 101, +1.3k / -0.6k / -10.9k / -8.9k; end 2026-06 -25.3k, 113, +28.3k / +28.3k / +15.4k / +4.4k. Cut a third LOW: -1.0k / +17.7k / -0.3k / -1.2k; -0.8k / -1.8k / -7.7k / -4.5k; +13.1k / +13.1k / +6.6k / +1.8k. Cut half LOW: +3.8k / +27.1k / +3.8k / -0.8k; +2.7k / +1.0k / -6.6k / -5.7k; +21.7k / +21.7k / +11.0k / +2.9k. MEDIUM mostly negative over 13w and 8w.
- Without the range inputs the gain shrinks (cut two thirds LOW 2026: +3.9k / +1.3k / +28.3k against +32.6k / +37.8k / +50.5k with them); only the 2026-06 end is positive in every window. The route with data the strategy already holds is NOT enough: the range inputs (7, needing new plumbing) carry the effect.

## NYPM cut fractions, causal_v3 (roll-fixed range inputs), three training ends: EX-GATE K15 replay (EXGATE_REPLAY_NYPM_causal_v3_3ends_v1.txt; plain base; causal yes; worst day 2026 first, base -25.3k; full stops base 156; largest loss unchanged; income 2026 / 32w / 13w / 8w; supersedes causal_v2)
- Cut two thirds LOW: end 2025-12 worst day -22.2k, stops 78, +46.6k / +61.4k / +25.4k / +7.2k; end 2026-03 -24.6k, 97, +30.5k / +34.3k / +9.9k / -9.4k; end 2026-06 -25.3k, 110, +55.9k / +55.9k / +37.0k / +14.2k.
- Cut a third LOW: -22.5k, 78, +21.1k / +30.5k / +12.1k / +3.7k; -25.4k, 97, +15.2k / +17.0k / +4.5k / -4.7k; -25.3k, 110, +27.8k / +27.8k / +17.8k / +7.0k.
- Cut half LOW: -22.3k, 78, +34.9k / +44.7k / +19.6k / +6.2k; -25.3k, 97, +22.6k / +25.0k / +8.1k / -6.1k; -25.3k, 110, +41.2k / +41.2k / +27.3k / +10.4k.
- MEDIUM mostly negative over 13w and 8w (cut two thirds +27.7k / +10.6k / +12.3k over 2026, -20.7k / -24.9k / -16.0k over 8w).
Reading: at LOW all three cuts are positive over 2026, 32w and 13w in every end and over 8w in two of three ends (the 2026-03 end -4.7k to -9.4k); the worst day is never worse; full stops 156 -> 78 / 97 / 110. Cut two thirds is the largest. Best before-the-half candidate: needs the 13 live inputs (relay is building them) and the two new actions.
