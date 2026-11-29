# Josh: inverted-R trades need time - stop taking entries close to the bell, or let them carry through it?

Josh, 29 Nov 03:22Z, verbatim: "if they need time are we not taking ones close to bell or letting them
carry though?"

(relay) Written by the relay (Claude), not typed by Josh, from here down. Research order only. Context: your IRM finding that the inverted-R winners need room and that most losing dollars are trades still under water at the session bell, not full stops. Check the bookkeeping of every row with the trade-count check before posting.

On every ranked / buildable inverted-R book (IRR_NY09, IRC_NY05, IRC_NY06, IRC_AS02 first; then the record-level ranked list), tick tape and exact engine, both folds, last 6 months, income after slippage / max DD first:
1. WHERE THE BELL LOSSES COME FROM: P&L by minutes-to-bell at entry (last 5 / 10 / 15 / 30 / 45 / 60 / 90 min and earlier): trades, win rate, bell exits at a loss (n and $), income. And the book's time-to-target curve (p50 / p75 / p90 / p95).
2. NO LATE ENTRIES: no entry in the last N minutes of the session, N = 10 / 15 / 30 / 45 / 60 / 90, and N set from the book's own winners (expanding p75 / p90 / p95 of time-to-target, as the late-entry rule of the build); half lots instead of no entry as a second row.
3. CARRY THROUGH THE BELL: do not flatten at the session bell; the open trade keeps its target and stop into the next session (Asia -> London, London -> NY AM, NY AM -> NY PM) with (a) no time limit until the next bell, (b) a carry limit of 30 / 60 / 120 minutes past the bell, (c) carry only when under water by less than 25 / 50 pts, (d) carry with the stop tightened to 75 / 100 pts at the bell. NY PM: no carry past 16:00 ET (Josh trades intraday only: nothing held into the 17:00 halt). Report what the carried trades did (how many reached target, how many stopped, worst).
4. BOTH: no late entries + carry of what is still open.
5. The same two questions for the build's 12 books are already answered in part by the late-entry rule (late50 / late75) and the session-end tests of 27 Nov: one line saying whether carry-through was ever positive for any of them, per book.
Name the best rule per book, plainly, with its price; if neither helps a book say so.
