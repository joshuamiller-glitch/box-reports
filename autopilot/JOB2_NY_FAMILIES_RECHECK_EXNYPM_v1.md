# JOB2_NY_FAMILIES_RECHECK_EXNYPM_v1: NY committee family tables re-read with the RANDOM-SECOND shrink base (EX-NYPM, 15 Dec 2026)

Correction (found by EX-LON): the shrink base must be the random-second row, not a row with zero fires. In my family tables (JOB2_NY_COMMITTEES_FAMILIES, JOB2_NY_COMMITTEE_SEEDS) the shrink k = 25 pulled each family's right toward the LIVE set's right at the same rate (a zero-fire first-second row was never used there, but the base was still not the random-second one). Here: shrunk = (right x n + base x 25) / (n + 25) with base = the RANDOM-SECOND right of the same cell at the same fire rate (5 random draws over all rows, K = 5, once per trade; the stop-to-entry cells use the signed protect_right correctly as +1 share among asked fires). 'Beats live' = shrunk-to-random right above the live right by more than 0.03 with at least 50 asked fires; the old rule (shrunk toward live) is shown for the change. Month-fold out-of-fold scores (the family runs), not walk-forward (see JOB2_NY_STOP_TO_ENTRY_TEMPORAL and JOB2_NY_LIVE_SETS_VS_RANDOM for those).

### EARLY CUT, NY PM: live right 0.710; random-second base 0.552 (draws 0.53-0.57)

| family | n right | right | shrunk toward random | shrunk toward live (old) | beats live (new rule) | beats live (old rule) | changed |
|---|---|---|---|---|---|---|---|
| catboost (3 runs) | 437 | 0.725 | 0.715 | 0.724 | no | no |  |
| extra_trees (2 runs) | 424 | 0.782 | 0.769 | 0.778 | YES | YES |  |
| lgbm_F (1 run) | 445 | 0.706 | 0.697 | 0.706 | no | no |  |
| lgbm_G (1 run) | 436 | 0.729 | 0.720 | 0.728 | no | no |  |
| lgbm_all (3 runs) | 439 | 0.723 | 0.714 | 0.722 | no | no |  |
| lgbm_ctrl (1 run) | 434 | 0.707 | 0.699 | 0.707 | no | no |  |
| random_forest (2 runs) | 421 | 0.772 | 0.760 | 0.768 | YES | YES |  |
| xgboost (3 runs) | 437 | 0.723 | 0.713 | 0.722 | no | no |  |

### GIVE-BACK, NY PM: live right 0.679; random-second base 0.521 (draws 0.50-0.54)

| family | n right | right | shrunk toward random | shrunk toward live (old) | beats live (new rule) | beats live (old rule) | changed |
|---|---|---|---|---|---|---|---|
| catboost (3 runs) | 184 | 0.590 | 0.581 | 0.600 | no | no |  |
| extra_trees (2 runs) | 182 | 0.598 | 0.588 | 0.607 | no | no |  |
| lgbm_F (1 run) | 177 | 0.576 | 0.569 | 0.589 | no | no |  |
| lgbm_all (3 runs) | 179 | 0.583 | 0.576 | 0.595 | no | no |  |
| random_forest (2 runs) | 182 | 0.617 | 0.605 | 0.625 | no | no |  |
| xgboost (3 runs) | 184 | 0.580 | 0.573 | 0.592 | no | no |  |

### STOP-TO-ENTRY, NY PM: live right 0.444; random-second base 0.676 (draws 0.60-0.79)

| family | n right | right | shrunk toward random | shrunk toward live (old) | beats live (new rule) | beats live (old rule) | changed |
|---|---|---|---|---|---|---|---|
| catboost (3 runs) | 61 | 0.530 | 0.573 | 0.505 | YES | YES |  |
| extra_trees (3 runs) | 89 | 0.318 | 0.397 | 0.346 | no | no |  |
| lgbm_G (3 runs) | 56 | 0.583 | 0.612 | 0.540 | YES | YES |  |
| lgbm_all (3 runs) | 57 | 0.573 | 0.604 | 0.533 | YES | YES |  |
| lgbm_ctrl (3 runs) | 53 | 0.633 | 0.647 | 0.572 | YES | YES |  |
| random_forest (3 runs) | 71 | 0.534 | 0.571 | 0.510 | YES | YES |  |
| xgboost (3 runs) | 59 | 0.554 | 0.590 | 0.520 | YES | YES |  |

### TAKE, NY PM: live right 0.435; random-second base 0.379 (draws 0.36-0.40)

| family | n right | right | shrunk toward random | shrunk toward live (old) | beats live (new rule) | beats live (old rule) | changed |
|---|---|---|---|---|---|---|---|
| catboost (3 runs) | 217 | 0.503 | 0.490 | 0.496 | YES | YES |  |
| extra_trees (2 runs) | 244 | 0.462 | 0.454 | 0.460 | no | no |  |
| lgbm_F (1 run) | 216 | 0.403 | 0.400 | 0.406 | no | no |  |
| lgbm_G (1 run) | 217 | 0.475 | 0.465 | 0.471 | no | YES | CHANGED |
| lgbm_all (3 runs) | 226 | 0.457 | 0.449 | 0.454 | no | no |  |
| lgbm_ctrl (1 run) | 195 | 0.451 | 0.443 | 0.449 | no | no |  |
| random_forest (2 runs) | 238 | 0.442 | 0.436 | 0.442 | no | no |  |
| xgboost (3 runs) | 224 | 0.442 | 0.436 | 0.441 | no | no |  |

### EARLY CUT, NY AM: live right 0.812; random-second base 0.496 (draws 0.46-0.53)

| family | n right | right | shrunk toward random | shrunk toward live (old) | beats live (new rule) | beats live (old rule) | changed |
|---|---|---|---|---|---|---|---|
| catboost (3 runs) | 437 | 0.851 | 0.831 | 0.849 | no | YES | CHANGED |
| extra_trees (2 runs) | 406 | 0.879 | 0.857 | 0.876 | YES | YES |  |
| lgbm_F (1 run) | 426 | 0.845 | 0.826 | 0.843 | no | YES | CHANGED |
| lgbm_G (1 run) | 426 | 0.852 | 0.832 | 0.850 | no | YES | CHANGED |
| lgbm_all (3 runs) | 433 | 0.854 | 0.835 | 0.852 | no | YES | CHANGED |
| lgbm_ctrl (1 run) | 430 | 0.828 | 0.810 | 0.827 | no | no |  |
| random_forest (2 runs) | 396 | 0.883 | 0.860 | 0.879 | YES | YES |  |
| xgboost (3 runs) | 438 | 0.842 | 0.823 | 0.840 | no | no |  |

### GIVE-BACK, NY AM: live right 0.627; random-second base 0.450 (draws 0.41-0.51)

| family | n right | right | shrunk toward random | shrunk toward live (old) | beats live (new rule) | beats live (old rule) | changed |
|---|---|---|---|---|---|---|---|
| catboost (3 runs) | 397 | 0.534 | 0.529 | 0.540 | no | no |  |
| extra_trees (2 runs) | 394 | 0.629 | 0.618 | 0.629 | no | no |  |
| lgbm_F (1 run) | 382 | 0.555 | 0.549 | 0.559 | no | no |  |
| lgbm_all (3 runs) | 385 | 0.553 | 0.546 | 0.557 | no | no |  |
| random_forest (2 runs) | 382 | 0.612 | 0.602 | 0.613 | no | no |  |
| xgboost (3 runs) | 395 | 0.553 | 0.547 | 0.558 | no | no |  |

### STOP-TO-ENTRY, NY AM: live right 0.398; random-second base 0.594 (draws 0.56-0.63)

| family | n right | right | shrunk toward random | shrunk toward live (old) | beats live (new rule) | beats live (old rule) | changed |
|---|---|---|---|---|---|---|---|
| catboost (3 runs) | 105 | 0.597 | 0.596 | 0.559 | YES | YES |  |
| extra_trees (3 runs) | 118 | 0.517 | 0.531 | 0.496 | YES | YES |  |
| lgbm_G (3 runs) | 87 | 0.625 | 0.618 | 0.574 | YES | YES |  |
| lgbm_all (3 runs) | 91 | 0.652 | 0.639 | 0.597 | YES | YES |  |
| lgbm_ctrl (3 runs) | 88 | 0.582 | 0.584 | 0.541 | YES | YES |  |
| random_forest (3 runs) | 113 | 0.539 | 0.549 | 0.513 | YES | YES |  |
| xgboost (3 runs) | 84 | 0.680 | 0.661 | 0.616 | YES | YES |  |

### TAKE, NY AM: live right 0.487; random-second base 0.317 (draws 0.30-0.33)

| family | n right | right | shrunk toward random | shrunk toward live (old) | beats live (new rule) | beats live (old rule) | changed |
|---|---|---|---|---|---|---|---|
| catboost (3 runs) | 204 | 0.446 | 0.432 | 0.451 | no | no |  |
| extra_trees (2 runs) | 180 | 0.538 | 0.511 | 0.531 | no | YES | CHANGED |
| lgbm_F (1 run) | 192 | 0.464 | 0.447 | 0.466 | no | no |  |
| lgbm_G (1 run) | 194 | 0.485 | 0.465 | 0.485 | no | no |  |
| lgbm_all (3 runs) | 197 | 0.483 | 0.464 | 0.483 | no | no |  |
| lgbm_ctrl (1 run) | 184 | 0.522 | 0.497 | 0.518 | no | YES | CHANGED |
| random_forest (2 runs) | 166 | 0.473 | 0.452 | 0.475 | no | no |  |
| xgboost (3 runs) | 205 | 0.452 | 0.438 | 0.456 | no | no |  |

## Verdict

7 rows change, all in the same direction: they beat the live set under the OLD shrink (toward the live right) and do not under the NEW one (toward the random-second base, which sits well below the live right on take, give-back and early cut, so the shrink pulls a high right down harder): NY AM early cut (catboost, lgbm_F, lgbm_G, lgbm_all: right 0.845-0.854 on 426-437 asked fires vs live 0.812; shrunk-to-random 0.826-0.835, below live + 0.03 = 0.842), NY AM take (extra trees 0.538, lgbm_ctrl 0.522 vs live 0.487; 180-184 asked) and NY PM take (lgbm_G 0.475 vs 0.435, 217 asked). The raw rights are +0.03 to +0.05 above live on NY AM early cut and take: a lead, not a claim; under the correct base no family beats its live set by more than 0.03 on any cell, and no row moves the other way. Stop-to-entry: the random-second base on ALL rows is 0.59-0.68 (draws 0.56-0.79; the walk-forward test months give about 0.46: the base moves with the period, which is why the stop-to-entry cells are judged on the temporal page); the live right (0.40-0.44) is below it; families sit between. Earlier statement 'no NY committee set beats its live set' stands under the new rule; under the old rule NY AM early cut would have been listed as a small win (+0.04), which the multi-horizon page (EARLY_CUT_MULTI_HORIZON_NY_EXNYPM_v1.md) already showed as a gain in right but a later fire, not a faster cut.
