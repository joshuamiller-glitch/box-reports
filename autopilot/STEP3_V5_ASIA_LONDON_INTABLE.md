# EX-LON STEP 3 v5 (IN-TABLE TRADES ONLY): LEAVE-ONE-DAY-OUT POLICY SIMULATION on EXGATE_LIVEWEEK_LABELS_<day>_v5 (rows fill to LIVE exit, Asia + London, 70 trades, 96912 rows)

### Asia: BOOK POLICY (half of the lots booked at the next print less one tick on the first model signal above the training-day threshold; rest keeps the live exit) | gain over live in dollars, 5 days, per fold day 07 / 08 / 09 / 10 / 11 and total | four numbers (worst day / largest loss / share of days below half the day peak / trades that were +50% of target and ended at a full stop) | income
| model | 07 | 08 | 09 | 10 | 11 | total gain | worst day | largest loss | days below half | +50%->full stop | income | trades booked |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| live manager (hold to live exit) | 0 | 0 | 0 | 0 | 0 | 0 | +7644 | -15641 | 60% | 2/22 | +68183 | 0 |
| time_only | +0 | +0 | +0 | +0 | +0 | +0 | +7644 | -15641 | 60% | 2/22 | +68183 | 0 |
| logistic | -21421 | +0 | +8629 | +0 | -214 | -13006 | -1592 | -15641 | 60% | 2/22 | +55177 | 22 |
| lightgbm | -13044 | -2055 | +1182 | -11671 | +2073 | -23515 | +5230 | -15641 | 60% | 0/22 | +44668 | 15 |
| xgboost | -14604 | +5070 | +1069 | -2401 | +0 | -10866 | +5225 | -15641 | 60% | 0/22 | +57317 | 12 |
| lightgbm_nq_only | -12721 | +0 | +0 | +0 | +356 | -12365 | +7108 | -15641 | 60% | 2/22 | +55818 | 4 |

### Asia: BOOK POLICY (all of the lots booked at the next print less one tick on the first model signal above the training-day threshold; rest keeps the live exit) | gain over live in dollars, 5 days, per fold day 07 / 08 / 09 / 10 / 11 and total | four numbers (worst day / largest loss / share of days below half the day peak / trades that were +50% of target and ended at a full stop) | income
| model | 07 | 08 | 09 | 10 | 11 | total gain | worst day | largest loss | days below half | +50%->full stop | income | trades booked |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| live manager (hold to live exit) | 0 | 0 | 0 | 0 | 0 | 0 | +7644 | -15641 | 60% | 2/22 | +68183 | 0 |
| time_only | +0 | +0 | +0 | +0 | +0 | +0 | +7644 | -15641 | 60% | 2/22 | +68183 | 0 |
| logistic | -42842 | +0 | +17259 | +0 | +3696 | -21888 | -23013 | -15641 | 50% | 2/22 | +46295 | 22 |
| lightgbm | -26087 | -4110 | +2363 | -23342 | +4665 | -46512 | -6441 | -15641 | 50% | 0/22 | +21671 | 15 |
| xgboost | -29207 | +10140 | +2138 | -4802 | +0 | -21732 | -9378 | -15641 | 50% | 0/22 | +46451 | 12 |
| lightgbm_nq_only | -25443 | +0 | +0 | +0 | +802 | -24641 | -5614 | -15641 | 60% | 2/22 | +43542 | 4 |

### London: BOOK POLICY (half of the lots booked at the next print less one tick on the first model signal above the training-day threshold; rest keeps the live exit) | gain over live in dollars, 5 days, per fold day 07 / 08 / 09 / 10 / 11 and total | four numbers (worst day / largest loss / share of days below half the day peak / trades that were +50% of target and ended at a full stop) | income
| model | 07 | 08 | 09 | 10 | 11 | total gain | worst day | largest loss | days below half | +50%->full stop | income | trades booked |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| live manager (hold to live exit) | 0 | 0 | 0 | 0 | 0 | 0 | -4859 | -9226 | 33% | 1/12 | +21955 | 0 |
| time_only | +0 | +0 | +0 | +0 | +0 | +0 | -4859 | -9226 | 33% | 1/12 | +21955 | 0 |
| logistic | +0 | +0 | +0 | +0 | +5228 | +5228 | -4859 | -4929 | 33% | 1/12 | +27183 | 11 |
| lightgbm | +0 | +0 | +2822 | -1615 | +0 | +1207 | -2037 | -9226 | 33% | 0/12 | +23162 | 3 |
| xgboost | +0 | +0 | +3032 | -1445 | +0 | +1587 | -1827 | -9226 | 33% | 0/12 | +23542 | 3 |
| lightgbm_nq_only | +0 | +0 | +0 | +0 | +9 | +9 | -4859 | -9226 | 33% | 1/12 | +21964 | 2 |

### London: BOOK POLICY (all of the lots booked at the next print less one tick on the first model signal above the training-day threshold; rest keeps the live exit) | gain over live in dollars, 5 days, per fold day 07 / 08 / 09 / 10 / 11 and total | four numbers (worst day / largest loss / share of days below half the day peak / trades that were +50% of target and ended at a full stop) | income
| model | 07 | 08 | 09 | 10 | 11 | total gain | worst day | largest loss | days below half | +50%->full stop | income | trades booked |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| live manager (hold to live exit) | 0 | 0 | 0 | 0 | 0 | 0 | -4859 | -9226 | 33% | 1/12 | +21955 | 0 |
| time_only | +0 | +0 | +0 | +0 | +0 | +0 | -4859 | -9226 | 33% | 1/12 | +21955 | 0 |
| logistic | +0 | +0 | +0 | +0 | +9385 | +9385 | -4859 | -4929 | 33% | 1/12 | +31340 | 11 |
| lightgbm | +0 | +0 | +5644 | -3975 | +0 | +1670 | -3343 | -9226 | 25% | 0/12 | +23625 | 3 |
| xgboost | +0 | +0 | +6064 | -3465 | +0 | +2600 | -2833 | -9226 | 25% | 0/12 | +24555 | 3 |
| lightgbm_nq_only | +0 | +0 | +0 | +0 | +26 | +26 | -4859 | -9226 | 33% | 1/12 | +21981 | 2 |

### PER BOOK, gain over live in dollars (half policy), 5 days, by model
| book | trades | time_only | logistic | lightgbm | xgboost | lightgbm_nq_only |
|---|---|---|---|---|---|---|
| AS-FADE | 13 | +0 | +2967 | +0 | +0 | +0 |
| AS-PNF | 5 | +0 | -2327 | +0 | +0 | +0 |
| AS-RSI | 1 | +0 | -3553 | +0 | +0 | +0 |
| KO-FADE | 5 | +0 | +1005 | -5880 | +0 | +0 |
| KO-FIB | 20 | +0 | -11098 | -17440 | -10543 | -12365 |
| KO-RVWB | 6 | +0 | +0 | +0 | +0 | +0 |
| KO-V3B16 | 2 | +0 | +0 | -195 | -323 | +0 |
| LO-CRUDE | 8 | +0 | +6297 | +0 | +0 | +0 |
| LO-IMB | 4 | +0 | -1070 | +0 | +0 | +9 |
| kolnb09 | 6 | +0 | +0 | +1207 | +1587 | +0 |

THRESHOLD (top-q share of in-profit seconds, chosen on the training days by out-of-fold policy dollars) per model, fold: [["time_only", "half", "2026-12-07", 0.03, 0.4166], ["time_only", "half", "2026-12-08", 0.03, 0.4548], ["time_only", "half", "2026-12-09", 0.005, 0.5626], ["time_only", "half", "2026-12-10", 0.03, 0.4481], ["time_only", "half", "2026-12-11", 0.002, 0.6824], ["time_only", "all", "2026-12-07", 0.03, 0.4166], ["time_only", "all", "2026-12-08", 0.03, 0.4548], ["time_only", "all", "2026-12-09", 0.005, 0.5626], ["time_only", "all", "2026-12-10", 0.03, 0.4481], ["time_only", "all", "2026-12-11", 0.002, 0.6824], ["logistic", "half", "2026-12-07", 0.01, 0.9947], ["logistic", "half", "2026-12-08", 0.0005, 0.9995], ["logistic", "half", "2026-12-09", 0.005, 0.9993], ["logistic", "half", "2026-12-10", 0.005, 0.9998], ["logistic", "half", "2026-12-11", 0.005, 0.9946], ["logistic", "all", "2026-12-07", 0.01, 0.9947], ["logistic", "all", "2026-12-08", 0.0005, 0.9995], ["logistic", "all", "2026-12-09", 0.005, 0.9993], ["logistic", "all", "2026-12-10", 0.005, 0.9998], ["logistic", "all", "2026-12-11", 0.005, 0.9946], ["lightgbm", "half", "2026-12-07", 0.002, 0.4811], ["lightgbm", "half", "2026-12-08", 0.0005, 0.5371], ["lightgbm", "half", "2026-12-09", 0.002, 0.5016], ["lightgbm", "half", "2026-12-10", 0.002, 0.4396], ["lightgbm", "half", "2026-12-11", 0.002, 0.701], ["lightgbm", "all", "2026-12-07", 0.002, 0.4811], ["lightgbm", "all", "2026-12-08", 0.0005, 0.5371], ["lightgbm", "all", "2026-12-09", 0.002, 0.5016], ["lightgbm", "all", "2026-12-10", 0.002, 0.4396], ["lightgbm", "all", "2026-12-