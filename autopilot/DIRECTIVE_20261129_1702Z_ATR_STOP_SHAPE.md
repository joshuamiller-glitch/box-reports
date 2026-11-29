# Order 1702Z 29 Nov: add the ATR-stop bracket shape to the book factory (research only; adds to 1658Z)
Josh, 16:56Z today (verbatim): "what was common with Maxalgo was 10 or 20pt target with a 300-400% ATR stop"
The rest is written by the relay (Claude), not typed by Josh.

(relay) Add to the 1658Z book factory, in the SEARCH itself (not only on books that already passed):
1. Bracket shape "fixed target + ATR stop": target 10 and 20 pt (also 8, 12, 15, 25), stop = k x ATR at the signal bar, fixed for the trade, k = 2, 2.5, 3, 3.5, 4, 5. ATR variants, each scored: (a) ATR(14) of the book's own bar row (Wilder), (b) ATR(14) of 1-minute bars, (c) ATR(14) of 5-minute bars; say which one carries the result. Report the stop in points it produced (median, p5, p95) so it can be compared with the fixed 60-200 pt stops.
2. Compare like with like on the same cells: fixed stop 100 / 150 vs k x ATR stop at the same target: income, max DD, full stops per 100, largest loss, later months; and whether the ATR stop makes the result less dependent on the volatility regime (2023 quiet vs late-2026 busy: show income and stops per year).
3. Same acceptance rules as 1658Z (clean pick at both cuts, buildable on run-merged prints, exact engine alone and joint, plateau across k and target).
4. Your earlier exact rows found a 6 x 1-minute-ATR stop HURT NY09 as an add-on protection rule; that was a tighter stop bolted onto a 4-pt-target book. This order is different: the ATR stop is part of the book's own bracket from the search, with 10-20 pt targets. Say plainly if the conclusion is the same anyway.
Label every number exact-engine / tick-tape / in-sample / forward.
