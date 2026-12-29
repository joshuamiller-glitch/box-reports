omitted: 12 of the 33 ON books without a per-signal ledger; benchmark B incomplete (no model components, no checklist); off-book voters kolnb07 / kolnh07 / kolnb04 enter only as engine standalone ledgers of unverified signal lists

# WAVE 4B: THE 29-BOOK ROSTER ON THE EXIT ANALYST'S ENGINE LEDGERS (version 1; EXPLORATORY; research only; points and contracts only)
STATED PLAINLY: the 8 deferred books (NP-MACD, NY-RETEST, NY-OPEN, kolnb07, kolnh07, kolnb04, konmd03, KO-NMU10) are now run through the chain engine standalone (ledger file trades_standalone_*_v3_2_roll, manifest cbe9f1d3...), but their SIGNAL LISTS ARE STILL UNVERIFIED (kolnb07 is ledger-only; kolnh07, kolnb04, konmd03, KO-NMU10 are cell-engine lists from pack titles; NP-MACD, NY-RETEST, NY-OPEN are lab-cell ledgers) and HISTORY-SCREENED (selection date missing; history 2024-11-01 onward covers all three windows, so none is out-of-sample for them). Each ledger came from a standalone run (stack gates of a single book, a few signals blocked: KO-NMU10 13 of 301). Procedure unchanged (18b93865...); engine pool store sha256 33e045a0...; freeze of the books-only search on the engine pool (18 candidates) sha256 49514dbef1a7a95eac642111d0bf52a74bbd96f746813ef49d5ba8f4dd2a62d7, hashed BEFORE TEST; TEST scored once (out file 874fea9a...). Confirmatory window NOT opened; no confirmatory freeze. Marked intraday drawdown: NOT AVAILABLE.
## 1. All 29 books equal risk against 21 books and the controls (E4 style; matched exposure; engine ledgers), E4-half budget
| row | window | g | peak | net | median_week | p10 | dd | worst_week | ex5 | net_2x | ctrl_net | ctrl_mw | ctrl_dd |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 21 books | FIT | 1.40 | 1,320 | 21,295 | 1,234 | -2,099 | 7,676 | -5,003 | 7,519 | 16,267 | 20,026 | 877 | 4,722 |
| ALL 29 | FIT | 1.20 | 1,305 | 29,319 | 1,993 | -1,964 | 4,269 | -2,790 | 12,510 | 22,940 | 20,026 | 877 | 4,722 |
| 21 books | VAL | 1.20 | 900 | 17,445 | 1,724 | -563 | 2,664 | -1,323 | 11,639 | 14,909 | 19,046 | 1,460 | 1,847 |
| ALL 29 | VAL | 1.20 | 1,240 | 23,665 | 1,495 | 260 | 3,296 | -1,475 | 14,205 | 19,494 | 19,046 | 1,460 | 1,847 |
| 21 books | TEST | 1.20 | 1,180 | 86,149 | 1,425 | -1,464 | 7,099 | -4,440 | 46,267 | 69,995 | 84,939 | 1,382 | 5,125 |
| ALL 29 | TEST | 1.00 | 1,210 | 112,565 | 1,601 | -723 | 4,478 | -2,884 | 70,777 | 95,240 | 84,939 | 1,382 | 5,125 |
Cap-3 budget:
| row | window | g | peak | net | median_week | p10 | dd | worst_week | ex5 | net_2x | ctrl_net | ctrl_mw | ctrl_dd |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 21 books | FIT | 1.40 | 1,320 | 21,295 | 1,234 | -2,099 | 7,676 | -5,003 | 7,519 | 16,267 | 14,679 | 747 | 3,636 |
| ALL 29 | FIT | 1.20 | 1,305 | 29,319 | 1,993 | -1,964 | 4,269 | -2,790 | 12,510 | 22,940 | 14,679 | 747 | 3,636 |
| 21 books | VAL | 1.40 | 1,300 | 19,583 | 2,099 | -794 | 3,133 | -1,461 | 12,790 | 16,632 | 15,919 | 976 | 1,424 |
| ALL 29 | VAL | 1.20 | 1,240 | 23,665 | 1,495 | 260 | 3,296 | -1,475 | 14,205 | 19,494 | 15,919 | 976 | 1,424 |
| 21 books | TEST | 1.20 | 1,180 | 86,149 | 1,425 | -1,464 | 7,099 | -4,440 | 46,267 | 69,995 | 83,940 | 1,276 | 5,311 |
| ALL 29 | TEST | 1.20 | 1,420 | 135,604 | 2,134 | -1,062 | 5,817 | -3,414 | 82,687 | 111,256 | 83,940 | 1,276 | 5,311 |
SHIFT against the proxy-ledger numbers (TEST, E4-half): all 29 net 112,565 against 115,236 (-2.7k), median week 1,601 against 1,517, closing drawdown 4,479 against 4,249, net excluding best 5 percent 70,777 against 75,005, 10th-percentile week -723 against -675, net at 2x costs 95,240 against 92,005. VALIDATION: net 23,665 against 22,772, median week 1,495 against 1,803, closing drawdown 3,296 against 3,011 (the control is 1,847). FIT: net 29,319 against 30,774. The engine ledgers CONFIRM the proxy result within a few percent; they do not remove the history-screening or the unverified signals.
## 2. Leave-one-out and add-one (TEST, E4-half; engine against proxy)
| row | net (engine) | net (proxy) | median week (engine) | median week (proxy) | closing DD (engine) | closing DD (proxy) |
|---|---|---|---|---|---|---|
| ALL 29 | 112,565 | 115,236 | 1,601 | 1,517 | 4,478 | 4,249 |
| 21 books | 86,149 | 86,149 | 1,425 | 1,425 | 7,099 | 7,099 |
| 29 minus NP-MACD | 112,332 | 114,991 | 1,590 | 1,710 | 4,773 | 4,368 |
| 21 plus NP-MACD only | 86,382 | 86,394 | 1,166 | 1,201 | 7,164 | 7,161 |
| 29 minus NY-RETEST | 126,221 | 128,564 | 2,203 | 2,290 | 6,115 | 5,083 |
| 21 plus NY-RETEST only | 95,533 | 96,267 | 1,438 | 1,438 | 6,629 | 6,987 |
| 29 minus NY-OPEN | 132,075 | 135,118 | 2,137 | 2,308 | 5,834 | 5,523 |
| 21 plus NY-OPEN only | 89,679 | 89,712 | 1,429 | 1,430 | 6,792 | 6,635 |
| 29 minus kolnb07 | 105,591 | 105,988 | 1,530 | 1,649 | 5,035 | 4,639 |
| 21 plus kolnb07 only | 94,195 | 96,922 | 1,674 | 1,680 | 5,812 | 5,286 |
| 29 minus kolnh07 | 108,448 | 110,643 | 1,550 | 1,520 | 4,995 | 4,358 |
| 21 plus kolnh07 only | 92,173 | 92,886 | 1,476 | 1,476 | 5,912 | 5,915 |
| 29 minus kolnb04 | 110,764 | 112,857 | 1,600 | 1,504 | 4,797 | 4,188 |
| 21 plus kolnb04 only | 87,950 | 88,527 | 1,578 | 1,587 | 6,784 | 6,781 |
| 29 minus konmd03 | 103,348 | 107,112 | 1,329 | 1,490 | 4,332 | 4,096 |
| 21 plus konmd03 only | 97,151 | 95,797 | 1,585 | 1,600 | 7,573 | 7,612 |
| 29 minus KO-NMU10 | 126,167 | 129,610 | 1,885 | 1,876 | 5,812 | 5,500 |
| 21 plus KO-NMU10 only | 95,587 | 95,220 | 1,348 | 1,347 | 7,470 | 7,471 |
| 21 plus 4 cell-engine books | 114,413 | 113,983 | 2,125 | 2,057 | 6,373 | 6,410 |
| 21 plus 4 proxy-grade books | 107,341 | 110,847 | 1,334 | 1,389 | 5,823 | 5,413 |
| 21 plus kolnb07 + KO-NMU10 | 103,633 | 105,993 | 1,714 | 1,777 | 6,294 | 5,758 |
## 3. Random drop-8: 300 random 21-of-29 rosters, equal risk (engine ledgers)
Half budget:
| window | metric | all29 | rand_p5 | rand_median | rand_p95 | all29_rank_share_below |
|---|---|---|---|---|---|---|
| VAL | net | 23,665 | 11,808 | 18,342 | 26,050 | 0.87 |
| VAL | median_week | 1,495 | 587 | 1,331 | 2,173 | 0.65 |
| VAL | dd | 3,296 | 1,875 | 2,874 | 4,468 | 0.67 |
| VAL | ex5 | 14,205 | 4,468 | 10,617 | 17,129 | 0.80 |
| VAL | worst_week | -1,475 | -2,376 | -1,257 | -130 | 0.39 |
| VAL | p10 | 260 | -979 | -109 | 441 | 0.87 |
| TEST | net | 112,565 | 87,031 | 101,828 | 126,915 | 0.80 |
| TEST | median_week | 1,601 | 1,178 | 1,483 | 1,927 | 0.68 |
| TEST | dd | 4,478 | 3,504 | 5,501 | 7,685 | 0.26 |
| TEST | ex5 | 70,777 | 47,627 | 58,463 | 75,149 | 0.88 |
| TEST | worst_week | -2,884 | -4,724 | -3,154 | -2,228 | 0.62 |
| TEST | p10 | -723 | -1,434 | -750 | -308 | 0.54 |
Cap-3 budget:
| window | metric | all29 | rand_p5 | rand_median | rand_p95 | all29_rank_share_below |
|---|---|---|---|---|---|---|
| VAL | net | 23,665 | 12,169 | 19,582 | 26,826 | 0.79 |
| VAL | median_week | 1,495 | 677 | 1,373 | 2,292 | 0.61 |
| VAL | dd | 3,296 | 2,072 | 3,077 | 4,657 | 0.59 |
| VAL | ex5 | 14,205 | 4,739 | 11,158 | 17,811 | 0.76 |
| VAL | worst_week | -1,475 | -2,533 | -1,432 | -283 | 0.47 |
| VAL | p10 | 260 | -1,118 | -125 | 398 | 0.87 |
| TEST | net | 135,604 | 92,710 | 114,616 | 143,799 | 0.85 |
| TEST | median_week | 2,134 | 1,220 | 1,655 | 2,223 | 0.92 |
| TEST | dd | 5,817 | 3,795 | 6,011 | 9,163 | 0.44 |
| TEST | ex5 | 82,687 | 50,687 | 65,575 | 84,823 | 0.91 |
| TEST | worst_week | -3,414 | -5,450 | -3,447 | -2,385 | 0.52 |
| TEST | p10 | -1,062 | -1,735 | -799 | -336 | 0.29 |
(rank_share_below = share of random rosters with a lower value than the full 29.)
## 4. Books-only wave-4 search on the 29 engine-ledger pool (methods A and B, six tracks)
R per track: method A 111 to 443 evaluations, method B (300 restarts) 141,000 to 154,000. Same constraints K1 to K11, same procedure. FIT-best rosters fail VALIDATION in all but one candidate (production reconstruction, Cap-3 budget, 11 books: validation choice). TEST scoring of the 18 frozen candidates (control = same style and budget row):
| style | budget | role | n | FIT_median_week | VAL_median_week | TEST_median_week | TEST_ctrl_median_week | TEST_dd | TEST_ctrl_dd | TEST_net | TEST_ctrl_net | TEST_ex5 | TEST_ctrl_ex5 | TEST_net_2x | TEST_viol | TEST_random300_pct_of_median_week |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| E4 | cap3 | no VAL candidate | 12 | 2,239 | 2,387 | 1,732 | 1,276 | 6,400 | 5,311 | 116,981 | 83,940 | 66,645 | 53,145 | 94,709 | K2,K3,K4,K6 | 0.88 |
| E4 | cap3 | method A final | 2.00 | 430 | 0.00 | 534 | 1,276 | 3,565 | 5,311 | 29,507 | 83,940 | 12,586 | 53,145 | 27,645 | K1_under,K3,K4,K6,K11 | 0.84 |
| E4 | cap3 | best FIT S | 10 | 2,565 | 256 | 1,758 | 1,276 | 11,623 | 5,311 | 103,335 | 83,940 | 45,434 | 53,145 | 74,114 | K2,K3,K4,K6,K11 | 0.89 |
| E4 | half | no VAL candidate | 12 | 1,633 | 2,611 | 1,253 | 1,382 | 6,561 | 5,125 | 112,746 | 84,939 | 63,860 | 47,655 | 93,782 | K2,K4,K5,K6,K11 | 0.45 |
| E4 | half | method A final | 7.00 | 2,223 | 298 | 1,209 | 1,382 | 5,642 | 5,125 | 79,520 | 84,939 | 29,915 | 47,655 | 52,071 | K2,K3,K6,K11 | 0.71 |
| E4 | half | best FIT S | 10 | 3,000 | 616 | 2,204 | 1,382 | 8,087 | 5,125 | 128,543 | 84,939 | 60,219 | 47,655 | 92,362 | K2,K3,K6,K11 | 1.00 |
| bare | cap3 | no VAL candidate | 11 | 1,689 | 2,028 | 1,636 | 1,351 | 4,221 | 6,286 | 117,551 | 81,305 | 67,712 | 50,583 | 96,029 | none | 0.83 |
| bare | cap3 | method A final | 8.00 | 2,165 | 1,082 | 1,549 | 1,351 | 9,914 | 6,286 | 87,034 | 81,305 | 42,834 | 50,583 | 71,541 | K2,K3,K4,K6,K11 | 0.89 |
| bare | cap3 | best FIT S | 10 | 2,517 | 145 | 1,519 | 1,351 | 7,497 | 6,286 | 84,048 | 81,305 | 40,788 | 50,583 | 66,098 | K2,K3,K6,K11 | 0.76 |
| bare | half | no VAL candidate | 12 | 2,351 | 2,018 | 1,898 | 1,179 | 4,502 | 5,959 | 117,265 | 81,536 | 69,280 | 44,105 | 95,068 | K3,K6 | 0.97 |
| bare | half | method A final | 10 | 1,726 | 833 | 1,035 | 1,179 | 9,339 | 5,959 | 71,659 | 81,536 | 39,444 | 44,105 | 65,422 | K2,K3,K5,K6 | 0.28 |
| bare | half | best FIT S | 7.00 | 2,949 | 752 | 1,441 | 1,179 | 8,665 | 5,959 | 107,810 | 81,536 | 53,133 | 44,105 | 79,645 | K2,K3,K5,K6,K11 | 0.90 |
| prod | cap3 | validation choice | 11 | 508 | 179 | 627 | 500 | 3,192 | 2,191 | 36,967 | 32,702 | 17,288 | 14,408 | 30,227 | K2,K3,K4,K5,K6 | 0.76 |
| prod | cap3 | method A final | 3.00 | 330 | 21 | 71 | 500 | 8,274 | 2,191 | 1,066 | 32,702 | -13,525 | 14,408 | -6,188 | K2,K3,K4,K5,K6,K7,K8,K11 | 0.27 |
| prod | cap3 | best FIT S | 11 | 1,182 | -833 | 229 | 500 | 4,851 | 2,191 | 32,416 | 32,702 | 5,545 | 14,408 | 21,395 | K2,K3,K4,K5,K6,K11 | 0.14 |
| prod | half | no VAL candidate | 10 | 900 | 619 | 747 | 586 | 3,990 | 4,536 | 52,091 | 27,254 | 24,635 | 8,584 | 45,011 | K3,K6 | 0.96 |
| prod | half | method A final | 4.00 | 416 | -5.81 | 254 | 586 | 2,807 | 4,536 | 16,890 | 27,254 | 3,064 | 8,584 | 13,351 | K3,K6 | 0.56 |
| prod | half | best FIT S | 5.00 | 1,263 | -375 | 525 | 586 | 11,237 | 4,536 | 38,600 | 27,254 | 6,322 | 8,584 | 30,739 | K2,K3,K4,K5,K6,K11 | 0.84 |

One frozen candidate meets K1 to K11 on TEST: bare exit style, Cap-3 budget, 11 books (AS-RSI, KO-NPA04, NP-DOW, NY-EMA, kolnb09, konmc01, NY-RETEST, kolnh07, kolnb04, konmd03, KO-NMU10; g 2.6): TEST net 117,551 against 81,305, median week 1,636 against 1,351, closing drawdown 4,221 against 6,286, net excluding best 5 percent 67,712 against 50,583, net at 2x costs 96,029, worst week -3,237; it failed validation (K2, K3, K4, K5, K6, K11), so it is NOT a validation candidate and not a result of the procedure; 57 percent of its TEST net comes from the 5 deferred books in it (history-screened, unverified signals); percentile among 300 random same-size rosters on TEST median week 0.83. It is named here as a lead to examine, not a roster to confirm.
## 5. Live-cap feasibility of the 29-book roster (engine ledgers, TEST window)
| budget | g | peak stop points | control peak | peak gross contracts | entries | rejected by caps 16 / 1,300 | share |
|---|---|---|---|---|---|---|---|
| half | 1.0 | 1,210 | 1,370 | 23 | 11484 | 28 | 0.002 |
| cap3 | 1.2 | 1,420 | 1,480 | 29 | 11484 | 154 | 0.013 |
The E4-half roster sits at 1,210 stop points but 23 gross contracts at peak (cap 16); sequential admission at the caps rejects 0.2 percent of entries; the Cap-3-budget roster exceeds both caps at peak (29 contracts, 1,420 points).
## 6. D8 production lots against equal risk on the same ledgers (E4 style, matched exposure through the whole-contract ladder; E4-half budget)
| row | window | ladder | peak | net | median_week | p10 | dd | worst_week | ex5 | net_2x |
|---|---|---|---|---|---|---|---|---|---|---|
| production lots, all 21 | FIT | 0.55 | 1,350 | 20,501 | 1,165 | -1,300 | 4,105 | -2,239 | 9,308 | 16,928 |
| production lots, all 29 (8 engine ledgers) | FIT | 0.40 | 1,320 | 19,681 | 968 | -883 | 2,658 | -1,282 | 10,248 | 17,177 |
| production lots, all 21 | VAL | 0.45 | 1,110 | 14,521 | 1,147 | -102 | 1,626 | -532 | 9,965 | 13,293 |
| production lots, all 29 (8 engine ledgers) | VAL | 0.45 | 1,210 | 17,361 | 1,103 | 36 | 1,796 | -61 | 11,766 | 15,923 |
| production lots, all 21 | TEST | 0.45 | 1,230 | 69,979 | 1,064 | -914 | 4,097 | -3,214 | 38,869 | 61,311 |
| production lots, all 29 (8 engine ledgers) | TEST | 0.45 | 1,350 | 85,169 | 1,410 | -559 | 3,468 | -2,400 | 51,863 | 75,500 |
Reading (TEST): at matched exposure the 29 books at PRODUCTION LOTS give net 85,169, median week 1,410, closing drawdown 3,468, worst week -2,400, against the dataset control 84,939 / 1,382 / 5,125 / -3,883: adding the 8 books at production lots keeps net and cuts drawdown by a third; equal-risk sizing of the same 29 gives net 112,565, median week 1,601 but closing drawdown 4,479 and worst week -2,884: more net and median week, a larger drawdown and tail than production lots. So both sizing rules improve on the control; production lots win on drawdown, equal risk on net. (The ladder rows are scaled production lots, whole-contract rounding; the Cap-3 comparison reuses the same uncapped ladder and is not shown separately.)
## Not done
Marked intraday drawdown; null and Benjamini-Hochberg for this family; compute analyst's complementary null on this pool; seeds 101 to 300 of the full-pool method B are not folded in (full pool already fails TEST); D9-convention costs; confirmatory freeze (none: no roster clears validation and test).
Files (p9_roster/out): w4_stress29_eng_v1.csv, w4_random_drop8_eng_v1.csv, w4_livecap_29_eng_*_v1.csv, w4_prod29_eng_v1.csv, w4_candidates_FIT_VAL_eng.csv, w4_TEST_scoring_frozen_eng_v1.csv; code w4_prep2.py, w4_collect_eng.py, w4_test_eng.py, w4_prod29.py.
