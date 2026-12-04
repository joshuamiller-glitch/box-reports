# KO_PACK_90: LND07 = LT28 (London, tm10, xmarket_rates with_ZN, filter vr100_1.5, bracket e_t120_s120_T60_cd5) - build pack with trade lists (EX-LON, 2026-12-03; research only)

**Labels.** EXACT engine (EX-LON2, 1 lot bare MF1, fee in, 42 months, IN-SAMPLE; London_ABCD_exact.csv): P0..P4 +18,752 / +2,660 / +17,308 / +8,688 / +26,504; Aug-Oct 2023 +1,728, Jan-Mar 2025 +7,219; **max DD 58,444**; worst week 11,206; 42 months +27,892; 5,702 trades; long share 0.49; all five periods positive True; corr with live London +0.022, CRUDE +0.018, IMB +0.002, BOND +0.015; worst-20-days corr -0.75. Gate (London_LND_sel.csv, LT28): literal status FAIL, tierA / tierAB / tierFULL1 True: it fails only the bracket neighbour stop-1 (e_t120_s60_T60_cd5, worst perturbed P0 -29,502). Gate-sheet base tape P0..P4 +42,772 / +36,741 / +39,040 / +39,935 / +23,953 (tape on the first-record row; the exact run is far lower: exact and tape are far apart on this cell).
**READ THIS BEFORE BUILDING:** a 1-lot max DD of 58k against a 42-month net of +27.9k is a high-risk book (EX-FIT hedge test: LND07 x4 adds +136k income but the whole-book DD does NOT fall in the exact run, worst week -31%); in the London R21 joint it is **1 lot**.
**BAR SESSION (EX-LON, 4 Dec): for these epoch bars the session of a bar = session of its bucket END time; London = bars ending 02:00:00 .. 08:29:00 ET (the bar ending 08:30:00 ET is pre-market, code 2).**
**Row type:** `tm10` = EPOCH-aligned 10-SECOND bars (bucket = floor(ts / 10 s), close on the first print of the next bucket) built on the EX-RM first-record merged-print stream (tmRa); a London session has about 2,340 bars. Trigger `xmarket_rates` / `with_ZN` (w 1, thr 1.0) = the rates market (ZN) move agrees; side WITH. NO L2 input.

## Definitions
Cell: row `tm10`, base `LAD_xmarket_rates_with_ZN_30847_both_WITH`, filter set `vr100_1.5` (volatility-ratio filter), bracket `e_t120_s120_T60_cd5` = target 120 pt, stop 120 pt (rr 1.0), time exit 60 minutes (T60), market entry at t_close + 1 s, cooldown 5 bars of the row, one position per book. Session: London (02:00-08:30 ET), flat at 08:30 ET, 1 lot in this page, fee $4.84 per lot per round trip. With a 60-minute time exit on 10-second bars most trades end on the time exit (see the trade list).

**CORRECTION (EX-LON, 2352Z): the 'zone MF2 dist 50 Half' layer named below is INERT in the London set (zone is keyed by tag and MF2 is not a London tag): do not code it for London books.**

## BUILD KEYS (joint London set TL3_EXF_R21_LO_joint_SN, EX-FIT; exact engine, size-neutral, v84 base; MORNING.md 'BUILD KEYS of the joint London set')
Stream MF21 LND07 x1 lots, rr 1.0 (= target / stop of the bracket), session LO (London), manager ls_mgr, **NO profit-side key on this stream: no 'G keep=..% arm=..%' give-back, no lock, no take** (the exit is the bracket itself: target 120 pt / stop 120 pt, time exit 60 min; for comparison the G keys in the same set are LNC08 'G keep=67% arm=60%' and LNB09 'G keep=85% arm=90%'; this stream carries none). Range forecast: uw_range_forecast (as for all ten London tags).
Layers applied on the ten-tag London stack (MF5 LNC08 x2, MF7 LNB09 x2, MF9 LNB07 x3, MF11 LNA03 x4, MF13 LNB04 x2, MF14 LNH07 x1, MF6 LNC10 x1, MF15 LNG01 x2, MF20 LNF09 x3, MF21 LND07 x1): stack cap loss 14,400 over all ten tags (6R median rule), sizer thr 0.4 lo 0.5 on all, DLC consec N=3 on all ten tags, zone MF2 dist 50 Half, size-neutral fills on. (R22 joint, same layers: LNH02 x3 + LNF10 x1 + LND07 x1 + LNE09 x4; LND07 x1 is in both.)


## BAR COUNTS PER LONDON SESSION DAY (rows on the EX-RM session-first-record bars, _london/bars_tm; London = sess_id % 10 == 1; in brackets part 0 = signal bars)
| row | 2026-10-30 | 11-02..11-05 | 11-06 | 11-09 | 11-10 |
|---|---|---|---|---|---|
| tm10 London bars (10 s) | 2,339 (2,339) | 0 (store hole) | 2,339 (2,339) | 2,340 (2,340) | 2,314 (2,314) |

## TRADE LIST for the three windows (30 Oct-4 Nov, 5-6 Nov, 9-10 Nov 2026; tape chain, 1 lot, same code path as the exact-table tape numbers)
HOLE: our tick store has NO London bars on 2026-11-02, 11-03, 11-04 and 11-05 (0 London bars in every row; the 11-04 day file is absent and the 11-05 file starts at 11:00 ET): trades on those dates cannot be listed from our data; the relay's own ticks decide those four days, and the check on this data is 30 Oct, 6 Nov, 9 Nov and 10 Nov. Prices are the first print at / after the stamped time from the tick store; the fill adds the measured adverse slip (BAR_SLIPPAGE_TABLE, London x row family), which is inside 'gross pts'.

### TRADE LIST LND07 (cell tm10 xmarket_rates_with_ZN_30847_both_WITH vr100_1.5 e_t120_s120_T60_cd5; bars /mnt/l2/l2vast/_london/bars_tm/tm10; tape chain 1 lot; London entries only; 6218 trades in the whole history, 20 in these dates)
| trading date | signal bar close ET | side | entry fill print ET | entry px | exit print ET | exit px | gross pts (after slip) | net $ (1 lot, fee 4.84) |
|---|---|---|---|---|---|---|---|---|
| 20261030 | 2026-10-30 02:00:00 | -1 | 2026-10-30 02:00:01 | 28981.00 | 2026-10-30 03:00:01 | 28994.75 | -14.06 | -286 |
| 20261030 | 2026-10-30 03:01:00 | -1 | 2026-10-30 03:01:01 | 28992.75 | 2026-10-30 04:01:01 | 28927.25 | +65.19 | +1299 |
| 20261030 | 2026-10-30 04:02:00 | -1 | 2026-10-30 04:02:02 | 28926.00 | 2026-10-30 05:02:02 | 28984.75 | -59.06 | -1186 |
| 20261030 | 2026-10-30 05:05:00 | -1 | 2026-10-30 05:05:01 | 28976.50 | 2026-10-30 06:01:09 | 28856.00 | +120.00 | +2395 |
| 20261030 | 2026-10-30 06:09:00 | -1 | 2026-10-30 06:09:01 | 28878.50 | 2026-10-30 07:09:02 | 28836.25 | +41.94 | +834 |
| 20261030 | 2026-10-30 07:11:01 | +1 | 2026-10-30 07:11:03 | 28840.00 | 2026-10-30 08:11:05 | 28817.50 | -22.81 | -461 |
| 20261030 | 2026-10-30 08:12:00 | +1 | 2026-10-30 08:12:01 | 28815.25 | 2026-10-30 08:29:58 | 28793.75 | -21.81 | -441 |
| 20261106 | 2026-11-06 02:07:00 | +1 | 2026-11-06 02:07:02 | 26923.75 | 2026-11-06 03:07:02 | 27006.00 | +81.94 | +1634 |
| 20261106 | 2026-11-06 03:11:00 | -1 | 2026-11-06 03:11:02 | 26974.00 | 2026-11-06 04:03:10 | 27094.00 | -120.31 | -2411 |
| 20261106 | 2026-11-06 04:31:00 | -1 | 2026-11-06 04:31:01 | 27216.25 | 2026-11-06 05:07:24 | 27096.00 | +120.00 | +2395 |
| 20261106 | 2026-11-06 05:12:00 | +1 | 2026-11-06 05:12:01 | 27095.25 | 2026-11-06 06:12:02 | 27102.75 | +7.19 | +139 |
| 20261106 | 2026-11-06 06:41:01 | -1 | 2026-11-06 06:41:03 | 27169.25 | 2026-11-06 07:41:04 | 27167.25 | +1.69 | +29 |
| 20261106 | 2026-11-06 07:43:00 | -1 | 2026-11-06 07:43:01 | 27140.25 | 2026-11-06 08:29:59 | 27161.25 | -21.06 | -426 |
| 20261109 | 2026-11-09 02:01:00 | +1 | 2026-11-09 02:01:02 | 27054.25 | 2026-11-09 02:35:57 | 26934.25 | -120.31 | -2411 |
| 20261109 | 2026-11-09 03:13:00 | +1 | 2026-11-09 03:13:01 | 26951.25 | 2026-11-09 03:43:12 | 27071.75 | +120.00 | +2395 |
| 20261109 | 2026-11-09 05:19:00 | -1 | 2026-11-09 05:19:01 | 27152.75 | 2026-11-09 06:19:01 | 27237.25 | -84.81 | -1701 |
| 20261109 | 2026-11-09 06:23:00 | -1 | 2026-11-09 06:23:02 | 27200.75 | 2026-11-09 07:23:06 | 27224.25 | -23.81 | -481 |
| 20261109 | 2026-11-09 07:33:00 | -1 | 2026-11-09 07:33:01 | 27247.25 | 2026-11-09 07:50:15 | 27365.00 | -120.31 | -2411 |
| 20261109 | 2026-11-09 07:54:00 | -1 | 2026-11-09 07:54:01 | 27328.00 | 2026-11-09 08:29:59 | 27283.25 | +44.44 | +884 |
| 20261110 | 2026-11-10 02:00:00 | -1 | 2026-11-10 02:00:01 | 27982.25 | 2026-11-10 03:00:01 | 27960.50 | +21.44 | +424 |

No trade on a date = no eligible signal taken (or no London bars: 2026-11-02..11-05 are a hole in the tick store, 0 London bars in every row).


NOTE: the generator text in the signal tables says "Asia book" / "Asia bars" in places; the tables ARE London (session code 1, sess_id % 10 == 1); only the wording is stale.

## SIGNALS (every eligible base signal with PASS/BLOCK per filter; TAKEN = traded; ALL PASS with - = skipped because a position was open or the cooldown had not passed)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261102, 20261103, 20261104] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `tm10`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s120_T60_cd5`: target 120 pt, stop 120 pt FIXED points from the entry fill, time exit 60; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 157 eligible London signals listed (the date has 446 base signals in all sessions; the other 289 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr100<=1.5 (value) | ALL | TAKEN
2026-10-30 02:00:00 | 7268934 | E | -1 | -1 | PASS vr1.091 | PASS | TAKEN
2026-10-30 02:01:00 | 7268940 | E | +1 | +1 | PASS vr1.197 | PASS | -
2026-10-30 02:04:00 | 7268958 | E | +1 | +1 | PASS vr1.150 | PASS | -
2026-10-30 02:07:00 | 7268976 | E | +1 | +1 | PASS vr1.112 | PASS | -
2026-10-30 02:08:00 | 7268982 | E | -1 | -1 | PASS vr1.079 | PASS | -
2026-10-30 02:10:00 | 7268994 | E | +1 | +1 | PASS vr1.032 | PASS | -
2026-10-30 02:12:00 | 7269006 | E | -1 | -1 | PASS vr1.006 | PASS | -
2026-10-30 02:14:01 | 7269018 | E | -1 | -1 | PASS vr0.901 | PASS | -
2026-10-30 02:15:00 | 7269024 | E | +1 | +1 | PASS vr1.114 | PASS | -
2026-10-30 02:29:00 | 7269108 | E | +1 | +1 | BLOCK vr1.661 | BLOCK | -
2026-10-30 02:30:00 | 7269114 | E | -1 | -1 | BLOCK vr1.871 | BLOCK | -
2026-10-30 02:32:00 | 7269126 | E | +1 | +1 | BLOCK vr1.715 | BLOCK | -
2026-10-30 02:35:01 | 7269144 | E | -1 | -1 | PASS vr1.173 | PASS | -
2026-10-30 02:36:00 | 7269150 | E | +1 | +1 | PASS vr1.088 | PASS | -
2026-10-30 02:38:00 | 7269162 | E | -1 | -1 | PASS vr1.049 | PASS | -
2026-10-30 02:46:02 | 7269210 | E | -1 | -1 | PASS vr0.821 | PASS | -
2026-10-30 02:51:00 | 7269240 | E | +1 | +1 | PASS vr0.732 | PASS | -
2026-10-30 02:53:00 | 7269252 | E | -1 | -1 | PASS vr0.702 | PASS | -
2026-10-30 02:55:00 | 7269264 | E | -1 | -1 | PASS vr0.600 | PASS | -
2026-10-30 02:56:01 | 7269270 | E | +1 | +1 | PASS vr0.730 | PASS | -
2026-10-30 02:57:03 | 7269276 | E | -1 | -1 | PASS vr0.787 | PASS | -
2026-10-30 02:59:01 | 7269288 | E | +1 | +1 | PASS vr0.790 | PASS | -
2026-10-30 03:01:00 | 7269300 | E | -1 | -1 | PASS vr0.962 | PASS | TAKEN
2026-10-30 03:03:00 | 7269312 | E | +1 | +1 | PASS vr0.954 | PASS | -
2026-10-30 03:04:00 | 7269318 | E | -1 | -1 | PASS vr0.961 | PASS | -
2026-10-30 03:05:00 | 7269324 | E | +1 | +1 | PASS vr0.981 | PASS | -
2026-10-30 03:07:00 | 7269336 | E | -1 | -1 | PASS vr0.928 | PASS | -
2026-10-30 03:09:01 | 7269348 | E | -1 | -1 | PASS vr0.988 | PASS | -
2026-10-30 03:10:00 | 7269354 | E | +1 | +1 | PASS vr0.948 | PASS | -
2026-10-30 03:11:02 | 7269360 | E | -1 | -1 | PASS vr0.954 | PASS | -
2026-10-30 03:15:00 | 7269383 | E | +1 | +1 | PASS vr0.838 | PASS | -
2026-10-30 03:16:00 | 7269389 | E | -1 | -1 | PASS vr0.867 | PASS | -
2026-10-30 03:19:00 | 7269407 | E | -1 | -1 | PASS vr1.075 | PASS | -
2026-10-30 03:21:00 | 7269419 | E | -1 | -1 | PASS vr1.100 | PASS | -
2026-10-30 03:25:00 | 7269443 | E | +1 | +1 | PASS vr0.916 | PASS | -
2026-10-30 03:33:00 | 7269491 | E | -1 | -1 | PASS vr1.043 | PASS | -
2026-10-30 03:34:00 | 7269497 | E | +1 | +1 | PASS vr0.939 | PASS | -
2026-10-30 03:35:02 | 7269503 | E | -1 | -1 | PASS vr0.942 | PASS | -
2026-10-30 03:39:01 | 7269527 | E | +1 | +1 | PASS vr1.168 | PASS | -
2026-10-30 03:42:00 | 7269545 | E | -1 | -1 | PASS vr0.965 | PASS | -
2026-10-30 03:43:03 | 7269551 | E | +1 | +1 | PASS vr0.894 | PASS | -
2026-10-30 03:44:00 | 7269557 | E | -1 | -1 | PASS vr0.856 | PASS | -
2026-10-30 03:48:00 | 7269581 | E | -1 | -1 | PASS vr0.911 | PASS | -
2026-10-30 03:56:01 | 7269629 | E | -1 | -1 | PASS vr1.057 | PASS | -
2026-10-30 03:57:00 | 7269635 | E | +1 | +1 | PASS vr1.142 | PASS | -
2026-10-30 03:58:00 | 7269641 | E | -1 | -1 | PASS vr0.987 | PASS | -
2026-10-30 04:00:00 | 7269653 | E | +1 | +1 | PASS vr0.819 | PASS | -
2026-10-30 04:02:00 | 7269665 | E | -1 | -1 | PASS vr1.439 | PASS | TAKEN
2026-10-30 04:03:00 | 7269671 | E | +1 | +1 | BLOCK vr1.527 | BLOCK | -
2026-10-30 04:04:00 | 7269677 | E | -1 | -1 | PASS vr1.402 | PASS | -
2026-10-30 04:08:00 | 7269701 | E | +1 | +1 | PASS vr1.316 | PASS | -
2026-10-30 04:10:00 | 7269713 | E | +1 | +1 | PASS vr1.253 | PASS | -
2026-10-30 04:16:00 | 7269749 | E | +1 | +1 | PASS vr0.876 | PASS | -
2026-10-30 04:19:00 | 7269767 | E | +1 | +1 | PASS vr0.943 | PASS | -
2026-10-30 04:21:01 | 7269779 | E | -1 | -1 | PASS vr1.006 | PASS | -
2026-10-30 04:23:00 | 7269791 | E | +1 | +1 | PASS vr1.019 | PASS | -
2026-10-30 04:25:00 | 7269803 | E | -1 | -1 | PASS vr0.983 | PASS | -
2026-10-30 04:31:01 | 7269839 | E | +1 | +1 | PASS vr0.850 | PASS | -
2026-10-30 04:32:00 | 7269845 | E | -1 | -1 | PASS vr0.856 | PASS | -
2026-10-30 04:33:00 | 7269851 | E | +1 | +1 | PASS vr0.954 | PASS | -
2026-10-30 04:38:00 | 7269881 | E | +1 | +1 | PASS vr0.967 | PASS | -
2026-10-30 04:39:00 | 7269887 | E | -1 | -1 | PASS vr0.911 | PASS | -
2026-10-30 04:41:01 | 7269899 | E | +1 | +1 | PASS vr0.780 | PASS | -
2026-10-30 04:43:00 | 7269911 | E | -1 | -1 | PASS vr0.914 | PASS | -
2026-10-30 04:45:02 | 7269923 | E | +1 | +1 | PASS vr0.950 | PASS | -
2026-10-30 04:48:00 | 7269941 | E | +1 | +1 | PASS vr0.906 | PASS | -
2026-10-30 04:49:00 | 7269947 | E | -1 | -1 | PASS vr0.909 | PASS | -
2026-10-30 04:50:00 | 7269953 | E | +1 | +1 | PASS vr0.928 | PASS | -
2026-10-30 04:51:01 | 7269959 | E | -1 | -1 | PASS vr0.893 | PASS | -
2026-10-30 04:54:00 | 7269977 | E | +1 | +1 | PASS vr0.951 | PASS | -
2026-10-30 04:55:00 | 7269983 | E | -1 | -1 | PASS vr1.031 | PASS | -
2026-10-30 04:57:00 | 7269995 | E | -1 | -1 | PASS vr0.949 | PASS | -
2026-10-30 04:59:00 | 7270007 | E | +1 | +1 | PASS vr0.875 | PASS | -
2026-10-30 05:00:00 | 7270013 | E | -1 | -1 | PASS vr0.841 | PASS | -
2026-10-30 05:02:02 | 7270025 | E | +1 | +1 | PASS vr1.110 | PASS | -
2026-10-30 05:05:00 | 7270043 | E | -1 | -1 | PASS vr1.141 | PASS | TAKEN
2026-10-30 05:07:00 | 7270055 | E | -1 | -1 | PASS vr1.022 | PASS | -
2026-10-30 05:09:00 | 7270067 | E | +1 | +1 | PASS vr0.811 | PASS | -
2026-10-30 05:13:00 | 7270091 | E | -1 | -1 | PASS vr0.741 | PASS | -
2026-10-30 05:15:00 | 7270103 | E | +1 | +1 | PASS vr0.809 | PASS | -
2026-10-30 05:16:00 | 7270109 | E | -1 | -1 | PASS vr0.882 | PASS | -
2026-10-30 05:18:00 | 7270121 | E | -1 | -1 | PASS vr1.002 | PASS | -
2026-10-30 05:19:00 | 7270127 | E | +1 | +1 | PASS vr0.952 | PASS | -
2026-10-30 05:20:00 | 7270133 | E | -1 | -1 | PASS vr1.005 | PASS | -
2026-10-30 05:22:00 | 7270145 | E | -1 | -1 | PASS vr1.112 | PASS | -
2026-10-30 05:26:00 | 7270169 | E | +1 | +1 | PASS vr1.046 | PASS | -
2026-10-30 05:28:00 | 7270181 | E | +1 | +1 | PASS vr0.987 | PASS | -
2026-10-30 05:33:00 | 7270211 | E | -1 | -1 | PASS vr1.163 | PASS | -
2026-10-30 05:35:00 | 7270223 | E | -1 | -1 | PASS vr1.106 | PASS | -
2026-10-30 05:36:00 | 7270229 | E | +1 | +1 | PASS vr1.201 | PASS | -
2026-10-30 05:42:00 | 7270265 | E | -1 | -1 | PASS vr0.894 | PASS | -
2026-10-30 05:49:02 | 7270307 | E | -1 | -1 | PASS vr1.092 | PASS | -
2026-10-30 05:53:00 | 7270331 | E | +1 | +1 | PASS vr0.962 | PASS | -
2026-10-30 05:56:00 | 7270349 | E | -1 | -1 | PASS vr0.911 | PASS | -
2026-10-30 05:58:00 | 7270361 | E | +1 | +1 | PASS vr0.873 | PASS | -
2026-10-30 06:01:00 | 7270379 | E | -1 | -1 | PASS vr1.066 | PASS | -
2026-10-30 06:09:00 | 7270427 | E | -1 | -1 | PASS vr1.087 | PASS | TAKEN
2026-10-30 06:10:00 | 7270433 | E | +1 | +1 | PASS vr1.029 | PASS | -
2026-10-30 06:16:00 | 7270469 | E | +1 | +1 | PASS vr0.822 | PASS | -
2026-10-30 06:18:00 | 7270481 | E | -1 | -1 | PASS vr0.951 | PASS | -
2026-10-30 06:20:00 | 7270493 | E | +1 | +1 | PASS vr0.954 | PASS | -
2026-10-30 06:21:03 | 7270499 | E | -1 | -1 | PASS vr0.990 | PASS | -
2026-10-30 06:23:00 | 7270511 | E | -1 | -1 | PASS vr0.922 | PASS | -
2026-10-30 06:24:00 | 7270517 | E | +1 | +1 | PASS vr0.825 | PASS | -
2026-10-30 06:29:00 | 7270547 | E | -1 | -1 | PASS vr0.838 | PASS | -
2026-10-30 06:31:00 | 7270559 | E | +1 | +1 | PASS vr0.879 | PASS | -
2026-10-30 06:33:02 | 7270571 | E | -1 | -1 | PASS vr0.923 | PASS | -
2026-10-30 06:35:00 | 7270583 | E | +1 | +1 | PASS vr0.815 | PASS | -
2026-10-30 06:36:00 | 7270589 | E | -1 | -1 | PASS vr0.865 | PASS | -
2026-10-30 06:37:02 | 7270595 | E | +1 | +1 | PASS vr0.808 | PASS | -
2026-10-30 06:38:00 | 7270601 | E | -1 | -1 | PASS vr0.814 | PASS | -
2026-10-30 06:39:00 | 7270607 | E | +1 | +1 | PASS vr0.810 | PASS | -
2026-10-30 06:44:00 | 7270637 | E | +1 | +1 | PASS vr0.983 | PASS | -
2026-10-30 06:53:00 | 7270691 | E | +1 | +1 | PASS vr0.845 | PASS | -
2026-10-30 06:55:00 | 7270703 | E | +1 | +1 | PASS vr0.997 | PASS | -
2026-10-30 06:57:00 | 7270715 | E | +1 | +1 | PASS vr1.013 | PASS | -
2026-10-30 06:58:00 | 7270721 | E | -1 | -1 | PASS vr1.062 | PASS | -
2026-10-30 06:59:00 | 7270727 | E | +1 | +1 | PASS vr1.047 | PASS | -
2026-10-30 07:04:00 | 7270757 | E | -1 | -1 | PASS vr1.434 | PASS | -
2026-10-30 07:06:00 | 7270769 | E | +1 | +1 | PASS vr1.339 | PASS | -
2026-10-30 07:08:00 | 7270781 | E | +1 | +1 | PASS vr1.304 | PASS | -
2026-10-30 07:09:02 | 7270787 | E | -1 | -1 | PASS vr1.238 | PASS | -
2026-10-30 07:11:01 | 7270799 | E | +1 | +1 | PASS vr1.055 | PASS | TAKEN
2026-10-30 07:12:00 | 7270805 | E | -1 | -1 | PASS vr1.001 | PASS | -
2026-10-30 07:14:00 | 7270817 | E | +1 | +1 | PASS vr0.903 | PASS | -
2026-10-30 07:17:00 | 7270835 | E | +1 | +1 | PASS vr0.866 | PASS | -
2026-10-30 07:19:02 | 7270847 | E | -1 | -1 | PASS vr0.878 | PASS | -
2026-10-30 07:20:00 | 7270853 | E | +1 | +1 | PASS vr0.828 | PASS | -
2026-10-30 07:21:02 | 7270859 | E | -1 | -1 | PASS vr0.815 | PASS | -
2026-10-30 07:23:00 | 7270871 | E | +1 | +1 | PASS vr0.858 | PASS | -
2026-10-30 07:29:00 | 7270907 | E | +1 | +1 | PASS vr1.057 | PASS | -
2026-10-30 07:31:00 | 7270919 | E | -1 | -1 | PASS vr1.038 | PASS | -
2026-10-30 07:33:00 | 7270931 | E | +1 | +1 | PASS vr1.229 | PASS | -
2026-10-30 07:36:01 | 7270949 | E | -1 | -1 | PASS vr0.968 | PASS | -
2026-10-30 07:38:00 | 7270961 | E | +1 | +1 | PASS vr0.774 | PASS | -
2026-10-30 07:41:00 | 7270979 | E | -1 | -1 | PASS vr0.899 | PASS | -
2026-10-30 07:45:02 | 7271003 | E | +1 | +1 | PASS vr1.037 | PASS | -
2026-10-30 07:48:00 | 7271021 | E | +1 | +1 | PASS vr1.050 | PASS | -
2026-10-30 07:49:01 | 7271027 | E | -1 | -1 | PASS vr0.966 | PASS | -
2026-10-30 07:52:01 | 7271045 | E | +1 | +1 | PASS vr0.990 | PASS | -
2026-10-30 07:53:00 | 7271051 | E | -1 | -1 | PASS vr1.041 | PASS | -
2026-10-30 07:56:00 | 7271069 | E | +1 | +1 | PASS vr0.922 | PASS | -
2026-10-30 07:59:00 | 7271087 | E | +1 | +1 | PASS vr0.892 | PASS | -
2026-10-30 08:00:00 | 7271093 | E | -1 | -1 | PASS vr0.914 | PASS | -
2026-10-30 08:04:00 | 7271117 | E | -1 | -1 | BLOCK vr1.573 | BLOCK | -
2026-10-30 08:05:00 | 7271123 | E | +1 | +1 | BLOCK vr1.525 | BLOCK | -
2026-10-30 08:07:03 | 7271135 | E | -1 | -1 | PASS vr1.121 | PASS | -
2026-10-30 08:12:00 | 7271165 | E | +1 | +1 | PASS vr0.951 | PASS | TAKEN
2026-10-30 08:14:00 | 7271177 | E | -1 | -1 | PASS vr0.860 | PASS | -
2026-10-30 08:15:00 | 7271183 | E | +1 | +1 | PASS vr0.964 | PASS | -
2026-10-30 08:16:00 | 7271189 | E | -1 | -1 | PASS vr0.983 | PASS | -
2026-10-30 08:19:00 | 7271207 | E | +1 | +1 | PASS vr0.906 | PASS | -
2026-10-30 08:20:00 | 7271213 | E | -1 | -1 | PASS vr0.875 | PASS | -
2026-10-30 08:21:00 | 7271219 | E | +1 | +1 | PASS vr0.886 | PASS | -
2026-10-30 08:22:00 | 7271225 | E | -1 | -1 | PASS vr0.884 | PASS | -
2026-10-30 08:25:00 | 7271243 | E | -1 | -1 | PASS vr0.905 | PASS | -
2026-10-30 08:28:00 | 7271261 | E | +1 | +1 | PASS vr0.959 | PASS | -
```
##### trading date 20261102: 0 eligible London signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr100<=1.5 (value) | ALL | TAKEN
```
##### trading date 20261103: 0 eligible London signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr100<=1.5 (value) | ALL | TAKEN
```
##### trading date 20261104: 0 eligible London signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr100<=1.5 (value) | ALL | TAKEN
```
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261105, 20261106] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `tm10`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s120_T60_cd5`: target 120 pt, stop 120 pt FIXED points from the entry fill, time exit 60; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261105: 0 eligible London signals listed (the date has 179 base signals in all sessions; the other 179 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr100<=1.5 (value) | ALL | TAKEN
```
##### trading date 20261106: 25 eligible London signals listed (the date has 162 base signals in all sessions; the other 137 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr100<=1.5 (value) | ALL | TAKEN
2026-11-06 02:07:00 | 7279413 | E | +1 | +1 | PASS vr1.148 | PASS | TAKEN
2026-11-06 02:41:00 | 7279616 | E | -1 | -1 | PASS vr1.474 | PASS | -
2026-11-06 02:46:00 | 7279646 | E | -1 | -1 | PASS vr1.154 | PASS | -
2026-11-06 02:54:00 | 7279694 | E | -1 | -1 | PASS vr0.948 | PASS | -
2026-11-06 02:56:00 | 7279706 | E | +1 | +1 | PASS vr0.850 | PASS | -
2026-11-06 03:11:00 | 7279796 | E | -1 | -1 | PASS vr1.023 | PASS | TAKEN
2026-11-06 03:12:02 | 7279802 | E | +1 | +1 | PASS vr1.009 | PASS | -
2026-11-06 03:42:00 | 7279982 | E | -1 | -1 | PASS vr0.994 | PASS | -
2026-11-06 04:31:00 | 7280276 | E | -1 | -1 | PASS vr1.275 | PASS | TAKEN
2026-11-06 04:54:00 | 7280414 | E | +1 | +1 | PASS vr0.905 | PASS | -
2026-11-06 05:00:00 | 7280450 | E | +1 | +1 | PASS vr0.841 | PASS | -
2026-11-06 05:12:00 | 7280522 | E | +1 | +1 | PASS vr0.878 | PASS | TAKEN
2026-11-06 05:13:00 | 7280528 | E | -1 | -1 | PASS vr0.958 | PASS | -
2026-11-06 06:41:01 | 7281056 | E | -1 | -1 | PASS vr1.375 | PASS | TAKEN
2026-11-06 07:21:00 | 7281296 | E | +1 | +1 | PASS vr0.783 | PASS | -
2026-11-06 07:22:00 | 7281302 | E | -1 | -1 | PASS vr1.047 | PASS | -
2026-11-06 07:23:00 | 7281308 | E | +1 | +1 | PASS vr1.046 | PASS | -
2026-11-06 07:24:00 | 7281314 | E | -1 | -1 | PASS vr1.133 | PASS | -
2026-11-06 07:43:00 | 7281428 | E | -1 | -1 | PASS vr0.933 | PASS | TAKEN
2026-11-06 07:52:00 | 7281482 | E | +1 | +1 | PASS vr0.795 | PASS | -
2026-11-06 08:05:00 | 7281560 | E | -1 | -1 | PASS vr1.118 | PASS | -
2026-11-06 08:13:00 | 7281608 | E | +1 | +1 | BLOCK vr1.562 | BLOCK | -
2026-11-06 08:17:00 | 7281632 | E | -1 | -1 | PASS vr1.109 | PASS | -
2026-11-06 08:18:00 | 7281638 | E | +1 | +1 | PASS vr1.116 | PASS | -
2026-11-06 08:19:00 | 7281644 | E | -1 | -1 | PASS vr1.093 | PASS | -
```
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `tm10`, known at its `t_close` (known_ts). Eligible = London (sess_id % 10 == 1) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is traded as emitted (WITH): +1 buy, -1 sell.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, London x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s120_T60_cd5`: target 120 pt, stop 120 pt FIXED points from the entry fill, time exit 60; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (08:30 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261109: 21 eligible London signals listed (the date has 246 base signals in all sessions; the other 225 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr100<=1.5 (value) | ALL | TAKEN
2026-11-09 02:01:00 | 7287653 | E | +1 | +1 | PASS vr0.941 | PASS | TAKEN
2026-11-09 02:34:00 | 7287851 | E | -1 | -1 | PASS vr1.396 | PASS | -
2026-11-09 03:13:00 | 7288085 | E | +1 | +1 | PASS vr0.915 | PASS | TAKEN
2026-11-09 05:19:00 | 7288841 | E | -1 | -1 | PASS vr0.975 | PASS | TAKEN
2026-11-09 05:29:00 | 7288901 | E | -1 | -1 | PASS vr0.859 | PASS | -
2026-11-09 06:12:00 | 7289159 | E | +1 | +1 | BLOCK vr1.592 | BLOCK | -
2026-11-09 06:17:00 | 7289189 | E | +1 | +1 | BLOCK vr1.589 | BLOCK | -
2026-11-09 06:23:00 | 7289225 | E | -1 | -1 | PASS vr1.398 | PASS | TAKEN
2026-11-09 07:00:00 | 7289447 | E | -1 | -1 | PASS vr0.823 | PASS | -
2026-11-09 07:33:00 | 7289645 | E | -1 | -1 | PASS vr1.112 | PASS | TAKEN
2026-11-09 07:41:00 | 7289693 | E | -1 | -1 | PASS vr1.013 | PASS | -
2026-11-09 07:50:00 | 7289747 | E | +1 | +1 | BLOCK vr1.666 | BLOCK | -
2026-11-09 07:52:00 | 7289759 | E | -1 | -1 | BLOCK vr1.927 | BLOCK | -
2026-11-09 07:53:00 | 7289765 | E | +1 | +1 | BLOCK vr1.683 | BLOCK | -
2026-11-09 07:54:00 | 7289771 | E | -1 | -1 | PASS vr1.375 | PASS | TAKEN
2026-11-09 07:59:01 | 7289801 | E | +1 | +1 | PASS vr1.124 | PASS | -
2026-11-09 08:01:00 | 7289813 | E | +1 | +1 | PASS vr1.030 | PASS | -
2026-11-09 08:05:00 | 7289837 | E | +1 | +1 | PASS vr1.016 | PASS | -
2026-11-09 08:13:00 | 7289885 | E | +1 | +1 | PASS vr0.823 | PASS | -
2026-11-09 08:22:00 | 7289939 | E | -1 | -1 | PASS vr1.069 | PASS | -
2026-11-09 08:23:00 | 7289945 | E | +1 | +1 | PASS vr1.016 | PASS | -
```
##### trading date 20261110: 21 eligible London signals listed (the date has 155 base signals in all sessions; the other 134 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | vr100<=1.5 (value) | ALL | TAKEN
2026-11-10 02:00:00 | 7295899 | E | -1 | -1 | PASS vr0.754 | PASS | TAKEN
2026-11-10 02:01:00 | 7295905 | E | +1 | +1 | PASS vr1.009 | PASS | -
2026-11-10 02:03:01 | 7295917 | E | -1 | -1 | PASS vr1.207 | PASS | -
2026-11-10 02:09:00 | 7295953 | E | -1 | -1 | PASS vr0.991 | PASS | -
2026-11-10 02:11:02 | 7295965 | E | +1 | +1 | PASS vr1.159 | PASS | -
2026-11-10 02:14:00 | 7295983 | E | -1 | -1 | PASS vr0.988 | PASS | -
2026-11-10 02:20:02 | 7296019 | E | +1 | +1 | PASS vr1.099 | PASS | -
2026-11-10 02:23:00 | 7296037 | E | -1 | -1 | PASS vr1.153 | PASS | -
2026-11-10 02:28:00 | 7296066 | E | -1 | -1 | PASS vr0.789 | PASS | -
2026-11-10 02:29:01 | 7296072 | E | +1 | +1 | PASS vr0.803 | PASS | -
2026-11-10 02:31:02 | 7296084 | E | +1 | +1 | PASS vr0.889 | PASS | -
2026-11-10 02:32:00 | 7296090 | E | -1 | -1 | PASS vr0.938 | PASS | -
2026-11-10 02:34:02 | 7296102 | E | +1 | +1 | PASS vr1.001 | PASS | -
2026-11-10 02:40:01 | 7296138 | E | +1 | +1 | PASS vr1.126 | PASS | -
2026-11-10 02:42:00 | 7296150 | E | +1 | +1 | PASS vr1.233 | PASS | -
2026-11-10 02:43:01 | 7296156 | E | -1 | -1 | PASS vr1.094 | PASS | -
2026-11-10 02:47:01 | 7296180 | E | +1 | +1 | PASS vr1.091 | PASS | -
2026-11-10 02:49:01 | 7296192 | E | -1 | -1 | PASS vr1.133 | PASS | -
2026-11-10 02:52:03 | 7296210 | E | +1 | +1 | PASS vr1.187 | PASS | -
2026-11-10 02:54:00 | 7296222 | E | -1 | -1 | PASS vr0.999 | PASS | -
2026-11-10 02:59:06 | 7296252 | E | -1 | -1 | PASS vr0.823 | PASS | -
```


## EX-PACKS CODE-LEVEL DEFINITIONS (code/hf/ko_pack2.py 300, SESS=1, BARS_DIR = the EX-RM first-record row; verbatim module sources, seeds, session behaviour, 60-bar vector)
### EX-PACKS appendix generated by code/hf/ko_pack2.py (pack 300, row tm10, 7326025 bars, row first bar 2023-04-02 18:00:10 ET, last bar 2026-11-13 17:00:00 ET; base LAD_xmarket_rates_with_ZN_30847_both_WITH; filter set vr100_1.5; mask 128)
- last PASS signal bar of this run = 7296252 (2026-11-10 02:59:06 ET); base signals in eligible Asia bars 121754, pass 119355 (same counts as the pack above if equal to the Counts line)
### GENERIC V3 PACK for cell LND07: row tm10, trigger trig_xmarket_rates / with_ZN / {"w": 1, "thr": 1.0}, filter set vr100_1.5
#### BAR ROW tm10 (EPOCH-aligned time bars; th_swap/tbars.py time_bars + sess_of, mk_tbars.build, copied verbatim)
```
# th_swap/tbars.py sess_of, time_bars; th_swap/mk_tbars.py build (verbatim)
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
```
- tm10 = 10-SECOND buckets on the UTC epoch grid (bucket = floor(ts_ns / 10e9)); a bar exists only if it has >= 1 print; o = first, c = last, h/l = extreme prints, v = summed size, dlt = sum(size x aggressor side) (EXCHANGE flag; NT8 bid/ask classification agrees in sign ~94% of bars); contract rolls ignored; t_close = nominal end (b+1) x period, but if the next bar's FIRST print comes later, t_close = that print's timestamp (the bar closes on the first print of the next bucket); sess_id = trading date (ET + 6 h) x 10 + the session code of the NOMINAL END instant (0 Asia 18-02, 1 London 02-08:30 ET ...); all bars part = 0; the series is continuous across sessions and days for every indicator (EMA, ATR, MACD seeds run from the first bar of the row). The relay's NT8 build buckets merged prints at the first record's time on the same epoch grid; times in this page are ET.
#### Trigger: trig_xmarket_rates variant with_ZN {"w": 1, "thr": 1.0} (WITH). Module source verbatim (internal series are not tabulated for this family; the signal flags below are the module output):
```
# trig_xmarket_rates.py and helpers (verbatim)
# shim (W-GRIDD): real module code/th_grid/triggers_d/xm_rates.py
import sys, os
_d=os.path.join(os.path.dirname(os.path.abspath(__file__)),'triggers_d'); sys.path.insert(0,_d)
from xm_rates import FAMILY, NAME, OWNER, DATA_NEED, DEFAULTS, GRID, GRID_AXES, signal_fn, state_fn

# real module triggers_d/xm_rates.py (verbatim)
"""W-GRIDD family E trigger: rates. Treasury futures (ZN, ZB) own-move z over w minutes as an NQ trigger, both signs."""
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import xm_base as XB
FAMILY='xmarket'; NAME='rates'; OWNER='W-GRIDD'; DATA_NEED='ZN / ZB 1-minute bars real time (CME feed); no L2'
SYMS=['ZN','ZB']; DEFAULTS=dict(variant='against_ZN',w=5,thr=1.5); GRID=XB.grid_own(SYMS); GRID_AXES=('w','thr')
signal_fn=XB.make_own()
state_fn=XB.state_from(signal_fn)

# xm_base.py (verbatim)
"""xm_base.py (W-GRIDD) - factories for OTHER-MARKET triggers (family E, FAMILY='xmarket'). Features come from the dense 1-minute store fd_xm.py (feat_d/xm/<X>.npz).
TIMESTAMP RULE: at bar j (closing at t_close[j]) every feature is the value of the LAST COMPLETED minute, i.e. minute start + 60 s (+ feed delay) <= t_close[j]; events are edges of the condition.
Windows are clock minutes (bar-agnostic by design: the other market's minute data cannot be re-cut per bar type); thresholds in z units of the trailing 3-trading-day std (computed causally in fd_xm.py)."""
import sys, os, numpy as np
HERE=os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0,HERE); sys.path.insert(0,os.path.dirname(os.path.dirname(HERE)))
import fd_common as FC
from th_swap import iface
FD=FC.FD
_X={}
class _Lazy(dict):
    """per-key lazy mmap of feat_d/xm/<sym>/<key>.npy (keeps resident memory small in long-lived harness workers)"""
    def __init__(s,sym): super().__init__(); s.sym=sym
    def __missing__(s,k):
        v=np.load(FD+'xm/%s/%s.npy'%(s.sym,k),mmap_mode='r') if k!='t0' else np.load(FD+'xm/%s/t0.npy'%s.sym); s[k]=v; return v
    def keys(s): return [f[:-4] for f in os.listdir(FD+'xm/%s/'%s.sym)]
    def items(s): return [(k,s[k]) for k in s.keys()]
def store(sym):
    if sym not in _X: _X[sym]=_Lazy(sym)
    return _X[sym]
def minute_idx(b,delay_s=0):
    """index of the last completed minute (start+60+delay <= t_close) on the dense grid; ok mask"""
    t0=int(store('NQ')['t0']); K=len(store('NQ')['c'])
    tc=np.asarray(b['t_close'],dtype=np.int64)//10**9
    k=(tc-delay_s-t0)//60-1; ok=(k>=0)&(k<K); return np.clip(k,0,K-1),ok
def at(b,sym,key,delay_s=0,fill=np.nan):
    k,ok=minute_idx(b,delay_s); a=store(sym)[key][k]
    if np.issubdtype(a.dtype,np.floating): return np.where(ok,a,np.nan)
    return np.where(ok,a,0)
def cross(m,prev=None):
    return FC.edge(m)
def frame(b,lg,sh): return FC.events_to_frame(b,lg,sh)
# ---- generic trigger logics on a (market) -------------------------------------------------------------------------------------------------------
W=(1,3,5,15)
def grid_rel():
    g={}
    g['follow']=[dict(w=w,thr=t) for w in W for t in (1.0,1.5,2.0)]
    g['revert']=[dict(w=w,thr=t) for w in W for t in (1.0,1.5,2.0)]
    g['diverge']=[dict(w=w) for w in (5,15,30,60)]
    g['confirm']=[dict(w=w) for w in (5,15,30,60)]
    return g
def make_rel(sym,delay_s=0):
    """index-type market (ES, YM, RTY, NKD): relative strength vs NQ and new-extreme divergence."""
    def sf(bars,p):
        b=iface.as_arrays(bars); n=len(b['c']); v=p['variant']; w=int(p['w']); lg=np.zeros(n,bool); sh=np.zeros(n,bool)
        if v in ('follow','revert'):
            z=at(b,sym,'zrel%d'%w,delay_s); thr=p['thr']
            up=np.nan_to_num(z,nan=0)>=thr; dn=np.nan_to_num(z,nan=0)<=-thr
            up=FC.edge(up); dn=FC.edge(dn)
            lg,sh=(up,dn) if v=='follow' else (dn,up)
        else:
            nq_h=at(b,'NQ','nh%d'%w)>0; nq_l=at(b,'NQ','nl%d'%w)>0; x_h=at(b,sym,'nh%d'%w,delay_s)>0; x_l=at(b,sym,'nl%d'%w,delay_s)>0
            if v=='diverge': sh=FC.edge(nq_h&~x_h); lg=FC.edge(nq_l&~x_l)       # NQ makes a new extreme alone -> fade it
            else: lg=FC.edge(nq_h&x_h); sh=FC.edge(nq_l&x_l)                      # both make it -> follow
        return frame(b,lg,sh)
    return sf
def grid_own(syms):
    g={}
    for s in syms:
        for v in ('with','against'): g['%s_%s'%(v,s)]=[dict(w=w,thr=t) for w in W for t in (1.0,1.5,2.0)]
    return g
def make_own(delay_s=0):
    """risk-gauge markets (rates, FX, metals, oil): the market's own move z over w minutes; 'with' = NQ follows the sign of the move, 'against' = opposite sign."""
    def sf(bars,p):
        b=iface.as_arrays(bars); n=len(b['c']); v,sym=p['variant'].split('_',1); w=int(p['w']); thr=p['thr']
        z=np.nan_to_num(at(b,sym,'zown%d'%w,delay_s),nan=0)
        up=FC.edge(z>=thr); dn=FC.edge(z<=-thr)
        lg,sh=(up,dn) if v=='with' else (dn,up)
        return frame(b,lg,sh)
    return sf
def state_from(sf):
    import pandas as pd
    def st(bars,p):
        s=sf(bars,p); x=np.full(len(bars) if hasattr(bars,'__len__') else 0,np.nan)
        if len(s): x[s.bar_idx.values]=s.side.values
        return pd.Series(x).ffill().fillna(0).values.astype(np.int8)
    return st

def grid_etf(syms):
    g={}
    for s in syms:
        for v in ('follow','revert'): g['%s_%s'%(v,s)]=[dict(w=w,thr=t) for w in W for t in (1.5,2.0)]
    return g
def make_etf(delay_s=5):
    def sf(bars,p):
        b=iface.as_arrays(bars); v,sym=p['variant'].split('_',1); w=int(p['w']); thr=p['thr']
        z=np.nan_to_num(at(b,'UWX','zrel%d_%s'%(w,sym),delay_s),nan=0); up=FC.edge(z>=thr); dn=FC.edge(z<=-thr)
        lg,sh=(up,dn) if v=='follow' else (dn,up); return frame(b,lg,sh)
    return sf
def make_breadth(delay_s=5):
    """share of the 7 megacaps with a positive w-minute return: follow = long when >= share, short when <= 1-share; fade = opposite"""
    def sf(bars,p):
        b=iface.as_arrays(bars); v=p['variant']; w=int(p['w']); sh_=p['share']
        a=at(b,'MEGA','brup%d'%w,delay_s); ok=np.isfinite(a); up=FC.edge(ok&(a>=sh_-1e-9)); dn=FC.edge(ok&(a<=1-sh_+1e-9))
        lg,sh=(up,dn) if v=='breadth_follow' else (dn,up); return frame(b,lg,sh)
    return sf
def make_tide(delay_s=5):
    def sf(bars,p):
        b=iface.as_arrays(bars); v=p['variant']; w=int(p['w']); thr=p['thr']
        z=np.nan_to_num(at(b,'TIDE','tz%d'%w,delay_s),nan=0); up=FC.edge(z>=thr); dn=FC.edge(z<=-thr)
        lg,sh=(up,dn) if v=='follow' else (dn,up); return frame(b,lg,sh)
    return sf

def make_optflow(delay_s=5):
    """options flow z (net delta of options ticks 'nd' or signed alert premium 'fa') of QQQ / SPY / IWM over w minutes; variant = <follow|revert>_<nd|fa>_<T>"""
    def sf(bars,p):
        b=iface.as_arrays(bars); v,kind,T=p['variant'].split('_'); w=int(p['w']); thr=p['thr']
        z=np.nan_to_num(at(b,'UWFLOW','%sz%d_%s'%(kind,w,T),delay_s),nan=0); up=FC.edge(z>=thr); dn=FC.edge(z<=-thr)
        lg,sh=(up,dn) if v=='follow' else (dn,up); return frame(b,lg,sh)
    return sf

def grid_leaders(syms):
    g={}
    for s in syms:
        for v in ('follow','revert'): g['%s_%s'%(v,s)]=[dict(w=w,thr=t) for w in (5,15) for t in (1.5,2.0)]
    return g

```
#### Filters of this cell (every B state module verbatim, with its defaults)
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
- Required bits of the mask (word & mask == mask; bit numbers as in hf_stack.build_words): 7. vwap (bit 0) = close vs the trading-day bar VWAP of hlc3 (F['vw']); emaN (bits 1,2,3 = 100,200,500) = close vs ewm(span N, adjust False) seeded with the first close; vrS_x (bits 6.. = (100,1.2),(100,1.5),(800,1.0),(800,1.3),(800,1.5),(1000,1.3)) = ATR14/ATR_S <= x (Wilder ewm, first-TR seed); dlt (bit 12) = bar delta sign (exchange aggressor flag; NT8 bid/ask classification agrees in sign on about 94% of bars, exact value rarely); B_* (bits 13..20) = state of the module above == +1 long / -1 short (trade side); lb20 (bit 4) = close > max high of the previous 20 bars / < min low.
#### Extended 60-bar vector (item 10): the 60 bars ending at the last PASS signal bar
```
bar | close ts ET | o | h | l | c | v | dlt | part | vw | atr14 | atr100 | atr800 | vr100 | vr800 | module side | trade side | bits (word & mask == mask) L,S
7296193 | 2026-11-10 02:49:10 | 27998.25 | 27998.25 | 27995.00 | 27995.00 | 22 | -12 | 0 | 27991.56 | 4.584 | 4.014 | 3.767 | 1.142 | 1.217 | 0 | 0 | L1S1
7296194 | 2026-11-10 02:49:20 | 27994.50 | 27996.75 | 27989.75 | 27991.50 | 45 | -17 | 0 | 27991.56 | 4.756 | 4.043 | 3.771 | 1.176 | 1.261 | 0 | 0 | L1S1
7296195 | 2026-11-10 02:49:30 | 27992.75 | 27992.75 | 27987.00 | 27987.75 | 21 | -5 | 0 | 27991.56 | 4.827 | 4.061 | 3.773 | 1.189 | 1.279 | 0 | 0 | L1S1
7296196 | 2026-11-10 02:49:42 | 27987.50 | 27987.75 | 27985.00 | 27987.25 | 20 | -4 | 0 | 27991.56 | 4.679 | 4.047 | 3.772 | 1.156 | 1.240 | 0 | 0 | L1S1
7296197 | 2026-11-10 02:49:50 | 27986.25 | 27987.25 | 27985.00 | 27985.00 | 10 | 0 | 0 | 27991.56 | 4.506 | 4.029 | 3.770 | 1.118 | 1.195 | 0 | 0 | L1S1
7296198 | 2026-11-10 02:50:00 | 27983.50 | 27985.50 | 27982.00 | 27982.00 | 17 | 3 | 0 | 27991.55 | 4.434 | 4.024 | 3.770 | 1.102 | 1.176 | 0 | 0 | L1S1
7296199 | 2026-11-10 02:50:10 | 27982.25 | 27992.25 | 27981.00 | 27989.00 | 48 | 4 | 0 | 27991.55 | 4.921 | 4.096 | 3.779 | 1.201 | 1.302 | 0 | 0 | L1S1
7296200 | 2026-11-10 02:50:20 | 27988.50 | 27990.25 | 27986.50 | 27988.75 | 17 | 5 | 0 | 27991.55 | 4.837 | 4.093 | 3.779 | 1.182 | 1.280 | 0 | 0 | L1S1
7296201 | 2026-11-10 02:50:39 | 27988.75 | 27990.25 | 27985.50 | 27985.50 | 10 | -4 | 0 | 27991.55 | 4.831 | 4.100 | 3.780 | 1.178 | 1.278 | 0 | 0 | L1S1
7296202 | 2026-11-10 02:50:40 | 27986.75 | 27987.00 | 27986.75 | 27987.00 | 2 | 2 | 0 | 27991.55 | 4.593 | 4.074 | 3.777 | 1.127 | 1.216 | 0 | 0 | L1S1
7296203 | 2026-11-10 02:50:51 | 27987.25 | 27987.25 | 27979.00 | 27984.00 | 37 | -9 | 0 | 27991.55 | 4.854 | 4.115 | 3.783 | 1.180 | 1.283 | 0 | 0 | L1S1
7296204 | 2026-11-10 02:51:00 | 27984.50 | 27984.50 | 27981.50 | 27982.25 | 20 | -4 | 0 | 27991.54 | 4.722 | 4.104 | 3.782 | 1.150 | 1.248 | 0 | 0 | L1S1
7296205 | 2026-11-10 02:51:11 | 27984.50 | 27985.75 | 27981.50 | 27984.00 | 18 | -2 | 0 | 27991.54 | 4.688 | 4.106 | 3.783 | 1.142 | 1.239 | 0 | 0 | L1S1
7296206 | 2026-11-10 02:51:20 | 27985.00 | 27985.00 | 27978.00 | 27978.50 | 27 | -15 | 0 | 27991.54 | 4.853 | 4.135 | 3.787 | 1.174 | 1.282 | 0 | 0 | L1S1
7296207 | 2026-11-10 02:51:30 | 27979.00 | 27982.25 | 27977.50 | 27978.25 | 23 | 9 | 0 | 27991.53 | 4.846 | 4.141 | 3.788 | 1.170 | 1.279 | 0 | 0 | L1S1
7296208 | 2026-11-10 02:51:40 | 27977.00 | 27977.00 | 27967.50 | 27967.50 | 65 | -37 | 0 | 27991.51 | 5.267 | 4.207 | 3.797 | 1.252 | 1.387 | 0 | 0 | L1S1
7296209 | 2026-11-10 02:51:50 | 27966.00 | 27969.25 | 27965.00 | 27968.50 | 21 | -1 | 0 | 27991.51 | 5.195 | 4.207 | 3.797 | 1.235 | 1.368 | 0 | 0 | L1S1
7296210 | 2026-11-10 02:52:03 | 27968.75 | 27969.25 | 27967.25 | 27969.00 | 14 | 4 | 0 | 27991.50 | 4.967 | 4.185 | 3.795 | 1.187 | 1.309 | 1 | 1 | L1S1
7296211 | 2026-11-10 02:52:10 | 27970.25 | 27971.50 | 27967.50 | 27971.50 | 6 | 0 | 0 | 27991.50 | 4.898 | 4.183 | 3.795 | 1.171 | 1.290 | 0 | 0 | L1S1
7296212 | 2026-11-10 02:52:21 | 27973.50 | 27975.25 | 27970.75 | 27970.75 | 20 | 2 | 0 | 27991.50 | 4.869 | 4.186 | 3.796 | 1.163 | 1.283 | 0 | 0 | L1S1
7296213 | 2026-11-10 02:52:30 | 27969.75 | 27972.25 | 27969.75 | 27970.75 | 11 | -1 | 0 | 27991.49 | 4.700 | 4.170 | 3.794 | 1.127 | 1.239 | 0 | 0 | L1S1
7296214 | 2026-11-10 02:52:40 | 27970.00 | 27971.50 | 27968.25 | 27971.50 | 15 | -7 | 0 | 27991.49 | 4.596 | 4.160 | 3.794 | 1.105 | 1.212 | 0 | 0 | L1S1
7296215 | 2026-11-10 02:52:50 | 27972.25 | 27974.25 | 27972.25 | 27974.25 | 6 | 4 | 0 | 27991.49 | 4.464 | 4.146 | 3.792 | 1.077 | 1.177 | 0 | 0 | L1S1
7296216 | 2026-11-10 02:53:00 | 27974.75 | 27976.00 | 27970.75 | 27970.75 | 12 | 0 | 0 | 27991.48 | 4.521 | 4.157 | 3.794 | 1.087 | 1.191 | 0 | 0 | L1S1
7296217 | 2026-11-10 02:53:11 | 27970.00 | 27975.00 | 27969.75 | 27974.50 | 15 | -11 | 0 | 27991.48 | 4.573 | 4.168 | 3.796 | 1.097 | 1.205 | 0 | 0 | L1S1
7296218 | 2026-11-10 02:53:20 | 27973.00 | 27979.50 | 27972.00 | 27978.50 | 34 | 22 | 0 | 27991.47 | 4.782 | 4.202 | 3.801 | 1.138 | 1.258 | 0 | 0 | L1S1
7296219 | 2026-11-10 02:53:33 | 27978.75 | 27980.50 | 27977.00 | 27978.75 | 36 | -22 | 0 | 27991.47 | 4.690 | 4.195 | 3.800 | 1.118 | 1.234 | 0 | 0 | L1S1
7296220 | 2026-11-10 02:53:42 | 27978.75 | 27981.00 | 27978.75 | 27981.00 | 7 | -1 | 0 | 27991.46 | 4.516 | 4.175 | 3.798 | 1.082 | 1.189 | 0 | 0 | L1S1
7296221 | 2026-11-10 02:53:50 | 27981.50 | 27982.50 | 27981.00 | 27981.00 | 22 | 2 | 0 | 27991.46 | 4.300 | 4.148 | 3.796 | 1.037 | 1.133 | 0 | 0 | L1S1
7296222 | 2026-11-10 02:54:00 | 27981.25 | 27982.25 | 27980.50 | 27981.75 | 6 | -2 | 0 | 27991.46 | 4.118 | 4.124 | 3.793 | 0.999 | 1.086 | -1 | -1 | L1S1
7296223 | 2026-11-10 02:54:12 | 27981.75 | 27984.50 | 27978.75 | 27981.75 | 18 | 8 | 0 | 27991.46 | 4.235 | 4.141 | 3.795 | 1.023 | 1.116 | 0 | 0 | L1S1
7296224 | 2026-11-10 02:54:20 | 27982.00 | 27983.50 | 27981.25 | 27981.25 | 21 | -1 | 0 | 27991.46 | 4.093 | 4.122 | 3.793 | 0.993 | 1.079 | 0 | 0 | L1S1
7296225 | 2026-11-10 02:54:35 | 27981.75 | 27981.75 | 27980.00 | 27980.00 | 13 | -5 | 0 | 27991.45 | 3.926 | 4.098 | 3.791 | 0.958 | 1.036 | 0 | 0 | L1S1
7296226 | 2026-11-10 02:54:40 | 27980.00 | 27980.00 | 27978.75 | 27978.75 | 6 | 0 | 0 | 27991.45 | 3.735 | 4.070 | 3.788 | 0.918 | 0.986 | 0 | 0 | L1S1
7296227 | 2026-11-10 02:54:52 | 27976.75 | 27978.50 | 27975.75 | 27978.25 | 12 | 4 | 0 | 27991.45 | 3.682 | 4.059 | 3.787 | 0.907 | 0.972 | 0 | 0 | L1S1
7296228 | 2026-11-10 02:55:01 | 27979.25 | 27980.50 | 27979.25 | 27980.25 | 4 | 0 | 0 | 27991.45 | 3.580 | 4.041 | 3.785 | 0.886 | 0.946 | 0 | 0 | L1S1
7296229 | 2026-11-10 02:55:15 | 27982.25 | 27982.25 | 27978.75 | 27979.00 | 7 | -1 | 0 | 27991.45 | 3.574 | 4.035 | 3.785 | 0.886 | 0.944 | 0 | 0 | L1S1
7296230 | 2026-11-10 02:55:20 | 27978.25 | 27980.50 | 27978.25 | 27980.50 | 6 | 4 | 0 | 27991.45 | 3.480 | 4.017 | 3.783 | 0.866 | 0.920 | 0 | 0 | L1S1
7296231 | 2026-11-10 02:55:31 | 27980.25 | 27980.25 | 27979.75 | 27980.25 | 5 | -3 | 0 | 27991.45 | 3.285 | 3.985 | 3.779 | 0.824 | 0.869 | 0 | 0 | L1S1
7296232 | 2026-11-10 02:55:40 | 27978.50 | 27978.50 | 27974.00 | 27976.00 | 20 | -16 | 0 | 27991.44 | 3.496 | 4.007 | 3.782 | 0.872 | 0.925 | 0 | 0 | L1S1
7296233 | 2026-11-10 02:55:52 | 27974.50 | 27974.75 | 27971.75 | 27971.75 | 18 | -6 | 0 | 27991.44 | 3.550 | 4.010 | 3.782 | 0.885 | 0.939 | 0 | 0 | L1S1
7296234 | 2026-11-10 02:56:00 | 27971.75 | 27971.75 | 27969.50 | 27969.50 | 9 | -7 | 0 | 27991.43 | 3.457 | 3.992 | 3.781 | 0.866 | 0.915 | 0 | 0 | L1S1
7296235 | 2026-11-10 02:56:10 | 27969.00 | 27974.50 | 27968.50 | 27974.50 | 10 | 2 | 0 | 27991.43 | 3.639 | 4.012 | 3.783 | 0.907 | 0.962 | 0 | 0 | L1S1
7296236 | 2026-11-10 02:56:23 | 27973.50 | 27973.50 | 27970.00 | 27971.75 | 10 | 2 | 0 | 27991.43 | 3.700 | 4.017 | 3.784 | 0.921 | 0.978 | 0 | 0 | L1S1
7296237 | 2026-11-10 02:56:30 | 27973.50 | 27974.00 | 27972.75 | 27972.75 | 5 | 3 | 0 | 27991.43 | 3.597 | 4.000 | 3.782 | 0.899 | 0.951 | 0 | 0 | L1S1
7296238 | 2026-11-10 02:56:43 | 27973.25 | 27976.50 | 27973.25 | 27974.75 | 8 | 6 | 0 | 27991.43 | 3.608 | 3.997 | 3.782 | 0.903 | 0.954 | 0 | 0 | L1S1
7296239 | 2026-11-10 02:56:53 | 27975.00 | 27976.25 | 27974.75 | 27976.25 | 9 | 7 | 0 | 27991.42 | 3.457 | 3.972 | 3.779 | 0.870 | 0.915 | 0 | 0 | L1S1
7296240 | 2026-11-10 02:57:00 | 27973.75 | 27976.75 | 27973.75 | 27976.75 | 2 | 0 | 0 | 27991.42 | 3.425 | 3.962 | 3.778 | 0.864 | 0.906 | 0 | 0 | L1S1
7296241 | 2026-11-10 02:57:10 | 27978.25 | 27978.25 | 27970.00 | 27972.00 | 41 | -1 | 0 | 27991.41 | 3.769 | 4.005 | 3.784 | 0.941 | 0.996 | 0 | 0 | L1S1
7296242 | 2026-11-10 02:57:20 | 27970.75 | 27972.75 | 27968.75 | 27968.75 | 9 | -1 | 0 | 27991.41 | 3.786 | 4.005 | 3.784 | 0.945 | 1.000 | 0 | 0 | L1S1
7296243 | 2026-11-10 02:57:34 | 27968.25 | 27968.75 | 27966.00 | 27968.25 | 14 | 0 | 0 | 27991.41 | 3.712 | 3.993 | 3.783 | 0.930 | 0.981 | 0 | 0 | L1S1
7296244 | 2026-11-10 02:57:42 | 27965.75 | 27967.75 | 27965.75 | 27967.75 | 6 | 2 | 0 | 27991.40 | 3.625 | 3.978 | 3.781 | 0.911 | 0.959 | 0 | 0 | L1S1
7296245 | 2026-11-10 02:57:50 | 27968.50 | 27970.75 | 27967.25 | 27970.75 | 10 | 0 | 0 | 27991.40 | 3.616 | 3.973 | 3.781 | 0.910 | 0.956 | 0 | 0 | L1S1
7296246 | 2026-11-10 02:58:00 | 27973.50 | 27973.50 | 27972.00 | 27972.00 | 4 | -2 | 0 | 27991.40 | 3.554 | 3.961 | 3.780 | 0.897 | 0.940 | 0 | 0 | L1S1
7296247 | 2026-11-10 02:58:16 | 27973.25 | 27974.00 | 27971.75 | 27971.75 | 11 | 3 | 0 | 27991.40 | 3.461 | 3.944 | 3.778 | 0.878 | 0.916 | 0 | 0 | L1S1
7296248 | 2026-11-10 02:58:20 | 27972.75 | 27975.25 | 27972.75 | 27973.75 | 4 | 0 | 0 | 27991.40 | 3.464 | 3.939 | 3.778 | 0.879 | 0.917 | 0 | 0 | L1S1
7296249 | 2026-11-10 02:58:30 | 27972.50 | 27972.75 | 27972.00 | 27972.75 | 7 | -1 | 0 | 27991.39 | 3.342 | 3.917 | 3.775 | 0.853 | 0.885 | 0 | 0 | L1S1
7296250 | 2026-11-10 02:58:40 | 27973.75 | 27973.75 | 27971.75 | 27972.50 | 6 | 0 | 0 | 27991.39 | 3.246 | 3.898 | 3.773 | 0.833 | 0.860 | 0 | 0 | L1S1
7296251 | 2026-11-10 02:58:50 | 27974.75 | 27976.00 | 27973.50 | 27976.00 | 10 | 8 | 0 | 27991.39 | 3.264 | 3.894 | 3.772 | 0.838 | 0.865 | 0 | 0 | L1S1
7296252 | 2026-11-10 02:59:06 | 27976.50 | 27977.00 | 27974.75 | 27974.75 | 9 | 1 | 0 | 27991.39 | 3.191 | 3.878 | 3.771 | 0.823 | 0.846 | -1 | -1 | L1S1
```

## BAR SIZE IN TICKS (order 0325Z item 2; EX-LON, 2026-12-03)
LND07: `tm10` is a TIME row (epoch 10-second buckets), so the bar size is 10 seconds on every date (not a tick or scale-dependent size: it does not change on 20261106, 20261109, 20261110). For orientation, the realised London bar range in ticks (0.25 pt) on the first-record bars: 20261106 median 26 / mean 28.5 (2,339 bars); 20261109 median 22 / mean 26.0 (2,340); 20261110 median 16 / mean 18.8 (2,314).

## TRIGGER CODE VERBATIM (order 0458Z item 2; EX-LON, 2026-12-03): xmarket_rates with_ZN, w = 1 minute, thr = 1.0
### What it computes, in words
* Cell trigger: module xmarket_rates (th_grid/trig_xmarket_rates.py shim -> triggers_d/xm_rates.py -> xm_base.make_own), variant with_ZN, param w = 1, thr = 1.0, base tag LAD_xmarket_rates_with_ZN_30847_both_WITH. ZN = 10-year Treasury note futures (Databento ohlcv-1m, ZN.v.0 continuous front contract; instrument id carried so a roll invalidates the window).
* Own-move z over w = 1 minute: zown1[k] = r1[k] / sigma[k] where r1[k] = close[k] / close[k-1] - 1 (closes of two consecutive 1-minute bars; NaN if either is missing or the instrument id changed inside the window) and sigma[k] = the TRAILING 4,320-MINUTE rolling std of r1 (3 trading days on the dense minute grid; NaN minutes are skipped; minimum 600 values; SHIFTED BY ONE MINUTE so minute k's own return is not in its own sigma). The grid is dense: minute k = t0 + 60 k seconds from 2023-04-02 22:00:00 UTC (the first NQ minute), closed-market minutes are NaN.
* MINUTE TIMESTAMP RULE: the Databento ts_event is the minute START; a minute is KNOWN at start + 60 s. At an NQ bar closing at t_close (epoch seconds tc), the feature is that of the LAST COMPLETED minute: k = (tc - delay_s - t0) // 60 - 1, i.e. the minute whose start + 60 + delay <= t_close. FEED DELAY: delay_s = 0 in make_own (default) for the rates trigger: the minute is used the instant it completes (no extra delay in the tested trigger; a live feed that delivers the ZN minute later must be bar-aligned the same way or the signal comes later).
* Trigger: up = edge(z >= 1.0), dn = edge(z <= -1.0) (NaN z counts as 0 = no signal); with_ZN: up -> NQ LONG, dn -> NQ SHORT (NQ follows the sign of the ZN move; 'against' would flip it). EDGE = only the first bar of a run of true conditions. The bars of this cell are 10-SECOND NQ bars (tm10), so the signal fires on the first 10 s bar whose close is at or after minute start + 60 s: i.e. at the minute boundary, or at most 10 s later.
* DATA LIMIT OF OUR STORE: the ZN store ends at 2026-11-10 07:59:00 UTC = 02:59 ET: on 2026-11-10 there is NO ZN data after 02:59 ET (z NaN -> no signal), so our tape / gate numbers contain no LND07 signal after 03:00 ET on 11-10 (the 11-10 trade list in this page stops there for the trigger); a live port will fire there. Also ZN has no print in some minutes (z NaN) and the three days have 398 / 383 / 65 closes in the 01:55-08:35 ET window.

### triggers_d/fd_xm.py (verbatim, whole file)
```python
"""fd_xm.py (W-GRIDD) - other-market feature store on a DENSE 1-minute calendar grid aligned to NQ (E family).
Sources: /mnt/l2/l2vast/_alpha_breadth/<SYM>_1m.parquet (Databento ohlcv-1m, SYM.v.0 continuous, ts_event = minute START; a minute is KNOWN at ts+60), NQ from feat_d/nq1m.npz.
Grid: minute k = ts0 + 60k (NQ first minute .. last NQ minute). Arrays are the value of the minute that STARTS at ts0+60k (known at ts0+60(k+1)).
Per instrument X: c (close, NaN if no print), id (instrument_id); per window w in W: zrel[X][w] = (r_X,w - r_NQ,w)/sigma (sigma = trailing 3-trading-day std of the same difference, minute grid, shifted),
zown[X][w] = r_X,w/sigma_own; r over w minutes uses closes at minute k and k-w and is NaN if either is missing or the contract id changed inside the window.
nh[X][w], nl[X][w]: close at k is a new w-minute high / low (>= / <= max/min of the PRIOR w closes) -> int8. Same for NQ.
out /mnt/l2/l2vast/_bars/feat_d/xm/<X>.npz (X in ES YM RTY ZN ZB 6E 6J GC CL NKD) + NQ.npz with ts0 and arrays."""
import numpy as np, pandas as pd, os, sys
D='/mnt/l2/l2vast/_bars/feat_d/'; os.makedirs(D+'xm',exist_ok=True)
SYMS=['ES','YM','RTY','ZN','ZB','6E','6J','GC','CL','NKD']; W=(1,3,5,15,30,60); SIGN=4320
B=np.load(D+'nq1m.npz'); t0=int(B['ts'][0]); t1=int(B['ts'][-1]); K=(t1-t0)//60+1
def dense(ts,c,iid):
    k=((ts-t0)//60).astype(np.int64); m=(k>=0)&(k<K)
    cc=np.full(K,np.nan,np.float32); ii=np.full(K,-1,np.int64)
    cc[k[m]]=c[m]; ii[k[m]]=iid[m]; return cc,ii
def rets(c,ii,w):
    r=np.full(K,np.nan,np.float32)
    cur=c[w:]; prv=c[:-w]
    # id constant inside the window: forward-fill id over missing minutes then compare k and k-w with run-length of changes
    r[w:]=cur/prv-1.0
    return r
def idclean(ii,w):
    # mask of minutes whose [k-w,k] window contains an id change (ids ffilled over gaps)
    s=pd.Series(np.where(ii>=0,ii,np.nan)).ffill().values
    ch=np.r_[0,(s[1:]!=s[:-1]).astype(np.int8)]; cs=np.cumsum(ch)
    bad=np.zeros(K,bool); bad[w:]=(cs[w:]-cs[:-w])>0; bad[:w]=True; return bad
def rollstd(x,n=SIGN,minp=600):
    return pd.Series(x).rolling(n,min_periods=minp).std().shift(1).values.astype(np.float32)
def newhl(c,w):
    s=pd.Series(c); mx=s.shift(1).rolling(w,min_periods=min(w,max(2,w//2))).max().values; mn=s.shift(1).rolling(w,min_periods=min(w,max(2,w//2))).min().values
    nh=(c>=mx)&np.isfinite(mx); nl=(c<=mn)&np.isfinite(mn); return nh.astype(np.int8),nl.astype(np.int8)
nqc,nqi=dense(B['ts'],B['c'],B['iid'])
NQr={w:np.where(idclean(nqi,w),np.nan,rets(nqc,nqi,w)) for w in W}
def build(X,c,ii):
    out=dict(t0=t0,c=c)
    for w in W:
        bad=idclean(ii,w); r=np.where(bad,np.nan,rets(c,ii,w)).astype(np.float32)
        rel=(r-NQr[w]).astype(np.float32)
        out['zown%d'%w]=(r/rollstd(r)).astype(np.float32); out['zrel%d'%w]=(rel/rollstd(rel)).astype(np.float32)
        nh,nl=newhl(c,w); out['nh%d'%w]=nh; out['nl%d'%w]=nl
    return out
nh_={}
o=dict(t0=t0,c=nqc)
for w in W:
    nh,nl=newhl(nqc,w); o['nh%d'%w]=nh; o['nl%d'%w]=nl; o['r%d'%w]=NQr[w].astype(np.float32)
np.savez(D+'xm/NQ.npz',**o)
for X in SYMS:
    p='/mnt/l2/l2vast/_alpha_breadth/%s_1m.parquet'%X
    if not os.path.exists(p): print('missing',X); continue
    d=pd.read_parquet(p,columns=['ts_event','close','instrument_id']); ts=(d.ts_event.astype('int64').values//10**9) if str(d.ts_event.dtype).find('ns')>=0 else d.ts_event.astype('int64').values
    d=d[(ts>=t0)&(ts<=t1)]; ts=ts[(ts>=t0)&(ts<=t1)]
    c,ii=dense(ts,d.close.values,d.instrument_id.values.astype(np.int64))
    np.savez(D+'xm/%s.npz'%X,**build(X,c,ii)); print(X,'last minute with data',pd.to_datetime(t0+60*np.flatnonzero(np.isfinite(c))[-1],unit='s'),flush=True)

```
### triggers_d/xm_base.py (verbatim, whole file: minute_idx, at, make_own, ...)
```python
"""xm_base.py (W-GRIDD) - factories for OTHER-MARKET triggers (family E, FAMILY='xmarket'). Features come from the dense 1-minute store fd_xm.py (feat_d/xm/<X>.npz).
TIMESTAMP RULE: at bar j (closing at t_close[j]) every feature is the value of the LAST COMPLETED minute, i.e. minute start + 60 s (+ feed delay) <= t_close[j]; events are edges of the condition.
Windows are clock minutes (bar-agnostic by design: the other market's minute data cannot be re-cut per bar type); thresholds in z units of the trailing 3-trading-day std (computed causally in fd_xm.py)."""
import sys, os, numpy as np
HERE=os.path.dirname(os.path.abspath(__file__)); sys.path.insert(0,HERE); sys.path.insert(0,os.path.dirname(os.path.dirname(HERE)))
import fd_common as FC
from th_swap import iface
FD=FC.FD
_X={}
class _Lazy(dict):
    """per-key lazy mmap of feat_d/xm/<sym>/<key>.npy (keeps resident memory small in long-lived harness workers)"""
    def __init__(s,sym): super().__init__(); s.sym=sym
    def __missing__(s,k):
        v=np.load(FD+'xm/%s/%s.npy'%(s.sym,k),mmap_mode='r') if k!='t0' else np.load(FD+'xm/%s/t0.npy'%s.sym); s[k]=v; return v
    def keys(s): return [f[:-4] for f in os.listdir(FD+'xm/%s/'%s.sym)]
    def items(s): return [(k,s[k]) for k in s.keys()]
def store(sym):
    if sym not in _X: _X[sym]=_Lazy(sym)
    return _X[sym]
def minute_idx(b,delay_s=0):
    """index of the last completed minute (start+60+delay <= t_close) on the dense grid; ok mask"""
    t0=int(store('NQ')['t0']); K=len(store('NQ')['c'])
    tc=np.asarray(b['t_close'],dtype=np.int64)//10**9
    k=(tc-delay_s-t0)//60-1; ok=(k>=0)&(k<K); return np.clip(k,0,K-1),ok
def at(b,sym,key,delay_s=0,fill=np.nan):
    k,ok=minute_idx(b,delay_s); a=store(sym)[key][k]
    if np.issubdtype(a.dtype,np.floating): return np.where(ok,a,np.nan)
    return np.where(ok,a,0)
def cross(m,prev=None):
    return FC.edge(m)
def frame(b,lg,sh): return FC.events_to_frame(b,lg,sh)
# ---- generic trigger logics on a (market) -------------------------------------------------------------------------------------------------------
W=(1,3,5,15)
def grid_rel():
    g={}
    g['follow']=[dict(w=w,thr=t) for w in W for t in (1.0,1.5,2.0)]
    g['revert']=[dict(w=w,thr=t) for w in W for t in (1.0,1.5,2.0)]
    g['diverge']=[dict(w=w) for w in (5,15,30,60)]
    g['confirm']=[dict(w=w) for w in (5,15,30,60)]
    return g
def make_rel(sym,delay_s=0):
    """index-type market (ES, YM, RTY, NKD): relative strength vs NQ and new-extreme divergence."""
    def sf(bars,p):
        b=iface.as_arrays(bars); n=len(b['c']); v=p['variant']; w=int(p['w']); lg=np.zeros(n,bool); sh=np.zeros(n,bool)
        if v in ('follow','revert'):
            z=at(b,sym,'zrel%d'%w,delay_s); thr=p['thr']
            up=np.nan_to_num(z,nan=0)>=thr; dn=np.nan_to_num(z,nan=0)<=-thr
            up=FC.edge(up); dn=FC.edge(dn)
            lg,sh=(up,dn) if v=='follow' else (dn,up)
        else:
            nq_h=at(b,'NQ','nh%d'%w)>0; nq_l=at(b,'NQ','nl%d'%w)>0; x_h=at(b,sym,'nh%d'%w,delay_s)>0; x_l=at(b,sym,'nl%d'%w,delay_s)>0
            if v=='diverge': sh=FC.edge(nq_h&~x_h); lg=FC.edge(nq_l&~x_l)       # NQ makes a new extreme alone -> fade it
            else: lg=FC.edge(nq_h&x_h); sh=FC.edge(nq_l&x_l)                      # both make it -> follow
        return frame(b,lg,sh)
    return sf
def grid_own(syms):
    g={}
    for s in syms:
        for v in ('with','against'): g['%s_%s'%(v,s)]=[dict(w=w,thr=t) for w in W for t in (1.0,1.5,2.0)]
    return g
def make_own(delay_s=0):
    """risk-gauge markets (rates, FX, metals, oil): the market's own move z over w minutes; 'with' = NQ follows the sign of the move, 'against' = opposite sign."""
    def sf(bars,p):
        b=iface.as_arrays(bars); n=len(b['c']); v,sym=p['variant'].split('_',1); w=int(p['w']); thr=p['thr']
        z=np.nan_to_num(at(b,sym,'zown%d'%w,delay_s),nan=0)
        up=FC.edge(z>=thr); dn=FC.edge(z<=-thr)
        lg,sh=(up,dn) if v=='with' else (dn,up)
        return frame(b,lg,sh)
    return sf
def state_from(sf):
    import pandas as pd
    def st(bars,p):
        s=sf(bars,p); x=np.full(len(bars) if hasattr(bars,'__len__') else 0,np.nan)
        if len(s): x[s.bar_idx.values]=s.side.values
        return pd.Series(x).ffill().fillna(0).values.astype(np.int8)
    return st

def grid_etf(syms):
    g={}
    for s in syms:
        for v in ('follow','revert'): g['%s_%s'%(v,s)]=[dict(w=w,thr=t) for w in W for t in (1.5,2.0)]
    return g
def make_etf(delay_s=5):
    def sf(bars,p):
        b=iface.as_arrays(bars); v,sym=p['variant'].split('_',1); w=int(p['w']); thr=p['thr']
        z=np.nan_to_num(at(b,'UWX','zrel%d_%s'%(w,sym),delay_s),nan=0); up=FC.edge(z>=thr); dn=FC.edge(z<=-thr)
        lg,sh=(up,dn) if v=='follow' else (dn,up); return frame(b,lg,sh)
    return sf
def make_breadth(delay_s=5):
    """share of the 7 megacaps with a positive w-minute return: follow = long when >= share, short when <= 1-share; fade = opposite"""
    def sf(bars,p):
        b=iface.as_arrays(bars); v=p['variant']; w=int(p['w']); sh_=p['share']
        a=at(b,'MEGA','brup%d'%w,delay_s); ok=np.isfinite(a); up=FC.edge(ok&(a>=sh_-1e-9)); dn=FC.edge(ok&(a<=1-sh_+1e-9))
        lg,sh=(up,dn) if v=='breadth_follow' else (dn,up); return frame(b,lg,sh)
    return sf
def make_tide(delay_s=5):
    def sf(bars,p):
        b=iface.as_arrays(bars); v=p['variant']; w=int(p['w']); thr=p['thr']
        z=np.nan_to_num(at(b,'TIDE','tz%d'%w,delay_s),nan=0); up=FC.edge(z>=thr); dn=FC.edge(z<=-thr)
        lg,sh=(up,dn) if v=='follow' else (dn,up); return frame(b,lg,sh)
    return sf

def make_optflow(delay_s=5):
    """options flow z (net delta of options ticks 'nd' or signed alert premium 'fa') of QQQ / SPY / IWM over w minutes; variant = <follow|revert>_<nd|fa>_<T>"""
    def sf(bars,p):
        b=iface.as_arrays(bars); v,kind,T=p['variant'].split('_'); w=int(p['w']); thr=p['thr']
        z=np.nan_to_num(at(b,'UWFLOW','%sz%d_%s'%(kind,w,T),delay_s),nan=0); up=FC.edge(z>=thr); dn=FC.edge(z<=-thr)
        lg,sh=(up,dn) if v=='follow' else (dn,up); return frame(b,lg,sh)
    return sf

def grid_leaders(syms):
    g={}
    for s in syms:
        for v in ('follow','revert'): g['%s_%s'%(v,s)]=[dict(w=w,thr=t) for w in (5,15) for t in (1.5,2.0)]
    return g

```
### triggers_d/xm_rates.py (verbatim)
```python
"""W-GRIDD family E trigger: rates. Treasury futures (ZN, ZB) own-move z over w minutes as an NQ trigger, both signs."""
import sys, os
sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
import xm_base as XB
FAMILY='xmarket'; NAME='rates'; OWNER='W-GRIDD'; DATA_NEED='ZN / ZB 1-minute bars real time (CME feed); no L2'
SYMS=['ZN','ZB']; DEFAULTS=dict(variant='against_ZN',w=5,thr=1.5); GRID=XB.grid_own(SYMS); GRID_AXES=('w','thr')
signal_fn=XB.make_own()
state_fn=XB.state_from(signal_fn)

```
### triggers_d/fd_common.py edge() and events_to_frame() (verbatim excerpts)
```python
def edge(m):
    m=np.asarray(m,bool).copy(); e=m.copy(); e[1:]&=~m[:-1]; e[0]=False; return e
# ...
def events_to_frame(b,lg,sh,fired=None,leg=None):
    """combine long / short masks into the iface frame; a bar with both is dropped."""
    from th_swap import iface
    both=lg&sh; lg=lg&~both; sh=sh&~both
    idx=np.flatnonzero(lg|sh); side=np.where(lg[idx],1,-1)
    out=iface.out_frame(side,idx,b['t_close'])
    for k,v in exit_columns(b,idx,side,fired=fired,leg=leg).items(): out[k]=v
    return out
```
### ZN 1-MINUTE CLOSES AND z (w = 1) FOR 01:55-08:35 ET, 2026-11-06 / 11-09 / 11-10 (so the port can be checked without ZN ticks; sigma is blank where r1 = 0 because r1/z cannot recover it)
ZN store: dense 1-minute grid, t0 = 2023-04-02 22:00:00 UTC (2023-04-02 22:00:00), 1902240 minutes, last minute with a close 2026-11-10 07:59:00 UTC; z = zown1 = r1 / sigma, r1 = close[k] / close[k-1] - 1, sigma = trailing 4,320-minute (3 trading days on the dense grid; NaN minutes are skipped, min 600 values) rolling std of r1 shifted by one minute (fd_xm.py rollstd). Columns: minute START (ET), ZN close, r1 (basis points = r1 x 1e4), sigma (basis points, = r1/z), z, trigger condition at thr 1.0 (UP z>=1.0 / DN z<=-1.0; with_ZN: UP -> NQ long edge, DN -> NQ short edge; the signal fires on the first NQ bar whose close is at or after minute START + 60 s).

#### ZN 1-minute table, 2026-11-06 01:55-08:35 ET (401 minutes in the window, 398 with a ZN close, 395 with a finite z, 13 UP, 16 DN)
| minute start ET | ZN close | r1 bp | sigma bp | z | cond |
|---|---|---|---|---|---|
| 01:55 | 107.3750 | +0.00 |  | +0.000 |  |
| 01:56 | 107.3750 | +0.00 |  | +0.000 |  |
| 01:57 | 107.3594 | -1.45 | 1.46 | -0.996 |  |
| 01:58 | 107.3438 | -1.46 | 1.46 | -0.997 |  |
| 01:59 | 107.3438 | +0.00 |  | +0.000 |  |
| 02:00 | 107.3438 | +0.00 |  | +0.000 |  |
| 02:01 | 107.3594 | +1.46 | 1.46 | +0.997 |  |
| 02:02 | 107.3594 | +0.00 |  | +0.000 |  |
| 02:03 | 107.3750 | +1.46 | 1.46 | +0.997 |  |
| 02:04 | 107.3750 | +0.00 |  | +0.000 |  |
| 02:05 | 107.3594 | -1.45 | 1.46 | -0.997 |  |
| 02:06 | 107.3906 | +2.91 | 1.46 | +1.994 | UP |
| 02:07 | 107.4062 | +1.46 | 1.46 | +0.997 |  |
| 02:08 | 107.4219 | +1.45 | 1.46 | +0.996 |  |
| 02:09 | 107.4219 | +0.00 |  | +0.000 |  |
| 02:10 | 107.4219 | +0.00 |  | +0.000 |  |
| 02:11 | 107.4219 | +0.00 |  | +0.000 |  |
| 02:12 | 107.4219 | +0.00 |  | +0.000 |  |
| 02:13 | 107.4219 | +0.00 |  | +0.000 |  |
| 02:14 | 107.4062 | -1.45 | 1.46 | -0.997 |  |
| 02:15 | 107.3906 | -1.45 | 1.46 | -0.997 |  |
| 02:16 | 107.3750 | -1.45 | 1.46 | -0.997 |  |
| 02:17 | 107.3594 | -1.45 | 1.46 | -0.997 |  |
| 02:18 | 107.3594 | +0.00 |  | +0.000 |  |
| 02:19 | 107.3594 | +0.00 |  | +0.000 |  |
| 02:20 | 107.3594 | +0.00 |  | +0.000 |  |
| 02:21 | 107.3750 | +1.46 | 1.46 | +0.997 |  |
| 02:22 | 107.3906 | +1.46 | 1.46 | +0.997 |  |
| 02:23 | 107.4062 | +1.46 | 1.46 | +0.997 |  |
| 02:24 | 107.3906 | -1.45 | 1.46 | -0.997 |  |
| 02:25 | 107.3906 | +0.00 |  | +0.000 |  |
| 02:26 | 107.3906 | +0.00 |  | +0.000 |  |
| 02:27 | 107.4062 | +1.46 | 1.46 | +0.998 |  |
| 02:28 | 107.3906 | -1.45 | 1.46 | -0.997 |  |
| 02:29 | 107.3906 | +0.00 |  | +0.000 |  |
| 02:30 | 107.4062 | +1.46 | 1.46 | +0.997 |  |
| 02:31 | 107.4062 | +0.00 |  | +0.000 |  |
| 02:32 | 107.4062 | +0.00 |  | +0.000 |  |
| 02:33 | 107.4219 | +1.45 | 1.46 | +0.996 |  |
| 02:34 | 107.4375 | +1.45 | 1.46 | +0.996 |  |
| 02:35 | 107.4375 | +0.00 |  | +0.000 |  |
| 02:36 | 107.4531 | +1.45 | 1.46 | +0.997 |  |
| 02:37 | 107.4688 | +1.45 | 1.46 | +0.996 |  |
| 02:38 | 107.4531 | -1.45 | 1.46 | -0.996 |  |
| 02:39 | 107.4375 | -1.45 | 1.46 | -0.996 |  |
| 02:40 | 107.3906 | -4.36 | 1.46 | -2.989 | DN |
| 02:41 | 107.4062 | +1.46 | 1.46 | +0.996 |  |
| 02:42 | 107.3906 | -1.45 | 1.46 | -0.996 |  |
| 02:43 | 107.3906 | +0.00 |  | +0.000 |  |
| 02:44 | 107.4062 | +1.46 | 1.46 | +0.996 |  |
| 02:45 | 107.3750 | -2.91 | 1.46 | -1.991 | DN |
| 02:46 | 107.3906 | +1.46 | 1.46 | +0.996 |  |
| 02:47 | 107.3750 | -1.45 | 1.46 | -0.995 |  |
| 02:48 | 107.3594 | -1.45 | 1.46 | -0.995 |  |
| 02:49 | 107.3594 | +0.00 |  | +0.000 |  |
| 02:50 | 107.3594 | +0.00 |  | +0.000 |  |
| 02:51 | 107.3594 | +0.00 |  | +0.000 |  |
| 02:52 | 107.3750 | +1.46 | 1.46 | +0.996 |  |
| 02:53 | 107.3281 | -4.37 | 1.46 | -2.986 | DN |
| 02:54 | 107.3438 | +1.46 | 1.46 | +0.995 |  |
| 02:55 | 107.3750 | +2.91 | 1.46 | +1.989 | UP |
| 02:56 | 107.3906 | +1.46 | 1.46 | +0.994 |  |
| 02:57 | 107.3906 | +0.00 |  | +0.000 |  |
| 02:58 | 107.3906 | +0.00 |  | +0.000 |  |
| 02:59 | 107.4062 | +1.46 | 1.46 | +0.994 |  |
| 03:00 | 107.4219 | +1.45 | 1.46 | +0.993 |  |
| 03:01 | 107.4062 | -1.45 | 1.46 | -0.993 |  |
| 03:02 | 107.4062 | +0.00 |  | +0.000 |  |
| 03:03 | 107.4219 | +1.45 | 1.46 | +0.993 |  |
| 03:04 | 107.4062 | -1.45 | 1.46 | -0.993 |  |
| 03:05 | 107.3906 | -1.45 | 1.46 | -0.993 |  |
| 03:06 | 107.3750 | -1.45 | 1.46 | -0.993 |  |
| 03:07 | 107.3906 | +1.46 | 1.46 | +0.994 |  |
| 03:08 | 107.4062 | +1.46 | 1.46 | +0.994 |  |
| 03:09 | 107.4219 | +1.45 | 1.47 | +0.993 |  |
| 03:10 | 107.3750 | -4.36 | 1.47 | -2.978 | DN |
| 03:11 | 107.4062 | +2.91 | 1.47 | +1.984 | UP |
| 03:12 | 107.4062 | +0.00 |  | +0.000 |  |
| 03:13 | 107.3906 | -1.45 | 1.47 | -0.992 |  |
| 03:14 | 107.4062 | +1.46 | 1.47 | +0.992 |  |
| 03:15 | 107.3906 | -1.45 | 1.47 | -0.992 |  |
| 03:16 | 107.3750 | -1.45 | 1.47 | -0.992 |  |
| 03:17 | 107.3906 | +1.46 | 1.47 | +0.992 |  |
| 03:18 | 107.3906 | +0.00 |  | +0.000 |  |
| 03:19 | 107.3906 | +0.00 |  | +0.000 |  |
| 03:20 | 107.3906 | +0.00 |  | +0.000 |  |
| 03:21 | 107.3906 | +0.00 |  | +0.000 |  |
| 03:22 | 107.3906 | +0.00 |  | +0.000 |  |
| 03:23 | 107.4062 | +1.46 | 1.47 | +0.992 |  |
| 03:24 | 107.3906 | -1.45 | 1.47 | -0.992 |  |
| 03:25 | 107.3906 | +0.00 |  | +0.000 |  |
| 03:26 | 107.3906 | +0.00 |  | +0.000 |  |
| 03:27 | 107.3750 | -1.45 | 1.47 | -0.992 |  |
| 03:28 | 107.3750 | +0.00 |  | +0.000 |  |
| 03:29 | 107.3906 | +1.46 | 1.47 | +0.993 |  |
| 03:30 | 107.4062 | +1.46 | 1.47 | +0.992 |  |
| 03:31 | 107.3906 | -1.45 | 1.47 | -0.992 |  |
| 03:32 | 107.4062 | +1.46 | 1.47 | +0.992 |  |
| 03:33 | 107.4062 | +0.00 |  | +0.000 |  |
| 03:34 | 107.4062 | +0.00 |  | +0.000 |  |
| 03:35 | 107.4062 | +0.00 |  | +0.000 |  |
| 03:36 | 107.4062 | +0.00 |  | +0.000 |  |
| 03:37 | 107.4062 | +0.00 |  | +0.000 |  |
| 03:38 | 107.4062 | +0.00 |  | +0.000 |  |
| 03:39 | 107.3906 | -1.45 | 1.47 | -0.992 |  |
| 03:40 | 107.4062 | +1.46 | 1.47 | +0.993 |  |
| 03:41 | 107.3594 | -4.36 | 1.47 | -2.978 | DN |
| 03:42 | 107.3594 | +0.00 |  | +0.000 |  |
| 03:43 | 107.3750 | +1.46 | 1.47 | +0.992 |  |
| 03:44 | 107.3594 | -1.45 | 1.47 | -0.992 |  |
| 03:45 | 107.3750 | +1.46 | 1.47 | +0.992 |  |
| 03:46 | 107.3594 | -1.45 | 1.47 | -0.992 |  |
| 03:47 | 107.3594 | +0.00 |  | +0.000 |  |
| 03:48 | 107.3594 | +0.00 |  | +0.000 |  |
| 03:49 | 107.3438 | -1.46 | 1.47 | -0.992 |  |
| 03:50 | 107.3438 | +0.00 |  | +0.000 |  |
| 03:51 | 107.3438 | +0.00 |  | +0.000 |  |
| 03:52 | 107.3281 | -1.46 | 1.47 | -0.992 |  |
| 03:53 | 107.3281 | +0.00 |  | +0.000 |  |
| 03:54 | 107.3281 | +0.00 |  | +0.000 |  |
| 03:55 | 107.3281 | +0.00 |  | +0.000 |  |
| 03:56 | 107.3281 | +0.00 |  | +0.000 |  |
| 03:57 | 107.3438 | +1.46 | 1.47 | +0.993 |  |
| 03:58 | 107.3438 | +0.00 |  | +0.000 |  |
| 03:59 | 107.3438 | +0.00 |  | +0.000 |  |
| 04:00 | 107.3594 | +1.46 | 1.47 | +0.993 |  |
| 04:01 | 107.3594 | +0.00 |  | +0.000 |  |
| 04:02 | 107.3594 | +0.00 |  | +0.000 |  |
| 04:03 | 107.3594 | +0.00 |  | +0.000 |  |
| 04:04 | 107.3594 | +0.00 |  | +0.000 |  |
| 04:05 | 107.3438 | -1.46 | 1.46 | -0.994 |  |
| 04:06 | 107.3438 | +0.00 |  | +0.000 |  |
| 04:07 | 107.3438 | +0.00 |  | +0.000 |  |
| 04:08 | 107.3281 | -1.46 | 1.46 | -0.995 |  |
| 04:09 | 107.3438 | +1.46 | 1.46 | +0.995 |  |
| 04:10 | 107.3438 | +0.00 |  | +0.000 |  |
| 04:11 | 107.3281 | -1.46 | 1.46 | -0.995 |  |
| 04:12 | 107.3281 | +0.00 |  | +0.000 |  |
| 04:13 | 107.3125 | -1.46 | 1.46 | -0.995 |  |
| 04:14 | 107.3281 | +1.46 | 1.46 | +0.995 |  |
| 04:15 | 107.3125 | -1.46 | 1.46 | -0.995 |  |
| 04:16 | 107.3281 | +1.46 | 1.46 | +0.995 |  |
| 04:17 | 107.3281 | +0.00 |  | +0.000 |  |
| 04:18 | 107.3125 | -1.46 | 1.46 | -0.995 |  |
| 04:19 | 107.3281 | +1.46 | 1.46 | +0.995 |  |
| 04:20 | 107.3281 | +0.00 |  | +0.000 |  |
| 04:21 | 107.3438 | +1.46 | 1.46 | +0.995 |  |
| 04:22 | 107.3281 | -1.46 | 1.46 | -0.995 |  |
| 04:23 | 107.3438 | +1.46 | 1.46 | +0.995 |  |
| 04:24 | 107.3438 | +0.00 |  | +0.000 |  |
| 04:25 | 107.3594 | +1.46 | 1.46 | +0.995 |  |
| 04:26 | 107.3594 | +0.00 |  | +0.000 |  |
| 04:27 | 107.3594 | +0.00 |  | +0.000 |  |
| 04:28 | 107.3750 | +1.46 | 1.46 | +0.995 |  |
| 04:29 | 107.3750 | +0.00 |  | +0.000 |  |
| 04:30 | 107.3125 | -5.82 | 1.46 | -3.981 | DN |
| 04:31 | 107.3125 | +0.00 |  | +0.000 |  |
| 04:32 | 107.3125 | +0.00 |  | +0.000 |  |
| 04:33 | 107.3125 | +0.00 |  | +0.000 |  |
| 04:34 | 107.2969 | -1.46 | 1.46 | -0.994 |  |
| 04:35 | 107.2812 | -1.46 | 1.47 | -0.994 |  |
| 04:36 | 107.2812 | +0.00 |  | +0.000 |  |
| 04:37 | 107.2812 | +0.00 |  | +0.000 |  |
| 04:38 | 107.2969 | +1.46 | 1.47 | +0.994 |  |
| 04:39 | 107.3125 | +1.46 | 1.47 | +0.994 |  |
| 04:40 | 107.2969 | -1.46 | 1.47 | -0.994 |  |
| 04:41 | 107.2969 | +0.00 |  | +0.000 |  |
| 04:42 | 107.2812 | -1.46 | 1.47 | -0.994 |  |
| 04:43 | 107.2656 | -1.46 | 1.47 | -0.994 |  |
| 04:44 | 107.2656 | +0.00 |  | +0.000 |  |
| 04:45 | 107.2812 | +1.46 | 1.47 | +0.994 |  |
| 04:46 | 107.2812 | +0.00 |  | +0.000 |  |
| 04:47 | 107.2812 | +0.00 |  | +0.000 |  |
| 04:48 | 107.2812 | +0.00 |  | +0.000 |  |
| 04:49 | 107.2969 | +1.46 | 1.47 | +0.994 |  |
| 04:50 | 107.2812 | -1.46 | 1.47 | -0.994 |  |
| 04:51 | 107.2812 | +0.00 |  | +0.000 |  |
| 04:52 | 107.2656 | -1.46 | 1.47 | -0.994 |  |
| 04:53 | 107.2969 | +2.91 | 1.47 | +1.988 | UP |
| 04:54 | 107.2812 | -1.46 | 1.47 | -0.993 |  |
| 04:55 | 107.2812 | +0.00 |  | +0.000 |  |
| 04:56 | 107.2812 | +0.00 |  | +0.000 |  |
| 04:57 | 107.2812 | +0.00 |  | +0.000 |  |
| 04:58 | 107.2812 | +0.00 |  | +0.000 |  |
| 04:59 | 107.3125 | +2.91 | 1.47 | +1.988 | UP |
| 05:00 | 107.2969 | -1.46 | 1.47 | -0.993 |  |
| 05:01 | 107.2969 | +0.00 |  | +0.000 |  |
| 05:02 | 107.2969 | +0.00 |  | +0.000 |  |
| 05:04 | 107.2969 |  |  |  |  |
| 05:05 | 107.2969 | +0.00 |  | +0.000 |  |
| 05:06 | 107.2969 | +0.00 |  | +0.000 |  |
| 05:07 | 107.2969 | +0.00 |  | +0.000 |  |
| 05:08 | 107.2969 | +0.00 |  | +0.000 |  |
| 05:09 | 107.2969 | +0.00 |  | +0.000 |  |
| 05:10 | 107.2969 | +0.00 |  | +0.000 |  |
| 05:11 | 107.3281 | +2.91 | 1.47 | +1.987 | UP |
| 05:12 | 107.2969 | -2.91 | 1.47 | -1.986 | DN |
| 05:13 | 107.2969 | +0.00 |  | +0.000 |  |
| 05:14 | 107.2812 | -1.46 | 1.47 | -0.993 |  |
| 05:15 | 107.2812 | +0.00 |  | +0.000 |  |
| 05:16 | 107.2969 | +1.46 | 1.47 | +0.993 |  |
| 05:17 | 107.2812 | -1.46 | 1.47 | -0.992 |  |
| 05:18 | 107.2812 | +0.00 |  | +0.000 |  |
| 05:19 | 107.2656 | -1.46 | 1.47 | -0.993 |  |
| 05:20 | 107.2812 | +1.46 | 1.47 | +0.993 |  |
| 05:21 | 107.2812 | +0.00 |  | +0.000 |  |
| 05:22 | 107.2812 | +0.00 |  | +0.000 |  |
| 05:23 | 107.2656 | -1.46 | 1.47 | -0.993 |  |
| 05:24 | 107.2812 | +1.46 | 1.47 | +0.993 |  |
| 05:25 | 107.2812 | +0.00 |  | +0.000 |  |
| 05:27 | 107.2656 |  |  |  |  |
| 05:28 | 107.2656 | +0.00 |  | +0.000 |  |
| 05:29 | 107.2812 | +1.46 | 1.47 | +0.993 |  |
| 05:30 | 107.2812 | +0.00 |  | +0.000 |  |
| 05:31 | 107.2812 | +0.00 |  | +0.000 |  |
| 05:32 | 107.2656 | -1.46 | 1.47 | -0.993 |  |
| 05:33 | 107.2812 | +1.46 | 1.47 | +0.993 |  |
| 05:34 | 107.2812 | +0.00 |  | +0.000 |  |
| 05:35 | 107.2812 | +0.00 |  | +0.000 |  |
| 05:36 | 107.2656 | -1.46 | 1.47 | -0.993 |  |
| 05:37 | 107.2656 | +0.00 |  | +0.000 |  |
| 05:38 | 107.2656 | +0.00 |  | +0.000 |  |
| 05:39 | 107.2656 | +0.00 |  | +0.000 |  |
| 05:40 | 107.2500 | -1.46 | 1.47 | -0.993 |  |
| 05:41 | 107.2500 | +0.00 |  | +0.000 |  |
| 05:42 | 107.2344 | -1.46 | 1.47 | -0.993 |  |
| 05:43 | 107.2344 | +0.00 |  | +0.000 |  |
| 05:44 | 107.2500 | +1.46 | 1.47 | +0.993 |  |
| 05:45 | 107.2500 | +0.00 |  | +0.000 |  |
| 05:46 | 107.2500 | +0.00 |  | +0.000 |  |
| 05:47 | 107.2656 | +1.46 | 1.47 | +0.993 |  |
| 05:48 | 107.2656 | +0.00 |  | +0.000 |  |
| 05:49 | 107.2656 | +0.00 |  | +0.000 |  |
| 05:50 | 107.2500 | -1.46 | 1.47 | -0.993 |  |
| 05:51 | 107.2500 | +0.00 |  | +0.000 |  |
| 05:52 | 107.2344 | -1.46 | 1.47 | -0.993 |  |
| 05:53 | 107.2500 | +1.46 | 1.47 | +0.992 |  |
| 05:54 | 107.2500 | +0.00 |  | +0.000 |  |
| 05:55 | 107.2500 | +0.00 |  | +0.000 |  |
| 05:56 | 107.2500 | +0.00 |  | +0.000 |  |
| 05:57 | 107.2344 | -1.46 | 1.47 | -0.993 |  |
| 05:58 | 107.2500 | +1.46 | 1.47 | +0.992 |  |
| 05:59 | 107.2656 | +1.46 | 1.47 | +0.992 |  |
| 06:00 | 107.2656 | +0.00 |  | +0.000 |  |
| 06:01 | 107.2656 | +0.00 |  | +0.000 |  |
| 06:02 | 107.2500 | -1.46 | 1.47 | -0.992 |  |
| 06:03 | 107.2500 | +0.00 |  | +0.000 |  |
| 06:04 | 107.2344 | -1.46 | 1.47 | -0.992 |  |
| 06:05 | 107.2344 | +0.00 |  | +0.000 |  |
| 06:06 | 107.2344 | +0.00 |  | +0.000 |  |
| 06:07 | 107.2344 | +0.00 |  | +0.000 |  |
| 06:08 | 107.2344 | +0.00 |  | +0.000 |  |
| 06:09 | 107.2344 | +0.00 |  | +0.000 |  |
| 06:10 | 107.2344 | +0.00 |  | +0.000 |  |
| 06:11 | 107.2344 | +0.00 |  | +0.000 |  |
| 06:12 | 107.2344 | +0.00 |  | +0.000 |  |
| 06:13 | 107.2344 | +0.00 |  | +0.000 |  |
| 06:14 | 107.2188 | -1.46 | 1.47 | -0.993 |  |
| 06:15 | 107.2344 | +1.46 | 1.47 | +0.993 |  |
| 06:16 | 107.2344 | +0.00 |  | +0.000 |  |
| 06:17 | 107.2344 | +0.00 |  | +0.000 |  |
| 06:18 | 107.2188 | -1.46 | 1.47 | -0.994 |  |
| 06:19 | 107.2188 | +0.00 |  | +0.000 |  |
| 06:20 | 107.2344 | +1.46 | 1.47 | +0.993 |  |
| 06:21 | 107.2188 | -1.46 | 1.47 | -0.993 |  |
| 06:22 | 107.2031 | -1.46 | 1.47 | -0.993 |  |
| 06:23 | 107.2031 | +0.00 |  | +0.000 |  |
| 06:25 | 107.2188 |  |  |  |  |
| 06:26 | 107.2031 | -1.46 | 1.47 | -0.993 |  |
| 06:27 | 107.2031 | +0.00 |  | +0.000 |  |
| 06:28 | 107.2031 | +0.00 |  | +0.000 |  |
| 06:29 | 107.2031 | +0.00 |  | +0.000 |  |
| 06:30 | 107.2031 | +0.00 |  | +0.000 |  |
| 06:31 | 107.2031 | +0.00 |  | +0.000 |  |
| 06:32 | 107.2031 | +0.00 |  | +0.000 |  |
| 06:33 | 107.2031 | +0.00 |  | +0.000 |  |
| 06:34 | 107.2031 | +0.00 |  | +0.000 |  |
| 06:35 | 107.1875 | -1.46 | 1.47 | -0.993 |  |
| 06:36 | 107.1875 | +0.00 |  | +0.000 |  |
| 06:37 | 107.2031 | +1.46 | 1.47 | +0.994 |  |
| 06:38 | 107.2031 | +0.00 |  | +0.000 |  |
| 06:39 | 107.2188 | +1.46 | 1.47 | +0.994 |  |
| 06:40 | 107.1875 | -2.91 | 1.47 | -1.986 | DN |
| 06:41 | 107.2031 | +1.46 | 1.47 | +0.993 |  |
| 06:42 | 107.1875 | -1.46 | 1.47 | -0.993 |  |
| 06:43 | 107.2031 | +1.46 | 1.47 | +0.993 |  |
| 06:44 | 107.1875 | -1.46 | 1.47 | -0.992 |  |
| 06:45 | 107.1719 | -1.46 | 1.47 | -0.993 |  |
| 06:46 | 107.1719 | +0.00 |  | +0.000 |  |
| 06:47 | 107.1875 | +1.46 | 1.47 | +0.993 |  |
| 06:48 | 107.1875 | +0.00 |  | +0.000 |  |
| 06:49 | 107.1719 | -1.46 | 1.47 | -0.993 |  |
| 06:50 | 107.1719 | +0.00 |  | +0.000 |  |
| 06:51 | 107.1719 | +0.00 |  | +0.000 |  |
| 06:52 | 107.1875 | +1.46 | 1.47 | +0.993 |  |
| 06:53 | 107.2031 | +1.46 | 1.47 | +0.993 |  |
| 06:54 | 107.1875 | -1.46 | 1.47 | -0.992 |  |
| 06:55 | 107.2031 | +1.46 | 1.47 | +0.993 |  |
| 06:56 | 107.2031 | +0.00 |  | +0.000 |  |
| 06:57 | 107.1875 | -1.46 | 1.47 | -0.993 |  |
| 06:58 | 107.2031 | +1.46 | 1.47 | +0.993 |  |
| 06:59 | 107.1875 | -1.46 | 1.47 | -0.993 |  |
| 07:00 | 107.2031 | +1.46 | 1.47 | +0.993 |  |
| 07:01 | 107.2031 | +0.00 |  | +0.000 |  |
| 07:02 | 107.1875 | -1.46 | 1.47 | -0.993 |  |
| 07:03 | 107.1875 | +0.00 |  | +0.000 |  |
| 07:04 | 107.1875 | +0.00 |  | +0.000 |  |
| 07:05 | 107.1719 | -1.46 | 1.47 | -0.993 |  |
| 07:06 | 107.1562 | -1.46 | 1.47 | -0.993 |  |
| 07:07 | 107.1562 | +0.00 |  | +0.000 |  |
| 07:08 | 107.1719 | +1.46 | 1.47 | +0.993 |  |
| 07:09 | 107.1562 | -1.46 | 1.47 | -0.993 |  |
| 07:10 | 107.1562 | +0.00 |  | +0.000 |  |
| 07:11 | 107.1562 | +0.00 |  | +0.000 |  |
| 07:12 | 107.1719 | +1.46 | 1.47 | +0.993 |  |
| 07:13 | 107.1719 | +0.00 |  | +0.000 |  |
| 07:14 | 107.1719 | +0.00 |  | +0.000 |  |
| 07:15 | 107.1875 | +1.46 | 1.47 | +0.993 |  |
| 07:16 | 107.1719 | -1.46 | 1.47 | -0.993 |  |
| 07:17 | 107.1719 | +0.00 |  | +0.000 |  |
| 07:18 | 107.1562 | -1.46 | 1.47 | -0.993 |  |
| 07:19 | 107.1719 | +1.46 | 1.47 | +0.993 |  |
| 07:20 | 107.2031 | +2.92 | 1.47 | +1.986 | UP |
| 07:21 | 107.1719 | -2.92 | 1.47 | -1.985 | DN |
| 07:22 | 107.2031 | +2.92 | 1.47 | +1.985 | UP |
| 07:23 | 107.1719 | -2.92 | 1.47 | -1.984 | DN |
| 07:24 | 107.1719 | +0.00 |  | +0.000 |  |
| 07:25 | 107.1719 | +0.00 |  | +0.000 |  |
| 07:26 | 107.1719 | +0.00 |  | +0.000 |  |
| 07:27 | 107.1562 | -1.46 | 1.47 | -0.991 |  |
| 07:28 | 107.1562 | +0.00 |  | +0.000 |  |
| 07:29 | 107.1406 | -1.46 | 1.47 | -0.992 |  |
| 07:30 | 107.1562 | +1.46 | 1.47 | +0.992 |  |
| 07:31 | 107.1406 | -1.46 | 1.47 | -0.991 |  |
| 07:32 | 107.1406 | +0.00 |  | +0.000 |  |
| 07:33 | 107.1406 | +0.00 |  | +0.000 |  |
| 07:34 | 107.1250 | -1.46 | 1.47 | -0.992 |  |
| 07:35 | 107.1250 | +0.00 |  | +0.000 |  |
| 07:36 | 107.1250 | +0.00 |  | +0.000 |  |
| 07:37 | 107.1250 | +0.00 |  | +0.000 |  |
| 07:38 | 107.1406 | +1.46 | 1.47 | +0.992 |  |
| 07:39 | 107.1562 | +1.46 | 1.47 | +0.991 |  |
| 07:40 | 107.1406 | -1.46 | 1.47 | -0.991 |  |
| 07:41 | 107.1562 | +1.46 | 1.47 | +0.991 |  |
| 07:42 | 107.1250 | -2.92 | 1.47 | -1.983 | DN |
| 07:43 | 107.1406 | +1.46 | 1.47 | +0.992 |  |
| 07:44 | 107.1250 | -1.46 | 1.47 | -0.991 |  |
| 07:45 | 107.1250 | +0.00 |  | +0.000 |  |
| 07:46 | 107.1094 | -1.46 | 1.47 | -0.991 |  |
| 07:47 | 107.0938 | -1.46 | 1.47 | -0.991 |  |
| 07:48 | 107.1094 | +1.46 | 1.47 | +0.991 |  |
| 07:49 | 107.1250 | +1.46 | 1.47 | +0.991 |  |
| 07:50 | 107.1094 | -1.46 | 1.47 | -0.991 |  |
| 07:51 | 107.1406 | +2.92 | 1.47 | +1.982 | UP |
| 07:52 | 107.1250 | -1.46 | 1.47 | -0.990 |  |
| 07:53 | 107.1406 | +1.46 | 1.47 | +0.991 |  |
| 07:54 | 107.1250 | -1.46 | 1.47 | -0.990 |  |
| 07:55 | 107.1250 | +0.00 |  | +0.000 |  |
| 07:56 | 107.1250 | +0.00 |  | +0.000 |  |
| 07:57 | 107.1406 | +1.46 | 1.47 | +0.991 |  |
| 07:58 | 107.1250 | -1.46 | 1.47 | -0.990 |  |
| 07:59 | 107.1250 | +0.00 |  | +0.000 |  |
| 08:00 | 107.1094 | -1.46 | 1.47 | -0.990 |  |
| 08:01 | 107.1250 | +1.46 | 1.47 | +0.991 |  |
| 08:02 | 107.1094 | -1.46 | 1.47 | -0.991 |  |
| 08:03 | 107.1250 | +1.46 | 1.47 | +0.991 |  |
| 08:04 | 107.0938 | -2.92 | 1.47 | -1.981 | DN |
| 08:05 | 107.0938 | +0.00 |  | +0.000 |  |
| 08:06 | 107.1094 | +1.46 | 1.47 | +0.991 |  |
| 08:07 | 107.1094 | +0.00 |  | +0.000 |  |
| 08:08 | 107.1094 | +0.00 |  | +0.000 |  |
| 08:09 | 107.1094 | +0.00 |  | +0.000 |  |
| 08:10 | 107.1094 | +0.00 |  | +0.000 |  |
| 08:11 | 107.1250 | +1.46 | 1.47 | +0.991 |  |
| 08:12 | 107.1562 | +2.92 | 1.47 | +1.980 | UP |
| 08:13 | 107.1406 | -1.46 | 1.47 | -0.989 |  |
| 08:14 | 107.1250 | -1.46 | 1.47 | -0.990 |  |
| 08:15 | 107.1406 | +1.46 | 1.47 | +0.991 |  |
| 08:16 | 107.0938 | -4.37 | 1.47 | -2.971 | DN |
| 08:17 | 107.1250 | +2.92 | 1.47 | +1.980 | UP |
| 08:18 | 107.0938 | -2.92 | 1.47 | -1.978 | DN |
| 08:19 | 107.0781 | -1.46 | 1.48 | -0.989 |  |
| 08:20 | 107.0781 | +0.00 |  | +0.000 |  |
| 08:21 | 107.0781 | +0.00 |  | +0.000 |  |
| 08:22 | 107.0938 | +1.46 | 1.48 | +0.989 |  |
| 08:23 | 107.1094 | +1.46 | 1.48 | +0.989 |  |
| 08:24 | 107.0938 | -1.46 | 1.48 | -0.989 |  |
| 08:25 | 107.0938 | +0.00 |  | +0.000 |  |
| 08:26 | 107.1094 | +1.46 | 1.48 | +0.989 |  |
| 08:27 | 107.0938 | -1.46 | 1.47 | -0.991 |  |
| 08:28 | 107.1094 | +1.46 | 1.47 | +0.993 |  |
| 08:29 | 107.1250 | +1.46 | 1.46 | +0.997 |  |
| 08:30 | 106.9375 | -17.50 | 1.46 | -11.961 | DN |
| 08:31 | 106.9062 | -2.92 | 1.49 | -1.966 | DN |
| 08:32 | 106.9062 | +0.00 |  | +0.000 |  |
| 08:33 | 106.9219 | +1.46 | 1.48 | +0.986 |  |
| 08:34 | 107.0000 | +7.31 | 1.48 | +4.931 | UP |
| 08:35 | 107.0312 | +2.92 | 1.48 | +1.967 | UP |
(minutes with no ZN close, or no z, are omitted from the list; a missing close at minute k makes r1 NaN at k and k+1.)

#### ZN 1-minute table, 2026-11-09 01:55-08:35 ET (401 minutes in the window, 383 with a ZN close, 368 with a finite z, 14 UP, 13 DN)
| minute start ET | ZN close | r1 bp | sigma bp | z | cond |
|---|---|---|---|---|---|
| 01:55 | 107.1250 | -1.46 | 1.50 | -0.971 |  |
| 01:56 | 107.1406 | +1.46 | 1.50 | +0.971 |  |
| 01:57 | 107.1250 | -1.46 | 1.50 | -0.971 |  |
| 01:58 | 107.1406 | +1.46 | 1.50 | +0.971 |  |
| 01:59 | 107.1562 | +1.46 | 1.50 | +0.970 |  |
| 02:00 | 107.1875 | +2.92 | 1.50 | +1.940 | UP |
| 02:01 | 107.1719 | -1.46 | 1.51 | -0.968 |  |
| 02:02 | 107.1719 | +0.00 |  | +0.000 |  |
| 02:03 | 107.1719 | +0.00 |  | +0.000 |  |
| 02:04 | 107.1562 | -1.46 | 1.50 | -0.969 |  |
| 02:05 | 107.1562 | +0.00 |  | +0.000 |  |
| 02:06 | 107.1562 | +0.00 |  | +0.000 |  |
| 02:07 | 107.1562 | +0.00 |  | +0.000 |  |
| 02:08 | 107.1719 | +1.46 | 1.50 | +0.971 |  |
| 02:09 | 107.1719 | +0.00 |  | +0.000 |  |
| 02:10 | 107.1562 | -1.46 | 1.50 | -0.971 |  |
| 02:11 | 107.1719 | +1.46 | 1.50 | +0.970 |  |
| 02:12 | 107.1875 | +1.46 | 1.50 | +0.970 |  |
| 02:13 | 107.1875 | +0.00 |  | +0.000 |  |
| 02:14 | 107.1875 | +0.00 |  | +0.000 |  |
| 02:15 | 107.1875 | +0.00 |  | +0.000 |  |
| 02:16 | 107.1875 | +0.00 |  | +0.000 |  |
| 02:17 | 107.2031 | +1.46 | 1.50 | +0.971 |  |
| 02:18 | 107.2188 | +1.46 | 1.50 | +0.971 |  |
| 02:19 | 107.2188 | +0.00 |  | +0.000 |  |
| 02:20 | 107.2031 | -1.46 | 1.50 | -0.970 |  |
| 02:21 | 107.2031 | +0.00 |  | +0.000 |  |
| 02:22 | 107.2031 | +0.00 |  | +0.000 |  |
| 02:23 | 107.2031 | +0.00 |  | +0.000 |  |
| 02:24 | 107.2031 | +0.00 |  | +0.000 |  |
| 02:25 | 107.2031 | +0.00 |  | +0.000 |  |
| 02:26 | 107.2188 | +1.46 | 1.50 | +0.971 |  |
| 02:27 | 107.2188 | +0.00 |  | +0.000 |  |
| 02:28 | 107.2188 | +0.00 |  | +0.000 |  |
| 02:29 | 107.2188 | +0.00 |  | +0.000 |  |
| 02:30 | 107.2188 | +0.00 |  | +0.000 |  |
| 02:31 | 107.2031 | -1.46 | 1.50 | -0.972 |  |
| 02:32 | 107.2188 | +1.46 | 1.50 | +0.972 |  |
| 02:33 | 107.1875 | -2.91 | 1.50 | -1.942 | DN |
| 02:34 | 107.2031 | +1.46 | 1.50 | +0.970 |  |
| 02:35 | 107.2031 | +0.00 |  | +0.000 |  |
| 02:36 | 107.2031 | +0.00 |  | +0.000 |  |
| 02:37 | 107.2031 | +0.00 |  | +0.000 |  |
| 02:38 | 107.2188 | +1.46 | 1.50 | +0.971 |  |
| 02:39 | 107.2031 | -1.46 | 1.50 | -0.971 |  |
| 02:40 | 107.1875 | -1.46 | 1.50 | -0.970 |  |
| 02:41 | 107.1875 | +0.00 |  | +0.000 |  |
| 02:42 | 107.1875 | +0.00 |  | +0.000 |  |
| 02:43 | 107.2031 | +1.46 | 1.50 | +0.974 |  |
| 02:44 | 107.2188 | +1.46 | 1.50 | +0.974 |  |
| 02:45 | 107.2188 | +0.00 |  | +0.000 |  |
| 02:46 | 107.2188 | +0.00 |  | +0.000 |  |
| 02:47 | 107.2188 | +0.00 |  | +0.000 |  |
| 02:48 | 107.2031 | -1.46 | 1.49 | -0.976 |  |
| 02:49 | 107.1875 | -1.46 | 1.49 | -0.976 |  |
| 02:50 | 107.1875 | +0.00 |  | +0.000 |  |
| 02:51 | 107.1875 | +0.00 |  | +0.000 |  |
| 02:52 | 107.1875 | +0.00 |  | +0.000 |  |
| 02:53 | 107.2031 | +1.46 | 1.49 | +0.976 |  |
| 02:54 | 107.2031 | +0.00 |  | +0.000 |  |
| 02:55 | 107.2031 | +0.00 |  | +0.000 |  |
| 02:56 | 107.2031 | +0.00 |  | +0.000 |  |
| 02:57 | 107.1875 | -1.46 | 1.49 | -0.981 |  |
| 02:58 | 107.1875 | +0.00 |  | +0.000 |  |
| 02:59 | 107.1875 | +0.00 |  | +0.000 |  |
| 03:00 | 107.2031 | +1.46 | 1.49 | +0.981 |  |
| 03:01 | 107.2031 | +0.00 |  | +0.000 |  |
| 03:02 | 107.2031 | +0.00 |  | +0.000 |  |
| 03:04 | 107.1875 |  |  |  |  |
| 03:05 | 107.1875 | +0.00 |  | +0.000 |  |
| 03:06 | 107.1875 | +0.00 |  | +0.000 |  |
| 03:07 | 107.1875 | +0.00 |  | +0.000 |  |
| 03:08 | 107.2031 | +1.46 | 1.48 | +0.983 |  |
| 03:09 | 107.1875 | -1.46 | 1.48 | -0.982 |  |
| 03:10 | 107.1875 | +0.00 |  | +0.000 |  |
| 03:11 | 107.1719 | -1.46 | 1.48 | -0.986 |  |
| 03:12 | 107.2031 | +2.92 | 1.48 | +1.975 | UP |
| 03:13 | 107.1875 | -1.46 | 1.48 | -0.985 |  |
| 03:14 | 107.1875 | +0.00 |  | +0.000 |  |
| 03:15 | 107.1875 | +0.00 |  | +0.000 |  |
| 03:16 | 107.1875 | +0.00 |  | +0.000 |  |
| 03:17 | 107.1875 | +0.00 |  | +0.000 |  |
| 03:18 | 107.1875 | +0.00 |  | +0.000 |  |
| 03:19 | 107.1875 | +0.00 |  | +0.000 |  |
| 03:20 | 107.1875 | +0.00 |  | +0.000 |  |
| 03:21 | 107.1875 | +0.00 |  | +0.000 |  |
| 03:23 | 107.1875 |  |  |  |  |
| 03:24 | 107.1875 | +0.00 |  | +0.000 |  |
| 03:25 | 107.1875 | +0.00 |  | +0.000 |  |
| 03:26 | 107.1875 | +0.00 |  | +0.000 |  |
| 03:27 | 107.1719 | -1.46 | 1.48 | -0.987 |  |
| 03:29 | 107.1562 |  |  |  |  |
| 03:30 | 107.1719 | +1.46 | 1.48 | +0.987 |  |
| 03:31 | 107.1719 | +0.00 |  | +0.000 |  |
| 03:32 | 107.1562 | -1.46 | 1.48 | -0.987 |  |
| 03:33 | 107.1719 | +1.46 | 1.48 | +0.987 |  |
| 03:34 | 107.1719 | +0.00 |  | +0.000 |  |
| 03:35 | 107.1719 | +0.00 |  | +0.000 |  |
| 03:36 | 107.1562 | -1.46 | 1.48 | -0.987 |  |
| 03:37 | 107.1406 | -1.46 | 1.48 | -0.987 |  |
| 03:38 | 107.1406 | +0.00 |  | +0.000 |  |
| 03:39 | 107.1562 | +1.46 | 1.48 | +0.986 |  |
| 03:40 | 107.1406 | -1.46 | 1.48 | -0.986 |  |
| 03:41 | 107.1406 | +0.00 |  | +0.000 |  |
| 03:42 | 107.1406 | +0.00 |  | +0.000 |  |
| 03:43 | 107.1250 | -1.46 | 1.47 | -0.990 |  |
| 03:44 | 107.1250 | +0.00 |  | +0.000 |  |
| 03:45 | 107.1094 | -1.46 | 1.47 | -0.990 |  |
| 03:46 | 107.1250 | +1.46 | 1.47 | +0.991 |  |
| 03:47 | 107.1250 | +0.00 |  | +0.000 |  |
| 03:48 | 107.1094 | -1.46 | 1.47 | -0.990 |  |
| 03:49 | 107.1094 | +0.00 |  | +0.000 |  |
| 03:50 | 107.1094 | +0.00 |  | +0.000 |  |
| 03:51 | 107.0938 | -1.46 | 1.47 | -0.990 |  |
| 03:52 | 107.0938 | +0.00 |  | +0.000 |  |
| 03:53 | 107.0781 | -1.46 | 1.47 | -0.991 |  |
| 03:54 | 107.0781 | +0.00 |  | +0.000 |  |
| 03:55 | 107.0781 | +0.00 |  | +0.000 |  |
| 03:56 | 107.0625 | -1.46 | 1.47 | -0.990 |  |
| 03:57 | 107.0625 | +0.00 |  | +0.000 |  |
| 03:58 | 107.0625 | +0.00 |  | +0.000 |  |
| 03:59 | 107.0469 | -1.46 | 1.47 | -0.991 |  |
| 04:00 | 107.0469 | +0.00 |  | +0.000 |  |
| 04:01 | 107.0469 | +0.00 |  | +0.000 |  |
| 04:02 | 107.0469 | +0.00 |  | +0.000 |  |
| 04:03 | 107.0469 | +0.00 |  | +0.000 |  |
| 04:04 | 107.0469 | +0.00 |  | +0.000 |  |
| 04:05 | 107.0625 | +1.46 | 1.47 | +0.990 |  |
| 04:06 | 107.0625 | +0.00 |  | +0.000 |  |
| 04:07 | 107.0781 | +1.46 | 1.47 | +0.990 |  |
| 04:08 | 107.0781 | +0.00 |  | +0.000 |  |
| 04:09 | 107.0938 | +1.46 | 1.47 | +0.990 |  |
| 04:10 | 107.0938 | +0.00 |  | +0.000 |  |
| 04:11 | 107.0938 | +0.00 |  | +0.000 |  |
| 04:12 | 107.0781 | -1.46 | 1.47 | -0.991 |  |
| 04:13 | 107.0938 | +1.46 | 1.47 | +0.990 |  |
| 04:14 | 107.0938 | +0.00 |  | +0.000 |  |
| 04:15 | 107.1094 | +1.46 | 1.47 | +0.991 |  |
| 04:16 | 107.0938 | -1.46 | 1.47 | -0.990 |  |
| 04:17 | 107.0938 | +0.00 |  | +0.000 |  |
| 04:18 | 107.0938 | +0.00 |  | +0.000 |  |
| 04:19 | 107.0938 | +0.00 |  | +0.000 |  |
| 04:20 | 107.0938 | +0.00 |  | +0.000 |  |
| 04:21 | 107.0781 | -1.46 | 1.47 | -0.991 |  |
| 04:22 | 107.0938 | +1.46 | 1.47 | +0.991 |  |
| 04:23 | 107.0938 | +0.00 |  | +0.000 |  |
| 04:24 | 107.0781 | -1.46 | 1.47 | -0.992 |  |
| 04:25 | 107.0938 | +1.46 | 1.47 | +0.991 |  |
| 04:26 | 107.0781 | -1.46 | 1.47 | -0.991 |  |
| 04:27 | 107.0938 | +1.46 | 1.47 | +0.991 |  |
| 04:28 | 107.0781 | -1.46 | 1.47 | -0.991 |  |
| 04:29 | 107.0938 | +1.46 | 1.47 | +0.991 |  |
| 04:30 | 107.0781 | -1.46 | 1.47 | -0.990 |  |
| 04:31 | 107.0781 | +0.00 |  | +0.000 |  |
| 04:32 | 107.0938 | +1.46 | 1.46 | +0.996 |  |
| 04:33 | 107.0781 | -1.46 | 1.47 | -0.996 |  |
| 04:34 | 107.0938 | +1.46 | 1.47 | +0.995 |  |
| 04:35 | 107.0938 | +0.00 |  | +0.000 |  |
| 04:36 | 107.0781 | -1.46 | 1.47 | -0.996 |  |
| 04:37 | 107.0781 | +0.00 |  | +0.000 |  |
| 04:38 | 107.0625 | -1.46 | 1.47 | -0.995 |  |
| 04:39 | 107.0625 | +0.00 |  | +0.000 |  |
| 04:40 | 107.0625 | +0.00 |  | +0.000 |  |
| 04:41 | 107.0625 | +0.00 |  | +0.000 |  |
| 04:42 | 107.0781 | +1.46 | 1.46 | +0.996 |  |
| 04:43 | 107.0781 | +0.00 |  | +0.000 |  |
| 04:44 | 107.0625 | -1.46 | 1.46 | -0.996 |  |
| 04:45 | 107.0781 | +1.46 | 1.46 | +0.996 |  |
| 04:46 | 107.0938 | +1.46 | 1.46 | +0.996 |  |
| 04:47 | 107.0938 | +0.00 |  | +0.000 |  |
| 04:48 | 107.0938 | +0.00 |  | +0.000 |  |
| 04:49 | 107.1094 | +1.46 | 1.47 | +0.996 |  |
| 04:50 | 107.0938 | -1.46 | 1.47 | -0.995 |  |
| 04:51 | 107.0938 | +0.00 |  | +0.000 |  |
| 04:52 | 107.0781 | -1.46 | 1.47 | -0.996 |  |
| 04:53 | 107.0781 | +0.00 |  | +0.000 |  |
| 04:56 | 107.0781 |  |  |  |  |
| 04:57 | 107.0781 | +0.00 |  | +0.000 |  |
| 04:58 | 107.0781 | +0.00 |  | +0.000 |  |
| 04:59 | 107.0781 | +0.00 |  | +0.000 |  |
| 05:00 | 107.0781 | +0.00 |  | +0.000 |  |
| 05:01 | 107.0781 | +0.00 |  | +0.000 |  |
| 05:02 | 107.0625 | -1.46 | 1.46 | -0.998 |  |
| 05:03 | 107.0625 | +0.00 |  | +0.000 |  |
| 05:05 | 107.0781 |  |  |  |  |
| 05:06 | 107.0625 | -1.46 | 1.46 | -0.998 |  |
| 05:07 | 107.0625 | +0.00 |  | +0.000 |  |
| 05:08 | 107.0625 | +0.00 |  | +0.000 |  |
| 05:09 | 107.0469 | -1.46 | 1.46 | -0.998 |  |
| 05:10 | 107.0469 | +0.00 |  | +0.000 |  |
| 05:11 | 107.0625 | +1.46 | 1.46 | +0.997 |  |
| 05:13 | 107.0625 |  |  |  |  |
| 05:14 | 107.0625 | +0.00 |  | +0.000 |  |
| 05:15 | 107.0625 | +0.00 |  | +0.000 |  |
| 05:16 | 107.0625 | +0.00 |  | +0.000 |  |
| 05:17 | 107.0625 | +0.00 |  | +0.000 |  |
| 05:18 | 107.0469 | -1.46 | 1.46 | -1.001 | DN |
| 05:19 | 107.0625 | +1.46 | 1.46 | +1.000 |  |
| 05:20 | 107.0781 | +1.46 | 1.46 | +1.000 |  |
| 05:21 | 107.0625 | -1.46 | 1.46 | -1.000 |  |
| 05:22 | 107.0781 | +1.46 | 1.46 | +1.000 |  |
| 05:24 | 107.0781 |  |  |  |  |
| 05:25 | 107.0781 | +0.00 |  | +0.000 |  |
| 05:27 | 107.0781 |  |  |  |  |
| 05:28 | 107.0469 | -2.92 | 1.46 | -1.998 | DN |
| 05:30 | 107.0625 |  |  |  |  |
| 05:31 | 107.0469 | -1.46 | 1.46 | -0.998 |  |
| 05:32 | 107.0469 | +0.00 |  | +0.000 |  |
| 05:33 | 107.0625 | +1.46 | 1.46 | +0.997 |  |
| 05:34 | 107.0625 | +0.00 |  | +0.000 |  |
| 05:35 | 107.0625 | +0.00 |  | +0.000 |  |
| 05:36 | 107.0469 | -1.46 | 1.46 | -0.998 |  |
| 05:37 | 107.0625 | +1.46 | 1.46 | +0.997 |  |
| 05:38 | 107.0625 | +0.00 |  | +0.000 |  |
| 05:39 | 107.0625 | +0.00 |  | +0.000 |  |
| 05:40 | 107.0625 | +0.00 |  | +0.000 |  |
| 05:41 | 107.0781 | +1.46 | 1.46 | +0.997 |  |
| 05:42 | 107.0781 | +0.00 |  | +0.000 |  |
| 05:43 | 107.0781 | +0.00 |  | +0.000 |  |
| 05:44 | 107.0781 | +0.00 |  | +0.000 |  |
| 05:45 | 107.0781 | +0.00 |  | +0.000 |  |
| 05:47 | 107.0938 |  |  |  |  |
| 05:50 | 107.0938 |  |  |  |  |
| 05:51 | 107.1094 | +1.46 | 1.46 | +0.996 |  |
| 05:52 | 107.1094 | +0.00 |  | +0.000 |  |
| 05:53 | 107.1094 | +0.00 |  | +0.000 |  |
| 05:54 | 107.1094 | +0.00 |  | +0.000 |  |
| 05:55 | 107.0938 | -1.46 | 1.46 | -0.996 |  |
| 05:56 | 107.0938 | +0.00 |  | +0.000 |  |
| 05:57 | 107.1094 | +1.46 | 1.46 | +0.996 |  |
| 05:58 | 107.1094 | +0.00 |  | +0.000 |  |
| 05:59 | 107.1094 | +0.00 |  | +0.000 |  |
| 06:00 | 107.1094 | +0.00 |  | +0.000 |  |
| 06:01 | 107.1094 | +0.00 |  | +0.000 |  |
| 06:02 | 107.1094 | +0.00 |  | +0.000 |  |
| 06:03 | 107.1094 | +0.00 |  | +0.000 |  |
| 06:04 | 107.1094 | +0.00 |  | +0.000 |  |
| 06:05 | 107.1250 | +1.46 | 1.46 | +0.998 |  |
| 06:06 | 107.1094 | -1.46 | 1.46 | -0.997 |  |
| 06:07 | 107.1250 | +1.46 | 1.46 | +0.997 |  |
| 06:08 | 107.1250 | +0.00 |  | +0.000 |  |
| 06:09 | 107.1094 | -1.46 | 1.46 | -0.996 |  |
| 06:10 | 107.1250 | +1.46 | 1.46 | +0.996 |  |
| 06:11 | 107.1562 | +2.92 | 1.47 | +1.991 | UP |
| 06:12 | 107.1562 | +0.00 |  | +0.000 |  |
| 06:13 | 107.1562 | +0.00 |  | +0.000 |  |
| 06:14 | 107.1562 | +0.00 |  | +0.000 |  |
| 06:15 | 107.1406 | -1.46 | 1.47 | -0.994 |  |
| 06:16 | 107.1719 | +2.92 | 1.47 | +1.989 | UP |
| 06:17 | 107.2031 | +2.92 | 1.47 | +1.985 | UP |
| 06:18 | 107.2031 | +0.00 |  | +0.000 |  |
| 06:19 | 107.1875 | -1.46 | 1.47 | -0.991 |  |
| 06:20 | 107.1875 | +0.00 |  | +0.000 |  |
| 06:21 | 107.2031 | +1.46 | 1.47 | +0.991 |  |
| 06:22 | 107.1719 | -2.92 | 1.47 | -1.982 | DN |
| 06:23 | 107.1719 | +0.00 |  | +0.000 |  |
| 06:24 | 107.1719 | +0.00 |  | +0.000 |  |
| 06:25 | 107.1562 | -1.46 | 1.47 | -0.990 |  |
| 06:26 | 107.1719 | +1.46 | 1.47 | +0.990 |  |
| 06:27 | 107.1562 | -1.46 | 1.47 | -0.990 |  |
| 06:28 | 107.1562 | +0.00 |  | +0.000 |  |
| 06:29 | 107.1562 | +0.00 |  | +0.000 |  |
| 06:30 | 107.1406 | -1.46 | 1.47 | -0.990 |  |
| 06:31 | 107.1250 | -1.46 | 1.47 | -0.990 |  |
| 06:32 | 107.1250 | +0.00 |  | +0.000 |  |
| 06:33 | 107.1250 | +0.00 |  | +0.000 |  |
| 06:34 | 107.1250 | +0.00 |  | +0.000 |  |
| 06:35 | 107.1406 | +1.46 | 1.47 | +0.990 |  |
| 06:36 | 107.1406 | +0.00 |  | +0.000 |  |
| 06:37 | 107.1250 | -1.46 | 1.47 | -0.990 |  |
| 06:38 | 107.1406 | +1.46 | 1.47 | +0.990 |  |
| 06:39 | 107.1406 | +0.00 |  | +0.000 |  |
| 06:42 | 107.1562 |  |  |  |  |
| 06:43 | 107.1406 | -1.46 | 1.47 | -0.990 |  |
| 06:44 | 107.1562 | +1.46 | 1.47 | +0.990 |  |
| 06:45 | 107.1719 | +1.46 | 1.47 | +0.990 |  |
| 06:46 | 107.1562 | -1.46 | 1.47 | -0.990 |  |
| 06:47 | 107.1562 | +0.00 |  | +0.000 |  |
| 06:48 | 107.1562 | +0.00 |  | +0.000 |  |
| 06:49 | 107.1562 | +0.00 |  | +0.000 |  |
| 06:50 | 107.1562 | +0.00 |  | +0.000 |  |
| 06:51 | 107.1562 | +0.00 |  | +0.000 |  |
| 06:52 | 107.1562 | +0.00 |  | +0.000 |  |
| 06:53 | 107.1562 | +0.00 |  | +0.000 |  |
| 06:54 | 107.1406 | -1.46 | 1.47 | -0.992 |  |
| 06:55 | 107.1406 | +0.00 |  | +0.000 |  |
| 06:57 | 107.1406 |  |  |  |  |
| 06:58 | 107.1406 | +0.00 |  | +0.000 |  |
| 06:59 | 107.1094 | -2.92 | 1.47 | -1.984 | DN |
| 07:00 | 107.0938 | -1.46 | 1.47 | -0.991 |  |
| 07:01 | 107.0938 | +0.00 |  | +0.000 |  |
| 07:03 | 107.1094 |  |  |  |  |
| 07:04 | 107.1250 | +1.46 | 1.47 | +0.991 |  |
| 07:05 | 107.1250 | +0.00 |  | +0.000 |  |
| 07:06 | 107.1250 | +0.00 |  | +0.000 |  |
| 07:07 | 107.1094 | -1.46 | 1.47 | -0.991 |  |
| 07:08 | 107.0938 | -1.46 | 1.47 | -0.991 |  |
| 07:09 | 107.1094 | +1.46 | 1.47 | +0.991 |  |
| 07:10 | 107.0938 | -1.46 | 1.47 | -0.991 |  |
| 07:11 | 107.0938 | +0.00 |  | +0.000 |  |
| 07:12 | 107.0938 | +0.00 |  | +0.000 |  |
| 07:13 | 107.0938 | +0.00 |  | +0.000 |  |
| 07:14 | 107.1094 | +1.46 | 1.47 | +0.991 |  |
| 07:15 | 107.0938 | -1.46 | 1.47 | -0.990 |  |
| 07:16 | 107.0781 | -1.46 | 1.47 | -0.991 |  |
| 07:17 | 107.0938 | +1.46 | 1.47 | +0.991 |  |
| 07:18 | 107.1094 | +1.46 | 1.47 | +0.990 |  |
| 07:19 | 107.0938 | -1.46 | 1.47 | -0.990 |  |
| 07:20 | 107.0938 | +0.00 |  | +0.000 |  |
| 07:22 | 107.0938 |  |  |  |  |
| 07:23 | 107.0938 | +0.00 |  | +0.000 |  |
| 07:24 | 107.0938 | +0.00 |  | +0.000 |  |
| 07:25 | 107.0938 | +0.00 |  | +0.000 |  |
| 07:26 | 107.1094 | +1.46 | 1.47 | +0.996 |  |
| 07:27 | 107.1094 | +0.00 |  | +0.000 |  |
| 07:28 | 107.0938 | -1.46 | 1.47 | -0.995 |  |
| 07:29 | 107.1094 | +1.46 | 1.47 | +0.995 |  |
| 07:30 | 107.0938 | -1.46 | 1.47 | -0.995 |  |
| 07:31 | 107.0938 | +0.00 |  | +0.000 |  |
| 07:32 | 107.0625 | -2.92 | 1.47 | -1.992 | DN |
| 07:33 | 107.0469 | -1.46 | 1.47 | -0.995 |  |
| 07:34 | 107.0312 | -1.46 | 1.47 | -0.994 |  |
| 07:35 | 107.0156 | -1.46 | 1.47 | -0.994 |  |
| 07:36 | 107.0156 | +0.00 |  | +0.000 |  |
| 07:37 | 107.0312 | +1.46 | 1.47 | +0.994 |  |
| 07:38 | 107.0312 | +0.00 |  | +0.000 |  |
| 07:39 | 107.0469 | +1.46 | 1.47 | +0.994 |  |
| 07:40 | 107.0156 | -2.92 | 1.47 | -1.988 | DN |
| 07:41 | 107.0312 | +1.46 | 1.47 | +0.993 |  |
| 07:42 | 107.0469 | +1.46 | 1.47 | +0.993 |  |
| 07:43 | 107.0469 | +0.00 |  | +0.000 |  |
| 07:44 | 107.0469 | +0.00 |  | +0.000 |  |
| 07:45 | 107.0469 | +0.00 |  | +0.000 |  |
| 07:46 | 107.0312 | -1.46 | 1.47 | -0.995 |  |
| 07:47 | 107.0312 | +0.00 |  | +0.000 |  |
| 07:48 | 107.0469 | +1.46 | 1.47 | +0.995 |  |
| 07:49 | 107.0938 | +4.38 | 1.47 | +2.985 | UP |
| 07:50 | 107.0938 | +0.00 |  | +0.000 |  |
| 07:51 | 107.0625 | -2.92 | 1.47 | -1.984 | DN |
| 07:52 | 107.0938 | +2.92 | 1.47 | +1.985 | UP |
| 07:53 | 107.0625 | -2.92 | 1.47 | -1.981 | DN |
| 07:54 | 107.0625 | +0.00 |  | +0.000 |  |
| 07:55 | 107.0469 | -1.46 | 1.47 | -0.990 |  |
| 07:56 | 107.0625 | +1.46 | 1.47 | +0.990 |  |
| 07:57 | 107.0625 | +0.00 |  | +0.000 |  |
| 07:58 | 107.1094 | +4.38 | 1.47 | +2.970 | UP |
| 07:59 | 107.1094 | +0.00 |  | +0.000 |  |
| 08:00 | 107.1562 | +4.38 | 1.48 | +2.959 | UP |
| 08:01 | 107.1406 | -1.46 | 1.48 | -0.983 |  |
| 08:02 | 107.1562 | +1.46 | 1.48 | +0.983 |  |
| 08:03 | 107.1562 | +0.00 |  | +0.000 |  |
| 08:04 | 107.1875 | +2.92 | 1.48 | +1.966 | UP |
| 08:05 | 107.1719 | -1.46 | 1.48 | -0.983 |  |
| 08:06 | 107.1719 | +0.00 |  | +0.000 |  |
| 08:07 | 107.1562 | -1.46 | 1.48 | -0.983 |  |
| 08:08 | 107.1406 | -1.46 | 1.48 | -0.983 |  |
| 08:09 | 107.1250 | -1.46 | 1.48 | -0.983 |  |
| 08:10 | 107.1406 | +1.46 | 1.48 | +0.983 |  |
| 08:11 | 107.1406 | +0.00 |  | +0.000 |  |
| 08:12 | 107.1875 | +4.37 | 1.48 | +2.946 | UP |
| 08:13 | 107.1719 | -1.46 | 1.49 | -0.980 |  |
| 08:14 | 107.1875 | +1.46 | 1.49 | +0.980 |  |
| 08:15 | 107.2031 | +1.46 | 1.49 | +0.980 |  |
| 08:16 | 107.2031 | +0.00 |  | +0.000 |  |
| 08:17 | 107.2031 | +0.00 |  | +0.000 |  |
| 08:18 | 107.2031 | +0.00 |  | +0.000 |  |
| 08:19 | 107.2188 | +1.46 | 1.48 | +0.986 |  |
| 08:20 | 107.2344 | +1.46 | 1.48 | +0.986 |  |
| 08:21 | 107.1875 | -4.37 | 1.48 | -2.957 | DN |
| 08:22 | 107.2188 | +2.92 | 1.48 | +1.965 | UP |
| 08:23 | 107.2031 | -1.46 | 1.49 | -0.981 |  |
| 08:24 | 107.2031 | +0.00 |  | +0.000 |  |
| 08:25 | 107.1875 | -1.46 | 1.48 | -0.981 |  |
| 08:26 | 107.1719 | -1.46 | 1.49 | -0.981 |  |
| 08:27 | 107.1875 | +1.46 | 1.49 | +0.981 |  |
| 08:28 | 107.1875 | +0.00 |  | +0.000 |  |
| 08:29 | 107.1719 | -1.46 | 1.48 | -0.982 |  |
| 08:30 | 107.1719 | +0.00 |  | +0.000 |  |
| 08:31 | 107.2031 | +2.92 | 1.40 | +2.083 | UP |
| 08:32 | 107.1875 | -1.46 | 1.40 | -1.041 | DN |
| 08:33 | 107.2188 | +2.92 | 1.40 | +2.082 | UP |
| 08:34 | 107.2031 | -1.46 | 1.40 | -1.039 | DN |
| 08:35 | 107.1719 | -2.92 | 1.39 | -2.101 | DN |
(minutes with no ZN close, or no z, are omitted from the list; a missing close at minute k makes r1 NaN at k and k+1.)

#### ZN 1-minute table, 2026-11-10 01:55-08:35 ET (401 minutes in the window, 65 with a ZN close, 65 with a finite z, 12 UP, 12 DN)
| minute start ET | ZN close | r1 bp | sigma bp | z | cond |
|---|---|---|---|---|---|
| 01:55 | 107.0312 | -1.46 | 1.19 | -1.228 | DN |
| 01:56 | 107.0312 | +0.00 |  | +0.000 |  |
| 01:57 | 107.0469 | +1.46 | 1.19 | +1.229 | UP |
| 01:58 | 107.0469 | +0.00 |  | +0.000 |  |
| 01:59 | 107.0312 | -1.46 | 1.19 | -1.229 | DN |
| 02:00 | 107.0469 | +1.46 | 1.19 | +1.229 | UP |
| 02:01 | 107.0625 | +1.46 | 1.19 | +1.228 | UP |
| 02:02 | 107.0469 | -1.46 | 1.19 | -1.228 | DN |
| 02:03 | 107.0469 | +0.00 |  | +0.000 |  |
| 02:04 | 107.0469 | +0.00 |  | +0.000 |  |
| 02:05 | 107.0469 | +0.00 |  | +0.000 |  |
| 02:06 | 107.0469 | +0.00 |  | +0.000 |  |
| 02:07 | 107.0469 | +0.00 |  | +0.000 |  |
| 02:08 | 107.0312 | -1.46 | 1.19 | -1.230 | DN |
| 02:09 | 107.0312 | +0.00 |  | +0.000 |  |
| 02:10 | 107.0469 | +1.46 | 1.19 | +1.231 | UP |
| 02:11 | 107.0469 | +0.00 |  | +0.000 |  |
| 02:12 | 107.0469 | +0.00 |  | +0.000 |  |
| 02:13 | 107.0312 | -1.46 | 1.19 | -1.231 | DN |
| 02:14 | 107.0312 | +0.00 |  | +0.000 |  |
| 02:15 | 107.0312 | +0.00 |  | +0.000 |  |
| 02:16 | 107.0312 | +0.00 |  | +0.000 |  |
| 02:17 | 107.0312 | +0.00 |  | +0.000 |  |
| 02:18 | 107.0312 | +0.00 |  | +0.000 |  |
| 02:19 | 107.0469 | +1.46 | 1.18 | +1.233 | UP |
| 02:20 | 107.0469 | +0.00 |  | +0.000 |  |
| 02:21 | 107.0469 | +0.00 |  | +0.000 |  |
| 02:22 | 107.0312 | -1.46 | 1.18 | -1.233 | DN |
| 02:23 | 107.0312 | +0.00 |  | +0.000 |  |
| 02:24 | 107.0312 | +0.00 |  | +0.000 |  |
| 02:25 | 107.0312 | +0.00 |  | +0.000 |  |
| 02:26 | 107.0312 | +0.00 |  | +0.000 |  |
| 02:27 | 107.0156 | -1.46 | 1.18 | -1.234 | DN |
| 02:28 | 107.0312 | +1.46 | 1.18 | +1.235 | UP |
| 02:29 | 107.0312 | +0.00 |  | +0.000 |  |
| 02:30 | 107.0469 | +1.46 | 1.18 | +1.235 | UP |
| 02:31 | 107.0312 | -1.46 | 1.18 | -1.234 | DN |
| 02:32 | 107.0312 | +0.00 |  | +0.000 |  |
| 02:33 | 107.0469 | +1.46 | 1.18 | +1.235 | UP |
| 02:34 | 107.0469 | +0.00 |  | +0.000 |  |
| 02:35 | 107.0469 | +0.00 |  | +0.000 |  |
| 02:36 | 107.0469 | +0.00 |  | +0.000 |  |
| 02:37 | 107.0469 | +0.00 |  | +0.000 |  |
| 02:38 | 107.0469 | +0.00 |  | +0.000 |  |
| 02:39 | 107.0625 | +1.46 | 1.18 | +1.235 | UP |
| 02:40 | 107.0625 | +0.00 |  | +0.000 |  |
| 02:41 | 107.0781 | +1.46 | 1.18 | +1.236 | UP |
| 02:42 | 107.0625 | -1.46 | 1.18 | -1.235 | DN |
| 02:43 | 107.0625 | +0.00 |  | +0.000 |  |
| 02:44 | 107.0625 | +0.00 |  | +0.000 |  |
| 02:45 | 107.0625 | +0.00 |  | +0.000 |  |
| 02:46 | 107.0781 | +1.46 | 1.18 | +1.236 | UP |
| 02:47 | 107.0781 | +0.00 |  | +0.000 |  |
| 02:48 | 107.0625 | -1.46 | 1.18 | -1.236 | DN |
| 02:49 | 107.0625 | +0.00 |  | +0.000 |  |
| 02:50 | 107.0625 | +0.00 |  | +0.000 |  |
| 02:51 | 107.0781 | +1.46 | 1.18 | +1.237 | UP |
| 02:52 | 107.0781 | +0.00 |  | +0.000 |  |
| 02:53 | 107.0625 | -1.46 | 1.18 | -1.237 | DN |
| 02:54 | 107.0625 | +0.00 |  | +0.000 |  |
| 02:55 | 107.0625 | +0.00 |  | +0.000 |  |
| 02:56 | 107.0625 | +0.00 |  | +0.000 |  |
| 02:57 | 107.0625 | +0.00 |  | +0.000 |  |
| 02:58 | 107.0469 | -1.46 | 1.18 | -1.239 | DN |
| 02:59 | 107.0469 | +0.00 |  | +0.000 |  |
(minutes with no ZN close, or no z, are omitted from the list; a missing close at minute k makes r1 NaN at k and k+1.)
