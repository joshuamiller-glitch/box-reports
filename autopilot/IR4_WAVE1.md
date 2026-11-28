# IR4_WAVE1 (W-IR4, inverted-R track on the other instruments, order 2004Z item 2; refreshed 28 Nov 20:45Z)
Research only. Nothing bought. Own book per instrument: own tick size, tick value, fee (FEES.md standard $4.84 RT, 6E $5.30; others PROXY: flagged), bars and brackets scaled to the instrument. Engine = the IR2 core (code/ir2/IR2_core.py, reused unchanged: bars built from prints, limit = filled only when price TRADES THROUGH by one tick, market fills estimated from the print aggressor side, exit orders delayed, 30-minute time exit as the management layer), extended only to log per-day P&L and full stops (code/ir4/IR4_core.py, IR4_run.py).
GRIDS: V = volatility-scaled (NQ points -> this instrument by the ratio of mean absolute 5-minute move over 2025-05..2026-10, floor 2 ticks for target and bars, 12 for stop; coarse-tick markets (ZN ZB 6J 6E) get 2,3,4 tick targets); K = fixed ticks (target 4/8/12, stop 48/96/144, bars 4/8/16), run where noted. Bars: uni-renko, classic renko, range, volume at 3 sizes each (12 configs); triggers fade-3, fade-4, continuation-3; targets 3 x stops 3 (stop >= 3 x target); entry orders: market, stop-market, limit at close, limit 0.5 brick pull-back, stop-limit +0/+2/+4 ticks; delays 0 / 150 / 500 ms. = 6,804 cells per instrument per grid (the TRIAL COUNT for the multiple-testing charge; stated before scoring).
FOLDS: fold A = first half of the months held, fold B = second half (NOT the NQ folds: tbbo instruments hold only 2025-05..2026-11, so A = 2025-05..2026-01, B = 2026-02..2026-11). QUALIFIES = net after slippage and fees > 0, fold A > 0, fold B > 0, last 6 months > 0, >= 55% months positive, >= 100 fills. Slippage is its own column (measured basis = print-aggressor estimator; conservative stress shown as an extra column in the CSV files only).
LUCK CHARGE: (1) 6,804 cells per instrument and grid; with ~100-600 fills per cell a handful of cells will pass the gate by chance. (2) SAME-DAY NULL: the same bars, same signal times, SIDE RANDOMISED (6 worlds) for the market / limit-0 / stop-limit-0 cells at 150 ms (972 cells per world); the null statistic is the best min(fold A, fold B) net over those cells in each world; p = (1 + worlds with null best >= real best) / 7. With 6 worlds the smallest possible p is 0.14: a p below 0.2 is the best this wave can show, a real test needs more worlds (queued for wave 2).

## 1. Summary per instrument (one row per grid)
| instrument grid | window | cells | net>0 | A>0 and B>0 | QUALIFY | null p (same-day random side) | best cell (qualifier by net/maxDD, else least-bad net) |
|---|---|---|---|---|---|---|---|
| NQ V | 202605..202605 (1 mo, 1/6 done) | 6804 | 985 | 0 | 0 | 1.00 | ur24 fade4 T40 S600 stplim4 0ms (NO qualifier: least-bad) |
| ES V | 202505..202505 (1 mo, 1/18 done) | 6804 | 47 | 0 | 0 | 1.00 | ur4 fade4 T11 S67 stpmkt 500ms (NO qualifier: least-bad) |
| RTY V | 202505..202508 (4 mo, 4/18 done) | 6804 | 354 | 0 | 0 | 0.29 | cr6 cont3 T16 S94 stplim0 150ms (NO qualifier: least-bad) |
| YM V | 202505..202509 (5 mo, 5/19 done) | 6804 | 460 | 55 | 49 | 0.86 | vol25 fade4 T19 S189 stpmkt 0ms |
| CL V | 202302..202304 (3 mo, 3/45 done) | 6804 | 116 | 1 | 1 | 1.00 | ur8 fade3 T11 S69 stplim0 500ms |
| CL V_w18 | 202505..202505 (1 mo, 1/18 done) | 6804 | 333 | 0 | 0 | 1.00 | cr5 cont3 T11 S115 mkt 0ms (NO qualifier: least-bad) |
| GC V | 202302..202310 (9 mo, 9/45 done) | 6804 | 1488 | 317 | 212 | 1.00 | cr22 fade4 T22 S101 lim05 0ms |
| GC V_w18 | 202505..202505 (1 mo, 1/18 done) | 6804 | 1531 | 0 | 0 | 1.00 | ur13 cont3 T22 S336 stplim2 150ms (NO qualifier: least-bad) |
| ZN V | 202302..202401 (12 mo, 12/45 done) | 6804 | 33 | 20 | 20 | 0.43 | ur4 fade4 T2 S24 stpmkt 150ms |
| ZN V_w18 | 202505..202606 (14 mo, 14/18 done) | 6804 | 63 | 0 | 0 | 1.00 | rg3 cont3 T4 S24 stplim0 0ms (NO qualifier: least-bad) |
| ZB V | 202505..202611 (19 mo, 19/19 done) | 6804 | 252 | 0 | 0 | 1.00 | ur4 fade4 T4 S12 lim0 0ms (NO qualifier: least-bad) |
| 6E V | 202505..202509 (5 mo, 5/19 done) | 6804 | 18 | 0 | 0 | 1.00 | rg4 fade4 T5 S48 stplim0 500ms (NO qualifier: least-bad) |
| 6J V | 202505..202607 (15 mo, 15/19 done) | 6804 | 42 | 0 | 0 | 1.00 | rg4 fade4 T4 S12 stplim4 500ms (NO qualifier: least-bad) |
| NKD K | 202505..202611 (19 mo, 19/19 done) | 6804 | 22 | 13 | 4 | 0.29 | cr16 fade4 T12 S144 stplim2 0ms |
| NKD V | 202505..202611 (19 mo, 19/19 done) | 6804 | 0 | 0 | 0 | 0.71 | rg7 fade4 T10 S30 stplim0 500ms (NO qualifier: least-bad) |

## 2. The best cell per instrument, slippage as its own column (all $, 1 lot of the instrument, whole window)
| instrument grid | fills | fill rate | win % | full stops / 100 | income BEFORE slippage | slippage $ | slippage % of gross | commissions $ | income AFTER slippage and fees | net at fees x2 | max DD $ | largest loss $ | fold A $ | fold B $ | last 6 mo $ | missed signals | missed value (market at 0 ms) $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NQ V | 1153 | 49.7% | 87.6 | 1.13 | 51800 | 4890 | 9 | 5581 | 41329 | 35749 | 9236 | 3010 | 41329 | 0 | 41329 | 1165 | -148045 |
| ES V | 1140 | 54.7% | 76.5 | 5.53 | 18325 | 3075 | 17 | 5518 | 9732 | 4215 | 8271 | 842 | 9732 | 0 | 9732 | 946 | -66525 |
| RTY V | 2259 | 40.3% | 73.8 | 4.69 | 14615 | 1240 | 8 | 10934 | 2441 | -8492 | 7535 | 485 | -1119 | 3560 | 2441 | 3347 | -99455 |
| YM V | 201 | 1.4% | 85.1 | 2.49 | 5125 | 950 | 19 | 973 | 3202 | 2229 | 1580 | 965 | 2630 | 572 | 3202 | 14374 | -111830 |
| CL V | 542 | 21.1% | 75.3 | 4.61 | 3680 | 510 | 14 | 2623 | 547 | -2077 | 3537 | 705 | 275 | 271 | 547 | 2025 | -87460 |
| CL V_w18 | 590 | 100.0% | 63.2 | 0.00 | 9140 | 2420 | 26 | 2856 | 3864 | 1009 | 2497 | 545 | 3864 | 0 | 3864 | 0 | 0 |
| GC V | 102 | 29.7% | 79.4 | 4.90 | 7170 | 80 | 1 | 494 | 6596 | 6103 | 1731 | 1015 | 3958 | 2638 | 3122 | 242 | 8860 |
| GC V_w18 | 682 | 34.7% | 80.2 | 0.15 | 26690 | 1710 | 6 | 3301 | 21679 | 18378 | 8214 | 3375 | 21679 | 0 | 21679 | 1286 | -141340 |
| ZN V | 107 | 15.9% | 89.7 | 0.93 | 1438 | 188 | 13 | 518 | 732 | 214 | 454 | 380 | 548 | 184 | 184 | 566 | -13469 |
| ZN V_w18 | 114 | 9.7% | 57.0 | 0.00 | 328 | 359 | 110 | 552 | -583 | -1135 | 1522 | 349 | 740 | -1323 | -894 | 1067 | -19594 |
| ZB V | 103 | 32.1% | 55.3 | 6.80 | 812 | 500 | 62 | 499 | -186 | -685 | 1901 | 380 | -463 | 277 | 1081 | 218 | -3312 |
| 6E V | 696 | 20.2% | 79.6 | 2.87 | -319 | 381 |  | 3689 | -4389 | -8078 | 5882 | 324 | -1811 | -2578 | -4389 | 2748 | -41175 |
| 6J V | 653 | 14.7% | 68.8 | 26.95 | -1744 | 831 |  | 3161 | -5736 | -8896 | 5816 | 92 | -3187 | -2548 | -2281 | 3776 | -38219 |
| NKD K | 138 | 6.3% | 82.6 | 1.45 | 13550 | 4475 | 33 | 668 | 8407 | 7739 | 4385 | 3755 | 3693 | 4714 | 2384 | 2039 | -197950 |
| NKD V | 630 | 10.7% | 63.3 | 27.30 | -46850 | 10000 |  | 3049 | -59899 | -62948 | 61662 | 1030 | -11033 | -48866 | -29953 | 5247 | -394025 |

## 3. Qualifying cells (top 6 per instrument and grid by net / max DD), if any
**YM V**
| cell | fills | win % | stops/100 | before slip | slippage | fees | after | maxDD | A | B | L6M |
|---|---|---|---|---|---|---|---|---|---|---|---|
| vol25 fade4 T19 S189 stpmkt 0ms | 201 | 85.1 | 2.49 | 5125 | 950 | 973 | 3202 | 1580 | 2630 | 572 | 3202 |
| vol25 fade4 T19 S189 stplim0 0ms | 175 | 85.7 | 2.29 | 4205 | 55 | 847 | 3303 | 1629 | 2647 | 656 | 3303 |
| vol25 fade4 T19 S189 stplim4 0ms | 199 | 84.9 | 2.51 | 4775 | 790 | 963 | 3022 | 1580 | 2450 | 572 | 3022 |
| vol25 fade4 T19 S189 stplim2 0ms | 195 | 84.6 | 2.56 | 4200 | 605 | 944 | 2651 | 1596 | 2170 | 482 | 2651 |
| vol25 cont3 T8 S189 stpmkt 150ms | 244 | 94.7 | 0.82 | 4750 | 1095 | 1181 | 2474 | 1642 | 1001 | 1473 | 2474 |
| vol25 cont3 T8 S189 stplim4 150ms | 242 | 94.6 | 0.83 | 4485 | 885 | 1171 | 2429 | 1672 | 991 | 1438 | 2429 |

**CL V**
| cell | fills | win % | stops/100 | before slip | slippage | fees | after | maxDD | A | B | L6M |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ur8 fade3 T11 S69 stplim0 500ms | 542 | 75.3 | 4.61 | 3680 | 510 | 2623 | 547 | 3537 | 275 | 271 | 547 |

**GC V**
| cell | fills | win % | stops/100 | before slip | slippage | fees | after | maxDD | A | B | L6M |
|---|---|---|---|---|---|---|---|---|---|---|---|
| cr22 fade4 T22 S101 lim05 0ms | 102 | 79.4 | 4.90 | 7170 | 80 | 494 | 6596 | 1731 | 3958 | 2638 | 3122 |
| ur22 fade4 T34 S202 lim05 150ms | 106 | 67.9 | 0.94 | 9150 | 190 | 513 | 8447 | 2230 | 6059 | 2388 | 3047 |
| cr22 fade4 T34 S102 lim05 0ms | 102 | 70.6 | 5.88 | 8350 | 190 | 494 | 7666 | 2178 | 5608 | 2058 | 2862 |
| ur22 fade4 T34 S336 lim05 0ms | 114 | 68.4 | 0.00 | 9640 | 210 | 552 | 8878 | 2535 | 5914 | 2964 | 2732 |
| ur22 fade4 T34 S202 lim05 500ms | 103 | 67.0 | 0.97 | 8130 | 150 | 499 | 7481 | 2220 | 5093 | 2388 | 2356 |
| ur22 fade4 T34 S202 lim05 0ms | 119 | 68.1 | 1.68 | 8960 | 300 | 576 | 8084 | 2431 | 5120 | 2964 | 1633 |

**ZN V**
| cell | fills | win % | stops/100 | before slip | slippage | fees | after | maxDD | A | B | L6M |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ur4 fade4 T2 S24 stpmkt 150ms | 107 | 89.7 | 0.93 | 1438 | 188 | 518 | 732 | 454 | 548 | 184 | 184 |
| ur4 fade4 T2 S24 stplim2 150ms | 107 | 89.7 | 0.93 | 1438 | 188 | 518 | 732 | 454 | 548 | 184 | 184 |
| ur4 fade4 T2 S24 stplim4 150ms | 107 | 89.7 | 0.93 | 1438 | 188 | 518 | 732 | 454 | 548 | 184 | 184 |
| ur4 fade4 T2 S24 stplim0 150ms | 106 | 89.6 | 0.94 | 1250 | 31 | 513 | 706 | 454 | 521 | 184 | 184 |
| ur4 fade4 T2 S24 stplim4 500ms | 104 | 89.4 | 0.96 | 1297 | 141 | 503 | 653 | 507 | 468 | 184 | 184 |
| ur4 fade4 T2 S24 stplim2 500ms | 104 | 89.4 | 0.96 | 1297 | 141 | 503 | 653 | 507 | 468 | 184 | 184 |

**NKD K**
| cell | fills | win % | stops/100 | before slip | slippage | fees | after | maxDD | A | B | L6M |
|---|---|---|---|---|---|---|---|---|---|---|---|
| cr16 fade4 T12 S144 stplim2 0ms | 138 | 82.6 | 1.45 | 13550 | 4475 | 668 | 8407 | 4385 | 3693 | 4714 | 2384 |
| cr16 fade4 T12 S144 stplim2 500ms | 138 | 82.6 | 1.45 | 13550 | 4925 | 668 | 7957 | 4435 | 3518 | 4439 | 1734 |
| cr16 fade4 T12 S144 stplim2 150ms | 138 | 82.6 | 1.45 | 13550 | 4975 | 668 | 7907 | 4435 | 3518 | 4389 | 1734 |
| cr16 fade4 T12 S144 stpmkt 0ms | 204 | 84.8 | 1.96 | 31925 | 21625 | 987 | 9313 | 9853 | 4283 | 5030 | 36 |


Files: outputs/ir4/IR4_res_<SYM>_<GRID>.npz (raw accumulators incl. daily P&L and full-stop days), IR4_cells_<SYM>_<GRID>.csv (every cell, every column), IR4_corr_vs_NQ.csv, IR4_quotes.json; code/ir4/*.py.
