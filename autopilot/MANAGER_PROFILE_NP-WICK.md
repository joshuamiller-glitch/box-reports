# MANAGER PROFILE: NP-WICK (NY PM; id NP_WICK_60; stop and target set PER TRADE from the signal bar (the 0235Z table row: stop 26.5, target 63, plan 4 lots; cap lots = plan 4, since the cap is at least 4 for any stop up to 125 points)
EX-NYPM, 12 Dec 2026, DRAFT. Research only.

WHAT THE BOX HAS: nothing to describe it with. NP-WICK has NO trade in the public live file (0 trades 23 Nov - 11 Dec), no event file, and no path file (no per-second path table: the stop and target are per-trade from the signal bar, so a path file needs the book's signal times, sides, stops and targets, none of which is on the box: relay handover: 'no event files for LO-IMB / NP-WICK / NY-RSI'). So every decision below is a RULE OF SHAPE, not a number read from paths, and is marked so.

HOW A PATH FILE COULD BE BUILT (ask): (1) EX-GATE's exact engine already runs the 22 books on the tick tape: if NP-WICK is among the 22 books of his real book, his K10 trade list carries entry time, side, stop, target and lots: I then build the per-second path from the prints the same way as for the other books (entry-to-bell, fav array) in about 30 minutes and regenerate this page with path tables; (2) failing that, the relay's strategy log of NP-WICK signals (time, side, stop in points, target in points) for any period is enough.

THE SEVEN DECISIONS (shape; no path numbers; the relay's a-priori T3 rule: a book whose target is at least 2 x its stop (63 / 26.5 = 2.4) is a RUNNER BOOK and gets nothing in the trade except its own keys):
1. PROOF OF LIFE: none beyond the book's own keys (a runner book is 'wrong more often than right' by design; a proof-of-life cut would cut the runners that start slowly: not tested: no paths).
2. FIRST PROFIT: none by this profile (the live manager's partial at T/2 stays as live).
3. STOP AFTER FIRST PROFIT: the live manager's rules stay (winner lock, half stop).
4. RUNNER: the book's own keys.
5. TURN-AGAINST EXIT: none added (no data to separate on).
6. GIVEBACK: the live manager's giveback items stay.
7. NEVER: never add to a loser; never a moment without a stop order; the cap (plan 4 lots) and the live guard stay as the floor.
SO: 'cap = plan; live manager unchanged' until a path file exists; nothing in this profile is a number from data.
