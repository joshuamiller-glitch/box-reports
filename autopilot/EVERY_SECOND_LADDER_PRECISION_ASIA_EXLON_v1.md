# EVERY_SECOND_LADDER_PRECISION_ASIA_EXLON_v1 (EX-LON, relay order 0035Z; research read-out, a description, not a score)
TOP LINES (plain words; the chosen lines are in the dial table below):
- ASIA, ALL MONTHS: at LOW, the ladder touches 59.8% of trades, is right on 81.5% of them, catches 52.4% of stop-outs a median 2458 s early, and touches 61.3% of Target trades (first rung to fire: {'OUT': 0, 'PAY': 2, 'PROTECT': 4256}).
- ASIA, LAST SIX MONTHS (2026-07 .. 2026-12): at LOW, the ladder touches 56.0% of trades, is right on 80.3% of them, catches 50.5% of stop-outs a median 1855 s early, and touches 63.9% of Target trades (first rung to fire: {'OUT': 0, 'PAY': 0, 'PROTECT': 1049}).
- ASIA, ALL MONTHS: at MEDIUM, the ladder touches 78.4% of trades, is right on 73.9% of them, catches 66.5% of stop-outs a median 2294 s early, and touches 83.7% of Target trades (first rung to fire: {'OUT': 0, 'PAY': 4, 'PROTECT': 5574}).
- ASIA, LAST SIX MONTHS (2026-07 .. 2026-12): at MEDIUM, the ladder touches 75.2% of trades, is right on 72.9% of them, catches 66.1% of stop-outs a median 1691 s early, and touches 84.0% of Target trades (first rung to fire: {'OUT': 0, 'PAY': 1, 'PROTECT': 1406}).
- ASIA, ALL MONTHS: at HIGH, the ladder touches 90.1% of trades, is right on 71.6% of them, catches 96.2% of stop-outs a median 1378 s early, and touches 85.6% of Target trades (first rung to fire: {'OUT': 2209, 'PAY': 16, 'PROTECT': 4184}).
- ASIA, LAST SIX MONTHS (2026-07 .. 2026-12): at HIGH, the ladder touches 91.2% of trades, is right on 71.3% of them, catches 97.4% of stop-outs a median 1066 s early, and touches 86.6% of Target trades (first rung to fire: {'OUT': 703, 'PAY': 4, 'PROTECT': 1001}).

READ FIRST. Out-of-fold calibrated odds (nested isotonic), five-condition voter rule (state counts as one, S = 2 of three; on the 'ends at stop while red' branch the five conditions were re-read on RED rows only and the state member does not vote there), runs of K = 5 consecutive WALL seconds (odds of the last engine decision row carried forward; the per-second state, windows, green / red and the 'right' definitions are exact per second from my per-second price tables). Trees / logistic trained on a random 1 in 4 of the training rows (EXPLICIT). Folds = interleaved calendar months (night label, month index mod 5), not walk-forward. Label thresholds pooled over the history (not per fold): drift table LABEL_THRESHOLD_DRIFT_BY_QUARTER_EXGATE_v1.csv. 'RIGHT': OUT = the bare trade's result from the fire to its exit is below the result of closing at the fire (price one second later, after the act cost 38 dollars / (lots x 20 x stop points) in R) [strict: the trade ended at the original stop]; PAY = the trade never makes a new best by more than 0.1 R after the fire; PROTECT = the open profit is halved before a new best after the fire (EX-GATE rev_half at the carried decision row). The veto on PAY, PROTECT and OUT: A4 holding the level or 'new best in 300 s' at or above 0.80 (fixed). Lines are per rung over a grid 0.60 .. 0.97; PAY needs is_high >= line AND new_best_300 <= 1 - line.
Enabled questions (>= S voters): p_is_high: ['path', 'linear', 'state'], p_new_best_300: ['path', 'linear', 'state'], p_hold_level: ['path', 'linear', 'state'], p_back: ['path', 'linear', 'state'], p_failed_break: ['path', 'linear', 'state'], p_straight_stop: ['path', 'linear', 'state'], p_stop: ['path', 'linear'], p_sn_tighten_1: ['path', 'linear', 'state'], p_sn_tighten_2: ['path', 'linear', 'state'], p_sn_entry: ['path', 'linear', 'state']

## Per-line tables (all trades, out of fold)
### OUT direct close (all trades)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 75.3% | 0.591 | 0.314 | 95.0% | 1205 | 66.9% |
| 0.65 | 71.7% | 0.602 | 0.323 | 93.0% | 1192 | 61.1% |
| 0.70 | 69.1% | 0.606 | 0.328 | 90.8% | 1180 | 57.9% |
| 0.75 | 66.3% | 0.614 | 0.334 | 88.7% | 1170 | 53.9% |
| 0.80 | 62.8% | 0.623 | 0.342 | 86.1% | 1140 | 50.6% |
| 0.85 | 60.0% | 0.632 | 0.348 | 83.8% | 1117 | 47.9% |
| 0.90 | 55.6% | 0.635 | 0.350 | 78.0% | 1118 | 43.7% |
| 0.95 | 49.9% | 0.641 | 0.346 | 69.3% | 1137 | 36.9% |
| 0.97 | 46.4% | 0.632 | 0.334 | 62.1% | 1250 | 34.8% |

### PAY (all trades)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 39.1% | 0.540 | 0.000 | 28.9% | 2749 | 35.6% |
| 0.65 | 29.6% | 0.620 | 0.000 | 22.4% | 2556 | 23.0% |
| 0.70 | 23.0% | 0.699 | 0.000 | 17.4% | 2507 | 15.1% |
| 0.75 | 15.9% | 0.746 | 0.000 | 13.1% | 2569 | 8.0% |
| 0.80 | 7.9% | 0.794 | 0.000 | 7.3% | 2633 | 2.2% |
| 0.85 | 3.5% | 0.805 | 0.000 | 3.3% | 2763 | 0.6% |
| 0.90 | 1.5% | 0.890 | 0.000 | 1.1% | 2852 | 0.2% |
| 0.95 | 0.7% | 0.925 | 0.000 | 0.6% | 4818 | 0.0% |
| 0.97 | 0.4% | 0.938 | 0.000 | 0.3% | 2427 | 0.0% |

### PROTECT (all trades)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 78.4% | 0.739 | 0.000 | 66.5% | 2298 | 83.7% |
| 0.65 | 76.6% | 0.767 | 0.000 | 65.5% | 2294 | 80.0% |
| 0.70 | 73.2% | 0.784 | 0.000 | 63.2% | 2351 | 75.6% |
| 0.75 | 59.8% | 0.814 | 0.000 | 52.4% | 2458 | 61.3% |
| 0.80 | 46.6% | 0.845 | 0.000 | 42.7% | 2425 | 43.3% |
| 0.85 | 26.8% | 0.863 | 0.000 | 30.4% | 2264 | 25.0% |
| 0.90 | 8.1% | 0.850 | 0.000 | 12.1% | 2576 | 4.3% |
| 0.95 | 2.9% | 0.869 | 0.000 | 4.9% | 1643 | 0.9% |
| 0.97 | 1.0% | 0.811 | 0.000 | 1.5% | 1389 | 0.3% |

## Per-line tables, MOST RECENT SIX MONTHS (nights from 2026-07-01; out of fold)
### OUT direct close (2026-07 .. 2026-12)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 82.4% | 0.600 | 0.411 | 95.9% | 896 | 71.7% |
| 0.65 | 79.0% | 0.612 | 0.422 | 94.3% | 862 | 67.4% |
| 0.70 | 76.0% | 0.614 | 0.425 | 91.4% | 856 | 63.6% |
| 0.75 | 73.3% | 0.621 | 0.431 | 89.4% | 839 | 59.9% |
| 0.80 | 70.2% | 0.632 | 0.438 | 87.1% | 835 | 57.0% |
| 0.85 | 66.9% | 0.639 | 0.445 | 84.3% | 832 | 55.3% |
| 0.90 | 62.8% | 0.639 | 0.444 | 79.0% | 808 | 51.9% |
| 0.95 | 55.7% | 0.643 | 0.439 | 69.3% | 821 | 44.4% |
| 0.97 | 50.6% | 0.633 | 0.430 | 61.7% | 888 | 41.4% |

### PAY (2026-07 .. 2026-12)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 30.9% | 0.518 | 0.000 | 26.9% | 2292 | 31.6% |
| 0.65 | 23.8% | 0.584 | 0.000 | 21.2% | 2231 | 20.9% |
| 0.70 | 18.9% | 0.672 | 0.000 | 16.6% | 1562 | 16.3% |
| 0.75 | 12.9% | 0.715 | 0.000 | 11.6% | 1795 | 8.3% |
| 0.80 | 6.5% | 0.770 | 0.000 | 6.5% | 1793 | 1.9% |
| 0.85 | 3.5% | 0.803 | 0.000 | 3.0% | 2697 | 0.5% |
| 0.90 | 2.0% | 0.838 | 0.000 | 1.4% | 2399 | 0.5% |
| 0.95 | 1.0% | 0.889 | 0.000 | 0.6% | 2202 | 0.0% |
| 0.97 | 0.6% | 0.917 | 0.000 | 0.2% | 4302 | 0.0% |

### PROTECT (2026-07 .. 2026-12)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 75.1% | 0.729 | 0.000 | 66.0% | 1695 | 84.0% |
| 0.65 | 73.8% | 0.755 | 0.000 | 65.1% | 1646 | 81.6% |
| 0.70 | 71.1% | 0.764 | 0.000 | 62.5% | 1849 | 79.1% |
| 0.75 | 56.0% | 0.803 | 0.000 | 50.5% | 1855 | 63.9% |
| 0.80 | 42.6% | 0.839 | 0.000 | 41.1% | 2017 | 44.7% |
| 0.85 | 25.1% | 0.874 | 0.000 | 27.5% | 2050 | 25.4% |
| 0.90 | 8.2% | 0.869 | 0.000 | 10.7% | 1842 | 3.7% |
| 0.95 | 3.4% | 0.825 | 0.000 | 4.4% | 1028 | 1.3% |
| 0.97 | 1.3% | 0.792 | 0.000 | 1.2% | 1083 | 0.3% |

## OUT by branch and the TWO-STEP form (red branch sells a third first, closes only if the run continues K more seconds)
### A2 failed break only
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 58.9% | 0.543 | 0.247 | 58.4% | 1982 | 60.4% |
| 0.65 | 56.3% | 0.560 | 0.258 | 58.2% | 1913 | 54.2% |
| 0.70 | 54.8% | 0.570 | 0.265 | 58.2% | 1865 | 51.6% |
| 0.75 | 53.1% | 0.579 | 0.273 | 58.1% | 1794 | 48.5% |
| 0.80 | 52.2% | 0.585 | 0.277 | 58.0% | 1761 | 46.6% |
| 0.85 | 50.8% | 0.595 | 0.284 | 57.8% | 1745 | 44.5% |
| 0.90 | 48.9% | 0.606 | 0.293 | 57.5% | 1696 | 41.5% |
| 0.95 | 46.3% | 0.618 | 0.302 | 56.1% | 1578 | 36.2% |
| 0.97 | 44.6% | 0.619 | 0.309 | 55.2% | 1510 | 34.5% |

### A3 straight to stop only
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 26.1% | 0.666 | 0.469 | 49.2% | 952 | 17.1% |
| 0.65 | 23.4% | 0.678 | 0.488 | 45.8% | 855 | 14.5% |
| 0.70 | 20.7% | 0.686 | 0.513 | 42.6% | 778 | 12.1% |
| 0.75 | 17.7% | 0.700 | 0.529 | 37.5% | 598 | 9.8% |
| 0.80 | 11.9% | 0.781 | 0.646 | 30.9% | 417 | 5.1% |
| 0.85 | 8.9% | 0.813 | 0.682 | 24.5% | 247 | 3.9% |
| 0.90 | 4.8% | 0.830 | 0.734 | 14.1% | 160 | 2.1% |
| 0.95 | 0.9% | 0.918 | 0.803 | 2.8% | 81 | 0.1% |
| 0.97 | 0.2% | 1.000 | 1.000 | 0.8% | 41 | 0.0% |

### ends at stop while red only (direct close)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 34.4% | 0.731 | 0.586 | 80.8% | 606 | 19.7% |
| 0.65 | 27.0% | 0.759 | 0.629 | 68.1% | 567 | 15.1% |
| 0.70 | 22.4% | 0.764 | 0.647 | 58.2% | 641 | 12.9% |
| 0.75 | 19.2% | 0.765 | 0.655 | 50.4% | 756 | 11.7% |
| 0.80 | 16.2% | 0.772 | 0.688 | 44.8% | 901 | 10.2% |
| 0.85 | 14.2% | 0.778 | 0.711 | 40.5% | 907 | 8.9% |
| 0.90 | 11.8% | 0.804 | 0.764 | 36.2% | 715 | 6.8% |
| 0.95 | 7.7% | 0.881 | 0.881 | 27.2% | 207 | 3.1% |
| 0.97 | 3.0% | 0.883 | 0.897 | 10.8% | 90 | 1.6% |

### TWO-STEP red branch: step 1 (sell a third)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 34.4% | 0.731 | 0.586 | 80.8% | 606 | 19.7% |
| 0.65 | 27.0% | 0.759 | 0.629 | 68.1% | 567 | 15.1% |
| 0.70 | 22.4% | 0.764 | 0.647 | 58.2% | 641 | 12.9% |
| 0.75 | 19.2% | 0.765 | 0.655 | 50.4% | 756 | 11.7% |
| 0.80 | 16.2% | 0.772 | 0.688 | 44.8% | 901 | 10.2% |
| 0.85 | 14.2% | 0.778 | 0.711 | 40.5% | 907 | 8.9% |
| 0.90 | 11.8% | 0.804 | 0.764 | 36.2% | 715 | 6.8% |
| 0.95 | 7.7% | 0.881 | 0.881 | 27.2% | 207 | 3.1% |
| 0.97 | 3.0% | 0.883 | 0.897 | 10.8% | 90 | 1.6% |

### TWO-STEP red branch: step 2 (close after K more seconds)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 32.4% | 0.739 | 0.593 | 77.1% | 615 | 18.0% |
| 0.65 | 25.3% | 0.755 | 0.630 | 63.9% | 619 | 14.1% |
| 0.70 | 20.7% | 0.764 | 0.645 | 53.6% | 718 | 12.1% |
| 0.75 | 17.6% | 0.761 | 0.660 | 46.7% | 828 | 11.0% |
| 0.80 | 15.2% | 0.771 | 0.688 | 41.8% | 945 | 9.7% |
| 0.85 | 13.4% | 0.785 | 0.720 | 38.6% | 861 | 8.0% |
| 0.90 | 11.2% | 0.815 | 0.778 | 34.8% | 667 | 6.1% |
| 0.95 | 6.8% | 0.886 | 0.890 | 24.2% | 183 | 2.7% |
| 0.97 | 2.4% | 0.896 | 0.913 | 8.9% | 70 | 1.0% |

## Dial by per-trade precision: the lowest line whose precision is >= the target, chosen on the 4 training folds, read out on the held-out fold
| rung | dial (precision target) | line chosen on all trades | chosen on each training set (fold held out 0..4) | held-out fold precision / trades touched (per fold) | stable? |
|---|---|---|---|---|---|
| PAY | LOW (0.80) | 0.85 | 0.90, 0.85, 0.90, 0.90, 0.80 | 1.00 / 1.2%; 0.81 / 2.1%; 1.00 / 0.8%; 0.90 / 2.0%; 0.71 / 11.8% | moves: 0.80, 0.85, 0.90 |
| PAY | MEDIUM (0.70) | 0.75 | 0.75, 0.75, 0.70, 0.75, 0.70 | 0.81 / 17.2%; 0.77 / 12.5%; 0.62 / 25.2%; 0.80 / 12.6%; 0.66 / 26.0% | moves: 0.70, 0.75 |
| PAY | HIGH (0.60) | 0.65 | 0.65, 0.65, 0.65, 0.65, 0.65 | 0.63 / 30.7%; 0.67 / 26.0%; 0.59 / 30.5%; 0.65 / 27.0%; 0.57 / 34.8% | yes (same line in all 5) |
| PROTECT | LOW (0.80) | 0.75 | 0.75, 0.75, 0.75, 0.75, 0.75 | 0.82 / 60.0%; 0.81 / 60.5%; 0.82 / 58.3%; 0.83 / 59.5%; 0.80 / 61.1% | yes (same line in all 5) |
| PROTECT | MEDIUM (0.70) | 0.60 | 0.60, 0.60, 0.60, 0.60, 0.60 | 0.72 / 78.6%; 0.73 / 79.3%; 0.74 / 77.3%; 0.77 / 76.9%; 0.73 / 80.0% | yes (same line in all 5) |
| PROTECT | HIGH (0.60) | 0.60 | 0.60, 0.60, 0.60, 0.60, 0.60 | 0.72 / 78.6%; 0.73 / 79.3%; 0.74 / 77.3%; 0.77 / 76.9%; 0.73 / 80.0% | yes (same line in all 5) |
| OUT | LOW (0.80) | SILENT (no line reaches the precision) | none, none, none, none, none | n/a / n/a; n/a / n/a; n/a / n/a; n/a / n/a; n/a / n/a | no line in 5 of 5 |
| OUT | MEDIUM (0.70) | SILENT (no line reaches the precision) | none, none, none, none, none | n/a / n/a; n/a / n/a; n/a / n/a; n/a / n/a; n/a / n/a | no line in 5 of 5 |
| OUT | HIGH (0.60) | 0.65 | 0.65, 0.65, 0.65, 0.70, 0.65 | 0.61 / 67.5%; 0.59 / 71.4%; 0.60 / 72.0%; 0.62 / 74.1%; 0.60 / 70.9% | moves: 0.65, 0.70 |

## ALTERNATE PROTECT definitions (the relay / Josh pick which definition; both stay on this page)
- protect_right (the order): halved_before_new_best == 1 (the open profit is halved before a new best after the fire).
- protect_right_alt1 = halved_before_new_best == 1 AND the result of the rest of the bare trade is below the result at the fire (EX-GATE rest_R_to_exit < 0): the sale is right only if the trade then ends lower than it was at the fire.
- protect_right_alt2 = halved_before_new_best == 1 AND the trade does NOT end at the Target.

### PROTECT with protect_right_alt1 (halved AND the rest is negative)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 78.4% | 0.425 | 0.000 | 66.5% | 2298 | 83.7% |
| 0.65 | 76.6% | 0.441 | 0.000 | 65.5% | 2294 | 80.0% |
| 0.70 | 73.2% | 0.449 | 0.000 | 63.2% | 2351 | 75.6% |
| 0.75 | 59.8% | 0.469 | 0.000 | 52.4% | 2458 | 61.3% |
| 0.80 | 46.6% | 0.492 | 0.000 | 42.7% | 2425 | 43.3% |
| 0.85 | 26.8% | 0.526 | 0.000 | 30.4% | 2264 | 25.0% |
| 0.90 | 8.1% | 0.585 | 0.000 | 12.1% | 2576 | 4.3% |
| 0.95 | 2.9% | 0.612 | 0.000 | 4.9% | 1643 | 0.9% |
| 0.97 | 1.0% | 0.541 | 0.000 | 1.5% | 1389 | 0.3% |

### PROTECT with protect_right_alt2 (halved AND the trade does not end at the Target)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 78.4% | 0.632 | 0.000 | 66.5% | 2298 | 83.7% |
| 0.65 | 76.6% | 0.657 | 0.000 | 65.5% | 2294 | 80.0% |
| 0.70 | 73.2% | 0.674 | 0.000 | 63.2% | 2351 | 75.6% |
| 0.75 | 59.8% | 0.702 | 0.000 | 52.4% | 2458 | 61.3% |
| 0.80 | 46.6% | 0.736 | 0.000 | 42.7% | 2425 | 43.3% |
| 0.85 | 26.8% | 0.758 | 0.000 | 30.4% | 2264 | 25.0% |
| 0.90 | 8.1% | 0.803 | 0.000 | 12.1% | 2576 | 4.3% |
| 0.95 | 2.9% | 0.830 | 0.000 | 4.9% | 1643 | 0.9% |
| 0.97 | 1.0% | 0.770 | 0.000 | 1.5% | 1389 | 0.3% |

| rung | dial | line by the order's rule (lowest line with precision >= target) |
|---|---|---|
| PROTECT | LOW | 0.75 |
| PROTECT | MEDIUM | 0.6 |
| PROTECT | HIGH | 0.6 |
| PROTECT_ALT1 | LOW | SILENT |
| PROTECT_ALT1 | MEDIUM | SILENT |
| PROTECT_ALT1 | HIGH | 0.95 |
| PROTECT_ALT2 | LOW | 0.9 |
| PROTECT_ALT2 | MEDIUM | 0.75 |
| PROTECT_ALT2 | HIGH | 0.6 |

### Ladder behaviour with each PROTECT definition (lines by the order's rule, OUT / PAY as above; first rung to fire)
| definition | dial | months | trades touched | right on | stop-outs caught | median seconds early | Target trades touched |
|---|---|---|---|---|---|---|---|
| order | LOW | all | 59.8% | 81.5% | 52.4% | 2458 | 61.3% |
| order | LOW | last 6 months | 56.0% | 80.3% | 50.5% | 1855 | 63.9% |
| order | MEDIUM | all | 78.4% | 73.9% | 66.5% | 2294 | 83.7% |
| order | MEDIUM | last 6 months | 75.2% | 72.9% | 66.1% | 1691 | 84.0% |
| order | HIGH | all | 90.1% | 71.6% | 96.2% | 1378 | 85.6% |
| order | HIGH | last 6 months | 91.2% | 71.3% | 97.4% | 1066 | 86.6% |
| alt1 | LOW | all | 3.5% | 80.5% | 3.3% | 2763 | 0.6% |
| alt1 | LOW | last 6 months | 3.5% | 80.3% | 3.0% | 2697 | 0.5% |
| alt1 | MEDIUM | all | 15.9% | 74.6% | 13.1% | 2569 | 8.0% |
| alt1 | MEDIUM | last 6 months | 12.9% | 71.5% | 11.6% | 1795 | 8.3% |
| alt1 | HIGH | all | 74.0% | 61.1% | 93.0% | 1197 | 63.5% |
| alt1 | HIGH | last 6 months | 80.0% | 62.1% | 94.4% | 874 | 68.7% |
| alt2 | LOW | all | 8.5% | 82.3% | 12.1% | 2576 | 4.3% |
| alt2 | LOW | last 6 months | 8.3% | 81.3% | 10.7% | 1850 | 3.7% |
| alt2 | MEDIUM | all | 60.0% | 70.3% | 52.4% | 2458 | 61.3% |
| alt2 | MEDIUM | last 6 months | 56.2% | 63.7% | 50.7% | 1849 | 63.9% |
| alt2 | HIGH | all | 90.1% | 64.7% | 96.2% | 1378 | 85.6% |
| alt2 | HIGH | last 6 months | 91.2% | 62.5% | 97.4% | 1066 | 86.6% |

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
