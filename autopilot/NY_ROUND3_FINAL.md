# NY ROUND 3 FINAL (EX-NYPM, 12 Dec 2026): THE FINAL NY BASE BUILD, trade by trade. Research only; recorded price tape (path level), not exact fills.
**DRAWDOWN CAVEAT (12 Dec, EX-NYPM, after the engine ranking check, autopilot/EXNYPM_vs_exact_ranking.md): EVERY DRAWDOWN / FALL NUMBER IN THIS FILE THAT IS A GAIN BEYOND THE FLAT CAP (the asymmetric cap, the tightening, T2, the day-state forms) IS AN UPPER BOUND (TAPE); THE EXACT ENGINE DOES NOT CONFIRM PIECE-ON-TOP-OF-THE-CAP DRAWDOWN GAINS ON NY. WHAT STANDS: the cap itself (the exact engine: NY AM fall 81 vs 124 bare, NY PM 63 vs 167), the worst-day statements, the income statements. No sentence below promises a drawdown gain from the asymmetric cap, T2 or a day-state form beyond the flat cap without this label.**
BASE BUILD = asymmetric cap (10,000 dollars of risk per entry, 5,000 once the NY books' fully closed result of the trading day is at or below minus 10,000, AM and PM together, reset 23:00Z) + the optional stop-to-entry (+1 point at best >= T/3) on NY-OFI and NY-NODE only. NO PM step-in. Relay brackets (NP-DOW stop 80 / ref 40, NP-BOND 120 / ref 120), live-like trailing exit on NY-OFI, NY-NODE, NP-DOW, NP-BOND (inferred from the live fills). "Before" = plan lots (live lots for the live fills), no cap; dollars are for the lots shown.

## 1. THE 20 MOST-CHANGED TRADES EACH WAY

### UNSELECTED 1 Nov - 9 Dec (506 entries, plan lots before): build made the trade BETTER (top 20)

| ET entry | book | side | lots before -> after | before $ | base $ | change $ | note |
|---|---|---|---|---|---|---|---|
| 03 Dec 10:33 | NY-NODE | L | 18 -> 5 | -32400 | +75 | +32475 | T2  |
| 18 Nov 09:50 | NY-NODE | S | 18 -> 5 | -32400 | +75 | +32475 | T2  |
| 18 Nov 10:21 | NY-NODE | L | 18 -> 5 | -32400 | +75 | +32475 | T2  |
| 13 Nov 09:35 | NY-NODE | L | 18 -> 5 | -32400 | +75 | +32475 | T2  |
| 19 Nov 11:09 | NY-NODE | S | 18 -> 5 | -32400 | +75 | +32475 | T2  |
| 24 Nov 10:00 | NY-NODE | L | 18 -> 5 | -32400 | +75 | +32475 | T2  |
| 27 Nov 11:19 | NY-NODE | S | 18 -> 5 | -32400 | +75 | +32475 | T2  |
| 04 Dec 09:50 | NY-NODE | S | 18 -> 5 | -32400 | +75 | +32475 | T2  |
| 13 Nov 09:46 | NY-NODE | L | 18 -> 5 | -32400 | +75 | +32475 | T2  |
| 18 Nov 11:09 | NY-NODE | L | 18 -> 5 | -32400 | +75 | +32475 | T2  |
| 08 Dec 11:06 | NY-NODE | S | 18 -> 5 | -32400 | +75 | +32475 | T2  |
| 08 Dec 09:31 | NY-NODE | S | 18 -> 5 | -32400 | +75 | +32475 | T2  |
| 06 Nov 10:36 | NY-NODE | S | 18 -> 2 | -32400 | +30 | +32430 | T2 tight  |
| 09 Dec 10:51 | NY-NODE | L | 18 -> 2 | -32400 | +30 | +32430 | T2 tight  |
| 19 Nov 10:44 | NY-NODE | L | 18 -> 2 | -32400 | +30 | +32430 | T2 tight  |
| 19 Nov 10:05 | NY-NODE | L | 18 -> 2 | -32400 | -3600 | +28800 | tight  |
| 03 Dec 10:39 | NY-NODE | S | 18 -> 2 | -32400 | -3600 | +28800 | tight  |
| 19 Nov 10:35 | NY-NODE | L | 18 -> 2 | -32400 | -3600 | +28800 | tight  |
| 19 Nov 11:53 | NY-NODE | S | 18 -> 2 | -32400 | -3600 | +28800 | tight  |
| 06 Nov 11:21 | NY-NODE | S | 18 -> 2 | -32400 | -3600 | +28800 | tight  |

### UNSELECTED 1 Nov - 9 Dec (506 entries, plan lots before): build made the trade WORSE (top 20)

| ET entry | book | side | lots before -> after | before $ | base $ | change $ | note |
|---|---|---|---|---|---|---|---|
| 23 Nov 09:38 | NY-NODE | S | 18 -> 5 | +55400 | +75 | -55325 | T2  |
| 18 Nov 09:56 | NY-NODE | L | 18 -> 5 | +43407 | +75 | -43332 | T2  |
| 12 Nov 09:35 | NY-NODE | L | 18 -> 5 | +32350 | +75 | -32275 | T2  |
| 19 Nov 11:52 | NY-NODE | S | 18 -> 2 | +33228 | +3692 | -29536 | tight  |
| 12 Nov 10:52 | NY-NODE | L | 18 -> 5 | +36738 | +10205 | -26533 |  |
| 23 Nov 09:51 | NY-NODE | S | 18 -> 5 | +25448 | +75 | -25372 | T2  |
| 09 Nov 10:15 | NY-OFI | L | 9 -> 8 | +23258 | +120 | -23138 | T2  |
| 02 Dec 11:08 | NY-NODE | S | 18 -> 5 | +20124 | +75 | -20049 | T2  |
| 09 Dec 09:35 | NY-NODE | L | 18 -> 5 | +19773 | +75 | -19698 | T2  |
| 19 Nov 10:51 | NY-NODE | L | 18 -> 2 | +18603 | +30 | -18573 | T2 tight  |
| 12 Nov 11:01 | NY-NODE | L | 18 -> 5 | +25272 | +7020 | -18252 |  |
| 19 Nov 11:06 | NY-NODE | S | 18 -> 5 | +18194 | +75 | -18118 | T2  |
| 13 Nov 10:00 | NY-NODE | S | 18 -> 5 | +23459 | +6516 | -16942 |  |
| 10 Nov 10:18 | NY-NODE | S | 18 -> 5 | +16906 | +75 | -16832 | T2  |
| 09 Dec 15:57 | NP-DELTA | L | 18 -> 4 | +21600 | +4800 | -16800 | tight  |
| 08 Dec 14:37 | NP-DELTA | L | 18 -> 4 | +21600 | +4800 | -16800 | tight  |
| 02 Dec 13:40 | NP-DELTA | L | 18 -> 4 | +21600 | +4800 | -16800 | tight  |
| 03 Dec 14:52 | NP-DELTA | L | 18 -> 4 | +21600 | +4800 | -16800 | tight  |
| 24 Nov 14:36 | NP-DELTA | S | 18 -> 4 | +21600 | +4800 | -16800 | tight  |
| 02 Dec 12:17 | NP-DELTA | L | 18 -> 4 | +21600 | +4800 | -16800 | tight  |

Total change on this window: -200092 dollars over 506 trades (153 better, 278 worse).

### LIVE FILLS 23 Nov - 11 Dec (179 fills, the live lots before, real exits): build made the trade BETTER (top 20)

| ET entry | book | side | lots before -> after | before $ | base $ | change $ | note |
|---|---|---|---|---|---|---|---|
| 10 Dec 10:05 | NY-NODE | L | 18 -> 5 | -32839 | +75 | +32914 | T2  |
| 27 Nov 11:20 | NY-NODE | S | 18 -> 5 | -32699 | +75 | +32774 | T2  |
| 10 Dec 10:11 | NY-NODE | S | 18 -> 5 | -32400 | +75 | +32475 | T2  |
| 03 Dec 13:00 | NP-DOW | L | 18 -> 3 | -29041 | -4840 | +24201 | tight  |
| 11 Dec 09:57 | konmc01 | L | 12 -> 2 | -28980 | -4830 | +24150 | tight  |
| 10 Dec 10:13 | NY-NODE | L | 18 -> 5 | -32760 | -9100 | +23660 |  |
| 10 Dec 10:39 | NY-NODE | S | 18 -> 5 | -32641 | -9067 | +23574 |  |
| 11 Dec 09:34 | NY-NODE | L | 18 -> 5 | -32609 | -9058 | +23551 |  |
| 02 Dec 11:28 | NY-NODE | S | 18 -> 5 | -19379 | +75 | +19454 | T2  |
| 24 Nov 12:30 | NP-DOW | S | 18 -> 6 | -29041 | -9680 | +19361 |  |
| 30 Nov 12:00 | NP-DOW | S | 18 -> 6 | -28937 | -9646 | +19291 |  |
| 10 Dec 11:56 | NY-NODE | L | 18 -> 5 | -15534 | +75 | +15609 | T2  |
| 24 Nov 13:30 | NP-DELTA | L | 18 -> 8 | -21751 | -9667 | +12084 |  |
| 11 Dec 11:35 | NY-NODE | L | 18 -> 2 | -12701 | -1411 | +11290 | tight  |
| 30 Nov 11:39 | NY-OFI | S | 9 -> 8 | -10868 | +120 | +10988 | T2  |
| 10 Dec 15:48 | NP-DELTA | L | 18 -> 8 | -11160 | -4960 | +6200 |  |
| 11 Dec 11:32 | NY-OFI | L | 9 -> 4 | -11030 | -4902 | +6128 | tight  |
| 11 Dec 11:04 | NY-OFI | S | 9 -> 4 | -10944 | -4864 | +6080 | tight  |
| 11 Dec 15:39 | NP-DELTA | L | 18 -> 4 | -7560 | -1680 | +5880 | tight  |
| 11 Dec 11:37 | NY-FIB | L | 6 -> 2 | -8500 | -2833 | +5666 | tight  |

### LIVE FILLS 23 Nov - 11 Dec (179 fills, the live lots before, real exits): build made the trade WORSE (top 20)

| ET entry | book | side | lots before -> after | before $ | base $ | change $ | note |
|---|---|---|---|---|---|---|---|
| 24 Nov 15:40 | NP-DELTA | L | 18 -> 4 | +21629 | +4806 | -16822 | tight  |
| 24 Nov 14:36 | NP-DELTA | S | 18 -> 4 | +21600 | +4800 | -16800 | tight  |
| 11 Dec 14:01 | NP-DELTA | S | 18 -> 4 | +18450 | +4100 | -14350 | tight  |
| 10 Dec 11:33 | NY-NODE | S | 18 -> 5 | +13446 | +75 | -13371 | T2  |
| 03 Dec 15:33 | NP-BOND | S | 12 -> 2 | +15300 | +2550 | -12750 | tight  |
| 03 Dec 15:02 | NP-BOND | L | 12 -> 2 | +15180 | +2530 | -12650 | tight  |
| 10 Dec 13:01 | NP-DELTA | S | 18 -> 8 | +21622 | +9610 | -12012 |  |
| 25 Nov 13:00 | NP-DOW | L | 18 -> 3 | +14400 | +2400 | -12000 | tight  |
| 02 Dec 11:08 | NY-NODE | S | 18 -> 5 | +11851 | +75 | -11776 | T2  |
| 27 Nov 10:40 | NY-NODE | L | 18 -> 5 | +10800 | +75 | -10725 | T2  |
| 10 Dec 10:02 | NY-NODE | S | 18 -> 5 | +13824 | +3840 | -9984 |  |
| 11 Dec 09:30 | NY-NODE | S | 18 -> 5 | +10058 | +75 | -9983 | T2  |
| 11 Dec 15:31 | NP-DELTA | L | 18 -> 4 | +12352 | +2745 | -9607 | tight  |
| 10 Dec 09:30 | konmc01 | L | 12 -> 4 | +14390 | +4797 | -9594 |  |
| 04 Dec 09:45 | konmc01 | S | 12 -> 4 | +14371 | +4790 | -9581 |  |
| 10 Dec 10:09 | NY-NODE | S | 18 -> 5 | +12161 | +3378 | -8783 |  |
| 10 Dec 09:32 | NY-NODE | L | 18 -> 5 | +11930 | +3314 | -8616 |  |
| 10 Dec 09:35 | NY-NODE | L | 18 -> 5 | +11340 | +3150 | -8190 |  |
| 27 Nov 09:35 | NY-NODE | S | 18 -> 5 | +10829 | +3008 | -7821 |  |
| 27 Nov 09:30 | NY-NODE | S | 18 -> 5 | +10800 | +3000 | -7800 |  |

Total change on this window: -90728 dollars over 179 trades (40 better, 112 worse).

## 2. TRADES WHERE THE BUILD DID SOMETHING A PROFESSIONAL WOULD CALL WRONG (12 months, 6,654 entries, plan lots)

A. WINNER CUT SHORT: 3512 trades won at plan lots and made less under the build: 689 because the stop-to-entry scratched them early (cost -6333603 dollars), 2823 only because the cap made them smaller (cost -17830851; the price of the cap, not a mistake of timing). Of the cap-sized ones 640 were taken on a TIGHT day (cost -5296940).

Top 10 winners cut short by dollars (the stop-to-entry scratched a winner, or the cap made it smaller):

| ET entry | book | side | lots before -> after | before $ | base $ | change $ | note |
|---|---|---|---|---|---|---|---|
| 12 Feb 10:00 | NY-NODE | S | 18 -> 5 | +111780 | +75 | -111705 | T2  |
| 03 Sep 10:21 | NY-NODE | L | 18 -> 5 | +69480 | +75 | -69405 | T2  |
| 27 Oct 10:34 | NY-NODE | L | 18 -> 2 | +65790 | +30 | -65760 | T2 tight  |
| 23 Nov 09:38 | NY-NODE | S | 18 -> 5 | +55400 | +75 | -55325 | T2  |
| 09 Jun 10:44 | NY-NODE | S | 18 -> 5 | +51129 | +75 | -51054 | T2  |
| 27 Jul 10:23 | NY-NODE | S | 18 -> 5 | +67918 | +18866 | -49052 |  |
| 21 Jan 13:12 | NP-BOND | L | 12 -> 4 | +73395 | +24465 | -48930 |  |
| 26 Feb 10:02 | NY-NODE | S | 18 -> 5 | +65754 | +18265 | -47489 |  |
| 18 Nov 09:56 | NY-NODE | L | 18 -> 5 | +43407 | +75 | -43332 | T2  |
| 03 Jun 09:36 | NY-NODE | S | 18 -> 5 | +42062 | +75 | -41987 | T2  |

B. ADD INTO A LOSS: 0 by construction: the PM step-in is OFF in the base build; no entry adds lots.

C. LATE-SESSION HOLD (a trade held more than 90 minutes that ended at a loss; the build does not manage time): 239 trades, -1138705 dollars under the build (-2575785 bare); 12 of them are on NY-NODE / NY-OFI / NP-DOW. Top 10:

| ET entry | book | side | lots before -> after | before $ | base $ | change $ | note |
|---|---|---|---|---|---|---|---|
| 09 Dec 09:31 | NY-FIB | S | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 23 Dec 10:04 | NY-FIB | S | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 11 Mar 09:36 | NY-FIB | L | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 22 Jan 09:49 | NY-FIB | S | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 04 May 09:37 | NY-FIB | L | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 09 Apr 10:12 | NY-FIB | S | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 21 Aug 09:45 | NY-FIB | S | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 20 Aug 09:32 | NY-FIB | L | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 21 Aug 09:54 | NY-FIB | S | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 09 Apr 10:04 | NY-FIB | S | 6 -> 4 | -14400 | -9600 | +4800 |  |

D. DEAD LOSER UNTOUCHED (never more than 1 point in profit, then the full stop; the build only caps its size): 180 trades (2.7 percent of entries, not one in six), -3228000 dollars at plan lots, -1274400 under the build. Top 10 by dollars under the build:

| ET entry | book | side | lots before -> after | before $ | base $ | change $ | note |
|---|---|---|---|---|---|---|---|
| 06 Jan 09:42 | NY-FIB | S | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 14 Jan 09:35 | NY-FIB | L | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 06 Feb 09:32 | NY-FIB | S | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 13 Feb 09:49 | NY-FIB | L | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 03 Mar 10:12 | NY-FIB | L | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 09 Mar 09:55 | NY-FIB | S | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 13 Mar 09:37 | NY-FIB | S | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 04 May 10:56 | NY-FIB | L | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 26 Jun 09:34 | NY-FIB | S | 6 -> 4 | -14400 | -9600 | +4800 |  |
| 13 Jul 09:33 | NY-FIB | L | 6 -> 4 | -14400 | -9600 | +4800 |  |

## 3. THE 20 WORST NY DAYS (12 months, trading day = exit minus 23 h; plan lots; ranked by the bare day)
NOTE: drawdown beyond the flat cap = upper bound (tape); the exact engine does not confirm piece-on-top-of-the-cap drawdown gains on NY.

| day | bare $ | flat cap 10k $ | base build $ | entries |
|---|---|---|---|---|
| 2026-07-12 | -203869 | -83103 | -46912 | 35 |
| 2026-12-08 | -175750 | -54286 | -33338 | 18 |
| 2026-02-19 | -168873 | -72068 | -36996 | 50 |
| 2026-06-15 | -152111 | -65257 | -55526 | 37 |
| 2026-11-05 | -150348 | -85571 | -45631 | 36 |
| 2026-01-13 | -137725 | -75240 | -29040 | 15 |
| 2026-04-08 | -136981 | -75765 | -32451 | 30 |
| 2026-03-18 | -118310 | -68286 | -38083 | 24 |
| 2026-11-18 | -117546 | -39585 | -30518 | 36 |
| 2026-09-24 | -117057 | -47478 | -16516 | 34 |
| 2026-03-23 | -115976 | -40549 | -20281 | 30 |
| 2026-04-07 | -103500 | -64360 | -44660 | 14 |
| 2026-03-25 | -101636 | -63230 | -60239 | 19 |
| 2026-07-15 | -99627 | -33849 | -24380 | 24 |
| 2026-04-27 | -99547 | -49642 | -52107 | 20 |
| 2026-12-02 | -97804 | -44301 | -23505 | 15 |
| 2026-03-29 | -95398 | -35861 | -31444 | 34 |
| 2026-05-21 | -94969 | -32354 | -18817 | 24 |
| 2026-10-25 | -91854 | -38610 | -30426 | 25 |
| 2026-04-28 | -91687 | -52190 | -26453 | 23 |

The 20 days together: bare -2470568, flat cap -1121584, base -697322. Worst day: bare -203869, flat -85571, base -60239.

## 4. 9, 10 AND 11 DEC HOUR BY HOUR UNDER THE BASE BUILD (the live fills at their real lots and real exits; hour = ET entry hour)
NOTE: drawdown beyond the flat cap = upper bound (tape); the exact engine does not confirm piece-on-top-of-the-cap drawdown gains on NY.

### 2026-12-09: live +13387 | base build +5499 | change -7888 | 9 fills, 5 change lots

| hour ET | fills | live $ | base $ | change $ | lots live (sum) -> base (sum) |
|---|---|---|---|---|---|
| 09:00 | 3 | -9244 | -5675 | +3569 | 15 -> 11 |
| 10:00 | 3 | +7689 | +5148 | -2541 | 18 -> 10 |
| 11:00 | 1 | +1568 | +1568 | +0 | 3 -> 3 |
| 12:00 | 1 | +6887 | +2296 | -4591 | 18 -> 6 |
| 14:00 | 1 | +6487 | +2162 | -4325 | 18 -> 6 |

### 2026-12-10: live +95060 | base build +57363 | change -37698 | 53 fills, 46 change lots

| hour ET | fills | live $ | base $ | change $ | lots live (sum) -> base (sum) |
|---|---|---|---|---|---|
| 09:00 | 15 | +74373 | +25813 | -48560 | 174 -> 65 |
| 10:00 | 17 | -41173 | +14968 | +56141 | 270 -> 87 |
| 11:00 | 12 | +31496 | +5693 | -25803 | 168 -> 62 |
| 12:00 | 1 | +8129 | +2710 | -5419 | 18 -> 6 |
| 13:00 | 2 | +28703 | +11970 | -16733 | 36 -> 14 |
| 14:00 | 3 | +8521 | +3787 | -4734 | 54 -> 24 |
| 15:00 | 3 | -14988 | -7578 | +7410 | 42 -> 22 |

### 2026-12-11: live -59145 | base build -25541 | change +33604 | 27 fills, 24 change lots

| hour ET | fills | live $ | base $ | change $ | lots live (sum) -> base (sum) |
|---|---|---|---|---|---|
| 09:00 | 14 | -51441 | -20048 | +31393 | 138 -> 44 |
| 10:00 | 2 | +8960 | +2987 | -5974 | 12 -> 4 |
| 11:00 | 5 | -37145 | -13341 | +23804 | 60 -> 14 |
| 13:00 | 1 | +5789 | +1286 | -4502 | 18 -> 4 |
| 14:00 | 2 | +12870 | +3170 | -9700 | 36 -> 7 |
| 15:00 | 3 | +1822 | +405 | -1417 | 54 -> 12 |

## 5. AFTER-SELECTION PER-BOOK TABLE (each book's period after its bracket date, 31 Oct: 1 Nov - 9 Dec; plan lots; income / worst day / max drawdown, base build vs flat cap 10k vs bare; NY-NODE etc. from the same run as the whole set)
NOTE: drawdown beyond the flat cap = upper bound (tape); the exact engine does not confirm piece-on-top-of-the-cap drawdown gains on NY.

| book | entries | bare income | bare worst day | bare DD | flat cap income | flat worst day | flat DD | base income | base worst day | base DD |
|---|---|---|---|---|---|---|---|---|---|---|
| NK2 | 20 | +4785 | -7200 | 14400 | +4785 | -7200 | 14400 | +2385 | -7200 | 14400 |
| NMA04 | 40 | +54000 | -3600 | 7200 | +54000 | -3600 | 7200 | +54000 | -3600 | 7200 |
| NMC01 | 17 | +14580 | -28800 | 57600 | +4860 | -9600 | 19200 | +2430 | -9600 | 21600 |
| NP-DELTA | 111 | +155700 | -86400 | 172800 | +69200 | -38400 | 76800 | +107600 | -19200 | 57600 |
| NP-DOW | 3 | -9020 | -28800 | 28800 | -3007 | -9600 | 9600 | -6303 | -9600 | 9600 |
| NPA04 | 12 | -12000 | -6000 | 18000 | -12000 | -6000 | 18000 | -12000 | -6000 | 18000 |
| NY-BOLL | 8 | +36000 | +0 | 14400 | +24000 | +0 | 9600 | +16800 | +0 | 9600 |
| NY-EMA | 10 | -9600 | -14400 | 24000 | -9600 | -14400 | 24000 | -4800 | -9600 | 16800 |
| NY-FIB | 76 | +123660 | -28800 | 144000 | +82440 | -19200 | 96000 | +77640 | -19200 | 96000 |
| NY-NODE | 183 | +87372 | -91750 | 317259 | +24270 | -25486 | 88128 | +12487 | -22518 | 49454 |
| NY-OFI | 26 | -18225 | -46609 | 54000 | -16200 | -41430 | 48000 | -23079 | -18720 | 23559 |

## 6. WHAT THE NY BUILD DOES AND DOES NOT DO, IN THE RELAY'S OBJECTIVE-COLUMN ORDER (live-like exit, relay brackets, plan lots)

- 12 MONTHS: bare: largest loss -32400, full-stop dollars -30621165, given back from best 53943412, days below half 49%, worst day -203869, longest losing run -139200, max drawdown 849086, income +6472658 || flat cap 10k: largest loss -9600, full-stop dollars -15454080, given back from best 26659628, days below half 49%, worst day -85571, longest losing run -66600, max drawdown 548673, income +3197942 || base build: largest loss -9600, full-stop dollars -11692725, given back from best 23965272, days below half 54%, worst day -60239, longest losing run -48000, max drawdown 403611, income +2860298
- AFTER SELECTION: bare: largest loss -32400, full-stop dollars -3219600, given back from best 5022157, days below half 62%, worst day -175750, longest losing run -115200, max drawdown 413799, income +427253 || flat cap 10k: largest loss -9600, full-stop dollars -1407000, given back from best 2160506, days below half 58%, worst day -85571, longest losing run -48000, max drawdown 125888, income +222749 || base build: largest loss -9600, full-stop dollars -1033200, given back from best 1919295, days below half 61%, worst day -45631, longest losing run -40800, max drawdown 84031, income +227160

WHAT IT DOES (12 months, in the relay's order, bare -> flat cap 10k -> base build): largest loss -32,400 -> -9,600 -> -9,600; full-stop dollars -30.6M -> -15.5M -> -11.7M; given back from best 53.9M -> 26.7M -> 24.0M; days below half 49 percent -> 49 percent -> 54 percent; worst day -203,900 -> -85,600 -> -60,200; longest losing run -139,200 -> -66,600 -> -48,000; max drawdown 849,100 -> 548,700 -> 403,600 (the step from the flat cap to the base build is an upper bound (tape); the exact engine does not confirm piece-on-top-of-the-cap drawdown gains on NY); income +6.47M -> +3.20M -> +2.86M (the base keeps 44 percent of the bare income, the flat cap 49 percent). After selection the same order: worst day -175,800 -> -85,600 -> -45,600; max drawdown 413,800 -> 125,900 -> 84,000 (flat cap to base: upper bound (tape); the exact engine does not confirm piece-on-top-of-the-cap drawdown gains on NY); income +427k -> +223k -> +227k. WHAT IT DOES NOT DO: it does NOT make days end nearer their peak (days below half of their peak rise from 49 to 54 percent: the tight cap shrinks the recovery after a bad start); it makes more than half of the winners smaller (3,512 winners lose 24.2M at plan lots, 74 percent of that is the cap itself, 26 percent the stop-to-entry); it does not touch the dead losers (180 full stops that never showed a point of profit, 3 percent of entries, -1.27M after the cap) or the late-session holds (239 trades held over 90 minutes that end at a loss, -1.14M); it never adds into a loss (no step-in); and it is a size-and-state choice, not a better trade manager: the drawdown gain over a flat cap at the same income is the cap level (random tightening gives the same; upper bound (tape); the exact engine does not confirm piece-on-top-of-the-cap drawdown gains on NY), the worst-day gain is partly the timing of the tightening (about 2.3 tight days a week). The stop-to-entry on NY-OFI and NY-NODE shortens the fall at an income price and is optional.