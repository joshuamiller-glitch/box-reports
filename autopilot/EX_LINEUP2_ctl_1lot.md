#### Controls on the in-sample pick (basis: 1lot; null on tape 1-lot units)
| N | weights | picked lineup (lots; in-sample, P0..P4) | pick: worst period / worst week / max DD | RANDOM pool lineups (1000, same N, >=1 fade cell, same weights): median worst period / max DD; share with worst period >= pick; share with max DD <= pick | RANDOM from all 30 RDO cells: median worst period; share >= pick; share passing 5 periods | SHIFTED-NULL (tape, 21 shifts; same rule on the 14 pool cells day-shifted): real tape best worst period | null median best worst period / max DD | null shifts with any 5-period-positive lineup | null share >= real worst period |
|---|---|---|---|---|---|---|---|---|---|
| 3 | eq | RDO5 tm15 x6; RDO18 vol_2600 x6; RDO25 vsess_30 x6 | +156.5k / -39.3k / 83.8k | +123.6k / 108.5k; 26%; 15% | +42.1k; 4%; 75% | +168.8k | +10.7k / 112.7k | 86% | 0% |
| 3 | invdd | RDO5 tm15 x5; RDO18 vol_2600 x8; RDO25 vsess_30 x5 | +151.7k / -34.1k / 86.4k | +99.2k / 95.6k; 22%; 25% | +53.9k; 10%; 83% | +131.5k | +18.6k / 95.9k | 95% | 0% |
| 4 | eq | RDO5 tm15 x4; RDO12 dlt_100 x4; RDO18 vol_2600 x4; RDO25 vsess_30 x4 | +135.0k / -28.9k / 73.9k | +116.9k / 96.8k; 34%; 13% | +42.6k; 6%; 74% | +154.3k | +37.7k / 111.0k | 100% | 0% |
| 4 | invdd | RDO5 tm15 x3; RDO12 dlt_100 x4; RDO18 vol_2600 x6; RDO25 vsess_30 x3 | +129.3k / -28.7k / 74.1k | +118.0k / 90.1k; 39%; 15% | +55.9k; 10%; 84% | +150.9k | +28.0k / 93.3k | 95% | 0% |
| 5 | eq | RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO21 time_m_7 x3; RDO22 vsess_50 x3 | +173.3k / -43.2k / 75.0k | +123.8k / 92.3k; 10%; 15% | +40.3k; 0%; 74% | +187.1k | +43.6k / 100.5k | 95% | 0% |
| 5 | invdd | RDO5 tm15 x3; RDO12 dlt_100 x4; RDO18 vol_2600 x5; RDO25 vsess_30 x3; RDO30 tick_300 x1 | +138.0k / -29.4k / 72.1k | +119.1k / 82.9k; 33%; 22% | +59.2k; 6%; 89% | +144.4k | +33.0k / 89.6k | 95% | 0% |
| 6 | eq | RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO12 dlt_100 x3; RDO22 vsess_50 x3; RDO25 vsess_30 x3 | +157.4k / -34.2k / 70.2k | +127.2k / 87.7k; 19%; 11% | +35.9k; 0%; 75% | +179.8k | +34.2k / 95.1k | 95% | 0% |
| 6 | invdd | RDO5 tm15 x2; RDO6 wrenko_10 x2; RDO9 renko_10 x2; RDO12 dlt_100 x3; RDO18 vol_2600 x4; RDO25 vsess_30 x2 | +140.7k / -31.7k / 63.0k | +124.8k / 78.6k; 29%; 7% | +51.5k; 2%; 89% | +151.2k | +36.0k / 91.5k | 95% | 0% |

#### Walk-forward by half-year (consistency pick on the 4 six-month blocks before the cut; traded OUT OF SAMPLE next 6 months; pool = the 14 exact-positive cells, itself chosen with data to 2026-10, so only the lineup choice is out of sample; basis 1lot)
| N | weights | cut (pick on data to) | lineup picked (lots) | filter | OOS next 6 months net / max DD / worst wk | live as built same window | live per lot x6 | random pool lineups median net / DD / worst wk (400) | share random with DD <= pick; with return/DD >= pick |
|---|---|---|---|---|---|---|---|---|---|
| 3 | eq | 2025-05-13 | RDO4 tm30 x6; RDO5 tm15 x6; RDO25 vsess_30 x6 | filter (44) | +230.5k / 87.4k / -45.9k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | +201.7k / 59.2k / -34.6k | 83%; 72% |
| 3 | eq | 2025-11-13 | RDO5 tm15 x6; RDO6 wrenko_10 x6; RDO9 renko_10 x6 | filter (144) | +266.3k / 81.5k / -61.4k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | +296.8k / 75.2k / -41.6k | 59%; 68% |
| 3 | eq | 2026-05-13 | RDO5 tm15 x6; RDO18 vol_2600 x6; RDO21 time_m_7 x6 | filter (144) | +305.1k / 87.4k / -39.6k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | +414.3k / 68.4k / -35.5k | 80%; 99% |
| 3 | invdd | 2025-05-13 | RDO4 tm30 x3; RDO17 dol_350 x10; RDO30 tick_300 x3 | filter (32) | +205.1k / 111.4k / -36.2k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | +176.8k / 54.0k / -31.1k | 100%; 95% |
| 3 | invdd | 2025-11-13 | RDO5 tm15 x6; RDO6 wrenko_10 x5; RDO9 renko_10 x6 | filter (144) | +265.1k / 79.9k / -60.3k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | +278.0k / 66.3k / -37.3k | 74%; 65% |
| 3 | invdd | 2026-05-13 | RDO5 tm15 x4; RDO18 vol_2600 x7; RDO21 time_m_7 x6 | filter (144) | +308.0k / 95.1k / -36.8k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | +373.2k / 62.3k / -31.2k | 91%; 97% |
| 4 | eq | 2025-05-13 | RDO4 tm30 x4; RDO9 renko_10 x4; RDO17 dol_350 x4; RDO30 tick_300 x4 | filter (163) | +213.4k / 121.9k / -39.8k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | +206.1k / 60.2k / -32.8k | 98%; 96% |
| 4 | eq | 2025-11-13 | RDO4 tm30 x4; RDO5 tm15 x4; RDO6 wrenko_10 x4; RDO18 vol_2600 x4 | filter (506) | +408.1k / 89.5k / -76.5k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | +312.0k / 73.9k / -41.9k | 74%; 39% |
| 4 | eq | 2026-05-13 | RDO5 tm15 x4; RDO12 dlt_100 x4; RDO18 vol_2600 x4; RDO25 vsess_30 x4 | filter (506) | +274.7k / 26.8k / -15.8k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | +416.9k / 64.7k / -33.5k | 0%; 4% |
| 4 | invdd | 2025-05-13 | RDO5 tm15 x4; RDO9 renko_10 x4; RDO25 vsess_30 x5; RDO30 tick_300 x2 | filter (115) | +166.7k / 81.2k / -29.5k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | +184.8k / 49.3k / -28.6k | 92%; 96% |
| 4 | invdd | 2025-11-13 | RDO4 tm30 x2; RDO5 tm15 x5; RDO6 wrenko_10 x4; RDO9 renko_10 x5 | filter (506) | +333.0k / 85.3k / -69.0k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | +300.5k / 57.6k / -32.3k | 88%; 80% |
| 4 | invdd | 2026-05-13 | RDO5 tm15 x3; RDO12 dlt_100 x4; RDO18 vol_2600 x6; RDO25 vsess_30 x3 | filter (506) | +266.6k / 31.3k / -17.0k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | +392.8k / 61.4k / -31.3k | 4%; 20% |
| 5 | eq | 2025-05-13 | RDO4 tm30 x3; RDO9 renko_10 x3; RDO17 dol_350 x3; RDO21 time_m_7 x3; RDO30 tick_300 x3 | filter (395) | +241.8k / 68.9k / -26.5k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | +202.5k / 55.7k / -29.9k | 66%; 53% |
| 5 | eq | 2025-11-13 | RDO4 tm30 x3; RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO18 vol_2600 x3 | filter (1210) | +345.2k / 75.3k / -61.3k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | +311.2k / 72.3k / -43.6k | 53%; 45% |
| 5 | eq | 2026-05-13 | RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO21 time_m_7 x3; RDO22 vsess_50 x3 | filter (1210) | +407.1k / 66.5k / -43.2k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | +427.4k / 60.3k / -32.8k | 68%; 76% |
| 5 | invdd | 2025-05-13 | RDO4 tm30 x2; RDO5 tm15 x4; RDO9 renko_10 x3; RDO21 time_m_7 x5; RDO30 tick_300 x2 | filter (246) | +252.4k / 39.3k / -32.4k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | +193.3k / 43.4k / -27.9k | 34%; 11% |
| 5 | invdd | 2025-11-13 | RDO2 tm240 x2; RDO4 tm30 x2; RDO5 tm15 x4; RDO6 wrenko_10 x4; RDO9 renko_10 x4 | filter (1210) | +346.4k / 86.6k / -63.9k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | +295.2k / 55.5k / -32.3k | 89%; 79% |
| 5 | invdd | 2026-05-13 | RDO5 tm15 x3; RDO6 wrenko_10 x3; RDO9 renko_10 x3; RDO18 vol_2600 x5; RDO25 vsess_30 x3 | filter (1210) | +343.8k / 28.9k / -14.1k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | +397.3k / 53.1k / -27.9k | 4%; 5% |

#### Walk-forward summary (out of sample, 18 months, three blocks)
| N | weights | OOS blocks net (3 blocks) | OOS blocks positive | stitched 18-month net | worst block max DD | worst block worst week | live as built stitched net / worst DD / worst wk | live x6 stitched | blocks with DD below live as built | blocks with DD below live x6 | blocks net above live as built |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 3 | eq | +230.5k +266.3k +305.1k | 3/3 | +802.0k | 87.4k | -61.4k | +752.5k / 40.8k / -33.5k | +1231.5k / 79.6k / -70.9k | 0/3 | 0/3 | 2/3 |
| 3 | invdd | +205.1k +265.1k +308.0k | 3/3 | +778.2k | 111.4k | -60.3k | +752.5k / 40.8k / -33.5k | +1231.5k / 79.6k / -70.9k | 0/3 | 0/3 | 2/3 |
| 4 | eq | +213.4k +408.1k +274.7k | 3/3 | +896.1k | 121.9k | -76.5k | +752.5k / 40.8k / -33.5k | +1231.5k / 79.6k / -70.9k | 1/3 | 1/3 | 2/3 |
| 4 | invdd | +166.7k +333.0k +266.6k | 3/3 | +766.3k | 85.3k | -69.0k | +752.5k / 40.8k / -33.5k | +1231.5k / 79.6k / -70.9k | 0/3 | 1/3 | 2/3 |
| 5 | eq | +241.8k +345.2k +407.1k | 3/3 | +994.1k | 75.3k | -61.3k | +752.5k / 40.8k / -33.5k | +1231.5k / 79.6k / -70.9k | 0/3 | 3/3 | 2/3 |
| 5 | invdd | +252.4k +346.4k +343.8k | 3/3 | +942.6k | 86.6k | -63.9k | +752.5k / 40.8k / -33.5k | +1231.5k / 79.6k / -70.9k | 2/3 | 2/3 | 2/3 |
