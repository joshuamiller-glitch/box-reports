omitted: 12 of the 33 ON books without a per-signal ledger; benchmark B incomplete (no model components, no checklist); off-book voters kolnb07 / kolnh07 / kolnb04 enter only as engine standalone ledgers of unverified signal lists

# NUMBERED CORRECTION NOTE 1 AND P3 CONCLUSION (version 1; EXPLORATORY; research only; points and contracts only; nothing promoted; the confirmatory window 2026-10-17..2026-11-05 is UNOPENED and not used)
## Corrections
C1. EXPOSURE MATCHING (withdraws the 'net gain' wording of the wave-4C note V228_PORT_WAVE4C_P1_CANDIDATES_v1.md 69c3a6ea... and the P1 finalist note 3e1696f9...). Those notes compared the 29-book roster A with the 21-book control at the same allocation rule (f50 or Cap-3), not at the same peak stop exposure: A ran at 1,530 to 1,660 stop points against 1,370 to 1,480 for the control, so part of its net gain was more exposure. The exact-engine matched rows below replace the unmatched comparisons for every claim about net, median week and drawdown. The tail findings (drawdown, worst week, losing weeks) survive matching; the net gain does not at the E4-half budget.
C2. IN-SAMPLE SCORING DEFECT IN THE FIRST P3 PASS. The first P3 search (E4 track; Methods A, B seeds 1 to 1,000, C, D) scored candidates directly on the two evaluation blocks (2025-02-01..2025-03-31 and 2025-04-08..2025-06-30), so the search optimised the data it was evaluated on; the P3 run specification (bff2d19a...) required search on a training window and evaluation on the following block. Files touched and now superseded: out/p3_candidates_FOLDS_v1.csv sha256 450a852b92941b86d9c1be2a471ce9a783a803787a3087efe345ec42fe72e4fb; wave4/P3_FREEZE_v1.json sha256 921382202140f906abd1890d25140c4ad0f78642715ffddd0ca380351a8bd457 (33 candidates, hashed 17:50:19Z before its TEST read); out/p3_TEST_scoring_frozen_v1.csv sha256 a5b02034bcda65b2d834c43c2137c1a9d553e202d1221386900d5ecbfa668a3b (TEST read 17:50:54Z); store wave4/p3_store_v1.pkl sha256 880d4efad7e0aafed19c6459682b352a41fdc455690e1bc8188efea514e08516 (not affected, inputs only); and 16 wider in-sample shards (E4 Method B seeds 1,001 to 3,000 and bare and production-reconstruction seeds 301 to 1,000) killed at 18:06Z before any file was written. Every P3 candidate from those files (including the Cap-3 warm start from Q080 with net 121,982 and the 13 candidates that passed K1 to K11 on TEST) is in-sample tuned and is WITHDRAWN as a finding; the unsearched finalists are unaffected. The wave-4 (two-track, fit-window) search is a separate design (search on FIT, validate on VALIDATION) and is not touched by this defect.
C3. NEW WORDING RULE. Statements about the finalists carry 'exploratory, not out of sample': the finalists were named after the test window had been seen and the deferred books are history-screened.
## P3 conclusion on the corrected folds (rolling origin, 4 folds, search on the training window only, evaluate on the next block; E4 track, production-lot weights 0.5 to 2 and membership, 300 Method-B restarts plus Methods A, C, D per fold and budget)
| budget | fold | train mw (control) | OOS median week (control) | OOS closing dd (control) | OOS net (control) | OOS worst week (control) | K1-K11 OOS | candidates valid OOS of all |
|---|---|---|---|---|---|---|---|---|
| Cap-3 | F1 | 2,649 (175) | 1,026 (720) | 2,780 (1,594) | 9,552 (7,544) | -1,903 (-814) | fail | 12 of 315 |
| Cap-3 | F2 | 2,714 (720) | 1,178 (956) | 3,453 (740) | 11,411 (12,338) | -910 (137) | fail | 1 of 311 |
| Cap-3 | F3 | 2,655 (747) | 1,316 (976) | 5,220 (1,424) | 11,232 (15,919) | -3,020 (-848) | fail | 0 of 317 |
| Cap-3 | F4 | 2,391 (769) | 703 (201) | 4,606 (1,424) | 7,456 (7,116) | -2,933 (-848) | fail | 0 of 318 |
| E4-half | F1 | 2,780 (368) | 884 (585) | 2,993 (1,715) | 7,158 (7,713) | -2,181 (-1,447) | fail | 1 of 314 |
| E4-half | F2 | 2,130 (740) | 693 (1,509) | 1,467 (818) | 12,193 (16,792) | -434 (319) | fail | 0 of 316 |
| E4-half | F3 | 2,673 (877) | 1,028 (1,460) | 2,389 (1,847) | 9,098 (19,046) | -862 (-971) | fail | 0 of 312 |
| E4-half | F4 | 2,125 (1,030) | 250 (501) | 2,045 (1,847) | 5,502 (10,722) | -599 (-971) | fail | 1 of 318 |

Conclusion: the weights and membership search OVERFITS blocks of 8 to 13 weeks: the best training roster improves the training median week by 2 to 15 times over the control but out of sample its closing drawdown is above the control's in 8 of 8 folds (by 0.2k to 3.8k), its net is below in 6 of 8, no best roster satisfies K1 to K11 out of sample, and only 0 to 12 of about 315 candidates per fold satisfy them. No searched roster beats the unsearched finalists out of sample. P3 therefore passes forward the UNSEARCHED finalist set only.
## Exact-engine matched-exposure rows (TEST 2025-07-08..2026-10-16; production lots, whole contracts; control = the 21 books at the key whose peak is at or below the budget)
| roster | budget | key | peak / budget | net | net at 2x costs | net ex best 5% | median week | p10 week | losing weeks | closing dd | marked dd (engine) | worst week |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| control | half | f55 | 1,370 / 1,370 | 84,583 | 71,482 | 46,971 | 1,256 | -1,067 | 17 of 67 | 5,125 | 6,977 | -3,883 |
| control | cap3 | f60 | 1,460 / 1,480 | 88,944 | 73,608 | 48,558 | 1,392 | -1,230 | 20 of 67 | 5,742 | 7,769 | -4,238 |
| A | half | f35 | 1,010 / 1,370 | 74,137 | 66,017 | 47,158 | 1,181 | -234 | 13 of 67 | 3,169 | 3,908 | -1,670 |
| A (upper bracket) | half | f40 | 1,390 / 1,370 | 82,306 | 72,081 | 50,096 | 1,297 | -708 | 14 of 67 | 3,026 | 4,267 | -1,841 |
| A | cap3 | f45 | 1,480 / 1,480 | 93,299 | 81,458 | 57,723 | 1,510 | -664 | 13 of 67 | 3,257 | 4,478 | -1,922 |
| A (upper bracket) | cap3 | f50 | 1,600 / 1,480 | 102,909 | 88,645 | 62,545 | 1,664 | -882 | 14 of 67 | 4,576 | 5,775 | -2,462 |
| A28 | half | f35 | 1,010 / 1,370 | 71,349 | 63,780 | 45,781 | 1,166 | -328 | 12 of 67 | 2,216 | 3,015 | -1,479 |
| A28 (upper bracket) | half | f40 | 1,390 / 1,370 | 79,902 | 70,183 | 49,023 | 1,168 | -663 | 14 of 67 | 2,539 | 3,802 | -1,332 |
| A28 | cap3 | f45 | 1,480 / 1,480 | 90,871 | 79,618 | 56,660 | 1,571 | -798 | 12 of 67 | 2,867 | 3,647 | -1,678 |
| A28 (upper bracket) | cap3 | f50 | 1,600 / 1,480 | 101,829 | 88,197 | 63,297 | 1,571 | -855 | 13 of 67 | 3,203 | 4,438 | -1,788 |
| MID | half | f55 | 1,370 / 1,370 | 90,560 | 77,035 | 52,391 | 1,309 | -1,047 | 15 of 67 | 4,821 | 6,631 | -3,910 |
| MID (upper bracket) | half | f60 | 1,460 / 1,370 | 98,370 | 82,605 | 57,033 | 1,681 | -1,106 | 17 of 67 | 5,039 | 7,368 | -4,189 |
| MID | cap3 | f60 | 1,460 / 1,480 | 98,370 | 82,605 | 57,033 | 1,681 | -1,106 | 17 of 67 | 5,039 | 7,368 | -4,189 |
| MID (upper bracket) | cap3 | f70 | 1,860 / 1,480 | 110,728 | 91,828 | 62,806 | 1,831 | -1,349 | 17 of 67 | 5,324 | 7,557 | -4,002 |
| Q080 | half | f55 | 1,370 / 1,370 | 90,797 | 77,595 | 52,544 | 1,450 | -1,132 | 17 of 67 | 3,865 | 5,396 | -2,627 |
| Q080 (upper bracket) | half | f60 | 1,460 / 1,370 | 94,867 | 79,014 | 53,544 | 1,297 | -1,183 | 17 of 67 | 4,651 | 6,097 | -2,909 |
| Q080 | cap3 | f60 | 1,460 / 1,480 | 94,867 | 79,014 | 53,544 | 1,297 | -1,183 | 17 of 67 | 4,651 | 6,097 | -2,909 |
| Q080 (upper bracket) | cap3 | f70 | 1,860 / 1,480 | 109,793 | 90,831 | 61,005 | 1,662 | -1,533 | 20 of 67 | 5,865 | 6,885 | -3,212 |
Rows above the budget (upper bracket) exceed it by 1.5 percent (A and A28, E4-half) up to 25 percent (MID and Q080, Cap-3 upper bracket f70); the A and A28 E4-half lower bracket (f35, 1,010) is 74 percent of the budget (under-exposed).
## Intervals (difference finalist minus control; 90 percent interval from 2,000 paired block bootstraps of 4-week blocks of the engine daily series; TEST)
| finalist | budget | key | net | net ex best 5% | median week | p10 week | losing weeks | closing dd | worst week |
|---|---|---|---|---|---|---|---|---|---|
| A | cap3 | f45 | 4,355 [-8,592, 16,729] | 9,165 [-2,733, 20,752] | 118 [-309, 471] | 566 [-131, 901] | -7.00 [-12, -3.00] | -2,485 [-4,120, -558] | 2,316 [73, 2,316] |
| A28 | cap3 | f45 | 1,927 [-11,855, 14,525] | 8,102 [-5,255, 19,821] | 179 [-420, 496] | 433 [-265, 953] | -8.00 [-13, -3.00] | -2,875 [-4,860, -947] | 2,560 [278, 3,016] |
| A28 upper | cap3 | f50 | 12,886 [1,538, 24,190] | 14,739 [3,749, 25,302] | 180 [-231, 652] | 375 [-385, 804] | -7.00 [-12, -3.00] | -2,539 [-4,065, -337] | 2,449 [111, 2,759] |
| A upper | cap3 | f50 | 13,965 [1,980, 25,955] | 13,986 [2,799, 24,682] | 272 [-140, 630] | 349 [-305, 688] | -6.00 [-11, -2.00] | -1,166 [-2,942, 11] | 1,776 [-207, 1,776] |
| MID | cap3 | f60 | 9,426 [3,798, 15,849] | 8,475 [3,026, 14,505] | 290 [-88, 594] | 124 [-161, 279] | -3.00 [-6.00, 0.00] | -703 [-1,139, 173] | 48 [-52, 555] |
| MID upper | cap3 | f70 | 21,784 [12,493, 31,302] | 14,248 [5,771, 23,232] | 440 [-104, 921] | -119 [-610, 62] | -3.00 [-7.00, 0.00] | -418 [-1,213, 2,011] | 235 [-699, 345] |
| Q080 | cap3 | f60 | 5,923 [14, 11,846] | 4,986 [-1,100, 10,964] | -95 [-267, 485] | 48 [-406, 251] | -3.00 [-6.00, 0.00] | -1,091 [-2,030, 388] | 1,329 [-99, 1,329] |
| Q080 upper | cap3 | f70 | 20,850 [10,876, 31,370] | 12,447 [3,537, 22,092] | 270 [-56, 751] | -303 [-753, -38] | 0.00 [-4.00, 3.00] | 123 [-1,526, 2,336] | 1,026 [-583, 1,026] |
| A | half | f35 | -10,446 [-24,480, 1,467] | 186 [-13,280, 11,507] | -75 [-674, 247] | 833 [97, 1,117] | -4.00 [-8.00, -1.00] | -1,957 [-3,807, -864] | 2,212 [310, 2,212] |
| A28 | half | f35 | -13,234 [-28,713, -628] | -1,190 [-16,265, 10,711] | -91 [-684, 244] | 740 [94, 1,079] | -5.00 [-10, -2.00] | -2,909 [-4,564, -1,138] | 2,404 [183, 2,851] |
| A28 upper | half | f40 | -4,680 [-17,249, 6,139] | 2,052 [-10,017, 12,101] | -88 [-520, 378] | 404 [-211, 830] | -3.00 [-8.00, 0.00] | -2,586 [-4,076, -607] | 2,551 [255, 2,600] |
| A upper | half | f40 | -2,277 [-14,835, 8,831] | 3,125 [-8,457, 13,212] | 41 [-455, 394] | 359 [-132, 821] | -3.00 [-7.00, 1.00] | -2,099 [-3,506, -301] | 2,042 [-242, 2,066] |
| MID | half | f55 | 5,977 [278, 12,305] | 5,420 [-13, 11,030] | 53 [-240, 391] | 20 [-144, 257] | -2.00 [-4.00, 0.00] | -305 [-649, 194] | -27 [-116, 376] |
| MID upper | half | f60 | 13,787 [7,688, 22,158] | 10,062 [4,280, 17,809] | 425 [-12, 719] | -39 [-324, 157] | 0.00 [-1.00, 0.00] | -87 [-278, 767] | -307 [-307, 155] |
| Q080 | half | f55 | 6,214 [-28, 12,509] | 5,573 [-637, 11,667] | 194 [-225, 492] | -65 [-371, 239] | 0.00 [-1.00, 0.00] | -1,261 [-1,788, 212] | 1,256 [-121, 1,256] |
| Q080 upper | half | f60 | 10,285 [3,006, 18,277] | 6,573 [-705, 14,570] | 41 [-212, 613] | -115 [-468, 142] | 0.00 [-2.00, 2.00] | -474 [-1,212, 940] | 974 [-265, 974] |
For drawdown and losing weeks a negative difference is better. Net and median-week intervals include zero for A and A28 at both budgets (net at the E4-half upper bracket -2.3k [-14.8k, 8.8k]). The drawdown difference excludes zero for A and A28 at E4-half (-2.1k to -2.9k) and at Cap-3 matched (-2.5k to -2.9k); the losing-week reductions (-3 to -8 weeks) exclude zero; the worst-week improvement excludes zero for the lower-bracket and Cap-3 matched rows (not for the E4-half upper bracket of A). Q080 at E4-half: net +6.2k [-0.03k, 12.5k], drawdown -1.3k [-1.8k, 0.2k] (borderline). MID: net +6.0k [0.3k, 12.3k], tail unchanged.
## Consistency across windows (FIT, VALIDATION, Y1, Y2, TEST: windows overlap, not independent; number of windows in which the finalist is better than the control)
| finalist | budget | key | net | median week | p10 week | losing weeks | worst week | closing dd | net ex best 5% |
|---|---|---|---|---|---|---|---|---|---|
| A | cap3 | f45 | 1/5 | 2/5 | 4/5 | 3/5 | 5/5 | 5/5 | 2/5 |
| A28 | cap3 | f45 | 1/5 | 1/5 | 4/5 | 3/5 | 5/5 | 5/5 | 3/5 |
| A28 upper | cap3 | f50 | 3/5 | 2/5 | 4/5 | 3/5 | 5/5 | 5/5 | 3/5 |
| A upper | cap3 | f50 | 4/5 | 4/5 | 4/5 | 3/5 | 5/5 | 5/5 | 3/5 |
| MID | cap3 | f60 | 4/5 | 4/5 | 5/5 | 4/5 | 5/5 | 4/5 | 4/5 |
| MID upper | cap3 | f70 | 5/5 | 5/5 | 1/5 | 3/5 | 3/5 | 2/5 | 5/5 |
| Q080 | cap3 | f60 | 4/5 | 3/5 | 4/5 | 2/5 | 5/5 | 3/5 | 4/5 |
| Q080 upper | cap3 | f70 | 5/5 | 4/5 | 3/5 | 1/5 | 3/5 | 2/5 | 4/5 |
| A | half | f35 | 0/5 | 1/5 | 4/5 | 3/5 | 4/5 | 5/5 | 1/5 |
| A28 | half | f35 | 0/5 | 0/5 | 4/5 | 2/5 | 4/5 | 5/5 | 0/5 |
| A28 upper | half | f40 | 0/5 | 1/5 | 4/5 | 2/5 | 4/5 | 4/5 | 1/5 |
| A upper | half | f40 | 0/5 | 3/5 | 4/5 | 2/5 | 4/5 | 5/5 | 1/5 |
| MID | half | f55 | 4/5 | 5/5 | 3/5 | 2/5 | 3/5 | 4/5 | 4/5 |
| MID upper | half | f60 | 5/5 | 5/5 | 1/5 | 2/5 | 3/5 | 4/5 | 4/5 |
| Q080 | half | f55 | 4/5 | 4/5 | 2/5 | 0/5 | 4/5 | 4/5 | 4/5 |
| Q080 upper | half | f60 | 4/5 | 4/5 | 1/5 | 0/5 | 5/5 | 4/5 | 4/5 |
## Plain answer: does any roster beat the control out of sample at matched exposure?
No roster can be shown to beat the control out of sample: every research window has been seen, the finalists were named after the test window, the 8 deferred books are history-screened with unverified signals, and the confirmatory window is untouched. On the research history at matched exposure: (a) weekly income (median week, p10 week): no finalist is distinguishable from the control (intervals include zero); (b) losing weeks: A and A28 have 3 to 8 fewer of 67 at both budgets (the interval excludes zero at the matched rows; for the upper bracket at E4-half it includes zero), Q080 and MID equal; (c) tail: A and A28 cut closing drawdown by 2.1k to 2.9k (41 to 50 percent at E4-half, 43 to 50 percent at Cap-3 matched) and marked drawdown by 2.7k to 4.1k with the worst week 2.0k to 2.6k better; this holds in 4 to 5 of 5 windows; (d) net ex best 5 percent: no distinguishable difference at E4-half; +9.2k [-2.7k, 20.8k] for A at Cap-3 matched; (e) net: A and A28 equal or slightly lower than the control at E4-half; Q080 and MID +6k at E4-half with the intervals on the edge of zero. The honest summary is a TAIL result for A and A28, not an income result. P3 freeze file (finalist set, matched keys, acceptance rules R1 to R8): WAVE4_P3_FREEZE_FINALISTS_v1.json sha256 974f2065d77c621046d122f24213b253b68e0fdc06b35d94beef6389b0b6d3d9.
Note on the front analyst's P4 constants (hash confirmed by him: V227_FRONT_P4_CONSTANTS_BY_FOLD_v1.csv 8b7d0797...): the P4 screen runs on the v3.2-roll engine ledgers only (pre-roll base not run for the rosters; the 'both bases' rule is reported as not evaluated); fold-1 constants rest on 42 control days and are noisy.
Files (p9_roster/out): w4_matched_engine_rows_v1.csv 177716aff5acfccd93b2341865401c1a8d5a227c3d2de58a757d427af975a11c, w4_matched_keys_v1.csv, w4_matched_boot_v1.csv, p3_folds_candidates_v1.csv; code w4_matched_engine.py, w4_matched_boot.py, p3_lib.py (folds), p3_folds_collect.py.
