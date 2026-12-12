# NP-DELTA AND NY-NODE SIZER SENSITIVITY (EX-NYPM, 12 Dec 2026; DESCRIPTION ONLY; path replay at live lots, 32 weeks; per-lot results unchanged, lots changed by the rule; the first column is the book income, the others are all 12 NY / NP books pooled)

## NP-DELTA (343 trades: 288 at 9 lots, 55 at 18 lots; HIGH iff ER20 >= 0.40)
ER distribution of the 55 HIGH trades (ER20): (0.4, 0.45] 27, (0.45, 0.5] 11, (0.5, 0.6] 9, (0.6, 1.1] 8

| rule | DELTA income $ | worst day (all NY/NP) | 15 worst days change | DELTA largest loss | all-books income change |
|---|---|---|---|---|---|
| as is (18 / 9, threshold 0.40) | +171560 | -80450 | +0 | -21600 | +0 |
| 18 -> 12 lots (HIGH 12) | +165815 | -80450 | +33045 | -14400 | -5745 |
| HIGH only if ER >= 0.50 (else 9) | +173112 | -80450 | +49478 | -21420 | +1552 |
| HIGH only if ER >= 0.45 (else 9) | +187220 | -80450 | +31860 | -21510 | +15660 |
| no HIGH (all 9) | +162942 | -80450 | +49568 | -11025 | -8618 |
| cap 8 (both sizes 8) | +144838 | -79581 | +62378 | -9800 | -26722 |

Per lot: HIGH (18) 0.87 pts/lot, LOW (9) 2.98; by ER bucket (pts/lot, trades): (0.0, 0.2] 4.0 (147), (0.2, 0.3] -1.2 (75), (0.3, 0.4] 5.0 (64), (0.4, 0.5] 0.6 (40), (0.5, 0.6] 17.8 (9), (0.6, 1.1] -12.9 (8)

## NY-NODE (574 trades: 386 at 9, 188 at 18; HIGH iff ER20 >= 0.30): the 18-lot trades earn +6.0 pts per lot vs -0.5 at 9 lots (win 80% vs 74%): the up-size is paid; by ER bucket (pts/lot, trades): (0.0, 0.2] 0.2 (262), (0.2, 0.3] -2.5 (119), (0.3, 0.4] 5.3 (83), (0.4, 0.5] -0.0 (55), (0.5, 0.6] 8.0 (32), (0.6, 1.1] 20.7 (23). LEAVE AS IS.

READ (EX-NYPM): (a) the 40 trades of DELTA at ER 0.40-0.50 (27 at 0.40-0.45 and 11 at 0.45-0.50 are 38 of the 55 HIGH trades) earn about 0.6 pts per lot; the HIGH trades above 0.50 are 17 and mixed (+17.8 / -12.9 pts per lot in the 0.5-0.6 and 0.6+ buckets); raising the DELTA HIGH threshold to 0.45 gives +15.7k income and +31.9k on the 15 worst days (path), to 0.50 +1.6k income and +49.5k on the 15 worst days; 18 -> 12 lots costs -5.7k income and gains +33.0k on the 15 worst days with the largest DELTA loss -21.6k -> -14.4k; cap 8 -26.7k income, +62.4k on the 15 worst days; no HIGH: -8.6k income, +49.6k days, DELTA largest loss -11.0k. In-sample, 55 HIGH trades: description only; the ER bucket means are noisy (9 and 8 trades above 0.5). NODE: the up-size pays (+6.0 vs -0.5 pts per lot in every bucket above 0.3 except 0.4-0.5): leave.