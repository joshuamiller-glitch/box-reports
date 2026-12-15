EDITED IN PLACE AFTER SENDING (sha 157190321b56... -> 4c5392b3397d... when the FIT-DERIVED BOOK CUTS section was appended): the current text is v2 (LONDON_ASIA_LIVE_SCOPE_EXLON_v2.md, same content as this file now; cite v2).

# LONDON_ASIA_LIVE_SCOPE_EXLON_v1 (EX-LON, answers to relay note 0625Z via the lead; descriptive; no pack change)
## Answers first
(1) By book: the tables below. London PAY without LO-BOND: line 0.65 = 262 fires, 17.0 per 100 trades of the other two books, right 80.2 % pooled, 79.4 % in the last six months (34 fires); line 0.70 = 211 fires, 13.7 per 100, right 86.7 % pooled, 85.7 % last six months (28 fires). With LO-BOND the cells are 80.5 / 81.0 and 87.0 / 86.7 percent, so dropping LO-BOND removes 57 % of the 0.65 fires; pooled the cell stays at about 80 %, but the six-month number slips just under 0.80 on 34 fires. ASIA: AS-PNF is the WEAK book of Asia PAY 0.75: 307 fires, right 73.9 % pooled and 67.7 % last six months (65 fires); without AS-PNF the cell is 418 fires, 84.9 % pooled and 87.5 % last six months (56 fires). Asia PROTECT_ALT 0.90 is fine in AS-PNF (82.6 % pooled, 83.3 % last six months, 48 fires).
(2) SCOPE, plainly: the pack was trained and tested on the BARE replay of each trade: every decision second from the fill print to the replay exit (stop or Target), with NO fixed half sale in the replay (N10_half_done = 0 and lots share 1 on every row; the stop stays the original stop, stop_now_R = -1). So the rows are bare states only, and they include seconds that live come AFTER the fixed half sale (the replay has no half sale at all). The tested scope is therefore: every second of a trade in which nothing has been sold and the stop has not moved. After the live fixed half sale the trade is outside everything the pack saw (lots 0.5, N10 = 1, stop possibly moved): the ladder must be SILENT from then on. The packs carry no rule for that: it is the strategy side (as the relay already reads it). I could NOT split the fires into before / after the live half sale: the half-sale second is empty for every trade in the replay metadata (it is a bare replay), so the tables below are all bare-replay fires; how many of them fall after the live half sale is NOT known from my data (only the 7 parity trades carry the live half-sale second, in trades.csv column half_sale_second_from_fill).
(3) Is the relay's description of the live inputs the same as the recipe pages: YES. 35 grid inputs with the v1b recipes + stop_dist_stops = opR - stop_now_R (= 1 + opR on a bare trade; proxy difference to the training value: mean absolute 0.0064 London with 0.63 % of rows above 0.05, 0.0124 Asia with 4.6 % above 0.05), openR, bestR, progress, lots_open_share, stop_now_R = -1; N10 = 0, N11 = 1; AS-PNF with target = stop (opT = opR, pkT = pkR, gbT = N1_pbR, T_over_R = 1); F1..F6 NaN when a bar is missing. The one condition: the ladder asked only while the trade is bare (nothing sold, stop original). LO-BOND not asked live is consistent with the recipe: LO-BOND with no target is trained with NaN target inputs, so the pack could answer for it; if the strategy does not ask it, those 342 (0.65) / 283 (0.70) fires are simply not taken (cells without LO-BOND above). Parity folders for W-OPS to package: Asia EVERY_SECOND_PARITY_EXLON_PACK_AS_v2 (not v1), London EVERY_SECOND_PARITY_EXLON_PACK_LO_v1.

## Tables (fires = first 60-second run per trade in the out-of-fold replay; per 100 trades of that book; right = per-trade right as on the pack page; last six months = nights from 2026-07-01). Trade counts are the replay metadata counts (London 2,856, Asia 7,147; the pack page per-100 numbers use 2,848 / 7,115 trades with decision rows, a 0.3 % difference).

### LONDON PAY 0.65
| book | trades | fires | per 100 trades | right, pooled | fires, last six months | per 100, last six months | right, last six months |
|---|---|---|---|---|---|---|---|
| LO-BOND | 1311 | 342 | 26.1 | 80.7 % | 66 | 24.7 | 81.8 % |
| LO-CRUDE | 796 | 136 | 17.1 | 86.0 % | 18 | 10.9 | 88.9 % |
| kolnb09 | 749 | 126 | 16.8 | 73.8 % | 16 | 10.8 | 68.8 % |
| ALL BOOKS | 2856 | 604 | 21.1 | 80.5 % | 100 | 17.2 | 81.0 % |
| ALL EXCEPT LO-BOND | 1545 | 262 | 17.0 | 80.2 % | 34 | 10.9 | 79.4 % |

### LONDON PAY 0.7
| book | trades | fires | per 100 trades | right, pooled | fires, last six months | per 100, last six months | right, last six months |
|---|---|---|---|---|---|---|---|
| LO-BOND | 1311 | 283 | 21.6 | 87.3 % | 55 | 20.6 | 87.3 % |
| LO-CRUDE | 796 | 116 | 14.6 | 87.9 % | 16 | 9.7 | 87.5 % |
| kolnb09 | 749 | 95 | 12.7 | 85.3 % | 12 | 8.1 | 83.3 % |
| ALL BOOKS | 2856 | 494 | 17.3 | 87.0 % | 83 | 14.3 | 86.7 % |
| ALL EXCEPT LO-BOND | 1545 | 211 | 13.7 | 86.7 % | 28 | 8.9 | 85.7 % |

### ASIA PAY 0.75
| book | trades | fires | per 100 trades | right, pooled | fires, last six months | per 100, last six months | right, last six months |
|---|---|---|---|---|---|---|---|
| AS-FADE | 2184 | 38 | 1.7 | 81.6 % | 3 | 0.4 | 66.7 % |
| AS-PNF | 1072 | 307 | 28.6 | 73.9 % | 65 | 26.5 | 67.7 % |
| AS-RSI | 502 | 27 | 5.4 | 96.3 % | 2 | 1.5 | 100.0 % |
| KO-FADE | 371 | 41 | 11.1 | 92.7 % | 9 | 10.1 | 100.0 % |
| KO-FIB | 1265 | 231 | 18.3 | 80.5 % | 35 | 11.5 | 82.9 % |
| KO-RVWB | 1356 | 76 | 5.6 | 92.1 % | 6 | 1.7 | 100.0 % |
| KO-V3B16 | 397 | 5 | 1.3 | 80.0 % | 1 | 1.5 | 100.0 % |
| ALL BOOKS | 7147 | 725 | 10.1 | 80.3 % | 121 | 6.4 | 76.9 % |
| ALL EXCEPT AS-PNF | 6075 | 418 | 6.9 | 84.9 % | 56 | 3.4 | 87.5 % |

### ASIA PROTECT 0.9
| book | trades | fires | per 100 trades | right, pooled | fires, last six months | per 100, last six months | right, last six months |
|---|---|---|---|---|---|---|---|
| AS-FADE | 2184 | 7 | 0.3 | 85.7 % | 0 | 0.0 | - |
| AS-PNF | 1072 | 167 | 15.6 | 82.6 % | 48 | 19.6 | 83.3 % |
| AS-RSI | 502 | 2 | 0.4 | 100.0 % | 0 | 0.0 | - |
| KO-FADE | 371 | 12 | 3.2 | 91.7 % | 3 | 3.4 | 100.0 % |
| KO-FIB | 1265 | 156 | 12.3 | 85.3 % | 32 | 10.5 | 84.4 % |
| KO-RVWB | 1356 | 5 | 0.4 | 100.0 % | 1 | 0.3 | 100.0 % |
| KO-V3B16 | 397 | 0 | 0.0 | - | 0 | 0.0 | - |
| ALL BOOKS | 7147 | 349 | 4.9 | 84.5 % | 84 | 4.5 | 84.5 % |
| ALL EXCEPT AS-PNF | 6075 | 182 | 3.0 | 86.3 % | 36 | 2.2 | 86.1 % |

Descriptive; the lines are the pack lines (no new line, no tuning, no pack change). Book-level reading is post hoc: a per-book rule would have to be chosen on training folds and read on held-out folds before it could be used (Josh rule). Code: serverC /mnt/l2/l2vast/_work_exlon/scope_by_book.py; data SCOPE_BY_BOOK.json.

## FIT-DERIVED BOOK CUTS (added on the lead order; same method as EX-NYPM NY_CUTS_OUT_OF_TIME_EXNYPM_v1.md; information for the relay rule "book-level rules chosen on training folds, read on held-out"; NO pack change, no new line search)
Method. Cells: Asia PAY 0.75, London PAY 0.65 and 0.70 (right = pay_right; same fires as above). Two splits by night order: A = fit on the first 60 % of fires, test on the last 40 %; B (reverse) = fit on the last 60 %, test on the first 40 %. On the FIT fires only, books with at least 15 fit fires are ranked by right share; the rule = exclude every book whose FIT right share is below 0.65. The exclusion is then applied to the TEST window: fires, right share, Wilson 80 % band, and 1,000 random same-size subsets of the test fires (p(<=) = share of random subsets at or below the observed share). Verdict wording fixed before the numbers: "selection holds out of time" if the fit picks a set whose test share is below the kept books and the random p(<=) is below 0.10; otherwise "list not stable"; a fit that picks nothing is stated as such.
### Fit rankings (fit fires only; book: fit fires, right share)
- ASIA PAY 0.75, fit first 60% -> test last 40% (fit 2024-07-02..2026-02-12; test 2026-02-13..2026-12-01): AS-PNF: 164, 76.8 %; KO-FIB: 143, 80.4 %; AS-FADE: 31, 80.6 %; KO-RVWB: 55, 92.7 %; KO-FADE: 21, 95.2 %; AS-RSI: 19, 100.0 %. Books below 0.65: NONE.
- ASIA PAY 0.75, reverse: fit last 60% -> test first 40% (fit 2025-07-07..2026-12-01; test 2024-07-02..2025-07-02): AS-PNF: 195, 72.8 %; KO-FIB: 135, 80.7 %; AS-FADE: 16, 87.5 %; KO-FADE: 29, 89.7 %; KO-RVWB: 40, 92.5 %; AS-RSI: 17, 94.1 %. Books below 0.65: NONE.
- LONDON PAY 0.65, fit first 60% -> test last 40% (fit 2024-07-01..2025-12-30; test 2025-12-30..2026-12-04): kolnb09: 77, 71.4 %; LO-BOND: 190, 80.5 %; LO-CRUDE: 95, 84.2 %. Books below 0.65: NONE.
- LONDON PAY 0.65, reverse: fit last 60% -> test first 40% (fit 2025-06-19..2026-12-04; test 2024-07-01..2025-06-16): kolnb09: 76, 77.6 %; LO-BOND: 211, 82.0 %; LO-CRUDE: 75, 86.7 %. Books below 0.65: NONE.
- LONDON PAY 0.7, fit first 60% -> test last 40% (fit 2024-07-01..2025-12-18; test 2025-12-19..2026-12-04): kolnb09: 59, 83.1 %; LO-CRUDE: 80, 86.2 %; LO-BOND: 157, 87.3 %. Books below 0.65: NONE.
- LONDON PAY 0.7, reverse: fit last 60% -> test first 40% (fit 2025-06-13..2026-12-04; test 2024-07-01..2025-06-10): LO-CRUDE: 64, 87.5 %; LO-BOND: 176, 88.6 %; kolnb09: 56, 89.3 %. Books below 0.65: NONE.

### Result of the rule as written (below 0.65 on fit fires): the rule selects NOTHING in all six fits (three cells x two splits). No book is below 0.65 in any fit window, so there is no exclusion to apply to the test window; the question "is the fit-derived exclusion {AS-PNF}" has the answer NO for the rule as written (empty set). Verdict for the rule: no selection possible at the 0.65 threshold; it neither holds nor fails out of time.

### Descriptive follow-up (NOT the rule; the lowest-ranked fit book taken as the would-be cut, to show whether the ordering is stable)
| cell | split | lowest-ranked book in the FIT | its fit right share (fires) | TEST fires | TEST right share | 80 % band | p(random <=) | other books in TEST: fires / right share / band |
|---|---|---|---|---|---|---|---|---|
| ASIA PAY 0.75 | fit first 60% -> test last 40% | AS-PNF | 76.8 % (164) | 143 | 70.6 % | 65.5 % to 75.3 % | 0.004 | 147 / 84.4 % / 80.1 % to 87.8 % |
| ASIA PAY 0.75 | reverse: fit last 60% -> test first 40% | AS-PNF | 72.8 % (195) | 112 | 75.9 % | 70.4 % to 80.7 % | 0.049 | 178 / 84.3 % / 80.5 % to 87.5 % |
| LONDON PAY 0.65 | fit first 60% -> test last 40% | kolnb09 | 71.4 % (77) | 49 | 77.6 % | 69.1 % to 84.2 % | 0.236 | 193 / 82.9 % / 79.2 % to 86.1 % |
| LONDON PAY 0.65 | reverse: fit last 60% -> test first 40% | kolnb09 | 77.6 % (76) | 50 | 68.0 % | 59.1 % to 75.8 % | 0.041 | 192 / 80.7 % / 76.8 % to 84.1 % |
| LONDON PAY 0.7 | fit first 60% -> test last 40% | kolnb09 | 83.1 % (59) | 36 | 88.9 % | 80.4 % to 94.0 % | 0.605 | 162 / 88.3 % / 84.6 % to 91.1 % |
| LONDON PAY 0.7 | reverse: fit last 60% -> test first 40% | LO-CRUDE | 87.5 % (64) | 52 | 88.5 % | 81.6 % to 93.0 % | 0.863 | 146 / 83.6 % / 79.3 % to 87.1 % |

### Reading, per cell
- ASIA PAY 0.75: AS-PNF is the lowest-ranked book in BOTH fits (76.8 % and 72.8 %), so the ORDERING is stable and equals {AS-PNF}; but it is above 0.65 in the fit, so the 0.65 rule does not pick it. As the would-be cut it holds out of time in both tests: AS-PNF 70.6 % (143 fires, p 0.004) and 75.9 % (112 fires, p 0.049) against 84.4 % and 84.3 % for the other books (bands 80.1 to 87.8 and 80.5 to 87.5 percent). Reading: "selection holds out of time" for AS-PNF as the lowest-ranked book; a threshold that picks it (about 0.77 or 0.73 or higher on the fit) would be a different rule from 0.65 and would have to be fixed by the relay before the test is read.
- LONDON PAY 0.65: the fit does NOT pick LO-BOND as weak or as strong: LO-BOND is the middle book in both fits (80.5 % and 82.0 %, 190 and 211 fit fires); the lowest-ranked is kolnb09 in both (71.4 %, 77.6 %). As the would-be cut kolnb09 gives 77.6 % (p 0.236) and 68.0 % (p 0.041) in the tests: mixed, "list not stable" as to strength. Dropping LO-BOND is not supported by the fit ordering.
- LONDON PAY 0.70: the fit does NOT pick LO-BOND as weak: it is the best book in fit A (87.3 %) and in the middle in fit B (88.6 % against 87.5 % and 89.3 %). The lowest-ranked book differs between the fits (kolnb09, then LO-CRUDE) and both are fine in the test (88.9 % and 88.5 %, p 0.605 and 0.863): "list not stable", and no weak book exists at this line.
Descriptive; every number comes from the same fires as the cells above (whole-history lines). Code serverC /mnt/l2/l2vast/_work_exlon/fitcut.py; data FITCUT.json, FITCUT_LOWEST.json.
