# KO_PACK_7: BOTH10: 15-second TIME bars, own-book loose-wall break (INVERSE, both sides) + VWAP + EMA200 + vol regime 800/1.5 + ADX/DI state, wide 120 / 30, no time exit (EX-PACKS, 2026-12-01; research only, nothing on live/execution servers)

Status: CANDIDATE from the knock-out programme (KNOCKOUT_BOTH_SIDED_ASIA.md, exact-engine table row 10 of 30): chosen on P0 (2026-05-13..11-13) from the Asia ladder population, passes net > 0 and >= 60% of P0 net per session in P1 and P2, long share 35-65% in P0-P2; exact engine all five periods positive: YES; both worst NQ quarters positive: YES. NOT A PURE BAR BOOK: the trigger levels are own-book (mbp-10 depth) wall lines, rebuilt every 15 s; the stored lines end 2026-10-30 and a live port needs the live depth feed (the relay should code it after the pure bar books, PACK_4 to PACK_6). Exact R/DD is low in P4 (+5,873 on DD 10,816). Selected after seeing all periods; not yet a build decision. Coding order set by the relay: KO_PACK_1, KO_PACK_3, then this pack.

## Exact-engine record (set TL3_HF_BOTH10_tm15, 1 lot, book MF1, fee $4.84/trade; exact runs end 2026-10-30) beside the tape estimator (this page's own run, to 2026-11-13)
| period | exact net $ / max DD $ / R/DD | tape trades | tape net $ | tape max DD $ | tape R/DD | tape longs net $ | tape shorts net $ |
|---|---|---|---|---|---|---|---|
| P0 | 12,929 / 6,702 / 1.9 | 172 | 29,813 | 9,639 | 3.09 | 24,288 | 5,525 |
| P1 | 19,187 / 9,562 / 2.0 | 184 | 19,148 | 10,129 | 1.89 | 13,671 | 5,477 |
| P2 | 11,944 / 5,746 / 2.1 | 199 | 17,899 | 6,147 | 2.91 | 24,315 | -6,417 |
| P3 | 10,591 / 5,801 / 1.8 | 202 | 14,117 | 5,203 | 2.71 | 4,774 | 9,343 |
| P4 | 5,873 / 10,816 / 0.5 | 211 | 10,019 | 8,923 | 1.12 | 11,124 | -1,105 |

Exact P0 longs / shorts net $: 3,148 / 9,781; worst NQ quarters (net $ of the cell): Aug-Oct 2023 3,589, Jan-Mar 2025 8,591; exact/tape ratio P0, P1, P2: 0.43, 1.00, 0.67. Periods: P0 2026-05-13..11-13, P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12.

## Definitions
Cell: row `tm15`, base `LAD_levels_book_walls_loose_break_native_25839_both_INV`, filter set `vwap+ema200+vr800_1.5+B_adx_di`, bracket `e_t120_s30_T0_cd5`.

## Bar row (own epoch-aligned time bars, th_swap/tbars.py + mk_tbars.py, stored /mnt/l2/l2vast/_major_sw/tbars/tm15/<YYYYMM>.parquet; columns o,h,l,c,v,dlt,t_close,sess_id; part = 0)
* tm15: 15-second bars on the UTC epoch grid, known at the nominal end or the first print of the next bar if later; builder code in KO_PACK_4.

## Triggers (grid registry modules, code/th_grid/<module>.py, signal_fn(bars, params) -> (side, bar_idx, sig_ts); edge events, evaluated on bar i with bars <= i)
* base_25839: trig_levels_book_walls_loose | break_native | {"n": 1, "k": 0.0} | mode both; the cell is the INVERSE (every signal side flipped).
## Filters (code/hf/hf_stack.build_words; all read AT THE SIGNAL BAR i close, causal, on the row's continuous bar series; long needs the condition true, short needs its mirror)
* vwap: close_i > trading-day VWAP of hlc3 (F["vw"]) long / < short.
* ema200: close_i > EMA(close, span=200, adjust=False) (short: <).
* vr800_1.5: ATR14_i / ATR800_i <= 1.5 (Wilder ewm alpha 1/n, adjust False).
* B_adx_di: trig_trend_adx_di.state_fn (DEFAULTS di_cross, len 14, width 20): state_i == +1 long / -1 short (side = the FLIPPED trade side).
## Tape-blocked signal rule and bracket (code/hf/hf_core.py walk_multi + block_acc, identical to gcore2.walk1 on 2,400 test trades)
* entry: market order stamped known_ts + 1 s, filled at the first print at/after it + measured slip (autopilot/BAR_SLIPPAGE_TABLE.csv, 2 lots, session x bar family: price rows 'rng', activity rows 'vol'); one position at a time per cell; a signal is skipped while a trade is open or within the cooldown: cd1 = no new entry on the bar in which the exit happened (entry bar index must exceed the exit bar), cd5 = 5 bars after the exit's bar; cap none.
* bracket: stop = first print at or through the stop level, exit print minus/plus 1 tick; target = first print one tick THROUGH the target level, exit at the level; T0 = no time exit, every trade flat at the session end (Asia 02:00 ET) at the last print -/+ 1 tick (bell); T<m> = time exit m minutes after the fill, first print after it.
* fee $4.84 per lot round trip (0.242 pt); points x $20.
* NOTE: in the exact engine the same events are injected through th_majorf/mf_inject (uw_inject style, native stop/target bracket, engine fills): the engine blocks while a position is open and applies its gates (taken ~60% of tape signals in the RV template).

## VECTORS (generated from the stored bar row + tape by code/hf/ko_pack.py on the tape-estimator trade list of this page's own run; the module state functions and filter bits are the ones the stacked run used)
### Trigger as coded
- module `th_grid/trig_levels_book_walls_loose.py`, `signal_fn(b, par)`, par = {"n": 1, "k": 0.0} with variant = `break_native`, mode `both`, side convention of this cell: INV (side flipped); base tag `LAD_levels_book_walls_loose_break_native_25839_both_INV`
- module docstring:
```

```
- row `tm15`: 5031752 bars
### Filters (mask M = 132101 binary 0b100000010000000101; a signal passes iff (word & M) == M; word = WL for long, WS for short)
- bit 0: session VWAP side (close > / < vw, vw = trading-day volume-weighted hlc3)
- bit 2: close vs EMA200
- bit 10: volatility regime: ATR14 (Wilder alpha 1/14) / ATR800 (Wilder alpha 1/800) <= 1.5 (same for both sides)
- bit 17: second trigger state trig_trend_adx_di: module.state_fn(b, DEFAULTS) == +1 long / -1 short; DEFAULTS={"variant": "di_cross", "len": 14, "width": 20}
- state is read at the SIGNAL BAR itself (index bar_idx = the bar whose closing print revealed the signal, known_ts); no look-ahead beyond that bar; part bars: only bars with part_ok & sess_ok & session code 0 (Asia) are eligible.
### Bracket / trade control (cell `e_t120_s30_T0_cd5`)
- family e: target 120 pt, stop 30 pt, time exit 0 min (0 = none, session end 02:00 ET flat), cooldown 5 completed bars after an exit, one position at a time, 1 lot; entry = first print >= known_ts + 1 s + measured slip (hf_core walk), stop fills at the first print at/through the level, target needs a print 1 tick THROUGH (HF_TGT_OFF=1); fee $4.84 per lot.
### Counts
- signals of the base trigger in Asia eligible bars: 37811; PASS the filter mask: 6113; trades in the tape list: 1344
### Last 30 PASSING signals, then the last 30 BLOCKED signals (state of each required condition; TAKEN = a trade exists in the tape list for that bar, else cooldown / open position / session rule)
```
2026-10-13 22:08:02 bar 4926505 side +1 o/h/l/c 30860.00/30861.75/30859.25/30859.75 dlt -8 vw 30802.69 ema100 30836.85 ema200 30825.82 ema500 30811.99 atr14 3.951 atr800 4.355 vr800 0.907 | b0=ok b2=ok b10=ok b17=ok | PASS -
2026-10-13 22:56:02 bar 4926694 side +1 o/h/l/c 30873.50/30873.50/30872.00/30872.00 dlt -3 vw 30809.20 ema100 30866.11 ema200 30858.82 ema500 30839.07 atr14 2.420 atr800 4.092 vr800 0.591 | b0=ok b2=ok b10=ok b17=ok | PASS -
2026-10-13 23:00:22 bar 4926711 side +1 o/h/l/c 30873.00/30874.25/30871.25/30871.25 dlt -1 vw 30809.52 ema100 30867.45 ema200 30860.70 ema500 30841.15 atr14 2.367 atr800 4.056 vr800 0.584 | b0=ok b2=ok b10=ok b17=ok | PASS -
2026-10-13 23:00:48 bar 4926713 side +1 o/h/l/c 30873.50/30873.50/30870.50/30871.00 dlt -2 vw 30809.55 ema100 30867.62 ema200 30860.91 ema500 30841.40 atr14 2.437 atr800 4.053 vr800 0.601 | b0=ok b2=ok b10=ok b17=ok | PASS -
2026-10-14 19:32:16 bar 4931387 side -1 o/h/l/c 29938.75/29950.00/29938.50/29947.25 dlt 23 vw 30023.17 ema100 29968.36 ema200 29987.86 ema500 30038.59 atr14 7.591 atr800 7.043 vr800 1.078 | b0=ok b2=ok b10=ok b17=ok | PASS TAKEN
2026-10-14 19:43:30 bar 4931432 side -1 o/h/l/c 29931.25/29936.75/29931.25/29935.75 dlt 14 vw 30017.86 ema100 29953.50 ema200 29972.03 ema500 30023.12 atr14 5.955 atr800 6.933 vr800 0.859 | b0=ok b2=ok b10=ok b17=ok | PASS -
2026-10-14 22:43:16 bar 4932151 side -1 o/h/l/c 29868.00/29871.25/29866.25/29870.50 dlt 17 vw 29964.96 ema100 29885.92 ema200 29896.54 ema500 29917.61 atr14 3.868 atr800 6.991 vr800 0.553 | b0=ok b2=ok b10=ok b17=ok | PASS TAKEN
2026-10-14 22:43:48 bar 4932153 side -1 o/h/l/c 29869.50/29871.75/29868.50/29871.75 dlt 1 vw 29964.93 ema100 29885.33 ema200 29896.03 ema500 29917.23 atr14 3.882 atr800 6.983 vr800 0.556 | b0=ok b2=ok b10=ok b17=ok | PASS -
2026-10-14 22:48:30 bar 4932172 side -1 o/h/l/c 29859.75/29867.75/29859.50/29867.25 dlt 70 vw 29964.16 ema100 29880.54 ema200 29891.57 ema500 29913.80 atr14 4.415 atr800 6.917 vr800 0.638 | b0=ok b2=ok b10=ok b17=ok | PASS -
2026-10-15 18:36:45 bar 4936682 side -1 o/h/l/c 30072.75/30085.75/30072.50/30085.75 dlt 49 vw 30104.42 ema100 30102.67 ema200 30110.04 ema500 30108.57 atr14 4.641 atr800 6.684 vr800 0.694 | b0=ok b2=ok b10=ok b17=ok | PASS TAKEN
2026-10-15 19:25:15 bar 4936876 side -1 o/h/l/c 30017.50/30024.50/30017.50/30023.25 dlt 22 vw 30072.34 ema100 30043.28 ema200 30058.85 ema500 30080.34 atr14 4.294 atr800 5.989 vr800 0.717 | b0=ok b2=ok b10=ok b17=ok | PASS -
2026-10-15 19:48:30 bar 4936969 side -1 o/h/l/c 29984.00/29993.50/29984.00/29992.00 dlt 21 vw 30053.86 ema100 30004.84 ema200 30023.34 ema500 30055.96 atr14 4.808 atr800 5.763 vr800 0.834 | b0=ok b2=ok b10=ok b17=ok | PASS -
2026-10-15 19:57:00 bar 4937003 side -1 o/h/l/c 29993.00/29996.00/29993.00/29996.00 dlt 12 vw 30049.59 ema100 29999.53 ema200 30014.85 ema500 30048.05 atr14 3.853 atr800 5.676 vr800 0.679 | b0=ok b2=ok b10=ok b17=ok | PASS -
2026-10-15 22:20:15 bar 4937576 side +1 o/h/l/c 30088.00/30088.50/30084.25/30084.50 dlt -9 vw 30037.68 ema100 30073.20 ema200 30067.56 ema500 30056.19 atr14 4.235 atr800 5.664 vr800 0.748 | b0=ok b2=ok b10=ok b17=ok | PASS TAKEN
2026-10-15 22:37:15 bar 4937644 side +1 o/h/l/c 30128.25/30129.50/30124.75/30125.50 dlt -12 vw 30041.79 ema100 30101.72 ema200 30088.39 ema500 30068.68 atr14 3.630 atr800 5.498 vr800 0.660 | b0=ok b2=ok b10=ok b17=ok | PASS -
2026-10-15 22:43:15 bar 4937668 side +1 o/h/l/c 30112.00/30112.00/30108.00/30108.00 dlt -16 vw 30042.99 ema100 30108.19 ema200 30094.92 ema500 30073.31 atr14 3.299 atr800 5.433 vr800 0.607 | b0=ok b2=ok b10=ok b17=ok | PASS -
2026-10-19 00:32:00 bar 4943615 side +1 o/h/l/c 29774.50/29777.25/29774.00/29774.25 dlt 1 vw 29637.02 ema100 29774.44 ema200 29772.78 ema500 29754.47 atr14 2.986 atr800 4.779 vr800 0.625 | b0=ok b2=ok b10=ok b17=ok | PASS TAKEN
2026-10-19 18:29:34 bar 4947680 side +1 o/h/l/c 29783.25/29784.25/29782.50/29783.50 dlt -7 vw 29767.36 ema100 29769.90 ema200 29762.20 ema500 29760.54 atr14 2.727 atr800 5.846 vr800 0.466 | b0=ok b2=ok b10=ok b17=ok | PASS TAKEN
2026-10-19 18:35:19 bar 4947703 side +1 o/h/l/c 29785.75/29785.75/29783.75/29784.75 dlt -12 vw 29769.29 ema100 29775.59 ema200 29766.94 ema500 29762.71 atr14 2.060 atr800 5.738 vr800 0.359 | b0=ok b2=ok b10=ok b17=ok | PASS -
2026-10-21 18:19:30 bar 4958672 side -1 o/h/l/c 29851.00/29857.00/29848.75/29855.50 dlt 29 vw 29903.52 ema100 29918.59 ema200 29949.20 ema500 29982.22 atr14 6.510 atr800 7.174 vr800 0.907 | b0=ok b2=ok b10=ok b17=ok | PASS TAKEN
2026-10-22 00:06:00 bar 4960058 side -1 o/h/l/c 29617.75/29621.75/29617.75/29618.25 dlt 15 vw 29766.76 ema100 29631.11 ema200 29642.86 ema500 29675.71 atr14 4.415 atr800 5.717 vr800 0.772 | b0=ok b2=ok b10=ok b17=ok | PASS TAKEN
2026-10-22 18:45:00 bar 4964293 side -1 o/h/l/c 29118.25/29121.00/29118.25/29121.00 dlt 11 vw 29129.72 ema100 29126.01 ema200 29126.36 ema500 29127.36 atr14 4.075 atr800 7.895 vr800 0.516 | b0=ok b2=ok b10=ok b17=ok | PASS TAKEN
2026-10-27 23:10:45 bar 4981893 side +1 o/h/l/c 29905.50/29906.50/29903.00/29903.75 dlt -13 vw 29849.21 ema100 29892.68 ema200 29884.71 ema500 29870.92 atr14 3.071 atr800 4.340 vr800 0.707 | b0=ok b2=ok b10=ok b17=ok | PASS TAKEN
2026-10-28 19:12:15 bar 4986456 side +1 o/h/l/c 29722.25/29726.50/29721.50/29722.75 dlt -9 vw 29685.00 ema100 29684.83 ema200 29681.62 ema500 29726.53 atr14 6.632 atr800 9.895 vr800 0.670 | b0=ok b2=ok b10=ok b17=ok | PASS TAKEN
2026-10-28 19:13:00 bar 4986459 side +1 o/h/l/c 29725.25/29727.75/29724.25/29724.50 dlt 4 vw 29685.13 ema100 29687.14 ema200 29682.89 ema500 29726.51 atr14 5.936 atr800 9.869 vr800 0.601 | b0=ok b2=ok b10=ok b17=ok | PASS -
2026-10-29 00:56:30 bar 4987832 side +1 o/h/l/c 29646.75/29647.75/29644.25/29644.75 dlt -17 vw 29635.53 ema100 29619.38 ema200 29604.85 ema500 29587.69 atr14 4.404 atr800 6.747 vr800 0.653 | b0=ok b2=ok b10=ok b17=ok | PASS TAKEN
2026-10-30 00:24:16 bar 4993223 side +1 o/h/l/c 28996.50/28996.75/28991.75/28991.75 dlt -67 vw 28964.79 ema100 28962.19 ema200 28949.63 ema500 28933.77 atr14 4.163 atr800 6.767 vr800 0.615 | b0=ok b2=ok b10=ok b17=ok | PASS TAKEN
2026-11-05 19:00:30 bar 4998888 side +1 o/h/l/c 26643.75/26643.75/26622.00/26625.00 dlt 3 vw 26547.65 ema100 26568.22 ema200 26569.68 ema500 26636.27 atr14 21.828 atr800 19.470 vr800 1.121 | b0=ok b2=ok b10=ok b17=ok | PASS TAKEN
2026-11-11 22:25:30 bar 5021780 side -1 o/h/l/c 28238.25/28241.25/28238.25/28241.25 dlt 14 vw 28248.87 ema100 28283.65 ema200 28294.74 ema500 28294.42 atr14 5.564 atr800 7.128 vr800 0.781 | b0=ok b2=ok b10=ok b17=ok | PASS TAKEN
2026-11-13 00:20:01 bar 5027751 side -1 o/h/l/c 28346.00/28352.25/28345.25/28352.25 dlt 21 vw 28481.25 ema100 28366.04 ema200 28368.33 ema500 28390.02 atr14 5.135 atr800 6.415 vr800 0.800 | b0=ok b2=ok b10=ok b17=ok | PASS TAKEN
--- blocked ---
2026-10-27 23:25:31 bar 4981952 side +1 o/h/l/c 29916.75/29918.00/29916.50/29916.75 dlt 10 vw 29851.21 ema100 29906.51 ema200 29897.01 ema500 29879.58 atr14 2.572 atr800 4.257 vr800 0.604 | b0=ok b2=ok b10=ok b17=NO | BLOCK -
2026-10-27 23:26:01 bar 4981954 side -1 o/h/l/c 29918.00/29920.00/29917.25/29919.00 dlt 14 vw 29851.27 ema100 29906.96 ema200 29897.42 ema500 29879.88 atr14 2.532 atr800 4.252 vr800 0.595 | b0=NO b2=NO b10=ok b17=ok | BLOCK -
2026-10-28 00:40:30 bar 4982252 side -1 o/h/l/c 29899.75/29900.75/29899.50/29900.00 dlt 0 vw 29863.45 ema100 29915.34 ema200 29919.60 ema500 29910.61 atr14 3.478 atr800 3.875 vr800 0.898 | b0=NO b2=ok b10=ok b17=ok | BLOCK -
2026-10-28 01:12:18 bar 4982379 side +1 o/h/l/c 29904.75/29905.00/29899.50/29900.00 dlt -12 vw 29865.06 ema100 29895.94 ema200 29901.76 ema500 29904.52 atr14 3.163 atr800 3.741 vr800 0.845 | b0=ok b2=NO b10=ok b17=NO | BLOCK -
2026-10-28 01:13:00 bar 4982382 side -1 o/h/l/c 29902.75/29907.00/29902.75/29905.50 dlt 12 vw 29865.10 ema100 29896.37 ema200 29901.81 ema500 29904.50 atr14 3.273 atr800 3.741 vr800 0.875 | b0=NO b2=NO b10=ok b17=ok | BLOCK -
2026-10-28 19:01:15 bar 4986412 side +1 o/h/l/c 29653.50/29658.25/29647.75/29649.00 dlt -14 vw 29681.63 ema100 29652.59 ema200 29668.70 ema500 29731.00 atr14 6.789 atr800 10.045 vr800 0.676 | b0=NO b2=NO b10=ok b17=ok | BLOCK -
2026-10-28 19:01:45 bar 4986414 side -1 o/h/l/c 29652.25/29661.75/29652.25/29661.50 dlt 34 vw 29681.34 ema100 29652.72 ema200 29668.44 ema500 29730.40 atr14 7.206 atr800 10.044 vr800 0.717 | b0=ok b2=ok b10=ok b17=NO | BLOCK -
2026-10-28 19:12:49 bar 4986458 side -1 o/h/l/c 29724.75/29728.00/29724.25/29725.50 dlt 3 vw 29685.09 ema100 29686.38 ema200 29682.47 ema500 29726.52 atr14 6.123 atr800 9.877 vr800 0.620 | b0=NO b2=NO b10=ok b17=NO | BLOCK -
2026-10-29 22:30:15 bar 4992767 side -1 o/h/l/c 28888.75/28892.00/28888.75/28892.00 dlt 11 vw 28978.67 ema100 28879.46 ema200 28877.64 ema500 28918.81 atr14 5.309 atr800 7.967 vr800 0.666 | b0=ok b2=NO b10=ok b17=NO | BLOCK -
2026-10-29 22:30:31 bar 4992768 side +1 o/h/l/c 28892.50/28896.00/28889.75/28889.75 dlt 5 vw 28978.58 ema100 28879.67 ema200 28877.76 ema500 28918.69 atr14 5.376 atr800 7.965 vr800 0.675 | b0=NO b2=ok b10=ok b17=ok | BLOCK -
2026-10-29 22:30:46 bar 4992769 side -1 o/h/l/c 28891.00/28894.00/28889.75/28891.75 dlt 5 vw 28978.53 ema100 28879.91 ema200 28877.90 ema500 28918.58 atr14 5.296 atr800 7.960 vr800 0.665 | b0=ok b2=NO b10=ok b17=NO | BLOCK -
2026-10-29 22:31:00 bar 4992770 side +1 o/h/l/c 28892.75/28893.00/28887.25/28888.25 dlt -10 vw 28978.43 ema100 28880.07 ema200 28878.00 ema500 28918.46 atr14 5.328 atr800 7.957 vr800 0.670 | b0=NO b2=ok b10=ok b17=ok | BLOCK -
2026-11-05 19:00:15 bar 4998887 side -1 o/h/l/c 26623.50/26672.50/26623.25/26645.75 dlt 66 vw 26547.16 ema100 26567.07 ema200 26569.13 ema500 26636.32 atr14 21.680 atr800 19.464 vr800 1.114 | b0=NO b2=NO b10=ok b17=NO | BLOCK -
2026-11-05 19:01:00 bar 4998890 side -1 o/h/l/c 26636.75/26644.75/26621.25/26639.50 dlt -53 vw 26548.31 ema100 26570.93 ema200 26571.02 ema500 26636.28 atr14 22.158 atr800 19.482 vr800 1.137 | b0=NO b2=NO b10=ok b17=NO | BLOCK -
2026-11-09 23:24:31 bar 5010981 side -1 o/h/l/c 27940.50/27947.25/27940.50/27946.50 dlt 42 vw 27994.26 ema100 27913.34 ema200 27917.10 ema500 27944.65 atr14 5.955 atr800 6.134 vr800 0.971 | b0=ok b2=NO b10=ok b17=NO | BLOCK -
2026-11-09 23:25:02 bar 5010983 side +1 o/h/l/c 27945.75/27947.25/27943.75/27943.75 dlt -8 vw 27994.21 ema100 27914.56 ema200 27917.64 ema500 27944.65 atr14 5.518 atr800 6.126 vr800 0.901 | b0=NO b2=ok b10=ok b17=ok | BLOCK -
2026-11-10 18:24:15 bar 5015298 side -1 o/h/l/c 27954.25/27962.75/27949.50/27962.75 dlt 53 vw 27901.06 ema100 27911.79 ema200 27896.33 ema500 27856.65 atr14 7.683 atr800 9.066 vr800 0.847 | b0=NO b2=NO b10=ok b17=ok | BLOCK -
2026-11-10 20:29:45 bar 5015798 side -1 o/h/l/c 28050.50/28053.50/28050.50/28052.75 dlt 24 vw 27969.79 ema100 28018.39 ema200 28003.08 ema500 27969.51 atr14 4.800 atr800 7.566 vr800 0.634 | b0=NO b2=NO b10=ok b17=NO | BLOCK -
2026-11-10 22:11:15 bar 5016203 side -1 o/h/l/c 28157.25/28171.50/28156.25/28168.25 dlt 54 vw 28034.78 ema100 28124.48 ema200 28112.29 ema500 28078.86 atr14 6.439 atr800 6.828 vr800 0.943 | b0=NO b2=NO b10=ok b17=NO | BLOCK -
2026-11-10 23:30:15 bar 5016519 side -1 o/h/l/c 28215.00/28217.00/28214.00/28216.50 dlt 14 vw 28063.17 ema100 28197.90 ema200 28189.89 ema500 28157.37 atr14 3.478 atr800 5.888 vr800 0.591 | b0=NO b2=NO b10=ok b17=NO | BLOCK -
2026-11-11 01:01:00 bar 5016882 side -1 o/h/l/c 28243.50/28253.50/28241.00/28251.50 dlt 109 vw 28089.30 ema100 28233.88 ema200 28226.77 ema500 28206.69 atr14 4.245 atr800 5.073 vr800 0.837 | b0=NO b2=NO b10=ok b17=NO | BLOCK -
2026-11-11 19:00:00 bar 5020958 side +1 o/h/l/c 28201.75/28206.25/28196.25/28197.75 dlt -23 vw 28218.93 ema100 28221.32 ema200 28243.10 ema500 28325.28 atr14 8.326 atr800 8.427 vr800 0.988 | b0=NO b2=NO b10=ok b17=ok | BLOCK -
2026-11-11 21:45:15 bar 5021619 side +1 o/h/l/c 28299.50/28300.25/28288.25/28289.25 dlt -45 vw 28243.82 ema100 28325.56 ema200 28318.37 ema500 28296.01 atr14 6.190 atr800 7.469 vr800 0.829 | b0=ok b2=NO b10=ok b17=ok | BLOCK -
2026-11-11 22:17:31 bar 5021748 side -1 o/h/l/c 28282.00/28289.75/28282.00/28289.75 dlt 93 vw 28248.47 ema100 28301.61 ema200 28305.88 ema500 28298.27 atr14 5.680 atr800 7.188 vr800 0.790 | b0=NO b2=ok b10=ok b17=ok | BLOCK -
2026-11-11 22:26:01 bar 5021782 side +1 o/h/l/c 28242.50/28243.25/28236.50/28239.25 dlt -6 vw 28248.87 ema100 28281.94 ema200 28293.66 ema500 28293.98 atr14 5.578 atr800 7.124 vr800 0.783 | b0=NO b2=NO b10=ok b17=NO | BLOCK -
2026-11-12 00:11:17 bar 5022202 side +1 o/h/l/c 28203.00/28204.00/28198.50/28199.25 dlt -15 vw 28246.24 ema100 28209.74 ema200 28219.19 ema500 28239.52 atr14 5.758 atr800 6.241 vr800 0.923 | b0=NO b2=NO b10=ok b17=ok | BLOCK -
2026-11-12 00:11:30 bar 5022203 side -1 o/h/l/c 28199.75/28203.25/28199.75/28201.75 dlt -3 vw 28246.23 ema100 28209.58 ema200 28219.02 ema500 28239.37 atr14 5.632 atr800 6.238 vr800 0.903 | b0=ok b2=ok b10=ok b17=NO | BLOCK -
2026-11-12 00:11:46 bar 5022204 side +1 o/h/l/c 28201.00/28201.00/28197.50/28197.50 dlt -13 vw 28246.22 ema100 28209.35 ema200 28218.80 ema500 28239.21 atr14 5.534 atr800 6.236 vr800 0.887 | b0=NO b2=NO b10=ok b17=ok | BLOCK -
2026-11-13 00:03:00 bar 5027683 side +1 o/h/l/c 28355.00/28355.00/28349.50/28351.25 dlt -34 vw 28484.41 ema100 28370.53 ema200 28371.91 ema500 28397.95 atr14 5.781 atr800 6.506 vr800 0.889 | b0=NO b2=NO b10=ok b17=NO | BLOCK -
2026-11-13 00:19:15 bar 5027748 side +1 o/h/l/c 28350.00/28352.75/28347.00/28349.50 dlt -6 vw 28481.62 ema100 28367.14 ema200 28368.94 ema500 28390.53 atr14 4.993 atr800 6.418 vr800 0.778 | b0=NO b2=NO b10=ok b17=NO | BLOCK -
```
### 60 bars ending at the last PASS signal bar (2026-11-13 00:20:01): every intermediate value
```
bar | close ts ET | o | h | l | c | dlt | vw | ema100 | ema200 | ema500 | tr | atr14 | atr800 | vr800 | supertrend | macd | psar | adx_di | heikin | hma_turn | kama | ma_ema
5027692 | 2026-11-13 00:05:15 | 28365.75 | 28365.75 | 28360.25 | 28360.25 | -7 | 28483.84 | 28369.02 | 28370.99 | 28396.65 | 7.50 | 6.171 | 6.507 | 0.948 | +1 +1 +1 -1 +1 +1 -1 -1
5027693 | 2026-11-13 00:05:30 | 28360.50 | 28360.75 | 28355.00 | 28355.00 | -8 | 28483.79 | 28368.74 | 28370.83 | 28396.49 | 5.75 | 6.141 | 6.506 | 0.944 | +1 +1 +1 -1 +1 -1 -1 -1
5027694 | 2026-11-13 00:05:45 | 28356.50 | 28357.00 | 28353.00 | 28356.00 | -11 | 28483.74 | 28368.49 | 28370.68 | 28396.32 | 4.00 | 5.988 | 6.503 | 0.921 | +1 +1 -1 -1 -1 -1 -1 -1
5027695 | 2026-11-13 00:06:01 | 28359.50 | 28362.25 | 28357.75 | 28360.75 | 6 | 28483.70 | 28368.34 | 28370.58 | 28396.18 | 6.25 | 6.007 | 6.502 | 0.924 | +1 +1 -1 -1 -1 -1 -1 -1
5027696 | 2026-11-13 00:06:15 | 28360.75 | 28362.50 | 28357.25 | 28362.50 | -5 | 28483.68 | 28368.22 | 28370.50 | 28396.05 | 5.25 | 5.953 | 6.501 | 0.916 | +1 +1 -1 -1 -1 -1 +1 +1
5027697 | 2026-11-13 00:06:32 | 28361.25 | 28363.75 | 28360.25 | 28360.25 | -7 | 28483.64 | 28368.06 | 28370.40 | 28395.90 | 3.50 | 5.778 | 6.497 | 0.889 | +1 +1 -1 -1 +1 -1 -1 -1
5027698 | 2026-11-13 00:06:48 | 28358.75 | 28361.00 | 28357.25 | 28361.00 | 10 | 28483.61 | 28367.92 | 28370.31 | 28395.76 | 3.75 | 5.633 | 6.494 | 0.867 | +1 +1 -1 -1 +1 -1 -1 +1
5027699 | 2026-11-13 00:07:00 | 28361.00 | 28361.25 | 28357.00 | 28357.00 | -2 | 28483.60 | 28367.71 | 28370.17 | 28395.61 | 4.25 | 5.534 | 6.491 | 0.853 | +1 +1 -1 -1 +1 -1 -1 -1
5027700 | 2026-11-13 00:07:19 | 28357.00 | 28358.00 | 28352.75 | 28356.75 | -17 | 28483.54 | 28367.49 | 28370.04 | 28395.45 | 5.25 | 5.514 | 6.489 | 0.850 | +1 +1 -1 -1 -1 -1 -1 -1
5027701 | 2026-11-13 00:07:31 | 28355.75 | 28361.50 | 28353.50 | 28361.50 | 14 | 28483.49 | 28367.37 | 28369.96 | 28395.32 | 8.00 | 5.691 | 6.491 | 0.877 | +1 +1 -1 -1 -1 +1 +1 +1
5027702 | 2026-11-13 00:07:45 | 28360.25 | 28360.50 | 28357.25 | 28357.25 | 1 | 28483.46 | 28367.17 | 28369.83 | 28395.17 | 4.25 | 5.588 | 6.488 | 0.861 | +1 +1 -1 -1 -1 -1 -1 -1
5027703 | 2026-11-13 00:08:01 | 28357.75 | 28357.75 | 28354.00 | 28354.25 | -4 | 28483.44 | 28366.91 | 28369.67 | 28395.00 | 3.75 | 5.457 | 6.485 | 0.841 | +1 -1 -1 -1 -1 -1 -1 -1
5027704 | 2026-11-13 00:08:15 | 28355.25 | 28358.50 | 28354.75 | 28358.50 | 4 | 28483.40 | 28366.75 | 28369.56 | 28394.86 | 4.25 | 5.371 | 6.482 | 0.829 | +1 -1 -1 -1 -1 -1 -1 -1
5027705 | 2026-11-13 00:08:36 | 28358.50 | 28360.75 | 28356.25 | 28357.25 | 2 | 28483.36 | 28366.56 | 28369.44 | 28394.71 | 4.50 | 5.309 | 6.480 | 0.819 | +1 -1 -1 -1 -1 -1 -1 -1
5027706 | 2026-11-13 00:08:46 | 28356.25 | 28356.50 | 28355.50 | 28355.50 | 0 | 28483.35 | 28366.34 | 28369.30 | 28394.55 | 1.75 | 5.054 | 6.474 | 0.781 | +1 -1 -1 -1 -1 -1 -1 -1
5027707 | 2026-11-13 00:09:02 | 28358.50 | 28362.25 | 28358.50 | 28358.50 | 4 | 28483.30 | 28366.18 | 28369.19 | 28394.41 | 6.75 | 5.176 | 6.474 | 0.799 | +1 +1 -1 -1 -1 +1 -1 -1
5027708 | 2026-11-13 00:09:16 | 28356.50 | 28357.00 | 28355.25 | 28355.50 | -2 | 28483.27 | 28365.97 | 28369.06 | 28394.25 | 3.25 | 5.038 | 6.470 | 0.779 | +1 -1 -1 -1 -1 -1 -1 -1
5027709 | 2026-11-13 00:09:31 | 28354.75 | 28357.50 | 28352.75 | 28357.50 | -5 | 28483.26 | 28365.81 | 28368.94 | 28394.11 | 4.75 | 5.017 | 6.468 | 0.776 | +1 +1 -1 -1 -1 -1 -1 -1
5027710 | 2026-11-13 00:09:47 | 28356.25 | 28362.25 | 28356.25 | 28362.25 | 6 | 28483.23 | 28365.74 | 28368.88 | 28393.98 | 6.00 | 5.088 | 6.467 | 0.787 | +1 +1 -1 -1 -1 +1 +1 +1
5027711 | 2026-11-13 00:10:00 | 28363.25 | 28376.00 | 28363.25 | 28375.50 | 24 | 28483.17 | 28365.93 | 28368.94 | 28393.90 | 13.75 | 5.706 | 6.476 | 0.881 | +1 +1 +1 -1 -1 +1 +1 +1
5027712 | 2026-11-13 00:10:16 | 28375.25 | 28378.75 | 28371.50 | 28377.75 | 9 | 28483.12 | 28366.16 | 28369.03 | 28393.84 | 7.25 | 5.817 | 6.477 | 0.898 | +1 +1 +1 -1 +1 +1 +1 +1
5027713 | 2026-11-13 00:10:30 | 28378.25 | 28379.00 | 28373.25 | 28373.25 | 16 | 28483.05 | 28366.30 | 28369.07 | 28393.76 | 5.75 | 5.812 | 6.476 | 0.897 | +1 +1 +1 -1 +1 +1 +1 +1
5027714 | 2026-11-13 00:10:45 | 28373.25 | 28376.00 | 28372.00 | 28376.00 | 2 | 28483.01 | 28366.49 | 28369.14 | 28393.69 | 4.00 | 5.682 | 6.473 | 0.878 | +1 +1 +1 -1 +1 +1 +1 +1
5027715 | 2026-11-13 00:11:00 | 28377.50 | 28377.75 | 28370.00 | 28370.00 | -14 | 28482.96 | 28366.56 | 28369.15 | 28393.59 | 7.75 | 5.830 | 6.475 | 0.900 | +1 +1 +1 -1 +1 +1 +1 +1
5027716 | 2026-11-13 00:11:15 | 28368.50 | 28369.50 | 28366.00 | 28366.00 | -7 | 28482.92 | 28366.55 | 28369.12 | 28393.48 | 4.00 | 5.699 | 6.472 | 0.881 | +1 +1 +1 -1 +1 +1 +1 +1
5027717 | 2026-11-13 00:11:30 | 28367.75 | 28378.75 | 28367.75 | 28378.25 | -5 | 28482.87 | 28366.78 | 28369.21 | 28393.42 | 12.75 | 6.203 | 6.480 | 0.957 | +1 +1 +1 -1 +1 +1 +1 +1
5027718 | 2026-11-13 00:11:45 | 28378.50 | 28383.25 | 28377.50 | 28381.50 | 10 | 28482.82 | 28367.08 | 28369.33 | 28393.37 | 5.75 | 6.171 | 6.479 | 0.952 | +1 +1 +1 -1 +1 +1 +1 +1
5027719 | 2026-11-13 00:12:01 | 28380.00 | 28380.00 | 28373.00 | 28373.25 | 8 | 28482.77 | 28367.20 | 28369.37 | 28393.29 | 8.50 | 6.337 | 6.481 | 0.978 | +1 +1 +1 -1 +1 +1 +1 +1
5027720 | 2026-11-13 00:12:15 | 28375.75 | 28381.75 | 28375.75 | 28381.75 | 8 | 28482.75 | 28367.49 | 28369.49 | 28393.25 | 8.50 | 6.492 | 6.484 | 1.001 | +1 +1 +1 -1 +1 +1 +1 +1
5027721 | 2026-11-13 00:12:30 | 28380.50 | 28380.50 | 28376.50 | 28376.50 | -7 | 28482.73 | 28367.67 | 28369.56 | 28393.18 | 5.25 | 6.403 | 6.482 | 0.988 | +1 +1 +1 -1 +1 +1 +1 +1
5027722 | 2026-11-13 00:12:47 | 28374.25 | 28377.75 | 28372.50 | 28377.75 | -5 | 28482.71 | 28367.86 | 28369.64 | 28393.12 | 5.25 | 6.320 | 6.481 | 0.975 | +1 +1 +1 -1 +1 +1 +1 +1
5027723 | 2026-11-13 00:13:00 | 28377.50 | 28377.50 | 28375.25 | 28375.25 | -2 | 28482.71 | 28368.01 | 28369.70 | 28393.05 | 2.50 | 6.048 | 6.476 | 0.934 | +1 +1 +1 -1 +1 -1 +1 +1
5027724 | 2026-11-13 00:13:17 | 28378.00 | 28378.00 | 28375.00 | 28375.00 | -2 | 28482.70 | 28368.15 | 28369.75 | 28392.98 | 3.00 | 5.830 | 6.471 | 0.901 | +1 +1 +1 -1 -1 -1 +1 +1
5027725 | 2026-11-13 00:13:35 | 28377.00 | 28378.25 | 28374.50 | 28374.50 | 3 | 28482.68 | 28368.28 | 28369.80 | 28392.90 | 3.75 | 5.681 | 6.468 | 0.878 | +1 -1 +1 -1 -1 -1 +1 +1
5027726 | 2026-11-13 00:13:45 | 28373.00 | 28373.00 | 28365.50 | 28368.00 | -17 | 28482.64 | 28368.27 | 28369.78 | 28392.80 | 9.00 | 5.918 | 6.471 | 0.915 | +1 -1 -1 -1 -1 -1 +1 -1
5027727 | 2026-11-13 00:14:00 | 28366.00 | 28370.00 | 28365.00 | 28370.00 | -4 | 28482.60 | 28368.30 | 28369.78 | 28392.71 | 5.00 | 5.853 | 6.469 | 0.905 | +1 -1 -1 -1 -1 -1 +1 -1
5027728 | 2026-11-13 00:14:15 | 28368.50 | 28369.25 | 28366.75 | 28369.00 | -11 | 28482.58 | 28368.32 | 28369.78 | 28392.62 | 3.25 | 5.667 | 6.465 | 0.877 | +1 -1 -1 -1 -1 -1 +1 -1
5027729 | 2026-11-13 00:14:30 | 28370.00 | 28377.25 | 28370.00 | 28376.75 | 17 | 28482.55 | 28368.48 | 28369.85 | 28392.55 | 8.25 | 5.851 | 6.468 | 0.905 | +1 -1 -1 -1 -1 -1 +1 +1
5027730 | 2026-11-13 00:14:53 | 28375.75 | 28378.75 | 28375.75 | 28376.00 | -2 | 28482.53 | 28368.63 | 28369.91 | 28392.49 | 3.00 | 5.648 | 6.463 | 0.874 | +1 -1 -1 -1 -1 +1 +1 +1
5027731 | 2026-11-13 00:15:01 | 28375.75 | 28378.50 | 28375.00 | 28375.00 | 5 | 28482.50 | 28368.76 | 28369.96 | 28392.42 | 3.50 | 5.494 | 6.460 | 0.851 | +1 -1 -1 -1 +1 +1 +1 +1
5027732 | 2026-11-13 00:15:16 | 28374.00 | 28374.00 | 28371.50 | 28371.50 | -3 | 28482.50 | 28368.81 | 28369.97 | 28392.33 | 3.50 | 5.352 | 6.456 | 0.829 | +1 -1 -1 -1 +1 +1 +1 -1
5027733 | 2026-11-13 00:15:30 | 28371.25 | 28373.75 | 28370.50 | 28370.75 | 6 | 28482.47 | 28368.85 | 28369.98 | 28392.25 | 3.25 | 5.202 | 6.452 | 0.806 | +1 -1 -1 -1 +1 +1 +1 -1
5027734 | 2026-11-13 00:15:47 | 28373.75 | 28376.75 | 28373.50 | 28373.50 | -2 | 28482.43 | 28368.94 | 28370.02 | 28392.17 | 6.00 | 5.259 | 6.451 | 0.815 | +1 -1 -1 -1 +1 +1 +1 +1
5027735 | 2026-11-13 00:16:00 | 28373.00 | 28373.00 | 28369.25 | 28371.75 | 5 | 28482.40 | 28369.00 | 28370.03 | 28392.09 | 4.25 | 5.187 | 6.448 | 0.804 | +1 -1 -1 -1 +1 +1 +1 -1
5027736 | 2026-11-13 00:16:18 | 28370.75 | 28371.00 | 28369.50 | 28370.25 | -3 | 28482.39 | 28369.02 | 28370.04 | 28392.00 | 2.25 | 4.977 | 6.443 | 0.772 | +1 -1 -1 -1 +1 -1 +1 -1
5027737 | 2026-11-13 00:16:31 | 28366.50 | 28367.50 | 28365.00 | 28365.50 | -7 | 28482.36 | 28368.95 | 28369.99 | 28391.90 | 5.25 | 4.996 | 6.442 | 0.776 | +1 -1 -1 -1 -1 -1 -1 -1
5027738 | 2026-11-13 00:16:45 | 28367.00 | 28369.25 | 28365.25 | 28365.25 | 3 | 28482.34 | 28368.88 | 28369.94 | 28391.79 | 4.00 | 4.925 | 6.439 | 0.765 | +1 -1 -1 -1 -1 -1 -1 -1
5027739 | 2026-11-13 00:17:00 | 28364.50 | 28366.00 | 28363.00 | 28364.25 | -5 | 28482.28 | 28368.79 | 28369.89 | 28391.68 | 3.00 | 4.788 | 6.434 | 0.744 | +1 -1 -1 -1 -1 -1 -1 -1
5027740 | 2026-11-13 00:17:19 | 28365.00 | 28365.25 | 28364.00 | 28364.50 | 6 | 28482.27 | 28368.70 | 28369.83 | 28391.57 | 1.25 | 4.535 | 6.428 | 0.706 | +1 -1 -1 -1 -1 -1 -1 -1
5027741 | 2026-11-13 00:17:31 | 28367.25 | 28367.50 | 28367.25 | 28367.50 | 2 | 28482.27 | 28368.68 | 28369.81 | 28391.48 | 3.00 | 4.425 | 6.424 | 0.689 | +1 -1 -1 -1 -1 -1 +1 -1
5027742 | 2026-11-13 00:17:45 | 28368.25 | 28370.25 | 28366.50 | 28368.75 | 5 | 28482.23 | 28368.68 | 28369.80 | 28391.39 | 3.75 | 4.377 | 6.420 | 0.682 | +1 -1 -1 -1 -1 -1 +1 -1
5027743 | 2026-11-13 00:18:01 | 28368.50 | 28368.50 | 28364.25 | 28364.25 | -5 | 28482.22 | 28368.59 | 28369.74 | 28391.28 | 4.50 | 4.386 | 6.418 | 0.683 | +1 -1 -1 -1 -1 -1 -1 -1
5027744 | 2026-11-13 00:18:16 | 28364.25 | 28366.00 | 28362.25 | 28362.25 | -13 | 28482.18 | 28368.47 | 28369.67 | 28391.16 | 3.75 | 4.341 | 6.415 | 0.677 | +1 -1 -1 -1 -1 -1 -1 -1
5027745 | 2026-11-13 00:18:30 | 28362.50 | 28363.50 | 28351.25 | 28351.50 | -34 | 28482.08 | 28368.13 | 28369.49 | 28391.00 | 12.25 | 4.905 | 6.422 | 0.764 | -1 -1 -1 -1 -1 -1 -1 -1
5027746 | 2026-11-13 00:18:50 | 28351.25 | 28356.25 | 28351.00 | 28353.00 | -5 | 28482.01 | 28367.83 | 28369.32 | 28390.85 | 5.25 | 4.930 | 6.420 | 0.768 | -1 -1 -1 -1 -1 -1 -1 -1
5027747 | 2026-11-13 00:19:00 | 28350.50 | 28352.25 | 28348.00 | 28350.75 | -50 | 28481.82 | 28367.49 | 28369.14 | 28390.69 | 5.00 | 4.935 | 6.419 | 0.769 | -1 -1 -1 -1 -1 -1 -1 -1
5027748 | 2026-11-13 00:19:15 | 28350.00 | 28352.75 | 28347.00 | 28349.50 | -6 | 28481.62 | 28367.14 | 28368.94 | 28390.53 | 5.75 | 4.993 | 6.418 | 0.778 | -1 -1 -1 -1 -1 -1 -1 -1
5027749 | 2026-11-13 00:19:31 | 28348.75 | 28349.25 | 28344.00 | 28346.00 | -38 | 28481.39 | 28366.72 | 28368.72 | 28390.35 | 5.50 | 5.029 | 6.417 | 0.784 | -1 -1 -1 -1 -1 -1 -1 -1
5027750 | 2026-11-13 00:19:45 | 28347.25 | 28347.75 | 28343.25 | 28346.50 | -3 | 28481.32 | 28366.32 | 28368.50 | 28390.18 | 4.50 | 4.992 | 6.414 | 0.778 | -1 -1 -1 -1 -1 -1 -1 -1
5027751 | 2026-11-13 00:20:01 | 28346.00 | 28352.25 | 28345.25 | 28352.25 | 21 | 28481.25 | 28366.04 | 28368.33 | 28390.02 | 7.00 | 5.135 | 6.415 | 0.800 | -1 -1 -1 -1 -1 -1 -1 -1
```


## EX-PACKS CODE-LEVEL DEFINITIONS (directive autopilot/DIRECTIVE_20261201_0318Z.md format; code/hf/ko_pack2.py regenerates the appendix)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 110, row tm15, 5031752 bars, row first bar 2023-04-02 18:00:15 ET, last bar 2026-11-13 17:00:00 ET; base LAD_levels_book_walls_loose_break_native_25839_both_INV; filter set vwap+ema200+vr800_1.5+B_adx_di; mask 132101)
- last PASS signal bar of this run = 5027751 (2026-11-13 00:20:01 ET); base signals in eligible Asia bars 37811, pass 6113 (same counts as the pack above if equal to the Counts line)
#### Item A: trig_levels_book_walls_loose, variant break_native, {n 1, k 0.0} as coded; cell is INVERSE
- th_grid/trig_levels_book_walls_loose.py is a shim to triggers_d/lv_book_walls_loose.py. Module docstring: "W-GRIDD family D level trigger: book_walls_loose. Loose own-book walls (more frequent) as levels." DATA_NEED: 'as book_walls, loose wall: size >= max(8, 2 x median), seen in >= 1 of 3 previous snapshots'. Code (verbatim):
```
# lv_book_walls_loose.py + lv_base.make + fd_common level_events etc. (verbatim)
DEFAULTS=dict(variant='reject',tol=0.5,conf='close')
GRID=LB.make_grid(); GRID_AXES=LB.GRID_AXES
LINES=['BK_AWALLL','BK_BWALLL']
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
# triggers_d/fd_walls.py header (verbatim): the wall lines come from the raw mbp-10 book history
"""fd_walls.py (W-GRIDD) - OWN-BOOK WALL price lines from the raw mbp-10 history (hist_replica day files, 100 ms final snapshots g_*, ts_recv, 18:00-17:00 ET incl. Asia, 2023-02-01..2026-10-30).
Definition: snapshots every 15 s; a level is a WALL when its aggregated resting size >= max(MIN, R x median size of the 10 levels on its side) [W1: R=2.5,MIN=10 lots (NQ median level size is 5, p99 14); WX: R=3.5,MIN=20].
A wall is PERSISTENT at minute start T when the same price is a wall in >= 3 of the 4 latest 15-s snapshots with snapshot time <= T (>= 45 s of life). Lines at minute index i (start T=ts[i]) use only snapshots with ts_recv <= T:
  AWALL1/AWALL2/BWALL1/BWALL2 = nearest / 2nd nearest persistent W1 wall above (ask) / below (bid) the touch; AWALLL/BWALLL = nearest LOOSE wall (size >= max(8, 2 x median), seen in >= 1 of the 3 previous samples).
out feat_d/lines/BK_<name>.npy (raw price) aligned with nq1m minutes (NaN where no book history / no wall). Resumable per day (feat_d/walls_days/<ymd>.npz)."""
import sys, os, glob, numpy as np

def _asave(path,a):
    """atomic np.save: temp file + os.replace so readers that mmap the old file are never truncated under them"""
```
- Lines: BK_AWALLL (nearest LOOSE wall above the touch = ask side) and BK_BWALLL (nearest loose wall below = bid side), from the OWN-BOOK mbp-10 history (fd_walls.py): every 15 s a book snapshot; a price level is a loose wall when its resting size >= max(8 lots, 2 x the median size of the 10 levels on its side) and it was seen in at least 1 of the 3 previous samples; the line at minute i uses only snapshots with ts_recv <= minute start; NaN where there is no wall or no book history. THE STORE ENDS 2026-10-30 (book history) - there are no wall lines for dates after it, and a live port needs the live depth feed to rebuild them (the book is NOT a pure bar book).
- Read time: T0 = previous bar's t_close in whole seconds (no t_open in the row), line = last minute start <= T0, stale limit 120 s (as in KO_PACK_1). u = fd_common.unit = median(h - l) of the previous 100 bars (floor 0.5 pt, NaN for the first ~20 bars; 'native' variant), n = 1, k = 0.0: LONG event when close_j > L_j (strict) and the previous close <= L_j (fresh); SHORT when close_j < L_j and the previous close >= L_j (edge of the one-bar condition); the first of the two lines in order (AWALLL, BWALLL) with an event is `fired`; a bar with a long event on one line and a short on the other is dropped. For these loose-wall lines (own book, ask wall above price) a close above the ask wall = long breakout.
- INVERSE (hf_stack.base_signals): the cell trades the module's signal with the SIDE FLIPPED, nothing else; filters, entry and bracket apply to the flipped side (a close above the ask wall -> SHORT trade, needs close < EMA200, close < trading-day VWAP, ADX/DI state -1).
```
# th_grid/trig_trend_adx_di.py state_fn + ind.adx_di (verbatim)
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
```
- B_adx_di as in KO_PACK_6 (BOTH1): len 14, ADX threshold 20, state held from the last DI cross with ADX >= 20 on the cross bar; ATR inside it is the SMA-seeded rma. Filter `vwap` = bit 0: close_i > F['vw'] (long) / < (short), F['vw'] = trading-DAY cumulative volume-weighted hlc3 (hf_core.row_features: reset when the trading date td changes, bars with v == 0 weight 0, tp when cumulative v == 0), the bar i included; for Asia the first session of the td so equal to the session VWAP. EMA200 and vr800_1.5 as in the other packs.
#### Item C: tm15 time bars: th_swap/tbars.py time_bars with 15-second buckets (see KO_PACK_4 for the verbatim code)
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
#### Extended 60-bar vector (item 10)
```
bar | close ts ET | T0 ET | u | BK_AWALLL | BK_BWALLL | LONG_ev(module side) | SHORT_ev(module side) | module side | trade side (INV) | vw(td vwap) | ema200 | atr14 | atr800 | vr800 | adx14 | +di | -di | adx_state | b0 vwap(L,S) | b2 ema200(L,S) | b10 vr<=1.5(L,S) | b17 adx_di(L,S)
5027692 | 2026-11-13 00:05:15 | 00:05:00 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.84 | 28370.99 | 6.171 | 6.507 | 0.948 | 26.64 | 22.12 | 24.07 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027693 | 2026-11-13 00:05:30 | 00:05:15 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.79 | 28370.83 | 6.141 | 6.506 | 0.944 | 25.89 | 20.64 | 28.57 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027694 | 2026-11-13 00:05:45 | 00:05:30 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.74 | 28370.68 | 5.988 | 6.503 | 0.921 | 25.48 | 19.65 | 29.59 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027695 | 2026-11-13 00:06:01 | 00:05:45 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.70 | 28370.58 | 6.007 | 6.502 | 0.924 | 24.07 | 24.44 | 27.39 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027696 | 2026-11-13 00:06:15 | 00:06:01 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.68 | 28370.50 | 5.953 | 6.501 | 0.916 | 22.84 | 22.90 | 26.27 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027697 | 2026-11-13 00:06:32 | 00:06:15 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.64 | 28370.40 | 5.778 | 6.497 | 0.889 | 21.46 | 23.45 | 25.13 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027698 | 2026-11-13 00:06:48 | 00:06:32 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.61 | 28370.31 | 5.633 | 6.494 | 0.867 | 20.69 | 22.34 | 27.74 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027699 | 2026-11-13 00:07:00 | 00:06:48 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.60 | 28370.17 | 5.534 | 6.491 | 0.853 | 19.99 | 21.11 | 26.22 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027700 | 2026-11-13 00:07:19 | 00:07:00 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.54 | 28370.04 | 5.514 | 6.489 | 0.850 | 20.04 | 19.67 | 29.94 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027701 | 2026-11-13 00:07:31 | 00:07:19 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.49 | 28369.96 | 5.691 | 6.491 | 0.877 | 19.31 | 22.09 | 26.94 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027702 | 2026-11-13 00:07:45 | 00:07:31 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.46 | 28369.83 | 5.588 | 6.488 | 0.861 | 18.64 | 20.89 | 25.47 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027703 | 2026-11-13 00:08:01 | 00:07:45 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.44 | 28369.67 | 5.457 | 6.485 | 0.841 | 18.58 | 19.87 | 28.48 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027704 | 2026-11-13 00:08:15 | 00:08:01 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.40 | 28369.56 | 5.371 | 6.482 | 0.829 | 18.34 | 19.74 | 26.87 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027705 | 2026-11-13 00:08:36 | 00:08:15 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.36 | 28369.44 | 5.309 | 6.480 | 0.819 | 17.59 | 21.57 | 25.24 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027706 | 2026-11-13 00:08:46 | 00:08:36 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.35 | 28369.30 | 5.054 | 6.474 | 0.781 | 17.04 | 21.04 | 25.68 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027707 | 2026-11-13 00:09:02 | 00:08:46 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.30 | 28369.19 | 5.176 | 6.474 | 0.799 | 16.36 | 27.02 | 23.28 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027708 | 2026-11-13 00:09:16 | 00:09:02 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.27 | 28369.06 | 5.038 | 6.470 | 0.779 | 15.33 | 25.77 | 26.82 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027709 | 2026-11-13 00:09:31 | 00:09:16 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.26 | 28368.94 | 5.017 | 6.468 | 0.776 | 14.85 | 24.03 | 28.56 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027710 | 2026-11-13 00:09:47 | 00:09:31 | 4.875 | . | . | 0 | 0 | 0 | 0 | 28483.23 | 28368.88 | 5.088 | 6.467 | 0.787 | 14.12 | 28.67 | 26.16 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027711 | 2026-11-13 00:10:00 | 00:09:47 | 4.875 | . | . | 0 | 0 | 0 | 0 | 28483.17 | 28368.94 | 5.706 | 6.476 | 0.881 | 15.31 | 40.95 | 21.66 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027712 | 2026-11-13 00:10:16 | 00:10:00 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.12 | 28369.03 | 5.817 | 6.477 | 0.898 | 16.70 | 40.68 | 19.73 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027713 | 2026-11-13 00:10:30 | 00:10:16 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.05 | 28369.07 | 5.812 | 6.476 | 0.897 | 18.01 | 38.11 | 18.33 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027714 | 2026-11-13 00:10:45 | 00:10:30 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28483.01 | 28369.14 | 5.682 | 6.473 | 0.878 | 18.95 | 36.20 | 18.98 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027715 | 2026-11-13 00:11:00 | 00:10:45 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.96 | 28369.15 | 5.830 | 6.475 | 0.900 | 19.38 | 32.76 | 19.63 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027716 | 2026-11-13 00:11:15 | 00:11:00 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.92 | 28369.12 | 5.699 | 6.472 | 0.881 | 18.97 | 31.12 | 23.66 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027717 | 2026-11-13 00:11:30 | 00:11:15 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.87 | 28369.21 | 6.203 | 6.480 | 0.957 | 19.74 | 37.20 | 20.19 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027718 | 2026-11-13 00:11:45 | 00:11:30 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.82 | 28369.33 | 6.171 | 6.479 | 0.952 | 20.89 | 39.93 | 18.84 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027719 | 2026-11-13 00:12:01 | 00:11:45 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.77 | 28369.37 | 6.337 | 6.481 | 0.978 | 21.11 | 36.11 | 22.11 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027720 | 2026-11-13 00:12:15 | 00:12:01 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.75 | 28369.49 | 6.492 | 6.484 | 1.001 | 21.51 | 34.66 | 20.04 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027721 | 2026-11-13 00:12:30 | 00:12:15 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.73 | 28369.56 | 6.403 | 6.482 | 0.988 | 21.89 | 32.63 | 18.87 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027722 | 2026-11-13 00:12:47 | 00:12:30 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.71 | 28369.64 | 6.320 | 6.481 | 0.975 | 21.46 | 30.69 | 22.27 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027723 | 2026-11-13 00:13:00 | 00:12:47 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.71 | 28369.70 | 6.048 | 6.476 | 0.934 | 21.06 | 29.78 | 21.61 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027724 | 2026-11-13 00:13:17 | 00:13:00 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.70 | 28369.75 | 5.830 | 6.471 | 0.901 | 20.77 | 29.30 | 20.82 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027725 | 2026-11-13 00:13:35 | 00:13:17 | 4.875 | . | . | 0 | 0 | 0 | 0 | 28482.68 | 28369.80 | 5.681 | 6.468 | 0.878 | 20.38 | 27.92 | 20.46 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027726 | 2026-11-13 00:13:45 | 00:13:35 | 4.875 | . | . | 0 | 0 | 0 | 0 | 28482.64 | 28369.78 | 5.918 | 6.471 | 0.915 | 19.49 | 24.89 | 29.10 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027727 | 2026-11-13 00:14:00 | 00:13:45 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.60 | 28369.78 | 5.853 | 6.469 | 0.905 | 18.73 | 23.37 | 27.94 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027728 | 2026-11-13 00:14:15 | 00:14:00 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.58 | 28369.78 | 5.667 | 6.465 | 0.877 | 18.03 | 22.41 | 26.79 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027729 | 2026-11-13 00:14:30 | 00:14:15 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.55 | 28369.85 | 5.851 | 6.468 | 0.905 | 17.51 | 29.92 | 24.09 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027730 | 2026-11-13 00:14:53 | 00:14:30 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.53 | 28369.91 | 5.648 | 6.463 | 0.874 | 17.25 | 30.68 | 23.18 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027731 | 2026-11-13 00:15:01 | 00:14:53 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.50 | 28369.96 | 5.494 | 6.460 | 0.851 | 16.87 | 29.29 | 23.10 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027732 | 2026-11-13 00:15:16 | 00:15:01 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.50 | 28369.97 | 5.352 | 6.456 | 0.829 | 15.82 | 27.92 | 26.69 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027733 | 2026-11-13 00:15:30 | 00:15:16 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.47 | 28369.98 | 5.202 | 6.452 | 0.806 | 14.72 | 26.67 | 26.88 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027734 | 2026-11-13 00:15:47 | 00:15:30 | 5.000 | . | . | 0 | 0 | 0 | 0 | 28482.43 | 28370.02 | 5.259 | 6.451 | 0.815 | 14.19 | 28.57 | 24.68 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027735 | 2026-11-13 00:16:00 | 00:15:47 | 4.875 | . | . | 0 | 0 | 0 | 0 | 28482.40 | 28370.03 | 5.187 | 6.448 | 0.804 | 13.45 | 26.90 | 29.09 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027736 | 2026-11-13 00:16:18 | 00:16:00 | 4.750 | . | . | 0 | 0 | 0 | 0 | 28482.39 | 28370.04 | 4.977 | 6.443 | 0.772 | 12.77 | 26.03 | 28.15 | -1 | L0S1 | L1S0 | L1S1 | L0S1
5027737 | 2026-11-13 00:16:31 | 00:16:18 | 4.750 | . | . | 0 | 0 | 0 | 0 | 28482.36 | 28369.99 | 4.996 | 6.442 | 0.776 | 12.92 | 24.08 | 32.47 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027738 | 2026-11-13 00:16:45 | 00:16:31 | 4.750 | . | . | 0 | 0 | 0 | 0 | 28482.34 | 28369.94 | 4.925 | 6.439 | 0.765 | 12.69 | 25.22 | 30.59 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027739 | 2026-11-13 00:17:00 | 00:16:45 | 4.750 | . | . | 0 | 0 | 0 | 0 | 28482.28 | 28369.89 | 4.788 | 6.434 | 0.744 | 12.85 | 24.09 | 32.58 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027740 | 2026-11-13 00:17:19 | 00:17:00 | 4.750 | . | . | 0 | 0 | 0 | 0 | 28482.27 | 28369.83 | 4.535 | 6.428 | 0.706 | 13.00 | 23.62 | 31.94 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027741 | 2026-11-13 00:17:31 | 00:17:19 | 4.625 | . | . | 0 | 0 | 0 | 0 | 28482.27 | 28369.81 | 4.425 | 6.424 | 0.689 | 12.61 | 26.10 | 30.39 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027742 | 2026-11-13 00:17:45 | 00:17:31 | 4.500 | . | . | 0 | 0 | 0 | 0 | 28482.23 | 28369.80 | 4.377 | 6.420 | 0.682 | 11.77 | 28.99 | 28.53 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027743 | 2026-11-13 00:18:01 | 00:17:45 | 4.500 | . | . | 0 | 0 | 0 | 0 | 28482.22 | 28369.74 | 4.386 | 6.418 | 0.683 | 11.34 | 26.87 | 30.10 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027744 | 2026-11-13 00:18:16 | 00:18:01 | 4.500 | . | . | 0 | 0 | 0 | 0 | 28482.18 | 28369.67 | 4.341 | 6.415 | 0.677 | 11.32 | 25.21 | 31.54 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027745 | 2026-11-13 00:18:30 | 00:18:16 | 4.500 | . | . | 0 | 0 | 0 | 0 | 28482.08 | 28369.49 | 4.905 | 6.422 | 0.764 | 12.93 | 20.71 | 41.93 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027746 | 2026-11-13 00:18:50 | 00:18:30 | 4.500 | . | . | 0 | 0 | 0 | 0 | 28482.01 | 28369.32 | 4.930 | 6.420 | 0.768 | 14.46 | 19.14 | 39.10 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027747 | 2026-11-13 00:19:00 | 00:18:50 | 4.500 | . | . | 0 | 0 | 0 | 0 | 28481.82 | 28369.14 | 4.935 | 6.419 | 0.769 | 16.22 | 17.75 | 40.61 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027748 | 2026-11-13 00:19:15 | 00:19:00 | 4.500 | . | 28350.00 | 0 | 1 | -1 | 1 | 28481.62 | 28368.94 | 4.993 | 6.418 | 0.778 | 17.97 | 16.29 | 38.70 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027749 | 2026-11-13 00:19:31 | 00:19:15 | 4.625 | . | 28350.00 | 0 | 0 | 0 | 0 | 28481.39 | 28368.72 | 5.029 | 6.417 | 0.784 | 19.93 | 15.02 | 39.94 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027750 | 2026-11-13 00:19:45 | 00:19:31 | 4.625 | . | 28350.00 | 0 | 0 | 0 | 0 | 28481.32 | 28368.50 | 4.992 | 6.414 | 0.778 | 21.82 | 14.05 | 38.44 | -1 | L0S1 | L0S1 | L1S1 | L0S1
5027751 | 2026-11-13 00:20:01 | 00:19:45 | 4.625 | . | 28350.00 | 1 | 0 | 1 | -1 | 28481.25 | 28368.33 | 5.135 | 6.415 | 0.800 | 22.36 | 18.94 | 34.70 | -1 | L0S1 | L0S1 | L1S1 | L0S1
```



## SPEC 1732Z (RDO5; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Test-vector dates for this book: 2026-10-29, 2026-10-30 (as ordered) plus 2026-11-10 and 2026-11-13 (wall lines exist to 11-13); the 60-bar vector of the older section ends at the last PASS signal bar (see its header).

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261029, 20261030, 20261110, 20261113] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `tm15`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is FLIPPED (INVERSE cell): trade side = - module side; filters, entry and bracket all use the trade side.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s30_T0_cd5`: target 120 pt, stop 30 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261029: 6 eligible Asia signals listed (the date has 10 base signals in all sessions; the other 4 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | vr800<=1.5 (value) | B_adx_di (value) | ALL | TAKEN
2026-10-28 19:01:15 | 4986412 | E | -1 | +1 | BLOCK c29649.00>vw29681.63 | BLOCK c29649.00 ema200 29668.70 | PASS vr0.676 | PASS state+1 | BLOCK | -
2026-10-28 19:01:45 | 4986414 | E | +1 | -1 | PASS c29661.50<vw29681.34 | PASS c29661.50 ema200 29668.44 | PASS vr0.717 | BLOCK state+1 | BLOCK | -
2026-10-28 19:12:15 | 4986456 | E | -1 | +1 | PASS c29722.75>vw29685.00 | PASS c29722.75 ema200 29681.62 | PASS vr0.670 | PASS state+1 | PASS | TAKEN
2026-10-28 19:12:49 | 4986458 | E | +1 | -1 | BLOCK c29725.50<vw29685.09 | BLOCK c29725.50 ema200 29682.47 | PASS vr0.620 | BLOCK state+1 | BLOCK | -
2026-10-28 19:13:00 | 4986459 | E | -1 | +1 | PASS c29724.50>vw29685.13 | PASS c29724.50 ema200 29682.89 | PASS vr0.601 | PASS state+1 | PASS | -
2026-10-29 00:56:30 | 4987832 | E | -1 | +1 | PASS c29644.75>vw29635.53 | PASS c29644.75 ema200 29604.85 | PASS vr0.653 | PASS state+1 | PASS | TAKEN
```
##### trading date 20261030: 5 eligible Asia signals listed (the date has 13 base signals in all sessions; the other 8 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | vr800<=1.5 (value) | B_adx_di (value) | ALL | TAKEN
2026-10-29 22:30:15 | 4992767 | E | +1 | -1 | PASS c28892.00<vw28978.67 | BLOCK c28892.00 ema200 28877.64 | PASS vr0.666 | BLOCK state+1 | BLOCK | -
2026-10-29 22:30:31 | 4992768 | E | -1 | +1 | BLOCK c28889.75>vw28978.58 | PASS c28889.75 ema200 28877.76 | PASS vr0.675 | PASS state+1 | BLOCK | -
2026-10-29 22:30:46 | 4992769 | E | +1 | -1 | PASS c28891.75<vw28978.53 | BLOCK c28891.75 ema200 28877.90 | PASS vr0.665 | BLOCK state+1 | BLOCK | -
2026-10-29 22:31:00 | 4992770 | E | -1 | +1 | BLOCK c28888.25>vw28978.43 | PASS c28888.25 ema200 28878.00 | PASS vr0.670 | PASS state+1 | BLOCK | -
2026-10-30 00:24:16 | 4993223 | E | -1 | +1 | PASS c28991.75>vw28964.79 | PASS c28991.75 ema200 28949.63 | PASS vr0.615 | PASS state+1 | PASS | TAKEN
```
##### trading date 20261110: 2 eligible Asia signals listed (the date has 16 base signals in all sessions; the other 14 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | vr800<=1.5 (value) | B_adx_di (value) | ALL | TAKEN
2026-11-09 23:24:31 | 5010981 | E | +1 | -1 | PASS c27946.50<vw27994.26 | BLOCK c27946.50 ema200 27917.10 | PASS vr0.971 | BLOCK state+1 | BLOCK | -
2026-11-09 23:25:02 | 5010983 | E | -1 | +1 | BLOCK c27943.75>vw27994.21 | PASS c27943.75 ema200 27917.64 | PASS vr0.901 | PASS state+1 | BLOCK | -
```
##### trading date 20261113: 3 eligible Asia signals listed (the date has 10 base signals in all sessions; the other 7 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | vr800<=1.5 (value) | B_adx_di (value) | ALL | TAKEN
2026-11-13 00:03:00 | 5027683 | E | -1 | +1 | BLOCK c28351.25>vw28484.41 | BLOCK c28351.25 ema200 28371.91 | PASS vr0.889 | BLOCK state-1 | BLOCK | -
2026-11-13 00:19:15 | 5027748 | E | -1 | +1 | BLOCK c28349.50>vw28481.62 | BLOCK c28349.50 ema200 28368.94 | PASS vr0.778 | BLOCK state-1 | BLOCK | -
2026-11-13 00:20:01 | 5027751 | E | +1 | -1 | PASS c28352.25<vw28481.25 | PASS c28352.25 ema200 28368.33 | PASS vr0.800 | PASS state-1 | PASS | TAKEN
```

#### RDO5 specifics (1732Z): which cell, and the wall definition in a form NT8 level-2 (10 levels) can reproduce
- RDO5 in HF_RDO30_SETS.csv is the PLAIN variant `break` (n 1, k 0.0, u = 5 pt fixed) of trig_levels_book_walls_loose, INVERSE, while this page was written for BOTH10 = `break_native`. With k = 0.0 the level offset k*u is zero, so u never enters the event test (`c > L + 0` / `c < L - 0`); the two variants differ only in that `_native` needs a finite u (no signal for the first ~20 bars of the row). Checked by running both on tm15: base signals 37,813 (plain) vs 37,811 (native), tape P0..P4 net IDENTICAL (P0 +29,813 / DD 9,639 / 172 trades ... P4 +10,019 / 8,923 / 211). So this page IS RDO5; code `break` with k = 0 and ignore u.
- Wall line store coverage: the BK_AWALLL / BK_BWALLL minute lines exist to 2026-11-13 (not only to 10-30; the day files in the book history run further), but only about 1.5% of minutes in the last 30 days carry a loose wall, which is why the cell trades so rarely (2-6 eligible Asia signals per date).
- THE WALL DEFINITION (from code/th_grid/triggers_d/fd_walls.py, verbatim logic, loose set 'L'): the book is the 10 best occupied price levels per side (mbp-10: bid levels 0..9 from the best bid down, ask levels 0..9 from the best ask up; size = total resting contracts at the level). Every 15 s (sample j at time first + 15 s*j, `first` = ts_recv of the first book record of the file = a few ms after 18:00:00 ET) take the last book state at or before that time. For each side at sample j: med_j = np.median of the 10 level sizes (mean of the 5th and 6th when sorted); a level k is FLAGGED when size_k >= max(8 contracts, 2.0 x med_j) and size_k > 0. A flagged level is a PERSISTENT (loose) wall when the same PRICE is also flagged (at any level index) in at least ONE of the three previous samples j-1, j-2, j-3 (needs j >= 3). AWALLL(j) = price (points = ticks x 0.25) of the nearest persistent flagged level on the ask side (lowest level index k), BWALLL(j) likewise on the bid side; NaN when none. Minute line: for the minute starting at T (whole seconds), j = floor((T - first)/15 s); the line value of that minute is the wall at sample j (only samples with ts_recv <= T are used; minutes before first + 45 s are NaN). The trigger then reads the line at T0 = previous bar's t_close (last minute start <= T0, stale limit 120 s).
- Can NT8 level-2 (10 levels) reproduce it? The definition uses only the 10 levels per side and sizes, so YES in form: keep a 10-level book from OnMarketDepth, sample it every 15 s from the first update after 18:00:00 ET, apply the three rules above. What cannot be promised: (a) bit-exact equality with this store, because the store is Databento CME MDP3 mbp-10 and NT8 depth comes from the CQG feed (level sizes, level gaps and update timing can differ), and (b) the sample phase: the grid is anchored on the first record of the day file (22:00:00.09 UTC = 18:00:00.09 ET on 10-30), so an NT8 timer started at 18:00:00.000 is up to ~0.1-1 s off; a wall that appears or disappears inside that offset flips the line for that minute. The relay should therefore treat this book as REPRODUCIBLE IN DEFINITION, UNVERIFIED IN NUMBERS until an NT8 depth recording is compared with the two worked examples below.
- Worked examples (independent re-implementation of the definition, asserted equal to the stored minute lines; day file NQ_20261030):
- anchor of the 15 s grid for this file (UTC day file NQ_20261030 = 2026-10-29 18:00 ET .. 2026-10-30 17:00 ET): first book record ts_recv = 2026-10-29 22:00:00.091675 UTC; sample j has time first + 15 s * j and takes the LAST book state with ts_recv <= that time (the 100 ms final snapshot).
- WORKED EXAMPLE AWALLL: minute start 2026-10-30 00:24:00-04:00 ET -> sample j = floor((T - first)/15 s) = 1535; stored line value 28995.00; independent recompute 28995.00 (EQUAL)
    sample j-0 (now): ask levels 0..9 price(points)/size: 28993.00/1 28993.25/2 28993.50/3 28993.75/2 28994.00/4 28994.25/4 28994.50/3 28994.75/6 28995.00/10* 28995.25/4 | median size 3.5 -> wall threshold max(8, 2 x median) = 8 (* = wall)
    sample j-1 (previous): ask levels 0..9 price(points)/size: 28994.00/2 28994.25/4 28994.50/7 28994.75/5 28995.00/10* 28995.25/3 28995.50/3 28995.75/5 28996.00/4 28996.25/3 | median size 4 -> wall threshold max(8, 2 x median) = 8 (* = wall)
    sample j-2 (previous): ask levels 0..9 price(points)/size: 28993.25/1 28993.50/1 28993.75/3 28994.00/4 28994.25/4 28994.50/8* 28994.75/7 28995.00/21* 28995.25/3 28995.50/2 | median size 3.5 -> wall threshold max(8, 2 x median) = 8 (* = wall)
    sample j-3 (previous): ask levels 0..9 price(points)/size: 28991.75/2 28992.00/3 28992.25/2 28992.50/1 28992.75/3 28993.00/5 28993.25/6 28993.50/4 28993.75/5 28994.00/5 | median size 3.5 -> wall threshold max(8, 2 x median) = 8 (* = wall)
- WORKED EXAMPLE BWALLL: minute start 2026-10-30 01:43:00-04:00 ET -> sample j = floor((T - first)/15 s) = 1851; stored line value 28996.50; independent recompute 28996.50 (EQUAL)
    sample j-0 (now): bid levels 0..9 price(points)/size: 28997.00/1 28996.75/2 28996.50/9* 28996.25/1 28996.00/2 28995.75/3 28995.50/2 28995.25/4 28995.00/2 28994.75/1 | median size 2 -> wall threshold max(8, 2 x median) = 8 (* = wall)
    sample j-1 (previous): bid levels 0..9 price(points)/size: 28998.50/3 28998.25/2 28998.00/2 28997.50/3 28997.25/3 28996.75/5 28996.50/9* 28996.25/1 28996.00/2 28995.75/4 | median size 3 -> wall threshold max(8, 2 x median) = 8 (* = wall)
    sample j-2 (previous): bid levels 0..9 price(points)/size: 28998.00/1 28997.75/1 28997.50/2 28997.25/2 28996.75/6 28996.50/3 28996.25/1 28996.00/2 28995.75/4 28995.50/2 | median size 2 -> wall threshold max(8, 2 x median) = 8 (* = wall)
    sample j-3 (previous): bid levels 0..9 price(points)/size: 28998.50/1 28998.25/1 28998.00/2 28997.75/3 28997.50/4 28997.25/4 28997.00/3 28996.75/3 28996.50/4 28996.25/2 | median size 3 -> wall threshold max(8, 2 x median) = 8 (* = wall)



## WALL BUILDER SPEC FOR LIVE RECREATION (EX-PACKS, order DIRECTIVE_20261201_1748Z items 1a-1e; code copied from code/th_grid/triggers_d/fd_walls.py, nothing paraphrased in the code blocks)
Josh's order: this fade book must be reproducible live. The relay cannot replay depth on NT8 history, so section (e) is the only check of the wall builder; every number in it comes from the stored book history of 2026-10-29 / 10-30 and the stored minute lines (0 differences between the table and the stored lines over the 2 hours listed).

```
# code/th_grid/triggers_d/fd_walls.py (verbatim; loose set = tag 'L': R = 2.0, MIN = 8.0, MC = 1; the strict set '1' (2.5 / 10 / 2) is NOT used by this book)
SP=15*10**9
def walls(px,sz,R,MIN):
    med=np.median(sz,axis=1,keepdims=True); return (sz>=np.maximum(MIN,R*med))&(sz>0)
def persist_all(px,fl,minc=2):
    """px,fl: (ns,10); persistent wall at sample j (j>=3): flagged now and the same price flagged in >=2 of the 3 previous samples"""
    ns=len(px); P=np.zeros((ns,10),bool)
    if ns<4: return P
    cnt=np.zeros((ns-3,10),np.int8)
    for d in range(1,4):
        eq=(px[3:,:,None]==px[3-d:ns-d,None,:])&fl[3-d:ns-d,None,:]; cnt+=eq.any(2)
    P[3:]=fl[3:]&(cnt>=minc); return P
def proc(path,ymd):
    out=FD+'walls_days/%d.npz'%ymd
    if os.path.exists(out): return
    d=unpack(np.load(path)); g=d['g']; gts=g['g_ts_recv']
    if len(gts)<1000: return
    first=int(gts[0]); last=int(gts[-1]); ns=(last-first)//SP+1; S=first+SP*np.arange(ns); idx=np.searchsorted(gts,S,'right')-1
    bpx=g['g_bpx'][idx]; apx=g['g_apx'][idx]; bsz=g['g_bsz'][idx].astype(np.float64); asz=g['g_asz'][idx].astype(np.float64)
    res={}
    for tag,R,MIN,MC in (('1',2.5,10.0,2),('L',2.0,8.0,1)):
        fa=walls(apx,asz,R,MIN); fb=walls(bpx,bsz,R,MIN)
        res[tag]=(persist_all(apx,fa,MC),persist_all(bpx,fb,MC))
    # minute lines: minutes whose start T in [first+45s,last]
    m0=ts[(ts*10**9>=first+3*SP)&(ts*10**9<=last)]
    j=((m0*10**9-first)//SP).astype(np.int64)
    o=dict(ts=m0)
    for tag,(PA,PB) in res.items():
        for side,P,px in (('A',PA,apx),('B',PB,bpx)):
            F=P[j]; Px=px[j]; any_=F.any(1); k1=np.argmax(F,1)
            p1=np.where(any_,Px[np.arange(len(j)),k1]*0.25,np.nan); o[side+'WALL'+('1' if tag=='1' else 'L')]=p1
            if tag=='1':
                F2=F.copy(); F2[np.arange(len(j)),k1]=False; a2=F2.any(1); k2=np.argmax(F2,1); o[side+'WALL2']=np.where(a2&any_,Px[np.arange(len(j)),k2]*0.25,np.nan)
    np.savez(out,**o)
# assembly of the minute-line store (verbatim)
if __name__=='__main__':
    fs=sorted(glob.glob(HP+'*/NQ_*.npz'),reverse=True)      # newest first (recents first)
    for f in fs:
        ymd=int(os.path.basename(f)[3:11]); 
        try: proc(f,ymd)
        except Exception as e: print('ERR',ymd,repr(e)[:200],flush=True)
    # assemble
    names=['AWALL1','AWALL2','BWALL1','BWALL2','AWALLL','BWALLL']; arr={k:np.full(n,np.nan,np.float32) for k in names}
    pos={int(t):i for i,t in enumerate(ts)} if False else None
    for f in sorted(glob.glob(FD+'walls_days/*.npz')):
        z=np.load(f); i=np.searchsorted(ts,z['ts'])
        for k in names:
            if k in z.files: arr[k][i]=z[k]
    for k,a in arr.items(): _asave(FD+'lines/BK_%s.npy'%k,a); print(k,float(np.isfinite(a).mean()))

```

(a) SNAPSHOT CLOCK. Sample j is taken at the instant S_j = first + 15 s x j, where `first` = ts_recv of the first record of that book-day file (the day file starts at 18:00 ET of the evening before the trading date). The grid is therefore NOT anchored on the epoch; it is anchored on the file's first record, which is always the first 100 ms bucket after 18:00:00 ET, so in practice the instants are :00, :15, :30, :45 of every minute PLUS 0.08-0.10 s (first-record sub-second phases below; 11-09 Sunday 0.19 s). A live clock at 18:00:00.09 ET + 15 s steps (or simply :00/:15/:30/:45 + 0.09 s) is the same grid. Book state at S_j = the LAST record of the 100 ms final-snapshot stream with ts_recv <= S_j (`idx = np.searchsorted(gts, S, 'right') - 1`; the record used is typically 0-100 ms before S_j, up to a few hundred ms in a quiet book; the table below prints its time as rec). Levels: bid levels 0..9 = the 10 best occupied bid prices from the best bid down, ask levels 0..9 from the best ask up; size = total resting contracts at that price (all orders aggregated; mbp-10).
```
file (book day) | first record ts_recv ET | sub-second phase
20261020 | 2026-10-19 18:00:00.08748 | 0.087484
20261021 | 2026-10-20 18:00:00.09959 | 0.099593
20261022 | 2026-10-21 18:00:00.09991 | 0.099918
20261023 | 2026-10-22 18:00:00.09920 | 0.099205
20261026 | 2026-10-25 18:00:00.09890 | 0.098910
20261027 | 2026-10-26 18:00:00.09331 | 0.093319
20261028 | 2026-10-27 18:00:00.08566 | 0.085663
20261029 | 2026-10-28 18:00:00.09920 | 0.099203
20261102 | 2026-11-01 18:00:00.09993 | 0.099933
20261103 | 2026-11-02 18:00:00.08027 | 0.080274
20261104 | 2026-11-03 18:00:00.09921 | 0.099211
20261105 | 2026-11-04 18:00:00.09457 | 0.094578
20261106 | 2026-11-05 18:00:00.09145 | 0.091452
20261109 | 2026-11-08 18:00:00.19474 | 0.194746
```
(b) 'SEEN IN >= 1 OF THE 3 PREVIOUS SAMPLES'. In `persist_all` (the code above): a level k of sample j on a side is PERSISTENT when (1) it is flagged at j (size >= max(8, 2.0 x median of the 10 level sizes of that side at j) and size > 0) AND (2) for at least MC = 1 of d = 1, 2, 3 the SAME PRICE is itself FLAGGED (by the same size rule, computed with that previous sample's own median) at ANY level index of the SAME side's 10 levels in sample j-d (`eq = (px[3:,:,None]==px[3-d:ns-d,None,:]) & fl[3-d:ns-d,None,:]`). Merely being present as a level in a previous sample does not count; the opposite side is never consulted. Samples j < 3 are never persistent.
(c) 'TOUCH'. There is no touch and no last-trade input anywhere: the candidates are simply the 10 levels of each side as given by the book. The best level (index 0) IS eligible: ask walls may sit at the best ask or any ask level above it, bid walls at the best bid or any bid level below it. `k1 = argmax(F, 1)` picks the LOWEST level index that is persistent, i.e. the wall nearest to the market on that side; AWALLL = that ask price, BWALLL = that bid price (price in ticks x 0.25 = points); NaN when no level is persistent. The median uses all 10 sizes of the side including level 0 and including small ones (np.median of 10 values = mean of the 5th and 6th sorted).
(d) MINUTE LINE. Confirmed: the line is a per-MINUTE array. For each minute start T of the 1-minute grid (the minutes that have a row in nq1m.npz, i.e. minutes with trades) with first + 45 s <= T <= last, j = floor((T - first) / 15 s) = the LATEST sample at or before T (so up to 15 s older than the minute start; it is NOT the latest of the four samples inside the minute), and the minute value is that sample's nearest persistent wall (persistence looks back j-1, j-2, j-3). A 15-second bar reads the line at T0 = the previous bar's t_close in whole seconds: i = the last minute row with start <= T0 (searchsorted(ts, T0, 'right') - 1), accepted only if T0 - ts[i] <= 120 s (else NaN). So a wall seen at a bar close can be up to 60 s + 15 s old (example: bar closing 22:30:15 reads the 22:30 minute line = sample j = 1079 at 22:29:45.09 ET). Live: keep the four latest 15 s samples; at each minute start publish the nearest persistent wall of the latest sample taken at or before that instant; a bar then uses the value published at the last minute start <= the previous bar's close second.
(e) VECTOR. Date: trading date 2026-10-30 (book file NQ_20261030), the 2 Asia hours 22:00-00:00 ET of 2026-10-29/30. Snapshots j = 1061..1100 (22:25:15 .. 22:35:00 ET), the minute lines of the 2 hours and every base signal of the window follow.
- file NQ_20261030 = book history of trading date 2026-10-30 (2026-10-29 18:00 ET .. 2026-10-30 17:00 ET): first record ts_recv = 2026-10-29 18:00:00.091675664-04:00 (phase 0.091676 s after the second); last = 2026-10-30 17:00:00.151453695-04:00; samples ns = 5521; sample j instant S_j = first + 15 s * j (NOT epoch-aligned :00/:15/:30/:45: the phase is the first record's sub-second part, 0.091675 s here); book state = the last 100 ms snapshot record with ts_recv <= S_j (np.searchsorted(gts, S, 'right') - 1).
#### 40 consecutive snapshots, j = 1061 .. 1100: instant S_j (ET), bid levels 0..9 as price/size (level 0 = best bid), ask levels 0..9 (level 0 = best ask), median size per side, flagged (size >= max(8, 2 x median), size > 0) level indices, persistent walls (flag AND same price flagged in >= 1 of samples j-1..j-3 on the same side), nearest persistent wall = the line value at that sample
```
j1061 22:25:15.091 (rec 22:25:15.091) BID 28883.25/1 28883.00/4 28882.75/2 28882.50/3 28882.25/2 28882.00/2 28881.75/2 28881.50/2 28881.25/4 28881.00/5 | med 2 | ASK 28884.00/1 28884.25/1 28884.50/2 28884.75/3 28885.00/2 28885.25/3 28885.50/3 28885.75/4 28886.00/3 28886.25/4 | med 3 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1062 22:25:30.091 (rec 22:25:29.998) BID 28886.00/2 28885.75/3 28885.50/3 28885.25/3 28885.00/3 28884.75/2 28884.50/4 28884.25/3 28884.00/3 28883.75/4 | med 3 | ASK 28887.00/1 28887.25/3 28887.50/3 28887.75/2 28888.00/2 28888.25/2 28888.50/4 28888.75/2 28889.00/3 28889.25/4 | med 2.5 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1063 22:25:45.091 (rec 22:25:45.022) BID 28887.25/1 28887.00/2 28886.75/3 28886.50/1 28886.25/5 28886.00/3 28885.75/3 28885.50/3 28885.25/3 28885.00/6 | med 3 | ASK 28888.00/1 28888.25/1 28888.50/3 28888.75/2 28889.00/3 28889.25/3 28889.50/3 28889.75/1 28890.00/2 28890.25/3 | med 2.5 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1064 22:26:00.091 (rec 22:25:59.940) BID 28890.00/2 28889.75/4 28889.50/2 28889.25/3 28889.00/3 28888.75/3 28888.50/3 28888.25/3 28888.00/3 28887.75/3 | med 3 | ASK 28890.75/1 28891.00/2 28891.25/3 28891.50/2 28891.75/2 28892.00/2 28892.25/5 28892.50/3 28892.75/3 28893.00/3 | med 2.5 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1065 22:26:15.091 (rec 22:26:15.083) BID 28887.75/1 28887.50/3 28887.25/3 28887.00/4 28886.75/4 28886.50/3 28886.25/4 28886.00/3 28885.75/3 28885.50/3 | med 3 | ASK 28888.50/1 28888.75/1 28889.00/2 28889.25/2 28889.50/2 28889.75/2 28890.00/3 28890.25/3 28890.50/3 28890.75/3 | med 2 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1066 22:26:30.091 (rec 22:26:29.999) BID 28894.00/2 28893.75/3 28893.50/2 28893.25/4 28893.00/3 28892.75/3 28892.50/3 28892.25/2 28892.00/2 28891.75/3 | med 3 | ASK 28894.75/1 28895.00/1 28895.25/3 28895.50/3 28895.75/3 28896.00/6 28896.25/1 28896.50/2 28896.75/4 28897.00/5 | med 3 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1067 22:26:45.091 (rec 22:26:44.998) BID 28893.00/1 28892.75/2 28892.50/3 28892.25/3 28892.00/20 28891.75/2 28891.50/2 28891.25/2 28891.00/3 28890.75/3 | med 2.5 | ASK 28893.75/1 28894.00/2 28894.25/4 28894.50/3 28894.75/3 28895.00/1 28895.25/4 28895.50/3 28895.75/3 28896.00/4 | med 3 | flagged bid [4] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1068 22:27:00.091 (rec 22:26:59.894) BID 28897.00/1 28896.75/5 28896.50/3 28896.25/3 28896.00/4 28895.75/2 28895.50/4 28895.25/3 28895.00/3 28894.75/22 | med 3 | ASK 28897.75/1 28898.00/2 28898.25/2 28898.50/1 28898.75/2 28899.00/5 28899.25/5 28899.50/5 28899.75/3 28900.00/2 | med 2 | flagged bid [9] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1069 22:27:15.091 (rec 22:27:14.999) BID 28895.00/5 28894.75/21 28894.50/3 28894.25/4 28894.00/3 28893.75/3 28893.50/3 28893.25/4 28893.00/3 28892.75/2 | med 3 | ASK 28896.25/2 28896.50/7 28896.75/7 28897.00/4 28897.25/6 28897.50/3 28897.75/3 28898.00/1 28898.25/3 28898.50/1 | med 3 | flagged bid [1] ask [] | persistent bid [1] ask [] | BWALLL 28894.75 AWALLL NaN
j1070 22:27:30.091 (rec 22:27:29.974) BID 28898.50/3 28898.25/3 28898.00/1 28897.75/4 28897.50/1 28897.25/1 28897.00/3 28896.75/3 28896.50/4 28896.25/4 | med 3 | ASK 28899.75/3 28900.00/5 28900.25/4 28900.50/1 28900.75/1 28901.00/4 28901.25/2 28901.50/3 28901.75/3 28902.00/4 | med 3 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1071 22:27:45.091 (rec 22:27:44.982) BID 28899.50/1 28899.25/4 28899.00/5 28898.75/4 28898.50/2 28898.25/4 28898.00/5 28897.75/6 28897.50/4 28897.25/3 | med 4 | ASK 28900.50/4 28900.75/3 28901.00/2 28901.25/2 28901.50/2 28901.75/3 28902.00/4 28902.25/4 28902.50/4 28902.75/4 | med 3.5 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1072 22:28:00.091 (rec 22:28:00.062) BID 28895.00/4 28894.75/24 28894.50/3 28894.25/3 28894.00/5 28893.75/3 28893.50/3 28893.25/4 28893.00/3 28892.75/2 | med 3 | ASK 28896.00/1 28896.25/4 28896.50/3 28896.75/3 28897.00/3 28897.25/2 28897.50/3 28897.75/3 28898.00/4 28898.25/2 | med 3 | flagged bid [1] ask [] | persistent bid [1] ask [] | BWALLL 28894.75 AWALLL NaN
j1073 22:28:15.091 (rec 22:28:14.996) BID 28893.25/3 28893.00/2 28892.75/4 28892.50/3 28892.25/11 28892.00/3 28891.75/4 28891.50/2 28891.25/2 28891.00/2 | med 3 | ASK 28894.50/2 28894.75/2 28895.00/3 28895.25/1 28895.50/3 28895.75/3 28896.00/2 28896.25/4 28896.50/5 28896.75/6 | med 3 | flagged bid [4] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1074 22:28:30.091 (rec 22:28:30.064) BID 28892.75/3 28892.50/2 28892.25/2 28892.00/2 28891.75/1 28891.50/3 28891.25/2 28891.00/5 28890.75/3 28890.50/4 | med 2.5 | ASK 28893.75/1 28894.00/1 28894.25/2 28894.50/2 28894.75/2 28895.00/3 28895.25/2 28895.50/4 28895.75/5 28896.00/4 | med 2 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1075 22:28:45.091 (rec 22:28:44.925) BID 28884.75/2 28884.50/3 28884.25/14 28884.00/5 28883.75/3 28883.50/5 28883.25/4 28883.00/3 28882.75/2 28882.50/2 | med 3 | ASK 28886.00/1 28886.25/3 28886.50/2 28886.75/4 28887.00/3 28887.25/2 28887.50/2 28887.75/1 28888.00/3 28888.25/4 | med 2.5 | flagged bid [2] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1076 22:29:00.091 (rec 22:29:00.087) BID 28888.25/2 28888.00/5 28887.75/3 28887.50/1 28887.25/2 28887.00/5 28886.75/6 28886.50/5 28886.25/5 28886.00/4 | med 4.5 | ASK 28889.50/1 28889.75/1 28890.00/2 28890.25/12 28890.50/1 28890.75/4 28891.00/2 28891.25/3 28891.50/12 28891.75/2 | med 2 | flagged bid [] ask [3, 8] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1077 22:29:15.091 (rec 22:29:15.089) BID 28888.00/3 28887.75/4 28887.50/3 28887.25/1 28887.00/2 28886.75/3 28886.50/2 28886.25/5 28886.00/4 28885.75/5 | med 3 | ASK 28889.50/1 28889.75/1 28890.00/3 28890.25/10 28890.50/1 28890.75/2 28891.00/1 28891.25/3 28891.50/11 28891.75/2 | med 2 | flagged bid [] ask [3, 8] | persistent bid [] ask [3, 8] | BWALLL NaN AWALLL 28890.25
j1078 22:29:30.091 (rec 22:29:30.084) BID 28888.25/3 28888.00/5 28887.75/4 28887.50/1 28887.25/3 28887.00/3 28886.75/4 28886.50/2 28886.25/4 28886.00/3 | med 3 | ASK 28889.75/1 28890.25/11 28890.75/1 28891.00/1 28891.25/3 28891.50/11 28891.75/2 28892.00/2 28892.25/4 28892.50/2 | med 2 | flagged bid [] ask [1, 5] | persistent bid [] ask [1, 5] | BWALLL NaN AWALLL 28890.25
j1079 22:29:45.091 (rec 22:29:44.887) BID 28887.25/1 28887.00/2 28886.75/3 28886.50/1 28886.25/3 28886.00/3 28885.75/4 28885.50/4 28885.25/4 28885.00/4 | med 3 | ASK 28888.25/2 28888.50/2 28888.75/3 28889.00/2 28889.25/3 28889.50/4 28889.75/3 28890.00/4 28890.25/10 28890.50/2 | med 3 | flagged bid [] ask [8] | persistent bid [] ask [8] | BWALLL NaN AWALLL 28890.25
j1080 22:30:00.091 (rec 22:29:59.940) BID 28888.50/1 28888.25/2 28888.00/4 28887.75/5 28887.50/4 28887.25/4 28887.00/4 28886.75/4 28886.50/3 28886.25/5 | med 4 | ASK 28889.75/2 28890.00/5 28890.25/4 28890.50/5 28890.75/4 28891.00/11 28891.25/3 28891.50/2 28891.75/2 28892.25/4 | med 4 | flagged bid [] ask [5] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1081 22:30:15.091 (rec 22:30:15.046) BID 28891.50/2 28891.25/5 28891.00/2 28890.75/4 28890.50/3 28890.25/3 28890.00/13 28889.75/2 28889.50/3 28889.25/3 | med 3 | ASK 28892.75/1 28893.00/11 28893.25/2 28893.50/2 28893.75/2 28894.00/4 28894.25/3 28894.50/3 28894.75/2 28895.00/3 | med 2.5 | flagged bid [6] ask [1] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1082 22:30:30.091 (rec 22:30:30.064) BID 28890.00/2 28889.75/1 28889.50/4 28889.25/2 28889.00/2 28888.75/3 28888.50/3 28888.25/3 28888.00/2 28887.75/4 | med 2.5 | ASK 28891.50/1 28891.75/3 28892.00/3 28892.25/3 28892.50/3 28892.75/4 28893.00/8 28893.25/4 28893.50/4 28893.75/3 | med 3 | flagged bid [] ask [6] | persistent bid [] ask [6] | BWALLL NaN AWALLL 28893.00
j1083 22:30:45.091 (rec 22:30:45.087) BID 28892.00/1 28891.75/2 28891.50/2 28891.25/2 28891.00/2 28890.75/2 28890.50/2 28890.25/2 28890.00/14 28889.75/6 | med 2 | ASK 28893.25/3 28893.50/5 28893.75/2 28894.00/2 28894.25/4 28894.50/2 28895.00/4 28895.25/4 28895.50/5 28895.75/3 | med 3.5 | flagged bid [8] ask [] | persistent bid [8] ask [] | BWALLL 28890.00 AWALLL NaN
j1084 22:31:00.091 (rec 22:31:00.088) BID 28887.25/3 28887.00/3 28886.75/4 28886.50/1 28886.25/2 28886.00/5 28885.75/3 28885.50/2 28885.25/4 28885.00/3 | med 3 | ASK 28888.75/3 28889.00/2 28889.25/3 28889.50/3 28889.75/1 28890.00/3 28890.25/2 28890.50/1 28890.75/5 28891.00/5 | med 3 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1085 22:31:15.091 (rec 22:31:14.674) BID 28886.00/2 28885.75/1 28885.50/2 28885.25/2 28885.00/3 28884.75/2 28884.50/4 28884.25/1 28884.00/3 28883.75/2 | med 2 | ASK 28887.50/4 28887.75/4 28888.00/2 28888.25/3 28888.50/2 28888.75/2 28889.00/1 28889.25/4 28889.50/5 28889.75/1 | med 2.5 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1086 22:31:30.091 (rec 22:31:30.088) BID 28887.50/2 28887.00/3 28886.75/3 28886.50/1 28886.25/3 28886.00/4 28885.75/3 28885.50/2 28885.25/3 28885.00/2 | med 3 | ASK 28888.25/1 28888.50/4 28888.75/2 28889.00/2 28889.25/1 28889.50/4 28889.75/2 28890.00/3 28890.25/1 28890.50/2 | med 2 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1087 22:31:45.091 (rec 22:31:44.996) BID 28879.50/1 28879.25/3 28879.00/2 28878.75/3 28878.50/4 28878.25/3 28878.00/4 28877.75/3 28877.50/2 28877.25/4 | med 3 | ASK 28880.00/1 28880.25/2 28880.50/2 28880.75/2 28881.00/3 28881.25/2 28881.50/3 28881.75/2 28882.00/3 28882.25/3 | med 2 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1088 22:32:00.091 (rec 22:32:00.074) BID 28877.25/1 28877.00/2 28876.75/1 28876.50/2 28876.25/3 28876.00/3 28875.75/2 28875.50/3 28875.25/3 28875.00/3 | med 2.5 | ASK 28878.00/1 28878.25/3 28878.50/3 28878.75/1 28879.00/2 28879.25/3 28879.50/1 28879.75/4 28880.00/2 28880.25/4 | med 2.5 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1089 22:32:15.091 (rec 22:32:15.088) BID 28875.75/1 28875.50/1 28875.25/3 28875.00/3 28874.75/3 28874.50/2 28874.25/3 28874.00/4 28873.75/5 28873.50/4 | med 3 | ASK 28876.50/1 28876.75/1 28877.00/3 28877.25/4 28877.50/2 28877.75/4 28878.00/3 28878.50/3 28878.75/3 28879.00/3 | med 3 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1090 22:32:30.091 (rec 22:32:29.998) BID 28869.75/1 28869.00/3 28868.75/4 28868.50/2 28868.25/4 28868.00/5 28867.75/2 28867.50/4 28867.25/2 28867.00/3 | med 3 | ASK 28870.50/2 28870.75/3 28871.00/1 28871.25/2 28871.50/3 28871.75/3 28872.00/1 28872.25/3 28872.50/3 28872.75/3 | med 3 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1091 22:32:45.091 (rec 22:32:44.996) BID 28865.00/2 28864.75/2 28864.50/4 28864.25/2 28864.00/2 28863.75/5 28863.50/4 28863.25/2 28863.00/5 28862.75/3 | med 2.5 | ASK 28865.75/1 28866.00/3 28866.25/2 28866.50/2 28866.75/4 28867.00/4 28867.25/2 28867.50/2 28867.75/1 28868.00/3 | med 2 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1092 22:33:00.091 (rec 22:33:00.068) BID 28865.75/1 28865.50/2 28865.25/3 28865.00/3 28864.75/3 28864.50/2 28864.25/3 28864.00/3 28863.75/4 28863.50/4 | med 3 | ASK 28866.50/1 28866.75/4 28867.00/1 28867.25/1 28867.50/2 28867.75/2 28868.00/1 28868.25/3 28868.50/3 28868.75/3 | med 2 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1093 22:33:15.091 (rec 22:33:15.079) BID 28863.25/2 28863.00/3 28862.75/5 28862.50/2 28862.25/5 28862.00/2 28861.75/4 28861.50/3 28861.25/3 28861.00/3 | med 3 | ASK 28864.00/1 28864.25/2 28864.50/3 28864.75/4 28865.00/3 28865.25/3 28865.50/3 28865.75/3 28866.00/8 28866.25/2 | med 3 | flagged bid [] ask [8] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1094 22:33:30.091 (rec 22:33:29.996) BID 28869.25/1 28869.00/4 28868.75/2 28868.50/1 28868.25/4 28868.00/4 28867.75/4 28867.50/4 28867.25/2 28867.00/3 | med 3.5 | ASK 28870.00/1 28870.25/2 28870.50/2 28870.75/3 28871.00/4 28871.25/5 28871.50/4 28871.75/2 28872.00/3 28872.25/3 | med 3 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1095 22:33:45.091 (rec 22:33:44.996) BID 28881.50/2 28881.25/3 28881.00/2 28880.75/4 28880.50/4 28880.25/5 28880.00/5 28879.75/7 28879.50/4 28879.25/4 | med 4 | ASK 28882.25/1 28882.50/2 28882.75/2 28883.00/3 28883.25/3 28883.50/4 28883.75/3 28884.00/11 28884.25/4 28884.50/4 | med 3 | flagged bid [] ask [7] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1096 22:34:00.091 (rec 22:34:00.050) BID 28878.25/1 28878.00/2 28877.75/3 28877.50/2 28877.25/1 28877.00/3 28876.75/2 28876.50/3 28876.25/2 28876.00/4 | med 2 | ASK 28879.25/2 28879.50/2 28879.75/4 28880.00/2 28880.25/3 28880.50/2 28880.75/2 28881.00/5 28881.25/3 28881.50/2 | med 2 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1097 22:34:15.091 (rec 22:34:15.076) BID 28883.25/1 28883.00/1 28882.75/3 28882.50/3 28882.25/2 28882.00/4 28881.75/6 28881.50/3 28881.25/2 28881.00/4 | med 3 | ASK 28884.00/1 28884.25/2 28884.50/3 28884.75/2 28885.00/2 28885.25/3 28885.50/2 28885.75/4 28886.00/4 28886.25/3 | med 2.5 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1098 22:34:30.091 (rec 22:34:30.019) BID 28882.00/1 28881.75/3 28881.50/3 28881.00/5 28880.75/9 28880.50/4 28880.25/3 28880.00/3 28879.75/4 28879.50/4 | med 3.5 | ASK 28882.75/1 28883.00/3 28883.25/3 28883.50/3 28883.75/3 28884.00/3 28884.25/3 28884.50/3 28884.75/3 28885.00/2 | med 3 | flagged bid [4] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1099 22:34:45.091 (rec 22:34:44.845) BID 28876.25/1 28876.00/1 28875.75/3 28875.50/3 28875.25/2 28875.00/8 28874.75/2 28874.50/2 28874.25/4 28874.00/5 | med 2.5 | ASK 28877.25/1 28877.50/2 28877.75/3 28878.00/3 28878.25/3 28878.50/4 28878.75/3 28879.00/3 28879.25/4 28879.50/3 | med 3 | flagged bid [5] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
j1100 22:35:00.091 (rec 22:34:59.994) BID 28878.00/1 28877.75/1 28877.50/4 28877.25/1 28877.00/1 28876.75/3 28876.50/2 28876.25/2 28876.00/3 28875.75/2 | med 2 | ASK 28878.75/1 28879.00/3 28879.25/5 28879.50/2 28879.75/2 28880.00/2 28880.25/3 28880.50/1 28880.75/2 28881.00/3 | med 2 | flagged bid [] ask [] | persistent bid [] ask [] | BWALLL NaN AWALLL NaN
```
#### Minute lines for 22:00-00:00 ET of 2026-10-29/30: 120 minute rows in the minute grid, 2 with a wall line, recomputed from the snapshots with the fd_walls functions (walls, persist_all; R 2.0, MIN 8, MC 1) and compared with the stored BK_AWALLL / BK_BWALLL: 0 differences
```
minute start ET | sample j = floor((T - first)/15 s) | AWALLL (stored) | BWALLL (stored)
22:30 | 1079 | 28890.25 | NaN
22:31 | 1083 | NaN | 28890.00
```
#### Every base signal of the 22:00-00:00 ET window (tm15 bars; module side = side of the level event before INV; the book trades the flipped side)
```
bar close ET | O | H | L | C | prev C | T0 ET (prev close, whole s) | minute used | AWALLL | BWALLL | event | module side | trade side | filters (from SPEC table)
2026-10-29 22:30:15 | 28888.75 | 28892.00 | 28888.75 | 28892.00 | 28889.00 | 22:30:00 | 22:30 | 28890.25 | NaN | AWALLL LONG (C 28892.00 > 28890.25 >= prev C 28889.00) | +1 | -1 | PASS c28892.00<vw28978.67 | BLOCK c28892.00 ema200 28877.64 | PASS vr0.666 | BLOCK state+1 | BLOCK
2026-10-29 22:30:31 | 28892.50 | 28896.00 | 28889.75 | 28889.75 | 28892.00 | 22:30:15 | 22:30 | 28890.25 | NaN | AWALLL SHORT (C 28889.75 < 28890.25 <= prev C 28892.00) | -1 | +1 | BLOCK c28889.75>vw28978.58 | PASS c28889.75 ema200 28877.76 | PASS vr0.675 | PASS state+1 | BLOCK
2026-10-29 22:30:46 | 28891.00 | 28894.00 | 28889.75 | 28891.75 | 28889.75 | 22:30:31 | 22:30 | 28890.25 | NaN | AWALLL LONG (C 28891.75 > 28890.25 >= prev C 28889.75) | +1 | -1 | PASS c28891.75<vw28978.53 | BLOCK c28891.75 ema200 28877.90 | PASS vr0.665 | BLOCK state+1 | BLOCK
2026-10-29 22:31:00 | 28892.75 | 28893.00 | 28887.25 | 28888.25 | 28891.75 | 22:30:46 | 22:30 | 28890.25 | NaN | AWALLL SHORT (C 28888.25 < 28890.25 <= prev C 28891.75) | -1 | +1 | BLOCK c28888.25>vw28978.43 | PASS c28888.25 ema200 28878.00 | PASS vr0.670 | PASS state+1 | BLOCK
```

LIVE-FEED RISK (what this data says, no more): the research book is the exchange mbp-10 aggregated by price; NinjaTrader's 10 levels come from the broker feed. Nothing in this data can show whether the broker's level sizes differ (implied/spread orders, aggregation, update throttling); the sensitivity run (snapshot instant +/- 1 s, sizes +/- 10%) is EX-WALL's.


## EX-PACKS 18:02Z 1810Z: session-boundary rule for run-merged builders: NOT APPLICABLE to this page's bar row (time bars are built from every tick's own timestamp, no run merge); if a live builder merges prints for any other purpose, the last run before the 17:00 ET break belongs to the session of its first record and must not become the first print of Asia.


## SPEC 1732Z (RDO5-second-date; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). SECOND DATE: td 2026-11-06 (inside the NT8 tick files 5-6 Nov) for the tm15 wall fade; first date tables above are 10-29/10-30/11-10/11-13.

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `tm15`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is FLIPPED (INVERSE cell): trade side = - module side; filters, entry and bracket all use the trade side.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s30_T0_cd5`: target 120 pt, stop 30 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 3 eligible Asia signals listed (the date has 6 base signals in all sessions; the other 3 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | vr800<=1.5 (value) | B_adx_di (value) | ALL | TAKEN
2026-11-05 19:00:15 | 4998887 | E | +1 | -1 | BLOCK c26645.75<vw26547.16 | BLOCK c26645.75 ema200 26569.13 | PASS vr1.114 | BLOCK state+1 | BLOCK | -
2026-11-05 19:00:30 | 4998888 | E | -1 | +1 | PASS c26625.00>vw26547.65 | PASS c26625.00 ema200 26569.68 | PASS vr1.121 | PASS state+1 | PASS | TAKEN
2026-11-05 19:01:00 | 4998890 | E | +1 | -1 | BLOCK c26639.50<vw26548.31 | BLOCK c26639.50 ema200 26571.02 | PASS vr1.137 | BLOCK state+1 | BLOCK | -
```



## SPEC 1732Z (RDO5-both-dates; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Dates 2026-11-06 and 2026-11-10 together (earlier sections: 10-29, 10-30, 11-10, 11-13, 11-06).

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `tm15`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is FLIPPED (INVERSE cell): trade side = - module side; filters, entry and bracket all use the trade side.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s30_T0_cd5`: target 120 pt, stop 30 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 3 eligible Asia signals listed (the date has 6 base signals in all sessions; the other 3 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | vr800<=1.5 (value) | B_adx_di (value) | ALL | TAKEN
2026-11-05 19:00:15 | 4998887 | E | +1 | -1 | BLOCK c26645.75<vw26547.16 | BLOCK c26645.75 ema200 26569.13 | PASS vr1.114 | BLOCK state+1 | BLOCK | -
2026-11-05 19:00:30 | 4998888 | E | -1 | +1 | PASS c26625.00>vw26547.65 | PASS c26625.00 ema200 26569.68 | PASS vr1.121 | PASS state+1 | PASS | TAKEN
2026-11-05 19:01:00 | 4998890 | E | +1 | -1 | BLOCK c26639.50<vw26548.31 | BLOCK c26639.50 ema200 26571.02 | PASS vr1.137 | BLOCK state+1 | BLOCK | -
```
##### trading date 20261110: 2 eligible Asia signals listed (the date has 16 base signals in all sessions; the other 14 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vwap side (value) | ema200 (value) | vr800<=1.5 (value) | B_adx_di (value) | ALL | TAKEN
2026-11-09 23:24:31 | 5010981 | E | +1 | -1 | PASS c27946.50<vw27994.26 | BLOCK c27946.50 ema200 27917.10 | PASS vr0.971 | BLOCK state+1 | BLOCK | -
2026-11-09 23:25:02 | 5010983 | E | -1 | +1 | BLOCK c27943.75>vw27994.21 | PASS c27943.75 ema200 27917.64 | PASS vr0.901 | PASS state+1 | BLOCK | -
```

