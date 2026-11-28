# Josh: a tiny target should fill within a certain time or the trade is pulled

Josh, 28 Nov 21:49Z, verbatim: "do you think with a tiny target it should happen within a certain time or be pulled? is that in the testing?"

(relay) Written by the relay (Claude), not typed by Josh, from here down. Research order only; sharpens the time rules of 1908Z item 3 (time scratch / hard time stop) for every inverted-R candidate and the five live inverted-R books.

1. MEASURE FIRST, per book: the distribution of time from entry to target for the winners (p50, p75, p90, p95), and the survival curve: for a trade still open after t (30 s, 1, 2, 5, 10, 15, 30, 60 min; and after N bars of its own bar type), the chance it still reaches the target, the chance it ends at the full stop, and its expected $ from there. Also by open P&L at time t (above entry / under water by less than 25% of the stop / more).
2. THE RULE, set from the book's OWN winners (expanding window, no look-ahead, like the late-entry rule): if the target has not filled by the p75 / p90 / p95 of past winners' time-to-target: (a) exit at market; (b) move the target to entry (scratch when offered) and tighten the stop to the worst excursion so far; (c) exit only if under water, else give it one more window; (d) the same counted in bars instead of minutes. Fixed-minute versions (2, 5, 10, 15, 30 min) as reference rows.
3. Report per book: full stops per 100 trades, average loss of the pulled trades, income after slippage (own column), max DD, and what the pulled trades WOULD have done if left alone (so we see what the rule gives up). Pick by fewest full stops first, then max DD, then income; in the stack with the screens exit and trailing.
4. Entry orders too: an unfilled limit / stop-limit entry is cancelled after N seconds or N bars (already in 1913Z): report the best N per book from the same kind of curve (value of a fill by how late it comes).
