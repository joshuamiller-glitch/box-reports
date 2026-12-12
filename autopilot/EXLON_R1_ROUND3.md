*** STALE-CHECK BANNER (EX-LON, 12 Dec ~04:20Z): numbers and rules below are the OLD derivation and are SUPERSEDED where they differ from the final recipe in AL_BUILD_SPEC.md (top block) / AL_ONE_PAGE_FOR_JOSH.md: S3 (8k smaller next entry) is STRUCK; the first clip with floor is WITHDRAWN (exact engine: drawdown 1.5-2.4 x the flat cap); the AS-PNF base was stop-only (live is a take rule, arm ~24 / exit best-5, INFERRED); LO-BOND is 120/60 live; the clip definition (two completed 1-minute bars, > R/2, x0.5) is UNCONFIRMED vs live v157; the clip list is KO-FIB, KO-RVWB, AS-RSI, AS-FADE and the T1 list (-R/2) LO-BOND, KO-RVWB, AS-RSI, LO-CRUDE (not 'all books'); the CURRENT install bundle is bundle_v005b_small (20,390,827 bytes, 114 files, SHA-256 of SHA256SUMS 402e2e8b96a5969a1b1826caa8e0c392e1a8293a09d4e4b6845768372479c84d; v005 and the 03:34Z line are superseded), not bundle_v003 (46/42 inputs). ***

# EX-LON R1 ROUND 3 FORM (Asia / London chain version; tape / chain-level, not exact engine; 12 Dec): tape 12 months (10 books), live rows of the table books (149 of 189), the 20 worst days, 7-11 Dec by hour, the 20 trades each way, every trade a professional would call wrong; candidates: R1-core 10k / 15k, R1-full, and my own S-D / S-E (at the table lots)

## 1. OBJECTIVE COLUMNS (equal-income delta vs the cap-only frontier of the same window)
TAPE 12 MONTHS:
   BARE (plan lots)                                               largest -43.3k | fs -29.79M | given back 19.54M | days<half 86/231 | worst day -282.0k | run -225.2k | MAX DD 1017.8k | income +6613k | (outside the frontier range)
   CAP 10k only                                                   largest -10.0k | fs -18.77M | given back 13.17M | days<half 81/221 | worst day -158.8k | run -143.3k | MAX DD 694.2k | income +3748k | EQ-INCOME DELTA (+ better): largest +0.0k, fs +0.00M, given back -0.00M, worst day +0.0k, run +0.0k, max DD -0.0k
   R1-CORE cap 10k                                                largest -10.0k | fs -13.23M | given back 12.09M | days<half 84/222 | worst day -125.4k | run -98.5k | MAX DD 456.7k | income +2855k | EQ-INCOME DELTA (+ better): largest -3.2k, fs +0.57M, given back -2.67M, worst day -19.0k, run +5.9k, max DD +24.6k
   R1-CORE cap 15k                                                largest -14.5k | fs -15.59M | given back 14.91M | days<half 84/223 | worst day -135.4k | run -115.5k | MAX DD 498.4k | income +3696k | EQ-INCOME DELTA (+ better): largest -4.7k, fs +2.87M, given back -1.98M, worst day +20.0k, run +25.4k, max DD +182.4k
   R1-FULL cap 10k (+ T4)                                         largest -10.0k | fs -11.21M | given back 11.37M | days<half 84/223 | worst day -105.7k | run -79.4k | MAX DD 387.3k | income +2571k | EQ-INCOME DELTA (+ better): largest -3.9k, fs +1.25M, given back -2.93M, worst day -12.1k, run +14.9k, max DD +41.4k
   EX-LON S-D (cap 10k + sell half all books + Shannon fill 1-min, in profit) largest -10.0k | fs -7.63M | given back 7.38M | days<half 115/259 | worst day -67.9k | run -58.1k | MAX DD 253.4k | income +1910k | EQ-INCOME DELTA (+ better): largest -5.6k, fs +1.67M, given back -1.20M, worst day -0.8k, run +12.8k, max DD +50.8k
   EX-LON S-E (S-D + day-state cap 12k->6k)                       largest -11.8k | fs -8.21M | given back 8.05M | days<half 117/256 | worst day -59.7k | run -56.1k | MAX DD 259.7k | income +1979k | EQ-INCOME DELTA (+ better): largest -7.3k, fs +1.43M, given back -1.63M, worst day +9.3k, run +17.3k, max DD +58.0k
AFTER SELECTION:
   BARE (plan lots)                                               largest -43.3k | fs -3.98M | given back 2.56M | days<half 12/24 | worst day -216.6k | run -127.6k | MAX DD 686.9k | income +28k | EQ-INCOME DELTA (+ better): largest -40.2k, fs -2.88M, given back -1.90M, worst day -181.0k, run -88.5k, max DD -546.6k
   CAP 10k only                                                   largest -10.0k | fs -2.68M | given back 1.84M | days<half 13/26 | worst day -129.7k | run -86.6k | MAX DD 434.1k | income +61k | EQ-INCOME DELTA (+ better): largest +0.0k, fs +0.00M, given back -0.00M, worst day +0.0k, run +0.0k, max DD -0.0k
   R1-CORE cap 10k                                                largest -9.7k | fs -1.89M | given back 1.57M | days<half 13/25 | worst day -102.7k | run -66.2k | MAX DD 289.9k | income +98k | (outside the frontier range)
   R1-CORE cap 15k                                                largest -10.9k | fs -2.13M | given back 1.80M | days<half 14/25 | worst day -108.8k | run -74.8k | MAX DD 283.6k | income +140k | (outside the frontier range)
   R1-FULL cap 10k (+ T4)                                         largest -9.7k | fs -1.68M | given back 1.52M | days<half 14/27 | worst day -93.0k | run -59.9k | MAX DD 288.7k | income +79k | (outside the frontier range)
   EX-LON S-D (cap 10k + sell half all books + Shannon fill 1-min, in profit) largest -7.2k | fs -1.24M | given back 1.07M | days<half 19/28 | worst day -76.7k | run -58.1k | MAX DD 260.1k | income -94k | (outside the frontier range)
   EX-LON S-E (S-D + day-state cap 12k->6k)                       largest -8.4k | fs -1.28M | given back 1.09M | days<half 18/26 | worst day -71.4k | run -56.1k | MAX DD 264.1k | income -104k | (outside the frontier range)
LIVE (table books):
   AS TRADED (recorded lots)                                      largest -15.6k | fs -0.21M | given back 0.21M | days<half 4/14 | worst day -7.7k | run -47.3k | MAX DD 47.3k | income +144k | (outside the frontier range)
   CAP 10k only                                                   largest -10.4k | fs -0.19M | given back 0.18M | days<half 5/14 | worst day -7.7k | run -47.3k | MAX DD 47.3k | income +124k | EQ-INCOME DELTA (+ better): largest +0.0k, fs +0.00M, given back -0.00M, worst day +0.0k, run +0.0k, max DD -0.0k
   R1-CORE cap 10k                                                largest -10.4k | fs -0.17M | given back 0.20M | days<half 7/14 | worst day -7.7k | run -47.3k | MAX DD 47.3k | income +99k | EQ-INCOME DELTA (+ better): largest -4.9k, fs -0.03M, given back -0.07M, worst day -2.3k, run -11.2k, max DD -11.2k
   R1-CORE cap 15k                                                largest -15.6k | fs -0.19M | given back 0.23M | days<half 7/13 | worst day -7.7k | run -47.3k | MAX DD 47.3k | income +107k | EQ-INCOME DELTA (+ better): largest -9.0k, fs -0.02M, given back -0.08M, worst day -1.1k, run -5.6k, max DD -5.6k
   R1-FULL cap 10k (+ T4)                                         largest -10.4k | fs -0.16M | given back 0.18M | days<half 5/14 | worst day -7.7k | run -47.3k | MAX DD 47.3k | income +102k | EQ-INCOME DELTA (+ better): largest -4.4k, fs -0.01M, given back -0.04M, worst day -1.8k, run -8.6k, max DD -8.6k
   EX-LON S-D (cap 10k + sell half all books + Shannon fill 1-min, in profit) largest -6.9k | fs -0.09M | given back 0.09M | days<half 5/13 | worst day -5.1k | run -10.8k | MAX DD 14.8k | income +90k | EQ-INCOME DELTA (+ better): largest -2.3k, fs +0.04M, given back +0.02M, worst day -0.6k, run +19.6k, max DD +15.6k
   EX-LON S-E (S-D + day-state cap 12k->6k)                       largest -8.6k | fs -0.10M | given back 0.10M | days<half 5/13 | worst day -5.1k | run -10.8k | MAX DD 17.1k | income +97k | EQ-INCOME DELTA (+ better): largest -3.3k, fs +0.05M, given back +0.03M, worst day +0.1k, run +24.2k, max DD +17.9k

## 2. R1-CORE cap 10k: THE 20 WORST DAYS
   my books' own 20 worst days (tape, bare -> cap 10k -> R1-CORE cap 10k; k USD): -3276k -> -2002k -> -1476k
   the D7 book's 20 worst days (my part; tape, live rows for 23 Nov - 11 Dec; bare -> R1-CORE cap 10k): 2026-12-07 -4 -> -4 (live); 2026-12-03 +0 -> -1 (live); 2026-08-27 +26 -> -16 (tape); 2026-05-04 +16 -> -28 (tape); 2026-11-20 +12 -> +8 (tape); 2026-06-24 -46 -> -28 (tape); 2026-09-09 +32 -> -13 (tape); 2026-06-26 +95 -> +19 (tape); 2026-12-01 +12 -> +8 (live); 2026-06-16 -23 -> -29 (tape); 2026-03-30 +189 -> +144 (tape); 2026-07-15 +13 -> +6 (tape); 2026-03-19 -223 -> -64 (tape); 2026-03-25 -138 -> -55 (tape); 2026-04-21 +34 -> +11 (tape); 2026-07-02 -111 -> -56 (tape); 2026-09-23 -130 -> -70 (tape); 2026-10-27 +109 -> +20 (tape); 2026-03-02 +196 -> +93 (tape); 2026-09-03 -78 -> -35 (tape)

## 2. R1-CORE cap 15k: THE 20 WORST DAYS
   my books' own 20 worst days (tape, bare -> cap 10k -> R1-CORE cap 15k; k USD): -3276k -> -2002k -> -1734k
   the D7 book's 20 worst days (my part; tape, live rows for 23 Nov - 11 Dec; bare -> R1-CORE cap 15k): 2026-12-07 -4 -> -4 (live); 2026-12-03 +0 -> -1 (live); 2026-08-27 +26 -> -10 (tape); 2026-05-04 +16 -> -33 (tape); 2026-11-20 +12 -> +13 (tape); 2026-06-24 -46 -> -37 (tape); 2026-09-09 +32 -> -14 (tape); 2026-06-26 +95 -> +26 (tape); 2026-12-01 +12 -> +10 (live); 2026-06-16 -23 -> -38 (tape); 2026-03-30 +189 -> +156 (tape); 2026-07-15 +13 -> +11 (tape); 2026-03-19 -223 -> -91 (tape); 2026-03-25 -138 -> -85 (tape); 2026-04-21 +34 -> +16 (tape); 2026-07-02 -111 -> -59 (tape); 2026-09-23 -130 -> -91 (tape); 2026-10-27 +109 -> +1 (tape); 2026-03-02 +196 -> +132 (tape); 2026-09-03 -78 -> -53 (tape)

## 2. R1-FULL cap 10k (+ T4): THE 20 WORST DAYS
   my books' own 20 worst days (tape, bare -> cap 10k -> R1-FULL cap 10k (+ T4); k USD): -3276k -> -2002k -> -1195k
   the D7 book's 20 worst days (my part; tape, live rows for 23 Nov - 11 Dec; bare -> R1-FULL cap 10k (+ T4)): 2026-12-07 -4 -> -4 (live); 2026-12-03 +0 -> -1 (live); 2026-08-27 +26 -> -20 (tape); 2026-05-04 +16 -> -29 (tape); 2026-11-20 +12 -> +4 (tape); 2026-06-24 -46 -> -15 (tape); 2026-09-09 +32 -> -14 (tape); 2026-06-26 +95 -> -6 (tape); 2026-12-01 +12 -> +9 (live); 2026-06-16 -23 -> -28 (tape); 2026-03-30 +189 -> +124 (tape); 2026-07-15 +13 -> +4 (tape); 2026-03-19 -223 -> -51 (tape); 2026-03-25 -138 -> -13 (tape); 2026-04-21 +34 -> +10 (tape); 2026-07-02 -111 -> -37 (tape); 2026-09-23 -130 -> -65 (tape); 2026-10-27 +109 -> +20 (tape); 2026-03-02 +196 -> +91 (tape); 2026-09-03 -78 -> -20 (tape)

## 3. R1-CORE cap 10k ON THE LIVE ROWS (as traded at plan lots = recorded lots -> set; k USD)
   HOUR BY HOUR 2026-12-07 (ET hour of the exit; as traded -> set; trades): 19 h: -7.4 -> -7.4 (1); 20 h: -12.5 -> -12.5 (2); 21 h: +23.9 -> +23.9 (2); 23 h: -7.4 -> -7.4 (1) | day -3.5k -> -3.5k
   HOUR BY HOUR 2026-12-08 (ET hour of the exit; as traded -> set; trades): 00 h: +9.6 -> +9.6 (1); 01 h: +3.9 -> +3.9 (1); 04 h: +3.2 -> +3.2 (1); 06 h: +3.2 -> +3.2 (1); 19 h: -15.1 -> -10.0 (1); 21 h: +28.8 -> +14.4 (1) | day +33.5k -> +24.2k
   HOUR BY HOUR 2026-12-09 (ET hour of the exit; as traded -> set; trades): 02 h: +0.2 -> -1.1 (1); 07 h: -4.9 -> -3.2 (1); 19 h: +28.8 -> +28.8 (1); 20 h: +19.2 -> +19.2 (1); 21 h: -15.6 -> -10.4 (1) | day +27.6k -> +33.1k
   HOUR BY HOUR 2026-12-10 (ET hour of the exit; as traded -> set; trades): 00 h: -7.7 -> -7.7 (1); 01 h: -7.7 -> -7.7 (1); 03 h: +3.2 -> +0.8 (1); 04 h: -4.9 -> -3.3 (1); 08 h: +2.4 -> +2.4 (1); 18 h: +9.3 -> +0.1 (5); 19 h: -1.1 -> +0.1 (3); 20 h: +19.6 -> +18.1 (7); 21 h: +1.2 -> +1.2 (1); 22 h: -15.5 -> -10.8 (5); 23 h: +4.6 -> +1.1 (2) | day +3.5k -> -5.7k
   HOUR BY HOUR 2026-12-11 (ET hour of the exit; as traded -> set; trades): 00 h: +4.8 -> +2.5 (5); 01 h: -15.4 -> -6.0 (2); 02 h: +0.8 -> +0.8 (1); 03 h: +4.0 -> +0.8 (2); 04 h: +8.5 -> +3.0 (3); 05 h: -7.4 -> -1.0 (2); 06 h: +11.6 -> +0.8 (2); 07 h: +2.4 -> +0.8 (2) | day +9.2k -> +1.7k
   THE 20 TRADES IT CHANGES MOST IN FAVOUR:
      11 Dec 06:11 KO-RVWB lots 18 -> 8: -14.0k -> -4.8k (+9.2k) | size only | ended -38.7 pts
      11 Dec 10:30 LO-CRUDE lots 24 -> 5: -9.2k -> -1.9k (+7.3k) | size only | ended -19.0 pts
      10 Dec 02:33 KO-FIB lots 24 -> 16: -15.6k -> -10.4k (+5.2k) | size only | ended -32.3 pts
      08 Dec 23:34 KO-FIB lots 24 -> 16: -15.1k -> -10.0k (+5.0k) | size only | ended -31.1 pts
      25 Nov 13:09 LO-CRUDE lots 6 -> 5: -11.0k -> -6.7k (+4.3k) | size only | ended -91.2 pts
      26 Nov 10:42 LO-CRUDE lots 6 -> 5: -11.0k -> -6.7k (+4.3k) | size only | ended -91.3 pts
      11 Dec 03:00 KO-RVWB lots 9 -> 8: -10.0k -> -6.1k (+3.8k) | size only | ended -55.1 pts
      11 Dec 08:18 LO-CRUDE lots 24 -> 5: -3.3k -> -0.7k (+2.6k) | size only | ended -6.7 pts
      10 Dec 09:09 kolnb09 lots 4 -> 4: -4.9k -> -3.3k (+1.6k) | unchanged | ended -61.4 pts
      09 Dec 11:45 kolnb09 lots 4 -> 4: -4.9k -> -3.2k (+1.6k) | unchanged | ended -60.5 pts
      27 Nov 09:49 LO-BOND lots 2 -> 2: -4.8k -> -3.2k (+1.6k) | unchanged | ended -120.6 pts
      27 Nov 12:02 LO-BOND lots 2 -> 2: -4.8k -> -3.2k (+1.6k) | unchanged | ended -120.0 pts
      11 Dec 00:22 KO-RVWB lots 9 -> 8: -5.5k -> -4.1k (+1.4k) | size only | ended -30.5 pts
      27 Nov 11:57 LO-IMB lots 4 -> 4: -3.8k -> -2.5k (+1.3k) | unchanged | ended -47.3 pts
      24 Nov 23:11 AS-PNF lots 6 -> 6: -3.5k -> -2.7k (+0.8k) | unchanged | ended -29.2 pts
      10 Dec 23:32 KO-RVWB lots 18 -> 8: -3.0k -> -2.3k (+0.7k) | size only | ended -8.0 pts
      11 Dec 00:56 AS-PNF lots 9 -> 9: -4.3k -> -3.6k (+0.7k) | unchanged | ended -23.7 pts
      11 Dec 05:01 AS-FADE lots 3 -> 3: -2.8k -> -2.2k (+0.6k) | unchanged | ended -46.5 pts
      11 Dec 03:38 AS-FADE lots 3 -> 3: -2.8k -> -2.2k (+0.6k) | unchanged | ended -46.2 pts
      10 Dec 23:15 AS-FADE lots 3 -> 3: -2.8k -> -2.1k (+0.6k) | unchanged | ended -45.7 pts
   THE 20 TRADES IT CHANGES MOST AGAINST:
      07 Dec 01:00 KO-FIB lots 24 -> 16: +57.5k -> +38.4k (-19.2k) | size only | ended +120.1 pts
      09 Dec 01:01 KO-FIB lots 12 -> 6: +28.8k -> +14.4k (-14.4k) | size only | ended +120.0 pts
      10 Dec 23:29 AS-RSI lots 18 -> 8: +10.9k -> +4.8k (-6.0k) | size only | ended +30.5 pts
      11 Dec 11:40 LO-CRUDE lots 24 -> 5: +5.3k -> -0.5k (-5.8k) | size only | ended +11.2 pts
      11 Dec 08:33 LO-CRUDE lots 24 -> 5: +7.3k -> +1.5k (-5.8k) | size only | ended +15.5 pts
      11 Dec 09:15 LO-CRUDE lots 24 -> 5: +6.8k -> +1.4k (-5.4k) | size only | ended +14.5 pts
      11 Dec 11:19 LO-CRUDE lots 24 -> 5: +6.3k -> +1.3k (-5.0k) | size only | ended +13.4 pts
      30 Nov 08:11 LO-CRUDE lots 8 -> 5: +4.8k -> +0.6k (-4.2k) | size only | ended +30.1 pts
      10 Dec 23:34 AS-PNF lots 18 -> 11: +3.8k -> -0.3k (-4.0k) | size only | ended +10.7 pts
      11 Dec 04:10 AS-PNF lots 9 -> 9: +4.2k -> +1.1k (-3.1k) | unchanged | ended +23.8 pts
      11 Dec 05:00 AS-PNF lots 9 -> 9: +4.2k -> +1.1k (-3.1k) | unchanged | ended +23.3 pts
      25 Nov 12:23 LO-CRUDE lots 6 -> 5: +3.6k -> +0.6k (-3.0k) | size only | ended +30.0 pts
      10 Dec 07:55 kolnb09 lots 4 -> 4: +3.2k -> +0.8k (-2.4k) | unchanged | ended +39.9 pts
      27 Nov 08:25 LO-BOND lots 2 -> 2: +2.4k -> +0.4k (-2.0k) | unchanged | ended +59.9 pts
      11 Dec 12:42 LO-CRUDE lots 12 -> 5: +3.3k -> +1.4k (-1.9k) | size only | ended +14.0 pts
      01 Dec 11:08 LO-CRUDE lots 8 -> 5: +4.8k -> +3.0k (-1.8k) | size only | ended +29.9 pts
      02 Dec 01:26 KO-RVWB lots 3 -> 3: +3.6k -> +2.0k (-1.6k) | unchanged | ended +59.9 pts
      25 Nov 04:50 AS-RSI lots 3 -> 3: +3.6k -> +2.0k (-1.6k) | unchanged | ended +60.1 pts
      03 Dec 11:00 kolnb09 lots 1 -> 1: +0.8k -> -0.7k (-1.5k) | unchanged | ended +40.0 pts
      25 Nov 00:30 AS-FADE lots 1 -> 1: +0.9k -> -0.5k (-1.4k) | unchanged | ended +45.0 pts
   EVERY TRADE A PROFESSIONAL WOULD CALL WRONG (cut, sold or sized down on a trade that then WON, worse than -1k): 24 trades, -98.2k
      07 Dec 01:00 KO-FIB lots 24 -> 16: +57.5k -> +38.4k (-19.2k) | size only | ended +120.1 pts
      09 Dec 01:01 KO-FIB lots 12 -> 6: +28.8k -> +14.4k (-14.4k) | size only | ended +120.0 pts
      10 Dec 23:29 AS-RSI lots 18 -> 8: +10.9k -> +4.8k (-6.0k) | size only | ended +30.5 pts
      11 Dec 11:40 LO-CRUDE lots 24 -> 5: +5.3k -> -0.5k (-5.8k) | size only | ended +11.2 pts
      11 Dec 08:33 LO-CRUDE lots 24 -> 5: +7.3k -> +1.5k (-5.8k) | size only | ended +15.5 pts
      11 Dec 09:15 LO-CRUDE lots 24 -> 5: +6.8k -> +1.4k (-5.4k) | size only | ended +14.5 pts
      11 Dec 11:19 LO-CRUDE lots 24 -> 5: +6.3k -> +1.3k (-5.0k) | size only | ended +13.4 pts
      30 Nov 08:11 LO-CRUDE lots 8 -> 5: +4.8k -> +0.6k (-4.2k) | size only | ended +30.1 pts
      10 Dec 23:34 AS-PNF lots 18 -> 11: +3.8k -> -0.3k (-4.0k) | size only | ended +10.7 pts
      11 Dec 04:10 AS-PNF lots 9 -> 9: +4.2k -> +1.1k (-3.1k) | unchanged | ended +23.8 pts
      11 Dec 05:00 AS-PNF lots 9 -> 9: +4.2k -> +1.1k (-3.1k) | unchanged | ended +23.3 pts
      25 Nov 12:23 LO-CRUDE lots 6 -> 5: +3.6k -> +0.6k (-3.0k) | size only | ended +30.0 pts
      10 Dec 07:55 kolnb09 lots 4 -> 4: +3.2k -> +0.8k (-2.4k) | unchanged | ended +39.9 pts
      27 Nov 08:25 LO-BOND lots 2 -> 2: +2.4k -> +0.4k (-2.0k) | unchanged | ended +59.9 pts
      11 Dec 12:42 LO-CRUDE lots 12 -> 5: +3.3k -> +1.4k (-1.9k) | size only | ended +14.0 pts
      01 Dec 11:08 LO-CRUDE lots 8 -> 5: +4.8k -> +3.0k (-1.8k) | size only | ended +29.9 pts
      02 Dec 01:26 KO-RVWB lots 3 -> 3: +3.6k -> +2.0k (-1.6k) | unchanged | ended +59.9 pts
      25 Nov 04:50 AS-RSI lots 3 -> 3: +3.6k -> +2.0k (-1.6k) | unchanged | ended +60.1 pts
      03 Dec 11:00 kolnb09 lots 1 -> 1: +0.8k -> -0.7k (-1.5k) | unchanged | ended +40.0 pts
      25 Nov 00:30 AS-FADE lots 1 -> 1: +0.9k -> -0.5k (-1.4k) | unchanged | ended +45.0 pts
      25 Nov 01:34 AS-FADE lots 1 -> 1: +0.9k -> -0.5k (-1.4k) | unchanged | ended +45.0 pts
      09 Dec 04:24 KO-V3B16 lots 6 -> 6: +0.2k -> -1.1k (-1.3k) | unchanged | ended +1.6 pts
      26 Nov 23:06 AS-PNF lots 3 -> 3: +2.4k -> +1.3k (-1.1k) | unchanged | ended +39.6 pts
      11 Dec 01:02 AS-FADE lots 3 -> 3: +2.3k -> +1.2k (-1.1k) | unchanged | ended +38.9 pts

## 3. R1-FULL cap 10k (+ T4) ON THE LIVE ROWS (as traded at plan lots = recorded lots -> set; k USD)
   HOUR BY HOUR 2026-12-07 (ET hour of the exit; as traded -> set; trades): 19 h: -7.4 -> -7.4 (1); 20 h: -12.5 -> -12.5 (2); 21 h: +23.9 -> +23.9 (2); 23 h: -7.4 -> -7.4 (1) | day -3.5k -> -3.5k
   HOUR BY HOUR 2026-12-08 (ET hour of the exit; as traded -> set; trades): 00 h: +9.6 -> +9.6 (1); 01 h: +3.9 -> +3.7 (1); 04 h: +3.2 -> +2.4 (1); 06 h: +3.2 -> +2.4 (1); 19 h: -15.1 -> -10.0 (1); 21 h: +28.8 -> +14.4 (1) | day +33.5k -> +22.4k
   HOUR BY HOUR 2026-12-09 (ET hour of the exit; as traded -> set; trades): 02 h: +0.2 -> -0.6 (1); 07 h: -4.9 -> -0.8 (1); 19 h: +28.8 -> +28.8 (1); 20 h: +19.2 -> +19.2 (1); 21 h: -15.6 -> -10.4 (1) | day +27.6k -> +36.1k
   HOUR BY HOUR 2026-12-10 (ET hour of the exit; as traded -> set; trades): 00 h: -7.7 -> -7.7 (1); 01 h: -7.7 -> -7.7 (1); 03 h: +3.2 -> +1.2 (1); 04 h: -4.9 -> -3.3 (1); 08 h: +2.4 -> +2.0 (1); 18 h: +9.3 -> +1.1 (5); 19 h: -1.1 -> +1.2 (3); 20 h: +19.6 -> +17.3 (7); 21 h: +1.2 -> +1.2 (1); 22 h: -15.5 -> -10.8 (5); 23 h: +4.6 -> +1.3 (2) | day +3.5k -> -4.1k
   HOUR BY HOUR 2026-12-11 (ET hour of the exit; as traded -> set; trades): 00 h: +4.8 -> +2.5 (5); 01 h: -15.4 -> -6.0 (2); 02 h: +0.8 -> +1.0 (1); 03 h: +4.0 -> +0.8 (2); 04 h: +8.5 -> +3.5 (3); 05 h: -7.4 -> -1.2 (2); 06 h: +11.6 -> +0.8 (2); 07 h: +2.4 -> +0.9 (2) | day +9.2k -> +2.3k
   THE 20 TRADES IT CHANGES MOST IN FAVOUR:
      11 Dec 06:11 KO-RVWB lots 18 -> 8: -14.0k -> -4.8k (+9.2k) | size only | ended -38.7 pts
      11 Dec 10:30 LO-CRUDE lots 24 -> 5: -9.2k -> -1.9k (+7.3k) | size only | ended -19.0 pts
      26 Nov 10:42 LO-CRUDE lots 6 -> 5: -11.0k -> -3.7k (+7.3k) | size only | ended -91.3 pts
      25 Nov 13:09 LO-CRUDE lots 6 -> 5: -11.0k -> -4.6k (+6.4k) | size only | ended -91.2 pts
      10 Dec 02:33 KO-FIB lots 24 -> 16: -15.6k -> -10.4k (+5.2k) | size only | ended -32.3 pts
      08 Dec 23:34 KO-FIB lots 24 -> 16: -15.1k -> -10.0k (+5.0k) | size only | ended -31.1 pts
      09 Dec 11:45 kolnb09 lots 4 -> 4: -4.9k -> -0.8k (+4.1k) | unchanged | ended -60.5 pts
      27 Nov 12:02 LO-BOND lots 2 -> 2: -4.8k -> -0.8k (+4.0k) | unchanged | ended -120.0 pts
      11 Dec 03:00 KO-RVWB lots 9 -> 8: -10.0k -> -6.1k (+3.8k) | size only | ended -55.1 pts
      11 Dec 08:18 LO-CRUDE lots 24 -> 5: -3.3k -> -0.7k (+2.6k) | size only | ended -6.7 pts
      01 Dec 06:32 AS-PNF lots 6 -> 6: -0.6k -> +1.1k (+1.7k) | unchanged | ended -4.9 pts
      10 Dec 09:09 kolnb09 lots 4 -> 4: -4.9k -> -3.3k (+1.6k) | unchanged | ended -61.4 pts
      27 Nov 09:49 LO-BOND lots 2 -> 2: -4.8k -> -3.2k (+1.6k) | unchanged | ended -120.6 pts
      11 Dec 00:22 KO-RVWB lots 9 -> 8: -5.5k -> -4.1k (+1.4k) | size only | ended -30.5 pts
      27 Nov 11:57 LO-IMB lots 4 -> 4: -3.8k -> -2.5k (+1.3k) | unchanged | ended -47.3 pts
      10 Dec 23:53 KO-RVWB lots 9 -> 8: +2.2k -> +3.3k (+1.2k) | size only | ended +12.3 pts
      11 Dec 01:20 AS-PNF lots 9 -> 9: +2.1k -> +3.0k (+0.8k) | unchanged | ended +12.1 pts
      24 Nov 23:11 AS-PNF lots 6 -> 6: -3.5k -> -2.7k (+0.8k) | unchanged | ended -29.2 pts
      29 Nov 23:00 AS-PNF lots 3 -> 3: -1.1k -> -0.3k (+0.8k) | unchanged | ended -17.7 pts
      10 Dec 23:32 KO-RVWB lots 18 -> 8: -3.0k -> -2.3k (+0.7k) | size only | ended -8.0 pts
   THE 20 TRADES IT CHANGES MOST AGAINST:
      07 Dec 01:00 KO-FIB lots 24 -> 16: +57.5k -> +38.4k (-19.2k) | size only | ended +120.1 pts
      09 Dec 01:01 KO-FIB lots 12 -> 6: +28.8k -> +14.4k (-14.4k) | size only | ended +120.0 pts
      10 Dec 23:29 AS-RSI lots 18 -> 8: +10.9k -> +4.8k (-6.1k) | size only | ended +30.5 pts
      11 Dec 11:40 LO-CRUDE lots 24 -> 5: +5.3k -> -0.5k (-5.8k) | size only | ended +11.2 pts
      11 Dec 08:33 LO-CRUDE lots 24 -> 5: +7.3k -> +1.5k (-5.8k) | size only | ended +15.5 pts
      11 Dec 09:15 LO-CRUDE lots 24 -> 5: +6.8k -> +1.4k (-5.4k) | size only | ended +14.5 pts
      11 Dec 11:19 LO-CRUDE lots 24 -> 5: +6.3k -> +1.4k (-4.9k) | size only | ended +13.4 pts
      30 Nov 08:11 LO-CRUDE lots 8 -> 5: +4.8k -> +0.3k (-4.5k) | size only | ended +30.1 pts
      02 Dec 07:19 LO-BOND lots 2 -> 2: +8.3k -> +4.7k (-3.5k) | unchanged | ended +207.0 pts
      10 Dec 23:34 AS-PNF lots 18 -> 11: +3.8k -> +0.4k (-3.3k) | size only | ended +10.7 pts
      11 Dec 04:10 AS-PNF lots 9 -> 9: +4.2k -> +1.1k (-3.2k) | unchanged | ended +23.8 pts
      11 Dec 05:00 AS-PNF lots 9 -> 9: +4.2k -> +1.1k (-3.1k) | unchanged | ended +23.3 pts
      25 Nov 12:23 LO-CRUDE lots 6 -> 5: +3.6k -> +1.2k (-2.4k) | size only | ended +30.0 pts
      01 Dec 11:08 LO-CRUDE lots 8 -> 5: +4.8k -> +2.4k (-2.4k) | size only | ended +29.9 pts
      11 Dec 01:34 KO-RVWB lots 9 -> 8: +8.3k -> +6.1k (-2.2k) | size only | ended +46.2 pts
      25 Nov 04:50 AS-RSI lots 3 -> 3: +3.6k -> +1.4k (-2.2k) | unchanged | ended +60.1 pts
      02 Dec 01:26 KO-RVWB lots 3 -> 3: +3.6k -> +1.4k (-2.2k) | unchanged | ended +59.9 pts
      10 Dec 07:55 kolnb09 lots 4 -> 4: +3.2k -> +1.2k (-2.0k) | unchanged | ended +39.9 pts
      11 Dec 12:42 LO-CRUDE lots 12 -> 5: +3.3k -> +1.4k (-1.9k) | size only | ended +14.0 pts
      03 Dec 11:00 kolnb09 lots 1 -> 1: +0.8k -> -0.7k (-1.5k) | unchanged | ended +40.0 pts
   EVERY TRADE A PROFESSIONAL WOULD CALL WRONG (cut, sold or sized down on a trade that then WON, worse than -1k): 27 trades, -105.0k
      07 Dec 01:00 KO-FIB lots 24 -> 16: +57.5k -> +38.4k (-19.2k) | size only | ended +120.1 pts
      09 Dec 01:01 KO-FIB lots 12 -> 6: +28.8k -> +14.4k (-14.4k) | size only | ended +120.0 pts
      10 Dec 23:29 AS-RSI lots 18 -> 8: +10.9k -> +4.8k (-6.1k) | size only | ended +30.5 pts
      11 Dec 11:40 LO-CRUDE lots 24 -> 5: +5.3k -> -0.5k (-5.8k) | size only | ended +11.2 pts
      11 Dec 08:33 LO-CRUDE lots 24 -> 5: +7.3k -> +1.5k (-5.8k) | size only | ended +15.5 pts
      11 Dec 09:15 LO-CRUDE lots 24 -> 5: +6.8k -> +1.4k (-5.4k) | size only | ended +14.5 pts
      11 Dec 11:19 LO-CRUDE lots 24 -> 5: +6.3k -> +1.4k (-4.9k) | size only | ended +13.4 pts
      30 Nov 08:11 LO-CRUDE lots 8 -> 5: +4.8k -> +0.3k (-4.5k) | size only | ended +30.1 pts
      02 Dec 07:19 LO-BOND lots 2 -> 2: +8.3k -> +4.7k (-3.5k) | unchanged | ended +207.0 pts
      10 Dec 23:34 AS-PNF lots 18 -> 11: +3.8k -> +0.4k (-3.3k) | size only | ended +10.7 pts
      11 Dec 04:10 AS-PNF lots 9 -> 9: +4.2k -> +1.1k (-3.2k) | unchanged | ended +23.8 pts
      11 Dec 05:00 AS-PNF lots 9 -> 9: +4.2k -> +1.1k (-3.1k) | unchanged | ended +23.3 pts
      25 Nov 12:23 LO-CRUDE lots 6 -> 5: +3.6k -> +1.2k (-2.4k) | size only | ended +30.0 pts
      01 Dec 11:08 LO-CRUDE lots 8 -> 5: +4.8k -> +2.4k (-2.4k) | size only | ended +29.9 pts
      11 Dec 01:34 KO-RVWB lots 9 -> 8: +8.3k -> +6.1k (-2.2k) | size only | ended +46.2 pts
      25 Nov 04:50 AS-RSI lots 3 -> 3: +3.6k -> +1.4k (-2.2k) | unchanged | ended +60.1 pts
      02 Dec 01:26 KO-RVWB lots 3 -> 3: +3.6k -> +1.4k (-2.2k) | unchanged | ended +59.9 pts
      10 Dec 07:55 kolnb09 lots 4 -> 4: +3.2k -> +1.2k (-2.0k) | unchanged | ended +39.9 pts
      11 Dec 12:42 LO-CRUDE lots 12 -> 5: +3.3k -> +1.4k (-1.9k) | size only | ended +14.0 pts
      03 Dec 11:00 kolnb09 lots 1 -> 1: +0.8k -> -0.7k (-1.5k) | unchanged | ended +40.0 pts
      25 Nov 00:30 AS-FADE lots 1 -> 1: +0.9k -> -0.5k (-1.4k) | unchanged | ended +45.0 pts
      26 Nov 23:06 AS-PNF lots 3 -> 3: +2.4k -> +0.9k (-1.4k) | unchanged | ended +39.6 pts
      25 Nov 01:34 AS-FADE lots 1 -> 1: +0.9k -> -0.5k (-1.4k) | unchanged | ended +45.0 pts
      11 Dec 01:02 AS-FADE lots 3 -> 3: +2.3k -> +0.9k (-1.4k) | unchanged | ended +38.9 pts
      25 Nov 08:50 LO-CRUDE lots 6 -> 5: +3.6k -> +2.4k (-1.2k) | size only | ended +29.9 pts
      24 Nov 09:00 LO-CRUDE lots 6 -> 5: +3.6k -> +2.4k (-1.1k) | size only | ended +29.9 pts
      11 Dec 10:36 LO-IMB lots 3 -> 3: +1.8k -> +0.7k (-1.1k) | unchanged | ended +30.0 pts