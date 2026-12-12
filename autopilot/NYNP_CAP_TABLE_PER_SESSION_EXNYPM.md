# NY / NP PER-SESSION CAP TABLE (EX-NYPM, 12 Dec 2026): exact where EX-GATE has it
Order in the build (relay directive 1915Z): plan -> cap max(1, min(plan, floor(cap / (stop x 20)))) -> clip (KO-FIB / AS-RSI only: none on NY / NP books) -> NY AM opening / chop half (where a book has it; which NY books carry it is not known to me) -> ER half (round half up, min 1; threshold NY AM 0.30, NY PM 0.40) -> zone half. Clip before ER half does not matter on NY / NP books (no clip). Cell lots: HIGH / LOW.

## A. Lots by cap level (HIGH / LOW traded; LOW = half of the capped HIGH, round half up)
| book | session | stop | plan HIGH | cap 8k | cap 10k | cap 12k | cap 15k |
|---|---|---|---|---|---|---|---|
| NY-NODE | NY AM | 90 | 18 | 4 / 2 | 5 / 3 | 6 / 3 | 8 / 4 |
| NY-OFI | NY AM | 60 | 9 | 6 / 3 | 8 / 4 | 9 / 5 | 9 / 5 |
| NY-BOLL | NY AM | 120 | 6 | 3 / 2 | 4 / 2 | 5 / 3 | 6 / 3 |
| NY-EMA | NY AM | 80 | 6 | 5 / 3 | 6 / 3 | 6 / 3 | 6 / 3 |
| NY-FIB | NY AM | 120 | 6 | 3 / 2 | 4 / 2 | 5 / 3 | 6 / 3 |
| konma04 | NY AM | 60 | 3 | 3 / 2 | 3 / 2 | 3 / 2 | 3 / 2 |
| konmc01 | NY AM | 120 | 12 | 3 / 2 | 4 / 2 | 5 / 3 | 6 / 3 |
| KO-NK2 | NY AM | 120 | 3 | 3 / 2 | 3 / 2 | 3 / 2 | 3 / 2 |
| NP-DELTA | NY PM | 60 | 18 | 6 / 3 | 8 / 4 | 10 / 5 | 12 / 6 |
| NP-DOW | NY PM | 80 | 18 | 5 / 3 | 6 / 3 | 7 / 4 | 9 / 5 |
| NP-BOND | NY PM | 120 | 12 | 3 / 2 | 4 / 2 | 5 / 3 | 6 / 3 |
| KO-NPA04 | NY PM | 25 | 6 | 6 / 3 | 6 / 3 | 6 / 3 | 6 / 3 |
## B. Session results by cap level (exact, v4 ladder EXGATE_R25_ladder_rows_v4_all_sessions.csv, history 124 weeks; K1 no-cap from EXGATE_K1_uncapped_ladder_rows_v1.csv)
| session | cap | income | worst day | biggest loss | max drawdown | days below half |
|---|---|---|---|---|---|---|
| NY AM | 8k | 1,175,817 | -23,296 | -7,999 | 109,309 | 54% |
| NY AM | 10k | 1,387,574 | -29,826 | -9,759 | 134,998 | 53% |
| NY AM | 12k | 1,757,306 | -35,755 | -12,049 | 152,274 | 54% |
| NY AM | 15k | 1,979,400 | -41,654 | -14,599 | 163,948 | 53% |
| NY AM | no cap | 2,779,029 | -59,253 | -32,847 | 187,731 | 51% |
| NY PM | 8k | 337,000 | -21,538 | -8,074 | 66,061 | 34% |
| NY PM | 10k | 359,514 | -25,716 | -9,689 | 87,662 | 34% |
| NY PM | 12k | 468,800 | -32,129 | -12,048 | 105,892 | 36% |
| NY PM | 15k | 529,900 | -38,322 | -14,534 | 134,359 | 35% |
| NY PM | no cap | 961,581 | -50,096 | -29,067 | 208,250 | 34% (207 of 605 days) |
(NY PM income at 8k / 12k / 15k and NY AM 15k are weekly figures x 124 from CAP_LEVEL_DECISION_TABLE_EXNYPM.md, rounded; the 10k and no-cap rows are straight from the csv.)
Ratio of cap 10k to no cap: NY AM keeps 50% of income, worst day -29.8k vs -59.3k; NY PM keeps 37%, -25.7k vs -50.1k.
