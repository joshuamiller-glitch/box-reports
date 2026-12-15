# EVERY_SECOND_LADDER_BEHAVIOUR_ASIA_EXLON_v1 (EX-LON; ladder evaluation on out-of-fold calibrated odds; a DESCRIPTION, not a score, no gate)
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
| HIGH | 41.5% | 3608 | 73.5% | 377 | 75.9% | 199 | 90.2% | 272 | 81.2% | 26.6% | 4.1% |

## Cost side and stop-outs (plain)
| dial | trades ending at the stop | of them reduced or closed first | median seconds before the stop | trades ending at the Target | of them reduced or closed BEFORE the Target (the cost side) | median seconds before the Target |
|---|---|---|---|---|---|---|
| LOW | 1774 | 86.9% | 1164 | 1056 | 55.5% | 2618 |
| MEDIUM | 1774 | 95.7% | 1337 | 1056 | 77.6% | 2607 |
| HIGH | 1774 | 98.4% | 1327 | 1056 | 83.7% | 2536 |

## READ-OUT (plain words; description, not a score)
- All seven ladder questions have three skilled voters in Asia (path, linear, state; S = 2), so every rung is enabled at every dial.
- The ladder reduces or closes on most trades: any reduction on 68 % (LOW 0.80) / 87 % (MEDIUM 0.70) / 90 % (HIGH 0.60) of trades; the first one comes at a median 547 / 308 / 272 s after the fill. Most reductions come BEFORE the fixed half level (52 / 77 / 81 % of trades); only 60 / 31 / 27 % of the trades that reach the half level still hold everything there.
- OUT (close) fires on 62 / 69 / 76 % of trades (median second 415 / 242 / 199). Of the 1,774 trades that end at the original stop, 87 / 96 / 98 % had been reduced or closed first, a median 1,164 / 1,337 / 1,327 s before the stop.
- COST SIDE (said plainly): of the 1,056 trades that end at the Target, 55 / 78 / 84 % were reduced or closed BEFORE the Target (median 2,618 / 2,607 / 2,536 s before it). The ladder takes profit or exits on most winners as well as most losers: the OUT rung firing on 62-76 % of all trades is large because 'ends at stop' >= the line while red and 'failed break / straight to stop' fire on many trades that later recover.
- LET IT RUN blocks a sale on only 0 / 1.3 / 4.1 % of trades: A4 and 'new best in 300 s' rarely reach their line at the same time as a sale condition.
- Caveats: out-of-fold calibrated odds; labels at engine decision rows (about 2.1 s apart) carried forward to wall seconds; the three voters are two models trained on the same 36 inputs plus a state table (their errors are correlated, S = 2 of 3 is a weak vote); the odds 'ends at stop' / 'back before a new best' / 'straight to stop' partly measure PROXIMITY TO THE STOP (the state), not foresight; no income is computed.
