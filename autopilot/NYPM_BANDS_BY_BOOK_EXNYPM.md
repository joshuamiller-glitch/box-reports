# NY PM FIRST-SESSION BANDS BY BOOK (EX-NYPM, 12 Dec 2026)
Source: 155 NP session days (1 Jul 2024 - 4 Dec 2026) in the observed engine legs (`/tmp/rb/wf_legs.pkl`). Dollars are path (tape), NOT exact, on LIVE/label lots (uncapped; at cap-10k lots they are smaller, see the size-line file). Entries and exit words are counts, not dollars. NY PM ER threshold is 0.40. HIGH share = trades at the book's top lot size (label lots).

| book | active days of 155 | entries per active day p10 / p50 / p90 (max) | mean | HIGH share (lots) | lots HIGH / LOW | cap-10k lots | entry clock UTC p10 / p50 / p90 (Dec: ET + 5) |
|---|---|---|---|---|---|---|---|
| NP-DOW | 103 | 1 / 2 / 3 (4) | 1.7 | 15% (18 lots) | 18 / 9 (5 on 14 trades = second half) | 6 | 16:00 / 17:30 / 19:30 |
| NP-DELTA | 153 | 1 / 2 / 4 (6) | 2.2 | 16% (18 lots) | 18 / 9 | 8 | 16:23 / 18:05 / 19:59 |
| KO-NPA04 | 103 | 1 / 2 / 3 (6) | 1.9 | 8% (6 lots) | 6 / 3 | 6 (stop 25: bound only above 20, never) | 16:27 / 18:12 / 19:51 |
| NP-BOND | 63 | 1 / 2 / 3 (5) | 1.8 | 21% (12 lots) | 12 / 6 (the earlier sheet's "12 / 3" was wrong: observed LOW is 6) | 4 | 16:05 / 17:22 / 18:49 |

Exit words (share of trades; `ExAlgoAll_` prefix dropped):
- NP-DOW: Stop 86%, uwclock 6%, neverworked 4%, noprog 2%, UWTime 2%.
- NP-DELTA: Stop 47%, Target 32%, UWTime 10%, neverworked 8%, uwclock 2%.
- KO-NPA04: Stop 65%, Target 27%, neverworked 5%, uwclock 3%.
- NP-BOND: Stop 57%, UWTime 18%, EarlyCut 13%, neverworked 8%, uwclock 3%.

Day P/L on active days, path on live lots (p10 / p25 / median / p75 / p90; losing share; last-25 active days median / worst / best):
- NP-DOW: -14.0k / -5.6k / +1.1k / +5.7k / +9.7k; 48% losing; +3.5k / -28.6k / +15.4k.
- NP-DELTA: -12.8k / -9.7k / +0.0k / +8.3k / +20.2k; 50%; +0.5k / -15.9k / +32.6k.
- KO-NPA04: -1.5k / -0.7k / +0.1k / +1.2k / +1.5k; 32%; +0.2k / -1.6k / +2.8k.
- NP-BOND: -17.2k / -4.0k / +2.7k / +10.9k / +16.8k; 37%; +6.8k / -23.4k / +65.8k (one huge day; read the median).

READ for Monday:
1. Normal first session: 1-3 entries per book, 2-3 books active in the window 16:00-20:00Z. NP-DELTA is almost always active (153 of 155 days); NP-BOND is active on 4 days in 10 (63 of 155), so an empty BOND session is normal.
2. HIGH is 8-21% of entries at 0.40 (most NY PM entries are LOW). Seeing 18 lots on DOW/DELTA twice in a first session is plausible, not a defect, if the SIZE line shows ER >= 0.40.
3. A DOW trade at 5 lots is the second halving (zone or clip); check the SIZE line shows which step.
4. Abnormal: a book with more than its max entries (DOW 4, DELTA 6, NPA04 6, BOND 5); a DOW stop exit after a print of 20 pts (WL05 did not act); any trade above the cap lots (see SIZE_LINE_WORKED_EXAMPLES_EXNYPM.md).
5. Dollar bands are wide (DELTA p10 -12.8k); one losing session is inside the band. NOT exact.
