# MODEL_FAMILY_COVERAGE_EXGATE_v1 (EX-GATE; answers FIRST LINE of 1650Z and the coverage table of 1700Z; found by reading the autopilot pages, nothing run)
FIRST LINE (1650Z): ALREADY TRIED on this box: hidden Markov regime (2/3-state, as a chop-day forecaster, DS3_CHOP_FORECAST.md, not as an entry/ladder input); Kalman only as trend-flip BOOKS (TR1C / TR1D_KALMAN, dead); microprice only as a bar type (W-BAR2) and as a one-second book state inside the L2 entry gates (DS3_L2SET_ENTRY.md); random forest NOT found, extra-trees yes (Asia entry veto, DS3_DIV2); SVM NOT run (catalogued RUN-NOW 30 Nov, no result found; the Asia veto spec lists LightGBM + ridge + ExtraTrees, no SVM, so the relay's lookup is corrected); EWMA volatility NOT found as a study (an EWMA of book depth exists in the JV series spec). Tools: torch, statsmodels not in the main venv (EX-LON's venv_seq has torch + lifelines).
Caveat on every row: earlier results are on exact money tables for exit / cut decisions (K10 / K15), NOT on the entry labels (A / B) or ladder questions of today, so 'result' is a lead for where to look, not a measured skill on today's labels.
| # | family | already tried here? where | result found | for today's jobs |
|---|---|---|---|---|
| 1 | LightGBM | everywhere (main member of every pack, W-Q ranker, UW tree) | the live members; entry rankers at the null (W-Q AUC 0.534; UW tree no information) | baseline for C; fits A / B (done in 1545Z pages) |
| 1 | XGBoost, CatBoost | Asia take regression-family check (MODEL_CHALLENGERS_BOARD) | XGBoost +11.4k / -21.6k, CatBoost +2.8k / -2.7k against deep GBM +11.5k / +4.6k (K10, LOW / MEDIUM): no better | cheap to add as 2nd / 3rd library |
| 1 | Random forest | not found | - | not tried: add |
| 1 | Extra-trees | Asia entry veto spec (EX-LON); DS3_DIV2_FINAL (MBO) | veto member in a rank average; DIV2 best cell +$129k best-of-N, p 0.21 (no confirmed rule) | add |
| 2 | Logistic / ridge | the linear member of every pack | live | have |
| 2 | Interactions, spline additive (GAM) | not found | - | not tried: add |
| 3 | kNN look-alikes | Asia and NY before-the-half boards (60 nearest) | NO READ in most cells; NY AM per-book kNN a weak lead (+16.5k LOW, last 8 weeks -12k); worst day worse in the K15 replay | add (job C look-alike) |
| 3 | SVM, small Gaussian process | catalogued RUN-NOW 30 Nov / GP listed 'not yet tried' on the challengers board | no result found | not tried: add |
| 4 | Tabular MLP | T-ALPHA (mean of ridge + LightGBM + MLP forecast); Asia take family check; before-half look-alikes | MLP -0.3k / -4.2k (Asia take); T-ALPHA IC +0.010 at 5 min | add (sklearn MLP) |
| 5 | GRU | Asia take GRU shipped (OOF AUC 0.538); NY PASS 3a (last 2 min of 5-s readings) | NO READ in NY (NYAM -78k..-97k, NYPM negative) | EX-LON's torch venv; assign |
| 5 | LSTM, temporal convolution, transformer | on the board 'next / not yet tried'; THPC3 plan 'not run if no torch' | no result found | not tried |
| 6 | HMM | DS3_CHOP_FORECAST (ch_regime.py): P(choppy), edge +0.10 OLD2 / +0.16 L6M in Asia, forecast of a chop day | day-type forecaster, precision lift 1.0-1.2 only; not an input to entry / ladder | 1650Z item 1 (built, see below) |
| 6 | Kalman trend | TR1C / TR1D_KALMAN trend-flip books | DEAD in hold (e.g. -11.7k.. -26.6k); never an input | 1650Z item 2 (built) |
| 6 | Change-point | closed-form Mahalanobis 'left the winner path' (EX-NYPM / EX-LON): NYAM take +11.7k / +17.8k lead, NYPM and Asia no read; BOCPD / PELT only planned as an exit layer | lead for NYAM only | online BOCPD not run |
| 6 | Regime-switching regression | catalogued NEEDS-DEFINITION (statsmodels missing) | none | not tried |
| 7 | Cox survival | NY PASS 3c (lifelines, time to full stop) | NO READ (worse than the boosted classifier) | job C: discrete-time hazard / competing risks NOT tried: priority |
| 8 | Quantile models | not found | - | not tried |
| 9 | Hawkes intensity | listed as a candidate (failure clustering, THL2 features), no run found | none | not tried |
| 10 | Adaptive / online | DS3_ABR_C2_ONLINE (online learners, ensembles, CUSUM, as brackets); weekly retrain of kit members | no candidate found there | recent-weighted refit: add as a cheap row |
| 11 | Stacking / averaging | NY packs have a stack member; 3-seed averages; rank-average of 3 in the Asia veto | stack in r2 (first-stage voters in r3fs) | across-family stacking: add last |
| 12 | Anomaly score | Mahalanobis path distance (change-point above); isolation forest / one-class SVM / LOF catalogued RUN-NOW | change-point: see above | add |
| 13 | Offline RL | NY PASS 4 fitted-Q (hold / take / tighten), one attempt | NYAM +10.8k LOW (9 of 9 months), +2.3k MEDIUM, NYPM +3.0k / +6.2k: lead-weak | already ONE attempt on NY exists: treat as the reference row; no new fit |
Missed by the relay list (added): none that bear on these jobs beyond the above; tab-transformers and gradient-boosted survival are not worth a row before the plain hazard.
