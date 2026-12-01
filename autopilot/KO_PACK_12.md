# KO_PACK_12: RDO25: session-volume bars (vsess_30, ~30 per Asia session, corrected scale), momentum vote 3-of-5 (both sides), no filter, bracket 20 target / 60 stop, no time exit (EX-LINEUP2, 2026-12-01; research only, nothing on live/execution servers)

Status: CANDIDATE (not a build decision) from the redo of the Asia knock-out population on corrected-scale bars (EX_REDO.md section 6 row, EX_RDO2.md exact read of set TL3_HF_RDO25): a cell of the RDO1..30 list (chosen on P0..P2 tape from the Asia ladder population); exact engine all five periods positive: YES; both worst NQ quarters positive: YES (Aug-Oct 2023 2,912, Jan-Mar 2025 1,020); in the EX_RDO2 seven-cell list of 'positive in all five periods AND both worst quarters': yes. 42-month exact: net 70,811, max DD 10,570, return/DD 6.7. Weak spots: (1) the exact engine and the tape disagree in both directions by period: exact / tape P0 23,292 / 17,396 (x1.34, exact trades 295 of 300), P1 7,098 / 8,393 (x0.85), P2 7,860 / 7,319 (x1.07), P3 9,408 / 12,395 (x0.76), P4 11,828 / 13,221 (x0.89); the 42-month totals agree (70,811 exact vs 70,832 tape) but the P0 strength is partly an exact-engine effect (the tape alone would say 17,396); (2) the risk-adjusted quality is uneven: R/DD P0 4.3, P1 0.7 (7,098 on a 10,074 drawdown), P2 0.7 (7,860 on 10,570), P3 1.2, P4 1.4; the 42-month drawdown 10,570 equals the P2 drawdown; (3) the worst quarters are positive but thin: Aug-Oct 2023 +2,912 (drawdown 5,232), Jan-Mar 2025 +1,020 (drawdown 7,916, i.e. the quarter nearly sat at zero after a 7,916 dip); (4) side balance: exact P0 longs +12,325 / shorts +10,967, P1 +4,651 / +2,447, P2 +11,127 / -3,268 (shorts lose in P2), 42 months +55,726 / +15,085, so 79% of the 42-month income is long; (5) payoff shape: 20-point target ($400) against a 60-point stop ($1,200): tape over all periods P0..P4 (1858 trades): win rate 70%, mean winner 371 $, mean loser -754 $ (net of fee); one stop costs three targets, so the cell needs a high hit rate and a run of stops is what the 10,570 drawdown is made of; (6) sibling cells: the base trigger appears only once in the RDO1..30 list (this cell), so there is no sibling confirmation inside the list and no bracket neighbours were examined in this order; the trigger fires often (3,631 eligible Asia signals, 1858 tape trades over five periods), so the count is not the issue; (7) (recency) the exact engine ends 2026-10-30; the tape estimator has 14 further trades 2026-10-31..11-13 with net -2,519 $ (longs -853, shorts -1,665), which is why the tape P0 row above differs from the exact-window tape figure quoted in these weak spots. Real 6-lot capacity (EX_LINEUP2_capacity.md, 42 of 42 months done): exact 6-lot net P0 / P1 / P2 / P3 / P4 = +82.5k / +40.5k / +30.3k / +40.3k / +45.1k; ALL +291.0k against 6 x the exact 1-lot ALL +424.9k: ratio real 6-lot / (6 x 1-lot) = 0.68; real max DD 55.9k vs 6 x 1-lot max DD 61.0k; worst week -26.3k vs -31.2k; mean lots per trade 5.32 / 1.00. Selected after seeing P0..P2 (in-sample for the pick; P3 / P4 and 2023 untouched). Not a build decision.

## Exact-engine record (set TL3_HF_RDO25_vsess_30, 1 lot, book MF1, fee $4.84/trade; 42 months 2023-04..2026-10 without 2025-11; exact runs end 2026-10-30) beside the tape estimator (to 2026-11-13)
| period | exact net $ / max DD $ / R/DD | tape trades | tape net $ | tape max DD $ | tape R/DD | tape longs net $ | tape shorts net $ |
|---|---|---|---|---|---|---|---|
| P0 | 23,292 / 5,391 / 4.3 | 314 | 14,878 | 5,669 | 2.62 | 8,903 | 5,975 |
| P1 | 7,098 / 10,074 / 0.7 | 297 | 7,833 | 8,425 | 0.93 | 5,280 | 2,553 |
| P2 | 7,860 / 10,570 / 0.7 | 268 | 10,114 | 9,969 | 1.01 | 14,399 | -4,285 |
| P3 | 9,408 / 7,916 / 1.2 | 303 | 12,395 | 8,480 | 1.46 | 11,540 | 855 |
| P4 | 11,828 / 8,457 / 1.4 | 240 | 13,221 | 8,324 | 1.59 | 4,408 | 8,813 |

Exact quarter columns (net $ / max DD $ / trades; the tape estimator in brackets): Aug-Oct 2023 2,912 / 5,232 / 107 (tape 3,443, 107 trades); Jan-Mar 2025 1,020 / 7,916 / 156 (tape 736, 156 trades). 42 months exact 70,811 / 10,570 / 1786 trades (tape 70,832, 1795 trades).
Exact P0 longs / shorts net $: 12,325 / 10,967; P1 4,651 / 2,447; P2 11,127 / -3,268; 42 months 55,726 / 15,085. Exact/tape ratio P0 (same months, EX_RDO2 T3) 1.34; exact trades / tape trades P0 295 / 300. Periods: P0 2026-05-13..11-13 (exact to 10-30), P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12 (tape periods cut on the entry timestamp, so a boundary trade can differ from the EX_REDO table by one trade).
Sleeve value (EX_RDO2 T4, 1 lot, daily grid): alone L3M 20,065, L6M 22,155, 42m 70,811; added to the live Asia row: 42m 1,141,063 (live 1,070,252), Asia max DD 50,608 (live 51,117); added to the v47 joint: 42m 4,649,686, joint max DD 97,955 (live 98,342), L3M joint DD 52,728 (live 53,509). It does not replace AS-NR7 / RSI / PNF (EX_RDO2 T4).
Real 6-lot capacity (EX_LINEUP2_capacity.md, 42 of 42 months done): exact 6-lot net P0 / P1 / P2 / P3 / P4 = +82.5k / +40.5k / +30.3k / +40.3k / +45.1k; ALL +291.0k against 6 x the exact 1-lot ALL +424.9k: ratio real 6-lot / (6 x 1-lot) = 0.68; real max DD 55.9k vs 6 x 1-lot max DD 61.0k; worst week -26.3k vs -31.2k; mean lots per trade 5.32 / 1.00.

## Definitions
Cell: row `vsess_30`, base `LAD_momentum_mvote_v3of5_76438_both_WITH`, filter set `bare`, bracket `e_t20_s60_T0_cd5` (family e: target / stop in points as in the name, T0 = no time exit, cd5 = 5-bar cooldown).

## Bar row
* vsess_30: SESSION-VOLUME bars: threshold = max(S / 30, 1) CONTRACTS where S = the trailing 20-trade-date median of the volume of the same session type (Asia, code 0) from the CORRECTED stats_sess table, i.e. about 30 bars per Asia session (~2,880 contracts per bar on 2026-11-11..13: min / median / max 2,880 / 2,880 / 2,882, 2,880 / 2,880 / 2,912, 2,839 / 2,839 / 2,842). A bar closes on the print that makes its cumulative volume >= the threshold (the closing print belongs to the bar), known at that print; restart at every session / contract change with the unfinished bar flagged part = 1 (never a signal bar). Code and the observed volumes in the EX-LINEUP2 section below.

## Triggers (grid registry modules, code/th_grid/<module>.py, signal_fn(bars, params) -> (side, bar_idx, sig_ts); edge events, evaluated on bar i with bars <= i)
* base_76438: trig_momentum_mvote | v3of5 | {"scale": 0.25, "thr": 0.25} | mode both (WITH): momentum vote of five z-scores (C_i - C_(i-L)) / (sigma120 x sqrt(L)) at L = 4 / 8 / 15 / 30 / 60 bars (base 15/30/60/120/240 x 0.25), vote +-1 at |z| >= 0.25; signal = first bar on which the net vote reaches +3 (long) / -3 (short) from below.
## Filters (code/hf/hf_stack.build_words; all read AT THE SIGNAL BAR i close, causal, on the row's continuous bar series; long needs the condition true, short needs its mirror)
* bare: no indicator filter; only the row rules (part == 0, Asia session, cooldown 5 bars, one position).
## Tape-blocked signal rule and bracket (code/hf/hf_core.py walk_multi + block_acc, identical to gcore2.walk1 on 2,400 test trades)
* entry: market order stamped known_ts + 1 s, filled at the first print at/after it + measured slip (autopilot/BAR_SLIPPAGE_TABLE.csv, 2 lots, session x bar family: price rows 'rng', activity rows 'vol'); one position at a time per cell; a signal is skipped while a trade is open or within the cooldown: cd1 = no new entry on the bar in which the exit happened (entry bar index must exceed the exit bar), cd5 = 5 bars after the exit's bar; cap none.
* bracket: stop = first print at or through the stop level, exit print minus/plus 1 tick; target = first print one tick THROUGH the target level, exit at the level; T0 = no time exit, every trade flat at the session end (Asia 02:00 ET) at the last print -/+ 1 tick (bell); T<m> = time exit m minutes after the fill, first print after it.
* fee $4.84 per lot round trip (0.242 pt); points x $20.
* NOTE: in the exact engine the same events are injected through th_majorf/mf_inject (uw_inject style, native stop/target bracket, engine fills): the engine blocks while a position is open and applies its gates (taken ~60% of tape signals in the RV template).


## VECTORS (generated from the corrected bar row + tape by code/ex_lineup2/ko_pack5v.py (= code/ex_rdo2/ko_pack4v.py with bit 4/5 labels, family d bracket text and lb20 columns) on the tape-estimator trade list of the EX_REDO run; the module state functions and filter bits are the ones the stacked run used)
### Trigger as coded
- module `th_grid/trig_momentum_mvote.py`, `signal_fn(b, par)`, par = {"scale": 0.25, "thr": 0.25} with variant = `v3of5`, mode `both`, side convention of this cell: WITH (as the module emits); base tag `LAD_momentum_mvote_v3of5_76438_both_WITH`
- module docstring:
```
Momentum vote (M7 generalised). For lookbacks b*scale (base 15,30,60,120,240 bars; on 'activity' native = clock minutes): z=(C[i]-C[i-L])/(sigma*sqrt(L)),
sigma = sample std of last max(L,120) close diffs; vote +1 z>=thr, -1 z<=-thr; event when net count first reaches +/-votes. Variants v4of5 (live), v3of5, v5of5. Axes scale x thr.
```
- row `vsess_30`: 183293 bars
### Filters (mask M = 0 binary 0b0; a signal passes iff (word & M) == M; word = WL for long, WS for short)
- state is read at the SIGNAL BAR itself (index bar_idx = the bar whose closing print revealed the signal, known_ts); no look-ahead beyond that bar; part bars: only bars with part_ok & sess_ok & session code 0 (Asia) are eligible.
### Bracket / trade control (cell `e_t20_s60_T0_cd5`)
- family e: target 20 pt, stop 60 pt, time exit 0 min (0 = none; the session end 02:00 ET flat applies to every cell), cooldown 5 completed bars after an exit, one position at a time, 1 lot; entry = first print >= known_ts + 1 s + measured slip (hf_core walk), stop fills at the first print at/through the level, target needs a print 1 tick THROUGH (HF_TGT_OFF=1); fee $4.84 per lot.
### Counts
- signals of the base trigger in Asia eligible bars: 3631; PASS the filter mask: 3631; trades in the tape list: 1858
### Last 30 PASSING signals, then the last 30 BLOCKED signals (state of each required condition; TAKEN = a trade exists in the tape list for that bar, else cooldown / open position / session rule)
```
2026-10-28 18:21:19 bar 181337 side -1 o/h/l/c 29718.75/29742.00/29685.00/29695.75 dlt 27 vw 29721.44 ema100 29847.96 ema200 29852.44 ema500 29726.36 hi20p 29794.25 lo20p 29674.25 atr14 32.224 atr800 33.872 vr800 0.951 |  | PASS TAKEN
2026-10-28 19:33:26 bar 181345 side -1 o/h/l/c 29693.25/29693.75/29631.00/29640.25 dlt -211 vw 29684.61 ema100 29821.64 ema200 29838.39 ema500 29724.57 hi20p 29794.25 lo20p 29616.50 atr14 39.667 atr800 34.020 vr800 1.166 |  | PASS TAKEN
2026-10-28 21:23:49 bar 181357 side -1 o/h/l/c 29708.25/29714.25/29670.00/29675.00 dlt -166 vw 29692.38 ema100 29796.37 ema200 29823.03 ema500 29723.52 hi20p 29768.50 lo20p 29613.75 atr14 48.350 atr800 34.330 vr800 1.408 |  | PASS TAKEN
2026-10-28 23:19:02 bar 181370 side -1 o/h/l/c 29554.25/29564.75/29518.25/29528.25 dlt -134 vw 29645.29 ema100 29741.25 ema200 29790.58 ema500 29715.11 hi20p 29768.50 lo20p 29482.50 atr14 48.552 atr800 34.561 vr800 1.405 |  | PASS TAKEN
2026-10-29 01:08:00 bar 181378 side +1 o/h/l/c 29642.00/29695.25/29632.75/29691.25 dlt 203 vw 29636.56 ema100 29721.10 ema200 29776.24 ema500 29711.59 hi20p 29694.00 lo20p 29482.50 atr14 47.971 atr800 34.682 vr800 1.383 |  | PASS TAKEN
2026-10-29 18:06:00 bar 181651 side -1 o/h/l/c 29180.00/29180.00/29112.50/29156.00 dlt -61 vw 29149.50 ema100 29259.60 ema200 29353.41 ema500 29500.32 hi20p 29280.00 lo20p 29194.50 atr14 26.228 atr800 34.508 vr800 0.760 |  | PASS TAKEN
2026-10-29 20:15:35 bar 181662 side -1 o/h/l/c 29112.25/29113.25/29070.00/29087.75 dlt -165 vw 29098.77 ema100 29226.95 ema200 29326.41 ema500 29482.83 hi20p 29239.00 lo20p 29030.25 atr14 36.418 atr800 34.652 vr800 1.051 |  | PASS TAKEN
2026-10-30 00:30:30 bar 181697 side +1 o/h/l/c 28986.25/29017.50/28983.50/29006.00 dlt 203 vw 28965.25 ema100 29071.13 ema200 29205.61 ema500 29408.98 hi20p 28986.75 lo20p 28821.50 atr14 39.670 atr800 34.952 vr800 1.135 |  | PASS TAKEN
2026-11-05 18:11:05 bar 182095 side -1 o/h/l/c 26654.75/26662.25/26505.00/26509.75 dlt -506 vw 26605.96 ema100 26805.61 ema200 27183.23 ema500 27963.76 hi20p 26720.25 lo20p 26583.00 atr14 50.701 atr800 40.290 vr800 1.258 |  | PASS TAKEN
2026-11-05 18:33:49 bar 182100 side -1 o/h/l/c 26636.50/26638.00/26506.75/26528.75 dlt -190 vw 26543.65 ema100 26778.82 ema200 27151.06 ema500 27935.24 hi20p 26720.25 lo20p 26366.50 atr14 78.805 atr800 40.916 vr800 1.926 |  | PASS -
2026-11-05 18:54:29 bar 182102 side -1 o/h/l/c 26558.75/26620.00/26514.25/26546.50 dlt -52 vw 26544.44 ema100 26769.95 ema200 27139.21 ema500 27924.22 hi20p 26717.00 lo20p 26366.50 atr14 82.998 atr800 41.087 vr800 2.020 |  | PASS TAKEN
2026-11-05 19:04:30 bar 182104 side +1 o/h/l/c 26645.75/26750.00/26621.25/26736.25 dlt 221 vw 26565.61 ema100 26766.83 ema200 27130.32 ema500 27914.39 hi20p 26717.00 lo20p 26366.50 atr14 89.466 atr800 41.309 vr800 2.166 |  | PASS -
2026-11-05 20:53:52 bar 182120 side +1 o/h/l/c 26885.25/26990.00/26874.25/26977.25 dlt 293 vw 26753.00 ema100 26799.86 ema200 27094.17 ema500 27850.56 hi20p 26993.25 lo20p 26465.50 atr14 93.916 atr800 42.375 vr800 2.216 |  | PASS TAKEN
2026-11-08 18:01:50 bar 182335 side -1 o/h/l/c 26878.50/26966.00/26816.00/26882.25 dlt 23 vw 26888.08 ema100 27122.93 ema200 27129.05 ema500 27435.43 hi20p 27126.00 lo20p 27059.25 atr14 45.365 atr800 46.325 vr800 0.979 |  | PASS TAKEN
2026-11-08 18:22:39 bar 182338 side +1 o/h/l/c 27118.00/27199.00/27103.00/27173.50 dlt 158 vw 27034.29 ema100 27122.15 ema200 27128.46 ema500 27431.53 hi20p 27150.00 lo20p 26816.00 atr14 67.123 atr800 46.745 vr800 1.436 |  | PASS -
2026-11-08 18:43:48 bar 182340 side -1 o/h/l/c 27103.50/27107.75/26993.25/26993.25 dlt -308 vw 27050.31 ema100 27119.25 ema200 27126.87 ema500 27428.48 hi20p 27199.00 lo20p 26816.00 atr14 72.157 atr800 46.886 vr800 1.539 |  | PASS -
2026-11-08 19:38:24 bar 182346 side -1 o/h/l/c 26987.75/27016.75/26882.25/26885.75 dlt -78 vw 27012.30 ema100 27102.65 ema200 27117.89 ema500 27417.67 hi20p 27199.00 lo20p 26816.00 atr14 81.859 atr800 47.270 vr800 1.732 |  | PASS TAKEN
2026-11-08 20:11:45 bar 182350 side +1 o/h/l/c 27118.75/27155.50/27076.75/27077.25 dlt -282 vw 27024.16 ema100 27100.08 ema200 27115.97 ema500 27412.13 hi20p 27199.00 lo20p 26816.00 atr14 84.650 atr800 47.504 vr800 1.782 |  | PASS -
2026-11-08 20:17:37 bar 182351 side -1 o/h/l/c 27077.00/27080.25/26928.75/26943.25 dlt 230 vw 27021.80 ema100 27096.97 ema200 27114.25 ema500 27410.26 hi20p 27199.00 lo20p 26816.00 atr14 89.425 atr800 47.634 vr800 1.877 |  | PASS -
2026-11-08 20:55:27 bar 182355 side +1 o/h/l/c 27104.75/27150.00/27101.25/27142.25 dlt -12 vw 27024.54 ema100 27093.72 ema200 27111.89 ema500 27404.60 hi20p 27199.00 lo20p 26816.00 atr14 86.352 atr800 47.783 vr800 1.807 |  | PASS TAKEN
2026-11-08 23:43:13 bar 182365 side +1 o/h/l/c 27207.25/27262.00/27206.25/27230.00 dlt 32 vw 27094.51 ema100 27120.54 ema200 27124.25 ema500 27398.22 hi20p 27319.00 lo20p 26882.25 atr14 74.085 atr800 47.993 vr800 1.544 |  | PASS TAKEN
2026-11-09 20:11:27 bar 182549 side -1 o/h/l/c 28036.00/28048.25/27970.00/27970.50 dlt -168 vw 28033.43 ema100 27904.23 ema200 27703.28 ema500 27562.25 hi20p 28109.00 lo20p 27969.00 atr14 39.394 atr800 47.451 vr800 0.830 |  | PASS TAKEN
2026-11-09 22:37:47 bar 182556 side -1 o/h/l/c 27970.00/27987.75/27918.00/27923.25 dlt -252 vw 28011.29 ema100 27914.86 ema200 27722.38 ema500 27573.95 hi20p 28109.00 lo20p 27931.25 atr14 49.031 atr800 47.588 vr800 1.030 |  | PASS TAKEN
2026-11-10 00:48:41 bar 182562 side +1 o/h/l/c 27999.75/28045.50/27989.00/28043.00 dlt 197 vw 27991.92 ema100 27919.82 ema200 27736.09 ema500 27583.04 hi20p 28109.00 lo20p 27869.00 atr14 52.143 atr800 47.661 vr800 1.094 |  | PASS TAKEN
2026-11-11 19:17:06 bar 182902 side -1 o/h/l/c 28261.50/28265.00/28166.00/28246.00 dlt -16 vw 28224.33 ema100 28398.32 ema200 28297.12 ema500 28037.47 hi20p 28480.00 lo20p 28131.75 atr14 58.424 atr800 46.932 vr800 1.245 |  | PASS TAKEN
2026-11-11 20:00:28 bar 182904 side -1 o/h/l/c 28229.25/28249.00/28194.00/28218.00 dlt -74 vw 28225.41 ema100 28391.47 ema200 28295.67 ema500 28038.95 hi20p 28480.00 lo20p 28131.75 atr14 57.339 atr800 46.941 vr800 1.222 |  | PASS -
2026-11-11 22:39:20 bar 182913 side -1 o/h/l/c 28267.75/28277.25/28224.00/28230.00 dlt -218 vw 28252.46 ema100 28375.07 ema200 28295.35 ema500 28047.90 hi20p 28368.75 lo20p 28131.75 atr14 58.444 atr800 47.088 vr800 1.241 |  | PASS TAKEN
2026-11-12 18:35:40 bar 183082 side +1 o/h/l/c 28465.50/28525.00/28462.50/28524.75 dlt 369 vw 28476.53 ema100 28371.20 ema200 28323.75 ema500 28171.31 hi20p 28488.00 lo20p 28375.75 atr14 33.605 atr800 47.570 vr800 0.706 |  | PASS TAKEN
2026-11-12 21:00:07 bar 183092 side +1 o/h/l/c 28532.50/28573.25/28532.25/28571.50 dlt 271 vw 28525.38 ema100 28400.86 ema200 28343.86 ema500 28185.58 hi20p 28607.75 lo20p 28384.00 atr14 48.130 atr800 47.766 vr800 1.008 |  | PASS TAKEN
2026-11-12 22:36:22 bar 183097 side -1 o/h/l/c 28450.25/28455.25/28388.50/28398.00 dlt -347 vw 28514.31 ema100 28408.17 ema200 28350.41 ema500 28191.39 hi20p 28607.75 lo20p 28393.50 atr14 55.689 atr800 47.919 vr800 1.162 |  | PASS -
--- blocked ---
```
### 60 bars ending at the last PASS signal bar (2026-11-12 22:36:22): every intermediate value
```
bar | close ts ET | o | h | l | c | dlt | vw | ema100 | ema200 | ema500 | hi20p | lo20p | tr | atr14 | atr800 | vr800 | supertrend | macd | psar | adx_di | heikin | hma_turn | kama | ma_ema
183038 | 2026-11-12 13:47:48 | 28525.00 | 28525.75 | 28440.75 | 28447.50 | -145 | 28329.55 | 28321.50 | 28279.55 | 28126.90 | 28652.25 | 28433.50 | 85.00 | 66.650 | 48.294 | 1.380 | +1 -1 -1 -1 -1 -1 +1 -1
183039 | 2026-11-12 13:53:17 | 28447.75 | 28447.75 | 28375.50 | 28390.00 | 35 | 28330.46 | 28322.85 | 28280.65 | 28127.95 | 28652.25 | 28433.50 | 72.25 | 67.050 | 48.324 | 1.388 | +1 -1 -1 -1 -1 -1 -1 -1
183040 | 2026-11-12 14:00:25 | 28390.00 | 28448.50 | 28383.75 | 28422.75 | -103 | 28331.53 | 28324.83 | 28282.06 | 28129.13 | 28652.25 | 28375.50 | 64.75 | 66.885 | 48.344 | 1.384 | +1 -1 -1 -1 -1 -1 -1 -1
183041 | 2026-11-12 14:05:37 | 28423.00 | 28428.50 | 28373.75 | 28400.75 | -184 | 28332.36 | 28326.33 | 28283.24 | 28130.21 | 28652.25 | 28375.50 | 54.75 | 66.019 | 48.352 | 1.365 | +1 -1 -1 -1 -1 -1 -1 -1
183042 | 2026-11-12 14:16:06 | 28400.50 | 28457.00 | 28400.00 | 28430.50 | 241 | 28333.51 | 28328.40 | 28284.71 | 28131.41 | 28652.25 | 28373.75 | 57.00 | 65.374 | 48.363 | 1.352 | +1 -1 -1 -1 -1 -1 +1 -1
183043 | 2026-11-12 14:27:57 | 28430.75 | 28466.50 | 28407.00 | 28422.50 | 365 | 28334.66 | 28330.26 | 28286.08 | 28132.57 | 28592.25 | 28373.75 | 59.50 | 64.955 | 48.377 | 1.343 | +1 -1 -1 -1 -1 -1 -1 -1
183044 | 2026-11-12 14:38:03 | 28422.00 | 28423.50 | 28370.00 | 28372.00 | -83 | 28335.28 | 28331.09 | 28286.94 | 28133.53 | 28575.00 | 28373.75 | 53.50 | 64.137 | 48.383 | 1.326 | +1 -1 -1 -1 -1 -1 -1 -1
183045 | 2026-11-12 14:49:47 | 28371.75 | 28389.00 | 28346.25 | 28371.50 | -137 | 28335.66 | 28331.89 | 28287.78 | 28134.48 | 28575.00 | 28370.00 | 42.75 | 62.609 | 48.376 | 1.294 | +1 -1 -1 -1 -1 -1 -1 -1
183046 | 2026-11-12 15:00:59 | 28371.25 | 28401.25 | 28351.00 | 28351.00 | -554 | 28336.03 | 28332.27 | 28288.41 | 28135.34 | 28575.00 | 28346.25 | 50.25 | 61.726 | 48.378 | 1.276 | -1 -1 -1 -1 -1 -1 -1 -1
183047 | 2026-11-12 15:10:21 | 28351.00 | 28381.25 | 28340.25 | 28355.50 | -291 | 28336.28 | 28332.73 | 28289.07 | 28136.22 | 28575.00 | 28346.25 | 41.00 | 60.246 | 48.369 | 1.246 | -1 -1 -1 -1 -1 -1 -1 -1
183048 | 2026-11-12 15:19:07 | 28354.50 | 28363.75 | 28311.50 | 28349.00 | -489 | 28336.34 | 28333.05 | 28289.67 | 28137.07 | 28575.00 | 28340.25 | 52.25 | 59.675 | 48.374 | 1.234 | -1 -1 -1 -1 -1 -1 -1 -1
183049 | 2026-11-12 15:27:43 | 28349.25 | 28392.00 | 28347.75 | 28354.25 | -572 | 28336.65 | 28333.47 | 28290.31 | 28137.94 | 28575.00 | 28311.50 | 44.25 | 58.573 | 48.369 | 1.211 | -1 -1 -1 -1 -1 -1 -1 -1
183050 | 2026-11-12 15:34:32 | 28354.00 | 28364.25 | 28302.00 | 28324.50 | -437 | 28336.58 | 28333.29 | 28290.65 | 28138.68 | 28575.00 | 28311.50 | 62.25 | 58.835 | 48.386 | 1.216 | -1 -1 -1 -1 -1 -1 -1 -1
183051 | 2026-11-12 15:45:04 | 28324.00 | 28367.00 | 28317.75 | 28347.50 | -223 | 28336.66 | 28333.57 | 28291.22 | 28139.52 | 28575.00 | 28302.00 | 49.25 | 58.151 | 48.387 | 1.202 | -1 -1 -1 -1 -1 -1 -1 -1
183052 | 2026-11-12 15:52:39 | 28347.75 | 28377.75 | 28341.00 | 28356.25 | -233 | 28336.89 | 28334.02 | 28291.87 | 28140.38 | 28575.00 | 28302.00 | 36.75 | 56.622 | 48.373 | 1.171 | -1 -1 +1 -1 -1 -1 -1 -1
183053 | 2026-11-12 15:57:29 | 28356.75 | 28383.50 | 28336.50 | 28375.50 | 121 | 28337.19 | 28334.84 | 28292.70 | 28141.32 | 28575.00 | 28302.00 | 47.00 | 55.935 | 48.371 | 1.156 | -1 -1 +1 -1 -1 +1 -1 -1
183054 | 2026-11-12 15:59:47 | 28375.75 | 28396.00 | 28373.00 | 28386.75 | -48 | 28337.68 | 28335.87 | 28293.63 | 28142.30 | 28546.50 | 28302.00 | 23.00 | 53.582 | 48.339 | 1.108 | -1 -1 +1 -1 +1 +1 -1 -1
183055 | 2026-11-12 15:59:59 | 28387.00 | 28391.50 | 28379.25 | 28387.75 | -231 | 28338.00 | 28336.90 | 28294.57 | 28143.28 | 28527.50 | 28302.00 | 12.25 | 50.630 | 48.294 | 1.048 | -1 +1 +1 -1 +1 +1 -1 -1
183056 | 2026-11-12 16:00:02 | 28387.50 | 28391.75 | 28384.00 | 28387.50 | -38 | 28338.05 | 28337.90 | 28295.49 | 28144.25 | 28527.50 | 28302.00 | 7.75 | 47.567 | 48.244 | 0.986 | -1 +1 +1 -1 +1 +1 -1 -1
183057 | 2026-11-12 16:00:16 | 28387.50 | 28395.25 | 28379.00 | 28393.75 | -114 | 28338.11 | 28339.01 | 28296.47 | 28145.25 | 28527.50 | 28302.00 | 16.25 | 45.330 | 48.204 | 0.940 | -1 +1 +1 -1 +1 +1 -1 +1
183058 | 2026-11-12 16:00:43 | 28394.50 | 28406.25 | 28389.25 | 28402.00 | 102 | 28338.18 | 28340.25 | 28297.52 | 28146.28 | 28525.75 | 28302.00 | 17.00 | 43.307 | 48.165 | 0.899 | -1 +1 +1 -1 +1 +1 +1 +1
183059 | 2026-11-12 16:01:07 | 28401.75 | 28405.50 | 28375.25 | 28381.75 | -169 | 28338.23 | 28341.07 | 28298.36 | 28147.22 | 28466.50 | 28302.00 | 30.25 | 42.374 | 48.142 | 0.880 | -1 +1 +1 -1 +1 +1 -1 -1
183060 | 2026-11-12 16:01:35 | 28381.25 | 28399.25 | 28378.50 | 28390.00 | -20 | 28338.29 | 28342.04 | 28299.27 | 28148.18 | 28466.50 | 28302.00 | 20.75 | 40.829 | 48.108 | 0.849 | -1 +1 +1 -1 +1 +1 -1 -1
183061 | 2026-11-12 16:02:35 | 28390.25 | 28395.00 | 28380.50 | 28389.50 | 80 | 28338.34 | 28342.98 | 28300.17 | 28149.15 | 28466.50 | 28302.00 | 14.50 | 38.949 | 48.066 | 0.810 | -1 +1 +1 -1 -1 +1 -1 -1
183062 | 2026-11-12 16:03:09 | 28389.50 | 28420.25 | 28388.75 | 28412.25 | 200 | 28338.42 | 28344.35 | 28301.29 | 28150.20 | 28466.50 | 28302.00 | 31.50 | 38.417 | 48.045 | 0.800 | -1 +1 +1 -1 -1 +1 +1 +1
183063 | 2026-11-12 16:04:27 | 28411.25 | 28414.75 | 28390.75 | 28393.50 | -75 | 28338.48 | 28345.33 | 28302.20 | 28151.17 | 28466.50 | 28302.00 | 24.00 | 37.387 | 48.015 | 0.779 | -1 +1 +1 -1 -1 +1 -1 +1
183064 | 2026-11-12 16:05:01 | 28393.00 | 28408.50 | 28375.75 | 28405.00 | 44 | 28338.55 | 28346.51 | 28303.23 | 28152.18 | 28423.50 | 28302.00 | 32.75 | 37.056 | 47.996 | 0.772 | -1 +1 +1 -1 -1 +1 +1 +1
183065 | 2026-11-12 16:05:23 | 28404.50 | 28432.25 | 28402.50 | 28424.75 | -61 | 28338.64 | 28348.06 | 28304.43 | 28153.27 | 28420.25 | 28302.00 | 29.75 | 36.534 | 47.973 | 0.762 | -1 +1 +1 -1 -1 +1 +1 +1
183066 | 2026-11-12 16:06:23 | 28424.75 | 28433.75 | 28414.00 | 28433.00 | 116 | 28338.73 | 28349.74 | 28305.71 | 28154.39 | 28432.25 | 28302.00 | 19.75 | 35.335 | 47.938 | 0.737 | -1 +1 +1 -1 -1 +1 +1 +1
183067 | 2026-11-12 16:07:06 | 28432.75 | 28456.00 | 28432.75 | 28436.25 | -4 | 28338.84 | 28351.45 | 28307.01 | 28155.51 | 28433.75 | 28302.00 | 23.25 | 34.472 | 47.907 | 0.720 | -1 +1 +1 -1 +1 +1 +1 +1
183068 | 2026-11-12 16:09:32 | 28436.25 | 28440.25 | 28421.00 | 28423.25 | 18 | 28338.94 | 28352.88 | 28308.17 | 28156.58 | 28456.00 | 28302.00 | 19.25 | 33.385 | 47.871 | 0.697 | -1 +1 +1 -1 +1 +1 +1 +1
183069 | 2026-11-12 16:11:50 | 28423.75 | 28434.50 | 28420.50 | 28433.75 | 98 | 28339.04 | 28354.48 | 28309.42 | 28157.69 | 28456.00 | 28302.00 | 14.00 | 32.000 | 47.829 | 0.669 | -1 +1 +1 -1 +1 +1 +1 +1
183070 | 2026-11-12 16:13:05 | 28432.00 | 28447.50 | 28428.75 | 28435.00 | 4 | 28339.15 | 28356.07 | 28310.67 | 28158.79 | 28456.00 | 28302.00 | 18.75 | 31.054 | 47.793 | 0.650 | -1 +1 +1 -1 +1 +1 +1 +1
183071 | 2026-11-12 16:16:20 | 28434.75 | 28436.50 | 28415.00 | 28415.00 | -178 | 28339.24 | 28357.24 | 28311.71 | 28159.82 | 28456.00 | 28317.75 | 21.50 | 30.371 | 47.760 | 0.636 | -1 +1 -1 -1 +1 +1 +1 +1
183072 | 2026-11-12 16:21:47 | 28414.75 | 28423.75 | 28391.75 | 28393.75 | -16 | 28339.31 | 28357.96 | 28312.52 | 28160.75 | 28456.00 | 28336.50 | 32.00 | 30.487 | 47.740 | 0.639 | -1 +1 -1 -1 +1 -1 -1 -1
183073 | 2026-11-12 16:26:36 | 28393.50 | 28412.75 | 28384.00 | 28404.75 | 3 | 28339.37 | 28358.89 | 28313.44 | 28161.73 | 28456.00 | 28336.50 | 28.75 | 30.363 | 47.716 | 0.636 | -1 +1 -1 -1 -1 -1 -1 -1
183074 | 2026-11-12 16:31:32 | 28404.50 | 28440.25 | 28402.75 | 28437.75 | 62 | 28339.47 | 28360.45 | 28314.68 | 28162.83 | 28456.00 | 28373.00 | 37.50 | 30.873 | 47.704 | 0.647 | -1 +1 -1 -1 -1 -1 +1 +1
183075 | 2026-11-12 16:34:26 | 28438.25 | 28447.50 | 28424.50 | 28437.50 | 62 | 28339.57 | 28361.98 | 28315.90 | 28163.92 | 28456.00 | 28375.25 | 23.00 | 30.311 | 47.673 | 0.636 | -1 +1 +1 -1 -1 -1 +1 +1
183076 | 2026-11-12 16:40:39 | 28438.25 | 28450.50 | 28421.25 | 28421.25 | 8 | 28339.67 | 28363.15 | 28316.95 | 28164.95 | 28456.00 | 28375.25 | 29.25 | 30.235 | 47.650 | 0.635 | -1 +1 +1 -1 +1 +1 +1 +1
183077 | 2026-11-12 16:45:10 | 28421.00 | 28423.50 | 28398.50 | 28400.00 | -140 | 28339.74 | 28363.88 | 28317.77 | 28165.89 | 28456.00 | 28375.25 | 25.00 | 29.861 | 47.621 | 0.627 | -1 -1 +1 -1 +1 -1 -1 -1
183078 | 2026-11-12 16:50:23 | 28399.75 | 28408.75 | 28395.75 | 28399.50 | -4 | 28339.81 | 28364.58 | 28318.59 | 28166.82 | 28456.00 | 28375.25 | 13.00 | 28.657 | 47.578 | 0.602 | -1 -1 +1 -1 +1 -1 -1 -1
183079 | 2026-11-12 16:58:10 | 28398.25 | 28414.00 | 28395.75 | 28406.75 | 42 | 28339.88 | 28365.42 | 28319.46 | 28167.78 | 28456.00 | 28375.25 | 18.25 | 27.913 | 47.541 | 0.587 | -1 -1 +1 -1 -1 -1 -1 -1
183080 | 2026-11-12 16:59:59 | 28407.00 | 28408.25 | 28399.75 | 28401.50 | -26 | 28339.90 | 28366.13 | 28320.28 | 28168.71 | 28456.00 | 28375.75 | 8.50 | 26.527 | 47.493 | 0.559 | -1 -1 +1 -1 -1 -1 -1 -1
183081 | 2026-11-12 18:18:06 | 28399.25 | 28488.00 | 28393.50 | 28465.50 | 191 | 28449.00 | 28368.10 | 28321.73 | 28169.90 | 28456.00 | 28375.75 | 94.50 | 31.382 | 47.551 | 0.660 | -1 +1 -1 -1 -1 +1 +1 +1
183082 | 2026-11-12 18:35:40 | 28465.50 | 28525.00 | 28462.50 | 28524.75 | 369 | 28476.53 | 28371.20 | 28323.75 | 28171.31 | 28488.00 | 28375.75 | 62.50 | 33.605 | 47.570 | 0.706 | +1 +1 +1 -1 -1 +1 +1 +1
183083 | 2026-11-12 18:42:30 | 28524.75 | 28600.00 | 28520.00 | 28583.75 | 365 | 28506.99 | 28375.41 | 28326.33 | 28172.96 | 28525.00 | 28375.75 | 80.00 | 36.919 | 47.611 | 0.775 | +1 +1 +1 -1 +1 +1 +1 +1
183084 | 2026-11-12 18:49:48 | 28584.25 | 28607.75 | 28521.00 | 28521.00 | -370 | 28517.72 | 28378.30 | 28328.27 | 28174.35 | 28600.00 | 28375.75 | 86.75 | 40.478 | 47.660 | 0.849 | +1 +1 +1 -1 +1 +1 +1 +1
183085 | 2026-11-12 19:02:25 | 28520.75 | 28579.75 | 28512.50 | 28578.25 | 276 | 28525.54 | 28382.25 | 28330.76 | 28175.96 | 28607.75 | 28384.00 | 67.25 | 42.390 | 47.684 | 0.889 | +1 +1 +1 -1 +1 +1 +1 +1
183086 | 2026-11-12 19:16:55 | 28578.50 | 28593.00 | 28551.75 | 28571.50 | -141 | 28533.30 | 28386.00 | 28333.15 | 28177.54 | 28607.75 | 28384.00 | 41.25 | 42.309 | 47.676 | 0.887 | +1 +1 +1 -1 +1 +1 +1 +1
183087 | 2026-11-12 19:32:40 | 28572.25 | 28573.75 | 28508.00 | 28517.25 | -177 | 28533.26 | 28388.60 | 28334.99 | 28178.90 | 28607.75 | 28384.00 | 65.75 | 43.983 | 47.699 | 0.922 | +1 +1 +1 -1 +1 +1 +1 +1
183088 | 2026-11-12 19:49:06 | 28517.25 | 28524.00 | 28453.00 | 28480.50 | -203 | 28527.33 | 28390.42 | 28336.43 | 28180.10 | 28607.75 | 28384.00 | 71.00 | 45.913 | 47.728 | 0.962 | +1 +1 +1 -1 +1 +1 +1 +1
183089 | 2026-11-12 20:06:07 | 28480.75 | 28503.75 | 28446.25 | 28460.25 | -63 | 28520.97 | 28391.80 | 28337.66 | 28181.22 | 28607.75 | 28384.00 | 57.50 | 46.741 | 47.740 | 0.979 | +1 +1 -1 -1 -1 -1 -1 -1
183090 | 2026-11-12 20:19:12 | 28460.50 | 28540.00 | 28459.75 | 28537.00 | 359 | 28520.10 | 28394.68 | 28339.65 | 28182.64 | 28607.75 | 28384.00 | 80.25 | 49.134 | 47.781 | 1.028 | +1 +1 -1 -1 -1 -1 +1 +1
183091 | 2026-11-12 20:34:40 | 28538.25 | 28572.00 | 28529.25 | 28532.50 | -72 | 28522.33 | 28397.41 | 28341.57 | 28184.04 | 28607.75 | 28384.00 | 42.75 | 48.678 | 47.774 | 1.019 | +1 +1 -1 -1 -1 -1 +1 +1
183092 | 2026-11-12 21:00:07 | 28532.50 | 28573.25 | 28532.25 | 28571.50 | 271 | 28525.38 | 28400.86 | 28343.86 | 28185.58 | 28607.75 | 28384.00 | 41.00 | 48.130 | 47.766 | 1.008 | +1 +1 -1 -1 +1 -1 +1 +1
183093 | 2026-11-12 21:15:46 | 28571.25 | 28582.25 | 28513.75 | 28513.75 | -369 | 28526.24 | 28403.09 | 28345.55 | 28186.89 | 28607.75 | 28384.00 | 68.50 | 49.585 | 47.792 | 1.038 | +1 +1 -1 -1 +1 -1 +1 +1
183094 | 2026-11-12 21:32:47 | 28514.00 | 28548.00 | 28484.25 | 28540.50 | 151 | 28526.10 | 28405.81 | 28347.49 | 28188.31 | 28607.75 | 28393.50 | 63.75 | 50.597 | 47.812 | 1.058 | +1 +1 -1 -1 +1 +1 +1 +1
183095 | 2026-11-12 21:58:54 | 28540.00 | 28545.25 | 28460.75 | 28492.00 | -189 | 28524.32 | 28407.52 | 28348.92 | 28189.52 | 28607.75 | 28393.50 | 84.50 | 53.018 | 47.858 | 1.108 | +1 -1 -1 -1 +1 -1 +1 -1
183096 | 2026-11-12 22:20:14 | 28491.75 | 28510.75 | 28432.25 | 28450.75 | -81 | 28520.58 | 28408.37 | 28349.94 | 28190.56 | 28607.75 | 28393.50 | 78.50 | 54.838 | 47.896 | 1.145 | +1 -1 -1 -1 -1 -1 -1 -1
183097 | 2026-11-12 22:36:22 | 28450.25 | 28455.25 | 28388.50 | 28398.00 | -347 | 28514.31 | 28408.17 | 28350.41 | 28191.39 | 28607.75 | 28393.50 | 66.75 | 55.689 | 47.919 | 1.162 | -1 -1 -1 -1 -1 -1 -1 -1
```

## EX-LINEUP2 CODE-LEVEL DEFINITIONS (format of KO_PACK_1..11; code/ex_lineup2/ko_pack5.py regenerates the appendix; every own recompute is asserted equal to the module output)
### EX-LINEUP2 appendix generated by code/ex_lineup2/ko_pack5.py (same pattern as code/ex_rdo2/ko_pack4.py and code/hf/ko_pack2.py, corrected-scale rows via redo_patch) (pack 204, row vsess_30, 183293 bars, row first bar 2023-04-02 18:00:15 ET, last bar 2026-11-13 16:59:59 ET; base LAD_momentum_mvote_v3of5_76438_both_WITH; filter set bare; mask 0)
- last PASS signal bar of this run = 183097 (2026-11-12 22:36:22 ET); base signals in eligible Asia bars 3631, pass 3631 (same counts as the pack above if equal to the Counts line)
#### Item A: trig_momentum_mvote, variant v3of5 (plain), {scale 0.25, thr 0.25} as coded (momentum vote of 5 z-scores)
- Module `th_grid/trig_momentum_mvote.py` (complete file, verbatim). variant `v3of5` has no `_native` suffix, so `_prep` returns the RAW bars (c, h, l straight from iface.as_arrays; lengths in BARS, `P['L'] = int(round(x))`, start 0). The row is an `activity` family row but the plain variant ignores the family.
```
# th_grid/trig_momentum_mvote.py (verbatim)
import numpy as np, numba as nb, sys, os
_H = os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0, _H); sys.path.insert(0, os.path.dirname(_H))
from th_swap import iface
import ind
# ---- shared bar-native preparation (identical text in every momentum module; module is self-contained)
# plain variant      : indicator on the raw bars, lengths in BARS.
# '<v>_native' on 'price' bars   : series q = cumsum( dclose/brick * w ), w = clip(ema200(spb)/spb, .25, 4) = speed-weighted brick count
#                                  (fast bricks count more, slow bricks less); h/l carried in the same units; brick = median |dclose| of first 2000 bars.
# '<v>_native' on 'activity' bars: q = cumsum(dclose/ema200-stdev of dclose) (unit-vol series); lengths are CLOCK MINUTES:
#                                  L_bars = round(len*60/median(spb of first 2000 bars)), clipped 2..5000.
# '<v>_native' on 'time' (or other) bars = the plain variant. Native price/activity use the first 2000 bars as warm-up (no signals there).
def _prep(bars, native):
    b = iface.as_arrays(bars); c = b['c']; h = b['h']; l = b['l']; n = len(c)
    attrs = getattr(bars, 'attrs', None) or {}; fam = attrs.get('family', 'time')
    P = dict(h=h, l=l, c=c, start=0, L=lambda x: int(round(x)))
    if not native or fam not in ('price', 'activity'): return P
    m = min(n, 2000)
    if 'spb' in b: spb = np.asarray(b['spb'], float)
    else: spb = np.r_[np.nan, np.diff(b['t_close']) / 1e9]
    ok = np.isfinite(spb) & (spb > 1e-3); med = float(np.median(spb[:m][ok[:m]])) if ok[:m].any() else 1.0
    spb = np.where(ok, spb, med)
    dc = np.r_[0.0, np.diff(c)]
    if fam == 'price':
        a = np.abs(dc[1:m]); a = a[a > 0]; size = float(np.median(a)) if len(a) else 1.0
        w = np.clip(ind.ema(spb, 200) / spb, 0.25, 4.0); k = w / size; Lf = lambda x: int(round(x))
    else:
        s0 = float(np.sqrt(np.mean(dc[1:m] ** 2))) if m > 2 else 1.0; s0 = s0 if s0 > 0 else 1.0
        sg = np.maximum(np.sqrt(ind.ema(dc * dc, 200)), 0.1 * s0); k = 1.0 / sg
        Lf = lambda x: int(min(max(round(x * 60.0 / med), 2), 5000))
    q = np.cumsum(dc * k)
    P.update(h=q + (h - c) * k, l=q - (c - l) * k, c=q, start=m, L=Lf); return P
def _Ln(P, n): return max(P['L'](n), 2)
def _xu(a, lv): p = np.r_[np.nan, a[:-1]]; return (p <= lv) & (a > lv)
def _xd(a, lv): p = np.r_[np.nan, a[:-1]]; return (p >= lv) & (a < lv)
def _ffill(L, S):
    ev = np.where(L, 1, np.where(S, -1, 0)).astype(np.int8); ix = np.where(ev != 0, np.arange(len(ev)), -1)
    ix = np.maximum.accumulate(ix); return np.where(ix >= 0, ev[np.maximum(ix, 0)], 0).astype(np.int8)
def _lvlstate(x, hi, lo): return np.where(x > hi, 1, np.where(x < lo, -1, 0)).astype(np.int8)
def _vsig(c, W):
    """sample std of the last W close diffs incl. current (cumsum form, as m7)."""
    d = np.r_[0.0, np.diff(c)]; cs = np.cumsum(d); cs2 = np.cumsum(d * d); o = np.full(len(c), np.nan)
    if len(c) > W + 1:
        s1 = cs[W:] - cs[:-W]; s2 = cs2[W:] - cs2[:-W]; mean = s1 / W
        o[W:] = np.sqrt(np.maximum(s2 - W * mean * mean, 0.0) / (W - 1))
    return o
def _go(bars, params):
    p = dict(DEFAULTS); p.update(params); var = p['variant']; nat = var.endswith('_native'); base = var[:-7] if nat else var
    P = _prep(bars, nat); Lg, Sg, st = _core(P, p, base); s = P['start']
    Lg = np.asarray(Lg, bool).copy(); Sg = np.asarray(Sg, bool).copy(); st = np.asarray(st, np.int8).copy()
    Lg[:s] = False; Sg[:s] = False; st[:s] = 0
    return Lg, Sg, st
def signal_fn(bars, params):
    Lg, Sg, _ = _go(bars, params); return ind.to_frame(Lg, Sg, iface.as_arrays(bars)['t_close'])
def state_fn(bars, params): return _go(bars, params)[2]
def _grid(base, native_too=True):
    g = {}
    for k, v in base.items():
        g[k] = v
        if native_too: g[k + '_native'] = [dict(x) for x in v]
    return g
FAMILY = 'momentum'; DATA_NEED = 'none'; OWNER = 'W-GRIDA'
"""Momentum vote (M7 generalised). For lookbacks b*scale (base 15,30,60,120,240 bars; on 'activity' native = clock minutes): z=(C[i]-C[i-L])/(sigma*sqrt(L)),
sigma = sample std of last max(L,120) close diffs; vote +1 z>=thr, -1 z<=-thr; event when net count first reaches +/-votes. Variants v4of5 (live), v3of5, v5of5. Axes scale x thr."""
NAME = 'mvote'; DEFAULTS = dict(variant='v4of5', scale=1.0, thr=0.5)
_S = (0.25, 0.5, 1.0, 2.0); _T = (0.25, 0.5, 1.0)
GRID = _grid({v: [dict(scale=s, thr=t) for s in _S for t in _T] for v in ('v4of5', 'v3of5', 'v5of5')})
GRID_AXES = ('scale', 'thr')
_BASE = (15, 30, 60, 120, 240); _WMIN = 120
@nb.njit(cache=True)
def _cnt(c, look, wmin, thr):
    n = len(c); out = np.zeros(n, np.int8); d = np.zeros(n); d[1:] = c[1:] - c[:-1]
    cs = np.cumsum(d); cs2 = np.cumsum(d * d)
    for i in range(n):
        k = 0
        for L in look:
            W = max(L, wmin)
            if i <= max(L, W): continue
            s1 = cs[i] - cs[i - W]; s2 = cs2[i] - cs2[i - W]; mean = s1 / W; ss = s2 - W * mean * mean
            if ss < 0: ss = 0.0
            sg = np.sqrt(ss / (W - 1))
            if sg <= 0: continue
            z = (c[i] - c[i - L]) / (sg * np.sqrt(L))
            if z >= thr: k += 1
            elif z <= -thr: k -= 1
        out[i] = k
    return out
def _core(P, p, base):
    votes = {'v4of5': 4, 'v3of5': 3, 'v5of5': 5}[base]
    look = np.asarray([max(P['L'](b * p['scale']), 2) for b in _BASE], np.int64)
    k = _cnt(np.ascontiguousarray(P['c']), look, _WMIN, float(p['thr'])); pk = np.r_[0, k[:-1]]
    return (k >= votes) & (pk < votes), (k <= -votes) & (pk > -votes), np.where(k >= votes, 1, np.where(k <= -votes, -1, 0)).astype(np.int8)
```
```
# ind.to_frame and th_swap/iface.py as_arrays (verbatim)
def to_frame(long_ev, short_ev, t_close):
    """build iface frame from two boolean event arrays"""
    il = np.flatnonzero(long_ev); is_ = np.flatnonzero(short_ev)
    idx = np.r_[il, is_]; side = np.r_[np.ones(len(il), np.int8), -np.ones(len(is_), np.int8)]
    o = np.argsort(idx, kind='stable'); import pandas as pd
    idx = idx[o]; return pd.DataFrame({'side': side[o], 'bar_idx': idx.astype(np.int64), 'sig_ts_ns': np.asarray(t_close, np.int64)[idx]})
def as_arrays(bars):
    if isinstance(bars, pd.DataFrame):
        d = {k: bars[k].to_numpy() for k in bars.columns}
    else:
        d = dict(bars)
    n = len(d['c'])
    if 'v' not in d: d['v'] = np.ones(n)
    if 'dlt' not in d: d['dlt'] = np.zeros(n)
    for k in 'ohlc': d[k] = np.asarray(d[k], dtype=np.float64)
    d['t_close'] = np.asarray(d['t_close'], dtype=np.int64)
    return d
```
- Generator asserts passed: (1) own vectorised vote count equals the module's numba `_cnt` on all 183293 bars; (2) own event list (k reaches +3 / -3 from below) equals `signal_fn` (bar_idx and side, 20215 events, 10550 long / 9665 short over the whole row); (3) `state_fn` equals sign(k) with |k| >= 3. Port check: recomputing the 120-bar window sums directly (no cumulative-sum difference) changes the vote count on 0 of 183293 bars (the cumulative-sum form and a direct window sum agree on this row).
- Lookbacks: base (15, 30, 60, 120, 240) x scale 0.25 = (3.75, 7.5, 15, 30, 60) -> `int(round(x))` with Python/numpy round-half-to-even -> L = [4, 8, 15, 30, 60] bars (all >= 2). Sigma window W = max(L, 120) = 120 close diffs for every L (_WMIN = 120). A vote exists only when i > max(L, W) = 120, i.e. from row bar 121 (the first 121 bars of the row never vote).
- Per lookback L: d_i = c_i - c_(i-1) (d_0 = 0 by construction, so the cumulative sums START AT BAR 0 OF THE ROW and are one continuous series across sessions, days and contract rolls: the roll gap is a real diff in the window and is NOT back-adjusted; part bars included). s1 = sum of the last 120 d including bar i (cs[i] - cs[i-120]), s2 = sum of d^2, mean = s1/120, ss = max(s2 - 120*mean^2, 0), sigma = sqrt(ss/119) (sample std, window incl. the current diff); if sigma <= 0 the lookback does not vote. z = (c_i - c_(i-L)) / (sigma * sqrt(L)); vote +1 if z >= 0.25, -1 if z <= -0.25, else 0. k_i = sum of the five votes (-5..+5). Event: LONG on the first bar where k_i >= 3 and k_(i-1) < 3 (k_(-1) = 0); SHORT on the first bar where k_i <= -3 and k_(i-1) > -3. k moving 3 -> 4 -> 5 does not re-fire; k falling to 2 and coming back to 3 fires again. The bar's own close (known_ts) is the last information used. There is no session reset: the state of the previous session carries into the first Asia bars, and the Asia / part filter is applied afterwards (`ok = part_ok & sess_ok & sc == 0`).
#### Item B: vsess_30 session-volume bar builder as coded (th_bars/kernels.py k_cum + build_month.py), on the corrected scale
```
# th_bars/kernels.py _emit, k_cum; build_month.py scales() and the vsess lines of build() (verbatim)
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
    svol=np.zeros(nn)
    for cd in range(6):
        m=code==cd; svol[m]=sc['sess_vol'][cd][ix[m]]
    if want('vsess'):
        for p in GRID['vsess']: save(f'vsess_{p}',k_cum(ts,px,sz,side,iid,key,sz.astype(float),np.maximum(svol/p,1.0),0,cap))
```
- vsess_30 = bars of at least max(S/30, 1) CONTRACTS where S = the trailing median of the SESSION volume of the same session type (here Asia, code 0): 30 bars per Asia session on average. S per trade date td = median over the PRIOR 20 stats_sess rows of that session code that are > 0 (needs >= 5, else the series is back/forward filled), taken from the CORRECTED stats_sess table (EX_SCALEFIX, 122 gap dates and 2026-11-02..05 filled). The threshold is therefore a per-trade-date number, constant within the date's Asia session; the closing print belongs to the closing bar; known at that print; the bar restarts at every session (key = td*10 + code) or contract change and the unfinished bar there is part = 1 (never a signal bar). The Asia session of trading date td runs 18:00 ET of the previous calendar day to 02:00 ET.
```
td | trailing-20-session median of the ASIA session volume (corrected stats_sess table, code 0, prior 20 table rows > 0, needs >= 5 else back/forward filled) | threshold = max(that / 30, 1) contracts | observed Asia session of this td (corrected row) | observed bar volumes
20261111 | 86371.5 | 2879.05 | Asia bars 27; part=1 bars 1 | volume per full bar min/median/max 2880/2880/2882
20261112 | 86371.5 | 2879.05 | Asia bars 30; part=1 bars 1 | volume per full bar min/median/max 2880/2880/2912
20261113 | 85148.5 | 2838.28 | Asia bars 29; part=1 bars 1 | volume per full bar min/median/max 2839/2839/2842
```
- Assert passed in the generator: every full (part = 0) Asia bar of these three dates has volume >= the computed threshold (the closing print belongs to the bar, so a bar overshoots by at most its last print).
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:00:15 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar (bare cell: every eligible signal passes). z_L = (c_i - c_(i-L)) / (sigma120 * sqrt(L)); votes = signs of the five z at the thresholds +-0.25 for L = 4 / 8 / 15 / 30 / 60
```
bar | close ts ET | sess_id | part | c | d=c-c(-1) | sigma120 | z4 | z8 | z15 | z30 | z60 | votes (L4 L8 L15 L30 L60) | k | k(-1) | LONG | SHORT
183038 | 2026-11-12 13:47:48 | 202611124 | 0 | 28447.50 | -77.25 | 39.2522 | -0.363 | 0.009 | -0.556 | 0.960 | 1.035 | - 0 - + + | 0 | 2 | 0 | 0
183039 | 2026-11-12 13:53:17 | 202611124 | 0 | 28390.00 | -57.50 | 39.5164 | -0.854 | -0.980 | -0.849 | 0.672 | 0.892 | - - - + + | -1 | 0 | 0 | 0
183040 | 2026-11-12 14:00:25 | 202611124 | 0 | 28422.75 | 32.75 | 39.6144 | -0.918 | -1.078 | -0.394 | 0.639 | 0.966 | - - - + + | -1 | -1 | 0 | 0
183041 | 2026-11-12 14:05:37 | 202611124 | 0 | 28400.75 | -22.00 | 39.6559 | -1.563 | -1.288 | -0.890 | 0.389 | 0.972 | - - - + + | -1 | -1 | 0 | 0
183042 | 2026-11-12 14:16:06 | 202611124 | 0 | 28430.50 | 29.75 | 39.6816 | -0.214 | -0.405 | -0.646 | 0.672 | 1.080 | 0 - - + + | 0 | -1 | 0 | 0
183043 | 2026-11-12 14:27:57 | 202611124 | 0 | 28422.50 | -8.00 | 39.6917 | 0.409 | -0.312 | -0.472 | 0.623 | 1.126 | + - - + + | 1 | 0 | 0 | 0
183044 | 2026-11-12 14:38:03 | 202611124 | 0 | 28372.00 | -50.50 | 39.9678 | -0.635 | -1.092 | -0.682 | 0.111 | 0.995 | - - - 0 + | -2 | 1 | 0 | 0
183045 | 2026-11-12 14:49:47 | 202611124 | 0 | 28371.50 | -0.50 | 39.9189 | -0.366 | -1.357 | -0.485 | 0.165 | 0.981 | - - - 0 + | -2 | -2 | 0 | 0
183046 | 2026-11-12 15:00:59 | 202611124 | 0 | 28351.00 | -20.50 | 39.9133 | -0.996 | -0.855 | -0.961 | -0.462 | 0.856 | - - - - + | -3 | -2 | 0 | 1
183047 | 2026-11-12 15:10:21 | 202611124 | 0 | 28355.50 | 4.50 | 39.9099 | -0.839 | -0.306 | -1.216 | -0.825 | 0.936 | - - - - + | -3 | -3 | 0 | 0
183048 | 2026-11-12 15:19:07 | 202611124 | 0 | 28349.00 | -6.50 | 39.8349 | -0.289 | -0.655 | -1.272 | -0.545 | 0.873 | - - - - + | -3 | -3 | 0 | 0
183049 | 2026-11-12 15:27:43 | 202611124 | 0 | 28354.25 | 5.25 | 39.7708 | -0.217 | -0.413 | -0.790 | -1.036 | 0.926 | 0 - - - + | -2 | -3 | 0 | 0
183050 | 2026-11-12 15:34:32 | 202611124 | 0 | 28324.50 | -29.75 | 39.7608 | -0.333 | -0.943 | -0.864 | -1.218 | 0.850 | - - - - + | -3 | -2 | 0 | 1
183051 | 2026-11-12 15:45:04 | 202611124 | 0 | 28347.50 | 23.00 | 39.4511 | -0.101 | -0.672 | -0.969 | -1.365 | 0.898 | 0 - - - + | -2 | -3 | 0 | 0
183052 | 2026-11-12 15:52:39 | 202611124 | 0 | 28356.25 | 8.75 | 39.4316 | 0.092 | -0.141 | -1.103 | -0.932 | 0.962 | 0 0 - - + | -1 | -2 | 0 | 0
183053 | 2026-11-12 15:57:29 | 202611124 | 0 | 28375.50 | 19.25 | 39.4456 | 0.269 | 0.036 | -0.471 | -0.724 | 0.951 | + 0 - - + | 0 | -1 | 0 | 0
183054 | 2026-11-12 15:59:47 | 202611124 | 0 | 28386.75 | 11.25 | 39.3780 | 0.790 | 0.321 | -0.021 | -0.618 | 1.071 | + + 0 - + | 2 | 0 | 0 | 0
183055 | 2026-11-12 15:59:59 | 202611124 | 1 | 28387.75 | 1.00 | 39.3765 | 0.511 | 0.290 | -0.230 | -0.443 | 1.061 | + + 0 - + | 2 | 2 | 0 | 0
183056 | 2026-11-12 16:00:02 | 202611125 | 0 | 28387.50 | -0.25 | 39.1784 | 0.399 | 0.347 | -0.087 | -0.699 | 0.811 | + + 0 - + | 2 | 2 | 0 | 0
183057 | 2026-11-12 16:00:16 | 202611125 | 0 | 28393.75 | 6.25 | 38.5090 | 0.237 | 0.363 | -0.246 | -0.645 | 0.844 | 0 + 0 - + | 1 | 2 | 0 | 0
183058 | 2026-11-12 16:00:43 | 202611125 | 0 | 28402.00 | 8.25 | 38.0521 | 0.200 | 0.720 | -0.139 | -0.446 | 0.458 | 0 + 0 - + | 1 | 1 | 0 | 0
183059 | 2026-11-12 16:01:07 | 202611125 | 0 | 28381.75 | -20.25 | 38.0380 | -0.079 | 0.318 | 0.066 | -0.460 | 0.250 | 0 + 0 - + | 1 | 1 | 0 | 0
183060 | 2026-11-12 16:01:35 | 202611125 | 0 | 28390.00 | 8.25 | 38.0429 | 0.033 | 0.314 | 0.126 | -0.271 | 0.153 | 0 + 0 - 0 | 0 | 1 | 0 | 0
183061 | 2026-11-12 16:02:35 | 202611125 | 0 | 28389.50 | -0.50 | 37.7320 | -0.056 | 0.131 | 0.263 | -0.532 | 0.119 | 0 0 + - 0 | 0 | 0 | 0 | 0
183062 | 2026-11-12 16:03:09 | 202611125 | 0 | 28412.25 | 22.75 | 37.6290 | 0.136 | 0.240 | 0.389 | -0.637 | 0.310 | 0 0 + - + | 1 | 0 | 0 | 0
183063 | 2026-11-12 16:04:27 | 202611125 | 0 | 28393.50 | -18.75 | 37.2473 | 0.158 | 0.055 | 0.308 | -0.744 | 0.379 | 0 0 + - + | 1 | 1 | 0 | 0
183064 | 2026-11-12 16:05:01 | 202611125 | 0 | 28405.00 | 11.50 | 37.2122 | 0.202 | 0.166 | 0.352 | -0.348 | 0.062 | 0 0 + - 0 | 0 | 1 | 0 | 0
183065 | 2026-11-12 16:05:23 | 202611125 | 0 | 28424.75 | 19.75 | 37.2111 | 0.474 | 0.295 | 0.696 | -0.161 | 0.458 | + + + 0 + | 4 | 0 | 1 | 0
183066 | 2026-11-12 16:06:23 | 202611125 | 0 | 28433.00 | 8.25 | 37.0747 | 0.280 | 0.296 | 0.595 | -0.308 | 0.395 | + + + - + | 3 | 4 | 0 | 0
183067 | 2026-11-12 16:07:06 | 202611125 | 0 | 28436.25 | 3.25 | 37.0428 | 0.577 | 0.520 | 0.558 | -0.436 | 0.570 | + + + - + | 3 | 3 | 0 | 0
183068 | 2026-11-12 16:09:32 | 202611125 | 0 | 28423.25 | -13.00 | 37.0683 | 0.246 | 0.317 | 0.333 | -0.119 | 0.635 | 0 + + 0 + | 3 | 3 | 0 | 0
183069 | 2026-11-12 16:11:50 | 202611125 | 0 | 28433.75 | 10.50 | 37.0395 | 0.121 | 0.422 | 0.328 | 0.216 | 0.660 | 0 + + 0 + | 3 | 3 | 0 | 0
183070 | 2026-11-12 16:13:05 | 202611125 | 0 | 28435.00 | 1.25 | 36.9949 | 0.027 | 0.217 | 0.330 | 0.060 | 0.527 | 0 0 + 0 + | 2 | 3 | 0 | 0
183071 | 2026-11-12 16:16:20 | 202611125 | 0 | 28415.00 | -20.00 | 37.0510 | -0.287 | 0.205 | 0.192 | 0.070 | 0.344 | - 0 0 0 + | 0 | 2 | 0 | 0
183072 | 2026-11-12 16:21:47 | 202611125 | 0 | 28393.75 | -21.25 | 37.1019 | -0.398 | -0.107 | 0.000 | -0.181 | 0.380 | - 0 0 0 + | 0 | 0 | 0 | 0
183073 | 2026-11-12 16:26:36 | 202611125 | 0 | 28404.75 | 11.00 | 37.0584 | -0.391 | -0.191 | 0.019 | -0.087 | 0.410 | - 0 0 0 + | 0 | 0 | 0 | 0
183074 | 2026-11-12 16:31:32 | 202611125 | 0 | 28437.75 | 33.00 | 37.1589 | 0.037 | 0.045 | 0.389 | 0.323 | 0.313 | 0 0 + + + | 3 | 0 | 1 | 0
183075 | 2026-11-12 16:34:26 | 202611125 | 0 | 28437.50 | -0.25 | 37.0912 | 0.303 | 0.012 | 0.331 | 0.325 | 0.355 | + 0 + + + | 4 | 3 | 0 | 0
183076 | 2026-11-12 16:40:39 | 202611125 | 0 | 28421.25 | -16.25 | 37.1102 | 0.371 | -0.019 | 0.221 | 0.346 | -0.107 | + 0 0 + 0 | 2 | 4 | 0 | 0
183077 | 2026-11-12 16:45:10 | 202611125 | 0 | 28400.00 | -21.25 | 37.1228 | -0.064 | -0.321 | -0.085 | 0.219 | -0.472 | 0 - 0 0 - | -2 | 2 | 0 | 0
183078 | 2026-11-12 16:50:23 | 202611125 | 0 | 28399.50 | -0.50 | 37.1207 | -0.515 | -0.338 | 0.042 | 0.248 | -0.238 | - - 0 0 0 | -2 | -2 | 0 | 0
183079 | 2026-11-12 16:58:10 | 202611125 | 0 | 28406.75 | 7.25 | 36.6577 | -0.419 | -0.080 | 0.012 | 0.261 | -0.610 | - 0 0 + - | -1 | -2 | 0 | 0
183080 | 2026-11-12 16:59:59 | 202611125 | 1 | 28401.50 | -5.25 | 36.6622 | -0.269 | 0.075 | -0.164 | 0.383 | -0.663 | - 0 0 + - | -1 | -1 | 0 | 0
183081 | 2026-11-12 18:18:06 | 202611130 | 0 | 28465.50 | 64.00 | 37.0358 | 0.884 | 0.580 | 0.227 | 0.582 | -0.617 | + + 0 + - | 2 | -1 | 0 | 0
183082 | 2026-11-12 18:35:40 | 202611130 | 0 | 28524.75 | 59.25 | 37.3864 | 1.675 | 0.823 | 0.611 | 0.823 | -0.113 | + + + + 0 | 4 | 2 | 1 | 0
183083 | 2026-11-12 18:42:30 | 202611130 | 0 | 28583.75 | 59.00 | 37.5340 | 2.358 | 1.378 | 1.104 | 1.013 | 0.178 | + + + + 0 | 4 | 4 | 0 | 0
183084 | 2026-11-12 18:49:48 | 202611130 | 0 | 28521.00 | -62.75 | 37.8289 | 1.579 | 0.932 | 0.596 | 0.648 | 0.003 | + + + + 0 | 4 | 4 | 0 | 0
183085 | 2026-11-12 19:02:25 | 202611130 | 0 | 28578.25 | 57.25 | 38.1229 | 1.479 | 1.653 | 0.970 | 0.912 | 0.322 | + + + + + | 5 | 4 | 0 | 0
183086 | 2026-11-12 19:16:55 | 202611130 | 0 | 28571.50 | -6.75 | 38.0412 | 0.614 | 1.599 | 1.062 | 0.883 | 0.115 | + + + + 0 | 4 | 5 | 0 | 0
183087 | 2026-11-12 19:32:40 | 202611130 | 0 | 28517.25 | -54.25 | 38.4021 | -0.866 | 1.017 | 0.830 | 0.587 | -0.042 | - + + + 0 | 2 | 4 | 0 | 0
183088 | 2026-11-12 19:49:06 | 202611130 | 0 | 28480.50 | -36.75 | 38.4334 | -0.527 | 0.727 | 0.509 | 0.373 | -0.049 | - + + + 0 | 2 | 2 | 0 | 0
183089 | 2026-11-12 20:06:07 | 202611130 | 0 | 28460.25 | -20.25 | 38.4859 | -1.533 | -0.048 | 0.151 | 0.372 | -0.058 | - 0 0 + 0 | 0 | 2 | 0 | 0
183090 | 2026-11-12 20:19:12 | 202611130 | 0 | 28537.00 | 76.75 | 39.0688 | -0.442 | 0.111 | 0.658 | 0.687 | 0.299 | - 0 + + + | 2 | 0 | 0 | 0
183091 | 2026-11-12 20:34:40 | 202611130 | 0 | 28532.50 | -4.50 | 39.0745 | 0.195 | -0.464 | 0.735 | 0.668 | 0.109 | 0 - + + 0 | 1 | 2 | 0 | 0
183092 | 2026-11-12 21:00:07 | 202611130 | 0 | 28571.50 | 39.00 | 39.2061 | 1.161 | 0.455 | 1.129 | 0.742 | 0.092 | + + + + 0 | 4 | 1 | 1 | 0
183093 | 2026-11-12 21:15:46 | 202611130 | 0 | 28513.75 | -57.75 | 39.5605 | 0.676 | -0.576 | 0.746 | 0.555 | -0.103 | + - + + 0 | 2 | 4 | 0 | 0
183094 | 2026-11-12 21:32:47 | 202611130 | 0 | 28540.50 | 26.75 | 39.4224 | 0.044 | -0.278 | 0.876 | 0.628 | 0.211 | 0 - + + 0 | 1 | 2 | 0 | 0
183095 | 2026-11-12 21:58:54 | 202611130 | 0 | 28492.00 | -48.50 | 39.7051 | -0.510 | -0.225 | 0.589 | 0.309 | 0.112 | - 0 + + 0 | 1 | 1 | 0 | 0
183096 | 2026-11-12 22:20:14 | 202611130 | 0 | 28450.75 | -41.25 | 39.9106 | -1.513 | -0.264 | -0.095 | 0.081 | -0.145 | - - 0 0 0 | -2 | 1 | 0 | 0
183097 | 2026-11-12 22:36:22 | 202611130 | 0 | 28398.00 | -52.75 | 40.2259 | -1.439 | -0.547 | -0.814 | -0.174 | -0.407 | - - - 0 - | -4 | -2 | 0 | 1
```


## SPEC 1732Z (RDO25; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Bar row of this page: built on the stored W-BAR rule (MBO T records, the closing record stays in the bar) with the CORRECTED scale (stats_day rebuilt by EX_SCALEFIX; larger-UTC-piece rule; scale per trading date from the 20 prior table rows). NOT the D8 run-merged print rule: boundaries of volume/session-volume bars can differ by up to one print from a run-merged builder; a boundary-sensitivity test of this cell follows in a separate LEAD NOTE. Reproduced locally: the 60 bars of this page's vector match bar for bar (time, O, H, L, C) with a rebuild from the trade store + MBO-filled hole days.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261110, 20261113] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `vsess_30`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t20_s60_T0_cd5`: target 20 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261110: 3 eligible Asia signals listed (the date has 21 base signals in all sessions; the other 18 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-11-09 20:11:27 | 14874 | E | -1 | -1 |  | PASS | TAKEN
2026-11-09 22:37:47 | 14881 | E | -1 | -1 |  | PASS | TAKEN
2026-11-10 00:48:41 | 14887 | E | +1 | +1 |  | PASS | TAKEN
```
##### trading date 20261113: 3 eligible Asia signals listed (the date has 21 base signals in all sessions; the other 18 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-11-12 18:35:40 | 15407 | E | +1 | +1 |  | PASS | TAKEN
2026-11-12 21:00:07 | 15417 | E | +1 | +1 |  | PASS | TAKEN
2026-11-12 22:36:22 | 15422 | E | -1 | -1 |  | PASS | -
```



## EX-PACKS 18:02Z 1810Z: SESSION-BOUNDARY RULE for any run-merged builder (applies to this page's bar row when built on the D8 run-merged print rule)
- The last merged run before the 17:00 ET break is only KNOWN when the next different print arrives (the 18:00 ET reopen), but it belongs to the session of its FIRST record (session 5, close). It must NOT become the first print of the Asia session: the first print of the Asia session (18:00 ET) is the first record at/after 18:00 ET, and that print anchors the brick grid / first bar of Asia. Otherwise the anchor moves by the price difference between the last pre-break run and the reopen print.
- Check of ours: (1) D8_PRINT_RULE.md rule 2 says a run never crosses a session boundary (02:00, 08:30, 09:30, 12:00, 16:00, 18:00 ET) and carries the timestamp of its first record, which is the rule above; (2) the stored D8 `_CANC` row wrenko_10 in 2026-10: the open of the first Asia brick equals the first Asia print in 21 of 22 sessions, identical to the T-record row (the 22nd, 2026-10-01 session, is the same in both rows, so it is a roll-day artefact and not the boundary rule); (3) my local run-merged rebuilds (EX-PACKS, KO_SCALE_AND_PRINT_COUNT.md section E) key a run by (session, contract, price, side) so a run can never join the next session's first print. What differs from the relay's live case: the D8 builder stamps the LAST run of a session with its own last record time (it has no later print in the session), while a live builder only learns it at the reopen; this changes the known time of the last bar of session 5 only, never an Asia bar.


## EX-PACKS 19:39Z 1938Z: EXACT-SPLIT BUILDER for vsess_30 (EX_RM.md finding A; volume-clock rows are exact-split from now on) - the rule in code form
This page's older vectors above are on the STORED rule (the crossing print stays whole in the closing bar). The relay codes the exact-split rule below; the SPEC table at the end of this section is on EXACT-SPLIT run-merged (xR) rows rebuilt locally. For vsess_30: threshold per print = max(sess_vol(td, session code) / 30, 1) contracts, sess_vol = median of the prior 20 corrected stats_sess volumes of that session code; N_eff = ceil(threshold).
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


## SPEC 1732Z (RDO25-exact-split; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). SECOND DATE FORMAT: dates 2026-11-06 and 2026-11-10, rows = EXACT-SPLIT (xR).

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `vsess_30`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t20_s60_T0_cd5`: target 20 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 6 eligible Asia signals listed (the date has 34 base signals in all sessions; the other 28 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-11-05 18:11:05 | 14431 | E | -1 | -1 |  | PASS | TAKEN
2026-11-05 18:33:49 | 14436 | E | -1 | -1 |  | PASS | -
2026-11-05 18:54:29 | 14438 | E | -1 | -1 |  | PASS | TAKEN
2026-11-05 19:04:29 | 14440 | E | +1 | +1 |  | PASS | -
2026-11-05 20:53:52 | 14456 | E | +1 | +1 |  | PASS | TAKEN
2026-11-05 23:58:12 | 14471 | E | +1 | +1 |  | PASS | TAKEN
```
##### trading date 20261110: 3 eligible Asia signals listed (the date has 22 base signals in all sessions; the other 19 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-11-09 20:11:27 | 14885 | E | -1 | -1 |  | PASS | TAKEN
2026-11-09 22:13:05 | 14891 | E | -1 | -1 |  | PASS | TAKEN
2026-11-10 00:48:41 | 14898 | E | +1 | +1 |  | PASS | TAKEN
```

