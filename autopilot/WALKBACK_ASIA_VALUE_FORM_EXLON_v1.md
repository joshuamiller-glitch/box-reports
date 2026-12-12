# WALKBACK ASIA VALUE-FORM + ROLLING SUMMARY (EX-LON, v1, chain level, 12 Dec 2026)

ASIA labels: EX-GATE v7_AS, 54 weeks, 3,757 trades, perfect gap 10.28M over 12 months (about 1.9k a week per 1 % captured).

CAPTURE FIRST. Rolling = train on the months before, run on month M unseen (Jan-Dec 2026, 12 cells); medians of monthly capture; dollars = 12-month sum versus the engine at the Sunday cap lots (chain level: about 0.2-0.7 of exact).

## A. Hazard-form (cut60 / run60) month-by-month unseen

|                                               |   capture_median |   dollars_vs_engine |   worst_day_min |   largest_loss_min |   days_below_half |   plus50_to_stop |   acts_per_week |
|:----------------------------------------------|-----------------:|--------------------:|----------------:|-------------------:|------------------:|-----------------:|----------------:|
| ('cut60', 'HAZARD', 6, 'CUT_ALL', 0.05)       |           -0.001 |              -43834 |          -44280 |             -13638 |                84 |                0 |           5.225 |
| ('cut60', 'HAZARD', 6, 'CUT_PART', 0.1)       |           -0.007 |              -59472 |          -44280 |             -10063 |                84 |                0 |           9.475 |
| ('cut60', 'HAZARD', 12, 'CUT_ALL', 0.05)      |           -0     |              -36527 |          -44280 |             -13638 |                83 |                0 |           5.453 |
| ('cut60', 'HAZARD', 12, 'CUT_PART', 0.1)      |           -0.002 |              -38194 |          -44280 |             -10063 |                84 |                0 |          10.016 |
| ('cut60', 'LGBM', 6, 'CUT_ALL', 0.05)         |           -0.005 |              -27616 |          -46410 |             -10063 |                84 |                0 |           2.632 |
| ('cut60', 'LGBM', 6, 'CUT_PART', 0.1)         |           -0.002 |              -19636 |          -46610 |             -10063 |                86 |                0 |           4.984 |
| ('cut60', 'LGBM', 12, 'CUT_ALL', 0.05)        |           -0.005 |              -15319 |          -46410 |             -10063 |                86 |                0 |           2.641 |
| ('cut60', 'LGBM', 12, 'CUT_PART', 0.1)        |           -0.006 |              -30213 |          -46610 |             -10063 |                86 |                0 |           5.3   |
| ('run60', 'HAZARD', 6, 'STOP_TO_ENTRY', 0.1)  |            0     |                1457 |          -46809 |             -10063 |                84 |                0 |           0.224 |
| ('run60', 'HAZARD', 6, 'TAKE_REST', 0.05)     |           -0     |              -11273 |          -46809 |             -10063 |                85 |                0 |           2.546 |
| ('run60', 'HAZARD', 12, 'STOP_TO_ENTRY', 0.1) |            0     |                 872 |          -46809 |             -10063 |                84 |                0 |           0.207 |
| ('run60', 'HAZARD', 12, 'TAKE_REST', 0.05)    |           -0.001 |              -15958 |          -46809 |             -10063 |                85 |                0 |           2.59  |
| ('run60', 'LGBM', 6, 'STOP_TO_ENTRY', 0.1)    |            0     |                 605 |          -46809 |             -10063 |                84 |                0 |           0.042 |
| ('run60', 'LGBM', 6, 'TAKE_REST', 0.05)       |            0.001 |                6010 |          -46809 |             -10063 |                85 |                0 |           1.361 |
| ('run60', 'LGBM', 12, 'STOP_TO_ENTRY', 0.1)   |            0     |                1030 |          -46809 |             -10063 |                84 |                0 |           0.042 |
| ('run60', 'LGBM', 12, 'TAKE_REST', 0.05)      |            0.001 |                 277 |          -46809 |             -10063 |                84 |                0 |           1.295 |

## B. Value-form (LightGBM regressor of the engine remaining result; cut / take when expected rest is below now) unseen

|                                       |   capture_median |   dollars_vs_engine |   worst_day_min |   largest_loss_min |   days_below_half |   plus50_to_stop |   acts_per_week |
|:--------------------------------------|-----------------:|--------------------:|----------------:|-------------------:|------------------:|-----------------:|----------------:|
| ('val_cut', 6, 'CUT_ALL', 0.05)       |           -0.007 |              -54220 |          -44280 |             -10063 |                85 |                0 |           3.53  |
| ('val_cut', 6, 'CUT_ALL', 0.1)        |           -0.013 |             -164225 |          -42879 |             -10063 |                89 |                0 |           6.384 |
| ('val_cut', 6, 'CUT_PART', 0.1)       |           -0.006 |              -79722 |          -44843 |             -10063 |                85 |                0 |           6.384 |
| ('val_cut', 6, 'CUT_PART', 0.2)       |           -0.015 |             -135838 |          -44663 |             -10063 |                86 |                0 |          12.831 |
| ('val_cut', 12, 'CUT_ALL', 0.05)      |           -0.01  |              -64049 |          -44280 |             -10063 |                88 |                0 |           3.739 |
| ('val_cut', 12, 'CUT_ALL', 0.1)       |           -0.01  |             -153761 |          -45280 |             -10063 |                90 |                0 |           6.755 |
| ('val_cut', 12, 'CUT_PART', 0.1)      |           -0.005 |              -74844 |          -44843 |             -10063 |                86 |                0 |           6.755 |
| ('val_cut', 12, 'CUT_PART', 0.2)      |           -0.014 |              -88126 |          -44663 |             -10063 |                87 |                0 |          12.793 |
| ('val_run', 6, 'STOP_TO_ENTRY', 0.1)  |            0     |                   0 |          -46809 |             -10063 |                84 |                0 |           0     |
| ('val_run', 6, 'TAKE_REST', 0.05)     |            0     |              -38650 |          -46809 |             -10063 |                84 |                0 |           1.134 |
| ('val_run', 6, 'TAKE_REST', 0.1)      |           -0.004 |              -53972 |          -46809 |             -10063 |                84 |                0 |           2.613 |
| ('val_run', 12, 'STOP_TO_ENTRY', 0.1) |            0     |                   0 |          -46809 |             -10063 |                84 |                0 |           0     |
| ('val_run', 12, 'TAKE_REST', 0.05)    |            0     |              -34481 |          -46809 |             -10063 |                83 |                0 |           1.179 |
| ('val_run', 12, 'TAKE_REST', 0.1)     |           -0.004 |              -51301 |          -46809 |             -10063 |                85 |                0 |           2.605 |

Leaky comparison (fit and run on the same month): target   action         dial_q; val_cut  CUT_ALL        0.05      0.088;                         0.10      0.131;          CUT_PART       0.10      0.063;                         0.20      0.096; val_run  STOP_TO_ENTRY  0.10      0.001;          TAKE_REST      0.05      0.010;                         0.10      0.019

## C. Ceiling (fit and score on the same rows): capture by q

|                                            |    0.02 |    0.05 |     0.1 |     0.2 |     0.4 |
|:-------------------------------------------|--------:|--------:|--------:|--------:|--------:|
| ('cut60', 'insample_all', 'CUT_ALL')       | -0.0017 | -0.0055 |  0.001  |  0.0022 | -0.0056 |
| ('cut60', 'insample_all', 'CUT_PART')      | -0.0009 | -0.0029 |  0.0004 |  0.001  | -0.0027 |
| ('cut60', 'same_month', 'CUT_ALL')         |  0.0004 |  0.0084 |  0.0252 |  0.0825 |  0.1805 |
| ('cut60', 'same_month', 'CUT_PART')        |  0.0002 |  0.004  |  0.0118 |  0.0396 |  0.0849 |
| ('run60', 'insample_all', 'STOP_TO_ENTRY') |  0      |  0.0001 |  0.0001 |  0.0001 | -0      |
| ('run60', 'insample_all', 'TAKE_REST')     | -0.0004 | -0.0014 | -0.0044 | -0.0053 | -0.0071 |
| ('run60', 'same_month', 'STOP_TO_ENTRY')   |  0      |  0.0002 |  0.0004 |  0.0007 |  0.0001 |
| ('run60', 'same_month', 'TAKE_REST')       | -0.0018 | -0.0015 | -0.0035 | -0.0057 | -0.0074 |

## D. Where the (in-sample / same-month) signal sits, q = 10 %: decision-time bucket

|                                                 |   insample_all |   same_month |
|:------------------------------------------------|---------------:|-------------:|
| ('cut60', 'CUT_ALL', '60-300')                  |        -0.0004 |       0.003  |
| ('cut60', 'CUT_ALL', '>=300')                   |        -0.0003 |       0.0219 |
| ('cut60', 'CUT_ALL', 't<60')                    |         0.0012 |      -0.0001 |
| ('cut60', 'CUT_PART', '60-300')                 |        -0.0003 |       0.0013 |
| ('cut60', 'CUT_PART', '>=300')                  |        -0.0002 |       0.0104 |
| ('cut60', 'CUT_PART', 't<60')                   |         0.0006 |      -0.0001 |
| ('run60', 'STOP_TO_ENTRY', '0-300s_after_half') |         0.0001 |       0.0003 |
| ('run60', 'STOP_TO_ENTRY', '>300s_after_half')  |         0      |       0.0001 |
| ('run60', 'TAKE_REST', '0-300s_after_half')     |        -0.0035 |      -0.0042 |
| ('run60', 'TAKE_REST', '>300s_after_half')      |        -0.0007 |       0.0007 |

## E. By book, q = 10 %

|                                        |   insample_all |   same_month |
|:---------------------------------------|---------------:|-------------:|
| ('cut60', 'CUT_ALL', 'AS-FADE')        |         0.0013 |       0.0204 |
| ('cut60', 'CUT_ALL', 'AS-PNF')         |         0.0011 |       0.0225 |
| ('cut60', 'CUT_ALL', 'AS-RSI')         |        -0.0295 |       0.01   |
| ('cut60', 'CUT_ALL', 'KO-FADE')        |         0.0125 |       0.0268 |
| ('cut60', 'CUT_ALL', 'KO-FIB')         |         0.0034 |       0.0436 |
| ('cut60', 'CUT_ALL', 'KO-RVWB')        |         0.0001 |       0.011  |
| ('cut60', 'CUT_ALL', 'KO-V3B16')       |         0.0081 |       0.0523 |
| ('cut60', 'CUT_PART', 'AS-FADE')       |         0.0004 |       0.0068 |
| ('cut60', 'CUT_PART', 'AS-PNF')        |         0.0006 |       0.011  |
| ('cut60', 'CUT_PART', 'AS-RSI')        |        -0.0147 |       0.005  |
| ('cut60', 'CUT_PART', 'KO-FADE')       |         0.0054 |       0.0105 |
| ('cut60', 'CUT_PART', 'KO-FIB')        |         0.0017 |       0.0218 |
| ('cut60', 'CUT_PART', 'KO-RVWB')       |         0      |       0.0055 |
| ('cut60', 'CUT_PART', 'KO-V3B16')      |         0.004  |       0.0261 |
| ('run60', 'STOP_TO_ENTRY', 'AS-FADE')  |         0.0006 |       0.0022 |
| ('run60', 'STOP_TO_ENTRY', 'AS-PNF')   |         0      |       0.0003 |
| ('run60', 'STOP_TO_ENTRY', 'AS-RSI')   |         0      |       0      |
| ('run60', 'STOP_TO_ENTRY', 'KO-FADE')  |         0      |       0      |
| ('run60', 'STOP_TO_ENTRY', 'KO-FIB')   |         0      |       0      |
| ('run60', 'STOP_TO_ENTRY', 'KO-RVWB')  |         0      |       0      |
| ('run60', 'STOP_TO_ENTRY', 'KO-V3B16') |         0      |       0      |
| ('run60', 'TAKE_REST', 'AS-FADE')      |         0.003  |      -0.005  |
| ('run60', 'TAKE_REST', 'AS-PNF')       |        -0.0131 |      -0.0031 |
| ('run60', 'TAKE_REST', 'AS-RSI')       |        -0.0035 |      -0.0034 |
| ('run60', 'TAKE_REST', 'KO-FADE')      |        -0.0026 |       0.0068 |
| ('run60', 'TAKE_REST', 'KO-FIB')       |        -0.0015 |      -0.0032 |
| ('run60', 'TAKE_REST', 'KO-RVWB')      |        -0.0031 |      -0.0068 |
| ('run60', 'TAKE_REST', 'KO-V3B16')     |        -0.0021 |       0.001  |

## READING (Asia)
- Value-form M-CUT unseen: capture -0.5 % to -1.5 % (-75k to -165k): cutting on the expected-rest rule loses money on unseen months. Same-month leaky +6 % to +13 % = month memorisation.
- Value-form M-RUN unseen: take-the-rest -0.4 % (6- and 12-month), stop-to-entry 0.
- Asia BEST_OF_FOUND stays M-RUN take-the-rest hazard LightGBM 6-month +0.1 % (+6k).
