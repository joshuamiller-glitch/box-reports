# EX_NY_NEWFAMILY: a NEW early-open NY AM fade / momentum family as a NYC27 replacement (EX-GATE, self-ordered 3 Dec; research only; tables first)

LABELS: TAPE estimator, 1 lot, $4.84, corrected scale, NY AM (session 3), signals whose bar closes 09:30-10:30 ET only; effect on B2 = the exact two-book row (AS84 + London SN1 + NY AM without NYC27 + NY PM SN1, +4,380k / DD 41.8k / worst week -35.3k / score 104.7; v87 with NYC27 135.5 / DD 33.9k / ww -24.3k): the tape daily series x lots is added to the EXACT B2 (mixed basis, in-sample). Reference: v87 DD 33.9k.

## 1. What was built and screened
* 10 bar rows (mrenko_14, mrenko_20, renko_14, renko_20, rng_20, rng_28, urenko_20, frenko_28, time_m_4, time_m_7) x 150+ triggers (every both-sided lad_map tag of momentum er / roc / mvote / rsi / cci / squeeze, trend_ma hma / kama, tape run / speed, structure swing; INV and WITH) x filters bare / B_hma_turn x 8 managed brackets (target 40 / 120, stop 60 / 120, time exit 0 / 60) = 45,732 evaluated cells (4 skipped, trigger error).
* Stage 1 (>= 4 of 5 periods positive, 5-period net >= 10k, >= 100 trades): 7,293 cells. Stage 2: each added at 1-4 lots to B2.
* Gate A (held-out >= 8 of 10, WF(a) equal-DD >= 58%, B2 score >= 115): 12 cells. Plateau (>= 4 neighbours found, all but at most one positive in >= 4 of 5 periods: trigger parameter one step, bar-row pair, filter bare / B_hma_turn, bracket target / stop / time exit): 1,611 cells (240 with score >= 104). Gate A AND plateau: 0.

## 2. Answer first
NO CELL OF THE NEW FAMILY PASSES THE FULL CHAIN. The DD effect exists (the best cells bring B2's DD from 41.8k to 35.0-37.5k, against 33.9k with NYC27 and the registry's 41.2k floor) but every cell with held-out >= 8 and WF >= 58 is an island (0 to 3 neighbours positive), and every plateau cell fails held-out or WF. Nested test of the basket-picking procedure (pick inside training blocks): 1 of 10 on score (4-cell baskets from the 240 plateau cells), 4 of 10 (6-cell lots-1 baskets), 0 of 10 (all stage-2 cells): the basket search does not generalise either. Luck 27 of 30 at the lots used, drift percentile >= 95, and own bracket / keys search were NOT run (nothing reaches them).

## 3. Gate A cells (held-out >= 8, WF >= 58, score >= 115) with their neighbours
| bar row | trigger | side | filter | bracket | lots | income k | DD k | worst week k | score | P&L in the 3 episodes (1 lot, k) | held-out /10 | WF(a) % | neighbours found | neighbours passing |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| frenko_28 | momentum_mvote|v3of5|{"scale": 1.0, "thr": 0.25}|INV|B_hma_turn | e_t120_s120_T0_cd5 | 2 | 4610 | 36.4 | -23.5 | 126.6 | 23.8 | 10 | 62 | 5 | 0 |
| frenko_28 | momentum_mvote|v5of5|{"scale": 1.0, "thr": 0.25}|INV|bare | e_t120_s60_T0_cd5 | 1 | 4494 | 36.5 | -35.3 | 123.0 | 10.4 | 8 | 65 | 5 | 0 |
| mrenko_20 | momentum_roc|break|{"len": 40, "wd": 1.0}|INV|B_hma_turn | e_t120_s120_T0_cd5 | 1 | 4503 | 36.6 | -29.1 | 122.9 | 16.4 | 9 | 59 | 7 | 2 |
| rng_20 | momentum_roc|zero_native|{"len": 60, "wd": 5}|WITH|B_hma_turn | e_t120_s120_T0_cd5 | 1 | 4470 | 36.4 | -29.2 | 122.8 | 39.6 | 8 | 58 | 5 | 2 |
| urenko_20 | momentum_mvote|v4of5|{"scale": 0.25, "thr": 0.25}|INV|B_hma_turn | e_t120_s60_T0_cd5 | 1 | 4426 | 36.4 | -33.0 | 121.6 | 16.8 | 9 | 71 | 5 | 0 |
| renko_20 | momentum_mvote|v3of5|{"scale": 2.0, "thr": 1.0}|INV|B_hma_turn | e_t120_s120_T0_cd5 | 2 | 4405 | 36.9 | -25.8 | 119.5 | 12.7 | 9 | 78 | 5 | 1 |
| renko_20 | trend_ma_hma|price|{"len": 25, "width": 0.0}|INV|bare | e_t40_s120_T0_cd5 | 1 | 4400 | 37.2 | -30.4 | 118.2 | 19.3 | 8 | 67 | 6 | 3 |
| time_m_4 | momentum_rsi|mom|{"len": 21, "lvl": 55}|INV|B_hma_turn | e_t120_s120_T60_cd5 | 3 | 4571 | 38.7 | -27.0 | 118.1 | 8.4 | 9 | 58 | 5 | 3 |
| time_m_4 | momentum_rsi|mom_native|{"len": 21, "lvl": 55}|INV|B_hma_turn | e_t120_s120_T60_cd5 | 3 | 4571 | 38.7 | -27.0 | 118.1 | 8.4 | 9 | 58 | 6 | 4 |
| rng_20 | momentum_roc|zero_native|{"len": 60, "wd": 5}|WITH|B_hma_turn | e_t120_s60_T60_cd5 | 1 | 4441 | 37.7 | -26.4 | 117.7 | 31.5 | 10 | 65 | 5 | 0 |
| renko_20 | momentum_mvote|v3of5|{"scale": 2.0, "thr": 1.0}|INV|B_hma_turn | e_t40_s120_T60_cd5 | 4 | 4439 | 38.0 | -29.0 | 116.8 | 5.4 | 10 | 78 | 5 | 1 |
| mrenko_20 | momentum_roc|break|{"len": 40, "wd": 1.0}|INV|B_hma_turn | e_t120_s120_T60_cd5 | 1 | 4489 | 38.6 | -29.4 | 116.3 | 13.3 | 10 | 64 | 7 | 1 |

## 4. Best plateau cells (>= 4 neighbours, all but one pass), by score
| bar row | trigger | side | filter | bracket | lots | income k | DD k | worst week k | score | P&L in the 3 episodes (1 lot, k) | held-out /10 | WF(a) % | neighbours found | neighbours passing |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| time_m_4 | momentum_squeeze|hist_turn|{"len": 30, "wd": 3}|WITH|bare | e_t40_s60_T0_cd5 | 3 | 4512 | 37.5 | -33.1 | 120.2 | 7.5 | 7 | 58 | 5 | 5 |
| time_m_4 | momentum_squeeze|hist_turn_native|{"len": 30, "wd": 3}|WITH|bare | e_t40_s60_T0_cd5 | 3 | 4512 | 37.5 | -33.1 | 120.2 | 7.5 | 7 | 58 | 5 | 5 |
| frenko_28 | trend_ma_kama|cross|{"len": 5, "width": 2, "hyst": 0.0}|WITH|bare | e_t120_s120_T0_cd5 | 1 | 4488 | 38.1 | -29.8 | 117.7 | 19.1 | 6 | 45 | 4 | 3 |
| time_m_4 | momentum_squeeze|hist_turn|{"len": 30, "wd": 3}|WITH|bare | e_t40_s60_T60_cd5 | 3 | 4492 | 38.5 | -33.1 | 116.7 | 6.8 | 7 | 59 | 5 | 5 |
| time_m_4 | momentum_squeeze|hist_turn_native|{"len": 30, "wd": 3}|WITH|bare | e_t40_s60_T60_cd5 | 3 | 4492 | 38.5 | -33.1 | 116.7 | 6.8 | 7 | 59 | 5 | 5 |
| time_m_4 | momentum_cci|zero|{"len": 20, "lvl": 0}|WITH|bare | e_t40_s120_T60_cd5 | 2 | 4494 | 38.9 | -32.5 | 115.5 | 6.5 | 6 | 54 | 5 | 5 |
| time_m_4 | momentum_cci|zero|{"len": 20, "lvl": 0}|WITH|bare | e_t40_s120_T0_cd5 | 1 | 4438 | 38.8 | -34.6 | 114.4 | 7.9 | 8 | 57 | 5 | 4 |
| time_m_7 | trend_ma_hma|price_native|{"len": 25, "width": 0.25}|WITH|bare | e_t40_s60_T60_cd5 | 2 | 4417 | 38.8 | -35.4 | 114.0 | 4.4 | 5 | 55 | 5 | 4 |

## 5. Baskets (tape series x lots added to the exact B2, greedy; in-sample)
* PLATEAU basket (240 plateau cells, max 4 cells, lots <= 2): time_m_4 squeeze hist_turn (len 30, wd 3) WITH bare e_t40_s60_T0 x2 + time_m_4 cci zero (len 20) WITH bare e_t40_s120_T60 x2 + time_m_7 rsi mom (len 10, lvl 60) WITH B_hma_turn e_t40_s60_T0 x1 + time_m_7 swing choch (k 5, buf 0.5) WITH B_hma_turn e_t120_s60_T60 x1: +4,659k / DD 33.3k / worst week -30.8k / score 140.0, held-out 10 / 10, WF(a) 62%; nested 1 of 10.
* PLATEAU basket, 1 lot per cell, max 6: +4,871k / DD 33.7k / ww -31.4k / 144.6, held-out 10 / 10, WF(a) 72%; nested 4 of 10.
* HELD-OUT cells basket (79 cells with held-out >= 8, WF >= 55; not plateau): frenko_28 mvote v3of5 INV x2 + mrenko_14 tape_speed follow INV x1 + urenko_20 hma price_native WITH x2 + renko_20 er trend_z_native (len 50) INV x2: +4,989k / DD 31.0k / ww -25.5k / 160.8, held-out 10 / 10, WF(a) 75% - a DD below NYC27's 33.9k but made of non-plateau cells (selection from 7,293).
* Every basket has a NY AM worst week of -25.5k to -31.4k (NYC27 row -24.3k).

## 6. Caveats
Tape series on an exact base (mixed basis), in-sample, 45,732 cells screened: the best baskets are selection winners (nested 0-4 of 10). Entry window 09:30-10:30 ET for all cells; no exact sets built yet; the fade (INV) cells are a minority of the survivors (the plateau cells are mostly WITH: squeeze, cci, rsi, swing, kama). Files: autopilot/session_proc/EX_NY_NEWFAMILY_stage2.csv, _gates.csv; code code/gate/ny_fam_run.py, code/exit_refit/ny_fam_stage2.py, ny_fam_gates.py.
