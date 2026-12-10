# SELECTION WALK-FORWARD (W-OPS, 10 Dec 2026): does picking cells by a rule on data to month-end M make money in month M+1?

METHOD (tape level, honest limits first)
- Universe: the grid's finished pass-1 rows (real entries, 1 lot, net points after the grid cost model, x20 USD per point), weekly bins since 2023-04-02: about 3.4M cells for Asia (every bar row x trigger module x params x bracket x side). The ladder cells and the D7 books are cells of this universe; exact-engine monthly history exists only for L6M (and some prior years) of ladder cells, so exact rows are only for the winners (EX-GATE).
- Pick date = month-end from 2024-01-31 (rules a/b/c/d/e need 52-78 weeks of history, so they start 2024-03 to 2024-09); only weeks fully ended by the pick date are used. Result = the picks' weekly points in the weeks up to the next month-end (b2: next 2 weeks), N = 5 cells per session, at most one cell per trigger module (the D7 live cells count per book).
- SURVIVORSHIP LIMIT: the candidate set is everything that exists today restricted to data before the pick date (EX-FIT: bar rows were all rebuilt 17-30 Nov 2026, the trigger modules written 17-18 Nov; creation dates are not recoverable). This favours the rules (modules and parameters were designed with hindsight). Results below are therefore an UPPER bound for any rule.
- The robust rule (d) uses the grid's neighbour agreement (at least half of the neighbouring parameters / bar sizes positive over the last 26 weeks AND the 26 before) as a PROXY; EX-LON's perturbation labels are being computed (autopilot/WOPS_ROBUST_LABELS.csv).
- Months to 202610 only; 202611 / 202612 (the months no selection has seen) need corrected bars (see the final-check plan).
- Rules: a live-pick (L6M>0 and the two prior 26-week periods positive, rank L6M weekly pts over L6M ulcer); b recents (L6M>0, L3M>0, prior two 26-week periods not worse than -30% of the L6M mean; monthly refit); b2 same, refit every 2 weeks; c long-run consistency only (share of positive 13-week blocks over all history, recent size ignored, min 30 trades in 26 weeks); d robust-only; e c + d; f families (the e picks traded as a basket: the cell and its valid neighbours, equal weight); rand 5 random eligible cells; all eligible cells; D7 = the D7 live cells (module trig_live_seven on the live bar rows, plain 60/60, both sides, the (book, session) pairs traded live) summed.
- Columns: income per month, max drawdown of the weekly path across the walk, worst week, share of months positive, turnover (share of picks not in the previous pick set), in-sample L6M $/wk of the picks at the pick date, next-period $/wk, survival = next / in-sample.

### Asia (1 lot per cell, 5 cells per rule, USD, tape-level pass-1 net; x4 = multiply by 4)

| rule | window | months | income per month | max DD (weekly path) | worst week | months positive | turnover | in-sample L6M $/wk at pick | next $/wk | survival |
|---|---|---|---|---|---|---|---|---|---|---|
| a live-pick (L6M>0, 2 prior 6M profitable) | last 12 months | 13 | 955 | 39252 | -10899 | 54% | 88% | 973 | 234 | 0.24 |
| b recents (not a disaster), monthly | last 12 months | 13 | 1224 | 45717 | -9954 | 46% | 88% | 1025 | 300 | 0.29 |
| b2 recents, 2-weekly refit | last 12 months | 13 | 1928 | 36876 | -9337 | 46% | 72% | 1013 | 459 | 0.45 |
| c long-run consistency | last 12 months | 13 | -6144 | 99286 | -34574 | 54% | 78% | 1028 | -1507 | -1.47 |
| d robust-only (neighbour proxy) | last 12 months | 13 | 1769 | 31124 | -13063 | 46% | 93% | 898 | 434 | 0.48 |
| e c + d | last 12 months | 13 | -6560 | 104701 | -36352 | 54% | 78% | 1029 | -1609 | -1.56 |
| f families (e basket) | last 12 months | 13 | -4092 | 82453 | -32097 | 54% | 78% | 1029 | -1004 | -0.98 |
| random 5 eligible | last 12 months | 13 | -247 | 13854 | -5547 | 46% | - | - | - | - |
| all eligible cells (5-cell equiv.) | last 12 months | 13 | -418 | 13112 | -5238 | 38% | - | - | - | - |
| D7 live cells, plain 60/60 (tape) | last 12 months | 13 | 9313 | 40219 | -30394 | 69% | - | - | - | - |
| a live-pick (L6M>0, 2 prior 6M profitable) | all available | 26 | -1857 | 77965 | -16622 | 42% | 89% | 852 | -443 | -0.52 |
| b recents (not a disaster), monthly | all available | 32 | 649 | 45717 | -16543 | 44% | 88% | 848 | 154 | 0.18 |
| b2 recents, 2-weekly refit | all available | 31 | 1351 | 36876 | -16543 | 48% | 72% | 862 | 312 | 0.36 |
| c long-run consistency | all available | 32 | 2052 | 99286 | -34574 | 66% | 72% | 892 | 486 | 0.55 |
| d robust-only (neighbour proxy) | all available | 32 | 1635 | 31124 | -13063 | 59% | 88% | 783 | 388 | 0.50 |
| e c + d | all available | 32 | 2385 | 104701 | -36352 | 66% | 72% | 911 | 565 | 0.62 |
| f families (e basket) | all available | 32 | 2271 | 82453 | -32097 | 66% | 72% | 911 | 538 | 0.59 |
| random 5 eligible | all available | 32 | -420 | 20074 | -5547 | 47% | - | - | - | - |
| all eligible cells (5-cell equiv.) | all available | 32 | -594 | 26379 | -5238 | 34% | - | - | - | - |
| D7 live cells, plain 60/60 (tape) | all available | 32 | 6850 | 43731 | -30394 | 69% | - | - | - | - |

### London (1 lot per cell, 5 cells per rule, USD, tape-level pass-1 net; x4 = multiply by 4)

| rule | window | months | income per month | max DD (weekly path) | worst week | months positive | turnover | in-sample L6M $/wk at pick | next $/wk | survival |
|---|---|---|---|---|---|---|---|---|---|---|
| a live-pick (L6M>0, 2 prior 6M profitable) | last 12 months | 13 | 4370 | 30241 | -10619 | 77% | 87% | 911 | 1072 | 1.18 |
| b recents (not a disaster), monthly | last 12 months | 13 | 1885 | 33440 | -15023 | 54% | 92% | 886 | 462 | 0.52 |
| b2 recents, 2-weekly refit | last 12 months | 13 | -1583 | 37860 | -15992 | 46% | 68% | 893 | -426 | -0.48 |
| c long-run consistency | last 12 months | 13 | -2569 | 45621 | -29897 | 46% | 82% | 772 | -630 | -0.82 |
| d robust-only (neighbour proxy) | last 12 months | 13 | 297 | 37147 | -18174 | 46% | 88% | 856 | 73 | 0.09 |
| e c + d | last 12 months | 13 | -3964 | 69938 | -29897 | 46% | 80% | 772 | -972 | -1.26 |
| f families (e basket) | last 12 months | 13 | -2316 | 45027 | -27770 | 54% | 80% | 772 | -568 | -0.74 |
| random 5 eligible | last 12 months | 13 | -1522 | 24182 | -4086 | 38% | - | - | - | - |
| all eligible cells (5-cell equiv.) | last 12 months | 13 | -1917 | 27858 | -4023 | 23% | - | - | - | - |
| D7 live cells, plain 60/60 (tape) | last 12 months | 13 | -874 | 46404 | -24619 | 46% | - | - | - | - |
| a live-pick (L6M>0, 2 prior 6M profitable) | all available | 26 | 367 | 68352 | -21848 | 58% | 87% | 829 | 87 | 0.11 |
| b recents (not a disaster), monthly | all available | 32 | -468 | 56515 | -33961 | 44% | 92% | 844 | -111 | -0.13 |
| b2 recents, 2-weekly refit | all available | 31 | -2108 | 102450 | -33961 | 48% | 70% | 864 | -488 | -0.56 |
| c long-run consistency | all available | 32 | -2550 | 96741 | -29897 | 50% | 79% | 724 | -604 | -0.83 |
| d robust-only (neighbour proxy) | all available | 32 | -235 | 41431 | -32362 | 47% | 91% | 816 | -56 | -0.07 |
| e c + d | all available | 32 | -2514 | 110871 | -29897 | 44% | 80% | 711 | -596 | -0.84 |
| f families (e basket) | all available | 32 | -2075 | 104585 | -27770 | 50% | 80% | 711 | -492 | -0.69 |
| random 5 eligible | all available | 32 | -1771 | 56676 | -4086 | 22% | - | - | - | - |
| all eligible cells (5-cell equiv.) | all available | 32 | -2061 | 65963 | -4023 | 16% | - | - | - | - |
| D7 live cells, plain 60/60 (tape) | all available | 32 | -3075 | 111866 | -28081 | 41% | - | - | - | - |

### NYAM (1 lot per cell, 5 cells per rule, USD, tape-level pass-1 net; x4 = multiply by 4)

| rule | window | months | income per month | max DD (weekly path) | worst week | months positive | turnover | in-sample L6M $/wk at pick | next $/wk | survival |
|---|---|---|---|---|---|---|---|---|---|---|
| a live-pick (L6M>0, 2 prior 6M profitable) | last 12 months | 13 | 3951 | 38648 | -8589 | 62% | 90% | 1395 | 969 | 0.69 |
| b recents (not a disaster), monthly | last 12 months | 13 | 322 | 57502 | -17491 | 38% | 97% | 1261 | 79 | 0.06 |
| b2 recents, 2-weekly refit | last 12 months | 13 | -2172 | 81376 | -17491 | 38% | 75% | 1262 | -616 | -0.49 |
| c long-run consistency | last 12 months | 13 | -4031 | 139809 | -51521 | 38% | 78% | 1478 | -989 | -0.67 |
| d robust-only (neighbour proxy) | last 12 months | 13 | 4218 | 31034 | -14664 | 69% | 95% | 1153 | 1035 | 0.90 |
| e c + d | last 12 months | 13 | -1225 | 134355 | -46348 | 38% | 78% | 1452 | -300 | -0.21 |
| f families (e basket) | last 12 months | 13 | -547 | 105448 | -38608 | 46% | 78% | 1452 | -134 | -0.09 |
| random 5 eligible | last 12 months | 13 | -3774 | 54434 | -5840 | 31% | - | - | - | - |
| all eligible cells (5-cell equiv.) | last 12 months | 13 | -3844 | 54255 | -5684 | 23% | - | - | - | - |
| D7 live cells, plain 60/60 (tape) | last 12 months | 13 | -8034 | 144340 | -35055 | 46% | - | - | - | - |
| a live-pick (L6M>0, 2 prior 6M profitable) | all available | 26 | 2275 | 65141 | -51774 | 58% | 90% | 1479 | 543 | 0.37 |
| b recents (not a disaster), monthly | all available | 32 | 3184 | 57502 | -20189 | 47% | 93% | 1261 | 755 | 0.60 |
| b2 recents, 2-weekly refit | all available | 31 | 1914 | 81376 | -17491 | 52% | 75% | 1220 | 443 | 0.36 |
| c long-run consistency | all available | 32 | 1546 | 139809 | -51521 | 50% | 73% | 1335 | 366 | 0.27 |
| d robust-only (neighbour proxy) | all available | 32 | -692 | 97924 | -30142 | 50% | 92% | 1199 | -164 | -0.14 |
| e c + d | all available | 32 | 3147 | 134355 | -46348 | 50% | 74% | 1343 | 746 | 0.56 |
| f families (e basket) | all available | 32 | 1031 | 105448 | -43168 | 50% | 74% | 1343 | 244 | 0.18 |
| random 5 eligible | all available | 32 | -1315 | 54434 | -5840 | 50% | - | - | - | - |
| all eligible cells (5-cell equiv.) | all available | 32 | -1664 | 57670 | -5684 | 41% | - | - | - | - |
| D7 live cells, plain 60/60 (tape) | all available | 32 | 1274 | 144851 | -35055 | 56% | - | - | - | - |

### NYPM (1 lot per cell, 5 cells per rule, USD, tape-level pass-1 net; x4 = multiply by 4)

| rule | window | months | income per month | max DD (weekly path) | worst week | months positive | turnover | in-sample L6M $/wk at pick | next $/wk | survival |
|---|---|---|---|---|---|---|---|---|---|---|
| a live-pick (L6M>0, 2 prior 6M profitable) | last 12 months | 13 | -983 | 60894 | -13967 | 54% | 88% | 973 | -241 | -0.25 |
| b recents (not a disaster), monthly | last 12 months | 13 | -1537 | 41565 | -16561 | 38% | 90% | 930 | -377 | -0.41 |
| b2 recents, 2-weekly refit | last 12 months | 13 | -904 | 35908 | -16561 | 38% | 75% | 981 | -194 | -0.20 |
| c long-run consistency | last 12 months | 13 | -10940 | 142225 | -31648 | 15% | 87% | 821 | -2683 | -3.27 |
| d robust-only (neighbour proxy) | last 12 months | 13 | -924 | 43557 | -12821 | 46% | 90% | 900 | -227 | -0.25 |
| e c + d | last 12 months | 13 | -11647 | 153101 | -31648 | 8% | 88% | 744 | -2857 | -3.84 |
| f families (e basket) | last 12 months | 13 | -5395 | 84001 | -21603 | 38% | 88% | 744 | -1323 | -1.78 |
| random 5 eligible | last 12 months | 13 | -1500 | 24509 | -5326 | 31% | - | - | - | - |
| all eligible cells (5-cell equiv.) | last 12 months | 13 | -1871 | 27398 | -4954 | 23% | - | - | - | - |
| D7 live cells, plain 60/60 (tape) | last 12 months | 13 | -2744 | 43836 | -14231 | 38% | - | - | - | - |
| a live-pick (L6M>0, 2 prior 6M profitable) | all available | 26 | -1106 | 60894 | -17761 | 50% | 85% | 910 | -264 | -0.29 |
| b recents (not a disaster), monthly | all available | 32 | -1800 | 102102 | -16561 | 38% | 88% | 878 | -427 | -0.49 |
| b2 recents, 2-weekly refit | all available | 31 | -1392 | 105242 | -16561 | 45% | 73% | 917 | -322 | -0.35 |
| c long-run consistency | all available | 32 | -4504 | 156795 | -31648 | 38% | 79% | 1010 | -1068 | -1.06 |
| d robust-only (neighbour proxy) | all available | 32 | -2184 | 74849 | -18738 | 38% | 88% | 882 | -518 | -0.59 |
| e c + d | all available | 32 | -3927 | 176744 | -31648 | 34% | 79% | 987 | -931 | -0.94 |
| f families (e basket) | all available | 32 | -2180 | 104380 | -21603 | 47% | 79% | 987 | -517 | -0.52 |
| random 5 eligible | all available | 32 | -2012 | 69925 | -6525 | 25% | - | - | - | - |
| all eligible cells (5-cell equiv.) | all available | 32 | -1971 | 68991 | -5100 | 25% | - | - | - | - |
| D7 live cells, plain 60/60 (tape) | all available | 32 | -554 | 55867 | -14231 | 50% | - | - | - | - |

## Live set persistence (not a selection walk): the 22 live books, EX-FIT's chain file live_books_monthly_chain_1lot_202401_202612.csv (stored anchor, last-print close, 1 lot, after the 4.84 fee), pairs L6M at month-end -> next month, 28 pairs (Jul 2024 .. Oct 2026 -> Nov 2026; December excluded, it is 1-9 Dec only)
| session | books | pairs | in-sample set L6M $/month at pick | next-month $/month | months next>0 | worst next month | max DD (monthly path) | top-half minus rest next | mean rank corr(L6M, next) | P(next>0 given L6M>0) |
|---|---|---|---|---|---|---|---|---|---|---|
| ASIA | 7 | 28 | 13465 | 12641 | 75% | -11992 | 18654 | -1050 | -0.00 | 0.71 |
| LONDON | 6 | 28 | 13095 | 14165 | 79% | -10539 | 10539 | -3103 | -0.06 | 0.67 |
| NY_AM | 7 | 28 | 20733 | 22205 | 96% | -2924 | 2924 | -587 | 0.07 | 0.77 |
| NY_PM | 2 | 28 | 3263 | 3287 | 79% | -6013 | 6013 | -328 | -0.14 | 0.77 |
| ALL | 22 | 28 | 50556 | 52298 | 100% | +1707 | 0 | +3398 | 0.03 | 0.72 |
Read: the set as a whole has been stable month to month (never a losing month in 28; L6M predicts the next month's SET total well) but L6M carries NO information about WHICH book does best (rank correlation about 0, the top half by L6M earns the same as or less than the rest). These 22 books were built / verified on this same data (in-sample), so the stability is not evidence about the future; the month in which the set loses is exactly the month after the data the books were fitted on.
