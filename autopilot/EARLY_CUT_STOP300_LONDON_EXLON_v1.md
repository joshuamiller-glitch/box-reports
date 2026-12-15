# London early cut: stop-300 head against the live set, state-only and random-second (EX-LON v1)

Research only, no profit tables. For the lead's EARLY_CUT_STOP300_NY_LONDON page, requested by EX-GATE.

**Set-up.** London cut3 (LO_cut3 v1b out-of-fold scores, features as the live set). Train on trades before the cut, test on trades from the cut (no gap). Cuts: 2026-02-19 and 2026-06-15. 5 seeds per cut (0-4); the seed changes the stop-300 head (trees + logistic, fixed weights, label = stop within 300 s) and the random-second row; the live set and the state-only table do not depend on it. Act rate: LOW first-fire rate 0.156 per trade (the live London cut3 set's own rate from the V1 read-out), K = 5 consecutive seconds, once per trade. Right = cut_right (EX-GATE helper, trade ends at or below the cut price, exit counted). Shrunk right = (right x n + base x 25) / (n + 25) with base = the random-second right share at the same rate. "Asked fires" = fires the line asked for; "fires" = those with a helper label. Target touched = fires on trades that later ended at the target, over all target trades in the test window. Shares by minute = share of full-stop trades fired before the stop by minute 1 / 2 / 5 / 10. Values are the mean over 5 seeds (min-max in brackets for the head and random rows only where they vary).

## Cut 2026-02-19 (test trades 1253; target trades 140; full-stop trades 487)

| row | fires per 100 | asked fires | right | shrunk right (k = 25) | median fire s | target touched / target trades | share of full-stop trades fired before the stop: min 1 / 2 / 5 / 10 |
|---|---|---|---|---|---|---|---|
| live set (stored out-of-fold scores) | 15.1 | 195 | 0.550 | 0.539 (0.534-0.544) | 2104 | 2.0 / 140 | 0.0 / 0.0 / 0.0 / 0.2 % |
| stop-300 head (trees + logistic) | 15.0 (14.9-15.1) | 196 | 0.547 (0.540-0.567) | 0.536 (0.524-0.551) | 434 (419-481) | 13.2 (12.0-14.0) / 140 | 4.4 / 5.7 / 9.2 / 14.0 % |
| state-only | 8.8 | 111 | 0.227 | 0.269 (0.261-0.278) | 488 | 34.0 / 140 | 0.6 / 1.2 / 5.3 / 8.4 % |
| random-second | 15.1 (14.9-15.2) | 196 | 0.453 (0.407-0.500) | 0.453 (0.407-0.500) | 900 (850-927) | 12.8 (9.0-16.0) / 140 | 0.9 / 1.5 / 3.3 / 6.0 % |

## Cut 2026-06-15 (test trades 684; target trades 73; full-stop trades 273)

| row | fires per 100 | asked fires | right | shrunk right (k = 25) | median fire s | target touched / target trades | share of full-stop trades fired before the stop: min 1 / 2 / 5 / 10 |
|---|---|---|---|---|---|---|---|
| live set (stored out-of-fold scores) | 15.1 | 107 | 0.553 | 0.536 (0.525-0.550) | 1994 | 2.0 / 73 | 0.0 / 0.0 / 0.0 / 0.0 % |
| stop-300 head (trees + logistic) | 14.8 (14.6-14.9) | 106 | 0.580 (0.554-0.594) | 0.558 (0.537-0.572) | 564 (552-579) | 5.2 (4.0-6.0) / 73 | 3.4 / 5.5 / 8.0 / 12.7 % |
| state-only | 9.6 | 66 | 0.227 | 0.293 (0.277-0.313) | 508 | 18.0 / 73 | 0.7 / 1.8 / 5.5 / 8.8 % |
| random-second | 15.0 (14.6-15.4) | 107 | 0.467 (0.410-0.538) | 0.467 (0.410-0.538) | 941 (704-1104) | 5.2 (3.0-6.0) / 73 | 0.7 / 1.5 / 3.2 / 5.5 % |

## What this shows and what London cannot measure

- Right share: the stop-300 head and the live set are level (cut 2026-02-19: 0.547 against 0.550; cut 2026-06-15: 0.580 against 0.553), both about 0.09-0.11 above random-second (0.45 / 0.47). So no clear gain in right share, the same reading as the early-cut page. Seed spread of the head is 0.54-0.57 and 0.55-0.59.
- Timing is where the head differs: median fire second 434 / 564 s against about 2,100 / 2,000 s for the live set, and it fires before the stop on 4.4 / 3.4 % of full-stop trades by minute 1, 9.2 / 8.0 % by minute 5 and 14.0 / 12.7 % by minute 10 (live set 0.0-0.2 %), at the same fires per 100.
- Target trades touched is the cost: the head touches 13.2 of 140 target trades (cut 02-19) and 5.2 of 73 (cut 06-15), about the same as random-second (12.8 and 5.2), against 2.0 and 2.0 for the live set (which fires late). A cut on a trade that later reaches the target is counted here, not hidden.
- State-only cannot reach the 0.156 rate (its lookup is coarse: about 9 fires per 100 at its most permissive line) and reads 0.23 right: a weak baseline, not comparable at the same rate.
- Not measurable: the 2026-06-15 cut has 684 test trades and 273 full-stop trades, so by-minute shares are over a few dozen fires; seeds change the head by only a point or two. No profit table, no live-fill timing (the cut price is the price at the fire second as in the helper).

Files: /mnt/l2/l2vast/_work_exlon/EARLY_CUT_STOP300_LONDON_EXLON_v1.csv (per seed, per row), EARLYCUTX_LO_cut3_x<cut>_seed<n>.json; script early_cut_ex.py.
