# WALKBACK BOARD HEAD_1 (W-OPS; built by code/walkback_scoreboard_wops.py from autopilot/WALKBACK_RESULTS_*.csv; CAPTURE and the four numbers first; income and dollars vs engine are columns; research only)
Files read: ['WALKBACK_RESULTS_EXLON_TEAM_AS_v1.csv', 'WALKBACK_RESULTS_EXNYPM_LGBM_HAZARD_NYAM_v1.csv', 'WALKBACK_RESULTS_EXNYPM_LGBM_HAZARD_NYPM_v1.csv', 'WALKBACK_RESULTS_EXNYPM_LGBM_VALUE_NYAM_v1.csv', 'WALKBACK_RESULTS_EXNYPM_LGBM_VALUE_NYPM_v1.csv']. Rows: 1056. Last week = 2026-12-07.
LEAKAGE: FAIL rows excluded: 0 ([]); PENDING / unaudited rows kept and flagged: 1056 of 1056.
## 1. FAMILY SUMMARY (across OTHER weeks; diagonal excluded)
(no off-diagonal cells yet)

## 2. WEEK-BY-WEEK MATRICES (rows trained on, columns run on; cell = capture; [diagonal] = in-sample)

## 3. SETTINGS OVERLAP (STABLE = same band in 60% or more of weeks; RECENT = last 6 agree; ADAPTIVE = moves with a regime variable; WANDERING)
(no settings files yet)

## 4. ROLLING MONTH-BY-MONTH (long-history fits)

### SCORECARD (rolling, each month scored unseen once; one row per family / session / model / action / span / dial; sorted by median capture)
| family | session | model | action | span | dial | months | MEDIAN CAPTURE | share of months positive | worst day (min) | largest loss (min) | days below half (median) | +50% then full stop (sum) | income (sum) | vs engine (sum) | last 3 months vs engine |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| LGBM_VALUE | NYAM | VALUE-RUN | HOLD+TIGHTEN | 6M | HIGH | 7 | 0.022 | 0.71 | -23005 | -9759 | 12 | 0 | 436379 | 69563 | 20828 |
| LGBM_VALUE | NYAM | VALUE-RUN | HOLD+TIGHTEN | EXP | HIGH | 11 | 0.017 | 0.73 | -28618 | -9759 | 13 | 0 | 547041 | 89653 | 18943 |
| LGBM_VALUE | NYAM | VALUE-RUN | HOLD+TIGHTEN | 6M | MEDIUM | 7 | 0.016 | 0.86 | -21990 | -9759 | 12 | 0 | 431727 | 64911 | 14234 |
| LGBM_VALUE | NYAM | VALUE-RUN | HOLD+TIGHTEN | EXP | MEDIUM | 11 | 0.016 | 0.82 | -28618 | -9759 | 13 | 0 | 557066 | 99678 | 20578 |
| LGBM_VALUE | NYAM | VALUE-RUN | HOLD+TIGHTEN | 6M | LOW | 7 | 0.013 | 0.86 | -21990 | -9759 | 12 | 0 | 404150 | 37334 | 14865 |
| LGBM_HAZARD | NYAM | M-RUN | HOLD+TAKE_ALL | 6M | LOW | 7 | 0.012 | 0.57 | -22870 | -9759 | 12 | 0 | 384779 | 17963 | 17689 |
| LGBM_VALUE | NYPM | VALUE-RUN | HOLD+TIGHTEN | EXP | HIGH | 11 | 0.012 | 0.73 | -16468 | -9639 | 7 | 0 | 192101 | 28692 | 3614 |
| LGBM_VALUE | NYPM | VALUE-RUN | HOLD+TAKE_ALL | 6M | HIGH | 7 | 0.009 | 0.57 | -16468 | -9639 | 6 | 0 | 181588 | -2169 | 3196 |
| LGBM_HAZARD | NYPM | M-RUN | HOLD+TIGHTEN | EXP | MEDIUM | 11 | 0.009 | 0.73 | -16528 | -9639 | 7 | 0 | 187874 | 24465 | -905 |
| LGBM_VALUE | NYAM | VALUE-CUT | HOLD+CUT_ALL | EXP | MEDIUM | 11 | 0.008 | 0.55 | -21046 | -9759 | 12 | 0 | 489625 | 32237 | 26371 |
| LGBM_HAZARD | NYAM | M-RUN | HOLD+TIGHTEN | EXP | HIGH | 11 | 0.007 | 0.55 | -28618 | -9759 | 13 | 0 | 492591 | 35203 | 5658 |
| LGBM_HAZARD | NYAM | M-RUN | HOLD+TIGHTEN | 6M | MEDIUM | 7 | 0.006 | 0.57 | -22515 | -9759 | 12 | 0 | 396153 | 29337 | 6638 |
| LGBM_HAZARD | NYPM | M-RUN | HOLD+TIGHTEN | EXP | HIGH | 11 | 0.006 | 0.64 | -16528 | -9639 | 7 | 0 | 188203 | 24794 | 1601 |
| LGBM_HAZARD | NYPM | M-RUN | HOLD+TIGHTEN | 6M | MEDIUM | 7 | 0.006 | 0.57 | -16528 | -9639 | 6 | 0 | 190869 | 7112 | 540 |
| LGBM_HAZARD | NYAM | M-RUN | HOLD+TAKE_ALL | EXP | MEDIUM | 11 | 0.006 | 0.55 | -29493 | -9759 | 12 | 0 | 462023 | 4635 | 15281 |
| LGBM_HAZARD | NYPM | M-RUN | HOLD+TIGHTEN | EXP | LOW | 11 | 0.005 | 0.73 | -16528 | -9639 | 8 | 0 | 188327 | 24918 | 414 |
| LGBM_VALUE | NYAM | VALUE-RUN | HOLD+TIGHTEN | EXP | LOW | 11 | 0.005 | 0.64 | -28618 | -9759 | 13 | 0 | 513637 | 56249 | 17279 |
| LGBM_HAZARD | NYAM | M-RUN | HOLD+TIGHTEN | EXP | MEDIUM | 11 | 0.004 | 0.64 | -28618 | -9759 | 12 | 0 | 502913 | 45525 | 4274 |
| LGBM_HAZARD | NYAM | M-RUN | HOLD+TAKE_ALL | 6M | MEDIUM | 7 | 0.004 | 0.57 | -22895 | -9759 | 12 | 0 | 372958 | 6142 | 21885 |
| LGBM_HAZARD | NYAM | M-RUN | HOLD+TAKE_ALL | EXP | LOW | 11 | 0.004 | 0.64 | -29493 | -9759 | 12 | 0 | 464105 | 6717 | 10305 |
| LGBM_HAZARD | NYPM | M-RUN | HOLD+TIGHTEN | 6M | HIGH | 7 | 0.003 | 0.57 | -16528 | -9639 | 6 | 0 | 194034 | 10277 | 371 |
| LGBM_HAZARD | NYPM | M-RUN | HOLD+TIGHTEN | 6M | LOW | 7 | 0.003 | 0.57 | -16528 | -9639 | 6 | 0 | 191239 | 7482 | -2126 |
| LGBM_VALUE | NYPM | VALUE-RUN | HOLD+TIGHTEN | EXP | MEDIUM | 11 | 0.003 | 0.55 | -16468 | -9639 | 8 | 0 | 173630 | 10221 | -1105 |
| LGBM_HAZARD | NYAM | M-RUN | HOLD+TIGHTEN | EXP | LOW | 11 | 0.003 | 0.55 | -28618 | -9759 | 12 | 0 | 480609 | 23221 | 2020 |
| LGBM_VALUE | NYAM | VALUE-RUN | HOLD+TAKE_ALL | 6M | HIGH | 7 | 0.002 | 0.57 | -21990 | -9759 | 12 | 0 | 368422 | 1606 | -1577 |
| LGBM_VALUE | NYAM | VALUE-RUN | HOLD+TAKE_ALL | EXP | MEDIUM | 11 | 0.001 | 0.64 | -28618 | -9759 | 13 | 0 | 467903 | 10515 | -319 |
| LGBM_HAZARD | NYAM | M-RUN | HOLD+TIGHTEN | 6M | LOW | 7 | 0.001 | 0.71 | -22515 | -9759 | 12 | 0 | 382300 | 15484 | 2224 |
| LGBM | AS | run60 | HOLD+TAKE_REST | 12M | LOW | 12 | 0.001 | 0.67 | -46809 | -10063 | 6 | 0 | 1013160 | 277 | -2740 |
| LGBM | AS | run60 | HOLD+TAKE_REST | 6M | LOW | 12 | 0.001 | 0.58 | -46809 | -10063 | 6 | 0 | 1018893 | 6010 | 5454 |
| LGBM_VALUE | NYPM | VALUE-RUN | HOLD+TIGHTEN | 6M | MEDIUM | 7 | 0.001 | 0.57 | -16468 | -9639 | 7 | 0 | 187084 | 3327 | 3451 |
| LGBM_VALUE | NYAM | VALUE-RUN | HOLD+TAKE_ALL | 6M | LOW | 7 | 0.000 | 0.57 | -21990 | -9759 | 12 | 0 | 373086 | 6270 | 2715 |
| HAZARD | AS | run60 | HOLD+STOP_TO_ENTRY | 12M | MEDIUM | 12 | 0.000 | 0.33 | -46809 | -10063 | 6 | 0 | 1013755 | 872 | 25 |
| HAZARD | AS | run60 | HOLD+STOP_TO_ENTRY | 6M | MEDIUM | 12 | 0.000 | 0.33 | -46809 | -10063 | 6 | 0 | 1014340 | 1457 | 610 |
| LGBM | AS | run60 | HOLD+STOP_TO_ENTRY | 12M | MEDIUM | 12 | 0.000 | 0.17 | -46809 | -10063 | 6 | 0 | 1013913 | 1030 | 1010 |
| LGBM | AS | run60 | HOLD+STOP_TO_ENTRY | 6M | MEDIUM | 12 | 0.000 | 0.17 | -46809 | -10063 | 6 | 0 | 1013488 | 605 | 585 |
| LGBM_VALUE | NYAM | VALUE-CUT | HOLD+CUT_ALL | 6M | LOW | 7 | 0.000 | 0.43 | -21990 | -9759 | 12 | 0 | 323347 | -43469 | -15468 |
| LGBM_VALUE | NYAM | VALUE-CUT | HOLD+CUT_HALF | EXP | MEDIUM | 11 | 0.000 | 0.45 | -26625 | -9759 | 13 | 0 | 447942 | -9446 | 474 |
| LGBM_VALUE | NYAM | VALUE-RUN | HOLD+TAKE_ALL | EXP | HIGH | 11 | 0.000 | 0.45 | -29043 | -9759 | 12 | 0 | 474020 | 16632 | 6487 |
| LGBM_VALUE | NYAM | VALUE-RUN | HOLD+TAKE_ALL | EXP | LOW | 11 | 0.000 | 0.27 | -28618 | -9759 | 13 | 0 | 455713 | -1675 | 345 |
| LGBM_VALUE | NYPM | VALUE-CUT | HOLD+CUT_ALL | EXP | LOW | 11 | 0.000 | 0.45 | -16468 | -9639 | 8 | 0 | 128629 | -34780 | -598 |
| LGBM_VALUE | NYPM | VALUE-RUN | HOLD+TAKE_ALL | 6M | LOW | 7 | 0.000 | 0.29 | -16468 | -9639 | 7 | 0 | 186318 | 2561 | 3506 |
| LGBM_VALUE | NYPM | VALUE-RUN | HOLD+TAKE_ALL | EXP | LOW | 11 | 0.000 | 0.36 | -16468 | -9639 | 8 | 0 | 155619 | -7790 | -95 |
| LGBM_VALUE | NYPM | VALUE-RUN | HOLD+TIGHTEN | 6M | HIGH | 7 | 0.000 | 0.43 | -16468 | -9639 | 6 | 0 | 193418 | 9661 | 1326 |
| LGBM_VALUE | NYPM | VALUE-RUN | HOLD+TIGHTEN | 6M | LOW | 7 | 0.000 | 0.43 | -16468 | -9639 | 7 | 0 | 192163 | 8406 | -134 |
| LGBM_VALUE | NYPM | VALUE-RUN | HOLD+TIGHTEN | EXP | LOW | 11 | 0.000 | 0.45 | -16468 | -9639 | 8 | 0 | 172580 | 9171 | -1105 |
| HAZARD | AS | run60 | HOLD+TAKE_REST | 6M | LOW | 12 | -0.000 | 0.50 | -46809 | -10063 | 6 | 0 | 1001610 | -11273 | -14421 |
| HAZARD | AS | cut60 | HOLD+CUT_ALL | 12M | LOW | 12 | -0.000 | 0.50 | -44280 | -13638 | 6 | 0 | 976356 | -36527 | -5340 |
| HAZARD | AS | run60 | HOLD+TAKE_REST | 12M | LOW | 12 | -0.001 | 0.33 | -46809 | -10063 | 6 | 0 | 996925 | -15958 | -18622 |
| HAZARD | AS | cut60 | HOLD+CUT_ALL | 6M | LOW | 12 | -0.001 | 0.42 | -44280 | -13638 | 7 | 0 | 969049 | -43834 | -3429 |
| LGBM_HAZARD | NYPM | M-RUN | HOLD+TAKE_ALL | EXP | LOW | 11 | -0.001 | 0.36 | -15704 | -9639 | 7 | 0 | 141664 | -21745 | -25865 |
| LGBM_VALUE | NYAM | VALUE-CUT | HOLD+CUT_HALF | 6M | MEDIUM | 7 | -0.001 | 0.29 | -22604 | -9759 | 12 | 0 | 348510 | -18306 | -2644 |
| HAZARD | AS | cut60 | HOLD+CUT_PART | 12M | MEDIUM | 12 | -0.002 | 0.42 | -44280 | -10063 | 7 | 0 | 974689 | -38194 | -2637 |
| LGBM_VALUE | NYPM | VALUE-RUN | HOLD+TAKE_ALL | EXP | MEDIUM | 11 | -0.002 | 0.36 | -16468 | -9639 | 7 | 0 | 154384 | -9025 | -80 |
| LGBM_HAZARD | NYAM | M-RUN | HOLD+TIGHTEN | 6M | HIGH | 7 | -0.002 | 0.43 | -23005 | -9759 | 12 | 0 | 395077 | 28261 | 5938 |
| LGBM | AS | cut60 | HOLD+CUT_PART | 6M | MEDIUM | 12 | -0.002 | 0.17 | -46610 | -10063 | 7 | 0 | 993247 | -19636 | 8706 |
| LGBM_VALUE | NYPM | VALUE-RUN | HOLD+TAKE_ALL | EXP | HIGH | 11 | -0.003 | 0.36 | -16468 | -9639 | 8 | 0 | 164664 | 1255 | 3673 |
| LGBM_VALUE | NYAM | VALUE-CUT | HOLD+CUT_ALL | EXP | LOW | 11 | -0.003 | 0.36 | -27578 | -9759 | 13 | 0 | 409912 | -47476 | -11072 |
| LGBM_HAZARD | NYAM | M-RUN | HOLD+TAKE_ALL | EXP | HIGH | 11 | -0.003 | 0.45 | -29963 | -9759 | 12 | 0 | 458013 | 625 | 16056 |
| LGBM_VALUE | NYAM | VALUE-CUT | HOLD+CUT_HALF | EXP | HIGH | 11 | -0.003 | 0.45 | -24985 | -9759 | 13 | 0 | 398815 | -58573 | -20519 |
| LGBM_VALUE | NYAM | VALUE-CUT | HOLD+CUT_ALL | EXP | HIGH | 11 | -0.004 | 0.45 | -23785 | -9759 | 11 | 0 | 406715 | -50673 | 16263 |
| LGBM_VALUE | NYAM | VALUE-RUN | HOLD+TAKE_ALL | 6M | MEDIUM | 7 | -0.004 | 0.43 | -21990 | -9759 | 12 | 0 | 368260 | 1444 | 6711 |
| LGBM_VALUE | NYAM | VALUE-CUT | HOLD+CUT_HALF | EXP | LOW | 11 | -0.004 | 0.36 | -27038 | -9759 | 12 | 0 | 459175 | 1787 | 3172 |
| LGBM | AS | cut60 | HOLD+CUT_ALL | 12M | LOW | 12 | -0.005 | 0.25 | -46410 | -10063 | 7 | 0 | 997564 | -15319 | 20386 |
| LGBM_HAZARD | NYAM | M-RUN | HOLD+TAKE_ALL | 6M | HIGH | 7 | -0.005 | 0.43 | -23025 | -9759 | 12 | 0 | 373505 | 6689 | 15576 |
| LGBM | AS | cut60 | HOLD+CUT_ALL | 6M | LOW | 12 | -0.005 | 0.25 | -46410 | -10063 | 6 | 0 | 985267 | -27616 | 9326 |
| LGBM_VALUE | NYPM | VALUE-RUN | HOLD+TAKE_ALL | 6M | MEDIUM | 7 | -0.006 | 0.29 | -16468 | -9639 | 7 | 0 | 181038 | -2719 | 2896 |
| LGBM | AS | cut60 | HOLD+CUT_PART | 12M | MEDIUM | 12 | -0.006 | 0.17 | -46610 | -10063 | 7 | 0 | 982670 | -30213 | -1878 |
| HAZARD | AS | cut60 | HOLD+CUT_PART | 6M | MEDIUM | 12 | -0.007 | 0.33 | -44280 | -10063 | 7 | 0 | 953411 | -59472 | -14784 |
| LGBM_VALUE | NYAM | VALUE-CUT | HOLD+CUT_ALL | 6M | MEDIUM | 7 | -0.007 | 0.29 | -21990 | -9759 | 11 | 0 | 335176 | -31640 | -17639 |
| LGBM_VALUE | NYAM | VALUE-CUT | HOLD+CUT_HALF | 6M | LOW | 7 | -0.007 | 0.14 | -21990 | -9759 | 12 | 0 | 342880 | -23936 | -10585 |
| LGBM_HAZARD | NYAM | M-CUT | HOLD+CUT_HALF | EXP | LOW | 11 | -0.008 | 0.27 | -23489 | -9759 | 13 | 0 | 288397 | -168991 | -11374 |
| LGBM_VALUE | NYPM | VALUE-CUT | HOLD+CUT_HALF | 6M | LOW | 7 | -0.010 | 0.00 | -16468 | -9639 | 7 | 0 | 158168 | -25589 | -6623 |
| LGBM_VALUE | NYPM | VALUE-CUT | HOLD+CUT_HALF | EXP | LOW | 11 | -0.015 | 0.27 | -16468 | -9639 | 8 | 0 | 131536 | -31873 | -7384 |
| LGBM_HAZARD | NYPM | M-RUN | HOLD+TAKE_ALL | EXP | MEDIUM | 11 | -0.016 | 0.27 | -15704 | -9639 | 7 | 0 | 126466 | -36943 | -34974 |
| LGBM_HAZARD | NYPM | M-CUT | HOLD+CUT_HALF | EXP | LOW | 11 | -0.017 | 0.27 | -11176 | -9629 | 7 | 0 | 75913 | -87496 | -46129 |
| LGBM_HAZARD | NYPM | M-RUN | HOLD+TAKE_ALL | 6M | LOW | 7 | -0.018 | 0.29 | -15704 | -9639 | 7 | 0 | 156962 | -26795 | -29760 |
| LGBM_HAZARD | NYPM | M-RUN | HOLD+TAKE_ALL | EXP | HIGH | 11 | -0.019 | 0.36 | -15704 | -9639 | 7 | 0 | 115706 | -47703 | -28568 |
| LGBM_VALUE | NYPM | VALUE-CUT | HOLD+CUT_ALL | 6M | MEDIUM | 7 | -0.020 | 0.43 | -11183 | -9639 | 7 | 0 | 130597 | -53160 | -15683 |
| LGBM_HAZARD | NYAM | M-CUT | HOLD+CUT_HALF | 6M | HIGH | 7 | -0.021 | 0.00 | -12515 | -9499 | 11 | 0 | 175740 | -191076 | -34266 |
| LGBM_VALUE | NYPM | VALUE-CUT | HOLD+CUT_ALL | 6M | LOW | 7 | -0.022 | 0.29 | -16468 | -9639 | 8 | 0 | 122871 | -60886 | -25392 |
| LGBM_VALUE | NYAM | VALUE-CUT | HOLD+CUT_HALF | 6M | HIGH | 7 | -0.024 | 0.14 | -22775 | -9759 | 12 | 0 | 295274 | -71542 | -821 |
| LGBM_HAZARD | NYAM | M-CUT | HOLD+CUT_HALF | EXP | MEDIUM | 11 | -0.026 | 0.27 | -19400 | -9639 | 11 | 0 | 285685 | -171703 | -4978 |
| LGBM_HAZARD | NYAM | M-CUT | HOLD+CUT_HALF | 6M | MEDIUM | 7 | -0.027 | 0.29 | -19555 | -9639 | 11 | 0 | 223815 | -143001 | -14635 |
| LGBM_HAZARD | NYAM | M-CUT | HOLD+CUT_HALF | 6M | LOW | 7 | -0.027 | 0.14 | -22720 | -9759 | 12 | 0 | 226435 | -140381 | -16385 |
| LGBM_HAZARD | NYPM | M-CUT | HOLD+CUT_ALL | EXP | LOW | 11 | -0.029 | 0.27 | -12876 | -9629 | 5 | 0 | -15692 | -179101 | -98641 |
| LGBM_VALUE | NYPM | VALUE-CUT | HOLD+CUT_HALF | EXP | HIGH | 11 | -0.031 | 0.36 | -12533 | -9629 | 7 | 0 | 87272 | -76137 | -43637 |
| LGBM_HAZARD | NYAM | M-CUT | HOLD+CUT_HALF | EXP | HIGH | 11 | -0.032 | 0.09 | -15409 | -9599 | 12 | 0 | 197074 | -260314 | -34331 |
| LGBM_VALUE | NYAM | VALUE-CUT | HOLD+CUT_ALL | 6M | HIGH | 7 | -0.032 | 0.43 | -24786 | -9759 | 10 | 0 | 302367 | -64449 | 7049 |
| LGBM_VALUE | NYPM | VALUE-CUT | HOLD+CUT_HALF | EXP | MEDIUM | 11 | -0.033 | 0.36 | -14018 | -9639 | 9 | 0 | 110032 | -53377 | -12825 |
| LGBM_HAZARD | NYPM | M-RUN | HOLD+TAKE_ALL | 6M | MEDIUM | 7 | -0.034 | 0.29 | -15704 | -9639 | 7 | 0 | 148072 | -35685 | -28129 |
| LGBM_HAZARD | NYAM | M-CUT | HOLD+CUT_ALL | EXP | LOW | 11 | -0.035 | 0.18 | -21770 | -9759 | 11 | 0 | 38378 | -419010 | -24383 |
| LGBM_HAZARD | NYPM | M-RUN | HOLD+TAKE_ALL | 6M | HIGH | 7 | -0.043 | 0.29 | -15704 | -9639 | 7 | 0 | 145002 | -38755 | -30278 |
| LGBM_VALUE | NYPM | VALUE-CUT | HOLD+CUT_HALF | 6M | MEDIUM | 7 | -0.044 | 0.43 | -14018 | -9599 | 7 | 0 | 156969 | -26788 | -11885 |
| LGBM_HAZARD | NYPM | M-CUT | HOLD+CUT_HALF | EXP | MEDIUM | 11 | -0.048 | 0.18 | -9392 | -5239 | 7 | 0 | 46305 | -117104 | -56569 |
| LGBM_HAZARD | NYPM | M-CUT | HOLD+CUT_HALF | 6M | LOW | 7 | -0.048 | 0.29 | -10040 | -9539 | 6 | 0 | 114820 | -68937 | -36869 |
| LGBM_HAZARD | NYPM | M-CUT | HOLD+CUT_HALF | EXP | HIGH | 11 | -0.052 | 0.27 | -9392 | -5239 | 7 | 0 | 49193 | -114216 | -55046 |
| LGBM_VALUE | NYPM | VALUE-CUT | HOLD+CUT_ALL | EXP | MEDIUM | 11 | -0.052 | 0.36 | -14003 | -9639 | 9 | 0 | 96255 | -67154 | -6332 |
| LGBM_HAZARD | NYAM | M-CUT | HOLD+CUT_ALL | 6M | HIGH | 7 | -0.052 | 0.14 | -9845 | -9499 | 7 | 0 | -82311 | -449127 | -76369 |
| LGBM_VALUE | NYPM | VALUE-CUT | HOLD+CUT_HALF | 6M | HIGH | 7 | -0.054 | 0.29 | -12337 | -9559 | 6 | 0 | 124850 | -58907 | -32318 |
| LGBM_HAZARD | NYPM | M-CUT | HOLD+CUT_HALF | 6M | MEDIUM | 7 | -0.054 | 0.14 | -9392 | -5239 | 6 | 0 | 75142 | -108615 | -55634 |
| LGBM_HAZARD | NYAM | M-CUT | HOLD+CUT_ALL | EXP | HIGH | 11 | -0.062 | 0.18 | -11832 | -9599 | 8 | 0 | -161164 | -618552 | -75809 |
| LGBM_HAZARD | NYAM | M-CUT | HOLD+CUT_ALL | 6M | MEDIUM | 7 | -0.065 | 0.29 | -14915 | -9639 | 7 | 0 | 14705 | -352111 | -38608 |
| LGBM_HAZARD | NYAM | M-CUT | HOLD+CUT_ALL | EXP | MEDIUM | 11 | -0.065 | 0.27 | -27483 | -9639 | 8 | 0 | 25842 | -431546 | -14864 |
| LGBM_HAZARD | NYPM | M-CUT | HOLD+CUT_HALF | 6M | HIGH | 7 | -0.066 | 0.14 | -9392 | -5239 | 6 | 0 | 75150 | -108607 | -55046 |
| LGBM_HAZARD | NYAM | M-CUT | HOLD+CUT_ALL | 6M | LOW | 7 | -0.077 | 0.14 | -22290 | -9759 | 11 | 0 | 35684 | -331132 | -31079 |
| LGBM_VALUE | NYPM | VALUE-CUT | HOLD+CUT_ALL | EXP | HIGH | 11 | -0.083 | 0.36 | -13350 | -9629 | 8 | 0 | 16066 | -147343 | -70391 |
| LGBM_VALUE | NYPM | VALUE-CUT | HOLD+CUT_ALL | 6M | HIGH | 7 | -0.090 | 0.29 | -13350 | -9599 | 6 | 0 | 56329 | -127428 | -54015 |
| LGBM_HAZARD | NYPM | M-CUT | HOLD+CUT_ALL | 6M | LOW | 7 | -0.103 | 0.29 | -11042 | -9539 | 5 | 0 | 37815 | -145942 | -80191 |
| LGBM_HAZARD | NYPM | M-CUT | HOLD+CUT_ALL | EXP | MEDIUM | 11 | -0.114 | 0.27 | -5609 | -4302 | 6 | 0 | -79081 | -242490 | -119481 |
| LGBM_HAZARD | NYPM | M-CUT | HOLD+CUT_ALL | 6M | MEDIUM | 7 | -0.120 | 0.14 | -4604 | -4219 | 5 | 0 | -47025 | -230782 | -117611 |
| LGBM_HAZARD | NYPM | M-CUT | HOLD+CUT_ALL | EXP | HIGH | 11 | -0.121 | 0.27 | -4605 | -3989 | 6 | 0 | -73555 | -236964 | -116435 |
| LGBM_HAZARD | NYPM | M-CUT | HOLD+CUT_ALL | 6M | HIGH | 7 | -0.127 | 0.14 | -4605 | -3989 | 6 | 0 | -47008 | -230765 | -116435 |

### MONTH BY MONTH (median across rows of the same group in a month; first 6 groups by capture)

#### LGBM_VALUE / NYAM / VALUE-RUN / HOLD+TIGHTEN / 6M / HIGH
| month | CAPTURE | worst day | largest loss | days below half | +50% then full stop | income | vs engine |
|---|---|---|---|---|---|---|---|
| MONTH_2026-06 | -0.001 | -15576 | -9759 | 14 | 0 | 143267 | -345 |
| MONTH_2026-07 | 0.046 | -11754 | -9599 | 8 | 0 | 164724 | 22923 |
| MONTH_2026-08 | 0.016 | -20371 | -9639 | 16 | 0 | 32205 | 9152 |
| MONTH_2026-09 | 0.034 | -23005 | -9639 | 12 | 0 | 32827 | 17005 |
| MONTH_2026-10 | 0.025 | -16669 | -9619 | 13 | 0 | 10023 | 12929 |
| MONTH_2026-11 | 0.022 | -10120 | -9599 | 11 | 0 | 54941 | 8279 |
| MONTH_2026-12 | -0.019 | -4179 | -5355 | 1 | 0 | -1608 | -380 |

#### LGBM_VALUE / NYAM / VALUE-RUN / HOLD+TIGHTEN / EXP / HIGH
| month | CAPTURE | worst day | largest loss | days below half | +50% then full stop | income | vs engine |
|---|---|---|---|---|---|---|---|
| MONTH_2026-02 | 0.005 | -18610 | -9639 | 14 | 0 | 67606 | 2571 |
| MONTH_2026-03 | 0.020 | -28618 | -9639 | 15 | 0 | -48363 | 13164 |
| MONTH_2026-04 | -0.012 | -15360 | -9619 | 12 | 0 | 14766 | -5710 |
| MONTH_2026-05 | 0.029 | -14547 | -9579 | 13 | 0 | 82522 | 15934 |
| MONTH_2026-06 | -0.001 | -15576 | -9759 | 14 | 0 | 143267 | -345 |
| MONTH_2026-07 | 0.044 | -11754 | -9599 | 8 | 0 | 163865 | 22064 |
| MONTH_2026-08 | 0.015 | -20371 | -9639 | 16 | 0 | 31640 | 8587 |
| MONTH_2026-09 | 0.029 | -23005 | -9639 | 12 | 0 | 30267 | 14445 |
| MONTH_2026-10 | 0.026 | -18324 | -9619 | 13 | 0 | 10253 | 13159 |
| MONTH_2026-11 | 0.017 | -10120 | -9599 | 11 | 0 | 52827 | 6165 |
| MONTH_2026-12 | -0.019 | -4179 | -5355 | 1 | 0 | -1608 | -380 |

#### LGBM_VALUE / NYAM / VALUE-RUN / HOLD+TIGHTEN / 6M / MEDIUM
| month | CAPTURE | worst day | largest loss | days below half | +50% then full stop | income | vs engine |
|---|---|---|---|---|---|---|---|
| MONTH_2026-06 | 0.011 | -17121 | -9759 | 13 | 0 | 150021 | 6409 |
| MONTH_2026-07 | 0.041 | -11799 | -9599 | 9 | 0 | 162620 | 20819 |
| MONTH_2026-08 | 0.010 | -20371 | -9639 | 16 | 0 | 28832 | 5779 |
| MONTH_2026-09 | 0.035 | -21990 | -9639 | 12 | 0 | 33492 | 17670 |
| MONTH_2026-10 | 0.016 | -16669 | -9619 | 13 | 0 | 5414 | 8320 |
| MONTH_2026-11 | 0.016 | -10120 | -9599 | 11 | 0 | 52576 | 5914 |
| MONTH_2026-12 | 0.000 | -3799 | -5355 | 1 | 0 | -1228 | 0 |

#### LGBM_VALUE / NYAM / VALUE-RUN / HOLD+TIGHTEN / EXP / MEDIUM
| month | CAPTURE | worst day | largest loss | days below half | +50% then full stop | income | vs engine |
|---|---|---|---|---|---|---|---|
| MONTH_2026-02 | -0.003 | -18560 | -9639 | 14 | 0 | 63421 | -1614 |
| MONTH_2026-03 | 0.015 | -28618 | -9639 | 16 | 0 | -51609 | 9918 |
| MONTH_2026-04 | 0.013 | -15360 | -9619 | 12 | 0 | 26561 | 6085 |
| MONTH_2026-05 | 0.016 | -14547 | -9579 | 13 | 0 | 75432 | 8844 |
| MONTH_2026-06 | 0.011 | -17121 | -9759 | 13 | 0 | 150021 | 6409 |
| MONTH_2026-07 | 0.047 | -11799 | -9599 | 9 | 0 | 165501 | 23700 |
| MONTH_2026-08 | 0.016 | -20371 | -9639 | 16 | 0 | 32111 | 9058 |
| MONTH_2026-09 | 0.033 | -21990 | -9639 | 12 | 0 | 32522 | 16700 |
| MONTH_2026-10 | 0.024 | -16669 | -9619 | 13 | 0 | 9268 | 12174 |
| MONTH_2026-11 | 0.023 | -10120 | -9599 | 12 | 0 | 55066 | 8404 |
| MONTH_2026-12 | 0.000 | -3799 | -5355 | 1 | 0 | -1228 | 0 |

#### LGBM_VALUE / NYAM / VALUE-RUN / HOLD+TIGHTEN / 6M / LOW
| month | CAPTURE | worst day | largest loss | days below half | +50% then full stop | income | vs engine |
|---|---|---|---|---|---|---|---|
| MONTH_2026-06 | 0.005 | -17121 | -9759 | 13 | 0 | 146627 | 3015 |
| MONTH_2026-07 | 0.021 | -11799 | -9599 | 10 | 0 | 152191 | 10390 |
| MONTH_2026-08 | 0.001 | -21576 | -9639 | 16 | 0 | 23862 | 809 |
| MONTH_2026-09 | 0.016 | -21990 | -9639 | 12 | 0 | 24077 | 8255 |
| MONTH_2026-10 | 0.013 | -16669 | -9619 | 13 | 0 | 3869 | 6775 |
| MONTH_2026-11 | 0.022 | -10120 | -9599 | 11 | 0 | 54752 | 8090 |
| MONTH_2026-12 | 0.000 | -3799 | -5355 | 1 | 0 | -1228 | 0 |

#### LGBM_HAZARD / NYAM / M-RUN / HOLD+TAKE_ALL / 6M / LOW
| month | CAPTURE | worst day | largest loss | days below half | +50% then full stop | income | vs engine |
|---|---|---|---|---|---|---|---|
| MONTH_2026-06 | -0.025 | -16067 | -9759 | 12 | 0 | 128396 | -15216 |
| MONTH_2026-07 | 0.028 | -13196 | -9599 | 9 | 0 | 156086 | 14285 |
| MONTH_2026-08 | 0.012 | -21686 | -9639 | 16 | 0 | 29990 | 6937 |
| MONTH_2026-09 | -0.011 | -22870 | -9639 | 12 | 0 | 10089 | -5733 |
| MONTH_2026-10 | 0.017 | -16722 | -9619 | 13 | 0 | 5722 | 8628 |
| MONTH_2026-11 | 0.027 | -9800 | -9599 | 12 | 0 | 56634 | 9972 |
| MONTH_2026-12 | -0.046 | -2944 | -5355 | 2 | 0 | -2139 | -911 |

## 5. THE DIAL TABLE (LOW = the surest 5 percent, MEDIUM = 10, HIGH = 20; per action: acts per week, capture, the four numbers, income, last 8 weeks unseen)
| action / target | dial | threshold | acts per week (mean) | CAPTURE (median) | worst day (median) | largest loss (min) | days below half (median) | +50% then full stop (sum) | income (sum) | vs engine (sum) | weeks | last 8 weeks unseen: capture (median) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cut60 | LOW | 0.869489497734427 | 4.0 | -0.00 | -34685 | -13638 | 7 | 0 | 3928236 | -123296 | 12 | -0.00 |
| cut60 | MEDIUM | 0.7934372068049004 | 7.4 | -0.00 | -35066 | -10063 | 7 | 0 | 3904017 | -147515 | 12 | -0.00 |
| run60 | LOW | 0.8822423360354805 | 1.9 | 0.00 | -36140 | -10063 | 6 | 0 | 4030588 | -20944 | 12 | 0.00 |
| run60 | MEDIUM | 0.8547008505881428 | 0.1 | 0.00 | -36140 | -10063 | 6 | 0 | 4055496 | 3964 | 12 | 0.00 |
