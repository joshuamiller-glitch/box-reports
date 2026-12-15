# DAILY_FORWARD_20261223 (EX-GATE; SYNTHETIC base MEDIUM)
Log days read: 10 (20261214 .. 20261223, 10 calendar days); trades in the log: 200; orders: 40; trades log present (exit word and exit price from it). Thresholds are the pre-registered ones of FORWARD_TEST_EXPECTATIONS_EXGATE_v1.md section D (not changed after seeing the live record). Status: OK / WATCH (outside the 95% range, not yet a trip) / TRIP; n/a = not enough data yet for that test (the line says why). Research only: no live access, no dollars.
**Summary: no TRIP.** WATCH: none

Session trades in the log: LONDON 200

## London PAY LOW @0.65: NOT LIVE in this log (no order of session LONDON carries dial LOW); not tested. To test it for silence pass --live-dials "LONDON:LOW".

## London PAY MEDIUM @0.70 (session trades 200, fires 40, fires per 100 trades 20.0; expected 17.3 pooled / 14.4 last six months)
| test | status | numbers |
|---|---|---|
| right share (pay_right / PROTECT_ALT, exit counted), bound at n=40 | OK | right 40 of 40 = 1.000; 5% bound count 31 (tested share 0.870); below 0.80 alone is not a signal |
| fires per 100 trades vs the expected band | OK | 40 fires in 200 trades, inside the 99% band 17-49 |
| broken-pack line (acts on nearly every trade) | OK | 20 fires in the worst window of 100 trades; trip line 35 |
| silent pack (zero fires in 2 weeks) | OK | 40 fires in 10 days |
| Target trades touched per 100 trades | OK | 0.00 Target trades touched per 100 trades (0); tested 3.02, trip line 6.04 |
| net R per trade (a third sold at the fire vs the bare path; cost $30) | OK | net -0.0059 R per session trade over 10 days (line -0.05 after 8 weeks; tested -0.004 to 0.000) |
| model versus perfect | info | committee -1.181 R vs best-possible sale 3.271 R on the 40 fired trades (capture -36%); the best-possible sale = the same lots sold at the trade's best price before the exit (hindsight; exit counted) |

## Asia PAY LOW @0.75: NOT LIVE in this log (no order of session ASIA carries dial LOW); not tested. To test it for silence pass --live-dials "ASIA:LOW".

## Asia PROTECT_ALT LOW @0.90: NOT LIVE in this log (no order of session ASIA carries dial LOW); not tested. To test it for silence pass --live-dials "ASIA:LOW".
