# IRV_WAVE_VALIDATION: independent check of the IRW run-merged wave (IRV_ agent, first page 29 Nov 09:45Z; research only, nothing bought, no live system touched)

Labels used on every number: **TT-RM** = tick-tape estimator replayed on run-merged prints (the IRW method: 1 lot, $4.84 round trip, 150 ms delay, trade-through fills; NOT the L2 exact engine, which I did not run); **TT-IR2** = the same trades on the raw tick tape with the IR2 scorer convention (signal stamped whole second, order at +1 s, bracket measured from the last print); **IN-SAMPLE** = picked and scored on the same months; **FORWARD** = picked on earlier months only, scored on later untouched months. Daily-close max DD in the selection tables, trade-level max DD in the recount tables.

## PLAIN-WORDS TABLE (NY AM top 5 of the IRW wave)

| # | NY AM cell | IRW headline (TT-RM, IN-SAMPLE, 60-min / bell) | IR2 scorer recount (TT-IR2, 60-min / bell) | picked on fold A only, scored on fold B (TT-RM, FORWARD) | verdict |
|---|---|---|---|---|---|
| W1 | uni-renko 64 (16 pt bricks), prior-day-level reject, fade, stop-market +1 pt, 4/100 | 24.2 / 20.1 (221 fills, 0 full stops) | **6.3 / 6.2** (224 trades, net $12.6k, ONE full stop -$2,005 appears; NY09 on the same scorer 10.9 / 11.7) | rank 12 of 2,343 gate passers on fold A (60-min); fold B (2025-04..2026-10): net $8,635, DD $545, ratio 15.8, 18 of 19 months positive | **LOWER** (still positive; below NY09 once the order is 1-2 s later; forward at 150 ms holds) |
| W2 | range-32, prior-day reject #2, fade, stop-limit +2 ticks, 4/150 | 17.0 bell (60-min 5.8) | 3.5 bell / 2.7 | not in my forward sample yet (rg_32 still running) | **LOWER** |
| W3 | tick-600, overnight-level reject #2, fade, stop-market, 4/150 | 14.5 / 15.8 | 2.2 / 2.4 (one full stop) | not in my forward sample yet (tik_600 still running) | **LOWER** |
| W4 | uni-renko 64, prior-day reject, fade, MARKET, 8/100 | 12.9 / 12.8 | **12.9 / 12.8** (236 trades, net $25.9k, DD $2,005) | rank 241 on fold A (ratio 4.5) -> fold B net $17.6k, DD $1.7k, ratio 10.4; rank 71 / 39 when picked through 2025-06 / 2025-09 | **STANDS** (about NY09 level, not a gain over it) |
| W5 | dollar-800, sdx3 retest, WITH, stop-market, 25/150 | 9.5 / 11.5 (~100 full stops in 1,649) | 7.4 / 7.4 (DD $18.5k) | not tested exactly: the sdx3-retest WITH family appears in the NY AM top 20 at the cuts only as dol_800 market 15/100, which scores 1.0 to 1.4 in the test | **LOWER** |

Short answers: (1) the 24.2 is best-of-5.8M and one 4-point-target / 100-point-stop trade (-$2,005 against +$75 wins) changes it to about 6: it is a "no stop yet" number, not a measured one. (2) It is NOT pure selection luck: picked on fold A only it ranks 12th and holds on fold B (15.8), while the other top-20 picks from the same ranking do not hold (below). (3) No look-ahead was found. (4) Use it as a LEAD at ratio about 6 to 15 depending on how fast the build can place the order, not as 24.2 vs NY09 11.8.

## 1. Honest forward test (re-selection on earlier months, untouched later months)

Method: the IRW run (code/irw/IRW_run.py, same bars, triggers, entry orders, fills, 150 ms) was re-run by me on the same 43 months with 8 brackets (T 4, 8, 15, 25 x S 100, 150; the 21-bracket grid was too slow on this box; the winners' brackets are inside) and ALL 220 trigger sets; **12 of 26 bar configs finished at the time of this page** (ur_40, ur_64, cr_32, cr_48, rg_64, vol_1100, vol_2500, vol_6000, dol_800, tik_4000, dlt_600, dlt_1500; the finer bars, tik_600 and rg_32 are still running; this page is updated when they land). Stage-1 gates re-applied on the TRAINING months only (net > 0, first part > 0, last 6 months > 0, last 3 months > 0, walk-forward >= 0.58 on >= 4 picks, fills >= 150), ranked by net / daily-close max DD at 150 ms, duplicates (identical monthly profile) removed, top 20 per session and exit scored on the later months (daily-close DD of that window, FORWARD). Three cut points: A only (train 2023-04..2025-03, test 2025-04..2026-10), 2025-06 (test 2025-07..2026-10) and 2025-09 (test 2025-10..2026-10, 13 months, the one you asked for).

Cut 2025-09 (test 2025-10..2026-10), top 20 per session / exit, 8 groups = 160 picks:

| session | exit | gate passers | top 20 positive in test | median ratio in-sample | median ratio in test | decay |
|---|---|---|---|---|---|---|
| Asia | bell | 3,456 | 10 | 12.9 | -0.04 | 100% |
| Asia | 60 min | 3,225 | 9 | 8.5 | -0.11 | 100% |
| London | bell | 8,234 | 5 | 10.5 | -0.29 | 103% |
| London | 60 min | 6,435 | 6 | 8.7 | -0.39 | 104% |
| NY AM | bell | 3,004 | 11 | 9.5 | 0.44 | 95% |
| NY AM | 60 min | 3,468 | 10 | 9.1 | 0.19 | 98% |
| NY PM | bell | 5,246 | 12 | 8.1 | 0.39 | 95% |
| NY PM | 60 min | 2,843 | 14 | 7.2 | 1.31 | 82% |
| pooled | | | **77 of 160** | 9.1 | **-0.07** | about 100% |

Cut A-only (test = fold B): pooled 47 of 160 positive, median test ratio -0.45; cut 2025-06: 55 of 160, -0.45. Reference: ALL gate passers (not only the top 20) are positive in the test in 33-48% of cases with a median ratio of -0.1 to -0.4. NY09 itself on the same windows: in-sample 12.3 (60-min), test window 2025-10..2026-10 ratio 3.3 (net $9.6k, DD $2.9k, one stop on 2 Mar 2026), so the test window is not an easy one to compare against.

**Reading:** picked the way the wave picks, the top 20 of a session do NOT carry their in-sample ratio forward: about half stay positive, the median ratio goes from about 9 to about 0. Most of the headline ratios of this kind are selection. The wave's "luck test" (date shift, floor p 0.048 for every finalist) cannot tell the survivors from the rest.

**NY AM, the specific cell.** The ur_64 prior-day-reject fade cells ARE among the survivors. Rank among the NY AM gate passers and the later-months result (TT-RM, FORWARD, 60-min):

| cut | cell | rank on training months | ratio in training | test net | test DD | test ratio |
|---|---|---|---|---|---|---|
| A only | stop-market 4/100 | 12 of 2,343 | 9.5 | $8,635 | $545 | 15.8 |
| A only | market 4/100 | 9 | 10.3 | $7,332 | $1,855 | 4.0 |
| A only | market 8/100 (W4) | 241 | 4.5 | $17,587 | $1,695 | 10.4 |
| 2025-06 | stop-market 4/150 | 10 of 3,039 | 11.8 | $7,272 | $545 | 13.3 |
| 2025-06 | market 8/100 (W4) | 71 | 6.2 | $14,463 | $1,695 | 8.5 |
| 2025-09 | stop-market 4/150 | 6 of 3,468 | 12.2 | $7,065 | $0 | no losing day |
| 2025-09 | market 8/100 (W4) | 39 | 6.8 | $13,437 | $1,695 | 7.9 |

(The bracket in each cut is the one the training months favoured: 4/100, 4/150 and 4/150 stop-market are the same bars and trigger, only the stop differs.) Test windows contain 12-18 positive months of 13-19. Same trigger on a different bar (classic renko 48, prior-day reject fade) is rank 3 to 5 on training months and LOSES in the test (-$3.6k to -$8.2k): the result is bar-edge dependent, like NY09's own fixed-threshold test.

**Family view.** Of the NY AM top-20 lists, prior-day / overnight level-reject (structure_level) fills 7 to 11 places in the wave (in-sample finalists: NY AM 9 and 7 of 20, NY PM 8 and 11), but NOT London or Asia, where bar-native profile and moving-average books lead. In the forward lists structure_level is the largest family at the A-only and 2025-06 cuts (37 and 32 of 160) and only 10 of 37 and 12 of 32 are positive in the test (median ratio -0.5 / -0.6); at the 2025-09 cut 10 of 16 positive, median 1.6. So the family is NOT reliably forward-positive; one bar (uni-renko 64) carries it. On the other instruments (IRW_OTHER_INSTR.md, ES / YM / RTY / GC / CL, 18 months) the top 10 of each are all structure_level, but the direction is not the NQ one: YM 9 of 10 are "with" prior-day reject, CL 8 of 10 "with", GC 6 "with" / 4 "fade", ES mixed, RTY 4 "with" / 6 "fade"; NQ winners are all "fade" (continuation after a failed reject). Same family name, opposite direction on half of the instruments, and only 18 months with finalists that all hit the date-shift floor: this is consistent with "the small-target / wide-stop shape on level-touch signals finds high win rates everywhere" and is NOT independent confirmation of the NQ direction.

## 2. Recount of the NY AM top 5 (IR2 scorer, leg conservation, trade counts, DD from the trade series)

TT-RM column = my trade-level replay of the IRW row; it reproduces the IRW page EXACTLY (trade counts, net $, max DD, all 26 rows; the replay equals IRW's own run_cell_log on all 26 cells x 43 months). Per-trade check net = gross - slippage - fee holds to 0.0 ticks on every trade (columns "cons"). Max DD is from the trade series in exit order (daily-close DD also in irv/IRV_recount_table.csv).

| cell | exit | IRW page: trades / net / DD / ratio | TT-RM replay | TT-IR2 (signal second +1 s): trades / net / DD / ratio | full stops RM -> IR2 |
|---|---|---|---|---|---|
| W1 ur_64 pd_reject#1 fade stpmkt 4/100 | 60 min | 221 / $14,175 / $585 / 24.2 | same | 224 / $12,571 / $2,005 / 6.3 | 0 -> 1 |
| W1 | bell | 221 / $13,935 / $695 / 20.1 | same | 224 / $12,511 / $2,005 / 6.2 | 0 -> 1 |
| W2 rg_32 pd_reject#2 fade stplim2 4/150 | bell | 194 / $12,426 / $730 / 17.0 | same | 212 / $10,714 / $3,035 / 3.5 | 0 -> 1 |
| W2 | 60 min | (not in finalists) | 194 / $10,056 / $1,740 / 5.8 | 212 / $8,339 / $3,088 / 2.7 | |
| W3 tik_600 on_reject#2 fade stpmkt 4/150 | bell | 156 / $10,055 / $635 / 15.8 | same | 158 / $7,110 / $3,005 / 2.4 | 0 -> 1 |
| W3 | 60 min | 156 / $9,755 / $675 / 14.5 | same | 158 / $6,550 / $3,005 / 2.2 | |
| W4 ur_64 pd_reject#1 fade mkt 8/100 | bell | 236 / $25,688 / $2,005 / 12.8 | same | 236 / $25,678 / $2,005 / 12.8 | 3 -> 3 |
| W4 | 60 min | 236 / $25,923 / $2,005 / 12.9 | same | 236 / $25,918 / $2,005 / 12.9 | 3 -> 3 |
| W5 dol_800 sdx3 retest#0 WITH stpmkt 25/150 | bell | 1,649 / $147,359 / $12,857 / 11.5 | same | 1,651 / $137,279 / $18,466 / 7.4 | 106 -> |
| W5 | 60 min | 1,705 / $150,788 / $15,883 / 9.5 | same | 1,711 / $137,879 / $18,736 / 7.4 | |

Trade counts differ by +2 to +20 in the IR2 column because a later order changes which signals find a free slot and fill inside the window; nothing is double counted. **Why W1 drops:** the only change is ONE trade: the short signalled 2025-02-28 10:07 ET is taken 1 s later at a worse moment and runs 100 points against (full stop, -$2,005); with the 150 ms order the same signal fills early and takes its 4 points. Delay ladder on the IRW convention (order delay on entry and protective orders, 60-min exit): W1 ratio 24.2 at 150 ms, 23.5 at 500 ms, **6.1 at 1,000 ms, 5.0 at 1,500 ms, 2.4 at 2,000 ms**; net stays $7-12k. W4 (market order) is flat from 150 to 1,500 ms (12.9-14.0) and falls to 8.8 at 2 s and 4.1 at 3 s. So the lead is a speed claim: at 150-500 ms it is 20+, at 1 s or more it is single digits.

Verdicts per cell (basis: TT-IR2 ratio against NY09 on the same scorer, 10.9 / 11.7): W1 LOWER, W2 LOWER, W3 LOWER, W4 STANDS (about equal to NY09, not a gain), W5 LOWER. None WITHDRAWN: all stay positive after slippage and fees.

## 3. Look-ahead checks

| check | result |
|---|---|
| Prefix invariance: signals computed on the first 20 / 45 / 70 / 93% of a month equal the full-month signals on every completed bar (10 distinct bar x trigger pairs = all five NY AM winners, the NY PM, London winners; 6 months spread 2023-06..2026-09; 240 tests) | **0 differences** in 10 of 10; bar series identical in all 240 |
| Signal and order time | IRW signal = the completing print itself (not a stamped second); first fill >= 150 ms after it in every trade (min 0.150 s over 13 cells); no fill index at or before the signal print |
| "Stamped at start of second" | not present in IRW (print timestamps to the nanosecond); the IR2 convention (+1 s) is the more conservative one and is what the IR_AS01 answers use; effect is the W1 / W2 / W3 / W5 drop above |
| Volume / dollar / delta bars: run-merged print carries the SUM of its records but is stamped with the FIRST record's time, so a threshold crossed inside a run is "known" a few ms to seconds early | tested by moving each signal to the raw record where the threshold is really crossed (V2 in irv/IRV_recount_table.csv): W5 11.5 -> 11.5, vol_450 / vol_2500 / dlt_200 within 3%; **no effect found**. Price bars (renko, range) and tick-count bars are not affected. |
| Month-start effects | each month tape is built alone (ATR and prior-day levels start empty). With the previous month added, 232 of 246 W1 NY AM signals are the same, 14 extra appear, 0 disappear: the backtest misses some early-month signals, it does not invent any |
| Known soft spot | bar-edge fragility: the same trigger on classic renko 48 fails forward; NY09's own fixed-threshold result flips sign by bar size |

## 4. Buildability, W1 / W4 (the cells that stand or nearly stand)

- Feed: needs print records with aggressor side from the trades feed (D8 print rule: consecutive same price, same side, same session segment merged, first record time kept); no L2 depth is used. Orders: W4 is a market order, W1 a stop-market 1 point beyond the signal bar's close price (resting order, cancelled after 60 s or 3 bars).
- Bars: **uni-renko 64** = price bricks of 64 ticks (16 points) in both directions, a brick closes at the first print at or beyond close +- 64 ticks (several bricks on a gap), the new brick opens at the previous close, no reversal offset; the row RESTARTS at each session start (the first print of London 02:00, NY AM 09:30, NY PM 12:00, Asia 18:00 ET opens a fresh brick; nothing carried); unfinished last brick dropped. Code: IR2_core.renko_bars(px, seg, 64, 64, 0).
- Trigger: structure_level pd_reject, variant parameter buf 0.25 (index 1). On bar b: prior-day low PDL and high PDH = lowest low / highest high of the PREVIOUS trading date over sessions London (02:00-08:30), NY AM, NY PM (**pre-market 08:30-09:30 prints and Asia are not in the level**; trading date rolls at 18:00 ET); ATR = Wilder 14 of the bars (first value = the first bar's range, no simple-mean seed), run continuously over the whole bar row. Native side LONG if low <= PDL - 0.25 x ATR and close > PDL and previous bar close > PDL; SHORT if high >= PDH + 0.25 x ATR and close < PDH and previous close < PDH (long wins a tie only if the short is not true). "fade" trades the OPPOSITE side of that native side. Only NY AM bars (09:30-12:00 ET) are traded, 1 position at a time, hold to the 12:00 bell or 60 min.
- Differences to the build's NY09 convention (IR_NY09_SEED_TABLE section 6, one continuous ALL-DAY row, pre-market included): the IRW bar row has NO pre-market bars (the tape has no 08:30-09:30 prints), so the ATR and "previous close" at the first NY AM bar differ if the build adds pre-market bricks, and the build must keep pre-market OUT of PDH / PDL. I could not test this variant (no pre-market prints in my tape): **reproducibility on the build's all-day row is UNVERIFIED**; the replay of the first 10 trades and a 200-brick extract would be the check (not produced yet).
- Last 10 W4 trades under the IR2 convention (ET; entry price / exit price in points): 28 Aug 11:43:04 long 29679.00 -> 29687.00 target +$155; 31 Aug 09:53:37 short 29451.00 -> 29443.00 target; 14 Sep 11:46:11 long 29483.00 -> 29471.75 bell -$230; 16 Sep 10:36:35 long 29433.50 -> 29441.50; 22 Sep 09:34:09 long 30845.25 -> 30853.25; 23 Sep 10:20:16 short 30683.75 -> 30675.75; 23 Sep 10:29:16 short 30686.25 -> 30678.25; **23 Sep 10:32:27 short 30688.00 -> 30788.00 full stop -$2,005**; 28 Sep 09:31:20 short 30702.25 -> 30694.25; 14 Oct 09:46:13 short 30614.75 -> 30606.75 (full file irv/IRV_recount_table.csv, trades in irv/trades_NYAM.pkl).
- Overlap with NY09 (daily P&L, 2023-04..2026-10, NY AM days, IR2-scorer series): correlation of W1 / W4 / W2 / W3 with NY09 is **0.00 to +0.02** (W2 IR2: -0.16 / W1 IR2 0.00-0.01); on days where either trades -0.01 to -0.06. Days both trade: 56-60 of about 385 NY09 days. Full stops never fall on the same day: NY09's one stop is 2 Mar 2026; W1 / W3 / ur_64 4/150 stop 27-28 Feb 2025, W2 7 Apr 2025, W4 11 Sep 2024, 28 Feb 2025, 23 Sep 2026. Adding W1 (4/100) to NY09 leaves the combined max DD equal to NY09's own ($2,930) and raises net by about $12-14k (IRW convention $14.1k, IR2 $12.6k). Caution: NY09 and these cells are both "small target, 100-150 pt stop" books, so a single trend day can stop several at once; the W1/W3/ur_64-4/150 stops all fall on 28 Feb 2025.

## Status and what is still running

irv/runs holds the re-run (12 of 26 bar configs). Remaining configs (rg_32, tik_600 and the finer bars) are still running (nice 10); I will update sections 1 and the table rows W2 / W3 / W5 when they finish and note the time in MORNING.md. Files: irv/IRV_recount_table.csv, IRV_delay.csv, IRV_overlap.csv, IRV_prefix.csv, IRV_concat.csv, IRV_forward_all_{24,27,30}.csv, IRV_forward_top20_{24,27,30}.csv, code/irv/*.
