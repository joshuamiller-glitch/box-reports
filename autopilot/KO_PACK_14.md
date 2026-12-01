# KO_PACK_14: RDO9: Renko-10 bricks (corrected scale), levels-gaps break (native unit, n 2, k 0.5, both sides) + VWAP side + EMA200 + 20-brick breakout + brick delta + Supertrend, bracket 25 / 25 with a 35-minute time exit, cooldown 1 (EX-LINEUP2, 2026-12-01; research only, nothing on live/execution servers)

Status: CANDIDATE (not a build decision) from the redo of the Asia knock-out population on corrected-scale bars (EX_REDO.md section 6 row, EX_RDO2.md exact read of set TL3_HF_RDO9): a cell of the RDO1..30 list (chosen on P0..P2 tape from the Asia ladder population); exact engine all five periods positive: YES; both worst NQ quarters positive: NO (Aug-Oct 2023 -2,726, Jan-Mar 2025 2,735); in the EX_RDO2 seven-cell list of 'positive in all five periods AND both worst quarters': NO. 42-month exact: net 23,046, max DD 10,301, return/DD 2.2. Weak spots: (1) it FAILS the worst-quarter test: Aug-Oct 2023 -2,726 (drawdown 3,497), Jan-Mar 2025 +2,735; positive in all five exact periods only, with P3 +1,066 (drawdown 3,451, R/DD 0.31) and P4 +3,252 (drawdown 2,886) thin; (2) it is the smallest and most front-loaded of the new cells: 42 months 23,046 on a 10,301 drawdown (R/DD 2.2); P0 +16,571 is 72% of the 42-month net, and the daily-grid fold columns of EX_RDO2 T4 (1 lot, cell alone) are -1,850 in fold A against +24,896 in fold B; (3) exact vs tape: P0 16,571 / 17,091 (x0.97, exact trades 287 of 297), P1 5,207 / 8,398 (x0.62), P2 6,335 / 8,495 (x0.75), P3 1,066 / 345, P4 3,252 / 2,934; 42 months x0.80; (4) side balance: exact P0 longs +7,300 / shorts +9,271, P1 +1,466 / +3,741, P2 +4,412 / +1,923, 42 months +15,696 / +7,350 (68% long); (5) a five-condition stack (VWAP side, EMA200, 20-brick breakout, brick delta, Supertrend) cut 6,631 base signals in Asia-eligible bricks to 1,606 (24%); that is the largest filter fit of the three packs, and 'gaps' is a misnomer in Asia: the signals come from the prior-RTH-close line (3,261 of 6,631) and the prior-day midpoints (HB_PD 1,632, HB_PDF 1,173), the unfilled-gap line itself is NaN outside RTH; (6) payoff shape: 25 / 25 points with a 35-minute time exit and cooldown 1: tape over all periods P0..P4 (1271 trades): win rate 52%, mean winner 370 $, mean loser -351 $ (net of fee); no sibling cell of this trigger is in RDO1..30 (the same base appears only once), so there is no confirmation inside the list; (7) (recency) the exact engine ends 2026-10-30; the tape estimator has 26 further trades 2026-10-31..11-13 with net -2,947 $ (longs -3,350, shorts +404), which is why the tape P0 row above differs from the exact-window tape figure quoted in these weak spots. Real 6-lot capacity (EX_LINEUP2_capacity.md, 42 of 42 months done): exact 6-lot net P0 / P1 / P2 / P3 / P4 = +43.8k / +20.6k / +11.1k / -6.8k / +8.2k; ALL +21.3k against 6 x the exact 1-lot ALL +138.3k: ratio real 6-lot / (6 x 1-lot) = 0.15; real max DD 66.6k vs 6 x 1-lot max DD 60.6k; worst week -18.4k vs -23.1k; mean lots per trade 5.14 / 1.00. Selected after seeing P0..P2 (in-sample for the pick; P3 / P4 and 2023 untouched). Not a build decision.

## Exact-engine record (set TL3_HF_RDO9_renko_10, 1 lot, book MF1, fee $4.84/trade; 42 months 2023-04..2026-10 without 2025-11; exact runs end 2026-10-30) beside the tape estimator (to 2026-11-13)
| period | exact net $ / max DD $ / R/DD | tape trades | tape net $ | tape max DD $ | tape R/DD | tape longs net $ | tape shorts net $ |
|---|---|---|---|---|---|---|---|
| P0 | 16,571 / 6,050 / 2.7 | 323 | 14,144 | 4,856 | 2.91 | 2,901 | 11,243 |
| P1 | 5,207 / 4,014 / 1.3 | 223 | 11,119 | 4,451 | 2.50 | 3,765 | 7,354 |
| P2 | 6,335 / 2,954 / 2.1 | 203 | 10,058 | 3,014 | 3.34 | 5,862 | 4,196 |
| P3 | 1,066 / 3,451 / 0.3 | 165 | 345 | 4,433 | 0.08 | -796 | 1,141 |
| P4 | 3,252 / 2,886 / 1.1 | 140 | 2,934 | 2,912 | 1.01 | 6,231 | -3,297 |

Exact quarter columns (net $ / max DD $ / trades; the tape estimator in brackets): Aug-Oct 2023 -2,726 / 3,497 / 55 (tape -2,731, 55 trades); Jan-Mar 2025 2,735 / 3,451 / 95 (tape 2,027, 95 trades). 42 months exact 23,046 / 10,301 / 1192 trades (tape 28,853, 1214 trades).
Exact P0 longs / shorts net $: 7,300 / 9,271; P1 1,466 / 3,741; P2 4,412 / 1,923; 42 months 15,696 / 7,350. Exact/tape ratio P0 (same months, EX_RDO2 T3) 0.97; exact trades / tape trades P0 287 / 297. Periods: P0 2026-05-13..11-13 (exact to 10-30), P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12 (tape periods cut on the entry timestamp, so a boundary trade can differ from the EX_REDO table by one trade).
Sleeve value (EX_RDO2 T4, 1 lot, daily grid): alone L3M 4,440, L6M 16,328, 42m 23,046; added to the live Asia row: 42m 1,093,298 (live 1,070,252), Asia max DD 51,994 (live 51,117); added to the v47 joint: 42m 4,601,920, joint max DD 98,035 (live 98,342), L3M joint DD 54,023 (live 53,509). It does not replace AS-NR7 / RSI / PNF (EX_RDO2 T4).
Real 6-lot capacity (EX_LINEUP2_capacity.md, 42 of 42 months done): exact 6-lot net P0 / P1 / P2 / P3 / P4 = +43.8k / +20.6k / +11.1k / -6.8k / +8.2k; ALL +21.3k against 6 x the exact 1-lot ALL +138.3k: ratio real 6-lot / (6 x 1-lot) = 0.15; real max DD 66.6k vs 6 x 1-lot max DD 60.6k; worst week -18.4k vs -23.1k; mean lots per trade 5.14 / 1.00.

## Definitions
Cell: row `renko_10`, base `LAD_levels_gaps_break_native_1274_both_WITH`, filter set `vwap+ema200+lb20+dlt+B_supertrend`, bracket `d_x25_T35_cd1` (family d: target = stop = 25 points, time exit 35 minutes after the fill, cd1 = no new entry on the bar in which the exit happened).

## Bar row
* renko_10: plain RENKO bricks of B = max(2, round(10 x s_rng)) TICKS, s_rng = trailing 20-trade-date median of the daily range / R0 from the CORRECTED stats table (B = 33, 33, 34 ticks on 2026-11-11..13); a reversal needs 2 bricks (opens one brick back, closes 2B from the last brick close), no wicks (h - l = B ticks), several bricks on one print share known_ts; restart at session / contract change (no part bars). Code and observed |c-o| in the EX-LINEUP2 section below.

## Triggers (grid registry modules, code/th_grid/<module>.py, signal_fn(bars, params) -> (side, bar_idx, sig_ts); edge events, evaluated on bar i with bars <= i)
* base_1274: trig_levels_gaps | break_native | {"n": 2, "k": 0.5} | mode both (WITH): nine gap / naked-level / prior-day lines (in Asia the live ones are prior RTH close, prior-day and prior-full-day midpoints and the naked prior POC / VWAP-close lines); the signal is the second consecutive close beyond a line by k x u = 0.5 x u, u = median bar range of the previous 100 bricks (about half a brick).
## Filters (code/hf/hf_stack.build_words; all read AT THE SIGNAL BAR i close, causal, on the row's continuous bar series; long needs the condition true, short needs its mirror)
* vwap: close > session VWAP (short <), bit 0.
* ema200: close_i > EMA(close, span=200, adjust=False) (short: <), bit 2.
* lb20: close_i above the highest high of the previous 20 bricks (short: below the lowest low), bit 4.
* dlt: brick delta > 0 for a long, < 0 for a short, bit 12.
* B_supertrend: trig_trend_supertrend.state_fn (plain, len 10, width 3.0): +1 long / -1 short, bit 13.
## Tape-blocked signal rule and bracket (code/hf/hf_core.py walk_multi + block_acc, identical to gcore2.walk1 on 2,400 test trades)
* entry: market order stamped known_ts + 1 s, filled at the first print at/after it + measured slip (autopilot/BAR_SLIPPAGE_TABLE.csv, 2 lots, session x bar family: price rows 'rng', activity rows 'vol'); one position at a time per cell; a signal is skipped while a trade is open or within the cooldown: cd1 = no new entry on the bar in which the exit happened (entry bar index must exceed the exit bar), cd5 = 5 bars after the exit's bar; cap none.
* bracket: stop = first print at or through the stop level, exit print minus/plus 1 tick; target = first print one tick THROUGH the target level, exit at the level; T0 = no time exit, every trade flat at the session end (Asia 02:00 ET) at the last print -/+ 1 tick (bell); T<m> = time exit m minutes after the fill, first print after it.
* fee $4.84 per lot round trip (0.242 pt); points x $20.
* NOTE: in the exact engine the same events are injected through th_majorf/mf_inject (uw_inject style, native stop/target bracket, engine fills): the engine blocks while a position is open and applies its gates (taken ~60% of tape signals in the RV template).


## VECTORS (generated from the corrected bar row + tape by code/ex_lineup2/ko_pack5v.py (= code/ex_rdo2/ko_pack4v.py with bit 4/5 labels, family d bracket text and lb20 columns) on the tape-estimator trade list of the EX_REDO run; the module state functions and filter bits are the ones the stacked run used)
### Trigger as coded
- module `th_grid/trig_levels_gaps.py`, `signal_fn(b, par)`, par = {"n": 2, "k": 0.5} with variant = `break_native`, mode `both`, side convention of this cell: WITH (as the module emits); base tag `LAD_levels_gaps_break_native_1274_both_WITH`
- module docstring:
```
W-GRIDD family D level trigger: gaps. Unfilled RTH gap (prior close), naked prior POCs and prior-VWAP closes, prior settlement/close, half-back of prior day and overnight range.
```
- row `renko_10`: 1530782 bars
### Filters (mask M = 12309 binary 0b11000000010101; a signal passes iff (word & M) == M; word = WL for long, WS for short)
- bit 0: session VWAP side (close > / < vw, vw = trading-day volume-weighted hlc3)
- bit 2: close vs EMA200
- bit 4: close above the highest HIGH of the previous 20 bars (long) / below the lowest LOW of the previous 20 bars (short): hf_stack.roll_prior(h, 20, max) / (l, 20, min), the current bar excluded
- bit 12: bar delta (b.dlt) > 0 long / < 0 short
- bit 13: second trigger state trig_trend_supertrend: module.state_fn(b, DEFAULTS) == +1 long / -1 short; DEFAULTS={"variant": "plain", "len": 10, "width": 3.0}
- state is read at the SIGNAL BAR itself (index bar_idx = the bar whose closing print revealed the signal, known_ts); no look-ahead beyond that bar; part bars: only bars with part_ok & sess_ok & session code 0 (Asia) are eligible.
### Bracket / trade control (cell `d_x25_T35_cd1`)
- family d: target 25 pt, stop 25 pt, time exit 35 min (0 = none; the session end 02:00 ET flat applies to every cell) [family d: target = stop = x pt, time exit T minutes after the fill], cooldown 1 completed bars after an exit, one position at a time, 1 lot; entry = first print >= known_ts + 1 s + measured slip (hf_core walk), stop fills at the first print at/through the level, target needs a print 1 tick THROUGH (HF_TGT_OFF=1); fee $4.84 per lot.
### Counts
- signals of the base trigger in Asia eligible bars: 6631; PASS the filter mask: 1606; trades in the tape list: 1271
### Last 30 PASSING signals, then the last 30 BLOCKED signals (state of each required condition; TAKEN = a trade exists in the tape list for that bar, else cooldown / open position / session rule)
```
2026-10-27 01:29:00 bar 1506762 side -1 o/h/l/c 29365.00/29365.00/29359.50/29359.50 dlt -23 vw 29485.51 ema100 29422.48 ema200 29445.82 ema500 29466.50 hi20p 29431.00 lo20p 29365.00 atr14 6.595 atr800 7.268 vr800 0.907 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-10-27 18:00:01 bar 1507923 side +1 o/h/l/c 29820.25/29826.25/29820.25/29826.25 dlt 6 vw 29819.91 ema100 29813.46 ema200 29796.40 ema500 29725.76 hi20p 29824.75 lo20p 29780.75 atr14 8.424 atr800 7.279 vr800 1.157 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-10-27 20:32:11 bar 1507998 side -1 o/h/l/c 29808.25/29808.25/29802.25/29802.25 dlt -74 vw 29826.45 ema100 29823.73 ema200 29811.90 ema500 29751.49 hi20p 29844.25 lo20p 29808.25 atr14 7.425 atr800 7.328 vr800 1.013 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-05 19:07:12 bar 1517575 side +1 o/h/l/c 26756.25/26763.50/26756.25/26763.50 dlt 3 vw 26568.58 ema100 26667.85 ema200 26626.71 ema500 26602.16 hi20p 26756.25 lo20p 26691.00 atr14 9.149 atr800 9.553 vr800 0.958 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-05 19:39:15 bar 1517753 side +1 o/h/l/c 26973.75/26981.00/26973.75/26981.00 dlt 27 vw 26661.88 ema100 26895.97 ema200 26837.74 ema500 26735.80 hi20p 26973.75 lo20p 26923.00 atr14 9.045 atr800 9.483 vr800 0.954 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-05 20:07:50 bar 1517893 side +1 o/h/l/c 26973.75/26981.00/26973.75/26981.00 dlt 43 vw 26710.49 ema100 26903.50 ema200 26885.36 ema500 26806.66 hi20p 26973.75 lo20p 26908.50 atr14 8.272 atr800 9.486 vr800 0.872 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-05 20:14:26 bar 1517941 side +1 o/h/l/c 26973.75/26981.00/26973.75/26981.00 dlt 42 vw 26720.86 ema100 26919.39 ema200 26902.25 ema500 26828.23 hi20p 26973.75 lo20p 26879.50 atr14 8.758 atr800 9.479 vr800 0.924 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-05 20:52:25 bar 1518097 side +1 o/h/l/c 26973.75/26981.00/26973.75/26981.00 dlt 35 vw 26750.11 ema100 26921.24 ema200 26913.23 ema500 26867.99 hi20p 26973.75 lo20p 26894.00 atr14 10.119 atr800 9.447 vr800 1.071 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-05 21:00:00 bar 1518131 side +1 o/h/l/c 26973.75/26981.00/26973.75/26981.00 dlt 10 vw 26758.57 ema100 26938.84 ema200 26926.14 ema500 26879.53 hi20p 26973.75 lo20p 26915.75 atr14 8.942 atr800 9.444 vr800 0.947 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-05 21:10:48 bar 1518173 side +1 o/h/l/c 27046.25/27053.50/27046.25/27053.50 dlt 43 vw 26768.40 ema100 26980.28 ema200 26954.83 ema500 26899.48 hi20p 27046.25 lo20p 26988.25 atr14 9.335 atr800 9.455 vr800 0.987 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-06 00:03:50 bar 1518521 side +1 o/h/l/c 27046.25/27053.50/27046.25/27053.50 dlt 43 vw 26854.55 ema100 27001.58 ema200 27001.03 ema500 26986.67 hi20p 27046.25 lo20p 26995.50 atr14 9.137 atr800 9.594 vr800 0.952 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-06 01:47:30 bar 1518675 side +1 o/h/l/c 26973.75/26981.00/26973.75/26981.00 dlt 25 vw 26866.64 ema100 26953.86 ema200 26964.94 ema500 26973.62 hi20p 26973.75 lo20p 26915.75 atr14 9.314 atr800 9.565 vr800 0.974 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-08 18:00:22 bar 1521707 side -1 o/h/l/c 26886.00/26886.00/26878.50/26878.50 dlt -13 vw 26906.30 ema100 27018.91 ema200 27071.85 ema500 27114.87 hi20p 26961.00 lo20p 26886.00 atr14 11.493 atr800 10.091 vr800 1.139 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-08 18:05:02 bar 1521786 side +1 o/h/l/c 27081.00/27088.50/27081.00/27088.50 dlt 9 vw 26915.99 ema100 26963.81 ema200 26996.59 ema500 27063.36 hi20p 27081.00 lo20p 26961.00 atr14 8.766 atr800 10.017 vr800 0.875 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-08 18:06:11 bar 1521815 side +1 o/h/l/c 27088.50/27096.00/27088.50/27096.00 dlt 17 vw 26948.22 ema100 27008.23 ema200 27013.70 ema500 27063.48 hi20p 27088.50 lo20p 27021.00 atr14 10.276 atr800 10.020 vr800 1.026 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-08 18:21:32 bar 1521902 side +1 o/h/l/c 27186.00/27193.50/27186.00/27193.50 dlt 16 vw 27025.87 ema100 27110.70 ema200 27080.90 ema500 27082.27 hi20p 27186.00 lo20p 27103.50 atr14 8.900 atr800 9.990 vr800 0.891 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-08 19:55:30 bar 1522370 side +1 o/h/l/c 27081.00/27088.50/27081.00/27088.50 dlt 27 vw 27012.88 ema100 26996.52 ema200 26990.41 ema500 27005.70 hi20p 27081.00 lo20p 27021.00 atr14 10.751 atr800 9.989 vr800 1.076 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-08 20:41:49 bar 1522512 side +1 o/h/l/c 27081.00/27088.50/27081.00/27088.50 dlt 11 vw 27018.64 ema100 27003.21 ema200 27005.19 ema500 27010.84 hi20p 27081.00 lo20p 26968.50 atr14 9.198 atr800 9.977 vr800 0.922 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-08 21:13:17 bar 1522566 side +1 o/h/l/c 27216.00/27223.50/27216.00/27223.50 dlt 75 vw 27035.43 ema100 27106.97 ema200 27067.72 ema500 27038.24 hi20p 27216.00 lo20p 27141.00 atr14 10.031 atr800 9.961 vr800 1.007 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-09 01:33:23 bar 1522835 side -1 o/h/l/c 27066.00/27066.00/27058.50/27058.50 dlt -68 vw 27102.72 ema100 27129.98 ema200 27153.64 ema500 27135.62 hi20p 27126.00 lo20p 27066.00 atr14 8.970 atr800 10.084 vr800 0.890 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-09 01:58:42 bar 1522861 side -1 o/h/l/c 27066.00/27066.00/27058.50/27058.50 dlt -2 vw 27102.11 ema100 27113.87 ema200 27139.21 ema500 27131.19 hi20p 27126.00 lo20p 27066.00 atr14 9.473 atr800 10.057 vr800 0.942 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-09 19:51:05 bar 1524397 side -1 o/h/l/c 27998.00/27998.00/27989.75/27989.75 dlt -39 vw 28052.61 ema100 28047.28 ema200 28038.60 ema500 27962.18 hi20p 28097.00 lo20p 27998.00 atr14 10.688 atr800 9.997 vr800 1.069 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-10 00:37:05 bar 1524566 side +1 o/h/l/c 28014.50/28022.75/28014.50/28022.75 dlt 38 vw 27991.77 ema100 27964.36 ema200 27980.97 ema500 27967.78 hi20p 28014.50 lo20p 27932.00 atr14 10.632 atr800 10.210 vr800 1.041 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-11 18:00:00 bar 1527097 side -1 o/h/l/c 28265.00/28265.00/28256.75/28256.75 dlt -28 vw 28293.50 ema100 28481.39 ema200 28495.22 ema500 28420.60 hi20p 28483.75 lo20p 28265.00 atr14 17.491 atr800 11.280 vr800 1.551 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-11 18:32:18 bar 1527246 side +1 o/h/l/c 28281.50/28289.75/28281.50/28289.75 dlt 19 vw 28215.52 ema100 28229.37 ema200 28279.85 ema500 28330.08 hi20p 28281.50 lo20p 28190.75 atr14 10.741 atr800 11.322 vr800 0.949 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-11 20:34:32 bar 1527370 side +1 o/h/l/c 28281.50/28289.75/28281.50/28289.75 dlt 36 vw 28223.50 ema100 28229.84 ema200 28243.56 ema500 28290.41 hi20p 28281.50 lo20p 28190.75 atr14 11.133 atr800 11.298 vr800 0.985 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-12 22:52:05 bar 1529164 side -1 o/h/l/c 28382.25/28382.25/28373.75/28373.75 dlt -32 vw 28509.61 ema100 28473.65 ema200 28478.67 ema500 28459.08 hi20p 28450.25 lo20p 28382.25 atr14 11.444 atr800 10.979 vr800 1.042 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-12 23:00:51 bar 1529169 side -1 o/h/l/c 28339.75/28339.75/28331.25/28331.25 dlt -57 vw 28504.87 ema100 28461.68 ema200 28472.30 ema500 28456.88 hi20p 28424.75 lo20p 28339.75 atr14 10.532 atr800 10.964 vr800 0.961 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-13 00:30:16 bar 1529205 side -1 o/h/l/c 28339.75/28339.75/28331.25/28331.25 dlt -206 vw 28478.22 ema100 28410.10 ema200 28438.55 ema500 28443.93 hi20p 28399.25 lo20p 28339.75 atr14 10.898 atr800 10.980 vr800 0.993 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS TAKEN
2026-11-13 00:34:00 bar 1529207 side -1 o/h/l/c 28322.75/28322.75/28314.25/28314.25 dlt -133 vw 28476.08 ema100 28406.50 ema200 28436.17 ema500 28442.93 hi20p 28399.25 lo20p 28322.75 atr14 10.568 atr800 10.974 vr800 0.963 | b0=ok b2=ok b4=ok b12=ok b13=ok | PASS -
--- blocked ---
2026-11-09 21:41:07 bar 1524497 side -1 o/h/l/c 27998.00/27998.00/27989.75/27989.75 dlt -41 vw 28021.90 ema100 28006.19 ema200 28013.54 ema500 27974.22 hi20p 28039.25 lo20p 27981.50 atr14 10.715 atr800 10.160 vr800 1.055 | b0=ok b2=ok b4=NO b12=ok b13=ok | BLOCK -
2026-11-09 21:48:43 bar 1524502 side +1 o/h/l/c 28014.50/28022.75/28014.50/28022.75 dlt 65 vw 28021.41 ema100 28006.08 ema200 28013.11 ema500 27974.83 hi20p 28039.25 lo20p 27981.50 atr14 10.424 atr800 10.159 vr800 1.026 | b0=ok b2=ok b4=NO b12=ok b13=ok | BLOCK -
2026-11-09 21:55:33 bar 1524505 side -1 o/h/l/c 27998.00/27998.00/27989.75/27989.75 dlt -38 vw 28020.90 ema100 28005.60 ema200 28012.66 ema500 27975.10 hi20p 28039.25 lo20p 27981.50 atr14 10.499 atr800 10.162 vr800 1.033 | b0=ok b2=ok b4=NO b12=ok b13=NO | BLOCK -
2026-11-10 01:13:57 bar 1524577 side -1 o/h/l/c 27998.00/27998.00/27989.75/27989.75 dlt -12 vw 27994.30 ema100 27974.96 ema200 27984.89 ema500 27969.98 hi20p 28047.50 lo20p 27956.75 atr14 10.635 atr800 10.214 vr800 1.041 | b0=ok b2=NO b4=NO b12=ok b13=ok | BLOCK -
2026-11-10 01:30:14 bar 1524585 side -1 o/h/l/c 27998.00/27998.00/27989.75/27989.75 dlt -7 vw 27994.38 ema100 27977.81 ema200 27985.59 ema500 27970.73 hi20p 28047.50 lo20p 27973.25 atr14 10.522 atr800 10.215 vr800 1.030 | b0=ok b2=NO b4=NO b12=ok b13=NO | BLOCK -
2026-11-10 01:35:41 bar 1524588 side -1 o/h/l/c 27989.75/27989.75/27981.50/27981.50 dlt -17 vw 27994.42 ema100 27978.65 ema200 27985.79 ema500 27970.99 hi20p 28047.50 lo20p 27973.25 atr14 11.125 atr800 10.228 vr800 1.088 | b0=ok b2=ok b4=NO b12=ok b13=NO | BLOCK -
2026-11-11 18:00:00 bar 1527093 side -1 o/h/l/c 28298.00/28298.00/28289.75/28289.75 dlt 1 vw 28300.71 ema100 28499.08 ema200 28504.45 ema500 28423.04 hi20p 28500.25 lo20p 28298.00 atr14 20.679 atr800 11.296 vr800 1.831 | b0=ok b2=ok b4=ok b12=NO b13=ok | BLOCK -
2026-11-11 18:02:19 bar 1527146 side +1 o/h/l/c 28281.50/28289.75/28281.50/28289.75 dlt -18 vw 28226.13 ema100 28323.37 ema200 28390.94 ema500 28385.73 hi20p 28281.50 lo20p 28207.25 atr14 11.296 atr800 11.251 vr800 1.004 | b0=ok b2=NO b4=ok b12=NO b13=ok | BLOCK -
2026-11-11 18:03:06 bar 1527157 side -1 o/h/l/c 28265.00/28265.00/28256.75/28256.75 dlt -12 vw 28237.18 ema100 28316.68 ema200 28380.42 ema500 28381.63 hi20p 28314.50 lo20p 28232.00 atr14 10.733 atr800 11.240 vr800 0.955 | b0=NO b2=ok b4=NO b12=ok b13=ok | BLOCK -
2026-11-11 18:03:32 bar 1527160 side -1 o/h/l/c 28256.75/28256.75/28248.50/28248.50 dlt -45 vw 28238.77 ema100 28313.34 ema200 28376.85 ema500 28380.17 hi20p 28314.50 lo20p 28248.50 atr14 11.294 atr800 11.250 vr800 1.004 | b0=NO b2=ok b4=NO b12=ok b13=ok | BLOCK -
2026-11-11 18:35:17 bar 1527251 side -1 o/h/l/c 28265.00/28265.00/28256.75/28256.75 dlt -34 vw 28218.44 ema100 28233.07 ema200 28279.28 ema500 28328.85 hi20p 28289.75 lo20p 28190.75 atr14 11.463 atr800 11.334 vr800 1.011 | b0=NO b2=ok b4=NO b12=ok b13=NO | BLOCK -
2026-11-11 18:36:58 bar 1527256 side -1 o/h/l/c 28256.75/28256.75/28248.50/28248.50 dlt -9 vw 28219.66 ema100 28235.47 ema200 28278.26 ema500 28327.46 hi20p 28289.75 lo20p 28215.50 atr14 11.487 atr800 11.335 vr800 1.013 | b0=NO b2=ok b4=NO b12=ok b13=ok | BLOCK -
2026-11-11 20:36:33 bar 1527375 side -1 o/h/l/c 28265.00/28265.00/28256.75/28256.75 dlt -7 vw 28224.34 ema100 28234.09 ema200 28245.08 ema500 28290.11 hi20p 28298.00 lo20p 28207.25 atr14 10.712 atr800 11.290 vr800 0.949 | b0=NO b2=NO b4=NO b12=ok b13=ok | BLOCK -
2026-11-11 20:39:33 bar 1527380 side +1 o/h/l/c 28281.50/28289.75/28281.50/28289.75 dlt 34 vw 28225.06 ema100 28237.70 ema200 28246.38 ema500 28289.74 hi20p 28298.00 lo20p 28223.75 atr14 10.422 atr800 11.281 vr800 0.924 | b0=ok b2=ok b4=NO b12=ok b13=ok | BLOCK -
2026-11-11 20:47:07 bar 1527384 side +1 o/h/l/c 28281.50/28289.75/28281.50/28289.75 dlt 28 vw 28226.10 ema100 28240.76 ema200 28247.60 ema500 28289.54 hi20p 28298.00 lo20p 28248.50 atr14 10.884 atr800 11.286 vr800 0.964 | b0=ok b2=ok b4=NO b12=ok b13=ok | BLOCK -
2026-11-11 20:51:07 bar 1527387 side +1 o/h/l/c 28289.75/28298.00/28289.75/28298.00 dlt 63 vw 28226.98 ema100 28243.46 ema200 28248.77 ema500 28289.51 hi20p 28298.00 lo20p 28248.50 atr14 11.414 atr800 11.296 vr800 1.010 | b0=ok b2=ok b4=NO b12=ok b13=ok | BLOCK -
2026-11-11 22:22:31 bar 1527439 side -1 o/h/l/c 28265.00/28265.00/28256.75/28256.75 dlt -46 vw 28248.97 ema100 28287.38 ema200 28275.09 ema500 28294.30 hi20p 28331.00 lo20p 28265.00 atr14 10.704 atr800 11.273 vr800 0.950 | b0=NO b2=ok b4=ok b12=ok b13=ok | BLOCK -
2026-11-11 22:33:53 bar 1527448 side -1 o/h/l/c 28256.75/28256.75/28248.50/28248.50 dlt -27 vw 28249.26 ema100 28282.51 ema200 28273.60 ema500 28293.00 hi20p 28331.00 lo20p 28240.25 atr14 11.414 atr800 11.280 vr800 1.012 | b0=ok b2=ok b4=NO b12=ok b13=ok | BLOCK -
2026-11-11 23:20:25 bar 1527466 side -1 o/h/l/c 28256.75/28256.75/28248.50/28248.50 dlt -27 vw 28248.58 ema100 28269.50 ema200 28267.89 ema500 28289.22 hi20p 28273.25 lo20p 28207.25 atr14 10.901 atr800 11.274 vr800 0.967 | b0=ok b2=ok b4=NO b12=ok b13=NO | BLOCK -
2026-11-12 22:35:15 bar 1529154 side +1 o/h/l/c 28407.75/28416.25/28407.75/28416.25 dlt 28 vw 28515.10 ema100 28490.95 ema200 28487.40 ema500 28461.66 hi20p 28509.75 lo20p 28390.75 atr14 10.548 atr800 10.957 vr800 0.963 | b0=NO b2=NO b4=NO b12=ok b13=NO | BLOCK -
2026-11-12 22:46:00 bar 1529160 side +1 o/h/l/c 28407.75/28416.25/28407.75/28416.25 dlt 58 vw 28511.63 ema100 28480.92 ema200 28482.44 ema500 28460.25 hi20p 28484.25 lo20p 28390.75 atr14 11.806 atr800 10.981 vr800 1.075 | b0=NO b2=NO b4=NO b12=ok b13=NO | BLOCK -
2026-11-12 23:03:37 bar 1529172 side +1 o/h/l/c 28339.75/28348.25/28339.75/28348.25 dlt 3 vw 28502.19 ema100 28454.43 ema200 28468.30 ema500 28455.45 hi20p 28416.25 lo20p 28322.75 atr14 10.691 atr800 10.965 vr800 0.975 | b0=NO b2=NO b4=NO b12=ok b13=NO | BLOCK -
2026-11-12 23:04:30 bar 1529174 side +1 o/h/l/c 28356.75/28365.25/28356.75/28365.25 dlt 59 vw 28501.36 ema100 28450.76 ema200 28466.18 ema500 28454.70 hi20p 28416.25 lo20p 28322.75 atr14 10.389 atr800 10.959 vr800 0.948 | b0=NO b2=NO b4=NO b12=ok b13=ok | BLOCK -
2026-11-12 23:08:35 bar 1529177 side -1 o/h/l/c 28339.75/28339.75/28331.25/28331.25 dlt -21 vw 28498.82 ema100 28444.29 ema200 28462.44 ema500 28453.33 hi20p 28416.25 lo20p 28322.75 atr14 10.536 atr800 10.960 vr800 0.961 | b0=ok b2=ok b4=NO b12=ok b13=NO | BLOCK -
2026-11-12 23:15:40 bar 1529179 side +1 o/h/l/c 28348.25/28356.75/28348.25/28356.75 dlt 25 vw 28496.74 ema100 28440.70 ema200 28460.26 ema500 28452.52 hi20p 28416.25 lo20p 28322.75 atr14 10.819 atr800 10.965 vr800 0.987 | b0=NO b2=NO b4=NO b12=ok b13=ok | BLOCK -
2026-11-12 23:15:51 bar 1529180 side +1 o/h/l/c 28356.75/28365.25/28356.75/28365.25 dlt 59 vw 28496.54 ema100 28439.20 ema200 28459.32 ema500 28452.18 hi20p 28416.25 lo20p 28322.75 atr14 10.654 atr800 10.962 vr800 0.972 | b0=NO b2=NO b4=NO b12=ok b13=ok | BLOCK -
2026-11-12 23:19:48 bar 1529184 side +1 o/h/l/c 28356.75/28365.25/28356.75/28365.25 dlt 16 vw 28495.06 ema100 28432.55 ema200 28455.13 ema500 28450.59 hi20p 28382.25 lo20p 28322.75 atr14 11.151 atr800 10.971 vr800 1.016 | b0=NO b2=NO b4=NO b12=ok b13=ok | BLOCK -
2026-11-12 23:57:14 bar 1529196 side -1 o/h/l/c 28382.25/28382.25/28373.75/28373.75 dlt 20 vw 28486.48 ema100 28420.55 ema200 28446.20 ema500 28447.10 hi20p 28399.25 lo20p 28331.25 atr14 11.535 atr800 10.987 vr800 1.050 | b0=ok b2=ok b4=NO b12=NO b13=NO | BLOCK -
2026-11-13 00:47:10 bar 1529213 side -1 o/h/l/c 28322.75/28322.75/28314.25/28314.25 dlt -37 vw 28472.60 ema100 28397.65 ema200 28429.89 ema500 28440.21 hi20p 28399.25 lo20p 28314.25 atr14 11.818 atr800 10.998 vr800 1.075 | b0=ok b2=ok b4=NO b12=ok b13=ok | BLOCK -
2026-11-13 01:59:36 bar 1529242 side +1 o/h/l/c 28339.75/28348.25/28339.75/28348.25 dlt 28 vw 28441.59 ema100 28355.05 ema200 28397.14 ema500 28424.76 hi20p 28339.75 lo20p 28271.75 atr14 10.250 atr800 10.981 vr800 0.933 | b0=NO b2=NO b4=ok b12=ok b13=ok | BLOCK -
```
### 60 bars ending at the last PASS signal bar (2026-11-13 00:34:00): every intermediate value
```
bar | close ts ET | o | h | l | c | dlt | vw | ema100 | ema200 | ema500 | hi20p | lo20p | tr | atr14 | atr800 | vr800 | supertrend | macd | psar | adx_di | heikin | hma_turn | kama | ma_ema
1529148 | 2026-11-12 22:22:46 | 28433.25 | 28433.25 | 28424.75 | 28424.75 | -103 | 28520.14 | 28501.74 | 28492.41 | 28463.00 | 28509.75 | 28433.25 | 8.50 | 10.816 | 10.965 | 0.986 | -1 -1 -1 +1 -1 -1 -1 -1
1529149 | 2026-11-12 22:23:17 | 28424.75 | 28424.75 | 28416.25 | 28416.25 | -48 | 28519.80 | 28500.05 | 28491.65 | 28462.82 | 28509.75 | 28424.75 | 8.50 | 10.650 | 10.962 | 0.972 | -1 -1 -1 +1 -1 -1 -1 -1
1529150 | 2026-11-12 22:30:00 | 28416.25 | 28416.25 | 28407.75 | 28407.75 | -53 | 28518.00 | 28498.22 | 28490.82 | 28462.60 | 28509.75 | 28416.25 | 8.50 | 10.497 | 10.959 | 0.958 | -1 -1 -1 +1 -1 -1 -1 -1
1529151 | 2026-11-12 22:32:55 | 28407.75 | 28407.75 | 28399.25 | 28399.25 | -98 | 28516.68 | 28496.26 | 28489.91 | 28462.34 | 28509.75 | 28407.75 | 8.50 | 10.354 | 10.956 | 0.945 | -1 -1 -1 +1 -1 -1 -1 -1
1529152 | 2026-11-12 22:33:12 | 28399.25 | 28399.25 | 28390.75 | 28390.75 | -56 | 28516.26 | 28494.17 | 28488.92 | 28462.06 | 28509.75 | 28399.25 | 8.50 | 10.222 | 10.953 | 0.933 | -1 -1 -1 +1 -1 -1 -1 -1
1529153 | 2026-11-12 22:34:46 | 28399.25 | 28407.75 | 28399.25 | 28407.75 | 35 | 28515.53 | 28492.46 | 28488.11 | 28461.84 | 28509.75 | 28390.75 | 17.00 | 10.706 | 10.960 | 0.977 | -1 -1 -1 +1 -1 -1 -1 -1
1529154 | 2026-11-12 22:35:15 | 28407.75 | 28416.25 | 28407.75 | 28416.25 | 28 | 28515.10 | 28490.95 | 28487.40 | 28461.66 | 28509.75 | 28390.75 | 8.50 | 10.548 | 10.957 | 0.963 | -1 -1 -1 +1 -1 -1 -1 -1
1529155 | 2026-11-12 22:35:51 | 28407.75 | 28407.75 | 28399.25 | 28399.25 | -3 | 28514.76 | 28489.14 | 28486.52 | 28461.41 | 28509.75 | 28390.75 | 17.00 | 11.009 | 10.965 | 1.004 | -1 -1 -1 +1 -1 -1 -1 -1
1529156 | 2026-11-12 22:36:46 | 28399.25 | 28399.25 | 28390.75 | 28390.75 | -43 | 28514.43 | 28487.19 | 28485.57 | 28461.13 | 28509.75 | 28390.75 | 8.50 | 10.830 | 10.962 | 0.988 | -1 -1 -1 +1 -1 -1 -1 -1
1529157 | 2026-11-12 22:38:11 | 28399.25 | 28407.75 | 28399.25 | 28407.75 | 85 | 28513.84 | 28485.61 | 28484.80 | 28460.92 | 28509.75 | 28390.75 | 17.00 | 11.271 | 10.969 | 1.027 | -1 -1 -1 +1 -1 +1 -1 -1
1529158 | 2026-11-12 22:40:04 | 28399.25 | 28399.25 | 28390.75 | 28390.75 | -2 | 28513.11 | 28483.74 | 28483.86 | 28460.64 | 28501.25 | 28390.75 | 17.00 | 11.680 | 10.977 | 1.064 | -1 -1 -1 +1 -1 -1 -1 -1
1529159 | 2026-11-12 22:42:55 | 28399.25 | 28407.75 | 28399.25 | 28407.75 | 56 | 28512.23 | 28482.23 | 28483.10 | 28460.42 | 28492.75 | 28390.75 | 17.00 | 12.060 | 10.984 | 1.098 | -1 +1 -1 +1 -1 +1 -1 -1
1529160 | 2026-11-12 22:46:00 | 28407.75 | 28416.25 | 28407.75 | 28416.25 | 58 | 28511.63 | 28480.92 | 28482.44 | 28460.25 | 28484.25 | 28390.75 | 8.50 | 11.806 | 10.981 | 1.075 | -1 +1 +1 +1 -1 +1 -1 -1
1529161 | 2026-11-12 22:51:02 | 28407.75 | 28407.75 | 28399.25 | 28399.25 | -72 | 28510.53 | 28479.31 | 28481.61 | 28460.00 | 28475.75 | 28390.75 | 17.00 | 12.177 | 10.989 | 1.108 | -1 +1 +1 +1 -1 +1 -1 -1
1529162 | 2026-11-12 22:51:09 | 28399.25 | 28399.25 | 28390.75 | 28390.75 | -42 | 28510.40 | 28477.55 | 28480.71 | 28459.73 | 28467.25 | 28390.75 | 8.50 | 11.914 | 10.986 | 1.085 | -1 +1 -1 +1 -1 +1 -1 -1
1529163 | 2026-11-12 22:51:43 | 28390.75 | 28390.75 | 28382.25 | 28382.25 | -67 | 28510.02 | 28475.67 | 28479.73 | 28459.42 | 28458.75 | 28390.75 | 8.50 | 11.670 | 10.982 | 1.063 | -1 +1 -1 +1 -1 -1 -1 -1
1529164 | 2026-11-12 22:52:05 | 28382.25 | 28382.25 | 28373.75 | 28373.75 | -32 | 28509.61 | 28473.65 | 28478.67 | 28459.08 | 28450.25 | 28382.25 | 8.50 | 11.444 | 10.979 | 1.042 | -1 +1 -1 +1 -1 -1 -1 -1
1529165 | 2026-11-12 22:52:15 | 28373.75 | 28373.75 | 28365.25 | 28365.25 | -16 | 28509.42 | 28471.50 | 28477.54 | 28458.70 | 28450.25 | 28373.75 | 8.50 | 11.233 | 10.976 | 1.023 | -1 -1 -1 +1 -1 -1 -1 -1
1529166 | 2026-11-12 22:55:56 | 28365.25 | 28365.25 | 28356.75 | 28356.75 | -39 | 28507.66 | 28469.23 | 28476.34 | 28458.30 | 28450.25 | 28365.25 | 8.50 | 11.038 | 10.973 | 1.006 | -1 -1 -1 +1 -1 -1 -1 -1
1529167 | 2026-11-12 23:00:06 | 28356.75 | 28356.75 | 28348.25 | 28348.25 | -82 | 28505.74 | 28466.83 | 28475.07 | 28457.86 | 28441.75 | 28356.75 | 8.50 | 10.857 | 10.970 | 0.990 | -1 -1 -1 +1 -1 -1 -1 -1
1529168 | 2026-11-12 23:00:20 | 28348.25 | 28348.25 | 28339.75 | 28339.75 | -61 | 28505.40 | 28464.32 | 28473.72 | 28457.38 | 28433.25 | 28348.25 | 8.50 | 10.689 | 10.967 | 0.975 | -1 -1 -1 +1 -1 -1 -1 -1
1529169 | 2026-11-12 23:00:51 | 28339.75 | 28339.75 | 28331.25 | 28331.25 | -57 | 28504.87 | 28461.68 | 28472.30 | 28456.88 | 28424.75 | 28339.75 | 8.50 | 10.532 | 10.964 | 0.961 | -1 -1 -1 +1 -1 -1 -1 -1
1529170 | 2026-11-12 23:01:59 | 28331.25 | 28331.25 | 28322.75 | 28322.75 | 7 | 28504.05 | 28458.93 | 28470.81 | 28456.35 | 28416.25 | 28331.25 | 8.50 | 10.387 | 10.961 | 0.948 | -1 -1 -1 +1 -1 -1 -1 -1
1529171 | 2026-11-12 23:03:21 | 28331.25 | 28339.75 | 28331.25 | 28339.75 | 17 | 28502.50 | 28456.57 | 28469.51 | 28455.88 | 28416.25 | 28322.75 | 17.00 | 10.859 | 10.968 | 0.990 | -1 -1 -1 +1 -1 -1 -1 -1
1529172 | 2026-11-12 23:03:37 | 28339.75 | 28348.25 | 28339.75 | 28348.25 | 3 | 28502.19 | 28454.43 | 28468.30 | 28455.45 | 28416.25 | 28322.75 | 8.50 | 10.691 | 10.965 | 0.975 | -1 -1 -1 +1 -1 -1 -1 -1
1529173 | 2026-11-12 23:04:09 | 28348.25 | 28356.75 | 28348.25 | 28356.75 | 70 | 28501.71 | 28452.49 | 28467.19 | 28455.06 | 28416.25 | 28322.75 | 8.50 | 10.534 | 10.962 | 0.961 | -1 +1 +1 +1 +1 +1 -1 -1
1529174 | 2026-11-12 23:04:30 | 28356.75 | 28365.25 | 28356.75 | 28365.25 | 59 | 28501.36 | 28450.76 | 28466.18 | 28454.70 | 28416.25 | 28322.75 | 8.50 | 10.389 | 10.959 | 0.948 | +1 +1 +1 +1 +1 +1 -1 -1
1529175 | 2026-11-12 23:06:34 | 28356.75 | 28356.75 | 28348.25 | 28348.25 | -72 | 28499.92 | 28448.73 | 28465.01 | 28454.27 | 28416.25 | 28322.75 | 17.00 | 10.861 | 10.967 | 0.990 | +1 +1 +1 +1 +1 +1 -1 -1
1529176 | 2026-11-12 23:07:51 | 28348.25 | 28348.25 | 28339.75 | 28339.75 | -66 | 28499.16 | 28446.58 | 28463.76 | 28453.82 | 28416.25 | 28322.75 | 8.50 | 10.693 | 10.964 | 0.975 | +1 +1 +1 +1 +1 +1 -1 -1
1529177 | 2026-11-12 23:08:35 | 28339.75 | 28339.75 | 28331.25 | 28331.25 | -21 | 28498.82 | 28444.29 | 28462.44 | 28453.33 | 28416.25 | 28322.75 | 8.50 | 10.536 | 10.960 | 0.961 | +1 +1 +1 +1 -1 +1 -1 -1
1529178 | 2026-11-12 23:13:19 | 28339.75 | 28348.25 | 28339.75 | 28348.25 | 80 | 28497.42 | 28442.39 | 28461.30 | 28452.91 | 28416.25 | 28322.75 | 17.00 | 10.998 | 10.968 | 1.003 | +1 +1 +1 +1 -1 +1 -1 -1
1529179 | 2026-11-12 23:15:40 | 28348.25 | 28356.75 | 28348.25 | 28356.75 | 25 | 28496.74 | 28440.70 | 28460.26 | 28452.52 | 28416.25 | 28322.75 | 8.50 | 10.819 | 10.965 | 0.987 | +1 +1 +1 +1 -1 +1 -1 -1
1529180 | 2026-11-12 23:15:51 | 28356.75 | 28365.25 | 28356.75 | 28365.25 | 59 | 28496.54 | 28439.20 | 28459.32 | 28452.18 | 28416.25 | 28322.75 | 8.50 | 10.654 | 10.962 | 0.972 | +1 +1 +1 +1 +1 +1 -1 +1
1529181 | 2026-11-12 23:16:23 | 28356.75 | 28356.75 | 28348.25 | 28348.25 | 1 | 28496.28 | 28437.40 | 28458.21 | 28451.76 | 28407.75 | 28322.75 | 17.00 | 11.107 | 10.969 | 1.013 | +1 +1 +1 +1 +1 +1 -1 -1
1529182 | 2026-11-12 23:18:22 | 28348.25 | 28348.25 | 28339.75 | 28339.75 | -64 | 28495.58 | 28435.47 | 28457.03 | 28451.31 | 28399.25 | 28322.75 | 8.50 | 10.921 | 10.966 | 0.996 | +1 +1 +1 +1 +1 -1 -1 -1
1529183 | 2026-11-12 23:19:31 | 28348.25 | 28356.75 | 28348.25 | 28356.75 | 32 | 28495.15 | 28433.91 | 28456.04 | 28450.94 | 28390.75 | 28322.75 | 17.00 | 11.355 | 10.974 | 1.035 | +1 +1 +1 +1 +1 +1 -1 -1
1529184 | 2026-11-12 23:19:48 | 28356.75 | 28365.25 | 28356.75 | 28365.25 | 16 | 28495.06 | 28432.55 | 28455.13 | 28450.59 | 28382.25 | 28322.75 | 8.50 | 11.151 | 10.971 | 1.016 | +1 +1 +1 +1 +1 +1 -1 +1
1529185 | 2026-11-12 23:21:21 | 28365.25 | 28373.75 | 28365.25 | 28373.75 | 24 | 28494.53 | 28431.38 | 28454.32 | 28450.29 | 28373.75 | 28322.75 | 8.50 | 10.962 | 10.968 | 0.999 | +1 +1 +1 +1 +1 +1 +1 +1
1529186 | 2026-11-12 23:23:24 | 28365.25 | 28365.25 | 28356.75 | 28356.75 | -6 | 28493.68 | 28429.91 | 28453.35 | 28449.91 | 28373.75 | 28322.75 | 17.00 | 11.393 | 10.975 | 1.038 | +1 +1 +1 -1 +1 +1 -1 -1
1529187 | 2026-11-12 23:28:33 | 28365.25 | 28373.75 | 28365.25 | 28373.75 | -25 | 28492.51 | 28428.79 | 28452.56 | 28449.61 | 28373.75 | 28322.75 | 17.00 | 11.793 | 10.983 | 1.074 | +1 +1 +1 +1 +1 +1 +1 +1
1529188 | 2026-11-12 23:32:42 | 28373.75 | 28382.25 | 28373.75 | 28382.25 | 25 | 28491.56 | 28427.87 | 28451.86 | 28449.34 | 28373.75 | 28322.75 | 8.50 | 11.558 | 10.980 | 1.053 | +1 +1 +1 +1 +1 +1 +1 +1
1529189 | 2026-11-12 23:40:05 | 28373.75 | 28373.75 | 28365.25 | 28365.25 | -21 | 28490.14 | 28426.63 | 28451.00 | 28449.00 | 28382.25 | 28322.75 | 17.00 | 11.947 | 10.987 | 1.087 | +1 +1 +1 +1 +1 +1 -1 +1
1529190 | 2026-11-12 23:41:18 | 28365.25 | 28365.25 | 28356.75 | 28356.75 | -59 | 28489.66 | 28425.25 | 28450.06 | 28448.64 | 28382.25 | 28322.75 | 8.50 | 11.701 | 10.984 | 1.065 | +1 +1 +1 +1 +1 +1 -1 -1
1529191 | 2026-11-12 23:46:23 | 28365.25 | 28373.75 | 28365.25 | 28373.75 | 57 | 28488.53 | 28424.23 | 28449.30 | 28448.34 | 28382.25 | 28331.25 | 17.00 | 12.079 | 10.992 | 1.099 | +1 +1 +1 +1 +1 +1 +1 +1
1529192 | 2026-11-12 23:50:28 | 28373.75 | 28382.25 | 28373.75 | 28382.25 | 38 | 28487.91 | 28423.40 | 28448.63 | 28448.07 | 28382.25 | 28331.25 | 8.50 | 11.824 | 10.988 | 1.076 | +1 +1 +1 +1 +1 +1 +1 +1
1529193 | 2026-11-12 23:51:14 | 28382.25 | 28390.75 | 28382.25 | 28390.75 | 67 | 28487.69 | 28422.75 | 28448.06 | 28447.84 | 28382.25 | 28331.25 | 8.50 | 11.586 | 10.985 | 1.055 | +1 +1 +1 +1 +1 +1 +1 +1
1529194 | 2026-11-12 23:52:33 | 28390.75 | 28399.25 | 28390.75 | 28399.25 | 10 | 28487.26 | 28422.29 | 28447.57 | 28447.65 | 28390.75 | 28331.25 | 8.50 | 11.366 | 10.982 | 1.035 | +1 +1 +1 +1 +1 +1 +1 +1
1529195 | 2026-11-12 23:55:13 | 28390.75 | 28390.75 | 28382.25 | 28382.25 | -3 | 28486.84 | 28421.49 | 28446.92 | 28447.39 | 28399.25 | 28331.25 | 17.00 | 11.768 | 10.990 | 1.071 | +1 +1 +1 +1 +1 +1 +1 +1
1529196 | 2026-11-12 23:57:14 | 28382.25 | 28382.25 | 28373.75 | 28373.75 | 20 | 28486.48 | 28420.55 | 28446.20 | 28447.10 | 28399.25 | 28331.25 | 8.50 | 11.535 | 10.987 | 1.050 | +1 +1 +1 +1 +1 +1 +1 +1
1529197 | 2026-11-12 23:57:50 | 28373.75 | 28373.75 | 28365.25 | 28365.25 | -15 | 28486.28 | 28419.45 | 28445.39 | 28446.77 | 28399.25 | 28331.25 | 8.50 | 11.318 | 10.984 | 1.030 | +1 +1 -1 +1 -1 -1 -1 -1
1529198 | 2026-11-12 23:58:28 | 28365.25 | 28365.25 | 28356.75 | 28356.75 | 4 | 28485.98 | 28418.21 | 28444.51 | 28446.41 | 28399.25 | 28339.75 | 8.50 | 11.117 | 10.980 | 1.012 | -1 +1 -1 +1 -1 -1 -1 -1
1529199 | 2026-11-13 00:09:59 | 28365.25 | 28373.75 | 28365.25 | 28373.75 | -21 | 28483.55 | 28417.33 | 28443.80 | 28446.12 | 28399.25 | 28339.75 | 17.00 | 11.537 | 10.988 | 1.050 | -1 +1 -1 +1 -1 -1 +1 +1
1529200 | 2026-11-13 00:11:32 | 28373.75 | 28382.25 | 28373.75 | 28382.25 | 13 | 28483.25 | 28416.64 | 28443.19 | 28445.86 | 28399.25 | 28339.75 | 8.50 | 11.320 | 10.985 | 1.031 | -1 +1 -1 +1 -1 -1 +1 +1
1529201 | 2026-11-13 00:13:45 | 28373.75 | 28373.75 | 28365.25 | 28365.25 | -20 | 28483.01 | 28415.62 | 28442.42 | 28445.54 | 28399.25 | 28339.75 | 17.00 | 11.726 | 10.992 | 1.067 | -1 +1 -1 +1 -1 -1 -1 -1
1529202 | 2026-11-13 00:18:25 | 28365.25 | 28365.25 | 28356.75 | 28356.75 | -16 | 28482.46 | 28414.45 | 28441.56 | 28445.19 | 28399.25 | 28339.75 | 8.50 | 11.495 | 10.989 | 1.046 | -1 -1 -1 +1 -1 -1 -1 -1
1529203 | 2026-11-13 00:18:51 | 28356.75 | 28356.75 | 28348.25 | 28348.25 | -62 | 28482.25 | 28413.14 | 28440.63 | 28444.80 | 28399.25 | 28348.25 | 8.50 | 11.281 | 10.986 | 1.027 | -1 -1 -1 +1 -1 -1 -1 -1
1529204 | 2026-11-13 00:22:28 | 28348.25 | 28348.25 | 28339.75 | 28339.75 | -183 | 28480.69 | 28411.69 | 28439.63 | 28444.38 | 28399.25 | 28348.25 | 8.50 | 11.083 | 10.983 | 1.009 | -1 -1 -1 +1 -1 -1 -1 -1
1529205 | 2026-11-13 00:30:16 | 28339.75 | 28339.75 | 28331.25 | 28331.25 | -206 | 28478.22 | 28410.10 | 28438.55 | 28443.93 | 28399.25 | 28339.75 | 8.50 | 10.898 | 10.980 | 0.993 | -1 -1 -1 +1 -1 -1 -1 -1
1529206 | 2026-11-13 00:30:24 | 28331.25 | 28331.25 | 28322.75 | 28322.75 | -81 | 28477.78 | 28408.37 | 28437.40 | 28443.45 | 28399.25 | 28331.25 | 8.50 | 10.727 | 10.977 | 0.977 | -1 -1 -1 +1 -1 -1 -1 -1
1529207 | 2026-11-13 00:34:00 | 28322.75 | 28322.75 | 28314.25 | 28314.25 | -133 | 28476.08 | 28406.50 | 28436.17 | 28442.93 | 28399.25 | 28322.75 | 8.50 | 10.568 | 10.974 | 0.963 | -1 -1 -1 +1 -1 -1 -1 -1
```

## EX-LINEUP2 CODE-LEVEL DEFINITIONS (format of KO_PACK_1..11; code/ex_lineup2/ko_pack5.py regenerates the appendix; every own recompute is asserted equal to the module output)
### EX-LINEUP2 appendix generated by code/ex_lineup2/ko_pack5.py (same pattern as code/ex_rdo2/ko_pack4.py and code/hf/ko_pack2.py, corrected-scale rows via redo_patch) (pack 206, row renko_10, 1530782 bars, row first bar 2023-04-02 18:00:00 ET, last bar 2026-11-13 16:59:53 ET; base LAD_levels_gaps_break_native_1274_both_WITH; filter set vwap+ema200+lb20+dlt+B_supertrend; mask 12309)
- last PASS signal bar of this run = 1529207 (2026-11-13 00:34:00 ET); base signals in eligible Asia bars 6631, pass 1606 (same counts as the pack above if equal to the Counts line)
#### Item A: trig_levels_gaps, variant break_native, {n 2, k 0.5} as coded
- th_grid/trig_levels_gaps.py is a shim to th_grid/triggers_d/lv_gaps.py (module docstring: "W-GRIDD family D level trigger: gaps. Unfilled RTH gap (prior close), naked prior POCs and prior-VWAP closes, prior settlement/close, half-back of prior day and overnight range."); the logic is lv_base.make + fd_common.level_events. Code (verbatim):
```
# th_grid/trig_levels_gaps.py shim, triggers_d/lv_gaps.py, lv_base header + make (verbatim)
# shim (W-GRIDD): real module code/th_grid/triggers_d/lv_gaps.py
import sys, os
_d=os.path.join(os.path.dirname(os.path.abspath(__file__)),'triggers_d'); sys.path.insert(0,_d)
from lv_gaps import FAMILY, NAME, OWNER, DATA_NEED, DEFAULTS, GRID, GRID_AXES, signal_fn, state_fn
# ---- triggers_d/lv_gaps.py
"""W-GRIDD family D level trigger: gaps. Unfilled RTH gap (prior close), naked prior POCs and prior-VWAP closes, prior settlement/close, half-back of prior day and overnight range."""
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import lv_base as LB
FAMILY='levels'; NAME='gaps'; OWNER='W-GRIDD'; DATA_NEED='none (own bars + prior-day profile from the tape/volume at price)'
DEFAULTS=dict(variant='reject',tol=0.5,conf='close')
GRID=LB.make_grid(); GRID_AXES=LB.GRID_AXES
LINES=['GAPFILL','NAKED_POC1','NAKED_POC2','NAKED_VW1','NAKED_VW2','PD_C__C','HB_PD','HB_PDF','HB_ON']
signal_fn,state_fn=LB.make(LINES)
# ---- triggers_d/lv_base.py (header)
"""lv_base.py (W-GRIDD) - factory for LEVEL triggers (family D). One module = one level SET; every line of the set is tested with the same four event logics.
Variants (plain = widths in fixed points with u0=5 pts; _native = widths in units of the bar's own trailing median range):
  break        n closes beyond the level by k*u (n = 1,2,3 hold bars, k = 0,0.25,0.5), edge = first bar of the hold completing
  reject       bar pierces / touches the level (within tol*u) from the side price came from and closes back on that side (conf = close | body colour)
  retest       break (close beyond by k*u) within the last M bars, then bar tests the level (within tol*u) and closes beyond it with the break's colour
  false_break  closed beyond the level by k*u within the last M bars and now closed back through it -> trade the failure (fade of the break)
Sides: long and short from the same logic (break up = long, reject at resistance = short, ...). Entry = close of the signal bar; the harness fills on the tape."""
import sys, os, numpy as np
HERE=os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0,HERE); sys.path.insert(0,os.path.dirname(os.path.dirname(HERE)))
import fd_common as FC
from th_swap import iface
U0=5.0
def make(line_names, extra=None, leg_lines=None):
    """line_names: list of line store names (raw-price minute arrays, see fd_levels / fd_zones / fd_profile) or callables f(b)->list of arrays."""
    def levels(b):
        out=[]
        for nm in line_names:
            if callable(nm): out+=nm(b)
            elif FC.have(nm): out.append(FC.line_at(b,nm))
        return out
    def _ev(bars,params):
        b=iface.as_arrays(bars)
        var=params['variant']; nat=var.endswith('_native'); base=var.replace('_native','')
        u=FC.unit(b) if nat else np.full(len(b['c']),U0)
        n=len(b['c']); LG=np.zeros(n,bool); SH=np.zeros(n,bool); FIRED=np.full(n,np.nan)
        for L in levels(b):
            lg,sh=FC.level_events(b,L,u,base,params); m=(lg|sh)&np.isnan(FIRED); FIRED[m]=L[m]; LG|=lg; SH|=sh
        b['_fired']=FIRED
        if leg_lines:
            A=FC.line_at(b,leg_lines[0]); Bv=FC.line_at(b,leg_lines[1]); b['_leg']=np.abs(A-Bv)/leg_lines[2]
        return b,LG,SH
    def signal_fn(bars,params):
        b,LG,SH=_ev(bars,params); return FC.events_to_frame(b,LG,SH,fired=b.get('_fired'),leg=b.get('_leg'))
    def state_fn(bars,params):
        b,LG,SH=_ev(bars,params); s=np.zeros(len(LG),np.int8); ev=np.where(LG&~SH,1,np.where(SH&~LG,-1,0)); 
        import pandas as pd
        x=pd.Series(np.where(ev!=0,ev,np.nan)).ffill().fillna(0).values; return x.astype(np.int8)
    return signal_fn,state_fn
```
```
# triggers_d/fd_common.py have, decision_s, line_index, line_at, unit, edge, shift, level_events (verbatim)
def have(name): return os.path.exists(FD+'lines/%s.npy'%name)
def decision_s(b):
    """T0 per bar in whole seconds (int64); -1 for bar 0 without t_open."""
    tc=np.asarray(b['t_close'],dtype=np.int64)//10**9
    pc=np.r_[-1,tc[:-1]]
    if 't_open' in b and b['t_open'] is not None:
        to=np.asarray(b['t_open'],dtype=np.int64)//10**9; t0=np.maximum(pc,to)
        t0=np.minimum(t0,tc)       # never later than the bar's own close
    else: t0=pc
    return t0
def line_index(b,maxstale=120):
    """minute-grid index i of the last minute START <= decision time T0 (the line entry at i uses minutes < i only), ok mask."""
    t0=decision_s(b); ts=nq_ts()
    i=np.searchsorted(ts,t0,'right')-1; ok=(i>=0)&(t0>=0)
    i=np.clip(i,0,len(ts)-1); ok&=(t0-ts[i])<=maxstale; return i,ok
def line_at(b,name,maxstale=120):
    """raw-price line value at each bar's decision time (NaN when unavailable)."""
    i,ok=line_index(b,maxstale); a=line(name)
    return np.where(ok,np.asarray(a)[i],np.nan).astype(np.float64)
def unit(b,n=100):
    """bar-native measuring stick: trailing (past-only) median bar range in points, floor 0.5 pt"""
    k=('U',n,len(b['h']),int(b['t_close'][0]),int(b['t_close'][-1]),float(np.sum(b['h'][:64]-b['l'][:64])))
    def f():
        import pandas as pd
        r=pd.Series(b['h']-b['l']); u=r.rolling(n,min_periods=20).median().shift(1).values
        return np.where(np.isfinite(u),np.maximum(u,0.5),np.nan)
    return _load(k,f)
def edge(m):
    m=np.asarray(m,bool).copy(); e=m.copy(); e[1:]&=~m[:-1]; e[0]=False; return e
def shift(x,k,fill=np.nan):
    """x[j-k] aligned to j"""
    y=np.full(len(x),fill,dtype=x.dtype if x.dtype!=bool else bool)
    if k==0: return x.copy()
    y[k:]=x[:-k]; return y
def level_events(b,L,u,variant,p):
    """L = float array (level at each bar's decision time, NaN none). Returns (long_mask,short_mask) of EVENT bars (edge)."""
    o,h,l,c=b['o'],b['h'],b['l'],b['c']; ok=np.isfinite(L)&np.isfinite(u); Ls=np.where(ok,L,0.0)
    pc=shift(c,1,np.nan)
    if variant=='break':
        k=p.get('k',0.0)*u; N=int(p.get('n',1))
        up=(c>Ls+k)&ok; dn=(c<Ls-k)&ok
        lu=up.copy(); ld=dn.copy()
        for m in range(1,N):
            lu&=shift(c,m,np.nan)>Ls+k; ld&=shift(c,m,np.nan)<Ls-k
        fu=shift(c,N,np.nan)<=Ls+k; fd=shift(c,N,np.nan)>=Ls-k   # fresh: the bar before the hold sequence was not beyond
        return edge(lu&fu&np.isfinite(shift(c,N,np.nan))),edge(ld&fd&np.isfinite(shift(c,N,np.nan)))
    tol=p.get('tol',0.0)*u
    if variant=='reject':
        body=p.get('conf','close')=='body'
        sh=(pc<Ls)&(h>=Ls-tol)&(c<Ls)&ok; lg=(pc>Ls)&(l<=Ls+tol)&(c>Ls)&ok
        if body: sh&=c<o; lg&=c>o
        return edge(lg),edge(sh)
    M=int(p.get('M',3)); k=p.get('k',0.0)*u
    up=(c>Ls+k)&ok; dn=(c<Ls-k)&ok
    if variant=='retest':
        ru=roll_any(edge(up),M); rd=roll_any(edge(dn),M)
        lg=ru&(l<=Ls+tol)&(c>Ls)&(c>=o)&ok; sh=rd&(h>=Ls-tol)&(c<Ls)&(c<=o)&ok
        return edge(lg),edge(sh)
    if variant=='false_break':
        ru=roll_any(up,M); rd=roll_any(dn,M)
        sh=ru&(c<Ls)&ok; lg=rd&(c>Ls)&ok          # failed upside break -> short ; failed downside break -> long
        return edge(lg),edge(sh)
    raise ValueError(variant)
```
```
# triggers_d/fd_levels2.py: the lines of the gaps set (verbatim): raw readers, HB_PD / HB_PDF / HB_ON, GAPFILL, naked POC / VWAP closes
"""fd_levels2.py (W-GRIDD) - levels-gaps order 23:05Z: FIBONACCI, SWING S/R, PIVOT POINTS, GAPS / NAKED levels, FVG / ORDER BLOCKS, TRENDLINES / CHANNELS / MEASURED MOVES on the NQ 1-min grid, RAW prices, known at the START of minute i.
All swings are FRACTAL PIVOTS on aggregated bars (5m, 15m, 60m = the 3 swing sizes, strength k=2 bars each side): a pivot at bar j counts only from the END of bar j+k (confirmation rule). Zigzag legs: confirmed pivots alternated high/low, a same-type later pivot replaces the earlier only if more extreme (decided at confirmation time).
Reused from the box: swing/pivot confirmation convention of th_zn_trig/t_levels.py (SW lines), D7 own OTE/PoiSet zone lines (fd_zones.py), W-GRIDB trig_structure_fvg.py is a TRIGGER on FVG events (this file stores FVGs as LEVELS to return to). No stage-1 store columns used.
Lines (prefix FIB<s>_ for s in 5,15,60): R236 R382 R500 R618 R650 R786 E1272 E1618 E2000 + FIBDIR (+1 up leg / -1); FIBR_<PD|ON|OR|IB|DEV>_{DN<r>,UP<r>,XU<e>,XD<e>}; SW<s>_{H,L,HB,LB,EQH,EQL,EQH3,EQL3}; CLH, CLL (60m multi-day clusters);
PIV_{D,W}_{P,R1..3,S1..3}, CAM_{D,W}_{H1..4,L1..4}, WOO_D_*, FPV_D_*, CPR_{TC,BC,W}; HB_{PD,ON,PDF}; GAPFILL; NAKED_POC1/2, NAKED_VW1/2; FVG<s>_{BULHI,BULLO,BEARHI,BEARLO}; OB<s>_{BULHI,BULLO,BEARHI,BEARLO}; TL<s>_{L,H}; LRC<s>_{M,U,D}; MM<s>."""
import numpy as np, numba as nb, pandas as pd, os, json
FD='/mnt/l2/l2vast/_bars/feat_d/'; OUT=os.environ.get('FD_LINES_OUT',FD+'lines/'); SRCL=os.environ.get('FD_LINES_SRC',OUT); os.makedirs(OUT,exist_ok=True)
def _asave(path,a):
    tmp=path+'.tmp.npy'; np.save(tmp,a); os.replace(tmp,path)
B=np.load(os.environ.get('FD_NQ1M',FD+'nq1m.npz')); ts=B['ts'].astype(np.int64); off=B['off'].astype(np.float64); n=len(ts)
o,h,l,c=[B[k].astype(np.float64)+off for k in 'ohlc']; et=B['et'].astype(np.int64); ld=B['ld']; tord=(et-1080)%1440
LN={}                                   # name -> adj-domain array
def put(name,arr): LN[name]=np.asarray(arr,np.float64)
def rawline(name): return np.load(SRCL+name+'.npy').astype(np.float64)+off      # stored raw -> adj
def to_min(avail,vals,age=None):
...
dHr,dLr,dCr=rawline('PD_RTH__H'),rawline('PD_RTH__L'),rawline('PD_C__C'); opn=rawline('OPEN_DAY__P')
...
put('HB_PD',(dHr+dLr)/2); put('HB_PDF',(rawline('PD_FULL__H')+rawline('PD_FULL__L'))/2); put('HB_ON',(rawline('ON__H')+rawline('ON__L'))/2)
# --- unfilled RTH gap (open 09:30 vs prior close): line = prior close while the gap is not yet filled by minutes after 09:30
opn_rth=rawline('T_P0930__P'); gap=opn_rth-dCr; hasgap=np.isfinite(gap)&(np.abs(gap)>=5)
dayid=pd.factorize(ld)[0]; rthm=(tord>=931)&(tord<1320)
fill=np.where(gap>0,(l<=dCr),(h>=dCr))&rthm&hasgap
cf=pd.Series(fill.astype(int)).groupby(dayid).cumsum().values; cf=np.r_[0,cf[:-1]]; first=np.r_[True,np.diff(dayid)!=0]; cf[first]=0
put('GAPFILL',np.where(hasgap&rthm&(cf==0),dCr,np.nan))
# --- naked prior POC and prior RTH VWAP close (untouched since formation), two most recent
@nb.njit(cache=True)
def naked(h,l,start_flag,val,k):
    n=len(h); o1=np.full(n,np.nan); o2=np.full(n,np.nan); act=np.zeros(64); form=np.zeros(64,np.int64); na=0; order=0; ordv=np.zeros(64,np.int64)
    for i in range(n):
        if start_flag[i] and np.isfinite(val[i]):
            if na<64: act[na]=val[i]; ordv[na]=order; order+=1; na+=1
        # two most recent
        b1=-1; b2=-1
        for q in range(na):
            if b1<0 or ordv[q]>ordv[b1]: b2=b1; b1=q
            elif b2<0 or ordv[q]>ordv[b2]: b2=q
        if b1>=0: o1[i]=act[b1]
        if b2>=0: o2[i]=act[b2]
        w=0
        for q in range(na):
            if not (l[i]<=act[q]<=h[i]): act[w]=act[q]; ordv[w]=ordv[q]; w+=1
        na=w
    return o1,o2
st=np.r_[True,np.diff(dayid)!=0]
p1,p2=naked(h,l,st,rawline('PRF1__POC'),2); put('NAKED_POC1',p1); put('NAKED_POC2',p2)
v1,v2=naked(h,l,st,rawline('YVWAP__V'),2); put('NAKED_VW1',v1); put('NAKED_VW2',v2)
puts: put('NAKED_VW1',v1); put('NAKED_VW2',v2) (the same line as above carries them)
```
```
# triggers_d/fd_levels.py: setup and the base lines the gaps set reads (ON, PD_RTH, PD_FULL, PD_C, YVWAP, T_P0930) (verbatim)
D='/mnt/l2/l2vast/_bars/feat_d/'; SRC=os.environ.get('FD_NQ1M',D+'nq1m.npz'); OUT=os.environ.get('FD_LINES_OUT',D+'lines/'); os.makedirs(OUT,exist_ok=True)
B=np.load(SRC); ts=B['ts']; off=B['off'].astype(np.float64)
o,h,l,c=[B[k].astype(np.float64)+off for k in 'ohlc']; v=B['v'].astype(np.float64); et=B['et'].astype(np.int64); ld=B['ld']; n=len(ts)
tord=(et-1080)%1440
dayid=pd.factorize(ld)[0]; ndays=dayid.max()+1
typ=(h+l+c)/3.0
def put(fam,name,arr): LINES.setdefault(fam,{})[name]=np.asarray(arr,np.float64)
def day_hl(mask):
def after(arr_day,tmin):
def prev_day(arr_day): a=np.r_[np.nan,arr_day[:-1]]; return a[dayid]
SESS={'asia':(0,480),'london':(480,870),'pre':(870,930),'nyam':(930,1080),'nypm':(1080,1260)}
rth=(tord>=930)&(tord<1320)
hh,ll=day_hl(tord<930); put('ON','H',after(hh,930)); put('ON','L',after(ll,930))
hh,ll=day_hl(rth); put('PD_RTH','H',prev_day(hh)); put('PD_RTH','L',prev_day(ll)); hrth,lrth=hh,ll
hf,lf=day_hl(tord>=0); put('PD_FULL','H',prev_day(hf)); put('PD_FULL','L',prev_day(lf))
cc=S(np.where(tord==1319,c,np.nan)).groupby(dayid).max().reindex(range(ndays)).values; put('PD_C','C',prev_day(cc))
vv=S(np.where(rth,typ*v,0.0)).groupby(dayid).sum().values; vs=S(np.where(rth,v,0.0)).groupby(dayid).sum().values; put('YVWAP','V',prev_day(vv/np.maximum(vs,1e-9)))
for nm,tt in (('P0930',930),('P1000',960),('P1130',1050),('P1500',1260)):
    pr=S(np.where(tord==tt,o,np.nan)).groupby(dayid).max().reindex(range(ndays)).values; put('T_'+nm,'P',after(pr,tt+1))
    pr=S(np.where(tord==tt,o,np.nan)).groupby(dayid).max().reindex(range(ndays)).values; put(nm,'P',after(pr,tt+1))
```
```
# triggers_d/fd_profile.py: prior-RTH profile POC (docstring, va() and the POC line of levels(); histogram = volume per tick of the prior RTH prints) (verbatim)
"""fd_profile.py (W-GRIDD) - prior-RTH-day volume profile levels from the W-BAR trades table (every print, 09:30-16:00 ET), on the minute grid, RAW domain.
Lines for minute i are the profile of the PREVIOUS completed label day (RTH of day d is used from the first minute of label day d+1 = 18:00 ET), so nothing intraday leaks:
  PRF1__POC/VAH/VAL (70% value area, standard two-row expansion), PRF1__HVN1/HVN2 (next two smoothed-peak rows by volume), PRF1__LVN1/LVN2 (two deepest troughs inside VAL..VAH),
  PRF1__SPH/SPL (top/bottom edge of the longest single-print run >= 4 ticks, 30-min TPO brackets), PRF5__POC/VAH/VAL (5-day composite RTH).
Prices converted to back-adjusted ticks at build, back to RAW at the minute (raw = adj - off)."""
...
def va(hist,lo):
    tot=hist.sum(); poc=int(np.argmax(hist)); a=b=poc; acc=hist[poc]
    while acc<0.7*tot and (a>0 or b<len(hist)-1):
        up=hist[b+1:b+3].sum() if b<len(hist)-1 else -1; dn=hist[max(a-2,0):a].sum() if a>0 else -1
        if up>=dn: 
            nb=min(b+2,len(hist)-1); acc+=hist[b+1:nb+1].sum(); b=nb
        else:
            na=max(a-2,0); acc+=hist[na:a].sum(); a=na
    return poc,a,b
def levels(hist,lo):
    poc,a,b=va(hist,lo); L={'POC':lo+poc,'VAH':lo+b,'VAL':lo+a}
```
- Generator assert passed: own per-line event loop (fd_common.level_events on each line, first line in LINES order recorded, long/short collision dropped) equals the module's `signal_fn` (43287 events over the whole row).
- Lines (9 names in LINES; present in the 1-minute line store: GAPFILL, NAKED_POC1, NAKED_POC2, NAKED_VW1, NAKED_VW2, PD_C__C, HB_PD, HB_PDF, HB_ON). Fraction of the Asia-eligible bars of this row on which each line has a value at the bar's T0: GAPFILL 0.000; NAKED_POC1 0.997; NAKED_POC2 0.985; NAKED_VW1 0.998; NAKED_VW2 0.996; PD_C__C 0.963; HB_PD 0.995; HB_PDF 0.999; HB_ON 0.005. Base signals in Asia-eligible bars by the line that fired first: GAPFILL 0; NAKED_POC1 274; NAKED_POC2 28; NAKED_VW1 222; NAKED_VW2 32; PD_C__C 3261; HB_PD 1632; HB_PDF 1173; HB_ON 9 (GAPFILL needs the RTH minutes of a day with a gap >= 5 pt and is NaN outside 09:31-16:00 ET; HB_ON is complete only from 09:30 ET). Times of the signals of the rarely firing lines: HB_ON: 2023-07-03 18:00:00, 2023-11-08 18:00:02, 2024-03-11 18:00:00, 2024-03-25 18:00:01, 2024-04-08 18:00:08.
- Line meanings (all RAW price, value at minute i known from minutes < i): PD_C__C = prior day's RTH close (the 15:59 ET minute close, 'tord == 1319'); HB_PD = midpoint of the prior RTH day's high and low; HB_PDF = midpoint of the prior FULL trading day's (18:00-17:00 ET) high and low; HB_ON = midpoint of today's overnight (18:00-09:30 ET) high and low so far (completed only after 09:30: `after(hh, 930)`, so it is NaN in Asia); NAKED_POC1/2 = the two most recent prior-RTH-day profile POC prices not yet touched by any minute range since they formed; NAKED_VW1/2 = the same for the prior RTH VWAP close (YVWAP). GAPFILL = prior close while an RTH opening gap of >= 5 pt is unfilled (RTH only). Which of them are alive in Asia is the 'fraction' list above.
- T0 (line read time), fd_common.decision_s: the row has no t_open, so T0_j = t_close[j-1] (previous bar's known_ts; -1 for bar 0, no line). Line value for bar j = line store at the last minute start <= T0_j (stale limit 120 s else NaN). Bricks that complete on the same print share known_ts, so they read the same line value.
- u (unit): variant ends with `_native`, so u = fd_common.unit(b) = median of (h - l) over the PREVIOUS 100 bars of the row (rolling(100, min_periods=20).median().shift(1)), floored at 0.5 pt, NaN for the first ~20 bars; k x u = 0.5 x u; n = 2 hold bars. For renko_10 (no wicks: h - l = brick) u is about one brick, so the break distance is about half a brick (B x 0.25 pt x 0.5; B = 33-34 ticks in Nov 2026, so about 4.2 pt).
- Edge condition ('break', n = 2, k = 0.5): up_j = (c_j > L_j + 0.5 u_j), hold 2: previous close also > L_j + 0.5 u_j (same bar-j level and u), fresh: c_(j-2) <= L_j + 0.5 u_j with c_(j-2) finite; event = edge() (first True of a run; bar 0 never). SHORT mirrored (c < L - 0.5 u twice, c_(j-2) >= L - 0.5 u). Each line is evaluated independently; the first line in LINES order with an event is recorded as fired; a bar is dropped if a long event on one line coincides with a short event on another. After a long on a line the condition must go false before the same line can fire again; different lines arm independently. No part / session reset inside the module (the Asia / part filter is applied afterwards).
#### Item B: trig_trend_supertrend.state_fn (plain, len 10, width 3.0) as coded (filter bit 13)
- Module docstring: "Supertrend flip (close crosses trailing band). variants: plain (Wilder ATR len x mult) / native (price: brick*tempo unit, len=bricks; activity: stdev unit, len=clock minutes). W-GRIDA." Code (verbatim):
```
# trig_trend_supertrend.state_fn, trend_common.vol (plain branch), ind.rma, ind.tr, ind.atr, ind.supertrend
def state_fn(bars, params):
    b = iface.as_arrays(bars); v = params["variant"]
    a = tc.vol(bars, b, "st_native" if v == "native" else "plain", params["len"])
    _, d = ind.supertrend(b["h"], b["l"], b["c"], a, float(params["width"])); return d.astype(np.int8)
def vol(bars, b, variant, L=14):
    """volatility unit array in points (NaN while warming)."""
    h, l, c = b['h'], b['l'], b['c']
    if not eff_native(bars, variant): return ind.atr(h, l, c, max(int(L), 2))
    if fam(bars) == 'price':
        B = ind.ema(ind.tr(h, l, c), 200); d = dts(b); L = max(int(L), 2)
        f = np.sqrt(ind.ema(d, 8 * L) / ind.ema(d, L)); return B * np.clip(f, 0.5, 2.0)
    dc = np.diff(c, prepend=c[0]); dc[0] = 0.0; Lb = leff(bars, b, L, variant)
    s = ind.rolling_std(dc, max(Lb, 3), 0); return np.maximum(s, 1e-9)
@nb.njit(cache=True)
def rma(x, n):
    """Wilder smoothing: seeded with SMA of first n values."""
    o = np.empty(len(x)); o[:] = np.nan; s = 0.0
    for i in range(len(x)):
        if i < n - 1: s += x[i]
        elif i == n - 1: s += x[i]; o[i] = s / n; s = o[i]
        else: s = (s * (n - 1) + x[i]) / n; o[i] = s
    return o
def tr(h, l, c):
    pc = np.r_[c[0], c[:-1]]; return np.maximum(h - l, np.maximum(np.abs(h - pc), np.abs(l - pc)))
def atr(h, l, c, n): return rma(tr(h, l, c), n)
@nb.njit(cache=True)
def supertrend(h, l, c, a, mult):
    """returns (line, dir) dir +1 up-trend (line below price) / -1; a = ATR array. Flip when close crosses the line."""
    n = len(c); line = np.full(n, np.nan); d = np.zeros(n, np.int8); fu = np.nan; fl = np.nan; dr = 1
    for i in range(n):
        if np.isnan(a[i]): continue
        hl2 = (h[i] + l[i]) / 2; bu = hl2 + mult * a[i]; bl = hl2 - mult * a[i]
        if np.isnan(fu):
            fu = bu; fl = bl; dr = 1 if c[i] >= hl2 else -1
        else:
            fu = bu if (bu < fu or c[i - 1] > fu) else fu
            fl = bl if (bl > fl or c[i - 1] < fl) else fl
            if dr == 1 and c[i] < fl: dr = -1
            elif dr == -1 and c[i] > fu: dr = 1
        line[i] = fl if dr == 1 else fu; d[i] = dr
    return line, d
```
- ATR: variant 'plain' -> trend_common.vol -> ind.atr(h,l,c,10) = ind.rma(tr, 10): TR as above (pc_0 = c_0); Wilder smoothing SEEDED WITH THE SMA OF THE FIRST 10 TRs at index 9 (NaN for bars 0-8), then y_i = (y_(i-1)*9 + TR_i)/10. Basis = hl2 = (h+l)/2 of the BAR. Basic bands bu = hl2 + 3.0*ATR, bl = hl2 - 3.0*ATR. First valid bar (index 9): final upper fu = bu, final lower fl = bl, direction = +1 if close >= hl2 else -1. Later bars: fu = bu if (bu < fu_prev or c_(i-1) > fu_prev) else fu_prev; fl = bl if (bl > fl_prev or c_(i-1) < fl_prev) else fl_prev; then flip: trend +1 and c_i < fl -> -1; trend -1 and c_i > fu -> +1 (strict, close vs the UPDATED band of the same bar); line = fl when +1 else fu. State = direction after bar i (the flip bar already carries the new direction). One continuous series over the whole row (no session reset, bricks of every session).
- Warm-up check (supertrend run only on K bars before the 60-bar window): K=100: all 60 states equal full-row = True; K=300: all 60 states equal full-row = True; K=1000: all 60 states equal full-row = True; K=3000: all 60 states equal full-row = True; K=10000: all 60 states equal full-row = True; K=30000: all 60 states equal full-row = True.
#### Item C: renko_10 builder as coded (th_bars/kernels.py k_renko, plain Renko tuple (B, 2B, B, 0) in build_month.py), on the corrected scale
```
# th_bars/kernels.py k_renko and the renko lines of build_month (verbatim)
@njit(cache=True)
def k_renko(ts,px,sz,side,iid,key,B,R,O,wick,cap):
    """generalised Renko from prints. Trend brick: p>=bc+B -> [bc,bc+B]. Reversal: p<=bc-R -> new brick opens at bc-O, closes at bc-R (mirror for down).
    classic O=B,R=2B; median O=B/2,R=1.5B; UniRenko O=0,R=B; flex O=0,R=B/2. wick=1: high/low include raw print extremes since previous brick (BetterRenko style).
    A brick closes ON the breaching print (that print's volume belongs to the first brick it completes)."""
    nn=len(ts); out=np.zeros((cap,NC),np.int64); nb=0; bidx=0
    started=False; bo=0; bc=0; d=0; vol=0;n=0;dlt=0;t0=0; rh=0; rl=0
    for i in range(nn):
        if i>0 and (key[i]!=key[i-1] or iid[i]!=iid[i-1]):
            started=False; bidx=0; vol=0;n=0;dlt=0
        p=px[i]
        if not started:
            started=True; bo=p; bc=p; d=0; vol=0;n=0;dlt=0;t0=ts[i]; rh=p; rl=p
        if n==0: t0=ts[i]; rh=p; rl=p
        if p>rh: rh=p
        if p<rl: rl=p
        vol+=sz[i]; n+=1; dlt+=side[i]*sz[i]
        while True:
            em=False; no=0; nc=0
            if d==0:
                if p>=bo+B[i]: no=bo; nc=bo+B[i]; d=1; em=True
                elif p<=bo-B[i]: no=bo; nc=bo-B[i]; d=-1; em=True
            elif d==1:
                if p>=bc+B[i]: no=bc; nc=bc+B[i]; em=True
                elif p<=bc-R[i]: no=bc-O[i]; nc=bc-R[i]; d=-1; em=True
            else:
                if p<=bc-B[i]: no=bc; nc=bc-B[i]; em=True
                elif p>=bc+R[i]: no=bc+O[i]; nc=bc+R[i]; d=1; em=True
            if not em: break
            hh=no if no>nc else nc; ll=no if no<nc else nc
            if wick==1:
                if rh>hh: hh=rh
                if rl<ll: ll=rl
            _emit(out,nb,key[i],bidx,no,hh,ll,nc,vol,n,dlt,t0,ts[i],ts[i],iid[i],0); nb+=1; bidx+=1
            bo=no; bc=nc; vol=0;n=0;dlt=0;t0=ts[i]; rh=p; rl=p
            if nb>=cap-2: return out[:nb]
    return out[:nb]
def scales():
    d=pd.read_parquet(BARS+'stats_day.parquet').sort_values('td').reset_index(drop=True)
    s=pd.read_parquet(BARS+'stats_sess.parquet')
    out={'td':d.td.values}
    for c in ('vol','n','dol','rng','rv'):
        x=d[c].values.astype(float); r0=np.median(x[:60]); tr=np.full(len(x),r0)
        for i in range(len(x)):
            w=x[max(0,i-20):i]; w=w[w>0]
            if len(w)>=5: tr[i]=np.median(w)
        out['abs_'+c]=tr; out['s_'+c]=tr/r0
    sv={}
    for code in range(6):
        q=s[s.code==code].set_index('td').vol.reindex(d.td.values)
        x=q.values.astype(float); tr=np.full(len(x),np.nan)
        for i in range(len(x)):
            w=x[max(0,i-20):i]; w=w[w>0]
            if len(w)>=5: tr[i]=np.median(w)
        f=pd.Series(tr).bfill().ffill().values; sv[code]=f
    out['sess_vol']=sv
    return out
# build():
for k in ('renko','mrenko','urenko','frenko','wrenko'): GRID[k]=GRID['rng']
    nn=len(ts); cap=nn//4+2000
    S={c:sc['s_'+c][ix] for c in ('vol','n','dol','rng')}
    for nm,fn in (('renko',lambda B:(B+0,2*B,B,0)),('mrenko',lambda B:(B,B+np.maximum(1,B//2),np.maximum(1,B//2),0)),('urenko',lambda B:(B,B,0*B,0)),
                B=np.maximum(2,np.round(p*S['rng'])).astype(np.int64); b,R,O,w=fn(B)
                save(f'{nm}_{p}',k_renko(ts,px,sz,side,iid,key,b,R,O,w,cap*2))
                save(f'{nm}_{p}',k_imb(ts,px,sz,side,iid,key,wm,run,np.maximum(10.0,p*S['n']),cap))
            B=np.maximum(2,np.round(p*S['rng'])).astype(np.int64); save(f'trend_{p}',k_renko(ts,px,sz,side,iid,key,B,2*B,0*B,1,cap*2))
```
- Brick size B = max(2, round(10 x s_rng)) TICKS (numpy round-half-to-even; 1 tick = 0.25 pt), s_rng per trading date (table below). Plain Renko (tuple (B, 2B, B, 0)): trend brick when price >= brick close + B (up) / <= close - B (down): brick from the last close to last close +/- B; REVERSAL needs 2 bricks: p <= bc - 2B after an up brick, the reversal brick opens at bc - B (the previous brick's open) and closes at bc - 2B; no wick (wick = 0: h = max(o, c), l = min(o, c), so h - l = B ticks exactly). Several bricks on one print share known_ts; the first gets the accumulated vol / n / dlt, later ones 0 (a brick with v == 0 has VWAP weight 0). Restart at every session / contract change (the unfinished brick is DROPPED, part is always 0). The first brick of a session starts at its first print (d = 0 state: either +-B from the open). Bars are one continuous series for indicators.
```
td | 20-row trailing median of daily rng (pts, corrected table, larger-UTC-piece rule) | s_rng = median / R0 | renko_10 brick B = max(2, round(10*s_rng)) ticks | 10*s_rng | observed in the corrected row | count
20261111 | 625.375 | 3.265666 | 33 | 32.6567 | observed |c-o| ticks [33] | bricks 875
20261112 | 625.375 | 3.265666 | 33 | 32.6567 | observed |c-o| ticks [33] | bricks 1889
20261113 | 648.000 | 3.383812 | 34 | 33.8381 | observed |c-o| ticks [34] | bricks 1801
```
- reference constant R0 = 191.5 pts = median of the first 60 rows of the table; s(td) = median(x over the PRIOR 20 table rows > 0; needs >= 5 else R0) / R0. Assert passed: every brick of the three dates has |c - o| = B ticks exactly (trend AND reversal bricks, because the reversal brick opens one brick back at bc - O = bc - B and closes at bc - R = bc - 2B, so it is also B ticks long).
#### Filters, seeds and session behaviour as coded (items 8, 9)
```
# hf_core.py ema() and row_features() (verbatim)
def ema(x, n):
    return pd.Series(x).ewm(span=n, adjust=False).mean().to_numpy()
def row_features(ctx):
    b = ctx.b; c = b.c.values; h = b.h.values; l = b.l.values; v = b.v.values.astype(float)
    td = (ctx.sid // 10).astype(np.int64)
    e200 = ema(c, 200)
    # session (trading-day) VWAP of hlc3, volume weighted; bars with v==0 (multi-brick gaps) get weight 0
    tp = (h + l + c) / 3.0
    vw = np.empty(len(c)); cv = 0.0; cpv = 0.0
    for i in range(len(c)):
        if i == 0 or td[i] != td[i - 1]: cv = 0.0; cpv = 0.0
        cv += v[i]; cpv += v[i] * tp[i]
        vw[i] = cpv / cv if cv > 0 else tp[i]
    pc = np.r_[c[0], c[:-1]]; tr = np.maximum(h - l, np.maximum(np.abs(h - pc), np.abs(l - pc)))
    atr = pd.Series(tr).ewm(alpha=1 / 14, adjust=False).mean().to_numpy()
    atr_s = pd.Series(tr).ewm(alpha=1 / 800, adjust=False).mean().to_numpy()
    return dict(td=td, e200=e200, vw=vw, atr=atr, c=c, h=h, l=l, vr=(atr / np.maximum(atr_s, 1e-9)) <= 1.3)
```
```
# hf_stack.py wilder() (verbatim) and the filter lines of build_words()
def wilder(x, n): return pd.Series(x).ewm(alpha=1.0 / n, adjust=False).mean().to_numpy()
        e = H.ema(c, L); setb(1 + i, c > e, c < e)
    pc = np.r_[c[0], c[:-1]]; tr = np.maximum(h - l, np.maximum(np.abs(h - pc), np.abs(l - pc))); af = wilder(tr, 14)
    for i, (sl, x) in enumerate(VRS):
        ok = (af / np.maximum(wilder(tr, sl), 1e-9)) <= x; setb(6 + i, ok, ok)
    for i, nm in enumerate(BMODS):
            m = gjob.load_module(H.TG + f'/{nm}.py'); st = m.state_fn(b, dict(m.DEFAULTS)); setb(13 + i, st == 1, st == -1)
```
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:00:00 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
- ATR_n (filter, hf_stack.wilder): TR_i = max(h-l, |h-pc|, |l-pc|) with pc = previous bar close and pc_0 = c_0 (so TR_0 = h_0-l_0); ATR = pandas `ewm(alpha=1/n, adjust=False)` of TR: y_0 = TR_0 (SEED = FIRST TR, NO SMA seed, no NaN warm-up), y_i = (1/n)*TR_i + (1-1/n)*y_(i-1); continuous over the whole row. vr = ATR14_i / max(ATR_S_i, 1e-9); bit set when vr <= x (same for long and short). NOTE the Supertrend ATR is a DIFFERENT average: ind.atr = ind.rma = Wilder with SMA seed (mean of the first n TRs placed at index n-1, NaN before), see the supertrend section.
- Cooldown / session rule (hf_stack.run_stack + block5, copied below): the signal list is first cut by `okb = ctx.part_ok & ctx.sess_ok & np.isin(ctx.sc, sessions)` with sessions = (0,): the signal bar must have part == 0 (not the unfinished last bar of a session) and sess_id % 10 == 0 (Asia, 18:00-02:00 ET). Then per cell, in time order, a signal is skipped when (i) XI < 0 (no valid entry/exit), (ii) a new `sess_id` instance resets everything (last_t = last_b = -1, count = 0: no position or cooldown carries across sessions), (iii) `ENT[u] <= last_t` (the new entry print is not after the previous exit print: position still open), (iv) `b < last_b + cool` (b = signal bar index in the row, last_b = XBR of the previous exit = searchsorted(bar t_close, exit print ts, 'right') = index of the first bar that closes AFTER the exit print, i.e. the bar in which the exit happened), (v) cap. cd1: cool = 1, so a new signal bar must have index >= last_b + 1, strictly later than the exit bar. cd5: cool = 5, index >= last_b + 5. Cooldown counts bars OF THE ROW (all bars, incl. non-Asia none inside the Asia instance), not minutes.
```
# hf_stack.py block5 (verbatim)
@nb.njit(cache=True)
def block5(upos, bidx, sess, tdv, ENT, XT, XBR, PT, XI, cell_k, cool, cap, sidx_of, ST):
    nc = len(cell_k); n = len(upos)
    last_t = np.full(nc, -1, np.int64); last_b = np.full(nc, -1, np.int64); cnt = np.zeros(nc, np.int64); inst = np.full(nc, -1, np.int64)
    for q in range(n):
        u = upos[q]; b = bidx[q]; si = sidx_of[sess[q] % 10]
        if si < 0: continue
        td = tdv[q]; bk = 0
        if td >= 20251001: bk = 1
        if td >= 20260101: bk = 2
        if td >= 20260424: bk = 3
        if td >= 20260724: bk = 4
        for c in range(nc):
            k = cell_k[c]
            if XI[u, k] < 0: continue
            if sess[q] != inst[c]:
                inst[c] = sess[q]; cnt[c] = 0; last_t[c] = -1; last_b[c] = -1; ST[c, si, bk, 2] += 1.0
            if ENT[u] <= last_t[c]: continue
            if b < last_b[c] + cool[c]: continue
            if cnt[c] >= cap[c]: continue
            cnt[c] += 1; last_t[c] = XT[u, k]; last_b[c] = XBR[u, k]
            p = PT[u, k]; ST[c, si, bk, 0] += 1.0; ST[c, si, bk, 1] += p; ST[c, si, bk, 3] += p * p
```
```
# session end used for the 'flat at 02:00 ET' exit: gcore2.py sess_end_fast and _TH (verbatim) ; hf_core.py walk_multi time-exit branch
_TH = np.array([120, 510, 570, 720, 960, 1080])
def sess_end_fast(t_ns):
    """exact copy of C.sess_end_ns evaluated on unique minutes (function depends on t only through floor-minute)"""
    t_ns = np.asarray(t_ns, np.int64); NS = 10 ** 9; mn = t_ns // (60 * NS)
    um, inv = np.unique(mn, return_inverse=True)
    t = pd.to_datetime(um * (60 * NS), unit='ns', utc=True).tz_convert('America/New_York')
    mod = (t.hour * 60 + t.minute).to_numpy()
    nxt = np.where(mod[:, None] < _TH[None, :], _TH[None, :], 10 ** 6).min(axis=1)
    nxt = np.where(nxt == 10 ** 6, 120 + 1440, nxt)
    return ((um * (60 * NS)) + (nxt - mod).astype(np.int64) * 60 * NS)[inv]
# walk_multi tail (verbatim):
    for a in range(K):
        if act[a]:
            x = tj[a] if tj[a] < ie else ie - 1
            if x <= i0: x = i0
            xi[a] = x; xp[a] = px[x] - s * 1.0
```
- Flat at 02:00 ET: end instant of the trade's session = next boundary in ET minutes-of-day of (120, 510, 570, 720, 960, 1080) after the SIGNAL BAR's known_ts minute (Asia signal at 18:00-23:59 ET -> 02:00 ET next day; after midnight -> 02:00 same day). `ie = searchsorted(tape ts, end)`; a position still open when the walk reaches print ie-1 is closed there: exit = px[ie-1] - side*1 tick (xp = px[x] - s*1.0, unit = ticks). An entry whose first print >= known_ts+1 s is at/after the end is invalid (XI = -2, no trade).
#### Item D: the 20-bar prior-extreme break filter (bit 4, lb20) as coded
```
# hf_stack.py roll_prior (verbatim) and the lb lines of build_words
def roll_prior(x, n, fn):
    s = pd.Series(x).shift(1).rolling(n, min_periods=n); return (s.max() if fn == 'max' else s.min()).to_numpy()
    for i, L in enumerate((20, 100)):
        setb(4 + i, c > roll_prior(h, L, 'max'), c < roll_prior(l, L, 'min'))
```
- lb20: long needs close_i > max(h_(i-20) .. h_(i-1)) (the 20 PREVIOUS bars' highs, current bar excluded; NaN until 20 previous bars exist -> False), short needs close_i < min(l_(i-20) .. l_(i-1)). On renko bricks h = max(o, c), so for an up-brick run this says the signal brick closes above the highest brick top of the previous 20 bricks (a 20-brick breakout); the previous bricks include all sessions (continuous row, no session reset).
#### Extended 60-bar vector (item 10): the 60 bricks ending at the last PASS signal bar. LONG/SHORT = event on any line before the both-sides drop, base_signal after it; line values at the bar's T0 ('.' = NaN); bN columns = filter bit for (long, short)
```
bar | close ts ET | T0 ET (prev close) | u=med(h-l,100)shift1 | k*u | GAPFILL | NAKED_POC1 | NAKED_POC2 | NAKED_VW1 | NAKED_VW2 | PD_C_C | HB_PD | HB_PDF | HB_ON | fired line | LONG | SHORT | base_signal | c | vwap(F) | ema200 | hi20p | lo20p | dlt | atr10(RMA) | hl2 | bu | bl | fu | fl | st_line | st_dir | b0 vwap(L,S) | b2 ema200(L,S) | b4 lb20(L,S) | b12 dlt(L,S) | b13 supertrend(L,S)
1529148 | 2026-11-12 22:22:46 | 22:20:50 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28424.75 | 28520.14 | 28492.41 | 28509.75 | 28433.25 | -103 | 10.879 | 28429.00 | 28461.64 | 28396.36 | 28461.64 | 28432.28 | 28461.64 | -1 | L0S1 | L0S1 | L0S1 | L0S1 | L0S1
1529149 | 2026-11-12 22:23:17 | 22:22:46 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28416.25 | 28519.80 | 28491.65 | 28509.75 | 28424.75 | -48 | 10.641 | 28420.50 | 28452.42 | 28388.58 | 28452.42 | 28388.58 | 28452.42 | -1 | L0S1 | L0S1 | L0S1 | L0S1 | L0S1
1529150 | 2026-11-12 22:30:00 | 22:23:17 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28407.75 | 28518.00 | 28490.82 | 28509.75 | 28416.25 | -53 | 10.427 | 28412.00 | 28443.28 | 28380.72 | 28443.28 | 28388.58 | 28443.28 | -1 | L0S1 | L0S1 | L0S1 | L0S1 | L0S1
1529151 | 2026-11-12 22:32:55 | 22:30:00 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28399.25 | 28516.68 | 28489.91 | 28509.75 | 28407.75 | -98 | 10.234 | 28403.50 | 28434.20 | 28372.80 | 28434.20 | 28388.58 | 28434.20 | -1 | L0S1 | L0S1 | L0S1 | L0S1 | L0S1
1529152 | 2026-11-12 22:33:12 | 22:32:55 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28390.75 | 28516.26 | 28488.92 | 28509.75 | 28399.25 | -56 | 10.061 | 28395.00 | 28425.18 | 28364.82 | 28425.18 | 28388.58 | 28425.18 | -1 | L0S1 | L0S1 | L0S1 | L0S1 | L0S1
1529153 | 2026-11-12 22:34:46 | 22:33:12 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28407.75 | 28515.53 | 28488.11 | 28509.75 | 28390.75 | 35 | 10.755 | 28403.50 | 28435.76 | 28371.24 | 28425.18 | 28388.58 | 28425.18 | -1 | L0S1 | L0S1 | L0S0 | L1S0 | L0S1
1529154 | 2026-11-12 22:35:15 | 22:34:46 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | PD_C__C | 1 | 0 | 1 | 28416.25 | 28515.10 | 28487.40 | 28509.75 | 28390.75 | 28 | 10.529 | 28412.00 | 28443.59 | 28380.41 | 28425.18 | 28388.58 | 28425.18 | -1 | L0S1 | L0S1 | L0S0 | L1S0 | L0S1
1529155 | 2026-11-12 22:35:51 | 22:35:15 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28399.25 | 28514.76 | 28486.52 | 28509.75 | 28390.75 | -3 | 11.176 | 28403.50 | 28437.03 | 28369.97 | 28425.18 | 28388.58 | 28425.18 | -1 | L0S1 | L0S1 | L0S0 | L0S1 | L0S1
1529156 | 2026-11-12 22:36:46 | 22:35:51 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28390.75 | 28514.43 | 28485.57 | 28509.75 | 28390.75 | -43 | 10.909 | 28395.00 | 28427.73 | 28362.27 | 28425.18 | 28388.58 | 28425.18 | -1 | L0S1 | L0S1 | L0S0 | L0S1 | L0S1
1529157 | 2026-11-12 22:38:11 | 22:36:46 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28407.75 | 28513.84 | 28484.80 | 28509.75 | 28390.75 | 85 | 11.518 | 28403.50 | 28438.05 | 28368.95 | 28425.18 | 28388.58 | 28425.18 | -1 | L0S1 | L0S1 | L0S0 | L1S0 | L0S1
1529158 | 2026-11-12 22:40:04 | 22:38:11 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28390.75 | 28513.11 | 28483.86 | 28501.25 | 28390.75 | -2 | 12.066 | 28395.00 | 28431.20 | 28358.80 | 28425.18 | 28388.58 | 28425.18 | -1 | L0S1 | L0S1 | L0S0 | L0S1 | L0S1
1529159 | 2026-11-12 22:42:55 | 22:40:04 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28407.75 | 28512.23 | 28483.10 | 28492.75 | 28390.75 | 56 | 12.559 | 28403.50 | 28441.18 | 28365.82 | 28425.18 | 28388.58 | 28425.18 | -1 | L0S1 | L0S1 | L0S0 | L1S0 | L0S1
1529160 | 2026-11-12 22:46:00 | 22:42:55 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | PD_C__C | 1 | 0 | 1 | 28416.25 | 28511.63 | 28482.44 | 28484.25 | 28390.75 | 58 | 12.154 | 28412.00 | 28448.46 | 28375.54 | 28425.18 | 28388.58 | 28425.18 | -1 | L0S1 | L0S1 | L0S0 | L1S0 | L0S1
1529161 | 2026-11-12 22:51:02 | 22:46:00 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28399.25 | 28510.53 | 28481.61 | 28475.75 | 28390.75 | -72 | 12.638 | 28403.50 | 28441.41 | 28365.59 | 28425.18 | 28388.58 | 28425.18 | -1 | L0S1 | L0S1 | L0S0 | L0S1 | L0S1
1529162 | 2026-11-12 22:51:09 | 22:51:02 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28390.75 | 28510.40 | 28480.71 | 28467.25 | 28390.75 | -42 | 12.224 | 28395.00 | 28431.67 | 28358.33 | 28425.18 | 28388.58 | 28425.18 | -1 | L0S1 | L0S1 | L0S0 | L0S1 | L0S1
1529163 | 2026-11-12 22:51:43 | 22:51:09 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28382.25 | 28510.02 | 28479.73 | 28458.75 | 28390.75 | -67 | 11.852 | 28386.50 | 28422.06 | 28350.94 | 28422.06 | 28388.58 | 28422.06 | -1 | L0S1 | L0S1 | L0S1 | L0S1 | L0S1
1529164 | 2026-11-12 22:52:05 | 22:51:43 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | PD_C__C | 0 | 1 | -1 | 28373.75 | 28509.61 | 28478.67 | 28450.25 | 28382.25 | -32 | 11.517 | 28378.00 | 28412.55 | 28343.45 | 28412.55 | 28343.45 | 28412.55 | -1 | L0S1 | L0S1 | L0S1 | L0S1 | L0S1
1529165 | 2026-11-12 22:52:15 | 22:52:05 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28365.25 | 28509.42 | 28477.54 | 28450.25 | 28373.75 | -16 | 11.215 | 28369.50 | 28403.15 | 28335.85 | 28403.15 | 28343.45 | 28403.15 | -1 | L0S1 | L0S1 | L0S1 | L0S1 | L0S1
1529166 | 2026-11-12 22:55:56 | 22:52:15 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28356.75 | 28507.66 | 28476.34 | 28450.25 | 28365.25 | -39 | 10.944 | 28361.00 | 28393.83 | 28328.17 | 28393.83 | 28343.45 | 28393.83 | -1 | L0S1 | L0S1 | L0S1 | L0S1 | L0S1
1529167 | 2026-11-12 23:00:06 | 22:55:56 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28348.25 | 28505.74 | 28475.07 | 28441.75 | 28356.75 | -82 | 10.699 | 28352.50 | 28384.60 | 28320.40 | 28384.60 | 28343.45 | 28384.60 | -1 | L0S1 | L0S1 | L0S1 | L0S1 | L0S1
1529168 | 2026-11-12 23:00:20 | 23:00:06 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28339.75 | 28505.40 | 28473.72 | 28433.25 | 28348.25 | -61 | 10.479 | 28344.00 | 28375.44 | 28312.56 | 28375.44 | 28343.45 | 28375.44 | -1 | L0S1 | L0S1 | L0S1 | L0S1 | L0S1
1529169 | 2026-11-12 23:00:51 | 23:00:20 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | NAKED_POC1 | 0 | 1 | -1 | 28331.25 | 28504.87 | 28472.30 | 28424.75 | 28339.75 | -57 | 10.281 | 28335.50 | 28366.34 | 28304.66 | 28366.34 | 28304.66 | 28366.34 | -1 | L0S1 | L0S1 | L0S1 | L0S1 | L0S1
1529170 | 2026-11-12 23:01:59 | 23:00:51 | 8.500 | 4.250 | . | 28350.00 | 27800.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28322.75 | 28504.05 | 28470.81 | 28416.25 | 28331.25 | 7 | 10.103 | 28327.00 | 28357.31 | 28296.69 | 28357.31 | 28304.66 | 28357.31 | -1 | L0S1 | L0S1 | L0S1 | L1S0 | L0S1
1529171 | 2026-11-12 23:03:21 | 23:01:59 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28339.75 | 28502.50 | 28469.51 | 28416.25 | 28322.75 | 17 | 10.793 | 28335.50 | 28367.88 | 28303.12 | 28357.31 | 28304.66 | 28357.31 | -1 | L0S1 | L0S1 | L0S0 | L1S0 | L0S1
1529172 | 2026-11-12 23:03:37 | 23:03:21 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | HB_PDF | 1 | 0 | 1 | 28348.25 | 28502.19 | 28468.30 | 28416.25 | 28322.75 | 3 | 10.564 | 28344.00 | 28375.69 | 28312.31 | 28357.31 | 28312.31 | 28357.31 | -1 | L0S1 | L0S1 | L0S0 | L1S0 | L0S1
1529173 | 2026-11-12 23:04:09 | 23:03:37 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28356.75 | 28501.71 | 28467.19 | 28416.25 | 28322.75 | 70 | 10.357 | 28352.50 | 28383.57 | 28321.43 | 28357.31 | 28321.43 | 28357.31 | -1 | L0S1 | L0S1 | L0S0 | L1S0 | L0S1
1529174 | 2026-11-12 23:04:30 | 23:04:09 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | HB_PD | 1 | 0 | 1 | 28365.25 | 28501.36 | 28466.18 | 28416.25 | 28322.75 | 59 | 10.172 | 28361.00 | 28391.51 | 28330.49 | 28357.31 | 28330.49 | 28330.49 | 1 | L0S1 | L0S1 | L0S0 | L1S0 | L1S0
1529175 | 2026-11-12 23:06:34 | 23:04:30 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28348.25 | 28499.92 | 28465.01 | 28416.25 | 28322.75 | -72 | 10.854 | 28352.50 | 28385.06 | 28319.94 | 28385.06 | 28330.49 | 28330.49 | 1 | L0S1 | L0S1 | L0S0 | L0S1 | L1S0
1529176 | 2026-11-12 23:07:51 | 23:06:34 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28339.75 | 28499.16 | 28463.76 | 28416.25 | 28322.75 | -66 | 10.619 | 28344.00 | 28375.86 | 28312.14 | 28375.86 | 28330.49 | 28330.49 | 1 | L0S1 | L0S1 | L0S0 | L0S1 | L1S0
1529177 | 2026-11-12 23:08:35 | 23:07:51 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | HB_PD | 0 | 1 | -1 | 28331.25 | 28498.82 | 28462.44 | 28416.25 | 28322.75 | -21 | 10.407 | 28335.50 | 28366.72 | 28304.28 | 28366.72 | 28330.49 | 28330.49 | 1 | L0S1 | L0S1 | L0S0 | L0S1 | L1S0
1529178 | 2026-11-12 23:13:19 | 23:08:35 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28348.25 | 28497.42 | 28461.30 | 28416.25 | 28322.75 | 80 | 11.066 | 28344.00 | 28377.20 | 28310.80 | 28366.72 | 28330.49 | 28330.49 | 1 | L0S1 | L0S1 | L0S0 | L1S0 | L1S0
1529179 | 2026-11-12 23:15:40 | 23:13:19 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | HB_PDF | 1 | 0 | 1 | 28356.75 | 28496.74 | 28460.26 | 28416.25 | 28322.75 | 25 | 10.810 | 28352.50 | 28384.93 | 28320.07 | 28366.72 | 28330.49 | 28330.49 | 1 | L0S1 | L0S1 | L0S0 | L1S0 | L1S0
1529180 | 2026-11-12 23:15:51 | 23:15:40 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | HB_PD | 1 | 0 | 1 | 28365.25 | 28496.54 | 28459.32 | 28416.25 | 28322.75 | 59 | 10.579 | 28361.00 | 28392.74 | 28329.26 | 28366.72 | 28330.49 | 28330.49 | 1 | L0S1 | L0S1 | L0S0 | L1S0 | L1S0
1529181 | 2026-11-12 23:16:23 | 23:15:51 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28348.25 | 28496.28 | 28458.21 | 28407.75 | 28322.75 | 1 | 11.221 | 28352.50 | 28386.16 | 28318.84 | 28366.72 | 28330.49 | 28330.49 | 1 | L0S1 | L0S1 | L0S0 | L1S0 | L1S0
1529182 | 2026-11-12 23:18:22 | 23:16:23 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28339.75 | 28495.58 | 28457.03 | 28399.25 | 28322.75 | -64 | 10.949 | 28344.00 | 28376.85 | 28311.15 | 28366.72 | 28330.49 | 28330.49 | 1 | L0S1 | L0S1 | L0S0 | L0S1 | L1S0
1529183 | 2026-11-12 23:19:31 | 23:18:22 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28356.75 | 28495.15 | 28456.04 | 28390.75 | 28322.75 | 32 | 11.554 | 28352.50 | 28387.16 | 28317.84 | 28366.72 | 28330.49 | 28330.49 | 1 | L0S1 | L0S1 | L0S0 | L1S0 | L1S0
1529184 | 2026-11-12 23:19:48 | 23:19:31 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | HB_PD | 1 | 0 | 1 | 28365.25 | 28495.06 | 28455.13 | 28382.25 | 28322.75 | 16 | 11.249 | 28361.00 | 28394.75 | 28327.25 | 28366.72 | 28330.49 | 28330.49 | 1 | L0S1 | L0S1 | L0S0 | L1S0 | L1S0
1529185 | 2026-11-12 23:21:21 | 23:19:48 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28373.75 | 28494.53 | 28454.32 | 28373.75 | 28322.75 | 24 | 10.974 | 28369.50 | 28402.42 | 28336.58 | 28366.72 | 28336.58 | 28336.58 | 1 | L0S1 | L0S1 | L0S0 | L1S0 | L1S0
1529186 | 2026-11-12 23:23:24 | 23:21:21 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28356.75 | 28493.68 | 28453.35 | 28373.75 | 28322.75 | -6 | 11.576 | 28361.00 | 28395.73 | 28326.27 | 28395.73 | 28336.58 | 28336.58 | 1 | L0S1 | L0S1 | L0S0 | L0S1 | L1S0
1529187 | 2026-11-12 23:28:33 | 23:23:24 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28373.75 | 28492.51 | 28452.56 | 28373.75 | 28322.75 | -25 | 12.119 | 28369.50 | 28405.86 | 28333.14 | 28395.73 | 28336.58 | 28336.58 | 1 | L0S1 | L0S1 | L0S0 | L0S1 | L1S0
1529188 | 2026-11-12 23:32:42 | 23:28:33 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28382.25 | 28491.56 | 28451.86 | 28373.75 | 28322.75 | 25 | 11.757 | 28378.00 | 28413.27 | 28342.73 | 28395.73 | 28342.73 | 28342.73 | 1 | L0S1 | L0S1 | L1S0 | L1S0 | L1S0
1529189 | 2026-11-12 23:40:05 | 23:32:42 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28365.25 | 28490.14 | 28451.00 | 28382.25 | 28322.75 | -21 | 12.281 | 28369.50 | 28406.34 | 28332.66 | 28395.73 | 28342.73 | 28342.73 | 1 | L0S1 | L0S1 | L0S0 | L0S1 | L1S0
1529190 | 2026-11-12 23:41:18 | 23:40:05 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28356.75 | 28489.66 | 28450.06 | 28382.25 | 28322.75 | -59 | 11.903 | 28361.00 | 28396.71 | 28325.29 | 28395.73 | 28342.73 | 28342.73 | 1 | L0S1 | L0S1 | L0S0 | L0S1 | L1S0
1529191 | 2026-11-12 23:46:23 | 23:41:18 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28373.75 | 28488.53 | 28449.30 | 28382.25 | 28331.25 | 57 | 12.413 | 28369.50 | 28406.74 | 28332.26 | 28395.73 | 28342.73 | 28342.73 | 1 | L0S1 | L0S1 | L0S0 | L1S0 | L1S0
1529192 | 2026-11-12 23:50:28 | 23:46:23 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28382.25 | 28487.91 | 28448.63 | 28382.25 | 28331.25 | 38 | 12.021 | 28378.00 | 28414.06 | 28341.94 | 28395.73 | 28342.73 | 28342.73 | 1 | L0S1 | L0S1 | L0S0 | L1S0 | L1S0
1529193 | 2026-11-12 23:51:14 | 23:50:28 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28390.75 | 28487.69 | 28448.06 | 28382.25 | 28331.25 | 67 | 11.669 | 28386.50 | 28421.51 | 28351.49 | 28395.73 | 28351.49 | 28351.49 | 1 | L0S1 | L0S1 | L1S0 | L1S0 | L1S0
1529194 | 2026-11-12 23:52:33 | 23:51:14 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28399.25 | 28487.26 | 28447.57 | 28390.75 | 28331.25 | 10 | 11.352 | 28395.00 | 28429.06 | 28360.94 | 28395.73 | 28360.94 | 28360.94 | 1 | L0S1 | L0S1 | L1S0 | L1S0 | L1S0
1529195 | 2026-11-12 23:55:13 | 23:52:33 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28382.25 | 28486.84 | 28446.92 | 28399.25 | 28331.25 | -3 | 11.917 | 28386.50 | 28422.25 | 28350.75 | 28422.25 | 28360.94 | 28360.94 | 1 | L0S1 | L0S1 | L0S0 | L0S1 | L1S0
1529196 | 2026-11-12 23:57:14 | 23:55:13 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | PD_C__C | 0 | 1 | -1 | 28373.75 | 28486.48 | 28446.20 | 28399.25 | 28331.25 | 20 | 11.575 | 28378.00 | 28412.73 | 28343.27 | 28412.73 | 28360.94 | 28360.94 | 1 | L0S1 | L0S1 | L0S0 | L1S0 | L1S0
1529197 | 2026-11-12 23:57:50 | 23:57:14 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28365.25 | 28486.28 | 28445.39 | 28399.25 | 28331.25 | -15 | 11.268 | 28369.50 | 28403.30 | 28335.70 | 28403.30 | 28360.94 | 28360.94 | 1 | L0S1 | L0S1 | L0S0 | L0S1 | L1S0
1529198 | 2026-11-12 23:58:28 | 23:57:50 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28356.75 | 28485.98 | 28444.51 | 28399.25 | 28339.75 | 4 | 10.991 | 28361.00 | 28393.97 | 28328.03 | 28393.97 | 28360.94 | 28393.97 | -1 | L0S1 | L0S1 | L0S0 | L1S0 | L0S1
1529199 | 2026-11-13 00:09:59 | 23:58:28 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28373.75 | 28483.55 | 28443.80 | 28399.25 | 28339.75 | -21 | 11.592 | 28369.50 | 28404.28 | 28334.72 | 28393.97 | 28334.72 | 28393.97 | -1 | L0S1 | L0S1 | L0S0 | L0S1 | L0S1
1529200 | 2026-11-13 00:11:32 | 00:09:59 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28382.25 | 28483.25 | 28443.19 | 28399.25 | 28339.75 | 13 | 11.283 | 28378.00 | 28411.85 | 28344.15 | 28393.97 | 28344.15 | 28393.97 | -1 | L0S1 | L0S1 | L0S0 | L1S0 | L0S1
1529201 | 2026-11-13 00:13:45 | 00:11:32 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28365.25 | 28483.01 | 28442.42 | 28399.25 | 28339.75 | -20 | 11.855 | 28369.50 | 28405.06 | 28333.94 | 28393.97 | 28344.15 | 28393.97 | -1 | L0S1 | L0S1 | L0S0 | L0S1 | L0S1
1529202 | 2026-11-13 00:18:25 | 00:13:45 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28356.75 | 28482.46 | 28441.56 | 28399.25 | 28339.75 | -16 | 11.519 | 28361.00 | 28395.56 | 28326.44 | 28393.97 | 28344.15 | 28393.97 | -1 | L0S1 | L0S1 | L0S0 | L0S1 | L0S1
1529203 | 2026-11-13 00:18:51 | 00:18:25 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28348.25 | 28482.25 | 28440.63 | 28399.25 | 28348.25 | -62 | 11.217 | 28352.50 | 28386.15 | 28318.85 | 28386.15 | 28344.15 | 28386.15 | -1 | L0S1 | L0S1 | L0S0 | L0S1 | L0S1
1529204 | 2026-11-13 00:22:28 | 00:18:51 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28339.75 | 28480.69 | 28439.63 | 28399.25 | 28348.25 | -183 | 10.945 | 28344.00 | 28376.84 | 28311.16 | 28376.84 | 28344.15 | 28376.84 | -1 | L0S1 | L0S1 | L0S1 | L0S1 | L0S1
1529205 | 2026-11-13 00:30:16 | 00:22:28 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | HB_PD | 0 | 1 | -1 | 28331.25 | 28478.22 | 28438.55 | 28399.25 | 28339.75 | -206 | 10.701 | 28335.50 | 28367.60 | 28303.40 | 28367.60 | 28303.40 | 28367.60 | -1 | L0S1 | L0S1 | L0S1 | L0S1 | L0S1
1529206 | 2026-11-13 00:30:24 | 00:30:16 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | . | 0 | 0 | 0 | 28322.75 | 28477.78 | 28437.40 | 28399.25 | 28331.25 | -81 | 10.481 | 28327.00 | 28358.44 | 28295.56 | 28358.44 | 28303.40 | 28358.44 | -1 | L0S1 | L0S1 | L0S1 | L0S1 | L0S1
1529207 | 2026-11-13 00:34:00 | 00:30:24 | 8.500 | 4.250 | . | 27800.00 | 28795.00 | 27786.65 | 29534.17 | 28387.75 | 28348.38 | 28333.00 | . | HB_PDF | 0 | 1 | -1 | 28314.25 | 28476.08 | 28436.17 | 28399.25 | 28322.75 | -133 | 10.283 | 28318.50 | 28349.35 | 28287.65 | 28349.35 | 28303.40 | 28349.35 | -1 | L0S1 | L0S1 | L0S1 | L0S1 | L0S1
```
(Lines show '.' when NaN at the bar's T0. The Supertrend columns are the 10-bar-RMA ATR, hl2, basic and final bands and the line of the module copy asserted equal to ind.supertrend.)


## SPEC 1732Z (RDO9; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Dates 2026-11-06 and 2026-11-10; renko_10 rows rebuilt locally with the corrected scale (reproduce the pack's 60 bars exactly).

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `renko_10`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `d_x25_T35_cd1`: target = stop = 25 pt, time exit 35 min after the fill; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 63 eligible Asia signals listed (the date has 83 base signals in all sessions; the other 20 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | break20 (value) | bar delta (value) | B_supertrend (value) | ALL | TAKEN
2026-11-05 19:04:29 | 105806 | E | -1 | -1 | BLOCK c26727.25<vw26559.68 | BLOCK c26727.25 ema200 26604.84 | BLOCK  | PASS dlt-3 | BLOCK state+1 | BLOCK | -
2026-11-05 19:07:12 | 105826 | E | +1 | +1 | PASS c26763.50>vw26568.58 | PASS c26763.50 ema200 26626.71 | PASS  | PASS dlt3 | PASS state+1 | PASS | TAKEN
2026-11-05 19:15:03 | 105859 | E | -1 | -1 | BLOCK c26734.50<vw26591.91 | BLOCK c26734.50 ema200 26669.73 | PASS  | PASS dlt-28 | PASS state-1 | BLOCK | -
2026-11-05 19:15:26 | 105864 | E | +1 | +1 | PASS c26763.50>vw26593.22 | PASS c26763.50 ema200 26673.53 | BLOCK  | PASS dlt7 | PASS state+1 | BLOCK | -
2026-11-05 19:17:59 | 105894 | E | -1 | -1 | BLOCK c26857.75<vw26607.94 | BLOCK c26857.75 ema200 26715.82 | BLOCK  | PASS dlt-6 | BLOCK state+1 | BLOCK | -
2026-11-05 19:38:31 | 105999 | E | -1 | -1 | BLOCK c26952.00<vw26659.76 | BLOCK c26952.00 ema200 26831.20 | BLOCK  | PASS dlt-4 | BLOCK state+1 | BLOCK | -
2026-11-05 19:39:15 | 106004 | E | +1 | +1 | PASS c26981.00>vw26661.88 | PASS c26981.00 ema200 26837.74 | PASS  | PASS dlt27 | PASS state+1 | PASS | TAKEN
2026-11-05 19:40:14 | 106009 | E | -1 | -1 | BLOCK c26952.00<vw26665.23 | BLOCK c26952.00 ema200 26843.94 | BLOCK  | BLOCK dlt1 | BLOCK state+1 | BLOCK | -
2026-11-05 19:40:47 | 106012 | E | -1 | -1 | BLOCK c26944.75<vw26666.55 | BLOCK c26944.75 ema200 26847.21 | BLOCK  | PASS dlt-39 | PASS state-1 | BLOCK | -
2026-11-05 19:42:41 | 106017 | E | -1 | -1 | BLOCK c26952.00<vw26670.16 | BLOCK c26952.00 ema200 26852.81 | BLOCK  | PASS dlt-48 | PASS state-1 | BLOCK | -
2026-11-05 20:07:50 | 106144 | E | +1 | +1 | PASS c26981.00>vw26710.49 | PASS c26981.00 ema200 26885.36 | PASS  | PASS dlt43 | PASS state+1 | PASS | TAKEN
2026-11-05 20:08:48 | 106151 | E | -1 | -1 | BLOCK c26952.00<vw26712.76 | BLOCK c26952.00 ema200 26891.04 | BLOCK  | PASS dlt-3 | PASS state-1 | BLOCK | -
2026-11-05 20:09:05 | 106154 | E | -1 | -1 | BLOCK c26944.75<vw26713.07 | BLOCK c26944.75 ema200 26892.91 | BLOCK  | PASS dlt-5 | PASS state-1 | BLOCK | -
2026-11-05 20:14:26 | 106192 | E | +1 | +1 | PASS c26981.00>vw26720.86 | PASS c26981.00 ema200 26902.25 | PASS  | PASS dlt42 | PASS state+1 | PASS | TAKEN
2026-11-05 20:15:02 | 106197 | E | -1 | -1 | BLOCK c26952.00<vw26722.04 | BLOCK c26952.00 ema200 26905.45 | BLOCK  | PASS dlt-12 | PASS state-1 | BLOCK | -
2026-11-05 20:35:02 | 106303 | E | -1 | -1 | BLOCK c26952.00<vw26739.63 | BLOCK c26952.00 ema200 26905.10 | BLOCK  | BLOCK dlt2 | BLOCK state+1 | BLOCK | -
2026-11-05 20:52:25 | 106348 | E | +1 | +1 | PASS c26981.00>vw26750.11 | PASS c26981.00 ema200 26913.23 | PASS  | PASS dlt35 | PASS state+1 | PASS | TAKEN
2026-11-05 20:54:05 | 106355 | E | +1 | +1 | PASS c26988.25>vw26751.62 | PASS c26988.25 ema200 26917.74 | BLOCK  | PASS dlt13 | PASS state+1 | BLOCK | -
2026-11-05 20:57:13 | 106363 | E | -1 | -1 | BLOCK c26952.00<vw26755.86 | BLOCK c26952.00 ema200 26922.30 | BLOCK  | PASS dlt-14 | PASS state-1 | BLOCK | -
2026-11-05 21:00:00 | 106382 | E | +1 | +1 | PASS c26981.00>vw26758.57 | PASS c26981.00 ema200 26926.14 | PASS  | PASS dlt10 | PASS state+1 | PASS | TAKEN
2026-11-05 21:00:26 | 106385 | E | -1 | -1 | BLOCK c26952.00<vw26759.24 | BLOCK c26952.00 ema200 26927.12 | BLOCK  | PASS dlt-54 | BLOCK state+1 | BLOCK | -
2026-11-05 21:00:44 | 106388 | E | +1 | +1 | PASS c26981.00>vw26759.49 | PASS c26981.00 ema200 26928.50 | BLOCK  | PASS dlt15 | PASS state+1 | BLOCK | -
2026-11-05 21:03:27 | 106402 | E | -1 | -1 | BLOCK c27017.25<vw26762.73 | BLOCK c27017.25 ema200 26939.41 | BLOCK  | PASS dlt-15 | BLOCK state+1 | BLOCK | -
2026-11-05 21:10:21 | 106420 | E | -1 | -1 | BLOCK c27017.25<vw26767.65 | BLOCK c27017.25 ema200 26951.24 | BLOCK  | PASS dlt-16 | BLOCK state+1 | BLOCK | -
2026-11-05 21:10:48 | 106424 | E | +1 | +1 | PASS c27053.50>vw26768.40 | PASS c27053.50 ema200 26954.83 | PASS  | PASS dlt43 | PASS state+1 | PASS | TAKEN
2026-11-05 21:15:19 | 106433 | E | -1 | -1 | BLOCK c27024.50<vw26773.70 | BLOCK c27024.50 ema200 26962.67 | BLOCK  | PASS dlt-22 | PASS state-1 | BLOCK | -
2026-11-05 21:17:18 | 106438 | E | +1 | +1 | PASS c27053.50>vw26775.50 | PASS c27053.50 ema200 26966.33 | BLOCK  | PASS dlt27 | PASS state+1 | BLOCK | -
2026-11-05 22:21:02 | 106573 | E | -1 | -1 | BLOCK c27024.50<vw26830.73 | PASS c27024.50 ema200 27060.29 | PASS  | PASS dlt-12 | PASS state-1 | BLOCK | -
2026-11-05 22:38:14 | 106602 | E | +1 | +1 | PASS c26981.00>vw26837.35 | BLOCK c26981.00 ema200 27043.63 | BLOCK  | BLOCK dlt-26 | BLOCK state-1 | BLOCK | -
2026-11-05 22:39:44 | 106605 | E | +1 | +1 | PASS c26988.25>vw26837.68 | BLOCK c26988.25 ema200 27041.71 | BLOCK  | PASS dlt15 | BLOCK state-1 | BLOCK | -
2026-11-05 22:42:29 | 106609 | E | +1 | +1 | PASS c26988.25>vw26838.23 | BLOCK c26988.25 ema200 27039.19 | BLOCK  | PASS dlt4 | BLOCK state-1 | BLOCK | -
2026-11-05 22:46:04 | 106618 | E | +1 | +1 | PASS c26981.00>vw26839.06 | BLOCK c26981.00 ema200 27033.54 | BLOCK  | PASS dlt22 | BLOCK state-1 | BLOCK | -
2026-11-05 22:51:40 | 106626 | E | +1 | +1 | PASS c26981.00>vw26840.15 | BLOCK c26981.00 ema200 27029.08 | BLOCK  | BLOCK dlt-18 | BLOCK state-1 | BLOCK | -
2026-11-05 22:57:13 | 106644 | E | +1 | +1 | PASS c26981.00>vw26841.64 | BLOCK c26981.00 ema200 27022.26 | BLOCK  | PASS dlt4 | BLOCK state-1 | BLOCK | -
2026-11-05 22:59:28 | 106647 | E | +1 | +1 | PASS c26988.25>vw26841.98 | BLOCK c26988.25 ema200 27020.97 | BLOCK  | BLOCK dlt-3 | BLOCK state-1 | BLOCK | -
2026-11-05 23:01:39 | 106655 | E | -1 | -1 | BLOCK c26952.00<vw26842.89 | PASS c26952.00 ema200 27017.59 | PASS  | PASS dlt-10 | PASS state-1 | BLOCK | -
2026-11-05 23:03:51 | 106663 | E | -1 | -1 | BLOCK c26952.00<vw26843.27 | PASS c26952.00 ema200 27013.51 | BLOCK  | PASS dlt-6 | PASS state-1 | BLOCK | -
2026-11-05 23:07:05 | 106675 | E | -1 | -1 | BLOCK c26952.00<vw26844.08 | PASS c26952.00 ema200 27006.19 | BLOCK  | BLOCK dlt4 | BLOCK state+1 | BLOCK | -
2026-11-05 23:13:37 | 106686 | E | +1 | +1 | PASS c26981.00>vw26845.22 | BLOCK c26981.00 ema200 27000.39 | PASS  | PASS dlt34 | PASS state+1 | BLOCK | -
2026-11-05 23:14:23 | 106689 | E | +1 | +1 | PASS c26988.25>vw26845.33 | BLOCK c26988.25 ema200 26999.75 | PASS  | PASS dlt11 | PASS state+1 | BLOCK | -
2026-11-05 23:16:41 | 106695 | E | +1 | +1 | PASS c26988.25>vw26845.76 | BLOCK c26988.25 ema200 26998.65 | BLOCK  | PASS dlt8 | PASS state+1 | BLOCK | -
2026-11-05 23:20:40 | 106700 | E | +1 | +1 | PASS c26981.00>vw26846.38 | BLOCK c26981.00 ema200 26997.30 | BLOCK  | PASS dlt10 | BLOCK state-1 | BLOCK | -
2026-11-05 23:21:59 | 106705 | E | -1 | -1 | BLOCK c26952.00<vw26846.66 | PASS c26952.00 ema200 26995.86 | PASS  | PASS dlt-22 | PASS state-1 | BLOCK | -
2026-11-05 23:23:22 | 106708 | E | +1 | +1 | PASS c26981.00>vw26846.93 | BLOCK c26981.00 ema200 26995.21 | BLOCK  | PASS dlt17 | BLOCK state-1 | BLOCK | -
2026-11-05 23:27:32 | 106715 | E | -1 | -1 | BLOCK c26952.00<vw26847.52 | PASS c26952.00 ema200 26993.46 | BLOCK  | PASS dlt-12 | PASS state-1 | BLOCK | -
2026-11-05 23:28:07 | 106718 | E | +1 | +1 | PASS c26981.00>vw26847.60 | BLOCK c26981.00 ema200 26992.88 | BLOCK  | PASS dlt1 | BLOCK state-1 | BLOCK | -
2026-11-05 23:29:38 | 106721 | E | +1 | +1 | PASS c26988.25>vw26847.82 | BLOCK c26988.25 ema200 26992.46 | BLOCK  | PASS dlt13 | PASS state+1 | BLOCK | -
2026-11-06 00:01:01 | 106765 | E | -1 | -1 | BLOCK c27024.50<vw26853.51 | BLOCK c27024.50 ema200 26998.78 | BLOCK  | PASS dlt-5 | BLOCK state+1 | BLOCK | -
2026-11-06 00:03:50 | 106772 | E | +1 | +1 | PASS c27053.50>vw26854.55 | PASS c27053.50 ema200 27001.03 | PASS  | PASS dlt43 | PASS state+1 | PASS | TAKEN
2026-11-06 00:05:30 | 106775 | E | -1 | -1 | BLOCK c27024.50<vw26854.97 | BLOCK c27024.50 ema200 27001.94 | BLOCK  | PASS dlt-14 | BLOCK state+1 | BLOCK | -
2026-11-06 00:14:42 | 106793 | E | -1 | -1 | BLOCK c26952.00<vw26856.76 | PASS c26952.00 ema200 27000.47 | PASS  | PASS dlt-13 | PASS state-1 | BLOCK | -
2026-11-06 00:16:54 | 106800 | E | +1 | +1 | PASS c26981.00>vw26857.16 | BLOCK c26981.00 ema200 26997.71 | BLOCK  | PASS dlt14 | PASS state+1 | BLOCK | -
2026-11-06 00:21:02 | 106807 | E | -1 | -1 | BLOCK c26952.00<vw26857.69 | PASS c26952.00 ema200 26996.07 | BLOCK  | PASS dlt-11 | PASS state-1 | BLOCK | -
2026-11-06 00:26:29 | 106816 | E | +1 | +1 | PASS c26981.00>vw26858.28 | BLOCK c26981.00 ema200 26992.52 | BLOCK  | PASS dlt40 | PASS state+1 | BLOCK | -
2026-11-06 00:29:44 | 106819 | E | -1 | -1 | BLOCK c26952.00<vw26858.60 | PASS c26952.00 ema200 26991.53 | BLOCK  | BLOCK dlt17 | PASS state-1 | BLOCK | -
2026-11-06 00:35:54 | 106834 | E | +1 | +1 | PASS c26981.00>vw26859.61 | BLOCK c26981.00 ema200 26984.70 | BLOCK  | BLOCK dlt-8 | PASS state+1 | BLOCK | -
2026-11-06 00:44:37 | 106855 | E | -1 | -1 | BLOCK c26952.00<vw26861.93 | PASS c26952.00 ema200 26985.99 | PASS  | BLOCK dlt0 | PASS state-1 | BLOCK | -
2026-11-06 00:57:34 | 106863 | E | -1 | -1 | BLOCK c26952.00<vw26862.79 | PASS c26952.00 ema200 26984.21 | BLOCK  | PASS dlt-1 | PASS state-1 | BLOCK | -
2026-11-06 01:31:00 | 106906 | E | -1 | -1 | BLOCK c26944.75<vw26865.35 | PASS c26944.75 ema200 26968.26 | BLOCK  | BLOCK dlt2 | BLOCK state+1 | BLOCK | -
2026-11-06 01:42:44 | 106921 | E | -1 | -1 | BLOCK c26952.00<vw26866.24 | PASS c26952.00 ema200 26964.93 | BLOCK  | BLOCK dlt10 | BLOCK state+1 | BLOCK | -
2026-11-06 01:47:30 | 106926 | E | +1 | +1 | PASS c26981.00>vw26866.64 | PASS c26981.00 ema200 26964.94 | PASS  | PASS dlt25 | PASS state+1 | PASS | TAKEN
2026-11-06 01:53:00 | 106929 | E | -1 | -1 | BLOCK c26952.00<vw26867.00 | PASS c26952.00 ema200 26964.77 | BLOCK  | PASS dlt-6 | BLOCK state+1 | BLOCK | -
2026-11-06 01:54:18 | 106932 | E | +1 | +1 | PASS c26981.00>vw26867.14 | PASS c26981.00 ema200 26965.04 | BLOCK  | BLOCK dlt-3 | PASS state+1 | BLOCK | -
```
##### trading date 20261110: 22 eligible Asia signals listed (the date has 88 base signals in all sessions; the other 66 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | break20 (value) | bar delta (value) | B_supertrend (value) | ALL | TAKEN
2026-11-09 19:51:05 | 112648 | E | -1 | -1 | PASS c27989.75<vw28052.61 | PASS c27989.75 ema200 28038.60 | PASS  | PASS dlt-39 | PASS state-1 | PASS | TAKEN
2026-11-09 20:00:31 | 112657 | E | +1 | +1 | BLOCK c28022.75>vw28042.62 | BLOCK c28022.75 ema200 28034.82 | BLOCK  | PASS dlt17 | PASS state+1 | BLOCK | -
2026-11-09 20:01:31 | 112662 | E | +1 | +1 | BLOCK c28031.00>vw28041.96 | BLOCK c28031.00 ema200 28034.15 | BLOCK  | PASS dlt14 | PASS state+1 | BLOCK | -
2026-11-09 20:06:01 | 112674 | E | -1 | -1 | PASS c27989.75<vw28040.44 | PASS c27989.75 ema200 28032.81 | BLOCK  | PASS dlt-27 | PASS state-1 | BLOCK | -
2026-11-09 20:09:48 | 112680 | E | -1 | -1 | PASS c27989.75<vw28037.93 | PASS c27989.75 ema200 28030.78 | BLOCK  | PASS dlt-19 | PASS state-1 | BLOCK | -
2026-11-09 20:11:01 | 112683 | E | -1 | -1 | PASS c27981.50<vw28036.93 | PASS c27981.50 ema200 28029.65 | BLOCK  | PASS dlt-30 | PASS state-1 | BLOCK | -
2026-11-09 20:17:54 | 112703 | E | +1 | +1 | BLOCK c28022.75>vw28030.09 | PASS c28022.75 ema200 28020.09 | PASS  | PASS dlt4 | PASS state+1 | BLOCK | -
2026-11-09 20:21:01 | 112708 | E | -1 | -1 | PASS c27989.75<vw28029.49 | PASS c27989.75 ema200 28019.33 | BLOCK  | PASS dlt-38 | BLOCK state+1 | BLOCK | -
2026-11-09 20:26:52 | 112711 | E | -1 | -1 | PASS c27981.50<vw28027.77 | PASS c27981.50 ema200 28018.54 | BLOCK  | PASS dlt-121 | PASS state-1 | BLOCK | -
2026-11-09 20:36:42 | 112719 | E | -1 | -1 | PASS c27981.50<vw28024.99 | PASS c27981.50 ema200 28016.32 | BLOCK  | PASS dlt-22 | PASS state-1 | BLOCK | -
2026-11-09 20:40:15 | 112725 | E | +1 | +1 | BLOCK c28022.75>vw28024.28 | PASS c28022.75 ema200 28015.43 | BLOCK  | PASS dlt544 | PASS state+1 | BLOCK | -
2026-11-09 20:47:09 | 112730 | E | -1 | -1 | PASS c27989.75<vw28023.57 | PASS c27989.75 ema200 28014.74 | BLOCK  | BLOCK dlt17 | BLOCK state+1 | BLOCK | -
2026-11-09 20:53:37 | 112733 | E | -1 | -1 | PASS c27981.50<vw28023.14 | PASS c27981.50 ema200 28014.08 | BLOCK  | PASS dlt-17 | PASS state-1 | BLOCK | -
2026-11-09 21:01:53 | 112738 | E | -1 | -1 | PASS c27989.75<vw28022.50 | PASS c27989.75 ema200 28013.46 | BLOCK  | PASS dlt-31 | PASS state-1 | BLOCK | -
2026-11-09 21:10:03 | 112741 | E | +1 | +1 | PASS c28022.75>vw28022.20 | PASS c28022.75 ema200 28013.49 | BLOCK  | PASS dlt22 | PASS state+1 | BLOCK | -
2026-11-09 21:41:07 | 112748 | E | -1 | -1 | PASS c27989.75<vw28021.90 | PASS c27989.75 ema200 28013.54 | BLOCK  | PASS dlt-41 | PASS state-1 | BLOCK | -
2026-11-09 21:48:43 | 112753 | E | +1 | +1 | PASS c28022.75>vw28021.41 | PASS c28022.75 ema200 28013.11 | BLOCK  | PASS dlt65 | PASS state+1 | BLOCK | -
2026-11-09 21:55:33 | 112756 | E | -1 | -1 | PASS c27989.75<vw28020.90 | PASS c27989.75 ema200 28012.66 | BLOCK  | PASS dlt-38 | BLOCK state+1 | BLOCK | -
2026-11-10 00:37:05 | 112817 | E | +1 | +1 | PASS c28022.75>vw27991.77 | PASS c28022.75 ema200 27980.97 | PASS  | PASS dlt38 | PASS state+1 | PASS | TAKEN
2026-11-10 01:13:57 | 112828 | E | -1 | -1 | PASS c27989.75<vw27994.30 | BLOCK c27989.75 ema200 27984.89 | BLOCK  | PASS dlt-12 | PASS state-1 | BLOCK | -
2026-11-10 01:30:14 | 112836 | E | -1 | -1 | PASS c27989.75<vw27994.38 | BLOCK c27989.75 ema200 27985.59 | BLOCK  | PASS dlt-7 | BLOCK state+1 | BLOCK | -
2026-11-10 01:35:41 | 112839 | E | -1 | -1 | PASS c27981.50<vw27994.42 | PASS c27981.50 ema200 27985.79 | BLOCK  | PASS dlt-17 | BLOCK state+1 | BLOCK | -
```

