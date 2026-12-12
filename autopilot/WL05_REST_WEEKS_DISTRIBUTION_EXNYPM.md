# WL05 REST-WEEKS DISTRIBUTION, WORST 32-WEEK WINDOWS, AND THE CAP'S WEEKLY COST (EX-NYPM, 12 Dec 2026; EXGATE_WL05_weekly_124_v1.csv: weekly base (cap-10k cell), wl05, delta, uncapped_K1_base, in_32_weeks; NODE and DELTA 124 weeks, OFI and DOW 120, BOLL 49 weeks with trades; rest = weeks not in the 32 tested; exact engine; description)

## A. THE REST WEEKS (the 92 weeks outside the 32 tested)
| book | rest weeks | rest sum | positive / negative / zero weeks | share positive | median winning / losing week | best 3 weeks (date: $) | worst 3 weeks | top-3 weeks / rest sum |
|---|---|---|---|---|---|---|---|---|
| NP-DELTA | 92 | +5980 | 50 / 38 / 4 | 54% | +1155 / -1285 | 20260608 +4910; 20260427 +3940; 20260824 +3140 | 20260309 -4790; 20260126 -4080; 20260706 -3160 | 201% |
| NP-DOW | 91 | -6460 | 47 / 44 / 0 | 52% | +710 / -892 | 20260216 +4930; 20260511 +4020; 20260720 +2975 | 20250707 -5455; 20250113 -4195; 20240812 -3925 | n.a. (rest sum <= 0) |
| NY-BOLL | 31 | -1515 | 15 / 15 / 1 | 48% | +175 / -340 | 20260216 +2665; 20260309 +2315; 20260525 +2265 | 20260413 -2595; 20260720 -2535; 20260330 -2275 | n.a. (rest sum <= 0) |
| NY-NODE | 92 | +22837 | 44 / 47 / 1 | 48% | +1695 / -1000 | 20260105 +7100; 20240715 +7025; 20251201 +6490 | 20260209 -7990; 20240819 -6714; 20241118 -6229 | 90% |
| NY-OFI | 91 | +13681 | 43 / 47 / 1 | 47% | +1230 / -1040 | 20250224 +8370; 20260309 +7670; 20260511 +6490 | 20260413 -5200; 20260209 -3820; 20240909 -3800 | 165% |

## B. WORST AND BEST 32-WEEK CONTIGUOUS WINDOW WITH DATES (sliding by one calendar week; the file rows are weeks with trades: 124 weeks NODE / DELTA, 120 OFI / DOW)
| book | windows | worst window (dates): sum | best window (dates): sum | median | windows negative | the 32 tested weeks |
|---|---|---|---|---|---|---|
| NY-NODE | 93 | 20240729 to 20250303: -8383 | 20260504 to 20261207: +25320 | +11805 | 5 of 93 (5%) | +30755 |
| NY-OFI | 89 | 20250901 to 20260504: -14290 | 20260309 to 20261012: +34320 | +7171 | 22 of 89 (25%) | +25810 |
| NP-DELTA | 93 | 20251215 to 20260720: -5330 | 20260406 to 20261109: +14560 | +5160 | 21 of 93 (23%) | +6820 |
| NP-DOW | 89 | 20250224 to 20250929: -17770 | 20260216 to 20260921: +32210 | -5510 | 51 of 89 (57%) | +10911 |

## C. THE CAP'S WEEKLY INCOME EFFECT (column base = cap-10k cell; uncapped_K1_base = the same books without the cap; weeks with trades; a negative number = what the cap gives up)
| book | weeks | base (cap 10k) 124 w | uncapped K1 | cap effect (cap - uncapped) | per week | weeks the cap helps / costs | worst 32-week window of the cap effect (dates) | best | median |
|---|---|---|---|---|---|---|---|---|---|
| NP-DELTA | 124 | +36264 | +92510 | -56246 | -454 | 63 / 61 | 20250707 to 20260309: -79651 | +45290 | +1250 |
| NP-DOW | 120 | +136134 | +384491 | -248357 | -2070 | 53 / 67 | 20241014 to 20250519: -149875 | +8597 | -54049 |
| NY-BOLL | 49 | +99253 | +151773 | -52520 | -1072 | 14 / 35 | 20260105 to 20260810: -49388 | -33850 | -40006 |
| NY-NODE | 124 | +297517 | +999381 | -701864 | -5660 | 57 / 67 | 20260420 to 20261123: -397119 | +60084 | -184005 |
| NY-OFI | 120 | +119449 | +138339 | -18890 | -157 | 61 / 59 | 20250602 to 20260202: -24022 | +16961 | -2462 |
| FIVE BOOKS POOLED | 124 | +688617 | +1766494 | -1077877 | -8693 | 51 / 73 | 20260504 to 20261207: -549221 | +62598 | -277781 |

READ (EX-NYPM): (A) in the rest 92 weeks WL05 is positive in only 48 percent of the weeks on NODE (44 of 92), 47 percent on OFI, 54 percent on DELTA and about half on DOW / BOLL: it is a few-big-weeks piece: the three best rest weeks are 90 percent of the NODE rest sum, 165 percent of the OFI rest sum and 201 percent of the DELTA rest sum (the other weeks net to zero or negative). (B) the worst contiguous 32-week window is -8,383 on NODE (29 Jul 2024 - 3 Mar 2025; 5 percent of the windows negative) and -14,290 on OFI (1 Sep 2025 - 4 May 2026; 25 percent negative); the best is +25,320 (NODE, 4 May - 7 Dec 2026) and +34,320 (OFI, 9 Mar - 12 Oct 2026): the tested 32 weeks (+30,755 / +25,810) are above the median window (+11,805 / +7,171). DOW is negative in 57 percent of its windows. (C) THE CAP gives up income against the UNCAPPED engine (K1) in most weeks: over 124 weeks the five books keep +688.6k at the cap against +1,766.5k uncapped (the cap gives up 1,077.9k, -8.7k a week; 39 percent kept); NODE keeps 30 percent (+297.5k vs +999.4k), DOW 35 percent, BOLL 65 percent, DELTA 39 percent, OFI 86 percent; the cap helps (beats uncapped) in only 51 of 124 weeks; the worst 32-week window of the cap's cost on the five books is -549.2k (4 May - 7 Dec 2026: the recent regime of big winners) and the median 32-week window -277.8k: THE CAP IS EXPENSIVE IN INCOME on NODE / DOW / DELTA; its benefit is the worst day and the biggest loss (see the ladder / replay), which this weekly file does not show.