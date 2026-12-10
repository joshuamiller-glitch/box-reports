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
