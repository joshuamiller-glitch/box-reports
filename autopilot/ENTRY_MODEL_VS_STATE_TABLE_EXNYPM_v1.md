# ENTRY_MODEL_VS_STATE_TABLE_EXNYPM_v1: does the entry model beat the plain (book, side) table, or only the 3-minute rule? (EX-NYPM, 15 Dec 2026; counts and shares only)

Like-with-like on the same entries: (1) RULE = the 3-minute trail flag; (2) STATE TABLE = score = smoothed (book, side) full-stop rate from the training period (k = 5 toward the base; a few lines of code), flags the top-k, ties broken at random (mean of 40 draws); (3) MODEL = the shipped-pack recipe refit on the training period (mean of LightGBM and logistic), flags the top-k. k = the rule's count in that scope, and 10 and 15 flags per 100 entries. (a) right = full-stop share of flagged (Wilson 80% lower), (b) caught = share of all full stops, (c) target trades flagged / all. Temporal split (train before the table's date: NY AM 2026-02-19, NY PM 2025-12-16, London 2026-03-03, Asia 2026-03-30), test period and last six months; then the NEVER-SEEN window 2026-11-05..12-09 from EX-GATE's scored csvs (FORWARD_TEST_SCORED_*; the model = the shipped pack odds; the table frozen on all rows of the table, i.e. before 11-05). No profit tables.

## NYAM | non-fade books | test period (993 entries, 311 full stops)

| count | row | flagged | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all |
|---|---|---|---|---|---|---|
| rule count (290, 29.2 per 100) | 3-minute RULE | 290 | 0.334 | 0.300 | 0.312 | 144 / 524 |
| rule count (290) = 290 flags (29.2 per 100) | STATE TABLE (book, side) | 290 | 0.494 | 0.456 | 0.460 | 75 / 524.0 |
| rule count (290) = 290 flags (29.2 per 100) | MODEL (pack-style refit) | 290 | 0.507 | 0.469 | 0.473 | 94 / 524.0 |
| 10 per 100 = 99 flags (10.0 per 100) | STATE TABLE (book, side) | 99 | 0.663 | 0.600 | 0.211 | 0 / 524.0 |
| 10 per 100 = 99 flags (10.0 per 100) | MODEL (pack-style refit) | 99 | 0.677 | 0.614 | 0.215 | 7 / 524.0 |
| 15 per 100 = 149 flags (15.0 per 100) | STATE TABLE (book, side) | 149 | 0.638 | 0.587 | 0.306 | 0 / 524.0 |
| 15 per 100 = 149 flags (15.0 per 100) | MODEL (pack-style refit) | 149 | 0.631 | 0.579 | 0.302 | 19 / 524.0 |

## NYAM | non-fade books | test period, last six months (545 entries, 179 full stops)

| count | row | flagged | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all |
|---|---|---|---|---|---|---|
| rule count (163, 29.9 per 100) | 3-minute RULE | 163 | 0.368 | 0.321 | 0.335 | 79 / 280 |
| rule count (163) = 163 flags (29.9 per 100) | STATE TABLE (book, side) | 163 | 0.462 | 0.412 | 0.420 | 47 / 280.0 |
| rule count (163) = 163 flags (29.9 per 100) | MODEL (pack-style refit) | 163 | 0.515 | 0.465 | 0.469 | 51 / 280.0 |
| 10 per 100 = 54 flags (9.9 per 100) | STATE TABLE (book, side) | 54 | 0.619 | 0.533 | 0.187 | 0 / 280.0 |
| 10 per 100 = 54 flags (9.9 per 100) | MODEL (pack-style refit) | 54 | 0.630 | 0.543 | 0.190 | 5 / 280.0 |
| 15 per 100 = 82 flags (15.0 per 100) | STATE TABLE (book, side) | 82 | 0.619 | 0.549 | 0.284 | 0 / 280.0 |
| 15 per 100 = 82 flags (15.0 per 100) | MODEL (pack-style refit) | 82 | 0.573 | 0.502 | 0.263 | 13 / 280.0 |

## NYAM | all books | test period (1611 entries, 508 full stops)

| count | row | flagged | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all |
|---|---|---|---|---|---|---|
| rule count (385, 23.9 per 100) | 3-minute RULE | 385 | 0.369 | 0.338 | 0.280 | 174 / 748 |
| rule count (385) = 385 flags (23.9 per 100) | STATE TABLE (book, side) | 385 | 0.546 | 0.513 | 0.413 | 49 / 748.0 |
| rule count (385) = 385 flags (23.9 per 100) | MODEL (pack-style refit) | 385 | 0.543 | 0.510 | 0.411 | 93 / 748.0 |
| 10 per 100 = 161 flags (10.0 per 100) | STATE TABLE (book, side) | 161 | 0.642 | 0.592 | 0.203 | 0 / 748.0 |
| 10 per 100 = 161 flags (10.0 per 100) | MODEL (pack-style refit) | 161 | 0.652 | 0.603 | 0.207 | 21 / 748.0 |
| 15 per 100 = 242 flags (15.0 per 100) | STATE TABLE (book, side) | 242 | 0.614 | 0.573 | 0.293 | 0 / 748.0 |
| 15 per 100 = 242 flags (15.0 per 100) | MODEL (pack-style refit) | 242 | 0.616 | 0.575 | 0.293 | 38 / 748.0 |

## NYAM | all books | test period, last six months (881 entries, 286 full stops)

| count | row | flagged | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all |
|---|---|---|---|---|---|---|
| rule count (211, 24.0 per 100) | 3-minute RULE | 211 | 0.412 | 0.370 | 0.304 | 91 / 399 |
| rule count (211) = 211 flags (24.0 per 100) | STATE TABLE (book, side) | 211 | 0.529 | 0.485 | 0.390 | 28 / 399.0 |
| rule count (211) = 211 flags (24.0 per 100) | MODEL (pack-style refit) | 211 | 0.531 | 0.487 | 0.392 | 53 / 399.0 |
| 10 per 100 = 88 flags (10.0 per 100) | STATE TABLE (book, side) | 88 | 0.624 | 0.556 | 0.192 | 0 / 399.0 |
| 10 per 100 = 88 flags (10.0 per 100) | MODEL (pack-style refit) | 88 | 0.614 | 0.546 | 0.189 | 14 / 399.0 |
| 15 per 100 = 132 flags (15.0 per 100) | STATE TABLE (book, side) | 132 | 0.603 | 0.548 | 0.278 | 0 / 399.0 |
| 15 per 100 = 132 flags (15.0 per 100) | MODEL (pack-style refit) | 132 | 0.583 | 0.528 | 0.269 | 25 / 399.0 |

## NYAM | FORWARD 2026-11-05..12-09 (never seen; table frozen on all table rows, model = shipped pack odds) (81 entries, 21 full stops)

| count | row | flagged | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all |
|---|---|---|---|---|---|---|
| rule count (23, 28.4 per 100) | 3-minute RULE | 23 | 0.348 | 0.235 | 0.381 | 13 / 55 |
| rule count (23) = 23 flags (28.4 per 100) | STATE TABLE (book, side) | 23 | 0.457 | 0.331 | 0.500 | 10 / 55.0 |
| rule count (23) = 23 flags (28.4 per 100) | MODEL (pack-style refit) | 23 | 0.304 | 0.198 | 0.333 | 13 / 55.0 |
| 10 per 100 = 8 flags (9.9 per 100) | STATE TABLE (book, side) | 8 | 0.566 | 0.351 | 0.215 | 0 / 55.0 |
| 10 per 100 = 8 flags (9.9 per 100) | MODEL (pack-style refit) | 8 | 0.375 | 0.195 | 0.143 | 2 / 55.0 |
| 15 per 100 = 12 flags (14.8 per 100) | STATE TABLE (book, side) | 12 | 0.556 | 0.378 | 0.318 | 2 / 55.0 |
| 15 per 100 = 12 flags (14.8 per 100) | MODEL (pack-style refit) | 12 | 0.500 | 0.327 | 0.286 | 3 / 55.0 |

## ASIA | all books | test period (2094 entries, 649 full stops)

| count | row | flagged | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all |
|---|---|---|---|---|---|---|
| rule count (296, 14.1 per 100) | 3-minute RULE | 296 | 0.345 | 0.310 | 0.157 | 57 / 381 |
| rule count (296) = 296 flags (14.1 per 100) | STATE TABLE (book, side) | 296 | 0.677 | 0.641 | 0.309 | 41 / 381.0 |
| rule count (296) = 296 flags (14.1 per 100) | MODEL (pack-style refit) | 296 | 0.696 | 0.661 | 0.317 | 54 / 381.0 |
| 10 per 100 = 209 flags (10.0 per 100) | STATE TABLE (book, side) | 209 | 0.665 | 0.622 | 0.214 | 25 / 381.0 |
| 10 per 100 = 209 flags (10.0 per 100) | MODEL (pack-style refit) | 209 | 0.722 | 0.681 | 0.233 | 39 / 381.0 |
| 15 per 100 = 314 flags (15.0 per 100) | STATE TABLE (book, side) | 314 | 0.677 | 0.642 | 0.328 | 45 / 381.0 |
| 15 per 100 = 314 flags (15.0 per 100) | MODEL (pack-style refit) | 314 | 0.688 | 0.653 | 0.333 | 55 / 381.0 |

## ASIA | all books | test period, last six months (1446 entries, 475 full stops)

| count | row | flagged | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all |
|---|---|---|---|---|---|---|
| rule count (184, 12.7 per 100) | 3-minute RULE | 184 | 0.304 | 0.263 | 0.118 | 35 / 257 |
| rule count (184) = 184 flags (12.7 per 100) | STATE TABLE (book, side) | 184 | 0.714 | 0.669 | 0.276 | 21 / 257.0 |
| rule count (184) = 184 flags (12.7 per 100) | MODEL (pack-style refit) | 184 | 0.739 | 0.696 | 0.286 | 30 / 257.0 |
| 10 per 100 = 145 flags (10.0 per 100) | STATE TABLE (book, side) | 145 | 0.714 | 0.664 | 0.218 | 15 / 257.0 |
| 10 per 100 = 145 flags (10.0 per 100) | MODEL (pack-style refit) | 145 | 0.766 | 0.718 | 0.234 | 24 / 257.0 |
| 15 per 100 = 217 flags (15.0 per 100) | STATE TABLE (book, side) | 217 | 0.715 | 0.674 | 0.327 | 27 / 257.0 |
| 15 per 100 = 217 flags (15.0 per 100) | MODEL (pack-style refit) | 217 | 0.710 | 0.669 | 0.324 | 33 / 257.0 |

## ASIA | FORWARD 2026-11-05..12-09 (never seen; table frozen on all table rows, model = shipped pack odds) (372 entries, 154 full stops)

| count | row | flagged | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all |
|---|---|---|---|---|---|---|
| rule count (73, 19.6 per 100) | 3-minute RULE | 73 | 0.493 | 0.419 | 0.234 | 14 / 95 |
| rule count (73) = 73 flags (19.6 per 100) | STATE TABLE (book, side) | 73 | 0.712 | 0.640 | 0.338 | 12 / 95.0 |
| rule count (73) = 73 flags (19.6 per 100) | MODEL (pack-style refit) | 73 | 0.699 | 0.626 | 0.331 | 15 / 95.0 |
| 10 per 100 = 37 flags (9.9 per 100) | STATE TABLE (book, side) | 37 | 0.711 | 0.608 | 0.171 | 9 / 95.0 |
| 10 per 100 = 37 flags (9.9 per 100) | MODEL (pack-style refit) | 37 | 0.838 | 0.746 | 0.201 | 5 / 95.0 |
| 15 per 100 = 56 flags (15.1 per 100) | STATE TABLE (book, side) | 56 | 0.743 | 0.662 | 0.270 | 11 / 95.0 |
| 15 per 100 = 56 flags (15.1 per 100) | MODEL (pack-style refit) | 56 | 0.750 | 0.669 | 0.273 | 11 / 95.0 |

## NYPM | non-fade books | test period (637 entries, 174 full stops)

| count | row | flagged | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all |
|---|---|---|---|---|---|---|
| rule count (329, 51.6 per 100) | 3-minute RULE | 329 | 0.255 | 0.226 | 0.483 | 58 / 144 |
| rule count (329) = 329 flags (51.6 per 100) | STATE TABLE (book, side) | 329 | 0.378 | 0.344 | 0.714 | 144 / 144.0 |
| rule count (329) = 329 flags (51.6 per 100) | MODEL (pack-style refit) | 329 | 0.426 | 0.391 | 0.805 | 124 / 144.0 |
| 10 per 100 = 64 flags (10.0 per 100) | STATE TABLE (book, side) | 64 | 0.404 | 0.330 | 0.149 | 30 / 144.0 |
| 10 per 100 = 64 flags (10.0 per 100) | MODEL (pack-style refit) | 64 | 0.469 | 0.391 | 0.172 | 29 / 144.0 |
| 15 per 100 = 96 flags (15.1 per 100) | STATE TABLE (book, side) | 96 | 0.400 | 0.338 | 0.221 | 46 / 144.0 |
| 15 per 100 = 96 flags (15.1 per 100) | MODEL (pack-style refit) | 96 | 0.458 | 0.394 | 0.253 | 43 / 144.0 |

## NYPM | non-fade books | test period, last six months (285 entries, 76 full stops)

| count | row | flagged | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all |
|---|---|---|---|---|---|---|
| rule count (158, 55.4 per 100) | 3-minute RULE | 158 | 0.259 | 0.217 | 0.539 | 35 / 75 |
| rule count (158) = 158 flags (55.4 per 100) | STATE TABLE (book, side) | 158 | 0.366 | 0.318 | 0.760 | 75 / 75.0 |
| rule count (158) = 158 flags (55.4 per 100) | MODEL (pack-style refit) | 158 | 0.399 | 0.350 | 0.829 | 66 / 75.0 |
| 10 per 100 = 28 flags (9.8 per 100) | STATE TABLE (book, side) | 28 | 0.392 | 0.284 | 0.144 | 16 / 75.0 |
| 10 per 100 = 28 flags (9.8 per 100) | MODEL (pack-style refit) | 28 | 0.536 | 0.416 | 0.197 | 13 / 75.0 |
| 15 per 100 = 43 flags (15.1 per 100) | STATE TABLE (book, side) | 43 | 0.407 | 0.317 | 0.230 | 23 / 75.0 |
| 15 per 100 = 43 flags (15.1 per 100) | MODEL (pack-style refit) | 43 | 0.512 | 0.415 | 0.289 | 20 / 75.0 |

## NYPM | all books | test period (1009 entries, 303 full stops)

| count | row | flagged | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all |
|---|---|---|---|---|---|---|
| rule count (504, 50.0 per 100) | 3-minute RULE | 504 | 0.276 | 0.251 | 0.459 | 137 / 299 |
| rule count (504) = 504 flags (50.0 per 100) | STATE TABLE (book, side) | 504 | 0.368 | 0.341 | 0.612 | 232 / 299.0 |
| rule count (504) = 504 flags (50.0 per 100) | MODEL (pack-style refit) | 504 | 0.433 | 0.405 | 0.719 | 207 / 299.0 |
| 10 per 100 = 101 flags (10.0 per 100) | STATE TABLE (book, side) | 101 | 0.405 | 0.345 | 0.135 | 47 / 299.0 |
| 10 per 100 = 101 flags (10.0 per 100) | MODEL (pack-style refit) | 101 | 0.485 | 0.422 | 0.162 | 43 / 299.0 |
| 15 per 100 = 151 flags (15.0 per 100) | STATE TABLE (book, side) | 151 | 0.402 | 0.352 | 0.200 | 71 / 299.0 |
| 15 per 100 = 151 flags (15.0 per 100) | MODEL (pack-style refit) | 151 | 0.477 | 0.425 | 0.238 | 66 / 299.0 |

## NYPM | all books | test period, last six months (457 entries, 134 full stops)

| count | row | flagged | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all |
|---|---|---|---|---|---|---|
| rule count (240, 52.5 per 100) | 3-minute RULE | 240 | 0.263 | 0.228 | 0.470 | 72 / 151 |
| rule count (240) = 240 flags (52.5 per 100) | STATE TABLE (book, side) | 240 | 0.365 | 0.326 | 0.653 | 117 / 151.0 |
| rule count (240) = 240 flags (52.5 per 100) | MODEL (pack-style refit) | 240 | 0.412 | 0.373 | 0.739 | 107 / 151.0 |
| 10 per 100 = 46 flags (10.1 per 100) | STATE TABLE (book, side) | 46 | 0.399 | 0.312 | 0.137 | 25 / 151.0 |
| 10 per 100 = 46 flags (10.1 per 100) | MODEL (pack-style refit) | 46 | 0.522 | 0.428 | 0.179 | 20 / 151.0 |
| 15 per 100 = 69 flags (15.1 per 100) | STATE TABLE (book, side) | 69 | 0.406 | 0.333 | 0.209 | 37 / 151.0 |
| 15 per 100 = 69 flags (15.1 per 100) | MODEL (pack-style refit) | 69 | 0.522 | 0.445 | 0.269 | 29 / 151.0 |

## LONDON | all books | test period (1088 entries, 101 full stops)

| count | row | flagged | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all |
|---|---|---|---|---|---|---|
| rule count (360, 33.1 per 100) | 3-minute RULE | 360 | 0.097 | 0.079 | 0.347 | 74 / 246 |
| rule count (360) = 360 flags (33.1 per 100) | STATE TABLE (book, side) | 360 | 0.192 | 0.167 | 0.686 | 183 / 246.0 |
| rule count (360) = 360 flags (33.1 per 100) | MODEL (pack-style refit) | 360 | 0.206 | 0.180 | 0.733 | 171 / 246.0 |
| 10 per 100 = 109 flags (10.0 per 100) | STATE TABLE (book, side) | 109 | 0.267 | 0.217 | 0.289 | 65 / 246.0 |
| 10 per 100 = 109 flags (10.0 per 100) | MODEL (pack-style refit) | 109 | 0.211 | 0.165 | 0.228 | 69 / 246.0 |
| 15 per 100 = 163 flags (15.0 per 100) | STATE TABLE (book, side) | 163 | 0.259 | 0.218 | 0.418 | 98 / 246.0 |
| 15 per 100 = 163 flags (15.0 per 100) | MODEL (pack-style refit) | 163 | 0.233 | 0.193 | 0.376 | 92 / 246.0 |

## LONDON | all books | test period, last six months (594 entries, 57 full stops)

| count | row | flagged | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all |
|---|---|---|---|---|---|---|
| rule count (201, 33.8 per 100) | 3-minute RULE | 201 | 0.085 | 0.063 | 0.298 | 35 / 130 |
| rule count (201) = 201 flags (33.8 per 100) | STATE TABLE (book, side) | 201 | 0.204 | 0.170 | 0.718 | 96 / 130.0 |
| rule count (201) = 201 flags (33.8 per 100) | MODEL (pack-style refit) | 201 | 0.204 | 0.170 | 0.719 | 90 / 130.0 |
| 10 per 100 = 59 flags (9.9 per 100) | STATE TABLE (book, side) | 59 | 0.242 | 0.178 | 0.251 | 36 / 130.0 |
| 10 per 100 = 59 flags (9.9 per 100) | MODEL (pack-style refit) | 59 | 0.186 | 0.130 | 0.193 | 38 / 130.0 |
| 15 per 100 = 89 flags (15.0 per 100) | STATE TABLE (book, side) | 89 | 0.275 | 0.219 | 0.429 | 51 / 130.0 |
| 15 per 100 = 89 flags (15.0 per 100) | MODEL (pack-style refit) | 89 | 0.191 | 0.143 | 0.298 | 51 / 130.0 |

## Summary at the rule's count (right, caught, target flagged: TABLE vs MODEL)

| set | table right | model right | table caught | model caught | table target | model target |
|---|---|---|---|---|---|---|
| NYAM | non-fade books | test period | 0.494 | 0.507 | 0.460 | 0.473 | 75 | 94 |
| NYAM | non-fade books | test period, last six months | 0.462 | 0.515 | 0.420 | 0.469 | 47 | 51 |
| NYAM | all books | test period | 0.546 | 0.543 | 0.413 | 0.411 | 49 | 93 |
| NYAM | all books | test period, last six months | 0.529 | 0.531 | 0.390 | 0.392 | 28 | 53 |
| NYAM | FORWARD 2026-11-05..12-09 (never seen; table frozen on all table rows, model = shipped pack odds) | 0.457 | 0.304 | 0.500 | 0.333 | 10 | 13 |
| ASIA | all books | test period | 0.677 | 0.696 | 0.309 | 0.317 | 41 | 54 |
| ASIA | all books | test period, last six months | 0.714 | 0.739 | 0.276 | 0.286 | 21 | 30 |
| ASIA | FORWARD 2026-11-05..12-09 (never seen; table frozen on all table rows, model = shipped pack odds) | 0.712 | 0.699 | 0.338 | 0.331 | 12 | 15 |
| NYPM | non-fade books | test period | 0.378 | 0.426 | 0.714 | 0.805 | 144 | 124 |
| NYPM | non-fade books | test period, last six months | 0.366 | 0.399 | 0.760 | 0.829 | 75 | 66 |
| NYPM | all books | test period | 0.368 | 0.433 | 0.612 | 0.719 | 232 | 207 |
| NYPM | all books | test period, last six months | 0.365 | 0.412 | 0.653 | 0.739 | 117 | 107 |
| LONDON | all books | test period | 0.192 | 0.206 | 0.686 | 0.733 | 183 | 171 |
| LONDON | all books | test period, last six months | 0.204 | 0.204 | 0.718 | 0.719 | 96 | 90 |

## Verdict (plain)

The model beats the 3-minute rule; against the plain (book, side) table it is AT MOST a few points better on (a) and (b), and WORSE on (c) in NY AM. At the rule's count: NY AM non-fade, test period: right 0.507 (model) vs 0.494 (table), caught 0.473 vs 0.460, target trades flagged 94 vs 75 (the table flags FEWER target trades); last six months 0.515 vs 0.462, caught 0.469 vs 0.420, target 51 vs 47. Asia (all books): 0.696 vs 0.677, last six months 0.739 vs 0.714, target 54 vs 41 (model flags more target trades). NY PM non-fade: 0.426 vs 0.378 (last six months 0.399 vs 0.366), caught 0.805 vs 0.714, target trades flagged 124 (model) vs 144 (table) of 299: both flag far more target trades than the rule row (c) would allow (the (c) test fails for both). London: 0.206 vs 0.192 test, last six months 0.204 vs 0.204: equal. NEVER-SEEN WINDOW 2026-11-05..12-09 (small): Asia (372 entries, 73 flags at the rule count) table 0.712 vs model 0.699, caught 0.338 vs 0.331: equal; NY AM (81 entries, 23 flags): table 0.457 vs model 0.304: the table is better, on 23 flags (a difference of about 3 full stops).

So for the relay: the table does most of the work (it is KO-FIB / NY-OFI-type cells in Asia and NY AM); the model adds +0.01 to +0.05 right at the rule's count on the lab months and nothing on the never-seen window. Build the table first (a few lines), then the model; the model's extra over the table is within the seed / cut spread of the earlier residual pages, and it costs more target trades than the table on NY AM and Asia (c). One caution on the table: its lines are base rates of past months; a book whose full-stop rate changes (NY AM konma04, London) moves the table with a lag, which the 60-day rate-targeted line option does not fix.
