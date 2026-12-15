# JOB 2 (order 1748Z / 1753Z): NY committee questions, retrains with the momentum / first-passage inputs and the sweep families (EX-NYPM, 15 Dec 2026)

One family x session x question per worker (queue + dispatcher, explicit pids). Questions: TAKE (take_v1 table, label ygb), GIVE-BACK (giveback_v1 table, ygb), STOP-TO-ENTRY (protect_v0c table, ygb as the live set was trained), EARLY CUT (cut3_v0b table, hazard label h300). Inputs: the live path inputs + DS_/RG_ ("control"), + EX-GATE momentum G1-G6, + first-passage / regime F (all new inputs where stated; momentum rows exist to 2026-11-05, missing = NaN). Folds: month index mod 5, out-of-fold, trained on every 25th (50th for the slow families) row of the training folds; AUC on every 5th row (fast families: every row); "live" = the stored out-of-fold committee scores of the live set on the same rows. FIRES: the member score is cut so the first-fire share of trades equals the live set's own LOW rate (or 0.10 where that is lower), K = 5 consecutive seconds, once per trade; right = EX-GATE V1 right column (take: take_right; give-back: the set's own label rest < 0; stop-to-entry: protect_right (asked above entry only); early cut: cut_right), exit counted. Shrunk k = 25 = (right x n + live right x 25) / (n + 25). Last six months = trade nights from 2026-06-14. No profit tables. A set is replaced only if the new one beats the live one on right AND is not worse on AUC (last six months row).

### TAKE, NY PM (live set at the same rate: 15.9 fires per 100 trades, right 0.435, last six months 0.44; AUC 0.61 / last six months 0.663)

| family | AUC | AUC last six months | fires per 100 trades | right | shrunk (k 25) | right last six months | median fire second |
|---|---|---|---|---|---|---|---|
| logistic | 0.632 | 0.635 |  |  |  |  |  |
| additive (spline) logistic | 0.625 | 0.633 |  |  |  |  |  |
| LightGBM, control inputs | 0.613 | 0.595 | 15.9 | 0.451 | 0.449 | 0.308 | 824 |
| CatBoost | 0.610 | 0.552 | 15.9 | 0.486 | 0.481 | 0.500 | 762 |
| LightGBM + momentum G1-G6 | 0.609 | 0.622 | 15.9 | 0.475 | 0.471 | 0.358 | 756 |
| LightGBM + first-passage / regime | 0.603 | 0.580 | 15.9 | 0.403 | 0.406 | 0.277 | 772 |
| LightGBM + all new inputs | 0.602 | 0.603 | 15.9 | 0.449 | 0.448 | 0.385 | 785 |
| kNN (100, distance weighted) | 0.596 | 0.620 |  |  |  |  |  |
| SVM RBF (12k rows) | 0.596 | 0.602 |  |  |  |  |  |
| XGBoost | 0.592 | 0.569 | 15.9 | 0.457 | 0.455 | 0.396 | 661 |
| MLP (64,32) | 0.578 | 0.582 |  |  |  |  |  |
| GRU (12 steps x 5 rows, hidden 96, no momentum inputs) | 0.576 | 0.599 |  |  |  |  |  |
| GRU (48 steps x 5 rows, hidden 48, no momentum inputs) | 0.574 | 0.552 |  |  |  |  |  |
| GRU (36 steps x 5 rows, hidden 96, no momentum inputs) | 0.566 | 0.577 |  |  |  |  |  |
| GRU (24 steps x 5 rows, no momentum inputs) | 0.557 | 0.524 |  |  |  |  |  |
| GRU (24 steps x 5 rows, hidden 48, no momentum inputs) | 0.557 | 0.524 |  |  |  |  |  |

### TAKE, NY AM (live set at the same rate: 11.0 fires per 100 trades, right 0.487, last six months 0.508; AUC 0.617 / last six months 0.615)

| family | AUC | AUC last six months | fires per 100 trades | right | shrunk (k 25) | right last six months | median fire second |
|---|---|---|---|---|---|---|---|
| LightGBM + first-passage / regime | 0.612 | 0.590 | 11.0 | 0.464 | 0.466 | 0.433 | 487 |
| LightGBM, control inputs | 0.609 | 0.597 | 11.0 | 0.522 | 0.518 | 0.500 | 499 |
| logistic | 0.608 | 0.599 |  |  |  |  |  |
| LightGBM + all new inputs | 0.607 | 0.593 | 11.0 | 0.512 | 0.510 | 0.481 | 482 |
| XGBoost | 0.603 | 0.605 | 11.0 | 0.469 | 0.471 | 0.491 | 509 |
| CatBoost | 0.600 | 0.586 | 11.0 | 0.451 | 0.455 | 0.380 | 474 |
| LightGBM + momentum G1-G6 | 0.596 | 0.584 | 11.0 | 0.485 | 0.485 | 0.509 | 482 |
| additive (spline) logistic | 0.590 | 0.578 |  |  |  |  |  |
| GRU (12 steps x 5 rows, hidden 96, no momentum inputs) | 0.585 | 0.575 |  |  |  |  |  |
| GRU (48 steps x 5 rows, hidden 48, no momentum inputs) | 0.582 | 0.572 |  |  |  |  |  |
| GRU (36 steps x 5 rows, hidden 96, no momentum inputs) | 0.581 | 0.592 |  |  |  |  |  |
| SVM RBF (12k rows) | 0.572 | 0.598 |  |  |  |  |  |
| GRU (24 steps x 5 rows, hidden 48, no momentum inputs) | 0.567 | 0.573 |  |  |  |  |  |
| GRU (24 steps x 5 rows, no momentum inputs) | 0.567 | 0.573 |  |  |  |  |  |
| kNN (100, distance weighted) | 0.559 | 0.615 |  |  |  |  |  |
| MLP (64,32) | 0.555 | 0.537 |  |  |  |  |  |

### GIVE-BACK, NY PM (live set at the same rate: 11.3 fires per 100 trades, right 0.679, last six months 0.66; AUC 0.679 / last six months 0.72)

| family | AUC | AUC last six months | fires per 100 trades | right | shrunk (k 25) | right last six months | median fire second |
|---|---|---|---|---|---|---|---|
| additive (spline) logistic | 0.672 | 0.706 |  |  |  |  |  |
| logistic | 0.666 | 0.667 |  |  |  |  |  |
| XGBoost | 0.627 | 0.684 | 11.3 | 0.574 | 0.586 | 0.605 | 484 |
| kNN (100, distance weighted) | 0.624 | 0.654 |  |  |  |  |  |
| LightGBM + first-passage / regime | 0.621 | 0.704 | 11.3 | 0.576 | 0.589 | 0.628 | 488 |
| SVM RBF (12k rows) | 0.619 | 0.645 |  |  |  |  |  |
| LightGBM + all new inputs | 0.618 | 0.692 | 11.3 | 0.553 | 0.569 | 0.469 | 536 |
| CatBoost | 0.599 | 0.667 | 11.3 | 0.586 | 0.597 | 0.610 | 466 |
| GRU (12 steps x 5 rows, hidden 96, no momentum inputs) | 0.585 | 0.630 |  |  |  |  |  |
| GRU (24 steps x 5 rows, no momentum inputs) | 0.580 | 0.645 |  |  |  |  |  |
| GRU (24 steps x 5 rows, hidden 48, no momentum inputs) | 0.580 | 0.645 |  |  |  |  |  |
| GRU (48 steps x 5 rows, hidden 48, no momentum inputs) | 0.575 | 0.650 |  |  |  |  |  |
| MLP (64,32) | 0.563 | 0.584 |  |  |  |  |  |

### GIVE-BACK, NY AM (live set at the same rate: 10.0 fires per 100 trades, right 0.627, last six months 0.723; AUC 0.742 / last six months 0.712)

| family | AUC | AUC last six months | fires per 100 trades | right | shrunk (k 25) | right last six months | median fire second |
|---|---|---|---|---|---|---|---|
| additive (spline) logistic | 0.731 | 0.722 |  |  |  |  |  |
| logistic | 0.717 | 0.714 |  |  |  |  |  |
| LightGBM + all new inputs | 0.713 | 0.683 | 10.0 | 0.552 | 0.557 | 0.596 | 319 |
| LightGBM + first-passage / regime | 0.713 | 0.674 | 10.0 | 0.555 | 0.559 | 0.591 | 297 |
| XGBoost | 0.707 | 0.678 | 10.0 | 0.529 | 0.534 | 0.544 | 303 |
| CatBoost | 0.702 | 0.654 | 10.0 | 0.513 | 0.520 | 0.523 | 241 |
| SVM RBF (12k rows) | 0.702 | 0.681 |  |  |  |  |  |
| kNN (100, distance weighted) | 0.697 | 0.678 |  |  |  |  |  |
| GRU (48 steps x 5 rows, hidden 48, no momentum inputs) | 0.668 | 0.619 |  |  |  |  |  |
| GRU (24 steps x 5 rows, no momentum inputs) | 0.666 | 0.631 |  |  |  |  |  |
| GRU (24 steps x 5 rows, hidden 48, no momentum inputs) | 0.666 | 0.631 |  |  |  |  |  |
| GRU (12 steps x 5 rows, hidden 96, no momentum inputs) | 0.647 | 0.607 |  |  |  |  |  |
| GRU (36 steps x 5 rows, hidden 96, no momentum inputs) | 0.640 | 0.612 |  |  |  |  |  |
| MLP (64,32) | 0.627 | 0.588 |  |  |  |  |  |

### STOP-TO-ENTRY, NY PM (live set at the same rate: 10.0 fires per 100 trades, right -0.060, last six months -0.069; AUC 0.882 / last six months 0.908)

| family | AUC | AUC last six months | fires per 100 trades | right | shrunk (k 25) | right last six months | median fire second |
|---|---|---|---|---|---|---|---|
| LightGBM, control inputs | 0.877 | 0.887 | 10.0 | 0.117 | 0.086 | 0.133 | 488 |
| additive (spline) logistic | 0.870 | 0.855 |  |  |  |  |  |
| LightGBM + first-passage / regime | 0.869 | 0.883 | 10.0 | 0.038 | 0.023 | -0.030 | 487 |
| LightGBM + momentum G1-G6 | 0.868 | 0.884 | 10.0 | 0.127 | 0.094 | 0.100 | 414 |
| LightGBM + all new inputs | 0.864 | 0.879 | 10.0 | 0.103 | 0.076 | 0.059 | 435 |
| XGBoost | 0.859 | 0.876 | 10.0 | 0.038 | 0.022 | -0.029 | 482 |
| CatBoost | 0.853 | 0.878 | 10.0 | 0.061 | 0.042 | 0.226 | 557 |
| logistic | 0.832 | 0.847 |  |  |  |  |  |
| GRU (24 steps x 5 rows, hidden 48, no momentum inputs) | 0.810 | 0.821 |  |  |  |  |  |
| GRU (24 steps x 5 rows, no momentum inputs) | 0.807 | 0.820 |  |  |  |  |  |
| GRU (48 steps x 5 rows, hidden 48, no momentum inputs) | 0.805 | 0.806 |  |  |  |  |  |
| GRU (12 steps x 5 rows, hidden 96, no momentum inputs) | 0.801 | 0.763 |  |  |  |  |  |
| kNN (100, distance weighted) | 0.774 | 0.745 |  |  |  |  |  |
| MLP (64,32) | 0.771 | 0.785 |  |  |  |  |  |
| SVM RBF (12k rows) | 0.753 | 0.764 |  |  |  |  |  |

### STOP-TO-ENTRY, NY AM (live set at the same rate: 10.0 fires per 100 trades, right -0.064, last six months -0.189; AUC 0.878 / last six months 0.879)

| family | AUC | AUC last six months | fires per 100 trades | right | shrunk (k 25) | right last six months | median fire second |
|---|---|---|---|---|---|---|---|
| LightGBM + first-passage / regime | 0.903 | 0.876 | 10.0 | 0.102 | 0.091 | 0.045 | 146 |
| LightGBM + all new inputs | 0.899 | 0.864 | 10.0 | 0.051 | 0.044 | 0.009 | 144 |
| CatBoost | 0.899 | 0.872 | 10.0 | 0.040 | 0.034 | 0.026 | 166 |
| XGBoost | 0.893 | 0.856 | 10.0 | 0.086 | 0.076 | 0.045 | 157 |
| additive (spline) logistic | 0.878 | 0.870 |  |  |  |  |  |
| LightGBM + momentum G1-G6 | 0.875 | 0.852 | 10.0 | 0.051 | 0.044 | 0.019 | 149 |
| LightGBM, control inputs | 0.873 | 0.856 | 10.0 | 0.042 | 0.035 | 0.018 | 140 |
| logistic | 0.850 | 0.835 |  |  |  |  |  |
| kNN (100, distance weighted) | 0.805 | 0.786 |  |  |  |  |  |
| GRU (12 steps x 5 rows, hidden 96, no momentum inputs) | 0.781 | 0.763 |  |  |  |  |  |
| SVM RBF (12k rows) | 0.777 | 0.786 |  |  |  |  |  |
| GRU (24 steps x 5 rows, hidden 48, no momentum inputs) | 0.776 | 0.783 |  |  |  |  |  |
| GRU (24 steps x 5 rows, no momentum inputs) | 0.776 | 0.783 |  |  |  |  |  |
| GRU (48 steps x 5 rows, hidden 48, no momentum inputs) | 0.776 | 0.810 |  |  |  |  |  |
| GRU (36 steps x 5 rows, hidden 96, no momentum inputs) | 0.771 | 0.779 |  |  |  |  |  |
| MLP (64,32) | 0.768 | 0.728 |  |  |  |  |  |

### EARLY CUT, NY PM (live set at the same rate: 15.3 fires per 100 trades, right 0.710, last six months 0.678; AUC 0.93 / last six months 0.925)

| family | AUC | AUC last six months | fires per 100 trades | right | shrunk (k 25) | right last six months | median fire second |
|---|---|---|---|---|---|---|---|
| additive (spline) logistic | 0.930 | 0.915 |  |  |  |  |  |
| logistic | 0.927 | 0.909 |  |  |  |  |  |
| CatBoost | 0.924 | 0.908 | 15.3 | 0.731 | 0.730 | 0.726 | 207 |
| XGBoost | 0.924 | 0.910 | 15.3 | 0.729 | 0.727 | 0.683 | 188 |
| LightGBM + all new inputs | 0.923 | 0.906 | 15.3 | 0.722 | 0.721 | 0.669 | 182 |
| LightGBM + first-passage / regime | 0.920 | 0.901 | 15.3 | 0.706 | 0.706 | 0.669 | 193 |
| LightGBM + momentum G1-G6 | 0.920 | 0.901 | 15.3 | 0.729 | 0.728 | 0.681 | 190 |
| LightGBM, control inputs | 0.915 | 0.899 | 15.3 | 0.707 | 0.707 | 0.636 | 190 |
| GRU (24 steps x 5 rows, no momentum inputs) | 0.909 | 0.898 |  |  |  |  |  |
| kNN (100, distance weighted) | 0.889 | 0.873 |  |  |  |  |  |
| SVM RBF (12k rows) | 0.858 | 0.849 |  |  |  |  |  |
| MLP (64,32) | 0.856 | 0.849 |  |  |  |  |  |

### EARLY CUT, NY AM (live set at the same rate: 10.1 fires per 100 trades, right 0.812, last six months 0.79; AUC 0.921 / last six months 0.895)

| family | AUC | AUC last six months | fires per 100 trades | right | shrunk (k 25) | right last six months | median fire second |
|---|---|---|---|---|---|---|---|
| logistic | 0.919 | 0.892 |  |  |  |  |  |
| additive (spline) logistic | 0.917 | 0.892 |  |  |  |  |  |
| CatBoost | 0.917 | 0.889 | 10.1 | 0.848 | 0.846 | 0.836 | 296 |
| LightGBM + all new inputs | 0.916 | 0.888 | 10.1 | 0.850 | 0.848 | 0.825 | 305 |
| LightGBM + first-passage / regime | 0.916 | 0.886 | 10.1 | 0.845 | 0.843 | 0.816 | 294 |
| LightGBM + momentum G1-G6 | 0.915 | 0.887 | 10.1 | 0.852 | 0.850 | 0.821 | 288 |
| LightGBM, control inputs | 0.914 | 0.884 | 10.1 | 0.828 | 0.827 | 0.799 | 296 |
| XGBoost | 0.914 | 0.884 | 10.1 | 0.830 | 0.829 | 0.838 | 312 |
| GRU (24 steps x 5 rows, no momentum inputs) | 0.898 | 0.863 |  |  |  |  |  |
| GRU (24 steps x 5 rows, hidden 48, no momentum inputs) | 0.898 | 0.863 |  |  |  |  |  |
| GRU (12 steps x 5 rows, hidden 96, no momentum inputs) | 0.897 | 0.862 |  |  |  |  |  |
| kNN (100, distance weighted) | 0.882 | 0.858 |  |  |  |  |  |
| SVM RBF (12k rows) | 0.859 | 0.836 |  |  |  |  |  |
| MLP (64,32) | 0.856 | 0.807 |  |  |  |  |  |

Families tried on the committee questions so far: 16. Sequence nets (GRU, no momentum inputs, AUC only): NP cut AUC 0.909 / 0.898; NY cut AUC 0.898 / 0.863; NY cut AUC 0.898 / 0.863; NY cut AUC 0.897 / 0.862; NP giveback AUC 0.580 / 0.645; NP giveback AUC 0.575 / 0.650; NP giveback AUC 0.585 / 0.630; NP giveback AUC 0.580 / 0.645; NY giveback AUC 0.666 / 0.631; NY giveback AUC 0.668 / 0.619; NY giveback AUC 0.666 / 0.631; NY giveback AUC 0.640 / 0.612; NY giveback AUC 0.647 / 0.607; NP protect AUC 0.805 / 0.806; NP protect AUC 0.801 / 0.763; NP protect AUC 0.807 / 0.820; NP protect AUC 0.810 / 0.821; NY protect AUC 0.776 / 0.783; NY protect AUC 0.771 / 0.779; NY protect AUC 0.776 / 0.783; NY protect AUC 0.776 / 0.810; NY protect AUC 0.781 / 0.763; NP take AUC 0.576 / 0.599; NP take AUC 0.574 / 0.552; NP take AUC 0.566 / 0.577; NP take AUC 0.557 / 0.524; NP take AUC 0.557 / 0.524; NY take AUC 0.581 / 0.592; NY take AUC 0.567 / 0.573; NY take AUC 0.582 / 0.572; NY take AUC 0.567 / 0.573; NY take AUC 0.585 / 0.575.
