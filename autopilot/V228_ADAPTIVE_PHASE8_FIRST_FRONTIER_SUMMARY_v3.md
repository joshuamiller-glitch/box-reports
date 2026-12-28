omitted: 12 of the 33 ON books without a per-signal ledger; benchmark B incomplete (no model components, no checklist); off-book voters kolnb07 / kolnh07 / kolnb04 missing

**BANNER: figures depend on the F1 grid; see correction note 1 (V228_PORT_PHASE8_CORRECTION_NOTE_1_v1.md, 849aa079...). The first-frontier statement "no family beats uniform sizing except F7 at 3,000" holds against the dense ten-fraction F1 only; section 10 restates every family against both the registered five-fraction F1 and the dense F1. Version 3 of the summary (v2 9a0c038a... and v1 91f54585... unchanged).**

# PHASE 8, FIRST FRONTIER: CAPITAL ALLOCATION AND INCOME FRONTIER (version 1; points and contracts only; WEAK; ESTIMATE; research only; not audited)
Pre-registration 368d2fed7cffa8437cd26ed218fd1fa1a5caa3da57109696e17ec993a5588293 and amendment (F5b) 467884cee51a3e69cad601dce22cf984f3a60844ae7b3810bbefed40b3096e1f, both hashed before any result. Benchmark D8BENCH_v2 per-trade dataset (exit style E4, entry one second later); four chronological folds; the parameter is chosen on the training window and judged on the next six-month test window; tables pool the four test windows (2024-10-01 to 2026-10-16, about 12,700 entries). The chain day controls are not re-run for the families (stated difference). Intraday drawdown is not available for these rows (daily closing equity only).

## 1. Out-of-sample frontier: test net (points x contracts), by budget B = largest closing drawdown allowed on the training window
| family | B=3000 | B=4000 | B=5000 | B=6000 | B=8000 |
|---|---|---|---|---|---|
| F1 fixed fractional | 88,336 | 118,214 | 153,101 | 165,838 | 208,490 |
| F2 equal initial risk | 70,711 | 83,393 | 83,393 | 92,313 | 92,313 |
| F3 equal downside contribution | 84,140 | 103,621 | 122,476 | 132,135 | 166,019 |
| F4 expected-shortfall weights | 83,936 | 102,520 | 115,911 | 135,108 | 160,854 |
| F5a portfolio-result volatility targeting | 73,553 | 75,331 | 78,866 | 82,969 | 82,969 |
| F5b market range-forecast targeting | 88,814 | 103,736 | 114,373 | 121,215 | 140,945 |
| F6 drawdown-constrained uniform scale (fine grid) | 93,411 | 118,153 | 152,745 | 169,167 | 218,181 |
| F7 session multipliers | 111,490 | 138,082 | 160,399 | 178,557 | 199,062 |
| F8a dynamic budget rule a (half size after a bad day) | 93,266 | 126,607 | 150,533 | 165,427 | 198,898 |
| F8b dynamic budget rule b (half size in drawdown) | n/a | 120,445 | 138,045 | 145,877 | 199,518 |
| F9a minimum downside-variance weights | 81,771 | 103,560 | 117,751 | 140,683 | 152,306 |
| F9b shrunk-mean weights | n/a | n/a | n/a | 141,845 | 171,736 |
## 2. Closing drawdown actually realised in the test windows (the budget is NOT respected out of sample: training windows are shorter and calmer)
| family | B=3000 | B=4000 | B=5000 | B=6000 | B=8000 |
|---|---|---|---|---|---|
| F1 fixed fractional | 4,127 | 4,699 | 7,275 | 7,275 | 8,083 |
| F2 equal initial risk | 3,897 | 5,403 | 5,403 | 5,403 | 5,403 |
| F3 equal downside contribution | 3,690 | 5,126 | 6,682 | 6,682 | 8,264 |
| F4 expected-shortfall weights | 3,520 | 4,682 | 5,760 | 6,365 | 7,667 |
| F5a portfolio-result volatility targeting | 2,640 | 2,959 | 2,959 | 2,959 | 2,959 |
| F5b market range-forecast targeting | 5,797 | 7,281 | 8,266 | 8,266 | 8,266 |
| F6 drawdown-constrained uniform scale (fine grid) | 4,127 | 4,210 | 7,212 | 7,212 | 8,083 |
| F7 session multipliers | 4,612 | 4,720 | 5,510 | 6,400 | 8,776 |
| F8a dynamic budget rule a (half size after a bad day) | 4,238 | 4,238 | 5,159 | 6,851 | 6,851 |
| F8b dynamic budget rule b (half size in drawdown) | n/a | 4,970 | 5,372 | 6,168 | 7,815 |
| F9a minimum downside-variance weights | 3,364 | 5,141 | 6,062 | 8,128 | 8,305 |
| F9b shrunk-mean weights | n/a | n/a | n/a | 7,382 | 10,561 |
## 3. Worst week in the test windows
| family | B=3000 | B=4000 | B=5000 | B=6000 | B=8000 |
|---|---|---|---|---|---|
| F1 fixed fractional | -2,607 | -2,911 | -4,155 | -4,385 | -5,788 |
| F2 equal initial risk | -2,945 | -3,998 | -3,998 | -3,998 | -3,998 |
| F3 equal downside contribution | -2,803 | -4,141 | -4,469 | -5,131 | -6,411 |
| F4 expected-shortfall weights | -2,635 | -3,786 | -4,465 | -4,953 | -5,632 |
| F5a portfolio-result volatility targeting | -1,940 | -2,321 | -2,321 | -2,321 | -2,321 |
| F5b market range-forecast targeting | -2,111 | -2,803 | -3,153 | -3,153 | -3,691 |
| F6 drawdown-constrained uniform scale (fine grid) | -2,607 | -3,214 | -4,173 | -4,385 | -6,017 |
| F7 session multipliers | -3,256 | -3,825 | -4,736 | -5,359 | -7,096 |
| F8a dynamic budget rule a (half size after a bad day) | -2,461 | -2,723 | -3,459 | -3,459 | -4,273 |
| F8b dynamic budget rule b (half size in drawdown) | n/a | -2,607 | -2,662 | -3,459 | -4,273 |
| F9a minimum downside-variance weights | -2,706 | -4,133 | -4,862 | -5,603 | -6,517 |
| F9b shrunk-mean weights | n/a | n/a | n/a | -6,213 | -9,077 |
## 4. Mean contracts per trade
| family | B=3000 | B=4000 | B=5000 | B=6000 | B=8000 |
|---|---|---|---|---|---|
| F1 fixed fractional | 1.61 | 2.09 | 2.83 | 3.05 | 3.87 |
| F2 equal initial risk | 1.32 | 1.60 | 1.60 | 1.74 | 1.74 |
| F3 equal downside contribution | 1.44 | 1.79 | 2.20 | 2.38 | 2.95 |
| F4 expected-shortfall weights | 1.42 | 1.82 | 2.06 | 2.49 | 2.94 |
| F5a portfolio-result volatility targeting | 1.24 | 1.32 | 1.37 | 1.42 | 1.42 |
| F5b market range-forecast targeting | 1.62 | 1.90 | 2.21 | 2.33 | 2.68 |
| F6 drawdown-constrained uniform scale (fine grid) | 1.68 | 2.10 | 2.82 | 3.16 | 3.99 |
| F7 session multipliers | 2.04 | 2.46 | 2.76 | 3.19 | 3.63 |
| F8a dynamic budget rule a (half size after a bad day) | 1.69 | 2.25 | 2.80 | 3.07 | 3.71 |
| F8b dynamic budget rule b (half size in drawdown) | n/a | 2.28 | 2.56 | 2.66 | 3.78 |
| F9a minimum downside-variance weights | 1.36 | 1.83 | 2.07 | 2.55 | 2.82 |
| F9b shrunk-mean weights | n/a | n/a | n/a | 2.51 | 3.12 |
Rows with fewer than four feasible folds (budget 2,000 everywhere; budget 3,000 for F9b and F8b; budgets 4,000 and 5,000 for F9b) are in the CSV with folds_feasible shown and are not comparable.

## 5. Does any family beat uniform sizing at the same budget? (net difference, 95 percent interval, minimum detectable difference at 80 percent power, test windows with higher net)
| family | B | net difference | 95% low | 95% high | MDE 80% | drawdown difference | windows higher (of 4) |
|---|---|---|---|---|---|---|---|
| F1 fixed fractional | 3000 | 0 | 0 | 0 | 0 | 0 | 0 |
| F1 fixed fractional | 4000 | 0 | 0 | 0 | 0 | 0 | 0 |
| F1 fixed fractional | 5000 | 0 | 0 | 0 | 0 | 0 | 0 |
| F1 fixed fractional | 6000 | 0 | 0 | 0 | 0 | 0 | 0 |
| F2 equal initial risk | 3000 | -17,625 | -27,067 | -10,729 | 11,232 | -230 | 0 |
| F2 equal initial risk | 4000 | -34,821 | -52,012 | -19,634 | 22,521 | 704 | 0 |
| F2 equal initial risk | 5000 | -69,708 | -95,999 | -48,574 | 33,517 | -1,872 | 0 |
| F2 equal initial risk | 6000 | -73,526 | -100,590 | -51,304 | 35,023 | -1,872 | 0 |
| F3 equal downside contribution | 3000 | -4,196 | -17,275 | 5,648 | 16,050 | -436 | 3 |
| F3 equal downside contribution | 4000 | -14,593 | -32,946 | 343 | 23,599 | 427 | 1 |
| F3 equal downside contribution | 5000 | -30,625 | -59,388 | -7,168 | 36,874 | -594 | 1 |
| F3 equal downside contribution | 6000 | -33,703 | -61,075 | -10,034 | 37,470 | -594 | 1 |
| F4 expected-shortfall weights | 3000 | -4,400 | -17,641 | 5,630 | 16,498 | -607 | 3 |
| F4 expected-shortfall weights | 4000 | -15,694 | -34,599 | -539 | 23,912 | -18 | 1 |
| F4 expected-shortfall weights | 5000 | -37,190 | -66,099 | -15,572 | 35,729 | -1,515 | 0 |
| F4 expected-shortfall weights | 6000 | -30,731 | -60,155 | -6,071 | 37,904 | -911 | 1 |
| F5a portfolio-result volatility targeting | 3000 | -14,783 | -25,860 | -6,169 | 14,433 | -1,486 | 1 |
| F5a portfolio-result volatility targeting | 4000 | -42,883 | -60,827 | -28,915 | 23,684 | -1,740 | 0 |
| F5a portfolio-result volatility targeting | 5000 | -74,235 | -101,791 | -52,171 | 36,666 | -4,316 | 0 |
| F5a portfolio-result volatility targeting | 6000 | -82,870 | -110,796 | -60,259 | 37,642 | -4,316 | 0 |
| F5b market range-forecast targeting | 3000 | 478 | -10,230 | 11,119 | 15,719 | 1,670 | 1 |
| F5b market range-forecast targeting | 4000 | -14,478 | -29,295 | -2,516 | 18,663 | 2,582 | 1 |
| F5b market range-forecast targeting | 5000 | -38,728 | -59,190 | -20,699 | 28,315 | 991 | 0 |
| F5b market range-forecast targeting | 6000 | -44,624 | -66,894 | -24,976 | 30,602 | 991 | 0 |
| F6 drawdown-constrained uniform scale (fine grid) | 3000 | 5,075 | 852 | 10,106 | 6,665 | 0 | 1 |
| F6 drawdown-constrained uniform scale (fine grid) | 4000 | -61 | -3,865 | 4,021 | 5,553 | -489 | 1 |
| F6 drawdown-constrained uniform scale (fine grid) | 5000 | -356 | -1,529 | 645 | 1,531 | -63 | 1 |
| F6 drawdown-constrained uniform scale (fine grid) | 6000 | 3,329 | -358 | 7,768 | 5,921 | -63 | 1 |
| F7 session multipliers | 3000 | 23,154 | 10,836 | 37,265 | 19,314 | 486 | 3 |
| F7 session multipliers | 4000 | 19,868 | 1,457 | 39,366 | 27,079 | 20 | 3 |
| F7 session multipliers | 5000 | 7,298 | -15,762 | 29,857 | 32,428 | -1,766 | 2 |
| F7 session multipliers | 6000 | 12,719 | -8,245 | 32,890 | 30,081 | -875 | 3 |
| F9a minimum downside-variance weights | 3000 | -6,565 | -20,469 | 4,180 | 17,554 | -762 | 3 |
| F9a minimum downside-variance weights | 4000 | -14,654 | -36,207 | 3,515 | 27,603 | 442 | 1 |
| F9a minimum downside-variance weights | 5000 | -35,350 | -67,111 | -8,794 | 40,807 | -1,213 | 0 |
| F9a minimum downside-variance weights | 6000 | -25,156 | -58,970 | 8,159 | 48,385 | 853 | 1 |
| F9b shrunk-mean weights | 6000 | -23,993 | -53,739 | 3,421 | 40,925 | 107 | 2 |
| F8a dynamic budget rule a (half size after a bad day) | 3000 | 4,930 | -1,270 | 12,232 | 9,785 | 112 | 2 |
| F8a dynamic budget rule a (half size after a bad day) | 4000 | 8,393 | -5,491 | 23,475 | 20,340 | -461 | 2 |
| F8a dynamic budget rule a (half size after a bad day) | 5000 | -2,568 | -16,907 | 10,548 | 20,141 | -2,116 | 2 |
| F8a dynamic budget rule a (half size after a bad day) | 6000 | -411 | -13,491 | 12,299 | 18,390 | -424 | 2 |
| F8b dynamic budget rule b (half size in drawdown) | 4000 | 2,231 | -12,317 | 17,663 | 21,046 | 271 | 2 |
| F8b dynamic budget rule b (half size in drawdown) | 5000 | -15,056 | -28,458 | -3,613 | 17,483 | -1,903 | 1 |
| F8b dynamic budget rule b (half size in drawdown) | 6000 | -19,962 | -30,620 | -10,362 | 14,637 | -1,107 | 0 |

Reading: no family shows a net gain over uniform sizing that exceeds its minimum detectable difference and holds in at least three of four windows, except F7 (session multipliers) at budget 3,000 (net +23,154 against an MDE of 19,314, higher in 3 of 4 windows; the interval low end is 1,457 at budget 4,000 where it does not exceed the MDE). F7 at budget 4,000 to 6,000 is positive but inside the MDE. Portfolio-result volatility targeting (F5a), equal initial risk (F2) and the weight families (F3, F4, F9) are lower than uniform sizing at the same budget (beyond the MDE for F2 and F5a at every budget, for F4 at 5,000); market range-forecast targeting (F5b) equals uniform at 3,000 and is lower at 4,000 to 6,000; the dynamic rules F8a and F8b are inside the MDE except F8b at 6,000, where it is lower. F6 equals F1 (the fine grid adds nothing).

## 6. Like-for-like comparison with the benchmark allocations (the same simplified per-trade method, pooled test windows); uniform sizing chosen on each comparator's training drawdown
| comparator | comparator net | comparator closing DD | uniform net | uniform closing DD | net difference | % |
|---|---|---|---|---|---|---|
| E4 f50 (simplified method) | 132,322 | 4,808 | 133,995 | 4,808 | 1,673 | 1.3 |
| E4 cap 3 (simplified method) | 125,134 | 5,058 | 116,708 | 4,097 | -8,426 | -6.7 |
| E4 equal-risk 25 (simplified method) | 73,395 | 3,897 | 84,186 | 3,364 | 10,791 | 14.7 |
| E4 production lots | 221,177 | 8,627 | 220,679 | 8,627 | -498 | -0.2 |

Uniform sizing at matched training drawdown is within a few percent of E4 f50, 7 percent below E4 cap 3, and 15 percent above equal-risk 25 percent (the floor of one contract on small allocations is the cause in the equal-risk case: its allocation is not a uniform reduction). The comparison to the full-simulation benchmark rows (with day controls) is in the CSV files and is confounded by the day controls; do not read it as an allocation effect.

## 7. Controls
- Reproduction: the simplified method gives E4 f50 137,889 against the benchmark 134,807 (+2.3 percent), the cap-3 allocation 128,190 against 120,880 (+6.0 percent), equal-risk 25 percent 76,221 against 76,505 (-0.4 percent): the simplified method overstates by up to 6 percent where the day controls bite.
- Shuffled weights (200 draws, budget 4,000): the learned F3 and F4 weights have LOWER pooled test net than the median shuffled-weight draw (103,621 against a median of 111,567 for F3; 102,520 against 111,445 for F4); draws feasible 200; share of shuffled draws with net >= actual 0.810; share with drawdown <= actual 0.430; draws feasible 200; share of shuffled draws with net >= actual 0.825; share with drawdown <= actual 0.190. Weight selection adds nothing out of sample.
- Planted effect (losses of four books halved): the F3 and F4 weights of the planted books rise by a factor of about two (AS-FLOW;NY-FIB;LO-BOND;NY-OFI); the selection machinery can find a real effect.

## 8. Scalability (ceiling of contracts per trade, budgets 4,000 and 6,000)
At a ceiling of 3 contracts the F1 budget-4,000 allocation loses 13 percent of net (118,214 to 102,613) and reduces 17 percent of entries; at 5 it loses 4 percent; at 8 or more it loses under 2 percent; F7 and F8a behave alike (files in the CSV). Contracts above 15 are extrapolated beyond measured depth.

## 9. Not done and limits
F10 joint NQ and MNQ: NOT BUILDABLE (no micro-lane ledger). Intraday drawdown for the family rows: not available. The in-sample frontier (descriptive upper bound) is in the CSV. No income figure appears here. The chain day controls are not re-run. Costs: the D8BENCH order-cost model, re-priced by size with the cost curves; the replay with per-fill quotes is about 2 to 3 percent of net lower. Selection by closing drawdown on short training windows underestimates the drawdown out of sample (section 2): a budget is not a guarantee.

## 10. RESTATEMENT after correction note 1: every family against uniform sizing (F1) at the same budget, under both grids (V228_PORT_PHASE8_DIFFERENCE_VS_UNIFORM_BOTH_GRIDS_v1.csv, V228_PORT_PHASE8_GRID_ROBUSTNESS_v1.csv)
Cell = classification with every grid on the REGISTERED list | classification with every grid dense (as in the first frontier). H = net above uniform by more than the minimum detectable difference AND higher in at least 3 of 4 test windows; L = lower by more than the MDE in at least 3 of 4 windows; i = inside the MDE or not consistent. A star marks a conclusion that DEPENDS on the grid. F2, F6 and F7 have no scale grid in the registration (F6 fine grid, F7 base 0.5); F8 was re-run on the registered fractions (its first-frontier scales 0.35, 0.5, 0.7, 1.0 were unregistered); the scaled families F3, F4, F5a, F5b, F9a, F9b were re-run on the registered five fractions (the registration gave no separate list for them).
| family | B=3000 | B=4000 | B=5000 | B=6000 | B=8000 |
|---|---|---|---|---|---|
| F2 | L|L | i|L * | L|L | L|L | L|L |
| F3 | i|i | i|i | L|i * | L|i * | L|L |
| F4 | i|i | i|i | L|L | L|i * | L|L |
| F5a | L|L | L|L | L|L | L|L | L|L |
| F5b | i|i | i|i | L|L | L|L | L|L |
| F6 | i|i | H|i * | i|i | i|i | i|i |
| F7 | H|H | H|i * | i|i | i|i | i|i |
| F8a | i|i | H|i * | i|i | i|i | i|i |
| F8b | i|i | i|i | i|i | L|i * | i|i |
| F9a | n/a | i|i | L|i * | i|i | i|L * |
| F9b | n/a | n/a | n/a | n/a | i|i |

Reading: 10 of 50 family-budget cells change class with the grid. The only "higher" cells are F7 at 3,000 (both grids), and F6, F7 and F8a at 4,000 against the REGISTERED F1 (not against the dense F1). The higher cells at 4,000 against the registered F1 are driven by the coarseness of the registered F1 (F6 is the same uniform scaling on a fine grid and is higher by 20,006 at 4,000 against the registered F1 and by -61 against the dense F1): they are a grid-fineness effect, not evidence for the allocation rules. Equal initial risk (F2), portfolio-result volatility targeting (F5a) are lower under both grids at most budgets; F3, F4, F9 are lower or inside the MDE; F5b is inside the MDE at 3,000 to 4,000 and lower at 5,000 and above.

## 11. Equal-risk comparison: the auditor's convention reproduced under this code
With the auditor's convention (contracts taken directly from the equal-risk ledger on the production trade set, 12 absent trades filled by my multiplier rule, costs repriced by session and exit kind) my code gives training budgets 1,446 / 3,059 / 3,059 / 3,853 (auditor 1,447 / 3,063 / 3,063 / 3,855), uniform fractions 0.20 / 0.45 / 0.35 / 0.35 (the same), comparator test net 74,215 against 74,003, uniform 89,502 against 89,284, difference +20.6 percent (auditor +20.7 percent). The cause of the earlier difference (+14.7 percent) is therefore the chain multiplier of reading A: it was a convention choice, not an error in the costs; reading A is retained as a labelled simplification; the auditor's convention (taking the equal-risk ledger's own contracts) is the better reading for equal-risk 25.

## 12. F7 control: random eligible session combinations (400 draws per fold at every budget; V228_PORT_PHASE8_F7_RANDOM_ELIGIBLE_CONTROL_v1.csv)
In every fold a random session-multiplier combination among those eligible on the training window (training closing drawdown at or below the budget) is drawn; pooled test net and drawdown of these random draws are compared with the selected combination and with F1.
| budget | eligible combinations per fold | selected net | F1 dense net | F1 registered net | random median net | random 10th to 90th | share of random above F1 (dense / registered) | selected percentile among random | selected DD | F1 DD | random median DD |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 3000 | 128/15/11/8 | 111,490 | 88,336 | 88,336 | 100,176 | 88,807 to 111,655 | 0.91 / 0.91 | 89.5 | 4,612 | 4,127 | 4,983 |
| 4000 | 192/54/40/26 | 138,082 | 118,214 | 98,147 | 114,419 | 101,293 to 126,495 | 0.36 / 0.94 | 99.0 | 4,720 | 4,699 | 5,127 |
| 5000 | 224/102/83/53 | 160,399 | 153,101 | 152,227 | 126,063 | 109,551 to 143,333 | 0.01 / 0.02 | 100.0 | 5,510 | 7,275 | 5,585 |
| 6000 | 256/199/173/124 | 178,557 | 165,838 | 165,838 | 138,040 | 117,619 to 158,294 | 0.03 / 0.03 | 99.8 | 6,400 | 7,275 | 5,990 |
| 8000 | 256/256/254/227 | 199,062 | 208,490 | 178,913 | 147,598 | 125,197 to 171,427 | 0.00 / 0.04 | 100.0 | 8,776 | 8,083 | 6,769 |

Reading: at budget 3,000 the F7 advantage over F1 is NOT a selection effect: the median random eligible combination (100,176) already beats F1 (88,336), 91 percent of random draws beat F1, and the selected combination (111,490) sits at the 89.5th percentile of the random draws; it is a tilt effect (a session tilt on the 0.5 base available to any eligible combination, which also takes about 12 percent more test drawdown than F1: 4,612 against 4,127). At budgets 4,000 to 8,000 the opposite holds for the selection (the selected combination is at or above the 99th percentile of random eligible combinations), but its net is not distinguishable from F1 (inside the MDE against both F1 grids except against the registered F1 at 4,000, which is the coarse-grid effect of section 10) and the random median is below F1 from 5,000 (random draws above F1 dense: 1 to 3 percent). So F7 shows no robust advantage over uniform sizing; at 3,000 the apparent advantage is not due to the selection.

## 13. Correction note 2: the weight families were wrong in the first fold; limitation of the early folds
Banner kept: figures depend on the F1 grid (note 1). New: the first-frontier results of F3, F4, F9a and F9b used a degenerate weight (a book with no training history received a weight of 1e9); they are superseded by V228_PORT_PHASE8_WEIGHT_FAMILIES_CORRECTED_v1.csv (conventions and bug in V228_PORT_PHASE8_CORRECTION_NOTE_2_v1.md). Corrected conclusion: no weight family beats uniform sizing in any budget; F3 and F4 are lower at 5,000 to 6,000 on the registered list; others inside the MDE. Limitation: 16 of the 21 books have no results before 2024-11; the training windows of the first two folds describe a different portfolio from the test windows; read the out-of-sample frontier with that caution.
