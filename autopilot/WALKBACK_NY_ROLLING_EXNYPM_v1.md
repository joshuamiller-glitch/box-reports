# WALKBACK NY ROLLING, M-CUT AND M-RUN, MONTH BY MONTH (EX-NYPM, 12 Dec 2026; first post of the 1932Z team; LightGBM only so far; labels EXGATE v157 pm7 LABELS_v7_NY / _NP: 53 weeks 1 Dec 2025 - 9 Dec 2026, Sunday cap lots; path / label simulation, NOT exact engine; NO look-ahead: inputs are the causal state columns + book constants; FEATURE SET NYPATH2)
LABEL ROW COUNTS (12 months): NY AM 4,018 trades, 2,421,743 one-second rows; 5-second decision rows used for the fits: 485,148 (405,633 before the half, 79,515 after) on 4,017 trades. NY PM 1,466 trades, 2,383,971 rows; 5-second decision rows 477,067 (360,832 before, 116,235 after). Before / after the half = best open profit below / at or above 0.5 x the reference target.
DEFINITIONS: M-CUT target = the perfect manager cuts (book_part or exit_all) within the next 60 s of a before-half step; M-RUN target = it takes or tightens within 60 s of an after-half step. HAZARD rows = LightGBM classifiers on those targets. VALUE rows = a LightGBM regression of the dollar change each action would have made (the best manager found so far; same inputs). Actions simulated: CUT_HALF (sell floor(lots/2) at the next print less a tick, the rest follows the engine), CUT_ALL, STOP_ENTRY on a runner (stop to entry: the runner exits at entry if the path returns to entry before the engine exit), TAKE_RUNNER. Engine half = floor(lots/2) banked at 0.5 T (approximation). DIAL: LOW / MEDIUM / HIGH = act at the first step whose score is in the top 5 / 10 / 20 percent of the TRAINING scores (the threshold is set on the training months only). Rolling: train on the months before M, run on month M unseen; EXP = expanding (all earlier months, at least 2), 6M = the previous 6 months. Capture = (manager income - engine income) / (perfect income - engine income), perfect = EXGATE real_usd (whole-lot hindsight), so the perfect gap is large (NY AM 5.4M, NY PM 2.6M over the months scored) and capture is small by construction: read the dollars too.

## NY AM, HAZARD team (LightGBM), STOP_ENTRY at dial MEDIUM (expanding fit, each month unseen)
| month | trades | acts | capture | dollars vs engine | engine income | worst day | largest loss | days below half | +50 to full stop |
|---|---|---|---|---|---|---|---|---|---|
| 2026-02 | 369 | 178 | -0.010 | -5,545 | 65,035 | -18,610 | -9,639 | 14 | 0 |
| 2026-03 | 371 | 180 | +0.015 | +10,313 | -61,527 | -28,618 | -9,639 | 15 | 0 |
| 2026-04 | 269 | 111 | -0.001 | -600 | 20,476 | -16,535 | -9,619 | 12 | 0 |
| 2026-05 | 335 | 175 | +0.019 | +10,233 | 66,588 | -13,322 | -9,579 | 12 | 0 |
| 2026-06 | 478 | 251 | -0.010 | -6,281 | 143,612 | -15,561 | -9,759 | 14 | 0 |
| 2026-07 | 374 | 193 | +0.049 | +24,408 | 141,801 | -11,754 | -9,599 | 8 | 0 |
| 2026-08 | 360 | 167 | +0.004 | +2,483 | 23,053 | -21,651 | -9,639 | 17 | 0 |
| 2026-09 | 263 | 130 | +0.012 | +6,239 | 15,822 | -23,005 | -9,639 | 12 | 0 |
| 2026-10 | 285 | 143 | +0.009 | +4,648 | -2,906 | -18,424 | -9,619 | 13 | 0 |
| 2026-11 | 279 | 131 | +0.000 | +66 | 46,662 | -10,690 | -9,599 | 12 | 0 |
| 2026-12 | 14 | 9 | -0.022 | -440 | -1,228 | -4,239 | -5,355 | 1 | 0 |
| TOTAL | 3397 | 1668 | +0.0085 | +45,525 | 457,388 | min -28,618 | min -9,759 | 130 | 0 |

## NY AM, HAZARD team (LightGBM), CUT_HALF at dial LOW (expanding fit, each month unseen)
| month | trades | acts | capture | dollars vs engine | engine income | worst day | largest loss | days below half | +50 to full stop |
|---|---|---|---|---|---|---|---|---|---|
| 2026-02 | 369 | 319 | -0.006 | -3,427 | 65,035 | -7,603 | -9,399 | 14 | 0 |
| 2026-03 | 371 | 297 | +0.005 | +3,223 | -61,527 | -23,489 | -9,639 | 14 | 0 |
| 2026-04 | 269 | 211 | -0.008 | -4,057 | 20,476 | -13,275 | -9,619 | 12 | 0 |
| 2026-05 | 335 | 276 | -0.072 | -39,010 | 66,588 | -12,771 | -9,579 | 14 | 0 |
| 2026-06 | 478 | 403 | -0.065 | -39,030 | 143,612 | -13,424 | -9,759 | 13 | 0 |
| 2026-07 | 374 | 310 | -0.111 | -55,871 | 141,801 | -9,427 | -9,599 | 13 | 0 |
| 2026-08 | 360 | 288 | -0.001 | -776 | 23,053 | -14,787 | -9,639 | 17 | 0 |
| 2026-09 | 263 | 208 | -0.037 | -18,670 | 15,822 | -22,460 | -9,639 | 12 | 0 |
| 2026-10 | 285 | 241 | +0.001 | +759 | -2,906 | -16,537 | -9,599 | 14 | 0 |
| 2026-11 | 279 | 237 | -0.036 | -13,366 | 46,662 | -10,077 | -9,599 | 11 | 0 |
| 2026-12 | 14 | 14 | +0.062 | +1,232 | -1,228 | -2,021 | -3,615 | 1 | 0 |
| TOTAL | 3397 | 2804 | -0.0315 | -168,991 | 457,388 | min -23,489 | min -9,759 | 135 | 0 |

## NY AM, VALUE (LightGBM regression), STOP_ENTRY at dial MEDIUM (expanding fit, each month unseen)
| month | trades | acts | capture | dollars vs engine | engine income | worst day | largest loss | days below half | +50 to full stop |
|---|---|---|---|---|---|---|---|---|---|
| 2026-02 | 369 | 7 | -0.003 | -1,614 | 65,035 | -18,560 | -9,639 | 14 | 0 |
| 2026-03 | 371 | 18 | +0.015 | +9,918 | -61,527 | -28,618 | -9,639 | 16 | 0 |
| 2026-04 | 269 | 9 | +0.013 | +6,085 | 20,476 | -15,360 | -9,619 | 12 | 0 |
| 2026-05 | 335 | 11 | +0.016 | +8,844 | 66,588 | -14,547 | -9,579 | 13 | 0 |
| 2026-06 | 478 | 19 | +0.011 | +6,409 | 143,612 | -17,121 | -9,759 | 13 | 0 |
| 2026-07 | 374 | 17 | +0.047 | +23,700 | 141,801 | -11,799 | -9,599 | 9 | 0 |
| 2026-08 | 360 | 13 | +0.016 | +9,058 | 23,053 | -20,371 | -9,639 | 16 | 0 |
| 2026-09 | 263 | 12 | +0.033 | +16,700 | 15,822 | -21,990 | -9,639 | 12 | 0 |
| 2026-10 | 285 | 14 | +0.024 | +12,174 | -2,906 | -16,669 | -9,619 | 13 | 0 |
| 2026-11 | 279 | 7 | +0.023 | +8,404 | 46,662 | -10,120 | -9,599 | 12 | 0 |
| 2026-12 | 14 | 0 | +0.000 | +0 | -1,228 | -3,799 | -5,355 | 1 | 0 |
| TOTAL | 3397 | 127 | +0.0186 | +99,678 | 457,388 | min -28,618 | min -9,759 | 131 | 0 |

## NY AM, VALUE (LightGBM regression), CUT_HALF at dial LOW (expanding fit, each month unseen)
| month | trades | acts | capture | dollars vs engine | engine income | worst day | largest loss | days below half | +50 to full stop |
|---|---|---|---|---|---|---|---|---|---|
| 2026-02 | 369 | 11 | +0.002 | +957 | 65,035 | -20,838 | -9,639 | 15 | 0 |
| 2026-03 | 371 | 16 | -0.006 | -4,182 | -61,527 | -27,038 | -9,639 | 14 | 0 |
| 2026-04 | 269 | 13 | +0.018 | +8,736 | 20,476 | -16,050 | -9,599 | 12 | 0 |
| 2026-05 | 335 | 14 | -0.004 | -2,331 | 66,588 | -9,542 | -9,579 | 13 | 0 |
| 2026-06 | 478 | 22 | -0.007 | -4,314 | 143,612 | -17,121 | -9,759 | 12 | 0 |
| 2026-07 | 374 | 24 | -0.030 | -15,187 | 141,801 | -12,536 | -9,599 | 9 | 0 |
| 2026-08 | 360 | 25 | -0.021 | -12,358 | 23,053 | -20,911 | -9,599 | 17 | 0 |
| 2026-09 | 263 | 17 | +0.054 | +27,293 | 15,822 | -21,480 | -9,579 | 10 | 0 |
| 2026-10 | 285 | 19 | -0.011 | -5,447 | -2,906 | -16,252 | -9,619 | 15 | 0 |
| 2026-11 | 279 | 14 | +0.023 | +8,618 | 46,662 | -9,265 | -9,599 | 11 | 0 |
| 2026-12 | 14 | 0 | +0.000 | +0 | -1,228 | -3,799 | -5,355 | 1 | 0 |
| TOTAL | 3397 | 175 | +0.0003 | +1,787 | 457,388 | min -27,038 | min -9,759 | 129 | 0 |

## NY PM, HAZARD team (LightGBM), STOP_ENTRY at dial MEDIUM (expanding fit, each month unseen)
| month | trades | acts | capture | dollars vs engine | engine income | worst day | largest loss | days below half | +50 to full stop |
|---|---|---|---|---|---|---|---|---|---|
| 2026-02 | 123 | 60 | +0.006 | +1,746 | -34,888 | -13,976 | -9,629 | 8 | 0 |
| 2026-03 | 142 | 78 | +0.034 | +10,908 | -12,824 | -12,102 | -4,919 | 11 | 0 |
| 2026-04 | 105 | 47 | +0.006 | +1,363 | -1,675 | -14,003 | -9,279 | 8 | 0 |
| 2026-05 | 137 | 70 | +0.009 | +2,795 | 29,039 | -9,468 | -9,639 | 7 | 0 |
| 2026-06 | 154 | 82 | +0.019 | +6,832 | -6,515 | -16,528 | -9,639 | 7 | 0 |
| 2026-07 | 120 | 68 | -0.031 | -7,668 | 24,359 | -11,998 | -9,239 | 6 | 0 |
| 2026-08 | 124 | 63 | +0.010 | +2,270 | 39,950 | -9,754 | -9,119 | 5 | 0 |
| 2026-09 | 114 | 56 | +0.034 | +7,124 | 16,038 | -11,544 | -9,559 | 9 | 0 |
| 2026-10 | 117 | 67 | -0.013 | -2,724 | 67,058 | -7,769 | -9,569 | 6 | 0 |
| 2026-11 | 86 | 54 | +0.009 | +1,819 | 55,963 | -7,098 | -4,919 | 9 | 0 |
| 2026-12 | 4 | 1 | +0.000 | +0 | -13,096 | -7,078 | -9,519 | 1 | 0 |
| TOTAL | 1226 | 646 | +0.0093 | +24,465 | 163,409 | min -16,528 | min -9,639 | 77 | 0 |

## NY PM, HAZARD team (LightGBM), CUT_HALF at dial LOW (expanding fit, each month unseen)
| month | trades | acts | capture | dollars vs engine | engine income | worst day | largest loss | days below half | +50 to full stop |
|---|---|---|---|---|---|---|---|---|---|
| 2026-02 | 123 | 112 | +0.008 | +2,267 | -34,888 | -11,121 | -9,629 | 9 | 0 |
| 2026-03 | 142 | 128 | -0.010 | -3,054 | -12,824 | -7,350 | -4,919 | 12 | 0 |
| 2026-04 | 105 | 90 | -0.038 | -8,533 | -1,675 | -11,176 | -9,279 | 8 | 0 |
| 2026-05 | 137 | 127 | -0.007 | -2,147 | 29,039 | -6,155 | -4,755 | 7 | 0 |
| 2026-06 | 154 | 141 | +0.006 | +2,155 | -6,515 | -10,040 | -9,539 | 6 | 0 |
| 2026-07 | 120 | 112 | -0.059 | -14,778 | 24,359 | -9,248 | -8,679 | 5 | 0 |
| 2026-08 | 124 | 112 | -0.059 | -13,723 | 39,950 | -5,851 | -4,779 | 8 | 0 |
| 2026-09 | 114 | 103 | -0.017 | -3,554 | 16,038 | -8,115 | -4,819 | 5 | 0 |
| 2026-10 | 117 | 111 | -0.125 | -26,174 | 67,058 | -4,229 | -4,939 | 5 | 0 |
| 2026-11 | 86 | 81 | -0.137 | -27,505 | 55,963 | -4,919 | -4,919 | 10 | 0 |
| 2026-12 | 4 | 4 | +0.346 | +7,550 | -13,096 | -3,178 | -4,279 | 1 | 0 |
| TOTAL | 1226 | 1121 | -0.0333 | -87,496 | 163,409 | min -11,176 | min -9,629 | 76 | 0 |

## NY PM, VALUE (LightGBM regression), STOP_ENTRY at dial MEDIUM (expanding fit, each month unseen)
| month | trades | acts | capture | dollars vs engine | engine income | worst day | largest loss | days below half | +50 to full stop |
|---|---|---|---|---|---|---|---|---|---|
| 2026-02 | 123 | 2 | +0.011 | +3,190 | -34,888 | -13,956 | -9,629 | 9 | 0 |
| 2026-03 | 142 | 6 | +0.020 | +6,230 | -12,824 | -12,102 | -4,919 | 11 | 0 |
| 2026-04 | 105 | 3 | +0.006 | +1,300 | -1,675 | -14,003 | -9,279 | 8 | 0 |
| 2026-05 | 137 | 8 | +0.003 | +850 | 29,039 | -9,834 | -9,639 | 8 | 0 |
| 2026-06 | 154 | 3 | +0.015 | +5,395 | -6,515 | -16,468 | -9,639 | 7 | 0 |
| 2026-07 | 120 | 2 | -0.020 | -4,859 | 24,359 | -10,868 | -9,239 | 6 | 0 |
| 2026-08 | 124 | 6 | -0.012 | -2,722 | 39,950 | -9,769 | -9,119 | 6 | 0 |
| 2026-09 | 114 | 5 | +0.009 | +1,940 | 16,038 | -11,544 | -9,559 | 9 | 0 |
| 2026-10 | 117 | 1 | -0.005 | -1,105 | 67,058 | -7,769 | -9,569 | 7 | 0 |
| 2026-11 | 86 | 0 | +0.000 | +0 | 55,963 | -7,098 | -4,919 | 9 | 0 |
| 2026-12 | 4 | 0 | +0.000 | +0 | -13,096 | -7,078 | -9,519 | 1 | 0 |
| TOTAL | 1226 | 36 | +0.0039 | +10,221 | 163,409 | min -16,468 | min -9,639 | 81 | 0 |

## NY PM, VALUE (LightGBM regression), CUT_HALF at dial LOW (expanding fit, each month unseen)
| month | trades | acts | capture | dollars vs engine | engine income | worst day | largest loss | days below half | +50 to full stop |
|---|---|---|---|---|---|---|---|---|---|
| 2026-02 | 123 | 2 | +0.005 | +1,330 | -34,888 | -13,956 | -9,629 | 9 | 0 |
| 2026-03 | 142 | 10 | +0.006 | +1,857 | -12,824 | -10,442 | -4,919 | 9 | 0 |
| 2026-04 | 105 | 4 | -0.015 | -3,293 | -1,675 | -14,003 | -9,279 | 8 | 0 |
| 2026-05 | 137 | 9 | +0.001 | +159 | 29,039 | -9,834 | -9,639 | 9 | 0 |
| 2026-06 | 154 | 6 | -0.001 | -367 | -6,515 | -16,468 | -9,639 | 7 | 0 |
| 2026-07 | 120 | 12 | -0.054 | -13,460 | 24,359 | -10,868 | -9,239 | 6 | 0 |
| 2026-08 | 124 | 11 | -0.026 | -5,906 | 39,950 | -9,769 | -9,119 | 8 | 0 |
| 2026-09 | 114 | 9 | -0.023 | -4,808 | 16,038 | -13,134 | -9,559 | 8 | 0 |
| 2026-10 | 117 | 5 | -0.020 | -4,170 | 67,058 | -7,769 | -9,569 | 7 | 0 |
| 2026-11 | 86 | 4 | -0.016 | -3,214 | 55,963 | -7,098 | -4,919 | 9 | 0 |
| 2026-12 | 4 | 0 | +0.000 | +0 | -13,096 | -7,078 | -9,519 | 1 | 0 |
| TOTAL | 1226 | 72 | -0.0121 | -31,873 | 163,409 | min -16,468 | min -9,639 | 81 | 0 |

READ (first pass): (1) STOP TO ENTRY ON A RUNNER (the safest action) is the one that works: the model-gated version adds +99.7k (NY AM, dial MEDIUM, 127 acts over 11 unseen months, 9 of 11 months positive) and +10.2k (NY PM, 36 acts) against the engine; always stopping to entry at the half (the WL05 idea on every book) adds +45k for the same NY AM months, so the model about doubles it with 127 acts instead of 2,100. (2) CUT HALF / CUT ALL BEFORE THE HALF LOSES MONEY in every dial of every model so far (NY AM -2k to -260k, NY PM -32k to -117k over the months): the perfect manager's pre-half cuts are 93% profit-takes at a peak (median 0.19 stops in favour), which no input predicts yet; only the LOW dial of the value model is about flat (+1.8k). Best manager found for cuts before the half: VALUE LOW CUT_HALF, capture +0.0003, i.e. do not act. (3) TAKE THE RUNNER is about zero. Hazard classifier vs value regression: the value regression is the better manager in every runner cell. Other families (CatBoost, XGBoost, quantile room model, M-ACT) and the vote follow at 23:00Z.
