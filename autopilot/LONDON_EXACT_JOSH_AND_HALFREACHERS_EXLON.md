# LONDON: EXACT PER-BOOK NUMBERS AND HALF-REACHERS BELOW ZERO (EX-LON, 12 Dec 2026; EXGATE_LONDON_K10_trades_v1.csv: the EXACT London K10 trade list (cap 10k, no pair, no clip), 3000 trades 01 Jul 2024 to 09 Dec 2026; best_pts / worst_pts are in the file; reached 0.5 T = best_pts >= 0.5 x the engine target (LO-CRUDE 15, LO-BOND 30, kolnb09 20 points); day = the ET date of the entry; REPLACES the chain London numbers where the two differ; the live thresholds 0.30 are NOT in this K10 list (the exact cell uses 0.40))

| book | trades | income | worst day | largest loss | reached 0.5 T | of those: full stop (<= -0.9 R by the stop order) | of those ending below zero (n, dollars) | of those at the lock (-0.1 R to -0.9 R) | +50% then a full stop | exit words (Stop / Target / UWTime / other) |
|---|---|---|---|---|---|---|---|---|---|---|
| LO-BOND | 1400 | +83038 | -19197 | -9899 | 793 | 0 | 16, -1023 | 13 | 0 | 26 / 0 / 44 / 30% |
| LO-CRUDE | 839 | +71857 | -15724 | -10324 | 611 | 0 | 52, -65076 | 49 | 0 | 30 / 18 / 33 / 20% |
| kolnb09 | 761 | +69490 | -10108 | -7319 | 497 | 0 | 48, -36587 | 47 | 0 | 57 / 21 / 9 / 13% |

LONDON ALL THREE BOOKS: income +224385, worst day -26751, largest loss -10324, days 603 (days below half not computed: the EX-GATE definition is on the ladder rows: London history to 9 Dec 194 of 603 = 32.2%, 13 weeks 18 of 53, 6 weeks 5 of 18).
LAST 25 LONDON SESSIONS (exact, K10): sum -9333, mean -373, median -744, p10 -4573, p90 +3652, worst -8431; the five worst: 2026-11-09 -8431, 2026-10-26 -6136, 2026-11-06 -5129, 2026-10-28 -3739, 2026-11-11 -2700.
THE CHAIN TABLE (LONDON_WORST_SESSIONS_EXLON.md, tape at cap lots) is the CHAIN label: this file is the exact one; compare the sessions above.