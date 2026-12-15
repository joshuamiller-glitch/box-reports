# ENTRY_RESIDUAL_PERBOOK_FP_EXNYPM_v1: the three items listed as NOT measured in ENTRY_RESIDUAL_WITH_TREND / FP_DAYE (EX-NYPM, 15 Dec 2026; research only, no profit tables)

Set, folds, seeds as EX-GATE's ENTRY_RESIDUAL_WITH_TREND_EXGATE_v1: non-fade books, entries the 3-minute rule LETS THROUGH with the trail side (flag = 0, with_trail_3 = +1), label = the bare trade ends at the full stop; temporal cuts 2025-12-16 / 2026-02-19 / 2026-04-15 (train before, test from) x 5 seeds and entry-month 5 folds x 5 seeds; pair = LightGBM (200 trees x 6 leaves) + logistic (C 0.03), mean; flags = top 10 per 100 of the evaluated residual entries; right = full-stop share of flagged; shrunk k = 25 toward the residual base; caught = share of residual full stops flagged; target = share of the residual's target trades flagged; cells with < 30 test entries or < 3 full stops skipped. My residual counts: NY AM 1,895 entries / 478 full stops (= his), London 1,643 / 137 (= his); NY PM 848 / 211 (his page says 351 / 33: my definition lets in NP-BOND and KO-NPA04 rows he may have excluded; not reconciled, so read NY PM as thin). Rows: (1) per-book models = one pair per book fitted on that book's training rows (books with < 40 training rows or < 5 of either class fall back to the pooled pair); (2) pooled pair + first-passage odds with a FITTED drift: drift = OLS slope of the quote mid over the trailing 600 s and over the trailing 1800 s (read at sig_s - 1), signed with the side, sigma = std of 1-s changes over the trailing 1800 s, P(adverse barrier = the stop distance first, favourable = target distance or one stop if none) for a Brownian motion with that drift, and P(stop hit within 300 s) (6 inputs); (3) pooled pair + a Kalman local-linear-trend filter (level + slope) run over the trailing 1800 s of the mid, noise scaled by the window sigma: filtered slope, slope z-score, slope sd, the same two first-passage odds with the filtered slope as drift, residual z (6 inputs). A two-state HMM was NOT run (the Kalman filter stands for the simple filter). Reference rows: pooled base inputs (the pack list), state-only (book, side) table, random pass-through.

## NY AM

### NY AM, period: last six months, 10 flags per 100 residual entries

| scheme | row | cells | residual entries (mean) | base | right | shrunk k 25 (sd over cells x seeds) | caught | target flagged |
|---|---|---|---|---|---|---|---|---|
| temporal (3 cuts x 5 seeds) | per-book models, base inputs | 3 | 382 | 0.312 | 0.604 | 0.488 (0.011) | 0.193 | 0.025 |
| temporal (3 cuts x 5 seeds) | pooled + FP odds, fitted drift (600 s / 1800 s OLS) | 3 | 382 | 0.312 | 0.530 | 0.443 (0.017) | 0.169 | 0.051 |
| temporal (3 cuts x 5 seeds) | pooled + Kalman local-trend FP | 3 | 382 | 0.312 | 0.512 | 0.433 (0.022) | 0.164 | 0.060 |
| temporal (3 cuts x 5 seeds) | pooled + fitted-drift FP + Kalman | 3 | 382 | 0.312 | 0.493 | 0.421 (0.026) | 0.157 | 0.057 |
| temporal (3 cuts x 5 seeds) | pooled base inputs | 3 | 382 | 0.312 | 0.509 | 0.430 (0.020) | 0.162 | 0.056 |
| temporal (3 cuts x 5 seeds) | random (pass-through) | 3 | 382 | 0.312 | 0.309 | 0.310 (0.040) | 0.099 | 0.101 |
| temporal (3 cuts x 5 seeds) | state-only table (book, side) | 3 | 382 | 0.312 | 0.582 | 0.475 (0.020) | 0.186 | 0.000 |
| entry-month (5 folds x 5 seeds) | per-book models, base inputs | 5 | 76 | 0.305 | 0.534 | 0.357 (0.096) | 0.171 | 0.021 |
| entry-month (5 folds x 5 seeds) | pooled + FP odds, fitted drift (600 s / 1800 s OLS) | 5 | 76 | 0.305 | 0.617 | 0.371 (0.073) | 0.215 | 0.028 |
| entry-month (5 folds x 5 seeds) | pooled + Kalman local-trend FP | 5 | 76 | 0.305 | 0.547 | 0.354 (0.072) | 0.193 | 0.039 |
| entry-month (5 folds x 5 seeds) | pooled + fitted-drift FP + Kalman | 5 | 76 | 0.305 | 0.569 | 0.359 (0.080) | 0.197 | 0.034 |
| entry-month (5 folds x 5 seeds) | pooled base inputs | 5 | 76 | 0.305 | 0.555 | 0.357 (0.064) | 0.195 | 0.032 |
| entry-month (5 folds x 5 seeds) | random (pass-through) | 5 | 76 | 0.305 | 0.323 | 0.310 (0.080) | 0.108 | 0.100 |
| entry-month (5 folds x 5 seeds) | state-only table (book, side) | 5 | 76 | 0.305 | 0.608 | 0.372 (0.071) | 0.209 | 0.000 |

### NY AM, period: test pooled, 10 flags per 100 residual entries

| scheme | row | cells | residual entries (mean) | base | right | shrunk k 25 (sd over cells x seeds) | caught | target flagged |
|---|---|---|---|---|---|---|---|---|
| temporal (3 cuts x 5 seeds) | per-book models, base inputs | 3 | 719 | 0.300 | 0.629 | 0.543 (0.030) | 0.209 | 0.025 |
| temporal (3 cuts x 5 seeds) | pooled + FP odds, fitted drift (600 s / 1800 s OLS) | 3 | 719 | 0.300 | 0.561 | 0.493 (0.024) | 0.186 | 0.047 |
| temporal (3 cuts x 5 seeds) | pooled + Kalman local-trend FP | 3 | 719 | 0.300 | 0.556 | 0.489 (0.015) | 0.185 | 0.053 |
| temporal (3 cuts x 5 seeds) | pooled + fitted-drift FP + Kalman | 3 | 719 | 0.300 | 0.544 | 0.480 (0.017) | 0.181 | 0.049 |
| temporal (3 cuts x 5 seeds) | pooled base inputs | 3 | 719 | 0.300 | 0.559 | 0.492 (0.025) | 0.186 | 0.051 |
| temporal (3 cuts x 5 seeds) | random (pass-through) | 3 | 719 | 0.300 | 0.314 | 0.309 (0.036) | 0.104 | 0.098 |
| temporal (3 cuts x 5 seeds) | state-only table (book, side) | 3 | 719 | 0.300 | 0.637 | 0.549 (0.040) | 0.211 | 0.000 |
| entry-month (5 folds x 5 seeds) | per-book models, base inputs | 5 | 379 | 0.253 | 0.594 | 0.458 (0.081) | 0.235 | 0.020 |
| entry-month (5 folds x 5 seeds) | pooled + FP odds, fitted drift (600 s / 1800 s OLS) | 5 | 379 | 0.253 | 0.582 | 0.451 (0.050) | 0.234 | 0.036 |
| entry-month (5 folds x 5 seeds) | pooled + Kalman local-trend FP | 5 | 379 | 0.253 | 0.569 | 0.443 (0.048) | 0.230 | 0.040 |
| entry-month (5 folds x 5 seeds) | pooled + fitted-drift FP + Kalman | 5 | 379 | 0.253 | 0.572 | 0.445 (0.043) | 0.231 | 0.038 |
| entry-month (5 folds x 5 seeds) | pooled base inputs | 5 | 379 | 0.253 | 0.592 | 0.456 (0.054) | 0.238 | 0.035 |
| entry-month (5 folds x 5 seeds) | random (pass-through) | 5 | 379 | 0.253 | 0.272 | 0.264 (0.052) | 0.108 | 0.093 |
| entry-month (5 folds x 5 seeds) | state-only table (book, side) | 5 | 379 | 0.253 | 0.558 | 0.437 (0.076) | 0.222 | 0.000 |

## NY PM

### NY PM, period: last six months, 10 flags per 100 residual entries

| scheme | row | cells | residual entries (mean) | base | right | shrunk k 25 (sd over cells x seeds) | caught | target flagged |
|---|---|---|---|---|---|---|---|---|
| temporal (3 cuts x 5 seeds) | per-book models, base inputs | 3 | 127 | 0.276 | 0.467 | 0.341 (0.025) | 0.173 | 0.148 |
| temporal (3 cuts x 5 seeds) | pooled + FP odds, fitted drift (600 s / 1800 s OLS) | 3 | 127 | 0.276 | 0.395 | 0.316 (0.017) | 0.147 | 0.197 |
| temporal (3 cuts x 5 seeds) | pooled + Kalman local-trend FP | 3 | 127 | 0.276 | 0.400 | 0.318 (0.018) | 0.149 | 0.195 |
| temporal (3 cuts x 5 seeds) | pooled + fitted-drift FP + Kalman | 3 | 127 | 0.276 | 0.374 | 0.309 (0.014) | 0.139 | 0.203 |
| temporal (3 cuts x 5 seeds) | pooled base inputs | 3 | 127 | 0.276 | 0.400 | 0.318 (0.015) | 0.149 | 0.195 |
| temporal (3 cuts x 5 seeds) | random (pass-through) | 3 | 127 | 0.276 | 0.287 | 0.280 (0.042) | 0.107 | 0.115 |
| temporal (3 cuts x 5 seeds) | state-only table (book, side) | 3 | 127 | 0.276 | 0.446 | 0.334 (0.040) | 0.166 | 0.173 |
| entry-month (5 folds x 5 seeds) | per-book models, base inputs | 1 | 30 | 0.300 | 0.267 | 0.296 (0.016) | 0.089 | 0.220 |
| entry-month (5 folds x 5 seeds) | pooled + FP odds, fitted drift (600 s / 1800 s OLS) | 1 | 30 | 0.300 | 0.267 | 0.296 (0.016) | 0.089 | 0.220 |
| entry-month (5 folds x 5 seeds) | pooled + Kalman local-trend FP | 1 | 30 | 0.300 | 0.267 | 0.296 (0.016) | 0.089 | 0.220 |
| entry-month (5 folds x 5 seeds) | pooled + fitted-drift FP + Kalman | 1 | 30 | 0.300 | 0.267 | 0.296 (0.016) | 0.089 | 0.220 |
| entry-month (5 folds x 5 seeds) | pooled base inputs | 1 | 30 | 0.300 | 0.267 | 0.296 (0.016) | 0.089 | 0.220 |
| entry-month (5 folds x 5 seeds) | random (pass-through) | 1 | 30 | 0.300 | 0.467 | 0.318 (0.041) | 0.156 | 0.060 |
| entry-month (5 folds x 5 seeds) | state-only table (book, side) | 1 | 30 | 0.300 | 0.467 | 0.318 (0.020) | 0.156 | 0.160 |

### NY PM, period: test pooled, 10 flags per 100 residual entries

| scheme | row | cells | residual entries (mean) | base | right | shrunk k 25 (sd over cells x seeds) | caught | target flagged |
|---|---|---|---|---|---|---|---|---|
| temporal (3 cuts x 5 seeds) | per-book models, base inputs | 3 | 245 | 0.293 | 0.472 | 0.381 (0.030) | 0.160 | 0.166 |
| temporal (3 cuts x 5 seeds) | pooled + FP odds, fitted drift (600 s / 1800 s OLS) | 3 | 245 | 0.293 | 0.391 | 0.341 (0.023) | 0.132 | 0.208 |
| temporal (3 cuts x 5 seeds) | pooled + Kalman local-trend FP | 3 | 245 | 0.293 | 0.400 | 0.347 (0.035) | 0.136 | 0.205 |
| temporal (3 cuts x 5 seeds) | pooled + fitted-drift FP + Kalman | 3 | 245 | 0.293 | 0.388 | 0.341 (0.031) | 0.132 | 0.209 |
| temporal (3 cuts x 5 seeds) | pooled base inputs | 3 | 245 | 0.293 | 0.378 | 0.338 (0.041) | 0.128 | 0.212 |
| temporal (3 cuts x 5 seeds) | random (pass-through) | 3 | 245 | 0.293 | 0.335 | 0.312 (0.051) | 0.113 | 0.094 |
| temporal (3 cuts x 5 seeds) | state-only table (book, side) | 3 | 245 | 0.293 | 0.456 | 0.372 (0.031) | 0.154 | 0.165 |
| entry-month (5 folds x 5 seeds) | per-book models, base inputs | 5 | 170 | 0.249 | 0.384 | 0.306 (0.056) | 0.155 | 0.191 |
| entry-month (5 folds x 5 seeds) | pooled + FP odds, fitted drift (600 s / 1800 s OLS) | 5 | 170 | 0.249 | 0.386 | 0.305 (0.036) | 0.156 | 0.213 |
| entry-month (5 folds x 5 seeds) | pooled + Kalman local-trend FP | 5 | 170 | 0.249 | 0.406 | 0.314 (0.041) | 0.164 | 0.203 |
| entry-month (5 folds x 5 seeds) | pooled + fitted-drift FP + Kalman | 5 | 170 | 0.249 | 0.386 | 0.305 (0.036) | 0.156 | 0.210 |
| entry-month (5 folds x 5 seeds) | pooled base inputs | 5 | 170 | 0.249 | 0.362 | 0.296 (0.044) | 0.146 | 0.223 |
| entry-month (5 folds x 5 seeds) | random (pass-through) | 5 | 170 | 0.249 | 0.251 | 0.250 (0.048) | 0.101 | 0.090 |
| entry-month (5 folds x 5 seeds) | state-only table (book, side) | 5 | 170 | 0.249 | 0.324 | 0.279 (0.040) | 0.131 | 0.186 |

## London

### London, period: last six months, 10 flags per 100 residual entries

| scheme | row | cells | residual entries (mean) | base | right | shrunk k 25 (sd over cells x seeds) | caught | target flagged |
|---|---|---|---|---|---|---|---|---|
| temporal (3 cuts x 5 seeds) | per-book models, base inputs | 3 | 393 | 0.102 | 0.292 | 0.218 (0.025) | 0.285 | 0.223 |
| temporal (3 cuts x 5 seeds) | pooled + FP odds, fitted drift (600 s / 1800 s OLS) | 3 | 393 | 0.102 | 0.219 | 0.173 (0.013) | 0.213 | 0.251 |
| temporal (3 cuts x 5 seeds) | pooled + Kalman local-trend FP | 3 | 393 | 0.102 | 0.219 | 0.173 (0.019) | 0.213 | 0.252 |
| temporal (3 cuts x 5 seeds) | pooled + fitted-drift FP + Kalman | 3 | 393 | 0.102 | 0.221 | 0.174 (0.016) | 0.215 | 0.251 |
| temporal (3 cuts x 5 seeds) | pooled base inputs | 3 | 393 | 0.102 | 0.205 | 0.165 (0.018) | 0.200 | 0.251 |
| temporal (3 cuts x 5 seeds) | random (pass-through) | 3 | 393 | 0.102 | 0.091 | 0.095 (0.028) | 0.088 | 0.111 |
| temporal (3 cuts x 5 seeds) | state-only table (book, side) | 3 | 393 | 0.102 | 0.311 | 0.229 (0.014) | 0.303 | 0.215 |
| entry-month (5 folds x 5 seeds) | per-book models, base inputs | 5 | 79 | 0.107 | 0.394 | 0.173 (0.017) | 0.415 | 0.211 |
| entry-month (5 folds x 5 seeds) | pooled + FP odds, fitted drift (600 s / 1800 s OLS) | 5 | 79 | 0.107 | 0.341 | 0.160 (0.034) | 0.349 | 0.250 |
| entry-month (5 folds x 5 seeds) | pooled + Kalman local-trend FP | 5 | 79 | 0.107 | 0.321 | 0.156 (0.029) | 0.334 | 0.241 |
| entry-month (5 folds x 5 seeds) | pooled + fitted-drift FP + Kalman | 5 | 79 | 0.107 | 0.321 | 0.156 (0.028) | 0.334 | 0.249 |
| entry-month (5 folds x 5 seeds) | pooled base inputs | 5 | 79 | 0.107 | 0.293 | 0.153 (0.031) | 0.308 | 0.267 |
| entry-month (5 folds x 5 seeds) | random (pass-through) | 5 | 79 | 0.107 | 0.087 | 0.105 (0.035) | 0.089 | 0.101 |
| entry-month (5 folds x 5 seeds) | state-only table (book, side) | 5 | 79 | 0.107 | 0.291 | 0.156 (0.035) | 0.305 | 0.242 |

### London, period: test pooled, 10 flags per 100 residual entries

| scheme | row | cells | residual entries (mean) | base | right | shrunk k 25 (sd over cells x seeds) | caught | target flagged |
|---|---|---|---|---|---|---|---|---|
| temporal (3 cuts x 5 seeds) | per-book models, base inputs | 3 | 733 | 0.091 | 0.237 | 0.199 (0.022) | 0.262 | 0.260 |
| temporal (3 cuts x 5 seeds) | pooled + FP odds, fitted drift (600 s / 1800 s OLS) | 3 | 733 | 0.091 | 0.191 | 0.166 (0.016) | 0.212 | 0.272 |
| temporal (3 cuts x 5 seeds) | pooled + Kalman local-trend FP | 3 | 733 | 0.091 | 0.194 | 0.167 (0.011) | 0.214 | 0.270 |
| temporal (3 cuts x 5 seeds) | pooled + fitted-drift FP + Kalman | 3 | 733 | 0.091 | 0.193 | 0.167 (0.015) | 0.213 | 0.270 |
| temporal (3 cuts x 5 seeds) | pooled base inputs | 3 | 733 | 0.091 | 0.188 | 0.163 (0.016) | 0.208 | 0.269 |
| temporal (3 cuts x 5 seeds) | random (pass-through) | 3 | 733 | 0.091 | 0.084 | 0.086 (0.020) | 0.093 | 0.105 |
| temporal (3 cuts x 5 seeds) | state-only table (book, side) | 3 | 733 | 0.091 | 0.295 | 0.242 (0.009) | 0.326 | 0.227 |
| entry-month (5 folds x 5 seeds) | per-book models, base inputs | 5 | 329 | 0.083 | 0.234 | 0.169 (0.054) | 0.287 | 0.262 |
| entry-month (5 folds x 5 seeds) | pooled + FP odds, fitted drift (600 s / 1800 s OLS) | 5 | 329 | 0.083 | 0.233 | 0.168 (0.054) | 0.284 | 0.291 |
| entry-month (5 folds x 5 seeds) | pooled + Kalman local-trend FP | 5 | 329 | 0.083 | 0.251 | 0.178 (0.057) | 0.308 | 0.286 |
| entry-month (5 folds x 5 seeds) | pooled + fitted-drift FP + Kalman | 5 | 329 | 0.083 | 0.251 | 0.178 (0.060) | 0.305 | 0.285 |
| entry-month (5 folds x 5 seeds) | pooled base inputs | 5 | 329 | 0.083 | 0.244 | 0.174 (0.059) | 0.296 | 0.289 |
| entry-month (5 folds x 5 seeds) | random (pass-through) | 5 | 329 | 0.083 | 0.096 | 0.091 (0.045) | 0.112 | 0.103 |
| entry-month (5 folds x 5 seeds) | state-only table (book, side) | 5 | 329 | 0.083 | 0.239 | 0.170 (0.037) | 0.304 | 0.212 |

## Asia: per-book entry model, KO-FIB vs the rest (entry like-with-like, not the residual: the Asia residual has one non-fade book, KO-V3B16)

Table = ENTRY_MODEL_TABLE_ASIA_v2 (5,691 entries, all books), the 79-input pack list, mean of LightGBM and logistic (pack settings); pooled model vs two models (KO-FIB entries / all other books); model flags = the rule's exact count (top-k of raw scores); 3 seeds; temporal = train before 2026-03-30; (a) right, (b) caught, (c) target trades flagged, KO-FIB share of flags.

| world | model | scope | entries | flags (= rule count) | (a) right | (b) caught | (c) target flagged / all | KO-FIB share of flags | rule: (a) / (b) / (c) |
|---|---|---|---|---|---|---|---|---|---|
| temporal (train before 2026-03-30) | pooled | test period | 2094 | 296 | 0.695 (0.69-0.70) | 0.317 | 50 / 381 | 0.85 | 0.345 / 0.157 / 57 |
| temporal (train before 2026-03-30) | pooled | test period, last six months | 1446 | 184 | 0.741 (0.74-0.74) | 0.287 | 28 / 257 | 0.93 | 0.304 / 0.118 / 35 |
| temporal (train before 2026-03-30) | split KO-FIB / rest | test period | 2094 | 296 | 0.679 (0.68-0.68) | 0.310 | 49 / 381 | 0.85 | 0.345 / 0.157 / 57 |
| temporal (train before 2026-03-30) | split KO-FIB / rest | test period, last six months | 1446 | 184 | 0.725 (0.72-0.73) | 0.281 | 27 / 257 | 0.94 | 0.304 / 0.118 / 35 |
| entry-month folds | pooled | pooled | 5691 | 922 | 0.608 (0.61-0.61) | 0.424 | 134 / 765 | 0.73 | 0.269 / 0.187 / 128 |
| entry-month folds | pooled | last six months | 1446 | 184 | 0.746 (0.74-0.75) | 0.289 | 30 / 257 | 0.90 | 0.304 / 0.118 / 35 |
| entry-month folds | split KO-FIB / rest | pooled | 5691 | 922 | 0.605 (0.60-0.61) | 0.422 | 136 / 765 | 0.73 | 0.269 / 0.187 / 128 |
| entry-month folds | split KO-FIB / rest | last six months | 1446 | 184 | 0.741 (0.74-0.74) | 0.287 | 27 / 257 | 0.90 | 0.304 / 0.118 / 35 |

## Verdict

NOTHING MOVES in a way that survives the cut-to-cut spread. (1) Per-book models: NY AM temporal, last six months: shrunk 0.488 per-book vs 0.430 pooled vs 0.475 state-only (the per-book pair mostly learns the book, which the state-only (book, side) table already carries); entry-month, last six months: 0.357 vs 0.357, no difference. London per-book is above pooled (entry-month 0.173 vs 0.153; temporal 0.218 vs 0.165) but still below the state-only table temporally (0.229). NY PM: 30-130 residual entries per cell: no reading. Asia KO-FIB vs the rest (entry like-with-like at the rule's count): the split changes nothing (temporal test 0.679 vs 0.695 right, caught 0.310 vs 0.317, KO-FIB share of flags 0.85 both; last six months 0.725 vs 0.741; entry-month pooled 0.605 vs 0.608): the pooled model already routes to KO-FIB. (2) Fitted-drift first-passage odds: NY AM temporal 0.443 vs base inputs 0.430 (within the spread), entry-month 0.371 vs 0.357; London 0.173 vs 0.165 temporal; no gain above the state-only table. (3) Kalman local-trend first-passage: no gain (NY AM 0.433 temporal, 0.354 entry-month; London 0.173 / 0.156). Same verdict as EX-GATE's FP_DAYE addendum: the flaggable part of the residual is carried by book and side state, not by drift or filter inputs. Windows that cross a contract-roll gap give outlier slopes on a few per cent of entries (trees ignore them, the logistic clips at 5 sd). Scripts: /mnt/l2/l2vast/_exnypm_box1/residual_perbook_fp.py, asia_perbook_entry.py, residual_page.py, fp_fit_feats.py (serverC /tmp/rb/wb); per-cell csv beside them.

## Addendum 15 Dec (lead's order): two-state HMM first-passage and the NY PM set reconcile

HMM (hmmlearn-free, stated): a forward filter on the last 1,800 s of 1-second mid changes with two drift states (+m, -m; m = 0.03 x the window sigma per second; stay probability 0.998 per second; Gaussian emissions with the window sigma), giving P(up) and a posterior-mean drift signed with the side; a second filter with two volatility states (0.6 and 1.8 x the window sigma, stay 0.995) over the last 300 s gives P(high vol) and picks the sigma for the Brownian first-passage odds (P(stop before target) and P(stop within 300 s)): 5 inputs added to the pooled pair, same sets, folds, seeds. Shrunk k 25 at 10 per 100: NY AM last six months temporal 0.444 vs base inputs 0.430 vs state-only 0.475 (entry-month 0.369 vs 0.357 vs 0.372); London temporal 0.160 vs 0.165 vs state-only 0.229; NY PM (848 set) temporal 0.332 vs 0.318 vs 0.334. All inside the seed / cut spread (sd 0.02-0.06) and none above the state-only table: the HMM inputs add nothing, the same as the fitted-drift and Kalman rows. NY PM on the agreed 351 / 33 set: see NYPM_RESIDUAL_RECONCILE_v1.md (thin: 4 full stops in the last six months).
