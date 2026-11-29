# IRX_ASIA_BOOKS: Asia (and NY PM / London) inverted-R books that pass a clean pick through 2025-06 AND 2025-09, are buildable on run-merged prints, and were read on the exact engine (IRX_ agent, 29 Nov 2026, order 1447Z item 2; research only, nothing bought, no live system touched)

Labels. **EXACT-ENGINE** = class -2 rows on the L2 exact engine, 2 lots, book alone and bare (no TH / zone / stack / BookLock), 42 months 2023-04..2026-10, weekly max DD on entry day (ET + 7 h), engine fee $2.36 per 2-lot trade. **TICK-TAPE** = IRW estimator or IR2 scorer on run-merged prints, 1 lot, $4.84, 150 ms. **1-s quick-sim** = W-PLAN-AS stage-2 path, 2 lots. **IN-SAMPLE** = months used for the pick (through the cut); **FORWARD** = later months. The exact engine was run on all 42 months and read AFTER the picks were fixed by train-only rules (below). The 16 candidates were chosen from the picks lists by me, so the best of them still carries selection: 3 of 16 are LUCK on the exact engine and several more are weak.


**CORRECTIONS (29 Nov 16:50Z, order 1612Z work; the vector pages win over this page where they differ):**
1. AS02: the EMAs run over ALL SIX segments of the D8 vsess_30 row (not Asia only: Asia-only EMAs reproduce 5 of 489 events) and the unfinished segment-end bar is KEPT (part = 1) in the EMAs, never traded. The section "Bar rule" sentence "the last unfinished bar is dropped" below is wrong for AS02. See IRX_AS02_VECTORS.md.
2. AS06 (and the wave bars AS05, NP01, NP02): the stored events were generated per calendar-month tape (indicators restart each month). AS06 continuous = IRX_AS11 (EXACT-ENGINE 830 trades, $48.4k, weekly DD $9.5k, 4 stops; forward $20.3k). NP01 is identical continuous or monthly (179/179). NP02 is NOT build-ready (see IRX_NP02_BUILD_PACK.md). See IRX_AS06_VECTORS.md, IRX_NP01_BUILD_PACK.md.
3. NP01: the level is the same trading date's ASIA H/L only, not Asia + London (library label mismatch); the row is the wave's own constant-threshold dollar row, not the NY06-D D8 row.
4. Bell exits are the loss side of all these books (AS02: 48 bell losses -$46.5k vs 1 stop).

## ANSWER FIRST (plain words)

| question | answer |
|---|---|
| Asia books that pass (a) clean pick at both cuts, (b) buildable on run-merged prints, (c) hold on the exact engine | **THREE**: IRX_AS02 (vsess_30 + EMA cross, 6/150), IRX_AS06 (dlt_200 + ADX cross, 4/150), IRX_AS05 (vol_6000 + Keltner fade, 4/100, small and soft). Near-pass with more income and more stops: IRX_AS08 / AS07 (dib_70000 + fib60, 8/150 and 15/150): they fail (a) at the 2025-09 cut on the run-merged re-score (4 of 96 brackets pass the gates) and carry 6-8 full stops. Failed: AS01 (vol_150: exact DD $11.1k, 3 stops forward), AS03 (tik_600: forward -$8.8k, 14 stops), AS04 (tik_4000: forward $0.7k). The tsf-bar families (tsf_25_150 etc.) are NOT buildable: they collapse when rebuilt on run-merged prints (the same collapse seen for IRR_AS01 / IRR_AS04). |
| best Asia book | **IRX_AS02**: EXACT-ENGINE 434 trades, net $38.7k, weekly DD $5.0k, 1 full stop in 42 months. FORWARD from 2025-07: $22.6k, DD $3.9k, 0 full stops, 13 of 15 months positive, $1,411 per month vs $597 before. Correlation with NY09 -0.05, no same-day stops, NY09 + AS02 weekly DD $6.2k (NY09 alone $9.1k). Not run on the tick tape (vsess is not an IRW bar); its run-merged quick-sim passes the gates at both cuts, forward $18.2k / $15.3k. |
| NY PM | two pass: **IRX_NP02** (tik_200 + Keltner break_native fade, 25/150: $51.0k, DD $8.9k, 4 stops; forward $23.1k, DD $5.9k, 2 stops) and **IRX_NP01** (dol_800 + on_reject fade, 4/150: $15.5k, DD $4.4k, 0 full stops; forward $5.3k, DD $2.0k). NP03 (library swing_atr ma_ema) fails: DD $27k, 19 stops. |
| London | one passes the exact read, with a caution: **IRX_LO02** (vol_2500 + barnative_profile va_break fade, 15/150): $92.4k, DD $12.1k, 9 stops (1.3 per 100); forward $43.9k, DD $12.1k, 7 stops. London is at chance level in the clean-selection counts (IRX_FORWARD_ALL.md section 2a), so treat LO02 as a lead, not a book. LO01 and LO03 fail forward. |
| gap | The Asia seed after Fri 27 Nov cannot be built from stored data: the trade store ends 13 Nov and the 16-27 Nov Asia sessions are not in it (only NY-hours mbp-10 windows were pulled). Seed files end 13 Nov 01:59 ET. The bar rule restarts at each session (nothing carried) but EMA / ADX / ATR run across bars, so the build must warm them from its own prints for at least 200 bars before taking the first signal. |

## All 16 candidates on the exact engine (EXACT-ENGINE, 2 lots, bare alone; before = months to 2025-06, after = from 2025-07)

| id | session | book (bar + trigger, way, target/stop) | trades | net all $ | weekly DD all $ | full stops all | net to 2025-06 $ | net from 2025-07 $ | DD from 2025-07 $ | stops from 2025-07 | income per month before -> after | corr with NY09 | combo DD with NY09 $ | verdict |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| IRX_AS01 | Asia | vol_150 + keltner break_native#7, with, 8/150 | 226 | 23107 | -11083 | 4 | 15551 | 7555 | -11083 | 3 | 576 -> 472 | -0.07 | -12809 | HOLDS |
| IRX_AS02 | Asia | vsess_30 + ma_ema cross (20, x4), with, 6/150 | 434 | 38701 | -4992 | 1 | 16127 | 22574 | -3925 | 0 | 597 -> 1411 | -0.05 | -6169 | HOLDS |
| IRX_AS03 | Asia | tik_600 + ob15 false_break_native#0, with, 25/150 | 315 | 28157 | -29229 | 15 | 36945 | -8788 | -29229 | 14 | 1368 -> -549 | -0.01 | -23642 | LUCK |
| IRX_AS04 | Asia | tik_4000 + ob5 false_break_native#3, with, 4/150 | 260 | 7076 | -8251 | 2 | 6405 | 672 | -8251 | 1 | 237 -> 42 | -0.02 | -13455 | LOWER |
| IRX_AS05 | Asia | vol_6000 + keltner fade#11 (EMA30, x2.5), with, 4/100 | 272 | 12243 | -7177 | 3 | 1066 | 11177 | -3192 | 1 | 39 -> 699 | -0.02 | -8006 | HOLDS |
| IRX_AS06 | Asia | dlt_200 + adx_di adx_cross (len 10, thr 25), with, 4/150 | 792 | 53561 | -9477 | 3 | 31284 | 22277 | -9477 | 3 | 1159 -> 1392 | 0.04 | -8704 | HOLDS |
| IRX_AS07 | Asia | dib_70000 + fib60 false_break_native, with, 15/150 | 440 | 73827 | -9046 | 8 | 41983 | 31844 | -9046 | 8 | 1555 -> 1990 | -0.04 | -11157 | HOLDS |
| IRX_AS08 | Asia | dib_70000 + fib60 false_break_native, with, 8/150 | 456 | 49934 | -7742 | 6 | 24850 | 25083 | -7742 | 6 | 920 -> 1568 | -0.02 | -7813 | HOLDS |
| IRX_AS09 | Asia | vsess_30 + ma_ema cross (20, x4), with, 4/150 | 440 | 21257 | -5312 | 1 | 8030 | 13227 | -3484 | 0 | 297 -> 827 | -0.06 | -7289 | HOLDS |
| IRX_AS10 | Asia | vsess_30 + ma_ema cross (20, x4), with, 4/120 | 440 | 16537 | -8704 | 3 | 4165 | 12372 | -4339 | 1 | 154 -> 773 | -0.05 | -8284 | HOLDS |
| IRX_NP01 | NY PM | dol_800 + structure_level on_reject#2, fade, 4/150 | 174 | 15519 | -4352 | 0 | 10196 | 5323 | -2019 | 0 | 378 -> 333 | 0.00 | -11397 | HOLDS |
| IRX_NP02 | NY PM | tik_200 + keltner break_native#2, fade, 25/150 | 190 | 50967 | -8872 | 4 | 27910 | 23057 | -5907 | 2 | 1034 -> 1441 | -0.04 | -9646 | HOLDS |
| IRX_NP03 | NY PM | swing_atr_0.25 + ma_ema cross_native (30, 1.0), with, 10/150 | 831 | 64974 | -27211 | 19 | 58508 | 6466 | -27211 | 11 | 2167 -> 404 | 0.03 | -27306 | LOWER |
| IRX_LO01 | London | vol_450 + keltner break#2, with, 4/100 | 175 | 10357 | -8704 | 3 | 12913 | -2556 | -8704 | 2 | 478 -> -160 | 0.20 | -10755 | LUCK |
| IRX_LO02 | London | vol_2500 + barnative_profile va_break#0, fade, 15/150 | 693 | 92415 | -12137 | 9 | 48471 | 43944 | -12137 | 7 | 1795 -> 2746 | 0.03 | -11669 | HOLDS |
| IRX_LO03 | London | mom_112 + zones retest_native, fade, 12/120 | 405 | 8654 | -27896 | 11 | 18139 | -9485 | -27896 | 9 | 672 -> -593 | -0.04 | -20904 | LUCK |

Verdict rule (as IRV): HOLDS = income per month after >= 70% of before and net after > 0; LOWER = positive but below 70%; LUCK = net after <= 0. AS05, AS09, AS10 "HOLD" partly because 'before' was weak. Files: irx/IRX_exact_all16.csv, irx/exact_asia.csv, irx/exact_months_*.csv.

## How the candidates were picked (train only)

- Library pool (record-level bars; W-PLAN-AS stage 1-2 re-run with months through 2025-06 and through 2025-09; real pool plus 3 shuffled replicates): Asia combinations that pass ALL gates at BOTH cuts: **519 real vs 73 / 93 / 111 in the three shuffled replicates** (about 5.5x chance). 393 of the 519 sit on bar rows that exist as run-merged rows (D8 bars_c or rebuilt _bars_rm); dropping book / cancel-message, cross-market and live-seven triggers leaves 376. With stop >= 90 pt, at most 3 full stops per 100 forward at both cuts and forward not LUCK at either cut: 18 combinations in four families (tsf_25_150 swsr15, vsess_30 ma_ema cross, dib_70000 fib60, tsf_10_120 kama). Their events were re-extracted on the run-merged rows and re-scored (1-s quick-sim): the two tsf families FAIL (gates fail at both cuts), vsess_30 ma_ema cross 6/150 PASSES both cuts (forward $18.2k / $15.3k, 1 stop each), dib_70000 15/150 passes 2025-06 only.
- Wave pool (IRW run-merged bars, 26 configs, TICK-TAPE, top 100 by training ratio per exit at BOTH cuts): 79 in both lists, 41 positive forward at both. Cells with a stop of at least 100 pt were replayed on the exact engine: AS01, AS04, AS05, AS06 (AS06's market 4/150 cell ranks 34 / 12, AS05's 4/100 cell 56 / 19). The 60-minute-exit cells were not replayed (the event replay holds to the bell).
- NY PM and London: same two sources, same rule (top picks at both cuts, positive forward at both).
- Buildability filter (b): bars from prints only (price, size, aggressor side); no cancel / order-book triggers; no other-market triggers; no pre-market dependence (Asia 18:00-02:00 ET).

## BUILD PACKS (IR_NY09_BUILD_PACK format)

Common to all three: prints = run-merged NQ trade prints (consecutive same price and same side merged, first timestamp kept, never across a session or contract change); session = Asia 18:00:00 to 02:00:00 ET (trading date = next calendar date for the evening part); signals only inside the Asia session; one position at a time; bracket from the entry fill; hold to the 02:00 bell. Orders come from the exact engine's event replay (the mechanics of the IRR_NY09 exact rows, 2 lots, TH / zones / stacks / BookLock off). The feed needs only prints with aggressor side; no L2.

### IRX_AS02: vsess_30 + EMA(20)/EMA(80) cross, with, target 6 / stop 150

**1. Bar rule (run-merged prints, session restart).** **vsess_30** = session-volume clock: a bar closes at the first print at which the bar's cumulative size >= max(median of the previous 20 Asia sessions' total volume / 30, 1) contracts (bar volume about 2,500 in early Nov 2026); the closing print stays in the bar; the last unfinished bar is dropped; the first print of each Asia session opens a new bar; the threshold uses the previous 20 sessions only (shift 1). Spec: code/th_bars/spec.py and build_month.py (vsess, k_cum mode 0); D8 rows _d8spec/bars_c/vsess_30.

**2. Trigger rule.** **trend_ma_ema cross, hyst 0, len 20, ratio 4**: fast = EMA(20) of bar closes, slow = EMA(80) of bar closes (alpha 2/(n+1), seeded with the first close, series runs across sessions, no reset); state = +1 while fast > slow, -1 while fast < slow; a signal is a true flip (-1 to +1 = long, +1 to -1 = short) evaluated at each bar close; traded in its own direction (with). Code: th_grid/trig_trend_ma_ema.py (cross), trend_common.frame_flips.

**3. Order, bracket, exit.** Entry at the bar close that produced the flip (event time = the closing print), target 6 pt, stop 150 pt, 2 lots, hold to the 02:00 ET bell; one position at a time (a flip while in a trade is skipped).

**4. Exact engine, 2 lots, bare alone, 42 months (EXACT-ENGINE; engine fee $2.36 per 2-lot trade; tick-tape fee basis = minus $7.32 per trade).** 434 trades, net $38,701 ($35,524 at the tick-tape fee), weekly max DD $4,992, full stops 1 (0.23 per 100). Before 2025-07 (27 months, IN-SAMPLE for the clean picks): $16,127, $597 per month. From 2025-07 (16 months, FORWARD): $22,574, weekly DD $3,925, 0 full stops, $1,411 per month; from 2025-10 (13 months): $20,164. forward months with trades 15 of 16 (no trades in 2025-11, no engine data that month, same as NY09): positive 13, negative 2, worst month $-2034. Month by month (YY-MM net $): 25-07 +1317, 25-08 +96, 25-09 +997, 25-10 +1725, 25-12 +1706, 26-01 +2988, 26-02 +2417, 26-03 -2034, 26-04 +2837, 26-05 +168, 26-06 +2937, 26-07 -14, 26-08 +1824, 26-09 +2759, 26-10 +2852

**5. Pick-earlier / read-later.** Clean pick: passes all gates at both cuts. Run-merged re-score (1-s quick-sim, 2 lots, FORWARD): through 2025-06 train net $18.4k, DD $4.8k, then forward $18.2k, DD $5.3k, 1 full stop; through 2025-09 train $21.2k, forward $15.3k, DD $5.3k, 1 stop. Neighbours (EXACT-ENGINE): 4/150 (IRX_AS09) $21.3k, DD $5.3k, 1 stop, forward $13.2k; 4/120 (AS10) $16.5k, DD $8.7k, 3 stops; the 6-point target is the top of the plateau. The fade version at ratio 3 (4/150) passes the gates but is about zero forward.

**6. Overlap with NY09 (EXACT-ENGINE, 2 lots, IRR_NY09 per-day thresholds 4/150, same 42 months).** daily P&L correlation -0.05; same-day full stops with NY09: 0; weekly max DD of NY09 alone $9,057, of NY09 + this book $6,169.

**7. Seed, feed, gap.** The threshold needs the previous 20 Asia sessions' volume. The trade store ends 13 Nov, so no Asia seed exists after 27 Nov (gap above). Seed: irx/seed_vsess_30_bars200.csv = last 200 Asia bars to 13 Nov 01:59 ET (session, bar number, close time ET, O/H/L/C, volume, threshold). Last 10 exact-engine trades (to 27 Oct, all targets): irx/last10_AS_IRX_AS02.csv. Feed: prints with aggressor side only, no L2.


### IRX_AS06: dlt_200 + ADX(10) cross through 25 (DI sign), with, target 4 / stop 150

**1. Bar rule (run-merged prints, session restart).** **dlt_200** = delta bar: a bar closes at the first print at which |cumulative (size x aggressor side)| of the bar >= 200 contracts (buy +1, sell -1, unclassified 0); the closing print stays in the bar; the last unfinished bar is dropped; the first print of each session restarts the bar. Code: ir4/IR4T_run.py delta_bars.

**2. Trigger rule.** **trend_adx_di adx_cross, len 10, thr 25** (grid index 5): Wilder DI+/DI- and ADX, length 10, on bar highs / lows / closes (series runs across sessions); state = sign(DI+ - DI-) while ADX >= 25, else 0; a signal fires on the bar at which the state becomes +1 or -1 from any different state (including from flat), traded in that direction (with). Code: th_grid/trig_trend_adx_di.py, trend_common.frame_entries, ind.adx_di.

**3. Order, bracket, exit.** Entry at the signal bar close, target 4 pt, stop 150 pt, 2 lots, hold to the bell; one position at a time.

**4. Exact engine, 2 lots, bare alone, 42 months (EXACT-ENGINE; engine fee $2.36 per 2-lot trade; tick-tape fee basis = minus $7.32 per trade).** 792 trades, net $53,561 ($47,764 at the tick-tape fee), weekly max DD $9,477, full stops 3 (0.38 per 100). Before 2025-07 (27 months, IN-SAMPLE for the clean picks): $31,284, $1,159 per month. From 2025-07 (16 months, FORWARD): $22,277, weekly DD $9,477, 3 full stops, $1,392 per month; from 2025-10 (13 months): $18,978. forward months with trades 15 of 16 (no trades in 2025-11, no engine data that month, same as NY09): positive 12, negative 3, worst month $-6640. Month by month (YY-MM net $): 25-07 +2968, 25-08 +1400, 25-09 -1069, 25-10 +2695, 25-12 +720, 26-01 +3325, 26-02 +13, 26-03 +4729, 26-04 +3447, 26-05 +2970, 26-06 +2252, 26-07 -6640, 26-08 +3946, 26-09 -4459, 26-10 +5980

**5. Pick-earlier / read-later.** Clean pick: top-100 training rank at both cuts (rank 34 and 12; market entry, bell exit; TICK-TAPE run-merged, 1 lot): forward 2025-07+ $6.9k, DD $5.4k (ratio 1.3); 2025-10+ $5.7k (ratio 1.1). A modest tick-tape result that the exact engine reads higher ($22.3k at 2 lots forward, 3 stops, DD $9.5k). Other (len, threshold) pairs were not tested on the exact engine.

**6. Overlap with NY09 (EXACT-ENGINE, 2 lots, IRR_NY09 per-day thresholds 4/150, same 42 months).** daily P&L correlation +0.04; same-day full stops with NY09: 0; weekly max DD of NY09 alone $9,057, of NY09 + this book $8,704.

**7. Seed, feed, gap.** Most trades of the three (about 19 per month) and the largest forward drawdown: weekly DD $9.5k (2026-07 -$6.6k, 2026-09 -$4.5k). Seed: irx/seed_dlt_200_bars200.csv (last 200 Asia bars to 13 Nov; the series runs across sessions so the build must warm ADX for at least 200 bars). Last 10 exact trades: irx/last10_AS_IRX_AS06.csv.


### IRX_AS05: vol_6000 + Keltner(EMA 30, ATR 10, x2.5) fade, with, target 4 / stop 100

**1. Bar rule (run-merged prints, session restart).** **vol_6000** = volume bar: closes at the first print at which cumulative size >= 6,000 contracts (about 13 bars per Asia session), closing print stays in the bar, session restart, last unfinished bar dropped. Code: ir2/IR2_core.py volume_bars.

**2. Trigger rule.** **bands_keltner fade (plain, grid index 11)**: channel = EMA(30) of closes +- 2.5 x ATR(10) (Wilder), series across sessions; signal = a close back inside the channel after at least one close outside it: short after an upper-band excursion, long after a lower-band one; traded in that signal direction (with). Code: th_grid/trig_bands_keltner.py, bandlib_wgrida.events (fade).

**3. Order, bracket, exit.** Entry at the signal bar close, target 4 pt, stop 100 pt, 2 lots, hold to the bell; one position at a time.

**4. Exact engine, 2 lots, bare alone, 42 months (EXACT-ENGINE; engine fee $2.36 per 2-lot trade; tick-tape fee basis = minus $7.32 per trade).** 272 trades, net $12,243 ($10,252 at the tick-tape fee), weekly max DD $7,177, full stops 3 (1.10 per 100). Before 2025-07 (27 months, IN-SAMPLE for the clean picks): $1,066, $39 per month. From 2025-07 (16 months, FORWARD): $11,177, weekly DD $3,192, 1 full stops, $699 per month; from 2025-10 (13 months): $9,980. forward months with trades 15 of 16 (no trades in 2025-11, no engine data that month, same as NY09): positive 11, negative 4, worst month $-1941. Month by month (YY-MM net $): 25-07 +793, 25-08 +604, 25-09 -200, 25-10 +1566, 25-12 -269, 26-01 +631, 26-02 +468, 26-03 +1596, 26-04 +1251, 26-05 +2207, 26-06 +1907, 26-07 -1941, 26-08 +1409, 26-09 -1067, 26-10 +2222

**5. Pick-earlier / read-later.** Clean pick: top-100 training rank at both cuts (rank 56 / 19; stop-limit, bell; TICK-TAPE run-merged): forward ratio 1.4 / 1.3 at 1 lot. EXACT-ENGINE: before 2025-07 only $1.1k in 27 months (weak in-sample on the engine), forward $11.2k with DD $3.2k and 1 stop. The HOLDS verdict is soft.

**6. Overlap with NY09 (EXACT-ENGINE, 2 lots, IRR_NY09 per-day thresholds 4/150, same 42 months).** daily P&L correlation -0.02; same-day full stops with NY09: 0; weekly max DD of NY09 alone $9,057, of NY09 + this book $8,006.

**7. Seed, feed, gap.** Small book (about $700 per month forward), only about 13 bars per session so EMA(30) needs more than two sessions of warm-up. Seed: irx/seed_vol_6000_bars200.csv (282 Asia bars in the store window 12 Oct - 13 Nov; last 200 given). Last 10 exact trades: irx/last10_AS_IRX_AS05.csv.


### Near-pass, not packed: IRX_AS08 / AS07 (dib_70000 dollar-imbalance bars + fib60 false_break_native {M 1, k 0.5}, with, 8/150 and 15/150)
EXACT-ENGINE 8/150: 456 trades, $49.9k, DD $7.7k, 6 stops (1.3 per 100); forward 2025-07+ $25.1k, DD $7.7k, 6 stops, 10 of 15 months positive, worst month -$5.8k. 15/150: $73.8k, DD $9.0k, 8 stops; forward $31.8k. Not in the top 3 because the run-merged re-score fails the gates at the 2025-09 cut and the full-stop rate is 3-5x AS02's. dib_70000 is a D8 run-merged row (buildable). If the relay accepts 6-8 stops per 42 months for more income, it is the next one to pack.

## NY PM and London (summary; packs on request)

| id | book | exact all (EXACT-ENGINE, 2 lots) | forward from 2025-07 | verdict |
|---|---|---|---|---|
| NP01 | dol_800 + structure_level on_reject#2, fade, 4/150 | 174 trades, $15519, DD $4352, 0 stops | $5323, DD $2019, 0 stops | HOLDS |
| NP02 | tik_200 + keltner break_native#2, fade, 25/150 | 190 trades, $50967, DD $8872, 4 stops | $23057, DD $5907, 2 stops | HOLDS |
| NP03 | swing_atr_0.25 + ma_ema cross_native (30, 1.0), with, 10/150 | 831 trades, $64974, DD $27211, 19 stops | $6466, DD $27211, 11 stops | LOWER |
| LO01 | vol_450 + keltner break#2, with, 4/100 | 175 trades, $10357, DD $8704, 3 stops | $-2556, DD $8704, 2 stops | LUCK |
| LO02 | vol_2500 + barnative_profile va_break#0, fade, 15/150 | 693 trades, $92415, DD $12137, 9 stops | $43944, DD $12137, 7 stops | HOLDS |
| LO03 | mom_112 + zones retest_native, fade, 12/120 | 405 trades, $8654, DD $27896, 11 stops | $-9485, DD $27896, 9 stops | LUCK |


## Files
irx/IRX_exact_all16.csv, exact_asia.csv, exact_months_*.csv, last10_*.csv, seed_*_bars200.csv, asia_fw.csv, rm/ (run-merged quick-sim re-score), ev/ (event files), code/irx/ (IRX_events.py, IRX_exact.py, IRX_rm_eval.py, IRX_asia_fw.py, IRX_seed.py, IRX_asia_tt.py). Exact rows: sets TL3_DX_AS_IRX_AS01..AS10_A, TL3_DX_NP_IRX_NP01..03_A, TL3_DX_LO_IRX_LO01..03_A (class -2, queued 14:55Z-15:11Z, finished within minutes).

## Not done / caveats
- Exact rows are 2 lots bare alone; the book-of-books weekly-DD scaling (order item 3) is not in this page.
- 60-minute exit variants of wave cells were not replayed (the event replay holds to the bell).
- The entry order type of event rows follows the engine's event-replay convention, not the wave's stop-limit / market variants. Tick-tape numbers for the same cells are fragile to the order convention (AS01: stop-limit 1.5 vs stop-market 4.4 on the IR2 scorer).
- No date-shift luck test on the exact rows. The Asia pool is 5.5x chance at the gates, but 16 candidates were read on the exact engine and 3 failed outright, so expect some HOLDS to fade.
- Seed gap 16-27 Nov (above).
