# ENTRY_TEMPORAL_LONDON_NYPM_EXNYPM_v1: London and NY PM entry model vs the 3-minute rule, later-dates (temporal) split (EX-NYPM, 15 Dec 2026)

Own code (entry_temporal.py, box 1 /mnt/l2/l2vast/_exnypm_box1/), EX-GATE's ENTRY_MODEL_TABLE_{LONDON,NYPM}_v2, label lab_full_stop (bare trade ends at its original stop), rule flag = the 3-minute trail (not searched). Model = mean of LightGBM (250 trees, leaf 8, rate 0.03) and logistic (C 0.05), pack settings; inputs = the pack input list present in the table (London 73, NY PM 76). Split: train on entries before the table's temporal date (bydate_test = 0), test on entries after; model rows read on the SAME test entries as the rule. Rows: the rule; the model at the rule's exact count (top-k of raw scores); the model at three dial lines set at 14 / 10 / 6 flags per 100 on an inner out-of-fold of the TRAINING period only (no look at the test period). (a) full-stop share of flagged + 80% Wilson lower, (b) share of all full stops caught, (c) target trades flagged. Model beats the rule only if better on (a) and (b) and not worse on (c). 1 family pair tried (trees + logistic mean). Last six months = entries from 2026-06-14 (all inside the test period).

## London: 73 inputs; train rows 1,712, test rows 1,088, test starts 2026-03-03; lines dial 14 per 100 0.132, dial 10 per 100 0.167, dial 6 per 100 0.246

### London, all books, test period (1088 entries, base full-stop rate 0.093)

| row | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|
| RULE (3-minute trail) | 360 (33.1) | 0.097 | 0.079 | 0.347 | 74 / 246 | 0.301 |
| MODEL at the rule count (top-360) | 360 (33.1) | 0.206 | 0.180 | 0.733 | 171 / 246 | 0.695 |
| MODEL dial 14 per 100 (line 0.132 from the training period) | 207 (19.0) | 0.217 | 0.183 | 0.446 | 118 / 246 | 0.480 |
| MODEL dial 10 per 100 (line 0.167 from the training period) | 141 (13.0) | 0.241 | 0.198 | 0.337 | 78 / 246 | 0.317 |
| MODEL dial 6 per 100 (line 0.246 from the training period) | 57 (5.2) | 0.211 | 0.150 | 0.119 | 40 / 246 | 0.163 |

Test at the rule's count: (a) 0.206 vs 0.097; (b) 0.733 vs 0.347; (c) 0.695 vs 0.301: the model does NOT beat the rule.

### London, all books, test period, last six months (594 entries, base full-stop rate 0.096)

| row | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|
| RULE (3-minute trail) | 201 (33.8) | 0.085 | 0.063 | 0.298 | 35 / 130 | 0.269 |
| MODEL at the rule count (top-201) | 201 (33.8) | 0.204 | 0.170 | 0.719 | 90 / 130 | 0.692 |
| MODEL dial 14 per 100 (line 0.132 from the training period) | 96 (16.2) | 0.177 | 0.133 | 0.298 | 56 / 130 | 0.431 |
| MODEL dial 10 per 100 (line 0.167 from the training period) | 63 (10.6) | 0.190 | 0.135 | 0.211 | 38 / 130 | 0.292 |
| MODEL dial 6 per 100 (line 0.246 from the training period) | 17 (2.9) | 0.118 | 0.050 | 0.035 | 13 / 130 | 0.100 |

Test at the rule's count: (a) 0.204 vs 0.085; (b) 0.719 vs 0.298; (c) 0.692 vs 0.269: the model does NOT beat the rule.

### London, non-fade books, test period (1088 entries, base full-stop rate 0.093)

| row | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|
| RULE (3-minute trail) | 360 (33.1) | 0.097 | 0.079 | 0.347 | 74 / 246 | 0.301 |
| MODEL at the rule count (top-360) | 360 (33.1) | 0.206 | 0.180 | 0.733 | 171 / 246 | 0.695 |
| MODEL dial 14 per 100 (line 0.132 from the training period) | 207 (19.0) | 0.217 | 0.183 | 0.446 | 118 / 246 | 0.480 |
| MODEL dial 10 per 100 (line 0.167 from the training period) | 141 (13.0) | 0.241 | 0.198 | 0.337 | 78 / 246 | 0.317 |
| MODEL dial 6 per 100 (line 0.246 from the training period) | 57 (5.2) | 0.211 | 0.150 | 0.119 | 40 / 246 | 0.163 |

Test at the rule's count: (a) 0.206 vs 0.097; (b) 0.733 vs 0.347; (c) 0.695 vs 0.301: the model does NOT beat the rule.

### London, non-fade books, test period, last six months (594 entries, base full-stop rate 0.096)

| row | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|
| RULE (3-minute trail) | 201 (33.8) | 0.085 | 0.063 | 0.298 | 35 / 130 | 0.269 |
| MODEL at the rule count (top-201) | 201 (33.8) | 0.204 | 0.170 | 0.719 | 90 / 130 | 0.692 |
| MODEL dial 14 per 100 (line 0.132 from the training period) | 96 (16.2) | 0.177 | 0.133 | 0.298 | 56 / 130 | 0.431 |
| MODEL dial 10 per 100 (line 0.167 from the training period) | 63 (10.6) | 0.190 | 0.135 | 0.211 | 38 / 130 | 0.292 |
| MODEL dial 6 per 100 (line 0.246 from the training period) | 17 (2.9) | 0.118 | 0.050 | 0.035 | 13 / 130 | 0.100 |

Test at the rule's count: (a) 0.204 vs 0.085; (b) 0.719 vs 0.298; (c) 0.692 vs 0.269: the model does NOT beat the rule.

## NY PM: 76 inputs; train rows 1,605, test rows 1,009, test starts 2025-12-16; lines dial 14 per 100 0.415, dial 10 per 100 0.456, dial 6 per 100 0.503

### NY PM, all books, test period (1009 entries, base full-stop rate 0.300)

| row | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|
| RULE (3-minute trail) | 504 (50.0) | 0.276 | 0.251 | 0.459 | 137 / 299 | 0.458 |
| MODEL at the rule count (top-504) | 504 (50.0) | 0.433 | 0.405 | 0.719 | 207 / 299 | 0.692 |
| MODEL dial 14 per 100 (line 0.415 from the training period) | 295 (29.2) | 0.471 | 0.434 | 0.459 | 126 / 299 | 0.421 |
| MODEL dial 10 per 100 (line 0.456 from the training period) | 225 (22.3) | 0.480 | 0.438 | 0.356 | 102 / 299 | 0.341 |
| MODEL dial 6 per 100 (line 0.503 from the training period) | 153 (15.2) | 0.471 | 0.419 | 0.238 | 68 / 299 | 0.227 |

Test at the rule's count: (a) 0.433 vs 0.276; (b) 0.719 vs 0.459; (c) 0.692 vs 0.458: the model does NOT beat the rule.

### NY PM, all books, test period, last six months (457 entries, base full-stop rate 0.293)

| row | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|
| RULE (3-minute trail) | 240 (52.5) | 0.263 | 0.228 | 0.470 | 72 / 151 | 0.477 |
| MODEL at the rule count (top-240) | 240 (52.5) | 0.412 | 0.373 | 0.739 | 107 / 151 | 0.709 |
| MODEL dial 14 per 100 (line 0.415 from the training period) | 161 (35.2) | 0.435 | 0.386 | 0.522 | 73 / 151 | 0.483 |
| MODEL dial 10 per 100 (line 0.456 from the training period) | 126 (27.6) | 0.452 | 0.397 | 0.425 | 62 / 151 | 0.411 |
| MODEL dial 6 per 100 (line 0.503 from the training period) | 88 (19.3) | 0.489 | 0.421 | 0.321 | 40 / 151 | 0.265 |

Test at the rule's count: (a) 0.412 vs 0.263; (b) 0.739 vs 0.470; (c) 0.709 vs 0.477: the model does NOT beat the rule.

### NY PM, non-fade books, test period (637 entries, base full-stop rate 0.273)

| row | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|
| RULE (3-minute trail) | 329 (51.6) | 0.255 | 0.226 | 0.483 | 58 / 144 | 0.403 |
| MODEL at the rule count (top-329) | 329 (51.6) | 0.438 | 0.403 | 0.828 | 120 / 144 | 0.833 |
| MODEL dial 14 per 100 (line 0.415 from the training period) | 176 (27.6) | 0.449 | 0.402 | 0.454 | 72 / 144 | 0.500 |
| MODEL dial 10 per 100 (line 0.456 from the training period) | 123 (19.3) | 0.455 | 0.399 | 0.322 | 55 / 144 | 0.382 |
| MODEL dial 6 per 100 (line 0.503 from the training period) | 82 (12.9) | 0.451 | 0.382 | 0.213 | 34 / 144 | 0.236 |

Test at the rule's count: (a) 0.438 vs 0.255; (b) 0.828 vs 0.483; (c) 0.833 vs 0.403: the model does NOT beat the rule.

### NY PM, non-fade books, test period, last six months (285 entries, base full-stop rate 0.267)

| row | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|
| RULE (3-minute trail) | 158 (55.4) | 0.259 | 0.217 | 0.539 | 35 / 75 | 0.467 |
| MODEL at the rule count (top-158) | 158 (55.4) | 0.392 | 0.344 | 0.816 | 63 / 75 | 0.840 |
| MODEL dial 14 per 100 (line 0.415 from the training period) | 94 (33.0) | 0.415 | 0.352 | 0.513 | 42 / 75 | 0.560 |
| MODEL dial 10 per 100 (line 0.456 from the training period) | 67 (23.5) | 0.448 | 0.372 | 0.395 | 33 / 75 | 0.440 |
| MODEL dial 6 per 100 (line 0.503 from the training period) | 44 (15.4) | 0.477 | 0.383 | 0.276 | 20 / 75 | 0.267 |

Test at the rule's count: (a) 0.392 vs 0.259; (b) 0.816 vs 0.539; (c) 0.840 vs 0.467: the model does NOT beat the rule.

