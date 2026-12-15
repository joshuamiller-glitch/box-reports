# LONDON_NYPM_BOTH_WAYS_EXGATE_v1 (EX-GATE, 22:55Z; London and NY PM entry models, fade view and non-fade view, per book, on the extended tables; research only)
Tables: ENTRY_MODEL_TABLE_{LONDON,NYPM}_v4 (new end 2026-12-08, see ENTRY_TABLES_EXTENDED_EXGATE_v1.md). Per book: the 3-minute rule's own row first; FADE view = the pair (LightGBM + logistic, the NY AM pack's input list) trained on THAT BOOK ONLY; NON-FADE view = the same pair trained on the session's OTHER books (the book never seen); windows: (i) temporal lab = trained on lab entries before the session's cut date, tested on the later lab entries; (ii) NEVER-SEEN 2026-10-30 to 2026-12-09 = trained on all lab entries, tested on the added rows (only where the book has at least 20 added entries and 5 training full stops). At the rule's count and at 5 / 10 flags per 100; right shrunk k = 25 toward the book's base; (a) full-stop share of flagged, (b) share of all full stops caught, (c) target trades flagged. One fit per cell (seed 7); no intervals.
## Reading (period 'all'; last-six-months rows are in the table)
- LONDON: LO-BOND (base 0.038, 20 full stops in 527 test entries) and LO-CRUDE (base 0.050): there is almost nothing to flag; the rule's blocked entries stop out at 0.039 / 0.078 and the models at the rule's count at 0.059 / 0.047-0.094: no usable signal in either view. kolnb09 (base 0.257): the fade view is WORSE than the rule (0.225 against 0.247 at the rule's count; never-seen 0.286 against 0.571 on 24 entries), the non-fade view better (0.337 against 0.247; at 10 per 100 0.440, shrunk 0.348).
- NY PM: KO-NPA04: rule 0.339 (it blocks 40 per 100), fade view 0.400, non-fade view 0.452 at the rule's count, and 0.448 / 0.621 at 10 per 100 (shrunk 0.419 / 0.511): the non-fade view (other books' model) is the better one. NP-DELTA: rule 0.316 (blocks 47 per 100), fade view 0.460, non-fade 0.471 at the rule's count; at 10 per 100 0.595 / 0.541 (shrunk 0.495 / 0.463), c 0.097; never-seen (52 entries): rule 0.273, fade 0.455, non-fade 0.409. NP-DOW (no target; blocked 66 per 100): rule 0.303, both views 0.359; at 10 per 100 fade 0.636 (shrunk 0.447), non-fade 0.455. NP-BOND: no full stops: nothing to measure.
- Summary: the 'fade or non-fade' choice does not separate cleanly in either session; in NY PM the non-fade (other books) view is at least as good as the book's own model for KO-NPA04 and NP-DELTA at the rule's count; the book's own model is better for NP-DOW at 10 per 100. London has no entry signal worth a pack on these books. All cells are small (hits in the single digits at 5 per 100).
## Full table (csv: LONDON_NYPM_BOTH_WAYS_EXGATE_v1.csv)
| book | fold | period | view | row | entries | base | flags | per 100 | (a) full-stop share | shrunk k=25 | (b) caught | (c) target flagged |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| LO-BOND | temporal (lab, cut = bydate_test) | all | rule | 3-minute rule | 527 | 0.038 | 204 | 38.7 | 0.039 | 0.039 | 0.400 | 0.000 |
| LO-BOND | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at the rule count | 527 | 0.038 | 204 | 38.7 | 0.059 | 0.057 | 0.600 | 0.000 |
| LO-BOND | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at 5 per 100 | 527 | 0.038 | 26 | 4.9 | 0.115 | 0.077 | 0.150 | 0.000 |
| LO-BOND | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at 10 per 100 | 527 | 0.038 | 53 | 10.1 | 0.094 | 0.076 | 0.250 | 0.000 |
| LO-BOND | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at the rule count | 527 | 0.038 | 204 | 38.7 | 0.059 | 0.057 | 0.600 | 0.000 |
| LO-BOND | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at 5 per 100 | 527 | 0.038 | 26 | 4.9 | 0.115 | 0.077 | 0.150 | 0.000 |
| LO-BOND | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at 10 per 100 | 527 | 0.038 | 53 | 10.1 | 0.113 | 0.089 | 0.300 | 0.000 |
| LO-BOND | temporal (lab, cut = bydate_test) | last six months | rule | 3-minute rule | 287 | 0.038 | 117 | 40.8 | 0.034 | 0.035 | 0.364 | 0.000 |
| LO-BOND | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at the rule count | 287 | 0.038 | 117 | 40.8 | 0.043 | 0.042 | 0.455 | 0.000 |
| LO-BOND | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at 5 per 100 | 287 | 0.038 | 14 | 4.9 | 0.071 | 0.050 | 0.091 | 0.000 |
| LO-BOND | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at 10 per 100 | 287 | 0.038 | 29 | 10.1 | 0.069 | 0.055 | 0.182 | 0.000 |
| LO-BOND | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at the rule count | 287 | 0.038 | 117 | 40.8 | 0.060 | 0.056 | 0.636 | 0.000 |
| LO-BOND | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at 5 per 100 | 287 | 0.038 | 14 | 4.9 | 0.071 | 0.050 | 0.091 | 0.000 |
| LO-BOND | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at 10 per 100 | 287 | 0.038 | 29 | 10.1 | 0.103 | 0.073 | 0.273 | 0.000 |
| LO-CRUDE | temporal (lab, cut = bydate_test) | all | rule | 3-minute rule | 303 | 0.050 | 64 | 21.1 | 0.078 | 0.070 | 0.333 | 0.189 |
| LO-CRUDE | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at the rule count | 303 | 0.050 | 64 | 21.1 | 0.047 | 0.048 | 0.200 | 0.284 |
| LO-CRUDE | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at 5 per 100 | 303 | 0.050 | 15 | 5.0 | 0.000 | 0.031 | 0.000 | 0.063 |
| LO-CRUDE | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at 10 per 100 | 303 | 0.050 | 30 | 9.9 | 0.000 | 0.023 | 0.000 | 0.126 |
| LO-CRUDE | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at the rule count | 303 | 0.050 | 64 | 21.1 | 0.094 | 0.081 | 0.400 | 0.263 |
| LO-CRUDE | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at 5 per 100 | 303 | 0.050 | 15 | 5.0 | 0.133 | 0.081 | 0.133 | 0.074 |
| LO-CRUDE | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at 10 per 100 | 303 | 0.050 | 30 | 9.9 | 0.100 | 0.077 | 0.200 | 0.126 |
| LO-CRUDE | temporal (lab, cut = bydate_test) | last six months | rule | 3-minute rule | 172 | 0.047 | 39 | 22.7 | 0.077 | 0.065 | 0.375 | 0.143 |
| LO-CRUDE | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at the rule count | 172 | 0.047 | 39 | 22.7 | 0.051 | 0.049 | 0.250 | 0.304 |
| LO-CRUDE | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at 5 per 100 | 172 | 0.047 | 9 | 5.2 | 0.000 | 0.034 | 0.000 | 0.071 |
| LO-CRUDE | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at 10 per 100 | 172 | 0.047 | 17 | 9.9 | 0.000 | 0.028 | 0.000 | 0.143 |
| LO-CRUDE | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at the rule count | 172 | 0.047 | 39 | 22.7 | 0.051 | 0.049 | 0.250 | 0.268 |
| LO-CRUDE | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at 5 per 100 | 172 | 0.047 | 9 | 5.2 | 0.111 | 0.064 | 0.125 | 0.036 |
| LO-CRUDE | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at 10 per 100 | 172 | 0.047 | 17 | 9.9 | 0.059 | 0.051 | 0.125 | 0.107 |
| kolnb09 | temporal (lab, cut = bydate_test) | all | rule | 3-minute rule | 253 | 0.257 | 89 | 35.2 | 0.247 | 0.249 | 0.338 | 0.371 |
| kolnb09 | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at the rule count | 253 | 0.257 | 89 | 35.2 | 0.225 | 0.232 | 0.308 | 0.391 |
| kolnb09 | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at 5 per 100 | 253 | 0.257 | 13 | 5.1 | 0.385 | 0.301 | 0.077 | 0.053 |
| kolnb09 | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at 10 per 100 | 253 | 0.257 | 25 | 9.9 | 0.280 | 0.268 | 0.108 | 0.119 |
| kolnb09 | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at the rule count | 253 | 0.257 | 89 | 35.2 | 0.337 | 0.319 | 0.462 | 0.344 |
| kolnb09 | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at 5 per 100 | 253 | 0.257 | 13 | 5.1 | 0.462 | 0.327 | 0.092 | 0.046 |
| kolnb09 | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at 10 per 100 | 253 | 0.257 | 25 | 9.9 | 0.440 | 0.348 | 0.169 | 0.086 |
| kolnb09 | temporal (lab, cut = bydate_test) | last six months | rule | 3-minute rule | 130 | 0.285 | 42 | 32.3 | 0.238 | 0.255 | 0.270 | 0.365 |
| kolnb09 | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at the rule count | 130 | 0.285 | 42 | 32.3 | 0.167 | 0.211 | 0.189 | 0.432 |
| kolnb09 | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at 5 per 100 | 130 | 0.285 | 6 | 4.6 | 0.167 | 0.262 | 0.027 | 0.068 |
| kolnb09 | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at 10 per 100 | 130 | 0.285 | 13 | 10.0 | 0.154 | 0.240 | 0.054 | 0.149 |
| kolnb09 | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at the rule count | 130 | 0.285 | 42 | 32.3 | 0.333 | 0.315 | 0.378 | 0.311 |
| kolnb09 | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at 5 per 100 | 130 | 0.285 | 6 | 4.6 | 0.167 | 0.262 | 0.027 | 0.054 |
| kolnb09 | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at 10 per 100 | 130 | 0.285 | 13 | 10.0 | 0.308 | 0.293 | 0.108 | 0.095 |
| kolnb09 | NEVER-SEEN 10-30..12-09 (train on all lab) | all | rule | 3-minute rule | 24 | 0.333 | 7 | 29.2 | 0.571 | 0.385 | 0.500 | 0.200 |
| kolnb09 | NEVER-SEEN 10-30..12-09 (train on all lab) | all | FADE view (own book)  | model at the rule count | 24 | 0.333 | 7 | 29.2 | 0.286 | 0.323 | 0.250 | 0.333 |
| kolnb09 | NEVER-SEEN 10-30..12-09 (train on all lab) | all | FADE view (own book)  | model at 5 per 100 | 24 | 0.333 | 1 | 4.2 | 0.000 | 0.321 | 0.000 | 0.067 |
| kolnb09 | NEVER-SEEN 10-30..12-09 (train on all lab) | all | FADE view (own book)  | model at 10 per 100 | 24 | 0.333 | 2 | 8.3 | 0.000 | 0.309 | 0.000 | 0.133 |
| kolnb09 | NEVER-SEEN 10-30..12-09 (train on all lab) | all | NON-FADE view (other books) | model at the rule count | 24 | 0.333 | 7 | 29.2 | 0.429 | 0.354 | 0.375 | 0.267 |
| kolnb09 | NEVER-SEEN 10-30..12-09 (train on all lab) | all | NON-FADE view (other books) | model at 5 per 100 | 24 | 0.333 | 1 | 4.2 | 1.000 | 0.359 | 0.125 | 0.000 |
| kolnb09 | NEVER-SEEN 10-30..12-09 (train on all lab) | all | NON-FADE view (other books) | model at 10 per 100 | 24 | 0.333 | 2 | 8.3 | 1.000 | 0.383 | 0.250 | 0.000 |
| kolnb09 | NEVER-SEEN 10-30..12-09 (train on all lab) | last six months | rule | 3-minute rule | 24 | 0.333 | 7 | 29.2 | 0.571 | 0.385 | 0.500 | 0.200 |
| kolnb09 | NEVER-SEEN 10-30..12-09 (train on all lab) | last six months | FADE view (own book)  | model at the rule count | 24 | 0.333 | 7 | 29.2 | 0.286 | 0.323 | 0.250 | 0.333 |
| kolnb09 | NEVER-SEEN 10-30..12-09 (train on all lab) | last six months | FADE view (own book)  | model at 5 per 100 | 24 | 0.333 | 1 | 4.2 | 0.000 | 0.321 | 0.000 | 0.067 |
| kolnb09 | NEVER-SEEN 10-30..12-09 (train on all lab) | last six months | FADE view (own book)  | model at 10 per 100 | 24 | 0.333 | 2 | 8.3 | 0.000 | 0.309 | 0.000 | 0.133 |
| kolnb09 | NEVER-SEEN 10-30..12-09 (train on all lab) | last six months | NON-FADE view (other books) | model at the rule count | 24 | 0.333 | 7 | 29.2 | 0.429 | 0.354 | 0.375 | 0.267 |
| kolnb09 | NEVER-SEEN 10-30..12-09 (train on all lab) | last six months | NON-FADE view (other books) | model at 5 per 100 | 24 | 0.333 | 1 | 4.2 | 1.000 | 0.359 | 0.125 | 0.000 |
| kolnb09 | NEVER-SEEN 10-30..12-09 (train on all lab) | last six months | NON-FADE view (other books) | model at 10 per 100 | 24 | 0.333 | 2 | 8.3 | 1.000 | 0.383 | 0.250 | 0.000 |
| KO-NPA04 | temporal (lab, cut = bydate_test) | all | rule | 3-minute rule | 289 | 0.384 | 115 | 39.8 | 0.339 | 0.347 | 0.351 | 0.403 |
| KO-NPA04 | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at the rule count | 289 | 0.384 | 115 | 39.8 | 0.400 | 0.397 | 0.414 | 0.444 |
| KO-NPA04 | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at 5 per 100 | 289 | 0.384 | 14 | 4.8 | 0.429 | 0.400 | 0.054 | 0.056 |
| KO-NPA04 | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at 10 per 100 | 289 | 0.384 | 29 | 10.0 | 0.448 | 0.419 | 0.117 | 0.104 |
| KO-NPA04 | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at the rule count | 289 | 0.384 | 115 | 39.8 | 0.452 | 0.440 | 0.468 | 0.424 |
| KO-NPA04 | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at 5 per 100 | 289 | 0.384 | 14 | 4.8 | 0.571 | 0.451 | 0.072 | 0.042 |
| KO-NPA04 | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at 10 per 100 | 289 | 0.384 | 29 | 10.0 | 0.621 | 0.511 | 0.162 | 0.076 |
| KO-NPA04 | temporal (lab, cut = bydate_test) | last six months | rule | 3-minute rule | 139 | 0.374 | 64 | 46.0 | 0.328 | 0.341 | 0.404 | 0.467 |
| KO-NPA04 | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at the rule count | 139 | 0.374 | 64 | 46.0 | 0.359 | 0.364 | 0.442 | 0.507 |
| KO-NPA04 | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at 5 per 100 | 139 | 0.374 | 7 | 5.0 | 0.429 | 0.386 | 0.058 | 0.053 |
| KO-NPA04 | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at 10 per 100 | 139 | 0.374 | 14 | 10.1 | 0.500 | 0.419 | 0.135 | 0.093 |
| KO-NPA04 | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at the rule count | 139 | 0.374 | 64 | 46.0 | 0.406 | 0.397 | 0.500 | 0.480 |
| KO-NPA04 | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at 5 per 100 | 139 | 0.374 | 7 | 5.0 | 0.571 | 0.417 | 0.077 | 0.040 |
| KO-NPA04 | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at 10 per 100 | 139 | 0.374 | 14 | 10.1 | 0.500 | 0.419 | 0.135 | 0.093 |
| NP-DELTA | temporal (lab, cut = bydate_test) | all | rule | 3-minute rule | 370 | 0.349 | 174 | 47.0 | 0.316 | 0.320 | 0.426 | 0.513 |
| NP-DELTA | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at the rule count | 370 | 0.349 | 174 | 47.0 | 0.460 | 0.446 | 0.620 | 0.513 |
| NP-DELTA | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at 5 per 100 | 370 | 0.349 | 18 | 4.9 | 0.667 | 0.482 | 0.093 | 0.039 |
| NP-DELTA | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at 10 per 100 | 370 | 0.349 | 37 | 10.0 | 0.595 | 0.495 | 0.171 | 0.097 |
| NP-DELTA | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at the rule count | 370 | 0.349 | 174 | 47.0 | 0.471 | 0.456 | 0.636 | 0.506 |
| NP-DELTA | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at 5 per 100 | 370 | 0.349 | 18 | 4.9 | 0.500 | 0.412 | 0.070 | 0.052 |
| NP-DELTA | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at 10 per 100 | 370 | 0.349 | 37 | 10.0 | 0.541 | 0.463 | 0.155 | 0.097 |
| NP-DELTA | temporal (lab, cut = bydate_test) | last six months | rule | 3-minute rule | 170 | 0.341 | 81 | 47.6 | 0.272 | 0.288 | 0.379 | 0.493 |
| NP-DELTA | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at the rule count | 170 | 0.341 | 81 | 47.6 | 0.444 | 0.420 | 0.621 | 0.507 |
| NP-DELTA | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at 5 per 100 | 170 | 0.341 | 8 | 4.7 | 0.750 | 0.440 | 0.103 | 0.027 |
| NP-DELTA | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at 10 per 100 | 170 | 0.341 | 17 | 10.0 | 0.529 | 0.417 | 0.155 | 0.107 |
| NP-DELTA | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at the rule count | 170 | 0.341 | 81 | 47.6 | 0.444 | 0.420 | 0.621 | 0.520 |
| NP-DELTA | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at 5 per 100 | 170 | 0.341 | 8 | 4.7 | 0.375 | 0.349 | 0.052 | 0.067 |
| NP-DELTA | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at 10 per 100 | 170 | 0.341 | 17 | 10.0 | 0.588 | 0.441 | 0.172 | 0.080 |
| NP-DELTA | NEVER-SEEN 10-30..12-09 (train on all lab) | all | rule | 3-minute rule | 52 | 0.385 | 22 | 42.3 | 0.273 | 0.332 | 0.300 | 0.467 |
| NP-DELTA | NEVER-SEEN 10-30..12-09 (train on all lab) | all | FADE view (own book)  | model at the rule count | 52 | 0.385 | 22 | 42.3 | 0.455 | 0.417 | 0.500 | 0.400 |
| NP-DELTA | NEVER-SEEN 10-30..12-09 (train on all lab) | all | FADE view (own book)  | model at 5 per 100 | 52 | 0.385 | 3 | 5.8 | 0.667 | 0.415 | 0.100 | 0.033 |
| NP-DELTA | NEVER-SEEN 10-30..12-09 (train on all lab) | all | FADE view (own book)  | model at 10 per 100 | 52 | 0.385 | 5 | 9.6 | 0.400 | 0.387 | 0.100 | 0.100 |
| NP-DELTA | NEVER-SEEN 10-30..12-09 (train on all lab) | all | NON-FADE view (other books) | model at the rule count | 52 | 0.385 | 22 | 42.3 | 0.409 | 0.396 | 0.450 | 0.400 |
| NP-DELTA | NEVER-SEEN 10-30..12-09 (train on all lab) | all | NON-FADE view (other books) | model at 5 per 100 | 52 | 0.385 | 3 | 5.8 | 0.000 | 0.343 | 0.000 | 0.067 |
| NP-DELTA | NEVER-SEEN 10-30..12-09 (train on all lab) | all | NON-FADE view (other books) | model at 10 per 100 | 52 | 0.385 | 5 | 9.6 | 0.400 | 0.387 | 0.100 | 0.067 |
| NP-DELTA | NEVER-SEEN 10-30..12-09 (train on all lab) | last six months | rule | 3-minute rule | 52 | 0.385 | 22 | 42.3 | 0.273 | 0.332 | 0.300 | 0.467 |
| NP-DELTA | NEVER-SEEN 10-30..12-09 (train on all lab) | last six months | FADE view (own book)  | model at the rule count | 52 | 0.385 | 22 | 42.3 | 0.455 | 0.417 | 0.500 | 0.400 |
| NP-DELTA | NEVER-SEEN 10-30..12-09 (train on all lab) | last six months | FADE view (own book)  | model at 5 per 100 | 52 | 0.385 | 3 | 5.8 | 0.667 | 0.415 | 0.100 | 0.033 |
| NP-DELTA | NEVER-SEEN 10-30..12-09 (train on all lab) | last six months | FADE view (own book)  | model at 10 per 100 | 52 | 0.385 | 5 | 9.6 | 0.400 | 0.387 | 0.100 | 0.100 |
| NP-DELTA | NEVER-SEEN 10-30..12-09 (train on all lab) | last six months | NON-FADE view (other books) | model at the rule count | 52 | 0.385 | 22 | 42.3 | 0.409 | 0.396 | 0.450 | 0.400 |
| NP-DELTA | NEVER-SEEN 10-30..12-09 (train on all lab) | last six months | NON-FADE view (other books) | model at 5 per 100 | 52 | 0.385 | 3 | 5.8 | 0.000 | 0.343 | 0.000 | 0.067 |
| NP-DELTA | NEVER-SEEN 10-30..12-09 (train on all lab) | last six months | NON-FADE view (other books) | model at 10 per 100 | 52 | 0.385 | 5 | 9.6 | 0.400 | 0.387 | 0.100 | 0.067 |
| NP-BOND | temporal (lab, cut = bydate_test) | all | rule | 3-minute rule | 124 | 0.000 | 68 | 54.8 | 0.000 | 0.000 | 0.000 | 0.000 |
| NP-BOND | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at the rule count | 124 | 0.000 | 68 | 54.8 | 0.000 | 0.000 | 0.000 | 0.000 |
| NP-BOND | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at 5 per 100 | 124 | 0.000 | 6 | 4.8 | 0.000 | 0.000 | 0.000 | 0.000 |
| NP-BOND | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at 10 per 100 | 124 | 0.000 | 12 | 9.7 | 0.000 | 0.000 | 0.000 | 0.000 |
| NP-BOND | temporal (lab, cut = bydate_test) | last six months | rule | 3-minute rule | 52 | 0.000 | 30 | 57.7 | 0.000 | 0.000 | 0.000 | 0.000 |
| NP-BOND | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at the rule count | 52 | 0.000 | 30 | 57.7 | 0.000 | 0.000 | 0.000 | 0.000 |
| NP-BOND | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at 5 per 100 | 52 | 0.000 | 3 | 5.8 | 0.000 | 0.000 | 0.000 | 0.000 |
| NP-BOND | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at 10 per 100 | 52 | 0.000 | 5 | 9.6 | 0.000 | 0.000 | 0.000 | 0.000 |
| NP-DOW | temporal (lab, cut = bydate_test) | all | rule | 3-minute rule | 221 | 0.281 | 145 | 65.6 | 0.303 | 0.300 | 0.710 | 0.000 |
| NP-DOW | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at the rule count | 221 | 0.281 | 145 | 65.6 | 0.359 | 0.347 | 0.839 | 0.000 |
| NP-DOW | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at 5 per 100 | 221 | 0.281 | 11 | 5.0 | 0.545 | 0.361 | 0.097 | 0.000 |
| NP-DOW | temporal (lab, cut = bydate_test) | all | FADE view (own book)  | model at 10 per 100 | 221 | 0.281 | 22 | 10.0 | 0.636 | 0.447 | 0.226 | 0.000 |
| NP-DOW | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at the rule count | 221 | 0.281 | 145 | 65.6 | 0.359 | 0.347 | 0.839 | 0.000 |
| NP-DOW | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at 5 per 100 | 221 | 0.281 | 11 | 5.0 | 0.636 | 0.389 | 0.113 | 0.000 |
| NP-DOW | temporal (lab, cut = bydate_test) | all | NON-FADE view (other books) | model at 10 per 100 | 221 | 0.281 | 22 | 10.0 | 0.455 | 0.362 | 0.161 | 0.000 |
| NP-DOW | temporal (lab, cut = bydate_test) | last six months | rule | 3-minute rule | 91 | 0.253 | 63 | 69.2 | 0.302 | 0.288 | 0.826 | 0.000 |
| NP-DOW | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at the rule count | 91 | 0.253 | 63 | 69.2 | 0.349 | 0.322 | 0.957 | 0.000 |
| NP-DOW | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at 5 per 100 | 91 | 0.253 | 5 | 5.5 | 0.600 | 0.311 | 0.130 | 0.000 |
| NP-DOW | temporal (lab, cut = bydate_test) | last six months | FADE view (own book)  | model at 10 per 100 | 91 | 0.253 | 9 | 9.9 | 0.667 | 0.362 | 0.261 | 0.000 |
| NP-DOW | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at the rule count | 91 | 0.253 | 63 | 69.2 | 0.317 | 0.299 | 0.870 | 0.000 |
| NP-DOW | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at 5 per 100 | 91 | 0.253 | 5 | 5.5 | 0.800 | 0.344 | 0.174 | 0.000 |
| NP-DOW | temporal (lab, cut = bydate_test) | last six months | NON-FADE view (other books) | model at 10 per 100 | 91 | 0.253 | 9 | 9.9 | 0.556 | 0.333 | 0.217 | 0.000 |