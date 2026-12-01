# KO_PACK_1: BOTH25: wicked-Renko 10, levels VWAP-bands break (both sides) + EMA100 + Supertrend, larger target 120 / stop 60 (EX-OOS, 2026-12-01; research only, nothing on live/execution servers)

**EX-PACKS 2026-12-01: code-level definitions (pseudo-code copied from the module source, constants, seeds, session rules, scale values on 3 recent dates, extended 60-bar vectors) are in the section 'EX-PACKS CODE-LEVEL DEFINITIONS' at the END of this page.**

Status: CANDIDATE from the knock-out programme: chosen on P0 (2026-05-13..11-13) from the Asia ladder population, passes net > 0 and >= 60% of P0 net per session in P1 and P2; positive in P3, P4 and in both worst NQ quarters on the EXACT engine. Selected after seeing all periods, long-biased drift controls on KNOCKOUT_BOTH_SIDED_ASIA.md apply; not yet a build decision.

## Exact-engine record (set TL3_HF_BOTH25_wrenko_10, 1 lot, book MF1, fee $4.84/trade; runs end 2026-10-30)
| period | trades | net $ | max DD $ | return/DD | longs net $ | shorts net $ | tape net $ |
|---|---|---|---|---|---|---|---|
| P0 | 332 | 29,018 | 14,340 | 2.0 | 23,557 | 5,461 | 38,580 |
| P1 | 218 | 26,115 | 17,281 | 1.5 | 9,466 | 16,649 | 29,461 |
| P2 | 150 | 22,764 | 7,112 | 3.2 | 15,229 | 7,535 | 25,733 |
| P3 | 206 | 20,633 | 9,888 | 2.1 | 5,761 | 14,871 | 20,806 |
| P4 | 173 | 21,418 | 6,507 | 3.3 | 21,571 | -153 | 25,593 |

Worst NQ quarters: Aug-Oct 2023 net $3,981; Jan-Mar 2025 net $8,305. Rows: P0 2026-05-13..11-13, P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12 (P0 exact ends 10-30).

## Definitions (from EX-HF HF_BOTH_PACK_DEFS.md)
Cell: row `wrenko_10`, base `LAD_levels_vwap_bands_break_native_55298_both_WITH`, filter set `ema100+B_supertrend`, bracket `e_t120_s60_T0_cd5`.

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
- module `th_grid/trig_levels_vwap_bands.py`, `signal_fn(b, par)`, par = {"n": 2, "k": 0.25} with variant = `break_native`, mode `both`, side convention of this cell: WITH (as the module emits); base tag `LAD_levels_vwap_bands_break_native_55298_both_WITH`
- module docstring:
```

```
- row `wrenko_10`: 1587282 bars
### Filters (mask M = 8194 binary 0b10000000000010; a signal passes iff (word & M) == M; word = WL for long, WS for short)
- bit 1: close vs EMA100 (pandas ewm span 100 adjust False on the continuous close series)
- bit 13: second trigger state trig_trend_supertrend: module.state_fn(b, DEFAULTS) == +1 long / -1 short; DEFAULTS={"variant": "plain", "len": 10, "width": 3.0}
- state is read at the SIGNAL BAR itself (index bar_idx = the bar whose closing print revealed the signal, known_ts); no look-ahead beyond that bar; part bars: only bars with part_ok & sess_ok & session code 0 (Asia) are eligible.
### Bracket / trade control (cell `e_t120_s60_T0_cd5`)
- family e: target 120 pt, stop 60 pt, time exit 0 min (0 = none, session end 02:00 ET flat), cooldown 5 completed bars after an exit, one position at a time, 1 lot; entry = first print >= known_ts + 1 s + measured slip (hf_core walk), stop fills at the first print at/through the level, target needs a print 1 tick THROUGH (HF_TGT_OFF=1); fee $4.84 per lot.
### Counts
- signals of the base trigger in Asia eligible bars: 19631; PASS the filter mask: 9259; trades in the tape list: 1533
### Last 30 PASSING signals, then the last 30 BLOCKED signals (state of each required condition; TAKEN = a trade exists in the tape list for that bar, else cooldown / open position / session rule)
```
2026-11-11 19:12:20 bar 1583366 side -1 o/h/l/c 28182.25/28187.75/28174.25/28174.50 dlt -24 vw 28219.91 ema100 28224.92 ema200 28246.16 ema500 28305.29 atr14 13.776 atr800 14.689 vr800 0.938 | b1=ok b13=ok | PASS TAKEN
2026-11-11 19:26:23 bar 1583379 side +1 o/h/l/c 28259.75/28267.50/28248.25/28267.50 dlt 38 vw 28220.69 ema100 28224.40 ema200 28243.16 ema500 28301.01 atr14 14.976 atr800 14.692 vr800 1.019 | b1=ok b13=ok | PASS -
2026-11-11 20:28:21 bar 1583425 side +1 o/h/l/c 28259.75/28267.50/28258.50/28267.50 dlt 19 vw 28221.80 ema100 28225.57 ema200 28236.75 ema500 28288.32 atr14 14.153 atr800 14.707 vr800 0.962 | b1=ok b13=ok | PASS TAKEN
2026-11-11 20:34:05 bar 1583428 side +1 o/h/l/c 28267.50/28275.25/28266.00/28275.25 dlt 22 vw 28222.65 ema100 28227.87 ema200 28237.58 ema500 28288.04 atr14 14.622 atr800 14.715 vr800 0.994 | b1=ok b13=ok | PASS -
2026-11-11 20:34:50 bar 1583431 side +1 o/h/l/c 28290.75/28298.50/28288.50/28298.50 dlt 6 vw 28223.18 ema100 28231.54 ema200 28239.16 ema500 28288.08 atr14 13.495 atr800 14.693 vr800 0.918 | b1=ok b13=ok | PASS -
2026-11-11 20:51:41 bar 1583450 side +1 o/h/l/c 28298.50/28306.25/28296.25/28306.25 dlt 44 vw 28226.77 ema100 28246.67 ema200 28246.04 ema500 28287.39 atr14 13.130 atr800 14.660 vr800 0.896 | b1=ok b13=ok | PASS -
2026-11-11 21:08:03 bar 1583455 side +1 o/h/l/c 28306.25/28314.00/28301.00/28314.00 dlt 23 vw 28230.12 ema100 28251.63 ema200 28248.61 ema500 28287.61 atr14 14.193 atr800 14.675 vr800 0.967 | b1=ok b13=ok | PASS -
2026-11-11 21:10:57 bar 1583458 side +1 o/h/l/c 28314.00/28322.00/28311.25/28321.75 dlt 76 vw 28230.87 ema100 28255.12 ema200 28250.47 ema500 28287.90 atr14 14.255 atr800 14.675 vr800 0.971 | b1=ok b13=ok | PASS -
2026-11-11 21:17:57 bar 1583462 side +1 o/h/l/c 28329.50/28337.50/28316.25/28337.25 dlt 152 vw 28234.21 ema100 28260.70 ema200 28253.49 ema500 28288.53 atr14 15.076 atr800 14.687 vr800 1.026 | b1=ok b13=ok | PASS -
2026-11-11 22:14:16 bar 1583506 side -1 o/h/l/c 28290.75/28290.75/28283.00/28283.00 dlt -80 vw 28248.04 ema100 28294.40 ema200 28277.37 ema500 28293.93 atr14 13.693 atr800 14.630 vr800 0.936 | b1=ok b13=ok | PASS -
2026-11-12 00:04:43 bar 1583560 side -1 o/h/l/c 28197.75/28197.75/28190.00/28190.00 dlt -10 vw 28246.85 ema100 28257.48 ema200 28262.04 ema500 28283.83 atr14 15.052 atr800 14.637 vr800 1.028 | b1=ok b13=ok | PASS TAKEN
2026-11-12 00:12:06 bar 1583566 side -1 o/h/l/c 28197.75/28206.50/28190.00/28190.00 dlt -23 vw 28246.13 ema100 28251.57 ema200 28258.74 ema500 28281.97 atr14 15.075 atr800 14.641 vr800 1.030 | b1=ok b13=ok | PASS -
2026-11-12 01:11:30 bar 1583605 side +1 o/h/l/c 28197.75/28205.50/28195.50/28205.50 dlt 82 vw 28237.03 ema100 28205.01 ema200 28228.41 ema500 28264.99 atr14 14.821 atr800 14.658 vr800 1.011 | b1=ok b13=ok | PASS -
2026-11-12 01:34:44 bar 1583616 side -1 o/h/l/c 28182.25/28185.75/28173.25/28174.50 dlt 21 vw 28235.75 ema100 28204.55 ema200 28225.77 ema500 28262.33 atr14 14.119 atr800 14.651 vr800 0.964 | b1=ok b13=ok | PASS -
2026-11-12 01:50:14 bar 1583623 side -1 o/h/l/c 28174.50/28178.50/28166.25/28166.75 dlt -29 vw 28234.60 ema100 28202.16 ema200 28223.11 ema500 28260.24 atr14 14.797 atr800 14.662 vr800 1.009 | b1=ok b13=ok | PASS -
2026-11-12 18:38:10 bar 1585260 side +1 o/h/l/c 28543.25/28551.25/28540.00/28551.25 dlt 59 vw 28484.30 ema100 28432.66 ema200 28421.67 ema500 28420.72 atr14 13.855 atr800 14.739 vr800 0.940 | b1=ok b13=ok | PASS TAKEN
2026-11-12 18:42:11 bar 1585265 side +1 o/h/l/c 28567.25/28575.25/28567.25/28575.25 dlt 33 vw 28495.39 ema100 28444.59 ema200 28428.31 ema500 28423.43 atr14 13.308 atr800 14.725 vr800 0.904 | b1=ok b13=ok | PASS -
2026-11-12 18:43:12 bar 1585271 side +1 o/h/l/c 28599.25/28607.25/28597.25/28607.25 dlt 33 vw 28506.10 ema100 28461.50 ema200 28437.96 ema500 28427.47 atr14 13.159 atr800 14.710 vr800 0.895 | b1=ok b13=ok | PASS -
2026-11-12 19:01:01 bar 1585289 side +1 o/h/l/c 28567.25/28575.50/28558.25/28575.25 dlt 7 vw 28520.67 ema100 28489.28 ema200 28457.01 ema500 28436.25 atr14 14.849 atr800 14.713 vr800 1.009 | b1=ok b13=ok | PASS -
2026-11-12 19:15:12 bar 1585297 side +1 o/h/l/c 28583.25/28591.25/28577.50/28591.25 dlt 50 vw 28529.63 ema100 28502.16 ema200 28466.19 ema500 28440.66 atr14 15.840 atr800 14.742 vr800 1.074 | b1=ok b13=ok | PASS -
2026-11-12 19:40:36 bar 1585311 side -1 o/h/l/c 28479.25/28491.50/28471.00/28471.25 dlt 69 vw 28528.05 ema100 28506.68 ema200 28473.47 ema500 28445.13 atr14 14.975 atr800 14.737 vr800 1.016 | b1=ok b13=ok | PASS -
2026-11-12 20:03:43 bar 1585322 side -1 o/h/l/c 28471.25/28471.25/28463.00/28463.25 dlt -28 vw 28521.99 ema100 28501.01 ema200 28473.93 ema500 28446.54 atr14 14.400 atr800 14.728 vr800 0.978 | b1=ok b13=ok | PASS TAKEN
2026-11-12 20:13:51 bar 1585337 side +1 o/h/l/c 28487.25/28495.25/28486.75/28495.25 dlt 39 vw 28518.03 ema100 28494.93 ema200 28474.37 ema500 28448.30 atr14 14.083 atr800 14.723 vr800 0.957 | b1=ok b13=ok | PASS -
2026-11-12 21:01:18 bar 1585367 side +1 o/h/l/c 28567.25/28575.25/28559.50/28575.25 dlt 71 vw 28524.69 ema100 28518.17 ema200 28492.74 ema500 28459.18 atr14 14.794 atr800 14.696 vr800 1.007 | b1=ok b13=ok | PASS TAKEN
2026-11-12 21:52:52 bar 1585403 side -1 o/h/l/c 28479.25/28486.50/28471.00/28471.25 dlt -17 vw 28525.00 ema100 28517.49 ema200 28500.52 ema500 28467.27 atr14 14.948 atr800 14.724 vr800 1.015 | b1=ok b13=ok | PASS TAKEN
2026-11-12 22:08:28 bar 1585411 side -1 o/h/l/c 28479.25/28481.50/28471.25/28471.25 dlt -58 vw 28523.45 ema100 28512.44 ema200 28499.20 ema500 28467.77 atr14 15.151 atr800 14.731 vr800 1.029 | b1=ok b13=ok | PASS -
2026-11-12 22:22:46 bar 1585419 side -1 o/h/l/c 28431.25/28440.75/28423.00/28423.25 dlt -98 vw 28519.72 ema100 28502.28 ema200 28494.95 ema500 28467.03 atr14 15.839 atr800 14.751 vr800 1.074 | b1=ok b13=ok | PASS -
2026-11-12 22:51:09 bar 1585433 side -1 o/h/l/c 28399.25/28399.25/28390.75/28391.25 dlt -42 vw 28510.10 ema100 28477.91 ema200 28482.89 ema500 28463.52 atr14 16.545 atr800 14.789 vr800 1.119 | b1=ok b13=ok | PASS -
2026-11-13 00:51:31 bar 1585497 side -1 o/h/l/c 28303.25/28306.75/28295.25/28295.25 dlt -149 vw 28469.88 ema100 28386.02 ema200 28421.19 ema500 28438.61 atr14 15.127 atr800 14.807 vr800 1.022 | b1=ok b13=ok | PASS TAKEN
2026-11-13 01:01:13 bar 1585503 side -1 o/h/l/c 28271.25/28272.50/28263.25/28263.25 dlt -32 vw 28463.03 ema100 28373.62 ema200 28412.76 ema500 28434.77 atr14 15.256 atr800 14.810 vr800 1.030 | b1=ok b13=ok | PASS -
--- blocked ---
2026-11-11 20:58:45 bar 1583452 side -1 o/h/l/c 28290.75/28305.75/28283.00/28283.00 dlt -59 vw 28228.21 ema100 28248.25 ema200 28246.85 ema500 28287.39 atr14 14.306 atr800 14.678 vr800 0.975 | b1=NO b13=NO | BLOCK -
2026-11-11 21:29:12 bar 1583478 side -1 o/h/l/c 28321.75/28322.00/28314.00/28314.00 dlt -39 vw 28240.05 ema100 28283.40 ema200 28266.88 ema500 28291.99 atr14 13.313 atr800 14.644 vr800 0.909 | b1=NO b13=ok | BLOCK -
2026-11-11 21:30:45 bar 1583481 side +1 o/h/l/c 28337.25/28345.00/28334.50/28345.00 dlt 34 vw 28240.55 ema100 28286.54 ema200 28268.96 ema500 28292.53 atr14 13.201 atr800 14.637 vr800 0.902 | b1=ok b13=NO | BLOCK -
2026-11-11 21:38:44 bar 1583485 side -1 o/h/l/c 28329.50/28336.00/28321.75/28321.75 dlt -18 vw 28242.36 ema100 28290.27 ema200 28271.56 ema500 28293.20 atr14 13.736 atr800 14.641 vr800 0.938 | b1=NO b13=ok | BLOCK -
2026-11-11 21:47:34 bar 1583492 side +1 o/h/l/c 28298.50/28306.25/28296.50/28306.25 dlt 76 vw 28244.35 ema100 28291.47 ema200 28273.45 ema500 28293.38 atr14 13.818 atr800 14.635 vr800 0.944 | b1=ok b13=NO | BLOCK -
2026-11-11 22:01:11 bar 1583499 side +1 o/h/l/c 28306.25/28314.25/28296.50/28314.00 dlt 41 vw 28245.92 ema100 28292.71 ema200 28275.30 ema500 28293.58 atr14 15.045 atr800 14.654 vr800 1.027 | b1=ok b13=NO | BLOCK -
2026-11-11 22:56:31 bar 1583538 side +1 o/h/l/c 28221.00/28228.75/28221.00/28228.75 dlt 34 vw 28248.01 ema100 28270.80 ema200 28268.80 ema500 28288.29 atr14 14.086 atr800 14.620 vr800 0.964 | b1=NO b13=NO | BLOCK -
2026-11-12 00:06:17 bar 1583563 side +1 o/h/l/c 28213.25/28221.50/28211.50/28221.00 dlt 26 vw 28246.53 ema100 28254.91 ema200 28260.60 ema500 28282.99 atr14 14.792 atr800 14.634 vr800 1.011 | b1=NO b13=NO | BLOCK -
2026-11-12 00:20:00 bar 1583573 side +1 o/h/l/c 28166.75/28174.50/28163.25/28174.50 dlt 27 vw 28244.43 ema100 28240.61 ema200 28252.59 ema500 28278.82 atr14 14.455 atr800 14.629 vr800 0.988 | b1=NO b13=NO | BLOCK -
2026-11-12 00:25:19 bar 1583578 side +1 o/h/l/c 28159.00/28167.75/28153.25/28166.75 dlt 25 vw 28243.37 ema100 28232.56 ema200 28247.88 ema500 28276.39 atr14 15.044 atr800 14.641 vr800 1.028 | b1=NO b13=NO | BLOCK -
2026-11-12 00:33:08 bar 1583584 side +1 o/h/l/c 28159.00/28167.00/28148.50/28166.75 dlt 15 vw 28241.80 ema100 28224.23 ema200 28242.70 ema500 28273.60 atr14 15.638 atr800 14.653 vr800 1.067 | b1=NO b13=NO | BLOCK -
2026-11-12 00:37:58 bar 1583588 side +1 o/h/l/c 28159.00/28166.75/28156.75/28166.75 dlt 12 vw 28241.26 ema100 28218.93 ema200 28239.27 ema500 28271.72 atr14 15.526 atr800 14.657 vr800 1.059 | b1=NO b13=NO | BLOCK -
2026-11-12 00:46:23 bar 1583595 side +1 o/h/l/c 28151.25/28159.25/28144.75/28159.00 dlt 8 vw 28240.01 ema100 28210.35 ema200 28233.46 ema500 28268.46 atr14 15.051 atr800 14.655 vr800 1.027 | b1=NO b13=NO | BLOCK -
2026-11-12 01:37:55 bar 1583618 side +1 o/h/l/c 28190.00/28198.25/28182.50/28197.75 dlt 24 vw 28235.45 ema100 28204.13 ema200 28225.14 ema500 28261.79 atr14 14.576 atr800 14.658 vr800 0.994 | b1=NO b13=NO | BLOCK -
2026-11-12 01:59:03 bar 1583626 side +1 o/h/l/c 28190.00/28197.75/28187.75/28197.75 dlt 23 vw 28234.09 ema100 28201.46 ema200 28222.14 ema500 28259.41 atr14 14.803 atr800 14.664 vr800 1.009 | b1=NO b13=NO | BLOCK -
2026-11-12 18:43:27 bar 1585274 side -1 o/h/l/c 28583.25/28586.50/28575.25/28575.25 dlt -58 vw 28508.87 ema100 28468.59 ema200 28442.25 ema500 28429.33 atr14 13.134 atr800 14.704 vr800 0.893 | b1=NO b13=NO | BLOCK -
2026-11-12 18:46:44 bar 1585278 side -1 o/h/l/c 28551.25/28551.25/28543.25/28543.25 dlt -54 vw 28514.93 ema100 28475.23 ema200 28446.68 ema500 28431.33 atr14 13.038 atr800 14.694 vr800 0.887 | b1=NO b13=ok | BLOCK -
2026-11-12 19:18:21 bar 1585300 side -1 o/h/l/c 28567.25/28572.25/28559.25/28559.25 dlt -26 vw 28531.60 ema100 28505.94 ema200 28469.17 ema500 28442.17 atr14 15.317 atr800 14.737 vr800 1.039 | b1=NO b13=NO | BLOCK -
2026-11-12 19:55:37 bar 1585317 side +1 o/h/l/c 28487.25/28495.25/28472.75/28495.25 dlt 35 vw 28523.68 ema100 28503.17 ema200 28473.59 ema500 28445.85 atr14 15.014 atr800 14.738 vr800 1.019 | b1=NO b13=NO | BLOCK -
2026-11-12 20:25:41 bar 1585352 side -1 o/h/l/c 28551.25/28551.25/28543.25/28543.25 dlt -64 vw 28519.87 ema100 28505.31 ema200 28482.72 ema500 28453.28 atr14 13.140 atr800 14.682 vr800 0.895 | b1=NO b13=NO | BLOCK -
2026-11-12 20:34:23 bar 1585358 side -1 o/h/l/c 28551.25/28557.50/28543.00/28543.25 dlt -13 vw 28521.13 ema100 28510.52 ema200 28486.71 ema500 28455.61 atr14 13.816 atr800 14.686 vr800 0.941 | b1=NO b13=NO | BLOCK -
2026-11-12 20:41:33 bar 1585364 side -1 o/h/l/c 28551.25/28557.50/28543.25/28543.25 dlt -21 vw 28522.09 ema100 28515.13 ema200 28490.47 ema500 28457.88 atr14 14.117 atr800 14.685 vr800 0.961 | b1=NO b13=NO | BLOCK -
2026-11-12 21:08:11 bar 1585369 side -1 o/h/l/c 28559.25/28567.75/28550.75/28551.25 dlt -49 vw 28525.81 ema100 28519.62 ema200 28493.98 ema500 28459.95 atr14 15.513 atr800 14.710 vr800 1.055 | b1=NO b13=NO | BLOCK -
2026-11-12 21:11:40 bar 1585372 side -1 o/h/l/c 28551.25/28552.25/28543.25/28543.25 dlt -29 vw 28526.37 ema100 28521.61 ema200 28495.75 ema500 28461.07 atr14 15.576 atr800 14.715 vr800 1.059 | b1=NO b13=NO | BLOCK -
2026-11-12 21:28:00 bar 1585387 side +1 o/h/l/c 28503.25/28511.25/28496.75/28511.25 dlt 128 vw 28525.70 ema100 28520.12 ema200 28498.64 ema500 28464.32 atr14 15.225 atr800 14.717 vr800 1.034 | b1=NO b13=NO | BLOCK -
2026-11-12 22:00:39 bar 1585408 side +1 o/h/l/c 28495.25/28503.25/28482.50/28503.25 dlt 23 vw 28524.05 ema100 28514.50 ema200 28499.81 ema500 28467.63 atr14 15.229 atr800 14.729 vr800 1.034 | b1=NO b13=NO | BLOCK -
2026-11-12 23:21:22 bar 1585458 side +1 o/h/l/c 28367.25/28375.75/28367.25/28375.25 dlt 62 vw 28494.28 ema100 28428.66 ema200 28454.10 ema500 28452.98 atr14 15.164 atr800 14.779 vr800 1.026 | b1=NO b13=ok | BLOCK -
2026-11-12 23:28:33 bar 1585462 side +1 o/h/l/c 28367.25/28375.25/28367.25/28375.25 dlt 23 vw 28492.23 ema100 28423.64 ema200 28450.55 ema500 28451.56 atr14 14.980 atr800 14.779 vr800 1.014 | b1=NO b13=ok | BLOCK -
2026-11-13 00:36:08 bar 1585490 side +1 o/h/l/c 28335.25/28343.25/28334.25/28343.25 dlt 31 vw 28475.06 ema100 28396.64 ema200 28428.85 ema500 28442.10 atr14 15.744 atr800 14.810 vr800 1.063 | b1=NO b13=NO | BLOCK -
2026-11-13 01:19:15 bar 1585505 side +1 o/h/l/c 28279.25/28287.25/28277.00/28287.25 dlt 91 vw 28453.72 ema100 28370.08 ema200 28410.20 ema500 28433.56 atr14 15.346 atr800 14.814 vr800 1.036 | b1=NO b13=NO | BLOCK -
```
### 60 bars ending at the last PASS signal bar (2026-11-13 01:01:13): every intermediate value
```
bar | close ts ET | o | h | l | c | dlt | vw | ema100 | ema200 | ema500 | tr | atr14 | atr800 | vr800 | supertrend | macd | psar | adx_di | heikin | hma_turn | kama | ma_ema
1585444 | 2026-11-12 23:02:18 | 28327.25 | 28329.25 | 28319.00 | 28319.25 | -29 | 28503.32 | 28452.95 | 28469.27 | 28458.74 | 10.25 | 14.652 | 14.769 | 0.992 | -1 -1 -1 +1 -1 -1 -1 -1
1585445 | 2026-11-12 23:03:16 | 28327.25 | 28335.75 | 28315.25 | 28335.25 | 18 | 28502.36 | 28450.62 | 28467.93 | 28458.25 | 20.50 | 15.069 | 14.776 | 1.020 | -1 -1 -1 +1 -1 -1 -1 -1
1585446 | 2026-11-12 23:03:23 | 28335.25 | 28343.25 | 28334.75 | 28343.25 | 14 | 28502.23 | 28448.50 | 28466.69 | 28457.79 | 8.50 | 14.600 | 14.768 | 0.989 | -1 -1 -1 +1 -1 -1 -1 -1
1585447 | 2026-11-12 23:04:07 | 28343.25 | 28351.25 | 28339.25 | 28351.25 | 30 | 28501.60 | 28446.57 | 28465.54 | 28457.36 | 12.00 | 14.415 | 14.765 | 0.976 | -1 +1 +1 +1 -1 +1 -1 -1
1585448 | 2026-11-12 23:04:19 | 28351.25 | 28359.50 | 28351.25 | 28359.25 | 60 | 28501.28 | 28444.84 | 28464.49 | 28456.97 | 8.25 | 13.974 | 14.757 | 0.947 | -1 +1 +1 +1 +1 +1 -1 -1
1585449 | 2026-11-12 23:05:21 | 28359.25 | 28367.50 | 28352.00 | 28367.25 | -8 | 28500.59 | 28443.31 | 28463.52 | 28456.61 | 15.50 | 14.083 | 14.758 | 0.954 | +1 +1 +1 +1 +1 +1 -1 +1
1585450 | 2026-11-12 23:06:31 | 28359.25 | 28373.00 | 28351.00 | 28351.25 | -37 | 28500.00 | 28441.48 | 28462.40 | 28456.19 | 22.00 | 14.649 | 14.767 | 0.992 | +1 +1 +1 +1 +1 +1 -1 -1
1585451 | 2026-11-12 23:07:51 | 28351.25 | 28360.25 | 28343.25 | 28343.25 | -24 | 28499.10 | 28439.54 | 28461.22 | 28455.74 | 17.00 | 14.817 | 14.769 | 1.003 | +1 +1 +1 +1 +1 +1 -1 -1
1585452 | 2026-11-12 23:08:22 | 28343.25 | 28346.00 | 28335.00 | 28335.25 | -26 | 28498.79 | 28437.47 | 28459.96 | 28455.26 | 11.00 | 14.544 | 14.765 | 0.985 | +1 +1 +1 +1 +1 +1 -1 -1
1585453 | 2026-11-12 23:15:28 | 28343.25 | 28351.25 | 28327.50 | 28351.25 | 64 | 28496.65 | 28435.76 | 28458.88 | 28454.85 | 23.75 | 15.202 | 14.776 | 1.029 | +1 +1 -1 +1 -1 -1 -1 -1
1585454 | 2026-11-12 23:15:45 | 28351.25 | 28359.25 | 28349.25 | 28359.25 | 58 | 28496.43 | 28434.25 | 28457.89 | 28454.46 | 10.00 | 14.830 | 14.770 | 1.004 | +1 +1 -1 +1 -1 +1 -1 +1
1585455 | 2026-11-12 23:16:39 | 28351.25 | 28365.75 | 28343.25 | 28343.25 | -7 | 28495.93 | 28432.45 | 28456.75 | 28454.02 | 22.50 | 15.378 | 14.780 | 1.040 | +1 +1 -1 +1 -1 -1 -1 -1
1585456 | 2026-11-12 23:19:31 | 28351.25 | 28359.25 | 28339.50 | 28359.25 | 0 | 28494.98 | 28431.00 | 28455.78 | 28453.64 | 19.75 | 15.690 | 14.786 | 1.061 | +1 +1 -1 +1 +1 +1 -1 +1
1585457 | 2026-11-12 23:21:19 | 28359.25 | 28369.25 | 28353.75 | 28367.25 | 0 | 28494.45 | 28429.74 | 28454.90 | 28453.30 | 15.50 | 15.677 | 14.787 | 1.060 | +1 +1 -1 +1 +1 +1 +1 +1
1585458 | 2026-11-12 23:21:22 | 28367.25 | 28375.75 | 28367.25 | 28375.25 | 62 | 28494.28 | 28428.66 | 28454.10 | 28452.98 | 8.50 | 15.164 | 14.779 | 1.026 | +1 +1 +1 +1 +1 +1 +1 +1
1585459 | 2026-11-12 23:23:15 | 28367.25 | 28379.00 | 28358.50 | 28359.25 | -23 | 28493.56 | 28427.28 | 28453.16 | 28452.61 | 20.50 | 15.545 | 14.786 | 1.051 | +1 +1 +1 -1 +1 +1 -1 +1
1585460 | 2026-11-12 23:25:00 | 28359.25 | 28363.75 | 28351.00 | 28351.25 | -52 | 28493.06 | 28425.78 | 28452.15 | 28452.21 | 12.75 | 15.345 | 14.784 | 1.038 | +1 +1 +1 -1 +1 +1 -1 -1
1585461 | 2026-11-12 23:28:15 | 28359.25 | 28367.25 | 28349.50 | 28367.25 | 9 | 28492.33 | 28424.62 | 28451.30 | 28451.87 | 17.75 | 15.517 | 14.787 | 1.049 | +1 +1 +1 -1 +1 +1 +1 +1
1585462 | 2026-11-12 23:28:33 | 28367.25 | 28375.25 | 28367.25 | 28375.25 | 23 | 28492.23 | 28423.64 | 28450.55 | 28451.56 | 8.00 | 14.980 | 14.779 | 1.014 | +1 +1 +1 -1 +1 +1 +1 +1
1585463 | 2026-11-12 23:31:27 | 28367.25 | 28381.75 | 28358.75 | 28359.25 | -45 | 28491.51 | 28422.37 | 28449.64 | 28451.19 | 23.00 | 15.553 | 14.789 | 1.052 | +1 +1 +1 -1 +1 +1 -1 -1
1585464 | 2026-11-12 23:32:31 | 28367.25 | 28375.25 | 28358.00 | 28375.25 | 11 | 28491.33 | 28421.43 | 28448.90 | 28450.89 | 17.25 | 15.674 | 14.792 | 1.060 | +1 +1 +1 -1 +1 +1 +1 +1
1585465 | 2026-11-12 23:32:42 | 28375.25 | 28383.25 | 28374.75 | 28383.25 | 50 | 28491.21 | 28420.68 | 28448.24 | 28450.62 | 8.50 | 15.162 | 14.784 | 1.026 | +1 +1 +1 -1 +1 +1 +1 +1
1585466 | 2026-11-12 23:40:05 | 28375.25 | 28387.00 | 28367.00 | 28367.25 | -18 | 28489.88 | 28419.62 | 28447.44 | 28450.29 | 20.00 | 15.507 | 14.791 | 1.048 | +1 +1 +1 -1 +1 +1 -1 +1
1585467 | 2026-11-12 23:40:36 | 28367.25 | 28368.25 | 28359.00 | 28359.25 | -30 | 28489.65 | 28418.42 | 28446.56 | 28449.92 | 9.25 | 15.060 | 14.784 | 1.019 | +1 +1 +1 -1 +1 -1 -1 -1
1585468 | 2026-11-12 23:41:35 | 28359.25 | 28362.25 | 28351.25 | 28351.25 | -28 | 28489.19 | 28417.09 | 28445.61 | 28449.53 | 11.00 | 14.770 | 14.779 | 0.999 | +1 +1 -1 -1 +1 -1 -1 -1
1585469 | 2026-11-12 23:46:02 | 28359.25 | 28367.25 | 28349.50 | 28367.25 | 32 | 28488.28 | 28416.11 | 28444.83 | 28449.20 | 17.75 | 14.983 | 14.783 | 1.014 | +1 +1 -1 -1 -1 -1 -1 +1
1585470 | 2026-11-12 23:46:27 | 28367.25 | 28376.50 | 28367.25 | 28375.25 | 31 | 28488.14 | 28415.30 | 28444.14 | 28448.91 | 9.25 | 14.574 | 14.776 | 0.986 | +1 +1 -1 -1 -1 -1 +1 +1
1585471 | 2026-11-12 23:50:30 | 28375.25 | 28383.25 | 28363.25 | 28383.25 | 26 | 28487.53 | 28414.66 | 28443.53 | 28448.64 | 20.00 | 14.961 | 14.782 | 1.012 | +1 +1 -1 -1 -1 +1 +1 +1
1585472 | 2026-11-12 23:51:14 | 28383.25 | 28391.25 | 28374.75 | 28391.25 | 67 | 28487.30 | 28414.20 | 28443.01 | 28448.41 | 16.50 | 15.071 | 14.785 | 1.019 | +1 +1 +1 -1 +1 +1 +1 +1
1585473 | 2026-11-12 23:52:33 | 28391.25 | 28399.25 | 28388.00 | 28399.25 | 8 | 28486.88 | 28413.90 | 28442.58 | 28448.22 | 11.25 | 14.798 | 14.780 | 1.001 | +1 +1 +1 -1 +1 +1 +1 +1
1585474 | 2026-11-12 23:55:11 | 28391.25 | 28399.50 | 28383.25 | 28383.25 | 6 | 28486.48 | 28413.30 | 28441.99 | 28447.96 | 16.25 | 14.902 | 14.782 | 1.008 | +1 +1 +1 -1 +1 +1 +1 +1
1585475 | 2026-11-12 23:57:07 | 28383.25 | 28391.25 | 28375.25 | 28375.25 | 22 | 28486.17 | 28412.54 | 28441.32 | 28447.67 | 16.00 | 14.980 | 14.784 | 1.013 | +1 +1 +1 -1 +1 +1 +1 +1
1585476 | 2026-11-12 23:57:49 | 28375.25 | 28378.00 | 28366.50 | 28367.25 | -22 | 28485.93 | 28411.65 | 28440.59 | 28447.35 | 11.50 | 14.732 | 14.779 | 0.997 | +1 +1 +1 -1 +1 -1 -1 -1
1585477 | 2026-11-12 23:58:25 | 28367.25 | 28370.00 | 28359.00 | 28359.25 | 3 | 28485.66 | 28410.61 | 28439.78 | 28447.00 | 11.00 | 14.465 | 14.775 | 0.979 | +1 -1 -1 -1 -1 -1 -1 -1
1585478 | 2026-11-13 00:00:21 | 28359.25 | 28371.00 | 28351.25 | 28351.25 | -2 | 28485.04 | 28409.43 | 28438.90 | 28446.61 | 19.75 | 14.843 | 14.781 | 1.004 | +1 -1 -1 -1 -1 -1 -1 -1
1585479 | 2026-11-13 00:04:07 | 28359.25 | 28367.25 | 28349.00 | 28367.25 | -43 | 28483.85 | 28408.60 | 28438.18 | 28446.30 | 18.25 | 15.086 | 14.785 | 1.020 | +1 -1 -1 -1 -1 -1 -1 -1
1585480 | 2026-11-13 00:09:59 | 28367.25 | 28375.25 | 28352.75 | 28375.25 | 22 | 28483.03 | 28407.94 | 28437.56 | 28446.01 | 22.50 | 15.616 | 14.795 | 1.055 | +1 -1 -1 -1 -1 -1 +1 +1
1585481 | 2026-11-13 00:11:32 | 28375.25 | 28383.25 | 28366.00 | 28383.25 | 13 | 28482.72 | 28407.45 | 28437.02 | 28445.76 | 17.25 | 15.732 | 14.798 | 1.063 | +1 +1 -1 -1 -1 -1 +1 +1
1585482 | 2026-11-13 00:13:43 | 28375.25 | 28382.50 | 28365.75 | 28367.25 | -16 | 28482.51 | 28406.65 | 28436.32 | 28445.45 | 17.50 | 15.859 | 14.801 | 1.071 | +1 -1 -1 -1 +1 +1 -1 -1
1585483 | 2026-11-13 00:18:21 | 28367.25 | 28378.75 | 28359.25 | 28359.25 | -13 | 28482.01 | 28405.71 | 28435.56 | 28445.10 | 19.50 | 16.119 | 14.807 | 1.089 | +1 -1 -1 -1 +1 -1 -1 -1
1585484 | 2026-11-13 00:18:28 | 28359.25 | 28359.75 | 28351.25 | 28351.25 | -25 | 28481.94 | 28404.63 | 28434.72 | 28444.73 | 8.50 | 15.575 | 14.799 | 1.052 | +1 -1 -1 -1 +1 -1 -1 -1
1585485 | 2026-11-13 00:19:38 | 28351.25 | 28356.25 | 28343.25 | 28343.25 | -103 | 28481.18 | 28403.42 | 28433.81 | 28444.33 | 13.00 | 15.391 | 14.797 | 1.040 | -1 -1 -1 -1 -1 -1 -1 -1
1585486 | 2026-11-13 00:24:00 | 28343.25 | 28356.50 | 28335.25 | 28335.25 | -154 | 28479.62 | 28402.07 | 28432.83 | 28443.89 | 21.25 | 15.809 | 14.805 | 1.068 | -1 -1 -1 -1 -1 -1 -1 -1
1585487 | 2026-11-13 00:30:20 | 28335.25 | 28347.75 | 28326.25 | 28327.25 | -200 | 28477.61 | 28400.59 | 28431.78 | 28443.42 | 21.50 | 16.216 | 14.814 | 1.095 | -1 -1 -1 -1 -1 -1 -1 -1
1585488 | 2026-11-13 00:32:30 | 28327.25 | 28330.75 | 28319.25 | 28319.25 | -116 | 28476.34 | 28398.98 | 28430.66 | 28442.93 | 11.50 | 15.879 | 14.809 | 1.072 | -1 -1 -1 -1 -1 -1 -1 -1
1585489 | 2026-11-13 00:36:03 | 28327.25 | 28335.25 | 28314.00 | 28335.25 | -31 | 28475.17 | 28397.72 | 28429.71 | 28442.50 | 21.25 | 16.263 | 14.817 | 1.098 | -1 -1 -1 -1 -1 -1 -1 -1
1585490 | 2026-11-13 00:36:08 | 28335.25 | 28343.25 | 28334.25 | 28343.25 | 31 | 28475.06 | 28396.64 | 28428.85 | 28442.10 | 9.00 | 15.744 | 14.810 | 1.063 | -1 -1 -1 -1 -1 -1 -1 -1
1585491 | 2026-11-13 00:37:20 | 28335.25 | 28344.00 | 28327.00 | 28327.25 | -15 | 28474.77 | 28395.26 | 28427.84 | 28441.64 | 17.00 | 15.833 | 14.813 | 1.069 | -1 -1 -1 -1 -1 -1 -1 -1
1585492 | 2026-11-13 00:37:48 | 28327.25 | 28327.50 | 28319.00 | 28319.25 | -28 | 28474.58 | 28393.76 | 28426.76 | 28441.16 | 8.50 | 15.310 | 14.805 | 1.034 | -1 -1 -1 -1 -1 -1 -1 -1
1585493 | 2026-11-13 00:40:38 | 28327.25 | 28335.25 | 28314.50 | 28335.25 | 14 | 28473.83 | 28392.60 | 28425.84 | 28440.73 | 20.75 | 15.698 | 14.812 | 1.060 | -1 -1 -1 -1 -1 +1 -1 -1
1585494 | 2026-11-13 00:47:05 | 28327.25 | 28340.25 | 28318.75 | 28319.25 | -61 | 28472.39 | 28391.15 | 28424.78 | 28440.25 | 21.50 | 16.113 | 14.821 | 1.087 | -1 -1 +1 -1 -1 -1 -1 -1
1585495 | 2026-11-13 00:47:26 | 28319.25 | 28319.25 | 28311.25 | 28311.25 | -43 | 28472.12 | 28389.56 | 28423.65 | 28439.73 | 8.00 | 15.533 | 14.812 | 1.049 | -1 -1 -1 -1 -1 -1 -1 -1
1585496 | 2026-11-13 00:50:21 | 28311.25 | 28317.00 | 28303.25 | 28303.25 | -114 | 28470.93 | 28387.86 | 28422.46 | 28439.19 | 13.75 | 15.406 | 14.811 | 1.040 | -1 -1 -1 -1 -1 -1 -1 -1
1585497 | 2026-11-13 00:51:31 | 28303.25 | 28306.75 | 28295.25 | 28295.25 | -149 | 28469.88 | 28386.02 | 28421.19 | 28438.61 | 11.50 | 15.127 | 14.807 | 1.022 | -1 -1 -1 -1 -1 -1 -1 -1
1585498 | 2026-11-13 00:54:27 | 28295.25 | 28299.50 | 28287.25 | 28287.25 | -84 | 28468.50 | 28384.07 | 28419.86 | 28438.01 | 12.25 | 14.921 | 14.804 | 1.008 | -1 -1 -1 -1 -1 -1 -1 -1
1585499 | 2026-11-13 00:55:00 | 28287.25 | 28290.50 | 28279.25 | 28279.25 | -69 | 28467.88 | 28381.99 | 28418.46 | 28437.38 | 11.25 | 14.659 | 14.799 | 0.991 | -1 -1 -1 -1 -1 -1 -1 -1
1585500 | 2026-11-13 00:55:37 | 28279.25 | 28282.50 | 28271.25 | 28271.25 | -104 | 28467.10 | 28379.80 | 28416.99 | 28436.71 | 11.25 | 14.416 | 14.795 | 0.974 | -1 -1 -1 -1 -1 -1 -1 -1
1585501 | 2026-11-13 00:57:29 | 28279.25 | 28288.00 | 28264.00 | 28287.25 | 9 | 28465.18 | 28377.96 | 28415.70 | 28436.12 | 24.00 | 15.100 | 14.806 | 1.020 | -1 -1 -1 -1 -1 -1 -1 -1
1585502 | 2026-11-13 01:00:28 | 28279.25 | 28294.75 | 28271.00 | 28271.25 | -34 | 28463.47 | 28375.85 | 28414.27 | 28435.46 | 23.75 | 15.718 | 14.817 | 1.061 | -1 -1 -1 -1 -1 -1 -1 -1
1585503 | 2026-11-13 01:01:13 | 28271.25 | 28272.50 | 28263.25 | 28263.25 | -32 | 28463.03 | 28373.62 | 28412.76 | 28434.77 | 9.25 | 15.256 | 14.810 | 1.030 | -1 -1 -1 -1 -1 -1 -1 -1
```

## EX-PACKS CODE-LEVEL DEFINITIONS (added 2026-12-01 by EX-PACKS under LEAD; directive autopilot/DIRECTIVE_20261201_0318Z.md; research only)
Everything below is copied from or verified by running the module source (code/hf/ko_pack2.py regenerates it; the older sections above are unchanged). Josh's rule: code exactly as tested.
Index for this pack's cell (wrenko_10 / trig_levels_vwap_bands break_native {n 2, k 0.25} / EMA100 + Supertrend / e_t120_s60_T0_cd5): item 4 (vwap_bands), item 3 (Supertrend), item 6 (wrenko_10 builder), items 8-9 (cd5 here), item 10. Items 1, 2, 5, 7 belong to the other packs.
Where the code answers differently from the relay's assumption or from the older text of this pack:
1. The bands are NOT computed on the wrenko bars: they are lines from the 1-minute NQ line store (typical price x minute volume VWAP anchored at 18:00 ET of the trading date, +-1 and +-2 sd), read at T0 = the previous brick's close time, in Asia only the day-anchored VWAP +-1 sd and +-2 sd exist (RVWAP/LVWAP lines are NaN before 02:15 / 09:45 ET). The 12-line set is tested line by line.
2. 'native' here means u = median(h - l) of the previous 100 bricks (floor 0.5 pt, bar-native unit) and the band offset is k*u = 0.25*u; the event is the SECOND consecutive close beyond L + k*u (n = 2, the close before them not beyond), edge only, evaluated against the same bar-j level for all three closes.
3. wrenko_10 brick = max(2, round(10*s_rng)) TICKS (30, 31, 32 ticks on 11-11, 11-12, 11-13), reversal = 2 bricks from the last close with the reversal brick opening one brick back; wicks = raw print extremes since the previous brick; several bricks from one print share known_ts and only the first carries volume/wick; no part=1 brick exists (the unfinished brick is dropped at a session/contract change).
4. Filters/seeds as in the other packs; Supertrend ATR = SMA-seeded rma, EMA100 = ewm(span 100, adjust=False) seeded with the first close of the row.
5. Cooldown for this cell is cd5 = signal bar index >= exit bar + 5 (bars of the row); T0 = flat at 02:00 ET Asia end, no time exit.

Caveats on the scale inputs (verified 2026-12-01, apply to every bar row below):
- The scales come from /mnt/l2/l2vast/_bars/stats_day.parquet (th_bars/stats.py). `rng` there = max over (UTC day file, contract) of (high - low)/4 in points, computed PER UTC DAY FILE and then maximised, so a trading date that straddles two files gets the LARGER PIECE, not the full-date range (td 20261113 stored 897.75, full-date range from the raw trades 912.5; td 20261112 638.5 = full). The stored bars were built with the stored stats_day values: use the stored numbers, do not recompute from raw trades.
- stats_day has NO rows for 20261102-20261104 (no trade day files exist for them; 11-05 follows 10-30), so 'prior 20 dates' means prior 20 ROWS of stats_day, not 20 calendar trading days.
- The scale is per trading date td (sess_id // 10 = ET + 6 h date), identical for every session of that date; it is looked up with np.searchsorted(stats td, bar td) = the row of the same date, whose trailing window uses only EARLIER rows (the date's own volume/range are not in its scale).

### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 1, row wrenko_10, 1587282 bars, row first bar 2023-04-02 18:00:00 ET, last bar 2026-11-13 16:59:50 ET; base LAD_levels_vwap_bands_break_native_55298_both_WITH; filter set ema100+B_supertrend; mask 8194)
- last PASS signal bar of this run = 1585503 (2026-11-13 01:01:13 ET); base signals in eligible Asia bars 19631, pass 9259 (same counts as the pack above if equal to the Counts line)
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
td | trailing-median daily rng (pts) | s_rng | trailing-median daily trade prints | s_ntr | wrenko_10 brick B = max(2, round(10*s_rng)) ticks | 10*s_rng | tick_300 threshold 300*s_ntr | prints per tick_300 bar = ceil(threshold)
20261111 | 583.625 | 3.047650 | 507837.0 | 1.360877 | 30 | 30.4765 | 408.2630 | 409
20261112 | 593.125 | 3.097258 | 507837.0 | 1.360877 | 31 | 30.9726 | 408.2630 | 409
20261113 | 615.875 | 3.216057 | 515820.0 | 1.382269 | 32 | 32.1606 | 414.6807 | 415
```
- reference constants R0: rng R0 = 191.5 pts, n R0 = 373169 prints = median of the first 60 trading dates in stats_day.parquet (td 20230403..20230623); s_x(td) = median(x over the PRIOR 20 stats_day rows that are > 0, needs >= 5 of them else R0) / R0.
Check against the STORED rows (/mnt/l2/l2vast/_bars/wrenko_10/202611.parquet): td | bars | part=1 bars | observed
```
20261111 | 1064 | 0 | |c-o| ticks [30]; min(h-l) 30; share of bricks with vol==0 0.000; share sharing known_ts with the previous brick 0.004
20261112 | 2116 | 0 | |c-o| ticks [31]; min(h-l) 31; share of bricks with vol==0 0.004; share sharing known_ts with the previous brick 0.009
20261113 | 2050 | 0 | |c-o| ticks [32]; min(h-l) 32; share of bricks with vol==0 0.001; share sharing known_ts with the previous brick 0.008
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
bar | close ts ET | T0 ET (prev close) | u=med(h-l,100)shift1 | k*u | VWAP1_U | VWAP1_D | VWAP2_U | VWAP2_D | RVWAP1_U | RVWAP1_D | RVWAP2_U | RVWAP2_D | LVWAP1_U | LVWAP1_D | LVWAP2_U | LVWAP2_D | fired line | LONG | SHORT | base_signal | ema100 | atr10(RMA) | hl2 | bu | bl | fu | fl | st_line | st_dir | b1 ema100(L,S) | b13 supertrend(L,S)
1585444 | 2026-11-12 23:02:18 | 23:01:51 | 15.375 | 3.844 | 28561.48 | 28447.79 | 28618.32 | 28390.95 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28452.95 | 14.186 | 28324.12 | 28366.68 | 28281.57 | 28366.68 | 28311.91 | 28366.68 | -1 | L0S1 | L0S1
1585445 | 2026-11-12 23:03:16 | 23:02:18 | 15.375 | 3.844 | 28561.78 | 28445.97 | 28619.69 | 28388.07 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28450.62 | 14.817 | 28325.50 | 28369.95 | 28281.05 | 28366.68 | 28311.91 | 28366.68 | -1 | L0S1 | L0S1
1585446 | 2026-11-12 23:03:23 | 23:03:16 | 15.375 | 3.844 | 28562.21 | 28443.23 | 28621.71 | 28383.73 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28448.50 | 14.185 | 28339.00 | 28381.56 | 28296.44 | 28366.68 | 28311.91 | 28366.68 | -1 | L0S1 | L0S1
1585447 | 2026-11-12 23:04:07 | 23:03:23 | 15.375 | 3.844 | 28562.21 | 28443.23 | 28621.71 | 28383.73 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28446.57 | 13.967 | 28345.25 | 28387.15 | 28303.35 | 28366.68 | 28311.91 | 28366.68 | -1 | L0S1 | L0S1
1585448 | 2026-11-12 23:04:19 | 23:04:07 | 15.375 | 3.844 | 28562.39 | 28441.02 | 28623.07 | 28380.33 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28444.84 | 13.395 | 28355.38 | 28395.56 | 28315.19 | 28366.68 | 28315.19 | 28366.68 | -1 | L0S1 | L0S1
1585449 | 2026-11-12 23:05:21 | 23:04:19 | 15.375 | 3.844 | 28562.39 | 28441.02 | 28623.07 | 28380.33 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28443.31 | 13.606 | 28359.75 | 28400.57 | 28318.93 | 28366.68 | 28318.93 | 28318.93 | 1 | L0S1 | L1S0
1585450 | 2026-11-12 23:06:31 | 23:05:21 | 15.500 | 3.875 | 28562.37 | 28438.99 | 28624.05 | 28377.30 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28441.48 | 14.445 | 28362.00 | 28405.34 | 28318.66 | 28405.34 | 28318.93 | 28318.93 | 1 | L0S1 | L1S0
1585451 | 2026-11-12 23:07:51 | 23:06:31 | 15.625 | 3.906 | 28562.32 | 28438.25 | 28624.36 | 28376.21 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28439.54 | 14.701 | 28351.75 | 28395.85 | 28307.65 | 28395.85 | 28318.93 | 28318.93 | 1 | L0S1 | L1S0
1585452 | 2026-11-12 23:08:22 | 23:07:51 | 15.625 | 3.906 | 28562.28 | 28436.80 | 28625.02 | 28374.06 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28437.47 | 14.330 | 28340.50 | 28383.49 | 28297.51 | 28383.49 | 28318.93 | 28318.93 | 1 | L0S1 | L1S0
1585453 | 2026-11-12 23:15:28 | 23:08:22 | 15.625 | 3.906 | 28562.29 | 28435.51 | 28625.68 | 28372.12 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28435.76 | 15.272 | 28339.38 | 28385.19 | 28293.56 | 28383.49 | 28318.93 | 28318.93 | 1 | L0S1 | L1S0
1585454 | 2026-11-12 23:15:45 | 23:15:28 | 15.625 | 3.906 | 28562.34 | 28431.12 | 28627.96 | 28365.51 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28434.25 | 14.745 | 28354.25 | 28398.49 | 28310.01 | 28383.49 | 28318.93 | 28318.93 | 1 | L0S1 | L1S0
1585455 | 2026-11-12 23:16:39 | 23:15:45 | 15.500 | 3.875 | 28562.34 | 28431.12 | 28627.96 | 28365.51 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28432.45 | 15.521 | 28354.50 | 28401.06 | 28307.94 | 28383.49 | 28318.93 | 28318.93 | 1 | L0S1 | L1S0
1585456 | 2026-11-12 23:19:31 | 23:16:39 | 15.625 | 3.906 | 28562.23 | 28430.07 | 28628.32 | 28363.98 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28431.00 | 15.944 | 28349.38 | 28397.21 | 28301.54 | 28383.49 | 28318.93 | 28318.93 | 1 | L0S1 | L1S0
1585457 | 2026-11-12 23:21:19 | 23:19:31 | 15.750 | 3.938 | 28562.10 | 28428.15 | 28629.08 | 28361.17 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28429.74 | 15.899 | 28361.50 | 28409.20 | 28313.80 | 28383.49 | 28318.93 | 28318.93 | 1 | L0S1 | L1S0
1585458 | 2026-11-12 23:21:22 | 23:21:19 | 15.625 | 3.906 | 28561.96 | 28427.09 | 28629.40 | 28359.66 | . | . | . | . | . | . | . | . | VWAP2__D | 1 | 0 | 1 | 28428.66 | 15.159 | 28371.50 | 28416.98 | 28326.02 | 28383.49 | 28326.02 | 28326.02 | 1 | L0S1 | L1S0
1585459 | 2026-11-12 23:23:15 | 23:21:22 | 15.625 | 3.906 | 28561.96 | 28427.09 | 28629.40 | 28359.66 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28427.28 | 15.693 | 28368.75 | 28415.83 | 28321.67 | 28383.49 | 28326.02 | 28326.02 | 1 | L0S1 | L1S0
1585460 | 2026-11-12 23:25:00 | 23:23:15 | 15.750 | 3.938 | 28561.62 | 28425.58 | 28629.65 | 28357.56 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28425.78 | 15.399 | 28357.38 | 28403.57 | 28311.18 | 28383.49 | 28326.02 | 28326.02 | 1 | L0S1 | L1S0
1585461 | 2026-11-12 23:28:15 | 23:25:00 | 15.625 | 3.906 | 28561.49 | 28424.66 | 28629.90 | 28356.25 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28424.62 | 15.634 | 28358.38 | 28405.28 | 28311.47 | 28383.49 | 28326.02 | 28326.02 | 1 | L0S1 | L1S0
1585462 | 2026-11-12 23:28:33 | 23:28:15 | 15.625 | 3.906 | 28561.30 | 28423.41 | 28630.24 | 28354.46 | . | . | . | . | . | . | . | . | VWAP2__D | 1 | 0 | 1 | 28423.64 | 14.871 | 28371.25 | 28415.86 | 28326.64 | 28383.49 | 28326.64 | 28326.64 | 1 | L0S1 | L1S0
1585463 | 2026-11-12 23:31:27 | 23:28:33 | 15.625 | 3.906 | 28561.30 | 28423.41 | 28630.24 | 28354.46 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28422.37 | 15.684 | 28370.25 | 28417.30 | 28323.20 | 28383.49 | 28326.64 | 28326.64 | 1 | L0S1 | L1S0
1585464 | 2026-11-12 23:32:31 | 23:31:27 | 15.625 | 3.906 | 28561.01 | 28422.34 | 28630.34 | 28353.01 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28421.43 | 15.840 | 28366.62 | 28414.15 | 28319.10 | 28383.49 | 28326.64 | 28326.64 | 1 | L0S1 | L1S0
1585465 | 2026-11-12 23:32:42 | 23:32:31 | 15.750 | 3.938 | 28560.91 | 28421.89 | 28630.42 | 28352.38 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28420.68 | 15.106 | 28379.00 | 28424.32 | 28333.68 | 28383.49 | 28333.68 | 28333.68 | 1 | L0S1 | L1S0
1585466 | 2026-11-12 23:40:05 | 23:32:42 | 15.625 | 3.906 | 28560.91 | 28421.89 | 28630.42 | 28352.38 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28419.62 | 15.596 | 28377.00 | 28423.79 | 28330.21 | 28383.49 | 28333.68 | 28333.68 | 1 | L0S1 | L1S0
1585467 | 2026-11-12 23:40:36 | 23:40:05 | 15.750 | 3.938 | 28560.15 | 28419.71 | 28630.38 | 28349.48 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28418.42 | 14.961 | 28363.62 | 28408.51 | 28318.74 | 28383.49 | 28333.68 | 28333.68 | 1 | L0S1 | L1S0
1585468 | 2026-11-12 23:41:35 | 23:40:36 | 15.625 | 3.906 | 28560.15 | 28419.71 | 28630.38 | 28349.48 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28417.09 | 14.565 | 28356.75 | 28400.44 | 28313.06 | 28383.49 | 28333.68 | 28333.68 | 1 | L0S1 | L1S0
1585469 | 2026-11-12 23:46:02 | 23:41:35 | 15.500 | 3.875 | 28560.02 | 28419.11 | 28630.47 | 28348.65 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28416.11 | 14.883 | 28358.38 | 28403.03 | 28313.72 | 28383.49 | 28333.68 | 28333.68 | 1 | L0S1 | L1S0
1585470 | 2026-11-12 23:46:27 | 23:46:02 | 15.500 | 3.875 | 28559.60 | 28417.04 | 28630.87 | 28345.77 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28415.30 | 14.320 | 28371.88 | 28414.84 | 28328.91 | 28383.49 | 28333.68 | 28333.68 | 1 | L0S1 | L1S0
1585471 | 2026-11-12 23:50:30 | 23:46:27 | 15.500 | 3.875 | 28559.60 | 28417.04 | 28630.87 | 28345.77 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28414.66 | 14.888 | 28373.25 | 28417.91 | 28328.59 | 28383.49 | 28333.68 | 28333.68 | 1 | L0S1 | L1S0
1585472 | 2026-11-12 23:51:14 | 23:50:30 | 15.500 | 3.875 | 28559.24 | 28415.97 | 28630.88 | 28344.34 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28414.20 | 15.049 | 28383.00 | 28428.15 | 28337.85 | 28383.49 | 28337.85 | 28337.85 | 1 | L0S1 | L1S0
1585473 | 2026-11-12 23:52:33 | 23:51:14 | 15.500 | 3.875 | 28559.14 | 28415.71 | 28630.85 | 28343.99 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28413.90 | 14.669 | 28393.62 | 28437.63 | 28349.62 | 28437.63 | 28349.62 | 28349.62 | 1 | L0S1 | L1S0
1585474 | 2026-11-12 23:55:11 | 23:52:33 | 15.500 | 3.875 | 28558.83 | 28415.11 | 28630.69 | 28343.25 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28413.30 | 14.827 | 28391.38 | 28435.86 | 28346.89 | 28435.86 | 28349.62 | 28349.62 | 1 | L0S1 | L1S0
1585475 | 2026-11-12 23:57:07 | 23:55:11 | 15.500 | 3.875 | 28558.49 | 28414.53 | 28630.46 | 28342.56 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28412.54 | 14.945 | 28383.25 | 28428.08 | 28338.42 | 28428.08 | 28349.62 | 28349.62 | 1 | L0S1 | L1S0
1585476 | 2026-11-12 23:57:49 | 23:57:07 | 15.500 | 3.875 | 28558.30 | 28414.15 | 28630.37 | 28342.08 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28411.65 | 14.600 | 28372.25 | 28416.05 | 28328.45 | 28416.05 | 28349.62 | 28349.62 | 1 | L0S1 | L1S0
1585477 | 2026-11-12 23:58:25 | 23:57:49 | 15.500 | 3.875 | 28558.30 | 28414.15 | 28630.37 | 28342.08 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28410.61 | 14.240 | 28364.50 | 28407.22 | 28321.78 | 28407.22 | 28349.62 | 28349.62 | 1 | L0S1 | L1S0
1585478 | 2026-11-13 00:00:21 | 23:58:25 | 15.500 | 3.875 | 28558.09 | 28413.57 | 28630.35 | 28341.31 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28409.43 | 14.791 | 28361.12 | 28405.50 | 28316.75 | 28405.50 | 28349.62 | 28349.62 | 1 | L0S1 | L1S0
1585479 | 2026-11-13 00:04:07 | 00:00:21 | 15.625 | 3.906 | 28557.80 | 28412.59 | 28630.40 | 28339.98 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28408.60 | 15.137 | 28358.12 | 28403.54 | 28312.71 | 28403.54 | 28349.62 | 28349.62 | 1 | L0S1 | L1S0
1585480 | 2026-11-13 00:09:59 | 00:04:07 | 15.750 | 3.938 | 28557.27 | 28410.52 | 28630.64 | 28337.15 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28407.94 | 15.873 | 28364.00 | 28411.62 | 28316.38 | 28403.54 | 28349.62 | 28349.62 | 1 | L0S1 | L1S0
1585481 | 2026-11-13 00:11:32 | 00:09:59 | 15.750 | 3.938 | 28556.90 | 28409.31 | 28630.70 | 28335.52 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28407.45 | 16.011 | 28374.62 | 28422.66 | 28326.59 | 28403.54 | 28349.62 | 28349.62 | 1 | L0S1 | L1S0
1585482 | 2026-11-13 00:13:43 | 00:11:32 | 15.750 | 3.938 | 28556.71 | 28408.83 | 28630.65 | 28334.89 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28406.65 | 16.160 | 28374.12 | 28422.60 | 28325.65 | 28403.54 | 28349.62 | 28349.62 | 1 | L0S1 | L1S0
1585483 | 2026-11-13 00:18:21 | 00:13:43 | 15.750 | 3.938 | 28556.55 | 28408.48 | 28630.59 | 28334.44 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28405.71 | 16.494 | 28369.00 | 28418.48 | 28319.52 | 28403.54 | 28349.62 | 28349.62 | 1 | L0S1 | L1S0
1585484 | 2026-11-13 00:18:28 | 00:18:21 | 15.875 | 3.969 | 28556.27 | 28407.78 | 28630.52 | 28333.53 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28404.63 | 15.695 | 28355.50 | 28402.58 | 28308.42 | 28402.58 | 28349.62 | 28349.62 | 1 | L0S1 | L1S0
1585485 | 2026-11-13 00:19:38 | 00:18:28 | 15.875 | 3.969 | 28556.27 | 28407.78 | 28630.52 | 28333.53 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28403.42 | 15.425 | 28349.75 | 28396.03 | 28303.47 | 28396.03 | 28349.62 | 28396.03 | -1 | L0S1 | L0S1
1585486 | 2026-11-13 00:24:00 | 00:19:38 | 15.875 | 3.969 | 28556.10 | 28407.16 | 28630.57 | 28332.70 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28402.07 | 16.008 | 28345.88 | 28393.90 | 28297.85 | 28393.90 | 28297.85 | 28393.90 | -1 | L0S1 | L0S1
1585487 | 2026-11-13 00:30:20 | 00:24:00 | 15.875 | 3.969 | 28555.36 | 28403.87 | 28631.10 | 28328.12 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28400.59 | 16.557 | 28337.00 | 28386.67 | 28287.33 | 28386.67 | 28297.85 | 28386.67 | -1 | L0S1 | L0S1
1585488 | 2026-11-13 00:32:30 | 00:30:20 | 16.000 | 4.000 | 28554.80 | 28401.31 | 28631.54 | 28324.56 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28398.98 | 16.051 | 28325.00 | 28373.15 | 28276.85 | 28373.15 | 28297.85 | 28373.15 | -1 | L0S1 | L0S1
1585489 | 2026-11-13 00:36:03 | 00:32:30 | 16.000 | 4.000 | 28554.37 | 28398.73 | 28632.19 | 28320.90 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28397.72 | 16.571 | 28324.62 | 28374.34 | 28274.91 | 28373.15 | 28297.85 | 28373.15 | -1 | L0S1 | L0S1
1585490 | 2026-11-13 00:36:08 | 00:36:03 | 16.125 | 4.031 | 28554.02 | 28396.40 | 28632.82 | 28317.60 | . | . | . | . | . | . | . | . | VWAP2__D | 1 | 0 | 1 | 28396.64 | 15.814 | 28338.75 | 28386.19 | 28291.31 | 28373.15 | 28297.85 | 28373.15 | -1 | L0S1 | L0S1
1585491 | 2026-11-13 00:37:20 | 00:36:08 | 16.125 | 4.031 | 28554.02 | 28396.40 | 28632.82 | 28317.60 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28395.26 | 15.933 | 28335.50 | 28383.30 | 28287.70 | 28373.15 | 28297.85 | 28373.15 | -1 | L0S1 | L0S1
1585492 | 2026-11-13 00:37:48 | 00:37:20 | 16.125 | 4.031 | 28553.87 | 28395.79 | 28632.90 | 28316.75 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28393.76 | 15.189 | 28323.25 | 28368.82 | 28277.68 | 28368.82 | 28297.85 | 28368.82 | -1 | L0S1 | L0S1
1585493 | 2026-11-13 00:40:38 | 00:37:48 | 16.000 | 4.000 | 28553.87 | 28395.79 | 28632.90 | 28316.75 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28392.60 | 15.745 | 28324.88 | 28372.11 | 28277.64 | 28368.82 | 28297.85 | 28368.82 | -1 | L0S1 | L0S1
1585494 | 2026-11-13 00:47:05 | 00:40:38 | 16.125 | 4.031 | 28553.62 | 28394.39 | 28633.23 | 28314.78 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28391.15 | 16.321 | 28329.50 | 28378.46 | 28280.54 | 28368.82 | 28297.85 | 28368.82 | -1 | L0S1 | L0S1
1585495 | 2026-11-13 00:47:26 | 00:47:05 | 16.125 | 4.031 | 28553.02 | 28391.88 | 28633.60 | 28311.30 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28389.56 | 15.489 | 28315.25 | 28361.72 | 28268.78 | 28361.72 | 28297.85 | 28361.72 | -1 | L0S1 | L0S1
1585496 | 2026-11-13 00:50:21 | 00:47:26 | 16.000 | 4.000 | 28553.02 | 28391.88 | 28633.60 | 28311.30 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28387.86 | 15.315 | 28310.12 | 28356.07 | 28264.18 | 28356.07 | 28297.85 | 28356.07 | -1 | L0S1 | L0S1
1585497 | 2026-11-13 00:51:31 | 00:50:21 | 15.750 | 3.938 | 28552.66 | 28389.50 | 28634.23 | 28307.92 | . | . | . | . | . | . | . | . | VWAP2__D | 0 | 1 | -1 | 28386.02 | 14.933 | 28301.00 | 28345.80 | 28256.20 | 28345.80 | 28297.85 | 28345.80 | -1 | L0S1 | L0S1
1585498 | 2026-11-13 00:54:27 | 00:51:31 | 15.750 | 3.938 | 28552.49 | 28388.15 | 28634.66 | 28305.98 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28384.07 | 14.665 | 28293.38 | 28337.37 | 28249.38 | 28337.37 | 28249.38 | 28337.37 | -1 | L0S1 | L0S1
1585499 | 2026-11-13 00:55:00 | 00:54:27 | 15.750 | 3.938 | 28552.20 | 28385.23 | 28635.69 | 28301.74 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28381.99 | 14.324 | 28284.88 | 28327.85 | 28241.90 | 28327.85 | 28249.38 | 28327.85 | -1 | L0S1 | L0S1
1585500 | 2026-11-13 00:55:37 | 00:55:00 | 15.500 | 3.875 | 28552.11 | 28383.89 | 28636.21 | 28299.78 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28379.80 | 14.016 | 28276.88 | 28318.92 | 28234.83 | 28318.92 | 28249.38 | 28318.92 | -1 | L0S1 | L0S1
1585501 | 2026-11-13 00:57:29 | 00:55:37 | 15.500 | 3.875 | 28552.11 | 28383.89 | 28636.21 | 28299.78 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28377.96 | 15.015 | 28276.00 | 28321.04 | 28230.96 | 28318.92 | 28249.38 | 28318.92 | -1 | L0S1 | L0S1
1585502 | 2026-11-13 01:00:28 | 00:57:29 | 15.500 | 3.875 | 28551.87 | 28378.75 | 28638.43 | 28292.19 | . | . | . | . | . | . | . | . | . | 0 | 0 | 0 | 28375.85 | 15.888 | 28282.88 | 28330.54 | 28235.21 | 28318.92 | 28249.38 | 28318.92 | -1 | L0S1 | L0S1
1585503 | 2026-11-13 01:01:13 | 01:00:28 | 15.750 | 3.938 | 28551.55 | 28376.22 | 28639.22 | 28288.55 | . | . | . | . | . | . | . | . | VWAP2__D | 0 | 1 | -1 | 28373.62 | 15.224 | 28267.88 | 28313.55 | 28222.20 | 28313.55 | 28249.38 | 28313.55 | -1 | L0S1 | L0S1
```
(`LONG`/`SHORT` = event on any line before the both-sides drop; base_signal = after it. Lines show '.' when NaN. All 12 columns are the values at the bar's T0.)

## EX-PACKS ADDENDUM 2 (03:58Z 2026-12-01): range scale rule and line-store check (answers to DIRECTIVE_20261201_0358Z items 2-3; full text and tables in autopilot/KO_SCALE_AND_PRINT_COUNT.md)
- stored stats_day.rng = (max px - min px)/4 in POINTS of the LARGER UTC-day-file piece per (file, contract) (a trading date straddles two UTC files; the pre-00:00-UTC piece, first 1-2 h of Asia, is usually the smaller); it is <= the full trading-date range (equal on 6 of 10 dates 10-28..11-13, 0.76 at worst, 11-06). s_rng = median(prior 20 stored rows)/191.5; brick/theta ticks = max(2, round(10*s_rng)) = 30, 31, 32 on 11-11, 11-12, 11-13 (35 ticks on 11-13 if the full-range rule were used).
- The live 5.0927 (= median daily range 975 pts) cannot be reproduced on identical dates: the same 20-row median is 616 (stored rule) or 661 (full rule) to 11-13; the store has no NQ data after 11-13. Compare NT daily high-low for 11-05..11-13 with the 'full' column in the page to settle basis vs dates.
- The VWAP +-1/+-2 sd lines of this pack (18:00 ET anchor, 1-minute typical price x volume, read at T0 = floor of the previous bar's known time, index = last minute start <= T0) come from the same fd_levels.py build and the same read rule as the VWAP0 line that live book L9c2622b0 reads; L9c2622b0 does not read the sd lines, so the relay adds sd from the same cumulative sums.

## EX-PACKS ADDENDUM 3 (05:04Z): the stored scale table was FROZEN 2025-11-07..2026-04-30 (no stats_day rows for 122 trade dates; every bar of those dates used the 2025-11-06 scale: wrenko_10 / dchg_10 = 19 ticks for six months, 26 ticks end of May 2026, 30-32 ticks in Nov). P1 and the start of P0/end of P2 of this pack were measured on frozen-size bars; see autopilot/KO_SCALE_AND_PRINT_COUNT.md section D. Re-run on a repaired table before using the P1 numbers as the live expectation.
