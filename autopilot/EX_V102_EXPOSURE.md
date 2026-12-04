# EX_V102_EXPOSURE (EX-FIT, 4 Dec 2026): concurrent same-side exposure across sessions / books
v102 exact trade lists (18,527 trades, 4 sets). Position at each instant = open lots long minus short, all sessions. Code code/ex_fit/r380_expo.py, r381_cap.py, r382_nypm.py, r383_sets.py, r384_read.py.

## 1. The exposure profile
- The four sessions NEVER overlap in time: seconds with an open position in two sessions at once = 0.00 h of 11,823 h with positions (each set is flat at its session end; Asia 18:00-02:00, London 02:00-08:30, NY AM 09:30-12:00, NY PM 12:00-16:00). There is no cross-session concurrent exposure to cap; concurrency exists only WITHIN a session (the books of one session trade together).
- Time-weighted (positions open 42.6% of wall-clock): |net lots| quantiles 50 / 90 / 99 / 99.9% = 2 / 6 / 12 / 17 lots; gross 3 / 7 / 13 / 18. Maximum net long 26 lots (2025-05-21 11:01 ET, NY AM), maximum net short 24 (2025-08-15 09:43 ET), maximum gross 26.
- Trades by same-side net lots at entry (after adding the trade): 84.6% at <= 5 lots (+2,564k), 12.8% at 5-10 (+1,327k), 1.4% at 10-15 (+127k), 1.1% at 15-20 (+325k), 0.2% at 20-30 (+15k). No trade is entered above 30.
## 2. The deep windows: how much of the loss came with large same-side exposure
| window | P&L | trades | mean same-side net lots at entry | max | loss on entries with same-side net > 10 / 20 / 30 lots |
|---|---|---|---|---|---|
| Jan 2025 17-21 | -23.9k | 51 | 3.1 | 13 | -0.5k / 0 / 0 |
| Jun 2024 21-25 | -22.6k | 77 | 2.9 | 11 | -5.5k / 0 / 0 |
| 30 May 2025 | -23.6k | 21 | 2.5 | 6 | 0 / 0 / 0 |
| Aug 2025 8-12 | -22.6k | 61 | 4.4 | 23 | -6.2k / -4.5k / 0 |
| Mar 2026 24-25 | -22.5k | 47 | 2.8 | 13 | -1.6k / 0 / 0 |
| week 2024-03-18..24 | -14.1k | 89 | 3.3 | 15 | +2.5k / 0 / 0 |
The deep windows were NOT large-exposure events: the mean same-side net at entry is 2.5-4.4 lots; only 8% of the Aug 2025 loss and none of the others came with > 20 lots. The loss in each window is many small same-direction stops (Jan 2025: 51 trades) or one session's 6-lot NP-DOW (30 May), not stacked sessions.
## 3. Whole-book net-exposure cap (replay on the exact lists, lot rounding; 'fit' = reduce the entry to the room left, min 1 lot; 'skip' = no entry)
| cap (same-side net lots) | mode | entries cut | income | DD | ww | wd | held-out | luck | WF |
|---|---|---|---|---|---|---|---|---|---|
| 30 / 20 | fit / skip | 0 / 30 | 100.0 / 99.9% | 24.4k | -15.9k | -23.6k | 0-3 / 10 | 0-14 | 24-42 % |
| 15 | fit | 210 | 98.8% | 24.4k | -15.9k | -23.6k | 2 / 9 | 30 | 48/42/23 |
| 12 | fit | 295 | 97.3% | 24.4k | -15.6k | -23.6k | 0 / 7 | 30 | 57/46/38 |
| 10 | fit | 454 | 95.6% | 24.4k | -15.0k | -23.6k | 2 / 7 | 30 | 61/54/54 |
| 8 | fit | 906 | 91.5% | 24.4k | -16.7k | -23.6k | 1 / 5 | 30 | 43/31/15 |
| 6 | fit | 1,805 | 83.9% | 25.5k | -21.3k | -23.6k | 0 / 6 | 30 | 31/27/31 |
| 4 | fit | 3,611 | 69.4% | 27.9k | -24.5k | -22.3k | 0 / 4 | 30 | 16/8/8 |
('skip' mode is worse at every cap: DD 24.4-37.6k.) The caps of 20 / 30 / 40 / 50 lots do not bind (30 entries above 20 lots); caps of 6-15 lots cut 210-1,800 entries without lowering DD (24.4k flat) and cost 1-16% of income; the worst week improves only at cap 10 (-15.0k, income 95.6%, below the 97% bar). FAIL: no whole-book net-exposure cap passes.
## 4. Per-session / NY AM -> NY PM state (engine-honourable: sessions are sequential, NY PM sees the NY AM booked P&L and net side at 12:00)
Replay on the NP trades, then exact event thinning on the v102 NP set (TL3_EXF_R383_NPSTATE_*: NP lots halved, half-up min 1, on days when the NY AM book of the same trading date booked P&L <= -X by 12:00; '_ss2' / '_ss4' also require the NY AM net traded lots (long minus short) to be on the NP entry's side by >= 2 / 4 lots):
| rule (exact, v102) | income | DD (older / newer half) | ww | wd | held-out | luck | WF |
|---|---|---|---|---|---|---|---|
| NY AM P&L <= -2k -> NP x0.5 (759 events halved) | 97.7% | 24.5k (24.5 / 22.6; v102 24.4 / 23.6) | -13.9k | -19.3k | 7/10, 9/10 | 30/30 | 57 / 62 / 85 |
| NY AM P&L <= -3k | 98.1% | 26.8k | -13.9k | -19.3k | 4/6 | 22 | 58 / 65 / 85 |
| NY AM P&L <= -4k | 98.6% | 26.8k | -13.9k | -20.1k | 4/6 | 5 | 42 / 27 / 38 |
| NY AM P&L <= -6k | 99.1% | 26.8k | -15.9k | -20.1k | 3/4 | 3 | 28 / 12 / 8 |
| NY AM P&L <= -2k and same-side net >= 2 | 98.6% | 24.0k (24.0 / 24.0) | -14.2k | -23.6k | 5/6 | 29 | 33 / 15 / 0 |
| NY AM P&L <= -3k / -4k and same-side net >= 2 or 4 | 98.7-99.5% | 26.1k | -14.2 .. -15.9k | -23.6k | 2-4 / 2-5 | 8-11 | 27-46 / 12-46 / 0-77 |
Result: the best row is 'NY AM P&L <= -2k -> NP half': it leaves the whole-book DD at 24.5k (the deepest window, Jan 2025, is not changed) but improves the worst week from -15.9k to -13.9k and the worst day from -23.6k to -19.3k (it halves the 6-lot NP-DOW and 4-lot NP-BOND after a losing NY AM: 30 May 2025 had NY AM -9.4k then NP-DOW -8.8k and -4.8k) and the newer-half DD from 23.6k to 22.6k, at 97.7% income, luck 30/30, held-out 7/10 and 9/10, WF 57 / 62 / 85 (the first window just below the 58% bar). Over the family of eight rows nested fails (picks 8: test DD <= base in 5, mean test DD ratio 0.998) and the first-half fit picks the _ss2 row, which does not hold in the second half (DD 24.0k vs 23.6k, income 97.2%, ww worse). The tighter thresholds (-3k and below) raise the older-half DD to 26.1-26.8k (the Jan 2025 / Jun 2024 stretch): the benefit is threshold-specific. VERDICT: a worst-week / worst-day lead (ww +2.0k, wd +4.3k), NOT a DD lead; thin (borderline WF, family nested fails, DD flat); live spec: at 12:00 ET read the booked P&L of the NY AM books of the trading date; if <= -2,000 USD, size every NY PM entry of that day with max(1, floor(lots x 0.5 + 0.5)) before the ER sizer.
