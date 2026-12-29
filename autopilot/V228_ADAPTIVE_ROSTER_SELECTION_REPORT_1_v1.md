omitted: 12 of the 33 ON books without a per-signal ledger; benchmark B incomplete (no model components, no checklist); off-book voters kolnb07 / kolnh07 / kolnb04 missing

# ROSTER SELECTION, REPORT 1 (version 1; points and contracts only; research only; EXPLORATORY: no untouched dates exist; WEAK; SIMPLIFIED costing method (chain day controls not re-run); not independently reproduced)
Question (owner's hypothesis): does a frozen, reconstructable roster that is NOT the E4 set improve ordinary-week income and marked downside at the same executable peak stop exposure, against unchanged E4 half size and E4 capped at 3, fixed-size controls and random matched rosters?
ANSWER IN ONE LINE: NO roster found by the registered search beats the comparator at matched exposure; the search itself is not distinguishable from the same search on shifted data (null p 0.31 to 0.83, BH 0.83); the single validation-chosen candidate fails the downside, stress and concentration tests on the TEST window.

## 1. What was registered and what was run
Procedure 44580d52d215fd1bd445b5ed70b008aa8e29e77544417843102d5aa738d31b23 with four declared amendments (1: ladder to 2.00 and exposure matching rules 52235bf2...; 2: screen = sample rule only 068d021c...; 3: activity and positive-net constraints 02190e94...; 4: score = median week, best-day-removed median week as a constraint 2eadd5d1...). Amendments 2 to 4 were made after reading the FIT window (declared in each file); no validation or test result was read before they were hashed. Splits: FIT 2024-11-01 to 2025-03-31, purge 5 days, VALIDATION 2025-04-08 to 2025-06-30, embargo 5 days, TEST 2025-07-08 to 2026-10-16 (scored once). Frozen file (45 rosters) sha256 419ae0340d2141ccc2798c1a4bcc3c2073fb4cbc31a56d111e10717791fa8d89, hashed before TEST was read. Ledgers: the six per-trade files of the large-disk dataset (hashes in the frozen file). Search size R per track: 421, 421, 283, 440, 283, 186 evaluations (2,034 in all). Comparators: unchanged E4 half size and E4 capped at 3 (full-simulation rows with the chain day controls); the rosters use the simplified method (reproduction error +2.3 percent at half size, +6.0 percent capped at 3, Phase 8), so a roster is also shown at the lower AND upper bracketing ladder rows of its exposure.

## 2. The search finds nothing beyond its null (selection correction, written before scoring)
500 shifted-data copies per track; p = share of null runs whose best FIT median week is at or above the observed:
| track | budget | observed best FIT median week | null median | null 90th | null 99th | p | p (BH) |
|---|---|---|---|---|---|---|---|
| E4 | cap3 | 1,261 | 1,259 | 1,609 | 1,863 | 0.501 | 0.834 |
| E4 | half | 1,261 | 1,312 | 1,665 | 1,976 | 0.577 | 0.834 |
| bare | cap3 | 1,431 | 1,304 | 1,631 | 1,896 | 0.313 | 0.834 |
| bare | half | 1,377 | 1,359 | 1,725 | 2,010 | 0.449 | 0.834 |
| production_reconstruction_v2b | cap3 | 538 | 685 | 961 | 1,158 | 0.792 | 0.834 |
| production_reconstruction_v2b | half | 577 | 760 | 993 | 1,193 | 0.834 | 0.834 |
Falsification F1 is triggered for every track (p not below 0.10). The partner analyst's complementary null (the compute analyst's design v1.2) is separate; a roster must survive both.

## 3. Winner's curse: greedy and replacement rosters, FIT to VALIDATION to TEST
| track | budget | roster | books | median week FIT | VAL | TEST | comparator FIT | VAL | TEST | closing DD TEST (roster / comparator) | net TEST (roster / comparator) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| E4 | cap3 | path_4 | 4 | 1,071 | 96 | 784 | 747 | 976 | 1,276 | 7,085 / 5,311 | 49,554 / 83,940 |
| E4 | cap3 | path_6 | 6 | 1,218 | 23 | 876 | 747 | 976 | 1,276 | 9,333 / 5,311 | 58,656 / 83,940 |
| E4 | cap3 | path_7 | 7 | 1,261 | -57 | 919 | 747 | 976 | 1,276 | 9,024 / 5,311 | 58,665 / 83,940 |
| E4 | half | path_4 | 4 | 1,071 | 96 | 784 | 877 | 1,460 | 1,382 | 7,085 / 5,125 | 49,554 / 84,939 |
| E4 | half | path_4_replacement | 4 | 1,205 | 1,306 | 963 | 877 | 1,460 | 1,382 | 11,254 / 5,125 | 62,259 / 84,939 |
| E4 | half | path_6 | 6 | 1,218 | 96 | 876 | 877 | 1,460 | 1,382 | 9,333 / 5,125 | 58,656 / 84,939 |
| E4 | half | path_7 | 7 | 1,261 | -57 | 785 | 877 | 1,460 | 1,382 | 8,143 / 5,125 | 51,401 / 84,939 |
| bare | cap3 | path_4 | 4 | 1,071 | 96 | 755 | 747 | 976 | 1,276 | 7,165 / 5,311 | 50,254 / 83,940 |
| bare | cap3 | path_6 | 6 | 1,218 | 96 | 833 | 747 | 976 | 1,276 | 9,413 / 5,311 | 59,831 / 83,940 |
| bare | cap3 | path_8 | 8 | 1,431 | 781 | 680 | 747 | 976 | 1,276 | 10,152 / 5,311 | 75,940 / 83,940 |
| bare | half | path_4 | 4 | 1,257 | 518 | 634 | 877 | 1,460 | 1,382 | 7,505 / 5,125 | 40,606 / 84,939 |
| bare | half | path_5 | 5 | 1,377 | 600 | 658 | 877 | 1,460 | 1,382 | 7,084 / 5,125 | 46,056 / 84,939 |
| production_reconstruction_v2b | cap3 | path_4 | 4 | 538 | -112 | 107 | 747 | 976 | 1,276 | 3,871 / 5,311 | 19,279 / 83,940 |
| production_reconstruction_v2b | half | path_4 | 4 | 538 | -112 | 145 | 877 | 1,460 | 1,382 | 3,391 / 5,125 | 16,472 / 84,939 |
| production_reconstruction_v2b | half | path_5 | 5 | 577 | -30 | 177 | 877 | 1,460 | 1,382 | 4,093 / 5,125 | 18,163 / 84,939 |
FIT chooses small rosters that look better than the comparator (median week 1,070 to 1,430 against 877); on validation they fall to about 100 and on the test window 107 to 963 against 1,276 to 1,382, with closing drawdowns 7,000 to 11,000 against 5,100 to 5,300. Concentrating the same peak stop exposure on 4 to 8 books raises drawdown and lowers net; none survives.

## 4. The one validation-chosen candidate (TEST, scored once)
| measure | candidate (bare exits, cap-3 budget, all 21 books minus the weakest: 20 books) | comparator E4 capped at 3 |
|---|---|---|
| ladder factor / peak stop exposure | 0.60 / 1,460 | production allocation rows / 1,480 |
| net | 84,910 | 83,940 |
| net, paired difference (95% interval; MDE 80%) | 970 (-13,166 to 14,970; 19,696) | |
| median week | 1,587 | 1,276 |
| median week after removing each week's best day | -208 | 100 |
| net excluding the best 5 percent of days | 44,328 | 53,145 |
| closing drawdown | 7,095 | 5,311 |
| worst week / weekly 10th percentile | -5,474 / -1,358 | -3,600 / -738 |
| worst 5 / worst 20 days | -5,497 / -4,406 | -3,824 / -1,788 |
| net at 1.5 / 2 times costs | 78,259 / 71,608 | 79,945 / 75,951 |
| upper bracketing row (factor 0.65) net / median week / closing drawdown | 92,443 / 1,820 / 7,505 | |
| test sub-windows (of 3) with higher net | 2 | |
| largest book share of net | 0.14 | |

Falsification: F1 triggered (search null); F2 triggered (worse closing drawdown, worst week, weekly 10th percentile and net excluding the best 5 percent of days than the comparator at both bracketing rows); F3 triggered (net at 2 times costs below the comparator); F4 triggered (net excluding the best 5 percent and median week after best-day removal are worse); F5 triggered (net difference far inside the 80 percent MDE; higher in 2 of 3 sub-windows); F6 not applicable here (see controls); F7 not testable on the interim basis (not built); F8 not testable by the simplified method; F9 not testable (no untouched dates). Its median week is higher (+24 percent) but its downside is worse: it is essentially the unchanged 21-book bare-exit portfolio minus one book.

## 5. Controls on TEST
| control | net | median week | median week after best-day removal | net excl best 5% | closing DD | worst week | weekly 10th pct |
|---|---|---|---|---|---|---|---|
| comparator half | 84,939 | 1,382 | -115 | 47,655 | 5,125 | -3,883 | -1,054 |
| comparator cap3 | 83,940 | 1,276 | 100 | 53,145 | 5,311 | -3,600 | -738 |
| comparator eq25 | 50,863 | 845 | 65 | 28,493 | 4,008 | -2,961 | -727 |
| comparator E4prod | 148,504 | 2,179 | -176 | 80,562 | 8,627 | -6,570 | -2,069 |
| fixed size 1 contract(s) per trade on all 21 E4 books (peak stop exposure 770) | 45,532 | 790 | 104 | 29,694 | 2,630 | -1,771 | -328 |
| fixed size 2 contract(s) per trade on all 21 E4 books (peak stop exposure 1540) | 89,173 | 1,557 | 190 | 57,612 | 5,348 | -3,579 | -688 |
Reading: two contracts per trade on all 21 books (peak stop exposure 1,540, above the 1,370 and 1,480 budgets, so NOT matched) gives net 89,173, median week 1,557, closing drawdown 5,348, which is close to E4 half size at higher exposure; fixed one contract (770) 45,532. NP-DELTA alone is under-exposed (peak 900 at the top of the ladder): net 7,590. Random rosters of the same size at matched exposure (1,000 draws per size, TEST):
| track | budget | size | random rosters matched | median of random median weeks | 90th percentile | median net | 90th percentile net | median closing DD |
|---|---|---|---|---|---|---|---|---|
| E4 | cap3 | 4 | 825 | 527 | 779 | 38,621 | 54,395 | 5,703 |
| E4 | cap3 | 6 | 1000 | 678 | 942 | 48,861 | 64,698 | 6,068 |
| E4 | cap3 | 7 | 1000 | 728 | 1,042 | 54,182 | 68,414 | 5,705 |
| E4 | cap3 | 20 | 1000 | 1,252 | 1,329 | 87,237 | 90,502 | 4,792 |
| E4 | half | 4 | 925 | 496 | 741 | 36,926 | 51,042 | 5,689 |
| E4 | half | 6 | 1000 | 626 | 889 | 46,389 | 60,157 | 5,428 |
| E4 | half | 7 | 1000 | 669 | 925 | 50,196 | 64,672 | 5,281 |
| E4 | half | 20 | 1000 | 1,023 | 1,195 | 68,356 | 84,603 | 4,295 |
| bare | cap3 | 4 | 832 | 505 | 773 | 36,455 | 53,333 | 6,281 |
| bare | cap3 | 6 | 1000 | 649 | 931 | 46,963 | 63,404 | 6,488 |
| bare | cap3 | 8 | 1000 | 765 | 1,047 | 54,917 | 69,983 | 6,101 |
| bare | cap3 | 20 | 1000 | 1,275 | 1,435 | 84,020 | 86,638 | 6,168 |
| bare | half | 4 | 891 | 489 | 762 | 35,284 | 50,286 | 6,126 |
| bare | half | 5 | 988 | 532 | 815 | 39,684 | 55,412 | 5,928 |
| bare | half | 20 | 1000 | 1,063 | 1,257 | 65,552 | 80,999 | 5,224 |
| production_reconstruction_v2b | cap3 | 4 | 779 | 151 | 290 | 12,098 | 20,966 | 5,027 |
| production_reconstruction_v2b | cap3 | 20 | 1000 | 493 | 583 | 29,024 | 32,038 | 4,525 |
| production_reconstruction_v2b | half | 4 | 898 | 126 | 282 | 10,806 | 20,656 | 5,194 |
| production_reconstruction_v2b | half | 5 | 977 | 153 | 306 | 12,351 | 21,913 | 5,031 |
| production_reconstruction_v2b | half | 20 | 1000 | 488 | 565 | 29,294 | 32,189 | 3,841 |
For 4 to 8 books the greedy rosters' TEST median weeks (784 to 963) are at or just above the 90th percentile of random rosters (741 to 1,042) but their nets are far below the random median net of the comparators and their drawdowns are higher: no advantage over random books of the same count that survives the downside test.

## 6. Preserved subsets (descriptive; E4 exits at half size; per window net and net excluding the best 5 percent of days)
| book | session | FIT net | FIT net ex best 5% | VAL net | VAL ex5 | TEST net | TEST ex5 |
|---|---|---|---|---|---|---|---|
| AS-FLOW | ASIA | 51 | -909 | -367 | -846 | 1,604 | -3,286 |
| AS-PNF | ASIA | -444 | -1,290 | 1,388 | 986 | 479 | -2,329 |
| AS-RSI | ASIA | 361 | -727 | 2,592 | 1,640 | 7,111 | 2,079 |
| KO-FADE | ASIA | 473 | -855 | 1,218 | 452 | 4,458 | -488 |
| KO-FIB | ASIA | 2,122 | -2,720 | 3,722 | 688 | 3,954 | -10,268 |
| KO-NK2 | NYAM | -135 | -611 | 59 | -179 | 1,727 | 258 |
| KO-NPA04 | NYPM4 | 3,158 | 743 | 786 | -515 | 2,056 | -3,201 |
| KO-V3B16 | ASIA | 578 | -791 | 726 | -47 | 4,064 | -1,286 |
| LO-BOND | LONDON | -604 | -2,437 | 1,217 | -226 | 4,382 | -1,459 |
| LO-CRUDE | LONDON | 50 | -751 | 180 | -412 | 4,614 | 371 |
| NP-BOND | NYPM4 | 1,502 | 105 | -284 | -642 | 2,088 | -2,055 |
| NP-DELTA | NYPM4 | 344 | -1,834 | -104 | -1,351 | 3,346 | -4,019 |
| NP-DOW | NYPM4 | 2,675 | 1,445 | 88 | -507 | 1,968 | -1,683 |
| NY-BOLL | NYAM | 461 | -707 | 677 | 145 | 3,487 | 473 |
| NY-EMA | NYAM | 2,180 | 1,227 | 698 | 104 | 2,704 | -629 |
| NY-FIB | NYAM | 1,888 | -525 | 296 | -612 | 11,365 | 1,915 |
| NY-NODE | NYAM | 1,845 | 35 | 761 | -277 | 7,076 | 1,528 |
| NY-OFI | NYAM | 1,905 | -2,273 | 2,009 | 201 | 6,979 | -4,135 |
| kolnb09 | LONDON | -452 | -1,483 | 925 | 132 | 4,513 | 87 |
| konma04 | NYAM | 1,759 | -220 | 625 | -298 | 6,471 | 211 |
| konmc01 | NYAM | 553 | -163 | 862 | 414 | 4,647 | 2,355 |
Fourteen of the 21 books have a positive net in all three windows (AS-RSI, KO-FADE, KO-FIB, KO-NPA04, KO-V3B16, LO-CRUDE, NP-DOW, NY-BOLL, NY-EMA, NY-FIB, NY-NODE, NY-OFI, konma04, konmc01); NONE has both a positive net and a positive net excluding its best 5 percent of days in all three windows. By session the TEST net is positive everywhere (Asia 21,669; London 13,510; NY AM 44,456; NY PM 9,458 at half size) and the FIT net is negative only for London (-1,006). These are descriptions of reused dates, not discovered subsets; the 21-book portfolio's ordinary-week income comes from breadth, not from a few books.

## 7. What was NOT done and limits
S4 additions from the cross-market registry (130 lists with per-trade results; replayed lists are first-print, base bracket, bare, one lot, not validated against the engine, selected on data including the test period): NOT included; any later addition is a separate wave with its own freeze and enters R and the BH family. The micro lanes: risk reading only (gross, no micro cost model), not scored. The interim chop and zone corrected basis was not built (F7). Intraday drawdown: upper-bound method only (not shown). The fit window has 8 months of full composition: the minimum detectable differences are large (net MDE about 9,000 to 40,000 at TEST). All dates are reused: results are EXPLORATORY; no claim of an ideal portfolio.
Files (private staging, root volume): outputs/p9_roster/out/ (observed_FIT_VAL_rosters.csv, null_search_p_values.csv, TEST_scoring_all_frozen_rosters_v1.csv, TEST_controls_v1.csv, TEST_random_rosters_v1.csv, random_rosters_FIT_VAL.csv, per_book_descriptive_FIT_VAL_TEST_half_size_v1.csv, FROZEN_ALL_ROSTERS_v1.json) and code/.
