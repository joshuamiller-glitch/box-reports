# KO_PACK_2: BOTH12: 300-tick bars, VWAP-band break (both sides) + EMA500 + vol regime 800/1.5 + parabolic SAR, wide 12 / 60 (EX-OOS, 2026-12-01; research only, nothing on live/execution servers)

**EX-PACKS 2026-12-01: code-level definitions (pseudo-code copied from the module source, constants, seeds, session rules, scale values on 3 recent dates, extended 60-bar vectors) are in the section 'EX-PACKS CODE-LEVEL DEFINITIONS' at the END of this page.**

Status: CANDIDATE from the knock-out programme: chosen on P0 (2026-05-13..11-13) from the Asia ladder population, passes net > 0 and >= 60% of P0 net per session in P1 and P2; positive in P3, P4 and in both worst NQ quarters on the EXACT engine. Selected after seeing all periods, long-biased drift controls on KNOCKOUT_BOTH_SIDED_ASIA.md apply; not yet a build decision.

## Exact-engine record (set TL3_HF_BOTH12_tick_300, 1 lot, book MF1, fee $4.84/trade; runs end 2026-10-30)
| period | trades | net $ | max DD $ | return/DD | longs net $ | shorts net $ | tape net $ |
|---|---|---|---|---|---|---|---|
| P0 | 311 | 13,295 | 5,213 | 2.6 | 4,570 | 8,725 | 15,103 |
| P1 | 249 | 14,145 | 5,647 | 2.5 | 5,345 | 8,799 | 14,325 |
| P2 | 214 | 9,944 | 5,771 | 1.7 | 6,796 | 3,148 | 12,299 |
| P3 | 233 | 13,982 | 3,489 | 4.0 | 9,306 | 4,676 | 15,925 |
| P4 | 190 | 5,985 | 4,211 | 1.4 | -65 | 6,051 | 5,231 |

Worst NQ quarters: Aug-Oct 2023 net $7,018; Jan-Mar 2025 net $7,339. Rows: P0 2026-05-13..11-13, P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12 (P0 exact ends 10-30).

## Definitions (from EX-HF HF_BOTH_PACK_DEFS.md)
Cell: row `tick_300`, base `LAD_bands_vwap_break_native_35136_both_WITH`, filter set `ema500+vr800_1.5+B_psar`, bracket `c_t12_s60_cd1`.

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
- module `th_grid/trig_bands_vwap.py`, `signal_fn(b, par)`, par = {"clk": 6, "k": 1.0} with variant = `break_native`, mode `both`, side convention of this cell: WITH (as the module emits); base tag `LAD_bands_vwap_break_native_35136_both_WITH`
- module docstring:
```

```
- row `tick_300`: 1157554 bars
### Filters (mask M = 66568 binary 0b10000010000001000; a signal passes iff (word & M) == M; word = WL for long, WS for short)
- bit 3: close vs EMA500
- bit 10: volatility regime: ATR14 (Wilder alpha 1/14) / ATR800 (Wilder alpha 1/800) <= 1.5 (same for both sides)
- bit 16: second trigger state trig_trend_psar: module.state_fn(b, DEFAULTS) == +1 long / -1 short; DEFAULTS={"variant": "flip", "af0": 0.02, "step": 0.02, "max": 0.2}
- state is read at the SIGNAL BAR itself (index bar_idx = the bar whose closing print revealed the signal, known_ts); no look-ahead beyond that bar; part bars: only bars with part_ok & sess_ok & session code 0 (Asia) are eligible.
### Bracket / trade control (cell `c_t12_s60_cd1`)
- family c: target 12 pt, stop 60 pt, time exit 0 min (0 = none, session end 02:00 ET flat), cooldown 1 completed bars after an exit, one position at a time, 1 lot; entry = first print >= known_ts + 1 s + measured slip (hf_core walk), stop fills at the first print at/through the level, target needs a print 1 tick THROUGH (HF_TGT_OFF=1); fee $4.84 per lot.
### Counts
- signals of the base trigger in Asia eligible bars: 7136; PASS the filter mask: 2773; trades in the tape list: 1643
### Last 30 PASSING signals, then the last 30 BLOCKED signals (state of each required condition; TAKEN = a trade exists in the tape list for that bar, else cooldown / open position / session rule)
```
2026-10-26 19:28:07 bar 1141855 side +1 o/h/l/c 29475.00/29497.00/29474.50/29496.75 dlt 12 vw 29466.63 ema100 29458.73 ema200 29465.75 ema500 29458.55 atr14 19.036 atr800 13.505 vr800 1.410 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-10-26 19:35:40 bar 1141858 side +1 o/h/l/c 29496.50/29525.00/29493.00/29525.00 dlt 100 vw 29472.17 ema100 29461.74 ema200 29467.06 ema500 29459.17 atr14 20.174 atr800 13.546 vr800 1.489 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-10-26 21:23:45 bar 1141900 side -1 o/h/l/c 29481.75/29487.75/29466.25/29468.75 dlt -89 vw 29520.05 ema100 29506.18 ema200 29492.69 ema500 29472.10 atr14 19.817 atr800 13.917 vr800 1.424 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-10-27 19:28:22 bar 1142995 side +1 o/h/l/c 29819.00/29842.75/29818.25/29841.00 dlt 181 vw 29817.19 ema100 29814.47 ema200 29812.74 ema500 29773.21 atr14 15.593 atr800 12.288 vr800 1.269 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-10-27 22:39:58 bar 1143057 side +1 o/h/l/c 29858.75/29877.00/29856.50/29873.75 dlt -29 vw 29844.18 ema100 29843.15 ema200 29831.12 ema500 29790.31 atr14 17.151 atr800 12.728 vr800 1.348 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-10-28 01:56:51 bar 1143098 side +1 o/h/l/c 29906.50/29918.75/29901.50/29914.75 dlt 65 vw 29867.90 ema100 29882.46 ema200 29858.75 ema500 29808.89 atr14 16.026 atr800 12.903 vr800 1.242 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-10-28 21:31:02 bar 1144329 side -1 o/h/l/c 29670.00/29672.25/29646.75/29647.75 dlt -172 vw 29692.11 ema100 29717.50 ema200 29764.54 ema500 29827.22 atr14 24.743 atr800 16.718 vr800 1.480 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-10-29 18:40:32 bar 1145843 side -1 o/h/l/c 29106.00/29106.25/29085.00/29086.25 dlt -113 vw 29123.33 ema100 29212.95 ema200 29284.69 ema500 29394.61 atr14 23.186 atr800 15.987 vr800 1.450 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-10-29 20:20:40 bar 1145882 side -1 o/h/l/c 29068.75/29080.00/29057.00/29062.00 dlt -36 vw 29095.49 ema100 29143.29 ema200 29219.52 ema500 29349.45 atr14 24.249 atr800 16.312 vr800 1.487 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-10-29 22:32:26 bar 1145979 side -1 o/h/l/c 28891.00/28891.00/28872.25/28873.00 dlt -24 vw 28977.27 ema100 28923.79 ema200 29019.15 ema500 29206.28 atr14 18.615 atr800 16.710 vr800 1.114 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-11-08 20:43:34 bar 1150810 side +1 o/h/l/c 27095.00/27117.00/27091.75/27100.75 dlt -45 vw 27019.71 ema100 27028.16 ema200 27052.41 ema500 27098.85 atr14 34.772 atr800 24.480 vr800 1.420 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-11-09 20:06:28 bar 1152251 side -1 o/h/l/c 28014.75/28014.75/27976.00/27976.00 dlt -133 vw 28039.27 ema100 28029.61 ema200 28032.09 ema500 27992.65 atr14 25.441 atr800 17.212 vr800 1.478 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-11-09 21:42:43 bar 1152281 side -1 o/h/l/c 28001.00/28006.75/27976.00/27986.75 dlt -43 vw 28021.33 ema100 28017.30 ema200 28024.10 ema500 27993.55 atr14 25.901 atr800 17.602 vr800 1.472 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-11-09 21:56:00 bar 1152284 side -1 o/h/l/c 28001.25/28009.25/27987.00/27988.25 dlt -49 vw 28020.53 ema100 28016.37 ema200 28023.43 ema500 27993.64 atr14 26.278 atr800 17.641 vr800 1.490 | b3=ok b10=ok b16=ok | PASS -
2026-11-09 22:11:57 bar 1152287 side -1 o/h/l/c 27989.25/27989.25/27961.75/27962.00 dlt -31 vw 28018.80 ema100 28013.98 ema200 28022.01 ema500 27993.42 atr14 25.495 atr800 17.658 vr800 1.444 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-11-10 18:18:58 bar 1153540 side +1 o/h/l/c 27925.00/27942.75/27913.50/27928.50 dlt -11 vw 27889.71 ema100 27846.56 ema200 27804.91 ema500 27768.23 atr14 22.066 atr800 18.650 vr800 1.183 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-11-10 18:38:31 bar 1153545 side +1 o/h/l/c 27948.00/27964.00/27941.00/27964.00 dlt 72 vw 27918.52 ema100 27856.56 ema200 27812.06 ema500 27771.86 atr14 24.337 atr800 18.717 vr800 1.300 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-11-10 19:30:09 bar 1153556 side +1 o/h/l/c 27955.75/27975.50/27954.50/27975.25 dlt 315 vw 27936.04 ema100 27875.39 ema200 27826.63 ema500 27779.61 atr14 24.889 atr800 18.801 vr800 1.324 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-11-10 20:21:38 bar 1153575 side +1 o/h/l/c 28005.00/28032.75/28000.00/28032.75 dlt 127 vw 27965.28 ema100 27914.64 ema200 27856.52 ema500 27795.69 atr14 24.462 atr800 18.904 vr800 1.294 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-11-12 00:02:36 bar 1154820 side -1 o/h/l/c 28214.25/28219.00/28200.00/28200.00 dlt -11 vw 28247.02 ema100 28274.15 ema200 28321.83 ema500 28400.12 atr14 24.262 atr800 17.388 vr800 1.395 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-11-12 00:12:44 bar 1154823 side -1 o/h/l/c 28204.25/28208.00/28176.25/28176.50 dlt -106 vw 28245.94 ema100 28269.58 ema200 28318.10 ema500 28397.68 atr14 24.330 atr800 17.414 vr800 1.397 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-11-12 01:34:57 bar 1154845 side -1 o/h/l/c 28189.50/28190.75/28172.00/28176.50 dlt -8 vw 28235.63 ema100 28235.37 ema200 28289.32 ema500 28378.65 atr14 23.466 atr800 17.590 vr800 1.334 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-11-12 01:45:57 bar 1154848 side -1 o/h/l/c 28201.50/28202.50/28176.00/28184.75 dlt -87 vw 28234.82 ema100 28233.02 ema200 28286.53 ema500 28376.46 atr14 23.290 atr800 17.608 vr800 1.323 | b3=ok b10=ok b16=ok | PASS -
2026-11-12 18:30:05 bar 1156044 side +1 o/h/l/c 28467.25/28498.00/28464.50/28497.50 dlt 100 vw 28463.65 ema100 28401.09 ema200 28397.99 ema500 28411.87 atr14 22.749 atr800 18.028 vr800 1.262 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-11-12 19:01:47 bar 1156062 side +1 o/h/l/c 28551.00/28579.75/28551.00/28578.00 dlt 18 vw 28521.12 ema100 28445.46 ema200 28422.63 ema500 28421.28 atr14 23.983 atr800 18.143 vr800 1.322 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-11-12 19:15:58 bar 1156067 side +1 o/h/l/c 28568.00/28593.00/28567.50/28590.75 dlt 103 vw 28529.21 ema100 28457.35 ema200 28429.83 ema500 28424.23 atr14 23.981 atr800 18.178 vr800 1.319 | b3=ok b10=ok b16=ok | PASS -
2026-11-12 20:22:06 bar 1156091 side +1 o/h/l/c 28544.50/28564.50/28544.50/28560.75 dlt 80 vw 28518.62 ema100 28474.93 ema200 28445.58 ema500 28431.51 atr14 25.686 atr800 18.360 vr800 1.399 | b3=ok b10=ok b16=ok | PASS TAKEN
2026-11-12 20:36:46 bar 1156096 side +1 o/h/l/c 28547.50/28566.75/28532.25/28565.50 dlt 52 vw 28521.33 ema100 28482.35 ema200 28450.81 ema500 28433.91 atr14 25.530 atr800 18.400 vr800 1.388 | b3=ok b10=ok b16=ok | PASS -
2026-11-12 20:53:27 bar 1156100 side +1 o/h/l/c 28558.00/28573.25/28558.00/28568.00 dlt 88 vw 28523.48 ema100 28488.00 ema200 28454.92 ema500 28435.85 atr14 23.746 atr800 18.402 vr800 1.290 | b3=ok b10=ok b16=ok | PASS -
2026-11-12 21:03:41 bar 1156102 side +1 o/h/l/c 28559.50/28582.25/28559.50/28576.75 dlt 54 vw 28524.81 ema100 28491.16 ema200 28457.17 ema500 28436.90 atr14 22.962 atr800 18.400 vr800 1.248 | b3=ok b10=ok b16=ok | PASS -
--- blocked ---
2026-11-08 18:02:39 bar 1150700 side +1 o/h/l/c 26881.50/26940.50/26837.25/26924.25 dlt 47 vw 26884.61 ema100 27079.08 ema200 27108.57 ema500 27138.66 atr14 46.146 atr800 21.874 vr800 2.110 | b3=NO b10=NO b16=NO | BLOCK -
2026-11-08 18:21:32 bar 1150716 side +1 o/h/l/c 27121.50/27198.50/27112.75/27194.25 dlt 228 vw 27027.98 ema100 27084.15 ema200 27106.64 ema500 27135.91 atr14 49.057 atr800 22.451 vr800 2.185 | b3=ok b10=NO b16=ok | BLOCK -
2026-11-08 18:32:44 bar 1150721 side +1 o/h/l/c 27129.75/27171.25/27122.50/27165.00 dlt -49 vw 27051.03 ema100 27090.87 ema200 27108.99 ema500 27136.28 atr14 48.231 atr800 22.600 vr800 2.134 | b3=ok b10=NO b16=ok | BLOCK -
2026-11-08 18:50:48 bar 1150734 side -1 o/h/l/c 26950.75/26950.75/26910.50/26928.50 dlt -37 vw 27038.85 ema100 27070.68 ema200 27096.28 ema500 27129.67 atr14 46.739 atr800 22.981 vr800 2.034 | b3=ok b10=NO b16=ok | BLOCK -
2026-11-08 19:38:24 bar 1150763 side -1 o/h/l/c 26936.50/26940.00/26882.25/26890.25 dlt -172 vw 27015.81 ema100 27032.27 ema200 27067.92 ema500 27113.69 atr14 46.812 atr800 23.886 vr800 1.960 | b3=ok b10=NO b16=ok | BLOCK -
2026-11-08 19:58:07 bar 1150777 side +1 o/h/l/c 27071.25/27105.00/27070.75/27105.00 dlt 83 vw 27014.67 ema100 27028.98 ema200 27061.21 ema500 27108.32 atr14 37.651 atr800 24.056 vr800 1.565 | b3=NO b10=NO b16=ok | BLOCK -
2026-11-08 20:16:43 bar 1150792 side -1 o/h/l/c 26970.75/26971.50/26943.75/26943.75 dlt 96 vw 27024.54 ema100 27040.59 ema200 27063.32 ema500 27106.55 atr14 36.443 atr800 24.268 vr800 1.502 | b3=ok b10=NO b16=ok | BLOCK -
2026-11-08 23:01:42 bar 1150866 side +1 o/h/l/c 27207.50/27242.75/27205.75/27220.50 dlt 26 vw 27087.36 ema100 27169.82 ema200 27130.45 ema500 27125.47 atr14 27.660 atr800 24.730 vr800 1.119 | b3=ok b10=ok b16=NO | BLOCK -
2026-11-09 18:31:57 bar 1152221 side -1 o/h/l/c 28033.00/28049.75/28017.75/28021.75 dlt -82 vw 28051.09 ema100 28028.53 ema200 28031.69 ema500 27987.29 atr14 20.658 atr800 16.905 vr800 1.222 | b3=NO b10=ok b16=ok | BLOCK -
2026-11-09 18:38:15 bar 1152223 side -1 o/h/l/c 28055.75/28066.25/28032.00/28035.25 dlt -111 vw 28049.19 ema100 28029.19 ema200 28031.96 ema500 27987.75 atr14 22.762 atr800 16.952 vr800 1.343 | b3=NO b10=ok b16=ok | BLOCK -
2026-11-09 18:51:27 bar 1152225 side +1 o/h/l/c 28050.25/28067.75/28050.25/28063.00 dlt 106 vw 28050.03 ema100 28030.30 ema200 28032.47 ema500 27988.31 atr14 22.154 atr800 16.956 vr800 1.307 | b3=ok b10=ok b16=NO | BLOCK -
2026-11-09 19:31:51 bar 1152236 side -1 o/h/l/c 28060.00/28061.50/28024.50/28035.00 dlt -96 vw 28061.10 ema100 28038.07 ema200 28036.39 ema500 27991.84 atr14 24.346 atr800 17.075 vr800 1.426 | b3=NO b10=ok b16=ok | BLOCK -
2026-11-09 20:29:21 bar 1152263 side -1 o/h/l/c 27994.75/27998.25/27978.00/27985.75 dlt -36 vw 28026.64 ema100 28020.66 ema200 28027.04 ema500 27992.39 atr14 27.791 atr800 17.411 vr800 1.596 | b3=ok b10=NO b16=NO | BLOCK -
2026-11-09 20:36:42 bar 1152266 side -1 o/h/l/c 28003.75/28012.50/27981.25/27981.25 dlt -61 vw 28024.36 ema100 28018.74 ema200 28025.88 ema500 27992.34 atr14 28.224 atr800 17.458 vr800 1.617 | b3=ok b10=NO b16=NO | BLOCK -
2026-11-10 20:15:14 bar 1153573 side +1 o/h/l/c 27987.75/28013.00/27985.00/28007.50 dlt 67 vw 27962.93 ema100 27910.41 ema200 27853.25 ema500 27793.90 atr14 24.446 atr800 18.890 vr800 1.294 | b3=ok b10=ok b16=NO | BLOCK -
2026-11-10 21:09:30 bar 1153600 side +1 o/h/l/c 28075.75/28084.50/28063.00/28080.00 dlt -70 vw 28010.70 ema100 27983.58 ema200 27907.97 ema500 27823.57 atr14 21.172 atr800 18.919 vr800 1.119 | b3=ok b10=ok b16=NO | BLOCK -
2026-11-10 21:19:36 bar 1153603 side +1 o/h/l/c 28077.00/28088.75/28069.75/28085.00 dlt -24 vw 28013.42 ema100 27989.27 ema200 27913.10 ema500 27826.64 atr14 20.845 atr800 18.921 vr800 1.102 | b3=ok b10=ok b16=NO | BLOCK -
2026-11-11 18:02:32 bar 1154695 side +1 o/h/l/c 28260.00/28319.25/28250.50/28311.00 dlt 83 vw 28230.87 ema100 28452.39 ema200 28489.79 ema500 28497.10 atr14 39.981 atr800 15.426 vr800 2.592 | b3=NO b10=NO b16=ok | BLOCK -
2026-11-11 18:09:13 bar 1154702 side -1 o/h/l/c 28231.25/28238.00/28193.75/28195.50 dlt -39 vw 28234.50 ema100 28423.64 ema200 28472.40 ema500 28489.80 atr14 39.178 atr800 15.629 vr800 2.507 | b3=ok b10=NO b16=ok | BLOCK -
2026-11-11 18:28:57 bar 1154718 side +1 o/h/l/c 28229.50/28265.50/28222.00/28260.25 dlt 137 vw 28210.39 ema100 28360.98 ema200 28431.20 ema500 28471.41 atr14 35.641 atr800 15.985 vr800 2.230 | b3=NO b10=NO b16=ok | BLOCK -
2026-11-11 19:06:35 bar 1154738 side +1 o/h/l/c 28243.00/28264.50/28227.25/28260.00 dlt -2 vw 28220.92 ema100 28320.16 ema200 28396.14 ema500 28453.48 atr14 32.709 atr800 16.393 vr800 1.995 | b3=NO b10=NO b16=NO | BLOCK -
2026-11-11 19:12:21 bar 1154741 side -1 o/h/l/c 28192.00/28195.50/28173.50/28177.75 dlt -90 vw 28220.07 ema100 28312.82 ema200 28390.17 ema500 28450.39 atr14 33.152 atr800 16.465 vr800 2.014 | b3=ok b10=NO b16=ok | BLOCK -
2026-11-11 19:26:38 bar 1154747 side +1 o/h/l/c 28250.25/28270.00/28246.50/28259.25 dlt 121 vw 28221.11 ema100 28304.16 ema200 28381.19 ema500 28445.30 atr14 30.900 atr800 16.547 vr800 1.867 | b3=NO b10=NO b16=ok | BLOCK -
2026-11-11 20:28:09 bar 1154764 side +1 o/h/l/c 28243.50/28259.00/28240.25/28255.75 dlt 98 vw 28221.58 ema100 28280.65 ema200 28356.38 ema500 28430.65 atr14 29.654 atr800 16.805 vr800 1.765 | b3=NO b10=NO b16=ok | BLOCK -
2026-11-11 21:48:05 bar 1154791 side +1 o/h/l/c 28283.25/28307.00/28280.50/28301.25 dlt 49 vw 28244.30 ema100 28292.93 ema200 28345.13 ema500 28418.09 atr14 27.015 atr800 17.137 vr800 1.576 | b3=NO b10=NO b16=NO | BLOCK -
2026-11-12 19:36:50 bar 1156075 side -1 o/h/l/c 28496.25/28497.75/28477.00/28481.50 dlt 4 vw 28528.92 ema100 28467.08 ema200 28437.06 ema500 28427.38 atr14 22.534 atr800 18.205 vr800 1.238 | b3=NO b10=ok b16=ok | BLOCK -
2026-11-12 20:04:46 bar 1156083 side -1 o/h/l/c 28488.25/28488.25/28453.00/28455.75 dlt -130 vw 28520.74 ema100 28468.63 ema200 28440.17 ema500 28428.96 atr14 22.464 atr800 18.242 vr800 1.231 | b3=NO b10=ok b16=ok | BLOCK -
2026-11-12 21:10:42 bar 1156104 side +1 o/h/l/c 28559.25/28567.75/28545.00/28566.50 dlt -59 vw 28525.93 ema100 28493.99 ema200 28459.27 ema500 28437.91 atr14 23.033 atr800 18.413 vr800 1.251 | b3=ok b10=ok b16=NO | BLOCK -
2026-11-12 21:52:58 bar 1156116 side -1 o/h/l/c 28503.25/28505.00/28468.00/28468.00 dlt -152 vw 28524.67 ema100 28498.31 ema200 28465.54 ema500 28441.52 atr14 25.797 atr800 18.549 vr800 1.391 | b3=NO b10=ok b16=ok | BLOCK -
2026-11-12 22:10:35 bar 1156120 side -1 o/h/l/c 28488.25/28492.75/28458.50/28461.00 dlt -117 vw 28522.87 ema100 28497.17 ema200 28466.24 ema500 28442.19 atr14 26.476 atr800 18.598 vr800 1.424 | b3=NO b10=ok b16=ok | BLOCK -
```
### 60 bars ending at the last PASS signal bar (2026-11-12 21:03:41): every intermediate value
```
bar | close ts ET | o | h | l | c | dlt | vw | ema100 | ema200 | ema500 | tr | atr14 | atr800 | vr800 | supertrend | macd | psar | adx_di | heikin | hma_turn | kama | ma_ema
1156043 | 2026-11-12 18:25:53 | 28477.50 | 28484.00 | 28465.00 | 28467.50 | 26 | 28460.71 | 28399.15 | 28396.99 | 28411.53 | 19.00 | 21.922 | 18.009 | 1.217 | +1 +1 +1 +1 +1 +1 +1 +1
1156044 | 2026-11-12 18:30:05 | 28467.25 | 28498.00 | 28464.50 | 28497.50 | 100 | 28463.65 | 28401.09 | 28397.99 | 28411.87 | 33.50 | 22.749 | 18.028 | 1.262 | +1 +1 +1 +1 +1 +1 +1 +1
1156045 | 2026-11-12 18:31:42 | 28497.75 | 28506.00 | 28493.75 | 28503.00 | 44 | 28468.01 | 28403.11 | 28399.04 | 28412.23 | 12.25 | 21.999 | 18.021 | 1.221 | +1 +1 +1 +1 +1 +1 +1 +1
1156046 | 2026-11-12 18:34:25 | 28503.25 | 28514.50 | 28497.75 | 28513.50 | 142 | 28471.97 | 28405.30 | 28400.18 | 28412.64 | 16.75 | 21.624 | 18.019 | 1.200 | +1 +1 +1 +1 +1 +1 +1 +1
1156047 | 2026-11-12 18:36:24 | 28513.75 | 28532.00 | 28513.00 | 28526.50 | 94 | 28476.72 | 28407.70 | 28401.43 | 28413.09 | 19.00 | 21.437 | 18.020 | 1.190 | +1 +1 +1 +1 +1 +1 +1 +1
1156048 | 2026-11-12 18:37:40 | 28526.50 | 28545.75 | 28525.25 | 28541.25 | 126 | 28481.81 | 28410.34 | 28402.83 | 28413.60 | 20.50 | 21.370 | 18.023 | 1.186 | +1 +1 +1 +1 +1 +1 +1 +1
1156049 | 2026-11-12 18:39:12 | 28541.50 | 28554.75 | 28537.75 | 28542.25 | -59 | 28486.88 | 28412.95 | 28404.21 | 28414.12 | 17.00 | 21.058 | 18.022 | 1.168 | +1 +1 +1 +1 +1 +1 +1 +1
1156050 | 2026-11-12 18:41:27 | 28542.50 | 28555.50 | 28534.00 | 28555.25 | 113 | 28491.52 | 28415.77 | 28405.72 | 28414.68 | 21.50 | 21.089 | 18.026 | 1.170 | +1 +1 +1 +1 +1 +1 +1 +1
1156051 | 2026-11-12 18:42:12 | 28555.50 | 28588.50 | 28555.50 | 28588.25 | 156 | 28497.57 | 28419.19 | 28407.53 | 28415.37 | 33.25 | 21.958 | 18.046 | 1.217 | +1 +1 +1 +1 +1 +1 +1 +1
1156052 | 2026-11-12 18:43:03 | 28588.50 | 28600.00 | 28580.50 | 28594.00 | 17 | 28503.70 | 28422.65 | 28409.39 | 28416.09 | 19.50 | 21.782 | 18.047 | 1.207 | +1 +1 +1 +1 +1 +1 +1 +1
1156053 | 2026-11-12 18:43:29 | 28593.75 | 28607.75 | 28570.50 | 28570.50 | -165 | 28508.63 | 28425.58 | 28410.99 | 28416.70 | 37.25 | 22.887 | 18.071 | 1.266 | +1 +1 +1 +1 +1 +1 +1 +1
1156054 | 2026-11-12 18:44:12 | 28570.25 | 28573.50 | 28551.75 | 28568.75 | -14 | 28511.84 | 28428.41 | 28412.56 | 28417.31 | 21.75 | 22.806 | 18.076 | 1.262 | +1 +1 -1 +1 +1 +1 +1 +1
1156055 | 2026-11-12 18:46:24 | 28570.25 | 28571.75 | 28555.50 | 28556.75 | -9 | 28514.20 | 28430.95 | 28414.00 | 28417.87 | 16.25 | 22.338 | 18.074 | 1.236 | +1 +1 -1 +1 +1 -1 +1 +1
1156056 | 2026-11-12 18:47:41 | 28557.75 | 28557.75 | 28533.00 | 28538.00 | -114 | 28515.61 | 28433.07 | 28415.23 | 28418.35 | 24.75 | 22.510 | 18.082 | 1.245 | +1 +1 -1 +1 -1 -1 -1 +1
1156057 | 2026-11-12 18:50:06 | 28537.25 | 28541.75 | 28519.25 | 28522.75 | -96 | 28516.15 | 28434.85 | 28416.30 | 28418.76 | 22.50 | 22.509 | 18.088 | 1.244 | -1 -1 -1 +1 -1 -1 -1 +1
1156058 | 2026-11-12 18:52:57 | 28522.00 | 28528.25 | 28513.00 | 28514.25 | 24 | 28516.26 | 28436.42 | 28417.27 | 28419.14 | 15.25 | 21.991 | 18.084 | 1.216 | -1 -1 -1 +1 -1 -1 -1 -1
1156059 | 2026-11-12 18:54:32 | 28515.50 | 28552.00 | 28512.50 | 28552.00 | 231 | 28517.33 | 28438.71 | 28418.61 | 28419.68 | 39.50 | 23.241 | 18.111 | 1.283 | -1 -1 -1 +1 -1 -1 +1 +1
1156060 | 2026-11-12 18:58:09 | 28550.50 | 28551.50 | 28534.50 | 28534.75 | -91 | 28518.19 | 28440.61 | 28419.77 | 28420.13 | 17.50 | 22.831 | 18.110 | 1.261 | -1 -1 -1 +1 -1 -1 -1 +1
1156061 | 2026-11-12 19:00:20 | 28535.75 | 28565.00 | 28532.25 | 28550.00 | 96 | 28519.35 | 28442.78 | 28421.07 | 28420.65 | 32.75 | 23.540 | 18.128 | 1.299 | -1 -1 -1 +1 +1 -1 +1 +1
1156062 | 2026-11-12 19:01:47 | 28551.00 | 28579.75 | 28551.00 | 28578.00 | 18 | 28521.12 | 28445.46 | 28422.63 | 28421.28 | 29.75 | 23.983 | 18.143 | 1.322 | -1 -1 +1 +1 +1 +1 +1 +1
1156063 | 2026-11-12 19:04:32 | 28578.50 | 28581.50 | 28563.50 | 28567.25 | -79 | 28522.90 | 28447.87 | 28424.07 | 28421.86 | 18.00 | 23.556 | 18.143 | 1.298 | -1 -1 +1 +1 +1 +1 +1 +1
1156064 | 2026-11-12 19:06:02 | 28567.50 | 28588.50 | 28562.75 | 28562.75 | 6 | 28524.72 | 28450.14 | 28425.45 | 28422.43 | 25.75 | 23.713 | 18.152 | 1.306 | -1 -1 +1 +1 +1 +1 +1 +1
1156065 | 2026-11-12 19:07:54 | 28562.50 | 28586.50 | 28560.00 | 28560.25 | -51 | 28526.23 | 28452.32 | 28426.79 | 28422.98 | 26.50 | 23.912 | 18.163 | 1.317 | -1 -1 +1 +1 +1 +1 +1 +1
1156066 | 2026-11-12 19:12:31 | 28560.00 | 28575.00 | 28551.75 | 28570.25 | -5 | 28527.42 | 28454.66 | 28428.21 | 28423.56 | 23.25 | 23.865 | 18.169 | 1.313 | -1 -1 +1 +1 +1 +1 +1 +1
1156067 | 2026-11-12 19:15:58 | 28568.00 | 28593.00 | 28567.50 | 28590.75 | 103 | 28529.21 | 28457.35 | 28429.83 | 28424.23 | 25.50 | 23.981 | 18.178 | 1.319 | +1 -1 +1 +1 +1 +1 +1 +1
1156068 | 2026-11-12 19:17:53 | 28590.00 | 28592.25 | 28565.00 | 28571.00 | -136 | 28530.59 | 28459.60 | 28431.24 | 28424.82 | 27.25 | 24.215 | 18.189 | 1.331 | +1 -1 +1 +1 +1 +1 +1 +1
1156069 | 2026-11-12 19:20:16 | 28570.75 | 28570.75 | 28547.00 | 28547.00 | -78 | 28531.27 | 28461.33 | 28432.39 | 28425.31 | 24.00 | 24.199 | 18.197 | 1.330 | +1 -1 +1 +1 +1 -1 -1 -1
1156070 | 2026-11-12 19:22:33 | 28547.50 | 28549.25 | 28533.00 | 28543.00 | -37 | 28531.56 | 28462.95 | 28433.49 | 28425.78 | 16.25 | 23.632 | 18.194 | 1.299 | +1 -1 -1 +1 +1 -1 -1 -1
1156071 | 2026-11-12 19:26:16 | 28542.00 | 28545.50 | 28521.50 | 28529.75 | -56 | 28531.58 | 28464.27 | 28434.45 | 28426.19 | 24.00 | 23.658 | 18.202 | 1.300 | +1 -1 -1 -1 -1 -1 -1 -1
1156072 | 2026-11-12 19:29:18 | 28530.00 | 28530.50 | 28517.00 | 28517.00 | 15 | 28531.29 | 28465.32 | 28435.27 | 28426.55 | 13.50 | 22.932 | 18.196 | 1.260 | +1 -1 -1 -1 -1 -1 -1 -1
1156073 | 2026-11-12 19:32:23 | 28516.50 | 28521.00 | 28508.00 | 28510.00 | -36 | 28530.76 | 28466.20 | 28436.01 | 28426.89 | 13.00 | 22.223 | 18.189 | 1.222 | +1 -1 -1 -1 -1 -1 -1 -1
1156074 | 2026-11-12 19:35:45 | 28510.00 | 28524.00 | 28495.50 | 28496.00 | -83 | 28530.09 | 28466.79 | 28436.61 | 28427.16 | 28.50 | 22.671 | 18.202 | 1.246 | -1 -1 -1 -1 -1 -1 -1 -1
1156075 | 2026-11-12 19:36:50 | 28496.25 | 28497.75 | 28477.00 | 28481.50 | 4 | 28528.92 | 28467.08 | 28437.06 | 28427.38 | 20.75 | 22.534 | 18.205 | 1.238 | -1 -1 -1 -1 -1 -1 -1 -1
1156076 | 2026-11-12 19:40:36 | 28481.50 | 28488.50 | 28470.75 | 28470.75 | -26 | 28527.64 | 28467.16 | 28437.39 | 28427.55 | 17.75 | 22.192 | 18.205 | 1.219 | -1 -1 -1 -1 -1 -1 -1 -1
1156077 | 2026-11-12 19:43:54 | 28470.50 | 28476.75 | 28453.00 | 28464.50 | -63 | 28526.18 | 28467.10 | 28437.66 | 28427.70 | 23.75 | 22.304 | 18.212 | 1.225 | -1 -1 -1 -1 -1 -1 -1 -1
1156078 | 2026-11-12 19:46:50 | 28464.75 | 28487.75 | 28464.75 | 28480.25 | 34 | 28525.04 | 28467.36 | 28438.08 | 28427.91 | 23.25 | 22.371 | 18.218 | 1.228 | -1 -1 -1 -1 -1 -1 -1 -1
1156079 | 2026-11-12 19:50:48 | 28481.25 | 28490.25 | 28475.00 | 28478.75 | -5 | 28524.04 | 28467.59 | 28438.49 | 28428.11 | 15.25 | 21.863 | 18.214 | 1.200 | -1 -1 -1 -1 -1 -1 -1 -1
1156080 | 2026-11-12 19:55:29 | 28478.25 | 28493.75 | 28472.75 | 28488.00 | 38 | 28523.16 | 28467.99 | 28438.98 | 28428.35 | 21.00 | 21.801 | 18.218 | 1.197 | -1 -1 -1 -1 -1 -1 -1 -1
1156081 | 2026-11-12 20:00:00 | 28487.75 | 28503.75 | 28486.75 | 28493.25 | 50 | 28522.53 | 28468.49 | 28439.52 | 28428.61 | 17.00 | 21.458 | 18.216 | 1.178 | -1 -1 +1 -1 +1 +1 -1 -1
1156082 | 2026-11-12 20:03:18 | 28492.50 | 28502.00 | 28480.50 | 28488.50 | -64 | 28521.91 | 28468.89 | 28440.01 | 28428.85 | 21.50 | 21.461 | 18.220 | 1.178 | -1 -1 +1 -1 +1 +1 -1 -1
1156083 | 2026-11-12 20:04:46 | 28488.25 | 28488.25 | 28453.00 | 28455.75 | -130 | 28520.74 | 28468.63 | 28440.17 | 28428.96 | 35.50 | 22.464 | 18.242 | 1.231 | -1 -1 -1 -1 +1 +1 -1 -1
1156084 | 2026-11-12 20:06:03 | 28457.75 | 28475.75 | 28446.25 | 28454.25 | 8 | 28519.51 | 28468.35 | 28440.31 | 28429.06 | 29.50 | 22.966 | 18.256 | 1.258 | -1 -1 -1 -1 +1 -1 -1 -1
1156085 | 2026-11-12 20:08:40 | 28454.00 | 28484.75 | 28454.00 | 28478.75 | 96 | 28518.65 | 28468.55 | 28440.69 | 28429.26 | 30.75 | 23.522 | 18.272 | 1.287 | -1 -1 -1 -1 -1 -1 -1 -1
1156086 | 2026-11-12 20:11:28 | 28477.75 | 28505.75 | 28470.00 | 28505.50 | 159 | 28518.17 | 28469.28 | 28441.33 | 28429.56 | 35.75 | 24.396 | 18.293 | 1.334 | -1 -1 +1 -1 -1 +1 -1 +1
1156087 | 2026-11-12 20:13:42 | 28505.50 | 28507.00 | 28469.75 | 28492.50 | -14 | 28517.62 | 28469.74 | 28441.84 | 28429.81 | 37.25 | 25.314 | 18.317 | 1.382 | -1 +1 +1 -1 -1 +1 -1 -1
1156088 | 2026-11-12 20:15:43 | 28492.25 | 28522.50 | 28492.00 | 28520.75 | 129 | 28517.52 | 28470.75 | 28442.63 | 28430.17 | 30.50 | 25.684 | 18.332 | 1.401 | -1 +1 +1 +1 +1 +1 +1 +1
1156089 | 2026-11-12 20:17:35 | 28521.25 | 28540.00 | 28518.00 | 28521.50 | 25 | 28517.67 | 28471.76 | 28443.41 | 28430.54 | 22.00 | 25.421 | 18.337 | 1.386 | -1 +1 +1 +1 +1 +1 +1 +1
1156090 | 2026-11-12 20:20:09 | 28521.25 | 28545.00 | 28509.75 | 28544.50 | -35 | 28517.94 | 28473.20 | 28444.42 | 28430.99 | 35.25 | 26.123 | 18.358 | 1.423 | +1 +1 +1 +1 +1 +1 +1 +1
1156091 | 2026-11-12 20:22:06 | 28544.50 | 28564.50 | 28544.50 | 28560.75 | 80 | 28518.62 | 28474.93 | 28445.58 | 28431.51 | 20.00 | 25.686 | 18.360 | 1.399 | +1 +1 +1 +1 +1 +1 +1 +1
1156092 | 2026-11-12 20:25:12 | 28561.25 | 28572.00 | 28550.00 | 28550.00 | -23 | 28519.35 | 28476.42 | 28446.61 | 28431.99 | 22.00 | 25.423 | 18.365 | 1.384 | +1 +1 +1 +1 +1 +1 +1 +1
1156093 | 2026-11-12 20:27:56 | 28550.00 | 28554.75 | 28538.75 | 28545.50 | -27 | 28519.79 | 28477.79 | 28447.60 | 28432.44 | 16.00 | 24.750 | 18.362 | 1.348 | +1 +1 +1 +1 +1 +1 +1 +1
1156094 | 2026-11-12 20:30:30 | 28543.25 | 28557.25 | 28529.25 | 28557.25 | -20 | 28520.27 | 28479.36 | 28448.69 | 28432.94 | 28.00 | 24.982 | 18.374 | 1.360 | +1 +1 +1 +1 +1 +1 +1 +1
1156095 | 2026-11-12 20:34:13 | 28557.75 | 28568.25 | 28545.25 | 28545.75 | -30 | 28520.80 | 28480.67 | 28449.66 | 28433.39 | 23.00 | 24.840 | 18.380 | 1.352 | +1 +1 +1 +1 +1 +1 +1 +1
1156096 | 2026-11-12 20:36:46 | 28547.50 | 28566.75 | 28532.25 | 28565.50 | 52 | 28521.33 | 28482.35 | 28450.81 | 28433.91 | 34.50 | 25.530 | 18.400 | 1.388 | +1 +1 +1 +1 +1 +1 +1 +1
1156097 | 2026-11-12 20:41:26 | 28565.50 | 28570.00 | 28547.00 | 28547.50 | -10 | 28521.83 | 28483.64 | 28451.77 | 28434.37 | 23.00 | 25.349 | 18.405 | 1.377 | +1 +1 +1 +1 +1 -1 +1 +1
1156098 | 2026-11-12 20:45:59 | 28547.50 | 28558.25 | 28537.25 | 28550.25 | 51 | 28522.24 | 28484.96 | 28452.75 | 28434.83 | 21.00 | 25.039 | 18.409 | 1.360 | +1 +1 +1 +1 +1 -1 +1 +1
1156099 | 2026-11-12 20:49:53 | 28551.00 | 28565.00 | 28550.75 | 28556.75 | 57 | 28522.82 | 28486.38 | 28453.78 | 28435.32 | 14.75 | 24.304 | 18.404 | 1.321 | +1 +1 +1 +1 +1 -1 +1 +1
1156100 | 2026-11-12 20:53:27 | 28558.00 | 28573.25 | 28558.00 | 28568.00 | 88 | 28523.48 | 28488.00 | 28454.92 | 28435.85 | 16.50 | 23.746 | 18.402 | 1.290 | +1 +1 +1 +1 +1 -1 +1 +1
1156101 | 2026-11-12 21:00:32 | 28569.00 | 28572.75 | 28559.75 | 28560.00 | -38 | 28524.08 | 28489.43 | 28455.97 | 28436.34 | 13.00 | 22.979 | 18.395 | 1.249 | +1 +1 +1 +1 +1 -1 +1 +1
1156102 | 2026-11-12 21:03:41 | 28559.50 | 28582.25 | 28559.50 | 28576.75 | 54 | 28524.81 | 28491.16 | 28457.17 | 28436.90 | 22.75 | 22.962 | 18.400 | 1.248 | +1 +1 +1 +1 +1 +1 +1 +1
```

## EX-PACKS CODE-LEVEL DEFINITIONS (added 2026-12-01 by EX-PACKS under LEAD; directive autopilot/DIRECTIVE_20261201_0318Z.md; research only)
Everything below is copied from or verified by running the module source (code/hf/ko_pack2.py regenerates it; the older sections above are unchanged). Josh's rule: code exactly as tested.
Index for this pack's cell (tick_300 / trig_bands_vwap break_native / EMA500 + vr800_1.5 + PSAR / c_t12_s60_cd1): item 1 (bands_vwap), item 2 (PSAR), item 7 (tick_300 N and s_ntr), items 8-9 (filters, cooldown cd1, Asia part=0, flat 02:00 ET), item 10 (extended 60-bar vector). Items 3-6 belong to the other packs.
Where the code answers differently from the relay's assumption or from the older text of this pack:
1. trig_bands_vwap has NO docstring (the empty block above is real, ko_pack.py splits on triple quotes and the file has none); the definition is the two `#` comments + the code. `clk` = CLOCK MINUTES, converted to bars with the median seconds-per-bar of the row's first 2000 bars (31.87 s for tick_300) -> 11 bars -> signals allowed from bar count 5 of the session (mb = len // 2, min 3). It is a pure warm-up count; it does NOT set an anchor. VWAP resets at every sess_id change (Asia 18:00 ET) and is a BAR-level typical-price VWAP with a bar-level volume-weighted sd (not trade-level, not from minute bars).
2. The 'break' edge is the first CLOSE beyond VWAP +- 1.0 sd; re-arm needs a close back inside that band (not through VWAP). 'native' also forbids any signal at row index < 2000 (April 2023 only).
3. PSAR: bar 0 is forced LONG with SAR = low_0, EP = high_0; on a flip bar the state is already the new trend and SAR = old EP; AF restarts at af0 (0.02) on a flip and steps +0.02 (cap 0.2) only on a new extreme; flip tests are strict (low < SAR / high > SAR) and the SAR is clamped to the last TWO bars' lows (long) / highs (short).
4. Filters: EMA and the vr ATRs are pandas ewm(adjust=False) seeded with the FIRST value of the row (first close / first TR), continuous over the whole row; the PSAR/Supertrend ATR (Supertrend only) is the SMA-seeded Wilder rma. All indicator series run over every bar of the row (all sessions, incl. part=1 bars); only the signal list is cut to Asia, part == 0.
5. tick_300 bar = ceil(300 * s_ntr) prints (threshold not rounded; 409 prints on 11-11 and 11-12, 415 on 11-13).

Caveats on the scale inputs (verified 2026-12-01, apply to every bar row below):
- The scales come from /mnt/l2/l2vast/_bars/stats_day.parquet (th_bars/stats.py). `rng` there = max over (UTC day file, contract) of (high - low)/4 in points, computed PER UTC DAY FILE and then maximised, so a trading date that straddles two files gets the LARGER PIECE, not the full-date range (td 20261113 stored 897.75, full-date range from the raw trades 912.5; td 20261112 638.5 = full). The stored bars were built with the stored stats_day values: use the stored numbers, do not recompute from raw trades.
- stats_day has NO rows for 20261102-20261104 (no trade day files exist for them; 11-05 follows 10-30), so 'prior 20 dates' means prior 20 ROWS of stats_day, not 20 calendar trading days.
- The scale is per trading date td (sess_id // 10 = ET + 6 h date), identical for every session of that date; it is looked up with np.searchsorted(stats td, bar td) = the row of the same date, whose trailing window uses only EARLIER rows (the date's own volume/range are not in its scale).

### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 2, row tick_300, 1157554 bars, row first bar 2023-04-02 18:00:10 ET, last bar 2026-11-13 16:59:59 ET; base LAD_bands_vwap_break_native_35136_both_WITH; filter set ema500+vr800_1.5+B_psar; mask 66568)
- last PASS signal bar of this run = 1156102 (2026-11-12 21:03:41 ET); base signals in eligible Asia bars 7136, pass 2773 (same counts as the pack above if equal to the Counts line)
#### Item 1: trig_bands_vwap, variant break_native, {clk 6, k 1.0} as coded
- The module docstring is EMPTY (the module has no triple-quoted docstring; ko_pack.py printed an empty block because it splits the file text on triple quotes and the file has none). The only definition text in the code is the two `#` comment lines above `_pl` (copied below) and the code itself; the behaviour below is read from the code and verified by running it (asserts inside code/hf/ko_pack2.py: own re-computation of VWAP, sd, bands, events, warm-up equals the module signal_fn output bar for bar).
```
# th_grid/trig_bands_vwap.py lines 1-23 (verbatim, complete file)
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
W_REF = 2000          # native variants: clock reference (median spb) taken from the first W_REF bars only (causal once n>W_REF); no native signals before bar W_REF
def parse(variant):
    p = variant.split('_'); native = p[-1] == 'native'
    if native: p = p[:-1]
    return p[0], (p[1] if len(p) > 1 else ''), native
def fam(bars): return bars.attrs.get('family', 'time') if hasattr(bars, 'attrs') else 'time'
def spb_ref(b, bars):
    s = np.asarray(b['spb'], float) if 'spb' in b else np.r_[np.nan, np.diff(b['t_close']) / 1e9]
    s = s[:W_REF]; s = s[np.isfinite(s) & (s > 0)]
    return float(np.median(s)) if len(s) else 60.0
def clk_to_len(clk_min, sref): return int(np.clip(round(clk_min * 60.0 / sref), 3, 600))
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
def state_from(lg, sh):
    n = len(lg); ev = np.where(lg, 1, np.where(sh, -1, 0)).astype(np.int8)
    i = np.arange(n); last = np.maximum.accumulate(np.where(ev != 0, i, -1))
    return np.where(last >= 0, ev[np.maximum(last, 0)], 0).astype(np.int8)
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
# th_grid/ind.py vwap_sess and edge (verbatim)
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
- Parameters for this row: family of row tick_300 = 'activity' (activity: the price-family sd floor does not apply). spb_ref = median of the finite positive `spb` (seconds since previous bar in the session) over the FIRST W_REF = 2000 BARS OF THE ROW = 31.8668 s (2000 usable). clk = 6 is CLOCK MINUTES of VWAP warm-up: len = int(clip(round(6*60/spb_ref), 3, 600)) = 11 bars; minimum bars before signals mb = max(len // 2, 3) = 5 (so the warm-up is HALF the clock window, in bars). `break` uses minbars directly (book L4aaacdb2 minbars 20).
- What 'native' changes against 'break' (code): (1) the warm-up count: break -> `mb = p['minbars']` (bars); native -> `mb = max(clk_to_len(clk, spb_ref)//2, 3)` from the row's own clock (clk minutes -> bars); (2) `warm(b, native)`: native sets m[:2000] = False, i.e. NO SIGNAL on the first 2000 bars of the row (index < 2000, April 2023; irrelevant to recent dates); (3) on price-family rows only, sd = max(sd, brick size) (not this row). Everything else - typical-price VWAP, volume-weighted sd, k, events() 'break' - is identical.
- VWAP / sd (ind.vwap_sess): per BAR typical price tp = (h+l+c)/3 of the bar, weight = bar volume `v` (contracts, the `vol` column); cumulative from the first bar of each `sess_id` (RESET at every sess_id change = every session instance: Asia 18:00 ET, London 02:00, ...), bar i included. vwap = sum(tp*v)/sum(v); sd = sqrt(max(sum(tp^2*v)/sum(v) - vwap^2, 0)) (population, volume-weighted, bar-level not trade-level). If cumulative v == 0 -> NaN. The pack's older `vw` column (hf_core.row_features: trading-day cumulative hlc3 volume-weighted, reset on trading date td change, tp when v==0) equals the same number in Asia because Asia is the first session of the trading date.
- Bands: ok_i = (cnt_i >= mb) where cnt_i = bars since the session's first bar (first bar has cnt 0); up = vwap + k*sd, lo = vwap - k*sd, NaN while not ok. Edge event ('break'): ou_i = ok_i & (c_i > up_i), ol_i = ok_i & (c_i < lo_i) (strict, CLOSE based); LONG signal on bar i when ou_i and not ou_(i-1) (edge = first close above the upper band of a run; the previous-bar flag runs over the continuous row, so a run cannot straddle a session start because ok is False there); SHORT when ol_i and not ol_(i-1). Bars where both fire are dropped (impossible here). RE-ARM: a long needs a bar with close <= up (or not ok) between two long signals; a short needs a bar with close >= lo; the long and short trackers are independent, so a close back through VWAP is NOT needed. Warm mask then removes events at row index < 2000.
- Signal side convention as emitted: close above the upper band -> side +1 (long, a BREAK-OUT WITH the move); cell is `_WITH` (not inverted). Signal bar = bar i; known_ts = its closing print.
#### Item 2: trig_trend_psar.state_fn, DEFAULTS {variant flip, af0 .02, step .02, max .2} as coded
- The module docstring: "Parabolic SAR flip (price touches SAR). Scale-free in price units, so no native variant (bar-native = same). W-GRIDA. keys: step (=af step), max, af0." Code (verbatim):
```
# th_grid/trig_trend_psar.py state_fn + ind.psar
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
- Recursion: bar 0: trend long (+1), SAR = low_0, EP = high_0, AF = af0 (state_0 = +1 although nothing has happened). Each later bar i: s = s + AF*(EP - s) using the previous bar's AF/EP; LONG trend: s = min(s, low_(i-1), low_(i-2)) (low_(i-1) twice when i=1); FLIP to short if low_i < s (STRICT): then SAR = old EP (the highest high of the run, not clamped further), EP = low_i, AF = af0 (reset to 0.02, no step), trend = -1; else if high_i > EP (strict): EP = high_i, AF = min(AF + 0.02, 0.2) (AF steps ONLY on a new extreme, and not on the flip bar). SHORT mirrored: s = max(s, high_(i-1), high_(i-2)); flip long if high_i > s; EP = lowest low; AF steps when low_i < EP. state_i = trend after processing bar i, so ON THE FLIP BAR the state is already the NEW trend (+1/-1) and sar_i = old EP. The state never becomes 0 after bar 0. Continuous over the whole row (not reset at sessions or days); the recursion forgets history at each flip. B_psar filter bit: state_i == +1 for a long signal, -1 for a short signal.
- Warm-up check (psar run only on K bars before the 60-bar window, same module function): K=100: all 60 states equal full-row = True; K=300: all 60 states equal full-row = True; K=1000: all 60 states equal full-row = True; K=3000: all 60 states equal full-row = True; K=10000: all 60 states equal full-row = True; K=30000: all 60 states equal full-row = True. For a bit-exact unit test, start the series at the row's first bar; to match the 60 STATES a start 300-1000 bars earlier is enough when the line above shows True.
#### Items 6-8 relevant to this pack: tick_300 (item 7)
```
# th_bars/kernels.py k_cum and build_month.scales (verbatim)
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
# call site in build_month.build():
        ix=np.searchsorted(ts,out[:,11],side='right'); ixc=np.minimum(ix,len(ts)-1)
    key=td*10+code; sc=scales(); ix=np.searchsorted(sc['td'],td); ix=np.minimum(ix,len(sc['td'])-1)
    S={c:sc['s_'+c][ix] for c in ('vol','n','dol','rng')}
        for p in GRID['tick']: save(f'tick_{p}',k_cum(ts,px,sz,side,iid,key,np.ones(nn),p*S['n'],0,cap))
```
- Tick bar: closes when the running count of trade PRINTS (one MBO T record each, count 1 per print regardless of size) in the bar reaches thr = 300*s_ntr (float, NOT rounded; `cum >= thr`), so a bar holds ceil(300*s_ntr) prints; the closing print belongs to the closing bar (no split); known_ts = ts of that print. Counter and open bar reset at every session key (sess_id) or contract (iid) change; the unfinished last bar of the session is emitted with part = 1, known_ts = ts of its last print, and is never a signal bar. s_ntr is per TRADING DATE td (sess_id//10, ET + 6 h), so all sessions of a trading date use the same threshold; it uses only PRIOR dates (trailing 20 stats_day rows).
```
td | trailing-median daily rng (pts) | s_rng | trailing-median daily trade prints | s_ntr | wrenko_10 brick B = max(2, round(10*s_rng)) ticks | 10*s_rng | tick_300 threshold 300*s_ntr | prints per tick_300 bar = ceil(threshold)
20261111 | 583.625 | 3.047650 | 507837.0 | 1.360877 | 30 | 30.4765 | 408.2630 | 409
20261112 | 593.125 | 3.097258 | 507837.0 | 1.360877 | 31 | 30.9726 | 408.2630 | 409
20261113 | 615.875 | 3.216057 | 515820.0 | 1.382269 | 32 | 32.1606 | 414.6807 | 415
```
- reference constants R0: rng R0 = 191.5 pts, n R0 = 373169 prints = median of the first 60 trading dates in stats_day.parquet (td 20230403..20230623); s_x(td) = median(x over the PRIOR 20 stats_day rows that are > 0, needs >= 5 of them else R0) / R0.
Check against the STORED rows (/mnt/l2/l2vast/_bars/tick_300/202611.parquet): td | bars | part=1 bars | observed
```
20261111 | 1155 | 6 | prints per full bar min/median/max 409/409/409
20261112 | 1347 | 6 | prints per full bar min/median/max 409/409/409
20261113 | 1517 | 6 | prints per full bar min/median/max 415/415/415
```
#### Item 8, 9: see 'Filters, seeds and session behaviour' below.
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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:00:10 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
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
#### Extended 60-bar vector (item 10): same 60 bars as above (ending at the last PASS signal bar), regenerated by running the module functions; columns join to the older block on `bar`
```
bar | close ts ET | sess_id | cnt | mb | tp=(h+l+c)/3 | cumvol_v(bar) | vwap_sess | sd | up=vwap+1.0sd | lo=vwap-1.0sd | c>up | c<lo | LONG_edge | SHORT_edge | warm_ok(i>=2000) | base_signal | ema500 | atr14 | atr800 | vr800 | psar | psar_dir | psar_ep | psar_af | psar_flip | b3 ema500 | b10 vr<=1.5 | b16 psar
1156043 | 2026-11-12 18:25:53 | 202611130 | 6 | 5 | 28472.17 | 562 | 28460.71 | 18.023 | 28478.73 | 28442.69 | 0 | 0 | 0 | 0 | 1 | 0 | 28411.53 | 21.922 | 18.009 | 1.217 | 28418.76 | 1 | 28488.00 | 0.08 | 0 | L1S0 | L1S1 | L1S0
1156044 | 2026-11-12 18:30:05 | 202611130 | 7 | 5 | 28486.67 | 484 | 28463.65 | 18.860 | 28482.51 | 28444.79 | 1 | 0 | 1 | 0 | 1 | 1 | 28411.87 | 22.749 | 18.028 | 1.262 | 28424.30 | 1 | 28498.00 | 0.10 | 0 | L1S0 | L1S1 | L1S0
1156045 | 2026-11-12 18:31:42 | 202611130 | 8 | 5 | 28500.92 | 566 | 28468.01 | 21.391 | 28489.40 | 28446.62 | 1 | 0 | 0 | 0 | 1 | 0 | 28412.23 | 21.999 | 18.021 | 1.221 | 28431.67 | 1 | 28506.00 | 0.12 | 0 | L1S0 | L1S1 | L1S0
1156046 | 2026-11-12 18:34:25 | 202611130 | 9 | 5 | 28508.58 | 524 | 28471.97 | 23.622 | 28495.60 | 28448.35 | 1 | 0 | 0 | 0 | 1 | 0 | 28412.64 | 21.624 | 18.019 | 1.200 | 28440.59 | 1 | 28514.50 | 0.14 | 0 | L1S0 | L1S1 | L1S0
1156047 | 2026-11-12 18:36:24 | 202611130 | 10 | 5 | 28523.83 | 540 | 28476.72 | 27.028 | 28503.75 | 28449.69 | 1 | 0 | 0 | 0 | 1 | 0 | 28413.09 | 21.437 | 18.020 | 1.190 | 28450.94 | 1 | 28532.00 | 0.16 | 0 | L1S0 | L1S1 | L1S0
1156048 | 2026-11-12 18:37:40 | 202611130 | 11 | 5 | 28537.42 | 540 | 28481.81 | 30.858 | 28512.67 | 28450.95 | 1 | 0 | 0 | 0 | 1 | 0 | 28413.60 | 21.370 | 18.023 | 1.186 | 28463.91 | 1 | 28545.75 | 0.18 | 0 | L1S0 | L1S1 | L1S0
1156049 | 2026-11-12 18:39:12 | 202611130 | 12 | 5 | 28544.92 | 563 | 28486.88 | 34.206 | 28521.09 | 28452.67 | 1 | 0 | 0 | 0 | 1 | 0 | 28414.12 | 21.058 | 18.022 | 1.168 | 28478.64 | 1 | 28554.75 | 0.20 | 0 | L1S0 | L1S1 | L1S0
1156050 | 2026-11-12 18:41:27 | 202611130 | 13 | 5 | 28548.25 | 573 | 28491.52 | 36.672 | 28528.19 | 28454.85 | 1 | 0 | 0 | 0 | 1 | 0 | 28414.68 | 21.089 | 18.026 | 1.170 | 28493.86 | 1 | 28555.50 | 0.20 | 0 | L1S0 | L1S1 | L1S0
1156051 | 2026-11-12 18:42:12 | 202611130 | 14 | 5 | 28577.42 | 574 | 28497.57 | 41.630 | 28539.20 | 28455.94 | 1 | 0 | 0 | 0 | 1 | 0 | 28415.37 | 21.958 | 18.046 | 1.217 | 28506.19 | 1 | 28588.50 | 0.20 | 0 | L1S0 | L1S1 | L1S0
1156052 | 2026-11-12 18:43:03 | 202611130 | 15 | 5 | 28591.50 | 569 | 28503.70 | 46.455 | 28550.15 | 28457.24 | 1 | 0 | 0 | 0 | 1 | 0 | 28416.09 | 21.782 | 18.047 | 1.207 | 28522.65 | 1 | 28600.00 | 0.20 | 0 | L1S0 | L1S1 | L1S0
1156053 | 2026-11-12 18:43:29 | 202611130 | 16 | 5 | 28582.92 | 579 | 28508.63 | 48.889 | 28557.52 | 28459.74 | 1 | 0 | 0 | 0 | 1 | 0 | 28416.70 | 22.887 | 18.071 | 1.266 | 28538.12 | 1 | 28607.75 | 0.20 | 0 | L1S0 | L1S1 | L1S0
1156054 | 2026-11-12 18:44:12 | 202611130 | 17 | 5 | 28564.67 | 566 | 28511.84 | 49.222 | 28561.07 | 28462.62 | 1 | 0 | 0 | 0 | 1 | 0 | 28417.31 | 22.806 | 18.076 | 1.262 | 28607.75 | -1 | 28551.75 | 0.02 | 1 | L1S0 | L1S1 | L0S1
1156055 | 2026-11-12 18:46:24 | 202611130 | 18 | 5 | 28561.33 | 493 | 28514.20 | 49.179 | 28563.38 | 28465.02 | 0 | 0 | 0 | 0 | 1 | 0 | 28417.87 | 22.338 | 18.074 | 1.236 | 28607.75 | -1 | 28551.75 | 0.02 | 0 | L1S0 | L1S1 | L0S1
1156056 | 2026-11-12 18:47:41 | 202611130 | 19 | 5 | 28542.92 | 536 | 28515.61 | 48.354 | 28563.97 | 28467.26 | 0 | 0 | 0 | 0 | 1 | 0 | 28418.35 | 22.510 | 18.082 | 1.245 | 28606.63 | -1 | 28533.00 | 0.04 | 0 | L1S0 | L1S1 | L0S1
1156057 | 2026-11-12 18:50:06 | 202611130 | 20 | 5 | 28527.92 | 498 | 28516.15 | 47.353 | 28563.50 | 28468.80 | 0 | 0 | 0 | 0 | 1 | 0 | 28418.76 | 22.509 | 18.088 | 1.244 | 28603.68 | -1 | 28519.25 | 0.06 | 0 | L1S0 | L1S1 | L0S1
1156058 | 2026-11-12 18:52:57 | 202611130 | 21 | 5 | 28518.50 | 564 | 28516.26 | 46.225 | 28562.49 | 28470.04 | 0 | 0 | 0 | 0 | 1 | 0 | 28419.14 | 21.991 | 18.084 | 1.216 | 28598.62 | -1 | 28513.00 | 0.08 | 0 | L1S0 | L1S1 | L0S1
1156059 | 2026-11-12 18:54:32 | 202611130 | 22 | 5 | 28538.83 | 597 | 28517.33 | 45.368 | 28562.70 | 28471.97 | 0 | 0 | 0 | 0 | 1 | 0 | 28419.68 | 23.241 | 18.111 | 1.283 | 28591.77 | -1 | 28512.50 | 0.10 | 0 | L1S0 | L1S1 | L0S1
1156060 | 2026-11-12 18:58:09 | 202611130 | 23 | 5 | 28540.25 | 485 | 28518.19 | 44.727 | 28562.91 | 28473.46 | 0 | 0 | 0 | 0 | 1 | 0 | 28420.13 | 22.831 | 18.110 | 1.261 | 28583.84 | -1 | 28512.50 | 0.10 | 0 | L1S0 | L1S1 | L0S1
1156061 | 2026-11-12 19:00:20 | 202611130 | 24 | 5 | 28549.08 | 510 | 28519.35 | 44.269 | 28563.62 | 28475.08 | 0 | 0 | 0 | 0 | 1 | 0 | 28420.65 | 23.540 | 18.128 | 1.299 | 28576.71 | -1 | 28512.50 | 0.10 | 0 | L1S0 | L1S1 | L0S1
1156062 | 2026-11-12 19:01:47 | 202611130 | 25 | 5 | 28569.58 | 496 | 28521.12 | 44.458 | 28565.58 | 28476.67 | 1 | 0 | 1 | 0 | 1 | 1 | 28421.28 | 23.983 | 18.143 | 1.322 | 28512.50 | 1 | 28579.75 | 0.02 | 1 | L1S0 | L1S1 | L1S0
1156063 | 2026-11-12 19:04:32 | 202611130 | 26 | 5 | 28570.75 | 523 | 28522.90 | 44.618 | 28567.52 | 28478.29 | 0 | 0 | 0 | 0 | 1 | 0 | 28421.86 | 23.556 | 18.143 | 1.298 | 28513.85 | 1 | 28581.50 | 0.04 | 0 | L1S0 | L1S1 | L1S0
1156064 | 2026-11-12 19:06:02 | 202611130 | 27 | 5 | 28571.33 | 566 | 28524.72 | 44.730 | 28569.45 | 28479.99 | 0 | 0 | 0 | 0 | 1 | 0 | 28422.43 | 23.713 | 18.152 | 1.306 | 28516.55 | 1 | 28588.50 | 0.06 | 0 | L1S0 | L1S1 | L1S0
1156065 | 2026-11-12 19:07:54 | 202611130 | 28 | 5 | 28568.92 | 537 | 28526.23 | 44.686 | 28570.92 | 28481.54 | 0 | 0 | 0 | 0 | 1 | 0 | 28422.98 | 23.912 | 18.163 | 1.317 | 28520.87 | 1 | 28588.50 | 0.06 | 0 | L1S0 | L1S1 | L1S0
1156066 | 2026-11-12 19:12:31 | 202611130 | 29 | 5 | 28565.67 | 487 | 28527.42 | 44.521 | 28571.94 | 28482.90 | 0 | 0 | 0 | 0 | 1 | 0 | 28423.56 | 23.865 | 18.169 | 1.313 | 28524.93 | 1 | 28588.50 | 0.06 | 0 | L1S0 | L1S1 | L1S0
1156067 | 2026-11-12 19:15:58 | 202611130 | 30 | 5 | 28583.75 | 531 | 28529.21 | 44.909 | 28574.12 | 28484.30 | 1 | 0 | 1 | 0 | 1 | 1 | 28424.23 | 23.981 | 18.178 | 1.319 | 28528.74 | 1 | 28593.00 | 0.08 | 0 | L1S0 | L1S1 | L1S0
1156068 | 2026-11-12 19:17:53 | 202611130 | 31 | 5 | 28576.08 | 506 | 28530.59 | 44.947 | 28575.54 | 28485.64 | 0 | 0 | 0 | 0 | 1 | 0 | 28424.82 | 24.215 | 18.189 | 1.331 | 28533.88 | 1 | 28593.00 | 0.08 | 0 | L1S0 | L1S1 | L1S0
1156069 | 2026-11-12 19:20:16 | 202611130 | 32 | 5 | 28554.92 | 494 | 28531.27 | 44.496 | 28575.77 | 28486.77 | 0 | 0 | 0 | 0 | 1 | 0 | 28425.31 | 24.199 | 18.197 | 1.330 | 28538.61 | 1 | 28593.00 | 0.08 | 0 | L1S0 | L1S1 | L1S0
1156070 | 2026-11-12 19:22:33 | 202611130 | 33 | 5 | 28541.75 | 501 | 28531.56 | 43.912 | 28575.47 | 28487.65 | 0 | 0 | 0 | 0 | 1 | 0 | 28425.78 | 23.632 | 18.194 | 1.299 | 28593.00 | -1 | 28533.00 | 0.02 | 1 | L1S0 | L1S1 | L0S1
1156071 | 2026-11-12 19:26:16 | 202611130 | 34 | 5 | 28532.25 | 506 | 28531.58 | 43.314 | 28574.89 | 28488.26 | 0 | 0 | 0 | 0 | 1 | 0 | 28426.19 | 23.658 | 18.202 | 1.300 | 28591.80 | -1 | 28521.50 | 0.04 | 0 | L1S0 | L1S1 | L0S1
1156072 | 2026-11-12 19:29:18 | 202611130 | 35 | 5 | 28521.50 | 545 | 28531.29 | 42.729 | 28574.02 | 28488.56 | 0 | 0 | 0 | 0 | 1 | 0 | 28426.55 | 22.932 | 18.196 | 1.260 | 28588.99 | -1 | 28517.00 | 0.06 | 0 | L1S0 | L1S1 | L0S1
1156073 | 2026-11-12 19:32:23 | 202611130 | 36 | 5 | 28513.00 | 574 | 28530.76 | 42.217 | 28572.98 | 28488.55 | 0 | 0 | 0 | 0 | 1 | 0 | 28426.89 | 22.223 | 18.189 | 1.222 | 28584.67 | -1 | 28508.00 | 0.08 | 0 | L1S0 | L1S1 | L0S1
1156074 | 2026-11-12 19:35:45 | 202611130 | 37 | 5 | 28505.17 | 533 | 28530.09 | 41.861 | 28571.95 | 28488.23 | 0 | 0 | 0 | 0 | 1 | 0 | 28427.16 | 22.671 | 18.202 | 1.246 | 28578.54 | -1 | 28495.50 | 0.10 | 0 | L1S0 | L1S1 | L0S1
1156075 | 2026-11-12 19:36:50 | 202611130 | 38 | 5 | 28485.42 | 550 | 28528.92 | 41.921 | 28570.84 | 28487.00 | 0 | 1 | 0 | 1 | 1 | -1 | 28427.38 | 22.534 | 18.205 | 1.238 | 28570.23 | -1 | 28477.00 | 0.12 | 0 | L1S0 | L1S1 | L0S1
1156076 | 2026-11-12 19:40:36 | 202611130 | 39 | 5 | 28476.67 | 522 | 28527.64 | 42.183 | 28569.83 | 28485.46 | 0 | 1 | 0 | 0 | 1 | 0 | 28427.55 | 22.192 | 18.205 | 1.219 | 28559.04 | -1 | 28470.75 | 0.14 | 0 | L1S0 | L1S1 | L0S1
1156077 | 2026-11-12 19:43:54 | 202611130 | 40 | 5 | 28464.75 | 511 | 28526.18 | 42.755 | 28568.93 | 28483.42 | 0 | 1 | 0 | 0 | 1 | 0 | 28427.70 | 22.304 | 18.212 | 1.225 | 28546.68 | -1 | 28453.00 | 0.16 | 0 | L1S0 | L1S1 | L0S1
1156078 | 2026-11-12 19:46:50 | 202611130 | 41 | 5 | 28477.58 | 526 | 28525.04 | 42.886 | 28567.92 | 28482.15 | 0 | 1 | 0 | 0 | 1 | 0 | 28427.91 | 22.371 | 18.218 | 1.228 | 28531.69 | -1 | 28453.00 | 0.16 | 0 | L1S0 | L1S1 | L0S1
1156079 | 2026-11-12 19:50:48 | 202611130 | 42 | 5 | 28481.33 | 525 | 28524.04 | 42.893 | 28566.93 | 28481.15 | 0 | 1 | 0 | 0 | 1 | 0 | 28428.11 | 21.863 | 18.214 | 1.200 | 28519.10 | -1 | 28453.00 | 0.16 | 0 | L1S0 | L1S1 | L0S1
1156080 | 2026-11-12 19:55:29 | 202611130 | 43 | 5 | 28484.83 | 526 | 28523.16 | 42.805 | 28565.97 | 28480.36 | 0 | 0 | 0 | 0 | 1 | 0 | 28428.35 | 21.801 | 18.218 | 1.197 | 28508.53 | -1 | 28453.00 | 0.16 | 0 | L1S0 | L1S1 | L0S1
1156081 | 2026-11-12 20:00:00 | 202611130 | 44 | 5 | 28494.58 | 530 | 28522.53 | 42.538 | 28565.07 | 28480.00 | 0 | 0 | 0 | 0 | 1 | 0 | 28428.61 | 21.458 | 18.216 | 1.178 | 28453.00 | 1 | 28503.75 | 0.02 | 1 | L1S0 | L1S1 | L1S0
1156082 | 2026-11-12 20:03:18 | 202611130 | 45 | 5 | 28490.33 | 474 | 28521.91 | 42.357 | 28564.27 | 28479.55 | 0 | 0 | 0 | 0 | 1 | 0 | 28428.85 | 21.461 | 18.220 | 1.178 | 28454.01 | 1 | 28503.75 | 0.02 | 0 | L1S0 | L1S1 | L1S0
1156083 | 2026-11-12 20:04:46 | 202611130 | 46 | 5 | 28465.67 | 520 | 28520.74 | 42.676 | 28563.42 | 28478.07 | 0 | 1 | 0 | 1 | 1 | -1 | 28428.96 | 22.464 | 18.242 | 1.231 | 28503.75 | -1 | 28453.00 | 0.02 | 1 | L1S0 | L1S1 | L0S1
1156084 | 2026-11-12 20:06:03 | 202611130 | 47 | 5 | 28458.75 | 508 | 28519.51 | 43.127 | 28562.64 | 28476.38 | 0 | 1 | 0 | 0 | 1 | 0 | 28429.06 | 22.966 | 18.256 | 1.258 | 28502.74 | -1 | 28446.25 | 0.04 | 0 | L1S0 | L1S1 | L0S1
1156085 | 2026-11-12 20:08:40 | 202611130 | 48 | 5 | 28472.50 | 478 | 28518.65 | 43.193 | 28561.84 | 28475.45 | 0 | 0 | 0 | 0 | 1 | 0 | 28429.26 | 23.522 | 18.272 | 1.287 | 28500.48 | -1 | 28446.25 | 0.04 | 0 | L1S0 | L1S1 | L0S1
1156086 | 2026-11-12 20:11:28 | 202611130 | 49 | 5 | 28493.75 | 509 | 28518.17 | 42.912 | 28561.08 | 28475.26 | 0 | 0 | 0 | 0 | 1 | 0 | 28429.56 | 24.396 | 18.293 | 1.334 | 28446.25 | 1 | 28505.75 | 0.02 | 1 | L1S0 | L1S1 | L1S0
1156087 | 2026-11-12 20:13:42 | 202611130 | 50 | 5 | 28489.75 | 518 | 28517.62 | 42.677 | 28560.30 | 28474.95 | 0 | 0 | 0 | 0 | 1 | 0 | 28429.81 | 25.314 | 18.317 | 1.382 | 28447.44 | 1 | 28507.00 | 0.04 | 0 | L1S0 | L1S1 | L1S0
1156088 | 2026-11-12 20:15:43 | 202611130 | 51 | 5 | 28511.75 | 507 | 28517.52 | 42.290 | 28559.81 | 28475.23 | 0 | 0 | 0 | 0 | 1 | 0 | 28430.17 | 25.684 | 18.332 | 1.401 | 28449.82 | 1 | 28522.50 | 0.06 | 0 | L1S0 | L1S1 | L1S0
1156089 | 2026-11-12 20:17:35 | 202611130 | 52 | 5 | 28526.50 | 497 | 28517.67 | 41.931 | 28559.61 | 28475.74 | 0 | 0 | 0 | 0 | 1 | 0 | 28430.54 | 25.421 | 18.337 | 1.386 | 28454.18 | 1 | 28540.00 | 0.08 | 0 | L1S0 | L1S1 | L1S0
1156090 | 2026-11-12 20:20:09 | 202611130 | 53 | 5 | 28533.08 | 497 | 28517.94 | 41.613 | 28559.56 | 28476.33 | 0 | 0 | 0 | 0 | 1 | 0 | 28430.99 | 26.123 | 18.358 | 1.423 | 28461.05 | 1 | 28545.00 | 0.10 | 0 | L1S0 | L1S1 | L1S0
1156091 | 2026-11-12 20:22:06 | 202611130 | 54 | 5 | 28556.58 | 508 | 28518.62 | 41.557 | 28560.18 | 28477.06 | 1 | 0 | 1 | 0 | 1 | 1 | 28431.51 | 25.686 | 18.360 | 1.399 | 28469.44 | 1 | 28564.50 | 0.12 | 0 | L1S0 | L1S1 | L1S0
1156092 | 2026-11-12 20:25:12 | 202611130 | 55 | 5 | 28557.33 | 561 | 28519.35 | 41.499 | 28560.85 | 28477.85 | 0 | 0 | 0 | 0 | 1 | 0 | 28431.99 | 25.423 | 18.365 | 1.384 | 28480.85 | 1 | 28572.00 | 0.14 | 0 | L1S0 | L1S1 | L1S0
1156093 | 2026-11-12 20:27:56 | 202611130 | 56 | 5 | 28546.33 | 491 | 28519.79 | 41.301 | 28561.09 | 28478.49 | 0 | 0 | 0 | 0 | 1 | 0 | 28432.44 | 24.750 | 18.362 | 1.348 | 28493.61 | 1 | 28572.00 | 0.14 | 0 | L1S0 | L1S1 | L1S0
1156094 | 2026-11-12 20:30:30 | 202611130 | 57 | 5 | 28547.92 | 526 | 28520.27 | 41.107 | 28561.38 | 28479.17 | 0 | 0 | 0 | 0 | 1 | 0 | 28432.94 | 24.982 | 18.374 | 1.360 | 28504.59 | 1 | 28572.00 | 0.14 | 0 | L1S0 | L1S1 | L1S0
1156095 | 2026-11-12 20:34:13 | 202611130 | 58 | 5 | 28553.08 | 498 | 28520.80 | 40.984 | 28561.78 | 28479.82 | 0 | 0 | 0 | 0 | 1 | 0 | 28433.39 | 24.840 | 18.380 | 1.352 | 28514.02 | 1 | 28572.00 | 0.14 | 0 | L1S0 | L1S1 | L1S0
1156096 | 2026-11-12 20:36:46 | 202611130 | 59 | 5 | 28554.83 | 490 | 28521.33 | 40.882 | 28562.21 | 28480.44 | 1 | 0 | 1 | 0 | 1 | 1 | 28433.91 | 25.530 | 18.400 | 1.388 | 28522.14 | 1 | 28572.00 | 0.14 | 0 | L1S0 | L1S1 | L1S0
1156097 | 2026-11-12 20:41:26 | 202611130 | 60 | 5 | 28554.83 | 484 | 28521.83 | 40.778 | 28562.61 | 28481.05 | 0 | 0 | 0 | 0 | 1 | 0 | 28434.37 | 25.349 | 18.405 | 1.377 | 28529.12 | 1 | 28572.00 | 0.14 | 0 | L1S0 | L1S1 | L1S0
1156098 | 2026-11-12 20:45:59 | 202611130 | 61 | 5 | 28548.58 | 499 | 28522.24 | 40.598 | 28562.84 | 28481.64 | 0 | 0 | 0 | 0 | 1 | 0 | 28434.83 | 25.039 | 18.409 | 1.360 | 28532.25 | 1 | 28572.00 | 0.14 | 0 | L1S0 | L1S1 | L1S0
1156099 | 2026-11-12 20:49:53 | 202611130 | 62 | 5 | 28557.50 | 541 | 28522.82 | 40.512 | 28563.33 | 28482.31 | 0 | 0 | 0 | 0 | 1 | 0 | 28435.32 | 24.304 | 18.404 | 1.321 | 28537.25 | 1 | 28572.00 | 0.14 | 0 | L1S0 | L1S1 | L1S0
1156100 | 2026-11-12 20:53:27 | 202611130 | 63 | 5 | 28566.42 | 510 | 28523.48 | 40.555 | 28564.03 | 28482.92 | 1 | 0 | 1 | 0 | 1 | 1 | 28435.85 | 23.746 | 18.402 | 1.290 | 28537.25 | 1 | 28573.25 | 0.16 | 0 | L1S0 | L1S1 | L1S0
1156101 | 2026-11-12 21:00:32 | 202611130 | 64 | 5 | 28564.17 | 506 | 28524.08 | 40.553 | 28564.63 | 28483.53 | 0 | 0 | 0 | 0 | 1 | 0 | 28436.34 | 22.979 | 18.395 | 1.249 | 28543.01 | 1 | 28573.25 | 0.16 | 0 | L1S0 | L1S1 | L1S0
1156102 | 2026-11-12 21:03:41 | 202611130 | 65 | 5 | 28572.83 | 518 | 28524.81 | 40.681 | 28565.49 | 28484.13 | 1 | 0 | 1 | 0 | 1 | 1 | 28436.90 | 22.962 | 18.400 | 1.248 | 28547.85 | 1 | 28582.25 | 0.18 | 0 | L1S0 | L1S1 | L1S0
```
(b3/b10/b16 show the bit for the LONG word and the SHORT word at that bar: the signal side's letter is the one that counts; `base_signal` +1 long / -1 short / 0 none; the module's signal frame was asserted equal to the own recomputation over the whole row.)
#### Vector of the last base signals with band geometry (last 12 base signals in eligible Asia bars, whether or not they passed)
```
bar | ts ET | side | close | vwap | sd | up | lo | cnt | PASS
1156044 | 2026-11-12 18:30:05 | 1 | 28497.50 | 28463.65 | 18.860 | 28482.51 | 28444.79 | 7 | 1
1156062 | 2026-11-12 19:01:47 | 1 | 28578.00 | 28521.12 | 44.458 | 28565.58 | 28476.67 | 25 | 1
1156067 | 2026-11-12 19:15:58 | 1 | 28590.75 | 28529.21 | 44.909 | 28574.12 | 28484.30 | 30 | 1
1156075 | 2026-11-12 19:36:50 | -1 | 28481.50 | 28528.92 | 41.921 | 28570.84 | 28487.00 | 38 | 0
1156083 | 2026-11-12 20:04:46 | -1 | 28455.75 | 28520.74 | 42.676 | 28563.42 | 28478.07 | 46 | 0
1156091 | 2026-11-12 20:22:06 | 1 | 28560.75 | 28518.62 | 41.557 | 28560.18 | 28477.06 | 54 | 1
1156096 | 2026-11-12 20:36:46 | 1 | 28565.50 | 28521.33 | 40.882 | 28562.21 | 28480.44 | 59 | 1
1156100 | 2026-11-12 20:53:27 | 1 | 28568.00 | 28523.48 | 40.555 | 28564.03 | 28482.92 | 63 | 1
1156102 | 2026-11-12 21:03:41 | 1 | 28576.75 | 28524.81 | 40.681 | 28565.49 | 28484.13 | 65 | 1
1156104 | 2026-11-12 21:10:42 | 1 | 28566.50 | 28525.93 | 40.567 | 28566.50 | 28485.36 | 67 | 0
1156116 | 2026-11-12 21:52:58 | -1 | 28468.00 | 28524.67 | 38.254 | 28562.93 | 28486.42 | 79 | 0
1156120 | 2026-11-12 22:10:35 | -1 | 28461.00 | 28522.87 | 38.327 | 28561.20 | 28484.54 | 83 | 0
```

## EX-PACKS ADDENDUM 2 (03:58Z 2026-12-01): print-count questions are answered in autopilot/KO_SCALE_AND_PRINT_COUNT.md section C (T records vs run-merged vs same-timestamp merge, NT8 window calibration, tick_300 rebuilt on each convention)

## EX-PACKS ADDENDUM 3 (05:04Z): VERDICT, NOT PORTABLE. tick_300 rebuilt on run-merged and same-timestamp-merged prints (tape estimator, same cell): P0 +15,103 becomes -4,122 / +5,975 / +3,600 / -3,061 and 1-2 periods turn negative in every variant. The edge needs the exact MBO T-record bar boundaries; this pack is dropped in favour of KO_PACK_4..7 (time-built rows). Tables and counts for 11-05..11-13 in autopilot/KO_SCALE_AND_PRINT_COUNT.md section C.
