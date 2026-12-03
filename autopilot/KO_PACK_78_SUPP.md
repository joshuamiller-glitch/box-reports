# KO_PACK_78_SUPP: NMC10 supplement to KO_PACK_78 (NY AM, renko_40, prior_day_false_break_native_51317, filter B_hma_turn, bracket e_t120_s120_T0_cd5, INV): exit-key line, lots, layers and the extra dates (EX-NYPM, 2026-12-03; research only)

**Labels.** see KO_PACK_78.md for the exact labels (P0..P4 +20,750 / +24,801 / +16,527 / +9,070 / +10,108; 42 months +144,669). This supplement adds what KO_PACK_78 lacked: exit key line, lots, layers, per-day bar counts and trade lists for 30 Oct, 2-5 Nov, 6, 9, 10 Nov. Part of the NY AM R22 joint (x2): +4,587k / 33.9k / 135.5. TAPE chain numbers.
**DATA GAP (tape bar store on the research box; keep this note):** trading dates 20261102, 20261103, 20261104 have NO bars in the store and 20261105 holds only 720 bars (11:00-16:59 ET); the lists below are empty (or partial for 5 Nov) for those dates. The relay's own ticks for 30 Oct-4 Nov and 5-6 Nov cannot be reproduced here: the port is checkable trade for trade on 20261030, 20261106, 20261109 and 20261110 only; 2-4 Nov and the first half of 5 Nov need those ticks loaded into the tape store.

## BUILD SPEC
- Session: NY AM 09:30-12:00 ET (sess_id % 10 == 3, part 0), flat at 12:00 ET.
- Signal bar: CLOSED bar of the row; MARKET entry stamped t_close + 1 s (first print at/after it); one position at a time per book.
- Bracket (fixed points from the fill): cell e_t120_s120_T0_cd5; target 120 pt, stop 120 pt, NO time exit (T0), cooldown cd5; ls_mgr rr 1.0.
- Filters (all must PASS): B_hma_turn state in the TRADE direction (INV cell)
- Lots: 2 (x2) (tag MF21; lots-scaled x k at the ladder, size-neutral fills).
- Layers: NY AM layers in the exact set TL3_EXF_R22_NY_joint_SN (as built): ER sizer thr 0.3 lo 0.5 (half-up, min 1 lot); skip-after-2-losses (c_gov: skip a new entry after 2 same-side losses with no new evidence, sessions 0/1/3/4); stack loss cap 28,800 over the 8 NY AM books = 28,800 x lots / 22 in the v85 scaled form (the book lots total 29 in R22: 4+4+1+5+8+2+2+3, so the scaled value would be 38,000 if every book is counted; the exact set carries the unscaled 28,800); per-stream day caps [72,000, 21,600] sit on all eight streams in the set JSON (the lead's note says day caps only on NY-FIB and NMC01: the JSON disagrees, the relay should confirm which it builds); size-neutral fills; no DLC group on NY AM; no profit key.
- No-entry windows: none.
- Exit keys: G keep = none, arm = none ("no profit key"; plain bracket, ls_mgr rr 1.0, sess NY).

## SPEC: entry / bracket block and EVERY eligible signal on trading dates 2026-10-30, 11-02..05, 11-06, 11-09, 11-10 (code/hf/ko_spec.py; tape chain, 1 lot, IN-SAMPLE)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261102, 20261103, 20261104, 20261105, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `renko_40`, known at its `t_close` (known_ts). Eligible = NY AM (sess_id % 10 == 3) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is FLIPPED (INVERSE cell): trade side = - module side; filters, entry and bracket all use the trade side.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, NY AM x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s120_T0_cd5`: target 120 pt, stop 120 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (12:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 0 eligible NY AM signals listed (the date has 6 base signals in all sessions; the other 6 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
```
##### trading date 20261102: 0 eligible NY AM signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
```
##### trading date 20261103: 0 eligible NY AM signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
```
##### trading date 20261104: 0 eligible NY AM signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
```
##### trading date 20261105: 0 eligible NY AM signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
```
##### trading date 20261106: 4 eligible NY AM signals listed (the date has 17 base signals in all sessions; the other 13 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
2026-11-06 09:46:41 | 99571 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 09:50:47 | 99573 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 09:54:55 | 99577 | E | -1 | +1 | PASS state+1 | PASS | TAKEN
2026-11-06 10:00:05 | 99581 | E | +1 | -1 | PASS state-1 | PASS | -
```
##### trading date 20261109: 1 eligible NY AM signals listed (the date has 27 base signals in all sessions; the other 26 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
2026-11-09 09:33:08 | 99811 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
```
##### trading date 20261110: 2 eligible NY AM signals listed (the date has 12 base signals in all sessions; the other 10 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
2026-11-10 10:00:04 | 99944 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-10 10:15:25 | 99950 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
```


## #### TRADE LIST and BAR COUNTS (code/hf/pack_trades_nypm.py; cell e_t120_s120_T0_cd5, row renko_40; tape chain, 1 lot, IN-SAMPLE dates; entry / exit prices = first tape print at / after the engine fill time, points = engine gross points (entry to exit, trade direction), session 3)

| trading date | bars (all sessions) | bars in book session | base signals (all) | base signals in session | trades taken | note |
|---|---|---|---|---|---|---|
| 20261030 | 127 | 38 | 6 | 0 | 0 |  |
| 20261102 | 0 | 0 | 0 | 0 | 0 | NO BARS in the tape bar store for this date |
| 20261103 | 0 | 0 | 0 | 0 | 0 | NO BARS in the tape bar store for this date |
| 20261104 | 0 | 0 | 0 | 0 | 0 | NO BARS in the tape bar store for this date |
| 20261105 | 201 | 68 | 0 | 0 | 0 |  |
| 20261106 | 323 | 87 | 17 | 4 | 1 |  |
| 20261109 | 185 | 32 | 27 | 1 | 0 |  |
| 20261110 | 135 | 49 | 12 | 2 | 0 |  |

```
trading date | signal bar close ET | side | entry fill ET | entry px | exit fill ET | exit px | points | bar
```
trading date | signal bar close ET | side | entry fill ET | entry px | exit fill ET | exit px | points | bar
20261106 | 2026-11-06 09:54:55 | +1 | 2026-11-06 09:54:56.244 | 27338.50 | 2026-11-06 10:06:47.238 | 27218.50 | -120.54 | 99577
```

<!-- CORRECTED SCALE -->
## CORRECTED SCALE (live rule, EX-LON2 confirmed 2026-12-03): NMC10 (renko_40 classic Renko bricks)

The sections above were built on the bar store, whose daily scale table is one stats row behind the corrected (live) table; they are kept unchanged for the record. Everything below uses the corrected table (s_rng 6 Nov 2.9295, 9 Nov 3.0483, 10 Nov 3.2657; bars for 2026-11 rebuilt from the trade store with code/th_bars/build_month.py and the corrected scales; earlier months are the stored rows). Corrected sizes: NMC10 renko_40 117 / 122 / 131 ticks (29.25 / 30.50 / 32.75 pt); reversal needs 2 bricks (234 / 244 / 262 ticks). The same data gap applies: no trades in the store for 2, 3, 4 Nov and only the 16:00 UTC onwards of 5 Nov, so those dates stay empty here.

**Change check old (store scale) vs corrected scale, per trading date**

| date | old signals | new signals | same signals (time+side) | old trades | new trades | same trades (signal time + side) |
|---|---|---|---|---|---|---|
| 20261030 | 0 | 0 | 0 | 0 | 0 | 0 |
| 20261105 | 0 | 0 | 0 | 0 | 0 | 0 |
| 20261106 | 4 | 6 | 0 | 1 | 1 | 0 |
| 20261109 | 1 | 1 | 1 | 0 | 0 | 0 |
| 20261110 | 2 | 2 | 0 | 0 | 0 | 0 |

Reading: signals / trades on a date are the same only if the bar boundaries (and therefore the signal-bar closes) coincide; with a different bar size almost all bar closes move, so identical (time, side) pairs are expected to be few. The lists below are the corrected ones the port must reproduce.


## CORRECTED SPEC: every eligible signal (code/hf/ko_spec.py with the corrected bars)
#### SPEC 1732Z: entry / bracket block and every base signal on trading dates [20261030, 20261102, 20261103, 20261104, 20261105, 20261106, 20261109, 20261110] (code/hf/ko_spec.py; same tape chain as the exact-table tape numbers)
- Signal bar: a CLOSED bar of row `renko_40`, known at its `t_close` (known_ts). Eligible = NY AM (sess_id % 10 == 3) and part == 0; trading date = ET + 6 h, so td D covers 18:00 ET D-1 to 17:00 ET D.
- Side rule: the module's signal side is FLIPPED (INVERSE cell): trade side = - module side; filters, entry and bracket all use the trade side.
- Entry: MARKET order stamped t_close + 1 s, filled at the first print at/after it plus the measured adverse slip (BAR_SLIPPAGE_TABLE, 2 lots, NY AM x row family); NOT a stop/limit order. One position at a time per book; a signal is ignored while a trade is open (entry print must be after the previous exit print) and until the cooldown has passed: `cdN` = the signal bar index must be >= (index of the first bar that closes after the exit print) + N, counted in BARS OF THE ROW; every counter resets at the start of each session instance (nothing carries across sessions).
- Bracket: cell `e_t120_s120_T0_cd5`: target 120 pt, stop 120 pt FIXED points from the entry fill, time exit 0; stop = first print at/through the stop level, exit that print -/+ 1 tick; target = first print one tick THROUGH the target level, exit at the target level; session end (12:00 ET) = flat at the last print before it -/+ 1 tick; fee $4.84 per lot per round trip; 1 lot.
##### trading date 20261030: 0 eligible NY AM signals listed (the date has 6 base signals in all sessions; the other 6 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
```
##### trading date 20261102: 0 eligible NY AM signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
```
##### trading date 20261103: 0 eligible NY AM signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
```
##### trading date 20261104: 0 eligible NY AM signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
```
##### trading date 20261105: 0 eligible NY AM signals listed (the date has 0 base signals in all sessions; the other 0 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
```
##### trading date 20261106: 6 eligible NY AM signals listed (the date has 20 base signals in all sessions; the other 14 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
2026-11-06 09:46:42 | 99526 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 09:50:23 | 99527 | E | -1 | +1 | PASS state+1 | PASS | TAKEN
2026-11-06 09:50:52 | 99528 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-06 09:54:54 | 99530 | E | -1 | +1 | PASS state+1 | PASS | -
2026-11-06 10:00:51 | 99534 | E | +1 | -1 | PASS state-1 | PASS | -
2026-11-06 10:01:47 | 99535 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
```
##### trading date 20261109: 1 eligible NY AM signals listed (the date has 27 base signals in all sessions; the other 26 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
2026-11-09 09:33:08 | 99733 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
```
##### trading date 20261110: 2 eligible NY AM signals listed (the date has 10 base signals in all sessions; the other 8 are London / NY / part-1 bars and are not traded by this Asia book). PASS/BLOCK per filter = the bit the stacked run evaluates; ALL PASS with '-' in TAKEN = skipped because a position was open or the cooldown had not passed
```
time ET (bar close) | bar | E | module side | trade side | B_hma_turn (value) | ALL | TAKEN
2026-11-10 09:59:12 | 99856 | E | +1 | -1 | BLOCK state+1 | BLOCK | -
2026-11-10 10:16:00 | 99862 | E | -1 | +1 | BLOCK state-1 | BLOCK | -
```


## CORRECTED #### TRADE LIST and BAR COUNTS (code/hf/pack_trades_nypm.py; cell e_t120_s120_T0_cd5, row renko_40; tape chain, 1 lot, IN-SAMPLE dates; entry / exit prices = first tape print at / after the engine fill time, points = engine gross points (entry to exit, trade direction), session 3)

| trading date | bars (all sessions) | bars in book session | base signals (all) | base signals in session | trades taken | note |
|---|---|---|---|---|---|---|
| 20261030 | 127 | 38 | 6 | 0 | 0 |  |
| 20261102 | 0 | 0 | 0 | 0 | 0 | NO BARS in the tape bar store for this date |
| 20261103 | 0 | 0 | 0 | 0 | 0 | NO BARS in the tape bar store for this date |
| 20261104 | 0 | 0 | 0 | 0 | 0 | NO BARS in the tape bar store for this date |
| 20261105 | 171 | 62 | 0 | 0 | 0 |  |
| 20261106 | 292 | 75 | 20 | 6 | 1 |  |
| 20261109 | 167 | 31 | 27 | 1 | 0 |  |
| 20261110 | 117 | 42 | 10 | 2 | 0 |  |

```
trading date | signal bar close ET | side | entry fill ET | entry px | exit fill ET | exit px | points | bar
```
trading date | signal bar close ET | side | entry fill ET | entry px | exit fill ET | exit px | points | bar
20261106 | 2026-11-06 09:50:23 | +1 | 2026-11-06 09:50:24.980 | 27317.00 | 2026-11-06 10:11:33.340 | 27196.75 | -120.29 | 99527
```

