# NYAM_ENTRY_S6S9_DROPONE_EXNYPM_v1: NY AM entry model WITH vs WITHOUT S6-S9 (EX-NYPM, 15 Dec 2026)

Question: S6_flow30, S7_flow60, S8_flow300 were copies of side (seller flag 83 vs 65) and S6-S9 are 0.0 for entries after 2026-10-11 in the training table. Does the NY AM entry model (bundle_entry_NYAM_v1r: LightGBM + logistic, mean of the two raw probabilities, same 77 inputs, 250 trees leaf 8 / C 0.05 as the pack builder) change when the 4 inputs (S6, S7, S8, S9) are dropped? Non-fade books only, 2,697 entries, label lab_full_stop. Folds: (1) entry-month folds (5, pooled out-of-fold), lines = the 14 / 10 / 6 flags per 100 quantiles of the pooled out-of-fold odds (LOW / MEDIUM / HIGH, the pack dial rule); (2) temporal: train before 2026-02-19, test after, lines = same quantiles of an inner out-of-fold on the training rows only. Odds here are the mean of the raw members (the pack applies an isotonic map that is monotone: same ranking; lines are set on the raw mean). Columns: (a) full-stop share of flagged, (b) share of all full stops flagged, (c) target trades flagged / all and share. 2 variants x 2 fold types tried.

## WITH S6-S9 | entry-month folds (5, pooled out-of-fold)

lines (LOW / MEDIUM / HIGH): 0.514 / 0.570 / 0.644

### pooled

| row | entries | flagged | per 100 | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|---|---|
| RULE (3-minute trail) | 2697 | 802 | 29.7 | 0.302 | 0.281 | 0.336 | 348 / 1276 | 0.273 |
| MODEL at the rule count (top-802) | 2697 | 802 | 29.7 | 0.490 | 0.467 | 0.546 | 210 / 1276 | 0.165 |
| MODEL dial LOW (line 0.514) | 2697 | 378 | 14.0 | 0.603 | 0.571 | 0.317 | 30 / 1276 | 0.024 |
| MODEL dial MEDIUM (line 0.570) | 2697 | 270 | 10.0 | 0.626 | 0.588 | 0.235 | 12 / 1276 | 0.009 |
| MODEL dial HIGH (line 0.644) | 2697 | 162 | 6.0 | 0.654 | 0.605 | 0.147 | 5 / 1276 | 0.004 |

### last six months

| row | entries | flagged | per 100 | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|---|---|
| RULE (3-minute trail) | 545 | 163 | 29.9 | 0.368 | 0.321 | 0.335 | 79 / 280 | 0.282 |
| MODEL at the rule count (top-163) | 545 | 163 | 29.9 | 0.521 | 0.471 | 0.475 | 46 / 280 | 0.164 |
| MODEL dial LOW (line 0.514) | 545 | 91 | 16.7 | 0.593 | 0.526 | 0.302 | 12 / 280 | 0.043 |
| MODEL dial MEDIUM (line 0.570) | 545 | 62 | 11.4 | 0.661 | 0.581 | 0.229 | 2 / 280 | 0.007 |
| MODEL dial HIGH (line 0.644) | 545 | 38 | 7.0 | 0.658 | 0.555 | 0.140 | 0 / 280 | 0.000 |

## WITH S6-S9 | temporal (train before 2026-02-19, test after)

lines (LOW / MEDIUM / HIGH): 0.495 / 0.562 / 0.632

### test period

| row | entries | flagged | per 100 | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|---|---|
| RULE (3-minute trail) | 993 | 290 | 29.2 | 0.334 | 0.300 | 0.312 | 144 / 524 | 0.275 |
| MODEL at the rule count (top-290) | 993 | 290 | 29.2 | 0.507 | 0.469 | 0.473 | 94 / 524 | 0.179 |
| MODEL dial LOW (line 0.495) | 993 | 204 | 20.5 | 0.574 | 0.529 | 0.376 | 43 / 524 | 0.082 |
| MODEL dial MEDIUM (line 0.562) | 993 | 146 | 14.7 | 0.637 | 0.585 | 0.299 | 18 / 524 | 0.034 |
| MODEL dial HIGH (line 0.632) | 993 | 94 | 9.5 | 0.691 | 0.628 | 0.209 | 5 / 524 | 0.010 |

### test period, last six months

| row | entries | flagged | per 100 | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|---|---|
| RULE (3-minute trail) | 545 | 163 | 29.9 | 0.368 | 0.321 | 0.335 | 79 / 280 | 0.282 |
| MODEL at the rule count (top-163) | 545 | 163 | 29.9 | 0.515 | 0.465 | 0.469 | 51 / 280 | 0.182 |
| MODEL dial LOW (line 0.495) | 545 | 109 | 20.0 | 0.578 | 0.517 | 0.352 | 21 / 280 | 0.075 |
| MODEL dial MEDIUM (line 0.562) | 545 | 76 | 13.9 | 0.605 | 0.532 | 0.257 | 10 / 280 | 0.036 |
| MODEL dial HIGH (line 0.632) | 545 | 51 | 9.4 | 0.647 | 0.558 | 0.184 | 3 / 280 | 0.011 |

## WITHOUT S6-S9 | entry-month folds (5, pooled out-of-fold)

lines (LOW / MEDIUM / HIGH): 0.518 / 0.578 / 0.646

### pooled

| row | entries | flagged | per 100 | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|---|---|
| RULE (3-minute trail) | 2697 | 802 | 29.7 | 0.302 | 0.281 | 0.336 | 348 / 1276 | 0.273 |
| MODEL at the rule count (top-802) | 2697 | 802 | 29.7 | 0.495 | 0.472 | 0.551 | 211 / 1276 | 0.165 |
| MODEL dial LOW (line 0.518) | 2697 | 378 | 14.0 | 0.598 | 0.565 | 0.314 | 30 / 1276 | 0.024 |
| MODEL dial MEDIUM (line 0.578) | 2697 | 270 | 10.0 | 0.637 | 0.599 | 0.239 | 11 / 1276 | 0.009 |
| MODEL dial HIGH (line 0.646) | 2697 | 162 | 6.0 | 0.673 | 0.624 | 0.151 | 5 / 1276 | 0.004 |

### last six months

| row | entries | flagged | per 100 | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|---|---|
| RULE (3-minute trail) | 545 | 163 | 29.9 | 0.368 | 0.321 | 0.335 | 79 / 280 | 0.282 |
| MODEL at the rule count (top-163) | 545 | 163 | 29.9 | 0.503 | 0.453 | 0.458 | 49 / 280 | 0.175 |
| MODEL dial LOW (line 0.518) | 545 | 92 | 16.9 | 0.543 | 0.477 | 0.279 | 15 / 280 | 0.054 |
| MODEL dial MEDIUM (line 0.578) | 545 | 65 | 11.9 | 0.662 | 0.583 | 0.240 | 2 / 280 | 0.007 |
| MODEL dial HIGH (line 0.646) | 545 | 37 | 6.8 | 0.649 | 0.544 | 0.134 | 0 / 280 | 0.000 |

## WITHOUT S6-S9 | temporal (train before 2026-02-19, test after)

lines (LOW / MEDIUM / HIGH): 0.501 / 0.562 / 0.629

### test period

| row | entries | flagged | per 100 | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|---|---|
| RULE (3-minute trail) | 993 | 290 | 29.2 | 0.334 | 0.300 | 0.312 | 144 / 524 | 0.275 |
| MODEL at the rule count (top-290) | 993 | 290 | 29.2 | 0.503 | 0.466 | 0.469 | 93 / 524 | 0.177 |
| MODEL dial LOW (line 0.501) | 993 | 191 | 19.2 | 0.592 | 0.545 | 0.363 | 37 / 524 | 0.071 |
| MODEL dial MEDIUM (line 0.562) | 993 | 144 | 14.5 | 0.639 | 0.586 | 0.296 | 19 / 524 | 0.036 |
| MODEL dial HIGH (line 0.629) | 993 | 95 | 9.6 | 0.674 | 0.610 | 0.206 | 6 / 524 | 0.011 |

### test period, last six months

| row | entries | flagged | per 100 | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|---|---|
| RULE (3-minute trail) | 545 | 163 | 29.9 | 0.368 | 0.321 | 0.335 | 79 / 280 | 0.282 |
| MODEL at the rule count (top-163) | 545 | 163 | 29.9 | 0.509 | 0.459 | 0.464 | 50 / 280 | 0.179 |
| MODEL dial LOW (line 0.501) | 545 | 101 | 18.5 | 0.594 | 0.530 | 0.335 | 18 / 280 | 0.064 |
| MODEL dial MEDIUM (line 0.562) | 545 | 77 | 14.1 | 0.597 | 0.524 | 0.257 | 12 / 280 | 0.043 |
| MODEL dial HIGH (line 0.629) | 545 | 54 | 9.9 | 0.648 | 0.562 | 0.196 | 4 / 280 | 0.014 |

## Shipped v1r members scored with different S6-S8 / S9 values (all 2,697 non-fade entries; dial lines of the pack LOW 0.458 / MEDIUM 0.533 / HIGH 0.630 on the calibrated odds; "after 2026-10-11" slice = 83 entries; the shipped model saw these rows in training, so this is a shift test, not accuracy)

| S6-S9 fed as | mean odds | mean abs change vs stored | max abs change | LOW flags per 100 / MEDIUM / HIGH | after 2026-10-11: mean odds | LOW / MEDIUM / HIGH per 100 | entries whose LOW flag flips |
|---|---|---|---|---|---|---|---|
| as stored (table values: side-copy, 0.0 after 2026-10-11) | 0.2679 | 0.0000 | 0.000 | 15.6 / 13.4 / 7.6 | 0.3252 | 15.7 / 15.7 / 13.3 | 0 |
| S6-S8 = side, S9 as stored | 0.2679 | 0.0001 | 0.047 | 15.6 / 13.4 / 7.6 | 0.3267 | 15.7 / 15.7 / 13.3 | 0 |
| S6-S8 = 0.0 | 0.2685 | 0.0024 | 0.195 | 15.8 / 13.7 / 7.8 | 0.3252 | 15.7 / 15.7 / 13.3 | 6 |
| S6-S8 = NaN | 0.2705 | 0.0027 | 0.086 | 15.8 / 13.9 / 8.0 | 0.3282 | 15.7 / 15.7 / 13.3 | 7 |
| S6-S9 all 0.0 | 0.2677 | 0.0031 | 0.286 | 15.6 / 13.5 / 7.7 | 0.3252 | 15.7 / 15.7 / 13.3 | 11 |
| S6-S9 all NaN | 0.2707 | 0.0039 | 0.267 | 15.8 / 13.9 / 8.0 | 0.3289 | 15.7 / 15.7 / 13.3 | 8 |

NY PM: not run (no NY PM entry pack; the NY PM entry fits in JOB1 page read the same columns). Script: /tmp/rb/wb/nyam_s6s9_dropone.py (serverC), json /tmp/rb/wb/dropone_NYAM.json.
