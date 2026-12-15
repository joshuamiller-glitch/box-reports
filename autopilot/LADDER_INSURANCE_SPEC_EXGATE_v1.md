# LADDER_INSURANCE_SPEC_EXGATE_v1 (EX-GATE, relay order 0140Z; description from labels and decision-row paths, no engine replay, no income claim)
Calculator: outputs/code/ladder_insurance_table_exgate.py (also /mnt/l2/l2vast/_fwd1207/ on serverC; run with the venv python -I there, because it reads the state dump and bare trades). Usage: `ladder_insurance_table_exgate.py SESSION FIRES.parquet|csv OUT_PREFIX` (writes OUT_PREFIX.csv); `... SESSION x OUT_PREFIX --fixed-half` for the Josh half-sale reference row.
Checked: for 40 random PROTECT fires (Asia) the calculator's sale effect + $30 equals the label v_sell_third at the same bare-state row to 1e-3 (0 mismatches).

## FIRES FILE (input)
Columns: session, dial, book, entry_ns, t_wall, rung in {pay, protect, tighten, out}, stop_level_R (tighten only; stop in R of price: 0, -0.25, -0.5; the original stop is -1). t_wall = wall second of the decision row at which the rung acts (the carried row; the fill is the last engine row at or before t_wall + 1 s, as in the labels). One row per (dial, trade, rung); a rung acts once per trade. Book = display name as in the labels. Example: LADDER_FIRES_STATE_ONLY_{ASIA,NYPM}_v1.parquet (serverC /mnt/l2/l2vast/_exgate_v157/).

## ARITHMETIC (all marginal to the bare path; lots open are tracked through the trade's actions in time order)
Notation: pnl = side x (price - entry) in points; Sx = bare exit pnl; risk0 = original stop in points; q0 = initial lots; open = lots open now. Trade R = $ / (q0 x 20 x risk0).
- SALE (pay, protect): q = max(1, min(open - 1, q0 // 3)) (OPTION 1, never the last lot; skipped when open < 2); effect = q x 20 x (pnl_fill - Sx) - $30. This equals v_sell_ladder / v_sell_third at the first sale (open = q0) minus the cost; pack-2 v3 columns ladder_q, v_sell_ladder carry it for other histories.
- CLOSE (out): effect = open x 20 x (pnl_fill - Sx) - $38; the trade is over for the ladder.
- TIGHTEN: the stop in force moves to level L (stop_level_R x risk0 in pnl points) when price is above it at the fill (otherwise the fire is skipped) and it is tighter than the stop already in force. The first later decision row with pnl <= L is the hit. If hit before the bare exit: the remaining open lots leave AT the level (assumed fill = level, no slippage), effect = open x 20 x (L - Sx) (positive = loss avoided, negative = extra loss because the bare trade recovered); cost 0 (stop moves are not calibrated in EXGATE_V2_ACT_COST_v1.csv). If not hit before the bare exit: effect 0. Actions after the stop hit are ignored.
- FIXED HALF SALE (reference row): when the bare trade reaches the half level (0.5 x target; V2_TRADE_OUTCOMES reached_half_level; half-sale tables HALF_SALE_LEVELS_PER_BOOK_EXGATE_v1.csv), sell max(1, int(0.5 x lots)) lots at the level (trades with 1 lot: no sale); effect = (q/lots) x (half_level_R - bare_R) - $35/(lots x 20 x risk0) in R. No stop move after the sale (the table's lock/stop-to-entry rules are not applied).
## OUTPUT per session x dial x subset (last six months first = trade ENTRY ET month >= 2026-07, then pooled; roll days out)
- PREMIUM = - sum of the negative action effects (R given up where an action acted and the bare trade did better afterwards); /trade over all trades in the subset; "Target trades touched" = share of Target-exit trades with at least one action before the exit.
- PAYOUT = sum of the positive action effects. NET = sum of all effects; NET per trade.
- TAIL (a) trades with best open result >= 0.3 of the Target (best_R / target_R) that ended at the original stop: share with any action, mean trade result in R without and with the ladder; (b) straight-to-stop: best_R < 0.2 R and ended at the stop: same; (c) worst 5% of trade results: the 5th percentile and the mean of the worst 5% without and with (each worst set re-chosen). mean result without / with also given.
- 'Acted' counts a tighten whether or not the new stop was hit (the loss changes only when it is hit): use the loss columns for what it paid.

## TIGHTEN LABELS (item 3) and how the bare path gives 'the tightened stop is hit' (item 4)
Files: EXGATE_V2_TIGHTEN_LABELS_{ASIA,NYPM,NYAM,LONDON}_v1.parquet (serverC; keys book, entry_ns, t_wall, row; w_trade, roll_day). Per level R0 (stop to entry), Rm025 (-0.25 R), Rm05 (-0.5 R): tighten_avail (price above the level at the decision row), tighten_hit (the level is touched later), tighten_hit_then_newbest (hit and the bare trade later makes a new best (a record beyond all earlier prices)), tighten_right = hit AND NOT hit_then_newbest (-1 where not available). Trade-weighted rates among available rows: Asia R0 P(hit) 0.515, hit-then-new-best 0.200, right 0.315; Rm025 0.508 / 0.109 / 0.399; Rm05 0.430 / 0.046 / 0.384. NY PM R0 0.521 / 0.223 / 0.298; Rm025 0.500 / 0.132 / 0.368; Rm05 0.433 / 0.056 / 0.377. NY AM and London in the log (EXGATE_V2_TIGHTEN_LABELS files; London Rm05 only 0.204 / 0.022 / 0.182: a far stop).
Interaction note: the bare path has no tightened stop. 'Hit' is read from the bare decision-row path: the first row after the decision with price at or through the level (so a hit that happens between two rows, or only intraday between rows ~2 s apart, is seen at the next row, and the fill is assumed AT the level). After the hit the bare path is a counterfactual: what the bare trade did afterwards (new best, Target, stop) is the cost or the saving of having stopped there. Because the trade would be out, a later new best cannot be harvested, which is why hit-then-new-best is the premium. The 'asis' (-1 R) level is the bare stop itself and cannot be tightened. Also the stop level used may be touched by a path the engine would have filled differently (stop moves are uncalibrated; slippage 0 assumed).

## REFERENCE ROWS (item 2): STATE-ONLY ladder (state-bin odds, EX-GATE baseline fires, revised rungs) and FIXED HALF SALE; Asia and NY PM below. Members' ladder: EX-LON / EX-NYPM run the calculator on their own fires file.
State-only fires: PAY (silent everywhere), PROTECT on PROTECT_ALT lines, TIGHTEN (tightest menu level with state 'hit then new best' odds <= 0.25 when the OUT evidence holds K = 5 s), OUT only at HIGH where its line exists. No LOW rung exists in either session (every rung silent at LOW with state-only odds), so there is no LOW row. Dial lines and fires files: LADDER_FIRES_STATE_ONLY_<SESSION>_v1.parquet.
/tmp/fh_ASIA.csv
/tmp/ins_fh_NYPM.csv
/tmp/ins_so_ASIA.csv
/tmp/ins_so_NYPM.csv
ok

### ASIA: revised-ladder dial lines, STATE-ONLY odds (PROTECT = PROTECT_ALT; TIGHTEN right = hit and no new best afterwards; precision rule as 0035Z, >= 30 fired trades)
| rung | dial | line (all trades) | line with each fold held out | held-out precision / touched, folds 0..4 |
|---|---|---|---|---|
| PAY | LOW | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PAY | MEDIUM | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PAY | HIGH | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PROTECT_ALT | LOW | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PROTECT_ALT | MEDIUM | 0.75 | 0.75, 0.75, 0.75, 0.75, 0.75 | 0.737 / 38.8%; 0.733 / 31.1%; 0.746 / 27.1%; 0.767 / 29.2%; 0.727 / 31.4% |
| PROTECT_ALT | HIGH | 0.65 | 0.65, 0.65, 0.65, 0.65, 0.65 | 0.563 / 75.3%; 0.622 / 60.2%; 0.632 / 53.8%; 0.621 / 56.2%; 0.652 / 58.0% |
| TIGHTEN | LOW | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| TIGHTEN | MEDIUM | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| TIGHTEN | HIGH | 0.97 | 0.97, 0.97, 0.97, none, 0.97 | 0.600 / 8.2%; 0.583 / 8.6%; 0.644 / 6.5%; n/a; 0.554 / 7.8% |
| OUT | LOW | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| OUT | MEDIUM | 0.97 | 0.97, 0.97, none, none, 0.97 | 0.676 / 8.2%; 0.646 / 8.6%; n/a; n/a; 0.703 / 7.8% |
| OUT | HIGH | 0.60 | 0.60, 0.60, 0.60, 0.60, 0.60 | 0.599 / 69.7%; 0.596 / 73.5%; 0.607 / 72.9%; 0.620 / 76.7%; 0.601 / 73.0% |

### NYPM: revised-ladder dial lines, STATE-ONLY odds (PROTECT = PROTECT_ALT; TIGHTEN right = hit and no new best afterwards; precision rule as 0035Z, >= 30 fired trades)
| rung | dial | line (all trades) | line with each fold held out | held-out precision / touched, folds 0..4 |
|---|---|---|---|---|
| PAY | LOW | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PAY | MEDIUM | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PAY | HIGH | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PROTECT_ALT | LOW | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PROTECT_ALT | MEDIUM | 0.75 | 0.75, 0.75, 0.75, 0.75, 0.75 | 0.731 / 22.0%; 0.754 / 23.5%; 0.661 / 20.6%; 0.711 / 23.3%; 0.738 / 22.5% |
| PROTECT_ALT | HIGH | 0.75 | 0.75, 0.75, 0.75, 0.75, 0.75 | 0.731 / 22.0%; 0.754 / 23.5%; 0.661 / 20.6%; 0.711 / 23.3%; 0.738 / 22.5% |
| TIGHTEN | LOW | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| TIGHTEN | MEDIUM | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| TIGHTEN | HIGH | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| OUT | LOW | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| OUT | MEDIUM | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| OUT | HIGH | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |

## INSURANCE TABLES (calculator output; R of price per trade, whole-trade R = lots x 20 x stop points; trades in each subset, roll days out)

### ASIA, STATE-ONLY ladder
| dial | subset | trades | acted | PREMIUM R | /trade | PAYOUT R | /trade | NET R | NET /trade | Target trades touched | (a) n | (a) acted | (a) loss without | (a) loss with | (b) n | (b) acted | (b) loss without | (b) loss with | p5 without | p5 with | worst-5% mean without | with | mean result without | with |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MEDIUM | last6m | 1869 | 368 | 62.3 | 0.033 | 51.5 | 0.028 | -10.9 | -0.006 | 16.4% | 203 | 29.1% | -0.982 | -0.886 | 253 | 0.8% | -0.979 | -0.977 | -1.008 | -1.006 | -1.021 | -1.020 | 0.056 | 0.050 |
| MEDIUM | pooled | 7094 | 2212 | 290.4 | 0.041 | 233.6 | 0.033 | -56.9 | -0.008 | 20.2% | 484 | 35.5% | -0.973 | -0.857 | 680 | 1.0% | -0.974 | -0.971 | -1.000 | -1.000 | -1.016 | -1.014 | 0.077 | 0.069 |
| HIGH | last6m | 1869 | 1609 | 758.9 | 0.406 | 653.2 | 0.349 | -105.7 | -0.057 | 71.7% | 203 | 100.0% | -0.982 | -0.158 | 253 | 95.7% | -0.979 | -0.419 | -1.008 | -0.554 | -1.021 | -0.727 | 0.056 | -0.001 |
| HIGH | pooled | 7094 | 6025 | 2478.4 | 0.349 | 2001.9 | 0.282 | -476.5 | -0.067 | 69.8% | 484 | 100.0% | -0.973 | -0.132 | 680 | 91.9% | -0.974 | -0.438 | -1.000 | -0.563 | -1.016 | -0.728 | 0.077 | 0.010 |

### ASIA, FIXED HALF SALE (Josh today)
| dial | subset | trades | acted | PREMIUM R | /trade | PAYOUT R | /trade | NET R | NET /trade | Target trades touched | (a) n | (a) acted | (a) loss without | (a) loss with | (b) n | (b) acted | (b) loss without | (b) loss with | p5 without | p5 with | worst-5% mean without | with | mean result without | with |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| FIXED_HALF | last6m | 1869 | 912 | 165.1 | 0.088 | 137.3 | 0.073 | -27.7 | -0.015 | 99.7% | 203 | 55.2% | -0.982 | -0.567 | 253 | 0.0% | -0.979 | -0.979 | -1.008 | -1.006 | -1.021 | -1.017 | 0.056 | 0.041 |
| FIXED_HALF | pooled | 7094 | 2932 | 497.5 | 0.070 | 401.3 | 0.057 | -96.2 | -0.014 | 99.7% | 484 | 52.9% | -0.973 | -0.571 | 680 | 0.0% | -0.974 | -0.974 | -1.000 | -1.000 | -1.016 | -1.013 | 0.077 | 0.063 |

### NYPM, STATE-ONLY ladder
| dial | subset | trades | acted | PREMIUM R | /trade | PAYOUT R | /trade | NET R | NET /trade | Target trades touched | (a) n | (a) acted | (a) loss without | (a) loss with | (b) n | (b) acted | (b) loss without | (b) loss with | p5 without | p5 with | worst-5% mean without | with | mean result without | with |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MEDIUM | last6m | 461 | 81 | 8.0 | 0.017 | 6.9 | 0.015 | -1.1 | -0.002 | 5.7% | 57 | 7.0% | -0.959 | -0.934 | 55 | 0.0% | -0.969 | -0.969 | -1.000 | -1.000 | -1.003 | -1.003 | 0.069 | 0.067 |
| MEDIUM | pooled | 2678 | 597 | 55.0 | 0.021 | 49.6 | 0.019 | -5.4 | -0.002 | 8.5% | 260 | 10.8% | -0.964 | -0.924 | 299 | 0.0% | -0.971 | -0.971 | -0.997 | -0.996 | -1.002 | -1.002 | 0.058 | 0.056 |
| HIGH | last6m | 461 | 81 | 8.0 | 0.017 | 6.9 | 0.015 | -1.1 | -0.002 | 5.7% | 57 | 7.0% | -0.959 | -0.934 | 55 | 0.0% | -0.969 | -0.969 | -1.000 | -1.000 | -1.003 | -1.003 | 0.069 | 0.067 |
| HIGH | pooled | 2678 | 597 | 55.0 | 0.021 | 49.6 | 0.019 | -5.4 | -0.002 | 8.5% | 260 | 10.8% | -0.964 | -0.924 | 299 | 0.0% | -0.971 | -0.971 | -0.997 | -0.996 | -1.002 | -1.002 | 0.058 | 0.056 |

### NYPM, FIXED HALF SALE (Josh today)
| dial | subset | trades | acted | PREMIUM R | /trade | PAYOUT R | /trade | NET R | NET /trade | Target trades touched | (a) n | (a) acted | (a) loss without | (a) loss with | (b) n | (b) acted | (b) loss without | (b) loss with | p5 without | p5 with | worst-5% mean without | with | mean result without | with |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| FIXED_HALF | last6m | 461 | 204 | 36.0 | 0.078 | 21.7 | 0.047 | -14.3 | -0.031 | 98.7% | 57 | 50.9% | -0.959 | -0.658 | 55 | 0.0% | -0.969 | -0.969 | -1.000 | -0.996 | -1.003 | -1.002 | 0.069 | 0.038 |
| FIXED_HALF | pooled | 2678 | 1014 | 159.2 | 0.059 | 116.8 | 0.044 | -42.4 | -0.016 | 98.7% | 260 | 54.6% | -0.964 | -0.637 | 299 | 0.0% | -0.971 | -0.971 | -0.997 | -0.996 | -1.002 | -1.001 | 0.058 | 0.042 |
## READING (plain words)
- Fixed half sale (Josh today), Asia last six months: acts on 49% of trades and touches 99.7% of the Target trades; premium 0.088 R per trade, payout 0.073, net -0.015 R per trade; of trades that reached 0.3 of the Target and ended at a full stop it reduced 55% first (loss -0.98 R to -0.57 R); it does nothing for straight-to-stop trades; worst 5% unchanged (-1.02 to -1.02). NY PM: net -0.031 R per trade, same pattern.
- State-only ladder, Asia HIGH: the OUT close dominates (acts on 86% of trades, 72% of Target trades touched); it cuts the reach-0.3-then-stop loss from -0.98 to -0.16 R and the straight-to-stop loss to -0.42 R, worst 5% from -1.02 to -0.73 R, at a net cost of -0.057 R per trade (last six months) and a mean result near zero (0.056 to -0.001). MEDIUM (PROTECT only): small, net -0.006 R per trade, reach-0.3-then-stop loss -0.98 to -0.89.
- State-only NY PM: PROTECT only (MEDIUM and HIGH identical): acts on 17-22% of trades, net -0.002 R per trade, reach-0.3-then-stop loss -0.96 to -0.93 (small); no tail relief for straight-to-stop trades.
- TIGHTEN exists only at Asia HIGH (line 0.97, 550 trades, 8% touched) in the state-only baseline.
