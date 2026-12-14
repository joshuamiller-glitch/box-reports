# GIVEBACK_READOUT_NY_EXNYPM_v1 (EX-NYPM, 14 Dec 2026): an honest read-out of the V1 giveback packs NP_giveback_v0 / NY_giveback_v0 (description only; no income rows; tape proxy; out of fold)
What the packs are: before the half sale, asked every second from the first second the best open result reaches 40 percent of the half-sale level; six members (path trees, a second tree head, logistic anchor, Mahalanobis, kNN, and a trade-level head); the relay's vote = 4 of 6 members above their line (lines_vote.json, LOW) for 5 seconds in a row with the trade above entry on that print; once per trade. The members were trained on MY tape-proxy label y_b: 'stop to entry at second s would have paid' = the price (filled one second later, above entry) later returns to entry before the bare exit AND the base exit result is below it; value 0 on rows that are not above entry at the fill. The rows: every second from the floor until the second before the engine half sale (or the exit minus 1 for trades that never sell the half). Folds: five month blocks. State baseline: a predictor that knows only the open result (7 bins) and the progress to the target (6 bins). The member 'trees_rev120' (the trade-level 'ends below entry') is not on this label and is left out of the member table (v0 keeps it as a voter; v1 drops it).
## 1(a). The members on the label they were trained on (green rows only; out of fold; against the state baseline)
### NY PM
| member | AUC on the trained label (green rows) | state baseline AUC | folds above the baseline by > 0.01 | slope | top - bottom decile (mean over folds) | SE | folds positive | passes the five-condition rule |
|---|---|---|---|---|---|---|---|---|
| trees_gb | 0.608 | 0.610 | 4/5 | 1.10 | +0.195 | 0.050 | 5/5 | YES |
| trees_rev300 | 0.488 | 0.610 | 0/5 | 0.43 | -0.060 | 0.026 | 1/5 | no |
| anchor_gb | 0.550 | 0.610 | 1/5 | 0.73 | +0.092 | 0.009 | 5/5 | no |
| maha | 0.581 | 0.610 | 1/5 | 0.62 | +0.080 | 0.021 | 5/5 | no |
| knn | 0.525 | 0.610 | 0/5 | 0.47 | +0.077 | 0.026 | 4/5 | no |
| committee | 0.606 | 0.610 | 2/5 | 1.13 | +0.193 | 0.046 | 5/5 | no |

### NY AM
| member | AUC on the trained label (green rows) | state baseline AUC | folds above the baseline by > 0.01 | slope | top - bottom decile (mean over folds) | SE | folds positive | passes the five-condition rule |
|---|---|---|---|---|---|---|---|---|
| trees_gb | 0.697 | 0.546 | 5/5 | 1.10 | +0.254 | 0.010 | 5/5 | YES |
| trees_rev300 | 0.567 | 0.546 | 3/5 | 1.03 | +0.015 | 0.016 | 4/5 | no |
| anchor_gb | 0.632 | 0.546 | 5/5 | 0.91 | +0.158 | 0.013 | 5/5 | YES |
| maha | 0.633 | 0.546 | 5/5 | 0.91 | +0.178 | 0.008 | 5/5 | YES |
| knn | 0.622 | 0.546 | 5/5 | 0.85 | +0.146 | 0.012 | 5/5 | YES |
| committee | 0.694 | 0.546 | 5/5 | 1.02 | +0.253 | 0.008 | 5/5 | YES |

## 1(b). What actually followed the vote's first fire (tape): three shares, against the same shares for all eligible rows of the same trades
'Eligible' = the floor reached, before the half level, and above entry. 'Reached the half level first' = the trade later makes its half sale before the price comes back to entry; 'returned to entry first' = the open result comes back to entry before reaching the half level (the event the stop-to-entry protects against); 'ended at the original stop' = the bare trade ends at the stop.
### NY PM (291 trades where the vote fired)
| group | rows / trades | reached the half level first | returned to entry first | ended at the original stop |
|---|---|---|---|---|
| the vote's first fire (4 of 6 members above their line, 5 s in a row, trade above entry), one per trade | 291 trades | 0.316 | 0.598 | 0.048 |
| ALL eligible rows (floor reached, before the half level, above entry) of the SAME trades (trade-weighted mean) | 170649 rows | 0.370 | 0.514 | 0.048 |
| the FIRST eligible row of the same trades | 291 rows | 0.261 | 0.660 | 0.048 |
| all eligible rows of all trades (context, trade-weighted) | 704149 rows | 0.554 | 0.338 | 0.036 |

### NY AM (638 trades where the vote fired)
| group | rows / trades | reached the half level first | returned to entry first | ended at the original stop |
|---|---|---|---|---|
| the vote's first fire (4 of 6 members above their line, 5 s in a row, trade above entry), one per trade | 638 trades | 0.340 | 0.589 | 0.034 |
| ALL eligible rows (floor reached, before the half level, above entry) of the SAME trades (trade-weighted mean) | 198906 rows | 0.420 | 0.496 | 0.034 |
| the FIRST eligible row of the same trades | 638 rows | 0.285 | 0.661 | 0.034 |
| all eligible rows of all trades (context, trade-weighted) | 889142 rows | 0.434 | 0.305 | 0.033 |

## 2. One plain line
The vote picks moments that are BETTER than the average eligible moment of the SAME trades at what it is for (returned to entry first 60% against 51% on NY PM, 59% against 50% on NY AM; reached the half level first 32% against 37% and 34% against 42%), by about 8 to 9 points of 'returned first' and 5 to 8 points less of 'reached the half'; but it is WORSE than simply acting at the FIRST eligible moment of those trades (66% and 66% returned first), because the vote waits for the give-back to show, and about a third of the fires (32 percent NY PM, 34 percent NY AM) are trades that went on to the half level anyway (the opposite risk).
## 3. Where the member skill is
- NY PM: only trees_gb passes the five-condition rule on the trained label (AUC 0.608 against a baseline of 0.610: in the 4 of 5 folds it is above the baseline by more than 0.01 but its pooled AUC equals the baseline's); the committee of the pack does NOT pass (0.606 against 0.610; above the baseline in 2 of 5 folds). So on NY PM the vote's information beyond the state is weak: the timing effect in 1(b) is mostly the state (the time it takes the trade to give back), which is what the first-eligible row shows even better.
- NY AM: the anchor, Mahalanobis and kNN members and the committee pass (committee AUC 0.694 against a baseline of 0.546, above the baseline in 5 of 5 folds): on NY AM the pack does carry information beyond the state.
- The 4-of-6 vote here includes weak members (the old v0 voter set); the v1 packs (voters 5 of 6, S 3) drop the trade-level head.
## 4. For Josh to decide
On NY PM the giveback vote is NOT better than the state alone (committee AUC equal to the baseline; the vote fires later than the first eligible moment); on NY AM it is better than the state. The dial can stay on for NY AM; for NY PM it adds a stop-to-entry and a sold third at moments that are about as good as the first eligible moment, with roughly one fire in three on trades that reach the half level anyway.
## 5. Would an answerable question make a better trigger for 'sell a third and stop to entry before the half'?
Yes in information: the EX-GATE labels that mean 'the price comes back before a new best' are the event the giveback wants, and members beat the state baseline there by far more than the giveback members do: reversal family (NY PM) back to entry before a new best AUC 0.82 against a baseline of 0.64, back by half the open profit 0.78 against 0.61, back to the last pullback low 0.84 against 0.58; NY AM 0.80 / 0.78 / 0.85 against 0.61 / 0.65 / 0.62; A2 failed break (NY PM) 0.82 against 0.65 and B1 this is the high 0.74 against 0.60. Caveat: these windows hold the position's short-term path (distance from the best, time since the best) as inputs, which carries a share of the AUC. A trigger built on rev_entry or rev_half (voted under the same five-condition rule) would be a better and more direct trigger than the current give-back head; I have not run it as a trigger (no income rows).
