# WALK_FORWARD_MODEL_VS_RULE_VS_TABLE_EXGATE_v2 (EX-GATE; families arm added to v1; research only)
Same walk-forward as v1 (trailing 6 / 12 months, next calendar month, same flag count = the entries the 3-minute rule blocks that month, months with fewer than 3 such entries skipped). New here: the families extra_trees (400 trees, leaf >= 20), random_forest (300, leaf >= 20), xgboost (250, depth 3), catboost (300, depth 4), lgbm_recency (the shipped LightGBM with half-life 3 months on the sample weights), logistic_interactions (logistic on the standardised inputs plus the pairwise products of the ten largest weights); inputs and median imputation as the shipped recipe; one seed each. MIXED COMMITTEE = the rank average (percentile) of eight models: the two shipped members and these six. Families chosen from those in the sweep (queue/results2: extra_trees, random_forest, xgboost, catboost, lgbm variants, logistic variants ranked among the best by AUC); gp, knn, svm, mlp, spline_additive, quantile_lgbm were not re-run walk-forward (slow / lower AUC). "Months won" among the five methods rule, two tables, the 2-member committee and the mixed committee (right share, ties split). (a) right = full-stop share of the flags; (b) caught; (c) target flagged ('defined': the bare trade ended at the target); R = mean bare_R of the flagged. Pooled over the months; all test months first (long), then the last six test months (2026-05..2026-12).

## ASIA, window 6 months

**all test months** (23 months)
| method | right | caught | target flagged | mean R of flagged | months won |
|---|---|---|---|---|---|
| rule 3-min trail | 0.310 | 0.191 | 0.162 | 0.031 | 0.0 |
| table book x side | 0.590 | 0.363 | 0.119 | 0.062 | 7.3 |
| table book x bucket30 | 0.345 | 0.213 | 0.145 | 0.038 | 0.0 |
| model committee (2 members) | 0.610 | 0.376 | 0.149 | 0.033 | 6.8 |
| mixed committee (8 models, rank average) | 0.616 | 0.379 | 0.145 | 0.061 | 8.8 |
| extra_trees | 0.616 | 0.379 | 0.126 | 0.054 | - |
| random_forest | 0.599 | 0.369 | 0.150 | 0.080 | - |
| xgboost | 0.604 | 0.372 | 0.145 | 0.050 | - |
| catboost | 0.588 | 0.362 | 0.157 | 0.060 | - |
| lgbm_recency | 0.594 | 0.366 | 0.135 | 0.024 | - |
| logistic_interactions | 0.581 | 0.358 | 0.159 | 0.086 | - |
| random at same count | 0.295 | 0.182 | 0.158 | 0.060 | - |

**last six test months** (8 months)
| method | right | caught | target flagged | mean R of flagged | months won |
|---|---|---|---|---|---|
| rule 3-min trail | 0.371 | 0.163 | 0.151 | 0.117 | 0.0 |
| table book x side | 0.708 | 0.311 | 0.112 | -0.004 | 2.0 |
| table book x bucket30 | 0.438 | 0.192 | 0.136 | 0.138 | 0.0 |
| model committee (2 members) | 0.731 | 0.321 | 0.126 | -0.060 | 3.0 |
| mixed committee (8 models, rank average) | 0.722 | 0.317 | 0.130 | 0.048 | 3.0 |
| extra_trees | 0.737 | 0.323 | 0.119 | 0.007 | - |
| random_forest | 0.704 | 0.309 | 0.119 | 0.025 | - |
| xgboost | 0.719 | 0.315 | 0.126 | -0.007 | - |
| catboost | 0.701 | 0.307 | 0.142 | 0.045 | - |
| lgbm_recency | 0.722 | 0.317 | 0.121 | -0.014 | - |
| logistic_interactions | 0.674 | 0.296 | 0.130 | 0.021 | - |
| random at same count | 0.377 | 0.166 | 0.148 | 0.048 | - |

## ASIA, window 12 months

**all test months** (17 months)
| method | right | caught | target flagged | mean R of flagged | months won |
|---|---|---|---|---|---|
| rule 3-min trail | 0.323 | 0.186 | 0.151 | 0.044 | 0.0 |
| table book x side | 0.599 | 0.346 | 0.113 | 0.046 | 4.6 |
| table book x bucket30 | 0.495 | 0.286 | 0.126 | 0.051 | 0.2 |
| model committee (2 members) | 0.625 | 0.361 | 0.145 | 0.021 | 2.1 |
| mixed committee (8 models, rank average) | 0.639 | 0.369 | 0.140 | -0.002 | 10.1 |
| extra_trees | 0.632 | 0.365 | 0.126 | 0.034 | - |
| random_forest | 0.630 | 0.364 | 0.134 | 0.032 | - |
| xgboost | 0.621 | 0.358 | 0.145 | -0.003 | - |
| catboost | 0.622 | 0.359 | 0.148 | 0.003 | - |
| lgbm_recency | 0.608 | 0.351 | 0.135 | 0.019 | - |
| logistic_interactions | 0.618 | 0.357 | 0.142 | 0.007 | - |
| random at same count | 0.309 | 0.178 | 0.151 | 0.065 | - |

**last six test months** (8 months)
| method | right | caught | target flagged | mean R of flagged | months won |
|---|---|---|---|---|---|
| rule 3-min trail | 0.371 | 0.163 | 0.151 | 0.117 | 0.0 |
| table book x side | 0.698 | 0.306 | 0.108 | 0.030 | 1.2 |
| table book x bucket30 | 0.557 | 0.245 | 0.139 | 0.107 | 0.2 |
| model committee (2 members) | 0.731 | 0.321 | 0.128 | -0.048 | 1.2 |
| mixed committee (8 models, rank average) | 0.743 | 0.326 | 0.123 | -0.058 | 5.2 |
| extra_trees | 0.725 | 0.318 | 0.121 | 0.031 | - |
| random_forest | 0.716 | 0.314 | 0.114 | -0.012 | - |
| xgboost | 0.731 | 0.321 | 0.121 | -0.049 | - |
| catboost | 0.731 | 0.321 | 0.123 | -0.067 | - |
| lgbm_recency | 0.716 | 0.314 | 0.121 | -0.052 | - |
| logistic_interactions | 0.686 | 0.301 | 0.128 | -0.017 | - |
| random at same count | 0.377 | 0.166 | 0.148 | 0.048 | - |

## NYAM, window 6 months

**all test months** (22 months)
| method | right | caught | target flagged | mean R of flagged | months won |
|---|---|---|---|---|---|
| rule 3-min trail | 0.305 | 0.325 | 0.274 | 0.092 | 0.3 |
| table book x side | 0.437 | 0.465 | 0.139 | 0.100 | 5.8 |
| table book x bucket30 | 0.452 | 0.481 | 0.189 | 0.011 | 2.0 |
| model committee (2 members) | 0.476 | 0.506 | 0.164 | 0.054 | 5.2 |
| mixed committee (8 models, rank average) | 0.477 | 0.508 | 0.163 | 0.059 | 8.7 |
| extra_trees | 0.480 | 0.511 | 0.131 | 0.074 | - |
| random_forest | 0.477 | 0.508 | 0.184 | 0.054 | - |
| xgboost | 0.454 | 0.484 | 0.184 | 0.064 | - |
| catboost | 0.451 | 0.481 | 0.183 | 0.075 | - |
| lgbm_recency | 0.465 | 0.495 | 0.182 | 0.043 | - |
| logistic_interactions | 0.468 | 0.498 | 0.167 | 0.043 | - |
| random at same count | 0.286 | 0.304 | 0.296 | 0.100 | - |

**last six test months** (7 months)
| method | right | caught | target flagged | mean R of flagged | months won |
|---|---|---|---|---|---|
| rule 3-min trail | 0.350 | 0.328 | 0.270 | 0.066 | 0.0 |
| table book x side | 0.479 | 0.450 | 0.141 | 0.087 | 4.0 |
| table book x bucket30 | 0.461 | 0.433 | 0.209 | -0.017 | 1.0 |
| model committee (2 members) | 0.482 | 0.452 | 0.157 | 0.091 | 0.5 |
| mixed committee (8 models, rank average) | 0.482 | 0.452 | 0.157 | 0.103 | 1.5 |
| extra_trees | 0.482 | 0.452 | 0.148 | 0.108 | - |
| random_forest | 0.465 | 0.436 | 0.173 | 0.117 | - |
| xgboost | 0.460 | 0.432 | 0.178 | 0.112 | - |
| catboost | 0.460 | 0.432 | 0.176 | 0.081 | - |
| lgbm_recency | 0.473 | 0.444 | 0.166 | 0.108 | - |
| logistic_interactions | 0.482 | 0.452 | 0.166 | 0.075 | - |
| random at same count | 0.323 | 0.303 | 0.270 | 0.165 | - |

## NYAM, window 12 months

**all test months** (16 months)
| method | right | caught | target flagged | mean R of flagged | months won |
|---|---|---|---|---|---|
| rule 3-min trail | 0.317 | 0.327 | 0.257 | 0.065 | 0.0 |
| table book x side | 0.469 | 0.484 | 0.116 | 0.049 | 5.0 |
| table book x bucket30 | 0.468 | 0.483 | 0.147 | 0.036 | 4.0 |
| model committee (2 members) | 0.471 | 0.486 | 0.161 | 0.078 | 3.5 |
| mixed committee (8 models, rank average) | 0.477 | 0.493 | 0.157 | 0.068 | 3.5 |
| extra_trees | 0.484 | 0.499 | 0.131 | 0.056 | - |
| random_forest | 0.475 | 0.490 | 0.168 | 0.069 | - |
| xgboost | 0.461 | 0.476 | 0.176 | 0.102 | - |
| catboost | 0.455 | 0.469 | 0.171 | 0.082 | - |
| lgbm_recency | 0.461 | 0.476 | 0.176 | 0.070 | - |
| logistic_interactions | 0.481 | 0.497 | 0.158 | 0.044 | - |
| random at same count | 0.286 | 0.295 | 0.279 | 0.124 | - |

**last six test months** (7 months)
| method | right | caught | target flagged | mean R of flagged | months won |
|---|---|---|---|---|---|
| rule 3-min trail | 0.350 | 0.328 | 0.270 | 0.066 | 0.0 |
| table book x side | 0.491 | 0.461 | 0.135 | 0.059 | 4.0 |
| table book x bucket30 | 0.478 | 0.449 | 0.174 | 0.075 | 1.0 |
| model committee (2 members) | 0.473 | 0.444 | 0.166 | 0.125 | 1.5 |
| mixed committee (8 models, rank average) | 0.478 | 0.448 | 0.164 | 0.115 | 0.5 |
| extra_trees | 0.487 | 0.456 | 0.152 | 0.097 | - |
| random_forest | 0.465 | 0.436 | 0.171 | 0.123 | - |
| xgboost | 0.460 | 0.432 | 0.178 | 0.146 | - |
| catboost | 0.447 | 0.419 | 0.176 | 0.142 | - |
| lgbm_recency | 0.473 | 0.444 | 0.171 | 0.117 | - |
| logistic_interactions | 0.469 | 0.440 | 0.173 | 0.098 | - |
| random at same count | 0.323 | 0.303 | 0.270 | 0.165 | - |

## NYPM, window 6 months

**all test months** (22 months)
| method | right | caught | target flagged | mean R of flagged | months won |
|---|---|---|---|---|---|
| rule 3-min trail | 0.265 | 0.486 | 0.432 | 0.062 | 0.0 |
| table book x side | 0.343 | 0.630 | 0.756 | 0.059 | 2.0 |
| table book x bucket30 | 0.293 | 0.538 | 0.532 | 0.068 | 0.0 |
| model committee (2 members) | 0.389 | 0.714 | 0.710 | 0.046 | 10.0 |
| mixed committee (8 models, rank average) | 0.394 | 0.723 | 0.720 | 0.052 | 10.0 |
| extra_trees | 0.388 | 0.712 | 0.763 | 0.056 | - |
| random_forest | 0.397 | 0.729 | 0.712 | 0.049 | - |
| xgboost | 0.386 | 0.709 | 0.696 | 0.053 | - |
| catboost | 0.378 | 0.693 | 0.692 | 0.058 | - |
| lgbm_recency | 0.382 | 0.700 | 0.701 | 0.066 | - |
| logistic_interactions | 0.388 | 0.712 | 0.699 | 0.022 | - |
| random at same count | 0.270 | 0.495 | 0.494 | 0.061 | - |

**last six test months** (7 months)
| method | right | caught | target flagged | mean R of flagged | months won |
|---|---|---|---|---|---|
| rule 3-min trail | 0.278 | 0.467 | 0.467 | 0.153 | 0.0 |
| table book x side | 0.366 | 0.614 | 0.710 | 0.129 | 0.0 |
| table book x bucket30 | 0.327 | 0.549 | 0.519 | 0.129 | 0.0 |
| model committee (2 members) | 0.431 | 0.724 | 0.600 | 0.040 | 5.0 |
| mixed committee (8 models, rank average) | 0.422 | 0.709 | 0.624 | 0.064 | 2.0 |
| extra_trees | 0.425 | 0.714 | 0.676 | 0.064 | - |
| random_forest | 0.428 | 0.719 | 0.614 | 0.071 | - |
| xgboost | 0.422 | 0.709 | 0.586 | 0.059 | - |
| catboost | 0.398 | 0.668 | 0.629 | 0.083 | - |
| lgbm_recency | 0.398 | 0.668 | 0.624 | 0.102 | - |
| logistic_interactions | 0.431 | 0.724 | 0.600 | 0.001 | - |
| random at same count | 0.287 | 0.482 | 0.495 | 0.077 | - |

## NYPM, window 12 months

**all test months** (16 months)
| method | right | caught | target flagged | mean R of flagged | months won |
|---|---|---|---|---|---|
| rule 3-min trail | 0.245 | 0.451 | 0.449 | 0.065 | 0.0 |
| table book x side | 0.338 | 0.621 | 0.754 | 0.061 | 4.3 |
| table book x bucket30 | 0.347 | 0.638 | 0.741 | 0.044 | 0.0 |
| model committee (2 members) | 0.399 | 0.734 | 0.682 | 0.027 | 4.3 |
| mixed committee (8 models, rank average) | 0.403 | 0.741 | 0.682 | 0.036 | 7.3 |
| extra_trees | 0.396 | 0.729 | 0.735 | 0.043 | - |
| random_forest | 0.402 | 0.739 | 0.697 | 0.047 | - |
| xgboost | 0.398 | 0.732 | 0.670 | 0.038 | - |
| catboost | 0.371 | 0.682 | 0.701 | 0.073 | - |
| lgbm_recency | 0.395 | 0.727 | 0.675 | 0.045 | - |
| logistic_interactions | 0.391 | 0.719 | 0.672 | 0.014 | - |
| random at same count | 0.256 | 0.470 | 0.478 | 0.047 | - |

**last six test months** (7 months)
| method | right | caught | target flagged | mean R of flagged | months won |
|---|---|---|---|---|---|
| rule 3-min trail | 0.278 | 0.467 | 0.467 | 0.153 | 0.0 |
| table book x side | 0.379 | 0.636 | 0.730 | 0.088 | 3.0 |
| table book x bucket30 | 0.387 | 0.650 | 0.710 | 0.081 | 0.0 |
| model committee (2 members) | 0.434 | 0.729 | 0.600 | 0.038 | 2.5 |
| mixed committee (8 models, rank average) | 0.428 | 0.719 | 0.614 | 0.078 | 1.5 |
| extra_trees | 0.437 | 0.734 | 0.662 | 0.055 | - |
| random_forest | 0.434 | 0.729 | 0.624 | 0.067 | - |
| xgboost | 0.413 | 0.693 | 0.600 | 0.084 | - |
| catboost | 0.401 | 0.673 | 0.638 | 0.109 | - |
| lgbm_recency | 0.413 | 0.693 | 0.610 | 0.073 | - |
| logistic_interactions | 0.428 | 0.719 | 0.610 | 0.038 | - |
| random at same count | 0.287 | 0.482 | 0.495 | 0.077 | - |

## LONDON, window 6 months

**all test months** (22 months)
| method | right | caught | target flagged | mean R of flagged | months won |
|---|---|---|---|---|---|
| rule 3-min trail | 0.084 | 0.385 | 0.341 | 0.034 | 1.2 |
| table book x side | 0.160 | 0.735 | 0.769 | 0.061 | 8.2 |
| table book x bucket30 | 0.067 | 0.310 | 0.252 | 0.027 | 0.2 |
| model committee (2 members) | 0.168 | 0.769 | 0.699 | 0.051 | 6.2 |
| mixed committee (8 models, rank average) | 0.169 | 0.774 | 0.723 | 0.053 | 6.2 |
| extra_trees | 0.170 | 0.779 | 0.737 | 0.055 | - |
| random_forest | 0.169 | 0.774 | 0.727 | 0.046 | - |
| xgboost | 0.157 | 0.721 | 0.683 | 0.049 | - |
| catboost | 0.163 | 0.750 | 0.691 | 0.046 | - |
| lgbm_recency | 0.160 | 0.736 | 0.701 | 0.055 | - |
| logistic_interactions | 0.165 | 0.760 | 0.711 | 0.056 | - |
| random at same count | 0.094 | 0.433 | 0.379 | 0.020 | - |

**last six test months** (7 months)
| method | right | caught | target flagged | mean R of flagged | months won |
|---|---|---|---|---|---|
| rule 3-min trail | 0.111 | 0.365 | 0.273 | 0.052 | 1.0 |
| table book x side | 0.209 | 0.690 | 0.722 | 0.077 | 5.0 |
| table book x bucket30 | 0.073 | 0.239 | 0.154 | 0.054 | 0.0 |
| model committee (2 members) | 0.189 | 0.624 | 0.603 | 0.080 | 0.5 |
| mixed committee (8 models, rank average) | 0.189 | 0.624 | 0.639 | 0.094 | 0.5 |
| extra_trees | 0.204 | 0.671 | 0.675 | 0.087 | - |
| random_forest | 0.189 | 0.624 | 0.665 | 0.088 | - |
| xgboost | 0.182 | 0.600 | 0.588 | 0.076 | - |
| catboost | 0.186 | 0.612 | 0.639 | 0.094 | - |
| lgbm_recency | 0.186 | 0.612 | 0.619 | 0.102 | - |
| logistic_interactions | 0.200 | 0.659 | 0.660 | 0.102 | - |
| random at same count | 0.114 | 0.376 | 0.314 | 0.074 | - |

## LONDON, window 12 months

**all test months** (16 months)
| method | right | caught | target flagged | mean R of flagged | months won |
|---|---|---|---|---|---|
| rule 3-min trail | 0.083 | 0.378 | 0.312 | 0.045 | 1.2 |
| table book x side | 0.155 | 0.708 | 0.766 | 0.076 | 4.9 |
| table book x bucket30 | 0.093 | 0.427 | 0.397 | 0.040 | 0.7 |
| model committee (2 members) | 0.161 | 0.734 | 0.683 | 0.073 | 4.9 |
| mixed committee (8 models, rank average) | 0.159 | 0.727 | 0.704 | 0.081 | 4.4 |
| extra_trees | 0.161 | 0.734 | 0.707 | 0.073 | - |
| random_forest | 0.156 | 0.713 | 0.685 | 0.077 | - |
| xgboost | 0.150 | 0.685 | 0.680 | 0.084 | - |
| catboost | 0.151 | 0.692 | 0.691 | 0.078 | - |
| lgbm_recency | 0.151 | 0.692 | 0.648 | 0.066 | - |
| logistic_interactions | 0.150 | 0.685 | 0.685 | 0.092 | - |
| random at same count | 0.086 | 0.392 | 0.374 | 0.054 | - |

**last six test months** (7 months)
| method | right | caught | target flagged | mean R of flagged | months won |
|---|---|---|---|---|---|
| rule 3-min trail | 0.111 | 0.365 | 0.273 | 0.052 | 1.0 |
| table book x side | 0.204 | 0.674 | 0.713 | 0.081 | 3.5 |
| table book x bucket30 | 0.119 | 0.393 | 0.356 | 0.049 | 0.0 |
| model committee (2 members) | 0.193 | 0.635 | 0.644 | 0.092 | 1.0 |
| mixed committee (8 models, rank average) | 0.193 | 0.635 | 0.665 | 0.104 | 1.5 |
| extra_trees | 0.204 | 0.671 | 0.686 | 0.091 | - |
| random_forest | 0.186 | 0.612 | 0.649 | 0.098 | - |
| xgboost | 0.179 | 0.588 | 0.619 | 0.105 | - |
| catboost | 0.186 | 0.612 | 0.634 | 0.086 | - |
| lgbm_recency | 0.182 | 0.600 | 0.613 | 0.090 | - |
| logistic_interactions | 0.186 | 0.612 | 0.665 | 0.117 | - |
| random at same count | 0.114 | 0.376 | 0.314 | 0.074 | - |

## Reading (plain; all test months, 6-month window; the 12-month window and the last six months are in the tables above)
- Every family sits within about 0.03 of the shipped 2-member committee, and the mixed committee of eight is no better than the best single family: right share (committee of 2 / mixed / extra_trees / random_forest / xgboost / catboost / lgbm_recency / logistic_interactions): Asia 0.61 / 0.62 / 0.62 / 0.60 / 0.60 / 0.59 / 0.59 / 0.58; NY AM 0.48 / 0.48 / 0.48 / 0.48 / 0.45 / 0.45 / 0.47 / 0.47; NY PM 0.39 / 0.39 / 0.39 / 0.40 / 0.39 / 0.38 / 0.38 / 0.39; London 0.17 / 0.17 / 0.17 / 0.17 / 0.16 / 0.16 / 0.16 / 0.17. Rule 0.31 / 0.31 / 0.27 / 0.08 (random 0.30 / 0.29 / 0.27 / 0.09), (book, side) table 0.59 / 0.44 / 0.34 / 0.16 (v1).
- So the model advantage over the rule is robust to the family: all eight models beat the rule in every session by 0.07 to 0.31 in right share. Adding families does not add: the information is in the inputs, not the learner. The shipped LightGBM + logistic pair is as good as the mixed committee; no reason to ship more members from this test.
- Not measured: one seed per family; the sweep families gp, knn, svm, mlp, spline_additive, quantile_lgbm; a bootstrap of the months.
