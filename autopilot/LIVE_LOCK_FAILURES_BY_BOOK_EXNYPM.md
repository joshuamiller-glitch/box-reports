# LIVE LOCK FAILURES BY BOOK, LAST WEEK 7-11 Dec 2026 (EX-NYPM; every live trade of the books in the engine lock table: fill best (W-OPS best_points) vs the engine arm (first lock or give-back arm of the book from EXGATE_ENGINE_LOCK_AFTER_HALF_v2.csv), then the 1-second print path vs the engine floor at the running best (locks and give-back); FAILURE = armed on the fill mark, price fell through the RAISED floor, and the live exit is more than 3 pts below that floor; ticks (sub-second) are not available: 1-second print path; path pts, signs only)

| book | trades | armed (fill mark) | fell through the raised floor | LOCK FAILURES |
|---|---|---|---|---|
| AS-FADE | 13 | 7 | 4 | 0 |
| AS-PNF | 5 | 5 | 4 | 1 |
| AS-RSI | 1 | 1 | 0 | 0 |
| KO-FADE | 5 | 3 | 1 | 1 |
| KO-FIB | 20 | 12 | 10 | 5 |
| KO-NK2 | 4 | 4 | 1 | 1 |
| KO-NPA04 | 2 | 2 | 1 | 1 |
| KO-RVWB | 6 | 2 | 1 | 0 |
| KO-V3B16 | 2 | 2 | 2 | 1 |
| LO-CRUDE | 8 | 5 | 4 | 4 |
| NP-DELTA | 11 | 8 | 0 | 0 |
| NP-DOW | 7 | 6 | 2 | 0 |
| NY-BOLL | 4 | 4 | 2 | 0 |
| NY-EMA | 3 | 2 | 1 | 0 |
| NY-FIB | 17 | 6 | 3 | 0 |
| NY-NODE | 36 | 31 | 16 | 3 |
| NY-OFI | 5 | 2 | 2 | 0 |
| kolnb09 | 6 | 5 | 3 | 1 |
| konma04 | 13 | 11 | 6 | 0 |
| konmc01 | 3 | 2 | 0 | 0 |

TOTAL: 171 trades, 120 armed, 63 fell through the raised floor, 18 lock failures.

## The failures (trade level)
| book | trade | day | lots | fill best | floor at the fall | live pts per lot | exit word |
|---|---|---|---|---|---|---|---|
| KO-FIB | 6 | 2026-12-07 | 12 | 54.0 | 0.0 | -31.5 | Stop |
| KO-FIB | 28 | 2026-12-08 | 12 | 77.0 | 53.1 | -31.2 | Stop |
| KO-FADE | 31 | 2026-12-08 | 4 | 46.0 | -30.0 | -61.0 | Stop |
| KO-NK2 | 55 | 2026-12-08 | 2 | 26.6 | 0.0 | -28.4 | Stop |
| KO-FIB | 67 | 2026-12-09 | 24 | 51.6 | 0.0 | -32.2 | Stop |
| KO-V3B16 | 74 | 2026-12-09 | 6 | 41.5 | 33.2 | 1.2 | Bell |
| kolnb09 | 80 | 2026-12-09 | 4 | 22.8 | -30.0 | -60.7 | Stop |
| KO-FIB | 107 | 2026-12-10 | 12 | 78.3 | 51.5 | -33.2 | Stop |
| KO-FIB | 108 | 2026-12-10 | 12 | 46.0 | 0.0 | -33.0 | Stop |
| NY-NODE | 125 | 2026-12-10 | 9 | 25.1 | 18.3 | 14.3 | Stop |
| NY-NODE | 141 | 2026-12-10 | 9 | 13.8 | -45.0 | -91.7 | Stop |
| KO-NPA04 | 179 | 2026-12-10 | 3 | 11.9 | 0.0 | -13.8 | Stop |
| AS-PNF | 194 | 2026-12-11 | 9 | 44.2 | 22.5 | 5.8 | ReadsTake |
| LO-CRUDE | 214 | 2026-12-11 | 24 | 14.7 | 19.8 | 15.7 | Trail |
| LO-CRUDE | 216 | 2026-12-11 | 24 | 14.3 | 19.8 | 16.0 | Trail |
| LO-CRUDE | 220 | 2026-12-11 | 24 | 14.8 | 19.8 | 12.8 | Trail |
| LO-CRUDE | 223 | 2026-12-11 | 12 | 14.7 | 19.8 | 13.4 | Trail |
| NY-NODE | 224 | 2026-12-11 | 9 | 9.9 | 15.0 | -5.8 | ExitRatchet |

## Fell through the raised floor but NO failure (the live exit is at or above the floor: the lock / ratchet acted)
| book | trade | live pts | floor | exit word |
|---|---|---|---|---|
| KO-FIB | 4 | 120.1 | 52.2 | Target |
| KO-FIB | 34 | 120.0 | 61.4 | Target |
| KO-V3B16 | 38 | 32.4 | 27.5 | Bell |
| kolnb09 | 41 | 40.1 | 31.3 | Target |
| kolnb09 | 46 | 40.1 | 33.0 | Target |
| NY-FIB | 50 | 40.1 | 39.0 | Stop |
| NY-FIB | 53 | 26.6 | 28.4 | Stop |
| NY-FIB | 59 | 29.4 | 29.7 | Stop |
| NP-DOW | 62 | 22.6 | 22.8 | Stop |
| KO-FIB | 69 | 120.0 | 59.5 | Target |
| konma04 | 85 | 24.4 | 24.1 | Stop |
| konma04 | 94 | 26.0 | 24.9 | Stop |
| KO-FIB | 102 | 120.1 | 55.3 | Target |
| NY-NODE | 121 | 32.6 | 33.2 | Stop |
| NY-BOLL | 122 | 59.9 | 0.0 | Target |
| NY-NODE | 123 | 13.3 | 14.3 | Stop |
| NY-NODE | 128 | 30.7 | 30.1 | Stop |
| NY-NODE | 129 | 18.2 | 17.7 | Stop |
| konma04 | 136 | 32.4 | 28.6 | ExitRatchet |
| NY-NODE | 140 | 15.5 | 15.4 | Stop |
| NY-NODE | 143 | 33.8 | 32.9 | Stop |
| NY-NODE | 144 | -90.1 | -45.0 | Stop |
| NY-OFI | 148 | 43.0 | 41.5 | Stop |
| NY-EMA | 150 | 40.0 | 0.0 | Target |
| NY-NODE | 151 | 18.4 | -45.0 | Stop |
| konma04 | 157 | 19.9 | -30.0 | ExitRatchet |
| NY-NODE | 160 | 14.6 | 16.5 | Stop |
| NY-NODE | 164 | 13.2 | 14.4 | Stop |
| NY-OFI | 165 | 33.1 | 32.9 | Stop |
| NY-NODE | 167 | 36.8 | 37.5 | Stop |
| NY-NODE | 168 | 21.2 | 22.4 | Stop |
| NY-NODE | 170 | -44.0 | -45.0 | Bell |
| NP-DOW | 175 | 19.0 | -40.0 | Stop |
| AS-PNF | 186 | -1.5 | 0.0 | Stop |
| KO-RVWB | 187 | -2.1 | 0.0 | Stop |
| AS-PNF | 191 | -24.2 | -22.5 | Stop |
| KO-FIB | 199 | -1.8 | 0.0 | Stop |
| AS-FADE | 203 | -25.3 | -22.5 | Stop |
| AS-FADE | 204 | -1.5 | 0.0 | Stop |
| AS-PNF | 205 | 25.8 | 22.5 | ReadsTake |
| AS-FADE | 206 | -23.2 | -22.5 | Stop |
| AS-FADE | 211 | -22.8 | -22.5 | Stop |
| konma04 | 228 | 27.8 | 26.4 | Stop |
| NY-BOLL | 234 | -0.9 | 0.0 | Stop |
| konma04 | 237 | 39.1 | 27.5 | ExitRatchet |
NOTES (EX-NYPM, 18:25Z): (1) the automatic test counts NY-NODE 125 (a 4-pt give-back difference, -0.7k), 141 (clean failure) and 224 (print-mark best 22 vs fill-mark best 9.9: a MARK ARTEFACT, not a failure on the fill mark: exit ExitRatchet at -5.8); it MISSES NY-NODE 170 because the live exit (Bell at -44.0) is within 3 pts of the -45 floor although price traded 70 s below it: counted as failure by hand (NODE_TRADE141_SECOND_BY_SECOND_EXNYPM.md): so NODE last week: 2 clean lock failures (141, 170), 1 give-back difference (125), 1 mark artefact (224). (2) NY / NP books other than NODE: ZERO failures last week: OFI 5 trades (2 armed, 2 fell through the floor, all exited at or above it), BOLL 4 (2 fell through; exited at the Target / floor), DOW 7 (2 fell through, exits above the floor), DELTA 11 (8 armed, none fell through), konma04 13 (11 armed, 6 fell through, none below the floor), FIB 17 (3 fell through, none below), EMA 3, konmc01 3. (3) OUTSIDE MY SCOPE (EX-LON): the same test flags Asia / London books: KO-FIB 5 of 12 armed (live -31 to -33 pts after fill best 46-78 pts: full stops after +50% of target), LO-CRUDE 4 of 5 armed, KO-FADE 1, KO-NK2 1, KO-NPA04 1, KO-V3B16 1, kolnb09 1, AS-PNF 1: the lock failure is NOT only NODE; EX-LON should check KO-FIB and LO-CRUDE (the exits are 'Stop' at the original level). (4) tick-level: not possible: the files are 1-second.
