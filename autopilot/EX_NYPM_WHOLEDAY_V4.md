# EX_NYPM_WHOLEDAY_V4: the whole strategy as ONE book, whole-day layers, session weights, three-row resize, held-out (EX-NYPM, 2 Dec 2026; exact daily series; layers = closed-P&L replay; ALL IN-SAMPLE unless HELD-OUT; research only)

## 0. What this is and is not
* Sessions (each run SEPARATELY on the exact engine with its own as-built layers, then merged): Asia TL3_EXF_M6_W18b (v1 MX02 x5, MX16 x3, N0122 x3, N0083 x7, keys + SZW3 + DLC N=3 + STK -6R); London TL3_EXF_LA_lay_v4 (ALL-NEW 9 lots, EX-FIT stand-in; final recommended row pending); NY AM TL3_EXF_NYX_fib_J1G (Josh's row: NY-FIB live key + NMC01 x2 G=80/30, NMA04 x2 G=70/85, NMA06 x4, NMD03 x4, other three live books OFF, NY layers as built); NY PM TL3_DX_NP_SBK2_F2 live as built. 37 common months, Nov 2025 absent and zeroed, data ends 2026-10-30.
* The whole-day layers are NOT a single combined engine run. They are a REPLAY on the merged trade list in real entry / exit order: a trade is skipped or scaled when the rule, evaluated on CLOSED P&L at that trade's entry time, says so. This is exact for rules that only remove or scale later trades of independently-run books; it ignores open-position mark-to-market, lot rounding (scaling is linear: a x0.5 trade has half the P&L) and any change in what a skipped trade would have done to a later layer inside its own session. Identity check: with all layers OFF the replay reproduces the summed-series income +4,001.4k / DD 79.1k / worst week -66.6k / worst day -42.9k exactly.
* 'Losing day' check (answers the 55% question): on 798 trading days the share with 2+ of 4 sessions losing is 55% when 'losing' = any net < 0, which equals the independence expectation (55%); beyond -$1k 40% (expected 41%), beyond -$3k 20% (21%), beyond -1R = -$7.2k 5% (5%), beyond -$15k 0%. Correlations are within +-0.04: the sessions lose together exactly as often as chance.

## 1. Whole-book table and weekly table
## 1. Whole-day ONE-BOOK table (exact daily series summed, window 2023-09-01..2026-10-31 = 37 common months, Nov 2025 zeroed; lots as built per session set)

Sessions: ASIA = TL3_EXF_M6_W18b (Asia v1 MX02 x5, MX16 x3, N0122 x3, N0083 x7, keys + SZW3 + DLC N=3 + STK -6R (EX-FIT sec 13 baseline)); LONDON = TL3_EXF_LA_lay_v4 (London ALL-NEW exact row v4 (9 lots: LNC08 1, LNB09 1, LNB07 2, LNA03 3, LNB04 1, LNH07 1) + SZW3 + DLC N=3 + STK -6R (EX-FIT stand-in for the recommended row)); NYAM = TL3_EXF_NYX_fib_J1G (Josh's NY AM row: NY-FIB (live key, as-built stream lots, up to 6 open) + NMC01 x2 G=80/30 (target kept), NMA04 x2 G=70/85, NMA06 x4, NMD03 x4; other three live NY AM books OFF; NY layers as built (ER sizer 0.30, same-side governor, 28.8k stack cap, BookLock arm 2.0R keep 0.67) on all streams (EX-FIT set NYX_fib_J1G)); NYPM = TL3_DX_NP_SBK2_F2 (NY PM live as built)

| book | income | max DD | worst week | worst day | worst month | L6M net / DD | L3M net / DD | give-back total (MFE) | share of income |
|---|---|---|---|---|---|---|---|---|---|
| ASIA | +1031k | 50.6k | -44.2k | -15.0k | -17.6k | +184k / 25.6k | +64k / 25.6k | $4974k | 26% |
| LONDON | +440k | 25.7k | -11.0k | -9.5k | -14.5k | +106k / 18.7k | +55k / 18.7k | $3417k | 11% |
| NYAM | +1684k | 69.9k | -48.0k | -33.8k | -57.2k | +479k / 69.9k | +91k / 69.9k | $11759k | 42% |
| NYPM | +847k | 54.6k | -31.2k | -28.6k | -37.3k | +198k / 51.7k | +146k / 11.0k | $4037k | 21% |
| WHOLE DAY | +4001k | 79.1k | -66.6k | -42.9k | -6.8k | +967k / 38.7k | +356k / 29.9k | $24187k | 100% |


### By calendar year and by period (net / max DD / worst week, k)
| book | 2023 (Sep-Dec) | 2024 | 2025 | 2026 (to Oct) | P0 | P1 | P2 | P3 | P4 |
|---|---|---|---|---|---|---|---|---|---|
| ASIA | +83 / 14.7 / -5.4 | +209 / 33.8 / -19.6 | +359 / 36.0 / -24.8 | +379 / 50.6 / -44.2 | +190 / 25.6 / -18.3 | +204 / 50.6 / -44.2 | +146 / 36.0 / -24.8 | +202 / 23.1 / -9.8 | +126 / 33.8 / -19.6 |
| LONDON | +26 / 10.0 / -7.6 | +66 / 25.7 / -10.4 | +149 / 18.9 / -8.2 | +200 / 19.2 / -11.0 | +90 / 18.7 / -6.7 | +114 / 19.2 / -11.0 | +84 / 14.3 / -8.0 | +80 / 18.9 / -8.2 | +60 / 16.6 / -10.4 |
| NYAM | +86 / 34.4 / -24.2 | +267 / 68.8 / -38.5 | +677 / 68.4 / -48.0 | +653 / 69.9 / -33.7 | +441 / 69.9 / -31.6 | +301 / 68.0 / -33.7 | +265 / 68.4 / -48.0 | +393 / 46.7 / -17.9 | +191 / 51.8 / -28.1 |
| NYPM | +120 / 12.5 / -5.1 | +303 / 38.5 / -15.8 | +195 / 54.6 / -31.2 | +229 / 54.5 / -16.0 | +181 / 51.7 / -13.7 | +92 / 54.5 / -16.0 | +47 / 54.6 / -31.2 | +128 / 24.4 / -16.9 | +156 / 38.5 / -15.8 |
| WHOLE DAY | +316 / 18.1 / -5.6 | +845 / 49.2 / -29.7 | +1380 / 48.1 / -34.8 | +1461 / 79.1 / -66.6 | +903 / 38.7 / -20.7 | +710 / 79.1 / -66.6 | +543 / 48.1 / -34.8 | +802 / 35.1 / -10.9 | +534 / 44.7 / -29.7 |

## 2. Whole-day max drawdown: peak 2026-03-06 -> trough 2026-03-30, 79.1k. Each session's P&L inside that window
| session | P&L inside the window | share of the drawdown | session own max DD | session own DD window |
|---|---|---|---|---|

## Combined risk
| item | value |
|---|---|
| income | +4001k |
| max drawdown | 79.1k (2026-03-06 -> 2026-03-30) |
| worst week | -66.6k (week ending 2026-03-29) |
| worst day | -42.9k (2026-03-24) |
| worst month | -6.8k (2024-03) |

## Each session: income and share of the combined drawdown
| session | income | share of income | P&L inside the combined DD window | share of the combined DD |
|---|---|---|---|---|
| ASIA | +1031k | 26% | -34.9k | 44% |
| LONDON | +440k | 11% | +28.0k | -35% |
| NYAM | +1684k | 42% | -37.5k | 47% |
| NYPM | +847k | 21% | -34.9k | 44% |

## Weekly profit
| window | weeks | mean week | median week | winning weeks | best week | worst week | weekly std |
|---|---|---|---|---|---|---|---|
| ALL | 162 | +24.7k | +22.2k | 80% | +141.5k | -66.6k | 31.4k |
| 2023 (Sep-Dec) | 18 | +17.5k | +12.3k | 94% | +43.1k | -5.6k | 14.4k |
| 2024 | 52 | +15.9k | +11.6k | 67% | +96.5k | -29.7k | 27.1k |
| 2025 | 48 | +29.0k | +26.9k | 85% | +141.5k | -34.8k | 33.8k |
| 2026 (to Oct) | 44 | +33.4k | +34.1k | 82% | +121.7k | -66.6k | 35.9k |
| last 6 months = last 26 weeks (weeks ending 2026-05-10 .. 2026-11-01) | 26 | +37.0k | +37.3k | 88% | +121.7k | -20.7k | 30.8k |
| last 3 months = last 13 weeks (weeks ending 2026-08-09 .. 2026-11-01) | 13 | +27.4k | +31.9k | 85% | +62.7k | -20.7k | 28.2k |

Best 5 weeks: 2025-03-02 +141.5k; 2026-08-02 +121.7k; 2026-02-15 +97.8k; 2024-08-04 +96.5k; 2026-05-03 +91.2k
Worst 5 weeks: 2026-03-29 -66.6k; 2025-11-02 -34.8k; 2024-09-22 -29.7k; 2025-07-20 -28.8k; 2024-03-24 -28.3k

## Last 12 weeks, one by one (week ending Sunday; k)
| week ending | whole book | ASIA | LONDON | NYAM | NYPM |
|---|---|---|---|---|---|
| 2026-08-16 | +10.6 | -6.3 | +3.5 | +8.6 | +4.7 |
| 2026-08-23 | +62.7 | +2.9 | +5.1 | +36.5 | +18.3 |
| 2026-08-30 | +26.2 | +29.4 | -2.1 | +2.1 | -3.2 |
| 2026-09-06 | +53.1 | -8.6 | +13.4 | +33.7 | +14.5 |
| 2026-09-13 | -15.2 | -5.0 | -0.2 | -16.8 | +6.9 |
| 2026-09-20 | +54.3 | +14.6 | +10.2 | +16.3 | +13.2 |
| 2026-09-27 | +60.8 | +30.1 | -0.3 | +23.3 | +7.7 |
| 2026-10-04 | +4.9 | +7.4 | +12.0 | -31.6 | +17.0 |
| 2026-10-11 | +31.9 | +1.7 | +7.2 | +3.6 | +19.4 |
| 2026-10-18 | +7.0 | +8.8 | -4.9 | -6.3 | +9.5 |
| 2026-10-25 | +33.7 | +7.0 | +0.6 | +21.3 | +4.8 |
| 2026-11-01 | -20.7 | -0.2 | -6.7 | -30.4 | +16.6 |
## 2. Whole-day layers, ONE AT A TIME (closed-P&L replay; units in $ of closed whole-book P&L; 1R = $7,200 = the Asia stack R; DD-first ranking; PASS = max DD and worst week better than base and income >= 80%)
## Identity (all whole-day layers OFF == sum of the four exact daily series): income +4001.4k, max DD 79.1k, worst week -66.6k, worst day -42.9k (the same numbers as section 1)

| layer | setting | income | max DD | worst week | worst day | worst month | L6M net / DD | L3M net / DD | trades skipped | verdict (DD, worst week better, income >= 80%) |
|---|---|---|---|---|---|---|---|---|---|---|
| DAYSTOP | 15000 | +3755k (-6%) | 56.5k | -36.6k | -29.0k | -21.5k | +814k / 55.9k | +202k / 55.9k | 449 | PASS |
| DAYSTOP | 20000 | +3948k (-1%) | 61.6k | -40.5k | -29.0k | -21.5k | +953k / 29.9k | +322k / 29.9k | 155 | PASS |
| DAYSTOP | 30000 | +3997k (-0%) | 71.4k | -58.9k | -41.0k | -6.8k | +961k / 43.4k | +356k / 29.9k | 20 | PASS |
| DAYSTOP | 10000 | +3615k (-10%) | 79.4k | -60.3k | -26.9k | -21.6k | +767k / 45.8k | +224k / 45.8k | 1327 | - |
| DAYSTOP | 5000 | +2895k (-28%) | 86.9k | -41.3k | -26.9k | -13.0k | +592k / 44.9k | +189k / 44.9k | 3793 | - |
| DAYSTOP | 7200 | +3256k (-19%) | 97.4k | -48.5k | -26.9k | -11.4k | +644k / 48.2k | +195k / 48.2k | 2335 | - |
| WEEKSTOP | 20000 | +3704k (-7%) | 49.2k | -25.5k | -36.3k | 0.0k | +908k / 38.7k | +348k / 25.5k | 1400 | PASS |
| WEEKSTOP | 28800 | +3878k (-3%) | 58.8k | -36.0k | -41.2k | -15.0k | +940k / 38.7k | +329k / 33.2k | 557 | PASS |
| WEEKSTOP | 14400 | +3194k (-20%) | 79.3k | -24.6k | -36.3k | -43.3k | +861k / 38.7k | +299k / 28.7k | 2927 | - |
| WEEKSTOP | 40000 | +4001k (-0%) | 79.5k | -42.0k | -42.9k | -6.8k | +967k / 38.7k | +356k / 29.9k | 123 | - |
| WEEKSTOP | 10000 | +2513k (-37%) | 103.3k | -22.3k | -48.4k | -68.3k | +653k / 48.4k | +289k / 25.5k | 4868 | - |
| CARRY(thr=3000; London,NY) | 3000 1 0.5 | +3584k (-10%) | 53.6k | -44.6k | -33.8k | -18.3k | +801k / 37.7k | +285k / 25.8k | 0 | PASS |
| CARRY(thr=3000; London,NY) | 3000 1 0 | +3088k (-23%) | 62.8k | -34.8k | -35.0k | -29.7k | +625k / 47.6k | +212k / 37.8k | 2203 | - |
| CARRY(thr=3000; London,NY) | 3000 0.5 0 | +2989k (-25%) | 75.0k | -41.1k | -27.5k | -27.7k | +635k / 40.3k | +178k / 40.3k | 2410 | - |
| CARRY(thr=3000; London,NY) | 3000 0.5 0.5 | +3499k (-13%) | 79.9k | -56.7k | -26.6k | -16.3k | +790k / 30.8k | +258k / 28.5k | 0 | - |
| CARRY(thr=3000; London,NY) | 3000 0 0 | +2910k (-27%) | 83.4k | -44.2k | -27.5k | -30.4k | +607k / 42.8k | +151k / 42.8k | 3645 | - |
| CARRY(thr=3000; London,NY) | 3000 0 0.5 | +3428k (-14%) | 87.2k | -62.8k | -26.6k | -14.2k | +764k / 32.3k | +232k / 31.5k | 1041 | - |
| CARRY(thr=3000; London,NY) | 3000 0.5 1 | +3937k (-2%) | 90.9k | -75.7k | -41.4k | -6.2k | +944k / 36.0k | +333k / 32.9k | 0 | - |
| CARRY(thr=3000; London,NY) | 3000 0 1 | +3872k (-3%) | 102.7k | -84.7k | -39.8k | -14.9k | +921k / 39.2k | +311k / 35.9k | 1041 | - |
| CARRY(thr=7200) | 7200 1 0.5 | +3861k (-4%) | 59.5k | -48.6k | -33.8k | -10.2k | +909k / 33.8k | +303k / 30.6k | 0 | PASS |
| CARRY(thr=7200) | 7200 0 0.5 | +3801k (-5%) | 62.4k | -49.3k | -33.3k | -10.2k | +873k / 34.3k | +275k / 34.3k | 281 | PASS |
| CARRY(thr=7200) | 7200 1 0 | +3721k (-7%) | 64.0k | -42.2k | -35.0k | -13.7k | +841k / 35.0k | +244k / 34.3k | 841 | PASS |
| CARRY(thr=7200) | 7200 0.5 0 | +3694k (-8%) | 64.0k | -41.6k | -38.2k | -13.7k | +832k / 38.2k | +241k / 34.3k | 854 | PASS |
| CARRY(thr=7200) | 7200 0 0 | +3683k (-8%) | 64.0k | -41.0k | -31.4k | -13.7k | +815k / 42.8k | +214k / 42.8k | 1278 | PASS |
| CARRY(thr=7200) | 7200 0.5 0.5 | +3831k (-4%) | 64.2k | -50.9k | -37.1k | -10.2k | +895k / 37.1k | +296k / 33.5k | 0 | PASS |
| CARRY(thr=7200) | 7200 0.5 1 | +3973k (-1%) | 83.9k | -69.0k | -41.4k | -6.8k | +950k / 38.0k | +345k / 32.9k | 0 | - |
| CARRY(thr=7200) | 7200 0 1 | +3945k (-1%) | 88.6k | -71.3k | -39.8k | -7.0k | +932k / 39.2k | +333k / 35.9k | 281 | - |
| LOCK(win) | 15000 | +3352k (-16%) | 77.0k | -66.6k | -42.9k | -1.4k | +823k / 36.3k | +317k / 29.9k | 2004 | - |
| LOCK(win) | 40000 | +4032k (+1%) | 79.1k | -66.6k | -42.9k | -6.8k | +1007k / 38.7k | +352k / 29.9k | 203 | - |
| LOCK(win) | 60000 | +4004k (+0%) | 79.1k | -66.6k | -42.9k | -6.8k | +967k / 38.7k | +356k / 29.9k | 2 | - |
| LOCK(win) | 25000 | +3839k (-4%) | 79.1k | -66.6k | -42.9k | -6.8k | +936k / 36.3k | +342k / 29.9k | 681 | - |
| GB(arm,keep) | 15000 0.3 | +3884k (-3%) | 77.0k | -66.6k | -42.9k | -8.5k | +896k / 36.3k | +366k / 29.9k | 700 | - |
| GB(arm,keep) | 15000 0.5 | +3834k (-4%) | 77.0k | -66.6k | -42.9k | -8.5k | +869k / 36.3k | +363k / 29.9k | 439 | - |
| GB(arm,keep) | 30000 0.3 | +4025k (+1%) | 79.1k | -66.6k | -42.9k | -6.8k | +981k / 36.3k | +354k / 29.9k | 130 | - |
| GB(arm,keep) | 50000 0.3 | +4013k (+0%) | 79.1k | -66.6k | -42.9k | -6.8k | +967k / 38.7k | +356k / 29.9k | 19 | - |
| GB(arm,keep) | 50000 0.5 | +3999k (-0%) | 79.1k | -66.6k | -42.9k | -6.8k | +967k / 38.7k | +356k / 29.9k | 18 | - |
| GB(arm,keep) | 30000 0.5 | +3965k (-1%) | 79.1k | -66.6k | -42.9k | -6.8k | +962k / 36.3k | +356k / 29.9k | 80 | - |
| SIZER(n,Z,f) | 10 15000 0.5 | +3912k (-2%) | 61.1k | -49.6k | -42.9k | -24.7k | +967k / 38.7k | +356k / 29.9k | 0 | PASS |
| SIZER(n,Z,f) | 3 15000 0.5 | +3688k (-8%) | 61.1k | -49.6k | -42.9k | -15.6k | +919k / 36.3k | +339k / 26.9k | 0 | PASS |
| SIZER(n,Z,f) | 5 15000 0.5 | +3874k (-3%) | 63.3k | -49.6k | -42.9k | -23.5k | +956k / 38.7k | +345k / 29.9k | 0 | PASS |
| SIZER(n,Z,f) | 10 30000 0.5 | +3953k (-1%) | 67.1k | -55.7k | -42.9k | -19.5k | +967k / 38.7k | +356k / 29.9k | 0 | PASS |
| SIZER(n,Z,f) | 5 30000 0.5 | +3966k (-1%) | 75.9k | -64.5k | -42.9k | -6.8k | +967k / 38.7k | +356k / 29.9k | 0 | PASS |
| SIZER(n,Z,f) | 3 30000 0.5 | +3934k (-2%) | 75.9k | -64.5k | -42.9k | -17.8k | +949k / 38.7k | +356k / 29.9k | 0 | PASS |
| SIZER(n,Z,f) | 3 50000 0.5 | +4004k (+0%) | 77.0k | -64.5k | -42.9k | -6.8k | +967k / 38.7k | +356k / 29.9k | 0 | PASS |
| SIZER(n,Z,f) | 5 50000 0.5 | +3996k (-0%) | 82.0k | -70.6k | -42.9k | -6.8k | +967k / 38.7k | +356k / 29.9k | 0 | - |
| SIZER(n,Z,f) | 10 50000 0.5 | +3974k (-1%) | 82.0k | -70.6k | -42.9k | -6.8k | +967k / 38.7k | +356k / 29.9k | 0 | - |

## 3. Jointly, session weights, resize, held-out
## Joint whole-day layers (closed-P&L replay; base = as-built sum: income +4001k, DD 79.1k, worst week -66.6k)

| rank | layers | income | max DD | worst week | L6M net / DD | L3M net / DD | income vs base |
|---|---|---|---|---|---|---|---|
| 1 | DAYSTOP 20000; CARRY 3000 1 0.5; SIZER 10 30000 0.5; WEEKSTOP 40000 | +3528k | 48.3k | -40.4k | +798k / 28.8k | +274k / 26.3k | -12% |
| 2 | CARRY 3000 1 0.5; SIZER 10 30000 0.5; WEEKSTOP 40000 | +3535k | 49.0k | -41.1k | +801k / 37.7k | +285k / 25.8k | -12% |
| 3 | DAYSTOP 30000; CARRY 3000 1 0.5; SIZER 10 30000 0.5; WEEKSTOP 40000 | +3479k | 49.0k | -41.1k | +745k / 40.1k | +285k / 25.8k | -13% |
| 4 | DAYSTOP 20000; CARRY 3000 1 0.5; WEEKSTOP 40000 | +3567k | 49.4k | -40.4k | +798k / 28.8k | +274k / 26.3k | -11% |
| 5 | DAYSTOP 20000; CARRY 3000 1 0.5 | +3567k | 49.7k | -40.7k | +798k / 28.8k | +274k / 26.3k | -11% |
| 6 | CARRY 3000 1 0.5; WEEKSTOP 40000 | +3588k | 50.1k | -41.1k | +801k / 37.7k | +285k / 25.8k | -10% |
| 7 | DAYSTOP 30000; CARRY 3000 1 0.5; WEEKSTOP 40000 | +3531k | 50.1k | -41.1k | +745k / 40.1k | +285k / 25.8k | -12% |
| 8 | CARRY 3000 1 0.5; SIZER 5 15000 0.5; WEEKSTOP 40000 | +3480k | 50.2k | -40.2k | +801k / 37.7k | +285k / 25.8k | -13% |
| 9 | DAYSTOP 20000; CARRY 3000 1 0.5; SIZER 5 15000 0.5; WEEKSTOP 40000 | +3459k | 50.2k | -40.4k | +798k / 28.8k | +274k / 26.3k | -14% |
| 10 | DAYSTOP 30000; CARRY 3000 1 0.5; SIZER 5 15000 0.5; WEEKSTOP 40000 | +3416k | 50.2k | -40.2k | +738k / 41.8k | +285k / 25.8k | -15% |
| 11 | CARRY 3000 1 0.5; SIZER 5 15000 0.5 | +3470k | 50.2k | -42.3k | +801k / 37.7k | +285k / 25.8k | -13% |
| 12 | DAYSTOP 30000; CARRY 3000 1 0.5; SIZER 5 15000 0.5 | +3463k | 50.2k | -42.3k | +794k / 38.9k | +285k / 25.8k | -13% |

HELD-OUT (10 splits; layer combo chosen on 3 periods = lowest DD with income >= 85% of base, read on the other 2): mean income -143k per window, DD -9.5%, worst week +10.9k, DD <= base 6 of 10, worst week >= base 9 of 10. Combos chosen: DAYSTOP 20000; CARRY 3000 1 0.5; SIZER 10 30000 0.5; WEEKSTOP 40000 | CARRY 3000 1 0.5; SIZER 5 15000 0.5; WEEKSTOP 40000 | CARRY 3000 1 0.5; SIZER 5 15000 0.5; WEEKSTOP 40000 | CARRY 7200 0.5 0.5; SIZER 5 15000 0.5 | DAYSTOP 20000; SIZER 5 15000 0.5 | SIZER 5 15000 0.5 | CARRY 3000 1 0.5; SIZER 5 15000 0.5; WEEKSTOP 40000 | DAYSTOP 20000; CARRY 3000 1 0.5; SIZER 10 30000 0.5; WEEKSTOP 40000 | DAYSTOP 15000; CARRY 3000 1 0.5; SIZER 10 30000 0.5 | CARRY 7200 0.5 0.5; SIZER 5 15000 0.5

Walk-forward (14-day windows 2024-04..2026-10) best joint combo [DAYSTOP 20000; CARRY 3000 1 0.5; SIZER 10 30000 0.5; WEEKSTOP 40000] vs base: better share 54% of 67 windows

## Session weights (linear scaling of each session; capacity = peak concurrent lots per session at that weight, limit expressed as a multiple of the as-built peak (no limit was given: rows for 1.0x, 1.5x and none); NO layers)
As-built peak concurrent lots per session: ASIA 18, LONDON 8, NYAM 16, NYPM 12

| row | weights ASIA / LONDON / NYAM / NYPM | income | max DD | worst week | peak lots per session | notes |
|---|---|---|---|---|---|---|
| 1x (DD <= base, worst week kept), capacity peak <= 1x as-built | 1x / 1x / 1x / 1x | +4001k | 79.1k | -66.6k | ASIA 18, LONDON 8, NYAM 16, NYPM 12 | |
| 1x (DD <= base, worst week kept), capacity peak <= 1.5x as-built | 1x / 1.5x / 1x / 1x | +4221k | 73.6k | -57.6k | ASIA 18, LONDON 12, NYAM 16, NYPM 12 | |
| 1x (DD <= base, worst week kept), capacity none | 1x / 2x / 1x / 1x | +4442k | 74.6k | -48.6k | ASIA 18, LONDON 16, NYAM 16, NYPM 12 | |
| 1.5x DD cap, capacity peak <= 1x as-built | 1x / 1x / 1x / 1x | +4001k | 79.1k | -66.6k | ASIA 18, LONDON 8, NYAM 16, NYPM 12 | |
| 1.5x DD cap, capacity peak <= 1.5x as-built | 1.5x / 1.5x / 1.5x / 1.5x | +6002k | 118.7k | -100.0k | ASIA 27, LONDON 12, NYAM 24, NYPM 18 | |
| 1.5x DD cap, capacity none | 0.5x / 2x / 2x / 2x | +6457k | 118.5k | -67.0k | ASIA 9, LONDON 16, NYAM 32, NYPM 24 | |
| 2x DD cap, capacity peak <= 1x as-built | 1x / 1x / 1x / 1x | +4001k | 79.1k | -66.6k | ASIA 18, LONDON 8, NYAM 16, NYPM 12 | |
| 2x DD cap, capacity peak <= 1.5x as-built | 1.5x / 1.5x / 1.5x / 1.5x | +6002k | 118.7k | -100.0k | ASIA 27, LONDON 12, NYAM 24, NYPM 18 | |
| 2x DD cap, capacity none | 2x / 2x / 2x / 2x | +8003k | 158.3k | -133.3k | ASIA 36, LONDON 16, NYAM 32, NYPM 24 | |

## Session weights WITH the best joint layer combo [DAYSTOP 20000; CARRY 3000 1 0.5; SIZER 10 30000 0.5; WEEKSTOP 40000]
| row | weights | income | max DD | worst week |
|---|---|---|---|---|
| 1x | 1.5x / 1.5x / 1.5x / 1.5x | +4919k | 74.0k | -45.9k |
| 1.5x | 1.5x / 1.5x / 1.5x / 1.5x | +4919k | 74.0k | -45.9k |
| 2x | 1.5x / 1.5x / 1.5x / 1.5x | +4919k | 74.0k | -45.9k |

HELD-OUT weights (no layers; chosen on 3 periods: max income with DD <= base DD, read on 2; 10 splits): income +47k per window, DD +4.6%, worst week +1.2k, DD <= base 4 of 10. Weights picked: 1/1.5/1/1 | 1/1.5/1/1 | 1/1.5/1/1 | 1/1/1/1 | 1/1/1/1 | 1/1/1/1 | 1/1.5/1/1 | 1/1.5/1/1 | 1/1.5/1/1 | 1/1/1/1

## 4. Code-level definitions of each whole-day layer (what the build must track)
State kept across the four sessions of one trading day D (day D = exits from 17:00 ET D-1 to 17:00 ET D, i.e. the ET exit + 7 h date used everywhere): closedPnL_day = sum of realised net P&L (gross - $4.84 per lot per trade) of all trades closed so far today in ANY session; closedPnL_week = the same over the Mon-Sun week of trading dates; peak_day = max over today's closed-trade sequence of closedPnL_day (>= 0). A trade's decision is taken once, at its entry order time, from closed P&L only (open trades are not marked).
* DAYSTOP X: at entry, if closedPnL_day <= -X: do not enter (skip the trade). Best row: X = $20k (155 trades skipped, DD 79.1k -> 61.6k, income -1%); $15k: DD 56.5k, ww -36.6k, income -6%. Units: $ per day (1R = $7.2k; $/lot equivalent = X / 36 lots live whole-book as built).
* WEEKSTOP W: same on closedPnL_week (reset Monday 17:00 ET Sunday-evening session counted to the following trading date). Best: W = $20k (1,400 trades skipped, DD 49.2k, worst week -25.5k, income -7%).
* CARRY thr fL fN: at entry of a London trade (fL) or a NY AM / NY PM trade (fN), if the closed P&L of the EARLIER sessions of the same day <= -thr, multiply the trade size by f (1 full, 0.5 half, 0 off); linear scaling of the exact trade's net. Best: thr $3k, London full, NY half: DD 53.6k, ww -44.6k, income -10%; thr $7.2k (1R) London full / NY half: DD 59.5k, income -4%.
* LOCK L (lock after a winning session): at entry, if closedPnL_day >= +L skip. Result: no drawdown benefit at any L from $15k to $60k (DD 77.0-79.1k); costs 0-16% of income.
* GB A k (whole-day give-back lock): once peak_day >= A, skip when closedPnL_day <= peak_day x (1 - k). No drawdown benefit (77.0-79.1k) at any tested A (15-50k) and k (0.3, 0.5).
* SIZER n Z f (whole-book sizer): all trades of day D multiplied by f when the whole-book closed P&L of the previous n trading days <= -Z. Best: n 10, Z $15k, f 0.5: DD 61.1k, income -2%.
Lots: scale each session's as-built lots by the stated weight; per-book lots are in the weekly table section.

## 5. Caveats
Replay, not a combined engine run; linear scaling; in-sample parameter choice; walk-forward share of the best joint combo is 54% (< 58% = WEAK); held-out 10 splits (3 periods chosen, 2 read) for the layer combo shows DD -9.5% with DD <= base in 6 of 10 and worst week better in 9 of 10, at -143k income per window; the weights re-pick does not hold out (DD +4.6%, 4 of 10). No excess over null in NY PM; trio not included in these whole-book rows (NY PM = live as built). London row is a stand-in. NY AM row is Josh's J1-G fib row.
