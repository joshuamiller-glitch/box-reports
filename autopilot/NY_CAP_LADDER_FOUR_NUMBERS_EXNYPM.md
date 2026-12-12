# CAP LADDER PER SCOPE, THE FOUR NUMBERS (EX-NYPM from EX-GATE R25_ladder_rows.csv, exact engine, 22 books with keys + manager items; NY = NY AM books, NP = NY PM books; $ thousands)
COLUMN STATUS: worst day, largest loss and days below half the day's peak are in the file; TRADES FROM +50% OF TARGET TO FULL STOP is NOT a column of R25_ladder_rows.csv (columns: variant, win, scope, n, max_dd_k, largest_loss_k, full_stop_k, giveback_k, days_below_half, worst_day_k, longest_run_k, income_k, mean_lots): the +50%-to-full-stop count exists only in the overlay rows (plus50_full_stop) and needs an EX-GATE re-run of the cap cells.

## HISTORY
| scope | cap | worst day | largest loss | days below half | income | trades (n) |
|---|---|---|---|---|---|---|
| NY | 8k | -28.7 | -8.0 | 60% | 1377.1 | 6892 |
| NY | 10k | -32.9 | -9.8 | 60% | 1635.0 | 6892 |
| NY | 12k | -38.9 | -12.0 | 59% | 2045.7 | 6892 |
| NY | 15k | -44.0 | -14.6 | 58% | 2331.3 | 6892 |
| NP | 8k | -26.8 | -8.0 | 48% | 562.3 | 2957 |
| NP | 10k | -31.6 | -9.7 | 50% | 599.5 | 2958 |
| NP | 12k | -39.6 | -12.1 | 48% | 751.9 | 2952 |
| NP | 15k | -47.6 | -14.5 | 49% | 858.6 | 2947 |

## LAST 3 MONTHS
| scope | cap | worst day | largest loss | days below half | income | trades (n) |
|---|---|---|---|---|---|---|
| NY | 8k | -18.9 | -7.8 | 62% | 56.0 | 683 |
| NY | 10k | -21.6 | -9.6 | 61% | 39.1 | 683 |
| NY | 12k | -25.5 | -12.0 | 61% | 61.0 | 683 |
| NY | 15k | -29.0 | -14.4 | 60% | 57.7 | 683 |
| NP | 8k | -10.4 | -8.0 | 49% | 145.9 | 265 |
| NP | 10k | -12.8 | -9.6 | 49% | 176.9 | 265 |
| NP | 12k | -15.5 | -12.0 | 49% | 233.7 | 265 |
| NP | 15k | -17.5 | -14.5 | 49% | 268.3 | 265 |

## LAST 6 WEEKS
| scope | cap | worst day | largest loss | days below half | income | trades (n) |
|---|---|---|---|---|---|---|
| NY | 8k | -8.1 | -7.2 | 41% | 48.0 | 253 |
| NY | 10k | -8.9 | -9.6 | 41% | 52.0 | 253 |
| NY | 12k | -11.1 | -12.0 | 46% | 63.9 | 253 |
| NY | 15k | -13.3 | -14.4 | 43% | 71.0 | 253 |
| NP | 8k | -8.1 | -7.2 | 56% | 34.0 | 71 |
| NP | 10k | -9.8 | -9.6 | 56% | 46.9 | 71 |
| NP | 12k | -11.6 | -12.0 | 56% | 60.4 | 71 |
| NP | 15k | -13.3 | -14.5 | 56% | 72.9 | 71 |

## PLUS50 COLUMN (EXGATE_R25_ladder_rows_v2_plus50.csv, 17:52Z): trades from +50% of target to a full stop = 0 on NY and NP at 8 / 10 / 12 / 15k in all three windows (history, 13 weeks, 6 weeks); strict full stops: NY 912 / 106 / 44 and NP 331 / 41 / 19 (history / 13 weeks / 6 weeks) at every cap level (the cap changes size, not the count). NOTE: the v2 file's other columns differ from R25_ladder_rows.csv for the same cap (NY history 8k income 1,176k vs 1,377k; worst day -23.3k vs -28.7k; NY 10k 1,388k vs 1,635k, worst day -29.8k vs -32.9k; NP 10k 360k vs 600k, worst day -25.7k vs -31.6k): a different cell definition (ask EX-GATE which one is canonical); the four numbers in this page come from R25_ladder_rows.csv.
