# WALKBACK ASIA CEILING DIAGNOSTIC (EX-LON, v1, chain level, 12 Dec 2026): how much of the perfect gap is learnable at all

CAPTURE FIRST. Asia, 54 weeks Dec 2025-Dec 2026, 3,757 trades, perfect-manager gap 10.28M dollars over the 12 months (about 1.9k a week per 1 % captured). LightGBM, inputs FS_EXLON_TEAM1 (own path + book constants + clock). Two leaky-on-purpose fits: INSAMPLE_ALL = one model fitted on all 12 months and scored on the same rows; SAME_MONTH = fitted on month M and run on month M.

## 1. M-CUT (before the half): capture of the perfect gap by dial q (share of trades acted on, surest first)

### cut60

|                              |    0.02 |    0.05 |    0.1 |    0.2 |     0.4 |
|:-----------------------------|--------:|--------:|-------:|-------:|--------:|
| ('insample_all', 'CUT_ALL')  | -0.0017 | -0.0055 | 0.001  | 0.0022 | -0.0056 |
| ('insample_all', 'CUT_PART') | -0.0009 | -0.0029 | 0.0004 | 0.001  | -0.0027 |
| ('same_month', 'CUT_ALL')    |  0.0004 |  0.0084 | 0.0252 | 0.0825 |  0.1805 |
| ('same_month', 'CUT_PART')   |  0.0002 |  0.004  | 0.0118 | 0.0396 |  0.0849 |

Dollars vs engine (12 months) by q:

|                              |   0.02 |   0.05 |    0.1 |    0.2 |              0.4 |
|:-----------------------------|-------:|-------:|-------:|-------:|-----------------:|
| ('insample_all', 'CUT_ALL')  | -17081 | -56107 |   9939 |  23082 | -57582           |
| ('insample_all', 'CUT_PART') |  -9308 | -29984 |   4184 |   9968 | -27345           |
| ('same_month', 'CUT_ALL')    |   3824 |  86215 | 258716 | 848426 |      1.85572e+06 |
| ('same_month', 'CUT_PART')   |   1934 |  40757 | 121339 | 406979 | 873114           |

Acts per week by q:

|                              |   0.02 |   0.05 |   0.1 |   0.2 |   0.4 |
|:-----------------------------|-------:|-------:|------:|------:|------:|
| ('insample_all', 'CUT_ALL')  |   1.4  |   3.48 |  6.97 | 13.94 | 27.85 |
| ('insample_all', 'CUT_PART') |   1.4  |   3.48 |  6.97 | 13.94 | 27.85 |
| ('same_month', 'CUT_ALL')    |   1.51 |   3.61 |  7.06 | 14.03 | 27.89 |
| ('same_month', 'CUT_PART')   |   1.51 |   3.61 |  7.06 | 14.03 | 27.89 |

Four numbers at q = 10 % (whole 12 months, worst_day = worst single night, days_below_half counted over the months run):

| mode         | kind     |   worst_day |   largest_loss |   days_below_half |   plus50_to_full_stop |   income |
|:-------------|:---------|------------:|---------------:|------------------:|----------------------:|---------:|
| insample_all | CUT_PART |      -45710 |         -10063 |                88 |                     0 |  1086409 |
| insample_all | CUT_ALL  |      -44610 |         -13638 |                85 |                     0 |  1092164 |
| same_month   | CUT_PART |      -46310 |         -10063 |                85 |                     0 |  1203564 |
| same_month   | CUT_ALL  |      -45810 |         -10063 |                91 |                     0 |  1340941 |

### run60

|                                   |    0.02 |    0.05 |     0.1 |     0.2 |     0.4 |
|:----------------------------------|--------:|--------:|--------:|--------:|--------:|
| ('insample_all', 'STOP_TO_ENTRY') |  0      |  0.0001 |  0.0001 |  0.0001 | -0      |
| ('insample_all', 'TAKE_REST')     | -0.0004 | -0.0014 | -0.0044 | -0.0053 | -0.0071 |
| ('same_month', 'STOP_TO_ENTRY')   |  0      |  0.0002 |  0.0004 |  0.0007 |  0.0001 |
| ('same_month', 'TAKE_REST')       | -0.0018 | -0.0015 | -0.0035 | -0.0057 | -0.0074 |

Dollars vs engine (12 months) by q:

|                                   |   0.02 |   0.05 |    0.1 |    0.2 |    0.4 |
|:----------------------------------|-------:|-------:|-------:|-------:|-------:|
| ('insample_all', 'STOP_TO_ENTRY') |      0 |   1010 |   1010 |   1010 |   -490 |
| ('insample_all', 'TAKE_REST')     |  -4116 | -14722 | -44816 | -54559 | -72690 |
| ('same_month', 'STOP_TO_ENTRY')   |      0 |   1644 |   4324 |   6726 |   1316 |
| ('same_month', 'TAKE_REST')       | -18591 | -15009 | -35976 | -58123 | -75678 |

Acts per week by q:

|                                   |   0.02 |   0.05 |   0.1 |   0.2 |   0.4 |
|:----------------------------------|-------:|-------:|------:|------:|------:|
| ('insample_all', 'STOP_TO_ENTRY') |   0    |   0.02 |  0.02 |  0.02 |  0.11 |
| ('insample_all', 'TAKE_REST')     |   0.71 |   1.75 |  3.48 |  6.97 | 13.92 |
| ('same_month', 'STOP_TO_ENTRY')   |   0    |   0.04 |  0.09 |  0.24 |  0.69 |
| ('same_month', 'TAKE_REST')       |   0.84 |   1.86 |  3.58 |  7.02 | 13.97 |

Four numbers at q = 10 % (whole 12 months, worst_day = worst single night, days_below_half counted over the months run):

| mode         | kind          |   worst_day |   largest_loss |   days_below_half |   plus50_to_full_stop |   income |
|:-------------|:--------------|------------:|---------------:|------------------:|----------------------:|---------:|
| insample_all | STOP_TO_ENTRY |      -46809 |         -10063 |                89 |                     0 |  1083235 |
| insample_all | TAKE_REST     |      -45264 |         -10063 |                90 |                     0 |  1037409 |
| same_month   | STOP_TO_ENTRY |      -46809 |         -10063 |                89 |                     0 |  1086549 |
| same_month   | TAKE_REST     |      -46809 |         -10063 |                90 |                     0 |  1046249 |

## 2. WHERE the signal sits (q = 10 %): capture by decision-time bucket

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

## 3. BY BOOK (q = 10 %): capture of that book's own perfect gap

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

## READING
- A model fitted on all 12 months and scored on its own training rows captures +0.1 % at best (M-CUT cut-all at 10-20 %: +0.001 / +0.002, i.e. ~+10k to +25k over 12 months; cut-part 0.000 / +0.001). So with these inputs the 60-second cut hazard is NOT learnable even in-sample by a 200-tree LightGBM: the inputs do not separate the cuts the perfect manager makes from the holds.
- The month-by-month fit scored on the same month (leaky) reaches +2.5 % at 10 % of trades and +18 % at 40 % of trades (28 acts a week): that is memorising the month, not signal (the unseen rolling check is about 0).
- Where the leaky signal sits: late cuts (>= 300 s after the fill) hold most of it (cut-all +2.2 % vs +0.3 % at 60-300 s and 0 in the first 60 s); by book KO-V3B16 +5.2 %, KO-FIB +4.4 %, KO-FADE +2.7 %, AS-PNF +2.3 %, AS-FADE +2.0 %, AS-RSI +1.0 %, KO-RVWB +1.1 %. In-sample-all only KO-FADE (+1.3 %) and KO-V3B16 (+0.8 %) are positive; AS-RSI is -2.9 %.
- M-RUN: stop-to-entry is always about 0 (fires on 0.02-0.7 trades a week); take-the-rest is negative in sample and same-month (-0.1 % to -0.7 %): the runner-about-to-die hazard is not learnable from the path.
- Tag: CEILING for these inputs and this hazard-form target = +0.1-0.2 % (about 10-25k a year), BEST_OF_FOUND so far = M-RUN take-the-rest LightGBM 6m +0.001. Next: value-form manager (regress the engine's remaining result from now, cut when the expected rest is below now), CatBoost / XGBoost averaged, M-ROOM, M-ACT.
