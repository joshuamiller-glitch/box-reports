# RUNNER TIGHTEN: EXACT FEATURE FORMULAS AND WHEN EACH IS KNOWN (EX-LON, 12 Dec 2026; formulas VERIFIED against EX-GATE's RUNNER_LABELS_v2 rows where marked; the live build holds NQ prints and the trade state; decision second = partial_second + 1 = the first 1-second row after the engine sells its half at 0.5 T; every input below is known by then)
| feature | formula | unit | first known at | verification against the label rows |
|---|---|---|---|---|
| exc_pts | (last NQ price at or before the second - entry fill price) x side | points | the fill | the label's own column |
| exc_over_stop | exc_pts / stop_pts | stops | the fill | EXACT (max abs difference 0.0 over all AS-FADE rows of a week) |
| progress_to_target | exc_pts / target_pts | fraction of target (the target is the book's reference target for books with no kept target) | the fill | EXACT (0.0) |
| delta_30s_pts | exc_pts(t) - exc_pts(t - 30 s) | points | 30 s after the fill (empty before; trained with empty = 0 raw) | EXACT (0.0 over 5,685 rows) |
| delta_60s_pts | exc_pts(t) - exc_pts(t - 60 s) | points | 60 s after the fill (empty before; trained with empty = 0 raw: at the half the first-row delta_60s is often empty) | the same form |
| run_max_over_stop | highest favourable excursion since the fill, from the TICK path, / stop_pts | stops | the fill | the label's value is on the tick path: it exceeds the 1-second-sample high-water mark by up to 0.18 stop: the live feature must be the tick-level high-water mark, not the 1-second one |
| pullback_over_stop | (run_max_pts - exc_pts) / stop_pts | stops | the fill | the same tick-vs-second difference (up to 0.18) |
| seconds_since_run_max | whole seconds since the high-water mark was last set | seconds | the fill | second resolution |
| partial_second | seconds from the fill to the engine's half | seconds | when the half is sold | the trade state |
| stop_pts, target_pts | the book's stop and target points (reference target for the no-target books) | points | constants | the book table |
| first_push_max_pts, pullback_after_first_push_pts | EX-GATE's definitions of the first push after the fill and the retracement after it (I could not reproduce them from the rows: the first-push maximum can rise later in a trade) | points | 'first push' is complete when EX-GATE's rule fires | NOT verified: the 10-feature variant without them is within noise (nested test: Asia -4.5k, London -3.5k vs -3.8k / -1.4k with them): USE THE 10-FEATURE VARIANT LIVE |
| b_<book> | 1 for the trade's book | 0 / 1 | the fill | book table |
The score and threshold need only these; no futures, no order-flow, no internals. Missing values (delta_30s / delta_60s before 30 / 60 s): set to 0.0 BEFORE standardising, exactly as in the fit (np.nan_to_num on the raw value).
