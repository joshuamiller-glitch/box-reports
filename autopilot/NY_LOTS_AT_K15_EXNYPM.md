# EXPECTED LOTS PER NY BOOK AT K15 (cap 15,000 dollars per entry) (EX-NYPM, 12 Dec 2026)
Rule: lots = max(1, min(plan, floor(15000 / (stop x 20)))); LOW = the ER half of the capped lots (round half up, min 1); order plan -> cap -> clip (none on NY) -> NY AM opening / chop half (relay question 49: which NY AM books carry it is NOT stated in anything I hold: where a book has it, its lots are halved once more, round half up, min 1, BEFORE the ER half) -> ER half -> zone half.
| book | session | stop | plan | cap K10 -> K15 | HIGH lots K10 -> K15 | LOW lots K10 -> K15 | cap binds at K15? |
|---|---|---|---|---|---|---|---|
| NY-NODE | NY AM | 90 | 18 | 5 -> 8 | 5 -> 8 | 3 -> 4 | yes |
| NY-OFI | NY AM | 60 | 9 | 8 -> 12 | 8 -> 9 | 4 -> 5 | no |
| NY-BOLL | NY AM | 120 | 6 | 4 -> 6 | 4 -> 6 | 2 -> 3 | no |
| NY-EMA | NY AM | 80 | 6 | 6 -> 9 | 6 -> 6 | 3 -> 3 | no |
| NY-FIB | NY AM | 120 | 6 | 4 -> 6 | 4 -> 6 | 2 -> 3 | no |
| konma04 | NY AM | 60 | 3 | 8 -> 12 | 3 -> 3 | 2 -> 2 | no |
| konmc01 | NY AM | 120 | 12 | 4 -> 6 | 4 -> 6 | 2 -> 3 | yes |
| KO-NK2 | NY AM | 120 | 3 | 4 -> 6 | 3 -> 3 | 2 -> 2 | no |
| NP-DELTA | NY PM | 60 | 18 | 8 -> 12 | 8 -> 12 | 4 -> 6 | yes |
| NP-DOW | NY PM | 80 | 18 | 6 -> 9 | 6 -> 9 | 3 -> 5 | yes |
| NP-BOND | NY PM | 120 | 12 | 4 -> 6 | 4 -> 6 | 2 -> 3 | yes |
| KO-NPA04 | NY PM | 25 | 6 | 20 -> 30 | 6 -> 6 | 3 -> 3 | no |

The cap-bound books at K15: NODE (18 -> 8), konmc01 (12 -> 6), BOLL / FIB / NK2 (plan 6 / 6 / 3 vs cap 6: BOLL, FIB bind only at plan = cap), DELTA (18 -> 12), DOW (18 -> 9), BOND (12 -> 6). OFI (plan 9, cap 12), EMA (6, cap 9), konma04 (3, cap 12), NPA04 (6, cap 30) are NOT cap-bound. Changes against K10: NODE 5 -> 8, OFI 8 -> 9, BOLL 4 -> 6, EMA 6 -> 6, FIB 4 -> 6, konmc01 4 -> 6, DELTA 8 -> 12, DOW 6 -> 9, BOND 4 -> 6. LOW lots: NODE 3 -> 4, OFI 4 -> 5, BOLL 2 -> 3, FIB 2 -> 3, konmc01 2 -> 3, DELTA 4 -> 6, DOW 3 -> 5, BOND 2 -> 3.
