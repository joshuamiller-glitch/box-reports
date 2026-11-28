# BOOK_SPECS_WNP: spec + two test vectors for the two new proven NY PM books of the widened search (W-PLAN-AS; order 1849Z item 7; 28 Nov 2026)

Research note, nothing live touched. Same form as BOOK_SPECS_REPLACEMENT.md: what is SPEC (read from code, file named) and what is my READING. Session codes here are the harness codes (0 Asia, 1 London, 2 NY AM, 3 NY PM); the bar library uses its own session codes (1 London, 2 pre, 3 NY AM, 4 NY PM, sess_id = trading date x 10 + code), the ET windows are the same as in BOOK_SPECS_REPLACEMENT.md section 0.1 (NY PM 12:00-16:00 ET, trading date = ET + 6 h).

## ANSWER FIRST
1. **Both books are defined by their EVENT FILE** (`/mnt/l2/l2vast/_dynexit/ev/WNP001.parquet`, `WNP004.parquet`: ts = signal second, side, stop_pts, tgt_pts, lots = 2, exit_ts = bell) which the exact engine trades. I regenerated both from the stored bar rows with the book's own module (th_grid): **WNP004 1,265 / 1,265 stored events identical; WNP001 1,265 / 1,265 identical.** The regeneration finds a few MORE signals than the stored file, all explained: WNP004 1 (a signal at 15:59:59 ET on 7 Jul 2025, one second before the bell: no entry second exists) and WNP001 8 of the 13 are 15:59:59 ET signals of the same kind; the other 5 are signals of 2 to 4 Nov 2026, after the end of the stored file (the bar store was extended after the extraction). No stored event is missing from the regeneration.
2. **WNP004 = UniRenko bricks (row `urenko_28`) + linear-regression slope sign flip.** Long when the regression slope of the close (80 bricks) divided into ATR(14) units crosses above +0.25 from a state that was short, short when it crosses below -0.25 from long. Bracket target 10 / stop 90 points, 2 lots, both sides, one position.
3. **WNP001 = entropy (surprise) bars made smooth by the median price (row `med_entropy_B080`) + exhaustion bar.** An extreme-delta bar (|delta| >= 2 x EMA20 of |delta| two bars earlier) in the direction of the bar, followed by a bar that fails to extend: trade AGAINST it. Bracket target 80 / stop 40 points, 2 lots, both sides, one position.
4. **Four test vectors (two per book, real data of 1-2 Oct 2026, taken from the exact-engine A-set trades) all replay**: the module run on the full row fires exactly the stated side on exactly the printed last bar (printed in `book_vectors/WNP00?_v?_bars.csv`, stored line values in `_inputs.csv`), and the rule rewritten from the text agrees on the printed values (shown under each vector).
5. **Cannot be given from NQ bars alone**: WNP001's bars are built from the TRADE PRINTS with aggressor side (surprise weights), not from OHLCV bars; they cannot be rebuilt from 1-s bars. WNP004's bricks also need prints (a brick closes on the breaching print) but a live chart renko with the same brick size reproduces them up to the first-print effect. Section 5.
6. Verdict facts: WNP001 income 162,301 over 42 months, weekly max DD -35,260, worst week -9,812, fold A 56,852 / fold B 105,449, both sides positive (long 95,437, short 66,864); WNP004 income 90,008, DD -10,909, worst week -8,422, fold A 19,483 / fold B 70,525 (long 25,713, short 64,294). Same-day null: WNP001 0.945 on the short side, 1.00 long; WNP004 1.00 / 1.00. Widened-search chance cover: 0 qualifiers in 5 shuffled replicates (WIDENED_SEARCH.md).

## 1. WNP004 NY PM `trend_linreg sign` {len 80, width 0.25}, row `urenko_28`, bracket 10/90 (T 10, S 90), both sides
**Bar type: ONE row `urenko_28`** (UniRenko, SPEC `th_bars/build_month.py` L108, `kernels.py` k_renko with B = round(28 x s_rng) ticks, R = B, O = 0, wick 0): a brick closes ON the print that moves price B ticks beyond the previous brick close in the trend direction (open = previous close, close = open +/- B); a reversal brick needs a move of B beyond the previous close the other way and opens at the previous close (UniRenko: reversal = trend size, no 2-brick lag). Bar series reset at every session change and contract change. **s_rng** = (median of the daily 'rng' of the 20 PRIOR dates, >= 5 non-zero days) / R0 (R0 = median of the first 60 dates' rng = 191.5); fixed for the trading date; B = max(2, round(28 x s_rng)) ticks. Vector days: 1 and 2 Oct 2026 s_rng = 2.141, **B = 60 ticks = 15.0 points** (so every true range = 15.0 and ATR(14) = 15.0 on those days). Bar o/h/l/c are the brick prices; v and dlt = print volume and aggressor delta of the prints inside the brick.
**Session window**: signal bar session code 3 (NY PM 12:00-16:00 ET); bell exit 16:00 ET. Only part = 0 bars and not the first bar of the continuous series signal; series continues across session breaks (as BOOK_SPECS_REPLACEMENT.md 0.2).
**Signal (SPEC `th_grid/trig_trend_linreg.py` state_fn / `trend_common.py` hold, frame_flips)**: n = round(80) = 80 bars (variant `sign` is not `_native`, no rescaling; clamp 2..300). slope = rolling OLS slope of the CLOSE over the last 80 bars (`ind.linreg`, window = 80 bars including the current, needs 80 bars); ATR = Wilder RMA(14) of the true range (`ind.atr`, seeded with the SMA of the first 14 values); t = slope x 80 / ATR; state: +1 if t > 0.25, -1 if t < -0.25, else keep the previous state (`hold`, state 0 until the first decision). **Event = true flip**: state is +1 now and was -1 on the previous bar -> LONG; state -1 now and +1 before -> SHORT (a first entry from 0 gives no event). Signal time = `t_close` of the signal brick (the print that closes it), whole seconds. Warm-up 80 bricks.
**One position**: one position at a time; a flip while in the trade is ignored (exact engine: 0 trades opened on events inside an open trade). **Bracket** stop 90 pts, target 10 pts, 2 lots, exit at the target, the stop or the 16:00 bell. Engine entry = signal second + 1 s, market at the tape (2 lots, engine fill model).

### Vectors for WNP004

**Vector WNP004-1 (LONG)**: signal 2026-10-01 12:18:18 ET (epoch 1790871498), brick index 11 of the session (sess_id 202610014), abs idx 387842; engine entry 2026-10-01 12:18:19 ET at **30643.0**, exit 12:32:49 ET at 30653.0 (Target), best 30653.0, worst 30602.5; 2 lots.
Last 4 bricks and stored line values:

| abs_idx | bidx | t_close_et | o | h | l | c | v | dlt |
|---|---|---|---|---|---|---|---|---|
| 387839 | 8 | 2026-10-01 12:13:45 | 30612.5 | 30612.5 | 30597.5 | 30597.5 | 1072.0 | -158.0 |
| 387840 | 9 | 2026-10-01 12:16:32 | 30597.5 | 30612.5 | 30597.5 | 30612.5 | 2090.0 | 122.0 |
| 387841 | 10 | 2026-10-01 12:17:36 | 30612.5 | 30627.5 | 30612.5 | 30627.5 | 1062.0 | 20.0 |
| 387842 | 11 | 2026-10-01 12:18:18 | 30627.5 | 30642.5 | 30627.5 | 30642.5 | 883.0 | 67.0 |

| abs_idx | atr14 | slope | t | state |
|---|---|---|---|---|
| 387839.0 | 15.0 | -0.1251 | -0.667 | -1.0 |
| 387840.0 | 15.0 | -0.0673 | -0.3588 | -1.0 |
| 387841.0 | 15.0 | -0.0087 | -0.0463 | -1.0 |
| 387842.0 | 15.0 | 0.05 | 0.2667 | 1.0 |


**Vector WNP004-2 (SHORT)**: signal 2026-10-01 12:56:00 ET (epoch 1790873760), brick index 30, abs idx 387861; engine entry 2026-10-01 12:56:01 ET at **30569.75**, exit 12:56:44 ET at 30559.75 (Target), best 30559.5, worst 30574.0; 2 lots.
Last 4 bricks and stored line values:

| abs_idx | bidx | t_close_et | o | h | l | c | v | dlt |
|---|---|---|---|---|---|---|---|---|
| 387858 | 27 | 2026-10-01 12:51:56 | 30627.5 | 30627.5 | 30612.5 | 30612.5 | 446.0 | -104.0 |
| 387859 | 28 | 2026-10-01 12:54:04 | 30612.5 | 30612.5 | 30597.5 | 30597.5 | 1803.0 | -101.0 |
| 387860 | 29 | 2026-10-01 12:55:23 | 30597.5 | 30597.5 | 30582.5 | 30582.5 | 1483.0 | -77.0 |
| 387861 | 30 | 2026-10-01 12:56:00 | 30582.5 | 30582.5 | 30567.5 | 30567.5 | 1138.0 | -164.0 |

| abs_idx | atr14 | slope | t | state |
|---|---|---|---|---|
| 387858.0 | 15.0 | 0.1863 | 0.9937 | 1.0 |
| 387859.0 | 15.0 | 0.1144 | 0.61 | 1.0 |
| 387860.0 | 15.0 | 0.0418 | 0.2232 | 1.0 |
| 387861.0 | 15.0 | -0.0591 | -0.3151 | -1.0 |

Check: vector 1: t = 0.0500 x 80 / 15.0 = 0.2667 > 0.25 -> state +1; previous brick t = -0.0463, state -1 (held from earlier t < -0.25) -> flip -> LONG on brick 11. Vector 2: t = -0.0591 x 80 / 15.0 = -0.3151 < -0.25 -> state -1; previous state +1 -> SHORT on brick 30. The module run on the full row (th_grid `trig_trend_linreg`, params len 80 width 0.25 variant sign) returns side +1 at abs idx 387842 and side -1 at 387861, signal times 1790871498 s and 1790873760 s.

## 2. WNP001 NY PM `barnative_absorb exhaust` {dz 2.0, len 20}, row `med_entropy_B080`, bracket 80/40 (T 80, S 40), both sides
**Bar type: ONE row `med_entropy_B080`** = the stored entropy bar row `entropy_B080` with the MEDIAN-PRICE transform (SPEC `th_bars/b2_smooth.py` kind `med`): the close of each bar is replaced by (high + low) / 2, o, h, l, volume, delta unchanged (all prices stored as integer x 16, i.e. price in points = value / 16; unit 0.015625 in the file metadata). **Base bars `entropy_B080`** (SPEC `th_bars/b2_build.py` L36-39, `b2_kern.py` surprise + k_cum, rule `b2_lib.py`): built from the trade prints with aggressor side. Per print the Shannon surprise w = -log2(q), q = p if the print is a buy else 1 - p, where p = trailing EWMA of the buy probability (start 0.5, alpha 0.02, updated after each print, clipped to [0.05, 0.95], state reset at each session start; prints with side 0 weigh 0). A bar closes at the print where the cumulative surprise of the bar reaches S = max(1, thr_surp / 80) (closing print belongs to the bar); thr_surp = median over the 20 PRIOR trading days (needs >= 10) of the session's total surprise (table `/mnt/l2/l2vast/_bars/b2_thr.parquet`, column `surp`, session code 4 for NY PM). Vector days: thr_surp = 105,181.5 (1 Oct 2026), 105,497.4 (2 Oct 2026), so S = 1,314.8 and 1,318.7 bits per bar (about 80 bars per session target). Bar index resets at session and contract change; the unfinished last bar of a session has part = 1 (dropped).
**Session window**: signal bar session code 3 (NY PM); bell exit 16:00 ET.
**Signal (SPEC `th_grid/triggers_b/impl_bn.py` `_exhaust`, `absorb_sig`)**: per bar dl = bar delta; adl = EMA(|dl|, len 20) with alpha = 2/21, first value = first |dl| (continuous over the row, NOT reset at session breaks; `ema` in impl_bn). For bar i (i >= 2): if adl[i-2] > 0 and |dl[i-1]| >= 2.0 x adl[i-2]: if dl[i-1] > 0 and c[i-1] > o[i-1] and c[i] < c[i-1] -> **SHORT** (fade the buying); if dl[i-1] < 0 and c[i-1] < o[i-1] and c[i] > c[i-1] -> **LONG**. Here c is the TRANSFORMED close (the (h+l)/2 median price), o the raw bar open. Event = the state on bar i (a single-bar condition, edge as `core.edge` is not applied: `core.out` takes every non-zero bar except part = 1 and the first bar). Signal time = `t_close` of bar i. Warm-up: the EMA from the start of the store (2023-02); first valid bar i = 2.
**One position**: one at a time. **Bracket** target 80, stop 40, 2 lots, bell exit. Engine entry = signal second + 1 s.

### Vectors for WNP001

**Vector WNP001-1 (LONG)**: signal 2026-10-02 13:19:46 ET (epoch 1790961586), bar 27 of the session (sess_id 202610024), abs idx 303632; engine entry 2026-10-02 13:19:47 ET at **31065.5**, exit 13:24:02 ET at 31026.0 (Stop), best 31069.5, worst 31025.5; 2 lots. Prices below are stored integer x 16 (31064.4 pts = 497030).

| abs_idx | bidx | t_close_et | o | h | l | c | v | dlt |
|---|---|---|---|---|---|---|---|---|
| 303629 | 24 | 2026-10-02 13:07:57 | 497424.0 | 497544.0 | 496904.0 | 497224.0 | 2003.0 | -207.0 |
| 303630 | 25 | 2026-10-02 13:13:15 | 496984.0 | 497188.0 | 496940.0 | 497064.0 | 2034.0 | 38.0 |
| 303631 | 26 | 2026-10-02 13:16:01 | 497000.0 | 497084.0 | 496728.0 | 496906.0 | 1951.0 | -343.0 |
| 303632 | 27 | 2026-10-02 13:19:46 | 496892.0 | 497228.0 | 496832.0 | 497030.0 | 1916.0 | 170.0 |

| abs_idx | dlt | adl20 |
|---|---|---|
| 303629.0 | -207.0 | 172.2734 |
| 303630.0 | 38.0 | 159.4854 |
| 303631.0 | -343.0 | 176.963 |
| 303632.0 | 170.0 | 176.2999 |


**Vector WNP001-2 (SHORT)**: signal 2026-10-02 15:43:54 ET (epoch 1790970234), bar 66, abs idx 303671; engine entry 2026-10-02 15:43:55 ET at **31060.0**, exit 16:00:01 ET at 31072.0 (bell, UWTime), best 31039.5, worst 31090.0; 2 lots. Prices below are stored integer x 16 (31064.4 pts = 497030).

| abs_idx | bidx | t_close_et | o | h | l | c | v | dlt |
|---|---|---|---|---|---|---|---|---|
| 303668 | 63 | 2026-10-02 15:34:08 | 496980.0 | 497092.0 | 496896.0 | 496994.0 | 2022.0 | 68.0 |
| 303669 | 64 | 2026-10-02 15:37:39 | 496984.0 | 497244.0 | 496968.0 | 497106.0 | 2089.0 | 53.0 |
| 303670 | 65 | 2026-10-02 15:40:26 | 497236.0 | 497452.0 | 497200.0 | 497326.0 | 2104.0 | 352.0 |
| 303671 | 66 | 2026-10-02 15:43:54 | 497280.0 | 497280.0 | 496916.0 | 497098.0 | 2032.0 | -184.0 |

| abs_idx | dlt | adl20 |
|---|---|---|
| 303668.0 | 68.0 | 108.3098 |
| 303669.0 | 53.0 | 103.0422 |
| 303670.0 | 352.0 | 126.7525 |
| 303671.0 | -184.0 | 132.2046 |

Check: vector 1: bar i = 27, bar i-1 = 26: dl[26] = -343, adl[25] (EMA20 of |dl| two bars before the signal bar) = 159.485, threshold 2.0 x 159.485 = 318.97, |-343| >= 318.97; dl < 0 and c[26] = 496906 < o[26] = 497000; c[27] = 497030 > c[26] = 496906 -> LONG. Vector 2: bar 66, bar 65: dl[65] = +352, adl[64] = 103.043, threshold 206.1 <= 352; dl > 0, c[65] = 497326 > o[65] = 497236; c[66] = 497098 < c[65] -> SHORT. The module run on the full row returns side +1 at abs idx 303632 and side -1 at 303671.

## 3. Give-backs and walk-forward folds (exact engine, 2 lots, bare bracket, 42 months, A-set; window 2023-04 to 2026-10)
| | WNP001 (80/40) | WNP004 (10/90) |
|---|---|---|
| trades / win rate | 940 / 44.9% | 1,134 / 87.9% |
| income / weekly max DD / worst week | 162,301 / -35,260 / -9,812 | 90,008 / -10,909 / -8,422 |
| L6M / L3M | 69,779 / 24,891 | 13,309 / 11,426 |
| fold A (2023-04 to 2024-12): income / DD / worst | 56,852 / -25,946 / -8,258 | 19,483 / -10,909 / -8,422 |
| fold B (2025-01 to 2026-10): income / DD / worst | 105,449 / -35,260 / -9,812 | 70,525 / -8,327 / -6,521 |
| income by year 2023 / 24 / 25 / 26 | 29.6k / 27.2k / 20.5k / 85.0k | 11.6k / 7.9k / 40.4k / 30.2k |
| long / short income | 95,437 / 66,864 | 25,713 / 64,294 |
| largest single give-back (peak open $ minus realised $) | $4,770 | $8,350 |
| trades giving back > 50% of a peak >= $500 | 388 of 697 | 10 of 25 |
| LOSING trades that were first up >= 50 points | 45 of 940 | 0 of 1,134 |
Reading: WNP001 is a 45%-win, 2:1 book whose losers rarely run up first; the give-back count is high because most trades have a peak near the stop-to-target mid-range. WNP004 is a 88%-win, small-target book: only 25 trades ever reach a $500 peak and 10 of them give more than half back; its single worst give-back is $8,350 (one stop of 90 pts on 2 lots), so its risk is the tail, not the average. Both folds positive for both books and both sides.

## 4. Same-day null, chance cover, status
Same-day null (real signals vs the same bell and day, random time, permuted sides): WNP001 long 1.00 / short 0.945; WNP004 1.00 / 1.00. Chance cover (widened NY PM pool, 113 cells, 5 same-day shuffled replicates with identical filters): 0 qualifiers in every replicate, real 5 (WIDENED_SEARCH.md). Survivor rule (both sides >0, L6M and L3M > 0, >= 3 of 4 years, DD <= 35% of income): both pass. These two books are not in the live set; nothing here changes it.

## 5. WHAT CANNOT BE GIVEN EXACTLY
- **WNP001 bars need the print tape with aggressor side** (surprise weights, EWMA per print, per-session thresholds from 20 prior days' session totals): they cannot be rebuilt from OHLCV or 1-s bars. A live build needs the trade feed with side (the book-event day tables of `b2_lib.py` are the source here) and the trailing threshold table.
- **WNP004 bricks** close on the breaching print; a live UniRenko chart with brick = round(28 x s_rng) ticks (15.0 points on the vector days; s_rng from the 20-day median of the daily range, table `stats_day.parquet`) matches the stored bricks except for first-print / timestamp effects not tested here.
- Both books' look-back runs across session breaks and across days (EMA / regression / ATR on the continuous row), as for every book in BOOK_SPECS_REPLACEMENT.md section 0.2.
- The scoring is of the bare bracket (no live Trade Health, no stack layers): "helps these books at this price" statements for managers are in the design-replay rows (not yet run).

## 6. FILES
Page `autopilot/BOOK_SPECS_WNP.md`. Vectors `autopilot/book_vectors/WNP001_v1_bars.csv`, `_inputs.csv`, `v2`, `WNP004_v1`, `v2` (replay window: abs_idx, sess_id, bidx, t_close, t_close_et, o, h, l, c, v, dlt, part; inputs: stored line values per bar). Code `code/th_planas/spec_regen.py` (regeneration + comparison), `spec_vectors.py` (vectors). Event files `/mnt/l2/l2vast/_dynexit/ev/WNP001.parquet`, `WNP004.parquet`.
