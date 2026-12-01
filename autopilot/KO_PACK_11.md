# KO_PACK_11: RDO18: 2600-contract VOLUME bars (corrected scale), levels VWAP-family break (n 2, k 0.5 x 5 pt, both sides), no filter, bracket 40 target / 15 stop, no time exit (EX-RDO2, 2026-12-01; research only, nothing on live/execution servers)

Status: CANDIDATE from the redo of the Asia knock-out population on corrected-scale bars (EX_REDO.md section 6 row, EX_RDO2.md exact read of set TL3_HF_RDO18): chosen on P0..P2 tape (2026-05-13..11-13 / 2025-11-13..2026-05-12 / 2025-05-13..11-12) from the Asia ladder population, passes net > 0 and >= 60% of P0 net per session in P1 and P2, long share 35-65% in P0-P2; exact engine all five periods positive: YES; both worst NQ quarters positive: YES (Aug-Oct 2023 397, Jan-Mar 2025 2,451). 42-month exact: net 49,354, max DD 6,600, return/DD 7.5. Weak spots: (1) P0 is a SHORT story: exact P0 longs -$1.2k, shorts +$13.2k (tape the same); over 42 months longs +19.4k, shorts +30.0k; (2) small cell: P0 +$11,988 on a $6,600 drawdown; (3) exact captures 52% of the tape dollars in P2 (+7,338 vs +14,148); (4) quarters positive but thin in Aug-Oct 2023 (+397). Selected after seeing P0..P2 (in-sample for the pick; P3 / P4 and 2023 untouched). Not a build decision. Selection among the 7 exact-engine BOTH cells of RDO1..30: highest 42-month return/DD among cells that have no KO_PACK yet.

## Exact-engine record (set TL3_HF_RDO18_vol_2600, 1 lot, book MF1, fee $4.84/trade; 42 months 2023-04..2026-10 without 2025-11; exact runs end 2026-10-30) beside the tape estimator (to 2026-11-13)
| period | exact net $ / max DD $ / R/DD | tape trades | tape net $ | tape max DD $ | tape R/DD | tape longs net $ | tape shorts net $ |
|---|---|---|---|---|---|---|---|
| P0 | 11,988 / 6,600 / 1.8 | 319 | 13,285 | 5,466 | 2.43 | -1,236 | 14,521 |
| P1 | 14,368 / 3,400 / 4.2 | 236 | 16,621 | 4,841 | 3.43 | 5,717 | 10,904 |
| P2 | 7,338 / 2,103 / 3.5 | 194 | 14,148 | 2,189 | 6.46 | 10,074 | 4,074 |
| P3 | 5,850 / 4,039 / 1.4 | 200 | 6,856 | 5,004 | 1.37 | 1,477 | 5,379 |
| P4 | 10,604 / 4,510 / 2.4 | 181 | 13,787 | 5,142 | 2.68 | 7,672 | 6,115 |

Exact P0 longs / shorts net $: -1,238 / 13,226; P1 4,957 / 9,412; P2 8,071 / -733; 42 months 19,354 / 30,000. Worst NQ quarters (net $ of the cell): Aug-Oct 2023 397, Jan-Mar 2025 2,451. Exact/tape ratio P0 (same months, EX_RDO2 T3) 1.07; exact trades / tape trades P0 267 / 301. Periods: P0 2026-05-13..11-13 (exact to 10-30), P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12 (tape periods cut on the entry timestamp, so a boundary trade can differ from the EX_REDO table by one trade).
Sleeve value (EX_RDO2 T4, 1 lot, daily grid): alone L3M 2,483, L6M 12,961, 42m 49,044; added to the live Asia row: 42m 1,119,297 (live 1,070,252), Asia max DD 54,911 (live 51,117); added to the v47 joint: 42m 4,627,918, joint max DD 98,891 (live 98,342), L3M joint DD 52,208 (live 53,509). It does not replace AS-NR7 / RSI / PNF (EX_RDO2 T4).

## Definitions
Cell: row `vol_2600`, base `LAD_levels_vwap_break_1274_both_WITH`, filter set `bare`, bracket `e_t40_s15_T0_cd5` (family e: target / stop in points as in the name, T0 = no time exit, cd5 = 5-bar cooldown; cd1 for families c / d).

## Bar row
* vol_2600: volume bars of 2600 x s_vol CONTRACTS (same builder and scale rule as vol_500; ~3,000 contracts per bar in Nov 2026); restart at session / contract change, part = 1 for the unfinished bar. Corrected-scale row (rebuilt months where s_vol changed).

## Triggers (grid registry modules, code/th_grid/<module>.py, signal_fn(bars, params) -> (side, bar_idx, sig_ts); edge events, evaluated on bar i with bars <= i)
* base_1274: trig_levels_vwap | break | {"n": 2, "k": 0.5} | mode both: 8 VWAP lines (session, RTH, London, prior-day, weekly, monthly, prior-day-extreme anchored); the signal is the second close beyond a line by k x U0 = 2.5 points (plain variant, fixed 5-point unit).
## Filters (code/hf/hf_stack.build_words; all read AT THE SIGNAL BAR i close, causal, on the row's continuous bar series; long needs the condition true, short needs its mirror)
* bare: no indicator filter; only the row rules (part == 0, Asia session, cooldown, one position).
## Tape-blocked signal rule and bracket (code/hf/hf_core.py walk_multi + block_acc, identical to gcore2.walk1 on 2,400 test trades)
* entry: market order stamped known_ts + 1 s, filled at the first print at/after it + measured slip (autopilot/BAR_SLIPPAGE_TABLE.csv, 2 lots, session x bar family: price rows 'rng', activity rows 'vol'); one position at a time per cell; a signal is skipped while a trade is open or within the cooldown: cd1 = no new entry on the bar in which the exit happened (entry bar index must exceed the exit bar), cd5 = 5 bars after the exit's bar; cap none.
* bracket: stop = first print at or through the stop level, exit print minus/plus 1 tick; target = first print one tick THROUGH the target level, exit at the level; T0 = no time exit, every trade flat at the session end (Asia 02:00 ET) at the last print -/+ 1 tick (bell); T<m> = time exit m minutes after the fill, first print after it.
* fee $4.84 per lot round trip (0.242 pt); points x $20.
* NOTE: in the exact engine the same events are injected through th_majorf/mf_inject (uw_inject style, native stop/target bracket, engine fills): the engine blocks while a position is open and applies its gates (taken ~60% of tape signals in the RV template).


## VECTORS (generated from the corrected bar row + tape by code/ex_rdo2/ko_pack4v.py (= code/hf/ko_pack.py with the corrected-row loader) on the tape-estimator trade list of the EX_REDO run; the module state functions and filter bits are the ones the stacked run used)
### Trigger as coded
- module `th_grid/trig_levels_vwap.py`, `signal_fn(b, par)`, par = {"n": 2, "k": 0.5} with variant = `break`, mode `both`, side convention of this cell: WITH (as the module emits); base tag `LAD_levels_vwap_break_1274_both_WITH`
- module docstring:
```

```
- row `vol_2600`: 219651 bars
### Filters (mask M = 0 binary 0b0; a signal passes iff (word & M) == M; word = WL for long, WS for short)
- state is read at the SIGNAL BAR itself (index bar_idx = the bar whose closing print revealed the signal, known_ts); no look-ahead beyond that bar; part bars: only bars with part_ok & sess_ok & session code 0 (Asia) are eligible.
### Bracket / trade control (cell `e_t40_s15_T0_cd5`)
- family e: target 40 pt, stop 15 pt, time exit 0 min (0 = none, session end 02:00 ET flat), cooldown 5 completed bars after an exit, one position at a time, 1 lot; entry = first print >= known_ts + 1 s + measured slip (hf_core walk), stop fills at the first print at/through the level, target needs a print 1 tick THROUGH (HF_TGT_OFF=1); fee $4.84 per lot.
### Counts
- signals of the base trigger in Asia eligible bars: 3090; PASS the filter mask: 3090; trades in the tape list: 1453
### Last 30 PASSING signals, then the last 30 BLOCKED signals (state of each required condition; TAKEN = a trade exists in the tape list for that bar, else cooldown / open position / session rule)
```
2026-11-08 18:55:23 bar 218459 side -1 o/h/l/c 26948.25/26993.50/26910.50/26952.00 dlt 150 vw 27030.66 ema100 27129.68 ema200 27144.16 ema500 27330.97 atr14 76.785 atr800 47.606 vr800 1.613 |  | PASS -
2026-11-08 19:35:49 bar 218463 side -1 o/h/l/c 27010.25/27023.00/26946.75/26973.75 dlt 261 vw 27016.05 ema100 27119.39 ema200 27138.35 ema500 27325.65 atr14 80.444 atr800 47.823 vr800 1.682 |  | PASS TAKEN
2026-11-08 20:00:40 bar 218466 side +1 o/h/l/c 27059.75/27153.00/27048.25/27130.50 dlt 163 vw 27017.72 ema100 27115.19 ema200 27135.64 ema500 27322.32 atr14 86.500 atr800 48.059 vr800 1.800 |  | PASS -
2026-11-08 20:10:23 bar 218467 side +1 o/h/l/c 27129.50/27155.50/27085.50/27093.75 dlt -153 vw 27023.97 ema100 27114.77 ema200 27135.22 ema500 27321.40 atr14 85.321 atr800 48.087 vr800 1.774 |  | PASS -
2026-11-08 20:16:58 bar 218468 side -1 o/h/l/c 27090.75/27104.25/26937.00/26950.00 dlt 51 vw 27022.29 ema100 27111.50 ema200 27133.38 ema500 27319.92 atr14 91.173 atr800 48.236 vr800 1.890 |  | PASS -
2026-11-08 20:25:50 bar 218469 side -1 o/h/l/c 26950.75/26999.75/26928.75/26979.25 dlt 305 vw 27019.17 ema100 27108.89 ema200 27131.84 ema500 27318.56 atr14 89.732 atr800 48.264 vr800 1.859 |  | PASS TAKEN
2026-11-08 20:56:43 bar 218472 side +1 o/h/l/c 27130.00/27153.00/27101.25/27146.50 dlt 1 vw 27025.89 ema100 27107.85 ema200 27130.62 ema500 27315.84 atr14 89.505 atr800 48.417 vr800 1.849 |  | PASS -
2026-11-08 21:22:34 bar 218474 side +1 o/h/l/c 27196.25/27252.25/27185.75/27248.00 dlt 211 vw 27041.79 ema100 27112.35 ema200 27132.44 ema500 27315.09 atr14 88.293 atr800 48.499 vr800 1.820 |  | PASS -
2026-11-09 00:37:28 bar 218484 side -1 o/h/l/c 27143.50/27204.25/27136.50/27151.75 dlt 9 vw 27102.93 ema100 27134.21 ema200 27142.14 ema500 27311.96 atr14 74.681 atr800 48.662 vr800 1.535 |  | PASS TAKEN
2026-11-09 01:17:04 bar 218486 side -1 o/h/l/c 27097.00/27135.50/27088.75/27105.00 dlt 404 vw 27103.58 ema100 27132.91 ema200 27141.33 ema500 27310.28 atr14 73.619 atr800 48.710 vr800 1.511 |  | PASS -
2026-11-09 19:19:48 bar 218717 side +1 o/h/l/c 28086.00/28109.00/28043.75/28046.25 dlt -71 vw 28059.53 ema100 27977.51 ema200 27831.20 ema500 27618.33 atr14 36.200 atr800 46.618 vr800 0.777 |  | PASS TAKEN
2026-11-09 19:44:31 bar 218718 side -1 o/h/l/c 28046.25/28071.50/28011.75/28022.25 dlt 51 vw 28053.44 ema100 27978.39 ema200 27833.11 ema500 27619.94 atr14 37.882 atr800 46.634 vr800 0.812 |  | PASS -
2026-11-09 20:00:07 bar 218719 side -1 o/h/l/c 28021.25/28021.75/27969.00/28002.75 dlt -227 vw 28042.32 ema100 27978.87 ema200 27834.79 ema500 27621.47 atr14 38.980 atr800 46.642 vr800 0.836 |  | PASS -
2026-11-09 22:14:43 bar 218726 side -1 o/h/l/c 27997.75/28025.00/27961.00/27963.00 dlt -167 vw 28016.54 ema100 27980.97 ema200 27845.62 ema500 27631.79 atr14 49.143 atr800 46.800 vr800 1.050 |  | PASS TAKEN
2026-11-10 00:10:30 bar 218731 side +1 o/h/l/c 27950.50/27987.50/27932.00/27977.50 dlt 91 vw 27990.03 ema100 27975.90 ema200 27849.61 ema500 27637.64 atr14 53.431 atr800 46.902 vr800 1.139 |  | PASS -
2026-11-10 01:09:09 bar 218733 side +1 o/h/l/c 28043.25/28050.50/28002.00/28015.50 dlt -205 vw 27993.31 ema100 27977.99 ema200 27853.17 ema500 27640.76 atr14 54.178 atr800 46.933 vr800 1.154 |  | PASS TAKEN
2026-11-10 01:35:19 bar 218734 side -1 o/h/l/c 28015.00/28024.25/27969.75/27997.25 dlt -79 vw 27993.50 ema100 27978.37 ema200 27854.60 ema500 27642.18 atr14 54.201 atr800 46.943 vr800 1.155 |  | PASS -
2026-11-11 19:01:02 bar 219148 side -1 o/h/l/c 28209.50/28245.75/28194.50/28217.50 dlt -40 vw 28219.51 ema100 28454.70 ema200 28374.93 ema500 28128.11 atr14 57.813 atr800 45.423 vr800 1.273 |  | PASS TAKEN
2026-11-11 20:09:10 bar 219152 side -1 o/h/l/c 28214.25/28240.00/28190.50/28204.50 dlt -44 vw 28220.18 ema100 28436.54 ema200 28368.79 ema500 28129.55 atr14 62.206 atr800 45.577 vr800 1.365 |  | PASS -
2026-11-11 20:48:04 bar 219154 side +1 o/h/l/c 28259.75/28302.00/28248.50/28269.00 dlt 38 vw 28225.47 ema100 28429.83 ema200 28366.75 ema500 28130.63 atr14 63.179 atr800 45.638 vr800 1.384 |  | PASS TAKEN
2026-11-12 00:12:21 bar 219163 side -1 o/h/l/c 28215.00/28232.50/28183.50/28184.00 dlt -51 vw 28245.34 ema100 28403.55 ema200 28358.55 ema500 28135.64 atr14 58.898 atr800 45.735 vr800 1.288 |  | PASS TAKEN
2026-11-12 18:36:35 bar 219378 side +1 o/h/l/c 28465.50/28532.00/28462.50/28527.00 dlt 423 vw 28478.21 ema100 28412.23 ema200 28392.36 ema500 28272.54 atr14 42.164 atr800 45.988 vr800 0.917 |  | PASS TAKEN
2026-11-12 18:43:12 bar 219379 side +1 o/h/l/c 28527.00/28603.75/28525.25/28601.25 dlt 391 vw 28511.06 ema100 28415.97 ema200 28394.44 ema500 28273.85 atr14 44.760 atr800 46.029 vr800 0.972 |  | PASS -
2026-11-12 19:20:34 bar 219382 side +1 o/h/l/c 28584.25/28593.00/28537.75/28539.25 dlt -273 vw 28532.96 ema100 28423.64 ema200 28398.96 ema500 28277.11 atr14 50.529 atr800 46.136 vr800 1.095 |  | PASS -
2026-11-12 19:57:14 bar 219384 side -1 o/h/l/c 28491.50/28502.25/28453.00/28494.00 dlt 55 vw 28523.37 ema100 28426.35 ema200 28400.82 ema500 28278.83 atr14 51.812 atr800 46.171 vr800 1.122 |  | PASS TAKEN
2026-11-12 20:46:02 bar 219387 side +1 o/h/l/c 28549.00/28570.00/28529.25/28555.25 dlt 49 vw 28522.55 ema100 28432.40 ema200 28404.64 ema500 28281.82 atr14 54.917 atr800 46.253 vr800 1.187 |  | PASS -
2026-11-12 21:51:14 bar 219390 side -1 o/h/l/c 28496.00/28548.00/28486.75/28487.25 dlt 111 vw 28524.00 ema100 28437.28 ema200 28407.94 ema500 28284.62 atr14 56.161 atr800 46.306 vr800 1.213 |  | PASS TAKEN
2026-11-12 22:33:05 bar 219392 side -1 o/h/l/c 28448.75/28459.50/28393.00/28398.75 dlt -313 vw 28513.90 ema100 28436.74 ema200 28408.25 ema500 28285.73 atr14 57.287 atr800 46.351 vr800 1.236 |  | PASS -
2026-11-12 22:52:07 bar 219393 side -1 o/h/l/c 28399.25/28418.00/28372.75/28372.75 dlt -15 vw 28506.48 ema100 28435.47 ema200 28407.90 ema500 28286.08 atr14 56.427 atr800 46.350 vr800 1.217 |  | PASS -
2026-11-12 23:05:42 bar 219394 side -1 o/h/l/c 28373.00/28374.25/28315.25/28365.25 dlt -157 vw 28497.88 ema100 28434.08 ema200 28407.47 ema500 28286.40 atr14 56.611 atr800 46.365 vr800 1.221 |  | PASS -
--- blocked ---
```
### 60 bars ending at the last PASS signal bar (2026-11-12 23:05:42): every intermediate value
```
bar | close ts ET | o | h | l | c | dlt | vw | ema100 | ema200 | ema500 | tr | atr14 | atr800 | vr800 | supertrend | macd | psar | adx_di | heikin | hma_turn | kama | ma_ema
219335 | 2026-11-12 14:01:48 | 28439.25 | 28440.25 | 28392.25 | 28407.00 | -196 | 28331.19 | 28443.89 | 28395.02 | 28251.12 | 48.00 | 40.236 | 46.443 | 0.866 | -1 -1 -1 -1 -1 -1 -1 -1
219336 | 2026-11-12 14:03:46 | 28407.25 | 28415.75 | 28373.75 | 28376.75 | -350 | 28331.49 | 28442.56 | 28394.84 | 28251.62 | 42.00 | 40.362 | 46.437 | 0.869 | -1 -1 -1 -1 -1 -1 -1 -1
219337 | 2026-11-12 14:06:02 | 28377.00 | 28428.25 | 28373.75 | 28413.25 | 316 | 28331.86 | 28441.98 | 28395.02 | 28252.27 | 54.50 | 41.372 | 46.447 | 0.891 | -1 -1 -1 -1 -1 -1 -1 -1
219338 | 2026-11-12 14:10:22 | 28414.00 | 28450.00 | 28408.50 | 28448.25 | 240 | 28332.39 | 28442.10 | 28395.55 | 28253.05 | 41.50 | 41.381 | 46.441 | 0.891 | -1 -1 -1 -1 -1 +1 -1 -1
219339 | 2026-11-12 14:15:40 | 28448.00 | 28457.00 | 28430.50 | 28433.75 | -79 | 28332.94 | 28441.94 | 28395.93 | 28253.77 | 26.50 | 40.318 | 46.416 | 0.869 | -1 -1 +1 -1 -1 +1 -1 -1
219340 | 2026-11-12 14:20:24 | 28434.50 | 28466.50 | 28427.25 | 28454.00 | 380 | 28333.52 | 28442.18 | 28396.51 | 28254.57 | 39.25 | 40.242 | 46.407 | 0.867 | -1 +1 +1 -1 +1 +1 -1 +1
219341 | 2026-11-12 14:25:19 | 28454.00 | 28454.75 | 28411.50 | 28419.00 | -76 | 28334.00 | 28441.72 | 28396.74 | 28255.23 | 43.25 | 40.457 | 46.403 | 0.872 | -1 +1 +1 -1 +1 +1 -1 -1
219342 | 2026-11-12 14:31:08 | 28418.25 | 28425.00 | 28387.75 | 28390.50 | 63 | 28334.33 | 28440.70 | 28396.67 | 28255.77 | 37.25 | 40.228 | 46.392 | 0.867 | -1 -1 +1 -1 +1 +1 -1 -1
219343 | 2026-11-12 14:34:45 | 28390.25 | 28401.00 | 28370.00 | 28398.75 | 137 | 28334.61 | 28439.87 | 28396.69 | 28256.34 | 31.00 | 39.568 | 46.373 | 0.853 | -1 -1 -1 -1 -1 -1 -1 -1
219344 | 2026-11-12 14:39:03 | 28398.50 | 28404.50 | 28360.00 | 28360.25 | -376 | 28334.81 | 28438.30 | 28396.33 | 28256.75 | 44.50 | 39.921 | 46.370 | 0.861 | -1 -1 -1 -1 -1 -1 -1 -1
219345 | 2026-11-12 14:43:08 | 28360.00 | 28382.50 | 28346.25 | 28382.50 | 40 | 28334.98 | 28437.19 | 28396.19 | 28257.25 | 36.25 | 39.658 | 46.358 | 0.855 | -1 -1 -1 -1 -1 -1 -1 -1
219346 | 2026-11-12 14:49:24 | 28381.75 | 28389.00 | 28367.00 | 28376.25 | 64 | 28335.19 | 28435.98 | 28396.00 | 28257.73 | 22.00 | 38.397 | 46.327 | 0.829 | -1 -1 -1 -1 -1 -1 -1 -1
219347 | 2026-11-12 14:54:07 | 28376.50 | 28400.00 | 28365.75 | 28382.25 | -36 | 28335.42 | 28434.92 | 28395.86 | 28258.23 | 34.25 | 38.101 | 46.312 | 0.823 | -1 -1 -1 -1 -1 -1 -1 -1
219348 | 2026-11-12 14:59:23 | 28382.50 | 28401.25 | 28366.00 | 28377.00 | -358 | 28335.64 | 28433.77 | 28395.67 | 28258.70 | 35.25 | 37.897 | 46.298 | 0.819 | -1 -1 -1 -1 -1 -1 -1 -1
219349 | 2026-11-12 15:03:18 | 28378.00 | 28384.25 | 28340.25 | 28348.50 | -246 | 28335.75 | 28432.08 | 28395.20 | 28259.06 | 44.00 | 38.333 | 46.296 | 0.828 | -1 -1 -1 -1 -1 -1 -1 -1
219350 | 2026-11-12 15:08:07 | 28348.50 | 28381.25 | 28346.50 | 28354.75 | -203 | 28335.87 | 28430.55 | 28394.80 | 28259.44 | 34.75 | 38.077 | 46.281 | 0.823 | -1 -1 -1 -1 -1 -1 -1 -1
219351 | 2026-11-12 15:11:43 | 28355.00 | 28378.75 | 28343.50 | 28356.25 | -144 | 28335.98 | 28429.08 | 28394.42 | 28259.83 | 35.25 | 37.875 | 46.267 | 0.819 | -1 -1 -1 -1 -1 -1 -1 -1
219352 | 2026-11-12 15:15:33 | 28356.00 | 28359.00 | 28327.50 | 28331.75 | -376 | 28336.00 | 28427.15 | 28393.79 | 28260.11 | 31.50 | 37.420 | 46.249 | 0.809 | -1 -1 -1 -1 -1 -1 -1 -1
219353 | 2026-11-12 15:19:05 | 28331.50 | 28343.50 | 28311.50 | 28342.50 | -34 | 28335.98 | 28425.48 | 28393.28 | 28260.44 | 32.00 | 37.033 | 46.231 | 0.801 | -1 -1 -1 -1 -1 -1 -1 -1
219354 | 2026-11-12 15:21:52 | 28342.50 | 28389.25 | 28342.50 | 28388.75 | 127 | 28336.16 | 28424.75 | 28393.24 | 28260.96 | 46.75 | 37.727 | 46.232 | 0.816 | -1 +1 -1 -1 -1 +1 -1 +1
219355 | 2026-11-12 15:26:35 | 28387.75 | 28392.00 | 28364.25 | 28375.75 | -461 | 28336.35 | 28423.78 | 28393.06 | 28261.41 | 27.75 | 37.014 | 46.209 | 0.801 | -1 +1 +1 -1 -1 +1 -1 -1
219356 | 2026-11-12 15:30:15 | 28375.50 | 28376.75 | 28344.00 | 28344.25 | -270 | 28336.44 | 28422.21 | 28392.58 | 28261.74 | 32.75 | 36.710 | 46.192 | 0.795 | -1 +1 +1 -1 -1 +1 -1 -1
219357 | 2026-11-12 15:32:18 | 28344.25 | 28346.50 | 28302.00 | 28306.75 | -420 | 28336.36 | 28419.92 | 28391.72 | 28261.92 | 44.50 | 37.266 | 46.190 | 0.807 | -1 -1 -1 -1 -1 -1 -1 -1
219358 | 2026-11-12 15:35:32 | 28307.00 | 28332.25 | 28302.25 | 28327.50 | -30 | 28336.28 | 28418.09 | 28391.08 | 28262.19 | 30.00 | 36.747 | 46.169 | 0.796 | -1 -1 -1 -1 -1 -1 -1 -1
219359 | 2026-11-12 15:39:59 | 28327.75 | 28357.25 | 28320.25 | 28356.25 | 104 | 28336.32 | 28416.86 | 28390.74 | 28262.56 | 37.00 | 36.765 | 46.158 | 0.797 | -1 +1 -1 -1 -1 -1 -1 -1
219360 | 2026-11-12 15:44:37 | 28356.00 | 28367.00 | 28334.75 | 28342.00 | -286 | 28336.37 | 28415.38 | 28390.25 | 28262.88 | 32.25 | 36.443 | 46.141 | 0.790 | -1 +1 -1 -1 -1 -1 -1 -1
219361 | 2026-11-12 15:48:45 | 28342.25 | 28371.25 | 28339.25 | 28364.00 | -52 | 28336.47 | 28414.36 | 28389.99 | 28263.28 | 32.00 | 36.125 | 46.123 | 0.783 | -1 +1 -1 -1 +1 +1 -1 -1
219362 | 2026-11-12 15:51:06 | 28364.00 | 28377.75 | 28345.00 | 28348.25 | -226 | 28336.57 | 28413.06 | 28389.58 | 28263.62 | 32.75 | 35.884 | 46.106 | 0.778 | -1 +1 -1 -1 +1 +1 -1 -1
219363 | 2026-11-12 15:54:27 | 28348.75 | 28373.00 | 28346.75 | 28357.00 | -12 | 28336.67 | 28411.95 | 28389.25 | 28263.99 | 26.25 | 35.196 | 46.081 | 0.764 | -1 +1 -1 -1 +1 +1 -1 -1
219364 | 2026-11-12 15:55:52 | 28357.00 | 28374.25 | 28336.50 | 28348.25 | -38 | 28336.74 | 28410.68 | 28388.84 | 28264.33 | 37.75 | 35.378 | 46.071 | 0.768 | -1 +1 -1 -1 +1 +1 -1 -1
219365 | 2026-11-12 15:58:00 | 28348.25 | 28383.50 | 28346.00 | 28378.75 | 246 | 28336.89 | 28410.05 | 28388.74 | 28264.79 | 37.50 | 35.530 | 46.060 | 0.771 | -1 +1 +1 -1 +1 +1 -1 +1
219366 | 2026-11-12 15:59:20 | 28379.25 | 28393.50 | 28373.25 | 28393.00 | -34 | 28337.11 | 28409.71 | 28388.79 | 28265.30 | 20.25 | 34.439 | 46.028 | 0.748 | -1 +1 +1 -1 +1 +1 -1 +1
219367 | 2026-11-12 15:59:45 | 28393.00 | 28396.00 | 28375.50 | 28383.50 | -54 | 28337.32 | 28409.19 | 28388.73 | 28265.77 | 20.50 | 33.443 | 45.996 | 0.727 | -1 +1 +1 -1 +1 +1 -1 +1
219368 | 2026-11-12 15:59:57 | 28383.25 | 28390.50 | 28380.25 | 28384.25 | -168 | 28337.53 | 28408.70 | 28388.69 | 28266.24 | 10.25 | 31.786 | 45.951 | 0.692 | -1 +1 +1 -1 +1 +1 -1 +1
219369 | 2026-11-12 15:59:59 | 28384.25 | 28391.50 | 28379.25 | 28387.75 | -63 | 28337.66 | 28408.29 | 28388.68 | 28266.73 | 12.25 | 30.391 | 45.909 | 0.662 | -1 +1 +1 -1 +1 +1 -1 +1
219370 | 2026-11-12 16:01:06 | 28387.50 | 28406.25 | 28375.25 | 28381.50 | -220 | 28337.88 | 28407.76 | 28388.61 | 28267.19 | 31.00 | 30.434 | 45.891 | 0.663 | -1 +1 +1 -1 +1 +1 -1 +1
219371 | 2026-11-12 16:04:26 | 28381.00 | 28420.25 | 28378.50 | 28393.50 | 180 | 28338.14 | 28407.47 | 28388.66 | 28267.69 | 41.75 | 31.243 | 45.885 | 0.681 | -1 +1 +1 -1 +1 +1 -1 +1
219372 | 2026-11-12 16:07:02 | 28393.75 | 28456.00 | 28375.75 | 28439.00 | 94 | 28338.51 | 28408.10 | 28389.16 | 28268.38 | 80.25 | 34.743 | 45.928 | 0.756 | +1 +1 +1 -1 +1 +1 +1 +1
219373 | 2026-11-12 16:16:13 | 28440.00 | 28447.50 | 28417.50 | 28417.50 | -38 | 28338.89 | 28408.28 | 28389.44 | 28268.97 | 30.00 | 34.404 | 45.909 | 0.749 | +1 +1 +1 -1 +1 +1 -1 +1
219374 | 2026-11-12 16:34:26 | 28417.25 | 28447.50 | 28384.00 | 28438.50 | 73 | 28339.26 | 28408.88 | 28389.93 | 28269.65 | 63.50 | 36.483 | 45.930 | 0.794 | +1 +1 +1 -1 +1 +1 +1 +1
219375 | 2026-11-12 16:57:55 | 28438.50 | 28450.50 | 28395.75 | 28410.75 | -64 | 28339.60 | 28408.92 | 28390.13 | 28270.21 | 54.75 | 37.787 | 45.942 | 0.823 | +1 +1 +1 -1 +1 +1 -1 +1
219376 | 2026-11-12 16:59:59 | 28410.50 | 28410.50 | 28399.75 | 28401.50 | -31 | 28339.63 | 28408.77 | 28390.25 | 28270.73 | 11.00 | 35.874 | 45.898 | 0.782 | +1 +1 +1 -1 +1 +1 -1 +1
219377 | 2026-11-12 18:19:13 | 28399.25 | 28488.00 | 28393.50 | 28466.25 | 171 | 28449.25 | 28409.91 | 28391.00 | 28271.52 | 94.50 | 40.062 | 45.959 | 0.872 | +1 +1 +1 -1 +1 +1 +1 +1
219378 | 2026-11-12 18:36:35 | 28465.50 | 28532.00 | 28462.50 | 28527.00 | 423 | 28478.21 | 28412.23 | 28392.36 | 28272.54 | 69.50 | 42.164 | 45.988 | 0.917 | +1 +1 +1 -1 +1 +1 +1 +1
219379 | 2026-11-12 18:43:12 | 28527.00 | 28603.75 | 28525.25 | 28601.25 | 391 | 28511.06 | 28415.97 | 28394.44 | 28273.85 | 78.50 | 44.760 | 46.029 | 0.972 | +1 +1 +1 -1 +1 +1 +1 +1
219380 | 2026-11-12 18:52:10 | 28601.25 | 28607.75 | 28513.25 | 28519.50 | -415 | 28520.00 | 28418.02 | 28395.68 | 28274.83 | 94.50 | 48.313 | 46.089 | 1.048 | +1 +1 +1 -1 +1 +1 +1 +1
219381 | 2026-11-12 19:05:43 | 28519.75 | 28586.75 | 28512.50 | 28584.00 | 246 | 28528.22 | 28421.31 | 28397.55 | 28276.06 | 74.25 | 50.165 | 46.124 | 1.088 | +1 +1 +1 -1 +1 +1 +1 +1
219382 | 2026-11-12 19:20:34 | 28584.25 | 28593.00 | 28537.75 | 28539.25 | -273 | 28532.96 | 28423.64 | 28398.96 | 28277.11 | 55.25 | 50.529 | 46.136 | 1.095 | +1 +1 +1 -1 +1 +1 +1 +1
219383 | 2026-11-12 19:36:14 | 28539.50 | 28549.00 | 28477.75 | 28491.50 | -153 | 28529.12 | 28424.99 | 28399.88 | 28277.97 | 71.25 | 52.009 | 46.167 | 1.127 | +1 +1 -1 -1 +1 +1 +1 +1
219384 | 2026-11-12 19:57:14 | 28491.50 | 28502.25 | 28453.00 | 28494.00 | 55 | 28523.37 | 28426.35 | 28400.82 | 28278.83 | 49.25 | 51.812 | 46.171 | 1.122 | +1 +1 -1 -1 +1 -1 +1 +1
219385 | 2026-11-12 20:12:05 | 28494.00 | 28507.00 | 28446.25 | 28484.75 | -3 | 28518.47 | 28427.51 | 28401.66 | 28279.65 | 60.75 | 52.450 | 46.189 | 1.136 | +1 +1 -1 -1 -1 -1 +1 +1
219386 | 2026-11-12 20:25:22 | 28485.75 | 28572.00 | 28469.75 | 28549.00 | 205 | 28519.65 | 28429.92 | 28403.12 | 28280.73 | 102.25 | 56.007 | 46.259 | 1.211 | +1 +1 -1 -1 -1 -1 +1 +1
219387 | 2026-11-12 20:46:02 | 28549.00 | 28570.00 | 28529.25 | 28555.25 | 49 | 28522.55 | 28432.40 | 28404.64 | 28281.82 | 40.75 | 54.917 | 46.253 | 1.187 | +1 +1 -1 -1 -1 -1 +1 +1
219388 | 2026-11-12 21:09:56 | 28555.50 | 28582.25 | 28545.00 | 28566.75 | 2 | 28526.06 | 28435.06 | 28406.25 | 28282.96 | 37.25 | 53.655 | 46.241 | 1.160 | +1 +1 +1 -1 +1 +1 +1 +1
219389 | 2026-11-12 21:27:15 | 28566.25 | 28567.50 | 28484.25 | 28496.00 | -399 | 28525.28 | 28436.27 | 28407.14 | 28283.81 | 83.25 | 55.769 | 46.288 | 1.205 | +1 +1 +1 -1 +1 -1 +1 +1
219390 | 2026-11-12 21:51:14 | 28496.00 | 28548.00 | 28486.75 | 28487.25 | 111 | 28524.00 | 28437.28 | 28407.94 | 28284.62 | 61.25 | 56.161 | 46.306 | 1.213 | +1 -1 +1 -1 +1 -1 -1 -1
219391 | 2026-11-12 22:13:40 | 28487.00 | 28510.75 | 28448.75 | 28448.75 | -151 | 28520.36 | 28437.50 | 28408.35 | 28285.28 | 62.00 | 56.578 | 46.326 | 1.221 | +1 -1 -1 -1 -1 -1 -1 -1
219392 | 2026-11-12 22:33:05 | 28448.75 | 28459.50 | 28393.00 | 28398.75 | -313 | 28513.90 | 28436.74 | 28408.25 | 28285.73 | 66.50 | 57.287 | 46.351 | 1.236 | -1 -1 -1 -1 -1 -1 -1 -1
219393 | 2026-11-12 22:52:07 | 28399.25 | 28418.00 | 28372.75 | 28372.75 | -15 | 28506.48 | 28435.47 | 28407.90 | 28286.08 | 45.25 | 56.427 | 46.350 | 1.217 | -1 -1 -1 -1 -1 -1 -1 -1
219394 | 2026-11-12 23:05:42 | 28373.00 | 28374.25 | 28315.25 | 28365.25 | -157 | 28497.88 | 28434.08 | 28407.47 | 28286.40 | 59.00 | 56.611 | 46.365 | 1.221 | -1 -1 -1 -1 -1 -1 -1 -1
```

## EX-RDO2 CODE-LEVEL DEFINITIONS (format of KO_PACK_1..8 / directive autopilot/DIRECTIVE_20261201_0318Z.md; code/ex_rdo2/ko_pack4.py regenerates the appendix; every own recompute is asserted equal to the module output)
### EX-RDO2 appendix generated by code/ex_rdo2/ko_pack4.py (same pattern as code/hf/ko_pack2.py, corrected-scale rows via redo_patch) (pack 203, row vol_2600, 219651 bars, row first bar 2023-04-02 18:03:14 ET, last bar 2026-11-13 16:59:59 ET; base LAD_levels_vwap_break_1274_both_WITH; filter set bare; mask 0)
- last PASS signal bar of this run = 219394 (2026-11-12 23:05:42 ET); base signals in eligible Asia bars 3090, pass 3090 (same counts as the pack above if equal to the Counts line)
#### Item A: trig_levels_vwap, variant break (plain), {n 2, k 0.5} as coded
- th_grid/trig_levels_vwap.py is a 4-line shim to th_grid/triggers_d/lv_vwap.py (module docstring: "W-GRIDD family D level trigger: vwap. Session (18:00), RTH (09:30), London (02:00), prior-day, weekly, monthly and prior-day-extreme-anchored VWAPs, centre lines."); the logic is in lv_base.make + fd_common.level_events. Code (verbatim):
```
# th_grid/trig_levels_vwap.py shim, triggers_d/lv_vwap.py, lv_base.make (+ constants U0 and the variant doc) (verbatim)
# shim (W-GRIDD): real module code/th_grid/triggers_d/lv_vwap.py
import sys, os
_d=os.path.join(os.path.dirname(os.path.abspath(__file__)),'triggers_d'); sys.path.insert(0,_d)
from lv_vwap import FAMILY, NAME, OWNER, DATA_NEED, DEFAULTS, GRID, GRID_AXES, signal_fn, state_fn
# ---- triggers_d/lv_vwap.py
"""W-GRIDD family D level trigger: vwap. Session (18:00), RTH (09:30), London (02:00), prior-day, weekly, monthly and prior-day-extreme-anchored VWAPs, centre lines."""
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import lv_base as LB
FAMILY='levels'; NAME='vwap'; OWNER='W-GRIDD'; DATA_NEED='none (VWAPs from 1-min typical price x volume of the live chart)'
DEFAULTS=dict(variant='reject',tol=0.5,conf='close')
GRID=LB.make_grid(); GRID_AXES=LB.GRID_AXES
LINES=['VWAP0__V','RVWAP0__V','LVWAP0__V','YVWAP__V','AVPDH__V','AVPDL__V','WVWAP__V','MVWAP__V']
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
# triggers_d/fd_levels.py: YVWAP (line 34) and the VWAP lines (54-98), verbatim
vv=S(np.where(rth,typ*v,0.0)).groupby(dayid).sum().values; vs=S(np.where(rth,v,0.0)).groupby(dayid).sum().values; put('YVWAP','V',prev_day(vv/np.maximum(vs,1e-9)))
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
wkk=dd.wk.values; st_wk=np.r_[True,wkk[1:]!=wkk[:-1]]; ww,wsg,wc=vwap_anchored(st_wk); put('WVWAP','V',np.where(wc>20000,ww,np.nan))
mok=dd.mo.values; st_mo=np.r_[True,mok[1:]!=mok[:-1]]; mw,msg,mc_=vwap_anchored(st_mo); put('MVWAP','V',np.where(mc_>20000,mw,np.nan))
# anchored at the prior RTH day's high / low bar: anchor minute known the next label day; VWAP from the anchor to now, used for the whole next label day
def anchor_pd(extreme):
    # per-day index of the extreme minute within RTH
    ix=np.full(ndays,-1)
    arr=np.where(rth,(h if extreme=='H' else -l),-np.inf)
    df=pd.DataFrame(dict(d=dayid,a=arr,i=np.arange(n)))
    idx=df.loc[df.groupby('d').a.idxmax(),['d','i']]; 
    ok_=np.isfinite(arr[idx.i.values]); ix[idx.d.values[ok_]]=idx.i.values[ok_]
    return ix
for ex,nm in (('H','AVPDH'),('L','AVPDL')):
    ix=anchor_pd(ex); out=np.full(n,np.nan)
    cpv=np.cumsum(typ*v); cv_=np.cumsum(v)
    for d in range(1,ndays):
        a=ix[d-1]
        if a<0: continue
        m=np.flatnonzero(dayid==d)   # minutes of the next label day; value at i uses minutes a..i-1
        if not len(m): continue
        num=cpv[m-1]-(cpv[a-1] if a>0 else 0); den=cv_[m-1]-(cv_[a-1] if a>0 else 0)
        out[m]=np.where(den>0,num/np.maximum(den,1e-9),np.nan)
    put(nm,'V',out)
# convert to RAW at minute i and write
idx={}
for fam,dct in LINES.items():
    for nm,a in dct.items():
        raw=(a-off).astype(np.float32); fn='%s__%s'%(fam,nm); _asave(OUT+'%s.npy'%fn,raw); idx[fn]=float(np.isfinite(raw).mean())
json.dump(idx,open(OUT+'lines_index.json','w'),indent=0); print(len(idx),'lines')
```
- Lines (8 names in LINES; those present in the 1-minute line store: VWAP0__V, RVWAP0__V, LVWAP0__V, YVWAP__V, AVPDH__V, AVPDL__V, WVWAP__V, MVWAP__V): VWAP0__V = VWAP anchored at the trading-day start (18:00 ET), typical price (h+l+c)/3 x MINUTE volume from the 1-minute NQ store (nq1m), value at minute i uses minutes < i, valid from 30 minutes after the anchor with cumulative volume > 2000; RVWAP0__V = anchored 09:30 ET (RTH) and LVWAP0__V = anchored 02:00 ET (London) are NaN in Asia; YVWAP__V = prior trading day's RTH VWAP (constant over the day); AVPDH / AVPDL = VWAP anchored at the prior day's high / low; WVWAP / MVWAP = weekly / monthly anchored VWAPs (valid when cumulative count > 20000). Every line is a minute array in RAW price (back-adjusted computation converted back with the roll offset). IMPORTANT: these are computed from the 1-MINUTE store, NOT from the vol_2600 bars; the bar row only supplies the closes compared with them.
- T0 (line read time), fd_common.decision_s: the row has no t_open, so T0_j = t_close[j-1] (previous bar's known_ts; -1 for bar 0, no line). Line value for bar j = line store at the last minute start <= T0_j (stale limit 120 s else NaN).
- Event ('break', n = 2, k = 0.5, PLAIN variant so u = U0 = 5.0 points, k*u = 2.5 points; no native unit): up_j = (c_j > L_j + 2.5) and the previous close also > L_j + 2.5 (the previous close is compared with the SAME bar-j level), and fresh: c_(j-2) <= L_j + 2.5 with c_(j-2) finite; event = edge of that condition (first True of a run; bar 0 never). SHORT mirrored (c < L - 2.5 twice, c_(j-2) >= L - 2.5). Each of the lines is evaluated independently; the first line in LINES order with an event is `fired`; a bar with a long event on one line and a short event on another is dropped (both = LG & SH). Re-arm: the condition must go False for that line before it can fire again; lines arm independently.
#### Item B: vol_2600 volume-bar builder as coded (th_bars/kernels.py k_cum + build_month.py), on the corrected scale
```
# th_bars/kernels.py _emit, k_cum; build_month.py scales() and the vol lines of build() (verbatim)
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
    nn=len(ts); cap=nn//4+2000
    S={c:sc['s_'+c][ix] for c in ('vol','n','dol','rng')}
        for p in GRID['vol']: save(f'vol_{p}',k_cum(ts,px,sz,side,iid,key,sz.astype(float),p*S['vol'],0,cap))
```
- vol_2600 = bars of at least 2600 x s_vol CONTRACTS (s_vol per trade date); closing print belongs to the closing bar; known at that print; restart at every session or contract change, the unfinished bar there is part = 1 (never a signal bar). The row used here is the corrected-scale vol_2600 (the 2025-11..2026-04 scale-gap months and the 2026-11 days rebuilt by EX_SCALEFIX; other months are the stored files).
```
td | 20-row trailing median of daily volume (corrected table) | s_vol = median / R0 | threshold = 2600 * s_vol contracts | observed row | observed
20261111 | 735327.0 | 1.204068 | 3130.578 | bars 207; part=1 bars 6 | volume per full bar min/median/max 3131/3131/3174
20261112 | 712468.5 | 1.166639 | 3033.260 | bars 236; part=1 bars 6 | volume per full bar min/median/max 3034/3034/3052
20261113 | 696728.0 | 1.140864 | 2966.247 | bars 274; part=1 bars 6 | volume per full bar min/median/max 2967/2967/2977
```
- reference constant R0 = 610702.0 = median of the first 60 rows of the table (td 20230403..20230623, unchanged by the fix); s(td) = median(x over the PRIOR 20 table rows that are > 0; needs >= 5 of them else R0) / R0 (th_bars/build_month.py scales(), shown above; here fed from the corrected table, so the 2025-11..2026-04 gap days and the 2026-11-02..05 store hole are filled). The row was rebuilt on the corrected scale for the dates whose scale changed; all other months are the stored files.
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:03:14 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
#### Extended 60-bar vector (item 10): the same 60 bars ending at the last PASS signal bar (no filter: every eligible signal passes)
```
bar | close ts ET | sess_id | part | o | h | l | c | c(-1) | c(-2) | v | T0 ET (prev close) | u | k*u | VWAP0_V | RVWAP0_V | LVWAP0_V | YVWAP_V | AVPDH_V | AVPDL_V | WVWAP_V | MVWAP_V | fired line | LONG | SHORT | base_signal
219335 | 2026-11-12 14:01:48 | 202611124 | 0 | 28439.25 | 28440.25 | 28392.25 | 28407.00 | 28438.75 | 28429.50 | 3034 | 13:58:42 | 5.00 | 2.50 | 28331.55 | 28399.38 | 28347.88 | 28473.04 | 28372.27 | 28399.47 | 28022.45 | 27692.17 | . | 0 | 0 | 0
219336 | 2026-11-12 14:03:46 | 202611124 | 0 | 28407.25 | 28415.75 | 28373.75 | 28376.75 | 28407.00 | 28438.75 | 3034 | 14:01:48 | 5.00 | 2.50 | 28331.99 | 28399.56 | 28348.30 | 28473.04 | 28372.46 | 28399.54 | 28022.88 | 27692.67 | . | 0 | 0 | 0
219337 | 2026-11-12 14:06:02 | 202611124 | 0 | 28377.00 | 28428.25 | 28373.75 | 28413.25 | 28376.75 | 28407.00 | 3034 | 14:03:46 | 5.00 | 2.50 | 28332.30 | 28399.56 | 28348.58 | 28473.04 | 28372.56 | 28399.54 | 28023.25 | 27693.13 | . | 0 | 0 | 0
219338 | 2026-11-12 14:10:22 | 202611124 | 0 | 28414.00 | 28450.00 | 28408.50 | 28448.25 | 28413.25 | 28376.75 | 3034 | 14:06:02 | 5.00 | 2.50 | 28332.73 | 28399.49 | 28348.95 | 28473.04 | 28372.68 | 28399.52 | 28023.82 | 27693.84 | RVWAP0__V | 1 | 0 | 1
219339 | 2026-11-12 14:15:40 | 202611124 | 0 | 28448.00 | 28457.00 | 28430.50 | 28433.75 | 28448.25 | 28413.25 | 3035 | 14:10:22 | 5.00 | 2.50 | 28333.14 | 28399.66 | 28349.34 | 28473.04 | 28372.87 | 28399.59 | 28024.22 | 27694.32 | . | 0 | 0 | 0
219340 | 2026-11-12 14:20:24 | 202611124 | 0 | 28434.50 | 28466.50 | 28427.25 | 28454.00 | 28433.75 | 28448.25 | 3034 | 14:15:40 | 5.00 | 2.50 | 28333.71 | 28400.00 | 28349.91 | 28473.04 | 28373.16 | 28399.72 | 28024.70 | 27694.88 | . | 0 | 0 | 0
219341 | 2026-11-12 14:25:19 | 202611124 | 0 | 28454.00 | 28454.75 | 28411.50 | 28419.00 | 28454.00 | 28433.75 | 3034 | 14:20:24 | 5.00 | 2.50 | 28334.12 | 28400.21 | 28350.31 | 28473.04 | 28373.36 | 28399.81 | 28025.06 | 27695.30 | . | 0 | 0 | 0
219342 | 2026-11-12 14:31:08 | 202611124 | 0 | 28418.25 | 28425.00 | 28387.75 | 28390.50 | 28419.00 | 28454.00 | 3035 | 14:25:19 | 5.00 | 2.50 | 28334.78 | 28400.55 | 28350.95 | 28473.04 | 28373.69 | 28399.95 | 28025.66 | 27696.01 | . | 0 | 0 | 0
219343 | 2026-11-12 14:34:45 | 202611124 | 0 | 28390.25 | 28401.00 | 28370.00 | 28398.75 | 28390.50 | 28419.00 | 3035 | 14:31:08 | 5.00 | 2.50 | 28335.16 | 28400.64 | 28351.30 | 28473.04 | 28373.84 | 28399.99 | 28026.09 | 27696.53 | . | 0 | 0 | 0
219344 | 2026-11-12 14:39:03 | 202611124 | 0 | 28398.50 | 28404.50 | 28360.00 | 28360.25 | 28398.75 | 28390.50 | 3034 | 14:34:45 | 5.00 | 2.50 | 28335.36 | 28400.53 | 28351.45 | 28473.04 | 28373.87 | 28399.95 | 28026.41 | 27696.94 | . | 0 | 0 | 0
219345 | 2026-11-12 14:43:08 | 202611124 | 0 | 28360.00 | 28382.50 | 28346.25 | 28382.50 | 28360.25 | 28398.75 | 3034 | 14:39:03 | 5.00 | 2.50 | 28335.65 | 28400.39 | 28351.68 | 28473.04 | 28373.92 | 28399.89 | 28026.90 | 27697.56 | RVWAP0__V | 0 | 1 | -1
219346 | 2026-11-12 14:49:24 | 202611124 | 0 | 28381.75 | 28389.00 | 28367.00 | 28376.25 | 28382.50 | 28360.25 | 3034 | 14:43:08 | 5.00 | 2.50 | 28335.78 | 28400.11 | 28351.74 | 28473.04 | 28373.87 | 28399.78 | 28027.27 | 27698.04 | . | 0 | 0 | 0
219347 | 2026-11-12 14:54:07 | 202611124 | 0 | 28376.50 | 28400.00 | 28365.75 | 28382.25 | 28376.25 | 28382.50 | 3036 | 14:49:24 | 5.00 | 2.50 | 28335.98 | 28399.97 | 28351.89 | 28473.04 | 28373.89 | 28399.72 | 28027.66 | 27698.53 | . | 0 | 0 | 0
219348 | 2026-11-12 14:59:23 | 202611124 | 0 | 28382.50 | 28401.25 | 28366.00 | 28377.00 | 28382.25 | 28376.25 | 3034 | 14:54:07 | 5.00 | 2.50 | 28336.22 | 28399.86 | 28352.07 | 28473.04 | 28373.94 | 28399.67 | 28028.06 | 27699.04 | AVPDH__V | 1 | 0 | 1
219349 | 2026-11-12 15:03:18 | 202611124 | 0 | 28378.00 | 28384.25 | 28340.25 | 28348.50 | 28377.00 | 28382.25 | 3034 | 14:59:23 | 5.00 | 2.50 | 28336.45 | 28399.74 | 28352.24 | 28473.04 | 28373.97 | 28399.62 | 28028.45 | 27699.54 | . | 0 | 0 | 0
219350 | 2026-11-12 15:08:07 | 202611124 | 0 | 28348.50 | 28381.25 | 28346.50 | 28354.75 | 28348.50 | 28377.00 | 3035 | 15:03:18 | 5.00 | 2.50 | 28336.54 | 28399.44 | 28352.27 | 28473.04 | 28373.90 | 28399.49 | 28028.82 | 27700.02 | AVPDH__V | 0 | 1 | -1
219351 | 2026-11-12 15:11:43 | 202611124 | 0 | 28355.00 | 28378.75 | 28343.50 | 28356.25 | 28354.75 | 28348.50 | 3034 | 15:08:07 | 5.00 | 2.50 | 28336.66 | 28399.16 | 28352.31 | 28473.04 | 28373.84 | 28399.37 | 28029.20 | 27700.52 | . | 0 | 0 | 0
219352 | 2026-11-12 15:15:33 | 202611124 | 0 | 28356.00 | 28359.00 | 28327.50 | 28331.75 | 28356.25 | 28354.75 | 3034 | 15:11:43 | 5.00 | 2.50 | 28336.76 | 28398.93 | 28352.35 | 28473.04 | 28373.80 | 28399.28 | 28029.51 | 27700.93 | . | 0 | 0 | 0
219353 | 2026-11-12 15:19:05 | 202611124 | 0 | 28331.50 | 28343.50 | 28311.50 | 28342.50 | 28331.75 | 28356.25 | 3034 | 15:15:33 | 5.00 | 2.50 | 28336.80 | 28398.61 | 28352.32 | 28473.04 | 28373.71 | 28399.14 | 28029.84 | 27701.36 | LVWAP0__V | 0 | 1 | -1
219354 | 2026-11-12 15:21:52 | 202611124 | 0 | 28342.50 | 28389.25 | 28342.50 | 28388.75 | 28342.50 | 28331.75 | 3035 | 15:19:05 | 5.00 | 2.50 | 28336.77 | 28398.05 | 28352.18 | 28473.04 | 28373.50 | 28398.89 | 28030.24 | 27701.92 | VWAP0__V | 1 | 0 | 1
219355 | 2026-11-12 15:26:35 | 202611124 | 0 | 28387.75 | 28392.00 | 28364.25 | 28375.75 | 28388.75 | 28342.50 | 3035 | 15:21:52 | 5.00 | 2.50 | 28336.84 | 28397.89 | 28352.21 | 28473.04 | 28373.47 | 28398.82 | 28030.48 | 27702.24 | LVWAP0__V | 1 | 0 | 1
219356 | 2026-11-12 15:30:15 | 202611124 | 0 | 28375.50 | 28376.75 | 28344.00 | 28344.25 | 28375.75 | 28388.75 | 3034 | 15:26:35 | 5.00 | 2.50 | 28337.09 | 28397.72 | 28352.39 | 28473.04 | 28373.50 | 28398.74 | 28030.97 | 27702.87 | . | 0 | 0 | 0
219357 | 2026-11-12 15:32:18 | 202611124 | 0 | 28344.25 | 28346.50 | 28302.00 | 28306.75 | 28344.25 | 28375.75 | 3034 | 15:30:15 | 5.00 | 2.50 | 28337.19 | 28397.47 | 28352.43 | 28473.04 | 28373.44 | 28398.63 | 28031.33 | 27703.33 | LVWAP0__V | 0 | 1 | -1
219358 | 2026-11-12 15:35:32 | 202611124 | 0 | 28307.00 | 28332.25 | 28302.25 | 28327.50 | 28306.75 | 28344.25 | 3034 | 15:32:18 | 5.00 | 2.50 | 28337.15 | 28397.09 | 28352.31 | 28473.04 | 28373.30 | 28398.46 | 28031.60 | 27703.71 | VWAP0__V | 0 | 1 | -1
219359 | 2026-11-12 15:39:59 | 202611124 | 0 | 28327.75 | 28357.25 | 28320.25 | 28356.25 | 28327.50 | 28306.75 | 3034 | 15:35:32 | 5.00 | 2.50 | 28337.03 | 28396.46 | 28352.08 | 28473.04 | 28373.04 | 28398.18 | 28031.96 | 27704.23 | . | 0 | 0 | 0
219360 | 2026-11-12 15:44:37 | 202611124 | 0 | 28356.00 | 28367.00 | 28334.75 | 28342.00 | 28356.25 | 28327.50 | 3034 | 15:39:59 | 5.00 | 2.50 | 28337.00 | 28396.10 | 28351.98 | 28473.04 | 28372.90 | 28398.01 | 28032.24 | 27704.62 | VWAP0__V | 1 | 0 | 1
219361 | 2026-11-12 15:48:45 | 202611124 | 0 | 28342.25 | 28371.25 | 28339.25 | 28364.00 | 28342.00 | 28356.25 | 3034 | 15:44:37 | 5.00 | 2.50 | 28337.07 | 28395.76 | 28351.97 | 28473.04 | 28372.81 | 28397.86 | 28032.64 | 27705.15 | . | 0 | 0 | 0
219362 | 2026-11-12 15:51:06 | 202611124 | 0 | 28364.00 | 28377.75 | 28345.00 | 28348.25 | 28364.00 | 28342.00 | 3034 | 15:48:45 | 5.00 | 2.50 | 28337.15 | 28395.51 | 28351.99 | 28473.04 | 28372.74 | 28397.74 | 28032.99 | 27705.62 | . | 0 | 0 | 0
219363 | 2026-11-12 15:54:27 | 202611124 | 0 | 28348.75 | 28373.00 | 28346.75 | 28357.00 | 28348.25 | 28364.00 | 3034 | 15:51:06 | 5.00 | 2.50 | 28337.28 | 28395.28 | 28352.05 | 28473.04 | 28372.70 | 28397.62 | 28033.39 | 27706.13 | . | 0 | 0 | 0
219364 | 2026-11-12 15:55:52 | 202611124 | 0 | 28357.00 | 28374.25 | 28336.50 | 28348.25 | 28357.00 | 28348.25 | 3034 | 15:54:27 | 5.00 | 2.50 | 28337.36 | 28395.10 | 28352.08 | 28473.04 | 28372.66 | 28397.54 | 28033.67 | 27706.51 | . | 0 | 0 | 0
219365 | 2026-11-12 15:58:00 | 202611124 | 0 | 28348.25 | 28383.50 | 28346.00 | 28378.75 | 28348.25 | 28357.00 | 3034 | 15:55:52 | 5.00 | 2.50 | 28337.44 | 28394.98 | 28352.12 | 28473.04 | 28372.64 | 28397.48 | 28033.89 | 27706.80 | . | 0 | 0 | 0
219366 | 2026-11-12 15:59:20 | 202611124 | 0 | 28379.25 | 28393.50 | 28373.25 | 28393.00 | 28378.75 | 28348.25 | 3034 | 15:58:00 | 5.00 | 2.50 | 28337.61 | 28394.66 | 28352.20 | 28473.04 | 28372.58 | 28397.32 | 28034.47 | 27707.56 | LVWAP0__V | 1 | 0 | 1
219367 | 2026-11-12 15:59:45 | 202611124 | 0 | 28393.00 | 28396.00 | 28375.50 | 28383.50 | 28393.00 | 28378.75 | 3034 | 15:59:20 | 5.00 | 2.50 | 28337.71 | 28394.61 | 28352.28 | 28473.04 | 28372.60 | 28397.30 | 28034.66 | 27707.81 | . | 0 | 0 | 0
219368 | 2026-11-12 15:59:57 | 202611124 | 0 | 28383.25 | 28390.50 | 28380.25 | 28384.25 | 28383.50 | 28393.00 | 3034 | 15:59:45 | 5.00 | 2.50 | 28337.71 | 28394.61 | 28352.28 | 28473.04 | 28372.60 | 28397.30 | 28034.66 | 27707.81 | RVWAP0__V | 0 | 1 | -1
219369 | 2026-11-12 15:59:59 | 202611124 | 1 | 28384.25 | 28391.50 | 28379.25 | 28387.75 | 28384.25 | 28383.50 | 1813 | 15:59:57 | 5.00 | 2.50 | 28337.71 | 28394.61 | 28352.28 | 28473.04 | 28372.60 | 28397.30 | 28034.66 | 27707.81 | . | 0 | 0 | 0
219370 | 2026-11-12 16:01:06 | 202611125 | 0 | 28387.50 | 28406.25 | 28375.25 | 28381.50 | 28387.75 | 28384.25 | 3034 | 15:59:59 | 5.00 | 2.50 | 28337.71 | 28394.61 | 28352.28 | 28473.04 | 28372.60 | 28397.30 | 28034.66 | 27707.81 | . | 0 | 0 | 0
219371 | 2026-11-12 16:04:26 | 202611125 | 0 | 28381.00 | 28420.25 | 28378.50 | 28393.50 | 28381.50 | 28387.75 | 3034 | 16:01:06 | 5.00 | 2.50 | 28338.58 | . | . | 28473.04 | 28372.81 | 28397.19 | 28036.19 | 27709.77 | . | 0 | 0 | 0
219372 | 2026-11-12 16:07:02 | 202611125 | 0 | 28393.75 | 28456.00 | 28375.75 | 28439.00 | 28393.50 | 28381.50 | 3034 | 16:04:26 | 5.00 | 2.50 | 28338.85 | . | . | 28473.04 | 28372.90 | 28397.19 | 28036.60 | 27710.29 | . | 0 | 0 | 0
219373 | 2026-11-12 16:16:13 | 202611125 | 0 | 28440.00 | 28447.50 | 28417.50 | 28417.50 | 28439.00 | 28393.50 | 3036 | 16:07:02 | 5.00 | 2.50 | 28339.21 | . | . | 28473.04 | 28373.07 | 28397.24 | 28037.05 | 27710.83 | AVPDL__V | 1 | 0 | 1
219374 | 2026-11-12 16:34:26 | 202611125 | 0 | 28417.25 | 28447.50 | 28384.00 | 28438.50 | 28417.50 | 28439.00 | 3037 | 16:16:13 | 5.00 | 2.50 | 28339.60 | . | . | 28473.04 | 28373.27 | 28397.34 | 28037.47 | 27711.35 | . | 0 | 0 | 0
219375 | 2026-11-12 16:57:55 | 202611125 | 0 | 28438.50 | 28450.50 | 28395.75 | 28410.75 | 28438.50 | 28417.50 | 3034 | 16:34:26 | 5.00 | 2.50 | 28339.90 | . | . | 28473.04 | 28373.41 | 28397.38 | 28037.83 | 27711.79 | . | 0 | 0 | 0
219376 | 2026-11-12 16:59:59 | 202611125 | 1 | 28410.50 | 28410.50 | 28399.75 | 28401.50 | 28410.75 | 28438.50 | 277 | 16:57:55 | 5.00 | 2.50 | 28340.27 | . | . | 28473.04 | 28373.58 | 28397.45 | 28038.29 | 27712.36 | . | 0 | 0 | 0
219377 | 2026-11-12 18:19:13 | 202611130 | 0 | 28399.25 | 28488.00 | 28393.50 | 28466.25 | 28401.50 | 28410.75 | 2967 | 16:59:59 | 5.00 | 2.50 | 28340.29 | . | . | 28473.04 | 28373.59 | 28397.45 | 28038.31 | 27712.39 | . | 0 | 0 | 0
219378 | 2026-11-12 18:36:35 | 202611130 | 0 | 28465.50 | 28532.00 | 28462.50 | 28527.00 | 28466.25 | 28401.50 | 2967 | 18:19:13 | 5.00 | 2.50 | . | . | . | 28394.44 | 28448.78 | 28398.54 | 28038.77 | 27712.93 | AVPDH__V | 1 | 0 | 1
219379 | 2026-11-12 18:43:12 | 202611130 | 0 | 28527.00 | 28603.75 | 28525.25 | 28601.25 | 28527.00 | 28466.25 | 2967 | 18:36:35 | 5.00 | 2.50 | 28474.54 | . | . | 28394.44 | 28449.23 | 28399.06 | 28039.23 | 27713.45 | VWAP0__V | 1 | 0 | 1
219380 | 2026-11-12 18:52:10 | 202611130 | 0 | 28601.25 | 28607.75 | 28513.25 | 28519.50 | 28601.25 | 28527.00 | 2967 | 18:43:12 | 5.00 | 2.50 | 28501.65 | . | . | 28394.44 | 28450.34 | 28399.92 | 28039.76 | 27714.02 | . | 0 | 0 | 0
219381 | 2026-11-12 19:05:43 | 202611130 | 0 | 28519.75 | 28586.75 | 28512.50 | 28584.00 | 28519.50 | 28601.25 | 2968 | 18:52:10 | 5.00 | 2.50 | 28515.48 | . | . | 28394.44 | 28451.52 | 28400.86 | 28040.34 | 27714.66 | . | 0 | 0 | 0
219382 | 2026-11-12 19:20:34 | 202611130 | 0 | 28584.25 | 28593.00 | 28537.75 | 28539.25 | 28584.00 | 28519.50 | 2967 | 19:05:43 | 5.00 | 2.50 | 28522.54 | . | . | 28394.44 | 28452.53 | 28401.67 | 28040.85 | 27715.21 | VWAP0__V | 1 | 0 | 1
219383 | 2026-11-12 19:36:14 | 202611130 | 0 | 28539.50 | 28549.00 | 28477.75 | 28491.50 | 28539.25 | 28584.00 | 2967 | 19:20:34 | 5.00 | 2.50 | 28530.94 | . | . | 28394.44 | 28453.78 | 28402.63 | 28041.41 | 27715.81 | . | 0 | 0 | 0
219384 | 2026-11-12 19:57:14 | 202611130 | 0 | 28491.50 | 28502.25 | 28453.00 | 28494.00 | 28491.50 | 28539.25 | 2967 | 19:36:14 | 5.00 | 2.50 | 28529.45 | . | . | 28394.44 | 28454.47 | 28403.29 | 28041.91 | 27716.38 | VWAP0__V | 0 | 1 | -1
219385 | 2026-11-12 20:12:05 | 202611130 | 0 | 28494.00 | 28507.00 | 28446.25 | 28484.75 | 28494.00 | 28491.50 | 2967 | 19:57:14 | 5.00 | 2.50 | 28522.98 | . | . | 28394.44 | 28454.74 | 28403.73 | 28042.39 | 27716.94 | . | 0 | 0 | 0
219386 | 2026-11-12 20:25:22 | 202611130 | 0 | 28485.75 | 28572.00 | 28469.75 | 28549.00 | 28484.75 | 28494.00 | 2967 | 20:12:05 | 5.00 | 2.50 | 28518.09 | . | . | 28394.44 | 28454.98 | 28404.14 | 28042.85 | 27717.46 | . | 0 | 0 | 0
219387 | 2026-11-12 20:46:02 | 202611130 | 0 | 28549.00 | 28570.00 | 28529.25 | 28555.25 | 28549.00 | 28484.75 | 2967 | 20:25:22 | 5.00 | 2.50 | 28519.32 | . | . | 28394.44 | 28455.73 | 28404.83 | 28043.35 | 27718.02 | VWAP0__V | 1 | 0 | 1
219388 | 2026-11-12 21:09:56 | 202611130 | 0 | 28555.50 | 28582.25 | 28545.00 | 28566.75 | 28555.25 | 28549.00 | 2968 | 20:46:02 | 5.00 | 2.50 | 28522.12 | . | . | 28394.44 | 28456.67 | 28405.63 | 28043.89 | 27718.61 | . | 0 | 0 | 0
219389 | 2026-11-12 21:27:15 | 202611130 | 0 | 28566.25 | 28567.50 | 28484.25 | 28496.00 | 28566.75 | 28555.25 | 2967 | 21:09:56 | 5.00 | 2.50 | 28525.59 | . | . | 28394.44 | 28457.70 | 28406.46 | 28044.41 | 27719.18 | . | 0 | 0 | 0
219390 | 2026-11-12 21:51:14 | 202611130 | 0 | 28496.00 | 28548.00 | 28486.75 | 28487.25 | 28496.00 | 28566.75 | 2967 | 21:27:15 | 5.00 | 2.50 | 28525.72 | . | . | 28394.44 | 28458.39 | 28407.14 | 28044.94 | 27719.76 | VWAP0__V | 0 | 1 | -1
219391 | 2026-11-12 22:13:40 | 202611130 | 0 | 28487.00 | 28510.75 | 28448.75 | 28448.75 | 28487.25 | 28496.00 | 2967 | 21:51:14 | 5.00 | 2.50 | 28525.29 | . | . | 28394.44 | 28458.98 | 28407.73 | 28045.42 | 27720.31 | . | 0 | 0 | 0
219392 | 2026-11-12 22:33:05 | 202611130 | 0 | 28448.75 | 28459.50 | 28393.00 | 28398.75 | 28448.75 | 28487.25 | 2969 | 22:13:40 | 5.00 | 2.50 | 28522.29 | . | . | 28394.44 | 28459.17 | 28408.11 | 28045.87 | 27720.83 | AVPDH__V | 0 | 1 | -1
219393 | 2026-11-12 22:52:07 | 202611130 | 0 | 28399.25 | 28418.00 | 28372.75 | 28372.75 | 28398.75 | 28448.75 | 2967 | 22:33:05 | 5.00 | 2.50 | 28516.29 | . | . | 28394.44 | 28458.88 | 28408.22 | 28046.28 | 27721.33 | AVPDL__V | 0 | 1 | -1
219394 | 2026-11-12 23:05:42 | 202611130 | 0 | 28373.00 | 28374.25 | 28315.25 | 28365.25 | 28372.75 | 28398.75 | 2967 | 22:52:07 | 5.00 | 2.50 | 28509.37 | . | . | 28394.44 | 28458.32 | 28408.18 | 28046.65 | 27721.81 | YVWAP__V | 0 | 1 | -1
```
(`LONG`/`SHORT` = event on any line before the both-sides drop; base_signal = after it. Line values at the bar's T0; '.' = NaN.)


## SPEC 1732Z (RDO18; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Bar row of this page: built on the stored W-BAR rule (MBO T records, the closing record stays in the bar) with the CORRECTED scale (stats_day rebuilt by EX_SCALEFIX; larger-UTC-piece rule; scale per trading date from the 20 prior table rows). NOT the D8 run-merged print rule: boundaries of volume/session-volume bars can differ by up to one print from a run-merged builder; a boundary-sensitivity test of this cell follows in a separate LEAD NOTE. Reproduced locally: the 60 bars of this page's vector match bar for bar (time, O, H, L, C) with a rebuild from the trade store + MBO-filled hole days.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261110, 20261113] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `vol_2600`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t40_s15_T0_cd5`: target 40 pt, stop 15 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261110: 7 eligible Asia signals listed (the date has 48 base signals in all sessions; the other 41 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-11-09 19:19:48 | 17568 | E | +1 | +1 |  | PASS | TAKEN
2026-11-09 19:44:31 | 17569 | E | -1 | -1 |  | PASS | -
2026-11-09 20:00:07 | 17570 | E | -1 | -1 |  | PASS | -
2026-11-09 22:14:43 | 17577 | E | -1 | -1 |  | PASS | TAKEN
2026-11-10 00:10:30 | 17582 | E | +1 | +1 |  | PASS | -
2026-11-10 01:09:09 | 17584 | E | +1 | +1 |  | PASS | TAKEN
2026-11-10 01:35:19 | 17585 | E | -1 | -1 |  | PASS | -
```
##### trading date 20261113: 9 eligible Asia signals listed (the date has 41 base signals in all sessions; the other 32 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-11-12 18:36:35 | 18229 | E | +1 | +1 |  | PASS | TAKEN
2026-11-12 18:43:12 | 18230 | E | +1 | +1 |  | PASS | -
2026-11-12 19:20:34 | 18233 | E | +1 | +1 |  | PASS | -
2026-11-12 19:57:14 | 18235 | E | -1 | -1 |  | PASS | TAKEN
2026-11-12 20:46:02 | 18238 | E | +1 | +1 |  | PASS | -
2026-11-12 21:51:14 | 18241 | E | -1 | -1 |  | PASS | TAKEN
2026-11-12 22:33:05 | 18243 | E | -1 | -1 |  | PASS | -
2026-11-12 22:52:07 | 18244 | E | -1 | -1 |  | PASS | -
2026-11-12 23:05:42 | 18245 | E | -1 | -1 |  | PASS | -
```



## EX-PACKS 18:02Z 1810Z: SESSION-BOUNDARY RULE for any run-merged builder (applies to this page's bar row when built on the D8 run-merged print rule)
- The last merged run before the 17:00 ET break is only KNOWN when the next different print arrives (the 18:00 ET reopen), but it belongs to the session of its FIRST record (session 5, close). It must NOT become the first print of the Asia session: the first print of the Asia session (18:00 ET) is the first record at/after 18:00 ET, and that print anchors the brick grid / first bar of Asia. Otherwise the anchor moves by the price difference between the last pre-break run and the reopen print.
- Check of ours: (1) D8_PRINT_RULE.md rule 2 says a run never crosses a session boundary (02:00, 08:30, 09:30, 12:00, 16:00, 18:00 ET) and carries the timestamp of its first record, which is the rule above; (2) the stored D8 `_CANC` row wrenko_10 in 2026-10: the open of the first Asia brick equals the first Asia print in 21 of 22 sessions, identical to the T-record row (the 22nd, 2026-10-01 session, is the same in both rows, so it is a roll-day artefact and not the boundary rule); (3) my local run-merged rebuilds (EX-PACKS, KO_SCALE_AND_PRINT_COUNT.md section E) key a run by (session, contract, price, side) so a run can never join the next session's first print. What differs from the relay's live case: the D8 builder stamps the LAST run of a session with its own last record time (it has no later print in the session), while a live builder only learns it at the reopen; this changes the known time of the last bar of session 5 only, never an Asia bar.


## EX-PACKS 19:39Z 1938Z: EXACT-SPLIT BUILDER for vol_2600 (EX_RM.md finding A; volume-clock rows are exact-split from now on) - the rule in code form
This page's older vectors above are on the STORED rule (the crossing print stays whole in the closing bar). The relay codes the exact-split rule below; the SPEC table at the end of this section is on EXACT-SPLIT run-merged (xR) rows rebuilt locally. For vol_2600: threshold per print = 2600 x s_vol(td) contracts (same s_vol); N_eff = ceil(threshold).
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


## SPEC 1732Z (RDO18-exact-split; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). SECOND DATE FORMAT: dates 2026-11-06 and 2026-11-10 (both inside the relay's NT8 tick files), rows = EXACT-SPLIT run-merged (xR) built locally with the corrected tables.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `vol_2600`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t40_s15_T0_cd5`: target 40 pt, stop 15 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 12 eligible Asia signals listed (the date has 68 base signals in all sessions; the other 56 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-11-05 18:58:04 | 17028 | E | +1 | +1 |  | PASS | TAKEN
2026-11-05 19:07:25 | 17030 | E | +1 | +1 |  | PASS | -
2026-11-05 19:43:52 | 17036 | E | +1 | +1 |  | PASS | TAKEN
2026-11-05 19:50:28 | 17037 | E | -1 | -1 |  | PASS | -
2026-11-05 20:00:03 | 17038 | E | -1 | -1 |  | PASS | -
2026-11-05 20:19:39 | 17041 | E | -1 | -1 |  | PASS | -
2026-11-05 20:49:22 | 17044 | E | +1 | +1 |  | PASS | TAKEN
2026-11-05 21:16:47 | 17047 | E | +1 | +1 |  | PASS | -
2026-11-05 21:24:29 | 17048 | E | +1 | +1 |  | PASS | -
2026-11-05 22:52:06 | 17055 | E | -1 | -1 |  | PASS | TAKEN
2026-11-05 23:43:41 | 17058 | E | +1 | +1 |  | PASS | -
2026-11-06 01:19:48 | 17063 | E | -1 | -1 |  | PASS | TAKEN
```
##### trading date 20261110: 7 eligible Asia signals listed (the date has 47 base signals in all sessions; the other 40 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-11-09 19:19:48 | 17580 | E | +1 | +1 |  | PASS | TAKEN
2026-11-09 19:44:36 | 17581 | E | -1 | -1 |  | PASS | -
2026-11-09 20:00:07 | 17582 | E | -1 | -1 |  | PASS | -
2026-11-09 22:14:43 | 17589 | E | -1 | -1 |  | PASS | TAKEN
2026-11-10 00:10:30 | 17594 | E | +1 | +1 |  | PASS | -
2026-11-10 01:09:09 | 17596 | E | +1 | +1 |  | PASS | TAKEN
2026-11-10 01:35:19 | 17597 | E | -1 | -1 |  | PASS | -
```

