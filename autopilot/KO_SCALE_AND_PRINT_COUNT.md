# KO_SCALE_AND_PRINT_COUNT: stats_day rng rule, s_rng vs the live 5.0927, line-store check, print-count conventions (EX-PACKS, answers to DIRECTIVE_20261201_0358Z items 1-3; research only, no addresses)

## A. The stored range scale (items 2 and 3 of the order)
Rule as coded (code/th_bars/stats.py, rebuilt and verified 2026-12-01 against the stored table for every date 20260915..20261113 and for the 60 reference dates 20230403..20230623: identical to the cent):
- Trade store: one parquet per UTC calendar day (file YYYYMMDD holds every print with 00:00:00.000 <= UTC time < 24:00:00; the 11-13 file stops 21:59:59 UTC, the data cap; there are no files for 11-02..11-04 and no Saturday file). A trading date td = ET date + 6 h (18:00 ET the evening before to 17:00 ET), so each td is split across TWO files: the part before 00:00 UTC (18:00/19:00 ET to 19:00/20:00 ET, EST/EDT) and the rest.
- Per (td, contract id): piece range = (max px - min px) over the prints of that td in ONE file, in TICKS; stored rng(td) = max over all (file, contract) pieces / 4.0 = POINTS. On these dates only one contract (the Dec-26 NQ, front) traded; when two contracts trade the larger piece wins, whichever contract it is (no front-month test).
- So stored rng is the range of the LARGER UTC-file piece, which is the post-00:00 UTC piece in practice, i.e. it ignores the first 1-2 hours of the Asia session. It is therefore <= the full trading-date range (equal on 6 of the 10 dates below, 0.76 at worst).
- s_rng(td) = median of stored rng over the 20 stats_day rows BEFORE td (rows with value > 0; needs >= 5 such rows else the constant) / R0, R0 = median of the first 60 stats_day rows (td 20230403..20230623) = 191.5 pts (the same 191.5 under the full-range rule). Brick/leg ticks = max(2, round(10 * s_rng)).
- Reproducing from NinjaTrader: take the NQ front contract's daily high-low in points for each trading date (NT daily bar on the US index futures template 18:00-17:00 ET = the FULL column below, not the stored column), take the median of the previous 20 loaded days, divide by 191.5. The stored scale used the smaller stored column, so an NT-based s_rng is up to ~8% larger on these dates (table below); to reproduce OUR numbers exactly use the piece rule.

stored vs full range, td 20261028..20261113 (points):
```
td | stored stats_day.rng (pts) | rng of the LARGER UTC-file piece (same number, recomputed) | full trading-date range, same contract (pts) | stored / full
20261028 | 503.75 | 503.75 | 503.75 | 1.000
20261029 | 657.50 | 657.50 | 683.25 | 0.962
20261030 | 898.25 | 898.25 | 947.25 | 0.948
20261105 | 788.00 | 788.00 | 788.00 | 1.000
20261106 | 803.75 | 803.75 | 1058.50 | 0.759
20261109 | 1378.00 | 1378.00 | 1378.00 | 1.000
20261110 | 593.00 | 593.00 | 593.00 | 1.000
20261111 | 779.00 | 779.00 | 849.25 | 0.917
20261112 | 638.50 | 638.50 | 638.50 | 1.000
20261113 | 897.75 | 897.75 | 912.50 | 0.984
```
s_rng for the dates the packs use (median of the 20 prior rows / 191.5): stored rule 11-11 3.0477, 11-12 3.0973, 11-13 3.2161 (brick 30, 31, 32 ticks as in the stored bars); full-range rule 3.0973, 3.3329, 3.4510 (brick 31, 33, 35). Dates 11-05..11-10: stored rule 2.651, 2.766, 2.930, 3.048; full rule 2.766, 2.930, 3.048, 3.309.

Versus the live 5.0927 on 30 Nov: 5.0927 x 191.5 = 975 pts as the median daily range of the 20 loaded days. On identical dates (the 20 stats_day rows to 11-13) the median is 616 (stored rule) or 661 (full rule), s_rng 3.22 / 3.45; the largest daily range in the last 20 is 1378 and only 2 of the 20 exceed 975 under the full rule. The difference therefore cannot come from the piece rule (at most 8%); a live median of 975 needs at least 10 of its 20 days above 975, so most of the days after the data cap (11-16..11-30, which this store does not have: no NQ trade file after 20261113) must have ranges above 975, OR the NinjaTrader daily high-low is on a different basis (units, session template, a different contract). To settle it on identical dates the relay should print the NT daily high-low for 11-05, 11-06, 11-09..11-13 and compare with the 'full' column (788.00, 1058.50, 1378.00, 593.00, 849.25, 638.50, 912.50): equal = same basis (the 5.09 is then the later dates, as the volatility rose); about 1.6x larger = a basis mismatch to fix before porting. Not confirmable from here. No s_rng can be given for dates after the cap: the daily top-up of the trade store has not resumed (last file 20261113).

## B. Is the 1-minute line store VWAP +-1/+-2 sd (18:00 ET anchor) what the live Asia PNF book reads? (item 3)
Same store, same anchor, same read time, but not the same lines. Book L9c2622b0 (AS-PNF = AS-VWAPBRK, pnf_7) is trig_levels_vwap break n 3, k 0.5, plain u = 5 pt with LINES = VWAP0__V, RVWAP0__V, LVWAP0__V, YVWAP__V, AVPDH__V, AVPDL__V, WVWAP__V, MVWAP__V (code/th_grid/triggers_d/lv_vwap.py): it reads the VWAP MEAN (VWAP0, anchored 18:00 ET of the trading date) and not the +-sd lines. KO_PACK_1's trigger (levels_vwap_bands) reads VWAP1__U/D and VWAP2__U/D from the same fd_levels.py build: same call vwap_anchored(st_day) (typical price (h+l+c)/3 x 1-minute volume, cumulative from 18:00 ET, value at minute i uses minutes < i, valid from 18:30 ET with cumulative volume > 2000; sd = sqrt(max(sum(tp^2 v)/sum v - vwap^2, 0)), band = vwap +- k sd), and the same read rule (fd_common.decision_s: T0 = previous bar's known time in whole seconds; line index = last minute start <= T0, stale limit 120 s). So the live store for the PNF book already holds VWAP0 and the same vw / sg arrays; the relay adds sd = sqrt(max(E[tp^2] - vw^2, 0)) of the same cumulative sums, nothing else. One detail: the lines are computed on back-adjusted minute prices and converted to raw at minute i (raw = adj - off[i]); inside one trading date without a roll that equals the raw computation.

## C. Print-count conventions and tick_300 portability (item 1 of the order)
Counts per trading date (my own run over the trade store; (b) differs from the stored runstats n by 1 per date at most, except the tape-hole days):
```
td | (a) MBO T records | (b) run-merged prints (D8 rule: same price+side consecutive, no time condition; mine / stored runstats n) | (c) T records merged on same timestamp+price+side | a/b | a/c
20261105 | 431,538 | 380,890 / 380,890 | 429,216 | 1.133 | 1.005
20261106 | 674,582 | 591,716 / 591,716 | 669,385 | 1.140 | 1.008
20261109 | 597,859 | 510,973 / 510,973 | 591,084 | 1.170 | 1.011
20261110 | 530,480 | 463,946 / 463,946 | 524,467 | 1.143 | 1.011
20261111 | 470,866 | 396,937 / 396,937 | 464,506 | 1.186 | 1.014
20261112 | 549,781 | 479,336 / 479,336 | 543,186 | 1.147 | 1.012
20261113 | 628,079 | 548,215 / 548,215 | 621,690 | 1.146 | 1.010
```
Calibration against the NT8/CQG file (window 2026-11-09 23:00Z .. 11-10 17:00Z, the only NT8 tick file we hold): NT8 raw records 436,082 (summed size 468,236 = ours exactly); our T records in the same window 369,671 (a), run-merged 325,885 (b), same-ts+px+side merged 365,581 (c). The NT8 file run-merged with the D8 rule (side = last vs bid/ask, same price + side, session breaks 02:00/08:30/09:30 ET) gives 325,883 = our (b) to within 2. So: (b) is the convention in which NT8 and our tape agree; NT8 RAW ticks are 1.180 x our T records (a) and 1.338 x (b) in that window (CQG sends more records than our MBO T records), and none of (a), (b), (c) equals the NT8 raw count. The relay's own NinjaTrader raw tick count for 11-05..11-13 decides which of these the chart sees; the ratio raw/(a) in the window is 1.18, raw/(b) 1.34.
The ratio a/b is NOT constant: 1.43 (2023), 1.35 (2024), 1.28 (2025), 1.22 (2026), 1.13-1.19 on 11-05..11-13 (more same-price same-side runs when the book was thinner); a/c is 1.02-1.03. A threshold rescaled by a fixed ratio therefore gives different bar lengths in different years.

Test (tape estimator = the code path that reproduced the exact table's tape numbers to the dollar; same cell, same filters, same bracket; bars rebuilt by code/hf/ko_conv_build.py with the causal _CANC stamp; exact-engine runs not made, see below):
```
row (tick_300, cell c_t12_s60_cd1, tape estimator, 1 lot, fee in) | P0 net/DD/trades | P1 | P2 | P3 | P4
orig: T records, N=300 x s_ntr (stored row) | 15,103 / 5,182 / 327 | 14,325 / 5,571 / 282 | 12,299 / 4,728 / 228 | 15,925 / 3,324 / 235 | 5,231 / 4,552 / 190
b0: run-merged, D8 _CANC row as stored (N=300 merged prints, own R0 252,998; 798k bars) | -4,122 / 10,412 / 327 | 5,579 / 7,420 / 288 | 905 / 5,318 / 213 | 11,440 / 7,449 / 214 | 3,896 / 6,290 / 181
b1: run-merged, threshold rescaled to equal duration (300 x med20_b / R0_a) | 5,975 / 9,319 / 385 | -1,617 / 9,193 / 300 | 10,123 / 7,450 / 252 | 20,626 / 4,349 / 237 | -2,973 / 11,752 / 198
c1: same-ts+px+side merged, threshold rescaled (300 x med20_c / R0_a) | 3,600 / 10,414 / 328 | 10,006 / 5,004 / 281 | -634 / 7,851 / 227 | 15,558 / 3,181 / 229 | -2,938 / 11,405 / 194
c0: same-ts+px+side merged, own R0 (362,748) | -3,061 / 7,725 / 313 | 2,190 / 7,605 / 277 | 2,415 / 7,123 / 229 | 8,307 / 6,770 / 233 | 5,165 / 6,106 / 185
```
Result: the cell's edge does NOT survive any rebuilt convention: P0 +15,103 on T records becomes -4,122 (b0), +5,975 (b1), +3,600 (c1), -3,061 (c0); P4 +5,231 becomes +3,896 / -2,973 / -2,938 / +5,165, and the signs flip in different periods for each variant (b1: P1 and P4 negative; c1: P2 and P4 negative; c0: P0 negative). Even convention (c), which moves only 1-2% of the records (merging same-timestamp same-price fills), destroys most of the edge. The edge needs the exact T-record bar boundaries: KO_PACK_2 (BOTH12 tick_300) is NOT portable and is dropped in favour of the next both-sided cells on time- and price-built rows (KO_PACK_4..7). An exact-engine run of the rebuilt rows would add nothing: the tape estimator reproduces the exact engine's sign and size within the tape/exact ratios already in the table, and the collapse here is far larger than that gap. (Heavy exact runs were not queued.)

## D. Finding: the stored scale table is frozen for 2025-11-07..2026-04-30
stats_day.parquet (and the D8 runstats copy) has NO rows for the 122 trading dates 2025-11-07 .. 2026-04-30 although the trade store has them (a top-up appended the table again only from 2026-05-01). For a bar whose td is missing, build_month.scales() looks up np.searchsorted(table td, td) = the NEXT existing row (2026-05-01), whose trailing window is the 20 rows ending 2025-11-06: every bar of those 122 dates uses the scale of 2025-11-06 (tick_300 = 305 prints/bar, wrenko_10 = 19 ticks, dchg_10 theta 19 ticks, verified on the stored bars for 2026-01..04) for six months, and from 2026-05 the scale follows the market (wrenko 26 ticks end of May, 30-32 ticks in November). So period P1 (2025-11-13..2026-05-12) and the end of P2 of every scale-built row (tick, wrenko, dchg, rng-scaled rows) were measured with bars frozen at the Nov-2025 size; the live build's rolling scale would have given larger bricks/thetas in 2026. This is a property of the stored rows, not of the cells; it should be repaired (rebuild stats_day for all dates) before the P1/P0 numbers of KO_PACK_1 and KO_PACK_3 are used as the live expectation. Not done here (rebuilding the rows is a bulk /mnt/l2 write; guard 25 GB, 22 GB free).

## E. Print-convention sensitivity of the volume-clock books (EX-PACKS, 1732Z order; tape estimator, P0 only)
Rows rebuilt from the trade store (+ MBO-filled hole days) for 2026-05..11 with the corrected scale, once on MBO T records (the stored rule, closing record stays in the bar) and once on D8 run-merged prints (consecutive same price + same side, no time condition, causal _CANC stamp = time the run is known complete); same cells, filters, brackets; period P0 (2026-05-13..11-13) only because the rows start 2026-05-01.
```
book (row) | T records: net / max DD / trades | run-merged: net / max DD / trades | change in net
RDO18 vol_2600 VWAP-family break bare 40/15 | +14,080 / 5,466 / 320 | +10,186 / 5,456 / 318 | -28%
RDO22 vsess_50 VWAP-family reject bare 60/30 | +24,183 / 15,011 / 445 | +20,899 / 14,626 / 436 | -14%
RDO15 vol_500 avwap break, supertrend+adx+vwap+ema200 120/30 | +29,024 / 10,791 / 246 | +27,347 / 15,017 / 252 | -6% (DD +39%)
RDO25 vsess_30 momentum vote bare 20/60 | +3,208 / 14,127 / 407 | -319 / 17,773 / 406 | edge gone (weak on T records too)
```
Reading: volume / session-volume bars are far less boundary-fragile than the 300-tick row (BOTH12 collapsed), because a boundary moves by at most one print's volume; but the run-merged (causal) convention costs 6-28% of P0 net on three books and removes RDO25. The relay's NT8 volume bars (closing print stays in the bar, ticks as NT8 delivers them) sit between the two conventions; the P0 numbers on the packs are the T-record convention.
