# ASIA_TAKE_LIVE_RATE_EXLON_v2 (EX-LON, 14 Dec 2026): how often the Asia take fires, grid rule vs the every-second rule (supersedes v1)
Research only. Rates: out-of-sample rolling models, my chain tables. Dollars: exact K15 by EX-GATE (pair on); take is income-only (drawdown never moves). Luck band: about +/-50k on 1,000+ takes, +/-37k on 116 to 118 MEDIUM takes, +/-15k between draws of the same recipe.

## What runs, what was tested
Every quoted grid row flags only at five table steps, 60 / 300 / 900 / 1800 / 3600 s after the fill, rows where the half is already sold, first flagged step, once per trade. The dial lines come from the quantiles of ALL post-half 5-second rows. Live v162 asked EVERY second after the half sale; v163c asks only at the grid as coded (NO catch-up: a step before the half sale is skipped, never repeated later).

## Rates (2026, 1,851 half-sold trades, 240 nights; rolling monthly-refit avg3 out of sample, original and causal file agree)
| rule | line | share of half-sold trades | takes per night | nights with >= 3 |
|---|---|---|---|---|
| grid (5 steps) | MEDIUM | 7.4 % | 0.57 | 8 to 10 |
| grid | LOW | 3.3 to 3.8 % | 0.26 to 0.29 | 0 to 1 |
| every 5 s | MEDIUM | 75.7 % | 5.85 | 208 to 211 |
| every 5 s | LOW | 63.7 % | 4.92 | 199 to 202 |
Shipped al_v5, in-sample every 5 s: MEDIUM 82.1 %, 6.33 a night. A threshold multiplier does not repair the every-second rule (x1.6 still 47 %); the multiplier equal to the grid share is x2.57 (monthly) / x2.94 (frozen). After-half monthly lock-outs: LOCK3 3.36 a night (150 nights >= 3), LOCK6 1.94 (74).

## Exact K15, 2026 / 32w / 13w / 8w (income; worst day and largest loss do not move)
Grid rule WITH the half-sale wait (takerest_after_half, 0 takes before the half sale; EX-GATE, LIVE_SETS_REPLAY_SECONDS_v1.md): original avg3 MEDIUM +32.8k / +35.9k / +11.1k / +13.0k (the family that describes the shipped al_v5); causal-refit avg3 MEDIUM +49.4k / +48.2k / +0.6k / +3.1k; causal LOW +48.7k / +49.9k / +7.2k / +6.4k.
Grid rule, monthly refit, before the wait (older rows, still the tested comparison): LOW +36.1k / +42.4k / +4.2k / +4.6k; MEDIUM +37.1k / +41.0k / -3.1k / +0.8k; frozen end-2025 fit LOW +5.1k / +9.5k / -8.8k / -2.9k, MEDIUM +9.9k / +7.3k / -5.3k / +0.6k.
Every-second rule, CORRECTED (EX-GATE AFTERHALF2 files: first crossing at or after the replay half-sale second; the first-pass row of -113.7k for the monthly MEDIUM was superseded because 15 to 24 percent of those takes fired before the engine's own half sale): monthly MEDIUM -34.4k / -58.8k / -20.8k / +2.9k; frozen MEDIUM +13.1k / -0.7k / -11.1k / -2.9k. The corrected every-second rows are inside the +/-50k noise band, centred below zero for the monthly model and about zero for the frozen one; the grid rows are +33k to +49k over 2026 with the half-sale wait. So the grid is the tested rule, the every-second rule is untested-to-negative, and the gap between them (about +60k to +100k over 2026 for the monthly model) is larger than the luck band.

## Which family describes al_v5, and the dial
al_v5 was fit on the ORIGINAL feature file (minute-edge defect on 1.5 to 3.5 percent of rows); the original model scored on causal inputs changes 1 to 2 trades of 63 to 137 and moves exact rows by < 1.5k, so the original family describes al_v5 as run live; the causal-refit family (al_v6, al_v7) is a different fit (flag sets 65 to 70 percent identical: the +60k LOW gap between families is draw variance). Dial: keep MEDIUM as the al_v5 manifest default (positive over 2026 and 32w in every original-family draw: +18.8k / +8.1k / +25.5k; LOW flips -15.0k / +19.2k / +6.6k); for a causal refit both dials are supported.

## The rule equal to the tested replay, and the no-catch-up check
Ask the take only at ages 60 / 300 / 900 / 1800 / 3600 s after the fill, only while the half is sold, first flagged step, once per trade, no catch-up. Expected out of sample about 0.57 takes a night at MEDIUM (8 to 10 of 240 nights with >= 3). The GRIDAFTERHALF files (first flagged step at or after the replay half-sale second, no catch-up; model variants monthly causal, frozen causal, monthly original, original model on causal inputs) are built for the plain take overlay: rows pending from EX-GATE; the expected difference to the takerest_after_half rows is small (the replay half sale is more than 60 s later than my base-path half second on 7.9 percent of trades).
