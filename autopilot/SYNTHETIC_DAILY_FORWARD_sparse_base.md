# DAILY_FORWARD_20261214 (EX-GATE; SYNTHETIC sparse base)

> SPARSE FORM (relay 1135Z): COMPUTABLE: fires (the fire second is a rung-true second: always logged), fires per 100 session trades against the 99% band, the broken-pack window of 100 trades, the silent-pack test, Target trades touched (exit word), the persistence run of consecutive rung-TRUE seconds (every true second is logged, so a run of 60 is exact), the number of trades per session (from trades_NQ.csv, not from the scores file). COMPUTABLE ONLY AS AN UPPER BOUND: the PAY / PROTECT_ALT right share. The path after the fire is seen at every 10th second plus true seconds, so a new best that appears and fades between samples is missed: the share reads high; a TRIP on it is still valid (the bias is upward), an OK is not a proof. COMPUTABLE ONLY ROUGHLY: net R per trade (open_R at the fire second, not one second later; the exit price from trades_NQ.csv), model versus perfect (the best sale = the live best_points of the trade, exact; the committee sale = the open result at the logged fire second). NOT COMPUTABLE: persistence of the model scores during non-true seconds (only every 10th is logged), any per-second path statistic between samples (time of the half level, the exact second of a halving), the half-sale time (not logged), per-second cond flicker, and any test of the ladder when the scores file lacks the fired / cond columns.

Log days read: 1 (20261214 .. 20261214, 1 calendar days); trades in the log: 400; orders: 70; trades log present (exit word and exit price from it). Thresholds are the pre-registered ones of FORWARD_TEST_EXPECTATIONS_EXGATE_v1.md section D (not changed after seeing the live record). Status: OK / WATCH (outside the 95% range, not yet a trip) / TRIP; n/a = not enough data yet for that test (the line says why). Research only: no live access, no dollars.
**Summary: 2 pack(s) with a TRIP: Asia r5 PAY LOW (line 0.85) (2); Asia r5 PROTECT_ALT LOW (line 0.90) (2).** WATCH: London r5 PAY LOW (line 0.70)

Session trades in the log: ASIA 200, LONDON 200

## London r5 PAY LOW (line 0.70) (session trades 200, fires 40, fires per 100 trades 20.0; expected 17.5 pooled / 14.7 last six months)
| test | status | numbers |
|---|---|---|
| right share (pay_right / PROTECT_ALT, exit counted), bound at n=40 | OK | right 40 of 40 = 1.000; 5% bound count 32 (tested share 0.880); below 0.80 alone is not a signal |
| fires per 100 trades vs the expected band | OK | 40 fires in 200 trades, inside the 99% band 17-49 |
| broken-pack line (acts on nearly every trade) | WATCH | 30 fires in the worst window of 100 trades; 1.5x line 26, trip line 35 |
| silent pack (zero fires in 2 weeks) | OK | 40 fires in 1 days |
| Target trades touched per 100 trades | OK | 0.00 Target trades touched per 100 trades (0); tested 3.02, trip line 6.04 |
| net R per trade (a third sold at the fire vs the bare path; cost $30) | OK | net -0.0065 R per session trade over 1 days (line -0.05 after 8 weeks; tested -0.004 to 0.000) |
| model versus perfect | info | committee -1.292 R vs best-possible sale -0.444 R on the 40 fired trades (capture n/a); the best-possible sale = the same lots sold at the trade's best price before the exit (hindsight; exit counted) |

## London r5 PAY MEDIUM (line 0.70): NOT LIVE in this log (no order of session LONDON carries dial MEDIUM); not tested. To test it for silence pass --live-dials "LONDON:MEDIUM".

## Asia r5 PAY LOW (line 0.85) (session trades 200, fires 10, fires per 100 trades 5.0; expected 1.9 pooled / 2.2 last six months)
| test | status | numbers |
|---|---|---|
| right share (pay_right / PROTECT_ALT, exit counted), bound at n=10 | OK | right 10 of 10 = 1.000; 5% bound count 6 (tested share 0.835); below 0.80 alone is not a signal |
| fires per 100 trades vs the expected band | TRIP | 10 fires in 200 trades, outside the 99% band 0-9 |
| broken-pack line (acts on nearly every trade) | TRIP | 10 fires in the worst window of 100 trades; line = 2x the pooled rate = 4 |
| silent pack (zero fires in 2 weeks) | OK | 10 fires in 1 days |
| Target trades touched per 100 trades | OK | 0.00 Target trades touched per 100 trades (0); tested 0.09, trip line 0.18 |
| net R per trade (a third sold at the fire vs the bare path; cost $30) | OK | net 0.0276 R per session trade over 1 days (line -0.05 after 8 weeks; tested -0.004 to 0.000) |
| model versus perfect | info | committee 5.519 R vs best-possible sale -0.111 R on the 10 fired trades (capture n/a); the best-possible sale = the same lots sold at the trade's best price before the exit (hindsight; exit counted) |

## Asia r5 PROTECT_ALT LOW (line 0.90) (session trades 200, fires 20, fires per 100 trades 10.0; expected 3.6 pooled / 3.6 last six months)
| test | status | numbers |
|---|---|---|
| right share (pay_right / PROTECT_ALT, exit counted), bound at n=20 | WATCH | right 10 of 20 = 0.500; 5% bound count 14, 10% bound count 14 (tested share 0.833); fewer than 30 fires: no TRIP yet |
| fires per 100 trades vs the expected band | TRIP | 20 fires in 200 trades, outside the 99% band 1-15 |
| broken-pack line (acts on nearly every trade) | TRIP | 20 fires in the worst window of 100 trades; line = 2x the pooled rate = 7 |
| silent pack (zero fires in 2 weeks) | OK | 20 fires in 1 days |
| Target trades touched per 100 trades | OK | 0.00 Target trades touched per 100 trades (0); tested 0.85, trip line 1.70 |
| net R per trade (a third sold at the fire vs the bare path; cost $30) | OK | net 0.0055 R per session trade over 1 days (line -0.05 after 8 weeks; tested -0.004 to 0.000) |
| model versus perfect | info | committee 1.093 R vs best-possible sale -0.222 R on the 20 fired trades (capture n/a); the best-possible sale = the same lots sold at the trade's best price before the exit (hindsight; exit counted) |
