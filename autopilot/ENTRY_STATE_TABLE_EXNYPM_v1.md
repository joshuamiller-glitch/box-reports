# ENTRY_STATE_TABLE_EXNYPM_v1: the simplest entry rule: a (book, side) table (EX-NYPM, 15 Dec 2026; research only, no profit tables)

What this is: no model. For each session a plain table with one row per book x side: how often that cell ends at the full stop, how often at the target, and a one-line rule 'skip (or halve) the entry if the cell's training full-stop share is above X'. It is the state-only reference of the residual and entry pages made visible, for Josh to put next to the model. Data: EX-GATE's ENTRY_MODEL_TABLE_{NYAM,NYPM,LONDON,ASIA}_v2 (bare-replay label lab_full_stop = ends at its original stop; lab_target = ends at target). Training = entries before the table's temporal date (NY AM 2026-02-19, NY PM 2025-12-16, London 2026-03-03, Asia 2026-03-30), test = entries after; last six months = entries from 2026-06-14. 'train FS' is what the rule reads (a cell needs >= 30 training entries to act); the test columns are what happened afterwards. Fade books (draft list) are marked in the book name with (fade). The 3-minute trail rule is the other simple rule: shown per session for comparison (flags per 100, right, caught, target share on the same test entries).

## NY AM: 4246 entries (1611 in the test period, 881 in the last six months); overall full-stop share 0.281, target share 0.405

| cell (book, side) | entries | full-stop share (all) | target share (all) | train entries | train FS | test entries | test FS | test target | last-6-months entries | last-6m FS | last-6m target |
|---|---|---|---|---|---|---|---|---|---|---|---|
| NY-OFI short | 194 | 0.629 | 0.000 | 126 | 0.603 | 68 | 0.676 | 0.000 | 43 | 0.628 | 0.000 |
| NY-OFI long | 363 | 0.510 | 0.000 | 257 | 0.467 | 106 | 0.613 | 0.000 | 50 | 0.620 | 0.000 |
| NY-NODE (fade) long | 199 | 0.437 | 0.000 | 142 | 0.394 | 57 | 0.544 | 0.000 | 29 | 0.552 | 0.000 |
| NY-NODE (fade) short | 258 | 0.426 | 0.000 | 181 | 0.354 | 77 | 0.597 | 0.000 | 47 | 0.574 | 0.000 |
| NY-EMA short | 113 | 0.301 | 0.619 | 20 | 0.350 | 93 | 0.290 | 0.634 | 52 | 0.250 | 0.673 |
| NY-FIB (fade) short | 464 | 0.300 | 0.384 | 325 | 0.274 | 139 | 0.360 | 0.439 | 86 | 0.326 | 0.442 |
| NY-FIB (fade) long | 388 | 0.276 | 0.356 | 237 | 0.257 | 151 | 0.305 | 0.411 | 77 | 0.325 | 0.403 |
| NY-EMA long | 116 | 0.241 | 0.690 | 20 | 0.250 | 96 | 0.240 | 0.708 | 53 | 0.245 | 0.679 |
| konma04 long | 492 | 0.252 | 0.520 | 319 | 0.232 | 173 | 0.289 | 0.578 | 86 | 0.302 | 0.523 |
| konma04 short | 572 | 0.236 | 0.577 | 384 | 0.201 | 188 | 0.309 | 0.596 | 115 | 0.339 | 0.600 |
| NY-BOLL (fade) long | 240 | 0.129 | 0.525 | 46 | 0.152 | 194 | 0.124 | 0.521 | 97 | 0.113 | 0.515 |
| konmc01 long | 223 | 0.148 | 0.592 | 152 | 0.138 | 71 | 0.169 | 0.634 | 38 | 0.211 | 0.605 |
| konmc01 short | 192 | 0.125 | 0.615 | 130 | 0.085 | 62 | 0.210 | 0.629 | 33 | 0.273 | 0.606 |
| KO-NK2 short | 203 | 0.074 | 0.650 | 148 | 0.068 | 55 | 0.091 | 0.727 | 28 | 0.071 | 0.750 |
| KO-NK2 long | 229 | 0.087 | 0.690 | 148 | 0.054 | 81 | 0.148 | 0.753 | 47 | 0.234 | 0.660 |

Rule "flag the cell if train FS > X" (cells with >= 30 training entries), read on the TEST entries; right = full-stop share of flagged; caught = share of all test full stops flagged; target = share of test target trades flagged; floor = 5 per 100 test entries.

| X | cells flagged | test entries flagged (per 100) | right (Wilson 80% lower) | caught | target trades flagged | last six months: flagged per 100 / right | meets the 5-per-100 floor |
|---|---|---|---|---|---|---|---|
| 0.25 | 6 | 598 (37.1) | 0.475 (0.449) | 0.559 | 123 of 748 (0.164) | 37.7 / 0.464 | yes |
| 0.30 | 4 | 308 (19.1) | 0.610 (0.574) | 0.370 | 0 of 748 (0.000) | 19.2 / 0.598 | yes |
| 0.35 | 4 | 308 (19.1) | 0.610 (0.574) | 0.370 | 0 of 748 (0.000) | 19.2 / 0.598 | yes |
| 0.40 | 2 | 174 (10.8) | 0.638 (0.590) | 0.219 | 0 of 748 (0.000) | 10.6 / 0.624 | yes |
| 0.50 | 1 | 68 (4.2) | 0.676 (0.600) | 0.091 | 0 of 748 (0.000) | 4.9 / 0.628 | NO |

The 3-minute rule on the same test entries: flags 385 (23.9 per 100), right 0.369, caught 0.280, target trades flagged 174 of 748.

## NY PM: 2614 entries (1009 in the test period, 457 in the last six months); overall full-stop share 0.264, target share 0.257

| cell (book, side) | entries | full-stop share (all) | target share (all) | train entries | train FS | test entries | test FS | test target | last-6-months entries | last-6m FS | last-6m target |
|---|---|---|---|---|---|---|---|---|---|---|---|
| KO-NPA04 long | 388 | 0.371 | 0.459 | 231 | 0.351 | 157 | 0.401 | 0.471 | 69 | 0.406 | 0.536 |
| KO-NPA04 short | 390 | 0.326 | 0.459 | 258 | 0.306 | 132 | 0.364 | 0.530 | 70 | 0.343 | 0.543 |
| NP-DELTA (fade) long | 508 | 0.319 | 0.368 | 311 | 0.302 | 197 | 0.345 | 0.406 | 81 | 0.358 | 0.407 |
| NP-DELTA (fade) short | 383 | 0.311 | 0.337 | 208 | 0.279 | 175 | 0.349 | 0.429 | 91 | 0.319 | 0.473 |
| NP-DOW long | 318 | 0.261 | 0.000 | 204 | 0.221 | 114 | 0.333 | 0.000 | 41 | 0.293 | 0.000 |
| NP-DOW short | 289 | 0.187 | 0.000 | 181 | 0.160 | 108 | 0.231 | 0.000 | 51 | 0.235 | 0.000 |
| NP-BOND short | 167 | 0.000 | 0.000 | 97 | 0.000 | 70 | 0.000 | 0.000 | 32 | 0.000 | 0.000 |
| NP-BOND long | 171 | 0.000 | 0.000 | 115 | 0.000 | 56 | 0.000 | 0.000 | 22 | 0.000 | 0.000 |

Rule "flag the cell if train FS > X" (cells with >= 30 training entries), read on the TEST entries; right = full-stop share of flagged; caught = share of all test full stops flagged; target = share of test target trades flagged; floor = 5 per 100 test entries.

| X | cells flagged | test entries flagged (per 100) | right (Wilson 80% lower) | caught | target trades flagged | last six months: flagged per 100 / right | meets the 5-per-100 floor |
|---|---|---|---|---|---|---|---|
| 0.25 | 4 | 661 (65.5) | 0.363 (0.339) | 0.792 | 299 of 299 (1.000) | 68.1 / 0.354 | yes |
| 0.30 | 3 | 486 (48.2) | 0.368 (0.341) | 0.591 | 224 of 299 (0.749) | 48.1 / 0.368 | yes |
| 0.35 | 1 | 157 (15.6) | 0.401 (0.352) | 0.208 | 74 of 299 (0.247) | 15.1 / 0.406 | yes |
| 0.40 | 0 | 0 (0.0) | - | 0.000 | 0 of 299 (0.000) | 0.0 / - | NO |
| 0.50 | 0 | 0 (0.0) | - | 0.000 | 0 of 299 (0.000) | 0.0 / - | NO |

The 3-minute rule on the same test entries: flags 504 (50.0 per 100), right 0.276, caught 0.459, target trades flagged 137 of 299.

## London: 2800 entries (1088 in the test period, 594 in the last six months); overall full-stop share 0.079, target share 0.200

| cell (book, side) | entries | full-stop share (all) | target share (all) | train entries | train FS | test entries | test FS | test target | last-6-months entries | last-6m FS | last-6m target |
|---|---|---|---|---|---|---|---|---|---|---|---|
| kolnb09 short | 306 | 0.222 | 0.552 | 190 | 0.195 | 116 | 0.267 | 0.595 | 58 | 0.241 | 0.603 |
| kolnb09 long | 415 | 0.190 | 0.475 | 277 | 0.159 | 138 | 0.254 | 0.594 | 73 | 0.329 | 0.534 |
| LO-CRUDE long | 421 | 0.043 | 0.245 | 260 | 0.050 | 161 | 0.031 | 0.298 | 93 | 0.043 | 0.312 |
| LO-BOND long | 660 | 0.036 | 0.000 | 388 | 0.036 | 272 | 0.037 | 0.000 | 154 | 0.032 | 0.000 |
| LO-CRUDE short | 359 | 0.042 | 0.251 | 215 | 0.023 | 144 | 0.069 | 0.326 | 81 | 0.049 | 0.333 |
| LO-BOND short | 639 | 0.025 | 0.000 | 382 | 0.016 | 257 | 0.039 | 0.000 | 135 | 0.044 | 0.000 |

Rule "flag the cell if train FS > X" (cells with >= 30 training entries), read on the TEST entries; right = full-stop share of flagged; caught = share of all test full stops flagged; target = share of test target trades flagged; floor = 5 per 100 test entries.

| X | cells flagged | test entries flagged (per 100) | right (Wilson 80% lower) | caught | target trades flagged | last six months: flagged per 100 / right | meets the 5-per-100 floor |
|---|---|---|---|---|---|---|---|
| 0.25 | 0 | 0 (0.0) | - | 0.000 | 0 of 246 (0.000) | 0.0 / - | NO |
| 0.30 | 0 | 0 (0.0) | - | 0.000 | 0 of 246 (0.000) | 0.0 / - | NO |
| 0.35 | 0 | 0 (0.0) | - | 0.000 | 0 of 246 (0.000) | 0.0 / - | NO |
| 0.40 | 0 | 0 (0.0) | - | 0.000 | 0 of 246 (0.000) | 0.0 / - | NO |
| 0.50 | 0 | 0 (0.0) | - | 0.000 | 0 of 246 (0.000) | 0.0 / - | NO |

The 3-minute rule on the same test entries: flags 360 (33.1 per 100), right 0.097, caught 0.347, target trades flagged 74 of 246.

## Asia: 5691 entries (2094 in the test period, 1446 in the last six months); overall full-stop share 0.232, target share 0.134

| cell (book, side) | entries | full-stop share (all) | target share (all) | train entries | train FS | test entries | test FS | test target | last-6-months entries | last-6m FS | last-6m target |
|---|---|---|---|---|---|---|---|---|---|---|---|
| KO-FIB (fade) long | 509 | 0.554 | 0.081 | 345 | 0.504 | 164 | 0.659 | 0.104 | 116 | 0.716 | 0.086 |
| KO-FIB (fade) short | 496 | 0.542 | 0.123 | 333 | 0.465 | 163 | 0.699 | 0.184 | 112 | 0.714 | 0.170 |
| AS-FADE (fade) long | 821 | 0.223 | 0.150 | 463 | 0.186 | 358 | 0.271 | 0.193 | 253 | 0.296 | 0.190 |
| AS-PNF (fade) short | 415 | 0.270 | 0.000 | 275 | 0.185 | 140 | 0.436 | 0.000 | 101 | 0.465 | 0.000 |
| AS-PNF (fade) long | 422 | 0.230 | 0.000 | 271 | 0.155 | 151 | 0.364 | 0.000 | 105 | 0.362 | 0.000 |
| KO-FADE (fade) long | 155 | 0.213 | 0.090 | 99 | 0.152 | 56 | 0.321 | 0.161 | 43 | 0.349 | 0.140 |
| AS-FADE (fade) short | 856 | 0.193 | 0.146 | 501 | 0.150 | 355 | 0.254 | 0.183 | 241 | 0.270 | 0.178 |
| KO-V3B16 short | 155 | 0.194 | 0.297 | 114 | 0.140 | 41 | 0.341 | 0.439 | 29 | 0.276 | 0.483 |
| KO-FADE (fade) short | 163 | 0.190 | 0.135 | 111 | 0.090 | 52 | 0.404 | 0.250 | 34 | 0.382 | 0.235 |
| AS-RSI (fade) short | 181 | 0.116 | 0.166 | 122 | 0.082 | 59 | 0.186 | 0.186 | 40 | 0.175 | 0.250 |
| KO-RVWB (fade) short | 538 | 0.069 | 0.284 | 319 | 0.050 | 219 | 0.096 | 0.365 | 161 | 0.081 | 0.360 |
| KO-V3B16 long | 203 | 0.089 | 0.153 | 156 | 0.045 | 47 | 0.234 | 0.298 | 32 | 0.281 | 0.281 |
| AS-RSI (fade) long | 238 | 0.076 | 0.067 | 150 | 0.040 | 88 | 0.136 | 0.068 | 58 | 0.172 | 0.052 |
| KO-RVWB (fade) long | 539 | 0.050 | 0.191 | 338 | 0.033 | 201 | 0.080 | 0.244 | 121 | 0.099 | 0.240 |

Rule "flag the cell if train FS > X" (cells with >= 30 training entries), read on the TEST entries; right = full-stop share of flagged; caught = share of all test full stops flagged; target = share of test target trades flagged; floor = 5 per 100 test entries.

| X | cells flagged | test entries flagged (per 100) | right (Wilson 80% lower) | caught | target trades flagged | last six months: flagged per 100 / right | meets the 5-per-100 floor |
|---|---|---|---|---|---|---|---|
| 0.25 | 2 | 327 (15.6) | 0.679 (0.645) | 0.342 | 47 of 381 (0.123) | 15.8 / 0.715 | yes |
| 0.30 | 2 | 327 (15.6) | 0.679 (0.645) | 0.342 | 47 of 381 (0.123) | 15.8 / 0.715 | yes |
| 0.35 | 2 | 327 (15.6) | 0.679 (0.645) | 0.342 | 47 of 381 (0.123) | 15.8 / 0.715 | yes |
| 0.40 | 2 | 327 (15.6) | 0.679 (0.645) | 0.342 | 47 of 381 (0.123) | 15.8 / 0.715 | yes |
| 0.50 | 1 | 164 (7.8) | 0.659 (0.610) | 0.166 | 17 of 381 (0.045) | 8.0 / 0.716 | yes |

The 3-minute rule on the same test entries: flags 296 (14.1 per 100), right 0.345, caught 0.157, target trades flagged 57 of 381.

## Reading

The table is the baseline the model has to beat: at the X where the table acts about as often as the model dial (5-15 per 100), compare its right and caught with the model rows on ENTRY_TEMPORAL_LONDON_NYPM / ENTRY_RESIDUAL pages. A cell is a book and a direction; its full-stop share is a base rate learned from the training months, nothing about the entry second. No cell acts when its training share does not clear X; with X above the session base rate only the worst cells act, so the acts-per-100 column shows which X meets the floor.

## Two cautions on reading the target column

(1) Books that have no target (NY-OFI in NY AM) can never be a target trade, so any X that flags only those cells shows 0 target trades flagged by construction: the (c) column of the state table is not comparable with a model's for those cells; compare right and caught only. (2) London's overall full-stop share is 0.079 (the cells are all below 0.25): the state table never acts there; NY PM's cells clear 0.30 on 48 per 100 entries (the three-cell version flags half of all entries at right 0.37), so its useful X is 0.35 (15.6 per 100, right 0.40, caught 0.21). NY AM at X = 0.30-0.35 acts on 19 per 100 at right 0.61 (Wilson 80% lower 0.57), at X = 0.40 on 10.8 per 100 at 0.64; Asia at X = 0.30-0.40 acts on 15.6 per 100 at right 0.68 (KO-FIB cells). Compare with the model rows in ENTRY_TEMPORAL_LONDON_NYPM_EXNYPM_v1.md and the Asia / NY AM pages: at similar flag rates the table's right is the same as the model's on NY AM and Asia, which is what the residual pages found.
