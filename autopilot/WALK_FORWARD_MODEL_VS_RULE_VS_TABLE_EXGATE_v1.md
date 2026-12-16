# WALK_FORWARD_MODEL_VS_RULE_VS_TABLE_EXGATE_v1 (EX-GATE; walk-forward, the shipped-members arm; research only)
Measured: for each session, the model (the two shipped members, LightGBM 250 x 8 leaves + logistic, averaged; the v2n / v3n recipe and inputs of the session, the book dummies of the session's books) is retrained on a TRAILING window of 6 or 12 months (same length at every step), scores the NEXT calendar month (UTC month of the signal), rolls forward one month, from the first month with a full window to 2026-12 (the lab to 2026-10 plus the added rows 11-05..12-09; Asia mid inputs of the added rows are not rebuilt clean; sweeps not used). At each month, on that month only, at the SAME NUMBER OF FLAGS k = the entries the 3-minute trail rule blocks that month (against the trail; months with k < 3 skipped; k can be below 5 per 100 in some months: the rule's own count): (1) rule = entries against the 3-minute trail; (2) table book x side and table book x 30-minute clock bucket, both built on the same trailing window (cells with n < 30 never flag; the last cell filled at random, 20 draws averaged); (3) model committee; also the two members alone and a random draw (50 draws) at the same count. Metrics (flags are entries to skip): (a) right = full-stop share of the flagged; (b) caught = share of all that month's full stops that are flagged; (c) target flagged = share of that month's target trades that are flagged ('defined': the bare trade ended at the target); R = mean bare_R of the flagged (R multiples of the bare trade; lower = the flags removed worse trades). Pooled = sums over the months. Wins: months in which a method has the highest right share among the four (rule, two tables, committee; ties split), and months it has the lowest mean R of its flagged. Last six test months (2026-05..2026-12) first.
Not measured here: model families other than the two shipped members (the families and the mixed committee follow in v2); other seeds; the dials' own odds lines (rank counts used); more than one fit per month.

## ASIA, trailing window 6 months (test months 2025-01 to 2026-12, 23)

**last six test months** (8 months)
| method | flags | right | caught | target flagged | mean R of flagged | months won (right) | months won (R) |
|---|---|---|---|---|---|---|---|
| rule 3-min trail | 334 | 0.371 | 0.163 | 0.151 | 0.117 | 0.0 | 3.0 |
| table book x side | 334 | 0.708 | 0.311 | 0.112 | -0.004 | 2.0 | 1.0 |
| table book x bucket30 | 334 | 0.438 | 0.192 | 0.136 | 0.138 | 0.0 | 1.0 |
| member LightGBM | 334 | 0.719 | 0.315 | 0.121 | 0.027 | - | - |
| member logistic | 334 | 0.701 | 0.307 | 0.126 | -0.048 | - | - |
| model committee (2 members) | 334 | 0.731 | 0.321 | 0.126 | -0.060 | 6.0 | 3.0 |
| random at same count | 334 | 0.377 | 0.166 | 0.148 | 0.048 | - | - |

**all test months** (23 months)
| method | flags | right | caught | target flagged | mean R of flagged | months won (right) | months won (R) |
|---|---|---|---|---|---|---|---|
| rule 3-min trail | 828 | 0.310 | 0.191 | 0.162 | 0.031 | 0.0 | 7.0 |
| table book x side | 828 | 0.590 | 0.363 | 0.119 | 0.062 | 8.5 | 1.0 |
| table book x bucket30 | 828 | 0.345 | 0.213 | 0.145 | 0.038 | 0.0 | 8.0 |
| member LightGBM | 828 | 0.595 | 0.367 | 0.137 | 0.041 | - | - |
| member logistic | 828 | 0.593 | 0.365 | 0.154 | 0.052 | - | - |
| model committee (2 members) | 828 | 0.610 | 0.376 | 0.149 | 0.033 | 14.5 | 7.0 |
| random at same count | 828 | 0.295 | 0.182 | 0.158 | 0.060 | - | - |

## ASIA, trailing window 12 months (test months 2025-07 to 2026-12, 17)

**last six test months** (8 months)
| method | flags | right | caught | target flagged | mean R of flagged | months won (right) | months won (R) |
|---|---|---|---|---|---|---|---|
| rule 3-min trail | 334 | 0.371 | 0.163 | 0.151 | 0.117 | 0.0 | 2.0 |
| table book x side | 334 | 0.698 | 0.306 | 0.108 | 0.030 | 1.3 | 1.0 |
| table book x bucket30 | 334 | 0.557 | 0.245 | 0.139 | 0.107 | 0.3 | 2.0 |
| member LightGBM | 334 | 0.707 | 0.310 | 0.130 | -0.018 | - | - |
| member logistic | 334 | 0.713 | 0.313 | 0.119 | -0.065 | - | - |
| model committee (2 members) | 334 | 0.731 | 0.321 | 0.128 | -0.048 | 6.3 | 3.0 |
| random at same count | 334 | 0.377 | 0.166 | 0.148 | 0.048 | - | - |

**all test months** (17 months)
| method | flags | right | caught | target flagged | mean R of flagged | months won (right) | months won (R) |
|---|---|---|---|---|---|---|---|
| rule 3-min trail | 638 | 0.323 | 0.186 | 0.151 | 0.044 | 0.0 | 5.0 |
| table book x side | 638 | 0.599 | 0.346 | 0.113 | 0.046 | 5.8 | 2.0 |
| table book x bucket30 | 638 | 0.495 | 0.286 | 0.126 | 0.051 | 1.8 | 6.0 |
| member LightGBM | 638 | 0.602 | 0.348 | 0.148 | 0.030 | - | - |
| member logistic | 638 | 0.625 | 0.361 | 0.138 | -0.009 | - | - |
| model committee (2 members) | 638 | 0.625 | 0.361 | 0.145 | 0.021 | 9.3 | 4.0 |
| random at same count | 638 | 0.309 | 0.178 | 0.151 | 0.065 | - | - |

## NYAM, trailing window 6 months (test months 2025-01 to 2026-11, 22)

**last six test months** (7 months)
| method | flags | right | caught | target flagged | mean R of flagged | months won (right) | months won (R) |
|---|---|---|---|---|---|---|---|
| rule 3-min trail | 226 | 0.350 | 0.328 | 0.270 | 0.066 | 0.0 | 2.0 |
| table book x side | 226 | 0.479 | 0.450 | 0.141 | 0.087 | 4.0 | 2.0 |
| table book x bucket30 | 226 | 0.461 | 0.433 | 0.209 | -0.017 | 1.0 | 3.0 |
| member LightGBM | 226 | 0.478 | 0.448 | 0.173 | 0.069 | - | - |
| member logistic | 226 | 0.491 | 0.461 | 0.157 | 0.059 | - | - |
| model committee (2 members) | 226 | 0.482 | 0.452 | 0.157 | 0.091 | 2.0 | 0.0 |
| random at same count | 226 | 0.323 | 0.303 | 0.270 | 0.165 | - | - |

**all test months** (22 months)
| method | flags | right | caught | target flagged | mean R of flagged | months won (right) | months won (R) |
|---|---|---|---|---|---|---|---|
| rule 3-min trail | 658 | 0.305 | 0.325 | 0.274 | 0.092 | 0.5 | 5.0 |
| table book x side | 658 | 0.437 | 0.465 | 0.139 | 0.100 | 6.0 | 5.0 |
| table book x bucket30 | 658 | 0.452 | 0.481 | 0.189 | 0.011 | 5.5 | 8.0 |
| member LightGBM | 658 | 0.467 | 0.497 | 0.180 | 0.041 | - | - |
| member logistic | 658 | 0.471 | 0.502 | 0.167 | 0.051 | - | - |
| model committee (2 members) | 658 | 0.476 | 0.506 | 0.164 | 0.054 | 10.0 | 4.0 |
| random at same count | 658 | 0.286 | 0.304 | 0.296 | 0.100 | - | - |

## NYAM, trailing window 12 months (test months 2025-07 to 2026-11, 16)

**last six test months** (7 months)
| method | flags | right | caught | target flagged | mean R of flagged | months won (right) | months won (R) |
|---|---|---|---|---|---|---|---|
| rule 3-min trail | 226 | 0.350 | 0.328 | 0.270 | 0.066 | 0.0 | 3.0 |
| table book x side | 226 | 0.491 | 0.461 | 0.135 | 0.059 | 4.0 | 2.0 |
| table book x bucket30 | 226 | 0.478 | 0.449 | 0.174 | 0.075 | 1.0 | 2.0 |
| member LightGBM | 226 | 0.469 | 0.440 | 0.178 | 0.124 | - | - |
| member logistic | 226 | 0.469 | 0.440 | 0.173 | 0.113 | - | - |
| model committee (2 members) | 226 | 0.473 | 0.444 | 0.166 | 0.125 | 2.0 | 0.0 |
| random at same count | 226 | 0.323 | 0.303 | 0.270 | 0.165 | - | - |

**all test months** (16 months)
| method | flags | right | caught | target flagged | mean R of flagged | months won (right) | months won (R) |
|---|---|---|---|---|---|---|---|
| rule 3-min trail | 486 | 0.317 | 0.327 | 0.257 | 0.065 | 0.0 | 5.0 |
| table book x side | 486 | 0.469 | 0.484 | 0.116 | 0.049 | 5.0 | 4.0 |
| table book x bucket30 | 486 | 0.468 | 0.483 | 0.147 | 0.036 | 4.0 | 5.0 |
| member LightGBM | 486 | 0.465 | 0.480 | 0.173 | 0.083 | - | - |
| member logistic | 486 | 0.477 | 0.493 | 0.159 | 0.067 | - | - |
| model committee (2 members) | 486 | 0.471 | 0.486 | 0.161 | 0.078 | 7.0 | 2.0 |
| random at same count | 486 | 0.286 | 0.295 | 0.279 | 0.124 | - | - |

## NYPM, trailing window 6 months (test months 2025-01 to 2026-11, 22)

**last six test months** (7 months)
| method | flags | right | caught | target flagged | mean R of flagged | months won (right) | months won (R) |
|---|---|---|---|---|---|---|---|
| rule 3-min trail | 334 | 0.278 | 0.467 | 0.467 | 0.153 | 0.0 | 0.0 |
| table book x side | 334 | 0.366 | 0.614 | 0.710 | 0.129 | 0.0 | 1.0 |
| table book x bucket30 | 334 | 0.327 | 0.549 | 0.519 | 0.129 | 0.0 | 1.0 |
| member LightGBM | 334 | 0.398 | 0.668 | 0.624 | 0.087 | - | - |
| member logistic | 334 | 0.431 | 0.724 | 0.581 | 0.015 | - | - |
| model committee (2 members) | 334 | 0.431 | 0.724 | 0.600 | 0.040 | 7.0 | 5.0 |
| random at same count | 334 | 0.287 | 0.482 | 0.495 | 0.077 | - | - |

**all test months** (22 months)
| method | flags | right | caught | target flagged | mean R of flagged | months won (right) | months won (R) |
|---|---|---|---|---|---|---|---|
| rule 3-min trail | 1072 | 0.265 | 0.486 | 0.432 | 0.062 | 0.0 | 5.0 |
| table book x side | 1072 | 0.343 | 0.630 | 0.756 | 0.059 | 4.0 | 5.0 |
| table book x bucket30 | 1072 | 0.293 | 0.538 | 0.532 | 0.068 | 0.0 | 3.0 |
| member LightGBM | 1072 | 0.376 | 0.690 | 0.701 | 0.055 | - | - |
| member logistic | 1072 | 0.388 | 0.712 | 0.683 | 0.019 | - | - |
| model committee (2 members) | 1072 | 0.389 | 0.714 | 0.710 | 0.046 | 18.0 | 9.0 |
| random at same count | 1072 | 0.270 | 0.495 | 0.494 | 0.061 | - | - |

## NYPM, trailing window 12 months (test months 2025-07 to 2026-11, 16)

**last six test months** (7 months)
| method | flags | right | caught | target flagged | mean R of flagged | months won (right) | months won (R) |
|---|---|---|---|---|---|---|---|
| rule 3-min trail | 334 | 0.278 | 0.467 | 0.467 | 0.153 | 0.0 | 0.0 |
| table book x side | 334 | 0.379 | 0.636 | 0.730 | 0.088 | 3.0 | 1.0 |
| table book x bucket30 | 334 | 0.387 | 0.650 | 0.710 | 0.081 | 0.0 | 2.0 |
| member LightGBM | 334 | 0.401 | 0.673 | 0.610 | 0.098 | - | - |
| member logistic | 334 | 0.452 | 0.759 | 0.581 | -0.006 | - | - |
| model committee (2 members) | 334 | 0.434 | 0.729 | 0.600 | 0.038 | 4.0 | 4.0 |
| random at same count | 334 | 0.287 | 0.482 | 0.495 | 0.077 | - | - |

**all test months** (16 months)
| method | flags | right | caught | target flagged | mean R of flagged | months won (right) | months won (R) |
|---|---|---|---|---|---|---|---|
| rule 3-min trail | 747 | 0.245 | 0.451 | 0.449 | 0.065 | 0.0 | 4.0 |
| table book x side | 747 | 0.338 | 0.621 | 0.754 | 0.061 | 4.5 | 2.0 |
| table book x bucket30 | 747 | 0.347 | 0.638 | 0.741 | 0.044 | 0.0 | 5.0 |
| member LightGBM | 747 | 0.390 | 0.717 | 0.667 | 0.043 | - | - |
| member logistic | 747 | 0.395 | 0.727 | 0.682 | 0.010 | - | - |
| model committee (2 members) | 747 | 0.399 | 0.734 | 0.682 | 0.027 | 11.5 | 5.0 |
| random at same count | 747 | 0.256 | 0.470 | 0.478 | 0.047 | - | - |

## LONDON, trailing window 6 months (test months 2025-01 to 2026-11, 22)

**last six test months** (7 months)
| method | flags | right | caught | target flagged | mean R of flagged | months won (right) | months won (R) |
|---|---|---|---|---|---|---|---|
| rule 3-min trail | 280 | 0.111 | 0.365 | 0.273 | 0.052 | 1.0 | 4.0 |
| table book x side | 280 | 0.209 | 0.690 | 0.722 | 0.077 | 5.0 | 1.0 |
| table book x bucket30 | 280 | 0.073 | 0.239 | 0.154 | 0.054 | 0.0 | 1.0 |
| member LightGBM | 280 | 0.171 | 0.565 | 0.593 | 0.099 | - | - |
| member logistic | 280 | 0.186 | 0.612 | 0.639 | 0.107 | - | - |
| model committee (2 members) | 280 | 0.189 | 0.624 | 0.603 | 0.080 | 1.0 | 1.0 |
| random at same count | 280 | 0.114 | 0.376 | 0.314 | 0.074 | - | - |

**all test months** (22 months)
| method | flags | right | caught | target flagged | mean R of flagged | months won (right) | months won (R) |
|---|---|---|---|---|---|---|---|
| rule 3-min trail | 955 | 0.084 | 0.385 | 0.341 | 0.034 | 1.2 | 7.0 |
| table book x side | 955 | 0.160 | 0.735 | 0.769 | 0.061 | 9.2 | 2.0 |
| table book x bucket30 | 955 | 0.067 | 0.310 | 0.252 | 0.027 | 0.2 | 9.0 |
| member LightGBM | 955 | 0.156 | 0.716 | 0.691 | 0.057 | - | - |
| member logistic | 955 | 0.162 | 0.745 | 0.693 | 0.052 | - | - |
| model committee (2 members) | 955 | 0.168 | 0.769 | 0.699 | 0.051 | 11.2 | 4.0 |
| random at same count | 955 | 0.094 | 0.433 | 0.379 | 0.020 | - | - |

## LONDON, trailing window 12 months (test months 2025-07 to 2026-11, 16)

**last six test months** (7 months)
| method | flags | right | caught | target flagged | mean R of flagged | months won (right) | months won (R) |
|---|---|---|---|---|---|---|---|
| rule 3-min trail | 280 | 0.111 | 0.365 | 0.273 | 0.052 | 1.0 | 2.0 |
| table book x side | 280 | 0.204 | 0.674 | 0.713 | 0.081 | 4.0 | 1.0 |
| table book x bucket30 | 280 | 0.119 | 0.393 | 0.356 | 0.049 | 0.0 | 3.0 |
| member LightGBM | 280 | 0.179 | 0.588 | 0.608 | 0.099 | - | - |
| member logistic | 280 | 0.196 | 0.647 | 0.655 | 0.080 | - | - |
| model committee (2 members) | 280 | 0.193 | 0.635 | 0.644 | 0.092 | 2.0 | 1.0 |
| random at same count | 280 | 0.114 | 0.376 | 0.314 | 0.074 | - | - |

**all test months** (16 months)
| method | flags | right | caught | target flagged | mean R of flagged | months won (right) | months won (R) |
|---|---|---|---|---|---|---|---|
| rule 3-min trail | 654 | 0.083 | 0.378 | 0.312 | 0.045 | 1.2 | 4.0 |
| table book x side | 654 | 0.155 | 0.708 | 0.766 | 0.076 | 5.9 | 1.0 |
| table book x bucket30 | 654 | 0.093 | 0.427 | 0.397 | 0.040 | 0.9 | 7.0 |
| member LightGBM | 654 | 0.151 | 0.692 | 0.664 | 0.079 | - | - |
| member logistic | 654 | 0.159 | 0.727 | 0.683 | 0.076 | - | - |
| model committee (2 members) | 654 | 0.161 | 0.734 | 0.683 | 0.073 | 7.9 | 4.0 |
| random at same count | 654 | 0.086 | 0.392 | 0.374 | 0.054 | - | - |

## Reading (plain; shipped-members arm, 6-month window; the 12-month window gives the same order)
- The 3-minute trail rule flags no better than a random draw of the same size in any session: right share all test months Asia 0.31 (random 0.30), NY AM 0.31 (0.29), NY PM 0.27 (0.27), London 0.08 (0.09); it wins 0 to 1 of 22 months on right share.
- The model committee beats the rule in every session and beats the plain (book, side) table in most: all test months, right share committee / (book, side) table / rule: Asia 0.61 / 0.59 / 0.31 (months won 14.5 / 8.5 / 0 of 23), NY AM 0.48 / 0.44 / 0.31 (10 / 6 / 0.5 of 22; the book x clock-bucket table 0.45 wins 5.5), NY PM 0.39 / 0.34 / 0.27 (18 / 4 / 0 of 22), London 0.17 / 0.16 / 0.08 (11.2 / 9.2 / 1.2 of 22). Last six test months: Asia 0.73 / 0.71 / 0.37 (6 / 2 / 0 of 8), NY AM 0.48 / 0.48 / 0.35 (committee and the (book, side) table level; tables win 4 and 1 months, the committee 2), NY PM 0.43 / 0.37 / 0.28 (7 of 7), London 0.19 / 0.21 / 0.11 (the (book, side) table wins 5 of 7, the committee 1).
- So the machine model is better than the rule in every session, and better than the plain table by +0.02 to +0.05 right share over the whole history (Asia +0.02, NY AM +0.04, NY PM +0.05, London +0.01), about equal to it in NY AM and London in the last six test months. The edge over the table is small and the table's choice of cell is itself a model of the books.
- In R of the flagged trades (mean bare_R of the flagged; lower = the flags removed worse trades) the advantage is small and mixed: Asia last six test months committee -0.06, table -0.00, rule +0.12, random +0.05; all months committee 0.03, table 0.06, rule 0.03: months won on R are spread (committee 7 of 23 on Asia). The right share (full stops avoided) is where the model separates; the R gain per flag is a fraction of it because the full stops cost about 1 R while the flags also remove some winners.
- Caught (share of all full stops flagged) at the rule's count: committee 0.32-0.77 depending on how many entries the rule flags, rule 0.16-0.49.
- Not done yet: the model families that passed the sweep and the mixed committee (v2), other seeds, a bootstrap of the months (22 months is thin: a difference of 0.02 is within the month-to-month spread).
