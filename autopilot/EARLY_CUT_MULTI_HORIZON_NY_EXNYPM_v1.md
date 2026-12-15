# EARLY_CUT_MULTI_HORIZON_NY_EXNYPM_v1: stop-within-N-seconds heads on the NY early cut vs the live early-cut sets (EX-NYPM, 15 Dec 2026)

Heads: "stop within N seconds" for N = 120, 300, 600, 900 (mean of a LightGBM and a logistic, as in the Asia stop-300 head; 5 seeds for the trees), trained on every 25th second of trades before the cut, tested after. Labels: stored h120 / h300 / h600; h900 is DERIVED (stop second = last row where h600 = 1, plus 1; agrees with the stored 120 / 300 / 600 labels on 98% of rows): approximate. Cuts 2026-02-19 and 2026-06-15 (walk-forward; the live set row is its stored month-fold out-of-fold score, a mild advantage to live). Fire: K = 5 consecutive seconds, once per trade, rate matched in the test period to the live set's own rate (NY AM 10.1, NY PM 15.3 per 100 trades; both above the 5-per-100 floor). Right = cut_right at the fire (the trade ends at or below the cut price), n_right shown; shrunk k = 25 toward the live set's right in the same scope. Cost = fired trades that were target trades; benefit = fired trades that were full stops; caught by minute m = full-stop trades fired on at or before minute m after the fill, as a share of ALL full-stop trades in the scope. Random second = random scores, 5 draws. 4 heads tried (+ live and random references). No profit tables.

### NY AM, cut 2026-02-19, scope: test period (3114 trades, 502 full stops)

| row | fires per 100 | n right | right (min-max) | shrunk k 25 | median second | target trades fired | full stops fired | caught by min 1 / 2 / 5 / 10 (% of all full stops) |
|---|---|---|---|---|---|---|---|---|
| live early-cut set (stored out-of-fold) | 10.1 | 175 | 0.829 (0.83-0.83) | 0.829 | 152 | 14 | 129 | 4.0 / 11.4 / 19.3 / 23.9 |
| random second | 10.1 | 167 | 0.476 (0.44-0.51) | 0.522 | 296 | 55 | 49 | 1.5 / 3.1 / 5.6 / 7.4 |
| stop-120 head (trees + logistic mean) | 10.1 | 174 | 0.876 (0.87-0.88) | 0.870 | 203 | 11 | 137 | 2.8 / 9.2 / 17.2 / 22.4 |
| stop-300 head (trees + logistic mean) | 10.1 | 169 | 0.847 (0.83-0.86) | 0.845 | 194 | 10 | 127 | 2.9 / 9.6 / 16.4 / 21.3 |
| stop-600 head (trees + logistic mean) | 10.1 | 169 | 0.846 (0.83-0.86) | 0.844 | 180 | 11 | 127 | 3.3 / 9.1 / 17.5 / 22.3 |
| stop-900 head (trees + logistic mean) | 10.1 | 162 | 0.826 (0.81-0.84) | 0.826 | 174 | 12 | 122 | 3.1 / 9.3 / 18.0 / 22.1 |

### NY AM, cut 2026-02-19, scope: last six months (from 2026-06-14) (1801 trades, 281 full stops)

| row | fires per 100 | n right | right (min-max) | shrunk k 25 | median second | target trades fired | full stops fired | caught by min 1 / 2 / 5 / 10 (% of all full stops) |
|---|---|---|---|---|---|---|---|---|
| live early-cut set (stored out-of-fold) | 10.4 | 109 | 0.817 (0.82-0.82) | 0.817 | 126 | 7 | 73 | 4.6 / 13.5 / 19.9 / 24.2 |
| random second | 10.4 | 94 | 0.469 (0.40-0.52) | 0.542 | 279 | 28 | 27 | 1.5 / 2.6 / 5.3 / 7.3 |
| stop-120 head (trees + logistic mean) | 10.7 | 113 | 0.865 (0.86-0.88) | 0.856 | 180 | 5 | 82 | 3.5 / 10.7 / 18.9 / 23.9 |
| stop-300 head (trees + logistic mean) | 10.8 | 115 | 0.818 (0.81-0.83) | 0.818 | 161 | 6 | 79 | 3.4 / 11.0 / 18.8 / 23.5 |
| stop-600 head (trees + logistic mean) | 10.6 | 113 | 0.828 (0.81-0.84) | 0.826 | 152 | 6 | 78 | 4.1 / 10.9 / 19.6 / 24.3 |
| stop-900 head (trees + logistic mean) | 10.4 | 108 | 0.797 (0.78-0.81) | 0.800 | 148 | 7 | 75 | 3.9 / 11.3 / 20.1 / 24.2 |

### NY AM, cut 2026-06-15, scope: test period (1801 trades, 281 full stops)

| row | fires per 100 | n right | right (min-max) | shrunk k 25 | median second | target trades fired | full stops fired | caught by min 1 / 2 / 5 / 10 (% of all full stops) |
|---|---|---|---|---|---|---|---|---|
| live early-cut set (stored out-of-fold) | 10.0 | 106 | 0.821 (0.82-0.82) | 0.821 | 128 | 6 | 71 | 4.6 / 13.5 / 19.9 / 23.5 |
| random second | 10.0 | 96 | 0.464 (0.39-0.49) | 0.538 | 285 | 29 | 27 | 1.6 / 2.7 / 5.3 / 7.3 |
| stop-120 head (trees + logistic mean) | 10.0 | 105 | 0.869 (0.86-0.88) | 0.860 | 174 | 5 | 75 | 2.0 / 9.3 / 18.2 / 22.6 |
| stop-300 head (trees + logistic mean) | 10.0 | 106 | 0.845 (0.84-0.86) | 0.840 | 159 | 6 | 73 | 2.3 / 9.9 / 18.8 / 22.2 |
| stop-600 head (trees + logistic mean) | 10.0 | 108 | 0.852 (0.83-0.87) | 0.846 | 143 | 6 | 77 | 4.3 / 11.8 / 20.4 / 24.1 |
| stop-900 head (trees + logistic mean) | 10.0 | 106 | 0.825 (0.82-0.83) | 0.824 | 142 | 7 | 74 | 4.4 / 11.7 / 20.0 / 23.4 |

### NY AM, cut 2026-06-15, scope: last six months (from 2026-06-14) (1801 trades, 281 full stops)

| row | fires per 100 | n right | right (min-max) | shrunk k 25 | median second | target trades fired | full stops fired | caught by min 1 / 2 / 5 / 10 (% of all full stops) |
|---|---|---|---|---|---|---|---|---|
| live early-cut set (stored out-of-fold) | 10.0 | 106 | 0.821 (0.82-0.82) | 0.821 | 128 | 6 | 71 | 4.6 / 13.5 / 19.9 / 23.5 |
| random second | 10.0 | 96 | 0.464 (0.39-0.49) | 0.538 | 285 | 29 | 27 | 1.6 / 2.7 / 5.3 / 7.3 |
| stop-120 head (trees + logistic mean) | 10.0 | 105 | 0.869 (0.86-0.88) | 0.860 | 174 | 5 | 75 | 2.0 / 9.3 / 18.2 / 22.6 |
| stop-300 head (trees + logistic mean) | 10.0 | 106 | 0.845 (0.84-0.86) | 0.840 | 159 | 6 | 73 | 2.3 / 9.9 / 18.8 / 22.2 |
| stop-600 head (trees + logistic mean) | 10.0 | 108 | 0.852 (0.83-0.87) | 0.846 | 143 | 6 | 77 | 4.3 / 11.8 / 20.4 / 24.1 |
| stop-900 head (trees + logistic mean) | 10.0 | 106 | 0.825 (0.82-0.83) | 0.824 | 142 | 7 | 74 | 4.4 / 11.7 / 20.0 / 23.4 |

### NY PM, cut 2026-02-19, scope: test period (1145 trades, 247 full stops)

| row | fires per 100 | n right | right (min-max) | shrunk k 25 | median second | target trades fired | full stops fired | caught by min 1 / 2 / 5 / 10 (% of all full stops) |
|---|---|---|---|---|---|---|---|---|
| live early-cut set (stored out-of-fold) | 15.3 | 142 | 0.754 (0.75-0.75) | 0.754 | 131 | 22 | 88 | 12.1 / 17.4 / 23.5 / 25.9 |
| random second | 15.3 | 132 | 0.536 (0.49-0.61) | 0.571 | 474 | 26 | 33 | 1.1 / 1.7 / 5.2 / 8.8 |
| stop-120 head (trees + logistic mean) | 15.3 | 137 | 0.841 (0.83-0.85) | 0.827 | 225 | 12 | 97 | 7.0 / 14.6 / 21.9 / 27.9 |
| stop-300 head (trees + logistic mean) | 15.3 | 141 | 0.762 (0.75-0.77) | 0.761 | 135 | 18 | 89 | 9.7 / 16.6 / 22.2 / 27.5 |
| stop-600 head (trees + logistic mean) | 15.3 | 144 | 0.767 (0.75-0.77) | 0.765 | 111 | 22 | 93 | 11.3 / 18.7 / 24.5 / 29.1 |
| stop-900 head (trees + logistic mean) | 15.3 | 142 | 0.771 (0.75-0.79) | 0.768 | 155 | 19 | 92 | 8.8 / 16.0 / 23.5 / 27.2 |

### NY PM, cut 2026-02-19, scope: last six months (from 2026-06-14) (653 trades, 132 full stops)

| row | fires per 100 | n right | right (min-max) | shrunk k 25 | median second | target trades fired | full stops fired | caught by min 1 / 2 / 5 / 10 (% of all full stops) |
|---|---|---|---|---|---|---|---|---|
| live early-cut set (stored out-of-fold) | 16.7 | 91 | 0.725 (0.73-0.73) | 0.725 | 174 | 13 | 47 | 9.8 / 15.2 / 23.5 / 25.8 |
| random second | 15.2 | 79 | 0.524 (0.49-0.58) | 0.573 | 414 | 16 | 20 | 1.5 / 2.1 / 5.5 / 10.2 |
| stop-120 head (trees + logistic mean) | 15.6 | 82 | 0.832 (0.82-0.84) | 0.807 | 231 | 6 | 50 | 6.4 / 12.7 / 21.1 / 27.1 |
| stop-300 head (trees + logistic mean) | 16.5 | 91 | 0.733 (0.72-0.74) | 0.732 | 143 | 11 | 48 | 7.1 / 14.2 / 22.3 / 27.7 |
| stop-600 head (trees + logistic mean) | 16.4 | 95 | 0.731 (0.71-0.75) | 0.730 | 131 | 16 | 51 | 8.5 / 16.2 / 23.6 / 28.9 |
| stop-900 head (trees + logistic mean) | 17.0 | 91 | 0.729 (0.71-0.74) | 0.728 | 184 | 13 | 47 | 6.5 / 12.7 / 22.0 / 25.3 |

### NY PM, cut 2026-06-15, scope: test period (653 trades, 132 full stops)

| row | fires per 100 | n right | right (min-max) | shrunk k 25 | median second | target trades fired | full stops fired | caught by min 1 / 2 / 5 / 10 (% of all full stops) |
|---|---|---|---|---|---|---|---|---|
| live early-cut set (stored out-of-fold) | 15.2 | 85 | 0.741 (0.74-0.74) | 0.741 | 174 | 11 | 47 | 9.1 / 13.6 / 22.7 / 25.8 |
| random second | 15.2 | 79 | 0.527 (0.49-0.57) | 0.578 | 424 | 16 | 19 | 1.4 / 2.0 / 5.2 / 9.8 |
| stop-120 head (trees + logistic mean) | 15.2 | 80 | 0.842 (0.82-0.85) | 0.818 | 225 | 6 | 50 | 7.1 / 13.6 / 21.1 / 26.7 |
| stop-300 head (trees + logistic mean) | 15.2 | 85 | 0.769 (0.75-0.78) | 0.763 | 179 | 8 | 47 | 7.3 / 12.3 / 21.2 / 26.5 |
| stop-600 head (trees + logistic mean) | 15.2 | 85 | 0.775 (0.76-0.78) | 0.767 | 176 | 9 | 48 | 6.5 / 13.6 / 21.7 / 26.1 |
| stop-900 head (trees + logistic mean) | 15.2 | 84 | 0.762 (0.75-0.77) | 0.757 | 218 | 9 | 46 | 5.6 / 10.3 / 18.6 / 24.5 |

### NY PM, cut 2026-06-15, scope: last six months (from 2026-06-14) (653 trades, 132 full stops)

| row | fires per 100 | n right | right (min-max) | shrunk k 25 | median second | target trades fired | full stops fired | caught by min 1 / 2 / 5 / 10 (% of all full stops) |
|---|---|---|---|---|---|---|---|---|
| live early-cut set (stored out-of-fold) | 15.2 | 85 | 0.741 (0.74-0.74) | 0.741 | 174 | 11 | 47 | 9.1 / 13.6 / 22.7 / 25.8 |
| random second | 15.2 | 79 | 0.527 (0.49-0.57) | 0.578 | 424 | 16 | 19 | 1.4 / 2.0 / 5.2 / 9.8 |
| stop-120 head (trees + logistic mean) | 15.2 | 80 | 0.842 (0.82-0.85) | 0.818 | 225 | 6 | 50 | 7.1 / 13.6 / 21.1 / 26.7 |
| stop-300 head (trees + logistic mean) | 15.2 | 85 | 0.769 (0.75-0.78) | 0.763 | 179 | 8 | 47 | 7.3 / 12.3 / 21.2 / 26.5 |
| stop-600 head (trees + logistic mean) | 15.2 | 85 | 0.775 (0.76-0.78) | 0.767 | 176 | 9 | 48 | 6.5 / 13.6 / 21.7 / 26.1 |
| stop-900 head (trees + logistic mean) | 15.2 | 84 | 0.762 (0.75-0.77) | 0.757 | 218 | 9 | 46 | 5.6 / 10.3 / 18.6 / 24.5 |

## Reading

- NY AM, cut 2026-02-19: live right 0.829, median fire 152 s, caught by minute 2: 11.4%, target trades fired 14; heads: stop-120 head right 0.876, median 203 s, min-2 catch 9.2%, target 11; stop-300 head right 0.847, median 194 s, min-2 catch 9.6%, target 10; stop-600 head right 0.846, median 180 s, min-2 catch 9.1%, target 11; stop-900 head right 0.826, median 174 s, min-2 catch 9.3%, target 12
- NY AM, cut 2026-06-15: live right 0.821, median fire 128 s, caught by minute 2: 13.5%, target trades fired 6; heads: stop-120 head right 0.869, median 174 s, min-2 catch 9.3%, target 5; stop-300 head right 0.845, median 159 s, min-2 catch 9.9%, target 6; stop-600 head right 0.852, median 143 s, min-2 catch 11.8%, target 6; stop-900 head right 0.825, median 142 s, min-2 catch 11.7%, target 7
- NY PM, cut 2026-02-19: live right 0.754, median fire 131 s, caught by minute 2: 17.4%, target trades fired 22; heads: stop-120 head right 0.841, median 225 s, min-2 catch 14.6%, target 12; stop-300 head right 0.762, median 135 s, min-2 catch 16.6%, target 18; stop-600 head right 0.767, median 111 s, min-2 catch 18.7%, target 22; stop-900 head right 0.771, median 155 s, min-2 catch 16.0%, target 19
- NY PM, cut 2026-06-15: live right 0.741, median fire 174 s, caught by minute 2: 13.6%, target trades fired 11; heads: stop-120 head right 0.842, median 225 s, min-2 catch 13.6%, target 6; stop-300 head right 0.769, median 179 s, min-2 catch 12.3%, target 8; stop-600 head right 0.775, median 176 s, min-2 catch 13.6%, target 9; stop-900 head right 0.762, median 218 s, min-2 catch 10.3%, target 9

## Verdict

No stop-within-N head fires EARLIER than the live early-cut set at equal or better right, and none catches more full stops by minute 1-2. The stop-120 and stop-300 heads have a higher right share (NY AM 0.85-0.88 vs live 0.82-0.83; NY PM 0.76-0.84 vs 0.74-0.75) but fire later (median 159-225 s vs 128-174 s) and catch fewer full stops by minute 2 (NY AM 9-10% vs 11-14%; NY PM 12-15% vs 14-17%); stop-600 / stop-900 fire at about the live second (median 111-218 s) with right 0.76-0.85 and a minute-2 catch about equal (NY PM stop-600 18.7% vs live 17.4% in one cut, 13.6% vs 13.6% in the other), at a similar number of target trades touched. Differences between the heads and the live set are within about +-3 points of full-stop catch with 71-77 full stops fired per cell: not a faster cut. h900 is a derived label. Live set row = month-fold out-of-fold. Script: /mnt/l2/l2vast/_exnypm_box1/q/cut_multi.py, results_cutmulti/.
