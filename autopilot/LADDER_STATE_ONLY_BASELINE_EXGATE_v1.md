# LADDER_STATE_ONLY_BASELINE_EXGATE_v1 (EX-GATE, lead order after 0035Z; a description, not a score; no income)
Purpose: how much of the ladder behaviour is the state alone (no members). Sessions in order: NY PM, Asia, London, NY AM.

TOP LINE, ASIA vs EX-LON's member version (EVERY_SECOND_LADDER_PRECISION_ASIA_EXLON_v1, all months, touches / right / stop-outs caught / Target trades touched):
- LOW: members 59.8% / 81.5% / 52.4% / 61.3%; state only 31.3% / 81.6% / 19.2% / 20.3%.
- MEDIUM: members 78.4% / 73.9% / 66.5% / 83.7%; state only 61.3% / 70.5% / 46.8% / 55.9%.
- HIGH: members 90.1% / 71.6% / 96.2% / 85.6%; state only 90.6% / 64.8% / 98.2% / 79.4%.
In plain words: at HIGH the state alone reproduces most of the ladder's reach (touch 90.6% vs 90.1%, stop-outs caught 98% vs 96%), with lower precision (64.8% vs 71.6%); the members add precision and reach at LOW and MEDIUM. State-only PAY is silent at every dial in NY PM, Asia and London, and OUT is silent at LOW and mostly at MEDIUM. NY PM and London have no LOW rung, and London has no MEDIUM/HIGH OUT. EX-NYPM / EX-LON: compare per session with your own pages (same procedure, same K, same folds).

## Method (as built)
- Odds = calibrated rates of each ladder question from state bins ONLY: open result (7 bins: <-0.5, -0.5..-0.25, -0.25..0, 0..0.25, 0.25..0.5, 0.5..1, >1 R) x progress to target (6 bins <=0, 0-.25, .25-.5, .5-.75, .75-1, >1) x time in trade (5 bins: <300, 300-900, 900-1800, 1800-3600, >3600 s) = 210 cells; the bin rate is the trade-weighted mean of the label in the training rows; cells with under 3 trade-equivalents of training weight fall back to the open x progress rate (42 cells). Time bin is used for every question.
- Out of fold: each trade's odds come from the 4 other folds (interleaved month blocks, as in the pack pages): Asia and London use EX-LON's session-night folds (his fold column, via V2_PERFOLD_LABELS_*_v2), NY PM and NY AM use EX-NYPM's ET-entry-month folds (V2_PERFOLD_LABELS_*_v1). Later months are in training (not walk-forward).
- Questions (labels from V2_QUESTION_LABELS / V2_FAMILY_LABELS / V2_ODDS_LABELS; label thresholds pooled, not per fold: drift table LABEL_THRESHOLD_DRIFT_BY_QUARTER_EXGATE_v1.csv; per-fold alternative PERFOLD_THRESHOLDS_EXGATE_v1.csv / _v2_ASIA_LONDON.csv): PAY = green rows AND p(B1 this is the high) >= line AND p(new best in 300 s) <= 1 - line; PROTECT = green rows AND p(rev_half) >= line; OUT = earliest of A2 failed break (asked state), A3 straight to stop (asked state), ends at the stop while red (p_stop on red rows; the state is the only voter here). Veto on all three: p(A4 holding the level) >= 0.80 (asked state) or p(new best in 300 s) >= 0.80.
- Rung fires at the first run of K = 5 consecutive wall seconds with the condition true (odds of the last decision row carried forward); the act row is the carried decision row at the fifth second, the fire must be before the bare exit. The 'right' flags are the helper columns of that row (EXGATE_V2_PRECISION_HELPERS_*_v1): OUT right = out_right, PAY right = pay_right, PROTECT right = halved_before_new_best == 1 (a row with open profit <= 0 at the fill counts as not right). PROTECT_ALT right = halved before a new best AND the trade does not then reach the Target (exit class not Target). Strict OUT = ended at the original stop.
- Dial: per rung, the lowest line (grid 0.60..0.97) whose per-trade precision is >= 0.80 (LOW), 0.70 (MEDIUM), 0.60 (HIGH) with at least 30 fired trades; chosen on all trades and on each set of 4 training folds, then read on the held-out fold. No line reaching the precision = rung SILENT at that dial.
- Differences from EX-LON's page, so compare with care: the carried decision row (about 2 s apart) is used for odds and for the 'right' flag, not the exact per-second state; no members, no two-step OUT form, no nested isotonic (the bin rate is the calibration). Last-six-months tables use the same lines chosen on all trades (fires are out of fold).
- Tolerated: the fire second and the 'right' flag use the decision row at or before the fifth second; the fill is one second later (helper convention).

## Per-session tables

# NYPM (2669 trades, roll days out; bare exit shares: Target 26.2%, Stop 26.8%)

TOP LINES (state-only odds, the 0035Z dial lines chosen on all trades):
- NYPM, ALL MONTHS at LOW: every rung silent.
- NYPM, ALL MONTHS, at MEDIUM: the state-only ladder touches 22.4% of trades, is right on 78.6% of them, catches 8.4% of stop-outs a median 3035 s early, and touches 8.6% of Target trades (first rung to fire {'PROTECT': 597}; lines {'PAY': None, 'PROTECT': 0.75, 'OUT': None}).
- NYPM, ALL MONTHS, at HIGH: the state-only ladder touches 69.2% of trades, is right on 60.7% of them, catches 49.6% of stop-outs a median 1530 s early, and touches 61.5% of Target trades (first rung to fire {'PROTECT': 1848}; lines {'PAY': None, 'PROTECT': 0.6, 'OUT': None}).
- NYPM, LAST SIX MONTHS (2026-07..) at LOW: every rung silent.
- NYPM, LAST SIX MONTHS (2026-07..), at MEDIUM: the state-only ladder touches 17.6% of trades, is right on 85.2% of them, catches 6.0% of stop-outs a median 3180 s early, and touches 5.7% of Target trades (first rung to fire {'PROTECT': 81}; lines {'PAY': None, 'PROTECT': 0.75, 'OUT': None}).
- NYPM, LAST SIX MONTHS (2026-07..), at HIGH: the state-only ladder touches 66.4% of trades, is right on 61.1% of them, catches 45.6% of stop-outs a median 1492 s early, and touches 66.5% of Target trades (first rung to fire {'PROTECT': 306}; lines {'PAY': None, 'PROTECT': 0.6, 'OUT': None}).

## Dial lines by per-trade precision (lowest line with precision >= target and >= 30 fired trades; chosen on training folds, read on held-out fold)
| rung | dial | line (all trades) | line chosen with each fold held out | held-out precision / touched, folds 0..4 |
|---|---|---|---|---|
| PAY | LOW (0.80) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PAY | MEDIUM (0.70) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PAY | HIGH (0.60) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PROTECT | LOW (0.80) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PROTECT | MEDIUM (0.70) | 0.75 | 0.75, 0.70, 0.75, 0.75, 0.75 | 0.792 / 22.0%; 0.653 / 50.5%; 0.743 / 20.6%; 0.769 / 23.3%; 0.835 / 22.5% |
| PROTECT | HIGH (0.60) | 0.60 | 0.60, 0.60, 0.60, 0.60, 0.60 | 0.592 / 70.9%; 0.572 / 68.4%; 0.634 / 66.4%; 0.626 / 71.5%; 0.619 / 68.8% |
| PROTECT_ALT | LOW (0.80) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PROTECT_ALT | MEDIUM (0.70) | 0.75 | 0.75, 0.75, 0.75, 0.75, 0.75 | 0.731 / 22.0%; 0.754 / 23.5%; 0.661 / 20.6%; 0.711 / 23.3%; 0.738 / 22.5% |
| PROTECT_ALT | HIGH (0.60) | 0.75 | 0.75, 0.75, 0.75, 0.75, 0.75 | 0.731 / 22.0%; 0.754 / 23.5%; 0.661 / 20.6%; 0.711 / 23.3%; 0.738 / 22.5% |
| OUT | LOW (0.80) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| OUT | MEDIUM (0.70) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| OUT | HIGH (0.60) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |

## Per-line tables, all months (out of fold, K = 5 wall seconds)
### OUT
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 76.4% | 0.572 | 0.342 | 97.5% | 668 | 59.3% |
| 0.65 | 72.0% | 0.588 | 0.363 | 97.3% | 665 | 55.6% |
| 0.70 | 70.3% | 0.587 | 0.361 | 94.7% | 662 | 55.2% |
| 0.75 | 61.0% | 0.585 | 0.350 | 79.6% | 582 | 45.6% |
| 0.80 | 60.7% | 0.584 | 0.351 | 79.3% | 582 | 45.6% |
| 0.85 | 60.7% | 0.584 | 0.351 | 79.3% | 582 | 45.6% |
| 0.90 | 52.1% | 0.551 | 0.296 | 57.5% | 874 | 42.8% |
| 0.95 | 38.9% | 0.562 | 0.241 | 34.9% | 1147 | 20.6% |
| 0.97 | 10.6% | 0.553 | 0.188 | 7.4% | 1093 | 0.0% |
### PAY
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 23.9% | 0.490 | 0.094 | 8.4% | 3234 | 8.6% |
| 0.65 | 23.3% | 0.514 | 0.096 | 8.4% | 3192 | 8.6% |
| 0.70 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.75 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.80 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### PROTECT
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 69.2% | 0.607 | 0.192 | 49.6% | 1530 | 61.5% |
| 0.65 | 69.1% | 0.607 | 0.193 | 49.6% | 1530 | 61.5% |
| 0.70 | 52.3% | 0.692 | 0.167 | 32.5% | 1889 | 36.0% |
| 0.75 | 22.4% | 0.786 | 0.101 | 8.4% | 3035 | 8.6% |
| 0.80 | 22.4% | 0.786 | 0.101 | 8.4% | 3035 | 8.6% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### PROTECT_ALT (alternate: halves AND then does not reach the Target)
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 69.2% | 0.470 | 0.192 | 49.6% | 1530 | 61.5% |
| 0.65 | 69.1% | 0.469 | 0.193 | 49.6% | 1530 | 61.5% |
| 0.70 | 52.3% | 0.571 | 0.167 | 32.5% | 1889 | 36.0% |
| 0.75 | 22.4% | 0.720 | 0.101 | 8.4% | 3035 | 8.6% |
| 0.80 | 22.4% | 0.720 | 0.101 | 8.4% | 3035 | 8.6% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### OUT_A2
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 54.1% | 0.521 | 0.251 | 50.7% | 1075 | 46.1% |
| 0.65 | 49.5% | 0.539 | 0.275 | 50.7% | 1040 | 41.8% |
| 0.70 | 49.5% | 0.539 | 0.275 | 50.7% | 1040 | 41.8% |
| 0.75 | 49.5% | 0.539 | 0.275 | 50.7% | 1040 | 41.8% |
| 0.80 | 49.5% | 0.539 | 0.275 | 50.7% | 1040 | 41.8% |
| 0.85 | 49.5% | 0.539 | 0.275 | 50.7% | 1040 | 41.8% |
| 0.90 | 49.5% | 0.539 | 0.275 | 50.7% | 1040 | 41.8% |
| 0.95 | 37.7% | 0.553 | 0.228 | 32.0% | 1263 | 20.6% |
| 0.97 | 9.1% | 0.520 | 0.127 | 4.3% | 2255 | 0.0% |
### OUT_A3
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 25.9% | 0.639 | 0.490 | 47.3% | 472 | 20.3% |
| 0.65 | 25.9% | 0.639 | 0.490 | 47.3% | 472 | 20.3% |
| 0.70 | 25.9% | 0.639 | 0.490 | 47.3% | 472 | 20.3% |
| 0.75 | 14.1% | 0.711 | 0.568 | 29.9% | 244 | 5.2% |
| 0.80 | 14.1% | 0.711 | 0.568 | 29.9% | 244 | 5.2% |
| 0.85 | 14.1% | 0.711 | 0.568 | 29.9% | 244 | 5.2% |
| 0.90 | 3.3% | 0.736 | 0.621 | 7.5% | 212 | 1.3% |
| 0.95 | 1.5% | 0.732 | 0.537 | 3.1% | 375 | 0.0% |
| 0.97 | 1.5% | 0.732 | 0.537 | 3.1% | 375 | 0.0% |
### OUT_RED
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 43.5% | 0.635 | 0.507 | 82.3% | 416 | 33.8% |
| 0.65 | 42.7% | 0.635 | 0.506 | 80.6% | 416 | 33.4% |
| 0.70 | 39.2% | 0.635 | 0.509 | 74.3% | 408 | 32.4% |
| 0.75 | 15.7% | 0.745 | 0.656 | 38.4% | 138 | 8.5% |
| 0.80 | 13.3% | 0.742 | 0.708 | 35.2% | 116 | 8.5% |
| 0.85 | 12.7% | 0.743 | 0.716 | 33.8% | 108 | 8.5% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |

## Per-line tables, last six months (night/ET month >= 2026-07) (out of fold, K = 5 wall seconds)
### OUT
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 80.5% | 0.580 | 0.399 | 99.3% | 632 | 62.7% |
| 0.65 | 78.3% | 0.579 | 0.410 | 99.3% | 562 | 62.0% |
| 0.70 | 77.7% | 0.578 | 0.408 | 98.0% | 598 | 62.0% |
| 0.75 | 66.2% | 0.584 | 0.407 | 83.2% | 396 | 49.4% |
| 0.80 | 66.2% | 0.584 | 0.407 | 83.2% | 396 | 49.4% |
| 0.85 | 66.2% | 0.584 | 0.407 | 83.2% | 396 | 49.4% |
| 0.90 | 56.4% | 0.554 | 0.354 | 61.7% | 662 | 45.6% |
| 0.95 | 39.0% | 0.556 | 0.283 | 34.2% | 984 | 23.4% |
| 0.97 | 8.9% | 0.537 | 0.220 | 6.0% | 427 | 0.0% |
### PAY
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 18.7% | 0.465 | 0.105 | 6.0% | 3180 | 5.7% |
| 0.65 | 18.2% | 0.488 | 0.107 | 6.0% | 3180 | 5.7% |
| 0.70 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.75 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.80 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### PROTECT
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 66.4% | 0.611 | 0.222 | 45.6% | 1492 | 66.5% |
| 0.65 | 65.9% | 0.612 | 0.224 | 45.6% | 1492 | 66.5% |
| 0.70 | 47.1% | 0.696 | 0.212 | 30.9% | 1642 | 37.3% |
| 0.75 | 17.6% | 0.852 | 0.111 | 6.0% | 3180 | 5.7% |
| 0.80 | 17.6% | 0.852 | 0.111 | 6.0% | 3180 | 5.7% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### PROTECT_ALT (alternate: halves AND then does not reach the Target)
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 66.4% | 0.425 | 0.222 | 45.6% | 1492 | 66.5% |
| 0.65 | 65.9% | 0.424 | 0.224 | 45.6% | 1492 | 66.5% |
| 0.70 | 47.1% | 0.521 | 0.212 | 30.9% | 1642 | 37.3% |
| 0.75 | 17.6% | 0.765 | 0.111 | 6.0% | 3180 | 5.7% |
| 0.80 | 17.6% | 0.765 | 0.111 | 6.0% | 3180 | 5.7% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### OUT_A2
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 56.6% | 0.529 | 0.307 | 53.7% | 1002 | 47.5% |
| 0.65 | 53.6% | 0.530 | 0.324 | 53.7% | 920 | 45.6% |
| 0.70 | 53.6% | 0.530 | 0.324 | 53.7% | 920 | 45.6% |
| 0.75 | 53.6% | 0.530 | 0.324 | 53.7% | 920 | 45.6% |
| 0.80 | 53.6% | 0.530 | 0.324 | 53.7% | 920 | 45.6% |
| 0.85 | 53.6% | 0.530 | 0.324 | 53.7% | 920 | 45.6% |
| 0.90 | 53.6% | 0.530 | 0.324 | 53.7% | 920 | 45.6% |
| 0.95 | 37.3% | 0.535 | 0.256 | 29.5% | 1088 | 23.4% |
| 0.97 | 6.9% | 0.438 | 0.062 | 1.3% | 5207 | 0.0% |
### OUT_A3
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 30.8% | 0.606 | 0.500 | 47.7% | 538 | 24.1% |
| 0.65 | 30.8% | 0.606 | 0.500 | 47.7% | 538 | 24.1% |
| 0.70 | 30.8% | 0.606 | 0.500 | 47.7% | 538 | 24.1% |
| 0.75 | 16.3% | 0.667 | 0.573 | 28.9% | 337 | 6.3% |
| 0.80 | 16.3% | 0.667 | 0.573 | 28.9% | 337 | 6.3% |
| 0.85 | 16.3% | 0.667 | 0.573 | 28.9% | 337 | 6.3% |
| 0.90 | 3.5% | 0.875 | 0.812 | 8.7% | 358 | 0.0% |
| 0.95 | 2.2% | 0.800 | 0.700 | 4.7% | 375 | 0.0% |
| 0.97 | 2.2% | 0.800 | 0.700 | 4.7% | 375 | 0.0% |
### OUT_RED
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 52.5% | 0.620 | 0.541 | 87.9% | 410 | 40.5% |
| 0.65 | 51.6% | 0.613 | 0.534 | 85.2% | 410 | 40.5% |
| 0.70 | 49.2% | 0.612 | 0.533 | 81.2% | 410 | 40.5% |
| 0.75 | 19.5% | 0.733 | 0.700 | 42.3% | 127 | 9.5% |
| 0.80 | 17.4% | 0.762 | 0.738 | 39.6% | 114 | 9.5% |
| 0.85 | 15.6% | 0.764 | 0.750 | 36.2% | 82 | 9.5% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |

# ASIA (7071 trades, roll days out; bare exit shares: Target 14.8%, Stop 25.0%)

TOP LINES (state-only odds, the 0035Z dial lines chosen on all trades):
- ASIA, ALL MONTHS, at LOW: the state-only ladder touches 31.3% of trades, is right on 81.6% of them, catches 19.2% of stop-outs a median 2919 s early, and touches 20.3% of Target trades (first rung to fire {'PROTECT': 2212}; lines {'PAY': None, 'PROTECT': 0.75, 'OUT': None}).
- ASIA, ALL MONTHS, at MEDIUM: the state-only ladder touches 61.3% of trades, is right on 70.5% of them, catches 46.8% of stop-outs a median 2689 s early, and touches 55.9% of Target trades (first rung to fire {'PROTECT': 4147, 'OUT': 189}; lines {'PAY': None, 'PROTECT': 0.65, 'OUT': 0.97}).
- ASIA, ALL MONTHS, at HIGH: the state-only ladder touches 90.6% of trades, is right on 64.8% of them, catches 98.2% of stop-outs a median 1235 s early, and touches 79.4% of Target trades (first rung to fire {'PROTECT': 3675, 'OUT': 2731}; lines {'PAY': None, 'PROTECT': 0.6, 'OUT': 0.6}).
- ASIA, LAST SIX MONTHS (2026-07..), at LOW: the state-only ladder touches 19.9% of trades, is right on 85.4% of them, catches 16.2% of stop-outs a median 2358 s early, and touches 16.6% of Target trades (first rung to fire {'PROTECT': 371}; lines {'PAY': None, 'PROTECT': 0.75, 'OUT': None}).
- ASIA, LAST SIX MONTHS (2026-07..), at MEDIUM: the state-only ladder touches 51.7% of trades, is right on 73.4% of them, catches 44.0% of stop-outs a median 2172 s early, and touches 52.3% of Target trades (first rung to fire {'PROTECT': 916, 'OUT': 50}; lines {'PAY': None, 'PROTECT': 0.65, 'OUT': 0.97}).
- ASIA, LAST SIX MONTHS (2026-07..), at HIGH: the state-only ladder touches 91.5% of trades, is right on 65.8% of them, catches 99.4% of stop-outs a median 942 s early, and touches 80.2% of Target trades (first rung to fire {'PROTECT': 764, 'OUT': 946}; lines {'PAY': None, 'PROTECT': 0.6, 'OUT': 0.6}).

## Dial lines by per-trade precision (lowest line with precision >= target and >= 30 fired trades; chosen on training folds, read on held-out fold)
| rung | dial | line (all trades) | line chosen with each fold held out | held-out precision / touched, folds 0..4 |
|---|---|---|---|---|
| PAY | LOW (0.80) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PAY | MEDIUM (0.70) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PAY | HIGH (0.60) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PROTECT | LOW (0.80) | 0.75 | 0.75, 0.75, 0.75, 0.75, 0.75 | 0.788 / 38.8%; 0.822 / 31.1%; 0.818 / 27.1%; 0.831 / 29.2%; 0.825 / 31.4% |
| PROTECT | MEDIUM (0.70) | 0.65 | 0.65, 0.65, 0.65, 0.65, 0.70 | 0.625 / 75.3%; 0.722 / 60.2%; 0.726 / 53.8%; 0.722 / 56.2%; 0.753 / 58.0% |
| PROTECT | HIGH (0.60) | 0.60 | 0.60, 0.60, 0.60, 0.60, 0.60 | 0.623 / 75.5%; 0.663 / 76.3%; 0.643 / 70.4%; 0.662 / 72.3%; 0.687 / 75.9% |
| PROTECT_ALT | LOW (0.80) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PROTECT_ALT | MEDIUM (0.70) | 0.75 | 0.75, 0.75, 0.75, 0.75, 0.75 | 0.737 / 38.8%; 0.733 / 31.1%; 0.746 / 27.1%; 0.767 / 29.2%; 0.727 / 31.4% |
| PROTECT_ALT | HIGH (0.60) | 0.65 | 0.65, 0.65, 0.65, 0.65, 0.65 | 0.563 / 75.3%; 0.622 / 60.2%; 0.632 / 53.8%; 0.621 / 56.2%; 0.652 / 58.0% |
| OUT | LOW (0.80) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| OUT | MEDIUM (0.70) | 0.97 | 0.97, 0.97, none, none, 0.97 | 0.676 / 8.2%; 0.646 / 8.6%; n/a; n/a; 0.703 / 7.8% |
| OUT | HIGH (0.60) | 0.60 | 0.60, 0.60, 0.60, 0.60, 0.60 | 0.599 / 69.7%; 0.596 / 73.5%; 0.607 / 72.9%; 0.620 / 76.7%; 0.601 / 73.0% |

## Per-line tables, all months (out of fold, K = 5 wall seconds)
### OUT
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 73.2% | 0.605 | 0.320 | 93.6% | 1053 | 58.8% |
| 0.65 | 70.6% | 0.617 | 0.332 | 93.6% | 1052 | 55.2% |
| 0.70 | 66.3% | 0.624 | 0.337 | 89.5% | 1087 | 53.1% |
| 0.75 | 65.0% | 0.625 | 0.338 | 87.8% | 1072 | 51.8% |
| 0.80 | 58.0% | 0.628 | 0.341 | 79.1% | 981 | 46.6% |
| 0.85 | 57.1% | 0.627 | 0.341 | 77.9% | 974 | 46.5% |
| 0.90 | 55.2% | 0.620 | 0.328 | 72.5% | 1094 | 46.3% |
| 0.95 | 41.5% | 0.610 | 0.266 | 44.2% | 1996 | 30.9% |
| 0.97 | 7.8% | 0.707 | 0.282 | 8.8% | 2117 | 0.0% |
### PAY
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 31.3% | 0.486 | 0.153 | 19.2% | 2919 | 20.3% |
| 0.65 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.70 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.75 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.80 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### PROTECT
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 73.9% | 0.656 | 0.201 | 59.4% | 2430 | 74.7% |
| 0.65 | 60.3% | 0.706 | 0.184 | 44.3% | 2786 | 55.9% |
| 0.70 | 58.1% | 0.723 | 0.184 | 42.7% | 2782 | 54.0% |
| 0.75 | 31.3% | 0.816 | 0.153 | 19.2% | 2919 | 20.3% |
| 0.80 | 25.3% | 0.812 | 0.150 | 15.2% | 2920 | 16.9% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### PROTECT_ALT (alternate: halves AND then does not reach the Target)
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 73.9% | 0.568 | 0.201 | 59.4% | 2430 | 74.7% |
| 0.65 | 60.3% | 0.616 | 0.184 | 44.3% | 2786 | 55.9% |
| 0.70 | 58.1% | 0.631 | 0.184 | 42.7% | 2782 | 54.0% |
| 0.75 | 31.3% | 0.742 | 0.153 | 19.2% | 2919 | 20.3% |
| 0.80 | 25.3% | 0.736 | 0.150 | 15.2% | 2920 | 16.9% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### OUT_A2
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 54.3% | 0.565 | 0.258 | 56.1% | 1732 | 50.1% |
| 0.65 | 51.1% | 0.584 | 0.274 | 56.1% | 1722 | 46.0% |
| 0.70 | 49.1% | 0.596 | 0.285 | 56.1% | 1690 | 44.2% |
| 0.75 | 49.1% | 0.596 | 0.285 | 56.1% | 1690 | 44.2% |
| 0.80 | 49.1% | 0.596 | 0.285 | 56.1% | 1690 | 44.2% |
| 0.85 | 49.1% | 0.596 | 0.285 | 56.1% | 1690 | 44.2% |
| 0.90 | 49.1% | 0.596 | 0.285 | 56.1% | 1690 | 44.2% |
| 0.95 | 41.5% | 0.610 | 0.266 | 44.2% | 1996 | 30.9% |
| 0.97 | 7.8% | 0.707 | 0.282 | 8.8% | 2117 | 0.0% |
### OUT_A3
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 25.5% | 0.669 | 0.445 | 45.4% | 714 | 17.2% |
| 0.65 | 25.5% | 0.669 | 0.445 | 45.4% | 714 | 17.2% |
| 0.70 | 25.5% | 0.669 | 0.445 | 45.4% | 714 | 17.2% |
| 0.75 | 23.1% | 0.680 | 0.457 | 42.1% | 657 | 14.9% |
| 0.80 | 11.6% | 0.761 | 0.596 | 27.5% | 265 | 5.0% |
| 0.85 | 10.1% | 0.779 | 0.638 | 25.8% | 228 | 5.0% |
| 0.90 | 7.7% | 0.771 | 0.634 | 19.6% | 226 | 4.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### OUT_RED
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 36.3% | 0.683 | 0.468 | 67.8% | 600 | 24.7% |
| 0.65 | 36.3% | 0.683 | 0.468 | 67.8% | 600 | 24.7% |
| 0.70 | 15.1% | 0.773 | 0.595 | 35.9% | 260 | 6.5% |
| 0.75 | 12.7% | 0.792 | 0.641 | 32.6% | 208 | 6.5% |
| 0.80 | 4.2% | 0.783 | 0.613 | 10.4% | 202 | 2.4% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |

## Per-line tables, last six months (night/ET month >= 2026-07) (out of fold, K = 5 wall seconds)
### OUT
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 79.6% | 0.625 | 0.427 | 95.9% | 797 | 63.8% |
| 0.65 | 79.0% | 0.630 | 0.430 | 95.9% | 797 | 62.7% |
| 0.70 | 74.9% | 0.631 | 0.430 | 91.1% | 832 | 61.9% |
| 0.75 | 74.1% | 0.630 | 0.429 | 89.9% | 818 | 60.6% |
| 0.80 | 66.6% | 0.641 | 0.440 | 82.8% | 743 | 55.0% |
| 0.85 | 66.1% | 0.639 | 0.439 | 82.0% | 740 | 54.7% |
| 0.90 | 63.4% | 0.627 | 0.426 | 76.2% | 784 | 54.7% |
| 0.95 | 39.6% | 0.609 | 0.372 | 41.6% | 1652 | 32.7% |
| 0.97 | 7.0% | 0.740 | 0.405 | 8.0% | 1914 | 0.0% |
### PAY
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 19.9% | 0.493 | 0.288 | 16.2% | 2358 | 16.6% |
| 0.65 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.70 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.75 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.80 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### PROTECT
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 69.1% | 0.661 | 0.299 | 58.4% | 1932 | 74.0% |
| 0.65 | 50.4% | 0.728 | 0.292 | 41.6% | 2281 | 52.3% |
| 0.70 | 48.4% | 0.754 | 0.293 | 40.1% | 2358 | 50.7% |
| 0.75 | 19.9% | 0.854 | 0.288 | 16.2% | 2358 | 16.6% |
| 0.80 | 15.6% | 0.839 | 0.277 | 12.3% | 2587 | 12.6% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### PROTECT_ALT (alternate: halves AND then does not reach the Target)
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 69.1% | 0.531 | 0.299 | 58.4% | 1932 | 74.0% |
| 0.65 | 50.4% | 0.583 | 0.292 | 41.6% | 2281 | 52.3% |
| 0.70 | 48.4% | 0.606 | 0.293 | 40.1% | 2358 | 50.7% |
| 0.75 | 19.9% | 0.714 | 0.288 | 16.2% | 2358 | 16.6% |
| 0.80 | 15.6% | 0.712 | 0.277 | 12.3% | 2587 | 12.6% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### OUT_A2
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 55.1% | 0.573 | 0.362 | 56.3% | 1300 | 53.9% |
| 0.65 | 54.2% | 0.581 | 0.367 | 56.3% | 1286 | 52.3% |
| 0.70 | 53.2% | 0.589 | 0.375 | 56.3% | 1278 | 51.5% |
| 0.75 | 53.2% | 0.589 | 0.375 | 56.3% | 1278 | 51.5% |
| 0.80 | 53.2% | 0.589 | 0.375 | 56.3% | 1278 | 51.5% |
| 0.85 | 53.2% | 0.589 | 0.375 | 56.3% | 1278 | 51.5% |
| 0.90 | 53.2% | 0.589 | 0.375 | 56.3% | 1278 | 51.5% |
| 0.95 | 39.6% | 0.609 | 0.372 | 41.6% | 1652 | 32.7% |
| 0.97 | 7.0% | 0.740 | 0.405 | 8.0% | 1914 | 0.0% |
### OUT_A3
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 32.9% | 0.687 | 0.515 | 47.8% | 539 | 20.9% |
| 0.65 | 32.9% | 0.687 | 0.515 | 47.8% | 539 | 20.9% |
| 0.70 | 32.9% | 0.687 | 0.515 | 47.8% | 539 | 20.9% |
| 0.75 | 30.8% | 0.692 | 0.518 | 45.1% | 512 | 18.5% |
| 0.80 | 17.1% | 0.797 | 0.650 | 31.5% | 202 | 6.7% |
| 0.85 | 16.1% | 0.807 | 0.670 | 30.4% | 185 | 6.7% |
| 0.90 | 12.7% | 0.790 | 0.664 | 23.9% | 182 | 5.9% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### OUT_RED
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 48.6% | 0.706 | 0.529 | 72.6% | 482 | 29.2% |
| 0.65 | 48.6% | 0.706 | 0.529 | 72.6% | 482 | 29.2% |
| 0.70 | 21.9% | 0.805 | 0.641 | 39.8% | 193 | 8.6% |
| 0.75 | 19.5% | 0.810 | 0.668 | 36.8% | 171 | 8.6% |
| 0.80 | 8.3% | 0.787 | 0.639 | 15.0% | 184 | 4.6% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |

# LONDON (2847 trades, roll days out; bare exit shares: Target 20.3%, Stop 8.2%)

TOP LINES (state-only odds, the 0035Z dial lines chosen on all trades):
- LONDON, ALL MONTHS at LOW: every rung silent.
- LONDON, ALL MONTHS, at MEDIUM: the state-only ladder touches 42.0% of trades, is right on 71.2% of them, catches 24.8% of stop-outs a median 2704 s early, and touches 34.0% of Target trades (first rung to fire {'PROTECT': 1196}; lines {'PAY': None, 'PROTECT': 0.6, 'OUT': None}).
- LONDON, ALL MONTHS, at HIGH: the state-only ladder touches 42.0% of trades, is right on 71.2% of them, catches 24.8% of stop-outs a median 2704 s early, and touches 34.0% of Target trades (first rung to fire {'PROTECT': 1196}; lines {'PAY': None, 'PROTECT': 0.6, 'OUT': None}).
- LONDON, LAST SIX MONTHS (2026-07..) at LOW: every rung silent.
- LONDON, LAST SIX MONTHS (2026-07..), at MEDIUM: the state-only ladder touches 38.3% of trades, is right on 71.9% of them, catches 22.2% of stop-outs a median 3602 s early, and touches 30.7% of Target trades (first rung to fire {'PROTECT': 221}; lines {'PAY': None, 'PROTECT': 0.6, 'OUT': None}).
- LONDON, LAST SIX MONTHS (2026-07..), at HIGH: the state-only ladder touches 38.3% of trades, is right on 71.9% of them, catches 22.2% of stop-outs a median 3602 s early, and touches 30.7% of Target trades (first rung to fire {'PROTECT': 221}; lines {'PAY': None, 'PROTECT': 0.6, 'OUT': None}).

## Dial lines by per-trade precision (lowest line with precision >= target and >= 30 fired trades; chosen on training folds, read on held-out fold)
| rung | dial | line (all trades) | line chosen with each fold held out | held-out precision / touched, folds 0..4 |
|---|---|---|---|---|
| PAY | LOW (0.80) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PAY | MEDIUM (0.70) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PAY | HIGH (0.60) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PROTECT | LOW (0.80) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PROTECT | MEDIUM (0.70) | 0.60 | 0.60, 0.60, 0.60, 0.60, 0.60 | 0.701 / 46.8%; 0.735 / 42.5%; 0.718 / 42.3%; 0.704 / 43.7%; 0.703 / 34.8% |
| PROTECT | HIGH (0.60) | 0.60 | 0.60, 0.60, 0.60, 0.60, 0.60 | 0.701 / 46.8%; 0.735 / 42.5%; 0.718 / 42.3%; 0.704 / 43.7%; 0.703 / 34.8% |
| PROTECT_ALT | LOW (0.80) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PROTECT_ALT | MEDIUM (0.70) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PROTECT_ALT | HIGH (0.60) | 0.65 | 0.60, 0.65, 0.65, 0.65, 0.65 | 0.570 / 46.8%; 0.620 / 25.8%; 0.649 / 26.0%; 0.642 / 24.3%; 0.690 / 18.8% |
| OUT | LOW (0.80) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| OUT | MEDIUM (0.70) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| OUT | HIGH (0.60) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |

## Per-line tables, all months (out of fold, K = 5 wall seconds)
### OUT
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 29.4% | 0.477 | 0.183 | 65.4% | 886 | 33.0% |
| 0.65 | 29.4% | 0.477 | 0.183 | 65.4% | 886 | 33.0% |
| 0.70 | 28.8% | 0.473 | 0.173 | 60.7% | 833 | 32.6% |
| 0.75 | 25.3% | 0.456 | 0.129 | 39.7% | 1153 | 29.2% |
| 0.80 | 25.3% | 0.456 | 0.129 | 39.7% | 1153 | 29.2% |
| 0.85 | 25.0% | 0.451 | 0.121 | 36.8% | 1276 | 28.8% |
| 0.90 | 22.9% | 0.466 | 0.113 | 31.6% | 1324 | 23.8% |
| 0.95 | 8.2% | 0.496 | 0.098 | 9.8% | 1666 | 7.6% |
| 0.97 | 0.3% | 0.625 | 0.375 | 1.3% | 225 | 0.0% |
### PAY
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 20.6% | 0.480 | 0.043 | 10.7% | 2999 | 19.7% |
| 0.65 | 3.9% | 0.427 | 0.064 | 3.0% | 3639 | 8.5% |
| 0.70 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.75 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.80 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### PROTECT
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 42.0% | 0.712 | 0.048 | 24.8% | 2704 | 34.0% |
| 0.65 | 25.2% | 0.745 | 0.038 | 11.5% | 2999 | 16.8% |
| 0.70 | 21.2% | 0.740 | 0.036 | 9.4% | 2892 | 14.9% |
| 0.75 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.80 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### PROTECT_ALT (alternate: halves AND then does not reach the Target)
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 42.0% | 0.593 | 0.048 | 24.8% | 2704 | 34.0% |
| 0.65 | 25.2% | 0.632 | 0.038 | 11.5% | 2999 | 16.8% |
| 0.70 | 21.2% | 0.621 | 0.036 | 9.4% | 2892 | 14.9% |
| 0.75 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.80 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### OUT_A2
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 24.0% | 0.447 | 0.106 | 30.8% | 1830 | 28.0% |
| 0.65 | 24.0% | 0.447 | 0.106 | 30.8% | 1830 | 28.0% |
| 0.70 | 24.0% | 0.447 | 0.106 | 30.8% | 1830 | 28.0% |
| 0.75 | 24.0% | 0.447 | 0.106 | 30.8% | 1830 | 28.0% |
| 0.80 | 24.0% | 0.447 | 0.106 | 30.8% | 1830 | 28.0% |
| 0.85 | 24.0% | 0.447 | 0.106 | 30.8% | 1830 | 28.0% |
| 0.90 | 22.4% | 0.463 | 0.105 | 28.6% | 1430 | 23.3% |
| 0.95 | 7.9% | 0.491 | 0.088 | 8.5% | 1764 | 7.6% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### OUT_A3
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 2.1% | 0.633 | 0.567 | 14.5% | 364 | 2.4% |
| 0.65 | 2.1% | 0.633 | 0.567 | 14.5% | 364 | 2.4% |
| 0.70 | 2.1% | 0.633 | 0.567 | 14.5% | 364 | 2.4% |
| 0.75 | 1.5% | 0.571 | 0.500 | 9.0% | 386 | 1.7% |
| 0.80 | 1.5% | 0.571 | 0.500 | 9.0% | 386 | 1.7% |
| 0.85 | 1.2% | 0.515 | 0.455 | 6.4% | 409 | 1.4% |
| 0.90 | 0.6% | 0.562 | 0.438 | 3.0% | 409 | 0.5% |
| 0.95 | 0.3% | 0.625 | 0.375 | 1.3% | 225 | 0.0% |
| 0.97 | 0.3% | 0.625 | 0.375 | 1.3% | 225 | 0.0% |
### OUT_RED
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 6.6% | 0.590 | 0.521 | 41.9% | 447 | 7.6% |
| 0.65 | 6.6% | 0.590 | 0.521 | 41.9% | 447 | 7.6% |
| 0.70 | 5.8% | 0.579 | 0.506 | 35.5% | 400 | 6.9% |
| 0.75 | 1.3% | 0.579 | 0.553 | 9.0% | 386 | 1.9% |
| 0.80 | 1.0% | 0.500 | 0.500 | 6.0% | 438 | 1.6% |
| 0.85 | 0.4% | 0.500 | 0.500 | 2.1% | 504 | 0.7% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |

## Per-line tables, last six months (night/ET month >= 2026-07) (out of fold, K = 5 wall seconds)
### OUT
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 33.8% | 0.462 | 0.200 | 61.9% | 1086 | 34.3% |
| 0.65 | 33.8% | 0.462 | 0.200 | 61.9% | 1086 | 34.3% |
| 0.70 | 32.8% | 0.455 | 0.185 | 55.6% | 1086 | 33.6% |
| 0.75 | 28.4% | 0.445 | 0.152 | 39.7% | 1170 | 28.6% |
| 0.80 | 28.4% | 0.445 | 0.152 | 39.7% | 1170 | 28.6% |
| 0.85 | 28.1% | 0.438 | 0.142 | 36.5% | 1348 | 28.6% |
| 0.90 | 25.8% | 0.436 | 0.121 | 28.6% | 1516 | 24.3% |
| 0.95 | 5.5% | 0.344 | 0.031 | 1.6% | 1777 | 7.9% |
| 0.97 | 0.2% | 0.000 | 0.000 | 0.0% | n/a | 0.0% |
### PAY
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 17.0% | 0.480 | 0.071 | 11.1% | 3623 | 13.6% |
| 0.65 | 3.5% | 0.500 | 0.150 | 4.8% | 3639 | 7.9% |
| 0.70 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.75 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.80 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### PROTECT
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 38.3% | 0.719 | 0.063 | 22.2% | 3602 | 30.7% |
| 0.65 | 19.9% | 0.826 | 0.061 | 11.1% | 3623 | 12.9% |
| 0.70 | 15.6% | 0.800 | 0.044 | 6.3% | 3029 | 10.7% |
| 0.75 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.80 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### PROTECT_ALT (alternate: halves AND then does not reach the Target)
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 38.3% | 0.570 | 0.063 | 22.2% | 3602 | 30.7% |
| 0.65 | 19.9% | 0.696 | 0.061 | 11.1% | 3623 | 12.9% |
| 0.70 | 15.6% | 0.667 | 0.044 | 6.3% | 3029 | 10.7% |
| 0.75 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.80 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### OUT_A2
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 26.2% | 0.430 | 0.113 | 27.0% | 2075 | 27.9% |
| 0.65 | 26.2% | 0.430 | 0.113 | 27.0% | 2075 | 27.9% |
| 0.70 | 26.2% | 0.430 | 0.113 | 27.0% | 2075 | 27.9% |
| 0.75 | 26.2% | 0.430 | 0.113 | 27.0% | 2075 | 27.9% |
| 0.80 | 26.2% | 0.430 | 0.113 | 27.0% | 2075 | 27.9% |
| 0.85 | 26.2% | 0.430 | 0.113 | 27.0% | 2075 | 27.9% |
| 0.90 | 25.3% | 0.438 | 0.116 | 27.0% | 1618 | 24.3% |
| 0.95 | 5.4% | 0.355 | 0.032 | 1.6% | 1777 | 7.9% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### OUT_A3
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 2.8% | 0.562 | 0.500 | 12.7% | 383 | 2.1% |
| 0.65 | 2.8% | 0.562 | 0.500 | 12.7% | 383 | 2.1% |
| 0.70 | 2.8% | 0.562 | 0.500 | 12.7% | 383 | 2.1% |
| 0.75 | 2.6% | 0.533 | 0.533 | 12.7% | 383 | 2.1% |
| 0.80 | 2.6% | 0.533 | 0.533 | 12.7% | 383 | 2.1% |
| 0.85 | 2.3% | 0.462 | 0.462 | 9.5% | 383 | 2.1% |
| 0.90 | 0.5% | 0.333 | 0.333 | 1.6% | 1086 | 0.0% |
| 0.95 | 0.2% | 0.000 | 0.000 | 0.0% | n/a | 0.0% |
| 0.97 | 0.2% | 0.000 | 0.000 | 0.0% | n/a | 0.0% |
### OUT_RED
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 9.0% | 0.538 | 0.462 | 38.1% | 552 | 9.3% |
| 0.65 | 9.0% | 0.538 | 0.462 | 38.1% | 552 | 9.3% |
| 0.70 | 8.0% | 0.522 | 0.435 | 31.7% | 452 | 8.6% |
| 0.75 | 2.4% | 0.571 | 0.571 | 12.7% | 383 | 2.1% |
| 0.80 | 2.1% | 0.500 | 0.500 | 9.5% | 383 | 2.1% |
| 0.85 | 0.3% | 0.500 | 0.500 | 1.6% | 1086 | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |

# NYAM (4387 trades, roll days out; bare exit shares: Target 41.0%, Stop 28.3%)

TOP LINES (state-only odds, the 0035Z dial lines chosen on all trades):
- NYAM, ALL MONTHS at LOW: every rung silent.
- NYAM, ALL MONTHS, at MEDIUM: the state-only ladder touches 32.4% of trades, is right on 76.1% of them, catches 21.7% of stop-outs a median 1702 s early, and touches 22.1% of Target trades (first rung to fire {'PROTECT': 1422}; lines {'PAY': None, 'PROTECT': 0.75, 'OUT': None}).
- NYAM, ALL MONTHS, at HIGH: the state-only ladder touches 62.3% of trades, is right on 66.3% of them, catches 60.8% of stop-outs a median 873 s early, and touches 50.9% of Target trades (first rung to fire {'PAY': 29, 'PROTECT': 2292, 'OUT': 411}; lines {'PAY': 0.65, 'PROTECT': 0.6, 'OUT': 0.97}).
- NYAM, LAST SIX MONTHS (2026-07..) at LOW: every rung silent.
- NYAM, LAST SIX MONTHS (2026-07..), at MEDIUM: the state-only ladder touches 25.7% of trades, is right on 81.5% of them, catches 18.7% of stop-outs a median 1515 s early, and touches 17.3% of Target trades (first rung to fire {'PROTECT': 232}; lines {'PAY': None, 'PROTECT': 0.75, 'OUT': None}).
- NYAM, LAST SIX MONTHS (2026-07..), at HIGH: the state-only ladder touches 56.1% of trades, is right on 68.2% of them, catches 54.8% of stop-outs a median 707 s early, and touches 43.6% of Target trades (first rung to fire {'PAY': 8, 'PROTECT': 413, 'OUT': 86}; lines {'PAY': 0.65, 'PROTECT': 0.6, 'OUT': 0.97}).

## Dial lines by per-trade precision (lowest line with precision >= target and >= 30 fired trades; chosen on training folds, read on held-out fold)
| rung | dial | line (all trades) | line chosen with each fold held out | held-out precision / touched, folds 0..4 |
|---|---|---|---|---|
| PAY | LOW (0.80) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PAY | MEDIUM (0.70) | SILENT | 0.80, none, 0.80, none, none | 0.653 / 17.2%; n/a; 0.688 / 10.5%; n/a; n/a |
| PAY | HIGH (0.60) | 0.65 | 0.65, 0.70, 0.65, 0.65, 0.70 | 0.557 / 22.0%; 0.674 / 13.7%; 0.620 / 13.2%; 0.590 / 11.7%; 0.744 / 11.3% |
| PROTECT | LOW (0.80) | SILENT | none, 0.85, 0.85, 0.85, none | n/a; 0.770 / 12.0%; 0.771 / 10.5%; 0.770 / 8.3%; n/a |
| PROTECT | MEDIUM (0.70) | 0.75 | 0.75, 0.75, 0.75, 0.75, 0.75 | 0.759 / 42.3%; 0.757 / 37.5%; 0.739 / 31.8%; 0.778 / 27.2%; 0.788 / 21.7% |
| PROTECT | HIGH (0.60) | 0.60 | 0.60, 0.60, 0.60, 0.60, 0.60 | 0.632 / 65.1%; 0.664 / 57.8%; 0.643 / 52.6%; 0.645 / 51.3%; 0.671 / 59.5% |
| PROTECT_ALT | LOW (0.80) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| PROTECT_ALT | MEDIUM (0.70) | 0.85 | 0.85, 0.85, 0.85, 0.85, 0.85 | 0.773 / 17.2%; 0.690 / 12.0%; 0.719 / 10.5%; 0.703 / 8.3%; 0.769 / 10.2% |
| PROTECT_ALT | HIGH (0.60) | 0.80 | 0.80, 0.80, 0.80, 0.80, 0.80 | 0.620 / 29.2%; 0.603 / 24.3%; 0.637 / 20.7%; 0.678 / 16.3%; 0.679 / 21.7% |
| OUT | LOW (0.80) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| OUT | MEDIUM (0.70) | SILENT | none, none, none, none, none | n/a; n/a; n/a; n/a; n/a |
| OUT | HIGH (0.60) | 0.97 | 0.97, 0.97, 0.97, 0.97, 0.97 | 0.614 / 24.7%; 0.619 / 15.6%; 0.571 / 19.3%; 0.650 / 19.8%; 0.647 / 22.7% |

## Per-line tables, all months (out of fold, K = 5 wall seconds)
### OUT
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 66.7% | 0.545 | 0.413 | 97.3% | 560 | 37.7% |
| 0.65 | 64.2% | 0.548 | 0.423 | 96.0% | 550 | 35.2% |
| 0.70 | 58.1% | 0.540 | 0.415 | 85.3% | 552 | 33.3% |
| 0.75 | 57.5% | 0.540 | 0.419 | 85.3% | 552 | 32.9% |
| 0.80 | 57.5% | 0.540 | 0.419 | 85.3% | 552 | 32.9% |
| 0.85 | 57.0% | 0.538 | 0.416 | 83.9% | 563 | 32.8% |
| 0.90 | 43.6% | 0.531 | 0.396 | 60.9% | 672 | 23.5% |
| 0.95 | 28.4% | 0.584 | 0.458 | 46.0% | 700 | 4.5% |
| 0.97 | 20.3% | 0.620 | 0.504 | 36.1% | 557 | 0.9% |
### PAY
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 18.8% | 0.564 | 0.085 | 5.6% | 2074 | 8.3% |
| 0.65 | 15.4% | 0.604 | 0.096 | 5.2% | 1992 | 4.1% |
| 0.70 | 13.2% | 0.664 | 0.112 | 5.2% | 1923 | 3.1% |
| 0.75 | 12.7% | 0.673 | 0.114 | 5.2% | 1885 | 2.9% |
| 0.80 | 9.1% | 0.698 | 0.128 | 4.1% | 1535 | 2.1% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### PROTECT
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 57.1% | 0.651 | 0.223 | 45.0% | 1235 | 50.9% |
| 0.65 | 57.0% | 0.652 | 0.224 | 45.0% | 1235 | 50.9% |
| 0.70 | 57.0% | 0.652 | 0.224 | 45.0% | 1235 | 50.9% |
| 0.75 | 32.4% | 0.761 | 0.189 | 21.7% | 1702 | 22.1% |
| 0.80 | 22.5% | 0.793 | 0.174 | 13.8% | 1820 | 11.5% |
| 0.85 | 11.6% | 0.798 | 0.123 | 5.1% | 1748 | 2.7% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### PROTECT_ALT (alternate: halves AND then does not reach the Target)
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 57.1% | 0.418 | 0.223 | 45.0% | 1235 | 50.9% |
| 0.65 | 57.0% | 0.419 | 0.224 | 45.0% | 1235 | 50.9% |
| 0.70 | 57.0% | 0.419 | 0.224 | 45.0% | 1235 | 50.9% |
| 0.75 | 32.4% | 0.557 | 0.189 | 21.7% | 1702 | 22.1% |
| 0.80 | 22.5% | 0.638 | 0.174 | 13.8% | 1820 | 11.5% |
| 0.85 | 11.6% | 0.734 | 0.123 | 5.1% | 1748 | 2.7% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### OUT_A2
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 44.8% | 0.492 | 0.321 | 50.9% | 705 | 32.8% |
| 0.65 | 42.6% | 0.495 | 0.337 | 50.8% | 701 | 29.8% |
| 0.70 | 42.3% | 0.496 | 0.340 | 50.8% | 701 | 29.8% |
| 0.75 | 41.4% | 0.493 | 0.347 | 50.8% | 701 | 29.4% |
| 0.80 | 41.4% | 0.493 | 0.347 | 50.8% | 701 | 29.4% |
| 0.85 | 41.4% | 0.493 | 0.347 | 50.8% | 701 | 29.4% |
| 0.90 | 37.4% | 0.503 | 0.347 | 45.9% | 786 | 23.5% |
| 0.95 | 22.6% | 0.549 | 0.390 | 31.2% | 879 | 4.5% |
| 0.97 | 16.0% | 0.564 | 0.413 | 23.4% | 871 | 0.9% |
### OUT_A3
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 26.6% | 0.615 | 0.538 | 50.6% | 486 | 5.1% |
| 0.65 | 24.7% | 0.622 | 0.549 | 47.9% | 444 | 5.1% |
| 0.70 | 17.3% | 0.649 | 0.611 | 37.5% | 301 | 5.1% |
| 0.75 | 17.3% | 0.649 | 0.611 | 37.5% | 301 | 5.1% |
| 0.80 | 17.3% | 0.649 | 0.611 | 37.5% | 301 | 5.1% |
| 0.85 | 14.7% | 0.674 | 0.639 | 33.2% | 226 | 5.1% |
| 0.90 | 4.4% | 0.799 | 0.789 | 12.3% | 228 | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### OUT_RED
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 47.3% | 0.623 | 0.540 | 90.3% | 430 | 12.4% |
| 0.65 | 45.0% | 0.628 | 0.550 | 87.5% | 418 | 11.7% |
| 0.70 | 33.8% | 0.625 | 0.558 | 66.6% | 439 | 6.7% |
| 0.75 | 33.5% | 0.627 | 0.560 | 66.4% | 434 | 6.7% |
| 0.80 | 33.4% | 0.627 | 0.561 | 66.3% | 434 | 6.7% |
| 0.85 | 24.5% | 0.613 | 0.533 | 46.1% | 660 | 1.9% |
| 0.90 | 15.6% | 0.704 | 0.674 | 37.2% | 381 | 0.0% |
| 0.95 | 13.5% | 0.716 | 0.694 | 33.0% | 338 | 0.0% |
| 0.97 | 6.1% | 0.810 | 0.802 | 17.3% | 197 | 0.0% |

## Per-line tables, last six months (night/ET month >= 2026-07) (out of fold, K = 5 wall seconds)
### OUT
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 67.7% | 0.562 | 0.474 | 98.6% | 414 | 40.2% |
| 0.65 | 66.3% | 0.563 | 0.481 | 98.0% | 410 | 39.3% |
| 0.70 | 60.8% | 0.553 | 0.465 | 87.1% | 446 | 38.3% |
| 0.75 | 60.3% | 0.550 | 0.470 | 87.1% | 446 | 38.1% |
| 0.80 | 60.3% | 0.550 | 0.470 | 87.1% | 446 | 38.1% |
| 0.85 | 59.2% | 0.544 | 0.462 | 84.0% | 456 | 38.1% |
| 0.90 | 41.2% | 0.524 | 0.414 | 52.4% | 647 | 24.8% |
| 0.95 | 23.6% | 0.629 | 0.545 | 39.5% | 732 | 3.1% |
| 0.97 | 17.1% | 0.652 | 0.587 | 31.0% | 533 | 0.2% |
### PAY
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 12.1% | 0.642 | 0.128 | 4.8% | 1383 | 4.6% |
| 0.65 | 10.1% | 0.703 | 0.154 | 4.8% | 1383 | 2.2% |
| 0.70 | 8.2% | 0.743 | 0.189 | 4.8% | 1301 | 2.2% |
| 0.75 | 7.6% | 0.754 | 0.188 | 4.4% | 1624 | 2.2% |
| 0.80 | 6.0% | 0.741 | 0.222 | 4.1% | 916 | 1.4% |
| 0.85 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### PROTECT
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 50.7% | 0.670 | 0.260 | 40.5% | 1024 | 43.6% |
| 0.65 | 50.6% | 0.672 | 0.260 | 40.5% | 1024 | 43.6% |
| 0.70 | 50.6% | 0.672 | 0.260 | 40.5% | 1024 | 43.6% |
| 0.75 | 25.7% | 0.815 | 0.237 | 18.7% | 1515 | 17.3% |
| 0.80 | 16.3% | 0.830 | 0.224 | 11.2% | 1536 | 8.7% |
| 0.85 | 6.9% | 0.919 | 0.210 | 4.4% | 1077 | 1.9% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### PROTECT_ALT (alternate: halves AND then does not reach the Target)
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 50.7% | 0.415 | 0.260 | 40.5% | 1024 | 43.6% |
| 0.65 | 50.6% | 0.416 | 0.260 | 40.5% | 1024 | 43.6% |
| 0.70 | 50.6% | 0.416 | 0.260 | 40.5% | 1024 | 43.6% |
| 0.75 | 25.7% | 0.569 | 0.237 | 18.7% | 1515 | 17.3% |
| 0.80 | 16.3% | 0.612 | 0.224 | 11.2% | 1536 | 8.7% |
| 0.85 | 6.9% | 0.823 | 0.210 | 4.4% | 1077 | 1.9% |
| 0.90 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### OUT_A2
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 44.2% | 0.475 | 0.345 | 46.9% | 709 | 36.1% |
| 0.65 | 43.0% | 0.478 | 0.355 | 46.9% | 709 | 34.7% |
| 0.70 | 43.0% | 0.476 | 0.355 | 46.9% | 709 | 34.7% |
| 0.75 | 42.5% | 0.471 | 0.359 | 46.9% | 709 | 34.5% |
| 0.80 | 42.5% | 0.471 | 0.359 | 46.9% | 709 | 34.5% |
| 0.85 | 42.5% | 0.471 | 0.359 | 46.9% | 709 | 34.5% |
| 0.90 | 36.2% | 0.495 | 0.370 | 41.2% | 765 | 24.8% |
| 0.95 | 18.7% | 0.598 | 0.491 | 28.2% | 975 | 3.1% |
| 0.97 | 12.8% | 0.603 | 0.509 | 20.1% | 871 | 0.2% |
### OUT_A3
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 25.7% | 0.694 | 0.664 | 52.4% | 324 | 5.8% |
| 0.65 | 24.2% | 0.708 | 0.676 | 50.3% | 319 | 5.8% |
| 0.70 | 18.8% | 0.718 | 0.706 | 40.8% | 226 | 5.8% |
| 0.75 | 18.8% | 0.718 | 0.706 | 40.8% | 226 | 5.8% |
| 0.80 | 18.8% | 0.718 | 0.706 | 40.8% | 226 | 5.8% |
| 0.85 | 16.5% | 0.732 | 0.725 | 36.7% | 174 | 5.8% |
| 0.90 | 4.2% | 0.816 | 0.816 | 10.5% | 175 | 0.0% |
| 0.95 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
| 0.97 | 0.0% | n/a | n/a | 0.0% | n/a | 0.0% |
### OUT_RED
| line | fires (share of trades) | per-trade precision | strict (ended at the stop) | stop-outs caught | median s before the stop | Target trades touched |
|---|---|---|---|---|---|---|
| 0.60 | 48.2% | 0.674 | 0.628 | 93.2% | 320 | 13.5% |
| 0.65 | 46.2% | 0.684 | 0.648 | 92.2% | 318 | 12.5% |
| 0.70 | 34.5% | 0.676 | 0.647 | 68.7% | 319 | 9.2% |
| 0.75 | 34.1% | 0.682 | 0.653 | 68.4% | 318 | 9.2% |
| 0.80 | 34.1% | 0.682 | 0.653 | 68.4% | 318 | 9.2% |
| 0.85 | 19.9% | 0.678 | 0.633 | 38.8% | 516 | 1.7% |
| 0.90 | 14.2% | 0.750 | 0.727 | 31.6% | 378 | 0.0% |
| 0.95 | 13.1% | 0.746 | 0.729 | 29.3% | 374 | 0.0% |
| 0.97 | 7.0% | 0.810 | 0.810 | 17.3% | 134 | 0.0% |