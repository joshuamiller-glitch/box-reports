# EX_GUARD_SEP_NY: can states measured while under water separate NY-FIB full stops from deep-underwater winners? (1740Z item 4)

Population: base trades of NY-FIB on TL3_DX_NY_SBK4_K1T30 (exact, 37 months) that go >= 24 pts (0.2 R) under water: 1929 trades; of them full stops (exit Stop, net<0) 481, deep-underwater winners (net>0 and adverse excursion >= 45 pts) 523. State read at the first second the depth reaches 24 pts (positive = against the trade). AUC 0.5 = no separation; 1.0 = perfect (stops have the higher value).

| state | mean (full stops) | mean (deep winners) | AUC (stops vs winners) |
|---|---|---|---|
| speed300 | -1.591 | 5.670 | 0.463 |
| ha60_run | 1.958 | 2.105 | 0.468 |
| volexp | 2.716 | 2.908 | 0.469 |
| speed60 | 21.580 | 23.823 | 0.475 |
| es_z | 0.214 | 0.347 | 0.480 |
| rty_z | 0.101 | 0.174 | 0.483 |
| mfe_before | 10.459 | 11.011 | 0.486 |
| ha300_run | 0.817 | 0.698 | 0.512 |
| tape60 | 0.108 | 0.109 | 0.488 |
| secs_to_depth | 200.356 | 201.243 | 0.489 |
| pull60 | 1.289 | 1.301 | 0.491 |
| own_thin | -0.102 | -0.103 | 0.507 |
| tape300 | 0.012 | 0.013 | 0.493 |
| mins_since_open | 606.139 | 606.990 | 0.504 |
| aggr_run | 2.738 | 2.772 | 0.496 |
| imb5 | -0.026 | -0.023 | 0.500 |

Best pairs (logistic, 5 time-ordered folds, out-of-fold AUC): speed300 + volexp 0.537; speed300 + ha300_run 0.524; volexp + es_z 0.523; speed300 + es_z 0.520; speed300 + mfe_before 0.520; ha60_run + volexp 0.518
All 16 states together (logistic, out-of-fold AUC): 0.498

WALK-FORWARD cost-weighted rule (ridge on the 16 states predicting the $ saving of cutting at 24 pts vs holding to the book exit; refit every 14 days on all prior trades; test from 2024-04; 1700 test trades that reached depth):
| cut when predicted saving > | trades cut | true saving of the cuts (sum) | per cut trade | stops cut / deep winners cut | base net of those trades |
|---|---|---|---|---|---|
| $0 | 265 | -$265,045 | -$1,000 | 56 / 78 | -$283,375 |
| $500 | 61 | -$40,634 | -$666 | 15 / 17 | -$91,588 |
| $1000 | 19 | -$31,354 | -$1,650 | 5 / 9 | -$10,717 |
| $2000 | 8 | -$17,716 | -$2,214 | 2 / 6 | -$314 |
| $4000 | 4 | $2,817 | $704 | 2 / 2 | -$11,832 |
| (cut every trade at the depth: reference) | 1700 | -$836,405 | -$492 | 449 / 491 | -$2,619,391 |

Random control: 265 trades picked at random from the same test trades: saving median -$130,054, 95th percentile $7,832; the classifier at threshold 0 saved -$265,045 (6% of the random draws are lower).