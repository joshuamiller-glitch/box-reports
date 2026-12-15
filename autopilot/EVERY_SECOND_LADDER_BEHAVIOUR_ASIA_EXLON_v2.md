# EVERY_SECOND_LADDER_BEHAVIOUR_ASIA_EXLON_v1 (EX-LON; ladder evaluation on out-of-fold calibrated odds; a DESCRIPTION, not a score, no gate)
NOTE (0035Z): these are the PLAIN-LINE lines 0.80 / 0.70 / 0.60 (superseded for packaging by the per-trade precision lines, see EVERY_SECOND_LADDER_PRECISION page); kept as the description the lead asked for.
READ FIRST. Decision rows of every bare ASIA trade (7115 trades, 15754191 rows), out-of-fold odds from my members path (LightGBM, all 36 inputs), linear (logistic) and the state table (open result x progress x time in trade); trees / logistic trained on a random 1 in 4 of the training rows (EXPLICIT; odds, calibration and this table use all rows); odds calibrated by isotonic regression fitted on the OTHER folds. A rung fires when the S-th (S = 2, majority of three members) largest calibrated odds among the question's skilled voters (five-condition rule, state counts as one) are at or above the dial line for K = 5 consecutive WALL seconds (each wall second carries the odds of the last engine decision row at or before it; labels exist at decision rows only, about 2.1 s apart: the description is at decision-row resolution for the labels and wall-second resolution for the runs); fewer than S voters = rung disabled. Lines: LOW 0.80 / MEDIUM 0.70 / HIGH 0.60 (low-side test 0.20 / 0.30 / 0.40), fixed defaults. Reversal question chosen: reversal rev_half (fixed by EX-GATE / the lead for all sessions). Label thresholds pooled over the history (not per fold): drift table LABEL_THRESHOLD_DRIFT_BY_QUARTER_EXGATE_v1.csv. Folds = interleaved calendar months (month index mod 5), not walk-forward.

## Voters per question (out-of-fold, five-condition rule; AUC of the member vs the state baseline)
| question | member | AUC | state baseline AUC | rules 1-5 | voter | base rate |
|---|---|---|---|---|---|---|
| B1 this is the high | path | 0.808 | 0.696 | YYYYY | YES | 0.550 |
| B1 this is the high | linear | 0.767 | 0.696 | YYYYY | YES | 0.550 |
| B1 this is the high | state | 0.696 | 0.696 | YYYY- | YES | 0.550 |
| A2 failed break | path | 0.839 | 0.772 | YYYYY | YES | 0.712 |
| A2 failed break | linear | 0.843 | 0.772 | YYYYY | YES | 0.712 |
| A2 failed break | state | 0.772 | 0.772 | YYYY- | YES | 0.712 |
| A3 straight to stop | path | 0.761 | 0.747 | YYYYY | YES | 0.507 |
| A3 straight to stop | linear | 0.791 | 0.747 | YYYYY | YES | 0.507 |
| A3 straight to stop | state | 0.747 | 0.747 | YYYY- | YES | 0.507 |
| A4 holding the level | path | 0.718 | 0.520 | YYYYY | YES | 0.547 |
| A4 holding the level | linear | 0.718 | 0.520 | YYYYY | YES | 0.547 |
| A4 holding the level | state | 0.520 | 0.520 | YYYY- | YES | 0.547 |
| ends at stop (p_stop) | path | 0.830 | 0.713 | YYYYY | YES | 0.311 |
| ends at stop (p_stop) | linear | 0.814 | 0.713 | YYYYY | YES | 0.311 |
| ends at stop (p_stop) | state | 0.713 | 0.713 | YYYY- | YES | 0.311 |
| new best in 300 s | path | 0.911 | 0.785 | YYYYY | YES | 0.422 |
| new best in 300 s | linear | 0.892 | 0.785 | YYYYY | YES | 0.422 |
| new best in 300 s | state | 0.785 | 0.785 | YYYY- | YES | 0.422 |
| reversal rev_entry | path | 0.835 | 0.739 | YYYYY | YES | 0.428 |
| reversal rev_entry | linear | 0.765 | 0.739 | YYYYY | YES | 0.428 |
| reversal rev_entry | state | 0.739 | 0.739 | YYYY- | YES | 0.428 |
| reversal rev_half | path | 0.812 | 0.717 | YYYYY | YES | 0.555 |
| reversal rev_half | linear | 0.766 | 0.717 | YYYYY | YES | 0.555 |
| reversal rev_half | state | 0.717 | 0.717 | YYYY- | YES | 0.555 |
| reversal rev_pull | path | 0.884 | 0.737 | YYYYY | YES | 0.823 |
| reversal rev_pull | linear | 0.765 | 0.737 | YYYYY | YES | 0.823 |
| reversal rev_pull | state | 0.737 | 0.737 | YYYY- | YES | 0.823 |

Reversal variants on GREEN rows (path member): rev_entry: AUC 0.841 vs state 0.746 (gain +0.095, base rate 0.354); rev_half: AUC 0.827 vs state 0.718 (gain +0.109, base rate 0.459); rev_pull: AUC 0.905 vs state 0.690 (gain +0.215, base rate 0.841). Best: rev_half.

Rung status: B1 this is the high: voters ['path', 'linear', 'state']; new best in 300 s: voters ['path', 'linear', 'state']; A2 failed break: voters ['path', 'linear', 'state']; A3 straight to stop: voters ['path', 'linear', 'state']; A4 holding the level: voters ['path', 'linear', 'state']; ends at stop (p_stop): voters ['path', 'linear', 'state']; reversal rev_half: voters ['path', 'linear', 'state']

## Behaviour per dial (all trades; share of trades; median second since the fill of the first firing)
| dial | PAY fired | median second | PROTECT fired | median second | OUT fired | median second | any reduction | median second of the first | reduction before the fixed half level | still holding everything at the half level (of trades that reach it) | LET IT RUN blocked a sale (share of trades) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LOW | 14.1% | 10142 | 37.1% | 3663 | 62.1% | 415 | 67.9% | 547 | 51.6% | 60.3% | 0.0% |
| MEDIUM | 25.9% | 6104 | 72.0% | 420 | 68.9% | 242 | 86.9% | 308 | 77.3% | 31.3% | 1.3% |
| HIGH | 41.5% | 3608 | 73.5% | 377 | 75.9% | 199 | 90.1% | 273 | 81.2% | 26.6% | 4.1% |

## Cost side and stop-outs (plain)
| dial | trades ending at the stop | of them reduced or closed first | median seconds before the stop | trades ending at the Target | of them reduced or closed BEFORE the Target (the cost side) | median seconds before the Target |
|---|---|---|---|---|---|---|
| LOW | 1774 | 86.9% | 1164 | 1056 | 55.5% | 2618 |
| MEDIUM | 1774 | 95.7% | 1337 | 1056 | 77.6% | 2607 |
| HIGH | 1774 | 98.4% | 1327 | 1056 | 83.5% | 2554 |

## OUT by branch (first branch to fire, share of ALL trades; any = the branch fired at some point) and what reduced the trades that end at the Target / the stop first
| dial | A2 failed break first | A3 straight to stop first | ends at stop while red first | A2 any | A3 any | ends-at-stop any |
|---|---|---|---|---|---|---|
| LOW | 41.8% | 8.2% | 12.0% | 50.5% | 12.7% | 18.4% |
| MEDIUM | 40.0% | 15.2% | 13.7% | 53.3% | 22.1% | 26.8% |
| HIGH | 39.7% | 20.7% | 15.5% | 57.2% | 28.4% | 42.4% |

First reduction of the TARGET trades (share of the Target trades) and of the STOP-OUT trades, by rung:
| dial | group | pay | prot | OUT: A2 failed break | OUT: A3 straight to stop | OUT: ends at stop while red |
|---|---|---|---|---|---|---|
| LOW | Target trades | 1.1% | 9.0% | 32.4% | 4.0% | 9.0% |
| LOW | stop-out trades | 0.3% | 7.9% | 30.0% | 18.9% | 29.8% |
| MEDIUM | Target trades | 0.7% | 46.5% | 10.3% | 9.8% | 10.3% |
| MEDIUM | stop-out trades | 0.2% | 26.7% | 11.0% | 27.1% | 30.7% |
| HIGH | Target trades | 1.0% | 44.7% | 12.6% | 15.1% | 10.1% |
| HIGH | stop-out trades | 0.2% | 23.7% | 10.0% | 35.6% | 28.9% |

## The questions at the lines (trade-weighted; the eligible state of each question = where it is ASKED: A2 best >= +0.25 R and open result within 0.25 R of entry; A3 first 300 s with the best below +0.2 R; ends-at-stop only while red; B1 / reversal only while green). BASE = realised rate of the label in the eligible state; AT LINE = share of eligible rows whose aggregate odds (S-th largest among skilled voters) are at or above the line, and the realised rate on those rows
| question | eligible state | rows (eligible) | BASE rate | dial | line | share of eligible rows at or above the line | realised rate at or above the line |
|---|---|---|---|---|---|---|---|
| A2 failed break | asked state | 3264435 | 0.712 | LOW | >= 0.80 | 44.3% | 0.953 |
| A2 failed break | asked state | 3264435 | 0.712 | MEDIUM | >= 0.70 | 53.4% | 0.921 |
| A2 failed break | asked state | 3264435 | 0.712 | HIGH | >= 0.60 | 66.5% | 0.870 |
| A3 straight to stop | asked state | 563696 | 0.506 | LOW | >= 0.80 | 22.5% | 0.889 |
| A3 straight to stop | asked state | 563696 | 0.506 | MEDIUM | >= 0.70 | 35.0% | 0.848 |
| A3 straight to stop | asked state | 563696 | 0.506 | HIGH | >= 0.60 | 40.6% | 0.821 |
| ends at stop (p_stop) | red rows | 4953887 | 0.445 | LOW | >= 0.80 | 12.9% | 0.933 |
| ends at stop (p_stop) | red rows | 4953887 | 0.445 | MEDIUM | >= 0.70 | 18.1% | 0.895 |
| ends at stop (p_stop) | red rows | 4953887 | 0.445 | HIGH | >= 0.60 | 28.5% | 0.811 |
| B1 this is the high | green rows | 10800304 | 0.381 | LOW | >= 0.80 | 3.7% | 0.924 |
| B1 this is the high | green rows | 10800304 | 0.381 | MEDIUM | >= 0.70 | 7.0% | 0.875 |
| B1 this is the high | green rows | 10800304 | 0.381 | HIGH | >= 0.60 | 12.7% | 0.801 |
| reversal rev_half | green rows | 10012581 | 0.458 | LOW | >= 0.80 | 6.1% | 0.920 |
| reversal rev_half | green rows | 10012581 | 0.458 | MEDIUM | >= 0.70 | 19.5% | 0.862 |
| reversal rev_half | green rows | 10012581 | 0.458 | HIGH | >= 0.60 | 27.8% | 0.815 |
| A4 holding the level | all rows | 973281 | 0.547 | LOW | >= 0.80 | 11.0% | 0.919 |
| A4 holding the level | all rows | 973281 | 0.547 | MEDIUM | >= 0.70 | 20.1% | 0.872 |
| A4 holding the level | all rows | 973281 | 0.547 | HIGH | >= 0.60 | 34.1% | 0.790 |
| new best in 300 s | all rows | 15141771 | 0.422 | LOW | >= 0.80 | 19.5% | 0.915 |
| new best in 300 s | all rows | 15141771 | 0.422 | MEDIUM | >= 0.70 | 27.6% | 0.875 |
| new best in 300 s | all rows | 15141771 | 0.422 | HIGH | >= 0.60 | 35.6% | 0.828 |
| new best in 300 s (low-side test) | all rows | 15141771 | 0.422 | LOW | <= 0.20 | 36.0% | 0.055 |
| new best in 300 s (low-side test) | all rows | 15141771 | 0.422 | MEDIUM | <= 0.30 | 44.7% | 0.089 |
| new best in 300 s (low-side test) | all rows | 15141771 | 0.422 | HIGH | <= 0.40 | 50.9% | 0.120 |

STATED PLAINLY: in this form the ladder closes most winners at these lines; the lines are the relay's fixed defaults (LOW 0.80 / MEDIUM 0.70 / HIGH 0.60, low side 0.20 / 0.30 / 0.40), not tuned on outcomes; Josh decides. A2 and A3 are evaluated only in their asked states (labels -2 excluded), the ends-at-stop branch only while red. The urgent K = 3 form of OUT is NOT applied in this description (K = 5 for every branch).
