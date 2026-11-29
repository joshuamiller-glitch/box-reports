# IRW_OTHER_INSTR: non-NQ trigger books, finalists re-run exact (IRW_ agent, 29 Nov 12:48Z)

**STATUS (29 Nov, after the long-history re-run, see IRW_ES_FORWARD.md and IRW_OTHER_LONG.md): every table below rests on the 18-month window 2025-05..2026-10 only. That the same structure_level family tops YM, RTY, GC and ES is NOT a confirmed cross-instrument corroboration: it is unconfirmed, and on ES the books fail on the 27 earlier months and in the forward test. Read all rows as in-sample leads.**

Research only. Source = IR4T trigger run (NQ books' trigger families on each instrument's own bars, 18 months 2025-05..2026-10, 62 trigger sets x 12 bar configs x with/fade x 9 brackets x 3 entry orders, 150 ms delay, trade-through fills, 30-min time exit). Finalists = top 10 qualifiers (net > 0, both halves > 0, last 6 months > 0, >= 55% months positive, >= 100 fills) by income / max DD, duplicates removed. Re-run exactly: max DD is the trade-level equity drawdown (IR4T lists were already exact; the re-run net matches the IR4T net to the cent). **Luck test = date-shift**: the same signals (same direction, bracket, entry order) moved by -10..-1, +1..+10 calendar days inside the same tape month, same session; p = (1 + shifted placements with net >= the unshifted pseudo-placement) / 21 (floor 0.048). **Half-lot cut**: half the position is sold at market (150 ms delay) once price is H ticks against the fill, the other half keeps the bracket; H = 3 / 5 / 8 NQ-point equivalents scaled by the instrument's 5-min range (ticks shown); per-lot fee unchanged. T/S are in ticks of the instrument. Slippage is its own column (entry + exit legs, $).

## ES

| bars | trigger | ver | T/S ticks | entry | fills | full stops /100 | income BEFORE slip $ | slippage $ | fees $ | income AFTER $ | exact max DD $ | after / DD | A $ | B $ | L6M $ | date-shift p | corr daily build | corr daily NQ IR sleeve | P&L on build worst 20 days $ (neg days of 20) | half-cut 3 / 5 / 8: after / DD (cuts of fills at 5) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| rg4 | structure_level/on_reject#2 | with | 11/111 | stplim2 | 141 | 0.71 | 9,212 | 212 | 682 | 8,318 | 1,687 | 4.9 | 3,456 | 4,862 | 4,275 | 0.05 | 0.00 | -0.06 | 208 (2) | 3.5 / 4.1 / 5.0 (101 of 141) |
| vol382 | structure_level/pd_reject#2 | fade | 11/111 | lim0 | 160 | 0.00 | 8,112 | 300 | 774 | 7,038 | 1,532 | 4.6 | 2,606 | 4,433 | 2,294 | 0.05 | 0.05 | -0.01 | 539 (2) | 1.9 / 2.6 / 2.9 (125 of 160) |
| cr7 | structure_level/on_reject#1 | with | 11/67 | stplim2 | 186 | 3.76 | 7,538 | 112 | 900 | 6,525 | 1,768 | 3.7 | 2,612 | 3,913 | 1,336 | 0.05 | 0.00 | 0.02 | 1,459 (0) | 2.4 / 2.7 / 1.9 (137 of 186) |
| cr7 | structure_level/on_reject#1 | with | 11/67 | stpmkt | 187 | 3.74 | 7,812 | 300 | 905 | 6,607 | 1,818 | 3.6 | 2,745 | 3,863 | 1,286 | 0.05 | 0.00 | 0.02 | 1,459 (0) | 2.4 / 2.7 / 2.0 (138 of 187) |
| dol393540234 | structure_level/pd_reject#2 | fade | 11/111 | stpmkt | 154 | 1.30 | 6,412 | 312 | 745 | 5,355 | 1,517 | 3.5 | 1,842 | 3,513 | 973 | 0.05 | -0.06 | -0.03 | 1,459 (0) | 1.2 / 1.6 / 2.5 (117 of 154) |
| vol382 | structure_level/pd_reject#2 | fade | 4/111 | stpmkt | 123 | 0.00 | 2,688 | 175 | 595 | 1,917 | 569 | 3.4 | 1,302 | 615 | 517 | 0.05 | 0.06 | 0.12 | 56 (1) | -0.5 / -0.4 / 0.2 (79 of 123) |
| rg4 | structure_level/on_reject#2 | with | 7/111 | stplim2 | 143 | 0.00 | 5,725 | 225 | 692 | 4,808 | 1,465 | 3.3 | 788 | 4,020 | 2,563 | 0.05 | 0.07 | 0.01 | 296 (1) | 1.7 / 2.0 / 2.9 (89 of 143) |
| cr7 | structure_level/on_reject#1 | with | 7/67 | stpmkt | 189 | 2.12 | 5,750 | 262 | 915 | 4,573 | 1,446 | 3.2 | 1,377 | 3,195 | 931 | 0.05 | -0.00 | 0.05 | 909 (0) | 1.4 / 1.4 / 1.1 (127 of 189) |
| cr7 | structure_level/on_reject#1 | with | 7/67 | stplim2 | 188 | 2.13 | 5,525 | 75 | 910 | 4,540 | 1,446 | 3.1 | 1,295 | 3,245 | 981 | 0.05 | -0.00 | 0.06 | 909 (0) | 1.3 / 1.2 / 1.0 (126 of 188) |
| dol393540234 | structure_level/pd_reject#2 | fade | 11/33 | stplim2 | 154 | 11.04 | 6,325 | 250 | 745 | 5,330 | 1,892 | 2.8 | 1,229 | 4,100 | 1,223 | 0.05 | -0.10 | -0.03 | 909 (1) | 0.9 / 1.3 / 1.7 (117 of 154) |
## RTY

| bars | trigger | ver | T/S ticks | entry | fills | full stops /100 | income BEFORE slip $ | slippage $ | fees $ | income AFTER $ | exact max DD $ | after / DD | A $ | B $ | L6M $ | date-shift p | corr daily build | corr daily NQ IR sleeve | P&L on build worst 20 days $ (neg days of 20) | half-cut 3 / 5 / 8: after / DD (cuts of fills at 5) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cr6 | structure_level/on_reject#2 | fade | 16/157 | stplim2 | 112 | 0.00 | 4,810 | 250 | 542 | 4,018 | 669 | 6.0 | 2,127 | 1,891 | 1,111 | 0.05 | -0.12 | -0.03 | 626 (0) | 3.9 / 4.3 / 3.7 (82 of 112) |
| cr6 | structure_level/on_reject#2 | fade | 16/157 | stpmkt | 114 | 0.00 | 4,910 | 375 | 552 | 3,983 | 759 | 5.3 | 2,117 | 1,866 | 1,011 | 0.05 | -0.12 | -0.03 | 626 (0) | 3.3 / 3.6 / 3.2 (84 of 114) |
| cr6 | structure_level/on_reject#2 | fade | 10/157 | stplim2 | 113 | 0.00 | 3,745 | 235 | 547 | 2,963 | 550 | 5.4 | 1,462 | 1,501 | 1,076 | 0.05 | -0.08 | -0.05 | 386 (0) | 3.2 / 3.3 / 2.9 (74 of 113) |
| cr6 | structure_level/pd_reject#2 | with | 10/157 | lim0 | 125 | 0.00 | 3,530 | 5 | 605 | 2,920 | 474 | 6.2 | 1,028 | 1,892 | 1,018 | 0.05 | 0.05 | 0.06 | 201 (1) | 2.2 / 2.1 / 1.6 (88 of 125) |
| dlt20 | structure_level/pd_reject#2 | with | 16/157 | stplim2 | 224 | 0.45 | 7,095 | 645 | 1,084 | 5,366 | 943 | 5.7 | 2,086 | 3,280 | 2,778 | 0.05 | 0.09 | -0.04 | -68 (2) | 3.0 / 3.0 / 3.4 (168 of 224) |
| cr6 | structure_level/on_reject#2 | fade | 10/157 | stpmkt | 115 | 0.00 | 3,835 | 360 | 557 | 2,918 | 639 | 4.6 | 1,462 | 1,456 | 986 | 0.05 | -0.08 | -0.04 | 386 (0) | 2.5 / 2.6 / 2.4 (76 of 115) |
| cr6 | structure_level/pd_reject#2 | with | 6/157 | lim0 | 126 | 0.00 | 2,530 | 15 | 610 | 1,905 | 499 | 3.8 | 463 | 1,442 | 913 | 0.14 | 0.04 | 0.06 | 201 (0) | 0.1 / 0.2 / 0.0 (82 of 126) |
| cr6 | structure_level/on_reject#2 | fade | 6/157 | stpmkt | 115 | 0.00 | 2,440 | 340 | 557 | 1,543 | 442 | 3.5 | 952 | 591 | 681 | 0.05 | -0.05 | -0.05 | 226 (0) | 0.9 / 1.0 / 1.1 (63 of 115) |
| cr6 | structure_level/on_reject#2 | fade | 6/157 | stplim2 | 113 | 0.00 | 2,255 | 215 | 547 | 1,493 | 442 | 3.4 | 952 | 541 | 656 | 0.05 | -0.06 | -0.06 | 226 (0) | 0.8 / 0.8 / 0.8 (64 of 113) |
| dlt20 | structure_level/pd_reject#2 | with | 10/157 | stplim2 | 227 | 0.44 | 5,280 | 620 | 1,099 | 3,561 | 1,135 | 3.1 | 911 | 2,650 | 2,353 | 0.05 | 0.07 | -0.02 | 542 (0) | 1.1 / 1.1 / 1.0 (155 of 227) |
## CL

| bars | trigger | ver | T/S ticks | entry | fills | full stops /100 | income BEFORE slip $ | slippage $ | fees $ | income AFTER $ | exact max DD $ | after / DD | A $ | B $ | L6M $ | date-shift p | corr daily build | corr daily NQ IR sleeve | P&L on build worst 20 days $ (neg days of 20) | half-cut 3 / 5 / 8: after / DD (cuts of fills at 5) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| dlt21 | structure_level/pd_reject#2 | with | 5/69 | stplim2 | 160 | 1.88 | 3,730 | 720 | 774 | 2,236 | 1,174 | 1.9 | 1,085 | 1,151 | 1,330 | 0.05 | -0.07 | 0.01 | 267 (1) | 0.3 / 0.5 / 1.1 (94 of 160) |
| vol51 | structure_level/pd_reject#1 | with | 11/115 | stplim2 | 375 | 1.33 | 7,410 | 1,780 | 1,815 | 3,815 | 2,638 | 1.4 | 2,194 | 1,621 | 938 | 0.05 | 0.02 | -0.02 | -1,636 (6) | 0.1 / 0.2 / 0.6 (265 of 375) |
| ur8 | bands_avwap0930/fade_0930#7 | with | 8/69 | stpmkt | 1458 | 6.24 | 17,740 | 5,900 | 7,057 | 4,783 | 5,762 | 0.8 | 1,249 | 3,534 | 1,758 | 0.05 | 0.00 | -0.03 | 975 (6) | -0.7 / -0.7 / -0.7 (1023 of 1458) |
| dlt21 | structure_level/pd_reject#2 | with | 5/69 | stpmkt | 161 | 2.48 | 3,550 | 1,270 | 779 | 1,501 | 1,879 | 0.8 | 1,085 | 416 | 605 | 0.29 | -0.05 | -0.02 | 267 (1) | -0.2 / -0.0 / 0.3 (93 of 161) |
| dlt21 | structure_level/pd_reject#2 | with | 8/69 | stplim2 | 158 | 3.16 | 3,080 | 860 | 765 | 1,455 | 2,081 | 0.7 | 625 | 831 | 2,280 | 0.19 | -0.04 | 0.05 | 527 (1) | -0.1 / -0.0 / 0.3 (110 of 158) |
| ur8 | bands_avwap0930/fade_0930#7 | with | 8/69 | stplim2 | 1447 | 6.29 | 15,680 | 4,550 | 7,003 | 4,127 | 6,127 | 0.7 | 1,344 | 2,783 | 1,231 | 0.05 | -0.00 | -0.03 | 900 (6) | -0.7 / -0.7 / -0.7 (1014 of 1447) |
| dlt21 | structure_level/pd_reject#2 | with | 5/115 | stplim2 | 160 | 1.25 | 2,620 | 720 | 774 | 1,126 | 2,284 | 0.5 | 1,085 | 41 | 1,140 | 0.24 | -0.05 | 0.03 | 267 (1) | -0.3 / -0.1 / 0.3 (94 of 160) |
| dlt21 | structure_level/pd_reject#2 | with | 8/115 | stplim2 | 158 | 1.27 | 2,690 | 850 | 765 | 1,075 | 2,461 | 0.4 | 625 | 451 | 2,090 | 0.24 | -0.04 | 0.06 | 527 (1) | -0.2 / -0.1 / 0.2 (110 of 158) |
| dlt21 | structure_level/pd_reject#2 | with | 5/34 | stplim2 | 161 | 7.45 | 2,250 | 720 | 779 | 751 | 1,769 | 0.4 | 675 | 76 | 300 | 0.10 | -0.11 | -0.04 | 267 (1) | -0.4 / -0.3 / 0.1 (95 of 161) |
| rg8 | structure_level/on_reject#2 | with | 8/115 | lim0 | 151 | 1.99 | 1,820 | 200 | 731 | 889 | 2,324 | 0.4 | 605 | 284 | 507 | 0.43 | -0.02 | 0.07 | -403 (1) | -0.6 / -0.6 / -0.7 (118 of 151) |
## GC

| bars | trigger | ver | T/S ticks | entry | fills | full stops /100 | income BEFORE slip $ | slippage $ | fees $ | income AFTER $ | exact max DD $ | after / DD | A $ | B $ | L6M $ | date-shift p | corr daily build | corr daily NQ IR sleeve | P&L on build worst 20 days $ (neg days of 20) | half-cut 3 / 5 / 8: after / DD (cuts of fills at 5) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cr22 | structure_level/pd_reject#1 | with | 13/336 | stpmkt | 105 | 0.00 | 10,830 | 1,640 | 508 | 8,682 | 1,325 | 6.6 | 2,857 | 5,825 | 1,444 | 0.05 | -0.14 | -0.09 | 1,001 (0) | 5.1 / 4.0 / 4.1 (63 of 105) |
| dlt62 | structure_level/on_reject#1 | fade | 34/336 | stpmkt | 108 | 0.00 | 17,420 | 1,010 | 523 | 15,887 | 2,633 | 6.0 | 7,312 | 8,575 | 6,564 | 0.05 | 0.07 | 0.03 | 716 (2) | 6.6 / 5.8 / 6.0 (75 of 108) |
| cr22 | structure_level/pd_reject#1 | with | 13/336 | stplim2 | 103 | 0.00 | 9,370 | 880 | 499 | 7,991 | 1,325 | 6.0 | 2,176 | 5,815 | 1,434 | 0.05 | -0.15 | -0.11 | 1,001 (0) | 4.2 / 3.4 / 3.2 (61 of 103) |
| dlt62 | structure_level/on_reject#1 | fade | 34/336 | stplim2 | 107 | 0.00 | 16,790 | 660 | 518 | 15,612 | 2,633 | 5.9 | 7,312 | 8,300 | 6,289 | 0.05 | 0.06 | 0.03 | 716 (2) | 6.5 / 5.9 / 6.2 (73 of 107) |
| ur22 | structure_level/on_reject#0 | with | 34/102 | stplim2 | 226 | 14.60 | 20,240 | 1,670 | 1,094 | 17,476 | 3,075 | 5.7 | 8,728 | 8,748 | 3,136 | 0.05 | 0.03 | 0.03 | 1,568 (3) | 3.6 / 3.8 / 3.0 (169 of 226) |
| dlt18 | structure_level/pd_reject#2 | with | 34/336 | lim0 | 265 | 0.00 | 19,840 | 380 | 1,283 | 18,177 | 3,492 | 5.2 | 4,644 | 13,533 | 7,505 | 0.05 | -0.00 | -0.07 | 2,216 (1) | 1.8 / 1.1 / 0.9 (213 of 265) |
| ur22 | structure_level/on_reject#0 | with | 34/102 | stpmkt | 232 | 14.66 | 20,060 | 2,610 | 1,123 | 16,327 | 3,323 | 4.9 | 9,063 | 7,264 | 2,986 | 0.05 | 0.03 | 0.03 | 1,864 (3) | 2.0 / 2.6 / 2.2 (176 of 232) |
| cr22 | structure_level/pd_reject#1 | with | 13/202 | stpmkt | 105 | 0.95 | 10,020 | 1,590 | 508 | 7,922 | 2,035 | 3.9 | 2,857 | 5,065 | 684 | 0.05 | -0.14 | -0.10 | 1,001 (0) | 3.0 / 2.4 / 2.5 (63 of 105) |
| rg13 | structure_level/on_reject#0 | fade | 13/202 | stpmkt | 779 | 2.05 | 36,470 | 10,170 | 3,770 | 22,530 | 5,850 | 3.9 | 7,618 | 14,912 | 8,305 | 0.05 | 0.08 | 0.10 | 87 (3) | 1.3 / 1.2 / 1.0 (432 of 779) |
| dlt18 | structure_level/on_reject#0 | fade | 22/336 | stplim2 | 914 | 0.55 | 44,120 | 6,070 | 4,424 | 33,626 | 9,173 | 3.7 | 6,149 | 27,477 | 15,053 | 0.05 | 0.03 | 0.05 | 1,637 (5) | 2.4 / 2.4 / 2.2 (584 of 914) |
## YM

| bars | trigger | ver | T/S ticks | entry | fills | full stops /100 | income BEFORE slip $ | slippage $ | fees $ | income AFTER $ | exact max DD $ | after / DD | A $ | B $ | L6M $ | date-shift p | corr daily build | corr daily NQ IR sleeve | P&L on build worst 20 days $ (neg days of 20) | half-cut 3 / 5 / 8: after / DD (cuts of fills at 5) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cr13 | structure_level/pd_reject#1 | with | 8/189 | stpmkt | 105 | 0.00 | 3,915 | 380 | 508 | 3,027 | 400 | 7.6 | 1,457 | 1,570 | 465 | 0.05 | -0.03 | -0.00 | 352 (0) | 5.9 / 6.3 / 5.3 (55 of 105) |
| cr13 | structure_level/pd_reject#1 | with | 8/189 | stplim2 | 103 | 0.00 | 3,730 | 275 | 499 | 2,956 | 400 | 7.4 | 1,457 | 1,500 | 430 | 0.05 | -0.04 | -0.01 | 352 (0) | 5.8 / 6.2 / 5.2 (53 of 103) |
| dol6139573 | structure_level/pd_reject#1 | with | 19/189 | stpmkt | 443 | 1.13 | 11,595 | 2,355 | 2,144 | 7,096 | 1,733 | 4.1 | 2,120 | 4,976 | 3,247 | 0.05 | -0.05 | 0.01 | 1,915 (2) | 1.3 / 1.0 / 1.4 (334 of 443) |
| cr13 | structure_level/pd_reject#1 | with | 8/113 | stpmkt | 105 | 1.90 | 3,130 | 370 | 508 | 2,252 | 570 | 4.0 | 852 | 1,400 | 295 | 0.10 | -0.06 | -0.04 | 352 (0) | 2.9 / 3.0 / 2.6 (55 of 105) |
| cr13 | structure_level/pd_reject#1 | with | 8/113 | stplim2 | 103 | 1.94 | 2,945 | 265 | 499 | 2,181 | 570 | 3.8 | 852 | 1,330 | 260 | 0.05 | -0.06 | -0.04 | 352 (0) | 2.8 / 3.0 / 2.5 (53 of 103) |
| dol6139573 | structure_level/pd_reject#1 | with | 19/189 | stplim2 | 430 | 1.16 | 9,930 | 1,535 | 2,081 | 6,314 | 1,733 | 3.6 | 1,674 | 4,640 | 3,167 | 0.05 | -0.04 | 0.02 | 1,735 (2) | 1.1 / 0.8 / 1.2 (328 of 430) |
| vol25 | structure_level/pd_reject#1 | with | 19/189 | stpmkt | 446 | 1.12 | 14,300 | 2,775 | 2,159 | 9,366 | 2,581 | 3.6 | 2,832 | 6,535 | 1,920 | 0.05 | -0.01 | 0.04 | 1,285 (2) | 1.6 / 1.5 / 1.5 (343 of 446) |
| vol25 | structure_level/pd_reject#1 | with | 19/189 | stplim2 | 431 | 1.16 | 12,350 | 1,390 | 2,086 | 8,874 | 2,541 | 3.5 | 2,551 | 6,323 | 1,704 | 0.05 | -0.01 | 0.04 | 1,285 (2) | 1.8 / 1.6 / 1.6 (329 of 431) |
| dol18418720 | structure_level/on_reject#2 | with | 8/113 | stplim2 | 137 | 2.19 | 3,475 | 340 | 663 | 2,472 | 793 | 3.1 | 222 | 2,250 | 1,090 | 0.05 | -0.15 | -0.12 | 281 (0) | 1.5 / 1.3 / 1.0 (77 of 137) |
| dol6139573 | structure_level/pd_reject#1 | with | 13/189 | stplim2 | 442 | 0.45 | 8,120 | 1,515 | 2,139 | 4,466 | 1,480 | 3.0 | 1,700 | 2,766 | 2,818 | 0.05 | -0.04 | 0.01 | 1,315 (1) | 0.2 / 0.1 / 0.6 (303 of 442) |
