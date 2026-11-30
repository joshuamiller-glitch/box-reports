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

## 9. Catalogue completion (order of 1:50Z: ALL bar types, Asia first; each family has 3-8 sizes with 10-200 bars per Asia session; row id, builder, validation, bars/day by session)
**Families and where their rows are:** (a) already in the W-BAR store (no rebuild; rows in section 10): time bars (`time_s`, `time_m`), tick (`tick`, `tsf`), volume (`vol`, `vsess`, `vnorm`), dollar (`dol`), range (`rng`), classic / mean / flex / wick / Uni renko (`renko`, `mrenko`, `frenko`, `wrenko`, `urenko`), Kagi, P&F (`pnf`), 3-line break (`lbrk`), swing / pivot-leg bars (`swing_atr`, `swing_pct`, `pasl`), trend / momentum bars (`trend`, `mom`), delta bars (`dlt`), imbalance bars (`tib`, `vib`, `dib`, `trb`, `vrb`, `drb`), CUSUM, directional change, `cdr`, footprint volume (`ir3x_fpv`), plus the fast `ir3x_*` families. (b) built in this order: RV (section 3-4), UniRenko / grid renko (section 5), N-line break on tick boxes (below), **CVD range bars**, **Heikin-Ashi on time / tick / range / volume / dollar bases**, **RV on the 1-minute base** (section 11). Coppock and other 'momentum' bar types: no standard bar definition exists (Coppock is an indicator, not a bar type), so none built. Stacked-imbalance: a footprint FLAG on a bar (needs bid / ask volume per price level), not a bar type; the footprint rows `ir3x_fpv_*` / `vfp` carry the volume-at-price data; imbalance BARS exist as tib / vib / dib.
### 9a. CVD range bars `cvdr_<X>` (new; builder `cvdr_bounds` in IRX_hfbars.py): the bar completes at the print where the running cumulative volume delta inside the bar has moved (max - min) by X contracts, resets each trading day; known_ts = that print. Validated Y (plain-python restatement, 0 mismatches, 8 rows x 3 days). 
| row id | bars/day | Asia | London | Pre | NY AM | NY PM | Close |
|---|---|---|---|---|---|---|---|
| cvdr_800 | 32 | 2 | 2 | 1 | 14 | 11 | 1 |
| cvdr_500 | 69 | 3 | 5 | 2 | 31 | 24 | 2 |
| cvdr_300 | 159 | 8 | 11 | 5 | 69 | 55 | 4 |
| cvdr_200 | 304 | 16 | 22 | 11 | 130 | 105 | 8 |
| cvdr_150 | 476 | 26 | 35 | 17 | 201 | 165 | 13 |
| cvdr_100 | 886 | 50 | 69 | 33 | 370 | 305 | 25 |
| cvdr_75 | 1359 | 78 | 109 | 51 | 563 | 471 | 38 |
| cvdr_50 | 2490 | 145 | 206 | 95 | 1018 | 866 | 72 |

### 9b. Heikin-Ashi bars `ha_<base row>` (new; builder `ha_from` in IRX_hfbars.py: ha_close = (o+h+l+c)/4, ha_open = (previous ha_open + previous ha_close)/2, reset each trading day, high / low include ha open / close; known time = the base bar's known time, so the base's honesty carries over). Validated Y for all 17 rows (plain-python restatement on 2 months, OHLC and known_ts). Bases: time bars 4 / 10 / 30 minutes, tick 300 / 800 / 2000, range 28 / 40 / 80, volume 500 / 1100 / 2600, dollar 500 / 1100 / 2600, RV 10/8 and 12/8.
| row id | bars/day | Asia | London | Pre | NY AM | NY PM | Close |
|---|---|---|---|---|---|---|---|
| ha_rng_80 | 81 | 8 | 11 | 3 | 31 | 20 | 2 |
| ha_tick_2000 | 184 | 11 | 17 | 7 | 75 | 62 | 4 |
| ha_dol_2600 | 214 | 12 | 19 | 8 | 87 | 76 | 6 |
| ha_vol_2600 | 230 | 13 | 20 | 8 | 94 | 81 | 6 |
| ha_time_m_30 | 40 | 15 | 12 | 1 | 4 | 7 | 1 |
| ha_tick_800 | 464 | 28 | 43 | 17 | 189 | 157 | 11 |
| ha_dol_1100 | 510 | 29 | 44 | 18 | 206 | 179 | 14 |
| ha_rng_40 | 330 | 30 | 44 | 13 | 125 | 77 | 5 |
| ha_vol_1100 | 549 | 31 | 48 | 20 | 222 | 193 | 15 |
| ha_time_m_10 | 132 | 47 | 38 | 5 | 14 | 23 | 5 |
| ha_rv_12_8 | 542 | 55 | 74 | 27 | 196 | 128 | 11 |
| ha_rng_28 | 660 | 61 | 90 | 27 | 249 | 157 | 10 |
| ha_dol_500 | 1123 | 64 | 98 | 41 | 454 | 394 | 32 |
| ha_vol_500 | 1210 | 69 | 105 | 44 | 488 | 424 | 34 |
| ha_tick_300 | 1240 | 76 | 116 | 47 | 504 | 419 | 31 |
| ha_rv_10_8 | 781 | 77 | 106 | 39 | 280 | 186 | 14 |
| ha_time_m_4 | 340 | 119 | 97 | 14 | 37 | 59 | 14 |

### 9c. Line break on tick boxes `lbk_<N>_<box ticks>` (new, N = 2, 3, 5, 10, 20, 40, 80; box 1 .. 320 ticks): the box 20-320 rows are the ones in the 10-200 Asia band; all rows validated Y (plain-python restatement, 3 days each). Rows beyond section 5: 
| row id | bars/day | Asia | London | Pre | NY AM | NY PM | Close |
|---|---|---|---|---|---|---|---|
| lbk_10_320 | 4 | 2 | 1 | 1 | 2 | 1 | 1 |
| lbk_2_320 | 5 | 2 | 1 | 1 | 2 | 1 | 1 |
| lbk_3_320 | 4 | 2 | 1 | 1 | 2 | 1 | 1 |
| lbk_5_320 | 4 | 2 | 1 | 1 | 2 | 1 | 1 |
| lbk_3_160 | 10 | 3 | 2 | 1 | 3 | 2 | 1 |
| lbk_5_160 | 9 | 3 | 2 | 1 | 3 | 2 | 1 |
| lbk_10_160 | 9 | 3 | 2 | 1 | 3 | 2 | 1 |
| lbk_2_160 | 13 | 3 | 2 | 1 | 4 | 3 | 1 |
| lbk_5_80 | 21 | 5 | 4 | 2 | 7 | 4 | 2 |
| lbk_10_80 | 18 | 5 | 3 | 2 | 5 | 3 | 2 |
| lbk_3_80 | 30 | 6 | 5 | 2 | 10 | 7 | 2 |
| lbk_2_80 | 44 | 6 | 6 | 3 | 15 | 10 | 2 |
| lbk_10_40 | 41 | 11 | 6 | 3 | 13 | 9 | 3 |
| lbk_5_40 | 66 | 11 | 9 | 4 | 23 | 15 | 3 |
| lbk_3_40 | 107 | 13 | 14 | 6 | 38 | 25 | 3 |
| lbk_2_40 | 165 | 18 | 22 | 8 | 58 | 39 | 4 |
| lbk_10_20 | 126 | 22 | 17 | 7 | 43 | 28 | 5 |
| lbk_5_20 | 238 | 28 | 31 | 12 | 84 | 56 | 6 |
| lbk_3_20 | 401 | 41 | 54 | 19 | 144 | 96 | 9 |
| lbk_2_20 | 626 | 61 | 87 | 31 | 228 | 150 | 12 |

Other families already in the store with sizes in the Asia band (no new rows needed): counts per family in section 10. Families with fewer than 3 rows in the band: `time_s` (0: its 6 sizes give 640-5,100 bars per Asia session, too fast; use `time_m` / `tsf`, 10 and 10 rows in the band) and the fast `ir3x_*` families (1-5 rows each; they are the high-frequency rows, not size sweeps).

## 10. The library's own existing rows that already give >= 10 bars per Asia session (EX-HF can use them now; no rebuild)
**W-BAR store (`/mnt/l2/l2vast/_bars/<row>/`, th_bars schema; ALL of them are on server C; the 94 `ir3x_*` rows exist only on C (another agent's rows, not on box 1 or D), the other 155 are on D too): 249 of 503 rows have 10-200 bars per Asia session** (all rows with >= 10 are usable; the upper bound 200 is only the order's band). Rows per family in the band: cdr 3, cusum 4, dchg 4, dib 5, dlt 4, dol 7, drb 4, frenko 4, ir3x_bav 2, ir3x_cdr 2, ir3x_dib 2, ir3x_dlt 3, ir3x_dol 4, ir3x_drb 3, ir3x_flex 2, ir3x_fpv 4, ir3x_kagi 3, ir3x_lb3 2, ir3x_mean 3, ir3x_med 3, ir3x_pnf 5, ir3x_rk 5, ir3x_rkatr 1, ir3x_rkatr_0p3 1, ir3x_rkatr_0p45 1, ir3x_rkatr_0p7 1, ir3x_rko50 2, ir3x_rksr_0p04 1, ir3x_rksr_0p06 1, ir3x_rksr_0p1 1, ir3x_rksr_0p15 1, ir3x_rng 3, ir3x_rngatr 1, ir3x_rngatr_0p7 1, ir3x_rngatr_1p5 1, ir3x_rngsr_0p1 1, ir3x_rngsr_0p15 1, ir3x_tib 2, ir3x_tik 4, ir3x_tms 3, ir3x_trb 3, ir3x_unatr 1, ir3x_unatr_0p45 1, ir3x_unatr_0p7 1, ir3x_unatr_1p5 1, ir3x_uni 3, ir3x_uni50 1, ir3x_vib 2, ir3x_vol 4, ir3x_vrb 3, ir3x_vses 4, kagi 4, lbrk 8, mom 4, mrenko 4, pasl 6, pnf 5, renko 4, rng 4, swing_atr 4, swing_pct 3, tib 5, tick 6, time_m 10, trb 5, trend 4, tsf 10, urenko 4, vib 5, vnorm 6, vol 7, vrb 4, vsess 4, wrenko 4. Full table sorted by Asia bars per session (median per night over 2026 days; columns are medians per session per day):
| row id | bars/day | Asia | London | Pre | NY AM | NY PM | Close |
|---|---|---|---|---|---|---|---|
| drb_3500 | 104 | 10 | 9 | 3 | 44 | 33 | 2 |
| ir3x_unatr_1p5 | 75 | 10 | 19 | 0 | 34 | 4 | 0 |
| swing_atr_0.9 | 64 | 10 | 9 | 3 | 23 | 11 | 2 |
| pasl_56 | 58 | 10 | 9 | 3 | 17 | 12 | 2 |
| time_m_45 | 28 | 10 | 8 | 1 | 3 | 5 | 1 |
| mrenko_56 | 68 | 11 | 10 | 3 | 24 | 11 | 2 |
| ir3x_rk_30 | 57 | 11 | 8 | 0 | 23 | 10 | 0 |
| ir3x_rksr_0p15 | 48 | 11 | 12 | 0 | 11 | 11 | 0 |
| lbrk_5_40 | 61 | 11 | 10 | 4 | 17 | 11 | 3 |
| trb_3500 | 110 | 11 | 10 | 4 | 45 | 34 | 2 |
| tsf_2_2000 | 135 | 11 | 11 | 4 | 53 | 48 | 4 |
| pnf_20 | 66 | 11 | 10 | 3 | 23 | 12 | 2 |
| ir3x_rkatr_1 | 85 | 12 | 22 | 0 | 38 | 5 | 0 |
| dlt_250 | 145 | 12 | 10 | 4 | 63 | 46 | 4 |
| ir3x_pnf_16 | 64 | 12 | 9 | 0 | 27 | 12 | 0 |
| vrb_3500 | 135 | 12 | 12 | 4 | 57 | 42 | 3 |
| tick_3200 | 117 | 12 | 11 | 4 | 47 | 35 | 3 |
| tib_25000 | 137 | 12 | 6 | 2 | 70 | 35 | 1 |
| lbrk_3_40 | 74 | 12 | 12 | 4 | 22 | 12 | 3 |
| ir3x_dlt_240 | 129 | 12 | 9 | 0 | 63 | 42 | 0 |
| dol_4000 | 135 | 13 | 13 | 4 | 55 | 44 | 4 |
| vol_4000 | 150 | 14 | 14 | 5 | 60 | 48 | 4 |
| rng_80 | 95 | 15 | 15 | 4 | 34 | 17 | 2 |
| time_m_30 | 40 | 15 | 12 | 1 | 4 | 7 | 1 |
| swing_pct_12 | 90 | 15 | 14 | 4 | 33 | 17 | 2 |
| frenko_80 | 99 | 15 | 14 | 4 | 34 | 17 | 3 |
| cusum_80 | 96 | 15 | 15 | 4 | 34 | 17 | 2 |
| vnorm_80 | 87 | 15 | 12 | 3 | 33 | 16 | 2 |
| tsf_5_200 | 266 | 16 | 18 | 8 | 100 | 109 | 10 |
| ir3x_vses_15 | 61 | 16 | 15 | 0 | 15 | 15 | 0 |
| dib_25000 | 232 | 16 | 9 | 2 | 120 | 76 | 2 |
| dchg_56 | 102 | 16 | 15 | 4 | 37 | 19 | 2 |
| wrenko_40 | 101 | 16 | 16 | 4 | 36 | 17 | 2 |
| urenko_56 | 102 | 16 | 16 | 4 | 36 | 17 | 2 |
| tsf_10_60 | 208 | 16 | 20 | 7 | 75 | 72 | 8 |
| kagi_56 | 102 | 16 | 15 | 4 | 37 | 19 | 2 |
| renko_40 | 101 | 16 | 16 | 4 | 36 | 17 | 2 |
| trend_40 | 101 | 16 | 16 | 4 | 36 | 17 | 2 |
| mom_56 | 102 | 16 | 16 | 4 | 36 | 17 | 2 |
| pasl_40 | 94 | 16 | 15 | 6 | 28 | 18 | 3 |
| ir3x_tik_2560 | 145 | 17 | 13 | 0 | 66 | 46 | 0 |
| ir3x_fpv_3200 | 164 | 18 | 14 | 0 | 73 | 55 | 0 |
| ir3x_vol_3200 | 164 | 18 | 14 | 0 | 73 | 55 | 0 |
| drb_2000 | 207 | 18 | 17 | 6 | 90 | 64 | 4 |
| tick_2000 | 188 | 19 | 18 | 7 | 75 | 57 | 4 |
| tsf_2_1200 | 227 | 19 | 19 | 7 | 88 | 80 | 7 |
| ir3x_rngatr_1p5 | 142 | 19 | 36 | 0 | 66 | 7 | 0 |
| trb_2000 | 205 | 20 | 19 | 7 | 84 | 62 | 5 |
| mrenko_40 | 134 | 21 | 20 | 5 | 47 | 23 | 3 |
| vib_40000 | 208 | 21 | 14 | 3 | 92 | 67 | 3 |
| pnf_14 | 138 | 21 | 20 | 5 | 50 | 25 | 3 |
| dol_2600 | 210 | 21 | 20 | 7 | 86 | 68 | 6 |
| ir3x_dol_4000 | 185 | 21 | 16 | 0 | 83 | 60 | 0 |
| cdr_250 | 228 | 21 | 18 | 7 | 98 | 74 | 6 |
| ir3x_cdr_240 | 208 | 21 | 14 | 0 | 99 | 67 | 0 |
| ir3x_pnf_12 | 113 | 22 | 18 | 0 | 48 | 21 | 0 |
| ir3x_unatr_1 | 167 | 22 | 42 | 0 | 76 | 9 | 0 |
| vol_2600 | 232 | 22 | 22 | 8 | 92 | 75 | 6 |
| ir3x_med_24 | 114 | 23 | 18 | 0 | 50 | 20 | 0 |
| ir3x_rksr_0p1 | 108 | 23 | 26 | 0 | 24 | 24 | 0 |
| vrb_2000 | 301 | 23 | 22 | 8 | 141 | 90 | 6 |
| time_m_20 | 64 | 23 | 19 | 2 | 7 | 11 | 2 |
| ir3x_rkatr_0p7 | 170 | 23 | 44 | 0 | 76 | 10 | 0 |
| swing_atr_0.6 | 148 | 24 | 22 | 6 | 56 | 27 | 3 |
| ir3x_rk_20 | 127 | 24 | 19 | 0 | 54 | 22 | 0 |
| pasl_28 | 151 | 26 | 24 | 9 | 42 | 26 | 5 |
| tib_15000 | 252 | 26 | 18 | 3 | 121 | 69 | 2 |
| lbrk_5_20 | 159 | 26 | 24 | 10 | 46 | 26 | 6 |
| tsf_10_30 | 353 | 26 | 33 | 12 | 126 | 124 | 15 |
| ir3x_vrb_1600 | 242 | 28 | 21 | 0 | 110 | 77 | 0 |
| ir3x_drb_1600 | 242 | 28 | 21 | 0 | 110 | 77 | 0 |
| vnorm_150 | 165 | 28 | 23 | 6 | 62 | 31 | 2 |
| ir3x_trb_1600 | 237 | 28 | 21 | 0 | 109 | 75 | 0 |
| cusum_56 | 205 | 30 | 32 | 7 | 72 | 36 | 3 |
| tsf_5_100 | 514 | 30 | 36 | 16 | 194 | 210 | 20 |
| rng_56 | 200 | 30 | 31 | 7 | 71 | 36 | 3 |
| tick_1300 | 290 | 30 | 28 | 10 | 115 | 88 | 7 |
| dchg_40 | 194 | 31 | 31 | 7 | 74 | 35 | 3 |
| ir3x_vses_30 | 124 | 31 | 30 | 0 | 30 | 30 | 0 |
| time_m_15 | 86 | 31 | 25 | 3 | 9 | 15 | 3 |
| kagi_40 | 194 | 31 | 31 | 7 | 74 | 35 | 3 |
| lbrk_4_20 | 186 | 31 | 28 | 10 | 60 | 32 | 6 |
| drb_1200 | 523 | 32 | 30 | 10 | 272 | 142 | 8 |
| frenko_56 | 199 | 32 | 30 | 7 | 74 | 34 | 4 |
| vsess_30 | 189 | 32 | 32 | 28 | 29 | 29 | 27 |
| dlt_150 | 338 | 32 | 26 | 10 | 145 | 109 | 9 |
| dol_1700 | 323 | 32 | 31 | 11 | 131 | 104 | 9 |
| mom_40 | 196 | 32 | 30 | 7 | 72 | 34 | 4 |
| urenko_40 | 198 | 32 | 31 | 7 | 73 | 35 | 4 |
| trend_28 | 208 | 32 | 33 | 8 | 73 | 35 | 4 |
| wrenko_28 | 208 | 32 | 33 | 8 | 73 | 35 | 4 |
| renko_28 | 208 | 32 | 33 | 8 | 73 | 35 | 4 |
| dib_15000 | 390 | 33 | 25 | 4 | 190 | 128 | 3 |
| vib_25000 | 308 | 33 | 24 | 5 | 140 | 96 | 4 |
| tsf_2_700 | 391 | 33 | 33 | 12 | 152 | 137 | 13 |
| ir3x_kagi_24 | 170 | 33 | 26 | 0 | 73 | 32 | 0 |
| vol_1700 | 356 | 34 | 33 | 12 | 142 | 114 | 10 |
| swing_pct_8 | 206 | 34 | 32 | 8 | 76 | 38 | 4 |
| trb_1200 | 406 | 34 | 32 | 12 | 184 | 118 | 8 |
| ir3x_tik_1280 | 292 | 35 | 26 | 0 | 133 | 93 | 0 |
| ir3x_tms_900 | 84 | 35 | 21 | 0 | 13 | 15 | 0 |
| ir3x_uni_24 | 173 | 35 | 26 | 0 | 74 | 32 | 0 |
| time_m_13 | 102 | 36 | 29 | 4 | 11 | 18 | 4 |
| ir3x_vol_1600 | 329 | 36 | 28 | 0 | 147 | 110 | 0 |
| ir3x_fpv_1600 | 329 | 36 | 28 | 0 | 147 | 110 | 0 |
| ir3x_rngsr_0p15 | 190 | 37 | 46 | 0 | 42 | 41 | 0 |
| lbrk_3_20 | 236 | 38 | 36 | 11 | 80 | 39 | 6 |
| pasl_20 | 226 | 40 | 36 | 15 | 66 | 39 | 9 |
| ir3x_rng_30 | 213 | 41 | 32 | 0 | 93 | 39 | 0 |
| vrb_1200 | 754 | 42 | 40 | 14 | 370 | 257 | 10 |
| ir3x_dol_2000 | 371 | 42 | 32 | 0 | 167 | 121 | 0 |
| pnf_10 | 273 | 43 | 42 | 10 | 99 | 49 | 5 |
| tib_10000 | 384 | 43 | 29 | 5 | 180 | 112 | 3 |
| ir3x_rngatr_1 | 318 | 43 | 80 | 0 | 148 | 17 | 0 |
| ir3x_dlt_120 | 406 | 44 | 28 | 0 | 194 | 132 | 0 |
| ir3x_rk_15 | 221 | 44 | 33 | 0 | 97 | 40 | 0 |
| ir3x_unatr_0p7 | 341 | 45 | 86 | 0 | 159 | 19 | 0 |
| ir3x_mean_24 | 228 | 45 | 34 | 0 | 102 | 40 | 0 |
| cdr_160 | 467 | 45 | 38 | 15 | 196 | 153 | 13 |
| vnorm_250 | 275 | 46 | 39 | 10 | 103 | 51 | 4 |
| time_m_10 | 132 | 47 | 38 | 5 | 14 | 23 | 5 |
| tick_800 | 473 | 49 | 46 | 17 | 188 | 143 | 12 |
| ir3x_pnf_8 | 254 | 49 | 38 | 0 | 105 | 48 | 0 |
| dol_1100 | 500 | 50 | 48 | 17 | 202 | 162 | 14 |
| ir3x_med_16 | 260 | 50 | 39 | 0 | 112 | 46 | 0 |
| swing_atr_0.4 | 330 | 52 | 51 | 12 | 120 | 61 | 6 |
| dib_10000 | 577 | 53 | 42 | 7 | 262 | 189 | 5 |
| vol_1100 | 551 | 53 | 52 | 19 | 218 | 177 | 15 |
| vib_15000 | 473 | 53 | 38 | 12 | 202 | 144 | 8 |
| vsess_50 | 316 | 54 | 53 | 47 | 48 | 48 | 45 |
| ir3x_rkatr_0p45 | 416 | 55 | 105 | 0 | 191 | 22 | 0 |
| ir3x_trb_800 | 482 | 57 | 43 | 0 | 220 | 152 | 0 |
| tsf_2_400 | 682 | 57 | 58 | 22 | 266 | 240 | 23 |
| tsf_5_50 | 982 | 57 | 67 | 30 | 368 | 400 | 38 |
| ir3x_drb_800 | 490 | 57 | 43 | 0 | 223 | 156 | 0 |
| ir3x_vrb_800 | 490 | 58 | 44 | 0 | 223 | 156 | 0 |
| dlt_100 | 644 | 60 | 52 | 20 | 268 | 208 | 18 |
| rng_40 | 383 | 60 | 59 | 14 | 142 | 68 | 6 |
| ir3x_rksr_0p06 | 304 | 61 | 76 | 0 | 65 | 68 | 0 |
| cusum_40 | 386 | 61 | 60 | 14 | 142 | 69 | 6 |
| kagi_28 | 403 | 62 | 62 | 16 | 147 | 72 | 7 |
| renko_20 | 403 | 62 | 62 | 15 | 142 | 72 | 6 |
| wrenko_20 | 403 | 62 | 62 | 15 | 142 | 72 | 6 |
| trend_20 | 403 | 62 | 62 | 15 | 142 | 72 | 6 |
| frenko_40 | 393 | 62 | 58 | 16 | 147 | 71 | 7 |
| dchg_28 | 403 | 62 | 62 | 16 | 147 | 72 | 7 |
| ir3x_vses_60 | 250 | 63 | 62 | 0 | 60 | 61 | 0 |
| drb_700 | 1350 | 63 | 58 | 19 | 685 | 484 | 14 |
| pasl_14 | 352 | 64 | 55 | 22 | 94 | 60 | 14 |
| trb_700 | 1198 | 65 | 59 | 21 | 605 | 361 | 14 |
| urenko_28 | 417 | 65 | 65 | 15 | 148 | 72 | 6 |
| ir3x_rko50_12 | 346 | 66 | 53 | 0 | 152 | 64 | 0 |
| ir3x_tib_1600 | 516 | 66 | 40 | 0 | 241 | 153 | 0 |
| mom_28 | 418 | 66 | 64 | 15 | 150 | 73 | 6 |
| ir3x_bav_480 | 603 | 68 | 51 | 0 | 272 | 204 | 0 |
| time_m_7 | 194 | 68 | 55 | 8 | 21 | 34 | 8 |
| ir3x_flex_24 | 345 | 68 | 50 | 0 | 146 | 64 | 0 |
| ir3x_tik_640 | 586 | 70 | 52 | 0 | 266 | 186 | 0 |
| ir3x_cdr_120 | 623 | 70 | 45 | 0 | 290 | 205 | 0 |
| ir3x_kagi_16 | 374 | 73 | 57 | 0 | 159 | 68 | 0 |
| dol_750 | 736 | 73 | 70 | 26 | 296 | 237 | 21 |
| ir3x_vol_800 | 660 | 74 | 56 | 0 | 294 | 222 | 0 |
| ir3x_fpv_800 | 660 | 74 | 56 | 0 | 294 | 222 | 0 |
| tib_6000 | 644 | 74 | 52 | 9 | 282 | 188 | 5 |
| vib_10000 | 661 | 74 | 57 | 21 | 278 | 202 | 15 |
| vnorm_400 | 440 | 74 | 62 | 16 | 164 | 82 | 7 |
| ir3x_lb3_8 | 366 | 75 | 54 | 0 | 157 | 65 | 0 |
| ir3x_vib_1600 | 629 | 77 | 49 | 0 | 290 | 207 | 0 |
| ir3x_dib_1600 | 631 | 78 | 49 | 0 | 288 | 207 | 0 |
| ir3x_uni_16 | 390 | 78 | 58 | 0 | 169 | 71 | 0 |
| vol_750 | 809 | 78 | 76 | 28 | 320 | 260 | 23 |
| tick_500 | 761 | 78 | 74 | 28 | 301 | 230 | 19 |
| ir3x_rngsr_0p1 | 415 | 82 | 106 | 0 | 98 | 92 | 0 |
| swing_pct_5 | 523 | 84 | 80 | 20 | 190 | 94 | 10 |
| mrenko_20 | 535 | 84 | 83 | 20 | 194 | 97 | 9 |
| ir3x_dol_1000 | 743 | 84 | 64 | 0 | 334 | 243 | 0 |
| pnf_7 | 535 | 85 | 78 | 22 | 190 | 98 | 10 |
| vsess_80 | 508 | 87 | 86 | 76 | 77 | 77 | 72 |
| ir3x_rngatr_0p7 | 634 | 87 | 160 | 0 | 297 | 38 | 0 |
| lbrk_5_10 | 527 | 87 | 84 | 24 | 174 | 84 | 14 |
| ir3x_pnf_6 | 439 | 88 | 68 | 0 | 184 | 80 | 0 |
| ir3x_med_12 | 467 | 88 | 70 | 0 | 201 | 84 | 0 |
| vrb_700 | 1621 | 89 | 80 | 25 | 774 | 572 | 18 |
| pasl_10 | 484 | 90 | 82 | 32 | 132 | 87 | 22 |
| ir3x_rng_20 | 475 | 92 | 72 | 0 | 204 | 88 | 0 |
| dib_6000 | 921 | 92 | 77 | 19 | 396 | 287 | 12 |
| time_m_5 | 270 | 95 | 77 | 11 | 29 | 47 | 11 |
| ir3x_rk_10 | 494 | 96 | 74 | 0 | 215 | 91 | 0 |
| ir3x_mean_16 | 523 | 98 | 76 | 0 | 227 | 92 | 0 |
| cdr_100 | 964 | 99 | 85 | 32 | 403 | 318 | 28 |
| lbrk_4_10 | 671 | 104 | 102 | 28 | 226 | 112 | 15 |
| ir3x_tms_300 | 260 | 107 | 65 | 0 | 41 | 47 | 0 |
| dol_500 | 1104 | 109 | 106 | 39 | 445 | 356 | 32 |
| ir3x_unatr_0p45 | 823 | 110 | 210 | 0 | 379 | 46 | 0 |
| dlt_70 | 1117 | 112 | 95 | 35 | 466 | 366 | 32 |
| tsf_2_200 | 1355 | 114 | 115 | 44 | 528 | 476 | 47 |
| ir3x_trb_400 | 975 | 116 | 87 | 0 | 443 | 308 | 0 |
| ir3x_drb_400 | 990 | 117 | 89 | 0 | 449 | 314 | 0 |
| ir3x_vrb_400 | 990 | 117 | 89 | 0 | 449 | 314 | 0 |
| kagi_20 | 767 | 118 | 112 | 30 | 272 | 140 | 14 |
| dchg_20 | 767 | 118 | 112 | 30 | 272 | 140 | 14 |
| vol_500 | 1213 | 118 | 114 | 42 | 481 | 390 | 34 |
| time_m_4 | 340 | 119 | 97 | 14 | 37 | 59 | 14 |
| ir3x_lb3_6 | 672 | 120 | 96 | 0 | 293 | 118 | 0 |
| cusum_28 | 766 | 122 | 117 | 30 | 280 | 140 | 12 |
| rng_28 | 766 | 122 | 116 | 30 | 280 | 140 | 12 |
| ir3x_tib_800 | 947 | 124 | 79 | 0 | 428 | 282 | 0 |
| wrenko_14 | 818 | 125 | 131 | 30 | 294 | 145 | 13 |
| renko_14 | 818 | 125 | 131 | 30 | 294 | 145 | 13 |
| trend_14 | 818 | 125 | 131 | 30 | 294 | 145 | 13 |
| ir3x_rkatr_0p3 | 930 | 125 | 240 | 0 | 429 | 52 | 0 |
| frenko_28 | 811 | 125 | 124 | 30 | 287 | 149 | 12 |
| urenko_20 | 789 | 126 | 120 | 30 | 294 | 139 | 13 |
| ir3x_vses_120 | 502 | 126 | 124 | 0 | 120 | 123 | 0 |
| mom_20 | 778 | 126 | 122 | 30 | 283 | 142 | 13 |
| ir3x_kagi_12 | 658 | 128 | 98 | 0 | 279 | 126 | 0 |
| tib_3500 | 1084 | 128 | 102 | 28 | 455 | 313 | 9 |
| vnorm_700 | 768 | 130 | 109 | 28 | 286 | 144 | 13 |
| swing_atr_0.25 | 842 | 130 | 125 | 33 | 300 | 153 | 15 |
| tick_300 | 1268 | 130 | 124 | 46 | 502 | 381 | 32 |
| vsess_120 | 762 | 131 | 128 | 113 | 116 | 116 | 108 |
| ir3x_uni50_12 | 694 | 133 | 105 | 0 | 291 | 128 | 0 |
| ir3x_rksr_0p04 | 681 | 134 | 174 | 0 | 148 | 148 | 0 |
| ir3x_uni_12 | 698 | 134 | 104 | 0 | 296 | 129 | 0 |
| lbrk_3_10 | 875 | 139 | 138 | 34 | 306 | 150 | 18 |
| ir3x_bav_240 | 1238 | 140 | 106 | 0 | 558 | 422 | 0 |
| ir3x_dlt_60 | 1226 | 140 | 91 | 0 | 567 | 402 | 0 |
| ir3x_tik_320 | 1174 | 140 | 105 | 0 | 533 | 372 | 0 |
| ir3x_dib_800 | 1094 | 142 | 96 | 0 | 500 | 360 | 0 |
| ir3x_vib_800 | 1095 | 143 | 97 | 0 | 499 | 357 | 0 |
| ir3x_rko50_8 | 789 | 146 | 116 | 0 | 338 | 143 | 0 |
| ir3x_fpv_400 | 1322 | 148 | 113 | 0 | 589 | 443 | 0 |
| ir3x_vol_400 | 1322 | 148 | 113 | 0 | 589 | 443 | 0 |
| ir3x_flex_16 | 753 | 150 | 116 | 0 | 325 | 140 | 0 |
| ir3x_rk_8 | 781 | 153 | 120 | 0 | 334 | 146 | 0 |
| dol_350 | 1575 | 156 | 151 | 56 | 634 | 508 | 45 |
| time_m_3 | 454 | 159 | 129 | 19 | 49 | 79 | 19 |
| ir3x_rng_15 | 834 | 159 | 124 | 0 | 354 | 158 | 0 |
| dib_3500 | 1464 | 162 | 134 | 39 | 610 | 462 | 24 |
| pnf_5 | 1021 | 162 | 152 | 40 | 370 | 186 | 18 |
| vol_350 | 1732 | 168 | 164 | 61 | 686 | 556 | 49 |
| ir3x_dol_500 | 1482 | 168 | 129 | 0 | 668 | 486 | 0 |
| mrenko_14 | 1094 | 169 | 168 | 41 | 392 | 198 | 18 |
| ir3x_mean_12 | 919 | 176 | 140 | 0 | 400 | 168 | 0 |
| vib_3500 | 1550 | 176 | 146 | 54 | 624 | 478 | 36 |
| ir3x_tms_180 | 436 | 179 | 109 | 0 | 69 | 79 | 0 |
| ir3x_pnf_4 | 943 | 182 | 142 | 0 | 399 | 180 | 0 |
| vnorm_1000 | 1089 | 186 | 156 | 41 | 406 | 204 | 18 |
| trb_400 | 2844 | 198 | 138 | 39 | 1354 | 958 | 26 |

**bars_c (six-segment run-merged rows used for the inverted-R work, `/mnt/l2/l2vast/_d8spec/bars_c/`): 53 of 106 rows in the 10-200 Asia band:** dlt_250, lbrk_3_40, drb_2000, tick_2000, vol_4000, cusum_80, mom_56, tib_10000, dib_15000, tick_1300, cdr_250, vol_2600, drb_1200, cusum_56, mom_40, dlt_150, vsess_30, dib_10000, vol_1700, tib_6000, tick_800, drb_700, cdr_160, vol_1100, vsess_50, tick_500, vrb_700, dlt_100, cusum_40, trend_20, wrenko_20, dib_6000, mom_28, tib_3500, vol_750, vsess_80, tick_300, cdr_100, drb_400, dib_3500, dol_500, dlt_70, vol_500, tib_2000, cusum_28, wrenko_14, mom_20, swing_atr_0.25, vsess_120, dol_350, vol_350, vrb_400, dib_2000.
Stats files: irx/fac2/hf_stats_lib.csv, hf_stats_barsc.csv, hf_stats_new.csv.

## 11. Tick base vs 1-minute base (how the template data were built: 'templates B uses 1-min base')
The relay's note says template B was built on a 1-MINUTE base; my RV rows in section 3 / 4 use every print (tick base, which is what a tick-replay or order-flow feed gives and what the live box can see). A 1-minute base shows the strategy only O, H, L, C of each minute, so inside a minute the RV limits can only be hit in the order the platform assumes (NinjaTrader's usual: bullish minute O -> L -> H -> C, bearish O -> H -> L -> C). To reproduce his tested bars under that assumption I built **`rv1m_<body>_<reversal>` (all 180 sweep cells + rv1m_12_3..20, on C and D)**: every NQ 1-minute bar becomes four pseudo prints (15 s apart, volume / 4 each) and the same RV kernel runs per trading day; validated Y (plain-python restatement on the pseudo stream, 6 cells x 3 days, 0 mismatches). Differences that matter for an exact reproduction: a 1-minute base cannot produce more than 4 limit touches per minute (so tiny bodies are capped at about 4 bars per minute), it knows nothing about the path inside the minute, and it fills at the pseudo-print prices, so its backtests are optimistic about fast books: the tick-print rows are the honest ones for the live box and for the engine's fills, the 1-minute rows are only for matching his published numbers. Bars per session, tick base vs 1-minute base:
| template cell | tick-print base: NY AM / NY PM / Asia bars per session | 1-minute base: NY AM / NY PM / Asia |
|---|---|---|
| RV 12/8 | 196 / 128 / 55 | 75 / 66 / 35 |
| RV 10/8 | 280 / 185 / 77 | 91 / 84 / 46 |
| RV 12/20 | 81 / 52 / 26 | 31 / 26 / 15 |
| RV 25/5 | 71 / 47 / 20 | 45 / 35 / 17 |

Row stats (the 1-minute rows, Asia first):
| row id | bars/day | Asia | London | Pre | NY AM | NY PM | Close |
|---|---|---|---|---|---|---|---|
| rv1m_50_11 | 23 | 4 | 4 | 2 | 9 | 6 | 2 |
| rv1m_45_19 | 18 | 4 | 4 | 2 | 7 | 5 | 2 |
| rv1m_50_14 | 19 | 4 | 4 | 2 | 7 | 6 | 2 |
| rv1m_45_15 | 21 | 4 | 5 | 2 | 8 | 6 | 2 |
| rv1m_40_10 | 34 | 5 | 6 | 3 | 13 | 9 | 2 |
| rv1m_35_13 | 34 | 5 | 6 | 3 | 13 | 9 | 2 |
| rv1m_45_7 | 38 | 5 | 6 | 3 | 14 | 10 | 2 |
| rv1m_50_5 | 44 | 5 | 7 | 3 | 16 | 11 | 2 |
| rv1m_45_8 | 34 | 5 | 6 | 3 | 13 | 9 | 2 |
| rv1m_40_9 | 37 | 6 | 7 | 3 | 14 | 10 | 2 |
| rv1m_35_12 | 36 | 6 | 7 | 3 | 13 | 9 | 2 |
| rv1m_40_6 | 54 | 7 | 9 | 4 | 19 | 14 | 2 |
| rv1m_30_14 | 40 | 7 | 8 | 3 | 14 | 10 | 3 |
| rv1m_25_13 | 54 | 8 | 10 | 4 | 19 | 14 | 3 |
| rv1m_25_14 | 51 | 8 | 9 | 4 | 18 | 13 | 3 |
| rv1m_20_17 | 58 | 9 | 11 | 4 | 20 | 15 | 3 |
| rv1m_35_5 | 80 | 10 | 13 | 5 | 28 | 20 | 3 |
| rv1m_20_13 | 74 | 11 | 14 | 5 | 25 | 20 | 3 |
| rv1m_40_3 | 106 | 12 | 17 | 6 | 37 | 27 | 3 |
| rv1m_15_17 | 86 | 13 | 17 | 5 | 28 | 23 | 4 |
| rv1m_35_3 | 133 | 15 | 21 | 8 | 46 | 35 | 3 |
| rv1m_20_8 | 120 | 16 | 22 | 7 | 39 | 31 | 4 |
| rv1m_15_11 | 130 | 18 | 25 | 8 | 41 | 34 | 4 |
| rv1m_15_10 | 144 | 20 | 28 | 9 | 45 | 38 | 5 |
| rv1m_10_17 | 147 | 22 | 30 | 9 | 44 | 38 | 5 |
| rv1m_20_5 | 194 | 25 | 36 | 11 | 63 | 51 | 5 |
| rv1m_12_10 | 197 | 29 | 39 | 12 | 60 | 52 | 6 |
| rv1m_12_8 | 250 | 35 | 49 | 14 | 75 | 66 | 7 |
| rv1m_10_8 | 319 | 46 | 66 | 18 | 91 | 84 | 8 |
| rv1m_5_18 | 328 | 53 | 73 | 19 | 89 | 86 | 9 |
| rv1m_15_3 | 485 | 67 | 96 | 27 | 139 | 132 | 12 |
| rv1m_5_11 | 548 | 89 | 122 | 30 | 140 | 141 | 15 |
| rv1m_10_3 | 789 | 132 | 180 | 46 | 196 | 216 | 23 |

(every 6th row shown; all rows in irx/fac2/hf_stats_new.csv)
