# WALKBACK ASIA ROLLING MONTH-BY-MONTH, M-CUT / M-RUN, LightGBM and HAZARD (EX-LON, v1, chain labels, 12 Dec 2026)

LABELS: 12 months of Asia perfect-manager labels, EX-GATE v7_AS (KC10, AS-FADE bare, Sunday cap lots): 54 weeks, 3,757 trades, 9,395,323 per-second rows (1,879,785 five-second decision rows used, live position open), 1 Dec 2025 to 11 Dec 2026.

METHOD: train to month M-1 (span 12 = all prior months, span 6 = prior 6), run on month M unseen; every month Jan-Dec 2026 scored once. M-CUT target cut60 (perfect manager cuts part/all within 60 s, rows before the half), M-RUN target run60 (takes/tightens within 60 s, rows after the half). Dial = act on the surest 10 % (part / stop-to-entry) or 5 % (all / take rest) of eligible trades by per-trade max score from the training months. No look-ahead (inputs: own path + book constants + entry clock; feature set FS_EXLON_TEAM1 PENDING W-OPS audit). Action sizes: cut part = floor(lots/2) min 1, rest as engine; post-half legs approximated per lot (chain, not exact).

## CAPTURE (median over the 12 monthly cells), income vs engine summed over 12 months

|                                          |   capture_median |   dollars_vs_engine |   worst_day_min |   largest_loss_min |   days_below_half |   plus50_to_stop |   fire_share |   fires_per_week |
|:-----------------------------------------|-----------------:|--------------------:|----------------:|-------------------:|------------------:|-----------------:|-------------:|-----------------:|
| ('cut60', 'HAZARD', 6, 'CUT_ALL')        |           -0.001 |              -43834 |          -44280 |             -13638 |                84 |                0 |        0.075 |            5.225 |
| ('cut60', 'HAZARD', 6, 'CUT_PART')       |           -0.007 |              -59472 |          -44280 |             -10063 |                84 |                0 |        0.135 |            9.475 |
| ('cut60', 'HAZARD', 12, 'CUT_ALL')       |           -0     |              -36527 |          -44280 |             -13638 |                83 |                0 |        0.078 |            5.453 |
| ('cut60', 'HAZARD', 12, 'CUT_PART')      |           -0.002 |              -38194 |          -44280 |             -10063 |                84 |                0 |        0.143 |           10.016 |
| ('cut60', 'LGBM', 6, 'CUT_ALL')          |           -0.005 |              -27616 |          -46410 |             -10063 |                84 |                0 |        0.038 |            2.632 |
| ('cut60', 'LGBM', 6, 'CUT_PART')         |           -0.002 |              -19636 |          -46610 |             -10063 |                86 |                0 |        0.071 |            4.984 |
| ('cut60', 'LGBM', 12, 'CUT_ALL')         |           -0.005 |              -15319 |          -46410 |             -10063 |                86 |                0 |        0.038 |            2.641 |
| ('cut60', 'LGBM', 12, 'CUT_PART')        |           -0.006 |              -30213 |          -46610 |             -10063 |                86 |                0 |        0.076 |            5.3   |
| ('run60', 'HAZARD', 6, 'STOP_TO_ENTRY')  |            0     |                1457 |          -46809 |             -10063 |                84 |                0 |        0.003 |            0.224 |
| ('run60', 'HAZARD', 6, 'TAKE_REST')      |           -0     |              -11273 |          -46809 |             -10063 |                85 |                0 |        0.036 |            2.546 |
| ('run60', 'HAZARD', 12, 'STOP_TO_ENTRY') |            0     |                 872 |          -46809 |             -10063 |                84 |                0 |        0.003 |            0.207 |
| ('run60', 'HAZARD', 12, 'TAKE_REST')     |           -0.001 |              -15958 |          -46809 |             -10063 |                85 |                0 |        0.037 |            2.59  |
| ('run60', 'LGBM', 6, 'STOP_TO_ENTRY')    |            0     |                 605 |          -46809 |             -10063 |                84 |                0 |        0.001 |            0.042 |
| ('run60', 'LGBM', 6, 'TAKE_REST')        |            0.001 |                6010 |          -46809 |             -10063 |                85 |                0 |        0.019 |            1.361 |
| ('run60', 'LGBM', 12, 'STOP_TO_ENTRY')   |            0     |                1030 |          -46809 |             -10063 |                84 |                0 |        0.001 |            0.042 |
| ('run60', 'LGBM', 12, 'TAKE_REST')       |            0.001 |                 277 |          -46809 |             -10063 |                84 |                0 |        0.019 |            1.295 |

## BEST MANAGER FOUND (tag BEST_OF_FOUND): M-RUN TAKE_REST LightGBM 6-month fit, capture +0.001, +6.0k over 12 months, acts on 1.9 % of trades; STOP_TO_ENTRY is safe but fires on 0.1-0.3 % of trades (nothing to do). M-CUT loses in all four fits (-15k to -59k): the cut hazard does not time the cut better than the engine on unseen months. These are single-signal policies at first dial; ROOM veto, CatBoost/XGBoost average, vote with M-ACT and calibration still to be added.

## MONTH BY MONTH (12-month fit)

| target   | family   | action        | month   |   capture |   worst_day |   largest_loss |   days_below_half |   plus50_to_full_stop |   income |   dollars_vs_engine |   perfect_gap_dollars |   n_trades |
|:---------|:---------|:--------------|:--------|----------:|------------:|---------------:|------------------:|----------------------:|---------:|--------------------:|----------------------:|-----------:|
| cut60    | LGBM     | CUT_PART      | 2026-01 |    -0.006 |      -31805 |          -9953 |                 7 |                     0 |   219727 |               -3918 |                614550 |        231 |
| cut60    | LGBM     | CUT_ALL       | 2026-01 |    -0.006 |      -31935 |          -9953 |                 6 |                     0 |   220233 |               -3412 |                614550 |        231 |
| cut60    | LGBM     | CUT_PART      | 2026-02 |    -0.01  |      -41295 |         -10008 |                11 |                     0 |   -31612 |               -8006 |                800545 |        266 |
| cut60    | LGBM     | CUT_ALL       | 2026-02 |    -0.016 |      -40412 |         -10008 |                11 |                     0 |   -36699 |              -13093 |                800545 |        266 |
| cut60    | LGBM     | CUT_PART      | 2026-03 |    -0.002 |      -46610 |          -9837 |                 9 |                     0 |    98224 |               -1670 |                918725 |        315 |
| cut60    | LGBM     | CUT_ALL       | 2026-03 |    -0.004 |      -46410 |          -9837 |                 9 |                     0 |    96237 |               -3657 |                918725 |        315 |
| cut60    | LGBM     | CUT_PART      | 2026-04 |    -0.007 |      -15591 |          -9719 |                 6 |                     0 |   240969 |               -4151 |                575275 |        235 |
| cut60    | LGBM     | CUT_ALL       | 2026-04 |    -0.01  |      -15591 |          -9719 |                 6 |                     0 |   239408 |               -5712 |                575275 |        235 |
| cut60    | LGBM     | CUT_PART      | 2026-05 |    -0.003 |      -17724 |         -10063 |                 6 |                     0 |   142329 |               -2042 |                780595 |        304 |
| cut60    | LGBM     | CUT_ALL       | 2026-05 |    -0.014 |      -19302 |         -10063 |                 6 |                     0 |   133744 |              -10627 |                780595 |        304 |
| cut60    | LGBM     | CUT_PART      | 2026-06 |    -0.001 |      -21063 |          -9519 |                 9 |                     0 |   174770 |               -1000 |               1043340 |        404 |
| cut60    | LGBM     | CUT_ALL       | 2026-06 |     0.01  |      -20443 |          -9519 |                 8 |                     0 |   186692 |               10922 |               1043340 |        404 |
| cut60    | LGBM     | CUT_PART      | 2026-07 |     0.002 |      -35279 |         -10063 |                10 |                     0 |     5429 |                2098 |               1257945 |        439 |
| cut60    | LGBM     | CUT_ALL       | 2026-07 |    -0.002 |      -37609 |         -10063 |                11 |                     0 |      770 |               -2561 |               1257945 |        439 |
| cut60    | LGBM     | CUT_PART      | 2026-08 |    -0.006 |      -44280 |         -10008 |                 7 |                     0 |    50211 |               -4232 |                757700 |        288 |
| cut60    | LGBM     | CUT_ALL       | 2026-08 |    -0.002 |      -44280 |         -10008 |                 7 |                     0 |    52858 |               -1585 |                757700 |        288 |
| cut60    | LGBM     | CUT_PART      | 2026-09 |    -0.007 |      -36158 |          -9898 |                 2 |                     0 |     9715 |               -5414 |                830365 |        289 |
| cut60    | LGBM     | CUT_ALL       | 2026-09 |    -0.007 |      -35258 |          -9898 |                 3 |                     0 |     9149 |               -5980 |                830365 |        289 |
| cut60    | LGBM     | CUT_PART      | 2026-10 |    -0.006 |      -35319 |          -9898 |                 9 |                     0 |    90823 |               -6795 |               1058950 |        336 |
| cut60    | LGBM     | CUT_ALL       | 2026-10 |     0.008 |      -35222 |          -9898 |                 8 |                     0 |   106500 |                8882 |               1058950 |        336 |
| cut60    | LGBM     | CUT_PART      | 2026-11 |     0.008 |      -36372 |         -10008 |                 6 |                     0 |   -21734 |                6780 |                835895 |        347 |
| cut60    | LGBM     | CUT_ALL       | 2026-11 |     0.016 |      -37859 |         -10008 |                 7 |                     0 |   -15498 |               13016 |                835895 |        347 |
| cut60    | LGBM     | CUT_PART      | 2026-12 |    -0.006 |      -18568 |          -9757 |                 4 |                     0 |     3819 |               -1863 |                290635 |        118 |
| cut60    | LGBM     | CUT_ALL       | 2026-12 |    -0.005 |      -18568 |          -9757 |                 4 |                     0 |     4170 |               -1512 |                290635 |        118 |
| cut60    | HAZARD   | CUT_PART      | 2026-01 |    -0.027 |      -32105 |          -9953 |                 5 |                     0 |   207331 |              -16314 |                614550 |        231 |
| cut60    | HAZARD   | CUT_ALL       | 2026-01 |    -0.049 |      -31675 |          -9953 |                 5 |                     0 |   193746 |              -29899 |                614550 |        231 |
| cut60    | HAZARD   | CUT_PART      | 2026-02 |     0.015 |      -34909 |         -10008 |                10 |                     0 |   -11768 |               11838 |                800545 |        266 |
| cut60    | HAZARD   | CUT_ALL       | 2026-02 |     0.04  |      -34148 |         -10008 |                 9 |                     0 |     8477 |               32083 |                800545 |        266 |
| cut60    | HAZARD   | CUT_PART      | 2026-03 |    -0.006 |      -43820 |          -9837 |                 9 |                     0 |    94180 |               -5714 |                918725 |        315 |
| cut60    | HAZARD   | CUT_ALL       | 2026-03 |    -0.008 |      -42690 |          -9837 |                 9 |                     0 |    92409 |               -7485 |                918725 |        315 |
| cut60    | HAZARD   | CUT_PART      | 2026-04 |    -0.045 |      -15591 |          -9719 |                 6 |                     0 |   219366 |              -25754 |                575275 |        235 |
| cut60    | HAZARD   | CUT_ALL       | 2026-04 |    -0.066 |      -15647 |         -13638 |                 6 |                     0 |   207080 |              -38040 |                575275 |        235 |
| cut60    | HAZARD   | CUT_PART      | 2026-05 |    -0.01  |      -17724 |         -10063 |                 7 |                     0 |   136452 |               -7919 |                780595 |        304 |
| cut60    | HAZARD   | CUT_ALL       | 2026-05 |     0.002 |      -17724 |         -10063 |                 6 |                     0 |   145990 |                1619 |                780595 |        304 |
| cut60    | HAZARD   | CUT_PART      | 2026-06 |     0     |      -20376 |          -9519 |                 8 |                     0 |   175855 |                  85 |               1043340 |        404 |
| cut60    | HAZARD   | CUT_ALL       | 2026-06 |     0.001 |      -20443 |          -9519 |                 9 |                     0 |   176526 |                 756 |               1043340 |        404 |
| cut60    | HAZARD   | CUT_PART      | 2026-07 |     0.006 |      -32265 |         -10063 |                11 |                     0 |    11472 |                8141 |               1257945 |        439 |
| cut60    | HAZARD   | CUT_ALL       | 2026-07 |     0.007 |      -33890 |         -10063 |                11 |                     0 |    12405 |                9074 |               1257945 |        439 |
| cut60    | HAZARD   | CUT_PART      | 2026-08 |     0.001 |      -44280 |         -10008 |                 7 |                     0 |    55531 |                1088 |                757700 |        288 |
| cut60    | HAZARD   | CUT_ALL       | 2026-08 |    -0.001 |      -44280 |         -10008 |                 7 |                     0 |    53374 |               -1069 |                757700 |        288 |
| cut60    | HAZARD   | CUT_PART      | 2026-09 |    -0.001 |      -36158 |          -9898 |                 2 |                     0 |    14121 |               -1008 |                830365 |        289 |
| cut60    | HAZARD   | CUT_ALL       | 2026-09 |     0.002 |      -35258 |          -9898 |                 2 |                     0 |    16903 |                1774 |                830365 |        289 |
| cut60    | HAZARD   | CUT_PART      | 2026-10 |    -0.002 |      -35222 |          -9898 |                 9 |                     0 |    95505 |               -2113 |               1058950 |        336 |
| cut60    | HAZARD   | CUT_ALL       | 2026-10 |    -0.003 |      -35222 |          -9898 |                 9 |                     0 |    94093 |               -3525 |               1058950 |        336 |
| cut60    | HAZARD   | CUT_PART      | 2026-11 |     0.006 |      -35623 |         -10008 |                 6 |                     0 |   -23589 |                4925 |                835895 |        347 |
| cut60    | HAZARD   | CUT_ALL       | 2026-11 |     0.002 |      -39546 |         -10008 |                 6 |                     0 |   -26451 |                2063 |                835895 |        347 |
| cut60    | HAZARD   | CUT_PART      | 2026-12 |    -0.019 |      -16438 |          -9757 |                 4 |                     0 |      233 |               -5449 |                290635 |        118 |
| cut60    | HAZARD   | CUT_ALL       | 2026-12 |    -0.013 |      -18568 |          -9757 |                 4 |                     0 |     1804 |               -3878 |                290635 |        118 |
| run60    | LGBM     | STOP_TO_ENTRY | 2026-01 |     0     |      -31935 |          -9953 |                 6 |                     0 |   223645 |                   0 |                614550 |        231 |
| run60    | LGBM     | TAKE_REST     | 2026-01 |     0.001 |      -31935 |          -9953 |                 6 |                     0 |   224019 |                 374 |                614550 |        231 |
| run60    | LGBM     | STOP_TO_ENTRY | 2026-02 |     0     |      -40031 |         -10008 |                11 |                     0 |   -23606 |                   0 |                800545 |        266 |
| run60    | LGBM     | TAKE_REST     | 2026-02 |    -0.002 |      -40031 |         -10008 |                11 |                     0 |   -24942 |               -1336 |                800545 |        266 |
| run60    | LGBM     | STOP_TO_ENTRY | 2026-03 |     0     |      -46809 |          -9837 |                 9 |                     0 |    99894 |                   0 |                918725 |        315 |
| run60    | LGBM     | TAKE_REST     | 2026-03 |     0.001 |      -46809 |          -9837 |                 9 |                     0 |   100698 |                 804 |                918725 |        315 |
| run60    | LGBM     | STOP_TO_ENTRY | 2026-04 |     0     |      -15591 |          -9719 |                 6 |                     0 |   245140 |                  20 |                575275 |        235 |
| run60    | LGBM     | TAKE_REST     | 2026-04 |     0.001 |      -15591 |          -9719 |                 6 |                     0 |   245794 |                 674 |                575275 |        235 |
| run60    | LGBM     | STOP_TO_ENTRY | 2026-05 |     0     |      -19230 |         -10063 |                 6 |                     0 |   144371 |                   0 |                780595 |        304 |
| run60    | LGBM     | TAKE_REST     | 2026-05 |     0.001 |      -19230 |         -10063 |                 6 |                     0 |   145237 |                 866 |                780595 |        304 |
| run60    | LGBM     | STOP_TO_ENTRY | 2026-06 |     0     |      -23601 |          -9519 |                 8 |                     0 |   175770 |                   0 |               1043340 |        404 |
| run60    | LGBM     | TAKE_REST     | 2026-06 |     0.003 |      -23601 |          -9519 |                 8 |                     0 |   178849 |                3079 |               1043340 |        404 |
| run60    | LGBM     | STOP_TO_ENTRY | 2026-07 |     0     |      -37609 |         -10063 |                11 |                     0 |     3331 |                   0 |               1257945 |        439 |
| run60    | LGBM     | TAKE_REST     | 2026-07 |     0     |      -37609 |         -10063 |                11 |                     0 |     3589 |                 258 |               1257945 |        439 |
| run60    | LGBM     | STOP_TO_ENTRY | 2026-08 |     0     |      -44280 |         -10008 |                 7 |                     0 |    54443 |                   0 |                757700 |        288 |
| run60    | LGBM     | TAKE_REST     | 2026-08 |    -0     |      -44280 |         -10008 |                 7 |                     0 |    54327 |                -116 |                757700 |        288 |
| run60    | LGBM     | STOP_TO_ENTRY | 2026-09 |     0     |      -37058 |          -9898 |                 2 |                     0 |    15129 |                   0 |                830365 |        289 |
| run60    | LGBM     | TAKE_REST     | 2026-09 |    -0.002 |      -37058 |          -9898 |                 2 |                     0 |    13543 |               -1586 |                830365 |        289 |
| run60    | LGBM     | STOP_TO_ENTRY | 2026-10 |     0     |      -35222 |          -9898 |                 8 |                     0 |    97618 |                   0 |               1058950 |        336 |
| run60    | LGBM     | TAKE_REST     | 2026-10 |    -0.01  |      -35222 |          -9898 |                 8 |                     0 |    87020 |              -10598 |               1058950 |        336 |
| run60    | LGBM     | STOP_TO_ENTRY | 2026-11 |     0.001 |      -40814 |         -10008 |                 6 |                     0 |   -27504 |                1010 |                835895 |        347 |
| run60    | LGBM     | TAKE_REST     | 2026-11 |     0.005 |      -41364 |         -10008 |                 6 |                     0 |   -24385 |                4129 |                835895 |        347 |
| run60    | LGBM     | STOP_TO_ENTRY | 2026-12 |     0     |      -18568 |          -9757 |                 4 |                     0 |     5682 |                   0 |                290635 |        118 |
| run60    | LGBM     | TAKE_REST     | 2026-12 |     0.013 |      -18463 |          -9757 |                 4 |                     0 |     9411 |                3729 |                290635 |        118 |
| run60    | HAZARD   | STOP_TO_ENTRY | 2026-01 |     0     |      -31935 |          -9953 |                 6 |                     0 |   223645 |                   0 |                614550 |        231 |
| run60    | HAZARD   | TAKE_REST     | 2026-01 |    -0.003 |      -31935 |          -9953 |                 6 |                     0 |   222090 |               -1555 |                614550 |        231 |
| run60    | HAZARD   | STOP_TO_ENTRY | 2026-02 |    -0.004 |      -38727 |         -10008 |                11 |                     0 |   -26468 |               -2862 |                800545 |        266 |
| run60    | HAZARD   | TAKE_REST     | 2026-02 |    -0.005 |      -38326 |         -10008 |                11 |                     0 |   -27745 |               -4139 |                800545 |        266 |
| run60    | HAZARD   | STOP_TO_ENTRY | 2026-03 |     0.003 |      -46809 |          -9837 |                 9 |                     0 |   102498 |                2604 |                918725 |        315 |
| run60    | HAZARD   | TAKE_REST     | 2026-03 |    -0.001 |      -46809 |          -9837 |                 9 |                     0 |    98670 |               -1224 |                918725 |        315 |
| run60    | HAZARD   | STOP_TO_ENTRY | 2026-04 |     0     |      -15591 |          -9719 |                 6 |                     0 |   245120 |                   0 |                575275 |        235 |
| run60    | HAZARD   | TAKE_REST     | 2026-04 |     0.008 |      -15591 |          -9719 |                 6 |                     0 |   249725 |                4605 |                575275 |        235 |
| run60    | HAZARD   | STOP_TO_ENTRY | 2026-05 |     0     |      -19230 |         -10063 |                 6 |                     0 |   144371 |                   0 |                780595 |        304 |
| run60    | HAZARD   | TAKE_REST     | 2026-05 |     0.002 |      -18821 |         -10063 |                 6 |                     0 |   145751 |                1380 |                780595 |        304 |
| run60    | HAZARD   | STOP_TO_ENTRY | 2026-06 |     0.001 |      -23601 |          -9519 |                 8 |                     0 |   176465 |                 695 |               1043340 |        404 |
| run60    | HAZARD   | TAKE_REST     | 2026-06 |     0.004 |      -23601 |          -9519 |                 8 |                     0 |   179451 |                3681 |               1043340 |        404 |
| run60    | HAZARD   | STOP_TO_ENTRY | 2026-07 |     0     |      -37609 |         -10063 |                11 |                     0 |     3331 |                   0 |               1257945 |        439 |
| run60    | HAZARD   | TAKE_REST     | 2026-07 |     0.001 |      -37609 |         -10063 |                11 |                     0 |     4364 |                1033 |               1257945 |        439 |
| run60    | HAZARD   | STOP_TO_ENTRY | 2026-08 |     0     |      -44280 |         -10008 |                 7 |                     0 |    54443 |                   0 |                757700 |        288 |
| run60    | HAZARD   | TAKE_REST     | 2026-08 |    -0     |      -44280 |         -10008 |                 7 |                     0 |    54216 |                -227 |                757700 |        288 |
| run60    | HAZARD   | STOP_TO_ENTRY | 2026-09 |     0     |      -37058 |          -9898 |                 2 |                     0 |    15539 |                 410 |                830365 |        289 |
| run60    | HAZARD   | TAKE_REST     | 2026-09 |    -0.001 |      -37058 |          -9898 |                 2 |                     0 |    14239 |                -890 |                830365 |        289 |
| run60    | HAZARD   | STOP_TO_ENTRY | 2026-10 |    -0.002 |      -35222 |          -9898 |                 8 |                     0 |    95963 |               -1655 |               1058950 |        336 |
| run60    | HAZARD   | TAKE_REST     | 2026-10 |    -0.017 |      -35222 |          -9898 |                 9 |                     0 |    79612 |              -18006 |               1058950 |        336 |
| run60    | HAZARD   | STOP_TO_ENTRY | 2026-11 |     0.002 |      -40814 |         -10008 |                 6 |                     0 |   -26834 |                1680 |                835895 |        347 |
| run60    | HAZARD   | TAKE_REST     | 2026-11 |    -0     |      -40140 |         -10008 |                 6 |                     0 |   -28798 |                -284 |                835895 |        347 |
| run60    | HAZARD   | STOP_TO_ENTRY | 2026-12 |     0     |      -18568 |          -9757 |                 4 |                     0 |     5682 |                   0 |                290635 |        118 |
| run60    | HAZARD   | TAKE_REST     | 2026-12 |    -0.001 |      -18568 |          -9757 |                 4 |                     0 |     5350 |                -332 |                290635 |        118 |

Earlier per-week method (single exit-all action, 54 weekly managers walked onto 53 other weeks, 2,916 cells per family): median capture HAZARD 0.000 (44 % of cells positive), LightGBM 0.000 (43 %); three-action version (cut part / take part / tighten) same. Raw: matrix_*.parquet, matrix3_*.parquet in /mnt/l2/l2vast/_exlon_kofade/ff/wb/. Code: outputs/code/ex_lon_cut/wb/.
