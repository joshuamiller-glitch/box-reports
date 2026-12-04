# EX_V103_CARRY (EX-FIT, 4 Dec 2026): previous-session booked P&L as a state for the next session (event thinning, exact)
v102 = +4,357k / DD 24.4k (older half 24.4k, newer 23.6k) / ww -15.9k / wd -23.6k. The four sessions never overlap in time, so the booked P&L of the previous session is known at the start of the next one (engine-honourable and live-codeable). State per trading date (ET + 6 h) from the v102 trade lists: NY AM P&L by 12:00 (state for NY PM), London P&L by 08:30 (state for NY AM), Asia P&L at 02:00 (state for London). Thinning: the next session's event lots on flagged days = max(1, floor(lots x m + 0.5)); 'skip' drops the events; caps unchanged. Exact rows TL3_EXF_R390_CARRY_* (32 sets, 1,184 rows) and R394 (ladder, 111 rows); delta = exact set minus its own v102 session set. Code code/ex_fit/r389_carry_replay.py, r390_sets.py, r391_read.py, r394_sets.py.

## 1. NY AM -> NY PM (NY AM booked P&L <= -X by 12:00: NP lots x m), all NP books
| X | m | income | DD (older / newer half) | ww | wd | held-out | luck | WF |
|---|---|---|---|---|---|---|---|---|
| 1k | 0.5 | 96.8% | 24.5k (24.5 / 22.6) | -15.8k | -19.3k | 6/7 | 30 | 51 / 58 / 85 |
| 1k | 0.34 | 95.5% | 24.7k | -15.0k | -19.3k | 4/6 | 30 | 37 / 27 / 31 |
| 1k | skip | 91.1% | 31.0k | -16.1k | -21.1k | 0/1 | 30 | 12 / 0 / 0 |
| **2k** | **0.5** | **97.7%** | **24.5k (24.5 / 22.6)** | **-13.9k** | **-19.3k** | **7/9** | **30** | **57 / 62 / 85** |
| 2k | 0.34 | 96.8% | 24.7k | -13.9k | -19.3k | 6/7 | 30 | 39 / 23 / 31 |
| 2k | skip | 93.8% | 31.0k | -15.0k | -21.1k | 1/1 | 29 | 16 / 4 / 0 |
| 3k | 0.5 / 0.34 / skip | 98.1 / 97.3 / 95.1% | 26.8 / 27.5 / 29.6k | -13.9 / -13.9 / -15.0k | -19.3 / -19.3 / -21.1k | 4/6, 2/4, 1/1 | 22, 27, 28 | 58/65/85, 42/46/69, 22/15/23 |
| 5k | 0.5 / 0.34 / skip | 99.2 / 98.9 / 97.8% | 26.8 / 27.5 / 28.7k | -15.9k | -20.1 / -20.1 / -21.1k | 6/6, 4/4, 1/1 | 3, 6, 25 | 51/50/69, 43/46/69, 21/8/8 |
Per book at X = 2k (m = 0.5 / 0.34 / skip): NP-DOW only: income 98.6 / 97.6 / 96.4%, DD 23.9 / 23.9 / 28.0k, wd -22.0k, ww -15.9k, held-out 7/7, 5/6, 3/5, luck 30 / 30 / 29, WF 46/42/62, 39/23/23, 24/15/15; NP-BOND only: 99.5 / 99.4 / 99.3%, DD 25.4 / 25.4 / 26.3k, no gain, luck 10-14; NPA02 only: 99.6 / 99.5 / 99.1%, DD 23.9 / 25.5 / 23.9k, ww -14.0 / -13.7 / -13.9k, held-out 5/8, luck 29, WF 49/62/92 (m 0.5); NPA10 only: 99.8 / 99.8 / 98.9%, DD 24.8k (older half 24.4k, newer 24.8k), luck 9.
Best row: X = 2k, m = 0.5, all NP books: income 97.7%, DD 24.5k (flat: the deepest window, Jan 2025, is untouched), ww -15.9k -> -13.9k, wd -23.6k -> -19.3k, newer-half DD 22.6k (v102 23.6k), luck 30/30, held-out 7/10 and 9/10, WF 57 / 62 / 85 (first window just below 58). Family nested (26 NP rows): 10 picks, test DD <= base in 5, income ok 6, mean test DD ratio 1.013: FAIL; first-half fit picks 'X 2k, skip, NPA02 only' (second half DD 23.6k = base): FAIL forward.
Concentration check (the saved P&L must not come from one day): worst days v102 -> rule: 2025-05-30 -23.6k -> -18.1k, 2024-09-30 -22.0k -> -18.8k, 2026-06-26 -20.1k -> -19.3k, 2025-01-21 -19.3k -> -18.4k, 2026-08-27 -19.1k -> -17.5k, 2024-06-11 -18.0k -> -16.5k (all six improve by 0.8-5.5k); worst weeks: 5 of 6 improve (2024-02-11 -15.9k -> -13.8k, 2024-11-17 -14.1k -> -12.5k, 2025-06-01 -11.2k -> -6.6k; 2023-11-19 gets 0.5k worse). Total daily gains +127.6k over many days, the top 5 days are 27.5k of that (22%); total daily losses -229.5k (the rule halves winners too; the largest single loss is 2024-05-31 -17.4k of P&L given up, then 2025-12-18 -9.0k); net -101.8k (2.3% of income). The delta by half-year (income given up, 05-01 boundary) is -29.8 / -29.4 / -3.9 / +2.9 / -27.4k (04-30: -29.8 / -29.4 / -5.2 / +2.5 / -25.7k): the cost of the rule is paid mostly in H0 and H1 (it is a risk overlay, not an earner), the protection is spread over the worst days of all periods.
Ladder (whole book with the NP carry rule, exact ladder sets TL3_EXF_R394): x1 DD 24.5k (x1.01 of v102), wd -19.3k; x2 DD 52.0k vs 46.0k (x1.13), ww -29.6k vs -28.9k, wd -37.7k vs -44.4k, income 96.9%; x3 DD 72.2k vs 70.8k, wd -57.1k vs -66.3k, income 97.1%; x5 DD 126.0k vs 116.7k (x1.08), ww -73.4k vs -73.7k, wd -94.8k vs -110.7k, income 97.2%. At scale the rule trades a DD that is 2-13% HIGHER for a worst day that is 1.2k (x1) to 16k (x5) lower.
## 2. Reverse state: NY AM WON >= 2k by 12:00 (is the effect symmetric?)
| rule | income | DD (older / newer) | ww | wd | held-out | luck | WF |
|---|---|---|---|---|---|---|---|
| NP x1.5 after a win >= 2k | 104.8% | 26.6k (24.4 / 26.6) | -17.2k | -24.7k | 3/2 | 23 | 46 / 23 / 38 |
| NP x0.5 after a win >= 2k | 96.5% | 25.5k | -15.9k | -22.9k | 3/4 | 30 | 42 / 54 / 23 |
Not symmetric: halving NP after a NY AM LOSS lowers the worst day / week; halving after a WIN lowers income 3.5% and raises DD to 25.5k; sizing NP UP after a win (+4.8% income) raises DD to 26.6k and the worst week / day by 1.3k / 1.1k. The state works as a loss-clustering state (bad NY AM -> worse NP tail), not as a symmetric day-regime dial.
## 3. London -> NY AM (London booked P&L by 08:30 <= -X: NY AM lots x m)
| X | m | income | DD (older / newer) | ww | wd | held-out | luck | WF |
|---|---|---|---|---|---|---|---|---|
| 1k | 0.5 | 95.6% | 24.3k (24.0 / 24.3) | -14.9k | -22.0k | 1/7 | 30 | 49 / 46 / 46 |
| 1k | 0.34 | 94.0% | 24.2k | -15.8k | -22.0k | 2/10 | 30 | 49 / 50 / 46 |
| 5k | 0.5 | 99.1% | 24.0k (24.0 / 23.6) | -15.9k | -23.6k | 4/9 | 30 | 31 / 19 / 15 |
(The 2k / 3k replay rows raised DD to 25-27k and were not run exact.) Family nested: 7 picks, test DD <= base in 6, income ok 6, mean ratio 0.999; first-half fit picks X 5k m 0.5: second half DD 23.6k = base. FAIL: the rows that keep income >= 97% leave DD within 0.4k and fail WF; the 1k rows cost 4-6% income.
## 4. Asia -> London (Asia booked P&L at 02:00)
Rule 'Asia LOST' (replay): London x0.5 / x0.34 after an Asia loss >= 1k..5k raises DD to 25.2-27.9k in every row: FAIL (not run exact). Rule 'Asia WON >= X' (halve London after an Asia win), exact:
| X | m | income | DD (older / newer) | ww | wd | held-out | luck | WF |
|---|---|---|---|---|---|---|---|---|
| 1k | 0.5 | 97.9% | 23.0k (23.0 / 22.6) | -16.0k | -22.1k | 6/10, 9/10 | 30 | 46 / 23 / 15 |
| 1k | 0.34 | 98.0% | 23.0k | -16.0k | -22.1k | 6/9 | 30 | 46 / 27 / 15 |
| 5k | 0.5 | 99.0% | 24.4k (no change) | -15.9k | -23.6k | 0/9 | 29 | 45 / 23 / 23 |
Family nested (3 sets, the 5k row has no DD effect): 9 picks, test DD <= base in 8, income ok 8, mean test DD ratio 0.970; first-half fit pick 'Asia WON >= 1k, m 0.34': second half DD 22.6k vs 23.6k, income 97.3%. Delta by half-year (the income given up): -29.6 / -15.4 / -24.7 / -12.2 / -10.9k (05-01 boundary). Concentration: gains of the rule 162.6k over many days, top 5 days 23.3k (14%); the six worst days of v102 are mostly unchanged (2025-05-30 -23.6k -> -22.1k, 2026-08-27 -19.1k -> -14.9k, the rest equal), two of the six worst weeks get worse (2024-03-24 -14.1k -> -16.0k, 2025-06-01 -11.2k -> -13.3k); net -91.4k. VERDICT: the only carry row that passes nested (8 of 9) and the first-half forward row (-1.0k second-half DD at 97.3% income) and lowers whole-book DD by 1.4k; but walk-forward FAILS on the trailing windows (23 / 15%), it halves London AFTER A WIN (no mechanism), about 40 rules were tested in this round, and two worst weeks worsen: a thin lead, not validated; treat as a possible multiple-testing artifact until it holds on new data.
## 5. Verdicts
- NY AM -> NY PM (halve NP after a NY AM loss >= 2k): a worst-day / worst-week protection (wd +4.3k, ww +2.0k, newer-half DD -1.0k) at 2.3% income, DD flat in the full sample and WORSE at x2-x5; fails the family nested and the first-half forward gate; the effect is asymmetric (after a win nothing helps). Status: thin lead for the worst day only, not a DD lever. Live spec: at 12:00 ET read the booked P&L of the NY AM books of the trading date; if <= -2,000 USD size every NY PM entry with max(1, floor(lots x 0.5 + 0.5)) before the ER sizer.
- London -> NY AM: FAIL. Asia -> London 'lost': FAIL; 'won': thin lead that fails WF.
