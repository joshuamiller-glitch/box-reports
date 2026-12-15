# LADDER_INTERVAL_DANGER_COUNT_EXGATE_v1 (EX-GATE, order 0245Z; counts and shares only, no R, no dollars)
Source: V2_TRADE_OUTCOMES_<SESSION>_v1 (bare trades, roll days out). 'Stop second' = wall seconds from the fill to the original-stop exit (exit_class 1 = full stop). A decision at interval I first looks at second I, so a trade whose stop second is below I is over before the first look; below 2 x I it is over before the second look. STRAIGHT TO STOP = full stop with the best open result of the trade below +0.2 R: 'at any time' (any stop second) and 'in the first 300 s' (the A3 definition, stop second <= 300). Shares are within the group on each row.

## NY PM (2678 trades, 718 full stop-outs = 26.8% of trades)
| group | trades | stop second < 30 s | < 45 s | < 60 s | < 2 x 30 = 60 s | < 2 x 45 = 90 s | < 2 x 60 = 120 s |
|---|---|---|---|---|---|---|---|
| ALL full stop-outs | 718 | 9 (1.3%) | 15 (2.1%) | 24 (3.3%) | 24 (3.3%) | 39 (5.4%) | 57 (7.9%) |
| straight to stop, at any time (never +0.2 R) | 299 | 9 (3.0%) | 13 (4.3%) | 19 (6.4%) | 19 (6.4%) | 31 (10.4%) | 42 (14.0%) |
| straight to stop, in the first 300 s (A3) | 102 | 9 (8.8%) | 13 (12.7%) | 19 (18.6%) | 19 (18.6%) | 31 (30.4%) | 42 (41.2%) |

## Asia (7094 trades, 1779 full stop-outs = 25.1% of trades)
| group | trades | stop second < 30 s | < 45 s | < 60 s | < 2 x 30 = 60 s | < 2 x 45 = 90 s | < 2 x 60 = 120 s |
|---|---|---|---|---|---|---|---|
| ALL full stop-outs | 1779 | 39 (2.2%) | 54 (3.0%) | 65 (3.7%) | 65 (3.7%) | 90 (5.1%) | 117 (6.6%) |
| straight to stop, at any time (never +0.2 R) | 680 | 33 (4.9%) | 45 (6.6%) | 53 (7.8%) | 53 (7.8%) | 72 (10.6%) | 96 (14.1%) |
| straight to stop, in the first 300 s (A3) | 209 | 33 (15.8%) | 45 (21.5%) | 53 (25.4%) | 53 (25.4%) | 72 (34.4%) | 96 (45.9%) |

## NY AM (4393 trades, 1244 full stop-outs = 28.3% of trades)
| group | trades | stop second < 30 s | < 45 s | < 60 s | < 2 x 30 = 60 s | < 2 x 45 = 90 s | < 2 x 60 = 120 s |
|---|---|---|---|---|---|---|---|
| ALL full stop-outs | 1244 | 9 (0.7%) | 22 (1.8%) | 31 (2.5%) | 31 (2.5%) | 52 (4.2%) | 77 (6.2%) |
| straight to stop, at any time (never +0.2 R) | 534 | 7 (1.3%) | 19 (3.6%) | 27 (5.1%) | 27 (5.1%) | 42 (7.9%) | 61 (11.4%) |
| straight to stop, in the first 300 s (A3) | 191 | 7 (3.7%) | 19 (9.9%) | 27 (14.1%) | 27 (14.1%) | 42 (22.0%) | 61 (31.9%) |

## London (2852 trades, 234 full stop-outs = 8.2% of trades)
| group | trades | stop second < 30 s | < 45 s | < 60 s | < 2 x 30 = 60 s | < 2 x 45 = 90 s | < 2 x 60 = 120 s |
|---|---|---|---|---|---|---|---|
| ALL full stop-outs | 234 | 0 (0.0%) | 0 (0.0%) | 1 (0.4%) | 1 (0.4%) | 2 (0.9%) | 5 (2.1%) |
| straight to stop, at any time (never +0.2 R) | 135 | 0 (0.0%) | 0 (0.0%) | 1 (0.7%) | 1 (0.7%) | 2 (1.5%) | 3 (2.2%) |
| straight to stop, in the first 300 s (A3) | 12 | 0 (0.0%) | 0 (0.0%) | 1 (8.3%) | 1 (8.3%) | 2 (16.7%) | 3 (25.0%) |