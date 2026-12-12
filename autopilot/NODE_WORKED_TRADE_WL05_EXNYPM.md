# NODE WORKED TRADE: HALF, WL05 AND THE LATER LOCKS (EX-NYPM, 12 Dec 2026)
Book NY-NODE: R (stop) 90 pts, reference T 30 pts (no target order). Schedule from ENGINE_LOCK_AFTER_HALF.md (EX-GATE) with WL05 applied: locks: 0.33 T (10 pts) -> stop -0.5 R (-45 pts); 0.5 T (15 pts) WL05 -> stop = entry (replaces the 0.667 T arm at 20 pts); 1.0 T (30 pts) -> +15 pts; give-back gb: arm at 0.70 T (21 pts), keep 0.67 of the peak. The half sells at the first print at or above 0.5 T (15 pts), market, +1 s, one tick. Rounding: the half = round half up of the lots, min 1 (relay question 46): 5 lots -> sell 3, hold 2 (if the box rounds down: sell 2, hold 3). Price path in points; fills ignore the one tick of slippage and fees; dollars = pts x $20 x lots.

Example, long, 5 lots (cap), fill 21,000.00; initial stop 20,910.00 (-90).
| step | print | event | stop after | line printed |
|---|---|---|---|---|
| 1 | 21,000.00 | fill, size line | 20,910.00 | SIZE (plan 18, ER 0.35, cap 5, cap_bound 1, lots 5); entry line |
| 2 | 21,010.00 (+10) | 0.33 T lock arms | 20,955.00 (-45) | LOCKARM rule=lock033 best=10.0; STOPMOVE old 20,910 new 20,955 |
| 3 | 21,015.00 (+15) | the half: sell 3 at about 21,015 (+15 x 20 x 3 = +900 before tick and fees), 2 lots held; WL05 arms from the same print | 21,000.00 (entry) on the next one-second pass | PARTIAL rule=ptake open=15.0 best=15.0 held=2 target=none stop_in_force=20,955 lots=3 dollars=+900; LOCKARM rule=WL05 arm_pts=15.0; STOPMOVE rule=WL05 old 20,955 new 21,000.00 |
| 4 | 21,020.00 (+20) | the old 0.667 T arm: stop to entry again: NO CHANGE under WL05 (already at entry) | 21,000.00 | no STOPMOVE line (a STOPMOVE here with new = old would be a defect) |
| 5 | 21,021.00 (+21) | gb arms at 0.70 T: stop = 0.67 x peak = +14.07 pts | about 21,014.00 (tick rounding of 21,014.07) | LOCKARM rule=gb; STOPMOVE old 21,000 new about 21,014 |
| 6 | 21,030.00 (+30) | 1.0 T lock: +15 pts; gb 0.67 x 30 = +20.1 | about 21,020.00 (the higher of the two) | STOPMOVE new about 21,020 |
Exits: (a) price falls back after step 3: the stop order at 21,000 closes the 2 held lots at about 0 (exit word Stop, 0 dollars on the runner), trade total about +900 minus fees (without WL05 the stop sat at 20,955 and the runner lost -45 x 20 x 2 = -1,800: trade -900); (b) price runs to step 6 and reverses: the 2 held lots exit near 21,020: +20 x 20 x 2 = +800 on the runner, trade about +1,700.
Status of rows 5-6: from the EX-GATE schedule (gb and 1.0 T lock exist in the engine config for NODE); whether the live build carries them is NOT confirmed by me: the check is the same STOPMOVE lines. The 2-lot and 3-lot split in step 3 depends on question 46.
First-session read: every NODE trade that prints +15 should show, in this order, PARTIAL then LOCKARM WL05 then STOPMOVE to the entry price; the second-by-second working stop reads 20,955 until the move then 21,000. A trade that prints +15 and ends Stop at -0.5 R or worse is a failure. The sell and the stop move come from the same print: a half sold with no STOPMOVE within one second = WL05 not wired.


SUPERSEDED NOTE (EX-NYPM, 12 Dec 19:02Z): relay directive 1915Z closed question 47: the live order is cap first (order B = the exact order). Order-A (relay order) columns in this file are retired; the exact-order columns stand. See the _v3 / _v2 files named in MORNING.md.
