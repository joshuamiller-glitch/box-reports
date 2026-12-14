# NY_AM_SOFT_HALT_EXNYPM_v1: softer forms of the NY AM night halt, per-book anatomy and a book-level size cut (EX-NYPM, 14 Dec 2026 ~04:10Z). K10 DAY-LEVEL screen (the K10 step-table trades of all 8 NY AM engine books, base P&L per trade added up per entry ET date; rules use only information at the entry instant; no model; no fit except the rule parameters shown), windows pre-2026 / 2026 / 13w / 8w; luck: single-day figures; chain. Scripts nyam_soft.py, nyam_perbook.py, nyam_bookwf.py in code/ex_nypm_bundle/. Screen rule: 2026 and 13w worst night not worse, income cost at most 3 dollars per dollar of worst-night gain, 8w reported.
## 1. Soft forms of the halt (income change / worst night change, K10 base worst night 2026 -28,618, 13w -21,990, 8w -16,252)
| rule | pre-2026 income | 2026 income, worst night | 13w income, worst night | 8w income, worst night | cost per dollar of gain 2026 / 13w / 8w |
|---|---|---|---|---|---|
| later entries x 2/3 after 2 first-hour full stops (exit before 10:30 ET) | -46.0k | -22.7k, +4.1k | -11.1k, +0.9k | -12.9k, +0.6k | 5.6 / 12.2 / 20.0 |
| same, x 1/2 | -69.0k | -34.0k, +6.1k | -16.7k, +1.4k | -19.4k, +1.0k | 5.6 / 12.2 / 20.0 |
| x 2/3 after 3 first-hour full stops | +3.5k | -13.4k, +2.7k | -5.4k, +0.9k | -6.3k, +1.0k | 5.0 / 5.9 / 6.3 |
| x 1/2 after 3 first-hour full stops | +5.3k | -20.2k, +4.0k | -8.1k, +1.4k | -9.5k, +1.5k | 5.0 / 5.9 / 6.3 |
| book lock: no new entries of the same book after its own 1st full stop that night | -2.3k | -8.8k, +1.1k | -4.1k, 0 | -4.8k, -1.4k (worse) | 8.1 / - / - |
| book lock after its 2nd full stop | +1.8k | -1.6k, 0 | 0, 0 | 0, 0 | no effect |
| no same-side entry (any book) within 15 min after a full stop | -71.2k | -28.2k, +3.0k | +20.3k, +3.6k | +15.9k, -1.5k (worse) | 9.3 / income up / - |
| no same-side entry of the SAME book within 15 min after its full stop | -4.3k | +0.9k, 0 | -1.4k, 0 | -1.4k, 0 | no effect (21 entries in 2026) |
Reading: NONE passes the screen. Every size-down or lock form that lowers the worst night does it at 5 to 20 dollars of income per dollar of worst night (the 3x limit is missed), the size-down x 2/3 after 3 stops is the cheapest (5.0 to 6.3) but gains only 0.9k to 2.7k on the worst night; the book lock after the 1st stop makes the 8w worse; the same-side 15 minute rule is positive over 13w and 8w income but loses 71k before 2026 and 28k over 2026 and makes the 8w worst night worse. The first-hour full stops predict the bad night but the entries after them are not worse than usual (earlier page), so cutting those entries costs about what it gives. No flag files for these forms.
## 2. Per-book anatomy, 2026 (K10, entry ET date; first hour = entry before 10:30 ET)
| book | trades | full-stop rate | first-hour trades | first-hour full-stop rate | first-hour USD | all USD | USD lost on the 10 worst nights | full stops on the 10 worst nights |
|---|---|---|---|---|---|---|---|---|
| NY-OFI | 526 | 21.7% | 324 | 22.8% | -41.9k | -107.0k | -68.7k | 9 |
| NY-EMA | 268 | 10.4% | 183 | 12.0% | +16.5k | +43.1k | -32.7k | 4 |
| NY-FIB | 827 | 18.4% | 663 | 19.3% | +235.2k | +192.8k | -23.7k | 9 |
| NY-NODE | 1,004 | 8.8% | 769 | 9.4% | +132.6k | +152.8k | -23.3k | 6 |
| NY-BOLL | 241 | 6.2% | 134 | 8.2% | +61.7k | +102.7k | -22.0k | 3 |
| konma04 | 486 | 13.2% | 289 | 14.2% | +13.3k | +18.6k | -12.8k | 8 |
| konmc01 | 180 | 7.8% | 142 | 9.2% | +34.6k | +57.4k | -8.4k | 1 |
| KO-NK2 | 184 | 4.3% | 184 | 4.3% | +74.4k | +74.4k | +0.3k | 1 |
The ten worst K10 nights of 2026 lose -191.2k in total; NY-OFI alone carries -68.7k of it (36 percent) and a full stop of NY-OFI occurs on 9 of the 10 nights. NY-OFI is the only engine book that lost money over 2026 (-107.0k, 8 of 11 months negative or flat: Jan +24.2k, Feb -54.6k, Mar -13.7k, Apr +8.6k, May -0.3k, Jun -7.3k, Jul -0.4k, Aug -34.9k, Sep -12.8k, Oct -9.2k, Nov -6.8k), after +136.9k in 2024 and +178.6k in 2025 at the same full-stop rate (19 to 22 percent): the 2026 change is in the winners, not in the stops. By entry time in 2026 OFI loses mostly at the open (09:30-10:00 ET: 207 trades, -63.2k) and 11:00-11:30 (-51.3k).
## 3. Book-level size cut (day-level screen, all day, 2026 windows)
| book cut | 2026 income, worst night | 13w | 8w |
|---|---|---|---|
| NY-OFI x 1/2 | +53.5k, -28.6k -> -24.3k (+4.3k) | +13.6k, -22.0k -> -17.2k (+4.8k) | +10.1k, -16.3k -> -11.5k (+4.7k) |
| NY-OFI off | +107.0k, +8.6k | +27.2k, +9.4k | +20.3k, +6.1k |
| NY-FIB x 1/2 | -96.4k, +4.8k | +8.4k, +1.1k | -1.3k, -0.1k |
| NY-NODE x 1/2 | -76.4k, +2.7k | -19.2k, +2.6k | -8.8k, -0.1k |
| NY-BOLL, konma04, KO-NK2, NY-EMA x 1/2 | income down in 2026 (-9k to -51k), worst night mixed | | |
Only NY-OFI passes the day-level screen in all three windows: both income and worst night improve in 2026, 13w and 8w. BUT it was picked on 2026 itself, and the walk-forward form of the rule (halve or stop any book whose trailing 60 / 90 / 120 calendar days are negative, using earlier trades only) fails: income -58k / -63k / -37k over 2026 at x 1/2 and -179k / -141k / -107k before 2026, worst night +1.7k to +6.0k in 2026; only the last windows are positive. A book that is the best one in 2024 and 2025 is not safe to halve on one bad year. File NY_CHALLENGER_FLAGS_NYAM_book_OFI_half_size_2026_EXNYPM_v1.csv (the 526 NY-OFI entries of 2026 at half size, an entry-sizing list) is with EX-GATE for an exact K15 read, labelled in-sample; it is a lead for the relay (what the live panel runs on OFI), not a candidate.
## 4. Which books the live panel runs (live log, NY AM, 191 trades, 2026-11-23 .. 12-11)
Engine books also live: NY-FIB 48 trades, NY-NODE 47, konma04 19, NY-OFI 10 (-15.0k), NY-BOLL 7, KO-NK2 4, NY-EMA 4, konmc01 4. Live-only books (no engine cell): NY-BLOCK 15, NY-VA 6, konma06 6 (-66.7k), konmd03 4 (-24.8k), NY-RSI 5, KO-NFA 3, NY-VWAP 2 (-12.2k), NY-AVWAP 2, KO-NMU10 2, NY-OPEN 1, NY-RETEST 1, NY-YEN 1. So the live OFI exposure in the log window is 10 trades (the engine's OFI entries stop on 11-13; EX-GATE's check); the 2026 K10 OFI loss is mostly before the live log window.
## 5. Summary
Soft halts do not pass: they cost 5 to 20 dollars of income per dollar of worst night. The book anatomy finds one book, NY-OFI, behind 36 percent of the worst-night losses and all of the 2026 book-level loss, but that is a 2026-only reversal of a book that earned 315k in 2024-2025; a walk-forward rule does not reproduce it; treat as a lead for what the live panel runs on OFI, not as a rule.
