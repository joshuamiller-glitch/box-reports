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
