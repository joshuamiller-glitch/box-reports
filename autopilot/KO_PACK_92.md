# KO_PACK_92: LNA10 = LT29 (London, time_m_7, levels_fib5_reject_20990 WITH, filters L2_ofi5+ema200+vr800_1.3+B_macd, bracket e_t60_s60_T0_cd5) - build pack with trade lists (EX-LON, 2026-12-03; research only)

**Labels.** EXACT engine (EX-LON2, 1 lot bare MF1, fee in, 42 months, IN-SAMPLE; London_ABCD_exact.csv): P0..P4 +13,316 / +11,377 / +9,109 / +10,161 / +3,605; Aug-Oct 2023 +10,652, Jan-Mar 2025 +10,419; max DD 29,849; worst week 4,059; 42 months +67,399; 1,119 trades; long share 0.554; all five periods positive True; corr with live London +0.034, CRUDE +0.002, IMB -0.030, BOND +0.105. Gate (London_LNA_sel.csv, GATE_SESS=1): literal status PASS, tierA / tierAB / tierFULL1 all True (0 failures of 3 bar perturbations and 0 of 4 bracket perturbations; the trigger has no neighbour in the ladder, n/a); gate-sheet base tape P0..P4 +18,161 / +11,954 / +11,366 / +15,825 / +8,801. The tape lists below are the TAPE chain at 1 lot on the EX-RM session-first-record bars; exact and tape differ by period, exact is the number to trust.
**Direction label:** WITH (trade side = module side): `fib5` `reject` = a rejection at a Fibonacci level (tol 0.5, confirmation 'body'); same bar row and trigger as LNG01 (KO_PACK_85 / 91, there INV), different filter set.
**Row type:** `time_m_7` = 7-MINUTE = 420-SECOND bars anchored at the FIRST TRADE of each session segment (k = floor((ts - first_ts)/420 s)); on the EX-RM first-record bars merged prints are bucketed at the FIRST record's time (session key = first record). A bar exists only if it has a print; close time = bucket end; the last truncated bucket of a session = part 1 (never a signal bar). London (02:00-08:30 ET) has 56 bars per session (55 signal bars, part 0).
**L2 INPUT: this cell USES L2** (`L2_ofi5` = the sign of the z-scored order-flow imbalance over the top 5 levels, bit 23 of the filter word). Code of the L2 bit and the ext-file reader is in the appendix below (hf_stack.py l2_arrays / build_words; ko_eval _l2_full reads the month files AND the __ext_ files).
**READ THIS (L2 DATA LIMIT):** our L2 files end 2026-11-05 (cap 11-13), so `L2_ofi5` has NO STATE on 2026-11-06, 11-09 and 11-10 (NaN = the filter blocks): the full-filter cell trades NOTHING on those three days in our data, and the L2 bit can be checked on this data only on 2026-10-30. To check the REST of the chain on 6, 9 and 10 Nov a second trade list and signal table is given WITHOUT the L2 filter (cell ema200+vr800_1.3+B_macd; NOT the traded cell; every trade of the real cell is a subset of it).

## Definitions
Cell: row `time_m_7`, base `LAD_levels_fib5_reject_20990_both_WITH`, filter set `L2_ofi5+ema200+vr800_1.3+B_macd`, bracket `e_t60_s60_T0_cd5` = target 60 pt, stop 60 pt (rr 1.0), no time exit (T0), market entry at t_close + 1 s, one position per book, cooldown 5 bars of the row. Session: London (sess_id % 10 == 1, 02:00-08:30 ET), part 0, flat at 08:30 ET, 1 lot in this page, fee $4.84 per lot per round trip.

**CORRECTION (EX-LON, 2352Z): the 'zone MF2 dist 50 Half' layer named below is INERT in the London set (zone is keyed by tag and MF2 is not a London tag): do not code it for London books.**

## BUILD KEYS (London set TL3_EXF_R37_LO_a_SN = 'R37 a' = d1 London + LNA10 x2 + LNC10 x1, EX-LONB / EX-FIT; exact engine, size-neutral, v87 base; held-out 8/10 and 8/10, score 143.4, DD 33.0k)
Stream MF20 LNA10 x2 lots, rr 1.0 (= target / stop), session LO (London), manager ls_mgr, range forecast uw_range_forecast, events file HF_LNA10_x2.parquet; **NO profit-side key on this stream: no 'G keep=..% arm=..%', no lock, no take** (the exit is the bracket itself: target 60 / stop 60, no time exit). LNC10 = MF6, x1 lot, rr 2.0, no profit key either. For comparison the keys of the d1 London book in the same set: MF5 LNC08 x2 rr 1.0 'G keep=67% arm=60%' (gb [0.6, 0.67]) with dcap 1; MF7 LNB09 x2 rr 0.667 'G keep=85% arm=90%' (gb [0.9, 0.85]); MF9 LNB07 x3 rr 2.0; MF11 LNA03 x4 rr 1.0 dcap 1; MF13 LNB04 x2 rr 0.5 dcap 1; MF14 LNH07 x1 rr 1.0.
Layers on the eight-tag stack (MF5, MF7, MF9, MF11, MF13, MF14, MF20, MF6 = 17 lots): stack cap loss **14,400** (profit cap 0; about 847 per lot; the value in the set is NOT re-scaled for the added lots: the earlier ten-tag set with 21 lots used the same 14,400), sizer thr 0.4 lo 0.5 on all tags, DLC consec N=3 (pause 0) on the eight tags, BookLock [None, 0.5, None] (bl), NTZ share 1.0, size-neutral fills (dx_sizeneutral). Ladder x2 / x3 / x5 of this row: TL3_EXF_R40_LOa2 / LOa3 / LOa5_SN (caps scaled by the builder).

## BAR COUNTS PER LONDON SESSION DAY (row time_m_7 on the EX-RM first-record bars; in brackets part 0 = signal bars)
| row | 2026-10-30 | 11-02..11-05 | 11-06 | 11-09 | 11-10 |
|---|---|---|---|---|---|
| time_m_7 London bars | 56 (55) | 0 (store hole) | 56 (55) | 56 (55) | 56 (55) |

## TRADE LIST, FULL CELL (with L2_ofi5), 30 Oct and 6 / 9 / 10 Nov 2026
HOLE: our tick store has NO London bars on 2026-11-02, 11-03, 11-04 and 11-05 (0 London bars in every row). L2 hole: no L2 state on 2026-11-06, 11-09, 11-10 (files end 11-05), so the full cell has no trade on those days in our data (see READ THIS). Prices = first print at / after the stamped time from the tick store; the fill adds the measured adverse slip, inside 'gross pts'.

### TRADE LIST LNA10 (cell time_m_7 levels_fib5_reject_20990_both_WITH L2_ofi5+ema200+vr800_1.3+B_macd e_t60_s60_T0_cd5; bars /mnt/l2/l2vast/_london/bars_tm/time_m_7; tape chain 1 lot; London entries only; 1203 trades in the whole history, 2 in these dates)
| trading date | signal bar close ET | side | entry fill print ET | entry px | exit print ET | exit px | gross pts (after slip) | net $ (1 lot, fee 4.84) |
|---|---|---|---|---|---|---|---|---|
| 20261030 | 2026-10-30 02:56:00 | -1 | 2026-10-30 02:56:01 | 28994.50 | 2026-10-30 03:49:30 | 28934.00 | +60.00 | +1195 |
| 20261030 | 2026-10-30 06:40:00 | -1 | 2026-10-30 06:40:01 | 28867.75 | 2026-10-30 07:40:36 | 28807.00 | +60.00 | +1195 |

No trade on a date = no eligible signal taken (or no London bars: 2026-11-02..11-05 are a hole in the tick store, 0 London bars in every row).


## TRADE LIST WITHOUT THE L2 FILTER (cell ema200+vr800_1.3+B_macd: a SUPERSET of the traded cell; for checking the trigger / ema200 / vr800_1.3 / B_macd / bracket chain on 6, 9, 10 Nov; the real cell takes only those of these trades whose L2_ofi5 bit is set at the signal bar, unknown to us after 11-05)

### TRADE LIST LNA10_noL2 (cell time_m_7 levels_fib5_reject_20990_both_WITH ema200+vr800_1.3+B_macd e_t60_s60_T0_cd5; bars /mnt/l2/l2vast/_london/bars_tm/time_m_7; tape chain 1 lot; London entries only; 1505 trades in the whole history, 12 in these dates)
| trading date | signal bar close ET | side | entry fill print ET | entry px | exit print ET | exit px | gross pts (after slip) | net $ (1 lot, fee 4.84) |
|---|---|---|---|---|---|---|---|---|
| 20261030 | 2026-10-30 02:56:00 | -1 | 2026-10-30 02:56:01 | 28994.50 | 2026-10-30 03:49:30 | 28934.00 | +60.00 | +1195 |
| 20261030 | 2026-10-30 05:44:00 | -1 | 2026-10-30 05:44:02 | 28924.50 | 2026-10-30 06:01:01 | 28863.75 | +60.00 | +1195 |
| 20261030 | 2026-10-30 06:40:00 | -1 | 2026-10-30 06:40:01 | 28867.75 | 2026-10-30 07:40:36 | 28807.00 | +60.00 | +1195 |
| 20261106 | 2026-11-06 02:21:00 | -1 | 2026-11-06 02:21:02 | 26904.25 | 2026-11-06 02:26:53 | 26845.75 | +60.00 | +1195 |
| 20261106 | 2026-11-06 05:16:00 | -1 | 2026-11-06 05:16:03 | 27089.00 | 2026-11-06 05:40:03 | 27149.00 | -60.31 | -1211 |
| 20261106 | 2026-11-06 06:19:00 | -1 | 2026-11-06 06:19:01 | 27098.50 | 2026-11-06 06:34:57 | 27158.75 | -60.56 | -1216 |
| 20261106 | 2026-11-06 07:50:00 | -1 | 2026-11-06 07:50:01 | 27111.50 | 2026-11-06 08:12:22 | 27051.25 | +60.00 | +1195 |
| 20261109 | 2026-11-09 02:07:00 | -1 | 2026-11-09 02:07:01 | 27058.25 | 2026-11-09 02:17:21 | 26997.50 | +60.00 | +1195 |
| 20261109 | 2026-11-09 06:12:00 | +1 | 2026-11-09 06:12:01 | 27179.25 | 2026-11-09 06:17:27 | 27240.00 | +60.00 | +1195 |
| 20261109 | 2026-11-09 06:54:00 | +1 | 2026-11-09 06:54:01 | 27202.25 | 2026-11-09 07:39:38 | 27262.75 | +60.00 | +1195 |
| 20261110 | 2026-11-10 03:03:00 | +1 | 2026-11-10 03:03:01 | 28028.50 | 2026-11-10 03:27:15 | 27966.75 | -62.06 | -1246 |
| 20261110 | 2026-11-10 06:54:00 | +1 | 2026-11-10 06:54:01 | 27933.25 | 2026-11-10 08:15:21 | 27873.00 | -60.56 | -1216 |

No trade on a date = no eligible signal taken (or no London bars: 2026-11-02..11-05 are a hole in the tick store, 0 London bars in every row).


NOTE: the generator text in the signal tables says 'Asia book' / 'Asia bars' in places; the tables ARE London (session code 1, sess_id % 10 == 1); only the wording is stale.

## SIGNALS, FULL CELL (every eligible base signal with PASS/BLOCK per filter incl. L2_ofi5 where the L2 state exists; TAKEN = traded)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `time_m_7`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s60_T0_cd5`: target 60 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 16 eligible London signals listed (the date has 53 base signals in all sessions; the other 37 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema200 (value) | vr800<=1.3 (value) | B_macd (value) | L2 ofi5>0 (value) | ALL | TAKEN
2026-10-30 02:42:00 | 183851 | E | +1 | +1 | BLOCK c29019.50 ema200 29268.31 | PASS vr0.895 | BLOCK state-1 | BLOCK l2=-62.000 | BLOCK | -
2026-10-30 02:56:00 | 183853 | E | -1 | -1 | PASS c28996.75 ema200 29262.98 | PASS vr0.890 | PASS state-1 | PASS l2=-122.000 | PASS | TAKEN
2026-10-30 03:03:00 | 183854 | E | +1 | +1 | BLOCK c28995.75 ema200 29260.32 | PASS vr0.872 | BLOCK state-1 | BLOCK l2=-197.000 | BLOCK | -
2026-10-30 03:10:00 | 183855 | E | -1 | -1 | PASS c28987.75 ema200 29257.61 | PASS vr0.879 | PASS state-1 | BLOCK l2=86.000 | BLOCK | -
2026-10-30 03:45:00 | 183860 | E | +1 | +1 | BLOCK c28969.00 ema200 29243.68 | PASS vr0.821 | BLOCK state-1 | BLOCK l2=-28.000 | BLOCK | -
2026-10-30 03:59:00 | 183862 | E | +1 | +1 | BLOCK c28945.50 ema200 29237.65 | PASS vr0.855 | BLOCK state-1 | BLOCK l2=-163.000 | BLOCK | -
2026-10-30 04:13:00 | 183864 | E | -1 | -1 | PASS c28904.00 ema200 29231.18 | PASS vr0.897 | PASS state-1 | BLOCK l2=84.000 | BLOCK | -
2026-10-30 04:34:00 | 183867 | E | +1 | +1 | BLOCK c28909.25 ema200 29221.50 | PASS vr0.893 | BLOCK state-1 | PASS l2=108.000 | BLOCK | -
2026-10-30 05:23:00 | 183874 | E | -1 | -1 | PASS c28910.75 ema200 29203.44 | PASS vr0.933 | BLOCK state+1 | PASS l2=-63.000 | BLOCK | -
2026-10-30 05:30:00 | 183875 | E | +1 | +1 | BLOCK c28917.75 ema200 29200.60 | PASS vr0.909 | BLOCK state-1 | BLOCK l2=-3.000 | BLOCK | -
2026-10-30 05:44:00 | 183877 | E | -1 | -1 | PASS c28924.00 ema200 29195.13 | PASS vr0.884 | PASS state-1 | BLOCK l2=151.000 | BLOCK | -
2026-10-30 06:40:00 | 183885 | E | -1 | -1 | PASS c28867.00 ema200 29170.17 | PASS vr0.821 | PASS state-1 | PASS l2=-143.000 | PASS | TAKEN
2026-10-30 07:01:00 | 183888 | E | -1 | -1 | PASS c28840.00 ema200 29160.57 | PASS vr0.780 | PASS state-1 | PASS l2=-359.000 | PASS | -
2026-10-30 07:22:00 | 183891 | E | -1 | -1 | PASS c28844.50 ema200 29151.19 | PASS vr0.770 | PASS state-1 | BLOCK l2=24.000 | BLOCK | -
2026-10-30 07:36:00 | 183893 | E | -1 | -1 | PASS c28823.50 ema200 29144.77 | PASS vr0.784 | PASS state-1 | PASS l2=-43.000 | PASS | -
2026-10-30 08:11:00 | 183898 | E | -1 | -1 | PASS c28816.50 ema200 29127.81 | PASS vr0.838 | PASS state-1 | PASS l2=-103.000 | PASS | -
```
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `time_m_7`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s60_T0_cd5`: target 60 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 17 eligible London signals listed (the date has 76 base signals in all sessions; the other 59 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema200 (value) | vr800<=1.3 (value) | B_macd (value) | L2 ofi5>0 (value) | ALL | TAKEN
2026-11-06 02:21:00 | 184101 | E | -1 | -1 | PASS c26905.00 ema200 27471.94 | PASS vr1.076 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-06 02:35:00 | 184103 | E | -1 | -1 | PASS c26826.50 ema200 27459.26 | PASS vr1.112 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-06 02:42:00 | 184104 | E | +1 | +1 | BLOCK c26938.75 ema200 27454.08 | PASS vr1.216 | BLOCK state-1 | BLOCK l2=nan | BLOCK | -
2026-11-06 03:17:00 | 184109 | E | +1 | +1 | BLOCK c27000.25 ema200 27431.38 | PASS vr1.234 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-06 03:38:00 | 184112 | E | +1 | +1 | BLOCK c27008.50 ema200 27418.73 | PASS vr1.224 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-06 04:06:00 | 184116 | E | +1 | +1 | BLOCK c27101.00 ema200 27404.84 | PASS vr1.200 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-06 05:16:00 | 184126 | E | -1 | -1 | PASS c27089.00 ema200 27381.47 | PASS vr1.130 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-06 05:30:00 | 184128 | E | +1 | +1 | BLOCK c27117.50 ema200 27376.04 | PASS vr1.115 | BLOCK state-1 | BLOCK l2=nan | BLOCK | -
2026-11-06 05:37:00 | 184129 | E | +1 | +1 | BLOCK c27113.00 ema200 27373.42 | PASS vr1.086 | BLOCK state-1 | BLOCK l2=nan | BLOCK | -
2026-11-06 06:05:00 | 184133 | E | -1 | -1 | PASS c27097.50 ema200 27363.02 | PASS vr1.050 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-06 06:12:00 | 184134 | E | +1 | +1 | BLOCK c27105.25 ema200 27360.46 | PASS vr1.042 | BLOCK state-1 | BLOCK l2=nan | BLOCK | -
2026-11-06 06:19:00 | 184135 | E | -1 | -1 | PASS c27093.75 ema200 27357.81 | PASS vr1.013 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-06 06:26:00 | 184136 | E | +1 | +1 | BLOCK c27141.50 ema200 27355.65 | PASS vr1.025 | BLOCK state-1 | BLOCK l2=nan | BLOCK | -
2026-11-06 07:22:00 | 184144 | E | +1 | +1 | BLOCK c27126.25 ema200 27340.47 | PASS vr1.151 | BLOCK state-1 | BLOCK l2=nan | BLOCK | -
2026-11-06 07:50:00 | 184148 | E | -1 | -1 | PASS c27109.50 ema200 27332.70 | PASS vr1.216 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-06 07:57:00 | 184149 | E | -1 | -1 | PASS c27098.75 ema200 27330.38 | PASS vr1.175 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-06 08:25:00 | 184153 | E | +1 | +1 | BLOCK c27145.00 ema200 27321.83 | PASS vr1.185 | BLOCK state-1 | BLOCK l2=nan | BLOCK | -
```
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `time_m_7`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s60_T0_cd5`: target 60 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261109: 19 eligible London signals listed (the date has 69 base signals in all sessions; the other 50 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema200 (value) | vr800<=1.3 (value) | B_macd (value) | L2 ofi5>0 (value) | ALL | TAKEN
2026-11-09 02:07:00 | 184299 | E | -1 | -1 | PASS c27057.25 ema200 27188.71 | PASS vr0.879 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-09 03:31:00 | 184311 | E | +1 | +1 | BLOCK c27012.50 ema200 27160.44 | PASS vr1.191 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-09 04:48:00 | 184322 | E | +1 | +1 | BLOCK c27073.25 ema200 27151.37 | PASS vr1.102 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-09 04:55:00 | 184323 | E | +1 | +1 | BLOCK c27137.50 ema200 27151.23 | PASS vr1.142 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-09 05:02:00 | 184324 | E | -1 | -1 | PASS c27130.50 ema200 27151.02 | PASS vr1.092 | BLOCK state+1 | BLOCK l2=nan | BLOCK | -
2026-11-09 05:09:00 | 184325 | E | +1 | +1 | BLOCK c27140.25 ema200 27150.91 | PASS vr1.080 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-09 05:16:00 | 184326 | E | +1 | +1 | BLOCK c27146.00 ema200 27150.87 | PASS vr1.054 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-09 05:51:00 | 184331 | E | +1 | +1 | BLOCK c27149.25 ema200 27151.40 | PASS vr0.907 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-09 06:12:00 | 184334 | E | +1 | +1 | PASS c27178.75 ema200 27151.56 | PASS vr0.885 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-09 06:19:00 | 184335 | E | +1 | +1 | PASS c27240.25 ema200 27152.44 | PASS vr1.011 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-09 06:33:00 | 184337 | E | +1 | +1 | PASS c27210.75 ema200 27153.37 | PASS vr1.021 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-09 06:40:00 | 184338 | E | -1 | -1 | BLOCK c27201.25 ema200 27153.85 | PASS vr0.976 | BLOCK state+1 | BLOCK l2=nan | BLOCK | -
2026-11-09 06:54:00 | 184340 | E | +1 | +1 | PASS c27200.75 ema200 27154.76 | PASS vr0.903 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-09 07:08:00 | 184342 | E | +1 | +1 | PASS c27221.75 ema200 27155.90 | PASS vr0.875 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-09 07:15:00 | 184343 | E | -1 | -1 | BLOCK c27210.00 ema200 27156.43 | PASS vr0.859 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-09 07:22:00 | 184344 | E | +1 | +1 | PASS c27217.00 ema200 27157.04 | PASS vr0.849 | BLOCK state-1 | BLOCK l2=nan | BLOCK | -
2026-11-09 07:29:00 | 184345 | E | +1 | +1 | PASS c27226.50 ema200 27157.73 | PASS vr0.838 | BLOCK state-1 | BLOCK l2=nan | BLOCK | -
2026-11-09 07:36:00 | 184346 | E | +1 | +1 | PASS c27253.75 ema200 27158.68 | PASS vr0.844 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-09 08:18:00 | 184352 | E | -1 | -1 | BLOCK c27269.00 ema200 27167.29 | PASS vr0.948 | BLOCK state+1 | BLOCK l2=nan | BLOCK | -
```
##### trading date 20261110: 27 eligible London signals listed (the date has 84 base signals in all sessions; the other 57 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema200 (value) | vr800<=1.3 (value) | B_macd (value) | L2 ofi5>0 (value) | ALL | TAKEN
2026-11-10 02:07:00 | 184499 | E | -1 | -1 | BLOCK c27964.00 ema200 27777.06 | PASS vr0.552 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 02:35:00 | 184503 | E | -1 | -1 | BLOCK c27959.25 ema200 27784.07 | PASS vr0.577 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 02:42:00 | 184504 | E | +1 | +1 | PASS c27979.75 ema200 27786.01 | PASS vr0.586 | BLOCK state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 02:49:00 | 184505 | E | +1 | +1 | PASS c28000.25 ema200 27788.14 | PASS vr0.602 | BLOCK state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 03:03:00 | 184507 | E | +1 | +1 | PASS c28026.00 ema200 27792.30 | PASS vr0.661 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-10 03:10:00 | 184508 | E | -1 | -1 | BLOCK c28002.75 ema200 27794.39 | PASS vr0.668 | BLOCK state+1 | BLOCK l2=nan | BLOCK | -
2026-11-10 03:31:00 | 184511 | E | -1 | -1 | BLOCK c27974.75 ema200 27799.94 | PASS vr0.673 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 03:45:00 | 184513 | E | +1 | +1 | PASS c27997.50 ema200 27803.81 | PASS vr0.684 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-10 03:52:00 | 184514 | E | +1 | +1 | PASS c28008.50 ema200 27805.85 | PASS vr0.692 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-10 05:23:00 | 184527 | E | +1 | +1 | PASS c27953.00 ema200 27826.13 | PASS vr0.848 | BLOCK state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 05:30:00 | 184528 | E | -1 | -1 | BLOCK c27938.00 ema200 27827.24 | PASS vr0.836 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 05:37:00 | 184529 | E | -1 | -1 | BLOCK c27928.75 ema200 27828.25 | PASS vr0.823 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 05:51:00 | 184531 | E | +1 | +1 | PASS c27917.00 ema200 27829.89 | PASS vr0.836 | BLOCK state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 06:05:00 | 184533 | E | -1 | -1 | BLOCK c27919.25 ema200 27831.76 | PASS vr0.836 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 06:12:00 | 184534 | E | +1 | +1 | PASS c27941.00 ema200 27832.85 | PASS vr0.838 | BLOCK state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 06:19:00 | 184535 | E | +1 | +1 | PASS c27946.00 ema200 27833.98 | PASS vr0.811 | BLOCK state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 06:54:00 | 184540 | E | +1 | +1 | PASS c27937.00 ema200 27839.29 | PASS vr0.787 | PASS state+1 | BLOCK l2=nan | BLOCK | -
2026-11-10 07:01:00 | 184541 | E | -1 | -1 | BLOCK c27931.00 ema200 27840.20 | PASS vr0.770 | BLOCK state+1 | BLOCK l2=nan | BLOCK | -
2026-11-10 07:08:00 | 184542 | E | -1 | -1 | BLOCK c27919.50 ema200 27840.99 | PASS vr0.761 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 07:15:00 | 184543 | E | -1 | -1 | BLOCK c27911.75 ema200 27841.69 | PASS vr0.747 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 07:29:00 | 184545 | E | -1 | -1 | BLOCK c27919.75 ema200 27843.30 | PASS vr0.750 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 07:36:00 | 184546 | E | -1 | -1 | BLOCK c27901.50 ema200 27843.88 | PASS vr0.765 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 07:43:00 | 184547 | E | -1 | -1 | BLOCK c27901.50 ema200 27844.46 | PASS vr0.762 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 07:57:00 | 184549 | E | -1 | -1 | BLOCK c27896.50 ema200 27845.57 | PASS vr0.763 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 08:04:00 | 184550 | E | +1 | +1 | PASS c27912.50 ema200 27846.23 | PASS vr0.759 | BLOCK state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 08:11:00 | 184551 | E | -1 | -1 | BLOCK c27891.00 ema200 27846.68 | PASS vr0.749 | PASS state-1 | BLOCK l2=nan | BLOCK | -
2026-11-10 08:18:00 | 184552 | E | -1 | -1 | BLOCK c27855.50 ema200 27846.77 | PASS vr0.775 | PASS state-1 | BLOCK l2=nan | BLOCK | -
```


## SIGNALS WITHOUT THE L2 FILTER (cell ema200+vr800_1.3+B_macd) on 6, 9, 10 Nov
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261106] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `time_m_7`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s60_T0_cd5`: target 60 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261106: 17 eligible London signals listed (the date has 76 base signals in all sessions; the other 59 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema200 (value) | vr800<=1.3 (value) | B_macd (value) | ALL | TAKEN
2026-11-06 02:21:00 | 184101 | E | -1 | -1 | PASS c26905.00 ema200 27471.94 | PASS vr1.076 | PASS state-1 | PASS | TAKEN
2026-11-06 02:35:00 | 184103 | E | -1 | -1 | PASS c26826.50 ema200 27459.26 | PASS vr1.112 | PASS state-1 | PASS | -
2026-11-06 02:42:00 | 184104 | E | +1 | +1 | BLOCK c26938.75 ema200 27454.08 | PASS vr1.216 | BLOCK state-1 | BLOCK | -
2026-11-06 03:17:00 | 184109 | E | +1 | +1 | BLOCK c27000.25 ema200 27431.38 | PASS vr1.234 | PASS state+1 | BLOCK | -
2026-11-06 03:38:00 | 184112 | E | +1 | +1 | BLOCK c27008.50 ema200 27418.73 | PASS vr1.224 | PASS state+1 | BLOCK | -
2026-11-06 04:06:00 | 184116 | E | +1 | +1 | BLOCK c27101.00 ema200 27404.84 | PASS vr1.200 | PASS state+1 | BLOCK | -
2026-11-06 05:16:00 | 184126 | E | -1 | -1 | PASS c27089.00 ema200 27381.47 | PASS vr1.130 | PASS state-1 | PASS | TAKEN
2026-11-06 05:30:00 | 184128 | E | +1 | +1 | BLOCK c27117.50 ema200 27376.04 | PASS vr1.115 | BLOCK state-1 | BLOCK | -
2026-11-06 05:37:00 | 184129 | E | +1 | +1 | BLOCK c27113.00 ema200 27373.42 | PASS vr1.086 | BLOCK state-1 | BLOCK | -
2026-11-06 06:05:00 | 184133 | E | -1 | -1 | PASS c27097.50 ema200 27363.02 | PASS vr1.050 | PASS state-1 | PASS | -
2026-11-06 06:12:00 | 184134 | E | +1 | +1 | BLOCK c27105.25 ema200 27360.46 | PASS vr1.042 | BLOCK state-1 | BLOCK | -
2026-11-06 06:19:00 | 184135 | E | -1 | -1 | PASS c27093.75 ema200 27357.81 | PASS vr1.013 | PASS state-1 | PASS | TAKEN
2026-11-06 06:26:00 | 184136 | E | +1 | +1 | BLOCK c27141.50 ema200 27355.65 | PASS vr1.025 | BLOCK state-1 | BLOCK | -
2026-11-06 07:22:00 | 184144 | E | +1 | +1 | BLOCK c27126.25 ema200 27340.47 | PASS vr1.151 | BLOCK state-1 | BLOCK | -
2026-11-06 07:50:00 | 184148 | E | -1 | -1 | PASS c27109.50 ema200 27332.70 | PASS vr1.216 | PASS state-1 | PASS | TAKEN
2026-11-06 07:57:00 | 184149 | E | -1 | -1 | PASS c27098.75 ema200 27330.38 | PASS vr1.175 | PASS state-1 | PASS | -
2026-11-06 08:25:00 | 184153 | E | +1 | +1 | BLOCK c27145.00 ema200 27321.83 | PASS vr1.185 | BLOCK state-1 | BLOCK | -
```
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `time_m_7`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t60_s60_T0_cd5`: target 60 pt, stop 60 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261109: 19 eligible London signals listed (the date has 69 base signals in all sessions; the other 50 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema200 (value) | vr800<=1.3 (value) | B_macd (value) | ALL | TAKEN
2026-11-09 02:07:00 | 184299 | E | -1 | -1 | PASS c27057.25 ema200 27188.71 | PASS vr0.879 | PASS state-1 | PASS | TAKEN
2026-11-09 03:31:00 | 184311 | E | +1 | +1 | BLOCK c27012.50 ema200 27160.44 | PASS vr1.191 | PASS state+1 | BLOCK | -
2026-11-09 04:48:00 | 184322 | E | +1 | +1 | BLOCK c27073.25 ema200 27151.37 | PASS vr1.102 | PASS state+1 | BLOCK | -
2026-11-09 04:55:00 | 184323 | E | +1 | +1 | BLOCK c27137.50 ema200 27151.23 | PASS vr1.142 | PASS state+1 | BLOCK | -
2026-11-09 05:02:00 | 184324 | E | -1 | -1 | PASS c27130.50 ema200 27151.02 | PASS vr1.092 | BLOCK state+1 | BLOCK | -
2026-11-09 05:09:00 | 184325 | E | +1 | +1 | BLOCK c27140.25 ema200 27150.91 | PASS vr1.080 | PASS state+1 | BLOCK | -
2026-11-09 05:16:00 | 184326 | E | +1 | +1 | BLOCK c27146.00 ema200 27150.87 | PASS vr1.054 | PASS state+1 | BLOCK | -
2026-11-09 05:51:00 | 184331 | E | +1 | +1 | BLOCK c27149.25 ema200 27151.40 | PASS vr0.907 | PASS state+1 | BLOCK | -
2026-11-09 06:12:00 | 184334 | E | +1 | +1 | PASS c27178.75 ema200 27151.56 | PASS vr0.885 | PASS state+1 | PASS | TAKEN
2026-11-09 06:19:00 | 184335 | E | +1 | +1 | PASS c27240.25 ema200 27152.44 | PASS vr1.011 | PASS state+1 | PASS | -
2026-11-09 06:33:00 | 184337 | E | +1 | +1 | PASS c27210.75 ema200 27153.37 | PASS vr1.021 | PASS state+1 | PASS | -
2026-11-09 06:40:00 | 184338 | E | -1 | -1 | BLOCK c27201.25 ema200 27153.85 | PASS vr0.976 | BLOCK state+1 | BLOCK | -
2026-11-09 06:54:00 | 184340 | E | +1 | +1 | PASS c27200.75 ema200 27154.76 | PASS vr0.903 | PASS state+1 | PASS | TAKEN
2026-11-09 07:08:00 | 184342 | E | +1 | +1 | PASS c27221.75 ema200 27155.90 | PASS vr0.875 | PASS state+1 | PASS | -
2026-11-09 07:15:00 | 184343 | E | -1 | -1 | BLOCK c27210.00 ema200 27156.43 | PASS vr0.859 | PASS state-1 | BLOCK | -
2026-11-09 07:22:00 | 184344 | E | +1 | +1 | PASS c27217.00 ema200 27157.04 | PASS vr0.849 | BLOCK state-1 | BLOCK | -
2026-11-09 07:29:00 | 184345 | E | +1 | +1 | PASS c27226.50 ema200 27157.73 | PASS vr0.838 | BLOCK state-1 | BLOCK | -
2026-11-09 07:36:00 | 184346 | E | +1 | +1 | PASS c27253.75 ema200 27158.68 | PASS vr0.844 | PASS state+1 | PASS | -
2026-11-09 08:18:00 | 184352 | E | -1 | -1 | BLOCK c27269.00 ema200 27167.29 | PASS vr0.948 | BLOCK state+1 | BLOCK | -
```
##### trading date 20261110: 27 eligible London signals listed (the date has 84 base signals in all sessions; the other 57 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | ema200 (value) | vr800<=1.3 (value) | B_macd (value) | ALL | TAKEN
2026-11-10 02:07:00 | 184499 | E | -1 | -1 | BLOCK c27964.00 ema200 27777.06 | PASS vr0.552 | PASS state-1 | BLOCK | -
2026-11-10 02:35:00 | 184503 | E | -1 | -1 | BLOCK c27959.25 ema200 27784.07 | PASS vr0.577 | PASS state-1 | BLOCK | -
2026-11-10 02:42:00 | 184504 | E | +1 | +1 | PASS c27979.75 ema200 27786.01 | PASS vr0.586 | BLOCK state-1 | BLOCK | -
2026-11-10 02:49:00 | 184505 | E | +1 | +1 | PASS c28000.25 ema200 27788.14 | PASS vr0.602 | BLOCK state-1 | BLOCK | -
2026-11-10 03:03:00 | 184507 | E | +1 | +1 | PASS c28026.00 ema200 27792.30 | PASS vr0.661 | PASS state+1 | PASS | TAKEN
2026-11-10 03:10:00 | 184508 | E | -1 | -1 | BLOCK c28002.75 ema200 27794.39 | PASS vr0.668 | BLOCK state+1 | BLOCK | -
2026-11-10 03:31:00 | 184511 | E | -1 | -1 | BLOCK c27974.75 ema200 27799.94 | PASS vr0.673 | PASS state-1 | BLOCK | -
2026-11-10 03:45:00 | 184513 | E | +1 | +1 | PASS c27997.50 ema200 27803.81 | PASS vr0.684 | PASS state+1 | PASS | -
2026-11-10 03:52:00 | 184514 | E | +1 | +1 | PASS c28008.50 ema200 27805.85 | PASS vr0.692 | PASS state+1 | PASS | -
2026-11-10 05:23:00 | 184527 | E | +1 | +1 | PASS c27953.00 ema200 27826.13 | PASS vr0.848 | BLOCK state-1 | BLOCK | -
2026-11-10 05:30:00 | 184528 | E | -1 | -1 | BLOCK c27938.00 ema200 27827.24 | PASS vr0.836 | PASS state-1 | BLOCK | -
2026-11-10 05:37:00 | 184529 | E | -1 | -1 | BLOCK c27928.75 ema200 27828.25 | PASS vr0.823 | PASS state-1 | BLOCK | -
2026-11-10 05:51:00 | 184531 | E | +1 | +1 | PASS c27917.00 ema200 27829.89 | PASS vr0.836 | BLOCK state-1 | BLOCK | -
2026-11-10 06:05:00 | 184533 | E | -1 | -1 | BLOCK c27919.25 ema200 27831.76 | PASS vr0.836 | PASS state-1 | BLOCK | -
2026-11-10 06:12:00 | 184534 | E | +1 | +1 | PASS c27941.00 ema200 27832.85 | PASS vr0.838 | BLOCK state-1 | BLOCK | -
2026-11-10 06:19:00 | 184535 | E | +1 | +1 | PASS c27946.00 ema200 27833.98 | PASS vr0.811 | BLOCK state-1 | BLOCK | -
2026-11-10 06:54:00 | 184540 | E | +1 | +1 | PASS c27937.00 ema200 27839.29 | PASS vr0.787 | PASS state+1 | PASS | TAKEN
2026-11-10 07:01:00 | 184541 | E | -1 | -1 | BLOCK c27931.00 ema200 27840.20 | PASS vr0.770 | BLOCK state+1 | BLOCK | -
2026-11-10 07:08:00 | 184542 | E | -1 | -1 | BLOCK c27919.50 ema200 27840.99 | PASS vr0.761 | PASS state-1 | BLOCK | -
2026-11-10 07:15:00 | 184543 | E | -1 | -1 | BLOCK c27911.75 ema200 27841.69 | PASS vr0.747 | PASS state-1 | BLOCK | -
2026-11-10 07:29:00 | 184545 | E | -1 | -1 | BLOCK c27919.75 ema200 27843.30 | PASS vr0.750 | PASS state-1 | BLOCK | -
2026-11-10 07:36:00 | 184546 | E | -1 | -1 | BLOCK c27901.50 ema200 27843.88 | PASS vr0.765 | PASS state-1 | BLOCK | -
2026-11-10 07:43:00 | 184547 | E | -1 | -1 | BLOCK c27901.50 ema200 27844.46 | PASS vr0.762 | PASS state-1 | BLOCK | -
2026-11-10 07:57:00 | 184549 | E | -1 | -1 | BLOCK c27896.50 ema200 27845.57 | PASS vr0.763 | PASS state-1 | BLOCK | -
2026-11-10 08:04:00 | 184550 | E | +1 | +1 | PASS c27912.50 ema200 27846.23 | PASS vr0.759 | BLOCK state-1 | BLOCK | -
2026-11-10 08:11:00 | 184551 | E | -1 | -1 | BLOCK c27891.00 ema200 27846.68 | PASS vr0.749 | PASS state-1 | BLOCK | -
2026-11-10 08:18:00 | 184552 | E | -1 | -1 | BLOCK c27855.50 ema200 27846.77 | PASS vr0.775 | PASS state-1 | BLOCK | -
```


## EX-PACKS CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300, SESS=1, KO_L2=1 = L2 ext files read, BARS_DIR = the EX-RM first-record time_m_7 row; trigger module fib5 / reject verbatim, every filter incl. the L2 bit, seeds, session behaviour, 60-bar vector)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row time_m_7, 185230 bars, row first bar 2023-04-02 18:07:00 ET, last bar 2026-11-13 16:59:59 ET; base LAD_levels_fib5_reject_20990_both_WITH; filter set L2_ofi5+ema200+vr800_1.3+B_macd; mask 8405508)
- last PASS signal bar of this run = 183898 (2026-10-30 08:11:00 ET); base signals in eligible Asia bars 22497, pass 3347 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell LNA10: row time_m_7, trigger trig_levels_fib5 / reject / {"tol": 0.5, "conf": "body"}, filter set L2_ofi5+ema200+vr800_1.3+B_macd
#### BAR ROW time_m_7 (session-first-trade anchored buckets; th_bars/build_month.py time_bars, verbatim)
```
# th_bars/build_month.py time_bars (verbatim)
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
```
- time_m_7 = 7-minute buckets anchored at the FIRST TRADE of each session segment (k = floor((ts - first_ts)/period)), a bar exists only if it has a print, known at the bucket end, last truncated bucket of a session = part 1 (never a signal bar).
#### Trigger: trig_levels_fib5 variant reject {"tol": 0.5, "conf": "body"}; WITH (module side traded as emitted)
- trig_levels_fib5.py is a shim to triggers_d/lv_fib5.py. Level lines (1-minute line store, raw prices, each value known at the START of the minute, read for a bar at T0 = previous bar's t_close in whole seconds: last minute start <= T0, stale limit 120 s): ['FIB5_R236', 'FIB5_R382', 'FIB5_R500', 'FIB5_R618', 'FIB5_R650', 'FIB5_R786', 'FIB5_E1272', 'FIB5_E1618', 'FIB5_E2000']. Every line is tested; the first line in this order with an event is `fired`; a bar with long and short events on different lines is dropped. Code (verbatim):
```
# triggers_d module + lv_base.make + fd_common (verbatim)
"""W-GRIDD levels: Fibonacci of the last confirmed 5-minute swing leg (see lv_fibleg)."""
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import lv_fibleg as F
FAMILY='levels'; NAME='fib5'; OWNER='W-GRIDD'; DATA_NEED='none (swing legs from own chart bars, fractal pivots confirmed after 2 bars)'
DEFAULTS=dict(variant='reject',tol=0.5,conf='close')
GRID,signal_fn,state_fn=F.build('5'); GRID_AXES=('n|M|tol','k|conf')

"""W-GRIDD levels: FIBONACCI of the last confirmed swing leg (zigzag of fractal pivots, size s in 5/15/60 minutes). Lines FIB<s>_R236..R786 (+R650 golden pocket 61.8-65) and extensions E1272 E1618 E2000 (see fd_levels2.py for the confirmation rule).
Variants: break / reject / retest / false_break as lv_base (reject = touch-and-reject FADE at a fib level, break = break-and-hold FOLLOW) plus
  pullback  = pullback-to-fib IN THE TREND DIRECTION: leg up -> long when a retracement level (R382 R500 R618 R650 R786) is touched from above and the bar closes back above it; leg down -> short mirrored (params tol, conf)."""
import sys, os, numpy as np
HERE=os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0,HERE); sys.path.insert(0,os.path.dirname(os.path.dirname(HERE)))
import lv_base as LB, fd_common as FC
from th_swap import iface
import pandas as pd
RET=['R382','R500','R618','R650','R786']; ALL=['R236','R382','R500','R618','R650','R786','E1272','E1618','E2000']
def build(tag):
    base_sig,base_state=LB.make(['FIB%s_%s'%(tag,x) for x in ALL],leg_lines=('FIB%s_R236'%tag,'FIB%s_R500'%tag,0.264))
    grid=LB.make_grid()
    for nat in ('','_native'): grid['pullback'+nat]=[dict(tol=t,conf=c) for t in (0.0,0.5,1.0) for c in ('close','body')]
    def _pb(bars,p):
        b=iface.as_arrays(bars); nat=p['variant'].endswith('_native'); u=FC.unit(b) if nat else np.full(len(b['c']),LB.U0); n=len(b['c']); LG=np.zeros(n,bool); SH=np.zeros(n,bool)
        d=FC.line_at(b,'FIB%s_DIR'%tag); FR=np.full(n,np.nan)
        for x in RET:
            L=FC.line_at(b,'FIB%s_%s'%(tag,x)); lg,sh=FC.level_events(b,L,u,'reject',dict(tol=p['tol'],conf=p['conf'])); m=((lg&(d>0))|(sh&(d<0)))&np.isnan(FR); FR[m]=L[m]; LG|=lg&(d>0); SH|=sh&(d<0)
        b['_fired']=FR; b['_leg']=np.abs(FC.line_at(b,'FIB%s_R236'%tag)-FC.line_at(b,'FIB%s_R500'%tag))/0.264
        return b,LG,SH
    def signal_fn(bars,p):
        if p['variant'].startswith('pullback'): b,LG,SH=_pb(bars,p); return FC.events_to_frame(b,LG,SH,fired=b['_fired'],leg=b['_leg'])
        return base_sig(bars,p)
    def state_fn(bars,p):
        if p['variant'].startswith('pullback'):
            b,LG,SH=_pb(bars,p); ev=np.where(LG&~SH,1,np.where(SH&~LG,-1,0)); return pd.Series(np.where(ev!=0,ev,np.nan)).ffill().fillna(0).values.astype(np.int8)
        return base_state(bars,p)
    return grid,signal_fn,state_fn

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
U0=5.0
```
```
# fd_levels2.py: the FIB line builder (verbatim)
LN={}                                   # name -> adj-domain array
def put(name,arr): LN[name]=np.asarray(arr,np.float64)
def rawline(name): return np.load(SRCL+name+'.npy').astype(np.float64)+off      # stored raw -> adj
def to_min(avail,vals,age=None):
    j=np.searchsorted(avail,ts,'right')-1; out=np.full(n,np.nan); m=j>=0; out[m]=vals[j[m]]
    if age is not None: out[m&((ts-avail[np.clip(j,0,None)])>age)]=np.nan
    return out
def agg(w):
    k=ts//(60*w); i0=np.r_[0,np.flatnonzero(np.diff(k))+1]; i1=np.r_[i0[1:],n]
    return o[i0],np.maximum.reduceat(h,i0),np.minimum.reduceat(l,i0),c[i1-1],(k[i0]+1)*60*w
def atr14(ah,al,ac):
    pc=np.r_[ac[0],ac[:-1]]; tr=np.maximum(ah-al,np.maximum(np.abs(ah-pc),np.abs(al-pc))); return pd.Series(tr).ewm(alpha=1/14,adjust=False).mean().values
def pivots(ah,al,k):
    m=len(ah); from numpy.lib.stride_tricks import sliding_window_view as sw
    ph=np.zeros(m,bool); pl=np.zeros(m,bool)
    if m>2*k+1:
        wh=sw(ah,2*k+1); wl=sw(al,2*k+1); ch=ah[k:m-k]; cl=al[k:m-k]
        ph[k:m-k]=(ch>=wh.max(1))&((wh==ch[:,None]).sum(1)==1); pl[k:m-k]=(cl<=wl.min(1))&((wl==cl[:,None]).sum(1)==1)
    return np.flatnonzero(ph),np.flatnonzero(pl)
@nb.njit(cache=True)
def first_break(ac,start,price,up,maxlen):
    m=len(ac)
    for k in range(start,min(m,start+maxlen)):
        if up==1 and ac[k]>price: return k
        if up==0 and ac[k]<price: return k
    return -1
FIBR=[('R236',.236),('R382',.382),('R500',.5),('R618',.618),('R650',.65),('R786',.786)]; FIBE=[('E1272',1.272),('E1618',1.618),('E2000',2.0)]
SIZES=[(5,'5',3*288*5),(15,'15',10*96*15),(60,'60',30*24*60)]
for w,tag,agemin in SIZES:
    ao,ah,al,ac,end=agg(w); atr=atr14(ah,al,ac); k=2
    ih,il=pivots(ah,al,k); age=agemin*60
    ev=sorted([(end[min(j+k,len(end)-1)],j,1,ah[j]) for j in ih]+[(end[min(j+k,len(end)-1)],j,-1,al[j]) for j in il])
    av=np.array([e[0] for e in ev],np.int64)
    # --- zigzag state at each event
    seq=[]; st=[]
    for a_,j,t,p in ev:
        if not seq or seq[-1][0]!=t: seq.append((t,p,j,a_))
        elif (t==1 and p>=seq[-1][1]) or (t==-1 and p<=seq[-1][1]): seq[-1]=(t,p,j,a_)
        if len(seq)>=3: st.append((a_,seq[-3][1],seq[-2][1],seq[-1][1],seq[-1][0]))
        elif len(seq)==2: st.append((a_,np.nan,seq[-2][1],seq[-1][1],seq[-1][0]))
        else: st.append((a_,np.nan,np.nan,np.nan,0))
    S=np.array(st,float); sav=S[:,0].astype(np.int64); Ap,Bp,Cp,Ct=S[:,1],S[:,2],S[:,3],S[:,4]
    # leg = B -> C (start B, end C)
    dirn=np.sign(Cp-Bp); rng=Cp-Bp
    for nm_,r in FIBR: put('FIB%s_%s'%(tag,nm_),to_min(sav,Cp-r*rng,age))
    for nm_,e in FIBE: put('FIB%s_%s'%(tag,nm_),to_min(sav,Bp+e*rng,age))
    put('FIB%s_DIR'%tag,to_min(sav,dirn,age))
```
- Event `reject` (tol 0.5, conf body, u = 5.0 pt fixed, touch tolerance tol*u): SHORT when previous close < L, high >= L - tol*u, close < L (and close < open if conf = body); LONG when previous close > L, low <= L + tol*u, close > L (and close > open if body); edge; fade of the level.
#### Filters of this cell (every B state module verbatim, with its defaults)
```
# B state modules and the helpers they call (verbatim)
# trig_trend_macd.py (verbatim)
"""MACD flips: zero (line zero cross), signal (line/signal cross = histogram sign flip), hist_turn (histogram direction change); each + _native. W-GRIDA.
keys: len (=fast; slow=round(fast*26/12), signal=round(fast*9/12)), width (hysteresis / min-move in vol units: zero & signal: band on macd / hist; hist_turn: min hist change per bar)."""
import os, sys, numpy as np
sys.path.insert(0, os.path.dirname(os.path.dirname(os.path.abspath(__file__)))); sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
from th_swap import iface
import ind, trend_common as tc
FAMILY = "trend"; DATA_NEED = "none"; OWNER = "W-GRIDA"; NATIVE_SKIP_FAMILIES = ("time",)
NAME = "macd"
DEFAULTS = dict(variant="signal", len=12, width=0.0)
_L = (6, 8, 12, 19, 26)
GRID = {"zero": [dict(len=n, width=w) for n in _L for w in (0.0, 0.1, 0.25)],
        "signal": [dict(len=n, width=w) for n in _L for w in (0.0, 0.05, 0.15)],
        "hist_turn": [dict(len=n, width=w) for n in _L for w in (0.0, 0.01, 0.03)]}
GRID["zero_native"] = [dict(p) for p in GRID["zero"]]; GRID["signal_native"] = [dict(p) for p in GRID["signal"]]; GRID["hist_turn_native"] = [dict(p) for p in GRID["hist_turn"]]
GRID_AXES = ("len", "width")
def state_fn(bars, params):
    b = iface.as_arrays(bars); v = params["variant"]; base = v.replace("_native", ""); f = tc.leff(bars, b, params["len"], v)
    sl = max(int(round(f * 26 / 12)), f + 1); sg = max(int(round(f * 9 / 12)), 2); m, s, hh = ind.macd(b["c"], f, sl, sg); w = float(params["width"])
    a = w * tc.vol(bars, b, v, 14) if w > 0 else 0.0
    if base == "zero": return tc.hold(m > a, m < -a)
    if base == "signal": return tc.hold(hh > a, hh < -a)
    d = np.diff(hh, prepend=np.nan); return tc.hold(d > a, d < -a)
def signal_fn(bars, params): return tc.frame_flips(state_fn(bars, params), iface.as_arrays(bars)["t_close"])

# ind.macd (verbatim)
def macd(c, fast=12, slow=26, sig=9):
    m = ema(c, fast) - ema(c, slow); s = ema(m, sig); return m, s, m - s
# trend_common.frame_flips (verbatim)
def frame_flips(st, t_close):
    """event = state changes sign from a nonzero opposite state (true flip)."""
    p = np.r_[0, st[:-1]]; return ind.to_frame((st == 1) & (p == -1), (st == -1) & (p == 1), t_close)
# trend_common.hold (verbatim)
@nb.njit(cache=True)
def hold(up, dn):
    o = np.zeros(len(up), np.int8); s = 0
    for i in range(len(up)):
        if up[i]: s = 1
        elif dn[i]: s = -1
        o[i] = s
    return o
# trend_common.leff (verbatim)
def leff(bars, b, n, variant):
    """effective lookback in bars"""
    n = float(n)
    if eff_native(bars, variant) and fam(bars) == 'activity': n = n * 60.0 / ref_spb(b)
    return int(min(max(round(n), 2), 300))
# trend_common.vol (verbatim)
def vol(bars, b, variant, L=14):
    """volatility unit array in points (NaN while warming)."""
    h, l, c = b['h'], b['l'], b['c']
    if not eff_native(bars, variant): return ind.atr(h, l, c, max(int(L), 2))
    if fam(bars) == 'price':
        B = ind.ema(ind.tr(h, l, c), 200); d = dts(b); L = max(int(L), 2)
        f = np.sqrt(ind.ema(d, 8 * L) / ind.ema(d, L)); return B * np.clip(f, 0.5, 2.0)
    dc = np.diff(c, prepend=c[0]); dc[0] = 0.0; Lb = leff(bars, b, L, variant)
    s = ind.rolling_std(dc, max(Lb, 3), 0); return np.maximum(s, 1e-9)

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
- EMA(span N) = pandas `ewm(span=N, adjust=False)`: alpha = 2/(N+1); first value = the FIRST CLOSE OF THE ROW (index 0, 2023-04-02 18:07:00 ET); recursion y_i = alpha*c_i + (1-alpha)*y_(i-1) from bar 0, one continuous series over ALL bars of the row across session, day and contract-roll boundaries (bars are NOT roll-adjusted, no reset, part bars included). Filter bit = close_i > EMA_i (long) / < (short), strict, at the signal bar close, bar i's own close is inside EMA_i.
- ATR_n (filter, hf_stack.wilder): TR_i = max(h-l, |h-pc|, |l-pc|) with pc = previous bar close and pc_0 = c_0 (so TR_0 = h_0-l_0); ATR = pandas `ewm(alpha=1/n, adjust=False)` of TR: y_0 = TR_0 (SEED = FIRST TR, NO SMA seed, no NaN warm-up), y_i = (1/n)*TR_i + (1-1/n)*y_(i-1); continuous over the whole row. vr = ATR14_i / max(ATR_S_i, 1e-9); bit set when vr <= x (same for long and short). NOTE the Supertrend ATR is a DIFFERENT average: ind.atr = ind.rma = Wilder with SMA seed (mean of the first n TRs placed at index n-1, NaN before), see the supertrend section.
- Cooldown / session rule (hf_stack.run_stack + block5, copied below): the signal list is first cut by `okb = ctx.part_ok & ctx.sess_ok & np.isin(ctx.sc, sessions)` with sessions = (1,): the signal bar must have part == 0 (not the unfinished last bar of a session) and sess_id % 10 == 1 (London, 02:00-08:30 ET). Then per cell, in time order, a signal is skipped when (i) XI < 0 (no valid entry/exit), (ii) a new `sess_id` instance resets everything (last_t = last_b = -1, count = 0: no position or cooldown carries across sessions), (iii) `ENT[u] <= last_t` (the new entry print is not after the previous exit print: position still open), (iv) `b < last_b + cool` (b = signal bar index in the row, last_b = XBR of the previous exit = searchsorted(bar t_close, exit print ts, 'right') = index of the first bar that closes AFTER the exit print, i.e. the bar in which the exit happened), (v) cap. cd1: cool = 1, so a new signal bar must have index >= last_b + 1, strictly later than the exit bar. cd5: cool = 5, index >= last_b + 5. Cooldown counts bars OF THE ROW (all bars, incl. non-Asia none inside the Asia instance), not minutes.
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
# session end used for the 'flat at session end' exit (02:00 Asia, 08:30 London, 12:00 NY AM): gcore2.py sess_end_fast and _TH (verbatim) ; hf_core.py walk_multi time-exit branch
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
- Flat at the session end (London: 08:30 ET): end instant of the trade's session = next boundary in ET minutes-of-day of (120, 510, 570, 720, 960, 1080) after the SIGNAL BAR's known_ts minute (Asia signal at 18:00-23:59 ET -> 02:00 ET next day; after midnight -> 02:00 same day; London signal 02:00-08:29 ET -> 08:30 ET same day). `ie = searchsorted(tape ts, end)`; a position still open when the walk reaches print ie-1 is closed there: exit = px[ie-1] - side*1 tick (xp = px[x] - s*1.0, unit = ticks). An entry whose first print >= known_ts+1 s is at/after the end is invalid (XI = -2, no trade).
```
# hf_stack.py l2_arrays / L2COLS / L2NAMES (verbatim; the vector here reads the ext files too, see KO_L2 in ko_eval.py)
L2COLS = ['ts', 'instr', 'trd_n', 'imb5', 'micro', 'mid', 'ofi5', 'big1_buy_vol', 'big1_sell_vol', 'swp_vol_buy', 'swp_vol_sell']
L2NAMES = ['imb5', 'micmid', 'ofi5', 'bigd', 'swpd']
def l2_arrays(ctx, b):
    """per-bar L2 state from the per-second table tables/NQ/1s (full history 2023-02..2026-10, all sessions incl. Asia): last full second strictly before known_ts - 1 s (causal). front instrument per day = max trades.
    returns dict name -> float array [n] (NaN = no state)"""
    n = ctx.n; tc = ctx.tc; out = {k: np.full(n, np.nan) for k in L2NAMES}
    ymb = tc.astype('datetime64[ns]').astype('datetime64[M]').astype(np.int64)
    for m in np.unique(ymb):
        ym = '%04d-%02d' % (1970 + m // 12, m % 12 + 1); f = f'/mnt/l2/l2vast/tables/NQ/1s/{ym}.parquet'
        if not os.path.exists(f): continue
        d = pd.read_parquet(f, columns=L2COLS); day = (d.ts.values // (86400 * 10 ** 9))
        tot = d.groupby([day, d.instr.values]).trd_n.transform('sum').values
        mx = pd.Series(tot).groupby(day).transform('max').values
        d = d[tot >= mx].reset_index(drop=True)
        ts = d.ts.values; sel = np.flatnonzero(ymb == m); idx = np.searchsorted(ts, tc[sel] - 10 ** 9, side='right') - 1; ok = idx >= 0; ii = idx[ok]; ss_ = sel[ok]
        good = (tc[ss_] - ts[ii]) < 30 * 10 ** 9
        ii = ii[good]; ss_ = ss_[good]
        out['imb5'][ss_] = d.imb5.values[ii]; out['micmid'][ss_] = (d.micro.values - d.mid.values)[ii]; out['ofi5'][ss_] = d.ofi5.values[ii]
        out['bigd'][ss_] = (d.big1_buy_vol.values - d.big1_sell_vol.values)[ii]; out['swpd'][ss_] = (d.swp_vol_buy.values - d.swp_vol_sell.values)[ii]
    return out
```
- L2 filter bits (21 imb5 > 0.15 | 22 micro - mid > 0 | 23 ofi5 > 0 | 24 big-print delta > 0 | 25 sweep delta > 0; long needs the condition, short its mirror; NaN fails both sides): inputs come from the per-second L2 table tables/NQ/1s (front instrument per UTC day = max total trades; for bar i the last row with ts <= known_ts_i - 1 s, used only if known_ts_i - ts < 30 s). ofi5 = Cont-Kukanov-Stoikov order-flow imbalance over 5 book levels summed within the 1-s bin, imb5 = 5-level size imbalance, micro - mid = size-weighted microprice minus mid; all built upstream from the exchange mbp-10 stream (the table builder is not in this code tree; NT8 can reproduce them only from a 10-level depth feed with the same definitions, unverified). THE L2 TABLE ENDS 2026-11-05: on trading dates 2026-11-06 onward every L2 bit is NaN -> false, so an L2-filter cell has NO signal that passes after 11-05 (the signal tables of those dates show BLOCK on the L2 column).
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 2, 9, 14, 23. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | ema200 | atr14 | atr100 | atr800 | vr100 | vr800 | state_macd | FIB5_R236 | FIB5_R382 | FIB5_R500 | FIB5_R618 | FIB5_R650 | FIB5_R786 | FIB5_E1272 | FIB5_E1618 | FIB5_E2000 | fired | LONG | SHORT | module side | L2 imb5 | L2 micro-mid | L2 ofi5 | L2 bigd | L2 swpd | trade side | bits (word & mask == mask) L,S
183839 | 2026-10-30 01:21:00 | 29015.50 | 29017.00 | 29004.50 | 29006.50 | 760 | -8 | 0 | 28968.28 | 29303.69 | 31.201 | 43.863 | 38.615 | 0.711 | 0.808 | 1 | 29004.29 | 29009.73 | 29014.12 | 29018.52 | 29019.71 | 29024.78 | 28985.37 | 28972.48 | 28958.25 | FIB5_R618 | 0 | 1 | -1 | 0.1613 | 0.1250 | -62.0000 | 0.0000 | -3.0000 | -1 | L0S0
183840 | 2026-10-30 01:28:00 | 29006.50 | 29022.50 | 28999.25 | 29009.75 | 1246 | -86 | 0 | 28968.74 | 29300.77 | 30.633 | 43.657 | 38.595 | 0.702 | 0.794 | 1 | 29031.03 | 29024.24 | 29018.75 | 29013.26 | 29011.78 | 29005.45 | 29054.65 | 29070.74 | 29088.50 | FIB5_R786 | 1 | 0 | 1 | 0.0000 | 0.0000 | -17.0000 | 0.0000 | 0.0000 | 1 | L0S0
183841 | 2026-10-30 01:35:00 | 29009.50 | 29034.75 | 29004.50 | 29016.00 | 971 | 1 | 0 | 28969.17 | 29297.93 | 30.605 | 43.523 | 38.585 | 0.703 | 0.793 | 1 | 29031.03 | 29024.24 | 29018.75 | 29013.26 | 29011.78 | 29005.45 | 29054.65 | 29070.74 | 29088.50 | . | 0 | 0 | 0 | -0.0476 | -0.1660 | -40.0000 | 0.0000 | 0.0000 | 0 | L0S0
183842 | 2026-10-30 01:42:00 | 29016.75 | 29021.75 | 28991.25 | 29000.00 | 1113 | -133 | 0 | 28969.51 | 29294.97 | 30.598 | 43.392 | 38.575 | 0.705 | 0.793 | 1 | 29009.34 | 29015.58 | 29020.62 | 29025.67 | 29027.04 | 29032.85 | 28987.62 | 28972.83 | 28956.50 | FIB5_R500 | 0 | 1 | -1 | -0.2381 | 0.0000 | 46.0000 | 0.0000 | 6.0000 | -1 | L0S0
183843 | 2026-10-30 01:49:00 | 28998.75 | 29011.00 | 28985.00 | 28996.50 | 1047 | 21 | 0 | 28969.77 | 29292.00 | 30.269 | 43.218 | 38.559 | 0.700 | 0.785 | 1 | 29009.34 | 29015.58 | 29020.62 | 29025.67 | 29027.04 | 29032.85 | 28987.62 | 28972.83 | 28956.50 | FIB5_R236 | 0 | 1 | -1 | -0.0435 | 0.0000 | 33.0000 | 0.0000 | 0.0000 | -1 | L0S0
183844 | 2026-10-30 01:56:00 | 28997.00 | 28997.00 | 28974.00 | 28981.75 | 1015 | -159 | 0 | 28969.89 | 29288.91 | 29.750 | 43.016 | 38.540 | 0.692 | 0.772 | -1 | 29026.37 | 29021.19 | 29017.00 | 29012.81 | 29011.68 | 29006.85 | 29044.41 | 29056.69 | 29070.25 | . | 0 | 0 | 0 | 0.0370 | 0.0000 | 31.0000 | 0.0000 | 0.0000 | 0 | L0S0
183845 | 2026-10-30 01:59:59 | 28980.75 | 28985.25 | 28963.50 | 28979.75 | 1111 | -93 | 1 | 28969.95 | 29285.84 | 29.179 | 42.804 | 38.519 | 0.682 | 0.758 | -1 | 29026.37 | 29021.19 | 29017.00 | 29012.81 | 29011.68 | 29006.85 | 29044.41 | 29056.69 | 29070.25 | . | 0 | 0 | 0 | -0.2174 | 0.0000 | -26.0000 | 0.0000 | 0.0000 | 0 | L0S1
183846 | 2026-10-30 02:07:00 | 28979.50 | 28981.25 | 28955.50 | 28955.75 | 1264 | -44 | 0 | 28969.89 | 29282.55 | 28.934 | 42.633 | 38.503 | 0.679 | 0.751 | -1 | 29026.37 | 29021.19 | 29017.00 | 29012.81 | 29011.68 | 29006.85 | 29044.41 | 29056.69 | 29070.25 | . | 0 | 0 | 0 | -0.0909 | 0.0000 | -28.0000 | 0.0000 | 0.0000 | 0 | L0S1
183847 | 2026-10-30 02:14:00 | 28956.25 | 28967.25 | 28953.25 | 28958.00 | 1151 | 81 | 0 | 28969.79 | 29279.32 | 27.867 | 42.347 | 38.472 | 0.658 | 0.724 | -1 | 29026.37 | 29021.19 | 29017.00 | 29012.81 | 29011.68 | 29006.85 | 29044.41 | 29056.69 | 29070.25 | . | 0 | 0 | 0 | -0.1034 | 0.0000 | 115.0000 | 0.0000 | 0.0000 | 0 | L0S0
183848 | 2026-10-30 02:21:00 | 28959.00 | 29003.25 | 28954.00 | 28985.75 | 1952 | 36 | 0 | 28969.97 | 29276.40 | 29.394 | 42.416 | 38.486 | 0.693 | 0.764 | -1 | 29026.37 | 29021.19 | 29017.00 | 29012.81 | 29011.68 | 29006.85 | 29044.41 | 29056.69 | 29070.25 | . | 0 | 0 | 0 | 0.0833 | 0.1660 | -7.0000 | 0.0000 | 0.0000 | 0 | L0S1
183849 | 2026-10-30 02:28:00 | 28985.25 | 28989.25 | 28957.25 | 28968.00 | 907 | 15 | 0 | 28969.98 | 29273.33 | 29.581 | 42.312 | 38.477 | 0.699 | 0.769 | -1 | 29026.37 | 29021.19 | 29017.00 | 29012.81 | 29011.68 | 29006.85 | 29044.41 | 29056.69 | 29070.25 | . | 0 | 0 | 0 | -0.1429 | 0.0000 | 57.0000 | 0.0000 | 0.0000 | 0 | L0S0
183850 | 2026-10-30 02:35:00 | 28967.75 | 29062.00 | 28964.25 | 29020.00 | 3590 | 218 | 0 | 28971.27 | 29270.81 | 34.450 | 42.866 | 38.552 | 0.804 | 0.894 | -1 | 28972.48 | 28984.38 | 28994.00 | 29003.62 | 29006.22 | 29017.31 | 28931.08 | 28902.88 | 28871.75 | . | 0 | 0 | 0 | 0.2381 | 0.4492 | -7.0000 | 0.0000 | -2.0000 | 0 | L0S1
183851 | 2026-10-30 02:42:00 | 29018.50 | 29047.50 | 29012.25 | 29019.50 | 1171 | 21 | 0 | 28971.78 | 29268.31 | 34.507 | 42.790 | 38.547 | 0.806 | 0.895 | -1 | 28972.48 | 28984.38 | 28994.00 | 29003.62 | 29006.22 | 29017.31 | 28931.08 | 28902.88 | 28871.75 | FIB5_R786 | 1 | 0 | 1 | 0.0000 | -0.1660 | -62.0000 | 0.0000 | 0.0000 | 1 | L0S1
183852 | 2026-10-30 02:49:00 | 29020.00 | 29026.75 | 28978.75 | 29001.25 | 1186 | -16 | 0 | 28972.06 | 29265.65 | 35.471 | 42.842 | 38.559 | 0.828 | 0.920 | -1 | 28972.48 | 28984.38 | 28994.00 | 29003.62 | 29006.22 | 29017.31 | 28931.08 | 28902.88 | 28871.75 | . | 0 | 0 | 0 | 0.1429 | 0.0000 | -43.0000 | 0.0000 | 0.0000 | 0 | L0S1
183853 | 2026-10-30 02:56:00 | 29000.50 | 29012.50 | 28993.25 | 28996.75 | 746 | -72 | 0 | 28972.22 | 29262.98 | 34.312 | 42.606 | 38.535 | 0.805 | 0.890 | -1 | 29036.34 | 29020.46 | 29007.62 | 28994.79 | 28991.31 | 28976.52 | 29091.58 | 29129.21 | 29170.75 | FIB5_R500 | 0 | 1 | -1 | -0.1304 | 0.0000 | -122.0000 | 0.0000 | 0.0000 | -1 | L0S1
183854 | 2026-10-30 03:03:00 | 28994.50 | 29002.00 | 28978.00 | 28995.75 | 973 | 57 | 0 | 28972.37 | 29260.32 | 33.576 | 42.420 | 38.517 | 0.792 | 0.872 | -1 | 29036.34 | 29020.46 | 29007.62 | 28994.79 | 28991.31 | 28976.52 | 29091.58 | 29129.21 | 29170.75 | FIB5_R618 | 1 | 0 | 1 | 0.0435 | 0.0000 | -197.0000 | 0.0000 | 0.0000 | 1 | L0S1
183855 | 2026-10-30 03:10:00 | 28994.25 | 29011.00 | 28973.75 | 28987.75 | 1185 | 27 | 0 | 28972.54 | 29257.61 | 33.838 | 42.368 | 38.515 | 0.799 | 0.879 | -1 | 28998.40 | 29010.55 | 29020.38 | 29030.20 | 29032.86 | 29044.18 | 28956.11 | 28927.30 | 28895.50 | FIB5_R236 | 0 | 1 | -1 | 0.0714 | 0.1660 | 86.0000 | 0.0000 | 0.0000 | -1 | L0S0
183856 | 2026-10-30 03:17:00 | 28989.00 | 28999.75 | 28970.50 | 28978.75 | 757 | -7 | 0 | 28972.60 | 29254.83 | 33.510 | 42.237 | 38.504 | 0.793 | 0.870 | -1 | 28998.40 | 29010.55 | 29020.38 | 29030.20 | 29032.86 | 29044.18 | 28956.11 | 28927.30 | 28895.50 | . | 0 | 0 | 0 | -0.2000 | 0.1250 | 96.0000 | 0.0000 | 0.0000 | 0 | L0S0
183857 | 2026-10-30 03:24:00 | 28978.25 | 28997.75 | 28966.00 | 28981.00 | 992 | 38 | 0 | 28972.66 | 29252.11 | 33.385 | 42.132 | 38.495 | 0.792 | 0.867 | -1 | 28998.40 | 29010.55 | 29020.38 | 29030.20 | 29032.86 | 29044.18 | 28956.11 | 28927.30 | 28895.50 | . | 0 | 0 | 0 | -0.0400 | 0.0000 | 25.0000 | 0.0000 | 0.0000 | 0 | L0S0
183858 | 2026-10-30 03:31:00 | 28980.25 | 28980.25 | 28957.75 | 28971.25 | 976 | 8 | 0 | 28972.64 | 29249.31 | 32.661 | 41.943 | 38.476 | 0.779 | 0.849 | -1 | 28998.40 | 29010.55 | 29020.38 | 29030.20 | 29032.86 | 29044.18 | 28956.11 | 28927.30 | 28895.50 | . | 0 | 0 | 0 | 0.0000 | 0.0000 | 53.0000 | 0.0000 | 0.0000 | 0 | L0S0
183859 | 2026-10-30 03:38:00 | 28970.25 | 28977.00 | 28955.25 | 28960.25 | 825 | -21 | 0 | 28972.59 | 29246.44 | 31.881 | 41.741 | 38.455 | 0.764 | 0.829 | -1 | 28998.40 | 29010.55 | 29020.38 | 29030.20 | 29032.86 | 29044.18 | 28956.11 | 28927.30 | 28895.50 | . | 0 | 0 | 0 | -0.4000 | 0.0000 | -107.0000 | 0.0000 | 0.0000 | 0 | L0S1
183860 | 2026-10-30 03:45:00 | 28960.25 | 28980.00 | 28952.50 | 28969.00 | 801 | 51 | 0 | 28972.56 | 29243.68 | 31.568 | 41.599 | 38.442 | 0.759 | 0.821 | -1 | 28998.40 | 29010.55 | 29020.38 | 29030.20 | 29032.86 | 29044.18 | 28956.11 | 28927.30 | 28895.50 | FIB5_E1272 | 1 | 0 | 1 | -0.1304 | -0.1660 | -28.0000 | 0.0000 | 0.0000 | 1 | L0S1
183861 | 2026-10-30 03:52:00 | 28967.25 | 28972.00 | 28923.25 | 28933.25 | 1574 | -84 | 0 | 28972.22 | 29240.59 | 32.796 | 41.670 | 38.455 | 0.787 | 0.853 | -1 | 28998.40 | 29010.55 | 29020.38 | 29030.20 | 29032.86 | 29044.18 | 28956.11 | 28927.30 | 28895.50 | . | 0 | 0 | 0 | 0.2000 | 0.0000 | -21.0000 | 0.0000 | 0.0000 | 0 | L0S1
183862 | 2026-10-30 03:59:00 | 28933.00 | 28946.75 | 28913.00 | 28945.50 | 2014 | -580 | 0 | 28971.68 | 29237.65 | 32.864 | 41.591 | 38.449 | 0.790 | 0.855 | -1 | 28998.40 | 29010.55 | 29020.38 | 29030.20 | 29032.86 | 29044.18 | 28956.11 | 28927.30 | 28895.50 | FIB5_E1618 | 1 | 0 | 1 | -0.1111 | 0.1660 | -163.0000 | 0.0000 | 0.0000 | 1 | L0S1
183863 | 2026-10-30 04:06:00 | 28945.25 | 28950.75 | 28907.00 | 28918.00 | 2176 | 70 | 0 | 28970.97 | 29234.47 | 33.641 | 41.613 | 38.455 | 0.808 | 0.875 | -1 | 28979.71 | 28979.52 | 28979.38 | 28979.23 | 28979.19 | 28979.02 | 28980.34 | 28980.77 | 28981.25 | . | 0 | 0 | 0 | -0.2727 | 0.0000 | -22.0000 | 0.0000 | 0.0000 | 0 | L0S1
183864 | 2026-10-30 04:13:00 | 28919.50 | 28929.25 | 28883.75 | 28904.00 | 2221 | -63 | 0 | 28969.96 | 29231.18 | 34.488 | 41.652 | 38.464 | 0.828 | 0.897 | -1 | 28928.81 | 28938.59 | 28946.50 | 28954.41 | 28956.55 | 28965.66 | 28894.78 | 28871.59 | 28846.00 | FIB5_R236 | 0 | 1 | -1 | -0.1429 | -0.3008 | 84.0000 | 0.0000 | 0.0000 | -1 | L0S0
183865 | 2026-10-30 04:20:00 | 28903.50 | 28919.50 | 28889.75 | 28898.00 | 1728 | 104 | 0 | 28969.16 | 29227.87 | 34.150 | 41.533 | 38.453 | 0.822 | 0.888 | -1 | 28928.81 | 28938.59 | 28946.50 | 28954.41 | 28956.55 | 28965.66 | 28894.78 | 28871.59 | 28846.00 | . | 0 | 0 | 0 | 0.2000 | 0.0000 | 243.0000 | 0.0000 | 3.0000 | 0 | L0S0
183866 | 2026-10-30 04:27:00 | 28897.75 | 28922.25 | 28883.50 | 28903.75 | 1416 | 6 | 0 | 28968.53 | 29224.64 | 34.479 | 41.505 | 38.454 | 0.831 | 0.897 | -1 | 28899.56 | 28909.34 | 28917.25 | 28925.16 | 28927.30 | 28936.41 | 28865.53 | 28842.34 | 28816.75 | . | 0 | 0 | 0 | -0.2632 | 0.0000 | 120.0000 | 0.0000 | 0.0000 | 0 | L0S0
183867 | 2026-10-30 04:34:00 | 28905.75 | 28917.00 | 28884.75 | 28909.25 | 1222 | -40 | 0 | 28967.99 | 29221.50 | 34.319 | 41.412 | 38.446 | 0.829 | 0.893 | -1 | 28899.56 | 28909.34 | 28917.25 | 28925.16 | 28927.30 | 28936.41 | 28865.53 | 28842.34 | 28816.75 | FIB5_R236 | 1 | 0 | 1 | 0.1765 | 0.0000 | 108.0000 | 0.0000 | 0.0000 | 1 | L0S0
183868 | 2026-10-30 04:41:00 | 28909.00 | 28936.25 | 28908.00 | 28925.00 | 1242 | 26 | 0 | 28967.62 | 29218.55 | 33.886 | 41.281 | 38.433 | 0.821 | 0.882 | -1 | 28899.56 | 28909.34 | 28917.25 | 28925.16 | 28927.30 | 28936.41 | 28865.53 | 28842.34 | 28816.75 | . | 0 | 0 | 0 | 0.0000 | 0.0000 | 48.0000 | 0.0000 | 0.0000 | 0 | L0S0
183869 | 2026-10-30 04:48:00 | 28926.00 | 28958.75 | 28923.75 | 28943.25 | 1494 | 8 | 0 | 28967.37 | 29215.81 | 33.965 | 41.218 | 38.429 | 0.824 | 0.884 | -1 | 28899.37 | 28909.19 | 28917.12 | 28925.06 | 28927.21 | 28936.36 | 28865.21 | 28841.94 | 28816.25 | . | 0 | 0 | 0 | 0.2903 | 0.0742 | -107.0000 | 0.0000 | 0.0000 | 0 | L0S1
183870 | 2026-10-30 04:55:00 | 28943.50 | 28993.00 | 28941.00 | 28991.00 | 1616 | 162 | 0 | 28967.45 | 29213.58 | 35.254 | 41.326 | 38.446 | 0.853 | 0.917 | 1 | 28899.37 | 28909.19 | 28917.12 | 28925.06 | 28927.21 | 28936.36 | 28865.21 | 28841.94 | 28816.25 | . | 0 | 0 | 0 | 0.0000 | 0.0000 | 25.0000 | 0.0000 | 0.0000 | 0 | L0S0
183871 | 2026-10-30 05:02:00 | 28990.25 | 28994.25 | 28972.00 | 28990.00 | 1391 | 81 | 0 | 28967.61 | 29211.35 | 34.325 | 41.135 | 38.426 | 0.834 | 0.893 | 1 | 28899.37 | 28909.19 | 28917.12 | 28925.06 | 28927.21 | 28936.36 | 28865.21 | 28841.94 | 28816.25 | . | 0 | 0 | 0 | 0.0909 | 0.0000 | 12.0000 | 0.0000 | 0.0000 | 0 | L0S0
183872 | 2026-10-30 05:09:00 | 28985.00 | 29007.25 | 28964.75 | 28972.25 | 1157 | 57 | 0 | 28967.71 | 29208.97 | 34.909 | 41.149 | 38.431 | 0.848 | 0.908 | 1 | 28899.37 | 28909.19 | 28917.12 | 28925.06 | 28927.21 | 28936.36 | 28865.21 | 28841.94 | 28816.25 | . | 0 | 0 | 0 | 0.0833 | 0.0000 | -71.0000 | 0.0000 | 2.0000 | 0 | L0S0
183873 | 2026-10-30 05:16:00 | 28973.00 | 28974.25 | 28941.00 | 28948.50 | 1098 | -164 | 0 | 28967.62 | 29206.38 | 34.790 | 41.070 | 38.424 | 0.847 | 0.905 | 1 | 28899.37 | 28909.19 | 28917.12 | 28925.06 | 28927.21 | 28936.36 | 28865.21 | 28841.94 | 28816.25 | . | 0 | 0 | 0 | -0.2143 | -0.1250 | 6.0000 | 0.0000 | 5.0000 | 0 | L0S0
183874 | 2026-10-30 05:23:00 | 28948.75 | 28958.00 | 28908.00 | 28910.75 | 1794 | -72 | 0 | 28967.14 | 29203.44 | 35.877 | 41.159 | 38.439 | 0.872 | 0.933 | 1 | 28978.04 | 28959.98 | 28945.38 | 28930.77 | 28926.81 | 28909.98 | 29040.91 | 29083.73 | 29131.00 | FIB5_R382 | 0 | 1 | -1 | -0.1538 | 0.0000 | -63.0000 | 0.0000 | 0.0000 | -1 | L0S0
183875 | 2026-10-30 05:30:00 | 28910.00 | 28926.75 | 28904.50 | 28917.75 | 1633 | -3 | 0 | 28966.62 | 29200.60 | 34.903 | 40.970 | 38.418 | 0.852 | 0.909 | -1 | 28978.04 | 28959.98 | 28945.38 | 28930.77 | 28926.81 | 28909.98 | 29040.91 | 29083.73 | 29131.00 | FIB5_R786 | 1 | 0 | 1 | -0.1875 | -0.1875 | -3.0000 | 0.0000 | 0.0000 | 1 | L0S1
183876 | 2026-10-30 05:37:00 | 28918.00 | 28935.00 | 28897.50 | 28925.50 | 1860 | -142 | 0 | 28966.08 | 29197.86 | 35.089 | 40.935 | 38.417 | 0.857 | 0.913 | -1 | 28978.04 | 28959.98 | 28945.38 | 28930.77 | 28926.81 | 28909.98 | 29040.91 | 29083.73 | 29131.00 | . | 0 | 0 | 0 | 0.2174 | 0.0000 | 18.0000 | 0.0000 | 2.0000 | 0 | L0S0
183877 | 2026-10-30 05:44:00 | 28927.50 | 28939.00 | 28920.00 | 28924.00 | 1028 | -4 | 0 | 28965.84 | 29195.13 | 33.940 | 40.716 | 38.393 | 0.834 | 0.884 | -1 | 28978.04 | 28959.98 | 28945.38 | 28930.77 | 28926.81 | 28909.98 | 29040.91 | 29083.73 | 29131.00 | FIB5_R618 | 0 | 1 | -1 | -0.2174 | 0.0000 | 151.0000 | 0.0000 | 0.0000 | -1 | L0S0
183878 | 2026-10-30 05:51:00 | 28925.25 | 28925.25 | 28878.75 | 28887.00 | 2018 | -254 | 0 | 28964.99 | 29192.07 | 34.837 | 40.774 | 38.403 | 0.854 | 0.907 | -1 | 28978.04 | 28959.98 | 28945.38 | 28930.77 | 28926.81 | 28909.98 | 29040.91 | 29083.73 | 29131.00 | . | 0 | 0 | 0 | -0.1579 | 0.0000 | 87.0000 | 0.0000 | 0.0000 | 0 | L0S0
183879 | 2026-10-30 05:58:00 | 28887.25 | 28887.25 | 28871.50 | 28882.50 | 1533 | 39 | 0 | 28964.21 | 29188.99 | 33.473 | 40.523 | 38.375 | 0.826 | 0.872 | -1 | 28929.21 | 28923.15 | 28918.25 | 28913.35 | 28912.03 | 28906.38 | 28950.29 | 28964.65 | 28980.50 | . | 0 | 0 | 0 | -0.2308 | -0.3008 | 32.0000 | 0.0000 | 0.0000 | 0 | L0S0
183880 | 2026-10-30 06:05:00 | 28883.50 | 28892.50 | 28855.25 | 28875.00 | 2544 | 88 | 0 | 28962.86 | 29185.86 | 33.743 | 40.491 | 38.373 | 0.833 | 0.879 | -1 | 28929.21 | 28923.15 | 28918.25 | 28913.35 | 28912.03 | 28906.38 | 28950.29 | 28964.65 | 28980.50 | . | 0 | 0 | 0 | 0.2000 | 0.0000 | -45.0000 | 0.0000 | -2.0000 | 0 | L0S1
183881 | 2026-10-30 06:12:00 | 28873.00 | 28886.00 | 28853.75 | 28855.00 | 1592 | -136 | 0 | 28961.94 | 29182.57 | 33.637 | 40.408 | 38.366 | 0.832 | 0.877 | -1 | 28929.21 | 28923.15 | 28918.25 | 28913.35 | 28912.03 | 28906.38 | 28950.29 | 28964.65 | 28980.50 | . | 0 | 0 | 0 | 0.1304 | 0.0000 | 208.0000 | 0.0000 | 0.0000 | 0 | L0S0
183882 | 2026-10-30 06:19:00 | 28855.50 | 28863.00 | 28836.25 | 28853.00 | 2226 | -222 | 0 | 28960.51 | 29179.29 | 33.145 | 40.272 | 38.351 | 0.823 | 0.864 | -1 | 28929.21 | 28923.15 | 28918.25 | 28913.35 | 28912.03 | 28906.38 | 28950.29 | 28964.65 | 28980.50 | . | 0 | 0 | 0 | -0.1333 | 0.0000 | -284.0000 | 0.0000 | 0.0000 | 0 | L0S1
183883 | 2026-10-30 06:26:00 | 28852.25 | 28875.75 | 28849.75 | 28864.75 | 1313 | -17 | 0 | 28959.78 | 29176.16 | 32.634 | 40.129 | 38.336 | 0.813 | 0.851 | -1 | 28929.21 | 28923.15 | 28918.25 | 28913.35 | 28912.03 | 28906.38 | 28950.29 | 28964.65 | 28980.50 | . | 0 | 0 | 0 | 0.0370 | -0.1660 | -25.0000 | 0.0000 | 0.0000 | 0 | L0S1
183884 | 2026-10-30 06:33:00 | 28863.75 | 28881.50 | 28857.25 | 28879.75 | 1126 | 18 | 0 | 28959.22 | 29173.21 | 32.035 | 39.970 | 38.318 | 0.801 | 0.836 | -1 | 28929.21 | 28923.15 | 28918.25 | 28913.35 | 28912.03 | 28906.38 | 28950.29 | 28964.65 | 28980.50 | . | 0 | 0 | 0 | 0.1613 | 0.1250 | 103.0000 | 0.0000 | 0.0000 | 0 | L0S0
183885 | 2026-10-30 06:40:00 | 28880.00 | 28885.25 | 28861.25 | 28867.00 | 1109 | -25 | 0 | 28958.66 | 29170.17 | 31.461 | 39.810 | 38.300 | 0.790 | 0.821 | -1 | 28860.50 | 28875.50 | 28887.62 | 28899.75 | 28903.04 | 28917.01 | 28808.30 | 28772.75 | 28733.50 | FIB5_R500 | 0 | 1 | -1 | 0.0833 | 0.0000 | -143.0000 | 0.0000 | 0.0000 | -1 | L0S1
183886 | 2026-10-30 06:47:00 | 28867.75 | 28869.75 | 28841.75 | 28848.00 | 1326 | -30 | 0 | 28957.87 | 29166.96 | 31.214 | 39.692 | 38.287 | 0.786 | 0.815 | -1 | 28860.50 | 28875.50 | 28887.62 | 28899.75 | 28903.04 | 28917.01 | 28808.30 | 28772.75 | 28733.50 | . | 0 | 0 | 0 | -0.2000 | 0.0000 | 68.0000 | 0.0000 | 0.0000 | 0 | L0S0
183887 | 2026-10-30 06:54:00 | 28845.50 | 28851.00 | 28836.75 | 28848.50 | 985 | -3 | 0 | 28957.25 | 29163.79 | 30.002 | 39.438 | 38.257 | 0.761 | 0.784 | -1 | 28860.50 | 28875.50 | 28887.62 | 28899.75 | 28903.04 | 28917.01 | 28808.30 | 28772.75 | 28733.50 | . | 0 | 0 | 0 | -0.0625 | 0.0000 | -56.0000 | 0.0000 | 0.0000 | 0 | L0S1
183888 | 2026-10-30 07:01:00 | 28849.00 | 28863.00 | 28835.50 | 28840.00 | 2284 | 82 | 0 | 28955.85 | 29160.57 | 29.824 | 39.319 | 38.244 | 0.759 | 0.780 | -1 | 28873.69 | 28866.53 | 28860.75 | 28854.97 | 28853.40 | 28846.74 | 28898.58 | 28915.53 | 28934.25 | FIB5_R500 | 0 | 1 | -1 | -0.2903 | 0.0000 | -359.0000 | 0.0000 | -7.0000 | -1 | L0S1
183889 | 2026-10-30 07:08:00 | 28839.25 | 28858.00 | 28818.75 | 28839.50 | 3200 | -130 | 0 | 28953.81 | 29157.38 | 30.497 | 39.318 | 38.245 | 0.776 | 0.797 | -1 | 28873.69 | 28866.53 | 28860.75 | 28854.97 | 28853.40 | 28846.74 | 28898.58 | 28915.53 | 28934.25 | . | 0 | 0 | 0 | -0.2222 | 0.0000 | 18.0000 | 0.0000 | 0.0000 | 0 | L0S0
183890 | 2026-10-30 07:15:00 | 28838.00 | 28854.50 | 28832.75 | 28845.25 | 1158 | 36 | 0 | 28953.13 | 29154.27 | 29.872 | 39.142 | 38.225 | 0.763 | 0.781 | -1 | 28873.69 | 28866.53 | 28860.75 | 28854.97 | 28853.40 | 28846.74 | 28898.58 | 28915.53 | 28934.25 | . | 0 | 0 | 0 | -0.0769 | -0.1660 | 171.0000 | 0.0000 | 0.0000 | 0 | L0S0
183891 | 2026-10-30 07:22:00 | 28845.75 | 28850.00 | 28826.25 | 28844.50 | 1182 | -74 | 0 | 28952.41 | 29151.19 | 29.435 | 38.988 | 38.206 | 0.755 | 0.770 | -1 | 28834.44 | 28844.15 | 28852.00 | 28859.85 | 28861.97 | 28871.02 | 28800.66 | 28777.65 | 28752.25 | FIB5_R500 | 0 | 1 | -1 | 0.0909 | 0.0000 | 24.0000 | 0.0000 | 0.0000 | -1 | L0S0
183892 | 2026-10-30 07:29:00 | 28845.25 | 28857.00 | 28823.00 | 28830.25 | 1410 | 42 | 0 | 28951.54 | 29147.99 | 29.761 | 38.938 | 38.201 | 0.764 | 0.779 | -1 | 28834.44 | 28844.15 | 28852.00 | 28859.85 | 28861.97 | 28871.02 | 28800.66 | 28777.65 | 28752.25 | . | 0 | 0 | 0 | -0.1111 | 0.0000 | -89.0000 | 0.0000 | 0.0000 | 0 | L0S1
183893 | 2026-10-30 07:36:00 | 28830.00 | 28844.25 | 28811.75 | 28823.50 | 2031 | -5 | 0 | 28950.20 | 29144.77 | 29.957 | 38.874 | 38.194 | 0.771 | 0.784 | -1 | 28834.44 | 28844.15 | 28852.00 | 28859.85 | 28861.97 | 28871.02 | 28800.66 | 28777.65 | 28752.25 | FIB5_R236 | 0 | 1 | -1 | -0.2727 | 0.0000 | -43.0000 | 0.0000 | 0.0000 | -1 | L0S1
183894 | 2026-10-30 07:43:00 | 28822.75 | 28830.25 | 28787.50 | 28788.25 | 2712 | -414 | 0 | 28948.11 | 29141.22 | 30.870 | 38.913 | 38.200 | 0.793 | 0.808 | -1 | 28834.44 | 28844.15 | 28852.00 | 28859.85 | 28861.97 | 28871.02 | 28800.66 | 28777.65 | 28752.25 | . | 0 | 0 | 0 | 0.1628 | 0.0000 | -115.0000 | 0.0000 | 0.0000 | 0 | L0S1
183895 | 2026-10-30 07:50:00 | 28788.00 | 28791.75 | 28767.50 | 28773.00 | 3131 | 15 | 0 | 28945.38 | 29137.55 | 30.398 | 38.766 | 38.182 | 0.784 | 0.796 | -1 | 28847.97 | 28842.39 | 28837.88 | 28833.36 | 28832.14 | 28826.94 | 28867.40 | 28880.64 | 28895.25 | . | 0 | 0 | 0 | 0.2308 | 0.1875 | -73.0000 | 0.0000 | 0.0000 | 0 | L0S1
183896 | 2026-10-30 07:57:00 | 28772.00 | 28793.25 | 28762.75 | 28787.00 | 2131 | 81 | 0 | 28943.61 | 29134.07 | 30.405 | 38.683 | 38.173 | 0.786 | 0.797 | -1 | 28847.97 | 28842.39 | 28837.88 | 28833.36 | 28832.14 | 28826.94 | 28867.40 | 28880.64 | 28895.25 | . | 0 | 0 | 0 | -0.0833 | 0.0000 | 111.0000 | 0.0000 | 0.0000 | 0 | L0S0
183897 | 2026-10-30 08:04:00 | 28787.50 | 28842.00 | 28786.50 | 28819.75 | 4084 | 96 | 0 | 28941.03 | 29130.94 | 32.197 | 38.852 | 38.194 | 0.829 | 0.843 | -1 | 28847.97 | 28842.39 | 28837.88 | 28833.36 | 28832.14 | 28826.94 | 28867.40 | 28880.64 | 28895.25 | . | 0 | 0 | 0 | 0.2800 | 0.2500 | 101.0000 | 0.0000 | -3.0000 | 0 | L0S0
183898 | 2026-10-30 08:11:00 | 28819.25 | 28835.00 | 28805.75 | 28816.50 | 2233 | -207 | 0 | 28939.69 | 29127.81 | 31.987 | 38.756 | 38.183 | 0.825 | 0.838 | -1 | 28847.97 | 28842.39 | 28837.88 | 28833.36 | 28832.14 | 28826.94 | 28867.40 | 28880.64 | 28895.25 | FIB5_R618 | 0 | 1 | -1 | -0.1429 | 0.0000 | -103.0000 | 0.0000 | -2.0000 | -1 | L0S1
```
