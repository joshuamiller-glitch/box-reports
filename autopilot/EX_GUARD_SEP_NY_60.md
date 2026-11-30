# EX_GUARD_SEP_NY: can states measured while under water separate NY-FIB full stops from deep-underwater winners? (1740Z item 4)

Population: base trades of NY-FIB on TL3_DX_NY_SBK4_K1T30 (exact, 37 months) that go >= 72 pts (0.6 R) under water: 906 trades; of them full stops (exit Stop, net<0) 481, deep-underwater winners (net>0 and adverse excursion >= 45 pts) 227. State read at the first second the depth reaches 72 pts (positive = against the trade). AUC 0.5 = no separation; 1.0 = perfect (stops have the higher value).

| state | mean (full stops) | mean (deep winners) | AUC (stops vs winners) |
|---|---|---|---|
| mins_since_open | 606.139 | 602.207 | 0.547 |
| volexp | 2.757 | 3.122 | 0.454 |
| mfe_before | 12.489 | 14.866 | 0.456 |
| speed60 | 29.556 | 34.072 | 0.460 |
| speed300 | 43.811 | 50.769 | 0.461 |
| tape60 | 0.122 | 0.136 | 0.464 |
| pull60 | 1.175 | 1.196 | 0.479 |
| es_z | 1.386 | 1.517 | 0.483 |
| ha60_run | 4.711 | 4.586 | 0.515 |
| tape300 | 0.055 | 0.056 | 0.503 |
| rty_z | 0.857 | 0.897 | 0.497 |
| ha300_run | 2.156 | 2.115 | 0.502 |
| imb5 | -0.015 | -0.015 | 0.501 |
| secs_to_depth | 762.715 | 793.727 | 0.501 |
| aggr_run | 2.590 | 2.564 | 0.499 |
| own_thin | -0.115 | -0.100 | 0.500 |

Best pairs (logistic, 5 time-ordered folds, out-of-fold AUC): volexp + mfe_before 0.556; mfe_before + speed60 0.545; mins_since_open + tape60 0.544; volexp + tape60 0.539; mins_since_open + mfe_before 0.536; mfe_before + tape60 0.535
All 16 states together (logistic, out-of-fold AUC): 0.500

WALK-FORWARD cost-weighted rule (ridge on the 16 states predicting the $ saving of cutting at 72 pts vs holding to the book exit; refit every 14 days on all prior trades; test from 2024-04; 749 test trades that reached depth):
| cut when predicted saving > | trades cut | true saving of the cuts (sum) | per cut trade | stops cut / deep winners cut | base net of those trades |
|---|---|---|---|---|---|
| $0 | 253 | -$110,525 | -$437 | 136 / 60 | -$1,335,707 |
| $500 | 111 | -$85,953 | -$774 | 55 / 27 | -$575,808 |
| $1000 | 33 | $1,574 | $48 | 19 / 6 | -$185,640 |
| $2000 | 6 | $16,609 | $2,768 | 6 / 0 | -$47,287 |
| $4000 | 2 | $5,571 | $2,786 | 2 / 0 | -$18,719 |
| (cut every trade at the depth: reference) | 749 | -$468,710 | -$626 | 406 / 208 | -$3,848,072 |

Random control: 253 trades picked at random from the same test trades: saving median -$156,961, 95th percentile -$40,334; the classifier at threshold 0 saved -$110,525 (74% of the random draws are lower).