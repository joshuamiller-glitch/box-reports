# NY / NP PRE-HALF PATH WORK ON CAP-10k LOTS (v2; EX-NYPM, 12 Dec 2026): the same cut-half and step-in cells re-run with every trade's lots limited to the cap-10k table (NODE 5, DELTA 8, BOND 4, DOW 6, konmc01 4; others per the cap table) = the Sunday base (v158); half = round half up of the capped lots (min 1); per-lot results unchanged; the 'HIGH-size trades' line below shows the uncapped live income (not rescaled); path replay, not the canonical simulator

## RECONCILIATION WITH EX-LON'S STEP-IN (-48.2k chain, -12.0k at cap lots on 4 Asia / London books) AND WITH MY FIRST RUN
- Books: mine NODE, DELTA, BOND, DOW, konmc01 (HIGH-size entries only, 318 trades, 32 weeks); his 4 Asia / London books (different sessions and books): not the same set: the dollar totals cannot be compared; the comparable quantity is the ratio 'income lost per worst-day dollar saved' (15 worst days of the book set).
- Lots base: my first run used the uncapped live lots (NODE 18); at cap lots (NODE 5) the same cells lose less income but save much less on the worst days.
- RATIO income lost / dollars saved on the 15 worst NY / NP days: STEP-IN at live lots: 330.4k / 129.2k = 2.6 (60 s), 359.4k / 118.4k = 3.0 (120 s); STEP-IN AT CAP-10k LOTS: 86.4k / 17.1k = 5.1 (60 s), 96.7k / 13.6k = 7.1 (120 s): the step-in gets WORSE at the cap: the cap has already removed most of the worst-day dollars (15 worst days -668.9k uncapped -> -415.6k at the cap); the step-in then buys little. His chain ratio (his -12.0k at cap lots against worst-day savings that I do not have): to compare, ask EX-LON for the worst-day dollars saved by his step-in at cap lots.
- THE CAP ITSELF for comparison (NY / NP, 12 books, 32 weeks, path): income lost 409k (label-lot income 916k -> capped 507k) for 289.7k saved on the 15 worst days: ratio 1.4 (my earlier '1.8' was mis-stated): so per worst-day dollar the cap costs 1.4 dollars of income, the step-in 2.6 (live lots) and 5.1-7.1 (cap lots): THE CAP IS THE CHEAPER LEVER, the step-in is not worth it on NODE / DELTA / BOND.
- CUT-HALF AT CAP LOTS: totals -0.3k (30 s quarter), +3.0k (30 s third), -7.2k (60 s quarter), -5.7k (60 s third), -19.1k (120 s quarter), -14.1k (120 s third); 15 worst days +0.5k, -3.0k, +4.1k, -0.2k, +4.8k, +4.3k: tiny: at cap lots the cut-half is worth about +/-5k and does not protect the worst days; DOW +4.6k to +7.1k at 30-60 s is the only consistent gain (NODE -2.8k to -22.0k). CONCLUSION: the conclusions HOLD at cap lots: step-in rejected; cut-half small, DOW-only lead (30 s quarter / third: DOW +7.1k / +5.7k at cap lots), NODE excluded.

# PRE-HALF PATH WORK, NY / NP (EX-NYPM, 12 Dec 2026; relay 1815Z; PATH replay on the observed legs at live lots (uncapped), my replay not the canonical runner simulator (the canonical simulator prices the runner leg after the half only); HIGH-size entries = the largest lot size of each book (NODE 18, DELTA 18, BOND 12, DOW 18, konmc01 12); results are CHAIN dollars: signs and ranks; EX-GATE builds the exact cells)

## BOOK-LEVEL DEFINITIONS FOR EX-GATE (sizer: ER20 on 5-minute bars labelled by open, last bar closed at or before the entry minute; HIGH iff ER20 >= threshold: NY AM 0.30, NY PM 0.40; LOW = HIGH / 2 (round half up, min 1); the cap v158+ applies after)
| book | session | ER threshold | HIGH lots | LOW lots | stop pts | cap-10k lots | half of HIGH |
|---|---|---|---|---|---|---|---|
| NY-NODE | NY AM | 0.30 | 18 | 9 | 90 | 5 | 9 |
| NP-DELTA | NY PM | 0.40 | 18 | 9 | 60 | 8 | 9 |
| NP-BOND | NY PM | 0.40 | 12 | 6 | 120 | 4 | 6 |
| NP-DOW | NY PM | 0.40 | 18 | 9 | 80 | 6 | 9 |
| konmc01 | NY AM | 0.30 | 12 | 6 | 120 | 4 | 6 |

CELL DEFINITIONS: CUT-HALF(t, d): at second t after the fill (t in 30 / 60 / 120), if the best print so far < 0.05 x stop (never up) AND the open loss >= d x stop (d = 0.25 quarter, 0.333 third) AND the trade is still open: sell half the lots at the next print less a tick (HIGH-size entries only; once). STEP-IN(T): a HIGH-size entry starts at HALF the lots; the second half is added at the first print within T seconds (T = 60 / 120) where best >= 0.25 x stop (proof of life), at that price plus a tick; if none, the second half is never added.

## A. 32 WEEKS, HIGH-size entries: income change (path $), by cell and book
| cell | NY-NODE | NP-DELTA | NP-BOND | NP-DOW | konmc01 | all | trades fired |
|---|---|---|---|---|---|---|---|
| cut30_q | -8948 | +1580 | +0 | +7088 | +0 | -280 | 17 |
| cut30_t | -2752 | +0 | +0 | +5745 | +0 | +2992 | 8 |
| cut60_q | -12840 | +3780 | -3985 | +5858 | +0 | -7188 | 18 |
| cut60_t | -9712 | -520 | +0 | +4560 | +0 | -5672 | 11 |
| cut120_q | -22042 | +4140 | -4015 | +2782 | +0 | -19135 | 26 |
| cut120_t | -16178 | +2680 | +0 | -638 | +0 | -14135 | 16 |
| step60 | -55840 | -16630 | -14299 | +5872 | -5490 | -86386 | 318 |
| step120 | -58085 | -24010 | -12529 | +4012 | -6135 | -96746 | 318 |

HIGH-size trades: NY-NODE 188 (live income +409050), NP-DELTA 55 (live income +17235), NP-BOND 24 (live income +88074), NP-DOW 26 (live income -38745), konmc01 25 (live income +39000)

cut30_q: worst day -44241 (base -47721); 15 worst base days total -415572 -> -415085 (change +488)
cut30_t: worst day -47721 (base -47721); 15 worst base days total -415572 -> -418565 (change -2992)
cut60_q: worst day -44901 (base -47721); 15 worst base days total -415572 -> -411430 (change +4142)
cut60_t: worst day -44901 (base -47721); 15 worst base days total -415572 -> -415730 (change -158)
cut120_q: worst day -46401 (base -47721); 15 worst base days total -415572 -> -410730 (change +4842)
cut120_t: worst day -46401 (base -47721); 15 worst base days total -415572 -> -411232 (change +4340)
step60: worst day -42891 (base -47721); 15 worst base days total -415572 -> -398502 (change +17070)
step120: worst day -42891 (base -47721); 15 worst base days total -415572 -> -401962 (change +13610)