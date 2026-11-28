# Josh: inverted-R addendum 7 - one inverted-R book in Sunday's build

Josh, 28 Nov 19:13Z, verbatim: "goal is to have one going for sunday - we have time - included in next build"

(relay) Written by the relay (Claude), not typed by Josh, from here down. Research order only; addendum to 1908Z-1921Z. The research is not cut short for the date: waves 2 and 3 continue after.

DEADLINE PATH for ONE book in the Sunday build (Globex opens 23:00Z Sunday 29 Nov; the relay needs time to code and match):
1. By 06:00Z Sunday: from wave 1 (+ whatever of wave 2 is done) name the best inverted-R candidate per session and the single best overall, chosen: fewest full stops per 100 trades, then max DD, then income after slippage; it must be positive after slippage in both folds and in the last 6 months, survive at least a 150 ms delay with trade-through fills, and improve (or not worsen) the session mix's max DD when added to the build's mix at its tested size. Prefer a book on a bar type the build already has (the relay's build holds tick / range / renko-type bars from the live books) if two are close: say so.
2. For that book post AT ONCE, in one page (INVR_SUNDAY_SPEC.md): entry trigger and every parameter; bar construction rule; order type with offsets and cancel rule; bracket; every management key with exact definitions and order of evaluation; lots and how it scales; session window; warm-up needed; and MATCH VECTORS: 10 trades incl. 2 managed losers, 1 full stop if any, 1 missed (unfilled) signal, with per-second or per-print state, plus 200 consecutive bars of the bar type with timestamps.
3. Then its scorecard: the full table of 1908Z item 4 with the slippage columns of 1921Z, and what it does to its session's mix in the build.
4. If no candidate meets the bar by 06:00Z Sunday, post the nearest one with exactly what it fails, and keep going: the relay will code it switched OFF so it is ready.
