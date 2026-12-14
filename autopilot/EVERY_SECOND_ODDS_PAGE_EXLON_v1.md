# EVERY_SECOND_ODDS_PAGE_EXLON_v1 (Asia, then London; EX-LON, 14 Dec 2026; research read-out, not a backtest)
LABEL THRESHOLDS: Label thresholds pooled over the history (not per fold): drift table LABEL_THRESHOLD_DRIFT_BY_QUARTER_EXGATE_v1.csv (C2 volume percentile falls 29-36% 2024 to 2026; state-bucket means m_hat move 0.1-0.2 R; rest_class shares shift 10-25 points); per-fold files from EX-GATE to follow.
FOLDS (exact): 5 folds = INTERLEAVED calendar months by month index mod 5 over the 29 sorted months 2024-07 .. 2026-12 (2025-11 absent): fold 0 = 2024-07, 2024-12, 2025-05, 2025-10, 2026-04, 2026-09; fold 1 = 2024-08, 2025-01, 2025-06, 2025-12, 2026-05, 2026-10; fold 2 = 2024-09, 2025-02, 2025-07, 2026-01, 2026-06, 2026-11; fold 3 = 2024-10, 2025-03, 2025-08, 2026-02, 2026-07, 2026-12; fold 4 = 2024-11, 2025-04, 2025-09, 2026-03, 2026-08. Not walk-forward: each fold trains on the other four, which include LATER months. Wherever these pages say 'month-block folds' read 'interleaved-month folds'.
READ FIRST. Out of fold (5 month-block folds), EX-GATE odds labels (EXGATE_V2_ODDS_LABELS_*_v2) on bare trades, trade-weighted (each trade once, roll days 0), tape / hindsight. Members: trees (LightGBM 150 x 63 leaves) and logistic on my 36 per-second inputs, trained on a random 1 in 4 of the training rows (EXPLICIT; predictions, calibration, this table use ALL rows). Five-condition voter rule incl. the state-only baseline (open result x progress to target x time in trade). Part of every hazard / outcome AUC is PROXIMITY TO THE STOP (p_stop, p_back, stop-level hits): the odds are functions of the current state. p_stop / p_target are trade-level outcomes repeated on every row of the trade: the folds are the honest noise unit. c1..c4 = cumulative heads of the 5-class rest class (c1 = not a full stop, c4 = reaches the Target); m_rest = class-probability mean with FIXED class mid-points (trade-weighted class means of the clipped rest result), v_rest = spread of the class probabilities floored at 0.25 R; keep_share = m / (lambda v^2) at lambda 1.
## Asia
| question | base rate | best member | AUC | state baseline AUC | voters (5 rules; the baseline also votes where it passes 1-4) | calibration slopes |
|---|---|---|---|---|---|---|
| p_stop | 0.150 | trees_p_stop | 0.830 | 0.712 | trees_p_stop, anchor_p_stop | trees 0.96, anchor 0.98 |
| p_target | 0.122 | trees_p_target | 0.849 | 0.788 | trees_p_target | trees 0.90, anchor 0.99 |
| y_back | 0.358 | trees_y_back | 0.835 | 0.739 | trees_y_back, anchor_y_back | trees 0.97, anchor 1.00 |
| y_nb300 | 0.243 | trees_y_nb300 | 0.912 | 0.785 | trees_y_nb300, anchor_y_nb300 | trees 1.00, anchor 0.99 |
| c1 | 0.850 | trees_c1 | 0.830 | 0.712 | trees_c1, anchor_c1 | trees 0.96, anchor 0.98 |
| c2 | 0.544 | trees_c2 | 0.624 | 0.585 | trees_c2, anchor_c2 | trees 0.92, anchor 0.98 |
| c3 | 0.436 | trees_c3 | 0.628 | 0.615 | trees_c3 | trees 0.92, anchor 1.01 |
| c4 | 0.122 | trees_c4 | 0.849 | 0.788 | trees_c4 | trees 0.90, anchor 0.99 |
| t1_hitnb | 0.052 | anchor_t1_hitnb | 0.799 | 0.772 | trees_t1_hitnb, anchor_t1_hitnb | trees 0.74, anchor 0.97 |
| t1_hit | 0.353 | trees_t1_hit | 0.803 | 0.738 | trees_t1_hit, anchor_t1_hit | trees 0.94, anchor 0.96 |
| t2_hitnb | 0.114 | anchor_t2_hitnb | 0.816 | 0.793 | trees_t2_hitnb, anchor_t2_hitnb | trees 0.81, anchor 0.98 |
| t2_hit | 0.455 | trees_t2_hit | 0.811 | 0.770 | trees_t2_hit, anchor_t2_hit | trees 0.93, anchor 0.96 |
| en_hitnb | 0.187 | trees_en_hitnb | 0.844 | 0.817 | trees_en_hitnb, anchor_en_hitnb | trees 0.86, anchor 0.99 |
| en_hit | 0.500 | trees_en_hit | 0.819 | 0.784 | trees_en_hit | trees 0.90, anchor 0.96 |
| m_rest | 0.119 | trees_m_rest | 0.612 | n/a (m_rest: AUC on rest>0; baseline AUC 0.584) | none | trees 0.46, anchor 0.48 |
| keep_share (m/v^2, lambda 1) | 0.119 | trees_keep_raw | 0.611 | n/a (m_rest: AUC on rest>0; baseline AUC 0.584) | none | trees 0.11, anchor 0.12 |

## London
| question | base rate | best member | AUC | state baseline AUC | voters (5 rules; the baseline also votes where it passes 1-4) | calibration slopes |
|---|---|---|---|---|---|---|
| p_stop | 0.061 | anchor_p_stop | 0.865 | 0.791 | trees_p_stop, anchor_p_stop | trees 0.91, anchor 0.97 |
| p_target | 0.130 | anchor_p_target | 0.919 | 0.856 | trees_p_target, anchor_p_target | trees 0.88, anchor 0.98 |
| y_back | 0.342 | trees_y_back | 0.844 | 0.762 | trees_y_back | trees 0.89, anchor 0.88 |
| y_nb300 | 0.259 | trees_y_nb300 | 0.910 | 0.831 | trees_y_nb300, anchor_y_nb300 | trees 0.99, anchor 1.00 |
| c1 | 0.939 | anchor_c1 | 0.865 | 0.791 | trees_c1, anchor_c1 | trees 0.91, anchor 0.97 |
| c2 | 0.639 | anchor_c2 | 0.587 | 0.565 | anchor_c2 | trees 0.65, anchor 0.92 |
| c3 | 0.432 | trees_c3 | 0.672 | 0.634 | trees_c3, anchor_c3 | trees 0.84, anchor 0.99 |
| c4 | 0.130 | anchor_c4 | 0.919 | 0.856 | trees_c4, anchor_c4 | trees 0.88, anchor 0.98 |
| t1_hitnb | 0.027 | anchor_t1_hitnb | 0.841 | 0.762 | trees_t1_hitnb, anchor_t1_hitnb | trees 0.67, anchor 0.96 |
| t1_hit | 0.238 | anchor_t1_hit | 0.786 | 0.719 | trees_t1_hit, anchor_t1_hit | trees 0.79, anchor 0.98 |
| t2_hitnb | 0.103 | trees_t2_hitnb | 0.784 | 0.691 | trees_t2_hitnb, anchor_t2_hitnb | trees 0.71, anchor 0.96 |
| t2_hit | 0.431 | anchor_t2_hit | 0.755 | 0.691 | trees_t2_hit, anchor_t2_hit | trees 0.84, anchor 0.99 |
| en_hitnb | 0.310 | trees_en_hitnb | 0.775 | 0.715 | trees_en_hitnb, anchor_en_hitnb | trees 0.78, anchor 1.00 |
| en_hit | 0.615 | anchor_en_hit | 0.778 | 0.689 | trees_en_hit, anchor_en_hit | trees 0.79, anchor 1.01 |
| m_rest | 0.007 | anchor_m_rest | 0.608 | n/a (m_rest: AUC on rest>0; baseline AUC 0.572) | none | trees 0.36, anchor 0.45 |
| keep_share (m/v^2, lambda 1) | 0.007 | anchor_keep_raw | 0.609 | n/a (m_rest: AUC on rest>0; baseline AUC 0.572) | none | trees 0.03, anchor 0.04 |

## What decides the 'majority of skilled voters' condition (descriptions)
- ANSWERABLE beyond the state (both sessions): p_stop, first-passage 'back to entry / stop before a new best', 'new best in 300 s', and the stop-level 'hit' and 'hit then new best' questions at tighten_1, tighten_2 and entry; p_target only for the trees head in Asia (the logistic fails rule 5); the rest-class heads follow p_stop / p_target.
- THE KEEP-SHARE FORMULA HAS NO VOTER in either session: m_rest and keep_share fail rule 1 (calibration slope far outside 0.5 to 1.5, see the slope column: the class-mid-point mean is a compressed estimate of a heavy-tailed result), and the logistic version also fails rule 5 in Asia. So with these inputs the committee cannot size the KEEP: it can only vote on the STOP questions (where to put the stop) and on the odds themselves. This matches the lead's expectation that m_rest / v_rest may be as hard as the dollar value.
- The state baseline is a voter on every question where it passes rules 1-4 (almost all): so 'the majority of skilled voters' on a stop question is trees + logistic + state.
