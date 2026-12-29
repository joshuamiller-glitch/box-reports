omitted: 12 of the 33 ON books without a per-signal ledger; benchmark B incomplete (no model components, no checklist); off-book voters kolnb07 / kolnh07 / kolnb04 enter only as engine standalone ledgers of unverified signal lists

# WAVE 4C: THE 29 BOOKS AT PRODUCTION LOTS AND THE SINGLE K1-K11 LEAD (version 1; EXPLORATORY; research only; points and contracts only; P1 shortlist candidate set; NO confirmatory freeze, nothing promoted)
STATED PLAINLY: the 8 deferred books (NP-MACD, NY-RETEST, NY-OPEN, kolnb07, kolnh07, kolnb04, konmd03, KO-NMU10) have UNVERIFIED signal lists and are HISTORY-SCREENED (selection date missing; history 2024-11-01 onward covers every window below, so no window is out-of-sample for them); they are in the exit analyst's chain engine, not regenerated. The confirmatory window 2026-10-17 to 2026-11-05 is untouched.
## Method
PRIMARY numbers are exact chain-engine runs of the exit analyst (v3.2-roll, E4 exit set; requests W4P_*; allocations f50 = E4-half rule, cap3 = Cap-3, prod = production lots; 21-book control = his acceptance run ACCEPT_21, equal to the dataset to the cent). Net is the engine's costed net (touch-based entry and exit costs). Net at 2x costs = net minus the engine's entry, exit, stop-shortfall and fee points once more (ESTIMATE). Closing drawdown = from daily net; MARKED INTRADAY drawdown = the engine's per-day lowest-minute worst equity against the running peak (his own marking, last-print basis; the front analyst's separate module for these two rosters is pending). Weeks end Friday (18:00 ET trading-day label). Windows: FIT 2024-11-01..2025-03-31; VAL 2025-04-08..2025-06-30; TEST 2025-07-08..2026-10-16; Y1 2024-11..2025-10; Y2 2025-11..2026-10 (the cap of 2026-10-16). A simplified additive method (dataset files for the 21 books plus the deferred books from the standalone ledgers, lots by rule) was run beside it for the random drop-8 and the live-cap check; it agrees with the engine within 1 to 4 percent on net (29 books TEST, E4-half: 102,128 against 102,909; Cap-3: 104,881 against 109,355).
## A. 29 books at production lots (no new sizing, no selection) against the 21-book control
E4-half rule (f50):
| roster | period | net | net_2x | ex5 | median_week | p10 | worst_week | losing_weeks | weeks | closing_dd | marked_intraday_dd |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 21 books (control, engine) | FIT | 20,026 | 16,448 | 9,163 | 877 | -1,222 | -2,598 | 6.00 | 23 | 4,722 | 5,513 |
| 29 books at production lots (engine) | FIT | 23,507 | 19,614 | 10,745 | 1,086 | -1,103 | -1,990 | 8.00 | 23 | 3,667 | 4,794 |
| MID: 21 + 4 cell-engine books (engine) | FIT | 24,673 | 20,997 | 12,862 | 1,024 | -1,223 | -2,417 | 7.00 | 23 | 3,965 | 5,058 |
| 21 books (control, engine) | VAL | 19,046 | 16,960 | 13,280 | 1,460 | 244 | -971 | 1.00 | 13 | 1,847 | 2,603 |
| 29 books at production lots (engine) | VAL | 17,314 | 14,901 | 10,488 | 807 | -44 | -668 | 2.00 | 13 | 1,912 | 3,084 |
| MID: 21 + 4 cell-engine books (engine) | VAL | 18,274 | 16,096 | 12,328 | 1,533 | 40 | -951 | 2.00 | 13 | 2,109 | 2,680 |
| 21 books (control, engine) | TEST | 84,492 | 71,638 | 47,329 | 1,290 | -1,054 | -3,883 | 16 | 67 | 5,178 | 6,868 |
| 29 books at production lots (engine) | TEST | 102,909 | 88,645 | 62,545 | 1,664 | -882 | -2,462 | 14 | 67 | 4,576 | 5,775 |
| MID: 21 + 4 cell-engine books (engine) | TEST | 90,565 | 77,291 | 52,847 | 1,309 | -1,034 | -3,910 | 15 | 67 | 4,887 | 6,519 |
| 21 books (control, engine) | Y1 2024-11..2025-10 | 52,148 | 43,323 | 25,846 | 1,008 | -987 | -2,598 | 14 | 53 | 4,722 | 5,513 |
| 29 books at production lots (engine) | Y1 2024-11..2025-10 | 59,373 | 49,635 | 29,166 | 1,004 | -807 | -1,990 | 12 | 53 | 3,667 | 4,794 |
| MID: 21 + 4 cell-engine books (engine) | Y1 2024-11..2025-10 | 59,356 | 50,253 | 31,691 | 1,149 | -951 | -2,417 | 15 | 53 | 3,965 | 5,058 |
| 21 books (control, engine) | Y2 2025-11..2026-10 | 75,421 | 65,294 | 46,149 | 1,710 | -836 | -3,883 | 9.00 | 50 | 5,178 | 6,868 |
| 29 books at production lots (engine) | Y2 2025-11..2026-10 | 88,629 | 77,300 | 57,255 | 1,824 | -801 | -2,462 | 11 | 50 | 4,576 | 5,775 |
| MID: 21 + 4 cell-engine books (engine) | Y2 2025-11..2026-10 | 78,857 | 68,388 | 49,540 | 1,765 | -840 | -3,910 | 9.00 | 50 | 4,887 | 6,519 |
Cap-3 rule:
| roster | period | net | net_2x | ex5 | median_week | p10 | worst_week | losing_weeks | weeks | closing_dd | marked_intraday_dd |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 21 books (control, engine) | FIT | 14,679 | 12,586 | 5,900 | 747 | -778 | -2,675 | 6.00 | 23 | 3,636 | 4,585 |
| 29 books at production lots (engine) | FIT | 18,511 | 15,999 | 7,480 | 1,000 | -1,011 | -2,131 | 8.00 | 23 | 3,577 | 4,436 |
| MID: 21 + 4 cell-engine books (engine) | FIT | 20,470 | 18,219 | 11,095 | 1,060 | -1,046 | -2,374 | 6.00 | 23 | 2,932 | 4,017 |
| 21 books (control, engine) | VAL | 15,919 | 14,523 | 10,652 | 976 | -325 | -848 | 2.00 | 13 | 1,424 | 2,359 |
| 29 books at production lots (engine) | VAL | 14,850 | 13,097 | 8,621 | 1,079 | -504 | -603 | 4.00 | 13 | 1,968 | 3,110 |
| MID: 21 + 4 cell-engine books (engine) | VAL | 14,780 | 13,280 | 9,240 | 947 | -348 | -866 | 3.00 | 13 | 1,661 | 2,495 |
| 21 books (control, engine) | TEST | 83,225 | 74,850 | 52,670 | 1,276 | -738 | -3,600 | 14 | 67 | 5,654 | 7,005 |
| 29 books at production lots (engine) | TEST | 109,355 | 99,183 | 72,940 | 1,813 | -419 | -2,046 | 8.00 | 67 | 5,325 | 6,657 |
| MID: 21 + 4 cell-engine books (engine) | TEST | 94,338 | 85,335 | 61,910 | 1,672 | -800 | -3,352 | 11 | 67 | 5,212 | 6,450 |
| 21 books (control, engine) | Y1 2024-11..2025-10 | 41,407 | 36,112 | 19,174 | 747 | -778 | -2,675 | 14 | 53 | 3,717 | 4,585 |
| 29 books at production lots (engine) | Y1 2024-11..2025-10 | 54,185 | 47,709 | 27,342 | 1,169 | -871 | -2,131 | 15 | 53 | 3,822 | 4,573 |
| MID: 21 + 4 cell-engine books (engine) | Y1 2024-11..2025-10 | 51,238 | 45,538 | 27,715 | 1,004 | -903 | -2,374 | 15 | 53 | 3,690 | 4,316 |
| 21 books (control, engine) | Y2 2025-11..2026-10 | 74,884 | 68,010 | 50,959 | 1,673 | -717 | -3,600 | 8.00 | 50 | 5,654 | 7,005 |
| 29 books at production lots (engine) | Y2 2025-11..2026-10 | 93,005 | 84,655 | 64,797 | 2,006 | 61 | -2,046 | 5.00 | 50 | 5,325 | 6,657 |
| MID: 21 + 4 cell-engine books (engine) | Y2 2025-11..2026-10 | 82,758 | 75,379 | 57,646 | 1,903 | -786 | -3,352 | 6.00 | 50 | 5,212 | 6,450 |
Full production lots (prod; no half, no cap):
| roster | period | net | net_2x | ex5 | median_week | p10 | worst_week | losing_weeks | weeks | closing_dd | marked_intraday_dd |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 21 books (control, engine) | TEST | 147,673 | 116,563 | 79,971 | 1,974 | -2,069 | -6,570 | 17 | 67 | 8,673 | 12,498 |
| 29 books at production lots (engine) | TEST | 164,291 | 131,144 | 92,648 | 2,579 | -1,914 | -5,113 | 14 | 67 | 8,922 | 11,346 |
| MID: 21 + 4 cell-engine books (engine) | TEST | 153,689 | 121,839 | 86,088 | 2,360 | -2,226 | -7,080 | 17 | 67 | 8,879 | 12,597 |
| 21 books (control, engine) | Y1 2024-11..2025-10 | 86,935 | 65,295 | 39,647 | 1,490 | -1,728 | -4,155 | 17 | 53 | 8,083 | 9,356 |
| 29 books at production lots (engine) | Y1 2024-11..2025-10 | 92,685 | 69,671 | 41,283 | 1,608 | -2,136 | -3,387 | 16 | 53 | 7,860 | 8,923 |
| MID: 21 + 4 cell-engine books (engine) | Y1 2024-11..2025-10 | 94,796 | 72,604 | 46,412 | 1,630 | -1,674 | -3,837 | 16 | 53 | 7,785 | 9,171 |
| 21 books (control, engine) | Y2 2025-11..2026-10 | 133,099 | 108,729 | 79,573 | 2,865 | -2,011 | -6,570 | 10 | 50 | 8,673 | 12,498 |
| 29 books at production lots (engine) | Y2 2025-11..2026-10 | 143,173 | 117,155 | 86,472 | 3,425 | -1,451 | -5,113 | 10 | 50 | 8,922 | 11,346 |
| MID: 21 + 4 cell-engine books (engine) | Y2 2025-11..2026-10 | 135,133 | 110,234 | 82,044 | 3,325 | -2,068 | -7,080 | 11 | 50 | 8,879 | 12,597 |
Reading: on TEST the 29 books beat the control on every row at both rules: E4-half net 102,909 against 84,492, median week 1,664 against 1,290, closing drawdown 4,576 against 5,178, marked intraday drawdown 5,775 against 6,868, worst week -2,462 against -3,883, net excluding the best 5 percent of days 62,545 against 47,329, net at 2x costs 88,645 against 71,638; Cap-3 net 109,355 against 83,225, median week 1,813 against 1,276, closing drawdown 5,325 against 5,654, marked 6,657 against 7,005, losing weeks 8 against 14 of 67. PER PERIOD (E4-half): FIT net 23,507 against 20,026, closing drawdown 3,667 against 4,722; VALIDATION (13 weeks, 2025-04..06) net 17,314 against 19,046, median week 807 against 1,460, closing drawdown 1,912 against 1,847: the 29 books are BEHIND the control on validation at both rules (Cap-3: net 14,850 against 15,919, closing drawdown 1,968 against 1,424); Y1 (2024-11..2025-10) net 59,373 against 52,148 with an equal median week (1,004 against 1,008); Y2 (2025-11..2026-10) net 88,629 against 75,421, median week 1,824 against 1,710. Cap-3: Y1 54,185 against 41,407, Y2 93,005 against 74,884. Full production lots (prod): TEST net 164,291 against 147,673 with closing drawdown 8,922 against 8,673 (about equal), marked intraday drawdown 11,346 against 12,498, worst week -5,113 against -6,570. So the advantage is largest in Y2 and the test window, smaller in Y1, and ABSENT on the 13-week validation window.

## A2. Leave-one-out and add-one at production lots (engine; TEST)
| roster | net | median_week | p10 | worst_week | losing_weeks | closing_dd | marked_intraday_dd |
|---|---|---|---|---|---|---|---|
| 21 books (control) | 84,492 | 1,290 | -1,054 | -3,883 | 16 | 5,178 | 6,868 |
| 29 books | 102,909 | 1,664 | -882 | -2,462 | 14 | 4,576 | 5,775 |
| 29 minus NP-MACD | 102,392 | 1,608 | -897 | -2,499 | 14 | 4,351 | 5,877 |
| 29 minus NY-RETEST | 101,171 | 1,676 | -950 | -2,933 | 14 | 4,497 | 5,784 |
| 29 minus NY-OPEN | 98,224 | 1,594 | -1,107 | -2,931 | 15 | 4,641 | 5,811 |
| 29 minus kolnb07 | 97,458 | 1,578 | -857 | -2,858 | 14 | 4,891 | 6,252 |
| 29 minus kolnh07 | 100,357 | 1,684 | -997 | -2,755 | 13 | 4,842 | 6,220 |
| 29 minus kolnb04 | 99,248 | 1,566 | -909 | -2,643 | 14 | 4,971 | 6,272 |
| 29 minus konmd03 | 102,605 | 1,632 | -1,023 | -2,274 | 13 | 4,469 | 5,669 |
| 29 minus KO-NMU10 | 99,405 | 1,550 | -857 | -2,189 | 14 | 4,442 | 5,642 |
| 21 plus NP-MACD only | 84,105 | 1,254 | -1,051 | -3,846 | 17 | 5,380 | 6,797 |
| 21 plus NY-RETEST only | 86,487 | 1,395 | -1,009 | -3,441 | 16 | 5,463 | 6,981 |
| 21 plus NY-OPEN only | 87,709 | 1,239 | -1,046 | -3,369 | 17 | 5,191 | 6,984 |
| 21 plus kolnb07 only | 86,992 | 1,342 | -1,083 | -3,380 | 16 | 4,623 | 6,428 |
| 21 plus kolnh07 only | 86,974 | 1,300 | -1,027 | -3,589 | 16 | 4,674 | 6,398 |
| 21 plus kolnb04 only | 87,276 | 1,378 | -1,073 | -3,683 | 16 | 4,806 | 6,489 |
| 21 plus konmd03 only | 84,246 | 1,450 | -1,041 | -4,131 | 15 | 5,416 | 7,138 |
| 21 plus KO-NMU10 only | 89,069 | 1,451 | -1,054 | -4,155 | 17 | 5,711 | 7,209 |
Cap-3 rule:
| roster | net | median_week | p10 | worst_week | losing_weeks | closing_dd | marked_intraday_dd |
|---|---|---|---|---|---|---|---|
| 21 books (control) | 83,225 | 1,276 | -738 | -3,600 | 14 | 5,654 | 7,005 |
| 29 books | 109,355 | 1,813 | -419 | -2,046 | 8 | 5,325 | 6,657 |
| 29 minus NP-MACD | 108,118 | 1,769 | -475 | -2,511 | 9 | 5,100 | 6,578 |
| 29 minus NY-RETEST | 107,023 | 1,862 | -672 | -2,275 | 8 | 5,235 | 6,657 |
| 29 minus NY-OPEN | 102,413 | 1,895 | -755 | -2,071 | 13 | 4,916 | 6,248 |
| 29 minus kolnb07 | 104,585 | 1,733 | -423 | -2,411 | 10 | 5,928 | 7,232 |
| 29 minus kolnh07 | 102,615 | 1,594 | -280 | -2,346 | 8 | 5,550 | 6,789 |
| 29 minus kolnb04 | 106,168 | 1,796 | -467 | -2,104 | 8 | 5,780 | 7,048 |
| 29 minus konmd03 | 108,549 | 1,757 | -646 | -1,983 | 10 | 5,227 | 6,499 |
| 29 minus KO-NMU10 | 103,989 | 1,697 | -381 | -2,283 | 8 | 5,011 | 6,403 |
| 21 plus NP-MACD only | 83,749 | 1,209 | -798 | -3,563 | 14 | 5,827 | 7,091 |
| 21 plus NY-RETEST only | 85,685 | 1,234 | -616 | -3,270 | 12 | 5,927 | 7,157 |
| 21 plus NY-OPEN only | 87,782 | 1,345 | -552 | -3,265 | 13 | 6,021 | 7,623 |
| 21 plus kolnb07 only | 87,882 | 1,309 | -649 | -2,988 | 15 | 5,073 | 6,278 |
| 21 plus kolnh07 only | 86,554 | 1,368 | -658 | -3,071 | 15 | 5,141 | 6,354 |
| 21 plus kolnb04 only | 85,276 | 1,230 | -790 | -3,400 | 14 | 5,040 | 6,370 |
| 21 plus konmd03 only | 82,684 | 1,420 | -750 | -3,808 | 12 | 5,902 | 7,216 |
| 21 plus KO-NMU10 only | 89,086 | 1,460 | -818 | -3,872 | 14 | 6,008 | 7,359 |
Reading: every leave-one-out roster stays above the 21-book control on net and on worst week; no single deferred book carries the gain (removing any one costs 0.3k to 5.5k of net at E4-half); one-at-a-time additions to the 21 give only -0.4k to +4.6k (E4-half), so the gain of all eight (+18.4k) is more than the sum of the parts: the books interact inside the chain stack. kolnb07 (-5.5k) and NY-OPEN (-4.7k) are the largest leave-one-out losses at E4-half; kolnb07, kolnh07 and kolnb04 each lower closing drawdown when added alone (4,623, 4,674 and 4,806 against 5,178).
## A3. Random drop-8 at production lots (300 random 21-of-29 rosters; simplified additive method; share of random rosters BELOW the 29 in brackets)
E4-half rule:
| period | 29 net (share of random below) | median week | closing dd | worst week | net ex best 5% | random median net / closing dd |
|---|---|---|---|---|---|---|
| FIT | 23,343 (1.00) | 984 (0.85) | 3,918 (0.82) | -2,144 (0.18) | 11,378 (0.98) | 17,084 / 3,191 |
| VAL | 21,806 (1.00) | 1,911 (1.00) | 1,872 (0.79) | -285 (0.66) | 14,807 (0.99) | 15,805 / 1,651 |
| TEST | 102,128 (1.00) | 1,513 (1.00) | 4,211 (0.75) | -2,862 (0.22) | 63,077 (1.00) | 74,152 / 3,599 |
| Y1 2024-11..2025-10 | 63,524 (1.00) | 1,406 (1.00) | 3,918 (0.81) | -2,144 (0.19) | 33,902 (1.00) | 45,989 / 3,299 |
| Y2 2025-11..2026-10 | 88,692 (1.00) | 1,856 (1.00) | 4,211 (0.75) | -2,862 (0.22) | 58,340 (1.00) | 64,482 / 3,573 |
Cap-3 rule:
| period | 29 net (share of random below) | median week | closing dd | worst week | net ex best 5% | random median net / closing dd |
|---|---|---|---|---|---|---|
| FIT | 18,699 (1.00) | 1,211 (1.00) | 3,059 (0.74) | -1,862 (0.32) | 8,456 (0.94) | 13,558 / 2,694 |
| VAL | 18,876 (1.00) | 1,128 (0.82) | 1,645 (0.87) | -204 (0.79) | 12,181 (0.99) | 13,641 / 1,431 |
| TEST | 104,881 (1.00) | 1,581 (1.00) | 4,666 (0.82) | -2,158 (0.45) | 69,841 (1.00) | 76,941 / 3,868 |
| Y1 2024-11..2025-10 | 54,698 (1.00) | 1,155 (1.00) | 3,487 (0.77) | -1,862 (0.34) | 28,376 (1.00) | 39,429 / 3,030 |
| Y2 2025-11..2026-10 | 91,429 (1.00) | 1,908 (1.00) | 4,666 (0.82) | -2,158 (0.45) | 64,097 (1.00) | 67,064 / 3,868 |
The 29 books beat all random 21-of-29 rosters on net and median week (they hold more books), have a closing drawdown above about 75 to 82 percent of them, and a worst week better than 20 to 45 percent: the gain is not a drawdown reduction against equal-size random sets; it is more net per unit of drawdown.
## A4. Whole-contract and live-cap feasibility (simplified method, TEST window, all 29 books)
| rule | peak stop points | peak gross contracts | entries (all) | rejected by caps 16 / 1,300 |
|---|---|---|---|---|
| half | 1,530 | 22 | 18477 | 39 |
| cap3 | 1,660 | 18 | 18469 | 16 |
At production lots (E4-half and Cap-3) every sized order is a whole contract (production lots are integers). Peak open gross contracts exceed the live cap of 16 (22 and 18) and the stop points exceed 1,300 (1,530 and 1,660) at some moments; sequential admission at the caps rejects 39 of 18,477 entries (E4-half) and 16 of 18,469 (Cap-3), 0.2 and 0.1 percent; the net effect of those rejections is not computed.
## B. The single K1-K11 lead (bare exits, Cap-3 budget, 11 books at equal risk g 2.6)
Members: AS-RSI, KO-NPA04, NP-DOW, NY-EMA, kolnb09, konmc01, NY-RETEST, kolnh07, kolnb04, konmd03, KO-NMU10. It FAILED validation; it passes K1-K11 on TEST only; 5 of its 11 books are deferred (57 percent of TEST net). Per period at g 2.6 (simplified method):
| period | net | median week | closing dd | worst week | losing weeks | ex best 5% | net 2x costs |
|---|---|---|---|---|---|---|---|
| FIT | 33,357 | 1,689 | 3,825 | -2,769 | 5 of 23 | 20,153 | 27,033 |
| VAL | 22,042 | 1,948 | 3,447 | -1,454 | 4 of 13 | 11,955 | 18,516 |
| TEST | 117,551 | 1,636 | 4,221 | -3,237 | 12 of 67 | 67,712 | 96,029 |
| Y1 2024-11..2025-10 | 90,257 | 1,870 | 4,018 | -3,237 | 12 of 53 | 51,345 | 74,244 |
| Y2 2025-11..2026-10 | 92,902 | 1,681 | 4,221 | -2,126 | 7 of 50 | 54,560 | 76,876 |
g sensitivity (fixed g; TEST):
| g | peak stop pts (budget 1,480) | net | median week | closing dd | worst week | ex best 5% | net 2x costs |
|---|---|---|---|---|---|---|---|
| 1.50 | 930 | 82,658 | 1,162 | 2,798 | -1,918 | 50,041 | 71,638 |
| 1.70 | 960 | 85,054 | 1,313 | 2,934 | -2,256 | 50,778 | 72,368 |
| 2.00 | 1,130 | 97,457 | 1,400 | 3,377 | -2,504 | 57,209 | 82,030 |
| 2.20 | 1,280 | 104,372 | 1,405 | 3,531 | -2,669 | 61,891 | 87,695 |
| 2.50 | 1,400 | 115,438 | 1,583 | 4,214 | -3,096 | 67,528 | 95,022 |
| 2.70 | 1,510 | 118,755 | 1,629 | 4,472 | -3,379 | 67,700 | 96,686 |
| 3.00 | 1,720 | 133,820 | 1,766 | 4,838 | -3,441 | 77,741 | 109,045 |
| 3.20 | 1,830 | 137,077 | 1,862 | 5,099 | -3,639 | 77,981 | 111,154 |
| 3.50 | 1,890 | 145,231 | 1,871 | 5,298 | -3,619 | 83,344 | 117,288 |
| 3.70 | 2,030 | 155,224 | 1,963 | 5,564 | -3,658 | 88,755 | 124,448 |
| 4.00 | 2,150 | 160,697 | 2,043 | 5,633 | -3,601 | 93,106 | 129,546 |
Above g about 2.6 the roster exceeds the Cap-3 exposure budget; net and drawdown rise together with g; at g 2.0 net is 97,457 with closing drawdown 3,377 (budget not binding).
Leave-one-out of its 11 books and single-book neighbours (each rematched on TEST; "pass" = K1-K11 on TEST):
| roster | g | net | median week | closing dd | ex best 5% | K1-K11 on TEST | violated |
|---|---|---|---|---|---|---|---|
| LEAD minus AS-RSI | 2.6 | 105,091 | 1,387 | 4,839 | 57,855 | fail | K6,K11 |
| LEAD minus KO-NPA04 | 2.6 | 114,785 | 1,570 | 4,323 | 66,663 | fail | K11 |
| LEAD minus NP-DOW | 2.6 | 112,423 | 1,738 | 5,030 | 65,307 | fail | K3,K6 |
| LEAD minus NY-EMA | 3.6 | 137,550 | 2,003 | 5,523 | 81,040 | pass |  |
| LEAD minus kolnb09 | 2.6 | 105,389 | 1,566 | 5,134 | 58,686 | pass |  |
| LEAD minus konmc01 | 3.0 | 118,235 | 1,726 | 4,935 | 64,646 | fail | K3,K11 |
| LEAD minus NY-RETEST | 2.9 | 108,615 | 1,693 | 4,185 | 64,003 | fail | K3,K11 |
| LEAD minus kolnh07 | 2.6 | 106,225 | 1,555 | 4,075 | 59,059 | fail | K11 |
| LEAD minus kolnb04 | 2.6 | 112,298 | 1,530 | 4,467 | 63,039 | fail | K6 |
| LEAD minus konmd03 | 2.6 | 103,213 | 1,225 | 3,840 | 56,061 | fail | K11 |
| LEAD minus KO-NMU10 | 3.6 | 120,642 | 1,517 | 5,318 | 61,282 | fail | K3,K6,K11 |
| LEAD plus AS-FLOW | 2.6 | 124,115 | 1,769 | 6,580 | 64,903 | fail | K2,K3,K6 |
| LEAD plus AS-PNF | 2.6 | 120,609 | 1,514 | 5,428 | 69,068 | pass |  |
| LEAD plus KO-FADE | 2.6 | 127,958 | 1,883 | 5,027 | 76,096 | fail | K6 |
| LEAD plus KO-FIB | 2.6 | 119,484 | 1,433 | 7,311 | 55,038 | fail | K2,K6,K11 |
| LEAD plus KO-NK2 | 2.6 | 122,251 | 1,802 | 4,612 | 72,350 | fail | K6,K11 |
| LEAD plus KO-V3B16 | 2.6 | 123,430 | 1,657 | 5,128 | 72,291 | fail | K3 |
| LEAD plus LO-BOND | 2.6 | 122,084 | 1,604 | 5,038 | 69,092 | fail | K3,K6 |
| LEAD plus LO-CRUDE | 2.6 | 125,139 | 1,599 | 4,438 | 74,645 | pass |  |
| LEAD plus NP-BOND | 2.6 | 121,566 | 1,679 | 4,568 | 70,591 | fail | K3 |
| LEAD plus NP-DELTA | 2.6 | 120,819 | 1,649 | 5,717 | 68,337 | fail | K3,K6,K11 |
| LEAD plus NY-BOLL | 2.1 | 103,528 | 1,406 | 3,879 | 60,486 | pass |  |
| LEAD plus NY-FIB | 2.1 | 116,212 | 1,785 | 4,076 | 71,918 | fail | K6 |
| LEAD plus NY-NODE | 2.6 | 131,602 | 1,922 | 4,459 | 79,607 | fail | K6 |
| LEAD plus NY-OFI | 2.1 | 107,894 | 1,693 | 3,933 | 59,115 | pass |  |
| LEAD plus konma04 | 2.1 | 110,132 | 1,689 | 3,517 | 66,204 | pass |  |
| LEAD plus NP-MACD | 2.6 | 117,671 | 1,755 | 4,960 | 66,080 | fail | K3,K11 |
| LEAD plus NY-OPEN | 2.1 | 105,776 | 1,571 | 3,620 | 63,070 | pass |  |
| LEAD plus kolnb07 | 2.6 | 129,978 | 1,982 | 7,148 | 66,257 | fail | K2,K6,K11 |
2 of 11 leave-one-out rosters and 6 of 18 single-addition neighbours pass: the pass is a knife edge between neighbours, not a stable optimum.
## C. Mid option: 21 books plus the four cell-engine books (kolnh07, kolnb04, konmd03, KO-NMU10) at production lots (engine rows above)
TEST: E4-half net 90,565 against 84,492, median week 1,309 against 1,290, closing drawdown 4,887 against 5,178, marked 6,519 against 6,868, worst week -3,910 against -3,883; Cap-3 net 94,338 against 83,225, median week 1,672 against 1,276, closing 5,212 against 5,654, worst week -3,352 against -3,600. The mid option gets part of the net gain and almost none of the tail improvement; the full 29 books have the better worst week and losing-week count.
## D. Marked drawdown
Engine marking is in every row above. The front analyst's module (trade-level marking of the two rosters) has the parquets (wave4/marking/, hashes sent) and has not delivered; rows will be updated, not replaced.
## E. Hand-off
Both rosters were handed to the compute analyst for the complementary null (WAVE4C_HANDOFF_GRID_v1.json sha256 8535a7fca824370ac7de8b270273342d4ce7670e6a623e21f14ecddc9780986d). Not yet applied: null and Benjamini-Hochberg for this family, D9 cost convention for the deferred books.
Files (p9_roster/out): w4_engine_rows_v1.csv, w4_prodlots_rows_v1.csv, w4_prodlots_random_drop8_v1.csv, w4_lead_stress_v1.csv; code w4_engine_rows.py, w4_prodlots.py, w4_lead.py.
