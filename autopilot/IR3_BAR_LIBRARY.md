# IR3 BAR LIBRARY: every non-time bar type from the NQ print tape (inverted-R track, Josh 1915Z "all non-time bars, custom-built where needed")

Research only. Module: `code/th_bars/ir3_bars.py` (one numba kernel per type, vectorised over a session, tested in `code/th_bars/ir3_test_bars.py`: hand vectors per kernel + prefix-invariance (no look-ahead) of all registered families on real sessions, 0 failures). Build driver `ir3_build.py`, speed table `ir3_stats.py`, vectors `ir3_vectors.py`, this page `ir3_page.py`.
Library location: server C, directory `/mnt/l2/l2vast/_ir3_bars/`, files `ir3_<family>_<YYYY-MM>.parquet` (one per family x month, 2023-04 .. 2026-11, 44 months). Box 1 disk is too tight to hold it; read with rsync/ssh or run a job on C. Python loader: `ir3_bars.load_family(fam, ym_from, ym_to, root=<local mirror>)`.

## 1. Source and coverage (honest)
* THE TAPE USED: `/mnt/l2/l2vast/_bars/trades/<UTC day>.parquet` on box 1 = every MBO action `T` record from the CME (Databento) NQ MBO files: ts (ns), price (ticks of 0.25), size, aggressor side (+1 buyer / -1 seller; 0 almost never), instrument id. 1,130 UTC day files, 2023-04-02 .. 2026-11-13 (all 44 months; 2026-11 stops on 11-13). Nothing after 2026-11-13 is in the library: the later days exist only as 4-hour mbp-10 slices (`raw/NQ_mbp10_extra`, 2026-11-13..18, patchy) and were not used.
* ONE TAPE RECORD = ONE RESTING-ORDER FILL (an aggressor sweeping 4 resting orders = 4 records at the same ts). "tick" bars therefore count fills (median size 1 lot, mean 1.29), not CME trade summary prints. The relay must match this: in NT8 a tick is a trade print; count of records is about 1.3x more events than lots only on sweeps. Volume bars are unaffected (sum of sizes).
* Aggressor side comes straight from the exchange record, so delta / bid-ask volume exist for every month 2023-04..2026-11 (no gaps). Where side = 0 the imbalance kernels use the tick rule, delta ignores the print.
* Not used: the 10-level book tables (`liq10_`/`nq10_` names were not found on box 1 under that name; the mbp-10 raw files cover only the recent months). Book-driven bars (quote/mid/microprice change, message clock, entropy) are in the older W-BAR/W-BAR2 library, not rebuilt here.
* Older W-BAR library (`/mnt/l2/l2vast/_bars/<type>_<size>/`, session codes 0 Asia 18-02, 1 London 02-08:30, 2 pre, 3 NYAM 09:30-12, 4 NYPM, 5 close) stays valid for the sessions it defines; IR3 uses the track's session set below and its own size grids, so do not mix session ids between the two.

## 2. Sessions, resets, units (apply to every family)
* Clock: America/New_York. Session 0 Asia 18:00-03:00, 1 London 03:00-08:30, 2 NY AM 08:30-12:00, 3 NY PM 12:00-16:00. Prints 16:00-18:00 ET are dropped (post-close and the maintenance hour). `sid = trading_date*10 + session`, trading date = ET date after adding 6 hours (the Sunday 18:00 Asia session belongs to Monday).
* Contract roll: within a session only the instrument id with the most volume is used.
* BAR-OPEN-PER-SESSION RESET: at the first print of every session all state restarts: the first bar opens at that print, renko / P&F / Kagi / line-break anchors are that price, estimators (imbalance / run bars) restart from their seeds, Heikin-Ashi restarts (HA open = (O+C)/2 of the first bar). The unfinished bar at the session end is discarded (it never completed). Nothing carries over a session boundary, so a bar never spans a gap between sessions; the overnight gap shows only as the first bar of the session.
* NO LOOK-AHEAD: a bar is written only when the print that completes it has traded. `kn` = timestamp of that print (for time bars: the bucket end). Nothing after `kn` enters the bar. `fpx`/`fts` = price / ts of the first print strictly after `kn` in the same session: the market-order fill reference at zero delay (for delay d use `ir3_bars.fill_index(tape_ts, kn + d)`). Fields `t0` = first print assigned to the bar, `t1` = last print assigned (for gap bricks both = the completing print).
* Prices output in POINTS (float32), kernels use ticks. Size parameter in the family id: points for price bars (`rk_4` = 4 point brick; `2p5` style for decimals is not used: sizes are integers except the ATR/range fractions where `0p3` = 0.3).
* Columns: sid, sess, bidx, o, h, l, c, hp, lp (raw print high/low since the previous bar: renko bodies have h/l = body, wicks are in hp/lp), vol, n (fills), buy, sell (aggressor-buy / sell volume; delta = buy - sell), t0, t1, kn, fpx, fts, x (family flag, below), ha_o ha_h ha_l ha_c (Heikin-Ashi of this bar series, session reset), and for `fpv` also fp_poc, fp_nbi, fp_nsi.
* Heikin-Ashi is stored as columns on EVERY family (it is exact and causal because it only uses completed bars). Kagi and three-line-break built on ANY other bar series: `ir3_bars.kagi_on(df, R_points)` and `ir3_bars.linebreak_on(df, nl, box_points)` (known at the confirming bar's `kn`).
* Gap prints: when one print jumps several bricks (renko / uni / line break) all bricks are emitted with the same `kn`; the first one carries the volume and counts, the later ones have vol = n = 0 and bidx increments. A live NT8 renko does the same (several bricks on one tick).

## 3. Construction rules, one block per type (size in the id)
Notation: P = print price, B = brick size, `lc` = last close level.

PRICE BARS
* `rk` classic Renko, brick B pts. Anchor = first print of the session (offset 0). Up brick when P >= lc+B (open lc, close lc+B); down when P <= lc-B at the start. After an up brick the reversal needs P <= lc-2B (brick opens at the last brick's open = lc-B, closes lc-2B). Sizes 2,3,4,5,6,8,10,15,20,30. x = +1/-1 brick direction.
* `uni` Uni-Renko: trend brick as classic, but the reversal needs only B from the last close (P <= lc-B) and opens at the last close (lc, closes lc-B). Sizes 2,3,4,6,8,12,16,24.
* `med` Median renko: reversal needs 1.5B from last close; reversal brick opens at the midpoint of the last brick (lc-B/2 for a down reversal after an up brick) and closes at lc-1.5B. Trend bricks as classic. Sizes 2..24 (8).
* `mean` Mean renko (this library's definition, stated because third-party indicators differ): every brick opens at the midpoint of the previous brick's body and closes B from its open; trend bricks therefore need only B/2 beyond the last close and overlap by half, reversals need 1.5B. Sizes 2..24 (8).
* `flex` Flex / hybrid renko: trend brick B; a reversal brick is only B/2 (triggered B/2 beyond last close, opens at the last close). Sizes 2..24 (8).
* `rko50`, `uni50` grid renko with OPEN OFFSET: same as `rk` / `uni` but the grid anchor is the session's first print + 0.5 B (the first brick needs 0.5 B down or 1.5 B up). Sizes 2,3,4,6,8,12. (Other offsets: change `off` in the registry.)
* `rkatr`, `unatr` ATR-sized renko (classic / uni): B = f x ATR5, rounded to a tick, fixed at the session open; ATR5 = Wilder 14-period average of the high-low range of 5-minute buckets, over the 5-minute buckets that completed before the session's first print (tape-wide, continuous across sessions). f = 0.2, 0.3, 0.45, 0.7, 1.0, 1.5.
* `rksr` renko with B = f x median high-low range of the prior 10 same-session sessions (opening-range style scale known at the open), f = 0.015, 0.025, 0.04, 0.06, 0.1, 0.15.
* `rng` Range bar, N pts: a bar's high-low never exceeds N. The print that would push (max - min) above N is NOT in the bar: it opens the next bar and is the print that reveals the completed bar (`kn` = that print). Sizes 2,3,4,5,6,8,10,15,20,30. `rngatr`, `rngsr`: same with N from ATR5 / the session-range scale (same fractions as above).
* `pnf` Point-and-Figure: absolute box grid floor(P/box), box B = 1,2,3,4,6,8,12,16 pts, reversal 3 boxes. One bar per column; the column is revealed by the reversal print (which opens the next column). o/c = outer edges of the first/last box, x = +1 X column / -1 O column.
* `kagi` Kagi, reversal amount R = 2,3,4,6,8,12,16,24 pts: one bar per line segment (turn to turn), revealed when price reverses R from the segment extreme (that print starts the next segment). x = +1 thick (yang) / -1 thin (yin): thick after a segment exceeds the previous shoulder, thin after it falls below the previous waist.
* `lb3` Three-line break on prints, base box 1,2,3,4,6,8 pts: continuation line when P is a box beyond the last close; reversal line when P breaks beyond the extreme of the last 3 lines (the reversal line opens at the last close and closes at the breaking print's price). x = line direction.

ACTIVITY BARS
* `vol` volume bar, N contracts = 25,50,100,200,400,800,1600,3200: closes on the print that takes cumulative size >= N; that print belongs to the closing bar in full (NT8 splits a large print over bars; here no split, the bar may exceed N by one print; no carry-over).
* `tik` fill-count bar: N tape records = 20..2560 (see the tape note above).
* `dol` dollar bar: closes when sum(size x price in index points) >= N x 20,000 (N = contracts at a reference index level of 20,000: 30,60,120,250,500,1000,2000,4000). At index 27,000 a bar holds 0.74 N contracts: bars get faster as price rises, by design.
* `vses` session volume clock: N equal-volume bars per session; bar volume = median volume of the prior 20 sessions of the same session code / N (N = 8,15,30,60,120,240). The threshold is fixed at the session open.

INFORMATION BARS
* `tib`, `vib`, `dib` imbalance bars (Lopez de Prado). b = aggressor side (tick rule if 0), w = 1 / size / size x price. theta = sum(b w) since the bar opened; close when |theta| >= E[T] x max(|E[b w]|, E|w| / sqrt(E[T])). E[b w], E|w| are bias-corrected EWMAs per print (alpha = 1/(2 T0)); E[T] = T0 FIXED (the adaptive EWMA of bar lengths was tested and is unstable: run bars spiral to T0/4, so it is off); estimators reset at the session open; the threshold is frozen at each bar's open; the first bar of a session freezes it after T0/2 records. Bar lengths therefore vary with flow (median about 0.4 T0 for imbalance bars with a heavy tail, about 0.95 T0 for tick run bars). Sizes: T0 = 50,100,200,400,800,1600 records (actual length follows the market).
* `trb`, `vrb`, `drb` run bars: close when max(sum of w over buys, sum over sells) in the bar >= E[T] x max(P(buy) E[w|buy], P(sell) E[w|sell]); same estimator rules. T0 as above. x = +1 if buys dominated.
* `dlt` delta bar: closes when |cumulative (buy volume - sell volume)| since the bar opened >= D, D = 15,30,60,120,240,480,960 contracts.
* `cdr` cumulative-delta-range bar: closes when (max - min) of the running cumulative delta inside the bar >= D = 30..960 (x = delta at close).
* `bav` bid/ask volume trigger (footprint-style): closes when max(aggressor-buy volume, aggressor-sell volume) in the bar >= X = 15,30,60,120,240,480 (x = +1 if the buy side reached X first). buy/sell columns give the ask/bid volume of every bar.
* `fpv` volumetric volume bar: volume bar N = 100..3200 with per-level footprint statistics from the tape: fp_poc (price of the highest-volume level), fp_nbi (number of price levels with ask volume >= 3x bid volume one tick lower, ask >= 2), fp_nsi (levels with bid >= 3x ask one tick higher). Bar-level bid/ask volume = columns buy / sell. Full price-ladder export per bar is not stored (can be rebuilt from the tape on request).

TIME (reference only): `tms` N seconds = 5,15,30,180,300,900; bucket k = floor((ts - first print of session)/N), known at the bucket end (`kn` = bucket end), empty buckets give no bar, session reset. No 1-minute rows in NY by standing rule.

NOT BUILT / HONEST LIMITS: (1) renko built from the tick tape differs from NT8 renko only if NT8's feed differs from the exchange records (tick = fill here); (2) mean renko definition above is ours, MeanRenko variants differ; (3) footprint stores per-bar statistics, not the full per-level ladder; (4) volatility-scaled families scale by ATR5 / prior session ranges known at the session open, not an intra-session adaptive size; (5) tape ends 2026-11-13; (6) delta/footprint rows are as good as the exchange aggressor flag (no known gaps).

## Indicators on each bar type's own clock (helper)
`ir3_bars.length_grid(df)` returns, per session code, the indicator lengths in BARS that span 5,10,15,30,60,120,240 wall-clock minutes at that bar type's median bar duration, plus a native grid 3,5,8,13,21,34,55,89,144 bars. Search lengths on that grid on the bar type itself; do not carry time-bar lengths over. `ir3_bars.bar_clock(df)` = median seconds per bar by session. Native indicators (session-reset): `atr_native`, `rsi_native`, `donchian_native`, `ema`, `heikin_ashi`.

## Hand-off protocol
Every family lands in groups: 1 renko `rk`/`uni` + `rng` (landed first), 2 `vol`,`tik`,`dol`, 3 `tib`,`vib`,`dib`,`dlt`, 4 `med`,`mean`,`flex`,`rko50`,`uni50`, 5 `trb`,`vrb`,`drb`,`cdr`,`bav`,`fpv`, 6 ATR/session-range scaled + `vses`, 7 `pnf`,`kagi`,`lb3`,`tms`.

## 4. Speed table (L3M = Aug-Nov 2026 sessions; bars per session and median seconds between consecutive known bars)

| family | Asia bars/sess | Asia s/bar | London bars/sess | London s/bar | NYAM bars/sess | NYAM s/bar | NYPM bars/sess | NYPM s/bar |
|---|---|---|---|---|---|---|---|---|
| rk_2 | 2982 | 3.4 | 1992 | 4.1 | 5339 | 0.8 | 2556 | 1.9 |
| rk_3 | 1392 | 7.7 | 931 | 9.2 | 2439 | 1.8 | 1159 | 4.4 |
| rk_4 | 802 | 14.0 | 534 | 16.4 | 1386 | 3.2 | 655 | 7.9 |
| rk_5 | 520 | 22.2 | 344 | 26.2 | 892 | 5.1 | 420 | 12.3 |
| rk_6 | 366 | 32.6 | 241 | 39.1 | 620 | 7.4 | 292 | 17.7 |
| rk_8 | 208 | 58.9 | 136 | 73.2 | 349 | 13.4 | 165 | 31.5 |
| rk_10 | 134 | 94.0 | 87 | 117.2 | 223 | 21.6 | 105 | 50.2 |
| rk_15 | 59 | 219.5 | 38 | 285.6 | 100 | 50.0 | 46 | 114.2 |
| rk_20 | 33 | 392.4 | 22 | 490.9 | 55 | 93.7 | 26 | 210.3 |
| rk_30 | 15 | 915.2 | 10 | 1057.5 | 25 | 200.5 | 12 | 503.0 |
| uni_2 | 5189 | 2.4 | 3449 | 2.7 | 9810 | 0.5 | 4788 | 1.2 |
| uni_3 | 2516 | 5.2 | 1685 | 5.9 | 4605 | 1.1 | 2226 | 2.6 |
| uni_4 | 1495 | 8.8 | 998 | 10.0 | 2668 | 1.9 | 1274 | 4.7 |
| uni_6 | 699 | 19.4 | 466 | 21.9 | 1217 | 4.1 | 578 | 10.2 |
| uni_8 | 403 | 34.8 | 266 | 39.3 | 693 | 7.3 | 328 | 18.1 |
| uni_12 | 183 | 77.0 | 121 | 90.6 | 309 | 16.6 | 146 | 41.8 |
| uni_16 | 103 | 141.4 | 67 | 168.2 | 175 | 29.3 | 82 | 72.3 |
| uni_24 | 47 | 305.1 | 30 | 378.0 | 77 | 69.0 | 37 | 160.7 |
| rng_2 | 5748 | 2.8 | 3867 | 3.0 | 12062 | 0.5 | 6077 | 1.2 |
| rng_3 | 3300 | 5.0 | 2217 | 5.5 | 6531 | 0.9 | 3230 | 2.2 |
| rng_4 | 2138 | 7.8 | 1439 | 8.5 | 4098 | 1.4 | 2006 | 3.6 |
| rng_5 | 1499 | 11.2 | 1007 | 12.2 | 2801 | 2.1 | 1365 | 5.3 |
| rng_6 | 1107 | 15.1 | 745 | 16.5 | 2038 | 2.9 | 984 | 7.3 |
| rng_8 | 676 | 24.8 | 454 | 27.4 | 1214 | 4.9 | 584 | 12.3 |
| rng_10 | 454 | 37.3 | 304 | 41.3 | 805 | 7.3 | 385 | 18.4 |
| rng_15 | 216 | 79.5 | 143 | 90.6 | 374 | 15.8 | 177 | 40.7 |
| rng_20 | 125 | 137.9 | 82 | 162.1 | 213 | 27.7 | 100 | 71.9 |
| rng_30 | 57 | 311.1 | 37 | 370.4 | 97 | 62.4 | 46 | 158.1 |
| vol_25 | 2613 | 8.1 | 1898 | 7.4 | 9721 | 0.8 | 7022 | 1.4 |
| vol_50 | 1319 | 17.4 | 959 | 15.7 | 4915 | 1.6 | 3558 | 3.0 |
| vol_100 | 663 | 36.7 | 482 | 32.7 | 2473 | 3.3 | 1792 | 6.3 |
| vol_200 | 332 | 76.6 | 242 | 68.2 | 1240 | 6.8 | 899 | 13.2 |
| vol_400 | 166 | 157.9 | 121 | 138.2 | 621 | 14.0 | 450 | 27.4 |
| vol_800 | 83 | 322.9 | 60 | 285.1 | 311 | 28.3 | 225 | 56.3 |
| vol_1600 | 41 | 662.6 | 30 | 580.7 | 155 | 57.7 | 112 | 115.8 |
| vol_3200 | 20 | 1352.3 | 15 | 1191.8 | 77 | 115.9 | 56 | 237.0 |
| tik_20 | 2576 | 8.6 | 1850 | 7.8 | 9173 | 0.9 | 6232 | 1.7 |
| tik_40 | 1288 | 18.3 | 925 | 16.7 | 4586 | 1.8 | 3116 | 3.6 |
| tik_80 | 644 | 38.5 | 462 | 34.8 | 2293 | 3.6 | 1558 | 7.5 |
| tik_160 | 322 | 80.1 | 231 | 72.1 | 1146 | 7.4 | 779 | 15.5 |
| tik_320 | 161 | 164.2 | 115 | 146.6 | 573 | 15.1 | 389 | 32.0 |
| tik_640 | 80 | 334.7 | 57 | 300.0 | 286 | 30.6 | 194 | 65.4 |
| tik_1280 | 40 | 688.6 | 28 | 612.1 | 143 | 61.6 | 97 | 134.0 |
| tik_2560 | 20 | 1405.5 | 14 | 1252.2 | 71 | 124.5 | 48 | 272.4 |
| dol_30 | 3116 | 6.7 | 2266 | 6.0 | 11611 | 0.7 | 8379 | 1.2 |
| dol_60 | 1602 | 14.1 | 1167 | 12.7 | 5975 | 1.3 | 4326 | 2.5 |
| dol_120 | 812 | 29.6 | 592 | 26.5 | 3030 | 2.7 | 2195 | 5.1 |
| dol_250 | 392 | 64.6 | 286 | 57.1 | 1465 | 5.8 | 1062 | 11.1 |
| dol_500 | 197 | 133.4 | 143 | 117.9 | 735 | 11.8 | 533 | 23.1 |
| dol_1000 | 98 | 274.6 | 71 | 240.0 | 368 | 23.9 | 267 | 47.6 |
| dol_2000 | 49 | 556.1 | 36 | 488.0 | 184 | 48.3 | 133 | 97.2 |
| dol_4000 | 24 | 1134.0 | 18 | 1010.7 | 92 | 97.6 | 66 | 199.8 |
| tib_50 | 1383 | 10.7 | 955 | 10.2 | 4234 | 1.3 | 2814 | 2.5 |
| tib_100 | 886 | 16.8 | 601 | 16.1 | 2617 | 2.0 | 1753 | 4.0 |
| tib_200 | 470 | 32.6 | 308 | 32.7 | 1312 | 4.2 | 886 | 8.2 |
| tib_400 | 281 | 55.4 | 177 | 57.0 | 762 | 7.1 | 515 | 14.1 |
| tib_800 | 144 | 105.9 | 88 | 111.1 | 402 | 13.7 | 269 | 27.2 |
| tib_1600 | 80 | 182.6 | 45 | 194.9 | 226 | 23.4 | 147 | 49.0 |
| vib_50 | 1352 | 9.1 | 986 | 8.4 | 4434 | 1.0 | 3030 | 1.9 |
| vib_100 | 807 | 15.7 | 577 | 14.7 | 2530 | 1.8 | 1779 | 3.3 |
| vib_200 | 482 | 27.2 | 334 | 25.8 | 1450 | 3.1 | 1038 | 5.8 |
| vib_400 | 286 | 47.3 | 195 | 45.7 | 835 | 5.5 | 605 | 9.9 |
| vib_800 | 163 | 79.5 | 109 | 78.6 | 489 | 9.2 | 352 | 16.6 |
| vib_1600 | 89 | 142.6 | 55 | 130.4 | 286 | 15.3 | 204 | 27.8 |
| dib_50 | 1354 | 9.1 | 986 | 8.4 | 4434 | 1.0 | 3029 | 1.9 |
| dib_100 | 807 | 15.7 | 576 | 14.7 | 2530 | 1.8 | 1779 | 3.3 |
| dib_200 | 483 | 27.2 | 335 | 25.8 | 1450 | 3.1 | 1037 | 5.8 |
| dib_400 | 286 | 47.6 | 195 | 45.6 | 836 | 5.5 | 607 | 9.9 |
| dib_800 | 163 | 80.2 | 109 | 78.7 | 488 | 9.1 | 352 | 16.7 |
| dib_1600 | 89 | 144.7 | 55 | 130.2 | 287 | 15.4 | 205 | 27.8 |
| dlt_15 | 1269 | 10.2 | 842 | 10.3 | 4141 | 1.2 | 3104 | 1.9 |
| dlt_30 | 453 | 32.3 | 292 | 33.5 | 1467 | 3.6 | 1109 | 6.0 |
| dlt_60 | 153 | 109.0 | 97 | 106.9 | 521 | 11.1 | 385 | 18.8 |
| dlt_120 | 47 | 377.5 | 31 | 362.2 | 177 | 34.5 | 131 | 60.5 |
| dlt_240 | 14 | 1317.5 | 9 | 1315.1 | 58 | 109.5 | 42 | 194.5 |
| dlt_480 | 4 | 3865.0 | 3 | 4187.9 | 19 | 370.5 | 13 | 747.9 |
| dlt_960 | 2 | 11632.1 | 1 | 11455.1 | 5 | 1181.6 | 4 | 2342.5 |
| med_2 | 3779 | 3.0 | 2527 | 3.5 | 6906 | 0.7 | 3336 | 1.6 |
| med_3 | 1791 | 6.7 | 1199 | 7.7 | 3188 | 1.5 | 1525 | 3.6 |
| med_4 | 1042 | 11.7 | 697 | 13.6 | 1831 | 2.6 | 867 | 6.5 |
| med_6 | 480 | 27.0 | 319 | 31.2 | 826 | 5.9 | 389 | 14.3 |
| med_8 | 273 | 48.0 | 180 | 56.9 | 464 | 10.6 | 220 | 26.0 |
| med_12 | 124 | 111.4 | 81 | 131.4 | 207 | 24.2 | 97 | 60.5 |
| med_16 | 70 | 195.5 | 45 | 245.6 | 116 | 44.6 | 56 | 103.5 |
| med_24 | 31 | 444.2 | 20 | 559.3 | 52 | 102.8 | 25 | 220.0 |
| mean_2 | 7557 | 0.8 | 5049 | 1.0 | 13823 | 0.2 | 6669 | 0.5 |
| mean_3 | 3587 | 2.1 | 2397 | 2.6 | 6381 | 0.5 | 3048 | 1.3 |
| mean_4 | 2088 | 3.9 | 1394 | 4.8 | 3660 | 1.0 | 1736 | 2.4 |
| mean_6 | 959 | 9.1 | 636 | 11.1 | 1651 | 2.3 | 777 | 5.4 |
| mean_8 | 546 | 16.8 | 360 | 21.0 | 930 | 4.1 | 437 | 9.9 |
| mean_12 | 246 | 39.8 | 161 | 52.0 | 414 | 9.8 | 195 | 22.3 |
| mean_16 | 139 | 76.1 | 90 | 98.0 | 231 | 17.6 | 110 | 41.1 |
| mean_24 | 61 | 171.9 | 40 | 226.0 | 103 | 43.9 | 49 | 91.3 |
| flex_2 | 8219 | 1.5 | 5460 | 1.7 | 16926 | 0.3 | 8518 | 0.7 |
| flex_3 | 4235 | 3.1 | 2816 | 3.5 | 8252 | 0.6 | 4080 | 1.4 |
| flex_4 | 2591 | 5.2 | 1723 | 5.8 | 4909 | 1.0 | 2394 | 2.4 |
| flex_6 | 1258 | 10.5 | 842 | 11.8 | 2302 | 2.1 | 1115 | 5.1 |
| flex_8 | 740 | 17.8 | 499 | 19.9 | 1330 | 3.6 | 633 | 8.8 |
| flex_12 | 346 | 39.0 | 232 | 42.2 | 608 | 7.9 | 287 | 19.4 |
| flex_16 | 202 | 65.7 | 133 | 75.1 | 347 | 13.8 | 162 | 34.1 |
| flex_24 | 91 | 146.7 | 59 | 168.5 | 153 | 31.0 | 73 | 80.9 |
| rko50_2 | 2969 | 3.5 | 1988 | 4.1 | 5336 | 0.8 | 2554 | 1.9 |
| rko50_3 | 1392 | 7.7 | 928 | 9.2 | 2438 | 1.8 | 1156 | 4.4 |
| rko50_4 | 804 | 13.9 | 534 | 16.4 | 1391 | 3.2 | 658 | 7.8 |
| rko50_6 | 364 | 32.6 | 241 | 39.3 | 623 | 7.4 | 293 | 17.6 |
| rko50_8 | 205 | 58.5 | 135 | 72.9 | 351 | 13.1 | 164 | 32.4 |
| rko50_12 | 93 | 136.6 | 60 | 175.0 | 156 | 31.5 | 74 | 72.2 |
| uni50_2 | 5175 | 2.4 | 3450 | 2.7 | 9796 | 0.5 | 4785 | 1.2 |
| uni50_3 | 2520 | 5.2 | 1679 | 5.9 | 4601 | 1.1 | 2216 | 2.6 |
| uni50_4 | 1487 | 8.8 | 994 | 10.1 | 2670 | 1.9 | 1281 | 4.6 |
| uni50_6 | 693 | 19.1 | 464 | 22.1 | 1221 | 4.1 | 580 | 10.1 |
| uni50_8 | 399 | 34.8 | 268 | 39.1 | 693 | 7.3 | 327 | 18.0 |
| uni50_12 | 183 | 78.3 | 120 | 90.4 | 311 | 16.6 | 146 | 41.7 |
| trb_50 | 1105 | 21.3 | 788 | 19.5 | 3878 | 2.1 | 2632 | 4.3 |
| trb_100 | 548 | 45.4 | 391 | 41.4 | 1924 | 4.3 | 1305 | 9.0 |
| trb_200 | 271 | 95.3 | 193 | 86.4 | 954 | 9.0 | 647 | 18.7 |
| trb_400 | 133 | 197.7 | 95 | 178.5 | 473 | 18.3 | 321 | 39.0 |
| trb_800 | 66 | 406.6 | 47 | 368.1 | 234 | 37.5 | 159 | 80.2 |
| trb_1600 | 32 | 839.4 | 23 | 756.2 | 116 | 75.9 | 79 | 165.1 |
| vrb_50 | 1105 | 20.7 | 791 | 19.0 | 3902 | 2.0 | 2658 | 4.0 |
| vrb_100 | 552 | 43.8 | 394 | 40.2 | 1948 | 4.2 | 1328 | 8.5 |
| vrb_200 | 273 | 92.5 | 196 | 83.7 | 969 | 8.7 | 660 | 17.9 |
| vrb_400 | 135 | 195.3 | 97 | 173.1 | 481 | 17.8 | 327 | 37.3 |
| vrb_800 | 66 | 401.6 | 48 | 360.4 | 239 | 36.5 | 163 | 77.5 |
| vrb_1600 | 33 | 841.3 | 23 | 738.2 | 118 | 74.0 | 80 | 161.4 |
| drb_50 | 1105 | 20.7 | 791 | 19.0 | 3902 | 2.0 | 2658 | 4.0 |
| drb_100 | 552 | 43.8 | 394 | 40.1 | 1948 | 4.2 | 1328 | 8.5 |
| drb_200 | 273 | 92.5 | 196 | 83.8 | 969 | 8.6 | 660 | 17.9 |
| drb_400 | 135 | 195.2 | 97 | 173.1 | 481 | 17.8 | 328 | 37.3 |
| drb_800 | 66 | 400.9 | 48 | 359.9 | 239 | 36.4 | 163 | 77.4 |
| drb_1600 | 33 | 842.5 | 23 | 738.2 | 118 | 74.0 | 80 | 161.5 |
| cdr_30 | 645 | 26.8 | 427 | 26.9 | 2112 | 3.0 | 1592 | 5.0 |
| cdr_60 | 231 | 83.5 | 148 | 84.3 | 755 | 8.9 | 570 | 15.0 |
| cdr_120 | 77 | 269.0 | 49 | 270.2 | 266 | 26.8 | 197 | 46.5 |
| cdr_240 | 24 | 846.4 | 16 | 860.4 | 91 | 81.8 | 66 | 145.9 |
| cdr_480 | 7 | 2741.0 | 5 | 3173.4 | 30 | 248.2 | 21 | 502.2 |
| cdr_960 | 2 | 8913.2 | 1 | 10290.3 | 9 | 834.6 | 6 | 1751.7 |
| bav_15 | 2970 | 6.6 | 2125 | 6.2 | 10791 | 0.7 | 7828 | 1.2 |
| bav_30 | 1417 | 15.4 | 1012 | 14.3 | 5166 | 1.5 | 3761 | 2.7 |
| bav_60 | 678 | 34.9 | 484 | 32.0 | 2485 | 3.3 | 1810 | 6.1 |
| bav_120 | 325 | 77.1 | 233 | 70.2 | 1201 | 7.0 | 873 | 13.3 |
| bav_240 | 156 | 166.4 | 113 | 148.3 | 583 | 14.8 | 423 | 28.9 |
| bav_480 | 76 | 352.9 | 54 | 315.3 | 284 | 30.9 | 206 | 61.3 |
| fpv_100 | 663 | 36.7 | 482 | 32.7 | 2473 | 3.3 | 1792 | 6.3 |
| fpv_200 | 332 | 76.6 | 242 | 68.2 | 1240 | 6.8 | 899 | 13.2 |
| fpv_400 | 166 | 157.9 | 121 | 138.2 | 621 | 14.0 | 450 | 27.4 |
| fpv_800 | 83 | 322.9 | 60 | 285.1 | 311 | 28.3 | 225 | 56.3 |
| fpv_1600 | 41 | 662.6 | 30 | 580.7 | 155 | 57.7 | 112 | 115.8 |
| fpv_3200 | 20 | 1352.3 | 15 | 1191.8 | 77 | 115.9 | 56 | 237.0 |
| rkatr_0p2 | 395 | 34.2 | 508 | 18.2 | 875 | 5.8 | 144 | 42.8 |
| rkatr_0p3 | 177 | 80.3 | 229 | 44.3 | 390 | 13.2 | 65 | 92.5 |
| rkatr_0p45 | 78 | 187.6 | 102 | 104.1 | 173 | 31.4 | 29 | 198.7 |
| rkatr_0p7 | 32 | 496.8 | 43 | 268.5 | 72 | 80.9 | 12 | 515.9 |
| rkatr_1 | 16 | 971.5 | 21 | 541.4 | 35 | 158.9 | 6 | 993.9 |
| rkatr_1p5 | 7 | 1989.9 | 9 | 1255.3 | 15 | 355.0 | 3 | 2186.6 |
| rngatr_0p2 | 1174 | 15.6 | 1359 | 9.6 | 2740 | 2.4 | 511 | 17.3 |
| rngatr_0p3 | 583 | 31.9 | 705 | 18.7 | 1339 | 4.9 | 238 | 37.4 |
| rngatr_0p45 | 279 | 67.4 | 347 | 38.4 | 632 | 10.4 | 109 | 81.7 |
| rngatr_0p7 | 122 | 159.1 | 155 | 88.8 | 273 | 24.2 | 46 | 199.8 |
| rngatr_1 | 61 | 324.9 | 78 | 181.6 | 134 | 49.9 | 22 | 406.5 |
| rngatr_1p5 | 27 | 754.6 | 35 | 421.4 | 61 | 112.6 | 10 | 912.1 |
| rksr_0p015 | 1160 | 10.5 | 1119 | 7.5 | 1127 | 4.1 | 1478 | 3.4 |
| rksr_0p025 | 427 | 31.0 | 424 | 20.9 | 409 | 11.5 | 524 | 10.0 |
| rksr_0p04 | 169 | 82.8 | 167 | 56.6 | 159 | 31.1 | 211 | 24.9 |
| rksr_0p06 | 75 | 197.0 | 74 | 137.6 | 71 | 73.4 | 94 | 56.4 |
| rksr_0p1 | 27 | 549.4 | 27 | 386.4 | 25 | 213.1 | 34 | 155.0 |
| rksr_0p15 | 12 | 1198.7 | 12 | 865.1 | 12 | 444.8 | 16 | 353.1 |
| rngsr_0p015 | 2873 | 6.2 | 2555 | 4.7 | 3402 | 1.8 | 3876 | 1.9 |
| rngsr_0p025 | 1268 | 14.1 | 1192 | 10.1 | 1395 | 4.3 | 1643 | 4.6 |
| rngsr_0p04 | 562 | 32.6 | 546 | 22.4 | 581 | 10.4 | 721 | 10.2 |
| rngsr_0p06 | 267 | 70.7 | 264 | 46.9 | 268 | 22.4 | 341 | 21.5 |
| rngsr_0p1 | 102 | 187.8 | 100 | 128.9 | 99 | 61.8 | 128 | 58.0 |
| rngsr_0p15 | 46 | 418.9 | 46 | 288.3 | 44 | 141.1 | 58 | 129.9 |
| unatr_0p2 | 755 | 19.6 | 950 | 11.2 | 1707 | 3.3 | 288 | 24.3 |
| unatr_0p3 | 349 | 44.3 | 442 | 24.4 | 777 | 7.2 | 127 | 55.2 |
| unatr_0p45 | 156 | 103.3 | 202 | 55.0 | 345 | 16.7 | 56 | 123.7 |
| unatr_0p7 | 64 | 256.3 | 85 | 138.0 | 143 | 41.0 | 24 | 293.4 |
| unatr_1 | 31 | 551.7 | 41 | 301.1 | 70 | 85.1 | 11 | 635.0 |
| unatr_1p5 | 14 | 1227.0 | 18 | 694.6 | 31 | 190.7 | 5 | 1284.1 |
| vses_8 | 8 | 3508.1 | 8 | 2246.9 | 8 | 1165.3 | 8 | 1730.0 |
| vses_15 | 15 | 1819.2 | 15 | 1162.0 | 15 | 603.7 | 16 | 898.1 |
| vses_30 | 31 | 892.9 | 31 | 565.9 | 30 | 300.5 | 32 | 438.6 |
| vses_60 | 63 | 436.0 | 63 | 275.3 | 60 | 147.9 | 64 | 211.9 |
| vses_120 | 127 | 212.8 | 126 | 135.1 | 122 | 73.4 | 129 | 102.9 |
| vses_240 | 253 | 103.8 | 252 | 65.9 | 244 | 36.4 | 258 | 50.0 |
| pnf_1 | 2395 | 6.9 | 1590 | 7.4 | 4874 | 1.1 | 2438 | 2.8 |
| pnf_2 | 813 | 19.7 | 546 | 21.0 | 1531 | 3.6 | 746 | 8.8 |
| pnf_3 | 406 | 38.1 | 274 | 40.9 | 740 | 7.2 | 353 | 18.7 |
| pnf_4 | 242 | 64.3 | 166 | 65.8 | 433 | 12.2 | 209 | 30.6 |
| pnf_6 | 115 | 132.6 | 77 | 147.6 | 201 | 25.8 | 94 | 67.4 |
| pnf_8 | 66 | 229.4 | 44 | 258.9 | 116 | 44.3 | 53 | 126.2 |
| pnf_12 | 31 | 477.5 | 20 | 594.5 | 51 | 95.7 | 24 | 272.6 |
| pnf_16 | 17 | 848.3 | 11 | 1142.1 | 29 | 176.1 | 14 | 454.0 |
| kagi_2 | 3511 | 4.7 | 2310 | 5.0 | 7424 | 0.8 | 3753 | 1.8 |
| kagi_3 | 1912 | 8.8 | 1272 | 9.4 | 3791 | 1.5 | 1887 | 3.6 |
| kagi_4 | 1201 | 14.0 | 801 | 14.9 | 2307 | 2.4 | 1129 | 6.1 |
| kagi_6 | 602 | 26.8 | 405 | 28.6 | 1112 | 5.0 | 537 | 12.5 |
| kagi_8 | 362 | 43.9 | 245 | 46.4 | 652 | 8.4 | 311 | 21.7 |
| kagi_12 | 172 | 93.6 | 116 | 98.2 | 300 | 17.8 | 143 | 45.7 |
| kagi_16 | 98 | 159.2 | 66 | 183.2 | 173 | 30.5 | 80 | 82.4 |
| kagi_24 | 45 | 333.2 | 29 | 404.1 | 77 | 67.0 | 36 | 201.2 |
| lb3_1 | 5130 | 1.0 | 3362 | 1.2 | 9577 | 0.3 | 4208 | 0.7 |
| lb3_2 | 1504 | 4.2 | 974 | 5.1 | 2648 | 1.1 | 1148 | 2.5 |
| lb3_3 | 701 | 9.7 | 435 | 12.5 | 1168 | 2.5 | 563 | 5.5 |
| lb3_4 | 397 | 17.3 | 241 | 22.4 | 670 | 4.5 | 327 | 10.0 |
| lb3_6 | 178 | 41.1 | 114 | 52.5 | 291 | 11.0 | 144 | 22.6 |
| lb3_8 | 107 | 70.7 | 59 | 98.8 | 168 | 19.1 | 80 | 39.9 |
| tms_5 | 5773 | 5.0 | 3692 | 5.0 | 2487 | 5.0 | 2843 | 5.0 |
| tms_15 | 2127 | 15.0 | 1314 | 15.0 | 831 | 15.0 | 949 | 15.0 |
| tms_30 | 1074 | 30.0 | 659 | 30.0 | 415 | 30.0 | 474 | 30.0 |
| tms_180 | 178 | 180.0 | 109 | 180.0 | 68 | 180.0 | 78 | 180.0 |
| tms_300 | 107 | 300.0 | 65 | 300.0 | 41 | 300.0 | 46 | 300.0 |
| tms_900 | 35 | 900.0 | 21 | 900.0 | 13 | 900.0 | 15 | 900.0 |

## 5. Bar vectors: first 50 bars of NY AM 2026-11-12 (sid 202611122), rebuilt from the tape; CSVs in autopilot/IR3_VECTORS/ (also the first 3000 prints of that session)

scale for session 202611122: ATR5 42.541 pts, sess_range_med10 397.00 pts, sess_vol_med20 311926

#### rk_4
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:01.818  28088.00  28088.00  28084.00  28084.00  8
  1  08:30:02.072  08:30:02.072  28084.00  28084.00  28080.00  28080.00  2
  2  08:30:02.072  08:30:03.089  28080.00  28080.00  28076.00  28076.00  17
  3  08:30:03.089  08:30:03.403  28076.00  28076.00  28072.00  28072.00  68
  4  08:30:03.404  08:30:05.382  28076.00  28080.00  28076.00  28080.00  45
  5  08:30:06.005  08:30:06.005  28080.00  28084.00  28080.00  28084.00  1
  6  08:30:06.005  08:30:06.381  28084.00  28088.00  28084.00  28088.00  5
  7  08:30:06.507  08:30:07.632  28084.00  28084.00  28080.00  28080.00  30
  8  08:30:07.632  08:30:12.922  28080.00  28080.00  28076.00  28076.00  54
  9  08:30:13.216  08:30:22.331  28080.00  28084.00  28080.00  28084.00  30
 10  08:30:22.331  08:30:24.517  28084.00  28088.00  28084.00  28088.00  10
 11  08:30:24.741  08:30:25.995  28088.00  28092.00  28088.00  28092.00  13
 12  08:30:26.589  08:30:28.067  28092.00  28096.00  28092.00  28096.00  25
 13  08:30:28.067  08:30:34.745  28096.00  28100.00  28096.00  28100.00  99
 14  08:30:34.745  08:30:36.026  28100.00  28104.00  28100.00  28104.00  41
 15  08:30:36.026  08:30:43.046  28104.00  28108.00  28104.00  28108.00  144
 16  08:30:43.543  08:30:44.267  28108.00  28112.00  28108.00  28112.00  16
 17  08:30:44.351  08:30:45.100  28112.00  28116.00  28112.00  28116.00  31
 18  08:30:45.102  08:30:51.535  28112.00  28112.00  28108.00  28108.00  98
 19  08:30:51.762  08:30:52.623  28108.00  28108.00  28104.00  28104.00  11
 20  08:30:52.694  08:30:55.868  28104.00  28104.00  28100.00  28100.00  25
 21  08:30:55.868  08:31:01.317  28104.00  28108.00  28104.00  28108.00  48
 22  08:31:01.647  08:31:33.968  28104.00  28104.00  28100.00  28100.00  166
 23  08:31:33.969  08:31:34.698  28100.00  28100.00  28096.00  28096.00  13
 24  08:31:34.698  08:31:36.508  28096.00  28096.00  28092.00  28092.00  16
 25  08:31:36.779  08:31:49.857  28096.00  28100.00  28096.00  28100.00  69
 26  08:31:49.902  08:31:52.280  28100.00  28104.00  28100.00  28104.00  18
 27  08:31:52.658  08:32:08.582  28104.00  28108.00  28104.00  28108.00  76
 28  08:32:08.583  08:32:11.927  28108.00  28112.00  28108.00  28112.00  22
 29  08:32:12.020  08:32:16.142  28112.00  28116.00  28112.00  28116.00  26
 30  08:32:16.497  08:32:21.403  28116.00  28120.00  28116.00  28120.00  34
 31  08:32:21.403  08:32:23.175  28120.00  28124.00  28120.00  28124.00  66
 32  08:32:23.248  08:32:32.407  28124.00  28128.00  28124.00  28128.00  148
 33  08:32:32.407  08:32:35.464  28128.00  28132.00  28128.00  28132.00  61
 34  08:32:35.469  08:32:38.459  28128.00  28128.00  28124.00  28124.00  46
 35  08:32:38.465  08:32:40.051  28124.00  28124.00  28120.00  28120.00  22
 36  08:32:40.051  08:33:00.116  28124.00  28128.00  28124.00  28128.00  110
 37  08:33:00.116  08:33:02.211  28128.00  28132.00  28128.00  28132.00  11
 38  08:33:02.266  08:33:07.772  28128.00  28128.00  28124.00  28124.00  52
 39  08:33:07.800  08:33:08.638  28124.00  28124.00  28120.00  28120.00  23
 40  08:33:08.638  08:33:15.437  28124.00  28128.00  28124.00  28128.00  51
 41  08:33:15.437  08:33:17.894  28128.00  28132.00  28128.00  28132.00  18
 42  08:33:17.894  08:33:24.729  28132.00  28136.00  28132.00  28136.00  150
 43  08:33:24.729  08:33:46.435  28132.00  28132.00  28128.00  28128.00  153
 44  08:33:46.707  08:33:47.746  28128.00  28128.00  28124.00  28124.00  6
 45  08:33:47.819  08:34:30.365  28128.00  28132.00  28128.00  28132.00  207
 46  08:34:30.365  08:34:33.990  28132.00  28136.00  28132.00  28136.00  42
 47  08:34:33.990  08:34:44.866  28132.00  28132.00  28128.00  28128.00  92
 48  08:34:44.867  08:35:42.005  28128.00  28128.00  28124.00  28124.00  384
 49  08:35:42.700  08:35:53.041  28124.00  28124.00  28120.00  28120.00  84
```

#### uni_4
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:01.818  28088.00  28088.00  28084.00  28084.00  8
  1  08:30:02.072  08:30:02.072  28084.00  28084.00  28080.00  28080.00  2
  2  08:30:02.072  08:30:03.089  28080.00  28080.00  28076.00  28076.00  17
  3  08:30:03.089  08:30:03.403  28076.00  28076.00  28072.00  28072.00  68
  4  08:30:03.404  08:30:04.367  28072.00  28076.00  28072.00  28076.00  7
  5  08:30:04.388  08:30:05.382  28076.00  28080.00  28076.00  28080.00  38
  6  08:30:06.005  08:30:06.005  28080.00  28084.00  28080.00  28084.00  1
  7  08:30:06.005  08:30:06.381  28084.00  28088.00  28084.00  28088.00  5
  8  08:30:06.507  08:30:07.091  28088.00  28088.00  28084.00  28084.00  11
  9  08:30:07.091  08:30:07.632  28084.00  28084.00  28080.00  28080.00  19
 10  08:30:07.632  08:30:09.600  28080.00  28084.00  28080.00  28084.00  10
 11  08:30:11.058  08:30:12.064  28084.00  28084.00  28080.00  28080.00  37
 12  08:30:12.064  08:30:12.922  28080.00  28080.00  28076.00  28076.00  7
 13  08:30:13.216  08:30:13.820  28076.00  28080.00  28076.00  28080.00  12
 14  08:30:14.456  08:30:22.331  28080.00  28084.00  28080.00  28084.00  18
 15  08:30:22.331  08:30:24.517  28084.00  28088.00  28084.00  28088.00  10
 16  08:30:24.741  08:30:25.995  28088.00  28092.00  28088.00  28092.00  13
 17  08:30:26.589  08:30:28.067  28092.00  28096.00  28092.00  28096.00  25
 18  08:30:28.067  08:30:28.919  28096.00  28096.00  28092.00  28092.00  16
 19  08:30:29.017  08:30:30.239  28092.00  28096.00  28092.00  28096.00  11
 20  08:30:30.242  08:30:34.745  28096.00  28100.00  28096.00  28100.00  72
 21  08:30:34.745  08:30:36.026  28100.00  28104.00  28100.00  28104.00  41
 22  08:30:36.026  08:30:43.046  28104.00  28108.00  28104.00  28108.00  144
 23  08:30:43.543  08:30:44.267  28108.00  28112.00  28108.00  28112.00  16
 24  08:30:44.351  08:30:45.100  28112.00  28116.00  28112.00  28116.00  31
 25  08:30:45.102  08:30:48.170  28116.00  28116.00  28112.00  28112.00  46
 26  08:30:48.193  08:30:51.535  28112.00  28112.00  28108.00  28108.00  52
 27  08:30:51.762  08:30:52.623  28108.00  28108.00  28104.00  28104.00  11
 28  08:30:52.694  08:30:55.868  28104.00  28104.00  28100.00  28100.00  25
 29  08:30:55.868  08:31:00.201  28100.00  28104.00  28100.00  28104.00  34
 30  08:31:00.382  08:31:01.317  28104.00  28108.00  28104.00  28108.00  14
 31  08:31:01.647  08:31:18.363  28108.00  28108.00  28104.00  28104.00  90
 32  08:31:18.363  08:31:23.607  28104.00  28108.00  28104.00  28108.00  21
 33  08:31:23.772  08:31:33.125  28108.00  28108.00  28104.00  28104.00  47
 34  08:31:33.126  08:31:33.968  28104.00  28104.00  28100.00  28100.00  8
 35  08:31:33.969  08:31:34.698  28100.00  28100.00  28096.00  28096.00  13
 36  08:31:34.698  08:31:36.508  28096.00  28096.00  28092.00  28092.00  16
 37  08:31:36.779  08:31:41.951  28092.00  28096.00  28092.00  28096.00  42
 38  08:31:42.469  08:31:49.857  28096.00  28100.00  28096.00  28100.00  27
 39  08:31:49.902  08:31:52.280  28100.00  28104.00  28100.00  28104.00  18
 40  08:31:52.658  08:32:08.582  28104.00  28108.00  28104.00  28108.00  76
 41  08:32:08.583  08:32:11.927  28108.00  28112.00  28108.00  28112.00  22
 42  08:32:12.020  08:32:16.142  28112.00  28116.00  28112.00  28116.00  26
 43  08:32:16.497  08:32:21.403  28116.00  28120.00  28116.00  28120.00  34
 44  08:32:21.403  08:32:23.175  28120.00  28124.00  28120.00  28124.00  66
 45  08:32:23.248  08:32:32.407  28124.00  28128.00  28124.00  28128.00  148
 46  08:32:32.407  08:32:35.464  28128.00  28132.00  28128.00  28132.00  61
 47  08:32:35.469  08:32:36.708  28132.00  28132.00  28128.00  28128.00  30
 48  08:32:37.090  08:32:38.459  28128.00  28128.00  28124.00  28124.00  16
 49  08:32:38.465  08:32:40.051  28124.00  28124.00  28120.00  28120.00  22
```

#### med_4
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:01.818  28088.00  28088.00  28084.00  28084.00  8
  1  08:30:02.072  08:30:02.072  28084.00  28084.00  28080.00  28080.00  2
  2  08:30:02.072  08:30:03.089  28080.00  28080.00  28076.00  28076.00  17
  3  08:30:03.089  08:30:03.403  28076.00  28076.00  28072.00  28072.00  68
  4  08:30:03.404  08:30:05.017  28074.00  28078.00  28074.00  28078.00  37
  5  08:30:05.085  08:30:06.005  28078.00  28082.00  28078.00  28082.00  9
  6  08:30:06.005  08:30:06.381  28082.00  28086.00  28082.00  28086.00  4
  7  08:30:06.381  08:30:07.632  28084.00  28084.00  28080.00  28080.00  31
  8  08:30:07.632  08:30:11.058  28082.00  28086.00  28082.00  28086.00  12
  9  08:30:11.252  08:30:12.064  28084.00  28084.00  28080.00  28080.00  35
 10  08:30:12.064  08:30:12.922  28080.00  28080.00  28076.00  28076.00  7
 11  08:30:13.216  08:30:15.558  28078.00  28082.00  28078.00  28082.00  17
 12  08:30:15.558  08:30:23.200  28082.00  28086.00  28082.00  28086.00  17
 13  08:30:23.443  08:30:25.718  28086.00  28090.00  28086.00  28090.00  17
 14  08:30:25.720  08:30:26.813  28090.00  28094.00  28090.00  28094.00  8
 15  08:30:26.816  08:30:28.067  28094.00  28098.00  28094.00  28098.00  19
 16  08:30:28.067  08:30:28.919  28096.00  28096.00  28092.00  28092.00  16
 17  08:30:29.017  08:30:34.262  28094.00  28098.00  28094.00  28098.00  34
 18  08:30:34.538  08:30:35.337  28098.00  28102.00  28098.00  28102.00  62
 19  08:30:35.410  08:30:37.306  28102.00  28106.00  28102.00  28106.00  62
 20  08:30:37.306  08:30:43.543  28106.00  28110.00  28106.00  28110.00  111
 21  08:30:43.632  08:30:44.920  28110.00  28114.00  28110.00  28114.00  22
 22  08:30:44.920  08:30:51.535  28112.00  28112.00  28108.00  28108.00  122
 23  08:30:51.762  08:30:52.623  28108.00  28108.00  28104.00  28104.00  11
 24  08:30:52.694  08:30:55.868  28104.00  28104.00  28100.00  28100.00  25
 25  08:30:55.868  08:31:00.383  28102.00  28106.00  28102.00  28106.00  36
 26  08:31:00.924  08:31:08.622  28106.00  28110.00  28106.00  28110.00  52
 27  08:31:09.697  08:31:18.363  28108.00  28108.00  28104.00  28104.00  50
 28  08:31:18.363  08:31:33.968  28104.00  28104.00  28100.00  28100.00  76
 29  08:31:33.969  08:31:34.698  28100.00  28100.00  28096.00  28096.00  13
 30  08:31:34.698  08:31:36.508  28096.00  28096.00  28092.00  28092.00  16
 31  08:31:36.779  08:31:42.469  28094.00  28098.00  28094.00  28098.00  43
 32  08:31:42.469  08:31:51.460  28098.00  28102.00  28098.00  28102.00  35
 33  08:31:51.460  08:31:53.974  28102.00  28106.00  28102.00  28106.00  20
 34  08:31:53.974  08:32:08.816  28106.00  28110.00  28106.00  28110.00  67
 35  08:32:08.952  08:32:15.671  28110.00  28114.00  28110.00  28114.00  30
 36  08:32:15.699  08:32:21.380  28114.00  28118.00  28114.00  28118.00  42
 37  08:32:21.380  08:32:22.061  28118.00  28122.00  28118.00  28122.00  43
 38  08:32:22.074  08:32:26.853  28122.00  28126.00  28122.00  28126.00  61
 39  08:32:26.885  08:32:33.968  28126.00  28130.00  28126.00  28130.00  146
 40  08:32:33.968  08:32:38.459  28128.00  28128.00  28124.00  28124.00  79
 41  08:32:38.465  08:32:40.051  28124.00  28124.00  28120.00  28120.00  22
 42  08:32:40.051  08:32:56.703  28122.00  28126.00  28122.00  28126.00  99
 43  08:32:56.703  08:33:01.928  28126.00  28130.00  28126.00  28130.00  20
 44  08:33:02.069  08:33:07.772  28128.00  28128.00  28124.00  28124.00  54
 45  08:33:07.800  08:33:08.638  28124.00  28124.00  28120.00  28120.00  23
 46  08:33:08.638  08:33:09.822  28122.00  28126.00  28122.00  28126.00  17
 47  08:33:09.860  08:33:17.894  28126.00  28130.00  28126.00  28130.00  52
 48  08:33:17.894  08:33:24.458  28130.00  28134.00  28130.00  28134.00  144
 49  08:33:24.458  08:33:46.435  28132.00  28132.00  28128.00  28128.00  159
```

#### mean_4
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:01.818  28088.00  28088.00  28084.00  28084.00  8
  1  08:30:02.072  08:30:02.072  28086.00  28086.00  28082.00  28082.00  1
  2  08:30:02.072  08:30:02.072  28084.00  28084.00  28080.00  28080.00  1
  3  08:30:02.072  08:30:02.084  28082.00  28082.00  28078.00  28078.00  6
  4  08:30:02.084  08:30:03.089  28080.00  28080.00  28076.00  28076.00  11
  5  08:30:03.089  08:30:03.089  28078.00  28078.00  28074.00  28074.00  8
  6  08:30:03.089  08:30:03.403  28076.00  28076.00  28072.00  28072.00  60
  7  08:30:03.404  08:30:05.017  28074.00  28078.00  28074.00  28078.00  37
  8  08:30:05.085  08:30:05.382  28076.00  28080.00  28076.00  28080.00  8
  9  08:30:06.005  08:30:06.005  28078.00  28082.00  28078.00  28082.00  1
 10  08:30:06.005  08:30:06.005  28080.00  28084.00  28080.00  28084.00  0
 11  08:30:06.005  08:30:06.381  28082.00  28086.00  28082.00  28086.00  4
 12  08:30:06.381  08:30:06.381  28084.00  28088.00  28084.00  28088.00  1
 13  08:30:06.507  08:30:07.094  28086.00  28086.00  28082.00  28082.00  16
 14  08:30:07.094  08:30:07.632  28084.00  28084.00  28080.00  28080.00  14
 15  08:30:07.632  08:30:11.058  28082.00  28086.00  28082.00  28086.00  12
 16  08:30:11.252  08:30:12.064  28084.00  28084.00  28080.00  28080.00  35
 17  08:30:12.064  08:30:12.181  28082.00  28082.00  28078.00  28078.00  5
 18  08:30:12.182  08:30:12.922  28080.00  28080.00  28076.00  28076.00  2
 19  08:30:13.216  08:30:15.558  28078.00  28082.00  28078.00  28082.00  17
 20  08:30:15.558  08:30:22.331  28080.00  28084.00  28080.00  28084.00  13
 21  08:30:22.331  08:30:23.200  28082.00  28086.00  28082.00  28086.00  4
 22  08:30:23.443  08:30:24.517  28084.00  28088.00  28084.00  28088.00  6
 23  08:30:24.741  08:30:25.718  28086.00  28090.00  28086.00  28090.00  11
 24  08:30:25.720  08:30:25.995  28088.00  28092.00  28088.00  28092.00  2
 25  08:30:26.589  08:30:26.813  28090.00  28094.00  28090.00  28094.00  6
 26  08:30:26.816  08:30:28.067  28092.00  28096.00  28092.00  28096.00  19
 27  08:30:28.067  08:30:28.067  28094.00  28098.00  28094.00  28098.00  0
 28  08:30:28.067  08:30:28.919  28096.00  28096.00  28092.00  28092.00  16
 29  08:30:29.017  08:30:34.262  28094.00  28098.00  28094.00  28098.00  34
 30  08:30:34.538  08:30:34.745  28096.00  28100.00  28096.00  28100.00  49
 31  08:30:34.745  08:30:35.337  28098.00  28102.00  28098.00  28102.00  13
 32  08:30:35.410  08:30:36.026  28100.00  28104.00  28100.00  28104.00  28
 33  08:30:36.026  08:30:37.306  28102.00  28106.00  28102.00  28106.00  34
 34  08:30:37.306  08:30:43.046  28104.00  28108.00  28104.00  28108.00  110
 35  08:30:43.543  08:30:43.543  28106.00  28110.00  28106.00  28110.00  1
 36  08:30:43.632  08:30:44.267  28108.00  28112.00  28108.00  28112.00  15
 37  08:30:44.351  08:30:44.920  28110.00  28114.00  28110.00  28114.00  7
 38  08:30:44.920  08:30:45.100  28112.00  28116.00  28112.00  28116.00  24
 39  08:30:45.102  08:30:48.239  28114.00  28114.00  28110.00  28110.00  50
 40  08:30:48.239  08:30:51.535  28112.00  28112.00  28108.00  28108.00  48
 41  08:30:51.762  08:30:52.539  28110.00  28110.00  28106.00  28106.00  9
 42  08:30:52.613  08:30:52.623  28108.00  28108.00  28104.00  28104.00  2
 43  08:30:52.694  08:30:53.720  28106.00  28106.00  28102.00  28102.00  12
 44  08:30:54.244  08:30:55.868  28104.00  28104.00  28100.00  28100.00  13
 45  08:30:55.868  08:30:57.219  28102.00  28102.00  28098.00  28098.00  7
 46  08:30:57.449  08:31:00.201  28100.00  28104.00  28100.00  28104.00  27
 47  08:31:00.382  08:31:00.383  28102.00  28106.00  28102.00  28106.00  2
 48  08:31:00.924  08:31:01.317  28104.00  28108.00  28104.00  28108.00  12
 49  08:31:01.647  08:31:08.622  28106.00  28110.00  28106.00  28110.00  40
```

#### flex_4
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:01.818  28088.00  28088.00  28084.00  28084.00  8
  1  08:30:02.072  08:30:02.072  28084.00  28084.00  28080.00  28080.00  2
  2  08:30:02.072  08:30:03.089  28080.00  28080.00  28076.00  28076.00  17
  3  08:30:03.089  08:30:03.403  28076.00  28076.00  28072.00  28072.00  68
  4  08:30:03.404  08:30:04.367  28072.00  28074.00  28072.00  28074.00  7
  5  08:30:04.388  08:30:05.017  28074.00  28078.00  28074.00  28078.00  30
  6  08:30:05.085  08:30:06.005  28078.00  28082.00  28078.00  28082.00  9
  7  08:30:06.005  08:30:06.381  28082.00  28086.00  28082.00  28086.00  4
  8  08:30:06.381  08:30:07.091  28086.00  28086.00  28084.00  28084.00  12
  9  08:30:07.091  08:30:07.632  28084.00  28084.00  28080.00  28080.00  19
 10  08:30:07.632  08:30:07.661  28080.00  28082.00  28080.00  28082.00  5
 11  08:30:07.912  08:30:11.058  28082.00  28086.00  28082.00  28086.00  7
 12  08:30:11.252  08:30:11.495  28086.00  28086.00  28084.00  28084.00  13
 13  08:30:11.495  08:30:12.064  28084.00  28084.00  28080.00  28080.00  22
 14  08:30:12.064  08:30:12.922  28080.00  28080.00  28076.00  28076.00  7
 15  08:30:13.216  08:30:13.216  28076.00  28078.00  28076.00  28078.00  3
 16  08:30:13.323  08:30:15.558  28078.00  28082.00  28078.00  28082.00  14
 17  08:30:15.558  08:30:16.659  28082.00  28082.00  28080.00  28080.00  4
 18  08:30:17.598  08:30:22.115  28080.00  28082.00  28080.00  28082.00  8
 19  08:30:22.331  08:30:23.200  28082.00  28086.00  28082.00  28086.00  5
 20  08:30:23.443  08:30:25.718  28086.00  28090.00  28086.00  28090.00  17
 21  08:30:25.720  08:30:26.813  28090.00  28094.00  28090.00  28094.00  8
 22  08:30:26.816  08:30:28.067  28094.00  28098.00  28094.00  28098.00  19
 23  08:30:28.067  08:30:28.188  28098.00  28098.00  28096.00  28096.00  6
 24  08:30:28.188  08:30:28.919  28096.00  28096.00  28092.00  28092.00  10
 25  08:30:29.017  08:30:30.002  28092.00  28094.00  28092.00  28094.00  8
 26  08:30:30.003  08:30:34.262  28094.00  28098.00  28094.00  28098.00  26
 27  08:30:34.538  08:30:35.337  28098.00  28102.00  28098.00  28102.00  62
 28  08:30:35.410  08:30:37.306  28102.00  28106.00  28102.00  28106.00  62
 29  08:30:37.306  08:30:37.902  28106.00  28106.00  28104.00  28104.00  16
 30  08:30:37.982  08:30:38.294  28104.00  28106.00  28104.00  28106.00  10
 31  08:30:38.294  08:30:39.520  28106.00  28106.00  28104.00  28104.00  9
 32  08:30:39.520  08:30:40.074  28104.00  28106.00  28104.00  28106.00  9
 33  08:30:40.197  08:30:41.840  28106.00  28106.00  28104.00  28104.00  29
 34  08:30:41.842  08:30:42.952  28104.00  28106.00  28104.00  28106.00  36
 35  08:30:43.046  08:30:43.543  28106.00  28110.00  28106.00  28110.00  2
 36  08:30:43.632  08:30:44.920  28110.00  28114.00  28110.00  28114.00  22
 37  08:30:44.920  08:30:48.170  28114.00  28114.00  28112.00  28112.00  70
 38  08:30:48.193  08:30:51.535  28112.00  28112.00  28108.00  28108.00  52
 39  08:30:51.762  08:30:52.623  28108.00  28108.00  28104.00  28104.00  11
 40  08:30:52.694  08:30:55.868  28104.00  28104.00  28100.00  28100.00  25
 41  08:30:55.868  08:30:58.483  28100.00  28102.00  28100.00  28102.00  21
 42  08:30:58.535  08:30:59.563  28102.00  28102.00  28100.00  28100.00  6
 43  08:30:59.696  08:30:59.999  28100.00  28102.00  28100.00  28102.00  5
 44  08:31:00.079  08:31:00.383  28102.00  28106.00  28102.00  28106.00  4
 45  08:31:00.924  08:31:08.622  28106.00  28110.00  28106.00  28110.00  52
 46  08:31:09.697  08:31:09.709  28110.00  28110.00  28108.00  28108.00  10
 47  08:31:09.711  08:31:18.363  28108.00  28108.00  28104.00  28104.00  40
 48  08:31:18.363  08:31:20.200  28104.00  28106.00  28104.00  28106.00  16
 49  08:31:23.327  08:31:33.125  28106.00  28106.00  28104.00  28104.00  52
```

#### rko50_4
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:00.707  28090.00  28090.00  28086.00  28086.00  2
  1  08:30:01.195  08:30:02.072  28086.00  28086.00  28082.00  28082.00  7
  2  08:30:02.072  08:30:02.084  28082.00  28082.00  28078.00  28078.00  7
  3  08:30:02.084  08:30:03.089  28078.00  28078.00  28074.00  28074.00  19
  4  08:30:03.089  08:30:06.005  28078.00  28082.00  28078.00  28082.00  106
  5  08:30:06.005  08:30:06.381  28082.00  28086.00  28082.00  28086.00  4
  6  08:30:06.381  08:30:12.181  28082.00  28082.00  28078.00  28078.00  83
  7  08:30:12.182  08:30:23.200  28082.00  28086.00  28082.00  28086.00  36
  8  08:30:23.443  08:30:25.718  28086.00  28090.00  28086.00  28090.00  17
  9  08:30:25.720  08:30:26.813  28090.00  28094.00  28090.00  28094.00  8
 10  08:30:26.816  08:30:28.067  28094.00  28098.00  28094.00  28098.00  19
 11  08:30:28.067  08:30:35.337  28098.00  28102.00  28098.00  28102.00  112
 12  08:30:35.410  08:30:37.306  28102.00  28106.00  28102.00  28106.00  62
 13  08:30:37.306  08:30:43.543  28106.00  28110.00  28106.00  28110.00  111
 14  08:30:43.632  08:30:44.920  28110.00  28114.00  28110.00  28114.00  22
 15  08:30:44.920  08:30:52.539  28110.00  28110.00  28106.00  28106.00  131
 16  08:30:52.613  08:30:53.720  28106.00  28106.00  28102.00  28102.00  14
 17  08:30:54.244  08:30:57.219  28102.00  28102.00  28098.00  28098.00  20
 18  08:30:57.449  08:31:00.383  28102.00  28106.00  28102.00  28106.00  29
 19  08:31:00.924  08:31:08.622  28106.00  28110.00  28106.00  28110.00  52
 20  08:31:09.697  08:31:18.366  28106.00  28106.00  28102.00  28102.00  58
 21  08:31:18.366  08:31:34.052  28102.00  28102.00  28098.00  28098.00  72
 22  08:31:34.093  08:31:35.043  28098.00  28098.00  28094.00  28094.00  14
 23  08:31:35.294  08:31:51.460  28098.00  28102.00  28098.00  28102.00  89
 24  08:31:51.460  08:31:53.974  28102.00  28106.00  28102.00  28106.00  20
 25  08:31:53.974  08:32:08.816  28106.00  28110.00  28106.00  28110.00  67
 26  08:32:08.952  08:32:15.671  28110.00  28114.00  28110.00  28114.00  30
 27  08:32:15.699  08:32:21.380  28114.00  28118.00  28114.00  28118.00  42
 28  08:32:21.380  08:32:22.061  28118.00  28122.00  28118.00  28122.00  43
 29  08:32:22.074  08:32:26.853  28122.00  28126.00  28122.00  28126.00  61
 30  08:32:26.885  08:32:33.968  28126.00  28130.00  28126.00  28130.00  146
 31  08:32:33.968  08:32:39.388  28126.00  28126.00  28122.00  28122.00  92
 32  08:32:39.392  08:32:43.707  28122.00  28122.00  28118.00  28118.00  47
 33  08:32:43.707  08:32:56.703  28122.00  28126.00  28122.00  28126.00  61
 34  08:32:56.703  08:33:01.928  28126.00  28130.00  28126.00  28130.00  20
 35  08:33:02.069  08:33:08.110  28126.00  28126.00  28122.00  28122.00  58
 36  08:33:08.111  08:33:17.894  28126.00  28130.00  28126.00  28130.00  88
 37  08:33:17.894  08:33:24.458  28130.00  28134.00  28130.00  28134.00  144
 38  08:33:24.458  08:33:46.812  28130.00  28130.00  28126.00  28126.00  162
 39  08:33:47.197  08:34:31.294  28130.00  28134.00  28130.00  28134.00  218
 40  08:34:31.322  08:34:37.925  28134.00  28138.00  28134.00  28138.00  69
 41  08:34:37.925  08:34:44.196  28134.00  28134.00  28130.00  28130.00  54
 42  08:34:44.196  08:35:38.627  28130.00  28130.00  28126.00  28126.00  366
 43  08:35:38.627  08:35:51.618  28126.00  28126.00  28122.00  28122.00  78
 44  08:35:51.642  08:35:53.157  28122.00  28122.00  28118.00  28118.00  35
 45  08:35:53.157  08:35:55.183  28118.00  28118.00  28114.00  28114.00  23
 46  08:35:55.185  08:35:58.518  28114.00  28114.00  28110.00  28110.00  58
 47  08:35:58.539  08:36:04.222  28110.00  28110.00  28106.00  28106.00  90
 48  08:36:04.244  08:36:06.837  28106.00  28106.00  28102.00  28102.00  34
 49  08:36:07.024  08:36:09.175  28102.00  28102.00  28098.00  28098.00  36
```

#### uni50_4
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:00.707  28090.00  28090.00  28086.00  28086.00  2
  1  08:30:01.195  08:30:02.072  28086.00  28086.00  28082.00  28082.00  7
  2  08:30:02.072  08:30:02.084  28082.00  28082.00  28078.00  28078.00  7
  3  08:30:02.084  08:30:03.089  28078.00  28078.00  28074.00  28074.00  19
  4  08:30:03.089  08:30:05.017  28074.00  28078.00  28074.00  28078.00  97
  5  08:30:05.085  08:30:06.005  28078.00  28082.00  28078.00  28082.00  9
  6  08:30:06.005  08:30:06.381  28082.00  28086.00  28082.00  28086.00  4
  7  08:30:06.381  08:30:07.094  28086.00  28086.00  28082.00  28082.00  17
  8  08:30:07.094  08:30:11.058  28082.00  28086.00  28082.00  28086.00  26
  9  08:30:11.252  08:30:11.503  28086.00  28086.00  28082.00  28082.00  24
 10  08:30:11.503  08:30:12.181  28082.00  28082.00  28078.00  28078.00  16
 11  08:30:12.182  08:30:15.558  28078.00  28082.00  28078.00  28082.00  19
 12  08:30:15.558  08:30:16.659  28082.00  28082.00  28078.00  28078.00  4
 13  08:30:17.598  08:30:22.115  28078.00  28082.00  28078.00  28082.00  8
 14  08:30:22.331  08:30:23.200  28082.00  28086.00  28082.00  28086.00  5
 15  08:30:23.443  08:30:25.718  28086.00  28090.00  28086.00  28090.00  17
 16  08:30:25.720  08:30:26.813  28090.00  28094.00  28090.00  28094.00  8
 17  08:30:26.816  08:30:28.067  28094.00  28098.00  28094.00  28098.00  19
 18  08:30:28.067  08:30:28.561  28098.00  28098.00  28094.00  28094.00  14
 19  08:30:28.758  08:30:34.262  28094.00  28098.00  28094.00  28098.00  36
 20  08:30:34.538  08:30:35.337  28098.00  28102.00  28098.00  28102.00  62
 21  08:30:35.410  08:30:37.306  28102.00  28106.00  28102.00  28106.00  62
 22  08:30:37.306  08:30:39.520  28106.00  28106.00  28102.00  28102.00  36
 23  08:30:39.727  08:30:40.074  28102.00  28106.00  28102.00  28106.00  8
 24  08:30:40.197  08:30:41.872  28106.00  28106.00  28102.00  28102.00  34
 25  08:30:41.905  08:30:42.952  28102.00  28106.00  28102.00  28106.00  31
 26  08:30:43.046  08:30:43.543  28106.00  28110.00  28106.00  28110.00  2
 27  08:30:43.632  08:30:44.920  28110.00  28114.00  28110.00  28114.00  22
 28  08:30:44.920  08:30:48.239  28114.00  28114.00  28110.00  28110.00  74
 29  08:30:48.239  08:30:52.539  28110.00  28110.00  28106.00  28106.00  57
 30  08:30:52.613  08:30:53.720  28106.00  28106.00  28102.00  28102.00  14
 31  08:30:54.244  08:30:57.219  28102.00  28102.00  28098.00  28098.00  20
 32  08:30:57.449  08:30:58.483  28098.00  28102.00  28098.00  28102.00  14
 33  08:30:58.535  08:31:00.383  28102.00  28106.00  28102.00  28106.00  15
 34  08:31:00.924  08:31:08.622  28106.00  28110.00  28106.00  28110.00  52
 35  08:31:09.697  08:31:10.836  28110.00  28110.00  28106.00  28106.00  18
 36  08:31:10.858  08:31:18.366  28106.00  28106.00  28102.00  28102.00  40
 37  08:31:18.366  08:31:20.200  28102.00  28106.00  28102.00  28106.00  8
 38  08:31:23.327  08:31:33.846  28106.00  28106.00  28102.00  28102.00  56
 39  08:31:33.935  08:31:34.052  28102.00  28102.00  28098.00  28098.00  8
 40  08:31:34.093  08:31:35.043  28098.00  28098.00  28094.00  28094.00  14
 41  08:31:35.294  08:31:42.469  28094.00  28098.00  28094.00  28098.00  54
 42  08:31:42.469  08:31:46.423  28098.00  28098.00  28094.00  28094.00  16
 43  08:31:47.362  08:31:49.857  28094.00  28098.00  28094.00  28098.00  10
 44  08:31:49.902  08:31:51.460  28098.00  28102.00  28098.00  28102.00  9
 45  08:31:51.460  08:31:53.974  28102.00  28106.00  28102.00  28106.00  20
 46  08:31:53.974  08:32:01.046  28106.00  28106.00  28102.00  28102.00  37
 47  08:32:01.247  08:32:06.907  28102.00  28106.00  28102.00  28106.00  11
 48  08:32:07.022  08:32:08.816  28106.00  28110.00  28106.00  28110.00  19
 49  08:32:08.952  08:32:15.671  28110.00  28114.00  28110.00  28114.00  30
```

#### rng_4
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:01.818  28088.00  28088.00  28084.75  28084.75  7
  1  08:30:01.818  08:30:02.084  28082.50  28082.50  28079.00  28079.00  8
  2  08:30:02.084  08:30:03.069  28078.00  28081.00  28077.00  28077.00  9
  3  08:30:03.069  08:30:03.403  28076.50  28076.50  28072.50  28072.50  70
  4  08:30:03.403  08:30:04.367  28072.00  28073.25  28071.75  28071.75  7
  5  08:30:04.367  08:30:05.013  28076.00  28076.50  28072.50  28076.50  16
  6  08:30:05.013  08:30:06.005  28076.75  28080.75  28076.75  28080.75  23
  7  08:30:06.005  08:30:06.381  28084.00  28087.25  28084.00  28087.25  5
  8  08:30:06.381  08:30:07.091  28089.25  28089.50  28085.50  28086.25  11
  9  08:30:07.091  08:30:09.600  28083.00  28083.25  28079.25  28083.25  29
 10  08:30:09.600  08:30:11.503  28084.50  28086.25  28082.25  28082.25  26
 11  08:30:11.503  08:30:12.064  28081.50  28083.50  28080.25  28080.25  11
 12  08:30:12.064  08:30:15.558  28079.25  28080.00  28076.00  28079.00  24
 13  08:30:15.558  08:30:16.659  28083.00  28083.50  28081.25  28081.25  3
 14  08:30:16.659  08:30:22.115  28078.00  28081.75  28078.00  28081.75  9
 15  08:30:22.115  08:30:24.517  28083.75  28087.50  28083.75  28087.50  11
 16  08:30:24.517  08:30:25.995  28088.00  28091.50  28088.00  28091.50  13
 17  08:30:25.995  08:30:27.609  28092.75  28094.75  28091.25  28093.00  22
 18  08:30:27.609  08:30:28.561  28095.50  28099.00  28095.00  28095.75  17
 19  08:30:28.561  08:30:30.238  28093.50  28094.00  28090.75  28093.25  12
 20  08:30:30.238  08:30:31.313  28095.50  28097.25  28093.25  28093.25  12
 21  08:30:31.313  08:30:33.798  28093.00  28096.75  28092.75  28096.75  7
 22  08:30:33.798  08:30:34.929  28097.50  28100.50  28096.75  28100.50  64
 23  08:30:34.929  08:30:36.818  28101.00  28105.00  28101.00  28103.50  60
 24  08:30:36.818  08:30:39.520  28105.50  28107.00  28103.75  28105.00  40
 25  08:30:39.520  08:30:40.074  28102.50  28105.25  28102.00  28105.25  9
 26  08:30:40.074  08:30:41.872  28106.75  28107.25  28103.75  28104.25  33
 27  08:30:41.872  08:30:42.952  28101.75  28105.75  28101.75  28105.75  31
 28  08:30:42.952  08:30:44.169  28107.25  28110.50  28107.25  28110.50  16
 29  08:30:44.169  08:30:45.100  28111.50  28115.50  28111.50  28115.50  33
 30  08:30:45.100  08:30:48.193  28116.00  28116.00  28112.00  28112.00  47
 31  08:30:48.193  08:30:51.768  28110.75  28112.00  28108.00  28108.75  53
 32  08:30:51.768  08:30:52.613  28107.75  28109.75  28106.00  28106.00  8
 33  08:30:52.613  08:30:55.774  28105.00  28105.75  28102.00  28102.25  24
 34  08:30:55.774  08:30:58.535  28100.75  28102.00  28098.00  28102.00  24
 35  08:30:58.535  08:31:00.201  28102.50  28103.75  28099.75  28103.75  12
 36  08:31:00.201  08:31:03.507  28104.50  28108.25  28104.50  28106.50  33
 37  08:31:03.507  08:31:08.622  28108.75  28109.75  28106.25  28109.75  21
 38  08:31:08.622  08:31:10.836  28110.50  28110.50  28107.25  28108.50  15
 39  08:31:10.836  08:31:18.363  28106.25  28108.00  28104.50  28105.00  35
 40  08:31:18.363  08:31:20.200  28103.00  28105.00  28101.50  28105.00  16
 41  08:31:20.200  08:31:32.353  28106.50  28108.75  28105.00  28105.00  49
 42  08:31:32.353  08:31:33.968  28104.25  28104.75  28100.75  28100.75  9
 43  08:31:33.968  08:31:34.698  28100.50  28100.50  28097.50  28097.50  15
 44  08:31:34.698  08:31:36.508  28096.00  28096.00  28092.50  28093.25  15
 45  08:31:36.508  08:31:41.327  28091.50  28094.75  28091.50  28094.50  42
 46  08:31:41.327  08:31:43.640  28095.75  28099.50  28095.75  28097.25  7
 47  08:31:43.640  08:31:49.468  28095.25  28096.50  28092.75  28092.75  14
 48  08:31:49.468  08:31:51.450  28097.25  28100.00  28096.75  28098.25  10
 49  08:31:51.450  08:31:53.974  28101.00  28104.25  28101.00  28103.25  23
```

#### vol_100
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:03.756  28088.00  28088.00  28071.75  28071.75  100
  1  08:30:03.756  08:30:11.495  28071.75  28089.50  28071.75  28084.25  100
  2  08:30:11.495  08:30:27.175  28083.75  28094.25  28076.00  28094.25  100
  3  08:30:27.175  08:30:34.744  28094.75  28099.75  28090.75  28099.75  105
  4  08:30:34.745  08:30:38.294  28100.00  28107.00  28100.00  28105.50  101
  5  08:30:38.294  08:30:44.169  28105.75  28111.50  28101.75  28111.50  100
  6  08:30:44.224  08:30:49.411  28111.75  28116.00  28109.25  28109.50  100
  7  08:30:49.522  08:31:00.079  28109.50  28111.00  28098.00  28103.75  100
  8  08:31:00.201  08:31:16.154  28104.50  28110.50  28104.50  28105.75  100
  9  08:31:16.165  08:31:35.294  28105.75  28108.75  28094.00  28094.00  100
 10  08:31:35.415  08:31:52.661  28094.00  28104.25  28091.50  28103.75  100
 11  08:31:52.716  08:32:12.749  28101.75  28112.00  28101.00  28110.25  100
 12  08:32:14.055  08:32:22.341  28111.50  28122.75  28111.50  28122.75  100
 13  08:32:22.449  08:32:31.555  28122.75  28126.00  28121.50  28123.25  100
 14  08:32:31.555  08:32:33.968  28123.50  28130.00  28122.25  28130.00  101
 15  08:32:33.968  08:32:40.083  28130.25  28132.00  28118.75  28119.75  100
 16  08:32:40.113  08:32:57.346  28118.75  28126.00  28117.50  28124.50  100
 17  08:32:57.514  08:33:09.273  28124.75  28133.50  28119.25  28121.75  100
 18  08:33:09.306  08:33:19.421  28122.50  28132.50  28122.25  28129.50  100
 19  08:33:19.421  08:33:22.956  28129.25  28133.50  28127.50  28133.25  100
 20  08:33:23.700  08:33:33.731  28133.00  28137.00  28130.00  28130.75  100
 21  08:33:34.370  08:33:51.049  28131.00  28133.50  28122.50  28124.75  100
 22  08:33:51.050  08:34:08.488  28124.50  28130.75  28123.50  28126.00  101
 23  08:34:08.499  08:34:31.759  28126.00  28135.25  28125.25  28134.50  100
 24  08:34:31.839  08:34:43.388  28134.50  28139.00  28132.25  28133.00  100
 25  08:34:43.734  08:35:05.842  28133.00  28135.75  28128.00  28130.50  102
 26  08:35:05.842  08:35:17.402  28130.25  28131.00  28126.25  28130.50  100
 27  08:35:17.910  08:35:36.220  28130.00  28134.75  28128.25  28134.50  103
 28  08:35:36.220  08:35:44.949  28134.75  28134.75  28122.50  28126.50  101
 29  08:35:44.949  08:35:54.900  28126.75  28126.75  28114.75  28116.00  100
 30  08:35:54.964  08:36:00.153  28115.00  28115.00  28109.00  28111.50  102
 31  08:36:00.153  08:36:07.793  28111.25  28112.50  28100.75  28101.75  100
 32  08:36:08.178  08:36:14.106  28101.50  28101.50  28095.75  28096.50  100
 33  08:36:14.138  08:36:21.229  28096.75  28103.75  28095.75  28103.25  100
 34  08:36:21.277  08:36:30.026  28103.25  28110.00  28100.00  28103.50  100
 35  08:36:30.026  08:36:46.815  28103.25  28111.75  28101.25  28109.25  100
 36  08:36:46.815  08:36:54.541  28109.00  28115.25  28105.50  28113.25  100
 37  08:36:54.541  08:37:12.637  28113.25  28120.75  28108.50  28120.00  100
 38  08:37:13.088  08:37:22.158  28120.50  28123.50  28116.25  28119.75  100
 39  08:37:22.158  08:37:29.290  28119.50  28121.00  28118.25  28121.00  100
 40  08:37:29.290  08:37:40.547  28121.00  28128.25  28120.00  28120.00  100
 41  08:37:40.561  08:37:47.717  28119.75  28120.50  28115.00  28115.00  100
 42  08:37:47.717  08:37:55.858  28114.75  28114.75  28107.25  28109.75  100
 43  08:37:55.879  08:38:15.587  28109.00  28110.00  28101.00  28102.00  100
 44  08:38:15.944  08:38:41.033  28101.75  28109.75  28101.25  28107.00  100
 45  08:38:41.221  08:38:50.829  28107.00  28114.75  28104.00  28104.00  100
 46  08:38:50.829  08:38:50.873  28103.75  28103.75  28098.25  28099.25  100
 47  08:38:50.874  08:38:50.905  28100.00  28102.75  28095.00  28095.00  102
 48  08:38:50.905  08:38:50.924  28095.25  28106.75  28095.00  28102.75  100
 49  08:38:50.925  08:38:50.933  28102.00  28104.50  28091.75  28091.75  100
```

#### tik_80
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:07.091  28088.00  28089.50  28071.75  28083.00  157
  1  08:30:07.091  08:30:15.558  28083.00  28086.25  28076.00  28083.00  90
  2  08:30:15.558  08:30:30.546  28083.50  28099.00  28078.00  28094.75  95
  3  08:30:30.546  08:30:37.306  28094.50  28106.25  28092.75  28106.25  140
  4  08:30:37.306  08:30:43.648  28106.50  28110.25  28101.75  28109.75  117
  5  08:30:43.853  08:30:48.378  28108.50  28116.00  28108.25  28110.50  97
  6  08:30:48.729  08:30:57.449  28111.00  28112.00  28098.00  28099.75  86
  7  08:30:57.525  08:31:10.906  28100.50  28110.50  28099.75  28107.25  102
  8  08:31:10.906  08:31:33.846  28107.50  28108.75  28101.25  28101.25  99
  9  08:31:33.935  08:31:49.902  28100.75  28100.75  28091.50  28097.00  103
 10  08:31:50.319  08:32:10.309  28098.25  28110.00  28098.25  28108.25  99
 11  08:32:10.518  08:32:21.448  28108.00  28120.75  28107.00  28120.25  95
 12  08:32:21.481  08:32:27.501  28120.25  28126.00  28120.00  28123.25  87
 13  08:32:27.501  08:32:33.940  28123.50  28129.00  28122.25  28129.00  126
 14  08:32:33.940  08:32:40.051  28129.25  28132.00  28119.00  28119.00  112
 15  08:32:40.053  08:32:56.703  28118.75  28125.75  28117.50  28125.75  94
 16  08:32:56.703  08:33:08.287  28126.00  28133.50  28121.00  28121.00  92
 17  08:33:08.559  08:33:18.925  28120.75  28132.50  28119.25  28132.00  100
 18  08:33:18.925  08:33:24.708  28131.50  28135.00  28127.50  28135.00  126
 19  08:33:24.708  08:33:35.731  28135.25  28137.00  28129.00  28130.25  101
 20  08:33:36.799  08:33:54.327  28130.50  28133.50  28122.50  28123.50  99
 21  08:33:55.086  08:34:13.300  28124.75  28130.75  28123.50  28127.50  117
 22  08:34:14.086  08:34:34.875  28129.50  28137.00  28126.00  28135.50  108
 23  08:34:34.875  08:34:46.980  28135.50  28139.00  28128.00  28130.75  92
 24  08:34:47.006  08:35:06.886  28130.25  28135.75  28127.50  28127.50  92
 25  08:35:06.935  08:35:28.011  28127.00  28134.75  28126.25  28132.25  142
 26  08:35:28.011  08:35:40.798  28132.50  28134.75  28125.25  28125.25  125
 27  08:35:41.056  08:35:53.134  28125.75  28126.75  28118.50  28118.50  100
 28  08:35:53.134  08:35:59.524  28118.25  28118.25  28109.00  28111.75  100
 29  08:35:59.737  08:36:07.063  28113.25  28113.75  28101.75  28101.75  110
 30  08:36:07.202  08:36:12.429  28102.25  28102.25  28097.00  28099.25  85
 31  08:36:12.508  08:36:18.358  28099.50  28103.75  28095.75  28101.50  91
 32  08:36:18.358  08:36:24.410  28101.25  28110.00  28098.50  28103.00  91
 33  08:36:24.443  08:36:36.406  28103.25  28105.75  28100.00  28103.50  93
 34  08:36:36.620  08:36:52.600  28104.00  28111.75  28101.25  28110.25  116
 35  08:36:52.978  08:37:07.699  28111.00  28115.25  28108.50  28114.75  92
 36  08:37:07.754  08:37:18.384  28115.00  28123.50  28115.00  28120.25  90
 37  08:37:18.449  08:37:25.033  28121.00  28121.75  28118.25  28121.00  96
 38  08:37:25.033  08:37:30.616  28121.00  28128.25  28119.00  28128.00  94
 39  08:37:30.711  08:37:45.908  28127.00  28128.00  28117.25  28117.75  99
 40  08:37:46.486  08:37:48.273  28116.50  28118.25  28110.50  28113.75  117
 41  08:37:48.459  08:38:01.618  28114.00  28114.00  28103.50  28103.50  87
 42  08:38:01.757  08:38:19.112  28102.50  28107.25  28101.00  28105.75  88
 43  08:38:19.171  08:38:43.565  28106.50  28110.25  28105.25  28110.25  83
 44  08:38:43.565  08:38:50.832  28110.50  28114.75  28101.00  28101.00  145
 45  08:38:50.834  08:38:50.889  28102.50  28103.25  28098.25  28102.25  100
 46  08:38:50.890  08:38:50.919  28101.50  28103.75  28095.00  28102.50  120
 47  08:38:50.919  08:38:50.933  28103.75  28106.75  28092.00  28093.75  126
 48  08:38:50.933  08:38:53.611  28092.00  28102.50  28091.00  28098.25  91
 49  08:38:53.611  08:39:06.399  28098.00  28102.00  28096.25  28099.25  92
```

#### dol_120
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:03.091  28088.00  28088.00  28074.00  28074.00  93
  1  08:30:03.162  08:30:07.660  28072.50  28089.50  28071.75  28081.75  87
  2  08:30:07.661  08:30:24.392  28082.25  28086.25  28076.00  28085.00  86
  3  08:30:24.392  08:30:33.729  28084.75  28099.00  28084.75  28096.75  86
  4  08:30:33.798  08:30:35.464  28097.50  28103.25  28096.75  28103.25  86
  5  08:30:35.492  08:30:40.053  28103.50  28107.00  28102.00  28104.50  86
  6  08:30:40.069  08:30:44.351  28105.25  28113.00  28101.75  28112.25  86
  7  08:30:44.352  08:30:48.378  28112.25  28116.00  28109.25  28110.50  86
  8  08:30:48.729  08:30:57.449  28111.00  28112.00  28098.00  28099.75  86
  9  08:30:57.525  08:31:09.697  28100.50  28110.50  28099.75  28108.75  86
 10  08:31:09.698  08:31:28.670  28108.25  28109.00  28101.50  28106.75  86
 11  08:31:28.670  08:31:39.073  28107.00  28107.25  28091.50  28094.00  86
 12  08:31:39.073  08:31:54.783  28094.25  28106.25  28092.75  28103.25  86
 13  08:31:55.253  08:32:15.699  28103.25  28114.50  28101.00  28114.50  87
 14  08:32:15.699  08:32:22.149  28114.50  28122.50  28112.50  28121.00  86
 15  08:32:22.288  08:32:29.899  28122.00  28126.00  28121.50  28122.50  86
 16  08:32:30.021  08:32:32.407  28122.75  28127.75  28122.25  28127.75  87
 17  08:32:32.407  08:32:36.310  28128.00  28132.00  28125.25  28129.25  86
 18  08:32:36.310  08:32:43.708  28129.50  28129.50  28117.50  28117.50  86
 19  08:32:43.974  08:33:03.061  28119.75  28132.00  28119.75  28131.25  86
 20  08:33:03.114  08:33:09.822  28131.50  28133.50  28119.25  28125.75  86
 21  08:33:09.822  08:33:19.421  28126.00  28132.50  28123.25  28130.25  86
 22  08:33:19.421  08:33:20.451  28130.00  28133.25  28127.50  28133.25  86
 23  08:33:20.451  08:33:29.144  28133.50  28137.00  28130.25  28133.25  86
 24  08:33:29.733  08:33:45.750  28133.00  28133.50  28129.00  28133.50  86
 25  08:33:45.845  08:34:03.269  28132.25  28132.25  28122.50  28123.75  86
 26  08:34:03.355  08:34:11.385  28123.75  28130.00  28123.50  28129.00  86
 27  08:34:11.663  08:34:32.341  28128.50  28135.25  28126.00  28132.75  87
 28  08:34:32.458  08:34:42.767  28132.50  28139.00  28132.25  28133.50  86
 29  08:34:42.804  08:35:00.820  28133.75  28134.00  28128.00  28134.00  86
 30  08:35:02.020  08:35:15.532  28134.50  28135.75  28126.25  28131.00  88
 31  08:35:15.532  08:35:27.933  28130.75  28134.75  28128.25  28131.50  86
 32  08:35:27.933  08:35:37.823  28131.25  28134.75  28128.25  28128.25  86
 33  08:35:37.823  08:35:50.220  28128.00  28130.50  28122.50  28125.75  86
 34  08:35:50.470  08:35:55.782  28125.00  28125.75  28113.00  28113.00  86
 35  08:35:55.891  08:36:00.153  28113.75  28114.50  28109.00  28112.00  86
 36  08:36:00.153  08:36:06.420  28111.75  28112.50  28103.00  28104.00  86
 37  08:36:06.570  08:36:12.088  28103.50  28103.75  28097.00  28100.75  86
 38  08:36:12.106  08:36:17.695  28100.50  28103.75  28095.75  28103.25  86
 39  08:36:17.828  08:36:23.083  28103.00  28109.00  28098.50  28109.00  86
 40  08:36:23.235  08:36:34.059  28110.00  28110.00  28100.00  28102.50  86
 41  08:36:34.059  08:36:46.815  28102.50  28111.75  28101.25  28108.25  87
 42  08:36:46.815  08:36:54.040  28108.00  28115.25  28105.50  28114.00  86
 43  08:36:54.042  08:37:10.182  28113.75  28120.75  28108.50  28119.75  86
 44  08:37:10.447  08:37:22.156  28119.50  28123.50  28116.25  28121.00  86
 45  08:37:22.156  08:37:25.034  28121.00  28121.00  28118.25  28121.00  86
 46  08:37:25.034  08:37:30.869  28120.75  28128.25  28119.00  28126.00  86
 47  08:37:31.280  08:37:44.535  28125.25  28127.00  28117.50  28117.50  87
 48  08:37:44.535  08:37:47.721  28117.25  28118.75  28113.75  28113.75  86
 49  08:37:47.721  08:37:55.705  28113.75  28114.00  28107.25  28109.00  86
```

#### tib_100
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:32:31.591  28088.00  28126.00  28071.75  28123.75  1414
  1  08:32:31.591  08:32:32.407  28124.00  28126.25  28124.00  28126.25  40
  2  08:32:32.407  08:32:33.970  28126.50  28130.75  28125.25  28130.75  58
  3  08:32:33.983  08:34:03.793  28131.00  28137.00  28117.50  28123.50  744
  4  08:34:03.793  08:34:10.364  28123.50  28128.00  28123.50  28126.75  64
  5  08:34:10.470  08:34:31.322  28127.50  28134.50  28126.00  28134.50  74
  6  08:34:31.327  08:34:32.458  28135.00  28135.25  28132.25  28132.25  27
  7  08:34:33.053  08:34:37.925  28134.50  28137.75  28134.50  28137.75  40
  8  08:34:37.925  08:34:42.076  28138.00  28139.00  28134.00  28134.00  38
  9  08:34:42.076  08:34:44.196  28134.00  28134.00  28130.00  28130.00  18
 10  08:34:44.474  08:34:53.996  28128.25  28134.00  28128.00  28130.00  56
 11  08:34:54.599  08:35:14.534  28129.50  28135.75  28126.25  28128.00  76
 12  08:35:14.534  08:35:15.532  28127.75  28131.00  28127.25  28131.00  24
 13  08:35:15.532  08:35:17.910  28131.00  28131.00  28129.25  28130.00  38
 14  08:35:17.972  08:35:29.016  28129.50  28134.75  28128.25  28131.00  64
 15  08:35:29.694  08:35:37.831  28129.75  28134.75  28128.00  28128.75  86
 16  08:35:37.837  08:35:51.611  28128.25  28130.50  28122.50  28122.75  97
 17  08:35:51.611  08:35:53.462  28122.25  28123.25  28115.75  28115.75  45
 18  08:35:53.469  08:35:58.598  28115.50  28116.00  28109.25  28109.25  75
 19  08:35:58.598  08:36:03.146  28109.00  28113.75  28106.25  28106.25  76
 20  08:36:03.249  08:36:10.810  28108.25  28108.75  28098.00  28099.25  103
 21  08:36:10.866  08:36:20.054  28098.75  28103.75  28095.75  28102.25  154
 22  08:36:20.240  08:36:22.872  28102.50  28107.50  28102.50  28107.50  38
 23  08:36:22.872  08:36:25.240  28108.00  28110.00  28100.25  28100.25  29
 24  08:36:25.241  08:36:34.059  28100.00  28105.50  28100.00  28102.50  65
 25  08:36:34.239  08:36:44.999  28103.25  28111.75  28101.25  28109.00  56
 26  08:36:44.999  08:36:46.815  28109.25  28110.75  28107.00  28107.00  55
 27  08:36:46.815  08:36:52.978  28107.75  28111.00  28105.50  28111.00  26
 28  08:36:53.003  08:36:53.511  28112.00  28114.50  28112.00  28114.25  16
 29  08:36:53.723  08:36:58.899  28115.00  28115.25  28110.50  28111.75  32
 30  08:36:59.382  08:37:08.704  28111.75  28117.00  28108.50  28116.25  52
 31  08:37:09.162  08:37:22.157  28115.75  28123.50  28115.75  28121.00  124
 32  08:37:22.157  08:37:25.034  28120.75  28121.00  28118.25  28121.00  66
 33  08:37:25.034  08:37:29.291  28120.75  28122.00  28119.00  28122.00  50
 34  08:37:29.291  08:38:50.843  28121.25  28128.25  28100.00  28100.00  668
 35  08:38:50.843  08:38:50.879  28100.00  28101.50  28098.25  28100.50  47
 36  08:38:50.879  08:38:50.904  28099.50  28102.75  28097.75  28097.75  64
 37  08:38:50.904  08:38:50.905  28097.25  28100.25  28095.00  28095.00  15
 38  08:38:50.905  08:38:50.917  28095.00  28102.00  28095.00  28102.00  50
 39  08:38:50.917  08:38:50.918  28102.25  28103.50  28101.50  28101.50  19
 40  08:38:50.918  08:38:50.919  28101.75  28104.25  28101.75  28104.25  15
 41  08:38:50.919  08:38:50.928  28104.75  28106.75  28098.00  28098.00  44
 42  08:38:50.928  08:38:50.930  28097.75  28097.75  28094.25  28094.25  44
 43  08:38:50.930  08:38:50.933  28093.75  28098.00  28091.75  28091.75  32
 44  08:38:50.933  08:38:51.557  28091.50  28101.50  28091.00  28101.25  43
 45  08:38:51.588  08:38:53.915  28100.75  28102.50  28097.25  28100.25  58
 46  08:38:54.041  08:39:00.195  28101.25  28102.00  28098.00  28099.25  46
 47  08:39:00.219  08:39:06.533  28099.50  28100.25  28096.25  28100.25  38
 48  08:39:06.551  08:39:09.501  28100.50  28102.00  28098.00  28102.00  18
 49  08:39:09.501  08:39:28.720  28102.25  28109.25  28102.25  28108.75  108
```

#### vib_100
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:32:32.407  28088.00  28126.00  28071.75  28125.50  1444
  1  08:32:32.407  08:32:33.044  28125.75  28129.00  28125.25  28129.00  43
  2  08:32:33.199  08:33:20.452  28127.75  28133.50  28117.50  28133.50  504
  3  08:33:20.452  08:33:47.746  28133.50  28137.00  28123.25  28123.25  187
  4  08:33:47.819  08:34:03.355  28123.25  28130.75  28122.50  28123.50  70
  5  08:34:03.648  08:34:08.488  28124.75  28125.75  28123.50  28124.75  49
  6  08:34:08.488  08:34:10.470  28125.00  28128.00  28125.00  28127.50  24
  7  08:34:10.562  08:34:38.735  28127.75  28138.50  28126.00  28138.00  152
  8  08:34:38.735  08:35:05.842  28138.25  28139.00  28128.00  28129.25  144
  9  08:35:05.843  08:35:14.534  28129.75  28130.50  28126.25  28127.50  37
 10  08:35:14.534  08:35:15.532  28127.25  28131.00  28127.25  28131.00  18
 11  08:35:15.532  08:35:15.532  28131.00  28131.00  28130.75  28131.00  15
 12  08:35:15.533  08:35:15.533  28130.75  28131.00  28130.50  28131.00  19
 13  08:35:15.596  08:35:27.863  28129.25  28134.75  28128.25  28133.00  57
 14  08:35:27.933  08:35:30.498  28131.50  28132.50  28128.25  28128.25  23
 15  08:35:30.528  08:35:36.220  28128.25  28134.50  28128.25  28134.50  27
 16  08:35:36.220  08:35:37.823  28134.75  28134.75  28129.00  28129.00  28
 17  08:35:37.823  08:35:37.953  28128.75  28130.50  28128.00  28129.00  37
 18  08:35:37.953  08:35:51.611  28129.00  28129.00  28122.25  28122.25  81
 19  08:35:51.618  08:35:53.042  28122.00  28123.25  28119.25  28119.25  31
 20  08:35:53.043  08:35:57.990  28119.25  28119.75  28110.25  28110.50  79
 21  08:35:57.990  08:36:00.153  28110.25  28113.75  28109.00  28112.25  36
 22  08:36:00.153  08:36:09.253  28112.00  28112.50  28098.00  28098.25  133
 23  08:36:09.253  08:36:22.812  28098.00  28105.75  28095.75  28105.75  199
 24  08:36:22.812  08:36:22.872  28106.00  28107.50  28106.00  28107.50  12
 25  08:36:22.872  08:36:25.581  28108.00  28110.00  28100.00  28101.00  45
 26  08:36:26.305  08:36:30.189  28101.00  28105.50  28101.00  28103.75  30
 27  08:36:31.344  08:36:46.815  28104.75  28111.75  28101.25  28108.75  99
 28  08:36:46.815  08:36:46.815  28108.25  28108.25  28107.75  28108.00  25
 29  08:36:46.815  08:36:53.025  28108.00  28113.00  28105.50  28113.00  40
 30  08:36:53.025  08:36:54.035  28112.25  28115.25  28112.25  28114.75  23
 31  08:36:54.040  08:37:08.324  28114.00  28116.50  28108.50  28116.50  65
 32  08:37:08.324  08:37:09.848  28116.75  28120.50  28115.75  28120.50  16
 33  08:37:09.991  08:37:22.158  28119.50  28123.50  28116.25  28120.75  120
 34  08:37:22.158  08:37:25.034  28120.00  28121.00  28118.25  28121.00  56
 35  08:37:25.034  08:37:29.300  28121.00  28124.50  28119.00  28124.50  60
 36  08:37:29.301  08:38:50.829  28124.50  28128.25  28101.00  28106.00  563
 37  08:38:50.829  08:38:50.829  28105.75  28105.75  28104.75  28104.75  14
 38  08:38:50.829  08:38:50.829  28104.50  28104.50  28103.50  28103.50  17
 39  08:38:50.829  08:38:50.906  28103.25  28103.25  28095.00  28096.00  205
 40  08:38:50.906  08:38:50.918  28095.75  28102.50  28095.25  28102.50  42
 41  08:38:50.918  08:38:50.918  28102.75  28103.50  28101.50  28101.50  14
 42  08:38:50.918  08:38:50.919  28101.75  28104.25  28101.75  28104.25  14
 43  08:38:50.919  08:38:50.929  28104.25  28106.75  28097.00  28097.00  53
 44  08:38:50.929  08:38:50.930  28096.75  28097.75  28094.50  28094.50  34
 45  08:38:50.930  08:38:50.931  28094.25  28098.00  28092.75  28097.75  16
 46  08:38:50.932  08:38:52.884  28096.75  28102.50  28091.00  28102.50  86
 47  08:38:52.892  08:39:00.577  28101.50  28102.00  28097.25  28097.50  82
 48  08:39:00.618  08:39:06.533  28096.50  28100.00  28096.25  28100.00  34
 49  08:39:06.533  08:39:09.501  28100.25  28102.00  28098.00  28102.00  19
```

#### dib_100
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:32:32.407  28088.00  28126.00  28071.75  28125.50  1444
  1  08:32:32.407  08:32:33.044  28125.75  28129.00  28125.25  28129.00  43
  2  08:32:33.199  08:33:20.452  28127.75  28133.50  28117.50  28133.50  504
  3  08:33:20.452  08:33:47.746  28133.50  28137.00  28123.25  28123.25  187
  4  08:33:47.819  08:34:03.355  28123.25  28130.75  28122.50  28123.50  70
  5  08:34:03.648  08:34:08.488  28124.75  28125.75  28123.50  28124.75  49
  6  08:34:08.488  08:34:10.470  28125.00  28128.00  28125.00  28127.50  24
  7  08:34:10.562  08:34:38.735  28127.75  28138.50  28126.00  28138.00  152
  8  08:34:38.735  08:35:05.842  28138.25  28139.00  28128.00  28129.25  144
  9  08:35:05.843  08:35:14.534  28129.75  28130.50  28126.25  28127.50  37
 10  08:35:14.534  08:35:15.532  28127.25  28131.00  28127.25  28131.00  18
 11  08:35:15.532  08:35:15.532  28131.00  28131.00  28130.75  28131.00  15
 12  08:35:15.533  08:35:15.533  28130.75  28131.00  28130.50  28131.00  19
 13  08:35:15.596  08:35:27.863  28129.25  28134.75  28128.25  28133.00  57
 14  08:35:27.933  08:35:30.498  28131.50  28132.50  28128.25  28128.25  23
 15  08:35:30.528  08:35:36.220  28128.25  28134.50  28128.25  28134.50  27
 16  08:35:36.220  08:35:37.823  28134.75  28134.75  28129.00  28129.00  28
 17  08:35:37.823  08:35:37.953  28128.75  28130.50  28128.00  28129.00  37
 18  08:35:37.953  08:35:51.611  28129.00  28129.00  28122.25  28122.25  81
 19  08:35:51.618  08:35:53.042  28122.00  28123.25  28119.25  28119.25  31
 20  08:35:53.043  08:35:57.990  28119.25  28119.75  28110.25  28110.50  79
 21  08:35:57.990  08:36:00.153  28110.25  28113.75  28109.00  28112.25  36
 22  08:36:00.153  08:36:09.253  28112.00  28112.50  28098.00  28098.25  133
 23  08:36:09.253  08:36:22.812  28098.00  28105.75  28095.75  28105.75  199
 24  08:36:22.812  08:36:22.872  28106.00  28107.50  28106.00  28107.50  12
 25  08:36:22.872  08:36:25.581  28108.00  28110.00  28100.00  28101.00  45
 26  08:36:26.305  08:36:30.189  28101.00  28105.50  28101.00  28103.75  30
 27  08:36:31.344  08:36:46.815  28104.75  28111.75  28101.25  28108.75  99
 28  08:36:46.815  08:36:46.815  28108.25  28108.25  28107.75  28108.00  25
 29  08:36:46.815  08:36:53.025  28108.00  28113.00  28105.50  28113.00  40
 30  08:36:53.025  08:36:54.035  28112.25  28115.25  28112.25  28114.75  23
 31  08:36:54.040  08:37:08.324  28114.00  28116.50  28108.50  28116.50  65
 32  08:37:08.324  08:37:09.848  28116.75  28120.50  28115.75  28120.50  16
 33  08:37:09.991  08:37:22.158  28119.50  28123.50  28116.25  28120.75  120
 34  08:37:22.158  08:37:25.034  28120.00  28121.00  28118.25  28121.00  56
 35  08:37:25.034  08:37:29.300  28121.00  28124.50  28119.00  28124.50  60
 36  08:37:29.301  08:38:50.829  28124.50  28128.25  28101.00  28106.00  563
 37  08:38:50.829  08:38:50.829  28105.75  28105.75  28104.75  28104.75  14
 38  08:38:50.829  08:38:50.829  28104.50  28104.50  28103.50  28103.50  17
 39  08:38:50.829  08:38:50.906  28103.25  28103.25  28095.00  28096.00  205
 40  08:38:50.906  08:38:50.918  28095.75  28102.50  28095.25  28102.50  42
 41  08:38:50.918  08:38:50.918  28102.75  28103.50  28101.50  28101.50  14
 42  08:38:50.918  08:38:50.919  28101.75  28104.25  28101.75  28104.25  14
 43  08:38:50.919  08:38:50.929  28104.25  28106.75  28097.00  28097.00  53
 44  08:38:50.929  08:38:50.930  28096.75  28097.75  28094.50  28094.50  34
 45  08:38:50.930  08:38:50.931  28094.25  28098.00  28092.75  28097.75  16
 46  08:38:50.932  08:38:52.884  28096.75  28102.50  28091.00  28102.50  86
 47  08:38:52.892  08:39:00.577  28101.50  28102.00  28097.25  28097.50  82
 48  08:39:00.618  08:39:06.533  28096.50  28100.00  28096.25  28100.00  34
 49  08:39:06.533  08:39:09.501  28100.25  28102.00  28098.00  28102.00  19
```

#### trb_100
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:11.495  28088.00  28089.50  28071.75  28083.25  205
  1  08:30:11.495  08:30:29.019  28083.25  28099.00  28076.00  28092.75  122
  2  08:30:29.207  08:30:36.262  28090.75  28104.25  28090.75  28104.25  133
  3  08:30:36.262  08:30:44.267  28104.50  28113.00  28101.75  28113.00  148
  4  08:30:44.351  08:30:49.955  28112.50  28116.00  28108.75  28110.50  106
  5  08:30:49.988  08:31:02.971  28110.75  28111.00  28098.00  28105.75  118
  6  08:31:03.135  08:31:28.670  28107.50  28110.50  28101.50  28106.75  122
  7  08:31:28.670  08:31:39.926  28107.00  28107.25  28091.50  28094.50  90
  8  08:31:40.201  08:32:08.583  28093.25  28109.75  28092.75  28109.75  136
  9  08:32:08.816  08:32:21.403  28110.00  28120.25  28107.00  28120.25  94
 10  08:32:21.403  08:32:27.480  28120.50  28126.00  28120.00  28122.50  92
 11  08:32:27.501  08:32:33.044  28123.25  28129.00  28122.25  28129.00  119
 12  08:32:33.044  08:32:45.513  28129.00  28132.00  28117.50  28121.50  166
 13  08:32:47.207  08:33:07.889  28122.50  28133.50  28119.75  28123.50  128
 14  08:33:08.001  08:33:19.421  28123.25  28132.50  28119.25  28129.75  126
 15  08:33:19.421  08:33:25.718  28129.50  28137.00  28127.50  28133.50  124
 16  08:33:25.788  08:33:45.750  28133.75  28135.50  28129.00  28133.50  129
 17  08:33:45.750  08:34:03.792  28133.50  28133.50  28122.50  28123.50  97
 18  08:34:03.793  08:34:30.365  28123.50  28132.00  28123.50  28132.00  132
 19  08:34:30.365  08:34:42.076  28132.00  28139.00  28132.00  28134.00  113
 20  08:34:42.170  08:35:05.842  28134.00  28135.75  28128.00  28129.25  117
 21  08:35:05.843  08:35:30.052  28129.75  28134.75  28126.25  28129.50  161
 22  08:35:30.052  08:35:45.042  28130.00  28134.75  28122.50  28125.50  139
 23  08:35:46.606  08:35:55.183  28126.25  28126.50  28113.50  28113.50  101
 24  08:35:55.185  08:36:03.146  28113.75  28114.50  28106.25  28106.25  136
 25  08:36:03.249  08:36:11.241  28108.25  28108.75  28097.00  28097.75  111
 26  08:36:11.261  08:36:18.092  28098.00  28103.75  28095.75  28102.75  107
 27  08:36:18.229  08:36:25.256  28102.25  28110.00  28098.50  28100.50  112
 28  08:36:25.263  08:36:42.661  28100.00  28110.25  28100.00  28109.50  109
 29  08:36:43.160  08:36:54.042  28111.25  28115.25  28105.50  28113.75  120
 30  08:36:54.141  08:37:13.403  28113.75  28122.00  28108.50  28122.00  108
 31  08:37:13.502  08:37:22.168  28121.25  28123.50  28116.25  28119.00  115
 32  08:37:22.233  08:37:29.300  28119.50  28124.25  28118.25  28124.25  91
 33  08:37:29.300  08:37:47.714  28124.50  28128.25  28116.00  28116.25  163
 34  08:37:47.714  08:37:57.578  28116.25  28116.25  28107.25  28107.75  135
 35  08:37:57.578  08:38:16.178  28107.50  28110.00  28101.00  28102.50  103
 36  08:38:16.178  08:38:42.376  28102.25  28109.75  28101.75  28108.75  93
 37  08:38:42.377  08:38:50.832  28109.00  28114.75  28101.25  28103.25  148
 38  08:38:50.832  08:38:50.904  28101.00  28103.25  28097.75  28097.75  130
 39  08:38:50.904  08:38:50.926  28097.25  28106.75  28095.00  28104.50  121
 40  08:38:50.926  08:38:51.069  28101.00  28101.50  28091.00  28099.00  125
 41  08:38:51.070  08:38:57.955  28099.50  28102.50  28097.25  28101.25  109
 42  08:38:58.489  08:39:12.777  28101.75  28106.75  28096.25  28105.00  98
 43  08:39:12.777  08:39:35.621  28105.00  28111.75  28104.75  28110.50  113
 44  08:39:36.745  08:40:01.301  28112.00  28114.25  28108.75  28112.00  93
 45  08:40:01.301  08:40:22.781  28112.25  28119.50  28108.75  28118.75  123
 46  08:40:22.906  08:40:53.699  28119.00  28120.75  28108.50  28108.75  159
 47  08:40:54.065  08:41:23.436  28108.00  28109.75  28102.25  28105.00  153
 48  08:41:23.436  08:41:46.883  28105.25  28108.25  28098.00  28099.25  129
 49  08:41:47.041  08:42:02.205  28099.25  28101.50  28095.25  28101.50  131
```

#### vrb_100
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:31.313  28088.00  28099.00  28071.75  28092.75  348
  1  08:30:32.146  08:30:35.413  28095.00  28102.75  28095.00  28102.75  87
  2  08:30:35.464  08:30:42.111  28103.00  28107.25  28101.75  28105.00  151
  3  08:30:42.209  08:30:52.200  28105.75  28116.00  28105.25  28108.50  158
  4  08:30:52.399  08:31:09.747  28107.25  28110.50  28098.00  28108.25  129
  5  08:31:10.179  08:31:34.332  28109.00  28109.00  28098.00  28098.00  120
  6  08:31:34.332  08:31:56.584  28097.75  28106.25  28091.50  28103.00  135
  7  08:31:56.585  08:32:19.096  28103.25  28117.25  28101.00  28114.25  115
  8  08:32:19.158  08:32:23.175  28114.75  28124.00  28114.75  28124.00  84
  9  08:32:23.248  08:32:32.407  28123.00  28126.00  28121.50  28125.25  114
 10  08:32:32.407  08:32:35.860  28125.50  28132.00  28125.25  28130.50  103
 11  08:32:35.862  08:33:02.707  28129.50  28132.00  28117.50  28131.25  184
 12  08:33:02.819  08:33:18.924  28130.50  28133.50  28119.25  28132.00  156
 13  08:33:18.924  08:33:20.451  28131.75  28133.50  28127.50  28133.50  106
 14  08:33:20.452  08:33:41.757  28133.50  28137.00  28129.00  28131.75  149
 15  08:33:41.760  08:34:03.786  28132.25  28133.50  28122.50  28123.75  112
 16  08:34:03.792  08:34:20.030  28123.50  28130.50  28123.50  28127.25  106
 17  08:34:20.300  08:34:39.226  28126.25  28138.50  28126.00  28138.00  120
 18  08:34:39.250  08:35:05.842  28138.25  28139.00  28128.00  28129.75  137
 19  08:35:05.842  08:35:18.595  28129.50  28131.00  28126.25  28129.00  106
 20  08:35:19.201  08:35:37.823  28128.25  28134.75  28128.25  28129.00  121
 21  08:35:37.823  08:35:51.610  28128.75  28130.50  28122.50  28123.25  116
 22  08:35:51.611  08:35:57.990  28122.75  28123.25  28110.25  28110.75  111
 23  08:35:57.990  08:36:04.931  28110.50  28113.75  28105.75  28105.75  104
 24  08:36:04.931  08:36:14.836  28105.50  28106.25  28095.75  28096.75  157
 25  08:36:14.836  08:36:22.872  28096.75  28107.50  28096.75  28107.50  120
 26  08:36:22.872  08:36:35.340  28108.00  28110.00  28100.00  28105.75  100
 27  08:36:35.341  08:36:50.347  28105.50  28111.75  28101.25  28109.00  126
 28  08:36:50.488  08:37:08.216  28109.75  28115.50  28108.50  28115.50  98
 29  08:37:08.218  08:37:22.157  28116.00  28123.50  28115.75  28121.00  116
 30  08:37:22.157  08:37:25.966  28121.00  28121.00  28118.25  28121.00  95
 31  08:37:25.966  08:37:37.026  28121.00  28128.25  28119.00  28123.25  116
 32  08:37:37.206  08:37:47.729  28122.50  28122.50  28112.00  28112.00  138
 33  08:37:47.731  08:38:02.860  28111.75  28114.00  28102.25  28104.00  132
 34  08:38:02.860  08:38:32.969  28104.00  28109.75  28101.00  28106.50  121
 35  08:38:36.121  08:38:50.829  28108.50  28114.75  28105.75  28106.00  100
 36  08:38:50.829  08:38:50.842  28105.75  28105.75  28100.00  28100.00  95
 37  08:38:50.843  08:38:50.906  28100.00  28102.75  28095.00  28097.25  135
 38  08:38:50.906  08:38:50.922  28097.25  28106.75  28095.00  28105.75  96
 39  08:38:50.924  08:38:50.933  28102.75  28104.50  28092.75  28095.00  94
 40  08:38:50.933  08:38:57.955  28092.25  28102.50  28091.00  28101.25  143
 41  08:38:58.489  08:39:16.083  28101.75  28107.25  28096.25  28105.50  117
 42  08:39:18.139  08:39:41.869  28106.50  28112.50  28105.50  28111.25  112
 43  08:39:42.391  08:40:10.261  28110.50  28114.25  28108.75  28109.00  102
 44  08:40:10.261  08:40:20.909  28109.25  28119.50  28109.25  28119.50  92
 45  08:40:21.099  08:40:48.500  28117.50  28120.75  28110.75  28110.75  143
 46  08:40:48.500  08:41:18.929  28111.00  28111.00  28102.75  28106.75  151
 47  08:41:18.930  08:41:39.575  28106.50  28108.25  28102.25  28106.25  117
 48  08:41:39.660  08:41:59.868  28105.50  28105.50  28095.25  28096.00  149
 49  08:41:59.869  08:42:21.121  28095.75  28109.50  28095.75  28105.50  133
```

#### drb_100
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:31.313  28088.00  28099.00  28071.75  28093.00  347
  1  08:30:31.313  08:30:35.413  28092.75  28102.75  28092.75  28102.75  88
  2  08:30:35.464  08:30:42.111  28103.00  28107.25  28101.75  28105.00  151
  3  08:30:42.209  08:30:52.200  28105.75  28116.00  28105.25  28108.50  158
  4  08:30:52.399  08:31:09.747  28107.25  28110.50  28098.00  28108.25  129
  5  08:31:10.179  08:31:34.332  28109.00  28109.00  28098.00  28098.00  120
  6  08:31:34.332  08:31:56.584  28097.75  28106.25  28091.50  28103.00  135
  7  08:31:56.585  08:32:19.096  28103.25  28117.25  28101.00  28114.25  115
  8  08:32:19.158  08:32:23.175  28114.75  28124.00  28114.75  28124.00  84
  9  08:32:23.248  08:32:32.407  28123.00  28126.00  28121.50  28125.25  114
 10  08:32:32.407  08:32:35.860  28125.50  28132.00  28125.25  28130.50  103
 11  08:32:35.862  08:33:02.707  28129.50  28132.00  28117.50  28131.25  184
 12  08:33:02.819  08:33:18.924  28130.50  28133.50  28119.25  28132.00  156
 13  08:33:18.924  08:33:20.451  28131.75  28133.50  28127.50  28133.50  106
 14  08:33:20.452  08:33:41.757  28133.50  28137.00  28129.00  28131.75  149
 15  08:33:41.760  08:34:03.786  28132.25  28133.50  28122.50  28123.75  112
 16  08:34:03.792  08:34:20.030  28123.50  28130.50  28123.50  28127.25  106
 17  08:34:20.300  08:34:39.226  28126.25  28138.50  28126.00  28138.00  120
 18  08:34:39.250  08:35:05.842  28138.25  28139.00  28128.00  28129.75  137
 19  08:35:05.842  08:35:18.595  28129.50  28131.00  28126.25  28129.00  106
 20  08:35:19.201  08:35:37.823  28128.25  28134.75  28128.25  28129.00  121
 21  08:35:37.823  08:35:51.610  28128.75  28130.50  28122.50  28123.25  116
 22  08:35:51.611  08:35:57.990  28122.75  28123.25  28110.25  28110.75  111
 23  08:35:57.990  08:36:04.931  28110.50  28113.75  28105.75  28105.75  104
 24  08:36:04.931  08:36:14.836  28105.50  28106.25  28095.75  28096.75  157
 25  08:36:14.836  08:36:22.872  28096.75  28107.50  28096.75  28107.50  120
 26  08:36:22.872  08:36:35.340  28108.00  28110.00  28100.00  28105.75  100
 27  08:36:35.341  08:36:50.347  28105.50  28111.75  28101.25  28109.00  126
 28  08:36:50.488  08:37:08.216  28109.75  28115.50  28108.50  28115.50  98
 29  08:37:08.218  08:37:22.157  28116.00  28123.50  28115.75  28121.00  116
 30  08:37:22.157  08:37:25.966  28121.00  28121.00  28118.25  28121.00  95
 31  08:37:25.966  08:37:37.026  28121.00  28128.25  28119.00  28123.25  116
 32  08:37:37.206  08:37:47.729  28122.50  28122.50  28112.00  28112.00  138
 33  08:37:47.731  08:38:02.860  28111.75  28114.00  28102.25  28104.00  132
 34  08:38:02.860  08:38:32.969  28104.00  28109.75  28101.00  28106.50  121
 35  08:38:36.121  08:38:50.829  28108.50  28114.75  28105.75  28106.00  100
 36  08:38:50.829  08:38:50.842  28105.75  28105.75  28100.00  28100.00  95
 37  08:38:50.843  08:38:50.906  28100.00  28102.75  28095.00  28097.25  135
 38  08:38:50.906  08:38:50.922  28097.25  28106.75  28095.00  28105.75  96
 39  08:38:50.924  08:38:50.933  28102.75  28104.50  28092.75  28095.00  94
 40  08:38:50.933  08:38:57.955  28092.25  28102.50  28091.00  28101.25  143
 41  08:38:58.489  08:39:16.083  28101.75  28107.25  28096.25  28105.50  117
 42  08:39:18.139  08:39:41.869  28106.50  28112.50  28105.50  28111.25  112
 43  08:39:42.391  08:40:10.261  28110.50  28114.25  28108.75  28109.00  102
 44  08:40:10.261  08:40:20.909  28109.25  28119.50  28109.25  28119.50  92
 45  08:40:21.099  08:40:48.500  28117.50  28120.75  28110.75  28110.75  143
 46  08:40:48.500  08:41:18.929  28111.00  28111.00  28102.75  28106.75  151
 47  08:41:18.930  08:41:39.575  28106.50  28108.25  28102.25  28106.25  117
 48  08:41:39.660  08:41:59.868  28105.50  28105.50  28095.25  28096.00  149
 49  08:41:59.869  08:42:21.121  28095.75  28109.50  28095.75  28105.50  133
```

#### dlt_60
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:03.090  28088.00  28088.00  28074.00  28074.00  71
  1  08:30:03.091  08:30:34.744  28074.25  28099.75  28071.75  28099.75  334
  2  08:30:34.745  08:30:45.089  28100.00  28115.00  28100.00  28115.00  228
  3  08:30:45.089  08:32:30.021  28115.25  28126.00  28091.50  28123.50  759
  4  08:32:30.021  08:32:32.407  28123.75  28127.25  28122.25  28127.25  74
  5  08:32:32.407  08:33:20.451  28127.50  28133.50  28117.50  28131.75  511
  6  08:33:20.451  08:35:55.350  28132.00  28139.00  28113.25  28113.25  1044
  7  08:35:55.437  08:36:03.146  28113.25  28114.50  28106.50  28106.50  130
  8  08:36:03.146  08:37:09.223  28106.25  28117.50  28095.75  28117.50  632
  9  08:37:09.223  08:37:26.011  28117.75  28123.50  28116.25  28121.00  208
 10  08:37:26.011  08:38:50.831  28121.00  28128.25  28101.00  28101.25  650
 11  08:38:50.831  08:39:44.707  28102.50  28113.25  28091.00  28112.75  756
 12  08:39:46.839  08:40:17.163  28113.00  28116.25  28108.75  28116.25  139
 13  08:40:17.163  08:41:27.379  28116.25  28120.75  28102.25  28103.75  394
 14  08:41:27.465  08:42:49.600  28103.25  28127.25  28095.25  28127.25  570
 15  08:42:49.610  08:43:05.396  28128.00  28140.00  28128.00  28140.00  292
 16  08:43:05.402  08:43:18.549  28140.00  28147.50  28137.50  28147.50  258
 17  08:43:18.551  08:43:20.743  28148.00  28152.00  28147.50  28152.00  94
 18  08:43:20.743  08:44:15.177  28152.25  28164.75  28142.00  28164.75  682
 19  08:44:15.177  08:44:30.278  28165.00  28165.50  28144.25  28144.25  267
 20  08:44:30.280  08:45:53.176  28145.00  28152.25  28128.50  28128.50  533
 21  08:45:53.176  08:46:45.969  28128.25  28135.00  28121.25  28121.75  330
 22  08:46:45.999  08:47:38.625  28122.00  28141.00  28120.50  28141.00  275
 23  08:47:38.737  08:48:12.343  28140.50  28151.75  28137.25  28137.25  358
 24  08:48:12.343  08:48:14.149  28137.00  28142.00  28131.50  28131.50  98
 25  08:48:14.149  08:48:14.676  28131.25  28132.50  28118.00  28118.00  172
 26  08:48:14.676  08:48:14.834  28118.00  28120.00  28110.25  28110.25  155
 27  08:48:14.834  08:48:15.189  28110.00  28114.50  28104.00  28104.00  134
 28  08:48:15.189  08:48:15.256  28103.75  28108.00  28095.00  28095.00  71
 29  08:48:15.256  08:48:15.520  28094.75  28102.00  28087.25  28087.25  140
 30  08:48:15.520  08:48:15.520  28086.75  28086.75  28080.00  28080.00  135
 31  08:48:15.520  08:48:15.523  28080.00  28088.25  28080.00  28080.00  125
 32  08:48:15.526  08:48:16.241  28087.00  28090.50  28078.00  28079.00  212
 33  08:48:16.241  08:48:16.273  28078.75  28078.75  28063.00  28063.00  97
 34  08:48:16.273  08:48:17.891  28062.75  28072.50  28055.50  28072.50  426
 35  08:48:17.892  08:48:19.387  28073.75  28090.50  28067.75  28089.75  123
 36  08:48:19.387  08:48:23.741  28091.00  28095.50  28055.00  28087.75  396
 37  08:48:23.741  08:48:23.880  28088.00  28100.00  28087.50  28097.25  114
 38  08:48:23.880  08:48:26.642  28098.00  28118.00  28095.25  28118.00  352
 39  08:48:26.642  08:48:32.198  28118.25  28121.25  28091.50  28091.50  260
 40  08:48:32.198  08:48:32.200  28091.25  28091.25  28076.75  28076.75  60
 41  08:48:32.200  08:48:47.569  28076.25  28112.00  28068.75  28111.00  716
 42  08:48:47.621  08:48:50.617  28111.00  28132.75  28107.00  28132.75  176
 43  08:48:50.617  08:48:54.692  28133.00  28153.00  28119.50  28153.00  325
 44  08:48:54.692  08:48:58.784  28153.25  28163.25  28148.00  28163.25  232
 45  08:48:58.784  08:49:19.845  28163.75  28169.00  28133.75  28133.75  768
 46  08:49:19.871  08:49:21.110  28134.75  28143.75  28134.75  28143.25  106
 47  08:49:21.115  08:49:22.510  28140.75  28143.00  28120.00  28120.00  108
 48  08:49:22.510  08:49:25.309  28119.75  28128.50  28114.25  28114.25  194
 49  08:49:25.313  08:49:25.964  28116.50  28122.25  28114.25  28114.75  70
```

#### cdr_120
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:35.589  28088.00  28103.50  28071.75  28103.50  441
  1  08:30:35.598  08:32:31.615  28102.75  28126.00  28091.50  28124.25  977
  2  08:32:31.615  08:33:20.451  28124.50  28133.50  28117.50  28133.50  572
  3  08:33:20.452  08:35:58.760  28133.50  28139.00  28109.00  28109.50  1094
  4  08:35:59.076  08:37:25.034  28110.50  28123.50  28095.75  28121.00  884
  5  08:37:25.034  08:40:17.074  28121.00  28128.25  28091.00  28115.50  1547
  6  08:40:17.111  08:42:48.351  28115.75  28120.75  28095.25  28120.50  952
  7  08:42:48.351  08:43:17.827  28120.75  28145.25  28120.75  28145.25  556
  8  08:43:17.827  08:44:04.677  28145.50  28157.00  28142.00  28154.00  665
  9  08:44:04.686  08:45:40.368  28152.25  28165.50  28136.00  28136.00  834
 10  08:45:40.368  08:47:42.990  28135.75  28147.50  28120.50  28147.50  798
 11  08:47:43.029  08:48:12.343  28147.25  28151.75  28137.00  28137.00  272
 12  08:48:12.343  08:48:14.679  28137.00  28142.00  28117.00  28117.00  275
 13  08:48:14.679  08:48:15.189  28116.75  28120.00  28103.75  28103.75  284
 14  08:48:15.189  08:48:15.520  28103.50  28108.00  28086.75  28086.75  210
 15  08:48:15.520  08:48:15.520  28086.50  28086.50  28080.00  28080.00  133
 16  08:48:15.520  08:48:15.523  28080.00  28088.25  28080.00  28080.00  125
 17  08:48:15.526  08:48:16.253  28087.00  28090.50  28067.75  28067.75  275
 18  08:48:16.253  08:48:17.891  28067.50  28072.50  28055.50  28072.50  460
 19  08:48:17.892  08:48:23.741  28073.75  28095.50  28055.00  28087.25  518
 20  08:48:23.741  08:48:26.642  28087.75  28118.00  28087.50  28118.00  467
 21  08:48:26.642  08:48:32.200  28118.25  28121.25  28080.00  28080.00  297
 22  08:48:32.200  08:48:50.617  28079.75  28130.00  28068.75  28130.00  897
 23  08:48:50.617  08:48:57.685  28130.25  28157.50  28119.50  28154.75  506
 24  08:48:57.832  08:49:24.238  28155.00  28169.00  28114.25  28114.25  1182
 25  08:49:24.238  08:49:38.379  28114.25  28122.25  28101.75  28113.00  517
 26  08:49:38.379  08:51:40.039  28112.25  28119.00  28062.50  28076.00  2402
 27  08:51:40.039  08:51:50.163  28076.25  28101.50  28069.50  28101.50  330
 28  08:51:50.163  08:52:45.325  28102.00  28135.00  28083.50  28135.00  979
 29  08:52:45.325  08:53:37.382  28135.00  28149.75  28107.50  28143.75  937
 30  08:53:37.382  08:54:17.232  28144.00  28153.00  28127.25  28128.25  766
 31  08:54:17.351  08:55:29.063  28126.50  28147.75  28123.00  28145.50  1019
 32  08:55:29.066  08:56:44.220  28145.75  28150.50  28119.25  28133.50  1040
 33  08:56:44.220  08:57:49.048  28133.25  28156.00  28132.00  28156.00  721
 34  08:57:49.048  08:58:29.383  28156.00  28159.75  28117.25  28119.25  527
 35  08:58:29.383  08:59:04.169  28119.00  28125.25  28103.00  28121.75  454
 36  08:59:04.176  09:02:03.405  28120.50  28143.50  28102.75  28103.25  2231
 37  09:02:03.416  09:05:46.542  28102.75  28144.00  28096.25  28136.50  2015
 38  09:05:46.831  09:07:21.032  28134.75  28145.00  28105.25  28111.00  1126
 39  09:07:21.032  09:11:27.033  28110.75  28137.25  28093.50  28100.00  2110
 40  09:11:27.033  09:14:03.877  28099.75  28100.75  28072.50  28079.75  1649
 41  09:14:03.928  09:14:17.499  28079.25  28081.00  28059.50  28065.25  387
 42  09:14:17.499  09:15:52.474  28065.00  28085.00  28060.00  28068.25  1080
 43  09:15:52.526  09:18:54.032  28068.25  28089.25  28057.75  28068.00  1855
 44  09:18:54.354  09:22:47.068  28067.25  28093.75  28066.00  28069.25  1670
 45  09:22:47.446  09:25:00.034  28069.50  28071.50  28055.50  28069.00  1112
 46  09:25:00.034  09:27:40.039  28069.25  28079.50  28053.00  28055.50  1610
 47  09:27:40.040  09:28:25.832  28055.50  28087.25  28054.50  28087.25  1120
 48  09:28:25.832  09:30:08.461  28087.50  28088.00  28048.50  28065.00  3468
 49  09:30:08.481  09:30:35.223  28064.75  28100.00  28053.75  28100.00  1723
```

#### bav_60
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:03.090  28088.00  28088.00  28074.00  28074.00  69
  1  08:30:03.090  08:30:09.552  28074.00  28089.50  28071.75  28083.25  116
  2  08:30:09.600  08:30:27.175  28084.50  28094.25  28076.00  28094.25  115
  3  08:30:27.175  08:30:34.744  28094.75  28099.75  28090.75  28099.75  105
  4  08:30:34.745  08:30:37.306  28100.00  28106.75  28100.00  28106.75  79
  5  08:30:37.306  08:30:42.111  28107.00  28107.25  28101.75  28105.00  102
  6  08:30:42.209  08:30:49.294  28105.75  28116.00  28105.25  28110.75  116
  7  08:30:49.370  08:31:01.079  28110.25  28111.00  28098.00  28107.00  117
  8  08:31:01.097  08:31:20.200  28107.50  28110.50  28101.50  28106.50  108
  9  08:31:23.327  08:31:35.043  28107.50  28108.75  28094.25  28094.25  77
 10  08:31:35.043  08:31:53.974  28094.00  28106.00  28091.50  28106.00  110
 11  08:31:53.974  08:32:16.124  28106.00  28115.00  28101.00  28115.00  106
 12  08:32:16.125  08:32:22.061  28115.00  28122.25  28112.50  28122.25  76
 13  08:32:22.074  08:32:30.021  28122.25  28126.00  28121.00  28123.50  96
 14  08:32:30.021  08:32:32.407  28123.75  28126.75  28122.25  28126.75  67
 15  08:32:32.407  08:32:35.464  28127.00  28131.75  28125.25  28131.75  75
 16  08:32:35.464  08:32:43.707  28132.00  28132.00  28118.00  28118.00  108
 17  08:32:43.707  08:33:04.036  28117.75  28133.00  28117.50  28133.00  101
 18  08:33:04.379  08:33:12.576  28133.50  28133.50  28119.25  28124.50  90
 19  08:33:12.576  08:33:19.479  28124.50  28132.50  28123.75  28130.00  99
 20  08:33:19.479  08:33:24.458  28130.00  28134.25  28127.50  28134.25  83
 21  08:33:24.708  08:33:35.731  28135.00  28137.00  28129.00  28130.25  103
 22  08:33:36.799  08:33:57.187  28130.50  28133.50  28122.50  28128.75  107
 23  08:33:57.187  08:34:10.931  28130.00  28130.75  28123.50  28129.00  99
 24  08:34:11.038  08:34:34.872  28129.75  28137.00  28126.00  28136.00  116
 25  08:34:34.875  08:34:50.029  28135.50  28139.00  28128.00  28134.00  104
 26  08:34:50.128  08:35:13.879  28133.25  28135.75  28126.25  28128.75  102
 27  08:35:14.534  08:35:20.854  28128.00  28131.50  28127.25  28131.50  80
 28  08:35:23.215  08:35:37.823  28131.50  28134.75  28128.25  28130.25  99
 29  08:35:37.823  08:35:41.057  28130.00  28130.50  28124.25  28124.25  77
 30  08:35:42.005  08:35:53.420  28124.00  28126.75  28116.00  28116.00  99
 31  08:35:53.462  08:35:59.444  28115.75  28116.00  28109.00  28112.00  89
 32  08:35:59.444  08:36:05.094  28111.75  28113.75  28105.50  28105.50  87
 33  08:36:05.134  08:36:12.565  28105.75  28105.75  28097.00  28099.25  114
 34  08:36:12.606  08:36:19.555  28099.00  28103.75  28095.75  28099.50  115
 35  08:36:19.556  08:36:30.189  28099.75  28110.00  28099.75  28103.75  118
 36  08:36:31.344  08:36:46.815  28104.75  28111.75  28101.25  28107.75  105
 37  08:36:46.815  08:36:54.031  28108.00  28115.25  28105.50  28114.50  79
 38  08:36:54.032  08:37:10.063  28114.75  28120.50  28108.50  28120.50  87
 39  08:37:10.127  08:37:22.157  28120.75  28123.50  28116.25  28121.00  107
 40  08:37:22.157  08:37:26.011  28121.00  28121.00  28118.25  28121.00  87
 41  08:37:26.011  08:37:33.041  28121.00  28128.25  28119.00  28122.00  93
 42  08:37:33.721  08:37:47.714  28123.75  28127.00  28116.00  28116.25  119
 43  08:37:47.714  08:37:53.736  28116.25  28116.25  28107.50  28107.50  101
 44  08:37:53.955  08:38:15.062  28108.00  28110.00  28101.00  28101.50  113
 45  08:38:15.587  08:38:42.637  28102.00  28109.75  28101.25  28108.75  109
 46  08:38:43.565  08:38:50.829  28110.25  28114.75  28104.75  28104.75  81
 47  08:38:50.829  08:38:50.857  28104.50  28104.50  28098.75  28099.25  95
 48  08:38:50.858  08:38:50.905  28098.75  28102.75  28095.00  28095.00  114
 49  08:38:50.905  08:38:50.919  28095.00  28104.00  28095.00  28104.00  80
```

#### fpv_400
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:34.744  28088.00  28099.75  28071.75  28099.75  405
  1  08:30:34.745  08:30:59.999  28100.00  28116.00  28098.00  28102.25  400
  2  08:31:00.079  08:32:12.517  28103.75  28112.00  28091.50  28111.50  400
  3  08:32:12.749  08:32:40.051  28110.25  28132.00  28110.25  28119.00  400
  4  08:32:40.053  08:33:22.113  28118.75  28133.50  28117.50  28130.75  400
  5  08:33:22.131  08:34:31.502  28130.25  28137.00  28122.50  28134.50  400
  6  08:34:31.502  08:35:36.220  28134.25  28139.00  28126.25  28134.00  401
  7  08:35:36.220  08:36:07.259  28134.25  28134.75  28101.75  28101.75  400
  8  08:36:07.278  08:36:46.815  28102.00  28111.75  28095.75  28110.00  402
  9  08:36:46.815  08:37:29.284  28109.75  28123.50  28105.50  28121.00  400
 10  08:37:29.284  08:38:14.895  28121.00  28128.25  28102.00  28102.00  401
 11  08:38:14.895  08:38:50.905  28102.00  28114.75  28095.75  28095.75  400
 12  08:38:50.905  08:39:07.232  28095.75  28106.75  28091.00  28100.00  400
 13  08:39:07.318  08:40:26.177  28099.75  28120.75  28098.00  28120.25  400
 14  08:40:26.349  08:41:45.874  28119.00  28119.00  28099.75  28099.75  400
 15  08:41:45.874  08:42:41.838  28099.25  28117.75  28095.25  28115.75  400
 16  08:42:41.839  08:43:05.488  28116.25  28140.00  28114.25  28138.25  401
 17  08:43:05.488  08:43:22.237  28138.25  28153.75  28137.50  28150.50  402
 18  08:43:22.369  08:44:00.036  28150.50  28156.75  28142.00  28156.75  401
 19  08:44:00.036  08:44:26.646  28157.00  28165.50  28150.00  28150.00  401
 20  08:44:26.657  08:45:24.635  28150.25  28152.25  28138.75  28140.00  400
 21  08:45:24.635  08:46:12.017  28140.25  28144.75  28123.25  28126.50  400
 22  08:46:12.625  08:47:38.454  28126.50  28139.00  28120.50  28139.00  400
 23  08:47:38.454  08:48:12.557  28139.25  28151.75  28136.75  28139.50  400
 24  08:48:12.557  08:48:14.834  28139.50  28142.00  28110.25  28110.25  400
 25  08:48:14.834  08:48:15.520  28110.00  28114.50  28080.25  28080.25  401
 26  08:48:15.520  08:48:16.241  28080.00  28090.50  28078.00  28081.50  400
 27  08:48:16.241  08:48:17.709  28081.00  28081.00  28056.75  28056.75  400
 28  08:48:17.709  08:48:21.875  28056.50  28095.50  28055.50  28064.00  401
 29  08:48:21.875  08:48:23.897  28063.75  28103.00  28055.00  28095.25  400
 30  08:48:23.897  08:48:27.413  28095.25  28121.25  28095.25  28109.50  401
 31  08:48:27.452  08:48:33.893  28110.25  28119.50  28074.75  28083.75  400
 32  08:48:33.959  08:48:44.317  28083.75  28100.75  28068.75  28094.25  400
 33  08:48:44.318  08:48:50.771  28095.00  28137.00  28091.75  28126.00  400
 34  08:48:50.776  08:48:57.658  28127.75  28157.50  28119.50  28151.50  401
 35  08:48:57.658  08:49:06.125  28151.75  28169.00  28146.00  28156.75  400
 36  08:49:06.125  08:49:19.589  28156.50  28164.25  28135.00  28141.25  400
 37  08:49:19.589  08:49:24.237  28141.00  28143.75  28114.25  28114.25  400
 38  08:49:24.238  08:49:33.931  28114.25  28122.25  28110.25  28116.00  417
 39  08:49:33.931  08:49:54.825  28116.75  28119.00  28101.75  28108.25  401
 40  08:49:54.960  08:50:08.097  28110.75  28118.00  28090.00  28099.00  400
 41  08:50:08.097  08:50:28.978  28099.00  28116.25  28078.25  28079.50  400
 42  08:50:29.000  08:50:49.648  28079.75  28091.50  28067.00  28086.00  400
 43  08:50:49.847  08:51:12.714  28083.00  28089.00  28066.00  28079.00  400
 44  08:51:12.806  08:51:35.876  28078.00  28078.25  28062.50  28070.00  400
 45  08:51:36.132  08:51:50.163  28070.25  28098.50  28065.00  28098.50  400
 46  08:51:50.163  08:52:04.087  28098.75  28113.50  28083.50  28108.25  400
 47  08:52:04.087  08:52:27.546  28108.50  28121.25  28098.00  28114.25  400
 48  08:52:27.546  08:52:52.110  28114.00  28135.00  28112.50  28134.00  400
 49  08:52:52.110  08:53:14.543  28134.25  28137.50  28107.50  28122.00  400
```

#### rkatr_0p3
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:03.089  28088.00  28088.00  28075.25  28075.25  27
  1  08:30:03.089  08:30:34.929  28088.00  28100.75  28088.00  28100.75  390
  2  08:30:35.257  08:30:44.601  28100.75  28113.50  28100.75  28113.50  196
  3  08:30:44.820  08:32:32.407  28113.50  28126.25  28113.50  28126.25  841
  4  08:32:32.407  08:34:39.488  28126.25  28139.00  28126.25  28139.00  1026
  5  08:34:39.651  08:35:55.183  28126.25  28126.25  28113.50  28113.50  538
  6  08:35:55.185  08:36:07.603  28113.50  28113.50  28100.75  28100.75  194
  7  08:36:07.609  08:37:29.478  28113.50  28126.25  28113.50  28126.25  826
  8  08:37:29.516  08:38:50.839  28113.50  28113.50  28100.75  28100.75  640
  9  08:38:50.839  08:42:49.582  28113.50  28126.25  28113.50  28126.25  1816
 10  08:42:49.595  08:43:03.759  28126.25  28139.00  28126.25  28139.00  208
 11  08:43:03.759  08:43:20.743  28139.00  28151.75  28139.00  28151.75  439
 12  08:43:20.743  08:44:15.169  28151.75  28164.50  28151.75  28164.50  684
 13  08:44:15.177  08:45:23.358  28151.75  28151.75  28139.00  28139.00  572
 14  08:45:23.377  08:46:05.153  28139.00  28139.00  28126.25  28126.25  346
 15  08:46:05.153  08:47:58.656  28139.00  28151.75  28139.00  28151.75  674
 16  08:47:58.905  08:48:14.389  28139.00  28139.00  28126.25  28126.25  338
 17  08:48:14.390  08:48:14.679  28126.25  28126.25  28113.50  28113.50  135
 18  08:48:14.679  08:48:15.256  28113.50  28113.50  28100.75  28100.75  290
 19  08:48:15.256  08:48:15.520  28100.75  28100.75  28088.00  28088.00  175
 20  08:48:15.520  08:48:16.241  28088.00  28088.00  28075.25  28075.25  502
 21  08:48:16.241  08:48:16.273  28075.25  28075.25  28062.50  28062.50  73
 22  08:48:16.273  08:48:18.684  28075.25  28088.00  28075.25  28088.00  501
 23  08:48:18.806  08:48:21.875  28075.25  28075.25  28062.50  28062.50  191
 24  08:48:21.876  08:48:23.741  28075.25  28088.00  28075.25  28088.00  254
 25  08:48:23.741  08:48:23.880  28088.00  28100.75  28088.00  28100.75  118
 26  08:48:23.880  08:48:24.524  28100.75  28113.50  28100.75  28113.50  114
 27  08:48:24.524  08:48:32.200  28100.75  28100.75  28088.00  28088.00  498
 28  08:48:32.200  08:48:32.200  28088.00  28088.00  28075.25  28075.25  60
 29  08:48:32.201  08:48:44.128  28088.00  28100.75  28088.00  28100.75  525
 30  08:48:44.136  08:48:47.727  28100.75  28113.50  28100.75  28113.50  190
 31  08:48:47.820  08:48:50.617  28113.50  28126.25  28113.50  28126.25  140
 32  08:48:50.617  08:48:53.188  28126.25  28139.00  28126.25  28139.00  229
 33  08:48:53.196  08:48:54.692  28139.00  28151.75  28139.00  28151.75  120
 34  08:48:54.692  08:48:58.784  28151.75  28164.50  28151.75  28164.50  244
 35  08:48:58.784  08:49:17.484  28151.75  28151.75  28139.00  28139.00  636
 36  08:49:17.484  08:49:21.581  28139.00  28139.00  28126.25  28126.25  281
 37  08:49:21.624  08:49:27.005  28126.25  28126.25  28113.50  28113.50  365
 38  08:49:27.006  08:50:04.380  28113.50  28113.50  28100.75  28100.75  919
 39  08:50:04.423  08:50:21.952  28100.75  28100.75  28088.00  28088.00  394
 40  08:50:22.019  08:50:37.153  28088.00  28088.00  28075.25  28075.25  308
 41  08:50:37.477  08:51:21.677  28075.25  28075.25  28062.50  28062.50  776
 42  08:51:21.696  08:51:48.567  28075.25  28088.00  28075.25  28088.00  544
 43  08:51:48.649  08:51:50.163  28088.00  28100.75  28088.00  28100.75  127
 44  08:51:50.163  08:52:03.708  28100.75  28113.50  28100.75  28113.50  340
 45  08:52:03.717  08:52:41.346  28113.50  28126.25  28113.50  28126.25  567
 46  08:52:41.350  08:53:31.815  28126.25  28139.00  28126.25  28139.00  842
 47  08:53:31.815  08:53:37.760  28139.00  28151.75  28139.00  28151.75  216
 48  08:53:37.815  08:54:17.719  28139.00  28139.00  28126.25  28126.25  728
 49  08:54:17.719  08:57:09.844  28139.00  28151.75  28139.00  28151.75  2318
```

#### rngatr_0p3
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:03.089  28088.00  28088.00  28076.50  28076.50  25
  1  08:30:03.089  08:30:06.006  28074.50  28084.50  28071.75  28084.50  118
  2  08:30:06.006  08:30:12.922  28084.75  28089.50  28077.50  28077.50  86
  3  08:30:12.922  08:30:25.395  28076.00  28088.75  28076.00  28088.75  46
  4  08:30:25.395  08:30:35.411  28089.75  28102.50  28089.75  28102.50  150
  5  08:30:35.411  08:30:45.089  28102.75  28114.50  28101.75  28114.50  199
  6  08:30:45.089  08:30:52.694  28115.00  28116.00  28103.75  28103.75  124
  7  08:30:52.694  08:31:34.332  28102.75  28110.50  28097.75  28097.75  248
  8  08:31:34.332  08:31:53.974  28097.50  28104.25  28091.50  28103.25  114
  9  08:31:53.974  08:32:15.671  28106.00  28113.50  28101.00  28113.50  100
 10  08:32:15.671  08:32:26.853  28114.00  28125.25  28112.50  28125.25  146
 11  08:32:26.853  08:32:40.051  28126.00  28132.00  28119.25  28119.25  248
 12  08:32:40.051  08:33:01.928  28119.00  28129.50  28117.50  28128.50  117
 13  08:33:01.928  08:33:08.559  28130.75  28133.50  28120.75  28120.75  71
 14  08:33:08.559  08:33:17.894  28120.50  28132.00  28119.25  28132.00  77
 15  08:33:17.894  08:33:47.746  28132.50  28137.00  28124.25  28124.25  307
 16  08:33:47.746  08:34:33.552  28123.25  28135.25  28122.50  28134.50  247
 17  08:34:33.552  08:35:38.627  28135.50  28139.00  28126.25  28127.25  458
 18  08:35:38.627  08:35:55.183  28125.75  28127.00  28114.50  28114.50  136
 19  08:35:55.183  08:36:07.442  28113.50  28114.50  28101.75  28101.75  191
 20  08:36:07.442  08:36:23.082  28101.50  28108.00  28095.75  28108.00  242
 21  08:36:23.082  08:36:53.025  28108.75  28112.50  28100.00  28112.50  235
 22  08:36:53.025  08:37:13.403  28113.00  28121.00  28108.50  28121.00  133
 23  08:37:13.403  08:37:47.717  28121.75  28128.25  28115.75  28115.75  394
 24  08:37:47.717  08:38:01.757  28115.25  28115.25  28102.50  28102.50  143
 25  08:38:01.757  08:38:45.336  28102.25  28113.00  28101.00  28112.50  181
 26  08:38:45.336  08:38:50.831  28114.00  28114.75  28102.00  28102.50  101
 27  08:38:50.831  08:38:50.930  28101.50  28106.75  28094.25  28094.25  349
 28  08:38:50.930  08:39:09.562  28093.75  28103.75  28091.00  28103.75  240
 29  08:39:09.562  08:40:17.206  28104.00  28116.75  28104.00  28116.75  325
 30  08:40:17.206  08:40:54.147  28117.50  28120.75  28108.00  28108.00  190
 31  08:40:54.147  08:41:50.212  28105.75  28109.75  28097.00  28097.00  294
 32  08:41:50.212  08:42:14.610  28096.00  28107.75  28095.25  28107.75  195
 33  08:42:14.610  08:42:31.393  28108.75  28116.25  28103.50  28116.25  139
 34  08:42:31.393  08:42:49.600  28116.50  28127.00  28114.25  28127.00  126
 35  08:42:49.600  08:43:06.700  28127.25  28140.00  28127.25  28140.00  365
 36  08:43:06.700  08:43:20.743  28140.50  28151.00  28138.50  28151.00  278
 37  08:43:20.743  08:43:59.188  28151.50  28154.75  28142.00  28154.75  434
 38  08:43:59.188  08:44:14.994  28155.00  28162.25  28150.00  28162.00  242
 39  08:44:14.994  08:44:26.565  28163.00  28165.50  28152.75  28152.75  182
 40  08:44:26.565  08:45:23.358  28152.50  28152.50  28140.00  28140.00  397
 41  08:45:23.358  08:45:50.907  28139.50  28144.75  28132.00  28132.00  207
 42  08:45:50.907  08:46:45.953  28131.75  28135.00  28123.00  28123.00  349
 43  08:46:45.953  08:47:08.989  28121.75  28133.25  28120.50  28133.25  123
 44  08:47:08.989  08:47:38.625  28133.50  28140.50  28127.75  28140.50  154
 45  08:47:38.625  08:48:12.343  28140.75  28151.75  28139.00  28139.00  343
 46  08:48:12.343  08:48:14.162  28138.75  28142.00  28129.50  28132.50  134
 47  08:48:14.162  08:48:14.676  28128.25  28132.00  28119.25  28119.25  146
 48  08:48:14.676  08:48:14.834  28119.00  28120.00  28107.25  28107.25  176
 49  08:48:14.834  08:48:15.256  28107.00  28114.50  28102.00  28102.00  151
```

#### rksr_0p025
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:02.084  28088.00  28088.00  28078.00  28078.00  16
  1  08:30:02.084  08:30:28.067  28088.00  28098.00  28088.00  28098.00  292
  2  08:30:28.067  08:30:43.046  28098.00  28108.00  28098.00  28108.00  284
  3  08:30:43.543  08:32:21.380  28108.00  28118.00  28108.00  28118.00  661
  4  08:32:21.380  08:32:32.407  28118.00  28128.00  28118.00  28128.00  222
  5  08:32:32.407  08:34:37.925  28128.00  28138.00  28128.00  28138.00  987
  6  08:34:37.925  08:35:53.157  28128.00  28128.00  28118.00  28118.00  533
  7  08:35:53.157  08:36:02.195  28118.00  28118.00  28108.00  28108.00  146
  8  08:36:02.201  08:36:09.175  28108.00  28108.00  28098.00  28098.00  95
  9  08:36:09.175  08:37:09.838  28108.00  28118.00  28108.00  28118.00  552
 10  08:37:09.838  08:37:30.581  28118.00  28128.00  28118.00  28128.00  260
 11  08:37:30.614  08:37:53.736  28118.00  28118.00  28108.00  28108.00  252
 12  08:37:53.736  08:38:50.903  28108.00  28108.00  28098.00  28098.00  495
 13  08:38:50.904  08:40:17.206  28108.00  28118.00  28108.00  28118.00  758
 14  08:40:17.206  08:41:45.880  28108.00  28108.00  28098.00  28098.00  461
 15  08:41:45.898  08:42:48.135  28108.00  28118.00  28108.00  28118.00  437
 16  08:42:48.138  08:42:49.610  28118.00  28128.00  28118.00  28128.00  50
 17  08:42:49.610  08:43:02.357  28128.00  28138.00  28128.00  28138.00  185
 18  08:43:02.358  08:43:18.551  28138.00  28148.00  28138.00  28148.00  365
 19  08:43:18.551  08:44:07.224  28148.00  28158.00  28148.00  28158.00  678
 20  08:44:07.259  08:45:24.837  28148.00  28148.00  28138.00  28138.00  690
 21  08:45:25.145  08:45:54.628  28138.00  28138.00  28128.00  28128.00  224
 22  08:45:54.671  08:47:49.364  28138.00  28148.00  28138.00  28148.00  727
 23  08:47:49.863  08:48:14.181  28138.00  28138.00  28128.00  28128.00  343
 24  08:48:14.184  08:48:14.676  28128.00  28128.00  28118.00  28118.00  145
 25  08:48:14.676  08:48:14.834  28118.00  28118.00  28108.00  28108.00  165
 26  08:48:14.834  08:48:15.256  28108.00  28108.00  28098.00  28098.00  173
 27  08:48:15.256  08:48:15.520  28098.00  28098.00  28088.00  28088.00  159
 28  08:48:15.520  08:48:15.635  28088.00  28088.00  28078.00  28078.00  320
 29  08:48:15.639  08:48:16.253  28078.00  28078.00  28068.00  28068.00  216
 30  08:48:16.253  08:48:17.709  28068.00  28068.00  28058.00  28058.00  322
 31  08:48:17.709  08:48:18.065  28068.00  28078.00  28068.00  28078.00  157
 32  08:48:18.110  08:48:18.684  28078.00  28088.00  28078.00  28088.00  61
 33  08:48:18.806  08:48:21.811  28078.00  28078.00  28068.00  28068.00  179
 34  08:48:21.822  08:48:22.408  28068.00  28068.00  28058.00  28058.00  50
 35  08:48:22.408  08:48:23.356  28068.00  28078.00  28068.00  28078.00  146
 36  08:48:23.356  08:48:23.741  28078.00  28088.00  28078.00  28088.00  70
 37  08:48:23.741  08:48:23.741  28088.00  28098.00  28088.00  28098.00  40
 38  08:48:23.741  08:48:24.524  28098.00  28108.00  28098.00  28108.00  183
 39  08:48:24.524  08:48:26.493  28108.00  28118.00  28108.00  28118.00  222
 40  08:48:26.536  08:48:31.616  28108.00  28108.00  28098.00  28098.00  254
 41  08:48:31.617  08:48:32.200  28098.00  28098.00  28088.00  28088.00  31
 42  08:48:32.200  08:48:32.200  28088.00  28088.00  28078.00  28078.00  40
 43  08:48:32.200  08:48:44.038  28088.00  28098.00  28088.00  28098.00  532
 44  08:48:44.081  08:48:46.534  28098.00  28108.00  28098.00  28108.00  136
 45  08:48:46.534  08:48:49.834  28108.00  28118.00  28108.00  28118.00  153
 46  08:48:49.900  08:48:50.617  28118.00  28128.00  28118.00  28128.00  60
 47  08:48:50.617  08:48:53.188  28128.00  28138.00  28128.00  28138.00  222
 48  08:48:53.188  08:48:53.596  28138.00  28148.00  28138.00  28148.00  28
 49  08:48:53.603  08:48:58.067  28148.00  28158.00  28148.00  28158.00  275
```

#### rngsr_0p025
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:02.084  28088.00  28088.00  28078.00  28078.00  16
  1  08:30:02.084  08:30:06.005  28077.50  28081.00  28071.75  28080.75  124
  2  08:30:06.005  08:30:07.632  28084.00  28089.50  28079.75  28079.75  37
  3  08:30:07.632  08:30:12.922  28079.25  28086.25  28077.50  28077.50  52
  4  08:30:12.922  08:30:24.516  28076.00  28086.00  28076.00  28084.75  38
  5  08:30:24.516  08:30:28.067  28087.25  28095.50  28087.25  28095.50  40
  6  08:30:28.067  08:30:34.929  28098.50  28100.50  28090.75  28100.50  109
  7  08:30:34.929  08:30:44.169  28101.00  28110.50  28101.00  28110.50  189
  8  08:30:44.169  08:30:52.613  28111.50  28116.00  28106.00  28106.00  141
  9  08:30:52.613  08:31:01.317  28105.00  28107.50  28098.00  28107.50  74
 10  08:31:01.317  08:31:33.968  28108.25  28110.50  28100.50  28100.50  165
 11  08:31:33.968  08:31:51.460  28100.25  28101.25  28091.50  28101.25  106
 12  08:31:51.460  08:32:11.918  28101.75  28111.00  28101.00  28111.00  107
 13  08:32:11.918  08:32:21.403  28111.25  28120.25  28110.25  28120.25  76
 14  08:32:21.403  08:32:33.968  28120.50  28130.00  28120.00  28130.00  233
 15  08:32:33.968  08:32:39.706  28130.25  28132.00  28122.00  28122.00  92
 16  08:32:39.706  08:33:00.076  28121.75  28127.50  28117.50  28127.50  113
 17  08:33:00.076  08:33:07.772  28127.75  28133.50  28124.75  28124.75  64
 18  08:33:07.772  08:33:15.437  28123.25  28129.25  28119.25  28129.25  86
 19  08:33:15.437  08:33:46.707  28129.50  28137.00  28127.50  28128.00  310
 20  08:33:46.707  08:34:30.711  28126.25  28132.50  28122.50  28132.50  217
 21  08:34:30.711  08:34:44.474  28132.75  28139.00  28130.00  28130.00  128
 22  08:34:44.474  08:35:38.627  28128.25  28135.75  28125.75  28125.75  365
 23  08:35:38.627  08:35:53.305  28125.50  28127.00  28117.75  28118.00  115
 24  08:35:53.305  08:36:03.146  28116.25  28116.50  28106.50  28106.50  154
 25  08:36:03.146  08:36:09.175  28106.25  28108.75  28099.50  28099.50  83
 26  08:36:09.175  08:36:22.812  28098.25  28105.75  28095.75  28105.75  203
 27  08:36:22.812  08:36:42.426  28106.00  28110.00  28100.00  28110.00  153
 28  08:36:42.426  08:37:08.218  28110.25  28115.50  28105.50  28115.50  183
 29  08:37:08.218  08:37:29.404  28116.00  28125.25  28115.75  28125.25  262
 30  08:37:29.404  08:37:43.695  28126.00  28128.25  28118.75  28118.75  91
 31  08:37:43.695  08:37:52.924  28118.00  28118.75  28108.75  28108.75  169
 32  08:37:52.924  08:38:43.574  28108.50  28111.00  28101.00  28111.00  232
 33  08:38:43.574  08:38:50.829  28111.25  28114.75  28104.75  28104.75  78
 34  08:38:50.829  08:38:50.919  28104.50  28105.00  28095.00  28103.50  298
 35  08:38:50.919  08:38:50.930  28106.00  28106.75  28096.75  28097.25  63
 36  08:38:50.930  08:38:51.336  28096.50  28101.00  28091.00  28101.00  88
 37  08:38:51.336  08:39:11.268  28101.50  28106.00  28096.25  28105.75  193
 38  08:39:11.268  08:40:17.056  28106.75  28114.75  28104.75  28114.75  260
 39  08:40:17.056  08:40:48.733  28115.00  28120.75  28110.75  28111.00  217
 40  08:40:48.733  08:41:45.664  28110.00  28111.00  28101.00  28101.00  280
 41  08:41:45.664  08:42:13.881  28100.75  28104.00  28095.25  28104.00  211
 42  08:42:13.881  08:42:24.814  28106.75  28113.25  28103.50  28113.25  86
 43  08:42:24.814  08:42:48.351  28114.00  28120.50  28110.50  28120.50  166
 44  08:42:48.351  08:42:50.326  28120.75  28129.75  28120.75  28129.75  62
 45  08:42:50.326  08:43:03.759  28131.25  28139.50  28129.50  28139.50  174
 46  08:43:03.759  08:43:18.551  28139.75  28147.50  28137.50  28147.50  347
 47  08:43:18.551  08:43:34.401  28148.00  28153.75  28143.75  28144.25  291
 48  08:43:34.401  08:43:57.231  28143.50  28152.00  28142.00  28151.75  215
 49  08:43:57.231  08:44:10.904  28152.75  28160.00  28150.00  28159.50  204
```

#### unatr_0p3
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:03.089  28088.00  28088.00  28075.25  28075.25  27
  1  08:30:03.089  08:30:06.381  28075.25  28088.00  28075.25  28088.00  119
  2  08:30:06.507  08:30:34.929  28088.00  28100.75  28088.00  28100.75  271
  3  08:30:35.257  08:30:44.601  28100.75  28113.50  28100.75  28113.50  196
  4  08:30:44.820  08:30:55.774  28113.50  28113.50  28100.75  28100.75  158
  5  08:30:55.868  08:32:15.642  28100.75  28113.50  28100.75  28113.50  439
  6  08:32:15.671  08:32:32.407  28113.50  28126.25  28113.50  28126.25  244
  7  08:32:32.407  08:34:39.488  28126.25  28139.00  28126.25  28139.00  1026
  8  08:34:39.651  08:35:06.967  28139.00  28139.00  28126.25  28126.25  148
  9  08:35:07.138  08:35:55.183  28126.25  28126.25  28113.50  28113.50  390
 10  08:35:55.185  08:36:07.603  28113.50  28113.50  28100.75  28100.75  194
 11  08:36:07.609  08:36:53.044  28100.75  28113.50  28100.75  28113.50  478
 12  08:36:53.045  08:37:29.478  28113.50  28126.25  28113.50  28126.25  348
 13  08:37:29.516  08:37:47.726  28126.25  28126.25  28113.50  28113.50  194
 14  08:37:47.726  08:38:50.839  28113.50  28113.50  28100.75  28100.75  446
 15  08:38:50.839  08:39:46.840  28100.75  28113.50  28100.75  28113.50  723
 16  08:39:46.846  08:41:45.664  28113.50  28113.50  28100.75  28100.75  604
 17  08:41:45.664  08:42:24.814  28100.75  28113.50  28100.75  28113.50  297
 18  08:42:25.131  08:42:49.582  28113.50  28126.25  28113.50  28126.25  192
 19  08:42:49.595  08:43:03.759  28126.25  28139.00  28126.25  28139.00  208
 20  08:43:03.759  08:43:20.743  28139.00  28151.75  28139.00  28151.75  439
 21  08:43:20.743  08:44:15.169  28151.75  28164.50  28151.75  28164.50  684
 22  08:44:15.177  08:44:26.577  28164.50  28164.50  28151.75  28151.75  178
 23  08:44:26.577  08:45:23.358  28151.75  28151.75  28139.00  28139.00  394
 24  08:45:23.377  08:46:05.153  28139.00  28139.00  28126.25  28126.25  346
 25  08:46:05.153  08:47:38.454  28126.25  28139.00  28126.25  28139.00  471
 26  08:47:38.454  08:47:58.656  28139.00  28151.75  28139.00  28151.75  203
 27  08:47:58.905  08:48:12.343  28151.75  28151.75  28139.00  28139.00  152
 28  08:48:12.343  08:48:14.389  28139.00  28139.00  28126.25  28126.25  186
 29  08:48:14.390  08:48:14.679  28126.25  28126.25  28113.50  28113.50  135
 30  08:48:14.679  08:48:15.256  28113.50  28113.50  28100.75  28100.75  290
 31  08:48:15.256  08:48:15.520  28100.75  28100.75  28088.00  28088.00  175
 32  08:48:15.520  08:48:16.241  28088.00  28088.00  28075.25  28075.25  502
 33  08:48:16.241  08:48:16.273  28075.25  28075.25  28062.50  28062.50  73
 34  08:48:16.273  08:48:17.912  28062.50  28075.25  28062.50  28075.25  427
 35  08:48:17.990  08:48:18.684  28075.25  28088.00  28075.25  28088.00  74
 36  08:48:18.806  08:48:21.642  28088.00  28088.00  28075.25  28075.25  155
 37  08:48:21.642  08:48:21.875  28075.25  28075.25  28062.50  28062.50  36
 38  08:48:21.876  08:48:23.356  28062.50  28075.25  28062.50  28075.25  172
 39  08:48:23.356  08:48:23.741  28075.25  28088.00  28075.25  28088.00  82
 40  08:48:23.741  08:48:23.880  28088.00  28100.75  28088.00  28100.75  118
 41  08:48:23.880  08:48:24.524  28100.75  28113.50  28100.75  28113.50  114
 42  08:48:24.524  08:48:24.736  28113.50  28113.50  28100.75  28100.75  36
 43  08:48:24.742  08:48:26.409  28100.75  28113.50  28100.75  28113.50  152
 44  08:48:26.409  08:48:31.553  28113.50  28113.50  28100.75  28100.75  274
 45  08:48:31.554  08:48:32.200  28100.75  28100.75  28088.00  28088.00  36
 46  08:48:32.200  08:48:32.200  28088.00  28088.00  28075.25  28075.25  60
 47  08:48:32.201  08:48:32.905  28075.25  28088.00  28075.25  28088.00  119
 48  08:48:32.908  08:48:34.969  28088.00  28088.00  28075.25  28075.25  57
 49  08:48:34.969  08:48:41.422  28075.25  28088.00  28075.25  28088.00  236
```

#### vses_60
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:39:06.399  28088.00  28139.00  28071.75  28099.25  5199
  1  08:39:06.533  08:48:15.520  28100.00  28165.50  28082.50  28082.50  5199
  2  08:48:15.520  08:49:33.069  28082.25  28169.00  28055.00  28114.25  5199
  3  08:49:33.069  08:53:56.532  28114.00  28153.00  28062.50  28149.75  5226
  4  08:53:56.532  09:00:19.929  28150.00  28159.75  28103.00  28122.75  5199
  5  09:00:19.987  09:09:26.215  28122.25  28145.00  28096.25  28108.75  5199
  6  09:09:26.867  09:17:13.969  28108.00  28118.00  28057.75  28070.25  5199
  7  09:17:14.075  09:27:29.296  28070.75  28093.75  28054.25  28055.00  5199
  8  09:27:29.296  09:30:14.987  28055.00  28088.00  28048.50  28063.50  5199
  9  09:30:14.992  09:31:22.687  28063.75  28124.25  28044.50  28090.25  5199
 10  09:31:22.687  09:32:18.937  28090.50  28143.00  28081.75  28104.25  5199
 11  09:32:18.945  09:33:41.391  28105.00  28158.25  28073.50  28156.25  5199
 12  09:33:41.391  09:34:59.458  28155.50  28209.00  28127.50  28205.50  5199
 13  09:34:59.504  09:36:10.805  28204.25  28243.75  28194.50  28237.75  5199
 14  09:36:10.812  09:37:05.087  28237.25  28331.00  28235.75  28307.75  5199
 15  09:37:05.105  09:37:57.338  28307.00  28333.50  28292.75  28308.75  5199
 16  09:37:57.347  09:38:54.273  28308.75  28354.50  28280.50  28300.00  5200
 17  09:38:54.273  09:40:21.344  28299.75  28364.00  28299.75  28323.50  5199
 18  09:40:21.365  09:41:57.201  28322.50  28390.50  28303.75  28385.50  5201
 19  09:41:57.313  09:43:50.037  28386.25  28391.00  28334.75  28340.50  5199
 20  09:43:50.056  09:45:27.585  28342.50  28346.00  28289.25  28320.50  5199
 21  09:45:27.611  09:47:13.047  28321.00  28374.00  28291.25  28319.50  5199
 22  09:47:13.050  09:49:34.878  28319.00  28363.25  28303.00  28303.25  5200
 23  09:49:34.878  09:51:01.289  28303.25  28327.25  28258.50  28315.00  5199
 24  09:51:01.298  09:52:54.191  28315.75  28369.00  28305.75  28347.50  5199
 25  09:52:54.333  09:54:46.357  28348.50  28398.50  28320.25  28326.75  5199
 26  09:54:46.358  09:56:52.888  28327.00  28347.25  28307.75  28308.75  5199
 27  09:56:52.941  09:58:51.238  28309.50  28360.00  28275.00  28360.00  5201
 28  09:58:51.238  10:01:08.589  28360.25  28374.25  28302.25  28314.75  5199
 29  10:01:08.721  10:03:01.774  28315.00  28321.75  28260.25  28260.75  5200
 30  10:03:01.774  10:05:02.104  28260.50  28303.75  28249.75  28291.75  5199
 31  10:05:02.118  10:07:06.860  28290.75  28306.75  28234.75  28239.75  5199
 32  10:07:06.874  10:09:25.066  28239.25  28265.25  28208.00  28227.25  5199
 33  10:09:25.127  10:11:41.953  28227.00  28249.25  28203.00  28245.50  5199
 34  10:11:41.954  10:14:37.883  28245.50  28278.75  28231.25  28256.75  5199
 35  10:14:37.883  10:17:12.065  28256.50  28331.75  28245.00  28301.75  5199
 36  10:17:12.086  10:20:28.586  28302.25  28316.25  28251.00  28278.00  5199
 37  10:20:28.586  10:24:02.462  28277.75  28327.25  28257.50  28270.50  5199
 38  10:24:02.465  10:27:37.638  28270.75  28349.75  28270.75  28295.75  5199
 39  10:27:37.638  10:30:33.957  28295.75  28321.50  28264.50  28278.50  5199
 40  10:30:33.966  10:33:19.796  28279.25  28305.75  28244.00  28247.75  5199
 41  10:33:19.863  10:36:21.024  28247.00  28307.75  28245.00  28295.00  5199
 42  10:36:21.026  10:39:27.229  28295.00  28332.00  28270.00  28330.00  5201
 43  10:39:27.230  10:43:21.823  28330.00  28358.75  28315.00  28342.75  5199
 44  10:43:21.839  10:46:44.477  28343.00  28379.75  28334.25  28365.00  5199
 45  10:46:44.477  10:51:12.059  28365.00  28369.00  28313.00  28351.00  5200
 46  10:51:12.103  10:53:36.983  28351.00  28417.00  28349.00  28415.75  5200
 47  10:53:36.983  10:56:18.838  28416.00  28458.25  28414.00  28448.50  5199
 48  10:56:18.842  10:58:36.049  28449.00  28521.00  28445.00  28513.75  5200
 49  10:58:36.049  11:00:51.510  28513.50  28542.00  28507.00  28526.25  5200
```

#### pnf_2
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:04.367  28090.00  28090.00  28070.00  28070.00  101
  1  08:30:04.367  08:30:07.091  28072.00  28090.00  28072.00  28090.00  55
  2  08:30:07.091  08:30:09.600  28088.00  28088.00  28078.00  28078.00  29
  3  08:30:09.600  08:30:11.503  28080.00  28088.00  28080.00  28088.00  26
  4  08:30:11.503  08:30:15.558  28086.00  28086.00  28076.00  28076.00  35
  5  08:30:15.558  08:30:28.561  28078.00  28100.00  28078.00  28100.00  75
  6  08:30:28.561  08:30:30.239  28098.00  28098.00  28090.00  28090.00  13
  7  08:30:30.239  08:30:41.872  28092.00  28108.00  28092.00  28108.00  224
  8  08:30:41.872  08:30:42.952  28106.00  28106.00  28100.00  28100.00  31
  9  08:30:42.952  08:30:48.193  28102.00  28118.00  28102.00  28118.00  96
 10  08:30:48.193  08:31:00.201  28116.00  28116.00  28098.00  28098.00  121
 11  08:31:00.201  08:31:11.016  28100.00  28112.00  28100.00  28112.00  85
 12  08:31:11.016  08:31:20.200  28110.00  28110.00  28100.00  28100.00  35
 13  08:31:20.200  08:31:33.126  28102.00  28110.00  28102.00  28110.00  53
 14  08:31:33.126  08:31:41.951  28108.00  28108.00  28090.00  28090.00  78
 15  08:31:41.951  08:31:46.423  28092.00  28100.00  28092.00  28100.00  17
 16  08:31:46.423  08:31:49.857  28098.00  28098.00  28092.00  28092.00  9
 17  08:31:49.857  08:32:01.046  28094.00  28108.00  28094.00  28108.00  67
 18  08:32:01.046  08:32:06.907  28106.00  28106.00  28100.00  28100.00  10
 19  08:32:06.907  08:32:27.362  28102.00  28128.00  28102.00  28128.00  201
 20  08:32:27.362  08:32:32.407  28126.00  28126.00  28120.00  28120.00  86
 21  08:32:32.407  08:32:36.708  28122.00  28134.00  28122.00  28134.00  118
 22  08:32:36.708  08:32:44.243  28132.00  28132.00  28116.00  28116.00  81
 23  08:32:44.243  08:33:07.216  28118.00  28134.00  28118.00  28134.00  121
 24  08:33:07.216  08:33:09.590  28132.00  28132.00  28118.00  28118.00  43
 25  08:33:09.590  08:33:19.828  28120.00  28134.00  28120.00  28134.00  131
 26  08:33:19.828  08:33:20.451  28132.00  28132.00  28126.00  28126.00  36
 27  08:33:20.451  08:33:30.676  28128.00  28138.00  28128.00  28138.00  103
 28  08:33:30.676  08:33:57.187  28136.00  28136.00  28122.00  28122.00  143
 29  08:33:57.187  08:34:03.267  28124.00  28132.00  28124.00  28132.00  17
 30  08:34:03.267  08:34:09.756  28130.00  28130.00  28122.00  28122.00  78
 31  08:34:09.756  08:34:42.432  28124.00  28140.00  28124.00  28140.00  183
 32  08:34:42.432  08:34:49.696  28138.00  28138.00  28128.00  28128.00  41
 33  08:34:49.696  08:34:54.599  28130.00  28136.00  28130.00  28136.00  31
 34  08:34:54.599  08:34:58.486  28134.00  28134.00  28128.00  28128.00  6
 35  08:34:58.486  08:35:05.842  28130.00  28136.00  28130.00  28136.00  33
 36  08:35:05.842  08:35:27.114  28134.00  28134.00  28126.00  28126.00  119
 37  08:35:27.114  08:35:29.694  28128.00  28136.00  28128.00  28136.00  44
 38  08:35:29.694  08:35:36.220  28134.00  28134.00  28128.00  28128.00  28
 39  08:35:36.220  08:35:37.823  28130.00  28136.00  28130.00  28136.00  24
 40  08:35:37.823  08:36:17.098  28134.00  28134.00  28094.00  28094.00  526
 41  08:36:17.098  08:36:24.323  28096.00  28112.00  28096.00  28112.00  110
 42  08:36:24.323  08:36:39.254  28110.00  28110.00  28100.00  28100.00  115
 43  08:36:39.254  08:36:48.586  28102.00  28112.00  28102.00  28112.00  85
 44  08:36:48.586  08:36:51.027  28110.00  28110.00  28104.00  28104.00  14
 45  08:36:51.027  08:37:00.599  28106.00  28116.00  28106.00  28116.00  59
 46  08:37:00.599  08:37:05.513  28114.00  28114.00  28108.00  28108.00  22
 47  08:37:05.513  08:37:15.507  28110.00  28124.00  28110.00  28124.00  84
 48  08:37:15.507  08:37:29.291  28122.00  28122.00  28116.00  28116.00  177
 49  08:37:29.291  08:37:31.728  28118.00  28130.00  28118.00  28130.00  47
```

#### kagi_4
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:04.367  28088.00  28088.00  28071.75  28071.75  101
  1  08:30:04.367  08:30:04.870  28071.75  28076.50  28071.75  28076.50  10
  2  08:30:04.870  08:30:05.013  28076.50  28076.50  28072.50  28072.50  5
  3  08:30:05.013  08:30:06.891  28072.50  28089.50  28072.50  28089.50  36
  4  08:30:06.891  08:30:08.314  28089.50  28089.50  28079.25  28079.25  31
  5  08:30:08.314  08:30:11.500  28079.25  28086.25  28079.25  28086.25  26
  6  08:30:11.500  08:30:13.820  28086.25  28086.25  28076.00  28076.00  32
  7  08:30:13.820  08:30:16.659  28076.00  28083.50  28076.00  28083.50  8
  8  08:30:16.659  08:30:22.115  28083.50  28083.50  28078.00  28078.00  9
  9  08:30:22.115  08:30:28.440  28078.00  28099.00  28078.00  28099.00  58
 10  08:30:28.440  08:30:30.238  28099.00  28099.00  28090.75  28090.75  17
 11  08:30:30.238  08:30:31.313  28090.75  28097.25  28090.75  28097.25  11
 12  08:30:31.313  08:30:33.729  28097.25  28097.25  28092.75  28092.75  7
 13  08:30:33.729  08:30:39.520  28092.75  28107.00  28092.75  28107.00  165
 14  08:30:39.520  08:30:40.074  28107.00  28107.00  28102.00  28102.00  9
 15  08:30:40.074  08:30:41.872  28102.00  28107.25  28102.00  28107.25  33
 16  08:30:41.872  08:30:42.209  28107.25  28107.25  28101.75  28101.75  28
 17  08:30:42.209  08:30:48.170  28101.75  28116.00  28101.75  28116.00  98
 18  08:30:48.170  08:30:58.483  28116.00  28116.00  28098.00  28098.00  106
 19  08:30:58.483  08:31:10.836  28098.00  28110.50  28098.00  28110.50  85
 20  08:31:10.836  08:31:20.200  28110.50  28110.50  28101.50  28101.50  51
 21  08:31:20.200  08:31:32.353  28101.50  28108.75  28101.50  28108.75  49
 22  08:31:32.353  08:31:41.327  28108.75  28108.75  28091.50  28091.50  81
 23  08:31:41.327  08:31:43.640  28091.50  28099.50  28091.50  28099.50  7
 24  08:31:43.640  08:31:49.468  28099.50  28099.50  28092.75  28092.75  14
 25  08:31:49.468  08:32:01.015  28092.75  28106.25  28092.75  28106.25  71
 26  08:32:01.015  08:32:04.304  28106.25  28106.25  28101.00  28101.00  9
 27  08:32:04.304  08:32:17.893  28101.00  28117.25  28101.00  28117.25  80
 28  08:32:17.893  08:32:19.979  28117.25  28117.25  28112.50  28112.50  8
 29  08:32:19.979  08:32:27.354  28112.50  28126.00  28112.50  28126.00  114
 30  08:32:27.354  08:32:29.075  28126.00  28126.00  28121.75  28121.75  20
 31  08:32:29.075  08:32:36.708  28121.75  28132.00  28121.75  28132.00  186
 32  08:32:36.708  08:32:44.243  28132.00  28132.00  28117.50  28117.50  81
 33  08:32:44.243  08:33:06.208  28117.50  28133.50  28117.50  28133.50  107
 34  08:33:06.208  08:33:09.590  28133.50  28133.50  28119.25  28119.25  57
 35  08:33:09.590  08:33:19.424  28119.25  28132.50  28119.25  28132.50  107
 36  08:33:19.424  08:33:20.451  28132.50  28132.50  28127.50  28127.50  56
 37  08:33:20.451  08:33:25.935  28127.50  28137.00  28127.50  28137.00  57
 38  08:33:25.935  08:33:44.616  28137.00  28137.00  28129.00  28129.00  117
 39  08:33:44.616  08:33:46.434  28129.00  28133.50  28129.00  28133.50  23
 40  08:33:46.434  08:33:50.866  28133.50  28133.50  28122.50  28122.50  32
 41  08:33:50.866  08:34:03.267  28122.50  28130.75  28122.50  28130.75  38
 42  08:34:03.267  08:34:09.678  28130.75  28130.75  28123.50  28123.50  77
 43  08:34:09.678  08:34:19.975  28123.50  28130.50  28123.50  28130.50  38
 44  08:34:19.975  08:34:29.916  28130.50  28130.50  28126.00  28126.00  28
 45  08:34:29.916  08:34:41.028  28126.00  28139.00  28126.00  28139.00  108
 46  08:34:41.028  08:34:49.696  28139.00  28139.00  28128.00  28128.00  50
 47  08:34:49.696  08:34:53.996  28128.00  28134.00  28128.00  28134.00  31
 48  08:34:53.996  08:34:58.486  28134.00  28134.00  28129.50  28129.50  7
 49  08:34:58.486  08:34:59.973  28129.50  28134.00  28129.50  28134.00  8
```

#### lb3_2
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:00.707  28088.00  28088.00  28086.00  28086.00  2
  1  08:30:01.195  08:30:01.818  28086.00  28086.00  28084.00  28084.00  6
  2  08:30:02.072  08:30:02.072  28084.00  28084.00  28082.00  28082.00  1
  3  08:30:02.072  08:30:02.072  28082.00  28082.00  28080.00  28080.00  1
  4  08:30:02.072  08:30:02.084  28080.00  28080.00  28078.00  28078.00  6
  5  08:30:02.084  08:30:03.089  28078.00  28078.00  28076.00  28076.00  11
  6  08:30:03.089  08:30:03.089  28076.00  28076.00  28074.00  28074.00  8
  7  08:30:03.089  08:30:03.403  28074.00  28074.00  28072.00  28072.00  60
  8  08:30:03.404  08:30:05.085  28072.00  28078.50  28072.00  28078.50  39
  9  08:30:05.085  08:30:05.382  28078.50  28080.50  28078.50  28080.50  6
 10  08:30:06.005  08:30:06.005  28080.50  28082.50  28080.50  28082.50  1
 11  08:30:06.005  08:30:06.005  28082.50  28084.50  28082.50  28084.50  2
 12  08:30:06.006  08:30:06.381  28084.50  28086.50  28084.50  28086.50  2
 13  08:30:06.381  08:30:06.381  28086.50  28088.50  28086.50  28088.50  1
 14  08:30:06.507  08:30:07.092  28088.50  28088.50  28082.25  28082.25  15
 15  08:30:07.094  08:30:07.297  28082.25  28082.25  28080.25  28080.25  11
 16  08:30:07.402  08:30:12.181  28080.25  28080.25  28078.25  28078.25  56
 17  08:30:12.182  08:30:12.922  28078.25  28078.25  28076.25  28076.25  2
 18  08:30:13.216  08:30:15.558  28076.25  28083.00  28076.25  28083.00  17
 19  08:30:15.558  08:30:23.200  28083.00  28085.00  28083.00  28085.00  17
 20  08:30:23.443  08:30:24.516  28085.00  28087.00  28085.00  28087.00  4
 21  08:30:24.516  08:30:25.395  28087.00  28089.00  28087.00  28089.00  8
 22  08:30:25.506  08:30:25.718  28089.00  28091.00  28089.00  28091.00  5
 23  08:30:25.720  08:30:26.802  28091.00  28093.00  28091.00  28093.00  4
 24  08:30:26.802  08:30:27.609  28093.00  28095.00  28093.00  28095.00  20
 25  08:30:27.609  08:30:28.067  28095.00  28097.00  28095.00  28097.00  3
 26  08:30:28.067  08:30:28.067  28097.00  28099.00  28097.00  28099.00  2
 27  08:30:28.079  08:30:28.758  28099.00  28099.00  28092.25  28092.25  13
 28  08:30:28.919  08:30:34.724  28092.25  28099.25  28092.25  28099.25  39
 29  08:30:34.725  08:30:35.257  28099.25  28101.25  28099.25  28101.25  56
 30  08:30:35.337  08:30:35.464  28101.25  28103.25  28101.25  28103.25  20
 31  08:30:35.492  08:30:36.818  28103.25  28105.25  28103.25  28105.25  39
 32  08:30:36.917  08:30:41.487  28105.25  28107.25  28105.25  28107.25  58
 33  08:30:41.491  08:30:43.543  28107.25  28109.25  28107.25  28109.25  58
 34  08:30:43.632  08:30:44.169  28109.25  28111.25  28109.25  28111.25  13
 35  08:30:44.224  08:30:44.601  28111.25  28113.25  28111.25  28113.25  7
 36  08:30:44.820  08:30:45.089  28113.25  28115.25  28113.25  28115.25  21
 37  08:30:45.091  08:30:49.522  28115.25  28115.25  28109.00  28109.00  75
 38  08:30:49.522  08:30:52.539  28109.00  28109.00  28107.00  28107.00  37
 39  08:30:52.613  08:30:52.613  28107.00  28107.00  28105.00  28105.00  1
 40  08:30:52.623  08:30:52.694  28105.00  28105.00  28103.00  28103.00  2
 41  08:30:52.772  08:30:55.774  28103.00  28103.00  28101.00  28101.00  22
 42  08:30:55.868  08:30:55.870  28101.00  28101.00  28099.00  28099.00  6
 43  08:30:56.976  08:31:00.382  28099.00  28105.75  28099.00  28105.75  31
 44  08:31:00.383  08:31:01.317  28105.75  28107.75  28105.75  28107.75  13
 45  08:31:01.647  08:31:08.587  28107.75  28109.75  28107.75  28109.75  39
 46  08:31:08.622  08:31:34.052  28109.75  28109.75  28098.25  28098.25  129
 47  08:31:34.052  08:31:34.698  28098.25  28098.25  28096.25  28096.25  11
 48  08:31:34.698  08:31:35.043  28096.25  28096.25  28094.25  28094.25  4
 49  08:31:35.043  08:31:36.508  28094.25  28094.25  28092.25  28092.25  12
```

#### tms_15
```
idx  t_open_ET     known_ET      O        H        L        C       vol
  0  08:30:00.704  08:30:15.704  28088.00  28089.50  28071.75  28083.50  248
  1  08:30:15.970  08:30:30.704  28081.25  28099.00  28078.00  28094.50  95
  2  08:30:31.007  08:30:45.704  28095.00  28116.00  28092.75  28113.50  306
  3  08:30:45.729  08:31:00.704  28113.00  28115.25  28098.00  28106.00  160
  4  08:31:00.924  08:31:15.704  28104.50  28110.50  28104.50  28105.00  96
  5  08:31:16.154  08:31:30.704  28105.75  28108.75  28101.50  28105.25  63
  6  08:31:31.207  08:31:45.704  28106.00  28106.00  28091.50  28095.75  100
  7  08:31:46.159  08:32:00.704  28095.50  28106.25  28092.75  28105.25  77
  8  08:32:00.707  08:32:15.704  28105.25  28114.50  28101.00  28114.50  69
  9  08:32:15.742  08:32:30.704  28114.75  28126.00  28112.50  28124.25  188
 10  08:32:30.971  08:32:45.704  28123.75  28132.00  28117.50  28121.50  249
 11  08:32:47.207  08:33:00.704  28122.50  28129.50  28119.75  28128.00  68
 12  08:33:00.810  08:33:15.704  28128.50  28133.50  28119.25  28128.75  148
 13  08:33:17.894  08:33:30.704  28132.00  28137.00  28127.50  28131.00  218
 14  08:33:30.942  08:33:45.704  28131.50  28133.25  28129.00  28132.75  67
 15  08:33:45.750  08:34:00.704  28133.50  28133.50  28122.50  28129.00  82
 16  08:34:00.917  08:34:15.704  28127.00  28130.00  28123.50  28128.50  105
 17  08:34:16.093  08:34:30.704  28128.50  28132.50  28126.00  28132.50  50
 18  08:34:30.711  08:34:45.704  28132.75  28139.00  28128.00  28130.50  135
 19  08:34:45.993  08:35:00.704  28130.50  28134.00  28129.50  28132.25  66
 20  08:35:00.820  08:35:15.704  28134.00  28135.75  28126.25  28129.25  117
 21  08:35:16.402  08:35:30.704  28129.75  28134.75  28128.25  28128.25  82
 22  08:35:31.274  08:35:45.704  28130.25  28134.75  28122.50  28125.50  128
 23  08:35:46.606  08:36:00.704  28126.25  28126.50  28109.00  28112.50  211
 24  08:36:00.849  08:36:15.704  28110.75  28111.25  28095.75  28098.25  209
 25  08:36:15.727  08:36:30.704  28098.25  28110.00  28097.00  28103.75  187
 26  08:36:31.344  08:36:45.704  28104.75  28111.75  28101.25  28108.50  77
 27  08:36:46.241  08:37:00.704  28110.50  28115.25  28105.50  28110.25  139
 28  08:37:00.893  08:37:15.704  28110.75  28123.50  28108.50  28117.25  105
 29  08:37:15.828  08:37:30.704  28116.25  28128.25  28116.25  28128.00  206
 30  08:37:30.711  08:37:45.704  28127.00  28128.00  28117.25  28118.25  97
 31  08:37:45.708  08:38:00.704  28117.25  28118.25  28106.50  28106.50  197
 32  08:38:01.281  08:38:15.704  28105.25  28107.25  28101.00  28102.00  71
 33  08:38:15.944  08:38:30.704  28101.75  28109.75  28101.25  28107.75  66
 34  08:38:31.190  08:38:45.704  28108.50  28114.00  28105.75  28114.00  58
 35  08:38:45.910  08:39:00.704  28113.50  28114.75  28091.00  28097.00  631
 36  08:39:00.999  08:39:15.704  28098.75  28107.25  28096.25  28106.25  97
 37  08:39:15.835  08:39:30.704  28106.50  28110.25  28105.50  28109.25  79
 38  08:39:31.379  08:39:45.704  28110.50  28113.25  28107.75  28112.75  50
 39  08:39:46.839  08:40:00.704  28113.00  28114.25  28109.25  28112.75  54
 40  08:40:00.721  08:40:15.704  28113.75  28114.00  28108.75  28112.25  45
 41  08:40:16.608  08:40:30.704  28113.00  28120.75  28111.75  28114.75  182
 42  08:40:31.079  08:40:45.704  28115.00  28117.25  28114.25  28115.00  26
 43  08:40:46.925  08:41:00.704  28113.25  28113.25  28103.50  28107.00  121
 44  08:41:00.949  08:41:15.704  28107.50  28109.75  28102.75  28106.25  39
 45  08:41:17.614  08:41:30.704  28106.50  28108.25  28102.25  28106.50  89
 46  08:41:30.710  08:41:45.704  28107.50  28108.00  28100.50  28100.50  53
 47  08:41:45.873  08:42:00.704  28100.25  28100.25  28095.25  28097.50  134
 48  08:42:00.767  08:42:15.704  28100.25  28109.50  28098.50  28107.00  107
 49  08:42:16.259  08:42:30.704  28105.25  28116.00  28103.50  28116.00  121
```
