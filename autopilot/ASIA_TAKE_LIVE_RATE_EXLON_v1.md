# ASIA_TAKE_LIVE_RATE_EXLON_v1 (EX-LON, 14 Dec 2026): how often the Asia take fires, grid rule vs the every-second rule
Research only. Numbers: out-of-sample rolling models unless stated; exact K15 rows by EX-GATE.

## What was tested and what is running
My flags (and every quoted exact Asia take row) look at FIVE table steps only: 60 / 300 / 900 / 1800 / 3600 s after the fill, rows where the half is already sold, first flagged step, once per trade. The dial lines come from the quantiles of ALL post-half 5-second rows. The live strategy v162 asked EVERY second after the half sale, so its take rate is far higher by construction; v163c asks only at the grid.
## Rates (2026, 1,851 half-sold trades, 240 nights; rolling monthly-refit avg3 out of sample; original and causal file agree)
| rule | line | share of half-sold trades | takes per night | nights with >= 3 |
|---|---|---|---|---|
| grid (5 steps) | MEDIUM | 7.4 % | 0.57 | 8 to 10 |
| grid | LOW | 3.3 to 3.8 % | 0.26 to 0.29 | 0 to 1 |
| every 5 s | MEDIUM | 75.7 % | 5.85 | 208 to 211 |
| every 5 s | LOW | 63.7 % | 4.92 | 199 to 202 |
Shipped al_v5 scored in-sample at every 5 s: MEDIUM 82.1 % of half-sold trades, 6.33 a night, 211 nights >= 3 (upper bound). A threshold multiplier does not repair the every-second rule (x1.6 still 47 %); the multiplier that equals the grid share is x2.57 (monthly) / x2.94 (frozen), not the shipped calibration. Lock-outs (N consecutive 5 s rows above the line), after-half monthly: LOCK3 3.36 a night (150 nights >= 3), LOCK6 1.94 (74).
## Exact K15 (EX-GATE; pair on; drawdown never moves, take is income-only)
Grid rule, monthly refit, 2026 / 32w / 13w / 8w: LOW +36.1k / +42.4k / +4.2k / +4.6k; MEDIUM +37.1k / +41.0k / -3.1k / +0.8k; frozen end-2025 fit LOW +5.1k / +9.5k / -8.8k / -2.9k, MEDIUM +9.9k / +7.3k / -5.3k / +0.6k. Every-second rule: monthly MEDIUM -113.7k (1,187 takes, mean -171 each), LOW -124.1k; frozen MEDIUM -46.0k, LOW -20.9k; LOCK3 monthly -66.9k, frozen +8.4k / +9.5k / -5.3k / -3.7k (742 takes, no evidence); multiplier files -27.3k to about zero; 15 to 24 percent of the every-second takes fired before the engine's own half sale (a half-second timing artefact of my table, handled by the AFTERHALF2 files).
## Which family describes the shipped al_v5, and the dial
al_v5 was fit on the ORIGINAL feature file (minute-edge defect on 1.5 to 3.5 percent of rows); original model scored on causal inputs: 1 to 2 trades change out of 63 to 137 and exact rows move by < 1.5k, so the original family describes al_v5 live; the causal-refit family (al_v6, al_v7) is a different fit. The LOW gap original vs causal refit (-12.7k vs +48.7k in the relay's table) is draw variance (flag sets 65-70 percent identical). Dial: MEDIUM (116 to 118 takes: +/-37k luck band) was positive over 2026 and 32w in every draw (+18.8k / +8.1k / +25.5k over 2026); LOW (61 takes, +/-27k) flips with the draw; between-draw spread of the same recipe about +/-15k. Keep MEDIUM as manifest default for al_v5; for a causal refit both dials are supported.
## The rule that equals the tested replay
Ask the take ONLY at ages 60 / 300 / 900 / 1800 / 3600 s after the fill (seconds since fill, exact second of the step), only while the half is sold, take the first flagged step, once per trade. Expected out of sample: about 0.57 takes a night at MEDIUM (0.26 at LOW), more than 3 in a night on 8 to 10 of 240 nights. (If the relay prefers a per-second rule, the only exact-tested version is none; the lock-out files are replayed and negative except frozen LOCK3, which is no evidence.)
