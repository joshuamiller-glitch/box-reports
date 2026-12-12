# NY NEXT CANDIDATES, ranked by evidence (EX-NYPM, 12 Dec 2026). All dollar numbers are path tape, NOT exact (my lots about 2x the exact set). Delta = worst day / max DD vs the flat-cap ladder at equal income (+ = better). Windows 12M | last 13 weeks | six weeks.

All five are SHADOW-FIRST. Nothing here is a live change. Nothing below is confirmed by the exact engine: the exact rows hold items 1-5 only (no guard, no fast cut, no session rules).

| # | Candidate | Evidence type | Numbers | What the shadow log would show | When readable |
|---|---|---|---|---|---|
| 1 | After the 2nd full stop of the session, only books not yet stopped may enter (AM and PM, one rule) | path only | AM +0.3k/+27.5k, +2.0k/+11.7k, +10.0k/+14.2k (53 mornings 12M); PM +3.2k/+28.6k, +10.0k/+2.0k, +15.6k/+11.6k (8 afternoons, 2 in 13 weeks); income AM -0.4%, PM +5.8% | would_apply count, would_block entries and their dollars (NY_SHADOW_FLAG_ONLY_UNSTOPPED.md) | week 2 read: about 1 in 5 mornings arms it, so a few would_block lines; a verdict needs 6+ weeks |
| 2 | Guard ON for NY PM (stand a book down after a full stop that never reached T/6) | path only; the live default is OFF outside AM | PM off vs on: -9.0k/+10.3k, -5.0k/-15.1k, -10.8k/-18.7k (guard earns its place recently; 12M drawdown the one exception); income higher with it on in 13 weeks (184.9k vs 159.8k) | per PM full stop: did it reach T/6 (yes/no), later same-book entries that day with their results | week 2: a handful of PM full stops; 4-6 weeks for a read |
| 3 | Fast cut (20 s) OFF on NY PM (removes a live protection) | path only | off: +6.4k/+45.0k, +5.5k/+2.3k, +8.8k/+7.2k, income +12% (12M); AM also below the line (12M +24.3k DD) | per PM trade the fast cut fires on: exit pts vs the pts it would have had held (needs the path file) | week 2 for counts, 4+ weeks for dollars; shadow only (removal of protection) |
| 4 | Partial OFF on NY PM (N3 shadow) | path only | off: +8.1k/+52.2k, +6.3k/-5.6k, +21.5k/+28.7k, income +27% (12M): costs drawdown but buys income on PM; the AM partial earns its place in all windows | per PM trade the partial sells: half-size result vs full-hold result | 4+ weeks |
| 5 | NY-NODE window 09:30-10:00 ET and max 5 entries: KEEP (not a candidate to remove) | path only; exact engine does not hold it | off: -7.8k/-26.6k (13 weeks), -10.3k/-42.3k (six weeks), +1.0k/+3.8k (12M, on the line) | already live; log entries refused by window / by cap | week 2 |

Ranking by evidence: 1 (positive in all windows on both sessions, no income cost) > 2 (positive recently, mixed at 12M) > 3 (consistent sign, but a protection removal and large income move) > 4 (a trade-off) > 5 (not a change).

What is exact: nothing in this list. What the exact engine says on the neighbours: cap = the only confirmed lever; half stop on identical entries is a gain, its 12M cost is the 413 extra re-entries (EX-NYPM HALF STOP vs EXACT NY AM block).
