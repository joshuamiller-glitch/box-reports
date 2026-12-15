# JOB C NY, first pass: model families beside the current members on the ladder questions (EX-NYPM, 15 Dec 2026; relay 1700Z)

Same inputs for every family (the 42 NY path inputs of the packs, the NY recipe pages), same folds (month index mod 5, out-of-fold), fitted on training folds only, trained on every 25th row of the training folds and scored on every 5th row of the held-out fold (the current members are the stored out-of-fold scores of the stride-5 path trees, scored on the same rows). Last six months = entry date from 2026-06-14. AUC; "within bins" = AUC inside the state bins (open result x progress to target) averaged by rows; "agreement" = rank correlation with the current members (a copy adds nothing). No profit tables, no windows, no dial cells (so no shrunk figures in this pass). Momentum (1620Z) and first-passage (1710Z) features: EX-GATE's NY files are not on serverC yet (only Asia and London MOMFADE files), so they are NOT in this pass.

**FAMILIES TRIED in this pass: 7 (5 on every question: boosted trees refit on the same stride, extremely randomised trees, random forest, additive spline logistic, MLP; 1 competing-risks multiclass trees on the two questions it can answer; plus the current members as the baseline). Not run (reason): sequence nets GRU / TCN / transformer (no torch on either box, numpy GRU not written), HMM / Kalman / change-point (EX-GATE 1650Z Kalman not delivered for NY), Hawkes point process, quantile models, offline RL, anomaly score (not in this pass; see EX-GATE's coverage page MODEL_FAMILY_COVERAGE_EXGATE_v1.md).**

### NY PM: p_is_high

| family | AUC last six months | AUC out-of-fold all | AUC within state bins | agreement with the current members (rank corr) |
|---|---|---|---|---|
| current members (path trees, stride 5, out-of-fold) | 0.741 | 0.741 | 0.690 | 1.00 |
| boosted trees (LightGBM, same stride) | 0.754 | 0.747 | 0.706 | 0.89 |
| extremely randomised trees | 0.752 | 0.755 | 0.715 | 0.85 |
| random forest | 0.752 | 0.748 | 0.705 | 0.87 |
| additive (spline) logistic | 0.742 | 0.750 | 0.711 | 0.82 |
| MLP (64,32) | 0.581 | 0.596 | 0.574 | 0.34 |

### NY PM: p_back (reversal, halved before a new best)

| family | AUC last six months | AUC out-of-fold all | AUC within state bins | agreement with the current members (rank corr) |
|---|---|---|---|---|
| current members (path trees, stride 5, out-of-fold) | 0.794 | 0.800 | 0.778 | 1.00 |
| boosted trees (LightGBM, same stride) | 0.796 | 0.800 | 0.778 | 0.96 |
| extremely randomised trees | 0.788 | 0.794 | 0.775 | 0.95 |
| random forest | 0.796 | 0.801 | 0.779 | 0.96 |
| additive (spline) logistic | 0.783 | 0.790 | 0.773 | 0.92 |
| MLP (64,32) | 0.608 | 0.650 | 0.636 | 0.49 |
| competing risks (multiclass trees: new best / reversal / neither within 300 s) | 0.753 | 0.758 | 0.748 | 0.84 |

### NY PM: p_new_best_300

| family | AUC last six months | AUC out-of-fold all | AUC within state bins | agreement with the current members (rank corr) |
|---|---|---|---|---|
| current members (path trees, stride 5, out-of-fold) | 0.861 | 0.876 | 0.858 | 1.00 |
| boosted trees (LightGBM, same stride) | 0.869 | 0.881 | 0.863 | 0.98 |
| extremely randomised trees | 0.859 | 0.876 | 0.856 | 0.97 |
| random forest | 0.863 | 0.877 | 0.858 | 0.97 |
| additive (spline) logistic | 0.862 | 0.875 | 0.855 | 0.96 |
| MLP (64,32) | 0.770 | 0.796 | 0.775 | 0.75 |
| competing risks (multiclass trees: new best / reversal / neither within 300 s) | 0.831 | 0.834 | 0.830 | 0.79 |

### NY AM: p_is_high

| family | AUC last six months | AUC out-of-fold all | AUC within state bins | agreement with the current members (rank corr) |
|---|---|---|---|---|
| current members (path trees, stride 5, out-of-fold) | 0.775 | 0.784 | 0.737 | 1.00 |
| boosted trees (LightGBM, same stride) | 0.781 | 0.797 | 0.749 | 0.89 |
| extremely randomised trees | 0.787 | 0.797 | 0.749 | 0.87 |
| random forest | 0.783 | 0.798 | 0.748 | 0.89 |
| additive (spline) logistic | 0.766 | 0.779 | 0.736 | 0.81 |
| MLP (64,32) | 0.664 | 0.671 | 0.639 | 0.47 |

### NY AM: p_back (reversal, halved before a new best)

| family | AUC last six months | AUC out-of-fold all | AUC within state bins | agreement with the current members (rank corr) |
|---|---|---|---|---|
| current members (path trees, stride 5, out-of-fold) | 0.793 | 0.807 | 0.771 | 1.00 |
| boosted trees (LightGBM, same stride) | 0.798 | 0.810 | 0.771 | 0.96 |
| extremely randomised trees | 0.799 | 0.806 | 0.771 | 0.95 |
| random forest | 0.804 | 0.812 | 0.774 | 0.96 |
| additive (spline) logistic | 0.791 | 0.799 | 0.768 | 0.93 |
| MLP (64,32) | 0.650 | 0.682 | 0.655 | 0.54 |
| competing risks (multiclass trees: new best / reversal / neither within 300 s) | 0.759 | 0.764 | 0.743 | 0.82 |

### NY AM: p_new_best_300

| family | AUC last six months | AUC out-of-fold all | AUC within state bins | agreement with the current members (rank corr) |
|---|---|---|---|---|
| current members (path trees, stride 5, out-of-fold) | 0.876 | 0.875 | 0.850 | 1.00 |
| boosted trees (LightGBM, same stride) | 0.880 | 0.880 | 0.855 | 0.98 |
| extremely randomised trees | 0.876 | 0.876 | 0.848 | 0.97 |
| random forest | 0.878 | 0.877 | 0.850 | 0.97 |
| additive (spline) logistic | 0.875 | 0.876 | 0.848 | 0.96 |
| MLP (64,32) | 0.804 | 0.807 | 0.777 | 0.78 |
| competing risks (multiclass trees: new best / reversal / neither within 300 s) | 0.831 | 0.823 | 0.827 | 0.80 |

## Reading (7 families tried; a winner is named only if it also wins on the last-six-months row)
- NO NEW FAMILY clearly beats the current members: on p_is_high extremely randomised trees (ET) and random forest (RF) are above the current members out of fold (NY PM ET +0.014, RF +0.007; NY AM ET +0.013, RF +0.014) and in the last six months (NY PM ET and RF 0.752 against 0.741; NY AM ET 0.787, RF 0.783 against 0.775), but a plain boosted-tree refit with looser constraints (minimum leaf 300, 200 rounds, stride 25) gets nearly the same (NY PM 0.754 recent; NY AM 0.781 recent, ET still +0.006 above it): most of the gain is the setting of the trees (the current members use a minimum leaf of 800), not the family; rank agreement with the current members 0.85 to 0.89 (a partial copy).
- p_back and p_new_best_300: every tree-type family is within +-0.005 of the current members (agreement 0.95 to 0.98); the spline logistic is 0.005 to 0.01 below; the MLP is 0.10 to 0.15 below (it is the worst here: untuned, 60 iterations, early stopping); the competing-risks multiclass trees are 0.04 to 0.05 BELOW the single-question heads on both questions (agreement 0.79 to 0.84): the time-to-event reading with a combined 300-second window does not beat a head per question.
- Where the number tried matters: 7 families tried; the only gain above 0.01 (p_is_high, ET / RF) is not a new family result and is not a dial-cell claim. The live record remains the judge.
- Still to do when the files land: add the 1620Z momentum and 1710Z first-passage features to the same inputs, sequence nets and HMM / Kalman rows.

Source: /tmp/rb/wb/job_c_families.py, jobc_NP.json, jobc_NY.json.
