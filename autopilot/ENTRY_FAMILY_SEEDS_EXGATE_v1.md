# ENTRY_FAMILY_SEEDS_EXGATE_v1 (EX-GATE, 1753Z item (a) and (b): the best-of-N noise measured; job 1 entry trend; research only; DRAFT book types, relay to confirm)
Method: the 540-task sweep re-run as 10 SEEDS on 15 key cells (session x label x scope), 17 variants each (the 15 of ENTRY_FAMILY_SWEEP_EXGATE_v1 plus QUANTILE LightGBM (the 20% quantile of the rest of the move as a risk score) and LightGBM with HAWKES-type inputs (EWMA self-exciting print intensity, half-lives 5 / 30 / 120 s, buy / sell / count, excitation ratio; NOT an MLE Hawkes fit)). Each seed re-draws the model seeds, the subsamples and the FOLD ASSIGNMENT of the training months (random balanced month-to-fold map, for the out-of-fold lines); the temporal train / test split is fixed. 2,550 tasks in all (2,382 serverC, 168 box 1). Per family and cell: mean and sd over the 10 seeds of the right share at the 8-per-100 line, and the AUC. Tables: ENTRY_FAMILY_SEEDS_SUMMARY_EXGATE_v1.csv, ENTRY_FAMILY_SEEDS_BY_FAMILY_EXGATE_v1.csv.
## 1. How big is the best-of-N noise (right share at the 8-per-100 line, held-out; 'best of N' = best of the 17 variants in ONE seed, averaged over seeds; 'median' = the median variant)
| session | label | scope | base | best of 17 | median variant | optimism | typical sd of one family across seeds |
|---|---|---|---|---|---|---|---|
| Asia | FULLSTOP | all books | 0.309 | 0.704 | 0.682 | 0.022 | 0.015 |
| Asia | FULLSTOP | fade | 0.310 | 0.721 | 0.687 | 0.034 | 0.015 |
| Asia | FULLSTOP | non-KO-FIB | 0.241 | 0.446 | 0.400 | 0.046 | 0.018 |
| Asia | STOP300 | all | 0.039 | 0.181 | 0.123 | 0.058 | 0.012 |
| Asia | A2 | all | 0.180 | 0.328 | 0.292 | 0.037 | 0.015 |
| NY AM | FULLSTOP | non-fade | 0.313 | 0.730 | 0.624 | 0.106 | 0.035 |
| NY AM | FULLSTOP | fade | 0.320 | 0.645 | 0.517 | 0.128 | 0.054 |
| NY AM | A2 | non-fade | 0.254 | 0.387 | 0.339 | 0.048 | 0.022 |
| NY AM | STOP300 | non-fade | 0.105 | 0.280 | 0.229 | 0.052 | 0.019 |
| London | FULLSTOP | all | 0.093 | 0.269 | 0.214 | 0.055 | 0.014 |
| London | A2 | all | 0.088 | 0.237 | 0.185 | 0.053 | 0.010 |
| NY PM | FULLSTOP | non-fade | 0.274 | 0.483 | 0.441 | 0.042 | 0.021 |
| NY PM | FULLSTOP | fade (NP-DELTA) | 0.346 | 0.560 | 0.476 | 0.084 | 0.019 |
| NY PM | A2 | non-fade | 0.183 | 0.317 | 0.277 | 0.040 | 0.014 |
| NY PM | STOP300 | non-fade | 0.096 | 0.302 | 0.271 | 0.031 | 0.008 |
So a single-seed 'best family' is flattered by 0.02-0.06 over the median variant (0.04-0.13 on the NY AM FULLSTOP cells, where the held-out set is small: 993 and 619 entries). One family's own sd across seeds is 0.01-0.05.
## 2. Which family is best, once the seed noise is averaged
The best family by mean right share changes in every cell (SVM-RBF, LightGBM+Hawkes, LightGBM+anomaly, logistic, GP, extra-trees, spline-additive, kNN, recency-weighted LightGBM, quantile LightGBM, LightGBM alt) and its lead over the second is inside one sd in 11 of the 15 cells (e.g. Asia FULLSTOP all: SVM-RBF 0.692 +/- 0.005 against Hawkes-LightGBM 0.689; NY AM A2: LightGBM alt 0.366 +/- 0.038 against recency 0.363). LightGBM default ranks 3rd to 13th of 17 (5th, 6th, 3rd, 13th, 8th in Asia; 9th in NY AM FULLSTOP; 12th in London).
Mean over the 15 cells (AUC; right share at the 8-per-100 line; sd across seeds): extra-trees 0.734 / 0.401 / 0.020, spline-additive 0.728 / 0.400 / 0.011, Gaussian process 0.726 / 0.396 / 0.025, logistic 0.725 / 0.397 / 0.015, logistic + interactions 0.724, random forest 0.719, recency LightGBM 0.718, Hawkes-LightGBM 0.718, anomaly LightGBM 0.717, XGBoost 0.717, LightGBM default 0.717, LightGBM alt 0.715, CatBoost 0.714, kNN 0.706, QUANTILE LightGBM 0.701 (right 0.350), SVM-RBF 0.669, MLP 0.614 (right 0.341, sd 0.052).
## 3. The two new families
- HAWKES-type intensity inputs: LightGBM with them 0.718 AUC / 0.379 right against LightGBM default 0.717 / 0.382: NO GAIN (the extra excitation inputs are covered by the tape inputs already in the 77).
- QUANTILE model of the rest of the move: 0.701 AUC, right 0.350: WORSE than the classifiers (a regression on the rest-of-move R as a risk score loses the label's shape).
## 4. Reading and the families still not run
The only robust statement is the one the single seed gave: the plain additive models and extra-trees match or edge the boosted trees, the MLP and SVM-RBF do not, and no family is a named winner (the lead of the best is inside the best-of-17 optimism of 0.02-0.13 and its own sd). Survival (Cox) is not run on job 1 (lifelines lives in EX-LON's venv_seq; the 5-minute-stop label covers 'time to the stop' at entry); stacking as a pack is not built; sequence nets and RL do not apply at the entry second. NOT measured: money; the 'blend' of the top families as a pack.
