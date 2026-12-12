# NP-DELTA LOT RULE AS SEEN IN THE LEGS (EX-NYPM, 12 Dec 2026): DESCRIPTION; 343 trades, ER(20) of the last closed 5-minute NQ bar at the entry second (Kaufman: |c[i]-c[i-20]| / sum of the 20 bar-to-bar moves)

| ER bucket | trades | 9 lots | 18 lots | share 18 lots | mean $ |
|---|---|---|---|---|---|
| (0.0, 0.1] | 64 | 64 | 0 | 0% | -117 |
| (0.1, 0.2] | 81 | 81 | 0 | 0% | +557 |
| (0.2, 0.3] | 83 | 82 | 1 | 1% | +1125 |
| (0.3, 0.4] | 52 | 41 | 11 | 21% | -961 |
| (0.4, 0.5] | 33 | 15 | 18 | 55% | +2167 |
| (0.5, 1.01] | 30 | 5 | 25 | 83% | +634 |

EXACT RULE SEEN: 18 lots <=> ER(20) >= 0.30 on the last closed 5-minute bar and not in the zone half: 54 of 55 18-lot trades have ER >= 0.30 (98 percent); of the 115 trades with ER >= 0.30, 54 are at 18 lots and 61 at 9 lots (the 9-lot trades with ER >= 0.30 are the zone-half cases: 1.5 x 0.5 = 0.75 of a 12-lot base = 9; there is no zone flag in the legs, so the zone share is inferred, not observed); with ER < 0.30 the trade is at 9 lots in the legs (the written ladder x0.5 -> 6 lots does not show in the 32-week DELTA legs). Live last week DELTA lots were 3, 3, 3, 3, 5, 5, 6, 9, 9, 9, 18 (W-OPS file).