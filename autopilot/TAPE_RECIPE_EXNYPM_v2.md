# TAPE_RECIPE_EXNYPM_v2: ten tape readings for the NYPM cut_half model (EX-NYPM, 13 Dec 2026; replaces v1, v1 stays as written)
For relay order 1035Z: the strategy codes these ten readings for the first weekly update. All definitions below are exactly what the research code does (code/ex_nypm_bundle/tape2.py) and what the parity files reproduce.

## Print fields and clock
Each print: ts (integer ns, UTC, exchange timestamp), px4 (price in quarter points; price = px4 / 4), sz (contracts), side (+1 buy aggressor, -1 sell aggressor). Prints are taken in ts order; ties keep arrival order. Look-back needed: 300 s before D (the strategy keeps 30 minutes: enough).
- Fill print: the first print with ts >= entry time (entry second x 10^9 ns).
- Decision instant D = fill print ts + step x 10^9 ns, step in {60, 180, 600} (the model acts only at these three steps, once per trade, first step above the threshold).
- Window(w): prints with D - w x 10^9 < ts <= D, i.e. the interval (D - w, D]: OPEN at the start, CLOSED at D. A print stamped exactly D is in; a print stamped exactly D - w is out.
- s = trade side (+1 long, -1 short). signed(w) = s x sum(sz x side) over Window(w).

## The ten readings (input names, in this order after the 30 in-trade inputs)
| # | name | definition | unit | window | empty / missing |
|---|---|---|---|---|---|
| 1 | TX_sv10 | signed(10) | contracts | (D-10 s, D] | no prints: 0 |
| 2 | TX_sv30 | signed(30) | contracts | (D-30 s, D] | 0 |
| 3 | TX_sv60 | signed(60) | contracts | (D-60 s, D] | 0 |
| 4 | TX_sv180 | signed(180) | contracts | (D-180 s, D] | 0 |
| 5 | TX_volratio30 | v30 / max(vprev, 1); v30 = sum(sz) in (D-30 s, D]; vprev = sum(sz) in (D-300 s, D-30 s] / 270 x 30 | ratio | both windows as written | no prints in (D-30 s, D]: 0; vprev below 1: divide by 1 |
| 6 | TX_n30 | number of prints in (D-30 s, D] | count | (D-30 s, D] | 0 |
| 7 | TX_max30 | largest sz in (D-30 s, D] | contracts | (D-30 s, D] | 0 |
| 8 | TX_absorb60 | signed(60) / (mv + 0.25); mv = abs(px4 of the LAST print in (D-60 s, D] - px4 of the FIRST print in it) / 4 | contracts per point | (D-60 s, D] | no prints: mv = 0, so signed(60)/0.25 = 0 |
| 9 | TX_sweep30 | s x sum(sz x side) over prints with sz >= 10 in (D-30 s, D] | contracts | (D-30 s, D] | 0 |
| 10 | TX_sv30_share | signed(30) / max(v30, 1) | fraction in [-1, 1] | (D-30 s, D] | 0 |
First/last = by ts order inside the window. No minimum number of prints is required: one print is enough; zero prints gives the empty value above. No print filtering (all trade prints of the outright, any size). If no fill print exists (no print at or after the entry time) all ten are missing: feed 0 for every one (the model treats missing as 0 for every member).

## Raw ingredients and parity
- TAPE_RECIPE_PARITY_INGREDIENTS_EXNYPM_v2.csv: for each of the 14 parity cases (7 NYPM, 7 NYAM; steps 60 / 180 / 600), the fill print ts, D, and for the windows 10 / 30 / 60 / 180 / 300 s the print count, buy volume, sell volume, signed large-print volume (sz >= 10), max sz, first and last px4 and their ts, the prior 270 s volume, and the ten store values.
- TAPE_RECIPE_RAW_PRINTS_EXNYPM_v2.csv: the raw prints (case, ts, px4, sz, side, D_ns, trade_side) of 3 cases (cases 2, 4 and 6 of the parity file; 4,096 prints, every print in (D-300 s, D]). Recomputing the ten readings from this CSV alone reproduces the store values: max abs difference 8.3e-17 / 2.8e-17 / 0.0 (script code/ex_nypm_bundle/tape_v2.py). Suggested tolerance 1e-9.
- TAPE_RECIPE_PARITY_EXNYPM_v1.csv: the original 14 cases, reference loops vs store, max difference 0.0.

## Where it is used
NYPM cut_half only (bundle_allsession_ny_v7): the 3-seed tape classifier, 40 inputs = the 30 in-trade inputs + these ten. NYAM tape variants read nothing; no other set uses these readings.
