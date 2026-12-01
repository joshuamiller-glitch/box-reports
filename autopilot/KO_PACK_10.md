# KO_PACK_10: RDO6: wicked-Renko 10 (corrected scale), levels VWAP-bands break (both sides) + VWAP side + EMA200 + bar delta + Supertrend, bracket 60 target / 60 stop, no time exit (EX-RDO2, 2026-12-01; research only, nothing on live/execution servers)

Status: CANDIDATE from the redo of the Asia knock-out population on corrected-scale bars (EX_REDO.md section 6 row, EX_RDO2.md exact read of set TL3_HF_RDO6): chosen on P0..P2 tape (2026-05-13..11-13 / 2025-11-13..2026-05-12 / 2025-05-13..11-12) from the Asia ladder population, passes net > 0 and >= 60% of P0 net per session in P1 and P2, long share 35-65% in P0-P2; exact engine all five periods positive: YES; both worst NQ quarters positive: YES (Aug-Oct 2023 6,881, Jan-Mar 2025 11,383). 42-month exact: net 122,337, max DD 14,243, return/DD 8.6. Weak spots: (1) this is the SIBLING of BOTH25 / KO_PACK_1 (same row and trigger, other filter set and 60 / 60 bracket), so the two are not independent evidence; (2) P1 drawdown is $14,243 against +$20,692 (R/DD 1.5); (3) exact captures 70-74% of the tape dollars in P1 / P2 (engine blocks, not a signal change) and the scale rule matters: under the full trading-date range rule (EX_REDO section 9) the tape P0 / P1 / P2 of this row-trigger pair fall to 34.0k / 20.3k / 17.3k (still positive); (4) the cell holds in both worst quarters with margin (+6,881, +11,383). Selected after seeing P0..P2 (in-sample for the pick; P3 / P4 and 2023 untouched). Not a build decision. Selection among the 7 exact-engine BOTH cells of RDO1..30: highest 42-month return/DD among cells that have no KO_PACK yet.

## Exact-engine record (set TL3_HF_RDO6_wrenko_10, 1 lot, book MF1, fee $4.84/trade; 42 months 2023-04..2026-10 without 2025-11; exact runs end 2026-10-30) beside the tape estimator (to 2026-11-13)
| period | exact net $ / max DD $ / R/DD | tape trades | tape net $ | tape max DD $ | tape R/DD | tape longs net $ | tape shorts net $ |
|---|---|---|---|---|---|---|---|
| P0 | 35,528 / 12,504 / 2.8 | 481 | 40,262 | 13,166 | 3.06 | 19,641 | 20,621 |
| P1 | 20,692 / 14,243 / 1.5 | 302 | 28,005 | 19,181 | 1.46 | 14,140 | 13,865 |
| P2 | 16,989 / 6,892 / 2.5 | 200 | 24,416 | 6,154 | 3.97 | 16,529 | 7,887 |
| P3 | 18,404 / 12,409 / 1.5 | 252 | 8,430 | 15,501 | 0.54 | 1,228 | 7,201 |
| P4 | 11,912 / 8,138 / 1.5 | 207 | 14,198 | 9,736 | 1.46 | 19,986 | -5,789 |

Exact P0 longs / shorts net $: 11,221 / 24,306; P1 10,197 / 10,495; P2 13,826 / 3,162; 42 months 69,313 / 53,024. Worst NQ quarters (net $ of the cell): Aug-Oct 2023 6,881, Jan-Mar 2025 11,383. Exact/tape ratio P0 (same months, EX_RDO2 T3) 0.98; exact trades / tape trades P0 424 / 450. Periods: P0 2026-05-13..11-13 (exact to 10-30), P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12 (tape periods cut on the entry timestamp, so a boundary trade can differ from the EX_REDO table by one trade).
Sleeve value (EX_RDO2 T4, 1 lot, daily grid): alone L3M 5,030, L6M 32,976, 42m 122,337; added to the live Asia row: 42m 1,192,590 (live 1,070,252), Asia max DD 53,382 (live 51,117); added to the v47 joint: 42m 4,701,212, joint max DD 99,994 (live 98,342), L3M joint DD 55,073 (live 53,509). It does not replace AS-NR7 / RSI / PNF (EX_RDO2 T4).

## Definitions
Cell: row `wrenko_10`, base `LAD_levels_vwap_bands_break_native_55298_both_WITH`, filter set `vwap+ema200+dlt+B_supertrend`, bracket `e_t60_s60_T0_cd5` (family e: target / stop in points as in the name, T0 = no time exit, cd5 = 5-bar cooldown; cd1 for families c / d).

## Bar row
* wrenko_10: wicked Renko bricks of B = max(2, round(10 x s_rng)) TICKS, s_rng = trailing 20-trade-date median of the daily range / R0 from the CORRECTED stats table (larger-UTC-piece rule of EX_SCALEFIX); reversal needs 2 bricks; several bricks on one print share known_ts; restart at session / contract change (no part bars). The observed |c-o| on 3 recent dates equals B (33, 33, 34 ticks).

## Triggers (grid registry modules, code/th_grid/<module>.py, signal_fn(bars, params) -> (side, bar_idx, sig_ts); edge events, evaluated on bar i with bars <= i)
* base_55298: trig_levels_vwap_bands | break_native | {"n": 2, "k": 0.25} | mode both (same trigger as KO_PACK_1 / BOTH25): second consecutive close beyond a VWAP +-1 / +-2 sd line of the 1-minute store by 0.25 x u.
## Filters (code/hf/hf_stack.build_words; all read AT THE SIGNAL BAR i close, causal, on the row's continuous bar series; long needs the condition true, short needs its mirror)
* vwap: close > session VWAP (short <), bit 0.
* ema200: close_i > EMA(close, span=200, adjust=False) (short: <), bit 2.
* dlt: bar delta > 0 for a long, < 0 for a short, bit 12.
* B_supertrend: trig_trend_supertrend.state_fn (plain, len 10, width 3.0): +1 long / -1 short, bit 13.
## Tape-blocked signal rule and bracket (code/hf/hf_core.py walk_multi + block_acc, identical to gcore2.walk1 on 2,400 test trades)
* entry: market order stamped known_ts + 1 s, filled at the first print at/after it + measured slip (autopilot/BAR_SLIPPAGE_TABLE.csv, 2 lots, session x bar family: price rows 'rng', activity rows 'vol'); one position at a time per cell; a signal is skipped while a trade is open or within the cooldown: cd1 = no new entry on the bar in which the exit happened (entry bar index must exceed the exit bar), cd5 = 5 bars after the exit's bar; cap none.
* bracket: stop = first print at or through the stop level, exit print minus/plus 1 tick; target = first print one tick THROUGH the target level, exit at the level; T0 = no time exit, every trade flat at the session end (Asia 02:00 ET) at the last print -/+ 1 tick (bell); T<m> = time exit m minutes after the fill, first print after it.
* fee $4.84 per lot round trip (0.242 pt); points x $20.
* NOTE: in the exact engine the same events are injected through th_majorf/mf_inject (uw_inject style, native stop/target bracket, engine fills): the engine blocks while a position is open and applies its gates (taken ~60% of tape signals in the RV template).


## VECTORS (generated from the corrected bar row + tape by code/ex_rdo2/ko_pack4v.py (= code/hf/ko_pack.py with the corrected-row loader) on the tape-estimator trade list of the EX_REDO run; the module state functions and filter bits are the ones the stacked run used)
### Trigger as coded
- module `th_grid/trig_levels_vwap_bands.py`, `signal_fn(b, par)`, par = {"n": 2, "k": 0.25} with variant = `break_native`, mode `both`, side convention of this cell: WITH (as the module emits); base tag `LAD_levels_vwap_bands_break_native_55298_both_WITH`
- module docstring:
```

```
- row `wrenko_10`: 1530782 bars
### Filters (mask M = 12293 binary 0b11000000000101; a signal passes iff (word & M) == M; word = WL for long, WS for short)
- bit 0: session VWAP side (close > / < vw, vw = trading-day volume-weighted hlc3)
- bit 2: close vs EMA200
- bit 12: bar delta (b.dlt) > 0 long / < 0 short
- bit 13: second trigger state trig_trend_supertrend: module.state_fn(b, DEFAULTS) == +1 long / -1 short; DEFAULTS={"variant": "plain", "len": 10, "width": 3.0}
- state is read at the SIGNAL BAR itself (index bar_idx = the bar whose closing print revealed the signal, known_ts); no look-ahead beyond that bar; part bars: only bars with part_ok & sess_ok & session code 0 (Asia) are eligible.
### Bracket / trade control (cell `e_t60_s60_T0_cd5`)
- family e: target 60 pt, stop 60 pt, time exit 0 min (0 = none, session end 02:00 ET flat), cooldown 5 completed bars after an exit, one position at a time, 1 lot; entry = first print >= known_ts + 1 s + measured slip (hf_core walk), stop fills at the first print at/through the level, target needs a print 1 tick THROUGH (HF_TGT_OFF=1); fee $4.84 per lot.
### Counts
- signals of the base trigger in Asia eligible bars: 19183; PASS the filter mask: 7113; trades in the tape list: 1741
### Last 30 PASSING signals, then the last 30 BLOCKED signals (state of each required condition; TAKEN = a trade exists in the tape list for that bar, else cooldown / open position / session rule)
```
2026-11-10 18:38:31 bar 1526255 side +1 o/h/l/c 27957.25/27965.50/27941.00/27965.50 dlt 110 vw 27919.43 ema100 27876.49 ema200 27821.83 ema500 27774.67 atr14 17.213 atr800 15.680 vr800 1.098 | b0=ok b2=ok b12=ok b13=ok | PASS TAKEN
2026-11-10 19:38:49 bar 1526277 side +1 o/h/l/c 27973.75/27982.00/27961.25/27982.00 dlt 4 vw 27939.75 ema100 27904.68 ema200 27848.23 ema500 27789.90 atr14 17.398 atr800 15.735 vr800 1.106 | b0=ok b2=ok b12=ok b13=ok | PASS -
2026-11-10 20:01:01 bar 1526284 side +1 o/h/l/c 28031.50/28040.00/28029.75/28039.75 dlt 75 vw 27954.13 ema100 27919.18 ema200 27859.52 ema500 27796.12 atr14 15.736 atr800 15.718 vr800 1.001 | b0=ok b2=ok b12=ok b13=ok | PASS -
2026-11-10 20:21:37 bar 1526304 side +1 o/h/l/c 28015.00/28023.25/28000.00/28023.25 dlt 61 vw 27965.00 ema100 27944.66 ema200 27884.41 ema500 27811.57 atr14 16.127 atr800 15.708 vr800 1.027 | b0=ok b2=ok b12=ok b13=ok | PASS TAKEN
2026-11-10 20:34:06 bar 1526310 side +1 o/h/l/c 28064.50/28073.25/28050.25/28072.75 dlt 139 vw 27976.82 ema100 27956.87 ema200 27894.20 ema500 27817.27 atr14 15.364 atr800 15.692 vr800 0.979 | b0=ok b2=ok b12=ok b13=ok | PASS -
2026-11-10 20:36:18 bar 1526312 side +1 o/h/l/c 28081.00/28089.25/28065.50/28089.25 dlt 34 vw 27980.27 ema100 27961.90 ema200 27897.98 ema500 27819.41 atr14 16.205 atr800 15.707 vr800 1.032 | b0=ok b2=ok b12=ok b13=ok | PASS -
2026-11-10 22:05:48 bar 1526348 side +1 o/h/l/c 28114.00/28122.25/28111.75/28122.25 dlt 35 vw 28026.42 ema100 28033.34 ema200 27959.45 ema500 27857.24 atr14 17.504 atr800 15.757 vr800 1.111 | b0=ok b2=ok b12=ok b13=ok | PASS TAKEN
2026-11-11 19:12:20 bar 1527311 side -1 o/h/l/c 28182.50/28187.75/28174.25/28174.25 dlt -24 vw 28220.46 ema100 28227.75 ema200 28255.39 ema500 28307.09 atr14 14.453 atr800 16.014 vr800 0.903 | b0=ok b2=ok b12=ok b13=ok | PASS TAKEN
2026-11-11 20:28:55 bar 1527366 side +1 o/h/l/c 28265.00/28274.00/28264.50/28273.25 dlt 25 vw 28222.19 ema100 28226.03 ema200 28242.26 ema500 28290.66 atr14 15.665 atr800 15.975 vr800 0.981 | b0=ok b2=ok b12=ok b13=ok | PASS TAKEN
2026-11-11 20:34:11 bar 1527369 side +1 o/h/l/c 28273.25/28281.75/28273.25/28281.50 dlt 67 vw 28223.07 ema100 28228.63 ema200 28243.09 ema500 28290.42 atr14 15.790 atr800 15.977 vr800 0.988 | b0=ok b2=ok b12=ok b13=ok | PASS -
2026-11-11 20:34:41 bar 1527371 side +1 o/h/l/c 28289.75/28298.00/28288.25/28298.00 dlt 26 vw 28223.37 ema100 28231.19 ema200 28244.10 ema500 28290.44 atr14 14.858 atr800 15.959 vr800 0.931 | b0=ok b2=ok b12=ok b13=ok | PASS -
2026-11-11 20:51:41 bar 1527388 side +1 o/h/l/c 28298.00/28306.25/28296.25/28306.25 dlt 50 vw 28227.01 ema100 28244.71 ema200 28249.34 ema500 28289.58 atr14 14.746 atr800 15.924 vr800 0.926 | b0=ok b2=ok b12=ok b13=ok | PASS -
2026-11-11 21:08:03 bar 1527393 side +1 o/h/l/c 28306.25/28314.50/28301.00/28314.50 dlt 28 vw 28230.33 ema100 28249.81 ema200 28251.72 ema500 28289.75 atr14 15.497 atr800 15.935 vr800 0.973 | b0=ok b2=ok b12=ok b13=ok | PASS -
2026-11-11 21:17:58 bar 1527398 side +1 o/h/l/c 28331.00/28339.25/28329.00/28339.25 dlt 52 vw 28234.47 ema100 28257.23 ema200 28255.43 ema500 28290.50 atr14 15.790 atr800 15.940 vr800 0.991 | b0=ok b2=ok b12=ok b13=ok | PASS -
2026-11-12 00:12:25 bar 1527484 side -1 o/h/l/c 28190.75/28191.50/28182.25/28182.50 dlt -48 vw 28246.21 ema100 28252.91 ema200 28259.26 ema500 28284.14 atr14 16.286 atr800 15.902 vr800 1.024 | b0=ok b2=ok b12=ok b13=ok | PASS TAKEN
2026-11-12 01:50:14 bar 1527534 side -1 o/h/l/c 28174.25/28178.50/28166.00/28166.00 dlt -29 vw 28234.78 ema100 28205.75 ema200 28226.65 ema500 28264.39 atr14 15.859 atr800 15.905 vr800 0.997 | b0=ok b2=ok b12=ok b13=ok | PASS -
2026-11-12 18:38:11 bar 1529004 side +1 o/h/l/c 28543.75/28552.75/28540.00/28552.25 dlt 54 vw 28485.70 ema100 28429.82 ema200 28422.09 ema500 28419.01 atr14 14.331 atr800 15.625 vr800 0.917 | b0=ok b2=ok b12=ok b13=ok | PASS TAKEN
2026-11-12 18:42:11 bar 1529009 side +1 o/h/l/c 28569.25/28577.75/28569.25/28577.75 dlt 65 vw 28496.78 ema100 28442.15 ema200 28428.78 ema500 28421.79 atr14 13.910 atr800 15.611 vr800 0.891 | b0=ok b2=ok b12=ok b13=ok | PASS -
2026-11-12 19:01:06 bar 1529029 side +1 o/h/l/c 28569.25/28578.25/28569.25/28577.75 dlt 23 vw 28521.74 ema100 28480.81 ema200 28452.58 ema500 28432.45 atr14 14.759 atr800 15.597 vr800 0.946 | b0=ok b2=ok b12=ok b13=ok | PASS -
2026-11-12 19:07:01 bar 1529034 side +1 o/h/l/c 28577.75/28586.50/28576.00/28586.25 dlt 61 vw 28527.46 ema100 28489.88 ema200 28458.60 ema500 28435.29 atr14 14.964 atr800 15.598 vr800 0.959 | b0=ok b2=ok b12=ok b13=ok | PASS -
2026-11-12 19:14:09 bar 1529040 side +1 o/h/l/c 28577.75/28586.50/28576.75/28586.25 dlt 57 vw 28529.69 ema100 28498.88 ema200 28465.05 ema500 28438.47 atr14 15.176 atr800 15.598 vr800 0.973 | b0=ok b2=ok b12=ok b13=ok | PASS -
2026-11-12 20:05:31 bar 1529065 side -1 o/h/l/c 28458.75/28458.75/28450.25/28450.25 dlt -34 vw 28520.94 ema100 28496.44 ema200 28471.61 ema500 28443.94 atr14 15.546 atr800 15.604 vr800 0.996 | b0=ok b2=ok b12=ok b13=ok | PASS TAKEN
2026-11-12 21:01:22 bar 1529101 side +1 o/h/l/c 28569.25/28578.00/28559.50/28577.75 dlt 60 vw 28525.00 ema100 28516.65 ema200 28490.20 ema500 28455.68 atr14 15.922 atr800 15.596 vr800 1.021 | b0=ok b2=ok b12=ok b13=ok | PASS TAKEN
2026-11-12 21:52:59 bar 1529133 side -1 o/h/l/c 28475.75/28486.50/28467.00/28467.25 dlt -47 vw 28525.02 ema100 28514.74 ema200 28496.75 ema500 28462.80 atr14 15.333 atr800 15.595 vr800 0.983 | b0=ok b2=ok b12=ok b13=ok | PASS TAKEN
2026-11-12 22:09:10 bar 1529141 side -1 o/h/l/c 28475.75/28477.50/28466.25/28467.25 dlt -56 vw 28523.54 ema100 28510.81 ema200 28496.10 ema500 28463.61 atr14 14.610 atr800 15.582 vr800 0.938 | b0=ok b2=ok b12=ok b13=ok | PASS -
2026-11-12 22:22:46 bar 1529148 side -1 o/h/l/c 28433.25/28440.75/28424.75/28424.75 dlt -103 vw 28519.92 ema100 28501.74 ema200 28492.41 ema500 28463.00 atr14 15.230 atr800 15.584 vr800 0.977 | b0=ok b2=ok b12=ok b13=ok | PASS -
2026-11-12 22:51:09 bar 1529162 side -1 o/h/l/c 28399.25/28399.25/28390.75/28390.75 dlt -42 vw 28510.28 ema100 28477.55 ema200 28480.71 ema500 28459.73 atr14 16.545 atr800 15.615 vr800 1.060 | b0=ok b2=ok b12=ok b13=ok | PASS TAKEN
2026-11-12 23:18:22 bar 1529182 side -1 o/h/l/c 28348.25/28351.50/28339.75/28339.75 dlt -64 vw 28495.54 ema100 28435.47 ema200 28457.03 ema500 28451.31 atr14 15.916 atr800 15.610 vr800 1.020 | b0=ok b2=ok b12=ok b13=ok | PASS TAKEN
2026-11-13 00:53:50 bar 1529216 side -1 o/h/l/c 28297.25/28299.50/28288.00/28288.75 dlt -102 vw 28469.00 ema100 28391.80 ema200 28425.97 ema500 28438.51 atr14 16.708 atr800 15.680 vr800 1.066 | b0=ok b2=ok b12=ok b13=ok | PASS -
2026-11-13 01:01:13 bar 1529221 side -1 o/h/l/c 28271.75/28277.25/28263.25/28263.25 dlt -25 vw 28463.24 ema100 28380.68 ema200 28418.61 ema500 28435.27 atr14 16.894 atr800 15.688 vr800 1.077 | b0=ok b2=ok b12=ok b13=ok | PASS -
--- blocked ---
2026-11-11 21:38:36 bar 1527417 side -1 o/h/l/c 28331.00/28336.00/28322.75/28322.75 dlt -26 vw 28242.49 ema100 28283.49 ema200 28270.17 ema500 28294.19 atr14 14.882 atr800 15.911 vr800 0.935 | b0=NO b2=NO b12=ok b13=ok | BLOCK -
2026-11-11 21:47:34 bar 1527424 side +1 o/h/l/c 28298.00/28306.25/28296.50/28306.25 dlt 77 vw 28244.53 ema100 28285.52 ema200 28272.13 ema500 28294.32 atr14 14.093 atr800 15.886 vr800 0.887 | b0=ok b2=ok b12=ok b13=NO | BLOCK -
2026-11-11 22:01:11 bar 1527427 side +1 o/h/l/c 28306.25/28314.50/28290.25/28314.50 dlt 2 vw 28246.12 ema100 28286.57 ema200 28273.06 ema500 28294.43 atr14 15.281 atr800 15.901 vr800 0.961 | b0=ok b2=ok b12=ok b13=NO | BLOCK -
2026-11-11 22:15:27 bar 1527434 side -1 o/h/l/c 28289.75/28294.00/28281.25/28281.50 dlt -54 vw 28248.34 ema100 28289.06 ema200 28275.28 ema500 28294.76 atr14 15.019 atr800 15.890 vr800 0.945 | b0=NO b2=NO b12=ok b13=ok | BLOCK -
2026-11-12 00:06:13 bar 1527481 side +1 o/h/l/c 28207.25/28215.50/28207.25/28215.50 dlt 24 vw 28246.73 ema100 28256.76 ema200 28261.35 ema500 28285.27 atr14 16.346 atr800 15.900 vr800 1.028 | b0=NO b2=NO b12=ok b13=NO | BLOCK -
2026-11-12 00:20:00 bar 1527490 side +1 o/h/l/c 28166.00/28174.25/28163.25/28174.25 dlt 27 vw 28244.58 ema100 28242.93 ema200 28253.75 ema500 28281.31 atr14 15.294 atr800 15.884 vr800 0.963 | b0=NO b2=NO b12=ok b13=NO | BLOCK -
2026-11-12 00:25:30 bar 1527494 side +1 o/h/l/c 28166.00/28174.25/28166.00/28174.25 dlt 11 vw 28243.53 ema100 28236.71 ema200 28250.15 ema500 28279.41 atr14 15.414 atr800 15.884 vr800 0.970 | b0=NO b2=NO b12=ok b13=NO | BLOCK -
2026-11-12 00:33:08 bar 1527499 side +1 o/h/l/c 28157.75/28166.50/28148.50/28166.00 dlt 13 vw 28241.98 ema100 28228.89 ema200 28245.49 ema500 28276.94 atr14 16.386 atr800 15.901 vr800 1.031 | b0=NO b2=NO b12=ok b13=NO | BLOCK -
2026-11-12 00:37:58 bar 1527503 side +1 o/h/l/c 28157.75/28166.00/28152.00/28166.00 dlt 8 vw 28241.44 ema100 28223.11 ema200 28241.89 ema500 28274.98 atr14 16.553 atr800 15.907 vr800 1.041 | b0=NO b2=NO b12=ok b13=NO | BLOCK -
2026-11-12 01:01:51 bar 1527511 side +1 o/h/l/c 28157.75/28166.00/28151.00/28166.00 dlt 61 vw 28238.32 ema100 28213.13 ema200 28235.26 ema500 28271.22 atr14 16.836 atr800 15.918 vr800 1.058 | b0=NO b2=NO b12=ok b13=NO | BLOCK -
2026-11-12 01:11:30 bar 1527518 side +1 o/h/l/c 28199.00/28207.25/28199.00/28207.25 dlt 80 vw 28237.19 ema100 28210.26 ema200 28232.26 ema500 28269.00 atr14 15.432 atr800 15.894 vr800 0.971 | b0=NO b2=NO b12=ok b13=ok | BLOCK -
2026-11-12 01:37:55 bar 1527529 side +1 o/h/l/c 28190.75/28199.00/28182.50/28199.00 dlt 24 vw 28235.62 ema100 28208.06 ema200 28228.84 ema500 28266.02 atr14 16.034 atr800 15.907 vr800 1.008 | b0=NO b2=NO b12=ok b13=ok | BLOCK -
2026-11-12 01:59:06 bar 1527537 side +1 o/h/l/c 28190.75/28200.00/28187.75/28199.00 dlt 23 vw 28234.26 ema100 28204.88 ema200 28225.59 ema500 28263.52 atr14 15.847 atr800 15.905 vr800 0.996 | b0=NO b2=NO b12=ok b13=NO | BLOCK -
2026-11-12 18:43:26 bar 1529014 side -1 o/h/l/c 28586.25/28586.75/28577.00/28577.75 dlt -58 vw 28509.65 ema100 28456.18 ema200 28436.62 ema500 28425.11 atr14 14.624 atr800 15.614 vr800 0.937 | b0=NO b2=NO b12=ok b13=NO | BLOCK -
2026-11-12 18:46:44 bar 1529020 side -1 o/h/l/c 28552.25/28554.00/28543.75/28543.75 dlt -48 vw 28515.93 ema100 28467.66 ema200 28443.68 ema500 28428.26 atr14 14.260 atr800 15.598 vr800 0.914 | b0=NO b2=NO b12=ok b13=ok | BLOCK -
2026-11-12 19:08:02 bar 1529037 side -1 o/h/l/c 28560.75/28560.75/28551.75/28552.25 dlt -35 vw 28528.07 ema100 28494.00 ema200 28461.62 ema500 28436.79 atr14 14.633 atr800 15.590 vr800 0.939 | b0=NO b2=NO b12=ok b13=NO | BLOCK -
2026-11-12 19:18:19 bar 1529042 side -1 o/h/l/c 28569.25/28572.25/28560.75/28560.75 dlt -18 vw 28532.10 ema100 28501.47 ema200 28467.03 ema500 28439.48 atr14 15.515 atr800 15.603 vr800 0.994 | b0=NO b2=NO b12=ok b13=NO | BLOCK -
2026-11-12 19:39:19 bar 1529052 side -1 o/h/l/c 28484.25/28491.50/28475.75/28475.75 dlt 89 vw 28528.78 ema100 28503.49 ema200 28471.43 ema500 28442.39 atr14 15.218 atr800 15.597 vr800 0.976 | b0=ok b2=NO b12=NO b13=ok | BLOCK -
2026-11-12 20:04:27 bar 1529062 side -1 o/h/l/c 28467.25/28471.75/28458.50/28458.75 dlt 6 vw 28521.85 ema100 28498.61 ema200 28471.92 ema500 28443.73 atr14 15.500 atr800 15.602 vr800 0.993 | b0=ok b2=ok b12=NO b13=ok | BLOCK -
2026-11-12 20:10:54 bar 1529069 side +1 o/h/l/c 28484.25/28492.75/28470.00/28492.75 dlt 61 vw 28519.22 ema100 28495.20 ema200 28471.95 ema500 28444.52 atr14 16.058 atr800 15.614 vr800 1.028 | b0=NO b2=ok b12=ok b13=NO | BLOCK -
2026-11-12 20:13:52 bar 1529074 side +1 o/h/l/c 28492.75/28501.25/28489.50/28501.25 dlt 37 vw 28518.46 ema100 28494.80 ema200 28472.88 ema500 28445.44 atr14 16.069 atr800 15.617 vr800 1.029 | b0=NO b2=ok b12=ok b13=ok | BLOCK -
2026-11-12 20:25:41 bar 1529088 side -1 o/h/l/c 28552.25/28555.00/28543.75/28543.75 dlt -55 vw 28520.25 ema100 28505.12 ema200 28481.18 ema500 28450.38 atr14 14.444 atr800 15.578 vr800 0.927 | b0=NO b2=NO b12=ok b13=NO | BLOCK -
2026-11-12 20:34:38 bar 1529093 side -1 o/h/l/c 28543.75/28543.75/28535.25/28535.25 dlt -16 vw 28521.47 ema100 28508.95 ema200 28484.32 ema500 28452.26 atr14 15.156 atr800 15.587 vr800 0.972 | b0=NO b2=NO b12=ok b13=NO | BLOCK -
2026-11-12 20:41:32 bar 1529098 side -1 o/h/l/c 28552.25/28560.25/28543.50/28543.75 dlt 3 vw 28522.34 ema100 28513.39 ema200 28487.79 ema500 28454.30 atr14 14.999 atr800 15.581 vr800 0.963 | b0=NO b2=NO b12=NO b13=NO | BLOCK -
2026-11-12 21:08:11 bar 1529103 side -1 o/h/l/c 28560.75/28567.75/28552.25/28552.25 dlt -62 vw 28526.10 ema100 28518.21 ema200 28491.52 ema500 28456.48 atr14 16.262 atr800 15.603 vr800 1.042 | b0=NO b2=NO b12=ok b13=NO | BLOCK -
2026-11-12 21:28:00 bar 1529119 side +1 o/h/l/c 28501.25/28510.00/28496.75/28509.75 dlt 127 vw 28525.87 ema100 28517.66 ema200 28495.28 ema500 28460.26 atr14 15.657 atr800 15.602 vr800 1.004 | b0=NO b2=ok b12=ok b13=NO | BLOCK -
2026-11-12 22:00:35 bar 1529136 side +1 o/h/l/c 28492.75/28501.25/28482.50/28501.25 dlt 22 vw 28524.19 ema100 28513.47 ema200 28496.63 ema500 28463.16 atr14 15.891 atr800 15.605 vr800 1.018 | b0=NO b2=ok b12=ok b13=NO | BLOCK -
2026-11-12 23:32:42 bar 1529188 side +1 o/h/l/c 28373.75/28382.25/28358.00/28382.25 dlt 25 vw 28491.44 ema100 28427.87 ema200 28451.86 ema500 28449.34 atr14 17.453 atr800 15.641 vr800 1.116 | b0=NO b2=NO b12=ok b13=ok | BLOCK -
2026-11-13 00:36:06 bar 1529209 side +1 o/h/l/c 28331.25/28340.00/28331.25/28339.75 dlt 20 vw 28475.34 ema100 28403.72 ema200 28434.18 ema500 28442.07 atr14 15.964 atr800 15.656 vr800 1.020 | b0=NO b2=NO b12=ok b13=NO | BLOCK -
2026-11-13 01:19:18 bar 1529223 side +1 o/h/l/c 28280.25/28289.75/28277.00/28288.75 dlt 71 vw 28453.88 ema100 28376.91 ema200 28415.96 ema500 28434.07 atr14 17.003 atr800 15.694 vr800 1.083 | b0=NO b2=NO b12=ok b13=NO | BLOCK -
```
### 60 bars ending at the last PASS signal bar (2026-11-13 01:01:13): every intermediate value
```
bar | close ts ET | o | h | l | c | dlt | vw | ema100 | ema200 | ema500 | tr | atr14 | atr800 | vr800 | supertrend | macd | psar | adx_di | heikin | hma_turn | kama | ma_ema
1529162 | 2026-11-12 22:51:09 | 28399.25 | 28399.25 | 28390.75 | 28390.75 | -42 | 28510.28 | 28477.55 | 28480.71 | 28459.73 | 8.50 | 16.545 | 15.615 | 1.060 | -1 +1 +1 +1 -1 +1 -1 -1
1529163 | 2026-11-12 22:51:43 | 28390.75 | 28394.00 | 28382.25 | 28382.25 | -67 | 28509.90 | 28475.67 | 28479.73 | 28459.42 | 11.75 | 16.203 | 15.610 | 1.038 | -1 +1 -1 +1 -1 -1 -1 -1
1529164 | 2026-11-12 22:52:05 | 28382.25 | 28383.00 | 28373.50 | 28373.75 | -32 | 28509.50 | 28473.65 | 28478.67 | 28459.08 | 9.50 | 15.724 | 15.603 | 1.008 | -1 +1 -1 +1 -1 -1 -1 -1
1529165 | 2026-11-12 22:52:15 | 28373.75 | 28374.25 | 28365.25 | 28365.25 | -16 | 28509.30 | 28471.50 | 28477.54 | 28458.70 | 9.00 | 15.244 | 15.595 | 0.978 | -1 -1 -1 +1 -1 -1 -1 -1
1529166 | 2026-11-12 22:55:56 | 28365.25 | 28374.25 | 28356.75 | 28356.75 | -39 | 28507.58 | 28469.23 | 28476.34 | 28458.30 | 17.50 | 15.405 | 15.597 | 0.988 | -1 -1 -1 +1 -1 -1 -1 -1
1529167 | 2026-11-12 23:00:06 | 28356.75 | 28369.25 | 28348.25 | 28348.25 | -82 | 28505.71 | 28466.83 | 28475.07 | 28457.86 | 21.00 | 15.805 | 15.604 | 1.013 | -1 -1 -1 +1 -1 -1 -1 -1
1529168 | 2026-11-12 23:00:20 | 28348.25 | 28350.75 | 28339.75 | 28339.75 | -61 | 28505.37 | 28464.32 | 28473.72 | 28457.38 | 11.00 | 15.461 | 15.598 | 0.991 | -1 -1 -1 +1 -1 -1 -1 -1
1529169 | 2026-11-12 23:00:51 | 28339.75 | 28345.75 | 28331.25 | 28331.25 | -57 | 28504.86 | 28461.68 | 28472.30 | 28456.88 | 14.50 | 15.393 | 15.597 | 0.987 | -1 -1 -1 +1 -1 -1 -1 -1
1529170 | 2026-11-12 23:01:59 | 28331.25 | 28336.00 | 28322.75 | 28322.75 | 7 | 28504.04 | 28458.93 | 28470.81 | 28456.35 | 13.25 | 15.240 | 15.594 | 0.977 | -1 -1 -1 +1 -1 -1 -1 -1
1529171 | 2026-11-12 23:03:21 | 28331.25 | 28339.75 | 28315.25 | 28339.75 | 17 | 28502.44 | 28456.57 | 28469.51 | 28455.88 | 24.50 | 15.901 | 15.605 | 1.019 | -1 -1 -1 +1 -1 -1 -1 -1
1529172 | 2026-11-12 23:03:37 | 28339.75 | 28348.25 | 28338.25 | 28348.25 | 3 | 28502.13 | 28454.43 | 28468.30 | 28455.45 | 10.00 | 15.480 | 15.598 | 0.992 | -1 -1 -1 +1 -1 -1 -1 -1
1529173 | 2026-11-12 23:04:09 | 28348.25 | 28356.75 | 28343.50 | 28356.75 | 70 | 28501.64 | 28452.49 | 28467.19 | 28455.06 | 13.25 | 15.320 | 15.595 | 0.982 | -1 +1 +1 +1 -1 +1 -1 -1
1529174 | 2026-11-12 23:04:30 | 28356.75 | 28365.25 | 28351.75 | 28365.25 | 59 | 28501.29 | 28450.76 | 28466.18 | 28454.70 | 13.50 | 15.190 | 15.592 | 0.974 | -1 +1 +1 +1 +1 +1 -1 -1
1529175 | 2026-11-12 23:06:34 | 28356.75 | 28373.00 | 28347.50 | 28348.25 | -72 | 28499.90 | 28448.73 | 28465.01 | 28454.27 | 25.50 | 15.927 | 15.605 | 1.021 | -1 +1 +1 +1 +1 +1 -1 -1
1529176 | 2026-11-12 23:07:51 | 28348.25 | 28360.25 | 28339.50 | 28339.75 | -66 | 28499.16 | 28446.58 | 28463.76 | 28453.82 | 20.75 | 16.271 | 15.611 | 1.042 | -1 +1 +1 +1 +1 +1 -1 -1
1529177 | 2026-11-12 23:08:35 | 28339.75 | 28346.00 | 28331.25 | 28331.25 | -21 | 28498.82 | 28444.29 | 28462.44 | 28453.33 | 14.75 | 16.163 | 15.610 | 1.035 | -1 +1 +1 +1 +1 +1 -1 -1
1529178 | 2026-11-12 23:13:19 | 28339.75 | 28348.75 | 28327.50 | 28348.25 | 80 | 28497.39 | 28442.39 | 28461.30 | 28452.91 | 21.25 | 16.526 | 15.617 | 1.058 | -1 +1 +1 +1 -1 +1 -1 -1
1529179 | 2026-11-12 23:15:40 | 28348.25 | 28357.00 | 28340.50 | 28356.75 | 25 | 28496.70 | 28440.70 | 28460.26 | 28452.52 | 16.50 | 16.524 | 15.618 | 1.058 | -1 +1 +1 +1 -1 +1 -1 -1
1529180 | 2026-11-12 23:15:51 | 28356.75 | 28365.25 | 28356.00 | 28365.25 | 59 | 28496.50 | 28439.20 | 28459.32 | 28452.18 | 9.25 | 16.005 | 15.610 | 1.025 | -1 +1 +1 +1 -1 +1 -1 +1
1529181 | 2026-11-12 23:16:23 | 28356.75 | 28365.75 | 28346.50 | 28348.25 | 1 | 28496.24 | 28437.40 | 28458.21 | 28451.76 | 19.25 | 16.236 | 15.615 | 1.040 | -1 +1 +1 +1 +1 +1 -1 -1
1529182 | 2026-11-12 23:18:22 | 28348.25 | 28351.50 | 28339.75 | 28339.75 | -64 | 28495.54 | 28435.47 | 28457.03 | 28451.31 | 11.75 | 15.916 | 15.610 | 1.020 | -1 +1 +1 +1 +1 -1 -1 -1
1529183 | 2026-11-12 23:19:31 | 28348.25 | 28358.00 | 28339.50 | 28356.75 | 32 | 28495.11 | 28433.91 | 28456.04 | 28450.94 | 18.50 | 16.101 | 15.613 | 1.031 | -1 +1 +1 +1 +1 +1 -1 -1
1529184 | 2026-11-12 23:19:48 | 28356.75 | 28365.25 | 28356.75 | 28365.25 | 16 | 28495.02 | 28432.55 | 28455.13 | 28450.59 | 8.50 | 15.558 | 15.605 | 0.997 | -1 +1 +1 +1 +1 +1 -1 +1
1529185 | 2026-11-12 23:21:21 | 28365.25 | 28373.75 | 28353.75 | 28373.75 | 24 | 28494.47 | 28431.38 | 28454.32 | 28450.29 | 20.00 | 15.875 | 15.610 | 1.017 | -1 +1 +1 +1 +1 +1 +1 +1
1529186 | 2026-11-12 23:23:24 | 28365.25 | 28379.00 | 28356.50 | 28356.75 | -6 | 28493.65 | 28429.91 | 28453.35 | 28449.91 | 22.50 | 16.348 | 15.619 | 1.047 | -1 +1 +1 +1 +1 +1 -1 -1
1529187 | 2026-11-12 23:28:33 | 28365.25 | 28374.00 | 28349.50 | 28373.75 | -25 | 28492.43 | 28428.79 | 28452.56 | 28449.61 | 24.50 | 16.930 | 15.630 | 1.083 | -1 +1 +1 -1 +1 +1 +1 +1
1529188 | 2026-11-12 23:32:42 | 28373.75 | 28382.25 | 28358.00 | 28382.25 | 25 | 28491.44 | 28427.87 | 28451.86 | 28449.34 | 24.25 | 17.453 | 15.641 | 1.116 | +1 +1 +1 +1 +1 +1 +1 +1
1529189 | 2026-11-12 23:40:05 | 28373.75 | 28387.00 | 28365.25 | 28365.25 | -21 | 28490.07 | 28426.63 | 28451.00 | 28449.00 | 21.75 | 17.760 | 15.648 | 1.135 | +1 +1 +1 +1 +1 +1 -1 +1
1529190 | 2026-11-12 23:41:18 | 28365.25 | 28368.25 | 28356.75 | 28356.75 | -59 | 28489.60 | 28425.25 | 28450.06 | 28448.64 | 11.50 | 17.313 | 15.643 | 1.107 | +1 +1 +1 -1 +1 +1 -1 -1
1529191 | 2026-11-12 23:46:23 | 28365.25 | 28374.25 | 28349.50 | 28373.75 | 57 | 28488.42 | 28424.23 | 28449.30 | 28448.34 | 24.75 | 17.844 | 15.654 | 1.140 | +1 +1 -1 -1 +1 +1 +1 +1
1529192 | 2026-11-12 23:50:28 | 28373.75 | 28382.25 | 28363.25 | 28382.25 | 38 | 28487.78 | 28423.40 | 28448.63 | 28448.07 | 19.00 | 17.927 | 15.659 | 1.145 | +1 +1 -1 -1 +1 +1 +1 +1
1529193 | 2026-11-12 23:51:14 | 28382.25 | 28390.75 | 28374.75 | 28390.75 | 67 | 28487.55 | 28422.75 | 28448.06 | 28447.84 | 16.00 | 17.789 | 15.659 | 1.136 | +1 +1 +1 -1 +1 +1 +1 +1
1529194 | 2026-11-12 23:52:33 | 28390.75 | 28399.25 | 28388.00 | 28399.25 | 10 | 28487.12 | 28422.29 | 28447.57 | 28447.65 | 11.25 | 17.322 | 15.653 | 1.107 | +1 +1 +1 -1 +1 +1 +1 +1
1529195 | 2026-11-12 23:55:13 | 28390.75 | 28399.50 | 28382.25 | 28382.25 | -3 | 28486.71 | 28421.49 | 28446.92 | 28447.39 | 17.25 | 17.317 | 15.655 | 1.106 | +1 +1 +1 -1 +1 +1 +1 +1
1529196 | 2026-11-12 23:57:14 | 28382.25 | 28391.25 | 28373.75 | 28373.75 | 20 | 28486.36 | 28420.55 | 28446.20 | 28447.10 | 17.50 | 17.330 | 15.658 | 1.107 | +1 +1 +1 -1 +1 +1 +1 +1
1529197 | 2026-11-12 23:57:50 | 28373.75 | 28376.50 | 28365.25 | 28365.25 | -15 | 28486.16 | 28419.45 | 28445.39 | 28446.77 | 11.25 | 16.896 | 15.652 | 1.079 | +1 +1 +1 -1 +1 -1 -1 -1
1529198 | 2026-11-12 23:58:28 | 28365.25 | 28370.00 | 28356.75 | 28356.75 | 4 | 28485.87 | 28418.21 | 28444.51 | 28446.41 | 13.25 | 16.635 | 15.649 | 1.063 | +1 +1 -1 -1 -1 -1 -1 -1
1529199 | 2026-11-13 00:09:59 | 28365.25 | 28375.00 | 28349.00 | 28373.75 | -21 | 28483.33 | 28417.33 | 28443.80 | 28446.12 | 26.00 | 17.304 | 15.662 | 1.105 | +1 +1 -1 -1 -1 -1 +1 +1
1529200 | 2026-11-13 00:11:32 | 28373.75 | 28383.00 | 28366.00 | 28382.25 | 13 | 28483.02 | 28416.64 | 28443.19 | 28445.86 | 17.00 | 17.282 | 15.664 | 1.103 | +1 +1 -1 -1 -1 -1 +1 +1
1529201 | 2026-11-13 00:13:45 | 28373.75 | 28383.25 | 28365.25 | 28365.25 | -20 | 28482.79 | 28415.62 | 28442.42 | 28445.54 | 18.00 | 17.334 | 15.667 | 1.106 | +1 +1 -1 -1 -1 -1 -1 -1
1529202 | 2026-11-13 00:18:25 | 28365.25 | 28378.75 | 28356.00 | 28356.75 | -16 | 28482.26 | 28414.45 | 28441.56 | 28445.19 | 22.75 | 17.721 | 15.676 | 1.130 | +1 -1 -1 -1 -1 -1 -1 -1
1529203 | 2026-11-13 00:18:51 | 28356.75 | 28356.75 | 28348.25 | 28348.25 | -62 | 28482.05 | 28413.14 | 28440.63 | 28444.80 | 8.50 | 17.062 | 15.667 | 1.089 | +1 -1 -1 -1 -1 -1 -1 -1
1529204 | 2026-11-13 00:22:28 | 28348.25 | 28356.50 | 28339.50 | 28339.75 | -183 | 28480.53 | 28411.69 | 28439.63 | 28444.38 | 17.00 | 17.058 | 15.668 | 1.089 | -1 -1 -1 -1 -1 -1 -1 -1
1529205 | 2026-11-13 00:30:16 | 28339.75 | 28347.75 | 28330.75 | 28331.25 | -206 | 28478.10 | 28410.10 | 28438.55 | 28443.93 | 17.00 | 17.053 | 15.670 | 1.088 | -1 -1 -1 -1 -1 -1 -1 -1
1529206 | 2026-11-13 00:30:24 | 28331.25 | 28331.50 | 28322.75 | 28322.75 | -81 | 28477.66 | 28408.37 | 28437.40 | 28443.45 | 8.75 | 16.460 | 15.661 | 1.051 | -1 -1 -1 -1 -1 -1 -1 -1
1529207 | 2026-11-13 00:34:00 | 28322.75 | 28330.75 | 28314.25 | 28314.25 | -133 | 28475.99 | 28406.50 | 28436.17 | 28442.93 | 16.50 | 16.463 | 15.662 | 1.051 | -1 -1 -1 -1 -1 -1 -1 -1
1529208 | 2026-11-13 00:36:02 | 28322.75 | 28331.25 | 28314.00 | 28331.25 | 42 | 28475.41 | 28405.01 | 28435.13 | 28442.49 | 17.25 | 16.519 | 15.664 | 1.055 | -1 -1 -1 -1 -1 -1 -1 -1
1529209 | 2026-11-13 00:36:06 | 28331.25 | 28340.00 | 28331.25 | 28339.75 | 20 | 28475.34 | 28403.72 | 28434.18 | 28442.07 | 8.75 | 15.964 | 15.656 | 1.020 | -1 -1 -1 -1 -1 -1 -1 -1
1529210 | 2026-11-13 00:37:30 | 28331.25 | 28344.00 | 28322.75 | 28322.75 | -12 | 28474.93 | 28402.12 | 28433.07 | 28441.60 | 21.25 | 16.342 | 15.663 | 1.043 | -1 -1 -1 -1 -1 -1 -1 -1
1529211 | 2026-11-13 00:40:39 | 28331.25 | 28340.00 | 28314.50 | 28339.75 | 14 | 28474.03 | 28400.88 | 28432.14 | 28441.19 | 25.50 | 16.996 | 15.675 | 1.084 | -1 -1 -1 -1 -1 +1 -1 -1
1529212 | 2026-11-13 00:41:56 | 28331.25 | 28340.25 | 28322.25 | 28322.75 | -51 | 28473.58 | 28399.33 | 28431.06 | 28440.72 | 18.00 | 17.068 | 15.678 | 1.089 | -1 -1 -1 -1 -1 +1 -1 -1
1529213 | 2026-11-13 00:47:10 | 28322.75 | 28339.25 | 28314.00 | 28314.25 | -37 | 28472.52 | 28397.65 | 28429.89 | 28440.21 | 25.25 | 17.652 | 15.690 | 1.125 | -1 -1 -1 -1 -1 -1 -1 -1
1529214 | 2026-11-13 00:48:04 | 28314.25 | 28317.25 | 28305.75 | 28305.75 | -123 | 28471.79 | 28395.83 | 28428.66 | 28439.68 | 11.50 | 17.213 | 15.685 | 1.097 | -1 -1 -1 -1 -1 -1 -1 -1
1529215 | 2026-11-13 00:51:25 | 28305.75 | 28313.00 | 28297.25 | 28297.25 | -144 | 28470.24 | 28393.88 | 28427.35 | 28439.11 | 15.75 | 17.108 | 15.685 | 1.091 | -1 -1 -1 -1 -1 -1 -1 -1
1529216 | 2026-11-13 00:53:50 | 28297.25 | 28299.50 | 28288.00 | 28288.75 | -102 | 28469.00 | 28391.80 | 28425.97 | 28438.51 | 11.50 | 16.708 | 15.680 | 1.066 | -1 -1 -1 -1 -1 -1 -1 -1
1529217 | 2026-11-13 00:55:00 | 28288.75 | 28292.75 | 28280.25 | 28280.25 | -74 | 28468.15 | 28389.59 | 28424.52 | 28437.88 | 12.50 | 16.407 | 15.676 | 1.047 | -1 -1 -1 -1 -1 -1 -1 -1
1529218 | 2026-11-13 00:55:37 | 28280.25 | 28282.50 | 28271.50 | 28271.75 | -109 | 28467.31 | 28387.25 | 28423.00 | 28437.21 | 11.00 | 16.021 | 15.670 | 1.022 | -1 -1 -1 -1 -1 -1 -1 -1
1529219 | 2026-11-13 00:57:29 | 28280.25 | 28288.75 | 28264.00 | 28288.75 | 8 | 28465.39 | 28385.30 | 28421.67 | 28436.62 | 24.75 | 16.644 | 15.681 | 1.061 | -1 -1 -1 -1 -1 -1 -1 -1
1529220 | 2026-11-13 01:00:11 | 28280.25 | 28294.75 | 28271.50 | 28271.75 | -42 | 28463.83 | 28383.05 | 28420.17 | 28435.96 | 23.25 | 17.116 | 15.691 | 1.091 | -1 -1 -1 -1 -1 -1 -1 -1
1529221 | 2026-11-13 01:01:13 | 28271.75 | 28277.25 | 28263.25 | 28263.25 | -25 | 28463.24 | 28380.68 | 28418.61 | 28435.27 | 14.00 | 16.894 | 15.688 | 1.077 | -1 -1 -1 -1 -1 -1 -1 -1
```

## EX-RDO2 CODE-LEVEL DEFINITIONS (format of KO_PACK_1..8 / directive autopilot/DIRECTIVE_20261201_0318Z.md; code/ex_rdo2/ko_pack4.py regenerates the appendix; every own recompute is asserted equal to the module output)
### EX-RDO2 appendix generated by code/ex_rdo2/ko_pack4.py (same pattern as code/hf/ko_pack2.py, corrected-scale rows via redo_patch) (pack 202, row wrenko_10, 1530782 bars, row first bar 2023-04-02 18:00:00 ET, last bar 2026-11-13 16:59:53 ET; base LAD_levels_vwap_bands_break_native_55298_both_WITH; filter set vwap+ema200+dlt+B_supertrend; mask 12293)
- last PASS signal bar of this run = 1529221 (2026-11-13 01:01:13 ET); base signals in eligible Asia bars 19183, pass 7113 (same counts as the pack above if equal to the Counts line)
#### Item 4: trig_levels_vwap_bands, variant break_native, {n 2, k 0.25} as coded
- th_grid/trig_levels_vwap_bands.py is a 4-line shim to th_grid/triggers_d/lv_vwap_bands.py (module docstring: "W-GRIDD family D level trigger: vwap_bands. +-1 / +-2 sigma bands of session, RTH and London anchored VWAPs (break / re-entry fade / walk the band = break n=3)."); the logic is in lv_base.make + fd_common.level_events. Code (verbatim):
```
# triggers_d/lv_vwap_bands.py LINES and lv_base.make
LINES=['VWAP1__U','VWAP1__D','VWAP2__U','VWAP2__D','RVWAP1__U','RVWAP1__D','RVWAP2__U','RVWAP2__D','LVWAP1__U','LVWAP1__D','LVWAP2__U','LVWAP2__D']
signal_fn,state_fn=LB.make(LINES)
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
U0=5.0
```
```
# triggers_d/fd_common.py decision_s, line_index, line_at, unit, edge, shift, level_events (verbatim)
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
# triggers_d/fd_levels.py VWAP lines build (lines 54-70, verbatim)
# ---- VWAPs (typical price x volume, 1-min), sigma bands; value at minute i uses minutes < i of the anchor period
def vwap_anchored(start_mask):
    pid=np.cumsum(start_mask)
    pv=S(typ*v).groupby(pid).cumsum().values; vv_=S(v).groupby(pid).cumsum().values; p2=S(typ*typ*v).groupby(pid).cumsum().values
    vw=pv/np.maximum(vv_,1e-9); sg=np.sqrt(np.maximum(p2/np.maximum(vv_,1e-9)-vw**2,0))
    def sh(x): y=np.r_[np.nan,x[:-1]]; y[start_mask]=np.nan; return y
    return sh(vw),sh(sg),sh(vv_)
st_day=np.r_[True,np.diff(dayid)!=0]
vw,sg,cv=vwap_anchored(st_day); ok=(tord>=30)&(cv>2000)
put('VWAP0','V',np.where(ok,vw,np.nan))
for k in (1,2,3): put('VWAP%d'%k,'U',np.where(ok,vw+k*sg,np.nan)); put('VWAP%d'%k,'D',np.where(ok,vw-k*sg,np.nan))
st_rth=np.r_[False,(tord[1:]==930)&(tord[:-1]!=930)]; rw,rs,rc=vwap_anchored(st_rth); okr=(tord>=945)&(tord<1320)&(rc>2000)
put('RVWAP0','V',np.where(okr,rw,np.nan))
for k in (1,2): put('RVWAP%d'%k,'U',np.where(okr,rw+k*rs,np.nan)); put('RVWAP%d'%k,'D',np.where(okr,rw-k*rs,np.nan))
st_lon=np.r_[False,(tord[1:]==480)&(tord[:-1]!=480)]; lw,ls_,lc=vwap_anchored(st_lon); okl=(tord>=495)&(tord<1320)&(lc>1000)
put('LVWAP0','V',np.where(okl,lw,np.nan))
for k in (1,2): put('LVWAP%d'%k,'U',np.where(okl,lw+k*ls_,np.nan)); put('LVWAP%d'%k,'D',np.where(okl,lw-k*ls_,np.nan))
```
- Lines (12, all in the 1-minute line store /mnt/l2/l2vast/_bars/feat_d/lines built by fd_levels.py from nq1m.npz, back-adjusted then converted to raw price): VWAP1__U/D, VWAP2__U/D = ANCHORED AT THE TRADING-DAY START (18:00 ET, the first minute of the label day; `st_day`) VWAP +/- 1 and 2 sd; RVWAP1/2 U/D = anchored at 09:30 ET (RTH), valid 09:45-16:00 ET only; LVWAP1/2 U/D = anchored at 02:00 ET (London open; tord counts minutes from 18:00 ET, tord 480 = 02:00 ET), valid 02:15-16:00 ET only. In ASIA (18:00-02:00 ET) only the four VWAP1/VWAP2 lines exist (RVWAP and LVWAP are NaN there), so for this Asia-only cell the signal comes from VWAP +-1 sd and VWAP +-2 sd of the trading-day-anchored VWAP. IMPORTANT: these VWAP and sd are computed from the 1-MINUTE NQ line store (nq1m, minute volume), NOT from the wrenko bricks - the brick series only supplies the closes that are compared with them.
- VWAP/sd of the lines (vwap_anchored in fd_levels): 1-MINUTE bars, typical price (h+l+c)/3 x minute volume, cumulative from the anchor, sd = sqrt(max(sum(tp^2 v)/sum v - vwap^2, 0)); the value stored at minute i uses minutes < i of the anchor period (shifted by one, NaN at the anchor minute); VWAP lines require tord >= 30 (30 min after 18:00 ET = 18:30 ET) and cumulative volume > 2000. So in Asia these lines exist from 18:30 ET.
- T0 (line read time) rule, fd_common.decision_s: the row has no t_open, so T0_j = t_close[j-1] (the previous bar's known_ts; -1 for bar 0, no line). Line value used for bar j = line_store[i] with i = last minute START <= T0_j (stale limit 120 s, else NaN). Because entry i of the store only uses minutes < i, the line is known no later than the previous bar's close; bar j's own o/h/l/c (known at t_close[j]) are compared with that FROZEN level. With wrenko bricks that complete on the same print (identical t_close) the same line is used for each of them.
- u (unit): variant ends with `_native` so u = fd_common.unit(b) = median of (h - l) over the PREVIOUS 100 bars of the row (rolling(100, min_periods=20).median().shift(1)), floored at 0.5 pt, NaN for the first ~20 bars; for wrenko (price) rows h-l >= brick size. k*u = 0.25*u; n = 2 hold bars.
- Edge condition for the 'break' event on a line L (long): up_j = (c_j > L_j + k*u_j); hold N=2: lu = up_j & (c_(j-1) > L_j + k*u_j) [the previous close is compared with the SAME bar-j level and bar-j u, shift(c,1) vs Ls at j]; fresh: fu = (c_(j-2) <= L_j + k*u_j) and c_(j-2) finite; event = lu & fu, then edge() (first True of a run; bar 0 never). SHORT mirrored: c < L - k*u twice in a row, c_(j-2) >= L - k*u. So the signal fires on the SECOND consecutive close beyond L + 0.25u when the close before them was not beyond. Each of the 12 lines is evaluated independently; the first line in the LINES order with an event is recorded as `fired`; a bar is dropped if a long event on one line and a short event on another coincide (both = LG & SH).
- Re-arm: the event is an edge of the (two closes beyond) condition for that line, so after a long on line L the condition must go False (a close at or below L + k*u or the previous-two-closes pattern broken) before a new long on L can fire; other lines (VWAP2 U vs VWAP1 U) arm independently and can fire in the same run of closes. No part/session reset inside the module (events are on the continuous row; the session/part/Asia filter is applied afterwards).
#### Item 3: trig_trend_supertrend.state_fn (plain, len 10, width 3.0) as coded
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
- ATR: variant 'plain' -> trend_common.vol -> ind.atr(h,l,c,10) = ind.rma(tr, 10): TR as above (pc_0 = c_0); Wilder smoothing SEEDED WITH THE SMA OF THE FIRST 10 TRs at index 9 (NaN for bars 0-8), then y_i = (y_(i-1)*9 + TR_i)/10. Basis = hl2 = (h+l)/2 of the BAR (not close). Basic bands bu = hl2 + 3.0*ATR, bl = hl2 - 3.0*ATR. Bars with NaN ATR are skipped (state 0). First valid bar (index 9): final upper fu = bu, final lower fl = bl, direction = +1 if close >= hl2 else -1. Later bars: fu = bu if (bu < fu_prev or c_(i-1) > fu_prev) else fu_prev; fl = bl if (bl > fl_prev or c_(i-1) < fl_prev) else fl_prev (carry the tighter band unless the previous close broke through it); then flip: trend +1 and c_i < fl -> -1; trend -1 and c_i > fu -> +1 (strict, CLOSE vs the UPDATED band of the same bar); line = fl when +1 else fu. State = direction after bar i (flip bar already has the new direction); never 0 after bar 9. Continuous over the whole row, no reset at sessions/days. B_supertrend bit: state_i == +1 long / -1 short.
- Warm-up check (supertrend run only on K bars before the 60-bar window): K=100: all 60 states equal full-row = True; K=300: all 60 states equal full-row = True; K=1000: all 60 states equal full-row = True; K=3000: all 60 states equal full-row = True; K=10000: all 60 states equal full-row = True; K=30000: all 60 states equal full-row = True.
#### Item 6: wrenko_10 builder as coded
```
# th_bars/kernels.py k_renko and the wrenko lines of build_month (verbatim)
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
        ix=np.searchsorted(ts,out[:,11],side='right'); ixc=np.minimum(ix,len(ts)-1)
    key=td*10+code; sc=scales(); ix=np.searchsorted(sc['td'],td); ix=np.minimum(ix,len(sc['td'])-1)
    S={c:sc['s_'+c][ix] for c in ('vol','n','dol','rng')}
    for nm,fn in (('renko',lambda B:(B+0,2*B,B,0)),('mrenko',lambda B:(B,B+np.maximum(1,B//2),np.maximum(1,B//2),0)),('urenko',lambda B:(B,B,0*B,0)),
                  ('frenko',lambda B:(B,np.maximum(1,B//2),0*B,0)),('wrenko',lambda B:(B,2*B,B,1))):
                B=np.maximum(2,np.round(p*S['rng'])).astype(np.int64); b,R,O,w=fn(B)
                save(f'{nm}_{p}',k_renko(ts,px,sz,side,iid,key,b,R,O,w,cap*2))
                save(f'{nm}_{p}',k_imb(ts,px,sz,side,iid,key,wm,run,np.maximum(10.0,p*S['n']),cap))
            B=np.maximum(2,np.round(p*S['rng'])).astype(np.int64); save(f'trend_{p}',k_renko(ts,px,sz,side,iid,key,B,2*B,0*B,1,cap*2))
```
- Brick size B = max(2, round(10 * s_rng)) TICKS (numpy round = round-half-to-even; 1 tick = 0.25 pt; brick in points = B*0.25). s_rng is per trading date td (see table), not per session or per bar: it changes only at the 18:00 ET trading-date roll; trailing 20 prior stats_day rows (min 5) / R0. Minimum 2 ticks. Wick rule (wick=1): brick h/l include the raw print extremes since the previous brick closed (rh/rl reset to the closing print p when a brick completes), so h-l >= B and the wick sits on either side; o and c are exactly B ticks apart (|c-o| = B observed on all stored bricks). Trend brick: price >= brick close + B (up) / <= close - B (down) => brick from last close to last close +/- B. REVERSAL needs 2 bricks: R = 2B from the last brick CLOSE (p <= bc - 2B after an up brick); the reversal brick opens at bc - B (O = B, i.e. the previous brick's open) and closes at bc - 2B, so it is also B ticks tall. The first brick of a session needs +/-B from the first print of the session (d == 0: either direction).
- Several bricks on one print (`while True` loop): each brick is emitted with the same known_ts = ts of that print; the first brick gets the accumulated vol/n/dlt and the pre-print wick, the later bricks get vol = n = dlt = 0 (flagged in row_features: bars with v == 0 get VWAP weight 0) and wick from p only; they appear as consecutive rows with identical known_ts / t_close. Observed share of bricks sharing known_ts with the previous brick: see the check table. The signal bar for each brick is separate; the tape fill for all of them uses the same first print >= known_ts + 1 s.
- Session boundaries: k_renko resets `started = False; bidx = 0; vol=n=dlt=0` when `key` (sess_id) or `iid` (contract) changes: bricks restart at the new session's first print, the unfinished brick of the old session is DROPPED (no part=1 bar, part is always 0 for wrenko), and the price jump at the break is therefore not a brick. Bars are one continuous series for indicators (EMA/ATR/Supertrend run through the breaks).
```
td | 20-row trailing median of daily rng (pts, corrected table EX_SCALEFIX_stats_day_fixed.csv, larger-UTC-piece rule) | s_rng = median / R0 | wrenko_10 brick B = max(2, round(10*s_rng)) ticks | 10*s_rng | observed in the corrected row | count
20261111 | 625.375 | 3.265666 | 33 | 32.6567 | |c-o| ticks [33] | bricks 875
20261112 | 625.375 | 3.265666 | 33 | 32.6567 | |c-o| ticks [33] | bricks 1889
20261113 | 648.000 | 3.383812 | 34 | 33.8381 | |c-o| ticks [34] | bricks 1801
```
- reference constant R0 = 191.5 = median of the first 60 rows of the table (td 20230403..20230623, unchanged by the fix); s(td) = median(x over the PRIOR 20 table rows that are > 0; needs >= 5 of them else R0) / R0 (th_bars/build_month.py scales(), shown above; here fed from the corrected table, so the 2025-11..2026-04 gap days and the 2026-11-02..05 store hole are filled). The row was rebuilt on the corrected scale for the dates whose scale changed; all other months are the stored files.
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
#### Extended 60-bar vector (item 10)
```
bar | close ts ET | T0 ET (prev close) | u=med(h-l,100)shift1 | k*u | VWAP1_U | VWAP1_D | VWAP2_U | VWAP2_D | RVWAP1_U | RVWAP1_D | RVWAP2_U | RVWAP2_D | LVWAP1_U | LVWAP1_D | LVWAP2_U | LVWAP2_D | fired line | LONG | SHORT | base_signal | vwap(F) | ema200 | dlt | atr10(RMA) | hl2 | bu | bl | fu | fl | st_line | st_dir | b0 vwap(L,S) | b2 ema200(L,S) | b12 dlt(L,S) | b13 supertrend(L,S)
1529162 | 2026-11-12 22:51:09 | 22:51:02 | 16.125 | 4.031 | 28560.48 | 28459.94 | 28610.75 | 28409.67 | . | . | . | . | . | . | . | . | VWAP2__D | 0 | 1 | -1 | 28510.28 | 28480.71 | -42 | 16.748 | 28395.00 | 28445.24 | 28344.76 | 28441.88 | 28359.11 | 28441.88 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529163 | 2026-11-12 22:51:43 | 22:51:09 | 16.125 | 4.031 | 28560.48 | 28459.94 | 28610.75 | 28409.67 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28509.90 | 28479.73 | -67 | 16.248 | 28388.12 | 28436.87 | 28339.38 | 28436.87 | 28359.11 | 28436.87 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529164 | 2026-11-12 22:52:05 | 22:51:43 | 15.875 | 3.969 | 28560.48 | 28459.94 | 28610.75 | 28409.67 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28509.50 | 28478.67 | -32 | 15.574 | 28378.25 | 28424.97 | 28331.53 | 28424.97 | 28359.11 | 28424.97 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529165 | 2026-11-12 22:52:15 | 22:52:05 | 15.625 | 3.906 | 28560.51 | 28458.23 | 28611.66 | 28407.08 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28509.30 | 28477.54 | -16 | 14.916 | 28369.75 | 28414.50 | 28325.00 | 28414.50 | 28359.11 | 28414.50 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529166 | 2026-11-12 22:55:56 | 22:52:15 | 15.625 | 3.906 | 28560.51 | 28458.23 | 28611.66 | 28407.08 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28507.58 | 28476.34 | -39 | 15.175 | 28365.50 | 28411.02 | 28319.98 | 28411.02 | 28359.11 | 28411.02 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529167 | 2026-11-12 23:00:06 | 22:55:56 | 15.625 | 3.906 | 28560.76 | 28454.92 | 28613.69 | 28401.99 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28505.71 | 28475.07 | -82 | 15.757 | 28358.75 | 28406.02 | 28311.48 | 28406.02 | 28311.48 | 28406.02 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529168 | 2026-11-12 23:00:20 | 23:00:06 | 15.875 | 3.969 | 28561.13 | 28450.47 | 28616.47 | 28395.13 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28505.37 | 28473.72 | -61 | 15.281 | 28345.25 | 28391.09 | 28299.41 | 28391.09 | 28311.48 | 28391.09 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529169 | 2026-11-12 23:00:51 | 23:00:20 | 15.875 | 3.969 | 28561.13 | 28450.47 | 28616.47 | 28395.13 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28504.86 | 28472.30 | -57 | 15.203 | 28338.50 | 28384.11 | 28292.89 | 28384.11 | 28311.48 | 28384.11 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529170 | 2026-11-12 23:01:59 | 23:00:51 | 15.625 | 3.906 | 28561.13 | 28450.47 | 28616.47 | 28395.13 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28504.04 | 28470.81 | 7 | 15.008 | 28329.38 | 28374.40 | 28284.35 | 28374.40 | 28311.48 | 28374.40 | -1 | L0S1 | L0S1 | L1S0 | L0S1
1529171 | 2026-11-12 23:03:21 | 23:01:59 | 15.625 | 3.906 | 28561.48 | 28447.79 | 28618.32 | 28390.95 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28502.44 | 28469.51 | 17 | 15.957 | 28327.50 | 28375.37 | 28279.63 | 28374.40 | 28311.48 | 28374.40 | -1 | L0S1 | L0S1 | L1S0 | L0S1
1529172 | 2026-11-12 23:03:37 | 23:03:21 | 15.625 | 3.906 | 28562.21 | 28443.23 | 28621.71 | 28383.73 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28502.13 | 28468.30 | 3 | 15.361 | 28343.25 | 28389.33 | 28297.17 | 28374.40 | 28311.48 | 28374.40 | -1 | L0S1 | L0S1 | L1S0 | L0S1
1529173 | 2026-11-12 23:04:09 | 23:03:37 | 15.625 | 3.906 | 28562.21 | 28443.23 | 28621.71 | 28383.73 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28501.64 | 28467.19 | 70 | 15.150 | 28350.12 | 28395.58 | 28304.67 | 28374.40 | 28311.48 | 28374.40 | -1 | L0S1 | L0S1 | L1S0 | L0S1
1529174 | 2026-11-12 23:04:30 | 23:04:09 | 15.500 | 3.875 | 28562.39 | 28441.02 | 28623.07 | 28380.33 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28501.29 | 28466.18 | 59 | 14.985 | 28358.50 | 28403.46 | 28313.54 | 28374.40 | 28313.54 | 28374.40 | -1 | L0S1 | L0S1 | L1S0 | L0S1
1529175 | 2026-11-12 23:06:34 | 23:04:30 | 15.500 | 3.875 | 28562.39 | 28441.02 | 28623.07 | 28380.33 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28499.90 | 28465.01 | -72 | 16.037 | 28360.25 | 28408.36 | 28312.14 | 28374.40 | 28313.54 | 28374.40 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529176 | 2026-11-12 23:07:51 | 23:06:34 | 15.625 | 3.906 | 28562.32 | 28438.25 | 28624.36 | 28376.21 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28499.16 | 28463.76 | -66 | 16.508 | 28349.88 | 28399.40 | 28300.35 | 28374.40 | 28313.54 | 28374.40 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529177 | 2026-11-12 23:08:35 | 23:07:51 | 15.875 | 3.969 | 28562.28 | 28436.80 | 28625.02 | 28374.06 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28498.82 | 28462.44 | -21 | 16.332 | 28338.62 | 28387.62 | 28289.63 | 28374.40 | 28313.54 | 28374.40 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529178 | 2026-11-12 23:13:19 | 23:08:35 | 15.875 | 3.969 | 28562.29 | 28435.51 | 28625.68 | 28372.12 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28497.39 | 28461.30 | 80 | 16.824 | 28338.12 | 28388.60 | 28287.65 | 28374.40 | 28313.54 | 28374.40 | -1 | L0S1 | L0S1 | L1S0 | L0S1
1529179 | 2026-11-12 23:15:40 | 23:13:19 | 16.125 | 4.031 | 28562.37 | 28432.11 | 28627.50 | 28366.97 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28496.70 | 28460.26 | 25 | 16.792 | 28348.75 | 28399.12 | 28298.38 | 28374.40 | 28313.54 | 28374.40 | -1 | L0S1 | L0S1 | L1S0 | L0S1
1529180 | 2026-11-12 23:15:51 | 23:15:40 | 16.125 | 4.031 | 28562.34 | 28431.12 | 28627.96 | 28365.51 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28496.50 | 28459.32 | 59 | 16.037 | 28360.62 | 28408.74 | 28312.51 | 28374.40 | 28313.54 | 28374.40 | -1 | L0S1 | L0S1 | L1S0 | L0S1
1529181 | 2026-11-12 23:16:23 | 23:15:51 | 16.125 | 4.031 | 28562.34 | 28431.12 | 28627.96 | 28365.51 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28496.24 | 28458.21 | 1 | 16.359 | 28356.12 | 28405.20 | 28307.05 | 28374.40 | 28313.54 | 28374.40 | -1 | L0S1 | L0S1 | L1S0 | L0S1
1529182 | 2026-11-12 23:18:22 | 23:16:23 | 16.250 | 4.062 | 28562.23 | 28430.07 | 28628.32 | 28363.98 | . | . | . | . | . | . | . | . | VWAP2__D | 0 | 1 | -1 | 28495.54 | 28457.03 | -64 | 15.898 | 28345.62 | 28393.32 | 28297.93 | 28374.40 | 28313.54 | 28374.40 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529183 | 2026-11-12 23:19:31 | 23:18:22 | 16.250 | 4.062 | 28562.16 | 28428.80 | 28628.84 | 28362.12 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28495.11 | 28456.04 | 32 | 16.158 | 28348.75 | 28397.22 | 28300.28 | 28374.40 | 28313.54 | 28374.40 | -1 | L0S1 | L0S1 | L1S0 | L0S1
1529184 | 2026-11-12 23:19:48 | 23:19:31 | 16.500 | 4.125 | 28562.10 | 28428.15 | 28629.08 | 28361.17 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28495.02 | 28455.13 | 16 | 15.392 | 28361.00 | 28407.18 | 28314.82 | 28374.40 | 28314.82 | 28374.40 | -1 | L0S1 | L0S1 | L1S0 | L0S1
1529185 | 2026-11-12 23:21:21 | 23:19:48 | 16.500 | 4.125 | 28562.10 | 28428.15 | 28629.08 | 28361.17 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28494.47 | 28454.32 | 24 | 15.853 | 28363.75 | 28411.31 | 28316.19 | 28374.40 | 28316.19 | 28374.40 | -1 | L0S1 | L0S1 | L1S0 | L0S1
1529186 | 2026-11-12 23:23:24 | 23:21:21 | 16.625 | 4.156 | 28561.96 | 28427.09 | 28629.40 | 28359.66 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28493.65 | 28453.35 | -6 | 16.518 | 28367.75 | 28417.30 | 28318.20 | 28374.40 | 28318.20 | 28374.40 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529187 | 2026-11-12 23:28:33 | 23:23:24 | 17.000 | 4.250 | 28561.62 | 28425.58 | 28629.65 | 28357.56 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28492.43 | 28452.56 | -25 | 17.316 | 28361.75 | 28413.70 | 28309.80 | 28374.40 | 28318.20 | 28374.40 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529188 | 2026-11-12 23:32:42 | 23:28:33 | 17.000 | 4.250 | 28561.30 | 28423.41 | 28630.24 | 28354.46 | . | . | . | . | . | . | . | . | VWAP2__D | 1 | 0 | 1 | 28491.44 | 28451.86 | 25 | 18.009 | 28370.12 | 28424.15 | 28316.10 | 28374.40 | 28318.20 | 28318.20 | 1 | L0S1 | L0S1 | L1S0 | L1S0
1529189 | 2026-11-12 23:40:05 | 23:32:42 | 17.250 | 4.312 | 28560.91 | 28421.89 | 28630.42 | 28352.38 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28490.07 | 28451.00 | -21 | 18.383 | 28376.12 | 28431.28 | 28320.97 | 28431.28 | 28320.97 | 28320.97 | 1 | L0S1 | L0S1 | L0S1 | L1S0
1529190 | 2026-11-12 23:41:18 | 23:40:05 | 17.250 | 4.312 | 28560.15 | 28419.71 | 28630.38 | 28349.48 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28489.60 | 28450.06 | -59 | 17.695 | 28362.50 | 28415.59 | 28309.41 | 28415.59 | 28320.97 | 28320.97 | 1 | L0S1 | L0S1 | L0S1 | L1S0
1529191 | 2026-11-12 23:46:23 | 23:41:18 | 17.000 | 4.250 | 28560.02 | 28419.11 | 28630.47 | 28348.65 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28488.42 | 28449.30 | 57 | 18.401 | 28361.88 | 28417.08 | 28306.67 | 28415.59 | 28320.97 | 28320.97 | 1 | L0S1 | L0S1 | L1S0 | L1S0
1529192 | 2026-11-12 23:50:28 | 23:46:23 | 17.250 | 4.312 | 28559.60 | 28417.04 | 28630.87 | 28345.77 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28487.78 | 28448.63 | 38 | 18.461 | 28372.75 | 28428.13 | 28317.37 | 28415.59 | 28320.97 | 28320.97 | 1 | L0S1 | L0S1 | L1S0 | L1S0
1529193 | 2026-11-12 23:51:14 | 23:50:28 | 17.250 | 4.312 | 28559.24 | 28415.97 | 28630.88 | 28344.34 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28487.55 | 28448.06 | 67 | 18.214 | 28382.75 | 28437.39 | 28328.11 | 28415.59 | 28328.11 | 28328.11 | 1 | L0S1 | L0S1 | L1S0 | L1S0
1529194 | 2026-11-12 23:52:33 | 23:51:14 | 17.250 | 4.312 | 28559.14 | 28415.71 | 28630.85 | 28343.99 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28487.12 | 28447.57 | 10 | 17.518 | 28393.62 | 28446.18 | 28341.07 | 28415.59 | 28341.07 | 28341.07 | 1 | L0S1 | L0S1 | L1S0 | L1S0
1529195 | 2026-11-12 23:55:13 | 23:52:33 | 17.000 | 4.250 | 28558.83 | 28415.11 | 28630.69 | 28343.25 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28486.71 | 28446.92 | -3 | 17.491 | 28390.88 | 28443.35 | 28338.40 | 28415.59 | 28341.07 | 28341.07 | 1 | L0S1 | L0S1 | L0S1 | L1S0
1529196 | 2026-11-12 23:57:14 | 23:55:13 | 17.250 | 4.312 | 28558.49 | 28414.53 | 28630.46 | 28342.56 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28486.36 | 28446.20 | 20 | 17.492 | 28382.50 | 28434.98 | 28330.02 | 28415.59 | 28341.07 | 28341.07 | 1 | L0S1 | L0S1 | L1S0 | L1S0
1529197 | 2026-11-12 23:57:50 | 23:57:14 | 17.250 | 4.312 | 28558.30 | 28414.15 | 28630.37 | 28342.08 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28486.16 | 28445.39 | -15 | 16.868 | 28370.88 | 28421.48 | 28320.27 | 28415.59 | 28341.07 | 28341.07 | 1 | L0S1 | L0S1 | L0S1 | L1S0
1529198 | 2026-11-12 23:58:28 | 23:57:50 | 17.250 | 4.312 | 28558.30 | 28414.15 | 28630.37 | 28342.08 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28485.87 | 28444.51 | 4 | 16.506 | 28363.38 | 28412.89 | 28313.86 | 28412.89 | 28341.07 | 28341.07 | 1 | L0S1 | L0S1 | L1S0 | L1S0
1529199 | 2026-11-13 00:09:59 | 23:58:28 | 17.250 | 4.312 | 28558.09 | 28413.57 | 28630.35 | 28341.31 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28483.33 | 28443.80 | -21 | 17.455 | 28362.00 | 28414.37 | 28309.63 | 28412.89 | 28341.07 | 28341.07 | 1 | L0S1 | L0S1 | L0S1 | L1S0
1529200 | 2026-11-13 00:11:32 | 00:09:59 | 17.250 | 4.312 | 28556.90 | 28409.31 | 28630.70 | 28335.52 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28483.02 | 28443.19 | 13 | 17.410 | 28374.50 | 28426.73 | 28322.27 | 28412.89 | 28341.07 | 28341.07 | 1 | L0S1 | L0S1 | L1S0 | L1S0
1529201 | 2026-11-13 00:13:45 | 00:11:32 | 17.125 | 4.281 | 28556.71 | 28408.83 | 28630.65 | 28334.89 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28482.79 | 28442.42 | -20 | 17.469 | 28374.25 | 28426.66 | 28321.84 | 28412.89 | 28341.07 | 28341.07 | 1 | L0S1 | L0S1 | L0S1 | L1S0
1529202 | 2026-11-13 00:18:25 | 00:13:45 | 17.125 | 4.281 | 28556.55 | 28408.48 | 28630.59 | 28334.44 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28482.26 | 28441.56 | -16 | 17.997 | 28367.38 | 28421.37 | 28313.38 | 28412.89 | 28341.07 | 28341.07 | 1 | L0S1 | L0S1 | L0S1 | L1S0
1529203 | 2026-11-13 00:18:51 | 00:18:25 | 17.125 | 4.281 | 28556.27 | 28407.78 | 28630.52 | 28333.53 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28482.05 | 28440.63 | -62 | 17.047 | 28352.50 | 28403.64 | 28301.36 | 28403.64 | 28341.07 | 28341.07 | 1 | L0S1 | L0S1 | L0S1 | L1S0
1529204 | 2026-11-13 00:22:28 | 00:18:51 | 17.125 | 4.281 | 28556.27 | 28407.78 | 28630.52 | 28333.53 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28480.53 | 28439.63 | -183 | 17.043 | 28348.00 | 28399.13 | 28296.87 | 28399.13 | 28341.07 | 28399.13 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529205 | 2026-11-13 00:30:16 | 00:22:28 | 17.000 | 4.250 | 28555.64 | 28405.26 | 28630.83 | 28330.07 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28478.10 | 28438.55 | -206 | 17.038 | 28339.25 | 28390.37 | 28288.13 | 28390.37 | 28288.13 | 28390.37 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529206 | 2026-11-13 00:30:24 | 00:30:16 | 17.000 | 4.250 | 28554.80 | 28401.31 | 28631.54 | 28324.56 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28477.66 | 28437.40 | -81 | 16.210 | 28327.12 | 28375.75 | 28278.50 | 28375.75 | 28288.13 | 28375.75 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529207 | 2026-11-13 00:34:00 | 00:30:24 | 16.750 | 4.188 | 28554.80 | 28401.31 | 28631.54 | 28324.56 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28475.99 | 28436.17 | -133 | 16.239 | 28322.50 | 28371.22 | 28273.78 | 28371.22 | 28288.13 | 28371.22 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529208 | 2026-11-13 00:36:02 | 00:34:00 | 16.750 | 4.188 | 28554.20 | 28397.61 | 28632.49 | 28319.31 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28475.41 | 28435.13 | 42 | 16.340 | 28322.62 | 28371.64 | 28273.61 | 28371.22 | 28288.13 | 28371.22 | -1 | L0S1 | L0S1 | L1S0 | L0S1
1529209 | 2026-11-13 00:36:06 | 00:36:02 | 17.000 | 4.250 | 28554.02 | 28396.40 | 28632.82 | 28317.60 | . | . | . | . | . | . | . | . | VWAP2__D | 1 | 0 | 1 | 28475.34 | 28434.18 | 20 | 15.581 | 28335.62 | 28382.37 | 28288.88 | 28371.22 | 28288.88 | 28371.22 | -1 | L0S1 | L0S1 | L1S0 | L0S1
1529210 | 2026-11-13 00:37:30 | 00:36:06 | 17.000 | 4.250 | 28554.02 | 28396.40 | 28632.82 | 28317.60 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28474.93 | 28433.07 | -12 | 16.148 | 28333.38 | 28381.82 | 28284.93 | 28371.22 | 28288.88 | 28371.22 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529211 | 2026-11-13 00:40:39 | 00:37:30 | 17.000 | 4.250 | 28553.87 | 28395.79 | 28632.90 | 28316.75 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28474.03 | 28432.14 | 14 | 17.083 | 28327.25 | 28378.50 | 28276.00 | 28371.22 | 28288.88 | 28371.22 | -1 | L0S1 | L0S1 | L1S0 | L0S1
1529212 | 2026-11-13 00:41:56 | 00:40:39 | 17.125 | 4.281 | 28553.62 | 28394.39 | 28633.23 | 28314.78 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28473.58 | 28431.06 | -51 | 17.175 | 28331.25 | 28382.77 | 28279.73 | 28371.22 | 28288.88 | 28371.22 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529213 | 2026-11-13 00:47:10 | 00:41:56 | 17.250 | 4.312 | 28553.45 | 28393.75 | 28633.30 | 28313.90 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28472.52 | 28429.89 | -37 | 17.982 | 28326.62 | 28380.57 | 28272.68 | 28371.22 | 28288.88 | 28371.22 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529214 | 2026-11-13 00:48:04 | 00:47:10 | 17.250 | 4.312 | 28553.02 | 28391.88 | 28633.60 | 28311.30 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28471.79 | 28428.66 | -123 | 17.334 | 28311.50 | 28363.50 | 28259.50 | 28363.50 | 28288.88 | 28363.50 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529215 | 2026-11-13 00:51:25 | 00:48:04 | 17.125 | 4.281 | 28552.83 | 28390.73 | 28633.88 | 28309.69 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28470.24 | 28427.35 | -144 | 17.176 | 28305.12 | 28356.65 | 28253.60 | 28356.65 | 28288.88 | 28356.65 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529216 | 2026-11-13 00:53:50 | 00:51:25 | 17.000 | 4.250 | 28552.49 | 28388.15 | 28634.66 | 28305.98 | . | . | . | . | . | . | . | . | VWAP2__D | 0 | 1 | -1 | 28469.00 | 28425.97 | -102 | 16.608 | 28293.75 | 28343.57 | 28243.93 | 28343.57 | 28288.88 | 28343.57 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529217 | 2026-11-13 00:55:00 | 00:53:50 | 17.000 | 4.250 | 28552.30 | 28386.36 | 28635.27 | 28303.39 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28468.15 | 28424.52 | -74 | 16.197 | 28286.50 | 28335.09 | 28237.91 | 28335.09 | 28237.91 | 28335.09 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529218 | 2026-11-13 00:55:37 | 00:55:00 | 17.000 | 4.250 | 28552.11 | 28383.89 | 28636.21 | 28299.78 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28467.31 | 28423.00 | -109 | 15.677 | 28277.00 | 28324.03 | 28229.97 | 28324.03 | 28237.91 | 28324.03 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529219 | 2026-11-13 00:57:29 | 00:55:37 | 17.000 | 4.250 | 28552.11 | 28383.89 | 28636.21 | 28299.78 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28465.39 | 28421.67 | 8 | 16.585 | 28276.38 | 28326.13 | 28226.62 | 28324.03 | 28237.91 | 28324.03 | -1 | L0S1 | L0S1 | L1S0 | L0S1
1529220 | 2026-11-13 01:00:11 | 00:57:29 | 17.000 | 4.250 | 28551.87 | 28378.75 | 28638.43 | 28292.19 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28463.83 | 28420.17 | -42 | 17.251 | 28283.12 | 28334.88 | 28231.37 | 28324.03 | 28237.91 | 28324.03 | -1 | L0S1 | L0S1 | L0S1 | L0S1
1529221 | 2026-11-13 01:01:13 | 01:00:11 | 17.125 | 4.281 | 28551.55 | 28376.22 | 28639.22 | 28288.55 | . | . | . | . | . | . | . | . | VWAP2__D | 0 | 1 | -1 | 28463.24 | 28418.61 | -25 | 16.926 | 28270.25 | 28321.03 | 28219.47 | 28321.03 | 28237.91 | 28321.03 | -1 | L0S1 | L0S1 | L0S1 | L0S1
```
(`LONG`/`SHORT` = event on any line before the both-sides drop; base_signal = after it. Lines show '.' when NaN. All 12 columns are the values at the bar's T0.)


## SPEC 1732Z (RDO6; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Bar row of this page: built on the stored W-BAR rule (MBO T records, the closing record stays in the bar) with the CORRECTED scale (stats_day rebuilt by EX_SCALEFIX; larger-UTC-piece rule; scale per trading date from the 20 prior table rows). NOT the D8 run-merged print rule: boundaries of volume/session-volume bars can differ by up to one print from a run-merged builder; a boundary-sensitivity test of this cell follows in a separate LEAD NOTE. Reproduced locally: the 60 bars of this page's vector match bar for bar (time, O, H, L, C) with a rebuild from the trade store + MBO-filled hole days.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261110, 20261113] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `wrenko_10`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s60_T0_cd5`: target 60 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261110: 39 eligible Asia signals listed (the date has 224 base signals in all sessions; the other 185 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | bar delta (value) | B_supertrend (value) | ALL | TAKEN
2026-11-09 18:31:48 | 112610 | E | -1 | -1 | PASS c28022.75<vw28053.92 | PASS c28022.75 ema200 28031.22 | PASS dlt-67 | PASS state-1 | PASS | TAKEN
2026-11-09 18:35:28 | 112612 | E | +1 | +1 | BLOCK c28047.50>vw28051.00 | PASS c28047.50 ema200 28031.47 | PASS dlt35 | BLOCK state-1 | BLOCK | -
2026-11-09 18:35:37 | 112613 | E | +1 | +1 | PASS c28055.75>vw28051.03 | PASS c28055.75 ema200 28031.71 | PASS dlt25 | BLOCK state-1 | BLOCK | -
2026-11-09 18:37:48 | 112616 | E | -1 | -1 | PASS c28039.25<vw28051.44 | BLOCK c28039.25 ema200 28032.25 | PASS dlt-16 | PASS state-1 | BLOCK | -
2026-11-09 18:45:26 | 112618 | E | +1 | +1 | PASS c28064.00>vw28051.06 | PASS c28064.00 ema200 28032.80 | PASS dlt18 | BLOCK state-1 | BLOCK | -
2026-11-09 18:59:23 | 112620 | E | +1 | +1 | PASS c28080.50>vw28053.58 | PASS c28080.50 ema200 28033.66 | PASS dlt48 | PASS state+1 | PASS | -
2026-11-09 19:00:18 | 112622 | E | -1 | -1 | BLOCK c28055.75<vw28054.07 | BLOCK c28055.75 ema200 28034.18 | PASS dlt-22 | BLOCK state+1 | BLOCK | -
2026-11-09 19:01:54 | 112624 | E | +1 | +1 | PASS c28080.50>vw28054.78 | PASS c28080.50 ema200 28035.02 | PASS dlt27 | PASS state+1 | PASS | -
2026-11-09 19:03:24 | 112626 | E | +1 | +1 | PASS c28097.00>vw28056.38 | PASS c28097.00 ema200 28036.16 | PASS dlt63 | PASS state+1 | PASS | TAKEN
2026-11-09 19:06:34 | 112629 | E | -1 | -1 | BLOCK c28080.50<vw28060.79 | BLOCK c28080.50 ema200 28037.80 | PASS dlt-35 | BLOCK state+1 | BLOCK | -
2026-11-09 19:08:23 | 112632 | E | +1 | +1 | PASS c28097.00>vw28061.78 | PASS c28097.00 ema200 28039.22 | PASS dlt32 | PASS state+1 | PASS | -
2026-11-09 19:18:46 | 112635 | E | -1 | -1 | PASS c28064.00<vw28064.29 | BLOCK c28064.00 ema200 28040.20 | BLOCK dlt57 | BLOCK state+1 | BLOCK | -
2026-11-09 19:31:11 | 112641 | E | -1 | -1 | PASS c28031.00<vw28062.49 | PASS c28031.00 ema200 28040.62 | PASS dlt-5 | PASS state-1 | PASS | -
2026-11-09 19:50:30 | 112647 | E | -1 | -1 | PASS c27998.00<vw28053.54 | PASS c27998.00 ema200 28039.09 | PASS dlt-21 | PASS state-1 | PASS | TAKEN
2026-11-09 20:00:07 | 112654 | E | +1 | +1 | BLOCK c27998.00>vw28043.37 | BLOCK c27998.00 ema200 28035.44 | PASS dlt30 | BLOCK state-1 | BLOCK | -
2026-11-09 20:00:31 | 112657 | E | +1 | +1 | BLOCK c28022.75>vw28042.73 | BLOCK c28022.75 ema200 28034.82 | PASS dlt17 | BLOCK state-1 | BLOCK | -
2026-11-09 20:01:31 | 112662 | E | +1 | +1 | BLOCK c28031.00>vw28042.06 | BLOCK c28031.00 ema200 28034.15 | PASS dlt14 | PASS state+1 | BLOCK | -
2026-11-09 20:06:01 | 112674 | E | -1 | -1 | PASS c27989.75<vw28040.53 | PASS c27989.75 ema200 28032.81 | PASS dlt-27 | PASS state-1 | PASS | -
2026-11-09 20:09:48 | 112680 | E | -1 | -1 | PASS c27989.75<vw28037.86 | PASS c27989.75 ema200 28030.78 | PASS dlt-19 | PASS state-1 | PASS | -
2026-11-09 20:11:01 | 112683 | E | -1 | -1 | PASS c27981.50<vw28036.84 | PASS c27981.50 ema200 28029.65 | PASS dlt-30 | PASS state-1 | PASS | -
2026-11-09 20:11:31 | 112686 | E | -1 | -1 | PASS c27956.75<vw28035.68 | PASS c27956.75 ema200 28027.74 | PASS dlt-28 | PASS state-1 | PASS | -
2026-11-09 20:12:32 | 112693 | E | +1 | +1 | BLOCK c27973.25>vw28032.64 | BLOCK c27973.25 ema200 28022.63 | PASS dlt18 | BLOCK state-1 | BLOCK | -
2026-11-09 20:16:32 | 112699 | E | +1 | +1 | BLOCK c28006.25>vw28030.41 | BLOCK c28006.25 ema200 28020.57 | PASS dlt76 | PASS state+1 | BLOCK | -
2026-11-09 20:17:46 | 112702 | E | +1 | +1 | BLOCK c28014.50>vw28030.00 | BLOCK c28014.50 ema200 28020.07 | PASS dlt52 | PASS state+1 | BLOCK | -
2026-11-09 20:31:26 | 112714 | E | -1 | -1 | PASS c27973.25<vw28026.36 | PASS c27973.25 ema200 28017.52 | PASS dlt-33 | PASS state-1 | PASS | TAKEN
2026-11-09 20:33:53 | 112717 | E | +1 | +1 | BLOCK c28006.25>vw28025.52 | BLOCK c28006.25 ema200 28016.95 | BLOCK dlt-4 | BLOCK state-1 | BLOCK | -
2026-11-09 20:37:28 | 112720 | E | -1 | -1 | PASS c27973.25<vw28024.71 | PASS c27973.25 ema200 28015.90 | PASS dlt-38 | PASS state-1 | PASS | -
2026-11-09 20:39:33 | 112722 | E | +1 | +1 | BLOCK c27998.00>vw28024.38 | BLOCK c27998.00 ema200 28015.46 | PASS dlt7 | BLOCK state-1 | BLOCK | -
2026-11-09 20:55:46 | 112735 | E | +1 | +1 | BLOCK c28006.25>vw28022.84 | BLOCK c28006.25 ema200 28013.85 | PASS dlt13 | BLOCK state-1 | BLOCK | -
2026-11-09 21:44:35 | 112751 | E | +1 | +1 | BLOCK c28006.25>vw28021.37 | BLOCK c28006.25 ema200 28013.00 | PASS dlt2 | BLOCK state-1 | BLOCK | -
2026-11-09 22:01:49 | 112758 | E | -1 | -1 | PASS c27973.25<vw28020.16 | PASS c27973.25 ema200 28011.96 | PASS dlt-70 | PASS state-1 | PASS | TAKEN
2026-11-09 22:11:26 | 112761 | E | -1 | -1 | PASS c27965.00<vw28019.29 | PASS c27965.00 ema200 28010.90 | PASS dlt-19 | PASS state-1 | PASS | -
2026-11-09 22:25:43 | 112764 | E | -1 | -1 | PASS c27956.75<vw28017.40 | PASS c27956.75 ema200 28009.62 | PASS dlt-42 | PASS state-1 | PASS | -
2026-11-09 22:36:53 | 112767 | E | -1 | -1 | PASS c27932.00<vw28015.20 | PASS c27932.00 ema200 28007.57 | PASS dlt-15 | PASS state-1 | PASS | -
2026-11-09 23:18:45 | 112789 | E | +1 | +1 | BLOCK c27907.25>vw27996.46 | BLOCK c27907.25 ema200 27986.13 | PASS dlt30 | PASS state+1 | BLOCK | -
2026-11-09 23:28:15 | 112797 | E | +1 | +1 | BLOCK c27956.75>vw27994.07 | BLOCK c27956.75 ema200 27982.38 | PASS dlt11 | PASS state+1 | BLOCK | -
2026-11-09 23:53:25 | 112801 | E | +1 | +1 | BLOCK c27956.75>vw27992.33 | BLOCK c27956.75 ema200 27980.89 | PASS dlt31 | PASS state+1 | BLOCK | -
2026-11-10 00:07:11 | 112808 | E | +1 | +1 | BLOCK c27965.00>vw27991.55 | BLOCK c27965.00 ema200 27979.34 | BLOCK dlt-3 | PASS state+1 | BLOCK | -
2026-11-10 00:53:02 | 112822 | E | -1 | -1 | BLOCK c28022.75<vw27993.62 | BLOCK c28022.75 ema200 27983.57 | PASS dlt-22 | BLOCK state+1 | BLOCK | -
```
##### trading date 20261113: 31 eligible Asia signals listed (the date has 208 base signals in all sessions; the other 177 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | bar delta (value) | B_supertrend (value) | ALL | TAKEN
2026-11-12 18:38:11 | 117255 | E | +1 | +1 | PASS c28552.25>vw28485.70 | PASS c28552.25 ema200 28422.09 | PASS dlt54 | PASS state+1 | PASS | TAKEN
2026-11-12 18:42:11 | 117260 | E | +1 | +1 | PASS c28577.75>vw28496.78 | PASS c28577.75 ema200 28428.78 | PASS dlt65 | PASS state+1 | PASS | -
2026-11-12 18:43:26 | 117265 | E | -1 | -1 | BLOCK c28577.75<vw28509.65 | BLOCK c28577.75 ema200 28436.62 | PASS dlt-58 | BLOCK state+1 | BLOCK | -
2026-11-12 18:46:44 | 117271 | E | -1 | -1 | BLOCK c28543.75<vw28515.93 | BLOCK c28543.75 ema200 28443.68 | PASS dlt-48 | PASS state-1 | BLOCK | -
2026-11-12 19:01:06 | 117280 | E | +1 | +1 | PASS c28577.75>vw28521.74 | PASS c28577.75 ema200 28452.58 | PASS dlt23 | PASS state+1 | PASS | -
2026-11-12 19:07:01 | 117285 | E | +1 | +1 | PASS c28586.25>vw28527.46 | PASS c28586.25 ema200 28458.60 | PASS dlt61 | PASS state+1 | PASS | -
2026-11-12 19:08:02 | 117288 | E | -1 | -1 | BLOCK c28552.25<vw28528.07 | BLOCK c28552.25 ema200 28461.62 | PASS dlt-35 | BLOCK state+1 | BLOCK | -
2026-11-12 19:14:09 | 117291 | E | +1 | +1 | PASS c28586.25>vw28529.69 | PASS c28586.25 ema200 28465.05 | PASS dlt57 | PASS state+1 | PASS | -
2026-11-12 19:18:19 | 117293 | E | -1 | -1 | BLOCK c28560.75<vw28532.10 | BLOCK c28560.75 ema200 28467.03 | PASS dlt-18 | BLOCK state+1 | BLOCK | -
2026-11-12 19:39:19 | 117303 | E | -1 | -1 | PASS c28475.75<vw28528.78 | BLOCK c28475.75 ema200 28471.43 | BLOCK dlt89 | PASS state-1 | BLOCK | -
2026-11-12 20:04:27 | 117313 | E | -1 | -1 | PASS c28458.75<vw28521.85 | PASS c28458.75 ema200 28471.92 | BLOCK dlt6 | PASS state-1 | BLOCK | -
2026-11-12 20:05:31 | 117316 | E | -1 | -1 | PASS c28450.25<vw28520.94 | PASS c28450.25 ema200 28471.61 | PASS dlt-34 | PASS state-1 | PASS | TAKEN
2026-11-12 20:10:54 | 117320 | E | +1 | +1 | BLOCK c28492.75>vw28519.22 | PASS c28492.75 ema200 28471.95 | PASS dlt61 | BLOCK state-1 | BLOCK | -
2026-11-12 20:13:52 | 117325 | E | +1 | +1 | BLOCK c28501.25>vw28518.46 | PASS c28501.25 ema200 28472.88 | PASS dlt37 | PASS state+1 | BLOCK | -
2026-11-12 20:25:41 | 117339 | E | -1 | -1 | BLOCK c28543.75<vw28520.25 | BLOCK c28543.75 ema200 28481.18 | PASS dlt-55 | BLOCK state+1 | BLOCK | -
2026-11-12 20:34:38 | 117344 | E | -1 | -1 | BLOCK c28535.25<vw28521.47 | BLOCK c28535.25 ema200 28484.32 | PASS dlt-16 | BLOCK state+1 | BLOCK | -
2026-11-12 20:41:32 | 117349 | E | -1 | -1 | BLOCK c28543.75<vw28522.34 | BLOCK c28543.75 ema200 28487.79 | BLOCK dlt3 | BLOCK state+1 | BLOCK | -
2026-11-12 21:01:22 | 117352 | E | +1 | +1 | PASS c28577.75>vw28525.00 | PASS c28577.75 ema200 28490.20 | PASS dlt60 | PASS state+1 | PASS | TAKEN
2026-11-12 21:08:11 | 117354 | E | -1 | -1 | BLOCK c28552.25<vw28526.10 | BLOCK c28552.25 ema200 28491.52 | PASS dlt-62 | BLOCK state+1 | BLOCK | -
2026-11-12 21:28:00 | 117370 | E | +1 | +1 | BLOCK c28509.75>vw28525.87 | PASS c28509.75 ema200 28495.28 | PASS dlt127 | BLOCK state-1 | BLOCK | -
2026-11-12 21:52:59 | 117384 | E | -1 | -1 | PASS c28467.25<vw28525.02 | PASS c28467.25 ema200 28496.75 | PASS dlt-47 | PASS state-1 | PASS | TAKEN
2026-11-12 22:00:35 | 117387 | E | +1 | +1 | BLOCK c28501.25>vw28524.19 | PASS c28501.25 ema200 28496.63 | PASS dlt22 | BLOCK state-1 | BLOCK | -
2026-11-12 22:09:10 | 117392 | E | -1 | -1 | PASS c28467.25<vw28523.54 | PASS c28467.25 ema200 28496.10 | PASS dlt-56 | PASS state-1 | PASS | -
2026-11-12 22:22:46 | 117399 | E | -1 | -1 | PASS c28424.75<vw28519.92 | PASS c28424.75 ema200 28492.41 | PASS dlt-103 | PASS state-1 | PASS | -
2026-11-12 22:51:09 | 117413 | E | -1 | -1 | PASS c28390.75<vw28510.28 | PASS c28390.75 ema200 28480.71 | PASS dlt-42 | PASS state-1 | PASS | TAKEN
2026-11-12 23:18:22 | 117433 | E | -1 | -1 | PASS c28339.75<vw28495.54 | PASS c28339.75 ema200 28457.03 | PASS dlt-64 | PASS state-1 | PASS | TAKEN
2026-11-12 23:32:42 | 117439 | E | +1 | +1 | BLOCK c28382.25>vw28491.44 | BLOCK c28382.25 ema200 28451.86 | PASS dlt25 | PASS state+1 | BLOCK | -
2026-11-13 00:36:06 | 117460 | E | +1 | +1 | BLOCK c28339.75>vw28475.34 | BLOCK c28339.75 ema200 28434.18 | PASS dlt20 | BLOCK state-1 | BLOCK | -
2026-11-13 00:53:50 | 117467 | E | -1 | -1 | PASS c28288.75<vw28469.00 | PASS c28288.75 ema200 28425.97 | PASS dlt-102 | PASS state-1 | PASS | -
2026-11-13 01:01:13 | 117472 | E | -1 | -1 | PASS c28263.25<vw28463.24 | PASS c28263.25 ema200 28418.61 | PASS dlt-25 | PASS state-1 | PASS | -
2026-11-13 01:19:18 | 117474 | E | +1 | +1 | BLOCK c28288.75>vw28453.88 | BLOCK c28288.75 ema200 28415.96 | PASS dlt71 | BLOCK state-1 | BLOCK | -
```


## EX-PACKS 1810Z NOTE: the extra base signal 2026-11-09 19:45:19 ET (RDO6, short, brick close 28006.25, line index 1 = VWAP1 lower)
- Our row HAS this brick: closes 2026-11-09 19:45:19.888 ET at 28006.25 (open 28014.50, td 20261110, brick 33 ticks, same close as the NT8 build). It has NO base event on it, by a knife edge in the 'two closes beyond the line' rule, not by the line value:
  - line VWAP1__D read at T0 = previous brick close second 19:45:00 ET (minute 19:45) = 28034.7148 (the relay's index 1 = VWAP - 1 sd, same line); closes: c[i-2] = 28031.00 (19:4x brick before the previous one), c[i-1] = 28014.50, c[i] = 28006.25.
  - break, n = 2, k = 0.25 x u, SHORT = c[i] < L - k*u and c[i-1] < L - k*u (hold) and c[i-2] >= L - k*u (fresh: the close before the hold sequence must NOT already be beyond).
  - our u (median of h - l of the previous 100 bricks, floor 0.5 pt, shift 1) = 13.875 pt -> k*u = 3.46875 -> threshold = 28034.7148 - 3.46875 = 28031.2461; c[i-2] = 28031.00 < 28031.2461, i.e. it is already beyond by 0.25 pt, so 'fresh' FAILS and this brick is not the first of a run of two closes beyond the threshold.
  - with the relay's u = 15.13 pt: k*u = 3.7825 -> threshold 28030.9323, c[i-2] = 28031.00 >= 28030.93, fresh TRUE, the event fires. The event fires for any u >= 14.86 pt (28034.7148 - 28031.00 = 3.7148 = 0.25 x 14.859).
  - So the signal is decided by u: 13.875 (our row) vs 15.13 (NT8 build), a 9% difference of the rolling median of the previous 100 brick ranges (high - low, wicks included). The line values and closes agree, so the difference is in the brick wicks of the previous 100 bricks (which span the NY PM and the first 1h45 of Asia, continuous row) or in which 100 bricks enter. Our previous-100 brick ranges (points, oldest first; median 13.8750) so the relay can diff its own:
```
19.75 10.00 16.50 18.25 13.00 11.50 16.50 21.50 12.25 8.25 7.50 14.50 12.50 16.50 22.00 16.25 11.75 17.75 12.00 8.75 8.75 12.00 21.75 18.25 18.50 18.75 10.75 11.50 22.25 7.50 7.50 10.00 17.75 19.75 8.00 20.75 18.50 10.50 21.25 22.25 17.25 14.00 11.75 11.25 8.75 12.75 12.00 8.50 8.50 11.00 9.25 10.50 24.75 11.00 13.50 8.50 23.25 19.00 17.75 22.00 19.75 24.75 18.25 18.75 9.00 21.50 11.00 9.00 11.00 19.00 9.00 23.75 8.25 21.50 9.00 18.50 10.75 17.75 13.25 15.00 17.75 15.25 20.25 8.25 14.50 18.25 10.50 23.50 13.75 23.50 8.75 11.75 21.25 24.00 12.00 12.75 12.50 9.00 19.25 23.75
```
  first brick of that window closes 2026-11-09 15:53:43 ET, last 2026-11-09 19:45:00 ET; bricks of td 20261109 (30 ticks) = 49, bricks of td 20261110 (33 ticks) = 51.
- Verdict: our row is internally consistent (the same builder reproduced 60/60 bars of the other agents' pack and all of their flags); the NT8 signal is the legitimate event under u = 15.13. If the NT8 brick wicks are right (the relay's closes are identical, so the bodies are), the extra signal is the NT8 build being correct and our u from T-record wicks being 1.26 pt lower; to settle it compare the 100 ranges above brick by brick. The cell is on the knife edge for any signal whose c[i-2] sits within ~k x delta-u of the threshold: expect a few such disagreements per month between builds; this is not a rule error.



## EX-PACKS 18:02Z 1810Z: SESSION-BOUNDARY RULE for any run-merged builder (applies to this page's bar row when built on the D8 run-merged print rule)
- The last merged run before the 17:00 ET break is only KNOWN when the next different print arrives (the 18:00 ET reopen), but it belongs to the session of its FIRST record (session 5, close). It must NOT become the first print of the Asia session: the first print of the Asia session (18:00 ET) is the first record at/after 18:00 ET, and that print anchors the brick grid / first bar of Asia. Otherwise the anchor moves by the price difference between the last pre-break run and the reopen print.
- Check of ours: (1) D8_PRINT_RULE.md rule 2 says a run never crosses a session boundary (02:00, 08:30, 09:30, 12:00, 16:00, 18:00 ET) and carries the timestamp of its first record, which is the rule above; (2) the stored D8 `_CANC` row wrenko_10 in 2026-10: the open of the first Asia brick equals the first Asia print in 21 of 22 sessions, identical to the T-record row (the 22nd, 2026-10-01 session, is the same in both rows, so it is a roll-day artefact and not the boundary rule); (3) my local run-merged rebuilds (EX-PACKS, KO_SCALE_AND_PRINT_COUNT.md section E) key a run by (session, contract, price, side) so a run can never join the next session's first print. What differs from the relay's live case: the D8 builder stamps the LAST run of a session with its own last record time (it has no later print in the session), while a live builder only learns it at the reopen; this changes the known time of the last bar of session 5 only, never an Asia bar.


## SPEC 1732Z (RDO6-second-date; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Dates 2026-11-06 and 2026-11-10; wrenko rows rebuilt locally with the corrected scale (reproduce pack bars 60/60).

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `wrenko_10`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s60_T0_cd5`: target 60 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 56 eligible Asia signals listed (the date has 314 base signals in all sessions; the other 258 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | bar delta (value) | B_supertrend (value) | ALL | TAKEN
2026-11-05 18:32:20 | 105578 | E | -1 | -1 | BLOCK c26596.75<vw26539.17 | BLOCK c26596.75 ema200 26546.96 | PASS dlt-4 | BLOCK state+1 | BLOCK | -
2026-11-05 18:33:17 | 105590 | E | -1 | -1 | BLOCK c26596.75<vw26540.17 | BLOCK c26596.75 ema200 26552.22 | PASS dlt-15 | BLOCK state+1 | BLOCK | -
2026-11-05 18:38:19 | 105628 | E | +1 | +1 | BLOCK c26488.00>vw26539.19 | BLOCK c26488.00 ema200 26543.47 | PASS dlt10 | BLOCK state-1 | BLOCK | -
2026-11-05 18:39:25 | 105636 | E | +1 | +1 | BLOCK c26488.00>vw26538.34 | BLOCK c26488.00 ema200 26538.78 | PASS dlt7 | BLOCK state-1 | BLOCK | -
2026-11-05 18:45:09 | 105670 | E | -1 | -1 | BLOCK c26596.75<vw26539.11 | BLOCK c26596.75 ema200 26544.78 | BLOCK dlt1 | BLOCK state+1 | BLOCK | -
2026-11-05 18:45:40 | 105673 | E | -1 | -1 | BLOCK c26589.50<vw26539.52 | BLOCK c26589.50 ema200 26546.39 | PASS dlt-24 | BLOCK state+1 | BLOCK | -
2026-11-05 18:58:10 | 105752 | E | -1 | -1 | BLOCK c26596.75<vw26543.37 | BLOCK c26596.75 ema200 26557.01 | PASS dlt-10 | BLOCK state+1 | BLOCK | -
2026-11-05 18:59:25 | 105759 | E | +1 | +1 | PASS c26625.75>vw26544.40 | PASS c26625.75 ema200 26560.20 | PASS dlt8 | PASS state+1 | PASS | TAKEN
2026-11-05 19:02:19 | 105788 | E | -1 | -1 | BLOCK c26669.25<vw26551.97 | BLOCK c26669.25 ema200 26583.23 | BLOCK dlt19 | BLOCK state+1 | BLOCK | -
2026-11-05 19:02:45 | 105792 | E | +1 | +1 | PASS c26705.50>vw26553.28 | PASS c26705.50 ema200 26587.60 | PASS dlt31 | PASS state+1 | PASS | TAKEN
2026-11-05 19:03:34 | 105797 | E | +1 | +1 | PASS c26712.75>vw26555.32 | PASS c26712.75 ema200 26593.14 | PASS dlt2 | PASS state+1 | PASS | -
2026-11-05 19:05:10 | 105813 | E | -1 | -1 | BLOCK c26705.50<vw26561.96 | BLOCK c26705.50 ema200 26612.96 | PASS dlt-19 | BLOCK state+1 | BLOCK | -
2026-11-05 19:05:41 | 105816 | E | -1 | -1 | BLOCK c26698.25<vw26563.12 | BLOCK c26698.25 ema200 26615.77 | PASS dlt-9 | PASS state-1 | BLOCK | -
2026-11-05 19:06:35 | 105822 | E | +1 | +1 | PASS c26734.50>vw26565.19 | PASS c26734.50 ema200 26621.57 | BLOCK dlt-1 | BLOCK state-1 | BLOCK | -
2026-11-05 19:13:45 | 105854 | E | -1 | -1 | BLOCK c26770.75<vw26589.33 | BLOCK c26770.75 ema200 26665.67 | PASS dlt-35 | PASS state-1 | BLOCK | -
2026-11-05 19:15:37 | 105873 | E | +1 | +1 | PASS c26814.25>vw26595.26 | PASS c26814.25 ema200 26683.80 | PASS dlt4 | PASS state+1 | PASS | TAKEN
2026-11-05 19:18:40 | 105902 | E | -1 | -1 | BLOCK c26828.75<vw26610.85 | BLOCK c26828.75 ema200 26726.15 | PASS dlt-11 | PASS state-1 | BLOCK | -
2026-11-05 19:25:20 | 105933 | E | -1 | -1 | BLOCK c26850.50<vw26624.01 | BLOCK c26850.50 ema200 26755.98 | PASS dlt-5 | BLOCK state+1 | BLOCK | -
2026-11-05 19:27:16 | 105940 | E | +1 | +1 | PASS c26894.00>vw26627.71 | PASS c26894.00 ema200 26763.79 | PASS dlt40 | PASS state+1 | PASS | TAKEN
2026-11-05 19:27:45 | 105943 | E | +1 | +1 | PASS c26901.25>vw26629.57 | PASS c26901.25 ema200 26767.57 | PASS dlt60 | PASS state+1 | PASS | -
2026-11-05 19:32:30 | 105969 | E | +1 | +1 | PASS c26930.25>vw26643.04 | PASS c26930.25 ema200 26794.67 | PASS dlt24 | PASS state+1 | PASS | -
2026-11-05 19:34:42 | 105983 | E | +1 | +1 | PASS c26944.75>vw26649.53 | PASS c26944.75 ema200 26810.58 | PASS dlt35 | PASS state+1 | PASS | -
2026-11-05 19:36:22 | 105988 | E | -1 | -1 | BLOCK c26930.25<vw26654.25 | BLOCK c26930.25 ema200 26817.12 | PASS dlt-18 | BLOCK state+1 | BLOCK | -
2026-11-05 19:37:18 | 105993 | E | +1 | +1 | PASS c26959.25>vw26656.45 | PASS c26959.25 ema200 26823.28 | PASS dlt18 | PASS state+1 | PASS | TAKEN
2026-11-05 19:38:02 | 105996 | E | +1 | +1 | PASS c26966.50>vw26658.04 | PASS c26966.50 ema200 26827.23 | PASS dlt19 | PASS state+1 | PASS | -
2026-11-05 19:38:36 | 106000 | E | -1 | -1 | BLOCK c26944.75<vw26660.26 | BLOCK c26944.75 ema200 26832.33 | PASS dlt-15 | BLOCK state+1 | BLOCK | -
2026-11-05 19:39:13 | 106003 | E | +1 | +1 | PASS c26973.75>vw26661.67 | PASS c26973.75 ema200 26836.30 | BLOCK dlt-4 | PASS state+1 | BLOCK | -
2026-11-05 19:51:05 | 106051 | E | +1 | +1 | PASS c26872.25>vw26687.08 | PASS c26872.25 ema200 26867.80 | PASS dlt6 | BLOCK state-1 | BLOCK | -
2026-11-05 19:58:00 | 106073 | E | -1 | -1 | BLOCK c26850.50<vw26695.64 | PASS c26850.50 ema200 26872.22 | PASS dlt-71 | PASS state-1 | BLOCK | -
2026-11-05 19:59:51 | 106078 | E | +1 | +1 | PASS c26879.50>vw26696.75 | PASS c26879.50 ema200 26871.94 | PASS dlt19 | BLOCK state-1 | BLOCK | -
2026-11-05 20:01:12 | 106083 | E | +1 | +1 | PASS c26886.75>vw26698.17 | PASS c26886.75 ema200 26872.24 | PASS dlt14 | BLOCK state-1 | BLOCK | -
2026-11-05 20:01:39 | 106087 | E | +1 | +1 | PASS c26886.75>vw26698.85 | PASS c26886.75 ema200 26872.39 | PASS dlt8 | BLOCK state-1 | BLOCK | -
2026-11-05 20:02:16 | 106092 | E | +1 | +1 | PASS c26879.50>vw26699.50 | PASS c26879.50 ema200 26872.24 | PASS dlt3 | BLOCK state-1 | BLOCK | -
2026-11-05 20:02:35 | 106095 | E | +1 | +1 | PASS c26886.75>vw26699.72 | PASS c26886.75 ema200 26872.39 | PASS dlt10 | BLOCK state-1 | BLOCK | -
2026-11-05 20:03:33 | 106099 | E | +1 | +1 | PASS c26886.75>vw26700.79 | PASS c26886.75 ema200 26872.53 | PASS dlt56 | BLOCK state-1 | BLOCK | -
2026-11-05 20:04:21 | 106103 | E | -1 | -1 | BLOCK c26850.50<vw26701.42 | PASS c26850.50 ema200 26872.09 | PASS dlt-13 | PASS state-1 | BLOCK | -
2026-11-05 20:05:31 | 106117 | E | +1 | +1 | PASS c26886.75>vw26703.39 | PASS c26886.75 ema200 26869.35 | PASS dlt36 | PASS state+1 | PASS | TAKEN
2026-11-05 20:10:53 | 106175 | E | +1 | +1 | PASS c26901.25>vw26716.27 | PASS c26901.25 ema200 26896.82 | PASS dlt18 | BLOCK state-1 | BLOCK | -
2026-11-05 20:12:20 | 106180 | E | +1 | +1 | PASS c26908.50>vw26717.64 | PASS c26908.50 ema200 26896.97 | PASS dlt7 | BLOCK state-1 | BLOCK | -
2026-11-05 20:19:04 | 106223 | E | +1 | +1 | PASS c26915.75>vw26726.42 | PASS c26915.75 ema200 26909.60 | BLOCK dlt-1 | BLOCK state-1 | BLOCK | -
2026-11-05 20:20:07 | 106226 | E | +1 | +1 | PASS c26923.00>vw26726.86 | PASS c26923.00 ema200 26909.71 | PASS dlt43 | BLOCK state-1 | BLOCK | -
2026-11-05 20:22:00 | 106236 | E | -1 | -1 | BLOCK c26886.75<vw26728.70 | PASS c26886.75 ema200 26910.38 | PASS dlt-24 | PASS state-1 | BLOCK | -
2026-11-05 20:24:03 | 106245 | E | -1 | -1 | BLOCK c26879.50<vw26730.12 | PASS c26879.50 ema200 26908.01 | PASS dlt-11 | PASS state-1 | BLOCK | -
2026-11-05 20:27:44 | 106259 | E | +1 | +1 | PASS c26915.75>vw26733.03 | PASS c26915.75 ema200 26904.10 | PASS dlt38 | PASS state+1 | PASS | TAKEN
2026-11-05 20:28:37 | 106263 | E | -1 | -1 | BLOCK c26894.00<vw26733.76 | PASS c26894.00 ema200 26904.20 | PASS dlt-7 | BLOCK state+1 | BLOCK | -
2026-11-05 20:31:08 | 106288 | E | +1 | +1 | PASS c26923.00>vw26736.36 | PASS c26923.00 ema200 26899.49 | PASS dlt30 | PASS state+1 | PASS | TAKEN
2026-11-05 20:33:07 | 106292 | E | +1 | +1 | PASS c26923.00>vw26737.57 | PASS c26923.00 ema200 26899.99 | PASS dlt27 | PASS state+1 | PASS | -
2026-11-05 20:37:58 | 106311 | E | +1 | +1 | PASS c26930.25>vw26742.03 | PASS c26930.25 ema200 26906.75 | PASS dlt5 | BLOCK state-1 | BLOCK | -
2026-11-05 20:39:29 | 106314 | E | -1 | -1 | BLOCK c26901.25<vw26742.57 | PASS c26901.25 ema200 26906.80 | PASS dlt-16 | PASS state-1 | BLOCK | -
2026-11-05 20:41:40 | 106318 | E | -1 | -1 | BLOCK c26901.25<vw26743.36 | PASS c26901.25 ema200 26907.00 | BLOCK dlt13 | PASS state-1 | BLOCK | -
2026-11-05 20:47:18 | 106333 | E | +1 | +1 | PASS c26930.25>vw26746.34 | PASS c26930.25 ema200 26906.33 | PASS dlt23 | PASS state+1 | PASS | -
2026-11-05 20:57:30 | 106368 | E | +1 | +1 | PASS c26952.00>vw26756.41 | PASS c26952.00 ema200 26923.25 | PASS dlt22 | BLOCK state-1 | BLOCK | -
2026-11-05 20:58:19 | 106374 | E | -1 | -1 | BLOCK c26915.75<vw26757.11 | PASS c26915.75 ema200 26923.65 | PASS dlt-6 | PASS state-1 | BLOCK | -
2026-11-05 20:59:01 | 106377 | E | +1 | +1 | PASS c26944.75>vw26757.54 | PASS c26944.75 ema200 26924.06 | PASS dlt1 | BLOCK state-1 | BLOCK | -
2026-11-05 22:21:02 | 106573 | E | -1 | -1 | BLOCK c27024.50<vw26830.76 | PASS c27024.50 ema200 27060.29 | PASS dlt-12 | PASS state-1 | BLOCK | -
2026-11-06 00:05:20 | 106774 | E | -1 | -1 | BLOCK c27031.75<vw26854.89 | BLOCK c27031.75 ema200 27001.71 | PASS dlt-11 | BLOCK state+1 | BLOCK | -
```
##### trading date 20261110: 39 eligible Asia signals listed (the date has 224 base signals in all sessions; the other 185 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | bar delta (value) | B_supertrend (value) | ALL | TAKEN
2026-11-09 18:31:48 | 112610 | E | -1 | -1 | PASS c28022.75<vw28053.92 | PASS c28022.75 ema200 28031.22 | PASS dlt-67 | PASS state-1 | PASS | TAKEN
2026-11-09 18:35:28 | 112612 | E | +1 | +1 | BLOCK c28047.50>vw28051.00 | PASS c28047.50 ema200 28031.47 | PASS dlt35 | BLOCK state-1 | BLOCK | -
2026-11-09 18:35:37 | 112613 | E | +1 | +1 | PASS c28055.75>vw28051.03 | PASS c28055.75 ema200 28031.71 | PASS dlt25 | BLOCK state-1 | BLOCK | -
2026-11-09 18:37:48 | 112616 | E | -1 | -1 | PASS c28039.25<vw28051.44 | BLOCK c28039.25 ema200 28032.25 | PASS dlt-16 | PASS state-1 | BLOCK | -
2026-11-09 18:45:26 | 112618 | E | +1 | +1 | PASS c28064.00>vw28051.06 | PASS c28064.00 ema200 28032.80 | PASS dlt18 | BLOCK state-1 | BLOCK | -
2026-11-09 18:59:23 | 112620 | E | +1 | +1 | PASS c28080.50>vw28053.58 | PASS c28080.50 ema200 28033.66 | PASS dlt48 | PASS state+1 | PASS | -
2026-11-09 19:00:18 | 112622 | E | -1 | -1 | BLOCK c28055.75<vw28054.07 | BLOCK c28055.75 ema200 28034.18 | PASS dlt-22 | BLOCK state+1 | BLOCK | -
2026-11-09 19:01:54 | 112624 | E | +1 | +1 | PASS c28080.50>vw28054.78 | PASS c28080.50 ema200 28035.02 | PASS dlt27 | PASS state+1 | PASS | -
2026-11-09 19:03:24 | 112626 | E | +1 | +1 | PASS c28097.00>vw28056.38 | PASS c28097.00 ema200 28036.16 | PASS dlt63 | PASS state+1 | PASS | TAKEN
2026-11-09 19:06:34 | 112629 | E | -1 | -1 | BLOCK c28080.50<vw28060.79 | BLOCK c28080.50 ema200 28037.80 | PASS dlt-35 | BLOCK state+1 | BLOCK | -
2026-11-09 19:08:23 | 112632 | E | +1 | +1 | PASS c28097.00>vw28061.78 | PASS c28097.00 ema200 28039.22 | PASS dlt32 | PASS state+1 | PASS | -
2026-11-09 19:18:46 | 112635 | E | -1 | -1 | PASS c28064.00<vw28064.29 | BLOCK c28064.00 ema200 28040.20 | BLOCK dlt57 | BLOCK state+1 | BLOCK | -
2026-11-09 19:31:11 | 112641 | E | -1 | -1 | PASS c28031.00<vw28062.49 | PASS c28031.00 ema200 28040.62 | PASS dlt-5 | PASS state-1 | PASS | -
2026-11-09 19:50:30 | 112647 | E | -1 | -1 | PASS c27998.00<vw28053.54 | PASS c27998.00 ema200 28039.09 | PASS dlt-21 | PASS state-1 | PASS | TAKEN
2026-11-09 20:00:07 | 112654 | E | +1 | +1 | BLOCK c27998.00>vw28043.37 | BLOCK c27998.00 ema200 28035.44 | PASS dlt30 | BLOCK state-1 | BLOCK | -
2026-11-09 20:00:31 | 112657 | E | +1 | +1 | BLOCK c28022.75>vw28042.73 | BLOCK c28022.75 ema200 28034.82 | PASS dlt17 | BLOCK state-1 | BLOCK | -
2026-11-09 20:01:31 | 112662 | E | +1 | +1 | BLOCK c28031.00>vw28042.06 | BLOCK c28031.00 ema200 28034.15 | PASS dlt14 | PASS state+1 | BLOCK | -
2026-11-09 20:06:01 | 112674 | E | -1 | -1 | PASS c27989.75<vw28040.53 | PASS c27989.75 ema200 28032.81 | PASS dlt-27 | PASS state-1 | PASS | -
2026-11-09 20:09:48 | 112680 | E | -1 | -1 | PASS c27989.75<vw28037.86 | PASS c27989.75 ema200 28030.78 | PASS dlt-19 | PASS state-1 | PASS | -
2026-11-09 20:11:01 | 112683 | E | -1 | -1 | PASS c27981.50<vw28036.84 | PASS c27981.50 ema200 28029.65 | PASS dlt-30 | PASS state-1 | PASS | -
2026-11-09 20:11:31 | 112686 | E | -1 | -1 | PASS c27956.75<vw28035.68 | PASS c27956.75 ema200 28027.74 | PASS dlt-28 | PASS state-1 | PASS | -
2026-11-09 20:12:32 | 112693 | E | +1 | +1 | BLOCK c27973.25>vw28032.64 | BLOCK c27973.25 ema200 28022.63 | PASS dlt18 | BLOCK state-1 | BLOCK | -
2026-11-09 20:16:32 | 112699 | E | +1 | +1 | BLOCK c28006.25>vw28030.41 | BLOCK c28006.25 ema200 28020.57 | PASS dlt76 | PASS state+1 | BLOCK | -
2026-11-09 20:17:46 | 112702 | E | +1 | +1 | BLOCK c28014.50>vw28030.00 | BLOCK c28014.50 ema200 28020.07 | PASS dlt52 | PASS state+1 | BLOCK | -
2026-11-09 20:31:26 | 112714 | E | -1 | -1 | PASS c27973.25<vw28026.36 | PASS c27973.25 ema200 28017.52 | PASS dlt-33 | PASS state-1 | PASS | TAKEN
2026-11-09 20:33:53 | 112717 | E | +1 | +1 | BLOCK c28006.25>vw28025.52 | BLOCK c28006.25 ema200 28016.95 | BLOCK dlt-4 | BLOCK state-1 | BLOCK | -
2026-11-09 20:37:28 | 112720 | E | -1 | -1 | PASS c27973.25<vw28024.71 | PASS c27973.25 ema200 28015.90 | PASS dlt-38 | PASS state-1 | PASS | -
2026-11-09 20:39:33 | 112722 | E | +1 | +1 | BLOCK c27998.00>vw28024.38 | BLOCK c27998.00 ema200 28015.46 | PASS dlt7 | BLOCK state-1 | BLOCK | -
2026-11-09 20:55:46 | 112735 | E | +1 | +1 | BLOCK c28006.25>vw28022.84 | BLOCK c28006.25 ema200 28013.85 | PASS dlt13 | BLOCK state-1 | BLOCK | -
2026-11-09 21:44:35 | 112751 | E | +1 | +1 | BLOCK c28006.25>vw28021.37 | BLOCK c28006.25 ema200 28013.00 | PASS dlt2 | BLOCK state-1 | BLOCK | -
2026-11-09 22:01:49 | 112758 | E | -1 | -1 | PASS c27973.25<vw28020.16 | PASS c27973.25 ema200 28011.96 | PASS dlt-70 | PASS state-1 | PASS | TAKEN
2026-11-09 22:11:26 | 112761 | E | -1 | -1 | PASS c27965.00<vw28019.29 | PASS c27965.00 ema200 28010.90 | PASS dlt-19 | PASS state-1 | PASS | -
2026-11-09 22:25:43 | 112764 | E | -1 | -1 | PASS c27956.75<vw28017.40 | PASS c27956.75 ema200 28009.62 | PASS dlt-42 | PASS state-1 | PASS | -
2026-11-09 22:36:53 | 112767 | E | -1 | -1 | PASS c27932.00<vw28015.20 | PASS c27932.00 ema200 28007.57 | PASS dlt-15 | PASS state-1 | PASS | -
2026-11-09 23:18:45 | 112789 | E | +1 | +1 | BLOCK c27907.25>vw27996.46 | BLOCK c27907.25 ema200 27986.13 | PASS dlt30 | PASS state+1 | BLOCK | -
2026-11-09 23:28:15 | 112797 | E | +1 | +1 | BLOCK c27956.75>vw27994.07 | BLOCK c27956.75 ema200 27982.38 | PASS dlt11 | PASS state+1 | BLOCK | -
2026-11-09 23:53:25 | 112801 | E | +1 | +1 | BLOCK c27956.75>vw27992.33 | BLOCK c27956.75 ema200 27980.89 | PASS dlt31 | PASS state+1 | BLOCK | -
2026-11-10 00:07:11 | 112808 | E | +1 | +1 | BLOCK c27965.00>vw27991.55 | BLOCK c27965.00 ema200 27979.34 | BLOCK dlt-3 | PASS state+1 | BLOCK | -
2026-11-10 00:53:02 | 112822 | E | -1 | -1 | BLOCK c28022.75<vw27993.62 | BLOCK c28022.75 ema200 27983.57 | PASS dlt-22 | BLOCK state+1 | BLOCK | -
```

