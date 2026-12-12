# NY SHADOW FLAG: ONLY UNSTOPPED (week 2, shadow only, no live effect)

Rule under test (same wording for NY AM, NY PM and, with N=2, the Asia cluster version): after the 2nd full stop of the session, only books NOT yet stopped this session may enter. A full stop = a trade that exits at its stop with loss >= 0.9 R (partials and half-stop exits at about entry do not count).

One line per signal the strategy can log (every signal, taken or not), fields in this order, pipe separated:
`ts_utc | book | side | session (NYAM/NYPM) | n_fullstops_so_far (this session, all books) | stopped_books (comma list, this session) | book_already_stopped (yes/no) | would_apply (yes/no) | would_block (yes/no) | lots_planned`

Definitions:
- would_apply = yes when n_fullstops_so_far >= 2 (the rule is armed), else no.
- would_block = yes when would_apply = yes AND book_already_stopped = yes; the live trade is taken as normal, the flag only records it.
- Session = NY AM 09:30-12:00 ET, NY PM 12:00-16:00 ET (own counter; the count resets at the session start; Asia/London use their own counter and N=2 in EX-LON's file).
- Log the trade result (usd, exit time, full-stop yes/no) on the exit line with the same signal id so the week-2 read can price the blocked entries from the events file: income given up = sum of would_block = yes results; drawdown change = curve without them.

Week-2 read: for each session, count of would_apply sessions, count and dollars of would_block entries, worst day and max DD with and without them, the last-13-weeks path count for comparison (NY AM 53 mornings of 12 months, 12M row; NY PM 8 afternoons). Path (tape, NOT exact): AM +0.3k/+27.5k, PM +3.2k/+28.6k (worst day / DD vs ladder at equal income, 12M).
