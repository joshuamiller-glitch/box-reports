## Re-score with measured slippage at own sizes (slipmodel = EX-SLIP table; cost = $5/tick x lots x (entry walk + stop gap on stops | market-exit walk), Target exits 0; linear extrapolation above 16 lots; exact engine sets; 37 months; in-sample)

| row | engine income | engine DD | slipped income | slipped DD | slipped worst week | slipped worst day | slip cost | peak lots per trade (max) | weekly mean / median / winning (slipped) | last 26 / 13 weeks mean (slipped) |
|---|---|---|---|---|---|---|---|---|---|---|
| as-built lots (London v4-F1, NY AM J1G, no cap) | +3976k | 80.8k | +3248k (+0.0% vs as-built slipped) | 96.7k | -74.2k | -44.6k | 728k | 7 | +20.1k / +17.3k / 74% | +30.1k / +21.8k |
| d1 (x1 risk-parity + day caps; NY PM true dcap) | +3804k | 45.1k | +3223k (-0.8% vs as-built slipped) | 55.8k | -33.0k | -28.0k | 581k | 8 | +19.9k / +20.4k / 80% | +27.6k / +24.4k |
| d2 (x1, no day cap) | +3854k | 59.7k | +3214k (-1.1% vs as-built slipped) | 64.2k | -51.4k | -36.0k | 641k | 8 | +19.8k / +19.0k / 79% | +29.6k / +23.9k |
| e1 (capped lots + caps) | +3509k | 49.9k | +2993k (-7.9% vs as-built slipped) | 61.7k | -38.6k | -26.7k | 516k | 7 | +18.5k / +17.3k / 80% | +25.5k / +21.9k |
| risk-parity x1.5 all sessions (day caps) | +5753k | 75.2k | +4716k (+45.2% vs as-built slipped) | 93.9k | -55.2k | -40.7k | 1037k | 12 | +29.1k / +28.5k / 79% | +41.2k / +36.3k |
| risk-parity x1.65 all sessions (day caps) | +6473k | 83.8k | +5251k (+61.6% vs as-built slipped) | 110.8k | -67.5k | -50.0k | 1223k | 13 | +32.4k / +30.4k / 78% | +45.3k / +38.0k |
| risk-parity x2 all sessions (day caps) | +7063k | 93.8k | +5636k (+73.5% vs as-built slipped) | 123.8k | -73.7k | -53.7k | 1427k | 16 | +34.8k / +32.5k / 77% | +46.7k / +38.4k |

## Per-session scale search at EQUAL SLIPPED DRAWDOWN (as-built slipped DD 96.7k; scale options ['AB', 'x1', 'x1.5', 'x1.65', 'x2']; 625 combos)
| rank | scale per session (ASIA / LONDON / NY AM / NY PM) | slipped income | slipped DD | slipped worst week | slipped worst day |
|---|---|---|---|---|---|
| 1 | x1.5 / x1.65 / x2 / x1.5 | +5236k (+61.2%) | 96.6k | -60.9k | -46.2k |
| 2 | AB / x1.65 / x2 / x2 | +5189k (+59.7%) | 89.5k | -52.6k | -47.3k |
| 3 | AB / x2 / x2 / x2 | +5177k (+59.4%) | 91.2k | -51.9k | -47.3k |
| 4 | AB / x1.5 / x2 / x2 | +5171k (+59.2%) | 90.0k | -51.8k | -45.6k |
| 5 | x1 / x1.65 / x2 / x2 | +5149k (+58.5%) | 86.3k | -50.5k | -46.1k |
| 6 | x1 / x2 / x2 / x2 | +5137k (+58.2%) | 87.9k | -49.8k | -46.4k |
| 7 | x1 / x1.5 / x2 / x2 | +5131k (+58.0%) | 86.7k | -49.7k | -46.2k |
| 8 | AB / x1.65 / x2 / x1.65 | +5095k (+56.9%) | 84.2k | -57.4k | -45.8k |
| 9 | x1.5 / x1.65 / x2 / AB | +5085k (+56.5%) | 89.0k | -56.6k | -46.2k |
| 10 | AB / x2 / x2 / x1.65 | +5084k (+56.5%) | 85.8k | -65.5k | -45.8k |

HELD-OUT (10 splits; scales chosen on 3 periods = max slipped income with slipped DD <= as-built on those periods; read on the other 2): income +558k per window (+49.5%), DD +17.8%, worst week +4.5k; DD <= as-built in 4 of 10, worst week better in 4 of 10. Chosen: x1.5/x1.65/x2/x1.5 | x1.5/x1.65/x2/x1.5 | x1.5/x1.65/x2/x1.5 | x1/x1/x1.65/AB | x1/x1/x1.65/x1.5 | x1/AB/x1.5/AB | x1.5/x1.65/x2/x1.5 | x1.5/x1.65/x2/x1.5 | AB/x2/x2/x2 | AB/x2/x1.5/AB
WALK-FORWARD (scales re-chosen on prior data, 14-day windows 2024-04..2026-10): better share 39% of 67 windows (bar 58%)

## d1 vs d2 on SLIPPED series (vs the as-built slipped row): walk-forward d1 70%, d2 76%; test-period DD / DD<=as-built / worst week better: d1 -27.5% / 10 / 10, d2 -24.2% / 9 / 10

## FIXED rows vs the as-built SLIPPED row: test-period read (10 splits) and walk-forward
| row | slipped income | slipped DD | test-period DD vs as-built | DD <= as-built (of 10) | worst week better (of 10) | walk-forward (bar 58%) |
|---|---|---|---|---|---|---|
| d1 x1 | +3223k (-0.8%) | 55.8k | -27.5% | 10 | 10 | 70% |
| d2 x1 (no cap) | +3214k (-1.1%) | 64.2k | -24.2% | 9 | 10 | 76% |
| e1 capped | +2993k (-7.9%) | 61.7k | -26.9% | 10 | 10 | 84% |
| x1.5 | +4716k (+45.2%) | 93.9k | +15.3% | 4 | 6 | 37% |
| x1.65 | +5251k (+61.6%) | 110.8k | +38.4% | 0 | 4 | 31% |
| x2 | +5636k (+73.5%) | 123.8k | +53.1% | 0 | 4 | 27% |
