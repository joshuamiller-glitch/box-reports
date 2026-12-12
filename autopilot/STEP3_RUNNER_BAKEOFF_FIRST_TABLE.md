# EX-LON RUNNER BAKE-OFF, FIRST TABLE (12 recent weeks 14 Sep - 4 Dec 2026, walk-forward: fit on the 4 weeks before; rank dial = top 5 / 10 / 20% of the runner-row scores of the PREVIOUS week scored by a model fit on the three before (training data only); decision at each 5-second row after the engine half (rows are 1-second; the first row at or above the dial acts); ACTION = TAKE NOW: the runner lots (capped live lots x runner share, whole lots, minimum 1) leave at the next print less a tick replacing the engine's runner exit (EX-GATE LEGS_v1 runner_pts_per_lot, IMPLIED price: signs are leads); fee unchanged (each lot closes once); NQ-only inputs (v6 week files have no cross-market columns; internals: none); CHAIN-LEVEL: exact dollars are 0.1-0.3 of chain; engine = the weeks replay at the live capped lots; Asia + London; my labels: perfect runner exit = the best print after the half (+-10 s), NOT EX-GATE's RUNNER_LABELS_v2 yet)
ENGINE (Asia + London, 12 weeks, capped lots): income +266925; worst day -97446; worst week -132925; largest loss -10394; days below half the peak 17 of 43; runner trades (with a partial and a runner) 672
MECHANICAL BASELINES (W-OPS, chain-level, all weeks and sessions; the bar): TAKE NOW at the half: income -14k (-0.2%), days below half 0 vs 3, largest loss -0.4k vs -11.0k, Asia +73.6k, London +19.2k, NY AM +12.7k, NY PM -119.5k; TIGHTEN TO ENTRY: income +9.3k, London worst day -5.3k vs -14.6k, Asia -44.4k; and the exact engine did NOT confirm take-all at 0.5 T on KO-RVWB (-20.8k).

## MODE first_crossing (act at the first row after the half whose score is in the top x percent)
| model | top % | trades acted | gain total $ (Asia / London) | positive weeks of 12 | income change % | worst day (engine -97446) | worst week (engine -132925) | largest loss (engine -10394) | days below half (engine 17 of 43) |
|---|---|---|---|---|---|---|---|---|---|
| hazard_lgb | 5 | 327 | +28347 (+20013 / +8334) | 8 | +10.62 | -90464 | -123878 | -10394 | 20 |
| knn | 5 | 570 | +26173 (+18793 / +7379) | 9 | +9.81 | -91174 | -117844 | -10394 | 20 |
| logistic | 5 | 598 | +10702 (+13653 / -2951) | 8 | +4.01 | -97918 | -118054 | -10394 | 22 |
| xgboost | 5 | 578 | +7629 (+9384 / -1755) | 8 | +2.86 | -89105 | -124401 | -10394 | 21 |
| catboost | 5 | 579 | +4907 (-3905 / +8812) | 8 | +1.84 | -89225 | -121476 | -10394 | 21 |
| extra_trees | 5 | 593 | +3963 (+8803 / -4840) | 8 | +1.48 | -92138 | -123405 | -10394 | 21 |
| mix_avg_all | 5 | 585 | +3446 (-9643 / +13089) | 9 | +1.29 | -93244 | -127045 | -10394 | 20 |
| lightgbm | 5 | 592 | -880 (-307 / -573) | 9 | -0.33 | -89565 | -125486 | -10394 | 23 |
| mlp | 5 | 469 | -8338 (-1372 / -6966) | 6 | -3.12 | -91364 | -123539 | -10394 | 20 |
| elastic_net | 5 | 531 | -10162 (+3105 / -13268) | 8 | -3.81 | -97858 | -125835 | -10394 | 21 |
| random_forest | 5 | 584 | -15558 (-18542 / +2985) | 7 | -5.83 | -95343 | -134694 | -10394 | 23 |
| mix_avg_gbm | 5 | 561 | -26860 (-27992 / +1132) | 9 | -10.06 | -88379 | -124467 | -10394 | 22 |
| hazard_lgb | 10 | 423 | +40803 (+22788 / +18015) | 9 | +15.29 | -91954 | -114475 | -10394 | 21 |
| knn | 10 | 632 | +32717 (+26113 / +6604) | 9 | +12.26 | -91784 | -119851 | -10394 | 20 |
| mix_avg_gbm | 10 | 649 | +24863 (+12951 / +11912) | 8 | +9.31 | -94044 | -116160 | -10394 | 23 |
| extra_trees | 10 | 648 | +17935 (+15941 / +1994) | 8 | +6.72 | -91814 | -121222 | -10394 | 24 |
| mix_avg_all | 10 | 640 | +1617 (-3830 / +5447) | 8 | +0.61 | -96634 | -123747 | -10394 | 23 |
| logistic | 10 | 641 | -2563 (+3710 / -6273) | 8 | -0.96 | -96374 | -121502 | -10394 | 23 |
| mlp | 10 | 596 | -3124 (-7804 / +4680) | 8 | -1.17 | -99054 | -127911 | -10394 | 22 |
| random_forest | 10 | 636 | -7038 (-4569 / -2468) | 8 | -2.64 | -88988 | -128451 | -10394 | 24 |
| lightgbm | 10 | 637 | -7816 (-6175 / -1641) | 8 | -2.93 | -94155 | -130953 | -10394 | 24 |
| xgboost | 10 | 630 | -10091 (-6260 / -3831) | 8 | -3.78 | -95150 | -128986 | -10394 | 24 |
| catboost | 10 | 634 | -10360 (-7419 / -2941) | 9 | -3.88 | -89384 | -126942 | -10394 | 24 |
| elastic_net | 10 | 608 | -11587 (-8984 / -2604) | 8 | -4.34 | -95344 | -122064 | -10394 | 22 |
| hazard_lgb | 20 | 525 | +26928 (+24334 / +2594) | 8 | +10.09 | -93569 | -113705 | -10394 | 22 |
| extra_trees | 20 | 669 | +13147 (+16120 / -2973) | 8 | +4.93 | -93804 | -113968 | -10394 | 23 |
| mlp | 20 | 653 | +11505 (+5338 / +6167) | 9 | +4.31 | -97674 | -132537 | -10394 | 24 |
| elastic_net | 20 | 668 | +7143 (+10876 / -3733) | 8 | +2.68 | -96634 | -113437 | -10394 | 24 |
| knn | 20 | 661 | +6031 (+10804 / -4773) | 8 | +2.26 | -94724 | -124046 | -10394 | 23 |
| mix_avg_all | 20 | 668 | +5767 (+8835 / -3068) | 8 | +2.16 | -96634 | -120033 | -10394 | 23 |
| lightgbm | 20 | 664 | +4968 (+8316 / -3348) | 8 | +1.86 | -92714 | -118632 | -10394 | 23 |
| mix_avg_gbm | 20 | 669 | +3180 (+9143 / -5963) | 8 | +1.19 | -96634 | -114800 | -10394 | 23 |
| logistic | 20 | 668 | +2749 (+6482 / -3733) | 8 | +1.03 | -96634 | -117541 | -10394 | 24 |
| random_forest | 20 | 668 | +1753 (+5561 / -3808) | 8 | +0.66 | -93774 | -122427 | -10394 | 24 |
| catboost | 20 | 661 | -452 (+3571 / -4023) | 8 | -0.17 | -90369 | -125447 | -10394 | 24 |
| xgboost | 20 | 661 | -2254 (+379 / -2633) | 8 | -0.84 | -97790 | -125504 | -10394 | 24 |

## MODE at_half_time (act only within 5 s of the half)
| model | top % | trades acted | gain total $ (Asia / London) | positive weeks of 12 | income change % | worst day (engine -97446) | worst week (engine -132925) | largest loss (engine -10394) | days below half (engine 17 of 43) |
|---|---|---|---|---|---|---|---|---|---|
| mix_avg_all | 5 | 374 | +31549 (+21783 / +9766) | 9 | +11.82 | -100184 | -115228 | -10394 | 20 |
| logistic | 5 | 527 | +17778 (+21457 / -3679) | 8 | +6.66 | -101224 | -120783 | -10394 | 22 |
| knn | 5 | 267 | +11922 (+21806 / -9884) | 6 | +4.47 | -96098 | -121875 | -10394 | 18 |
| elastic_net | 5 | 445 | +3963 (+24547 / -20584) | 8 | +1.48 | -101754 | -122916 | -10394 | 21 |
| mix_avg_gbm | 5 | 257 | +3026 (-4419 / +7445) | 8 | +1.13 | -92412 | -122513 | -10394 | 18 |
| extra_trees | 5 | 416 | +801 (+3440 / -2639) | 8 | +0.30 | -96044 | -121643 | -10394 | 21 |
| random_forest | 5 | 425 | -3637 (-14764 / +11127) | 8 | -1.36 | -94658 | -130887 | -10394 | 23 |
| catboost | 5 | 270 | -5734 (-9916 / +4183) | 8 | -2.15 | -94262 | -127381 | -10394 | 19 |
| hazard_lgb | 5 | 34 | -10438 (-9133 / -1305) | 5 | -3.91 | -100366 | -131408 | -10394 | 16 |
| lightgbm | 5 | 333 | -24522 (-17970 / -6552) | 7 | -9.19 | -92422 | -127791 | -10394 | 20 |
| xgboost | 5 | 326 | -40535 (-27809 / -12726) | 5 | -15.19 | -93582 | -127501 | -10394 | 19 |
| mlp | 5 | 211 | -55061 (-49175 / -5885) | 5 | -20.63 | -98796 | -131665 | -10394 | 21 |
| knn | 10 | 422 | +37706 (+39028 / -1322) | 8 | +14.13 | -94762 | -121409 | -10394 | 21 |
| extra_trees | 10 | 561 | +34149 (+31787 / +2362) | 9 | +12.79 | -96398 | -113238 | -10394 | 24 |
| mix_avg_gbm | 10 | 512 | +23672 (+14979 / +8693) | 9 | +8.87 | -97940 | -117777 | -10394 | 23 |
| lightgbm | 10 | 530 | +18792 (+13149 / +5642) | 9 | +7.04 | -89044 | -118223 | -10394 | 22 |
| mix_avg_all | 10 | 549 | +9710 (+3328 / +6382) | 6 | +3.64 | -96634 | -109098 | -10394 | 21 |
| elastic_net | 10 | 558 | +5425 (+3231 / +2194) | 9 | +2.03 | -100164 | -115425 | -10394 | 21 |
| xgboost | 10 | 526 | +4331 (+10192 / -5862) | 9 | +1.62 | -93634 | -124253 | -10394 | 22 |
| logistic | 10 | 612 | +4115 (+9813 / -5698) | 8 | +1.54 | -100924 | -118431 | -10394 | 22 |
| random_forest | 10 | 569 | +1375 (+13736 / -12360) | 9 | +0.52 | -94948 | -126037 | -10394 | 23 |
| mlp | 10 | 393 | -7053 (-6486 / -568) | 8 | -2.64 | -94598 | -127174 | -10394 | 19 |
| catboost | 10 | 475 | -9576 (-5415 / -4160) | 8 | -3.59 | -94232 | -127898 | -10394 | 22 |
| hazard_lgb | 10 | 52 | -23374 (-21049 / -2325) | 3 | -8.76 | -96378 | -132036 | -10394 | 16 |
| extra_trees | 20 | 648 | +26100 (+29281 / -3181) | 8 | +9.78 | -96938 | -106932 | -10394 | 23 |
| mlp | 20 | 555 | +19992 (+26779 / -6787) | 9 | +7.49 | -93294 | -124858 | -10394 | 21 |
| knn | 20 | 603 | +14468 (+16041 / -1573) | 8 | +5.42 | -93552 | -119286 | -10394 | 22 |
| elastic_net | 20 | 658 | +12398 (+14556 / -2158) | 8 | +4.64 | -96634 | -108882 | -10394 | 24 |
| xgboost | 20 | 633 | +12350 (+15426 / -3076) | 8 | +4.63 | -95890 | -117648 | -10394 | 23 |
| random_forest | 20 | 654 | +10294 (+18080 / -7786) | 8 | +3.86 | -96670 | -112488 | -10394 | 23 |
| logistic | 20 | 658 | +9352 (+11510 / -2158) | 8 | +3.50 | -96634 | -110938 | -10394 | 24 |
| catboost | 20 | 620 | +1987 (+8228 / -6241) | 8 | +0.74 | -97887 | -118886 | -10394 | 23 |
| lightgbm | 20 | 635 | +1039 (+3682 / -2643) | 8 | +0.39 | -93774 | -122241 | -10394 | 23 |
| mix_avg_gbm | 20 | 657 | -3179 (+5550 / -8729) | 7 | -1.19 | -96634 | -115984 | -10394 | 23 |
| mix_avg_all | 20 | 652 | -9248 (-2650 / -6598) | 8 | -3.46 | -96634 | -123417 | -10394 | 24 |
| hazard_lgb | 20 | 96 | -26634 (-26925 / +291) | 6 | -9.98 | -96132 | -128206 | -10394 | 18 |

## ROW-LEVEL AUC of the take-now score on the runner rows (mean over the 12 weeks; flattered by hindsight labels): mix_avg_gbm 0.942; xgboost 0.941; catboost 0.938; random_forest 0.936; lightgbm 0.933; mix_avg_all 0.930; extra_trees 0.922; logistic 0.904; elastic_net 0.901; mlp 0.888; knn 0.817; hazard_lgb 0.523