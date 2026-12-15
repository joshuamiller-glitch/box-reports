# JOB 1 (order 1748Z / 1753Z): NY AM and NY PM entry trend fits: all families (EX-NYPM, 15 Dec 2026)

EX-GATE's ENTRY_MODEL_TABLE_{NYAM,NYPM}_v2 (inputs at the signal second, 3-minute trail rule = the baseline for non-fade books, state-only for fades; draft book types). One family x session x label x group per worker. Labels A1 (straight to stop) and A2 (full stop below +0.5 R). Out-of-fold (month index mod 5); AUC all / last six months (from 2026-06-14); flags = top 5 / 10 / 20 per 100 entries (floor 5 per 100); right = the flagged entry ended as the label says; shrunk (k 25) around the baseline's right at the same flag rate.

### NY AM, y_A2, non-fade vs the 3-minute trail rule (2,697 entries, base rate 0.209; baseline AUC 0.609 / last six months 0.524)

| family | AUC / last six months | right at 5 / 10 / 20 per 100 | shrunk at 5 / 10 / 20 | baseline right at 5 / 10 / 20 |
|---|---|---|---|---|
| CatBoost | 0.668 / 0.591 | 0.39 / 0.35 / 0.33 (n 135 / 270 / 540) | 0.37 / 0.34 / 0.33 | 0.24 / 0.26 / 0.29 |
| LightGBM, control inputs | 0.664 / 0.596 | 0.34 / 0.34 / 0.30 (n 135 / 270 / 540) | 0.32 / 0.34 / 0.30 | 0.24 / 0.26 / 0.29 |
| XGBoost | 0.658 / 0.566 | 0.31 / 0.33 / 0.32 (n 135 / 270 / 540) | 0.30 / 0.32 / 0.32 | 0.24 / 0.26 / 0.29 |

### NY AM, y_A2, fade / level vs state-only (1,549 entries, base rate 0.218; baseline AUC 0.557 / last six months 0.594)

| family | AUC / last six months | right at 5 / 10 / 20 per 100 | shrunk at 5 / 10 / 20 | baseline right at 5 / 10 / 20 |
|---|---|---|---|---|
| LightGBM, control inputs | 0.565 / 0.553 | 0.17 / 0.20 / 0.24 (n 78 / 155 / 310) | 0.18 / 0.21 / 0.24 | 0.23 / 0.24 / 0.26 |
| XGBoost | 0.542 / 0.540 | 0.23 / 0.23 / 0.21 (n 78 / 155 / 310) | 0.23 / 0.23 / 0.21 | 0.23 / 0.24 / 0.26 |
| CatBoost | 0.526 / 0.561 | 0.24 / 0.22 / 0.21 (n 78 / 155 / 310) | 0.24 / 0.22 / 0.21 | 0.23 / 0.24 / 0.26 |

### NY AM, y_A1, non-fade vs the 3-minute trail rule (2,697 entries, base rate 0.118; baseline AUC 0.566 / last six months 0.503)

| family | AUC / last six months | right at 5 / 10 / 20 per 100 | shrunk at 5 / 10 / 20 | baseline right at 5 / 10 / 20 |
|---|---|---|---|---|
| LightGBM, control inputs | 0.630 / 0.536 | 0.22 / 0.21 / 0.19 (n 135 / 270 / 540) | 0.21 / 0.21 / 0.19 | 0.17 / 0.19 / 0.15 |
| XGBoost | 0.626 / 0.541 | 0.23 / 0.20 / 0.17 (n 135 / 270 / 540) | 0.22 / 0.20 / 0.17 | 0.17 / 0.19 / 0.15 |
| CatBoost | 0.624 / 0.577 | 0.21 / 0.21 / 0.19 (n 135 / 270 / 540) | 0.21 / 0.21 / 0.19 | 0.17 / 0.19 / 0.15 |

### NY AM, y_A1, fade / level vs state-only (1,549 entries, base rate 0.125; baseline AUC 0.524 / last six months 0.536)

| family | AUC / last six months | right at 5 / 10 / 20 per 100 | shrunk at 5 / 10 / 20 | baseline right at 5 / 10 / 20 |
|---|---|---|---|---|
| CatBoost | 0.503 / 0.529 | 0.09 / 0.14 / 0.13 (n 78 / 155 / 310) | 0.10 / 0.15 / 0.13 | 0.13 / 0.19 / 0.13 |
| LightGBM, control inputs | 0.493 / 0.520 | 0.08 / 0.10 / 0.10 (n 78 / 155 / 310) | 0.09 / 0.12 / 0.11 | 0.13 / 0.19 / 0.13 |
| XGBoost | 0.478 / 0.529 | 0.06 / 0.11 / 0.11 (n 78 / 155 / 310) | 0.08 / 0.12 / 0.11 | 0.13 / 0.19 / 0.13 |

### NY PM, y_A2, non-fade vs the 3-minute trail rule (1,723 entries, base rate 0.158; baseline AUC 0.687 / last six months 0.699)

| family | AUC / last six months | right at 5 / 10 / 20 per 100 | shrunk at 5 / 10 / 20 | baseline right at 5 / 10 / 20 |
|---|---|---|---|---|
| LightGBM, control inputs | 0.697 / 0.687 | 0.20 / 0.26 / 0.25 (n 87 / 173 / 345) | 0.20 / 0.26 / 0.25 | 0.23 / 0.24 / 0.25 |
| CatBoost | 0.691 / 0.668 | 0.21 / 0.23 / 0.26 (n 87 / 173 / 345) | 0.21 / 0.23 / 0.26 | 0.23 / 0.24 / 0.25 |
| XGBoost | 0.688 / 0.666 | 0.23 / 0.21 / 0.23 (n 87 / 173 / 345) | 0.23 / 0.22 / 0.24 | 0.23 / 0.24 / 0.25 |

### NY PM, y_A2, fade / level vs state-only (891 entries, base rate 0.247; baseline AUC 0.516 / last six months 0.525)

| family | AUC / last six months | right at 5 / 10 / 20 per 100 | shrunk at 5 / 10 / 20 | baseline right at 5 / 10 / 20 |
|---|---|---|---|---|
| LightGBM, control inputs | 0.608 / 0.583 | 0.47 / 0.37 / 0.35 (n 45 / 90 / 179) | 0.40 / 0.35 / 0.34 | 0.28 / 0.30 / 0.27 |
| CatBoost | 0.605 / 0.573 | 0.36 / 0.34 / 0.31 (n 45 / 90 / 179) | 0.33 / 0.33 / 0.31 | 0.28 / 0.30 / 0.27 |
| XGBoost | 0.602 / 0.589 | 0.33 / 0.34 / 0.34 (n 45 / 90 / 179) | 0.31 / 0.33 / 0.33 | 0.28 / 0.30 / 0.27 |

### NY PM, y_A1, non-fade vs the 3-minute trail rule (1,723 entries, base rate 0.099; baseline AUC 0.658 / last six months 0.643)

| family | AUC / last six months | right at 5 / 10 / 20 per 100 | shrunk at 5 / 10 / 20 | baseline right at 5 / 10 / 20 |
|---|---|---|---|---|
| XGBoost | 0.681 / 0.638 | 0.14 / 0.14 / 0.16 (n 87 / 173 / 345) | 0.13 / 0.14 / 0.16 | 0.11 / 0.13 / 0.15 |
| CatBoost | 0.677 / 0.645 | 0.21 / 0.17 / 0.15 (n 87 / 173 / 345) | 0.19 / 0.17 / 0.15 | 0.11 / 0.13 / 0.15 |
| LightGBM, control inputs | 0.673 / 0.649 | 0.17 / 0.16 / 0.15 (n 87 / 173 / 345) | 0.16 / 0.16 / 0.15 | 0.11 / 0.13 / 0.15 |

### NY PM, y_A1, fade / level vs state-only (891 entries, base rate 0.135; baseline AUC 0.468 / last six months 0.397)

| family | AUC / last six months | right at 5 / 10 / 20 per 100 | shrunk at 5 / 10 / 20 | baseline right at 5 / 10 / 20 |
|---|---|---|---|---|
| CatBoost | 0.516 / 0.452 | 0.16 / 0.16 / 0.16 (n 45 / 90 / 179) | 0.12 / 0.14 / 0.15 | 0.06 / 0.07 / 0.08 |
| XGBoost | 0.508 / 0.409 | 0.16 / 0.11 / 0.10 (n 45 / 90 / 179) | 0.12 / 0.10 / 0.10 | 0.06 / 0.07 / 0.08 |
| LightGBM, control inputs | 0.467 / 0.357 | 0.13 / 0.11 / 0.09 (n 45 / 90 / 179) | 0.11 / 0.10 / 0.09 | 0.06 / 0.07 / 0.08 |

Families tried on the entry questions so far: 3.
