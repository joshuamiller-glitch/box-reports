# PAIR COUNT RULE VARIANTS vs EX-GATE KC10 PER-NIGHT COUNTS (EX-LON, 12 Dec 2026; my engine TAPE, 62 common nights, chain: match = my dropped AND halved equal EX-GATE n_dropped / n_halved on the night; ratio = |last exit points| / the original stop; rows differ ONLY in what counts as a stop)

| variant | nights matching (of 62) | dropped total (exact 159) | halved total (exact 77) | armed nights (stops >= 3) | counted stops total |
|---|---|---|---|---|---|
| strict 0.9 (spec) | 58 | 153 | 83 | 29 | 164 |
| Stop word, ratio >= 0.40 | 32 | 274 | 91 | 40 | 288 |
| Stop word, ratio >= 0.45 | 33 | 257 | 91 | 40 | 275 |
| Stop word, ratio >= 0.50 | 50 | 187 | 77 | 31 | 202 |
| Stop word, ratio >= 0.55 | 56 | 164 | 88 | 29 | 173 |
| Stop word, ratio >= 0.60 | 57 | 158 | 83 | 29 | 170 |
| Stop word, ratio >= 0.70 | 57 | 157 | 83 | 29 | 168 |
| Stop word, ratio >= 0.85 | 57 | 154 | 83 | 29 | 165 |
| any exit with ratio >= 0.45 | 15 | 369 | 121 | 54 | 424 |
| any exit with ratio >= 0.85 | 43 | 196 | 97 | 34 | 205 |
| any non-target exit (loss) | 10 | 442 | 129 | 58 | 526 |
| word Stop, any price | 8 | 461 | 94 | 58 | 543 |
| Stop-word at ratio >= 0.45 OR time exit >= 0.85 | 26 | 292 | 99 | 45 | 315 |

BEST: strict 0.9 (spec) (58 of 62). EX-GATE exact armed nights in these 62: 27.
READING: NO variant reaches 62 of 62; the SPEC rule (stop-order word AND ratio >= 0.9 of the original stop) is the best at 58 of 62. The 'count lock exits at ratio >= 0.45' variant OVERCOUNTS: counted stops 275 vs 164 (+68%), armed nights 40 vs 29 on my tape (EX-GATE exact: 27 of the 62), dropped 257 vs exact 159, matching only 33 nights; thresholds 0.40 / 0.45 give 32 / 33, 0.50 gives 50 (dropped 187), 0.55 gives 56 (164), 0.60 / 0.70 give 57, 0.85 gives 57, the spec 0.9 gives 58. The match curve is flat from 0.6 to 0.9 and drops below 0.55: the engine's counting threshold is somewhere between 0.55 and 0.9 on these nights (or the engine's exit prices differ slightly): the four mismatch nights are not repaired by any ratio threshold alone. 'Any exit' and 'word Stop at any price' variants match only 8-15 nights. WHAT THE VARIANT DOES (item 2): at 0.45 the arm rate on my tape goes 29 -> 40 of 62 nights (47% -> 65%), the counted stops per night 2.6 -> 4.4 (mean over 62 nights), the third stop comes earlier, and the dropped entries 153 -> 257: it is NOT a better fit; the relay should code the spec rule as written. If EX-GATE's list shows the engine counts the AS-FADE lock exits on the four nights, the rule would have to be per-book (an extra condition) and the 62 nights are not enough to pin it.
