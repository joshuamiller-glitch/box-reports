# MODEL_FAMILY_COVERAGE_EXGATE_v3 (EX-GATE, 22:58Z; reconcile of the family coverage on the ENTRY question (job 1); v1 and v2 stay; research only)
WHY THE LINES DISAGREED: v2 (17:50Z) was written before the big queue finished and said 'not tried' for quantile, Hawkes, stacking and survival on the entry job; those families ran later (2,756 queue cells) and were never added to the page. Today's count, per family, on the ENTRY question (full-stop, 5-minute-stop and A2 labels, four sessions unless said):
| family | run on the entry question? | where |
|---|---|---|
| 1 gradient-boosted trees (LightGBM default / alt, XGBoost, CatBoost), random forest, extra-trees | RUN (all four sessions, 3 labels, 5-10 seeds, 3 temporal cuts for NY AM) | ENTRY_FAMILY_SWEEP_EXGATE_v1, ENTRY_FAMILY_SEEDS_EXGATE_v1, NYAM_ROBUST_FADE_SWEEPS_EXGATE_v1, ASIA_ENTRY_ROBUST_EXGATE_v1 |
| 2 logistic, logistic with interactions, spline-additive | RUN | same pages |
| 3 kNN, SVM-RBF, Gaussian process | RUN (also per book) | ENTRY_FAMILY_SWEEP_EXGATE_v1, ENTRY_PERBOOK_EXGATE_v1, QUEUE_PERBOOK_EXGATE_v1.csv |
| 4 tabular MLP | RUN (worst family, AUC 0.586) | ENTRY_FAMILY_SWEEP_EXGATE_v1 |
| 5 sequence nets | RUN NOW (22:55Z): a GRU over the last 300 s of per-5-second mid move, signed flow, volume, book imbalance, spread and 60 s move, plus the pack inputs, temporal cuts 2025-12-16 / 2026-02-19 / 2026-04-15 x 3 seeds, Asia and NY AM non-fade | below and ENTRY_SEQUENCE_NET_EXGATE_v1.csv |
| 6 regime / state (HMM, Kalman, EWMA vol, microprice) | RUN as inputs on all four sessions (no gain); the plain (book, side) state table also run as a family | ENTRY_RESIDUAL_WITH_TREND_EXGATE_v1, BOOK_SIDE_TABLE_RECHECK_EXGATE_v1, MODEL_FAMILY_COVERAGE v2 |
| 7 survival / time-to-event (Cox) | RUN: 75 cells (Asia / London / NY AM / NY PM, full stop and stop-300); worse than trees | QUEUE_STACK_COX_ENTRY_EXGATE_v1 |
| 8 quantile (quantile LightGBM) | RUN: 150 cells in the queue (results2) | ENTRY_FAMILY_SWEEP_EXGATE_v1 (family row quantile_lgbm) |
| 9 order-flow intensity (Hawkes inputs; LightGBM with Hawkes) | RUN: 150 cells (lgbm_hawkes) and the hk_ inputs in the v3 tables and the residual runs | ENTRY_FAMILY_SWEEP_EXGATE_v1; ENTRY_RESIDUAL_WITH_TREND_EXGATE_v1 |
| 10 adaptive refits (recency-weighted) | RUN: 150 cells (lgbm_recency) and the pack refits with half-lives 180 / 90 / 45 days | PACK_REFIT_RECENCY_EXGATE_v1 |
| 11 stacking | RUN: 135 stack3 cells | QUEUE_STACK_COX_ENTRY_EXGATE_v1 |
| 12 oddness (isolation-forest score) | RUN: 150 cells (lgbm_anomaly) | ENTRY_FAMILY_SWEEP_EXGATE_v1 |
| 13 offline RL | NOT run on the entry question: it needs a post-entry path (job 2); the one NY attempt stays | MODEL_FAMILY_COVERAGE_EXGATE_v2 |
| 14 first-passage odds | RUN as inputs (residual question) | ENTRY_RESIDUAL_FP_DAYE_EXGATE_v1 |
| 15 band chain | built for the second-stage check; absorption odds degenerate | MOMFADE_CHECK pages |
| 16 graded cut | job 2, not an entry family | |
So the count on the entry question is: 13 of 13 numbered families run, except 5 (run now, result below) and 13 (not an entry-question family); 14 first passage run as inputs; 15 / 16 do not apply to the entry label. The 22:00Z line '6 of 13 not run' counted the v2 page; the 16-of-16 line counted everything the box has run on any job.
## Sequence net result (family 5, new today)
Temporal cuts x 3 seeds, test periods from each cut, GRU hidden 32 on 60 x 6 sequence steps plus a dense branch on the pack inputs: AUC Asia 0.683 pooled / 0.676 last six months, NY AM 0.633 / 0.625, against the pack's pair 0.757 / 0.753 (Asia, temporal) and 0.698 / 0.685 (NY AM). At the rule's flag count the net's flagged are full stops Asia 0.578 pooled / 0.609 last six months against the pair's 0.693 / 0.750, NY AM 0.450 / 0.448 against 0.503 / 0.509. So the sequence net is WORSE than the pair on the entry question in both sessions; it does not belong in the entry pack. Limits: one architecture, 30 epochs, no tuning; the pair figures are the posted pack refits.
