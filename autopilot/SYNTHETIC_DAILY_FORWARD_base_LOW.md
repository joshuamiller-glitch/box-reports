# DAILY_FORWARD_20261223 (EX-GATE; SYNTHETIC base LOW (plumbing test: paths are the 20 test trades repeated; right shares are not the real ones))
Log days read: 10 (20261214 .. 20261223, 10 calendar days); trades in the log: 400; orders: 70; trades log present (exit word and exit price from it). Thresholds are the pre-registered ones of FORWARD_TEST_EXPECTATIONS_EXGATE_v1.md section D (not changed after seeing the live record). Status: OK / WATCH (outside the 95% range, not yet a trip) / TRIP; n/a = not enough data yet for that test (the line says why). Research only: no live access, no dollars.
**Summary: 1 pack(s) with a TRIP: Asia PROTECT_ALT LOW @0.90 (2).** WATCH: none

Session trades in the log: ASIA 200, LONDON 200

## London PAY LOW @0.65 (session trades 200, fires 40, fires per 100 trades 20.0; expected 21.2 pooled / 17.3 last six months)
| test | status | numbers |
|---|---|---|
| right share (pay_right / PROTECT_ALT, exit counted), bound at n=40 | OK | right 40 of 40 = 1.000; 5% bound count 28 (tested share 0.805); below 0.80 alone is not a signal |
| fires per 100 trades vs the expected band | OK | 40 fires in 200 trades, inside the 99% band 21-58 |
| broken-pack line (acts on nearly every trade) | OK | 20 fires in the worst window of 100 trades; trip line 42 |
| silent pack (zero fires in 2 weeks) | OK | 40 fires in 10 days |
| Target trades touched per 100 trades | OK | 0.00 Target trades touched per 100 trades (0); tested 3.79, trip line 7.58 |
| net R per trade (a third sold at the fire vs the bare path; cost $30) | OK | net -0.0052 R per session trade over 10 days (line -0.05 after 8 weeks; tested -0.004 to 0.000) |
| model versus perfect | info | committee -1.042 R vs best-possible sale 3.271 R on the 40 fired trades (capture -32%); the best-possible sale = the same lots sold at the trade's best price before the exit (hindsight; exit counted) |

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

## Asia PROTECT_ALT LOW @0.90 (session trades 200, fires 20, fires per 100 trades 10.0; expected 4.9 pooled / 4.4 last six months)
| test | status | numbers |
|---|---|---|
| right share (pay_right / PROTECT_ALT, exit counted), bound at n=20 | WATCH | right 10 of 20 = 0.500; 5% bound count 14, 10% bound count 15 (tested share 0.845); fewer than 30 fires: no TRIP yet |
| fires per 100 trades vs the expected band | TRIP | 20 fires in 200 trades, outside the 99% band 2-18 |
| broken-pack line (acts on nearly every trade) | TRIP | 10 fires in the worst window of 100 trades; line = 2x the pooled rate = 10 |
| silent pack (zero fires in 2 weeks) | OK | 20 fires in 10 days |
| Target trades touched per 100 trades | OK | 0.00 Target trades touched per 100 trades (0); tested 0.20, trip line 0.40 |
| net R per trade (a third sold at the fire vs the bare path; cost $30) | OK | net 0.0037 R per session trade over 10 days (line -0.05 after 8 weeks; tested -0.004 to 0.000) |
| model versus perfect | info | committee 0.747 R vs best-possible sale 14.198 R on the 20 fired trades (capture 5%); the best-possible sale = the same lots sold at the trade's best price before the exit (hindsight; exit counted) |
