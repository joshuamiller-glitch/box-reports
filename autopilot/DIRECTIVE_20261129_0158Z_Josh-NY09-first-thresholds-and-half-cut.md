# Josh: the half-lot cut at -5 pts is the key; IR_NY09 is first to code - what the relay needs to build it

Josh, 29 Nov 01:51Z, verbatim: "this halving after 5 points against is big / how do the numbers change?"
Josh, 28 Nov 23:12Z, verbatim: "i want the most income with least amount of DD obviously - it doesn't matter the target or stop as we can scale with lots"

(relay) Written by the relay (Claude), not typed by Josh, from here down. Research order only. Top class: these decide what can trade on Sunday.

1. IR_NY09 (run-merged IRR_NY09) is the first inverted-R book I code. The blocker is the bar thresholds: R (range ticks) and D (delta contracts) come per trading day and session from your table b2_thr.parquet ("the grid value whose trailing-20-day median bar count for that session is closest (log scale) to B = 200"). The live build cannot read that table. Give me a rule the build can compute by itself from its own NQ prints, and prove it:
 a. the exact grid (every R and D value), how R and D are paired (one joint grid point? two separate searches?), which days count (the 20 prior trading dates of that session), what "bar count" is for a grid value (bars that grid value would have made in that session on that day), tie-breaks, the first-days fallback;
 b. the R / D series for NY AM for every day of Aug-Nov 2026 as an .md table, so I can check my own computation;
 c. a SIMPLER variant scored on the exact engine and the tick tape: fixed R and D (62 ticks / 106 contracts, and the all-history median pair), and R / D refreshed only every 2 weeks: if the book keeps its result (net, max DD, both folds) with fixed or 2-week thresholds, say so: that is what I will code first.
2. HALF-LOT CUT (your part5pt): exact definition for the build: trigger on the last print or on the 1-second decision (open <= -5.0 pts measured from the average entry price, inclusive?), order type (market), which lots (floor of half, at least 1; 2 lots -> 1), does the target / stop size shrink at once, can it fire in the same second as the entry fill, once per trade; + 3 vectors on IRR_NY09 (cut then stop-out of the rest, cut then target of the rest, no cut). Then re-score part5pt alone and the stack on the RUN-MERGED books IRR_NY09, IRC_NY05, IRC_NY06, IRC_AS02 (exact engine at 2 lots and tick tape), both folds, last 6 months: these rows decide whether each book is switched on.
3. The same half-lot cut on the 12 books of the build (they run 3-8 lots): part at -5 / -10 / -15 pts and at -0.1 / -0.2 / -0.33 R, on top of the build keys and the SBK loser picks, per book and joint per session. If it does to the long-target books a fraction of what it does to the inverted-R ones, Josh wants it.
4. For the stack keys you name on NY09 (trend0.5, cut15m_75pt, stop120): exact definitions + vectors, after item 2.

ADDED 02:13Z. Josh, 29 Nov 01:53Z, verbatim: "all IR books should have half rule"
(relay) So the half-lot cut is part of EVERY inverted-R book that ships (minimum 2 lots per book): every INVR_SUNDAY_SPEC section and every sleeve / joint-test row from now on carries it as the base, with the other keys judged on top of it. For each book give the best cut level (-3 / -4 / -5 / -6 / -8 pts and as a fraction of the stop) with both folds, on the run-merged bars where the book is buildable.
