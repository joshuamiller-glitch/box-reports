# ASIA / LONDON LOT RULE v2: LONDON RE-CHECK ALONE (EX-LON, 12 Dec 2026; new file; relay live code thresholds Asia 0.40, London 0.30, NY AM 0.30, NY PM 0.40; ER20 on 5-minute closes, same bar convention as v1)

## Asia books (2039 trades): tape agreement by threshold
| threshold | agreement | HIGH wrongly LOW | LOW wrongly HIGH |
|---|---|---|---|
| 0.25 | 75.7% | 2 | 493 |
| 0.30 | 83.9% | 3 | 325 |
| 0.35 | 92.8% | 3 | 143 |
| 0.40 | 99.5% | 3 | 7 |
| 0.45 | 94.5% | 109 | 3 |
| 0.50 | 91.0% | 182 | 2 |

## London books (780 trades): tape agreement by threshold
| threshold | agreement | HIGH wrongly LOW | LOW wrongly HIGH |
|---|---|---|---|
| 0.25 | 74.4% | 1 | 199 |
| 0.30 | 84.6% | 1 | 119 |
| 0.35 | 92.4% | 1 | 58 |
| 0.40 | 99.5% | 1 | 3 |
| 0.45 | 94.6% | 42 | 0 |
| 0.50 | 87.6% | 97 | 0 |

## LONDON BY BOOK (agreement at 0.30 / 0.40)
- LO-BOND: 373 trades, HIGH share 26%: 0.30 -> 81.8%, 0.35 -> 90.6%, 0.40 -> 99.2%
- LO-CRUDE: 228 trades, HIGH share 22%: 0.30 -> 85.5%, 0.35 -> 93.0%, 0.40 -> 99.6%
- kolnb09: 179 trades, HIGH share 20%: 0.30 -> 89.4%, 0.35 -> 95.5%, 0.40 -> 100.0%
READING: on the 32-week tape the LONDON books also fit 0.40 (99.5% over 780 trades; LO-CRUDE 99.6%, LO-BOND 99.2%, kolnb09 100%), not 0.30 (84.6%). Asia 0.40 (99.5%) as before. The relay's live London threshold 0.30 therefore does NOT reproduce the tape lots with my ER convention (5-minute closes labelled by open, last bar completed 5 minutes before the entry minute, 20-bar window): either the live London code computes ER on a different bar / window / lag (then 0.30 there equals 0.40 here), or the tape lots were produced with 0.40. QUESTION for the relay: the exact bar alignment and window of the London ER (and whether a London-specific lag differs from Asia). Description only.
