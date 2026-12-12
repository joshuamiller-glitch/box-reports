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
| cut30_q | -26842 | +3555 | +0 | +21262 | +0 | -2025 | 17 |
| cut30_t | -8258 | +0 | +0 | +17235 | +0 | +8978 | 8 |
| cut60_q | -38520 | +8505 | -11955 | +17572 | +0 | -24398 | 18 |
| cut60_t | -29138 | -1170 | +0 | +13680 | +0 | -16628 | 11 |
| cut120_q | -66128 | +9315 | -12045 | +8348 | +0 | -60510 | 26 |
| cut120_t | -48532 | +6030 | +0 | -1912 | +0 | -44415 | 16 |
| step60 | -251280 | -37418 | -42897 | +17618 | -16470 | -330447 | 318 |
| step120 | -261382 | -54022 | -37587 | +12038 | -18405 | -359360 | 318 |

HIGH-size trades: NY-NODE 188 (live income +409050), NP-DELTA 55 (live income +17235), NP-BOND 24 (live income +88074), NP-DOW 26 (live income -38745), konmc01 25 (live income +39000)

cut30_q: worst day -70010 (base -80450); 15 worst base days total -668925 -> -648225 (change +20700)
cut30_t: worst day -80450 (base -80450); 15 worst base days total -668925 -> -658665 (change +10260)
cut60_q: worst day -71990 (base -80450); 15 worst base days total -668925 -> -643140 (change +25785)
cut60_t: worst day -71990 (base -80450); 15 worst base days total -668925 -> -650025 (change +18900)
cut120_q: worst day -76490 (base -80450); 15 worst base days total -668925 -> -643230 (change +25695)
cut120_t: worst day -76490 (base -80450); 15 worst base days total -668925 -> -651060 (change +17865)
step60: worst day -65960 (base -80450); 15 worst base days total -668925 -> -539709 (change +129216)
step120: worst day -65960 (base -80450); 15 worst base days total -668925 -> -550562 (change +118364)
## READING (EX-NYPM)
1. CUT-HALF (never up and down a quarter / a third of the stop, at 30 / 60 / 120 s) on HIGH-size entries: it fires on 11-26 of 318 HIGH trades and nets NEGATIVE over 32 weeks at every setting (-17k to -60k): NODE loses the most (-29k to -66k: NODE entries that are down a quarter stop early often recover and win: 188 trades, 79 percent winners), DELTA +6k to +9k and DOW +8k to +18k gain (60 s quarter: DELTA +8.5k, DOW +17.6k), BOND -12k at the quarter and 0 at the third, konmc01 0. On the 15 worst days it helps +10k to +26k (best: 60 s quarter +25.8k, 120 s quarter +25.7k, 30 s quarter +20.7k): the worst day -80.5k becomes -70.0k to -76.5k. So: a book-specific piece at best (DELTA, DOW), not NODE.
2. STEP-IN (start at half, add the second half only on proof of life: best >= 0.25 x stop within 60 / 120 s): income change -330k / -359k over 32 weeks on the 318 HIGH trades (NODE -251k / -261k of +409k live = -61 / -64 percent; DELTA -37k / -54k; BOND -43k / -38k; konmc01 -16k / -18k; DOW +17.6k / +12.0k): it loses most of the HIGH-size income (the added half arrives after the run has started: late fills; trades that never show best >= 0.25 stop are not all losers) but cuts the 15 worst days by +129k / +118k (worst day -80.5k -> -66.0k): a risk-for-income trade like the cap (the cap on the same days: +290k path, half the income): the step-in is WORSE per dollar of income than the cap on the worst days: income lost per worst-day dollar saved: step-in 2.6 (330k / 129k) vs cap about 1.8 (path: -409k income / +290k days).
3. VERDICT: neither pre-half piece is a free lunch: the cut-half is small and NODE-negative (DELTA / DOW lead only); the step-in resembles the earlier thirds step-in (loses 61-64 percent of NODE HIGH-size income). The two exact cells EX-GATE builds should be: (a) CUT-HALF 60 s quarter on NP-DELTA and NP-DOW only; (b) STEP-IN 120 s on NP-DOW and NP-DELTA is not supported (DELTA -54k) except DOW (+12k): none on NODE or BOND.

CORRECTION to READING 1 (EX-NYPM): the cut-half totals over 32 weeks are -2.0k (30 s quarter), +9.0k (30 s third), -24.4k (60 s quarter), -16.6k (60 s third), -60.5k (120 s quarter), -44.4k (120 s third): NOT 'negative at every setting': the EARLY cut (30 s) is about neutral to positive in total (30 s third +9.0k with DOW +17.2k and NODE -8.3k; 30 s quarter -2.0k with DOW +21.3k, NODE -26.8k, DELTA +3.6k) and the 15 worst days +10.3k (third) / +20.7k (quarter): the earlier the cut the smaller the NODE damage; the DOW gain (+17k to +21k) is present at 30 s and 60 s. Best candidate cell for EX-GATE: CUT-HALF at 30 s, a quarter of the stop, on NP-DOW and NP-DELTA (+24.8k combined), NODE excluded.
