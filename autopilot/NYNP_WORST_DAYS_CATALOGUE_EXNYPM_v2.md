# NIGHTS THAT GO WRONG: 10 WORST NY AM AND 10 WORST NY PM DAYS (EX-NYPM, 12 Dec 2026)
Scope: the 32 tested weeks (the only weeks with trade-level legs); dollars = path (tape), NOT exact, at the exact-order cap-10k lots (HIGH = cap lots, LOW = half of the cap lots). Check against exact: the worst NY AM day here (23 Oct 2024) is -29,690 against the exact history worst -29,826; the exact NY PM history worst (-25,716) is outside the 32 weeks, so the NY PM list tops at -18.0k. "Uncapped" = the same trades at label (live) lots. WL05 est = the stop-to-entry saving on the five WL05 books for trades that sold the half and then ended on the Stop word below entry (path estimate; zero means no such trade).

## NY AM (day, capped total, uncapped, trades / HIGH / Stop exits, WL05 est, worst books)
| day | capped | uncapped | trades / HIGH / stops | WL05 est | worst books |
|---|---|---|---|---|---|
| 2024-10-23 | -29,690 | -59,035 | 7 / 4 / 4 | 0 | FIB -9.5k, OFI -9.5k, NODE -8.8k |
| 2026-10-01 | -20,937 | -37,810 | 10 / 6 / 10 | 0 | OFI -9.5k, NK2 -7.1k, NODE -5.2k |
| 2025-01-27 | -18,209 | -35,110 | 9 / 6 / 9 | +1.4k | OFI -9.8k, konmc01 -9.6k |
| 2026-10-13 | -16,515 | -22,495 | 8 / 6 / 7 | 0 | BOLL -4.8k, OFI -4.8k, FIB -4.8k |
| 2025-05-30 | -15,910 | -30,630 | 8 / 0 / 5 | 0 | NODE -5.3k, FIB -4.8k, OFI -4.8k |
| 2026-10-27 | -15,269 | -20,690 | 22 / 3 / 19 | 0 | BOLL -9.5k, OFI -9.4k |
| 2026-06-23 | -12,815 | -16,465 | 8 / 3 / 5 | 0 | OFI -9.4k, FIB -7.0k |
| 2026-09-25 | -12,809 | -22,930 | 22 / 13 / 20 | +5.8k | FIB -9.5k, NODE -3.7k |
| 2024-10-04 | -12,549 | -18,490 | 14 / 5 / 10 | 0 | OFI -12.0k, FIB -9.4k |
| 2026-03-04 | -12,419 | -16,720 | 13 / 3 / 8 | 0 | OFI -5.9k, NODE -5.3k, FIB -4.7k |
## NY PM
| day | capped | uncapped | trades / HIGH / stops | WL05 est | worst books |
|---|---|---|---|---|---|
| 2025-10-31 | -18,017 | -46,922 | 7 / 4 / 3 | 0 | BOND -7.9k, DOW -4.8k, DELTA -2.9k |
| 2025-05-28 | -17,917 | -45,426 | 6 / 1 / 4 | 0 | DELTA -8.1k, DOW -4.8k, BOND -3.9k |
| 2025-05-30 | -16,615 | -49,820 | 6 / 1 / 4 | 0 | DOW -14.4k, DELTA -3.5k |
| 2026-07-02 | -16,458 | -43,051 | 7 / 3 / 6 | 0 | DELTA -8.4k, BOND -5.8k |
| 2026-09-23 | -12,641 | -24,935 | 6 / 1 / 5 | +1.3k | DELTA -9.5k, NPA04 -2.9k |
| 2026-03-04 | -11,995 | -26,925 | 5 / 1 / 3 | 0 | DELTA -8.1k, DOW -2.4k |
| 2026-04-06 | -11,680 | -30,045 | 5 / 0 / 3 | 0 | DELTA -7.1k, DOW -4.8k |
| 2026-06-23 | -11,118 | -21,265 | 6 / 1 / 6 | 0 | DELTA -12.0k |
| 2026-07-13 | -10,835 | -21,615 | 5 / 1 / 5 | 0 | DELTA -11.0k |
| 2025-04-23 | -10,675 | -25,590 | 3 / 1 / 3 | 0 | DELTA -4.8k, DOW -4.5k |

READ:
1. These are stop-out days: almost all trades end on the Stop word (7 of 10 NY AM days have 5 or more stops; NY PM 3-6 of 5-7). Nothing reached the half on most: WL05 would have changed 3 of 20 days (by +1.4k, +5.8k, +1.3k). The WL05 rule does not touch a worst day.
2. The cap did the work: the capped total is 22% to 67% smaller than the uncapped day on all 20 (NY AM 22-50%, NY PM 48-67%; reduction = 1 - capped / uncapped) (NY PM: -46.9k -> -18.0k, -49.8k -> -16.6k). The sizer (LOW = half of the cap) shows on the days with HIGH 0-1 (2025-05-30 NY AM, 2025-05-28/30 NY PM): the loss is spread over LOW lots.
3. The spec pieces that could have changed a day: none of WL05, cut-half, step-in; the day-loss limit (a stop-trading rule) would have cut the late entries on 2026-10-27 (22 trades) and 2026-09-25 (22 trades); that rule is the relay's open question 39 and it flips between halves, so it is not recommended here. Typical shape: a book (OFI, FIB, DELTA) stopped 2 to 3 times in a row on a trend day, each at its own cap.
4. Repeat offenders: OFI is among the three worst books on 10 of 10 NY AM days (the single worst book on 5; negative on all 10), FIB on 6; DELTA is among the three worst books on 10 of 10 NY PM days (the single worst book on 8). Not a rule to change; it is what the weeks look like.

## CORRECTIONS (v2): (1) my "35-70%" was wrong; the reduction by day is 22%-67% (W-OPS is right; five days are below 35%: 22, 26, 26, 27, 32, all NY AM). (2) The counts: definition = a book is "in" a day when it is among the three worst books of the capped day total. By that definition OFI is in 10 of 10 NY AM days (W-OPS counted 9; my script gives 10, listing the ten days: OFI is third on 2026-09-25 at -2.4k behind FIB -9.5k and NODE -3.7k), and DELTA is in 10 of 10 NY PM days. By "the single worst book": OFI 5 of 10, DELTA 8 of 10. My v1 numbers 8 and 9 came from reading the table, whose book column lists only two books on some days; they are superseded by 10 and 10 (top-three) or 5 and 8 (worst book).


SUPERSEDED/CORRECTED NOTE (EX-NYPM 19:08Z): NY PM numbers here are path and are replaced by the exact NP K10 file: see NY_PM_MONDAY_ONE_PAGE_EXNYPM_v2.md, DAY_LOSS_LIMIT_VARIANTS_EXNYPM_v3.md, NYNP_WORST_DAYS_CATALOGUE_EXNYPM_v3.md. The NY AM first hour is 09:30-10:30 ET = 9.4 entries a day (not 6.5): NY_AM_FIRST_HOUR_BANDS_EXNYPM.md.
