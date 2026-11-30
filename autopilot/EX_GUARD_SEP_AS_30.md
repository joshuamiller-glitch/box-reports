# EX_GUARD_SEP_AS: can states measured while under water separate AS-NR7 full stops from deep-underwater winners? (1740Z item 4)

Population: base trades of AS-NR7 on TL3_DX_AS_LATE_off (exact, 42 months) that go >= 12 pts (0.3 R) under water: 1381 trades; of them full stops (exit Stop, net<0) 680, deep-underwater winners (net>0 and adverse excursion >= 15 pts) 418. State read at the first second the depth reaches 12 pts (positive = against the trade). AUC 0.5 = no separation; 1.0 = perfect (stops have the higher value).

| state | mean (full stops) | mean (deep winners) | AUC (stops vs winners) |
|---|---|---|---|
| aggr_run | 1.674 | 1.500 | 0.544 |
| secs_to_depth | 1403.572 | 1663.359 | 0.469 |
| pull60 | 1.291 | 1.346 | 0.471 |
| speed60 | 8.476 | 8.076 | 0.525 |
| es_z | 0.795 | 0.854 | 0.478 |
| ha300_run | 1.849 | 1.943 | 0.478 |
| volexp | 2.339 | 2.387 | 0.485 |
| ha60_run | 3.643 | 3.713 | 0.486 |
| mfe_before | 8.397 | 8.755 | 0.488 |
| tape300 | 0.128 | 0.132 | 0.489 |
| own_thin | -0.219 | -0.200 | 0.490 |
| rty_z | 0.664 | 0.705 | 0.492 |
| speed300 | 7.508 | 7.469 | 0.508 |
| mins_since_open | 1128.029 | 1112.545 | 0.493 |
| imb5 | -0.075 | -0.077 | 0.506 |
| tape60 | 0.334 | 0.338 | 0.496 |

Best pairs (logistic, 5 time-ordered folds, out-of-fold AUC): aggr_run + secs_to_depth 0.551; aggr_run + pull60 0.540; aggr_run + volexp 0.538; secs_to_depth + pull60 0.535; aggr_run + ha300_run 0.533; aggr_run + mfe_before 0.531
All 16 states together (logistic, out-of-fold AUC): 0.516

WALK-FORWARD cost-weighted rule (ridge on the 16 states predicting the $ saving of cutting at 12 pts vs holding to the book exit; refit every 14 days on all prior trades; test from 2024-04; 1198 test trades that reached depth):
| cut when predicted saving > | trades cut | true saving of the cuts (sum) | per cut trade | stops cut / deep winners cut | base net of those trades |
|---|---|---|---|---|---|
| $0 | 158 | -$80,325 | -$508 | 66 / 48 | -$54,008 |
| $500 | 16 | -$1,587 | -$99 | 7 / 3 | -$11,977 |
| $1000 | 4 | $1,858 | $465 | 2 / 0 | -$4,988 |
| $2000 | 0 | $0 | - | 0 / 0 | $0 |
| $4000 | 0 | $0 | - | 0 / 0 | $0 |
| (cut every trade at the depth: reference) | 1198 | -$371,906 | -$310 | 626 / 368 | -$637,806 |

Random control: 158 trades picked at random from the same test trades: saving median -$47,245, 95th percentile $7,380; the classifier at threshold 0 saved -$80,325 (17% of the random draws are lower).