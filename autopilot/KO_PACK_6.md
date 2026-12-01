# KO_PACK_6: BOTH1: 4-minute TIME bars, Bollinger band WALK (3 closes outside) both sides + PSAR and ADX/DI state agree, wide 120 / 30, no time exit (EX-PACKS, 2026-12-01; research only, nothing on live/execution servers)

Status: CANDIDATE from the knock-out programme (KNOCKOUT_BOTH_SIDED_ASIA.md, exact-engine table row 1 of 30): chosen on P0 (2026-05-13..11-13) from the Asia ladder population, passes net > 0 and >= 60% of P0 net per session in P1 and P2, long share 35-65% in P0-P2; exact engine all five periods positive: YES; both worst NQ quarters positive: NO (Aug-Oct 2023 -2,113 and Jan-Mar 2025 -8,368 on the exact engine). Weak spots: P3 (+2,346 on DD 13,957) and P4 (+5,751 on DD 8,285) are thin on the exact engine and both worst NQ quarters are negative; the best P0 exact R/DD of the 30 (7.2). Time-built row. Selected after seeing all periods; not yet a build decision. Coding order set by the relay: KO_PACK_1, KO_PACK_3, then this pack.

## Exact-engine record (set TL3_HF_BOTH1_tm240, 1 lot, book MF1, fee $4.84/trade; exact runs end 2026-10-30) beside the tape estimator (this page's own run, to 2026-11-13)
| period | exact net $ / max DD $ / R/DD | tape trades | tape net $ | tape max DD $ | tape R/DD | tape longs net $ | tape shorts net $ |
|---|---|---|---|---|---|---|---|
| P0 | 42,031 / 5,847 / 7.2 | 253 | 39,203 | 9,867 | 3.97 | 18,049 | 21,154 |
| P1 | 24,139 / 12,690 / 1.9 | 188 | 27,359 | 16,005 | 1.71 | 7,845 | 19,514 |
| P2 | 10,267 / 7,455 / 1.4 | 173 | 25,774 | 6,459 | 3.99 | 15,372 | 10,401 |
| P3 | 2,346 / 13,957 / 0.2 | 172 | 4,393 | 14,505 | 0.3 | 1,987 | 2,406 |
| P4 | 5,751 / 8,285 / 0.7 | 166 | 3,137 | 9,101 | 0.34 | 6,791 | -3,654 |

Exact P0 longs / shorts net $: 18,233 / 23,798; worst NQ quarters (net $ of the cell): Aug-Oct 2023 -2,113, Jan-Mar 2025 -8,368; exact/tape ratio P0, P1, P2: 1.07, 0.88, 0.40. Periods: P0 2026-05-13..11-13, P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12.

## Definitions
Cell: row `tm240`, base `LAD_bands_bollinger_walk_25825_both_WITH`, filter set `B_psar&B_adx_di`, bracket `e_t120_s30_T0_cd5`.

## Bar row (own epoch-aligned time bars, th_swap/tbars.py + mk_tbars.py, stored /mnt/l2/l2vast/_major_sw/tbars/tm240/<YYYYMM>.parquet; columns o,h,l,c,v,dlt,t_close,sess_id; part = 0 for all bars)
* tm240: 240-second bars on the UTC epoch grid, known at the nominal end or the first print of the next bar if later; builder code in KO_PACK_4.

## Triggers (grid registry modules, code/th_grid/<module>.py, signal_fn(bars, params) -> (side, bar_idx, sig_ts); edge events, evaluated on bar i with bars <= i)
* base_25825: trig_bands_bollinger | walk | {"n": 30, "k": 1.5, "N": 3} | mode both.
## Filters (code/hf/hf_stack.build_words; all read AT THE SIGNAL BAR i close, causal, on the row's continuous bar series; long needs the condition true, short needs its mirror)
* B_psar: trig_trend_psar.state_fn (DEFAULTS flip, af0 .02, step .02, max .2): state_i == +1 for long, -1 for short.
* B_adx_di: trig_trend_adx_di.state_fn (DEFAULTS di_cross, len 14, width 20): state_i == +1 long / -1 short. No EMA, vr, vwap filter.
## Tape-blocked signal rule and bracket (code/hf/hf_core.py walk_multi + block_acc, identical to gcore2.walk1 on 2,400 test trades)
* entry: market order stamped known_ts + 1 s, filled at the first print at/after it + measured slip (autopilot/BAR_SLIPPAGE_TABLE.csv, 2 lots, session x bar family: price rows 'rng', activity rows 'vol'); one position at a time per cell; a signal is skipped while a trade is open or within the cooldown: cd1 = no new entry on the bar in which the exit happened (entry bar index must exceed the exit bar), cd5 = 5 bars after the exit's bar; cap none.
* bracket: stop = first print at or through the stop level, exit print minus/plus 1 tick; target = first print one tick THROUGH the target level, exit at the level; T0 = no time exit, every trade flat at the session end (Asia 02:00 ET) at the last print -/+ 1 tick (bell); T<m> = time exit m minutes after the fill, first print after it.
* fee $4.84 per lot round trip (0.242 pt); points x $20.
* NOTE: in the exact engine the same events are injected through th_majorf/mf_inject (uw_inject style, native stop/target bracket, engine fills): the engine blocks while a position is open and applies its gates (taken ~60% of tape signals in the RV template).

## VECTORS (generated from the stored bar row + tape by code/hf/ko_pack.py on the tape-estimator trade list of this page's own run; the module state functions and filter bits are the ones the stacked run used)
### Trigger as coded
- module `th_grid/trig_bands_bollinger.py`, `signal_fn(b, par)`, par = {"n": 30, "k": 1.5, "N": 3} with variant = `walk`, mode `both`, side convention of this cell: WITH (as the module emits); base tag `LAD_bands_bollinger_walk_25825_both_WITH`
- module docstring:
```

```
- row `tm240`: 319521 bars
### Filters (mask M = 196608 binary 0b110000000000000000; a signal passes iff (word & M) == M; word = WL for long, WS for short)
- bit 16: second trigger state trig_trend_psar: module.state_fn(b, DEFAULTS) == +1 long / -1 short; DEFAULTS={"variant": "flip", "af0": 0.02, "step": 0.02, "max": 0.2}
- bit 17: second trigger state trig_trend_adx_di: module.state_fn(b, DEFAULTS) == +1 long / -1 short; DEFAULTS={"variant": "di_cross", "len": 14, "width": 20}
- state is read at the SIGNAL BAR itself (index bar_idx = the bar whose closing print revealed the signal, known_ts); no look-ahead beyond that bar; part bars: only bars with part_ok & sess_ok & session code 0 (Asia) are eligible.
### Bracket / trade control (cell `e_t120_s30_T0_cd5`)
- family e: target 120 pt, stop 30 pt, time exit 0 min (0 = none, session end 02:00 ET flat), cooldown 5 completed bars after an exit, one position at a time, 1 lot; entry = first print >= known_ts + 1 s + measured slip (hf_core walk), stop fills at the first print at/through the level, target needs a print 1 tick THROUGH (HF_TGT_OFF=1); fee $4.84 per lot.
### Counts
- signals of the base trigger in Asia eligible bars: 4079; PASS the filter mask: 2545; trades in the tape list: 1241
### Last 30 PASSING signals, then the last 30 BLOCKED signals (state of each required condition; TAKEN = a trade exists in the tape list for that bar, else cooldown / open position / session rule)
```
2026-10-26 21:32:00 bar 316033 side -1 o/h/l/c 29496.50/29515.00/29493.25/29493.50 dlt 71 vw 29518.62 ema100 29492.40 ema200 29431.49 ema500 29337.32 atr14 27.496 atr800 29.495 vr800 0.932 | b16=ok b17=ok | PASS TAKEN
2026-10-26 22:12:02 bar 316043 side -1 o/h/l/c 29476.25/29483.00/29466.50/29473.00 dlt -26 vw 29516.63 ema100 29494.68 ema200 29438.53 ema500 29343.93 atr14 27.778 atr800 29.481 vr800 0.942 | b16=ok b17=ok | PASS TAKEN
2026-10-26 23:04:00 bar 316056 side -1 o/h/l/c 29426.50/29444.50/29417.25/29427.75 dlt 68 vw 29507.45 ema100 29486.42 ema200 29441.07 ema500 29349.80 atr14 26.103 atr800 29.410 vr800 0.888 | b16=ok b17=ok | PASS -
2026-10-27 00:48:00 bar 316082 side -1 o/h/l/c 29394.75/29401.50/29382.50/29400.25 dlt -2 vw 29491.16 ema100 29462.83 ema200 29438.23 ema500 29357.61 atr14 18.109 atr800 29.024 vr800 0.624 | b16=ok b17=ok | PASS -
2026-10-27 01:28:00 bar 316092 side -1 o/h/l/c 29388.50/29392.00/29379.75/29383.25 dlt -18 vw 29486.90 ema100 29453.05 ema200 29435.46 ema500 29359.63 atr14 16.932 atr800 28.863 vr800 0.587 | b16=ok b17=ok | PASS -
2026-10-28 01:08:01 bar 316432 side -1 o/h/l/c 29891.00/29898.00/29884.00/29887.50 dlt 19 vw 29864.42 ema100 29870.67 ema200 29807.64 ema500 29649.53 atr14 14.331 atr800 26.664 vr800 0.537 | b16=ok b17=ok | PASS TAKEN
2026-10-28 21:44:02 bar 316726 side -1 o/h/l/c 29638.75/29646.50/29620.00/29627.50 dlt -150 vw 29688.70 ema100 29744.60 ema200 29790.52 ema500 29773.22 atr14 34.359 atr800 28.240 vr800 1.217 | b16=ok b17=ok | PASS TAKEN
2026-10-29 00:28:00 bar 316767 side +1 o/h/l/c 29600.50/29619.00/29599.50/29605.25 dlt 65 vw 29636.78 ema100 29638.62 ema200 29710.85 ema500 29739.88 atr14 24.466 atr800 28.140 vr800 0.869 | b16=ok b17=ok | PASS TAKEN
2026-10-29 00:52:00 bar 316773 side +1 o/h/l/c 29620.75/29631.25/29619.50/29630.00 dlt 61 vw 29635.78 ema100 29635.53 ema200 29705.04 ema500 29736.83 atr14 22.573 atr800 28.077 vr800 0.804 | b16=ok b17=ok | PASS -
2026-10-29 20:52:00 bar 317058 side -1 o/h/l/c 28965.25/28991.75/28960.00/28983.50 dlt 104 vw 29075.26 ema100 29234.60 ema200 29370.55 ema500 29536.61 atr14 34.362 atr800 30.413 vr800 1.130 | b16=ok b17=ok | PASS TAKEN
2026-10-29 23:48:00 bar 317102 side +1 o/h/l/c 28963.00/28969.25/28947.25/28958.00 dlt 70 vw 28965.38 ema100 29037.55 ema200 29201.62 ema500 29433.06 atr14 26.936 atr800 30.382 vr800 0.887 | b16=ok b17=ok | PASS TAKEN
2026-10-30 00:24:00 bar 317111 side +1 o/h/l/c 28976.00/28999.00/28976.00/28997.75 dlt 179 vw 28964.53 ema100 29024.09 ema200 29180.43 ema500 29416.17 atr14 24.514 atr800 30.290 vr800 0.809 | b16=ok b17=ok | PASS TAKEN
2026-11-05 18:20:00 bar 317455 side -1 o/h/l/c 26539.00/26550.25/26366.50/26391.75 dlt -493 vw 26533.81 ema100 27087.18 ema200 27565.32 ema500 28307.74 atr14 86.252 atr800 39.336 vr800 2.193 | b16=ok b17=ok | PASS TAKEN
2026-11-05 19:12:00 bar 317468 side +1 o/h/l/c 26770.00/26809.75/26755.25/26799.75 dlt 237 vw 26584.35 ema100 26979.47 ema200 27449.33 ema500 28221.83 atr14 89.481 atr800 40.246 vr800 2.223 | b16=ok b17=ok | PASS TAKEN
2026-11-05 21:12:00 bar 317498 side +1 o/h/l/c 26999.50/27068.00/26983.00/27065.50 dlt 150 vw 26773.51 ema100 26957.33 ema200 27313.97 ema500 28075.19 atr14 72.711 atr800 41.459 vr800 1.754 | b16=ok b17=ok | PASS TAKEN
2026-11-09 00:12:01 bar 317888 side -1 o/h/l/c 27171.00/27171.25/27130.25/27137.50 dlt -46 vw 27099.76 ema100 27175.06 ema200 27156.13 ema500 27329.68 atr14 32.421 atr800 45.084 vr800 0.719 | b16=ok b17=ok | PASS TAKEN
2026-11-09 00:44:01 bar 317896 side -1 o/h/l/c 27160.00/27173.00/27137.50/27154.25 dlt -39 vw 27102.60 ema100 27173.85 ema200 27156.97 ema500 27324.56 atr14 30.834 atr800 44.924 vr800 0.686 | b16=ok b17=ok | PASS TAKEN
2026-11-09 19:52:00 bar 318168 side -1 o/h/l/c 28008.50/28009.00/27987.25/27991.00 dlt -94 vw 28051.87 ema100 27967.62 ema200 27792.62 ema500 27565.36 atr14 25.225 atr800 42.667 vr800 0.591 | b16=ok b17=ok | PASS TAKEN
2026-11-10 00:24:00 bar 318236 side +1 o/h/l/c 27990.00/28008.75/27989.50/28007.00 dlt 29 vw 27990.18 ema100 27964.47 ema200 27878.60 ema500 27661.55 atr14 22.025 atr800 41.335 vr800 0.533 | b16=ok b17=ok | PASS TAKEN
2026-11-10 00:44:00 bar 318241 side +1 o/h/l/c 28032.50/28043.75/28031.00/28035.00 dlt -15 vw 27991.40 ema100 27969.16 ema200 27885.19 ema500 27668.52 atr14 20.641 atr800 41.186 vr800 0.501 | b16=ok b17=ok | PASS -
2026-11-11 18:08:00 bar 318832 side -1 o/h/l/c 28252.75/28267.00/28202.00/28213.00 dlt -104 vw 28237.78 ema100 28496.01 ema200 28430.92 ema500 28226.21 atr14 42.686 atr800 36.449 vr800 1.171 | b16=ok b17=ok | PASS TAKEN
2026-11-11 20:40:00 bar 318870 side +1 o/h/l/c 28289.50/28291.75/28248.50/28287.50 dlt -48 vw 28224.77 ema100 28353.82 ema200 28366.65 ema500 28226.30 atr14 34.091 atr800 36.514 vr800 0.934 | b16=ok b17=ok | PASS TAKEN
2026-11-11 21:16:00 bar 318879 side +1 o/h/l/c 28331.00/28331.00/28312.75/28323.75 dlt -38 vw 28233.40 ema100 28345.11 ema200 28360.96 ema500 28228.92 atr14 30.479 atr800 36.408 vr800 0.837 | b16=ok b17=ok | PASS -
2026-11-12 18:16:03 bar 319179 side +1 o/h/l/c 28468.25/28481.00/28465.50/28477.75 dlt 44 vw 28454.87 ema100 28399.23 ema200 28363.93 ema500 28297.35 atr14 28.733 atr800 36.727 vr800 0.782 | b16=ok b17=ok | PASS TAKEN
2026-11-12 18:40:00 bar 319185 side +1 o/h/l/c 28522.50/28554.75/28521.75/28539.50 dlt 135 vw 28486.40 ema100 28410.15 ema200 28371.58 ema500 28302.04 atr14 27.657 atr800 36.638 vr800 0.755 | b16=ok b17=ok | PASS -
2026-11-12 19:04:00 bar 319191 side +1 o/h/l/c 28544.50/28579.75/28543.00/28573.00 dlt 30 vw 28520.02 ema100 28425.51 ema200 28381.73 ema500 28307.82 atr14 31.432 atr800 36.660 vr800 0.857 | b16=ok b17=ok | PASS TAKEN
2026-11-12 22:20:00 bar 319240 side -1 o/h/l/c 28448.50/28450.50/28432.25/28448.75 dlt 21 vw 28519.94 ema100 28482.13 ema200 28434.51 ema500 28345.39 atr14 26.094 atr800 36.112 vr800 0.723 | b16=ok b17=ok | PASS TAKEN
2026-11-12 23:00:00 bar 319250 side -1 o/h/l/c 28352.00/28369.25/28350.25/28356.00 dlt -42 vw 28505.15 ema100 28466.14 ema200 28430.70 ema500 28347.34 atr14 26.056 atr800 35.989 vr800 0.724 | b16=ok b17=ok | PASS -
2026-11-13 00:40:00 bar 319275 side -1 o/h/l/c 28326.00/28344.00/28314.50/28325.75 dlt -10 vw 28473.59 ema100 28422.72 ema200 28414.24 ema500 28348.21 atr14 23.461 atr800 35.621 vr800 0.659 | b16=ok b17=ok | PASS TAKEN
2026-11-13 00:56:00 bar 319279 side -1 o/h/l/c 28293.50/28299.50/28265.00/28265.50 dlt -239 vw 28465.84 ema100 28413.21 ema200 28409.73 ema500 28347.44 atr14 24.060 atr800 35.570 vr800 0.676 | b16=ok b17=ok | PASS -
--- blocked ---
2026-10-15 00:32:00 bar 313318 side +1 o/h/l/c 29912.25/29934.00/29908.50/29920.75 dlt 60 vw 29947.04 ema100 29950.45 ema200 30098.36 ema500 30380.00 atr14 24.110 atr800 23.353 vr800 1.032 | b16=ok b17=NO | BLOCK -
2026-10-15 22:36:00 bar 313634 side +1 o/h/l/c 30109.75/30125.00/30108.25/30124.25 dlt 41 vw 30041.42 ema100 30048.60 ema200 30019.03 ema500 30089.32 atr14 20.919 atr800 26.063 vr800 0.803 | b16=ok b17=NO | BLOCK -
2026-10-15 23:56:00 bar 313654 side +1 o/h/l/c 30192.50/30206.25/30170.75/30198.25 dlt -54 vw 30061.45 ema100 30071.44 ema200 30036.81 ema500 30091.43 atr14 27.820 atr800 26.032 vr800 1.069 | b16=ok b17=NO | BLOCK -
2026-10-19 20:56:01 bar 314299 side -1 o/h/l/c 29640.00/29653.75/29635.00/29638.00 dlt 35 vw 29712.30 ema100 29747.95 ema200 29757.28 ema500 29786.00 atr14 27.269 atr800 26.746 vr800 1.020 | b16=NO b17=ok | BLOCK -
2026-10-20 00:12:05 bar 314348 side -1 o/h/l/c 29688.75/29693.50/29677.50/29679.00 dlt -31 vw 29703.78 ema100 29729.52 ema200 29740.79 ema500 29772.86 atr14 20.608 atr800 26.560 vr800 0.776 | b16=ok b17=NO | BLOCK -
2026-10-20 01:28:00 bar 314367 side -1 o/h/l/c 29619.75/29623.00/29605.50/29611.50 dlt -8 vw 29696.41 ema100 29705.10 ema200 29725.69 ema500 29764.17 atr14 22.966 atr800 26.496 vr800 0.867 | b16=ok b17=NO | BLOCK -
2026-10-20 23:44:00 bar 314686 side -1 o/h/l/c 29945.50/29955.25/29943.50/29950.00 dlt 2 vw 29939.50 ema100 29910.14 ema200 29843.73 ema500 29780.88 atr14 19.050 atr800 27.570 vr800 0.691 | b16=ok b17=NO | BLOCK -
2026-10-21 01:16:00 bar 314709 side -1 o/h/l/c 29869.00/29874.00/29853.00/29857.50 dlt -48 vw 29934.96 ema100 29905.92 ema200 29855.30 ema500 29791.43 atr14 18.003 atr800 27.294 vr800 0.660 | b16=ok b17=NO | BLOCK -
2026-10-21 01:48:01 bar 314717 side -1 o/h/l/c 29836.00/29858.00/29835.50/29849.25 dlt -14 vw 29931.12 ema100 29900.46 ema200 29856.38 ema500 29793.89 atr14 22.234 atr800 27.296 vr800 0.815 | b16=ok b17=NO | BLOCK -
2026-10-22 19:36:00 bar 315314 side -1 o/h/l/c 29067.75/29068.75/29042.50/29053.25 dlt -206 vw 29114.90 ema100 29170.52 ema200 29278.77 ema500 29486.91 atr14 26.872 atr800 28.824 vr800 0.932 | b16=ok b17=NO | BLOCK -
2026-10-23 00:48:00 bar 315392 side -1 o/h/l/c 29137.50/29138.25/29123.25/29128.75 dlt -28 vw 29133.36 ema100 29156.47 ema200 29208.27 ema500 29395.43 atr14 22.940 atr800 29.019 vr800 0.791 | b16=ok b17=NO | BLOCK -
2026-10-26 19:12:01 bar 315998 side -1 o/h/l/c 29423.25/29429.00/29413.00/29414.50 dlt 58 vw 29471.27 ema100 29452.66 ema200 29389.85 ema500 29308.33 atr14 18.423 atr800 29.605 vr800 0.622 | b16=ok b17=NO | BLOCK -
2026-10-27 19:48:01 bar 316352 side +1 o/h/l/c 29853.00/29865.25/29850.00/29855.00 dlt 58 vw 29822.97 ema100 29786.95 ema200 29711.68 ema500 29561.86 atr14 16.338 atr800 27.562 vr800 0.593 | b16=ok b17=NO | BLOCK -
2026-10-27 21:00:00 bar 316370 side +1 o/h/l/c 29866.25/29867.50/29856.50/29860.25 dlt -3 vw 29829.34 ema100 29802.19 ema200 29732.36 ema500 29580.98 atr14 19.290 atr800 27.413 vr800 0.704 | b16=ok b17=NO | BLOCK -
2026-10-27 21:52:01 bar 316383 side +1 o/h/l/c 29892.00/29900.25/29889.00/29895.25 dlt 32 vw 29839.10 ema100 29815.94 ema200 29748.10 ema500 29595.17 atr14 20.897 atr800 27.351 vr800 0.764 | b16=ok b17=NO | BLOCK -
2026-10-27 22:56:01 bar 316399 side +1 o/h/l/c 29911.75/29912.00/29897.00/29899.50 dlt -66 vw 29846.78 ema100 29831.10 ema200 29766.25 ema500 29612.25 atr14 18.847 atr800 27.177 vr800 0.693 | b16=ok b17=NO | BLOCK -
2026-10-27 23:16:00 bar 316404 side +1 o/h/l/c 29909.50/29918.50/29906.25/29907.50 dlt 75 vw 29849.90 ema100 29837.63 ema200 29772.75 ema500 29617.93 atr14 18.091 atr800 27.113 vr800 0.667 | b16=ok b17=NO | BLOCK -
2026-11-08 18:48:00 bar 317807 side -1 o/h/l/c 26982.50/27000.75/26925.25/26983.75 dlt 99 vw 27048.14 ema100 27130.19 ema200 27139.77 ema500 27395.64 atr14 65.363 atr800 45.107 vr800 1.449 | b16=ok b17=NO | BLOCK -
2026-11-08 20:56:00 bar 317839 side +1 o/h/l/c 27145.75/27153.00/27105.75/27140.00 dlt -102 vw 27025.98 ema100 27079.08 ema200 27106.64 ema500 27350.13 atr14 61.211 atr800 45.872 vr800 1.334 | b16=ok b17=NO | BLOCK -
2026-11-08 21:12:00 bar 317843 side +1 o/h/l/c 27192.25/27215.00/27185.75/27214.25 dlt 101 vw 27034.75 ema100 27086.04 ema200 27109.09 ema500 27347.25 atr14 57.202 atr800 45.871 vr800 1.247 | b16=ok b17=NO | BLOCK -
2026-11-09 20:16:00 bar 318174 side -1 o/h/l/c 27933.50/27986.50/27931.75/27975.50 dlt -13 vw 28028.16 ema100 27969.23 ema200 27803.65 ema500 27575.24 atr14 36.196 atr800 42.748 vr800 0.847 | b16=ok b17=NO | BLOCK -
2026-11-09 22:36:00 bar 318209 side -1 o/h/l/c 27958.50/27958.50/27939.00/27941.25 dlt -65 vw 28013.95 ema100 27981.21 ema200 27860.03 ema500 27630.13 atr14 22.344 atr800 41.950 vr800 0.533 | b16=ok b17=NO | BLOCK -
2026-11-10 18:24:01 bar 318491 side +1 o/h/l/c 27938.75/27954.25/27932.75/27954.25 dlt 85 vw 27900.53 ema100 27800.90 ema200 27814.00 ema500 27771.02 atr14 29.299 atr800 41.429 vr800 0.707 | b16=ok b17=NO | BLOCK -
2026-11-10 20:24:00 bar 318521 side +1 o/h/l/c 28017.50/28045.50/28000.00/28041.75 dlt 167 vw 27966.28 ema100 27879.60 ema200 27855.35 ema500 27793.80 atr14 27.618 atr800 40.821 vr800 0.677 | b16=ok b17=NO | BLOCK -
2026-11-10 22:16:02 bar 318549 side +1 o/h/l/c 28174.25/28174.75/28161.25/28167.50 dlt -50 vw 28036.19 ema100 27976.03 ema200 27915.79 ema500 27826.44 atr14 23.594 atr800 40.243 vr800 0.586 | b16=ok b17=NO | BLOCK -
2026-11-10 23:00:00 bar 318560 side +1 o/h/l/c 28198.00/28214.00/28196.00/28211.25 dlt 100 vw 28052.42 ema100 28015.92 ema200 27943.08 ema500 27841.56 atr14 20.085 atr800 39.925 vr800 0.503 | b16=ok b17=NO | BLOCK -
2026-11-11 01:00:00 bar 318590 side +1 o/h/l/c 28240.50/28247.50/28238.25/28244.50 dlt 71 vw 28088.11 ema100 28105.42 ema200 28013.09 ema500 27883.51 atr14 16.437 atr800 39.054 vr800 0.421 | b16=ok b17=NO | BLOCK -
2026-11-11 01:40:00 bar 318600 side +1 o/h/l/c 28265.25/28280.00/28260.25/28267.50 dlt 79 vw 28100.52 ema100 28131.02 ema200 28035.29 ema500 27897.73 atr14 19.035 atr800 38.834 vr800 0.490 | b16=ok b17=NO | BLOCK -
2026-11-11 22:44:00 bar 318901 side -1 o/h/l/c 28232.00/28252.50/28227.00/28229.00 dlt 79 vw 28248.96 ema100 28325.92 ema200 28347.65 ema500 28234.48 atr14 28.909 atr800 36.216 vr800 0.798 | b16=ok b17=NO | BLOCK -
2026-11-12 00:20:00 bar 318925 side -1 o/h/l/c 28164.25/28172.50/28147.00/28168.75 dlt -100 vw 28244.61 ema100 28285.84 ema200 28320.86 ema500 28233.42 atr14 22.494 atr800 35.760 vr800 0.629 | b16=ok b17=NO | BLOCK -
```
### 60 bars ending at the last PASS signal bar (2026-11-13 00:56:00): every intermediate value
```
bar | close ts ET | o | h | l | c | dlt | vw | ema100 | ema200 | ema500 | tr | atr14 | atr800 | vr800 | supertrend | macd | psar | adx_di | heikin | hma_turn | kama | ma_ema
319220 | 2026-11-12 21:00:00 | 28565.75 | 28572.75 | 28561.50 | 28570.75 | 5 | 28523.13 | 28471.29 | 28418.68 | 28331.93 | 11.25 | 26.884 | 36.348 | 0.740 | +1 +1 +1 +1 +1 +1 +1 +1
319221 | 2026-11-12 21:04:00 | 28570.00 | 28582.25 | 28559.50 | 28577.50 | 37 | 28524.04 | 28473.40 | 28420.26 | 28332.91 | 22.75 | 26.589 | 36.331 | 0.732 | +1 +1 +1 +1 +1 +1 +1 +1
319222 | 2026-11-12 21:08:00 | 28577.00 | 28578.50 | 28554.25 | 28560.25 | -125 | 28524.73 | 28475.12 | 28421.66 | 28333.82 | 24.25 | 26.422 | 36.316 | 0.728 | +1 +1 +1 +1 +1 +1 +1 +1
319223 | 2026-11-12 21:12:00 | 28559.25 | 28567.75 | 28542.25 | 28558.25 | -98 | 28525.39 | 28476.76 | 28423.02 | 28334.71 | 25.50 | 26.356 | 36.302 | 0.726 | +1 +1 +1 +1 +1 -1 +1 +1
319224 | 2026-11-12 21:16:00 | 28558.00 | 28563.75 | 28501.25 | 28512.50 | -219 | 28525.40 | 28477.47 | 28423.91 | 28335.42 | 62.50 | 28.938 | 36.335 | 0.796 | +1 -1 -1 -1 -1 -1 -1 -1
319225 | 2026-11-12 21:20:00 | 28512.25 | 28523.50 | 28506.00 | 28521.00 | 98 | 28525.27 | 28478.33 | 28424.87 | 28336.17 | 17.50 | 28.121 | 36.311 | 0.774 | +1 -1 -1 -1 -1 -1 -1 -1
319226 | 2026-11-12 21:24:10 | 28521.50 | 28529.25 | 28505.00 | 28517.50 | -66 | 28525.18 | 28479.11 | 28425.79 | 28336.89 | 24.25 | 27.844 | 36.296 | 0.767 | +1 -1 -1 -1 -1 -1 -1 -1
319227 | 2026-11-12 21:28:00 | 28518.75 | 28518.75 | 28484.25 | 28507.25 | 13 | 28524.74 | 28479.66 | 28426.61 | 28337.57 | 34.50 | 28.320 | 36.294 | 0.780 | +1 -1 -1 -1 -1 -1 -1 -1
319228 | 2026-11-12 21:32:00 | 28507.50 | 28540.25 | 28507.50 | 28533.75 | 101 | 28524.79 | 28480.74 | 28427.67 | 28338.35 | 33.00 | 28.654 | 36.290 | 0.790 | +1 -1 -1 -1 -1 -1 -1 -1
319229 | 2026-11-12 21:36:01 | 28534.75 | 28548.00 | 28526.00 | 28533.50 | 12 | 28524.93 | 28481.78 | 28428.72 | 28339.13 | 22.00 | 28.179 | 36.272 | 0.777 | +1 -1 -1 -1 -1 -1 -1 -1
319230 | 2026-11-12 21:40:01 | 28534.00 | 28539.25 | 28525.00 | 28537.50 | -3 | 28524.98 | 28482.88 | 28429.81 | 28339.92 | 14.25 | 27.184 | 36.244 | 0.750 | +1 -1 -1 -1 +1 +1 +1 +1
319231 | 2026-11-12 21:44:00 | 28536.75 | 28538.25 | 28505.50 | 28507.00 | -89 | 28524.88 | 28483.36 | 28430.57 | 28340.59 | 32.75 | 27.581 | 36.240 | 0.761 | +1 -1 -1 -1 +1 -1 -1 -1
319232 | 2026-11-12 21:48:01 | 28506.75 | 28511.75 | 28490.50 | 28501.25 | 19 | 28524.62 | 28483.72 | 28431.28 | 28341.23 | 21.25 | 27.129 | 36.221 | 0.749 | +1 -1 -1 -1 +1 -1 -1 -1
319233 | 2026-11-12 21:52:00 | 28499.75 | 28508.25 | 28474.75 | 28476.00 | -118 | 28524.22 | 28483.56 | 28431.72 | 28341.77 | 33.50 | 27.584 | 36.218 | 0.762 | -1 -1 -1 -1 -1 -1 -1 -1
319234 | 2026-11-12 21:56:00 | 28476.50 | 28489.50 | 28460.75 | 28484.50 | 31 | 28523.49 | 28483.58 | 28432.25 | 28342.34 | 28.75 | 27.667 | 36.209 | 0.764 | -1 -1 -1 -1 -1 -1 -1 -1
319235 | 2026-11-12 22:00:00 | 28487.50 | 28498.25 | 28480.75 | 28483.75 | 0 | 28523.21 | 28483.58 | 28432.76 | 28342.90 | 17.50 | 26.941 | 36.185 | 0.745 | -1 -1 -1 -1 -1 -1 -1 -1
319236 | 2026-11-12 22:04:00 | 28485.25 | 28510.75 | 28484.75 | 28495.50 | 28 | 28522.94 | 28483.82 | 28433.38 | 28343.51 | 27.00 | 26.945 | 36.174 | 0.745 | -1 -1 -1 -1 -1 -1 -1 -1
319237 | 2026-11-12 22:08:00 | 28498.00 | 28503.50 | 28487.00 | 28489.00 | -2 | 28522.74 | 28483.92 | 28433.94 | 28344.09 | 16.50 | 26.199 | 36.149 | 0.725 | -1 -1 -1 -1 -1 -1 -1 -1
319238 | 2026-11-12 22:12:00 | 28490.25 | 28490.50 | 28452.00 | 28463.25 | -143 | 28521.79 | 28483.51 | 28434.23 | 28344.57 | 38.50 | 27.078 | 36.152 | 0.749 | -1 -1 -1 -1 -1 -1 -1 -1
319239 | 2026-11-12 22:16:00 | 28463.25 | 28467.50 | 28445.75 | 28447.50 | 7 | 28520.92 | 28482.80 | 28434.36 | 28344.98 | 21.75 | 26.697 | 36.134 | 0.739 | -1 -1 -1 -1 -1 -1 -1 -1
319240 | 2026-11-12 22:20:00 | 28448.50 | 28450.50 | 28432.25 | 28448.75 | 21 | 28519.94 | 28482.13 | 28434.51 | 28345.39 | 18.25 | 26.094 | 36.112 | 0.723 | -1 -1 -1 -1 -1 -1 -1 -1
319241 | 2026-11-12 22:24:01 | 28449.50 | 28455.25 | 28416.00 | 28421.25 | -143 | 28518.50 | 28480.92 | 28434.37 | 28345.70 | 39.25 | 27.034 | 36.116 | 0.749 | -1 -1 -1 -1 -1 -1 -1 -1
319242 | 2026-11-12 22:28:00 | 28422.75 | 28428.25 | 28409.00 | 28420.75 | -32 | 28517.50 | 28479.73 | 28434.24 | 28346.00 | 19.25 | 26.478 | 36.095 | 0.734 | -1 -1 -1 -1 -1 -1 -1 -1
319243 | 2026-11-12 22:32:01 | 28420.50 | 28423.25 | 28404.75 | 28414.50 | -19 | 28516.47 | 28478.44 | 28434.04 | 28346.27 | 18.50 | 25.908 | 36.073 | 0.718 | -1 -1 -1 -1 -1 -1 -1 -1
319244 | 2026-11-12 22:36:00 | 28414.25 | 28418.75 | 28388.50 | 28401.75 | -115 | 28513.81 | 28476.92 | 28433.72 | 28346.49 | 30.25 | 26.218 | 36.065 | 0.727 | -1 -1 -1 -1 -1 -1 -1 -1
319245 | 2026-11-12 22:40:00 | 28401.00 | 28414.00 | 28388.25 | 28394.50 | 51 | 28512.29 | 28475.29 | 28433.33 | 28346.68 | 25.75 | 26.185 | 36.052 | 0.726 | -1 -1 -1 -1 -1 -1 -1 -1
319246 | 2026-11-12 22:44:00 | 28394.75 | 28412.75 | 28384.25 | 28402.50 | 68 | 28511.07 | 28473.85 | 28433.02 | 28346.91 | 28.50 | 26.350 | 36.043 | 0.731 | -1 -1 -1 -1 -1 -1 -1 -1
319247 | 2026-11-12 22:48:02 | 28401.75 | 28418.00 | 28400.75 | 28412.00 | 16 | 28510.17 | 28472.62 | 28432.81 | 28347.17 | 17.25 | 25.700 | 36.019 | 0.714 | -1 -1 -1 -1 -1 -1 -1 -1
319248 | 2026-11-12 22:52:00 | 28411.00 | 28415.25 | 28375.25 | 28376.25 | -193 | 28508.78 | 28470.71 | 28432.25 | 28347.28 | 40.00 | 26.721 | 36.024 | 0.742 | -1 -1 -1 -1 -1 -1 -1 -1
319249 | 2026-11-12 22:56:00 | 28375.75 | 28377.25 | 28352.25 | 28352.25 | -79 | 28506.68 | 28468.37 | 28431.45 | 28347.30 | 25.00 | 26.598 | 36.011 | 0.739 | -1 -1 -1 -1 -1 -1 -1 -1
319250 | 2026-11-12 23:00:00 | 28352.00 | 28369.25 | 28350.25 | 28356.00 | -42 | 28505.15 | 28466.14 | 28430.70 | 28347.34 | 19.00 | 26.056 | 35.989 | 0.724 | -1 -1 -1 -1 -1 -1 -1 -1
319251 | 2026-11-12 23:04:00 | 28356.00 | 28356.00 | 28315.25 | 28343.50 | -104 | 28501.19 | 28463.71 | 28429.84 | 28347.32 | 40.75 | 27.105 | 35.995 | 0.753 | -1 -1 -1 -1 -1 -1 -1 -1
319252 | 2026-11-12 23:08:00 | 28344.25 | 28373.00 | 28339.00 | 28339.00 | -4 | 28498.32 | 28461.24 | 28428.93 | 28347.29 | 34.00 | 27.598 | 35.993 | 0.767 | -1 -1 -1 -1 -1 -1 -1 -1
319253 | 2026-11-12 23:12:01 | 28340.25 | 28346.00 | 28327.50 | 28343.75 | 46 | 28496.94 | 28458.92 | 28428.08 | 28347.27 | 18.50 | 26.948 | 35.971 | 0.749 | -1 -1 -1 -1 -1 -1 -1 -1
319254 | 2026-11-12 23:16:00 | 28343.75 | 28365.75 | 28336.25 | 28363.25 | 90 | 28495.64 | 28457.02 | 28427.44 | 28347.34 | 29.50 | 27.130 | 35.963 | 0.754 | -1 -1 -1 -1 -1 -1 -1 -1
319255 | 2026-11-12 23:20:00 | 28362.00 | 28365.25 | 28339.50 | 28358.75 | -44 | 28494.25 | 28455.08 | 28426.76 | 28347.38 | 25.75 | 27.032 | 35.950 | 0.752 | -1 -1 -1 -1 -1 -1 -1 -1
319256 | 2026-11-12 23:24:01 | 28359.00 | 28379.00 | 28353.75 | 28356.00 | 26 | 28492.78 | 28453.11 | 28426.05 | 28347.42 | 25.25 | 26.904 | 35.937 | 0.749 | -1 +1 +1 -1 +1 +1 -1 -1
319257 | 2026-11-12 23:28:00 | 28356.50 | 28364.50 | 28349.50 | 28361.25 | -43 | 28491.85 | 28451.30 | 28425.41 | 28347.47 | 15.00 | 26.054 | 35.911 | 0.726 | -1 +1 +1 -1 +1 +1 -1 -1
319258 | 2026-11-12 23:32:01 | 28361.50 | 28381.75 | 28358.00 | 28367.00 | 16 | 28490.89 | 28449.63 | 28424.83 | 28347.55 | 23.75 | 25.889 | 35.895 | 0.721 | -1 +1 +1 -1 +1 +1 +1 -1
319259 | 2026-11-12 23:36:01 | 28365.50 | 28387.00 | 28363.00 | 28376.00 | 75 | 28490.05 | 28448.17 | 28424.34 | 28347.66 | 24.00 | 25.755 | 35.880 | 0.718 | -1 +1 +1 -1 +1 +1 +1 -1
319260 | 2026-11-12 23:40:00 | 28375.50 | 28386.00 | 28369.25 | 28372.50 | -36 | 28489.38 | 28446.67 | 28423.82 | 28347.76 | 16.75 | 25.111 | 35.857 | 0.700 | -1 +1 +1 -1 +1 +1 +1 -1
319261 | 2026-11-12 23:44:00 | 28372.25 | 28372.25 | 28349.50 | 28360.25 | -50 | 28488.14 | 28444.96 | 28423.19 | 28347.81 | 23.00 | 24.961 | 35.840 | 0.696 | -1 +1 +1 -1 +1 +1 -1 -1
319262 | 2026-11-12 23:48:00 | 28358.25 | 28381.75 | 28353.75 | 28366.50 | 45 | 28487.26 | 28443.41 | 28422.63 | 28347.89 | 28.00 | 25.178 | 35.831 | 0.703 | -1 +1 +1 -1 +1 +1 +1 -1
319263 | 2026-11-12 23:52:00 | 28368.00 | 28396.25 | 28367.75 | 28394.00 | 85 | 28486.47 | 28442.43 | 28422.34 | 28348.07 | 29.75 | 25.504 | 35.823 | 0.712 | -1 +1 +1 -1 +1 +1 +1 +1
319264 | 2026-11-12 23:56:00 | 28394.25 | 28399.50 | 28378.75 | 28390.75 | 18 | 28485.84 | 28441.40 | 28422.03 | 28348.24 | 20.75 | 25.165 | 35.804 | 0.703 | -1 +1 +1 -1 +1 +1 +1 +1
319265 | 2026-11-13 00:00:00 | 28389.50 | 28391.00 | 28355.50 | 28362.00 | 28 | 28484.69 | 28439.83 | 28421.43 | 28348.30 | 35.50 | 25.903 | 35.804 | 0.723 | -1 +1 +1 -1 +1 +1 -1 -1
319266 | 2026-11-13 00:04:01 | 28362.50 | 28362.50 | 28349.00 | 28357.25 | -79 | 28483.40 | 28438.20 | 28420.79 | 28348.33 | 13.50 | 25.017 | 35.776 | 0.699 | -1 +1 -1 -1 +1 -1 -1 -1
319267 | 2026-11-13 00:08:01 | 28357.75 | 28373.00 | 28352.75 | 28354.25 | 5 | 28482.75 | 28436.53 | 28420.13 | 28348.36 | 20.25 | 24.676 | 35.757 | 0.690 | -1 +1 -1 -1 -1 -1 -1 -1
319268 | 2026-11-13 00:12:01 | 28355.25 | 28383.25 | 28352.75 | 28373.25 | 52 | 28482.08 | 28435.28 | 28419.66 | 28348.46 | 30.50 | 25.092 | 35.750 | 0.702 | -1 +1 -1 -1 -1 -1 +1 -1
319269 | 2026-11-13 00:16:00 | 28375.75 | 28381.75 | 28365.00 | 28371.75 | -11 | 28481.71 | 28434.02 | 28419.19 | 28348.55 | 16.75 | 24.497 | 35.726 | 0.686 | -1 +1 -1 -1 -1 -1 +1 -1
319270 | 2026-11-13 00:20:01 | 28370.75 | 28371.00 | 28343.25 | 28352.25 | -132 | 28480.58 | 28432.40 | 28418.52 | 28348.56 | 28.50 | 24.783 | 35.717 | 0.694 | -1 +1 -1 -1 -1 -1 -1 -1
319271 | 2026-11-13 00:24:00 | 28352.50 | 28356.50 | 28335.50 | 28338.25 | -170 | 28479.14 | 28430.54 | 28417.72 | 28348.52 | 21.00 | 24.512 | 35.699 | 0.687 | -1 +1 -1 -1 -1 -1 -1 -1
319272 | 2026-11-13 00:28:00 | 28336.50 | 28347.75 | 28333.50 | 28337.25 | -154 | 28477.88 | 28428.69 | 28416.92 | 28348.48 | 14.25 | 23.779 | 35.672 | 0.667 | -1 +1 -1 -1 -1 -1 -1 -1
319273 | 2026-11-13 00:32:00 | 28336.25 | 28342.00 | 28319.50 | 28325.75 | -145 | 28476.09 | 28426.65 | 28416.01 | 28348.39 | 22.50 | 23.688 | 35.656 | 0.664 | -1 -1 -1 -1 -1 -1 -1 -1
319274 | 2026-11-13 00:36:01 | 28327.00 | 28328.00 | 28314.00 | 28326.75 | -65 | 28474.77 | 28424.67 | 28415.13 | 28348.30 | 14.00 | 22.996 | 35.628 | 0.645 | -1 -1 -1 -1 -1 -1 -1 -1
319275 | 2026-11-13 00:40:00 | 28326.00 | 28344.00 | 28314.50 | 28325.75 | -10 | 28473.59 | 28422.72 | 28414.24 | 28348.21 | 29.50 | 23.461 | 35.621 | 0.659 | -1 -1 -1 -1 -1 -1 -1 -1
319276 | 2026-11-13 00:44:00 | 28324.00 | 28340.25 | 28319.75 | 28329.50 | -11 | 28472.45 | 28420.87 | 28413.39 | 28348.14 | 20.50 | 23.249 | 35.602 | 0.653 | -1 -1 -1 -1 -1 -1 -1 -1
319277 | 2026-11-13 00:48:01 | 28330.75 | 28335.00 | 28309.75 | 28309.75 | -101 | 28471.35 | 28418.67 | 28412.36 | 28347.98 | 25.25 | 23.392 | 35.589 | 0.657 | -1 -1 -1 -1 -1 -1 -1 -1
319278 | 2026-11-13 00:52:00 | 28311.00 | 28313.00 | 28291.50 | 28293.75 | -272 | 28469.11 | 28416.20 | 28411.18 | 28347.77 | 21.50 | 23.257 | 35.571 | 0.654 | -1 -1 -1 -1 -1 -1 -1 -1
319279 | 2026-11-13 00:56:00 | 28293.50 | 28299.50 | 28265.00 | 28265.50 | -239 | 28465.84 | 28413.21 | 28409.73 | 28347.44 | 34.50 | 24.060 | 35.570 | 0.676 | -1 -1 -1 -1 -1 -1 -1 -1
```


## EX-PACKS CODE-LEVEL DEFINITIONS (directive autopilot/DIRECTIVE_20261201_0318Z.md format; code/hf/ko_pack2.py regenerates the appendix)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 101, row tm240, 319521 bars, row first bar 2023-04-02 18:04:00 ET, last bar 2026-11-13 17:00:00 ET; base LAD_bands_bollinger_walk_25825_both_WITH; filter set B_psar&B_adx_di; mask 196608)
- last PASS signal bar of this run = 319279 (2026-11-13 00:56:00 ET); base signals in eligible Asia bars 4079, pass 2545 (same counts as the pack above if equal to the Counts line)
#### Item A: trig_bands_bollinger, variant walk (plain), {n 30, k 1.5, N 3} as coded
- The module has no docstring (only `#` comments; GRID_AXES comment: plain = SMA length in bars, k x population stdev of close). Code (verbatim):
```
# th_grid/trig_bands_bollinger.py _bands + header (verbatim)
FAMILY = 'bands'; NAME = 'bollinger'; DATA_NEED = 'none'; OWNER = 'W-GRIDA'
DEFAULTS = dict(variant='break', n=20, k=2.0)
def _bands(b, bars, p, kind, sub, native):
    c = b['c']
    if native:
        L = B.clk_to_len(p['clk'], B.spb_ref(b, bars)); m = ind.sma(c, L); s = B.roll_sd_cumsum(c - c[0], L)
    else:
        m = ind.sma(c, p['n']); s = ind.rolling_std(c, p['n'], 0)
    return m + p['k'] * s, m - p['k'] * s

```
```
# bandlib_wgrida.py parse, warm, run_len, events, make (verbatim)
def parse(variant):
    p = variant.split('_'); native = p[-1] == 'native'
    if native: p = p[:-1]
    return p[0], (p[1] if len(p) > 1 else ''), native
def warm(b, native):
    m = np.ones(len(b['c']), bool)
    if native: m[:W_REF] = False
    return m
def run_len(out):
    """consecutive-True run length ending at each bar"""
    i = np.arange(len(out)); lf = np.maximum.accumulate(np.where(~out, i, -1)); return np.where(out, i - lf, 0)
def events(kind, c, up, lo, n_walk=2):
    """edge events from a channel in force at each bar (up/lo arrays, NaN = not ready).
    break: close crosses outside (first outside close). fade: close re-enters after an outside close (short after upper, long after lower).
    walk: n_walk-th consecutive close outside (long above up, short below lo)."""
    ok = ~(np.isnan(up) | np.isnan(lo)); ok_prev = np.r_[False, ok[:-1]]
    ou = ok & (c > up); ol = ok & (c < lo)
    if kind == 'break':
        lg = ind.edge(ou); sh = ind.edge(ol)
    elif kind == 'fade':
        pu = np.r_[False, ou[:-1]]; pl = np.r_[False, ol[:-1]]
        sh = pu & ~ou; lg = pl & ~ol
    elif kind == 'walk':
        lg = (run_len(ou) == n_walk); sh = (run_len(ol) == n_walk)
    else: raise ValueError(kind)
    both = lg & sh; lg = lg & ~both; sh = sh & ~both
    return lg, sh
def make(bands_fn):
    """bands_fn(b, bars, params, kind, sub, native) -> (up, lo) arrays (levels in force at each bar; NaN when not ready). Returns (signal_fn, state_fn)."""
    def _ev(bars, params):
        b = iface.as_arrays(bars); kind, sub, native = parse(params['variant'])
        up, lo = bands_fn(b, bars, params, kind, sub, native)
        lg, sh = events(kind, b['c'], up, lo, params.get('N', 2))
        w = warm(b, native); return b, lg & w, sh & w
    def signal_fn(bars, params):
        b, lg, sh = _ev(bars, params); f = ind.to_frame(lg, sh, b['t_close'])
        return iface.out_frame(f['side'].values, f['bar_idx'].values, b['t_close'])
    def state_fn(bars, params):
        b, lg, sh = _ev(bars, params); return state_from(lg, sh)
    return signal_fn, state_fn
```
```
# ind.py sma, rolling_std, _rstd, _seg (verbatim)
def _seg(x):
    """leading-NaN-safe: returns (valid array offset-removed, first index, offset); interior NaN forward filled."""
    x = np.asarray(x, float); ok = ~np.isnan(x); f = int(np.argmax(ok)) if ok.any() else len(x)
    y = x[f:].copy(); nn = np.isnan(y)
    if nn.any():
        idx = np.where(~nn, np.arange(len(y)), 0); np.maximum.accumulate(idx, out=idx); y = y[idx]
    return y, f
def sma(x, n):
    y, f = _seg(x); o = np.full(len(x), np.nan)
    if len(y) >= n:
        off = y[0]; c = np.cumsum(np.insert(y - off, 0, 0.0)); o[f + n - 1:] = (c[n:] - c[:-n]) / n + off
    return o
@nb.njit(cache=True)
def _rstd(x, n, ddof):
    o = np.full(len(x), np.nan)
    for i in range(n - 1, len(x)):
        m = 0.0
        for j in range(i - n + 1, i + 1): m += x[j]
        m /= n; s = 0.0
        for j in range(i - n + 1, i + 1): s += (x[j] - m) ** 2
        o[i] = np.sqrt(s / (n - ddof))
    return o
def rolling_std(x, n, ddof=0):
    y, f = _seg(x); o = np.full(len(x), np.nan)
    if len(y) >= n: o[f:] = _rstd(y, n, ddof)
    return o
```
- Logic (plain walk): mid_i = SMA(close, 30) and s_i = POPULATION stdev (ddof 0) of the last 30 closes, both including bar i (NaN for i < 29); up = mid + 1.5 s, lo = mid - 1.5 s. ou_i = close > up (strict), ol_i = close < lo. run_len(ou)_i = number of consecutive True up to bar i. WALK with N = 3: LONG on the bar where the run of closes above the upper band reaches exactly 3 (the 3rd consecutive close outside; a 4th does not fire again, a break of the run re-arms), SHORT likewise below the lower band. No session reset (the 30-bar window and the runs run over the continuous row across sessions/days); no native warm-up (plain). Side as emitted: walking up the band = +1 (WITH the move); cell is `_WITH`. On tm240 (4-minute bars) 30 bars = 2 hours.
#### Item B: B_psar (as in KO_PACK_2 section Item 2: bar-0 long start, flip on strict touch, SAR = old EP on flip, AF 0.02 step 0.02 cap 0.2, clamp to the last two bars) and B_adx_di as coded
```
# th_grid/trig_trend_psar.py state_fn + ind.psar (verbatim)
def state_fn(bars, params):
    b = iface.as_arrays(bars); _, d = ind.psar(b["h"], b["l"], float(params["af0"]), float(params["step"]), float(params["max"])); return d.astype(np.int8)
@nb.njit(cache=True)
def psar(h, l, af0=0.02, afstep=0.02, afmax=0.2):
    """returns (sar, dir) dir +1 long / -1 short; flips when price touches SAR."""
    n = len(h); sar = np.full(n, np.nan); d = np.zeros(n, np.int8)
    if n < 2: return sar, d
    dr = 1; ep = h[0]; s = l[0]; af = af0; sar[0] = s; d[0] = 1
    for i in range(1, n):
        s = s + af * (ep - s)
        if dr == 1:
            s = min(s, l[i - 1], l[i - 2] if i > 1 else l[i - 1])
            if l[i] < s: dr = -1; s = ep; ep = l[i]; af = af0
            elif h[i] > ep: ep = h[i]; af = min(af + afstep, afmax)
        else:
            s = max(s, h[i - 1], h[i - 2] if i > 1 else h[i - 1])
            if h[i] > s: dr = 1; s = ep; ep = h[i]; af = af0
            elif l[i] < ep: ep = l[i]; af = min(af + afstep, afmax)
        sar[i] = s; d[i] = dr
    return sar, d
```
```
# th_grid/trig_trend_adx_di.py state_fn + ind.adx_di, cross_up, cross_dn, atr, rma, tr, trend_common.hold (verbatim)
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
- ADX/DI defaults variant di_cross, len 14, width 20: +DM = up-move when up > down-move and up > 0 (up = h_i - h_(i-1), down = l_(i-1) - l_i, first bar 0), -DM likewise; ATR14 = ind.atr (SMA-seeded Wilder rma, NaN for bars 0-12), +DM and -DM smoothed with the same rma(14); +DI = 100 * sm(+DM) / ATR, -DI likewise; DX = 100 |+DI - -DI| / (+DI + -DI); ADX = rma(DX, 14) started at the first non-NaN DX (SMA of the first 14 DX). State: +1 set at a bar where +DI crosses UP through -DI (previous +DI <= -DI, now +DI > -DI) AND ADX >= 20 on that same bar; -1 for the mirror cross; the state is HELD until the next qualifying cross (a cross with ADX < 20 changes nothing); 0 until the first qualifying cross. B_adx_di bit: state_i == +1 long / -1 short. Both B bits must agree with the signal side at the signal bar (filter set B_psar&B_adx_di; no EMA / vr / vwap filter).
#### Item C: tm240 time bars: same builder as tm30 (th_swap/tbars.py time_bars, 240-second buckets on the UTC epoch grid, closes on the first print of the next bucket if that is later than the nominal end, sess_id = session of the nominal end, no part bars); see KO_PACK_4 for the verbatim code
- Stored /mnt/l2/l2vast/_major_sw/tbars/tm240/<YYYYMM>.parquet; row has 319521 bars; the 4-minute bar of the Asia session ends at :00, :04, :08 ... of the clock hour grid (epoch aligned, so 18:00:00 is a boundary).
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:04:00 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | sess_id | sma30 | sd30(pop) | up=mid+1.5sd | lo=mid-1.5sd | c>up | c<lo | run_up | run_dn | base_signal | psar | psar_dir | psar_ep | psar_af | adx14 | +di | -di | adx_state | b16 psar(L,S) | b17 adx_di(L,S)
319220 | 2026-11-12 21:00:00 | 202611130 | 28529.16 | 37.430 | 28585.30 | 28473.01 | 0 | 0 | 0 | 0 | 0 | 28519.35 | 1 | 28573.25 | 0.10 | 20.64 | 23.94 | 15.08 | 1 | L1S0 | L1S0
319221 | 2026-11-12 21:04:00 | 202611130 | 28529.31 | 37.614 | 28585.73 | 28472.89 | 0 | 0 | 0 | 0 | 0 | 28524.74 | 1 | 28582.25 | 0.12 | 21.15 | 25.03 | 14.16 | 1 | L1S0 | L1S0
319222 | 2026-11-12 21:08:00 | 202611130 | 28529.30 | 37.607 | 28585.71 | 28472.89 | 0 | 0 | 0 | 0 | 0 | 28531.64 | 1 | 28582.25 | 0.12 | 21.28 | 23.39 | 14.65 | 1 | L1S0 | L1S0
319223 | 2026-11-12 21:12:00 | 202611130 | 28529.06 | 37.396 | 28585.15 | 28472.96 | 0 | 0 | 0 | 0 | 0 | 28537.71 | 1 | 28582.25 | 0.12 | 20.67 | 21.77 | 16.89 | 1 | L1S0 | L1S0
319224 | 2026-11-12 21:16:00 | 202611130 | 28526.47 | 35.737 | 28580.08 | 28472.87 | 0 | 0 | 0 | 0 | 0 | 28582.25 | -1 | 28501.25 | 0.02 | 20.19 | 18.41 | 24.40 | -1 | L0S1 | L0S1
319225 | 2026-11-12 21:20:00 | 202611130 | 28525.29 | 35.308 | 28578.25 | 28472.33 | 0 | 0 | 0 | 0 | 0 | 28580.63 | -1 | 28501.25 | 0.02 | 19.74 | 17.60 | 23.32 | -1 | L0S1 | L0S1
319226 | 2026-11-12 21:24:10 | 202611130 | 28524.51 | 35.212 | 28577.33 | 28471.69 | 0 | 0 | 0 | 0 | 0 | 28579.04 | -1 | 28501.25 | 0.02 | 19.03 | 17.98 | 21.87 | -1 | L0S1 | L0S1
319227 | 2026-11-12 21:28:00 | 202611130 | 28523.97 | 35.348 | 28577.00 | 28470.95 | 0 | 0 | 0 | 0 | 0 | 28577.49 | -1 | 28484.25 | 0.04 | 19.18 | 16.41 | 25.20 | -1 | L0S1 | L0S1
319228 | 2026-11-12 21:32:00 | 202611130 | 28524.69 | 35.321 | 28577.67 | 28471.71 | 0 | 0 | 0 | 0 | 0 | 28573.76 | -1 | 28484.25 | 0.04 | 18.25 | 20.42 | 23.12 | -1 | L0S1 | L0S1
319229 | 2026-11-12 21:36:01 | 202611130 | 28526.44 | 34.401 | 28578.04 | 28474.84 | 0 | 0 | 0 | 0 | 0 | 28570.18 | -1 | 28484.25 | 0.04 | 17.05 | 21.25 | 21.84 | -1 | L0S1 | L0S1
319230 | 2026-11-12 21:40:01 | 202611130 | 28528.34 | 33.370 | 28578.40 | 28478.29 | 0 | 0 | 0 | 0 | 0 | 28566.74 | -1 | 28484.25 | 0.04 | 15.97 | 20.45 | 21.28 | -1 | L0S1 | L0S1
319231 | 2026-11-12 21:44:00 | 202611130 | 28529.67 | 31.647 | 28577.15 | 28482.20 | 0 | 0 | 0 | 0 | 0 | 28563.44 | -1 | 28484.25 | 0.04 | 15.79 | 18.72 | 24.53 | -1 | L0S1 | L0S1
319232 | 2026-11-12 21:48:01 | 202611130 | 28530.45 | 30.641 | 28576.41 | 28484.49 | 0 | 0 | 0 | 0 | 0 | 28560.27 | -1 | 28484.25 | 0.04 | 16.17 | 17.67 | 27.10 | -1 | L0S1 | L0S1
319233 | 2026-11-12 21:52:00 | 202611130 | 28530.41 | 30.714 | 28576.48 | 28484.34 | 0 | 1 | 0 | 1 | 0 | 28557.23 | -1 | 28474.75 | 0.06 | 17.03 | 16.14 | 28.83 | -1 | L0S1 | L0S1
319234 | 2026-11-12 21:56:00 | 202611130 | 28530.08 | 31.143 | 28576.80 | 28483.37 | 0 | 0 | 0 | 0 | 0 | 28552.28 | -1 | 28460.75 | 0.08 | 18.24 | 14.94 | 30.30 | -1 | L0S1 | L0S1
319235 | 2026-11-12 22:00:00 | 202611130 | 28529.70 | 31.636 | 28577.15 | 28482.25 | 0 | 0 | 0 | 0 | 0 | 28544.96 | -1 | 28460.75 | 0.08 | 18.87 | 16.57 | 28.90 | -1 | L0S1 | L0S1
319236 | 2026-11-12 22:04:00 | 202611130 | 28530.67 | 30.096 | 28575.81 | 28485.52 | 0 | 0 | 0 | 0 | 0 | 28538.22 | -1 | 28460.75 | 0.08 | 18.80 | 18.69 | 26.83 | -1 | L0S1 | L0S1
319237 | 2026-11-12 22:08:00 | 202611130 | 28530.92 | 29.715 | 28575.49 | 28486.34 | 0 | 0 | 0 | 0 | 0 | 28532.03 | -1 | 28460.75 | 0.08 | 18.74 | 17.85 | 25.62 | -1 | L0S1 | L0S1
319238 | 2026-11-12 22:12:00 | 202611130 | 28529.88 | 31.460 | 28577.07 | 28482.69 | 0 | 1 | 0 | 1 | 0 | 28526.32 | -1 | 28452.00 | 0.10 | 19.80 | 16.04 | 32.25 | -1 | L0S1 | L0S1
319239 | 2026-11-12 22:16:00 | 202611130 | 28527.36 | 34.758 | 28579.50 | 28475.22 | 0 | 1 | 0 | 2 | 0 | 28518.89 | -1 | 28445.75 | 0.12 | 20.95 | 15.11 | 32.05 | -1 | L0S1 | L0S1
319240 | 2026-11-12 22:20:00 | 202611130 | 28524.31 | 37.407 | 28580.42 | 28468.20 | 0 | 1 | 0 | 3 | -1 | 28510.11 | -1 | 28432.25 | 0.14 | 22.37 | 14.35 | 34.14 | -1 | L0S1 | L0S1
319241 | 2026-11-12 22:24:01 | 202611130 | 28519.62 | 41.036 | 28581.17 | 28458.06 | 0 | 1 | 0 | 4 | 0 | 28499.21 | -1 | 28416.00 | 0.16 | 24.06 | 12.86 | 34.90 | -1 | L0S1 | L0S1
319242 | 2026-11-12 22:28:00 | 202611130 | 28515.55 | 44.445 | 28582.22 | 28448.88 | 0 | 1 | 0 | 5 | 0 | 28485.90 | -1 | 28409.00 | 0.18 | 25.79 | 12.20 | 34.97 | -1 | L0S1 | L0S1
319243 | 2026-11-12 22:32:01 | 202611130 | 28510.55 | 47.020 | 28581.08 | 28440.02 | 0 | 1 | 0 | 6 | 0 | 28472.06 | -1 | 28404.75 | 0.20 | 27.50 | 11.57 | 34.36 | -1 | L0S1 | L0S1
319244 | 2026-11-12 22:36:00 | 202611130 | 28505.76 | 50.416 | 28581.38 | 28430.13 | 0 | 1 | 0 | 7 | 0 | 28458.60 | -1 | 28388.50 | 0.20 | 29.42 | 10.62 | 35.96 | -1 | L0S1 | L0S1
319245 | 2026-11-12 22:40:00 | 202611130 | 28500.36 | 53.286 | 28580.29 | 28420.43 | 0 | 1 | 0 | 8 | 0 | 28444.58 | -1 | 28388.25 | 0.20 | 31.21 | 9.87 | 33.50 | -1 | L0S1 | L0S1
319246 | 2026-11-12 22:44:00 | 202611130 | 28495.82 | 55.578 | 28579.18 | 28412.45 | 0 | 1 | 0 | 9 | 0 | 28433.31 | -1 | 28384.25 | 0.20 | 32.95 | 9.11 | 31.99 | -1 | L0S1 | L0S1
319247 | 2026-11-12 22:48:02 | 202611130 | 28490.88 | 56.226 | 28575.22 | 28406.54 | 0 | 0 | 0 | 0 | 0 | 28423.50 | -1 | 28384.25 | 0.20 | 34.18 | 10.13 | 30.46 | -1 | L0S1 | L0S1
319248 | 2026-11-12 22:52:00 | 202611130 | 28484.53 | 58.016 | 28571.55 | 28397.50 | 0 | 1 | 0 | 1 | 0 | 28418.00 | -1 | 28375.25 | 0.20 | 35.88 | 9.05 | 34.02 | -1 | L0S1 | L0S1
319249 | 2026-11-12 22:56:00 | 202611130 | 28477.40 | 60.639 | 28568.36 | 28386.44 | 0 | 1 | 0 | 2 | 0 | 28418.00 | -1 | 28352.25 | 0.20 | 37.86 | 8.44 | 37.91 | -1 | L0S1 | L0S1
319250 | 2026-11-12 23:00:00 | 202611130 | 28470.24 | 61.859 | 28563.03 | 28377.45 | 0 | 1 | 0 | 3 | -1 | 28415.25 | -1 | 28350.25 | 0.20 | 39.72 | 8.00 | 36.49 | -1 | L0S1 | L0S1
319251 | 2026-11-12 23:04:00 | 202611130 | 28462.44 | 62.592 | 28556.33 | 28368.55 | 0 | 1 | 0 | 4 | 0 | 28402.25 | -1 | 28315.25 | 0.20 | 41.95 | 7.14 | 41.79 | -1 | L0S1 | L0S1
319252 | 2026-11-12 23:08:00 | 202611130 | 28455.07 | 63.658 | 28550.55 | 28359.58 | 0 | 1 | 0 | 5 | 0 | 28384.85 | -1 | 28315.25 | 0.20 | 42.91 | 10.91 | 38.11 | -1 | L0S1 | L0S1
319253 | 2026-11-12 23:12:01 | 202611130 | 28447.92 | 63.713 | 28543.49 | 28352.35 | 0 | 1 | 0 | 6 | 0 | 28373.00 | -1 | 28315.25 | 0.20 | 44.00 | 10.38 | 39.29 | -1 | L0S1 | L0S1
319254 | 2026-11-12 23:16:00 | 202611130 | 28442.94 | 64.301 | 28539.39 | 28346.49 | 0 | 0 | 0 | 0 | 0 | 28373.00 | -1 | 28315.25 | 0.20 | 43.87 | 14.77 | 36.24 | -1 | L0S1 | L0S1
319255 | 2026-11-12 23:20:00 | 202611130 | 28437.53 | 64.331 | 28534.03 | 28341.04 | 0 | 0 | 0 | 0 | 0 | 28365.75 | -1 | 28315.25 | 0.20 | 43.74 | 13.77 | 33.78 | -1 | L0S1 | L0S1
319256 | 2026-11-12 23:24:01 | 202611130 | 28432.15 | 64.171 | 28528.41 | 28335.89 | 0 | 0 | 0 | 0 | 0 | 28315.25 | 1 | 28379.00 | 0.02 | 42.85 | 16.50 | 31.51 | -1 | L1S0 | L0S1
319257 | 2026-11-12 23:28:00 | 202611130 | 28427.28 | 63.827 | 28523.02 | 28331.54 | 0 | 0 | 0 | 0 | 0 | 28316.53 | 1 | 28379.00 | 0.02 | 42.14 | 15.82 | 31.38 | -1 | L1S0 | L0S1
319258 | 2026-11-12 23:32:01 | 202611130 | 28421.72 | 61.532 | 28514.02 | 28329.43 | 0 | 0 | 0 | 0 | 0 | 28317.77 | 1 | 28381.75 | 0.04 | 40.56 | 19.54 | 29.32 | -1 | L1S0 | L0S1
319259 | 2026-11-12 23:36:01 | 202611130 | 28416.47 | 58.411 | 28504.09 | 28328.86 | 0 | 0 | 0 | 0 | 0 | 28320.33 | 1 | 28387.00 | 0.06 | 38.83 | 19.70 | 27.37 | -1 | L1S0 | L0S1
319260 | 2026-11-12 23:40:00 | 202611130 | 28410.97 | 54.386 | 28492.55 | 28329.40 | 0 | 0 | 0 | 0 | 0 | 28324.33 | 1 | 28387.00 | 0.06 | 37.22 | 18.76 | 26.07 | -1 | L1S0 | L0S1
319261 | 2026-11-12 23:44:00 | 202611130 | 28406.08 | 52.080 | 28484.20 | 28327.96 | 0 | 0 | 0 | 0 | 0 | 28328.09 | 1 | 28387.00 | 0.06 | 36.44 | 17.52 | 30.00 | -1 | L1S0 | L0S1
319262 | 2026-11-12 23:48:00 | 202611130 | 28401.59 | 49.422 | 28475.72 | 28327.46 | 0 | 0 | 0 | 0 | 0 | 28331.63 | 1 | 28387.00 | 0.06 | 35.19 | 18.83 | 27.62 | -1 | L1S0 | L0S1
319263 | 2026-11-12 23:52:00 | 202611130 | 28398.86 | 47.460 | 28470.05 | 28327.67 | 0 | 0 | 0 | 0 | 0 | 28334.95 | 1 | 28396.25 | 0.08 | 33.29 | 21.32 | 25.32 | -1 | L1S0 | L0S1
319264 | 2026-11-12 23:56:00 | 202611130 | 28395.73 | 44.725 | 28462.82 | 28328.65 | 0 | 0 | 0 | 0 | 0 | 28339.85 | 1 | 28399.50 | 0.10 | 31.36 | 20.98 | 23.83 | -1 | L1S0 | L0S1
319265 | 2026-11-13 00:00:00 | 202611130 | 28391.67 | 41.995 | 28454.67 | 28328.68 | 0 | 0 | 0 | 0 | 0 | 28345.82 | 1 | 28399.50 | 0.10 | 30.49 | 18.93 | 27.91 | -1 | L1S0 | L0S1
319266 | 2026-11-13 00:04:01 | 202611130 | 28387.07 | 37.716 | 28443.64 | 28330.49 | 0 | 0 | 0 | 0 | 0 | 28399.50 | -1 | 28349.00 | 0.02 | 29.91 | 18.20 | 28.69 | -1 | L0S1 | L0S1
319267 | 2026-11-13 00:08:01 | 202611130 | 28382.58 | 33.044 | 28432.14 | 28333.01 | 0 | 0 | 0 | 0 | 0 | 28398.49 | -1 | 28349.00 | 0.02 | 28.81 | 20.17 | 27.01 | -1 | L0S1 | L0S1
319268 | 2026-11-13 00:12:01 | 202611130 | 28379.58 | 29.476 | 28423.79 | 28335.36 | 0 | 0 | 0 | 0 | 0 | 28397.50 | -1 | 28349.00 | 0.02 | 27.27 | 21.34 | 24.66 | -1 | L0S1 | L0S1
319269 | 2026-11-13 00:16:00 | 202611130 | 28377.05 | 26.660 | 28417.04 | 28337.06 | 0 | 0 | 0 | 0 | 0 | 28396.53 | -1 | 28349.00 | 0.02 | 25.84 | 20.30 | 23.46 | -1 | L0S1 | L0S1
319270 | 2026-11-13 00:20:01 | 202611130 | 28373.83 | 23.442 | 28409.00 | 28338.67 | 0 | 0 | 0 | 0 | 0 | 28395.58 | -1 | 28343.25 | 0.04 | 25.40 | 18.63 | 27.80 | -1 | L0S1 | L0S1
319271 | 2026-11-13 00:24:00 | 202611130 | 28371.07 | 22.564 | 28404.91 | 28337.22 | 0 | 0 | 0 | 0 | 0 | 28393.49 | -1 | 28335.50 | 0.06 | 25.28 | 17.49 | 28.36 | -1 | L0S1 | L0S1
319272 | 2026-11-13 00:28:00 | 202611130 | 28368.28 | 21.383 | 28400.36 | 28336.21 | 0 | 0 | 0 | 0 | 0 | 28390.01 | -1 | 28333.50 | 0.08 | 25.24 | 16.74 | 27.74 | -1 | L0S1 | L0S1
319273 | 2026-11-13 00:32:00 | 202611130 | 28365.33 | 20.918 | 28396.70 | 28333.95 | 0 | 1 | 0 | 1 | 0 | 28385.49 | -1 | 28319.50 | 0.10 | 25.70 | 15.61 | 30.08 | -1 | L0S1 | L0S1
319274 | 2026-11-13 00:36:01 | 202611130 | 28362.83 | 20.897 | 28394.17 | 28331.48 | 0 | 1 | 0 | 2 | 0 | 28378.89 | -1 | 28314.00 | 0.12 | 26.31 | 14.93 | 30.48 | -1 | L0S1 | L0S1
319275 | 2026-11-13 00:40:00 | 202611130 | 28360.53 | 21.067 | 28392.13 | 28328.93 | 0 | 1 | 0 | 3 | -1 | 28371.10 | -1 | 28314.00 | 0.12 | 25.87 | 18.46 | 27.74 | -1 | L0S1 | L0S1
319276 | 2026-11-13 00:44:00 | 202611130 | 28358.10 | 20.280 | 28388.52 | 28327.68 | 0 | 0 | 0 | 0 | 0 | 28364.25 | -1 | 28314.00 | 0.12 | 25.46 | 17.30 | 26.00 | -1 | L0S1 | L0S1
319277 | 2026-11-13 00:48:01 | 202611130 | 28354.69 | 19.513 | 28383.96 | 28325.42 | 0 | 1 | 0 | 1 | 0 | 28358.22 | -1 | 28309.75 | 0.14 | 25.48 | 15.96 | 27.05 | -1 | L0S1 | L0S1
319278 | 2026-11-13 00:52:00 | 202611130 | 28351.94 | 21.943 | 28384.86 | 28319.03 | 0 | 1 | 0 | 2 | 0 | 28351.43 | -1 | 28291.50 | 0.16 | 26.15 | 14.91 | 30.87 | -1 | L0S1 | L0S1
319279 | 2026-11-13 00:56:00 | 202611130 | 28349.05 | 26.874 | 28389.36 | 28308.74 | 0 | 1 | 0 | 3 | -1 | 28341.84 | -1 | 28265.00 | 0.18 | 27.52 | 13.38 | 35.57 | -1 | L0S1 | L0S1
```



## SPEC 1732Z (RDO2; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Dates 2026-11-06 and 2026-11-10 (inside the relay's NT8 tick files); tm240 time row (UTC epoch grid, closes at the nominal end or the first print of the next bucket).

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `tm240`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s30_T0_cd5`: target 120 pt, stop 30 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 3 eligible Asia signals listed (the date has 10 base signals in all sessions; the other 7 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_psar (value) | B_adx_di (value) | ALL | TAKEN
2026-11-05 18:20:00 | 317455 | E | -1 | -1 | PASS state-1 | PASS state-1 | PASS | TAKEN
2026-11-05 19:12:00 | 317468 | E | +1 | +1 | PASS state+1 | PASS state+1 | PASS | TAKEN
2026-11-05 21:12:00 | 317498 | E | +1 | +1 | PASS state+1 | PASS state+1 | PASS | TAKEN
```
##### trading date 20261110: 5 eligible Asia signals listed (the date has 14 base signals in all sessions; the other 9 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_psar (value) | B_adx_di (value) | ALL | TAKEN
2026-11-09 19:52:00 | 318168 | E | -1 | -1 | PASS state-1 | PASS state-1 | PASS | TAKEN
2026-11-09 20:16:00 | 318174 | E | -1 | -1 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-09 22:36:00 | 318209 | E | -1 | -1 | PASS state-1 | BLOCK state+1 | BLOCK | -
2026-11-10 00:24:00 | 318236 | E | +1 | +1 | PASS state+1 | PASS state+1 | PASS | TAKEN
2026-11-10 00:44:00 | 318241 | E | +1 | +1 | PASS state+1 | PASS state+1 | PASS | -
```

