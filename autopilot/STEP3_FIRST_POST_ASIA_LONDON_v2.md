# STEP 3 FIRST POST v2 (rough; EX-LON, 12 Dec 2026): which model family reads the REALISTIC PERFECT MANAGER best, leave-one-day-out (train four days, score the fifth), Asia and London, live week 7-11 Dec. Labels: EXGATE_LIVEWEEK_LABELS_<day>_v4 (new push / pullback / delta columns; rows run fill to hindsight exit only: no row-position feature used) plus side and the 7-10 Dec cross-market columns from *_v2_xmarket (11 Dec: NaN). AUC of the model score against the perfect action on the held-out day. always_hold = 0.5; time_only = LightGBM on t_since_fill_s alone. NO live-manager per-second baseline exists in the label files (its action is only the actual exit in the trade table): not scored. 72 outside-table trades (older builds) are in the first block and left out in the second.

## ALL TRADES (outside-table trades included)
### Asia | BOOK NOW (trade IN PROFIT; positive = within 10 s of the perfect first booking) | rows 51964, positives per day [104, 168, 137, 105, 450] (days ['07', '08', '09', '10', '11'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.59 | 0.87 | 0.78 | 0.52 | 0.61 | 0.673 |
| logistic | 0.67 | 0.93 | 0.94 | 0.82 | 0.86 | 0.844 |
| lightgbm | 0.86 | 0.96 | 0.97 | 0.86 | 0.89 | 0.908 |
| xgboost | 0.87 | 0.96 | 0.97 | 0.85 | 0.89 | 0.908 |
| tree3 | 0.82 | 0.94 | 0.84 | 0.83 | 0.81 | 0.846 |
| mix_lgb+logistic | 0.80 | 0.95 | 0.96 | 0.86 | 0.89 | 0.892 |
### Asia | TIGHTEN NOW (rows where the perfect manager tightens the stop) | rows 68069, positives per day [101, 117, 108, 96, 247] (days ['07', '08', '09', '10', '11'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.63 | 0.72 | 0.55 | 0.56 | 0.61 | 0.613 |
| logistic | 0.83 | 0.91 | 0.92 | 0.88 | 0.81 | 0.870 |
| lightgbm | 0.89 | 0.94 | 0.93 | 0.91 | 0.89 | 0.912 |
| xgboost | 0.90 | 0.93 | 0.88 | 0.91 | 0.92 | 0.908 |
| tree3 | 0.72 | 0.58 | 0.70 | 0.68 | 0.64 | 0.662 |
| mix_lgb+logistic | 0.88 | 0.94 | 0.94 | 0.93 | 0.92 | 0.922 |
### Asia | INSTANT CUT (positive = within 10 s of the perfect early cut) | rows 68069, positives per day [3, 12, 0, 12, 22] (days ['07', '08', '09', '10', '11'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | n/a | 0.50 | 0.50 | 0.500 |
| time_only | 0.50 | 0.47 | n/a | 0.98 | 0.50 | 0.614 |
| logistic | 0.81 | 0.97 | n/a | 1.00 | 0.94 | 0.930 |
| lightgbm | 0.49 | 0.49 | n/a | 0.21 | 0.95 | 0.535 |
| xgboost | 1.00 | 1.00 | n/a | 0.99 | 0.82 | 0.953 |
| tree3 | 0.47 | 0.83 | n/a | 0.85 | 0.49 | 0.658 |
| mix_lgb+logistic | 0.80 | 0.96 | n/a | 0.65 | 0.99 | 0.848 |
### London | BOOK NOW (trade IN PROFIT; positive = within 10 s of the perfect first booking) | rows 26542, positives per day [42, 199, 188, 98, 63] (days ['07', '08', '09', '10', '11'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.57 | 0.76 | 0.83 | 0.84 | 0.58 | 0.715 |
| logistic | 0.71 | 0.87 | 0.88 | 0.87 | 0.70 | 0.807 |
| lightgbm | 0.69 | 0.84 | 0.88 | 0.89 | 0.70 | 0.801 |
| xgboost | 0.71 | 0.88 | 0.90 | 0.90 | 0.68 | 0.815 |
| tree3 | 0.72 | 0.76 | 0.89 | 0.87 | 0.66 | 0.781 |
| mix_lgb+logistic | 0.74 | 0.86 | 0.90 | 0.91 | 0.71 | 0.822 |
### London | TIGHTEN NOW (rows where the perfect manager tightens the stop) | rows 46480, positives per day [34, 93, 105, 43, 51] (days ['07', '08', '09', '10', '11'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.50 | 0.53 | 0.43 | 0.65 | 0.60 | 0.540 |
| logistic | 0.90 | 0.95 | 0.94 | 0.91 | 0.84 | 0.908 |
| lightgbm | 0.94 | 0.95 | 0.91 | 0.91 | 0.82 | 0.903 |
| xgboost | 0.94 | 0.95 | 0.89 | 0.91 | 0.88 | 0.913 |
| tree3 | 0.71 | 0.65 | 0.68 | 0.68 | 0.75 | 0.696 |
| mix_lgb+logistic | 0.96 | 0.97 | 0.96 | 0.95 | 0.90 | 0.948 |
### London | INSTANT CUT (positive = within 10 s of the perfect early cut) | rows 46480, positives per day [1, 0, 0, 3, 17] (days ['07', '08', '09', '10', '11'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|---|
| always_hold | 0.50 | n/a | n/a | 0.50 | n/a | 0.500 |
| time_only | 0.50 | n/a | n/a | 0.46 | n/a | 0.478 |
| logistic | 0.82 | n/a | n/a | 0.89 | n/a | 0.852 |
| lightgbm | 0.48 | n/a | n/a | 0.45 | n/a | 0.465 |
| xgboost | 1.00 | n/a | n/a | 1.00 | n/a | 0.998 |
| tree3 | 0.47 | n/a | n/a | 0.67 | n/a | 0.569 |
| mix_lgb+logistic | 0.79 | n/a | n/a | 0.84 | n/a | 0.814 |
### Asia | BOOK NOW | KO-FIB | rows 17403, positives per day [49, 63, 42, 63, 81] (days ['07', '08', '09', '10', '11'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.35 | 0.77 | 0.82 | 0.37 | 0.61 | 0.583 |
| logistic | 0.77 | 0.91 | 0.94 | 0.62 | 0.90 | 0.828 |
| lightgbm | 0.73 | 0.91 | 0.97 | 0.82 | 0.87 | 0.861 |
| xgboost | 0.75 | 0.93 | 0.98 | 0.81 | 0.87 | 0.868 |
| tree3 | 0.69 | 0.89 | 0.91 | 0.78 | 0.75 | 0.806 |
| mix_lgb+logistic | 0.79 | 0.93 | 0.97 | 0.75 | 0.91 | 0.869 |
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
### Asia | BOOK NOW | KO-VW10 | rows 2174, positives per day [55, 21, 21, 21] (days ['07', '08', '09', '10'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | mean (days with positives) |
|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.37 | 0.72 | 0.31 | 0.65 | 0.512 |
| logistic | 0.28 | 0.71 | 0.36 | 0.32 | 0.419 |
| lightgbm | 0.77 | 0.82 | 0.93 | 0.99 | 0.877 |
| xgboost | 0.83 | 0.80 | 0.95 | 1.00 | 0.896 |
| tree3 | 0.61 | 0.82 | 0.93 | 0.62 | 0.741 |
| mix_lgb+logistic | 0.53 | 0.85 | 0.75 | 0.76 | 0.722 |
### Asia | BOOK NOW | KO-V3C18 | rows 9949, positives per day [0, 32, 0] (days ['07', '09', '10'])
| model | LOO day 07 | LOO day 09 | LOO day 10 | mean (days with positives) |
|---|---|---|---|---|
| always_hold | n/a | n/a | n/a | n/a |
| time_only | n/a | n/a | n/a | n/a |
| logistic | n/a | n/a | n/a | n/a |
| lightgbm | n/a | n/a | n/a | n/a |
| xgboost | n/a | n/a | n/a | n/a |
| tree3 | n/a | n/a | n/a | n/a |
| mix_lgb+logistic | n/a | n/a | n/a | n/a |
### London | BOOK NOW | LO-CRUDE | rows 420, positives per day [0] (days ['11'])
| model | LOO day 11 | mean (days with positives) |
|---|---|---|
| always_hold | n/a | n/a |
| time_only | n/a | n/a |
| logistic | n/a | n/a |
| lightgbm | n/a | n/a |
| xgboost | n/a | n/a |
| tree3 | n/a | n/a |
| mix_lgb+logistic | n/a | n/a |
### London | BOOK NOW | kolnb07 | rows 5618, positives per day [21, 42, 42] (days ['07', '08', '09'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | mean (days with positives) |
|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.40 | 0.66 | 0.59 | 0.550 |
| logistic | 0.61 | 0.84 | 0.51 | 0.655 |
| lightgbm | 0.61 | 0.85 | 0.42 | 0.630 |
| xgboost | 0.61 | 0.88 | 0.55 | 0.683 |
| tree3 | 0.63 | 0.48 | 0.47 | 0.528 |
| mix_lgb+logistic | 0.62 | 0.90 | 0.46 | 0.657 |
### London | BOOK NOW | kolnh07 | rows 2840, positives per day [21, 42, 21, 21] (days ['07', '08', '09', '10'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | mean (days with positives) |
|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.12 | 0.50 | 0.44 | 0.41 | 0.368 |
| logistic | 0.73 | 0.62 | 0.78 | 0.74 | 0.720 |
| lightgbm | 0.67 | 0.69 | 0.36 | 0.46 | 0.547 |
| xgboost | 0.77 | 0.69 | 0.22 | 0.36 | 0.511 |
| tree3 | 0.84 | 0.76 | 0.42 | 0.38 | 0.601 |
| mix_lgb+logistic | 0.71 | 0.69 | 0.62 | 0.66 | 0.672 |
### London | BOOK NOW | kolnb09 | rows 3315, positives per day [42, 21, 42] (days ['08', '09', '10'])
| model | LOO day 08 | LOO day 09 | LOO day 10 | mean (days with positives) |
|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.49 | 0.50 | 0.50 | 0.499 |
| logistic | 0.73 | 0.77 | 0.64 | 0.714 |
| lightgbm | 0.65 | 0.88 | 0.85 | 0.791 |
| xgboost | 0.66 | 0.81 | 0.85 | 0.772 |
| tree3 | 0.48 | 0.87 | 0.47 | 0.609 |
| mix_lgb+logistic | 0.76 | 0.85 | 0.84 | 0.815 |

## IN-TABLE TRADES ONLY (outside-table trades left out)
### Asia | BOOK NOW (trade IN PROFIT; positive = within 10 s of the perfect first booking) | rows 39815, positives per day [49, 147, 63, 84, 450] (days ['07', '08', '09', '10', '11'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.63 | 0.87 | 0.60 | 0.45 | 0.61 | 0.630 |
| logistic | 0.70 | 0.95 | 0.87 | 0.81 | 0.79 | 0.823 |
| lightgbm | 0.83 | 0.95 | 0.96 | 0.86 | 0.85 | 0.888 |
| xgboost | 0.79 | 0.96 | 0.96 | 0.83 | 0.87 | 0.882 |
| tree3 | 0.77 | 0.93 | 0.87 | 0.81 | 0.79 | 0.836 |
| mix_lgb+logistic | 0.78 | 0.95 | 0.92 | 0.85 | 0.85 | 0.873 |
### Asia | TIGHTEN NOW (rows where the perfect manager tightens the stop) | rows 54447, positives per day [49, 108, 60, 86, 247] (days ['07', '08', '09', '10', '11'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.55 | 0.54 | 0.40 | 0.51 | 0.61 | 0.522 |
| logistic | 0.87 | 0.91 | 0.93 | 0.87 | 0.80 | 0.876 |
| lightgbm | 0.83 | 0.92 | 0.90 | 0.90 | 0.89 | 0.888 |
| xgboost | 0.85 | 0.92 | 0.90 | 0.90 | 0.90 | 0.897 |
| tree3 | 0.66 | 0.65 | 0.75 | 0.60 | 0.61 | 0.653 |
| mix_lgb+logistic | 0.89 | 0.94 | 0.95 | 0.92 | 0.87 | 0.914 |
### Asia | INSTANT CUT (positive = within 10 s of the perfect early cut) | rows 54447, positives per day [2, 11, 0, 11, 22] (days ['07', '08', '09', '10', '11'])
| model | LOO day 07 | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | n/a | 0.50 | 0.50 | 0.500 |
| time_only | 0.50 | 0.57 | n/a | 0.99 | 0.50 | 0.642 |
| logistic | 0.92 | 0.91 | n/a | 1.00 | 0.96 | 0.948 |
| lightgbm | 0.35 | 0.49 | n/a | 0.50 | 0.93 | 0.566 |
| xgboost | 1.00 | 0.98 | n/a | 0.99 | 0.82 | 0.949 |
| tree3 | 0.50 | 0.81 | n/a | 0.81 | 0.49 | 0.651 |
| mix_lgb+logistic | 0.81 | 0.90 | n/a | 1.00 | 0.98 | 0.921 |
### London | BOOK NOW (trade IN PROFIT; positive = within 10 s of the perfect first booking) | rows 4623, positives per day [42, 21, 42, 63] (days ['08', '09', '10', '11'])
| model | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.53 | 0.45 | 0.34 | 0.35 | 0.419 |
| logistic | 0.66 | 0.76 | 0.74 | 0.73 | 0.722 |
| lightgbm | 0.60 | 0.82 | 0.74 | 0.82 | 0.745 |
| xgboost | 0.69 | 0.78 | 0.82 | 0.82 | 0.778 |
| tree3 | 0.43 | 0.87 | 0.82 | 0.51 | 0.656 |
| mix_lgb+logistic | 0.66 | 0.82 | 0.79 | 0.81 | 0.772 |
### London | TIGHTEN NOW (rows where the perfect manager tightens the stop) | rows 7363, positives per day [13, 6, 14, 51] (days ['08', '09', '10', '11'])
| model | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|
| always_hold | 0.50 | 0.50 | 0.50 | 0.50 | 0.500 |
| time_only | 0.59 | 0.70 | 0.61 | 0.62 | 0.630 |
| logistic | 0.67 | 0.91 | 0.79 | 0.80 | 0.790 |
| lightgbm | 0.82 | 0.93 | 0.89 | 0.84 | 0.871 |
| xgboost | 0.91 | 0.93 | 0.90 | 0.85 | 0.899 |
| tree3 | 0.48 | 0.79 | 0.73 | 0.67 | 0.667 |
| mix_lgb+logistic | 0.80 | 0.95 | 0.93 | 0.87 | 0.888 |
### London | INSTANT CUT (positive = within 10 s of the perfect early cut) | rows 7363, positives per day [0, 0, 1, 17] (days ['08', '09', '10', '11'])
| model | LOO day 08 | LOO day 09 | LOO day 10 | LOO day 11 | mean (days with positives) |
|---|---|---|---|---|---|
| always_hold | n/a | n/a | 0.50 | n/a | 0.500 |
| time_only | n/a | n/a | 0.98 | n/a | 0.982 |
| logistic | n/a | n/a | 0.88 | n/a | 0.876 |
| lightgbm | n/a | n/a | 0.99 | n/a | 0.990 |
| xgboost | n/a | n/a | 1.00 | n/a | 0.998 |
| tree3 | n/a | n/a | 0.50 | n/a | 0.500 |
| mix_lgb+logistic | n/a | n/a | 0.98 | n/a | 0.983 |

## READABLE RULES (depth-3 trees on all five days; read as description, not as a vote)
READABLE RULE (depth-3 tree on all days, Asia, book now (all Asia)): |--- seconds_since_run_max <= 37.50 / |   |--- first_push_max_pts <= 70.17 / |   |   |--- seconds_since_run_max <= 10.50 / |   |   |   |--- class: 1 / |   |   |--- seconds_since_run_max >  10.50 / |   |   |   |--- class: 1 / |   |--- first_push_max_pts >  70.17 / |   |   |--- x_YM_ret5m_sidesigned <= -2.37 / |   |   |   |--- class: 0 / |   |   |--- x_YM_ret5m_sidesigned >  -2.37 / |   |   |   |--- class: 0 / |--- seconds_since_run_max >  37.50 / |   |--- first_push_max_pts <= 15.53 / |   |   |--- first_push_max_pts <= 14.22 / |   |   |   |--- class: 0 / |   |   |--- first_push_max_pts >  14.22 / |   |   |   |--- class: 1 / |   |--- first_push_max_pts >  15.53 / |   |   |--- pullback_over_stop <= 0.06 / |   |   |   |--- class: 0 / |   |   |--- pullback_over_stop >  0.06 / |   |   |   |--- class: 0 / 
READABLE RULE (depth-3 tree on all days, Asia, tighten now (all Asia)): |--- seconds_since_run_max <= 0.50 / |   |--- t_since_fill_s <= 0.50 / |   |   |--- stop_safe_over_stop <= -0.18 / |   |   |   |--- class: 1 / |   |   |--- stop_safe_over_stop >  -0.18 / |   |   |   |--- class: 1 / |   |--- t_since_fill_s >  0.50 / |   |   |--- stop_safe_over_stop <= 0.05 / |   |   |   |--- class: 0 / |   |   |--- stop_safe_over_stop >  0.05 / |   |   |   |--- class: 1 / |--- seconds_since_run_max >  0.50 / |   |--- stop_safe_over_stop <= 1.43 / |   |   |--- exc_pts_prev <= 40.78 / |   |   |   |--- class: 0 / |   |   |--- exc_pts_prev >  40.78 / |   |   |   |--- class: 0 / |   |--- stop_safe_over_stop >  1.43 / |   |   |--- t_since_fill_s <= 4541.50 / |   |   |   |--- class: 1 / |   |   |--- t_since_fill_s >  4541.50 / |   |   |   |--- class: 1 / 
READABLE RULE (depth-3 tree on all days, Asia, KO-FIB book now): |--- seconds_since_run_max <= 38.50 / |   |--- run_max_over_stop <= 2.34 / |   |   |--- t_since_fill_s <= 1209.50 / |   |   |   |--- class: 1 / |   |   |--- t_since_fill_s >  1209.50 / |   |   |   |--- class: 0 / |   |--- run_max_over_stop >  2.34 / |   |   |--- class: 0 / |--- seconds_since_run_max >  38.50 / |   |--- pullback_over_stop <= 0.17 / |   |   |--- x_ES_ret5m_sidesigned <= -1.04 / |   |   |   |--- class: 1 / |   |   |--- x_ES_ret5m_sidesigned >  -1.04 / |   |   |   |--- class: 0 / |   |--- pullback_over_stop >  0.17 / |   |   |--- class: 0 / 
READABLE RULE (depth-3 tree on all days, London, book now (all London)): |--- pullback_after_first_push_pts <= 3.88 / |   |--- seconds_since_run_max <= 10.50 / |   |   |--- exc_over_stop <= 0.07 / |   |   |   |--- class: 0 / |   |   |--- exc_over_stop >  0.07 / |   |   |   |--- class: 1 / |   |--- seconds_since_run_max >  10.50 / |   |   |--- progress_to_target <= 0.43 / |   |   |   |--- class: 1 / |   |   |--- progress_to_target >  0.43 / |   |   |   |--- class: 0 / |--- pullback_after_first_push_pts >  3.88 / |   |--- t_since_fill_s <= 393.50 / |   |   |--- seconds_since_run_max <= 9.50 / |   |   |   |--- class: 1 / |   |   |--- seconds_since_run_max >  9.50 / |   |   |   |--- class: 0 / |   |--- t_since_fill_s >  393.50 / |   |   |--- first_push_max_pts <= 8.93 / |   |   |   |--- class: 1 / |   |   |--- first_push_max_pts >  8.93 / |   |   |   |--- class: 0 / 
READABLE RULE (depth-3 tree on all days, London, tighten now (all London)): |--- stop_safe_over_stop <= -0.50 / |   |--- t_since_fill_s <= 3.50 / |   |   |--- class: 1 / |   |--- t_since_fill_s >  3.50 / |   |   |--- seconds_since_run_max <= 17294.50 / |   |   |   |--- class: 0 / |   |   |--- seconds_since_run_max >  17294.50 / |   |   |   |--- class: 1 / |--- stop_safe_over_stop >  -0.50 / |   |--- seconds_since_run_max <= 0.50 / |   |   |--- x_CL_ret5m_sidesigned <= 18.39 / |   |   |   |--- class: 1 / |   |   |--- x_CL_ret5m_sidesigned >  18.39 / |   |   |   |--- class: 0 / |   |--- seconds_since_run_max >  0.50 / |   |   |--- stop_safe_over_stop <= 0.66 / |   |   |   |--- class: 1 / |   |   |--- stop_safe_over_stop >  0.66 / |   |   |   |--- class: 1 / 