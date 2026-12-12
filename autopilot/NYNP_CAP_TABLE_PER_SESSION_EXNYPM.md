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
## B. Session results by cap level: EXACT rows (v4 ladder EXGATE_R25_ladder_rows_v4_all_sessions.csv, history to 9 Dec, plain K cell; no-cap from EXGATE_K1_uncapped_ladder_rows_v1.csv). The rounded weekly x 124 cells of the first version are replaced by these csv values. No EXGATE_CAP* file has landed; the v4 ladder is the cap-level source.
| session | cap | income | worst day | biggest loss | max drawdown | days below half |
|---|---|---|---|---|---|---|
| NY AM | 8k | 1,175,817 | -23,296 | -7,999 | 109,309 | 53.9% |
| NY AM | 10k | 1,387,574 | -29,826 | -9,759 | 134,998 | 53.4% |
| NY AM | 12k | 1,757,306 | -35,755 | -12,049 | 152,274 | 53.7% |
| NY AM | 15k | 1,979,446 | -41,654 | -14,599 | 163,948 | 53.2% |
| NY AM | no cap | 2,779,029 | -59,253 | -32,847 | 187,731 | 50.9% |
| NY PM | 8k | 337,078 | -21,538 | -8,074 | 66,061 | 33.9% |
| NY PM | 10k | 359,514 | -25,716 | -9,689 | 87,662 | 34.0% |
| NY PM | 12k | 468,872 | -32,129 | -12,048 | 105,892 | 35.9% |
| NY PM | 15k | 529,955 | -38,322 | -14,534 | 134,359 | 35.0% |
| NY PM | no cap | 961,581 | -50,096 | -29,067 | 208,250 | 34.3% (207 of 605 days) |
Ratio of cap 10k to no cap: NY AM keeps 50% of income with worst day -29.8k vs -59.3k; NY PM keeps 37%, -25.7k vs -50.1k.
