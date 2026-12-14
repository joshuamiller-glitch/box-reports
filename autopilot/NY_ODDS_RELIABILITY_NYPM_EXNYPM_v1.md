# NY_ODDS_RELIABILITY_NYPM_EXNYPM_v1 (EX-NYPM, 14 Dec 2026): NY PM odds members under the 2200Z design and the common voter rule (out of fold, tape, bare states; labels = EX-GATE EXGATE_V2_ODDS_LABELS_NYPM_v2)
Members: path / trade-state trees (all 42 inputs), order-flow trees (sv, cn, vol, short-window moves + the open result), regime trees (range, desk, time of day, book; no path), logistic anchor (all inputs); the kNN on trade shape and the two memory lengths are not built yet. Trees: LightGBM, trained on every 5th second, 5 month-block folds, trade-weighted (each trade counts once) with a 6-month half-life. Odds are calibrated by isotonic regression on the out-of-fold raw outputs. Roll-day trades excluded.
COMMON VOTER RULE (registered 14 Dec ~22:10Z, the same for all three authors): a member votes on a question only if (1) calibration slope on the out-of-fold deciles in [0.5, 1.5]; (2) the top-minus-bottom decile outcome difference > 2 SE across the 5 month-block folds (SE = sd / sqrt(5)); (3) the sign positive in at least 4 of 5 folds; (4) AUC > 0.52.
READ THIS FIRST (honest caveat): the row-level AUCs below are LARGE (0.7 to 0.9) mostly because the odds are functions of the current STATE of the trade (open result, progress to the target, time since the best). The last column group compares each member with a bucket baseline that knows ONLY the open result (7 bins) and progress to the target (6 bins): where the members are not above the baseline they add nothing beyond the state. Part of every hazard-type AUC is proximity to the stop, not foresight. Also, p_stop and p_target are trade-level outcomes repeated on every row of the trade, so the folds (months) are the honest noise unit, not rows.
## 1. Reliability per question and member (deciles of the predicted odds against the realised rate)
| question | member | decile 1 predicted -> realised | decile 5 | decile 10 | AUC | calibration slope | top - bottom decile (mean over folds) | SE across folds | folds positive | skilled voter |
|---|---|---|---|---|---|---|---|---|---|---|
| p_stop | path | nan -> nan | 0.102 -> 0.102 | 0.667 -> 0.666 | 0.810 | 1.00 | +0.659 | 0.024 | 5/5 | YES |
| p_stop | flow | nan -> nan | 0.127 -> 0.127 | 0.668 -> 0.669 | 0.790 | 1.00 | +0.673 | 0.025 | 5/5 | YES |
| p_stop | regime | nan -> nan | nan -> nan | 0.471 -> 0.470 | 0.749 | 1.00 | +0.484 | 0.014 | 5/5 | YES |
| p_stop | linear | nan -> nan | 0.128 -> 0.128 | 0.670 -> 0.671 | 0.798 | 1.00 | +0.676 | 0.021 | 5/5 | YES |
| p_target | path | nan -> nan | nan -> nan | 0.699 -> 0.698 | 0.896 | 1.00 | +0.696 | 0.019 | 5/5 | YES |
| p_target | flow | nan -> nan | nan -> nan | 0.743 -> 0.742 | 0.899 | 1.00 | +0.737 | 0.016 | 5/5 | YES |
| p_target | regime | nan -> nan | nan -> nan | 0.476 -> 0.476 | 0.848 | 1.00 | +0.474 | 0.008 | 5/5 | YES |
| p_target | linear | nan -> nan | nan -> nan | 0.736 -> 0.736 | 0.907 | 1.00 | +0.739 | 0.016 | 5/5 | YES |
| back | path | 0.024 -> 0.027 | 0.276 -> 0.278 | 0.837 -> 0.837 | 0.822 | 1.00 | +0.810 | 0.014 | 5/5 | YES |
| back | flow | 0.037 -> 0.037 | 0.313 -> 0.308 | 0.811 -> 0.812 | 0.797 | 1.00 | +0.767 | 0.008 | 5/5 | YES |
| back | regime | 0.299 -> 0.303 | 0.381 -> 0.382 | 0.503 -> 0.504 | 0.563 | 0.99 | +0.196 | 0.032 | 5/5 | YES |
| back | linear | 0.080 -> 0.083 | 0.344 -> 0.344 | 0.751 -> 0.752 | 0.714 | 1.00 | +0.668 | 0.019 | 5/5 | YES |
| nb300 | path | 0.007 -> 0.007 | 0.215 -> 0.215 | 0.932 -> 0.932 | 0.876 | 1.00 | +0.923 | 0.007 | 5/5 | YES |
| nb300 | flow | 0.011 -> 0.011 | 0.259 -> 0.259 | 0.932 -> 0.932 | 0.866 | 1.00 | +0.914 | 0.008 | 5/5 | YES |
| nb300 | regime | 0.202 -> 0.202 | nan -> nan | 0.755 -> 0.755 | 0.656 | 1.00 | +0.557 | 0.017 | 5/5 | YES |
| nb300 | linear | 0.016 -> 0.016 | 0.234 -> 0.234 | 0.901 -> 0.901 | 0.866 | 1.00 | +0.881 | 0.014 | 5/5 | YES |
| hitnb_t1 | path | 0.008 -> 0.008 | 0.048 -> 0.047 | 0.122 -> 0.122 | 0.723 | 1.00 | +0.104 | 0.012 | 5/5 | YES |
| hitnb_t1 | flow | 0.019 -> 0.019 | 0.054 -> 0.053 | 0.139 -> 0.138 | 0.698 | 1.00 | +0.119 | 0.012 | 5/5 | YES |
| hitnb_t1 | regime | 0.030 -> 0.030 | 0.064 -> 0.063 | 0.092 -> 0.092 | 0.637 | 1.01 | +0.055 | 0.015 | 5/5 | YES |
| hitnb_t1 | linear | 0.000 -> 0.000 | 0.049 -> 0.049 | 0.145 -> 0.145 | 0.726 | 1.00 | +0.138 | 0.011 | 5/5 | YES |
| hitnb_t2 | path | 0.035 -> 0.035 | 0.127 -> 0.125 | 0.332 -> 0.332 | 0.720 | 1.00 | +0.305 | 0.023 | 5/5 | YES |
| hitnb_t2 | flow | 0.041 -> 0.041 | 0.132 -> 0.132 | 0.344 -> 0.342 | 0.712 | 0.99 | +0.292 | 0.023 | 5/5 | YES |
| hitnb_t2 | regime | 0.068 -> 0.068 | 0.165 -> 0.166 | 0.217 -> 0.217 | 0.614 | 1.00 | +0.108 | 0.009 | 5/5 | YES |
| hitnb_t2 | linear | 0.022 -> 0.023 | 0.126 -> 0.125 | 0.347 -> 0.346 | 0.739 | 1.00 | +0.328 | 0.026 | 5/5 | YES |
| hitnb_entry | path | 0.030 -> 0.030 | 0.250 -> 0.249 | 0.568 -> 0.564 | 0.751 | 0.99 | +0.516 | 0.022 | 5/5 | YES |
| hitnb_entry | flow | 0.046 -> 0.046 | 0.231 -> 0.232 | 0.629 -> 0.621 | 0.747 | 0.99 | +0.564 | 0.015 | 5/5 | YES |
| hitnb_entry | regime | 0.201 -> 0.200 | 0.272 -> 0.272 | 0.403 -> 0.400 | 0.621 | 0.99 | +0.198 | 0.036 | 5/5 | YES |
| hitnb_entry | linear | 0.044 -> 0.041 | 0.221 -> 0.219 | 0.626 -> 0.620 | 0.756 | 0.99 | +0.587 | 0.022 | 5/5 | YES |

## 2. What each member adds beyond the state-bucket baseline (pooled out-of-fold AUC)
| question | base rate (trade-weighted) | bucket baseline AUC (open result x progress) | best member | its AUC | skilled voters under the common rule |
|---|---|---|---|---|---|
| p_stop | 0.297 | 0.667 | linear | 0.798 | path, flow, regime, linear |
| p_target | 0.299 | 0.896 | linear | 0.907 | path, flow, regime, linear |
| back | 0.412 | 0.636 | path | 0.822 | path, flow, regime, linear |
| nb300 | 0.483 | 0.611 | path | 0.876 | path, flow, regime, linear |
| hitnb_t1 | 0.077 | 0.619 | linear | 0.726 | path, flow, regime, linear |
| hitnb_t2 | 0.176 | 0.629 | linear | 0.739 | path, flow, regime, linear |
| hitnb_entry | 0.291 | 0.616 | linear | 0.756 | path, flow, regime, linear |

## 3. The 5-class rest of the trade (full stop / small loss / flat / part target / target): m_rest and v_rest from the class probabilities
Fixed class mid-points in R of the REST (open result now = o, target distance = T, both in R): full stop -(1 + o); small loss -0.3; flat 0; part target 0.4 x max(T - o, 0.25); target max(T - o, 0). m_rest = sum of p_class x mid; v_rest = sum of p_class x (mid - m_rest)^2, floored at 0.0369 (the 1st percentile of the out-of-fold class variance). The table is the out-of-fold read-out of m_rest: top decile against bottom decile of m_rest in realised rest R (clipped to [-1, +target]), difference averaged over the five folds.
| member | class one-vs-rest AUC (full stop / small loss / flat / part target / target) | log-loss vs base | Spearman(m_rest, realised rest R) | realised mean rest R, top decile of m | bottom decile | top - bottom (mean over folds) | SE | folds positive |
|---|---|---|---|---|---|---|---|---|
| path | 0.803 / 0.665 / 0.712 / 0.689 / 0.897 | 1.085 vs 1.640 | +0.028 | +0.141 | -0.049 | +0.204 | 0.052 | 5/5 |
| flow | 0.790 / 0.668 / 0.705 / 0.701 / 0.898 | 1.061 vs 1.640 | +0.027 | +0.106 | -0.063 | +0.178 | 0.029 | 5/5 |
| regime | 0.755 / 0.643 / 0.667 / 0.681 / 0.851 | 1.244 vs 1.640 | -0.001 | -0.028 | +0.111 | -0.128 | 0.030 | 0/5 |
| linear | 0.808 / 0.669 / 0.708 / 0.708 / 0.910 | 1.047 vs 1.640 | +0.042 | +0.120 | -0.093 | +0.255 | 0.069 | 5/5 |
| mean | 0.818 / 0.682 / 0.726 / 0.709 / 0.909 | 1.008 vs 1.640 | +0.039 | +0.137 | -0.113 | +0.277 | 0.064 | 5/5 |

Reading: the class probabilities are informative (log-loss about 1.0 against 1.64 for the base rates; one-vs-rest AUC 0.7 to 0.9, again mostly state), and m_rest separates the realised mean rest R by about +0.2 to +0.28 R between the top and bottom decile in 5 of 5 folds for the path, flow, linear members and their mean; the REGIME member's m_rest points the wrong way (0 of 5 folds) and must abstain. Row-level rank correlation with the realised rest is small (Spearman +0.03 to +0.04): m_rest ranks the extremes, not the middle.
## 4. Not answerable / adds nothing (this table)
- Regime member on m_rest: no skill (0 of 5 folds; negative difference). Abstains.
- p_target: the bucket baseline (open result x progress) is as good as any member (0.896 against 0.896 to 0.907): the members add nothing beyond the state for this question; it should be used through the state, not through a member.
- Stop-level 'hit then new best' labels (tighten_1, tighten_2, entry): members 0.72 to 0.76 against the baseline 0.62: real but modest; stop_asis 'hit then new best' is not labelled (by construction).
