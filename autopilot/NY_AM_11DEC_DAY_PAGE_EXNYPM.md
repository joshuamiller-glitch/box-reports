# THE 11 DEC NY AM DAY (-62.0k actual), TRADE BY TRADE (EX-NYPM, 12 Dec 2026; path replay at live lots from EXGATE_LIVEWEEK_LABELS v5; chain level; PERFECT = the label perfect manager (hindsight, per-trade exit, not a rule); WL05 = stop to entry after 0.5 T, counted on both sides; HC120 = cut half at 120 s if best < 0.10 stop and down >= 0.25 stop; cap = lots limited to the cap-10k table)

| book | lots | cap lots | actual $ | with cap $ | WL05 effect $ | HC120 effect $ | perfect $ |
|---|---|---|---|---|---|---|---|
| NY-NODE | 9 | 5 | -16366 | -9092 | +0 | +0 | -211 |
| konmc01 | 6 | 4 | -14580 | -9720 | +0 | +0 | +420 |
| NY-NODE | 18 | 5 | -12989 | -3608 | +0 | +0 | +1141 |
| NY-OFI | 9 | 8 | -11036 | -9810 | +0 | +0 | +1564 |
| NY-FIB | 6 | 4 | -8520 | -5680 | +0 | +0 | +570 |
| NY-FIB | 3 | 3 | -7245 | -7245 | +0 | +2480 | -210 |
| NY-OFI | 5 | 5 | -6095 | -6095 | +0 | +0 | +1380 |
| NY-EMA | 3 | 3 | -4815 | -4815 | +0 | +1950 | +390 |
| konma04 | 2 | 2 | -1245 | -1245 | +0 | +0 | +375 |
| NY-NODE | 9 | 5 | -1049 | -583 | +1004 | +0 | +1786 |
| NY-BOLL | 3 | 3 | -55 | -55 | +40 | +0 | +2345 |
| konma04 | 1 | 1 | +555 | +555 | +0 | +0 | +630 |
| NY-BOLL | 3 | 3 | +1205 | +1205 | -1220 | +0 | +1805 |
| NY-NODE | 5 | 5 | +1315 | +1315 | +0 | +0 | +1640 |
| NY-NODE | 9 | 5 | +1364 | +758 | +0 | +0 | +2264 |
| konma04 | 2 | 2 | +1565 | +1565 | +0 | +0 | +1565 |
| KO-NK2 | 2 | 2 | +1605 | +1605 | +0 | +0 | +1305 |
| NY-NODE | 5 | 5 | +2085 | +2085 | +0 | +0 | +1785 |
| NY-EMA | 3 | 3 | +2140 | +2140 | +0 | +0 | +2260 |
| NY-BOLL | 3 | 3 | +3595 | +3595 | +0 | -4590 | +3310 |
| NY-NODE | 18 | 5 | +6566 | +1824 | +0 | +0 | +9176 |
| TOTAL (21 trades) | | | -62000 | -41301 | -176 | -160 | +35290 |

By book: KO-NK2 n 1 actual +1605, capped +1605, WL05 +0, HC120 +0; NY-BOLL n 3 actual +4745, capped +4745, WL05 -1180, HC120 -4590; NY-EMA n 2 actual -2675, capped -2675, WL05 +0, HC120 +1950; NY-FIB n 2 actual -15765, capped -12925, WL05 +0, HC120 +2480; NY-NODE n 7 actual -19074, capped -7301, WL05 +1004, HC120 +0; NY-OFI n 2 actual -17131, capped -15905, WL05 +0, HC120 +0; konma04 n 3 actual +875, capped +875, WL05 +0, HC120 +0; konmc01 n 1 actual -14580, capped -9720, WL05 +0, HC120 +0
LOTS NOTE: the live lots on 11 Dec (NODE 9 and 18, konmc01 6, OFI 9 / 5, FIB 6 / 3) are uncapped (W-OPS: no 10k cap per trade in builds v114-v153); the 'with cap' column is a HYPOTHETICAL floor: -62.0k -> -41.3k (+20.7k); WL05 -0.2k and HC120 -0.2k change nothing because the eight big losers never reached 0.5 T and none triggered the proof-of-life cut except FIB (+2.5k) and EMA (+2.0k); the day is a pre-half and size day. PERFECT (hindsight) +35.3k.
