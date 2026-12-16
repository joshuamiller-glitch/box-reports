# Take and protect, pseudo-forward test, Asia and London (EX-LON v1)

Research only, no profit tables. Same design as EARLY_CUT_PSEUDO_FORWARD_ASIA_LONDON_EXLON_v1.md: members retrained on trades before 2026-11-05, tested on trades from 2026-11-05 to the end of the tables (2026-12-09); the unweighted retrain is the control for the half-life and last-6-months variants; the live set = the stored out-of-fold scores; random-second at the same rate (3 seeds). Layer definitions: TAKE trains on the give-back label ygb with the take right (take_right); PROTECT (stop-to-entry) trains on the best-exit label ybest with protect_right and requires the trade in profit at the fire. Retrained head = LightGBM 150 x 63 + logistic C 0.05 on the 35 secin inputs of the set (both above their own line); a "member" head, not the stored member models, so it is the same family not the same model as the live set. K = 5 once per trade, line chosen so the first-fire rate over the test trades equals the set's own target (take 0.2205; protect 0.0225 Asia, 0.0425 London). Every row carries "fires asked / fires with a defined right" (right = EX-GATE helper, exit counted); shrunk right (k = 25) is toward the random-second right at the same rate; the rows are the mean over 3 seeds where the seed matters (retrained heads and random-second).

## Asia take (174 test trades, target 0.2205 first fires per trade, asked about 38.4)

| row | fires asked / defined | defined share | right | shrunk right (k = 25) | median fire s | target touched / target trades |
|---|---|---|---|---|---|---|
| live set (stored out-of-fold scores) | 38.0 / 37.0 | 0.97 | 0.514 | 0.425 | 543 | 3.0 / 39 |
| retrained head UNWEIGHTED (control) | 38.7 / 38.7 | 1.00 | 0.560 | 0.455 | 910 | 4.0 / 39 |
| retrained head, half-life 60 d | 38.7 / 38.7 | 1.00 | 0.517 | 0.429 | 906 | 6.3 / 39 |
| retrained head, last 6 months only | 38.3 / 38.3 | 1.00 | 0.548 | 0.447 | 930 | 5.3 / 39 |
| state-only (own rate) | 34.0 / 34.0 | 1.00 | 0.559 | 0.446 | 1122 | 3.0 / 39 |
| random-second (same rate, mean of 3 seeds) | 38.7 / 38.7 | 1.00 | 0.293 | 0.293 | 762 | 12.3 / 39 |

## London take (43 test trades, target 0.2205 first fires per trade, asked about 9.5)

| row | fires asked / defined | defined share | right | shrunk right (k = 25) | median fire s | target touched / target trades |
|---|---|---|---|---|---|---|
| live set (stored out-of-fold scores) | 9.0 / 7.0 | 0.78 | 0.714 | 0.587 | 562 | 1.0 / 11 |
| retrained head UNWEIGHTED (control) | 9.0 / 7.0 | 0.78 | 0.714 | 0.587 | 776 | 0.0 / 11 |
| retrained head, half-life 60 d | 9.3 / 7.7 | 0.82 | 0.655 | 0.576 | 570 | 1.0 / 11 |
| retrained head, last 6 months only | 9.3 / 8.0 | 0.86 | 0.625 | 0.570 | 673 | 1.0 / 11 |
| state-only (own rate) | 14.0 / 12.0 | 0.86 | 0.583 | 0.562 | 724 | 1.0 / 11 |
| random-second (same rate, mean of 3 seeds) | 9.7 / 9.0 | 0.93 | 0.552 | 0.552 | 1034 | 1.0 / 11 |

## Asia protect (166 test trades, target 0.0225 first fires per trade, asked about 3.7)

| row | fires asked / defined | defined share | right | shrunk right (k = 25) | median fire s | target touched / target trades |
|---|---|---|---|---|---|---|
| live set (stored out-of-fold scores) | 4.0 / 3.0 | 0.75 | 1.000 | 0.306 | 636 | 0.0 / 38 |
| retrained head UNWEIGHTED (control) | 3.7 / 3.0 | 0.82 | 0.222 | 0.222 | 1008 | 1.3 / 38 |
| retrained head, half-life 60 d | 3.3 / 3.3 | 1.00 | 0.528 | 0.258 | 879 | 1.0 / 38 |
| retrained head, last 6 months only | 3.3 / 3.3 | 1.00 | 0.306 | 0.232 | 1012 | 1.0 / 38 |
| state-only (own rate) | 13.0 / 13.0 | 1.00 | 0.385 | 0.278 | 1950 | 1.0 / 38 |
| random-second (same rate, mean of 3 seeds) | 3.3 / 3.3 | 1.00 | 0.222 | 0.222 | 719 | 1.7 / 38 |

## London protect (41 test trades, target 0.0425 first fires per trade, asked about 1.7)

| row | fires asked / defined | defined share | right | shrunk right (k = 25) | median fire s | target touched / target trades |
|---|---|---|---|---|---|---|
| live set (stored out-of-fold scores) | 2.0 / 2.0 | 1.00 | 0.000 | 0.154 | 352 | 0.0 / 10 |
| retrained head UNWEIGHTED (control) | 1.7 / 1.7 | 1.00 | 0.333 | 0.177 | 515 | 0.0 / 10 |
| retrained head, half-life 60 d | 1.3 / 1.3 | 1.00 | 0.167 | 0.167 | 670 | 0.0 / 10 |
| retrained head, last 6 months only | 1.3 / 1.3 | 1.00 | 0.833 | 0.200 | 1191 | 0.0 / 10 |
| state-only (own rate) | 12.0 / 10.0 | 0.83 | 0.300 | 0.205 | 724 | 1.0 / 10 |
| random-second (same rate, mean of 3 seeds) | 1.3 / 1.3 | 1.00 | 0.167 | 0.167 | 1185 | 0.0 / 10 |

## Reading

- Asia take (174 test trades, about 38 asked fires, defined share 0.97-1.0): every take row reads 0.51 to 0.56 right against random-second 0.29: the take layer beats a random second out of time by about +0.2 to +0.27 on Asia. But the retrained head with no weights (0.560), the half-life variant (0.517), the last-6-months variant (0.548), the stored live scores (0.514) and the state-only lookup (0.559) are all alike: no gain from retraining, recency or the model over the state-only table. Target trades touched 3 to 6 of 39 against 12 for random-second.
- London take (43 test trades, 9 asked fires, defined 7 to 8): 0.57 to 0.71 against random-second 0.55 on 7 to 9 fires: not separable, no result. Defined share is 0.78 to 0.86 for the live set and the retrained rows: more than 10 % of the asked fires have no defined right.
- Asia and London protect: only 3 to 4 asked fires in 166 trades (Asia) and 1 to 2 in 41 trades (London), about 2 per 100 and 4 per 100: below the 5-per-100 firing floor, and right shares on 3 fires (0.22 to 1.0, or 0.0 to 0.83 in London) carry no information. Not a result.
- Control: the unweighted retrain is the control for the half-life and last-6-months variants; none of the variants is clearly above it in Asia take, so recency does not help on this window. Best-of-N: 3 variants x 4 sets.
- Window: train before 2026-11-05, test 2026-11-05 to 2026-12-09, the same Asia window as the early-cut pseudo-forward (the Asia tables hold no trades 10-31..11-04).

Files: /mnt/l2/l2vast/_work_exlon/EARLYCUTX_<ses>_<set>_pf1105_<set>_<ses>_s<seed>.json (and the _ASKED.parquet fire files next to them; the first, overwritten run is in old_pf/); script pf_generic.py (generalised from the early-cut script). Unverified details: the "retrained head" is a fresh trees + logistic pair on the set's label and inputs, not the stored member models; the stored take / protect members were not retrained.
