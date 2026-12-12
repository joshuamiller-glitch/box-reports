# NY WEEK-2 READ v2 (EX-NYPM, 12 Dec 2026; after EX-LON's audit). Research only. How the first live NY AM sessions (Monday 14 Dec 14:30 UTC onward) are read against what was tested. Script: EXNYPM_ny_week2_read.py (runs on the public trades file or an events-file export with the same columns; reuse of the week2_machine.py ideas: strict stop from the exit line, signal lines with drop reason). Tape-to-exact discount: every drawdown number from my path is an UPPER BOUND (TAPE_TO_EXACT_NY_v2.md): the exact gain of Rule A was about one half to one fifth of the path's; path dollars are about 2x the exact set's lots; NM1 (only-unstopped) was dropped exactly (early form) and NMS1 is a strict re-read request (not an exact result).

## 1. WHAT THE LIVE LINES ARE READ FOR (per morning, NY AM, 09:30-11:59 ET)
- COUNTED FULL STOPS: from the exit lines (exit word Stop and last exit price at least 0.9 x the stop against the FIRST entry price). Expect in the path: 128 strict stops in 13 weeks = about 10 a week (about 2 per trading day); a morning with 2 or more stops is the arming condition for NMS1 / NMS3; 3 or more for NMS2.
- GUARD lines: every full stop that never reached T/6 (straight to the stop) must be followed by NO further entry of that book that session, and no NY AM entry on that side for 30 minutes (live rule; NM6 exact: earns its place). A violation = a bug to report.
- CHOP RULE lines (live: half size after an OPPOSITE-side full stop, at most 3 halvings): expected to act on 4.6% of signals (exact) / 70% of mornings in the path; exact says no value in the book: only record count and cost.
- DROPPED-SIGNAL lines: every signal with taken yes/no and the reason (window / entry cap / guard / budget / in position). The NY-NODE window question (relay question 23) is answered by these lines on day one: NODE entries outside 09:30-10:00 ET or more than 5 a session = window absent.
- NM7 SHADOW (log only): a taken same-side signal within 1,800 s after a counted strict stop: record n and the dollars of those trades; NMS1: a taken signal of a book already stopped when the session count is >= 2; NMS3: every taken signal after the 2nd stop (half-size candidates); NMS2: taken signals within 30 minutes after the 3rd stop.

## 2. THE PER-MORNING TABLE (the format the machine fills each day; here on the live file 24 Nov - 11 Dec, 8 NY AM books, strict test on last exit price vs first entry): the dollars are the LIVE gross of the entries each rule would have touched (+ = the rule would have given that up; - = the rule would have saved it)
| ET day | entries | strict stops | gross $ | NM7 would-skip n / $ | NMS1 would-block n / $ | NMS3 half n | NMS2 pause n / $ |
|---|---|---|---|---|---|---|---|
| 2026-11-25 | 2 | 2 | -19260 | 0 / +0 | 0 / +0 | 0 | 0 / +0 |
| 2026-11-26 | 3 | 0 | -630 | 0 / +0 | 0 / +0 | 0 | 0 / +0 |
| 2026-11-27 | 10 | 2 | -320 | 0 / +0 | 0 / +0 | 1 | 0 / +0 |
| 2026-11-30 | 13 | 2 | +15540 | 1 / +1475 | 0 / +0 | 0 | 0 / +0 |
| 2026-12-01 | 4 | 0 | +17750 | 0 / +0 | 0 / +0 | 0 | 0 / +0 |
| 2026-12-02 | 11 | 2 | -11755 | 1 / -3230 | 1 / +2385 | 2 | 0 / +0 |
| 2026-12-03 | 4 | 2 | -4990 | 1 / +585 | 1 / +585 | 1 | 0 / +0 |
| 2026-12-04 | 11 | 1 | +7425 | 3 / +2450 | 0 / +0 | 0 | 0 / +0 |
| 2026-12-07 | 2 | 0 | +7170 | 0 / +0 | 0 / +0 | 0 | 0 / +0 |
| 2026-12-08 | 11 | 1 | +18320 | 0 / +0 | 0 / +0 | 0 | 0 / +0 |
| 2026-12-09 | 7 | 1 | +3610 | 1 / +3190 | 0 / +0 | 0 | 0 / +0 |
| 2026-12-10 | 44 | 6 | +37870 | 23 / +19930 | 19 / +745 | 24 | 10 / -8215 |
| 2026-12-11 | 21 | 6 | -56225 | 7 / -6420 | 7 / -21215 | 17 | 5 / -9400 |
| TOTAL | 143 | 25 | +14505 | 37 / +17980 | 28 / -17500 | 45 | 15 / -17615 |

READ OF THE SAMPLE (13 mornings, one of them the 10 Dec string): NM7 would have skipped 37 entries worth +18.0k live (it would have COST 18.0k on this sample: the 10 Dec string's same-side re-entries made +19.9k); NMS1 would have blocked 28 entries worth -17.5k (saved 17.5k, 21.2k of it on 11 Dec); NMS3 would have halved 45; NMS2 would have paused 15 entries worth -17.6k (saved 17.6k). Two mornings (10 and 11 Dec) are 90% of every number. One sample does not decide: the pre-registered read is 6 or more mornings with at least 2 strict stops.

## 3. HOW TO READ THE WEEK (rules of use)
1. A week-2 verdict needs at least 10 mornings and at least 5 mornings with 2 or more strict stops; below that the table is a count, not a result.
2. For each shadow rule: the sum of live gross of the touched entries (cost if positive, saving if negative), and the same sum on random entries of the same count (12 draws from the other entries of the same books at the same times) as the control.
3. Discount: treat a saving as at most one half to one fifth of the path's number and a cost at face value (the exact engine has re-entry knock-ons the log does not show: a skipped entry would have changed what followed).
4. Report window status first: window present or absent (from the dropped lines): NMS1 / NM7 numbers on the path differ between the two (NY_AM_WINDOW_BOTH.md).

## 4. RELAY QUESTION 23 (NY-NODE window) IN ONE STEP: both versions are READY
Read the first mornings' NY-NODE lines: if every NODE entry is between 09:30 and 10:00 ET and at most 5 a session, use the WINDOW ON block of NY_AM_WINDOW_BOTH.md (baseline 12M DD 189.0k / 13 weeks 84.7k / 6 weeks 41.6k, income +1.246M / +126k / +61k, about 9-10 NODE entries a week); if NODE trades outside the window or more than 5 a session, use the WINDOW OFF block (DD 190.3k / 91.3k / 54.7k, income +1.288M / +112k / +34k, about 20-23 NODE entries a week, days of 20-33 possible) and the per-book cap rows of NY-NODE (cap lower: 5k improves DD and income recently, EXNYPM_perbook_path_both_windows.txt). Rules whose value depends on the answer: NM7 (window ON: above the random band, OFF: inside it), NMS1 (ON: +27.5k / +11.7k / +14.2k; OFF, exact config: +3.4k / +60.4k / +32.1k), the guard (flips at six weeks with the window OFF).

## v2 NOTES (EX-LON audit)
- SESSION KEY: the NY AM counter is per NY AM session (entries 09:30:00-11:59:59 ET), reset at 09:30 ET; in the file the key is the ET calendar date of the ENTRY plus NYAM; the 23:00Z trading-day key belongs to the other layers' day sums (my script groups by entry minus 23 h only to name the day: same result for 14:30-17:00Z entries). A trade entered in NY AM that exits after 12:00 ET counts for the AM session.
- WHOSE STOPS COUNT: the eight books of the set until relay question 24 (live-only NY AM books) is answered; the read recounts with and without the live-only books using the in_set flag.
- NM7 is LOG ONLY in Sunday's build (relay 13:05Z): the table above is the shadow reconstruction from the events file, not a live rule.
- The sample table is 13 mornings, two of which (10 and 11 Dec) carry about 90% of every number: a count, not a result.
