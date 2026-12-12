# MANAGER_NY_5SEC_NQ (EX-NYPM, 12 Dec 2026): NQ-SIDE SUB-MINUTE READINGS FROM THE PRINTS, tested beyond the trade's own state (open, best, pullback from best, progress to target; all in R / T units at the decision second). Path (tape) NOT exact. Readings (direction-signed, computed from the aggressor prints up to the decision second): d15 / d30 / d60 = signed volume share over the last 15 / 30 / 60 s; pace_rel = volume per second over the last 30 s over the volume per second of the 5 minutes before; big30 = signed share of volume in prints of 10 or more contracts over 30 s; absorb = 1 if the signed share against the trade over 30 s is at or below -0.15 while the price did not move against by more than 1 point; effort_vs_move = against-volume over 30 s per point moved; dpx30 = signed price move over 30 s. LEVEL: TICK-LEVEL (every print), not 1-minute. ALONE = AUC (WIN vs STOP of the book's own bracket); ADD = change in 4-block cross-validated logistic AUC (STOP target) when the reading is added to [open, best, pullback, progress] on the same rows; BAND = 95th percentile of ADD over 40 shuffles of the reading.

NY-NODE t=60 s: n=1559 (STOP 351, WIN 1208); own-state AUC 0.781
   d15 alone 0.59 add -0.000 band +0.001  | d30 alone 0.63 add -0.000 band +0.001  | d60 alone 0.69 add -0.001 band +0.001  | pace_rel alone 0.48 add +0.000 band +0.003  | big30 alone 0.55 add -0.001 band +0.002  | absorb alone 0.50 add +0.002 band +0.002  | effort_vs_move alone 0.42 add -0.001 band +0.001  | dpx30 alone 0.67 add -0.001 band +0.001 

NY-NODE t=120 s: n=1559 (STOP 351, WIN 1208); own-state AUC 0.844
   d15 alone 0.55 add -0.001 band +0.001  | d30 alone 0.58 add -0.001 band +0.001  | d60 alone 0.65 add -0.001 band +0.000  | pace_rel alone 0.53 add -0.000 band +0.001  | big30 alone 0.56 add -0.001 band +0.001  | absorb alone 0.50 add -0.001 band +0.001  | effort_vs_move alone 0.43 add +0.001 band +0.002  | dpx30 alone 0.60 add +0.001 band +0.001 

NY-NODE t=300 s: n=1554 (STOP 350, WIN 1204); own-state AUC 0.916
   d15 alone 0.54 add -0.002 band +0.000  | d30 alone 0.57 add -0.001 band +0.000  | d60 alone 0.58 add -0.002 band +0.000  | pace_rel alone 0.52 add -0.000 band +0.000  | big30 alone 0.57 add -0.001 band +0.000  | absorb alone 0.50 add -0.000 band +0.001  | effort_vs_move alone 0.44 add -0.002 band +0.000  | dpx30 alone 0.57 add -0.001 band +0.000 

NY-FIB t=60 s: n=659 (STOP 296, WIN 363); own-state AUC 0.653
   d15 alone 0.58 add -0.008 band +0.002  | d30 alone 0.60 add -0.001 band +0.002  | d60 alone 0.63 add -0.001 band +0.004  | pace_rel alone 0.53 add +0.006 band +0.005 ADDS | big30 alone 0.56 add -0.004 band +0.002  | absorb alone 0.50 add +0.000 band +0.000  | effort_vs_move alone 0.40 add -0.005 band +0.009  | dpx30 alone 0.61 add +0.002 band +0.002 

NY-FIB t=120 s: n=659 (STOP 296, WIN 363); own-state AUC 0.690
   d15 alone 0.53 add -0.001 band +0.003  | d30 alone 0.56 add -0.002 band +0.003  | d60 alone 0.58 add -0.001 band +0.006  | pace_rel alone 0.51 add -0.003 band +0.003  | big30 alone 0.53 add +0.000 band +0.006  | absorb alone 0.50 add -0.008 band +0.002  | effort_vs_move alone 0.46 add -0.000 band +0.002  | dpx30 alone 0.59 add -0.001 band +0.002 

NY-FIB t=300 s: n=659 (STOP 296, WIN 363); own-state AUC 0.754
   d15 alone 0.51 add +0.002 band +0.005  | d30 alone 0.53 add -0.003 band +0.001  | d60 alone 0.58 add -0.001 band +0.003  | pace_rel alone 0.51 add -0.001 band +0.004  | big30 alone 0.57 add +0.001 band +0.002  | absorb alone 0.50 add +0.000 band +0.000  | effort_vs_move alone 0.49 add +0.003 band +0.002  | dpx30 alone 0.56 add -0.006 band +0.002 

NP-DELTA t=60 s: n=586 (STOP 281, WIN 305); own-state AUC 0.616
   d15 alone 0.54 add -0.005 band +0.007  | d30 alone 0.58 add +0.000 band +0.007  | d60 alone 0.58 add -0.001 band +0.004  | pace_rel alone 0.50 add -0.004 band +0.008  | big30 alone 0.49 add +0.000 band +0.004  | absorb alone 0.51 add -0.002 band +0.009  | effort_vs_move alone 0.45 add -0.005 band +0.005  | dpx30 alone 0.62 add +0.000 band +0.005 

NP-DELTA t=120 s: n=586 (STOP 281, WIN 305); own-state AUC 0.693
   d15 alone 0.56 add -0.002 band +0.001  | d30 alone 0.57 add -0.001 band +0.002  | d60 alone 0.60 add -0.005 band +0.003  | pace_rel alone 0.49 add -0.000 band +0.003  | big30 alone 0.52 add +0.000 band +0.006  | absorb alone 0.49 add -0.004 band +0.002  | effort_vs_move alone 0.44 add +0.000 band +0.001  | dpx30 alone 0.61 add -0.006 band +0.004 

NP-DELTA t=300 s: n=583 (STOP 279, WIN 304); own-state AUC 0.769
   d15 alone 0.54 add -0.007 band +0.002  | d30 alone 0.55 add -0.003 band +0.003  | d60 alone 0.59 add -0.001 band +0.002  | pace_rel alone 0.52 add -0.001 band +0.002  | big30 alone 0.52 add -0.002 band +0.001  | absorb alone 0.50 add +0.000 band +0.001  | effort_vs_move alone 0.46 add -0.002 band +0.001  | dpx30 alone 0.59 add -0.003 band +0.002 

## WHERE A NQ SUB-MINUTE READING ADDS (ADD above the shuffle band and above +0.005): 1 of 72 cells
  NY-FIB t=60 pace_rel: ADD +0.006 (band +0.005), alone 0.53, n=659
# READING
At TICK LEVEL the NQ-side readings (signed volume share over 15 / 30 / 60 s, pace against the previous five minutes, large prints, absorption, effort against move, 30-second price change) add NOTHING to the trade's own state (open, best, pullback from best, progress to target) on NY-NODE, NY-FIB and NP-DELTA at 60, 120 and 300 s: 1 of 72 cells exceeds its shuffle band and 0.005 AUC (NY-FIB at 60 s, pace_rel, +0.006 against a band of +0.005). Alone, the readings are weak (AUC 0.40-0.62); the 30-second price change (dpx30, 0.56-0.62) and the 60-second delta (0.58-0.60) are the strongest alone and are the same information as the open. So the result 'the other readings add nothing beyond the trade's own state' now holds at tick level for the NQ-side readings (this file), at 1-minute for ES / RTY / YM / ZN / ZB / 6J / CL / TICK / TICKQ / ADD / TRIN (MANAGER_FEEDS_ADD_NY.md). NOT YET TESTED: the cross-market readings at 5-second resolution (EX-GATE's x5_ columns, when they land) and sub-minute internals (none on the box: the internals exist at 1-minute only, 3 Jan 2023 - 27 Nov 2026).
