# IR4_TRIGGERS (W-IR4, order 2325Z: the NQ books' own trigger families on the other instruments; refreshed 30 Nov 01:43Z)
Research only; nothing bought. Triggers = code/th_grid trig_*.py unchanged (Keltner break/fade, trend ma_ema price/cross, atrchan break_ema/break_ext/fade_ext, avwap-0930 break/fade, swing S/R 5 and 15 break/reject, structure pd/on reject + pd break, profile value-area reject/false-break; 62 parameter sets, evenly sub-sampled from each module GRID; non-native variants only; the FULL trigger pool is the next step). Price given to the modules = ticks/4. Bars built from the instrument's own prints: uni-renko, classic renko, range, volume, dollar, delta, 2 sizes each (sizes = NQ sizes scaled by volatility / volume / dollar ratio). Each trigger is traded WITH its side and AGAINST it (fade); 9 brackets (volatility-scaled ticks, wave-1 grid V); entry orders stop-market, limit at close, stop-limit +2 (distance on activity bars = median bar body, not bar volume); fills by trade-through, 150 ms delay; 30 min time exit; own tick value and fee (FEES.md standard, PROXY outside ES/NQ/6E). Month-by-month runs: indicators restart at each month start (small warm-up loss). Window 2025-05..2026-10 (18 months; A = first 9, B = last 9) for every instrument in this table.
TRIALS per instrument = 12 bar configs x 62 trigger sets x 2 directions x 9 brackets x 3 entries = 40824 cells. LUCK: same-day random-side null (side randomised on the same signals, 4 worlds paired to 2 so that it matches the with/against choice; stop-limit +2 cells): p = (1 + worlds whose best min(A,B) >= the real best) / 3, so the smallest possible p is 0.33: this is a weak luck label, NOT a test; stated as such. QUALIFIES = net after slippage and fees > 0, A > 0, B > 0, last 6 months > 0, >= 55% months positive, >= 100 fills. Ranked by net / max DD.

## 1. Summary
| instrument | window | cells | with >= 100 fills | net > 0 | A>0 and B>0 | QUALIFY | real best min(A,B) $ | null world bests $ | p |
|---|---|---|---|---|---|---|---|---|---|
| YM | 202505..202610 (18/18 mo) | 40824 | 28577 | 447 | 113 | 76 | 2551 | [2578.0, 3559.0] | 1.00 |
| NKD | 202505..202610 (18/18 mo) | 40824 | 27209 | 232 | 13 | 7 | 2323 | [2974.0, 2341.0] | 1.00 |
| 6J | 202505..202610 (18/18 mo) | 40824 | 27017 | 108 | 0 | 0 | -194 | [73.0, 33.0] | n/a (best not positive) |
| 6E | 202505..202610 (18/18 mo) | 40824 | 27379 | 233 | 0 | 0 | -99 | [76.0, 192.0] | n/a (best not positive) |
| ZB | 202505..202610 (18/18 mo) | 40824 | 24858 | 583 | 0 | 0 | -444 | [684.0, 463.0] | n/a (best not positive) |
| ZN | 202505..202610 (18/18 mo) | 40824 | 25248 | 647 | 0 | 0 | -595 | [84.0, 95.0] | n/a (best not positive) |
| CL | 202505..202610 (18/18 mo) | 40824 | 27720 | 452 | 31 | 11 | 2354 | [2536.0, 683.0] | 0.67 |
| GC | 202505..202610 (18/18 mo) | 40824 | 28386 | 1217 | 410 | 270 | 26881 | [20424.0, 20542.0] | 0.33 |
| RTY | 202505..202610 (18/18 mo) | 40824 | 28677 | 382 | 68 | 42 | 2086 | [1520.0, 1675.0] | 0.33 |
| ES | 202505..202610 (18/18 mo) | 40824 | 28557 | 670 | 172 | 117 | 4299 | [6201.0, 4462.0] | 1.00 |

## 2. Best books per instrument (qualifiers first by net/maxDD, else least-bad), slippage its own column, 1 lot, 18 months
| instrument | cell | fills | win % | full stops/100 | income BEFORE slippage | slippage | fees | income AFTER | maxDD | A | B | L6M | daily corr build | daily corr NQ sleeve | weekly corr build | P&L on build worst-20 days (build lost) | neg of 20 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| YM | cr13 structure_level/pd_reject#1 with  T8 S189 stpmkt | 105 | 97.1 | 0.00 | 3915 | 380 | 508 | 3027 | 400 | 1457 | 1570 | 465 | -0.03 | -0.00 | -0.17 | 352 (-707796) | 0 |
| YM | cr13 structure_level/pd_reject#1 with  T8 S189 stplim2 | 103 | 97.1 | 0.00 | 3730 | 275 | 499 | 2956 | 400 | 1457 | 1500 | 430 | -0.04 | -0.01 | -0.17 | 352 (-707796) | 0 |
| YM | dol6139573 structure_level/pd_reject#1 with  T19 S189 stpmkt | 443 | 78.6 | 1.13 | 11595 | 2355 | 2144 | 7096 | 1733 | 2120 | 4976 | 3247 | -0.05 | 0.01 | 0.01 | 1915 (-707796) | 2 |
| YM | cr13 structure_level/pd_reject#1 with  T8 S113 stpmkt | 105 | 96.2 | 1.90 | 3130 | 370 | 508 | 2252 | 570 | 852 | 1400 | 295 | -0.06 | -0.04 | -0.21 | 352 (-707796) | 0 |
| YM | cr13 structure_level/pd_reject#1 with  T8 S113 stplim2 | 103 | 96.1 | 1.94 | 2945 | 265 | 499 | 2181 | 570 | 852 | 1330 | 260 | -0.06 | -0.04 | -0.21 | 352 (-707796) | 0 |
| NKD | dol1057366 bands_avwap0930/fade_0930#11 fade  T10 S30 stpmkt | 191 | 74.3 | 14.66 | 16950 | 10325 | 924 | 5701 | 2779 | 1223 | 4477 | 509 | 0.03 | 0.00 | -0.11 | 672 (-707796) | 2 |
| NKD | ur4 structure_level/pd_reject#2 fade  T10 S30 stpmkt | 142 | 70.4 | 11.27 | 25500 | 20175 | 687 | 4638 | 3324 | 907 | 3731 | 211 | -0.09 | -0.06 | -0.16 | 1226 (-707796) | 0 |
| NKD | cr7 structure_level/pd_break#0 with  T10 S59 stplim2 | 389 | 74.6 | 4.37 | 20175 | 11550 | 1883 | 6742 | 6736 | 2323 | 4419 | 5944 | 0.01 | 0.02 | 0.03 | 1698 (-707796) | 2 |
| NKD | dol1057366 bands_avwap0930/break_0930#11 with  T10 S59 stpmkt | 195 | 76.9 | 7.69 | 11725 | 8125 | 944 | 2656 | 7283 | 1577 | 1079 | 2756 | 0.16 | 0.09 | 0.25 | -3778 (-707796) | 4 |
| NKD | dol1057366 bands_avwap0930/break_0930#11 with  T10 S30 stpmkt | 198 | 72.7 | 16.16 | 11950 | 9175 | 958 | 1817 | 5094 | 623 | 1194 | 2176 | 0.13 | -0.02 | 0.17 | -2078 (-707796) | 4 |
| 6J (no qualifier) | cr2 structure_level/pd_reject#1 fade  T4 S20 stplim2 | 103 | 65.0 | 2.91 | 244 | 125 | 499 | -380 | 400 | -186 | -194 | -177 | -0.12 | -0.09 | -0.04 | 61 (-707796) | 1 |
| 6J (no qualifier) | cr2 structure_level/pd_reject#1 fade  T4 S20 stplim2 | 103 | 65.0 | 2.91 | 244 | 125 | 499 | -380 | 400 | -186 | -194 | -177 | -0.12 | -0.09 | -0.04 | 61 (-707796) | 1 |
| 6J (no qualifier) | rg2 structure_level/pd_reject#1 fade  T4 S12 stplim2 | 110 | 70.9 | 16.36 | 406 | 256 | 532 | -382 | 486 | -463 | 81 | -109 | -0.09 | 0.01 | -0.12 | -84 (-707796) | 3 |
| 6E (no qualifier) | rg3 structure_level/on_reject#1 with  T5 S48 stpmkt | 102 | 77.5 | 0.00 | 1294 | 188 | 541 | 566 | 489 | 664 | -99 | -453 | -0.00 | 0.01 | -0.14 | -7 (-707796) | 2 |
| 6E (no qualifier) | rg3 structure_level/on_reject#1 with  T5 S48 stplim2 | 100 | 77.0 | 0.00 | 1144 | 100 | 530 | 514 | 489 | 612 | -99 | -453 | -0.00 | 0.01 | -0.15 | -7 (-707796) | 2 |
| 6E (no qualifier) | rg3 structure_level/on_reject#1 with  T5 S29 stpmkt | 102 | 77.5 | 2.94 | 944 | 162 | 541 | 241 | 489 | 477 | -236 | -453 | 0.03 | -0.00 | -0.09 | -144 (-707796) | 2 |
| ZB (no qualifier) | rg2 bands_avwap0930/fade_0930#4 fade  T3 S24 stplim2 | 110 | 60.9 | 0.00 | 1125 | 562 | 532 | 30 | 1590 | 544 | -514 | -761 | -0.10 | -0.19 | -0.03 | 226 (-707796) | 1 |
| ZB (no qualifier) | rg2 bands_avwap0930/fade_0930#4 fade  T3 S17 stplim2 | 110 | 60.9 | 0.00 | 1125 | 562 | 532 | 30 | 1590 | 544 | -514 | -761 | -0.10 | -0.19 | -0.03 | 226 (-707796) | 1 |
| ZB (no qualifier) | rg2 bands_avwap0930/fade_0930#4 fade  T3 S24 stplim2 | 110 | 60.9 | 0.00 | 1125 | 562 | 532 | 30 | 1590 | 544 | -514 | -761 | -0.10 | -0.19 | -0.03 | 226 (-707796) | 1 |
| ZN (no qualifier) | rg2 trend_ma_ema/cross#11 with  T4 S12 stpmkt | 103 | 48.5 | 3.88 | 266 | 453 | 499 | -686 | 1143 | 41 | -727 | -636 | 0.05 | 0.07 | -0.02 | -345 (-707796) | 5 |
| ZN (no qualifier) | rg2 trend_ma_ema/cross#11 with  T4 S12 stplim2 | 103 | 48.5 | 3.88 | 266 | 453 | 499 | -686 | 1143 | 41 | -727 | -636 | 0.05 | 0.07 | -0.02 | -345 (-707796) | 5 |
| ZN (no qualifier) | rg2 trend_ma_ema/cross#11 with  T4 S12 stpmkt | 103 | 48.5 | 3.88 | 266 | 453 | 499 | -686 | 1143 | 41 | -727 | -636 | 0.05 | 0.07 | -0.02 | -345 (-707796) | 5 |
| CL | dlt21 structure_level/pd_reject#2 with  T5 S69 stplim2 | 160 | 88.8 | 1.88 | 3730 | 720 | 774 | 2236 | 1174 | 1085 | 1151 | 1330 | -0.07 | 0.01 | -0.01 | 267 (-707796) | 1 |
| CL | vol51 structure_level/pd_reject#1 with  T11 S115 stplim2 | 375 | 75.2 | 1.33 | 7410 | 1780 | 1815 | 3815 | 2638 | 2194 | 1621 | 938 | 0.02 | -0.02 | 0.25 | -1636 (-707796) | 6 |
| CL | ur8 bands_avwap0930/fade_0930#7 with  T8 S69 stpmkt | 1458 | 86.7 | 6.24 | 17740 | 5900 | 7057 | 4783 | 5762 | 1249 | 3534 | 1758 | 0.00 | -0.03 | 0.03 | 975 (-707796) | 6 |
| CL | dlt21 structure_level/pd_reject#2 with  T5 S69 stpmkt | 161 | 88.2 | 2.48 | 3550 | 1270 | 779 | 1501 | 1879 | 1085 | 416 | 605 | -0.05 | -0.02 | -0.02 | 267 (-707796) | 1 |
| CL | dlt21 structure_level/pd_reject#2 with  T8 S69 stplim2 | 158 | 78.5 | 3.16 | 3080 | 860 | 765 | 1455 | 2081 | 625 | 831 | 2280 | -0.04 | 0.05 | 0.06 | 527 (-707796) | 1 |
| GC | cr22 structure_level/pd_reject#1 with  T13 S336 stpmkt | 105 | 96.2 | 0.00 | 10830 | 1640 | 508 | 8682 | 1325 | 2857 | 5825 | 1444 | -0.14 | -0.09 | -0.14 | 1001 (-707796) | 0 |
| GC | dlt62 structure_level/on_reject#1 fade  T34 S336 stpmkt | 108 | 76.9 | 0.00 | 17420 | 1010 | 523 | 15887 | 2633 | 7312 | 8575 | 6564 | 0.07 | 0.03 | 0.02 | 716 (-707796) | 2 |
| GC | cr22 structure_level/pd_reject#1 with  T13 S336 stplim2 | 103 | 95.1 | 0.00 | 9370 | 880 | 499 | 7991 | 1325 | 2176 | 5815 | 1434 | -0.15 | -0.11 | -0.17 | 1001 (-707796) | 0 |
| GC | dlt62 structure_level/on_reject#1 fade  T34 S336 stplim2 | 107 | 76.6 | 0.00 | 16790 | 660 | 518 | 15612 | 2633 | 7312 | 8300 | 6289 | 0.06 | 0.03 | 0.00 | 716 (-707796) | 2 |
| GC | ur22 structure_level/on_reject#0 with  T34 S102 stplim2 | 226 | 77.9 | 14.60 | 20240 | 1670 | 1094 | 17476 | 3075 | 8728 | 8748 | 3136 | 0.03 | 0.03 | 0.10 | 1568 (-707796) | 3 |
| RTY | cr6 structure_level/on_reject#2 fade  T16 S157 stplim2 | 112 | 83.9 | 0.00 | 4810 | 250 | 542 | 4018 | 518 | 2127 | 1891 | 1111 | -0.12 | -0.03 | -0.09 | 626 (-707796) | 0 |
| RTY | cr6 structure_level/on_reject#2 fade  T16 S157 stpmkt | 114 | 83.3 | 0.00 | 4910 | 375 | 552 | 3983 | 608 | 2117 | 1866 | 1011 | -0.12 | -0.03 | -0.12 | 626 (-707796) | 0 |
| RTY | cr6 structure_level/on_reject#2 fade  T10 S157 stplim2 | 113 | 92.0 | 0.00 | 3745 | 235 | 547 | 2963 | 459 | 1462 | 1501 | 1076 | -0.08 | -0.05 | -0.17 | 386 (-707796) | 0 |
| RTY | cr6 structure_level/pd_reject#2 with  T10 S157 lim0 | 125 | 88.8 | 0.00 | 3530 | 5 | 605 | 2920 | 474 | 1028 | 1892 | 1018 | 0.05 | 0.06 | 0.19 | 201 (-707796) | 1 |
| RTY | dlt20 structure_level/pd_reject#2 with  T16 S157 stplim2 | 224 | 82.6 | 0.45 | 7095 | 645 | 1084 | 5366 | 943 | 2086 | 3280 | 2778 | 0.09 | -0.04 | -0.07 | -68 (-707796) | 2 |
| ES | rg4 structure_level/on_reject#2 with  T11 S111 stplim2 | 141 | 85.8 | 0.71 | 9212 | 212 | 682 | 8318 | 1687 | 3456 | 4862 | 4275 | 0.00 | -0.06 | 0.22 | 208 (-707796) | 2 |
| ES | rg4 structure_level/on_reject#2 with  T11 S111 stpmkt | 141 | 85.8 | 0.71 | 9225 | 225 | 682 | 8318 | 1687 | 3456 | 4862 | 4275 | 0.00 | -0.06 | 0.22 | 208 (-707796) | 2 |
| ES | vol382 structure_level/pd_reject#2 fade  T11 S111 lim0 | 160 | 78.8 | 0.00 | 8112 | 300 | 774 | 7038 | 1532 | 2606 | 4433 | 2294 | 0.05 | -0.01 | -0.02 | 539 (-707796) | 2 |
| ES | cr7 structure_level/on_reject#1 with  T11 S67 stplim2 | 186 | 83.3 | 3.76 | 7538 | 112 | 900 | 6525 | 1635 | 2612 | 3913 | 1336 | 0.00 | 0.02 | 0.06 | 1459 (-707796) | 0 |
| ES | cr7 structure_level/on_reject#1 with  T11 S67 stpmkt | 187 | 83.4 | 3.74 | 7812 | 300 | 905 | 6607 | 1685 | 2745 | 3863 | 1286 | 0.00 | 0.02 | 0.06 | 1459 (-707796) | 0 |

Files: outputs/ir4/IR4T_res_<SYM>.npz, IR4T_cells_<SYM>.csv, IR4T_summary.csv; code/ir4/IR4T_run.py, IR4T_report.py. Build = the four final-draft session rows of IR5 (2023-04..2026-10); NQ inverted-R sleeve = IR5's five live inverted-R test books with their cheap loser keys (the only exact sleeve that exists today).
