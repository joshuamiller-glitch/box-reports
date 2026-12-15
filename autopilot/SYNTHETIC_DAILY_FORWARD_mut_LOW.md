# DAILY_FORWARD_20261223 (EX-GATE; SYNTHETIC MUTATED (must TRIP))
Log days read: 10 (20261214 .. 20261223, 10 calendar days); trades in the log: 400; orders: 161; trades log present (exit word and exit price from it). Thresholds are the pre-registered ones of FORWARD_TEST_EXPECTATIONS_EXGATE_v1.md section D (not changed after seeing the live record). Status: OK / WATCH (outside the 95% range, not yet a trip) / TRIP; n/a = not enough data yet for that test (the line says why). Research only: no live access, no dollars.
**Summary: 2 pack(s) with a TRIP: London PAY LOW @0.65 (3); Asia PROTECT_ALT LOW @0.90 (1).** WATCH: none

Session trades in the log: ASIA 200, LONDON 200

## London PAY LOW @0.65 (session trades 200, fires 151, fires per 100 trades 75.5; expected 21.2 pooled / 17.3 last six months)
| test | status | numbers |
|---|---|---|
| right share (pay_right / PROTECT_ALT, exit counted), bound at n=151 | TRIP | right 51 of 151 = 0.338 is below the 5% bound count 113 of Binomial(151, 0.805) |
| fires per 100 trades vs the expected band | TRIP | 151 fires in 200 trades, outside the 99% band 21-58 |
| broken-pack line (acts on nearly every trade) | TRIP | 79 fires in the worst window of 100 trades; line = 2x the pooled rate = 42 |
| silent pack (zero fires in 2 weeks) | OK | 151 fires in 10 days |
| Target trades touched per 100 trades | OK | 0.00 Target trades touched per 100 trades (0); tested 3.79, trip line 7.58 |
| net R per trade (a third sold at the fire vs the bare path; cost $30) | WATCH | net -0.0561 R per session trade, below -0.05; only 10 days (the trip needs 8 weeks) |
| model versus perfect | info | committee -11.219 R vs best-possible sale 9.072 R on the 151 fired trades (capture -124%); the best-possible sale = the same lots sold at the trade's best price before the exit (hindsight; exit counted) |

## London PAY MEDIUM @0.70: NOT LIVE in this log (no order of session LONDON carries dial MEDIUM); not tested. To test it for silence pass --live-dials "LONDON:MEDIUM".

## Asia PAY LOW @0.75 (session trades 200, fires 10, fires per 100 trades 5.0; expected 10.2 pooled / 6.4 last six months)
| test | status | numbers |
|---|---|---|
| right share (pay_right / PROTECT_ALT, exit counted), bound at n=10 | OK | right 10 of 10 = 1.000; 5% bound count 6 (tested share 0.803); below 0.80 alone is not a signal |
| fires per 100 trades vs the expected band | OK | 10 fires in 200 trades, inside the 99% band 5-32 |
| broken-pack line (acts on nearly every trade) | OK | 5 fires in the worst window of 100 trades; trip line 20 |
| silent pack (zero fires in 2 weeks) | OK | 10 fires in 10 days |
| Target trades touched per 100 trades | OK | 0.00 Target trades touched per 100 trades (0); tested 0.37, trip line 0.74 |
| net R per trade (a third sold at the fire vs the bare path; cost $30) | OK | net 0.0101 R per session trade over 10 days (line -0.05 after 8 weeks; tested -0.004 to 0.000) |
| model versus perfect | info | committee 2.014 R vs best-possible sale 9.583 R on the 10 fired trades (capture 21%); the best-possible sale = the same lots sold at the trade's best price before the exit (hindsight; exit counted) |

## Asia PROTECT_ALT LOW @0.90 (session trades 200, fires 0, fires per 100 trades 0.0; expected 4.9 pooled / 4.4 last six months)
| test | status | numbers |
|---|---|---|
| right share (pay_right / PROTECT_ALT, exit counted), bound at n=0 | n/a | 0 fires so far (need 10 for WATCH, 30 for a TRIP); right 0 of 0 |
| fires per 100 trades vs the expected band | TRIP | 0 fires in 200 trades, outside the 99% band 2-18 |
| broken-pack line (acts on nearly every trade) | OK | 0 fires in the worst window of 100 trades; trip line 10 |
| silent pack (zero fires in 2 weeks) | WATCH | zero fires in 10 days; expected about 6.8 per week |
| Target trades touched per 100 trades | OK | 0.00 Target trades touched per 100 trades (0); tested 0.20, trip line 0.40 |
| net R per trade (a third sold at the fire vs the bare path; cost $30) | n/a | no fires with a computable effect (needs lots_before / lots_after and the logged path) |
| model versus perfect | n/a | no fired trades with a computable effect |
