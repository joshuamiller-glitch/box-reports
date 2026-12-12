# PAIR WITH KO-FIB / KO-FADE ON AN OLD BUILD (NO HALF, NO LOCK): EXTRA COUNTED STOPS AND ARMING (EX-LON, 12 Dec 2026; CHAIN-LEVEL MODEL, signs only; engine trade lists, 32 weeks (155 Asia nights); only KO-FIB and KO-FADE are in the pair and could be old-build (kolnb09 is London, not counted by the pair)
MODEL: under the engine a KO-FIB / KO-FADE trade that reached 0.5 T (best_points >= 0.5 x 120 = 60 pts) and then exited by the stop at the lock is NOT a counted stop (lock exit is above entry or at 0, never >= 0.9 R). Under an old build the same trade has no half and no lock: after reaching 0.5 T it either hits the target (unchanged) or reverses to the FULL stop -R, which counts. Upper bound used here: EVERY engine lock exit of these two books becomes a counted full stop (live support: 3 of 3 old-build KO-FIB trades that reached 0.5 T and reversed went to the full stop, 7-11 Dec). Trade results are not changed (no half dollars modelled); the pair dropped / halved sets are recomputed with the new counts.

Engine lock exits of KO-FIB / KO-FADE that become counted stops: 81 of 474 KO-FIB / KO-FADE Asia trades (60 KO-FIB, 21 KO-FADE); the six-book counted stops in the 32 weeks: engine 286, old-build model 367 (+28%).

## 32 weeks (155 nights)
- armed nights: engine 42 (27%), old-build model 59 (38%); newly armed nights 17; counted stops per night (mean over all nights) engine 1.85, old 2.37 (+0.52); mean extra counted stops per night where one is added 1.16
- third-stop time on nights armed in both: the old build arms 11 minutes EARLIER on average (median 0; 10 of 42 nights earlier, none later by construction)
- entries dropped per armed night: engine 5.4, old 5.0; halved engine 3.0, old 2.3
- chain pair value (sign): engine +99844, old-build counts +42554 (change -57290); dropped totals 225 vs 296

## last 13 weeks (62 nights)
- armed nights: engine 29 (47%), old-build model 35 (56%); newly armed nights 6; counted stops per night (mean over all nights) engine 2.65, old 3.26 (+0.61); mean extra counted stops per night where one is added 1.19
- third-stop time on nights armed in both: the old build arms 14 minutes EARLIER on average (median 0; 8 of 29 nights earlier, none later by construction)
- entries dropped per armed night: engine 5.3, old 5.6; halved engine 2.9, old 2.2
- chain pair value (sign): engine +93448, old-build counts +52706 (change -40742); dropped totals 153 vs 195

READING (chain, sign only, upper bound on the extra counts): if KO-FIB and KO-FADE run the old exit structure at the open, the pair arms more often and earlier, drops more entries, and its chain value moves as shown above; the exact answer needs the engine with KO-FIB / KO-FADE in the "no half, no lock" form (requested from EX-GATE).
CAVEAT ADDED AFTER DRAFT23 0b4j (W-OPS): the build is a TIME stamp (v114 7-8 Dec, v116 9 Dec, v119 early 10 Dec, v124 NY 10 Dec, v142 11 Dec). If the live strategy was UPDATED through the week and every book carries the v142+ exit mix at the Sunday open (v160 = v153 exit words + cap, clip, pair), the old-build scenario above does not apply and the engine counts stand. It remains the risk case for books with no v142 trade last week (kolnb09: none; KO-FADE: 1; KO-V3B16: none) and for any book the v160 install does not move to the v142+ exit structure. The relay's answer to 35b decides which case holds.
