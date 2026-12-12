# konmc01 SIZER MISMATCHES (EX-NYPM, 12 Dec 2026): 32-week legs, 102 trades, sizes 3 / 6 / 12, HIGH = 12, rule ER20 >= 0.30 (bar A)

lots
3     12
6     65
12    25

Lots by ER bucket (<0.2, 0.2-0.3, 0.3-0.4, >=0.4): {Interval(0.0, 0.2, closed='right'): {3: 9, 6: 40}, Interval(0.2, 0.3, closed='right'): {3: 3, 6: 19}, Interval(0.3, 0.4, closed='right'): {6: 4, 12: 10}, Interval(0.4, 1.1, closed='right'): {6: 2, 12: 15}}

| day | entry UTC | lots | ER20 | live HIGH (12) | predicted HIGH |
|---|---|---|---|---|---|
| 2024-09-03 | 2024-09-03 15:24:04 | 6 | 0.413 | False | True |
| 2024-09-04 | 2024-09-04 14:02:20 | 6 | 0.350 | False | True |
| 2025-01-27 | 2025-01-27 15:55:02 | 6 | 0.390 | False | True |
| 2026-11-13 | 2026-11-13 15:54:35 | 6 | 0.661 | False | True |
| 2026-11-17 | 2026-11-17 14:59:15 | 6 | 0.302 | False | True |
| 2026-11-20 | 2026-11-20 15:04:59 | 6 | 0.328 | False | True |

READ: konmc01 has THREE sizes (3, 6, 12): a third size state exists (6 = the mid size); the mismatches are trades at 6 lots with ER20 on either side of 0.30: with three sizes the rule is likely two thresholds (e.g. 12 when ER >= 0.40, 6 between, 3 below) or a day-level scaling: the two-step test is too coarse for konmc01.