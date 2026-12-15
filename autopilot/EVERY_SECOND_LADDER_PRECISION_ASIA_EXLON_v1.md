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
| 0.60 | 59.3% | 0.542 | 0.247 | 58.8% | 1966 | 61.2% |
| 0.65 | 56.6% | 0.560 | 0.258 | 58.6% | 1898 | 54.7% |
| 0.70 | 55.1% | 0.569 | 0.265 | 58.6% | 1848 | 52.2% |
| 0.75 | 53.4% | 0.578 | 0.273 | 58.5% | 1787 | 49.0% |
| 0.80 | 52.3% | 0.585 | 0.278 | 58.3% | 1759 | 47.0% |
| 0.85 | 51.0% | 0.595 | 0.284 | 58.1% | 1738 | 44.9% |
| 0.90 | 49.1% | 0.606 | 0.293 | 57.8% | 1692 | 41.9% |
| 0.95 | 46.3% | 0.618 | 0.303 | 56.3% | 1563 | 36.4% |
| 0.97 | 44.6% | 0.619 | 0.309 | 55.2% | 1502 | 34.6% |

### A3 straight to stop only
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 27.7% | 0.663 | 0.470 | 52.3% | 953 | 19.2% |
| 0.65 | 24.4% | 0.675 | 0.490 | 47.9% | 837 | 16.2% |
| 0.70 | 21.4% | 0.685 | 0.513 | 44.1% | 772 | 13.2% |
| 0.75 | 18.2% | 0.698 | 0.527 | 38.5% | 592 | 10.6% |
| 0.80 | 12.1% | 0.779 | 0.645 | 31.4% | 404 | 5.5% |
| 0.85 | 9.0% | 0.809 | 0.680 | 24.6% | 244 | 4.2% |
| 0.90 | 4.8% | 0.831 | 0.735 | 14.3% | 160 | 2.1% |
| 0.95 | 0.9% | 0.919 | 0.806 | 2.8% | 71 | 0.1% |
| 0.97 | 0.2% | 1.000 | 1.000 | 0.8% | 41 | 0.0% |

### ends at stop while red only (direct close)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 34.8% | 0.727 | 0.581 | 81.2% | 620 | 20.8% |
| 0.65 | 27.4% | 0.755 | 0.623 | 68.4% | 606 | 16.2% |
| 0.70 | 22.8% | 0.758 | 0.640 | 58.5% | 683 | 14.0% |
| 0.75 | 19.5% | 0.757 | 0.647 | 50.6% | 820 | 12.8% |
| 0.80 | 16.7% | 0.762 | 0.675 | 45.1% | 945 | 11.2% |
| 0.85 | 14.4% | 0.771 | 0.702 | 40.7% | 939 | 9.7% |
| 0.90 | 12.0% | 0.801 | 0.758 | 36.5% | 735 | 7.5% |
| 0.95 | 7.8% | 0.874 | 0.874 | 27.3% | 212 | 3.5% |
| 0.97 | 3.0% | 0.874 | 0.888 | 10.8% | 91 | 1.7% |

### TWO-STEP red branch: step 1 (sell a third)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 34.8% | 0.727 | 0.581 | 81.2% | 620 | 20.8% |
| 0.65 | 27.4% | 0.755 | 0.623 | 68.4% | 606 | 16.2% |
| 0.70 | 22.8% | 0.758 | 0.640 | 58.5% | 683 | 14.0% |
| 0.75 | 19.5% | 0.757 | 0.647 | 50.6% | 820 | 12.8% |
| 0.80 | 16.7% | 0.762 | 0.675 | 45.1% | 945 | 11.2% |
| 0.85 | 14.4% | 0.771 | 0.702 | 40.7% | 939 | 9.7% |
| 0.90 | 12.0% | 0.801 | 0.758 | 36.5% | 735 | 7.5% |
| 0.95 | 7.8% | 0.874 | 0.874 | 27.3% | 212 | 3.5% |
| 0.97 | 3.0% | 0.874 | 0.888 | 10.8% | 91 | 1.7% |

### TWO-STEP red branch: step 2 (close after K more seconds)
| line | trades touched | per-trade precision | strict (OUT: ended at the stop) | stop-outs caught | median seconds before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 32.9% | 0.737 | 0.591 | 78.0% | 631 | 18.8% |
| 0.65 | 25.7% | 0.752 | 0.627 | 64.7% | 651 | 14.9% |
| 0.70 | 21.1% | 0.760 | 0.642 | 54.2% | 778 | 12.7% |
| 0.75 | 18.0% | 0.756 | 0.654 | 47.2% | 909 | 11.5% |
| 0.80 | 15.4% | 0.767 | 0.684 | 42.3% | 968 | 10.1% |
| 0.85 | 13.6% | 0.780 | 0.714 | 39.0% | 893 | 8.6% |
| 0.90 | 11.4% | 0.811 | 0.773 | 35.3% | 675 | 6.5% |
| 0.95 | 7.0% | 0.877 | 0.881 | 24.6% | 184 | 3.2% |
| 0.97 | 2.5% | 0.898 | 0.915 | 9.1% | 75 | 1.0% |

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

## Stated plainly
The lines come from per-trade precision, not from tuning on income; a rung is SILENT at a dial when no line reaches the precision target. OUT in this table is the DIRECT close; the two-step form for the red branch is described above. No income is computed.
