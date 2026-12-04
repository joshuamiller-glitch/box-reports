# EX_V102_NEW (EX-FIT, 4 Dec 2026): new trigger families (1-minute screen, KO-first), NYC17 event reconciliation, '?' L2 flags
v102 = +4,357k / DD 24.4k / ww -15.9k / wd -23.6k.

## 1. New families built as new cells (not in the registry): construction
Data: 1-minute NQ table (tables/NQ/1min, trade-price OHLC of the front contract per trading day, bar stamp read as the bar end; 2023-04..2026-10). Signals on the closed 1-minute bar, entry at the next bar's first print + 0.5 pt, stop-first when both levels sit in one bar, flat at 12:00 ET (NY AM) / 02:00 ET (Asia, no entry in the first 15 min), one position per cell, fee 4.84, 1 lot ($20 per point). Bracket scale = trailing 20-day median RTH range (about the prior-day range scale), stop a x scale with a in {0.05, 0.1, 0.2}, target r x stop with r in {0.5, 1, 2}.
Families (27 signal definitions x 9 brackets = 243 cells; 53 had a positive 3-year total): NY opening-range failed breakout (15 / 30 min), NY prior-day high / low sweep-and-reclaim (e = 0 and 0.03 x scale), NY overnight-range sweep-and-reclaim, NY VWAP-band fade (z 2 / 2.5 / 3 with a turn bar), NY time-of-day drift (10:00 / 10:30 / 11:00 move from the open >= 0.2 / 0.4 x scale, fade and follow); Asia opening-range failed breakout (30 / 60 min), Asia VWAP-band fade (z 2 / 2.5 / 3), Asia prior-day high / low sweep.
Knock-out first (own linear series, H0 = 05-01..10-30, H1 > 0, H2 > 0, H1, H2 >= 60% of H0): 3 of the 53 cells pass (NY_VW3 a0.1 r2: +2.7 / +3.6 / +2.3 / -0.3 / +2.1k; NY_ON a0.2 r1: +7.6 / +11.3 / +4.8 / -9.8 / -10.2k; NY_TOD630 0.4 fade a0.1 r0.5: +1.8 / +2.9 / +1.7 / +4.5 / -5.8k). NONE earns in all five half-years at >= 60% of H0, and none lowers v102 DD in the linear screen.

## 2. The best 10 as exact rows on v102 (TL3_EXF_R367_ADD_NEW*, 370 rows) + MX23 (R364)
| row | income | DD | ww | wd | held-out | luck | WF | own H0..H4 | KO |
|---|---|---|---|---|---|---|---|---|---|
| NEW01 NY VWAP-band fade z3, a0.1 r2 | +19.6k (100.4%) | 24.4k | -15.9k | -23.6k | 10/8 | 6 | 54/65/92 | +2.9 / +3.6 / +3.5 / +1.5 / +2.6 | PASS |
| NEW02 NY overnight sweep-reclaim a0.2 r1 | +32.8k (100.8%) | 24.4k | -18.9k | -23.6k | 6/4 | 28 | 49/62/77 | +5.7 / +14.2 / +8.6 / -1.9 / -5.1 | PASS |
| NEW03 NY drift 10:30 fade a0.1 r0.5 | +11.7k (100.3%) | 24.4k | -15.9k | -23.6k | 10/9 | 16 | 55/42/46 | +3.2 / +3.6 / +3.8 / +3.5 / -0.8 | PASS |
| NEW04 Asia prior-day H/L sweep a0.2 r1 | +33.7k (100.8%) | 24.4k | -15.8k | -22.6k | 8/7 | 21 | 57/42/46 | +0.4 / +11.5 / +6.3 / +9.4 / +5.6 | PASS (H0 small) |
| NEW07 NY overnight sweep a0.2 r0.5 | +43.6k (101.0%) | 24.4k | -17.8k | -23.6k | 9/6 | 26 | 67/69/92 | +12.3 / +20.5 / +3.5 / -2.3 / +1.1 | FAIL |
| NEW06 NY drift 11:00 follow a0.2 r2 | +36.9k | 24.4k | -15.7k | -23.6k | 8/8 | 26 | 40/50/62 | +37.9 / +7.7 / +0.2 / -6.2 / -3.1 | FAIL |
| NEW09 Asia sweep a0.2 r0.5 | +26.8k | 24.4k | -15.8k | -23.1k | 8/6 | 21 | 63/42/46 | +8.5 / +5.7 / +4.2 / +6.5 / +2.3 | FAIL |
| NEW05 / NEW10 / NEW08 NY drift follow | +12..+21k | 24.7-25.9k | | | 1-4 | 8-15 | 24-40 | mixed | FAIL |
| MX23 x1 (no-L2 N flag) | +78.9k (101.8%) | 29.9k | -17.5k | -22.4k | 5/4 | 2 | 51/19/15 | +7.8 / +11.4 / +19.9 / +9.5 / +9.5 | PASS |
RESULT: no new cell lowers whole-book DD (24.42k unchanged in 9 of 10 rows: the adds earn too little to move the deepest windows, the Jan 2025 / Jun 2024 / May 2025 windows). The held-out / luck / WF gates fail in every row except the near-zero-DD ones. The simple mean-reversion / sweep / drift families do not provide the diversifier; the pool without an L2 token on v102 is exhausted for DD.

## 3. NYC17: the 111 differing events by cause (stored HF_NYC17 vs rebuilt tape estimator, same code path, same L2 table; list: EX_V102_NYC17_diff_events.csv)
Stored 1,172 events, rebuilt 1,184 trades, common 1,040 (by signal second); stored-only 132, rebuilt-only 144. ALL differences are in the months 2025-11 .. 2026-05 (19 + 19 + 27 + 22 + 23 + 16 + 18 rebuilt-only, 16 + 13 + 37 + 18 + 17 + 20 + 11 stored-only); before 2025-11 the two files are identical.
Stored-only (132): 73 no base signal within 5 s in the rebuilt bars (the volume-run bars differ there); 47 the signal exists 1-5 s away (bar boundary shift); 10 a filter blocks in the rebuilt run (B_supertrend 7, B_hma_turn 2, vwap 1); 2 all pass but not traded (one-position / cooldown); 0 from L2 sign 0 or stale state.
Rebuilt-only (144): 70 a stored position is open at that time (a one-position conflict created by a shifted earlier trade); 60 no stored signal and no open stored position (the stored build did not pass the signal); 14 a stored event 1-5 s away (bar boundary).
Cause in one line: the volume-run bars (vrb_400) of the stored build and of the current stored row differ from 2025-11 onward (bar boundaries move or disappear), and a run bar is path-dependent, so one different print changes every later boundary; no L2-sign-0 or stale-state cause. Which matches a live-style build: neither can be asserted from files: a live build from live prints would reproduce the bar of the FEED, so the rebuilt row (current stored bars) is the more recent construction but the live-style bars are a third, untested construction. Read: the edge is construction-sensitive: with the stored events it passes the knock-out, with the rebuilt events H1 collapses to +2.1k and the knock-out and WF fail.

## 4. '?' L2 flags
34 cells (V2K*, NMU*, PVA*, LNJ*, LNI07, XS12/18, V2_pnf_7_1, V2L2_vol_2600_13, NYB3_dol_350, NYT*, FD_*_L6, V3B16d15): their definitions are not in any registry CSV or page on disk (searched session_proc, autopilot, code); EX-GATE has them in the gate roots and was asked to resolve them (message sent; update will be in EX_FIT_KO92_cells_L2.csv). Until then they stay 'not confirmed no-L2'.
