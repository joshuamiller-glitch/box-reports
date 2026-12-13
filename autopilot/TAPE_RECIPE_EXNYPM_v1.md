# TAPE_RECIPE_EXNYPM_v1: ten tape readings for the NYPM cut_half challenger (EX-NYPM, 13 Dec 2026)
RESEARCH ARTEFACT ONLY. No bundle, no manifest, nothing for the first-night path. The question for the relay: can the strategy compute these ten readings from its own print feed at the pre-half grid steps (60, 180, 600 s after the fill)?

## Print fields the live feed must provide (one row per trade print, nanosecond order)
- ts: exchange timestamp of the print, integer nanoseconds (UTC)
- px4: price in quarter-point units (price in points = px4 / 4)
- sz: size in contracts (integer)
- side: aggressor sign, +1 buy aggressor, -1 sell aggressor
Prints are the NQ front-month outright trade prints; the store is the same one the live sidecar uses for the price inputs (/mnt/l2/l2vast/_nightly/trades_all/<day>.parquet in research: ts, px, sz, side, iid).

## Definitions (all computed at decision time D)
- Fill print: the first print with ts >= entry time (entry second x 1e9 ns). D = fill print ts + step x 1e9 ns, step in {60, 180, 600}.
- Window(sec) = prints with D - sec x 1e9 < ts <= D (open at the start, closed at D). A print with ts exactly D is in.
- s = trade side (+1 long, -1 short). signed(sec) = s x sum(sz x side) over Window(sec).
1. TX_sv10 = signed(10); 2. TX_sv30 = signed(30); 3. TX_sv60 = signed(60); 4. TX_sv180 = signed(180) (contracts, positive = flow in the trade's direction).
5. TX_volratio30 = v30 / max(vprev, 1), v30 = sum(sz) over Window(30); vprev = sum(sz) over prints with D-300 s < ts <= D-30 s, divided by 270 and multiplied by 30 (the 30 s volume the prior 270 s would imply).
6. TX_n30 = number of prints in Window(30).
7. TX_max30 = largest sz in Window(30), 0 if none.
8. TX_absorb60 = signed(60) / (mv + 0.25), mv = |last print price - first print price| in points over Window(60) (0 if no prints). Positive large = lots of flow with little price movement.
9. TX_sweep30 = s x sum(sz x side) over the prints in Window(30) with sz >= 10 (large-print flow in the trade's direction).
10. TX_sv30_share = signed(30) / max(v30, 1).
Units: contracts for 1-4, 7, 9; counts for 6; ratios for 5, 10; contracts per point for 8.

## Missing data
No prints in a window: sums = 0, max = 0, volratio = 0 (v30 = 0), share = 0, absorb = 0. No fill print found (no print at or after the entry time on that day's file): all ten are missing and the model input is 0 (missing = 0 for every member). Features are computed on the print stream as received; no filtering of print types.

## Parity
TAPE_RECIPE_PARITY_EXNYPM_v1.csv (top level): 14 cases (7 NYPM, 7 NYAM; steps 60 / 180 / 600), each with the day, entry_ns, step, side, fill print ts, D, and for each of the ten readings the independent reference (plain loops over the raw prints) and the research-store value. Maximum absolute difference 0.0 (tolerance suggested 1e-9; all values are exact in float64). Script: code/ex_nypm_bundle/tape_parity.py; feature code: tape2.py.

## Where the readings help (exact K10, EX-GATE K15 replay in EXGATE_REPLAY_NYPM_TX_challengers_v1.txt)
NYPM cut_half with the readings: LOW +32.9k / +28.0k / +3.2k / -4.8k over 2026 / 32w / 13w / 8w against +14.7k / +21.3k / +8.6k / -6.9k without them (K15, rolling-month models). The readings lift 2026 and 32w, give back about 5k of the 13w gain and leave 8w negative: a weekly lead, not a seat.
