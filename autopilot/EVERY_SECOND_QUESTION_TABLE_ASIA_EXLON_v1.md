# EVERY_SECOND_QUESTION_TABLE_ASIA_EXLON_v1 (EX-LON, 14 Dec 2026; research read-out, not a backtest, not a strategy score)
LABEL THRESHOLDS: Label thresholds pooled over the history (not per fold): drift table LABEL_THRESHOLD_DRIFT_BY_QUARTER_EXGATE_v1.csv (C2 volume percentile falls 29-36% 2024 to 2026; state-bucket means m_hat move 0.1-0.2 R; rest_class shares shift 10-25 points); per-fold files from EX-GATE to follow.
FOLDS (exact): 5 folds = INTERLEAVED calendar months by month index mod 5 over the 29 sorted months 2024-07 .. 2026-12 (2025-11 absent): fold 0 = 2024-07, 2024-12, 2025-05, 2025-10, 2026-04, 2026-09; fold 1 = 2024-08, 2025-01, 2025-06, 2025-12, 2026-05, 2026-10; fold 2 = 2024-09, 2025-02, 2025-07, 2026-01, 2026-06, 2026-11; fold 3 = 2024-10, 2025-03, 2025-08, 2026-02, 2026-07, 2026-12; fold 4 = 2024-11, 2025-04, 2025-09, 2026-03, 2026-08. Not walk-forward: each fold trains on the other four, which include LATER months. Wherever these pages say 'month-block folds' read 'interleaved-month folds'.
READ FIRST. Out-of-fold (5 month-block folds), tape / hindsight labels from EX-GATE (EXGATE_V2_QUESTION_LABELS_ASIA_v1, bare Asia trades 2024-07 .. 2026-12), trade-weighted (each trade once, roll days weight 0), eligible rows only (labels -1 = neither event and -2 = not asked are dropped; A1 uncensored rows only). Members: trees (LightGBM 150 x 63 leaves) and logistic anchor on my 36 per-second path / flow / clock inputs; both trained on a random 1 in 4 of the training rows (EXPLICIT subsample; predictions, calibration and this table use ALL rows). NOT yet in: order-flow-only, regime-only and kNN members, the book / cross-market / tape inputs, memory lengths (the members here see all 36 inputs together). Windows are on the engine decision grid (2.1 s).
VOTER RULE (five conditions, common to all authors): (1) calibration slope on the OOF deciles in [0.5, 1.5]; (2) top-minus-bottom decile difference > 2 SE across the folds; (3) same sign in >= 4 of 5 folds; (4) AUC > 0.52; (5) member AUC above the STATE-ONLY BASELINE (open result bins x progress-to-target bins x time-in-trade bins, rates from the other folds) by > 0.01 in >= 4 of 5 folds. The baseline is a voter (the 'state' member) wherever it passes 1-4. Part of every hazard-type AUC is proximity to the stop, not foresight. Rows of one trade are correlated: the folds (months) are the honest noise unit.

## Table (Asia)
| question | base rate | best member | best AUC | state-baseline AUC | baseline votes (rules 1-4) | best member: bottom -> top decile rate | baseline: bottom -> top decile rate | AUC gain | voters (5 rules) |
|---|---|---|---|---|---|---|---|---|---|
| A1 stalled | 0.445 | trees_a1 | 0.565 | 0.532 | YES | 0.202 -> 0.540 | 0.311 -> 0.522 | +0.033 | trees_a1, anchor_a1 |
| A2 failed break | 0.732 | anchor_a2 | 0.844 | 0.772 | YES | 0.252 -> 0.994 | 0.360 -> 0.972 | +0.072 | trees_a2, anchor_a2 |
| A3 straight to stop | 0.169 | anchor_a3 | 0.793 | 0.747 | YES | 0.055 -> 0.877 | 0.161 -> 0.842 | +0.046 | trees_a3, anchor_a3 |
| A4 holding the level | 0.501 | trees_a4 | 0.719 | 0.520 | YES | 0.224 -> 0.876 | 0.485 -> 0.590 | +0.199 | trees_a4, anchor_a4 |
| B1 this is the high | 0.488 | trees_b1 | 0.809 | 0.696 | YES | 0.136 -> 0.962 | 0.263 -> 0.914 | +0.113 | trees_b1, anchor_b1 |
| B2 give-back | 0.499 | trees_b2 | 0.551 | 0.518 | no | 0.321 -> 0.730 | 0.401 -> 0.627 | +0.033 | trees_b2, anchor_b2 |
| B3 target in reach 300 s | 0.011 | trees_b3 | 0.949 | 0.929 | YES | 0.000 -> 0.208 | 0.000 -> 0.198 | +0.020 | trees_b3 |
| B3 target in reach 900 s | 0.029 | trees_b3_900 | 0.921 | 0.887 | YES | 0.000 -> 0.333 | 0.000 -> 0.350 | +0.034 | trees_b3_900 |
| B3 target in reach 1800 s | 0.047 | trees_b3_1800 | 0.898 | 0.856 | YES | 0.000 -> 0.395 | 0.000 -> 0.408 | +0.042 | trees_b3_1800 |
| B4 round trip | 0.217 | trees_b4 | 0.677 | 0.636 | YES | 0.047 -> 0.358 | 0.033 -> 0.404 | +0.041 | trees_b4, anchor_b4 |

## What it says (descriptions, not claims of edge)
- ANSWERABLE beyond the state: A2 failed break (AUC 0.84 vs 0.77), A3 straight to stop (0.79 vs 0.75, first 300 s only, 3.6 % of rows), A4 holding the level (0.72 vs 0.52: the largest gain; the label is defined from the last higher low, and my inputs carry the recent path (seconds since the best / the low), so part of this is the definition read back, not foresight; to be checked by trade phase), B1 this is the high (0.81 vs 0.70), B4 round trip (0.68 vs 0.64), A1 stalled (0.565 vs 0.532, small), B2 give-back (0.55 vs 0.52, small; the baseline itself fails rule 3 here).
- STATE ONLY: B3 target in reach at 300 / 900 / 1800 s (base rates among eligible rows 1.1 / 2.9 / 4.7 %: the label is rare; only 14.8 % of Asia trades end at the Target; per the lead the state baseline is the only voter and no more cores go here; the tool's rule 5 passes for the trees head by +0.02 to +0.04 AUC but the top-decile rates are no better than the baseline's, so I do not count it as a voter; the logistic fails rule 5). Not moved to 15-85 %: cannot be.
- NOT ANSWERABLE FROM THESE INPUTS (no member passes the five rules): none of the ten questions is fully unanswerable; B3 (all three windows) is answered by the state alone, not by the members.
- C questions (pressure flip, absorbed, pulled): not yet read (labels posted later; second page).
- Honest limits: question labels A2 / A3 / A4 are asked on 21 % / 3.6 % / 6.2 % of rows; the calibration slope of trees_b4 is 0.55 (edge of rule 1); the 14 Dec fits trained on 2024-07 .. 2026-12 with 5 folds, no separate holdout week.

## A4 CHECK BY PHASE (lead order 2250Z: is the gain a definition read-back?)
Refit of the A4 heads WITHOUT the inputs that carry the best / low timing and extremes (N2_sec_best, dist_to_low_s, closes_against, N1_pbR, gbT, pkT, pkR, wR, N9_big30, N3_dstopR); same folds, same 1 in 4 rows. AUC of A4 out of fold (state baseline 0.520 over all rows):
| phase | rows | base rate | trees (all inputs) | logistic (all inputs) | trees WITHOUT | logistic WITHOUT |
|---|---|---|---|---|---|---|
| all rows | 969,440 | 0.501 | 0.719 | 0.719 | 0.699 | 0.695 |
| first 60 s | 53,868 | 0.558 | 0.748 | 0.743 | 0.737 | 0.720 |
| before 0.25 of the target | 264,961 | 0.494 | 0.718 | 0.712 | 0.703 | 0.692 |
| 0.25 to 0.5 of the target | 211,419 | 0.502 | 0.720 | 0.720 | 0.700 | 0.694 |
| 0.5 of the target and beyond | 439,192 | 0.498 | 0.714 | 0.719 | 0.692 | 0.694 |
READ: removing the best / low timing and extreme inputs costs only 0.02 to 0.03 AUC and the skill is the same in every phase (0.69 to 0.75): the A4 gain is NOT mostly those inputs read back. It may still be partly the label definition (a pullback that holds is a path property and the remaining inputs carry recent path: chg10R, N4 / N5 changes over 30 / 60 s, uw_s, N6 / N7 / N8 changes and paces), so A4 is the question where 'the members see the recent path and the state alone does not' (state AUC 0.52). Not a result about money.
