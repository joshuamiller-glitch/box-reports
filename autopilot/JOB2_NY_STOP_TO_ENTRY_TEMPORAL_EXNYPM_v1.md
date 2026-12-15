# JOB2_NY_STOP_TO_ENTRY_TEMPORAL_EXNYPM_v1: stop-to-entry (protect) retrain, walk-forward check (EX-NYPM, 15 Dec 2026)

## RESEARCH FINDING (not a change request): the live NY stop-to-entry set does not beat a random second on the unseen months

NY AM: the live set's right share among asked fires is 0.22-0.30 on the test months after the cuts 2026-02-19 and 2026-06-15, against about 0.46 for a RANDOM SECOND fired at the same rate (spread 0.24-0.58 over 5 draws): the live set sits below random. Two caveats: (1) "right" is measured only on asked fires, which have a high base rate (a random green second is right about 45% of the time), so the random row is high; (2) only 22-27 asked fires on NY AM (28-53 on the longer cut): small. At its own LOW rate (1.1 per 100 NY AM, 3.65 per 100 NY PM) the set is below the 5-per-100 firing floor, so there is nothing to compare at that rate. The retrained members (xgboost, lgbm_all, lgbm_ctrl, catboost) land inside the random-second spread: no retrain is built. Test period, per cut:

| session | cut | row | fire rate | asked fires | right (min-max over seeds / draws) |
|---|---|---|---|---|---|
| NY AM | 2026-02-19 | live protect set (stored out-of-fold) | live own rate (1.1 per 100) | 16 | 0.000 (0.00-0.00) |
| NY AM | 2026-02-19 | state_only | live own rate (1.1 per 100) | 6 | 0.000 (0.00-0.00) |
| NY AM | 2026-02-19 | random second | live own rate (1.1 per 100) | 4 | 0.383 (0.17-0.50) |
| NY AM | 2026-02-19 | lgbm_ctrl | live own rate (1.1 per 100) | 5 | 0.269 (0.00-0.67) |
| NY AM | 2026-02-19 | lgbm_all | live own rate (1.1 per 100) | 5 | 0.383 (0.17-0.75) |
| NY AM | 2026-02-19 | xgboost | live own rate (1.1 per 100) | 4 | 0.703 (0.50-0.80) |
| NY AM | 2026-02-19 | catboost | live own rate (1.1 per 100) | 4 | 0.467 (0.33-0.50) |
| NY AM | 2026-02-19 | live protect set (stored out-of-fold) | 10 per 100 (10.0 per 100) | 53 | 0.302 (0.30-0.30) |
| NY AM | 2026-02-19 | state_only | 10 per 100 (10.0 per 100) | 51 | 0.338 (0.30-0.37) |
| NY AM | 2026-02-19 | random second | 10 per 100 (10.0 per 100) | 35 | 0.463 (0.32-0.54) |
| NY AM | 2026-02-19 | lgbm_ctrl | 10 per 100 (10.0 per 100) | 35 | 0.315 (0.28-0.39) |
| NY AM | 2026-02-19 | lgbm_all | 10 per 100 (10.0 per 100) | 39 | 0.439 (0.40-0.47) |
| NY AM | 2026-02-19 | xgboost | 10 per 100 (10.0 per 100) | 38 | 0.464 (0.40-0.49) |
| NY AM | 2026-02-19 | catboost | 10 per 100 (10.0 per 100) | 39 | 0.522 (0.44-0.60) |
| NY AM | 2026-06-15 | live protect set (stored out-of-fold) | live own rate (1.1 per 100) | 8 | 0.125 (0.12-0.12) |
| NY AM | 2026-06-15 | state_only | live own rate (1.1 per 100) | 5 | 0.237 (0.17-0.40) |
| NY AM | 2026-06-15 | random second | live own rate (1.1 per 100) | 2 | 0.850 (0.25-1.00) |
| NY AM | 2026-06-15 | lgbm_ctrl | live own rate (1.1 per 100) | 4 | 0.340 (0.20-0.67) |
| NY AM | 2026-06-15 | lgbm_all | live own rate (1.1 per 100) | 3 | 0.550 (0.25-1.00) |
| NY AM | 2026-06-15 | xgboost | live own rate (1.1 per 100) | 3 | 0.330 (0.00-0.50) |
| NY AM | 2026-06-15 | catboost | live own rate (1.1 per 100) | 4 | 0.440 (0.20-0.67) |
| NY AM | 2026-06-15 | live protect set (stored out-of-fold) | 10 per 100 (10.0 per 100) | 27 | 0.222 (0.22-0.22) |
| NY AM | 2026-06-15 | state_only | 10 per 100 (10.0 per 100) | 32 | 0.289 (0.26-0.32) |
| NY AM | 2026-06-15 | random second | 10 per 100 (10.0 per 100) | 22 | 0.470 (0.24-0.58) |
| NY AM | 2026-06-15 | lgbm_ctrl | 10 per 100 (10.0 per 100) | 17 | 0.437 (0.35-0.56) |
| NY AM | 2026-06-15 | lgbm_all | 10 per 100 (10.0 per 100) | 21 | 0.457 (0.42-0.50) |
| NY AM | 2026-06-15 | xgboost | 10 per 100 (10.0 per 100) | 18 | 0.493 (0.42-0.62) |
| NY AM | 2026-06-15 | catboost | 10 per 100 (10.0 per 100) | 22 | 0.500 (0.39-0.64) |
| NY PM | 2026-02-19 | live protect set (stored out-of-fold) | live own rate (3.6 per 100) | 11 | 0.455 (0.45-0.45) |
| NY PM | 2026-02-19 | state_only | live own rate (3.6 per 100) | 16 | 0.205 (0.19-0.25) |
| NY PM | 2026-02-19 | random second | live own rate (3.6 per 100) | 7 | 0.541 (0.40-0.83) |
| NY PM | 2026-02-19 | lgbm_ctrl | live own rate (3.6 per 100) | 12 | 0.428 (0.36-0.55) |
| NY PM | 2026-02-19 | lgbm_all | live own rate (3.6 per 100) | 12 | 0.573 (0.40-0.64) |
| NY PM | 2026-02-19 | xgboost | live own rate (3.6 per 100) | 11 | 0.401 (0.25-0.64) |
| NY PM | 2026-02-19 | catboost | live own rate (3.6 per 100) | 15 | 0.467 (0.38-0.53) |
| NY PM | 2026-02-19 | live protect set (stored out-of-fold) | 10 per 100 (9.9 per 100) | 28 | 0.464 (0.46-0.46) |
| NY PM | 2026-02-19 | state_only | 10 per 100 (9.9 per 100) | 35 | 0.402 (0.38-0.42) |
| NY PM | 2026-02-19 | random second | 10 per 100 (9.9 per 100) | 18 | 0.621 (0.44-0.84) |
| NY PM | 2026-02-19 | lgbm_ctrl | 10 per 100 (9.9 per 100) | 23 | 0.699 (0.59-0.82) |
| NY PM | 2026-02-19 | lgbm_all | 10 per 100 (9.9 per 100) | 25 | 0.519 (0.46-0.58) |
| NY PM | 2026-02-19 | xgboost | 10 per 100 (9.9 per 100) | 25 | 0.509 (0.42-0.58) |
| NY PM | 2026-02-19 | catboost | 10 per 100 (9.9 per 100) | 30 | 0.508 (0.45-0.62) |
| NY PM | 2026-06-15 | live protect set (stored out-of-fold) | live own rate (3.6 per 100) | 4 | 0.250 (0.25-0.25) |
| NY PM | 2026-06-15 | state_only | live own rate (3.6 per 100) | 11 | 0.192 (0.17-0.25) |
| NY PM | 2026-06-15 | random second | live own rate (3.6 per 100) | 3 | 0.580 (0.40-0.67) |
| NY PM | 2026-06-15 | lgbm_ctrl | live own rate (3.6 per 100) | 5 | 0.447 (0.25-0.75) |
| NY PM | 2026-06-15 | lgbm_all | live own rate (3.6 per 100) | 8 | 0.368 (0.30-0.50) |
| NY PM | 2026-06-15 | xgboost | live own rate (3.6 per 100) | 7 | 0.386 (0.22-0.50) |
| NY PM | 2026-06-15 | catboost | live own rate (3.6 per 100) | 8 | 0.388 (0.25-0.44) |
| NY PM | 2026-06-15 | live protect set (stored out-of-fold) | 10 per 100 (9.7 per 100) | 15 | 0.333 (0.33-0.33) |
| NY PM | 2026-06-15 | state_only | 10 per 100 (9.7 per 100) | 20 | 0.379 (0.32-0.44) |
| NY PM | 2026-06-15 | random second | 10 per 100 (9.7 per 100) | 8 | 0.614 (0.33-0.80) |
| NY PM | 2026-06-15 | lgbm_ctrl | 10 per 100 (9.7 per 100) | 12 | 0.679 (0.64-0.75) |
| NY PM | 2026-06-15 | lgbm_all | 10 per 100 (9.7 per 100) | 14 | 0.475 (0.36-0.75) |
| NY PM | 2026-06-15 | xgboost | 10 per 100 (9.7 per 100) | 15 | 0.470 (0.35-0.67) |
| NY PM | 2026-06-15 | catboost | 10 per 100 (9.7 per 100) | 16 | 0.493 (0.33-0.60) |

Details per scope (last six months, since 2026-11-01), cost / benefit and median second follow below. The same random-second check for the other live NY sets is in JOB2_NY_LIVE_SETS_VS_RANDOM_EXNYPM_v1.md.

Set: NY stop-to-entry (V1 protect_v0c layout: ask at a green second, K = 5 consecutive seconds, once per trade). Walk-forward: train on trades with entry night before the cut, test on nights from the cut; cuts 2026-02-19 and 2026-06-15. Models trained on the live label (ygb) on every 25th second of the training trades. Families on this page: xgboost, lgbm_all (live inputs + momentum G + first-passage F), lgbm_ctrl (live inputs only), catboost, state_only (path state only), 5 seeds each = 5 model families here, 14 over the whole JOB2 grid. Fire rate matched in the test period to (a) the live set's own LOW rate (NY AM 1.1 per 100, NY PM 3.65 per 100: BELOW the 5-per-100 floor) and (b) 10 per 100. Reference rows: the LIVE set (its stored out-of-fold scores: month folds, not walk-forward, a mild advantage to live) and RANDOM SECOND (random scores at the same rate, 5 draws). Right = protect_right share among ASKED fires (n shown; fires with one lot open are not asked). Shrunk k = 25 toward 0.45 (approx. asked-second base rate). Cost = fired trades that were later target trades; benefit = fired trades that were later full stops (bare replay). Median second after the fill. Spread = min-max over seeds. No profit tables.

### NY AM, cut 2026-02-19, fire rate: live own rate, scope: test period (1506 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 16 | 1.1 | 16 | 0.000 (0.00-0.00) | 0.274 | 7 | 5 | 492 |
| random second | 16 | 1.1 | 4 | 0.383 (0.17-0.50) | 0.442 | 7 | 0 | 604 |
| state_only | 16 | 1.1 | 6 | 0.000 (0.00-0.00) | 0.358 | 12 | 1 | 223 |
| lgbm_ctrl | 16 | 1.1 | 5 | 0.269 (0.00-0.67) | 0.420 | 11 | 4 | 148 |
| lgbm_all | 16 | 1.1 | 5 | 0.383 (0.17-0.75) | 0.439 | 14 | 1 | 176 |
| xgboost | 16 | 1.1 | 4 | 0.703 (0.50-0.80) | 0.486 | 12 | 2 | 146 |
| catboost | 16 | 1.1 | 4 | 0.467 (0.33-0.50) | 0.452 | 13 | 2 | 124 |

### NY AM, cut 2026-02-19, fire rate: live own rate, scope: last six months (from 2026-06-14) (851 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 6 | 0.7 | 6 | 0.000 (0.00-0.00) | 0.363 | 2 | 2 | 866 |
| random second | 7 | 0.8 | 2 | 0.800 (0.20-1.00) | 0.471 | 3 | 0 | 594 |
| state_only | 8 | 0.8 | 2 | 0.000 (0.00-0.00) | 0.417 | 6 | 0 | 208 |
| lgbm_ctrl | 7 | 0.8 | 2 | 0.250 (0.00-1.00) | 0.434 | 5 | 0 | 157 |
| lgbm_all | 7 | 0.8 | 1 | 0.600 (0.00-1.00) | 0.458 | 6 | 1 | 191 |
| xgboost | 8 | 1.1 | 2 | 0.700 (0.50-1.00) | 0.465 | 7 | 1 | 140 |
| catboost | 11 | 1.4 | 2 | 0.767 (0.33-1.00) | 0.469 | 9 | 1 | 108 |

### NY AM, cut 2026-02-19, fire rate: live own rate, scope: since 2026-11-01 (84 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 0 | 0.0 | 0 | - | - | 0 | 0 | 0 |
| random second | 0 | 0.0 | 0 | - | - | 0 | 0 | 0 |
| state_only | 0 | 0.0 | 0 | - | - | 0 | 0 | 0 |
| lgbm_ctrl | 1 | 1.2 | 0 | 0.000 (0.00-0.00) | 0.446 | 0 | 0 | 260 |
| lgbm_all | 0 | 0.0 | 0 | - | - | 0 | 0 | 0 |
| xgboost | 0 | 0.0 | 0 | - | - | 0 | 0 | 0 |
| catboost | 0 | 0.0 | 0 | - | - | 0 | 0 | 0 |

### NY AM, cut 2026-02-19, fire rate: 10 per 100, scope: test period (1506 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 150 | 10.0 | 53 | 0.302 (0.30-0.30) | 0.349 | 91 | 22 | 149 |
| random second | 150 | 10.0 | 35 | 0.463 (0.32-0.54) | 0.457 | 74 | 11 | 499 |
| state_only | 150 | 10.0 | 51 | 0.338 (0.30-0.37) | 0.375 | 92 | 16 | 158 |
| lgbm_ctrl | 150 | 10.0 | 35 | 0.315 (0.28-0.39) | 0.372 | 116 | 15 | 114 |
| lgbm_all | 150 | 10.0 | 39 | 0.439 (0.40-0.47) | 0.443 | 115 | 20 | 131 |
| xgboost | 150 | 10.0 | 38 | 0.464 (0.40-0.49) | 0.459 | 114 | 22 | 134 |
| catboost | 150 | 10.0 | 39 | 0.522 (0.44-0.60) | 0.494 | 111 | 25 | 135 |

### NY AM, cut 2026-02-19, fire rate: 10 per 100, scope: last six months (from 2026-06-14) (851 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 82 | 9.6 | 27 | 0.185 (0.19-0.19) | 0.312 | 50 | 8 | 160 |
| random second | 76 | 8.2 | 21 | 0.487 (0.26-0.62) | 0.467 | 35 | 7 | 478 |
| state_only | 78 | 9.2 | 28 | 0.296 (0.24-0.33) | 0.369 | 45 | 8 | 158 |
| lgbm_ctrl | 92 | 10.8 | 18 | 0.199 (0.15-0.24) | 0.344 | 74 | 7 | 124 |
| lgbm_all | 90 | 10.1 | 21 | 0.448 (0.40-0.53) | 0.449 | 72 | 10 | 131 |
| xgboost | 87 | 10.3 | 19 | 0.420 (0.32-0.50) | 0.437 | 70 | 10 | 131 |
| catboost | 86 | 9.9 | 19 | 0.458 (0.38-0.53) | 0.454 | 66 | 13 | 141 |

### NY AM, cut 2026-02-19, fire rate: 10 per 100, scope: since 2026-11-01 (84 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 5 | 6.0 | 3 | 0.000 (0.00-0.00) | 0.402 | 0 | 0 | 166 |
| random second | 2 | 1.2 | 0 | 0.000 (0.00-0.00) | 0.446 | 0 | 0 | 202 |
| state_only | 4 | 6.0 | 1 | 0.000 (0.00-0.00) | 0.426 | 0 | 0 | 90 |
| lgbm_ctrl | 6 | 7.1 | 0 | 0.000 (0.00-0.00) | 0.446 | 0 | 0 | 69 |
| lgbm_all | 0 | 0.0 | 0 | - | - | 0 | 0 | 0 |
| xgboost | 0 | 0.0 | 0 | - | - | 0 | 0 | 0 |
| catboost | 0 | 0.0 | 0 | - | - | 0 | 0 | 0 |

### NY AM, cut 2026-06-15, fire rate: live own rate, scope: test period (851 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 9 | 1.1 | 8 | 0.125 (0.12-0.12) | 0.371 | 5 | 2 | 670 |
| random second | 9 | 1.1 | 2 | 0.850 (0.25-1.00) | 0.480 | 4 | 0 | 533 |
| state_only | 9 | 1.1 | 5 | 0.237 (0.17-0.40) | 0.413 | 6 | 1 | 279 |
| lgbm_ctrl | 9 | 1.1 | 4 | 0.340 (0.20-0.67) | 0.435 | 6 | 2 | 101 |
| lgbm_all | 9 | 1.1 | 3 | 0.550 (0.25-1.00) | 0.461 | 7 | 2 | 77 |
| xgboost | 9 | 1.1 | 3 | 0.330 (0.00-0.50) | 0.437 | 7 | 2 | 101 |
| catboost | 9 | 1.1 | 4 | 0.440 (0.20-0.67) | 0.449 | 6 | 3 | 135 |

### NY AM, cut 2026-06-15, fire rate: live own rate, scope: last six months (from 2026-06-14) (851 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 9 | 1.1 | 8 | 0.125 (0.12-0.12) | 0.371 | 5 | 2 | 670 |
| random second | 9 | 1.1 | 2 | 0.850 (0.25-1.00) | 0.480 | 4 | 0 | 533 |
| state_only | 9 | 1.1 | 5 | 0.237 (0.17-0.40) | 0.413 | 6 | 1 | 279 |
| lgbm_ctrl | 9 | 1.1 | 4 | 0.340 (0.20-0.67) | 0.435 | 6 | 2 | 101 |
| lgbm_all | 9 | 1.1 | 3 | 0.550 (0.25-1.00) | 0.461 | 7 | 2 | 77 |
| xgboost | 9 | 1.1 | 3 | 0.330 (0.00-0.50) | 0.437 | 7 | 2 | 101 |
| catboost | 9 | 1.1 | 4 | 0.440 (0.20-0.67) | 0.449 | 6 | 3 | 135 |

### NY AM, cut 2026-06-15, fire rate: live own rate, scope: since 2026-11-01 (84 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 0 | 0.0 | 0 | - | - | 0 | 0 | 0 |
| random second | 0 | 0.0 | 0 | - | - | 0 | 0 | 0 |
| state_only | 0 | 0.0 | 0 | 0.000 (0.00-0.00) | 0.446 | 0 | 0 | 116 |
| lgbm_ctrl | 1 | 1.2 | 0 | - | - | 0 | 0 | 88 |
| lgbm_all | 0 | 0.0 | 0 | - | - | 0 | 0 | 0 |
| xgboost | 0 | 0.0 | 0 | - | - | 0 | 0 | 0 |
| catboost | 0 | 0.0 | 0 | - | - | 0 | 0 | 0 |

### NY AM, cut 2026-06-15, fire rate: 10 per 100, scope: test period (851 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 85 | 10.0 | 27 | 0.222 (0.22-0.22) | 0.332 | 51 | 8 | 157 |
| random second | 85 | 10.0 | 22 | 0.470 (0.24-0.58) | 0.459 | 40 | 7 | 450 |
| state_only | 85 | 10.0 | 32 | 0.289 (0.26-0.32) | 0.360 | 51 | 12 | 141 |
| lgbm_ctrl | 85 | 10.0 | 17 | 0.437 (0.35-0.56) | 0.445 | 65 | 11 | 79 |
| lgbm_all | 85 | 10.0 | 21 | 0.457 (0.42-0.50) | 0.453 | 66 | 13 | 88 |
| xgboost | 85 | 10.0 | 18 | 0.493 (0.42-0.62) | 0.468 | 67 | 12 | 89 |
| catboost | 85 | 10.0 | 22 | 0.500 (0.39-0.64) | 0.473 | 63 | 15 | 86 |

### NY AM, cut 2026-06-15, fire rate: 10 per 100, scope: last six months (from 2026-06-14) (851 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 85 | 10.0 | 27 | 0.222 (0.22-0.22) | 0.332 | 51 | 8 | 157 |
| random second | 85 | 10.0 | 22 | 0.470 (0.24-0.58) | 0.459 | 40 | 7 | 450 |
| state_only | 85 | 10.0 | 32 | 0.289 (0.26-0.32) | 0.360 | 51 | 12 | 141 |
| lgbm_ctrl | 85 | 10.0 | 17 | 0.437 (0.35-0.56) | 0.445 | 65 | 11 | 79 |
| lgbm_all | 85 | 10.0 | 21 | 0.457 (0.42-0.50) | 0.453 | 66 | 13 | 88 |
| xgboost | 85 | 10.0 | 18 | 0.493 (0.42-0.62) | 0.468 | 67 | 12 | 89 |
| catboost | 85 | 10.0 | 22 | 0.500 (0.39-0.64) | 0.473 | 63 | 15 | 86 |

### NY AM, cut 2026-06-15, fire rate: 10 per 100, scope: since 2026-11-01 (84 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 5 | 6.0 | 1 | 0.000 (0.00-0.00) | 0.433 | 0 | 0 | 72 |
| random second | 2 | 2.4 | 0 | 0.000 (0.00-0.00) | 0.446 | 0 | 0 | 160 |
| state_only | 5 | 6.0 | 1 | 0.000 (0.00-0.00) | 0.433 | 0 | 0 | 48 |
| lgbm_ctrl | 5 | 4.8 | 0 | - | - | 0 | 0 | 41 |
| lgbm_all | 0 | 0.0 | 0 | - | - | 0 | 0 | 0 |
| xgboost | 0 | 0.0 | 0 | - | - | 0 | 0 | 0 |
| catboost | 0 | 0.0 | 0 | - | - | 0 | 0 | 0 |

### NY PM, cut 2026-02-19, fire rate: live own rate, scope: test period (618 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 22 | 3.6 | 11 | 0.455 (0.45-0.45) | 0.451 | 5 | 3 | 475 |
| random second | 22 | 3.6 | 7 | 0.541 (0.40-0.83) | 0.469 | 6 | 2 | 1480 |
| state_only | 22 | 3.6 | 16 | 0.205 (0.19-0.25) | 0.356 | 4 | 5 | 1212 |
| lgbm_ctrl | 22 | 3.6 | 12 | 0.428 (0.36-0.55) | 0.443 | 7 | 3 | 794 |
| lgbm_all | 22 | 3.6 | 12 | 0.573 (0.40-0.64) | 0.491 | 5 | 3 | 610 |
| xgboost | 22 | 3.6 | 11 | 0.401 (0.25-0.64) | 0.435 | 6 | 2 | 642 |
| catboost | 22 | 3.6 | 15 | 0.467 (0.38-0.53) | 0.457 | 3 | 3 | 600 |

### NY PM, cut 2026-02-19, fire rate: live own rate, scope: last six months (from 2026-06-14) (359 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 11 | 3.1 | 3 | 0.000 (0.00-0.00) | 0.402 | 3 | 0 | 498 |
| random second | 10 | 2.8 | 2 | 0.580 (0.40-1.00) | 0.461 | 3 | 1 | 1222 |
| state_only | 14 | 3.9 | 10 | 0.297 (0.25-0.33) | 0.406 | 3 | 3 | 712 |
| lgbm_ctrl | 14 | 3.3 | 8 | 0.470 (0.33-0.57) | 0.455 | 4 | 1 | 816 |
| lgbm_all | 14 | 3.6 | 7 | 0.582 (0.33-0.71) | 0.480 | 4 | 1 | 397 |
| xgboost | 15 | 3.6 | 6 | 0.288 (0.14-0.50) | 0.418 | 4 | 0 | 469 |
| catboost | 12 | 4.2 | 9 | 0.408 (0.36-0.50) | 0.439 | 3 | 0 | 604 |

### NY PM, cut 2026-02-19, fire rate: live own rate, scope: since 2026-11-01 (55 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 2 | 3.6 | 0 | - | - | 0 | 0 | 550 |
| random second | 1 | 3.6 | 0 | 1.000 (1.00-1.00) | 0.454 | 0 | 0 | 1106 |
| state_only | 2 | 1.8 | 1 | 0.000 (0.00-0.00) | 0.439 | 0 | 0 | 1024 |
| lgbm_ctrl | 3 | 1.8 | 2 | 0.500 (0.00-1.00) | 0.454 | 0 | 0 | 1135 |
| lgbm_all | 5 | 7.3 | 3 | 0.600 (0.50-0.67) | 0.468 | 0 | 0 | 253 |
| xgboost | 4 | 7.3 | 1 | 0.333 (0.00-1.00) | 0.447 | 0 | 0 | 264 |
| catboost | 2 | 3.6 | 1 | 0.583 (0.00-1.00) | 0.456 | 0 | 0 | 400 |

### NY PM, cut 2026-02-19, fire rate: 10 per 100, scope: test period (618 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 61 | 9.9 | 28 | 0.464 (0.46-0.46) | 0.458 | 6 | 11 | 381 |
| random second | 61 | 9.9 | 18 | 0.621 (0.44-0.84) | 0.521 | 15 | 8 | 1146 |
| state_only | 61 | 9.9 | 35 | 0.402 (0.38-0.42) | 0.422 | 12 | 12 | 618 |
| lgbm_ctrl | 61 | 9.9 | 23 | 0.699 (0.59-0.82) | 0.568 | 16 | 10 | 482 |
| lgbm_all | 61 | 9.9 | 25 | 0.519 (0.46-0.58) | 0.484 | 12 | 9 | 480 |
| xgboost | 61 | 9.9 | 25 | 0.509 (0.42-0.58) | 0.480 | 11 | 10 | 488 |
| catboost | 61 | 9.9 | 30 | 0.508 (0.45-0.62) | 0.482 | 11 | 10 | 516 |

### NY PM, cut 2026-02-19, fire rate: 10 per 100, scope: last six months (from 2026-06-14) (359 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 33 | 9.2 | 15 | 0.333 (0.33-0.33) | 0.406 | 3 | 5 | 412 |
| random second | 34 | 8.1 | 8 | 0.627 (0.30-0.80) | 0.494 | 10 | 3 | 1066 |
| state_only | 38 | 10.6 | 20 | 0.490 (0.48-0.50) | 0.468 | 7 | 5 | 606 |
| lgbm_ctrl | 37 | 10.3 | 12 | 0.724 (0.62-0.83) | 0.540 | 11 | 3 | 342 |
| lgbm_all | 37 | 10.3 | 14 | 0.597 (0.54-0.69) | 0.503 | 8 | 4 | 399 |
| xgboost | 39 | 11.4 | 14 | 0.521 (0.38-0.60) | 0.475 | 7 | 5 | 411 |
| catboost | 35 | 8.6 | 17 | 0.440 (0.35-0.50) | 0.446 | 7 | 4 | 597 |

### NY PM, cut 2026-02-19, fire rate: 10 per 100, scope: since 2026-11-01 (55 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 3 | 5.5 | 0 | - | - | 0 | 0 | 353 |
| random second | 4 | 9.1 | 0 | 1.000 (1.00-1.00) | 0.454 | 0 | 0 | 780 |
| state_only | 3 | 5.5 | 2 | 0.500 (0.50-0.50) | 0.454 | 0 | 0 | 189 |
| lgbm_ctrl | 10 | 18.2 | 3 | 0.733 (0.67-1.00) | 0.480 | 0 | 0 | 266 |
| lgbm_all | 11 | 20.0 | 3 | 0.933 (0.67-1.00) | 0.496 | 0 | 0 | 230 |
| xgboost | 12 | 23.6 | 2 | 0.867 (0.33-1.00) | 0.481 | 0 | 0 | 193 |
| catboost | 5 | 10.9 | 2 | 0.458 (0.00-0.67) | 0.451 | 0 | 0 | 369 |

### NY PM, cut 2026-06-15, fire rate: live own rate, scope: test period (359 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 13 | 3.6 | 4 | 0.250 (0.25-0.25) | 0.422 | 3 | 0 | 498 |
| random second | 13 | 3.6 | 3 | 0.580 (0.40-0.67) | 0.465 | 4 | 1 | 1479 |
| state_only | 13 | 3.6 | 11 | 0.192 (0.17-0.25) | 0.369 | 3 | 2 | 1135 |
| lgbm_ctrl | 13 | 3.6 | 5 | 0.447 (0.25-0.75) | 0.449 | 2 | 1 | 523 |
| lgbm_all | 13 | 3.6 | 8 | 0.368 (0.30-0.50) | 0.430 | 3 | 1 | 542 |
| xgboost | 13 | 3.6 | 7 | 0.386 (0.22-0.50) | 0.436 | 2 | 1 | 491 |
| catboost | 13 | 3.6 | 8 | 0.388 (0.25-0.44) | 0.435 | 2 | 1 | 542 |

### NY PM, cut 2026-06-15, fire rate: live own rate, scope: last six months (from 2026-06-14) (359 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 13 | 3.6 | 4 | 0.250 (0.25-0.25) | 0.422 | 3 | 0 | 498 |
| random second | 13 | 3.6 | 3 | 0.580 (0.40-0.67) | 0.465 | 4 | 1 | 1479 |
| state_only | 13 | 3.6 | 11 | 0.192 (0.17-0.25) | 0.369 | 3 | 2 | 1135 |
| lgbm_ctrl | 13 | 3.6 | 5 | 0.447 (0.25-0.75) | 0.449 | 2 | 1 | 523 |
| lgbm_all | 13 | 3.6 | 8 | 0.368 (0.30-0.50) | 0.430 | 3 | 1 | 542 |
| xgboost | 13 | 3.6 | 7 | 0.386 (0.22-0.50) | 0.436 | 2 | 1 | 491 |
| catboost | 13 | 3.6 | 8 | 0.388 (0.25-0.44) | 0.435 | 2 | 1 | 542 |

### NY PM, cut 2026-06-15, fire rate: live own rate, scope: since 2026-11-01 (55 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 2 | 3.6 | 0 | - | - | 0 | 0 | 550 |
| random second | 1 | 3.6 | 0 | 1.000 (1.00-1.00) | 0.454 | 0 | 0 | 960 |
| state_only | 2 | 3.6 | 1 | 0.000 (0.00-0.00) | 0.436 | 0 | 0 | 1032 |
| lgbm_ctrl | 1 | 3.6 | 0 | 0.000 (0.00-0.00) | 0.446 | 0 | 0 | 767 |
| lgbm_all | 1 | 3.6 | 1 | 0.000 (0.00-0.00) | 0.436 | 0 | 0 | 825 |
| xgboost | 2 | 3.6 | 1 | 0.000 (0.00-0.00) | 0.436 | 0 | 0 | 600 |
| catboost | 1 | 1.8 | 1 | 0.250 (0.00-1.00) | 0.444 | 0 | 0 | 1160 |

### NY PM, cut 2026-06-15, fire rate: 10 per 100, scope: test period (359 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 35 | 9.7 | 15 | 0.333 (0.33-0.33) | 0.406 | 4 | 5 | 384 |
| random second | 35 | 9.7 | 8 | 0.614 (0.33-0.80) | 0.491 | 10 | 3 | 1066 |
| state_only | 35 | 9.7 | 20 | 0.379 (0.32-0.44) | 0.418 | 6 | 6 | 440 |
| lgbm_ctrl | 35 | 9.7 | 12 | 0.679 (0.64-0.75) | 0.526 | 7 | 3 | 414 |
| lgbm_all | 35 | 9.7 | 14 | 0.475 (0.36-0.75) | 0.459 | 5 | 4 | 416 |
| xgboost | 35 | 9.7 | 15 | 0.470 (0.35-0.67) | 0.458 | 6 | 5 | 407 |
| catboost | 35 | 9.7 | 16 | 0.493 (0.33-0.60) | 0.467 | 7 | 3 | 542 |

### NY PM, cut 2026-06-15, fire rate: 10 per 100, scope: last six months (from 2026-06-14) (359 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 35 | 9.7 | 15 | 0.333 (0.33-0.33) | 0.406 | 4 | 5 | 384 |
| random second | 35 | 9.7 | 8 | 0.614 (0.33-0.80) | 0.491 | 10 | 3 | 1066 |
| state_only | 35 | 9.7 | 20 | 0.379 (0.32-0.44) | 0.418 | 6 | 6 | 440 |
| lgbm_ctrl | 35 | 9.7 | 12 | 0.679 (0.64-0.75) | 0.526 | 7 | 3 | 414 |
| lgbm_all | 35 | 9.7 | 14 | 0.475 (0.36-0.75) | 0.459 | 5 | 4 | 416 |
| xgboost | 35 | 9.7 | 15 | 0.470 (0.35-0.67) | 0.458 | 6 | 5 | 407 |
| catboost | 35 | 9.7 | 16 | 0.493 (0.33-0.60) | 0.467 | 7 | 3 | 542 |

### NY PM, cut 2026-06-15, fire rate: 10 per 100, scope: since 2026-11-01 (55 test trades)

| row | fires | per 100 trades | asked fires | right (min-max over seeds) | shrunk k 25 | target trades fired (cost) | full stops fired (benefit) | median second |
|---|---|---|---|---|---|---|---|---|
| live protect set (stored out-of-fold) | 3 | 5.5 | 0 | - | - | 0 | 0 | 353 |
| random second | 4 | 9.1 | 0 | 1.000 (1.00-1.00) | 0.454 | 0 | 0 | 780 |
| state_only | 3 | 5.5 | 2 | 0.400 (0.00-0.50) | 0.446 | 0 | 0 | 187 |
| lgbm_ctrl | 6 | 10.9 | 2 | 1.000 (1.00-1.00) | 0.487 | 0 | 0 | 280 |
| lgbm_all | 7 | 10.9 | 2 | 0.433 (0.00-1.00) | 0.449 | 0 | 0 | 195 |
| xgboost | 5 | 7.3 | 1 | 0.500 (0.00-1.00) | 0.452 | 0 | 0 | 258 |
| catboost | 4 | 5.5 | 2 | 0.633 (0.00-1.00) | 0.462 | 0 | 0 | 397 |

## Verdict

The retrained members do NOT beat the RANDOM-SECOND row on the walk-forward split (see the 10-per-100 test-period tables): the random-second right share is about the base rate of an asked second (0.45 +- 0.10 over draws) and the models land at the same level (NY AM 0.40-0.50; the best NY PM control model 0.65-0.82 on only 12-23 asked fires, against random draws of 0.33-0.84). The earlier gain over the live set came from the live set being BELOW random second (NY AM 0.22-0.30 vs about 0.45): no scorer beats picking a random green second here. No retrained stop-to-entry set is built; the live set at its own rate is below the 5-per-100 floor. Script /mnt/l2/l2vast/_exnypm_box1/q/stop_temporal.py, results in results_temporal/.

