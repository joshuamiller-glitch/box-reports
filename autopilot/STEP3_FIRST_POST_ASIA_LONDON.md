# STEP 3 FIRST POST (rough): which family reads the REALISTIC PERFECT MANAGER best, leave-one-day-out, Asia and London, live week 7-11 Dec (labels EXGATE_LIVEWEEK_LABELS_*_v3 + 7-10 Dec cross-market features from *_v2_xmarket; 11 Dec has no cross-market features: NaN). AUC of the model score against the perfect action, scored on the held-out day (train on the other four days). always_hold = 0.5 by definition; time_only = LightGBM on t_since_fill_s alone.
### Asia | BOOK NOW (a trade IN PROFIT; positive = within 10 s of the perfect first booking) | rows 51964, positives per day [104, 168, 137, 105, 450] (days ['07', '08', '09', '10', '11'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.59 | 0.87 | 0.78 | 0.52 | 0.61 | 0.675 |
| logistic | 0.65 | 0.91 | 0.94 | 0.79 | 0.81 | 0.819 |
| lightgbm | 0.78 | 0.93 | 0.94 | 0.78 | 0.76 | 0.837 |
| xgboost | 0.83 | 0.95 | 0.95 | 0.78 | 0.83 | 0.867 |
| tree3 | 0.71 | 0.87 | 0.76 | 0.74 | 0.72 | 0.761 |
| mix_lgb+logistic | 0.73 | 0.93 | 0.94 | 0.81 | 0.82 | 0.846 |
### Asia | TIGHTEN NOW (rows where the perfect manager tightens the stop) | rows 68069, positives per day [101, 117, 108, 96, 247] (days ['07', '08', '09', '10', '11'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.63 | 0.72 | 0.55 | 0.56 | 0.61 | 0.614 |
| logistic | 0.80 | 0.88 | 0.90 | 0.83 | 0.83 | 0.848 |
| lightgbm | 0.85 | 0.92 | 0.86 | 0.84 | 0.88 | 0.870 |
| xgboost | 0.84 | 0.92 | 0.82 | 0.84 | 0.85 | 0.854 |
| tree3 | 0.73 | 0.58 | 0.67 | 0.66 | 0.60 | 0.649 |
| mix_lgb+logistic | 0.84 | 0.92 | 0.93 | 0.87 | 0.88 | 0.888 |
### Asia | INSTANT CUT (the perfect manager cuts early; positive = within 10 s of its exit) | rows 68069, positives per day [3, 12, 0, 12, 22] (days ['07', '08', '09', '10', '11'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | n/a | 0.50 | 0.50 | 0.500 |
| time_only | 0.50 | 0.55 | n/a | 0.93 | 0.41 | 0.597 |
| logistic | 0.88 | 0.97 | n/a | 1.00 | 0.86 | 0.928 |
| lightgbm | 0.48 | 0.49 | n/a | 0.49 | 0.34 | 0.451 |
| xgboost | 0.99 | 0.98 | n/a | 1.00 | 0.91 | 0.970 |
| tree3 | 0.47 | 0.83 | n/a | 0.85 | 0.49 | 0.658 |
| mix_lgb+logistic | 0.86 | 0.95 | n/a | 0.99 | 0.74 | 0.886 |
### London | BOOK NOW (a trade IN PROFIT; positive = within 10 s of the perfect first booking) | rows 26542, positives per day [42, 199, 188, 98, 63] (days ['07', '08', '09', '10', '11'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.57 | 0.76 | 0.83 | 0.84 | 0.58 | 0.715 |
| logistic | 0.61 | 0.85 | 0.87 | 0.75 | 0.56 | 0.728 |
| lightgbm | 0.57 | 0.84 | 0.88 | 0.82 | 0.51 | 0.723 |
| xgboost | 0.53 | 0.86 | 0.89 | 0.88 | 0.61 | 0.753 |
| tree3 | 0.37 | 0.63 | 0.84 | 0.82 | 0.61 | 0.654 |
| mix_lgb+logistic | 0.60 | 0.86 | 0.89 | 0.82 | 0.52 | 0.736 |
### London | TIGHTEN NOW (rows where the perfect manager tightens the stop) | rows 46480, positives per day [34, 93, 105, 43, 51] (days ['07', '08', '09', '10', '11'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.51 | 0.53 | 0.43 | 0.65 | 0.60 | 0.542 |
| logistic | 0.83 | 0.86 | 0.92 | 0.85 | 0.63 | 0.818 |
| lightgbm | 0.82 | 0.89 | 0.92 | 0.88 | 0.83 | 0.866 |
| xgboost | 0.86 | 0.88 | 0.89 | 0.86 | 0.81 | 0.860 |
| tree3 | 0.70 | 0.65 | 0.72 | 0.67 | 0.55 | 0.657 |
| mix_lgb+logistic | 0.85 | 0.90 | 0.94 | 0.90 | 0.75 | 0.869 |
### London | INSTANT CUT (the perfect manager cuts early; positive = within 10 s of its exit) | rows 46480, positives per day [1, 0, 0, 3, 17] (days ['07', '08', '09', '10', '11'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|---|
| always_hold | 0.50 | n/a | n/a | 0.50 | n/a | 0.500 |
| time_only | 0.82 | n/a | n/a | 0.46 | n/a | 0.639 |
| logistic | 0.75 | n/a | n/a | 0.97 | n/a | 0.862 |
| lightgbm | 0.49 | n/a | n/a | 0.50 | n/a | 0.495 |
| xgboost | 1.00 | n/a | n/a | 0.99 | n/a | 0.995 |
| tree3 | 0.47 | n/a | n/a | 0.67 | n/a | 0.569 |
| mix_lgb+logistic | 0.74 | n/a | n/a | 0.97 | n/a | 0.855 |
### Asia | BOOK NOW | KO-FIB | rows 17403, positives per day [49, 63, 42, 63, 81] (days ['07', '08', '09', '10', '11'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.35 | 0.82 | 0.82 | 0.37 | 0.60 | 0.594 |
| logistic | 0.75 | 0.88 | 0.90 | 0.54 | 0.87 | 0.790 |
| lightgbm | 0.68 | 0.89 | 0.93 | 0.72 | 0.92 | 0.826 |
| xgboost | 0.72 | 0.90 | 0.95 | 0.79 | 0.84 | 0.839 |
| tree3 | 0.46 | 0.85 | 0.81 | 0.56 | 0.69 | 0.674 |
| mix_lgb+logistic | 0.76 | 0.91 | 0.93 | 0.66 | 0.94 | 0.840 |
### Asia | BOOK NOW | KO-RVWB | rows 881, positives per day [60] (days ['11'])
| model | LOO day 11 | mean (days with positives) |
|---|---|---|
| always_hold | n/a | n/a |
| time_only | n/a | n/a |
| logistic | n/a | n/a |
| lightgbm | n/a | n/a |
| xgboost | n/a | n/a |
| tree3 | n/a | n/a |
| mix_lgb+logistic | n/a | n/a |
### Asia | BOOK NOW | AS-FADE | rows 1601, positives per day [162] (days ['11'])
| model | LOO day 11 | mean (days with positives) |
|---|---|---|
| always_hold | n/a | n/a |
| time_only | n/a | n/a |
| logistic | n/a | n/a |
| lightgbm | n/a | n/a |
| xgboost | n/a | n/a |
| tree3 | n/a | n/a |
| mix_lgb+logistic | n/a | n/a |
### Asia | BOOK NOW | AS-PNF | rows 3767, positives per day [105] (days ['11'])
| model | LOO day 11 | mean (days with positives) |
|---|---|---|
| always_hold | n/a | n/a |
| time_only | n/a | n/a |
| logistic | n/a | n/a |
| lightgbm | n/a | n/a |
| xgboost | n/a | n/a |
| tree3 | n/a | n/a |
| mix_lgb+logistic | n/a | n/a |
READABLE RULE (depth-3 tree on all days, Asia, book now): |--- pullback_over_stop <= 0.13 / |   |--- t_since_fill_s <= 2292.50 / |   |   |--- x_6J_ret2m_sidesigned <= 0.80 / |   |   |   |--- class: 1 / |   |   |--- x_6J_ret2m_sidesigned >  0.80 / |   |   |   |--- class: 0 / |   |--- t_since_fill_s >  2292.50 / |   |   |--- run_max_over_stop <= 0.39 / |   |   |   |--- class: 1 / |   |   |--- run_max_over_stop >  0.39 / |   |   |   |--- class: 0 / |--- pullback_over_stop >  0.13 / |   |--- t_since_fill_s <= 155.50 / |   |   |--- pullback_over_stop <= 0.31 / |   |   |   |--- class: 1 / |   |   |--- pullback_over_stop >  0.31 / |   |   |   |--- class: 0 / |   |--- t_since_fill_s >  155.50 / |   |   |--- x_ES_ret2m_sidesigned <= 4.14 / |   |   |   |--- class: 0 / |   |   |--- x_ES_ret2m_sidesigned >  4.14 / |   |   |   |--- class: 0 / 
READABLE RULE (depth-3 tree on all days, Asia, tighten now): |--- pullback_over_stop <= 0.01 / |   |--- t_since_fill_s <= 0.50 / |   |   |--- stop_safe_over_stop <= -0.18 / |   |   |   |--- class: 1 / |   |   |--- stop_safe_over_stop >  -0.18 / |   |   |   |--- class: 1 / |   |--- t_since_fill_s >  0.50 / |   |   |--- stop_safe_over_stop <= 0.05 / |   |   |   |--- class: 0 / |   |   |--- stop_safe_over_stop >  0.05 / |   |   |   |--- class: 1 / |--- pullback_over_stop >  0.01 / |   |--- stop_safe_over_stop <= 1.43 / |   |   |--- exc_over_target <= 0.37 / |   |   |   |--- class: 0 / |   |   |--- exc_over_target >  0.37 / |   |   |   |--- class: 0 / |   |--- stop_safe_over_stop >  1.43 / |   |   |--- t_since_fill_s <= 4541.50 / |   |   |   |--- class: 1 / |   |   |--- t_since_fill_s >  4541.50 / |   |   |   |--- class: 1 / 
READABLE RULE (depth-3 tree on all days, Asia, KO-FIB book now): |--- pullback_over_stop <= 0.19 / |   |--- t_since_fill_s <= 1209.50 / |   |   |--- x_6J_ret2m_sidesigned <= 0.80 / |   |   |   |--- class: 1 / |   |   |--- x_6J_ret2m_sidesigned >  0.80 / |   |   |   |--- class: 0 / |   |--- t_since_fill_s >  1209.50 / |   |   |--- class: 0 / |--- pullback_over_stop >  0.19 / |   |--- pullback_over_stop <= 0.34 / |   |   |--- x_ZB_ret2m_sidesigned <= 1.46 / |   |   |   |--- class: 0 / |   |   |--- x_ZB_ret2m_sidesigned >  1.46 / |   |   |   |--- class: 1 / |   |--- pullback_over_stop >  0.34 / |   |   |--- t_since_fill_s <= 62.50 / |   |   |   |--- class: 1 / |   |   |--- t_since_fill_s >  62.50 / |   |   |   |--- class: 0 / 
READABLE RULE (depth-3 tree on all days, London, book now): |--- pullback_over_stop <= 0.15 / |   |--- exc_over_stop <= 0.07 / |   |   |--- stop_safe_over_stop <= 0.03 / |   |   |   |--- class: 0 / |   |   |--- stop_safe_over_stop >  0.03 / |   |   |   |--- class: 1 / |   |--- exc_over_stop >  0.07 / |   |   |--- t_since_fill_s <= 686.50 / |   |   |   |--- class: 1 / |   |   |--- t_since_fill_s >  686.50 / |   |   |   |--- class: 1 / |--- pullback_over_stop >  0.15 / |   |--- t_since_fill_s <= 393.50 / |   |   |--- x_6J_ret5m_sidesigned <= -0.81 / |   |   |   |--- class: 1 / |   |   |--- x_6J_ret5m_sidesigned >  -0.81 / |   |   |   |--- class: 0 / |   |--- t_since_fill_s >  393.50 / |   |   |--- class: 0 / 