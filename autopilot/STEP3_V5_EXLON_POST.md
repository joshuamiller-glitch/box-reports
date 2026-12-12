# EX-LON STEP 3 v5 (12 Dec 2026 ~16:00Z; Asia and London; LIVE WEEK 7-11 Dec; leave-one-day-out; DOLLARS ARE POLICY-SIMULATED (W-OPS wops_policy_sim_v1.py: the model acts only on knowable features; the first signal above a threshold picked on the training days books at the next print after the second less a tick; dollars from the live prints; vs the live manager) on the v5 labels (rows to the live exit): NOT row-level, NOT flattered by the label window. The earlier AUC / F1 / scoreboard numbers in STEP3_SUMMARY_ASIA_LONDON.md are ROW-LEVEL on v3 / v4 labels and ARE flattered: superseded for any dollar statement.)
CROSS-MARKET INPUTS ARE 1-MINUTE BARS (ES, YM, RTY, 6J, CL, ZN, ZB 2- and 5-minute returns, last completed minute): "no help" below means no help from 1-MINUTE data, NOT from the feeds: the 5-second / tick readings (EX-GATE v6 x5_ columns; NQ prints at tick level) are the open test and are not closed by this result. Internals are off in Asia / London.
Prediction files: /mnt/l2/l2vast/_exlon_kofade/ff/step3_preds_exlon_v5_all.parquet (fit on all 252 trades' days, models *_fit252) and step3_preds_exlon_v5_in_table.parquet (fit on the 180 in-table trades, models *_fit180); coverage = every live second of the Asia and London trades (114 of 252 trades; NY not covered: EX-NYPM). Inputs: v5 NQ-path columns (time, excursion over stop / target, run max / min, pullback, distance to stop / target, previous excursion, delta 30 / 60 s, progress to target, first push, pullback after the first push, seconds since run max, session, book code, side) = "nq"; plus the 1-minute cross-market columns (7-10 Dec; 11 Dec NaN) = "xmkt". NOT used: stop_safe, action, position flags, live / perfect exit columns. Multiclass (hold / tighten / book_part / exit_all), weights 25 on non-hold; post_perfect rows = hold.
## THE SAME LINE (gain over live per day, mean, by session; worst day of the five) per model and fit set; outputs /mnt/l2/l2vast/_exlon_kofade/ff/policy_<model>_<subset>.txt

### SUBSET all (all 252 live trades; Asia + London predicted, NY = live)
| model | 12-07 | 12-08 | 12-09 | 12-10 | 12-11 | mean a day | Asia | London | worst day: policy vs live |
|---|---|---|---|---|---|---|---|---|---|
| lgb_nq_v5_fit252 | +11506 | -17424 | +18781 | -1760 | +16664 | +5553 | +21082 | +6684 | -47763 vs -59269 |
| lgb_nq_xmkt_v5_fit252 | -2987 | -3140 | +21483 | -3640 | -19107 | -1478 | -6945 | -447 | -62256 vs -59269 |
| logistic_nq_xmkt_v5_fit252 | -224 | +6995 | -3745 | -13487 | +9685 | -155 | -20010 | +19233 | -59493 vs -59269 |
| mix_mean_lgb_xgb_logistic_v5_fit252 | -1065 | +489 | +24569 | -2900 | -10188 | +2181 | -5215 | +16120 | -60334 vs -59269 |
| time_only_fit252 | +0 | +0 | +0 | +0 | +0 | +0 | +0 | +0 | -59269 vs -59269 |
| xgb_nq_xmkt_v5_fit252 | -12049 | +163 | +6174 | +3840 | -30532 | -6481 | -41312 | +8907 | -71318 vs -59269 |

### SUBSET in_table (the 180 in-table trades of the current mix)
| model | 12-07 | 12-08 | 12-09 | 12-10 | 12-11 | mean a day | Asia | London | worst day: policy vs live |
|---|---|---|---|---|---|---|---|---|---|
| lgb_nq_v5_fit180 | -23643 | -5962 | +15455 | +33775 | +14092 | +6743 | +33118 | +598 | -8645 vs -22737 |
| lgb_nq_xmkt_v5_fit180 | -23643 | -1044 | +0 | +1279 | +10227 | -2636 | -13989 | +808 | -12510 vs -22737 |
| logistic_nq_xmkt_v5_fit180 | -5 | +8050 | +6705 | +5082 | +7125 | +5391 | +22754 | +4204 | -15612 vs -22737 |
| mix_mean_lgb_xgb_logistic_v5_fit180 | -23643 | -1024 | -1082 | +1279 | +13056 | -2283 | -12772 | +1358 | -9681 vs -22737 |
| time_only_fit180 | +0 | +0 | +0 | +0 | +0 | +0 | +0 | +0 | -22737 vs -22737 |
| xgb_nq_xmkt_v5_fit180 | +0 | +5761 | -1262 | +916 | -25248 | -3967 | -1163 | -18671 | -47985 vs -22737 |

## READ (plain): 
1. NO FAMILY IS A RELIABLE GAIN OVER THE LIVE MANAGER IN ASIA OR LONDON ON THIS WEEK. The sign of the Asia result changes with the model and the fit set: on all 252, LightGBM on the NQ path alone +21.1k, LightGBM with 1-minute cross-market -6.9k, logistic -20.0k, XGBoost -41.3k, mix -5.2k; on the 180 in-table trades, LightGBM nq +33.1k, logistic +22.8k, LightGBM xmkt -14.0k, mix -12.8k, XGBoost -1.2k. A result that flips sign with a one-column change is noise at five days; none of them is a setting to build. London: -0.4k to +19.2k on all 252 (logistic +19.2k, mix +16.1k, XGBoost +8.9k), -18.7k to +4.2k in-table: also unstable.
2. TIME-ONLY NEVER ACTS (threshold picked on the training days leaves it at zero actions): the time-since-fill baseline is the live manager (0) here: the path models are not beating a trivial time rule, they are just different from it, in both directions.
3. WORST DAY: the policy cuts the worst day on the in-table 180 (live -22.7k: LightGBM nq -8.6k, logistic -15.6k, mix -9.7k, LightGBM xmkt -12.5k; XGBoost -48.0k is worse) but not on all 252 (live -59.3k: LightGBM nq -47.8k better; the others -59.5k to -71.3k, equal or worse). One day (7 Dec, the Asia KO-FIB day) decides the worst-day number.
4. THE 'ASIA: LEAVE AS IS' EVIDENCE IS KEPT: policy-simulated, no Asia model is better than the live manager on both fit sets (the best, LightGBM nq, gains +21k and +33k but the same model with cross-market columns loses -7k and -14k, and logistic gains in-table and loses on all 252): the live manager stands on this week.
5. WHAT THIS IS NOT: five days, 114 Asia / London trades, 61 + 53 of them from the older builds on all-252 (the 180-trade fit has none): a starting place. The many-weeks runs are the test; nothing here is a setting.
OPEN: (a) my own half / all-lots policy simulation with the four numbers by book (code/ex_lon_cut/step3_v5d.py; running; will be posted as STEP3_V5_ASIA_LONDON_{ALL,INTABLE}.md); (b) per-book policy gains (KO-FIB, KO-RVWB, AS-FADE, AS-PNF, then London): in each policy_*.txt 'PER BOOK'; (c) the 5-second and tick-level readings (NQ prints, EX-GATE v6) side by side with the 1-minute bars; (d) many-weeks per-week fits, walk-forward, last-week-unchanged, pooled model.