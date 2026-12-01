# KO_PACK_3: BOTH4: directional-change 10 bars, levels stack-reject INVERSE + EMA500 + vol regime 800/1.0 + Supertrend, wide 12 / 60 (EX-OOS, 2026-12-01; research only, nothing on live/execution servers)

**EX-PACKS 2026-12-01: code-level definitions (pseudo-code copied from the module source, constants, seeds, session rules, scale values on 3 recent dates, extended 60-bar vectors) are in the section 'EX-PACKS CODE-LEVEL DEFINITIONS' at the END of this page.**

Status: CANDIDATE from the knock-out programme: chosen on P0 (2026-05-13..11-13) from the Asia ladder population, passes net > 0 and >= 60% of P0 net per session in P1 and P2; positive in P3, P4 and in both worst NQ quarters on the EXACT engine. Selected after seeing all periods, long-biased drift controls on KNOCKOUT_BOTH_SIDED_ASIA.md apply; not yet a build decision.

## Exact-engine record (set TL3_HF_BOTH4_dchg_10, 1 lot, book MF1, fee $4.84/trade; runs end 2026-10-30)
| period | trades | net $ | max DD $ | return/DD | longs net $ | shorts net $ | tape net $ |
|---|---|---|---|---|---|---|---|
| P0 | 203 | 13,977 | 3,384 | 4.1 | 7,219 | 6,759 | 13,322 |
| P1 | 232 | 9,202 | 6,896 | 1.3 | 9,001 | 201 | 9,089 |
| P2 | 243 | 11,394 | 4,347 | 2.6 | 5,159 | 6,235 | 12,539 |
| P3 | 144 | 5,238 | 3,104 | 1.7 | 8,887 | -3,649 | 6,046 |
| P4 | 180 | 8,389 | 5,374 | 1.6 | 3,544 | 4,845 | 4,127 |

Worst NQ quarters: Aug-Oct 2023 net $779; Jan-Mar 2025 net $2,840. Rows: P0 2026-05-13..11-13, P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12 (P0 exact ends 10-30).

## Definitions (from EX-HF HF_BOTH_PACK_DEFS.md)
Cell: row `dchg_10`, base `LAD_levels_stack_reject_96666_both_INV`, filter set `ema500+vr800_1+B_supertrend`, bracket `c_t12_s60_cd1`.

## Bar rows (W-BAR; builder code/th_bars/{kernels,build_month}.py, spec autopilot/BAR_REGISTRY.csv + code/th_bars/spec.py; stored /mnt/l2/l2vast/_bars/<row>/<YYYYMM>.parquet, schema sess_id, bidx, o,h,l,c (ticks), vol, n, dlt, t0, t1, known_ts, iid, part, spb)
* wrenko_10: Renko with wicks (BetterRenko style): classic Renko bricks whose high/low include the raw print extremes since the previous brick; size 10 x s_rng (scaling by the daily high-low range, thresholds fixed at session open from the trailing 20 prior trading dates' median - registry rule: no look-ahead).
* tick_300: tick-count bar: closes after N trade prints (MBO T records), closing print belongs to the closing bar; N = 300 x s_ntr (daily trade-print count scale, trailing).
* dchg_10: directional-change bars (Guillaume et al.): an event when price reverses by theta ticks from the running extreme; bar = leg between events; theta = 10 x s_rng.
* A bar is usable at its known_ts (print that completes it); part = 1 (unfinished last bar of the session) is never a signal bar; sess_id = trading day x 10 + session code (0 Asia 18:00-02:00 ET).
## Triggers (grid registry modules, code/th_grid/<module>.py, signal_fn(bars, params) -> (side, bar_idx, sig_ts); params + 'variant' = key below; edge events, evaluated on bar i with bars <= i)
* base_55298: trig_levels_vwap_bands | variant break_native | {"n": 2, "k": 0.25} | mode both.
* base_35136: trig_bands_vwap | break_native | {"clk": 6, "k": 1.0} | both.
* base_96666: trig_levels_stack | reject | {"k": 2, "cw": 0.5} | both; the cell is the INVERSE (every signal side flipped).
(the same keys are in /mnt/l2/l2vast/_hf/lad_map.csv, tag = LAD_<module>_<variant>_<crc32(param)%100000>_<mode>.) Registry/ladder gate that found them: code/th_grid/gscore.py + gtop.py.
## Filters (code/hf/hf_stack.build_words; all read AT THE SIGNAL BAR i close, causal, on the row's continuous bar series; long needs the condition true, short needs its mirror)
* emaN: close_i > EMA(close, span=N, adjust=False) (short: <). ema100 / ema500.
* vrS_x: ATR14_i / ATR_S_i <= x, ATR = Wilder (ewm alpha=1/n) of true range of the row's bars; vr800_1.5 = (14 vs 800, <= 1.5), vr800_1 = (<= 1.0). Same for long and short.
* B_supertrend / B_psar: second-trigger state agrees: code/th_grid/trig_trend_supertrend.state_fn (DEFAULTS variant plain, len 10, width 3.0) / trig_trend_psar.state_fn (DEFAULTS) on the same bars: state_i == +1 for long, -1 for short.
* vwap / delta / lookback / L2 are not used by these three.
## Tape-blocked signal rule and bracket (code/hf/hf_core.py walk_multi + block_acc, identical to gcore2.walk1 on 2,400 test trades)
* entry: market order stamped known_ts + 1 s, filled at the first print at/after it + measured slip (autopilot/BAR_SLIPPAGE_TABLE.csv, 2 lots, session x bar family: price rows 'rng', activity rows 'vol'); one position at a time per cell; a signal is skipped while a trade is open or within the cooldown: cd1 = no new entry on the bar in which the exit happened (entry bar index must exceed the exit bar), cd5 = 5 bars after the exit's bar; cap none.
* bracket: stop = first print at or through the stop level, exit print minus/plus 1 tick; target = first print one tick THROUGH the target level, exit at the level; T0 = no time exit, every trade flat at the session end (Asia 02:00 ET) at the last print -/+ 1 tick (bell); T<m> = time exit m minutes after the fill, first print after it.
* fee $4.84 per lot round trip (0.242 pt); points x $20.
* NOTE: in the exact engine the same events are injected through th_majorf/mf_inject (uw_inject style, native stop/target bracket, engine fills): the engine blocks while a position is open and applies its gates (taken ~60% of tape signals in the RV template).


## VECTORS (generated from the stored bar row + tape by code/hf/ko_pack.py on the compute server; the module state functions and filter bits are the ones the stacked run used)

### Trigger as coded
- module `th_grid/trig_levels_stack.py`, `signal_fn(b, par)`, par = {"k": 2, "cw": 0.5} with variant = `reject`, mode `both`, side convention of this cell: INV (side flipped); base tag `LAD_levels_stack_reject_96666_both_INV`
- module docstring:
```

```
- row `dchg_10`: 2777281 bars
### Filters (mask M = 8456 binary 0b10000100001000; a signal passes iff (word & M) == M; word = WL for long, WS for short)
- bit 3: close vs EMA500
- bit 8: volatility regime: ATR14 (Wilder alpha 1/14) / ATR800 (Wilder alpha 1/800) <= 1.0 (same for both sides)
- bit 13: second trigger state trig_trend_supertrend: module.state_fn(b, DEFAULTS) == +1 long / -1 short; DEFAULTS={"variant": "plain", "len": 10, "width": 3.0}
- state is read at the SIGNAL BAR itself (index bar_idx = the bar whose closing print revealed the signal, known_ts); no look-ahead beyond that bar; part bars: only bars with part_ok & sess_ok & session code 0 (Asia) are eligible.
### Bracket / trade control (cell `c_t12_s60_cd1`)
- family c: target 12 pt, stop 60 pt, time exit 0 min (0 = none, session end 02:00 ET flat), cooldown 1 completed bars after an exit, one position at a time, 1 lot; entry = first print >= known_ts + 1 s + measured slip (hf_core walk), stop fills at the first print at/through the level, target needs a print 1 tick THROUGH (HF_TGT_OFF=1); fee $4.84 per lot.
### Counts
- signals of the base trigger in Asia eligible bars: 20236; PASS the filter mask: 2752; trades in the tape list: 1376
### Last 30 PASSING signals, then the last 30 BLOCKED signals (state of each required condition; TAKEN = a trade exists in the tape list for that bar, else cooldown / open position / session rule)
```
2026-10-22 20:18:50 bar 2723795 side +1 o/h/l/c 29128.50/29128.50/29114.00/29114.00 dlt -2 vw 29098.54 ema100 29099.71 ema200 29092.94 ema500 29101.86 atr14 10.825 atr800 11.323 vr800 0.956 | b3=ok b8=ok b13=ok | PASS -
2026-10-23 01:23:01 bar 2724521 side -1 o/h/l/c 29143.25/29143.25/29135.50/29135.50 dlt -4 vw 29133.16 ema100 29143.56 ema200 29151.15 ema500 29150.33 atr14 10.462 atr800 11.452 vr800 0.914 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-10-23 01:41:50 bar 2724569 side +1 o/h/l/c 29168.50/29168.50/29162.25/29162.25 dlt -2 vw 29133.43 ema100 29142.56 ema200 29147.08 ema500 29148.46 atr14 10.105 atr800 11.430 vr800 0.884 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-10-25 19:21:03 bar 2728040 side -1 o/h/l/c 29196.75/29202.75/29196.75/29202.75 dlt -4 vw 29276.09 ema100 29249.42 ema200 29251.28 ema500 29228.75 atr14 10.850 atr800 11.336 vr800 0.957 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-10-25 19:23:29 bar 2728048 side -1 o/h/l/c 29197.25/29204.75/29197.25/29204.75 dlt -8 vw 29274.56 ema100 29242.36 ema200 29247.46 ema500 29227.90 atr14 9.759 atr800 11.307 vr800 0.863 | b3=ok b8=ok b13=ok | PASS -
2026-10-25 20:19:36 bar 2728316 side +1 o/h/l/c 29210.25/29216.00/29210.25/29216.00 dlt -6 vw 29217.35 ema100 29192.02 ema200 29183.11 ema500 29188.53 atr14 11.394 atr800 11.462 vr800 0.994 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-10-25 21:29:49 bar 2728648 side +1 o/h/l/c 29142.00/29147.50/29142.00/29147.50 dlt 2 vw 29178.94 ema100 29101.38 ema200 29099.28 ema500 29125.87 atr14 10.456 atr800 11.414 vr800 0.916 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-10-25 21:40:48 bar 2728697 side -1 o/h/l/c 29113.00/29113.00/29102.00/29102.00 dlt -6 vw 29176.69 ema100 29120.22 ema200 29112.13 ema500 29127.13 atr14 10.264 atr800 11.374 vr800 0.902 | b3=ok b8=ok b13=ok | PASS -
2026-10-25 21:41:57 bar 2728706 side -1 o/h/l/c 29094.00/29105.00/29094.00/29105.00 dlt 45 vw 29175.97 ema100 29116.84 ema200 29111.07 ema500 29126.17 atr14 9.787 atr800 11.350 vr800 0.862 | b3=ok b8=ok b13=ok | PASS -
2026-10-25 22:25:36 bar 2728833 side -1 o/h/l/c 29111.00/29111.00/29093.50/29093.50 dlt -29 vw 29166.66 ema100 29126.11 ema200 29121.20 ema500 29124.73 atr14 10.489 atr800 11.559 vr800 0.907 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-10-26 01:23:57 bar 2729120 side +1 o/h/l/c 29186.50/29193.00/29186.50/29193.00 dlt -5 vw 29154.05 ema100 29158.71 ema200 29137.31 ema500 29122.69 atr14 10.332 atr800 11.485 vr800 0.900 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-10-26 19:17:18 bar 2732124 side -1 o/h/l/c 29431.75/29431.75/29426.00/29426.00 dlt -3 vw 29467.48 ema100 29453.18 ema200 29462.16 ema500 29470.69 atr14 9.472 atr800 10.973 vr800 0.863 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-10-26 19:19:20 bar 2732128 side -1 o/h/l/c 29436.00/29436.00/29428.25/29428.25 dlt 6 vw 29466.81 ema100 29451.43 ema200 29460.92 ema500 29470.06 atr14 8.974 atr800 10.955 vr800 0.819 | b3=ok b8=ok b13=ok | PASS -
2026-10-27 00:31:01 bar 2732609 side -1 o/h/l/c 29413.25/29427.75/29413.25/29427.75 dlt 21 vw 29493.48 ema100 29437.09 ema200 29453.73 ema500 29477.27 atr14 10.928 atr800 11.429 vr800 0.956 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-10-28 20:39:02 bar 2738757 side -1 o/h/l/c 29695.25/29695.25/29684.75/29684.75 dlt 12 vw 29683.33 ema100 29700.47 ema200 29691.44 ema500 29717.32 atr14 12.736 atr800 12.806 vr800 0.995 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-10-28 21:13:20 bar 2738840 side -1 o/h/l/c 29694.75/29711.00/29694.75/29711.00 dlt 26 vw 29692.31 ema100 29716.12 ema200 29708.65 ema500 29718.97 atr14 12.657 atr800 12.963 vr800 0.976 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-11-05 18:10:01 bar 2751694 side -1 o/h/l/c 26588.75/26588.75/26571.50/26571.50 dlt -102 vw 26631.82 ema100 26624.93 ema200 26631.36 ema500 26652.69 atr14 13.371 atr800 14.553 vr800 0.919 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-11-05 18:43:04 bar 2752124 side +1 o/h/l/c 26567.75/26567.75/26558.50/26558.50 dlt 7 vw 26537.48 ema100 26532.53 ema200 26536.65 ema500 26552.77 atr14 13.903 atr800 15.154 vr800 0.917 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-11-05 18:43:45 bar 2752131 side +1 o/h/l/c 26551.25/26570.00/26551.25/26570.00 dlt 25 vw 26537.73 ema100 26536.89 ema200 26538.63 ema500 26553.13 atr14 14.459 atr800 15.151 vr800 0.954 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-11-05 23:45:19 bar 2753892 side +1 o/h/l/c 27010.75/27010.75/27003.25/27003.25 dlt 0 vw 26850.79 ema100 26991.87 ema200 26989.11 ema500 26996.65 atr14 14.545 atr800 15.187 vr800 0.958 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-11-05 23:52:32 bar 2753915 side +1 o/h/l/c 27002.25/27011.50/27002.25/27011.50 dlt 7 vw 26852.17 ema100 27001.88 ema200 26995.27 ema500 26998.63 atr14 13.458 atr800 15.127 vr800 0.890 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-11-05 23:54:29 bar 2753925 side +1 o/h/l/c 27003.75/27011.00/27003.75/27011.00 dlt -1 vw 26852.58 ema100 27002.47 ema200 26996.19 ema500 26998.87 atr14 13.094 atr800 15.099 vr800 0.867 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-11-08 19:14:27 bar 2760393 side -1 o/h/l/c 27000.75/27000.75/26990.00/26990.00 dlt -36 vw 27022.87 ema100 27000.31 ema200 26995.34 ema500 27015.90 atr14 15.474 atr800 15.972 vr800 0.969 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-11-08 20:15:29 bar 2760733 side -1 o/h/l/c 27001.25/27001.25/26988.75/26988.75 dlt 8 vw 27025.24 ema100 27065.21 ema200 27051.20 ema500 27029.26 atr14 14.946 atr800 15.983 vr800 0.935 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-11-09 00:25:29 bar 2761280 side +1 o/h/l/c 27183.00/27193.25/27183.00/27193.25 dlt -8 vw 27101.20 ema100 27192.81 ema200 27206.39 ema500 27180.15 atr14 14.105 atr800 15.850 vr800 0.890 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-11-09 21:30:19 bar 2764610 side +1 o/h/l/c 28011.75/28020.00/28011.75/28020.00 dlt -3 vw 28022.20 ema100 28011.25 ema200 28013.50 ema500 28017.98 atr14 13.629 atr800 14.889 vr800 0.915 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-11-10 00:29:16 bar 2764754 side +1 o/h/l/c 27994.00/28002.25/27994.00/28002.25 dlt -17 vw 27991.36 ema100 27959.75 ema200 27968.05 ema500 27990.09 atr14 14.095 atr800 14.936 vr800 0.944 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-11-10 00:40:51 bar 2764770 side +1 o/h/l/c 28033.50/28041.75/28033.50/28041.75 dlt -12 vw 27992.06 ema100 27973.37 ema200 27974.07 ema500 27991.23 atr14 14.116 atr800 14.911 vr800 0.947 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-11-11 18:54:17 bar 2770404 side -1 o/h/l/c 28234.75/28234.75/28222.50/28222.50 dlt 20 vw 28219.24 ema100 28226.47 ema200 28234.71 ema500 28298.14 atr14 15.717 atr800 15.909 vr800 0.988 | b3=ok b8=ok b13=ok | PASS TAKEN
2026-11-11 18:58:20 bar 2770411 side -1 o/h/l/c 28201.50/28209.75/28201.50/28209.75 dlt -8 vw 28219.15 ema100 28225.07 ema200 28233.43 ema500 28295.87 atr14 15.637 atr800 15.909 vr800 0.983 | b3=ok b8=ok b13=ok | PASS TAKEN
--- blocked ---
2026-11-10 20:50:22 bar 2768270 side -1 o/h/l/c 28092.25/28125.50/28092.25/28125.50 dlt 114 vw 28000.52 ema100 28043.15 ema200 27997.90 ema500 27908.62 atr14 16.501 atr800 15.470 vr800 1.067 | b3=NO b8=NO b13=NO | BLOCK -
2026-11-10 21:00:09 bar 2768283 side +1 o/h/l/c 28089.00/28089.00/28078.50/28078.50 dlt 8 vw 28005.53 ema100 28055.38 ema200 28009.99 ema500 27918.19 atr14 14.281 atr800 15.430 vr800 0.926 | b3=ok b8=ok b13=NO | BLOCK -
2026-11-10 21:00:56 bar 2768286 side -1 o/h/l/c 28091.00/28099.75/28091.00/28099.75 dlt -9 vw 28006.22 ema100 28057.80 ema200 28012.56 ema500 27920.32 atr14 14.012 atr800 15.422 vr800 0.909 | b3=NO b8=ok b13=ok | BLOCK -
2026-11-10 21:20:22 bar 2768317 side +1 o/h/l/c 28088.75/28088.75/28079.00/28079.00 dlt 11 vw 28013.17 ema100 28067.56 ema200 28030.32 ema500 27938.87 atr14 12.491 atr800 15.346 vr800 0.814 | b3=ok b8=ok b13=NO | BLOCK -
2026-11-10 21:27:03 bar 2768322 side -1 o/h/l/c 28084.75/28104.25/28084.75/28104.25 dlt 22 vw 28015.35 ema100 28069.77 ema200 28033.27 ema500 27941.87 atr14 13.957 atr800 15.357 vr800 0.909 | b3=NO b8=ok b13=ok | BLOCK -
2026-11-10 22:06:11 bar 2768356 side -1 o/h/l/c 28092.25/28142.50/28092.25/28142.50 dlt 223 vw 28026.13 ema100 28088.51 ema200 28054.64 ema500 27962.89 atr14 16.237 atr800 15.316 vr800 1.060 | b3=NO b8=NO b13=NO | BLOCK -
2026-11-11 18:00:06 bar 2770105 side -1 o/h/l/c 28200.75/28234.25/28200.75/28234.25 dlt 2 vw 28239.66 ema100 28351.10 ema200 28422.19 ema500 28468.76 atr14 21.122 atr800 15.522 vr800 1.361 | b3=ok b8=NO b13=ok | BLOCK -
2026-11-11 18:10:04 bar 2770232 side -1 o/h/l/c 28218.25/28218.25/28201.25/28201.25 dlt 22 vw 28232.38 ema100 28245.27 ema200 28290.18 ema500 28377.24 atr14 17.145 atr800 15.728 vr800 1.090 | b3=ok b8=NO b13=ok | BLOCK -
2026-11-11 18:38:16 bar 2770351 side -1 o/h/l/c 28201.00/28211.25/28201.00/28211.25 dlt 10 vw 28218.78 ema100 28234.66 ema200 28243.28 ema500 28315.96 atr14 18.506 atr800 15.918 vr800 1.163 | b3=ok b8=NO b13=ok | BLOCK -
2026-11-11 18:44:44 bar 2770373 side -1 o/h/l/c 28200.00/28209.50/28200.00/28209.50 dlt -11 vw 28219.31 ema100 28232.31 ema200 28240.32 ema500 28308.58 atr14 16.615 atr800 15.933 vr800 1.043 | b3=ok b8=NO b13=ok | BLOCK -
2026-11-11 18:47:35 bar 2770384 side +1 o/h/l/c 28222.00/28222.00/28205.25/28205.25 dlt 13 vw 28219.09 ema100 28228.67 ema200 28237.56 ema500 28304.50 atr14 15.463 atr800 15.912 vr800 0.972 | b3=NO b8=ok b13=NO | BLOCK -
2026-11-11 18:52:24 bar 2770398 side +1 o/h/l/c 28221.25/28221.25/28209.00/28209.00 dlt -24 vw 28219.05 ema100 28226.17 ema200 28235.07 ema500 28299.82 atr14 15.268 atr800 15.901 vr800 0.960 | b3=NO b8=ok b13=NO | BLOCK -
2026-11-11 18:58:11 bar 2770410 side +1 o/h/l/c 28221.00/28221.00/28201.50/28201.50 dlt -30 vw 28219.16 ema100 28225.38 ema200 28233.67 ema500 28296.21 atr14 16.205 atr800 15.919 vr800 1.018 | b3=NO b8=NO b13=NO | BLOCK -
2026-11-11 19:00:48 bar 2770420 side +1 o/h/l/c 28222.00/28222.00/28208.75/28208.75 dlt 12 vw 28218.85 ema100 28221.95 ema200 28231.07 ema500 28292.69 atr14 14.938 atr800 15.887 vr800 0.940 | b3=NO b8=ok b13=NO | BLOCK -
2026-11-11 19:14:47 bar 2770456 side -1 o/h/l/c 28217.50/28217.50/28200.25/28200.25 dlt -9 vw 28218.94 ema100 28220.00 ema200 28227.67 ema500 28283.05 atr14 18.359 atr800 15.985 vr800 1.149 | b3=ok b8=NO b13=ok | BLOCK -
2026-11-11 19:16:26 bar 2770462 side +1 o/h/l/c 28220.00/28220.00/28205.25/28205.25 dlt -7 vw 28218.84 ema100 28219.14 ema200 28226.79 ema500 28281.37 atr14 16.295 atr800 15.961 vr800 1.021 | b3=NO b8=NO b13=NO | BLOCK -
2026-11-11 19:32:37 bar 2770485 side -1 o/h/l/c 28224.25/28244.00/28224.25/28244.00 dlt 32 vw 28221.32 ema100 28228.76 ema200 28230.56 ema500 28278.18 atr14 15.877 atr800 15.964 vr800 0.995 | b3=ok b8=ok b13=NO | BLOCK -
2026-11-11 19:40:02 bar 2770497 side -1 o/h/l/c 28225.00/28240.25/28225.00/28240.25 dlt 20 vw 28221.53 ema100 28229.52 ema200 28230.74 ema500 28276.02 atr14 16.213 atr800 15.973 vr800 1.015 | b3=ok b8=NO b13=ok | BLOCK -
2026-11-11 20:07:14 bar 2770528 side +1 o/h/l/c 28221.50/28221.50/28204.25/28204.25 dlt -10 vw 28220.99 ema100 28222.64 ema200 28226.56 ema500 28268.94 atr14 15.811 atr800 15.963 vr800 0.990 | b3=NO b8=ok b13=NO | BLOCK -
2026-11-11 20:11:54 bar 2770536 side +1 o/h/l/c 28198.25/28198.25/28189.50/28189.50 dlt 2 vw 28220.64 ema100 28219.35 ema200 28224.56 ema500 28266.79 atr14 14.504 atr800 15.935 vr800 0.910 | b3=NO b8=ok b13=NO | BLOCK -
2026-11-11 20:23:19 bar 2770550 side -1 o/h/l/c 28232.75/28232.75/28224.50/28224.50 dlt 10 vw 28220.80 ema100 28221.22 ema200 28224.85 ema500 28264.61 atr14 16.503 atr800 15.983 vr800 1.033 | b3=ok b8=NO b13=NO | BLOCK -
2026-11-12 21:34:54 bar 2774055 side -1 o/h/l/c 28527.25/28545.25/28527.25/28545.25 dlt 5 vw 28526.11 ema100 28529.67 ema200 28514.62 ema500 28479.23 atr14 20.267 atr800 16.169 vr800 1.253 | b3=NO b8=NO b13=ok | BLOCK -
2026-11-12 21:58:18 bar 2774076 side +1 o/h/l/c 28491.25/28491.25/28480.75/28480.75 dlt -2 vw 28524.50 ema100 28519.88 ema200 28512.30 ema500 28481.15 atr14 17.169 atr800 16.169 vr800 1.062 | b3=NO b8=NO b13=NO | BLOCK -
2026-11-12 22:07:16 bar 2774085 side -1 o/h/l/c 28493.25/28503.50/28493.25/28503.50 dlt 57 vw 28523.99 ema100 28516.56 ema200 28511.21 ema500 28481.81 atr14 15.629 atr800 16.150 vr800 0.968 | b3=NO b8=ok b13=ok | BLOCK -
2026-11-12 22:56:12 bar 2774128 side -1 o/h/l/c 28367.00/28367.00/28350.25/28350.25 dlt -38 vw 28507.61 ema100 28451.23 ema200 28474.53 ema500 28470.15 atr14 17.079 atr800 16.249 vr800 1.051 | b3=ok b8=NO b13=ok | BLOCK -
2026-11-12 23:07:19 bar 2774140 side -1 o/h/l/c 28360.00/28360.00/28349.25/28349.25 dlt -5 vw 28499.89 ema100 28430.22 ema200 28460.77 ema500 28464.66 atr14 19.434 atr800 16.321 vr800 1.191 | b3=ok b8=NO b13=ok | BLOCK -
2026-11-12 23:25:33 bar 2774160 side -1 o/h/l/c 28363.75/28363.75/28349.50/28349.50 dlt -32 vw 28493.30 ema100 28403.59 ema200 28440.52 ema500 28455.75 atr14 17.164 atr800 16.316 vr800 1.052 | b3=ok b8=NO b13=ok | BLOCK -
2026-11-12 23:44:03 bar 2774175 side -1 o/h/l/c 28349.50/28365.25/28349.50/28365.25 dlt 14 vw 28489.09 ema100 28395.33 ema200 28430.92 ema500 28450.85 atr14 16.462 atr800 16.312 vr800 1.009 | b3=ok b8=NO b13=NO | BLOCK -
2026-11-13 00:02:20 bar 2774191 side -1 o/h/l/c 28351.00/28362.00/28351.00/28362.00 dlt -36 vw 28484.92 ema100 28389.27 ema200 28422.39 ema500 28446.03 atr14 16.870 atr800 16.320 vr800 1.034 | b3=ok b8=NO b13=NO | BLOCK -
2026-11-13 00:25:11 bar 2774211 side +1 o/h/l/c 28335.00/28347.00/28335.00/28347.00 dlt 16 vw 28479.68 ema100 28380.06 ema200 28411.33 ema500 28439.53 atr14 16.158 atr800 16.294 vr800 0.992 | b3=NO b8=ok b13=NO | BLOCK -
```
### 60 bars ending at the last PASS signal bar (2026-11-11 18:58:20): every intermediate value
```
bar | close ts ET | o | h | l | c | dlt | vw | ema100 | ema200 | ema500 | tr | atr14 | atr800 | vr800 | supertrend | macd | psar | adx_di | heikin | hma_turn | kama | ma_ema
2770352 | 2026-11-11 18:38:23 | 28211.25 | 28211.25 | 28193.75 | 28193.75 | -23 | 28218.67 | 28233.85 | 28242.79 | 28315.47 | 17.50 | 18.434 | 15.919 | 1.158 | -1 -1 -1 -1 -1 -1 -1 -1
2770353 | 2026-11-11 18:38:35 | 28193.75 | 28224.25 | 28193.75 | 28224.25 | 20 | 28218.63 | 28233.66 | 28242.61 | 28315.11 | 30.50 | 19.296 | 15.938 | 1.211 | -1 -1 -1 -1 -1 -1 -1 -1
2770354 | 2026-11-11 18:38:38 | 28224.25 | 28224.25 | 28206.50 | 28206.50 | 19 | 28218.61 | 28233.12 | 28242.25 | 28314.67 | 17.75 | 19.185 | 15.940 | 1.204 | -1 -1 -1 -1 -1 -1 -1 -1
2770355 | 2026-11-11 18:39:08 | 28206.50 | 28237.00 | 28206.50 | 28237.00 | -6 | 28218.68 | 28233.20 | 28242.20 | 28314.36 | 30.50 | 19.994 | 15.958 | 1.253 | -1 -1 +1 -1 +1 +1 -1 +1
2770356 | 2026-11-11 18:39:09 | 28237.00 | 28237.00 | 28229.25 | 28229.25 | 5 | 28218.69 | 28233.12 | 28242.07 | 28314.03 | 7.75 | 19.119 | 15.948 | 1.199 | -1 -1 +1 -1 +1 +1 -1 -1
2770357 | 2026-11-11 18:39:24 | 28229.25 | 28252.00 | 28229.25 | 28252.00 | 16 | 28218.89 | 28233.50 | 28242.17 | 28313.78 | 22.75 | 19.378 | 15.956 | 1.214 | -1 +1 +1 +1 +1 +1 +1 +1
2770358 | 2026-11-11 18:39:37 | 28252.00 | 28252.00 | 28241.75 | 28241.75 | -7 | 28218.94 | 28233.66 | 28242.16 | 28313.49 | 10.25 | 18.726 | 15.949 | 1.174 | -1 +1 +1 +1 +1 +1 +1 +1
2770359 | 2026-11-11 18:39:40 | 28241.75 | 28250.50 | 28241.75 | 28250.50 | -7 | 28218.97 | 28233.99 | 28242.24 | 28313.24 | 8.75 | 18.014 | 15.940 | 1.130 | -1 +1 +1 +1 +1 +1 +1 +1
2770360 | 2026-11-11 18:40:01 | 28250.50 | 28250.50 | 28239.00 | 28239.00 | 6 | 28219.06 | 28234.09 | 28242.21 | 28312.94 | 11.50 | 17.548 | 15.935 | 1.101 | -1 +1 +1 +1 +1 +1 +1 -1
2770361 | 2026-11-11 18:40:19 | 28239.00 | 28247.00 | 28239.00 | 28247.00 | 0 | 28219.11 | 28234.35 | 28242.26 | 28312.68 | 8.00 | 16.866 | 15.925 | 1.059 | -1 +1 +1 +1 +1 +1 +1 +1
2770362 | 2026-11-11 18:40:30 | 28247.00 | 28247.00 | 28235.25 | 28235.25 | 1 | 28219.17 | 28234.36 | 28242.19 | 28312.37 | 11.75 | 16.501 | 15.920 | 1.037 | -1 +1 +1 +1 +1 +1 -1 -1
2770363 | 2026-11-11 18:40:35 | 28235.25 | 28243.75 | 28235.25 | 28243.75 | -10 | 28219.19 | 28234.55 | 28242.21 | 28312.10 | 8.50 | 15.929 | 15.910 | 1.001 | -1 +1 +1 +1 -1 +1 +1 +1
2770364 | 2026-11-11 18:41:08 | 28243.75 | 28243.75 | 28215.75 | 28215.75 | -48 | 28219.23 | 28234.18 | 28241.94 | 28311.71 | 28.00 | 16.792 | 15.925 | 1.054 | -1 +1 +1 +1 -1 -1 -1 -1
2770365 | 2026-11-11 18:41:28 | 28215.75 | 28238.00 | 28215.75 | 28238.00 | 13 | 28219.26 | 28234.25 | 28241.90 | 28311.42 | 22.25 | 17.182 | 15.933 | 1.078 | -1 +1 +1 +1 -1 -1 -1 +1
2770366 | 2026-11-11 18:41:50 | 28238.00 | 28238.00 | 28226.00 | 28226.00 | 6 | 28219.28 | 28234.09 | 28241.74 | 28311.08 | 12.00 | 16.811 | 15.928 | 1.055 | -1 +1 +1 +1 -1 -1 -1 -1
2770367 | 2026-11-11 18:42:03 | 28226.00 | 28240.75 | 28226.00 | 28240.75 | 25 | 28219.33 | 28234.22 | 28241.73 | 28310.80 | 14.75 | 16.664 | 15.927 | 1.046 | -1 +1 +1 +1 -1 -1 +1 +1
2770368 | 2026-11-11 18:42:11 | 28240.75 | 28240.75 | 28226.00 | 28226.00 | -13 | 28219.35 | 28234.06 | 28241.58 | 28310.46 | 14.75 | 16.527 | 15.925 | 1.038 | -1 +1 +1 +1 +1 -1 -1 -1
2770369 | 2026-11-11 18:42:21 | 28226.00 | 28241.75 | 28226.00 | 28241.75 | -5 | 28219.39 | 28234.21 | 28241.58 | 28310.18 | 15.75 | 16.472 | 15.925 | 1.034 | -1 +1 +1 +1 +1 -1 +1 +1
2770370 | 2026-11-11 18:44:05 | 28241.75 | 28241.75 | 28209.50 | 28209.50 | -29 | 28219.40 | 28233.72 | 28241.26 | 28309.78 | 32.25 | 17.599 | 15.946 | 1.104 | -1 -1 -1 +1 +1 -1 -1 -1
2770371 | 2026-11-11 18:44:10 | 28209.50 | 28219.00 | 28209.50 | 28219.00 | -7 | 28219.40 | 28233.43 | 28241.04 | 28309.42 | 9.50 | 17.020 | 15.938 | 1.068 | -1 -1 -1 +1 +1 -1 -1 -1
2770372 | 2026-11-11 18:44:31 | 28219.00 | 28219.00 | 28200.00 | 28200.00 | -6 | 28219.34 | 28232.77 | 28240.63 | 28308.98 | 19.00 | 17.162 | 15.941 | 1.077 | -1 -1 -1 +1 -1 -1 -1 -1
2770373 | 2026-11-11 18:44:44 | 28200.00 | 28209.50 | 28200.00 | 28209.50 | -11 | 28219.31 | 28232.31 | 28240.32 | 28308.58 | 9.50 | 16.615 | 15.933 | 1.043 | -1 -1 -1 +1 -1 -1 -1 -1
2770374 | 2026-11-11 18:45:03 | 28209.50 | 28209.50 | 28201.50 | 28201.50 | 10 | 28219.25 | 28231.70 | 28239.93 | 28308.16 | 8.00 | 15.999 | 15.923 | 1.005 | -1 -1 -1 +1 -1 -1 -1 -1
2770375 | 2026-11-11 18:45:06 | 28201.50 | 28216.75 | 28201.50 | 28216.75 | 15 | 28219.23 | 28231.40 | 28239.70 | 28307.79 | 15.25 | 15.946 | 15.923 | 1.001 | -1 -1 -1 +1 -1 -1 -1 -1
2770376 | 2026-11-11 18:45:07 | 28216.75 | 28216.75 | 28208.75 | 28208.75 | 9 | 28219.22 | 28230.95 | 28239.40 | 28307.40 | 8.00 | 15.378 | 15.913 | 0.966 | -1 -1 -1 +1 -1 -1 -1 -1
2770377 | 2026-11-11 18:45:11 | 28208.75 | 28225.75 | 28208.75 | 28225.75 | 29 | 28219.23 | 28230.85 | 28239.26 | 28307.07 | 17.00 | 15.494 | 15.914 | 0.974 | -1 -1 -1 +1 +1 +1 -1 +1
2770378 | 2026-11-11 18:45:39 | 28225.75 | 28225.75 | 28208.25 | 28208.25 | 14 | 28219.20 | 28230.40 | 28238.95 | 28306.68 | 17.50 | 15.637 | 15.916 | 0.982 | -1 -1 -1 +1 +1 +1 -1 -1
2770379 | 2026-11-11 18:46:04 | 28208.25 | 28224.50 | 28208.25 | 28224.50 | -4 | 28219.20 | 28230.29 | 28238.81 | 28306.35 | 16.25 | 15.681 | 15.916 | 0.985 | -1 +1 -1 +1 +1 +1 -1 +1
2770380 | 2026-11-11 18:46:32 | 28224.50 | 28224.50 | 28203.25 | 28203.25 | -46 | 28219.12 | 28229.75 | 28238.45 | 28305.94 | 21.25 | 16.079 | 15.923 | 1.010 | -1 -1 -1 +1 +1 +1 -1 -1
2770381 | 2026-11-11 18:47:03 | 28203.25 | 28222.75 | 28203.25 | 28222.75 | 25 | 28219.11 | 28229.61 | 28238.30 | 28305.60 | 19.50 | 16.323 | 15.928 | 1.025 | -1 +1 -1 +1 +1 +1 -1 +1
2770382 | 2026-11-11 18:47:06 | 28222.75 | 28222.75 | 28213.00 | 28213.00 | 1 | 28219.11 | 28229.28 | 28238.05 | 28305.23 | 9.75 | 15.854 | 15.920 | 0.996 | -1 +1 -1 +1 +1 +1 -1 -1
2770383 | 2026-11-11 18:47:32 | 28213.00 | 28222.00 | 28213.00 | 28222.00 | -10 | 28219.11 | 28229.14 | 28237.89 | 28304.90 | 9.00 | 15.364 | 15.911 | 0.966 | -1 +1 -1 +1 +1 +1 -1 +1
2770384 | 2026-11-11 18:47:35 | 28222.00 | 28222.00 | 28205.25 | 28205.25 | 13 | 28219.09 | 28228.67 | 28237.56 | 28304.50 | 16.75 | 15.463 | 15.912 | 0.972 | -1 +1 -1 +1 +1 -1 -1 -1
2770385 | 2026-11-11 18:48:21 | 28205.25 | 28218.25 | 28205.25 | 28218.25 | -12 | 28219.08 | 28228.46 | 28237.37 | 28304.16 | 13.00 | 15.287 | 15.909 | 0.961 | -1 +1 -1 +1 +1 -1 -1 -1
2770386 | 2026-11-11 18:48:41 | 28218.25 | 28218.25 | 28207.00 | 28207.00 | 23 | 28219.06 | 28228.03 | 28237.07 | 28303.77 | 11.25 | 14.999 | 15.903 | 0.943 | -1 +1 -1 +1 -1 -1 -1 -1
2770387 | 2026-11-11 18:49:14 | 28207.00 | 28231.25 | 28207.00 | 28231.25 | -20 | 28219.08 | 28228.10 | 28237.01 | 28303.48 | 24.25 | 15.660 | 15.913 | 0.984 | -1 +1 +1 +1 -1 +1 -1 +1
2770388 | 2026-11-11 18:49:27 | 28231.25 | 28231.25 | 28219.75 | 28219.75 | 12 | 28219.10 | 28227.93 | 28236.84 | 28303.15 | 11.50 | 15.363 | 15.908 | 0.966 | -1 +1 +1 +1 -1 +1 -1 +1
2770389 | 2026-11-11 18:49:47 | 28219.75 | 28228.00 | 28219.75 | 28228.00 | -40 | 28219.13 | 28227.93 | 28236.75 | 28302.85 | 8.25 | 14.854 | 15.898 | 0.934 | -1 +1 +1 +1 +1 +1 -1 +1
2770390 | 2026-11-11 18:50:02 | 28228.00 | 28228.00 | 28204.75 | 28204.75 | -57 | 28219.08 | 28227.48 | 28236.43 | 28302.46 | 23.25 | 15.454 | 15.907 | 0.972 | -1 +1 +1 +1 +1 -1 -1 -1
2770391 | 2026-11-11 18:50:10 | 28204.75 | 28225.00 | 28204.75 | 28225.00 | -6 | 28219.08 | 28227.43 | 28236.32 | 28302.15 | 20.25 | 15.797 | 15.913 | 0.993 | -1 +1 +1 +1 +1 +1 -1 +1
2770392 | 2026-11-11 18:50:36 | 28225.00 | 28225.00 | 28213.50 | 28213.50 | 15 | 28219.07 | 28227.15 | 28236.09 | 28301.79 | 11.50 | 15.490 | 15.907 | 0.974 | -1 +1 +1 +1 +1 -1 -1 -1
2770393 | 2026-11-11 18:50:45 | 28213.50 | 28232.00 | 28213.50 | 28232.00 | 16 | 28219.09 | 28227.25 | 28236.05 | 28301.52 | 18.50 | 15.705 | 15.911 | 0.987 | -1 +1 +1 +1 +1 +1 -1 +1
2770394 | 2026-11-11 18:51:00 | 28232.00 | 28232.00 | 28215.25 | 28215.25 | 8 | 28219.09 | 28227.01 | 28235.84 | 28301.17 | 16.75 | 15.779 | 15.912 | 0.992 | -1 +1 +1 +1 +1 +1 -1 -1
2770395 | 2026-11-11 18:51:12 | 28215.25 | 28226.50 | 28215.25 | 28226.50 | -2 | 28219.09 | 28227.00 | 28235.75 | 28300.87 | 11.25 | 15.456 | 15.906 | 0.972 | -1 +1 +1 +1 +1 +1 -1 +1
2770396 | 2026-11-11 18:51:26 | 28226.50 | 28226.50 | 28208.00 | 28208.00 | -39 | 28219.08 | 28226.62 | 28235.47 | 28300.50 | 18.50 | 15.673 | 15.909 | 0.985 | -1 +1 +1 +1 +1 -1 -1 -1
2770397 | 2026-11-11 18:52:08 | 28208.00 | 28221.25 | 28208.00 | 28221.25 | 11 | 28219.07 | 28226.52 | 28235.33 | 28300.19 | 13.25 | 15.500 | 15.906 | 0.975 | -1 +1 +1 +1 -1 -1 -1 +1
2770398 | 2026-11-11 18:52:24 | 28221.25 | 28221.25 | 28209.00 | 28209.00 | -24 | 28219.05 | 28226.17 | 28235.07 | 28299.82 | 12.25 | 15.268 | 15.901 | 0.960 | -1 +1 +1 +1 -1 -1 -1 -1
2770399 | 2026-11-11 18:52:56 | 28209.00 | 28228.00 | 28209.00 | 28228.00 | -13 | 28219.06 | 28226.21 | 28235.00 | 28299.53 | 19.00 | 15.535 | 15.905 | 0.977 | -1 +1 +1 +1 -1 -1 -1 +1
2770400 | 2026-11-11 18:53:46 | 28228.00 | 28228.00 | 28215.00 | 28215.00 | 49 | 28219.07 | 28225.98 | 28234.80 | 28299.20 | 13.00 | 15.354 | 15.901 | 0.966 | -1 +1 +1 +1 -1 -1 -1 -1
2770401 | 2026-11-11 18:53:55 | 28215.00 | 28245.75 | 28215.00 | 28245.75 | 69 | 28219.16 | 28226.38 | 28234.91 | 28298.98 | 30.75 | 16.453 | 15.920 | 1.034 | -1 +1 +1 +1 +1 +1 +1 +1
2770402 | 2026-11-11 18:54:07 | 28245.75 | 28245.75 | 28227.00 | 28227.00 | -39 | 28219.21 | 28226.39 | 28234.83 | 28298.70 | 18.75 | 16.617 | 15.923 | 1.044 | -1 +1 +1 +1 +1 +1 -1 +1
2770403 | 2026-11-11 18:54:12 | 28227.00 | 28234.75 | 28227.00 | 28234.75 | -7 | 28219.22 | 28226.55 | 28234.83 | 28298.44 | 7.75 | 15.984 | 15.913 | 1.004 | -1 +1 +1 +1 +1 +1 +1 +1
2770404 | 2026-11-11 18:54:17 | 28234.75 | 28234.75 | 28222.50 | 28222.50 | 20 | 28219.24 | 28226.47 | 28234.71 | 28298.14 | 12.25 | 15.717 | 15.909 | 0.988 | -1 +1 +1 +1 +1 +1 -1 -1
2770405 | 2026-11-11 18:54:33 | 28222.50 | 28237.25 | 28222.50 | 28237.25 | 6 | 28219.26 | 28226.69 | 28234.73 | 28297.90 | 14.75 | 15.648 | 15.907 | 0.984 | -1 +1 +1 +1 +1 +1 +1 +1
2770406 | 2026-11-11 18:55:26 | 28237.25 | 28237.25 | 28208.75 | 28208.75 | -60 | 28219.25 | 28226.33 | 28234.47 | 28297.54 | 28.50 | 16.566 | 15.923 | 1.040 | -1 +1 -1 +1 +1 -1 -1 -1
2770407 | 2026-11-11 18:55:45 | 28208.75 | 28224.00 | 28208.75 | 28224.00 | 10 | 28219.25 | 28226.28 | 28234.37 | 28297.25 | 15.25 | 16.472 | 15.922 | 1.035 | -1 +1 -1 +1 +1 -1 -1 +1
2770408 | 2026-11-11 18:56:23 | 28224.00 | 28224.00 | 28209.75 | 28209.75 | -2 | 28219.23 | 28225.96 | 28234.13 | 28296.90 | 14.25 | 16.313 | 15.920 | 1.025 | -1 -1 -1 +1 -1 -1 -1 -1
2770409 | 2026-11-11 18:56:52 | 28209.75 | 28221.00 | 28209.75 | 28221.00 | 13 | 28219.23 | 28225.86 | 28233.99 | 28296.59 | 11.25 | 15.952 | 15.914 | 1.002 | -1 -1 -1 +1 -1 -1 -1 -1
2770410 | 2026-11-11 18:58:11 | 28221.00 | 28221.00 | 28201.50 | 28201.50 | -30 | 28219.16 | 28225.38 | 28233.67 | 28296.21 | 19.50 | 16.205 | 15.919 | 1.018 | -1 -1 -1 +1 -1 -1 -1 -1
2770411 | 2026-11-11 18:58:20 | 28201.50 | 28209.75 | 28201.50 | 28209.75 | -8 | 28219.15 | 28225.07 | 28233.43 | 28295.87 | 8.25 | 15.637 | 15.909 | 0.983 | -1 -1 -1 +1 -1 -1 -1 -1
```

## EX-PACKS CODE-LEVEL DEFINITIONS (added 2026-12-01 by EX-PACKS under LEAD; directive autopilot/DIRECTIVE_20261201_0318Z.md; research only)
Everything below is copied from or verified by running the module source (code/hf/ko_pack2.py regenerates it; the older sections above are unchanged). Josh's rule: code exactly as tested.
Index for this pack's cell (dchg_10 / trig_levels_stack reject {k 2, cw 0.5} INVERSE / EMA500 + vr800_1 + Supertrend / c_t12_s60_cd1): item 5 (stack, INVERSE), item 3 (Supertrend), item 7 (dchg_10 theta), items 8-9, item 10. Items 1, 2, 4, 6 belong to the other packs.
Where the code answers differently from the relay's assumption or from the older text of this pack:
1. The stack trigger runs the PLAIN variant 'reject' (not 'reject_native'): u is the fixed constant 5.0 points, so cw = 0.5 is 2.5 points, the representative window is 20 points around the previous close and the touch tolerance is 2.5 points (hard-coded tol 0.5 x u). The code has 7 line families (fib, swing, pivot, vwap, profile, prior, sd) - the docstring's 'round' family does not exist in the code. The stack centre = mean of the representatives within 2.5 points of the anchor family's representative (anchor = family with the most neighbours, ties -> first in that order); stack needs >= 2 families including the anchor. Level lines are the 1-minute line store read at T0 = previous bar's close time.
2. INVERSE = the signal side is flipped and NOTHING else (same bar, same known_ts, same eligibility); the filters (EMA500, vr, Supertrend), entry and bracket then all apply to the flipped side. Confirmed in hf_stack.base_signals (`(tag+'_INV', bi, -sd)`) and in how `word` is chosen with the flipped sd.
3. Supertrend ATR is the SMA-seeded Wilder rma (NaN for bars 0-8, first state at bar 9); the vr filter ATRs are the first-TR-seeded ewm. Basis hl2; first valid bar direction +1 if close >= hl2; flip = strict close vs the same-bar updated band; state on a flip bar = new direction.
4. dchg_10: theta = max(2, round(10 * s_rng)) ticks (30 ticks = 7.5 pt on 11-11, 31 on 11-12, 32 on 11-13); no partial bar is ever emitted (part is always 0) - the open leg is dropped at a session/contract change.

Caveats on the scale inputs (verified 2026-12-01, apply to every bar row below):
- The scales come from /mnt/l2/l2vast/_bars/stats_day.parquet (th_bars/stats.py). `rng` there = max over (UTC day file, contract) of (high - low)/4 in points, computed PER UTC DAY FILE and then maximised, so a trading date that straddles two files gets the LARGER PIECE, not the full-date range (td 20261113 stored 897.75, full-date range from the raw trades 912.5; td 20261112 638.5 = full). The stored bars were built with the stored stats_day values: use the stored numbers, do not recompute from raw trades.
- stats_day has NO rows for 20261102-20261104 (no trade day files exist for them; 11-05 follows 10-30), so 'prior 20 dates' means prior 20 ROWS of stats_day, not 20 calendar trading days.
- The scale is per trading date td (sess_id // 10 = ET + 6 h date), identical for every session of that date; it is looked up with np.searchsorted(stats td, bar td) = the row of the same date, whose trailing window uses only EARLIER rows (the date's own volume/range are not in its scale).

### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 3, row dchg_10, 2777281 bars, row first bar 2023-04-02 18:00:00 ET, last bar 2026-11-13 16:59:58 ET; base LAD_levels_stack_reject_96666_both_INV; filter set ema500+vr800_1+B_supertrend; mask 8456)
- last PASS signal bar of this run = 2770411 (2026-11-11 18:58:20 ET); base signals in eligible Asia bars 20236, pass 2752 (same counts as the pack above if equal to the Counts line)
#### Item 5: trig_levels_stack, variant reject, {k 2, cw 0.5} as coded; INVERSE
- th_grid/trig_levels_stack.py is a shim to th_grid/triggers_d/lv_stack.py. Module docstring (verbatim): "W-GRIDD levels: LEVEL STACK (confluence of independent level TYPES) as its own trigger. Families: fib (15m leg + prior-day fib), swing (15m/60m swing + equal highs/lows), pivot (daily floor/Camarilla), vwap (session/RTH/London VWAP and bands), round (100/250), profile (POC/VA/HVN/LVN), prior-day/week levels, supply-demand proximal (15m). At each bar: the nearest line of each family to the previous close (within 4u) is its representative; the stack = the largest group of families whose representatives lie within cw x u of each other; centre = group mean. Variants: reject (touch-and-reject at a stack with >= k families; params k, cw) and break (close beyond the centre by hold n=1). Entry at the close of the signal bar." NOTE the docstring lists 'round' but the FAM dict in the code has NO round family (7 families: fib, swing, pivot, vwap, profile, prior, sd); the code is what runs. Code (verbatim):
```
# triggers_d/lv_stack.py (FAM, reps, center, _ev, signal_fn) verbatim
DEFAULTS=dict(variant='reject',k=2,cw=1.0)
FAM={'fib':['FIB15_R382','FIB15_R500','FIB15_R618','FIB15_R650','FIB15_R786','FIBR_PD_DN382','FIBR_PD_DN500','FIBR_PD_DN618','FIBR_PD_UP382','FIBR_PD_UP618'],
     'swing':['SW15_H','SW15_L','SW15_EQH','SW15_EQL','SW60_H','SW60_L','SW60_EQH','SW60_EQL','CLH','CLL'],
     'pivot':['PIV_D_P','PIV_D_R1','PIV_D_S1','PIV_D_R2','PIV_D_S2','CAM_D_H3','CAM_D_L3','CAM_D_H4','CAM_D_L4','PIV_W_P','PIV_W_R1','PIV_W_S1'],
     'vwap':['VWAP0__V','RVWAP0__V','LVWAP0__V','VWAP1__U','VWAP1__D','RVWAP1__U','RVWAP1__D','LVWAP1__U','LVWAP1__D'],
     'profile':['PRF1__POC','PRF1__VAH','PRF1__VAL','PRF1__HVN1','PRF1__LVN1','PRF5__POC','PRF5__VAH','PRF5__VAL'],
     'prior':['PD_RTH__H','PD_RTH__L','PD_FULL__H','PD_FULL__L','ON__H','ON__L','PWK__H','PWK__L','PD_C__C'],
     'sd':['SD15_F2D15_D_PX','SD15_F2D15_S_PX','SD60_F2D15_D_PX','SD60_F2D15_S_PX']}
GRID={}
for nat in ('','_native'):
    GRID['reject'+nat]=[dict(k=k,cw=cw) for k in (2,3,4) for cw in (0.5,1.0,2.0)]
    GRID['break'+nat]=[dict(k=k,cw=cw) for k in (2,3,4) for cw in (0.5,1.0,2.0)]
GRID_AXES=('k','cw')
def reps(b,u):
    key=('STK',len(b['c']),int(b['t_close'][0]),int(b['t_close'][-1]),float(np.sum(b['c'][:64])),float(np.nansum(u[:2000])))
    def f():
        pc=np.r_[np.nan,b['c'][:-1]]; R=[]
        for fam,names in FAM.items():
            best=np.full(len(pc),np.nan); bd=np.full(len(pc),np.inf)
            for nm in names:
                if not FC.have(nm): continue
                L=FC.line_at(b,nm); d=np.abs(L-pc); m=np.isfinite(d)&(d<bd); best[m]=L[m]; bd[m]=d[m]
            R.append(np.where(bd<4*u,best,np.nan))
        return np.vstack(R)
    return FC._load(key,f)
def center(b,u,k,cw):
    R=reps(b,u); nf,n=R.shape; cnt=np.zeros((nf,n)); 
    for i in range(nf):
        for j in range(nf):
            cnt[i]+=np.isfinite(R[i])&np.isfinite(R[j])&(np.abs(R[i]-R[j])<=cw*u)
    best=np.argmax(cnt,0); bc=cnt[best,np.arange(n)]
    cen=np.full(n,np.nan)
    for i in range(nf):
        m=(best==i)&(bc>=k)
        if m.any():
            grp=[R[j][m] for j in range(nf) if True]; sel=np.vstack(grp); ok=np.isfinite(sel)&(np.abs(sel-R[i][m][None,:])<=cw*u[m][None,:] if hasattr(u,'__len__') else True)
            cen[m]=np.where(ok,sel,0).sum(0)/np.maximum(ok.sum(0),1)
    return cen
def _ev(bars,p):
    b=iface.as_arrays(bars); nat=p['variant'].endswith('_native'); base=p['variant'].replace('_native','')
    u=FC.unit(b) if nat else np.full(len(b['c']),LB.U0)
    cen=center(b,u,p['k'],p['cw']); b['_cen']=cen; lg,sh=FC.level_events(b,cen,u,'reject' if base=='reject' else 'break',dict(tol=0.5,conf='close',n=1,k=0.0)); return b,lg,sh
def signal_fn(bars,p):
    b,lg,sh=_ev(bars,p); return FC.events_to_frame(b,lg,sh,fired=b['_cen'])
```
```
# fd_common.py decision_s, line_index, line_at, edge, shift, level_events, events_to_frame (verbatim)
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
def events_to_frame(b,lg,sh,fired=None,leg=None):
    """combine long / short masks into the iface frame; a bar with both is dropped."""
    from th_swap import iface
    both=lg&sh; lg=lg&~both; sh=sh&~both
    idx=np.flatnonzero(lg|sh); side=np.where(lg[idx],1,-1)
    out=iface.out_frame(side,idx,b['t_close'])
    for k,v in exit_columns(b,idx,side,fired=fired,leg=leg).items(): out[k]=v
    return out
U0=5.0
```
- Variant 'reject' is the PLAIN variant (not '_native'): u = np.full(n, LB.U0) = 5.0 POINTS fixed for every bar (the bar-native unit fd_common.unit is NOT used). So cw = 0.5 means 0.5*5 = 2.5 POINTS (10 ticks) cluster width, the representative window is 4u = 20 POINTS around the previous close, and the touch tolerance is tol*u = 0.5*5 = 2.5 points (tol = 0.5 is hard-coded in _ev, conf = 'close', k=0, n=1 are hard-coded and unused for reject).
- Level set: 7 families (names in FAM above; every name is a 1-minute line from the same store; 61 line names). For bar j the line value is read at T0_j (decision_s: previous bar's t_close, no t_open in the row; last store minute <= T0, stale limit 120 s). Family representative = the family's line CLOSEST to the PREVIOUS CLOSE pc_j if within 4u = 20 pts (else NaN). Stack: for each family i, count of families j (including itself) with both reps finite and |R_i - R_j| <= cw*u = 2.5 pts; best = argmax over families (ties -> first family in the order fib, swing, pivot, vwap, profile, prior, sd); stack exists if count >= k = 2; centre = mean of the representatives within 2.5 pts of the ANCHOR family's representative (anchor included). Then the ordinary 'reject' event on the single line `cen`:
  SHORT event: prev close < cen and high >= cen - tol (tol 2.5 pts) and close < cen (price approached or pierced the stack from below and closed back below); LONG event: prev close > cen and low <= cen + tol and close > cen; each passed through edge() (first bar of a run of True). A bar with both is dropped. Side as emitted by the module: touch from below -> SHORT (resistance), touch from above -> LONG (support).
- INVERSE (code): in hf_stack.base_signals the LAD branch appends `(tag + '_WITH', bi, sd)` and `(tag + '_INV', bi, -sd)`: the ONLY difference is the side sign (same bar index, same known_ts, same eligibility). Everything downstream then uses the FLIPPED side: the filter word is chosen as `np.where(sd == 1, WL[bi], WS[bi])` with the flipped sd (so a rejection-from-below signal, originally short, becomes a LONG that needs close > EMA500, vr<=1.0, Supertrend state +1), the entry, stop and target are on the flipped side (long entered at the first print >= known_ts + 1 s + slip, stop 60 pts below, target 12 pts above). Nothing else is changed (no change of level, band, bracket geometry or timing). Confirmed: INVERSE = side flipped only; the relay's assumption is right.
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
- ATR: variant 'plain' -> trend_common.vol -> ind.atr(h,l,c,10) = ind.rma(tr, 10): TR with pc_0 = c_0; Wilder smoothing SEEDED WITH THE SMA OF THE FIRST 10 TRs at index 9 (NaN for bars 0-8), then y_i = (y_(i-1)*9 + TR_i)/10. Basis hl2 = (h+l)/2 of the bar. bu = hl2 + 3.0*ATR, bl = hl2 - 3.0*ATR. First valid bar (index 9): fu = bu, fl = bl, direction +1 if close >= hl2 else -1. Later: fu = bu if (bu < fu_prev or c_(i-1) > fu_prev) else fu_prev; fl = bl if (bl > fl_prev or c_(i-1) < fl_prev) else fl_prev; flip: +1 and c_i < fl -> -1; -1 and c_i > fu -> +1 (strict, close vs the updated band of the same bar); line = fl when +1 else fu. State = direction after bar i (the flip bar already carries the new direction); 0 only for bars 0-8. Continuous over the whole row, no session reset. B_supertrend bit: state_i == +1 for a long (flipped side), -1 for a short.
- Warm-up check (supertrend run only on K bars before the 60-bar window): K=100: all 60 states equal full-row = True; K=300: all 60 states equal full-row = True; K=1000: all 60 states equal full-row = True; K=3000: all 60 states equal full-row = True; K=10000: all 60 states equal full-row = True; K=30000: all 60 states equal full-row = True.
#### Item 7: dchg_10 builder as coded
```
# th_bars/kernels.py k_dchg and the dchg lines of build_month (verbatim)
@njit(cache=True)
def k_dchg(ts,px,sz,side,iid,key,theta,cap):
    """directional-change legs (also Kagi segments / zigzag swings): bar = leg from the previous extreme to the new extreme; known at the print that confirms the reversal by theta ticks. (c-o)-> leg size, leg size - theta = overshoot."""
    nn=len(ts); out=np.zeros((cap,NC),np.int64); nb=0; bidx=0
    started=False; d=0; ext=0; st=0; vol=0;n=0;dlt=0;t0=0; hi=0; lo=0; ehi=0; elo=0; te=0
    for i in range(nn):
        if i>0 and (key[i]!=key[i-1] or iid[i]!=iid[i-1]): started=False; bidx=0
        p=px[i]
        if not started:
            started=True; d=0; ehi=p; elo=p; st=p; vol=0;n=0;dlt=0;t0=ts[i]; te=ts[i]
        vol+=sz[i];n+=1;dlt+=side[i]*sz[i]
        th=theta[i]
        if d==0:
            if p>ehi: ehi=p
            if p<elo: elo=p
            if p-elo>=th: d=1; st=elo; ext=p; te=ts[i]   # up leg started from low
            elif ehi-p>=th: d=-1; st=ehi; ext=p; te=ts[i]
        elif d==1:
            if p>ext: ext=p; te=ts[i]
            elif ext-p>=th:
                _emit(out,nb,key[i],bidx,st,ext,st,ext,vol,n,dlt,t0,te,ts[i],iid[i],0); nb+=1; bidx+=1
                st=ext; d=-1; ext=p; vol=0;n=0;dlt=0;t0=ts[i]; te=ts[i]
        else:
            if p<ext: ext=p; te=ts[i]
            elif p-ext>=th:
                _emit(out,nb,key[i],bidx,st,st,ext,ext,vol,n,dlt,t0,te,ts[i],iid[i],0); nb+=1; bidx+=1
                st=ext; d=1; ext=p; vol=0;n=0;dlt=0;t0=ts[i]; te=ts[i]
    return out[:nb]
# build():
        ix=np.searchsorted(ts,out[:,11],side='right'); ixc=np.minimum(ix,len(ts)-1)
    key=td*10+code; sc=scales(); ix=np.searchsorted(sc['td'],td); ix=np.minimum(ix,len(sc['td'])-1)
    R8=[10,14,20,28,40,56,80,112]
    rs=lambda p: np.maximum(2,np.round(p*S['rng'])).astype(np.int64)
        for p in R8: save(f'dchg_{p}',k_dchg(ts,px,sz,side,iid,key,rs(p),cap))
```
- theta = max(2, round(10 * s_rng)) TICKS (numpy round-half-to-even), same s_rng per trading date as wrenko (table below); minimum 2 ticks. Mechanics: running extreme `ext` and leg start `st`; until a direction exists (d == 0) the first move of >= theta ticks off the running low (up) or high (down) sets the direction; then in an up leg ext = highest print, and the bar CLOSES (is emitted) at the first print with ext - p >= theta (a pullback of theta ticks from the extreme); bar o = st (the previous extreme), c = h = ext, l = st (up leg) - for a down leg o = h = st, l = c = ext; known_ts = ts of the confirming print (t1), t0/te kept; vol/n/dlt = everything since the previous confirmation. The next leg starts at ext with the confirming print as its first extreme candidate. Session (sess_id) or contract (iid) change: `started = False; bidx = 0` - the open leg is DROPPED (no part=1 bar), the next session starts fresh with d = 0. Because of the 'o = previous extreme' construction, consecutive bars share an endpoint and every bar has |c - o| >= theta ticks (observed min = theta).
```
td | trailing-median daily rng (pts) | s_rng | trailing-median daily trade prints | s_ntr | wrenko_10 brick B = max(2, round(10*s_rng)) ticks | 10*s_rng | tick_300 threshold 300*s_ntr | prints per tick_300 bar = ceil(threshold)
20261111 | 583.625 | 3.047650 | 507837.0 | 1.360877 | 30 | 30.4765 | 408.2630 | 409
20261112 | 593.125 | 3.097258 | 507837.0 | 1.360877 | 31 | 30.9726 | 408.2630 | 409
20261113 | 615.875 | 3.216057 | 515820.0 | 1.382269 | 32 | 32.1606 | 414.6807 | 415
```
- reference constants R0: rng R0 = 191.5 pts, n R0 = 373169 prints = median of the first 60 trading dates in stats_day.parquet (td 20230403..20230623); s_x(td) = median(x over the PRIOR 20 stats_day rows that are > 0, needs >= 5 of them else R0) / R0.
Check against the STORED rows (/mnt/l2/l2vast/_bars/dchg_10/202611.parquet): td | bars | part=1 bars | observed
```
20261111 | 2035 | 0 | |c-o| ticks min/median 30/52 (every leg >= theta)
20261112 | 3745 | 0 | |c-o| ticks min/median 31/54 (every leg >= theta)
20261113 | 3464 | 0 | |c-o| ticks min/median 32/56 (every leg >= theta)
```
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
bar | close ts ET | prev_close | rep_fib | rep_swing | rep_pivot | rep_vwap | rep_profile | rep_prior | rep_sd | best fam | count | centre | tol=2.5 | c<cen | h>=cen-tol | SHORT_ev(from below) | c>cen | l<=cen+tol | LONG_ev | base_signal(orig side) | trade side(INV) | ema500 | atr14 | atr800 | vr800 | atr10(RMA) | hl2 | bu | bl | fu | fl | st_line | st_dir | b3 ema500(L,S) | b8 vr<=1.0(L,S) | b13 supertrend(L,S)
2770352 | 2026-11-11 18:38:23 | 28211.25 | . | 28199.00 | 28210.10 | 28221.31 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 28315.47 | 18.434 | 15.919 | 1.158 | 19.025 | 28202.50 | 28259.58 | 28145.42 | 28259.58 | 28148.54 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770353 | 2026-11-11 18:38:35 | 28193.75 | . | 28199.00 | 28210.10 | 28182.07 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 28315.11 | 19.296 | 15.938 | 1.211 | 20.173 | 28209.00 | 28269.52 | 28148.48 | 28259.58 | 28148.54 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770354 | 2026-11-11 18:38:38 | 28224.25 | . | . | 28223.00 | 28221.31 | . | . | . | pivot | 2 | 28222.16 | 2.50 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 28314.67 | 19.185 | 15.940 | 1.204 | 19.930 | 28215.38 | 28275.17 | 28155.58 | 28259.58 | 28155.58 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770355 | 2026-11-11 18:39:08 | 28206.50 | . | 28199.00 | 28210.10 | 28221.31 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28314.36 | 19.994 | 15.958 | 1.253 | 20.987 | 28221.75 | 28284.71 | 28158.79 | 28259.58 | 28158.79 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770356 | 2026-11-11 18:39:09 | 28237.00 | . | . | 28223.00 | 28221.28 | . | . | . | pivot | 2 | 28222.14 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28314.03 | 19.119 | 15.948 | 1.199 | 19.664 | 28233.12 | 28292.12 | 28174.13 | 28259.58 | 28174.13 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770357 | 2026-11-11 18:39:24 | 28229.25 | . | . | 28223.00 | 28221.28 | . | . | . | pivot | 2 | 28222.14 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28313.78 | 19.378 | 15.956 | 1.214 | 19.972 | 28240.62 | 28300.54 | 28180.71 | 28259.58 | 28180.71 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770358 | 2026-11-11 18:39:37 | 28252.00 | . | . | . | 28259.77 | . | . | . | vwap | 1 | . | 2.50 | . | . | 0 | . | . | 0 | 0 | 0 | 28313.49 | 18.726 | 15.949 | 1.174 | 19.000 | 28246.88 | 28303.88 | 28189.87 | 28259.58 | 28189.87 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770359 | 2026-11-11 18:39:40 | 28241.75 | . | . | 28223.00 | 28259.77 | . | . | . | pivot | 1 | . | 2.50 | . | . | 0 | . | . | 0 | 0 | 0 | 28313.24 | 18.014 | 15.940 | 1.130 | 17.975 | 28246.12 | 28300.05 | 28192.20 | 28259.58 | 28192.20 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770360 | 2026-11-11 18:40:01 | 28250.50 | . | . | . | 28259.77 | . | . | . | vwap | 1 | . | 2.50 | . | . | 0 | . | . | 0 | 0 | 0 | 28312.94 | 17.548 | 15.935 | 1.101 | 17.328 | 28244.75 | 28296.73 | 28192.77 | 28259.58 | 28192.77 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770361 | 2026-11-11 18:40:19 | 28239.00 | . | . | 28223.00 | 28221.64 | . | . | . | pivot | 2 | 28222.32 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28312.68 | 16.866 | 15.925 | 1.059 | 16.395 | 28243.00 | 28292.18 | 28193.82 | 28259.58 | 28193.82 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770362 | 2026-11-11 18:40:30 | 28247.00 | . | . | . | 28259.89 | . | . | . | vwap | 1 | . | 2.50 | . | . | 0 | . | . | 0 | 0 | 0 | 28312.37 | 16.501 | 15.920 | 1.037 | 15.930 | 28241.12 | 28288.92 | 28193.33 | 28259.58 | 28193.82 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770363 | 2026-11-11 18:40:35 | 28235.25 | . | . | 28223.00 | 28221.64 | . | . | . | pivot | 2 | 28222.32 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28312.10 | 15.929 | 15.910 | 1.001 | 15.187 | 28239.50 | 28285.06 | 28193.94 | 28259.58 | 28193.94 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770364 | 2026-11-11 18:41:08 | 28243.75 | . | . | . | 28259.89 | . | . | . | vwap | 1 | . | 2.50 | . | . | 0 | . | . | 0 | 0 | 0 | 28311.71 | 16.792 | 15.925 | 1.054 | 16.469 | 28229.75 | 28279.16 | 28180.34 | 28259.58 | 28193.94 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770365 | 2026-11-11 18:41:28 | 28215.75 | . | 28199.00 | 28210.10 | 28221.73 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28311.42 | 17.182 | 15.933 | 1.078 | 17.047 | 28226.88 | 28278.02 | 28175.73 | 28259.58 | 28193.94 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770366 | 2026-11-11 18:41:50 | 28238.00 | . | . | 28223.00 | 28221.73 | . | . | . | pivot | 2 | 28222.36 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28311.08 | 16.811 | 15.928 | 1.055 | 16.542 | 28232.00 | 28281.63 | 28182.37 | 28259.58 | 28193.94 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770367 | 2026-11-11 18:42:03 | 28226.00 | . | . | 28223.00 | 28221.73 | . | . | . | pivot | 2 | 28222.36 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28310.80 | 16.664 | 15.927 | 1.046 | 16.363 | 28233.38 | 28282.46 | 28184.29 | 28259.58 | 28193.94 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770368 | 2026-11-11 18:42:11 | 28240.75 | . | . | 28223.00 | 28221.81 | . | . | . | pivot | 2 | 28222.41 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28310.46 | 16.527 | 15.925 | 1.038 | 16.202 | 28233.38 | 28281.98 | 28184.77 | 28259.58 | 28193.94 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770369 | 2026-11-11 18:42:21 | 28226.00 | . | . | 28223.00 | 28221.81 | . | . | . | pivot | 2 | 28222.41 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28310.18 | 16.472 | 15.925 | 1.034 | 16.156 | 28233.88 | 28282.34 | 28185.41 | 28259.58 | 28193.94 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770370 | 2026-11-11 18:44:05 | 28241.75 | . | . | 28223.00 | 28259.70 | . | . | . | pivot | 1 | . | 2.50 | . | . | 0 | . | . | 0 | 0 | 0 | 28309.78 | 17.599 | 15.946 | 1.104 | 17.766 | 28225.62 | 28278.92 | 28172.33 | 28259.58 | 28193.94 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770371 | 2026-11-11 18:44:10 | 28209.50 | . | 28199.00 | 28210.10 | 28221.89 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28309.42 | 17.020 | 15.938 | 1.068 | 16.939 | 28214.25 | 28265.07 | 28163.43 | 28259.58 | 28193.94 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770372 | 2026-11-11 18:44:31 | 28219.00 | . | . | 28223.00 | 28221.89 | . | . | . | pivot | 2 | 28222.44 | 2.50 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 28308.98 | 17.162 | 15.941 | 1.077 | 17.145 | 28209.50 | 28260.94 | 28158.06 | 28259.58 | 28193.94 | 28259.58 | -1 | L0S1 | L0S0 | L0S1
2770373 | 2026-11-11 18:44:44 | 28200.00 | . | 28199.00 | 28210.10 | 28184.37 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 1 | 1 | 1 | -1 | 28308.58 | 16.615 | 15.933 | 1.043 | 16.381 | 28204.75 | 28253.89 | 28155.61 | 28253.89 | 28193.94 | 28253.89 | -1 | L0S1 | L0S0 | L0S1
2770374 | 2026-11-11 18:45:03 | 28209.50 | . | 28199.00 | 28210.10 | 28221.89 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 28308.16 | 15.999 | 15.923 | 1.005 | 15.543 | 28205.50 | 28252.13 | 28158.87 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L0S0 | L0S1
2770375 | 2026-11-11 18:45:06 | 28201.50 | . | 28199.00 | 28210.10 | 28184.39 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 28307.79 | 15.946 | 15.923 | 1.001 | 15.513 | 28209.12 | 28255.67 | 28162.58 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L0S0 | L0S1
2770376 | 2026-11-11 18:45:07 | 28216.75 | . | 28199.00 | 28223.00 | 28221.71 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28307.40 | 15.378 | 15.913 | 0.966 | 14.762 | 28212.75 | 28257.04 | 28168.46 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770377 | 2026-11-11 18:45:11 | 28208.75 | . | 28199.00 | 28210.10 | 28221.71 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28307.07 | 15.494 | 15.914 | 0.974 | 14.986 | 28217.25 | 28262.21 | 28172.29 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770378 | 2026-11-11 18:45:39 | 28225.75 | . | . | 28223.00 | 28221.71 | . | . | . | pivot | 2 | 28222.36 | 2.50 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 28306.68 | 15.637 | 15.916 | 0.982 | 15.237 | 28217.00 | 28262.71 | 28171.29 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770379 | 2026-11-11 18:46:04 | 28208.25 | . | 28199.00 | 28210.10 | 28221.71 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28306.35 | 15.681 | 15.916 | 0.985 | 15.339 | 28216.38 | 28262.39 | 28170.36 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770380 | 2026-11-11 18:46:32 | 28224.50 | . | . | 28223.00 | 28221.66 | . | . | . | pivot | 2 | 28222.33 | 2.50 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 28305.94 | 16.079 | 15.923 | 1.010 | 15.930 | 28213.88 | 28261.66 | 28166.09 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L0S0 | L0S1
2770381 | 2026-11-11 18:47:03 | 28203.25 | . | 28199.00 | 28210.10 | 28221.66 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28305.60 | 16.323 | 15.928 | 1.025 | 16.287 | 28213.00 | 28261.86 | 28164.14 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L0S0 | L0S1
2770382 | 2026-11-11 18:47:06 | 28222.75 | . | . | 28223.00 | 28221.57 | . | . | . | pivot | 2 | 28222.29 | 2.50 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 28305.23 | 15.854 | 15.920 | 0.996 | 15.633 | 28217.88 | 28264.77 | 28170.98 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770383 | 2026-11-11 18:47:32 | 28213.00 | . | 28199.00 | 28210.10 | 28221.57 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28304.90 | 15.364 | 15.911 | 0.966 | 14.970 | 28217.50 | 28262.41 | 28172.59 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770384 | 2026-11-11 18:47:35 | 28222.00 | . | . | 28223.00 | 28221.57 | . | . | . | pivot | 2 | 28222.29 | 2.50 | 1 | 1 | 1 | 0 | 1 | 0 | -1 | 1 | 28304.50 | 15.463 | 15.912 | 0.972 | 15.148 | 28213.62 | 28259.07 | 28168.18 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770385 | 2026-11-11 18:48:21 | 28205.25 | . | 28199.00 | 28210.10 | 28221.57 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28304.16 | 15.287 | 15.909 | 0.961 | 14.933 | 28211.75 | 28256.55 | 28166.95 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770386 | 2026-11-11 18:48:41 | 28218.25 | . | 28199.00 | 28223.00 | 28221.53 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28303.77 | 14.999 | 15.903 | 0.943 | 14.565 | 28212.62 | 28256.32 | 28168.93 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770387 | 2026-11-11 18:49:14 | 28207.00 | . | 28199.00 | 28210.10 | 28221.53 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28303.48 | 15.660 | 15.913 | 0.984 | 15.533 | 28219.12 | 28265.72 | 28172.53 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770388 | 2026-11-11 18:49:27 | 28231.25 | . | . | 28223.00 | 28221.50 | . | . | . | pivot | 2 | 28222.25 | 2.50 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 28303.15 | 15.363 | 15.908 | 0.966 | 15.130 | 28225.50 | 28270.89 | 28180.11 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770389 | 2026-11-11 18:49:47 | 28219.75 | . | . | 28223.00 | 28221.50 | . | . | . | pivot | 2 | 28222.25 | 2.50 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 28302.85 | 14.854 | 15.898 | 0.934 | 14.442 | 28223.88 | 28267.20 | 28180.55 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770390 | 2026-11-11 18:50:02 | 28228.00 | . | . | 28223.00 | 28221.50 | . | . | . | pivot | 2 | 28222.25 | 2.50 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 28302.46 | 15.454 | 15.907 | 0.972 | 15.323 | 28216.38 | 28262.34 | 28170.41 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770391 | 2026-11-11 18:50:10 | 28204.75 | . | 28199.00 | 28210.10 | 28221.40 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28302.15 | 15.797 | 15.913 | 0.993 | 15.815 | 28214.88 | 28262.32 | 28167.43 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770392 | 2026-11-11 18:50:36 | 28225.00 | . | . | 28223.00 | 28221.40 | . | . | . | pivot | 2 | 28222.20 | 2.50 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 28301.79 | 15.490 | 15.907 | 0.974 | 15.384 | 28219.25 | 28265.40 | 28173.10 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770393 | 2026-11-11 18:50:45 | 28213.50 | . | 28199.00 | 28210.10 | 28221.40 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28301.52 | 15.705 | 15.911 | 0.987 | 15.696 | 28222.75 | 28269.84 | 28175.66 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770394 | 2026-11-11 18:51:00 | 28232.00 | . | . | 28223.00 | 28221.40 | . | . | . | pivot | 2 | 28222.20 | 2.50 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 28301.17 | 15.779 | 15.912 | 0.992 | 15.801 | 28223.62 | 28271.03 | 28176.22 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770395 | 2026-11-11 18:51:12 | 28215.25 | . | 28199.00 | 28210.10 | 28221.38 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28300.87 | 15.456 | 15.906 | 0.972 | 15.346 | 28220.88 | 28266.91 | 28174.84 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770396 | 2026-11-11 18:51:26 | 28226.50 | . | . | 28223.00 | 28221.38 | . | . | . | pivot | 2 | 28222.19 | 2.50 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 28300.50 | 15.673 | 15.909 | 0.985 | 15.661 | 28217.25 | 28264.23 | 28170.27 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770397 | 2026-11-11 18:52:08 | 28208.00 | . | 28199.00 | 28210.10 | 28221.38 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28300.19 | 15.500 | 15.906 | 0.975 | 15.420 | 28214.62 | 28260.89 | 28168.36 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770398 | 2026-11-11 18:52:24 | 28221.25 | . | . | 28223.00 | 28221.35 | . | . | . | pivot | 2 | 28222.17 | 2.50 | 1 | 1 | 1 | 0 | 1 | 0 | -1 | 1 | 28299.82 | 15.268 | 15.901 | 0.960 | 15.103 | 28215.12 | 28260.43 | 28169.82 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770399 | 2026-11-11 18:52:56 | 28209.00 | . | 28199.00 | 28210.10 | 28221.35 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28299.53 | 15.535 | 15.905 | 0.977 | 15.493 | 28218.50 | 28264.98 | 28172.02 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770400 | 2026-11-11 18:53:46 | 28228.00 | . | . | 28223.00 | 28221.35 | . | . | . | pivot | 2 | 28222.17 | 2.50 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 28299.20 | 15.354 | 15.901 | 0.966 | 15.244 | 28221.50 | 28267.23 | 28175.77 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770401 | 2026-11-11 18:53:55 | 28215.00 | . | 28199.00 | 28210.10 | 28221.32 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28298.98 | 16.453 | 15.920 | 1.034 | 16.794 | 28230.38 | 28280.76 | 28179.99 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L0S0 | L0S1
2770402 | 2026-11-11 18:54:07 | 28245.75 | . | . | . | 28257.15 | . | . | . | vwap | 1 | . | 2.50 | . | . | 0 | . | . | 0 | 0 | 0 | 28298.70 | 16.617 | 15.923 | 1.044 | 16.990 | 28236.38 | 28287.34 | 28185.41 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L0S0 | L0S1
2770403 | 2026-11-11 18:54:12 | 28227.00 | . | . | 28223.00 | 28221.46 | . | . | . | pivot | 2 | 28222.23 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28298.44 | 15.984 | 15.913 | 1.004 | 16.066 | 28230.88 | 28279.07 | 28182.68 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L0S0 | L0S1
2770404 | 2026-11-11 18:54:17 | 28234.75 | . | . | 28223.00 | 28221.46 | . | . | . | pivot | 2 | 28222.23 | 2.50 | 0 | 1 | 0 | 1 | 1 | 1 | 1 | -1 | 28298.14 | 15.717 | 15.909 | 0.988 | 15.684 | 28228.62 | 28275.68 | 28181.57 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770405 | 2026-11-11 18:54:33 | 28222.50 | . | . | 28223.00 | 28221.46 | . | . | . | pivot | 2 | 28222.23 | 2.50 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 28297.90 | 15.648 | 15.907 | 0.984 | 15.591 | 28229.88 | 28276.65 | 28183.10 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L1S1 | L0S1
2770406 | 2026-11-11 18:55:26 | 28237.25 | . | . | 28223.00 | 28221.46 | . | . | . | pivot | 2 | 28222.23 | 2.50 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 28297.54 | 16.566 | 15.923 | 1.040 | 16.882 | 28223.00 | 28273.65 | 28172.35 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L0S0 | L0S1
2770407 | 2026-11-11 18:55:45 | 28208.75 | . | 28199.00 | 28210.10 | 28221.48 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28297.25 | 16.472 | 15.922 | 1.035 | 16.719 | 28216.38 | 28266.53 | 28166.22 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L0S0 | L0S1
2770408 | 2026-11-11 18:56:23 | 28224.00 | . | . | 28223.00 | 28221.48 | . | . | . | pivot | 2 | 28222.24 | 2.50 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 28296.90 | 16.313 | 15.920 | 1.025 | 16.472 | 28216.88 | 28266.29 | 28167.46 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L0S0 | L0S1
2770409 | 2026-11-11 18:56:52 | 28209.75 | . | 28199.00 | 28210.10 | 28221.45 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 28296.59 | 15.952 | 15.914 | 1.002 | 15.950 | 28215.38 | 28263.22 | 28167.53 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L0S0 | L0S1
2770410 | 2026-11-11 18:58:11 | 28221.00 | . | . | 28223.00 | 28221.45 | . | . | . | pivot | 2 | 28222.22 | 2.50 | 1 | 1 | 1 | 0 | 1 | 0 | -1 | 1 | 28296.21 | 16.205 | 15.919 | 1.018 | 16.305 | 28211.25 | 28260.16 | 28162.34 | 28252.13 | 28193.94 | 28252.13 | -1 | L0S1 | L0S0 | L0S1
2770411 | 2026-11-11 18:58:20 | 28201.50 | . | 28199.00 | 28210.10 | 28186.22 | . | 28199.00 | . | swing | 2 | 28199.00 | 2.50 | 0 | 1 | 0 | 1 | 1 | 1 | 1 | -1 | 28295.87 | 15.637 | 15.909 | 0.983 | 15.499 | 28205.62 | 28252.12 | 28159.13 | 28252.12 | 28193.94 | 28252.12 | -1 | L0S1 | L1S1 | L0S1
```
(base_signal = side as emitted by the module (before INV); `trade side(INV)` = the flipped side the stacked run trades; b3/b8/b13 words are the ones of the whole stack for the L(ong)/S(hort) word at that bar; for a trade use the letter of the trade side. `count` is the largest group size; the centre needs count >= 2.)

## EX-PACKS ADDENDUM 2 (03:58Z 2026-12-01): range scale rule and line-store check (answers to DIRECTIVE_20261201_0358Z items 2-3; full text and tables in autopilot/KO_SCALE_AND_PRINT_COUNT.md)
- stored stats_day.rng = (max px - min px)/4 in POINTS of the LARGER UTC-day-file piece per (file, contract) (a trading date straddles two UTC files; the pre-00:00-UTC piece, first 1-2 h of Asia, is usually the smaller); it is <= the full trading-date range (equal on 6 of 10 dates 10-28..11-13, 0.76 at worst, 11-06). s_rng = median(prior 20 stored rows)/191.5; brick/theta ticks = max(2, round(10*s_rng)) = 30, 31, 32 on 11-11, 11-12, 11-13 (35 ticks on 11-13 if the full-range rule were used).
- The live 5.0927 (= median daily range 975 pts) cannot be reproduced on identical dates: the same 20-row median is 616 (stored rule) or 661 (full rule) to 11-13; the store has no NQ data after 11-13. Compare NT daily high-low for 11-05..11-13 with the 'full' column in the page to settle basis vs dates.
- The VWAP +-1/+-2 sd lines of this pack (18:00 ET anchor, 1-minute typical price x volume, read at T0 = floor of the previous bar's known time, index = last minute start <= T0) come from the same fd_levels.py build and the same read rule as the VWAP0 line that live book L9c2622b0 reads; L9c2622b0 does not read the sd lines, so the relay adds sd from the same cumulative sums.

## EX-PACKS ADDENDUM 3 (05:04Z): the stored scale table was FROZEN 2025-11-07..2026-04-30 (no stats_day rows for 122 trade dates; every bar of those dates used the 2025-11-06 scale: wrenko_10 / dchg_10 = 19 ticks for six months, 26 ticks end of May 2026, 30-32 ticks in Nov). P1 and the start of P0/end of P2 of this pack were measured on frozen-size bars; see autopilot/KO_SCALE_AND_PRINT_COUNT.md section D. Re-run on a repaired table before using the P1 numbers as the live expectation.
