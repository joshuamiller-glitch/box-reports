# ASIA_LONDON_THREE_YEAR_REFIT_EXLON_v1 (EX-LON, 13 Dec 2026)
Research only. Question (Josh): "trained on years, not just 12 months?"

## What the shipped sets were trained on
Every Asia / London in-trade set in al_v3 / al_v5 except ASIA_take = 2025-12-01..2026-12-07 (about 12 months, HL6; 885 to 17,200 rows). ASIA_take (al_v4 / al_v5) = 2023-04-03..2026-12-07 (2,720 rows, 1,744 trades). start_half sets = the 13 months of v7 labels. Three-year step tables exist for all (EX-GATE v3H / v3: Asia 152,940 rows, London 69,385 rows, entries 2023-04-03..2026-12-09), so the 12-month span was my build choice, not a data limit.

## What was refit and how it was judged
Kind: the shipped vote (ET + LightGBM + ridge, 2 of 3), 30 in-trade inputs, K10 exact step targets (stops per lot). Yardstick: CHAIN exact K10 step sums (one act per trade at the earliest flagged step), rolling 2026 unseen months (each month fit only on earlier months), LOW (top 5 percent) and MEDIUM (top 10 percent) dials, seed 0, setting NOT picked on anything: all 7 configs listed. Cells per action: 7 configs x 2 dials = 14. Configs: OLD = the shipped 12-month span (2025-12 start, HL6; covers 5 to 11 test months only because early test months have too little training); 3Y HL6 / HL12 / HL24 / equal weights; 3Y with a 12-month and a 24-month rolling window. Code: code/ex_lon_cut/wb/vote_roll.py (vote_roll2.py adds seeds and flag files).

## Result, Asia pre-half and tighten_post (chain K10 rolling 2026, LOW / MEDIUM)
| action | OLD 12-month | 3Y HL6 | 3Y HL12 | 3Y HL24 | 3Y equal | 3Y 12m window | 3Y 24m window |
|---|---|---|---|---|---|---|---|
| cut_half | -3.8k / -29.5k | +19.5k / +0.5k | +16.6k / -4.5k | -16.1k / +0.7k | -17.1k / -4.7k | -13.2k / -38.7k | -21.6k / -9.3k |
| tighten_pre_025 | -41.2k / -104.6k | -49.6k / -46.2k | -118.7k / -136.0k | -89.8k / -139.5k | -88.2k / -112.2k | -91.8k / -107.1k | -55.5k / -59.8k |
| tighten_pre (-0.5R) | -12.6k / -79.9k | -52.4k / -91.4k | -17.0k / -75.3k | -63.0k / -51.5k | -50.8k / -116.6k | -41.3k / -112.4k | -75.7k / -75.2k |
| tighten_post | +1.3k / -1.3k (5 months) | -0.5k / 0 | +2.4k / -6.7k | -5.2k / -8.3k | -9.1k / -8.2k | +0.04k / -1.8k | -4.4k / -6.0k |
Reading: three years help Asia cut_half at HL6 / HL12 (LOW -3.8k to +19.5k) but nothing else; HL6 is best on average, equal weights and long windows are worse (recent data matters). Seeds on the one cell above +10k (cut_half 3Y HL6, seeds 0 / 1 / 2): LOW +19.5k / +11.9k / -15.4k, MEDIUM +0.5k / -2.8k / -23.0k: a seed spread, NOT a candidate (3 seeds rule). New v4 action stop -0.75R (tighten_pre_m75, Asia): 3Y HL12 -25.5k / -10.6k, 3Y HL6 -26.7k / -21.4k: no read. The cut_half flag files (seed 0 / 1 / 2) exist for EX-GATE but I do not request the replay: the seed spread already fails the rule, and earlier exact cut_half replays were negative.

## Take and tighten_post, Asia and London, deep GBM (not the vote), rolling 2026 chain K10 LOW / MEDIUM
Asia take 3-year deep GBM seed 0 +11.5k / +4.6k; 3-seed averages avg3 +0.7k / -5.0k, avg3b +11.1k / -19.1k, avg5 +7.4k / -6.5k (chain). EXACT K15 (EX-GATE, three-year, pair on, MEDIUM, 2026 / 32w / 13w / 8w): avg3 +18.8k / +29.8k / +9.4k / +12.6k; avg3b +8.1k / +20.1k / -2.1k / +3.1k; avg5 +25.5k / +34.3k / +7.5k / +8.8k; worst day and largest loss unchanged. These are the shipped al_v5 ASIA_take rows (3-year fit); chain was not a sign predictor for take. On the CAUSAL feature file (cross-market minute-edge fix): chain avg3 +17.4k / +14.9k, avg5 +4.1k / +18.6k; exact replay requested from EX-GATE (result pending). London take (3-year, deep GBM): seed 0 +3.8k / +15.9k, avg3 +11.1k / +5.8k, avg3b +9.2k / +8.2k, per-book +8.7k / +10.3k; London tighten_post: per-book +(-1.3k) / +10.8k, others near zero: chain only, single draws, no exact row, not candidates.

## Not done yet
London pre-half span x weight grid (cut_half, tighten_pre, tighten_pre_025) and the start_half span test; the three-year refit of every shipped Asia / London in-trade set into a bundle is NOT built: only ASIA_take is on the 3-year span (al_v5). Reason: on the evidence above, three years improve only ASIA_take-type post-half sets and Asia cut_half (still seed-unstable), so no new bundle is offered. Exact replays of any further 3-year refit go through EX-GATE before they count.
