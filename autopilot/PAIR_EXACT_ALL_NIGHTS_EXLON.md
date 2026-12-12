# EXACT PAIR60 OVER ALL 69 NIGHTS (EX-GATE EXGATE_PAIR60_pernight_v1.csv; his day label = start date + 1, mapped to my session key = start date; exact; times UTC and Mountain)
Armed nights (any dropped or halved entry): 31 of 69 = 45 per 100. Entries dropped per armed night 6.1, halved 2.8. Total exact delta +46490 (dropped trades +27393, halved +18421, new entries +675).
Per armed night: median +3350, 10th/90th -9421 / +11441, mean +1500. Nights where the pair COST money: 11 of 31 armed (35%); nights where the dropped trades were net winners (dropped_usd>0): 13 of 31 (42%).
WORST exact night: key 2026-11-12 -21454 (dropped 9: their result +17777). BEST: key 2026-11-08 +22078 (dropped 20: -22487). Session opens 23:00Z (16:00 MST / 17:00 MDT before 1 Nov).
FIRST 4 WEEKS (key 7 Sep-2 Oct): 3 armed nights, exact delta -9948, dropped 3.0 / halved 2.0 per night, nights costing money 2
LAST 9 WEEKS (key 5 Oct-4 Dec): 23 armed nights, exact delta +80123, dropped 6.3 / halved 3.0 per night, nights costing money 5

## DOES ANYTHING PREDICT A NIGHT WHERE THE PAIR COSTS MONEY (exact delta < 0), armed nights with a chain feature row; description only
27 armed nights with features; 8 cost money.
- stops: at or below median (4.0) 16 nights, cost 7 (44%), mean delta -2232 | above: 11 nights, cost 1 (9%), mean delta +8349
- third_hour_utc: at or below median (1.6) 14 nights, cost 5 (36%), mean delta +1366 | above: 13 nights, cost 3 (23%), mean delta +2846
- lots3: at or below median (20.0) 14 nights, cost 3 (21%), mean delta +3748 | above: 13 nights, cost 5 (38%), mean delta +281
- res3: at or below median (-22116.4) 14 nights, cost 4 (29%), mean delta +2875 | above: 13 nights, cost 4 (31%), mean delta +1221
- n_dropped: at or below median (5.0) 17 nights, cost 6 (35%), mean delta +263 | above: 10 nights, cost 2 (20%), mean delta +5166
- KO-FIB or AS-PNF in the dropped set (chain): 19 nights, cost 5 (26%), mean delta +3519 | none: 8 nights, cost 3 (38%), mean delta -1344
- correlation of exact delta with: stops 0.62, third-stop hour 0.14, lots of the first three stopped trades 0.02, their result -0.01, entries dropped 0.43; with the dropped trades net result (dropped_usd) -0.95
Note: delta = minus dropped result plus half effect plus new; so the delta is mostly the sign of the dropped trades by construction; the question is whether anything known at the third stop predicts that sign.