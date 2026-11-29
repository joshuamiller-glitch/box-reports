# IR2_FASTBARS: execution realism for inverted-R books on fast and slow non-time bars (W-IR2, started 19:10Z 28 Nov; research only)

Window of this first pass: L6M = 2026-05-01 .. 2026-10-30, NQ, 1 lot, $4.84 round-trip commission, signals from bars built from the GLBX trade-print tape exactly as a live feed (a bar exists only from the print that completes it). PILOT QUALITY: positive after slippage and commission in both half-windows (May-Jul and Aug-Oct) and in >= 4 of 6 months, >= 150 trades; NO walk-forward persistence gate, NO date-shift luck test, so every line below is a candidate, not a verified book. W-PLAN-AS owns the verified league table.

## RANKING: income after slippage and commission / max DD (order 2318Z; selection rule: both folds positive, L6M positive, walk-forward persistence >= 0.58, date-shift luck beaten, scored at 150 ms order delay)

**ANSWER.** (1) The exit rule decides the ranking, and it is the main thing to settle first: the manifest event files (engine) hold every trade to the session bell (median hold ~4 h for IR_AS01); my earlier tick-tape table forced a 60-minute time exit. Both are scored below, same trades, same fills; a book that only works with the bell exit must ship WITHOUT a 60-minute exit (or with a longer one). (2) With the 60-minute exit 17 of 31 unique manifest books pass all gates at their best (entry order, target, stop) picked on FOLD A only (then tested on fold B); hold-to-bell: 16 of 33. (3) The relay's order is confirmed at the fixed original brackets (table R1) with IR_NY09 first by a wide margin; the order below it changes when target and stop are free (table R2: wider targets 10-25 pt help IR_NP03, IR_NY08, IR_LO07, IR_AS04, IR_NY01). (4) IR_AS01 is NOT wrong in the exact engine: on the tick tape with the engine exit (hold to the bell) it passes both folds, $15.1k at 1 lot market (engine $15.6k per lot), DD $1.5k; it failed my table only because of the 60-minute exit. See the reconciliation below. (5) Sleeve weights, caps and the shared-versus-own-instance statement follow.

### R1. The relay's ranking re-scored at the manifest brackets (target as in the manifest, stop 150 pt; best of the five entry orders by ratio; 1 lot, 42 months, 150 ms delay)

**Exit rule: 60-minute time exit.**

| book | session | entry order | T/S pt | trades | income after slippage and commission $ | slippage $ (all legs, own column) | max DD $ | income / max DD | fold A $ | fold B $ | L6M $ | walk-forward hits/picks | full stops per 100 | worst day $ | worst week $ | luck p (date shift) | chance label |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| IR_NY09 | NY AM | stpmkt | 4/150 | 605 | 32,752 | 2,785 | 3,005 | 10.9 | 17,325 | 15,427 | 4,735 | 11/11 | 0.2 | -2,930 | -2,779 | 0.05 | NY AM at / below shuffled count at stage 1 (gate-level cover pending) |
| IR_NY07 | NY AM | stpmkt | 4/150 | 556 | 20,079 | 2,070 | 3,628 | 5.5 | 2,535 | 17,544 | 8,044 | 6/9 | 0.2 | -3,005 | -2,704 | 0.05 | NY AM at / below shuffled count at stage 1 (gate-level cover pending) |
| IR_NY06 | NY AM | mkt | 4/150 | 884 | 21,691 | 2,570 | 4,307 | 5.0 | 10,265 | 11,427 | 3,502 | 10/11 | 0.3 | -2,930 | -3,249 | 0.05 | above chance only with the full-stop limit (3x) [W-PLAN-AS] |
| IR_NP06 | NY PM | stpmkt | 4/150 | 1,120 | 21,209 | 3,780 | 4,443 | 4.8 | 5,346 | 15,863 | 5,924 | 9/11 | 0.1 | -2,930 | -3,158 | 0.05 | NY PM about +15% over shuffled count |
| IR_NY01 | NY AM | mkt | 4/150 | 527 | 18,994 | 1,205 | 4,419 | 4.3 | 7,397 | 11,597 | 5,938 | 9/11 | 0.2 | -2,930 | -2,779 | 0.05 | above chance [W-PLAN-AS] |
| IR_NP03 | NY PM | stpmkt | 4/150 | 434 | 13,974 | 3,085 | 3,299 | 4.2 | 4,992 | 8,983 | 4,165 | 9/11 | 0.2 | -2,779 | -2,779 | 0.05 | NY PM about +15% over shuffled count |
| IR_NY10 | NY AM | stpmkt | 6/150 | 707 | 28,843 | 2,225 | 7,072 | 4.1 | 15,923 | 12,920 | 6,308 | 9/11 | 0.8 | -3,005 | -2,890 | 0.05 | NY AM at / below shuffled count at stage 1 (gate-level cover pending) |
| IR_AS02 | Asia | lim0 | 4/150 | 333 | 7,793 | 55 | 1,921 | 4.1 | 526 | 7,267 | 3,313 | 7/9 | 0.0 | -1,160 | -1,090 | 0.05 | above chance (14x at the gates) [W-PLAN-AS] |
| IR_NY05 | NY AM | mkt | 6/150 | 975 | 22,576 | 2,770 | 5,960 | 3.8 | 3,914 | 18,662 | 11,230 | 7/10 | 0.4 | -3,005 | -3,249 | 0.05 | NY AM at / below shuffled count at stage 1 (gate-level cover pending) |
| IR_NP02 | NY PM | mkt | 4/150 | 609 | 15,932 | 1,055 | 4,545 | 3.5 | 9,235 | 6,697 | 4,352 | 9/11 | 0.2 | -2,930 | -2,554 | 0.05 | NY PM about +15% over shuffled count |
| IR_LO02 | London | stpmkt | 4/150 | 775 | 13,569 | 3,680 | 4,177 | 3.2 | 2,302 | 11,267 | 6,727 | 5/7 | 0.1 | -2,930 | -2,178 | 0.05 | London at / below shuffled count at stage 1 |
| IR_LO05 | London | stpmkt | 6/150 | 628 | 13,245 | 3,185 | 4,732 | 2.8 | 3,151 | 10,094 | 5,526 | 6/9 | 0.0 | -1,730 | -2,770 | 0.05 | London at / below shuffled count at stage 1 |
| IR_NP08 | NY PM | mkt | 4/150 | 699 | 18,922 | -575 | 6,838 | 2.8 | 41 | 18,881 | 3,842 | 7/8 | 0.4 | -3,005 | -2,930 | 0.05 | NY PM about +15% over shuffled count |
| IR_NP07 | NY PM | stplim2 | 4/150 | 682 | 11,749 | 1,195 | 4,297 | 2.7 | 2,402 | 9,347 | 2,992 | 6/8 | 0.3 | -3,005 | -3,729 | 0.05 | NY PM about +15% over shuffled count |
| IR_NP01 | NY PM | stpmkt | 6/150 | 391 | 15,423 | 1,250 | 6,236 | 2.5 | 2,428 | 12,995 | 4,540 | 7/7 | 0.0 | -2,895 | -2,780 | 0.05 | AT CHANCE [W-PLAN-AS] |
| IR_AS08 | Asia | stpmkt | 4/150 | 268 | 6,413 | 2,025 | 3,005 | 2.1 | 3,182 | 3,230 | 4,061 | 8/10 | 0.4 | -2,930 | -2,855 | 0.05 | Asia stage-1 3.4x above shuffled chance |
| IR_LO07 | London | mkt | 4/150 | 2,437 | 19,125 | 6,450 | 9,309 | 2.1 | 1,156 | 17,969 | 9,586 | 5/8 | 0.1 | -3,559 | -3,258 | 0.05 | London at / below shuffled count at stage 1 |
| IR_NY08 | NY AM | lim1pt | 4/150 | 960 | 19,889 | 85 | 11,473 | 1.7 | 181 | 19,708 | 8,794 | 5/7 | 0.4 | -3,005 | -3,005 | 0.05 | NY AM at / below shuffled count at stage 1 (gate-level cover pending) |
| IR_LO08 | London | stpmkt | 4/150 | 892 | 9,233 | 4,045 | 6,941 | 1.3 | 3,709 | 5,524 | 3,717 | 5/8 | 0.2 | -2,880 | -5,133 | 0.05 | London at / below shuffled count at stage 1 |
| IR_AS07 | Asia | stplim2 | 4/150 | 355 | 4,757 | 1,295 | 4,531 | 1.0 | 1,540 | 3,217 | 3,626 | 5/7 | 0.0 | -2,325 | -2,325 | 0.10 | Asia stage-1 3.4x above shuffled chance |

Books failing a gate at this bracket and exit rule: IR_AS01, IR_AS03, IR_AS04, IR_AS06, IR_AS09, IR_LO01, IR_LO03, IR_LO04, IR_LO06, IR_LO09, IR_NP05, IR_NP09, IR_NP10.

**Exit rule: hold to the session bell (the engine exit_ts).**

| book | session | entry order | T/S pt | trades | income after slippage and commission $ | slippage $ (all legs, own column) | max DD $ | income / max DD | fold A $ | fold B $ | L6M $ | walk-forward hits/picks | full stops per 100 | worst day $ | worst week $ | luck p (date shift) | chance label |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| IR_AS01 | Asia | lim1pt | 4/150 | 227 | 11,816 | 0 | 756 | 15.6 | 2,090 | 9,726 | 4,059 | 10/10 | 0.0 | -525 | -580 | 0.05 | above chance (14x) [W-PLAN-AS] |
| IR_NY09 | NY AM | stpmkt | 4/150 | 605 | 35,102 | 2,750 | 3,005 | 11.7 | 19,575 | 15,527 | 4,735 | 11/11 | 0.2 | -2,930 | -2,779 | 0.05 | NY AM at / below shuffled count at stage 1 (gate-level cover pending) |
| IR_AS02 | Asia | lim1pt | 4/150 | 262 | 12,092 | 0 | 2,094 | 5.8 | 959 | 11,133 | 4,116 | 10/11 | 0.0 | -2,000 | -2,000 | 0.05 | above chance (14x at the gates) [W-PLAN-AS] |
| IR_LO07 | London | mkt | 4/150 | 2,287 | 31,186 | 5,605 | 6,117 | 5.1 | 6,731 | 24,455 | 11,530 | 7/11 | 0.3 | -5,484 | -5,183 | 0.05 | London at / below shuffled count at stage 1 |
| IR_NP06 | NY PM | stpmkt | 4/150 | 1,104 | 25,382 | 3,735 | 4,998 | 5.1 | 6,050 | 19,332 | 6,639 | 10/11 | 0.4 | -2,930 | -3,023 | 0.05 | NY PM about +15% over shuffled count |
| IR_NY01 | NY AM | mkt | 4/150 | 527 | 20,734 | 1,220 | 4,254 | 4.9 | 7,877 | 12,857 | 5,938 | 9/11 | 0.2 | -2,930 | -2,779 | 0.05 | above chance [W-PLAN-AS] |
| IR_NP10 | NY PM | stplim2 | 8/150 | 530 | 25,945 | 1,030 | 5,576 | 4.7 | 6,003 | 19,941 | 9,330 | 7/10 | 0.6 | -2,850 | -3,090 | 0.05 | NY PM about +15% over shuffled count |
| IR_NP07 | NY PM | stplim2 | 4/150 | 678 | 18,258 | 1,205 | 3,952 | 4.6 | 7,092 | 11,167 | 6,442 | 8/11 | 0.4 | -3,005 | -3,729 | 0.05 | NY PM about +15% over shuffled count |
| IR_NY10 | NY AM | stpmkt | 6/150 | 706 | 31,608 | 2,205 | 7,072 | 4.5 | 19,018 | 12,590 | 6,308 | 9/11 | 0.8 | -3,005 | -2,890 | 0.05 | NY AM at / below shuffled count at stage 1 (gate-level cover pending) |
| IR_NP03 | NY PM | lim0 | 4/150 | 484 | 13,727 | 0 | 3,171 | 4.3 | 6,238 | 7,489 | 4,260 | 8/10 | 0.4 | -3,005 | -2,855 | 0.05 | NY PM about +15% over shuffled count |
| IR_NY07 | NY AM | stpmkt | 4/150 | 555 | 19,979 | 2,115 | 4,934 | 4.0 | 2,434 | 17,544 | 8,044 | 8/9 | 0.5 | -3,005 | -3,489 | 0.05 | NY AM at / below shuffled count at stage 1 (gate-level cover pending) |
| IR_NY05 | NY AM | mkt | 6/150 | 975 | 24,061 | 2,685 | 5,965 | 4.0 | 7,154 | 16,907 | 9,520 | 7/11 | 0.5 | -3,005 | -3,114 | 0.05 | NY AM at / below shuffled count at stage 1 (gate-level cover pending) |
| IR_NP02 | NY PM | mkt | 4/150 | 605 | 20,127 | 975 | 5,015 | 4.0 | 12,760 | 7,367 | 4,352 | 10/11 | 0.2 | -2,930 | -2,554 | 0.05 | NY PM about +15% over shuffled count |
| IR_NY06 | NY AM | mkt | 4/150 | 882 | 18,311 | 2,525 | 4,712 | 3.9 | 8,370 | 9,942 | 2,687 | 8/11 | 0.6 | -3,005 | -3,654 | 0.05 | above chance only with the full-stop limit (3x) [W-PLAN-AS] |
| IR_LO02 | London | stpmkt | 4/150 | 766 | 15,223 | 3,525 | 4,120 | 3.7 | 6,116 | 9,106 | 6,127 | 8/9 | 0.4 | -2,940 | -3,013 | 0.05 | London at / below shuffled count at stage 1 |
| IR_AS08 | Asia | mkt | 4/150 | 327 | 10,772 | 590 | 3,005 | 3.6 | 5,702 | 5,070 | 5,862 | 8/11 | 0.3 | -2,930 | -2,855 | 0.05 | Asia stage-1 3.4x above shuffled chance |
| IR_LO05 | London | stpmkt | 6/150 | 625 | 20,715 | 3,210 | 6,388 | 3.2 | 9,071 | 11,644 | 9,306 | 9/11 | 0.5 | -3,005 | -3,019 | 0.05 | London at / below shuffled count at stage 1 |
| IR_NP01 | NY PM | stpmkt | 6/150 | 389 | 19,762 | 1,205 | 6,676 | 3.0 | 4,048 | 15,714 | 4,505 | 7/8 | 0.3 | -3,005 | -3,005 | 0.05 | AT CHANCE [W-PLAN-AS] |
| IR_NP08 | NY PM | mkt | 4/150 | 693 | 22,656 | -695 | 8,008 | 2.8 | 1,895 | 20,761 | 4,812 | 8/9 | 0.4 | -3,005 | -2,930 | 0.05 | NY PM about +15% over shuffled count |
| IR_LO08 | London | stplim2 | 4/150 | 879 | 16,146 | 2,435 | 6,247 | 2.6 | 5,393 | 10,753 | 7,527 | 6/8 | 0.5 | -3,005 | -5,193 | 0.05 | London at / below shuffled count at stage 1 |
| IR_LO03 | London | mkt | 8/150 | 499 | 16,650 | 1,240 | 6,649 | 2.5 | 3,428 | 13,222 | 6,011 | 8/9 | 0.2 | -3,010 | -2,774 | 0.05 | London at / below shuffled count at stage 1 |
| IR_LO06 | London | lim1pt | 4/150 | 1,105 | 16,657 | 10 | 6,847 | 2.4 | 8,516 | 8,141 | 9,066 | 7/10 | 0.4 | -3,005 | -2,779 | 0.05 | London at / below shuffled count at stage 1 |

Books failing a gate at this bracket and exit rule: IR_AS03, IR_AS04, IR_NP05.

### R2. Free target and stop (targets 4-25 pt, stops 45-150 pt, five entry orders): per book the cell with the best FOLD-A income/DD, then its fold-B (out-of-sample) ratio, ranked by full-sample income/DD; gates and luck applied to the pick

**Exit rule: 60-minute time exit.** 17 books pass.

| book | session | entry order | T/S pt | trades | income after slippage and commission $ | slippage $ | max DD $ | income / max DD (full) | fold A ratio (picked on) | fold B ratio (out of sample) | fold A $ | fold B $ | L6M $ | WF hits/picks | full stops per 100 | worst day $ | worst week $ | luck p | chance label |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| IR_NY09 | NY AM | stpmkt | 4/150 | 605 | 32,752 | 2,785 | 3,005 | 10.9 | 9.2 | 5.1 | 17,325 | 15,427 | 4,735 | 11/11 | 0.2 | -2,930 | -2,779 | 0.05 | NY AM at / below shuffled count at stage 1 (gate-level cover pending) |
| IR_NP03 | NY PM | stpmkt | 20/60 | 434 | 32,284 | 3,200 | 4,072 | 7.9 | 6.8 | 2.3 | 23,067 | 9,218 | 2,650 | 9/11 | 12.0 | -1,624 | -2,410 | 0.05 | NY PM about +15% over shuffled count |
| IR_NY08 | NY AM | lim1pt | 20/150 | 853 | 62,026 | 210 | 9,113 | 6.8 | 4.3 | 3.3 | 31,738 | 30,288 | 7,768 | 9/11 | 3.2 | -4,339 | -4,673 | 0.05 | NY AM at / below shuffled count at stage 1 (gate-level cover pending) |
| IR_NY10 | NY AM | stpmkt | 6/120 | 709 | 32,378 | 2,220 | 5,257 | 6.2 | 3.9 | 3.1 | 16,218 | 16,161 | 7,733 | 9/11 | 1.0 | -2,405 | -2,290 | 0.05 | NY AM at / below shuffled count at stage 1 (gate-level cover pending) |
| IR_NY06 | NY AM | mkt | 4/150 | 884 | 21,691 | 2,570 | 4,307 | 5.0 | 3.2 | 2.7 | 10,265 | 11,427 | 3,502 | 10/11 | 0.3 | -2,930 | -3,249 | 0.05 | above chance only with the full-stop limit (3x) [W-PLAN-AS] |
| IR_AS04 | Asia | mkt | 25/60 | 579 | 39,573 | -1,140 | 8,268 | 4.8 | 5.5 | 3.2 | 12,891 | 26,682 | 299 | 9/11 | 9.0 | -2,420 | -2,154 | 0.05 | Asia stage-1 3.4x above shuffled chance |
| IR_NP01 | NY PM | stpmkt | 4/90 | 405 | 13,665 | 1,270 | 3,248 | 4.2 | 1.9 | 3.6 | 6,044 | 7,621 | 2,040 | 7/10 | 0.7 | -1,805 | -1,805 | 0.05 | AT CHANCE [W-PLAN-AS] |
| IR_LO07 | London | lim1pt | 10/60 | 1,702 | 31,507 | 735 | 7,973 | 4.0 | 2.1 | 2.7 | 9,819 | 21,689 | 14,074 | 7/10 | 5.2 | -2,654 | -3,533 | 0.05 | London at / below shuffled count at stage 1 |
| IR_NY01 | NY AM | lim1pt | 15/150 | 472 | 38,006 | 180 | 9,691 | 3.9 | 5.7 | 1.3 | 25,491 | 12,514 | 3,831 | 9/11 | 2.3 | -4,105 | -3,514 | 0.05 | above chance [W-PLAN-AS] |
| IR_NY07 | NY AM | mkt | 4/150 | 606 | 20,517 | 1,170 | 5,484 | 3.7 | 2.6 | 2.3 | 7,875 | 12,642 | 4,545 | 8/11 | 0.5 | -3,005 | -3,005 | 0.05 | NY AM at / below shuffled count at stage 1 (gate-level cover pending) |
| IR_LO02 | London | stpmkt | 25/120 | 708 | 23,838 | 4,110 | 7,118 | 3.3 | 1.5 | 2.1 | 8,863 | 14,976 | 10,104 | 7/10 | 1.6 | -3,050 | -3,655 | 0.05 | London at / below shuffled count at stage 1 |
| IR_LO08 | London | stpmkt | 4/90 | 892 | 10,383 | 4,050 | 4,061 | 2.6 | 1.3 | 1.9 | 4,174 | 6,209 | 1,937 | 7/11 | 0.7 | -1,825 | -2,718 | 0.05 | London at / below shuffled count at stage 1 |
| IR_NP02 | NY PM | lim1pt | 4/150 | 530 | 11,755 | 35 | 5,076 | 2.3 | 5.6 | 0.5 | 9,407 | 2,348 | 2,107 | 8/11 | 0.4 | -3,010 | -2,709 | 0.05 | NY PM about +15% over shuffled count |
| IR_AS08 | Asia | lim0 | 6/120 | 287 | 8,696 | 190 | 4,163 | 2.1 | 7.9 | 0.8 | 5,249 | 3,447 | 5,712 | 8/10 | 0.3 | -2,475 | -2,360 | 0.05 | Asia stage-1 3.4x above shuffled chance |
| IR_LO05 | London | lim1pt | 10/150 | 576 | 15,542 | 410 | 7,672 | 2.0 | 0.9 | 1.6 | 3,577 | 11,965 | 9,585 | 6/8 | 0.3 | -3,145 | -3,935 | 0.10 | London at / below shuffled count at stage 1 |
| IR_LO04 | London | mkt | 4/90 | 453 | 7,937 | 1,575 | 4,394 | 1.8 | 0.9 | 1.3 | 2,276 | 5,661 | 4,701 | 3/5 | 1.1 | -1,810 | -1,810 | 0.05 | AT CHANCE [W-PLAN-AS] |
| IR_NP08 | NY PM | lim1pt | 20/120 | 624 | 24,135 | 220 | 14,437 | 1.7 | 2.9 | 0.2 | 20,798 | 3,336 | 11,556 | 6/10 | 4.6 | -7,669 | -5,833 | 0.10 | NY PM about +15% over shuffled count |

Fail a gate or luck: IR_AS02, IR_AS03, IR_AS07, IR_AS09, IR_LO01, IR_LO03, IR_LO06, IR_LO09, IR_NP05, IR_NP06, IR_NP07, IR_NP09, IR_NP10, IR_NY05.

**Exit rule: hold to the session bell (the engine exit_ts).** 16 books pass.

| book | session | entry order | T/S pt | trades | income after slippage and commission $ | slippage $ | max DD $ | income / max DD (full) | fold A ratio (picked on) | fold B ratio (out of sample) | fold A $ | fold B $ | L6M $ | WF hits/picks | full stops per 100 | worst day $ | worst week $ | luck p | chance label |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| IR_NY09 | NY AM | stpmkt | 4/120 | 605 | 33,222 | 2,750 | 2,405 | 13.8 | 11.6 | 5.7 | 19,575 | 13,647 | 2,255 | 10/11 | 0.3 | -2,405 | -2,405 | 0.05 | NY AM at / below shuffled count at stage 1 (gate-level cover pending) |
| IR_NP03 | NY PM | stplim2 | 25/90 | 422 | 44,683 | 860 | 5,992 | 7.5 | 7.0 | 2.3 | 30,820 | 13,862 | 2,295 | 8/11 | 10.0 | -1,810 | -4,424 | 0.05 | NY PM about +15% over shuffled count |
| IR_NY08 | NY AM | lim1pt | 20/120 | 856 | 62,542 | 70 | 8,658 | 7.2 | 4.9 | 2.7 | 39,104 | 23,438 | 2,403 | 9/11 | 6.7 | -4,019 | -7,029 | 0.05 | NY AM at / below shuffled count at stage 1 (gate-level cover pending) |
| IR_LO07 | London | lim1pt | 10/60 | 1,652 | 45,289 | 285 | 7,100 | 6.4 | 4.1 | 3.0 | 24,052 | 21,237 | 12,029 | 9/11 | 7.4 | -2,654 | -3,533 | 0.05 | London at / below shuffled count at stage 1 |
| IR_AS01 | Asia | lim1pt | 25/150 | 223 | 36,766 | 15 | 5,874 | 6.3 | 7.9 | 4.3 | 11,315 | 25,451 | 17,419 | 10/11 | 1.8 | -3,015 | -3,010 | 0.05 | above chance (14x) [W-PLAN-AS] |
| IR_AS07 | Asia | mkt | 10/150 | 407 | 27,460 | 80 | 5,416 | 5.1 | 4.7 | 3.1 | 10,720 | 16,740 | 14,823 | 10/11 | 1.0 | -3,005 | -3,005 | 0.05 | Asia stage-1 3.4x above shuffled chance |
| IR_NY01 | NY AM | lim1pt | 15/150 | 471 | 45,470 | 35 | 9,761 | 4.7 | 7.0 | 1.6 | 30,076 | 15,394 | 4,901 | 9/11 | 2.3 | -4,105 | -3,514 | 0.05 | above chance [W-PLAN-AS] |
| IR_NP01 | NY PM | lim0 | 15/150 | 385 | 38,257 | 0 | 9,031 | 4.2 | 1.5 | 5.1 | 13,309 | 24,947 | 7,059 | 9/11 | 1.8 | -3,005 | -3,789 | 0.05 | AT CHANCE [W-PLAN-AS] |
| IR_NY10 | NY AM | mkt | 25/150 | 714 | 57,259 | 1,260 | 14,031 | 4.1 | 5.5 | 1.5 | 36,373 | 20,887 | 15,814 | 6/10 | 4.8 | -3,510 | -6,640 | 0.05 | NY AM at / below shuffled count at stage 1 (gate-level cover pending) |
| IR_LO03 | London | lim1pt | 15/150 | 399 | 20,329 | 10 | 5,043 | 4.0 | 2.0 | 2.1 | 10,172 | 10,157 | 4,464 | 7/11 | 1.0 | -3,005 | -2,764 | 0.05 | London at / below shuffled count at stage 1 |
| IR_NP02 | NY PM | mkt | 4/150 | 605 | 20,127 | 975 | 5,015 | 4.0 | 5.6 | 1.5 | 12,760 | 7,367 | 4,352 | 10/11 | 0.2 | -2,930 | -2,554 | 0.05 | NY PM about +15% over shuffled count |
| IR_LO02 | London | lim1pt | 4/120 | 696 | 16,276 | 40 | 4,982 | 3.3 | 2.9 | 1.8 | 7,128 | 9,148 | 2,070 | 9/11 | 0.6 | -2,405 | -2,913 | 0.05 | London at / below shuffled count at stage 1 |
| IR_LO05 | London | stpmkt | 6/150 | 625 | 20,715 | 3,210 | 6,388 | 3.2 | 2.1 | 1.8 | 9,071 | 11,644 | 9,306 | 9/11 | 0.5 | -3,005 | -3,019 | 0.05 | London at / below shuffled count at stage 1 |
| IR_AS06 | Asia | stplim2 | 4/120 | 367 | 10,304 | 1,040 | 4,223 | 2.4 | 0.8 | 1.9 | 2,309 | 7,995 | 6,734 | 5/7 | 0.5 | -2,405 | -2,330 | 0.05 | Asia stage-1 3.4x above shuffled chance |
| IR_LO04 | London | mkt | 4/150 | 449 | 13,007 | 1,535 | 6,187 | 2.1 | 1.6 | 1.5 | 4,336 | 8,671 | 7,741 | 4/6 | 0.2 | -2,935 | -2,860 | 0.05 | AT CHANCE [W-PLAN-AS] |
| IR_LO08 | London | lim0 | 20/150 | 919 | 25,517 | 45 | 15,489 | 1.6 | 1.6 | 0.7 | 15,088 | 10,429 | 5,222 | 5/8 | 2.3 | -4,115 | -5,999 | 0.05 | London at / below shuffled count at stage 1 |

Fail a gate or luck: IR_AS02, IR_AS03, IR_AS04, IR_AS08, IR_AS09, IR_LO01, IR_LO06, IR_LO09, IR_NP05, IR_NP06, IR_NP07, IR_NP08, IR_NP09, IR_NP10, IR_NY05, IR_NY06, IR_NY07.

Selection-bias note: R2 picks the best of up to 200 cells per book, but on fold A only; the fold-B ratio column is the honest out-of-sample number (it is lower than the full-sample ratio everywhere, by about half). R1 (fixed bracket) has no such search.

### R3. Own-built and IR3-library bar books (survivors of the luck test at the base cell; targets 10-25 pt x stops 45-150 pt re-scored at 150 ms, 30-minute exit, all sessions pooled)

| book | entry order | T/S pt | trades | income after slippage and commission $ | slippage $ | max DD $ | income / max DD | fold A $ | fold B $ | L6M $ | WF hits/picks | full stops per 100 | worst day $ | worst week $ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cdr_120 fade3 | stpmkt | 15/120 | 5,925 | 140,573 | 22,470 | 20,807 | 6.8 | 13,986 | 126,587 | 72,710 | 9/11 | 5.4 | -7,476 | -15,157 |
| dlt_120 fade4 | stpmkt | 10/150 | 2,441 | 53,251 | 8,280 | 15,366 | 3.5 | 18,772 | 34,479 | 23,229 | 6/10 | 2.3 | -7,079 | -9,315 |
| trb_800 fade3 | stpmkt | 12/90 | 3,483 | 81,072 | 11,810 | 29,134 | 2.8 | 22,962 | 58,110 | 44,221 | 6/10 | 8.2 | -9,674 | -8,739 |
| tik_2560 fade3 | lim05 | 25/60 | 1,378 | 42,250 | 700 | 15,756 | 2.7 | 10,213 | 32,038 | 7,763 | 6/9 | 24.2 | -5,098 | -7,081 |
| vol_1000 fade3 | stplim0 | 12/120 | 4,625 | 46,430 | 1,090 | 25,034 | 1.9 | 20,055 | 26,375 | 15,090 | 7/9 | 5.1 | -9,833 | -10,607 |

Luck for the bars is the date-shift result of their base cell (surviving cells of the earlier section); chance label: not scored by W-PLAN-AS. These books trade all sessions and are NOT session-gated.

### SLEEVE: lots per book (0-4) searched to maximise sleeve income / sleeve max DD on FOLD A, shown on fold B; 1 lot = one contract per weight unit

**Exit rule: 60-minute time exit.**

| sleeve | weights (lots) | total lots | income after slippage and commission $ | max DD $ | income / DD | fold A / fold B ratio | L6M $ | worst day $ | worst week $ | full stops per 100 | slippage $ | mean pairwise daily corr of books | equal-weight reference ratio |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Asia | IR_AS08 x4, IR_AS04 x1 | 5 | 74,356 | 14,470 | 5.1 | 11.8 / 2.8 | 23,145 | -9,404 | -10,163 | 6.12 | -380 | 0.00 | 2.2 (all candidates x1) |
| London | BAR trb_800 fade3 x4, BAR vol_1000 fade3 x3, IR_LO04 x3, IR_LO02 x1, IR_LO07 x1, IR_LO08 x1 | 13 | 90,730 | 54,457 | 1.7 | 6.1 / 0.8 | 28,939 | -34,018 | -28,524 | 3.09 | 18,245 | 0.01 | 3.9 (all candidates x1) |
| NY AM | IR_NY07 x4, IR_NY09 x4, IR_NY10 x4, IR_NY01 x3, BAR dlt_120 fade4 x2, IR_NY08 x2, BAR trb_800 fade3 x1 | 20 | 782,738 | 58,527 | 13.4 | 23.1 / 7.1 | 154,906 | -17,188 | -33,929 | 3.99 | 40,550 | 0.02 | 15.8 (all candidates x1) |
| NY PM | IR_NP01 x4, IR_NP03 x4, IR_NP02 x3, BAR trb_800 fade3 x2, BAR cdr_120 fade3 x1, BAR tik_2560 fade3 x1, IR_NP08 x1 | 16 | 355,719 | 37,874 | 9.4 | 14.1 / 3.7 | 89,711 | -22,667 | -17,629 | 6.16 | 33,020 | 0.05 | 3.6 (all candidates x1) |
| all sessions | IR_AS04 x4, IR_AS08 x4, IR_LO04 x4, IR_NP01 x4, IR_NP02 x4, IR_NY10 x4, IR_NY01 x3, IR_NY09 x3, IR_NY07 x2, BAR dlt_120 fade4 x1, BAR trb_800 fade3 x1, IR_LO07 x1, IR_NP03 x1, IR_NP08 x1, IR_NY06 x1, IR_NY08 x1 | 39 | 1,015,290 | 37,507 | 27.1 | 35.7 / 14.0 | 232,161 | -31,546 | -19,901 | 4.14 | 54,860 | 0.01 | 20.3 (all candidates x1) |

Scaled to a drawdown budget (linear lot scaling; slippage per lot NOT re-priced: see the 2-lot gap below): multiply the weights by budget / max DD. For the build's whole-day max DD of $112,255 (IR5) the NY AM sleeve above would be run at x1.9 of the weights below.

- Asia sleeve caps (picked on fold A): daily loss cap none, full-stops-per-day cap 1 -> income $71,382, max DD $15,568, ratio 4.6 (no caps: ratio 5.1); fold B ratio 2.4.
- London sleeve caps (picked on fold A): daily loss cap none, full-stops-per-day cap none -> income $90,730, max DD $54,457, ratio 1.7 (no caps: ratio 1.7); fold B ratio 0.8.
- NY AM sleeve caps (picked on fold A): daily loss cap none, full-stops-per-day cap none -> income $782,738, max DD $58,527, ratio 13.4 (no caps: ratio 13.4); fold B ratio 7.1.
- NY PM sleeve caps (picked on fold A): daily loss cap $2,500, full-stops-per-day cap 2 -> income $385,285, max DD $34,266, ratio 11.2 (no caps: ratio 9.4); fold B ratio 4.6.

**Exit rule: hold to the session bell (the engine exit_ts).**

| sleeve | weights (lots) | total lots | income after slippage and commission $ | max DD $ | income / DD | fold A / fold B ratio | L6M $ | worst day $ | worst week $ | full stops per 100 | slippage $ | mean pairwise daily corr of books | equal-weight reference ratio |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Asia | BAR vol_1000 fade3 x2, IR_AS01 x2, BAR cdr_120 fade3 x1, IR_AS06 x1, IR_AS07 x1 | 7 | 95,337 | 16,264 | 5.9 | 9.2 / 3.6 | 35,410 | -9,598 | -12,006 | 1.62 | 4,795 | 0.01 | 5.9 (all candidates x1) |
| London | BAR trb_800 fade3 x4, BAR vol_1000 fade3 x3, IR_LO02 x2, IR_LO03 x2, IR_LO04 x1, IR_LO05 x1, IR_LO07 x1 | 14 | 153,411 | 53,302 | 2.9 | 11.6 / 1.2 | 30,864 | -39,668 | -31,068 | 3.65 | 9,755 | -0.00 | 5.2 (all candidates x1) |
| NY AM | IR_NY09 x4, IR_NY01 x3, IR_NY10 x2, BAR dlt_120 fade4 x1, IR_NY08 x1 | 11 | 511,095 | 45,458 | 11.2 | 28.8 / 4.6 | 74,081 | -13,107 | -23,168 | 3.34 | 18,175 | 0.03 | 17.4 (all candidates x1) |
| NY PM | IR_NP02 x4, IR_NP03 x3, BAR cdr_120 fade3 x2, BAR dlt_120 fade4 x1, BAR tik_2560 fade3 x1, BAR trb_800 fade3 x1 | 12 | 353,167 | 53,820 | 6.6 | 11.6 / 2.6 | 74,600 | -16,397 | -18,802 | 6.00 | 26,110 | 0.06 | 5.7 (all candidates x1) |
| all sessions | IR_AS01 x4, IR_AS07 x4, IR_LO02 x4, IR_LO04 x4, IR_AS06 x3, IR_NY01 x3, IR_NY09 x3, IR_LO03 x2, IR_LO07 x2, IR_NY10 x2, BAR dlt_120 fade4 x1, BAR trb_800 fade3 x1, IR_LO05 x1, IR_LO08 x1, IR_NP01 x1, IR_NP02 x1, IR_NP03 x1, IR_NY08 x1 | 39 | 1,232,941 | 50,016 | 24.7 | 48.2 / 12.8 | 372,585 | -28,598 | -37,946 | 4.20 | 46,515 | 0.01 | 30.1 (all candidates x1) |

Scaled to a drawdown budget (linear lot scaling; slippage per lot NOT re-priced: see the 2-lot gap below): multiply the weights by budget / max DD. For the build's whole-day max DD of $112,255 (IR5) the NY AM sleeve above would be run at x2.5 of the weights below.

- Asia sleeve caps (picked on fold A): daily loss cap none, full-stops-per-day cap none -> income $95,337, max DD $16,264, ratio 5.9 (no caps: ratio 5.9); fold B ratio 3.6.
- London sleeve caps (picked on fold A): daily loss cap none, full-stops-per-day cap none -> income $153,411, max DD $53,302, ratio 2.9 (no caps: ratio 2.9); fold B ratio 1.2.
- NY AM sleeve caps (picked on fold A): daily loss cap none, full-stops-per-day cap none -> income $511,095, max DD $45,458, ratio 11.2 (no caps: ratio 11.2); fold B ratio 4.6.
- NY PM sleeve caps (picked on fold A): daily loss cap $1,500, full-stops-per-day cap none -> income $337,630, max DD $53,158, ratio 6.4 (no caps: ratio 6.6); fold B ratio 2.2.

### IR_AS01 RECONCILIATION (exact engine 31.1k at 2 lots, 0 full stops, luck passed, vs tick tape 6.8k at 1 lot, fold A -1.3k)

| hold limit | entry order (150 ms) | delay | trades | full stops | time exits | bell exits | income after slippage and commission $ (1 lot) | fold A $ | fold B $ | max DD $ | income / DD | median hold (min) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 60min | mkt | 150 | 327 | 0 | 40 | 8 | 4,442 | -674 | 5,117 | 2,490 | 1.8 | 4 |
| 60min | lim0 | 150 | 295 | 0 | 36 | 7 | 3,032 | -2,193 | 5,225 | 3,555 | 0.9 | 4 |
| 60min | lim1pt | 150 | 228 | 0 | 22 | 2 | 6,836 | -1,295 | 8,131 | 2,628 | 2.6 | 3 |
| 60min | stpmkt | 150 | 253 | 0 | 32 | 8 | -270 | -2,637 | 2,368 | 4,109 | -0.1 | 3 |
| 120min | mkt | 150 | 326 | 0 | 25 | 10 | 9,887 | 2,196 | 7,692 | 1,735 | 5.7 | 4 |
| 120min | lim0 | 150 | 295 | 0 | 24 | 9 | 7,757 | -123 | 7,880 | 2,335 | 3.3 | 4 |
| 120min | lim1pt | 150 | 228 | 0 | 16 | 4 | 7,731 | -685 | 8,416 | 1,888 | 4.1 | 3 |
| 120min | stpmkt | 150 | 252 | 0 | 22 | 8 | 4,785 | 2,243 | 2,543 | 2,391 | 2.0 | 3 |
| bell | mkt | 150 | 324 | 0 | 0 | 24 | 15,097 | 4,715 | 10,381 | 1,469 | 10.3 | 4 |
| bell | lim0 | 150 | 294 | 0 | 0 | 23 | 12,242 | 2,407 | 9,835 | 1,439 | 8.5 | 4 |
| bell | lim1pt | 150 | 227 | 0 | 0 | 14 | 11,816 | 2,090 | 9,726 | 756 | 15.6 | 3 |
| bell | stpmkt | 150 | 251 | 1 | 0 | 22 | 5,725 | 1,818 | 3,907 | 3,005 | 1.9 | 3 |

Evidence: (a) the engine event file IR_AS01 carries exit_ts: median hold 260 minutes, maximum 479, i.e. the engine HOLDS TO THE SESSION BELL (02:00 ET); the tick-tape table in this page forced a 60-minute time exit on every manifest book (40 of 327 AS01 trades hit it, each a scratch at market, and the late winners were cut). (b) Replaying the same 327 events on the tick tape with the engine exit (hold to the bell): market entry gives $15.1k at 1 lot (engine: $31.1k / 2 lots = $15.6k per lot, 3% apart), fold A $4.7k (engine $8.9k / 2 = $4.5k per lot), fold B $10.4k (engine $22.2k / 2 = $11.1k per lot), 0 full stops (engine 0), max DD $1.5k. So the exact engine and the tick tape AGREE once the same exit is used; the 60-minute exit alone explains the difference (6.8k vs 15k, fold A -1.3k vs +4.7k). (c) Fills are not the issue: entry order type changes the result by less than the exit does (market $15.1k, limit at the signal $12.3k, limit 1 pt pull-back $11.8k with DD $0.76k, stop-market $5.7k: a stop-market entry is the wrong order for this fade). Differences left: the engine enters at the open of the second after the signal plus one tick; my market entry is the first print after signal + 1 s + 150 ms at the estimated ask (slippage $655 in 327 trades); the engine counts the target on 1-second bars trading through by one tick, I use tick prints through by one tick (stricter: fewer wins at the margin).
**VERDICT AS01:** correct for a live MARKET entry that holds to the session bell: it is the best book on the ranking at its own bracket (4/150): income/DD 10.3 with a market order (DD $1.5k) and 15.6 with a 1-pt pull-back limit (DD $0.76k, but 30% of signals unfilled), luck p 0.05, folds A and B positive, 10 of 10 walk-forward picks. It is wrong only if the build forces a 60-minute exit on it. So AS01 should NOT be dropped behind AS04 / AS02: on the bell exit it ranks first in Asia (AS02 at its bell-exit pick: 5.8 with a pull-back limit, AS04 fails the gates at the bell exit at 4/150 and passes only with a 60-minute exit). Its risk is not the full stop (0 in 227-324 trades) but the long hold: median 4 h, max DD $0.76k (limit) to $1.5k (market) at 1 lot over 42 months; code it with the bell exit and the loser stack as insurance. If the build must use a 60-minute exit on every inverted-R book, AS01 drops out of the gate and the Asia order is AS04 (60-min: ratio 4.8, 25 pt target / 60 stop, 9 full stops per 100) then AS02.

### SHARED ONE-SECOND PROCESSING OR OWN STRATEGY INSTANCE (per ranked book; delay ladder of the 60-minute-exit scoring at the book's ranked entry order; reaction-time half-life from the signal table: generic fade signals build over 5-30 s, so the signal itself is still valid after 1 s)

| book | entry order | T/S | survives up to (60-min exit scoring) | execution |
|---|---|---|---|---|
| IR_NY09 | stpmkt | 4/150 | 1000 ms | shares the build's one-second processing (send the order within about one second of the signal second) |
| IR_NY07 | stpmkt | 4/150 | 150 ms | needs sub-second processing: on-tick handling of the order within 150 ms (own instance, or a pre-staged resting order) |
| IR_NY06 | mkt | 4/150 | 300 ms | needs sub-second processing: on-tick handling of the order within 300 ms (own instance, or a pre-staged resting order) |
| IR_NP06 | stpmkt | 4/150 | 1000 ms | shares the build's one-second processing (send the order within about one second of the signal second) |
| IR_NY01 | mkt | 4/150 | 500 ms | needs sub-second processing: on-tick handling of the order within 500 ms (own instance, or a pre-staged resting order) |
| IR_NP03 | stpmkt | 4/150 | 1000 ms | shares the build's one-second processing (send the order within about one second of the signal second) |
| IR_NY10 | stpmkt | 6/150 | 1000 ms | shares the build's one-second processing (send the order within about one second of the signal second) |
| IR_AS02 | lim0 | 4/150 | 1000 ms | shares the build's one-second processing (send the order within about one second of the signal second) |
| IR_NY05 | mkt | 6/150 | 500 ms | needs sub-second processing: on-tick handling of the order within 500 ms (own instance, or a pre-staged resting order) |
| IR_NP02 | mkt | 4/150 | 500 ms | needs sub-second processing: on-tick handling of the order within 500 ms (own instance, or a pre-staged resting order) |
| IR_LO02 | stpmkt | 4/150 | 1000 ms | shares the build's one-second processing (send the order within about one second of the signal second) |
| IR_LO05 | stpmkt | 6/150 | 1000 ms | shares the build's one-second processing (send the order within about one second of the signal second) |
| IR_NP08 | mkt | 4/150 | fails gates | n/a: fails the gates at this entry order under the 60-minute-exit scoring (see the hold-to-bell ranking) |
| IR_NP07 | stplim2 | 4/150 | fails gates | n/a: fails the gates at this entry order under the 60-minute-exit scoring (see the hold-to-bell ranking) |

Rule of thumb from the table: stop-market / stop-limit books that survive 1,000 ms are resting stops at the signal level +1 pt, which one-second processing can place in time; market-entry books that survive only 50-300 ms (AS04, LO07, NY06 at the strict reading) need on-tick handling or a pre-staged stop-limit.

### THE 2-LOT SCALING GAP (UNTESTED)

Every dollar in this section is 1 lot (the engine event files carry 2 lots; the sleeve weights are lots on the 1-lot per-trade records, multiplied linearly). More lots change the fills in four ways this tape cannot price: (1) a market or stop-market order of 2-4 lots walks the book: with 1 lot the fill is the best ask/bid (estimated from the aggressor side, one-tick spread); at 4 lots the second to fourth lot can sit one or more ticks away when the top of book is thin (MBO shows 1-5 lots at the touch in fast periods), so slippage per lot is higher, not equal; (2) a resting limit or target of N lots joins the queue as one order of size N: it fills in pieces and the last lots fill only when price trades through, so the target fill rate falls with size and partial fills leave a runner; (3) queue position matters more because ahead-of-us size is the same but our size is larger; (4) a 150 ms delay costs more because more size needs more liquidity at the new price. What was measured: nothing at 2 lots. Slippage per lot at 1 lot is the lower bound. To test it: replay the same orders into the L3 MBO book with size N and walk the book for market legs (the replay engine exists: code/ir2/IR2_l3.py): not done, flagged UNTESTED.


## SURVIVORS (walk-forward gate + date-shift luck test, after slippage and commission, 1 lot): READ THIS FIRST

A SURVIVOR is positive in fold A (2023-04..2025-03) and fold B (2025-04..2026-10), has walk-forward persistence >= 0.58 (bar books) and beats the date-shifted placements of its own entries (p <= 0.10). Everything below this section that is not listed here is a candidate only.

Own-built bars (renko / range / volume), 7 survivor cells:
- vol_1000 fade3 10/150 stplim2: survives 1000 ms, fold A $18,034 / fold B $34,141, walk-forward 9/11 = 0.82, luck p 0.05, L6M after slippage+commission $21,533, max DD $20,866
- vol_1000 fade3 10/150 stpmkt: survives 1000 ms, fold A $18,040 / fold B $32,793, walk-forward 9/11 = 0.82, luck p 0.05, L6M after slippage+commission $22,429, max DD $20,871
- vol_1000 fade3 10/150 stplim4: survives 1000 ms, fold A $18,040 / fold B $31,647, walk-forward 9/11 = 0.82, luck p 0.05, L6M after slippage+commission $21,864, max DD $20,871
- ur_20 fade4 15/150 mkt: survives 0 ms, fold A $23,607 / fold B $23,067, walk-forward 4/6 = 0.67, luck p 0.05, L6M after slippage+commission $62,579, max DD $29,995
- vol_1000 fade3 10/150 stplim0: survives 1000 ms, fold A $16,063 / fold B $29,672, walk-forward 8/10 = 0.80, luck p 0.05, L6M after slippage+commission $20,004, max DD $20,806
- ur_20 fade4 15/90 mkt: survives 0 ms, fold A $27,862 / fold B $8,389, walk-forward 3/5 = 0.60, luck p 0.10, L6M after slippage+commission $62,292, max DD $24,273
- vol_1000 fade3 15/150 stplim0: survives 500 ms, fold A $38 / fold B $34,775, walk-forward 5/7 = 0.71, luck p 0.05, L6M after slippage+commission $17,583, max DD $17,069

IR3 library bars, 17 survivor cells:
- cdr_120 fade3 15/150 stpmkt: survives 1000 ms, fold A $16,575 / fold B $105,518, walk-forward 10/11 = 0.91, luck p 0.05, L6M after slippage+commission $61,386, max DD $14,020
- cdr_120 fade3 15/150 stplim2: survives 1000 ms, fold A $16,855 / fold B $100,780, walk-forward 10/11 = 0.91, luck p 0.05, L6M after slippage+commission $59,470, max DD $13,864
- cdr_120 fade3 15/90 stpmkt: survives 1000 ms, fold A $11,316 / fold B $77,594, walk-forward 6/9 = 0.67, luck p 0.05, L6M after slippage+commission $42,511, max DD $22,463
- cdr_120 fade3 15/90 stplim2: survives 1000 ms, fold A $11,596 / fold B $74,365, walk-forward 6/9 = 0.67, luck p 0.05, L6M after slippage+commission $42,180, max DD $22,998
- trb_800 fade3 10/150 stpmkt: survives 1000 ms, fold A $34,585 / fold B $38,531, walk-forward 8/10 = 0.80, luck p 0.05, L6M after slippage+commission $36,840, max DD $17,056
- trb_800 fade3 10/150 stplim2: survives 1000 ms, fold A $34,390 / fold B $36,154, walk-forward 8/10 = 0.80, luck p 0.05, L6M after slippage+commission $36,269, max DD $17,056
- trb_800 fade3 15/150 stplim2: survives 1000 ms, fold A $28,917 / fold B $41,366, walk-forward 6/9 = 0.67, luck p 0.10, L6M after slippage+commission $36,983, max DD $13,594
- trb_800 fade3 15/150 stpmkt: survives 1000 ms, fold A $29,202 / fold B $37,557, walk-forward 7/10 = 0.70, luck p 0.10, L6M after slippage+commission $37,839, max DD $13,594
- trb_800 fade3 15/90 stpmkt: survives 150 ms, fold A $11,592 / fold B $49,086, walk-forward 6/10 = 0.60, luck p 0.05, L6M after slippage+commission $42,220, max DD $9,487
- trb_800 fade3 10/90 stpmkt: survives 1000 ms, fold A $17,690 / fold B $40,846, walk-forward 6/10 = 0.60, luck p 0.05, L6M after slippage+commission $33,414, max DD $15,222
- trb_800 fade3 15/90 stplim2: survives 150 ms, fold A $11,287 / fold B $46,479, walk-forward 6/10 = 0.60, luck p 0.05, L6M after slippage+commission $41,350, max DD $9,487
- dlt_120 fade4 10/150 stpmkt: survives 500 ms, fold A $19,017 / fold B $35,880, walk-forward 7/10 = 0.70, luck p 0.05, L6M after slippage+commission $32,207, max DD $9,002
- trb_800 fade3 10/90 stplim2: survives 1000 ms, fold A $17,485 / fold B $36,719, walk-forward 6/10 = 0.60, luck p 0.05, L6M after slippage+commission $30,829, max DD $15,222
- dlt_120 fade4 10/150 stplim2: survives 0 ms, fold A $16,541 / fold B $37,423, walk-forward 7/10 = 0.70, luck p 0.05, L6M after slippage+commission $33,876, max DD $8,992
- dlt_120 fade4 10/90 stpmkt: survives 1000 ms, fold A $19,259 / fold B $26,230, walk-forward 8/10 = 0.80, luck p 0.05, L6M after slippage+commission $16,546, max DD $15,206
- dlt_120 fade4 10/90 stplim2: survives 1000 ms, fold A $17,069 / fold B $24,563, walk-forward 8/10 = 0.80, luck p 0.05, L6M after slippage+commission $17,729, max DD $13,376
- tik_2560 fade3 10/90 lim05: survives 1000 ms, fold A $9,538 / fold B $6,813, walk-forward 5/7 = 0.71, luck p 0.10, L6M after slippage+commission $13,512, max DD $9,022

W-PLAN-AS manifest books (own triggers; folds + luck, no walk-forward persistence gate), 20 survivor books:
- IR_AS04 (Asia, with, 4/150 pt) stop-limit +1pt, 2 ticks: survives 50 ms, fold A $1,663 / fold B $9,733 / L6M $1,396, history income after slippage and commission $11,396, max DD $2,522, slippage $1,800 (before-slippage income $15,490), luck p 0.05
- IR_AS02 (Asia, with, 4/150 pt) limit at signal price: survives 1000 ms, fold A $561 / fold B $7,202 / L6M $3,313, history income after slippage and commission $7,763, max DD $1,921, slippage $85 (before-slippage income $9,460), luck p 0.05
- IR_AS07 (Asia, with, 4/150 pt) market: survives 0 ms only, fold A $3,424 / fold B $3,109 / L6M $3,914, history income after slippage and commission $6,533, max DD $5,421, slippage $420 (before-slippage income $9,165), luck p 0.05
- IR_AS08 (Asia, with, 4/150 pt) stop-market +1pt: survives 1000 ms, fold A $3,182 / fold B $3,276 / L6M $4,136, history income after slippage and commission $6,458, max DD $3,035, slippage $2,095 (before-slippage income $9,855), luck p 0.05
- IR_AS03 (Asia, fade, 4/150 pt) market: survives 0 ms only, fold A $1,735 / fold B $3,085 / L6M $1,786, history income after slippage and commission $4,820, max DD $2,840, slippage $465 (before-slippage income $6,660), luck p 0.10
- IR_LO02 (London, fade, 4/150 pt) stop-market +1pt: survives 1000 ms, fold A $2,332 / fold B $11,232 / L6M $6,787, history income after slippage and commission $13,564, max DD $4,212, slippage $3,275 (before-slippage income $20,590), luck p 0.05
- IR_LO05 (London, fade, 6/150 pt) stop-market +1pt: survives 1000 ms, fold A $3,001 / fold B $10,054 / L6M $5,556, history income after slippage and commission $13,055, max DD $4,757, slippage $3,150 (before-slippage income $19,245), luck p 0.05
- IR_LO08 (London, fade, 4/150 pt) stop-market +1pt: survives 1000 ms, fold A $3,719 / fold B $5,514 / L6M $3,687, history income after slippage and commission $9,233, max DD $6,929, slippage $3,800 (before-slippage income $17,350), luck p 0.05
- IR_LO04 (London, fade, 4/150 pt) market: survives 500 ms, fold A $1,766 / fold B $4,246 / L6M $4,221, history income after slippage and commission $6,012, max DD $5,779, slippage $1,355 (before-slippage income $9,555), luck p 0.05
- IR_NY09 (NY AM, with, 4/150 pt) stop-market +1pt: survives 1000 ms, fold A $14,400 / fold B $15,437 / L6M $4,735, history income after slippage and commission $29,837, max DD $3,005, slippage $1,070 (before-slippage income $33,845), luck p 0.05
- IR_NY10 (NY AM, with, 6/150 pt) stop-market +1pt: survives 1000 ms, fold A $15,908 / fold B $12,895 / L6M $6,308, history income after slippage and commission $28,803, max DD $7,072, slippage $1,695 (before-slippage income $33,920), luck p 0.05
- IR_NY08 (NY AM, with, 4/150 pt) stop-market +1pt: survives 1000 ms, fold A $5,846 / fold B $19,254 / L6M $8,719, history income after slippage and commission $25,100, max DD $14,958, slippage $1,460 (before-slippage income $31,255), luck p 0.05
- IR_NY07 (NY AM, with, 4/150 pt) stop-market +1pt: survives 150 ms, fold A $3,515 / fold B $20,700 / L6M $11,199, history income after slippage and commission $24,214, max DD $2,934, slippage $1,365 (before-slippage income $28,275), luck p 0.05
- IR_NY05 (NY AM, with, 6/150 pt) market: survives 500 ms, fold A $4,044 / fold B $19,827 / L6M $11,355, history income after slippage and commission $23,871, max DD $5,955, slippage $2,560 (before-slippage income $31,155), luck p 0.05
- IR_NY06 (NY AM, with, 4/150 pt) market: survives 300 ms, fold A $8,925 / fold B $13,402 / L6M $5,477, history income after slippage and commission $22,327, max DD $4,297, slippage $2,905 (before-slippage income $29,535), luck p 0.05
- IR_NY01 (NY AM, with, 4/150 pt) stop-market +1pt: survives 1000 ms, fold A $9,517 / fold B $11,255 / L6M $4,572, history income after slippage and commission $20,772, max DD $3,325, slippage $1,200 (before-slippage income $24,305), luck p 0.05
- IR_NP06 (NY PM, with, 4/150 pt) stop-market +1pt: survives 1000 ms, fold A $3,782 / fold B $15,873 / L6M $5,919, history income after slippage and commission $19,655, max DD $4,433, slippage $2,440 (before-slippage income $27,545), luck p 0.05
- IR_NP01 (NY PM, with, 6/150 pt) limit 1 pt pull-back: survives 1000 ms, fold A $1,114 / fold B $17,409 / L6M $7,140, history income after slippage and commission $18,523, max DD $8,043, slippage $40 (before-slippage income $20,465), luck p 0.05
- IR_NP03 (NY PM, fade, 4/150 pt) stop-market +1pt: survives 1000 ms, fold A $5,707 / fold B $9,133 / L6M $4,165, history income after slippage and commission $14,840, max DD $3,289, slippage $1,085 (before-slippage income $18,040), luck p 0.05
- IR_NP02 (NY PM, with, 4/150 pt) market: survives 500 ms, fold A $9,370 / fold B $3,367 / L6M $4,322, history income after slippage and commission $12,738, max DD $4,565, slippage $1,660 (before-slippage income $17,350), luck p 0.05


## ANSWER FIRST

- Scored 53,298 cells (47 bar configs x 3 triggers x 9 brackets x 7 entry order types x 6 order delays 0/50/150/300/500/1000 ms). At 0 ms 255 cells qualify under the pilot rule (218 with >= 300 trades) = 2.9% of cells; the pilot rule is passed by luck / geometry in part (placebo below), so only the SURVIVORS section above is a survivor claim.
- How long the qualifiers (>= 300 trades) survive added order delay: survive 0 ms only: 39 | up to 50 ms: 12 | 150 ms: 13 | 300 ms: 15 | 500 ms: 25 | 1000 ms (all delays tested): 114 books.
- By bar speed: range fast (<=8 pt): 3 qualifiers, 1 survive the full 1,000 ms ladder; range slow (>=10 pt): 51 qualifiers, 31 survive the full 1,000 ms ladder; renko fast (<=8 pt): 12 qualifiers, 3 survive the full 1,000 ms ladder; renko slow (>=10 pt): 119 qualifiers, 57 survive the full 1,000 ms ladder; volume (50-2000 contracts): 33 qualifiers, 22 survive the full 1,000 ms ladder.
- PLAIN READING (pilot rule, before the gate): the books that keep qualifying under added order delay are the SLOW bars (renko 15-30 pt, range 20-30 pt, medium renko 20-30 pt): a brick lasts minutes, the signal is still valid a second later; the FAST bars (2-8 pt) almost never qualify. After the walk-forward gate and the date-shift luck test the survivor list (top of page) is much shorter and is dominated by STOP / STOP-LIMIT entries that wait for price to confirm (the confirmation filter) on flow-based bars (cumulative-delta range, tick-run, delta, volume 1000), which survive the full 1,000 ms ladder because the order is a resting stop, not a reaction.
- PLACEBO (coin-flip direction on the same cells, 8 configs): real qualifier rate clearly above placebo only for cr_20, ur_30, ur_8; for mr_20, rg_30, ur_20, ur_6 the placebo qualifies as often (or more) as the real signal, so the pilot rule is passed by geometry / the 6-month drift there and those qualifiers are NOT evidence of an entry edge. mr_2 and ur_8 (the fast-bar candidates) have zero placebo qualifiers but fail the walk-forward fold test (section WALK-FORWARD GATE).
- ORDER TYPE (same signals, all entry types): LIMIT entries (at the close, 1/2-brick pull-back) have the smallest slippage but suffer adverse selection: the signals they MISS would have made +$56 (pull-back) to +$147 (close) each at a market entry (see the order-type table). STOP entries (stop-market, stop-limit) are the opposite: they fill only after price confirms (runs through the next-brick level) and the signals they miss would have LOST about $28-31 each, so the trigger works as a confirmation filter; stop-market pays 1.2 ticks of slippage on average at 0 ms and more with delay, stop-limit offset 0 pays none but fills only when price comes back to the trigger (15% fill rate across all candidate books, lower income than offset 2-4); market at the bar close pays about 0.25 ticks at 0 ms and 0.9 ticks at 150 ms. Per-book best type and what the stop-limit costs or saves: table below.
- L3 (order-by-order) vs without (12 sampled days, section L3): the queue-aware limit fill beats the print-tape "through by one tick" rule by about +1 point of fill rate and $3-5 per fill for targets 4-15 pt (limit at the close +$3.3/fill at 4 pt; pull-back limit +$3.7 to +$5.2/fill at 4-10 pt), nothing or slightly negative at 20-25 pt targets; by hold time the gain is in trades held over 30 s (+$1.5 to +$4.7 per trade) and about 0 for holds under 30 s; both folds and all four speed buckets improve ($2-4.5 per fill). Step-in placement changed nothing; pull-cancel is mixed (+/- 1-3%); the L2-depth-only queue equals the L3 replay to within $0.2 per fill at every target size and hold time. So the part that needs L3 (order by order) is only PROVING the queue; the live order needs L2 depth only.
## BOOKS (top candidates by net at 0 ms per bar group; best entry order type per book; all $ over the 6-month window, 1 lot)

| bar | trigger | target/stop pt | best entry order | trades | fill rate | win% | full stops/100 | INCOME before slippage (ideal backtest) | slippage $: entry|target|managed|full stop | slippage total | % of before | slippage conservative stress (+1 tick on market/stop legs) | commission | INCOME after slippage and commission | max DD | months + of 6 | survives up to | speed bucket where it stops (at 150 ms) | stand-aside rule | price of the rule |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| rg_3 | fade3 | 15/90 | stop-market at next-brick level | 14,511 | 43% | 77% | 7.0 | 179,915 | 126,630|0|5,260|2,655 | 134,545 | 75% | 225,290 | 70,233 | 57,062 | 54,503 | 5 | 0 ms ONLY | normal | none needed | 0 |
| rg_8 | fade3 | 15/150 | stop-market at next-brick level | 6,998 | 31% | 80% | 2.7 | 89,645 | 47,335|0|2,575|505 | 50,415 | 56% | 92,775 | 33,870 | 26,505 | 52,009 | 4 | 1000 ms | slow | none needed | 0 |
| rg_30 | fade4 | 15/150 | market at bar close | 1,985 | 100% | 83% | 3.2 | 51,620 | -17,480|0|585|145 | -16,750 | -32% | -4,965 | 9,607 | 52,293 | 19,200 | 5 | 50 ms | very fast | no entry when bricks/min >= 15 | 2,415 |
| rg_30 | fade4 | 15/90 | market at bar close | 2,072 | 100% | 81% | 8.3 | 38,260 | -18,075|0|420|400 | -17,255 | -45% | -4,800 | 10,028 | 46,832 | 27,597 | 4 | 300 ms | very fast | no entry when bricks/min >= 15 | 934 |
| rg_30 | fade3 | 15/90 | limit pull-back 1/2 brick | 1,302 | 31% | 85% | 10.9 | 41,625 | 0|0|90|375 | 465 | 1% | 1,450 | 6,302 | 34,858 | 18,955 | 4 | 1000 ms | none | no entry when bricks/min >= 15 | 924 |
| rg_20 | fade4 | 15/150 | stop-limit offset 2 ticks | 747 | 17% | 87% | 4.7 | 35,685 | 2,160|0|135|65 | 2,360 | 7% | 2,870 | 3,615 | 29,900 | 11,623 | 5 | 1000 ms | slow | none needed | 0 |
| ur_8 | fade4 | 15/150 | stop-limit offset 0 | 4,510 | 41% | 82% | 3.0 | 124,170 | 0|0|1,590|285 | 1,875 | 2% | 6,230 | 21,828 | 69,422 | 32,754 | 4 | 1000 ms | none | no entry when bricks/min >= 15 | 5,924 |
| mr_2 | fade4 | 15/150 | stop-limit offset 4 ticks | 12,973 | 57% | 77% | 2.2 | 206,140 | 71,795|0|6,550|745 | 79,090 | 38% | 95,790 | 62,789 | 65,216 | 48,888 | 4 | 500 ms | none | none needed | 0 |
| ur_6 | cont3 | 10/150 | stop-market at next-brick level | 11,409 | 52% | 86% | 1.9 | 123,495 | 38,665|0|3,115|640 | 42,420 | 34% | 108,110 | 55,220 | 56,665 | 76,955 | 4 | 150 ms | normal | no entry when bricks/min >= 15 | 17,458 |
| ur_5 | cont3 | 15/150 | market at bar close | 12,365 | 100% | 77% | 2.2 | 99,340 | 56,055|0|6,310|665 | 63,030 | 63% | 140,710 | 59,847 | 36,333 | 99,466 | 4 | 0 ms ONLY | slow | no entry when bricks/min >= 6 | 53,776 |
| cr_20 | fade3 | 15/90 | market at bar close | 3,052 | 100% | 81% | 8.1 | 85,400 | 3,990|0|780|620 | 5,390 | 6% | 23,820 | 14,772 | 70,013 | 30,397 | 4 | 1000 ms | fast | none needed | 0 |
| ur_20 | fade4 | 15/150 | market at bar close | 2,370 | 100% | 83% | 3.2 | 71,625 | 1,100|0|780|355 | 2,235 | 3% | 16,285 | 11,471 | 62,579 | 29,995 | 5 | 1000 ms | very fast | no entry when bricks/min >= 6 | 8,150 |
| ur_20 | fade4 | 15/90 | market at bar close | 2,481 | 100% | 82% | 8.1 | 70,135 | 1,550|0|575|480 | 2,605 | 4% | 17,460 | 12,008 | 62,292 | 24,273 | 5 | 1000 ms | very fast | no entry when bricks/min >= 15 | 49 |
| cr_20 | fade3 | 10/90 | market at bar close | 3,070 | 100% | 87% | 6.2 | 70,645 | 4,030|0|475|490 | 4,995 | 7% | 22,395 | 14,859 | 47,811 | 29,925 | 4 | 1000 ms | fast | no entry when bricks/min >= 6 | 1,590 |
| vol_500 | fade4 | 15/90 | limit pull-back 1/2 brick | 3,583 | 52% | 81% | 8.6 | 75,315 | 0|0|765|735 | 1,500 | 2% | 5,145 | 17,342 | 56,473 | 20,923 | 5 | 1000 ms | slow | no entry when bricks/min >= 6 | 5,649 |
| vol_500 | cont3 | 10/90 | stop-limit offset 2 ticks | 3,574 | 26% | 87% | 7.0 | 49,185 | 6,170|0|380|470 | 7,020 | 14% | 9,320 | 17,298 | 24,337 | 21,646 | 4 | 150 ms | normal | no entry when bricks/min >= 15 | 1,917 |
| vol_1000 | fade3 | 10/150 | stop-market at next-brick level | 1,308 | 17% | 90% | 3.1 | 29,880 | 5,020|0|180|60 | 5,260 | 18% | 12,470 | 6,331 | 22,429 | 20,871 | 4 | 1000 ms | none | none needed | 0 |
| vol_1000 | fade3 | 15/150 | stop-market at next-brick level | 1,231 | 16% | 86% | 4.9 | 27,845 | 4,780|0|220|70 | 5,070 | 18% | 12,140 | 5,958 | 21,697 | 17,129 | 4 | 1000 ms | normal | no entry when bricks/min >= 6 | 2,009 |

Columns: INCOME before slippage = the same cell scored with every fill at its intended price and no delay (the backtest-style number; commission excluded). Slippage legs are measured on the tape: market and stop fills pay the spread (a buyer pays the ask, estimated from the aggressor side of the fill print), stop-limit fills are bounded by the offset, resting limit and target fills are at their own price (target leg = 0 by construction, shown). The remainder between before-slippage income and after-slippage income that is NOT a leg is path/selection (which trades fill at all; what a delayed bracket sees); it is inside the "after" number and shown in the per-order-type table. Months + of 6 and survives-up-to use the pilot qualifier rule.

## PER SESSION (income after slippage and commission at 0 ms and at the slowest delay the book survives; no fold check per session)

| bar | trigger | T/S pt | entry | Asia | London | NYAM | NYPM | delay used for 2nd number |
|---|---|---|---|---|---|---|---|---|
| rg_3 | fade3 | 15/90 | stpmkt | -8,726 / -8,726 | 1,813 / 1,813 | 61,829 / 61,829 | 2,146 / 2,146 | 0 ms |
| rg_8 | fade3 | 15/150 | stpmkt | -16,434 / -17,717 | -11,597 / -16,454 | 64,868 / 77,980 | -10,331 / -5,497 | 1000 ms |
| rg_30 | fade4 | 15/150 | mkt | 5,796 / -1,179 | 4,077 / 422 | 9,336 / 3,881 | 33,083 / 28,303 | 50 ms |
| rg_30 | fade4 | 15/90 | mkt | 4,977 / 832 | 7,333 / 11,618 | 8,924 / -2,316 | 25,598 / 18,037 | 300 ms |
| rg_30 | fade3 | 15/90 | lim05 | 6,021 / 4,350 | -1,279 / -4,195 | 32,463 / 31,078 | -2,347 / -4,358 | 1000 ms |
| rg_20 | fade4 | 15/150 | stplim2 | -15,244 / -15,689 | 209 / -76 | 30,352 / 29,721 | 14,582 / 14,447 | 1000 ms |
| ur_8 | fade4 | 15/150 | stplim0 | 1,931 / 4,679 | 7,469 / 6,473 | 32,569 / 26,560 | 27,452 / 19,318 | 1000 ms |
| mr_2 | fade4 | 15/150 | stplim4 | -51,099 / -40,561 | 40,837 / 43,898 | 84,363 / 85,321 | -8,886 / 539 | 500 ms |
| ur_6 | cont3 | 10/150 | stpmkt | -27,789 / -33,320 | 29,725 / 30,769 | 33,031 / 25,458 | 21,698 / 21,545 | 150 ms |
| ur_5 | cont3 | 15/150 | mkt | -8,506 / -8,506 | 1,254 / 1,254 | 20,235 / 20,235 | 23,350 / 23,350 | 0 ms |
| cr_20 | fade3 | 15/90 | mkt | 17,562 / 18,271 | 18,554 / 11,434 | 16,973 / 27,912 | 16,924 / 9,284 | 1000 ms |
| ur_20 | fade4 | 15/150 | mkt | 21,497 / 16,766 | -640 / -8,300 | 25,340 / 41,844 | 16,382 / 5,696 | 1000 ms |
| ur_20 | fade4 | 15/90 | mkt | 17,184 / 12,708 | 3,386 / -3,424 | 20,341 / 22,090 | 21,381 / 8,171 | 1000 ms |
| cr_20 | fade3 | 10/90 | mkt | 15,777 / 9,032 | 14,759 / 10,254 | 15,200 / 4,634 | 2,074 / -260 | 1000 ms |
| vol_500 | fade4 | 15/90 | lim05 | -7,005 / -8,065 | -780 / -1,055 | 34,665 / 26,078 | 29,593 / 29,175 | 1000 ms |
| vol_500 | cont3 | 10/90 | stplim2 | 5,687 / 6,982 | -2,233 / -2,783 | 45,034 / 42,083 | -24,152 / -24,702 | 150 ms |
| vol_1000 | fade3 | 10/150 | stpmkt | -2,652 / -4,942 | 323 / 518 | 21,448 / 21,393 | 3,310 / 3,170 | 1000 ms |
| vol_1000 | fade3 | 15/150 | stpmkt | -307 / -2,702 | 1,278 / 1,493 | 18,358 / 18,143 | 2,369 / 1,969 | 1000 ms |

## ORDER TYPE COMPARISON on the same signals (all 7 entry variants; sums over qualifiers-bearing books at their own bracket; $ per trade)

| delay ms | entry order | books | trades | fill rate | ideal gross $/trade | slip entry $/tr | slip target $/tr | slip managed $/tr | slip full stop $/tr | slip total $/tr (measured) | extra if conservative $/tr | commission $/tr | NET after all $/tr | missed signals: what a market entry at 0 ms would have made per missed signal $ | NET $ total |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | limit at signal-bar close | 94 | 385,519 | 97.0% | -6.24 | 0.00 | 0.00 | 0.28 | 0.20 | 0.48 | 1.02 | 4.84 | -11.56 | 155.7 | -4,457,502 |
| 0 | limit pull-back 1/2 brick | 94 | 217,519 | 49.9% | 1.78 | 0.00 | 0.00 | 0.24 | 0.20 | 0.45 | 0.92 | 4.84 | -3.51 | 108.5 | -763,012 |
| 0 | market at bar close | 94 | 396,717 | 100.0% | 1.24 | -0.32 | 0.00 | 0.28 | 0.21 | 0.17 | 5.99 | 4.84 | -3.71 | 0.0 | -1,472,505 |
| 0 | stop-limit offset 0 | 91 | 132,355 | 26.6% | 13.60 | 0.00 | 0.00 | 0.25 | 0.19 | 0.45 | 0.92 | 4.84 | -0.71 | -54.0 | -94,263 |
| 0 | stop-limit offset 2 ticks | 91 | 136,038 | 27.8% | 13.23 | 3.03 | 0.00 | 0.25 | 0.20 | 3.48 | 0.91 | 4.84 | 2.39 | -58.0 | 324,951 |
| 0 | stop-limit offset 4 ticks | 91 | 137,124 | 28.2% | 13.13 | 4.08 | 0.00 | 0.25 | 0.20 | 4.53 | 0.91 | 4.84 | 2.90 | -59.3 | 398,330 |
| 0 | stop-market at next-brick level | 91 | 137,809 | 28.5% | 13.06 | 5.89 | 0.00 | 0.25 | 0.22 | 6.36 | 5.91 | 4.84 | 2.73 | -60.5 | 376,464 |
| 150 | limit at signal-bar close | 94 | 372,633 | 92.7% | -6.45 | 0.00 | 0.00 | 0.27 | 0.22 | 0.49 | 1.06 | 4.84 | -22.09 | 149.2 | -8,232,149 |
| 150 | limit pull-back 1/2 brick | 94 | 215,479 | 48.9% | 1.80 | 0.00 | 0.00 | 0.25 | 0.20 | 0.46 | 0.93 | 4.84 | -5.99 | 106.5 | -1,289,688 |
| 150 | market at bar close | 94 | 396,515 | 100.0% | 1.24 | 0.28 | 0.00 | 0.27 | 0.20 | 0.74 | 6.00 | 4.84 | -4.94 | 18.7 | -1,958,453 |
| 150 | stop-limit offset 0 | 91 | 131,492 | 26.1% | 13.69 | 0.00 | 0.00 | 0.25 | 0.18 | 0.43 | 0.92 | 4.84 | -0.46 | -53.0 | -59,926 |
| 150 | stop-limit offset 2 ticks | 91 | 135,268 | 27.3% | 13.31 | 3.06 | 0.00 | 0.26 | 0.18 | 3.50 | 0.91 | 4.84 | 1.80 | -57.0 | 243,783 |
| 150 | stop-limit offset 4 ticks | 91 | 136,391 | 27.7% | 13.20 | 4.15 | 0.00 | 0.25 | 0.18 | 4.58 | 0.91 | 4.84 | 2.51 | -58.5 | 342,238 |
| 150 | stop-market at next-brick level | 91 | 137,190 | 28.1% | 13.12 | 5.91 | 0.00 | 0.25 | 0.19 | 6.35 | 5.91 | 4.84 | 2.72 | -59.8 | 372,745 |
| 500 | limit at signal-bar close | 94 | 367,085 | 90.1% | -6.55 | 0.00 | 0.00 | 0.27 | 0.26 | 0.53 | 1.08 | 4.84 | -26.99 | 133.6 | -9,908,651 |
| 500 | limit pull-back 1/2 brick | 94 | 214,291 | 47.9% | 1.81 | 0.00 | 0.00 | 0.22 | 0.22 | 0.44 | 0.94 | 4.84 | -7.32 | 104.1 | -1,569,278 |
| 500 | market at bar close | 94 | 396,007 | 100.0% | 1.24 | -0.29 | 0.00 | 0.28 | 0.20 | 0.19 | 6.00 | 4.84 | -4.25 | 21.3 | -1,682,599 |
| 500 | stop-limit offset 0 | 91 | 130,450 | 25.4% | 13.80 | 0.00 | 0.00 | 0.27 | 0.18 | 0.45 | 0.93 | 4.84 | -1.86 | -50.9 | -242,368 |
| 500 | stop-limit offset 2 ticks | 91 | 134,300 | 26.7% | 13.40 | 3.12 | 0.00 | 0.25 | 0.18 | 3.56 | 0.92 | 4.84 | 1.08 | -54.9 | 144,398 |
| 500 | stop-limit offset 4 ticks | 91 | 135,426 | 27.1% | 13.29 | 4.27 | 0.00 | 0.24 | 0.18 | 4.69 | 0.91 | 4.84 | 2.25 | -56.5 | 304,823 |
| 500 | stop-market at next-brick level | 91 | 136,524 | 27.6% | 13.19 | 6.60 | 0.00 | 0.24 | 0.19 | 7.02 | 5.91 | 4.84 | 2.30 | -58.2 | 313,619 |
| 1000 | limit at signal-bar close | 94 | 361,236 | 86.7% | -6.66 | 0.00 | 0.00 | 0.29 | 0.28 | 0.57 | 1.09 | 4.84 | -31.66 | 117.9 | -11,437,532 |
| 1000 | limit pull-back 1/2 brick | 94 | 212,701 | 46.5% | 1.82 | 0.00 | 0.00 | 0.22 | 0.26 | 0.48 | 0.94 | 4.84 | -9.07 | 101.0 | -1,928,463 |
| 1000 | market at bar close | 94 | 395,583 | 100.0% | 1.24 | -0.72 | 0.00 | 0.27 | 0.22 | -0.22 | 6.00 | 4.84 | -4.88 | 24.0 | -1,931,792 |
| 1000 | stop-limit offset 0 | 91 | 129,019 | 24.5% | 13.95 | 0.00 | 0.00 | 0.26 | 0.18 | 0.44 | 0.93 | 4.84 | -4.31 | -48.9 | -555,867 |
| 1000 | stop-limit offset 2 ticks | 91 | 132,813 | 25.9% | 13.55 | 3.19 | 0.00 | 0.26 | 0.18 | 3.63 | 0.93 | 4.84 | -1.93 | -54.1 | -256,420 |
| 1000 | stop-limit offset 4 ticks | 91 | 134,046 | 26.3% | 13.43 | 4.43 | 0.00 | 0.24 | 0.18 | 4.85 | 0.92 | 4.84 | -0.83 | -55.6 | -111,393 |
| 1000 | stop-market at next-brick level | 91 | 135,304 | 26.8% | 13.30 | 7.40 | 0.00 | 0.22 | 0.20 | 7.83 | 5.92 | 4.84 | -0.21 | -57.3 | -29,041 |

### Unbiased order-type view: ALL cells with >= 300 trades (not only the candidate books)

| delay ms | entry order | cells | share with net > 0 | median net $/trade | share passing the pilot rule |
|---|---|---|---|---|---|
| 0 | market at bar close | 1269 | 7.5% | -11.59 | 2.0% |
| 0 | stop-market at next-brick level | 1170 | 8.8% | -12.23 | 3.2% |
| 0 | limit at signal-bar close | 1269 | 5.0% | -19.17 | 1.3% |
| 0 | limit pull-back 1/2 brick | 1260 | 9.9% | -15.56 | 2.9% |
| 0 | stop-limit offset 0 | 1170 | 6.8% | -15.46 | 2.3% |
| 0 | stop-limit offset 2 ticks | 1170 | 8.6% | -12.95 | 3.2% |
| 0 | stop-limit offset 4 ticks | 1170 | 9.5% | -12.28 | 3.2% |
| 150 | market at bar close | 1269 | 5.9% | -12.01 | 1.5% |
| 150 | stop-market at next-brick level | 1170 | 9.0% | -11.48 | 2.9% |
| 150 | limit at signal-bar close | 1269 | 1.3% | -27.84 | 0.3% |
| 150 | limit pull-back 1/2 brick | 1260 | 8.3% | -18.19 | 2.5% |
| 150 | stop-limit offset 0 | 1170 | 6.6% | -15.10 | 2.2% |
| 150 | stop-limit offset 2 ticks | 1170 | 8.3% | -12.74 | 2.8% |
| 150 | stop-limit offset 4 ticks | 1170 | 9.4% | -11.94 | 2.9% |
| 500 | market at bar close | 1269 | 6.6% | -12.08 | 1.3% |
| 500 | stop-market at next-brick level | 1170 | 8.5% | -11.52 | 2.6% |
| 500 | limit at signal-bar close | 1269 | 0.8% | -32.17 | 0.1% |
| 500 | limit pull-back 1/2 brick | 1260 | 7.9% | -19.94 | 2.2% |
| 500 | stop-limit offset 0 | 1170 | 6.2% | -15.41 | 1.7% |
| 500 | stop-limit offset 2 ticks | 1170 | 7.9% | -13.20 | 2.6% |
| 500 | stop-limit offset 4 ticks | 1170 | 8.7% | -12.29 | 2.7% |
| 1000 | market at bar close | 1269 | 6.1% | -12.82 | 1.3% |
| 1000 | stop-market at next-brick level | 1170 | 7.4% | -12.11 | 2.1% |
| 1000 | limit at signal-bar close | 1269 | 0.5% | -36.51 | 0.0% |
| 1000 | limit pull-back 1/2 brick | 1260 | 6.9% | -22.40 | 1.7% |
| 1000 | stop-limit offset 0 | 1170 | 5.8% | -16.02 | 1.6% |
| 1000 | stop-limit offset 2 ticks | 1170 | 7.1% | -13.81 | 2.2% |
| 1000 | stop-limit offset 4 ticks | 1170 | 8.0% | -12.88 | 2.5% |

Reading: books = the 94 candidate books above (selected because they qualified at 0 ms, so the net columns of THIS table are biased upward; use the unbiased table above for order-type conclusions). "missed" = signals the order never filled; the last-but-one column is what a delay-0 market entry would have made on them (positive = the order type misses winners; negative = it avoids losers).

### Best order type per book (net $) and what the stop-limit costs or saves against it

| bar | trigger | T/S pt | 0 ms | 150 ms | 500 ms |
|---|---|---|---|---|---|
| rg_3 | fade3 | 15/90 | stpmkt 57,062 | stop-limit best stplim4 636 (-56,426) | stpmkt 2,634 | stop-limit best stplim4 -91,044 (-93,678) | stpmkt 41,738 | stop-limit best stplim4 -39,885 (-81,623) |
| rg_8 | fade3 | 15/150 | stpmkt 26,505 | stop-limit best stplim4 26,366 (-138) | stpmkt 33,397 | stop-limit best stplim4 25,517 (-7,880) | stpmkt 44,591 | stop-limit best stplim4 33,516 (-11,075) |
| rg_30 | fade4 | 15/150 | mkt 52,293 | stop-limit best stplim4 3,538 (-48,755) | mkt 24,746 | stop-limit best stplim4 3,628 (-21,118) | mkt 38,047 | stop-limit best stplim4 3,343 (-34,704) |
| rg_30 | fade4 | 15/90 | mkt 46,832 | stop-limit best stplim4 2,499 (-44,332) | mkt 20,271 | stop-limit best stplim4 2,509 (-17,762) | mkt 31,411 | stop-limit best stplim4 2,214 (-29,197) |
| rg_30 | fade3 | 15/90 | lim05 34,858 | stop-limit best stplim4 21,604 (-13,254) | lim05 32,217 | stop-limit best stplim4 21,279 (-10,938) | lim05 29,151 | stop-limit best stplim4 18,553 (-10,598) |
| rg_20 | fade4 | 15/150 | stplim2 29,900 | stop-limit best stplim2 29,900 (+0) | stplim2 29,679 | stop-limit best stplim2 29,679 (+0) | stplim0 26,316 | stop-limit best stplim0 26,316 (+0) |
| ur_8 | fade4 | 15/150 | stplim0 69,422 | stop-limit best stplim0 69,422 (+0) | stplim0 66,089 | stop-limit best stplim0 66,089 (+0) | stplim4 66,181 | stop-limit best stplim4 66,181 (+0) |
| mr_2 | fade4 | 15/150 | stplim4 65,216 | stop-limit best stplim4 65,216 (+0) | stplim4 114,605 | stop-limit best stplim4 114,605 (+0) | stplim4 89,198 | stop-limit best stplim4 89,198 (+0) |
| ur_6 | cont3 | 10/150 | stpmkt 56,665 | stop-limit best stplim2 53,822 (-2,843) | stpmkt 44,453 | stop-limit best stplim2 41,706 (-2,747) | stpmkt 57,031 | stop-limit best stplim2 54,462 (-2,569) |
| ur_5 | cont3 | 15/150 | mkt 36,333 | stop-limit best stplim0 -187,856 (-224,189) | mkt -102,018 | stop-limit best stplim0 -194,187 (-92,170) | mkt -105,456 | stop-limit best stplim0 -200,703 (-95,247) |
| cr_20 | fade3 | 15/90 | mkt 70,013 | stop-limit best stplim4 592 (-69,421) | mkt 45,232 | stop-limit best stplim4 157 (-45,075) | mkt 63,046 | stop-limit best stplim4 252 (-62,794) |
| ur_20 | fade4 | 15/150 | mkt 62,579 | stop-limit best stplim0 3,450 (-59,129) | mkt 50,468 | stop-limit best stplim0 3,285 (-47,183) | mkt 63,943 | stop-limit best stplim0 3,260 (-60,683) |
| ur_20 | fade4 | 15/90 | mkt 62,292 | stop-limit best stplim0 11,613 (-50,679) | mkt 46,535 | stop-limit best stplim0 11,463 (-35,072) | mkt 59,506 | stop-limit best stplim0 11,468 (-48,038) |
| cr_20 | fade3 | 10/90 | mkt 47,811 | stop-limit best stplim4 43 (-47,768) | mkt 19,680 | stop-limit best stplim4 -2,173 (-21,853) | mkt 43,925 | stop-limit best stplim4 -2,078 (-46,003) |
| vol_500 | fade4 | 15/90 | lim05 56,473 | stop-limit best stplim2 -9,606 (-66,080) | lim05 53,812 | stop-limit best stplim0 -9,297 (-63,109) | lim05 52,750 | stop-limit best stplim2 -10,527 (-63,277) |
| vol_500 | cont3 | 10/90 | stplim2 24,337 | stop-limit best stplim2 24,337 (+0) | stplim2 21,581 | stop-limit best stplim2 21,581 (+0) | stplim2 16,789 | stop-limit best stplim2 16,789 (+0) |
| vol_1000 | fade3 | 10/150 | stpmkt 22,429 | stop-limit best stplim4 21,864 (-565) | stpmkt 20,104 | stop-limit best stplim4 19,799 (-305) | stpmkt 19,919 | stop-limit best stplim4 19,464 (-455) |
| vol_1000 | fade3 | 15/150 | stpmkt 21,697 | stop-limit best stplim4 20,846 (-850) | stpmkt 19,257 | stop-limit best stplim4 18,666 (-590) | stpmkt 19,017 | stop-limit best stplim4 18,276 (-740) |

## MARKET-SPEED BUCKETS (prints/s over the 5 s before the signal: slow < 5.2, normal 5.2-25.0, fast 25.0-60.2, very fast > 60.2; print-weighted quartiles 25/75/95 of the tape; bricks per minute buckets <6, 6-15, 15-30, >30)

| bar | trigger | T/S | entry | delay ms | net slow | net normal | net fast | net very fast | first bucket negative | stand-aside rule | what the rule adds $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| rg_3 | fade3 | 15/90 | stpmkt | 150 | 10,840 (5,407 tr) | -41,802 (5,610 tr) | 12,852 (2,577 tr) | 20,744 (835 tr) | normal | none needed | 0 |
| rg_3 | fade3 | 15/90 | stpmkt | 500 | 18,573 (5,425 tr) | -38,039 (5,601 tr) | 16,310 (2,532 tr) | 44,894 (648 tr) | normal | none needed | 0 |
| rg_8 | fade3 | 15/150 | stpmkt | 150 | -33,863 (1,982 tr) | 50,875 (3,217 tr) | 14,816 (1,413 tr) | 1,569 (370 tr) | slow | none needed | 0 |
| rg_8 | fade3 | 15/150 | stpmkt | 500 | -37,048 (1,980 tr) | 63,114 (3,210 tr) | 22,987 (1,418 tr) | -4,462 (364 tr) | slow | none needed | 0 |
| rg_30 | fade4 | 15/150 | mkt | 150 | 5,019 (398 tr) | 29,779 (900 tr) | 3,759 (559 tr) | -13,811 (121 tr) | very fast | no entry when bricks/min >= 15 | 2,415 |
| rg_30 | fade4 | 15/150 | mkt | 500 | 6,354 (398 tr) | 32,504 (900 tr) | 15,580 (562 tr) | -16,391 (121 tr) | very fast | no entry when bricks/min >= 15 | 3,005 |
| rg_30 | fade4 | 15/90 | mkt | 150 | 614 (401 tr) | 22,964 (934 tr) | 5,987 (607 tr) | -9,295 (127 tr) | very fast | no entry when bricks/min >= 15 | 934 |
| rg_30 | fade4 | 15/90 | mkt | 500 | 2,264 (402 tr) | 28,644 (934 tr) | 7,677 (608 tr) | -7,175 (126 tr) | very fast | no entry when bricks/min >= 15 | 1,530 |
| rg_30 | fade3 | 15/90 | lim05 | 150 | 882 (105 tr) | 23,866 (537 tr) | 5,216 (538 tr) | 2,253 (113 tr) | none | no entry when bricks/min >= 15 | 924 |
| rg_30 | fade3 | 15/90 | lim05 | 500 | 882 (105 tr) | 21,176 (535 tr) | 4,831 (537 tr) | 2,263 (113 tr) | none | no entry when bricks/min >= 15 | 924 |
| rg_20 | fade4 | 15/150 | stplim2 | 150 | -6,295 (33 tr) | 8,266 (317 tr) | 22,134 (309 tr) | 5,574 (87 tr) | slow | none needed | 0 |
| rg_20 | fade4 | 15/150 | stplim2 | 500 | -6,340 (33 tr) | 7,901 (316 tr) | 18,984 (309 tr) | 5,739 (86 tr) | slow | none needed | 0 |
| ur_8 | fade4 | 15/150 | stplim0 | 150 | 14,589 (837 tr) | 12,078 (2,052 tr) | 25,817 (1,260 tr) | 13,605 (343 tr) | none | no entry when bricks/min >= 15 | 5,924 |
| ur_8 | fade4 | 15/150 | stplim0 | 500 | 15,614 (840 tr) | 18,548 (2,052 tr) | 25,516 (1,254 tr) | 4,917 (325 tr) | none | no entry when bricks/min >= 15 | 13,382 |
| mr_2 | fade4 | 15/150 | stplim4 | 150 | 8,486 (5,507 tr) | 49,279 (4,899 tr) | 50,049 (1,931 tr) | 6,791 (630 tr) | none | none needed | 0 |
| mr_2 | fade4 | 15/150 | stplim4 | 500 | 33,476 (5,539 tr) | 26,926 (4,817 tr) | 20,718 (1,831 tr) | 8,078 (487 tr) | none | none needed | 0 |
| ur_6 | cont3 | 10/150 | stpmkt | 150 | 20,682 (3,359 tr) | -25,410 (5,032 tr) | 32,720 (2,372 tr) | 16,460 (503 tr) | normal | no entry when bricks/min >= 15 | 17,458 |
| ur_6 | cont3 | 10/150 | stpmkt | 500 | 25,813 (3,364 tr) | -40,669 (5,066 tr) | 55,714 (2,339 tr) | 16,173 (486 tr) | normal | no entry when bricks/min >= 15 | 3,778 |
| ur_5 | cont3 | 15/150 | mkt | 150 | -32,115 (4,625 tr) | -41,424 (4,943 tr) | -42,456 (1,901 tr) | 13,977 (639 tr) | slow | no entry when bricks/min >= 6 | 53,776 |
| ur_5 | cont3 | 15/150 | mkt | 500 | -15,835 (4,624 tr) | -28,591 (4,996 tr) | -48,524 (1,946 tr) | -12,507 (581 tr) | slow | no entry when bricks/min >= 6 | 70,280 |
| cr_20 | fade3 | 15/90 | mkt | 150 | 15,947 (606 tr) | 37,071 (1,383 tr) | -18,258 (854 tr) | 10,472 (198 tr) | fast | none needed | 0 |
| cr_20 | fade3 | 15/90 | mkt | 500 | 16,177 (605 tr) | 44,876 (1,380 tr) | -15,399 (853 tr) | 17,392 (197 tr) | fast | no entry when bricks/min >= 15 | 969 |
| ur_20 | fade4 | 15/150 | mkt | 150 | 17,361 (443 tr) | 20,054 (1,055 tr) | 33,560 (685 tr) | -20,507 (178 tr) | very fast | no entry when bricks/min >= 6 | 8,150 |
| ur_20 | fade4 | 15/150 | mkt | 500 | 16,321 (442 tr) | 23,795 (1,060 tr) | 36,644 (681 tr) | -12,817 (178 tr) | very fast | no entry when bricks/min >= 15 | 1,239 |
| ur_20 | fade4 | 15/90 | mkt | 150 | 14,352 (447 tr) | 23,811 (1,100 tr) | 12,048 (736 tr) | -3,675 (187 tr) | very fast | no entry when bricks/min >= 15 | 49 |
| ur_20 | fade4 | 15/90 | mkt | 500 | 13,056 (446 tr) | 25,842 (1,104 tr) | 21,593 (737 tr) | -985 (186 tr) | very fast | no entry when bricks/min >= 15 | 34 |
| cr_20 | fade3 | 10/90 | mkt | 150 | 15,232 (606 tr) | 24,618 (1,392 tr) | -24,561 (868 tr) | 4,392 (199 tr) | fast | no entry when bricks/min >= 6 | 1,590 |
| cr_20 | fade3 | 10/90 | mkt | 500 | 18,997 (607 tr) | 33,198 (1,394 tr) | -17,407 (864 tr) | 9,137 (198 tr) | fast | no entry when bricks/min >= 15 | 1,269 |
| vol_500 | fade4 | 15/90 | lim05 | 150 | -10,632 (516 tr) | 56,282 (1,729 tr) | 12,576 (1,039 tr) | -4,414 (289 tr) | slow | no entry when bricks/min >= 6 | 5,649 |
| vol_500 | fade4 | 15/90 | lim05 | 500 | -9,638 (515 tr) | 57,811 (1,727 tr) | 9,986 (1,037 tr) | -5,409 (285 tr) | slow | no entry when bricks/min >= 6 | 6,025 |
| vol_500 | cont3 | 10/90 | stplim2 | 150 | 11,550 (343 tr) | -4,684 (1,695 tr) | 14,310 (1,218 tr) | 405 (312 tr) | normal | no entry when bricks/min >= 15 | 1,917 |
| vol_500 | cont3 | 10/90 | stplim2 | 500 | 11,345 (342 tr) | -1,089 (1,693 tr) | 8,274 (1,215 tr) | -1,741 (309 tr) | normal | no entry when bricks/min >= 15 | 1,917 |
| vol_1000 | fade3 | 10/150 | stpmkt | 150 | 1,766 (70 tr) | 600 (529 tr) | 8,927 (544 tr) | 8,811 (165 tr) | none | none needed | 0 |
| vol_1000 | fade3 | 10/150 | stpmkt | 500 | 1,736 (70 tr) | 615 (529 tr) | 8,787 (544 tr) | 8,781 (165 tr) | none | none needed | 0 |
| vol_1000 | fade3 | 15/150 | stpmkt | 150 | 6,601 (69 tr) | -1,995 (497 tr) | 2,801 (506 tr) | 11,850 (159 tr) | normal | no entry when bricks/min >= 6 | 2,009 |
| vol_1000 | fade3 | 15/150 | stpmkt | 500 | 6,571 (69 tr) | -2,075 (497 tr) | 2,701 (506 tr) | 11,820 (159 tr) | normal | no entry when bricks/min >= 6 | 1,994 |

## HOW LONG A SIGNAL STAYS INFORMATIVE (mean NQ move in points IN THE TRADE DIRECTION after the signal print; positive = signal right; all sessions, L6M; the first 8 sizes shown)

| bar | trigger | signals | 1 s | 2 s | 5 s | 10 s | 30 s | 60 s | share of the 60 s move already made by 1 s | by 5 s |
|---|---|---|---|---|---|---|---|---|---|---|
| ur_3 | fade3 | 216,035 | -0.03 (47%) | 0.01 (49%) | 0.08 (51%) | 0.12 (51%) | 0.15 (51%) | 0.14 (51%) | -19% | 54% |
| ur_3 | cont3 | 216,035 | 0.03 (45%) | -0.01 (45%) | -0.08 (46%) | -0.12 (47%) | -0.15 (48%) | -0.14 (49%) | no drift | no drift |
| ur_5 | fade3 | 80,512 | -0.01 (48%) | 0.04 (50%) | 0.10 (51%) | 0.14 (52%) | 0.19 (51%) | 0.18 (51%) | -7% | 55% |
| ur_5 | cont3 | 80,512 | 0.01 (44%) | -0.04 (45%) | -0.10 (46%) | -0.14 (47%) | -0.19 (48%) | -0.18 (48%) | no drift | no drift |
| rg_6 | fade3 | 86,829 | -0.08 (47%) | -0.03 (49%) | 0.05 (51%) | 0.10 (51%) | 0.17 (51%) | 0.14 (51%) | -56% | 34% |
| rg_6 | cont3 | 86,829 | 0.08 (45%) | 0.03 (45%) | -0.05 (46%) | -0.10 (47%) | -0.17 (48%) | -0.14 (48%) | no drift | no drift |
| ur_8 | fade3 | 32,045 | 0.06 (50%) | 0.12 (51%) | 0.23 (52%) | 0.27 (52%) | 0.34 (52%) | 0.41 (51%) | 15% | 56% |
| ur_8 | cont3 | 32,045 | -0.06 (44%) | -0.12 (44%) | -0.23 (45%) | -0.27 (46%) | -0.34 (47%) | -0.41 (48%) | no drift | no drift |
| ur_20 | fade3 | 4,989 | 0.09 (51%) | 0.20 (53%) | 0.35 (53%) | 0.20 (52%) | 0.27 (52%) | 0.02 (51%) | no drift | no drift |
| ur_20 | cont3 | 4,989 | -0.09 (44%) | -0.20 (43%) | -0.35 (44%) | -0.20 (46%) | -0.27 (47%) | -0.02 (48%) | no drift | no drift |
| cr_20 | fade3 | 3,099 | 0.03 (51%) | -0.02 (52%) | 0.17 (54%) | 0.14 (53%) | 0.28 (52%) | 0.29 (51%) | 11% | 56% |
| cr_20 | cont3 | 3,099 | -0.03 (44%) | 0.02 (45%) | -0.17 (44%) | -0.14 (45%) | -0.28 (46%) | -0.29 (48%) | no drift | no drift |
| rg_30 | fade3 | 4,305 | -0.07 (51%) | -0.01 (51%) | 0.08 (53%) | 0.12 (52%) | 0.53 (53%) | 0.50 (51%) | -14% | 17% |
| rg_30 | cont3 | 4,305 | 0.07 (44%) | 0.01 (45%) | -0.08 (45%) | -0.12 (46%) | -0.53 (46%) | -0.50 (48%) | no drift | no drift |
| vol_100 | fade3 | 81,964 | -0.05 (46%) | -0.02 (48%) | 0.03 (50%) | 0.04 (50%) | 0.12 (51%) | 0.13 (50%) | -35% | 22% |
| vol_100 | cont3 | 81,964 | 0.05 (44%) | 0.02 (45%) | -0.03 (47%) | -0.04 (47%) | -0.12 (48%) | -0.13 (48%) | no drift | no drift |
| vol_500 | fade3 | 16,931 | -0.03 (46%) | -0.02 (47%) | 0.01 (49%) | 0.03 (49%) | 0.08 (50%) | 0.09 (50%) | -28% | 8% |
| vol_500 | cont3 | 16,931 | 0.03 (44%) | 0.02 (46%) | -0.01 (48%) | -0.03 (48%) | -0.08 (48%) | -0.09 (49%) | no drift | no drift |

(in brackets: share of signals with a positive move at that horizon). If the share already made at 1 s is large the edge is captured in the first second and the entry order must be in the book in that time; where the move keeps building past 5-10 s (share small at 1 s) a reaction time of a few hundred ms costs little. Full table incl. per speed bucket: ir2/IR2_info.csv.

## LUCK CHECK (placebo): same cells, trade direction of every signal replaced by a coin flip (seeded)

| bar config | cells (real) | qualifiers real | real rate | cells placebo | qualifiers placebo | placebo rate |
|---|---|---|---|---|---|---|
| cr_20 | 1134 | 231 | 20.4% | 1134 | 113 | 10.0% |
| mr_2 | 1134 | 10 | 0.9% | 1134 | 0 | 0.0% |
| mr_20 | 1134 | 58 | 5.1% | 1134 | 141 | 12.4% |
| rg_30 | 1134 | 142 | 12.5% | 1134 | 174 | 15.3% |
| ur_20 | 1134 | 77 | 6.8% | 1134 | 79 | 7.0% |
| ur_30 | 1134 | 238 | 21.0% | 1134 | 21 | 1.9% |
| ur_6 | 1134 | 34 | 3.0% | 1134 | 28 | 2.5% |
| ur_8 | 1134 | 18 | 1.6% | 1134 | 0 | 0.0% |

Reading: a placebo rate close to or above the real rate means that config's qualifiers come from the target / stop geometry and the 6-month drift, not from the trigger; a real rate far above the placebo rate (cr_20, ur_30) means the trigger adds something; judge per config. The date-shift luck test and the walk-forward gate on every qualifier follow in the section below when the full-history tape has finished loading.
## IR_NY09 THRESHOLD VARIANTS (IRV_FX1 fixed R/D, IRV_MD1 all-history median, IRV_RF1 14-day refresh; reference IRR_NY09 per-day) ON THE TICK TAPE: winning entry order, survival, income / max DD under both exits

Same gates as the RANKING section (folds A and B, L6M, walk-forward >= 0.58, date-shift luck p <= 0.10 at 150 ms), 1 lot, 2023-04..2026-10, manifest bracket. Survives up to = slowest delay of 0/150/500/1000 ms at which the same entry order still passes folds + walk-forward.

| book | exit | best entry order (150 ms) | trades | income after slippage and commission $ | slippage $ | max DD $ | income / DD | fold A $ | fold B $ | L6M $ | WF hits/picks | full stops per 100 | luck p | survives up to | verdict |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| IRV_FX | 60min | stpmkt | 597 | -1,069 | 3,145 | 9,225 | -0.1 | -161 | -908 | 1,658 | 2/4 | 1.3 | 0.29 | fails gates | FAILS |
| IRV_FX | bell | stpmkt | 597 | 3,376 | 3,055 | 8,237 | 0.4 | 2,184 | 1,192 | 1,658 | 3/4 | 1.5 | 0.19 | fails gates | FAILS |
| IRV_FX1 | 60min | stpmkt | 597 | -1,069 | 3,145 | 9,225 | -0.1 | -161 | -908 | 1,658 | 2/4 | 1.3 | 0.29 | fails gates | FAILS |
| IRV_FX1 | bell | stpmkt | 597 | 3,376 | 3,055 | 8,237 | 0.4 | 2,184 | 1,192 | 1,658 | 3/4 | 1.5 | 0.19 | fails gates | FAILS |
| IRV_MD1 | 60min | lim0 | 723 | -4,819 | -15 | 16,512 | -0.3 | 240 | -5,059 | -2,573 | 2/5 | 1.7 | 0.38 | fails gates | FAILS |
| IRV_MD1 | bell | lim0 | 722 | -989 | 5 | 15,617 | -0.1 | 3,305 | -4,294 | -2,253 | 3/6 | 1.7 | 0.19 | fails gates | FAILS |
| IRV_RF1 | 60min | stpmkt | 573 | 23,512 | 2,535 | 3,702 | 6.4 | 10,111 | 13,401 | 4,885 | 10/11 | 0.5 | 0.05 | 1000 ms | PASS |
| IRV_RF1 | bell | stpmkt | 573 | 23,267 | 2,535 | 3,702 | 6.3 | 9,866 | 13,401 | 4,885 | 10/11 | 0.5 | 0.05 | 1000 ms | PASS |
| IRR_NY09 | 60min | stpmkt | 611 | 35,398 | 2,840 | 3,005 | 11.8 | 16,994 | 18,403 | 4,961 | 10/11 | 0.2 | 0.05 | 1000 ms | PASS |
| IRR_NY09 | bell | stpmkt | 611 | 35,563 | 2,830 | 3,005 | 11.8 | 17,159 | 18,403 | 4,961 | 10/11 | 0.2 | 0.05 | 1000 ms | PASS |
## RUN-MERGED (IRC_ / IRR_) BOOKS RE-SCORED ON THE TICK TAPE (request of W-PLAN-AS): winning entry order, survival, income / max DD under both exits

Same gates as the RANKING section (folds A and B, L6M, walk-forward >= 0.58, date-shift luck p <= 0.10 at 150 ms), 1 lot, 2023-04..2026-10, manifest bracket. Survives up to = slowest delay of 0/150/500/1000 ms at which the same entry order still passes folds + walk-forward.

| book | exit | best entry order (150 ms) | trades | income after slippage and commission $ | slippage $ | max DD $ | income / DD | fold A $ | fold B $ | L6M $ | WF hits/picks | full stops per 100 | luck p | survives up to | verdict |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| IRC_AS02 | 60min | lim1pt | 271 | 5,723 | 90 | 2,675 | 2.1 | -550 | 6,273 | 1,457 | 5/8 | 0.0 | 0.05 | fails gates | FAILS |
| IRC_AS02 | bell | stpmkt | 268 | 10,753 | 1,355 | 3,464 | 3.1 | 4,975 | 5,778 | 4,631 | 9/11 | 0.7 | 0.05 | 1000 ms | PASS |
| IRC_NY06 | 60min | stpmkt | 849 | 11,876 | 3,120 | 7,391 | 1.6 | 5,058 | 6,818 | 3,252 | 8/11 | 0.5 | 0.05 | 150 ms | PASS |
| IRC_NY06 | bell | stpmkt | 849 | 14,021 | 3,090 | 7,391 | 1.9 | 7,858 | 6,163 | 3,252 | 8/11 | 0.6 | 0.05 | 150 ms | PASS |
| IRC_NY01 | 60min | lim0 | 439 | -9,735 | 55 | 13,960 | -0.7 | -2,150 | -7,585 | 3,324 | 1/3 | 1.1 | 0.71 | fails gates | FAILS |
| IRC_NY01 | bell | lim1pt | 407 | -10,315 | 0 | 14,910 | -0.7 | -6,294 | -4,021 | 3,908 | 1/2 | 1.5 | 0.95 | fails gates | FAILS |
| IRC_NY05 | 60min | mkt | 978 | 17,726 | 2,975 | 9,346 | 1.9 | 628 | 17,098 | 10,681 | 5/7 | 0.4 | 0.05 | 500 ms | PASS |
| IRC_NY05 | bell | lim1pt | 872 | 18,085 | 5 | 5,252 | 3.4 | 5,883 | 12,201 | 6,189 | 6/11 | 0.7 | 0.05 | fails gates | FAILS |
| IRR_NY09 | 60min | stpmkt | 611 | 35,398 | 2,840 | 3,005 | 11.8 | 16,994 | 18,403 | 4,961 | 10/11 | 0.2 | 0.05 | 1000 ms | PASS |
| IRR_NY09 | bell | stpmkt | 611 | 35,563 | 2,830 | 3,005 | 11.8 | 17,159 | 18,403 | 4,961 | 10/11 | 0.2 | 0.05 | 1000 ms | PASS |
| IRR_AS04 | 60min | stplim2 | 600 | -1,754 | 5,020 | 7,752 | -0.2 | -3,801 | 2,047 | 633 | 2/5 | 0.3 | 0.33 | fails gates | FAILS |
| IRR_AS04 | bell | stplim2 | 596 | 3,190 | 4,595 | 8,120 | 0.4 | -657 | 3,847 | 2,512 | 2/6 | 0.5 | 0.19 | fails gates | FAILS |
| IRR_NY10 | 60min | mkt | 790 | -38,309 | 2,620 | 41,156 | -0.9 | -14,409 | -23,900 | -8,497 | 0/0 | 2.9 | 1.00 | fails gates | FAILS |
| IRR_NY10 | bell | stpmkt | 728 | -39,814 | 3,125 | 41,276 | -1.0 | -18,065 | -21,749 | -8,864 | 0/0 | 3.6 | 1.00 | fails gates | FAILS |
| IRR_NP06 | 60min | stplim2 | 1,368 | -311 | 3,045 | 13,005 | -0.0 | -9,090 | 8,779 | 3,372 | 0/5 | 0.5 | 0.14 | fails gates | FAILS |
| IRR_NP06 | bell | stplim2 | 1,359 | 4,472 | 2,865 | 10,354 | 0.4 | -6,191 | 10,663 | 3,372 | 1/6 | 0.9 | 0.14 | fails gates | FAILS |
| IRR_AS01 | 60min | lim1pt | 235 | 808 | 30 | 3,456 | 0.2 | 381 | 426 | 933 | 3/7 | 0.0 | 0.19 | fails gates | FAILS |
| IRR_AS01 | bell | lim1pt | 234 | 3,487 | 5 | 3,429 | 1.0 | 2,086 | 1,401 | 823 | 8/10 | 0.4 | 0.05 | 1000 ms | PASS |
## WALK-FORWARD GATE AND DATE-SHIFT LUCK TEST ON THE WAVE-2 (IR3 LIBRARY) QUALIFIERS (71 bar configs with a qualifier of >= 300 trades; entries market / stop-market / pull-back limit / stop-limit 2 ticks; delays 0/150/500/1000 ms; bar geometry fixed to the L6M median bar range) (history 202304 .. 202610, 43 months)

Gate: positive in fold A (2023-04..2025-03) AND fold B (2025-04..2026-10) AND walk-forward persistence >= 0.58 (each quarter from the 5th where the trailing 4 quarters were positive: share of those next quarters that were positive; >= 4 such quarters), after slippage and commission, at the stated delay. Luck test: the same entries (same time of day, same direction, same order type and bracket, 0 ms) placed on dates shifted by -10..-1 and +1..+10 calendar days (same session, price must exist there); p = (1 + shifted placements with income >= real) / 21; SURVIVOR = passes the gate at 0 ms and p <= 0.10. Of 491 qualifier cells (L6M pilot rule): 28 pass the gate at 0 ms, 17 are SURVIVORS (gate + luck).

| bar | trigger | T/S pt | entry | trades (history) | fold A $ | fold B $ | WF persistence (hits/picks) | luck p (date shift) | real vs shifted median / max $ | gate passes at (ms) | SURVIVES up to | L6M income before slippage $ (gross at intended prices, bracket anchored on the fill) | slippage $ entry|target|managed|stop | slippage total $ | commission $ (L6M) | L6M income after $ | L6M max DD $ | VERDICT |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| cdr_120 | fade3 | 15/150 | stpmkt | 5,773 | 16,575 | 105,518 | 10/11 = 0.91 | 0.05 | 79,378 / -19,208 / 31,859 | 0,150,500,1000 | 1000 ms | 76,610 | 6,900|0|305|115 | 7,320 | 7,904 | 61,386 | 14,020 | SURVIVOR |
| cdr_120 | fade3 | 15/150 | stplim2 | 5,750 | 16,855 | 100,780 | 10/11 = 0.91 | 0.05 | 83,995 / -19,161 / 31,578 | 0,150,500,1000 | 1000 ms | 72,365 | 4,615|0|295|120 | 5,030 | 7,865 | 59,470 | 13,864 | SURVIVOR |
| cdr_120 | fade3 | 15/90 | stpmkt | 6,156 | 11,316 | 77,594 | 6/9 = 0.67 | 0.05 | 34,961 / -21,758 / 24,137 | 0,150,500,1000 | 1000 ms | 58,930 | 7,505|0|160|255 | 7,920 | 8,499 | 42,511 | 22,463 | SURVIVOR |
| cdr_120 | fade3 | 15/90 | stplim2 | 6,131 | 11,596 | 74,365 | 6/9 = 0.67 | 0.05 | 39,127 / -22,637 / 24,010 | 0,150,500,1000 | 1000 ms | 56,005 | 4,995|0|150|215 | 5,360 | 8,465 | 42,180 | 22,998 | SURVIVOR |
| trb_800 | fade3 | 10/150 | stpmkt | 3,413 | 34,585 | 38,531 | 8/10 = 0.80 | 0.05 | 63,936 / -9,000 / 57,209 | 0,150,500,1000 | 1000 ms | 44,590 | 2,895|0|100|75 | 3,070 | 4,680 | 36,840 | 17,056 | SURVIVOR |
| trb_800 | fade3 | 10/150 | stplim2 | 3,399 | 34,390 | 36,154 | 8/10 = 0.80 | 0.05 | 64,414 / -7,668 / 56,009 | 0,150,500,1000 | 1000 ms | 43,305 | 2,200|0|100|70 | 2,370 | 4,666 | 36,269 | 17,056 | SURVIVOR |
| trb_800 | fade3 | 15/150 | stplim2 | 3,233 | 28,917 | 41,366 | 6/9 = 0.67 | 0.10 | 66,285 / -5,548 / 79,072 | 0,150,500,1000 | 1000 ms | 43,820 | 2,110|0|160|85 | 2,355 | 4,482 | 36,983 | 13,594 | SURVIVOR |
| trb_800 | fade3 | 15/150 | stpmkt | 3,244 | 29,202 | 37,557 | 7/10 = 0.70 | 0.10 | 62,716 / -5,135 / 78,343 | 0,150,500,1000 | 1000 ms | 45,360 | 2,775|0|160|90 | 3,025 | 4,496 | 37,839 | 13,594 | SURVIVOR |
| trb_800 | fade3 | 15/90 | stpmkt | 3,395 | 11,592 | 49,086 | 6/10 = 0.60 | 0.05 | 57,530 / -9,018 / 27,737 | 0,150 | 150 ms | 50,105 | 2,855|0|90|250 | 3,195 | 4,690 | 42,220 | 9,487 | SURVIVOR |
| trb_800 | fade3 | 10/90 | stpmkt | 3,535 | 17,690 | 40,846 | 6/10 = 0.60 | 0.05 | 46,747 / -11,490 / 23,419 | 0,150,500,1000 | 1000 ms | 41,360 | 2,945|0|65|120 | 3,130 | 4,816 | 33,414 | 15,222 | SURVIVOR |
| trb_800 | fade3 | 15/90 | stplim2 | 3,385 | 11,287 | 46,479 | 6/10 = 0.60 | 0.05 | 54,374 / -9,463 / 31,352 | 0,150 | 150 ms | 48,535 | 2,180|0|90|240 | 2,510 | 4,675 | 41,350 | 9,487 | SURVIVOR |
| dlt_120 | fade4 | 10/150 | stpmkt | 2,447 | 19,017 | 35,880 | 7/10 = 0.70 | 0.05 | 47,699 / -9,246 / 29,865 | 0,150,500 | 500 ms | 38,200 | 2,635|0|60|50 | 2,745 | 3,248 | 32,207 | 9,002 | SURVIVOR |
| trb_800 | fade3 | 10/90 | stplim2 | 3,523 | 17,485 | 36,719 | 6/10 = 0.60 | 0.05 | 42,480 / -12,105 / 25,009 | 0,150,500,1000 | 1000 ms | 38,060 | 2,245|0|65|120 | 2,430 | 4,801 | 30,829 | 15,222 | SURVIVOR |
| dlt_120 | fade4 | 10/150 | stplim2 | 2,437 | 16,541 | 37,423 | 7/10 = 0.70 | 0.05 | 49,473 / -11,572 / 29,115 | 0,500 | 0 ms | 39,020 | 1,840|0|55|40 | 1,935 | 3,209 | 33,876 | 8,992 | SURVIVOR |
| dlt_120 | fade4 | 10/90 | stpmkt | 2,491 | 19,259 | 26,230 | 8/10 = 0.80 | 0.05 | 27,448 / -7,295 / 18,814 | 0,150,500,1000 | 1000 ms | 22,740 | 2,760|0|15|75 | 2,850 | 3,344 | 16,546 | 15,206 | SURVIVOR |
| dlt_120 | fade4 | 10/90 | stplim2 | 2,481 | 17,069 | 24,563 | 8/10 = 0.80 | 0.05 | 25,952 / -7,597 / 18,058 | 0,150,500,1000 | 1000 ms | 23,000 | 1,900|0|15|50 | 1,965 | 3,306 | 17,729 | 13,376 | SURVIVOR |
| tik_2560 | fade3 | 10/90 | lim05 | 1,380 | 9,538 | 6,813 | 5/7 = 0.71 | 0.10 | 18,566 / -3,964 / 38,436 | 0,150,500,1000 | 1000 ms | 15,265 | 0|0|20|20 | 40 | 1,713 | 13,512 | 9,022 | SURVIVOR |
| trb_800 | fade4 | 15/150 | lim05 | 5,540 | -26,476 | 85,027 | 3/4 = 0.75 | 1.00 | 0 / 0 / 0 | none | none | 66,885 | 0|0|210|95 | 305 | 5,905 | 60,675 | 18,785 | fails gate |
| cdr_120 | fade3 | 10/150 | stpmkt | 6,233 | -3,222 | 57,064 | 6/9 = 0.67 | 1.00 | 0 / 0 / 0 | none | none | 32,400 | 7,285|0|200|80 | 7,565 | 8,451 | 16,384 | 28,720 | fails gate |
| cdr_120 | fade3 | 10/150 | stplim2 | 6,206 | -3,747 | 50,725 | 6/9 = 0.67 | 1.00 | 0 / 0 / 0 | none | none | 24,160 | 4,875|0|205|85 | 5,165 | 8,388 | 10,607 | 30,180 | fails gate |
| trb_800 | fade4 | 10/150 | stpmkt | 1,832 | -16,706 | 57,654 | 4/4 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 23,640 | 1,605|0|55|0 | 1,660 | 2,367 | 19,613 | 8,497 | fails gate |
| trb_800 | fade4 | 10/150 | stplim2 | 1,828 | -16,711 | 56,228 | 4/4 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 22,550 | 1,110|0|55|20 | 1,185 | 2,352 | 19,013 | 8,497 | fails gate |
| dlt_120 | fade4 | 15/150 | stpmkt | 2,343 | 11,111 | 24,814 | 3/7 = 0.43 | 0.38 | 2,121 / -9,055 / 34,810 | none | none | 43,975 | 2,535|0|115|60 | 2,710 | 3,151 | 38,114 | 14,325 | fails gate |
| trb_800 | fade4 | 15/150 | stpmkt | 1,784 | -8,713 | 43,088 | 5/6 = 0.83 | 1.00 | 0 / 0 / 0 | none | none | 23,655 | 1,585|0|75|5 | 1,665 | 2,323 | 19,667 | 16,329 | fails gate |
| rngatr_1p5 | fade3 | 10/150 | lim05 | 2,011 | 15,813 | 18,168 | 5/8 = 0.62 | 0.52 | -653 / -2,059 / 13,021 | 0 | 0 ms | 16,930 | 0|0|35|90 | 125 | 2,405 | 14,400 | 16,948 | gate ok, luck NOT beaten |
| dlt_120 | fade3 | 15/150 | stpmkt | 3,478 | 4,681 | 29,120 | 4/8 = 0.50 | 0.19 | 41,586 / -2,851 / 49,071 | none | none | 48,695 | 4,000|0|210|85 | 4,295 | 4,869 | 39,531 | 18,411 | fails gate |
| trb_800 | fade4 | 15/150 | stplim2 | 1,780 | -8,718 | 42,438 | 5/6 = 0.83 | 1.00 | 0 / 0 / 0 | none | none | 21,955 | 1,080|0|75|25 | 1,180 | 2,304 | 18,471 | 16,329 | fails gate |
| dlt_120 | fade4 | 15/150 | stplim2 | 2,332 | 8,341 | 22,958 | 3/7 = 0.43 | 0.38 | 620 / -9,460 / 34,565 | none | none | 41,735 | 1,770|0|115|60 | 1,945 | 3,112 | 36,678 | 14,889 | fails gate |
| trb_800 | fade3 | 6/150 | stplim2 | 3,541 | 5,966 | 25,051 | 5/9 = 0.56 | 0.14 | 21,444 / -5,634 / 32,791 | none | none | 23,840 | 2,255|0|55|50 | 2,360 | 4,806 | 16,674 | 18,176 | fails gate |
| dlt_120 | fade4 | 15/90 | stpmkt | 2,420 | 12,575 | 18,433 | 6/8 = 0.75 | 0.29 | 6,351 / -14,297 / 22,156 | 0,150,500,1000 | 1000 ms | 28,715 | 2,715|0|50|110 | 2,875 | 3,291 | 22,549 | 18,236 | gate ok, luck NOT beaten |
| trb_800 | fade3 | 6/150 | stpmkt | 3,552 | 5,966 | 23,068 | 4/7 = 0.57 | 0.14 | 19,651 / -7,185 / 33,592 | none | none | 25,035 | 2,980|0|55|50 | 3,085 | 4,825 | 17,125 | 18,176 | fails gate |
| dlt_120 | fade3 | 15/150 | stplim2 | 3,463 | 4,101 | 24,233 | 4/8 = 0.50 | 0.29 | 34,349 / -3,297 / 48,045 | none | none | 50,755 | 2,745|0|220|100 | 3,065 | 4,840 | 42,850 | 19,156 | fails gate |
| tik_2560 | fade3 | 15/150 | lim05 | 1,351 | 5,797 | 22,144 | 5/9 = 0.56 | 0.10 | 30,226 / 1,481 / 33,418 | none | none | 24,475 | 0|0|50|10 | 60 | 1,689 | 22,726 | 14,897 | fails gate |
| dol_2000 | fade4 | 15/90 | lim05 | 3,378 | 27,449 | -158 | 5/8 = 0.62 | 1.00 | 0 / 0 / 0 | none | none | 22,630 | 0|0|95|120 | 215 | 4,482 | 17,933 | 16,089 | fails gate |
| dlt_120 | fade4 | 15/90 | stplim2 | 2,410 | 10,185 | 14,641 | 5/7 = 0.71 | 0.29 | 2,845 / -14,038 / 19,745 | 0,150,500,1000 | 1000 ms | 27,075 | 1,870|0|50|85 | 2,005 | 3,252 | 21,818 | 18,506 | gate ok, luck NOT beaten |
| dol_2000 | fade4 | 15/150 | lim05 | 3,284 | 25,585 | -1,250 | 5/8 = 0.62 | 1.00 | 0 / 0 / 0 | none | none | 26,860 | 0|0|180|95 | 275 | 4,346 | 22,239 | 16,535 | fails gate |
| vrb_800 | fade3 | 15/150 | stplim2 | 3,355 | 13,870 | 9,447 | 4/8 = 0.50 | 0.05 | 22,943 / -8,501 / 20,916 | none | none | 29,790 | 2,290|0|130|70 | 2,490 | 4,312 | 22,988 | 17,529 | fails gate |
| dlt_120 | fade4 | 6/150 | stpmkt | 2,516 | 16,571 | 5,997 | 6/9 = 0.67 | 0.19 | 12,067 / -8,017 / 21,872 | 0,150,500 | 500 ms | 27,655 | 2,775|0|35|15 | 2,825 | 3,349 | 21,481 | 7,702 | gate ok, luck NOT beaten |
| mean_24 | fade4 | 15/90 | lim05 | 4,548 | 6,156 | 16,111 | 3/4 = 0.75 | 0.14 | 6,500 / -16,103 / 24,360 | 0,150,500,1000 | 1000 ms | 57,400 | 0|0|125|380 | 505 | 7,221 | 49,674 | 15,265 | gate ok, luck NOT beaten |
| vrb_800 | fade3 | 15/150 | stpmkt | 3,365 | 14,695 | 7,383 | 3/8 = 0.38 | 0.05 | 28,045 / -9,265 / 24,736 | none | none | 31,045 | 3,020|0|130|75 | 3,225 | 4,322 | 23,498 | 17,249 | fails gate |
| tik_2560 | fade3 | 10/150 | lim05 | 1,362 | 9,347 | 12,561 | 4/6 = 0.67 | 0.14 | 25,503 / -1,082 / 45,595 | 0,150,500,1000 | 1000 ms | 18,710 | 0|0|40|5 | 45 | 1,704 | 16,961 | 10,165 | gate ok, luck NOT beaten |
| flex_24 | cont3 | 10/150 | stpmkt | 4,420 | -6,543 | 28,115 | 5/7 = 0.71 | 1.00 | 0 / 0 / 0 | none | none | 23,390 | 5,450|0|215|45 | 5,710 | 6,926 | 10,754 | 20,658 | fails gate |
| trb_1600 | fade3 | 15/150 | lim05 | 3,255 | 3,894 | 17,252 | 3/5 = 0.60 | 0.24 | 18,187 / -19,185 / 28,534 | 0,150 | 150 ms | 23,655 | 0|0|135|100 | 235 | 3,795 | 19,625 | 22,591 | gate ok, luck NOT beaten |
| dlt_120 | fade4 | 6/150 | stplim2 | 2,505 | 14,330 | 6,176 | 6/9 = 0.67 | 0.19 | 12,381 / -8,080 / 21,757 | 0,150,500 | 500 ms | 26,475 | 1,915|0|30|15 | 1,960 | 3,311 | 21,204 | 7,702 | gate ok, luck NOT beaten |
| dlt_120 | fade4 | 6/90 | stpmkt | 2,543 | 15,582 | 2,510 | 6/8 = 0.75 | 0.24 | 5,583 / -8,062 / 17,218 | 0 | 0 ms | 15,975 | 2,785|0|10|60 | 2,855 | 3,398 | 9,722 | 13,867 | gate ok, luck NOT beaten |
| dlt_120 | fade4 | 6/90 | stplim2 | 2,533 | 13,552 | 3,674 | 6/8 = 0.75 | 0.24 | 6,872 / -8,290 / 18,697 | 0,150 | 150 ms | 15,500 | 1,925|0|10|50 | 1,985 | 3,359 | 10,156 | 12,747 | gate ok, luck NOT beaten |
| vrb_800 | fade4 | 15/150 | stplim2 | 1,963 | -16,924 | 34,053 | 1/5 = 0.20 | 1.00 | 0 / 0 / 0 | none | none | 18,715 | 1,375|0|85|80 | 1,540 | 2,701 | 14,474 | 16,828 | fails gate |
| tik_640 | fade4 | 15/150 | stpmkt | 2,550 | -30,686 | 46,499 | 3/4 = 0.75 | 1.00 | 0 / 0 / 0 | none | none | 60,895 | 7,310|0|105|50 | 7,465 | 3,393 | 50,037 | 10,061 | fails gate |
| tik_640 | fade4 | 15/150 | stplim2 | 2,546 | -30,996 | 45,663 | 3/4 = 0.75 | 1.00 | 0 / 0 / 0 | none | none | 54,550 | 1,535|0|105|35 | 1,675 | 3,383 | 49,492 | 10,061 | fails gate |
| vrb_800 | fade4 | 15/150 | stpmkt | 1,966 | -16,934 | 31,523 | 1/5 = 0.20 | 1.00 | 0 / 0 / 0 | none | none | 23,110 | 1,915|0|85|70 | 2,070 | 2,710 | 18,330 | 16,863 | fails gate |
| dol_2000 | fade4 | 10/90 | lim05 | 3,440 | 14,351 | 229 | 2/5 = 0.40 | 0.24 | 8,944 / -13,924 / 36,281 | none | none | 14,995 | 0|0|75|80 | 155 | 4,579 | 10,261 | 13,429 | fails gate |
| tik_2560 | fade3 | 15/45 | lim05 | 1,387 | -412 | 14,593 | 3/8 = 0.38 | 1.00 | 0 / 0 / 0 | none | none | 9,610 | 0|0|5|120 | 125 | 1,718 | 7,767 | 9,211 | fails gate |
| trb_800 | fade4 | 6/150 | stpmkt | 1,875 | -11,563 | 24,638 | 3/3 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 19,460 | 1,675|0|30|0 | 1,705 | 2,430 | 15,325 | 7,217 | fails gate |
| trb_800 | fade4 | 6/150 | stplim2 | 1,869 | -11,568 | 23,387 | 3/3 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 18,575 | 1,150|0|30|0 | 1,180 | 2,415 | 14,980 | 7,217 | fails gate |
| rng_30 | fade3 | 10/150 | stplim2 | 1,149 | -10,225 | 21,363 | 4/6 = 0.67 | 1.00 | 0 / 0 / 0 | none | none | 15,605 | 1,415|0|25|35 | 1,475 | 1,984 | 12,146 | 13,905 | fails gate |
| tik_1280 | cont3 | 6/150 | stpmkt | 1,346 | 10,037 | 53 | 3/9 = 0.33 | 0.14 | 10,100 / -3,655 / 16,519 | none | none | 9,640 | 820|0|20|10 | 850 | 1,776 | 7,014 | 10,758 | fails gate |
| tik_1280 | cont3 | 6/150 | stplim2 | 1,345 | 10,057 | -52 | 3/9 = 0.33 | 1.00 | 0 / 0 / 0 | none | none | 9,545 | 720|0|20|10 | 750 | 1,776 | 7,019 | 10,758 | fails gate |
| rngatr_1 | fade3 | 15/150 | lim05 | 6,054 | 31,531 | -22,233 | 1/5 = 0.20 | 1.00 | 0 / 0 / 0 | none | none | 49,720 | 0|0|320|65 | 385 | 7,144 | 42,191 | 19,516 | fails gate |
| rk_20 | fade3 | 15/90 | lim05 | 4,149 | -11,294 | 18,928 | 2/2 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 57,875 | 0|0|145|380 | 525 | 6,621 | 50,729 | 12,320 | fails gate |
| rngsr_0p15 | fade3 | 15/150 | lim05 | 3,263 | -1,624 | 8,601 | 3/5 = 0.60 | 1.00 | 0 / 0 / 0 | none | none | 36,225 | 0|0|125|80 | 205 | 3,577 | 32,443 | 17,153 | fails gate |
| flex_24 | cont3 | 10/150 | stplim2 | 4,387 | -7,384 | 14,130 | 5/7 = 0.71 | 1.00 | 0 / 0 / 0 | none | none | 20,890 | 2,900|0|215|60 | 3,175 | 6,912 | 10,803 | 20,413 | fails gate |
| flex_24 | fade4 | 15/150 | lim05 | 2,561 | 9,476 | -4,296 | 2/5 = 0.40 | 1.00 | 0 / 0 / 0 | none | none | 24,955 | 0|0|160|140 | 300 | 4,017 | 20,638 | 17,911 | fails gate |
| rkatr_1 | fade3 | 15/150 | lim05 | 2,464 | -5,687 | 10,052 | 1/4 = 0.25 | 1.00 | 0 / 0 / 0 | none | none | 24,100 | 0|0|130|20 | 150 | 2,580 | 21,370 | 16,179 | fails gate |
| rng_20 | fade4 | 15/90 | stplim2 | 2,301 | 917 | 2,846 | 5/6 = 0.83 | 0.33 | 6,352 / -266 / 25,504 | 0,150,500 | 500 ms | 15,900 | 2,275|0|75|325 | 2,675 | 3,795 | 9,430 | 19,905 | gate ok, luck NOT beaten |
| tik_1280 | cont3 | 6/90 | stpmkt | 1,360 | 9,463 | -5,950 | 3/7 = 0.43 | 1.00 | 0 / 0 / 0 | none | none | 7,380 | 840|0|10|25 | 875 | 1,796 | 4,709 | 9,759 | fails gate |
| tik_1280 | cont3 | 6/90 | stplim2 | 1,359 | 9,483 | -6,030 | 3/7 = 0.43 | 1.00 | 0 / 0 / 0 | none | none | 7,285 | 740|0|10|25 | 775 | 1,796 | 4,714 | 9,759 | fails gate |
| rk_20 | fade3 | 15/150 | lim05 | 3,976 | 4,326 | -1,725 | 1/4 = 0.25 | 1.00 | 0 / 0 / 0 | none | none | 42,895 | 0|0|245|275 | 520 | 6,384 | 35,991 | 23,633 | fails gate |
| fpv_1600 | fade3 | 10/90 | stpmkt | 1,706 | -19,189 | 20,877 | 2/4 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 29,030 | 1,365|0|25|70 | 1,460 | 2,328 | 25,242 | 9,648 | fails gate |
| vol_1600 | fade3 | 10/90 | stpmkt | 1,706 | -19,189 | 20,877 | 2/4 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 29,030 | 1,365|0|25|70 | 1,460 | 2,328 | 25,242 | 9,648 | fails gate |
| fpv_1600 | fade3 | 6/90 | stplim2 | 1,724 | -7,912 | 9,463 | 2/4 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 10,570 | 1,025|0|15|60 | 1,100 | 2,318 | 7,152 | 9,784 | fails gate |
| vol_1600 | fade3 | 6/90 | stplim2 | 1,724 | -7,912 | 9,463 | 2/4 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 10,570 | 1,025|0|15|60 | 1,100 | 2,318 | 7,152 | 9,784 | fails gate |
| cdr_240 | fade3 | 15/90 | lim05 | 3,768 | 7,361 | -5,993 | 2/5 = 0.40 | 1.00 | 0 / 0 / 0 | none | none | 19,565 | 0|0|55|175 | 230 | 3,993 | 15,342 | 15,579 | fails gate |
| rkatr_1 | fade3 | 15/90 | lim05 | 2,522 | -13,798 | 14,991 | 3/4 = 0.75 | 1.00 | 0 / 0 / 0 | none | none | 32,415 | 0|0|90|220 | 310 | 2,614 | 29,491 | 13,395 | fails gate |
| tik_2560 | fade3 | 10/45 | lim05 | 1,389 | -2,761 | 3,339 | 1/4 = 0.25 | 1.00 | 0 / 0 / 0 | none | none | 12,850 | 0|0|5|85 | 90 | 1,718 | 11,042 | 6,070 | fails gate |
| fpv_1600 | fade3 | 6/90 | stpmkt | 1,730 | -7,912 | 8,444 | 2/4 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 13,190 | 1,365|0|15|55 | 1,435 | 2,333 | 9,422 | 8,518 | fails gate |
| vol_1600 | fade3 | 6/90 | stpmkt | 1,730 | -7,912 | 8,444 | 2/4 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 13,190 | 1,365|0|15|55 | 1,435 | 2,333 | 9,422 | 8,518 | fails gate |
| fpv_1600 | fade3 | 10/150 | stpmkt | 1,666 | -22,064 | 22,566 | 2/3 = 0.67 | 1.00 | 0 / 0 / 0 | none | none | 36,585 | 1,340|0|55|35 | 1,430 | 2,265 | 32,890 | 8,999 | fails gate |
| vol_1600 | fade3 | 10/150 | stpmkt | 1,666 | -22,064 | 22,566 | 2/3 = 0.67 | 1.00 | 0 / 0 / 0 | none | none | 36,585 | 1,340|0|55|35 | 1,430 | 2,265 | 32,890 | 8,999 | fails gate |
| fpv_1600 | fade3 | 10/90 | stplim2 | 1,700 | -19,189 | 19,416 | 2/4 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 28,090 | 1,025|0|25|75 | 1,125 | 2,314 | 24,651 | 9,648 | fails gate |
| vol_1600 | fade3 | 10/90 | stplim2 | 1,700 | -19,189 | 19,416 | 2/4 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 28,090 | 1,025|0|25|75 | 1,125 | 2,314 | 24,651 | 9,648 | fails gate |

(first 80 rows, survivors first, then by fold A + fold B income; all rows in ir2/IR2_surv3.pkl). The table above this gate is the pilot rule only; only the SURVIVOR rows are survivor books.

## WALK-FORWARD GATE AND DATE-SHIFT LUCK TEST ON THE WAVE-1 QUALIFIERS (history 202304 .. 202610, 43 months)

Gate: positive in fold A (2023-04..2025-03) AND fold B (2025-04..2026-10) AND walk-forward persistence >= 0.58 (each quarter from the 5th where the trailing 4 quarters were positive: share of those next quarters that were positive; >= 4 such quarters), after slippage and commission, at the stated delay. Luck test: the same entries (same time of day, same direction, same order type and bracket, 0 ms) placed on dates shifted by -10..-1 and +1..+10 calendar days (same session, price must exist there); p = (1 + shifted placements with income >= real) / 21; SURVIVOR = passes the gate at 0 ms and p <= 0.10. Of 218 qualifier cells (L6M pilot rule): 7 pass the gate at 0 ms, 7 are SURVIVORS (gate + luck).

| bar | trigger | T/S pt | entry | trades (history) | fold A $ | fold B $ | WF persistence (hits/picks) | luck p (date shift) | real vs shifted median / max $ | gate passes at (ms) | SURVIVES up to | L6M income before slippage $ | slippage $ entry|target|managed|stop | slippage total $ | commission $ (L6M) | L6M income after $ | L6M max DD $ | VERDICT |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| vol_1000 | fade3 | 10/150 | stplim2 | 4,720 | 18,034 | 34,141 | 9/11 = 0.82 | 0.05 | 46,190 / -16,848 / 17,827 | 0,150,500,1000 | 1000 ms | 29,880 | 3,455|0|180|55 | 3,690 | 6,307 | 21,533 | 20,866 | SURVIVOR |
| vol_1000 | fade3 | 10/150 | stpmkt | 4,735 | 18,040 | 32,793 | 9/11 = 0.82 | 0.05 | 45,252 / -15,598 / 18,548 | 0,150,500,1000 | 1000 ms | 29,880 | 5,020|0|180|60 | 5,260 | 6,331 | 22,429 | 20,871 | SURVIVOR |
| vol_1000 | fade3 | 10/150 | stplim4 | 4,729 | 18,040 | 31,647 | 9/11 = 0.82 | 0.05 | 44,081 / -15,531 / 17,988 | 0,150,500,1000 | 1000 ms | 29,880 | 4,355|0|180|60 | 4,595 | 6,316 | 21,864 | 20,871 | SURVIVOR |
| ur_20 | fade4 | 15/150 | mkt | 7,838 | 23,607 | 23,067 | 4/6 = 0.67 | 0.05 | 46,674 / -31,995 / 33,582 | 0 | 0 ms | 71,625 | 1,100|0|780|355 | 2,235 | 11,471 | 62,579 | 29,995 | SURVIVOR |
| vol_1000 | fade3 | 10/150 | stplim0 | 4,653 | 16,063 | 29,672 | 8/10 = 0.80 | 0.05 | 39,969 / -22,980 / 13,114 | 0,150,500,1000 | 1000 ms | 29,880 | 0|0|170|40 | 210 | 6,186 | 20,004 | 20,806 | SURVIVOR |
| ur_20 | fade4 | 15/90 | mkt | 8,194 | 27,862 | 8,389 | 3/5 = 0.60 | 0.10 | 36,251 / -31,162 / 37,972 | 0 | 0 ms | 70,135 | 1,550|0|575|480 | 2,605 | 12,008 | 62,292 | 24,273 | SURVIVOR |
| vol_1000 | fade3 | 15/150 | stplim0 | 4,361 | 38 | 34,775 | 5/7 = 0.71 | 0.05 | 24,556 / -14,983 / 22,838 | 0,150,500 | 500 ms | 27,845 | 0|0|205|60 | 265 | 5,837 | 17,583 | 17,069 | SURVIVOR |
| vol_1000 | fade3 | 15/150 | stplim2 | 4,422 | -3,326 | 43,423 | 6/8 = 0.75 | 1.00 | 0 / 0 / 0 | none | none | 27,845 | 3,280|0|220|60 | 3,560 | 5,939 | 20,626 | 17,124 | fails gate |
| vol_1000 | fade3 | 15/150 | stpmkt | 4,435 | -3,081 | 42,880 | 6/8 = 0.75 | 1.00 | 0 / 0 / 0 | none | none | 27,845 | 4,780|0|220|70 | 5,070 | 5,958 | 21,697 | 17,129 | fails gate |
| vol_1000 | fade3 | 15/150 | stplim4 | 4,429 | -3,081 | 41,159 | 5/7 = 0.71 | 1.00 | 0 / 0 / 0 | none | none | 27,845 | 4,135|0|220|70 | 4,425 | 5,944 | 20,846 | 17,129 | fails gate |
| ur_20 | fade4 | 10/150 | lim0 | 7,793 | 14,820 | 13,697 | 2/6 = 0.33 | 0.05 | 33,466 / -67,037 / 3,151 | none | none | 56,315 | 0|0|525|210 | 735 | 11,422 | 44,158 | 25,273 | fails gate |
| vol_1000 | fade3 | 15/90 | stplim2 | 4,667 | -7,696 | 32,742 | 5/7 = 0.71 | 1.00 | 0 / 0 / 0 | none | none | 21,900 | 3,450|0|145|210 | 3,805 | 6,326 | 11,914 | 19,180 | fails gate |
| ur_20 | fade4 | 10/150 | mkt | 7,985 | 16,132 | 7,305 | 2/5 = 0.40 | 0.05 | 23,438 / -38,149 / 20,376 | none | none | 69,985 | 1,125|0|525|255 | 1,905 | 11,689 | 42,161 | 23,999 | fails gate |
| vol_1000 | fade3 | 15/90 | stplim4 | 4,674 | -7,391 | 29,538 | 5/7 = 0.71 | 1.00 | 0 / 0 / 0 | none | none | 21,900 | 4,355|0|150|220 | 4,725 | 6,331 | 12,184 | 18,585 | fails gate |
| vol_1000 | fade3 | 15/90 | stpmkt | 4,681 | -7,401 | 29,245 | 5/7 = 0.71 | 1.00 | 0 / 0 / 0 | none | none | 21,900 | 5,035|0|150|210 | 5,395 | 6,350 | 13,340 | 17,714 | fails gate |
| cr_20 | fade4 | 15/150 | lim05 | 2,791 | 13,226 | 8,350 | 4/7 = 0.57 | 0.19 | 15,482 / -6,862 / 30,501 | none | none | 25,970 | 0|0|200|165 | 365 | 4,259 | 21,346 | 21,932 | fails gate |
| mr_20 | cont3 | 15/150 | mkt | 11,335 | 4,633 | 16,890 | 2/6 = 0.33 | 0.10 | 21,524 / -57,675 / 58,450 | 500 | none | 68,105 | 13,950|0|1,220|200 | 15,370 | 15,449 | 46,676 | 19,346 | fails gate |
| ur_30 | fade4 | 15/150 | mkt | 3,374 | 11,628 | 5,117 | 3/7 = 0.43 | 0.10 | 16,745 / -8,335 / 18,431 | none | none | 28,735 | -1,180|0|335|145 | -700 | 5,000 | 24,035 | 19,380 | fails gate |
| cr_20 | cont3 | 15/150 | lim05 | 3,914 | 10,658 | 3,763 | 2/5 = 0.40 | 0.10 | 12,634 / -25,770 / 17,817 | none | none | 40,755 | 0|0|295|165 | 460 | 6,244 | 34,051 | 16,584 | fails gate |
| rg_30 | fade3 | 10/150 | stplim2 | 1,160 | -9,709 | 24,064 | 4/6 = 0.67 | 1.00 | 0 / 0 / 0 | none | none | 16,810 | 1,430|0|25|35 | 1,490 | 2,009 | 13,121 | 14,296 | fails gate |
| ur_20 | fade4 | 15/150 | lim0 | 7,647 | 16,595 | -2,357 | 3/5 = 0.60 | 1.00 | 0 / 0 / 0 | none | none | 62,970 | 0|0|790|290 | 1,080 | 11,205 | 50,685 | 28,741 | fails gate |
| mr_30 | fade4 | 15/150 | mkt | 3,216 | 7,377 | 3,173 | 2/4 = 0.50 | 0.24 | 10,550 / -12,872 / 41,371 | 500 | none | 43,680 | -1,005|0|250|100 | -655 | 4,700 | 41,215 | 16,740 | fails gate |
| cr_20 | fade4 | 10/150 | lim05 | 2,823 | 10,597 | -101 | 2/7 = 0.29 | 1.00 | 0 / 0 / 0 | none | none | 21,240 | 0|0|130|115 | 245 | 4,288 | 16,707 | 14,682 | fails gate |
| rg_30 | fade3 | 10/150 | stplim0 | 1,135 | -8,894 | 18,016 | 3/5 = 0.60 | 1.00 | 0 / 0 / 0 | none | none | 16,810 | 0|0|20|35 | 55 | 1,921 | 11,199 | 14,481 | fails gate |
| cr_20 | fade4 | 15/90 | stplim4 | 1,394 | -17,794 | 24,622 | 2/2 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 33,875 | 2,015|0|45|135 | 2,195 | 2,289 | 28,911 | 6,136 | fails gate |
| cr_20 | fade4 | 15/90 | stplim2 | 1,385 | -17,774 | 24,190 | 2/2 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 33,875 | 1,490|0|45|105 | 1,640 | 2,270 | 27,785 | 6,126 | fails gate |
| ur_20 | fade4 | 10/90 | mkt | 8,258 | 22,705 | -17,118 | 2/4 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 71,305 | 1,575|0|370|390 | 2,335 | 12,100 | 45,540 | 21,990 | fails gate |
| rg_20 | fade4 | 15/150 | stpmkt | 2,256 | -14,423 | 19,554 | 2/4 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 35,685 | 3,445|0|150|75 | 3,670 | 3,659 | 28,996 | 12,283 | fails gate |
| ur_20 | fade4 | 15/90 | lim0 | 7,998 | 20,520 | -15,830 | 3/5 = 0.60 | 1.00 | 0 / 0 / 0 | none | none | 59,495 | 0|0|580|525 | 1,105 | 11,742 | 46,648 | 26,774 | fails gate |
| rg_20 | fade4 | 15/150 | stplim2 | 2,230 | -11,293 | 15,445 | 3/5 = 0.60 | 1.00 | 0 / 0 / 0 | none | none | 35,685 | 2,160|0|135|65 | 2,360 | 3,615 | 29,900 | 11,623 | fails gate |
| cr_20 | fade4 | 15/45 | stplim4 | 1,394 | -10,714 | 13,162 | 2/3 = 0.67 | 1.00 | 0 / 0 / 0 | none | none | 18,350 | 2,015|0|25|330 | 2,370 | 2,289 | 12,961 | 11,765 | fails gate |
| cr_20 | fade4 | 15/90 | stpmkt | 1,401 | -17,794 | 20,228 | 2/2 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 33,875 | 3,770|0|45|185 | 4,000 | 2,294 | 24,951 | 7,401 | fails gate |
| rg_20 | fade4 | 15/150 | stplim4 | 2,241 | -14,928 | 16,887 | 2/4 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 35,685 | 2,795|0|145|75 | 3,015 | 3,630 | 29,540 | 12,283 | fails gate |
| cr_20 | fade4 | 10/90 | stplim2 | 1,385 | -11,119 | 12,380 | 2/2 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 25,260 | 1,490|0|25|85 | 1,600 | 2,270 | 19,840 | 5,918 | fails gate |
| cr_20 | fade4 | 10/90 | stplim4 | 1,394 | -11,134 | 12,022 | 2/2 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 25,260 | 2,015|0|25|120 | 2,160 | 2,289 | 20,571 | 5,928 | fails gate |
| rg_20 | fade4 | 15/150 | stplim0 | 2,190 | -12,679 | 13,549 | 2/3 = 0.67 | 1.00 | 0 / 0 / 0 | none | none | 35,685 | 0|0|130|80 | 210 | 3,538 | 26,762 | 9,936 | fails gate |
| cr_20 | fade4 | 15/45 | stpmkt | 1,402 | -10,714 | 11,223 | 2/3 = 0.67 | 1.00 | 0 / 0 / 0 | none | none | 18,350 | 3,770|0|25|930 | 4,725 | 2,294 | 10,251 | 14,465 | fails gate |
| cr_20 | fade4 | 15/45 | stplim2 | 1,385 | -10,699 | 10,665 | 2/3 = 0.67 | 1.00 | 0 / 0 / 0 | none | none | 18,350 | 1,490|0|25|270 | 1,785 | 2,270 | 11,850 | 11,720 | fails gate |
| mr_30 | fade4 | 15/150 | lim0 | 3,130 | 5,452 | -6,156 | 2/4 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 45,045 | 0|0|255|45 | 300 | 4,617 | 40,128 | 17,735 | fails gate |
| cr_20 | fade4 | 10/45 | stplim4 | 1,394 | -7,539 | 6,197 | 2/4 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 16,380 | 2,015|0|15|270 | 2,300 | 2,289 | 12,491 | 6,465 | fails gate |
| cr_20 | fade4 | 15/90 | stplim0 | 1,367 | -18,004 | 16,543 | 2/2 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 33,875 | 0|0|40|130 | 170 | 2,241 | 26,544 | 5,289 | fails gate |
| cr_20 | fade4 | 10/45 | stpmkt | 1,402 | -7,539 | 6,053 | 2/4 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 16,380 | 3,770|0|15|840 | 4,625 | 2,294 | 9,916 | 9,035 | fails gate |
| cr_20 | fade4 | 10/90 | stpmkt | 1,402 | -11,134 | 9,448 | 2/2 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 25,260 | 3,770|0|25|155 | 3,950 | 2,294 | 16,731 | 7,786 | fails gate |
| ur_20 | fade4 | 6/150 | mkt | 8,115 | 10,776 | -12,913 | 4/6 = 0.67 | 1.00 | 0 / 0 / 0 | none | none | 36,280 | 1,310|0|280|155 | 1,745 | 11,868 | 20,552 | 21,939 | fails gate |
| mr_20 | fade3 | 15/45 | lim05 | 5,477 | -4,592 | 1,858 | 1/2 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 46,445 | 0|0|55|870 | 925 | 8,683 | 36,837 | 10,776 | fails gate |
| cr_20 | fade4 | 10/90 | stplim0 | 1,367 | -11,294 | 8,383 | 2/2 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 25,260 | 0|0|20|90 | 110 | 2,241 | 17,024 | 6,722 | fails gate |
| rg_30 | fade3 | 10/90 | stplim2 | 1,186 | -19,148 | 16,213 | 3/3 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 21,210 | 1,490|0|5|40 | 1,535 | 2,081 | 17,474 | 7,326 | fails gate |
| cr_20 | fade4 | 10/45 | stplim2 | 1,385 | -7,524 | 4,570 | 2/4 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 16,380 | 1,490|0|15|215 | 1,720 | 2,270 | 11,765 | 6,440 | fails gate |
| cr_20 | fade4 | 15/45 | stplim0 | 1,368 | -10,974 | 7,798 | 2/3 = 0.67 | 1.00 | 0 / 0 / 0 | none | none | 18,350 | 0|0|20|165 | 185 | 2,241 | 11,839 | 12,240 | fails gate |
| ur_20 | fade4 | 15/45 | mkt | 8,337 | 9,872 | -14,658 | 1/3 = 0.33 | 1.00 | 0 / 0 / 0 | none | none | 43,835 | 1,625|0|170|1,290 | 3,085 | 12,245 | 34,305 | 22,628 | fails gate |
| ur_20 | fade4 | 10/90 | lim0 | 8,061 | 16,117 | -20,992 | 3/5 = 0.60 | 1.00 | 0 / 0 / 0 | none | none | 55,655 | 0|0|370|365 | 735 | 11,839 | 43,081 | 17,326 | fails gate |
| ur_20 | fade3 | 15/150 | lim05 | 6,004 | 30,581 | -36,380 | 4/6 = 0.67 | 1.00 | 0 / 0 / 0 | none | none | 32,325 | 0|0|560|165 | 725 | 9,341 | 22,259 | 34,924 | fails gate |
| rg_20 | fade4 | 10/90 | stplim2 | 2,386 | 6,526 | -13,044 | 3/6 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 12,290 | 2,330|0|50|300 | 2,680 | 3,887 | 4,033 | 14,184 | fails gate |
| rg_20 | fade4 | 10/90 | stpmkt | 2,414 | 6,641 | -13,599 | 3/6 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 12,290 | 3,675|0|50|345 | 4,070 | 3,930 | 3,735 | 13,613 | fails gate |
| mr_30 | fade3 | 6/150 | lim05 | 1,661 | -766 | -6,623 | 2/5 = 0.40 | 1.00 | 0 / 0 / 0 | none | none | 11,825 | 0|0|25|65 | 90 | 2,580 | 9,155 | 10,912 | fails gate |
| ur_20 | fade4 | 15/90 | lim05 | 3,431 | 1,106 | -8,802 | 2/3 = 0.67 | 1.00 | 0 / 0 / 0 | none | none | 36,915 | 0|0|140|390 | 530 | 5,474 | 30,911 | 16,294 | fails gate |
| cr_20 | fade3 | 10/150 | stplim2 | 1,887 | -3,106 | -5,137 | 1/2 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 9,840 | 2,150|0|65|50 | 2,265 | 3,161 | 7,269 | 16,076 | fails gate |
| rg_20 | fade4 | 10/90 | stplim4 | 2,397 | 6,501 | -14,977 | 3/6 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 12,290 | 2,995|0|50|310 | 3,355 | 3,901 | 4,599 | 13,809 | fails gate |
| rg_30 | fade3 | 10/90 | stplim0 | 1,160 | -18,328 | 9,569 | 2/2 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 21,210 | 0|0|5|45 | 50 | 1,989 | 15,771 | 7,326 | fails gate |
| cr_20 | fade3 | 10/150 | stplim4 | 1,899 | -2,926 | -6,345 | 1/2 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 9,840 | 2,850|0|60|45 | 2,955 | 3,165 | 7,385 | 16,081 | fails gate |
| rg_30 | fade3 | 15/150 | stplim2 | 1,122 | -1,529 | -9,687 | 1/2 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 15,175 | 1,405|0|40|70 | 1,515 | 1,970 | 10,640 | 13,172 | fails gate |
| cr_20 | cont3 | 10/150 | lim05 | 4,069 | 4,922 | -16,491 | 2/3 = 0.67 | 1.00 | 0 / 0 / 0 | none | none | 51,645 | 0|0|195|150 | 345 | 6,553 | 44,747 | 11,826 | fails gate |
| rg_30 | fade3 | 15/150 | stplim4 | 1,131 | -1,574 | -10,320 | 1/2 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 15,175 | 1,890|0|40|70 | 2,000 | 1,994 | 12,076 | 13,182 | fails gate |
| rg_30 | fade3 | 15/150 | stpmkt | 1,146 | -1,058 | -10,988 | 1/2 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 15,175 | 3,820|0|35|70 | 3,925 | 2,009 | 12,946 | 13,187 | fails gate |
| ur_20 | fade4 | 15/45 | lim05 | 3,536 | 7,270 | -19,929 | 1/5 = 0.20 | 1.00 | 0 / 0 / 0 | none | none | 10,980 | 0|0|30|625 | 655 | 5,643 | 4,682 | 15,211 | fails gate |
| cr_20 | fade4 | 6/45 | stplim2 | 1,385 | -9,829 | -3,225 | 2/4 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 13,020 | 1,490|0|5|180 | 1,675 | 2,270 | 6,895 | 5,290 | fails gate |
| rg_30 | fade3 | 15/45 | stplim4 | 1,222 | -7,217 | -5,887 | 1/1 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 22,600 | 2,075|0|10|255 | 2,340 | 2,178 | 18,827 | 5,004 | fails gate |
| rg_20 | fade3 | 10/150 | stplim4 | 4,242 | -8,569 | -5,227 | 1/3 = 0.33 | 1.00 | 0 / 0 / 0 | none | none | 26,885 | 6,165|0|170|120 | 6,455 | 7,231 | 20,309 | 19,270 | fails gate |
| ur_20 | fade3 | 6/150 | lim05 | 6,617 | 27,959 | -41,780 | 3/5 = 0.60 | 1.00 | 0 / 0 / 0 | none | none | 31,140 | 0|0|185|80 | 265 | 10,435 | 20,440 | 20,703 | fails gate |
| rg_30 | fade3 | 15/90 | stpmkt | 1,194 | -9,363 | -4,581 | 1/1 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 24,765 | 3,890|0|15|75 | 3,980 | 2,101 | 22,469 | 6,920 | fails gate |
| vol_2000 | fade3 | 6/150 | stpmkt | 1,206 | -12,182 | -2,055 | 1/2 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 14,425 | 1,225|0|5|45 | 1,275 | 1,897 | 8,723 | 10,723 | fails gate |
| rg_30 | fade3 | 15/45 | stplim2 | 1,213 | -7,217 | -7,028 | 2/2 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 22,600 | 1,545|0|10|265 | 1,820 | 2,154 | 18,941 | 5,310 | fails gate |
| vol_2000 | fade3 | 6/150 | stplim4 | 1,205 | -12,182 | -2,075 | 1/2 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 14,425 | 1,155|0|10|45 | 1,210 | 1,897 | 8,813 | 10,633 | fails gate |
| vol_2000 | fade3 | 6/90 | stpmkt | 1,226 | -6,871 | -7,492 | 0/0 = n/a | 1.00 | 0 / 0 / 0 | none | none | 13,300 | 1,240|0|0|40 | 1,280 | 1,926 | 9,414 | 6,698 | fails gate |
| vol_2000 | fade3 | 6/90 | stplim4 | 1,225 | -6,871 | -7,558 | 0/0 = n/a | 1.00 | 0 / 0 / 0 | none | none | 13,300 | 1,170|0|0|35 | 1,205 | 1,926 | 9,419 | 6,693 | fails gate |
| vol_2000 | fade3 | 6/90 | stplim2 | 1,224 | -6,871 | -7,668 | 0/0 = n/a | 1.00 | 0 / 0 / 0 | none | none | 13,300 | 985|0|0|35 | 1,020 | 1,926 | 11,339 | 5,193 | fails gate |
| rg_30 | fade3 | 10/90 | lim05 | 4,024 | -5,723 | -8,958 | 2/4 = 0.50 | 1.00 | 0 / 0 / 0 | none | none | 23,220 | 0|0|55|285 | 340 | 6,428 | 16,452 | 19,429 | fails gate |
| cr_20 | fade4 | 10/150 | stplim4 | 1,366 | -6,439 | -8,367 | 2/3 = 0.67 | 1.00 | 0 / 0 / 0 | none | none | 17,095 | 1,980|0|55|20 | 2,055 | 2,246 | 12,074 | 8,783 | fails gate |
| vol_2000 | fade3 | 6/150 | stplim2 | 1,204 | -12,182 | -2,755 | 0/0 = n/a | 1.00 | 0 / 0 / 0 | none | none | 14,425 | 970|0|5|45 | 1,020 | 1,897 | 11,378 | 8,068 | fails gate |
| rg_30 | fade3 | 15/90 | stplim4 | 1,178 | -9,858 | -5,258 | 1/1 = 1.00 | 1.00 | 0 / 0 / 0 | none | none | 24,765 | 1,960|0|20|70 | 2,050 | 2,086 | 21,604 | 6,915 | fails gate |

(first 80 rows, survivors first, then by fold A + fold B income; all rows in ir2/IR2_surv.pkl). The table above this gate is the pilot rule only; only the SURVIVOR rows are survivor books.

## L3 (ORDER BY ORDER) vs WITHOUT, split by target size and hold time (MBO replay of limit entries on 12 sampled days, 2026-05..2026-10; 6 bar configs ur_3 ur_5 ur_20 rg_6 vol_100 vol_300; fade after 3 bars; stop 90 pt; delays 0/150/500 ms)

Method: each limit order is placed at its arrival time into the exact book rebuilt from the MBO records (code/mbo_book); queue ahead = every order resting at our price at that moment; cancels, fills and priority-losing modifies ahead move us forward; we fill when the queue is empty and a trade prints at our price, or price trades through, or an order behind us fills; marketable on arrival fills at the limit price. Cancel after 60 s or 3 bars. Exits are played on the print tape with the same delay. Stop-market / stop-limit TRIGGER fills take liquidity and are not queue problems; they are not replayed here. Slippage here is the target / managed / stop legs only (a resting limit has no entry slippage: entry leg 0 by construction).

All target sizes pooled (4..25 pt):

| order | delay ms | fill model | signals x targets | fill rate | income after slippage and commission $ | $ per fill |
|---|---|---|---|---|---|---|
| lim0 | 0 | WITHOUT L3: print tape (trade through by 1 tick) | 78,774 | 96.1% | -2,465,837 | -32.58 |
| lim0 | 0 | optimistic bound (touch) | 78,541 | 97.5% | -2,367,432 | -30.90 |
| lim0 | 0 | WITH L3 queue | 79,070 | 97.7% | -2,275,643 | -29.47 |
| lim0 | 0 | L2-depth-only queue | 79,070 | 97.7% | -2,275,643 | -29.47 |
| lim0 | 0 | L3 + step-in | 79,070 | 97.7% | -2,274,082 | -29.44 |
| lim0 | 0 | L3 + pull-cancel | 79,069 | 97.7% | -2,275,319 | -29.46 |
| lim0 | 150 | WITHOUT L3: print tape (trade through by 1 tick) | 80,164 | 90.1% | -2,958,931 | -40.96 |
| lim0 | 150 | optimistic bound (touch) | 79,911 | 91.8% | -2,783,282 | -37.96 |
| lim0 | 150 | WITH L3 queue | 80,358 | 90.9% | -2,819,046 | -38.60 |
| lim0 | 150 | L2-depth-only queue | 80,360 | 90.9% | -2,819,111 | -38.61 |
| lim0 | 150 | L3 + step-in | 80,359 | 90.9% | -2,818,421 | -38.59 |
| lim0 | 150 | L3 + pull-cancel | 80,409 | 90.8% | -2,819,215 | -38.62 |
| lim0 | 500 | WITHOUT L3: print tape (trade through by 1 tick) | 82,391 | 85.5% | -2,970,091 | -42.15 |
| lim0 | 500 | optimistic bound (touch) | 82,121 | 87.0% | -2,850,419 | -39.90 |
| lim0 | 500 | WITH L3 queue | 82,735 | 86.1% | -2,876,437 | -40.38 |
| lim0 | 500 | L2-depth-only queue | 82,736 | 86.1% | -2,876,183 | -40.38 |
| lim0 | 500 | L3 + step-in | 82,735 | 86.1% | -2,875,962 | -40.37 |
| lim0 | 500 | L3 + pull-cancel | 82,820 | 86.0% | -2,868,191 | -40.29 |
| lim05 | 0 | WITHOUT L3: print tape (trade through by 1 tick) | 95,501 | 69.2% | -1,745,718 | -26.41 |
| lim05 | 0 | optimistic bound (touch) | 95,045 | 71.7% | -1,371,813 | -20.14 |
| lim05 | 0 | WITH L3 queue | 96,304 | 69.9% | -1,530,159 | -22.73 |
| lim05 | 0 | L2-depth-only queue | 96,310 | 69.9% | -1,529,526 | -22.72 |
| lim05 | 0 | L3 + step-in | 96,302 | 69.9% | -1,530,309 | -22.73 |
| lim05 | 0 | L3 + pull-cancel | 96,679 | 69.5% | -1,514,686 | -22.55 |
| lim05 | 150 | WITHOUT L3: print tape (trade through by 1 tick) | 96,931 | 67.0% | -1,933,862 | -29.76 |
| lim05 | 150 | optimistic bound (touch) | 96,395 | 69.2% | -1,589,832 | -23.82 |
| lim05 | 150 | WITH L3 queue | 97,539 | 67.6% | -1,740,147 | -26.40 |
| lim05 | 150 | L2-depth-only queue | 97,547 | 67.6% | -1,741,343 | -26.42 |
| lim05 | 150 | L3 + step-in | 97,537 | 67.6% | -1,740,292 | -26.40 |
| lim05 | 150 | L3 + pull-cancel | 97,702 | 67.3% | -1,772,246 | -26.97 |
| lim05 | 500 | WITHOUT L3: print tape (trade through by 1 tick) | 99,695 | 64.3% | -1,844,434 | -28.76 |
| lim05 | 500 | optimistic bound (touch) | 99,243 | 66.4% | -1,503,177 | -22.82 |
| lim05 | 500 | WITH L3 queue | 100,159 | 64.8% | -1,685,254 | -25.96 |
| lim05 | 500 | L2-depth-only queue | 100,167 | 64.8% | -1,686,450 | -25.98 |
| lim05 | 500 | L3 + step-in | 100,157 | 64.8% | -1,685,399 | -25.97 |
| lim05 | 500 | L3 + pull-cancel | 100,340 | 64.5% | -1,718,436 | -26.56 |

### By target size (income after slippage and commission, $ per fill; gain = WITH L3 queue minus WITHOUT)

| order | target pt | fill rate WITHOUT L3 | fill rate WITH L3 | $/fill WITHOUT | $/fill WITH L3 | L3 gain $/fill | L3 gain total $ (12 days) | L2-only minus L3 $/fill | touch bound minus L3 $/fill |
|---|---|---|---|---|---|---|---|---|---|
| lim0 | 4 | 91.0% | 92.0% | -34.09 | -30.84 | 3.25 | 110,884 | 0.00 | -0.92 |
| lim0 | 6 | 90.9% | 91.9% | -32.23 | -29.22 | 3.01 | 91,360 | 0.00 | -1.07 |
| lim0 | 8 | 90.5% | 91.5% | -41.49 | -37.64 | 3.85 | 97,426 | -0.01 | -0.68 |
| lim0 | 10 | 90.3% | 91.3% | -40.08 | -37.50 | 2.58 | 57,846 | 0.00 | 0.52 |
| lim0 | 12 | 90.5% | 91.3% | -37.28 | -36.97 | 0.31 | 416 | -0.02 | 1.10 |
| lim0 | 15 | 90.0% | 90.9% | -41.27 | -40.09 | 1.18 | 20,075 | 0.00 | 1.39 |
| lim0 | 20 | 89.6% | 90.5% | -46.56 | -45.36 | 1.20 | 17,484 | 0.00 | 0.19 |
| lim0 | 25 | 90.1% | 91.3% | -45.16 | -43.16 | 2.01 | 28,242 | 0.05 | -0.18 |
| lim05 | 4 | 68.3% | 68.9% | -26.66 | -22.98 | 3.68 | 119,926 | -0.01 | 1.82 |
| lim05 | 6 | 67.7% | 68.3% | -22.53 | -18.30 | 4.23 | 125,800 | 0.03 | 0.91 |
| lim05 | 8 | 67.2% | 67.8% | -27.03 | -21.79 | 5.24 | 135,539 | -0.02 | 0.77 |
| lim05 | 10 | 67.0% | 67.4% | -31.83 | -26.72 | 5.12 | 115,855 | -0.03 | 3.41 |
| lim05 | 12 | 66.6% | 67.1% | -28.70 | -25.77 | 2.93 | 59,870 | 0.17 | 4.41 |
| lim05 | 15 | 65.8% | 66.2% | -25.35 | -21.11 | 4.23 | 77,221 | -0.15 | 1.96 |
| lim05 | 20 | 64.8% | 65.2% | -29.33 | -32.55 | -3.22 | -53,412 | -0.08 | 5.42 |
| lim05 | 25 | 64.1% | 64.9% | -44.95 | -45.85 | -0.90 | -12,346 | -0.12 | 8.21 |

### By hold time (all targets pooled; hold = fill to exit)

| order | hold time | trades WITHOUT L3 | trades WITH L3 | $/trade WITHOUT | $/trade WITH L3 | L3 gain $/trade | L3 gain total $ | L2-only minus L3 $/trade |
|---|---|---|---|---|---|---|---|---|
| lim0 | < 30 s | 70,734 | 73,146 | 140.86 | 140.23 | -0.63 | 293,396 | -0.00 |
| lim0 | 30 s - 2 min | 47,255 | 47,741 | 99.60 | 101.11 | 1.50 | 120,228 | -0.01 |
| lim0 | 2 - 10 min | 54,171 | 54,316 | -79.47 | -80.07 | -0.60 | -44,242 | -0.01 |
| lim0 | > 10 min | 46,219 | 46,289 | -405.90 | -404.11 | 1.79 | 54,351 | 0.04 |
| lim05 | < 30 s | 68,627 | 71,004 | 142.29 | 141.81 | -0.48 | 304,480 | 0.00 |
| lim05 | 30 s - 2 min | 42,052 | 42,257 | 99.46 | 101.86 | 2.40 | 121,753 | 0.04 |
| lim05 | 2 - 10 min | 46,950 | 47,021 | -84.99 | -83.21 | 1.78 | 77,616 | -0.02 |
| lim05 | > 10 min | 37,599 | 37,874 | -411.74 | -407.05 | 4.70 | 64,604 | -0.07 |

### By fold and market speed

| split | bucket | fill rate WITHOUT | fill rate WITH L3 | $/fill WITHOUT | $/fill WITH L3 | gain $/fill | L2-only minus L3 $/fill |
|---|---|---|---|---|---|---|---|
| half | A (May-Jul days) | 79.3% | 79.7% | -39.75 | -37.27 | 2.47 | 0.02 |
| half | B (Aug-Oct days) | 74.1% | 75.5% | -21.05 | -17.49 | 3.56 | -0.06 |
| spd | slow | 75.9% | 76.9% | -18.14 | -15.43 | 2.70 | -0.04 |
| spd | normal | 79.1% | 79.9% | -43.06 | -41.08 | 1.98 | 0.03 |
| spd | fast | 79.1% | 79.7% | -39.72 | -35.19 | 4.53 | -0.01 |
| spd | very fast | 67.7% | 66.9% | -22.61 | -18.47 | 4.15 | -0.07 |

Placement and pull rules (pull-back limit, total income $ over the sample, all targets): delay 0: L3 -1,530,159, step-in -1,530,309, pull-cancel -1,514,686; delay 150: L3 -1,740,147, step-in -1,740,292, pull-cancel -1,772,246; delay 500: L3 -1,685,254, step-in -1,685,399, pull-cancel -1,718,436.

WHICH PARTS NEED L3 (order by order) vs ONLY L2 (depth): the queue-ahead size at placement is L2 (displayed depth); L3 is needed only to know WHICH cancels were ahead of us (L2-only minus L3 column) and to run the pull-cancel rule. If the L2-only minus L3 column is near zero the live order can be placed from depth alone. MBO history exists 2026-05..10 (this sample) and 2023-04..2026-04 (not replayed).

## THE W-PLAN-AS CANDIDATE BOOKS (manifest IR_manifest_c1, 40 books, their OWN triggers) RE-SCORED ON THE TICK TAPE: window 202304 .. 202610, 5 entry order types x delays 0/50/150/300/500/1000 ms

Signal time = the stamped second of the event + 1 s (the earliest instant the event file allows; the delay ladder is added on top, so "0 ms" here is the engine's own entry second, not a zero-latency fill). Entry geometry for the order types (the events carry no bar): reference price = last print at that time; STOP-MARKET and STOP-LIMIT trigger 1 pt beyond it in the trade direction (stop-limit offset 2 ticks); LIMIT at the reference price and LIMIT 1 pt better (pull-back); cancel after 60 s. Bracket = the manifest target / stop (points), hard time exit 60 minutes (IR_MANAGEMENT_KEYS tstop; NOTE the engine itself holds to the session bell: the RANKING section at the top scores both exits and shows that the 60-minute exit is what makes IR_AS01 fail here), one position at a time per book, 1 lot (the event files carry 2 lots: double every $). SURVIVOR = PASS (folds A, B, L6M all positive AND walk-forward persistence >= 0.58 with >= 4 picks, trailing 4 quarters -> next quarter) and date-shift luck p <= 0.10 (same events moved by -10..-1 and +1..+10 days, same direction, same order type, 0 ms; p = (1 + shifted placements with income >= real) / 21). PASS = positive in fold A (2023-04..2025-03), fold B (2025-04..2026-10) and L6M, >= 150 trades; the walk-forward persistence gate IS applied (trailing 4 quarters positive -> next quarter positive, >= 0.58 over >= 4 such quarters); the 40 books are de-duplicated to 33 unique event sets (duplicates are shown once, the bracket (= ...) lists the identical copies); the date-shift luck result stays its own column. Several manifest books are duplicates of each other (IR_AS04 = IR_AS05, IR_NY01..04 identical event sets, IR_AS09 ~ IR_AS10, IR_NP03 = IR_NP04): they give identical rows. Speed buckets are prints per second over the 5 s before the signal: slow < 5.2, normal 5.2-25.0, fast 25.0-60.2, very fast > 60.2. Skipped signals (no print within 5 s: pre-open windows dropped from this tape): 16 of 30,891.

### ANSWER: 20 of 33 UNIQUE books pass the folds and the walk-forward gate at 0 ms with at least one of the five entry order types; survival ms is the slowest delay at which the SAME order type still passes in both folds and L6M.

| book | session | with/fade | T/S pt | best entry order | trades | fill rate | win% | income BEFORE slippage $ | slippage $ entry|target|managed|full stop | slippage total $ | % of before | commission $ | income AFTER slippage and commission $ | max DD $ | fold A $ | fold B $ | L6M $ | walk-forward persistence (hits/picks) | survives up to | stops in speed bucket (net by slow|normal|fast|very fast) | stand-aside rule | price | date-shift luck p (real / shifted median / max $) | VERDICT |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| IR_AS04 (= IR_AS05) | Asia | with | 4/150 | stop-limit +1pt, 2 ticks | 474 | 80% | 91% | 15,490 | 1,735|0|65|0 | 1,800 | 12% | 2,294 | 11,396 | 2,522 | 1,663 | 9,733 | 1,396 | 7/8 = 0.88 | 50 ms | 1,830/8,765/1,956/-1,155 | no entry when prints/s over the prior 5 s > 60 (stand aside in: very fast) | 1,155 | 0.05 (11,396 / -993 / 6,753) | SURVIVOR |
| IR_AS02 | Asia | with | 4/150 | limit at signal price | 333 | 91% | 88% | 9,460 | 0|0|85|0 | 85 | 1% | 1,612 | 7,763 | 1,921 | 561 | 7,202 | 3,313 | 7/9 = 0.78 | 1000 ms | 7,723/449/-408/0 | no entry when prints/s over the prior 5 s > 25 (stand aside in: fast, very fast) | 408 | 0.05 (7,763 / -3,716 / 4,581) | SURVIVOR |
| IR_AS01 | Asia | with | 4/150 | limit 1 pt pull-back | 228 | 70% | 90% | 7,920 | 0|0|45|0 | 45 | 1% | 1,104 | 6,771 | 2,663 | -1,345 | 8,116 | 4,059 | 5/5 = 1.00 | FAILS gates (best shown) | 5,366/955/451/0 | none needed | 0 | 0.05 (6,771 / -2,157 / 3,504) | fails folds or walk-forward |
| IR_AS07 | Asia | with | 4/150 | market | 457 | 100% | 87% | 9,165 | 270|0|150|0 | 420 | 5% | 2,212 | 6,533 | 5,421 | 3,424 | 3,109 | 3,914 | 8/9 = 0.89 | 0 ms ONLY | 948/4,312/1,274/0 | none needed | 0 | 0.05 (6,533 / -2,572 / 4,886) | SURVIVOR |
| IR_AS08 | Asia | with | 4/150 | stop-market +1pt | 269 | 82% | 89% | 9,855 | 1,995|0|70|30 | 2,095 | 21% | 1,302 | 6,458 | 3,035 | 3,182 | 3,276 | 4,136 | 8/10 = 0.80 | 1000 ms | 5,016/3,725/-2,434/150 | no entry when prints/s over the prior 5 s > 25 (stand aside in: fast, very fast) | 2,283 | 0.05 (6,458 / -1,278 / 3,133) | SURVIVOR |
| IR_AS03 | Asia | fade | 4/150 | market | 284 | 100% | 90% | 6,660 | 400|0|65|0 | 465 | 7% | 1,375 | 4,820 | 2,840 | 1,735 | 3,085 | 1,786 | 7/10 = 0.70 | 0 ms ONLY | 2,331/2,317/172/0 | none needed | 0 | 0.10 (4,820 / -2,302 / 4,986) | SURVIVOR |
| IR_AS06 | Asia | with | 4/150 | market | 485 | 100% | 86% | 6,435 | -735|0|90|15 | -630 | -10% | 2,347 | 4,718 | 6,886 | -4,095 | 8,813 | 6,752 | 3/3 = 1.00 | FAILS gates (best shown) | -2,892/5,869/1,515/225 | none needed | 0 | 0.05 (4,718 / -4,290 / 3,663) | fails folds or walk-forward |
| IR_AS09 (= IR_AS10) | Asia | with | 4/150 | market | 936 | 100% | 87% | 6,025 | -520|0|240|25 | -255 | -4% | 4,530 | 1,750 | 9,475 | -4,487 | 6,237 | 9,598 | 1/3 = 0.33 | FAILS gates (best shown) | -6,458/6,573/1,560/75 | none needed | 0 | 0.05 (1,750 / -9,773 / 48) | fails folds or walk-forward |
| IR_LO07 | London | with | 4/150 | stop-market +1pt | 2,016 | 80% | 87% | 39,370 | 8,735|0|285|0 | 9,020 | 23% | 9,757 | 20,593 | 10,593 | -5,133 | 25,725 | 9,873 | 4/6 = 0.67 | FAILS gates (best shown) | 4,536/14,403/1,503/150 | none needed | 0 | 0.05 (20,593 / -6,403 / 2,440) | fails folds or walk-forward |
| IR_LO02 | London | fade | 4/150 | stop-market +1pt | 775 | 83% | 90% | 20,590 | 3,190|0|85|0 | 3,275 | 16% | 3,751 | 13,564 | 4,212 | 2,332 | 11,232 | 6,787 | 5/7 = 0.71 | 1000 ms | 1,538/9,449/1,976/601 | none needed | 0 | 0.05 (13,564 / -3,808 / 7,432) | SURVIVOR |
| IR_LO05 | London | fade | 6/150 | stop-market +1pt | 628 | 83% | 86% | 19,245 | 2,975|0|175|0 | 3,150 | 16% | 3,040 | 13,055 | 4,757 | 3,001 | 10,054 | 5,556 | 6/8 = 0.75 | 1000 ms | 5,422/4,467/2,360/806 | none needed | 0 | 0.05 (13,055 / -2,988 / 9,696) | SURVIVOR |
| IR_LO08 | London | fade | 4/150 | stop-market +1pt | 892 | 84% | 90% | 17,350 | 3,600|0|175|25 | 3,800 | 22% | 4,317 | 9,233 | 6,929 | 3,719 | 5,514 | 3,687 | 5/8 = 0.62 | 1000 ms | 9,470/-1,978/1,439/301 | no entry when prints/s over the prior 5 s > 5 (stand aside in: normal, fast, very fast) | 238 | 0.05 (9,233 / -4,199 / 6,179) | SURVIVOR |
| IR_LO03 | London | with | 8/150 | stop-market +1pt | 410 | 80% | 77% | 11,065 | 1,250|0|215|5 | 1,470 | 13% | 1,984 | 7,611 | 6,128 | -1,602 | 9,213 | 2,195 | 4/7 = 0.57 | FAILS gates (best shown) | 6,050/1,942/2,088/-2,469 | no entry when prints/s over the prior 5 s > 60 (stand aside in: very fast) | 2,469 | 0.05 (7,611 / -2,197 / 6,582) | fails folds or walk-forward |
| IR_LO04 | London | fade | 4/150 | market | 452 | 100% | 92% | 9,555 | 1,290|0|60|5 | 1,355 | 14% | 2,188 | 6,012 | 5,779 | 1,766 | 4,246 | 4,221 | 3/5 = 0.60 | 500 ms | 6,188/1,857/752/-2,784 | no entry when prints/s over the prior 5 s > 60 (stand aside in: very fast) | 2,784 | 0.05 (6,012 / -2,995 / 1,871) | SURVIVOR |
| IR_LO06 | London | with | 4/150 | market | 1,478 | 100% | 87% | 16,500 | 3,430|0|310|0 | 3,740 | 23% | 7,154 | 5,606 | 7,924 | 888 | 4,719 | 5,225 | 3/7 = 0.43 | FAILS gates (best shown) | -7,842/14,347/-525/-374 | no entry when prints/s over the prior 5 s > 25 (stand aside in: fast, very fast) | 899 | 0.14 (5,606 / -9,703 / 6,481) | fails folds or walk-forward |
| IR_LO01 | London | with | 4/150 | limit at signal price | 349 | 94% | 89% | 1,875 | 0|0|80|0 | 80 | 4% | 1,689 | 106 | 4,289 | -838 | 944 | 2,090 | 1/6 = 0.17 | FAILS gates (best shown) | 1,640/631/-961/-1,204 | no entry when prints/s over the prior 5 s > 25 (stand aside in: fast, very fast) | 2,166 | 0.43 (106 / -4,536 / 4,589) | fails folds or walk-forward |
| IR_LO09 (= IR_LO10) | London | with | 6/150 | stop-market +1pt | 590 | 78% | 82% | 4,725 | 1,990|0|185|5 | 2,180 | 46% | 2,856 | -311 | 8,298 | 3,115 | -3,426 | 208 | 3/7 = 0.43 | FAILS gates (best shown) | 2,629/-957/-1,924/-59 | no entry when prints/s over the prior 5 s > 5 (stand aside in: normal, fast, very fast) | 2,940 | 0.33 (-311 / -3,602 / 7,202) | fails folds or walk-forward |
| IR_NY09 | NY AM | with | 4/150 | stop-market +1pt | 607 | 92% | 98% | 33,845 | 1,050|0|20|0 | 1,070 | 3% | 2,938 | 29,837 | 3,005 | 14,400 | 15,437 | 4,735 | 11/11 = 1.00 | 1000 ms | 0/4,091/9,693/16,053 | none needed | 0 | 0.05 (29,837 / -4,055 / 14,332) | SURVIVOR |
| IR_NY10 | NY AM | with | 6/150 | stop-market +1pt | 707 | 92% | 93% | 33,920 | 1,620|0|60|15 | 1,695 | 5% | 3,422 | 28,803 | 7,072 | 15,908 | 12,895 | 6,308 | 9/11 = 0.82 | 1000 ms | 949/16,229/16,122/-4,497 | no entry when prints/s over the prior 5 s > 60 (stand aside in: very fast) | 4,497 | 0.05 (28,803 / -9,162 / 18,524) | SURVIVOR |
| IR_NY08 | NY AM | with | 4/150 | stop-market +1pt | 970 | 93% | 96% | 31,255 | 1,440|0|20|0 | 1,460 | 5% | 4,695 | 25,100 | 14,958 | 5,846 | 19,254 | 8,719 | 7/8 = 0.88 | 1000 ms | 0/1,022/11,169/12,909 | none needed | 0 | 0.05 (25,100 / -7,638 / 11,681) | SURVIVOR |
| IR_NY07 | NY AM | with | 4/150 | stop-market +1pt | 557 | 92% | 96% | 28,275 | 1,355|0|10|0 | 1,365 | 5% | 2,696 | 24,214 | 2,934 | 3,515 | 20,700 | 11,199 | 7/10 = 0.70 | 150 ms | 121/4,784/16,216/3,093 | none needed | 0 | 0.05 (24,214 / -6,227 / 13,750) | SURVIVOR |
| IR_NY05 | NY AM | with | 6/150 | market | 976 | 100% | 89% | 31,155 | 2,530|0|30|0 | 2,560 | 8% | 4,724 | 23,871 | 5,955 | 4,044 | 19,827 | 11,355 | 6/10 = 0.60 | 500 ms | 403/16,585/4,842/2,042 | none needed | 0 | 0.05 (23,871 / -7,009 / 14,049) | SURVIVOR |
| IR_NY06 | NY AM | with | 4/150 | market | 889 | 100% | 94% | 29,535 | 2,885|0|20|0 | 2,905 | 10% | 4,303 | 22,327 | 4,297 | 8,925 | 13,402 | 5,477 | 10/11 = 0.91 | 300 ms | -640/3,599/5,069/14,299 | none needed | 0 | 0.05 (22,327 / -5,365 / 8,574) | SURVIVOR |
| IR_NY01 (= IR_NY02, IR_NY03, IR_NY04) | NY AM | with | 4/150 | stop-market +1pt | 482 | 91% | 96% | 24,305 | 1,185|0|15|0 | 1,200 | 5% | 2,333 | 20,772 | 3,325 | 9,517 | 11,255 | 4,572 | 10/11 = 0.91 | 1000 ms | -1,449/9,766/10,649/1,805 | none needed | 0 | 0.05 (20,772 / -487 / 10,290) | SURVIVOR |
| IR_NP06 | NY PM | with | 4/150 | stop-market +1pt | 1,126 | 88% | 92% | 27,545 | 2,345|0|95|0 | 2,440 | 9% | 5,450 | 19,655 | 4,433 | 3,782 | 15,873 | 5,919 | 9/10 = 0.90 | 1000 ms | 6/18,028/-1,755/3,376 | none needed | 0 | 0.05 (19,655 / -2,340 / 6,170) | SURVIVOR |
| IR_NP01 | NY PM | with | 6/150 | limit 1 pt pull-back | 393 | 86% | 92% | 20,465 | 0|0|40|0 | 40 | 0% | 1,902 | 18,523 | 8,043 | 1,114 | 17,409 | 7,140 | 7/7 = 1.00 | 1000 ms | 1,589/11,244/5,145/544 | none needed | 0 | 0.05 (18,523 / -2,385 / 8,968) | SURVIVOR |
| IR_NP03 (= IR_NP04) | NY PM | fade | 4/150 | stop-market +1pt | 437 | 87% | 95% | 18,040 | 1,045|0|40|0 | 1,085 | 6% | 2,115 | 14,840 | 3,289 | 5,707 | 9,133 | 4,165 | 9/11 = 0.82 | 1000 ms | -2,397/12,389/4,397/451 | none needed | 0 | 0.05 (14,840 / -2,582 / 7,118) | SURVIVOR |
| IR_NP08 | NY PM | fade | 4/150 | market | 697 | 100% | 93% | 17,715 | -290|0|55|0 | -235 | -1% | 3,373 | 14,577 | 8,688 | -1,180 | 15,756 | 3,837 | 7/7 = 1.00 | FAILS gates (best shown) | -645/11,344/377/3,501 | none needed | 0 | 0.05 (14,577 / -4,627 / 7,870) | fails folds or walk-forward |
| IR_NP10 | NY PM | fade | 8/150 | stop-limit +1pt, 2 ticks | 541 | 86% | 88% | 16,400 | 905|0|90|0 | 995 | 6% | 2,618 | 12,787 | 10,340 | -4,705 | 17,492 | 7,226 | 5/7 = 0.71 | FAILS gates (best shown) | -217/12,584/-822/1,241 | none needed | 0 | 0.05 (12,787 / -504 / 8,805) | fails folds or walk-forward |
| IR_NP02 | NY PM | with | 4/150 | market | 610 | 100% | 94% | 17,350 | 1,595|0|25|40 | 1,660 | 10% | 2,952 | 12,738 | 4,565 | 9,370 | 3,367 | 4,322 | 7/9 = 0.78 | 500 ms | -122/12,290/3,575/-3,004 | no entry when prints/s over the prior 5 s > 60 (stand aside in: very fast) | 3,004 | 0.05 (12,738 / -7,255 / 9,040) | SURVIVOR |
| IR_NP07 | NY PM | with | 4/150 | stop-limit +1pt, 2 ticks | 688 | 88% | 93% | 13,600 | 1,050|0|85|15 | 1,150 | 8% | 3,330 | 9,120 | 4,923 | -302 | 9,422 | 3,007 | 5/7 = 0.71 | FAILS gates (best shown) | 9/10,996/-1,717/-169 | no entry when prints/s over the prior 5 s > 25 (stand aside in: fast, very fast) | 1,885 | 0.05 (9,120 / -3,617 / 6,935) | fails folds or walk-forward |
| IR_NP05 | NY PM | fade | 4/150 | stop-market +1pt | 812 | 86% | 91% | 11,330 | 1,795|0|55|5 | 1,855 | 16% | 3,930 | 5,545 | 8,138 | 2,354 | 3,191 | 1,861 | 4/8 = 0.50 | FAILS gates (best shown) | 3,038/-6,477/7,523/1,461 | none needed | 0 | 0.10 (5,545 / -2,382 / 6,018) | fails folds or walk-forward |
| IR_NP09 | NY PM | fade | 4/150 | stop-market +1pt | 576 | 85% | 94% | 7,550 | 1,180|0|55|0 | 1,235 | 16% | 2,788 | 3,527 | 7,673 | 1,826 | 1,701 | 921 | 2/6 = 0.33 | FAILS gates (best shown) | -1,326/3,394/1,158/301 | none needed | 0 | 0.14 (3,527 / -4,474 / 6,156) | fails folds or walk-forward |

### By order type across all 40 books (unbiased: every book, every order type)

| delay ms | entry order | books passing | median net $/trade | share of books with net > 0 | mean fill rate |
|---|---|---|---|---|---|
| 0 | market | 22 of 40 | 15.77 | 85% | 100% |
| 0 | stop-market +1pt | 23 of 40 | 17.48 | 80% | 85% |
| 0 | limit at signal price | 14 of 40 | 8.12 | 68% | 95% |
| 0 | limit 1 pt pull-back | 16 of 40 | 10.84 | 68% | 82% |
| 0 | stop-limit +1pt, 2 ticks | 25 of 40 | 17.79 | 88% | 84% |
| 50 | market | 19 of 40 | 13.22 | 85% | 100% |
| 50 | stop-market +1pt | 22 of 40 | 17.39 | 82% | 85% |
| 50 | limit at signal price | 13 of 40 | 7.73 | 68% | 95% |
| 50 | limit 1 pt pull-back | 16 of 40 | 10.50 | 68% | 82% |
| 50 | stop-limit +1pt, 2 ticks | 23 of 40 | 16.59 | 85% | 84% |
| 150 | market | 21 of 40 | 13.24 | 82% | 100% |
| 150 | stop-market +1pt | 23 of 40 | 18.19 | 80% | 85% |
| 150 | limit at signal price | 13 of 40 | 4.38 | 68% | 94% |
| 150 | limit 1 pt pull-back | 16 of 40 | 10.38 | 68% | 82% |
| 150 | stop-limit +1pt, 2 ticks | 23 of 40 | 16.25 | 80% | 84% |
| 300 | market | 23 of 40 | 12.26 | 80% | 100% |
| 300 | stop-market +1pt | 24 of 40 | 15.99 | 82% | 85% |
| 300 | limit at signal price | 12 of 40 | 4.12 | 62% | 94% |
| 300 | limit 1 pt pull-back | 16 of 40 | 10.04 | 68% | 82% |
| 300 | stop-limit +1pt, 2 ticks | 23 of 40 | 14.44 | 80% | 84% |
| 500 | market | 18 of 40 | 10.92 | 88% | 100% |
| 500 | stop-market +1pt | 23 of 40 | 14.68 | 88% | 84% |
| 500 | limit at signal price | 12 of 40 | 1.37 | 55% | 93% |
| 500 | limit 1 pt pull-back | 12 of 40 | 6.40 | 65% | 81% |
| 500 | stop-limit +1pt, 2 ticks | 20 of 40 | 14.59 | 85% | 83% |
| 1000 | market | 17 of 40 | 11.38 | 82% | 100% |
| 1000 | stop-market +1pt | 21 of 40 | 15.51 | 82% | 84% |
| 1000 | limit at signal price | 9 of 40 | -1.86 | 48% | 92% |
| 1000 | limit 1 pt pull-back | 11 of 40 | 4.88 | 62% | 81% |
| 1000 | stop-limit +1pt, 2 ticks | 20 of 40 | 14.62 | 82% | 82% |

Full table: ir2/IR2_events_c1_full.csv.

## WAVE 2: THE IR3 BAR LIBRARY (every non-time bar family, 213 bar configs scored so far; L6M; same rule, same fill model, entries market / stop-market / limit 1/2-brick / stop-limit 2 ticks, delays 0 / 150 / 500 ms; brick geometry for stop and pull-back levels = median bar range of the config)

Per family: cells with >= 300 trades at 0 ms, how many pass the pilot rule, how many of those still pass at 500 ms; best book net after slippage and commission (1 lot, 6 months). The IR3 sessions differ from wave 1 (Asia 18-03 ET, London 03-08:30, NY AM 08:30-12), I use the tape session of the print only for exit horizon; bars reset on IR3 sessions.

| family | name | configs | cells >=300 tr | qualify at 0 ms | still qualify at 500 ms | best book |
|---|---|---|---|---|---|---|
| med | median renko | 8 | 846 | 38 | 26 | med_16 cont3 15/150 stpmkt net 59,881 |
| fpv | footprint volume | 6 | 567 | 36 | 32 | fpv_1600 cont3 15/150 mkt net 35,807 |
| tik | tick-count | 8 | 783 | 36 | 24 | tik_640 fade4 15/150 stpmkt net 50,037 |
| vol | volume | 8 | 783 | 36 | 32 | vol_1600 cont3 15/150 mkt net 35,807 |
| trb | tick run | 6 | 594 | 31 | 26 | trb_50 fade4 15/150 stplim2 net 82,357 |
| rkatr | ATR renko | 6 | 513 | 28 | 21 | rkatr_0p45 cont3 15/150 stpmkt net 78,254 |
| rng | range | 10 | 1062 | 27 | 21 | rng_30 fade4 15/150 mkt net 49,155 |
| unatr | ATR uni-renko | 6 | 549 | 27 | 14 | unatr_0p7 cont3 15/150 mkt net 80,410 |
| rk | renko classic | 10 | 1017 | 26 | 17 | rk_20 fade3 10/90 mkt net 63,906 |
| vrb | volume run | 6 | 594 | 22 | 22 | vrb_400 cont3 15/45 stpmkt net 50,866 |
| rngsr | session-range range | 6 | 594 | 20 | 14 | rngsr_0p1 fade3 15/150 stplim2 net 40,384 |
| dlt | delta | 6 | 495 | 19 | 14 | dlt_60 cont3 15/150 lim05 net 119,680 |
| vses | session volume clock | 6 | 342 | 18 | 12 | vses_30 cont3 15/150 mkt net 30,267 |
| dol | dollar | 8 | 810 | 16 | 16 | dol_250 fade4 10/150 stpmkt net 28,481 |
| cdr | cumulative-delta range | 5 | 405 | 15 | 9 | cdr_120 fade3 15/150 stpmkt net 61,386 |
| rksr | session-range renko | 6 | 549 | 15 | 13 | rksr_0p1 fade3 15/150 mkt net 56,042 |
| drb | dollar run | 6 | 594 | 12 | 12 | drb_400 fade3 15/150 stpmkt net 50,814 |
| flex | flex renko | 8 | 864 | 12 | 5 | flex_24 fade4 15/90 mkt net 26,538 |
| rngatr | ATR range | 6 | 585 | 12 | 5 | rngatr_0p7 fade4 10/150 mkt net 75,105 |
| uni | uni-renko | 8 | 846 | 11 | 9 | uni_8 fade4 15/150 stplim2 net 52,059 |
| mean | mean renko | 8 | 864 | 10 | 7 | mean_24 fade4 15/90 lim05 net 49,674 |
| rko50 | grid renko 0.5 offset | 6 | 648 | 8 | 7 | rko50_4 fade3 15/90 stplim2 net 52,191 |
| bav | bid/ask volume | 6 | 648 | 7 | 7 | bav_240 fade4 10/90 stpmkt net 26,645 |
| dib | dollar imbalance | 6 | 648 | 3 | 2 | dib_800 cont3 15/150 mkt net 82,821 |
| tib | tick imbalance | 6 | 648 | 3 | 2 | tib_800 fade4 15/150 stplim2 net 7,299 |
| vib | volume imbalance | 6 | 648 | 2 | 0 | vib_800 cont3 15/150 mkt net 77,087 |
| lb3 | line break | 6 | 648 | 1 | 0 | lb3_2 cont3 15/90 mkt net 77,622 |
| uni50 | uni grid renko 0.5 | 6 | 648 | 0 | 0 | - |

### Top 25 qualifiers across all IR3 families (>= 300 trades, net at 0 ms)

| bar | trigger | T/S | entry | trades | fill rate | win% | stops/100 | before slippage $ | slippage $ entry|target|managed|stop | slippage total $ | commission $ | NET after $ | max DD $ | months + | survives (of 0/150/500) | net at 150 | net at 500 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| dlt_60 | cont3 | 15/150 | lim05 | 5,595 | 53% | 80% | 2.6 | 149,040 | 0|0|2,075|205 | 2,280 | 27,080 | 119,680 | 35,760 | 5 | 500 ms | 107,515 | 101,727 |
| dlt_60 | cont3 | 10/150 | lim05 | 6,438 | 53% | 86% | 1.9 | 144,330 | 0|0|1,505|180 | 1,685 | 31,160 | 111,485 | 27,575 | 6 | 500 ms | 103,144 | 93,132 |
| dib_800 | cont3 | 15/150 | mkt | 7,316 | 100% | 78% | 2.2 | 108,350 | -13,545|0|3,360|305 | -9,880 | 35,409 | 82,821 | 26,672 | 5 | 0 ms ONLY | 45,419 | 5,748 |
| trb_50 | fade4 | 15/150 | stplim2 | 8,357 | 38% | 79% | 2.3 | 157,085 | 30,150|0|3,745|385 | 34,280 | 40,448 | 82,357 | 49,205 | 4 | 500 ms | 75,421 | 79,606 |
| unatr_0p7 | cont3 | 15/150 | mkt | 3,783 | 100% | 79% | 1.9 | 100,295 | -335|0|1,775|135 | 1,575 | 18,310 | 80,410 | 40,314 | 4 | 0 ms ONLY | 48,326 | 34,277 |
| rkatr_0p45 | cont3 | 15/150 | stpmkt | 2,087 | 35% | 84% | 3.3 | 95,660 | 6,615|0|590|100 | 7,305 | 10,101 | 78,254 | 15,738 | 4 | 500 ms | 76,643 | 69,186 |
| lb3_2 | cont3 | 15/90 | mkt | 14,448 | 100% | 77% | 7.1 | 206,585 | 50,615|0|5,710|2,710 | 59,035 | 69,928 | 77,622 | 40,863 | 4 | 0 ms ONLY | 42,068 | 76,883 |
| vib_800 | cont3 | 15/150 | mkt | 7,296 | 100% | 78% | 2.2 | 103,720 | -12,320|0|3,355|285 | -8,680 | 35,313 | 77,087 | 24,993 | 5 | 0 ms ONLY | 27,951 | -169 |
| rngatr_0p7 | fade4 | 10/150 | mkt | 3,876 | 100% | 86% | 1.5 | 79,640 | -15,395|0|1,105|65 | -14,225 | 18,760 | 75,105 | 18,115 | 5 | 500 ms | 43,301 | 38,154 |
| rkatr_1 | fade3 | 15/150 | mkt | 1,456 | 100% | 81% | 2.1 | 85,690 | 6,980|0|620|75 | 7,675 | 7,047 | 70,968 | 17,185 | 6 | 500 ms | 56,983 | 58,833 |
| rngatr_0p7 | fade4 | 15/150 | mkt | 3,559 | 100% | 79% | 2.1 | 75,000 | -14,030|0|1,650|110 | -12,270 | 17,226 | 70,044 | 26,674 | 6 | 500 ms | 60,677 | 69,205 |
| trb_400 | fade4 | 15/150 | lim05 | 2,805 | 46% | 83% | 3.2 | 81,140 | 0|0|780|195 | 975 | 13,576 | 66,589 | 16,844 | 5 | 500 ms | 62,072 | 60,711 |
| rk_20 | fade3 | 10/90 | mkt | 2,977 | 100% | 87% | 5.9 | 96,995 | 17,775|0|450|455 | 18,680 | 14,409 | 63,906 | 23,628 | 4 | 500 ms | 34,276 | 45,306 |
| rk_20 | fade3 | 15/90 | mkt | 2,959 | 100% | 81% | 8.2 | 97,070 | 17,815|0|710|660 | 19,185 | 14,322 | 63,563 | 28,580 | 5 | 500 ms | 50,493 | 58,552 |
| unatr_0p7 | fade4 | 15/150 | mkt | 2,224 | 100% | 80% | 2.4 | 85,945 | 11,270|0|970|115 | 12,355 | 10,764 | 62,826 | 16,076 | 5 | 500 ms | 38,530 | 46,260 |
| cdr_120 | fade3 | 15/150 | stpmkt | 1,633 | 19% | 85% | 3.9 | 76,610 | 6,900|0|305|115 | 7,320 | 7,904 | 61,386 | 14,020 | 4 | 500 ms | 61,316 | 61,326 |
| trb_800 | fade4 | 15/150 | lim05 | 1,220 | 34% | 87% | 3.9 | 66,885 | 0|0|210|95 | 305 | 5,905 | 60,675 | 18,785 | 5 | 500 ms | 60,410 | 58,880 |
| med_16 | cont3 | 15/150 | stpmkt | 1,444 | 28% | 87% | 4.2 | 72,575 | 5,210|0|285|210 | 5,705 | 6,989 | 59,881 | 22,933 | 5 | 500 ms | 58,706 | 53,930 |
| med_16 | cont3 | 10/150 | stplim2 | 1,506 | 28% | 92% | 3.0 | 67,270 | 3,305|0|150|145 | 3,600 | 7,289 | 56,381 | 22,122 | 5 | 150 ms | 55,081 | 44,029 |
| rksr_0p1 | fade3 | 15/150 | mkt | 2,135 | 100% | 80% | 2.2 | 81,180 | 13,680|0|885|240 | 14,805 | 10,333 | 56,042 | 14,863 | 5 | 500 ms | 41,775 | 57,271 |
| cdr_60 | cont3 | 15/150 | stpmkt | 4,626 | 27% | 81% | 2.7 | 92,520 | 12,265|0|1,530|325 | 14,120 | 22,390 | 56,010 | 48,083 | 5 | 500 ms | 45,829 | 38,405 |
| rksr_0p1 | fade3 | 15/90 | mkt | 2,173 | 100% | 79% | 6.7 | 79,680 | 14,370|0|665|415 | 15,450 | 10,517 | 53,713 | 17,874 | 5 | 500 ms | 52,636 | 61,722 |
| rko50_4 | fade3 | 15/90 | stplim2 | 11,478 | 56% | 78% | 7.8 | 158,200 | 44,330|0|3,670|2,455 | 50,455 | 55,554 | 52,191 | 50,234 | 5 | 0 ms ONLY | 62,947 | 59,778 |
| uni_8 | fade4 | 15/150 | stplim2 | 4,616 | 44% | 82% | 3.0 | 92,040 | 15,760|0|1,535|345 | 17,640 | 22,341 | 52,059 | 24,515 | 5 | 500 ms | 53,332 | 52,468 |
| vrb_400 | cont3 | 15/45 | stpmkt | 2,976 | 21% | 76% | 21.8 | 74,265 | 6,780|0|105|2,110 | 8,995 | 14,404 | 50,866 | 14,879 | 4 | 500 ms | 51,436 | 48,306 |

Full cell table: ir2/IR2_cells3.csv. Cells scored: 69,012.

## WHAT THE BUILD'S EXECUTION NEEDS (plain words, for the relay)

Fast-bar qualifiers of this pass (bars of 2-8 points, or volume bars), with the order type and reaction time each one needs. Net is the 6-month income after slippage and commission at 0 ms, 1 lot.

| bar | trigger | target/stop pt | order type | net $ | survives up to | what the execution must do | fill rate |
|---|---|---|---|---|---|---|---|
| ur_8 | fade4 | 15/150 | STOP-LIMIT offset 0 | 69,422 | 1000 ms | insensitive up to 1,000 ms | 41% |
| mr_2 | fade4 | 15/150 | STOP-LIMIT offset 4 ticks (pre-staged) | 65,216 | 500 ms | order in the book within 500 ms of the completing print | 57% |
| rg_3 | fade3 | 15/90 | STOP-MARKET resting at the next-brick level (pre-staged) | 57,062 | 0 ms ONLY | order must be in the book at the instant the bar completes (pre-staged); no reaction time available | 43% |
| ur_6 | cont3 | 10/150 | STOP-MARKET resting at the next-brick level (pre-staged) | 56,665 | 150 ms | order in the book within 150 ms of the completing print | 52% |
| vol_500 | fade4 | 15/90 | LIMIT pull-back 1/2 brick | 56,473 | 1000 ms | insensitive up to 1,000 ms | 52% |
| ur_5 | cont3 | 15/150 | MARKET at the bar close | 36,333 | 0 ms ONLY | order must be in the book at the instant the bar completes (pre-staged); no reaction time available | 100% |
| ur_6 | fade4 | 15/150 | STOP-LIMIT offset 2 ticks (pre-staged) | 28,978 | 500 ms | order in the book within 500 ms of the completing print | 48% |
| rg_8 | fade3 | 15/150 | STOP-MARKET resting at the next-brick level (pre-staged) | 26,505 | 1000 ms | insensitive up to 1,000 ms | 31% |
| vol_500 | cont3 | 10/90 | STOP-LIMIT offset 2 ticks (pre-staged) | 24,337 | 150 ms | order in the book within 150 ms of the completing print | 26% |
| vol_1000 | fade3 | 10/150 | STOP-MARKET resting at the next-brick level (pre-staged) | 22,429 | 1000 ms | insensitive up to 1,000 ms | 17% |
| vol_1000 | fade3 | 15/150 | STOP-MARKET resting at the next-brick level (pre-staged) | 21,697 | 1000 ms | insensitive up to 1,000 ms | 16% |
| vol_2000 | fade3 | 15/150 | STOP-LIMIT offset 0 | 20,219 | 1000 ms | insensitive up to 1,000 ms | 9% |
| vol_500 | fade3 | 6/150 | LIMIT pull-back 1/2 brick | 19,514 | 500 ms | order in the book within 500 ms of the completing print | 50% |
| vol_1000 | fade4 | 10/90 | STOP-MARKET resting at the next-brick level (pre-staged) | 15,377 | 1000 ms | insensitive up to 1,000 ms | 18% |

- SLOW bars (renko 15-30 pt, range 20-30 pt, medium renko 20-30 pt): any order type works, a market order within 1 second of the bar close is as good as a pre-staged one; ordinary on-bar-close processing in NT8 is enough. These carry most of the qualifiers and nearly all the books that survive the full 1,000 ms ladder.
- FAST bars: the only qualifiers use STOP or STOP-LIMIT entries resting at the next-brick level. The level is known as soon as the previous brick closes, so the order should be PRE-STAGED (placed before the signal brick completes, as a resting stop with its limit offset 2-4 ticks) with the target and stop attached as an OCO that activates on the fill; on-tick processing is needed only to move that resting order when the previous brick completes. A book marked "0 ms ONLY" cannot be traded with a reaction time at all: it exists only as a resting order that is already in the exchange book when the brick completes.
- A delay of 150-500 ms after the completing print cuts the fast-bar books above by the amounts in the order-type table; the speed-bucket table says in which market-speed bucket they stop and the stand-aside rule (no entry when bricks per minute reaches K) gives the price of standing aside.
- MaxAlgo's stop-limit: a stop-limit with offset 0 fills only if price comes back to the trigger after running through it; across the candidate books that is about 15% of signals and the income is lower than with an offset of 2-4 ticks, which fills more and pays $3-5 per trade of slippage. The misses of a stop entry are on average LOSING signals (the trigger acts as a confirmation filter), unlike limit entries whose misses are winners. See "Best order type per book" for the book-by-book answer, including what the stop-limit costs or saves against the best type.

## DATA USED AND WHAT THE TAPE CAN AND CANNOT SUPPORT

- NQ PRINTS: Databento GLBX.MDP3 trades (ts_event / ts_recv in ns, price, size, aggressor side), every contract, 2023-02-01 .. 2026-10-30, on box 1 (data/databento/NQ/trades). Used: front-contract outright prints per day, 2026-05-01 .. 2026-10-30, sessions from the ET clock (Asia 18:00-02:00, London 02:00-08:30, NY AM 09:30-12:00, NY PM 12:00-16:00; 08:30-09:30 and 16:00-18:00 dropped in this pass).
- MBO (order by order, L3): 2026-05-01 .. 2026-10-30 daily files plus 2023-04 .. 2026-04 yearly files, box 1 only (247 GB). Queue position can be claimed only for the months actually replayed: 12 sampled days, 2026-05 .. 2026-10 (L3 section). Nothing is claimed for 2023-04 .. 2026-04: MBO is held but was not replayed in this pass.
- 10-level book tables (liq10_ / nq10_): not used.
- Delays: measured from the print that completes the signal bar (its exchange timestamp); there is no model of our own network latency beyond the delay ladder itself.
- Fill model: MARKET = the first print at or after arrival, priced at the ask (buyer) or bid (seller) estimated from the aggressor side of that print and a one-tick spread; STOP-MARKET = first print through the trigger, same pricing; LIMIT / TARGET = fills only when price trades THROUGH by one tick (measured basis; the touch rule is shown as a label in the L3 section); queue position from L3 only in the L3 section. 1 lot, so no size impact; at 2 lots income and slippage scale linearly here: that is an assumption this tape cannot test (depth at the touch would have to be walked per fill).
- Protective orders (target + stop) arrive one delay after the entry fill; a stop fills at the first print through it (gap risk included); a time exit at 30 minutes (hard) leaves at market one delay after the decision; unfilled entries are cancelled after 60 s or 3 further bars. One position at a time per cell.
- The signal set of this pass is generic (fade after 3 or 4 same-direction bars, continuation after 3), NOT the books' own triggers: the books' own triggers are scored from the W-PLAN-AS manifest (section above when present).
- Qualifier rule is the pilot rule only: no walk-forward persistence gate, no date-shift luck test; see the placebo table. The bars are our own prints-built bars (renko classic / median / uni, range, volume); the IR3 library bars are scored in the wave-2 section when present.

## FILES
code/ir2/IR2_loadtape.py, IR2_core.py, IR2_run.py, IR2_run_ideal.py, IR2_run_ir3.py, IR2_run_placebo.py, IR2_events.py, IR2_l3.py, IR2_l3run.py, IR2_l3report.py, IR2_info.py, IR2_summary.py, IR2_page.py, IR2_assemble.py; results ir2/IR2_cells.csv (52,164 cells x 6 delays), ir2/IR2_groups.parquet (session x speed x bricks/min per cell), ir2/IR2_l3_pilot.csv, ir2/IR2_info.csv.
