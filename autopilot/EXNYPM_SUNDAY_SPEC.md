# EXNYPM Sunday-set spec for EX-GATE's exact run (N1 / N2 / N3 / N4) — research only, written 12 Dec

Source of my table: per-trade EX-FIT path files (exact trade lists, one position per book as in the lists, NO re-entry), tape level, bare bracket per book, lots = live base lots (public file mode). Scripts: autopilot/EXNYPM_sunday3 (sunday3.py), EXNYPM_uni_an.py; lines autopilot/EXNYPM_uniform_session_lines.txt and EXNYPM_uniform_book_lines.txt.

## Per-book inputs (R = stop, T = target in NQ points; plan = live base lots)
| book | R | T | plan lots | T/6 mark | T/3 mark | bad-start level R/3 |
|---|---|---|---|---|---|---|
| NY-NODE | 90 | 30 | 18 | 5.0 | 10.0 | 30.0 |
| NY-FIB | 120 | 120 | 6 | 20.0 | 40.0 | 40.0 |
| NMC01 | 120 | 60 | 12 | 10.0 | 20.0 | 40.0 |
| NY-EMA | 80 | 40 | 6 | 6.7 | 13.3 | 26.7 |
| NMA04 | 60 | 40 | 3 | 6.7 | 13.3 | 20.0 |
| NY-OFI | 60 | 60 | 3 | 10.0 | 20.0 | 20.0 |
| NY-BOLL | 120 | 60 | 6 | 10.0 | 20.0 | 40.0 |
| NK2 | 120 | 40 | 3 | 6.7 | 13.3 | 40.0 |
| NP-DELTA | 60 | 60 | 18 | 10.0 | 20.0 | 20.0 |
| NP-DOW | 40 | 40 | 6 | 6.7 | 13.3 | 13.3 |
| NP-BOND | 60 | 60 | 4 | 10.0 | 20.0 | 20.0 |
| NPA04 | 25 | 25 | 2 | 4.2 | 8.3 | 8.3 |
(R / T are the path-file meta stop / tgt; V2pnf nominal T 45 not in the NY sets.)

## Entry (first clip) and the add
* Fast-market clip factor f = min(1, max(1/3, 0.5 * R / range)); range = high - low of all NQ prints from the START of the completed 1-minute bar before the entry minute up to the entry second (the completed minute plus the forming bar so far).
* N1 / N3 / N4 (HALF-FIRST): first clip = max(1, round(plan * min(0.5, f))) lots (never above plan). One add of the remaining (plan - first) lots AT THE T/6 MARK: the add fills at the mark price (open profit = T/6) the first time the best open profit reaches T/6.
* N2 (THIRDS): first clip = max(1, round(plan * min(1/3, f))); the rest split in two: a1 = floor(rest/2) added at the T/6 mark, a2 = rest - a1 added at the T/3 mark. Second add only if the first add was made.
* BAD START: no first add (and no second add in N2) if the worst open profit before the T/6 mark was against the trade by >= R/3 (column above). The add is simply not made, the first clip stays.
* No pullback logic (pullback arm OFF). No strength route needed (the add is AT the mark).

## Stops, partial, rule 5 (all four sets, applied to the whole position)
* Initial stop = -R from entry; target T.
* Rule 5: once best >= T/3, stop no worse than entry - R/2.
* Partial: first time open profit >= T/2, sell HALF of what remains (all groups pro rata) at that price - 1 tick; stop to entry (never worse than 0) on the rest. The target stays.
* Fast cut (v150 form): OFF in N1-N4 (uniform sets).

## The checklist REDUCES (N1-N3), OFF in N4
* Reads (my table approximates them from the path columns; use the live read definitions in the engine): thesis (best >= T/6 and open profit <= 0), tape (d60 against >= 10 % of 6 x vol10), other markets (ES and YM both >= 1 bp against), location (best >= T/3 and an obstacle within max(2, 5 % of T)), energy (best >= T/6 and no new best for M/4 min), context (er30 >= 0.4 and the last 60 s against), clock (minutes left < share still to go x M), giving-back (best >= T/2 and a third of it given back); M = the book's pace (NY-NODE 4.2, NY-OFI 9.5, NP-DELTA 25.8, NY-FIB 10, NMC01 19, NK2 12, NP-DOW 13.2, NMA04 8.6, NP-BOND 41, NPA04 7, NY-BOLL 15.7, NY-EMA 6.5 minutes). Structure read NOT in my table.
* Count rule, evaluated from 60 s after the fill, ONCE per trade: OUT = best < T/3 and losing with >= 2 reads, or T/3 <= best < T/2 with >= 3 reads; TAKE = best >= T/2, in profit, >= 2 reads. At the first OUT or TAKE: sell HALF of what remains at market (- 1 tick) once; the rest keeps its stop and every other rule; a TAKE reduction (or any reduction made in profit) COUNTS AS THE PARTIAL (stop to entry on the rest, no second partial). (1-lot positions: stop to open profit - R/4 instead: not modelled in my table, fractional lots are allowed there.)
* The thesis read is not a strong read (only matters for the tighten, not modelled); a repeated tighten does nothing.

## The guard (N1, N2, N4: on in NY AM and NY PM; N3: on in NY PM only)
* Session groups: NY AM books {NY-NODE, NY-FIB, NMC01, NY-EMA, NMA04, NY-OFI, NY-BOLL, NK2}; NY PM books {NP-DELTA, NP-DOW, NP-BOND, NPA04}; per ET trading day.
* STRAIGHT exit = a stop exit with loss >= 75 % of the book's R on a trade whose best open profit never reached T/6. (My table uses the BARE bracket outcome of each path as the straight flag; the engine should use the exit of the managed position.)
* After a straight exit: (a) that BOOK takes no new entry for the rest of the session; (b) NO BOOK of the same session group takes a new entry on the SAME SIDE for 30 minutes (each new straight exit restarts the 30 minutes). The 30-minute block and the book stand-down are one rule here (v148 hooks: stand-down = rest of session, same-side block = 30 min; use the engine's v148 keys with these two values).
* Entries are REMOVED (no replacement entry is taken); in the live chain the freed book would take its next signal.

## What my table does NOT model (EX-GATE's exact run will)
* re-entry after an early exit (path files have none); order slippage beyond 1 tick; the real fills of the add; 1-lot stop pull-in; structure read; lots rounded: my table allows fractional lots after the half sells; fees 4.84 per lot opened.

## The four sets
* N1 = half-first at the mark + bad start R/3 + clip + checklist reduce + guard (AM and PM) + fast cut OFF.
* N2 = N1 with THIRDS (marks T/6 and T/3).
* N3 = N1 without the guard in NY AM only (guard on in NY PM).
* N4 = N1 with the checklist OFF (reference).
