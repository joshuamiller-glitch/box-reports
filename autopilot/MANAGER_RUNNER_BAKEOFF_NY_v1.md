# MANAGER RUNNER BAKE-OFF, NY AM / NY PM, FIRST TABLE (EX-NYPM, 12 Dec 2026; engine chain-level dollars: signs and ranks only, 0.2-0.3 of exact). WHAT IS SCORED: the RUNNER LEG after the engine's half (EX-GATE LEGS_v1: partial second, runner lots, runner pts per lot) on the 32 weeks of v6 label rows, decisions every 5 seconds after the half; the policy 'TAKE THE REST NOW' at the first 5-second row whose model score is in the top x percent (x = 5 / 10 / 20 percent of the score distribution of the TRAINING rows, i.e. the weeks before the test week; the 'x chosen on training weeks' rows pick the x with the largest in-sample training gain): the runner lots exit at the next print less one tick instead of the engine's runner exit; the half stays as the engine banked it; fees per round turn unchanged. Target label: 'taking the rest now beats the engine's runner exit' (y2); one variant ('hindsight-peak label') uses the runner's best second. WALK-FORWARD: train on ALL EARLIER weeks (pooled), score week N: the 12 recent weeks first, then the 20 random weeks (the earliest random weeks have few training weeks). Inputs: the knowable v6 features (excursion, run max / min, pullback, distances, progress to target, 30 / 60 s delta, first-push and pullback-after-push columns, seconds since the run max, book, side, seconds since the half): no futures, no internals, no sidecar score yet (next table). TIGHTEN IS NOT SCORED in this table (needs EX-GATE's runner-leg v2 first-return column: next). FOUR NUMBERS on the runner trades of the test weeks: income change, worst day, worst week, largest loss, days below half of the peak (live values in brackets). Families: LightGBM, XGBoost, CatBoost, RandomForest, ExtraTrees, logistic, MLP, kNN on path shape, LightGBM with the hindsight-peak label; mixes: average of LGBM / XGB / RF scores, average of all 8, vote 2-of-3 (top 10% of each), LightGBM AND 30 s move against. Hazard / quantile / sequence: not in this table. Runner trades: NY AM 400 / PM 178 in the recent 12 weeks, 614 / 278 in the random weeks (the 'runner' set = trades with an engine partial and runner lots).

## RECENT 12 WEEKS: NY AM (live runner income +1083170)
| model | rule | fired | income change $ | % of live runner income | worst day (live) | worst week (live) | largest loss (live) | days below half | weeks positive |
|---|---|---|---|---|---|---|---|---|---|
| LightGBM-hindsight-peak-label | top 10% | 380 | +85790 | +7.9% | -1930 (-1835) | +26195 (+14460) | -3420 (-6705) | (1, 55) (live (1, 55)) | 6 of 12 |
| LightGBM-hindsight-peak-label | top 20% | 397 | +84055 | +7.8% | -1930 (-1835) | +26195 (+14460) | -3420 (-6705) | (1, 55) (live (1, 55)) | 6 of 12 |
| LightGBM-hindsight-peak-label | top 5% | 322 | +66504 | +6.1% | -2260 (-1835) | +28635 (+14460) | -6615 (-6705) | (1, 55) (live (1, 55)) | 6 of 12 |
| kNN-pathshape | top 20% | 139 | +46761 | +4.3% | -1835 (-1835) | +22135 (+14460) | -5940 (-6705) | (1, 55) (live (1, 55)) | 7 of 12 |
| CatBoost | top 20% | 79 | +39551 | +3.7% | -1835 (-1835) | +17280 (+14460) | -6615 (-6705) | (1, 55) (live (1, 55)) | 10 of 12 |
| XGBoost | top 20% | 93 | +30847 | +2.8% | -1835 (-1835) | +16845 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 10 of 12 |
| logistic | top 20% | 98 | +29926 | +2.8% | -1265 (-1835) | +19120 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 7 of 12 |
| LightGBM | top 20% | 77 | +27381 | +2.5% | -1835 (-1835) | +17280 (+14460) | -6615 (-6705) | (1, 55) (live (1, 55)) | 8 of 12 |
| mix avg(LGBM,XGB,RF) | top 20% | 115 | +21576 | +2.0% | -1835 (-1835) | +17485 (+14460) | -6615 (-6705) | (1, 55) (live (1, 55)) | 9 of 12 |
| mix avg(LGBM,XGB,RF) | top 10% | 47 | +19340 | +1.8% | -1835 (-1835) | +16545 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 8 of 10 |
| LightGBM | top 10% | 20 | +18196 | +1.7% | -1835 (-1835) | +16330 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 10 of 10 |
| XGBoost | top 10% | 21 | +18181 | +1.7% | -1835 (-1835) | +14410 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 9 of 10 |
| kNN-pathshape | top 10% | 59 | +17361 | +1.6% | -1835 (-1835) | +18070 (+14460) | -5760 (-6705) | (1, 55) (live (1, 55)) | 7 of 11 |
| mix avg(all 8) | top 20% | 107 | +17256 | +1.6% | -1835 (-1835) | +17270 (+14460) | -6615 (-6705) | (1, 55) (live (1, 55)) | 8 of 12 |
| vote 2-of-3 (top 10% each) | vote | 17 | +15576 | +1.4% | -1835 (-1835) | +14410 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 9 of 10 |
| MLP | top 20% | 87 | +15411 | +1.4% | +1155 (-1835) | +17595 (+14460) | -6615 (-6705) | (0, 55) (live (1, 55)) | 7 of 12 |
| LightGBM AND 30 s move against | top 10% | 17 | +14676 | +1.4% | -1835 (-1835) | +15595 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 10 of 10 |
| ExtraTrees | top 10% | 13 | +14365 | +1.3% | -1835 (-1835) | +14460 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 6 of 6 |
| logistic | top 10% | 56 | +12606 | +1.2% | -1835 (-1835) | +16650 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 7 of 11 |
| mix avg(all 8) | top 10% | 55 | +11516 | +1.1% | -1835 (-1835) | +16295 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 7 of 12 |
| ExtraTrees | top 20% | 81 | +10601 | +1.0% | -1835 (-1835) | +17270 (+14460) | -5940 (-6705) | (1, 55) (live (1, 55)) | 8 of 12 |
| CatBoost | top 10% | 20 | +10496 | +1.0% | -1835 (-1835) | +14410 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 7 of 9 |
| MLP | top 5% | 17 | +10286 | +0.9% | -1835 (-1835) | +14460 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 5 of 8 |
| kNN-pathshape | top 5% | 21 | +9085 | +0.8% | -1835 (-1835) | +14460 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 7 of 9 |
| XGBoost | top 5% | 4 | +8550 | +0.8% | -1835 (-1835) | +14460 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 4 of 4 |
| logistic | top 5% | 36 | +8150 | +0.8% | -1835 (-1835) | +16345 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 7 of 10 |
| mix avg(LGBM,XGB,RF) | top 5% | 20 | +7205 | +0.7% | -1835 (-1835) | +15595 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 7 of 8 |
| CatBoost | top 5% | 5 | +6655 | +0.6% | -1835 (-1835) | +14410 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 3 of 4 |
| ExtraTrees | top 5% | 3 | +6180 | +0.6% | -1835 (-1835) | +14460 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 2 of 2 |
| mix avg(all 8) | top 5% | 23 | +4535 | +0.4% | -1835 (-1835) | +17595 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 8 of 10 |
| LightGBM | top 5% | 5 | +2470 | +0.2% | -1835 (-1835) | +14410 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 3 of 5 |
| RandomForest | top 10% | 7 | +2000 | +0.2% | -1835 (-1835) | +14460 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 3 of 4 |
| RandomForest | top 5% | 0 | +0 | +0.0% | -1835 (-1835) | +14460 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 0 of 0 |
| RandomForest | top 20% | 37 | -605 | -0.1% | -1835 (-1835) | +14460 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 5 of 9 |
| MLP | top 10% | 27 | -7904 | -0.7% | -1835 (-1835) | +14410 (+14460) | -6705 (-6705) | (1, 55) (live (1, 55)) | 3 of 11 |

## RECENT 12 WEEKS: NY PM (live runner income +968730)
| model | rule | fired | income change $ | % of live runner income | worst day (live) | worst week (live) | largest loss (live) | days below half | weeks positive |
|---|---|---|---|---|---|---|---|---|---|
| mix avg(LGBM,XGB,RF) | top 5% | 15 | +2615 | +0.3% | -540 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 6 of 7 |
| RandomForest | top 20% | 10 | +1505 | +0.2% | -540 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 2 of 4 |
| RandomForest | top 5% | 1 | +1305 | +0.1% | -540 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 1 of 1 |
| RandomForest | top 10% | 5 | +1010 | +0.1% | -540 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 1 of 2 |
| ExtraTrees | top 20% | 51 | +666 | +0.1% | -540 (-540) | +25125 (+30380) | -1890 (-4095) | (0, 51) (live (0, 51)) | 7 of 12 |
| ExtraTrees | top 5% | 5 | -1140 | -0.1% | -540 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 1 of 3 |
| CatBoost | top 5% | 10 | -1650 | -0.2% | -540 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 3 of 5 |
| LightGBM | top 5% | 10 | -1850 | -0.2% | -540 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 4 of 6 |
| logistic | top 20% | 98 | -4969 | -0.5% | -160 (-540) | +27315 (+30380) | -160 (-4095) | (0, 51) (live (0, 51)) | 6 of 12 |
| kNN-pathshape | top 5% | 30 | -5395 | -0.6% | -1120 (-540) | +31370 (+30380) | -1420 (-4095) | (0, 50) (live (0, 51)) | 7 of 10 |
| LightGBM | top 10% | 21 | -5760 | -0.6% | -160 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 4 of 9 |
| vote 2-of-3 (top 10% each) | vote | 16 | -6995 | -0.7% | -540 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 5 of 8 |
| LightGBM AND 30 s move against | top 10% | 20 | -7555 | -0.8% | -160 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 4 of 9 |
| logistic | top 5% | 63 | -8744 | -0.9% | -160 (-540) | +24715 (+30380) | -4095 (-4095) | (0, 50) (live (0, 51)) | 6 of 12 |
| ExtraTrees | top 10% | 14 | -8995 | -0.9% | -1070 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 50) (live (0, 51)) | 2 of 5 |
| XGBoost | top 10% | 23 | -9245 | -1.0% | -540 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 4 of 9 |
| XGBoost | top 5% | 11 | -9375 | -1.0% | -540 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 2 of 6 |
| mix avg(all 8) | top 5% | 23 | -10855 | -1.1% | -470 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 50) (live (0, 51)) | 6 of 10 |
| MLP | top 5% | 8 | -11180 | -1.2% | -540 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 1 of 5 |
| logistic | top 10% | 79 | -15649 | -1.6% | -160 (-540) | +26390 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 5 of 12 |
| kNN-pathshape | top 10% | 77 | -16669 | -1.7% | -160 (-540) | +26665 (+30380) | -160 (-4095) | (0, 51) (live (0, 51)) | 5 of 12 |
| CatBoost | top 10% | 21 | -16780 | -1.7% | -160 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 4 of 9 |
| mix avg(all 8) | top 10% | 56 | -17044 | -1.8% | -470 (-540) | +26015 (+30380) | -4095 (-4095) | (0, 50) (live (0, 51)) | 5 of 12 |
| MLP | top 20% | 61 | -18254 | -1.9% | -160 (-540) | +33570 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 4 of 12 |
| MLP | top 10% | 22 | -20175 | -2.1% | -540 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 3 of 9 |
| LightGBM | top 20% | 45 | -26435 | -2.7% | -160 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 4 of 11 |
| XGBoost | top 20% | 56 | -27220 | -2.8% | -160 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 5 of 11 |
| CatBoost | top 20% | 49 | -29515 | -3.0% | -160 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 3 of 11 |
| mix avg(LGBM,XGB,RF) | top 10% | 26 | -30945 | -3.2% | -540 (-540) | +30380 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 3 of 9 |
| mix avg(LGBM,XGB,RF) | top 20% | 57 | -38605 | -4.0% | -160 (-540) | +26840 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 4 of 12 |
| mix avg(all 8) | top 20% | 96 | -39414 | -4.1% | -160 (-540) | +27590 (+30380) | -4095 (-4095) | (0, 51) (live (0, 51)) | 3 of 12 |
| kNN-pathshape | top 20% | 125 | -55679 | -5.7% | -160 (-540) | +27440 (+30380) | -160 (-4095) | (0, 51) (live (0, 51)) | 3 of 12 |
| LightGBM-hindsight-peak-label | top 10% | 177 | -62349 | -6.4% | +510 (-540) | +26955 (+30380) | +205 (-4095) | (0, 52) (live (0, 51)) | 3 of 12 |
| LightGBM-hindsight-peak-label | top 20% | 177 | -63949 | -6.6% | +510 (-540) | +26955 (+30380) | +205 (-4095) | (0, 52) (live (0, 51)) | 3 of 12 |
| LightGBM-hindsight-peak-label | top 5% | 175 | -68204 | -7.0% | -540 (-540) | +26955 (+30380) | -1400 (-4095) | (0, 51) (live (0, 51)) | 3 of 12 |

## RANDOM WEEKS: NY AM (live runner income +1815740)
| model | rule | fired | income change $ | % of live runner income | worst day (live) | worst week (live) | largest loss (live) | days below half | weeks positive |
|---|---|---|---|---|---|---|---|---|---|
| ExtraTrees | top 5% | 8 | +60 | +0.0% | -1350 (-1670) | +44355 (+44355) | -6075 (-6075) | (1, 85) (live (1, 85)) | 4 of 6 |
| RandomForest | top 5% | 3 | -520 | -0.0% | -1670 (-1670) | +44355 (+44355) | -6075 (-6075) | (1, 85) (live (1, 85)) | 2 of 3 |
| mix avg(LGBM,XGB,RF) | top 5% | 36 | -1180 | -0.1% | -210 (-1670) | +44355 (+44355) | -6075 (-6075) | (2, 86) (live (1, 85)) | 7 of 12 |
| XGBoost | top 10% | 25 | -5910 | -0.3% | -1670 (-1670) | +44465 (+44355) | -6075 (-6075) | (1, 85) (live (1, 85)) | 9 of 13 |
| XGBoost | top 5% | 7 | -6105 | -0.3% | -1670 (-1670) | +44355 (+44355) | -6075 (-6075) | (1, 85) (live (1, 85)) | 2 of 6 |
| vote 2-of-3 (top 10% each) | vote | 18 | -6180 | -0.3% | -1670 (-1670) | +44435 (+44355) | -6075 (-6075) | (1, 85) (live (1, 85)) | 9 of 12 |
| kNN-pathshape | top 10% | 89 | -7638 | -0.4% | +585 (-1670) | +45755 (+44355) | -6075 (-6075) | (2, 86) (live (1, 85)) | 9 of 18 |
| MLP | top 20% | 128 | -8373 | -0.5% | -1270 (-1670) | +48925 (+44355) | -6075 (-6075) | (0, 85) (live (1, 85)) | 9 of 18 |
| MLP | top 10% | 64 | -10689 | -0.6% | -1670 (-1670) | +43350 (+44355) | -6075 (-6075) | (1, 85) (live (1, 85)) | 9 of 18 |
| ExtraTrees | top 10% | 16 | -11055 | -0.6% | -960 (-1670) | +44695 (+44355) | -6075 (-6075) | (1, 85) (live (1, 85)) | 8 of 12 |
| logistic | top 5% | 61 | -11080 | -0.6% | -1230 (-1670) | +45215 (+44355) | -5580 (-6075) | (1, 85) (live (1, 85)) | 11 of 17 |
| LightGBM | top 5% | 8 | -11805 | -0.7% | -1670 (-1670) | +44355 (+44355) | -6075 (-6075) | (1, 85) (live (1, 85)) | 3 of 5 |
| mix avg(all 8) | top 10% | 58 | -13459 | -0.7% | -815 (-1670) | +44355 (+44355) | -6075 (-6075) | (2, 86) (live (1, 85)) | 9 of 15 |
| mix avg(LGBM,XGB,RF) | top 10% | 63 | -13884 | -0.8% | -210 (-1670) | +44465 (+44355) | -6075 (-6075) | (2, 86) (live (1, 85)) | 9 of 14 |
| mix avg(all 8) | top 5% | 28 | -13950 | -0.8% | -210 (-1670) | +44355 (+44355) | -6075 (-6075) | (2, 86) (live (1, 85)) | 6 of 10 |
| RandomForest | top 10% | 13 | -17125 | -0.9% | -1670 (-1670) | +45605 (+44355) | -6075 (-6075) | (1, 85) (live (1, 85)) | 5 of 9 |
| MLP | top 5% | 33 | -17774 | -1.0% | -1690 (-1670) | +44355 (+44355) | -6075 (-6075) | (1, 85) (live (1, 85)) | 7 of 14 |
| LightGBM AND 30 s move against | top 10% | 20 | -19955 | -1.1% | -1670 (-1670) | +44435 (+44355) | -6075 (-6075) | (2, 85) (live (1, 85)) | 7 of 12 |
| CatBoost | top 5% | 9 | -22005 | -1.2% | -1350 (-1670) | +44355 (+44355) | -6075 (-6075) | (1, 85) (live (1, 85)) | 4 of 7 |
| CatBoost | top 10% | 24 | -23000 | -1.3% | -1270 (-1670) | +43245 (+44355) | -6075 (-6075) | (1, 85) (live (1, 85)) | 8 of 14 |
| logistic | top 10% | 102 | -25039 | -1.4% | -375 (-1670) | +48230 (+44355) | -6750 (-6075) | (2, 86) (live (1, 85)) | 8 of 18 |
| kNN-pathshape | top 5% | 45 | -26655 | -1.5% | +485 (-1670) | +46805 (+44355) | -6075 (-6075) | (2, 86) (live (1, 85)) | 10 of 15 |
| logistic | top 20% | 175 | -26708 | -1.5% | +175 (-1670) | +45190 (+44355) | -3600 (-6075) | (1, 86) (live (1, 85)) | 10 of 18 |
| ExtraTrees | top 20% | 97 | -29094 | -1.6% | +385 (-1670) | +46855 (+44355) | -5940 (-6075) | (1, 86) (live (1, 85)) | 9 of 18 |
| LightGBM | top 10% | 23 | -30710 | -1.7% | -1670 (-1670) | +44435 (+44355) | -6075 (-6075) | (2, 85) (live (1, 85)) | 7 of 13 |
| CatBoost | top 20% | 93 | -32014 | -1.8% | -700 (-1670) | +41985 (+44355) | -6075 (-6075) | (1, 85) (live (1, 85)) | 9 of 18 |
| LightGBM | top 20% | 93 | -32419 | -1.8% | -1215 (-1670) | +42845 (+44355) | -6075 (-6075) | (2, 85) (live (1, 85)) | 5 of 17 |
| kNN-pathshape | top 20% | 190 | -34548 | -1.9% | +430 (-1670) | +49650 (+44355) | -3600 (-6075) | (1, 86) (live (1, 85)) | 10 of 18 |
| RandomForest | top 20% | 60 | -35799 | -2.0% | -165 (-1670) | +47665 (+44355) | -6075 (-6075) | (2, 86) (live (1, 85)) | 7 of 17 |
| LightGBM-hindsight-peak-label | top 5% | 482 | -38534 | -2.1% | -1670 (-1670) | +52980 (+44355) | -6075 (-6075) | (2, 85) (live (1, 85)) | 7 of 18 |
| mix avg(all 8) | top 20% | 147 | -39087 | -2.2% | +410 (-1670) | +44605 (+44355) | -5940 (-6075) | (1, 86) (live (1, 85)) | 6 of 18 |
| mix avg(LGBM,XGB,RF) | top 20% | 141 | -42303 | -2.3% | -665 (-1670) | +44700 (+44355) | -6075 (-6075) | (2, 86) (live (1, 85)) | 7 of 18 |
| LightGBM-hindsight-peak-label | top 10% | 580 | -63667 | -3.5% | +1250 (-1670) | +56095 (+44355) | -5940 (-6075) | (0, 86) (live (1, 85)) | 7 of 18 |
| XGBoost | top 20% | 101 | -69639 | -3.8% | -1670 (-1670) | +44985 (+44355) | -6075 (-6075) | (2, 85) (live (1, 85)) | 5 of 17 |
| LightGBM-hindsight-peak-label | top 20% | 612 | -81988 | -4.5% | +1250 (-1670) | +63045 (+44355) | +385 (-6075) | (0, 86) (live (1, 85)) | 6 of 18 |

## RANDOM WEEKS: NY PM (live runner income +1355680)
| model | rule | fired | income change $ | % of live runner income | worst day (live) | worst week (live) | largest loss (live) | days below half | weeks positive |
|---|---|---|---|---|---|---|---|---|---|
| LightGBM | top 10% | 36 | +320 | +0.0% | -1005 (-1005) | +22330 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 9 of 13 |
| MLP | top 20% | 129 | -560 | -0.0% | +245 (-1005) | +20100 (+22150) | -3420 (-3420) | (0, 82) (live (0, 80)) | 10 of 19 |
| LightGBM | top 5% | 16 | -3030 | -0.2% | -1005 (-1005) | +22150 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 7 of 10 |
| vote 2-of-3 (top 10% each) | vote | 24 | -3470 | -0.3% | -1005 (-1005) | +22330 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 9 of 12 |
| MLP | top 10% | 66 | -3810 | -0.3% | +245 (-1005) | +22435 (+22150) | -3420 (-3420) | (1, 82) (live (0, 80)) | 9 of 17 |
| CatBoost | top 10% | 46 | -5115 | -0.4% | -1005 (-1005) | +22330 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 7 of 14 |
| LightGBM AND 30 s move against | top 10% | 22 | -6230 | -0.5% | -1005 (-1005) | +22150 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 7 of 10 |
| ExtraTrees | top 20% | 88 | -7930 | -0.6% | -1005 (-1005) | +22295 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 13 of 18 |
| ExtraTrees | top 10% | 10 | -9145 | -0.7% | -1005 (-1005) | +22150 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 3 of 6 |
| CatBoost | top 5% | 30 | -12010 | -0.9% | -1005 (-1005) | +22330 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 7 of 12 |
| RandomForest | top 5% | 1 | -13005 | -1.0% | -1005 (-1005) | +22150 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 0 of 1 |
| XGBoost | top 5% | 22 | -13715 | -1.0% | -1005 (-1005) | +22150 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 5 of 9 |
| ExtraTrees | top 5% | 2 | -14045 | -1.0% | -1005 (-1005) | +22150 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 0 of 1 |
| RandomForest | top 10% | 1 | -14625 | -1.1% | -1005 (-1005) | +22150 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 0 of 1 |
| RandomForest | top 20% | 59 | -15955 | -1.2% | -1005 (-1005) | +22150 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 6 of 12 |
| mix avg(LGBM,XGB,RF) | top 5% | 49 | -16260 | -1.2% | -1005 (-1005) | +22330 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 7 of 13 |
| MLP | top 5% | 36 | -16595 | -1.2% | -1005 (-1005) | +22295 (+22150) | -3420 (-3420) | (0, 81) (live (0, 80)) | 9 of 15 |
| XGBoost | top 10% | 40 | -17350 | -1.3% | -1005 (-1005) | +22330 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 8 of 14 |
| mix avg(LGBM,XGB,RF) | top 10% | 72 | -18460 | -1.4% | -1005 (-1005) | +21505 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 9 of 16 |
| kNN-pathshape | top 10% | 159 | -27240 | -2.0% | +250 (-1005) | +16455 (+22150) | -3420 (-3420) | (0, 82) (live (0, 80)) | 7 of 19 |
| mix avg(LGBM,XGB,RF) | top 20% | 134 | -27431 | -2.0% | -1005 (-1005) | +23100 (+22150) | -3420 (-3420) | (0, 81) (live (0, 80)) | 10 of 19 |
| LightGBM | top 20% | 89 | -29885 | -2.2% | -1005 (-1005) | +21745 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 7 of 17 |
| mix avg(all 8) | top 5% | 71 | -31270 | -2.3% | -1005 (-1005) | +22330 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 9 of 17 |
| mix avg(all 8) | top 10% | 115 | -34220 | -2.5% | -1005 (-1005) | +20795 (+22150) | -3420 (-3420) | (0, 81) (live (0, 80)) | 7 of 19 |
| CatBoost | top 20% | 90 | -34360 | -2.5% | -1005 (-1005) | +22330 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 8 of 17 |
| LightGBM-hindsight-peak-label | top 10% | 277 | -36510 | -2.7% | +645 (-1005) | +18860 (+22150) | +195 (-3420) | (0, 82) (live (0, 80)) | 7 of 19 |
| kNN-pathshape | top 5% | 98 | -40160 | -3.0% | -405 (-1005) | +21370 (+22150) | -3420 (-3420) | (0, 81) (live (0, 80)) | 7 of 19 |
| LightGBM-hindsight-peak-label | top 20% | 277 | -40320 | -3.0% | +645 (-1005) | +18860 (+22150) | +195 (-3420) | (0, 82) (live (0, 80)) | 7 of 19 |
| XGBoost | top 20% | 83 | -42245 | -3.1% | -1005 (-1005) | +22000 (+22150) | -3420 (-3420) | (0, 80) (live (0, 80)) | 6 of 16 |
| mix avg(all 8) | top 20% | 172 | -47050 | -3.5% | -1005 (-1005) | +16310 (+22150) | -3420 (-3420) | (0, 81) (live (0, 80)) | 7 of 19 |
| LightGBM-hindsight-peak-label | top 5% | 270 | -57195 | -4.2% | +700 (-1005) | +19500 (+22150) | -3420 (-3420) | (0, 82) (live (0, 80)) | 6 of 19 |
| logistic | top 5% | 97 | -58710 | -4.3% | -1005 (-1005) | +22150 (+22150) | -3420 (-3420) | (1, 80) (live (0, 80)) | 5 of 17 |
| logistic | top 20% | 179 | -58766 | -4.3% | +245 (-1005) | +15760 (+22150) | -3420 (-3420) | (1, 82) (live (0, 80)) | 6 of 19 |
| kNN-pathshape | top 20% | 233 | -59941 | -4.4% | +515 (-1005) | +17340 (+22150) | -2275 (-3420) | (0, 82) (live (0, 80)) | 7 of 19 |
| logistic | top 10% | 130 | -63350 | -4.7% | -1005 (-1005) | +16920 (+22150) | -3420 (-3420) | (1, 80) (live (0, 80)) | 4 of 19 |

## READING (EX-NYPM)
1. NY AM, RECENT 12 WEEKS: 32 of the 35 model-rule rows are positive (median +14.4k, +1.3 percent of the runner trades' live income of +1.08M): the best single models at the top-20 percent dial are kNN on path shape (+46.8k, +4.3 percent, 7 of 12 weeks), CatBoost (+39.6k, 10 of 12 weeks), XGBoost (+30.8k, 10 of 12), LightGBM (+27.4k, 8 of 12); the best mix is the average of LGBM / XGB / RF at top 10 percent (+19.3k, 8 of 10 weeks) and the vote (+15.6k, 9 of 10); the rank dial: more is better up to 20 percent (top 5 percent +2k to +9k). The hindsight-label model gains most (+66k to +86k) but fires on 322-397 of the 400 trades (it takes the rest at the first row: an early-exit rule, 6 of 12 weeks): not a read, a rule 'take the rest early'. THE FOUR NUMBERS: worst day, worst week and days below half do not move (the engine's NY AM runner trades are not where the worst days sit: worst day -1.8k); the largest loss is unchanged for the learned models (-6.7k).
2. NY AM, RANDOM 20 WEEKS: the same models lose: 1 of 35 rows is positive (+0.06k), median -20.0k: the recent-12 gain does NOT carry to the older weeks (the sign flips): do not read the recent NY AM gain as a stable rule.
3. NY PM: recent 12 weeks 5 of 35 rows positive (best +2.6k, median -10.9k); random weeks 1 of 35 (+0.3k, median -17.4k): NO MODEL READS THE NY PM RUNNER: leave NY PM as is.
4. WHAT THIS MEANS: the runner read is weak: a model that takes the rest at the top 5-20 percent of its scores gains a few percent of the runner income in the 12 recent NY AM weeks and loses in the older weeks and in NY PM; the sign depends on the weeks. Nothing here is a vote for a build; EX-GATE's exact runner-leg labels and the exact engine decide.
5. NOT YET: tighten (needs the first-return-to-entry column), hazard / quantile / sequence families, the futures / sidecar b score / internals as inputs (with and without), NY-BOLL adaptive flag file, the canonical evaluator runs (wops_policy_sim_v3.py): next.


# THE RUNNERS OF NY-NODE AND NP-DELTA AFTER THE ENGINE'S HALF (EX-NYPM; EX-GATE LEGS_v1 + v6 rows; 32 weeks; path / engine labels): outcome of the runner leg (the lots left after the half at T/2) and what separated them at the moment of the half

NY-NODE: 434 runners (T = 30 pts); outcome: between 0.5 T and T 255 (59%), came back (0 to 0.5 T) 71 (16%), reached T 56 (13%), between -0.9 R and 0 (back through entry) 52 (12%); mean runner pts per lot 14.7 (T/2 half already booked at 15.0)
   seconds to the half                      reached T: low third 14% middle third 9% high third 16% | came back to entry or stopped (<=0): low third 17% middle third 7% high third 12%
   30 s move at the half (side-signed pts)  reached T: low third 14% middle third 11% high third 13% | came back to entry or stopped (<=0): low third 14% middle third 9% high third 5%
   pullback after first push / push         reached T: low third 15% middle third 14% high third 10% | came back to entry or stopped (<=0): low third 2% middle third 8% high third 25%
   seconds since the run max                reached T: low third 15% middle third 10% high third 14% | came back to entry or stopped (<=0): low third 2% middle third 19% high third 17%
   by ET entry hour: 09 h n 247 reachT 14% back 12% | 10 h n 129 reachT 13% back 9% | 11 h n 58 reachT 7% back 17%

NP-DELTA: 192 runners (T = 60 pts); outcome: reached T 104 (54%), between -0.9 R and 0 (back through entry) 40 (21%), came back (0 to 0.5 T) 36 (19%), between 0.5 T and T 12 (6%); mean runner pts per lot 32.8 (T/2 half already booked at 29.2)
   seconds to the half                      reached T: low third 45% middle third 56% high third 61% | came back to entry or stopped (<=0): low third 22% middle third 28% high third 12%
   30 s move at the half (side-signed pts)  reached T: low third 49% middle third 59% high third 55% | came back to entry or stopped (<=0): low third 22% middle third 16% high third 26%
   pullback after first push / push         reached T: low third 62% middle third 52% high third 48% | came back to entry or stopped (<=0): low third 14% middle third 20% high third 28%
   seconds since the run max                reached T: low third 58% middle third 51% high third 52% | came back to entry or stopped (<=0): low third 18% middle third 28% high third 17%
   by ET entry hour: 12 h n 64 reachT 62% back 22% | 13 h n 43 reachT 53% back 21% | 14 h n 36 reachT 50% back 28% | 15 h n 49 reachT 47% back 14%

NY-OFI: 170 runners (T = 60 pts); outcome: between 0.5 T and T 113 (66%), between -0.9 R and 0 (back through entry) 30 (18%), reached T 14 (8%), came back (0 to 0.5 T) 13 (8%); mean runner pts per lot 28.3 (T/2 half already booked at 29.6)
   seconds to the half                      reached T: low third 7% middle third 16% high third 2% | came back to entry or stopped (<=0): low third 18% middle third 16% high third 20%
   30 s move at the half (side-signed pts)  reached T: low third 7% middle third 11% high third 6% | came back to entry or stopped (<=0): low third 20% middle third 13% high third 22%
   pullback after first push / push         reached T: low third 9% middle third 5% high third 11% | came back to entry or stopped (<=0): low third 11% middle third 21% high third 21%
   seconds since the run max                reached T: low third 4% middle third 6% high third 16% | came back to entry or stopped (<=0): low third 16% middle third 19% high third 18%
   by ET entry hour: 09 h n 73 reachT 11% back 21% | 10 h n 74 reachT 7% back 16% | 11 h n 23 reachT 4% back 13%

NY-BOLL: 56 runners (T = 60 pts); outcome: reached T 31 (55%), came back (0 to 0.5 T) 12 (21%), between -0.9 R and 0 (back through entry) 12 (21%), between 0.5 T and T 1 (2%); mean runner pts per lot 23.9 (T/2 half already booked at 29.5)
   seconds to the half                      reached T: low third 63% middle third 61% high third 42% | came back to entry or stopped (<=0): low third 21% middle third 6% high third 37%
   30 s move at the half (side-signed pts)  reached T: low third 47% middle third 53% high third 65% | came back to entry or stopped (<=0): low third 35% middle third 18% high third 12%
   pullback after first push / push         reached T: low third 74% middle third 50% high third 42% | came back to entry or stopped (<=0): low third 11% middle third 22% high third 32%
   seconds since the run max                reached T: low third 73% middle third 30% high third 31% | came back to entry or stopped (<=0): low third 12% middle third 20% high third 46%
   by ET entry hour: 09 h n 20 reachT 60% back 15% | 10 h n 23 reachT 52% back 26% | 11 h n 13 reachT 54% back 23%

NY-FIB: 40 runners (T = 120 pts); outcome: came back (0 to 0.5 T) 25 (62%), between 0.5 T and T 12 (30%), reached T 3 (8%); mean runner pts per lot 62.1 (T/2 half already booked at 59.7)
   seconds to the half                      reached T: low third 8% middle third 7% high third 8% | came back to entry or stopped (<=0): low third 0% middle third 0% high third 0%
   30 s move at the half (side-signed pts)  reached T: low third 8% middle third 7% high third 8% | came back to entry or stopped (<=0): low third 0% middle third 0% high third 0%
   pullback after first push / push         reached T: low third 8% middle third 7% high third 8% | came back to entry or stopped (<=0): low third 0% middle third 0% high third 0%
   seconds since the run max                reached T: low third 4% middle third 20% high third 0% | came back to entry or stopped (<=0): low third 0% middle third 0% high third 0%
   by ET entry hour: 09 h n 25 reachT 8% back 0% | 10 h n 13 reachT 8% back 0%