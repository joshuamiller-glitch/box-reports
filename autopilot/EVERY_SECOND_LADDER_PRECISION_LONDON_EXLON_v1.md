# EVERY_SECOND_LADDER_PRECISION_LONDON_EXLON_v1 (EX-LON, relay order 0035Z; research read-out, a description, not a score)
TOP LINES (plain words; the chosen lines are in the dial table below):
- LONDON, ALL MONTHS: at LOW, the ladder touches 67.5% of trades, is right on 81.4% of them, catches 48.1% of stop-outs a median 2353 s early, and touches 67.0% of Target trades (first rung to fire: {'OUT': 0, 'PAY': 78, 'PROTECT': 1843}).
- LONDON, LAST SIX MONTHS (2026-07 .. 2026-12): at LOW, the ladder touches 67.0% of trades, is right on 78.6% of them, catches 48.4% of stop-outs a median 2328 s early, and touches 67.1% of Target trades (first rung to fire: {'OUT': 0, 'PAY': 18, 'PROTECT': 369}).
- LONDON, ALL MONTHS: at MEDIUM, the ladder touches 67.6% of trades, is right on 81.5% of them, catches 48.1% of stop-outs a median 2353 s early, and touches 67.2% of Target trades (first rung to fire: {'OUT': 0, 'PAY': 108, 'PROTECT': 1818}).
- LONDON, LAST SIX MONTHS (2026-07 .. 2026-12): at MEDIUM, the ladder touches 67.0% of trades, is right on 79.1% of them, catches 48.4% of stop-outs a median 2328 s early, and touches 67.1% of Target trades (first rung to fire: {'OUT': 0, 'PAY': 22, 'PROTECT': 365}).
- LONDON, ALL MONTHS: at HIGH, the ladder touches 67.7% of trades, is right on 81.6% of them, catches 48.1% of stop-outs a median 2353 s early, and touches 67.2% of Target trades (first rung to fire: {'OUT': 0, 'PAY': 129, 'PROTECT': 1798}).
- LONDON, LAST SIX MONTHS (2026-07 .. 2026-12): at HIGH, the ladder touches 67.0% of trades, is right on 79.6% of them, catches 48.4% of stop-outs a median 2328 s early, and touches 67.1% of Target trades (first rung to fire: {'OUT': 0, 'PAY': 26, 'PROTECT': 361}).

READ FIRST. Out-of-fold calibrated odds (nested isotonic), five-condition voter rule (state counts as one, S = 2 of three; on the 'ends at stop while red' branch the five conditions were re-read on RED rows only and the state member does not vote there), runs of K = 5 consecutive WALL seconds (odds of the last engine decision row carried forward; the per-second state, windows, green / red and the 'right' definitions are exact per second from my per-second price tables). Trees / logistic trained on a random 1 in 4 of the training rows (EXPLICIT). Folds = interleaved calendar months (night label, month index mod 5), not walk-forward. Label thresholds pooled over the history (not per fold): drift table LABEL_THRESHOLD_DRIFT_BY_QUARTER_EXGATE_v1.csv. 'RIGHT': OUT = the bare trade's result from the fire to its exit is below the result of closing at the fire (price one second later, after the act cost 38 dollars / (lots x 20 x stop points) in R) [strict: the trade ended at the original stop]; PAY = the trade never makes a new best by more than 0.1 R after the fire; PROTECT = the open profit is halved before a new best after the fire (EX-GATE rev_half at the carried decision row). The veto on PAY, PROTECT and OUT: A4 holding the level or 'new best in 300 s' at or above 0.80 (fixed). Lines are per rung over a grid 0.60 .. 0.97; PAY needs is_high >= line AND new_best_300 <= 1 - line.
Enabled questions (>= S voters): p_is_high: ['path', 'linear', 'state'], p_new_best_300: ['path', 'linear', 'state'], p_hold_level: ['path', 'linear', 'state'], p_back: ['path', 'linear', 'state'], p_failed_break: ['linear', 'state'], p_straight_stop: ['linear', 'state'], p_stop: ['path', 'linear'], p_sn_tighten_1: ['path', 'linear', 'state'], p_sn_tighten_2: ['path', 'linear', 'state'], p_sn_entry: ['path', 'linear', 'state']

## Per-line tables (all trades, out of fold)
### OUT direct close (all trades)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 30.3% | 0.475 | 0.175 | 64.3% | 768 | 33.0% |
| 0.65 | 29.2% | 0.474 | 0.175 | 62.1% | 727 | 32.8% |
| 0.70 | 26.9% | 0.465 | 0.150 | 48.9% | 798 | 30.6% |
| 0.75 | 25.7% | 0.464 | 0.139 | 43.4% | 930 | 29.7% |
| 0.80 | 24.5% | 0.481 | 0.145 | 43.0% | 955 | 29.0% |
| 0.85 | 22.9% | 0.490 | 0.138 | 38.3% | 1172 | 26.3% |
| 0.90 | 21.2% | 0.502 | 0.136 | 34.9% | 1326 | 23.5% |
| 0.95 | 0.6% | 0.375 | 0.188 | 1.3% | 9 | 0.2% |
| 0.97 | 0.5% | 0.333 | 0.133 | 0.9% | 8 | 0.2% |

### PAY (all trades)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 34.1% | 0.676 | 0.000 | 12.3% | 2971 | 31.6% |
| 0.65 | 29.0% | 0.742 | 0.000 | 10.6% | 3021 | 27.6% |
| 0.70 | 23.7% | 0.837 | 0.000 | 7.2% | 3118 | 21.6% |
| 0.75 | 20.6% | 0.879 | 0.000 | 6.4% | 2693 | 18.8% |
| 0.80 | 17.5% | 0.902 | 0.000 | 5.1% | 2613 | 16.6% |
| 0.85 | 13.9% | 0.942 | 0.000 | 4.3% | 2414 | 12.8% |
| 0.90 | 10.1% | 0.962 | 0.000 | 3.8% | 2748 | 9.5% |
| 0.95 | 1.3% | 0.919 | 0.000 | 0.0% | n/a | 1.6% |
| 0.97 | 0.9% | 0.880 | 0.000 | 0.0% | n/a | 1.2% |

### PROTECT (all trades)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 67.0% | 0.803 | 0.000 | 48.1% | 2353 | 66.8% |
| 0.65 | 58.4% | 0.816 | 0.000 | 42.1% | 2345 | 58.5% |
| 0.70 | 46.6% | 0.841 | 0.000 | 36.2% | 2328 | 45.1% |
| 0.75 | 38.2% | 0.872 | 0.000 | 31.1% | 2310 | 36.1% |
| 0.80 | 19.0% | 0.898 | 0.000 | 14.0% | 2864 | 19.3% |
| 0.85 | 11.2% | 0.921 | 0.000 | 9.8% | 2853 | 12.1% |
| 0.90 | 0.4% | 1.000 | 0.000 | 0.0% | n/a | 0.3% |
| 0.95 | 0.2% | 0.800 | 0.000 | 0.0% | n/a | 0.2% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |

## Per-line tables, MOST RECENT SIX MONTHS (nights from 2026-07-01; out of fold)
### OUT direct close (2026-07 .. 2026-12)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 33.2% | 0.495 | 0.208 | 62.5% | 845 | 32.1% |
| 0.65 | 32.4% | 0.487 | 0.203 | 59.4% | 835 | 32.1% |
| 0.70 | 29.2% | 0.462 | 0.160 | 42.2% | 1154 | 29.3% |
| 0.75 | 27.5% | 0.465 | 0.145 | 35.9% | 1350 | 27.9% |
| 0.80 | 26.8% | 0.471 | 0.148 | 35.9% | 1290 | 27.1% |
| 0.85 | 26.5% | 0.464 | 0.144 | 34.4% | 1333 | 26.4% |
| 0.90 | 23.5% | 0.500 | 0.147 | 31.2% | 1638 | 23.6% |
| 0.95 | 0.9% | 0.800 | 0.400 | 3.1% | 13 | 0.7% |
| 0.97 | 0.7% | 0.750 | 0.250 | 1.6% | 15 | 0.7% |

### PAY (2026-07 .. 2026-12)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 31.8% | 0.679 | 0.000 | 9.4% | 1915 | 29.3% |
| 0.65 | 27.5% | 0.748 | 0.000 | 9.4% | 1869 | 24.3% |
| 0.70 | 22.1% | 0.820 | 0.000 | 4.7% | 3343 | 21.4% |
| 0.75 | 18.3% | 0.858 | 0.000 | 3.1% | 4437 | 18.6% |
| 0.80 | 15.6% | 0.878 | 0.000 | 3.1% | 4435 | 15.7% |
| 0.85 | 12.3% | 0.901 | 0.000 | 3.1% | 4331 | 12.9% |
| 0.90 | 9.0% | 0.942 | 0.000 | 3.1% | 3669 | 7.9% |
| 0.95 | 1.9% | 0.909 | 0.000 | 0.0% | n/a | 2.1% |
| 0.97 | 0.9% | 0.800 | 0.000 | 0.0% | n/a | 0.7% |

### PROTECT (2026-07 .. 2026-12)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 66.3% | 0.783 | 0.000 | 48.4% | 2328 | 67.1% |
| 0.65 | 58.3% | 0.819 | 0.000 | 43.8% | 2366 | 58.6% |
| 0.70 | 46.0% | 0.846 | 0.000 | 37.5% | 2224 | 45.7% |
| 0.75 | 36.3% | 0.895 | 0.000 | 32.8% | 2238 | 33.6% |
| 0.80 | 19.0% | 0.909 | 0.000 | 15.6% | 2040 | 19.3% |
| 0.85 | 9.9% | 0.930 | 0.000 | 10.9% | 1950 | 11.4% |
| 0.90 | 0.3% | 1.000 | 0.000 | 0.0% | n/a | 0.0% |
| 0.95 | 0.2% | 1.000 | 0.000 | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |

## OUT by branch and the TWO-STEP form (red branch sells a third first, closes only if the run continues K more seconds)
### A2 failed break only
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 26.0% | 0.439 | 0.105 | 33.2% | 1520 | 29.9% |
| 0.65 | 25.2% | 0.441 | 0.106 | 32.3% | 1681 | 29.9% |
| 0.70 | 24.9% | 0.446 | 0.107 | 32.3% | 1641 | 29.2% |
| 0.75 | 24.5% | 0.453 | 0.109 | 32.3% | 1593 | 28.8% |
| 0.80 | 23.3% | 0.471 | 0.115 | 32.3% | 1590 | 28.0% |
| 0.85 | 22.1% | 0.486 | 0.117 | 31.5% | 1636 | 25.4% |
| 0.90 | 20.8% | 0.495 | 0.122 | 30.6% | 1655 | 23.3% |
| 0.95 | 0.4% | 0.250 | 0.000 | 0.0% | n/a | 0.0% |
| 0.97 | 0.4% | 0.250 | 0.000 | 0.0% | n/a | 0.0% |

### A3 straight to stop only
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 1.9% | 0.667 | 0.611 | 14.0% | 350 | 2.2% |
| 0.65 | 1.8% | 0.635 | 0.596 | 13.2% | 342 | 2.2% |
| 0.70 | 1.4% | 0.615 | 0.615 | 10.2% | 288 | 1.7% |
| 0.75 | 1.3% | 0.649 | 0.649 | 10.2% | 288 | 1.6% |
| 0.80 | 1.3% | 0.649 | 0.649 | 10.2% | 288 | 1.6% |
| 0.85 | 0.8% | 0.565 | 0.565 | 5.5% | 350 | 1.2% |
| 0.90 | 0.3% | 0.750 | 0.750 | 2.6% | 421 | 0.3% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |

### ends at stop while red only (direct close)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 6.1% | 0.682 | 0.601 | 44.3% | 205 | 5.5% |
| 0.65 | 5.4% | 0.680 | 0.641 | 41.7% | 204 | 5.0% |
| 0.70 | 1.8% | 0.680 | 0.640 | 13.6% | 178 | 1.7% |
| 0.75 | 0.5% | 0.692 | 0.769 | 4.3% | 54 | 0.5% |
| 0.80 | 0.4% | 0.636 | 0.727 | 3.4% | 41 | 0.5% |
| 0.85 | 0.4% | 0.636 | 0.727 | 3.4% | 41 | 0.5% |
| 0.90 | 0.3% | 0.778 | 0.778 | 3.0% | 39 | 0.3% |
| 0.95 | 0.1% | 0.750 | 0.750 | 1.3% | 9 | 0.2% |
| 0.97 | 0.1% | 0.667 | 0.667 | 0.9% | 8 | 0.2% |

### TWO-STEP red branch: step 1 (sell a third)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 6.1% | 0.682 | 0.601 | 44.3% | 205 | 5.5% |
| 0.65 | 5.4% | 0.680 | 0.641 | 41.7% | 204 | 5.0% |
| 0.70 | 1.8% | 0.680 | 0.640 | 13.6% | 178 | 1.7% |
| 0.75 | 0.5% | 0.692 | 0.769 | 4.3% | 54 | 0.5% |
| 0.80 | 0.4% | 0.636 | 0.727 | 3.4% | 41 | 0.5% |
| 0.85 | 0.4% | 0.636 | 0.727 | 3.4% | 41 | 0.5% |
| 0.90 | 0.3% | 0.778 | 0.778 | 3.0% | 39 | 0.3% |
| 0.95 | 0.1% | 0.750 | 0.750 | 1.3% | 9 | 0.2% |
| 0.97 | 0.1% | 0.667 | 0.667 | 0.9% | 8 | 0.2% |

### TWO-STEP red branch: step 2 (close after K more seconds)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 5.5% | 0.688 | 0.618 | 41.3% | 195 | 5.0% |
| 0.65 | 5.0% | 0.695 | 0.652 | 39.1% | 203 | 4.5% |
| 0.70 | 1.7% | 0.673 | 0.633 | 13.2% | 138 | 1.7% |
| 0.75 | 0.4% | 0.750 | 0.750 | 3.8% | 39 | 0.5% |
| 0.80 | 0.4% | 0.700 | 0.700 | 3.0% | 34 | 0.5% |
| 0.85 | 0.4% | 0.700 | 0.700 | 3.0% | 34 | 0.5% |
| 0.90 | 0.1% | 0.750 | 0.750 | 1.3% | 34 | 0.2% |
| 0.95 | 0.1% | 0.667 | 0.667 | 0.9% | 3 | 0.2% |
| 0.97 | 0.0% | 0.000 | 0.000 | 0.0% | n/a | 0.2% |

## Dial by per-trade precision: the lowest line whose precision is >= the target, chosen on the 4 training folds, read out on the held-out fold
| rung | dial (precision target) | line chosen on all trades | chosen on each training set (fold held out 0..4) | held-out fold precision / trades touched (per fold) | stable? |
|---|---|---|---|---|---|
| PAY | LOW (0.80) | 0.70 | 0.70, 0.70, 0.70, 0.70, 0.70 | 0.83 / 25.4%; 0.80 / 25.8%; 0.88 / 21.0%; 0.80 / 25.7%; 0.89 / 20.5% | yes (same line in all 5) |
| PAY | MEDIUM (0.70) | 0.65 | 0.65, 0.65, 0.65, 0.65, 0.65 | 0.71 / 32.7%; 0.67 / 33.3%; 0.75 / 26.0%; 0.79 / 29.1%; 0.84 / 23.3% | yes (same line in all 5) |
| PAY | HIGH (0.60) | 0.60 | 0.60, 0.60, 0.60, 0.60, 0.60 | 0.62 / 38.9%; 0.65 / 37.4%; 0.65 / 32.1%; 0.71 / 34.9%; 0.79 / 26.3% | yes (same line in all 5) |
| PROTECT | LOW (0.80) | 0.60 | 0.60, 0.60, 0.60, 0.60, 0.65 | 0.80 / 68.1%; 0.80 / 68.3%; 0.77 / 75.0%; 0.81 / 62.6%; 0.84 / 56.2% | moves: 0.60, 0.65 |
| PROTECT | MEDIUM (0.70) | 0.60 | 0.60, 0.60, 0.60, 0.60, 0.60 | 0.80 / 68.1%; 0.80 / 68.3%; 0.77 / 75.0%; 0.81 / 62.6%; 0.83 / 61.5% | yes (same line in all 5) |
| PROTECT | HIGH (0.60) | 0.60 | 0.60, 0.60, 0.60, 0.60, 0.60 | 0.80 / 68.1%; 0.80 / 68.3%; 0.77 / 75.0%; 0.81 / 62.6%; 0.83 / 61.5% | yes (same line in all 5) |
| OUT | LOW (0.80) | SILENT (no line reaches the precision) | none, none, none, none, none | n/a / n/a; n/a / n/a; n/a / n/a; n/a / n/a; n/a / n/a | no line in 5 of 5 |
| OUT | MEDIUM (0.70) | SILENT (no line reaches the precision) | none, none, none, none, none | n/a / n/a; n/a / n/a; n/a / n/a; n/a / n/a; n/a / n/a | no line in 5 of 5 |
| OUT | HIGH (0.60) | SILENT (no line reaches the precision) | none, none, none, none, none | n/a / n/a; n/a / n/a; n/a / n/a; n/a / n/a; n/a / n/a | no line in 5 of 5 |

## Stated plainly
The lines come from per-trade precision, not from tuning on income; a rung is SILENT at a dial when no line reaches the precision target. OUT in this table is the DIRECT close; the two-step form for the red branch is described above. No income is computed.
