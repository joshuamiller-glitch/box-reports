# LOT-SIZE FEATURE: 18-lot vs 9-lot TRADES ON NP-DELTA AND NY-NODE (EX-NYPM, 12 Dec 2026; DESCRIPTION ONLY: a lot-size feature, not a manager piece; the relay decides; observed legs, 32 weeks, live lots, dollars at live lots; ER(20) = Kaufman efficiency ratio of the last closed 5-minute NQ bar at the entry second (ER >= 0.30 up-sizes); prior stops = strict full stops of ANY book earlier the same day; prior P/L = same-day closed P/L of the other trades before the entry)

## NP-DELTA
| lots | trades | win rate | mean $ | median $ | worst $ | 5th pct $ | share of all losses $ | strict-stop share | median ER | ER >= 0.30 | prior stops (mean) | prior P/L (median) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 9 | 288 | 53% | +536 | +1770 | -11025 | -10755 | 72% | 33% | 0.20 | 21% | 8.6 | +17885 |
| 18 | 55 | 49% | +313 | +0 | -21600 | -21420 | 28% | 35% | 0.48 | 98% | 7.2 | +9610 |

Per lot (pts per lot): 18-lot mean 0.9 / 9-lot mean 3.0; loss rate 49% vs 47%; the 18-lot trades are 16% of trades and 28% of the dollar losses.

By entry hour ET (share 18 lots): 12 h 113 trades 9%; 13 h 80 trades 11%; 14 h 65 trades 20%; 15 h 85 trades 27%

## NY-NODE
| lots | trades | win rate | mean $ | median $ | worst $ | 5th pct $ | share of all losses $ | strict-stop share | median ER | ER >= 0.30 | prior stops (mean) | prior P/L (median) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 9 | 386 | 74% | -96 | +2832 | -16245 | -15975 | 63% | 24% | 0.15 | 13% | 6.8 | +12660 |
| 18 | 188 | 80% | +2176 | +5625 | -32760 | -31320 | 37% | 18% | 0.44 | 86% | 6.4 | +22970 |

Per lot (pts per lot): 18-lot mean 6.0 / 9-lot mean -0.5; loss rate 20% vs 26%; the 18-lot trades are 33% of trades and 37% of the dollar losses.

By entry hour ET (share 18 lots): 09 h 325 trades 35%; 10 h 174 trades 33%; 11 h 75 trades 21%

READ: see the table: the up-sized trades are trending-market entries by construction (ER >= 0.30); compare their per-lot result with the 9-lot trades before drawing a lot-size conclusion; the dollars of the largest losses are lot-size dollars (the same per-lot loss at twice the lots).