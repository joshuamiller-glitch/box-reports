# EVERY_SECOND_LADDER_BEHAVIOUR_LONDON_EXLON_v1 (EX-LON; ladder evaluation on out-of-fold calibrated odds; a DESCRIPTION, not a score, no gate)
NOTE (0035Z): these are the PLAIN-LINE lines 0.80 / 0.70 / 0.60 (superseded for packaging by the per-trade precision lines, see EVERY_SECOND_LADDER_PRECISION page); kept as the description the lead asked for.
READ FIRST. Decision rows of every bare LONDON trade (2848 trades, 5510361 rows), out-of-fold odds from my members path (LightGBM, all 36 inputs), linear (logistic) and the state table (open result x progress x time in trade); trees / logistic trained on a random 1 in 4 of the training rows (EXPLICIT; odds, calibration and this table use all rows); odds calibrated by isotonic regression fitted on the OTHER folds. A rung fires when the S-th (S = 2, majority of three members) largest calibrated odds among the question's skilled voters (five-condition rule, state counts as one) are at or above the dial line for K = 5 consecutive WALL seconds (each wall second carries the odds of the last engine decision row at or before it; labels exist at decision rows only, about 2.1 s apart: the description is at decision-row resolution for the labels and wall-second resolution for the runs); fewer than S voters = rung disabled. Lines: LOW 0.80 / MEDIUM 0.70 / HIGH 0.60 (low-side test 0.20 / 0.30 / 0.40), fixed defaults. Reversal question chosen: reversal rev_half (fixed by EX-GATE / the lead for all sessions). Label thresholds pooled over the history (not per fold): drift table LABEL_THRESHOLD_DRIFT_BY_QUARTER_EXGATE_v1.csv. Folds = interleaved calendar months (month index mod 5), not walk-forward.

## Voters per question (out-of-fold, five-condition rule; AUC of the member vs the state baseline)
| question | member | AUC | state baseline AUC | rules 1-5 | voter | base rate |
|---|---|---|---|---|---|---|
| B1 this is the high | path | 0.831 | 0.723 | YYYYY | YES | 0.565 |
| B1 this is the high | linear | 0.780 | 0.723 | YYYYY | YES | 0.565 |
| B1 this is the high | state | 0.723 | 0.723 | YYYY- | YES | 0.565 |
| A2 failed break | path | 0.797 | 0.751 | YYYYY | YES | 0.503 |
| A2 failed break | linear | 0.840 | 0.751 | YYYYY | YES | 0.503 |
| A2 failed break | state | 0.751 | 0.751 | YYYY- | YES | 0.503 |
| A3 straight to stop | path | 0.716 | 0.731 | YYYYn | no | 0.117 |
| A3 straight to stop | linear | 0.744 | 0.731 | YYYYn | no | 0.117 |
| A3 straight to stop | state | 0.731 | 0.731 | YYYY- | YES | 0.117 |
| A4 holding the level | path | 0.722 | 0.522 | YYYYY | YES | 0.573 |
| A4 holding the level | linear | 0.738 | 0.522 | YYYYY | YES | 0.573 |
| A4 holding the level | state | 0.522 | 0.522 | YYYY- | YES | 0.573 |
| ends at stop (p_stop) | path | 0.823 | 0.791 | YYYYY | YES | 0.097 |
| ends at stop (p_stop) | linear | 0.861 | 0.791 | YYYYY | YES | 0.097 |
| ends at stop (p_stop) | state | 0.791 | 0.791 | YYYY- | YES | 0.097 |
| new best in 300 s | path | 0.910 | 0.831 | YYYYY | YES | 0.452 |
| new best in 300 s | linear | 0.895 | 0.831 | YYYYY | YES | 0.452 |
| new best in 300 s | state | 0.831 | 0.831 | YYYY- | YES | 0.452 |
| reversal rev_entry | path | 0.843 | 0.762 | YYYYY | YES | 0.283 |
| reversal rev_entry | linear | 0.695 | 0.762 | YYYYn | no | 0.283 |
| reversal rev_entry | state | 0.762 | 0.762 | YYYY- | YES | 0.283 |
| reversal rev_half | path | 0.809 | 0.726 | YYYYY | YES | 0.412 |
| reversal rev_half | linear | 0.701 | 0.726 | YYYYn | no | 0.412 |
| reversal rev_half | state | 0.726 | 0.726 | YYYY- | YES | 0.412 |
| reversal rev_pull | path | 0.852 | 0.713 | YYYYY | YES | 0.762 |
| reversal rev_pull | linear | 0.722 | 0.713 | YYYYn | no | 0.762 |
| reversal rev_pull | state | 0.713 | 0.713 | YYYY- | YES | 0.762 |

Reversal variants on GREEN rows (path member): rev_entry: AUC 0.815 vs state 0.684 (gain +0.131, base rate 0.309); rev_half: AUC 0.817 vs state 0.682 (gain +0.135, base rate 0.420); rev_pull: AUC 0.879 vs state 0.682 (gain +0.197, base rate 0.800). Best: rev_half.

Rung status: B1 this is the high: voters ['path', 'linear', 'state']; new best in 300 s: voters ['path', 'linear', 'state']; A2 failed break: voters ['path', 'linear', 'state']; A3 straight to stop: DISABLED (fewer than S voters: ['state']); A4 holding the level: voters ['path', 'linear', 'state']; ends at stop (p_stop): voters ['path', 'linear', 'state']; reversal rev_half: voters ['path', 'state']

## Behaviour per dial (all trades; share of trades; median second since the fill of the first firing)
| dial | PAY fired | median second | PROTECT fired | median second | OUT fired | median second | any reduction | median second of the first | reduction before the fixed half level | still holding everything at the half level (of trades that reach it) | LET IT RUN blocked a sale (share of trades) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LOW | 15.7% | 3268 | 0.0% | n/a | 23.4% | 1842 | 29.8% | 2016 | 4.8% | 95.5% | 0.0% |
| MEDIUM | 24.5% | 2784 | 23.2% | 3794 | 26.5% | 1628 | 43.5% | 2290 | 16.7% | 86.3% | 0.0% |
| HIGH | 36.0% | 2627 | 39.3% | 1959 | 31.6% | 1396 | 57.1% | 1804 | 32.2% | 72.1% | 0.7% |

## Cost side and stop-outs (plain)
| dial | trades ending at the stop | of them reduced or closed first | median seconds before the stop | trades ending at the Target | of them reduced or closed BEFORE the Target (the cost side) | median seconds before the Target |
|---|---|---|---|---|---|---|
| LOW | 235 | 37.9% | 1146 | 579 | 34.7% | 1712 |
| MEDIUM | 235 | 51.1% | 1068 | 579 | 42.7% | 1656 |
| HIGH | 235 | 73.2% | 985 | 579 | 55.1% | 1525 |

## OUT by branch (first branch to fire, share of ALL trades; any = the branch fired at some point) and what reduced the trades that end at the Target / the stop first
| dial | A2 failed break first | A3 straight to stop first | ends at stop while red first | A2 any | A3 any | ends-at-stop any |
|---|---|---|---|---|---|---|
| LOW | 22.4% | 0.0% | 1.0% | 22.5% | 0.0% | 1.1% |
| MEDIUM | 24.1% | 0.0% | 2.4% | 24.4% | 0.0% | 2.9% |
| HIGH | 25.1% | 0.0% | 6.4% | 26.1% | 0.0% | 8.2% |

First reduction of the TARGET trades (share of the Target trades) and of the STOP-OUT trades, by rung:
| dial | group | pay | prot | OUT: A2 failed break | OUT: A3 straight to stop | OUT: ends at stop while red |
|---|---|---|---|---|---|---|
| LOW | Target trades | 10.5% | 0.0% | 23.0% | 0.0% | 1.2% |
| LOW | stop-out trades | 2.1% | 0.0% | 27.7% | 0.0% | 8.1% |
| MEDIUM | Target trades | 13.0% | 6.4% | 20.2% | 0.0% | 3.1% |
| MEDIUM | stop-out trades | 3.8% | 5.1% | 25.1% | 0.0% | 17.0% |
| HIGH | Target trades | 15.0% | 16.1% | 16.9% | 0.0% | 7.1% |
| HIGH | stop-out trades | 5.1% | 10.2% | 20.9% | 0.0% | 37.0% |

## The questions at the lines (trade-weighted; the eligible state of each question = where it is ASKED: A2 best >= +0.25 R and open result within 0.25 R of entry; A3 first 300 s with the best below +0.2 R; ends-at-stop only while red; B1 / reversal only while green). BASE = realised rate of the label in the eligible state; AT LINE = share of eligible rows whose aggregate odds (S-th largest among skilled voters) are at or above the line, and the realised rate on those rows
| question | eligible state | rows (eligible) | BASE rate | dial | line | share of eligible rows at or above the line | realised rate at or above the line |
|---|---|---|---|---|---|---|---|
| A2 failed break | asked state | 1256742 | 0.503 | LOW | >= 0.80 | 26.2% | 0.953 |
| A2 failed break | asked state | 1256742 | 0.503 | MEDIUM | >= 0.70 | 30.6% | 0.929 |
| A2 failed break | asked state | 1256742 | 0.503 | HIGH | >= 0.60 | 34.2% | 0.903 |
| ends at stop (p_stop) | red rows | 2759078 | 0.158 | LOW | >= 0.80 | 0.3% | 0.651 |
| ends at stop (p_stop) | red rows | 2759078 | 0.158 | MEDIUM | >= 0.70 | 0.9% | 0.741 |
| ends at stop (p_stop) | red rows | 2759078 | 0.158 | HIGH | >= 0.60 | 3.0% | 0.743 |
| B1 this is the high | green rows | 2751283 | 0.454 | LOW | >= 0.80 | 12.1% | 0.964 |
| B1 this is the high | green rows | 2751283 | 0.454 | MEDIUM | >= 0.70 | 21.4% | 0.945 |
| B1 this is the high | green rows | 2751283 | 0.454 | HIGH | >= 0.60 | 32.4% | 0.885 |
| reversal rev_half | green rows | 2658448 | 0.420 | LOW | >= 0.80 | 0.0% | n/a |
| reversal rev_half | green rows | 2658448 | 0.420 | MEDIUM | >= 0.70 | 3.6% | 0.868 |
| reversal rev_half | green rows | 2658448 | 0.420 | HIGH | >= 0.60 | 9.2% | 0.825 |
| A4 holding the level | all rows | 317141 | 0.573 | LOW | >= 0.80 | 13.5% | 0.923 |
| A4 holding the level | all rows | 317141 | 0.573 | MEDIUM | >= 0.70 | 21.9% | 0.885 |
| A4 holding the level | all rows | 317141 | 0.573 | HIGH | >= 0.60 | 37.5% | 0.807 |
| new best in 300 s | all rows | 5254407 | 0.452 | LOW | >= 0.80 | 25.9% | 0.921 |
| new best in 300 s | all rows | 5254407 | 0.452 | MEDIUM | >= 0.70 | 34.7% | 0.882 |
| new best in 300 s | all rows | 5254407 | 0.452 | HIGH | >= 0.60 | 40.1% | 0.851 |
| new best in 300 s (low-side test) | all rows | 5254407 | 0.452 | LOW | <= 0.20 | 36.5% | 0.053 |
| new best in 300 s (low-side test) | all rows | 5254407 | 0.452 | MEDIUM | <= 0.30 | 42.9% | 0.081 |
| new best in 300 s (low-side test) | all rows | 5254407 | 0.452 | HIGH | <= 0.40 | 48.6% | 0.111 |

STATED PLAINLY: in this form the ladder closes most winners at these lines; the lines are the relay's fixed defaults (LOW 0.80 / MEDIUM 0.70 / HIGH 0.60, low side 0.20 / 0.30 / 0.40), not tuned on outcomes; Josh decides. A2 and A3 are evaluated only in their asked states (labels -2 excluded), the ends-at-stop branch only while red. The urgent K = 3 form of OUT is NOT applied in this description (K = 5 for every branch).
