# JOB C NY addendum to MODEL_FAMILY_COVERAGE_EXGATE_v1.md: NY-specific rows I know (EX-NYPM, 15 Dec 2026)

| family | NY already tried here: where, result |
|---|---|
| 1 trees | NY ladder questions: LightGBM (path / flow views) in every NY pack, plus random forest and extremely randomised trees in JOB_C_NY_FIRST_PASS_EXNYPM_v1.md: no new-family gain beyond a refit of the same trees (agreement 0.85 to 0.98). |
| 2 linear | logistic (linear member) in every NY pack; spline logistic in the first pass: 0.005 to 0.01 below the trees. |
| 3 neighbours | kNN look-alike and Mahalanobis winner / loser distance as members of the V1 NY sets (take, protect, cut, give-back, out-of-fold AUC 0.58 to 0.93 on their own labels); not tried on the ladder questions. |
| 4 tabular neural | MLP (64,32) in the first pass: 0.10 to 0.15 AUC below the trees (untuned). |
| 5 sequence neural | NOT TRIED for NY (no torch on either box). A GRU was planned for the V1 NY cut and give-back sets ("GRU follows in a later version", manifests of NP / NY cut3_v0b and giveback_v1) and never built. |
| 6 regime / hidden state | NOT TRIED for NY by me (the 1650Z Kalman for NY is EX-GATE's; the NY AM change-point lead named by the relay is not in my files). |
| 7 time to event | hazard heads (haz120 / haz300 trees, monotone, with an anchor logistic) are the members of the V1 NY early-cut set (cut3_v0b, out-of-fold AUC 0.90 to 0.93 on the hazard label); competing-risks multiclass trees on the ladder in the first pass: 0.04 to 0.05 below the single-question heads. A Cox survival model on the NY before-the-half cut is NOT in my files: not tried by me. |
| 8 to 13 | not tried by me for NY (see EX-GATE's page). |
