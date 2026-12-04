# EX_V102_SLIP (EX-FIT, 4 Dec 2026): cost / slippage sensitivity of v102, fragile books, down-weighting, and the Oct 2024 jackknife effect
Method: REPLAY on the exact v102 trade lists (the engine has no slip parameter on these sets; each trade keeps its exact gross P&L, lots and exit name; extra cost = lots x ticks x $5 per tick, NQ tick 0.25 pt). The exact fills already contain the engine's own fill model (market entries with the measured adverse slip, stops filled through, limit targets filled only when traded through); the costs below are EXTRA on top. 18,527 trades, 22 books, 4 sets; whole-book series reproduces v102 to 1e-11. Code code/ex_fit/r379_slip.py, r378_oct.py.
Model A (the order): extra +0.5 S ticks on the entry fill, +S ticks on every market exit (Stop, UWTime time exit, EarlyCut, cutat, tstop, screens, RollFlat, BookLock, DayHalt), 0 on Target (limit) exits; S = 0.25 / 0.5 / 1 / 2. Model B (harsher): +S ticks on every fill side including limit targets. Commission +$1 / +$2 per lot per round trip.

## 1. Whole book
| scenario | income | % of v102 | DD | ww | wd | score |
|---|---|---|---|---|---|---|
| v102 as built | +4,357k | 100.0% | 24.4k | -15.9k | -23.6k | 178 |
| A +0.25 tick | +4,293k | 98.5% | 24.5k | -16.3k | -23.7k | 175 |
| A +0.5 | +4,229k | 97.1% | 24.6k | -16.6k | -23.8k | 172 |
| A +1 | +4,100k | 94.1% | 24.9k | -17.4k | -23.9k | 165 |
| A +2 | +3,843k | 88.2% | 26.2k | -18.8k | -24.2k | 147 |
| B +0.25 | +4,257k | 97.7% | 24.6k | -16.4k | -23.7k | 173 |
| B +0.5 | +4,157k | 95.4% | 24.7k | -16.9k | -23.8k | 168 |
| B +1 | +3,957k | 90.8% | 25.0k | -18.0k | -24.0k | 158 |
| B +2 | +3,557k | 81.6% | 31.2k | -20.0k | -24.5k | 114 |
| commission +$1 / lot RT | +4,317k | 99.1% | 24.5k | -16.1k | -23.7k | 176 |
| commission +$2 / lot RT | +4,277k | 98.2% | 24.5k | -16.3k | -23.7k | 174 |
| A +1 tick + $2 | +4,020k | 92.3% | 25.0k | -17.8k | -24.0k | 161 |
Reading: the book stays profitable and the DD moves little under the order's model: at +1 tick (model A) income -5.9%, DD 24.4k -> 24.9k, ww -15.9k -> -17.4k; at +2 ticks income -11.8%, DD 26.2k. The harsh model B +2 (every fill 2 ticks worse, targets included) costs 18.4% of income and takes DD to 31.2k, the first level where the DD changes materially. Slippage does not kill the book; it is a 6% income tax per tick of extra market-exit slip (a market exit costs $5 per lot per tick: NMD03 at 9.4 lots mean costs 24.0k per extra tick).

## 2. Per book (model A, sorted by loss at +1 tick)
| book | income $k | loss at +0.5 tick | at +1 | at +2 | breakeven slip (ticks, model A) | cost per +1 tick $k | trades | market-exit share | mean lots |
|---|---|---|---|---|---|---|---|---|---|
| NMA04 | +51 | 9.4% | 18.8% | 37.7% | 5.3 | 9.6 | 1337 | 94% | 1.0 |
| NPA02 | +94 | 7.8% | 15.7% | 31.4% | 6.4 | 14.8 | 1132 | 78% | 2.0 |
| Lon LNB07 | +105 | 7.0% | 14.1% | 28.1% | 7.1 | 14.8 | 1102 | 73% | 2.2 |
| Lon LNH07 | +43 | 7.0% | 14.0% | 28.0% | 7.1 | 6.0 | 1013 | 69% | 1.0 |
| Lon LNA03 | +111 | 6.0% | 12.0% | 24.0% | 8.3 | 13.3 | 773 | 98% | 2.3 |
| Asia V3C18d15 | +171 | 3.9% | 7.8% | 15.7% | 12.8 | 13.4 | 793 | 98% | 2.3 |
| Asia MX16 | +391 | 3.8% | 7.7% | 15.3% | 13.1 | 29.9 | 1154 | 100% | 3.5 |
| Lon LNB09 | +96 | 3.4% | 6.9% | 13.8% | 14.5 | 6.6 | 901 | 75% | 1.2 |
| NY-FIB | +366 | 3.4% | 6.8% | 13.6% | 14.7 | 24.9 | 2485 | 99% | 1.3 |
| NP-DOW | +382 | 3.3% | 6.6% | 13.1% | 15.3 | 25.0 | 1115 | 100% | 3.0 |
| Asia V3B16 | +132 | 2.9% | 5.9% | 11.8% | 17.0 | 7.8 | 514 | 84% | 2.3 |
| Lon LNB04 | +73 | 2.7% | 5.4% | 10.8% | 18.4 | 4.0 | 592 | 67% | 1.1 |
| Asia MX02 | +141 | 2.6% | 5.2% | 10.3% | 19.4 | 7.3 | 1109 | 57% | 1.2 |
| Asia N0083 | +309 | 2.5% | 5.0% | 9.9% | 20.1 | 15.4 | 738 | 40% | 4.7 |
| NPA10 | +69 | 2.4% | 4.9% | 9.7% | 20.6 | 3.4 | 498 | 69% | 1.1 |
| NMD03 | +576 | 2.1% | 4.2% | 8.3% | 24.0 | 24.0 | 454 | 64% | 9.4 |
| Asia N0122 | +94 | 2.1% | 4.1% | 8.3% | 24.1 | 3.9 | 429 | 93% | 1.3 |
| Lon LNC08 | +104 | 1.9% | 3.8% | 7.6% | 26.3 | 4.0 | 473 | 92% | 1.2 |
| NP-BOND | +285 | 1.6% | 3.3% | 6.6% | 30.3 | 9.4 | 597 | 100% | 2.1 |
| NMA06 | +312 | 1.6% | 3.2% | 6.5% | 30.9 | 10.1 | 572 | 50% | 3.6 |
| Asia V2_pnf_7_1 | +112 | 1.3% | 2.6% | 5.1% | 38.9 | 2.9 | 182 | 96% | 2.2 |
| NMC01 | +338 | 1.0% | 1.9% | 3.9% | 51.7 | 6.5 | 564 | 52% | 2.3 |
No book loses more than 25% of its income at +1 tick (model A); the most cost-sensitive are NMA04 (-18.8%, 1-lot, 94% market exits, 1,337 trades), NPA02 (-15.7%), LNB07 (-14.1%), LNH07 (-14.0%), LNA03 (-12.0%); breakeven slip (the S at which the book's income is zero in model A) is 5.3 ticks for NMA04, 6.4 for NPA02, 7.1 for LNB07 and LNH07, 8.3 for LNA03, 12.8-15 for V3C18d15 / MX16 / LNB09 / NY-FIB / NP-DOW, and above 17 for the rest (NMC01 51.7). The large books (NMD03, MX16, NP-DOW, NY-FIB, NMC01, NMA06) lose 2-8%: a large book earns many points per trade relative to a tick. The small-target books (NPA02 / NPA10 25-pt brackets, London 60-minute-exit books) are the ones that lose most but still 14-19% at a full tick. Hypothetical: at +2 ticks NMA04 loses 37.7%, NPA02 31.4%, LNB07 and LNH07 28%, LNA03 24%.

## 3. Down-weighting the cost-sensitive books (lots -1 per trade where lots > 1; NMA04 and LNH07 are 1-lot books and cannot be reduced)
The six most cost-sensitive: NMA04, NPA02, LNB07, LNH07, LNA03, V3C18d15. Replay at the stated cost, whole-book income / DD / ww:
| cost scenario | base | NPA02 -1 | LNB07 -1 | LNA03 -1 | V3C18d15 -1 | all six -1 | remove the six |
|---|---|---|---|---|---|---|---|
| A +1 tick | 4,100k / 24.9k / -17.4k | 99.1% / 24.8k / -15.9k | 98.7% / 27.6k / -16.5k | 99.1% / 26.5k / -16.7k | 98.5% / 24.9k / -16.8k | 95.4% / 26.4k / -14.8k | 87.7% / 30.4k / -18.0k |
| B +1 tick | 3,957k / 25.0k / -18.0k | 99.1% / 25.2k / -16.8k | 98.8% / 28.6k / -17.1k | 99.1% / 26.8k / -17.3k | 98.5% / 26.0k / -17.4k | 95.6% / 26.8k / -15.3k | 88.2% / 31.7k / -18.4k |
| B +2 ticks | 3,557k / 31.2k / -20.0k | 99.4% / 31.2k / -19.6k | 99.0% / 31.5k / -19.1k | 99.2% / 29.7k / -19.3k | 98.6% / 31.6k / -19.4k | 96.1% / 29.5k / -16.9k | 89.8% / 35.5k / -20.7k |
Answer: at +1 tick down-weighting the cost-sensitive books does NOT improve whole-book DD (it rises 24.9k -> 26.4k when all six are cut by one lot; LNB07 -1 alone takes DD to 27.6k) although the worst week improves (-17.4k -> -14.8k); removing them costs 12% of income and raises DD to 30.4k. Only in the harsh B +2 case does the all-six cut help: DD 31.2k -> 29.5k and ww -20.0k -> -16.9k at 96.1% income. The books are cost-sensitive but also carry gains inside the deep windows (e.g. LNA03 earns +3.9k / +5.4k in the Jan 2025 / Jun 2024 windows, EX_STATE_OF_SEARCH.md section 4); why LNB07 -1 alone raises DD to 27.6k was not traced.

## 4. Oct 2024 leave-one-month-out (DD 31.7k when removed): verified, it is a recovery-month effect
The DD of v102 without Oct 2024 (or with Oct 2024 zeroed) is 31.7k with peak 2024-09-29 and trough 2024-11-04: Monday 2024-09-30 lost -22.0k (the second-worst day of the book, after 2025-05-30 at -23.6k), Tuesday 2024-10-01 earned +35.7k (the best day of the month), then Nov 1 -2.4k and Nov 4 -7.3k: -22.0 - 2.4 - 7.3 = -31.7k. With October present the 22.0k loss is recovered the next day and the Oct 2024 month earns +92.2k, so the largest drawdown of that stretch is only 24.4k later (Jan 2025). So the 24.4k relies on a next-day recovery of a -22.0k day: the DD of a single bad day is not a DD of the book when the mean-reversion books give back the loss on the next session (the same property that makes loss-based overlays and lockouts hurt, EX_V102_EQUITY.md). Implications for DD stability: (1) the headline DD is a path property: the same days in a different order (the recovery day arriving after Nov 4 instead of before) would have produced a 31.7k DD; the block bootstrap quantifies this (median 12-month DD 30.9k, 24.4k in the stationary variant); (2) a planning figure of 30-32k for x1 is more defensible than 24.4k; (3) the dependence is on ONE day (+35.7k on 2024-10-01), not on the month: the jackknife month removal removes 31 days but the effect is that one pair of days.
