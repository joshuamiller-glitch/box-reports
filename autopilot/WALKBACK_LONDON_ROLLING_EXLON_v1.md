# WALKBACK LONDON ROLLING + CEILING (EX-LON, v1, chain level, 12 Dec 2026)

LONDON labels: EX-GATE v7_LO, 54 weeks, 1,507 trades (LO-BOND 722, LO-CRUDE 427, kolnb09 358), perfect-manager gap 2.32M over 12 months (about 0.45k a week per 1 % captured).

CAPTURE FIRST. Rolling = train on the months before, run on month M unseen (Jan-Dec 2026, 12 cells); medians of monthly capture; dollars = 12-month sum versus the engine at the Sunday cap lots (chain level: about 0.2-0.7 of exact).

## A. Hazard-form (cut60 / run60) month-by-month unseen

|                                               |   capture_median |   dollars_vs_engine |   worst_day_min |   largest_loss_min |   days_below_half |   plus50_to_stop |   acts_per_week |
|:----------------------------------------------|-----------------:|--------------------:|----------------:|-------------------:|------------------:|-----------------:|----------------:|
| ('cut60', 'HAZARD', 6, 'CUT_ALL', 0.05)       |           -0.006 |               -5679 |          -25812 |              -9899 |                85 |                0 |           2.051 |
| ('cut60', 'HAZARD', 6, 'CUT_PART', 0.1)       |           -0.002 |               -9447 |          -25812 |              -9899 |                86 |                0 |           3.698 |
| ('cut60', 'HAZARD', 12, 'CUT_ALL', 0.05)      |           -0.004 |               -9826 |          -25812 |              -9899 |                86 |                0 |           2.137 |
| ('cut60', 'HAZARD', 12, 'CUT_PART', 0.1)      |           -0.003 |              -11593 |          -25812 |              -9899 |                86 |                0 |           3.629 |
| ('cut60', 'LGBM', 6, 'CUT_ALL', 0.05)         |            0     |               -3474 |          -25812 |              -9899 |                88 |                0 |           0.771 |
| ('cut60', 'LGBM', 6, 'CUT_PART', 0.1)         |            0     |                3208 |          -25812 |              -9899 |                87 |                0 |           1.374 |
| ('cut60', 'LGBM', 12, 'CUT_ALL', 0.05)        |            0     |               -7214 |          -25812 |              -9899 |                89 |                0 |           0.808 |
| ('cut60', 'LGBM', 12, 'CUT_PART', 0.1)        |           -0     |               -1297 |          -25812 |              -9899 |                88 |                0 |           1.252 |
| ('run60', 'HAZARD', 6, 'STOP_TO_ENTRY', 0.1)  |            0     |                   0 |          -25812 |              -9899 |                89 |                0 |           0     |
| ('run60', 'HAZARD', 6, 'TAKE_REST', 0.05)     |           -0     |                2659 |          -25812 |              -9899 |                90 |                0 |           2.319 |
| ('run60', 'HAZARD', 12, 'STOP_TO_ENTRY', 0.1) |            0     |                   0 |          -25812 |              -9899 |                89 |                0 |           0     |
| ('run60', 'HAZARD', 12, 'TAKE_REST', 0.05)    |           -0     |                2109 |          -25812 |              -9899 |                90 |                0 |           2.228 |
| ('run60', 'LGBM', 6, 'STOP_TO_ENTRY', 0.1)    |            0     |                 -70 |          -25812 |              -9899 |                89 |                0 |           0.017 |
| ('run60', 'LGBM', 6, 'TAKE_REST', 0.05)       |           -0.001 |                -526 |          -25812 |              -9899 |                89 |                0 |           0.676 |
| ('run60', 'LGBM', 12, 'STOP_TO_ENTRY', 0.1)   |            0     |                   0 |          -25812 |              -9899 |                89 |                0 |           0     |
| ('run60', 'LGBM', 12, 'TAKE_REST', 0.05)      |           -0.001 |               -2491 |          -25812 |              -9899 |                89 |                0 |           0.433 |

## B. Value-form (LightGBM regressor of the engine remaining result; cut / take when expected rest is below now) unseen

|                                       |   capture_median |   dollars_vs_engine |   worst_day_min |   largest_loss_min |   days_below_half |   plus50_to_stop |   acts_per_week |
|:--------------------------------------|-----------------:|--------------------:|----------------:|-------------------:|------------------:|-----------------:|----------------:|
| ('val_cut', 6, 'CUT_ALL', 0.05)       |           -0.002 |              -14360 |          -24722 |              -9899 |                90 |                0 |           1.25  |
| ('val_cut', 6, 'CUT_ALL', 0.1)        |           -0.003 |              -19456 |          -23117 |              -9899 |                97 |                0 |           2.534 |
| ('val_cut', 6, 'CUT_PART', 0.1)       |           -0.001 |               -7289 |          -24912 |              -9899 |                89 |                0 |           2.534 |
| ('val_cut', 6, 'CUT_PART', 0.2)       |           -0.002 |               -8709 |          -24912 |              -9899 |                93 |                0 |           5.339 |
| ('val_cut', 12, 'CUT_ALL', 0.05)      |            0     |              -14217 |          -19032 |              -9899 |                88 |                0 |           1.196 |
| ('val_cut', 12, 'CUT_ALL', 0.1)       |            0     |              -25947 |          -17942 |              -9899 |                95 |                0 |           2.59  |
| ('val_cut', 12, 'CUT_PART', 0.1)      |            0     |               -8748 |          -22058 |              -9899 |                91 |                0 |           2.59  |
| ('val_cut', 12, 'CUT_PART', 0.2)      |            0.002 |              -16784 |          -22058 |              -9899 |                94 |                0 |           5.64  |
| ('val_run', 6, 'STOP_TO_ENTRY', 0.1)  |            0     |                8056 |          -25812 |              -9899 |                90 |                0 |           0.206 |
| ('val_run', 6, 'TAKE_REST', 0.05)     |            0     |                8189 |          -25812 |              -9899 |                90 |                0 |           0.825 |
| ('val_run', 6, 'TAKE_REST', 0.1)      |            0.006 |               18027 |          -25812 |              -9899 |                91 |                0 |           1.772 |
| ('val_run', 12, 'STOP_TO_ENTRY', 0.1) |            0     |                8001 |          -25812 |              -9899 |                89 |                0 |           0.204 |
| ('val_run', 12, 'TAKE_REST', 0.05)    |            0.004 |               11972 |          -25812 |              -9899 |                90 |                0 |           0.871 |
| ('val_run', 12, 'TAKE_REST', 0.1)     |            0.008 |               21383 |          -25812 |              -9899 |                91 |                0 |           2.112 |

Leaky comparison (fit and run on the same month): target   action         dial_q; val_cut  CUT_ALL        0.05      0.141;                         0.10      0.242;          CUT_PART       0.10      0.110;                         0.20      0.172; val_run  STOP_TO_ENTRY  0.10      0.022;          TAKE_REST      0.05      0.040;                         0.10      0.071

## C. Ceiling (fit and score on the same rows): capture by q

|                                            |    0.02 |    0.05 |     0.1 |     0.2 |     0.4 |
|:-------------------------------------------|--------:|--------:|--------:|--------:|--------:|
| ('cut60', 'insample_all', 'CUT_ALL')       |  0.0106 |  0.0171 |  0.0288 |  0.0509 |  0.0547 |
| ('cut60', 'insample_all', 'CUT_PART')      |  0.0049 |  0.0075 |  0.0129 |  0.0234 |  0.0258 |
| ('cut60', 'same_month', 'CUT_ALL')         |  0.0089 |  0.0206 |  0.04   |  0.0758 |  0.202  |
| ('cut60', 'same_month', 'CUT_PART')        |  0.0043 |  0.0096 |  0.0177 |  0.0337 |  0.0924 |
| ('run60', 'insample_all', 'STOP_TO_ENTRY') |  0      |  0      |  0      |  0      | -0.0011 |
| ('run60', 'insample_all', 'TAKE_REST')     | -0.0018 | -0.0055 | -0.006  | -0.0095 | -0.0143 |
| ('run60', 'same_month', 'STOP_TO_ENTRY')   |  0      | -0.0003 |  0.0001 | -0.0004 |  0.0009 |
| ('run60', 'same_month', 'TAKE_REST')       | -0.0029 | -0.0037 | -0.0073 | -0.013  | -0.0209 |

## D. Where the (in-sample / same-month) signal sits, q = 10 %: decision-time bucket

|                                                 |   insample_all |   same_month |
|:------------------------------------------------|---------------:|-------------:|
| ('cut60', 'CUT_ALL', '60-300')                  |         0.0002 |       0.0016 |
| ('cut60', 'CUT_ALL', '>=300')                   |         0.0231 |       0.0373 |
| ('cut60', 'CUT_ALL', 't<60')                    |         0.0082 |       0.0024 |
| ('cut60', 'CUT_PART', '60-300')                 |         0.0002 |       0.0004 |
| ('cut60', 'CUT_PART', '>=300')                  |         0.0108 |       0.0169 |
| ('cut60', 'CUT_PART', 't<60')                   |         0.0029 |       0.0008 |
| ('run60', 'STOP_TO_ENTRY', '0-300s_after_half') |         0      |       0      |
| ('run60', 'STOP_TO_ENTRY', '>300s_after_half')  |         0      |      -0.0003 |
| ('run60', 'TAKE_REST', '0-300s_after_half')     |        -0.0047 |      -0.0036 |
| ('run60', 'TAKE_REST', '>300s_after_half')      |        -0.0016 |      -0.0036 |

## READING (London)
- Unseen: hazard-form M-CUT / M-RUN about 0 (+/-0.6 %). Value-form M-RUN TAKE_REST (take the rest of the runner when the expected remaining result is below now) 12-month fit q = 10 %: capture +0.8 %, about +21k over 12 months (6-month fit +0.6 %, +18k): BEST_OF_FOUND for London, small, positive in both spans. Value-form M-CUT unseen about 0.
- In-sample ceiling London is higher than Asia: cut-all q = 10 % +2.9 % (+67k), almost all in cuts after 300 s (+2.3 %), and in the first 60 s (+0.8 %); the signal is in the late cut, the same place as Asia.
