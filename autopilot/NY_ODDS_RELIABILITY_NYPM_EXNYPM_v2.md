# NY_ODDS_RELIABILITY_NYPM_EXNYPM_v2 (NY PM, EX-NYPM, 14 Dec 2026): odds members under the FIVE-condition common voter rule; recent six months first, then pooled (out of fold, tape, bare states; labels EXGATE_V2_ODDS_LABELS_NYPM_v2; ODDS ABOVE THE STATE BASELINE; NO INCOME CLAIM)
Members: path / trade-state trees, order-flow trees, regime trees, logistic anchor, and the STATE member (a predictor that knows only the open result in 7 bins and the progress to the target in 6 bins, refitted per fold). The kNN on trade shape and the two memory lengths are not built yet. Trees: LightGBM on every 5th second, 5 month-block folds, trade-weighted, 6-month half-life. Odds calibrated by isotonic regression on out-of-fold outputs. Roll-day trades excluded.
COMMON VOTER RULE (five conditions, 22:35Z): (1) calibration slope in [0.5, 1.5]; (2) top-minus-bottom decile outcome difference > 2 SE across the month-block folds; (3) the sign positive in >= 4 of 5 folds; (4) AUC > 0.52; (5) the member's out-of-fold AUC exceeds the state baseline's by > 0.01 in >= 4 of 5 folds. The state member votes where it passes 1-4. Part of every hazard-type AUC is proximity to the stop, not foresight. p_stop and p_target are trade-level outcomes repeated on every row, so the folds are the honest noise. In the 'recent six months' window the folds hold fewer months, so SEs are wider.
## Who votes on which question
RECENT SIX MONTHS:
- p_stop: state, path, flow, linear
- p_target: state
- back: state, path, flow, linear
- nb300: state, path, flow, linear
- hitnb_t1: state, flow, linear
- hitnb_t2: state, path, flow, linear
- hitnb_entry: state, path, flow, linear
POOLED:
- p_stop: state, path, flow, regime, linear
- p_target: state
- back: state, path, flow, linear
- nb300: state, path, flow, regime, linear
- hitnb_t1: state, path, flow, linear
- hitnb_t2: state, path, flow, linear
- hitnb_entry: state, path, flow, linear
## Reliability tables (decile 1, 5, 10: predicted -> realised; the last column says whether the member is beyond the state)
## RECENT SIX MONTHS (entries from 2026-06-14)
| question | member | decile 1 predicted -> realised | decile 5 | decile 10 | AUC | calibration slope | top - bottom decile (mean over folds) | SE across folds | folds positive | skilled voter |
|---|---|---|---|---|---|---|---|---|---|---|
| p_stop | STATE baseline | 0.091 -> 0.118 | 0.174 -> 0.177 | 0.697 -> 0.670 | 0.657 | 0.94 | +0.500 | 0.049 | 5/5 | YES |
| p_stop | path | nan -> nan | 0.136 -> 0.136 | 0.687 -> 0.686 | 0.799 | 1.00 | +0.685 | 0.053 | 5/5 | YES (beyond state) |
| p_stop | flow | nan -> nan | 0.136 -> 0.134 | 0.731 -> 0.728 | 0.797 | 0.99 | +0.716 | 0.051 | 5/5 | YES (beyond state) |
| p_stop | regime | nan -> nan | 0.264 -> 0.264 | 0.502 -> 0.502 | 0.738 | 1.00 | +0.467 | 0.030 | 5/5 | no (not beyond state) |
| p_stop | linear | nan -> nan | 0.144 -> 0.144 | 0.697 -> 0.695 | 0.782 | 0.99 | +0.701 | 0.047 | 5/5 | YES (beyond state) |
| p_target | STATE baseline | nan -> nan | 0.014 -> 0.019 | 0.801 -> 0.785 | 0.886 | 0.96 | +0.787 | 0.023 | 5/5 | YES |
| p_target | path | nan -> nan | 0.015 -> 0.015 | 0.723 -> 0.722 | 0.890 | 1.00 | +0.720 | 0.041 | 5/5 | no (not beyond state) |
| p_target | flow | nan -> nan | 0.015 -> 0.015 | 0.786 -> 0.784 | 0.877 | 0.99 | +0.778 | 0.026 | 5/5 | no (not beyond state) |
| p_target | regime | nan -> nan | 0.012 -> 0.012 | 0.517 -> 0.517 | 0.842 | 1.00 | +0.561 | 0.048 | 5/5 | no (not beyond state) |
| p_target | linear | nan -> nan | 0.007 -> 0.007 | 0.772 -> 0.772 | 0.887 | 0.99 | +0.775 | 0.032 | 5/5 | no (not beyond state) |
| back | STATE baseline | 0.156 -> 0.177 | 0.377 -> 0.421 | 0.731 -> 0.700 | 0.639 | 0.95 | +0.482 | 0.039 | 5/5 | YES |
| back | path | 0.038 -> 0.039 | 0.315 -> 0.309 | 0.853 -> 0.854 | 0.807 | 0.99 | +0.808 | 0.024 | 5/5 | YES (beyond state) |
| back | flow | 0.043 -> 0.044 | 0.316 -> 0.313 | 0.824 -> 0.823 | 0.778 | 0.99 | +0.779 | 0.023 | 5/5 | YES (beyond state) |
| back | regime | 0.299 -> 0.298 | nan -> nan | 0.525 -> 0.524 | 0.574 | 1.00 | +0.221 | 0.051 | 5/5 | no (not beyond state) |
| back | linear | 0.072 -> 0.071 | 0.352 -> 0.356 | 0.788 -> 0.787 | 0.701 | 1.00 | +0.692 | 0.048 | 5/5 | YES (beyond state) |
| nb300 | STATE baseline | 0.223 -> 0.251 | 0.339 -> 0.335 | 0.789 -> 0.761 | 0.615 | 0.95 | +0.491 | 0.041 | 5/5 | YES |
| nb300 | path | 0.007 -> 0.008 | 0.271 -> 0.271 | 0.931 -> 0.931 | 0.861 | 1.00 | +0.916 | 0.007 | 5/5 | YES (beyond state) |
| nb300 | flow | 0.010 -> 0.011 | 0.280 -> 0.280 | 0.935 -> 0.935 | 0.851 | 1.00 | +0.912 | 0.013 | 5/5 | YES (beyond state) |
| nb300 | regime | 0.213 -> 0.213 | 0.304 -> 0.304 | 0.810 -> 0.811 | 0.645 | 1.00 | +0.551 | 0.022 | 5/5 | no (not beyond state) |
| nb300 | linear | 0.017 -> 0.017 | 0.266 -> 0.265 | 0.899 -> 0.899 | 0.853 | 1.00 | +0.869 | 0.025 | 5/5 | YES (beyond state) |
| hitnb_t1 | STATE baseline | 0.018 -> 0.029 | 0.058 -> 0.091 | 0.175 -> 0.144 | 0.633 | 0.77 | +0.126 | 0.017 | 5/5 | YES |
| hitnb_t1 | path | 0.005 -> 0.006 | 0.061 -> 0.062 | 0.120 -> 0.120 | 0.683 | 0.95 | +0.096 | 0.018 | 5/5 | no (not beyond state) |
| hitnb_t1 | flow | 0.003 -> 0.003 | 0.068 -> 0.068 | 0.154 -> 0.155 | 0.714 | 0.98 | +0.157 | 0.017 | 5/5 | YES (beyond state) |
| hitnb_t1 | regime | 0.019 -> 0.019 | nan -> nan | 0.089 -> 0.089 | 0.557 | 0.99 | +0.029 | 0.017 | 4/5 | no (not beyond state) |
| hitnb_t1 | linear | 0.010 -> 0.011 | 0.059 -> 0.057 | 0.147 -> 0.146 | 0.722 | 0.98 | +0.152 | 0.009 | 5/5 | YES (beyond state) |
| hitnb_t2 | STATE baseline | 0.057 -> 0.063 | 0.133 -> 0.173 | 0.367 -> 0.313 | 0.628 | 0.83 | +0.279 | 0.027 | 5/5 | YES |
| hitnb_t2 | path | 0.007 -> 0.006 | 0.124 -> 0.125 | 0.348 -> 0.346 | 0.737 | 1.00 | +0.330 | 0.038 | 5/5 | YES (beyond state) |
| hitnb_t2 | flow | 0.047 -> 0.046 | 0.128 -> 0.126 | 0.380 -> 0.380 | 0.724 | 1.00 | +0.319 | 0.045 | 5/5 | YES (beyond state) |
| hitnb_t2 | regime | 0.054 -> 0.054 | 0.168 -> 0.169 | 0.218 -> 0.219 | 0.619 | 0.99 | +0.096 | 0.012 | 5/5 | no (not beyond state) |
| hitnb_t2 | linear | 0.003 -> 0.004 | 0.132 -> 0.135 | 0.358 -> 0.356 | 0.750 | 1.00 | +0.347 | 0.035 | 5/5 | YES (beyond state) |
| hitnb_entry | STATE baseline | 0.077 -> 0.080 | 0.306 -> 0.390 | 0.489 -> 0.449 | 0.621 | 0.92 | +0.384 | 0.008 | 5/5 | YES |
| hitnb_entry | path | 0.017 -> 0.017 | 0.200 -> 0.203 | 0.551 -> 0.552 | 0.746 | 1.00 | +0.515 | 0.022 | 5/5 | YES (beyond state) |
| hitnb_entry | flow | 0.028 -> 0.028 | 0.246 -> 0.240 | 0.596 -> 0.599 | 0.747 | 1.00 | +0.539 | 0.035 | 5/5 | YES (beyond state) |
| hitnb_entry | regime | 0.030 -> 0.032 | nan -> nan | 0.393 -> 0.397 | 0.605 | 1.01 | +0.168 | 0.047 | 5/5 | no (not beyond state) |
| hitnb_entry | linear | 0.035 -> 0.038 | 0.217 -> 0.215 | 0.620 -> 0.620 | 0.766 | 0.98 | +0.589 | 0.031 | 5/5 | YES (beyond state) |

## POOLED (2024-07 to 2026-12, 5 month-block folds)
| question | member | decile 1 predicted -> realised | decile 5 | decile 10 | AUC | calibration slope | top - bottom decile (mean over folds) | SE across folds | folds positive | skilled voter |
|---|---|---|---|---|---|---|---|---|---|---|
| p_stop | STATE baseline | 0.094 -> 0.101 | 0.165 -> 0.162 | 0.656 -> 0.643 | 0.667 | 0.97 | +0.503 | 0.035 | 5/5 | YES |
| p_stop | path | nan -> nan | 0.102 -> 0.102 | 0.667 -> 0.666 | 0.810 | 1.00 | +0.659 | 0.024 | 5/5 | YES (beyond state) |
| p_stop | flow | nan -> nan | 0.127 -> 0.127 | 0.668 -> 0.669 | 0.790 | 1.00 | +0.673 | 0.025 | 5/5 | YES (beyond state) |
| p_stop | regime | nan -> nan | nan -> nan | 0.471 -> 0.470 | 0.749 | 1.00 | +0.484 | 0.014 | 5/5 | YES (beyond state) |
| p_stop | linear | nan -> nan | 0.128 -> 0.128 | 0.670 -> 0.671 | 0.798 | 1.00 | +0.676 | 0.021 | 5/5 | YES (beyond state) |
| p_target | STATE baseline | nan -> nan | nan -> nan | 0.766 -> 0.764 | 0.896 | 0.98 | +0.763 | 0.013 | 5/5 | YES |
| p_target | path | nan -> nan | nan -> nan | 0.699 -> 0.698 | 0.896 | 1.00 | +0.696 | 0.019 | 5/5 | no (not beyond state) |
| p_target | flow | nan -> nan | nan -> nan | 0.743 -> 0.742 | 0.899 | 1.00 | +0.737 | 0.016 | 5/5 | no (not beyond state) |
| p_target | regime | nan -> nan | nan -> nan | 0.476 -> 0.476 | 0.848 | 1.00 | +0.474 | 0.008 | 5/5 | no (not beyond state) |
| p_target | linear | nan -> nan | nan -> nan | 0.736 -> 0.736 | 0.907 | 1.00 | +0.739 | 0.016 | 5/5 | no (not beyond state) |
| back | STATE baseline | 0.167 -> 0.181 | 0.371 -> 0.381 | 0.688 -> 0.682 | 0.637 | 0.96 | +0.459 | 0.011 | 5/5 | YES |
| back | path | 0.024 -> 0.027 | 0.276 -> 0.278 | 0.837 -> 0.837 | 0.822 | 1.00 | +0.810 | 0.014 | 5/5 | YES (beyond state) |
| back | flow | 0.037 -> 0.037 | 0.313 -> 0.308 | 0.811 -> 0.812 | 0.797 | 1.00 | +0.767 | 0.008 | 5/5 | YES (beyond state) |
| back | regime | 0.299 -> 0.303 | 0.381 -> 0.382 | 0.503 -> 0.504 | 0.563 | 0.99 | +0.196 | 0.032 | 5/5 | no (not beyond state) |
| back | linear | 0.080 -> 0.083 | 0.344 -> 0.344 | 0.751 -> 0.752 | 0.714 | 1.00 | +0.668 | 0.019 | 5/5 | YES (beyond state) |
| nb300 | STATE baseline | 0.210 -> 0.213 | 0.326 -> 0.333 | 0.769 -> 0.763 | 0.611 | 0.98 | +0.474 | 0.016 | 5/5 | YES |
| nb300 | path | 0.007 -> 0.007 | 0.215 -> 0.215 | 0.932 -> 0.932 | 0.876 | 1.00 | +0.923 | 0.007 | 5/5 | YES (beyond state) |
| nb300 | flow | 0.011 -> 0.011 | 0.259 -> 0.259 | 0.932 -> 0.932 | 0.866 | 1.00 | +0.914 | 0.008 | 5/5 | YES (beyond state) |
| nb300 | regime | 0.202 -> 0.202 | nan -> nan | 0.755 -> 0.755 | 0.656 | 1.00 | +0.557 | 0.017 | 5/5 | YES (beyond state) |
| nb300 | linear | 0.016 -> 0.016 | 0.234 -> 0.234 | 0.901 -> 0.901 | 0.866 | 1.00 | +0.881 | 0.014 | 5/5 | YES (beyond state) |
| hitnb_t1 | STATE baseline | 0.023 -> 0.030 | 0.058 -> 0.062 | 0.150 -> 0.131 | 0.619 | 0.86 | +0.103 | 0.014 | 5/5 | YES |
| hitnb_t1 | path | 0.008 -> 0.008 | 0.048 -> 0.047 | 0.122 -> 0.122 | 0.723 | 1.00 | +0.104 | 0.012 | 5/5 | YES (beyond state) |
| hitnb_t1 | flow | 0.019 -> 0.019 | 0.054 -> 0.053 | 0.139 -> 0.138 | 0.698 | 1.00 | +0.119 | 0.012 | 5/5 | YES (beyond state) |
| hitnb_t1 | regime | 0.030 -> 0.030 | 0.064 -> 0.063 | 0.092 -> 0.092 | 0.637 | 1.01 | +0.055 | 0.015 | 5/5 | no (not beyond state) |
| hitnb_t1 | linear | 0.000 -> 0.000 | 0.049 -> 0.049 | 0.145 -> 0.145 | 0.726 | 1.00 | +0.138 | 0.011 | 5/5 | YES (beyond state) |
| hitnb_t2 | STATE baseline | 0.054 -> 0.061 | 0.144 -> 0.161 | 0.329 -> 0.309 | 0.629 | 0.92 | +0.259 | 0.021 | 5/5 | YES |
| hitnb_t2 | path | 0.035 -> 0.035 | 0.127 -> 0.125 | 0.332 -> 0.332 | 0.720 | 1.00 | +0.305 | 0.023 | 5/5 | YES (beyond state) |
| hitnb_t2 | flow | 0.041 -> 0.041 | 0.132 -> 0.132 | 0.344 -> 0.342 | 0.712 | 0.99 | +0.292 | 0.023 | 5/5 | YES (beyond state) |
| hitnb_t2 | regime | 0.068 -> 0.068 | 0.165 -> 0.166 | 0.217 -> 0.217 | 0.614 | 1.00 | +0.108 | 0.009 | 5/5 | no (not beyond state) |
| hitnb_t2 | linear | 0.022 -> 0.023 | 0.126 -> 0.125 | 0.347 -> 0.346 | 0.739 | 1.00 | +0.328 | 0.026 | 5/5 | YES (beyond state) |
| hitnb_entry | STATE baseline | 0.077 -> 0.077 | 0.297 -> 0.308 | 0.474 -> 0.451 | 0.615 | 0.96 | +0.337 | 0.010 | 5/5 | YES |
| hitnb_entry | path | 0.030 -> 0.030 | 0.250 -> 0.249 | 0.568 -> 0.564 | 0.751 | 0.99 | +0.516 | 0.022 | 5/5 | YES (beyond state) |
| hitnb_entry | flow | 0.046 -> 0.046 | 0.231 -> 0.232 | 0.629 -> 0.621 | 0.747 | 0.99 | +0.564 | 0.015 | 5/5 | YES (beyond state) |
| hitnb_entry | regime | 0.201 -> 0.200 | 0.272 -> 0.272 | 0.403 -> 0.400 | 0.621 | 0.99 | +0.198 | 0.036 | 5/5 | no (not beyond state) |
| hitnb_entry | linear | 0.044 -> 0.041 | 0.221 -> 0.219 | 0.626 -> 0.620 | 0.756 | 0.99 | +0.587 | 0.022 | 5/5 | YES (beyond state) |


## m_rest and v_rest from the 5-class probabilities (pooled)
Fixed class mid-points in R of the rest (o = open result, T = target distance, both in R): full stop -(1 + o); small loss -0.3; flat 0; part target 0.4 x max(T - o, 0.25); target max(T - o, 0). m_rest = sum p x mid; v_rest = sum p x (mid - m_rest)^2, floored at 0.0369. Spearman is small; the decile spread of the realised rest R is what carries.
| member | class one-vs-rest AUC (full stop / small loss / flat / part target / target) | log-loss vs base | Spearman(m_rest, realised rest R) | realised mean rest R, top decile of m | bottom decile | top - bottom (mean over folds) | SE | folds positive |
|---|---|---|---|---|---|---|---|---|
| path | 0.803 / 0.665 / 0.712 / 0.689 / 0.897 | 1.085 vs 1.640 | +0.028 | +0.141 | -0.049 | +0.204 | 0.052 | 5/5 |
| flow | 0.790 / 0.668 / 0.705 / 0.701 / 0.898 | 1.061 vs 1.640 | +0.027 | +0.106 | -0.063 | +0.178 | 0.029 | 5/5 |
| regime | 0.755 / 0.643 / 0.667 / 0.681 / 0.851 | 1.244 vs 1.640 | -0.001 | -0.028 | +0.111 | -0.128 | 0.030 | 0/5 |
| linear | 0.808 / 0.669 / 0.708 / 0.708 / 0.910 | 1.047 vs 1.640 | +0.042 | +0.120 | -0.093 | +0.255 | 0.069 | 5/5 |
| mean | 0.818 / 0.682 / 0.726 / 0.709 / 0.909 | 1.008 vs 1.640 | +0.039 | +0.137 | -0.113 | +0.277 | 0.064 | 5/5 |

