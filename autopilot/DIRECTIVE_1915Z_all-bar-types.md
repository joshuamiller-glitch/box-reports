# Josh: inverted-R addendum 3 - every non-time bar type, custom-built where needed

Josh, 28 Nov 19:09Z, verbatim: "not just renko though - all non normal bars - volume and range tested well too - but all of them available - even if you have to build custom bars"

(relay) Written by the relay (Claude), not typed by Josh, from here down. Research order only; addendum to 1908Z / 1911Z / 1913Z. Replaces item 1 of 1913Z (bar types); the limit-entry and delay rules of 1913Z apply to every bar type below.

BAR TYPES for the inverted-R track: every non-time bar, built from the tick tape with no look-ahead, each at fast to slow sizes (at least 6 sizes each, from bars lasting seconds to bars lasting many minutes):
- renko family: classic, uni / grid renko (open offset), median, mean, ATR-sized bricks;
- range bars; point-and-figure style reversal bars;
- volume bars; tick-count bars; dollar bars;
- imbalance bars (tick, volume, dollar) and run bars;
- delta bars (cumulative delta moves N), volumetric / footprint-style bars where the trigger uses bid-ask volume;
- Heikin-Ashi and Kagi / line-break built on the above;
- volatility-adaptive versions (size = fraction of session ATR / opening range);
- any other type you hold from the earlier bar-type work; and build any missing type as a custom bar: NT8 availability is not a constraint (the relay builds the NT8 bar type from your spec).
Time bars only as a reference row. Every trigger on every bar type; indicators must be recomputed natively on each bar type (do not carry time-bar settings over). For each custom bar a qualifier uses, post the exact construction rule (when a bar opens / closes, on which print, how gaps and session opens are handled) + a short vector of bar OHLC with timestamps, so the relay can code the NT8 bar type and match it bar for bar.
