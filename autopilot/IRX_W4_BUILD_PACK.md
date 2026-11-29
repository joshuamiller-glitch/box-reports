# IRX_W4_BUILD_PACK (W-PLAN-AS, relay order 1226Z item 2, 29 Nov 2026; research only). W4 = IRW wave NY AM "uni-renko 64 prior-day-level reject FADE, market entry, 8/100"

**BANNER: every engine net in this page is an UPPER BOUND (entry-timing bias of the event replay, IRX_ENGINE_VS_TAPE.md); causal +1 s re-run = IRX_Z* / IRZ_* sets, results in IR_CAUSAL_RERUN.md.**

**ANSWER FIRST (exact engine decides): W4 does NOT hold on the exact engine; ship it, if at all, as a LEAD, not as a second NY AM book next to NY09.** Exact engine, alone, 2 lots, run-merged prints, 42 months, 8 / 100, hold to the bell: 245 trades, net +19,932, weekly max DD -10,101, **11 full stops (4.5 per 100)**, win 91.8%. EARLIER 2023-04..2025-09: 141 trades, net +18,812, DD -5,059, 4 full stops. **FORWARD 2025-10..2026-10: 104 trades, net +1,120, DD -10,101, 7 full stops (6.7 per 100), worst trade -4,017; 7 of 12 months positive, 5 negative.** The tick-tape result in IRV_WAVE_VALIDATION.md (12.9 / 12.8, 236 trades, $25.9k, one to three full stops) does not reproduce: the same trades are targets on the tape and stops on the exact engine in 8 cases (section 6). Labels: EXACT ENGINE = L2 exact engine rows `TL3_DX_NY_IRX_W4B_A` (hold to the bell) and `TL3_DX_NY_IRX_W4M_A` (60 min); TICK TAPE = IRV / IRW numbers; the bracket 8 / 100 and the cell were picked from 5.8M tests (in-sample); forward split by entry date as in IR_NY09_FORWARD.md.

## 1. Bars: exact rule (code `ir2/IR2_core.renko_bars`, called with B = 64 ticks, R = 64, O = 0; prints from `ir2/IR2_loadtape.py`)
- **Print feed:** NQ trade prints (action T) of the front outright (the contract with the most prints per UTC day), price in ticks of 0.25, size, aggressor side (B +1, A -1, other 0). **Run-merge (D8 print rule):** consecutive prints with the same price, the same side and the same session segment merge into one print (sizes add, the FIRST print's time is kept). Merging never crosses a segment change.
- **Segments (trading date rolls at 18:00 ET; Asia belongs to the NEXT calendar date):** code 1 Asia 18:00:00-02:00:00 ET, code 2 London 02:00:00-08:30:00, code 3 NY AM 09:30:00-12:00:00, code 4 NY PM 12:00:00-16:00:00. **08:30-09:30 (pre-market) and 16:00-18:00 are DROPPED: no prints, no bars.** (Different from the NY09 row, whose session code 2 is pre-market and which has no Asia: keep the two bar rows separate in the build.)
- **Uni-renko 64 = 16 point bricks, both directions:** at the first print of each segment `started` is false: the brick base `bo = bc =` that print, direction d = 0. For each merged print p: d = 0: p >= bo + 64 ticks closes an UP brick (open bo, close bo + 64, d = 1); p <= bo - 64 closes a DOWN brick (d = -1). d = +1: p >= bc + 64 -> another up brick (open = previous close); p <= bc - 64 -> a DOWN brick (open = bc, close = bc - 64, d = -1: a reversal needs the same 64 ticks, no offset). Symmetric for d = -1. A gap closes several bricks at the same print (a `while` loop). **The row RESTARTS at every segment start** (the first print of the segment opens a fresh base; nothing carried; the unfinished last brick of a segment is simply not emitted).
- **Bar fields (`ir4/IR4T_run.bars_df`):** o = brick open x 0.25, c = brick close x 0.25 (points, always multiples of 16 pt from the segment base), h / l = the highest / lowest merged print between the previous brick's completing print + 1 (for the first brick: the segment's first print) and this brick's completing print, widened to include o and c (a brick completed by the same print as the previous one has h = max(o, c), l = min(o, c)); v = sum of sizes, dlt = signed sum; t_close = time of the completing merged print (first record time of the run); spb = seconds since the previous brick close (first brick of a segment = median of the month).
- **Bars in the row:** about 3,300 to 9,000 per month (13,703 in 16-27 Nov 2026 = 1,370 per week).

## 2. Trigger: exact rule (`th_grid/trig_structure_level`, variant `pd_reject`, parameter `buf = 0.25` = the second entry of its grid)
Evaluated on every bar of the continuous row (all four segments, in time order):
1. **ATR = Wilder 14 on the bars:** TR_0 = h - l; TR_i = max(h - l, |h - c_{i-1}|, |l - c_{i-1}|) with c_{i-1} the previous bar of the row (also across a segment change); ATR_0 = TR_0; ATR_i = (ATR_{i-1} x 13 + TR_i) / 14. No SMA seed. It runs over the whole row (Asia, London, NY AM, NY PM bars all feed it; there are no pre-market bars).
2. **Levels:** PDH / PDL = highest h / lowest l of the PREVIOUS trading date (the previous distinct date in the row; date = segment code of the bar: Asia of date D starts 18:00 ET of D-1) over bars of codes 2, 3, 4 only (**London + NY AM + NY PM; Asia bars of that date are NOT in the level**; no pre-market exists). Levels are fixed for the whole new date (including its Asia bars).
3. **Native signal on bar b:** LONG if l <= PDL - 0.25 x ATR and c > PDL and c_{b-1} > PDL; SHORT if h >= PDH + 0.25 x ATR and c < PDH and c_{b-1} < PDH. If both are true the long wins. **FADE = trade the opposite side of the native side** (native LONG -> go SHORT, native SHORT -> go LONG).
4. **What is traded:** only signals on NY AM bars (code 3, bar closes 09:30-12:00 ET), one position at a time (a signal while a trade is open is skipped), exit on target / stop / the 12:00 bell (or 60 minutes after the signal, whichever is earlier, for the M60 version). **Order: MARKET at the signal (the completing print of the brick) -> exact engine: next-second open +1 tick adverse; target 8 pt (counted when a print trades through by one tick), stop 100 pt, 2 lots.**
- Note the signal fires repeatedly while price sits beyond the level on consecutive bricks (the same native side on several bars; the engine takes the first free one).

## 3. 200 bars and 10 trades as vectors
- `IRX_W4_BARS200.md`: the 200 bars (rows of the continuous row) ending at the signal bar of the last of the 10 trades.
- `IRX_W4_TRADES10.md`: the last 10 exact-engine W4 trades through 2026-10 (signal, bar index, module native side, engine side, entry, exit, net). Engine prices are the engine's continuous contract (they differ from the tape prices by the roll offset before a roll: 14 Sep 2026 entry 29186 vs close 29482).
- `IRX_W4_SEEDBARS200.md`: the last 200 bars of Fri 27 Nov 2026 from my mbp-10 extract (same rules, row started 16 Nov).

## 4. Seed state needed on Monday 30 Nov (computed from the mbp-10 prints of 16-27 Nov; ATR seeded 16 Nov: the 14-bar Wilder memory makes the start-up error below 1e-6 after thousands of bars)
- **Last bar of Fri 27 Nov (NY PM, closes 12:29:56 ET): c = 26,622.50, ATR = 21.933142870692567 pt.** (Fri 27 Nov is an early close: NY PM has 19 bricks, last print before 13:00.) The ATR carries into the Sun 18:00 ET Asia segment of date 20261130: the first Asia brick uses c_{b-1} = 26,622.50 (previous bar) in its TR.
- **Levels for date 20261130 (Sun 18:00 ET .. Mon 16:00): PDH = 26,864.25, PDL = 26,208.50** = highest h / lowest l of the bars of trade date 20261127 over London + NY AM + NY PM (510 bars: London high 26,864.25 (129 bars), NY AM low 26,208.50 (362 bars), NY PM 19 bars; Asia of 20261127 (Thu evening, 165 bars, range 26,219.00-26,868.75) excluded as required).
- Nothing else is carried (no brick state, segments restart). Signals of the days before (NY AM, native side, fade side): 17 Nov 09:50:58 / 09:53:25 / 09:55:20 / 10:04:27 native LONG (fade SHORT), 19 Nov 10:22:29 / 10:25:03 / 11:41:20 native SHORT (fade LONG), 27 Nov 09:45:53 / 09:53:35 / 09:56:03 native SHORT (fade LONG): use them to compare with the build's log. These are signals, not trades (one position at a time).
- The build's feed must be a trades feed with aggressor side; no L2.

## 5. Exact-engine rows (alone, 2 lots, 42 months, run-merged prints, 8 / 100, engine fee basis, weekly DD)
| window | exit | trades | net $ | weekly max DD $ | full stops (per 100) | worst day $ | worst trade $ | win % | positive / negative months |
|---|---|---|---|---|---|---|---|---|---|
| EARLIER 2023-04..2025-09 | bell | 141 | 18,812 | -5,059 | 4 (2.84) | -3,937 | -4,007 | 92.2 | 22 / 6 |
| FORWARD 2025-10..2026-10 | bell | 104 | 1,120 | -10,101 | 7 (6.73) | -3,967 | -4,017 | 91.3 | 7 / 5 |
| ALL | bell | 245 | 19,932 | -10,101 | 11 (4.49) | -3,967 | -4,017 | 91.8 | 29 / 11 |
| ALL | 60 min | 245 | 20,462 | -10,101 | 11 (4.49) | -3,967 | -4,017 | 91.8 | 29 / 11 |
Exit mix (bell): 225 Target, 11 Stop, 9 UWTime. For contrast NY09 on the same basis: ALL 644 trades, net 38,945, DD -9,057, 6 full stops; FORWARD net 11,997, DD -5,805 (IR_NY09_FORWARD.md). W4's full-stop rate (4.5 per 100) is about 5x NY09's (0.93 per 100) and its forward net is one tenth of NY09's.
### Monthly series (exact, bell, $)
| month | trades | net | full stops |
|---|---|---|---|
| 2023-04 | 4 | -569 | 0 |
| 2023-05 | 8 | +1941 | 0 |
| 2023-06 | 4 | +1271 | 0 |
| 2023-07 | 4 | -339 | 0 |
| 2023-08 | 3 | +953 | 0 |
| 2023-09 | 3 | +948 | 0 |
| 2023-10 | 4 | -859 | 0 |
| 2023-11 | 4 | +1266 | 0 |
| 2023-12 | 2 | +635 | 0 |
| 2024-01 | 3 | +953 | 0 |
| 2024-02 | 3 | +953 | 0 |
| 2024-03 | 3 | +953 | 0 |
| 2024-04 | 2 | +635 | 0 |
| 2024-06 | 4 | +1276 | 0 |
| 2024-07 | 6 | +1901 | 0 |
| 2024-08 | 7 | +2223 | 0 |
| 2024-09 | 17 | +250 | 1 |
| 2024-10 | 3 | +953 | 0 |
| 2024-11 | 1 | +313 | 0 |
| 2024-12 | 2 | +645 | 0 |
| 2025-01 | 1 | +318 | 0 |
| 2025-02 | 8 | -1534 | 1 |
| 2025-03 | 12 | -458 | 1 |
| 2025-04 | 10 | -839 | 1 |
| 2025-05 | 8 | +1781 | 0 |
| 2025-06 | 4 | +1266 | 0 |
| 2025-07 | 2 | +635 | 0 |
| 2025-08 | 9 | +1344 | 0 |
| 2025-10 | 1 | +323 | 0 |
| 2025-12 | 9 | -1466 | 1 |
| 2026-01 | 12 | +3832 | 0 |
| 2026-02 | 13 | -181 | 1 |
| 2026-03 | 7 | -7712 | 2 |
| 2026-04 | 3 | +963 | 0 |
| 2026-05 | 5 | +1588 | 0 |
| 2026-06 | 19 | +6085 | 0 |
| 2026-07 | 15 | +420 | 1 |
| 2026-08 | 12 | -423 | 1 |
| 2026-09 | 7 | -2622 | 1 |
| 2026-10 | 1 | +313 | 0 |

## 6. Why the exact engine and the tick tape disagree (checked, not guessed: 8 of the 11 exact full stops are trades the tick tape scored as TARGET)
Tick tape (IRV, 150 ms, V0): 236 trades, 3 stops (11 Sep 2024, 28 Feb 2025, 23 Sep 2026). Exact engine: 245 trades, 11 stops: those 3 plus 11 Mar 2025, 7 Apr 2025, 1 Dec 2025, 20 Feb 2026, 10 Mar 2026, 31 Mar 2026, 14 Jul 2026 (09:30:02), 28 Aug 2026. For each of the 8 the tape has a trade at the same second that ends in a Target. Worked check, 11 Mar 2025 (short, signal 10:43:19 ET): the price spikes +11 pt inside the signal second; a fill 150 ms after the completing print is near 19,290 (the tape trade), so its target (about 19,282) is traded later (low of the hour 19,281.0); the exact engine fills at 19,287.5, its target 19,279.5 is never touched (low of the hour 19,281.0, 1.5 pt short), and the 100 pt stop (19,387.5) is hit at 10:53:00. **The result of a fade with an 8 pt target and a 100 pt stop depends on 1 to 3 points of entry price and on whether the day's low gets within a point of the target: a fill-model sensitivity, not a signal difference (the signals are the same).** NY09 shows the same pattern (6 exact stops vs 1 tick-tape). Which engine is closer to live depends on the order arrival time after the completing print (tape 150 ms vs engine next second +1 tick): not testable here; both are labelled.

## 7. Overlap with NY09 (exact engine rows, daily P&L, entry date, 2023-04..2026-10)
- Correlation of daily P&L: 0.007 over all days (0.063 on the 69 days both trade).
- **Full stops never fall on the same day:** NY09 stop days 2023-08-04, 2024-07-11, 2024-08-05, 2024-11-21, 2025-10-01, 2026-02-03; W4 stop days 2024-09-11, 2025-02-28, 2025-03-11, 2025-04-07, 2025-12-01, 2026-02-20, 2026-03-10, 2026-03-31, 2026-07-14, 2026-08-28, 2026-09-23 (none shared; nearest pair 2026-02-03 vs 2026-02-20).
- **NY09 + W4 together (exact, 2 lots each):** ALL 889 trades, net 58,877, weekly max DD -8,384 (NY09 alone -9,057), 17 full stops; EARLIER net 45,760, DD -8,384, 8 stops; **FORWARD net 13,117, DD -8,012 (NY09 alone forward -5,805), 9 full stops, 6 positive / 6 negative months, worst day -5,835**. W4 adds +20k over 42 months but forward adds only +1.1k and takes forward DD from -5.8k to -8.0k. On a one-way trend day two uncorrelated books can still stop together (the exact-engine history has no such day).

## 8. Verdict and what the build needs
1. **Not a second NY AM book on the exact-engine evidence:** forward +1.1k with DD -10.1k, 7 full stops in 13 months. Keep it as a LEAD (shadow) only; the 12.9 / 12.8 income / DD figure is a tick-tape number and is contradicted by the exact rows.
2. If the relay still builds it in shadow: the bar row needs Asia + London + NY AM + NY PM bricks (no pre-market), prices from the run-merged trade feed, seed = section 4.
3. Rows still to read when scored: none pending for W4 (both exits are done).
