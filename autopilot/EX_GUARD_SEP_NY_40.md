# EX_GUARD_SEP_NY: can states measured while under water separate NY-FIB full stops from deep-underwater winners? (1740Z item 4)

Population: base trades of NY-FIB on TL3_DX_NY_SBK4_K1T30 (exact, 37 months) that go >= 48 pts (0.4 R) under water: 1248 trades; of them full stops (exit Stop, net<0) 481, deep-underwater winners (net>0 and adverse excursion >= 45 pts) 469. State read at the first second the depth reaches 48 pts (positive = against the trade). AUC 0.5 = no separation; 1.0 = perfect (stops have the higher value).

| state | mean (full stops) | mean (deep winners) | AUC (stops vs winners) |
|---|---|---|---|
| mfe_before | 11.883 | 15.391 | 0.468 |
| secs_to_depth | 449.216 | 587.825 | 0.473 |
| volexp | 2.946 | 3.088 | 0.475 |
| speed300 | 25.119 | 31.180 | 0.476 |
| ha300_run | 1.426 | 1.443 | 0.481 |
| tape60 | 0.120 | 0.124 | 0.484 |
| mins_since_open | 606.139 | 605.435 | 0.515 |
| imb5 | -0.024 | -0.018 | 0.487 |
| pull60 | 1.231 | 1.239 | 0.488 |
| rty_z | 0.531 | 0.596 | 0.490 |
| own_thin | -0.114 | -0.090 | 0.491 |
| ha60_run | 3.580 | 3.648 | 0.491 |
| es_z | 0.938 | 1.041 | 0.494 |
| speed60 | 28.976 | 29.539 | 0.495 |
| tape300 | 0.040 | 0.041 | 0.497 |
| aggr_run | 2.881 | 2.919 | 0.501 |

Best pairs (logistic, 5 time-ordered folds, out-of-fold AUC): secs_to_depth + volexp 0.524; mfe_before + volexp 0.523; mfe_before + speed300 0.521; mfe_before + pull60 0.520; mfe_before + imb5 0.518; secs_to_depth + speed300 0.517
All 16 states together (logistic, out-of-fold AUC): 0.505

WALK-FORWARD cost-weighted rule (ridge on the 16 states predicting the $ saving of cutting at 48 pts vs holding to the book exit; refit every 14 days on all prior trades; test from 2024-04; 1094 test trades that reached depth):
| cut when predicted saving > | trades cut | true saving of the cuts (sum) | per cut trade | stops cut / deep winners cut | base net of those trades |
|---|---|---|---|---|---|
| $0 | 337 | -$230,555 | -$684 | 119 / 137 | -$1,108,292 |
| $500 | 109 | -$29,079 | -$267 | 39 / 39 | -$421,127 |
| $1000 | 32 | -$11,770 | -$368 | 13 / 12 | -$120,643 |
| $2000 | 5 | $12,239 | $2,448 | 3 / 1 | -$32,837 |
| $4000 | 3 | $13,948 | $4,649 | 3 / 0 | -$25,718 |
| (cut every trade at the depth: reference) | 1094 | -$485,127 | -$443 | 439 / 432 | -$3,778,584 |

Random control: 337 trades picked at random from the same test trades: saving median -$147,486, 95th percentile -$3,522; the classifier at threshold 0 saved -$230,555 (19% of the random draws are lower).