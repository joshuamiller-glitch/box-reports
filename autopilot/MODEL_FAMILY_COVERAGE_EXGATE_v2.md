# MODEL_FAMILY_COVERAGE_EXGATE_v2 (EX-GATE, re-post of v1 with what was run since; times are date -u; v1 unchanged)
## COUNT: families tried / families listed (13 numbered families of 1700Z + 14 first passage + 15 band chain), by job and session
| job | Asia | NY AM | London | NY PM | families tried (of 15 listed) |
|---|---|---|---|---|---|
| JOB 1 entry trend (fullstop / 5-minute stop / A2 labels) | 6 of 13 (+ first passage and regime as inputs) | same | same | same | families 1 (6 variants), 2 (3), 3 (kNN, SVM, GP), 4 (MLP), 10 (recency-weighted), 12 (isolation score) |
| JOB 1 as INPUTS (no gain): hidden-state / Kalman / EWMA / microprice / stretch / robust speed | family 6 as inputs: tried | tried | tried | tried | 6 (HMM, Kalman), 14 (first passage, built for the ladder rows) |
| JOB 2 post entry (early cut, take, give-back, stop-to-entry) | EX-LON owns (trees + logistic on stop-300; GRU / hazard in progress) | EX-NYPM | EX-LON | EX-NYPM | my part: the second-stage check of inputs 1620Z-1710Z (London, Asia) |
Not tried anywhere yet: 5 (sequence nets on the entry job; torch only in EX-LON's venv_seq), 7 survival on job 2 (EX-LON / EX-NYPM), 8 quantile, 9 Hawkes, 11 stacking as a pack (averages only), 13 offline RL (the one NY fitted-Q attempt of 13 Dec stands), 15 band chain (not built; recipe pending).
## Status per family (changes since v1: entry job rows)
| family | tried now (JOB 1) | result (ENTRY_FAMILY_SWEEP_EXGATE_v1.md) |
|---|---|---|
| 1 LightGBM default / alt, XGBoost, CatBoost | yes, 4 variants x 4 sessions x 3 labels | mean AUC 0.709-0.714; not better than the additive and randomised-tree variants |
| 1 random forest, extra-trees | yes | mean AUC 0.716 / 0.719; extra-trees in the top three by AUC in 21 of 30 cells |
| 2 logistic, + interactions, spline-additive | yes | 0.722 / 0.707 / 0.723: spline-additive and logistic match the boosted trees |
| 3 kNN, SVM-RBF, Gaussian process | yes | 0.702 / 0.659 / 0.720; gp is best-by-right in 6 cells but on a 1,800-row fit; kNN, SVM and GP agree with the trees only 0.3-0.6 (rank correlation) |
| 4 tabular MLP | yes | 0.586: worse than every other family |
| 5 sequence nets | no (job 1 has no path at the entry; the GRU exists on job 2: Asia take member, NY PASS 3a no read) | |
| 6 HMM, Kalman, EWMA vol, microprice | as INPUTS | no gain on Asia / NY PM; marginal on NY AM A2 (HMM, microprice); not a family result |
| 7 survival / hazard | no (job 2) | Cox on NY before-the-half cut: no read (13 Dec) |
| 8 quantile, 9 Hawkes, 11 stacking, 13 RL | no | |
| 10 adaptive (recency-weighted refit) | yes | mean AUC 0.718; best in NY AM A2 non-fade (0.372) and NY PM FULLSTOP; no consistent gain over the fixed fit |
| 12 oddness (isolation-forest score as an input) | yes | 0.710: no gain |
| 14 first-passage odds | built for London / Asia / NY ladder rows (MOMFADE_FP_FEATURES_*); not yet used in a retrain | |
| 15 band chain, 16 graded cut | not built / waits for the cut members | |
## Where each result is: ENTRY_FAMILY_SWEEP_EXGATE_v1.md (this sweep), MOMFADE_CHECK_EXGATE_v1.md and MOMFADE_CHECK_LONDON / ASIA CSVs (second-stage check of the 1620Z-1730Z inputs on EX-LON's odds), ENTRY_DIRECTION_*_EXGATE_v1.md, ENTRY_TREND_VS_RULE_ASIA_EXGATE_v1.md, ASIA_ENTRY_PACK_EXGATE_v1.md, EARLYCUT_ASIA_CHECK / PACK_CHECK_ASIA_CUT3_H300S pages.
