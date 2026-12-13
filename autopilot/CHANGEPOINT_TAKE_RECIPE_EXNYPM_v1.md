# CHANGEPOINT_TAKE_RECIPE_EXNYPM_v1: NY AM "left the usual winner path" take (EX-NYPM, 13 Dec 2026)
RESEARCH ARTEFACT: no bundle, no manifest. The change-point model carries NO randomness: it is closed-form arithmetic (means, covariances, a matrix inverse, a quantile), so the seed rule is moot.

## What it does
After the half-target partial (N10_half_done = 1, lots >= 2), at each in-trade grid step (300, 900, 1500, 2400, 3600 s after the fill) it measures how far the trade's path state is from the usual WINNER path at that step (winner = a trade whose base exit result is positive in the exact engine) and, when the distance is at or above the dial threshold, takes the rest (sell the remaining lots at the next print). Once per trade, first step that fires. K15 exact replay (EXGATE_REPLAY_NYAM_newkinds_NYPM_TX3s_v1.txt), on top of WL05, NY AM take: LOW +20.9k / +5.3k / +3.3k / -1.2k, MEDIUM +28.8k / +6.2k / +2.2k / +0.9k over 2026 / 32w / 13w / 8w (live take LOW +2.0k / +1.2k / +1.2k / 0); worst day, largest loss and full stops before the half unchanged. Those rows are from the ROLLING-month models; the final fit below has no replay of its own.

## Inputs (v002 names; 8 of the 30 in-trade inputs, in this order)
opR, pkR, wR, N1_pbR, N3_dstopR, N4_chg30R, N8_pace30, N12_rng60R. Definitions as in NYRUN_INPUTS_FINAL.md. Missing input = 0 (as in training; no other imputation, infinities are not expected).

## Score
For the step s of the decision (the five grid steps only; at any other second there is no score): x = the 8 inputs as a vector, mu_s = the winner-path mean at step s, Sigma_s = the winner-path covariance at step s plus 0.001 x identity (a ridge), P_s = inverse of Sigma_s.
score = sqrt( (x - mu_s)^T P_s (x - mu_s) )   (a Mahalanobis distance; larger = further from the usual winner path).
Parameters: CHANGEPOINT_TAKE_PARAMS_EXNYPM_v1.csv, one row per step: step_s, n_winner_rows (620 / 400 / 235 / 155 / 76 for 300 / 900 / 1500 / 2400 / 3600), mean_<name> (8), cov_<a>__<b> (36, upper triangle, ridge included) and prec_<a>__<b> (36, upper triangle of the inverse). Fit on all NY AM post-half step rows with lots >= 2 (1,734 rows, 2023-04..2026-12), unweighted (no half-life weights; the winners are the trades whose base_usd > 0).

## Dial thresholds (the score of a row at or above the threshold acts)
LOW 4.5817 (top 5 percent of the training scores), MEDIUM 3.8467 (top 10 percent), HIGH 2.9640 (top 20 percent): the quantiles 0.95 / 0.90 / 0.80 of the scores of all 1,734 training rows (all steps pooled). Default dial: LOW (the replayed row that beat the live take). A step fires when score >= threshold; the take executes at the next print; once per trade.

## Parity
CHANGEPOINT_TAKE_PARITY_EXNYPM_v1.csv: 14 training rows (4 above LOW, 3 between MEDIUM and LOW, 7 below MEDIUM), with book, trade id, step, the 8 inputs, the expected score (computed by a linear solve, independent of the stored inverse) and act_LOW / act_MEDIUM / act_HIGH. Expected acts: LOW 4, MEDIUM 7, HIGH 7. Tolerance: score 1e-9 (largest observed difference 6e-14); the act flags must match exactly.

## Honest notes
Final fit on all data, no row of its own; the replay is of the rolling-month models. NY AM only (NY PM change-point read negative). Which books it acts on: the replay is on top of WL05, so NODE and OFI keep WL05 and the take acts on the books WL05 does not cover, as for the live take. Script: code/ex_nypm_bundle/cp_recipe.py (and cp1.py for the rolling evaluation).
