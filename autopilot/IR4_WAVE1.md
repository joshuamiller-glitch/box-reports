# IR4_WAVE1 (W-IR4, inverted-R track on the other instruments, order 2004Z item 2; refreshed 28 Nov 21:06Z)
Research only. Nothing bought. Own book per instrument: own tick size, tick value, fee (FEES.md standard $4.84 RT, 6E $5.30; others PROXY: flagged), bars and brackets scaled to the instrument. Engine = the IR2 core (code/ir2/IR2_core.py, reused unchanged: bars built from prints, limit = filled only when price TRADES THROUGH by one tick, market fills estimated from the print aggressor side, exit orders delayed, 30-minute time exit as the management layer), extended only to log per-day P&L and full stops (code/ir4/IR4_core.py, IR4_run.py).
GRIDS: V = volatility-scaled (NQ points -> this instrument by the ratio of mean absolute 5-minute move over 2025-05..2026-10, floor 2 ticks for target and bars, 12 for stop; coarse-tick markets (ZN ZB 6J 6E) get 2,3,4 tick targets); K = fixed ticks (target 4/8/12, stop 48/96/144, bars 4/8/16), run where noted. Bars: uni-renko, classic renko, range, volume at 3 sizes each (12 configs); triggers fade-3, fade-4, continuation-3; targets 3 x stops 3 (stop >= 3 x target); entry orders: market, stop-market, limit at close, limit 0.5 brick pull-back, stop-limit +0/+2/+4 ticks; delays 0 / 150 / 500 ms. = 6,804 cells per instrument per grid (the TRIAL COUNT for the multiple-testing charge; stated before scoring).
FOLDS: fold A = first half of the months held, fold B = second half (NOT the NQ folds: tbbo instruments hold only 2025-05..2026-11, so A = 2025-05..2026-01, B = 2026-02..2026-11). QUALIFIES = net after slippage and fees > 0, fold A > 0, fold B > 0, last 6 months > 0, >= 55% months positive, >= 100 fills. Slippage is its own column (measured basis = print-aggressor estimator; conservative stress shown as an extra column in the CSV files only).
LUCK CHARGE: (1) 6,804 cells per instrument and grid; with ~100-600 fills per cell a handful of cells will pass the gate by chance. (2) SAME-DAY NULL: the same bars, same signal times, SIDE RANDOMISED (6 worlds) for the market / limit-0 / stop-limit-0 cells at 150 ms (972 cells per world); the null statistic is the best min(fold A, fold B) net over those cells in each world; p = (1 + worlds with null best >= real best) / 7. With 6 worlds the smallest possible p is 0.14: a p below 0.2 is the best this wave can show, a real test needs more worlds (queued for wave 2).

## 1. Summary per instrument (one row per grid)
| instrument grid | window | cells | net>0 | A>0 and B>0 | QUALIFY | null p (same-day random side) | best cell (qualifier by net/maxDD, else least-bad net) |
|---|---|---|---|---|---|---|---|
| NQ V | 202605..202607 (3 mo, 3/6 done) | 6804 | 508 | 11 | 11 | 0.86 | vol600 fade4 T60 S600 mkt 500ms |
| ES V | 202505..202506 (2 mo, 2/18 done) | 6804 | 2 | 1 | 1 | 1.00 | rg2 fade3 T11 S111 stplim2 150ms |
| RTY V | 202505..202511 (7 mo, 7/18 done) | 6804 | 558 | 0 | 0 | 0.71 | cr10 fade4 T16 S94 stplim2 150ms (NO qualifier: least-bad) |
| YM V | 202505..202602 (10 mo, 10/19 done) | 6804 | 306 | 13 | 3 | 0.14 | vol25 fade4 T19 S189 stplim0 0ms |
| CL V | 202302..202308 (7 mo, 7/45 done) | 6804 | 111 | 0 | 0 | 1.00 | cr8 fade4 T11 S69 stplim0 500ms (NO qualifier: least-bad) |
| CL V_w18 | 202505..202510 (6 mo, 6/18 done) | 6804 | 194 | 0 | 0 | 1.00 | cr8 cont3 T11 S115 stpmkt 150ms (NO qualifier: least-bad) |
| GC V | 202302..202404 (15 mo, 15/45 done) | 6804 | 938 | 114 | 67 | 1.00 | cr22 cont3 T34 S202 stpmkt 0ms |
| GC V_w18 | 202505..202509 (5 mo, 5/18 done) | 6804 | 1040 | 85 | 74 | 1.00 | ur22 fade4 T13 S336 stplim0 0ms |
| ZN V | 202302..202506 (29 mo, 29/45 done) | 6804 | 7 | 0 | 0 | 1.00 | rg3 fade4 T4 S24 lim05 150ms (NO qualifier: least-bad) |
| ZN V_w18 | 202505..202610 (18 mo, 18/18 done) | 6804 | 99 | 0 | 0 | 1.00 | vol435 fade4 T3 S17 lim0 0ms (NO qualifier: least-bad) |
| ZB K | 202505..202611 (19 mo, 19/19 done) | 5481 | 1176 | 0 | 0 | 0.71 | cr4 fade4 T12 S48 lim0 150ms (NO qualifier: least-bad) |
| ZB V | 202505..202611 (19 mo, 19/19 done) | 6804 | 252 | 0 | 0 | 1.00 | ur4 fade4 T4 S12 lim0 0ms (NO qualifier: least-bad) |
| 6E V | 202505..202610 (18 mo, 18/19 done) | 6804 | 120 | 0 | 0 | 1.00 | rg4 fade4 T5 S48 stplim0 500ms (NO qualifier: least-bad) |
| 6J K | 202505..202611 (19 mo, 19/19 done) | 6804 | 247 | 14 | 4 | 0.86 | cr8 fade4 T12 S48 lim05 0ms |
| 6J V | 202505..202611 (19 mo, 19/19 done) | 6804 | 59 | 0 | 0 | 1.00 | rg4 fade4 T4 S12 stplim0 500ms (NO qualifier: least-bad) |
| NKD K | 202505..202611 (19 mo, 19/19 done) | 6804 | 22 | 13 | 4 | 0.29 | cr16 fade4 T12 S144 stplim2 0ms |
| NKD V | 202505..202611 (19 mo, 19/19 done) | 6804 | 0 | 0 | 0 | 0.71 | rg7 fade4 T10 S30 stplim0 500ms (NO qualifier: least-bad) |

## 2. The best cell per instrument, slippage as its own column (all $, 1 lot of the instrument, whole window)
| instrument grid | fills | fill rate | win % | full stops / 100 | income BEFORE slippage | slippage $ | slippage % of gross | commissions $ | income AFTER slippage and fees | net at fees x2 | max DD $ | largest loss $ | fold A $ | fold B $ | last 6 mo $ | missed signals | missed value (market at 0 ms) $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NQ V | 2694 | 100.0% | 81.7 | 2.56 | 96105 | 9340 | 10 | 13039 | 73726 | 60687 | 22485 | 3030 | 12442 | 61284 | 73726 | 0 | 0 |
| ES V | 2705 | 46.1% | 72.8 | 1.29 | 23562 | 8675 | 37 | 13092 | 1795 | -11297 | 15439 | 1405 | 1552 | 244 | 1795 | 3166 | -103400 |
| RTY V | 1545 | 34.5% | 80.5 | 8.35 | 12910 | 2960 | 23 | 7478 | 2472 | -5006 | 6182 | 490 | -3769 | 6242 | 4623 | 2938 | -108840 |
| YM V | 484 | 1.5% | 85.5 | 3.31 | 8045 | 130 | 2 | 2343 | 5572 | 3230 | 4765 | 955 | 3303 | 2269 | 2413 | 32653 | -310050 |
| CL V | 576 | 23.6% | 76.9 | 6.42 | 3820 | 530 | 14 | 2788 | 502 | -2286 | 6224 | 705 | 2173 | -1671 | 1063 | 1861 | -66920 |
| CL V_w18 | 573 | 24.7% | 75.0 | 1.57 | 4760 | 4150 | 87 | 2773 | -2163 | -4937 | 8639 | 1165 | 1024 | -3187 | -2163 | 1743 | -72130 |
| GC V | 136 | 11.6% | 71.3 | 0.74 | 14340 | 330 | 2 | 658 | 13352 | 12694 | 2483 | 2025 | 1378 | 11974 | 10963 | 1036 | -48090 |
| GC V_w18 | 234 | 16.9% | 92.3 | 0.00 | 15230 | 80 | 1 | 1133 | 14017 | 12885 | 2683 | 1465 | 11256 | 2762 | 14017 | 1153 | -55420 |
| ZN V | 389 | 18.7% | 73.5 | 5.91 | 2938 | 578 | 20 | 1883 | 477 | -1406 | 2757 | 395 | -630 | 1107 | 689 | 1692 | -9766 |
| ZN V_w18 | 101 | 30.1% | 52.5 | 0.99 | -406 | 344 |  | 489 | -1239 | -1728 | 1413 | 270 | -751 | -488 | -240 | 234 | -3594 |
| ZB K | 100 | 33.9% | 48.0 | 0.00 | 1656 | 1000 | 60 | 484 | 172 | -312 | 1628 | 849 | 537 | -365 | 783 | 195 | -3562 |
| ZB V | 103 | 32.1% | 55.3 | 6.80 | 812 | 500 | 62 | 499 | -186 | -685 | 1901 | 380 | -463 | 277 | 1081 | 218 | -3312 |
| 6E V | 1569 | 17.6% | 76.6 | 2.93 | -3475 | 1119 |  | 8316 | -12909 | -21225 | 14665 | 324 | -6736 | -6174 | -2169 | 7357 | -91688 |
| 6J K | 254 | 24.5% | 74.0 | 9.45 | 3325 | 150 | 5 | 1229 | 1946 | 716 | 943 | 305 | 1775 | 171 | 25 | 783 | 1475 |
| 6J V | 731 | 13.9% | 68.9 | 26.95 | -2725 | 231 |  | 3538 | -6494 | -10032 | 6535 | 167 | -3786 | -2709 | -1690 | 4514 | -46700 |
| NKD K | 138 | 6.3% | 82.6 | 1.45 | 13550 | 4475 | 33 | 668 | 8407 | 7739 | 4385 | 3755 | 3693 | 4714 | 2384 | 2039 | -197950 |
| NKD V | 630 | 10.7% | 63.3 | 27.30 | -46850 | 10000 |  | 3049 | -59899 | -62948 | 61662 | 1030 | -11033 | -48866 | -29953 | 5247 | -394025 |

## 3. Qualifying cells (top 6 per instrument and grid by net / max DD), if any
**NQ V**
| cell | fills | win % | stops/100 | before slip | slippage | fees | after | maxDD | A | B | L6M |
|---|---|---|---|---|---|---|---|---|---|---|---|
| vol600 fade4 T60 S600 mkt 500ms | 2694 | 81.7 | 2.56 | 96105 | 9340 | 13039 | 73726 | 22485 | 12442 | 61284 | 73726 |
| vol600 fade4 T60 S600 mkt 150ms | 2691 | 81.8 | 2.60 | 96175 | 10300 | 13024 | 72851 | 22881 | 12375 | 60475 | 72851 |
| vol600 fade4 T60 S600 mkt 0ms | 2679 | 81.5 | 2.80 | 75175 | 7585 | 12966 | 54624 | 25706 | 3696 | 50928 | 54624 |
| vol600 fade4 T24 S600 mkt 150ms | 3224 | 91.5 | 1.18 | 47030 | 9965 | 15604 | 21461 | 18530 | 1026 | 20435 | 21461 |
| ur24 fade4 T60 S600 stpmkt 500ms | 4414 | 82.1 | 3.44 | 88875 | 37125 | 21364 | 30386 | 30003 | 24782 | 5605 | 30386 |
| ur24 fade4 T60 S600 stplim4 500ms | 4357 | 82.0 | 3.51 | 73280 | 24955 | 21088 | 27237 | 29690 | 17991 | 9246 | 27237 |

**ES V**
| cell | fills | win % | stops/100 | before slip | slippage | fees | after | maxDD | A | B | L6M |
|---|---|---|---|---|---|---|---|---|---|---|---|
| rg2 fade3 T11 S111 stplim2 150ms | 2705 | 72.8 | 1.29 | 23562 | 8675 | 13092 | 1795 | 15439 | 1552 | 244 | 1795 |

**YM V**
| cell | fills | win % | stops/100 | before slip | slippage | fees | after | maxDD | A | B | L6M |
|---|---|---|---|---|---|---|---|---|---|---|---|
| vol25 fade4 T19 S189 stplim0 0ms | 484 | 85.5 | 3.31 | 8045 | 130 | 2343 | 5572 | 4765 | 3303 | 2269 | 2413 |
| vol25 fade4 T19 S189 stplim0 150ms | 478 | 85.1 | 3.35 | 6945 | 135 | 2314 | 4496 | 4825 | 2508 | 1989 | 2127 |
| vol25 fade4 T19 S189 stplim0 500ms | 475 | 85.1 | 3.37 | 6660 | 130 | 2299 | 4231 | 4800 | 2382 | 1849 | 1987 |

**GC V**
| cell | fills | win % | stops/100 | before slip | slippage | fees | after | maxDD | A | B | L6M |
|---|---|---|---|---|---|---|---|---|---|---|---|
| cr22 cont3 T34 S202 stpmkt 0ms | 136 | 71.3 | 0.74 | 14340 | 330 | 658 | 13352 | 2483 | 1378 | 11974 | 10963 |
| cr22 cont3 T34 S202 stplim4 0ms | 136 | 71.3 | 0.74 | 14340 | 330 | 658 | 13352 | 2483 | 1378 | 11974 | 10963 |
| cr22 cont3 T34 S202 stplim2 0ms | 135 | 71.1 | 0.74 | 13960 | 290 | 653 | 13017 | 2483 | 1043 | 11974 | 10963 |
| cr22 cont3 T34 S202 stplim0 0ms | 133 | 70.7 | 0.75 | 13190 | 170 | 644 | 12376 | 2473 | 1053 | 11324 | 10313 |
| cr22 cont3 T34 S336 stpmkt 0ms | 136 | 71.3 | 0.74 | 13000 | 340 | 658 | 12002 | 3375 | 1378 | 10624 | 9613 |
| cr22 cont3 T34 S336 stplim4 0ms | 136 | 71.3 | 0.74 | 13000 | 340 | 658 | 12002 | 3375 | 1378 | 10624 | 9613 |

**GC V_w18**
| cell | fills | win % | stops/100 | before slip | slippage | fees | after | maxDD | A | B | L6M |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ur22 fade4 T13 S336 stplim0 0ms | 234 | 92.3 | 0.00 | 15230 | 80 | 1133 | 14017 | 2683 | 11256 | 2762 | 14017 |
| ur22 fade4 T13 S336 stplim0 150ms | 224 | 92.0 | 0.00 | 13910 | -30 | 1084 | 12856 | 2933 | 10129 | 2726 | 12856 |
| ur22 fade4 T13 S336 stplim0 500ms | 217 | 91.7 | 0.00 | 12460 | -40 | 1050 | 11450 | 2669 | 8944 | 2506 | 11450 |
| ur22 fade4 T13 S202 stplim0 0ms | 235 | 92.3 | 0.43 | 14800 | 80 | 1137 | 13583 | 3229 | 11256 | 2327 | 13583 |
| ur22 fade4 T13 S202 stplim0 150ms | 225 | 92.0 | 0.44 | 13480 | -40 | 1089 | 12431 | 3219 | 10129 | 2302 | 12431 |
| ur22 fade4 T13 S202 stplim2 0ms | 249 | 92.0 | 0.80 | 14560 | 1100 | 1205 | 12255 | 3293 | 11472 | 782 | 12255 |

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


Files: outputs/ir4/IR4_res_<SYM>_<GRID>.npz (raw accumulators incl. daily P&L and full-stop days), IR4_cells_<SYM>_<GRID>.csv (every cell, every column), IR4_corr_vs_NQ.csv, IR4_quotes.json; code/ir4/*.py.
