# KO_PACK_5: BOTH19: 7-minute TIME bars, five-bar bar-delta run (both sides), no filter, wide 120 / 30, no time exit (EX-PACKS, 2026-12-01; research only, nothing on live/execution servers)

Status: CANDIDATE from the knock-out programme (KNOCKOUT_BOTH_SIDED_ASIA.md, exact-engine table row 19 of 30): chosen on P0 (2026-05-13..11-13) from the Asia ladder population, passes net > 0 and >= 60% of P0 net per session in P1 and P2, long share 35-65% in P0-P2; exact engine all five periods positive: YES; both worst NQ quarters positive: YES. Weak spot: P3 and P4 are thin on the exact engine (+$5,704 and +$13,166 on $7,122 and $6,080 drawdowns) and 24,000 of 24,439 P0 exact dollars come from shorts (exact P0 longs +439). Time-built row (no print-count dependence), trigger uses only bar volume and bar delta (sum of aggressor-signed sizes). Selected after seeing all periods; not yet a build decision. Coding order set by the relay: KO_PACK_1, KO_PACK_3, then this pack.

## Exact-engine record (set TL3_HF_BOTH19_time_m_7, 1 lot, book MF1, fee $4.84/trade; exact runs end 2026-10-30) beside the tape estimator (this page's own run, to 2026-11-13)
| period | exact net $ / max DD $ / R/DD | tape trades | tape net $ | tape max DD $ | tape R/DD | tape longs net $ | tape shorts net $ |
|---|---|---|---|---|---|---|---|
| P0 | 24,439 / 12,370 / 2.0 | 209 | 28,347 | 11,303 | 2.51 | 8,937 | 19,410 |
| P1 | 21,885 / 4,809 / 4.6 | 165 | 28,542 | 5,712 | 5.0 | 4,285 | 24,257 |
| P2 | 20,757 / 4,368 / 4.8 | 170 | 26,298 | 5,925 | 4.44 | 22,283 | 4,015 |
| P3 | 5,704 / 7,122 / 0.8 | 180 | 6,055 | 8,053 | 0.75 | 2,989 | 3,065 |
| P4 | 13,166 / 6,080 / 2.2 | 165 | 7,532 | 6,677 | 1.13 | 5,341 | 2,191 |

Exact P0 longs / shorts net $: 439 / 24,000; worst NQ quarters (net $ of the cell): Aug-Oct 2023 1,267, Jan-Mar 2025 4,975; exact/tape ratio P0, P1, P2: 0.86, 0.77, 0.79. Periods: P0 2026-05-13..11-13, P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12.

## Definitions
Cell: row `time_m_7`, base `LAD_barnative_delta_run_19764_both_WITH`, filter set `bare`, bracket `e_t120_s30_T0_cd5`.

## Bar row (W-BAR row time_m_7, builder code/th_bars/build_month.py time_bars, stored /mnt/l2/l2vast/_bars/time_m_7/<YYYYMM>.parquet, schema sess_id, bidx, o,h,l,c (ticks), vol, n, dlt, t0, t1, known_ts, iid, part, spb)
* time_m_7: 7-minute bars anchored at the first trade of each session segment, known at the bucket end; the last (truncated) bucket of a segment has part = 1 and is never a signal bar. Code in the EX-PACKS section below.

## Triggers (grid registry modules, code/th_grid/<module>.py, signal_fn(bars, params) -> (side, bar_idx, sig_ts); edge events, evaluated on bar i with bars <= i)
* base_19764: trig_barnative_delta | run | {"n": 5, "thr": 0.0} | mode both (five consecutive bars with delta/volume > 0 -> long, five with < 0 -> short).
## Filters (code/hf/hf_stack.build_words; all read AT THE SIGNAL BAR i close, causal, on the row's continuous bar series; long needs the condition true, short needs its mirror)
* none: filter set `bare` (mask 0): every base signal on an Asia, part = 0 bar passes.
## Tape-blocked signal rule and bracket (code/hf/hf_core.py walk_multi + block_acc, identical to gcore2.walk1 on 2,400 test trades)
* entry: market order stamped known_ts + 1 s, filled at the first print at/after it + measured slip (autopilot/BAR_SLIPPAGE_TABLE.csv, 2 lots, session x bar family: price rows 'rng', activity rows 'vol'); one position at a time per cell; a signal is skipped while a trade is open or within the cooldown: cd1 = no new entry on the bar in which the exit happened (entry bar index must exceed the exit bar), cd5 = 5 bars after the exit's bar; cap none.
* bracket: stop = first print at or through the stop level, exit print minus/plus 1 tick; target = first print one tick THROUGH the target level, exit at the level; T0 = no time exit, every trade flat at the session end (Asia 02:00 ET) at the last print -/+ 1 tick (bell); T<m> = time exit m minutes after the fill, first print after it.
* fee $4.84 per lot round trip (0.242 pt); points x $20.
* NOTE: in the exact engine the same events are injected through th_majorf/mf_inject (uw_inject style, native stop/target bracket, engine fills): the engine blocks while a position is open and applies its gates (taken ~60% of tape signals in the RV template).

## VECTORS (generated from the stored bar row + tape by code/hf/ko_pack.py on the tape-estimator trade list of this page's own run; the module state functions and filter bits are the ones the stacked run used)
### Trigger as coded
- module `th_grid/trig_barnative_delta.py`, `signal_fn(b, par)`, par = {"n": 5, "thr": 0.0} with variant = `run`, mode `both`, side convention of this cell: WITH (as the module emits); base tag `LAD_barnative_delta_run_19764_both_WITH`
- module docstring:
```
trig_barnative_delta.py - W-GRIDB. bar delta/volume imbalance agreeing with price, run of same-sign delta bars, price-vs-cumulative-delta divergence at an n-bar extreme (fade). Implementation: triggers_b/ (registry.py). Contract: README_TRIGGER_CONTRACT.md.
```
- row `time_m_7`: 185230 bars
### Filters (mask M = 0 binary 0b0; a signal passes iff (word & M) == M; word = WL for long, WS for short)
- state is read at the SIGNAL BAR itself (index bar_idx = the bar whose closing print revealed the signal, known_ts); no look-ahead beyond that bar; part bars: only bars with part_ok & sess_ok & session code 0 (Asia) are eligible.
### Bracket / trade control (cell `e_t120_s30_T0_cd5`)
- family e: target 120 pt, stop 30 pt, time exit 0 min (0 = none, session end 02:00 ET flat), cooldown 5 completed bars after an exit, one position at a time, 1 lot; entry = first print >= known_ts + 1 s + measured slip (hf_core walk), stop fills at the first print at/through the level, target needs a print 1 tick THROUGH (HF_TGT_OFF=1); fee $4.84 per lot.
### Counts
- signals of the base trigger in Asia eligible bars: 2192; PASS the filter mask: 2192; trades in the tape list: 1194
### Last 30 PASSING signals, then the last 30 BLOCKED signals (state of each required condition; TAKEN = a trade exists in the tape list for that bar, else cooldown / open position / session rule)
```
2026-10-20 00:11:00 bar 182229 side -1 o/h/l/c 29700.50/29702.25/29677.50/29690.50 dlt -68 vw 29703.39 ema100 29739.15 ema200 29751.97 ema500 29858.79 atr14 30.634 atr800 33.480 vr800 0.915 |  | PASS TAKEN
2026-10-20 23:43:00 bar 182425 side -1 o/h/l/c 29948.50/29954.25/29941.75/29950.75 dlt -29 vw 29939.40 ema100 29857.22 ema200 29795.79 ema500 29806.36 atr14 28.103 atr800 34.911 vr800 0.805 |  | PASS TAKEN
2026-10-21 01:14:00 bar 182438 side -1 o/h/l/c 29881.50/29889.00/29864.00/29869.00 dlt -74 vw 29935.20 ema100 29867.67 ema200 29808.93 ema500 29811.30 atr14 23.630 atr800 34.692 vr800 0.681 |  | PASS -
2026-10-21 19:45:00 bar 182591 side -1 o/h/l/c 29784.75/29795.00/29770.00/29791.00 dlt -33 vw 29846.87 ema100 29930.75 ema200 29900.15 ema500 29858.84 atr14 33.721 atr800 35.253 vr800 0.957 |  | PASS TAKEN
2026-10-22 23:50:00 bar 182826 side +1 o/h/l/c 29158.00/29184.75/29157.75/29172.25 dlt 166 vw 29131.07 ema100 29196.25 ema200 29321.95 ema500 29537.93 atr14 39.711 atr800 36.770 vr800 1.080 |  | PASS TAKEN
2026-10-26 01:42:00 bar 183042 side -1 o/h/l/c 29191.00/29206.50/29175.50/29181.75 dlt -37 vw 29154.30 ema100 29152.62 ema200 29176.67 ema500 29319.75 atr14 30.532 atr800 37.474 vr800 0.815 |  | PASS TAKEN
2026-10-27 18:21:00 bar 183379 side +1 o/h/l/c 29809.75/29825.25/29801.00/29823.25 dlt 60 vw 29807.55 ema100 29707.70 ema200 29602.19 ema500 29476.66 atr14 24.020 atr800 36.761 vr800 0.653 |  | PASS TAKEN
2026-10-27 20:27:00 bar 183397 side -1 o/h/l/c 29815.25/29846.00/29814.00/29821.25 dlt -27 vw 29827.48 ema100 29744.29 ema200 29639.48 ema500 29501.10 atr14 24.154 atr800 36.423 vr800 0.663 |  | PASS -
2026-10-28 19:45:00 bar 183591 side -1 o/h/l/c 29634.00/29637.75/29613.75/29615.75 dlt -103 vw 29681.67 ema100 29817.53 ema200 29818.56 ema500 29698.16 atr14 53.248 atr800 36.393 vr800 1.463 |  | PASS TAKEN
2026-10-28 21:44:00 bar 183608 side -1 o/h/l/c 29640.00/29646.50/29620.00/29627.50 dlt -143 vw 29687.85 ema100 29781.65 ema200 29798.99 ema500 29697.86 atr14 45.984 atr800 36.602 vr800 1.256 |  | PASS TAKEN
2026-10-29 01:42:00 bar 183642 side -1 o/h/l/c 29722.50/29735.75/29707.75/29719.50 dlt -30 vw 29644.00 ema100 29693.42 ema200 29740.75 ema500 29684.59 atr14 36.189 atr800 36.609 vr800 0.989 |  | PASS TAKEN
2026-10-29 22:19:00 bar 183813 side +1 o/h/l/c 28871.50/28888.50/28864.75/28883.25 dlt 21 vw 28980.96 ema100 29238.73 ema200 29407.08 ema500 29546.17 atr14 44.886 atr800 38.863 vr800 1.155 |  | PASS TAKEN
2026-10-30 00:32:00 bar 183832 side +1 o/h/l/c 28988.50/29017.50/28987.50/29006.00 dlt 168 vw 28964.93 ema100 29141.76 ema200 29324.57 ema500 29501.01 atr14 35.812 atr800 38.739 vr800 0.924 |  | PASS -
2026-11-05 19:17:00 bar 184040 side +1 o/h/l/c 26777.00/26877.00/26725.25/26863.25 dlt 289 vw 26616.57 ema100 27319.00 ema200 27886.32 ema500 28637.42 atr14 114.814 atr800 46.834 vr800 2.451 |  | PASS TAKEN
2026-11-05 21:02:00 bar 184055 side +1 o/h/l/c 27005.50/27011.50/26911.75/27002.75 dlt 4 vw 26769.30 ema100 27216.25 ema200 27751.90 ema500 28537.43 atr14 100.632 atr800 47.718 vr800 2.109 |  | PASS TAKEN
2026-11-05 22:26:00 bar 184067 side -1 o/h/l/c 27032.00/27048.75/26987.25/27003.00 dlt -127 vw 26838.75 ema100 27186.45 ema200 27675.55 ema500 28468.98 atr14 79.723 atr800 47.996 vr800 1.661 |  | PASS TAKEN
2026-11-05 23:08:00 bar 184073 side -1 o/h/l/c 26967.25/26977.25/26921.75/26951.25 dlt -71 vw 26849.65 ema100 27163.20 ema200 27635.10 ema500 28433.70 atr14 69.680 atr800 48.019 vr800 1.451 |  | PASS -
2026-11-06 01:49:00 bar 184096 side +1 o/h/l/c 26959.75/26987.50/26939.25/26979.75 dlt 80 vw 26871.63 ema100 27092.32 ema200 27498.88 ema500 28305.29 atr14 56.147 atr800 48.204 vr800 1.165 |  | PASS TAKEN
2026-11-08 19:38:00 bar 184243 side +1 o/h/l/c 26963.75/27010.00/26945.75/26949.75 dlt 110 vw 27026.19 ema100 27114.36 ema200 27209.44 ema500 27779.80 atr14 75.497 atr800 52.027 vr800 1.451 |  | PASS TAKEN
2026-11-08 23:08:00 bar 184273 side -1 o/h/l/c 27225.50/27242.75/27213.25/27228.25 dlt -88 vw 27092.36 ema100 27147.50 ema200 27201.96 ema500 27711.53 atr14 48.716 atr800 52.181 vr800 0.934 |  | PASS TAKEN
2026-11-09 18:14:00 bar 184431 side +1 o/h/l/c 28049.75/28070.75/28046.50/28057.00 dlt 10 vw 28060.08 ema100 27774.45 ema200 27568.12 ema500 27641.88 atr14 39.480 atr800 51.898 vr800 0.761 |  | PASS TAKEN
2026-11-09 19:10:00 bar 184439 side +1 o/h/l/c 28087.25/28109.00/28071.50/28098.75 dlt 84 vw 28063.35 ema100 27817.40 ema200 27606.29 ema500 27655.19 atr14 35.230 atr800 51.675 vr800 0.682 |  | PASS TAKEN
2026-11-10 01:21:00 bar 184492 side -1 o/h/l/c 27990.75/28003.50/27969.75/27998.00 dlt -49 vw 27993.66 ema100 27925.33 ema200 27761.53 ema500 27718.11 atr14 30.047 atr800 50.489 vr800 0.595 |  | PASS TAKEN
2026-11-10 20:13:00 bar 184648 side +1 o/h/l/c 27987.25/27997.00/27953.75/27987.75 dlt 9 vw 27960.67 ema100 27855.52 ema200 27830.46 ema500 27781.38 atr14 37.789 atr800 50.941 vr800 0.742 |  | PASS TAKEN
2026-11-10 21:16:00 bar 184657 side -1 o/h/l/c 28067.25/28086.75/28064.50/28077.50 dlt -6 vw 28012.02 ema100 27892.47 ema200 27851.89 ema500 27791.91 atr14 38.130 atr800 50.810 vr800 0.750 |  | PASS TAKEN
2026-11-11 01:21:00 bar 184692 side +1 o/h/l/c 28242.75/28265.00/28234.25/28240.75 dlt 157 vw 28095.50 ema100 28044.23 ema200 27951.73 ema500 27843.59 atr14 24.653 atr800 49.655 vr800 0.496 |  | PASS TAKEN
2026-11-11 21:37:00 bar 184860 side +1 o/h/l/c 28328.00/28358.50/28326.25/28343.75 dlt 74 vw 28239.93 ema100 28363.81 ema200 28306.38 ema500 28109.26 atr14 42.194 atr800 47.763 vr800 0.883 |  | PASS TAKEN
2026-11-11 23:15:00 bar 184874 side +1 o/h/l/c 28253.75/28269.50/28246.25/28258.00 dlt 8 vw 28246.47 ema100 28339.53 ema200 28301.03 ema500 28117.80 atr14 35.983 atr800 47.515 vr800 0.757 |  | PASS TAKEN
2026-11-12 19:38:00 bar 185043 side -1 o/h/l/c 28518.75/28524.00/28477.00/28487.50 dlt -44 vw 28528.50 ema100 28404.83 ema200 28354.36 ema500 28225.40 atr14 43.289 atr800 47.921 vr800 0.903 |  | PASS TAKEN
2026-11-13 00:46:00 bar 185087 side -1 o/h/l/c 28319.50/28340.25/28319.00/28325.75 dlt -41 vw 28471.91 ema100 28416.20 ema200 28382.44 ema500 28259.82 atr14 32.570 atr800 47.235 vr800 0.690 |  | PASS TAKEN
--- blocked ---
```
### 60 bars ending at the last PASS signal bar (2026-11-13 00:46:00): every intermediate value
```
bar | close ts ET | o | h | l | c | dlt | vw | ema100 | ema200 | ema500 | tr | atr14 | atr800 | vr800 | supertrend | macd | psar | adx_di | heikin | hma_turn | kama | ma_ema
185028 | 2026-11-12 16:56:00 | 28401.75 | 28411.00 | 28395.75 | 28409.25 | 96 | 28343.75 | 28365.95 | 28328.42 | 28207.56 | 15.25 | 43.411 | 48.012 | 0.904 | -1 +1 +1 -1 +1 -1 -1 +1
185029 | 2026-11-12 16:59:59 | 28408.75 | 28414.00 | 28399.75 | 28401.50 | -55 | 28343.79 | 28366.65 | 28329.14 | 28208.34 | 14.25 | 41.328 | 47.970 | 0.862 | -1 +1 +1 -1 -1 -1 -1 -1
185030 | 2026-11-12 18:07:00 | 28399.25 | 28486.50 | 28393.50 | 28467.75 | 280 | 28449.25 | 28368.65 | 28330.52 | 28209.37 | 93.00 | 45.019 | 48.026 | 0.937 | -1 +1 +1 -1 -1 +1 +1 +1
185031 | 2026-11-12 18:14:00 | 28468.25 | 28488.00 | 28460.00 | 28473.75 | 6 | 28458.28 | 28370.74 | 28331.95 | 28210.43 | 28.00 | 43.803 | 48.001 | 0.913 | -1 +1 +1 -1 -1 +1 +1 +1
185032 | 2026-11-12 18:21:00 | 28474.00 | 28481.00 | 28462.50 | 28469.50 | -108 | 28461.11 | 28372.69 | 28333.32 | 28211.46 | 18.50 | 41.996 | 47.964 | 0.876 | -1 +1 +1 -1 +1 +1 +1 +1
185033 | 2026-11-12 18:28:00 | 28469.00 | 28484.00 | 28464.75 | 28469.25 | 59 | 28463.28 | 28374.60 | 28334.67 | 28212.49 | 19.25 | 40.371 | 47.928 | 0.842 | -1 +1 +1 -1 +1 +1 +1 +1
185034 | 2026-11-12 18:35:00 | 28468.75 | 28519.00 | 28464.50 | 28517.25 | 248 | 28473.96 | 28377.43 | 28336.48 | 28213.71 | 54.50 | 41.380 | 47.937 | 0.863 | +1 +1 +1 -1 +1 +1 +1 +1
185035 | 2026-11-12 18:42:00 | 28516.75 | 28571.75 | 28516.00 | 28571.50 | 318 | 28497.24 | 28381.27 | 28338.82 | 28215.14 | 55.75 | 42.407 | 47.946 | 0.884 | +1 +1 +1 -1 +1 +1 +1 +1
185036 | 2026-11-12 18:49:00 | 28572.25 | 28607.75 | 28531.50 | 28534.50 | -182 | 28515.37 | 28384.31 | 28340.77 | 28216.41 | 76.25 | 44.824 | 47.982 | 0.934 | +1 +1 +1 -1 +1 +1 +1 +1
185037 | 2026-11-12 18:56:00 | 28532.75 | 28552.00 | 28512.50 | 28537.75 | 146 | 28517.85 | 28387.34 | 28342.73 | 28217.69 | 39.50 | 44.444 | 47.971 | 0.926 | +1 +1 +1 -1 +1 +1 +1 +1
185038 | 2026-11-12 19:03:00 | 28537.50 | 28579.75 | 28532.25 | 28570.50 | 50 | 28522.23 | 28390.97 | 28345.00 | 28219.10 | 47.50 | 44.662 | 47.971 | 0.931 | +1 +1 +1 -1 +1 +1 +1 +1
185039 | 2026-11-12 19:10:00 | 28569.75 | 28588.50 | 28551.75 | 28571.00 | -79 | 28527.17 | 28394.54 | 28347.25 | 28220.51 | 36.75 | 44.097 | 47.957 | 0.920 | +1 +1 +1 -1 +1 +1 +1 +1
185040 | 2026-11-12 19:17:00 | 28570.25 | 28593.00 | 28553.50 | 28569.50 | -58 | 28530.19 | 28398.00 | 28349.46 | 28221.90 | 39.50 | 43.769 | 47.946 | 0.913 | +1 +1 +1 -1 +1 +1 +1 +1
185041 | 2026-11-12 19:24:00 | 28568.00 | 28572.25 | 28533.00 | 28541.00 | -137 | 28531.43 | 28400.83 | 28351.36 | 28223.17 | 39.25 | 43.446 | 47.935 | 0.906 | +1 +1 +1 -1 +1 +1 +1 +1
185042 | 2026-11-12 19:31:00 | 28541.50 | 28545.25 | 28508.00 | 28518.50 | -63 | 28530.92 | 28403.16 | 28353.03 | 28224.35 | 37.25 | 43.003 | 47.922 | 0.897 | +1 +1 -1 -1 +1 -1 +1 +1
185043 | 2026-11-12 19:38:00 | 28518.75 | 28524.00 | 28477.00 | 28487.50 | -44 | 28528.50 | 28404.83 | 28354.36 | 28225.40 | 47.00 | 43.289 | 47.921 | 0.903 | +1 -1 -1 -1 -1 -1 -1 -1
185044 | 2026-11-12 19:45:00 | 28487.75 | 28488.50 | 28453.00 | 28472.25 | -69 | 28525.86 | 28406.17 | 28355.54 | 28226.39 | 35.50 | 42.732 | 47.905 | 0.892 | +1 -1 -1 -1 -1 -1 -1 -1
185045 | 2026-11-12 19:52:00 | 28473.75 | 28490.25 | 28472.75 | 28477.25 | -38 | 28524.01 | 28407.57 | 28356.75 | 28227.39 | 18.00 | 40.966 | 47.868 | 0.856 | +1 -1 -1 -1 -1 -1 -1 -1
185046 | 2026-11-12 19:59:00 | 28476.25 | 28503.75 | 28473.75 | 28492.75 | 140 | 28522.84 | 28409.26 | 28358.10 | 28228.45 | 30.00 | 40.182 | 47.845 | 0.840 | +1 -1 -1 -1 -1 -1 -1 -1
185047 | 2026-11-12 20:06:00 | 28494.00 | 28502.00 | 28446.25 | 28453.50 | -232 | 28519.24 | 28410.14 | 28359.05 | 28229.35 | 55.75 | 41.294 | 47.855 | 0.863 | +1 -1 -1 -1 -1 -1 -1 -1
185048 | 2026-11-12 20:13:00 | 28453.25 | 28507.00 | 28451.75 | 28484.75 | 207 | 28517.22 | 28411.61 | 28360.30 | 28230.37 | 55.25 | 42.291 | 47.865 | 0.884 | +1 -1 -1 -1 -1 -1 -1 -1
185049 | 2026-11-12 20:20:00 | 28484.25 | 28542.75 | 28484.25 | 28540.25 | 141 | 28517.50 | 28414.16 | 28362.09 | 28231.61 | 58.50 | 43.449 | 47.878 | 0.907 | +1 -1 -1 -1 -1 +1 +1 +1
185050 | 2026-11-12 20:27:00 | 28541.00 | 28572.00 | 28541.00 | 28551.00 | 52 | 28519.26 | 28416.87 | 28363.97 | 28232.88 | 31.75 | 42.613 | 47.858 | 0.890 | +1 -1 +1 -1 -1 +1 +1 +1
185051 | 2026-11-12 20:34:00 | 28550.25 | 28568.25 | 28529.25 | 28554.75 | -44 | 28520.42 | 28419.60 | 28365.87 | 28234.17 | 39.00 | 42.355 | 47.847 | 0.885 | +1 -1 +1 -1 +1 +1 +1 +1
185052 | 2026-11-12 20:41:00 | 28552.00 | 28570.00 | 28532.25 | 28553.25 | 42 | 28521.39 | 28422.25 | 28367.73 | 28235.44 | 37.75 | 42.026 | 47.834 | 0.879 | +1 +1 +1 -1 +1 +1 +1 +1
185053 | 2026-11-12 20:48:00 | 28551.75 | 28565.00 | 28537.25 | 28560.00 | 89 | 28522.24 | 28424.98 | 28369.65 | 28236.73 | 27.75 | 41.007 | 47.809 | 0.858 | +1 +1 +1 -1 +1 +1 +1 +1
185054 | 2026-11-12 20:55:00 | 28559.75 | 28573.25 | 28552.00 | 28567.25 | 46 | 28523.25 | 28427.79 | 28371.61 | 28238.05 | 21.25 | 39.595 | 47.776 | 0.829 | +1 +1 +1 -1 +1 +1 +1 +1
185055 | 2026-11-12 21:02:00 | 28566.00 | 28582.25 | 28559.50 | 28577.75 | 78 | 28524.30 | 28430.76 | 28373.66 | 28239.41 | 22.75 | 38.392 | 47.744 | 0.804 | +1 +1 +1 -1 +1 +1 +1 +1
185056 | 2026-11-12 21:09:00 | 28579.00 | 28582.00 | 28545.00 | 28552.00 | -182 | 28525.27 | 28433.16 | 28375.44 | 28240.66 | 37.00 | 38.293 | 47.731 | 0.802 | +1 +1 +1 -1 +1 +1 +1 +1
185057 | 2026-11-12 21:16:00 | 28554.00 | 28567.75 | 28501.25 | 28512.50 | -276 | 28525.36 | 28434.73 | 28376.80 | 28241.74 | 66.50 | 40.308 | 47.754 | 0.844 | +1 -1 +1 -1 +1 -1 +1 -1
185058 | 2026-11-12 21:23:00 | 28512.25 | 28529.25 | 28506.00 | 28522.75 | 91 | 28525.22 | 28436.48 | 28378.25 | 28242.87 | 23.25 | 39.089 | 47.724 | 0.819 | +1 -1 +1 -1 +1 -1 +1 -1
185059 | 2026-11-12 21:30:00 | 28521.50 | 28540.25 | 28484.25 | 28528.50 | 79 | 28524.95 | 28438.30 | 28379.75 | 28244.01 | 56.00 | 40.297 | 47.734 | 0.844 | +1 -1 -1 -1 -1 -1 +1 +1
185060 | 2026-11-12 21:37:00 | 28527.75 | 28548.00 | 28519.50 | 28529.00 | -7 | 28525.09 | 28440.10 | 28381.24 | 28245.14 | 28.50 | 39.454 | 47.710 | 0.827 | +1 -1 -1 -1 -1 -1 +1 +1
185061 | 2026-11-12 21:44:00 | 28528.50 | 28539.25 | 28505.50 | 28507.00 | -97 | 28524.96 | 28441.42 | 28382.49 | 28246.19 | 33.75 | 39.047 | 47.693 | 0.819 | +1 -1 -1 -1 -1 -1 +1 -1
185062 | 2026-11-12 21:51:00 | 28506.75 | 28511.75 | 28490.50 | 28496.00 | 1 | 28524.57 | 28442.50 | 28383.62 | 28247.19 | 21.25 | 37.776 | 47.660 | 0.793 | +1 -1 -1 -1 -1 -1 -1 -1
185063 | 2026-11-12 21:58:00 | 28495.25 | 28495.50 | 28460.75 | 28482.50 | -72 | 28523.44 | 28443.29 | 28384.60 | 28248.12 | 35.25 | 37.595 | 47.644 | 0.789 | +1 -1 -1 -1 -1 -1 -1 -1
185064 | 2026-11-12 22:05:00 | 28482.25 | 28510.75 | 28482.25 | 28501.25 | 4 | 28523.03 | 28444.44 | 28385.76 | 28249.14 | 28.50 | 36.946 | 47.620 | 0.776 | +1 -1 -1 -1 -1 -1 -1 -1
185065 | 2026-11-12 22:12:00 | 28500.25 | 28503.50 | 28452.00 | 28463.25 | -118 | 28521.89 | 28444.81 | 28386.53 | 28249.99 | 51.50 | 37.985 | 47.625 | 0.798 | +1 -1 -1 -1 -1 -1 -1 -1
185066 | 2026-11-12 22:19:00 | 28463.25 | 28467.50 | 28432.25 | 28435.75 | -24 | 28520.17 | 28444.63 | 28387.02 | 28250.73 | 35.25 | 37.790 | 47.610 | 0.794 | -1 -1 -1 -1 -1 -1 -1 -1
185067 | 2026-11-12 22:26:00 | 28436.25 | 28455.25 | 28410.50 | 28415.25 | -127 | 28517.97 | 28444.05 | 28387.30 | 28251.39 | 44.75 | 38.287 | 47.606 | 0.804 | -1 -1 -1 -1 -1 -1 -1 -1
185068 | 2026-11-12 22:33:00 | 28415.25 | 28423.25 | 28396.00 | 28396.00 | -159 | 28515.43 | 28443.10 | 28387.39 | 28251.97 | 27.25 | 37.499 | 47.581 | 0.788 | -1 -1 -1 -1 -1 -1 -1 -1
185069 | 2026-11-12 22:40:00 | 28395.50 | 28417.00 | 28388.25 | 28394.50 | 80 | 28512.02 | 28442.14 | 28387.46 | 28252.53 | 28.75 | 36.874 | 47.557 | 0.775 | -1 -1 -1 -1 -1 -1 -1 -1
185070 | 2026-11-12 22:47:00 | 28394.75 | 28418.00 | 28384.25 | 28411.50 | 98 | 28510.12 | 28441.53 | 28387.70 | 28253.17 | 33.75 | 36.651 | 47.540 | 0.771 | -1 -1 -1 -1 -1 -1 -1 -1
185071 | 2026-11-12 22:54:00 | 28411.50 | 28415.25 | 28363.00 | 28363.75 | -234 | 28507.50 | 28439.99 | 28387.46 | 28253.61 | 52.25 | 37.765 | 47.546 | 0.794 | -1 -1 -1 -1 -1 -1 -1 -1
185072 | 2026-11-12 23:01:00 | 28363.75 | 28374.25 | 28330.75 | 28334.75 | -218 | 28503.56 | 28437.91 | 28386.94 | 28253.93 | 43.50 | 38.175 | 47.541 | 0.803 | -1 -1 -1 -1 -1 -1 -1 -1
185073 | 2026-11-12 23:08:00 | 28334.50 | 28373.00 | 28315.25 | 28339.00 | 16 | 28497.84 | 28435.95 | 28386.46 | 28254.27 | 57.75 | 39.573 | 47.553 | 0.832 | -1 -1 -1 -1 -1 -1 -1 -1
185074 | 2026-11-12 23:15:00 | 28340.25 | 28349.25 | 28327.50 | 28347.50 | 51 | 28495.72 | 28434.20 | 28386.07 | 28254.65 | 21.75 | 38.300 | 47.521 | 0.806 | -1 -1 -1 -1 -1 -1 -1 -1
185075 | 2026-11-12 23:22:00 | 28348.00 | 28377.25 | 28339.50 | 28377.25 | 121 | 28493.12 | 28433.07 | 28385.98 | 28255.14 | 37.75 | 38.260 | 47.509 | 0.805 | -1 -1 -1 -1 -1 -1 -1 -1
185076 | 2026-11-12 23:29:00 | 28376.25 | 28381.75 | 28349.50 | 28380.00 | -12 | 28491.25 | 28432.02 | 28385.92 | 28255.63 | 32.25 | 37.831 | 47.490 | 0.797 | -1 -1 +1 -1 -1 +1 -1 -1
185077 | 2026-11-12 23:36:00 | 28379.75 | 28387.00 | 28358.00 | 28376.00 | 6 | 28489.84 | 28430.91 | 28385.83 | 28256.11 | 29.00 | 37.200 | 47.467 | 0.784 | -1 -1 +1 -1 +1 +1 -1 -1
185078 | 2026-11-12 23:43:00 | 28375.50 | 28386.00 | 28350.00 | 28351.75 | -98 | 28488.12 | 28429.34 | 28385.49 | 28256.50 | 36.00 | 37.115 | 47.452 | 0.782 | -1 -1 +1 -1 +1 +1 -1 -1
185079 | 2026-11-12 23:50:00 | 28351.75 | 28381.75 | 28349.50 | 28373.25 | 62 | 28486.83 | 28428.23 | 28385.36 | 28256.96 | 32.25 | 36.767 | 47.433 | 0.775 | -1 -1 +1 -1 +1 +1 -1 -1
185080 | 2026-11-12 23:57:00 | 28373.00 | 28399.50 | 28373.00 | 28382.25 | 130 | 28485.40 | 28427.32 | 28385.33 | 28257.46 | 26.50 | 36.034 | 47.407 | 0.760 | -1 +1 +1 -1 +1 +1 -1 -1
185081 | 2026-11-13 00:04:00 | 28381.00 | 28382.50 | 28349.00 | 28357.25 | -83 | 28483.12 | 28425.93 | 28385.05 | 28257.86 | 33.50 | 35.853 | 47.390 | 0.757 | -1 +1 +1 -1 +1 +1 -1 -1
185082 | 2026-11-13 00:11:00 | 28357.75 | 28379.00 | 28352.75 | 28370.00 | 51 | 28482.04 | 28424.83 | 28384.90 | 28258.31 | 26.25 | 35.167 | 47.363 | 0.742 | -1 +1 +1 -1 +1 +1 -1 -1
185083 | 2026-11-13 00:18:00 | 28368.50 | 28383.25 | 28363.00 | 28364.25 | -9 | 28481.28 | 28423.63 | 28384.70 | 28258.73 | 20.25 | 34.101 | 47.329 | 0.721 | -1 +1 +1 -1 +1 +1 -1 -1
185084 | 2026-11-13 00:25:00 | 28364.25 | 28366.00 | 28335.00 | 28340.75 | -305 | 28478.63 | 28421.99 | 28384.26 | 28259.06 | 31.00 | 33.880 | 47.309 | 0.716 | -1 +1 -1 -1 +1 -1 -1 -1
185085 | 2026-11-13 00:32:00 | 28340.00 | 28347.75 | 28319.50 | 28325.75 | -292 | 28475.83 | 28420.08 | 28383.68 | 28259.33 | 28.25 | 33.478 | 47.285 | 0.708 | -1 +1 -1 -1 +1 -1 -1 -1
185086 | 2026-11-13 00:39:00 | 28327.00 | 28344.00 | 28314.00 | 28316.25 | -71 | 28473.61 | 28418.02 | 28383.01 | 28259.55 | 30.00 | 33.229 | 47.264 | 0.703 | -1 -1 -1 -1 -1 -1 -1 -1
185087 | 2026-11-13 00:46:00 | 28319.50 | 28340.25 | 28319.00 | 28325.75 | -41 | 28471.91 | 28416.20 | 28382.44 | 28259.82 | 24.00 | 32.570 | 47.235 | 0.690 | -1 -1 -1 -1 -1 -1 -1 -1
```


## EX-PACKS CODE-LEVEL DEFINITIONS (directive autopilot/DIRECTIVE_20261201_0318Z.md format; code/hf/ko_pack2.py regenerates the appendix)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 19, row time_m_7, 185230 bars, row first bar 2023-04-02 18:07:00 ET, last bar 2026-11-13 16:59:59 ET; base LAD_barnative_delta_run_19764_both_WITH; filter set bare; mask 0)
- last PASS signal bar of this run = 185087 (2026-11-13 00:46:00 ET); base signals in eligible Asia bars 2192, pass 2192 (same counts as the pack above if equal to the Counts line)
#### Item A: trig_barnative_delta, variant run, {n 5, thr 0.0} as coded (bar delta run)
- th_grid/trig_barnative_delta.py is a 4-line shim (docstring: "trig_barnative_delta.py - W-GRIDB. bar delta/volume imbalance agreeing with price, run of same-sign delta bars, price-vs-cumulative-delta divergence at an n-bar extreme (fade). Implementation: triggers_b/ (registry.py).") calling registry.make('barnative', 'delta'); signal = impl_bn.delta_sig(d, 'run', p) through core.out. Code (verbatim):
```
# triggers_b/impl_bn.py _rsum, delta_sig; core.py edge, out (verbatim)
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
- Logic: ratio_i = dlt_i / v_i (bar delta = sum of side x size of the prints, side = aggressor sign from the tape file; v = bar volume in contracts; NaN if v == 0); positive bar = ratio > thr, negative bar = ratio < -thr, with thr = 0.0 (so a bar with delta exactly 0 is neither). cp_i = number of positive bars among the LAST n = 5 bars including bar i (rolling sum by cumulative-sum difference; NaN for i < 4), cn_i likewise for negative. LONG when cp_i >= 5 (five consecutive positive-delta bars) and it was not true on bar i-1 (edge: the fifth bar of a run fires, a sixth does not); SHORT when cn_i >= 5, same edge. A bar where both conditions hold is impossible. The run counts bars of the CONTINUOUS row across sessions, days and part=1 bars (no reset at a session start, so a run can straddle 18:00 ET). Signals on part = 1 bars (the truncated last bar of each session) and on bar 0 are dropped; then the Asia (code 0) + part 0 filter of the stacked run. Side: positive delta run = +1 (WITH the aggressor flow). Filter set `bare`: mask 0, every eligible signal passes.
#### Item B: time_m_7 bar row as coded
```
# th_bars/build_month.py time_bars (verbatim) and its call (time_m)
def time_bars(ts,px,sz,side,iid,key,P):
    n=len(ts); newseg=np.r_[True,(key[1:]!=key[:-1])|(iid[1:]!=iid[:-1])]
    segid=np.cumsum(newseg)-1; first=ts[np.flatnonzero(newseg)]; st=first[segid]
    bk=(ts-st)//int(P*1e9)
    chg=np.r_[True,(segid[1:]!=segid[:-1])|(bk[1:]!=bk[:-1])]; s=np.flatnonzero(chg); e=np.r_[s[1:],n]-1
    o=px[s];c=px[e];h=np.maximum.reduceat(px,s);l=np.minimum.reduceat(px,s);vol=np.add.reduceat(sz.astype(np.int64),s);cnt=e-s+1
    dl=np.add.reduceat((side*sz).astype(np.int64),s)
    bidx=np.zeros(len(s),np.int64); sg=segid[s]
    ch2=np.r_[True,sg[1:]!=sg[:-1]]; idx=np.arange(len(s)); bidx=idx-np.maximum.accumulate(np.where(ch2,idx,0))
    endb=st[s]+(bk[s]+1)*int(P*1e9); lastinseg=np.r_[sg[1:]!=sg[:-1],True]
    part=(lastinseg&(ts[e]<endb-0)).astype(np.int64)  # last bucket of a session is truncated by the session end
    known=np.where(part==1,ts[e],endb)
    out=np.zeros((len(s),NC),np.int64)
    out[:,0]=key[s];out[:,1]=bidx;out[:,2]=o;out[:,3]=h;out[:,4]=l;out[:,5]=c;out[:,6]=vol;out[:,7]=cnt;out[:,8]=dl;out[:,9]=ts[s];out[:,10]=ts[e];out[:,11]=known;out[:,12]=iid[s];out[:,13]=part
    return out
        for P in GRID['time_m']: save(f'time_m_{P}',time_bars(ts,px,sz,side,iid,key,P*60))
# finish() (verbatim): spb and column layout
def finish(out,sym,ts=None,px=None,key=None,iid=None):
    if len(out)==0: return None
    df=pd.DataFrame({'sess_id':out[:,0],'bidx':out[:,1].astype(np.int32),'o':out[:,2].astype(np.int32),'h':out[:,3].astype(np.int32),'l':out[:,4].astype(np.int32),'c':out[:,5].astype(np.int32),
      'vol':out[:,6].astype(np.int32),'n':out[:,7].astype(np.int32),'dlt':out[:,8].astype(np.int32),'t0':out[:,9],'t1':out[:,10],'known_ts':out[:,11],'iid':out[:,12].astype(np.int32),'part':out[:,13].astype(np.int8)})
    if ts is not None:
        ix=np.searchsorted(ts,out[:,11],side='right'); ixc=np.minimum(ix,len(ts)-1)
        ok=(ix<len(ts))&(key[ixc]==out[:,0])&(iid[ixc]==out[:,12])
        df['fpx']=np.where(ok,px[ixc],0).astype(np.int32); df['fts']=np.where(ok,ts[ixc],0).astype(np.int64)
    prev=df.t1.shift(1).values; same=(df.sess_id.shift(1)==df.sess_id).values
    df['spb']=np.where(same,df.t1.values-prev,df.t1.values-df.t0.values)/1e9; df['spb']=df.spb.astype(np.float32)
    return df
```
- time_m_7 = 7-MINUTE bars anchored at the FIRST TRADE of each session segment (a segment = one sess_id and one contract id): bucket k = floor((ts - first_ts_of_segment) / 420 s); a bar exists only if it has a print; o/h/l/c = first/max/min/last print, vol = sum of sizes, dlt = sum of side x size, n = prints. Known time = the bucket END (first_ts + (k+1)*420 s), NOT the next print, except the last bucket of a segment which is truncated by the session end: it gets part = 1 and known_ts = its last print (never a signal bar). Sessions: Asia 18:00-02:00, London 02:00-08:30, pre 08:30-09:30, NY AM 09:30-12:00, NY PM 12:00-16:00, 16:00-18:00 close/break; bars restart at each session start (so the Asia bars end at 18:07, 18:14 ... from the first Asia print, not on a clock grid). Different from tm* rows (UTC epoch grid, closes on the next print). Prices are ticks x 0.25 in the loader; v = vol column; spb = seconds since the previous bar's last print.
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:07:00 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
#### Extended 60-bar vector (item 10): the 60 bars ending at the last signal bar (no filter, so every eligible signal passes)
```
bar | close ts ET | sess_id | part | o | h | l | c | v | dlt | ratio=dlt/v | pos(ratio>0) | neg(ratio<0) | cp(sum last 5) | cn(sum last 5) | edge_long | edge_short | base_signal
185028 | 2026-11-12 16:56:00 | 202611125 | 0 | 28401.75 | 28411.00 | 28395.75 | 28409.25 | 684 | 96 | 0.140 | 1 | 0 | 3 | 2 | 0 | 0 | 0
185029 | 2026-11-12 16:59:59 | 202611125 | 1 | 28408.75 | 28414.00 | 28399.75 | 28401.50 | 445 | -55 | -0.124 | 0 | 1 | 2 | 3 | 0 | 0 | 0
185030 | 2026-11-12 18:07:00 | 202611130 | 0 | 28399.25 | 28486.50 | 28393.50 | 28467.75 | 1568 | 280 | 0.179 | 1 | 0 | 2 | 3 | 0 | 0 | 0
185031 | 2026-11-12 18:14:00 | 202611130 | 0 | 28468.25 | 28488.00 | 28460.00 | 28473.75 | 906 | 6 | 0.007 | 1 | 0 | 3 | 2 | 0 | 0 | 0
185032 | 2026-11-12 18:21:00 | 202611130 | 0 | 28474.00 | 28481.00 | 28462.50 | 28469.50 | 708 | -108 | -0.153 | 0 | 1 | 3 | 2 | 0 | 0 | 0
185033 | 2026-11-12 18:28:00 | 202611130 | 0 | 28469.00 | 28484.00 | 28464.75 | 28469.25 | 733 | 59 | 0.080 | 1 | 0 | 3 | 2 | 0 | 0 | 0
185034 | 2026-11-12 18:35:00 | 202611130 | 0 | 28468.75 | 28519.00 | 28464.50 | 28517.25 | 1592 | 248 | 0.156 | 1 | 0 | 4 | 1 | 0 | 0 | 0
185035 | 2026-11-12 18:42:00 | 202611130 | 0 | 28516.75 | 28571.75 | 28516.00 | 28571.50 | 2296 | 318 | 0.139 | 1 | 0 | 4 | 1 | 0 | 0 | 0
185036 | 2026-11-12 18:49:00 | 202611130 | 0 | 28572.25 | 28607.75 | 28531.50 | 28534.50 | 3324 | -182 | -0.055 | 0 | 1 | 3 | 2 | 0 | 0 | 0
185037 | 2026-11-12 18:56:00 | 202611130 | 0 | 28532.75 | 28552.00 | 28512.50 | 28537.75 | 1702 | 146 | 0.086 | 1 | 0 | 4 | 1 | 0 | 0 | 0
185038 | 2026-11-12 19:03:00 | 202611130 | 0 | 28537.50 | 28579.75 | 28532.25 | 28570.50 | 1456 | 50 | 0.034 | 1 | 0 | 4 | 1 | 0 | 0 | 0
185039 | 2026-11-12 19:10:00 | 202611130 | 0 | 28569.75 | 28588.50 | 28551.75 | 28571.00 | 1629 | -79 | -0.048 | 0 | 1 | 3 | 2 | 0 | 0 | 0
185040 | 2026-11-12 19:17:00 | 202611130 | 0 | 28570.25 | 28593.00 | 28553.50 | 28569.50 | 1150 | -58 | -0.050 | 0 | 1 | 2 | 3 | 0 | 0 | 0
185041 | 2026-11-12 19:24:00 | 202611130 | 0 | 28568.00 | 28572.25 | 28533.00 | 28541.00 | 1227 | -137 | -0.112 | 0 | 1 | 2 | 3 | 0 | 0 | 0
185042 | 2026-11-12 19:31:00 | 202611130 | 0 | 28541.50 | 28545.25 | 28508.00 | 28518.50 | 1343 | -63 | -0.047 | 0 | 1 | 1 | 4 | 0 | 0 | 0
185043 | 2026-11-12 19:38:00 | 202611130 | 0 | 28518.75 | 28524.00 | 28477.00 | 28487.50 | 1470 | -44 | -0.030 | 0 | 1 | 0 | 5 | 0 | 1 | -1
185044 | 2026-11-12 19:45:00 | 202611130 | 0 | 28487.75 | 28488.50 | 28453.00 | 28472.25 | 1019 | -69 | -0.068 | 0 | 1 | 0 | 5 | 0 | 0 | 0
185045 | 2026-11-12 19:52:00 | 202611130 | 0 | 28473.75 | 28490.25 | 28472.75 | 28477.25 | 934 | -38 | -0.041 | 0 | 1 | 0 | 5 | 0 | 0 | 0
185046 | 2026-11-12 19:59:00 | 202611130 | 0 | 28476.25 | 28503.75 | 28473.75 | 28492.75 | 818 | 140 | 0.171 | 1 | 0 | 1 | 4 | 0 | 0 | 0
185047 | 2026-11-12 20:06:00 | 202611130 | 0 | 28494.00 | 28502.00 | 28446.25 | 28453.50 | 1654 | -232 | -0.140 | 0 | 1 | 1 | 4 | 0 | 0 | 0
185048 | 2026-11-12 20:13:00 | 202611130 | 0 | 28453.25 | 28507.00 | 28451.75 | 28484.75 | 1433 | 207 | 0.144 | 1 | 0 | 2 | 3 | 0 | 0 | 0
185049 | 2026-11-12 20:20:00 | 202611130 | 0 | 28484.25 | 28542.75 | 28484.25 | 28540.25 | 1565 | 141 | 0.090 | 1 | 0 | 3 | 2 | 0 | 0 | 0
185050 | 2026-11-12 20:27:00 | 202611130 | 0 | 28541.00 | 28572.00 | 28541.00 | 28551.00 | 1412 | 52 | 0.037 | 1 | 0 | 4 | 1 | 0 | 0 | 0
185051 | 2026-11-12 20:34:00 | 202611130 | 0 | 28550.25 | 28568.25 | 28529.25 | 28554.75 | 1144 | -44 | -0.038 | 0 | 1 | 3 | 2 | 0 | 0 | 0
185052 | 2026-11-12 20:41:00 | 202611130 | 0 | 28552.00 | 28570.00 | 28532.25 | 28553.25 | 992 | 42 | 0.042 | 1 | 0 | 4 | 1 | 0 | 0 | 0
185053 | 2026-11-12 20:48:00 | 202611130 | 0 | 28551.75 | 28565.00 | 28537.25 | 28560.00 | 859 | 89 | 0.104 | 1 | 0 | 4 | 1 | 0 | 0 | 0
185054 | 2026-11-12 20:55:00 | 202611130 | 0 | 28559.75 | 28573.25 | 28552.00 | 28567.25 | 812 | 46 | 0.057 | 1 | 0 | 4 | 1 | 0 | 0 | 0
185055 | 2026-11-12 21:02:00 | 202611130 | 0 | 28566.00 | 28582.25 | 28559.50 | 28577.75 | 726 | 78 | 0.107 | 1 | 0 | 4 | 1 | 0 | 0 | 0
185056 | 2026-11-12 21:09:00 | 202611130 | 0 | 28579.00 | 28582.00 | 28545.00 | 28552.00 | 976 | -182 | -0.186 | 0 | 1 | 4 | 1 | 0 | 0 | 0
185057 | 2026-11-12 21:16:00 | 202611130 | 0 | 28554.00 | 28567.75 | 28501.25 | 28512.50 | 1620 | -276 | -0.170 | 0 | 1 | 3 | 2 | 0 | 0 | 0
185058 | 2026-11-12 21:23:00 | 202611130 | 0 | 28512.25 | 28529.25 | 28506.00 | 28522.75 | 835 | 91 | 0.109 | 1 | 0 | 3 | 2 | 0 | 0 | 0
185059 | 2026-11-12 21:30:00 | 202611130 | 0 | 28521.50 | 28540.25 | 28484.25 | 28528.50 | 1423 | 79 | 0.056 | 1 | 0 | 3 | 2 | 0 | 0 | 0
185060 | 2026-11-12 21:37:00 | 202611130 | 0 | 28527.75 | 28548.00 | 28519.50 | 28529.00 | 795 | -7 | -0.009 | 0 | 1 | 2 | 3 | 0 | 0 | 0
185061 | 2026-11-12 21:44:00 | 202611130 | 0 | 28528.50 | 28539.25 | 28505.50 | 28507.00 | 709 | -97 | -0.137 | 0 | 1 | 2 | 3 | 0 | 0 | 0
185062 | 2026-11-12 21:51:00 | 202611130 | 0 | 28506.75 | 28511.75 | 28490.50 | 28496.00 | 625 | 1 | 0.002 | 1 | 0 | 3 | 2 | 0 | 0 | 0
185063 | 2026-11-12 21:58:00 | 202611130 | 0 | 28495.25 | 28495.50 | 28460.75 | 28482.50 | 1068 | -72 | -0.067 | 0 | 1 | 2 | 3 | 0 | 0 | 0
185064 | 2026-11-12 22:05:00 | 202611130 | 0 | 28482.25 | 28510.75 | 28482.25 | 28501.25 | 708 | 4 | 0.006 | 1 | 0 | 2 | 3 | 0 | 0 | 0
185065 | 2026-11-12 22:12:00 | 202611130 | 0 | 28500.25 | 28503.50 | 28452.00 | 28463.25 | 1006 | -118 | -0.117 | 0 | 1 | 2 | 3 | 0 | 0 | 0
185066 | 2026-11-12 22:19:00 | 202611130 | 0 | 28463.25 | 28467.50 | 28432.25 | 28435.75 | 1010 | -24 | -0.024 | 0 | 1 | 2 | 3 | 0 | 0 | 0
185067 | 2026-11-12 22:26:00 | 202611130 | 0 | 28436.25 | 28455.25 | 28410.50 | 28415.25 | 1097 | -127 | -0.116 | 0 | 1 | 1 | 4 | 0 | 0 | 0
185068 | 2026-11-12 22:33:00 | 202611130 | 0 | 28415.25 | 28423.25 | 28396.00 | 28396.00 | 1065 | -159 | -0.149 | 0 | 1 | 1 | 4 | 0 | 0 | 0
185069 | 2026-11-12 22:40:00 | 202611130 | 0 | 28395.50 | 28417.00 | 28388.25 | 28394.50 | 1442 | 80 | 0.055 | 1 | 0 | 1 | 4 | 0 | 0 | 0
185070 | 2026-11-12 22:47:00 | 202611130 | 0 | 28394.75 | 28418.00 | 28384.25 | 28411.50 | 880 | 98 | 0.111 | 1 | 0 | 2 | 3 | 0 | 0 | 0
185071 | 2026-11-12 22:54:00 | 202611130 | 0 | 28411.50 | 28415.25 | 28363.00 | 28363.75 | 1028 | -234 | -0.228 | 0 | 1 | 2 | 3 | 0 | 0 | 0
185072 | 2026-11-12 23:01:00 | 202611130 | 0 | 28363.75 | 28374.25 | 28330.75 | 28334.75 | 1274 | -218 | -0.171 | 0 | 1 | 2 | 3 | 0 | 0 | 0
185073 | 2026-11-12 23:08:00 | 202611130 | 0 | 28334.50 | 28373.00 | 28315.25 | 28339.00 | 1914 | 16 | 0.008 | 1 | 0 | 3 | 2 | 0 | 0 | 0
185074 | 2026-11-12 23:15:00 | 202611130 | 0 | 28340.25 | 28349.25 | 28327.50 | 28347.50 | 743 | 51 | 0.069 | 1 | 0 | 3 | 2 | 0 | 0 | 0
185075 | 2026-11-12 23:22:00 | 202611130 | 0 | 28348.00 | 28377.25 | 28339.50 | 28377.25 | 1105 | 121 | 0.110 | 1 | 0 | 3 | 2 | 0 | 0 | 0
185076 | 2026-11-12 23:29:00 | 202611130 | 0 | 28376.25 | 28381.75 | 28349.50 | 28380.00 | 866 | -12 | -0.014 | 0 | 1 | 3 | 2 | 0 | 0 | 0
185077 | 2026-11-12 23:36:00 | 202611130 | 0 | 28379.75 | 28387.00 | 28358.00 | 28376.00 | 686 | 6 | 0.009 | 1 | 0 | 4 | 1 | 0 | 0 | 0
185078 | 2026-11-12 23:43:00 | 202611130 | 0 | 28375.50 | 28386.00 | 28350.00 | 28351.75 | 784 | -98 | -0.125 | 0 | 1 | 3 | 2 | 0 | 0 | 0
185079 | 2026-11-12 23:50:00 | 202611130 | 0 | 28351.75 | 28381.75 | 28349.50 | 28373.25 | 632 | 62 | 0.098 | 1 | 0 | 3 | 2 | 0 | 0 | 0
185080 | 2026-11-12 23:57:00 | 202611130 | 0 | 28373.00 | 28399.50 | 28373.00 | 28382.25 | 836 | 130 | 0.156 | 1 | 0 | 3 | 2 | 0 | 0 | 0
185081 | 2026-11-13 00:04:00 | 202611130 | 0 | 28381.00 | 28382.50 | 28349.00 | 28357.25 | 1131 | -83 | -0.073 | 0 | 1 | 3 | 2 | 0 | 0 | 0
185082 | 2026-11-13 00:11:00 | 202611130 | 0 | 28357.75 | 28379.00 | 28352.75 | 28370.00 | 575 | 51 | 0.089 | 1 | 0 | 3 | 2 | 0 | 0 | 0
185083 | 2026-11-13 00:18:00 | 202611130 | 0 | 28368.50 | 28383.25 | 28363.00 | 28364.25 | 415 | -9 | -0.022 | 0 | 1 | 3 | 2 | 0 | 0 | 0
185084 | 2026-11-13 00:25:00 | 202611130 | 0 | 28364.25 | 28366.00 | 28335.00 | 28340.75 | 1249 | -305 | -0.244 | 0 | 1 | 2 | 3 | 0 | 0 | 0
185085 | 2026-11-13 00:32:00 | 202611130 | 0 | 28340.00 | 28347.75 | 28319.50 | 28325.75 | 1214 | -292 | -0.241 | 0 | 1 | 1 | 4 | 0 | 0 | 0
185086 | 2026-11-13 00:39:00 | 202611130 | 0 | 28327.00 | 28344.00 | 28314.00 | 28316.25 | 959 | -71 | -0.074 | 0 | 1 | 1 | 4 | 0 | 0 | 0
185087 | 2026-11-13 00:46:00 | 202611130 | 0 | 28319.50 | 28340.25 | 28319.00 | 28325.75 | 769 | -41 | -0.053 | 0 | 1 | 0 | 5 | 0 | 1 | -1
```



## SPEC 1732Z (RDO21; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Print rule: time_m_7 is a TIME bar row (every print counts toward volume/delta, bucket anchored at the first trade of the session segment, known at the bucket end); the delta of a bar = sum(side x size) is unchanged by run-merging prints (same total size and side), so no print convention matters. The vector window ends on trading date 2026-11-13 (00:46 ET).

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261110, 20261113] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `time_m_7`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s30_T0_cd5`: target 120 pt, stop 30 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261110: 3 eligible Asia signals listed (the date has 6 base signals in all sessions; the other 3 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-11-09 18:14:00 | 184431 | E | +1 | +1 |  | PASS | TAKEN
2026-11-09 19:10:00 | 184439 | E | +1 | +1 |  | PASS | TAKEN
2026-11-10 01:21:00 | 184492 | E | -1 | -1 |  | PASS | TAKEN
```
##### trading date 20261113: 2 eligible Asia signals listed (the date has 6 base signals in all sessions; the other 4 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-11-12 19:38:00 | 185043 | E | -1 | -1 |  | PASS | TAKEN
2026-11-13 00:46:00 | 185087 | E | -1 | -1 |  | PASS | TAKEN
```



## SPEC 1732Z (RDO21-second-date; EX-PACKS, order DIRECTIVE_20261201_1732Z): the checklist for coding, test-vector dates 2026-11-10 and 2026-11-13
Checklist cross-reference (where each item is in this page): bar row builder = 'Bar row' and the code-level Item on the row builder (times in this page are ET; time-bar boundaries / brick / box rules and the scale rule are stated there); trigger = code-level trigger Items (every parameter, formula, closed-bar reads, warm-up, seeds); filters = code-level filter section ('Filters, seeds and session behaviour as coded'); entry + bracket = the block right below; test vectors = the 'Extended 60-bar vector' (>= 40 consecutive bars with O/H/L/C-level inputs and every indicator value, ending on trading date 2026-11-13) and the two signal tables below (EVERY eligible signal of trading dates 2026-11-10 and 2026-11-13 with each filter PASS/BLOCK and the number behind it). Dates 2026-11-06 and 2026-11-10 (time_m_7 time row).

#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `time_m_7`, known at its `t_close` (known_ts). Eligible = Asia (sess_id % 10 == 0, 18:00-02:00 ET) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, Asia x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s30_T0_cd5`: target 120 pt, stop 30 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (02:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 5 eligible Asia signals listed (the date has 10 base signals in all sessions; the other 5 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-11-05 19:17:00 | 184040 | E | +1 | +1 |  | PASS | TAKEN
2026-11-05 21:02:00 | 184055 | E | +1 | +1 |  | PASS | TAKEN
2026-11-05 22:26:00 | 184067 | E | -1 | -1 |  | PASS | TAKEN
2026-11-05 23:08:00 | 184073 | E | -1 | -1 |  | PASS | -
2026-11-06 01:49:00 | 184096 | E | +1 | +1 |  | PASS | TAKEN
```
##### trading date 20261110: 3 eligible Asia signals listed (the date has 6 base signals in all sessions; the other 3 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side |  | ALL | TAKEN
2026-11-09 18:14:00 | 184431 | E | +1 | +1 |  | PASS | TAKEN
2026-11-09 19:10:00 | 184439 | E | +1 | +1 |  | PASS | TAKEN
2026-11-10 01:21:00 | 184492 | E | -1 | -1 |  | PASS | TAKEN
```

