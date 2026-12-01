# KO_PACK_13: RDO12: 100-contract DELTA bars (dlt_100, corrected scale), five-bar bar-delta run (both sides), no filter, wide 120 target / 15 stop, no time exit (EX-LINEUP2, 2026-12-01; research only, nothing on live/execution servers)

Status: CANDIDATE (not a build decision) from the redo of the Asia knock-out population on corrected-scale bars (EX_REDO.md section 6 row, EX_RDO2.md exact read of set TL3_HF_RDO12): a cell of the RDO1..30 list (chosen on P0..P2 tape from the Asia ladder population); exact engine all five periods positive: YES; both worst NQ quarters positive: NO (Aug-Oct 2023 -1,784, Jan-Mar 2025 9,334); in the EX_RDO2 seven-cell list of 'positive in all five periods AND both worst quarters': NO. 42-month exact: net 50,574, max DD 8,452, return/DD 6.0. Weak spots: (1) the exact engine captures much LESS than the tape: exact / tape P0 11,859 / 28,615 (x0.41; exact trades 273 of 346), P1 24,248 / 32,788 (x0.74), P2 5,606 / 9,635 (x0.58), P3 1,180 / 1,833, P4 3,901 / 3,475; 42 months 50,574 exact vs 77,717 tape (x0.65); EX_RDO2 lists this cell among those with P0 ratio < 0.5; the exact numbers are the ones to read; (2) it FAILS the worst-quarter test: Aug-Oct 2023 -1,784 (drawdown 5,601), Jan-Mar 2025 +9,334; positive in all five exact periods only, and P3 +1,180 (drawdown 8,452) and P4 +3,901 (drawdown 7,403) are thin (R/DD 0.14 / 0.53); (3) concentration: P1 alone is +24,248, 48% of the 42-month 50,574; P0 +11,859 on a 6,738 drawdown; (4) side balance: exact P0 longs +8,791 / shorts +3,067, P1 +14,234 / +10,014, P2 +8,198 / -2,591 (shorts lose in P2), 42 months +38,530 / +12,044 (76% long); (5) payoff shape: 120-point target ($2,400) against a 15-point stop ($300), 8 : 1: tape over all periods P0..P4 (1538 trades): win rate 27%, mean winner 1,020 $, mean loser -304 $ (net of fee); the income comes from rare large winners, so a few missed fills change a period; (6) siblings, NOT independent: this is the dlt_100 twin of KO_PACK_5 (BOTH19 = RDO21, time_m_7 bars, the same five-bar delta-run trigger, bracket 120 / 30: exact 42-month 92.1k) and of RDO11 (same row and trigger, bracket 60 / 15: exact 42-month 33.3k with P3 negative); three cells of one trigger family, so their agreement is one piece of evidence, not three; (7) (recency) the exact engine ends 2026-10-30; the tape estimator has 22 further trades 2026-10-31..11-13 with net -4,293 $ (longs -4,429, shorts +136), which is why the tape P0 row above differs from the exact-window tape figure quoted in these weak spots. Real 6-lot capacity (EX_LINEUP2_capacity.md, 42 of 42 months done): exact 6-lot net P0 / P1 / P2 / P3 / P4 = +39.5k / +95.5k / +32.1k / -10.3k / +3.4k; ALL +157.9k against 6 x the exact 1-lot ALL +303.4k: ratio real 6-lot / (6 x 1-lot) = 0.52; real max DD 54.9k vs 6 x 1-lot max DD 50.4k; worst week -20.7k vs -19.1k; mean lots per trade 5.21 / 1.00. Selected after seeing P0..P2 (in-sample for the pick; P3 / P4 and 2023 untouched). Not a build decision.

## Exact-engine record (set TL3_HF_RDO12_dlt_100, 1 lot, book MF1, fee $4.84/trade; 42 months 2023-04..2026-10 without 2025-11; exact runs end 2026-10-30) beside the tape estimator (to 2026-11-13)
| period | exact net $ / max DD $ / R/DD | tape trades | tape net $ | tape max DD $ | tape R/DD | tape longs net $ | tape shorts net $ |
|---|---|---|---|---|---|---|---|
| P0 | 11,859 / 6,738 / 1.8 | 368 | 24,323 | 8,709 | 2.79 | 7,876 | 16,446 |
| P1 | 24,248 / 4,210 / 5.8 | 260 | 36,947 | 5,991 | 6.17 | 24,289 | 12,659 |
| P2 | 5,606 / 4,199 / 1.3 | 237 | 14,419 | 5,452 | 2.64 | 18,528 | -4,109 |
| P3 | 1,180 / 8,452 / 0.1 | 211 | 1,833 | 7,256 | 0.25 | -3,022 | 4,856 |
| P4 | 3,901 / 7,403 / 0.5 | 173 | 3,475 | 7,587 | 0.46 | 5,005 | -1,529 |

Exact quarter columns (net $ / max DD $ / trades; the tape estimator in brackets): Aug-Oct 2023 -1,784 / 5,601 / 71 (tape -955, 71 trades); Jan-Mar 2025 9,334 / 2,672 / 87 (tape 9,491, 106 trades). 42 months exact 50,574 / 8,452 / 1305 trades (tape 77,717, 1472 trades).
Exact P0 longs / shorts net $: 8,791 / 3,067; P1 14,234 / 10,014; P2 8,198 / -2,591; 42 months 38,530 / 12,044. Exact/tape ratio P0 (same months, EX_RDO2 T3) 0.41; exact trades / tape trades P0 273 / 346. Periods: P0 2026-05-13..11-13 (exact to 10-30), P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12 (tape periods cut on the entry timestamp, so a boundary trade can differ from the EX_REDO table by one trade).
Sleeve value (EX_RDO2 T4, 1 lot, daily grid): alone L3M 472, L6M 17,116, 42m 50,574; added to the live Asia row: 42m 1,120,826 (live 1,070,252), Asia max DD 53,399 (live 51,117); added to the v47 joint: 42m 4,629,448, joint max DD 95,491 (live 98,342), L3M joint DD 55,808 (live 53,509). It does not replace AS-NR7 / RSI / PNF (EX_RDO2 T4).
Real 6-lot capacity (EX_LINEUP2_capacity.md, 42 of 42 months done): exact 6-lot net P0 / P1 / P2 / P3 / P4 = +39.5k / +95.5k / +32.1k / -10.3k / +3.4k; ALL +157.9k against 6 x the exact 1-lot ALL +303.4k: ratio real 6-lot / (6 x 1-lot) = 0.52; real max DD 54.9k vs 6 x 1-lot max DD 50.4k; worst week -20.7k vs -19.1k; mean lots per trade 5.21 / 1.00.

## Definitions
Cell: row `dlt_100`, base `LAD_barnative_delta_run_19764_both_WITH`, filter set `bare`, bracket `e_t120_s15_T0_cd5` (family e: target / stop in points as in the name, T0 = no time exit, cd5 = 5-bar cooldown).

## Bar row
* dlt_100: DELTA-threshold bars: a bar closes on the print that makes |cumulative signed volume (aggressor side x size)| >= 100 x s_vol contracts (s_vol = trailing 20-trade-date median daily volume / R0 from the CORRECTED stats table; 114-120 contracts of net delta on 2026-11-11..13); bars can close up or down; the bar's `dlt` is that signed sum; restart at every session / contract change with part = 1 for the unfinished bar. Code and observed |delta| per bar in the EX-LINEUP2 section below.

## Triggers (grid registry modules, code/th_grid/<module>.py, signal_fn(bars, params) -> (side, bar_idx, sig_ts); edge events, evaluated on bar i with bars <= i)
* base_19764: trig_barnative_delta | run | {"n": 5, "thr": 0.0} | mode both (WITH): five consecutive bars whose delta / volume has the same sign (> 0 long, < 0 short); signal on the bar completing the fifth.
## Filters (code/hf/hf_stack.build_words; all read AT THE SIGNAL BAR i close, causal, on the row's continuous bar series; long needs the condition true, short needs its mirror)
* bare: no indicator filter; only the row rules (part == 0, Asia session, cooldown 5 bars, one position).
## Tape-blocked signal rule and bracket (code/hf/hf_core.py walk_multi + block_acc, identical to gcore2.walk1 on 2,400 test trades)
* entry: market order stamped known_ts + 1 s, filled at the first print at/after it + measured slip (autopilot/BAR_SLIPPAGE_TABLE.csv, 2 lots, session x bar family: price rows 'rng', activity rows 'vol'); one position at a time per cell; a signal is skipped while a trade is open or within the cooldown: cd1 = no new entry on the bar in which the exit happened (entry bar index must exceed the exit bar), cd5 = 5 bars after the exit's bar; cap none.
* bracket: stop = first print at or through the stop level, exit print minus/plus 1 tick; target = first print one tick THROUGH the target level, exit at the level; T0 = no time exit, every trade flat at the session end (Asia 02:00 ET) at the last print -/+ 1 tick (bell); T<m> = time exit m minutes after the fill, first print after it.
* fee $4.84 per lot round trip (0.242 pt); points x $20.
* NOTE: in the exact engine the same events are injected through th_majorf/mf_inject (uw_inject style, native stop/target bracket, engine fills): the engine blocks while a position is open and applies its gates (taken ~60% of tape signals in the RV template).


## VECTORS (generated from the corrected bar row + tape by code/ex_lineup2/ko_pack5v.py (= code/ex_rdo2/ko_pack4v.py with bit 4/5 labels, family d bracket text and lb20 columns) on the tape-estimator trade list of the EX_REDO run; the module state functions and filter bits are the ones the stacked run used)
### Trigger as coded
- module `th_grid/trig_barnative_delta.py`, `signal_fn(b, par)`, par = {"n": 5, "thr": 0.0} with variant = `run`, mode `both`, side convention of this cell: WITH (as the module emits); base tag `LAD_barnative_delta_run_19764_both_WITH`
- module docstring:
```
trig_barnative_delta.py - W-GRIDB. bar delta/volume imbalance agreeing with price, run of same-sign delta bars, price-vs-cumulative-delta divergence at an n-bar extreme (fade). Implementation: triggers_b/ (registry.py). Contract: README_TRIGGER_CONTRACT.md.
```
- row `dlt_100`: 626033 bars
### Filters (mask M = 0 binary 0b0; a signal passes iff (word & M) == M; word = WL for long, WS for short)
- state is read at the SIGNAL BAR itself (index bar_idx = the bar whose closing print revealed the signal, known_ts); no look-ahead beyond that bar; part bars: only bars with part_ok & sess_ok & session code 0 (Asia) are eligible.
### Bracket / trade control (cell `e_t120_s15_T0_cd5`)
- family e: target 120 pt, stop 15 pt, time exit 0 min (0 = none; the session end 02:00 ET flat applies to every cell), cooldown 5 completed bars after an exit, one position at a time, 1 lot; entry = first print >= known_ts + 1 s + measured slip (hf_core walk), stop fills at the first print at/through the level, target needs a print 1 tick THROUGH (HF_TGT_OFF=1); fee $4.84 per lot.
### Counts
- signals of the base trigger in Asia eligible bars: 2227; PASS the filter mask: 2227; trades in the tape list: 1538
### Last 30 PASSING signals, then the last 30 BLOCKED signals (state of each required condition; TAKEN = a trade exists in the tape list for that bar, else cooldown / open position / session rule)
```
2026-10-29 21:02:42 bar 621845 side -1 o/h/l/c 28930.75/28931.25/28912.50/28917.25 dlt -105 vw 29055.98 ema100 29159.19 ema200 29277.88 ema500 29443.27 hi20p 29131.00 lo20p 28930.00 atr14 22.241 atr800 22.363 vr800 0.995 |  | PASS -
2026-10-29 21:22:10 bar 621855 side -1 o/h/l/c 28872.00/28886.50/28848.50/28849.50 dlt -105 vw 29024.36 ema100 29110.84 ema200 29241.25 ema500 29421.70 hi20p 29004.75 lo20p 28863.25 atr14 23.455 atr800 22.385 vr800 1.048 |  | PASS TAKEN
2026-10-29 21:36:33 bar 621861 side +1 o/h/l/c 28913.75/28922.25/28913.75/28922.25 dlt 107 vw 29008.40 ema100 29085.79 ema200 29220.72 ema500 29409.06 hi20p 28986.75 lo20p 28833.25 atr14 23.671 atr800 22.404 vr800 1.057 |  | PASS -
2026-10-29 22:09:22 bar 621870 side +1 o/h/l/c 28868.75/28873.50/28835.25/28861.00 dlt 113 vw 28984.55 ema100 29048.73 ema200 29189.77 ema500 29389.69 hi20p 28923.00 lo20p 28821.50 atr14 26.754 atr800 22.486 vr800 1.190 |  | PASS TAKEN
2026-10-29 23:29:19 bar 621880 side +1 o/h/l/c 28943.75/28953.50/28936.50/28953.50 dlt 120 vw 28967.21 ema100 29024.59 ema200 29163.63 ema500 29371.07 hi20p 28944.00 lo20p 28821.50 atr14 25.741 atr800 22.523 vr800 1.143 |  | PASS -
2026-10-30 00:12:21 bar 621894 side +1 o/h/l/c 28940.25/28951.25/28940.25/28950.00 dlt 111 vw 28964.75 ema100 29004.79 ema200 29134.87 ema500 29347.78 hi20p 28969.25 lo20p 28871.00 atr14 20.623 atr800 22.475 vr800 0.918 |  | PASS -
2026-11-05 18:12:17 bar 623005 side -1 o/h/l/c 26518.25/26540.75/26499.00/26499.00 dlt -112 vw 26596.37 ema100 26712.34 ema200 26812.91 ema500 27173.96 hi20p 26720.25 lo20p 26518.25 atr14 48.643 atr800 27.345 vr800 1.779 |  | PASS TAKEN
2026-11-05 18:19:16 bar 623011 side -1 o/h/l/c 26399.25/26404.75/26366.50/26366.50 dlt -112 vw 26544.52 ema100 26681.66 ema200 26791.31 ema500 27156.62 hi20p 26720.25 lo20p 26399.50 atr14 49.533 atr800 27.541 vr800 1.798 |  | PASS TAKEN
2026-11-05 19:03:56 bar 623030 side +1 o/h/l/c 26684.00/26721.25/26665.50/26717.00 dlt 119 vw 26559.15 ema100 26648.23 ema200 26753.63 ema500 27113.84 hi20p 26686.00 lo20p 26366.50 atr14 64.954 atr800 28.600 vr800 2.271 |  | PASS TAKEN
2026-11-05 20:07:50 bar 623060 side +1 o/h/l/c 26953.00/26981.00/26948.75/26981.00 dlt 112 vw 26711.56 ema100 26749.60 ema200 26783.24 ema500 27085.68 hi20p 26985.00 lo20p 26781.75 atr14 50.516 atr800 29.322 vr800 1.723 |  | PASS TAKEN
2026-11-05 20:47:31 bar 623067 side +1 o/h/l/c 26898.00/26958.25/26883.00/26958.25 dlt 112 vw 26748.26 ema100 26772.15 ema200 26792.62 ema500 27081.16 hi20p 26993.25 lo20p 26817.75 atr14 66.310 atr800 29.867 vr800 2.220 |  | PASS TAKEN
2026-11-05 21:17:19 bar 623076 side +1 o/h/l/c 27069.75/27072.25/27010.50/27059.00 dlt 113 vw 26777.43 ema100 26810.44 ema200 26810.79 ema500 27078.40 hi20p 27069.50 lo20p 26817.75 atr14 59.133 atr800 30.086 vr800 1.965 |  | PASS TAKEN
2026-11-05 22:25:03 bar 623088 side -1 o/h/l/c 27034.50/27048.75/26996.00/26996.00 dlt -112 vw 26833.25 ema100 26867.38 ema200 26841.04 ema500 27078.43 hi20p 27159.25 lo20p 26911.75 atr14 54.641 atr800 30.392 vr800 1.798 |  | PASS -
2026-11-06 01:15:59 bar 623106 side +1 o/h/l/c 26953.50/26959.25/26909.25/26940.50 dlt 112 vw 26864.42 ema100 26897.17 ema200 26861.68 ema500 27070.66 hi20p 27087.00 lo20p 26903.00 atr14 57.042 atr800 31.025 vr800 1.839 |  | PASS TAKEN
2026-11-08 18:40:40 bar 623574 side -1 o/h/l/c 27065.50/27067.25/27000.25/27000.25 dlt -117 vw 27059.19 ema100 27107.00 ema200 27127.98 ema500 27142.72 hi20p 27199.00 lo20p 26816.00 atr14 56.445 atr800 33.255 vr800 1.697 |  | PASS TAKEN
2026-11-08 19:57:06 bar 623595 side +1 o/h/l/c 27033.25/27100.75/27018.25/27099.25 dlt 117 vw 27016.90 ema100 27066.10 ema200 27101.29 ema500 27130.14 hi20p 27058.00 lo20p 26882.25 atr14 60.528 atr800 34.043 vr800 1.778 |  | PASS TAKEN
2026-11-08 21:24:01 bar 623611 side +1 o/h/l/c 27240.00/27268.25/27223.00/27267.50 dlt 117 vw 27042.10 ema100 27072.77 ema200 27099.27 ema500 27127.41 hi20p 27241.00 lo20p 26882.25 atr14 59.709 atr800 34.557 vr800 1.728 |  | PASS TAKEN
2026-11-09 00:52:20 bar 623627 side -1 o/h/l/c 27136.00/27139.25/27098.00/27098.00 dlt -117 vw 27100.49 ema100 27111.98 ema200 27116.84 ema500 27133.11 hi20p 27319.00 lo20p 27105.75 atr14 48.480 atr800 34.708 vr800 1.397 |  | PASS TAKEN
2026-11-09 01:24:50 bar 623632 side +1 o/h/l/c 27110.00/27128.50/27072.25/27118.75 dlt 117 vw 27100.87 ema100 27112.05 ema200 27116.64 ema500 27132.71 hi20p 27319.00 lo20p 27084.25 atr14 45.617 atr800 34.728 vr800 1.314 |  | PASS -
2026-11-09 19:03:24 bar 624130 side +1 o/h/l/c 28085.75/28100.75/28079.25/28091.50 dlt 121 vw 28052.73 ema100 28036.34 ema200 27995.91 ema500 27799.31 hi20p 28091.75 lo20p 27972.00 atr14 24.641 atr800 29.377 vr800 0.839 |  | PASS TAKEN
2026-11-09 22:39:52 bar 624149 side -1 o/h/l/c 27926.25/27927.00/27907.75/27915.25 dlt -123 vw 28010.11 ema100 28022.16 ema200 27995.41 ema500 27813.55 hi20p 28109.00 lo20p 27925.00 atr14 35.242 atr800 29.642 vr800 1.189 |  | PASS TAKEN
2026-11-10 19:56:23 bar 624582 side +1 o/h/l/c 27995.50/28004.00/27981.25/28004.00 dlt 126 vw 27949.02 ema100 27832.19 ema200 27802.78 ema500 27802.99 hi20p 27996.75 lo20p 27847.50 atr14 27.999 atr800 30.329 vr800 0.923 |  | PASS TAKEN
2026-11-10 20:36:18 bar 624591 side +1 o/h/l/c 28063.00/28090.50/28050.25/28090.50 dlt 121 vw 27981.85 ema100 27864.94 ema200 27822.37 ema500 27811.01 hi20p 28064.75 lo20p 27918.00 atr14 31.680 atr800 30.384 vr800 1.043 |  | PASS TAKEN
2026-11-11 18:29:01 bar 625056 side +1 o/h/l/c 28220.00/28265.50/28188.00/28262.75 dlt 117 vw 28213.17 ema100 28443.23 ema200 28474.82 ema500 28365.02 hi20p 28482.00 lo20p 28131.75 atr14 43.687 atr800 26.373 vr800 1.656 |  | PASS TAKEN
2026-11-11 20:35:01 bar 625076 side +1 o/h/l/c 28279.00/28302.00/28277.25/28296.75 dlt 117 vw 28224.30 ema100 28374.54 ema200 28431.24 ema500 28354.96 hi20p 28296.75 lo20p 28166.00 atr14 40.402 atr800 26.752 vr800 1.510 |  | PASS TAKEN
2026-11-11 21:19:01 bar 625084 side +1 o/h/l/c 28335.50/28354.00/28335.50/28351.50 dlt 117 vw 28236.20 ema100 28365.49 ema200 28422.13 ema500 28353.62 hi20p 28336.50 lo20p 28166.00 atr14 34.587 atr800 26.779 vr800 1.292 |  | PASS TAKEN
2026-11-11 22:21:33 bar 625093 side -1 o/h/l/c 28277.00/28293.50/28268.00/28268.00 dlt -119 vw 28250.11 ema100 28355.02 ema200 28411.82 ema500 28351.82 hi20p 28368.75 lo20p 28209.50 atr14 32.110 atr800 26.833 vr800 1.197 |  | PASS TAKEN
2026-11-12 18:36:14 bar 625508 side +1 o/h/l/c 28507.75/28530.00/28505.00/28530.00 dlt 120 vw 28484.63 ema100 28411.13 ema200 28410.55 ema500 28375.69 hi20p 28507.75 lo20p 28375.25 atr14 27.852 atr800 28.032 vr800 0.994 |  | PASS TAKEN
2026-11-12 22:33:12 bar 625544 side -1 o/h/l/c 28400.00/28400.50/28389.00/28389.00 dlt -115 vw 28514.95 ema100 28464.21 ema200 28443.07 ema500 28395.08 hi20p 28582.25 lo20p 28400.25 atr14 34.671 atr800 28.252 vr800 1.227 |  | PASS TAKEN
2026-11-13 00:31:45 bar 625559 side -1 o/h/l/c 28330.75/28331.50/28319.50/28327.75 dlt -116 vw 28475.95 ema100 28436.00 ema200 28430.97 ema500 28392.84 hi20p 28548.00 lo20p 28315.25 atr14 29.884 atr800 28.266 vr800 1.057 |  | PASS TAKEN
--- blocked ---
```
### 60 bars ending at the last PASS signal bar (2026-11-13 00:31:45): every intermediate value
```
bar | close ts ET | o | h | l | c | dlt | vw | ema100 | ema200 | ema500 | hi20p | lo20p | tr | atr14 | atr800 | vr800 | supertrend | macd | psar | adx_di | heikin | hma_turn | kama | ma_ema
625500 | 2026-11-12 16:42:29 | 28439.50 | 28450.50 | 28415.00 | 28415.00 | -118 | 28340.14 | 28402.92 | 28406.65 | 28373.06 | 28456.00 | 28336.50 | 35.50 | 27.551 | 28.032 | 0.983 | +1 +1 -1 -1 +1 +1 +1 +1
625501 | 2026-11-12 16:47:05 | 28414.75 | 28423.50 | 28395.75 | 28400.50 | -117 | 28340.23 | 28402.87 | 28406.59 | 28373.16 | 28456.00 | 28336.50 | 27.75 | 27.565 | 28.032 | 0.983 | +1 -1 -1 -1 +1 -1 +1 -1
625502 | 2026-11-12 16:52:14 | 28400.50 | 28408.75 | 28395.75 | 28404.75 | 118 | 28340.27 | 28402.91 | 28406.57 | 28373.29 | 28456.00 | 28336.50 | 13.00 | 26.525 | 28.013 | 0.947 | +1 -1 -1 -1 +1 -1 +1 +1
625503 | 2026-11-12 16:59:59 | 28405.00 | 28414.00 | 28399.75 | 28401.50 | -33 | 28340.35 | 28402.88 | 28406.52 | 28373.40 | 28456.00 | 28363.75 | 14.25 | 25.648 | 27.996 | 0.916 | +1 -1 -1 +1 -1 -1 +1 -1
625504 | 2026-11-12 18:02:01 | 28399.25 | 28439.25 | 28393.50 | 28439.00 | 117 | 28423.92 | 28403.59 | 28406.84 | 28373.67 | 28456.00 | 28373.00 | 45.75 | 27.084 | 28.018 | 0.967 | +1 -1 -1 +1 -1 -1 +1 +1
625505 | 2026-11-12 18:05:53 | 28439.50 | 28465.00 | 28422.50 | 28464.75 | 115 | 28440.72 | 28404.80 | 28407.42 | 28374.03 | 28456.00 | 28375.25 | 42.50 | 28.185 | 28.036 | 1.005 | +1 +1 +1 +1 -1 +1 +1 +1
625506 | 2026-11-12 18:30:07 | 28463.50 | 28501.75 | 28460.00 | 28501.75 | 116 | 28475.01 | 28406.72 | 28408.36 | 28374.54 | 28465.00 | 28375.25 | 41.75 | 29.154 | 28.053 | 1.039 | +1 +1 +1 +1 +1 +1 +1 +1
625507 | 2026-11-12 18:33:15 | 28502.00 | 28507.75 | 28493.75 | 28507.75 | 115 | 28479.52 | 28408.72 | 28409.35 | 28375.07 | 28501.75 | 28375.25 | 14.00 | 28.072 | 28.036 | 1.001 | +1 +1 +1 +1 +1 +1 +1 +1
625508 | 2026-11-12 18:36:14 | 28507.75 | 28530.00 | 28505.00 | 28530.00 | 120 | 28484.63 | 28411.13 | 28410.55 | 28375.69 | 28507.75 | 28375.25 | 25.00 | 27.852 | 28.032 | 0.994 | +1 +1 +1 +1 +1 +1 +1 +1
625509 | 2026-11-12 18:37:22 | 28530.25 | 28540.00 | 28525.25 | 28540.00 | 118 | 28488.14 | 28413.68 | 28411.83 | 28376.35 | 28530.00 | 28375.25 | 14.75 | 26.916 | 28.015 | 0.961 | +1 +1 +1 +1 +1 +1 +1 +1
625510 | 2026-11-12 18:42:04 | 28540.25 | 28573.75 | 28534.00 | 28573.25 | 117 | 28502.73 | 28416.84 | 28413.44 | 28377.13 | 28540.00 | 28375.75 | 39.75 | 27.833 | 28.030 | 0.993 | +1 +1 +1 +1 +1 +1 +1 +1
625511 | 2026-11-12 18:42:11 | 28573.25 | 28586.50 | 28570.75 | 28586.50 | 116 | 28504.42 | 28420.20 | 28415.16 | 28377.97 | 28573.75 | 28375.75 | 15.75 | 26.970 | 28.014 | 0.963 | +1 +1 +1 +1 +1 +1 +1 +1
625512 | 2026-11-12 18:43:27 | 28586.75 | 28607.75 | 28574.50 | 28574.50 | -118 | 28515.01 | 28423.25 | 28416.75 | 28378.75 | 28586.50 | 28375.75 | 33.25 | 27.419 | 28.021 | 0.978 | +1 +1 +1 +1 +1 +1 +1 +1
625513 | 2026-11-12 18:43:50 | 28574.50 | 28574.75 | 28560.25 | 28560.25 | -115 | 28516.38 | 28425.97 | 28418.18 | 28379.48 | 28607.75 | 28375.75 | 14.50 | 26.496 | 28.004 | 0.946 | +1 +1 +1 +1 +1 +1 +1 +1
625514 | 2026-11-12 18:44:58 | 28560.00 | 28573.00 | 28551.75 | 28562.50 | 115 | 28518.80 | 28428.67 | 28419.61 | 28380.21 | 28607.75 | 28375.75 | 21.25 | 26.121 | 27.996 | 0.933 | +1 +1 +1 +1 +1 +1 +1 +1
625515 | 2026-11-12 18:46:40 | 28562.25 | 28571.75 | 28547.00 | 28547.75 | -115 | 28520.32 | 28431.03 | 28420.89 | 28380.88 | 28607.75 | 28384.00 | 24.75 | 26.023 | 27.992 | 0.930 | +1 +1 +1 +1 -1 -1 +1 +1
625516 | 2026-11-12 18:49:02 | 28547.25 | 28550.00 | 28525.50 | 28525.50 | -115 | 28521.14 | 28432.90 | 28421.93 | 28381.45 | 28607.75 | 28384.00 | 24.50 | 25.914 | 27.987 | 0.926 | +1 +1 -1 +1 -1 -1 +1 +1
625517 | 2026-11-12 18:53:35 | 28525.00 | 28533.00 | 28512.50 | 28528.00 | 115 | 28521.41 | 28434.78 | 28422.98 | 28382.04 | 28607.75 | 28384.00 | 20.50 | 25.528 | 27.978 | 0.912 | +1 -1 -1 +1 -1 -1 +1 +1
625518 | 2026-11-12 19:00:04 | 28528.25 | 28563.25 | 28522.75 | 28563.25 | 117 | 28524.07 | 28437.33 | 28424.38 | 28382.76 | 28607.75 | 28384.00 | 40.50 | 26.597 | 27.994 | 0.950 | +1 -1 -1 +1 -1 -1 +1 +1
625519 | 2026-11-12 19:07:56 | 28563.50 | 28588.50 | 28549.75 | 28558.75 | -115 | 28530.13 | 28439.73 | 28425.72 | 28383.46 | 28607.75 | 28384.00 | 38.75 | 27.465 | 28.007 | 0.981 | +1 -1 -1 +1 -1 -1 +1 +1
625520 | 2026-11-12 19:15:12 | 28558.75 | 28590.50 | 28551.75 | 28590.50 | 115 | 28532.59 | 28442.72 | 28427.36 | 28384.29 | 28607.75 | 28393.50 | 38.75 | 28.271 | 28.020 | 1.009 | +1 -1 -1 +1 +1 +1 +1 +1
625521 | 2026-11-12 19:16:42 | 28590.50 | 28593.00 | 28573.75 | 28573.75 | -115 | 28533.86 | 28445.31 | 28428.81 | 28385.05 | 28607.75 | 28393.50 | 19.25 | 27.627 | 28.009 | 0.986 | +1 -1 +1 +1 +1 +1 +1 +1
625522 | 2026-11-12 19:18:30 | 28572.50 | 28576.50 | 28548.00 | 28548.00 | -115 | 28534.42 | 28447.34 | 28430.00 | 28385.70 | 28607.75 | 28393.50 | 28.50 | 27.689 | 28.010 | 0.989 | +1 -1 +1 +1 +1 +1 +1 +1
625523 | 2026-11-12 19:25:46 | 28547.75 | 28565.75 | 28524.00 | 28524.00 | -117 | 28534.64 | 28448.86 | 28430.93 | 28386.25 | 28607.75 | 28393.50 | 41.75 | 28.694 | 28.027 | 1.024 | +1 -1 +1 +1 +1 -1 -1 -1
625524 | 2026-11-12 19:35:49 | 28523.75 | 28530.50 | 28491.25 | 28491.25 | -116 | 28531.91 | 28449.70 | 28431.53 | 28386.67 | 28607.75 | 28393.50 | 39.25 | 29.448 | 28.041 | 1.050 | -1 -1 -1 -1 -1 -1 -1 -1
625525 | 2026-11-12 19:58:03 | 28491.00 | 28502.25 | 28453.00 | 28501.25 | 115 | 28525.30 | 28450.72 | 28432.23 | 28387.13 | 28607.75 | 28422.50 | 49.25 | 30.862 | 28.068 | 1.100 | -1 -1 -1 -1 -1 -1 -1 -1
625526 | 2026-11-12 20:00:50 | 28501.50 | 28503.75 | 28484.25 | 28484.25 | -115 | 28524.71 | 28451.39 | 28432.74 | 28387.51 | 28607.75 | 28453.00 | 19.50 | 30.050 | 28.057 | 1.071 | -1 -1 -1 -1 -1 -1 -1 -1
625527 | 2026-11-12 20:04:32 | 28483.75 | 28493.75 | 28453.00 | 28453.00 | -115 | 28522.92 | 28451.42 | 28432.95 | 28387.78 | 28607.75 | 28453.00 | 40.75 | 30.815 | 28.073 | 1.098 | -1 -1 -1 -1 -1 -1 -1 -1
625528 | 2026-11-12 20:10:28 | 28454.75 | 28486.00 | 28446.25 | 28486.00 | 115 | 28520.52 | 28452.10 | 28433.47 | 28388.17 | 28607.75 | 28453.00 | 39.75 | 31.453 | 28.088 | 1.120 | -1 -1 -1 -1 -1 -1 -1 -1
625529 | 2026-11-12 20:11:10 | 28486.75 | 28499.75 | 28480.50 | 28499.75 | 116 | 28520.29 | 28453.05 | 28434.13 | 28388.61 | 28607.75 | 28446.25 | 19.25 | 30.581 | 28.076 | 1.089 | -1 -1 -1 -1 -1 -1 -1 -1
625530 | 2026-11-12 20:14:59 | 28499.75 | 28515.00 | 28469.75 | 28515.00 | 115 | 28519.62 | 28454.27 | 28434.94 | 28389.12 | 28607.75 | 28446.25 | 45.25 | 31.629 | 28.098 | 1.126 | -1 -1 -1 -1 -1 -1 -1 +1
625531 | 2026-11-12 20:21:06 | 28515.00 | 28560.25 | 28505.25 | 28560.25 | 115 | 28520.78 | 28456.37 | 28436.18 | 28389.80 | 28607.75 | 28446.25 | 55.00 | 33.298 | 28.132 | 1.184 | -1 -1 +1 +1 +1 +1 +1 +1
625532 | 2026-11-12 20:29:38 | 28559.75 | 28572.00 | 28533.25 | 28533.25 | -115 | 28522.04 | 28457.89 | 28437.15 | 28390.37 | 28607.75 | 28446.25 | 38.75 | 33.688 | 28.145 | 1.197 | -1 -1 +1 +1 +1 +1 +1 +1
625533 | 2026-11-12 20:46:03 | 28533.25 | 28570.00 | 28529.25 | 28554.50 | 115 | 28524.10 | 28459.81 | 28438.32 | 28391.03 | 28593.00 | 28446.25 | 40.75 | 34.192 | 28.161 | 1.214 | -1 -1 +1 +1 +1 +1 +1 +1
625534 | 2026-11-12 20:51:24 | 28554.75 | 28573.25 | 28550.75 | 28571.00 | 115 | 28524.99 | 28462.01 | 28439.64 | 28391.75 | 28593.00 | 28446.25 | 22.50 | 33.357 | 28.154 | 1.185 | +1 +1 +1 +1 +1 +1 +1 +1
625535 | 2026-11-12 21:07:21 | 28570.50 | 28582.25 | 28554.25 | 28555.00 | -116 | 28527.05 | 28463.85 | 28440.79 | 28392.40 | 28593.00 | 28446.25 | 28.00 | 32.974 | 28.153 | 1.171 | +1 +1 +1 +1 +1 +1 +1 +1
625536 | 2026-11-12 21:11:40 | 28556.00 | 28567.75 | 28543.25 | 28543.25 | -116 | 28527.54 | 28465.42 | 28441.81 | 28393.00 | 28593.00 | 28446.25 | 24.50 | 32.369 | 28.149 | 1.150 | +1 +1 +1 +1 +1 +1 +1 +1
625537 | 2026-11-12 21:15:03 | 28543.00 | 28563.75 | 28518.75 | 28520.00 | -115 | 28527.68 | 28466.50 | 28442.58 | 28393.51 | 28593.00 | 28446.25 | 45.00 | 33.271 | 28.170 | 1.181 | +1 -1 +1 +1 +1 +1 -1 -1
625538 | 2026-11-12 21:25:03 | 28520.75 | 28529.25 | 28497.50 | 28497.50 | -115 | 28526.94 | 28467.12 | 28443.13 | 28393.92 | 28593.00 | 28446.25 | 31.75 | 33.163 | 28.174 | 1.177 | +1 -1 +1 +1 -1 -1 -1 -1
625539 | 2026-11-12 21:28:00 | 28497.25 | 28508.00 | 28484.25 | 28508.00 | 148 | 28526.46 | 28467.93 | 28443.78 | 28394.38 | 28593.00 | 28446.25 | 23.75 | 32.490 | 28.169 | 1.153 | +1 -1 -1 +1 -1 -1 -1 -1
625540 | 2026-11-12 21:51:31 | 28507.75 | 28548.00 | 28482.50 | 28482.50 | -115 | 28525.02 | 28468.22 | 28444.16 | 28394.73 | 28593.00 | 28446.25 | 65.50 | 34.848 | 28.215 | 1.235 | +1 -1 -1 +1 -1 -1 -1 -1
625541 | 2026-11-12 22:11:19 | 28484.50 | 28510.75 | 28455.25 | 28457.25 | -115 | 28522.19 | 28468.00 | 28444.29 | 28394.98 | 28593.00 | 28446.25 | 55.50 | 36.323 | 28.250 | 1.286 | -1 -1 -1 +1 -1 -1 -1 -1
625542 | 2026-11-12 22:23:10 | 28457.00 | 28467.50 | 28420.25 | 28420.25 | -115 | 28518.60 | 28467.05 | 28444.05 | 28395.08 | 28582.25 | 28446.25 | 47.25 | 37.104 | 28.273 | 1.312 | -1 -1 -1 +1 -1 -1 -1 -1
625543 | 2026-11-12 22:32:55 | 28420.00 | 28428.25 | 28400.25 | 28400.25 | -139 | 28515.52 | 28465.73 | 28443.62 | 28395.10 | 28582.25 | 28420.25 | 28.00 | 36.454 | 28.273 | 1.289 | -1 -1 -1 +1 -1 -1 -1 -1
625544 | 2026-11-12 22:33:12 | 28400.00 | 28400.50 | 28389.00 | 28389.00 | -115 | 28514.95 | 28464.21 | 28443.07 | 28395.08 | 28582.25 | 28400.25 | 11.50 | 34.671 | 28.252 | 1.227 | -1 -1 -1 +1 -1 -1 -1 -1
625545 | 2026-11-12 22:37:31 | 28389.50 | 28417.00 | 28388.25 | 28398.00 | 115 | 28512.78 | 28462.90 | 28442.62 | 28395.09 | 28582.25 | 28389.00 | 28.75 | 34.248 | 28.253 | 1.212 | -1 -1 -1 +1 -1 -1 -1 -1
625546 | 2026-11-12 22:44:40 | 28398.25 | 28414.00 | 28384.25 | 28407.00 | 115 | 28510.60 | 28461.79 | 28442.27 | 28395.14 | 28582.25 | 28388.25 | 29.75 | 33.927 | 28.254 | 1.201 | -1 -1 -1 +1 -1 -1 -1 -1
625547 | 2026-11-12 22:51:11 | 28407.00 | 28418.00 | 28389.50 | 28389.75 | -115 | 28509.03 | 28460.37 | 28441.75 | 28395.11 | 28582.25 | 28384.25 | 28.50 | 33.539 | 28.255 | 1.187 | -1 -1 -1 +1 -1 -1 -1 -1
625548 | 2026-11-12 22:54:00 | 28389.50 | 28394.00 | 28363.00 | 28363.75 | -115 | 28507.40 | 28458.45 | 28440.97 | 28394.99 | 28582.25 | 28384.25 | 31.00 | 33.358 | 28.258 | 1.180 | -1 -1 -1 +1 -1 -1 -1 -1
625549 | 2026-11-12 23:00:01 | 28364.50 | 28374.25 | 28350.00 | 28350.00 | -115 | 28504.70 | 28456.30 | 28440.07 | 28394.81 | 28582.25 | 28363.00 | 24.25 | 32.707 | 28.253 | 1.158 | -1 -1 -1 +1 -1 -1 -1 -1
625550 | 2026-11-12 23:01:16 | 28350.50 | 28354.25 | 28330.00 | 28330.75 | -115 | 28503.40 | 28453.82 | 28438.98 | 28394.55 | 28582.25 | 28350.00 | 24.25 | 32.103 | 28.248 | 1.136 | -1 -1 -1 +1 -1 -1 -1 -1
625551 | 2026-11-12 23:04:15 | 28332.00 | 28357.75 | 28315.25 | 28356.25 | 116 | 28500.51 | 28451.89 | 28438.16 | 28394.40 | 28582.25 | 28330.00 | 42.50 | 32.846 | 28.266 | 1.162 | -1 -1 -1 +1 -1 -1 -1 -1
625552 | 2026-11-12 23:08:35 | 28356.25 | 28373.00 | 28331.50 | 28331.50 | -115 | 28497.72 | 28449.50 | 28437.09 | 28394.15 | 28582.25 | 28315.25 | 41.50 | 33.464 | 28.283 | 1.183 | -1 -1 -1 +1 -1 -1 -1 -1
625553 | 2026-11-12 23:15:43 | 28331.25 | 28357.50 | 28327.50 | 28357.50 | 115 | 28495.60 | 28447.68 | 28436.30 | 28394.00 | 28582.25 | 28315.25 | 30.00 | 33.217 | 28.285 | 1.174 | -1 -1 -1 +1 -1 -1 -1 -1
625554 | 2026-11-12 23:51:13 | 28357.75 | 28388.00 | 28339.50 | 28388.00 | 115 | 28486.96 | 28446.50 | 28435.82 | 28393.98 | 28582.25 | 28315.25 | 48.50 | 34.308 | 28.310 | 1.212 | -1 -1 +1 +1 -1 +1 -1 -1
625555 | 2026-11-13 00:19:24 | 28388.00 | 28399.50 | 28344.75 | 28344.75 | -115 | 28480.67 | 28444.48 | 28434.92 | 28393.78 | 28582.25 | 28315.25 | 54.75 | 35.768 | 28.343 | 1.262 | -1 -1 +1 +1 -1 +1 -1 -1
625556 | 2026-11-13 00:22:18 | 28344.75 | 28356.50 | 28341.25 | 28341.25 | -116 | 28479.77 | 28442.44 | 28433.98 | 28393.57 | 28567.75 | 28315.25 | 15.25 | 34.303 | 28.327 | 1.211 | -1 -1 +1 +1 -1 +1 -1 -1
625557 | 2026-11-13 00:27:20 | 28340.75 | 28347.75 | 28334.50 | 28337.50 | -115 | 28478.00 | 28440.36 | 28433.02 | 28393.35 | 28563.75 | 28315.25 | 13.25 | 32.799 | 28.308 | 1.159 | -1 -1 +1 +1 -1 +1 -1 -1
625558 | 2026-11-13 00:30:16 | 28337.25 | 28342.00 | 28330.75 | 28330.75 | -115 | 28477.21 | 28438.19 | 28432.01 | 28393.10 | 28548.00 | 28315.25 | 11.25 | 31.260 | 28.287 | 1.105 | -1 -1 +1 +1 -1 -1 -1 -1
625559 | 2026-11-13 00:31:45 | 28330.75 | 28331.50 | 28319.50 | 28327.75 | -116 | 28475.95 | 28436.00 | 28430.97 | 28392.84 | 28548.00 | 28315.25 | 12.00 | 29.884 | 28.266 | 1.057 | -1 -1 -1 +1 -1 -1 -1 -1
```

## EX-LINEUP2 CODE-LEVEL DEFINITIONS (format of KO_PACK_1..11; code/ex_lineup2/ko_pack5.py regenerates the appendix; every own recompute is asserted equal to the module output)
### EX-LINEUP2 appendix generated by code/ex_lineup2/ko_pack5.py (same pattern as code/ex_rdo2/ko_pack4.py and code/hf/ko_pack2.py, corrected-scale rows via redo_patch) (pack 205, row dlt_100, 626033 bars, row first bar 2023-04-02 18:00:11 ET, last bar 2026-11-13 16:59:59 ET; base LAD_barnative_delta_run_19764_both_WITH; filter set bare; mask 0)
- last PASS signal bar of this run = 625559 (2026-11-13 00:31:45 ET); base signals in eligible Asia bars 2227, pass 2227 (same counts as the pack above if equal to the Counts line)
#### Item A: trig_barnative_delta, variant run, {n 5, thr 0.0} as coded (run of 5 same-sign-delta bars)
```
# th_grid/trig_barnative_delta.py (verbatim, complete shim)
"""trig_barnative_delta.py - W-GRIDB. bar delta/volume imbalance agreeing with price, run of same-sign delta bars, price-vs-cumulative-delta divergence at an n-bar extreme (fade). Implementation: triggers_b/ (registry.py). Contract: README_TRIGGER_CONTRACT.md."""
import os, sys
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from triggers_b.registry import make
globals().update(make('barnative', 'delta'))
```
```
# triggers_b/registry.py make() and the delta spec (verbatim)
def make(fam, name):
    """attributes for a thin trig_<fam>_<name>.py module"""
    S = SPECS[(fam, name)]
    first = next(iter(S['grid'])); mid = S['grid'][first][len(S['grid'][first]) // 2]
    def signal_fn(bars, params):
        d = core.prep(bars); p = dict(params); v = p.pop('variant'); return core.out(S['fn'](d, v, p), d, lambda f: exits.attach(d, fam, name, v, p, f))
    attrs = dict(FAMILY=fam, NAME=name, DEFAULTS=dict(variant=first, **mid), GRID=S['grid'], GRID_AXES=S['axes'], DATA_NEED=S['need'], OWNER='W-GRIDB', NATIVE_NEEDS=S['nat'], DESC=S['desc'], signal_fn=signal_fn)
    attrs['bar_cols'] = exits.bar_cols_for(fam, name)
    if S['state'] is not None:
        def state_fn(bars, params):
            d = core.prep(bars); p = dict(params); v = p.pop('variant'); return S['state'](d, v, p)
        attrs['state_fn'] = state_fn
    return attrs
add('barnative', 'delta', {'imb': G(smooth=(1, 3, 5), thr=(0.1, 0.2, 0.3, 0.4)), 'run': G(n=(3, 4, 5, 6), thr=(0.0, 0.1)), 'div': G(len=(10, 20, 40, 80), thr=(0.0, 0.05, 0.1))}, ('smooth|n|len', 'thr'),
    impl_bn.delta_sig, lambda d, v, p: impl_bn.delta_state(d, p), need='tape', nat=('dlt', 'v'),
    desc='bar delta/volume imbalance agreeing with price, run of same-sign delta bars, price-vs-cumulative-delta divergence at an n-bar extreme (fade)')
```
```
# triggers_b/impl_bn.py _rsum, delta_sig; triggers_b/core.py prep, edge, out (verbatim)
def _rsum(x, s):
    cs = np.cumsum(x); out = cs.copy(); out[s:] = cs[s:] - cs[:-s]; out[:s - 1] = np.nan; return out
def delta_sig(d, variant, p):
    o, h, l, c, v, dl = d['o'], d['h'], d['l'], d['c'], d['v'], d['dlt']; n = len(c)
    with np.errstate(invalid='ignore', divide='ignore'):
        if variant == 'imb':
            s_ = int(p['smooth']); thr = float(p['thr']); sv = _rsum(v, s_); sd = _rsum(dl, s_); ratio = sd / sv
            o_s = np.r_[np.full(s_ - 1, np.nan), o[:n - s_ + 1]]
            return edge((ratio >= thr) & (c > o_s), (ratio <= -thr) & (c < o_s))
        if variant == 'run':
            N = int(p['n']); thr = float(p['thr']); ratio = dl / np.where(v > 0, v, np.nan)
            ps = (ratio > thr); ns = (ratio < -thr)
            cp = _rsum(ps.astype(float), N); cn = _rsum(ns.astype(float), N)
            return edge(cp >= N, cn >= N)
        if variant == 'div':
            L = int(p['len']); thr = float(p['thr']); sv = _rsum(v, L); sd = _rsum(dl, L)
            pmax = np.r_[np.nan, rmax(c, L)[:-1]]; pmin = np.r_[np.nan, rmin(c, L)[:-1]]
            return edge((c < pmin) & (sd >= thr * sv), (c > pmax) & (sd <= -thr * sv))
    raise ValueError(variant)
def prep(bars):
    """bars (iface DataFrame / dict) -> dict of numpy arrays: o h l c v dlt t_close sid day code spb n part iid? + 'elapsed' (sec since session start at bar close) + 'adj' (roll back-adjust, 0 if no iid) + 'fam'.
    iid (if the bar frame has it) -> additive back-adjustment at contract rolls so indicators do not see the roll gap (prices are shifted, signal timing is what matters)."""
    key = (id(bars), len(bars))
    if key in _cache and _cache[key][0] is bars: return _cache[key][1]
    d = iface.as_arrays(bars)
    if isinstance(bars, pd.DataFrame):
        from .loader import add_extras
        for k, v in add_extras(bars).items(): d[k] = v      # iid / footprint flags from the stored row when the frame lacks them (matched on sess_id, bidx)
    g = (lambda k: bars[k].to_numpy()) if isinstance(bars, pd.DataFrame) else (lambda k: np.asarray(bars[k]))
    cols = set(bars.columns) if isinstance(bars, pd.DataFrame) else set(bars.keys())
    n = len(d['c'])
    d['sid'] = np.asarray(d['sess_id'], np.int64); d['day'] = d['sid'] // 10; d['code'] = (d['sid'] % 10).astype(np.int64)
    tc = d['t_close']
    d['spb'] = g('spb').astype(np.float64) if 'spb' in cols else _spb(tc, d['sid'])
    d['n'] = g('n').astype(np.float64) if 'n' in cols else np.zeros(n)
    d['part'] = g('part').astype(np.int8) if 'part' in cols else np.zeros(n, np.int8)
    d['adj'] = np.zeros(n)
    if 'iid' in d:
        iid = d['iid']; r = np.flatnonzero(iid[1:] != iid[:-1]) + 1
        if len(r):
            adj = np.zeros(n)
            for k in r: adj[:k] += d['o'][k] - d['c'][k - 1]      # older bars shifted by each later roll gap
            for k in 'ohlc': d[k] = d[k] + adj
            d['adj'] = adj
    d['elapsed'] = (tc - _sess_start_ns(d['sid'])) / 1e9
    attrs = getattr(bars, 'attrs', {}) or {}
    d['fam'] = attrs.get('family', ''); d['has'] = cols
    from .loader import EXTRA
    d['ex'] = {k: d[k] for k in EXTRA if k in d}     # footprint flag columns when present
    if len(_cache) > 4: _cache.clear()
    _cache[key] = (bars, d)
    return d
def edge(cond_long, cond_short):
    """event = condition true now and false on the previous bar. Both true on one bar -> no signal."""
    n = len(cond_long); sig = np.zeros(n, np.int8)
    cl = cond_long & ~cond_short; cs = cond_short & ~cond_long
    pl = np.r_[False, cl[:-1]]; ps = np.r_[False, cs[:-1]]
    sig[cl & ~pl] = 1; sig[cs & ~ps] = -1
    return sig
def out(sig, d, extra=None):
    """sig int8 array -> iface frame (drops part==1 bars)."""
    sig = np.where(d['part'] == 1, 0, sig); sig[:1] = 0     # first bar has no previous state to form an edge
    idx = np.flatnonzero(sig)
    f = iface.out_frame(sig[idx], idx, d['t_close'])
    return extra(f) if extra is not None else f
```
- Generator assert passed: own run-length event list (first bar where the last 5 bars all have delta/volume > 0, or all < 0) equals the module's `signal_fn` on all 626033 bars (39527 events, 19450 long / 20077 short over the whole row; 2227 in eligible Asia bars).
- Logic: ratio_i = bar delta_i / bar volume_i, where delta = sum of side x size over the bar's prints (side = aggressor, + buy) and volume = contracts of the bar (`dlt` and `v` columns of the corrected row; bars with volume 0 give NaN, which counts as neither sign). With thr = 0.0 the condition is the SIGN of the bar delta: ps_i = (ratio_i > 0.0), ns_i = (ratio_i < -0.0). cp_i = number of True in ps over the last n = 5 bars INCLUDING bar i (`_rsum`; the first 4 bars are NaN -> False). Long condition = (cp_i >= 5), short = (cn_i >= 5); event = `edge()` = the condition is true now and was false on the previous bar, i.e. exactly the bar on which the run reaches length 5 (a run of 6, 7, ... bars does NOT fire again; a run broken by any zero or opposite-sign bar and rebuilt to 5 fires again). Both sides true on one bar is impossible. `out()` zeroes part = 1 bars and bar 0.
- Session / roll behaviour: the run counter is NOT reset at session boundaries or contract changes (the rolling sum runs over the whole row). Among the 2227 Asia-eligible events, 124 complete a run whose first bar belongs to an EARLIER session instance (so the first Asia bars of a session can fire from deltas printed before 18:00 ET); over the whole row 1055 of 39527. Prices are not used by the trigger at all (only the sign of the bar delta), so roll adjustment is irrelevant; the `exits.attach` columns (inval_px, leg_pts, opp_px) that signal_fn adds are not used by the tape / exact runs (bar_idx and side only).
#### Item B: dlt_100 delta-threshold bar builder as coded (th_bars/kernels.py k_cum mode 1 + build_month.py), on the corrected scale
```
# th_bars/kernels.py _emit, k_cum; build_month.py scales() and the dlt lines of build() (verbatim)
@njit(cache=True)
def _emit(out,nb,key,bidx,o,h,l,c,vol,n,dlt,t0,t1,kn,iid,part):
    out[nb,0]=key;out[nb,1]=bidx;out[nb,2]=o;out[nb,3]=h;out[nb,4]=l;out[nb,5]=c;out[nb,6]=vol;out[nb,7]=n;out[nb,8]=dlt
    out[nb,9]=t0;out[nb,10]=t1;out[nb,11]=kn;out[nb,12]=iid;out[nb,13]=part
@njit(cache=True)
def k_cum(ts,px,sz,side,iid,key,metric,thr,mode,cap):
    """threshold bars: mode 0 cum(metric)>=thr ; mode 1 |cum(side*metric)|>=thr. The closing trade belongs to the closing bar (no split)."""
    nn=len(ts); out=np.zeros((cap,NC),np.int64); nb=0; opn=False; bidx=0
    o=h=l=c=0; vol=0; n=0; dlt=0; t0=0; cum=0.0
    for i in range(nn):
        if i>0 and (key[i]!=key[i-1] or iid[i]!=iid[i-1]):
            if opn:
                _emit(out,nb,key[i-1],bidx,o,h,l,c,vol,n,dlt,t0,ts[i-1],ts[i-1],iid[i-1],1); nb+=1
            opn=False; bidx=0
        if not opn:
            opn=True; o=px[i];h=px[i];l=px[i];vol=0;n=0;dlt=0;t0=ts[i];cum=0.0
        p=px[i]
        if p>h: h=p
        if p<l: l=p
        c=p; vol+=sz[i]; n+=1; dlt+=side[i]*sz[i]
        if mode==0: cum+=metric[i]
        else: cum+=side[i]*metric[i]
        if (mode==0 and cum>=thr[i]) or (mode==1 and abs(cum)>=thr[i]):
            _emit(out,nb,key[i],bidx,o,h,l,c,vol,n,dlt,t0,ts[i],ts[i],iid[i],0); nb+=1; bidx+=1; opn=False
    if opn:
        _emit(out,nb,key[nn-1],bidx,o,h,l,c,vol,n,dlt,t0,ts[nn-1],ts[nn-1],iid[nn-1],1); nb+=1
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
    key=td*10+code; sc=scales(); ix=np.searchsorted(sc['td'],td); ix=np.minimum(ix,len(sc['td'])-1)
    nn=len(ts); cap=nn//4+2000
    S={c:sc['s_'+c][ix] for c in ('vol','n','dol','rng')}
    if want('dlt'):
        for p in GRID['dlt']: save(f'dlt_{p}',k_cum(ts,px,sz,side,iid,key,sz.astype(float),p*S['vol'],1,cap))
```
- dlt_100 = bars that close on the print that makes |cumulative (side x size)| >= 100 x s_vol CONTRACTS of net aggressor volume since the bar opened (mode 1: cum += side x size; the bar can close up OR down, and it can take long to close in a balanced tape). s_vol per trade date from the CORRECTED table (see below). The closing print belongs to the closing bar and the bar's `dlt` column is exactly that signed sum (|dlt| >= threshold on every full bar); known at that print; restart at every session / contract change with the unfinished bar flagged part = 1 (never a signal bar).
```
td | 20-row trailing median of daily volume (corrected table EX_SCALEFIX_stats_day_fixed.csv) | s_vol = median / R0 | threshold = 100 * s_vol contracts of |cumulative signed volume| | observed row | observed |bar delta| of full bars (all sessions of the td)
20261111 | 735327.0 | 1.204068 | 120.407 | bars 476; part=1 bars 6 | |bar delta| min/median/max 121/121/213
20261112 | 712468.5 | 1.166639 | 116.664 | bars 460; part=1 bars 6 | |bar delta| min/median/max 117/117/242
20261113 | 696728.0 | 1.140864 | 114.086 | bars 529; part=1 bars 6 | |bar delta| min/median/max 115/115/149
```
- reference constant R0 = 610702.0 = median of the first 60 rows of the table (td 20230403..20230623); s(td) = median(x over the PRIOR 20 table rows that are > 0; needs >= 5 of them else R0) / R0 (build_month.scales(), shown above, fed from the corrected table). Assert passed: |bar delta| >= threshold on every full bar of the three dates.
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:00:11 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar (bare cell: every eligible signal passes). ratio = delta / volume; run+ / run- = number of consecutive bars ending at this bar with ratio > 0 / < 0 (an event is the bar where the count first equals 5)
```
bar | close ts ET | sess_id | part | o | h | l | c | v | dlt | ratio | ps | ns | run+ | run- | LONG | SHORT | base_signal (after part/bar-0 rule)
625500 | 2026-11-12 16:42:29 | 202611125 | 0 | 28439.50 | 28450.50 | 28415.00 | 28415.00 | 880 | -118 | -0.1341 | 0 | 1 | 0 | 1 | 0 | 0 | 0
625501 | 2026-11-12 16:47:05 | 202611125 | 0 | 28414.75 | 28423.50 | 28395.75 | 28400.50 | 997 | -117 | -0.1174 | 0 | 1 | 0 | 2 | 0 | 0 | 0
625502 | 2026-11-12 16:52:14 | 202611125 | 0 | 28400.50 | 28408.75 | 28395.75 | 28404.75 | 434 | 118 | 0.2719 | 1 | 0 | 1 | 0 | 0 | 0 | 0
625503 | 2026-11-12 16:59:59 | 202611125 | 1 | 28405.00 | 28414.00 | 28399.75 | 28401.50 | 857 | -33 | -0.0385 | 0 | 1 | 0 | 1 | 0 | 0 | 0
625504 | 2026-11-12 18:02:01 | 202611130 | 0 | 28399.25 | 28439.25 | 28393.50 | 28439.00 | 439 | 117 | 0.2665 | 1 | 0 | 1 | 0 | 0 | 0 | 0
625505 | 2026-11-12 18:05:53 | 202611130 | 0 | 28439.50 | 28465.00 | 28422.50 | 28464.75 | 735 | 115 | 0.1565 | 1 | 0 | 2 | 0 | 0 | 0 | 0
625506 | 2026-11-12 18:30:07 | 202611130 | 0 | 28463.50 | 28501.75 | 28460.00 | 28501.75 | 3138 | 116 | 0.0370 | 1 | 0 | 3 | 0 | 0 | 0 | 0
625507 | 2026-11-12 18:33:15 | 202611130 | 0 | 28502.00 | 28507.75 | 28493.75 | 28507.75 | 827 | 115 | 0.1391 | 1 | 0 | 4 | 0 | 0 | 0 | 0
625508 | 2026-11-12 18:36:14 | 202611130 | 0 | 28507.75 | 28530.00 | 28505.00 | 28530.00 | 708 | 120 | 0.1695 | 1 | 0 | 5 | 0 | 1 | 0 | 1
625509 | 2026-11-12 18:37:22 | 202611130 | 0 | 28530.25 | 28540.00 | 28525.25 | 28540.00 | 438 | 118 | 0.2694 | 1 | 0 | 6 | 0 | 0 | 0 | 0
625510 | 2026-11-12 18:42:04 | 202611130 | 0 | 28540.25 | 28573.75 | 28534.00 | 28573.25 | 1591 | 117 | 0.0735 | 1 | 0 | 7 | 0 | 0 | 0 | 0
625511 | 2026-11-12 18:42:11 | 202611130 | 0 | 28573.25 | 28586.50 | 28570.75 | 28586.50 | 174 | 116 | 0.6667 | 1 | 0 | 8 | 0 | 0 | 0 | 0
625512 | 2026-11-12 18:43:27 | 202611130 | 0 | 28586.75 | 28607.75 | 28574.50 | 28574.50 | 1208 | -118 | -0.0977 | 0 | 1 | 0 | 1 | 0 | 0 | 0
625513 | 2026-11-12 18:43:50 | 202611130 | 0 | 28574.50 | 28574.75 | 28560.25 | 28560.25 | 259 | -115 | -0.4440 | 0 | 1 | 0 | 2 | 0 | 0 | 0
625514 | 2026-11-12 18:44:58 | 202611130 | 0 | 28560.00 | 28573.00 | 28551.75 | 28562.50 | 529 | 115 | 0.2174 | 1 | 0 | 1 | 0 | 0 | 0 | 0
625515 | 2026-11-12 18:46:40 | 202611130 | 0 | 28562.25 | 28571.75 | 28547.00 | 28547.75 | 435 | -115 | -0.2644 | 0 | 1 | 0 | 1 | 0 | 0 | 0
625516 | 2026-11-12 18:49:02 | 202611130 | 0 | 28547.25 | 28550.00 | 28525.50 | 28525.50 | 687 | -115 | -0.1674 | 0 | 1 | 0 | 2 | 0 | 0 | 0
625517 | 2026-11-12 18:53:35 | 202611130 | 0 | 28525.00 | 28533.00 | 28512.50 | 28528.00 | 973 | 115 | 0.1182 | 1 | 0 | 1 | 0 | 0 | 0 | 0
625518 | 2026-11-12 19:00:04 | 202611130 | 0 | 28528.25 | 28563.25 | 28522.75 | 28563.25 | 1255 | 117 | 0.0932 | 1 | 0 | 2 | 0 | 0 | 0 | 0
625519 | 2026-11-12 19:07:56 | 202611130 | 0 | 28563.50 | 28588.50 | 28549.75 | 28558.75 | 2287 | -115 | -0.0503 | 0 | 1 | 0 | 1 | 0 | 0 | 0
625520 | 2026-11-12 19:15:12 | 202611130 | 0 | 28558.75 | 28590.50 | 28551.75 | 28590.50 | 857 | 115 | 0.1342 | 1 | 0 | 1 | 0 | 0 | 0 | 0
625521 | 2026-11-12 19:16:42 | 202611130 | 0 | 28590.50 | 28593.00 | 28573.75 | 28573.75 | 453 | -115 | -0.2539 | 0 | 1 | 0 | 1 | 0 | 0 | 0
625522 | 2026-11-12 19:18:30 | 202611130 | 0 | 28572.50 | 28576.50 | 28548.00 | 28548.00 | 415 | -115 | -0.2771 | 0 | 1 | 0 | 2 | 0 | 0 | 0
625523 | 2026-11-12 19:25:46 | 202611130 | 0 | 28547.75 | 28565.75 | 28524.00 | 28524.00 | 1159 | -117 | -0.1009 | 0 | 1 | 0 | 3 | 0 | 0 | 0
625524 | 2026-11-12 19:35:49 | 202611130 | 0 | 28523.75 | 28530.50 | 28491.25 | 28491.25 | 1836 | -116 | -0.0632 | 0 | 1 | 0 | 4 | 0 | 0 | 0
625525 | 2026-11-12 19:58:03 | 202611130 | 0 | 28491.00 | 28502.25 | 28453.00 | 28501.25 | 3389 | 115 | 0.0339 | 1 | 0 | 1 | 0 | 0 | 0 | 0
625526 | 2026-11-12 20:00:50 | 202611130 | 0 | 28501.50 | 28503.75 | 28484.25 | 28484.25 | 415 | -115 | -0.2771 | 0 | 1 | 0 | 1 | 0 | 0 | 0
625527 | 2026-11-12 20:04:32 | 202611130 | 0 | 28483.75 | 28493.75 | 28453.00 | 28453.00 | 769 | -115 | -0.1495 | 0 | 1 | 0 | 2 | 0 | 0 | 0
625528 | 2026-11-12 20:10:28 | 202611130 | 0 | 28454.75 | 28486.00 | 28446.25 | 28486.00 | 1255 | 115 | 0.0916 | 1 | 0 | 1 | 0 | 0 | 0 | 0
625529 | 2026-11-12 20:11:10 | 202611130 | 0 | 28486.75 | 28499.75 | 28480.50 | 28499.75 | 228 | 116 | 0.5088 | 1 | 0 | 2 | 0 | 0 | 0 | 0
625530 | 2026-11-12 20:14:59 | 202611130 | 0 | 28499.75 | 28515.00 | 28469.75 | 28515.00 | 889 | 115 | 0.1294 | 1 | 0 | 3 | 0 | 0 | 0 | 0
625531 | 2026-11-12 20:21:06 | 202611130 | 0 | 28515.00 | 28560.25 | 28505.25 | 28560.25 | 1489 | 115 | 0.0772 | 1 | 0 | 4 | 0 | 0 | 0 | 0
625532 | 2026-11-12 20:29:38 | 202611130 | 0 | 28559.75 | 28572.00 | 28533.25 | 28533.25 | 1513 | -115 | -0.0760 | 0 | 1 | 0 | 1 | 0 | 0 | 0
625533 | 2026-11-12 20:46:03 | 202611130 | 0 | 28533.25 | 28570.00 | 28529.25 | 28554.50 | 2305 | 115 | 0.0499 | 1 | 0 | 1 | 0 | 0 | 0 | 0
625534 | 2026-11-12 20:51:24 | 202611130 | 0 | 28554.75 | 28573.25 | 28550.75 | 28571.00 | 721 | 115 | 0.1595 | 1 | 0 | 2 | 0 | 0 | 0 | 0
625535 | 2026-11-12 21:07:21 | 202611130 | 0 | 28570.50 | 28582.25 | 28554.25 | 28555.00 | 1872 | -116 | -0.0620 | 0 | 1 | 0 | 1 | 0 | 0 | 0
625536 | 2026-11-12 21:11:40 | 202611130 | 0 | 28556.00 | 28567.75 | 28543.25 | 28543.25 | 728 | -116 | -0.1593 | 0 | 1 | 0 | 2 | 0 | 0 | 0
625537 | 2026-11-12 21:15:03 | 202611130 | 0 | 28543.00 | 28563.75 | 28518.75 | 28520.00 | 781 | -115 | -0.1472 | 0 | 1 | 0 | 3 | 0 | 0 | 0
625538 | 2026-11-12 21:25:03 | 202611130 | 0 | 28520.75 | 28529.25 | 28497.50 | 28497.50 | 1455 | -115 | -0.0790 | 0 | 1 | 0 | 4 | 0 | 0 | 0
625539 | 2026-11-12 21:28:00 | 202611130 | 0 | 28497.25 | 28508.00 | 28484.25 | 28508.00 | 698 | 148 | 0.2120 | 1 | 0 | 1 | 0 | 0 | 0 | 0
625540 | 2026-11-12 21:51:31 | 202611130 | 0 | 28507.75 | 28548.00 | 28482.50 | 28482.50 | 2701 | -115 | -0.0426 | 0 | 1 | 0 | 1 | 0 | 0 | 0
625541 | 2026-11-12 22:11:19 | 202611130 | 0 | 28484.50 | 28510.75 | 28455.25 | 28457.25 | 2465 | -115 | -0.0467 | 0 | 1 | 0 | 2 | 0 | 0 | 0
625542 | 2026-11-12 22:23:10 | 202611130 | 0 | 28457.00 | 28467.50 | 28420.25 | 28420.25 | 1913 | -115 | -0.0601 | 0 | 1 | 0 | 3 | 0 | 0 | 0
625543 | 2026-11-12 22:32:55 | 202611130 | 0 | 28420.00 | 28428.25 | 28400.25 | 28400.25 | 1337 | -139 | -0.1040 | 0 | 1 | 0 | 4 | 0 | 0 | 0
625544 | 2026-11-12 22:33:12 | 202611130 | 0 | 28400.00 | 28400.50 | 28389.00 | 28389.00 | 221 | -115 | -0.5204 | 0 | 1 | 0 | 5 | 0 | 1 | -1
625545 | 2026-11-12 22:37:31 | 202611130 | 0 | 28389.50 | 28417.00 | 28388.25 | 28398.00 | 925 | 115 | 0.1243 | 1 | 0 | 1 | 0 | 0 | 0 | 0
625546 | 2026-11-12 22:44:40 | 202611130 | 0 | 28398.25 | 28414.00 | 28384.25 | 28407.00 | 973 | 115 | 0.1182 | 1 | 0 | 2 | 0 | 0 | 0 | 0
625547 | 2026-11-12 22:51:11 | 202611130 | 0 | 28407.00 | 28418.00 | 28389.50 | 28389.75 | 705 | -115 | -0.1631 | 0 | 1 | 0 | 1 | 0 | 0 | 0
625548 | 2026-11-12 22:54:00 | 202611130 | 0 | 28389.50 | 28394.00 | 28363.00 | 28363.75 | 611 | -115 | -0.1882 | 0 | 1 | 0 | 2 | 0 | 0 | 0
625549 | 2026-11-12 23:00:01 | 202611130 | 0 | 28364.50 | 28374.25 | 28350.00 | 28350.00 | 935 | -115 | -0.1230 | 0 | 1 | 0 | 3 | 0 | 0 | 0
625550 | 2026-11-12 23:01:16 | 202611130 | 0 | 28350.50 | 28354.25 | 28330.00 | 28330.75 | 405 | -115 | -0.2840 | 0 | 1 | 0 | 4 | 0 | 0 | 0
625551 | 2026-11-12 23:04:15 | 202611130 | 0 | 28332.00 | 28357.75 | 28315.25 | 28356.25 | 958 | 116 | 0.1211 | 1 | 0 | 1 | 0 | 0 | 0 | 0
625552 | 2026-11-12 23:08:35 | 202611130 | 0 | 28356.25 | 28373.00 | 28331.50 | 28331.50 | 973 | -115 | -0.1182 | 0 | 1 | 0 | 1 | 0 | 0 | 0
625553 | 2026-11-12 23:15:43 | 202611130 | 0 | 28331.25 | 28357.50 | 28327.50 | 28357.50 | 773 | 115 | 0.1488 | 1 | 0 | 1 | 0 | 0 | 0 | 0
625554 | 2026-11-12 23:51:13 | 202611130 | 0 | 28357.75 | 28388.00 | 28339.50 | 28388.00 | 4111 | 115 | 0.0280 | 1 | 0 | 2 | 0 | 0 | 0 | 0
625555 | 2026-11-13 00:19:24 | 202611130 | 0 | 28388.00 | 28399.50 | 28344.75 | 28344.75 | 3149 | -115 | -0.0365 | 0 | 1 | 0 | 1 | 0 | 0 | 0
625556 | 2026-11-13 00:22:18 | 202611130 | 0 | 28344.75 | 28356.50 | 28341.25 | 28341.25 | 418 | -116 | -0.2775 | 0 | 1 | 0 | 2 | 0 | 0 | 0
625557 | 2026-11-13 00:27:20 | 202611130 | 0 | 28340.75 | 28347.75 | 28334.50 | 28337.50 | 803 | -115 | -0.1432 | 0 | 1 | 0 | 3 | 0 | 0 | 0
625558 | 2026-11-13 00:30:16 | 202611130 | 0 | 28337.25 | 28342.00 | 28330.75 | 28330.75 | 349 | -115 | -0.3295 | 0 | 1 | 0 | 4 | 0 | 0 | 0
625559 | 2026-11-13 00:31:45 | 202611130 | 0 | 28330.75 | 28331.50 | 28319.50 | 28327.75 | 534 | -116 | -0.2172 | 0 | 1 | 0 | 5 | 0 | 1 | -1
```


## EX-PACKS 21:40Z 2050Z: EXACT-SPLIT BUILDER for dlt_100 (delta bars, EX_RM finding A) - the rule in code form
Bar closes when |cumulative signed volume| reaches D = 100 x s_vol(td) contracts (mode 1 of k_split: a buyer print adds +take, a seller print -take, `need = ceil(thr - cum)` for a buy print and `ceil(thr + cum)` for a sell print; an unclassified print never closes a bar); the crossing print is SPLIT as below, the remainder opens the next bar at the same price with the cumulative delta reset to 0 and carrying its own signed remainder; known time and resets as below.
#### Builder code and rule
```
# code/ex_rm/split_build.py (verbatim): prints(), k_split(), the row table and build()
def prints(ts, px, sz, side, iid, key, mode):
    n = len(ts); same = np.r_[False, (key[1:] == key[:-1]) & (iid[1:] == iid[:-1]) & (px[1:] == px[:-1]) & (side[1:] == side[:-1])]
    if mode == 'T': same[:] = False
    s = np.flatnonzero(~same); e = np.r_[s[1:], n] - 1
    sz2 = np.add.reduceat(sz.astype(np.int64), s)
    nxt = np.r_[ts[s[1:]], ts[-1]]; lastin = np.r_[(key[s[1:]] != key[s[:-1]]) | (iid[s[1:]] != iid[s[:-1]]), True]
    known = np.where(lastin, ts[e], nxt)
    return ts[s], known, px[s], sz2, side[s], iid[s], key[s], s
@njit(cache=True)
def k_split(t0s, kts, px, sz, side, iid, key, unit, thr, mode, cap):
    nn = len(px); out = np.zeros((cap, NC), np.int64); nb = 0; opn = False; bidx = 0
    o = h = l = c = 0; vol = 0; n = 0; dlt = 0; t0 = 0; cum = 0.0
    for i in range(nn):
        if i > 0 and (key[i] != key[i-1] or iid[i] != iid[i-1]):
            if opn:
                _emit(out, nb, key[i-1], bidx, o, h, l, c, vol, n, dlt, t0, kts[i-1], kts[i-1], iid[i-1], 1); nb += 1
            opn = False; bidx = 0; cum = 0.0
        rem = sz[i]; p = px[i]; s = side[i]; first = True
        while rem > 0:
            if not opn:
                opn = True; o = p; h = p; l = p; vol = 0; n = 0; dlt = 0; t0 = t0s[i]; cum = 0.0
            if mode == 0: need = int(np.ceil((thr[i] - cum) / unit[i] - 1e-9))
            else:
                if s > 0: need = int(np.ceil(thr[i] - cum - 1e-9))
                elif s < 0: need = int(np.ceil(thr[i] + cum - 1e-9))
                else: need = rem + 1
            if need < 1: need = 1
            take = need if rem >= need else rem
            if p > h: h = p
            if p < l: l = p
            c = p; vol += take; n += 1; dlt += s * take
            if mode == 0: cum += unit[i] * take
            else: cum += s * take
            rem -= take
            if take == need:
                _emit(out, nb, key[i], bidx, o, h, l, c, vol, n, dlt, t0, kts[i], kts[i], iid[i], 0); nb += 1; bidx += 1; opn = False; cum = 0.0
    if opn:
        _emit(out, nb, key[nn-1], bidx, o, h, l, c, vol, n, dlt, t0, kts[nn-1], kts[nn-1], iid[nn-1], 1); nb += 1
    return out[:nb]
    t, td, code = r; key = td * 10 + code; ts = t.ts.values; px = t.px.values.astype(np.int64); sz = t.sz.values.astype(np.int64); sd = t.side.values.astype(np.int64); iid = t.iid.values.astype(np.int64)
def build(ym):
    r = BM.month_trades(ym)
    if r is None: return
    t, td, code = r; key = td * 10 + code; ts = t.ts.values; px = t.px.values.astype(np.int64); sz = t.sz.values.astype(np.int64); sd = t.side.values.astype(np.int64); iid = t.iid.values.astype(np.int64)
    sc = BM.scales()
    for conv in CONVS:
        t0s, kts, p2, s2, d2, i2, k2, ix0 = prints(ts, px, sz, sd, iid, key, conv)
        tdp = td[ix0]; ix = np.minimum(np.searchsorted(sc['td'], tdp), len(sc['td']) - 1); codep = code[ix0]
        svol = np.zeros(len(p2))
        for cd in range(6):
            m = codep == cd; svol[m] = sc['sess_vol'][cd][ix[m]]
        for nm, fam, P in ROWS:
            if SEL and nm not in SEL: continue
            unit = np.ones(len(p2)); mode = 0
            if fam == 'vol': thr = P * sc['s_vol'][ix]
            elif fam == 'vsess': thr = np.maximum(svol / P, 1.0)
            elif fam == 'dlt': thr = P * sc['s_vol'][ix]; mode = 1
            else: thr = P * 300000.0 * sc['s_dol'][ix]; unit = p2 * 5.0
            thr = thr * JIT
            o = k_split(t0s, kts, p2, s2, d2, i2, k2, unit, thr, mode, len(p2) + 10)
            df = BM.finish(o, nm)
            if df is None: continue
            d = '%s/x%s%s/%s/' % (OUT, conv, ('' if JIT == 1 else 'j%g' % JIT), nm); os.makedirs(d, exist_ok=True); df.to_parquet(d + ym + '.parquet', compression='zstd', index=False)
    print('built', ym, flush=True)
```
- Rule in words (all from the code above): (1) PRINT = D8 run merge: consecutive records with the same price AND the same aggressor side, no time condition, never across a session (sess_id) or contract change; size summed; the merged print's ts = FIRST record; its KNOWN time = the first record of the NEXT print (last print of a session = its own last record). (2) THRESHOLD per print = max(sess_vol(td, session code) / 50, 1.0) contracts, sess_vol = median of the previous 20 corrected stats_sess volumes of THAT session code (>= 5 positive, else nearest valid, bfill/ffill); N_eff = ceil(threshold - 1e-9) contracts remaining. (3) CROSSING PRINT IS SPLIT: need = ceil(thr - cum); if the print's remaining size >= need, take = need: the bar closes with `take` contracts of this print at THIS print's price (high/low/close include that price, delta += side x take, vol += take, n += 1), the REMAINDER (rem - take) opens the NEXT bar at the SAME price and side (o = h = l = p, delta = side x remainder carried into the next bar) and the loop repeats if the remainder alone crosses again; so every full bar holds exactly N_eff contracts. (4) Known time of a closing bar = the known time of the print that carried the closing contracts (xR: the first record of the next print; xT = raw T records: the record's own ts). (5) Resets: cum, open bar and bidx reset at every session or contract change; the unfinished last bar of the session is emitted with part = 1 (known at its last print, never a signal bar). (6) Scale: thresholds change only at the trading-date roll (18:00 ET), from the corrected tables.


## SPEC 1732Z (RDO12-exact-split; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Dates 2026-11-06 and 2026-11-10, dlt_100 rows EXACT-SPLIT run-merged (xR).

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `dlt_100`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s15_T0_cd5`: target 120 pt, stop 15 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 8 eligible Asia signals listed (the date has 31 base signals in all sessions; the other 23 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-11-05 18:12:17 | 45995 | E | -1 | -1 |  | PASS | TAKEN
2026-11-05 18:19:14 | 46001 | E | -1 | -1 |  | PASS | TAKEN
2026-11-05 19:03:34 | 46020 | E | +1 | +1 |  | PASS | TAKEN
2026-11-05 20:07:50 | 46057 | E | +1 | +1 |  | PASS | TAKEN
2026-11-05 20:54:56 | 46071 | E | +1 | +1 |  | PASS | TAKEN
2026-11-05 21:18:04 | 46078 | E | +1 | +1 |  | PASS | TAKEN
2026-11-05 22:24:44 | 46092 | E | -1 | -1 |  | PASS | -
2026-11-06 01:18:18 | 46112 | E | +1 | +1 |  | PASS | TAKEN
```
##### trading date 20261110: 3 eligible Asia signals listed (the date has 24 base signals in all sessions; the other 21 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-11-09 19:04:38 | 47170 | E | +1 | +1 |  | PASS | TAKEN
2026-11-09 20:40:15 | 47188 | E | +1 | +1 |  | PASS | TAKEN
2026-11-09 22:40:24 | 47197 | E | -1 | -1 |  | PASS | TAKEN
```

