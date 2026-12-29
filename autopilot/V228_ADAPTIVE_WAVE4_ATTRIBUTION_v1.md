omitted: 12 of the 33 ON books without a per-signal ledger; benchmark B incomplete (no model components, no checklist); off-book voters kolnb07 / kolnh07 / kolnb04 enter only as lab-ledger PROXY streams

# WAVE 4 ATTRIBUTION TABLE (version 1; EXPLORATORY; research only; points and contracts only): sizing rule versus book set versus selection
Same windows (FIT 2024-11-01 to 2025-03-31, VAL 2025-04-08 to 2025-06-30, TEST 2025-07-08 to 2026-10-16), same matched peak stop exposure (budget = peak of the control row of the same window), exit style E4 here (bare and production reconstruction rows are in the CSV). g = roster factor of the equal-initial-risk rule (contracts = clamp(round(g x 140.6 / stop), 1 to 15)). Marked intraday drawdown: NOT AVAILABLE yet (closing drawdown only). The 8 deferred books are lab-ledger PROXY streams (historic prequalified lab trades, not the original signal generator, screened by D9 on this history).
Rows: (c) the dataset control row; (a) all 29 books, equal risk, no selection; (b) all 21 books, equal risk; (e) the 11-book roster chosen on FIT (equal risk); (d) 300 random 11-book rosters from the 29 (median, 5th and 95th percentile of each column); (f) the chain books of the selected roster (9 of its 11) at the PRODUCTION allocation scaled to the budget through the whole-contract ladder; (f2) all 21 books at the production allocation through the same ladder; (f3) the same 9 chain books at equal risk. The ladder rows (f, f2) use the whole-contract rounding of the library and sit below the budget (ladder factor shown in the g column, not g), so (f2) is NOT identical to the dataset control (c).
## TEST, E4-half budget
| row | g | peak | net | median_week | p10 | share_weeks_pos | dd | worst_week | w5 | ex5 | net_2x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| (c) control E4_half_size_f50 (production allocation, all 21) | n/a | 1,370 | 84,939 | 1,382 | -1,054 | 0.76 | 5,125 | -3,883 | -3,883 | 47,655 | n/a |
| (a) all 29 books, equal initial risk, no selection | 1.00 | 1,210 | 115,236 | 1,517 | -675 | 0.85 | 4,249 | -2,727 | -3,331 | 75,005 | 92,005 |
| (b) all 21 books, equal initial risk, no deferred | 1.20 | 1,180 | 86,149 | 1,425 | -1,464 | 0.78 | 7,099 | -4,440 | -4,853 | 46,267 | 69,995 |
| (e) selected 11 books, equal initial risk | 2.30 | 1,280 | 86,584 | 1,428 | -868 | 0.75 | 4,231 | -2,650 | -2,832 | 50,902 | 73,490 |
| (d) 300 random 11-book rosters from the 29 books, equal initial risk: median | 2.10 | 1,308 | 86,905 | 1,304 | -1,345 | 0.73 | 6,632 | -4,145 | -5,252 | 41,220 | 60,848 |
| (d) 300 random 11-book rosters from the 29 books, equal initial risk: 5th pct | 1.40 | 1,080 | 64,846 | 873 | -2,668 | 0.66 | 3,597 | -8,123 | -9,881 | 21,396 | 40,344 |
| (d) 300 random 11-book rosters from the 29 books, equal initial risk: 95th pct | 3.10 | 1,370 | 114,963 | 1,778 | -479 | 0.82 | 12,706 | -2,211 | -2,864 | 59,779 | 79,571 |
| (f) selected books that are chain books (9 of 11), production allocation scaled to the budget | 1.20 | 1,360 | 70,846 | 1,265 | -1,122 | 0.69 | 4,990 | -3,530 | -3,530 | 35,687 | 58,693 |
| (f2) all 21 books production allocation scaled to the budget (control family) | 0.45 | 1,230 | 69,979 | 1,064 | -914 | 0.72 | 4,097 | -3,214 | -3,214 | 38,869 | 61,311 |
| (f3) the same 9 chain books, equal initial risk | 3.10 | 1,300 | 84,843 | 1,443 | -1,190 | 0.70 | 5,555 | -2,890 | -3,006 | 43,265 | 68,423 |
## TEST, Cap-3 budget
| row | g | peak | net | median_week | p10 | share_weeks_pos | dd | worst_week | w5 | ex5 | net_2x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| (c) control E4_cap3 (production allocation, all 21) | n/a | 1,480 | 83,940 | 1,276 | -738 | 0.79 | 5,311 | -3,600 | -3,824 | 53,145 | n/a |
| (a) all 29 books, equal initial risk, no selection | 1.20 | 1,420 | 138,681 | 2,109 | -873 | 0.84 | 5,507 | -3,274 | -4,232 | 87,641 | 106,993 |
| (b) all 21 books, equal initial risk, no deferred | 1.20 | 1,180 | 86,149 | 1,425 | -1,464 | 0.78 | 7,099 | -4,440 | -4,853 | 46,267 | 69,995 |
| (e) selected 11 books, equal initial risk | 2.70 | 1,480 | 98,222 | 1,593 | -1,056 | 0.76 | 5,289 | -3,317 | -3,357 | 56,443 | 81,482 |
| (d) 300 random 11-book rosters from the 29 books, equal initial risk: median | 2.60 | 1,440 | 95,091 | 1,446 | -1,532 | 0.73 | 7,543 | -4,757 | -5,980 | 43,208 | 64,223 |
| (d) 300 random 11-book rosters from the 29 books, equal initial risk: 5th pct | 1.90 | 1,310 | 71,671 | 956 | -2,994 | 0.66 | 4,001 | -9,308 | -11,049 | 20,296 | 42,907 |
| (d) 300 random 11-book rosters from the 29 books, equal initial risk: 95th pct | 3.60 | 1,480 | 125,094 | 1,967 | -642 | 0.81 | 14,330 | -2,617 | -3,153 | 62,908 | 83,891 |
| (f) selected books that are chain books (9 of 11), production allocation scaled to the budget | 1.35 | 1,455 | 77,301 | 1,166 | -1,242 | 0.69 | 6,039 | -4,025 | -4,025 | 38,353 | 62,562 |
| (f2) all 21 books production allocation scaled to the budget (control family) | 0.60 | 1,460 | 90,724 | 1,304 | -1,286 | 0.72 | 5,132 | -3,967 | -3,967 | 50,292 | 77,262 |
| (f3) the same 9 chain books, equal initial risk | 3.60 | 1,440 | 93,101 | 1,551 | -1,278 | 0.70 | 6,752 | -3,375 | -3,405 | 47,482 | 74,147 |
## VALIDATION, E4-half budget
| row | g | peak | net | median_week | p10 | share_weeks_pos | dd | worst_week | w5 | ex5 | net_2x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| (c) control E4_half_size_f50 (production allocation, all 21) | n/a | 1,280 | 19,046 | 1,460 | 244 | 0.92 | 1,847 | -971 | -971 | 13,280 | n/a |
| (a) all 29 books, equal initial risk, no selection | 1.20 | 1,185 | 22,772 | 1,803 | -180 | 0.85 | 3,011 | -1,821 | -2,908 | 13,551 | 17,217 |
| (b) all 21 books, equal initial risk, no deferred | 1.20 | 900 | 17,445 | 1,724 | -563 | 0.69 | 2,664 | -1,323 | -1,708 | 11,639 | 14,909 |
| (e) selected 11 books, equal initial risk | 2.90 | 1,240 | 18,142 | 1,452 | -569 | 0.77 | 5,195 | -3,025 | -3,601 | 9,799 | 14,765 |
| (d) 300 random 11-book rosters from the 29 books, equal initial risk: median | 2.10 | 1,230 | 14,011 | 973 | -868 | 0.69 | 3,730 | -2,104 | -2,920 | 6,736 | 9,655 |
| (d) 300 random 11-book rosters from the 29 books, equal initial risk: 5th pct | 1.90 | 1,050 | 5,021 | 20 | -2,245 | 0.54 | 2,295 | -4,258 | -5,602 | -1,071 | 612 |
| (d) 300 random 11-book rosters from the 29 books, equal initial risk: 95th pct | 2.90 | 1,275 | 25,430 | 2,030 | 70 | 0.85 | 7,011 | -611 | -1,450 | 16,433 | 19,925 |
| (f) selected books that are chain books (9 of 11), production allocation scaled to the budget | 0.80 | 1,140 | 8,651 | 788 | -321 | 0.69 | 2,965 | -2,098 | -2,098 | 5,218 | 7,604 |
| (f2) all 21 books production allocation scaled to the budget (control family) | 0.45 | 1,110 | 14,521 | 1,147 | -102 | 0.77 | 1,626 | -532 | -532 | 9,965 | 13,293 |
| (f3) the same 9 chain books, equal initial risk | 2.90 | 1,180 | 13,435 | 1,530 | -512 | 0.77 | 5,429 | -3,622 | -3,622 | 8,193 | 10,794 |
## VALIDATION, Cap-3 budget
| row | g | peak | net | median_week | p10 | share_weeks_pos | dd | worst_week | w5 | ex5 | net_2x |
|---|---|---|---|---|---|---|---|---|---|---|---|
| (c) control E4_cap3 (production allocation, all 21) | n/a | 1,380 | 15,919 | 976 | -325 | 0.85 | 1,424 | -848 | -848 | 10,652 | n/a |
| (a) all 29 books, equal initial risk, no selection | 1.20 | 1,185 | 22,772 | 1,803 | -180 | 0.85 | 3,011 | -1,821 | -2,908 | 13,551 | 17,217 |
| (b) all 21 books, equal initial risk, no deferred | 1.40 | 1,300 | 19,583 | 2,099 | -794 | 0.69 | 3,133 | -1,461 | -1,894 | 12,790 | 16,632 |
| (e) selected 11 books, equal initial risk | 3.20 | 1,380 | 19,948 | 1,597 | -519 | 0.77 | 5,987 | -3,525 | -3,908 | 11,034 | 16,361 |
| (d) 300 random 11-book rosters from the 29 books, equal initial risk: median | 2.30 | 1,340 | 15,375 | 1,042 | -906 | 0.69 | 4,028 | -2,223 | -3,148 | 7,272 | 10,373 |
| (d) 300 random 11-book rosters from the 29 books, equal initial risk: 5th pct | 1.90 | 1,215 | 5,728 | 50 | -2,461 | 0.54 | 2,381 | -4,676 | -5,899 | -1,306 | 344 |
| (d) 300 random 11-book rosters from the 29 books, equal initial risk: 95th pct | 3.20 | 1,380 | 27,228 | 2,187 | 71 | 0.92 | 7,477 | -676 | -1,511 | 17,235 | 20,639 |
| (f) selected books that are chain books (9 of 11), production allocation scaled to the budget | 0.90 | 1,320 | 10,611 | 1,053 | -301 | 0.69 | 3,413 | -2,376 | -2,376 | 6,763 | 9,296 |
| (f2) all 21 books production allocation scaled to the budget (control family) | 0.45 | 1,110 | 14,521 | 1,147 | -102 | 0.77 | 1,626 | -532 | -532 | 9,965 | 13,293 |
| (f3) the same 9 chain books, equal initial risk | 3.20 | 1,380 | 13,972 | 1,589 | -560 | 0.77 | 6,199 | -4,221 | -4,221 | 8,484 | 11,197 |
FIT rows and the bare and production-reconstruction styles: out/w4_attribution_table_v1.csv.
## Attribution (TEST, E4-half budget; the Cap-3 budget gives the same direction)
1. SIZING RULE alone (21 books, same set): equal risk (b) against the dataset control (c): net 86,149 against 84,939 (+1,210), median week 1,425 against 1,382 (+43), closing drawdown 7,099 against 5,125 (+1,974), 10th-percentile week -1,464 against -1,054, worst week -4,440 against -3,883. Against the ladder-matched production allocation (f2) the same set gains net (+16,170) and median week (+361) but also drawdown (+3,003) and worst week (-1,226). So equal-risk sizing does NOT beat the production allocation on drawdown at matched exposure; it moves exposure toward high-stop books and lifts net, with a worse tail. The earlier statement that the lift is mainly the sizing was too strong for the controls: for the 21 books it is not.
2. BOOK SET (adding the 8 deferred PROXY books at equal risk): (a) against (b): net 115,236 against 86,149 (+29,087), median week 1,517 against 1,425, closing drawdown 4,249 against 7,099, 10th-percentile week -675 against -1,464, net excluding best 5 percent of days 75,005 against 46,267. This is the largest single effect, and it rests on proxy lab ledgers of one kind (history-screened); it is the finding to check first with the exit analyst's standalone ledgers.
3. SELECTION (e) against (a): the 11-book roster has net 86,584 against 115,236 and median week 1,428 against 1,517: selecting 11 of 29 on FIT does worse than all 29. Against 300 random 11-book rosters (median: net 86,905, median week 1,304, drawdown 6,632) it is better on median week and drawdown but not on net. So the selection adds a little over random sets of its size and nothing over taking all 29.
## What the production allocation rule is, against g x 140.6 / stop
Production: per book a base lot count (a build default per book) times the chain layers (late-entry, chop, zone half or skip, caps, clips, stack rules), whole lots in the ledger; E4-half scales the lots by 0.5, Cap-3 caps each trade at 3 contracts. Equal risk: the same initial stop risk for every trade (g x 140.6 points) whatever the book. Per book, mean TEST contracts and risk per trade (contracts x stop points):
| book | stop pts | production mean lots after chain (TEST) | contracts at the matched ladder row | equal-risk contracts at g 1.0 | production risk per trade (contracts x stop) | equal-risk per trade |
|---|---|---|---|---|---|---|
| AS-FLOW | 60 | 2.0 | 1.0 | 2 | 120 | 120 |
| AS-PNF | 45 | 3.2 | 1.4 | 3 | 142 | 135 |
| AS-RSI | 60 | 4.7 | 1.9 | 2 | 281 | 120 |
| KO-FADE | 60 | 3.9 | 1.6 | 2 | 231 | 120 |
| KO-FIB | 30 | 9.0 | 3.9 | 5 | 270 | 150 |
| KO-NK2 | 120 | 2.5 | 1.1 | 1 | 302 | 120 |
| KO-NPA04 | 25 | 11.6 | 5.3 | 6 | 291 | 150 |
| KO-V3B16 | 60 | 5.5 | 2.3 | 2 | 328 | 120 |
| LO-BOND | 120 | 2.9 | 1.2 | 1 | 348 | 120 |
| LO-CRUDE | 90 | 4.6 | 2.3 | 2 | 413 | 180 |
| NP-BOND | 120 | 2.0 | 1.0 | 1 | 242 | 120 |
| NP-DELTA | 60 | 3.7 | 1.5 | 2 | 219 | 120 |
| NP-DOW | 80 | 3.3 | 1.3 | 2 | 262 | 160 |
| NY-BOLL | 120 | 2.3 | 1.2 | 1 | 276 | 120 |
| NY-EMA | 80 | 3.4 | 1.5 | 2 | 271 | 160 |
| NY-FIB | 120 | 2.4 | 1.2 | 1 | 290 | 120 |
| NY-NODE | 90 | 3.0 | 1.4 | 2 | 270 | 180 |
| NY-OFI | 60 | 4.9 | 2.1 | 2 | 296 | 120 |
| kolnb09 | 60 | 3.2 | 1.3 | 2 | 192 | 120 |
| konma04 | 60 | 4.6 | 1.9 | 2 | 275 | 120 |
| konmc01 | 120 | 2.2 | 1.1 | 1 | 262 | 120 |
Production risk per trade ranges from about 120 to 290 points across books (mean 266); equal risk at g 1.0 is 70 to 140. The production allocation leans to short-stop books (KO-NPA04, KO-FIB) and keeps wide-stop books small.
## Limits
Exposure matching is by peak stop exposure of the roster, with whole-contract rounding; proxy ledgers (deferred books) cost-modelled by the lab and screened by D9; no null, BH or complementary null applied to this table; marked drawdown pending. Files: out/w4_attribution_table_v1.csv, out/w4_per_book_contracts_v1.csv, code/w4_attrib.py.
