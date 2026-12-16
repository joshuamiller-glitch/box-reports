# WALK_FORWARD_EXTRAS_EXGATE_v1 (EX-GATE; seeds, the untested families, tight flag counts, the bucket table as contender; research only)
Same walk-forward (trailing 6 months; the csv has 12 as well; all test months pooled). SEEDS: the committee of the two shipped members with the LightGBM seed 1, 2, 3, and the best family per session (extra_trees; random_forest on NY PM) with seeds 1, 2, 3. UNTESTED FAMILIES (second arm): knn (50 neighbours), svm_rbf, mlp (32 units), gp (500-row subsample, fixed RBF), spline_additive (spline basis + logistic), quantile_lgbm (my own version: LightGBM quantile 0.8 regression on the label; the sweep's own quantile family may differ). TIGHT counts: the same arms with k = 5 / 7.3 / 10 per 100 of the month's entries (the rule has no tight count). BUCKET TABLE = book x 30-minute bucket, fourth contender in every table.

## ASIA
**Seeds (right share at the rule count, all test months):** committee seeds 1 / 2 / 3: 0.610 / 0.609 / 0.606; best family (extra_trees) seeds 1 / 2 / 3: 0.616 / 0.614 / 0.607.

| arm | rule count | 5 per 100 | 7.3 per 100 | 10 per 100 |
|---|---|---|---|---|
| rule 3-min trail | 0.310 | - | - | - |
| table book x side | 0.590 | 0.602 | 0.599 | 0.604 |
| table book x bucket30 | 0.345 | 0.527 | 0.451 | 0.411 |
| committee of 2 members, seed 1 | 0.610 | 0.759 | 0.723 | 0.692 |
| knn | 0.594 | 0.700 | 0.667 | 0.637 |
| svm_rbf | 0.593 | 0.700 | 0.707 | 0.680 |
| mlp | 0.533 | 0.658 | 0.632 | 0.604 |
| gp (500-row subsample) | 0.605 | 0.700 | 0.683 | 0.655 |
| spline_additive | 0.617 | 0.751 | 0.707 | 0.682 |
| quantile_lgbm (alpha 0.8, my version) | 0.559 | 0.611 | 0.613 | 0.596 |
| mixed committee (rank average of 8 incl. new families) | 0.614 | 0.759 | 0.726 | 0.692 |
| random at same count | 0.295 | 0.272 | 0.282 | 0.279 |

## NYAM
**Seeds (right share at the rule count, all test months):** committee seeds 1 / 2 / 3: 0.476 / 0.474 / 0.473; best family (extra_trees) seeds 1 / 2 / 3: 0.480 / 0.476 / 0.485.

| arm | rule count | 5 per 100 | 7.3 per 100 | 10 per 100 |
|---|---|---|---|---|
| rule 3-min trail | 0.305 | - | - | - |
| table book x side | 0.437 | 0.601 | 0.583 | 0.573 |
| table book x bucket30 | 0.452 | 0.679 | 0.653 | 0.634 |
| committee of 2 members, seed 1 | 0.476 | 0.664 | 0.642 | 0.612 |
| knn | 0.462 | 0.673 | 0.630 | 0.599 |
| svm_rbf | 0.453 | 0.627 | 0.636 | 0.581 |
| mlp | 0.407 | 0.600 | 0.545 | 0.511 |
| gp (500-row subsample) | 0.468 | 0.636 | 0.612 | 0.608 |
| spline_additive | 0.479 | 0.700 | 0.655 | 0.652 |
| quantile_lgbm (alpha 0.8, my version) | 0.480 | 0.591 | 0.588 | 0.595 |
| mixed committee (rank average of 8 incl. new families) | 0.468 | 0.673 | 0.636 | 0.643 |
| random at same count | 0.286 | 0.264 | 0.261 | 0.229 |

## NYPM
**Seeds (right share at the rule count, all test months):** committee seeds 1 / 2 / 3: 0.389 / 0.387 / 0.390; best family (random_forest) seeds 1 / 2 / 3: 0.397 / 0.403 / 0.396.

| arm | rule count | 5 per 100 | 7.3 per 100 | 10 per 100 |
|---|---|---|---|---|
| rule 3-min trail | 0.265 | - | - | - |
| table book x side | 0.343 | 0.359 | 0.353 | 0.357 |
| table book x bucket30 | 0.293 | 0.296 | 0.320 | 0.333 |
| committee of 2 members, seed 1 | 0.389 | 0.500 | 0.458 | 0.440 |
| knn | 0.366 | 0.422 | 0.418 | 0.420 |
| svm_rbf | 0.361 | 0.422 | 0.425 | 0.406 |
| mlp | 0.362 | 0.471 | 0.451 | 0.415 |
| gp (500-row subsample) | 0.375 | 0.431 | 0.425 | 0.454 |
| spline_additive | 0.387 | 0.471 | 0.444 | 0.420 |
| quantile_lgbm (alpha 0.8, my version) | 0.389 | 0.480 | 0.438 | 0.430 |
| mixed committee (rank average of 8 incl. new families) | 0.389 | 0.441 | 0.438 | 0.440 |
| random at same count | 0.270 | 0.294 | 0.314 | 0.285 |

## LONDON
**Seeds (right share at the rule count, all test months):** committee seeds 1 / 2 / 3: 0.168 / 0.169 / 0.169; best family (extra_trees) seeds 1 / 2 / 3: 0.170 / 0.171 / 0.171.

| arm | rule count | 5 per 100 | 7.3 per 100 | 10 per 100 |
|---|---|---|---|---|
| rule 3-min trail | 0.084 | - | - | - |
| table book x side | 0.160 | 0.244 | 0.244 | 0.228 |
| table book x bucket30 | 0.067 | 0.034 | 0.032 | 0.031 |
| committee of 2 members, seed 1 | 0.168 | 0.220 | 0.243 | 0.241 |
| knn | 0.166 | 0.288 | 0.272 | 0.253 |
| svm_rbf | 0.132 | 0.271 | 0.243 | 0.215 |
| mlp | 0.101 | 0.102 | 0.092 | 0.105 |
| gp (500-row subsample) | 0.160 | 0.254 | 0.254 | 0.245 |
| spline_additive | 0.169 | 0.237 | 0.237 | 0.211 |
| quantile_lgbm (alpha 0.8, my version) | 0.166 | 0.246 | 0.231 | 0.249 |
| mixed committee (rank average of 8 incl. new families) | 0.165 | 0.246 | 0.243 | 0.236 |
| random at same count | 0.094 | 0.093 | 0.087 | 0.093 |

Reading: (1) Seeds: the committee moves by 0.00-0.004 across seeds and the best family by up to 0.01: seed noise is small against every gap above 0.02. (2) Untested families (rule count): knn, gp and spline_additive are level with the shipped pair (Asia 0.59-0.62 against 0.61; NY AM 0.46-0.48 against 0.48; NY PM 0.37-0.39 against 0.39; London 0.16-0.17); svm is lower on London (0.13), mlp is clearly lower (0.10-0.53), quantile_lgbm (my version) is a little lower on Asia (0.56) and level elsewhere; none beats the shipped pair by more than 0.01 except spline_additive on NY AM at the tight counts (0.70 against 0.66 at 5 per 100). The mixed committee equals the pair. (3) TIGHT counts (5 / 7.3 / 10 per 100): the model's lead grows: Asia committee 0.76 / 0.72 / 0.69 against the (book, side) table 0.60 / 0.60 / 0.60 (+0.09 to +0.16); NY PM 0.50 / 0.46 / 0.44 against 0.36 (+0.08 to +0.14); NY AM the committee 0.66 / 0.64 / 0.61 against the (book, side) table 0.60 / 0.58 / 0.57 but the BUCKET table 0.68 / 0.65 / 0.63 is level with or above the model; London the (book, side) table 0.24 / 0.24 / 0.23 is level with the committee 0.22 / 0.24 / 0.24 (knn 0.29 / 0.27 / 0.25 is the best), and the bucket table fails (0.03). (4) Bucket table as the fourth contender: it is useless on Asia at the rule's count (0.35), level with the model on NY AM, below the (book, side) table on NY PM and London. Right share = full-stop share of the flagged.
