# LIVE SIZER CHECK, LAST WEEK (EX-NYPM, 12 Dec 2026): ER20 (5-minute NQ bars labelled by open, last bar completed at or before the entry minute) vs the live lots of the NY / NP books with a known sizer threshold (NODE / OFI / BOLL / konmc01 0.30; DELTA / DOW 0.40); live lots from EXGATE_LIVEWEEK_PERFECT_MANAGER_v3.csv (the live fills); HIGH = the 32-week HIGH size of the book, LOW = half

| book | live trades | HIGH size | HIGH predicted & live HIGH | predicted HIGH, live lower | predicted LOW, live HIGH | predicted LOW & live lower | lots seen live |
|---|---|---|---|---|---|---|---|
| NP-DELTA | 11 | 18 | 1 | 0 | 0 | 10 | [3, 5, 6, 9, 18] |
| NP-DOW | 7 | 18 | 0 | 1 | 0 | 6 | [6, 9, 12] |
| NY-BOLL | 4 | 6 | 0 | 0 | 0 | 4 | [3] |
| NY-NODE | 36 | 18 | 3 | 0 | 2 | 31 | [5, 9, 18] |
| NY-OFI | 5 | 9 | 1 | 0 | 1 | 3 | [5, 9] |
| konmc01 | 3 | 12 | 0 | 1 | 0 | 2 | [6, 8] |

Mismatch detail (predicted HIGH but live lots below HIGH, or predicted LOW but live HIGH):
| day | book | entry UTC | lots | ER20 | predicted |
|---|---|---|---|---|---|
| 2026-12-09 | konmc01 | 2026-12-09 15:43:42 | 8 | 0.33 | HIGH |
| 2026-12-09 | NP-DOW | 2026-12-09 19:30:03 | 12 | 0.45 | HIGH |
| 2026-12-11 | NY-OFI | 2026-12-11 16:32:02 | 9 | 0.00 | LOW |
| 2026-12-11 | NY-NODE | 2026-12-11 16:35:01 | 18 | 0.00 | LOW |
| 2026-12-11 | NY-NODE | 2026-12-11 16:50:10 | 18 | 0.00 | LOW |

Live lots below the LOW size or off the two-step ladder (3, 5, 6 on DELTA; 6, 12 on DOW) are the pair half / clip / day-level scaling acting on top of the plan size (not tested here).

LIVE +50% THEN FULL STOP (live column full_stop_after_50 of the 252 fills): 12 trades of 136 that reached 50% of target; NY-NODE: 1 of 30.