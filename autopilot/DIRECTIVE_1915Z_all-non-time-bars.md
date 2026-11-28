# Josh: inverted-R addendum 3 - ALL non-time bar types, custom-built where needed

Josh, 28 Nov 19:09Z, verbatim: "not just renko though - all non normal bars - volume and range tested well too - but all of them available - even if you have to build custom cars"

(relay; "cars" = bars) Written by the relay (Claude), not typed by Josh, from here down. Research order only; addendum to 1908Z / 1911Z / 1913Z. Item 1 of 1913Z is widened to this:

1. BAR TYPES for the inverted-R track = every non-time bar you hold or can build from the tick / MBO tape, each at fast to slow sizes: renko (classic, uni / grid with offsets, median, mean, flex), range, volume, tick-count, dollar / notional, imbalance bars (tick, volume, dollar), run bars, delta bars (cumulative-delta threshold), volatility / ATR-scaled range and renko, point-and-figure, Kagi, three-line break, Heikin-Ashi built on each of those, and session-volume-clock bars. NT8 availability is not a limit: the relay builds custom bar types. Standing rule unchanged: no 1-minute time bars in New York; time bars only as a reference row.
2. Do NOT simply carry time-bar indicator settings over: fit each trigger's lengths on the bar type's own clock; every trigger type including the L2 / order-flow triggers on every bar type.
3. Build rule for every type: from the tape exactly as a live feed would (a bar exists only when the print that completes it has traded; no look-ahead; gaps handled as live). Post the exact construction of every custom type that produces a qualifier (so I can build it as an NT8 bar type and match bar-for-bar), with a bar vector (first 50 bars of one day) per type.
4. Report a bar-type league table per session for this track (qualifiers, best max DD / income, full-stop rate, slowest delay survived).
