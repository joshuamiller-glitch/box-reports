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
| 0.60 | 25.8% | 0.439 | 0.103 | 32.3% | 1682 | 29.5% |
| 0.65 | 25.1% | 0.441 | 0.105 | 31.9% | 1700 | 29.5% |
| 0.70 | 24.8% | 0.446 | 0.106 | 31.9% | 1662 | 29.0% |
| 0.75 | 24.4% | 0.453 | 0.108 | 31.9% | 1620 | 28.7% |
| 0.80 | 23.2% | 0.470 | 0.113 | 31.9% | 1620 | 28.0% |
| 0.85 | 22.1% | 0.485 | 0.116 | 31.1% | 1653 | 25.4% |
| 0.90 | 20.8% | 0.495 | 0.122 | 30.6% | 1655 | 23.3% |
| 0.95 | 0.4% | 0.250 | 0.000 | 0.0% | n/a | 0.0% |
| 0.97 | 0.4% | 0.250 | 0.000 | 0.0% | n/a | 0.0% |

### A3 straight to stop only
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 1.9% | 0.660 | 0.604 | 13.6% | 366 | 2.2% |
| 0.65 | 1.8% | 0.627 | 0.588 | 12.8% | 346 | 2.2% |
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
| 0.60 | 6.0% | 0.686 | 0.605 | 44.3% | 205 | 5.4% |
| 0.65 | 5.3% | 0.684 | 0.645 | 41.7% | 204 | 4.8% |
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
| 0.60 | 6.0% | 0.686 | 0.605 | 44.3% | 205 | 5.4% |
| 0.65 | 5.3% | 0.684 | 0.645 | 41.7% | 204 | 4.8% |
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
| 0.60 | 5.5% | 0.692 | 0.622 | 41.3% | 195 | 4.8% |
| 0.65 | 4.9% | 0.700 | 0.657 | 39.1% | 203 | 4.3% |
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

## ALTERNATE PROTECT definitions (the relay / Josh pick which definition; both stay on this page)
- protect_right (the order): halved_before_new_best == 1 (the open profit is halved before a new best after the fire).
- protect_right_alt1 = halved_before_new_best == 1 AND the result of the rest of the bare trade is below the result at the fire (EX-GATE rest_R_to_exit < 0): the sale is right only if the trade then ends lower than it was at the fire.
- protect_right_alt2 = halved_before_new_best == 1 AND the trade does NOT end at the Target.

### PROTECT with protect_right_alt1 (halved AND the rest is negative)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 67.0% | 0.372 | 0.000 | 48.1% | 2353 | 66.8% |
| 0.65 | 58.4% | 0.383 | 0.000 | 42.1% | 2345 | 58.5% |
| 0.70 | 46.6% | 0.400 | 0.000 | 36.2% | 2328 | 45.1% |
| 0.75 | 38.2% | 0.422 | 0.000 | 31.1% | 2310 | 36.1% |
| 0.80 | 19.0% | 0.415 | 0.000 | 14.0% | 2864 | 19.3% |
| 0.85 | 11.2% | 0.453 | 0.000 | 9.8% | 2853 | 12.1% |
| 0.90 | 0.4% | 0.600 | 0.000 | 0.0% | n/a | 0.3% |
| 0.95 | 0.2% | 0.400 | 0.000 | 0.0% | n/a | 0.2% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |

### PROTECT with protect_right_alt2 (halved AND the trade does not end at the Target)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 67.0% | 0.652 | 0.000 | 48.1% | 2353 | 66.8% |
| 0.65 | 58.4% | 0.662 | 0.000 | 42.1% | 2345 | 58.5% |
| 0.70 | 46.6% | 0.686 | 0.000 | 36.2% | 2328 | 45.1% |
| 0.75 | 38.2% | 0.705 | 0.000 | 31.1% | 2310 | 36.1% |
| 0.80 | 19.0% | 0.711 | 0.000 | 14.0% | 2864 | 19.3% |
| 0.85 | 11.2% | 0.736 | 0.000 | 9.8% | 2853 | 12.1% |
| 0.90 | 0.4% | 0.800 | 0.000 | 0.0% | n/a | 0.3% |
| 0.95 | 0.2% | 0.800 | 0.000 | 0.0% | n/a | 0.2% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |

| rung | dial | line by the order's rule (lowest line with precision >= target) |
|---|---|---|
| PROTECT | LOW | 0.6 |
| PROTECT | MEDIUM | 0.6 |
| PROTECT | HIGH | 0.6 |
| PROTECT_ALT1 | LOW | SILENT |
| PROTECT_ALT1 | MEDIUM | SILENT |
| PROTECT_ALT1 | HIGH | 0.9 |
| PROTECT_ALT2 | LOW | 0.9 |
| PROTECT_ALT2 | MEDIUM | 0.75 |
| PROTECT_ALT2 | HIGH | 0.6 |

### Ladder behaviour with each PROTECT definition (lines by the order's rule, OUT / PAY as above; first rung to fire)
| definition | dial | months | trades touched | right on | stop-outs caught | median seconds early | Target trades touched |
|---|---|---|---|---|---|---|---|
| order | LOW | all | 67.5% | 81.4% | 48.1% | 2353 | 67.0% |
| order | LOW | last 6 months | 67.0% | 78.6% | 48.4% | 2328 | 67.1% |
| order | MEDIUM | all | 67.6% | 81.5% | 48.1% | 2353 | 67.2% |
| order | MEDIUM | last 6 months | 67.0% | 79.1% | 48.4% | 2328 | 67.1% |
| order | HIGH | all | 67.7% | 81.6% | 48.1% | 2353 | 67.2% |
| order | HIGH | last 6 months | 67.0% | 79.6% | 48.4% | 2328 | 67.1% |
| alt1 | LOW | all | 23.7% | 83.7% | 7.2% | 3118 | 21.6% |
| alt1 | LOW | last 6 months | 22.1% | 82.0% | 4.7% | 3343 | 21.4% |
| alt1 | MEDIUM | all | 29.0% | 74.2% | 10.6% | 3021 | 27.6% |
| alt1 | MEDIUM | last 6 months | 27.5% | 74.8% | 9.4% | 1869 | 24.3% |
| alt1 | HIGH | all | 34.1% | 67.6% | 12.3% | 2971 | 31.6% |
| alt1 | HIGH | last 6 months | 31.8% | 67.9% | 9.4% | 1915 | 29.3% |
| alt2 | LOW | all | 23.7% | 83.7% | 7.2% | 3118 | 21.6% |
| alt2 | LOW | last 6 months | 22.1% | 82.0% | 4.7% | 3343 | 21.4% |
| alt2 | MEDIUM | all | 43.8% | 74.9% | 31.1% | 2310 | 43.4% |
| alt2 | MEDIUM | last 6 months | 40.5% | 74.4% | 32.8% | 2238 | 37.1% |
| alt2 | HIGH | all | 67.7% | 67.1% | 48.1% | 2353 | 67.2% |
| alt2 | HIGH | last 6 months | 67.0% | 62.0% | 48.4% | 2328 | 67.1% |

## Stated plainly
The lines come from per-trade precision, not from tuning on income; a rung is SILENT at a dial when no line reaches the precision target. OUT in this table is the DIRECT close; the two-step form for the red branch is described above. No income is computed.


## COMPARE WITH THE STATE-ONLY LADDER (EX-GATE, LADDER_STATE_ONLY_BASELINE_EXGATE_v1: odds = bin rates of open result x progress x time in trade, no members; same K = 5 wall seconds, folds and dial rule; he applies a >= 30 fired-trades guard and uses the carried decision row as state, I use the per-second state: small differences are expected). What the members add per rung and dial, all months (line / trades touched / per-trade precision / Target trades touched):
| rung | dial | members | state only | what the members add |
|---|---|---|---|---|
| ASIA PAY | LOW | 0.85 / 3.5% / 0.805 / 0.6% | silent | members add a rung that the state alone does not have |
| ASIA PAY | MEDIUM | 0.75 / 15.9% / 0.746 / 8.0% | silent | members add a rung that the state alone does not have |
| ASIA PAY | HIGH | 0.65 / 29.6% / 0.620 / 23.0% | silent | members add a rung that the state alone does not have |
| ASIA PROTECT | LOW | 0.75 / 59.8% / 0.814 / 61.3% | 0.75 / 31.3% / 0.816 / 20.3% | reach +28.5 points of trades and +41.0 points of Target trades at the chosen lines |
| ASIA PROTECT | MEDIUM | 0.60 / 78.4% / 0.739 / 83.7% | 0.65 / 60.3% / 0.706 / 55.9% | reach +18.1 points of trades and +27.8 points of Target trades at the chosen lines |
| ASIA PROTECT | HIGH | 0.60 / 78.4% / 0.739 / 83.7% | 0.60 / 73.9% / 0.656 / 74.7% | reach +4.5 points of trades and +9.0 points of Target trades at the chosen lines |
| ASIA OUT | LOW | silent | silent | both silent |
| ASIA OUT | MEDIUM | silent | 0.97 / 7.8% / 0.707 / 0.0% | the state alone has it, members silent |
| ASIA OUT | HIGH | 0.65 / 71.7% / 0.602 / 61.1% | 0.60 / 73.2% / 0.605 / 58.8% | reach +-1.5 points of trades and +2.3 points of Target trades at the chosen lines |
| LONDON PAY | LOW | 0.70 / 23.7% / 0.837 / 21.6% | silent | members add a rung that the state alone does not have |
| LONDON PAY | MEDIUM | 0.65 / 29.0% / 0.742 / 27.6% | silent | members add a rung that the state alone does not have |
| LONDON PAY | HIGH | 0.60 / 34.1% / 0.676 / 31.6% | silent | members add a rung that the state alone does not have |
| LONDON PROTECT | LOW | 0.60 / 67.0% / 0.803 / 66.8% | silent | members add a rung that the state alone does not have |
| LONDON PROTECT | MEDIUM | 0.60 / 67.0% / 0.803 / 66.8% | 0.60 / 42.0% / 0.712 / 34.0% | reach +25.0 points of trades and +32.8 points of Target trades at the chosen lines |
| LONDON PROTECT | HIGH | 0.60 / 67.0% / 0.803 / 66.8% | 0.60 / 42.0% / 0.712 / 34.0% | reach +25.0 points of trades and +32.8 points of Target trades at the chosen lines |
| LONDON OUT | LOW | silent | silent | both silent |
| LONDON OUT | MEDIUM | silent | silent | both silent |
| LONDON OUT | HIGH | silent | silent | both silent |

READ: wherever both are active at a dial both reach the order's per-trade precision target (by construction of the dial rule; the members are somewhat more precise at MEDIUM and HIGH); the members' extra reach is mostly extra Target trades touched (Asia LOW PROTECT: 59.8 vs 31.3 per cent of trades and 61.3 vs 20.3 per cent of Target trades). The members add a PAY rung in both sessions (the state alone has none) and the state alone has an OUT at MEDIUM (line 0.97, per-trade precision 0.70) that the members, whose red branch excludes the state member and which carry the OUT veto, do not reach.
