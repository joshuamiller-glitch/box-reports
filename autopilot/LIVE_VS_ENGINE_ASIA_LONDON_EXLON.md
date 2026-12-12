# LIVE vs ENGINE, ASIA / LONDON, LIVE WEEK 7-11 DEC 2026 (EX-LON, 12 Dec 2026; source EXGATE_LIVEWEEK_PERFECT_MANAGER_v3.csv: one row per live trade, points per lot (actual_pts, net of the legs), best excursion (best_points), exit word; there is NO leg-level fill file for the week in the folder, so the half and the lock are INFERRED from points per lot, not seen as fills; live lots are uncapped pre-v157)
T = engine target for the stop / half schedule (ENGINE_LOCK table: T_pts, stop right after the half). A trade that reached 0.5 T (best_points >= 0.5 T) and has lots >= 2 should show the half at 0.5 T in the engine. Per-lot result predicted: (a) half taken, then the rest stopped at the engine stop after the half: 0.25 T + 0.5 x stop_after_half; (b) NO half, full stop: -stop_pts (or the 70/30 fee-free). Observed actual_pts is compared with both.

| book | live trades | lots (min-max) | reached 0.5 T | of those exit Stop | actual_pts median (reached 0.5 T, stop exits) | (a) half + engine stop after half | (b) full stop no half | closer to (a) | closer to (b) | reached 0.5 T and exit Target | exit words (all) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| AS-FADE | 13 | 3-3 | 4 | 2 | -0.8 | +0.0 | -45.0 | 2 | 0 | 2 | {'Stop': 11, 'Target': 2} |
| AS-PNF | 5 | 9-18 | 4 | 1 | -1.5 | +0.0 | -45.0 | 1 | 0 | 0 | {'ReadsTake': 3, 'Stop': 2} |
| AS-RSI | 1 | 18-18 | 1 | 1 | +24.8 | +25.1 | -60.0 | 1 | 0 | 0 | {'Stop': 1} |
| KO-FADE | 5 | 3-8 | 2 | 0 | n/a | +30.0 | -60.0 | 0 | 0 | 2 | {'Stop': 2, 'Target': 2, 'ReadsOut': 1} |
| KO-FIB | 20 | 9-24 | 7 | 3 | -31.2 | +55.5 | -30.0 | 1 | 2 | 4 | {'Stop': 15, 'Target': 4, 'ReadsTake': 1} |
| KO-LNG03 | 6 | 4-4 | not in the engine lock table | | | | | | | | {'Stop': 6} |
| KO-RVWB | 6 | 9-18 | 2 | 1 | -2.1 | +0.0 | -60.0 | 1 | 0 | 1 | {'Stop': 3, 'Target': 1, 'ReadsOut': 1, 'NeverWorked': 1} |
| KO-V3B16 | 2 | 6-6 | 2 | 0 | n/a | +26.2 | -60.0 | 0 | 0 | 0 | {'Bell': 2} |
| KO-V3C18 | 7 | 8-8 | not in the engine lock table | | | | | | | | {'Stop': 6, 'Bell': 1} |
| KO-VW10 | 8 | 4-4 | not in the engine lock table | | | | | | | | {'Target': 4, 'Stop': 4} |
| KO-VW15 | 2 | 16-16 | not in the engine lock table | | | | | | | | {'Stop': 2} |
| LO-CRUDE | 8 | 12-24 | 0 | 0 | n/a | -15.0 | -90.0 | 0 | 0 | 0 | {'Trail': 5, 'Stop': 3} |
| LO-IMB | 4 | 1-3 | not in the engine lock table | | | | | | | | {'Stop': 4} |
| kolna03 | 3 | 8-8 | not in the engine lock table | | | | | | | | {'Stop': 2, 'Bell': 1} |
| kolnb04 | 2 | 4-4 | not in the engine lock table | | | | | | | | {'Stop': 1, 'Target': 1} |
| kolnb07 | 7 | 6-6 | not in the engine lock table | | | | | | | | {'Stop': 5, 'Target': 2} |
| kolnb09 | 6 | 3-4 | 5 | 1 | -60.7 | -5.0 | -60.0 | 0 | 1 | 4 | {'Target': 4, 'Stop': 2} |
| kolnc08 | 2 | 4-4 | not in the engine lock table | | | | | | | | {'Bell': 1, 'Stop': 1} |
| kolnh07 | 7 | 2-2 | not in the engine lock table | | | | | | | | {'Stop': 4, 'Bell': 2, 'Target': 1} |

## ER SIZER CHECK ON THE LIVE LOTS (HIGH = twice LOW; predicted HIGH when ER20 (5-min closes, last completed bar before the entry minute) >= 0.40)
Live Asia / London trades with an ER value: 72 of 114 (NQ 1-minute file ends 10 Dec 13:49 UTC, later entries have none).
Live lots per book: AS-FADE {3: 13}; AS-PNF {9: 4, 18: 1}; AS-RSI {18: 1}; KO-FADE {3: 1, 4: 3, 8: 1}; KO-FIB {9: 4, 12: 13, 24: 3}; KO-LNG03 {4: 6}; KO-RVWB {9: 4, 18: 2}; KO-V3B16 {6: 2}; KO-V3C18 {8: 7}; KO-VW10 {4: 8}; KO-VW15 {16: 2}; LO-CRUDE {12: 1, 24: 7}; LO-IMB {1: 1, 3: 3}; kolna03 {8: 3}; kolnb04 {4: 2}; kolnb07 {6: 7}; kolnb09 {3: 1, 4: 5}; kolnc08 {4: 2}; kolnh07 {2: 7}

CONFUSION (rows = live size, columns = ER20 >= 0.40) on 28 trades: live HIGH and ER high 4 | live HIGH and ER low 0 | live LOW and ER high 0 | live LOW and ER low 24. Agreement 100.0%. (Live lots were uncapped pre-v157, so HIGH = the plan HIGH size of the engine table; where the live lot is neither the LOW nor the HIGH value it is counted LOW.)
Live lots that are neither HIGH nor HIGH/2 (other sizes): 25 trades {'KO-FADE': [4, 8], 'KO-FIB': [12, 24], 'kolnb09': [4]}