omitted: 12 of the 33 ON books without a per-signal ledger; benchmark B incomplete (no model components, no checklist); off-book voters kolnb07 / kolnh07 / kolnb04 enter only as engine standalone ledgers of unverified signal lists

# P5 SPECIFICATION ADDENDUM 2: ROBUSTNESS WITHOUT THE BOOKS WHOSE ENTRIES THE ENGINE CANNOT FULLY REPRODUCE (version 1; research only; EXPLORATORY; nothing validated; no production readiness)
Question: does the tail result of A and A28 survive without kolnh07, konmd03 and kolnb07 (the three partial books of addendum 1) and without any of the eight deferred books? Same exact-engine procedure as the matched-exposure comparison (chain engine v3.2-roll, E4 set, production lots, whole contracts, allocation keys f20 to f70; matched row = largest key at or below the control's peak stop exposure on the test window, upper bracket = next key; control = the 21 books at f55 (E4-half budget 1,370) and f60 (Cap-3 budget 1,480)); same paired 4-week-block bootstrap (2,000 draws, 90 percent interval of finalist minus control); no new selection; nothing touches 2026-10-17..2026-11-05. Rosters run: W4R_A26 = 21 chain books + NP-MACD, NY-RETEST, NY-OPEN, kolnb04, KO-NMU10 (= A minus the three partial books = A with ONLY the five entries-verified books: the two requests are the same roster); W4R_A25 = A26 minus AS-FLOW (= A28 minus the three partial books). A MINUS ALL EIGHT DEFERRED BOOKS is the 21-book control itself (difference zero by construction; its own rows are the control rows of the matched-exposure table).
## Test window (2025-07-08..2026-10-16): difference to the control at matched exposure (negative is better for closing drawdown and losing weeks)
| roster | budget | bracket | key | net | net diff vs control | median week diff | losing weeks diff | closing dd diff | worst week diff | net ex best 5% diff |
|---|---|---|---|---|---|---|---|---|---|---|
| A (29 books) | half | lower | f35 | 74,137 | -10,446 [-24,480, 1,467] | -75 [-674, 247] | -4.00 [-8.00, -1.00] | -1,957 [-3,807, -864] | 2,212 [310, 2,212] | 186 [-13,280, 11,507] |
| A (29 books) | half | upper | f40 | 82,306 | -2,277 [-14,835, 8,831] | 41 [-455, 394] | -3.00 [-7.00, 1.00] | -2,099 [-3,506, -301] | 2,042 [-242, 2,066] | 3,125 [-8,457, 13,212] |
| A (29 books) | cap3 | lower | f45 | 93,299 | 4,355 [-8,592, 16,729] | 118 [-309, 471] | -7.00 [-12, -3.00] | -2,485 [-4,120, -558] | 2,316 [73, 2,316] | 9,165 [-2,733, 20,752] |
| A (29 books) | cap3 | upper | f50 | 102,909 | 13,965 [1,980, 25,955] | 272 [-140, 630] | -6.00 [-11, -2.00] | -1,166 [-2,942, 11] | 1,776 [-207, 1,776] | 13,986 [2,799, 24,682] |
| A without the 3 partial books = A with only the 5 entries-verified books (26) | half | lower | f35 | 69,367 | -15,216 [-28,880, -4,694] | -143 [-661, 200] | -1.00 [-6.00, 2.00] | -1,651 [-3,401, -833] | 1,876 [312, 1,876] | -4,345 [-17,300, 5,839] |
| A without the 3 partial books = A with only the 5 entries-verified books (26) | half | upper | f40 | 79,498 | -5,085 [-16,014, 4,425] | -83 [-487, 318] | -3.00 [-7.00, -1.00] | -1,718 [-3,033, -261] | 1,730 [-297, 1,730] | 406 [-9,627, 8,806] |
| A without the 3 partial books = A with only the 5 entries-verified books (26) | cap3 | lower | f45 | 85,659 | -3,285 [-16,444, 8,317] | -133 [-517, 208] | -7.00 [-12, -3.00] | -1,802 [-3,233, -491] | 1,726 [-20, 1,726] | 2,222 [-9,954, 12,538] |
| A without the 3 partial books = A with only the 5 entries-verified books (26) | cap3 | upper | f50 | 96,796 | 7,853 [-3,597, 18,904] | 106 [-347, 484] | -7.00 [-12, -3.00] | -612 [-2,233, 182] | 1,305 [-309, 1,305] | 8,280 [-2,348, 18,217] |
| A28 (28 books) | half | lower | f35 | 71,349 | -13,234 [-28,713, -628] | -91 [-684, 244] | -5.00 [-10, -2.00] | -2,909 [-4,564, -1,138] | 2,404 [183, 2,851] | -1,190 [-16,265, 10,711] |
| A28 (28 books) | half | upper | f40 | 79,902 | -4,680 [-17,249, 6,139] | -88 [-520, 378] | -3.00 [-8.00, 0.00] | -2,586 [-4,076, -607] | 2,551 [255, 2,600] | 2,052 [-10,017, 12,101] |
| A28 (28 books) | cap3 | lower | f45 | 90,871 | 1,927 [-11,855, 14,525] | 179 [-420, 496] | -8.00 [-13, -3.00] | -2,875 [-4,860, -947] | 2,560 [278, 3,016] | 8,102 [-5,255, 19,821] |
| A28 (28 books) | cap3 | upper | f50 | 101,829 | 12,886 [1,538, 24,190] | 180 [-231, 652] | -7.00 [-12, -3.00] | -2,539 [-4,065, -337] | 2,449 [111, 2,759] | 14,739 [3,749, 25,302] |
| A28 without the 3 partial books (25) | half | lower | f35 | 67,952 | -16,631 [-30,470, -5,993] | -237 [-740, 138] | -2.00 [-8.00, 2.00] | -2,568 [-4,187, -1,104] | 2,483 [262, 2,620] | -4,375 [-17,752, 6,196] |
| A28 without the 3 partial books (25) | half | upper | f40 | 76,914 | -7,669 [-19,260, 2,009] | -216 [-611, 302] | -4.00 [-8.00, -1.00] | -2,335 [-3,698, -518] | 2,433 [150, 2,433] | -876 [-12,120, 8,374] |
| A28 without the 3 partial books (25) | cap3 | lower | f45 | 86,128 | -2,816 [-15,467, 8,266] | -68 [-484, 298] | -7.00 [-11, -3.00] | -2,752 [-4,311, -870] | 2,595 [250, 2,599] | 3,942 [-8,490, 14,263] |
| A28 without the 3 partial books (25) | cap3 | upper | f50 | 95,403 | 6,459 [-3,977, 16,440] | -56 [-430, 436] | -8.00 [-13, -3.00] | -1,736 [-3,044, -232] | 1,953 [37, 1,953] | 8,670 [-1,763, 18,084] |
## Number of research windows (FIT, VALIDATION, Y1, Y2, TEST; overlapping) in which the roster is better than the control
| roster | budget | bracket | closing dd | worst week | losing weeks | median week | net |
|---|---|---|---|---|---|---|---|
| A (29 books) | cap3 | lower | 5/5 | 5/5 | 3/5 | 2/5 | 1/5 |
| A (29 books) | cap3 | upper | 5/5 | 5/5 | 3/5 | 4/5 | 4/5 |
| A (29 books) | half | lower | 5/5 | 4/5 | 3/5 | 1/5 | 0/5 |
| A (29 books) | half | upper | 5/5 | 4/5 | 2/5 | 3/5 | 0/5 |
| A28 (28 books) | cap3 | lower | 5/5 | 5/5 | 3/5 | 1/5 | 1/5 |
| A28 (28 books) | cap3 | upper | 5/5 | 5/5 | 3/5 | 2/5 | 3/5 |
| A28 (28 books) | half | lower | 5/5 | 4/5 | 2/5 | 0/5 | 0/5 |
| A28 (28 books) | half | upper | 4/5 | 4/5 | 2/5 | 1/5 | 0/5 |
| A28 without the 3 partial books (25) | cap3 | lower | 5/5 | 5/5 | 2/5 | 0/5 | 0/5 |
| A28 without the 3 partial books (25) | cap3 | upper | 5/5 | 5/5 | 3/5 | 0/5 | 2/5 |
| A28 without the 3 partial books (25) | half | lower | 5/5 | 5/5 | 1/5 | 0/5 | 0/5 |
| A28 without the 3 partial books (25) | half | upper | 5/5 | 5/5 | 2/5 | 1/5 | 0/5 |
| A without the 3 partial books = A with only the 5 entries-verified books (26) | cap3 | lower | 5/5 | 5/5 | 3/5 | 0/5 | 0/5 |
| A without the 3 partial books = A with only the 5 entries-verified books (26) | cap3 | upper | 5/5 | 5/5 | 3/5 | 3/5 | 2/5 |
| A without the 3 partial books = A with only the 5 entries-verified books (26) | half | lower | 5/5 | 5/5 | 1/5 | 0/5 | 0/5 |
| A without the 3 partial books = A with only the 5 entries-verified books (26) | half | upper | 5/5 | 4/5 | 1/5 | 0/5 | 0/5 |
## Answer
The TAIL RESULT SURVIVES without the three partial books. A26 (only the five entries-verified deferred books): closing drawdown is lower than the control by 1.7k to 1.8k at the E4-half budget (interval excludes zero at the lower and the upper bracket) and by 1.8k at the Cap-3 matched row (interval excludes zero); at the Cap-3 upper bracket the gain is 0.6k and the interval includes zero. The worst week is better in 4 to 5 of 5 windows (1.3k to 1.9k on the test window; the interval excludes zero at the E4-half lower bracket and is borderline elsewhere); losing weeks are 1 to 7 fewer of 67 (the interval excludes zero at the E4-half upper bracket and at Cap-3). A25 (also without AS-FLOW) keeps a larger drawdown gain: 2.3k to 2.8k lower at E4-half and at the Cap-3 matched row, intervals exclude zero, worst week 2.0k to 2.6k better, 2 to 8 fewer losing weeks (the interval excludes zero except at the E4-half lower bracket). The drawdown gain is in 5 of 5 windows for every A26 and A25 row. The effect is smaller than with all eight books (A: 2.0k to 2.5k at the E4-half rows and the Cap-3 matched row; A28: 2.6k to 2.9k), so kolnh07, konmd03 and kolnb07 contribute part of it but are not needed for it. Net, median week and net excluding the best 5 percent of days remain indistinguishable from the control at the E4-half budget (A26 upper bracket net -5.1k [-16.0k, 4.4k]); at the Cap-3 matched row net is -3.3k [-16.4k, 8.3k], not a difference. Without any deferred book the roster is the control and has no tail advantage in this comparison.
Limits: the five entries-verified books are verified on entries only (regenerated by the engine that produced the pack numbers, see addendum 1) and are history-screened; no window is out of sample; the results are exploratory research statements, not validation. Files (p9_roster/out): w4_robust_engine_rows_v1.csv, w4_robust_boot_v1.csv, w4_robust_keys_v1.csv.
