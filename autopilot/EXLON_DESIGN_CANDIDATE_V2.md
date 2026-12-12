# ONE-PAGE ASIA / LONDON DESIGN CANDIDATE (EX-LON, Sat 12 Dec; research only; tape / chain-level, not exact engine) in the Round 3 form

DESIGN (plain rules, no model): (1) DOLLAR CAP 10k per trade: lots = min(plan, max(1, floor(10,000 / (R x 20)))); (2) SELL HALF at a third of the stop against: once per trade, the first print with open profit <= -R/3, sell floor(N/2) (N = 1: stop to price - R/4); (3) SHANNON CLOSE (30-s grid): close all when price is through the VWAP anchored at the fill by 0.04 R (side x (price - VWAP since the fill) < -0.04 R) while the open profit is > 0 (tested on the 30-s decision grid). Stop, target, bell, exits of each book unchanged. (4) SIZE RULES of W-OPS (SIZE_RULES_SPEC.md): day-state half size when the closed result of the UTC day is >= +50,000, and the smaller next entry (x 0.5) after a same-side closed loss of >= 5,000 in the last hour (same session group, any book); factors multiply, integer lots by round half up, minimum 1. Order: cap at the signal (then the size rules); (2) and (3) in the trade, whichever fires first (a sell half does not stop (3) from closing the rest). No half clip (it is a size cut: the cap level is the size dial); SD stand-down and every model band are shadow / log-only. Variant "7.5k": the same with CAP 7.5k.

## 1. OBJECTIVE COLUMNS (tape, 12 months Dec 2025 - Nov 2026, base lots)
   BARE (no cap)                                  largest -43.3k | full-stop$ -28.63M | worst day -264.4k | losing run -225.2k | days below half-peak 83/224 | income +6491k
   CAP 10k alone                                  largest -10.0k | full-stop$ -18.12M | worst day -148.2k | losing run -143.3k | days below half-peak 78/217 | income +3647k
   CANDIDATE (cap + sell half + Shannon + day + loss rules) largest -10.0k | full-stop$ -7.69M | worst day -58.1k | losing run -37.0k | days below half-peak 102/238 | income +1863k
   VARIANT cap 7.5k + the same                    largest -7.2k | full-stop$ -6.76M | worst day -57.8k | losing run -41.0k | days below half-peak 100/244 | income +1646k
   half years (candidate vs CAP 10k alone): 2025H1: worst day -82k vs -192k, full-stop$ -2.5M vs -5.6M, income +669k vs +1675k; 2025H2: worst day -45k vs -97k, full-stop$ -1.7M vs -3.8M, income +358k vs +775k; 2026H1: worst day -47k vs -133k, full-stop$ -3.5M vs -8.4M, income +1283k vs +2469k; 2026H2: worst day -58k vs -148k, full-stop$ -4.1M vs -9.8M, income +583k vs +993k

## 2. AFTER SELECTION (per-book selection date 31 Oct, RDO6 13 Nov; tape to 11 Dec)
   BARE                                           largest -43.3k | full-stop$ -3.92M | worst day -199.0k | losing run -127.6k | days below half-peak 11/24 | income +74k
   CAP 10k alone                                  largest -10.0k | full-stop$ -2.64M | worst day -119.1k | losing run -86.6k | days below half-peak 13/26 | income +79k
   CANDIDATE                                      largest -7.2k | full-stop$ -1.11M | worst day -44.3k | losing run -29.3k | days below half-peak 13/25 | income +19k

## 3. THE 20 WORST DAYS
   MY TEN BOOKS' own 20 worst days (bare, tape; k USD): bare -3234k -> cap 10k -1982k -> CANDIDATE -598k: 2026-11-08 -232 -> -141 -> -22; 2026-02-04 -225 -> -112 -> -47; 2026-03-19 -214 -> -95 -> -29; 2026-02-12 -203 -> -137 -> -61; 2026-11-09 -203 -> -120 -> -49; 2026-07-13 -198 -> -145 -> -62; 2026-08-09 -182 -> -100 -> -38; 2026-07-19 -162 -> -103 -> -61; 2026-10-20 -156 -> -93 -> +11; 2026-06-03 -153 -> -89 -> -20; 2026-01-20 -146 -> -33 -> +23; 2026-08-06 -141 -> -89 -> -31; 2026-01-29 -136 -> -107 -> -24; 2026-03-25 -133 -> -84 -> -12; 2026-05-19 -128 -> -113 -> -52; 2026-10-07 -126 -> -82 -> -15; 2026-10-26 -125 -> -68 -> -17; 2026-09-02 -124 -> -71 -> -37; 2026-07-08 -123 -> -119 -> -31; 2026-07-26 -122 -> -81 -> -25
   THE D7 BOOK'S 20 WORST DAYS (my Asia / London part: tape for days up to 30 Nov, live rows for 23 Nov - 11 Dec; bare -> candidate; k USD): 2026-12-07 -21 -> +0 (live); 2026-12-03 -3 -> +0 (live); 2026-08-27 +27 -> -9 (tape); 2026-05-04 +24 -> -2 (tape); 2026-11-20 +12 -> +5 (tape); 2026-06-24 -54 -> +22 (tape); 2026-09-09 +24 -> -8 (tape); 2026-06-26 +98 -> -20 (tape); 2026-12-01 +12 -> +7 (live); 2026-06-16 -21 -> -15 (tape); 2026-03-30 +196 -> +54 (tape); 2026-07-15 +6 -> -5 (tape); 2026-03-19 -214 -> -29 (tape); 2026-03-25 -133 -> -12 (tape); 2026-04-21 +33 -> +17 (tape); 2026-07-02 -118 -> -29 (tape); 2026-09-23 -119 -> -29 (tape); 2026-10-27 +108 -> -19 (tape); 2026-03-02 +198 -> +18 (tape); 2026-09-03 -76 -> +4 (tape)

## 4. LIVE 189 ROWS (recorded lots) and 9 / 10 / 11 Dec hour by hour
   AS TRADED                          largest -20.3k | full-stop$ -320k | worst day -7.7k | losing run -41.1k | days below half-peak 8/14 | income +58.9k
   CAP 10k alone                      largest -10.4k | full-stop$ -285k | worst day -7.7k | losing run -31.0k | days below half-peak 8/14 | income +56.9k
   CANDIDATE                          largest -6.9k | full-stop$ -118k | worst day -6.4k | losing run -10.1k | days below half-peak 7/13 | income +48.4k
   HOUR BY HOUR 2026-12-09 (ET hour of the exit; as traded -> candidate, k USD; trades): 02 h: +0.2 -> +0.1 (1); 03 h: -6.4 -> -0.5 (2); 04 h: -2.4 -> +0.5 (1); 06 h: -2.4 -> -1.6 (1); 07 h: -12.3 -> -2.5 (3); 08 h: +2.6 -> +2.5 (1); 19 h: +28.8 -> +13.2 (1); 20 h: +19.2 -> +0.1 (1); 21 h: -15.6 -> -6.9 (1) | day +11.6k -> +4.9k
   HOUR BY HOUR 2026-12-10 (ET hour of the exit; as traded -> candidate, k USD; trades): 00 h: -7.7 -> -0.4 (1); 01 h: -7.7 -> +0.2 (1); 03 h: +5.6 -> +1.0 (2); 04 h: -11.2 -> -7.5 (3); 06 h: -9.7 -> +0.9 (1); 07 h: -20.3 -> +1.6 (1); 08 h: +2.4 -> +2.4 (1); 18 h: +9.3 -> +0.1 (5); 19 h: -1.1 -> +0.1 (3); 20 h: +19.6 -> +8.1 (7); 21 h: +1.2 -> -0.1 (1); 22 h: -15.5 -> -6.0 (5); 23 h: +4.6 -> +0.7 (2) | day -30.3k -> +1.2k
   HOUR BY HOUR 2026-12-11 (ET hour of the exit; as traded -> candidate, k USD; trades): 00 h: +4.8 -> -1.2 (5); 01 h: -15.4 -> -6.0 (2); 02 h: +0.8 -> +0.8 (1); 03 h: +4.0 -> +0.8 (2); 04 h: +8.5 -> +3.0 (3); 05 h: -7.4 -> -1.0 (2); 06 h: +11.6 -> +0.8 (2); 07 h: +2.4 -> +0.5 (2) | day +9.2k -> -2.4k

## 5. THE 20 TRADES IT CHANGES MOST IN FAVOUR
   10 Dec 11:19 kolna03 L lots 8 -> 4: -20.3k -> +1.6k (+21.9k) | cap only
   07 Dec 09:38 kolna03 L lots 8 -> 4: -19.5k -> -6.5k (+13.0k) | cap only
   10 Dec 09:08 kolnc08 S lots 4 -> 4: -9.7k -> +0.9k (+10.6k) | cap only
   11 Dec 06:11 KO-RVWB S lots 18 -> 8: -14.0k -> -4.8k (+9.2k) | cap only
   10 Dec 02:33 KO-FIB L lots 24 -> 16: -15.6k -> -6.9k (+8.8k) | cap only
   08 Dec 23:34 KO-FIB S lots 24 -> 16: -15.1k -> -6.7k (+8.4k) | cap only
   10 Dec 06:14 KO-FIB S lots 12 -> 12: -7.7k -> +0.2k (+7.9k) | cap only
   08 Dec 03:52 KO-FIB L lots 12 -> 12: -7.4k -> +0.5k (+7.9k) | cap only
   07 Dec 02:35 KO-FIB S lots 12 -> 6: -7.5k -> +0.1k (+7.6k) | cap only
   07 Dec 03:21 KO-FIB L lots 12 -> 12: -7.5k -> +0.1k (+7.5k) | cap only
   10 Dec 04:14 KO-FIB L lots 12 -> 12: -7.7k -> -0.4k (+7.3k) | cap only
   11 Dec 10:30 LO-CRUDE L lots 24 -> 5: -9.2k -> -1.9k (+7.3k) | cap only
   08 Dec 00:36 KO-FADE L lots 4 -> 4: -4.9k -> +1.2k (+6.1k) | cap only
   08 Dec 09:00 kolnb07 L lots 6 -> 6: -3.7k -> +1.7k (+5.4k) | cap only
   03 Dec 09:09 kolna03 L lots 2 -> 2: -4.8k -> +0.2k (+5.0k) | cap only
   09 Dec 11:45 kolnb09 S lots 4 -> 4: -4.9k -> +0.0k (+4.9k) | cap only
   25 Nov 13:09 LO-CRUDE S lots 6 -> 5: -11.0k -> -6.7k (+4.3k) | cap only
   26 Nov 10:42 LO-CRUDE S lots 6 -> 5: -11.0k -> -6.7k (+4.3k) | cap only
   09 Dec 11:45 kolnb07 S lots 6 -> 6: -4.4k -> -0.5k (+3.9k) | cap only
   11 Dec 03:00 KO-RVWB S lots 9 -> 8: -10.0k -> -6.1k (+3.8k) | cap only
## 6. THE 20 TRADES IT CHANGES MOST AGAINST
   07 Dec 01:00 KO-FIB S lots 24 -> 8: +57.5k -> +19.2k (-38.4k) | cap only
   09 Dec 01:01 KO-FIB S lots 12 -> 6: +28.8k -> +1.7k (-27.0k) | cap only
   10 Dec 01:08 KO-FADE S lots 8 -> 8: +19.2k -> +0.1k (-19.1k) | cap only
   08 Dec 02:00 KO-FIB L lots 12 -> 12: +28.8k -> +13.1k (-15.6k) | cap only
   10 Dec 00:37 KO-FIB S lots 12 -> 12: +28.8k -> +13.2k (-15.6k) | cap only
   11 Dec 01:31 KO-FIB S lots 9 -> 9: +11.2k -> +1.4k (-9.9k) | cap only
   02 Dec 07:19 LO-BOND L lots 2 -> 2: +8.3k -> +1.6k (-6.7k) | cap only
   10 Dec 23:29 AS-RSI S lots 18 -> 8: +10.9k -> +4.8k (-6.0k) | cap only
   11 Dec 11:40 LO-CRUDE L lots 24 -> 5: +5.3k -> -0.5k (-5.8k) | cap only
   11 Dec 08:33 LO-CRUDE L lots 24 -> 5: +7.3k -> +1.5k (-5.8k) | cap only
   11 Dec 09:15 LO-CRUDE L lots 24 -> 5: +6.8k -> +1.4k (-5.4k) | cap only
   11 Dec 11:19 LO-CRUDE S lots 24 -> 5: +6.3k -> +1.3k (-5.0k) | cap only
   02 Dec 01:16 KO-FIB S lots 3 -> 3: +7.2k -> +2.5k (-4.7k) | cap only
   08 Dec 02:24 KO-FADE L lots 4 -> 4: +9.6k -> +4.9k (-4.6k) | cap only
   30 Nov 08:11 LO-CRUDE L lots 8 -> 5: +4.8k -> +0.6k (-4.2k) | cap only
   08 Dec 11:12 kolnb07 L lots 6 -> 6: +7.2k -> +3.0k (-4.2k) | cap only
   11 Dec 05:00 KO-FIB S lots 9 -> 9: +7.6k -> +3.4k (-4.2k) | cap only
   10 Dec 23:34 AS-PNF S lots 18 -> 11: +3.8k -> -0.3k (-4.0k) | cap only
   02 Dec 07:13 LO-IMB L lots 1 -> 1: +4.2k -> +0.7k (-3.5k) | cap only
   11 Dec 04:10 AS-PNF S lots 9 -> 5: +4.2k -> +0.8k (-3.4k) | cap only
## 7. EVERY TRADE A PROFESSIONAL WOULD CALL WRONG (a cap, sell half or close on a trade that then WON, worse by more than 1k): 40 trades, -231.1k
   07 Dec 01:00 KO-FIB S lots 24 -> 8: +57.5k -> +19.2k (-38.4k) | cap only
   09 Dec 01:01 KO-FIB S lots 12 -> 6: +28.8k -> +1.7k (-27.0k) | cap only
   10 Dec 01:08 KO-FADE S lots 8 -> 8: +19.2k -> +0.1k (-19.1k) | cap only
   08 Dec 02:00 KO-FIB L lots 12 -> 12: +28.8k -> +13.1k (-15.6k) | cap only
   10 Dec 00:37 KO-FIB S lots 12 -> 12: +28.8k -> +13.2k (-15.6k) | cap only
   11 Dec 01:31 KO-FIB S lots 9 -> 9: +11.2k -> +1.4k (-9.9k) | cap only
   02 Dec 07:19 LO-BOND L lots 2 -> 2: +8.3k -> +1.6k (-6.7k) | cap only
   10 Dec 23:29 AS-RSI S lots 18 -> 8: +10.9k -> +4.8k (-6.0k) | cap only
   11 Dec 11:40 LO-CRUDE L lots 24 -> 5: +5.3k -> -0.5k (-5.8k) | cap only
   11 Dec 08:33 LO-CRUDE L lots 24 -> 5: +7.3k -> +1.5k (-5.8k) | cap only
   11 Dec 09:15 LO-CRUDE L lots 24 -> 5: +6.8k -> +1.4k (-5.4k) | cap only
   11 Dec 11:19 LO-CRUDE S lots 24 -> 5: +6.3k -> +1.3k (-5.0k) | cap only
   02 Dec 01:16 KO-FIB S lots 3 -> 3: +7.2k -> +2.5k (-4.7k) | cap only
   08 Dec 02:24 KO-FADE L lots 4 -> 4: +9.6k -> +4.9k (-4.6k) | cap only
   30 Nov 08:11 LO-CRUDE L lots 8 -> 5: +4.8k -> +0.6k (-4.2k) | cap only
   08 Dec 11:12 kolnb07 L lots 6 -> 6: +7.2k -> +3.0k (-4.2k) | cap only
   11 Dec 05:00 KO-FIB S lots 9 -> 9: +7.6k -> +3.4k (-4.2k) | cap only
   10 Dec 23:34 AS-PNF S lots 18 -> 11: +3.8k -> -0.3k (-4.0k) | cap only
   02 Dec 07:13 LO-IMB L lots 1 -> 1: +4.2k -> +0.7k (-3.5k) | cap only
   11 Dec 04:10 AS-PNF S lots 9 -> 5: +4.2k -> +0.8k (-3.4k) | cap only
   25 Nov 12:23 LO-CRUDE S lots 6 -> 5: +3.6k -> +0.4k (-3.2k) | cap only
   11 Dec 05:00 AS-PNF S lots 9 -> 9: +4.2k -> +1.1k (-3.1k) | cap only
   26 Nov 00:20 AS-RSI L lots 3 -> 3: +3.6k -> +0.8k (-2.8k) | cap only
   03 Dec 00:44 KO-FIB L lots 2 -> 2: +4.8k -> +2.2k (-2.6k) | cap only
   04 Dec 02:11 KO-FIB S lots 3 -> 3: +7.2k -> +4.6k (-2.6k) | cap only
   10 Dec 07:55 kolnb09 S lots 4 -> 4: +3.2k -> +0.8k (-2.4k) | cap only
   10 Dec 07:49 kolnh07 S lots 2 -> 2: +2.4k -> +0.3k (-2.1k) | cap only
   11 Dec 12:42 LO-CRUDE S lots 12 -> 5: +3.3k -> +1.4k (-1.9k) | cap only
   27 Nov 08:25 LO-BOND S lots 2 -> 2: +2.4k -> +0.5k (-1.9k) | cap only
   01 Dec 11:08 LO-CRUDE L lots 8 -> 5: +4.8k -> +3.0k (-1.8k) | cap only
   04 Dec 07:20 kolnb07 S lots 2 -> 2: +2.4k -> +0.8k (-1.6k) | cap only
   02 Dec 01:26 KO-RVWB S lots 3 -> 3: +3.6k -> +2.0k (-1.6k) | cap only
   25 Nov 04:50 AS-RSI S lots 3 -> 3: +3.6k -> +2.0k (-1.6k) | cap only
   25 Nov 00:30 AS-FADE S lots 1 -> 1: +0.9k -> -0.5k (-1.4k) | cap only
   03 Dec 12:02 kolnb07 S lots 2 -> 2: +2.4k -> +1.0k (-1.4k) | cap only
   11 Dec 02:11 KO-FIB S lots 9 -> 9: +1.2k -> -0.1k (-1.4k) | cap only
   25 Nov 00:41 AS-PNF S lots 3 -> 3: +1.4k -> +0.1k (-1.3k) | cap only
   24 Nov 23:53 AS-PNF S lots 3 -> 3: +1.2k -> +0.1k (-1.1k) | cap only
   26 Nov 23:06 AS-PNF L lots 3 -> 3: +2.4k -> +1.3k (-1.1k) | cap only
   11 Dec 01:02 AS-FADE S lots 3 -> 3: +2.3k -> +1.2k (-1.1k) | cap only

## 8. NOT TESTED
Exact engine; Shannon on prints / 1-minute closes in this combination (grid version used; per-print variants are in MORNING.md); the 550 rows; the NY books; the KO-FIB runner at more live days.

## 9. READ
Best combination found on the equal-income frontier (see MORNING.md table): DESIGN + day-state half + same-side loss half. It does NOT fix days below half-peak (about 102/238 vs 78/217 for the cap alone): the day-state half size does not move that column (103/242 -> 102/238). The KO-FIB runners are still closed by the Shannon rule (73 of 126).