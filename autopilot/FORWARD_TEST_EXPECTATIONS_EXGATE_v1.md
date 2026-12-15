# FORWARD_TEST_EXPECTATIONS_EXGATE_v1 (EX-GATE; written BEFORE the live forward test; descriptive and pre-registered; no tuning, no new search)
Purpose: so that the live record can be judged against what was tested. Research only. Packs: London r3 state-counted PAY LOW (0.65) and MEDIUM (0.70); Asia r3 state-counted PAY LOW (0.75) and PROTECT_ALT LOW (0.90), K = 60 wall seconds, lines as in the r3 manifests (all four at the lines chosen on the training pages; London PROTECT and every NY cell are silent / not in this note).
Sources: tested fires per 100 trades, right share and Target trades touched: EX-LON's PACK60 cells (PACK60_FIRES_{AW,LW}.parquet, PACK60_CELLS_{AW,LW}.json), reproduced independently by EX-GATE (PACK_RIGHT_SHARE_CHECK_EXGATE_v1.md: right share within 0.011, fires per 100 within 0.3); the cells are out-of-fold replays of the bare trades 2024-07 .. 2026-12 (Asia 7,094 trades, London 2,852; last six months = entry 2026-07 onward: Asia 1,869, London 578). 'Right': PAY = the trade never makes a new best by more than 0.1 R after the fire (the bare exit price counts); PROTECT_ALT = halved before a new best AND the trade then does not end at the Target. Live trade rate: the live trades log (live_trades_NQ_20261214.csv, 2026-11-23 .. 12-13 = 2.86 weeks, 553 trades): Asia 70.0 trades per week (200 trades), London 32.6 per week (93 trades), NY AM 66.8, NY PM 24.2 (the live log is short: the rate is a first estimate).
ok
## A. Expected fires, with the live trade rate (live log 2026-11-23 .. 12-13, 2.86 weeks: Asia 70 trades per week, London 32.6)
| pack | fires per 100 trades (pooled / last six months) | live fires per week (pooled rate / last-six rate) | expected fires in 2 / 4 / 8 weeks (pooled rate) |
|---|---|---|---|
| London PAY LOW @0.65 (state-counted) | 21.2 / 17.3 | 6.9 / 5.6 | 14 / 28 / 55 |
| London PAY MEDIUM @0.70 (state-counted) | 17.3 / 14.4 | 5.6 / 4.7 | 11 / 23 / 45 |
| Asia PAY LOW @0.75 (state-counted) | 10.2 / 6.4 | 7.1 / 4.5 | 14 / 28 / 57 |
| Asia PROTECT_ALT LOW @0.90 (state-counted) | 4.9 / 4.4 | 3.4 / 3.1 | 7 / 14 / 27 |

## B. Right-share band at the number of fires expected (binomial; p0 = the tested pooled right share; 90% band = 5th to 95th percentile of the observed share; lower 95% bound = largest share that still has probability <= 5% under p0)
| pack | tested right share (pooled / last six) | weeks | expected fires n | 90% band of the observed share | lower 95% bound | chance the observed share is below 0.80 if p = p0 | chance it is below 0.80 if the true share were 0.70 |
|---|---|---|---|---|---|---|---|
| London PAY LOW @0.65 (state-counted) | 0.805 / 0.810 | 2 | 14 | 0.64 - 0.93 | 0.64 | 53% | 84% |
| London PAY LOW @0.65 (state-counted) | 0.805 / 0.810 | 4 | 28 | 0.68 - 0.93 | 0.68 | 47% | 89% |
| London PAY LOW @0.65 (state-counted) | 0.805 / 0.810 | 8 | 55 | 0.71 - 0.89 | 0.71 | 38% | 93% |
| London PAY MEDIUM @0.70 (state-counted) | 0.870 / 0.867 | 2 | 11 | 0.73 - 1.00 | 0.73 | 16% | 69% |
| London PAY MEDIUM @0.70 (state-counted) | 0.870 / 0.867 | 4 | 23 | 0.74 - 0.96 | 0.74 | 17% | 86% |
| London PAY MEDIUM @0.70 (state-counted) | 0.870 / 0.867 | 8 | 45 | 0.78 - 0.96 | 0.78 | 6% | 91% |
| Asia PAY LOW @0.75 (state-counted) | 0.803 / 0.767 | 2 | 14 | 0.64 - 0.93 | 0.64 | 54% | 84% |
| Asia PAY LOW @0.75 (state-counted) | 0.803 / 0.767 | 4 | 28 | 0.68 - 0.93 | 0.68 | 48% | 89% |
| Asia PAY LOW @0.75 (state-counted) | 0.803 / 0.767 | 8 | 57 | 0.72 - 0.89 | 0.72 | 45% | 95% |
| Asia PROTECT_ALT LOW @0.90 (state-counted) | 0.845 / 0.855 | 2 | 7 | 0.57 - 1.00 | 0.57 | 30% | 67% |
| Asia PROTECT_ALT LOW @0.90 (state-counted) | 0.845 / 0.855 | 4 | 14 | 0.64 - 1.00 | 0.64 | 37% | 84% |
| Asia PROTECT_ALT LOW @0.90 (state-counted) | 0.845 / 0.855 | 8 | 27 | 0.74 - 0.96 | 0.74 | 23% | 86% |

How many live fires make "below 0.80" a signal and not noise: the observed right share that is below the lower 95% bound of a true share of 0.80 (one-sided) at n fires:
| fires n | 10 | 20 | 30 | 50 | 80 | 120 |
|---|---|---|---|---|---|---|
| lower 95% bound, p = 0.80 | 0.60 | 0.65 | 0.67 | 0.70 | 0.72 | 0.74 |
| lower 95% bound, p = 0.85 | 0.70 | 0.70 | 0.73 | 0.76 | 0.79 | 0.79 |
| lower 95% bound, p = 0.87 | 0.70 | 0.75 | 0.77 | 0.78 | 0.80 | 0.82 |

Fires per 100 trades band (given N live trades, fires ~ Binomial(N, rate)): 99% central band of the number of fires for N = 100 / 200 / 400 live trades:
| pack | rate | N = 100 | N = 200 | N = 400 |
|---|---|---|---|---|
| London PAY LOW @0.65 (state-counted) | pooled 21.2% | 11-32 | 28-58 | 64-106 |
| London PAY LOW @0.65 (state-counted) | last six 17.3% | 8-28 | 21-49 | 50-89 |
| London PAY MEDIUM @0.70 (state-counted) | pooled 17.3% | 8-28 | 22-49 | 50-89 |
| London PAY MEDIUM @0.70 (state-counted) | last six 14.4% | 6-24 | 17-42 | 40-76 |
| Asia PAY LOW @0.75 (state-counted) | pooled 10.2% | 3-19 | 10-32 | 26-57 |
| Asia PAY LOW @0.75 (state-counted) | last six 6.4% | 1-13 | 5-23 | 14-39 |
| Asia PROTECT_ALT LOW @0.90 (state-counted) | pooled 4.9% | 0-11 | 3-18 | 9-31 |
| Asia PROTECT_ALT LOW @0.90 (state-counted) | last six 4.4% | 0-10 | 2-17 | 8-29 |
## C. What it costs (label-based, from the bare engine replay path; one third of the original lots sold at the fire, act cost $30, fill one second after the carried decision row; R = whole-trade R as in LADDER_INSURANCE_SPEC_EXGATE_v1.md; premium = R given up where the bare trade did better afterwards, payout = R saved where it did worse; a description, not a gate and not an income claim)
| pack | subset | trades | fires per 100 trades | Target trades touched per 100 trades (share of Target trades) | premium / payout / NET R per trade | worst day without -> with (sum of trade R, same day) | mean of the worst 5 days without -> with |
|---|---|---|---|---|---|---|---|
| London PAY LOW @0.65 | last six months | 578 | 17.3 | 3.6 (15.0%) | 0.012 / 0.010 / -0.002 | -4.35 -> -4.35 | -2.39 -> -2.39 |
| London PAY LOW @0.65 | pooled | 2,852 | 21.2 | 3.8 (18.6%) | 0.012 / 0.009 / -0.003 | -4.35 -> -4.35 | -3.20 -> -3.11 |
| London PAY MEDIUM @0.70 | last six months | 578 | 14.4 | 2.8 (11.4%) | 0.010 / 0.008 / -0.002 | -4.35 -> -4.35 | -2.39 -> -2.39 |
| London PAY MEDIUM @0.70 | pooled | 2,852 | 17.3 | 3.0 (14.8%) | 0.010 / 0.007 / -0.002 | -4.35 -> -4.35 | -3.20 -> -3.08 |
| Asia PAY LOW @0.75 + PROTECT_ALT LOW @0.90 (the pack) | last six months | 1,869 | 6.8 | 0.43 (2.2%) | 0.024 / 0.020 / -0.004 | -15.63 -> -14.90 | -12.28 -> -11.87 |
| Asia PAY LOW @0.75 + PROTECT_ALT LOW @0.90 (the pack) | pooled | 7,094 | 10.5 | 0.44 (2.9%) | 0.021 / 0.022 / 0.000 | -15.63 -> -14.90 | -13.31 -> -12.28 |
| Asia PAY LOW @0.75 only | last six months | 1,869 | 6.4 | 0.38 (1.9%) | 0.013 / 0.012 / -0.001 | -15.63 -> -14.90 | -12.28 -> -12.00 |
| Asia PAY LOW @0.75 only | pooled | 7,094 | 10.1 | 0.37 (2.5%) | 0.013 / 0.013 / 0.000 | -15.63 -> -14.90 | -13.31 -> -12.68 |
| Asia PROTECT_ALT LOW @0.90 only | last six months | 1,869 | 4.4 | 0.21 (1.1%) | 0.011 / 0.009 / -0.002 | -15.63 -> -15.09 | -12.28 -> -12.04 |
| Asia PROTECT_ALT LOW @0.90 only | pooled | 7,094 | 4.9 | 0.20 (1.3%) | 0.008 / 0.008 / 0.000 | -15.63 -> -15.09 | -13.31 -> -12.80 |
Plain reading: the insurance is cheap and small. Net per trade is between -0.004 R and 0.000 R. The worst day moves by 0 R (London) to 0.7 R (Asia, from -15.6 to -14.9: the worst day is a many-trade day, the sale touches few of its trades); Target trades touched are 2-4 per 100 trades in London (11-19% of Target trades) and under 0.5 per 100 in Asia (2-3% of Target trades). Worst day = the day with the lowest sum of trade results in R (equal weight per trade, lot sizes ignored; a rough tail measure). Mean result per trade without -> with: London 0.054 -> 0.052 (last six), Asia 0.056 -> 0.052 (last six). Tail by trade (5th percentile of trade R) does not move (-1.0 -> -1.0): this pack does not reduce stop-outs; it sells a third into strength.

## D. PRE-REGISTERED TRIPWIRES: what live result says 'the pack does not behave as tested'
Each is evaluated per pack on its own live fires, with the same definitions as above (right = pay_right / halved-before-new-best-and-not-Target recomputed from the live prints by EX-GATE; the fire is the live sale or the logged would-be sale at the carried decision row). Stated now, not changed after seeing the live record.
1. RIGHT SHARE, evaluated once the pack has 30 live fires, again at 50, and at the end of weeks 2 / 4 / 8: trip if the right count is below the 5th-percentile count of Binomial(n, tested pooled share): n = 30: London PAY LOW fewer than 20 right (share below 0.67), London PAY MEDIUM fewer than 23 (0.77), Asia PAY LOW fewer than 20 (0.67), Asia PROTECT_ALT fewer than 22 (0.73); n = 50: fewer than 35 (0.70), 39 (0.78), 35 (0.70), 38 (0.76). Below 0.80 alone is NOT a trip: if the true share is exactly the tested 0.80 the observed share is below 0.80 about half the time (table B). Asia PAY LOW has a last-six-months right share of 0.767 (the pooled 0.803 is the pre-registered baseline; a result in 0.67-0.80 is 'weaker than tested, not broken').
2. FIRES RATE, evaluated over every 100 live trades of the session once 200 live trades have passed: trip if the number of fires is outside the 99% band of the table above (the band between the last-six-months rate and the pooled rate: London PAY LOW outside 21-58 for 200 trades, London PAY MEDIUM 17-49, Asia PAY LOW 5-32, Asia PROTECT_ALT 2-18).
3. BROKEN-PACK LINE (the relay's sanity line): in any window of 100 live trades the pack acts on more than twice the pooled rate (London PAY LOW above 42, London PAY MEDIUM above 35, Asia PAY LOW above 20, Asia PROTECT_ALT above 10) = the pack is acting on nearly every trade: stop and inspect.
4. SILENT PACK: zero live fires in the first 2 weeks of a pack whose expected number is 7 or more in 2 weeks (all four are: 14, 11, 14, 7; chance of zero by luck under 0.1%) = the pack is not firing as built (feed or input problem).
5. TARGET TRADES TOUCHED: more than twice the tested Target trades touched per 100 trades over a 4-week window (London PAY LOW above 7.6, MEDIUM above 6.0, Asia PAY above 0.9 per 100 trades, Asia PROTECT_ALT above 0.4) = the sale is cutting winners more than tested.
6. COST: net R per trade of the live fires (same arithmetic) below -0.05 R per trade of the session's trades over 8 weeks (about 10 times the tested -0.004 to 0.000 R) = the insurance costs more than the label price.
What is NOT a trip: a right share between the lower bound and 0.80 (noise at these counts: the table B bands), a single bad week, fires per 100 inside the 99% band.

## E. Limits (said plainly)
- The live log is 2.86 weeks, 553 trades across all sessions: the live rate (trades per week) is a first estimate and the fires per week scale with it (Asia 70 trades per week is higher than the replay's roughly 60; London 32.6).
- The tested numbers are out-of-fold replays on the bare trades. Live books, live lots and live cuts differ from the bare replay: the bare replay has no live cuts, so live fires happen only on trades still open; fires and right shares can drift from the tested ones for that reason alone (a reason to look at the table B bands before calling a drift).
- The cost table is label-based from the bare path, equal-weight R per trade; the worst-day figure sums trade R of a calendar entry day (ET) irrespective of lot size. No engine replay, no dollars, no income claim.
- London PROTECT_ALT is silent (best cell 0.75 right); Asia MEDIUM / HIGH are silent; NY PM / NY AM PAY are pending EX-NYPM's recomputation (his corrected quote: NY PM 0.734 / 0.524, NY AM 0.735 / 0.742 at persist 60): not part of this note.
