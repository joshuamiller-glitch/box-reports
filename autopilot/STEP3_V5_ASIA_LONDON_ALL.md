# EX-LON STEP 3 v5 (ALL TRADES incl. 72 outside-table): LEAVE-ONE-DAY-OUT POLICY SIMULATION on EXGATE_LIVEWEEK_LABELS_<day>_v5 (rows fill to LIVE exit, Asia + London, 114 trades, 207268 rows)

### Asia: BOOK POLICY (half of the lots booked at the next print less one tick on the first model signal above the training-day threshold; rest keeps the live exit) | gain over live in dollars, 5 days, per fold day 07 / 08 / 09 / 10 / 11 and total | four numbers (worst day / largest loss / share of days below half the day peak / trades that were +50% of target and ended at a full stop) | income
| model | 07 | 08 | 09 | 10 | 11 | total gain | worst day | largest loss | days below half | +50%->full stop | income | trades booked |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| live manager (hold to live exit) | 0 | 0 | 0 | 0 | 0 | 0 | -1773 | -15641 | 75% | 3/28 | +37564 | 0 |
| time_only | +0 | +0 | -1902 | +0 | -1596 | -3498 | -1773 | -15641 | 75% | 3/28 | +34066 | 38 |
| logistic | -269 | -6599 | +0 | -8261 | +2172 | -12957 | -8372 | -15641 | 75% | 0/28 | +24607 | 45 |
| lightgbm | -21221 | -3764 | -2778 | -11191 | +3646 | -35308 | -15636 | -15641 | 50% | 1/28 | +2256 | 43 |
| xgboost | +13495 | -5994 | -2795 | -12351 | +0 | -7645 | -7767 | -15641 | 75% | 1/28 | +29919 | 22 |
| lightgbm_nq_only | -15095 | -8413 | -2681 | -15681 | -5728 | -47598 | -10186 | -15641 | 75% | 2/28 | -10034 | 46 |

### Asia: BOOK POLICY (all of the lots booked at the next print less one tick on the first model signal above the training-day threshold; rest keeps the live exit) | gain over live in dollars, 5 days, per fold day 07 / 08 / 09 / 10 / 11 and total | four numbers (worst day / largest loss / share of days below half the day peak / trades that were +50% of target and ended at a full stop) | income
| model | 07 | 08 | 09 | 10 | 11 | total gain | worst day | largest loss | days below half | +50%->full stop | income | trades booked |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| live manager (hold to live exit) | 0 | 0 | 0 | 0 | 0 | 0 | -1773 | -15641 | 75% | 3/28 | +37564 | 0 |
| time_only | +0 | +0 | -3803 | +0 | -1266 | -5070 | -1773 | -15641 | 50% | 3/28 | +32494 | 38 |
| logistic | -538 | -13197 | +0 | -16522 | +7502 | -22755 | -14970 | -15641 | 40% | 0/28 | +14809 | 45 |
| lightgbm | -42443 | -7527 | -5555 | -22383 | +9260 | -68648 | -36858 | -15641 | 60% | 1/28 | -31084 | 43 |
| xgboost | +26990 | -11987 | -5590 | -24703 | +0 | -15291 | -13760 | -15641 | 60% | 1/28 | +22273 | 22 |
| lightgbm_nq_only | -30189 | -16827 | -5362 | -31363 | -8712 | -92453 | -24604 | -15641 | 100% | 1/28 | -54889 | 46 |

### London: BOOK POLICY (half of the lots booked at the next print less one tick on the first model signal above the training-day threshold; rest keeps the live exit) | gain over live in dollars, 5 days, per fold day 07 / 08 / 09 / 10 / 11 and total | four numbers (worst day / largest loss / share of days below half the day peak / trades that were +50% of target and ended at a full stop) | income
| model | 07 | 08 | 09 | 10 | 11 | total gain | worst day | largest loss | days below half | +50%->full stop | income | trades booked |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| live manager (hold to live exit) | 0 | 0 | 0 | 0 | 0 | 0 | -33174 | -20279 | 67% | 6/23 | -61180 | 0 |
| time_only | +0 | +0 | +9465 | +0 | -8357 | +1108 | -33174 | -20279 | 67% | 5/23 | -60072 | 21 |
| logistic | +6683 | +8592 | +2200 | -385 | +7140 | +24230 | -33559 | -20279 | 67% | 3/23 | -36950 | 20 |
| lightgbm | -3360 | +8477 | +6337 | +15538 | -7545 | +19447 | -21227 | -19469 | 67% | 1/23 | -41733 | 24 |
| xgboost | +8953 | +8172 | +5125 | +14148 | +0 | +36397 | -19026 | -9679 | 67% | 2/23 | -24783 | 23 |
| lightgbm_nq_only | -2915 | +4514 | +13535 | +15213 | +7081 | +37429 | -20782 | -19469 | 67% | 2/23 | -23751 | 28 |

### London: BOOK POLICY (all of the lots booked at the next print less one tick on the first model signal above the training-day threshold; rest keeps the live exit) | gain over live in dollars, 5 days, per fold day 07 / 08 / 09 / 10 / 11 and total | four numbers (worst day / largest loss / share of days below half the day peak / trades that were +50% of target and ended at a full stop) | income
| model | 07 | 08 | 09 | 10 | 11 | total gain | worst day | largest loss | days below half | +50%->full stop | income | trades booked |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| live manager (hold to live exit) | 0 | 0 | 0 | 0 | 0 | 0 | -33174 | -20279 | 67% | 6/23 | -61180 | 0 |
| time_only | +0 | +0 | +18930 | +0 | -18939 | -10 | -33174 | -20279 | 50% | 4/23 | -61190 | 21 |
| logistic | +13365 | +17183 | +4401 | -1155 | +13836 | +47631 | -34329 | -20279 | 33% | 3/23 | -13549 | 20 |
| lightgbm | -6720 | +16953 | +12674 | +30671 | -15966 | +37613 | -24587 | -19469 | 50% | 0/23 | -23567 | 24 |
| xgboost | +17906 | +16343 | +10250 | +27976 | +0 | +72475 | -5867 | -9226 | 60% | 1/23 | +11295 | 23 |
| lightgbm_nq_only | -5829 | +9029 | +27070 | +29916 | +13232 | +73418 | -23696 | -19469 | 33% | 1/23 | +12238 | 28 |

### PER BOOK, gain over live in dollars (half policy), 5 days, by model
| book | trades | time_only | logistic | lightgbm | xgboost | lightgbm_nq_only |
|---|---|---|---|---|---|---|
| AS-FADE | 13 | +2977 | +2140 | +1285 | +0 | +3133 |
| AS-PNF | 5 | -3787 | +1745 | -2736 | +0 | -1162 |
| AS-RSI | 1 | -5128 | -448 | -5128 | +0 | -4498 |
| KO-FADE | 5 | +895 | -6798 | -6463 | -8018 | -8260 |
| KO-FIB | 20 | -13145 | -14565 | -34754 | -2469 | -37148 |
| KO-LNG03 | 6 | +4419 | +2807 | +3059 | +4684 | +5629 |
| KO-RVWB | 6 | +12021 | -879 | +16325 | +0 | +1053 |
| KO-V3B16 | 2 | -53 | -1823 | -1230 | -1568 | -750 |
| KO-V3C18 | 7 | -3485 | +4675 | -1565 | +2950 | -2500 |
| KO-VW10 | 8 | +1197 | +2994 | -1041 | +1459 | +2534 |
| KO-VW15 | 2 | +5010 | +0 | +0 | +0 | +0 |
| LO-CRUDE | 8 | -7923 | +7583 | -6668 | +0 | +8011 |
| LO-IMB | 4 | -434 | -443 | -876 | +0 | -930 |
| kolna03 | 3 | -1080 | +9998 | +13200 | +20778 | +11080 |
| kolnb04 | 2 | -2100 | +4920 | +2580 | +3510 | -2110 |
| kolnb07 | 7 | +4451 | -2349 | -54 | +291 | +6201 |
| kolnb09 | 6 | +2502 | -3185 | -1603 | -4341 | +1102 |
| kolnc08 | 2 | +0 | +1225 | +6737 | +7037 | +7607 |
| kolnh07 | 7 | +1273 | +3675 | +3073 | +4438 | +838 |

THRESHOLD (top-q share of in-profit seconds, chosen on the training days by out-of-fold policy dollars) per model, fold: [["time_only", "half", "2026-12-07", 0.01, 0.4919], ["time_only", "half", "2026-12-08", 0.0005, 0.508], ["time_only", "half", "2026-12-09", 0.03, 0.3831], ["time_only", "half", "2026-12-10", 0.01, 0.4691], ["time_only", "half", "2026-12-11", 0.1, 0.234], ["time_only", "all", "2026-12-07", 0.01, 0.4919], ["time_only", "all", "2026-12-08", 0.0005, 0.508], ["time_only", "all", "2026-12-09", 0.03, 0.3831], ["time_only", "all", "2026-12-10", 0.01, 0.4691], ["time_only", "all", "2026-12-11", 0.1, 0.234], ["logistic", "half", "2026-12-07", 0.01, 0.9858], ["logistic", "half", "2026-12-08", 0.1, 0.7836], ["logistic", "half", "2026-12-09", 0.002, 0.9973], ["logistic", "half", "2026-12-10", 0.01, 0.9843], ["logistic", "half", "2026-12-11", 0.01, 0.9885], ["logistic", "all", "2026-12-07", 0.01, 0.9858], ["logistic", "all", "2026-12-08", 0.1, 0.7836], ["logistic", "all", "2026-12-09", 0.002, 0.9973], ["logistic", "all", "2026-12-10", 0.01, 0.9843], ["logistic", "all", "2026-12-11", 0.01, 0.9885], ["lightgbm", "half", "2026-12-07", 0.002, 0.7673], ["lightgbm", "half", "2026-12-08", 0.01, 0.4233], ["lightgbm", "half", "2026-12-09", 0.002, 0.729], ["lightgbm", "half", "2026-12-10", 0.01, 0.4532], ["lightgbm", "half", "2026-12-11", 0.01, 0.5115], ["lightgbm", "all", "2026-12-07", 0.002, 0.7673], ["lightgbm", "all", "2026-12-08", 0.01, 0.4233], ["lightgbm", "all", "2026-12-09", 0.002, 0.729], ["lightgbm", "all", "2026-12-10", 0.01, 0.4532], ["lightgbm", "all", "2026-12-11", 0.01, 0.5115], ["xg