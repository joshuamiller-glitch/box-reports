# IR_NY09_SEED_TABLE (W-PLAN-AS, orders 0550Z and 0605Z, 29 Nov 2026; research only)

**LABEL: engine = `th_bars/b2_lib.py` + `b2_kern.k_comp` (the bar builder that made `med_dltor_B200`); print source per day is in the table: <= 11 Nov = library book tables (contract-level trade records, act T, aggressor side B +1 / A -1 / N 0); 12-13 Nov = library trades store (same kind of record); 16-27 Nov = raw mbp-10 extra windows (`raw/NQ_mbp10_extra`, action T records, aggressor side from the record, prices x4 = ticks) because the MBO trades tape ends 13 Nov. RUN-MERGING on every source: consecutive records with the same price AND the same side AND the same instrument form one print (size summed, first timestamp kept, no time condition), applied inside each session segment (09:30:00-12:00:00 ET for NY AM) before counting.**
**DATA GAPS, plainly:** (1) **Wed 25 Nov NY AM is INCOMPLETE in the source: the raw window `NQ_mbp10_20261125T13_20261125T17` ends at 14:40:27 UTC = 09:40:27 ET (the file is truncated; no other source holds NQ trades for that day: ext_20261128 has no NQ, the MBO tape ends 13 Nov), so the NY AM session of 25 Nov has prints only from 09:30:00 to 09:40:27 (37,993 merged prints, 138 range bars at R 62) and nothing from 09:40:27 to 12:00:00 ET.** My library behaviour keeps any session with enough prints, so the line below is the PARTIAL day as the library would see it; a separate line treatment (exclude it) is given for Monday's pick. (2) **Thu 26 Nov (Thanksgiving) NY AM is thin but complete: 14,352 merged prints 09:30:00-11:59:59 (CME early halt 12:15 ET), kept.** (3) Fri 27 Nov NY AM is complete (194,953 prints; the 13:00 ET early close only shortens NY PM, which is not in the NY AM count). (4) All other days 23 Oct - 24 Nov have prints from 09:30:00 to 11:59:59.

## 1. SEED TABLE: last 25 NY AM sessions up to and including Fri 27 Nov 2026
Format per line: `yyyymmdd, nR(1), nR(2), nR(3), nR(4), nR(5), nR(6), nR(8), nR(10), nR(12), nR(15), nR(18), nR(22), nR(27), nR(34), nR(41), nR(51), nR(62), nR(77), nR(94), nR(116), nR(142), nR(175), nR(215), nR(265), nR(325), nR(400)` (26 range counts in RG order) then `nD(5), nD(6), nD(8), nD(11), nD(14), nD(18), nD(23), nD(30), nD(38), nD(49), nD(64), nD(82), nD(106), nD(137), nD(176), nD(227), nD(293), nD(378), nD(487), nD(628), nD(810), nD(1045), nD(1348), nD(1738), nD(2242), nD(2892), nD(3729), nD(4810), nD(6203), nD(8000)` (30 delta counts in DG order) = 56 counts + the date = 57 comma-separated integers, then `;prints` = the merged print count of the session. (The relay wrote 26 + 30 = 56 counts per day plus the date: 57 integers.) RG = [1, 2, 3, 4, 5, 6, 8, 10, 12, 15, 18, 22, 27, 34, 41, 51, 62, 77, 94, 116, 142, 175, 215, 265, 325, 400]; DG = [5, 6, 8, 11, 14, 18, 23, 30, 38, 49, 64, 82, 106, 137, 176, 227, 293, 378, 487, 628, 810, 1045, 1348, 1738, 2242, 2892, 3729, 4810, 6203, 8000].

```

20261026,77238,56758,42462,32407,25270,20076,13609,9758,7321,5071,3677,2571,1764,1148,809,531,369,241,164,111,72,43,35,21,13,10,20032,15300,10112,6292,4332,2958,2057,1368,978,645,440,282,186,133,84,54,33,21,11,9,3,3,3,0,0,0,0,0,0,0;159889
20261027,66609,47644,34504,25421,19335,15134,9961,6879,5094,3491,2532,1738,1184,766,549,346,232,150,102,66,45,32,21,12,10,6,17904,13750,9013,5656,3950,2683,1884,1269,912,623,413,288,182,117,76,50,35,25,14,8,6,3,3,3,0,0,0,0,0,0;138624
20261028,49586,35638,25863,19160,14639,11437,7402,5152,3779,2573,1837,1282,868,549,387,255,173,107,70,41,31,20,11,8,5,2,13250,10284,6711,4190,2951,2054,1429,946,682,454,294,212,142,91,63,43,23,12,8,3,3,1,0,0,0,0,0,0,0,0;103262
20261029,98556,72920,54995,42159,33049,26566,17982,12875,9640,6677,4935,3481,2381,1563,1118,739,510,326,230,152,95,66,40,30,18,10,23394,17749,11330,6882,4663,3076,2130,1341,929,615,387,269,169,110,73,47,28,18,12,6,4,4,2,0,0,0,0,0,0,0;204201
20261030,98062,70205,51081,38143,29135,22856,15002,10591,7901,5379,3879,2681,1842,1201,824,552,379,252,172,116,75,48,31,20,14,9,25793,19519,12553,7692,5282,3570,2418,1616,1110,738,491,338,228,155,104,65,41,29,21,10,5,4,2,1,1,1,0,0,0,0;204489
20261102,66489,48781,36463,27589,21365,17027,11385,8071,6061,4182,3078,2119,1465,958,673,439,304,195,136,87,53,34,20,13,8,5,17295,13337,8933,5665,3996,2796,1965,1350,936,633,438,287,187,126,87,50,30,17,14,8,7,6,3,2,1,1,1,0,0,0;138026
20261103,69777,51438,38765,29551,23036,18326,12296,8831,6599,4567,3362,2357,1634,1077,762,504,344,233,155,104,70,45,29,15,11,7,17372,13234,8673,5436,3745,2540,1756,1213,829,555,359,250,158,106,64,43,24,15,11,6,5,3,2,2,1,1,0,0,0,0;144765
20261104,126185,97152,76849,61254,49368,40438,28196,20612,15616,10901,7947,5640,3963,2564,1779,1176,821,551,370,246,164,110,75,51,34,27,30140,23061,15108,9340,6519,4467,3049,2060,1445,998,674,449,302,203,138,96,57,35,24,10,11,2,2,1,1,1,0,0,0,0;258723
20261105,223890,175808,143379,118031,97763,81655,59198,44544,34434,24673,18505,13238,9371,6120,4363,2854,1994,1327,882,598,398,249,168,124,73,53,51249,38677,24906,15053,10124,6859,4568,2955,2030,1351,909,593,412,277,170,122,78,45,32,19,9,10,5,3,2,2,1,1,1,0;456708
20261106,116357,92203,75754,62978,52408,44210,32178,24270,18834,13519,10053,7214,5078,3357,2385,1587,1107,728,480,321,213,147,96,62,37,26,26397,19946,12665,7663,5153,3465,2370,1567,1086,724,499,326,213,148,91,62,44,22,14,14,4,2,2,0,0,0,0,0,0,0;236781
20261109,95090,72456,56185,43952,34742,27974,19026,13627,10224,7055,5107,3570,2437,1585,1096,712,501,312,218,142,93,57,37,27,17,13,22721,17410,11404,7071,4957,3398,2380,1609,1151,786,540,363,245,157,109,73,41,23,20,12,6,4,2,2,2,0,0,0,0,0;195741
20261110,101869,79967,64613,52515,42963,35417,24747,18189,13900,9839,7253,5138,3555,2369,1648,1108,770,512,347,234,156,101,69,44,30,18,22821,17384,11271,6959,4868,3383,2368,1589,1137,792,528,349,244,162,101,67,40,23,19,13,6,5,4,2,1,1,0,0,0,0;208040
20261111,77707,58951,45645,35515,28033,22479,15246,10958,8171,5655,4104,2864,1942,1275,890,583,415,260,174,113,73,45,30,19,16,8,18520,14256,9227,5785,4009,2734,1940,1309,950,627,441,302,190,130,86,58,41,26,14,6,3,2,2,1,1,1,0,0,0,0;159850
20261112,103658,80654,64615,52039,42355,34816,24401,17937,13753,9655,7143,5095,3531,2314,1628,1082,742,481,342,225,145,99,71,45,27,19,23628,17883,11738,7147,4878,3350,2264,1474,1047,711,441,309,204,136,88,57,40,28,14,12,8,6,2,2,0,0,0,0,0,0;212047
20261113,129123,99919,79336,63488,51358,42182,29532,21782,16646,11736,8695,6213,4335,2869,2057,1367,931,611,419,273,179,114,80,52,33,22,29429,22592,14630,8878,6063,4026,2726,1808,1222,811,535,361,230,162,110,69,42,29,16,10,3,3,3,0,0,0,0,0,0,0;264814
20261116,122165,94077,74665,59978,48568,40031,28295,20893,15987,11314,8318,5933,4157,2768,1933,1263,877,554,375,244,166,107,77,50,32,20,28797,21832,13837,8271,5596,3706,2442,1554,1021,660,410,275,182,127,75,49,36,26,14,10,6,3,2,2,1,1,1,0,0,0;249606
20261117,150366,115938,92036,73783,59740,49045,34296,25141,19144,13438,9938,6991,4847,3189,2274,1498,1036,680,446,311,214,139,91,55,39,25,36291,27612,17694,10781,7356,4981,3323,2120,1470,974,662,439,300,181,125,81,52,25,21,12,7,3,4,1,1,1,0,0,0,0;306987
20261118,145018,112349,89892,72746,59219,48862,34428,25415,19442,13661,10091,7182,5017,3326,2345,1565,1080,720,487,343,219,147,104,62,44,30,32223,24125,15086,8793,5741,3719,2445,1528,1033,670,449,281,197,125,87,48,25,20,5,5,3,2,2,0,0,0,0,0,0,0;296292
20261119,146851,115551,93898,77057,63834,53154,38017,28316,21829,15483,11531,8226,5752,3856,2722,1842,1282,859,588,387,268,184,124,81,56,37,32690,24766,15840,9622,6637,4501,3111,2086,1459,1022,664,449,308,198,138,83,48,29,20,10,10,3,1,1,1,0,0,0,0,0;300356
20261120,192525,150889,121855,99286,81825,67826,48310,35796,27480,19452,14407,10220,7055,4693,3320,2215,1509,999,686,445,294,187,127,83,49,34,41169,30906,19492,11457,7595,4986,3297,2075,1371,926,599,405,274,171,108,80,53,36,21,15,12,6,4,3,1,1,0,0,0,0;393338
20261123,162549,129384,106475,88765,74705,63387,47008,36298,28745,20972,15922,11635,8323,5537,4048,2689,1860,1207,832,557,377,249,166,112,77,54,34758,26206,16418,9426,6192,3975,2574,1694,1128,762,497,315,218,141,98,56,38,27,18,10,10,5,4,3,2,1,1,1,0,0;331973
20261124,142183,113404,93375,77615,65058,54689,39765,29949,23211,16547,12381,8850,6272,4166,2945,1981,1370,888,631,425,280,193,127,81,53,40,30179,22631,14327,8563,5688,3802,2577,1657,1147,784,500,325,206,144,90,63,40,21,16,5,1,1,1,0,0,0,0,0,0,0;290004
20261125,18665,14922,12331,10230,8472,7015,5024,3667,2827,1956,1443,1004,702,449,334,209,138,90,65,41,29,16,13,9,6,3,4201,3187,2019,1229,789,536,334,227,157,109,71,55,35,20,13,8,7,4,3,1,1,0,0,0,0,0,0,0,0,0;37993
20261126,7045,5696,4846,4058,3449,2952,2181,1647,1296,935,708,513,366,237,183,127,83,48,36,23,15,8,7,5,1,0,1794,1405,935,575,436,272,191,123,85,59,35,27,15,11,3,3,3,0,0,0,0,0,0,0,0,0,0,0,0,0;14352
20261127,94861,74018,59531,48261,39433,32566,23152,17274,13198,9352,6955,4918,3447,2288,1634,1078,740,486,327,218,146,91,61,42,24,17,21048,15912,10125,6132,4152,2768,1867,1233,849,594,395,259,179,115,79,48,31,21,12,12,6,3,3,3,0,0,0,0,0,0;194953
```

### Coverage and source per day
| date | merged prints | first print ET | last print ET | source | note |
|---|---|---|---|---|---|
| 20261026 | 159889 | 09:30:00 | 11:59:59 | library book table (contract-level records, trades act T) merged |  |
| 20261027 | 138624 | 09:30:00 | 11:59:59 | library book table (contract-level records, trades act T) merged |  |
| 20261028 | 103262 | 09:30:00 | 11:59:59 | library book table (contract-level records, trades act T) merged |  |
| 20261029 | 204201 | 09:30:00 | 11:59:59 | library book table (contract-level records, trades act T) merged |  |
| 20261030 | 204489 | 09:30:00 | 11:59:59 | library book table (contract-level records, trades act T) merged |  |
| 20261102 | 138026 | 09:30:00 | 11:59:59 | library book table (contract-level records, trades act T) merged |  |
| 20261103 | 144765 | 09:30:00 | 11:59:59 | library book table (contract-level records, trades act T) merged |  |
| 20261104 | 258723 | 09:30:00 | 11:59:59 | library book table (contract-level records, trades act T) merged |  |
| 20261105 | 456708 | 09:30:00 | 11:59:59 | library book table (contract-level records, trades act T) merged |  |
| 20261106 | 236781 | 09:30:00 | 11:59:59 | library book table (contract-level records, trades act T) merged |  |
| 20261109 | 195741 | 09:30:00 | 11:59:59 | library book table (contract-level records, trades act T) merged |  |
| 20261110 | 208040 | 09:30:00 | 11:59:59 | library book table (contract-level records, trades act T) merged |  |
| 20261111 | 159850 | 09:30:00 | 11:59:59 | library book table (contract-level records, trades act T) merged |  |
| 20261112 | 212047 | 09:30:00 | 11:59:59 | library trades store (ts,px,sz,side) merged |  |
| 20261113 | 264814 | 09:30:00 | 11:59:59 | library trades store (ts,px,sz,side) merged |  |
| 20261116 | 249606 | 09:30:00 | 11:59:59 | raw mbp-10 extra windows, action T, merged |  |
| 20261117 | 306987 | 09:30:00 | 11:59:59 | raw mbp-10 extra windows, action T, merged |  |
| 20261118 | 296292 | 09:30:00 | 11:59:59 | raw mbp-10 extra windows, action T, merged |  |
| 20261119 | 300356 | 09:30:00 | 11:59:59 | raw mbp-10 extra windows, action T, merged |  |
| 20261120 | 393338 | 09:30:00 | 11:59:59 | raw mbp-10 extra windows, action T, merged |  |
| 20261123 | 331973 | 09:30:00 | 11:59:59 | raw mbp-10 extra windows, action T, merged |  |
| 20261124 | 290004 | 09:30:00 | 11:59:59 | raw mbp-10 extra windows, action T, merged |  |
| 20261125 | 37993 | 09:30:00 | 09:40:27 | raw mbp-10 extra windows, action T, merged | INCOMPLETE: source ends 09:40:27 ET |
| 20261126 | 14352 | 09:30:00 | 11:59:59 | raw mbp-10 extra windows, action T, merged | thin day (Thanksgiving) |
| 20261127 | 194953 | 09:30:00 | 11:59:59 | raw mbp-10 extra windows, action T, merged |  |

## 2. R* / D* of the rule for each of the 25 days AND for Monday 30 Nov 2026
Rule: median over the previous 20 NY AM sessions in the table above and before it (rolling window 20 rows, `shift(1)`, at least 10 rows), then the grid value whose median bar count is closest in log to 200 (ties = first = smallest). The sessions before 23 Oct that feed the early medians are from the same pipeline (book tables, merged). Median bars at the pick in the last two columns.

| date | R* ticks | D* contracts | median bars at R* | median bars at D* |
|---|---|---|---|---|
| 20261026 | 77 | 106 | 195.5 | 234.5 |
| 20261027 | 77 | 106 | 204.5 | 234.0 |
| 20261028 | 77 | 106 | 204.5 | 228.5 |
| 20261029 | 77 | 106 | 204.5 | 223.0 |
| 20261030 | 77 | 106 | 204.5 | 221.0 |
| 20261102 | 77 | 106 | 212.5 | 221.0 |
| 20261103 | 77 | 106 | 212.5 | 221.0 |
| 20261104 | 77 | 106 | 219.5 | 221.0 |
| 20261105 | 77 | 106 | 229.5 | 222.0 |
| 20261106 | 77 | 106 | 234.5 | 224.0 |
| 20261109 | 77 | 106 | 238.5 | 216.5 |
| 20261110 | 77 | 106 | 242.0 | 224.0 |
| 20261111 | 94 | 106 | 168.0 | 224.0 |
| 20261112 | 94 | 106 | 173.0 | 216.5 |
| 20261113 | 94 | 106 | 173.0 | 209.0 |
| 20261116 | 94 | 106 | 182.0 | 209.0 |
| 20261117 | 94 | 106 | 195.0 | 204.5 |
| 20261118 | 94 | 106 | 209.0 | 204.5 |
| 20261119 | 94 | 106 | 224.0 | 204.5 |
| 20261120 | 116 | 106 | 188.5 | 204.5 |
| 20261123 | 116 | 106 | 229.5 | 208.5 |
| 20261124 | 116 | 106 | 239.0 | 215.5 |
| 20261125 | 142 | 106 | 165.0 | 215.5 |
| 20261126 | 142 | 106 | 165.0 | 215.5 |
| 20261127 | 142 | 106 | 165.0 | 215.5 |
| **Mon 20261130** (all 20 prior sessions kept, library behaviour) | **142** | **106** | 165.0 | 209.5 |
| Mon 20261130 if the partial 25 Nov session is EXCLUDED (the 20 prior complete sessions) | 142 | 106 | 165.0 | 215.5 |

### R* / D* of the other sessions on 25 and 27 Nov (the bar row is continuous across London, pre-market, NY AM and NY PM; each session uses its own R*, D*)
| date | session | R* ticks | D* contracts |
|---|---|---|---|
| 20261125 | London 02:00-08:30 | 77 | 49 |
| 20261125 | pre 08:30-09:30 | 34 | 30 |
| 20261125 | NY AM 09:30-12:00 | 142 | 106 |
| 20261125 | NY PM 12:00-16:00 | 94 | 106 |
| 20261127 | London 02:00-08:30 | 77 | 49 |
| 20261127 | pre 08:30-09:30 | 41 | 30 |
| 20261127 | NY AM 09:30-12:00 | 142 | 106 |
| 20261127 | NY PM 12:00-16:00 | 94 | 106 |

## 3. Count convention (confirmed from `b2_kern.k_comp`)
- **Range count nR(g):** one bar is closed at the FIRST print whose running (bar high - bar low) is >= g ticks, high / low taken over the prints of the bar so far INCLUDING the current print; the closing print stays in that bar; the next print opens a new bar (running high = low = that price). YES, exactly as written.
- **Delta count nD(g):** one bar closes at the first print at which |cumulative signed size of the bar| >= g contracts (signed size = size x side, buy +1, sell -1, unclassified 0); the closing print stays in the bar; the cumulative sum restarts at 0 for the next bar. YES.
- **Last unfinished bar of the session is NOT counted** (and in the bar row it is dropped: no part = 1 bars exist). YES. Each count is made with ONLY that threshold on (the other one disabled), over the merged prints of the session 09:30:00 <= ts < 12:00:00 ET.
- **Print:** after run-merging; the unit is the merged print (a bar can close only on a merged print; the sum of a merged print's size is added whole).
- **Median:** pandas rolling median, window 20 rows, `shift(1)` so the day itself is excluded; with 20 values it is the MEAN of the two middle values (a .5 is possible: see the 'median bars' columns). The `pick` uses `max(median, 0.5)` before the log.
- **27 Nov / thin days:** the library keeps a session when the segment has at least 50 records and at least 20 merged prints; 26 Nov (14,352 prints), 27 Nov (194,953) and the partial 25 Nov (37,993) are all kept. The 13:00 ET early close on 27 Nov does not touch the NY AM segment.

## 4. TRIGGER SEED for IRR_NY09 (order 0605Z): keltner `break_native` {clk 20, k 2.0} on the run-merged `med_dltor_B200` series
**Units:** the row stores prices as integer multiples of 1/16 point (`value / 16` = points; e.g. close 424914.0 = 26,557.125 pt); every number below (close, m, unit, UP, LO, differences) is in those units; the differences are exact integers (floats of integers). **Everything below is on the CONTINUOUS ROW: London + pre-market + NY AM + NY PM bars concatenated in time order, 2023-04 .. 2026-11-27 (the bar builder makes bars for 02:00-16:00 ET: 4 sessions per day, each with its own R*, D*); see item 6: this matters.**
1-5. State after the last bar of Friday 27 Nov 2026:
- **last bar of NY AM 20261127** (abs idx 1423532, session id 202611273, bar 233 of the session, closes 2026-11-27 11:57:41 ET): close = 426168.0; basis m = EMA(20) = 426230.3230120935; unit = 2.0 x sd x sqrt(20) = 2167.0691728692004; UP = 428397.3921849627; LO = 424063.2538392243; above UP: False; below LO: False; previous bar above UP: False, below LO: False; bars in the row so far: 1423533.
  last 20 bar-to-bar close differences, oldest first: `250.0, -152.0, -140.0, -324.0, -164.0, 188.0, 510.0, 378.0, -86.0, -120.0, 208.0, -6.0, 264.0, 152.0, 84.0, 250.0, -52.0, -224.0, -166.0, -446.0`
- **last bar of the row on 20261127** (abs idx 1423557, session id 202611274, bar 24 of the session, closes 2026-11-27 12:29:54 ET): close = 426196.0; basis m = EMA(20) = 426044.4571490587; unit = 2.0 x sd x sqrt(20) = 1410.087940520023; UP = 427454.5450895787; LO = 424634.3692085387; above UP: False; below LO: False; previous bar above UP: False, below LO: False; bars in the row so far: 1423558.
  last 20 bar-to-bar close differences, oldest first: `-136.0, 238.0, 150.0, 2.0, -114.0, 246.0, 124.0, 58.0, -202.0, 58.0, -100.0, 272.0, 178.0, 232.0, -96.0, -68.0, -30.0, -22.0, -234.0, 234.0`
  - (5) bars in the row: **1,423,533 after the last NY AM bar of 27 Nov (1,423,558 after the last bar of the day, NY PM 12:29:54 ET)**: far past the 2,000-bar warm-up.
6. **Carry / reset (answer):** NOTHING resets at 09:30 or at any session change: the EMA(20), the rolling window of bar-to-bar differences and the edge state (previous bar above UP / below LO) run on the whole continuous series, so Friday's last NY AM bar -> next session's first bar is one ordinary bar-to-bar difference; and BETWEEN Friday's NY AM last bar and Monday's first NY AM bar the row contains Friday NY PM bars (25 on 27 Nov, ending 12:29:54 ET at the early close), Monday London bars, Monday pre-market bars: the real state at Monday 09:30 is the state after ALL of them. **A trigger fed only with NY AM bars is a DIFFERENT book**: I replayed the same rule on an NY-AM-only series (L = 20 fixed): of the 701 NY AM events of the full row since the start only 82% are reproduced (73% since 1 Aug 2026, 67% in November: 14 of 21), and it produces events the real series does not; the tested exact rows used the full continuous row. The last UNFINISHED bar of each session is dropped from the series (the bar builder never emits it: there are no part = 1 bars in the row), so it is not in the EMA or the std window either. A bar with NO closing print before the session end simply does not exist.
   **L is a fixed constant: L = 20 bars** (clk 20 min x 60 / sref, sref = the median seconds-per-bar of the FIRST 2,000 bars of the 2023 row = 60.0 s); do NOT recompute it from recent bars. sd = population standard deviation (ddof 0) of the last 20 bar-to-bar close differences INCLUDING the current bar's; the first-bar difference of the row is 0; EMA alpha = 2/21, seeded with the first close of the row (the seed is irrelevant by now: 1.4 million bars). Events: LONG on the first bar whose close is above UP while the previous bar's close was not above UP (edge), SHORT on the first bar whose close is below LO while the previous was not; both on one bar = dropped; no events in the first 2,000 bars; a signal bar must be a complete bar of the NY AM session (09:30-12:00 ET).
7. State after the last bar of Wednesday 25 Nov 2026 (replay Thu 26 + Fri 27 from here and you must land on the Friday state above and the event below):
- **last bar of the row on 20261125** (abs idx 1422575, session id 202611254, bar 655 of the session, closes 2026-11-25 15:59:59 ET): close = 417560.0; basis m = EMA(20) = 417541.3426428578; unit = 2.0 x sd x sqrt(20) = 748.2117347382357; UP = 418289.55437759607; LO = 416793.13090811955; above UP: False; below LO: False; previous bar above UP: False, below LO: False; bars in the row so far: 1422576.
  last 20 bar-to-bar close differences, oldest first: `-42.0, -140.0, 16.0, 82.0, 0.0, 32.0, -54.0, -100.0, -90.0, -72.0, -60.0, -68.0, 54.0, 8.0, -124.0, -74.0, 6.0, 178.0, 148.0, -76.0`
- **last bar of NY AM 20261125** (abs idx 1421919, session id 202611253, bar 41 of the session, closes 2026-11-25 09:40:23 ET): close = 403254.0; basis m = EMA(20) = 403504.4897296934; unit = 2.0 x sd x sqrt(20) = 1766.3927083182834; UP = 405270.8824380117; LO = 401738.0970213751; above UP: False; below LO: False; previous bar above UP: False, below LO: False; bars in the row so far: 1421920.
  last 20 bar-to-bar close differences, oldest first: `-92.0, -118.0, -62.0, -448.0, -266.0, -212.0, -102.0, 0.0, 116.0, 66.0, 416.0, 106.0, -258.0, -140.0, -122.0, 74.0, -294.0, 258.0, -14.0, 114.0`
   **CAUTION: Wed 25 Nov in the source is INCOMPLETE** (the raw NY AM window stops at 09:40:27 ET: the library-pipeline bars of 25 Nov NY AM end at 09:40:23, bar 41 of that session, and the 2h20m up to 12:00 are missing; NY PM 25 Nov is complete (656 bars)). The Wednesday seed above is the state of THIS pipeline; the true exchange series would have ~400 more NY AM bars on 25 Nov. Friday's state does not depend on it: more than 2,000 bars and many EMA time constants (alpha 2/21 forgets 1e-9 of the state in ~400 bars) lie between 25 Nov 09:40 and 27 Nov 11:57.
   **Trigger events of Fri 27 Nov (NY AM): exactly one: 10:38:10 ET, LONG, bar close 424914.0 (= 26,557.125 pt), abs idx 1,423,471.** (Events of Wed 25 Nov NY AM: none; the partial session.) Bars per session on the last days (session id = date x 10 + 1 London / 2 pre / 3 NY AM / 4 NY PM): 25 Nov 522 / 494 / 42 (partial) / 656; 26 Nov 223 / 57 / 19 / 4 (Thanksgiving); 27 Nov 293 / 127 / 234 / 25 (early close 13:00 ET).
8. **R* / D* used on the run-merged series:** NY AM 25 Nov R* = 142 ticks, D* = 106 contracts; NY AM 27 Nov R* = 142, D* = 106 (section 2: the rule; the other sessions' R* / D* of those days are in the table of section 2). The R* / D* column of the NY AM bars for Monday 30 Nov: **142 / 106** whether the partial 25 Nov is kept or excluded.
**Reproducibility of this seed:** bars are made with the stored pipeline `th_bars/b2_build` (k_comp, `dltor_B200`, B = 200, bars of all four sessions) on run-merged prints with thresholds from the rule on MERGED counts of the same prints; the state arrays come from `med_dltor_B200` = (high + low) / 2 of the bar, scaled x16. Files: `/mnt/l2/l2vast/_bars_rm_seed/seed_state.json` (all numbers), code `code/th_planas/ir_seed_pipe.py`, `ir_seed_state.py`, `ir_seed_cmp.py`, `ir_seed_page.py`.
**Source differences, honestly:** for 12-13 Nov the library trades store and the mbp-10 windows give IDENTICAL merged print counts (212,047 / 264,814) and range counts (742 / 931 at R 62) but delta counts differ by 2-5 (206 vs 204 and 235 vs 230 at D 106) because the aggressor-side flags of the two sources differ in a few records; the days 16-27 Nov use the mbp-10 side flags, so their nD counts may differ from a library-style source by about 1-2% (the D* pick is 106 on every day, so no pick changes). The exact rows of IRR_NY09 used the library's own R* / D* table (record-level counts); the rule on merged prints agrees on R* on 100% and D* on 96% of the days Aug-Nov.

## 5. WHY R* = 142 ON 25-30 NOV (answer to the LEAD sanity question; W-PLAN-AS, 29 Nov)

**Short answer: it is the rule working, not a bug, and the picks have been drifting up for two months because NQ activity (prints per NY AM session, run-merged) rose about 4x since mid-September.** The rule chooses the grid value whose 20-session median bar count is closest in log to 200 bars; as sessions get busier, the range needed for 200 bars gets wider: 62 ticks (Sep-mid Oct) -> 77 (21 Oct) -> 94 (11 Nov) -> 116 (20 Nov) -> 142 (25 Nov). My earlier pack ended on 11 Nov (R* 94); the 51-94 range in the pack covers Aug-11 Nov only. The 142s ARE inside the continuous history of picks (same rule, same code: the first 13 seed days 26 Oct-11 Nov match the library history table exactly, R and D, 13 of 13).

- **Window / median that drives it:** the previous 20 NY AM sessions ending 24 Nov (28 Oct .. 24 Nov, `shift(1)`, so 25 Nov itself is not in it). Prints per session in that window: 103k, 204k, 204k, 138k, 145k, 259k, 457k, 237k, 196k, 208k, 160k, 212k, 265k, 250k, 307k, 296k, 300k, 393k, 332k, 290k (median about 243k).
- **Median bar counts per session at the grid values around the pick (window ending 24 Nov):** R 94 -> 372.5, R 116 -> 245.0, R 142 -> 165.0, R 175 -> 108.5. Distance in log from 200: R 116 = 0.203, R 142 = 0.192. **It is a near-tie between 116 and 142 (the grid is coarse: ~20% steps); 142 wins by 0.011.** So R* flipped from 116 to 142 because the 20-day median bar count at 116 climbed from below to above 200 x e^0.2; the true "ideal" threshold is about 125-130 ticks, between the two grid values. Monday: R 142 gives a median 165 bars/session, the alternative 116 would give 245.
- **Thin holiday sessions:** they push the median DOWN in count (the partial 25 Nov and the Thanksgiving 26 Nov, 14k prints, have far fewer bars at every R), which at the next day pulls R* to a smaller value, as you expected. In the 20-session window for 26 Nov, 27 Nov and Mon 30 Nov only 1 to 3 of 20 values are holiday-thin, and the median of 20 moves very little: the pick stays 142 (Monday is 142 with or without the partial 25 Nov session; see section 2). The jump 116 -> 142 itself happened on 25 Nov BEFORE any holiday session entered the window (window ends 24 Nov); it comes from the heavy sessions of 16-24 Nov (prints 296k-393k).
- **Did October picks drift upward?** Yes: 62 (7 Sep-20 Oct, one day 51), 77 (21 Oct-10 Nov), 94 (11-19 Nov), 116 (20-24 Nov), 142 (25 Nov-). D* stayed 106 throughout (D has a flatter grid response; D* = 106 every day since at least mid-August).
- **Not a bug check:** the pick function is the library `b2_lib.pick` (same one that built the history), the counts are the run-merged counts from the table in section 1 (library-equivalent where both exist, 13/13 days identical picks), and Monday is also 142 if I drop the partial 25 Nov day.

### R* / D* series, last 60 NY AM sessions (bars/session = median bar count at the pick, target about 200)
| date | R* ticks | D* contracts | median bars at R* | median bars at D* | source |
|---|---|---|---|---|---|
| 20260907 | 62 | 106 | 249.5 | 183.5 | library history table |
| 20260908 | 62 | 106 | 247.0 | 183.5 | library history table |
| 20260909 | 62 | 106 | 247.0 | 183.5 | library history table |
| 20260910 | 62 | 106 | 240.0 | 186.0 | library history table |
| 20260911 | 62 | 106 | 247.0 | 186.0 | library history table |
| 20260914 | 62 | 106 | 247.0 | 183.5 | library history table |
| 20260915 | 62 | 106 | 247.0 | 183.5 | library history table |
| 20260916 | 62 | 106 | 240.0 | 181.0 | library history table |
| 20260917 | 62 | 106 | 233.5 | 181.0 | library history table |
| 20260918 | 62 | 106 | 216.0 | 181.0 | library history table |
| 20260921 | 62 | 106 | 198.0 | 178.5 | library history table |
| 20260922 | 62 | 106 | 193.0 | 178.5 | library history table |
| 20260923 | 62 | 106 | 188.0 | 178.5 | library history table |
| 20260924 | 62 | 106 | 188.0 | 181.0 | library history table |
| 20260925 | 62 | 106 | 188.0 | 183.5 | library history table |
| 20260928 | 62 | 106 | 188.0 | 183.5 | library history table |
| 20260929 | 62 | 106 | 188.0 | 186.0 | library history table |
| 20260930 | 62 | 106 | 189.5 | 188.0 | library history table |
| 20261001 | 62 | 106 | 193.5 | 190.5 | library history table |
| 20261002 | 62 | 106 | 193.5 | 192.0 | library history table |
| 20261005 | 62 | 106 | 203.5 | 194.5 | library history table |
| 20261006 | 62 | 106 | 203.5 | 194.5 | library history table |
| 20261007 | 62 | 106 | 203.5 | 197.0 | library history table |
| 20261008 | 62 | 106 | 193.5 | 210.0 | library history table |
| 20261009 | 62 | 106 | 172.0 | 223.0 | library history table |
| 20261012 | 62 | 106 | 172.0 | 229.0 | library history table |
| 20261013 | 51 | 106 | 240.0 | 229.0 | library history table |
| 20261014 | 62 | 106 | 177.0 | 234.5 | library history table |
| 20261015 | 62 | 106 | 184.0 | 237.0 | library history table |
| 20261016 | 62 | 106 | 192.5 | 237.0 | library history table |
| 20261019 | 62 | 106 | 202.5 | 242.0 | library history table |
| 20261020 | 62 | 106 | 231.0 | 237.0 | library history table |
| 20261021 | 77 | 106 | 173.0 | 242.0 | library history table |
| 20261022 | 77 | 106 | 184.0 | 237.0 | library history table |
| 20261023 | 77 | 106 | 193.0 | 237.0 | library history table |
| 20261026 | 77 | 106 | 195.5 | 234.5 | library history table |
| 20261027 | 77 | 106 | 204.5 | 234.0 | library history table |
| 20261028 | 77 | 106 | 204.5 | 228.5 | library history table |
| 20261029 | 77 | 106 | 204.5 | 223.0 | library history table |
| 20261030 | 77 | 106 | 204.5 | 221.0 | library history table |
| 20261102 | 77 | 106 | 212.5 | 221.0 | library history table |
| 20261103 | 77 | 106 | 212.5 | 221.0 | library history table |
| 20261104 | 77 | 106 | 219.5 | 221.0 | library history table |
| 20261105 | 77 | 106 | 229.5 | 222.0 | library history table |
| 20261106 | 77 | 106 | 234.5 | 224.0 | library history table |
| 20261109 | 77 | 106 | 238.5 | 216.5 | library history table |
| 20261110 | 77 | 106 | 242.0 | 224.0 | library history table |
| 20261111 | 94 | 106 | 168.0 | 224.0 | library history table |
| 20261112 | 94 | 106 | 173.0 | 216.5 | seed table |
| 20261113 | 94 | 106 | 173.0 | 209.0 | seed table |
| 20261116 | 94 | 106 | 182.0 | 209.0 | seed table |
| 20261117 | 94 | 106 | 195.0 | 204.5 | seed table |
| 20261118 | 94 | 106 | 209.0 | 204.5 | seed table |
| 20261119 | 94 | 106 | 224.0 | 204.5 | seed table |
| 20261120 | 116 | 106 | 188.5 | 204.5 | seed table |
| 20261123 | 116 | 106 | 229.5 | 208.5 | seed table |
| 20261124 | 116 | 106 | 239.0 | 215.5 | seed table |
| 20261125 | 142 | 106 | 165.0 | 215.5 | seed table |
| 20261126 | 142 | 106 | 165.0 | 215.5 | seed table |
| 20261127 | 142 | 106 | 165.0 | 215.5 | seed table |
| **Mon 20261130** | **142** | **106** | 165.0 | 209.5 | rule on previous 20 |

## 6. BUILD MUST CONSTRUCT THE BAR ROW ALL DAY (statement, not an option)
The Keltner trigger `break_native {clk 20, k 2.0}` is computed on ONE continuous bar row of `med_dltor_B200` that contains bars of four sessions per trading day, in time order, with no reset at any session change: **London 02:00-08:30 ET, pre-market 08:30-09:30, NY AM 09:30-12:00, NY PM 12:00-16:00** (session ids 1,2,3,4; early close days stop earlier). IR_NY09 only TRADES the NY AM events, but the EMA(20), the rolling std of differences and the edge state at a NY AM bar depend on the previous bars including those of London, pre-market and the previous day. **A feed built from NY AM bars only reproduces only 82% of the real NY AM events (73% since 1 Aug, 67% in November): do not do that.** Each session has its OWN R*, D* (rule above applied to the previous 20 sessions of the SAME session type), the delta/range counts for all four session types are in the seed data for 25 and 27 Nov (section 2) and the table below gives the values the build needs for the bars of Mon 30 Nov (previous 20 sessions of each type, all kept, i.e. the partial 25 Nov included for NY AM):

| session Mon 30 Nov | R* ticks | D* contracts | median bars at R* | median bars at D* |
|---|---|---|---|---|
| London 02:00-08:30 ET | 77 | 49 | 217.5 | 221.0 |
| pre-market 08:30-09:30 | 41 | 30 | 192.5 | 186.5 |
| NY AM 09:30-12:00 | 142 | 106 | 165.0 | 209.5 |
| NY PM 12:00-16:00 | 94 | 106 | 175.5 | 169.5 |

Note the London and pre-market rows are computed from the same run-merged prints of the 20 previous London / pre-market sessions in my seed extract (the previous 20 sessions of each type ending 27 Nov). **Caveat:** the London/pre/PM numbers come from my seed extract and the same code; they are not independently verified by a second source. **Seed state needed:** the trigger state after the last bar of Fri 27 Nov (NY PM, 12:29:54 ET close 426196.0, 1,423,558 bars) is in section 4 and L = 20 is fixed.
