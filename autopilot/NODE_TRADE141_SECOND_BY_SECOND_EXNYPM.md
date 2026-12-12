# NODE TRADES 141, 125, 170 (10 Dec 2026), SECOND BY SECOND (EX-NYPM, 12 Dec 2026; EXGATE_LIVEWEEK_LABELS_2026-12-10_v5.parquet; excursion in pts vs entry on the print path; stop 90 / reference target 30; engine floor = the engine stop schedule at the best so far (-90; -45 from best 10; 0 from 20; give-back 0.67 x best from 21; +15 from 30); the live stop ORDER LEVEL is not in the label file: it is inferred from the live exit)

## trade 141 (FAILS on both marks): 9 lots, side +1, entry 26749.22, live exit at 172 s, live -91.7 pts per lot, best over the path 16.8 pts (first reached 10 pts at 29 s; first fell to the engine floor at 122 s)
| second | price excursion pts | best so far | engine floor | engine would exit? |
|---|---|---|---|---|
| 0 | -8.5 | -8.5 | -90.0 |  |
| 6 | -2.2 | -0.5 | -90.0 |  |
| 12 | -1.2 | 3.3 | -90.0 |  |
| 18 | 0.5 | 8.8 | -90.0 |  |
| 24 | 1.3 | 8.8 | -90.0 |  |
| 29 | 11.5 | 11.5 | -45.0 |  |
| 30 | 8.3 | 11.5 | -45.0 |  |
| 34 | -4.5 | 11.5 | -45.0 |  |
| 36 | -9.7 | 11.5 | -45.0 |  |
| 42 | -12.0 | 11.5 | -45.0 |  |
| 48 | -2.2 | 11.5 | -45.0 |  |
| 54 | -2.2 | 11.5 | -45.0 |  |
| 60 | 13.5 | 13.5 | -45.0 |  |
| 66 | 8.3 | 16.8 | -45.0 |  |
| 72 | 2.8 | 16.8 | -45.0 |  |
| 78 | 7.5 | 16.8 | -45.0 |  |
| 84 | -8.7 | 16.8 | -45.0 |  |
| 90 | -20.7 | 16.8 | -45.0 |  |
| 96 | -20.7 | 16.8 | -45.0 |  |
| 102 | -34.0 | 16.8 | -45.0 |  |
| 108 | -25.5 | 16.8 | -45.0 |  |
| 114 | -32.7 | 16.8 | -45.0 |  |
| 120 | -37.2 | 16.8 | -45.0 |  |
| 122 | -48.0 | 16.8 | -45.0 | yes |
| 126 | -42.5 | 16.8 | -45.0 |  |
| 132 | -46.0 | 16.8 | -45.0 | yes |
| 138 | -49.5 | 16.8 | -45.0 | yes |
| 144 | -48.2 | 16.8 | -45.0 | yes |
| 150 | -61.0 | 16.8 | -45.0 | yes |
| 156 | -73.5 | 16.8 | -45.0 | yes |
| 162 | -77.0 | 16.8 | -45.0 | yes |
| 168 | -80.5 | 16.8 | -45.0 | yes |
| 172 | -89.2 | 16.8 | -45.0 | yes |

## trade 170 (lock acted): 18 lots, side +1, entry 26369.50, live exit at 188 s, live -44.0 pts per lot, best over the path 18.0 pts (first reached 10 pts at 5 s; first fell to the engine floor at 108 s)
| second | price excursion pts | best so far | engine floor | engine would exit? |
|---|---|---|---|---|
| 0 | -1.2 | -1.2 | -90.0 |  |
| 5 | 11.5 | 11.5 | -45.0 |  |
| 6 | 15.0 | 15.0 | -45.0 |  |
| 10 | 3.0 | 15.0 | -45.0 |  |
| 12 | 7.5 | 15.0 | -45.0 |  |
| 18 | 11.0 | 18.0 | -45.0 |  |
| 24 | 8.5 | 18.0 | -45.0 |  |
| 30 | 4.2 | 18.0 | -45.0 |  |
| 36 | 3.5 | 18.0 | -45.0 |  |
| 42 | -1.5 | 18.0 | -45.0 |  |
| 48 | -10.0 | 18.0 | -45.0 |  |
| 54 | -10.8 | 18.0 | -45.0 |  |
| 60 | -7.5 | 18.0 | -45.0 |  |
| 66 | -6.8 | 18.0 | -45.0 |  |
| 72 | -14.5 | 18.0 | -45.0 |  |
| 78 | -26.2 | 18.0 | -45.0 |  |
| 84 | -25.0 | 18.0 | -45.0 |  |
| 90 | -27.0 | 18.0 | -45.0 |  |
| 96 | -34.0 | 18.0 | -45.0 |  |
| 102 | -37.5 | 18.0 | -45.0 |  |
| 108 | -47.8 | 18.0 | -45.0 | yes |
| 114 | -44.2 | 18.0 | -45.0 |  |
| 120 | -56.0 | 18.0 | -45.0 | yes |
| 126 | -55.8 | 18.0 | -45.0 | yes |
| 132 | -51.5 | 18.0 | -45.0 | yes |
| 138 | -48.0 | 18.0 | -45.0 | yes |
| 144 | -44.8 | 18.0 | -45.0 |  |
| 150 | -49.2 | 18.0 | -45.0 | yes |
| 156 | -47.5 | 18.0 | -45.0 | yes |
| 162 | -46.5 | 18.0 | -45.0 | yes |
| 168 | -50.8 | 18.0 | -45.0 | yes |
| 174 | -45.2 | 18.0 | -45.0 | yes |
| 180 | -41.8 | 18.0 | -45.0 |  |
| 186 | -41.0 | 18.0 | -45.0 |  |
| 188 | -40.5 | 18.0 | -45.0 |  |

## trade 125 (small difference): 9 lots, side +1, entry 26796.19, live exit at 101 s, live 14.3 pts per lot, best over the path 27.3 pts (first reached 10 pts at 93 s; first fell to the engine floor at 101 s)
| second | price excursion pts | best so far | engine floor | engine would exit? |
|---|---|---|---|---|
| 0 | -3.7 | -3.7 | -90.0 |  |
| 3 | -9.9 | -3.7 | -90.0 |  |
| 6 | -17.4 | -3.7 | -90.0 |  |
| 9 | -31.9 | -3.7 | -90.0 |  |
| 12 | -15.2 | -3.7 | -90.0 |  |
| 15 | -7.2 | -3.7 | -90.0 |  |
| 18 | -6.4 | -3.7 | -90.0 |  |
| 21 | 0.8 | 0.8 | -90.0 |  |
| 24 | -29.2 | 0.8 | -90.0 |  |
| 27 | -24.4 | 0.8 | -90.0 |  |
| 30 | -35.4 | 0.8 | -90.0 |  |
| 33 | -30.4 | 0.8 | -90.0 |  |
| 36 | -36.2 | 0.8 | -90.0 |  |
| 39 | -26.9 | 0.8 | -90.0 |  |
| 42 | -38.2 | 0.8 | -90.0 |  |
| 45 | -33.4 | 0.8 | -90.0 |  |
| 48 | -27.9 | 0.8 | -90.0 |  |
| 51 | -18.4 | 0.8 | -90.0 |  |
| 54 | -20.9 | 0.8 | -90.0 |  |
| 57 | -20.9 | 0.8 | -90.0 |  |
| 60 | -27.4 | 0.8 | -90.0 |  |
| 63 | -38.4 | 0.8 | -90.0 |  |
| 66 | -27.2 | 0.8 | -90.0 |  |
| 69 | -23.7 | 0.8 | -90.0 |  |
| 72 | -42.7 | 0.8 | -90.0 |  |
| 75 | -34.4 | 0.8 | -90.0 |  |
| 78 | -37.2 | 0.8 | -90.0 |  |
| 81 | -39.4 | 0.8 | -90.0 |  |
| 84 | -23.4 | 0.8 | -90.0 |  |
| 87 | -5.2 | 0.8 | -90.0 |  |
| 90 | -1.4 | 0.8 | -90.0 |  |
| 93 | 23.1 | 23.1 | 15.5 |  |
| 96 | 18.1 | 25.1 | 16.8 |  |
| 98 | 22.3 | 25.1 | 16.8 |  |
| 99 | 27.3 | 27.3 | 18.3 |  |
| 101 | 17.1 | 27.3 | 18.3 | yes |

## READING (EX-NYPM, 18:15Z; exit words from EXGATE_LIVEWEEK_PERFECT_MANAGER_v3.csv)
- TRADE 141 (9 lots, entry 15:05:39 UTC at 26749.22): the path reached +11.5 pts at 29 s and +16.8 at 66 s (fill best 13.78); the -0.5 R lock (stop -45 pts = 26704.2) should have been resting from 29 s; price fell through it at 122 s (-48.0) and traded below -45 for 50 more seconds (at -46 to -89) until the live exit at 172 s at 26657.50 = -91.7 pts per lot, exit word STOP (the original -90 stop). THE STOP SAT AT -90 THROUGHOUT: the lock level never became the working stop order. Clean lock failure on both marks (fill best 13.78 >= 10).
- TRADE 170 (18 lots, entry 16:56:59 UTC at 26369.50): the path reached +11.5 at 5 s, +18.0 at 18 s (fill best 14.25); price fell through -45 at 108 s (-47.8) and spent about 70 s of the next 80 below -45 (to -56.0) with NO stop-out: the live exit came at 188 s (the 10:00 ET window bell, exit word BELL) at 26325.50 = -44.0 pts per lot while price had recovered to -40.5. So the -0.5 R lock did NOT act on 170 either: the -44.0 is the BELL exit, coincidentally near -45. CORRECTION of my earlier statement 'the -0.5 R lock acted on 170' (MORNING 17:58Z and LIVE_VS_ENGINE_NODE_EXNYPM.md): WRONG: the lock failed on 170 as well.
- TRADE 125 (9 lots, entry 14:33:53 UTC): best +25.1 (fill) / +27.3 (print) reached only at 93-99 s; live exit STOP at +14.31 pts per lot at 101 s: the engine give-back floor (0.67 x best) is +16.8 to +18.3: live exited 2.5-4.0 pts lower (-0.7k): a give-back-level difference of a few points (stop order level / fill slippage), not a lock failure.
- TRADE 224 (11 Dec, 9 lots): fill best 9.92 (below the 10-pt arm), exit word ExitRatchet at -5.8: a ratchet-type exit exists on live NODE; not a lock failure on the fill mark.
- TRADE 144: fill best 5.6: never armed; Stop -90.1: consistent with the engine.
SO ON THE FILL MARK: of the NODE trades whose fill best passed the 10-pt arm, TWO (141 and 170) traded through the -45 level without a stop and the live lock is not working on live NODE in those two; trades 141 and 170 together were worth: 141 -91.7 vs -45 = -8.4k; 170 exit -44.0 (BELL) vs the engine stop -45: the engine would have exited at -45 at 108 s (about the same dollars: -0.2k) i.e. 170 cost nothing in dollars but shows the same failure; the stop order level live is the ORIGINAL -90 in both cases (inferred from the exits and the paths; the live stop order level itself is not in any file).
