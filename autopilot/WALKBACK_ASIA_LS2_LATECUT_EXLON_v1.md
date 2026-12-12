# WALKBACK ASIA LABEL SET 2 ("spot the loser") + LATE-CUT MODEL BY BOOK (EX-LON, v1, chain level, 12 Dec 2026)

CAPTURE FIRST. Label set 2 = a perfect manager that may NOT pick peaks: (a) cut a trade that goes on to a full stop at the last moment it was within 0.25 stop of entry, (b) take a runner (after the half) that goes on to return to entry at the last moment it was >= +0.25 stop, (c) nothing else. Built by EX-LON from the weeks tape (5,818 cut-loser rows, of them 3,397 at >= 300 s; 2,976 runner-return rows); gap of this manager = 1.97M against 10.28M for the peak-picking one. cap_ls2 = capture of THAT gap (rows with a gap < 500 dollars blank); cap_full = capture of the 10.28M gap. Asia, unseen months Jan-Dec 2026, FS_TEAM_V2, eight families (LGBM, XGB, RF, ET, LOGIT, HAZ, MLP, KNN) and TEAM_A (LGBM+LOGIT+ET+KNN) / TEAM_B (XGB+HAZ+RF+MLP) calibrated rank averages. Dials: cut all 5 %, cut part 10 %, take rest 5 %, stop to entry 10 %.

## A. Runner (run2): the one decision that reads on unseen months

|                                 |   cap_ls2_median |   cap_full_median |   dollars_vs_engine |   positive_months |   worst_day_min |   largest_loss_min |   days_below_half |   plus50_to_stop |   acts_per_week |
|:--------------------------------|-----------------:|------------------:|--------------------:|------------------:|----------------:|-------------------:|------------------:|-----------------:|----------------:|
| ('STOP_TO_ENTRY', 'ET')         |           -0.005 |            -0.001 |              -16279 |                 5 |          -46809 |             -10063 |                82 |                0 |           2.199 |
| ('STOP_TO_ENTRY', 'HAZ')        |           -0.014 |            -0.002 |              -13895 |                 5 |          -46450 |             -10063 |                82 |                0 |           2.406 |
| ('STOP_TO_ENTRY', 'KNN')        |           -0.001 |            -0     |              -12523 |                 6 |          -46450 |             -10063 |                84 |                0 |           2.228 |
| ('STOP_TO_ENTRY', 'LGBM')       |            0.007 |             0.001 |               -3056 |                 7 |          -46809 |             -10063 |                83 |                0 |           2.024 |
| ('STOP_TO_ENTRY', 'LOGIT')      |            0.012 |             0.002 |               -2988 |                 7 |          -46450 |             -10063 |                80 |                0 |           2.734 |
| ('STOP_TO_ENTRY', 'MLP')        |           -0.003 |            -0     |                5398 |                 3 |          -46809 |             -10063 |                85 |                0 |           1.569 |
| ('STOP_TO_ENTRY', 'RF')         |            0     |             0     |              -35815 |                 6 |          -46809 |             -10063 |                83 |                0 |           2.223 |
| ('STOP_TO_ENTRY', 'TEAM_A_avg') |            0.005 |             0.001 |              -19868 |                 7 |          -46809 |             -10063 |                81 |                0 |           2.394 |
| ('STOP_TO_ENTRY', 'TEAM_B_avg') |            0.004 |             0.001 |                -461 |                 7 |          -46809 |             -10063 |                81 |                0 |           2.494 |
| ('STOP_TO_ENTRY', 'XGB')        |           -0.007 |            -0.001 |              -18299 |                 5 |          -46450 |             -10063 |                84 |                0 |           2.222 |
| ('TAKE_REST', 'ET')             |            0.013 |             0.002 |                8986 |                 7 |          -47749 |             -10063 |                85 |                0 |           2.27  |
| ('TAKE_REST', 'HAZ')            |           -0.012 |            -0.003 |              -46062 |                 4 |          -46340 |             -10063 |                84 |                0 |           2.948 |
| ('TAKE_REST', 'KNN')            |            0.004 |             0     |                8904 |                 6 |          -46809 |             -10063 |                86 |                0 |           2.537 |
| ('TAKE_REST', 'LGBM')           |           -0.01  |            -0.002 |              -28894 |                 5 |          -47819 |             -10063 |                85 |                0 |           2.8   |
| ('TAKE_REST', 'LOGIT')          |           -0.026 |            -0.005 |              -77160 |                 4 |          -47241 |             -10063 |                83 |                0 |           3.318 |
| ('TAKE_REST', 'MLP')            |            0.005 |             0.001 |               -3611 |                 8 |          -46809 |             -10063 |                84 |                0 |           1.879 |
| ('TAKE_REST', 'RF')             |            0.002 |             0     |              -10674 |                 6 |          -48159 |             -10063 |                86 |                0 |           2.286 |
| ('TAKE_REST', 'TEAM_A_avg')     |            0.018 |             0.003 |               11899 |                 9 |          -48089 |             -10063 |                83 |                0 |           2.72  |
| ('TAKE_REST', 'TEAM_B_avg')     |            0.003 |             0     |                8235 |                 7 |          -47749 |             -10063 |                83 |                0 |           2.668 |
| ('TAKE_REST', 'XGB')            |           -0.013 |            -0.002 |              -24881 |                 5 |          -46809 |             -10063 |                85 |                0 |           3.017 |

TEAM_A average take-the-rest by month (cap_ls2, dollars, worst day, largest loss, days below half):

| month   |   capture_ls2 |   dollars_vs_engine |   worst_day |   largest_loss |   days_below_half |   plus50_to_full_stop |   income |
|:--------|--------------:|--------------------:|------------:|---------------:|------------------:|----------------------:|---------:|
| 2026-01 |        -0.013 |               -1392 |      -31935 |          -9953 |                 6 |                     0 |   222253 |
| 2026-02 |        -0.039 |               -5541 |      -40031 |         -10008 |                10 |                     0 |   -29147 |
| 2026-03 |         0.042 |                7421 |      -48089 |          -9837 |                 9 |                     0 |   107315 |
| 2026-04 |         0.046 |                3155 |      -15591 |          -9719 |                 6 |                     0 |   248275 |
| 2026-05 |         0.018 |                2643 |      -19230 |         -10063 |                 6 |                     0 |   147014 |
| 2026-06 |         0.005 |                 963 |      -23361 |          -9519 |                 9 |                     0 |   176733 |
| 2026-07 |        -0.068 |              -19063 |      -37609 |         -10063 |                10 |                     0 |   -15732 |
| 2026-08 |         0.093 |               12218 |      -43770 |         -10008 |                 7 |                     0 |    66661 |
| 2026-09 |         0.021 |                2730 |      -37058 |          -9898 |                 2 |                     0 |    17859 |
| 2026-10 |         0.001 |                 263 |      -35222 |          -9898 |                 8 |                     0 |    97881 |
| 2026-11 |         0.028 |                6713 |      -40814 |         -10008 |                 6 |                     0 |   -21801 |
| 2026-12 |         0.018 |                1789 |      -18568 |          -9757 |                 4 |                     0 |     7471 |

By book (TAKE_REST, TEAM_A average and ET):

|                            |   cap_ls2_median |   cap_full_median |   dollars_vs_engine |   positive_months |   worst_day_min |   largest_loss_min |   days_below_half |   plus50_to_stop |   acts_per_week |
|:---------------------------|-----------------:|------------------:|--------------------:|------------------:|----------------:|-------------------:|------------------:|-----------------:|----------------:|
| ('ET', 'AS-FADE')          |            0.035 |             0.01  |                8465 |                 8 |          -14975 |              -2940 |                86 |                0 |           4.322 |
| ('ET', 'AS-PNF')           |            0     |             0     |                -957 |                 5 |          -23862 |             -10063 |                35 |                0 |           2.633 |
| ('ET', 'AS-RSI')           |            0     |             0     |                   0 |                 0 |           -9517 |              -9559 |                 6 |                0 |           0     |
| ('ET', 'KO-FADE')          |            0     |             0     |                   0 |                 0 |          -14205 |              -7199 |                 3 |                0 |           0     |
| ('ET', 'KO-FIB')           |            0     |             0     |                   0 |                 0 |          -24073 |              -9837 |                24 |                0 |           0     |
| ('ET', 'KO-RVWB')          |            0.027 |             0.002 |                1478 |                 6 |          -21914 |              -9839 |                57 |                0 |           2.15  |
| ('ET', 'KO-V3B16')         |            0     |             0     |                   0 |                 0 |           -9519 |              -9679 |                 0 |                0 |           0     |
| ('TEAM_A_avg', 'AS-FADE')  |            0.037 |             0.008 |                9245 |                 8 |          -14975 |              -2940 |                86 |                0 |           4.714 |
| ('TEAM_A_avg', 'AS-PNF')   |            0.056 |             0.004 |                7512 |                 7 |          -23862 |             -10063 |                34 |                0 |           4.082 |
| ('TEAM_A_avg', 'AS-RSI')   |            0     |             0     |                   0 |                 0 |           -9517 |              -9559 |                 6 |                0 |           0     |
| ('TEAM_A_avg', 'KO-FADE')  |            0     |             0     |                   0 |                 0 |          -14205 |              -7199 |                 3 |                0 |           0     |
| ('TEAM_A_avg', 'KO-FIB')   |            0     |             0     |                   0 |                 0 |          -24073 |              -9837 |                24 |                0 |           0     |
| ('TEAM_A_avg', 'KO-RVWB')  |            0     |             0     |               -4858 |                 5 |          -21914 |              -9839 |                58 |                0 |           2.819 |
| ('TEAM_A_avg', 'KO-V3B16') |            0     |             0     |                   0 |                 0 |           -9519 |              -9679 |                 0 |                0 |           0     |

## B. Cut the loser before the half (cut2), all stages

|                            |   cap_ls2_median |   cap_full_median |   dollars_vs_engine |   positive_months |   worst_day_min |   largest_loss_min |   days_below_half |   plus50_to_stop |   acts_per_week |
|:---------------------------|-----------------:|------------------:|--------------------:|------------------:|----------------:|-------------------:|------------------:|-----------------:|----------------:|
| ('CUT_ALL', 'ET')          |            0.011 |             0.002 |              -25207 |                 7 |          -46809 |             -10063 |                80 |                0 |           5.097 |
| ('CUT_ALL', 'HAZ')         |           -0.032 |            -0.006 |              -46549 |                 2 |          -44280 |             -13638 |                79 |                0 |           6.507 |
| ('CUT_ALL', 'KNN')         |           -0.012 |            -0.002 |               30544 |                 5 |          -44280 |             -10063 |                83 |                0 |           4.542 |
| ('CUT_ALL', 'LGBM')        |           -0.017 |            -0.003 |              -42178 |                 6 |          -47332 |             -10063 |                84 |                0 |           5.013 |
| ('CUT_ALL', 'LOGIT')       |           -0.043 |            -0.011 |             -123547 |                 3 |          -48914 |             -13638 |                82 |                1 |           6.822 |
| ('CUT_ALL', 'MLP')         |           -0.062 |            -0.012 |              -88740 |                 3 |          -44280 |             -10063 |                81 |                0 |           5.811 |
| ('CUT_ALL', 'RF')          |            0.025 |             0.006 |               52662 |                 7 |          -46809 |             -10063 |                81 |                0 |           4.844 |
| ('CUT_ALL', 'TEAM_A_avg')  |           -0.025 |            -0.005 |              -19171 |                 5 |          -44109 |             -10063 |                84 |                0 |           5.721 |
| ('CUT_ALL', 'TEAM_B_avg')  |            0.004 |             0.001 |               19580 |                 6 |          -45189 |             -10063 |                82 |                0 |           5.29  |
| ('CUT_ALL', 'XGB')         |           -0.039 |            -0.007 |              -23315 |                 5 |          -41582 |             -10063 |                79 |                0 |           5.364 |
| ('CUT_PART', 'ET')         |           -0.034 |            -0.006 |              -50559 |                 3 |          -43708 |             -10063 |                81 |                0 |           9.014 |
| ('CUT_PART', 'HAZ')        |           -0.01  |            -0.002 |              -31934 |                 6 |          -43088 |             -10063 |                80 |                0 |          10.772 |
| ('CUT_PART', 'KNN')        |            0.005 |             0.001 |                7266 |                 6 |          -44280 |             -10063 |                85 |                0 |           7.57  |
| ('CUT_PART', 'LGBM')       |           -0.009 |            -0.001 |              -29267 |                 6 |          -42263 |             -10063 |                81 |                0 |           9.483 |
| ('CUT_PART', 'LOGIT')      |           -0.053 |            -0.01  |             -102818 |                 3 |          -46858 |             -10063 |                81 |                0 |          10.58  |
| ('CUT_PART', 'MLP')        |           -0.045 |            -0.009 |              -75166 |                 2 |          -42319 |             -10063 |                80 |                0 |           9.034 |
| ('CUT_PART', 'RF')         |           -0.023 |            -0.005 |              -11590 |                 5 |          -44417 |             -10063 |                79 |                0 |           9.146 |
| ('CUT_PART', 'TEAM_A_avg') |           -0.027 |            -0.007 |              -49017 |                 3 |          -43862 |             -10063 |                83 |                0 |          10.072 |
| ('CUT_PART', 'TEAM_B_avg') |            0.005 |             0.001 |              -17252 |                 6 |          -46209 |             -10063 |                82 |                0 |           9.742 |
| ('CUT_PART', 'XGB')        |           -0.022 |            -0.004 |              -32370 |                 5 |          -43582 |             -10063 |                83 |                0 |           9.633 |

## C. LATE-CUT MODEL (trade older than 300 s, not at the half; cut2L), all books and by book

|                            |   cap_ls2_median |   cap_full_median |   dollars_vs_engine |   positive_months |   worst_day_min |   largest_loss_min |   days_below_half |   plus50_to_stop |   acts_per_week |
|:---------------------------|-----------------:|------------------:|--------------------:|------------------:|----------------:|-------------------:|------------------:|-----------------:|----------------:|
| ('CUT_ALL', 'ET')          |           -0.035 |            -0.007 |              -30169 |                 4 |          -46809 |             -10063 |                78 |                0 |           4.334 |
| ('CUT_ALL', 'HAZ')         |           -0.016 |            -0.003 |               -9030 |                 5 |          -43459 |             -10063 |                84 |                0 |           3.69  |
| ('CUT_ALL', 'KNN')         |           -0.03  |            -0.007 |              -94878 |                 4 |          -44618 |             -10063 |                87 |                0 |           3.254 |
| ('CUT_ALL', 'LGBM')        |           -0.019 |            -0.003 |              -51041 |                 6 |          -46809 |             -10063 |                82 |                0 |           4.8   |
| ('CUT_ALL', 'LOGIT')       |           -0.065 |            -0.01  |             -154474 |                 3 |          -47635 |             -10063 |                87 |                0 |           4.258 |
| ('CUT_ALL', 'MLP')         |           -0.025 |            -0.005 |              -25514 |                 5 |          -44280 |             -10063 |                83 |                0 |           4.189 |
| ('CUT_ALL', 'RF')          |           -0.016 |            -0.004 |              -12045 |                 5 |          -45029 |             -10063 |                81 |                0 |           3.832 |
| ('CUT_ALL', 'TEAM_A_avg')  |            0.001 |             0     |               -5236 |                 6 |          -44729 |             -10063 |                81 |                0 |           5.018 |
| ('CUT_ALL', 'TEAM_B_avg')  |           -0.008 |            -0.001 |               -8698 |                 6 |          -44709 |             -10063 |                82 |                0 |           4.24  |
| ('CUT_ALL', 'XGB')         |           -0.036 |            -0.007 |              -68630 |                 3 |          -46033 |             -10063 |                79 |                0 |           3.92  |
| ('CUT_PART', 'ET')         |           -0.045 |            -0.009 |              -44783 |                 4 |          -44448 |             -10063 |                83 |                0 |           8.15  |
| ('CUT_PART', 'HAZ')        |           -0.02  |            -0.004 |               -8162 |                 5 |          -44417 |             -10063 |                79 |                0 |           7.5   |
| ('CUT_PART', 'KNN')        |           -0.024 |            -0.005 |              -39768 |                 3 |          -45352 |             -10063 |                85 |                0 |           6.457 |
| ('CUT_PART', 'LGBM')       |           -0.024 |            -0.005 |              -46317 |                 4 |          -46089 |             -10063 |                82 |                0 |           7.87  |
| ('CUT_PART', 'LOGIT')      |           -0.011 |            -0.002 |              -62539 |                 4 |          -46623 |             -10063 |                85 |                0 |           7.364 |
| ('CUT_PART', 'MLP')        |           -0.025 |            -0.004 |              -43218 |                 4 |          -43527 |             -10063 |                81 |                0 |           6.47  |
| ('CUT_PART', 'RF')         |           -0     |             0     |              -10061 |                 6 |          -44527 |             -10063 |                81 |                0 |           6.459 |
| ('CUT_PART', 'TEAM_A_avg') |           -0.026 |            -0.005 |              -38138 |                 4 |          -45458 |             -10063 |                83 |                0 |           8.393 |
| ('CUT_PART', 'TEAM_B_avg') |           -0.016 |            -0.003 |              -15562 |                 3 |          -44537 |             -10063 |                83 |                0 |           8.109 |
| ('CUT_PART', 'XGB')        |           -0.006 |            -0.001 |              -16237 |                 5 |          -45967 |             -10063 |                81 |                0 |           7.592 |

By book, cut-all at 5 % (selected models):

|                            |   cap_ls2_median |   cap_full_median |   dollars_vs_engine |   positive_months |   worst_day_min |   largest_loss_min |   days_below_half |   plus50_to_stop |   acts_per_week |
|:---------------------------|-----------------:|------------------:|--------------------:|------------------:|----------------:|-------------------:|------------------:|-----------------:|----------------:|
| ('AS-FADE', 'RF')          |           -0.041 |            -0.01  |              -22818 |                 3 |          -14975 |              -2940 |                88 |                0 |           2.258 |
| ('AS-FADE', 'TEAM_A_avg')  |            0     |             0     |                 -88 |                 4 |          -14975 |              -2940 |                86 |                0 |           1.706 |
| ('AS-FADE', 'TEAM_B_avg')  |            0     |             0     |               -9457 |                 5 |          -14975 |              -2940 |                87 |                0 |           2.094 |
| ('AS-FADE', 'XGB')         |            0     |             0     |               -4105 |                 4 |          -14975 |              -2940 |                89 |                0 |           2.152 |
| ('AS-PNF', 'RF')           |            0     |             0     |              -30945 |                 3 |          -22309 |             -10063 |                33 |                0 |           2.749 |
| ('AS-PNF', 'TEAM_A_avg')   |            0     |             0     |               12475 |                 5 |          -22309 |             -10063 |                32 |                0 |           3.12  |
| ('AS-PNF', 'TEAM_B_avg')   |            0     |             0     |               -3680 |                 3 |          -19099 |             -10063 |                34 |                0 |           3.515 |
| ('AS-PNF', 'XGB')          |            0     |             0     |              -10635 |                 3 |          -22632 |             -10063 |                32 |                0 |           2.114 |
| ('AS-RSI', 'RF')           |            0     |             0     |                1983 |                 2 |           -9517 |              -9559 |                 6 |                0 |           1.36  |
| ('AS-RSI', 'TEAM_A_avg')   |            0     |             0     |                6182 |                 2 |           -9517 |              -9559 |                 5 |                0 |           0.832 |
| ('AS-RSI', 'TEAM_B_avg')   |            0     |             0     |               -3357 |                 2 |           -9517 |              -9559 |                 6 |                0 |           1.202 |
| ('AS-RSI', 'XGB')          |            0     |             0     |                6663 |                 5 |           -9517 |              -9559 |                 6 |                0 |           2.082 |
| ('KO-FADE', 'RF')          |            0     |             0     |               -1525 |                 3 |          -14205 |              -7199 |                 3 |                0 |           2.299 |
| ('KO-FADE', 'TEAM_A_avg')  |            0     |             0     |              -13141 |                 0 |          -14205 |              -7199 |                 3 |                0 |           1.615 |
| ('KO-FADE', 'TEAM_B_avg')  |            0     |             0     |              -10968 |                 1 |          -14205 |              -7199 |                 3 |                0 |           3.344 |
| ('KO-FADE', 'XGB')         |            0     |             0     |              -21023 |                 0 |          -14205 |              -7199 |                 3 |                0 |           1.273 |
| ('KO-FIB', 'RF')           |            0.056 |             0.02  |               -1736 |                 7 |          -18114 |              -9837 |                24 |                0 |          12.068 |
| ('KO-FIB', 'TEAM_A_avg')   |           -0.009 |            -0.002 |              -36331 |                 6 |          -18114 |              -9837 |                19 |                0 |          20.375 |
| ('KO-FIB', 'TEAM_B_avg')   |            0.023 |             0.008 |                1823 |                 6 |          -24073 |              -9837 |                20 |                0 |          15.329 |
| ('KO-FIB', 'XGB')          |           -0.017 |            -0.006 |              -48984 |                 6 |          -24073 |              -9837 |                22 |                0 |          13.27  |
| ('KO-RVWB', 'RF')          |            0.127 |             0.013 |               42996 |                 8 |          -21914 |              -9839 |                53 |                0 |           2.045 |
| ('KO-RVWB', 'TEAM_A_avg')  |            0     |             0     |               25667 |                 5 |          -21914 |              -9839 |                55 |                0 |           2.012 |
| ('KO-RVWB', 'TEAM_B_avg')  |            0     |             0     |               16941 |                 5 |          -21914 |              -9839 |                57 |                0 |           0.883 |
| ('KO-RVWB', 'XGB')         |            0     |             0     |                9703 |                 5 |          -23494 |              -9839 |                55 |                0 |           2.013 |
| ('KO-V3B16', 'RF')         |            0     |             0     |                   0 |                 0 |           -9519 |              -9679 |                 0 |                0 |           0     |
| ('KO-V3B16', 'TEAM_A_avg') |            0     |             0     |                   0 |                 0 |           -9519 |              -9679 |                 0 |                0 |           0     |
| ('KO-V3B16', 'TEAM_B_avg') |            0     |             0     |                   0 |                 0 |           -9519 |              -9679 |                 0 |                0 |           0     |
| ('KO-V3B16', 'XGB')        |            0     |             0     |                -249 |                 0 |           -9519 |              -9679 |                 0 |                0 |           0.892 |

## READING
- Label set 2 changes the picture only for the RUNNER: TEAM_A average take-the-rest captures +1.8 % of the LS2 gap (+11.9k over 12 months, 2.7 acts a week), positive in 9 of 12 months, most on AS-PNF (+7.5k) and AS-FADE (+9.2k); ET alone +1.3 % (+9.0k). Small but the first Asia member that is positive month after month. It is a runner-take (sell the rest), not a stop-to-entry (stop to entry on a runner is not an Asia action: -0.4 % ungated).
- Cuts of losers before the half: families disagree (RF +2.5 % LS2 gap, +52.7k, 4.8 acts a week; KNN +30.5k; TEAM_B average +19.6k; boosted trees, logistic and MLP lose): not stable; no cut is shippable on this evidence.
- LATE CUTS BY BOOK: KO-RVWB is the book where a late cut-all reads on unseen months with every family (RF +43.0k, 8 of 12 months positive; TEAM_A +25.7k, TEAM_B +16.9k, XGB +9.7k); KO-FIB mixed (-48k to +1.8k), KO-FADE negative with every family (0 positive months, -1.5k to -21k), KO-V3B16 almost never acts. The same-month claim that KO-V3B16 / KO-FIB / KO-FADE hold the late-cut signal does NOT carry to unseen months; KO-RVWB (and AS-PNF part cuts +5.8k, AS-FADE) is where the carry sits. TAG: LEAD for KO-RVWB late cut-all only (not yet last-8-weeks-alone).
- All chain level, per-lot approximation (about 0.2-0.7 of exact dollars). Member files: wb/members_ls2 (parquet).