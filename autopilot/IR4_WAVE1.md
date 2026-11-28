# IR4_WAVE1 (W-IR4, inverted-R track on the other instruments, order 2004Z item 2; refreshed 28 Nov 22:31Z)
Research only. Nothing bought. Own book per instrument: own tick size, tick value, fee (FEES.md standard $4.84 RT, 6E $5.30; others PROXY: flagged), bars and brackets scaled to the instrument. Engine = the IR2 core (code/ir2/IR2_core.py, reused unchanged: bars built from prints, limit = filled only when price TRADES THROUGH by one tick, market fills estimated from the print aggressor side, exit orders delayed, 30-minute time exit as the management layer), extended only to log per-day P&L and full stops (code/ir4/IR4_core.py, IR4_run.py).
GRIDS: V = volatility-scaled (NQ points -> this instrument by the ratio of mean absolute 5-minute move over 2025-05..2026-10, floor 2 ticks for target and bars, 12 for stop; coarse-tick markets (ZN ZB 6J 6E) get 2,3,4 tick targets); K = fixed ticks (target 4/8/12, stop 48/96/144, bars 4/8/16), run where noted. Bars: uni-renko, classic renko, range, volume at 3 sizes each (12 configs); triggers fade-3, fade-4, continuation-3; targets 3 x stops 3 (stop >= 3 x target); entry orders: market, stop-market, limit at close, limit 0.5 brick pull-back, stop-limit +0/+2/+4 ticks; delays 0 / 150 / 500 ms. = 6,804 cells per instrument per grid (the TRIAL COUNT for the multiple-testing charge; stated before scoring).
FOLDS: fold A = first half of the months held, fold B = second half (NOT the NQ folds: tbbo instruments hold only 2025-05..2026-11, so A = 2025-05..2026-01, B = 2026-02..2026-11). QUALIFIES = net after slippage and fees > 0, fold A > 0, fold B > 0, last 6 months > 0, >= 55% months positive, >= 100 fills. Slippage is its own column (measured basis = print-aggressor estimator; conservative stress shown as an extra column in the CSV files only).
LUCK CHARGE: (1) 6,804 cells per instrument and grid; with ~100-600 fills per cell a handful of cells will pass the gate by chance. (2) SAME-DAY NULL: the same bars, same signal times, SIDE RANDOMISED (6 worlds) for the market / limit-0 / stop-limit-0 cells at 150 ms (972 cells per world); the null statistic is the best min(fold A, fold B) net over those cells in each world; p = (1 + worlds with null best >= real best) / 7. With 6 worlds the smallest possible p is 0.14: a p below 0.2 is the best this wave can show, a real test needs more worlds (queued for wave 2).

## 1. Summary per instrument (one row per grid)
| instrument grid | window | cells | net>0 | A>0 and B>0 | QUALIFY | null p (same-day random side) | best cell (qualifier by net/maxDD, else least-bad net) |
|---|---|---|---|---|---|---|---|
| NQ V | 202605..202610 (6 mo, 6/6 done) | 6804 | 535 | 58 | 48 | 1.00 | vol150 fade4 T60 S360 lim05 150ms |
| ES V | 202505..202511 (7 mo, 7/18 done) | 6804 | 0 | 0 | 0 | 1.00 | rg7 fade3 T11 S111 stplim0 0ms (NO qualifier: least-bad) |
| RTY V | 202505..202610 (18 mo, 18/18 done) | 6804 | 358 | 0 | 0 | 0.14 | vol98 cont3 T6 S157 lim05 0ms (NO qualifier: least-bad) |
| YM V | 202505..202611 (19 mo, 19/19 done) | 6804 | 19 | 12 | 8 | 0.14 | vol25 fade4 T19 S189 stplim2 0ms |
| CL V | 202302..202410 (21 mo, 21/45 done) | 6804 | 172 | 0 | 0 | 1.00 | cr8 fade4 T8 S115 stplim0 500ms (NO qualifier: least-bad) |
| CL V_w18 | 202505..202606 (14 mo, 14/18 done) | 6804 | 295 | 0 | 0 | 1.00 | vol103 cont3 T8 S69 lim05 0ms (NO qualifier: least-bad) |
| GC V | 202302..202510 (33 mo, 33/45 done) | 6804 | 704 | 98 | 17 | 0.86 | ur22 fade4 T13 S336 stplim2 0ms |
| GC V_w18 | 202505..202610 (18 mo, 18/18 done) | 6804 | 159 | 0 | 0 | 0.14 | vol92 fade4 T34 S336 stpmkt 500ms (NO qualifier: least-bad) |
| ZN V | 202302..202610 (45 mo, 45/45 done) | 6804 | 0 | 0 | 0 | 1.00 | ur4 fade4 T3 S24 stplim0 150ms (NO qualifier: least-bad) |
| ZN V_w18 | 202505..202610 (18 mo, 18/18 done) | 6804 | 99 | 0 | 0 | 1.00 | vol435 fade4 T3 S17 lim0 0ms (NO qualifier: least-bad) |
| ZB K | 202505..202611 (19 mo, 19/19 done) | 5481 | 1176 | 0 | 0 | 0.71 | cr4 fade4 T12 S48 lim0 150ms (NO qualifier: least-bad) |
| ZB V | 202505..202611 (19 mo, 19/19 done) | 6804 | 252 | 0 | 0 | 1.00 | ur4 fade4 T4 S12 lim0 0ms (NO qualifier: least-bad) |
| 6E V | 202505..202611 (19 mo, 19/19 done) | 6804 | 120 | 0 | 0 | 1.00 | rg4 fade4 T5 S48 stplim0 500ms (NO qualifier: least-bad) |
| 6J K | 202505..202611 (19 mo, 19/19 done) | 6804 | 247 | 14 | 4 | 0.86 | cr8 fade4 T12 S48 lim05 0ms |
| 6J V | 202505..202611 (19 mo, 19/19 done) | 6804 | 59 | 0 | 0 | 1.00 | rg4 fade4 T4 S12 stplim0 500ms (NO qualifier: least-bad) |
| NKD K | 202505..202611 (19 mo, 19/19 done) | 6804 | 22 | 13 | 4 | 0.29 | cr16 fade4 T12 S144 stplim2 0ms |
| NKD V | 202505..202611 (19 mo, 19/19 done) | 6804 | 0 | 0 | 0 | 0.71 | rg7 fade4 T10 S30 stplim0 500ms (NO qualifier: least-bad) |

## 2. The best cell per instrument, slippage as its own column (all $, 1 lot of the instrument, whole window)
| instrument grid | fills | fill rate | win % | full stops / 100 | income BEFORE slippage | slippage $ | slippage % of gross | commissions $ | income AFTER slippage and fees | net at fees x2 | max DD $ | largest loss $ | fold A $ | fold B $ | last 6 mo $ | missed signals | missed value (market at 0 ms) $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NQ V | 909 | 3.3% | 84.0 | 9.68 | 31240 | 525 | 2 | 4400 | 26315 | 21916 | 13962 | 1830 | 22366 | 3949 | 26315 | 26402 | 212965 |
| ES V | 3178 | 26.5% | 79.4 | 2.64 | 7725 | 3025 | 39 | 15382 | -10682 | -26063 | 15952 | 1405 | -1152 | -9529 | -12412 | 8806 | -382338 |
| RTY V | 114 | 0.2% | 95.6 | 3.51 | -455 | 15 |  | 552 | -1022 | -1574 | 2330 | 800 | 780 | -1802 | -554 | 62908 | -426865 |
| YM V | 1479 | 2.3% | 84.4 | 3.31 | 23385 | 5340 | 23 | 7158 | 10887 | 3728 | 4717 | 1010 | 7141 | 3746 | 1045 | 61727 | -646970 |
| CL V | 1452 | 22.3% | 80.8 | 0.96 | -1800 | 1300 |  | 7028 | -10128 | -17155 | 14349 | 1165 | 1017 | -11145 | -11066 | 5062 | -147460 |
| CL V_w18 | 146 | 0.3% | 89.0 | 10.96 | -640 | 150 |  | 707 | -1497 | -2203 | 3716 | 745 | 150 | -1647 | -1647 | 46608 | -555630 |
| GC V | 1219 | 21.7% | 90.4 | 0.74 | 28250 | 6340 | 22 | 5900 | 16010 | 10110 | 7668 | 3385 | 2832 | 13178 | 11896 | 4387 | -163430 |
| GC V_w18 | 344 | 0.9% | 88.7 | 7.56 | 14600 | 13130 | 90 | 1665 | -195 | -1860 | 29106 | 3465 | 13549 | -13744 | -2207 | 36195 | -427970 |
| ZN V | 197 | 14.0% | 79.2 | 2.54 | 875 | 234 | 27 | 953 | -313 | -1266 | 1814 | 380 | 340 | -652 | -397 | 1213 | -24328 |
| ZN V_w18 | 101 | 30.1% | 52.5 | 0.99 | -406 | 344 |  | 489 | -1239 | -1728 | 1413 | 270 | -751 | -488 | -240 | 234 | -3594 |
| ZB K | 100 | 33.9% | 48.0 | 0.00 | 1656 | 1000 | 60 | 484 | 172 | -312 | 1628 | 849 | 537 | -365 | 783 | 195 | -3562 |
| ZB V | 103 | 32.1% | 55.3 | 6.80 | 812 | 500 | 62 | 499 | -186 | -685 | 1901 | 380 | -463 | 277 | 1081 | 218 | -3312 |
| 6E V | 1598 | 17.5% | 76.5 | 2.94 | -3612 | 1150 |  | 8469 | -13232 | -21701 | 14665 | 324 | -6674 | -6558 | -2590 | 7518 | -94062 |
| 6J K | 254 | 24.5% | 74.0 | 9.45 | 3325 | 150 | 5 | 1229 | 1946 | 716 | 943 | 305 | 1775 | 171 | 25 | 783 | 1475 |
| 6J V | 731 | 13.9% | 68.9 | 26.95 | -2725 | 231 |  | 3538 | -6494 | -10032 | 6535 | 167 | -3786 | -2709 | -1690 | 4514 | -46700 |
| NKD K | 138 | 6.3% | 82.6 | 1.45 | 13550 | 4475 | 33 | 668 | 8407 | 7739 | 4385 | 3755 | 3693 | 4714 | 2384 | 2039 | -197950 |
| NKD V | 630 | 10.7% | 63.3 | 27.30 | -46850 | 10000 |  | 3049 | -59899 | -62948 | 61662 | 1030 | -11033 | -48866 | -29953 | 5247 | -394025 |

## 3. Qualifying cells (top 6 per instrument and grid by net / max DD), if any
**NQ V**
| cell | fills | win % | stops/100 | before slip | slippage | fees | after | maxDD | A | B | L6M |
|---|---|---|---|---|---|---|---|---|---|---|---|
| vol150 fade4 T60 S360 lim05 150ms | 909 | 84.0 | 9.68 | 31240 | 525 | 4400 | 26315 | 13962 | 22366 | 3949 | 26315 |
| vol150 fade4 T60 S360 lim05 0ms | 918 | 84.0 | 9.80 | 29740 | 440 | 4443 | 24857 | 13452 | 22137 | 2720 | 24857 |
| ur24 fade4 T60 S600 stplim4 500ms | 6873 | 79.9 | 2.76 | 111015 | 35860 | 33265 | 41890 | 29690 | 27237 | 14653 | 41890 |
| ur24 fade4 T60 S600 stpmkt 500ms | 6931 | 80.0 | 2.71 | 126550 | 51580 | 33546 | 41424 | 30003 | 30386 | 11038 | 41424 |
| vol150 fade4 T40 S360 lim05 0ms | 945 | 88.9 | 6.98 | 20870 | 325 | 4574 | 15971 | 11676 | 11026 | 4945 | 15971 |
| vol150 fade4 T40 S360 lim05 150ms | 935 | 88.8 | 7.06 | 18870 | 440 | 4525 | 13905 | 12263 | 9475 | 4429 | 13905 |

**YM V**
| cell | fills | win % | stops/100 | before slip | slippage | fees | after | maxDD | A | B | L6M |
|---|---|---|---|---|---|---|---|---|---|---|---|
| vol25 fade4 T19 S189 stplim2 0ms | 1479 | 84.4 | 3.31 | 23385 | 5340 | 7158 | 10887 | 4717 | 7141 | 3746 | 1045 |
| vol25 fade4 T19 S189 stpmkt 0ms | 1525 | 84.3 | 3.41 | 26200 | 8830 | 7381 | 9989 | 4665 | 6767 | 3222 | 1527 |
| vol25 fade4 T19 S189 stplim2 150ms | 1461 | 84.3 | 3.29 | 22465 | 5335 | 7071 | 10059 | 4837 | 5965 | 4094 | 688 |
| vol25 fade4 T19 S189 stplim2 500ms | 1445 | 84.3 | 3.25 | 22145 | 5260 | 6994 | 9891 | 4842 | 5689 | 4202 | 293 |
| vol25 fade4 T19 S189 stplim4 0ms | 1511 | 84.3 | 3.44 | 23620 | 6980 | 7313 | 9327 | 4665 | 6657 | 2670 | 1511 |
| vol25 fade4 T19 S189 stplim0 0ms | 1257 | 84.2 | 3.50 | 14275 | 430 | 6084 | 7761 | 4765 | 5572 | 2189 | 1377 |

**GC V**
| cell | fills | win % | stops/100 | before slip | slippage | fees | after | maxDD | A | B | L6M |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ur22 fade4 T13 S336 stplim2 0ms | 1219 | 90.4 | 0.74 | 28250 | 6340 | 5900 | 16010 | 7668 | 2832 | 13178 | 11896 |
| ur22 fade4 T22 S336 stplim0 0ms | 1074 | 84.5 | 1.12 | 35820 | 750 | 5198 | 29872 | 14320 | 15 | 29857 | 25960 |
| ur22 fade4 T34 S202 lim05 0ms | 2178 | 74.2 | 5.19 | 64820 | 3530 | 10542 | 50748 | 27462 | 1476 | 49273 | 15078 |
| ur22 fade4 T22 S336 stplim2 150ms | 1108 | 84.2 | 1.08 | 36500 | 6060 | 5363 | 25077 | 13575 | 440 | 24637 | 21834 |
| ur22 fade4 T13 S336 stplim0 0ms | 1147 | 90.2 | 0.78 | 21000 | 530 | 5551 | 14919 | 9441 | 2391 | 12527 | 10813 |
| ur22 fade4 T13 S336 stplim2 150ms | 1185 | 90.2 | 0.76 | 24450 | 5760 | 5735 | 12955 | 8253 | 2561 | 10393 | 10078 |

**6J K**
| cell | fills | win % | stops/100 | before slip | slippage | fees | after | maxDD | A | B | L6M |
|---|---|---|---|---|---|---|---|---|---|---|---|
| cr8 fade4 T12 S48 lim05 0ms | 254 | 74.0 | 9.45 | 3325 | 150 | 1229 | 1946 | 943 | 1775 | 171 | 25 |
| rg8 fade3 T12 S144 stplim0 0ms | 209 | 70.3 | 0.00 | 2462 | 212 | 1012 | 1238 | 1569 | 620 | 619 | 616 |
| rg8 fade3 T12 S144 stplim0 150ms | 200 | 69.5 | 0.00 | 2144 | 250 | 968 | 926 | 1575 | 319 | 607 | 499 |
| rg8 fade3 T12 S144 stplim0 500ms | 193 | 68.4 | 0.00 | 1550 | 269 | 934 | 347 | 1581 | 21 | 326 | 359 |

**NKD K**
| cell | fills | win % | stops/100 | before slip | slippage | fees | after | maxDD | A | B | L6M |
|---|---|---|---|---|---|---|---|---|---|---|---|
| cr16 fade4 T12 S144 stplim2 0ms | 138 | 82.6 | 1.45 | 13550 | 4475 | 668 | 8407 | 4385 | 3693 | 4714 | 2384 |
| cr16 fade4 T12 S144 stplim2 500ms | 138 | 82.6 | 1.45 | 13550 | 4925 | 668 | 7957 | 4435 | 3518 | 4439 | 1734 |
| cr16 fade4 T12 S144 stplim2 150ms | 138 | 82.6 | 1.45 | 13550 | 4975 | 668 | 7907 | 4435 | 3518 | 4389 | 1734 |
| cr16 fade4 T12 S144 stpmkt 0ms | 204 | 84.8 | 1.96 | 31925 | 21625 | 987 | 9313 | 9853 | 4283 | 5030 | 36 |

## 4. Movement with NQ (common months only; the instrument cell vs NQ best-net cell and vs the NQ average of limit / stop-limit cells at 150 ms)
| instrument | its cell | qualifying | common days | daily corr vs NQ best | weekly corr vs NQ best | daily corr vs NQ typical | weekly corr vs NQ typical | full-stop days (inst / NQ best / both) | P(NQ stop day given inst stop day) vs NQ base rate | inst P&L on NQ typical 20 worst days $ |
|---|---|---|---|---|---|---|---|---|---|---|
| YM | vol25 fade4 T19 S189 stplim2 d0 | True | 131 | -0.04 | -0.31 | 0.09 | 0.01 | 10 / 63 / 7 | 0.70 vs 0.48 | -1417 |
| 6E | rg4 fade4 T5 S48 stplim0 d500 | False | 131 | -0.15 | -0.56 | 0.15 | 0.34 | 5 / 63 / 4 | 0.80 vs 0.48 | -467 |
| ZB | ur4 fade4 T4 S12 lim0 d0 | False | 131 | 0.06 | 0.28 | -0.12 | -0.11 | 1 / 63 / 1 | 1.00 vs 0.48 | 387 |
| 6J | rg4 fade4 T4 S12 stplim0 d500 | False | 131 | -0.08 | -0.42 | 0.02 | 0.13 | 27 / 63 / 14 | 0.52 vs 0.48 | -173 |
| NKD | rg7 fade4 T10 S30 stplim0 d500 | False | 131 | -0.09 | -0.27 | 0.12 | 0.17 | 56 / 63 / 33 | 0.59 vs 0.48 | -7938 |
| ZN V_w18 | vol435 fade4 T3 S17 lim0 d0 | False | 131 | -0.02 | -0.17 | 0.04 | 0.15 | 0 / 63 / 0 |  vs 0.48 | -29 |

Files: outputs/ir4/IR4_res_<SYM>_<GRID>.npz (raw accumulators incl. daily P&L and full-stop days), IR4_cells_<SYM>_<GRID>.csv (every cell, every column), IR4_corr_vs_NQ.csv, IR4_quotes.json; code/ir4/*.py.
