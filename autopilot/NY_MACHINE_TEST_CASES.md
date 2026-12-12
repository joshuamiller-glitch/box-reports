# EX-NYPM MACHINE TEST CASES (NY), for W-OPS's week2_machine.py. Source: the public live file box-trades-public/trades_NQ.csv (NY_AM / NY_PM rows of the 12 NY books, 24 Nov - 11 Dec 2026; 179 live trades). Readings computed from the file alone by autopilot/EXNYPM_mtest.py; ALL rows with every reading: autopilot/NY_MACHINE_TEST_ROWS.csv (the machine must reproduce every row, the five below are the worked cases). Research only; dollars are the live file's gross, readings are what-if markers, NOT exact.

## Definitions the machine must use (identical to NY_SHADOW_FLAG_ONLY_UNSTOPPED.md)
- Book brackets (R stop pts / T target pts): NY-OFI 60/60, NY-FIB 120/120, NY-BOLL 120/60, NY-EMA 80/40, NY-NODE 90/30, konmc01 120/60, konma04 60/40, KO-NK2 120/40, NP-DOW 80/40, NP-DELTA 60/60, NP-BOND 120/120, KO-NPA04 25/25.
- Day = trading day with the 23:00Z reset. Session = the file's session column (NY_AM, NY_PM); the counter is per session and per day.
- Full stop = exit 'Stop' with points_per_lot <= -0.9 R. Counted at its EXIT time; a signal sees only stops whose exit time <= its entry time.
- ONLY-UNSTOPPED: n_fullstops_before = full stops so far in this session (12 NY books); stopped_books = the books of those stops; would_apply = n >= 2; would_block = would_apply AND the entering book is in stopped_books.
- GUARD event = a full stop whose best_points < T/6. guard_would_block_book = that book had a guard event earlier the same day (stands down for the session; here: the day); guard_would_block_side30 = NY_AM entry on the same side within 30 min after a guard event of any NY AM book.
- N3 (partial at T/2): fires when best_points >= T/2. Reading in dollars if the half were sold at T/2 minus 0.25 and the other half kept to the live exit: n3_usd_change = -0.5 x (pts_per_lot - (T/2 - 0.25)) x lots x 20 (+ = the partial would have made money, - = it cost). Uses the live exit as the continuation of the kept half, so it is a bound, not a path result.
- CAP reading: lots under the 10,000 flat cap = min(live lots, max(1, floor(10000 / (R x 20)))); cap_usd = gross x cap lots / live lots.

## The five cases (all verified against NY_MACHINE_TEST_ROWS.csv)
| # | Entry (UTC) | Book / side / lots | Live exit | Session full stops before; stopped books | ONLY-UNSTOPPED | GUARD | N3 | CAP 10k |
|---|---|---|---|---|---|---|---|---|
| 1 | 2026-12-10 15:11:12 | NY-NODE SHORT 9 | Stop -90.0 pts, best +12.86, gross -16,200 | 2; NY-FIB, NY-NODE | apply yes, BLOCK yes (NY-NODE already stopped): saves the -16,200 loss | book no (its earlier stop reached T/6); side-30 yes | no (best 12.86 < T/2 = 15) | 5 lots -> -9,000 |
| 2 | 2026-12-03 20:02:17 | NP-BOND LONG 1 | Stop +63.25 pts, best +84.75, gross +1,265 | 1; NP-DOW | apply no | no | fires (best 84.75 >= 60): -35 (half sold at 59.75 vs kept to 63.25) | 1 lot, unchanged |
| 3 | 2026-11-30 17:00:02 | NP-DOW SHORT 2 | Stop -80.38 pts, best +25.38, gross -3,215 | 0 | apply no | not a guard event (best >= T/6) | fires (best 25.38 >= 20): +2,003 (partial at +19.75 saves the later stop) | 2 lots, unchanged |
| 4 | 2026-11-24 19:36:02 | NP-DELTA SHORT 3 | Target +60.0 pts, gross +3,600 | 2; NP-DELTA, NP-DOW | apply yes, BLOCK yes (the 18:30 NP-DELTA stop): costs +3,600 of income (the cost side) | no | fires (best 60.0): -908 | 3 lots, unchanged |
| 5 | 2026-12-10 16:23:50 | NY-OFI SHORT 9 | Stop +33.28 pts, best +45.31, gross +5,990 | 6; NY-FIB, NY-NODE, NY-OFI | apply yes, BLOCK yes: costs +5,990 | book yes (NY-OFI 16:10 stop never reached T/6 = 10), side-30 yes | fires (best 45.31 >= 30): -318 | 8 lots -> +5,324 |

## Whole-file totals the machine must reproduce (179 live NY trades of the 12 books)
- would_apply rows: 47; would_block (only-unstopped) rows: 30; guard_would_block_book rows: 19; guard_would_block_side30 rows: 24; N3 fires: 118.
- Read the dollars of the blocked rows from NY_MACHINE_TEST_ROWS.csv (gross_usd where would_block_unstopped = True); a week-2 verdict uses the same read on the new weeks, with the 13-week path rows as the comparison.
- Caveat for the machine: the live file includes live-only books not among the 12 (NY-BLOCK, NY-VA, NP-ATR, NP-MACD ...): they are not counted as full stops here; if the live manager counts them, say so in the machine's output and show both counts.
- Net of the 30 only-unstopped blocked rows in this live sample: gross -10,295 (blocking them would have saved 10.3k over these 13 trading days; the cases above show both a saving and a cost).
