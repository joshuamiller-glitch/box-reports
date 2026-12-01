# KO_PACK_9: RDO15: 500-contract VOLUME bars (corrected scale), anchored-VWAP (trading-day anchor, 1.0 sd) band break both sides + VWAP side + EMA200 + Supertrend AND ADX/DI agree, wide 120 / 30, no time exit (EX-RDO2, 2026-12-01; research only, nothing on live/execution servers)

Status: CANDIDATE from the redo of the Asia knock-out population on corrected-scale bars (EX_REDO.md section 6 row, EX_RDO2.md exact read of set TL3_HF_RDO15): chosen on P0..P2 tape (2026-05-13..11-13 / 2025-11-13..2026-05-12 / 2025-05-13..11-12) from the Asia ladder population, passes net > 0 and >= 60% of P0 net per session in P1 and P2, long share 35-65% in P0-P2; exact engine all five periods positive: YES; both worst NQ quarters positive: YES (Aug-Oct 2023 749, Jan-Mar 2025 365). 42-month exact: net 95,976, max DD 10,114, return/DD 9.5. Weak spots: (1) exact captures only 31% of the tape dollars in P2 (exact +8,163 vs tape +26,133; 144 of 157 trades taken), so the engine path matters for this cell; (2) the worst-quarter margins are thin (Aug-Oct 2023 +749, Jan-Mar 2025 +365 on a 42-month total of +95,976); (3) P4 is +12,365 on the exact engine but only +3,269 on the tape, with tape shorts -4,765 (the P4 sign is not stable between estimators); (4) P0 is balanced (longs +17.4k, shorts +15.7k exact). Selected after seeing P0..P2 (in-sample for the pick; P3 / P4 and 2023 untouched). Not a build decision. Selection among the 7 exact-engine BOTH cells of RDO1..30: highest 42-month return/DD among cells that have no KO_PACK yet.

## Exact-engine record (set TL3_HF_RDO15_vol_500, 1 lot, book MF1, fee $4.84/trade; 42 months 2023-04..2026-10 without 2025-11; exact runs end 2026-10-30) beside the tape estimator (to 2026-11-13)
| period | exact net $ / max DD $ / R/DD | tape trades | tape net $ | tape max DD $ | tape R/DD | tape longs net $ | tape shorts net $ |
|---|---|---|---|---|---|---|---|
| P0 | 33,063 / 10,114 / 3.3 | 245 | 29,636 | 10,791 | 2.75 | 22,113 | 7,523 |
| P1 | 22,602 / 7,519 / 3.0 | 187 | 20,029 | 7,227 | 2.77 | 11,009 | 9,019 |
| P2 | 8,163 / 7,075 / 1.2 | 157 | 26,133 | 4,303 | 6.07 | 11,650 | 14,483 |
| P3 | 11,476 / 4,801 / 2.4 | 146 | 18,290 | 5,523 | 3.31 | 10,353 | 7,937 |
| P4 | 12,365 / 6,036 / 2.0 | 132 | 3,269 | 7,829 | 0.42 | 8,034 | -4,765 |

Exact P0 longs / shorts net $: 17,381 / 15,682; P1 12,623 / 9,979; P2 3,613 / 4,550; 42 months 62,384 / 33,592. Worst NQ quarters (net $ of the cell): Aug-Oct 2023 749, Jan-Mar 2025 365. Exact/tape ratio P0 (same months, EX_RDO2 T3) 1.46; exact trades / tape trades P0 209 / 232. Periods: P0 2026-05-13..11-13 (exact to 10-30), P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12 (tape periods cut on the entry timestamp, so a boundary trade can differ from the EX_REDO table by one trade).
Sleeve value (EX_RDO2 T4, 1 lot, daily grid): alone L3M 1,678, L6M 35,056, 42m 95,976; added to the live Asia row: 42m 1,166,229 (live 1,070,252), Asia max DD 56,964 (live 51,117); added to the v47 joint: 42m 4,674,850, joint max DD 99,960 (live 98,342), L3M joint DD 53,144 (live 53,509). It does not replace AS-NR7 / RSI / PNF (EX_RDO2 T4).

## Definitions
Cell: row `vol_500`, base `LAD_barnative_avwap_break_75770_both_WITH`, filter set `B_supertrend&B_adx_di+vwap+ema200`, bracket `e_t120_s30_T0_cd5` (family e: target / stop in points as in the name, T0 = no time exit, cd5 = 5-bar cooldown; cd1 for families c / d).

## Bar row
* vol_500: volume bars of 500 x s_vol CONTRACTS (s_vol = trailing 20-trade-date median daily volume / R0, per trade date, from the CORRECTED stats table); a bar closes on the print that makes its cumulative volume >= the threshold (the closing print belongs to the bar), known at that print; restart at every session / contract change with the unfinished bar flagged part = 1 (never a signal bar). Stored months where the scale did not change, rebuilt months where it did (EX_SCALEFIX). Code and the observed bar volumes on 3 recent dates in the EX-RDO2 section below.

## Triggers (grid registry modules, code/th_grid/<module>.py, signal_fn(bars, params) -> (side, bar_idx, sig_ts); edge events, evaluated on bar i with bars <= i)
* base_75770: trig_barnative_avwap | break | {"anchor": "day", "k": 1.0} | mode both: VWAP anchored at the first bar of every trading date (18:00 ET) from the bars themselves (typical price x bar volume), volume-weighted sd bands +-1.0 sd, signal = first bar whose close is beyond a band (WITH the move).
## Filters (code/hf/hf_stack.build_words; all read AT THE SIGNAL BAR i close, causal, on the row's continuous bar series; long needs the condition true, short needs its mirror)
* vwap: close > session VWAP (short <), bit 0.
* ema200: close_i > EMA(close, span=200, adjust=False) (short: <), bit 2.
* B_supertrend: trig_trend_supertrend.state_fn (plain, len 10, width 3.0): state_i == +1 for long, -1 for short, bit 13.
* B_adx_di: trig_trend_adx_di.state_fn (di_cross, len 14, width 20): state_i == +1 long, -1 short, bit 17. Both B states must agree with the side.
## Tape-blocked signal rule and bracket (code/hf/hf_core.py walk_multi + block_acc, identical to gcore2.walk1 on 2,400 test trades)
* entry: market order stamped known_ts + 1 s, filled at the first print at/after it + measured slip (autopilot/BAR_SLIPPAGE_TABLE.csv, 2 lots, session x bar family: price rows 'rng', activity rows 'vol'); one position at a time per cell; a signal is skipped while a trade is open or within the cooldown: cd1 = no new entry on the bar in which the exit happened (entry bar index must exceed the exit bar), cd5 = 5 bars after the exit's bar; cap none.
* bracket: stop = first print at or through the stop level, exit print minus/plus 1 tick; target = first print one tick THROUGH the target level, exit at the level; T0 = no time exit, every trade flat at the session end (Asia 02:00 ET) at the last print -/+ 1 tick (bell); T<m> = time exit m minutes after the fill, first print after it.
* fee $4.84 per lot round trip (0.242 pt); points x $20.
* NOTE: in the exact engine the same events are injected through th_majorf/mf_inject (uw_inject style, native stop/target bracket, engine fills): the engine blocks while a position is open and applies its gates (taken ~60% of tape signals in the RV template).


## VECTORS (generated from the corrected bar row + tape by code/ex_rdo2/ko_pack4v.py (= code/hf/ko_pack.py with the corrected-row loader) on the tape-estimator trade list of the EX_REDO run; the module state functions and filter bits are the ones the stacked run used)
### Trigger as coded
- module `th_grid/trig_barnative_avwap.py`, `signal_fn(b, par)`, par = {"anchor": "day", "k": 1.0} with variant = `break`, mode `both`, side convention of this cell: WITH (as the module emits); base tag `LAD_barnative_avwap_break_75770_both_WITH`
- module docstring:
```
trig_barnative_avwap.py - W-GRIDB. anchored VWAP (session / trading date / 09:30 NY anchor) with volume-weighted sd bands, computed from the bar series. Implementation: triggers_b/ (registry.py). Contract: README_TRIGGER_CONTRACT.md.
```
- row `vol_500`: 1127458 bars
### Filters (mask M = 139269 binary 0b100010000000000101; a signal passes iff (word & M) == M; word = WL for long, WS for short)
- bit 0: session VWAP side (close > / < vw, vw = trading-day volume-weighted hlc3)
- bit 2: close vs EMA200
- bit 13: second trigger state trig_trend_supertrend: module.state_fn(b, DEFAULTS) == +1 long / -1 short; DEFAULTS={"variant": "plain", "len": 10, "width": 3.0}
- bit 17: second trigger state trig_trend_adx_di: module.state_fn(b, DEFAULTS) == +1 long / -1 short; DEFAULTS={"variant": "di_cross", "len": 14, "width": 20}
- state is read at the SIGNAL BAR itself (index bar_idx = the bar whose closing print revealed the signal, known_ts); no look-ahead beyond that bar; part bars: only bars with part_ok & sess_ok & session code 0 (Asia) are eligible.
### Bracket / trade control (cell `e_t120_s30_T0_cd5`)
- family e: target 120 pt, stop 30 pt, time exit 0 min (0 = none, session end 02:00 ET flat), cooldown 5 completed bars after an exit, one position at a time, 1 lot; entry = first print >= known_ts + 1 s + measured slip (hf_core walk), stop fills at the first print at/through the level, target needs a print 1 tick THROUGH (HF_TGT_OFF=1); fee $4.84 per lot.
### Counts
- signals of the base trigger in Asia eligible bars: 6996; PASS the filter mask: 2710; trades in the tape list: 1094
### Last 30 PASSING signals, then the last 30 BLOCKED signals (state of each required condition; TAKEN = a trade exists in the tape list for that bar, else cooldown / open position / session rule)
```
2026-10-28 19:50:17 bar 1115317 side -1 o/h/l/c 29669.50/29671.25/29630.75/29632.50 dlt -190 vw 29680.05 ema100 29742.01 ema200 29807.11 ema500 29855.42 atr14 24.805 atr800 16.203 vr800 1.531 | b0=ok b2=ok b13=ok b17=ok | PASS TAKEN
2026-10-28 21:31:03 bar 1115362 side -1 o/h/l/c 29670.50/29672.25/29646.00/29647.25 dlt -168 vw 29691.93 ema100 29721.05 ema200 29770.66 ema500 29830.85 atr14 25.326 atr800 16.738 vr800 1.513 | b0=ok b2=ok b13=ok b17=ok | PASS TAKEN
2026-10-29 18:15:09 bar 1116794 side -1 o/h/l/c 29154.25/29161.25/29123.75/29123.75 dlt -180 vw 29147.06 ema100 29244.54 ema200 29312.87 ema500 29413.10 atr14 28.556 atr800 16.057 vr800 1.778 | b0=ok b2=ok b13=ok b17=ok | PASS TAKEN
2026-10-29 18:28:03 bar 1116799 side -1 o/h/l/c 29125.50/29125.50/29106.75/29110.25 dlt -32 vw 29136.91 ema100 29232.90 ema200 29303.57 ema500 29407.34 atr14 25.562 atr800 16.075 vr800 1.590 | b0=ok b2=ok b13=ok b17=ok | PASS -
2026-10-29 19:13:43 bar 1116816 side -1 o/h/l/c 29062.50/29066.00/29053.75/29057.00 dlt -1 vw 29096.72 ema100 29184.78 ema200 29266.55 ema500 29384.98 atr14 23.047 atr800 16.193 vr800 1.423 | b0=ok b2=ok b13=ok b17=ok | PASS -
2026-11-05 18:09:14 bar 1119778 side -1 o/h/l/c 26641.25/26645.25/26580.00/26582.25 dlt -110 vw 26638.55 ema100 26678.60 ema200 26733.42 ema500 26861.49 atr14 48.469 atr800 23.191 vr800 2.090 | b0=ok b2=ok b13=ok b17=ok | PASS TAKEN
2026-11-05 18:15:25 bar 1119785 side -1 o/h/l/c 26563.75/26574.00/26522.50/26532.00 dlt -50 vw 26587.66 ema100 26659.51 ema200 26719.83 ema500 26852.40 atr14 48.695 atr800 23.413 vr800 2.080 | b0=ok b2=ok b13=ok b17=ok | PASS -
2026-11-05 18:17:40 bar 1119787 side -1 o/h/l/c 26535.00/26541.75/26484.75/26487.75 dlt -83 vw 26579.04 ema100 26653.68 ema200 26715.70 ema500 26849.68 atr14 48.512 atr800 23.472 vr800 2.067 | b0=ok b2=ok b13=ok b17=ok | PASS -
2026-11-08 18:11:04 bar 1121314 side +1 o/h/l/c 27087.25/27162.25/27081.25/27162.25 dlt 125 vw 26999.06 ema100 27080.64 ema200 27106.58 ema500 27137.12 atr14 51.563 atr800 23.946 vr800 2.153 | b0=ok b2=ok b13=ok b17=ok | PASS TAKEN
2026-11-08 18:21:32 bar 1121318 side +1 o/h/l/c 27120.25/27198.00/27112.75/27198.00 dlt 217 vw 27029.15 ema100 27085.88 ema200 27108.22 ema500 27137.30 atr14 53.146 atr800 24.111 vr800 2.204 | b0=ok b2=ok b13=ok b17=ok | PASS -
2026-11-08 19:59:05 bar 1121370 side +1 o/h/l/c 27089.50/27108.00/27086.25/27100.00 dlt -11 vw 27015.39 ema100 27034.58 ema200 27067.46 ema500 27113.17 atr14 41.080 atr800 25.552 vr800 1.608 | b0=ok b2=ok b13=ok b17=ok | PASS TAKEN
2026-11-08 20:16:54 bar 1121382 side -1 o/h/l/c 26968.50/26971.50/26938.00/26938.00 dlt 81 vw 27024.42 ema100 27041.69 ema200 27067.76 ema500 27111.22 atr14 40.960 atr800 25.777 vr800 1.589 | b0=ok b2=ok b13=ok b17=ok | PASS -
2026-11-08 20:31:40 bar 1121390 side -1 o/h/l/c 26973.00/26974.25/26924.00/26934.25 dlt -86 vw 27018.89 ema100 27030.00 ema200 27059.69 ema500 27106.54 atr14 39.002 atr800 25.877 vr800 1.507 | b0=ok b2=ok b13=ok b17=ok | PASS TAKEN
2026-11-08 20:42:35 bar 1121396 side +1 o/h/l/c 27076.75/27110.25/27066.75/27110.25 dlt 5 vw 27019.47 ema100 27031.14 ema200 27058.50 ema500 27104.93 atr14 40.934 atr800 26.017 vr800 1.573 | b0=ok b2=ok b13=ok b17=ok | PASS TAKEN
2026-11-08 20:45:52 bar 1121398 side +1 o/h/l/c 27095.00/27133.00/27091.50/27106.00 dlt -71 vw 27021.20 ema100 27033.86 ema200 27059.33 ema500 27104.90 atr14 40.233 atr800 26.041 vr800 1.545 | b0=ok b2=ok b13=ok b17=ok | PASS -
2026-11-09 19:01:44 bar 1122657 side +1 o/h/l/c 28054.50/28082.50/28053.25/28075.25 dlt 129 vw 28054.60 ema100 28031.09 ema200 28031.52 ema500 27978.83 atr14 24.196 atr800 18.344 vr800 1.319 | b0=ok b2=ok b13=ok b17=ok | PASS TAKEN
2026-11-10 18:18:58 bar 1123780 side +1 o/h/l/c 27930.00/27942.75/27913.50/27937.75 dlt 13 vw 27890.86 ema100 27842.19 ema200 27799.47 ema500 27771.88 atr14 21.795 atr800 20.005 vr800 1.089 | b0=ok b2=ok b13=ok b17=ok | PASS TAKEN
2026-11-10 18:41:55 bar 1123785 side +1 o/h/l/c 27949.25/27977.00/27941.00/27969.50 dlt 45 vw 27922.58 ema100 27853.15 ema200 27807.17 ema500 27775.55 atr14 24.639 atr800 20.070 vr800 1.228 | b0=ok b2=ok b13=ok b17=ok | PASS -
2026-11-10 19:30:00 bar 1123794 side +1 o/h/l/c 27947.50/27970.75/27943.00/27968.75 dlt 282 vw 27936.18 ema100 27869.44 ema200 27819.64 ema500 27781.79 atr14 25.577 atr800 20.139 vr800 1.270 | b0=ok b2=ok b13=ok b17=ok | PASS -
2026-11-10 19:36:10 bar 1123796 side +1 o/h/l/c 27964.50/27978.50/27961.25/27972.25 dlt -33 vw 27939.24 ema100 27873.35 ema200 27822.60 ema500 27783.28 atr14 24.712 atr800 20.137 vr800 1.227 | b0=ok b2=ok b13=ok b17=ok | PASS -
2026-11-10 21:19:32 bar 1123836 side +1 o/h/l/c 28066.50/28088.75/28064.75/28084.75 dlt 7 vw 28012.88 ema100 27976.43 ema200 27899.69 ema500 27823.29 atr14 22.709 atr800 20.270 vr800 1.120 | b0=ok b2=ok b13=ok b17=ok | PASS TAKEN
2026-11-10 22:06:11 bar 1123846 side +1 o/h/l/c 28094.75/28134.25/28092.25/28134.25 dlt 179 vw 28025.94 ema100 28000.22 ema200 27919.46 ema500 27834.43 atr14 22.606 atr800 20.288 vr800 1.114 | b0=ok b2=ok b13=ok b17=ok | PASS -
2026-11-11 18:09:11 bar 1124845 side -1 o/h/l/c 28214.00/28238.00/28197.50/28197.50 dlt 32 vw 28236.72 ema100 28428.28 ema200 28475.07 ema500 28486.96 atr14 40.098 atr800 16.589 vr800 2.417 | b0=ok b2=ok b13=ok b17=ok | PASS TAKEN
2026-11-12 00:02:40 bar 1124950 side -1 o/h/l/c 28215.00/28220.75/28199.00/28201.25 dlt -30 vw 28247.48 ema100 28279.42 ema200 28332.10 ema500 28406.32 atr14 25.022 atr800 18.155 vr800 1.378 | b0=ok b2=ok b13=ok b17=ok | PASS TAKEN
2026-11-12 00:10:09 bar 1124952 side -1 o/h/l/c 28212.75/28223.25/28193.00/28197.25 dlt 4 vw 28246.75 ema100 28276.50 ema200 28329.59 ema500 28404.72 atr14 25.676 atr800 18.184 vr800 1.412 | b0=ok b2=ok b13=ok b17=ok | PASS -
2026-11-12 01:07:32 bar 1124966 side -1 o/h/l/c 28188.00/28199.00/28176.75/28177.00 dlt 52 vw 28237.79 ema100 28248.32 ema200 28307.57 ema500 28391.44 atr14 26.597 atr800 18.349 vr800 1.449 | b0=ok b2=ok b13=ok b17=ok | PASS -
2026-11-12 01:34:49 bar 1124972 side -1 o/h/l/c 28188.25/28194.75/28172.00/28175.25 dlt -28 vw 28236.17 ema100 28242.85 ema200 28301.31 ema500 28386.91 atr14 26.772 atr800 18.416 vr800 1.454 | b0=ok b2=ok b13=ok b17=ok | PASS -
2026-11-12 20:22:42 bar 1126099 side +1 o/h/l/c 28546.75/28564.50/28545.00/28560.75 dlt 59 vw 28519.12 ema100 28473.05 ema200 28444.58 ema500 28429.50 atr14 26.786 atr800 19.306 vr800 1.387 | b0=ok b2=ok b13=ok b17=ok | PASS TAKEN
2026-11-12 20:54:01 bar 1126107 side +1 o/h/l/c 28556.25/28573.25/28555.50/28566.00 dlt 59 vw 28523.71 ema100 28484.79 ema200 28452.87 ema500 28433.36 atr14 25.686 atr800 19.362 vr800 1.327 | b0=ok b2=ok b13=ok b17=ok | PASS TAKEN
2026-11-12 22:10:58 bar 1126125 side -1 o/h/l/c 28492.00/28492.75/28456.25/28456.25 dlt -126 vw 28522.70 ema100 28493.58 ema200 28463.14 ema500 28439.11 atr14 27.399 atr800 19.531 vr800 1.403 | b0=ok b2=ok b13=ok b17=ok | PASS TAKEN
--- blocked ---
2026-11-05 20:47:22 bar 1119900 side +1 o/h/l/c 26898.25/26946.75/26883.00/26944.25 dlt 70 vw 26746.75 ema100 26831.35 ema200 26784.27 ema500 26828.25 atr14 47.976 atr800 26.654 vr800 1.800 | b0=ok b2=ok b13=ok b17=NO | BLOCK -
2026-11-08 18:03:03 bar 1121305 side +1 o/h/l/c 26871.25/26946.75/26837.25/26943.00 dlt 89 vw 26886.06 ema100 27080.02 ema200 27108.82 ema500 27139.14 atr14 46.037 atr800 23.566 vr800 1.953 | b0=ok b2=NO b13=NO b17=ok | BLOCK -
2026-11-08 18:48:56 bar 1121332 side -1 o/h/l/c 26974.50/26993.50/26942.25/26944.50 dlt -33 vw 27044.18 ema100 27078.08 ema200 27101.50 ema500 27133.00 atr14 50.019 atr800 24.510 vr800 2.041 | b0=ok b2=ok b13=ok b17=NO | BLOCK -
2026-11-08 19:02:12 bar 1121339 side -1 o/h/l/c 26974.00/26995.00/26909.75/26927.75 dlt -155 vw 27027.28 ema100 27060.98 ema200 27091.06 ema500 27127.87 atr14 53.451 atr800 24.795 vr800 2.156 | b0=ok b2=ok b13=ok b17=NO | BLOCK -
2026-11-08 19:38:24 bar 1121358 side -1 o/h/l/c 26941.75/26944.50/26882.25/26890.25 dlt -183 vw 27016.18 ema100 27038.45 ema200 27073.72 ema500 27117.89 atr14 49.931 atr800 25.387 vr800 1.967 | b0=ok b2=ok b13=ok b17=NO | BLOCK -
2026-11-08 23:01:09 bar 1121443 side +1 o/h/l/c 27201.50/27240.00/27196.50/27240.00 dlt 129 vw 27087.36 ema100 27156.66 ema200 27124.06 ema500 27126.49 atr14 30.339 atr800 26.255 vr800 1.156 | b0=ok b2=ok b13=NO b17=ok | BLOCK -
2026-11-09 18:31:51 bar 1122652 side -1 o/h/l/c 28044.25/28049.75/28018.75/28019.00 dlt -143 vw 28053.68 ema100 28028.14 ema200 28030.11 ema500 27977.21 atr14 21.705 atr800 18.269 vr800 1.188 | b0=ok b2=ok b13=NO b17=NO | BLOCK -
2026-11-09 19:31:57 bar 1122665 side -1 o/h/l/c 28059.50/28064.75/28024.50/28030.50 dlt -83 vw 28061.39 ema100 28036.21 ema200 28034.18 ema500 27981.59 atr14 26.609 atr800 18.456 vr800 1.442 | b0=ok b2=ok b13=NO b17=ok | BLOCK -
2026-11-09 20:05:43 bar 1122677 side -1 o/h/l/c 28044.25/28045.50/28000.75/28005.50 dlt -237 vw 28040.41 ema100 28030.10 ema200 28031.16 ema500 27982.80 atr14 28.017 atr800 18.587 vr800 1.507 | b0=ok b2=ok b13=ok b17=NO | BLOCK -
2026-11-09 20:11:01 bar 1122680 side -1 o/h/l/c 28012.00/28012.00/27983.00/27983.75 dlt -87 vw 28036.42 ema100 28027.98 ema200 28030.06 ema500 27982.93 atr14 28.990 atr800 18.641 vr800 1.555 | b0=ok b2=ok b13=ok b17=NO | BLOCK -
2026-11-09 20:26:44 bar 1122687 side -1 o/h/l/c 28005.75/28007.00/27985.00/27985.75 dlt -175 vw 28027.60 ema100 28022.77 ema200 28027.20 ema500 27983.06 atr14 29.437 atr800 18.752 vr800 1.570 | b0=ok b2=ok b13=ok b17=NO | BLOCK -
2026-11-09 21:02:00 bar 1122696 side -1 o/h/l/c 28014.25/28019.25/27984.00/27984.75 dlt -51 vw 28022.19 ema100 28018.94 ema200 28024.82 ema500 27983.64 atr14 28.806 atr800 18.850 vr800 1.528 | b0=ok b2=ok b13=ok b17=NO | BLOCK -
2026-11-09 22:01:27 bar 1122707 side -1 o/h/l/c 27992.25/27993.00/27973.75/27978.25 dlt -95 vw 28019.98 ema100 28017.00 ema200 28023.22 ema500 27984.76 atr14 25.341 atr800 18.906 vr800 1.340 | b0=ok b2=ok b13=ok b17=NO | BLOCK -
2026-11-10 20:19:14 bar 1123811 side +1 o/h/l/c 28001.00/28013.50/27993.25/28007.00 dlt -125 vw 27963.83 ema100 27905.66 ema200 27847.06 ema500 27795.81 atr14 25.313 atr800 20.215 vr800 1.252 | b0=ok b2=ok b13=NO b17=ok | BLOCK -
2026-11-11 18:01:45 bar 1124838 side +1 o/h/l/c 28242.75/28278.50/28220.00/28260.00 dlt 4 vw 28224.53 ema100 28456.37 ema200 28491.97 ema500 28493.90 atr14 38.536 atr800 16.348 vr800 2.357 | b0=ok b2=NO b13=NO b17=NO | BLOCK -
2026-11-11 18:29:06 bar 1124860 side +1 o/h/l/c 28223.50/28273.50/28222.00/28270.75 dlt 198 vw 28211.08 ema100 28367.71 ema200 28435.86 ema500 28469.83 atr14 36.148 atr800 16.904 vr800 2.138 | b0=ok b2=NO b13=ok b17=ok | BLOCK -
2026-11-11 19:12:52 bar 1124880 side -1 o/h/l/c 28195.25/28195.50/28172.00/28176.00 dlt -98 vw 28220.62 ema100 28322.84 ema200 28399.01 ema500 28451.64 atr14 32.354 atr800 17.274 vr800 1.873 | b0=ok b2=ok b13=NO b17=ok | BLOCK -
2026-11-11 19:26:26 bar 1124885 side +1 o/h/l/c 28242.00/28270.00/28242.00/28265.75 dlt 133 vw 28221.73 ema100 28314.74 ema200 28391.13 ema500 28447.39 atr14 32.072 atr800 17.368 vr800 1.847 | b0=ok b2=NO b13=ok b17=NO | BLOCK -
2026-11-11 20:28:22 bar 1124900 side +1 o/h/l/c 28252.25/28270.00/28243.50/28270.00 dlt 86 vw 28222.50 ema100 28291.49 ema200 28367.97 ema500 28434.43 atr14 30.463 atr800 17.587 vr800 1.732 | b0=ok b2=NO b13=ok b17=NO | BLOCK -
2026-11-11 20:34:43 bar 1124902 side +1 o/h/l/c 28251.25/28298.25/28249.50/28295.00 dlt 148 vw 28223.88 ema100 28290.78 ema200 28366.10 ema500 28433.15 atr14 31.258 atr800 17.633 vr800 1.773 | b0=ok b2=NO b13=ok b17=NO | BLOCK -
2026-11-11 20:39:35 bar 1124904 side +1 o/h/l/c 28252.25/28291.50/28248.50/28291.50 dlt 90 vw 28225.25 ema100 28290.04 ema200 28364.23 ema500 28431.86 atr14 33.456 atr800 17.707 vr800 1.889 | b0=ok b2=NO b13=ok b17=NO | BLOCK -
2026-11-11 21:49:45 bar 1124924 side +1 o/h/l/c 28293.50/28307.00/28285.25/28300.00 dlt 12 vw 28245.22 ema100 28299.27 ema200 28355.78 ema500 28423.05 atr14 27.933 atr800 17.911 vr800 1.560 | b0=ok b2=NO b13=ok b17=NO | BLOCK -
2026-11-12 01:46:35 bar 1124975 side -1 o/h/l/c 28191.50/28195.50/28176.00/28184.00 dlt -96 vw 28235.21 ema100 28239.78 ema200 28298.03 ema500 28384.56 atr14 26.034 atr800 18.434 vr800 1.412 | b0=ok b2=ok b13=ok b17=NO | BLOCK -
2026-11-12 18:28:41 bar 1126055 side +1 o/h/l/c 28474.75/28483.25/28464.50/28483.25 dlt 27 vw 28462.65 ema100 28400.57 ema200 28399.17 ema500 28410.52 atr14 21.994 atr800 18.969 vr800 1.159 | b0=ok b2=ok b13=ok b17=NO | BLOCK -
2026-11-12 19:03:00 bar 1126073 side +1 o/h/l/c 28562.75/28579.75/28558.25/28569.75 dlt -31 vw 28522.18 ema100 28445.03 ema200 28423.55 ema500 28419.99 atr14 23.536 atr800 19.074 vr800 1.234 | b0=ok b2=ok b13=NO b17=NO | BLOCK -
2026-11-12 19:15:19 bar 1126077 side +1 o/h/l/c 28563.00/28591.25/28553.50/28589.75 dlt 121 vw 28529.48 ema100 28455.39 ema200 28429.68 ema500 28422.53 atr14 25.584 atr800 19.134 vr800 1.337 | b0=ok b2=ok b13=NO b17=NO | BLOCK -
2026-11-12 19:35:56 bar 1126084 side -1 o/h/l/c 28514.00/28517.50/28480.00/28481.50 dlt -215 vw 28530.01 ema100 28464.53 ema200 28436.18 ema500 28425.39 atr14 24.875 atr800 19.173 vr800 1.297 | b0=ok b2=NO b13=ok b17=ok | BLOCK -
2026-11-12 20:05:09 bar 1126092 side -1 o/h/l/c 28480.00/28486.00/28453.00/28472.25 dlt -18 vw 28521.09 ema100 28467.08 ema200 28439.69 ema500 28427.16 atr14 23.734 atr800 19.200 vr800 1.236 | b0=ok b2=NO b13=ok b17=ok | BLOCK -
2026-11-12 20:12:21 bar 1126095 side -1 o/h/l/c 28485.50/28507.00/28471.75/28472.25 dlt 27 vw 28518.25 ema100 28467.63 ema200 28440.77 ema500 28427.75 atr14 24.615 atr800 19.233 vr800 1.280 | b0=ok b2=NO b13=ok b17=ok | BLOCK -
2026-11-12 21:51:58 bar 1126121 side -1 o/h/l/c 28507.50/28511.75/28477.00/28477.50 dlt -109 vw 28524.85 ema100 28494.56 ema200 28462.37 ema500 28438.42 atr14 27.007 atr800 19.487 vr800 1.386 | b0=ok b2=NO b13=ok b17=ok | BLOCK -
```
### 60 bars ending at the last PASS signal bar (2026-11-12 22:10:58): every intermediate value
```
bar | close ts ET | o | h | l | c | dlt | vw | ema100 | ema200 | ema500 | tr | atr14 | atr800 | vr800 | supertrend | macd | psar | adx_di | heikin | hma_turn | kama | ma_ema
1126066 | 2026-11-12 18:46:02 | 28561.75 | 28573.00 | 28555.50 | 28563.50 | 119 | 28514.07 | 28430.13 | 28414.83 | 28416.48 | 17.50 | 22.772 | 19.023 | 1.197 | +1 +1 +1 -1 +1 +1 +1 +1
1126067 | 2026-11-12 18:47:32 | 28562.75 | 28564.75 | 28533.00 | 28536.75 | -155 | 28515.70 | 28432.24 | 28416.04 | 28416.96 | 31.75 | 23.413 | 19.039 | 1.230 | +1 +1 -1 -1 -1 -1 -1 +1
1126068 | 2026-11-12 18:50:10 | 28536.50 | 28541.75 | 28517.50 | 28517.50 | -118 | 28516.19 | 28433.93 | 28417.05 | 28417.36 | 24.25 | 23.473 | 19.045 | 1.232 | -1 -1 -1 -1 -1 -1 -1 -1
1126069 | 2026-11-12 18:53:07 | 28517.25 | 28528.25 | 28512.50 | 28521.00 | 75 | 28516.40 | 28435.65 | 28418.09 | 28417.78 | 15.75 | 22.921 | 19.041 | 1.204 | -1 -1 -1 -1 -1 -1 -1 +1
1126070 | 2026-11-12 18:54:33 | 28521.25 | 28552.00 | 28516.75 | 28551.25 | 211 | 28517.47 | 28437.94 | 28419.41 | 28418.31 | 35.25 | 23.802 | 19.061 | 1.249 | -1 -1 -1 -1 -1 -1 +1 +1
1126071 | 2026-11-12 18:59:06 | 28551.50 | 28551.50 | 28532.25 | 28545.50 | -75 | 28518.59 | 28440.07 | 28420.67 | 28418.82 | 19.25 | 23.477 | 19.062 | 1.232 | -1 -1 -1 -1 -1 -1 +1 +1
1126072 | 2026-11-12 19:00:47 | 28545.00 | 28568.50 | 28542.00 | 28563.00 | 112 | 28520.22 | 28442.51 | 28422.08 | 28419.39 | 26.50 | 23.693 | 19.071 | 1.242 | -1 -1 -1 -1 +1 -1 +1 +1
1126073 | 2026-11-12 19:03:00 | 28562.75 | 28579.75 | 28558.25 | 28569.75 | -31 | 28522.18 | 28445.03 | 28423.55 | 28419.99 | 21.50 | 23.536 | 19.074 | 1.234 | -1 -1 -1 -1 +1 +1 +1 +1
1126074 | 2026-11-12 19:05:43 | 28569.75 | 28586.75 | 28563.50 | 28586.25 | 22 | 28524.36 | 28447.82 | 28425.17 | 28420.66 | 23.25 | 23.516 | 19.079 | 1.233 | -1 -1 +1 -1 +1 +1 +1 +1
1126075 | 2026-11-12 19:07:00 | 28586.50 | 28588.50 | 28560.00 | 28579.75 | -79 | 28526.28 | 28450.44 | 28426.71 | 28421.29 | 28.50 | 23.872 | 19.091 | 1.250 | -1 -1 +1 -1 +1 +1 +1 +1
1126076 | 2026-11-12 19:11:06 | 28580.00 | 28586.50 | 28551.75 | 28563.50 | -65 | 28527.75 | 28452.67 | 28428.07 | 28421.86 | 34.75 | 24.649 | 19.110 | 1.290 | -1 -1 +1 -1 +1 +1 +1 +1
1126077 | 2026-11-12 19:15:19 | 28563.00 | 28591.25 | 28553.50 | 28589.75 | 121 | 28529.48 | 28455.39 | 28429.68 | 28422.53 | 37.75 | 25.584 | 19.134 | 1.337 | -1 -1 +1 -1 +1 +1 +1 +1
1126078 | 2026-11-12 19:17:35 | 28590.00 | 28593.00 | 28565.25 | 28567.25 | -149 | 28531.00 | 28457.60 | 28431.05 | 28423.11 | 27.75 | 25.739 | 19.145 | 1.344 | -1 -1 +1 -1 +1 +1 +1 +1
1126079 | 2026-11-12 19:20:23 | 28566.50 | 28572.25 | 28545.50 | 28545.50 | -73 | 28531.76 | 28459.34 | 28432.19 | 28423.59 | 26.75 | 25.811 | 19.154 | 1.348 | -1 -1 +1 -1 +1 -1 -1 -1
1126080 | 2026-11-12 19:23:58 | 28545.25 | 28549.00 | 28533.00 | 28543.25 | -47 | 28532.07 | 28461.01 | 28433.29 | 28424.07 | 16.00 | 25.111 | 19.150 | 1.311 | -1 -1 -1 -1 +1 -1 -1 -1
1126081 | 2026-11-12 19:27:22 | 28543.75 | 28545.25 | 28521.50 | 28523.00 | -35 | 28532.01 | 28462.23 | 28434.19 | 28424.47 | 23.75 | 25.013 | 19.156 | 1.306 | -1 -1 -1 -1 -1 -1 -1 -1
1126082 | 2026-11-12 19:29:57 | 28524.25 | 28527.50 | 28509.50 | 28510.00 | -87 | 28531.53 | 28463.18 | 28434.94 | 28424.81 | 18.00 | 24.512 | 19.154 | 1.280 | -1 -1 -1 -1 -1 -1 -1 -1
1126083 | 2026-11-12 19:33:41 | 28510.00 | 28524.00 | 28508.00 | 28514.25 | 103 | 28531.07 | 28464.19 | 28435.73 | 28425.17 | 16.00 | 23.904 | 19.150 | 1.248 | -1 -1 -1 -1 -1 -1 -1 -1
1126084 | 2026-11-12 19:35:56 | 28514.00 | 28517.50 | 28480.00 | 28481.50 | -215 | 28530.01 | 28464.53 | 28436.18 | 28425.39 | 37.50 | 24.875 | 19.173 | 1.297 | -1 -1 -1 -1 -1 -1 -1 -1
1126085 | 2026-11-12 19:38:13 | 28481.75 | 28491.50 | 28477.00 | 28480.75 | 125 | 28528.74 | 28464.85 | 28436.63 | 28425.61 | 14.50 | 24.134 | 19.168 | 1.259 | -1 -1 -1 -1 -1 -1 -1 -1
1126086 | 2026-11-12 19:43:07 | 28480.00 | 28483.50 | 28461.25 | 28461.25 | -138 | 28527.16 | 28464.78 | 28436.87 | 28425.75 | 22.25 | 24.000 | 19.171 | 1.252 | -1 -1 -1 -1 -1 -1 -1 -1
1126087 | 2026-11-12 19:46:02 | 28461.00 | 28482.00 | 28453.00 | 28482.00 | 45 | 28525.75 | 28465.12 | 28437.32 | 28425.98 | 29.00 | 24.357 | 19.184 | 1.270 | -1 -1 -1 -1 -1 -1 -1 -1
1126088 | 2026-11-12 19:49:56 | 28482.25 | 28490.25 | 28475.00 | 28487.25 | 19 | 28524.71 | 28465.56 | 28437.82 | 28426.22 | 15.25 | 23.706 | 19.179 | 1.236 | -1 -1 -1 -1 -1 -1 -1 -1
1126089 | 2026-11-12 19:54:59 | 28487.00 | 28493.75 | 28472.75 | 28490.50 | 21 | 28523.76 | 28466.06 | 28438.34 | 28426.48 | 21.00 | 23.513 | 19.181 | 1.226 | -1 -1 -1 -1 -1 -1 -1 -1
1126090 | 2026-11-12 19:59:54 | 28490.25 | 28503.75 | 28485.75 | 28499.00 | 67 | 28523.11 | 28466.71 | 28438.95 | 28426.77 | 18.00 | 23.119 | 19.180 | 1.205 | -1 -1 -1 -1 +1 +1 -1 -1
1126091 | 2026-11-12 20:03:18 | 28499.00 | 28502.00 | 28480.25 | 28480.25 | -143 | 28522.28 | 28466.98 | 28439.36 | 28426.98 | 21.75 | 23.022 | 19.183 | 1.200 | -1 -1 -1 -1 +1 +1 -1 -1
1126092 | 2026-11-12 20:05:09 | 28480.00 | 28486.00 | 28453.00 | 28472.25 | -18 | 28521.09 | 28467.08 | 28439.69 | 28427.16 | 33.00 | 23.734 | 19.200 | 1.236 | -1 -1 -1 -1 +1 +1 -1 -1
1126093 | 2026-11-12 20:07:13 | 28472.50 | 28475.75 | 28446.25 | 28470.50 | -13 | 28519.83 | 28467.15 | 28439.99 | 28427.34 | 29.50 | 24.146 | 19.213 | 1.257 | -1 -1 -1 -1 +1 +1 -1 -1
1126094 | 2026-11-12 20:10:33 | 28470.00 | 28488.50 | 28469.25 | 28486.75 | 113 | 28519.00 | 28467.54 | 28440.46 | 28427.57 | 19.25 | 23.796 | 19.213 | 1.239 | -1 -1 -1 -1 +1 +1 -1 -1
1126095 | 2026-11-12 20:12:21 | 28485.50 | 28507.00 | 28471.75 | 28472.25 | 27 | 28518.25 | 28467.63 | 28440.77 | 28427.75 | 35.25 | 24.615 | 19.233 | 1.280 | -1 -1 +1 -1 +1 +1 -1 -1
1126096 | 2026-11-12 20:15:14 | 28473.00 | 28517.50 | 28469.75 | 28510.75 | 155 | 28517.85 | 28468.48 | 28441.47 | 28428.08 | 47.75 | 26.267 | 19.269 | 1.363 | -1 -1 +1 -1 +1 +1 -1 +1
1126097 | 2026-11-12 20:17:30 | 28510.00 | 28540.00 | 28508.75 | 28532.75 | 67 | 28518.04 | 28469.76 | 28442.38 | 28428.50 | 31.25 | 26.623 | 19.284 | 1.381 | -1 +1 +1 +1 +1 +1 +1 +1
1126098 | 2026-11-12 20:20:12 | 28532.75 | 28546.50 | 28509.75 | 28546.50 | -26 | 28518.37 | 28471.28 | 28443.41 | 28428.97 | 36.75 | 27.346 | 19.306 | 1.417 | +1 +1 +1 +1 +1 +1 +1 +1
1126099 | 2026-11-12 20:22:42 | 28546.75 | 28564.50 | 28545.00 | 28560.75 | 59 | 28519.12 | 28473.05 | 28444.58 | 28429.50 | 19.50 | 26.786 | 19.306 | 1.387 | +1 +1 +1 +1 +1 +1 +1 +1
1126100 | 2026-11-12 20:25:30 | 28560.25 | 28572.00 | 28545.00 | 28545.00 | -43 | 28519.79 | 28474.47 | 28445.58 | 28429.96 | 27.00 | 26.801 | 19.315 | 1.388 | +1 +1 +1 +1 +1 +1 +1 +1
1126101 | 2026-11-12 20:29:26 | 28544.75 | 28554.75 | 28537.00 | 28544.25 | 1 | 28520.27 | 28475.85 | 28446.56 | 28430.42 | 17.75 | 26.155 | 19.313 | 1.354 | +1 +1 +1 +1 +1 +1 +1 +1
1126102 | 2026-11-12 20:31:30 | 28544.00 | 28568.25 | 28529.25 | 28559.50 | -15 | 28520.86 | 28477.51 | 28447.69 | 28430.93 | 39.00 | 27.072 | 19.338 | 1.400 | +1 +1 +1 +1 +1 +1 +1 +1
1126103 | 2026-11-12 20:35:47 | 28560.75 | 28565.00 | 28532.25 | 28542.00 | -47 | 28521.33 | 28478.79 | 28448.62 | 28431.37 | 32.75 | 27.478 | 19.355 | 1.420 | +1 +1 +1 +1 +1 +1 +1 +1
1126104 | 2026-11-12 20:39:59 | 28543.50 | 28570.00 | 28543.50 | 28556.50 | 77 | 28521.96 | 28480.33 | 28449.70 | 28431.87 | 28.00 | 27.515 | 19.366 | 1.421 | +1 +1 +1 +1 +1 +1 +1 +1
1126105 | 2026-11-12 20:45:29 | 28557.50 | 28558.25 | 28537.25 | 28549.00 | 17 | 28522.42 | 28481.69 | 28450.69 | 28432.34 | 21.00 | 27.050 | 19.368 | 1.397 | +1 +1 +1 +1 +1 -1 +1 +1
1126106 | 2026-11-12 20:49:46 | 28548.75 | 28565.00 | 28548.50 | 28555.50 | 65 | 28523.00 | 28483.15 | 28451.73 | 28432.83 | 16.50 | 26.296 | 19.364 | 1.358 | +1 +1 +1 +1 +1 -1 +1 +1
1126107 | 2026-11-12 20:54:01 | 28556.25 | 28573.25 | 28555.50 | 28566.00 | 59 | 28523.71 | 28484.79 | 28452.87 | 28433.36 | 17.75 | 25.686 | 19.362 | 1.327 | +1 +1 +1 +1 +1 -1 +1 +1
1126108 | 2026-11-12 21:01:18 | 28565.00 | 28573.75 | 28559.50 | 28573.50 | 13 | 28524.47 | 28486.55 | 28454.07 | 28433.92 | 14.25 | 24.869 | 19.356 | 1.285 | +1 +1 +1 +1 +1 +1 +1 +1
1126109 | 2026-11-12 21:05:08 | 28574.50 | 28582.25 | 28564.75 | 28567.75 | -18 | 28525.24 | 28488.15 | 28455.20 | 28434.46 | 17.50 | 24.343 | 19.353 | 1.258 | +1 +1 +1 +1 +1 +1 +1 +1
1126110 | 2026-11-12 21:08:47 | 28567.75 | 28569.50 | 28546.75 | 28546.75 | -115 | 28525.71 | 28489.31 | 28456.11 | 28434.91 | 22.75 | 24.229 | 19.358 | 1.252 | +1 +1 -1 +1 +1 -1 +1 +1
1126111 | 2026-11-12 21:11:43 | 28546.50 | 28567.75 | 28542.25 | 28550.00 | -79 | 28526.15 | 28490.52 | 28457.04 | 28435.37 | 25.50 | 24.320 | 19.365 | 1.256 | +1 +1 -1 +1 +1 -1 +1 +1
1126112 | 2026-11-12 21:14:40 | 28548.50 | 28563.75 | 28532.00 | 28533.75 | -65 | 28526.42 | 28491.37 | 28457.81 | 28435.76 | 31.75 | 24.850 | 19.381 | 1.282 | +1 -1 -1 +1 -1 -1 +1 -1
1126113 | 2026-11-12 21:16:09 | 28532.75 | 28535.00 | 28501.25 | 28506.75 | -147 | 28526.23 | 28491.68 | 28458.29 | 28436.04 | 33.75 | 25.486 | 19.399 | 1.314 | +1 -1 -1 -1 -1 -1 -1 -1
1126114 | 2026-11-12 21:21:14 | 28507.00 | 28523.50 | 28507.00 | 28523.25 | 115 | 28526.10 | 28492.30 | 28458.94 | 28436.39 | 16.75 | 24.862 | 19.395 | 1.282 | +1 -1 -1 -1 -1 -1 -1 -1
1126115 | 2026-11-12 21:25:14 | 28523.50 | 28529.25 | 28495.00 | 28495.00 | -163 | 28525.81 | 28492.35 | 28459.30 | 28436.62 | 34.25 | 25.533 | 19.414 | 1.315 | -1 -1 -1 -1 -1 -1 -1 -1
1126116 | 2026-11-12 21:28:00 | 28495.50 | 28508.00 | 28484.25 | 28507.75 | 115 | 28525.43 | 28492.66 | 28459.78 | 28436.91 | 23.75 | 25.405 | 19.419 | 1.308 | -1 -1 -1 -1 -1 -1 -1 -1
1126117 | 2026-11-12 21:30:34 | 28508.00 | 28540.25 | 28507.75 | 28525.75 | 97 | 28525.42 | 28493.31 | 28460.44 | 28437.26 | 32.50 | 25.912 | 19.436 | 1.333 | -1 -1 -1 -1 -1 -1 -1 -1
1126118 | 2026-11-12 21:35:01 | 28527.75 | 28548.00 | 28527.25 | 28533.75 | 23 | 28525.57 | 28494.12 | 28461.17 | 28437.65 | 22.25 | 25.650 | 19.439 | 1.320 | -1 -1 +1 -1 -1 -1 +1 +1
1126119 | 2026-11-12 21:42:07 | 28533.50 | 28539.25 | 28516.50 | 28520.25 | -95 | 28525.57 | 28494.63 | 28461.75 | 28437.98 | 22.75 | 25.443 | 19.443 | 1.309 | -1 -1 +1 -1 +1 +1 -1 -1
1126120 | 2026-11-12 21:45:56 | 28520.25 | 28529.50 | 28490.50 | 28508.25 | 5 | 28525.35 | 28494.90 | 28462.22 | 28438.26 | 39.00 | 26.412 | 19.468 | 1.357 | -1 -1 +1 -1 +1 +1 -1 -1
1126121 | 2026-11-12 21:51:58 | 28507.50 | 28511.75 | 28477.00 | 28477.50 | -109 | 28524.85 | 28494.56 | 28462.37 | 28438.42 | 34.75 | 27.007 | 19.487 | 1.386 | -1 -1 -1 -1 +1 -1 -1 -1
1126122 | 2026-11-12 21:55:00 | 28475.25 | 28486.50 | 28460.75 | 28475.75 | -19 | 28524.16 | 28494.19 | 28462.50 | 28438.56 | 25.75 | 26.917 | 19.495 | 1.381 | -1 -1 -1 -1 -1 -1 -1 -1
1126123 | 2026-11-12 22:00:42 | 28474.50 | 28504.00 | 28474.00 | 28504.00 | 78 | 28523.76 | 28494.38 | 28462.91 | 28438.83 | 30.00 | 27.138 | 19.508 | 1.391 | -1 -1 -1 -1 -1 -1 -1 -1
1126124 | 2026-11-12 22:07:34 | 28504.25 | 28510.75 | 28489.75 | 28492.00 | 4 | 28523.41 | 28494.33 | 28463.20 | 28439.04 | 21.00 | 26.699 | 19.510 | 1.369 | -1 -1 -1 -1 -1 -1 -1 -1
1126125 | 2026-11-12 22:10:58 | 28492.00 | 28492.75 | 28456.25 | 28456.25 | -126 | 28522.70 | 28493.58 | 28463.14 | 28439.11 | 36.50 | 27.399 | 19.531 | 1.403 | -1 -1 -1 -1 -1 -1 -1 -1
```

## EX-RDO2 CODE-LEVEL DEFINITIONS (format of KO_PACK_1..8 / directive autopilot/DIRECTIVE_20261201_0318Z.md; code/ex_rdo2/ko_pack4.py regenerates the appendix; every own recompute is asserted equal to the module output)
### EX-RDO2 appendix generated by code/ex_rdo2/ko_pack4.py (same pattern as code/hf/ko_pack2.py, corrected-scale rows via redo_patch) (pack 201, row vol_500, 1127458 bars, row first bar 2023-04-02 18:00:04 ET, last bar 2026-11-13 16:59:59 ET; base LAD_barnative_avwap_break_75770_both_WITH; filter set B_supertrend&B_adx_di+vwap+ema200; mask 139269)
- last PASS signal bar of this run = 1126125 (2026-11-12 22:10:58 ET); base signals in eligible Asia bars 6996, pass 2710 (same counts as the pack above if equal to the Counts line)
#### Item A: trig_barnative_avwap, variant break, {anchor day, k 1.0} as coded (anchored VWAP of the bar series with volume-weighted sd bands)
```
# th_grid/trig_barnative_avwap.py (verbatim, complete shim)
"""trig_barnative_avwap.py - W-GRIDB. anchored VWAP (session / trading date / 09:30 NY anchor) with volume-weighted sd bands, computed from the bar series. Implementation: triggers_b/ (registry.py). Contract: README_TRIGGER_CONTRACT.md."""
import os, sys
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from triggers_b.registry import make
globals().update(make('barnative', 'avwap'))
```
```
# triggers_b/registry.py make() and the avwap entry (verbatim)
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
add('barnative', 'avwap', {'break': G(anchor=('sess', 'day', 'ny'), k=(1.0, 1.5, 2.0)), 'fade': G(anchor=('sess', 'day', 'ny'), k=(1.0, 1.5, 2.0)), 'cross': [dict(anchor=a, k=0.0) for a in ('sess', 'day', 'ny')]}, ('anchor', 'k'),
    impl_bn.avwap_sig, desc='anchored VWAP (session / trading date / 09:30 NY anchor) with volume-weighted sd bands, computed from the bar series')
```
```
# triggers_b/impl_bn.py _avwap, avwap_sig; triggers_b/core.py prep, edge, out (verbatim)
def avwap_sig(d, variant, p):
    c = d['c']; mode = {'sess': 0, 'day': 1, 'ny': 2}[p['anchor']]
    vw, sd = _avwap(d['day'], d['sid'], d['code'], d['h'], d['l'], c, d['v'], mode, 5); k = float(p.get('k', 1.0)); pc = np.r_[np.nan, c[:-1]]
    up = vw + k * sd; dn = vw - k * sd; pup = np.r_[np.nan, up[:-1]]; pdn = np.r_[np.nan, dn[:-1]]
    with np.errstate(invalid='ignore'):
        ok = sd > 0
        if variant == 'break': return edge(ok & (c > up), ok & (c < dn))
        if variant == 'fade': return _afade(c, pc, up, dn, pup, pdn, ok)
        if variant == 'cross':
            pv = np.r_[np.nan, vw[:-1]]; return edge(ok & (c > vw) & (pc <= pv), ok & (c < vw) & (pc >= pv))
    raise ValueError(variant)
@nb.njit(cache=True)
def _avwap(day, sid, code, h, l, c, v, mode, minb):
    """mode 0 anchor = each session start, 1 = each trading date start (first bar of the new date), 2 = first NY AM bar (code 3) of each date (carried through the next 24h). typical price weights = bar volume. returns vwap, sd (volume-weighted std of typical price)"""
    n = len(c); vw = np.full(n, np.nan); sd = np.full(n, np.nan)
    S0 = 0.0; S1 = 0.0; S2 = 0.0; x0 = 0.0; cnt = 0; started = False
    for i in range(n):
        reset = False
        if i == 0: reset = (mode != 2)
        elif mode == 0 and sid[i] != sid[i - 1]: reset = True
        elif mode == 1 and day[i] != day[i - 1]: reset = True
        elif mode == 2 and code[i] == 3 and (code[i - 1] != 3): reset = True
        if reset: S0 = 0.0; S1 = 0.0; S2 = 0.0; cnt = 0; started = True; x0 = (h[i] + l[i] + c[i]) / 3
        if not started: continue
        x = (h[i] + l[i] + c[i]) / 3 - x0; w = v[i] if v[i] > 0 else 1.0
        S0 += w; S1 += w * x; S2 += w * x * x; cnt += 1
        if cnt >= minb:
            m = S1 / S0; var = S2 / S0 - m * m
            vw[i] = x0 + m; sd[i] = np.sqrt(var) if var > 0 else 0.0
    return vw, sd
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
- Logic (variant break, anchor 'day' = mode 1, k = 1.0): bars (the volume bars of this row) are compared with a VWAP that is RESTARTED at the first bar of every trading date (day = sess_id // 10; the trading date rolls at 18:00 ET, so the Asia session is the first session of its date and the VWAP of an Asia bar starts at the 18:00 ET bar; the anchor does NOT reset at London / NY session changes). Per bar: typical price tp = (h+l+c)/3 (h, l, c of the contract-roll back-adjusted frame core.prep returns, adj = 0 when the row has no roll change), weight w = bar volume v (1.0 if v <= 0), x0 = tp of the anchor bar; running sums S0 = sum w, S1 = sum w*(tp-x0), S2 = sum w*(tp-x0)^2 INCLUDING bar i; vw = x0 + S1/S0, var = S2/S0 - (S1/S0)^2, sd = sqrt(var) (population, volume weighted; 0 if var <= 0). The line is only defined once cnt >= 5 bars since the anchor (minb 5; NaN before). up = vw + 1.0*sd, dn = vw - 1.0*sd, ok = sd > 0. LONG condition cl_i = ok & close_i > up_i, SHORT cs_i = ok & close_i < dn_i (strict, close of the bar itself, bands include the bar itself); core.edge: signal on the first bar where the condition becomes true (not true on bar i-1; both true on one bar is impossible; the previous-bar test uses the previous bar's own condition, not the previous bar's band). part == 1 bars (the unfinished last bar of a session or contract) never signal; bar 0 never signals. Side as emitted: above the upper band = +1 WITH the move; the cell is `_WITH`.
- NOTE on roll adjustment: core.prep takes `iid` from the frame, or, when the frame lacks it, from the STORED row of the same name matched on (sess_id, bidx) (loader.add_extras). The corrected rows carry no iid, so on rebuilt dates the contract id comes from the stored row at the same (sess_id, bidx); the adjustment only shifts prices before a roll bar by the roll gap and leaves the sign structure of the comparisons unchanged for bars after the last roll of a trading date. This is exactly how the tape list and the exact events were produced; a port that has one continuous contract does not need it.
#### Item B: B_supertrend (plain, len 10, width 3.0) and B_adx_di (di_cross, len 14, width 20) states as coded
```
# trig_trend_supertrend.state_fn, trend_common.vol (plain branch), ind.rma, ind.tr, ind.atr, ind.supertrend (verbatim)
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
- Supertrend: ATR = ind.atr(h,l,c,10) = ind.rma(tr, 10): TR with pc_0 = c_0; Wilder smoothing SEEDED WITH THE SMA OF THE FIRST 10 TRs at index 9 (NaN for bars 0-8), then y_i = (y_(i-1)*9 + TR_i)/10. Basis hl2 = (h+l)/2 of the bar; bu = hl2 + 3.0*ATR, bl = hl2 - 3.0*ATR. First valid bar: fu = bu, fl = bl, direction +1 if close >= hl2 else -1. Later: fu = bu if (bu < fu_prev or c_(i-1) > fu_prev) else fu_prev; fl = bl if (bl > fl_prev or c_(i-1) < fl_prev) else fl_prev; flip: trend +1 and c_i < fl -> -1; trend -1 and c_i > fu -> +1 (strict, close vs the UPDATED band of the same bar); state = direction after bar i (the flip bar already has the new direction); bars with NaN ATR have state 0. The filter bit 13 is state_i == +1 for a long, -1 for a short, read at the signal bar.
- Warm-up check (supertrend run only on K bars before the 60-bar window): K=100: all 60 states equal full-row = True; K=300: all 60 states equal full-row = True; K=1000: all 60 states equal full-row = True; K=3000: all 60 states equal full-row = True; K=10000: all 60 states equal full-row = True; K=30000: all 60 states equal full-row = True.
```
# th_grid/trig_trend_adx_di.py state_fn + ind.adx_di, cross_up, cross_dn, rma, tr, trend_common.hold (verbatim)
def state_fn(bars, params):
    b = iface.as_arrays(bars); adx, pdi, mdi = ind.adx_di(b["h"], b["l"], b["c"], int(params["len"])); t = float(params["width"])
    if params["variant"] == "di_cross":
        return tc.hold(ind.cross_up(pdi, mdi) & (adx >= t), ind.cross_dn(pdi, mdi) & (adx >= t))
    st = np.where(adx >= t, np.sign(pdi - mdi), 0).astype(np.int8); st[np.isnan(adx) | np.isnan(pdi) | np.isnan(mdi)] = 0; return st
def adx_di(h, l, c, n):
    up = np.diff(h, prepend=h[0]); dn = -np.diff(l, prepend=l[0])
    pdm = np.where((up > dn) & (up > 0), up, 0.0); mdm = np.where((dn > up) & (dn > 0), dn, 0.0)
    a = atr(h, l, c, n); ps = rma(pdm, n); ms = rma(mdm, n)
    pdi = 100 * ps / a; mdi = 100 * ms / a; dx = 100 * np.abs(pdi - mdi) / np.where(pdi + mdi > 0, pdi + mdi, np.nan)
    adx = np.full(len(c), np.nan); v = np.where(np.isnan(dx), 0, dx); first = np.flatnonzero(~np.isnan(dx))
    if len(first) >= n: adx[first[0]:] = rma(dx[first[0]:], n)
    return adx, pdi, mdi
def cross_up(a, b):
    p = np.r_[False, (a[:-1] <= b[:-1]) & ~np.isnan(a[:-1]) & ~np.isnan(b[:-1])]; return p & (a > b)
def cross_dn(a, b):
    p = np.r_[False, (a[:-1] >= b[:-1]) & ~np.isnan(a[:-1]) & ~np.isnan(b[:-1])]; return p & (a < b)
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
def hold(up, dn):
    o = np.zeros(len(up), np.int8); s = 0
    for i in range(len(up)):
        if up[i]: s = 1
        elif dn[i]: s = -1
        o[i] = s
    return o
```
- ADX/DI defaults variant di_cross, len 14, width 20: +DM = up-move when up > down-move and up > 0 (up = h_i - h_(i-1), down = l_(i-1) - l_i, first bar 0), -DM likewise; ATR14 = ind.atr (SMA-seeded Wilder rma, NaN for bars 0-12); +DM and -DM smoothed with the same rma(14); +DI = 100*sm(+DM)/ATR, -DI likewise; DX = 100*|+DI - -DI|/(+DI + -DI); ADX = rma(DX, 14) started at the first non-NaN DX. State: +1 set at the bar where +DI crosses UP through -DI (previous +DI <= -DI, now +DI > -DI) AND ADX >= 20 on that bar; -1 for the mirror cross; HELD until the next qualifying cross (a cross with ADX < 20 changes nothing); 0 until the first qualifying cross. Filter bit 17 is state_i == +1 long / -1 short. This cell requires BOTH bit 13 and bit 17 (name 'B_supertrend&B_adx_di'), plus bit 0 (session VWAP side) and bit 2 (EMA200 side): mask = 2^0 + 2^2 + 2^13 + 2^17 = 139269.
#### Item C: vol_500 volume-bar builder as coded (th_bars/kernels.py k_cum + build_month.py), on the corrected scale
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
- vol_500 = bars of at least 500 x s_vol CONTRACTS: the threshold is per TRADE-DATE (s_vol changes only at the 18:00 ET date roll); the closing print belongs to the closing bar (no split, a bar can exceed the threshold by one print), bar known at that print (known_ts = ts of the closing print); the bar restarts at every session (key = sess_id) or contract (iid) change and the unfinished bar at the change is emitted with part = 1 (never a signal bar). o/h/l/c = first/max/min/last print, vol = summed size, n = prints, dlt = sum(side x size). Tape fill = first print >= known_ts + 1 s + measured slip.
```
td | 20-row trailing median of daily volume (corrected table) | s_vol = median / R0 | threshold = 500 * s_vol contracts | observed row | observed
20261111 | 735327.0 | 1.204068 | 602.034 | bars 1058; part=1 bars 6 | volume per full bar min/median/max 603/603/642
20261112 | 712468.5 | 1.166639 | 583.319 | bars 1215; part=1 bars 6 | volume per full bar min/median/max 584/584/614
20261113 | 696728.0 | 1.140864 | 570.432 | bars 1409; part=1 bars 6 | volume per full bar min/median/max 571/571/613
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:00:04 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
#### Extended 60-bar vector (item 10): the same 60 bars ending at the last PASS signal bar
```
bar | close ts ET | sess_id | part | o | h | l | c | adj | v | tp | avwap vw | sd | up=vw+1.0sd | dn=vw-1.0sd | sd>0 | c>up | c<dn | edge_long | edge_short | base_signal | vw(F) session | ema200 | atr10(RMA) | st_line | st_dir | adx14 | +di | -di | adx_state | b0 vwap(L,S) | b2 ema200(L,S) | b13 supertrend(L,S) | b17 adx_di(L,S)
1126066 | 2026-11-12 18:46:02 | 202611130 | 0 | 28561.75 | 28573.00 | 28555.50 | 28563.50 | 0.00 | 571 | 28564.00 | 28514.07 | 48.789 | 28562.86 | 28465.28 | 1 | 1 | 0 | 0 | 0 | 0 | 28514.07 | 28414.83 | 23.326 | 28526.30 | 1 | 44.71 | 39.11 | 14.52 | -1 | L1S0 | L1S0 | L1S0 | L0S1
1126067 | 2026-11-12 18:47:32 | 202611130 | 0 | 28562.75 | 28564.75 | 28533.00 | 28536.75 | 0.00 | 573 | 28544.83 | 28515.70 | 47.980 | 28563.68 | 28467.72 | 1 | 0 | 0 | 0 | 0 | 0 | 28515.70 | 28416.04 | 24.168 | 28526.30 | 1 | 43.50 | 35.32 | 19.98 | -1 | L1S0 | L1S0 | L1S0 | L0S1
1126068 | 2026-11-12 18:50:10 | 202611130 | 0 | 28536.50 | 28541.75 | 28517.50 | 28517.50 | 0.00 | 574 | 28525.58 | 28516.19 | 46.809 | 28563.00 | 28469.38 | 1 | 0 | 0 | 0 | 0 | 0 | 28516.19 | 28417.05 | 24.176 | 28602.15 | -1 | 41.60 | 32.71 | 23.22 | -1 | L1S0 | L1S0 | L0S1 | L0S1
1126069 | 2026-11-12 18:53:07 | 202611130 | 0 | 28517.25 | 28528.25 | 28512.50 | 28521.00 | 0.00 | 571 | 28520.58 | 28516.40 | 45.692 | 28562.09 | 28470.71 | 1 | 0 | 0 | 0 | 0 | 0 | 28516.40 | 28418.09 | 23.334 | 28590.38 | -1 | 39.61 | 31.11 | 23.64 | -1 | L1S0 | L1S0 | L0S1 | L0S1
1126070 | 2026-11-12 18:54:33 | 202611130 | 0 | 28521.25 | 28552.00 | 28516.75 | 28551.25 | 0.00 | 571 | 28540.00 | 28517.47 | 44.911 | 28562.38 | 28472.56 | 1 | 0 | 0 | 0 | 0 | 0 | 28517.47 | 28419.41 | 24.525 | 28590.38 | -1 | 38.53 | 34.94 | 21.14 | -1 | L1S0 | L1S0 | L0S1 | L0S1
1126071 | 2026-11-12 18:59:06 | 202611130 | 0 | 28551.50 | 28551.50 | 28532.25 | 28545.50 | 0.00 | 571 | 28543.08 | 28518.59 | 44.234 | 28562.82 | 28474.35 | 1 | 0 | 0 | 0 | 0 | 0 | 28518.59 | 28420.67 | 23.998 | 28590.38 | -1 | 37.54 | 32.90 | 19.90 | -1 | L1S0 | L1S0 | L0S1 | L0S1
1126072 | 2026-11-12 19:00:47 | 202611130 | 0 | 28545.00 | 28568.50 | 28542.00 | 28563.00 | 0.00 | 572 | 28557.83 | 28520.22 | 44.007 | 28564.23 | 28476.22 | 1 | 0 | 0 | 0 | 0 | 0 | 28520.22 | 28422.08 | 24.248 | 28590.38 | -1 | 37.13 | 35.39 | 18.31 | -1 | L1S0 | L1S0 | L0S1 | L0S1
1126073 | 2026-11-12 19:03:00 | 202611130 | 0 | 28562.75 | 28579.75 | 28558.25 | 28569.75 | 0.00 | 571 | 28569.25 | 28522.18 | 44.175 | 28566.36 | 28478.01 | 1 | 1 | 0 | 1 | 0 | 1 | 28522.18 | 28423.55 | 23.973 | 28590.38 | -1 | 37.06 | 36.50 | 17.12 | -1 | L1S0 | L1S0 | L0S1 | L0S1
1126074 | 2026-11-12 19:05:43 | 202611130 | 0 | 28569.75 | 28586.75 | 28563.50 | 28586.25 | 0.00 | 572 | 28578.83 | 28524.36 | 44.667 | 28569.03 | 28479.70 | 1 | 1 | 0 | 0 | 0 | 0 | 28524.36 | 28425.17 | 23.901 | 28590.38 | -1 | 37.18 | 36.05 | 15.91 | -1 | L1S0 | L1S0 | L0S1 | L0S1
1126075 | 2026-11-12 19:07:00 | 202611130 | 0 | 28586.50 | 28588.50 | 28560.00 | 28579.75 | 0.00 | 573 | 28576.08 | 28526.28 | 44.907 | 28571.19 | 28481.38 | 1 | 1 | 0 | 0 | 0 | 0 | 28526.28 | 28426.71 | 24.361 | 28590.38 | -1 | 37.08 | 32.97 | 15.60 | -1 | L1S0 | L1S0 | L0S1 | L0S1
1126076 | 2026-11-12 19:11:06 | 202611130 | 0 | 28580.00 | 28586.50 | 28551.75 | 28563.50 | 0.00 | 571 | 28567.25 | 28527.75 | 44.749 | 28572.49 | 28483.00 | 1 | 0 | 0 | 0 | 0 | 0 | 28527.75 | 28428.07 | 25.400 | 28590.38 | -1 | 36.48 | 29.65 | 16.42 | -1 | L1S0 | L1S0 | L0S1 | L0S1
1126077 | 2026-11-12 19:15:19 | 202611130 | 0 | 28563.00 | 28591.25 | 28553.50 | 28589.75 | 0.00 | 571 | 28578.17 | 28529.48 | 44.923 | 28574.41 | 28484.56 | 1 | 1 | 0 | 1 | 0 | 1 | 28529.48 | 28429.68 | 26.635 | 28590.38 | -1 | 36.09 | 27.85 | 14.69 | -1 | L1S0 | L1S0 | L0S1 | L0S1
1126078 | 2026-11-12 19:17:35 | 202611130 | 0 | 28590.00 | 28593.00 | 28565.25 | 28567.25 | 0.00 | 571 | 28575.17 | 28531.00 | 44.922 | 28575.93 | 28486.08 | 1 | 0 | 0 | 0 | 0 | 0 | 28531.00 | 28431.05 | 26.746 | 28590.38 | -1 | 35.78 | 26.19 | 13.56 | -1 | L1S0 | L1S0 | L0S1 | L0S1
1126079 | 2026-11-12 19:20:23 | 202611130 | 0 | 28566.50 | 28572.25 | 28545.50 | 28545.50 | 0.00 | 571 | 28554.42 | 28531.76 | 44.386 | 28576.14 | 28487.37 | 1 | 0 | 0 | 0 | 0 | 0 | 28531.76 | 28432.19 | 26.747 | 28590.38 | -1 | 34.28 | 24.26 | 18.02 | -1 | L1S0 | L1S0 | L0S1 | L0S1
1126080 | 2026-11-12 19:23:58 | 202611130 | 0 | 28545.25 | 28549.00 | 28533.00 | 28543.25 | 0.00 | 571 | 28541.75 | 28532.07 | 43.722 | 28575.79 | 28488.35 | 1 | 0 | 0 | 0 | 0 | 0 | 28532.07 | 28433.29 | 25.672 | 28590.38 | -1 | 32.22 | 23.15 | 20.76 | -1 | L1S0 | L1S0 | L0S1 | L0S1
1126081 | 2026-11-12 19:27:22 | 202611130 | 0 | 28543.75 | 28545.25 | 28521.50 | 28523.00 | 0.00 | 571 | 28529.92 | 28532.01 | 43.056 | 28575.06 | 28488.95 | 1 | 0 | 0 | 0 | 0 | 0 | 28532.01 | 28434.19 | 25.480 | 28590.38 | -1 | 30.09 | 21.58 | 22.63 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126082 | 2026-11-12 19:29:57 | 202611130 | 0 | 28524.25 | 28527.50 | 28509.50 | 28510.00 | 0.00 | 571 | 28515.67 | 28531.53 | 42.508 | 28574.03 | 28489.02 | 1 | 0 | 0 | 0 | 0 | 0 | 28531.53 | 28434.94 | 24.732 | 28590.38 | -1 | 28.65 | 20.45 | 24.94 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126083 | 2026-11-12 19:33:41 | 202611130 | 0 | 28510.00 | 28524.00 | 28508.00 | 28514.25 | 0.00 | 571 | 28515.42 | 28531.07 | 41.983 | 28573.05 | 28489.08 | 1 | 0 | 0 | 0 | 0 | 0 | 28531.07 | 28435.73 | 23.859 | 28587.58 | -1 | 27.37 | 19.47 | 24.20 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126084 | 2026-11-12 19:35:56 | 202611130 | 0 | 28514.00 | 28517.50 | 28480.00 | 28481.50 | 0.00 | 571 | 28493.00 | 28530.01 | 41.866 | 28571.87 | 28488.14 | 1 | 0 | 1 | 0 | 1 | -1 | 28530.01 | 28436.18 | 25.223 | 28574.42 | -1 | 27.28 | 17.38 | 29.63 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126085 | 2026-11-12 19:38:13 | 202611130 | 0 | 28481.75 | 28491.50 | 28477.00 | 28480.75 | 0.00 | 571 | 28483.08 | 28528.74 | 41.991 | 28570.73 | 28486.75 | 1 | 0 | 1 | 0 | 0 | 0 | 28528.74 | 28436.63 | 24.150 | 28556.70 | -1 | 27.30 | 16.63 | 29.25 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126086 | 2026-11-12 19:43:07 | 202611130 | 0 | 28480.00 | 28483.50 | 28461.25 | 28461.25 | 0.00 | 572 | 28468.67 | 28527.16 | 42.537 | 28569.70 | 28484.62 | 1 | 0 | 1 | 0 | 0 | 0 | 28527.16 | 28436.87 | 23.960 | 28544.26 | -1 | 27.82 | 15.53 | 32.00 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126087 | 2026-11-12 19:46:02 | 202611130 | 0 | 28461.00 | 28482.00 | 28453.00 | 28482.00 | 0.00 | 571 | 28472.33 | 28525.75 | 42.873 | 28568.63 | 28482.88 | 1 | 0 | 1 | 0 | 0 | 0 | 28525.75 | 28437.32 | 24.464 | 28540.89 | -1 | 28.56 | 14.21 | 31.70 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126088 | 2026-11-12 19:49:56 | 202611130 | 0 | 28482.25 | 28490.25 | 28475.00 | 28487.25 | 0.00 | 571 | 28484.17 | 28524.71 | 42.829 | 28567.54 | 28481.89 | 1 | 0 | 0 | 0 | 0 | 0 | 28524.71 | 28437.82 | 23.543 | 28540.89 | -1 | 28.71 | 16.04 | 30.24 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126089 | 2026-11-12 19:54:59 | 202611130 | 0 | 28487.00 | 28493.75 | 28472.75 | 28490.50 | 0.00 | 571 | 28485.67 | 28523.76 | 42.730 | 28566.49 | 28481.03 | 1 | 0 | 0 | 0 | 0 | 0 | 28523.76 | 28438.34 | 23.289 | 28540.89 | -1 | 28.62 | 16.08 | 28.31 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126090 | 2026-11-12 19:59:54 | 202611130 | 0 | 28490.25 | 28503.75 | 28485.75 | 28499.00 | 0.00 | 571 | 28496.17 | 28523.11 | 42.427 | 28565.53 | 28480.68 | 1 | 0 | 0 | 0 | 0 | 0 | 28523.11 | 28438.95 | 22.760 | 28540.89 | -1 | 27.92 | 18.28 | 26.74 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126091 | 2026-11-12 20:03:18 | 202611130 | 0 | 28499.00 | 28502.00 | 28480.25 | 28480.25 | 0.00 | 571 | 28487.50 | 28522.28 | 42.273 | 28564.55 | 28480.01 | 1 | 0 | 0 | 0 | 0 | 0 | 28522.28 | 28439.36 | 22.659 | 28540.89 | -1 | 27.50 | 17.04 | 26.64 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126092 | 2026-11-12 20:05:09 | 202611130 | 0 | 28480.00 | 28486.00 | 28453.00 | 28472.25 | 0.00 | 574 | 28470.42 | 28521.09 | 42.500 | 28563.59 | 28478.60 | 1 | 0 | 1 | 0 | 1 | -1 | 28521.09 | 28439.69 | 23.693 | 28540.58 | -1 | 28.06 | 15.35 | 32.19 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126093 | 2026-11-12 20:07:13 | 202611130 | 0 | 28472.50 | 28475.75 | 28446.25 | 28470.50 | 0.00 | 571 | 28464.17 | 28519.83 | 42.854 | 28562.69 | 28476.98 | 1 | 0 | 1 | 0 | 0 | 0 | 28519.83 | 28439.99 | 24.274 | 28533.82 | -1 | 28.79 | 14.01 | 31.38 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126094 | 2026-11-12 20:10:33 | 202611130 | 0 | 28470.00 | 28488.50 | 28469.25 | 28486.75 | 0.00 | 571 | 28481.50 | 28519.00 | 42.753 | 28561.75 | 28476.25 | 1 | 0 | 0 | 0 | 0 | 0 | 28519.00 | 28440.46 | 23.771 | 28533.82 | -1 | 28.66 | 17.03 | 29.57 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126095 | 2026-11-12 20:12:21 | 202611130 | 0 | 28485.50 | 28507.00 | 28471.75 | 28472.25 | 0.00 | 571 | 28483.67 | 28518.25 | 42.602 | 28560.85 | 28475.64 | 1 | 0 | 1 | 0 | 1 | -1 | 28518.25 | 28440.77 | 24.919 | 28533.82 | -1 | 27.50 | 20.65 | 26.54 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126096 | 2026-11-12 20:15:14 | 202611130 | 0 | 28473.00 | 28517.50 | 28469.75 | 28510.75 | 0.00 | 571 | 28499.33 | 28517.85 | 42.243 | 28560.10 | 28475.61 | 1 | 0 | 0 | 0 | 0 | 0 | 28517.85 | 28441.47 | 27.202 | 28533.82 | -1 | 25.91 | 20.83 | 23.10 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126097 | 2026-11-12 20:17:30 | 202611130 | 0 | 28510.00 | 28540.00 | 28508.75 | 28532.75 | 0.00 | 571 | 28527.17 | 28518.04 | 41.830 | 28559.87 | 28476.21 | 1 | 0 | 0 | 0 | 0 | 0 | 28518.04 | 28442.38 | 27.607 | 28533.82 | -1 | 24.67 | 25.12 | 21.16 | 1 | L1S0 | L1S0 | L0S1 | L1S0
1126098 | 2026-11-12 20:20:12 | 202611130 | 0 | 28532.75 | 28546.50 | 28509.75 | 28546.50 | 0.00 | 572 | 28534.25 | 28518.37 | 41.472 | 28559.84 | 28476.90 | 1 | 0 | 0 | 0 | 0 | 0 | 28518.37 | 28443.41 | 28.521 | 28442.56 | 1 | 23.77 | 24.41 | 19.13 | 1 | L1S0 | L1S0 | L1S0 | L1S0
1126099 | 2026-11-12 20:22:42 | 202611130 | 0 | 28546.75 | 28564.50 | 28545.00 | 28560.75 | 0.00 | 571 | 28556.75 | 28519.12 | 41.407 | 28560.53 | 28477.71 | 1 | 1 | 0 | 1 | 0 | 1 | 28519.12 | 28444.58 | 27.619 | 28471.89 | 1 | 23.59 | 27.94 | 18.13 | 1 | L1S0 | L1S0 | L1S0 | L1S0
1126100 | 2026-11-12 20:25:30 | 202611130 | 0 | 28560.25 | 28572.00 | 28545.00 | 28545.00 | 0.00 | 571 | 28554.00 | 28519.79 | 41.285 | 28561.08 | 28478.50 | 1 | 0 | 0 | 0 | 0 | 0 | 28519.79 | 28445.58 | 27.557 | 28475.83 | 1 | 23.68 | 27.92 | 16.83 | 1 | L1S0 | L1S0 | L1S0 | L1S0
1126101 | 2026-11-12 20:29:26 | 202611130 | 0 | 28544.75 | 28554.75 | 28537.00 | 28544.25 | 0.00 | 571 | 28545.33 | 28520.27 | 41.042 | 28561.31 | 28479.23 | 1 | 0 | 0 | 0 | 0 | 0 | 28520.27 | 28446.56 | 26.577 | 28475.83 | 1 | 23.32 | 26.57 | 18.20 | 1 | L1S0 | L1S0 | L1S0 | L1S0
1126102 | 2026-11-12 20:31:30 | 202611130 | 0 | 28544.00 | 28568.25 | 28529.25 | 28559.50 | 0.00 | 571 | 28552.33 | 28520.86 | 40.889 | 28561.75 | 28479.98 | 1 | 0 | 0 | 0 | 0 | 0 | 28520.86 | 28447.69 | 27.819 | 28475.83 | 1 | 23.47 | 27.40 | 16.33 | 1 | L1S0 | L1S0 | L1S0 | L1S0
1126103 | 2026-11-12 20:35:47 | 202611130 | 0 | 28560.75 | 28565.00 | 28532.25 | 28542.00 | 0.00 | 571 | 28546.42 | 28521.33 | 40.659 | 28561.99 | 28480.67 | 1 | 0 | 0 | 0 | 0 | 0 | 28521.33 | 28448.62 | 28.312 | 28475.83 | 1 | 23.60 | 25.07 | 14.94 | 1 | L1S0 | L1S0 | L1S0 | L1S0
1126104 | 2026-11-12 20:39:59 | 202611130 | 0 | 28543.50 | 28570.00 | 28543.50 | 28556.50 | 0.00 | 571 | 28556.67 | 28521.96 | 40.566 | 28562.53 | 28481.39 | 1 | 0 | 0 | 0 | 0 | 0 | 28521.96 | 28449.70 | 28.281 | 28475.83 | 1 | 23.90 | 24.54 | 13.85 | 1 | L1S0 | L1S0 | L1S0 | L1S0
1126105 | 2026-11-12 20:45:29 | 202611130 | 0 | 28557.50 | 28558.25 | 28537.25 | 28549.00 | 0.00 | 571 | 28548.17 | 28522.42 | 40.355 | 28562.77 | 28482.06 | 1 | 0 | 0 | 0 | 0 | 0 | 28522.42 | 28450.69 | 27.553 | 28475.83 | 1 | 23.79 | 23.18 | 14.73 | 1 | L1S0 | L1S0 | L1S0 | L1S0
1126106 | 2026-11-12 20:49:46 | 202611130 | 0 | 28548.75 | 28565.00 | 28548.50 | 28555.50 | 0.00 | 571 | 28556.33 | 28523.00 | 40.249 | 28563.25 | 28482.76 | 1 | 0 | 0 | 0 | 0 | 0 | 28523.00 | 28451.73 | 26.447 | 28477.41 | 1 | 23.95 | 23.98 | 14.07 | 1 | L1S0 | L1S0 | L1S0 | L1S0
1126107 | 2026-11-12 20:54:01 | 202611130 | 0 | 28556.25 | 28573.25 | 28555.50 | 28566.00 | 0.00 | 571 | 28564.92 | 28523.71 | 40.271 | 28563.99 | 28483.44 | 1 | 1 | 0 | 1 | 0 | 1 | 28523.71 | 28452.87 | 25.578 | 28487.64 | 1 | 24.41 | 25.09 | 13.38 | 1 | L1S0 | L1S0 | L1S0 | L1S0
1126108 | 2026-11-12 21:01:18 | 202611130 | 0 | 28565.00 | 28573.75 | 28559.50 | 28573.50 | 0.00 | 571 | 28568.92 | 28524.47 | 40.351 | 28564.82 | 28484.12 | 1 | 1 | 0 | 0 | 0 | 0 | 28524.47 | 28454.07 | 24.445 | 28493.29 | 1 | 24.86 | 24.20 | 12.83 | 1 | L1S0 | L1S0 | L1S0 | L1S0
1126109 | 2026-11-12 21:05:08 | 202611130 | 0 | 28574.50 | 28582.25 | 28564.75 | 28567.75 | 0.00 | 574 | 28571.58 | 28525.24 | 40.464 | 28565.71 | 28484.78 | 1 | 1 | 0 | 0 | 0 | 0 | 28525.24 | 28455.20 | 23.750 | 28502.25 | 1 | 25.61 | 25.45 | 12.17 | 1 | L1S0 | L1S0 | L1S0 | L1S0
1126110 | 2026-11-12 21:08:47 | 202611130 | 0 | 28567.75 | 28569.50 | 28546.75 | 28546.75 | 0.00 | 571 | 28554.33 | 28525.71 | 40.304 | 28566.02 | 28485.41 | 1 | 0 | 0 | 0 | 0 | 0 | 28525.71 | 28456.11 | 23.650 | 28502.25 | 1 | 25.03 | 23.75 | 16.66 | 1 | L1S0 | L1S0 | L1S0 | L1S0
1126111 | 2026-11-12 21:11:43 | 202611130 | 0 | 28546.50 | 28567.75 | 28542.25 | 28550.00 | 0.00 | 571 | 28553.33 | 28526.15 | 40.132 | 28566.28 | 28486.02 | 1 | 0 | 0 | 0 | 0 | 0 | 28526.15 | 28457.04 | 23.835 | 28502.25 | 1 | 24.21 | 21.97 | 16.74 | 1 | L1S0 | L1S0 | L1S0 | L1S0
1126112 | 2026-11-12 21:14:40 | 202611130 | 0 | 28548.50 | 28563.75 | 28532.00 | 28533.75 | 0.00 | 571 | 28543.17 | 28526.42 | 39.873 | 28566.29 | 28486.54 | 1 | 0 | 0 | 0 | 0 | 0 | 28526.42 | 28457.81 | 24.627 | 28502.25 | 1 | 22.82 | 19.96 | 18.15 | 1 | L1S0 | L1S0 | L1S0 | L1S0
1126113 | 2026-11-12 21:16:09 | 202611130 | 0 | 28532.75 | 28535.00 | 28501.25 | 28506.75 | 0.00 | 571 | 28514.33 | 28526.23 | 39.593 | 28565.82 | 28486.64 | 1 | 0 | 0 | 0 | 0 | 0 | 28526.23 | 28458.29 | 25.539 | 28502.25 | 1 | 22.34 | 18.08 | 25.06 | -1 | L0S1 | L1S0 | L1S0 | L0S1
1126114 | 2026-11-12 21:21:14 | 202611130 | 0 | 28507.00 | 28523.50 | 28507.00 | 28523.25 | 0.00 | 571 | 28517.92 | 28526.10 | 39.305 | 28565.41 | 28486.80 | 1 | 0 | 0 | 0 | 0 | 0 | 28526.10 | 28458.94 | 24.660 | 28502.25 | 1 | 21.90 | 17.21 | 23.85 | -1 | L0S1 | L1S0 | L1S0 | L0S1
1126115 | 2026-11-12 21:25:14 | 202611130 | 0 | 28523.50 | 28529.25 | 28495.00 | 28495.00 | 0.00 | 571 | 28506.42 | 28525.81 | 39.084 | 28564.89 | 28486.73 | 1 | 0 | 0 | 0 | 0 | 0 | 28525.81 | 28459.30 | 25.619 | 28588.98 | -1 | 21.99 | 15.56 | 24.92 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126116 | 2026-11-12 21:28:00 | 202611130 | 0 | 28495.50 | 28508.00 | 28484.25 | 28507.75 | 0.00 | 571 | 28500.00 | 28525.43 | 38.920 | 28564.35 | 28486.51 | 1 | 0 | 0 | 0 | 0 | 0 | 28525.43 | 28459.78 | 25.432 | 28572.42 | -1 | 22.48 | 14.52 | 26.28 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126117 | 2026-11-12 21:30:34 | 202611130 | 0 | 28508.00 | 28540.25 | 28507.75 | 28525.75 | 0.00 | 571 | 28524.58 | 28525.42 | 38.637 | 28564.06 | 28486.78 | 1 | 0 | 0 | 0 | 0 | 0 | 28525.42 | 28460.44 | 26.139 | 28572.42 | -1 | 21.16 | 22.11 | 23.93 | -1 | L1S0 | L1S0 | L0S1 | L0S1
1126118 | 2026-11-12 21:35:01 | 202611130 | 0 | 28527.75 | 28548.00 | 28527.25 | 28533.75 | 0.00 | 571 | 28536.33 | 28525.57 | 38.382 | 28563.96 | 28487.19 | 1 | 0 | 0 | 0 | 0 | 0 | 28525.57 | 28461.17 | 25.750 | 28572.42 | -1 | 19.72 | 22.90 | 22.44 | -1 | L1S0 | L1S0 | L0S1 | L0S1
1126119 | 2026-11-12 21:42:07 | 202611130 | 0 | 28533.50 | 28539.25 | 28516.50 | 28520.25 | 0.00 | 571 | 28525.33 | 28525.57 | 38.111 | 28563.68 | 28487.46 | 1 | 0 | 0 | 0 | 0 | 0 | 28525.57 | 28461.75 | 25.450 | 28572.42 | -1 | 18.72 | 21.43 | 24.03 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126120 | 2026-11-12 21:45:56 | 202611130 | 0 | 28520.25 | 28529.50 | 28490.50 | 28508.25 | 0.00 | 571 | 28509.42 | 28525.35 | 37.893 | 28563.24 | 28487.45 | 1 | 0 | 0 | 0 | 0 | 0 | 28525.35 | 28462.22 | 26.805 | 28572.42 | -1 | 18.78 | 19.17 | 28.52 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126121 | 2026-11-12 21:51:58 | 202611130 | 0 | 28507.50 | 28511.75 | 28477.00 | 28477.50 | 0.00 | 571 | 28488.75 | 28524.85 | 37.872 | 28562.72 | 28486.97 | 1 | 0 | 1 | 0 | 1 | -1 | 28524.85 | 28462.37 | 27.600 | 28572.42 | -1 | 19.28 | 17.41 | 29.47 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126122 | 2026-11-12 21:55:00 | 202611130 | 0 | 28475.25 | 28486.50 | 28460.75 | 28475.75 | 0.00 | 571 | 28474.33 | 28524.16 | 38.064 | 28562.23 | 28486.10 | 1 | 0 | 1 | 0 | 0 | 0 | 28524.16 | 28462.50 | 27.415 | 28555.87 | -1 | 20.21 | 16.22 | 31.77 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126123 | 2026-11-12 22:00:42 | 202611130 | 0 | 28474.50 | 28504.00 | 28474.00 | 28504.00 | 0.00 | 572 | 28494.00 | 28523.76 | 37.968 | 28561.73 | 28485.79 | 1 | 0 | 0 | 0 | 0 | 0 | 28523.76 | 28462.91 | 27.673 | 28555.87 | -1 | 20.19 | 19.55 | 29.26 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126124 | 2026-11-12 22:07:34 | 202611130 | 0 | 28504.25 | 28510.75 | 28489.75 | 28492.00 | 0.00 | 572 | 28497.50 | 28523.41 | 37.835 | 28561.25 | 28485.58 | 1 | 0 | 0 | 0 | 0 | 0 | 28523.41 | 28463.20 | 27.006 | 28555.87 | -1 | 19.85 | 20.25 | 27.62 | -1 | L0S1 | L1S0 | L0S1 | L0S1
1126125 | 2026-11-12 22:10:58 | 202611130 | 0 | 28492.00 | 28492.75 | 28456.25 | 28456.25 | 0.00 | 572 | 28468.42 | 28522.70 | 38.102 | 28560.80 | 28484.60 | 1 | 0 | 1 | 0 | 1 | -1 | 28522.70 | 28463.14 | 27.955 | 28555.87 | -1 | 20.54 | 18.33 | 33.72 | -1 | L0S1 | L0S1 | L0S1 | L0S1
```


## SPEC 1732Z (RDO15; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Bar row of this page: built on the stored W-BAR rule (MBO T records, the closing record stays in the bar) with the CORRECTED scale (stats_day rebuilt by EX_SCALEFIX; larger-UTC-piece rule; scale per trading date from the 20 prior table rows). NOT the D8 run-merged print rule: boundaries of volume/session-volume bars can differ by up to one print from a run-merged builder; a boundary-sensitivity test of this cell follows in a separate LEAD NOTE. Reproduced locally: the 60 bars of this page's vector match bar for bar (time, O, H, L, C) with a rebuild from the trade store + MBO-filled hole days.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261110, 20261113] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `vol_500`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s30_T0_cd5`: target 120 pt, stop 30 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261110: 8 eligible Asia signals listed (the date has 28 base signals in all sessions; the other 20 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | B_supertrend (value) | B_adx_di (value) | ALL | TAKEN
2026-11-09 18:31:51 | 90249 | E | -1 | -1 | PASS c28019.00<vw28053.68 | PASS c28019.00 ema200 28030.11 | BLOCK state+1 | BLOCK state+1 | BLOCK | -
2026-11-09 19:01:44 | 90254 | E | +1 | +1 | PASS c28075.25>vw28054.60 | PASS c28075.25 ema200 28031.52 | PASS state+1 | PASS state+1 | PASS | TAKEN
2026-11-09 19:31:57 | 90262 | E | -1 | -1 | PASS c28030.50<vw28061.39 | PASS c28030.50 ema200 28034.18 | BLOCK state+1 | PASS state-1 | BLOCK | -
2026-11-09 20:05:43 | 90274 | E | -1 | -1 | PASS c28005.50<vw28040.41 | PASS c28005.50 ema200 28031.16 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-09 20:11:01 | 90277 | E | -1 | -1 | PASS c27983.75<vw28036.42 | PASS c27983.75 ema200 28030.06 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-09 20:26:44 | 90284 | E | -1 | -1 | PASS c27985.75<vw28027.60 | PASS c27985.75 ema200 28027.20 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-09 21:02:00 | 90293 | E | -1 | -1 | PASS c27984.75<vw28022.19 | PASS c27984.75 ema200 28024.82 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-09 22:01:27 | 90304 | E | -1 | -1 | PASS c27978.25<vw28019.98 | PASS c27978.25 ema200 28023.22 | PASS state-1 | BLOCK state+1 | BLOCK | -
```
##### trading date 20261113: 10 eligible Asia signals listed (the date has 25 base signals in all sessions; the other 15 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | B_supertrend (value) | B_adx_di (value) | ALL | TAKEN
2026-11-12 18:28:41 | 93652 | E | +1 | +1 | PASS c28483.25>vw28462.65 | PASS c28483.25 ema200 28399.17 | PASS state+1 | BLOCK state-1 | BLOCK | -
2026-11-12 19:03:00 | 93670 | E | +1 | +1 | PASS c28569.75>vw28522.18 | PASS c28569.75 ema200 28423.55 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-12 19:15:19 | 93674 | E | +1 | +1 | PASS c28589.75>vw28529.48 | PASS c28589.75 ema200 28429.68 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-12 19:35:56 | 93681 | E | -1 | -1 | PASS c28481.50<vw28530.01 | BLOCK c28481.50 ema200 28436.18 | PASS state-1 | PASS state-1 | BLOCK | -
2026-11-12 20:05:09 | 93689 | E | -1 | -1 | PASS c28472.25<vw28521.09 | BLOCK c28472.25 ema200 28439.69 | PASS state-1 | PASS state-1 | BLOCK | -
2026-11-12 20:12:21 | 93692 | E | -1 | -1 | PASS c28472.25<vw28518.25 | BLOCK c28472.25 ema200 28440.77 | PASS state-1 | PASS state-1 | BLOCK | -
2026-11-12 20:22:42 | 93696 | E | +1 | +1 | PASS c28560.75>vw28519.12 | PASS c28560.75 ema200 28444.58 | PASS state+1 | PASS state+1 | PASS | TAKEN
2026-11-12 20:54:01 | 93704 | E | +1 | +1 | PASS c28566.00>vw28523.71 | PASS c28566.00 ema200 28452.87 | PASS state+1 | PASS state+1 | PASS | TAKEN
2026-11-12 21:51:58 | 93718 | E | -1 | -1 | PASS c28477.50<vw28524.85 | BLOCK c28477.50 ema200 28462.37 | PASS state-1 | PASS state-1 | BLOCK | -
2026-11-12 22:10:58 | 93722 | E | -1 | -1 | PASS c28456.25<vw28522.70 | PASS c28456.25 ema200 28463.14 | PASS state-1 | PASS state-1 | PASS | TAKEN
```



## EX-PACKS 19:39Z 1938Z: EXACT-SPLIT BUILDER for vol_500 (EX_RM.md finding A; volume-clock rows are exact-split from now on) - the rule in code form
This page's older vectors above are on the STORED rule (the crossing print stays whole in the closing bar). The relay codes the exact-split rule below; the SPEC table at the end of this section is on EXACT-SPLIT run-merged (xR) rows rebuilt locally. For vol_500: threshold per print = 500 x s_vol(td) contracts, s_vol = median of the prior 20 corrected stats_day volumes (> 0, >= 5) / R0 vol (610,702), per trading date; N_eff = ceil(threshold).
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


## SPEC 1732Z (RDO15-exact-split; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). SECOND DATE FORMAT: dates 2026-11-06 and 2026-11-10, rows = EXACT-SPLIT (xR).

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `vol_500`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s30_T0_cd5`: target 120 pt, stop 30 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 10 eligible Asia signals listed (the date has 48 base signals in all sessions; the other 38 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | B_supertrend (value) | B_adx_di (value) | ALL | TAKEN
2026-11-05 18:09:14 | 87545 | E | -1 | -1 | PASS c26582.25<vw26638.55 | PASS c26582.25 ema200 26733.70 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-05 18:17:40 | 87554 | E | -1 | -1 | PASS c26487.75<vw26579.02 | PASS c26487.75 ema200 26715.93 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-05 18:26:15 | 87566 | E | +1 | +1 | PASS c26619.75>vw26532.17 | BLOCK c26619.75 ema200 26688.75 | PASS state+1 | PASS state+1 | BLOCK | -
2026-11-05 18:59:53 | 87586 | E | +1 | +1 | PASS c26624.50>vw26545.11 | BLOCK c26624.50 ema200 26666.07 | PASS state+1 | PASS state+1 | BLOCK | -
2026-11-05 20:00:35 | 87637 | E | +1 | +1 | PASS c26872.50>vw26697.72 | PASS c26872.50 ema200 26740.77 | PASS state+1 | BLOCK state-1 | BLOCK | -
2026-11-05 20:03:52 | 87639 | E | +1 | +1 | PASS c26868.25>vw26701.16 | PASS c26868.25 ema200 26743.24 | PASS state+1 | BLOCK state-1 | BLOCK | -
2026-11-05 20:05:36 | 87641 | E | +1 | +1 | PASS c26908.50>vw26704.30 | PASS c26908.50 ema200 26745.75 | BLOCK state-1 | BLOCK state-1 | BLOCK | -
2026-11-05 20:31:19 | 87660 | E | +1 | +1 | PASS c26916.00>vw26736.82 | PASS c26916.00 ema200 26774.47 | PASS state+1 | BLOCK state-1 | BLOCK | -
2026-11-05 20:39:50 | 87664 | E | +1 | +1 | PASS c26918.50>vw26742.90 | PASS c26918.50 ema200 26780.42 | PASS state+1 | BLOCK state-1 | BLOCK | -
2026-11-05 20:47:21 | 87667 | E | +1 | +1 | PASS c26940.00>vw26746.69 | PASS c26940.00 ema200 26784.31 | PASS state+1 | BLOCK state-1 | BLOCK | -
```
##### trading date 20261110: 9 eligible Asia signals listed (the date has 30 base signals in all sessions; the other 21 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | B_supertrend (value) | B_adx_di (value) | ALL | TAKEN
2026-11-09 18:31:51 | 90421 | E | -1 | -1 | PASS c28019.00<vw28053.68 | PASS c28019.00 ema200 28029.62 | BLOCK state+1 | PASS state-1 | BLOCK | -
2026-11-09 19:01:44 | 90426 | E | +1 | +1 | PASS c28075.00>vw28054.53 | PASS c28075.00 ema200 28031.03 | PASS state+1 | BLOCK state-1 | BLOCK | -
2026-11-09 19:31:53 | 90434 | E | -1 | -1 | PASS c28033.00<vw28061.47 | PASS c28033.00 ema200 28033.79 | BLOCK state+1 | PASS state-1 | BLOCK | -
2026-11-09 20:05:42 | 90446 | E | -1 | -1 | PASS c28003.00<vw28040.47 | PASS c28003.00 ema200 28030.81 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-09 20:11:01 | 90449 | E | -1 | -1 | PASS c27986.25<vw28036.63 | PASS c27986.25 ema200 28029.80 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-09 20:26:38 | 90456 | E | -1 | -1 | PASS c27989.25<vw28027.82 | PASS c27989.25 ema200 28026.99 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-09 20:35:06 | 90459 | E | -1 | -1 | PASS c27983.50<vw28025.21 | PASS c27983.50 ema200 28025.91 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-09 22:01:14 | 90476 | E | -1 | -1 | PASS c27981.75<vw28020.37 | PASS c27981.75 ema200 28023.15 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-09 23:26:03 | 90498 | E | -1 | -1 | PASS c27935.50<vw27994.21 | PASS c27935.50 ema200 28003.09 | PASS state-1 | BLOCK state+1 | BLOCK | -
```

