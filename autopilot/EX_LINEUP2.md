# EX_LINEUP2: consistency-ranked Asia replacement lineups (EX-LINEUP2, 2026-12-01; research only, no addresses)

LABELS: EXACT engine, book MF1, fee $4.84/trade in, 42 months 2023-04..2026-10, Nov 2025 zeroed in every series. P0..P4 = six-month periods back from 2026-11-08 (P0 only to 2026-10-30 in the exact runs). PRIMARY basis (Josh 1 Dec: "1 lot scaled up is fine"): '1-lot scaled' = exact 1-lot run x lots. CHECK basis: 'real 6-lot' = exact run TL3_HF_RDO<k>_L6 / 6 x lots. Every lineup number is IN-SAMPLE (pool and pick use P0..P4) except the walk-forward table. Live trio: 'as built' and 'per lot x6' (= 6 lots of each book per lot, linear). Whole contracts, 18 Asia lots. Rule: all 5 periods positive, then mean rank of worst-period net / worst week / max DD, income second. Pool: 14 cells exact-positive in all 5 periods (RDO2,4,5,6,9,12,15,16,17,18,21,22,25,30), all >= 1 trade per session in P0-P2, >= 1 fade cell (RDO5 or RDO17) in every lineup.

## 1. Answer first
* The live trio is ALSO positive in all five periods (as built +455.0k / +166.4k / +131.1k / +79.0k / +77.1k); it is only recent-heavy per book. At equal max DD (51.1k = live as built) the best all-new lineup (1-lot scaled) has worst period +114.6k vs +77.1k, worst week -24.9k vs -36.5k, income +940k vs +1070k (-12%). At 18 lots (live x6 DD 81.7k) worst period +183k vs +129k, worst week -40k vs -71k, income +1504k vs +1807k (-17%). At the lots as built the lineup carries MORE drawdown than live as built (70.2k vs 51.1k; per period 49-67k vs 31-48k). So: more even and a smaller worst week per unit of DD, but NOT a lower drawdown at the same lots, and less income at equal DD.
* Walk-forward (out of sample, 3 half-year picks): lineups +772k..+971k over 18 months vs live as built +752k, but block DD 78-113k vs 40.8k; the latest half-year live as built (+455.0k, DD 31.3k) beat every pick (+291k..+405k).
* Real size breaks two cells of the 1-lot-scaled pick: RDO9 (real/6x 0.15, P3 negative) and RDO12 (0.52, P3 negative). Real-size all-new (same lots) ALL +921.9k vs +1291.9k, DD 88.0k vs 70.2k. Re-pick on the real-size pool (10 cells) in section 4.
* Does the fit reduce drawdown: NOT TESTED here (step 8 not part of this order).

## 2. Capacity: real 6-lot vs 6 x 1-lot (exact, ALL net, max DD, worst week, matched-trade slip)
| cell | months done (of 42) | exact 6-lot net P0 | P1 | P2 | P3 | P4 | ALL | 6 x exact 1-lot ALL | ratio real / 6x | real max DD (ALL) | 6 x 1-lot max DD | real worst wk | 6x worst wk | matched trades | extra slip per lot per trade ($, real6 - 1lot, same signal) | trades 6-lot / 1-lot | mean lots/trade 6-lot / 1-lot |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RDO4 tm30 | 42 | +174.4k | +238.4k | +137.7k | +54.4k | +131.6k | +885.8k | +931.2k | 0.95 | 86.0k | 106.8k | -37.5k | -38.1k | 1205 | -0.6 | 1209 / 1212 | 5.28 / 1.00 |
| RDO5 tm15 | 42 | +106.6k | +104.3k | +52.9k | +53.8k | +31.5k | +391.1k | +420.1k | 0.93 | 49.2k | 60.0k | -19.3k | -22.7k | 1281 | -3.9 | 1286 / 1281 | 5.17 / 1.00 |
| RDO6 wrenko_10 | 42 | +176.0k | +109.3k | +67.6k | +80.8k | +34.0k | +561.8k | +734.0k | 0.77 | 84.8k | 68.1k | -37.4k | -46.7k | 1591 | -12.5 | 1602 / 1608 | 5.39 / 1.00 |
| RDO1 rng_20 | 42 | +128.2k | +197.3k | +99.8k | -43.0k | -28.1k | +384.3k | +582.1k | 0.66 | 156.9k | 161.4k | -44.1k | -48.4k | 1281 | -14.8 | 1291 / 1286 | 5.43 / 1.00 |
| RDO15 vol_500 | 42 | +186.3k | +80.0k | +44.2k | +61.5k | +53.4k | +446.5k | +575.9k | 0.78 | 63.0k | 54.2k | -23.0k | -29.1k | 1004 | -9.8 | 1006 / 1008 | 5.26 / 1.00 |
| RDO21 time_m_7 | 42 | +119.8k | +112.2k | +81.3k | +7.3k | +74.8k | +446.8k | +552.8k | 0.81 | 84.7k | 70.6k | -36.4k | -34.4k | 1125 | -6.5 | 1128 / 1128 | 5.16 / 1.00 |
| RDO2 tm240 | 42 | +222.5k | +119.3k | +35.8k | -24.6k | +7.1k | +380.9k | +534.0k | 0.71 | 122.0k | 123.3k | -25.3k | -26.8k | 1144 | -13.6 | 1149 / 1154 | 5.18 / 1.00 |
| RDO9 renko_10 | 42 | +43.8k | +20.6k | +11.1k | -6.8k | +8.2k | +21.3k | +138.3k | 0.15 | 66.6k | 60.6k | -18.4k | -23.1k | 1188 | -13.9 | 1199 / 1192 | 5.14 / 1.00 |
| RDO12 dlt_100 | 42 | +39.5k | +95.5k | +32.1k | -10.3k | +3.4k | +157.9k | +303.4k | 0.52 | 54.9k | 50.4k | -20.7k | -19.1k | 1296 | -15.0 | 1320 / 1305 | 5.21 / 1.00 |
| RDO16 time_s_5 | 42 | +83.7k | +97.6k | +75.0k | +10.9k | +53.4k | +314.5k | +506.3k | 0.62 | 95.7k | 96.5k | -58.0k | -57.4k | 1475 | -15.5 | 1484 / 1483 | 5.34 / 1.00 |
| RDO17 dol_350 | 42 | +73.6k | +37.6k | +35.3k | -23.8k | -2.7k | +94.5k | +202.1k | 0.47 | 63.3k | 43.8k | -21.3k | -15.2k | 1200 | -14.4 | 1205 / 1200 | 5.50 / 1.00 |
| RDO18 vol_2600 | 42 | +45.9k | +29.6k | +48.9k | +41.3k | +44.1k | +208.6k | +294.3k | 0.71 | 35.9k | 38.1k | -12.8k | -11.8k | 1332 | -9.4 | 1336 / 1340 | 5.32 / 1.00 |
| RDO22 vsess_50 | 42 | +102.2k | +62.1k | +100.3k | +33.1k | +132.1k | +420.6k | +563.1k | 0.75 | 81.4k | 73.4k | -28.9k | -30.4k | 1595 | -10.6 | 1606 / 1605 | 5.32 / 1.00 |
| RDO25 vsess_30 | 42 | +82.5k | +40.5k | +30.3k | +40.3k | +45.1k | +291.0k | +424.9k | 0.68 | 55.9k | 61.0k | -26.3k | -31.2k | 1781 | -10.6 | 1782 / 1786 | 5.32 / 1.00 |
| RDO30 tick_300 | 42 | +120.1k | +71.0k | +58.4k | +53.9k | +66.1k | +525.1k | +724.0k | 0.73 | 103.1k | 119.9k | -46.3k | -42.7k | 2127 | -14.2 | 2129 / 2160 | 5.33 / 1.00 |

## 3. Lineups, 1-lot scaled (primary)
#### Best lineup per set (rank-1 by the consistency rule), basis: exact 1-lot x lots (linear)
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| N=3 eq: RDO5 tm15 x6; RDO18 vol_2600 x6; RDO25 vsess_30 x6 [best of 144 passing / 144] | +292.5k | +238.8k | +156.5k | +171.1k | +166.9k | +156.5k | 5 | -39.3k | +1139.3k | 83.8k | +39.7k | 13.6 | +65.9k | +139.8k | +274.7k / 38.9k |
| N=3 invdd: RDO5 tm15 x5; RDO18 vol_2600 x8; RDO25 vsess_30 x5 [best of 144 passing / 144] | +282.1k | +238.8k | +151.6k | +163.4k | +168.5k | +151.6k | 5 | -34.2k | +1096.5k | 86.4k | +34.3k | 12.7 | +61.5k | +123.9k | +267.8k / 38.4k |
| N=4 eq: RDO5 tm15 x5; RDO9 renko_10 x5; RDO18 vol_2600 x4; RDO25 vsess_30 x4 [best of 506 passing / 506] | +291.5k | +203.7k | +146.8k | +131.2k | +134.4k | +131.2k | 5 | -25.1k | +944.7k | 75.7k | +16.5k | 12.5 | +66.2k | +116.1k | +275.5k / 37.7k |
| N=4 invdd: RDO5 tm15 x4; RDO9 renko_10 x4; RDO18 vol_2600 x6; RDO21 time_m_7 x4 [best of 506 passing / 506] | +295.3k | +261.2k | +189.7k | +120.2k | +149.8k | +120.2k | 5 | -26.2k | +1035.1k | 71.2k | +11.1k | 14.5 | +78.2k | +71.8k | +298.1k / 65.6k |
| N=5 eq: RDO5 tm15 x4; RDO6 wrenko_10 x4; RDO9 renko_10 x4; RDO21 time_m_7 x3; RDO22 vsess_50 x3 [best of 1210 passing / 1210] | +405.0k | +289.7k | +242.6k | +177.5k | +209.3k | +177.5k | 5 | -42.7k | +1419.6k | 73.0k | +33.6k | 19.5 | +109.1k | +71.7k | +405.7k / 64.5k |
| N=5 invdd: RDO5 tm15 x4; RDO9 renko_10 x3; RDO18 vol_2600 x5; RDO21 time_m_7 x3; RDO25 vsess_30 x3 [best of 1210 passing / 1210] | +308.5k | +245.1k | +181.4k | +133.2k | +158.9k | +133.2k | 5 | -28.7k | +1083.3k | 70.3k | +19.9k | 15.4 | +69.0k | +116.0k | +307.2k / 32.9k |
| N=6 eq: RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO12 dlt_100 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3 [best of 2079 passing / 2079] | +369.8k | +275.8k | +191.1k | +157.4k | +195.5k | +157.4k | 5 | -34.2k | +1291.9k | 70.2k | +24.2k | 18.4 | +101.1k | +96.0k | +379.2k / 53.2k |
| N=6 invdd: RDO5 tm15 x3; RDO6 wrenko_10 x2; RDO9 renko_10 x3; RDO12 dlt_100 x3; RDO18 vol_2600 x4; RDO25 vsess_30 x3 [best of 2079 passing / 2079] | +316.7k | +261.1k | +151.8k | +138.9k | +139.0k | +138.9k | 5 | -29.7k | +1084.2k | 62.5k | +20.7k | 17.3 | +95.0k | +97.2k | +316.6k / 27.0k |
| LIVE trio as built (AS-NR7+RSI+PNF) | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +77.1k | 5 | -36.5k | +1070.3k | 51.1k | +41.7k | 20.9 | -8.5k | +82.4k | +443.4k / 31.3k |
| LIVE trio per lot x 6 each (18 lots) | +829.9k | +255.9k | +145.7k | +222.5k | +129.1k | +129.1k | 5 | -70.9k | +1806.7k | 81.7k | +63.5k | 22.1 | -13.3k | +176.8k | +831.1k / 68.6k |

#### Runners-up (rank 2 and 3)
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| N=3 eq #2: RDO5 tm15 x6; RDO18 vol_2600 x6; RDO21 time_m_7 x6 | +305.1k | +320.7k | +225.5k | +154.0k | +174.9k | +154.0k | 5 | -39.6k | +1267.2k | 87.4k | +31.8k | 14.5 | +94.4k | +73.6k | +310.3k / 87.4k |
| N=3 eq #3: RDO5 tm15 x6; RDO9 renko_10 x6; RDO25 vsess_30 x6 | +315.3k | +190.5k | +152.3k | +135.0k | +128.4k | +128.4k | 5 | -38.2k | +983.3k | 80.7k | +20.9k | 12.2 | +69.3k | +151.5k | +294.9k / 35.1k |
| N=3 invdd #2: RDO5 tm15 x5; RDO9 renko_10 x5; RDO18 vol_2600 x8 | +253.3k | +224.6k | +142.0k | +123.0k | +126.3k | +123.0k | 5 | -26.9k | +857.7k | 87.0k | +7.7k | 9.9 | +74.0k | +45.8k | +238.7k / 68.5k |
| N=3 invdd #3: RDO5 tm15 x6; RDO9 renko_10 x6; RDO25 vsess_30 x6 | +315.3k | +190.5k | +152.3k | +135.0k | +128.4k | +128.4k | 5 | -38.2k | +983.3k | 80.7k | +20.9k | 12.2 | +69.3k | +151.5k | +294.9k / 35.1k |
| N=4 eq #2: RDO5 tm15 x5; RDO12 dlt_100 x5; RDO18 vol_2600 x4; RDO25 vsess_30 x4 | +270.0k | +296.8k | +141.7k | +134.1k | +136.9k | +134.1k | 5 | -27.3k | +1082.4k | 79.7k | +21.2k | 13.6 | +100.7k | +96.3k | +279.4k / 30.4k |
| N=4 eq #3: RDO5 tm15 x5; RDO18 vol_2600 x5; RDO21 time_m_7 x4; RDO25 vsess_30 x4 | +319.2k | +277.8k | +201.2k | +158.2k | +179.9k | +158.2k | 5 | -42.1k | +1247.1k | 76.0k | +35.6k | 16.4 | +74.6k | +132.5k | +319.1k / 38.0k |
| N=4 invdd #2: RDO5 tm15 x4; RDO12 dlt_100 x4; RDO18 vol_2600 x6; RDO25 vsess_30 x4 | +269.7k | +281.0k | +139.6k | +133.9k | +146.5k | +133.9k | 5 | -29.2k | +1059.9k | 74.8k | +20.1k | 14.2 | +86.9k | +100.0k | +277.5k / 29.5k |
| N=4 invdd #3: RDO5 tm15 x4; RDO9 renko_10 x4; RDO18 vol_2600 x6; RDO25 vsess_30 x4 | +286.9k | +206.5k | +143.8k | +131.6k | +144.5k | +131.6k | 5 | -27.5k | +949.8k | 78.6k | +16.3k | 12.1 | +59.2k | +115.9k | +274.4k / 35.1k |
| N=5 eq #2: RDO5 tm15 x4; RDO6 wrenko_10 x4; RDO9 renko_10 x4; RDO12 dlt_100 x3; RDO22 vsess_50 x3 | +368.5k | +296.0k | +199.3k | +163.5k | +181.5k | +163.5k | 5 | -39.8k | +1294.9k | 76.2k | +24.4k | 17.0 | +123.1k | +46.0k | +372.8k / 64.6k |
| N=5 eq #3: RDO5 tm15 x4; RDO12 dlt_100 x4; RDO18 vol_2600 x4; RDO21 time_m_7 x3; RDO25 vsess_30 x3 | +295.1k | +311.6k | +176.5k | +129.5k | +154.5k | +129.5k | 5 | -29.6k | +1167.4k | 68.8k | +20.5k | 17.0 | +97.2k | +102.1k | +313.7k / 49.5k |
| N=5 invdd #2: RDO5 tm15 x4; RDO9 renko_10 x3; RDO18 vol_2600 x6; RDO21 time_m_7 x3; RDO30 tick_300 x2 | +317.0k | +267.2k | +191.0k | +137.6k | +165.7k | +137.6k | 5 | -32.2k | +1161.2k | 68.3k | +21.5k | 17.0 | +63.1k | +77.2k | +303.4k / 62.4k |
| N=5 invdd #3: RDO5 tm15 x3; RDO12 dlt_100 x4; RDO18 vol_2600 x5; RDO21 time_m_7 x3; RDO25 vsess_30 x3 | +294.3k | +306.4k | +172.8k | +123.8k | +158.2k | +123.8k | 5 | -29.1k | +1146.4k | 66.4k | +17.3k | 17.3 | +90.8k | +103.8k | +316.0k / 52.6k |
| N=6 eq #2: RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO18 vol_2600 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3 | +371.3k | +244.1k | +196.3k | +173.8k | +213.2k | +173.8k | 5 | -35.7k | +1287.3k | 74.1k | +30.8k | 17.4 | +78.7k | +102.0k | +366.8k / 42.2k |
| N=6 eq #3: RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO18 vol_2600 x3; RDO21 time_m_7 x3; RDO25 vsess_30 x3 | +375.9k | +262.2k | +203.9k | +165.6k | +168.9k | +165.6k | 5 | -42.8k | +1282.2k | 62.0k | +36.5k | 20.7 | +90.3k | +125.4k | +369.5k / 33.5k |
| N=6 invdd #2: RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO12 dlt_100 x4; RDO22 vsess_50 x2; RDO25 vsess_30 x3 | +359.1k | +284.0k | +179.2k | +150.0k | +171.4k | +150.0k | 5 | -33.3k | +1248.6k | 66.3k | +23.1k | 18.8 | +109.6k | +95.2k | +369.2k / 50.4k |
| N=6 invdd #3: RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO18 vol_2600 x4; RDO21 time_m_7 x2; RDO25 vsess_30 x3 | +364.2k | +253.8k | +191.1k | +166.4k | +165.5k | +165.5k | 5 | -41.0k | +1239.1k | 63.8k | +35.6k | 19.4 | +87.4k | +118.8k | +354.4k / 30.0k |

#### MIXED lineups keeping AS-PNF (12 lots of knock-out cells replace AS-NR7 and AS-RSI), basis: exact 1-lot x lots (linear)
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MIXED PNF as built + N=2 eq 12 lots: RDO5 tm15 x6; RDO9 renko_10 x6 [25 pass] | +309.5k | +299.9k | +193.8k | +85.5k | +91.6k | +85.5k | 5 | -40.0k | +1027.0k | 84.7k | +24.3k | 12.1 | +50.6k | +64.2k | +276.0k / 68.0k |
| MIXED PNF as built + N=2 invdd 12 lots: RDO5 tm15 x6; RDO9 renko_10 x6 [25 pass] | +309.5k | +299.9k | +193.8k | +85.5k | +91.6k | +85.5k | 5 | -40.0k | +1027.0k | 84.7k | +24.3k | 12.1 | +50.6k | +64.2k | +276.0k / 68.0k |
| MIXED PNF as built + N=3 eq 12 lots: RDO5 tm15 x4; RDO6 wrenko_10 x4; RDO9 renko_10 x4 [144 pass] | +391.2k | +335.3k | +222.6k | +136.9k | +120.1k | +120.1k | 5 | -40.7k | +1330.2k | 80.1k | +50.5k | 16.6 | +73.5k | +73.9k | +353.9k / 67.1k |
| MIXED PNF as built + N=3 invdd 12 lots: RDO5 tm15 x4; RDO18 vol_2600 x5; RDO25 vsess_30 x3 [144 pass] | +313.7k | +322.2k | +194.1k | +116.6k | +143.4k | +116.6k | 5 | -36.9k | +1206.3k | 78.9k | +43.1k | 15.3 | +28.6k | +108.7k | +287.9k / 41.1k |
| MIXED PNF as built + N=4 eq 12 lots: RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO18 vol_2600 x3 [506 pass] | +363.8k | +330.7k | +210.8k | +124.7k | +128.0k | +124.7k | 5 | -32.0k | +1262.0k | 78.8k | +43.8k | 16.0 | +57.3k | +71.2k | +332.8k / 55.0k |
| MIXED PNF as built + N=4 invdd 12 lots: RDO5 tm15 x3; RDO6 wrenko_10 x2; RDO9 renko_10 x3; RDO18 vol_2600 x4 [506 pass] | +341.1k | +323.3k | +202.1k | +112.0k | +125.9k | +112.0k | 5 | -29.0k | +1188.7k | 79.0k | +37.2k | 15.0 | +48.1k | +68.6k | +312.7k / 45.9k |
| MIXED PNF per lot x6 + N=2 eq 12 lots: RDO4 tm30 x6; RDO5 tm15 x6 [25 pass] | +526.0k | +600.2k | +273.6k | +184.4k | +243.6k | +184.4k | 5 | -48.3k | +2102.6k | 117.1k | +47.6k | 18.0 | +90.1k | +80.0k | +516.8k / 61.2k |
| MIXED PNF per lot x6 + N=2 invdd 12 lots: RDO4 tm30 x3; RDO17 dol_350 x9 [25 pass] | +520.1k | +452.1k | +223.2k | +97.7k | +115.8k | +97.7k | 5 | -52.6k | +1520.0k | 93.6k | +25.0k | 16.2 | +21.8k | +183.3k | +532.3k / 46.9k |
| MIXED PNF per lot x6 + N=3 eq 12 lots: RDO4 tm30 x4; RDO5 tm15 x4; RDO18 vol_2600 x4 [144 pass] | +480.0k | +539.8k | +241.4k | +177.6k | +209.5k | +177.6k | 5 | -39.0k | +1848.4k | 104.2k | +41.4k | 17.7 | +65.8k | +80.7k | +468.9k / 51.2k |
| MIXED PNF per lot x6 + N=3 invdd 12 lots: RDO4 tm30 x2; RDO17 dol_350 x5; RDO18 vol_2600 x5 [144 pass] | +468.8k | +445.7k | +206.8k | +126.4k | +134.0k | +126.4k | 5 | -43.6k | +1475.3k | 96.7k | +26.8k | 15.3 | +21.7k | +138.8k | +470.4k / 52.8k |
| MIXED PNF per lot x6 + N=4 eq 12 lots: RDO2 tm240 x3; RDO4 tm30 x3; RDO5 tm15 x3; RDO18 vol_2600 x3 [506 pass] | +541.2k | +543.5k | +231.6k | +160.4k | +178.5k | +160.4k | 5 | -41.2k | +1841.1k | 93.0k | +29.3k | 19.8 | +23.8k | +121.0k | +523.7k / 58.1k |
| MIXED PNF per lot x6 + N=4 invdd 12 lots: RDO2 tm240 x2; RDO4 tm30 x2; RDO5 tm15 x3; RDO18 vol_2600 x5 [506 pass] | +491.0k | +507.2k | +217.2k | +167.3k | +162.5k | +162.5k | 5 | -38.0k | +1695.0k | 97.2k | +32.5k | 17.4 | +28.0k | +106.3k | +471.3k / 52.5k |
| LIVE trio as built | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +77.1k | 5 | -36.5k | +1070.3k | 51.1k | +41.7k | 20.9 | -8.5k | +82.4k | +443.4k / 31.3k |
| LIVE trio per lot x6 | +829.9k | +255.9k | +145.7k | +222.5k | +129.1k | +129.1k | 5 | -70.9k | +1806.7k | 81.7k | +63.5k | 22.1 | -13.3k | +176.8k | +831.1k / 68.6k |

#### Equal-DD comparison (every row scaled linearly so ALL-window max DD equals the reference; basis: exact 1-lot x lots (linear))
| set | scaled to max DD of | scale | worst period | worst week | ALL net | P0..P4 |
|---|---|---|---|---|---|---|
| BEST ALL-NEW (RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO12 dlt_100 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3) | live as built (51.1k) | x0.73 | +114.6k | -24.9k | +940.4k | +269.2k +200.8k +139.1k +114.6k +142.3k |
| BEST MIXED (PNF as built RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO18 vol_2600 x3) | live as built (51.1k) | x0.65 | +80.9k | -20.8k | +819.0k | +236.1k +214.6k +136.8k +80.9k +83.1k |
| LIVE as built | live as built (51.1k) | x1.00 | +77.1k | -36.5k | +1070.3k | +455.0k +166.4k +131.1k +79.0k +77.1k |
| LIVE x6 | live as built (51.1k) | x0.63 | +80.8k | -44.3k | +1129.9k | +519.0k +160.0k +91.1k +139.1k +80.8k |
| BEST ALL-NEW (RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO12 dlt_100 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3) | live x6 (81.7k) | x1.16 | +183.2k | -39.8k | +1503.6k | +430.4k +321.0k +222.4k +183.2k +227.5k |
| BEST MIXED (PNF as built RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO18 vol_2600 x3) | live x6 (81.7k) | x1.04 | +129.4k | -33.2k | +1309.5k | +377.5k +343.2k +218.8k +129.4k +132.8k |
| LIVE as built | live x6 (81.7k) | x1.60 | +123.3k | -58.4k | +1711.3k | +727.6k +266.0k +209.7k +126.3k +123.3k |
| LIVE x6 | live x6 (81.7k) | x1.00 | +129.1k | -70.9k | +1806.7k | +829.9k +255.9k +145.7k +222.5k +129.1k |

#### Max drawdown inside each period
| set | max DD P0 / P1 / P2 / P3 / P4 (within each period) |
|---|---|
| BEST ALL-NEW (RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO12 dlt_100 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3) | 53.2k / 66.6k / 49.5k / 48.6k / 50.0k |
| BEST MIXED (PNF as built RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO18 vol_2600 x3) | 55.0k / 51.7k / 44.7k / 41.3k / 57.0k |
| LIVE as built | 31.3k / 40.8k / 40.2k / 42.4k / 48.3k |
| LIVE x6 | 68.6k / 79.6k / 78.3k / 80.2k / 66.7k |

## 4. Lineups on real 6-lot runs (check). 4a: same 14-cell pool (cells without ... all 15 have real runs); 4b: real-size pool of 10 cells
### 4a
#### Best lineup per set (rank-1 by the consistency rule), basis: real exact 6-lot runs / 6 x lots (cells without a real run use the 1-lot run)
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| N=3 eq: RDO5 tm15 x6; RDO18 vol_2600 x6; RDO25 vsess_30 x6 [best of 130 passing / 144] | +235.0k | +174.5k | +132.1k | +135.3k | +120.8k | +120.8k | 5 | -38.1k | +890.7k | 82.6k | +35.1k | 10.8 | +36.9k | +128.1k | +221.9k / 48.4k |
| N=3 invdd: RDO5 tm15 x5; RDO18 vol_2600 x8; RDO25 vsess_30 x5 [best of 129 passing / 144] | +218.8k | +160.2k | +134.6k | +133.4k | +122.7k | +122.7k | 5 | -33.0k | +846.5k | 83.1k | +29.7k | 10.2 | +40.5k | +109.9k | +209.5k / 43.7k |
| N=4 eq: RDO5 tm15 x5; RDO18 vol_2600 x5; RDO21 time_m_7 x4; RDO25 vsess_30 x4 [best of 477 passing / 506] | +261.9k | +213.4k | +159.3k | +110.9k | +143.0k | +110.9k | 5 | -39.9k | +991.6k | 70.1k | +33.5k | 14.1 | +35.4k | +128.8k | +259.4k / 70.1k |
| N=4 invdd: RDO5 tm15 x5; RDO18 vol_2600 x6; RDO21 time_m_7 x3; RDO25 vsess_30 x4 [best of 482 passing / 506] | +249.6k | +199.7k | +153.9k | +116.5k | +137.9k | +116.5k | 5 | -37.2k | +951.9k | 70.6k | +32.1k | 13.5 | +38.2k | +120.9k | +245.7k / 62.0k |
| N=5 eq: RDO5 tm15 x4; RDO9 renko_10 x4; RDO18 vol_2600 x4; RDO25 vsess_30 x3; RDO30 tick_300 x3 [best of 1174 passing / 1210] | +232.2k | +158.8k | +119.7k | +105.9k | +111.5k | +105.9k | 5 | -39.8k | +822.0k | 65.9k | +22.4k | 12.5 | +18.6k | +94.0k | +202.0k / 62.6k |
| N=5 invdd: RDO4 tm30 x2; RDO5 tm15 x4; RDO18 vol_2600 x6; RDO21 time_m_7 x2; RDO25 vsess_30 x4 [best of 1184 passing / 1210] | +270.0k | +243.0k | +177.4k | +124.5k | +164.0k | +124.5k | 5 | -39.9k | +1107.5k | 63.9k | +28.6k | 17.3 | +46.9k | +114.9k | +272.8k / 33.4k |
| N=6 eq: RDO4 tm30 x3; RDO5 tm15 x3; RDO18 vol_2600 x3; RDO21 time_m_7 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3 [best of 2063 passing / 2079] | +315.7k | +293.6k | +225.7k | +115.0k | +229.7k | +115.0k | 5 | -40.9k | +1321.9k | 63.0k | +19.8k | 21.0 | +43.1k | +93.2k | +341.7k / 46.3k |
| N=6 invdd: RDO5 tm15 x3; RDO6 wrenko_10 x2; RDO9 renko_10 x3; RDO18 vol_2600 x5; RDO21 time_m_7 x2; RDO25 vsess_30 x3 [best of 2067 passing / 2079] | +253.3k | +181.2k | +137.6k | +107.4k | +115.5k | +107.4k | 5 | -34.5k | +861.7k | 58.4k | +23.5k | 14.8 | +48.2k | +94.2k | +246.2k / 36.4k |
| LIVE trio as built (AS-NR7+RSI+PNF) | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +77.1k | 5 | -36.5k | +1070.3k | 51.1k | +41.7k | 20.9 | -8.5k | +82.4k | +443.4k / 31.3k |
| LIVE trio per lot x 6 each (18 lots) | +829.9k | +255.9k | +145.7k | +222.5k | +129.1k | +129.1k | 5 | -70.9k | +1806.7k | 81.7k | +63.5k | 22.1 | -13.3k | +176.8k | +831.1k / 68.6k |

#### Runners-up (rank 2 and 3)
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| N=3 eq #2: RDO5 tm15 x6; RDO9 renko_10 x6; RDO25 vsess_30 x6 | +232.9k | +165.4k | +94.3k | +87.2k | +84.9k | +84.9k | 5 | -36.0k | +703.4k | 73.3k | +19.4k | 9.6 | +21.3k | +133.4k | +216.0k / 55.8k |
| N=3 eq #3: RDO5 tm15 x6; RDO9 renko_10 x6; RDO18 vol_2600 x6 | +196.3k | +154.5k | +112.9k | +88.2k | +83.9k | +83.9k | 5 | -27.9k | +621.0k | 78.5k | +8.7k | 7.9 | +56.2k | +58.6k | +186.1k / 72.3k |
| N=3 invdd #2: RDO5 tm15 x6; RDO17 dol_350 x4; RDO18 vol_2600 x8 | +216.9k | +168.9k | +141.6k | +92.9k | +88.6k | +88.6k | 5 | -27.6k | +732.2k | 78.1k | +23.9k | 9.4 | +49.8k | +85.0k | +213.5k / 68.2k |
| N=3 invdd #3: RDO5 tm15 x6; RDO9 renko_10 x4; RDO18 vol_2600 x8 | +197.0k | +157.5k | +125.5k | +104.3k | +95.8k | +95.8k | 5 | -27.7k | +683.4k | 82.9k | +14.0k | 8.2 | +61.4k | +56.8k | +188.0k / 69.5k |
| N=4 eq #2: RDO5 tm15 x5; RDO9 renko_10 x5; RDO18 vol_2600 x4; RDO25 vsess_30 x4 | +210.9k | +150.8k | +106.2k | +93.5k | +92.6k | +92.6k | 5 | -25.7k | +676.7k | 72.0k | +14.8k | 9.4 | +33.3k | +101.9k | +199.7k / 49.7k |
| N=4 eq #3: RDO5 tm15 x5; RDO12 dlt_100 x5; RDO18 vol_2600 x4; RDO25 vsess_30 x4 | +207.4k | +213.3k | +123.6k | +90.6k | +88.6k | +88.6k | 5 | -29.5k | +790.6k | 75.9k | +15.3k | 10.4 | +72.3k | +77.7k | +214.3k / 28.3k |
| N=4 invdd #2: RDO5 tm15 x5; RDO9 renko_10 x3; RDO18 vol_2600 x6; RDO25 vsess_30 x4 | +211.6k | +153.9k | +118.8k | +109.5k | +104.6k | +104.6k | 5 | -27.9k | +739.2k | 76.3k | +20.0k | 9.7 | +38.5k | +100.1k | +201.6k / 47.6k |
| N=4 invdd #3: RDO5 tm15 x5; RDO18 vol_2600 x7; RDO21 time_m_7 x3; RDO22 vsess_50 x3 | +253.4k | +208.6k | +192.0k | +113.1k | +181.2k | +113.1k | 5 | -29.3k | +1003.0k | 85.6k | +19.5k | 11.7 | +52.7k | +55.9k | +269.2k / 72.5k |
| N=5 eq #2: RDO5 tm15 x4; RDO6 wrenko_10 x4; RDO9 renko_10 x4; RDO18 vol_2600 x3; RDO21 time_m_7 x3 | +300.5k | +227.1k | +152.8k | +109.4k | +108.6k | +108.6k | 5 | -44.1k | +977.2k | 59.8k | +30.4k | 16.3 | +76.5k | +73.7k | +288.3k / 53.3k |
| N=5 eq #3: RDO5 tm15 x4; RDO18 vol_2600 x4; RDO21 time_m_7 x4; RDO22 vsess_50 x3; RDO25 vsess_30 x3 | +273.9k | +215.4k | +187.4k | +104.9k | +188.9k | +104.9k | 5 | -38.7k | +1053.5k | 75.0k | +22.5k | 14.0 | +30.3k | +95.4k | +290.5k / 57.6k |
| N=5 invdd #2: RDO4 tm30 x2; RDO5 tm15 x4; RDO9 renko_10 x3; RDO18 vol_2600 x5; RDO25 vsess_30 x4 | +244.3k | +211.0k | +147.7k | +111.8k | +135.9k | +111.8k | 5 | -36.3k | +934.5k | 65.3k | +17.9k | 14.3 | +44.5k | +101.9k | +242.4k / 36.0k |
| N=5 invdd #3: RDO5 tm15 x4; RDO9 renko_10 x3; RDO18 vol_2600 x5; RDO21 time_m_7 x2; RDO25 vsess_30 x4 | +226.2k | +168.9k | +128.9k | +96.1k | +116.9k | +96.1k | 5 | -28.7k | +788.1k | 68.1k | +19.2k | 11.6 | +30.8k | +110.0k | +221.7k / 51.2k |
| N=6 eq #2: RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO18 vol_2600 x3; RDO21 time_m_7 x3; RDO25 vsess_30 x3 | +287.3k | +208.3k | +146.1k | +108.3k | +118.9k | +108.3k | 5 | -42.7k | +960.3k | 56.2k | +29.8k | 17.1 | +52.5k | +103.3k | +278.4k / 46.5k |
| N=6 eq #3: RDO4 tm30 x3; RDO5 tm15 x3; RDO15 vol_500 x3; RDO17 dol_350 x3; RDO18 vol_2600 x3; RDO25 vsess_30 x3 | +334.6k | +265.2k | +174.7k | +113.7k | +151.6k | +113.7k | 5 | -43.9k | +1158.7k | 62.3k | +18.1k | 18.6 | +37.1k | +113.9k | +349.9k / 38.5k |
| N=6 invdd #2: RDO4 tm30 x2; RDO5 tm15 x4; RDO18 vol_2600 x5; RDO21 time_m_7 x2; RDO22 vsess_50 x2; RDO25 vsess_30 x3 | +282.7k | +252.1k | +197.6k | +121.9k | +193.2k | +121.9k | 5 | -38.3k | +1164.5k | 67.9k | +23.2k | 17.2 | +46.9k | +92.4k | +296.7k / 36.2k |
| N=6 invdd #3: RDO4 tm30 x2; RDO5 tm15 x3; RDO9 renko_10 x3; RDO18 vol_2600 x5; RDO21 time_m_7 x2; RDO25 vsess_30 x3 | +252.8k | +224.2k | +160.9k | +98.6k | +148.0k | +98.6k | 5 | -34.5k | +969.7k | 57.3k | +15.3k | 16.9 | +42.6k | +99.4k | +257.5k / 33.2k |

#### MIXED lineups keeping AS-PNF (12 lots of knock-out cells replace AS-NR7 and AS-RSI), basis: real exact 6-lot runs / 6 x lots (cells without a real run use the 1-lot run)
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MIXED PNF as built + N=2 eq 12 lots: RDO5 tm15 x6; RDO18 vol_2600 x6 [20 pass] | +280.7k | +291.7k | +192.8k | +99.6k | +109.8k | +99.6k | 5 | -36.1k | +1068.3k | 87.9k | +42.5k | 12.2 | +35.1k | +80.1k | +256.7k / 67.4k |
| MIXED PNF as built + N=2 invdd 12 lots: RDO5 tm15 x5; RDO18 vol_2600 x7 [20 pass] | +270.6k | +279.3k | +192.2k | +97.5k | +111.9k | +97.5k | 5 | -34.3k | +1037.9k | 85.5k | +38.8k | 12.1 | +32.8k | +74.3k | +249.3k / 68.0k |
| MIXED PNF as built + N=3 eq 12 lots: RDO4 tm30 x4; RDO5 tm15 x4; RDO18 vol_2600 x4 [132 pass] | +346.2k | +406.0k | +250.7k | +104.2k | +172.3k | +104.2k | 5 | -37.4k | +1459.0k | 78.8k | +38.3k | 18.5 | +47.1k | +83.8k | +338.3k / 52.8k |
| MIXED PNF as built + N=3 invdd 12 lots: RDO5 tm15 x4; RDO18 vol_2600 x5; RDO25 vsess_30 x3 [131 pass] | +278.8k | +272.2k | +182.2k | +94.9k | +114.5k | +94.9k | 5 | -36.8k | +1048.7k | 72.2k | +40.5k | 14.5 | +13.1k | +106.0k | +256.9k / 47.8k |
| MIXED PNF as built + N=4 eq 12 lots: RDO4 tm30 x3; RDO5 tm15 x3; RDO18 vol_2600 x3; RDO21 time_m_7 x3 [490 pass] | +351.6k | +400.0k | +251.4k | +82.9k | +175.2k | +82.9k | 5 | -34.9k | +1434.8k | 66.8k | +38.1k | 21.5 | +32.6k | +97.7k | +348.0k / 53.4k |
| MIXED PNF as built + N=4 invdd 12 lots: RDO4 tm30 x2; RDO5 tm15 x3; RDO18 vol_2600 x5; RDO21 time_m_7 x2 [490 pass] | +317.9k | +351.5k | +231.2k | +86.4k | +155.5k | +86.4k | 5 | -31.2k | +1282.2k | 71.4k | +35.9k | 18.0 | +31.2k | +86.1k | +310.2k / 45.5k |
| MIXED PNF per lot x6 + N=2 eq 12 lots: RDO4 tm30 x6; RDO5 tm15 x6 [25 pass] | +515.5k | +602.5k | +283.2k | +188.8k | +186.8k | +186.8k | 5 | -49.2k | +2028.2k | 102.4k | +52.7k | 19.8 | +68.3k | +122.1k | +504.9k / 68.0k |
| MIXED PNF per lot x6 + N=2 invdd 12 lots: RDO5 tm15 x5; RDO18 vol_2600 x7 [25 pass] | +377.0k | +381.3k | +193.8k | +173.7k | +101.4k | +101.4k | 5 | -45.4k | +1320.6k | 103.7k | +44.3k | 12.7 | +41.2k | +93.6k | +353.0k / 90.7k |
| MIXED PNF per lot x6 + N=3 eq 12 lots: RDO4 tm30 x4; RDO17 dol_350 x4; RDO18 vol_2600 x4 [144 pass] | +430.5k | +463.5k | +240.5k | +128.6k | +139.0k | +128.6k | 5 | -45.3k | +1543.9k | 87.8k | +28.6k | 17.6 | +24.4k | +111.8k | +434.1k / 57.3k |
| MIXED PNF per lot x6 + N=3 invdd 12 lots: RDO4 tm30 x3; RDO17 dol_350 x3; RDO18 vol_2600 x6 [144 pass] | +404.5k | +427.4k | +228.0k | +137.3k | +132.2k | +132.2k | 5 | -41.7k | +1450.0k | 88.8k | +28.0k | 16.3 | +25.8k | +100.1k | +404.6k / 56.6k |
| MIXED PNF per lot x6 + N=4 eq 12 lots: RDO4 tm30 x3; RDO5 tm15 x3; RDO18 vol_2600 x3; RDO21 time_m_7 x3 [506 pass] | +457.9k | +502.1k | +253.0k | +159.0k | +164.7k | +159.0k | 5 | -47.3k | +1717.5k | 84.9k | +43.6k | 20.2 | +40.9k | +117.0k | +451.7k / 58.4k |
| MIXED PNF per lot x6 + N=4 invdd 12 lots: RDO4 tm30 x2; RDO5 tm15 x3; RDO18 vol_2600 x5; RDO21 time_m_7 x2 [506 pass] | +424.2k | +453.5k | +232.8k | +162.5k | +145.0k | +145.0k | 5 | -43.1k | +1564.9k | 89.5k | +41.4k | 17.5 | +39.5k | +105.4k | +413.9k / 64.4k |
| LIVE trio as built | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +77.1k | 5 | -36.5k | +1070.3k | 51.1k | +41.7k | 20.9 | -8.5k | +82.4k | +443.4k / 31.3k |
| LIVE trio per lot x6 | +829.9k | +255.9k | +145.7k | +222.5k | +129.1k | +129.1k | 5 | -70.9k | +1806.7k | 81.7k | +63.5k | 22.1 | -13.3k | +176.8k | +831.1k / 68.6k |

#### Equal-DD comparison (every row scaled linearly so ALL-window max DD equals the reference; basis: real exact 6-lot runs / 6 x lots (cells without a real run use the 1-lot run))
| set | scaled to max DD of | scale | worst period | worst week | ALL net | P0..P4 |
|---|---|---|---|---|---|---|
| BEST ALL-NEW (RDO5 tm15 x3; RDO6 wrenko_10 x2; RDO9 renko_10 x3; RDO18 vol_2600 x5; RDO21 time_m_7 x2; RDO25 vsess_30 x3) | live as built (51.1k) | x0.88 | +94.0k | -30.2k | +754.6k | +221.8k +158.7k +120.5k +94.0k +101.1k |
| BEST MIXED (PNF as built RDO4 tm30 x2; RDO5 tm15 x3; RDO18 vol_2600 x5; RDO21 time_m_7 x2) | live as built (51.1k) | x0.72 | +61.8k | -22.3k | +917.7k | +227.5k +251.5k +165.5k +61.8k +111.3k |
| LIVE as built | live as built (51.1k) | x1.00 | +77.1k | -36.5k | +1070.3k | +455.0k +166.4k +131.1k +79.0k +77.1k |
| LIVE x6 | live as built (51.1k) | x0.63 | +80.8k | -44.3k | +1129.9k | +519.0k +160.0k +91.1k +139.1k +80.8k |
| BEST ALL-NEW (RDO5 tm15 x3; RDO6 wrenko_10 x2; RDO9 renko_10 x3; RDO18 vol_2600 x5; RDO21 time_m_7 x2; RDO25 vsess_30 x3) | live x6 (81.7k) | x1.40 | +150.3k | -48.4k | +1206.6k | +354.7k +253.7k +192.6k +150.3k +161.7k |
| BEST MIXED (PNF as built RDO4 tm30 x2; RDO5 tm15 x3; RDO18 vol_2600 x5; RDO21 time_m_7 x2) | live x6 (81.7k) | x1.14 | +98.9k | -35.7k | +1467.3k | +363.7k +402.2k +264.6k +98.9k +177.9k |
| LIVE as built | live x6 (81.7k) | x1.60 | +123.3k | -58.4k | +1711.3k | +727.6k +266.0k +209.7k +126.3k +123.3k |
| LIVE x6 | live x6 (81.7k) | x1.00 | +129.1k | -70.9k | +1806.7k | +829.9k +255.9k +145.7k +222.5k +129.1k |

#### Max drawdown inside each period
| set | max DD P0 / P1 / P2 / P3 / P4 (within each period) |
|---|---|
| BEST ALL-NEW (RDO5 tm15 x3; RDO6 wrenko_10 x2; RDO9 renko_10 x3; RDO18 vol_2600 x5; RDO21 time_m_7 x2; RDO25 vsess_30 x3) | 36.4k / 49.6k / 35.9k / 38.5k / 55.5k |
| BEST MIXED (PNF as built RDO4 tm30 x2; RDO5 tm15 x3; RDO18 vol_2600 x5; RDO21 time_m_7 x2) | 45.5k / 37.6k / 36.7k / 53.8k / 56.5k |
| LIVE as built | 31.3k / 40.8k / 40.2k / 42.4k / 48.3k |
| LIVE x6 | 68.6k / 79.6k / 78.3k / 80.2k / 66.7k |
### 4b real-size pool
#### Best lineup per set (rank-1 by the consistency rule), basis: real exact 6-lot runs / 6 x lots (cells without a real run use the 1-lot run)
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| N=3 eq: RDO5 tm15 x6; RDO18 vol_2600 x6; RDO25 vsess_30 x6 [best of 36 passing / 36] | +235.0k | +174.5k | +132.1k | +135.3k | +120.8k | +120.8k | 5 | -38.1k | +890.7k | 82.6k | +35.1k | 10.8 | +36.9k | +128.1k | +221.9k / 48.4k |
| N=3 invdd: RDO4 tm30 x4; RDO5 tm15 x7; RDO25 vsess_30 x7 [best of 36 passing / 36] | +336.8k | +327.9k | +188.9k | +145.9k | +177.2k | +145.9k | 5 | -54.7k | +1386.3k | 81.4k | +43.7k | 17.0 | +49.9k | +161.5k | +330.6k / 48.9k |
| N=4 eq: RDO4 tm30 x5; RDO5 tm15 x5; RDO18 vol_2600 x4; RDO25 vsess_30 x4 [best of 84 passing / 84] | +319.7k | +332.4k | +211.7k | +144.5k | +195.5k | +144.5k | 5 | -56.4k | +1397.1k | 71.2k | +31.8k | 19.6 | +67.0k | +116.4k | +325.0k / 43.2k |
| N=4 invdd: RDO4 tm30 x3; RDO5 tm15 x5; RDO18 vol_2600 x6; RDO25 vsess_30 x4 [best of 84 passing / 84] | +276.9k | +262.8k | +182.1k | +140.1k | +166.3k | +140.1k | 5 | -46.5k | +1171.4k | 67.8k | +30.3k | 17.3 | +58.7k | +108.8k | +276.8k / 35.8k |
| N=5 eq: RDO5 tm15 x4; RDO6 wrenko_10 x4; RDO18 vol_2600 x4; RDO22 vsess_50 x3; RDO25 vsess_30 x3 [best of 126 passing / 126] | +311.4k | +213.5k | +178.2k | +153.9k | +161.8k | +153.9k | 5 | -49.7k | +1130.2k | 84.6k | +36.5k | 13.4 | +69.0k | +69.0k | +309.5k / 74.3k |
| N=5 invdd: RDO4 tm30 x2; RDO5 tm15 x4; RDO6 wrenko_10 x2; RDO18 vol_2600 x6; RDO25 vsess_30 x4 [best of 126 passing / 126] | +288.8k | +242.1k | +172.8k | +149.0k | +150.5k | +149.0k | 5 | -49.9k | +1145.9k | 67.7k | +35.6k | 16.9 | +66.2k | +101.7k | +282.3k / 39.1k |
| N=6 eq: RDO4 tm30 x3; RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO18 vol_2600 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3 [best of 126 passing / 126] | +343.8k | +292.1k | +218.8k | +151.7k | +209.3k | +151.7k | 5 | -55.9k | +1379.4k | 81.2k | +30.3k | 17.0 | +72.2k | +73.4k | +355.9k / 53.1k |
| N=6 invdd: RDO4 tm30 x2; RDO5 tm15 x4; RDO6 wrenko_10 x2; RDO18 vol_2600 x5; RDO22 vsess_50 x2; RDO25 vsess_30 x3 [best of 126 passing / 126] | +301.4k | +251.1k | +193.0k | +146.4k | +179.6k | +146.4k | 5 | -48.3k | +1202.8k | 70.6k | +30.1k | 17.0 | +66.2k | +79.2k | +306.3k / 44.2k |
| LIVE trio as built (AS-NR7+RSI+PNF) | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +77.1k | 5 | -36.5k | +1070.3k | 51.1k | +41.7k | 20.9 | -8.5k | +82.4k | +443.4k / 31.3k |
| LIVE trio per lot x 6 each (18 lots) | +829.9k | +255.9k | +145.7k | +222.5k | +129.1k | +129.1k | 5 | -70.9k | +1806.7k | 81.7k | +63.5k | 22.1 | -13.3k | +176.8k | +831.1k / 68.6k |

#### Runners-up (rank 2 and 3)
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| N=3 eq #2: RDO4 tm30 x6; RDO5 tm15 x6; RDO25 vsess_30 x6 | +363.4k | +383.3k | +220.9k | +148.4k | +208.3k | +148.4k | 5 | -63.0k | +1567.9k | 84.3k | +39.8k | 18.6 | +61.7k | +150.9k | +366.4k / 53.5k |
| N=3 eq #3: RDO4 tm30 x6; RDO5 tm15 x6; RDO18 vol_2600 x6 | +326.8k | +372.4k | +239.5k | +149.4k | +207.3k | +149.4k | 5 | -62.3k | +1485.5k | 92.2k | +29.2k | 16.1 | +96.6k | +76.0k | +336.5k / 64.3k |
| N=3 invdd #2: RDO4 tm30 x4; RDO5 tm15 x6; RDO18 vol_2600 x8 | +284.0k | +302.8k | +209.9k | +145.0k | +178.1k | +145.0k | 5 | -52.5k | +1259.8k | 83.7k | +27.6k | 15.1 | +88.4k | +68.4k | +288.3k / 53.6k |
| N=3 invdd #3: RDO5 tm15 x5; RDO18 vol_2600 x8; RDO25 vsess_30 x5 | +218.8k | +160.2k | +134.6k | +133.4k | +122.7k | +122.7k | 5 | -33.0k | +846.5k | 83.1k | +29.7k | 10.2 | +40.5k | +109.9k | +209.5k / 43.7k |
| N=4 eq #2: RDO5 tm15 x5; RDO18 vol_2600 x5; RDO25 vsess_30 x4; RDO30 tick_300 x4 | +262.1k | +186.0k | +144.0k | +142.0k | +137.2k | +137.2k | 5 | -51.9k | +1043.8k | 74.5k | +41.8k | 14.0 | +18.6k | +112.5k | +222.8k / 67.1k |
| N=4 eq #3: RDO4 tm30 x5; RDO5 tm15 x5; RDO18 vol_2600 x4; RDO22 vsess_50 x4 | +332.8k | +346.8k | +258.3k | +139.7k | +253.5k | +139.7k | 5 | -53.0k | +1483.6k | 82.9k | +17.4k | 17.9 | +78.6k | +46.3k | +363.0k / 61.3k |
| N=4 invdd #2: RDO4 tm30 x3; RDO5 tm15 x6; RDO15 vol_500 x4; RDO25 vsess_30 x5 | +386.7k | +310.7k | +176.5k | +155.5k | +170.6k | +155.5k | 5 | -58.1k | +1374.2k | 78.2k | +32.1k | 17.6 | +46.7k | +134.0k | +391.3k / 53.3k |
| N=4 invdd #3: RDO4 tm30 x3; RDO5 tm15 x5; RDO15 vol_500 x4; RDO18 vol_2600 x6 | +346.1k | +289.1k | +191.4k | +154.2k | +171.8k | +154.2k | 5 | -56.0k | +1275.1k | 83.8k | +19.6k | 15.2 | +73.5k | +65.9k | +359.0k / 51.5k |
| N=5 eq #2: RDO4 tm30 x4; RDO5 tm15 x4; RDO15 vol_500 x4; RDO18 vol_2600 x3; RDO25 vsess_30 x3 | +375.7k | +316.9k | +196.2k | +153.8k | +189.0k | +153.8k | 5 | -59.8k | +1398.7k | 73.8k | +22.0k | 19.0 | +58.0k | +101.4k | +390.7k / 45.6k |
| N=5 eq #3: RDO4 tm30 x4; RDO5 tm15 x4; RDO18 vol_2600 x4; RDO22 vsess_50 x3; RDO25 vsess_30 x3 | +310.2k | +299.5k | +225.0k | +136.3k | +226.8k | +136.3k | 5 | -47.6k | +1346.1k | 74.4k | +20.1k | 18.1 | +57.7k | +79.3k | +332.0k / 43.2k |
| N=5 invdd #2: RDO4 tm30 x2; RDO5 tm15 x4; RDO18 vol_2600 x6; RDO25 vsess_30 x4; RDO30 tick_300 x2 | +270.1k | +229.3k | +169.8k | +140.1k | +161.2k | +140.1k | 5 | -49.9k | +1133.6k | 65.0k | +32.7k | 17.4 | +38.4k | +106.8k | +254.5k / 43.8k |
| N=5 invdd #3: RDO5 tm15 x4; RDO6 wrenko_10 x2; RDO18 vol_2600 x6; RDO22 vsess_50 x2; RDO25 vsess_30 x4 | +264.7k | +183.3k | +160.4k | +141.9k | +150.6k | +141.9k | 5 | -41.4k | +990.8k | 80.4k | +30.3k | 12.3 | +52.1k | +84.1k | +263.1k / 51.6k |
| N=6 eq #2: RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO18 vol_2600 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3; RDO30 tick_300 x3 | +316.6k | +208.4k | +179.2k | +151.5k | +176.6k | +151.5k | 5 | -55.9k | +1199.1k | 86.0k | +38.3k | 13.9 | +39.0k | +73.3k | +297.4k / 83.0k |
| N=6 eq #3: RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO15 vol_500 x3; RDO18 vol_2600 x3; RDO21 time_m_7 x3; RDO25 vsess_30 x3 | +358.6k | +238.0k | +162.6k | +142.4k | +141.5k | +141.5k | 5 | -57.5k | +1172.9k | 70.9k | +34.9k | 16.5 | +54.0k | +105.9k | +358.0k / 54.9k |
| N=6 invdd #2: RDO5 tm15 x4; RDO6 wrenko_10 x2; RDO18 vol_2600 x5; RDO22 vsess_50 x2; RDO25 vsess_30 x3; RDO30 tick_300 x2 | +283.3k | +195.3k | +166.6k | +146.3k | +157.8k | +146.3k | 5 | -48.3k | +1082.6k | 75.0k | +35.5k | 14.4 | +44.1k | +79.1k | +267.2k / 63.0k |
| N=6 invdd #3: RDO4 tm30 x2; RDO5 tm15 x3; RDO6 wrenko_10 x2; RDO15 vol_500 x3; RDO18 vol_2600 x5; RDO25 vsess_30 x3 | +342.7k | +253.0k | +172.9k | +157.2k | +157.0k | +157.0k | 5 | -55.8k | +1220.7k | 74.0k | +27.4k | 16.5 | +63.4k | +88.8k | +346.6k / 44.7k |

#### MIXED lineups keeping AS-PNF (12 lots of knock-out cells replace AS-NR7 and AS-RSI), basis: real exact 6-lot runs / 6 x lots (cells without a real run use the 1-lot run)
| lineup (lots) | P0 | P1 | P2 | P3 | P4 | worst period | periods + | worst week | ALL net | ALL max DD | Q Aug-Oct 23 | R/DD | Q Jan-Mar 25 | L3M net | L6M net / DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MIXED PNF as built + N=2 eq 12 lots: RDO4 tm30 x6; RDO5 tm15 x6 [9 pass] | +409.2k | +500.5k | +281.6k | +112.7k | +197.3k | +112.7k | 5 | -50.3k | +1745.5k | 87.2k | +47.2k | 20.0 | +59.9k | +102.8k | +401.2k / 64.8k |
| MIXED PNF as built + N=2 invdd 12 lots: RDO4 tm30 x4; RDO5 tm15 x8 [9 pass] | +386.6k | +455.8k | +253.3k | +112.5k | +163.9k | +112.5k | 5 | -43.4k | +1580.7k | 93.6k | +53.0k | 16.9 | +56.2k | +106.7k | +367.8k / 53.9k |
| MIXED PNF as built + N=3 eq 12 lots: RDO4 tm30 x4; RDO5 tm15 x4; RDO18 vol_2600 x4 [36 pass] | +346.2k | +406.0k | +250.7k | +104.2k | +172.3k | +104.2k | 5 | -37.4k | +1459.0k | 78.8k | +38.3k | 18.5 | +47.1k | +83.8k | +338.3k / 52.8k |
| MIXED PNF as built + N=3 invdd 12 lots: RDO5 tm15 x4; RDO6 wrenko_10 x2; RDO18 vol_2600 x6 [36 pass] | +303.9k | +293.4k | +197.7k | +108.6k | +110.6k | +108.6k | 5 | -35.8k | +1125.2k | 80.8k | +44.9k | 13.9 | +44.5k | +71.0k | +278.9k / 53.1k |
| MIXED PNF as built + N=4 eq 12 lots: RDO4 tm30 x3; RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO18 vol_2600 x3 [84 pass] | +379.7k | +398.6k | +244.5k | +119.6k | +154.8k | +119.6k | 5 | -45.7k | +1492.3k | 75.2k | +48.5k | 19.8 | +61.6k | +77.9k | +362.2k / 61.8k |
| MIXED PNF as built + N=4 invdd 12 lots: RDO4 tm30 x2; RDO5 tm15 x3; RDO6 wrenko_10 x2; RDO18 vol_2600 x5 [84 pass] | +336.6k | +350.5k | +226.6k | +110.9k | +141.9k | +110.9k | 5 | -36.7k | +1320.5k | 76.2k | +42.8k | 17.3 | +50.5k | +72.9k | +319.7k / 52.6k |
| MIXED PNF per lot x6 + N=2 eq 12 lots: RDO4 tm30 x6; RDO5 tm15 x6 [9 pass] | +515.5k | +602.5k | +283.2k | +188.8k | +186.8k | +186.8k | 5 | -49.2k | +2028.2k | 102.4k | +52.7k | 19.8 | +68.3k | +122.1k | +504.9k / 68.0k |
| MIXED PNF per lot x6 + N=2 invdd 12 lots: RDO4 tm30 x4; RDO5 tm15 x8 [9 pass] | +492.9k | +557.9k | +254.9k | +188.6k | +153.4k | +153.4k | 5 | -53.1k | +1863.4k | 114.0k | +58.5k | 16.3 | +64.5k | +125.9k | +471.5k / 59.5k |
| MIXED PNF per lot x6 + N=3 eq 12 lots: RDO4 tm30 x4; RDO5 tm15 x4; RDO18 vol_2600 x4 [36 pass] | +452.5k | +508.0k | +252.3k | +180.3k | +161.8k | +161.8k | 5 | -41.4k | +1741.6k | 96.9k | +43.8k | 18.0 | +55.5k | +103.0k | +442.0k / 57.1k |
| MIXED PNF per lot x6 + N=3 invdd 12 lots: RDO4 tm30 x3; RDO5 tm15 x6; RDO21 time_m_7 x3 [36 pass] | +488.3k | +539.4k | +255.0k | +165.3k | +158.4k | +158.4k | 5 | -56.1k | +1808.8k | 93.2k | +54.6k | 19.4 | +47.7k | +134.2k | +473.8k / 57.4k |
| MIXED PNF per lot x6 + N=4 eq 12 lots: RDO4 tm30 x3; RDO5 tm15 x3; RDO18 vol_2600 x3; RDO21 time_m_7 x3 [84 pass] | +457.9k | +502.1k | +253.0k | +159.0k | +164.7k | +159.0k | 5 | -47.3k | +1717.5k | 84.9k | +43.6k | 20.2 | +40.9k | +117.0k | +451.7k / 58.4k |
| MIXED PNF per lot x6 + N=4 invdd 12 lots: RDO4 tm30 x3; RDO5 tm15 x4; RDO21 time_m_7 x3; RDO30 tick_300 x2 [84 pass] | +492.8k | +528.3k | +256.9k | +165.3k | +169.9k | +165.3k | 5 | -54.4k | +1853.4k | 89.2k | +54.2k | 20.8 | +29.3k | +130.2k | +468.2k / 65.5k |
| LIVE trio as built | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +77.1k | 5 | -36.5k | +1070.3k | 51.1k | +41.7k | 20.9 | -8.5k | +82.4k | +443.4k / 31.3k |
| LIVE trio per lot x6 | +829.9k | +255.9k | +145.7k | +222.5k | +129.1k | +129.1k | 5 | -70.9k | +1806.7k | 81.7k | +63.5k | 22.1 | -13.3k | +176.8k | +831.1k / 68.6k |

#### Equal-DD comparison (every row scaled linearly so ALL-window max DD equals the reference; basis: real exact 6-lot runs / 6 x lots (cells without a real run use the 1-lot run))
| set | scaled to max DD of | scale | worst period | worst week | ALL net | P0..P4 |
|---|---|---|---|---|---|---|
| BEST ALL-NEW (RDO4 tm30 x2; RDO5 tm15 x4; RDO6 wrenko_10 x2; RDO18 vol_2600 x6; RDO25 vsess_30 x4) | live as built (51.1k) | x0.75 | +112.5k | -37.7k | +864.9k | +218.0k +182.7k +130.5k +112.5k +113.6k |
| BEST MIXED (PNF as built RDO4 tm30 x3; RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO18 vol_2600 x3) | live as built (51.1k) | x0.68 | +81.3k | -31.1k | +1014.4k | +258.1k +271.0k +166.2k +81.3k +105.2k |
| LIVE as built | live as built (51.1k) | x1.00 | +77.1k | -36.5k | +1070.3k | +455.0k +166.4k +131.1k +79.0k +77.1k |
| LIVE x6 | live as built (51.1k) | x0.63 | +80.8k | -44.3k | +1129.9k | +519.0k +160.0k +91.1k +139.1k +80.8k |
| BEST ALL-NEW (RDO4 tm30 x2; RDO5 tm15 x4; RDO6 wrenko_10 x2; RDO18 vol_2600 x6; RDO25 vsess_30 x4) | live x6 (81.7k) | x1.21 | +179.8k | -60.2k | +1383.0k | +348.5k +292.2k +208.6k +179.8k +181.6k |
| BEST MIXED (PNF as built RDO4 tm30 x3; RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO18 vol_2600 x3) | live x6 (81.7k) | x1.09 | +130.0k | -49.7k | +1622.0k | +412.7k +433.2k +265.8k +130.0k +168.2k |
| LIVE as built | live x6 (81.7k) | x1.60 | +123.3k | -58.4k | +1711.3k | +727.6k +266.0k +209.7k +126.3k +123.3k |
| LIVE x6 | live x6 (81.7k) | x1.00 | +129.1k | -70.9k | +1806.7k | +829.9k +255.9k +145.7k +222.5k +129.1k |

#### Max drawdown inside each period
| set | max DD P0 / P1 / P2 / P3 / P4 (within each period) |
|---|---|
| BEST ALL-NEW (RDO4 tm30 x2; RDO5 tm15 x4; RDO6 wrenko_10 x2; RDO18 vol_2600 x6; RDO25 vsess_30 x4) | 39.1k / 66.0k / 41.0k / 46.7k / 67.7k |
| BEST MIXED (PNF as built RDO4 tm30 x3; RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO18 vol_2600 x3) | 61.8k / 67.3k / 45.0k / 54.1k / 66.5k |
| LIVE as built | 31.3k / 40.8k / 40.2k / 42.4k / 48.3k |
| LIVE x6 | 68.6k / 79.6k / 78.3k / 80.2k / 66.7k |

## 5. Controls and walk-forward (1-lot scaled)
#### Controls on the in-sample pick (basis: 1lot; null on tape 1-lot units)
| N | weights | picked lineup (lots; in-sample, P0..P4) | pick: worst period / worst week / max DD | RANDOM pool lineups (1000, same N, >=1 fade cell, same weights): median worst period / max DD; share with worst period >= pick; share with max DD <= pick | RANDOM from all 30 RDO cells: median worst period; share >= pick; share passing 5 periods | SHIFTED-NULL (tape, 21 shifts; same rule on the 14 pool cells day-shifted): real tape best worst period | null median best worst period / max DD | null shifts with any 5-period-positive lineup | null share >= real worst period |
|---|---|---|---|---|---|---|---|---|---|
| 3 | eq | RDO5 tm15 x6; RDO18 vol_2600 x6; RDO25 vsess_30 x6 | +156.5k / -39.3k / 83.8k | +123.6k / 108.5k; 26%; 15% | +42.1k; 4%; 75% | +168.8k | +10.7k / 112.7k | 86% | 0% |
| 3 | invdd | RDO5 tm15 x5; RDO18 vol_2600 x8; RDO25 vsess_30 x5 | +151.6k / -34.2k / 86.4k | +100.5k / 97.7k; 22%; 24% | +53.0k; 9%; 83% | +151.1k | +20.0k / 112.0k | 95% | 0% |
| 4 | eq | RDO5 tm15 x5; RDO9 renko_10 x5; RDO18 vol_2600 x4; RDO25 vsess_30 x4 | +131.2k / -25.1k / 75.7k | +117.2k / 95.1k; 36%; 14% | +45.2k; 8%; 75% | +182.6k | +22.6k / 107.0k | 100% | 0% |
| 4 | invdd | RDO5 tm15 x4; RDO9 renko_10 x4; RDO18 vol_2600 x6; RDO21 time_m_7 x4 | +120.2k / -26.2k / 71.2k | +116.7k / 90.3k; 46%; 9% | +53.6k; 13%; 83% | +152.0k | +22.8k / 92.4k | 95% | 0% |
| 5 | eq | RDO5 tm15 x4; RDO6 wrenko_10 x4; RDO9 renko_10 x4; RDO21 time_m_7 x3; RDO22 vsess_50 x3 | +177.5k / -42.7k / 73.0k | +123.2k / 92.4k; 8%; 11% | +44.3k; 0%; 76% | +184.3k | +40.1k / 107.0k | 90% | 0% |
| 5 | invdd | RDO5 tm15 x4; RDO9 renko_10 x3; RDO18 vol_2600 x5; RDO21 time_m_7 x3; RDO25 vsess_30 x3 | +133.2k / -28.7k / 70.3k | +118.4k / 82.7k; 38%; 18% | +58.9k; 6%; 88% | +139.8k | +34.1k / 85.5k | 95% | 0% |
| 6 | eq | RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO12 dlt_100 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3 | +157.4k / -34.2k / 70.2k | +127.2k / 87.7k; 19%; 11% | +35.9k; 0%; 75% | +179.8k | +34.2k / 95.1k | 95% | 0% |
| 6 | invdd | RDO5 tm15 x3; RDO6 wrenko_10 x2; RDO9 renko_10 x3; RDO12 dlt_100 x3; RDO18 vol_2600 x4; RDO25 vsess_30 x3 | +138.9k / -29.7k / 62.5k | +125.2k / 79.1k; 33%; 6% | +53.3k; 2%; 89% | +159.0k | +35.7k / 87.2k | 100% | 0% |

#### Walk-forward by half-year (consistency pick on the 4 six-month blocks before the cut; traded OUT OF SAMPLE next 6 months; pool = the 14 exact-positive cells, itself chosen with data to 2026-10, so only the lineup choice is out of sample; basis 1lot)
| N | weights | cut (pick on data to) | lineup picked (lots) | filter | OOS next 6 months net / max DD / worst wk | live as built same window | live per lot x6 | random pool lineups median net / DD / worst wk (400) | share random with DD <= pick; with return/DD >= pick |
|---|---|---|---|---|---|---|---|---|---|
| 3 | eq | 2025-05-13 | RDO4 tm30 x6; RDO5 tm15 x6; RDO25 vsess_30 x6 | filter (44) | +230.5k / 87.4k / -45.9k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | +201.7k / 59.2k / -34.6k | 83%; 72% |
| 3 | eq | 2025-11-13 | RDO5 tm15 x6; RDO6 wrenko_10 x6; RDO9 renko_10 x6 | filter (144) | +266.3k / 81.5k / -61.4k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | +296.8k / 75.2k / -41.6k | 59%; 68% |
| 3 | eq | 2026-05-13 | RDO5 tm15 x6; RDO18 vol_2600 x6; RDO21 time_m_7 x6 | filter (144) | +305.1k / 87.4k / -39.6k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | +414.3k / 68.4k / -35.5k | 80%; 99% |
| 3 | invdd | 2025-05-13 | RDO4 tm30 x3; RDO17 dol_350 x11; RDO30 tick_300 x4 | filter (32) | +201.4k / 113.0k / -36.1k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | +177.2k / 54.8k / -30.7k | 100%; 95% |
| 3 | invdd | 2025-11-13 | RDO5 tm15 x6; RDO6 wrenko_10 x6; RDO9 renko_10 x6 | filter (144) | +266.3k / 81.5k / -61.4k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | +273.1k / 65.1k / -36.4k | 75%; 67% |
| 3 | invdd | 2026-05-13 | RDO5 tm15 x5; RDO18 vol_2600 x7; RDO21 time_m_7 x6 | filter (144) | +304.3k / 91.1k / -37.8k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | +381.6k / 62.3k / -31.5k | 89%; 97% |
| 4 | eq | 2025-05-13 | RDO5 tm15 x5; RDO9 renko_10 x5; RDO25 vsess_30 x4; RDO30 tick_300 x4 | filter (162) | +173.3k / 88.0k / -32.8k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | +205.9k / 61.2k / -32.7k | 81%; 94% |
| 4 | eq | 2025-11-13 | RDO5 tm15 x5; RDO6 wrenko_10 x5; RDO12 dlt_100 x4; RDO18 vol_2600 x4 | filter (506) | +344.2k / 69.2k / -53.0k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | +317.7k / 74.0k / -43.3k | 42%; 29% |
| 4 | eq | 2026-05-13 | RDO5 tm15 x5; RDO9 renko_10 x5; RDO18 vol_2600 x4; RDO25 vsess_30 x4 | filter (506) | +291.5k / 37.7k / -10.8k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | +419.1k / 64.2k / -33.8k | 2%; 24% |
| 4 | invdd | 2025-05-13 | RDO5 tm15 x5; RDO9 renko_10 x5; RDO25 vsess_30 x5; RDO30 tick_300 x3 | filter (111) | +167.9k / 78.1k / -28.6k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | +185.2k / 49.1k / -28.7k | 90%; 94% |
| 4 | invdd | 2025-11-13 | RDO4 tm30 x3; RDO5 tm15 x4; RDO18 vol_2600 x7; RDO25 vsess_30 x4 | filter (506) | +313.7k / 58.9k / -38.3k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | +298.5k / 57.9k / -33.0k | 53%; 43% |
| 4 | invdd | 2026-05-13 | RDO5 tm15 x4; RDO9 renko_10 x3; RDO18 vol_2600 x6; RDO21 time_m_7 x5 | filter (506) | +303.1k / 74.9k / -24.0k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | +391.5k / 61.8k / -31.2k | 78%; 97% |
| 5 | eq | 2025-05-13 | RDO4 tm30 x4; RDO9 renko_10 x4; RDO17 dol_350 x4; RDO25 vsess_30 x3; RDO30 tick_300 x3 | filter (361) | +200.8k / 105.9k / -33.7k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | +200.7k / 54.6k / -30.1k | 98%; 96% |
| 5 | eq | 2025-11-13 | RDO4 tm30 x4; RDO5 tm15 x4; RDO6 wrenko_10 x4; RDO9 renko_10 x3; RDO18 vol_2600 x3 | filter (1210) | +365.1k / 81.8k / -67.7k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | +316.7k / 72.9k / -42.8k | 67%; 52% |
| 5 | eq | 2026-05-13 | RDO5 tm15 x4; RDO6 wrenko_10 x4; RDO9 renko_10 x4; RDO21 time_m_7 x3; RDO22 vsess_50 x3 | filter (1210) | +405.0k / 64.5k / -41.7k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | +430.1k / 60.8k / -32.8k | 62%; 75% |
| 5 | invdd | 2025-05-13 | RDO4 tm30 x2; RDO5 tm15 x4; RDO9 renko_10 x4; RDO21 time_m_7 x6; RDO30 tick_300 x2 | filter (242) | +253.1k / 37.0k / -33.8k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | +192.3k / 44.6k / -28.0k | 29%; 7% |
| 5 | invdd | 2025-11-13 | RDO2 tm240 x2; RDO4 tm30 x3; RDO5 tm15 x5; RDO6 wrenko_10 x4; RDO9 renko_10 x4 | filter (1210) | +359.9k / 86.1k / -65.5k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | +296.6k / 55.5k / -32.8k | 89%; 78% |
| 5 | invdd | 2026-05-13 | RDO5 tm15 x4; RDO6 wrenko_10 x3; RDO9 renko_10 x4; RDO12 dlt_100 x4; RDO22 vsess_50 x3 | filter (1210) | +345.2k / 61.5k / -37.9k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | +399.0k / 53.5k / -27.8k | 69%; 88% |

#### Walk-forward summary (out of sample, 18 months, three blocks)
| N | weights | OOS blocks net (3 blocks) | OOS blocks positive | stitched 18-month net | worst block max DD | worst block worst week | live as built stitched net / worst DD / worst wk | live x6 stitched | blocks with DD below live as built | blocks with DD below live x6 | blocks net above live as built |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 3 | eq | +230.5k +266.3k +305.1k | 3/3 | +802.0k | 87.4k | -61.4k | +752.5k / 40.8k / -33.5k | +1231.5k / 79.6k / -70.9k | 0/3 | 0/3 | 2/3 |
| 3 | invdd | +201.4k +266.3k +304.3k | 3/3 | +771.9k | 113.0k | -61.4k | +752.5k / 40.8k / -33.5k | +1231.5k / 79.6k / -70.9k | 0/3 | 0/3 | 2/3 |
| 4 | eq | +173.3k +344.2k +291.5k | 3/3 | +809.0k | 88.0k | -53.0k | +752.5k / 40.8k / -33.5k | +1231.5k / 79.6k / -70.9k | 0/3 | 2/3 | 2/3 |
| 4 | invdd | +167.9k +313.7k +303.1k | 3/3 | +784.8k | 78.1k | -38.3k | +752.5k / 40.8k / -33.5k | +1231.5k / 79.6k / -70.9k | 0/3 | 2/3 | 2/3 |
| 5 | eq | +200.8k +365.1k +405.0k | 3/3 | +970.9k | 105.9k | -67.7k | +752.5k / 40.8k / -33.5k | +1231.5k / 79.6k / -70.9k | 0/3 | 1/3 | 2/3 |
| 5 | invdd | +253.1k +359.9k +345.2k | 3/3 | +958.2k | 86.1k | -65.5k | +752.5k / 40.8k / -33.5k | +1231.5k / 79.6k / -70.9k | 1/3 | 2/3 | 2/3 |

## 6. Caveats
* In-sample: the pool (positive in all five periods) and the lineup are chosen on the same data; the controls show the pick beats random pool lineups on worst period only modestly (54-92%) and on max DD (76-94%); the day-shift null never reaches the real worst period (tape). The null shifts keep the cells chosen on real data, so the null is not a re-selection null.
* Walk-forward: the pool was fixed with all data; only the lineup choice is out of sample.
* Live trio rows are not size-checked on real 6-lot; 'per lot x6' is linear.
* Brackets: each cell keeps its exact-run bracket (HF_RDO30_SETS.csv); no bracket fit done. Frozen file: autopilot/session_proc/Asia_LINEUP_FROZEN.json (books = 1-lot-scaled best all-new; alt_mixed; real_size_check).
* Packs: KO_PACK_4..7, 9..11 existed (RDO4, 21, 2, 5, 15, 6, 18); new KO_PACK_12 (RDO25), 13 (RDO12), 14 (RDO9). RDO22 (vsess_50, levels vwap reject) is in the frozen 1-lot-scaled lineup and has NO pack yet (not built); the real-size alternative (RDO4, 5, 6, 18, 25) has packs for every cell.
* Code: code/ex_lineup2/ (cap.py, lu2.py, main.py, ctl.py, wf.py, rep.py, nul.py, pack generators), code/ex_lineup/build_lots6.py, build_lots6b.py.
