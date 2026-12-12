# 14 JAN 2026 (week of 12 Jan; the one non-cap day of the 15 worst: manager pieces beat the cap), TRADE BY TRADE (EX-NYPM, 12 Dec 2026; v6 label rows at live lots; path replay; chain)

| session | book | lots | cap lots | live exit s | best over stop | reached 0.5 T | actual $ | with cap $ | WL05 $ | HC120 $ | perfect $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| NY AM | NY-NODE | 9 | 5 | 279 | -0.01 | False | -15345 | -8525 | +0 | +2050 | -360 |
| NY PM | NP-DELTA | 9 | 8 | 541 | 0.02 | False | -10710 | -9520 | +0 | +4225 | +90 |
| NY AM | NY-FIB | 3 | 3 | 408 | 0.01 | False | -7020 | -7020 | +0 | +2220 | +75 |
| NY PM | NP-DELTA | 9 | 8 | 1200 | 0.07 | False | -6075 | -5400 | +0 | +0 | +495 |
| NY AM | NY-OFI | 5 | 5 | 900 | 0.26 | False | -5950 | -5950 | +0 | +0 | +1475 |
| NY AM | NY-OFI | 5 | 5 | 442 | 0.42 | False | -2850 | -2850 | +0 | +0 | +2425 |
| NY PM | KO-NPA04 | 3 | 3 | 64 | -0.04 | False | -1320 | -1320 | +0 | +0 | -105 |
| NY AM | NY-OFI | 5 | 5 | 430 | 0.53 | True | -590 | -590 | +565 | +0 | +2925 |
| NY AM | NY-OFI | 9 | 8 | 412 | 0.53 | True | +90 | +80 | -135 | +0 | +5445 |
| NY PM | KO-NPA04 | 3 | 3 | 70 | 0.77 | False | +275 | +275 | +0 | +0 | +1050 |
| NY AM | KO-NK2 | 3 | 3 | 145 | 0.24 | False | +505 | +505 | +0 | +0 | +1455 |
| NY PM | KO-NPA04 | 3 | 3 | 234 | 1.00 | False | +1120 | +1120 | +0 | +0 | +1125 |
| NY PM | NP-DOW | 9 | 6 | 132 | 0.45 | True | +5549 | +3700 | +0 | -5258 | +6345 |
| NY AM | NY-OFI | 9 | 8 | 415 | 0.83 | True | +6075 | +5400 | +0 | +0 | +8910 |
| TOTAL (14) | | | | | | | -36246 | -30095 | +430 | +3237 | +31350 |
READ: 14 Jan 2026 (-36.2k, 14 trades, week of 12 Jan) is the one day of the 15 worst where the manager pieces are as large as the cap: the day is made of 9-lot NODE (-15.3k, best 0.0 R, exit at 279 s), 9-lot NP-DELTA (-10.7k, -6.1k) and a 3-lot FIB (-7.0k) that never got going (best below 0.1 stop on five of the six biggest losers): the cap trims them by 17 percent only (they are near the cap lots: NODE 9 vs 5, DELTA 9 vs 8): cap +6.1k; the proof-of-life cut HC120 would have fired on NODE (+2.1k), DELTA (+4.2k) and FIB (+2.2k) and wrongly cut a DOW winner (-5.3k): net +3.2k; WL05 +4.1k (CORRECTED in v2: see the reconciliation below); the perfect manager +31.4k on the same 14 trades. A pre-half day with LOW lots (cap barely binds): the manager piece that acts is the proof-of-life (HC), and its exact NY rows are small and unstable.

RECONCILIATION OF WL05 ON 14 JAN (v2, EX-NYPM): the day page replay gave +0.4k, the 15-day table +4.1k. The difference is two trades, NY-OFI trade 92 (9 lots, live +90) and trade 95 (5 lots, live -590): both had the engine's HALF sold at 0.5 T (partial seconds 148 and 252 in the legs) and later fell back to entry. The day page applied the whole-lot convention (close ALL lots at entry: delta = 20 x lots x (-0.25 - live average per lot)), which drops the half that was already banked (trade 92: -0.75 pts/lot x 9 lots = -135 instead of +2,445; trade 95: +565 instead of +1,665). The grid replay (legs) keeps the banked half at its partial price and closes only the runner lots at entry less a tick: +2,445 and +1,665: THE GRID (HALF-BANKED) CONVENTION IS RIGHT FOR BOOKS WHERE THE ENGINE SELLS THE HALF AT 0.5 T (all NY / NP books in the engine); the whole-lot convention is right only where no half is sold in the live fill (the live NY-NODE trades of 10 / 11 Dec show a per-lot loss equal to a full stop, i.e. no half). So the 14 Jan WL05 is +4.1k (OFI +4.1k), not +0.4k; and on the 11 Dec and 10 Dec pages the NODE whole-lot figures stand (live NODE has no half) while the BOLL / OFI / DOW / DELTA figures there use the whole-lot convention and slightly understate WL05 where a half was sold (BOLL trades 234 / 238: +40 / -1,220 whole-lot).
