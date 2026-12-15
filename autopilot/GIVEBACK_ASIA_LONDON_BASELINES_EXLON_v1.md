# GIVEBACK_ASIA_LONDON_BASELINES_EXLON_v1 (EX-LON; lead order 18:25Z: the give-back decision table; research only; right = EX-GATE giveback_right; no profit table)
## Short answer
Asia and London GIVE-BACK: **no skill beyond state; no pack.** At the same act rate the members do not beat a state-only table (book + side + time in trade + open result against the half-sale level) or a fire at the first second of the segment / a random second on the unseen months (walk-forward splits below, shrunk k = 25 toward the first-second row): see the tables. The V1-layout bundles (bundle_every_second_{AS,LO}_giveback_a_gb2) are built and layout-clean but are NOT handed to W-OPS for the mirror.

Row set: every second of a green trade segment from the floor second (best open result >= 0.4 x the book half-sale level) to the second before the open result reaches the half-sale level (the half-target PROXY; the engine half-sale second is not in my replay). Label: the trade ends below its open result now; RIGHT = EX-GATE giveback_right (the entry stop is hit and the trade ends below entry). Splits: s1 = train before 2026-06-15, test from 2026-07-01; s2 = train before 2026-10-20, test from 2026-11-01 (half-life 60 days / last six months from 2026-04-20); one first fire per trade at the act rate (first fire per trade 0.307 Asia / 0.25 London = the V1 target, K = 5), shrunk right = (right x fires + p0 x 25) / (fires + 25), p0 = the first-second row's right on the same split and rate. The live NY give-back sets on their own label (EX-NYPM, autopilot V1_LIVE_SETS_READOUT_NY_EXNYPM_v2.md; random-second base in brackets): NY PM 0.680 pooled (0.524), last six months 0.723 (0.500); NY AM 0.698 (0.467), last six months 0.828 (0.458): the NY sets beat their random-second base by +16 to +37 points; the Asia / London members beat nothing.

## ASIA, split 1, act rate 0.307 / 0.25 (V1 target)
| family | weighting | fires (per 100) | right | shrunk right | median fire second |
|---|---|---|---|---|---|
| first | fixed | 332 (29.7) | 0.449 | 0.449 | 170.5 |
| first | halflife | 332 (29.7) | 0.449 | 0.449 | 170.5 |
| first | last6m | 332 (29.7) | 0.449 | 0.449 | 170.5 |
| rand | fixed | 329 (29.4) | 0.444 | 0.444 | 497.0 |
| rand | halflife | 329 (29.4) | 0.444 | 0.444 | 497.0 |
| rand | last6m | 329 (29.4) | 0.444 | 0.444 | 497.0 |
| state | fixed | 335 (30.0) | 0.466 | 0.464 | 437.0 |
| state | halflife | 345 (30.9) | 0.533 | 0.528 | 345.0 |
| state | last6m | 336 (30.1) | 0.515 | 0.510 | 319.0 |
| logit | fixed | 337 (30.1) | 0.475 | 0.473 | 244.0 |
| logit | halflife | 337 (30.1) | 0.436 | 0.437 | 332.0 |
| logit | last6m | 337 (30.1) | 0.445 | 0.445 | 423.0 |
| et | fixed | 338 (30.2) | 0.450 | 0.450 | 480.0 |
| et | halflife | 341 (30.5) | 0.490 | 0.487 | 484.0 |
| et | last6m | 342 (30.6) | 0.471 | 0.469 | 452.5 |

## ASIA, split 1, act rate 0.15 / 0.125 (V1 LOW dial)
| family | weighting | fires (per 100) | right | shrunk right | median fire second |
|---|---|---|---|---|---|
| first | fixed | 148 (13.2) | 0.466 | 0.466 | 143.0 |
| first | halflife | 148 (13.2) | 0.466 | 0.466 | 143.0 |
| first | last6m | 148 (13.2) | 0.466 | 0.466 | 143.0 |
| rand | fixed | 151 (13.5) | 0.351 | 0.367 | 522.0 |
| rand | halflife | 151 (13.5) | 0.351 | 0.367 | 522.0 |
| rand | last6m | 151 (13.5) | 0.351 | 0.367 | 522.0 |
| state | fixed | 164 (14.7) | 0.463 | 0.464 | 500.5 |
| state | halflife | 167 (14.9) | 0.497 | 0.493 | 304.0 |
| state | last6m | 172 (15.4) | 0.506 | 0.501 | 287.5 |
| logit | fixed | 164 (14.7) | 0.482 | 0.480 | 452.0 |
| logit | halflife | 162 (14.5) | 0.395 | 0.405 | 488.5 |
| logit | last6m | 163 (14.6) | 0.368 | 0.381 | 543.0 |
| spline | fixed | 160 (14.3) | 0.469 | 0.468 | 554.5 |
| spline | halflife | 163 (14.6) | 0.423 | 0.429 | 441.0 |
| spline | last6m | 161 (14.4) | 0.398 | 0.407 | 692.0 |
| et | fixed | 165 (14.8) | 0.455 | 0.456 | 608.0 |
| et | halflife | 166 (14.8) | 0.488 | 0.485 | 633.5 |
| et | last6m | 167 (14.9) | 0.461 | 0.462 | 639.0 |
| rf | fixed | 165 (14.8) | 0.442 | 0.446 | 757.0 |
| rf | halflife | 165 (14.8) | 0.485 | 0.482 | 875.0 |
| rf | last6m | 168 (15.0) | 0.429 | 0.433 | 964.0 |
| mlp | fixed | 167 (14.9) | 0.437 | 0.441 | 887.0 |
| mlp | halflife | 166 (14.8) | 0.440 | 0.443 | 985.5 |
| mlp | last6m | 165 (14.8) | 0.394 | 0.403 | 1003.0 |
| lgbm | fixed | 165 (14.8) | 0.370 | 0.382 | 803.0 |
| lgbm | halflife | 165 (14.8) | 0.430 | 0.435 | 917.0 |
| lgbm | last6m | 166 (14.8) | 0.428 | 0.433 | 908.5 |

## ASIA, split 2, act rate 0.307 / 0.25 (V1 target)
| family | weighting | fires (per 100) | right | shrunk right | median fire second |
|---|---|---|---|---|---|
| first | fixed | 84 (34.3) | 0.405 | 0.405 | 116.5 |
| first | halflife | 84 (34.3) | 0.405 | 0.405 | 116.5 |
| first | last6m | 84 (34.3) | 0.405 | 0.405 | 116.5 |
| rand | fixed | 74 (30.2) | 0.405 | 0.405 | 225.0 |
| rand | halflife | 74 (30.2) | 0.405 | 0.405 | 225.0 |
| rand | last6m | 74 (30.2) | 0.405 | 0.405 | 225.0 |
| state | fixed | 75 (30.6) | 0.467 | 0.451 | 304.0 |
| state | halflife | 67 (27.3) | 0.448 | 0.436 | 172.0 |
| state | last6m | 78 (31.8) | 0.436 | 0.428 | 168.0 |
| logit | fixed | 71 (29.0) | 0.380 | 0.387 | 171.0 |
| logit | halflife | 76 (31.0) | 0.461 | 0.447 | 250.5 |
| logit | last6m | 74 (30.2) | 0.473 | 0.456 | 254.0 |
| et | fixed | 75 (30.6) | 0.480 | 0.461 | 214.0 |
| et | halflife | 75 (30.6) | 0.427 | 0.421 | 138.0 |
| et | last6m | 76 (31.0) | 0.395 | 0.397 | 172.5 |

## ASIA, split 2, act rate 0.15 / 0.125 (V1 LOW dial)
| family | weighting | fires (per 100) | right | shrunk right | median fire second |
|---|---|---|---|---|---|
| first | fixed | 35 (14.3) | 0.371 | 0.371 | 75.0 |
| first | halflife | 35 (14.3) | 0.371 | 0.371 | 75.0 |
| first | last6m | 35 (14.3) | 0.371 | 0.371 | 75.0 |
| rand | fixed | 37 (15.1) | 0.324 | 0.343 | 184.0 |
| rand | halflife | 37 (15.1) | 0.324 | 0.343 | 184.0 |
| rand | last6m | 37 (15.1) | 0.324 | 0.343 | 184.0 |
| state | fixed | 37 (15.1) | 0.486 | 0.440 | 172.0 |
| state | halflife | 37 (15.1) | 0.459 | 0.424 | 213.0 |
| state | last6m | 37 (15.1) | 0.541 | 0.472 | 138.0 |
| logit | fixed | 37 (15.1) | 0.459 | 0.424 | 228.0 |
| logit | halflife | 35 (14.3) | 0.543 | 0.471 | 304.0 |
| logit | last6m | 36 (14.7) | 0.444 | 0.415 | 313.0 |
| spline | fixed | 35 (14.3) | 0.371 | 0.371 | 190.0 |
| spline | halflife | 35 (14.3) | 0.486 | 0.438 | 139.0 |
| spline | last6m | 37 (15.1) | 0.432 | 0.408 | 135.0 |
| et | fixed | 37 (15.1) | 0.486 | 0.440 | 296.0 |
| et | halflife | 36 (14.7) | 0.472 | 0.431 | 142.5 |
| et | last6m | 37 (15.1) | 0.486 | 0.440 | 121.0 |
| rf | fixed | 36 (14.7) | 0.389 | 0.382 | 405.5 |
| rf | halflife | 35 (14.3) | 0.429 | 0.405 | 206.0 |
| rf | last6m | 36 (14.7) | 0.306 | 0.333 | 268.5 |
| mlp | fixed | 36 (14.7) | 0.361 | 0.365 | 355.5 |
| mlp | halflife | 36 (14.7) | 0.306 | 0.333 | 276.0 |
| mlp | last6m | 37 (15.1) | 0.432 | 0.408 | 348.0 |
| lgbm | fixed | 36 (14.7) | 0.417 | 0.398 | 408.0 |
| lgbm | halflife | 36 (14.7) | 0.389 | 0.382 | 183.5 |
| lgbm | last6m | 37 (15.1) | 0.351 | 0.359 | 250.0 |

## LONDON, split 1, act rate 0.307 / 0.25 (V1 target)
| family | weighting | fires (per 100) | right | shrunk right | median fire second |
|---|---|---|---|---|---|
| first | fixed | 122 (24.6) | 0.361 | 0.361 | 119.0 |
| first | halflife | 122 (24.6) | 0.361 | 0.361 | 119.0 |
| first | last6m | 122 (24.6) | 0.361 | 0.361 | 119.0 |
| rand | fixed | 116 (23.4) | 0.267 | 0.284 | 359.0 |
| rand | halflife | 116 (23.4) | 0.267 | 0.284 | 359.0 |
| rand | last6m | 116 (23.4) | 0.267 | 0.284 | 359.0 |
| state | fixed | 123 (24.8) | 0.382 | 0.378 | 911.0 |
| state | halflife | 121 (24.4) | 0.372 | 0.370 | 636.0 |
| state | last6m | 127 (25.6) | 0.339 | 0.342 | 908.0 |
| logit | fixed | 123 (24.8) | 0.358 | 0.358 | 232.0 |
| logit | halflife | 124 (25.0) | 0.347 | 0.349 | 250.0 |
| logit | last6m | 124 (25.0) | 0.371 | 0.369 | 381.0 |
| et | fixed | 124 (25.0) | 0.371 | 0.369 | 532.5 |
| et | halflife | 123 (24.8) | 0.398 | 0.392 | 489.0 |
| et | last6m | 124 (25.0) | 0.395 | 0.389 | 375.5 |
| lgbm | fixed | 122 (24.6) | 0.385 | 0.381 | 615.0 |
| lgbm | halflife | 123 (24.8) | 0.358 | 0.358 | 563.0 |
| lgbm | last6m | 123 (24.8) | 0.350 | 0.351 | 332.0 |

## LONDON, split 1, act rate 0.15 / 0.125 (V1 LOW dial)
| family | weighting | fires (per 100) | right | shrunk right | median fire second |
|---|---|---|---|---|---|
| first | fixed | 71 (14.3) | 0.352 | 0.352 | 120.0 |
| first | halflife | 71 (14.3) | 0.352 | 0.352 | 120.0 |
| first | last6m | 71 (14.3) | 0.352 | 0.352 | 120.0 |
| rand | fixed | 68 (13.7) | 0.279 | 0.299 | 346.5 |
| rand | halflife | 68 (13.7) | 0.279 | 0.299 | 346.5 |
| rand | last6m | 68 (13.7) | 0.279 | 0.299 | 346.5 |
| state | fixed | 66 (13.3) | 0.455 | 0.426 | 1088.5 |
| state | halflife | 62 (12.5) | 0.435 | 0.412 | 1085.5 |
| state | last6m | 65 (13.1) | 0.354 | 0.353 | 1690.0 |
| logit | fixed | 72 (14.5) | 0.444 | 0.421 | 407.5 |
| logit | halflife | 74 (14.9) | 0.378 | 0.372 | 398.0 |
| logit | last6m | 74 (14.9) | 0.446 | 0.422 | 438.5 |
| spline | fixed | 75 (15.1) | 0.413 | 0.398 | 409.0 |
| spline | halflife | 72 (14.5) | 0.403 | 0.390 | 501.0 |
| spline | last6m | 74 (14.9) | 0.378 | 0.372 | 643.0 |
| et | fixed | 72 (14.5) | 0.431 | 0.410 | 986.0 |
| et | halflife | 74 (14.9) | 0.378 | 0.372 | 849.5 |
| et | last6m | 74 (14.9) | 0.405 | 0.392 | 546.5 |
| rf | fixed | 73 (14.7) | 0.411 | 0.396 | 835.0 |
| rf | halflife | 73 (14.7) | 0.384 | 0.376 | 743.0 |
| rf | last6m | 74 (14.9) | 0.338 | 0.341 | 475.0 |
| mlp | fixed | 74 (14.9) | 0.392 | 0.382 | 1444.0 |
| mlp | halflife | 73 (14.7) | 0.452 | 0.427 | 1084.0 |
| mlp | last6m | 72 (14.5) | 0.347 | 0.348 | 765.5 |
| knn | fixed | 70 (14.1) | 0.400 | 0.387 | 1094.0 |
| knn | halflife | 64 (12.9) | 0.422 | 0.402 | 1030.5 |
| knn | last6m | 70 (14.1) | 0.443 | 0.419 | 1147.0 |

## LONDON, split 2, act rate 0.307 / 0.25 (V1 target)
| family | weighting | fires (per 100) | right | shrunk right | median fire second |
|---|---|---|---|---|---|
| first | fixed | 9 (18.8) | 0.444 | 0.444 | 161.0 |
| first | halflife | 9 (18.8) | 0.444 | 0.444 | 161.0 |
| first | last6m | 9 (18.8) | 0.444 | 0.444 | 161.0 |
| rand | fixed | 11 (22.9) | 0.636 | 0.503 | 273.0 |
| rand | halflife | 11 (22.9) | 0.636 | 0.503 | 273.0 |
| rand | last6m | 11 (22.9) | 0.636 | 0.503 | 273.0 |
| state | fixed | 12 (25.0) | 0.500 | 0.462 | 327.5 |
| state | halflife | 13 (27.1) | 0.538 | 0.477 | 305.0 |
| state | last6m | 13 (27.1) | 0.462 | 0.450 | 360.0 |
| logit | fixed | 13 (27.1) | 0.538 | 0.477 | 99.0 |
| logit | halflife | 13 (27.1) | 0.462 | 0.450 | 236.0 |
| logit | last6m | 13 (27.1) | 0.462 | 0.450 | 223.0 |
| et | fixed | 12 (25.0) | 0.417 | 0.435 | 193.5 |
| et | halflife | 12 (25.0) | 0.583 | 0.489 | 137.0 |
| et | last6m | 12 (25.0) | 0.333 | 0.408 | 205.0 |
| lgbm | fixed | 12 (25.0) | 0.500 | 0.462 | 38.5 |
| lgbm | halflife | 13 (27.1) | 0.538 | 0.477 | 47.0 |
| lgbm | last6m | 12 (25.0) | 0.417 | 0.435 | 101.0 |

## LONDON, split 2, act rate 0.15 / 0.125 (V1 LOW dial)
| family | weighting | fires (per 100) | right | shrunk right | median fire second |
|---|---|---|---|---|---|
| first | fixed | 5 (10.4) | 0.400 | 0.400 | 161.0 |
| first | halflife | 5 (10.4) | 0.400 | 0.400 | 161.0 |
| first | last6m | 5 (10.4) | 0.400 | 0.400 | 161.0 |
| rand | fixed | 5 (10.4) | 0.400 | 0.400 | 317.0 |
| rand | halflife | 5 (10.4) | 0.400 | 0.400 | 317.0 |
| rand | last6m | 5 (10.4) | 0.400 | 0.400 | 317.0 |
| state | fixed | 4 (8.3) | 0.500 | 0.414 | 647.0 |
| state | halflife | 8 (16.7) | 0.625 | 0.455 | 40.5 |
| state | last6m | 7 (14.6) | 0.429 | 0.406 | 398.0 |
| logit | fixed | 8 (16.7) | 0.500 | 0.424 | 144.0 |
| logit | halflife | 7 (14.6) | 0.571 | 0.438 | 229.0 |
| logit | last6m | 8 (16.7) | 0.625 | 0.455 | 228.5 |
| spline | fixed | 7 (14.6) | 0.571 | 0.438 | 202.0 |
| spline | halflife | 8 (16.7) | 0.250 | 0.364 | 39.5 |
| spline | last6m | 7 (14.6) | 0.429 | 0.406 | 79.0 |
| et | fixed | 7 (14.6) | 0.571 | 0.438 | 418.0 |
| et | halflife | 7 (14.6) | 0.571 | 0.438 | 142.0 |
| et | last6m | 8 (16.7) | 0.375 | 0.394 | 184.5 |
| rf | fixed | 8 (16.7) | 0.375 | 0.394 | 228.0 |
| rf | halflife | 7 (14.6) | 0.714 | 0.469 | 229.0 |
| rf | last6m | 8 (16.7) | 0.375 | 0.394 | 140.5 |
| mlp | fixed | 7 (14.6) | 0.571 | 0.438 | 580.0 |
| mlp | halflife | 8 (16.7) | 0.250 | 0.364 | 389.5 |
| mlp | last6m | 7 (14.6) | 0.286 | 0.375 | 389.0 |
| knn | fixed | 8 (16.7) | 0.625 | 0.455 | 245.5 |
| knn | halflife | 5 (10.4) | 0.600 | 0.433 | 389.0 |
| knn | last6m | 8 (16.7) | 0.500 | 0.424 | 241.0 |

## Reading
- ASIA s1: first-second 0.449, random-second 0.444, state-only 0.47 to 0.53, logistic 0.37 to 0.48, extra-trees 0.46 to 0.49: nothing separates from the timing-and-state rows; s2 (about 70 fires per row) the same. LONDON: see the table (about 60 to 140 fires per row).
- The 0.585 right (all months, out-of-fold) quoted earlier was against a base of 0.355 on ALL segment rows; against the fire-timing rows (first second, random second) the gain disappears. That earlier comparison was not the gate.
- Result line: Asia / London give-back: no skill beyond state; no pack. Layout work (gb2 bundles) kept on serverC, not handed over. Families listed: 10 (first-second, random-second, state-only, logistic, spline logistic, extra-trees, random forest, MLP, LightGBM, kNN); tried so far: the ones in the tables; hazard / quantile / first-passage / anomaly / per-book are queued.
