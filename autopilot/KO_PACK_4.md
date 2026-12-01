# KO_PACK_4: BOTH8: 30-second TIME bars, VWAP-band break (both sides) + EMA100 + vol regime 800/1.0 + MACD histogram state, wide 120 / 60, no time exit (EX-PACKS, 2026-12-01; research only, nothing on live/execution servers)

Status: CANDIDATE from the knock-out programme (KNOCKOUT_BOTH_SIDED_ASIA.md, exact-engine table row 8 of 30): chosen on P0 (2026-05-13..11-13) from the Asia ladder population, passes net > 0 and >= 60% of P0 net per session in P1 and P2, long share 35-65% in P0-P2; exact engine all five periods positive: YES; both worst NQ quarters positive: YES. Weak spot: P3 (2024-11..2025-05) is thin on the exact engine (+$5,320 on a $17,796 drawdown, R/DD 0.3; tape +$4,232). Time-built row, so no print-count or tick-merge dependence (NT8 second bars). Selected after seeing all periods; not yet a build decision. Coding order set by the relay: KO_PACK_1, KO_PACK_3, then this pack.

## Exact-engine record (set TL3_HF_BOTH8_tm30, 1 lot, book MF1, fee $4.84/trade; exact runs end 2026-10-30) beside the tape estimator (this page's own run, to 2026-11-13)
| period | exact net $ / max DD $ / R/DD | tape trades | tape net $ | tape max DD $ | tape R/DD | tape longs net $ | tape shorts net $ |
|---|---|---|---|---|---|---|---|
| P0 | 34,783 / 11,251 / 3.1 | 280 | 38,440 | 11,646 | 3.3 | 17,655 | 20,785 |
| P1 | 38,384 / 9,187 / 4.2 | 210 | 35,715 | 15,849 | 2.25 | 25,273 | 10,442 |
| P2 | 17,998 / 9,751 / 1.8 | 162 | 30,299 | 9,261 | 3.27 | 24,465 | 5,833 |
| P3 | 5,320 / 17,796 / 0.3 | 191 | 4,232 | 18,818 | 0.22 | 6,545 | -2,313 |
| P4 | 30,131 / 8,931 / 3.4 | 167 | 31,240 | 10,625 | 2.94 | 27,437 | 3,803 |

Exact P0 longs / shorts net $: 16,264 / 18,519; worst NQ quarters (net $ of the cell): Aug-Oct 2023 321, Jan-Mar 2025 5,579; exact/tape ratio P0, P1, P2: 0.90, 1.07, 0.59. Periods: P0 2026-05-13..11-13, P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12.

## Definitions
Cell: row `tm30`, base `LAD_bands_vwap_break_55586_both_WITH`, filter set `ema100+vr800_1+B_macd`, bracket `e_t120_s60_T0_cd5`.

## Bar row (own epoch-aligned time bars, th_swap/tbars.py + mk_tbars.py, stored /mnt/l2/l2vast/_major_sw/tbars/tm30/<YYYYMM>.parquet; columns o,h,l,c,v,dlt,t_close,sess_id; part = 0 for all bars)
* tm30: 30-second bars on the UTC epoch grid, a bar exists only if it has a print, known at its nominal end or the first print of the next bar if that is later (NT8 close convention); session id of a bar = session of its nominal end instant. Code and details in the EX-PACKS section below.

## Triggers (grid registry modules, code/th_grid/<module>.py, signal_fn(bars, params) -> (side, bar_idx, sig_ts); edge events, evaluated on bar i with bars <= i)
* base_55586: trig_bands_vwap | break | {"minbars": 30, "k": 1.0} | mode both (plain variant: 30 bars of warm-up, k 1.0 sd).
## Filters (code/hf/hf_stack.build_words; all read AT THE SIGNAL BAR i close, causal, on the row's continuous bar series; long needs the condition true, short needs its mirror)
* ema100: close_i > EMA(close, span=100, adjust=False) (short: <).
* vr800_1: ATR14_i / ATR800_i <= 1.0, Wilder (ewm alpha=1/n, adjust=False) of true range of the row's bars; same for long and short.
* B_macd: trig_trend_macd.state_fn (DEFAULTS variant signal, len 12, width 0.0) on the same bars: state_i == +1 for long, -1 for short.
## Tape-blocked signal rule and bracket (code/hf/hf_core.py walk_multi + block_acc, identical to gcore2.walk1 on 2,400 test trades)
* entry: market order stamped known_ts + 1 s, filled at the first print at/after it + measured slip (autopilot/BAR_SLIPPAGE_TABLE.csv, 2 lots, session x bar family: price rows 'rng', activity rows 'vol'); one position at a time per cell; a signal is skipped while a trade is open or within the cooldown: cd1 = no new entry on the bar in which the exit happened (entry bar index must exceed the exit bar), cd5 = 5 bars after the exit's bar; cap none.
* bracket: stop = first print at or through the stop level, exit print minus/plus 1 tick; target = first print one tick THROUGH the target level, exit at the level; T0 = no time exit, every trade flat at the session end (Asia 02:00 ET) at the last print -/+ 1 tick (bell); T<m> = time exit m minutes after the fill, first print after it.
* fee $4.84 per lot round trip (0.242 pt); points x $20.
* NOTE: in the exact engine the same events are injected through th_majorf/mf_inject (uw_inject style, native stop/target bracket, engine fills): the engine blocks while a position is open and applies its gates (taken ~60% of tape signals in the RV template).

## VECTORS (generated from the stored bar row + tape by code/hf/ko_pack.py on the tape-estimator trade list of this page's own run; the module state functions and filter bits are the ones the stacked run used)
### Trigger as coded
- module `th_grid/trig_bands_vwap.py`, `signal_fn(b, par)`, par = {"minbars": 30, "k": 1.0} with variant = `break`, mode `both`, side convention of this cell: WITH (as the module emits); base tag `LAD_bands_vwap_break_55586_both_WITH`
- module docstring:
```

```
- row `tm30`: 2549857 bars
### Filters (mask M = 16642 binary 0b100000100000010; a signal passes iff (word & M) == M; word = WL for long, WS for short)
- bit 1: close vs EMA100 (pandas ewm span 100 adjust False on the continuous close series)
- bit 8: volatility regime: ATR14 (Wilder alpha 1/14) / ATR800 (Wilder alpha 1/800) <= 1.0 (same for both sides)
- bit 14: second trigger state trig_trend_macd: module.state_fn(b, DEFAULTS) == +1 long / -1 short; DEFAULTS={"variant": "signal", "len": 12, "width": 0.0}
- state is read at the SIGNAL BAR itself (index bar_idx = the bar whose closing print revealed the signal, known_ts); no look-ahead beyond that bar; part bars: only bars with part_ok & sess_ok & session code 0 (Asia) are eligible.
### Bracket / trade control (cell `e_t120_s60_T0_cd5`)
- family e: target 120 pt, stop 60 pt, time exit 0 min (0 = none, session end 02:00 ET flat), cooldown 5 completed bars after an exit, one position at a time, 1 lot; entry = first print >= known_ts + 1 s + measured slip (hf_core walk), stop fills at the first print at/through the level, target needs a print 1 tick THROUGH (HF_TGT_OFF=1); fee $4.84 per lot.
### Counts
- signals of the base trigger in Asia eligible bars: 24263; PASS the filter mask: 12084; trades in the tape list: 1303
### Last 30 PASSING signals, then the last 30 BLOCKED signals (state of each required condition; TAKEN = a trade exists in the tape list for that bar, else cooldown / open position / session rule)
```
2026-11-10 19:35:35 bar 2541767 side +1 o/h/l/c 27967.00/27972.25/27967.00/27971.50 dlt 21 vw 27938.98 ema100 27951.03 ema200 27933.71 ema500 27874.69 atr14 8.318 atr800 12.977 vr800 0.641 | b1=ok b8=ok b14=ok | PASS -
2026-11-10 20:14:30 bar 2541845 side +1 o/h/l/c 28001.00/28013.00/28000.50/28005.00 dlt 38 vw 27962.72 ema100 27982.33 ema200 27964.44 ema500 27905.62 atr14 12.203 atr800 12.579 vr800 0.970 | b1=ok b8=ok b14=ok | PASS TAKEN
2026-11-10 20:17:00 bar 2541850 side +1 o/h/l/c 28002.75/28005.25/28001.00/28005.00 dlt 0 vw 27963.40 ema100 27984.29 ema200 27966.31 ema500 27907.55 atr14 10.710 atr800 12.547 vr800 0.854 | b1=ok b8=ok b14=ok | PASS -
2026-11-10 20:19:00 bar 2541854 side +1 o/h/l/c 28003.50/28011.75/28000.00/28011.75 dlt 5 vw 27963.95 ema100 27985.89 ema200 27967.83 ema500 27909.10 atr14 10.355 atr800 12.531 vr800 0.826 | b1=ok b8=ok b14=ok | PASS -
2026-11-10 20:21:00 bar 2541858 side +1 o/h/l/c 28004.00/28020.50/28002.50/28018.25 dlt 40 vw 27964.75 ema100 27987.93 ema200 27969.58 ema500 27910.74 atr14 11.159 atr800 12.534 vr800 0.890 | b1=ok b8=ok b14=ok | PASS -
2026-11-10 21:13:00 bar 2541962 side +1 o/h/l/c 28079.00/28086.25/28075.25/28085.25 dlt 15 vw 28011.31 ema100 28074.79 ema200 28045.14 ema500 27970.12 atr14 9.408 atr800 12.181 vr800 0.772 | b1=ok b8=ok b14=ok | PASS TAKEN
2026-11-10 21:14:45 bar 2541965 side +1 o/h/l/c 28081.00/28082.75/28079.50/28081.00 dlt -6 vw 28011.70 ema100 28075.10 ema200 28046.17 ema500 27971.43 atr14 8.808 atr800 12.160 vr800 0.724 | b1=ok b8=ok b14=ok | PASS -
2026-11-10 21:19:30 bar 2541975 side +1 o/h/l/c 28077.00/28088.75/28077.00/28087.25 dlt 43 vw 28013.00 ema100 28075.45 ema200 28049.09 ema500 27975.56 atr14 8.516 atr800 12.111 vr800 0.703 | b1=ok b8=ok b14=ok | PASS -
2026-11-10 21:22:30 bar 2541981 side +1 o/h/l/c 28078.75/28089.25/28077.25/28088.25 dlt 15 vw 28013.91 ema100 28076.43 ema200 28051.13 ema500 27978.14 atr14 8.443 atr800 12.082 vr800 0.699 | b1=ok b8=ok b14=ok | PASS -
2026-11-11 19:25:00 bar 2544506 side +1 o/h/l/c 28248.50/28259.50/28248.25/28256.00 dlt 34 vw 28220.20 ema100 28234.04 ema200 28271.63 ema500 28371.29 atr14 10.674 atr800 11.436 vr800 0.933 | b1=ok b8=ok b14=ok | PASS TAKEN
2026-11-11 19:26:30 bar 2544509 side +1 o/h/l/c 28252.50/28270.00/28251.75/28264.50 dlt 83 vw 28220.61 ema100 28235.33 ema200 28271.17 ema500 28369.92 atr14 11.124 atr800 11.441 vr800 0.972 | b1=ok b8=ok b14=ok | PASS -
2026-11-11 20:27:30 bar 2544631 side +1 o/h/l/c 28248.50/28253.50/28246.00/28253.00 dlt -6 vw 28221.33 ema100 28225.39 ema200 28237.74 ema500 28313.54 atr14 9.330 atr800 11.159 vr800 0.836 | b1=ok b8=ok b14=ok | PASS TAKEN
2026-11-12 00:04:00 bar 2545064 side -1 o/h/l/c 28200.50/28204.25/28199.25/28199.50 dlt -6 vw 28247.10 ema100 28224.52 ema200 28238.64 ema500 28266.97 atr14 5.811 atr800 9.899 vr800 0.587 | b1=ok b8=ok b14=ok | PASS -
2026-11-12 00:12:02 bar 2545080 side -1 o/h/l/c 28201.00/28201.00/28194.00/28195.00 dlt -11 vw 28246.31 ema100 28218.52 ema200 28233.32 ema500 28262.99 atr14 8.218 atr800 9.901 vr800 0.830 | b1=ok b8=ok b14=ok | PASS TAKEN
2026-11-12 01:33:30 bar 2545243 side -1 o/h/l/c 28185.75/28185.75/28175.75/28176.25 dlt 12 vw 28235.95 ema100 28188.59 ema200 28190.50 ema500 28220.91 atr14 7.639 atr800 9.594 vr800 0.796 | b1=ok b8=ok b14=ok | PASS -
2026-11-12 01:43:00 bar 2545262 side -1 o/h/l/c 28191.75/28195.50/28181.00/28181.25 dlt -114 vw 28235.11 ema100 28190.19 ema200 28191.00 ema500 28218.89 atr14 8.251 atr800 9.563 vr800 0.863 | b1=ok b8=ok b14=ok | PASS -
2026-11-12 01:48:00 bar 2545272 side -1 o/h/l/c 28189.75/28189.75/28180.25/28180.50 dlt -8 vw 28234.83 ema100 28188.79 ema200 28190.18 ema500 28217.46 atr14 7.224 atr800 9.519 vr800 0.759 | b1=ok b8=ok b14=ok | PASS -
2026-11-12 18:29:00 bar 2547154 side +1 o/h/l/c 28470.00/28488.25/28470.00/28484.00 dlt 45 vw 28461.65 ema100 28449.23 ema200 28430.74 ema500 28416.59 atr14 7.557 atr800 13.528 vr800 0.559 | b1=ok b8=ok b14=ok | PASS TAKEN
2026-11-12 18:30:00 bar 2547156 side +1 o/h/l/c 28481.00/28494.25/28481.00/28493.75 dlt 30 vw 28462.62 ema100 28450.71 ema200 28431.85 ema500 28417.15 atr14 8.048 atr800 13.522 vr800 0.595 | b1=ok b8=ok b14=ok | PASS -
2026-11-12 19:01:00 bar 2547218 side +1 o/h/l/c 28558.50/28568.50/28557.25/28567.00 dlt 16 vw 28519.00 ema100 28513.13 ema200 28480.68 ema500 28443.43 atr14 10.362 atr800 13.293 vr800 0.780 | b1=ok b8=ok b14=ok | PASS TAKEN
2026-11-12 19:36:00 bar 2547288 side -1 o/h/l/c 28505.00/28507.25/28480.00/28481.00 dlt -166 vw 28529.35 ema100 28533.47 ema200 28513.05 ema500 28468.95 atr14 9.027 atr800 12.930 vr800 0.698 | b1=ok b8=ok b14=ok | PASS TAKEN
2026-11-12 19:38:30 bar 2547293 side -1 o/h/l/c 28487.75/28488.50/28476.00/28478.00 dlt -28 vw 28528.03 ema100 28528.55 ema200 28511.53 ema500 28469.21 atr14 9.130 atr800 12.908 vr800 0.707 | b1=ok b8=ok b14=ok | PASS -
2026-11-12 20:04:01 bar 2547344 side -1 o/h/l/c 28482.00/28483.00/28460.50/28466.50 dlt -20 vw 28521.16 ema100 28500.35 ema200 28500.36 ema500 28471.75 atr14 9.827 atr800 12.618 vr800 0.779 | b1=ok b8=ok b14=ok | PASS -
2026-11-12 20:23:02 bar 2547382 side +1 o/h/l/c 28555.00/28561.75/28554.50/28560.75 dlt -9 vw 28518.53 ema100 28506.95 ema200 28503.19 ema500 28476.76 atr14 10.645 atr800 12.582 vr800 0.846 | b1=ok b8=ok b14=ok | PASS TAKEN
2026-11-12 20:32:00 bar 2547400 side +1 o/h/l/c 28559.75/28564.50/28558.00/28564.50 dlt 15 vw 28520.33 ema100 28520.14 ema200 28511.01 ema500 28481.89 atr14 10.211 atr800 12.516 vr800 0.816 | b1=ok b8=ok b14=ok | PASS -
2026-11-12 20:51:00 bar 2547438 side +1 o/h/l/c 28560.50/28568.00/28558.75/28565.75 dlt 22 vw 28522.68 ema100 28538.19 ema200 28524.55 ema500 28492.02 atr14 7.719 atr800 12.306 vr800 0.627 | b1=ok b8=ok b14=ok | PASS -
2026-11-12 20:53:00 bar 2547442 side +1 o/h/l/c 28562.00/28566.50/28561.25/28566.50 dlt 14 vw 28523.18 ema100 28540.39 ema200 28526.21 ema500 28493.21 atr14 7.515 atr800 12.279 vr800 0.612 | b1=ok b8=ok b14=ok | PASS -
2026-11-12 20:55:03 bar 2547446 side +1 o/h/l/c 28565.50/28567.50/28565.50/28567.25 dlt -8 vw 28523.35 ema100 28542.41 ema200 28527.80 ema500 28494.38 atr14 6.958 atr800 12.246 vr800 0.568 | b1=ok b8=ok b14=ok | PASS -
2026-11-12 21:52:00 bar 2547560 side -1 o/h/l/c 28487.00/28487.00/28474.75/28476.00 dlt -41 vw 28524.97 ema100 28523.87 ema200 28527.27 ema500 28507.68 atr14 8.162 atr800 11.769 vr800 0.694 | b1=ok b8=ok b14=ok | PASS TAKEN
2026-11-12 22:08:30 bar 2547593 side -1 o/h/l/c 28490.25/28490.50/28470.50/28470.50 dlt -96 vw 28523.28 ema100 28507.86 ema200 28516.82 ema500 28505.45 atr14 8.548 atr800 11.643 vr800 0.734 | b1=ok b8=ok b14=ok | PASS -
--- blocked ---
2026-11-10 18:38:31 bar 2541653 side +1 o/h/l/c 27950.25/27960.75/27946.75/27960.75 dlt 30 vw 27918.35 ema100 27921.80 ema200 27890.96 ema500 27828.98 atr14 11.064 atr800 13.763 vr800 0.804 | b1=ok b8=ok b14=NO | BLOCK -
2026-11-10 18:46:34 bar 2541669 side +1 o/h/l/c 27955.75/27969.25/27955.75/27967.00 dlt 10 vw 27923.60 ema100 27933.72 ema200 27901.96 ema500 27837.44 atr14 9.774 atr800 13.671 vr800 0.715 | b1=ok b8=ok b14=NO | BLOCK -
2026-11-10 19:37:32 bar 2541771 side +1 o/h/l/c 27972.00/27980.00/27972.00/27974.75 dlt 20 vw 27939.46 ema100 27952.58 ema200 27935.18 ema500 27876.22 atr14 7.651 atr800 12.940 vr800 0.591 | b1=ok b8=ok b14=NO | BLOCK -
2026-11-10 21:07:30 bar 2541951 side +1 o/h/l/c 28078.00/28083.75/28077.75/28083.50 dlt -7 vw 28009.64 ema100 28074.83 ema200 28041.72 ema500 27965.42 atr14 9.989 atr800 12.221 vr800 0.817 | b1=ok b8=ok b14=NO | BLOCK -
2026-11-10 22:02:30 bar 2542061 side +1 o/h/l/c 28095.75/28106.25/28095.00/28103.50 dlt 17 vw 28024.98 ema100 28100.03 ema200 28081.18 ema500 28012.98 atr14 6.728 atr800 11.577 vr800 0.581 | b1=ok b8=ok b14=NO | BLOCK -
2026-11-11 18:15:30 bar 2544367 side -1 o/h/l/c 28141.25/28151.75/28131.75/28139.25 dlt -75 vw 28215.23 ema100 28346.35 ema200 28411.89 ema500 28480.81 atr14 24.890 atr800 10.623 vr800 2.343 | b1=ok b8=NO b14=NO | BLOCK -
2026-11-11 18:21:00 bar 2544378 side -1 o/h/l/c 28179.25/28183.50/28160.00/28165.75 dlt -40 vw 28208.89 ema100 28311.73 ema200 28386.79 ema500 28467.46 atr14 20.933 atr800 10.730 vr800 1.951 | b1=ok b8=NO b14=NO | BLOCK -
2026-11-11 18:22:00 bar 2544380 side -1 o/h/l/c 28181.75/28192.00/28167.50/28168.00 dlt 35 vw 28208.02 ema100 28306.34 ema200 28382.58 ema500 28465.13 atr14 21.325 atr800 10.763 vr800 1.981 | b1=ok b8=NO b14=NO | BLOCK -
2026-11-11 18:29:00 bar 2544394 side +1 o/h/l/c 28232.25/28265.50/28229.75/28260.25 dlt 126 vw 28209.45 ema100 28283.77 ema200 28360.44 ema500 28451.37 atr14 21.896 atr800 10.963 vr800 1.997 | b1=NO b8=NO b14=ok | BLOCK -
2026-11-11 19:06:30 bar 2544469 side +1 o/h/l/c 28239.50/28264.50/28238.75/28260.50 dlt 22 vw 28220.32 ema100 28241.40 ema200 28292.17 ema500 28394.65 atr14 15.407 atr800 11.396 vr800 1.352 | b1=ok b8=NO b14=ok | BLOCK -
2026-11-11 19:12:30 bar 2544481 side -1 o/h/l/c 28186.00/28186.00/28173.50/28177.25 dlt 23 vw 28219.88 ema100 28234.78 ema200 28283.01 ema500 28386.08 atr14 14.479 atr800 11.436 vr800 1.266 | b1=ok b8=NO b14=ok | BLOCK -
2026-11-11 21:47:30 bar 2544791 side +1 o/h/l/c 28286.50/28302.75/28286.50/28301.75 dlt 72 vw 28244.39 ema100 28316.06 ema200 28299.58 ema500 28312.09 atr14 10.016 atr800 10.855 vr800 0.923 | b1=NO b8=ok b14=NO | BLOCK -
2026-11-11 21:55:40 bar 2544807 side +1 o/h/l/c 28294.00/28296.50/28292.75/28296.25 dlt -8 vw 28245.40 ema100 28311.38 ema200 28299.50 ema500 28311.28 atr14 8.420 atr800 10.791 vr800 0.780 | b1=NO b8=ok b14=ok | BLOCK -
2026-11-11 21:56:30 bar 2544809 side +1 o/h/l/c 28294.00/28301.00/28294.00/28298.25 dlt 2 vw 28245.46 ema100 28310.77 ema200 28299.43 ema500 28311.16 atr14 8.329 atr800 10.784 vr800 0.772 | b1=NO b8=ok b14=ok | BLOCK -
2026-11-11 21:58:01 bar 2544812 side +1 o/h/l/c 28291.50/28297.00/28291.50/28295.75 dlt -5 vw 28245.56 ema100 28309.84 ema200 28299.29 ema500 28310.97 atr14 7.942 atr800 10.768 vr800 0.738 | b1=NO b8=ok b14=ok | BLOCK -
2026-11-11 22:12:30 bar 2544841 side +1 o/h/l/c 28297.50/28300.75/28292.00/28300.00 dlt 0 vw 28248.08 ema100 28310.01 ema200 28302.12 ema500 28310.93 atr14 7.852 atr800 10.690 vr800 0.734 | b1=NO b8=ok b14=NO | BLOCK -
2026-11-12 00:09:30 bar 2545075 side -1 o/h/l/c 28201.25/28204.50/28194.25/28194.25 dlt -2 vw 28246.47 ema100 28220.47 ema200 28235.02 ema500 28264.26 atr14 8.827 atr800 9.920 vr800 0.890 | b1=ok b8=ok b14=NO | BLOCK -
2026-11-12 01:07:30 bar 2545191 side -1 o/h/l/c 28189.50/28190.50/28180.00/28180.25 dlt -41 vw 28237.42 ema100 28165.26 ema200 28182.86 ema500 28225.33 atr14 8.722 atr800 9.723 vr800 0.897 | b1=NO b8=ok b14=NO | BLOCK -
2026-11-12 01:09:00 bar 2545194 side -1 o/h/l/c 28190.50/28190.50/28180.75/28182.75 dlt -55 vw 28237.26 ema100 28166.36 ema200 28182.90 ema500 28224.84 atr14 8.939 atr800 9.723 vr800 0.919 | b1=NO b8=ok b14=NO | BLOCK -
2026-11-12 19:09:30 bar 2547235 side +1 o/h/l/c 28570.25/28575.00/28568.50/28572.75 dlt 33 vw 28526.34 ema100 28530.41 ema200 28495.14 ema500 28451.96 atr14 11.112 atr800 13.242 vr800 0.839 | b1=ok b8=ok b14=NO | BLOCK -
2026-11-12 19:13:30 bar 2547243 side +1 o/h/l/c 28570.00/28574.50/28570.00/28573.50 dlt 16 vw 28527.15 ema100 28535.96 ema200 28500.73 ema500 28455.61 atr14 8.767 atr800 13.169 vr800 0.666 | b1=ok b8=ok b14=NO | BLOCK -
2026-11-12 19:47:00 bar 2547310 side -1 o/h/l/c 28486.50/28487.75/28478.00/28478.00 dlt -58 vw 28524.89 ema100 28512.75 ema200 28505.62 ema500 28469.50 atr14 8.460 atr800 12.803 vr800 0.661 | b1=ok b8=ok b14=NO | BLOCK -
2026-11-12 19:50:30 bar 2547317 side -1 o/h/l/c 28486.00/28488.50/28475.00/28476.50 dlt -28 vw 28523.98 ema100 28508.60 ema200 28503.95 ema500 28469.82 atr14 8.190 atr800 12.758 vr800 0.642 | b1=ok b8=ok b14=NO | BLOCK -
2026-11-12 20:12:30 bar 2547361 side -1 o/h/l/c 28493.25/28493.25/28469.75/28471.75 dlt -49 vw 28517.68 ema100 28493.77 ema200 28496.70 ema500 28472.07 atr14 12.529 atr800 12.629 vr800 0.992 | b1=ok b8=ok b14=NO | BLOCK -
2026-11-12 20:31:00 bar 2547398 side +1 o/h/l/c 28557.25/28568.25/28557.25/28562.50 dlt 38 vw 28520.18 ema100 28518.44 ema200 28509.98 ema500 28481.25 atr14 10.631 atr800 12.528 vr800 0.849 | b1=ok b8=ok b14=NO | BLOCK -
2026-11-12 20:37:01 bar 2547410 side +1 o/h/l/c 28560.50/28570.00/28559.75/28563.25 dlt 27 vw 28521.18 ema100 28526.21 ema200 28515.06 ema500 28484.70 atr14 10.265 atr800 12.484 vr800 0.822 | b1=ok b8=ok b14=NO | BLOCK -
2026-11-12 20:57:00 bar 2547450 side +1 o/h/l/c 28562.00/28566.00/28561.50/28565.25 dlt 2 vw 28523.51 ema100 28544.20 ema200 28529.28 ema500 28495.51 atr14 6.280 atr800 12.206 vr800 0.514 | b1=ok b8=ok b14=NO | BLOCK -
2026-11-12 21:01:02 bar 2547458 side +1 o/h/l/c 28562.00/28568.00/28559.50/28567.75 dlt 7 vw 28523.97 ema100 28547.80 ema200 28532.30 ema500 28497.81 atr14 6.179 atr800 12.142 vr800 0.509 | b1=ok b8=ok b14=NO | BLOCK -
2026-11-12 21:57:00 bar 2547570 side -1 o/h/l/c 28488.50/28489.25/28482.00/28482.25 dlt -19 vw 28524.09 ema100 28515.49 ema200 28522.53 ema500 28506.49 atr14 8.646 atr800 11.739 vr800 0.737 | b1=ok b8=ok b14=NO | BLOCK -
2026-11-12 22:00:00 bar 2547576 side -1 o/h/l/c 28492.75/28492.75/28482.50/28483.75 dlt -9 vw 28523.89 ema100 28512.16 ema200 28520.40 ema500 28506.00 atr14 8.233 atr800 11.705 vr800 0.703 | b1=ok b8=ok b14=NO | BLOCK -
```
### 60 bars ending at the last PASS signal bar (2026-11-12 22:08:30): every intermediate value
```
bar | close ts ET | o | h | l | c | dlt | vw | ema100 | ema200 | ema500 | tr | atr14 | atr800 | vr800 | supertrend | macd | psar | adx_di | heikin | hma_turn | kama | ma_ema
2547534 | 2026-11-12 21:39:00 | 28536.75 | 28538.50 | 28533.00 | 28533.00 | -17 | 28525.61 | 28534.59 | 28532.66 | 28507.46 | 5.50 | 8.704 | 11.899 | 0.732 | +1 -1 -1 +1 -1 +1 +1 +1
2547535 | 2026-11-12 21:39:32 | 28533.00 | 28535.00 | 28531.00 | 28534.00 | -3 | 28525.62 | 28534.57 | 28532.68 | 28507.56 | 4.00 | 8.368 | 11.889 | 0.704 | +1 -1 -1 +1 -1 +1 +1 +1
2547536 | 2026-11-12 21:40:01 | 28534.25 | 28537.50 | 28534.25 | 28537.50 | 5 | 28525.62 | 28534.63 | 28532.72 | 28507.68 | 3.50 | 8.020 | 11.878 | 0.675 | +1 -1 -1 +1 -1 +1 +1 +1
2547537 | 2026-11-12 21:40:30 | 28536.75 | 28538.25 | 28533.00 | 28533.00 | -2 | 28525.63 | 28534.60 | 28532.73 | 28507.78 | 5.25 | 7.823 | 11.870 | 0.659 | +1 -1 -1 +1 -1 +1 +1 +1
2547538 | 2026-11-12 21:41:04 | 28533.25 | 28535.50 | 28530.00 | 28530.75 | -10 | 28525.64 | 28534.52 | 28532.71 | 28507.87 | 5.50 | 7.657 | 11.862 | 0.645 | +1 -1 -1 +1 -1 +1 +1 -1
2547539 | 2026-11-12 21:41:31 | 28529.25 | 28529.25 | 28520.00 | 28524.50 | -37 | 28525.64 | 28534.33 | 28532.63 | 28507.94 | 10.75 | 7.878 | 11.861 | 0.664 | +1 -1 -1 +1 -1 -1 +1 -1
2547540 | 2026-11-12 21:42:00 | 28524.50 | 28525.00 | 28516.50 | 28519.00 | -33 | 28525.63 | 28534.02 | 28532.49 | 28507.99 | 8.50 | 7.922 | 11.857 | 0.668 | +1 -1 -1 +1 -1 -1 -1 -1
2547541 | 2026-11-12 21:42:30 | 28520.50 | 28524.50 | 28517.25 | 28524.50 | -2 | 28525.62 | 28533.83 | 28532.41 | 28508.05 | 7.25 | 7.874 | 11.851 | 0.664 | +1 -1 -1 +1 -1 -1 +1 -1
2547542 | 2026-11-12 21:43:00 | 28524.50 | 28529.50 | 28521.25 | 28522.25 | 13 | 28525.62 | 28533.60 | 28532.31 | 28508.11 | 8.25 | 7.901 | 11.846 | 0.667 | +1 -1 -1 +1 -1 -1 -1 -1
2547543 | 2026-11-12 21:43:30 | 28523.00 | 28523.50 | 28514.50 | 28516.75 | 1 | 28525.61 | 28533.27 | 28532.16 | 28508.14 | 9.00 | 7.979 | 11.843 | 0.674 | +1 -1 -1 +1 -1 -1 -1 -1
2547544 | 2026-11-12 21:44:00 | 28513.50 | 28514.25 | 28505.50 | 28507.00 | -19 | 28525.57 | 28532.75 | 28531.90 | 28508.14 | 11.25 | 8.213 | 11.842 | 0.694 | -1 -1 -1 +1 -1 -1 -1 -1
2547545 | 2026-11-12 21:44:30 | 28506.75 | 28506.75 | 28499.50 | 28503.75 | -17 | 28525.52 | 28532.18 | 28531.62 | 28508.12 | 7.50 | 8.162 | 11.837 | 0.690 | -1 -1 -1 +1 -1 -1 -1 -1
2547546 | 2026-11-12 21:45:00 | 28499.50 | 28500.75 | 28492.25 | 28493.00 | -20 | 28525.47 | 28531.40 | 28531.24 | 28508.06 | 11.50 | 8.401 | 11.836 | 0.710 | -1 -1 -1 +1 -1 -1 -1 -1
2547547 | 2026-11-12 21:45:30 | 28491.50 | 28507.50 | 28490.50 | 28507.50 | 15 | 28525.42 | 28530.93 | 28531.00 | 28508.06 | 17.00 | 9.015 | 11.843 | 0.761 | -1 -1 -1 +1 -1 -1 -1 -1
2547548 | 2026-11-12 21:46:00 | 28508.25 | 28511.50 | 28505.75 | 28507.75 | 41 | 28525.39 | 28530.47 | 28530.77 | 28508.06 | 5.75 | 8.782 | 11.835 | 0.742 | -1 -1 +1 +1 -1 -1 -1 -1
2547549 | 2026-11-12 21:46:30 | 28507.00 | 28510.00 | 28501.00 | 28509.25 | -1 | 28525.37 | 28530.05 | 28530.56 | 28508.06 | 9.00 | 8.797 | 11.831 | 0.744 | -1 -1 +1 +1 -1 -1 -1 -1
2547550 | 2026-11-12 21:47:01 | 28509.75 | 28511.75 | 28504.00 | 28505.00 | 12 | 28525.36 | 28529.55 | 28530.30 | 28508.05 | 7.75 | 8.722 | 11.826 | 0.738 | -1 -1 +1 +1 +1 +1 -1 -1
2547551 | 2026-11-12 21:47:30 | 28505.50 | 28508.25 | 28503.75 | 28503.75 | -3 | 28525.35 | 28529.04 | 28530.04 | 28508.03 | 4.50 | 8.421 | 11.817 | 0.713 | -1 -1 +1 +1 +1 +1 -1 -1
2547552 | 2026-11-12 21:48:01 | 28503.50 | 28505.75 | 28499.75 | 28501.25 | -8 | 28525.32 | 28528.49 | 28529.75 | 28508.00 | 6.00 | 8.248 | 11.810 | 0.698 | -1 -1 +1 +1 +1 +1 -1 -1
2547553 | 2026-11-12 21:48:30 | 28499.75 | 28508.00 | 28499.75 | 28504.50 | 12 | 28525.30 | 28528.02 | 28529.50 | 28507.99 | 8.25 | 8.248 | 11.806 | 0.699 | -1 -1 +1 +1 -1 +1 -1 -1
2547554 | 2026-11-12 21:49:00 | 28503.50 | 28508.25 | 28503.00 | 28507.00 | 2 | 28525.29 | 28527.60 | 28529.28 | 28507.99 | 5.25 | 8.034 | 11.797 | 0.681 | -1 -1 +1 +1 -1 +1 -1 -1
2547555 | 2026-11-12 21:49:36 | 28507.25 | 28507.75 | 28501.25 | 28503.00 | -7 | 28525.28 | 28527.11 | 28529.02 | 28507.97 | 6.50 | 7.924 | 11.791 | 0.672 | -1 -1 +1 +1 -1 +1 -1 -1
2547556 | 2026-11-12 21:50:00 | 28503.75 | 28505.25 | 28503.00 | 28503.25 | -7 | 28525.27 | 28526.64 | 28528.76 | 28507.95 | 2.25 | 7.519 | 11.779 | 0.638 | -1 -1 +1 +1 -1 +1 -1 -1
2547557 | 2026-11-12 21:50:33 | 28501.00 | 28504.25 | 28499.25 | 28503.75 | -6 | 28525.25 | 28526.19 | 28528.51 | 28507.93 | 5.00 | 7.339 | 11.770 | 0.624 | -1 -1 +1 +1 -1 +1 -1 -1
2547558 | 2026-11-12 21:51:00 | 28503.75 | 28505.00 | 28494.00 | 28496.00 | -12 | 28525.23 | 28525.59 | 28528.19 | 28507.88 | 11.00 | 7.601 | 11.769 | 0.646 | -1 -1 -1 +1 -1 -1 -1 -1
2547559 | 2026-11-12 21:51:30 | 28495.25 | 28495.50 | 28485.75 | 28487.75 | -59 | 28525.11 | 28524.84 | 28527.79 | 28507.80 | 10.25 | 7.790 | 11.767 | 0.662 | -1 -1 -1 +1 -1 -1 -1 -1
2547560 | 2026-11-12 21:52:00 | 28487.00 | 28487.00 | 28474.75 | 28476.00 | -41 | 28524.97 | 28523.87 | 28527.27 | 28507.68 | 13.00 | 8.162 | 11.769 | 0.694 | -1 -1 -1 +1 -1 -1 -1 -1
2547561 | 2026-11-12 21:52:30 | 28476.50 | 28486.50 | 28476.00 | 28478.00 | 13 | 28524.88 | 28522.96 | 28526.78 | 28507.56 | 10.50 | 8.329 | 11.767 | 0.708 | -1 -1 -1 +1 -1 -1 -1 -1
2547562 | 2026-11-12 21:53:00 | 28479.75 | 28480.25 | 28467.00 | 28467.00 | -55 | 28524.72 | 28521.86 | 28526.19 | 28507.40 | 13.25 | 8.680 | 11.769 | 0.738 | -1 -1 -1 +1 -1 -1 -1 -1
2547563 | 2026-11-12 21:53:30 | 28466.00 | 28467.75 | 28460.75 | 28466.75 | -29 | 28524.55 | 28520.76 | 28525.59 | 28507.23 | 7.00 | 8.560 | 11.763 | 0.728 | -1 -1 -1 +1 -1 -1 -1 -1
2547564 | 2026-11-12 21:54:00 | 28466.00 | 28472.50 | 28464.25 | 28468.00 | 13 | 28524.47 | 28519.72 | 28525.02 | 28507.08 | 8.25 | 8.538 | 11.759 | 0.726 | -1 -1 -1 +1 -1 -1 -1 -1
2547565 | 2026-11-12 21:54:30 | 28464.25 | 28479.75 | 28464.25 | 28477.25 | 41 | 28524.34 | 28518.88 | 28524.55 | 28506.96 | 15.50 | 9.036 | 11.764 | 0.768 | -1 -1 -1 +1 -1 -1 -1 -1
2547566 | 2026-11-12 21:55:00 | 28475.00 | 28481.50 | 28475.00 | 28477.50 | 9 | 28524.28 | 28518.06 | 28524.08 | 28506.84 | 6.50 | 8.854 | 11.757 | 0.753 | -1 -1 -1 +1 -1 -1 -1 -1
2547567 | 2026-11-12 21:55:30 | 28476.00 | 28483.75 | 28474.00 | 28483.25 | 3 | 28524.24 | 28517.37 | 28523.67 | 28506.75 | 9.75 | 8.918 | 11.754 | 0.759 | -1 -1 -1 +1 +1 +1 -1 -1
2547568 | 2026-11-12 21:56:00 | 28483.00 | 28489.50 | 28481.00 | 28484.50 | 36 | 28524.17 | 28516.72 | 28523.28 | 28506.66 | 8.50 | 8.889 | 11.750 | 0.756 | -1 +1 +1 +1 +1 +1 -1 -1
2547569 | 2026-11-12 21:56:30 | 28487.50 | 28491.25 | 28484.25 | 28488.50 | 9 | 28524.12 | 28516.16 | 28522.94 | 28506.58 | 7.00 | 8.754 | 11.744 | 0.745 | -1 +1 +1 +1 +1 +1 +1 -1
2547570 | 2026-11-12 21:57:00 | 28488.50 | 28489.25 | 28482.00 | 28482.25 | -19 | 28524.09 | 28515.49 | 28522.53 | 28506.49 | 7.25 | 8.646 | 11.739 | 0.737 | -1 +1 +1 +1 +1 +1 -1 -1
2547571 | 2026-11-12 21:57:30 | 28482.25 | 28486.75 | 28480.75 | 28482.75 | -2 | 28524.06 | 28514.84 | 28522.13 | 28506.39 | 6.00 | 8.457 | 11.732 | 0.721 | -1 +1 +1 +1 +1 +1 -1 -1
2547572 | 2026-11-12 21:58:00 | 28484.00 | 28485.75 | 28482.50 | 28482.50 | 9 | 28524.05 | 28514.20 | 28521.74 | 28506.30 | 3.25 | 8.085 | 11.721 | 0.690 | -1 +1 +1 +1 +1 +1 -1 -1
2547573 | 2026-11-12 21:58:31 | 28482.25 | 28488.75 | 28482.25 | 28485.75 | -2 | 28524.02 | 28513.64 | 28521.38 | 28506.22 | 6.50 | 7.972 | 11.715 | 0.681 | -1 +1 +1 +1 +1 +1 -1 -1
2547574 | 2026-11-12 21:59:00 | 28485.75 | 28494.25 | 28485.25 | 28489.75 | 1 | 28523.98 | 28513.16 | 28521.07 | 28506.15 | 9.00 | 8.045 | 11.711 | 0.687 | -1 +1 +1 +1 +1 +1 +1 +1
2547575 | 2026-11-12 21:59:30 | 28491.50 | 28498.25 | 28490.50 | 28491.25 | 13 | 28523.93 | 28512.73 | 28520.77 | 28506.09 | 8.50 | 8.078 | 11.707 | 0.690 | +1 +1 +1 +1 +1 +1 +1 +1
2547576 | 2026-11-12 22:00:00 | 28492.75 | 28492.75 | 28482.50 | 28483.75 | -9 | 28523.89 | 28512.16 | 28520.40 | 28506.00 | 10.25 | 8.233 | 11.705 | 0.703 | +1 +1 +1 -1 +1 +1 -1 -1
2547577 | 2026-11-12 22:00:30 | 28485.25 | 28499.75 | 28484.75 | 28498.25 | 16 | 28523.82 | 28511.88 | 28520.18 | 28505.97 | 16.00 | 8.788 | 11.711 | 0.750 | +1 +1 +1 +1 +1 +1 +1 +1
2547578 | 2026-11-12 22:01:00 | 28497.00 | 28507.75 | 28497.00 | 28500.00 | 28 | 28523.78 | 28511.65 | 28519.98 | 28505.95 | 10.75 | 8.928 | 11.709 | 0.762 | +1 +1 +1 +1 +1 +1 +1 +1
2547579 | 2026-11-12 22:01:30 | 28498.25 | 28505.00 | 28496.75 | 28504.50 | -5 | 28523.74 | 28511.50 | 28519.83 | 28505.94 | 8.25 | 8.880 | 11.705 | 0.759 | +1 +1 +1 +1 +1 +1 +1 +1
2547580 | 2026-11-12 22:02:00 | 28506.75 | 28510.75 | 28497.00 | 28499.25 | 11 | 28523.71 | 28511.26 | 28519.62 | 28505.91 | 13.75 | 9.227 | 11.708 | 0.788 | +1 +1 +1 +1 +1 +1 +1 +1
2547581 | 2026-11-12 22:02:31 | 28501.25 | 28506.75 | 28501.25 | 28503.25 | 3 | 28523.70 | 28511.10 | 28519.46 | 28505.90 | 7.50 | 9.104 | 11.702 | 0.778 | +1 +1 +1 +1 +1 +1 +1 +1
2547582 | 2026-11-12 22:03:00 | 28504.00 | 28506.50 | 28501.75 | 28502.25 | -14 | 28523.68 | 28510.93 | 28519.29 | 28505.89 | 4.75 | 8.793 | 11.694 | 0.752 | +1 +1 +1 +1 +1 +1 +1 +1
2547583 | 2026-11-12 22:03:31 | 28501.50 | 28505.25 | 28499.50 | 28503.75 | -4 | 28523.67 | 28510.79 | 28519.13 | 28505.88 | 5.75 | 8.576 | 11.686 | 0.734 | +1 +1 +1 +1 +1 +1 +1 +1
2547584 | 2026-11-12 22:04:00 | 28504.25 | 28505.00 | 28495.50 | 28495.50 | -7 | 28523.65 | 28510.48 | 28518.90 | 28505.84 | 9.50 | 8.642 | 11.684 | 0.740 | +1 +1 -1 +1 +1 +1 +1 +1
2547585 | 2026-11-12 22:04:32 | 28498.00 | 28502.25 | 28495.50 | 28500.75 | -1 | 28523.64 | 28510.29 | 28518.72 | 28505.82 | 6.75 | 8.507 | 11.677 | 0.728 | +1 +1 -1 +1 -1 -1 +1 +1
2547586 | 2026-11-12 22:05:00 | 28498.75 | 28503.25 | 28493.25 | 28501.25 | -26 | 28523.61 | 28510.11 | 28518.54 | 28505.80 | 10.00 | 8.613 | 11.675 | 0.738 | +1 +1 -1 +1 -1 -1 +1 +1
2547587 | 2026-11-12 22:05:30 | 28500.25 | 28503.25 | 28496.75 | 28499.00 | 12 | 28523.57 | 28509.89 | 28518.35 | 28505.77 | 6.50 | 8.462 | 11.669 | 0.725 | +1 +1 -1 +1 -1 -1 +1 +1
2547588 | 2026-11-12 22:06:22 | 28500.00 | 28503.50 | 28498.00 | 28500.50 | 17 | 28523.55 | 28509.70 | 28518.17 | 28505.75 | 5.50 | 8.251 | 11.661 | 0.708 | +1 +1 -1 +1 -1 -1 +1 +1
2547589 | 2026-11-12 22:06:33 | 28498.25 | 28501.00 | 28498.25 | 28501.00 | -1 | 28523.55 | 28509.53 | 28518.00 | 28505.73 | 2.75 | 7.858 | 11.650 | 0.674 | +1 +1 -1 +1 -1 -1 +1 +1
2547590 | 2026-11-12 22:07:01 | 28501.75 | 28502.00 | 28495.75 | 28500.25 | 24 | 28523.53 | 28509.35 | 28517.82 | 28505.71 | 6.25 | 7.743 | 11.643 | 0.665 | +1 +1 -1 +1 -1 -1 +1 +1
2547591 | 2026-11-12 22:07:30 | 28498.25 | 28500.75 | 28492.00 | 28492.50 | -3 | 28523.51 | 28509.01 | 28517.57 | 28505.66 | 8.75 | 7.815 | 11.640 | 0.671 | +1 -1 -1 +1 -1 -1 -1 -1
2547592 | 2026-11-12 22:08:00 | 28492.50 | 28492.75 | 28487.00 | 28489.00 | -24 | 28523.46 | 28508.62 | 28517.29 | 28505.59 | 5.75 | 7.667 | 11.632 | 0.659 | +1 -1 -1 +1 -1 -1 -1 -1
2547593 | 2026-11-12 22:08:30 | 28490.25 | 28490.50 | 28470.50 | 28470.50 | -96 | 28523.28 | 28507.86 | 28516.82 | 28505.45 | 20.00 | 8.548 | 11.643 | 0.734 | -1 -1 -1 +1 -1 -1 -1 -1
```


## EX-PACKS CODE-LEVEL DEFINITIONS (directive autopilot/DIRECTIVE_20261201_0318Z.md format; code/hf/ko_pack2.py regenerates the appendix)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 8, row tm30, 2549857 bars, row first bar 2023-04-02 18:00:30 ET, last bar 2026-11-13 17:00:00 ET; base LAD_bands_vwap_break_55586_both_WITH; filter set ema100+vr800_1+B_macd; mask 16642)
- last PASS signal bar of this run = 2547593 (2026-11-12 22:08:30 ET); base signals in eligible Asia bars 24263, pass 12084 (same counts as the pack above if equal to the Counts line)
#### Item A: trig_bands_vwap, variant break (plain), {minbars 30, k 1.0} as coded
- Same module as KO_PACK_2 but the PLAIN variant: the module has no docstring (two `#` comment lines only). Code (verbatim):
```
# th_grid/trig_bands_vwap.py (verbatim, complete file)
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import numpy as np
import ind, bandlib_wgrida as B
FAMILY = 'bands'; NAME = 'vwap'; DATA_NEED = 'none'; OWNER = 'W-GRIDA'
DEFAULTS = dict(variant='break', minbars=10, k=2.0)
# session VWAP (reset at every sess_id change, ind.vwap_sess) +/- k * volume-weighted sd. minbars = bars since session start before signals are allowed (sigma warm-up).
# Native: warm-up in clock minutes (via median spb of first 2000 bars); on price-built bars sd floored at 1 brick.
_pl = [dict(minbars=m, k=k) for m in (5, 10, 20, 30) for k in (1.0, 1.5, 2.0)]
_wk = [dict(minbars=m, k=k, N=n) for m in (10, 20, 30) for k in (1.0, 1.5) for n in (2, 3)]
_nt = [dict(clk=c, k=k) for c in (3, 6, 12, 25) for k in (1.0, 1.5, 2.0)]
_nw = [dict(clk=c, k=k, N=n) for c in (6, 12, 25) for k in (1.0, 1.5) for n in (2, 3)]
GRID = {'break': _pl, 'fade': _pl, 'walk': _wk, 'break_native': _nt, 'fade_native': _nt, 'walk_native': _nw}
GRID_AXES = ('minbars|clk', 'k')
def _bands(b, bars, p, kind, sub, native):
    w, sd = ind.vwap_sess(b['h'], b['l'], b['c'], np.asarray(b['v'], float), b['sess_id'])
    sid = b['sess_id']; start = np.r_[True, sid[1:] != sid[:-1]]; g = np.cumsum(start); cnt = np.arange(len(sid)) - np.flatnonzero(start)[g - 1]
    if native:
        mb = max(B.clk_to_len(p['clk'], B.spb_ref(b, bars)) // 2, 3)
        if B.fam(bars) == 'price': sd = np.maximum(sd, float(bars.attrs.get('size', 1.0) or 1.0))
    else: mb = p['minbars']
    ok = cnt >= mb; return np.where(ok, w + p['k'] * sd, np.nan), np.where(ok, w - p['k'] * sd, np.nan)
signal_fn, state_fn = B.make(_bands)
```
```
# th_grid/bandlib_wgrida.py helpers used (verbatim)
def parse(variant):
    p = variant.split('_'); native = p[-1] == 'native'
    if native: p = p[:-1]
    return p[0], (p[1] if len(p) > 1 else ''), native
def fam(bars): return bars.attrs.get('family', 'time') if hasattr(bars, 'attrs') else 'time'
def warm(b, native):
    m = np.ones(len(b['c']), bool)
    if native: m[:W_REF] = False
    return m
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
# th_grid/ind.py vwap_sess, edge, to_frame (verbatim)
def vwap_sess(h, l, c, v, sess_id):
    """cumulative VWAP reset at every sess_id change (typical price); returns vwap and cumulative-volume-weighted std."""
    tp = (h + l + c) / 3.0; chg = np.r_[True, sess_id[1:] != sess_id[:-1]]; g = np.cumsum(chg)
    pv = tp * v; import pandas as pd
    s = pd.Series(pv).groupby(g).cumsum().to_numpy(); sv = pd.Series(v).groupby(g).cumsum().to_numpy(); s2 = pd.Series(tp * tp * v).groupby(g).cumsum().to_numpy()
    w = s / np.where(sv > 0, sv, np.nan); var = np.maximum(s2 / np.where(sv > 0, sv, np.nan) - w * w, 0); return w, np.sqrt(var)
def edge(cond):
    cond = np.asarray(cond, bool); return cond & ~np.r_[False, cond[:-1]]
def to_frame(long_ev, short_ev, t_close):
    """build iface frame from two boolean event arrays"""
    il = np.flatnonzero(long_ev); is_ = np.flatnonzero(short_ev)
    idx = np.r_[il, is_]; side = np.r_[np.ones(len(il), np.int8), -np.ones(len(is_), np.int8)]
    o = np.argsort(idx, kind='stable'); import pandas as pd
    idx = idx[o]; return pd.DataFrame({'side': side[o], 'bar_idx': idx.astype(np.int64), 'sig_ts_ns': np.asarray(t_close, np.int64)[idx]})
```
- Parameters for this row: variant 'break' -> mb = minbars = 30 BARS (30-second bars: 15 minutes) since the first bar of the session; no clock conversion, no first-2000-bar blackout (warm() is all True when not native), no price-family sd floor. k = 1.0.
- VWAP / sd (ind.vwap_sess): per BAR typical price tp = (h+l+c)/3, weight = bar volume `v` (contracts) of the 30-second time bar; cumulative from the first bar of each `sess_id` (RESET at every sess_id change; the session id of a time bar is the session of its NOMINAL END instant (b+1)*30 s, so the bar that ends exactly at 02:00:00 ET is a London bar and the first Asia bar is the one ending 18:00:30 ET); bar i included. vwap = sum(tp*v)/sum(v); sd = sqrt(max(sum(tp^2*v)/sum(v) - vwap^2, 0)) (population, volume-weighted, bar-level). NaN if cumulative v == 0.
- Bands: ok_i = (cnt_i >= 30) (first bar of the session has cnt 0, so the first allowed bar is the 31st); up = vwap + 1.0*sd, lo = vwap - 1.0*sd. Edge ('break'): ou_i = ok & (c_i > up_i), ol_i = ok & (c_i < lo_i) (strict, close based); LONG on bar i when ou_i and not ou_(i-1), SHORT when ol_i and not ol_(i-1) (edge over the continuous row; the long and short trackers are independent; re-arm = any bar with close <= up (long) / >= lo (short) or not ok). Side as emitted: above the upper band = +1 (a WITH-the-move breakout), cell is `_WITH`.
#### Item B: trig_trend_macd.state_fn, DEFAULTS {variant signal, len 12, width 0.0} as coded (B_macd filter)
```
# th_grid/trig_trend_macd.py state_fn + ind.macd + ind.ema + trend_common.hold/leff (verbatim)
        "signal": [dict(len=n, width=w) for n in _L for w in (0.0, 0.05, 0.15)],
        "hist_turn": [dict(len=n, width=w) for n in _L for w in (0.0, 0.01, 0.03)]}
def state_fn(bars, params):
    b = iface.as_arrays(bars); v = params["variant"]; base = v.replace("_native", ""); f = tc.leff(bars, b, params["len"], v)
    sl = max(int(round(f * 26 / 12)), f + 1); sg = max(int(round(f * 9 / 12)), 2); m, s, hh = ind.macd(b["c"], f, sl, sg); w = float(params["width"])
    a = w * tc.vol(bars, b, v, 14) if w > 0 else 0.0
    if base == "zero": return tc.hold(m > a, m < -a)
    if base == "signal": return tc.hold(hh > a, hh < -a)
    d = np.diff(hh, prepend=np.nan); return tc.hold(d > a, d < -a)
@nb.njit(cache=True)
def ema(x, n):
    a = 2.0 / (n + 1.0); o = np.empty(len(x)); o[:] = np.nan; s = np.nan
    for i in range(len(x)):
        if np.isnan(x[i]): continue
        s = x[i] if np.isnan(s) else a * x[i] + (1 - a) * s
        o[i] = s
    return o
def macd(c, fast=12, slow=26, sig=9):
    m = ema(c, fast) - ema(c, slow); s = ema(m, sig); return m, s, m - s
@nb.njit(cache=True)
def hold(up, dn):
    o = np.zeros(len(up), np.int8); s = 0
    for i in range(len(up)):
        if up[i]: s = 1
        elif dn[i]: s = -1
        o[i] = s
    return o
def leff(bars, b, n, variant):
    """effective lookback in bars"""
    n = float(n)
    if eff_native(bars, variant) and fam(bars) == 'activity': n = n * 60.0 / ref_spb(b)
    return int(min(max(round(n), 2), 300))
```
- Code answer: variant 'signal' (histogram sign), len 12 -> fast 12, slow max(round(12*26/12), 13) = 26, signal max(round(12*9/12), 2) = 9; time rows are not 'activity', so leff = 12 as is (no clock conversion). MACD line m = EMA12(c) - EMA26(c) (ind.ema: alpha = 2/(n+1), seeded with the first close of the row, no NaN warm-up, continuous over the whole row); signal s = EMA9(m) (seeded with the first m); histogram h = m - s. State = hold(h > 0, h < -0): +1 when h > 0, -1 when h < 0, the previous state is kept when h == 0 exactly, 0 until the first non-zero h. width 0.0 -> no hysteresis. B_macd bit: state_i == +1 long / -1 short, read at the signal bar i, the state of bar i already includes bar i's close.
#### Item C: tm30 time-bar builder as coded
```
# th_swap/tbars.py time_bars + sess_of, th_swap/mk_tbars.py build (verbatim)
def sess_of(t_ns):
    """vectorised session id of instants (ns UTC): trading_date(ET+6h)*10 + code. 0 Asia 18-02, 1 London 02-08:30, 2 pre 08:30-09:30, 3 NY AM 09:30-12, 4 NY PM 12-16, 5 close 16-17 (17-18 ET = break -> code 5)."""
    t = pd.to_datetime(np.asarray(t_ns, dtype=np.int64), unit='ns', utc=True).tz_convert('America/New_York')
    mod = (t.hour * 60 + t.minute).to_numpy()
    sh = t + pd.Timedelta(hours=6)
    td = (sh.year * 10000 + sh.month * 100 + sh.day).to_numpy().astype(np.int64)
    code = np.where(mod >= 17 * 60, np.where(mod >= 18 * 60, 0, 5), np.where(mod < 2 * 60, 0, np.where(mod < 8 * 60 + 30, 1, np.where(mod < 9 * 60 + 30, 2, np.where(mod < 12 * 60, 3, np.where(mod < 16 * 60, 4, 5))))))
    return td * 10 + code
def time_bars(ts, px, sz, side, period_s, close_on='next_print'):
    P = int(period_s * NS)
    b = ts // P
    # break on contract roll is ignored for time bars (roll prints share the epoch bucket); engine does the same
    first = np.r_[True, b[1:] != b[:-1]]; idx = np.flatnonzero(first); end = np.r_[idx[1:], len(ts)]
    pxf = px.astype(np.float64) * 0.25
    o = pxf[idx]; c = pxf[end - 1]
    h = np.maximum.reduceat(pxf, idx); l = np.minimum.reduceat(pxf, idx)
    v = np.add.reduceat(sz.astype(np.float64), idx)
    dlt = np.add.reduceat((sz * side).astype(np.float64), idx)
    tc = (b[idx] + 1) * P
    if close_on == 'next_print':   # NT8 closes a bar on the first print of the NEXT bar (engine evidence: Asia sig_ts is 2-14 s after the boundary when prints are sparse)
        nxt = np.r_[ts[idx[1:]], tc[-1:]]
        tc = np.maximum(tc, nxt)
    return pd.DataFrame(dict(o=o, h=h, l=l, c=c, v=v, dlt=dlt, t_close=tc.astype(np.int64), n=(end - idx).astype(np.int64), sess_id=sess_of((b[idx] + 1) * P)))
def build(ym):
    if all(os.path.exists(C.TB + 'tm%d/' % P + ym + '.parquet') for P in PER): return
    a, b = C.month_range(ym, 1, 1); t = C.load_tape(a, b)
    if t is None: return
    lo = pd.Timestamp(ym + '01', tz='UTC').value; hi = (pd.Timestamp(ym + '01', tz='UTC') + pd.offsets.MonthBegin(1)).value
    for P in PER:
        d = C.TB + 'tm%d/' % P; os.makedirs(d, exist_ok=True)
        if os.path.exists(d + ym + '.parquet'): continue
        x = tbars.time_bars(t.ts.values, t.px.values, t.sz.values, t.side.values, P)
        x = x[(x.t_close > lo) & (x.t_close <= hi)].drop(columns=['n']).reset_index(drop=True)
        x.to_parquet(d + ym + '.parquet', compression='zstd')
    print(ym, 'tbars done', flush=True)
# th_swap/common.load_row for tm rows: part = 0 for every bar, columns o,h,l,c,v,dlt,t_close,sess_id
```
- tm30 = 30-SECOND epoch-aligned bars: bucket b = floor(ts_ns / 30e9) on the UTC epoch (boundaries at :00 and :30 of every minute); a bar exists only if it has >= 1 print (empty buckets give no bar, so a quiet stretch has fewer bars and the bar series is NOT gap-filled); o = first print, c = last print, h/l = extreme prints, v = summed size, dlt = sum(size*side); contract rolls are ignored. `t_close` (the known time) = the nominal end (b+1)*30 s, but if the next bar's FIRST print comes later, t_close = that first print's timestamp (the bar closes on the first print of the next bucket; the NT8 convention validated by fidelity). sess_id = trading date (ET + 6 h) x 10 + code of the session containing the NOMINAL END instant. All bars of the series are complete (part = 0); the series is continuous across sessions and days for EMA/MACD/ATR.
- Stored rows: /mnt/l2/l2vast/_major_sw/tbars/tm30/<YYYYMM>.parquet, each month keeps the bars with t_close in (month start, next month start]. Row has no `n` and no `spb` column. Tape fill for a signal on bar i = first print >= t_close_i + 1 s (+ measured slip, session x 'time_m' family).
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:00:30 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
bar | close ts ET | sess_id | cnt | mb | tp=(h+l+c)/3 | v(bar) | vwap_sess | sd | up=vwap+1.0sd | lo=vwap-1.0sd | c>up | c<lo | LONG_edge | SHORT_edge | base_signal | ema100 | ema12 | ema26 | macd | macd_sig | macd_hist | macd_state | atr14 | atr800 | vr800 | b1 ema100(L,S) | b8 vr<=1.0 (L,S) | b14 macd(L,S)
2547534 | 2026-11-12 21:39:00 | 202611130 | 437 | 30 | 28534.83 | 29 | 28525.61 | 39.147 | 28564.76 | 28486.47 | 0 | 0 | 0 | 0 | 0 | 28534.59 | 28532.56 | 28529.66 | 2.901 | 3.184 | -0.282 | -1 | 8.704 | 11.899 | 0.732 | L0S1 | L1S1 | L0S1
2547535 | 2026-11-12 21:39:32 | 202611130 | 438 | 30 | 28533.33 | 35 | 28525.62 | 39.131 | 28564.75 | 28486.49 | 0 | 0 | 0 | 0 | 0 | 28534.57 | 28532.78 | 28529.98 | 2.801 | 3.107 | -0.306 | -1 | 8.368 | 11.889 | 0.704 | L0S1 | L1S1 | L0S1
2547536 | 2026-11-12 21:40:01 | 202611130 | 439 | 30 | 28536.42 | 17 | 28525.62 | 39.123 | 28564.75 | 28486.50 | 0 | 0 | 0 | 0 | 0 | 28534.63 | 28533.51 | 28530.54 | 2.970 | 3.080 | -0.109 | -1 | 8.020 | 11.878 | 0.675 | L1S0 | L1S1 | L0S1
2547537 | 2026-11-12 21:40:30 | 202611130 | 440 | 30 | 28534.75 | 36 | 28525.63 | 39.106 | 28564.74 | 28486.53 | 0 | 0 | 0 | 0 | 0 | 28534.60 | 28533.43 | 28530.72 | 2.710 | 3.006 | -0.296 | -1 | 7.823 | 11.870 | 0.659 | L0S1 | L1S1 | L0S1
2547538 | 2026-11-12 21:41:04 | 202611130 | 441 | 30 | 28532.08 | 42 | 28525.64 | 39.087 | 28564.72 | 28486.55 | 0 | 0 | 0 | 0 | 0 | 28534.52 | 28533.02 | 28530.72 | 2.295 | 2.864 | -0.568 | -1 | 7.657 | 11.862 | 0.645 | L0S1 | L1S1 | L0S1
2547539 | 2026-11-12 21:41:31 | 202611130 | 442 | 30 | 28524.58 | 95 | 28525.64 | 39.041 | 28564.68 | 28486.60 | 0 | 0 | 0 | 0 | 0 | 28534.33 | 28531.71 | 28530.26 | 1.446 | 2.580 | -1.134 | -1 | 7.878 | 11.861 | 0.664 | L0S1 | L1S1 | L0S1
2547540 | 2026-11-12 21:42:00 | 202611130 | 443 | 30 | 28520.17 | 69 | 28525.63 | 39.008 | 28564.63 | 28486.62 | 0 | 0 | 0 | 0 | 0 | 28534.02 | 28529.75 | 28529.43 | 0.325 | 2.129 | -1.804 | -1 | 7.922 | 11.857 | 0.668 | L0S1 | L1S1 | L0S1
2547541 | 2026-11-12 21:42:30 | 202611130 | 444 | 30 | 28522.08 | 76 | 28525.62 | 38.972 | 28564.59 | 28486.65 | 0 | 0 | 0 | 0 | 0 | 28533.83 | 28528.94 | 28529.06 | -0.118 | 1.680 | -1.797 | -1 | 7.874 | 11.851 | 0.664 | L0S1 | L1S1 | L0S1
2547542 | 2026-11-12 21:43:00 | 202611130 | 445 | 30 | 28524.33 | 47 | 28525.62 | 38.949 | 28564.57 | 28486.67 | 0 | 0 | 0 | 0 | 0 | 28533.60 | 28527.91 | 28528.56 | -0.643 | 1.215 | -1.858 | -1 | 7.901 | 11.846 | 0.667 | L0S1 | L1S1 | L0S1
2547543 | 2026-11-12 21:43:30 | 202611130 | 446 | 30 | 28518.25 | 67 | 28525.61 | 38.919 | 28564.52 | 28486.69 | 0 | 0 | 0 | 0 | 0 | 28533.27 | 28526.20 | 28527.68 | -1.486 | 0.675 | -2.161 | -1 | 7.979 | 11.843 | 0.674 | L0S1 | L1S1 | L0S1
2547544 | 2026-11-12 21:44:00 | 202611130 | 447 | 30 | 28508.92 | 91 | 28525.57 | 38.883 | 28564.45 | 28486.69 | 0 | 0 | 0 | 0 | 0 | 28532.75 | 28523.24 | 28526.15 | -2.907 | -0.041 | -2.866 | -1 | 8.213 | 11.842 | 0.694 | L0S1 | L1S1 | L0S1
2547545 | 2026-11-12 21:44:30 | 202611130 | 448 | 30 | 28503.33 | 83 | 28525.52 | 38.857 | 28564.38 | 28486.67 | 0 | 0 | 0 | 0 | 0 | 28532.18 | 28520.24 | 28524.49 | -4.247 | -0.882 | -3.364 | -1 | 8.162 | 11.837 | 0.690 | L0S1 | L1S1 | L0S1
2547546 | 2026-11-12 21:45:00 | 202611130 | 449 | 30 | 28495.33 | 70 | 28525.47 | 38.843 | 28564.32 | 28486.63 | 0 | 0 | 0 | 0 | 0 | 28531.40 | 28516.05 | 28522.16 | -6.105 | -1.927 | -4.178 | -1 | 8.401 | 11.836 | 0.710 | L0S1 | L1S1 | L0S1
2547547 | 2026-11-12 21:45:30 | 202611130 | 450 | 30 | 28501.83 | 85 | 28525.42 | 38.818 | 28564.24 | 28486.61 | 0 | 0 | 0 | 0 | 0 | 28530.93 | 28514.74 | 28521.07 | -6.335 | -2.809 | -3.527 | -1 | 9.015 | 11.843 | 0.761 | L0S1 | L1S1 | L0S1
2547548 | 2026-11-12 21:46:00 | 202611130 | 451 | 30 | 28508.33 | 69 | 28525.39 | 38.792 | 28564.19 | 28486.60 | 0 | 0 | 0 | 0 | 0 | 28530.47 | 28513.66 | 28520.09 | -6.423 | -3.532 | -2.892 | -1 | 8.782 | 11.835 | 0.742 | L0S1 | L1S1 | L0S1
2547549 | 2026-11-12 21:46:30 | 202611130 | 452 | 30 | 28506.75 | 45 | 28525.37 | 38.775 | 28564.15 | 28486.60 | 0 | 0 | 0 | 0 | 0 | 28530.05 | 28512.98 | 28519.28 | -6.300 | -4.085 | -2.214 | -1 | 8.797 | 11.831 | 0.744 | L0S1 | L1S1 | L0S1
2547550 | 2026-11-12 21:47:01 | 202611130 | 453 | 30 | 28506.92 | 36 | 28525.36 | 38.762 | 28564.12 | 28486.60 | 0 | 0 | 0 | 0 | 0 | 28529.55 | 28511.75 | 28518.22 | -6.470 | -4.562 | -1.908 | -1 | 8.722 | 11.826 | 0.738 | L0S1 | L1S1 | L0S1
2547551 | 2026-11-12 21:47:30 | 202611130 | 454 | 30 | 28505.25 | 23 | 28525.35 | 38.754 | 28564.10 | 28486.59 | 0 | 0 | 0 | 0 | 0 | 28529.04 | 28510.52 | 28517.15 | -6.629 | -4.976 | -1.654 | -1 | 8.421 | 11.817 | 0.713 | L0S1 | L1S1 | L0S1
2547552 | 2026-11-12 21:48:01 | 202611130 | 455 | 30 | 28502.25 | 46 | 28525.32 | 38.740 | 28564.06 | 28486.58 | 0 | 0 | 0 | 0 | 0 | 28528.49 | 28509.10 | 28515.97 | -6.878 | -5.356 | -1.522 | -1 | 8.248 | 11.810 | 0.698 | L0S1 | L1S1 | L0S1
2547553 | 2026-11-12 21:48:30 | 202611130 | 456 | 30 | 28504.08 | 36 | 28525.30 | 38.729 | 28564.03 | 28486.57 | 0 | 0 | 0 | 0 | 0 | 28528.02 | 28508.39 | 28515.12 | -6.735 | -5.632 | -1.103 | -1 | 8.248 | 11.806 | 0.699 | L0S1 | L1S1 | L0S1
2547554 | 2026-11-12 21:49:00 | 202611130 | 457 | 30 | 28506.08 | 18 | 28525.29 | 38.722 | 28564.02 | 28486.57 | 0 | 0 | 0 | 0 | 0 | 28527.60 | 28508.18 | 28514.52 | -6.347 | -5.775 | -0.572 | -1 | 8.034 | 11.797 | 0.681 | L0S1 | L1S1 | L0S1
2547555 | 2026-11-12 21:49:36 | 202611130 | 458 | 30 | 28504.00 | 35 | 28525.28 | 38.711 | 28563.99 | 28486.57 | 0 | 0 | 0 | 0 | 0 | 28527.11 | 28507.38 | 28513.67 | -6.290 | -5.878 | -0.412 | -1 | 7.924 | 11.791 | 0.672 | L0S1 | L1S1 | L0S1
2547556 | 2026-11-12 21:50:00 | 202611130 | 459 | 30 | 28503.83 | 7 | 28525.27 | 38.709 | 28563.98 | 28486.56 | 0 | 0 | 0 | 0 | 0 | 28526.64 | 28506.74 | 28512.90 | -6.153 | -5.933 | -0.220 | -1 | 7.519 | 11.779 | 0.638 | L0S1 | L1S1 | L0S1
2547557 | 2026-11-12 21:50:33 | 202611130 | 460 | 30 | 28502.42 | 36 | 28525.25 | 38.698 | 28563.95 | 28486.56 | 0 | 0 | 0 | 0 | 0 | 28526.19 | 28506.28 | 28512.22 | -5.936 | -5.934 | -0.003 | -1 | 7.339 | 11.770 | 0.624 | L0S1 | L1S1 | L0S1
2547558 | 2026-11-12 21:51:00 | 202611130 | 461 | 30 | 28498.33 | 36 | 28525.23 | 38.689 | 28563.92 | 28486.54 | 0 | 0 | 0 | 0 | 0 | 28525.59 | 28504.70 | 28511.02 | -6.317 | -6.010 | -0.307 | -1 | 7.601 | 11.769 | 0.646 | L0S1 | L1S1 | L0S1
2547559 | 2026-11-12 21:51:30 | 202611130 | 462 | 30 | 28489.67 | 143 | 28525.11 | 38.678 | 28563.79 | 28486.43 | 0 | 0 | 0 | 0 | 0 | 28524.84 | 28502.09 | 28509.29 | -7.201 | -6.248 | -0.953 | -1 | 7.790 | 11.767 | 0.662 | L0S1 | L1S1 | L0S1
2547560 | 2026-11-12 21:52:00 | 202611130 | 463 | 30 | 28479.25 | 125 | 28524.97 | 38.702 | 28563.67 | 28486.27 | 0 | 1 | 0 | 1 | -1 | 28523.87 | 28498.08 | 28506.83 | -8.749 | -6.749 | -2.001 | -1 | 8.162 | 11.769 | 0.694 | L0S1 | L1S1 | L0S1
2547561 | 2026-11-12 21:52:30 | 202611130 | 464 | 30 | 28480.17 | 83 | 28524.88 | 38.715 | 28563.60 | 28486.17 | 0 | 1 | 0 | 0 | 0 | 28522.96 | 28494.99 | 28504.69 | -9.703 | -7.340 | -2.364 | -1 | 8.329 | 11.767 | 0.708 | L0S1 | L1S1 | L0S1
2547562 | 2026-11-12 21:53:00 | 202611130 | 465 | 30 | 28471.42 | 129 | 28524.72 | 38.768 | 28563.48 | 28485.95 | 0 | 1 | 0 | 0 | 0 | 28521.86 | 28490.68 | 28501.90 | -11.217 | -8.115 | -3.102 | -1 | 8.680 | 11.769 | 0.738 | L0S1 | L1S1 | L0S1
2547563 | 2026-11-12 21:53:30 | 202611130 | 466 | 30 | 28465.08 | 117 | 28524.55 | 38.842 | 28563.39 | 28485.71 | 0 | 1 | 0 | 0 | 0 | 28520.76 | 28487.00 | 28499.30 | -12.295 | -8.951 | -3.344 | -1 | 8.560 | 11.763 | 0.728 | L0S1 | L1S1 | L0S1
2547564 | 2026-11-12 21:54:00 | 202611130 | 467 | 30 | 28468.25 | 61 | 28524.47 | 38.872 | 28563.34 | 28485.60 | 0 | 1 | 0 | 0 | 0 | 28519.72 | 28484.08 | 28496.98 | -12.901 | -9.741 | -3.160 | -1 | 8.538 | 11.759 | 0.726 | L0S1 | L1S1 | L0S1
2547565 | 2026-11-12 21:54:30 | 202611130 | 468 | 30 | 28473.75 | 109 | 28524.34 | 38.907 | 28563.25 | 28485.43 | 0 | 1 | 0 | 0 | 0 | 28518.88 | 28483.03 | 28495.52 | -12.490 | -10.291 | -2.199 | -1 | 9.036 | 11.764 | 0.768 | L0S1 | L1S1 | L0S1
2547566 | 2026-11-12 21:55:00 | 202611130 | 469 | 30 | 28478.00 | 49 | 28524.28 | 38.917 | 28563.20 | 28485.37 | 0 | 1 | 0 | 0 | 0 | 28518.06 | 28482.18 | 28494.18 | -12.005 | -10.634 | -1.372 | -1 | 8.854 | 11.757 | 0.753 | L0S1 | L1S1 | L0S1
2547567 | 2026-11-12 21:55:30 | 202611130 | 470 | 30 | 28480.33 | 45 | 28524.24 | 38.923 | 28563.16 | 28485.32 | 0 | 1 | 0 | 0 | 0 | 28517.37 | 28482.34 | 28493.37 | -11.031 | -10.713 | -0.318 | -1 | 8.918 | 11.754 | 0.759 | L0S1 | L1S1 | L0S1
2547568 | 2026-11-12 21:56:00 | 202611130 | 471 | 30 | 28485.00 | 78 | 28524.17 | 38.923 | 28563.09 | 28485.24 | 0 | 1 | 0 | 0 | 0 | 28516.72 | 28482.67 | 28492.72 | -10.041 | -10.579 | 0.537 | 1 | 8.889 | 11.750 | 0.756 | L0S1 | L1S1 | L1S0
2547569 | 2026-11-12 21:56:30 | 202611130 | 472 | 30 | 28488.00 | 53 | 28524.12 | 38.920 | 28563.04 | 28485.20 | 0 | 0 | 0 | 0 | 0 | 28516.16 | 28483.57 | 28492.40 | -8.833 | -10.230 | 1.397 | 1 | 8.754 | 11.744 | 0.745 | L0S1 | L1S1 | L1S0
2547570 | 2026-11-12 21:57:00 | 202611130 | 473 | 30 | 28484.50 | 31 | 28524.09 | 38.920 | 28563.01 | 28485.17 | 0 | 1 | 0 | 1 | -1 | 28515.49 | 28483.37 | 28491.65 | -8.284 | -9.840 | 1.556 | 1 | 8.646 | 11.739 | 0.737 | L0S1 | L1S1 | L1S0
2547571 | 2026-11-12 21:57:30 | 202611130 | 474 | 30 | 28483.42 | 30 | 28524.06 | 38.921 | 28562.98 | 28485.14 | 0 | 1 | 0 | 0 | 0 | 28514.84 | 28483.27 | 28490.99 | -7.720 | -9.416 | 1.697 | 1 | 8.457 | 11.732 | 0.721 | L0S1 | L1S1 | L1S0
2547572 | 2026-11-12 21:58:00 | 202611130 | 475 | 30 | 28483.58 | 15 | 28524.05 | 38.922 | 28562.97 | 28485.13 | 0 | 1 | 0 | 0 | 0 | 28514.20 | 28483.15 | 28490.36 | -7.209 | -8.975 | 1.766 | 1 | 8.085 | 11.721 | 0.690 | L0S1 | L1S1 | L1S0
2547573 | 2026-11-12 21:58:31 | 202611130 | 476 | 30 | 28485.58 | 32 | 28524.02 | 38.922 | 28562.94 | 28485.10 | 0 | 0 | 0 | 0 | 0 | 28513.64 | 28483.55 | 28490.02 | -6.468 | -8.474 | 2.005 | 1 | 7.972 | 11.715 | 0.681 | L0S1 | L1S1 | L1S0
2547574 | 2026-11-12 21:59:00 | 202611130 | 477 | 30 | 28489.75 | 53 | 28523.98 | 38.916 | 28562.89 | 28485.06 | 0 | 0 | 0 | 0 | 0 | 28513.16 | 28484.51 | 28490.00 | -5.495 | -7.878 | 2.383 | 1 | 8.045 | 11.711 | 0.687 | L0S1 | L1S1 | L1S0
2547575 | 2026-11-12 21:59:30 | 202611130 | 478 | 30 | 28493.33 | 65 | 28523.93 | 38.905 | 28562.84 | 28485.03 | 0 | 0 | 0 | 0 | 0 | 28512.73 | 28485.54 | 28490.09 | -4.550 | -7.212 | 2.662 | 1 | 8.078 | 11.707 | 0.690 | L0S1 | L1S1 | L1S0
2547576 | 2026-11-12 22:00:00 | 202611130 | 479 | 30 | 28486.33 | 49 | 28523.89 | 38.903 | 28562.79 | 28484.98 | 0 | 1 | 0 | 1 | -1 | 28512.16 | 28485.27 | 28489.62 | -4.356 | -6.641 | 2.285 | 1 | 8.233 | 11.705 | 0.703 | L0S1 | L1S1 | L1S0
2547577 | 2026-11-12 22:00:30 | 202611130 | 480 | 30 | 28494.25 | 90 | 28523.82 | 38.886 | 28562.71 | 28484.94 | 0 | 0 | 0 | 0 | 0 | 28511.88 | 28487.27 | 28490.26 | -2.998 | -5.912 | 2.915 | 1 | 8.788 | 11.711 | 0.750 | L0S1 | L1S1 | L1S0
2547578 | 2026-11-12 22:01:00 | 202611130 | 481 | 30 | 28501.58 | 94 | 28523.78 | 38.857 | 28562.63 | 28484.92 | 0 | 0 | 0 | 0 | 0 | 28511.65 | 28489.22 | 28490.98 | -1.760 | -5.082 | 3.322 | 1 | 8.928 | 11.709 | 0.762 | L0S1 | L1S1 | L1S0
2547579 | 2026-11-12 22:01:30 | 202611130 | 482 | 30 | 28502.08 | 73 | 28523.74 | 38.835 | 28562.57 | 28484.90 | 0 | 0 | 0 | 0 | 0 | 28511.50 | 28491.57 | 28491.99 | -0.411 | -4.148 | 3.737 | 1 | 8.880 | 11.705 | 0.759 | L0S1 | L1S1 | L1S0
2547580 | 2026-11-12 22:02:00 | 202611130 | 483 | 30 | 28502.33 | 53 | 28523.71 | 38.818 | 28562.53 | 28484.89 | 0 | 0 | 0 | 0 | 0 | 28511.26 | 28492.76 | 28492.52 | 0.232 | -3.272 | 3.504 | 1 | 9.227 | 11.708 | 0.788 | L0S1 | L1S1 | L1S0
2547581 | 2026-11-12 22:02:31 | 202611130 | 484 | 30 | 28503.75 | 29 | 28523.70 | 38.808 | 28562.51 | 28484.89 | 0 | 0 | 0 | 0 | 0 | 28511.10 | 28494.37 | 28493.32 | 1.052 | -2.407 | 3.459 | 1 | 9.104 | 11.702 | 0.778 | L0S1 | L1S1 | L1S0
2547582 | 2026-11-12 22:03:00 | 202611130 | 485 | 30 | 28503.50 | 40 | 28523.68 | 38.795 | 28562.48 | 28484.89 | 0 | 0 | 0 | 0 | 0 | 28510.93 | 28495.58 | 28493.98 | 1.603 | -1.605 | 3.208 | 1 | 8.793 | 11.694 | 0.752 | L0S1 | L1S1 | L1S0
2547583 | 2026-11-12 22:03:31 | 202611130 | 486 | 30 | 28502.83 | 26 | 28523.67 | 38.787 | 28562.46 | 28484.88 | 0 | 0 | 0 | 0 | 0 | 28510.79 | 28496.84 | 28494.70 | 2.135 | -0.857 | 2.992 | 1 | 8.576 | 11.686 | 0.734 | L0S1 | L1S1 | L1S0
2547584 | 2026-11-12 22:04:00 | 202611130 | 487 | 30 | 28498.67 | 39 | 28523.65 | 38.777 | 28562.42 | 28484.87 | 0 | 0 | 0 | 0 | 0 | 28510.48 | 28496.63 | 28494.76 | 1.871 | -0.311 | 2.182 | 1 | 8.642 | 11.684 | 0.740 | L0S1 | L1S1 | L1S0
2547585 | 2026-11-12 22:04:32 | 202611130 | 488 | 30 | 28499.50 | 17 | 28523.64 | 38.772 | 28562.41 | 28484.86 | 0 | 0 | 0 | 0 | 0 | 28510.29 | 28497.27 | 28495.21 | 2.060 | 0.163 | 1.897 | 1 | 8.507 | 11.677 | 0.728 | L0S1 | L1S1 | L1S0
2547586 | 2026-11-12 22:05:00 | 202611130 | 489 | 30 | 28499.25 | 48 | 28523.61 | 38.759 | 28562.37 | 28484.85 | 0 | 0 | 0 | 0 | 0 | 28510.11 | 28497.88 | 28495.65 | 2.226 | 0.575 | 1.650 | 1 | 8.613 | 11.675 | 0.738 | L0S1 | L1S1 | L1S0
2547587 | 2026-11-12 22:05:30 | 202611130 | 490 | 30 | 28499.67 | 66 | 28523.57 | 38.741 | 28562.31 | 28484.83 | 0 | 0 | 0 | 0 | 0 | 28509.89 | 28498.05 | 28495.90 | 2.150 | 0.890 | 1.260 | 1 | 8.462 | 11.669 | 0.725 | L0S1 | L1S1 | L1S0
2547588 | 2026-11-12 22:06:22 | 202611130 | 491 | 30 | 28500.67 | 37 | 28523.55 | 38.730 | 28562.28 | 28484.82 | 0 | 0 | 0 | 0 | 0 | 28509.70 | 28498.43 | 28496.24 | 2.186 | 1.150 | 1.037 | 1 | 8.251 | 11.661 | 0.708 | L0S1 | L1S1 | L1S0
2547589 | 2026-11-12 22:06:33 | 202611130 | 492 | 30 | 28500.08 | 5 | 28523.55 | 38.729 | 28562.28 | 28484.82 | 0 | 0 | 0 | 0 | 0 | 28509.53 | 28498.82 | 28496.59 | 2.229 | 1.366 | 0.864 | 1 | 7.858 | 11.650 | 0.674 | L0S1 | L1S1 | L1S0
2547590 | 2026-11-12 22:07:01 | 202611130 | 493 | 30 | 28499.33 | 32 | 28523.53 | 38.720 | 28562.25 | 28484.81 | 0 | 0 | 0 | 0 | 0 | 28509.35 | 28499.04 | 28496.87 | 2.178 | 1.528 | 0.650 | 1 | 7.743 | 11.643 | 0.665 | L0S1 | L1S1 | L1S0
2547591 | 2026-11-12 22:07:30 | 202611130 | 494 | 30 | 28495.08 | 29 | 28523.51 | 38.714 | 28562.23 | 28484.80 | 0 | 0 | 0 | 0 | 0 | 28509.01 | 28498.04 | 28496.54 | 1.495 | 1.521 | -0.027 | -1 | 7.815 | 11.640 | 0.671 | L0S1 | L1S1 | L0S1
2547592 | 2026-11-12 22:08:00 | 202611130 | 495 | 30 | 28489.58 | 68 | 28523.46 | 38.707 | 28562.17 | 28484.75 | 0 | 0 | 0 | 0 | 0 | 28508.62 | 28496.65 | 28495.98 | 0.663 | 1.350 | -0.687 | -1 | 7.667 | 11.632 | 0.659 | L0S1 | L1S1 | L0S1
2547593 | 2026-11-12 22:08:30 | 202611130 | 496 | 30 | 28477.17 | 174 | 28523.28 | 38.740 | 28562.02 | 28484.54 | 0 | 1 | 0 | 1 | -1 | 28507.86 | 28492.62 | 28494.10 | -1.472 | 0.785 | -2.257 | -1 | 8.548 | 11.643 | 0.734 | L0S1 | L1S1 | L0S1
```
(b1/b8/b14 show the bit for the LONG word and the SHORT word at that bar; the signal side's letter counts; code bit numbers: EMA100 = 1, vr800_1.0 = 8, macd = 14.)



## SPEC 1732Z (RDO4; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Print rule: this row is a TIME bar row; time bars are built from every tick's own timestamp and are NOT changed by merging prints (D8_PRINT_RULE.md section 1 item 3), so no run-merge convention applies. Bar boundaries: 30 s on the UTC epoch grid (:00 and :30 of every minute), close = nominal end or the first print of the next bucket if later; times shown are ET (UTC-5 from 2026-11-01).

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261110, 20261113] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `tm30`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s60_T0_cd5`: target 120 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261110: 32 eligible Asia signals listed (the date has 99 base signals in all sessions; the other 67 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr800<=1 (value) | B_macd (value) | ALL | TAKEN
2026-11-09 18:15:30 | 2538847 | E | +1 | +1 | PASS c28066.25 ema100 28042.46 | PASS vr0.675 | BLOCK state-1 | BLOCK | -
2026-11-09 18:17:03 | 2538850 | E | +1 | +1 | PASS c28066.50 ema100 28043.74 | PASS vr0.643 | BLOCK state-1 | BLOCK | -
2026-11-09 18:18:30 | 2538853 | E | +1 | +1 | PASS c28066.75 ema100 28044.82 | PASS vr0.630 | BLOCK state-1 | BLOCK | -
2026-11-09 18:21:00 | 2538858 | E | +1 | +1 | PASS c28068.75 ema100 28046.86 | PASS vr0.642 | PASS state+1 | PASS | TAKEN
2026-11-09 18:22:30 | 2538861 | E | -1 | -1 | BLOCK c28051.00 ema100 28047.50 | PASS vr0.664 | PASS state-1 | BLOCK | -
2026-11-09 18:26:32 | 2538869 | E | -1 | -1 | BLOCK c28050.50 ema100 28048.24 | PASS vr0.545 | PASS state-1 | BLOCK | -
2026-11-09 18:27:31 | 2538871 | E | -1 | -1 | PASS c28048.25 ema100 28048.34 | PASS vr0.565 | PASS state-1 | PASS | -
2026-11-09 18:38:01 | 2538892 | E | -1 | -1 | PASS c28036.75 ema100 28046.38 | PASS vr0.782 | BLOCK state+1 | BLOCK | -
2026-11-09 18:45:30 | 2538907 | E | +1 | +1 | PASS c28065.25 ema100 28046.51 | PASS vr0.675 | PASS state+1 | PASS | -
2026-11-09 18:46:30 | 2538909 | E | +1 | +1 | PASS c28063.00 ema100 28047.12 | PASS vr0.661 | PASS state+1 | PASS | -
2026-11-09 18:49:00 | 2538914 | E | +1 | +1 | PASS c28063.00 ema100 28048.46 | PASS vr0.573 | PASS state+1 | PASS | -
2026-11-09 18:52:01 | 2538920 | E | +1 | +1 | PASS c28065.50 ema100 28049.85 | PASS vr0.593 | PASS state+1 | PASS | -
2026-11-09 18:54:32 | 2538925 | E | +1 | +1 | PASS c28065.50 ema100 28050.99 | PASS vr0.564 | BLOCK state-1 | BLOCK | -
2026-11-09 18:59:00 | 2538934 | E | +1 | +1 | PASS c28064.75 ema100 28052.16 | PASS vr0.511 | BLOCK state-1 | BLOCK | -
2026-11-09 19:08:00 | 2538952 | E | +1 | +1 | PASS c28080.25 ema100 28062.38 | PASS vr0.855 | BLOCK state-1 | BLOCK | -
2026-11-09 19:31:00 | 2538998 | E | -1 | -1 | PASS c28041.00 ema100 28063.17 | PASS vr0.711 | BLOCK state+1 | BLOCK | -
2026-11-09 20:06:00 | 2539068 | E | -1 | -1 | PASS c27999.75 ema100 28021.16 | BLOCK vr1.187 | BLOCK state+1 | BLOCK | -
2026-11-09 20:09:00 | 2539074 | E | -1 | -1 | PASS c28002.25 ema100 28017.91 | BLOCK vr1.235 | PASS state-1 | BLOCK | -
2026-11-09 20:21:30 | 2539099 | E | -1 | -1 | PASS c27986.25 ema100 28006.77 | BLOCK vr1.313 | BLOCK state+1 | BLOCK | -
2026-11-09 20:26:30 | 2539109 | E | -1 | -1 | PASS c27989.00 ema100 28004.76 | BLOCK vr1.141 | PASS state-1 | BLOCK | -
2026-11-09 20:30:31 | 2539117 | E | -1 | -1 | PASS c27987.75 ema100 28002.31 | PASS vr0.985 | PASS state-1 | PASS | TAKEN
2026-11-09 20:37:00 | 2539130 | E | -1 | -1 | PASS c27986.25 ema100 27999.81 | BLOCK vr1.005 | BLOCK state+1 | BLOCK | -
2026-11-09 20:47:30 | 2539151 | E | -1 | -1 | PASS c27986.50 ema100 28000.16 | PASS vr0.939 | PASS state-1 | PASS | -
2026-11-09 20:53:30 | 2539163 | E | -1 | -1 | PASS c27984.75 ema100 28000.14 | PASS vr0.836 | PASS state-1 | PASS | -
2026-11-09 21:02:00 | 2539180 | E | -1 | -1 | PASS c27985.75 ema100 28000.55 | PASS vr0.778 | PASS state-1 | PASS | -
2026-11-09 21:41:30 | 2539259 | E | -1 | -1 | PASS c27986.50 ema100 28012.16 | PASS vr0.640 | PASS state-1 | PASS | -
2026-11-09 21:56:31 | 2539289 | E | -1 | -1 | PASS c27986.00 ema100 28007.24 | PASS vr0.611 | PASS state-1 | PASS | -
2026-11-09 22:00:32 | 2539297 | E | -1 | -1 | PASS c27982.25 ema100 28003.78 | PASS vr0.567 | PASS state-1 | PASS | -
2026-11-09 22:18:01 | 2539332 | E | -1 | -1 | PASS c27978.50 ema100 27988.89 | PASS vr0.655 | BLOCK state+1 | BLOCK | -
2026-11-09 23:25:30 | 2539467 | E | -1 | -1 | BLOCK c27936.50 ema100 27918.30 | PASS vr0.820 | BLOCK state+1 | BLOCK | -
2026-11-09 23:46:31 | 2539509 | E | -1 | -1 | PASS c27935.25 ema100 27935.40 | PASS vr0.601 | PASS state-1 | PASS | -
2026-11-10 00:49:00 | 2539634 | E | +1 | +1 | PASS c28045.25 ema100 28001.66 | PASS vr0.792 | BLOCK state-1 | BLOCK | -
```
##### trading date 20261113: 24 eligible Asia signals listed (the date has 84 base signals in all sessions; the other 60 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr800<=1 (value) | B_macd (value) | ALL | TAKEN
2026-11-12 18:29:00 | 2547154 | E | +1 | +1 | PASS c28484.00 ema100 28449.23 | PASS vr0.559 | PASS state+1 | PASS | TAKEN
2026-11-12 18:30:00 | 2547156 | E | +1 | +1 | PASS c28493.75 ema100 28450.71 | PASS vr0.595 | PASS state+1 | PASS | -
2026-11-12 19:01:00 | 2547218 | E | +1 | +1 | PASS c28567.00 ema100 28513.13 | PASS vr0.780 | PASS state+1 | PASS | TAKEN
2026-11-12 19:09:30 | 2547235 | E | +1 | +1 | PASS c28572.75 ema100 28530.41 | PASS vr0.839 | BLOCK state-1 | BLOCK | -
2026-11-12 19:13:30 | 2547243 | E | +1 | +1 | PASS c28573.50 ema100 28535.96 | PASS vr0.666 | BLOCK state-1 | BLOCK | -
2026-11-12 19:36:00 | 2547288 | E | -1 | -1 | PASS c28481.00 ema100 28533.47 | PASS vr0.698 | PASS state-1 | PASS | TAKEN
2026-11-12 19:38:30 | 2547293 | E | -1 | -1 | PASS c28478.00 ema100 28528.55 | PASS vr0.707 | PASS state-1 | PASS | -
2026-11-12 19:47:00 | 2547310 | E | -1 | -1 | PASS c28478.00 ema100 28512.75 | PASS vr0.661 | BLOCK state+1 | BLOCK | -
2026-11-12 19:50:30 | 2547317 | E | -1 | -1 | PASS c28476.50 ema100 28508.60 | PASS vr0.642 | BLOCK state+1 | BLOCK | -
2026-11-12 20:04:01 | 2547344 | E | -1 | -1 | PASS c28466.50 ema100 28500.35 | PASS vr0.779 | PASS state-1 | PASS | -
2026-11-12 20:12:30 | 2547361 | E | -1 | -1 | PASS c28471.75 ema100 28493.77 | PASS vr0.992 | BLOCK state+1 | BLOCK | -
2026-11-12 20:23:02 | 2547382 | E | +1 | +1 | PASS c28560.75 ema100 28506.95 | PASS vr0.846 | PASS state+1 | PASS | TAKEN
2026-11-12 20:31:00 | 2547398 | E | +1 | +1 | PASS c28562.50 ema100 28518.44 | PASS vr0.849 | BLOCK state-1 | BLOCK | -
2026-11-12 20:32:00 | 2547400 | E | +1 | +1 | PASS c28564.50 ema100 28520.14 | PASS vr0.816 | PASS state+1 | PASS | -
2026-11-12 20:37:01 | 2547410 | E | +1 | +1 | PASS c28563.25 ema100 28526.21 | PASS vr0.822 | BLOCK state-1 | BLOCK | -
2026-11-12 20:51:00 | 2547438 | E | +1 | +1 | PASS c28565.75 ema100 28538.19 | PASS vr0.627 | PASS state+1 | PASS | -
2026-11-12 20:53:00 | 2547442 | E | +1 | +1 | PASS c28566.50 ema100 28540.39 | PASS vr0.612 | PASS state+1 | PASS | -
2026-11-12 20:55:03 | 2547446 | E | +1 | +1 | PASS c28567.25 ema100 28542.41 | PASS vr0.568 | PASS state+1 | PASS | -
2026-11-12 20:57:00 | 2547450 | E | +1 | +1 | PASS c28565.25 ema100 28544.20 | PASS vr0.514 | BLOCK state-1 | BLOCK | -
2026-11-12 21:01:02 | 2547458 | E | +1 | +1 | PASS c28567.75 ema100 28547.80 | PASS vr0.509 | BLOCK state-1 | BLOCK | -
2026-11-12 21:52:00 | 2547560 | E | -1 | -1 | PASS c28476.00 ema100 28523.87 | PASS vr0.694 | PASS state-1 | PASS | TAKEN
2026-11-12 21:57:00 | 2547570 | E | -1 | -1 | PASS c28482.25 ema100 28515.49 | PASS vr0.737 | BLOCK state+1 | BLOCK | -
2026-11-12 22:00:00 | 2547576 | E | -1 | -1 | PASS c28483.75 ema100 28512.16 | PASS vr0.703 | BLOCK state+1 | BLOCK | -
2026-11-12 22:08:30 | 2547593 | E | -1 | -1 | PASS c28470.50 ema100 28507.86 | PASS vr0.734 | PASS state-1 | PASS | -
```



## EX-PACKS 18:02Z 1810Z: session-boundary rule for run-merged builders: NOT APPLICABLE to this page's bar row (time bars are built from every tick's own timestamp, no run merge); if a live builder merges prints for any other purpose, the last run before the 17:00 ET break belongs to the session of its first record and must not become the first print of Asia.


## SPEC 1732Z (RDO4-second-date; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Dates 2026-11-06 and 2026-11-10 (inside the NT8 tick files).

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `tm30`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s60_T0_cd5`: target 120 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 18 eligible Asia signals listed (the date has 83 base signals in all sessions; the other 65 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr800<=1 (value) | B_macd (value) | ALL | TAKEN
2026-11-05 18:15:30 | 2533327 | E | -1 | -1 | PASS c26526.75 ema100 26633.67 | BLOCK vr1.387 | BLOCK state+1 | BLOCK | -
2026-11-05 18:17:30 | 2533331 | E | -1 | -1 | PASS c26508.50 ema100 26625.58 | BLOCK vr1.325 | PASS state-1 | BLOCK | -
2026-11-05 18:58:00 | 2533412 | E | +1 | +1 | PASS c26616.50 ema100 26565.31 | BLOCK vr1.144 | PASS state+1 | BLOCK | -
2026-11-05 18:59:00 | 2533414 | E | +1 | +1 | PASS c26618.50 ema100 26566.89 | BLOCK vr1.182 | PASS state+1 | BLOCK | -
2026-11-05 19:58:30 | 2533533 | E | +1 | +1 | PASS c26864.25 ema100 26852.44 | PASS vr0.751 | BLOCK state-1 | BLOCK | -
2026-11-05 19:59:30 | 2533535 | E | +1 | +1 | PASS c26869.00 ema100 26852.91 | PASS vr0.747 | BLOCK state-1 | BLOCK | -
2026-11-05 20:02:30 | 2533541 | E | +1 | +1 | PASS c26870.75 ema100 26855.02 | PASS vr0.834 | PASS state+1 | PASS | TAKEN
2026-11-05 20:05:30 | 2533547 | E | +1 | +1 | PASS c26879.75 ema100 26855.70 | BLOCK vr1.062 | BLOCK state-1 | BLOCK | -
2026-11-05 20:28:00 | 2533592 | E | +1 | +1 | PASS c26912.00 ema100 26886.19 | BLOCK vr1.011 | PASS state+1 | BLOCK | -
2026-11-05 20:31:00 | 2533598 | E | +1 | +1 | PASS c26911.50 ema100 26886.13 | BLOCK vr1.161 | PASS state+1 | BLOCK | -
2026-11-05 20:32:30 | 2533601 | E | +1 | +1 | PASS c26917.75 ema100 26887.79 | BLOCK vr1.108 | PASS state+1 | BLOCK | -
2026-11-05 20:37:30 | 2533611 | E | +1 | +1 | PASS c26923.75 ema100 26896.28 | PASS vr0.944 | PASS state+1 | PASS | -
2026-11-05 20:40:00 | 2533616 | E | +1 | +1 | PASS c26921.75 ema100 26898.33 | PASS vr0.898 | BLOCK state-1 | BLOCK | -
2026-11-05 20:47:30 | 2533631 | E | +1 | +1 | PASS c26950.00 ema100 26899.21 | PASS vr0.845 | PASS state+1 | PASS | -
2026-11-05 20:59:00 | 2533654 | E | +1 | +1 | PASS c26934.75 ema100 26922.23 | PASS vr0.895 | BLOCK state-1 | BLOCK | -
2026-11-05 22:18:30 | 2533813 | E | +1 | +1 | BLOCK c27036.50 ema100 27085.88 | PASS vr0.682 | BLOCK state-1 | BLOCK | -
2026-11-05 22:20:00 | 2533816 | E | +1 | +1 | BLOCK c27041.25 ema100 27082.97 | PASS vr0.652 | BLOCK state-1 | BLOCK | -
2026-11-06 00:04:00 | 2534024 | E | +1 | +1 | PASS c27055.00 ema100 27005.84 | PASS vr0.723 | PASS state+1 | PASS | TAKEN
```
##### trading date 20261110: 32 eligible Asia signals listed (the date has 99 base signals in all sessions; the other 67 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema100 (value) | vr800<=1 (value) | B_macd (value) | ALL | TAKEN
2026-11-09 18:15:30 | 2538847 | E | +1 | +1 | PASS c28066.25 ema100 28042.46 | PASS vr0.675 | BLOCK state-1 | BLOCK | -
2026-11-09 18:17:03 | 2538850 | E | +1 | +1 | PASS c28066.50 ema100 28043.74 | PASS vr0.643 | BLOCK state-1 | BLOCK | -
2026-11-09 18:18:30 | 2538853 | E | +1 | +1 | PASS c28066.75 ema100 28044.82 | PASS vr0.630 | BLOCK state-1 | BLOCK | -
2026-11-09 18:21:00 | 2538858 | E | +1 | +1 | PASS c28068.75 ema100 28046.86 | PASS vr0.642 | PASS state+1 | PASS | TAKEN
2026-11-09 18:22:30 | 2538861 | E | -1 | -1 | BLOCK c28051.00 ema100 28047.50 | PASS vr0.664 | PASS state-1 | BLOCK | -
2026-11-09 18:26:32 | 2538869 | E | -1 | -1 | BLOCK c28050.50 ema100 28048.24 | PASS vr0.545 | PASS state-1 | BLOCK | -
2026-11-09 18:27:31 | 2538871 | E | -1 | -1 | PASS c28048.25 ema100 28048.34 | PASS vr0.565 | PASS state-1 | PASS | -
2026-11-09 18:38:01 | 2538892 | E | -1 | -1 | PASS c28036.75 ema100 28046.38 | PASS vr0.782 | BLOCK state+1 | BLOCK | -
2026-11-09 18:45:30 | 2538907 | E | +1 | +1 | PASS c28065.25 ema100 28046.51 | PASS vr0.675 | PASS state+1 | PASS | -
2026-11-09 18:46:30 | 2538909 | E | +1 | +1 | PASS c28063.00 ema100 28047.12 | PASS vr0.661 | PASS state+1 | PASS | -
2026-11-09 18:49:00 | 2538914 | E | +1 | +1 | PASS c28063.00 ema100 28048.46 | PASS vr0.573 | PASS state+1 | PASS | -
2026-11-09 18:52:01 | 2538920 | E | +1 | +1 | PASS c28065.50 ema100 28049.85 | PASS vr0.593 | PASS state+1 | PASS | -
2026-11-09 18:54:32 | 2538925 | E | +1 | +1 | PASS c28065.50 ema100 28050.99 | PASS vr0.564 | BLOCK state-1 | BLOCK | -
2026-11-09 18:59:00 | 2538934 | E | +1 | +1 | PASS c28064.75 ema100 28052.16 | PASS vr0.511 | BLOCK state-1 | BLOCK | -
2026-11-09 19:08:00 | 2538952 | E | +1 | +1 | PASS c28080.25 ema100 28062.38 | PASS vr0.855 | BLOCK state-1 | BLOCK | -
2026-11-09 19:31:00 | 2538998 | E | -1 | -1 | PASS c28041.00 ema100 28063.17 | PASS vr0.711 | BLOCK state+1 | BLOCK | -
2026-11-09 20:06:00 | 2539068 | E | -1 | -1 | PASS c27999.75 ema100 28021.16 | BLOCK vr1.187 | BLOCK state+1 | BLOCK | -
2026-11-09 20:09:00 | 2539074 | E | -1 | -1 | PASS c28002.25 ema100 28017.91 | BLOCK vr1.235 | PASS state-1 | BLOCK | -
2026-11-09 20:21:30 | 2539099 | E | -1 | -1 | PASS c27986.25 ema100 28006.77 | BLOCK vr1.313 | BLOCK state+1 | BLOCK | -
2026-11-09 20:26:30 | 2539109 | E | -1 | -1 | PASS c27989.00 ema100 28004.76 | BLOCK vr1.141 | PASS state-1 | BLOCK | -
2026-11-09 20:30:31 | 2539117 | E | -1 | -1 | PASS c27987.75 ema100 28002.31 | PASS vr0.985 | PASS state-1 | PASS | TAKEN
2026-11-09 20:37:00 | 2539130 | E | -1 | -1 | PASS c27986.25 ema100 27999.81 | BLOCK vr1.005 | BLOCK state+1 | BLOCK | -
2026-11-09 20:47:30 | 2539151 | E | -1 | -1 | PASS c27986.50 ema100 28000.16 | PASS vr0.939 | PASS state-1 | PASS | -
2026-11-09 20:53:30 | 2539163 | E | -1 | -1 | PASS c27984.75 ema100 28000.14 | PASS vr0.836 | PASS state-1 | PASS | -
2026-11-09 21:02:00 | 2539180 | E | -1 | -1 | PASS c27985.75 ema100 28000.55 | PASS vr0.778 | PASS state-1 | PASS | -
2026-11-09 21:41:30 | 2539259 | E | -1 | -1 | PASS c27986.50 ema100 28012.16 | PASS vr0.640 | PASS state-1 | PASS | -
2026-11-09 21:56:31 | 2539289 | E | -1 | -1 | PASS c27986.00 ema100 28007.24 | PASS vr0.611 | PASS state-1 | PASS | -
2026-11-09 22:00:32 | 2539297 | E | -1 | -1 | PASS c27982.25 ema100 28003.78 | PASS vr0.567 | PASS state-1 | PASS | -
2026-11-09 22:18:01 | 2539332 | E | -1 | -1 | PASS c27978.50 ema100 27988.89 | PASS vr0.655 | BLOCK state+1 | BLOCK | -
2026-11-09 23:25:30 | 2539467 | E | -1 | -1 | BLOCK c27936.50 ema100 27918.30 | PASS vr0.820 | BLOCK state+1 | BLOCK | -
2026-11-09 23:46:31 | 2539509 | E | -1 | -1 | PASS c27935.25 ema100 27935.40 | PASS vr0.601 | PASS state-1 | PASS | -
2026-11-10 00:49:00 | 2539634 | E | +1 | +1 | PASS c28045.25 ema100 28001.66 | PASS vr0.792 | BLOCK state-1 | BLOCK | -
```

