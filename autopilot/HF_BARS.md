# HF_BARS (IRX_, 30 Nov 2026; research only; relay order 1322Z item 2 + addenda 1326Z / 1331Z)

## ANSWER FIRST
- **RV bars are built from the print table by the rule in the order and exist as rows on servers C and D** (`/mnt/l2/l2vast/_bars/<row>/<YYYYMM>.parquet`, 2023-04 to 2026-11, prints end 13 Nov; th_bars schema + fpx/fts, ticks; row ids `rv_<body ticks>_<reversal>`). The template cell **rv_12_8** and rv_10_8, rv_12_20, rv_25_5 first, then the body sweep **rv_5..50 step 5 x reversal 3..20 (all 180 cells)** plus rv_12_3..20. Heikin-Ashi of rv_10_8 and rv_12_8 (`ha_rv_10_8`, `ha_rv_12_8`, on C).
- **Frequency requirement (>= 10 trades per session): met with room.** Median bars per day / per session are in table 1: rv_12_8 gives 196 bars in NY AM and 128 in NY PM per day; even the slow rv_25_5 gives 71 and 47. A book needs only about one signal per 5-20 bars to reach 10 trades per session in NY.
- **Validation (each builder against an independent plain-python restatement, bar for bar):** RV: 10 row specs x 3 days (rv_12_8, rv_10_8, rv_12_20, rv_25_5, rv_5_3, rv_50_20, rv_30_12, rv_12_3, rv_20_10, rv_15_6): 0 mismatching bars (OHLC, volume, first / last print time, revealing print); UniRenko / grid renko / line break: all 97 rows x 3 days, same bar count and same open / close, 0 mismatches. Invariants on every bar of every row: h >= max(o,c), l <= min(o,c), known_ts >= t1.
- **No look-ahead:** a bar's `known_ts` is the timestamp of the print that REVEALS the bar is complete: for a print exactly AT a limit it is the bar's own last print (known_ts = t1); for a print BEYOND a limit the bar ended on the previous print but is only known at the beyond print (known_ts > t1). Trade only after known_ts; the order stamp is known_ts + 1 s. 86% (rv_12_8) to 97% (rv_20_10) of bars are 'AT' completions.
- **What the box could already reproduce, what is new:** ALREADY had time, tick, volume, dollar, range, classic / mean / flex / wick renko, symmetric UniRenko, 3-line break, Kagi, P&F, CUSUM, directional change, trend / momentum bars and imbalance / delta families (BAR_REGISTRY has 44 ids; the W-BAR store has 503 rows, bars_c 106). **NEW, built here:** RV (reversal) bars, UniRenko with trend != reversal, grid-aligned asymmetric renko, N-line break on tick boxes (N up to 80, box 1-8 ticks), Heikin-Ashi of a fast base.
- **Needs bar code from Josh:** ids 2019 and 620, UniRenko 7/23/26, 'test-20' and 'line break 80 on 1 tick' are readings, not reproductions: section 7.

## 1. The RV rule as built (identical in the numba builder and the validator)
Per trading day (label day = ET + 6 h date; resets 18:00 ET). body B ticks, reversal V. First print p0: A = floor(p0 / B) x B; catHigh = A + B, catLow = A - B. For each print p: inside (catLow < p < catHigh): the bar accumulates. **p == catHigh:** the bar completes with this print (close = catHigh); catHigh += B until price <= catHigh (one step), catLow = catHigh - (V+1) x B. **p == catLow:** completes; catLow -= B until price >= catLow, catHigh = catLow + (V+1) x B. **p > catHigh (BEYOND):** the previous bar ended at the previous print and is revealed by this print; this print opens a new bar; catHigh += B until p <= catHigh; catLow = catHigh - (V+1) x B. Mirrored below. A beyond print directly after a completion opens the new bar without creating an empty bar. The last, unfinished bar of the day is written with part = 1 (never a signal bar). A bar therefore closes one body in the trend direction or (V+1) bodies against it. Ambiguities in my reading (not testable without his code): (i) the body-aligned start price (floor to the body grid) and whether catHigh starts at A+B or first print + B (affects only the first bar of a day), (ii) a beyond print landing exactly on the new limit (I do not complete the new bar on its opening print), (iii) whether his close for a 'beyond' completion is the last inside print (mine) or the limit price.

## 2. Fifty RV 10/8 bars inline (2026-04-06, first 50 bars of the NY AM session; O/H/L/C in points; body = |C - O| in ticks; kind = direction versus the previous bar; completion = AT limit (known at the bar's last print) or beyond (known at the next print))
```
ts_known_ET,O,H,L,C,prints,body_ticks,bar_kind,completion
09:30:01.060,24257.25,24276.75,24257.25,24276.75,581,78,trend,beyond (known at next print)
09:30:01.086,24278.00,24279.50,24278.00,24279.50,16,6,trend,beyond (known at next print)
09:30:01.086,24280.75,24282.50,24280.75,24282.50,6,7,trend,AT limit
09:30:01.118,24282.75,24285.00,24280.25,24285.00,19,9,trend,AT limit
09:30:02.107,24285.00,24287.50,24273.75,24287.50,181,10,trend,AT limit
09:30:02.671,24287.75,24290.00,24283.75,24290.00,102,9,trend,AT limit
09:30:03.010,24290.25,24292.00,24286.00,24292.00,36,7,trend,beyond (known at next print)
09:30:03.023,24292.75,24295.00,24292.75,24295.00,6,9,trend,AT limit
09:30:03.299,24295.00,24297.50,24292.75,24297.50,51,10,trend,AT limit
09:30:06.731,24296.75,24300.00,24290.00,24300.00,376,13,trend,AT limit
09:30:06.865,24300.00,24302.50,24300.00,24302.50,29,10,trend,AT limit
09:30:07.918,24303.00,24305.00,24298.50,24305.00,67,8,trend,AT limit
09:30:07.953,24305.25,24306.50,24305.25,24306.50,8,5,trend,beyond (known at next print)
09:30:07.994,24308.00,24310.00,24308.00,24310.00,17,8,trend,AT limit
09:30:08.779,24310.00,24312.00,24303.00,24312.00,74,8,trend,beyond (known at next print)
09:30:09.092,24313.00,24315.00,24311.75,24315.00,21,8,trend,AT limit
09:30:09.300,24315.00,24317.50,24313.75,24317.50,41,10,trend,AT limit
09:30:09.538,24317.75,24320.00,24317.25,24320.00,18,9,trend,AT limit
09:30:09.715,24318.25,24322.50,24318.25,24322.50,30,17,trend,AT limit
09:30:30.584,24322.75,24324.75,24302.50,24302.50,972,81,reversal,AT limit
09:30:30.707,24302.50,24302.50,24300.00,24300.00,15,10,trend,AT limit
09:30:30.743,24300.00,24300.00,24297.50,24297.50,3,10,trend,AT limit
09:30:49.673,24297.25,24317.50,24295.50,24317.50,571,81,reversal,AT limit
09:30:53.890,24317.75,24320.00,24313.50,24320.00,123,9,trend,AT limit
09:30:54.329,24320.00,24322.50,24320.00,24322.50,34,10,trend,AT limit
09:30:54.528,24321.75,24325.00,24321.50,24325.00,15,13,trend,AT limit
09:30:55.181,24323.50,24327.50,24323.25,24327.50,31,16,trend,AT limit
09:31:00.025,24327.75,24330.00,24323.00,24330.00,210,9,trend,AT limit
09:31:01.285,24329.75,24332.25,24322.00,24332.25,109,10,trend,AT limit
09:31:01.294,24332.75,24335.00,24332.75,24335.00,7,9,trend,AT limit
09:31:08.054,24335.25,24337.00,24322.50,24337.00,379,7,trend,beyond (known at next print)
09:31:08.074,24337.75,24340.00,24337.75,24340.00,14,9,trend,AT limit
09:31:08.386,24338.75,24342.50,24338.00,24342.50,47,15,trend,AT limit
09:31:08.407,24342.75,24345.00,24342.75,24345.00,16,9,trend,AT limit
09:31:08.730,24345.25,24347.50,24344.25,24347.50,32,9,trend,AT limit
09:31:12.082,24347.75,24350.00,24341.50,24350.00,204,9,trend,AT limit
09:31:28.588,24350.00,24351.50,24330.00,24330.00,572,80,reversal,AT limit
09:32:03.700,24330.00,24350.00,24329.00,24350.00,857,80,reversal,AT limit
09:32:05.133,24350.00,24352.50,24348.00,24352.50,54,10,trend,AT limit
09:32:05.133,24353.00,24355.00,24353.00,24355.00,10,8,trend,AT limit
09:32:05.193,24355.00,24357.50,24354.25,24357.50,24,10,trend,AT limit
09:32:22.785,24358.00,24358.00,24337.50,24337.50,409,82,reversal,AT limit
09:32:22.785,24337.25,24337.25,24335.00,24335.00,11,9,trend,AT limit
09:32:24.294,24335.00,24338.50,24332.50,24332.50,63,10,trend,AT limit
09:32:25.556,24331.50,24332.75,24330.00,24330.00,30,6,trend,AT limit
09:32:25.592,24330.00,24330.00,24327.50,24327.50,14,10,trend,AT limit
09:32:35.363,24327.50,24334.50,24325.00,24325.00,181,10,trend,AT limit
09:32:44.226,24325.00,24329.50,24322.75,24322.75,211,9,trend,beyond (known at next print)
09:32:44.246,24321.75,24322.25,24320.00,24320.00,11,7,trend,AT limit
09:32:44.393,24320.00,24320.25,24317.50,24317.50,11,10,trend,AT limit
```

## 3. Table 1: template rows, median bars per session per day (all days 2023-04..2026-11)
| row id | bars/day | Asia | London | Pre | NY AM | NY PM | Close |
|---|---|---|---|---|---|---|---|
| rv_12_8 | 542 | 55 | 74 | 27 | 196 | 128 | 11 |
| rv_10_8 | 781 | 77 | 106 | 39 | 280 | 186 | 14 |
| rv_12_20 | 222 | 26 | 30 | 12 | 82 | 52 | 8 |
| rv_25_5 | 200 | 20 | 27 | 10 | 71 | 47 | 5 |

Rows `rv_12_8`, `rv_10_8`, `rv_12_20`, `rv_25_5` on C and D; `ha_rv_10_8`, `ha_rv_12_8` on C. Builder: `code/irx/IRX_hfbars.py build <rows> <first YYYYMM> <last YYYYMM> <outdir> <nproc>` (kernel `rv_bounds`). Validated: Y.

## 4. Table 2: RV sweep (rv_<body>_<reversal>, validated Y: shared kernel + 10 spot specs): median bars per session
**NY AM bars per day**
| body \ reversal | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5 | 2979 | 2255 | 1811 | 1504 | 1292 | 1129 | 1003 | 899 | 818 | 748 | 690 | 639 | 595 | 560 | 528 | 498 | 472 | 446 |
| 10 | 751 | 565 | 452 | 374 | 320 | 280 | 250 | 223 | 202 | 187 | 172 | 158 | 149 | 140 | 132 | 125 | 119 | 115 |
| 15 | 334 | 250 | 199 | 168 | 142 | 123 | 110 | 99 | 91 | 84 | 78 | 74 | 69 | 65 | 61 | 57 | 55 | 53 |
| 20 | 187 | 140 | 112 | 93 | 80 | 70 | 63 | 58 | 53 | 48 | 45 | 42 | 40 | 38 | 36 | 35 | 34 | 32 |
| 25 | 120 | 89 | 71 | 59 | 51 | 45 | 41 | 37 | 34 | 32 | 30 | 28 | 27 | 26 | 24 | 23 | 23 | 22 |
| 30 | 83 | 62 | 49 | 42 | 37 | 33 | 29 | 26 | 25 | 23 | 22 | 21 | 19 | 19 | 18 | 17 | 17 | 16 |
| 35 | 61 | 46 | 37 | 31 | 27 | 24 | 22 | 20 | 19 | 18 | 17 | 16 | 15 | 14 | 14 | 13 | 13 | 12 |
| 40 | 47 | 35 | 29 | 24 | 21 | 19 | 18 | 16 | 15 | 14 | 13 | 13 | 12 | 12 | 11 | 10 | 10 | 10 |
| 45 | 37 | 28 | 23 | 20 | 17 | 16 | 14 | 13 | 12 | 11 | 11 | 10 | 10 | 9 | 9 | 9 | 8 | 8 |
| 50 | 30 | 23 | 19 | 16 | 14 | 13 | 12 | 11 | 10 | 10 | 9 | 9 | 8 | 8 | 8 | 8 | 7 | 7 |

**NY PM bars per day**
| body \ reversal | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5 | 2013 | 1507 | 1199 | 999 | 855 | 746 | 661 | 594 | 538 | 492 | 452 | 421 | 392 | 367 | 347 | 326 | 309 | 296 |
| 10 | 496 | 373 | 297 | 246 | 210 | 186 | 163 | 146 | 134 | 123 | 114 | 106 | 100 | 93 | 88 | 83 | 79 | 75 |
| 15 | 221 | 166 | 133 | 110 | 94 | 83 | 74 | 66 | 61 | 55 | 52 | 48 | 45 | 42 | 40 | 38 | 36 | 34 |
| 20 | 123 | 92 | 74 | 61 | 53 | 47 | 42 | 38 | 34 | 31 | 29 | 28 | 26 | 24 | 23 | 22 | 21 | 20 |
| 25 | 80 | 59 | 47 | 40 | 34 | 30 | 27 | 24 | 23 | 21 | 19 | 18 | 17 | 16 | 15 | 15 | 14 | 14 |
| 30 | 56 | 41 | 33 | 28 | 24 | 21 | 19 | 17 | 16 | 15 | 14 | 13 | 12 | 12 | 12 | 11 | 11 | 10 |
| 35 | 40 | 30 | 24 | 20 | 18 | 16 | 14 | 13 | 12 | 11 | 11 | 10 | 10 | 9 | 9 | 9 | 9 | 9 |
| 40 | 30 | 24 | 19 | 16 | 14 | 12 | 11 | 10 | 10 | 9 | 9 | 8 | 8 | 8 | 8 | 7 | 7 | 7 |
| 45 | 24 | 18 | 15 | 12 | 11 | 10 | 9 | 8 | 8 | 7 | 7 | 7 | 7 | 7 | 7 | 6 | 6 | 6 |
| 50 | 20 | 15 | 12 | 10 | 9 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 5 | 5 |

**Asia bars per night**
| body \ reversal | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5 | 787 | 596 | 475 | 398 | 338 | 298 | 263 | 239 | 217 | 198 | 183 | 172 | 162 | 154 | 145 | 137 | 131 | 125 |
| 10 | 200 | 151 | 120 | 101 | 87 | 77 | 70 | 64 | 59 | 54 | 50 | 47 | 44 | 41 | 40 | 37 | 36 | 35 |
| 15 | 89 | 68 | 55 | 46 | 40 | 36 | 32 | 29 | 27 | 26 | 23 | 22 | 21 | 20 | 19 | 18 | 18 | 18 |
| 20 | 51 | 39 | 31 | 26 | 23 | 21 | 18 | 17 | 16 | 15 | 14 | 14 | 13 | 13 | 13 | 13 | 12 | 12 |
| 25 | 33 | 25 | 20 | 18 | 15 | 14 | 12 | 12 | 11 | 11 | 10 | 10 | 10 | 10 | 9 | 9 | 9 | 9 |
| 30 | 23 | 18 | 15 | 13 | 11 | 10 | 9 | 9 | 9 | 9 | 8 | 8 | 8 | 8 | 8 | 7 | 7 | 7 |
| 35 | 17 | 13 | 11 | 10 | 9 | 8 | 8 | 8 | 7 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 |
| 40 | 13 | 11 | 9 | 8 | 7 | 7 | 6 | 6 | 6 | 6 | 6 | 6 | 6 | 5 | 5 | 5 | 5 | 5 |
| 45 | 11 | 9 | 7 | 6 | 6 | 6 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 4 |
| 50 | 9 | 7 | 6 | 5 | 5 | 5 | 5 | 5 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 |


## 5. Table 3: UniRenko (uni_<trend>_<reversal>), grid-aligned asymmetric renko (gren_<trend>_<reversal>), N-line break (lbk_<N>_<box ticks>): median bars per session per day (all validated Y)
| row id | bars/day | Asia | London | Pre | NY AM | NY PM | Close |
|---|---|---|---|---|---|---|---|
| gren_10_20 | 3182 | 306 | 420 | 159 | 1135 | 756 | 61 |
| gren_10_30 | 2133 | 204 | 282 | 105 | 751 | 496 | 41 |
| gren_10_40 | 1600 | 154 | 212 | 80 | 565 | 373 | 30 |
| gren_10_60 | 1066 | 105 | 141 | 53 | 374 | 246 | 19 |
| gren_10_80 | 790 | 80 | 106 | 39 | 280 | 186 | 14 |
| gren_14_112 | 403 | 42 | 53 | 20 | 141 | 93 | 8 |
| gren_14_28 | 1622 | 159 | 214 | 81 | 581 | 383 | 32 |
| gren_14_42 | 1094 | 104 | 143 | 54 | 382 | 254 | 20 |
| gren_14_56 | 816 | 80 | 107 | 40 | 289 | 189 | 15 |
| gren_14_84 | 540 | 55 | 72 | 27 | 192 | 126 | 10 |
| gren_20_120 | 262 | 27 | 35 | 14 | 93 | 61 | 6 |
| gren_20_160 | 198 | 21 | 26 | 10 | 70 | 47 | 6 |
| gren_20_40 | 796 | 75 | 106 | 39 | 282 | 187 | 15 |
| gren_20_60 | 532 | 52 | 70 | 26 | 187 | 123 | 10 |
| gren_20_80 | 394 | 39 | 53 | 19 | 140 | 92 | 8 |
| gren_30_120 | 176 | 18 | 23 | 9 | 62 | 41 | 4 |
| gren_30_180 | 118 | 13 | 16 | 6 | 42 | 28 | 4 |
| gren_30_240 | 89 | 10 | 12 | 5 | 33 | 21 | 4 |
| gren_30_60 | 354 | 35 | 46 | 17 | 126 | 84 | 7 |
| gren_30_90 | 236 | 24 | 31 | 12 | 83 | 56 | 5 |
| gren_40_120 | 132 | 14 | 18 | 7 | 47 | 30 | 3 |
| gren_40_160 | 99 | 11 | 13 | 5 | 35 | 24 | 3 |
| gren_40_240 | 65 | 8 | 9 | 4 | 24 | 16 | 3 |
| gren_40_320 | 50 | 7 | 8 | 4 | 19 | 12 | 3 |
| gren_40_80 | 198 | 19 | 26 | 10 | 70 | 47 | 4 |
| gren_5_10 | 12170 | 1190 | 1646 | 604 | 4477 | 3014 | 242 |
| gren_5_15 | 8374 | 809 | 1112 | 413 | 3020 | 2025 | 162 |
| gren_5_20 | 6376 | 614 | 841 | 315 | 2273 | 1512 | 124 |
| gren_5_30 | 4245 | 409 | 562 | 209 | 1505 | 1003 | 80 |
| gren_5_40 | 3198 | 308 | 424 | 159 | 1129 | 746 | 59 |
| gren_7_14 | 6368 | 616 | 848 | 315 | 2314 | 1559 | 123 |
| gren_7_21 | 4332 | 420 | 568 | 217 | 1537 | 1035 | 84 |
| gren_7_28 | 3256 | 315 | 426 | 160 | 1160 | 774 | 62 |
| gren_7_42 | 2178 | 208 | 285 | 108 | 770 | 509 | 40 |
| gren_7_56 | 1631 | 159 | 215 | 80 | 577 | 376 | 30 |
| lbk_10_1 | 27992 | 2304 | 3391 | 1290 | 11043 | 7754 | 584 |
| lbk_10_2 | 8834 | 793 | 1163 | 417 | 3437 | 2310 | 178 |
| lbk_10_4 | 2532 | 249 | 342 | 119 | 958 | 633 | 50 |
| lbk_10_8 | 667 | 75 | 91 | 33 | 246 | 165 | 14 |
| lbk_20_1 | 15646 | 1320 | 1962 | 700 | 6201 | 4212 | 317 |
| lbk_20_2 | 4640 | 449 | 609 | 215 | 1790 | 1209 | 92 |
| lbk_20_4 | 1264 | 140 | 174 | 62 | 466 | 315 | 27 |
| lbk_20_8 | 368 | 52 | 49 | 19 | 130 | 81 | 12 |
| lbk_3_1 | 69720 | 5521 | 8214 | 3118 | 27064 | 19804 | 1583 |
| lbk_3_2 | 25512 | 2183 | 3236 | 1215 | 9832 | 6927 | 541 |
| lbk_3_4 | 8104 | 734 | 1078 | 395 | 3096 | 2096 | 166 |
| lbk_3_8 | 2306 | 217 | 320 | 114 | 854 | 569 | 45 |
| lbk_40_1 | 8478 | 766 | 1052 | 375 | 3308 | 2232 | 170 |
| lbk_40_2 | 2380 | 252 | 314 | 111 | 913 | 611 | 51 |
| lbk_40_4 | 697 | 99 | 95 | 35 | 254 | 160 | 23 |
| lbk_40_8 | 214 | 46 | 32 | 15 | 72 | 44 | 12 |
| lbk_5_1 | 48065 | 3874 | 5749 | 2185 | 18676 | 13498 | 1050 |
| lbk_5_2 | 16572 | 1438 | 2096 | 788 | 6387 | 4423 | 346 |
| lbk_5_4 | 4966 | 454 | 677 | 242 | 1875 | 1264 | 99 |
| lbk_5_8 | 1378 | 137 | 184 | 65 | 512 | 334 | 27 |
| lbk_80_1 | 4430 | 429 | 559 | 180 | 1728 | 1174 | 96 |
| lbk_80_2 | 1319 | 176 | 175 | 64 | 480 | 309 | 43 |
| lbk_80_4 | 415 | 87 | 61 | 28 | 142 | 86 | 22 |
| lbk_80_8 | 161 | 46 | 27 | 13 | 47 | 31 | 12 |
| uni_10_20 | 3202 | 309 | 419 | 157 | 1134 | 759 | 62 |
| uni_10_30 | 2118 | 202 | 282 | 106 | 752 | 502 | 41 |
| uni_10_40 | 1594 | 151 | 212 | 79 | 567 | 372 | 30 |
| uni_10_60 | 1064 | 105 | 141 | 52 | 377 | 246 | 20 |
| uni_10_80 | 790 | 80 | 106 | 39 | 280 | 183 | 15 |
| uni_14_112 | 402 | 41 | 54 | 20 | 142 | 94 | 9 |
| uni_14_28 | 1628 | 158 | 214 | 81 | 574 | 383 | 31 |
| uni_14_42 | 1084 | 105 | 142 | 54 | 382 | 256 | 20 |
| uni_14_56 | 813 | 80 | 107 | 40 | 285 | 188 | 15 |
| uni_14_84 | 535 | 54 | 72 | 27 | 190 | 126 | 10 |
| uni_20_120 | 262 | 27 | 35 | 13 | 92 | 61 | 6 |
| uni_20_160 | 199 | 21 | 26 | 10 | 70 | 46 | 6 |
| uni_20_40 | 792 | 76 | 106 | 39 | 284 | 187 | 15 |
| uni_20_60 | 532 | 53 | 70 | 26 | 188 | 123 | 10 |
| uni_20_80 | 396 | 40 | 53 | 20 | 141 | 92 | 8 |
| uni_30_120 | 174 | 18 | 23 | 9 | 62 | 42 | 4 |
| uni_30_180 | 117 | 13 | 16 | 6 | 42 | 28 | 4 |
| uni_30_240 | 88 | 10 | 12 | 5 | 32 | 21 | 4 |
| uni_30_60 | 352 | 35 | 46 | 17 | 124 | 82 | 7 |
| uni_30_90 | 234 | 24 | 31 | 12 | 83 | 55 | 5 |
| uni_40_120 | 134 | 14 | 18 | 7 | 46 | 30 | 4 |
| uni_40_160 | 99 | 11 | 13 | 5 | 35 | 23 | 3 |
| uni_40_240 | 67 | 8 | 9 | 4 | 24 | 16 | 3 |
| uni_40_320 | 51 | 7 | 8 | 4 | 19 | 12 | 3 |
| uni_40_80 | 198 | 20 | 27 | 10 | 70 | 45 | 4 |
| uni_5_10 | 12172 | 1189 | 1644 | 607 | 4448 | 3030 | 242 |
| uni_5_15 | 8362 | 809 | 1116 | 414 | 3008 | 2031 | 162 |
| uni_5_20 | 6362 | 609 | 838 | 317 | 2273 | 1523 | 124 |
| uni_5_30 | 4230 | 405 | 559 | 210 | 1505 | 1008 | 81 |
| uni_5_40 | 3184 | 309 | 422 | 158 | 1124 | 745 | 59 |
| uni_7_14 | 6347 | 616 | 852 | 316 | 2312 | 1551 | 126 |
| uni_7_21 | 4358 | 412 | 569 | 215 | 1542 | 1028 | 83 |
| uni_7_23 | 3988 | 381 | 526 | 196 | 1408 | 944 | 77 |
| uni_7_26 | 3519 | 336 | 462 | 172 | 1241 | 838 | 67 |
| uni_7_28 | 3258 | 313 | 427 | 161 | 1150 | 768 | 62 |
| uni_7_30 | 3038 | 291 | 405 | 151 | 1071 | 716 | 57 |
| uni_7_42 | 2176 | 209 | 288 | 109 | 770 | 506 | 40 |
| uni_7_56 | 1630 | 160 | 215 | 80 | 571 | 374 | 30 |


## 6. What the box already had (so EX-HF can run those too)
Existing rows scored by the same statistic (2026 days): the W-BAR store carries the fast `ir3x_*` families (flex / mean / range / uni / kagi / line-break / dollar / tick / volume / imbalance) with 16k-36k bars per NY AM session, far above the 10-trade requirement. Top now (by NY AM bars per session): ir3x_flex_2, ir3x_mean_2, ir3x_rng_2, ir3x_dol_30, ir3x_bav_15, ir3x_uni50_2, ir3x_uni_2, ir3x_vol_25. Full per-row tables: irx/fac2/hf_stats_lib.csv (all W-BAR rows) and hf_stats_barsc.csv (bars_c rows) on box 1.

## 7. 'Needs bar code from Josh' (what I could not reproduce and exactly what is ambiguous)
1. **Bar type id 620, UniRenko Value 20 / Value2 80 (relay reading: UniRenko 20/80).** Built as `uni_20_80`: trend brick 20 ticks, reversal 80 ticks, gapless (every bar opens at the previous close; the continuation bar closes 20 ticks beyond, a reversal bar closes 80 ticks beyond the last close the other way; several bars from one gap print). Ambiguous: (a) whether Value2 is the reversal size in ticks (my reading) or in multiples of Value (80 x 20); (b) whether the reversal is measured from the last close (mine) or from the last bar's open; (c) the 'open offset' third parameter of NinjaTrader UniRenko (reversal bar opens at the last close or shifted by the offset); (d) the exact close price on a gap print (mine: the threshold, with the print counted in the bar; his may close at the print).
2. **UniRenko 7/30 and 7/23/26.** `uni_7_30` as above. For 7/23/26 I built `uni_7_23` (offset ignored) and `uni_7_26` (the 26 read as the reversal): needs his statement of what the third number is (an open offset cannot exceed the reversal, so 7/23/26 is inconsistent under that reading).
3. **Bar type id 2019, asymmetric grid renko Value 20 / Value2 80.** Built as `gren_20_80` (and `gren_40_160`): the same continuation / reversal rule anchored on a price grid of 20 ticks (first reference = floor to the grid), so bars open and close on grid lines. Ambiguous: the grid anchor (zero, session open, first print), whether the reversal needs 80 ticks from the last close or 4 grid steps from the last brick open, tick units versus price points, and whether the reversal brick is 20 or 80 ticks tall. gren_20_80 and uni_20_80 have almost identical bar counts (394 vs 396 per day): the readings differ mainly in alignment.
4. **'line break 80 on 1 tick'.** Built as `lbk_80_1`: a new line when price makes a new close beyond the last line by 1 tick; reversal only beyond the extreme of the last 80 lines (also lbk_3_1 and 22 more cells). Ambiguous: NinjaTrader's Line Break bar type has a LINE-COUNT parameter (typically 3) and a base period; '80' could be the line count (mine) or the base period (80 ticks / seconds). The 3-line break on a 1-tick base gives about 70k bars per day (not usable as trading bars); lbk_80_1 about 4.4k per day.
5. **'test-20'.** Not reproducible: no definition at all (name only).
6. **RV details** in section 1 (start alignment, close on a beyond print). The relay's RV text is complete enough that I expect rv_12_8 to match his bars except possibly on the first bar of each day.

## 8. Files and schema
Rows: `/mnt/l2/l2vast/_bars/<row>/<YYYYMM>.parquet` on servers C and D. Columns: sess_id (trading day x 10 + session code of the revealing print: 0 Asia, 1 London, 2 Pre, 3 NY AM, 4 NY PM, 5 Close), bidx, o, h, l, c (int ticks), vol, n, dlt, t0, t1, known_ts, iid, part, fpx, fts, spb. Builder `code/irx/IRX_hfbars.py`; validators `IRX_hfbars_validate.py`, `IRX_hfbars_validate2.py`; stats `IRX_hfbars_stats.py`; page generator `IRX_hf_page.py`. Box 1 holds only this page and the stats csv files (disk guard).
