# NY_ODDS_RELIABILITY_NYAM_EXNYPM_v2 (NY AM, EX-NYPM, 14 Dec 2026): odds members under the FIVE-condition common voter rule; recent six months first, then pooled (out of fold, tape, bare states; labels EXGATE_V2_ODDS_LABELS_NYAM_v2; ODDS ABOVE THE STATE BASELINE; NO INCOME CLAIM)
Members: path / trade-state trees, order-flow trees, regime trees, logistic anchor, and the STATE member (a predictor that knows only the open result in 7 bins and the progress to the target in 6 bins, refitted per fold). The kNN on trade shape and the two memory lengths are not built yet. Trees: LightGBM on every 5th second, 5 month-block folds, trade-weighted, 6-month half-life. Odds calibrated by isotonic regression on out-of-fold outputs. Roll-day trades excluded.
COMMON VOTER RULE (five conditions, 22:35Z): (1) calibration slope in [0.5, 1.5]; (2) top-minus-bottom decile outcome difference > 2 SE across the month-block folds; (3) the sign positive in >= 4 of 5 folds; (4) AUC > 0.52; (5) the member's out-of-fold AUC exceeds the state baseline's by > 0.01 in >= 4 of 5 folds. The state member votes where it passes 1-4. Part of every hazard-type AUC is proximity to the stop, not foresight. p_stop and p_target are trade-level outcomes repeated on every row, so the folds are the honest noise. In the 'recent six months' window the folds hold fewer months, so SEs are wider.
## Who votes on which question
RECENT SIX MONTHS:
- p_stop: state, path, flow, linear
- p_target: state, path, flow
- back: state, path, flow, linear
- nb300: state, path, flow, regime, linear
- hitnb_t1: state, path, flow, linear
- hitnb_t2: state, path, flow, linear
- hitnb_entry: state, path, flow, linear
POOLED:
- p_stop: state, path, flow, linear
- p_target: state, path, flow
- back: state, path, flow, linear
- nb300: state, path, flow, regime, linear
- hitnb_t1: state, path, flow, linear
- hitnb_t2: state, path, flow, linear
- hitnb_entry: state, path, flow, linear
## Reliability tables (decile 1, 5, 10: predicted -> realised; the last column says whether the member is beyond the state)
## RECENT SIX MONTHS (entries from 2026-06-14)
| question | member | decile 1 predicted -> realised | decile 5 | decile 10 | AUC | calibration slope | top - bottom decile (mean over folds) | SE across folds | folds positive | skilled voter |
|---|---|---|---|---|---|---|---|---|---|---|
| p_stop | STATE baseline | 0.028 -> 0.037 | 0.311 -> 0.265 | 0.720 -> 0.697 | 0.673 | 0.96 | +0.614 | 0.018 | 5/5 | YES |
| p_stop | path | 0.029 -> 0.030 | 0.179 -> 0.180 | 0.878 -> 0.875 | 0.780 | 1.00 | +0.826 | 0.014 | 5/5 | YES (beyond state) |
| p_stop | flow | 0.024 -> 0.025 | 0.186 -> 0.182 | 0.884 -> 0.885 | 0.778 | 1.00 | +0.850 | 0.005 | 5/5 | YES (beyond state) |
| p_stop | regime | 0.027 -> 0.027 | 0.260 -> 0.260 | 0.777 -> 0.778 | 0.659 | 1.00 | +0.678 | 0.049 | 5/5 | no (not beyond state) |
| p_stop | linear | 0.005 -> 0.007 | 0.146 -> 0.145 | 0.815 -> 0.815 | 0.773 | 1.00 | +0.774 | 0.021 | 5/5 | YES (beyond state) |
| p_target | STATE baseline | nan -> nan | 0.254 -> 0.261 | 0.900 -> 0.882 | 0.832 | 0.97 | +0.886 | 0.021 | 5/5 | YES |
| p_target | path | nan -> nan | 0.158 -> 0.157 | 0.899 -> 0.899 | 0.875 | 1.00 | +0.904 | 0.013 | 5/5 | YES (beyond state) |
| p_target | flow | nan -> nan | 0.131 -> 0.131 | 0.915 -> 0.916 | 0.877 | 1.00 | +0.913 | 0.011 | 5/5 | YES (beyond state) |
| p_target | regime | nan -> nan | nan -> nan | 0.714 -> 0.713 | 0.811 | 1.00 | +0.712 | 0.027 | 5/5 | no (not beyond state) |
| p_target | linear | 0.000 -> 0.000 | 0.201 -> 0.199 | 0.841 -> 0.841 | 0.808 | 1.00 | +0.848 | 0.012 | 5/5 | no (not beyond state) |
| back | STATE baseline | 0.102 -> 0.103 | 0.512 -> 0.542 | 0.758 -> 0.733 | 0.595 | 0.98 | +0.525 | 0.017 | 5/5 | YES |
| back | path | 0.044 -> 0.046 | 0.311 -> 0.314 | 0.873 -> 0.873 | 0.788 | 1.00 | +0.810 | 0.026 | 5/5 | YES (beyond state) |
| back | flow | 0.056 -> 0.059 | 0.314 -> 0.317 | 0.852 -> 0.852 | 0.766 | 0.99 | +0.791 | 0.016 | 5/5 | YES (beyond state) |
| back | regime | 0.284 -> 0.283 | nan -> nan | 0.548 -> 0.548 | 0.540 | 1.00 | +0.276 | 0.012 | 5/5 | no (not beyond state) |
| back | linear | 0.052 -> 0.052 | 0.366 -> 0.361 | 0.839 -> 0.839 | 0.722 | 1.00 | +0.775 | 0.025 | 5/5 | YES (beyond state) |
| nb300 | STATE baseline | 0.267 -> 0.326 | 0.509 -> 0.406 | 0.893 -> 0.890 | 0.639 | 0.92 | +0.601 | 0.036 | 5/5 | YES |
| nb300 | path | 0.014 -> 0.014 | 0.342 -> 0.344 | 0.972 -> 0.972 | 0.877 | 1.00 | +0.947 | 0.009 | 5/5 | YES (beyond state) |
| nb300 | flow | 0.018 -> 0.018 | 0.346 -> 0.346 | 0.971 -> 0.971 | 0.866 | 1.00 | +0.932 | 0.015 | 5/5 | YES (beyond state) |
| nb300 | regime | 0.212 -> 0.212 | 0.388 -> 0.388 | 0.917 -> 0.917 | 0.707 | 1.00 | +0.674 | 0.019 | 5/5 | YES (beyond state) |
| nb300 | linear | 0.012 -> 0.012 | 0.347 -> 0.348 | 0.964 -> 0.964 | 0.866 | 1.00 | +0.940 | 0.009 | 5/5 | YES (beyond state) |
| hitnb_t1 | STATE baseline | 0.006 -> 0.005 | 0.059 -> 0.068 | 0.195 -> 0.186 | 0.680 | 0.94 | +0.170 | 0.022 | 5/5 | YES |
| hitnb_t1 | path | nan -> nan | 0.035 -> 0.036 | 0.139 -> 0.139 | 0.752 | 1.00 | +0.140 | 0.016 | 5/5 | YES (beyond state) |
| hitnb_t1 | flow | nan -> nan | 0.033 -> 0.033 | 0.190 -> 0.189 | 0.770 | 1.00 | +0.195 | 0.023 | 5/5 | YES (beyond state) |
| hitnb_t1 | regime | 0.031 -> 0.031 | nan -> nan | 0.086 -> 0.086 | 0.611 | 1.00 | +0.061 | 0.023 | 4/5 | no (not beyond state) |
| hitnb_t1 | linear | 0.001 -> 0.001 | 0.030 -> 0.029 | 0.184 -> 0.182 | 0.786 | 0.99 | +0.186 | 0.020 | 5/5 | YES (beyond state) |
| hitnb_t2 | STATE baseline | 0.020 -> 0.022 | 0.124 -> 0.127 | 0.327 -> 0.318 | 0.679 | 0.96 | +0.292 | 0.012 | 5/5 | YES |
| hitnb_t2 | path | 0.002 -> 0.002 | 0.082 -> 0.082 | 0.378 -> 0.377 | 0.790 | 0.99 | +0.376 | 0.006 | 5/5 | YES (beyond state) |
| hitnb_t2 | flow | 0.000 -> 0.000 | 0.075 -> 0.076 | 0.401 -> 0.400 | 0.782 | 1.00 | +0.390 | 0.014 | 5/5 | YES (beyond state) |
| hitnb_t2 | regime | 0.018 -> 0.018 | 0.135 -> 0.135 | 0.193 -> 0.193 | 0.677 | 1.00 | +0.162 | 0.020 | 5/5 | no (not beyond state) |
| hitnb_t2 | linear | 0.003 -> 0.003 | 0.075 -> 0.075 | 0.377 -> 0.376 | 0.792 | 1.00 | +0.387 | 0.016 | 5/5 | YES (beyond state) |
| hitnb_entry | STATE baseline | 0.065 -> 0.088 | 0.202 -> 0.211 | 0.496 -> 0.464 | 0.651 | 0.95 | +0.399 | 0.015 | 5/5 | YES |
| hitnb_entry | path | 0.000 -> 0.000 | 0.168 -> 0.171 | 0.526 -> 0.528 | 0.772 | 1.00 | +0.536 | 0.022 | 5/5 | YES (beyond state) |
| hitnb_entry | flow | 0.000 -> 0.000 | 0.164 -> 0.162 | 0.563 -> 0.564 | 0.781 | 1.00 | +0.556 | 0.023 | 5/5 | YES (beyond state) |
| hitnb_entry | regime | 0.054 -> 0.053 | 0.241 -> 0.242 | 0.313 -> 0.314 | 0.663 | 1.00 | +0.220 | 0.010 | 5/5 | no (not beyond state) |
| hitnb_entry | linear | 0.006 -> 0.006 | 0.132 -> 0.131 | 0.553 -> 0.550 | 0.766 | 0.99 | +0.537 | 0.013 | 5/5 | YES (beyond state) |

## POOLED (2024-07 to 2026-12, 5 month-block folds)
| question | member | decile 1 predicted -> realised | decile 5 | decile 10 | AUC | calibration slope | top - bottom decile (mean over folds) | SE across folds | folds positive | skilled voter |
|---|---|---|---|---|---|---|---|---|---|---|
| p_stop | STATE baseline | 0.033 -> 0.036 | 0.288 -> 0.250 | 0.664 -> 0.654 | 0.668 | 0.99 | +0.570 | 0.011 | 5/5 | YES |
| p_stop | path | 0.024 -> 0.024 | 0.156 -> 0.156 | 0.831 -> 0.831 | 0.782 | 1.00 | +0.806 | 0.007 | 5/5 | YES (beyond state) |
| p_stop | flow | 0.021 -> 0.021 | 0.160 -> 0.159 | 0.857 -> 0.856 | 0.779 | 1.00 | +0.834 | 0.006 | 5/5 | YES (beyond state) |
| p_stop | regime | 0.039 -> 0.039 | 0.245 -> 0.245 | 0.733 -> 0.733 | 0.673 | 1.00 | +0.685 | 0.015 | 5/5 | no (not beyond state) |
| p_stop | linear | 0.036 -> 0.037 | 0.129 -> 0.130 | 0.779 -> 0.779 | 0.782 | 1.00 | +0.747 | 0.015 | 5/5 | YES (beyond state) |
| p_target | STATE baseline | nan -> nan | 0.199 -> 0.205 | 0.889 -> 0.885 | 0.854 | 0.98 | +0.883 | 0.016 | 5/5 | YES |
| p_target | path | nan -> nan | 0.134 -> 0.132 | 0.895 -> 0.895 | 0.887 | 1.00 | +0.894 | 0.009 | 5/5 | YES (beyond state) |
| p_target | flow | nan -> nan | 0.093 -> 0.093 | 0.899 -> 0.899 | 0.888 | 1.00 | +0.894 | 0.006 | 5/5 | YES (beyond state) |
| p_target | regime | nan -> nan | 0.281 -> 0.281 | 0.717 -> 0.717 | 0.808 | 1.00 | +0.714 | 0.021 | 5/5 | no (not beyond state) |
| p_target | linear | nan -> nan | 0.193 -> 0.193 | 0.844 -> 0.844 | 0.827 | 1.00 | +0.843 | 0.008 | 5/5 | no (not beyond state) |
| back | STATE baseline | 0.091 -> 0.090 | 0.509 -> 0.526 | 0.686 -> 0.666 | 0.607 | 0.99 | +0.473 | 0.019 | 5/5 | YES |
| back | path | 0.040 -> 0.041 | 0.307 -> 0.304 | 0.870 -> 0.869 | 0.801 | 1.00 | +0.823 | 0.009 | 5/5 | YES (beyond state) |
| back | flow | 0.053 -> 0.053 | 0.311 -> 0.308 | 0.857 -> 0.857 | 0.779 | 1.00 | +0.802 | 0.011 | 5/5 | YES (beyond state) |
| back | regime | 0.261 -> 0.261 | 0.390 -> 0.389 | 0.567 -> 0.567 | 0.534 | 1.00 | +0.306 | 0.015 | 5/5 | no (not beyond state) |
| back | linear | 0.052 -> 0.051 | 0.342 -> 0.344 | 0.824 -> 0.823 | 0.729 | 1.00 | +0.758 | 0.010 | 5/5 | YES (beyond state) |
| nb300 | STATE baseline | 0.246 -> 0.283 | 0.448 -> 0.426 | 0.876 -> 0.875 | 0.643 | 0.96 | +0.590 | 0.034 | 5/5 | YES |
| nb300 | path | 0.011 -> 0.011 | 0.297 -> 0.297 | 0.965 -> 0.965 | 0.876 | 1.00 | +0.947 | 0.005 | 5/5 | YES (beyond state) |
| nb300 | flow | 0.015 -> 0.015 | 0.308 -> 0.308 | 0.961 -> 0.960 | 0.866 | 1.00 | +0.941 | 0.007 | 5/5 | YES (beyond state) |
| nb300 | regime | 0.219 -> 0.219 | 0.347 -> 0.347 | 0.882 -> 0.882 | 0.682 | 1.00 | +0.646 | 0.017 | 5/5 | YES (beyond state) |
| nb300 | linear | 0.013 -> 0.014 | 0.315 -> 0.315 | 0.954 -> 0.954 | 0.866 | 1.00 | +0.933 | 0.007 | 5/5 | YES (beyond state) |
| hitnb_t1 | STATE baseline | 0.009 -> 0.011 | 0.065 -> 0.078 | 0.171 -> 0.171 | 0.638 | 0.95 | +0.134 | 0.014 | 5/5 | YES |
| hitnb_t1 | path | 0.007 -> 0.007 | 0.043 -> 0.043 | 0.144 -> 0.143 | 0.735 | 1.00 | +0.137 | 0.012 | 5/5 | YES (beyond state) |
| hitnb_t1 | flow | 0.008 -> 0.008 | 0.035 -> 0.035 | 0.174 -> 0.174 | 0.749 | 1.00 | +0.165 | 0.011 | 5/5 | YES (beyond state) |
| hitnb_t1 | regime | 0.027 -> 0.027 | nan -> nan | 0.084 -> 0.084 | 0.627 | 1.00 | +0.059 | 0.010 | 5/5 | no (not beyond state) |
| hitnb_t1 | linear | 0.006 -> 0.006 | 0.032 -> 0.032 | 0.170 -> 0.170 | 0.753 | 1.00 | +0.164 | 0.012 | 5/5 | YES (beyond state) |
| hitnb_t2 | STATE baseline | 0.020 -> 0.020 | 0.134 -> 0.146 | 0.299 -> 0.289 | 0.639 | 0.98 | +0.260 | 0.004 | 5/5 | YES |
| hitnb_t2 | path | 0.002 -> 0.002 | 0.089 -> 0.091 | 0.354 -> 0.355 | 0.765 | 1.00 | +0.337 | 0.007 | 5/5 | YES (beyond state) |
| hitnb_t2 | flow | 0.004 -> 0.004 | 0.093 -> 0.092 | 0.372 -> 0.370 | 0.760 | 1.00 | +0.348 | 0.008 | 5/5 | YES (beyond state) |
| hitnb_t2 | regime | 0.048 -> 0.048 | 0.138 -> 0.138 | 0.179 -> 0.178 | 0.639 | 1.00 | +0.137 | 0.010 | 5/5 | no (not beyond state) |
| hitnb_t2 | linear | 0.003 -> 0.003 | 0.073 -> 0.073 | 0.365 -> 0.364 | 0.770 | 1.00 | +0.348 | 0.007 | 5/5 | YES (beyond state) |
| hitnb_entry | STATE baseline | 0.063 -> 0.081 | 0.200 -> 0.225 | 0.495 -> 0.479 | 0.661 | 0.98 | +0.409 | 0.009 | 5/5 | YES |
| hitnb_entry | path | 0.013 -> 0.013 | 0.173 -> 0.176 | 0.567 -> 0.563 | 0.790 | 0.99 | +0.549 | 0.014 | 5/5 | YES (beyond state) |
| hitnb_entry | flow | 0.012 -> 0.012 | 0.189 -> 0.190 | 0.559 -> 0.557 | 0.779 | 0.99 | +0.549 | 0.016 | 5/5 | YES (beyond state) |
| hitnb_entry | regime | 0.073 -> 0.073 | 0.262 -> 0.261 | 0.318 -> 0.318 | 0.650 | 0.99 | +0.201 | 0.020 | 5/5 | no (not beyond state) |
| hitnb_entry | linear | 0.020 -> 0.020 | 0.132 -> 0.134 | 0.577 -> 0.574 | 0.781 | 0.99 | +0.541 | 0.015 | 5/5 | YES (beyond state) |


## m_rest and v_rest from the 5-class probabilities (pooled)
Fixed class mid-points in R of the rest (o = open result, T = target distance, both in R): full stop -(1 + o); small loss -0.3; flat 0; part target 0.4 x max(T - o, 0.25); target max(T - o, 0). m_rest = sum p x mid; v_rest = sum p x (mid - m_rest)^2, floored at 0.0262. Spearman is small; the decile spread of the realised rest R is what carries.
| member | class one-vs-rest AUC (full stop / small loss / flat / part target / target) | log-loss vs base | Spearman(m_rest, realised rest R) | realised mean rest R, top decile of m | bottom decile | top - bottom (mean over folds) | SE | folds positive |
|---|---|---|---|---|---|---|---|---|
| path | 0.777 / 0.684 / 0.766 / 0.755 / 0.887 | 0.844 vs 1.506 | +0.026 | +0.157 | -0.244 | +0.413 | 0.046 | 5/5 |
| flow | 0.777 / 0.686 / 0.749 / 0.761 / 0.888 | 0.836 vs 1.506 | +0.046 | +0.201 | -0.320 | +0.529 | 0.028 | 5/5 |
| regime | 0.673 / 0.623 / 0.723 / 0.726 / 0.814 | 1.034 vs 1.506 | -0.016 | -0.074 | -0.060 | +0.008 | 0.080 | 3/5 |
| linear | 0.787 / 0.668 / 0.749 / 0.724 / 0.832 | 0.898 vs 1.506 | +0.044 | +0.165 | -0.238 | +0.404 | 0.055 | 5/5 |
| mean | 0.795 / 0.694 / 0.770 / 0.764 / 0.887 | 0.812 vs 1.506 | +0.046 | +0.203 | -0.276 | +0.482 | 0.054 | 5/5 |

