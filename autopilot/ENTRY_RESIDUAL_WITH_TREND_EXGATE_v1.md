# ENTRY_RESIDUAL_WITH_TREND_EXGATE_v1 (EX-GATE, 21:40Z; the residual question: among the entries the 3-minute rule LETS THROUGH, can a model flag the stopped ones? research only; no profit tables)
## Plain answer
Partly, and mostly NOT through the stretch inputs. Scope = non-fade books, entry WITH the 3-minute trail side (the rule's own flag = 0 and with_trail_3 = +1), label = the bare trade ends at the full stop. Residual entries (full stops): NY AM 1,895 (478; last six months 382, 119), NY PM 351 (33; last six months 52, 4), London 1,643 (137; last six months 393, 40), Asia 310 (39; last six months 50, 14: one non-fade book, KO-V3B16).
Reading, shrunk right (k = 25 toward the residual base) at 10 flags per 100 residual entries, last six months, mean of 3 temporal cuts x 5 seeds / entry-month: NY AM model 0.455-0.476 vs random pass-through 0.314-0.323 vs state-only table (book, side) 0.463-0.476: above random by about 0.14 but NO better than the (book, side) table; adding the stretch inputs (run from the open and from the last 60 / 180-minute swing in ATR and stops, speed decay, Kendall tau and its change, vol ratio, Kalman / HMM regime, Hawkes) changes it by +0.001 (0.456 vs 0.455). London 0.20-0.26 vs random 0.11-0.12 vs state-only 0.22-0.23: above random; the stretch inputs add +0.02 to +0.03 over the base inputs (0.204 vs 0.175 temporal; 0.262 vs 0.240 entry-month), but the state-only table is as good temporally (0.234). NY PM 0.16 vs random 0.07-0.08 vs state-only 0.06-0.08 on 52 entries with 4 full stops: the model is above both but the sample is nothing; pooled (351 entries, 33 stops; temporal test 108, 14 stops) 0.23-0.31 vs 0.12-0.13 state-only: above, thin. Asia: NOTHING (0.256-0.300 vs random 0.264-0.293, 50 entries, 14 stops).
Verdict: the residual full stops are flaggable above random in NY AM and London, but the part that is flaggable is carried by the book and side (and time) state, not by how far the move has run; the stretch inputs add no measurable skill in NY AM, NY PM and Asia and a small one (0.02-0.03 shrunk, within the seed / cut spread) in London. So 'selling the low' is NOT visibly predicted by a stretch measure on these samples. What is not measured: other stretch definitions (first-passage odds, day-expected-range stretch), per-book models, the later-in-session re-read, and cost beyond 'target trades flagged' (column below).
Method: pack inputs (79 Asia / 77 NY AM list; NY AM list used for NY PM and London) + 15 stretch inputs (run from the session open in ATR and in stops, run from the 60- and 180-minute swing in ATR, speed decay 5/15 and 15/60, Kendall tau over 300 s and its change over the prior 300 s, vol ratio 300 s vs 3,600 s, Kalman slope / sd / surprise, HMM volatility regime, slow EWMA ratio) + the Hawkes inputs of the v3 tables; pair = LightGBM (200 x 6 leaves) + logistic (C 0.03), mean. Temporal: cuts 2025-12-16, 2026-02-19, 2026-04-15 (train before, test from), 5 seeds; entry-month: 5 folds by month, 5 seeds. Cells with fewer than 30 test entries or 3 full stops are skipped (Asia / NY PM cuts). Flags = the top 5 / 10 per 100 of the evaluated residual entries (line on the same scores; out-of-fold or later-period scores); right = full-stop share of flagged; shrunk k = 25; caught = share of all residual full stops flagged; target trades flagged = share of the residual's target trades flagged. Random pass-through = random scores at the same count; state-only table = smoothed (book, side) full-stop rate from the training data, random tie-break. The table averages the cells (3 cuts x 5 seeds or 5 seeds): 'n residual' is the mean test size. Per-cell csv: ENTRY_RESIDUAL_WITH_TREND_EXGATE_v1.csv.
## Table
| session | split | period | flags per 100 | set | n residual (mean) | residual full stops | base | flags | hits | right | shrunk k=25 | caught share of residual full stops | target trades flagged |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NY AM | temporal (3 cuts x 5 seeds, mean) | last six months | 5 | base inputs | 382 | 119 | 0.312 | 19.0 | 10.6 | 0.558 | 0.418 | 0.089 | 0.016 |
| NY AM | temporal (3 cuts x 5 seeds, mean) | last six months | 5 | base + stretch + Hawkes | 382 | 119 | 0.312 | 19.0 | 9.7 | 0.509 | 0.397 | 0.081 | 0.021 |
| NY AM | temporal (3 cuts x 5 seeds, mean) | last six months | 5 | state-only table (book, side) | 382 | 119 | 0.312 | 19.0 | 11.8 | 0.621 | 0.445 | 0.099 | 0.000 |
| NY AM | temporal (3 cuts x 5 seeds, mean) | last six months | 5 | random (pass-through) | 382 | 119 | 0.312 | 19.0 | 7.5 | 0.396 | 0.348 | 0.063 | 0.042 |
| NY AM | temporal (3 cuts x 5 seeds, mean) | last six months | 10 | base inputs | 382 | 119 | 0.312 | 38.0 | 20.9 | 0.549 | 0.455 | 0.175 | 0.041 |
| NY AM | temporal (3 cuts x 5 seeds, mean) | last six months | 10 | base + stretch + Hawkes | 382 | 119 | 0.312 | 38.0 | 20.9 | 0.551 | 0.456 | 0.176 | 0.043 |
| NY AM | temporal (3 cuts x 5 seeds, mean) | last six months | 10 | state-only table (book, side) | 382 | 119 | 0.312 | 38.0 | 22.2 | 0.584 | 0.476 | 0.187 | 0.000 |
| NY AM | temporal (3 cuts x 5 seeds, mean) | last six months | 10 | random (pass-through) | 382 | 119 | 0.312 | 38.0 | 12.5 | 0.330 | 0.323 | 0.105 | 0.098 |
| NY AM | temporal (3 cuts x 5 seeds, mean) | test pooled | 5 | base inputs | 719 | 216 | 0.300 | 35.7 | 23.9 | 0.675 | 0.517 | 0.111 | 0.011 |
| NY AM | temporal (3 cuts x 5 seeds, mean) | test pooled | 5 | base + stretch + Hawkes | 719 | 216 | 0.300 | 35.7 | 22.9 | 0.644 | 0.500 | 0.106 | 0.013 |
| NY AM | temporal (3 cuts x 5 seeds, mean) | test pooled | 5 | state-only table (book, side) | 719 | 216 | 0.300 | 35.7 | 25.3 | 0.702 | 0.537 | 0.116 | 0.000 |
| NY AM | temporal (3 cuts x 5 seeds, mean) | test pooled | 5 | random (pass-through) | 719 | 216 | 0.300 | 35.7 | 12.7 | 0.355 | 0.333 | 0.059 | 0.045 |
| NY AM | temporal (3 cuts x 5 seeds, mean) | test pooled | 10 | base inputs | 719 | 216 | 0.300 | 71.7 | 43.2 | 0.601 | 0.522 | 0.200 | 0.037 |
| NY AM | temporal (3 cuts x 5 seeds, mean) | test pooled | 10 | base + stretch + Hawkes | 719 | 216 | 0.300 | 71.7 | 43.0 | 0.600 | 0.521 | 0.199 | 0.040 |
| NY AM | temporal (3 cuts x 5 seeds, mean) | test pooled | 10 | state-only table (book, side) | 719 | 216 | 0.300 | 71.7 | 45.3 | 0.629 | 0.543 | 0.209 | 0.000 |
| NY AM | temporal (3 cuts x 5 seeds, mean) | test pooled | 10 | random (pass-through) | 719 | 216 | 0.300 | 71.7 | 22.9 | 0.319 | 0.314 | 0.106 | 0.097 |
| NY AM | entry-month (5 folds x 5 seeds, mean) | last six months | 5 | base inputs | 382 | 119 | 0.312 | 19.0 | 11.6 | 0.611 | 0.441 | 0.097 | 0.002 |
| NY AM | entry-month (5 folds x 5 seeds, mean) | last six months | 5 | base + stretch + Hawkes | 382 | 119 | 0.312 | 19.0 | 12.8 | 0.674 | 0.468 | 0.108 | 0.000 |
| NY AM | entry-month (5 folds x 5 seeds, mean) | last six months | 5 | state-only table (book, side) | 382 | 119 | 0.312 | 19.0 | 11.0 | 0.579 | 0.427 | 0.092 | 0.000 |
| NY AM | entry-month (5 folds x 5 seeds, mean) | last six months | 5 | random (pass-through) | 382 | 119 | 0.312 | 19.0 | 6.4 | 0.337 | 0.322 | 0.054 | 0.045 |
| NY AM | entry-month (5 folds x 5 seeds, mean) | last six months | 10 | base inputs | 382 | 119 | 0.312 | 38.0 | 21.0 | 0.553 | 0.457 | 0.176 | 0.022 |
| NY AM | entry-month (5 folds x 5 seeds, mean) | last six months | 10 | base + stretch + Hawkes | 382 | 119 | 0.312 | 38.0 | 22.2 | 0.584 | 0.476 | 0.187 | 0.025 |
| NY AM | entry-month (5 folds x 5 seeds, mean) | last six months | 10 | state-only table (book, side) | 382 | 119 | 0.312 | 38.0 | 21.4 | 0.563 | 0.463 | 0.180 | 0.000 |
| NY AM | entry-month (5 folds x 5 seeds, mean) | last six months | 10 | random (pass-through) | 382 | 119 | 0.312 | 38.0 | 12.0 | 0.316 | 0.314 | 0.101 | 0.096 |
| NY AM | entry-month (5 folds x 5 seeds, mean) | pooled | 5 | base inputs | 1895 | 478 | 0.252 | 95.0 | 62.2 | 0.655 | 0.571 | 0.130 | 0.005 |
| NY AM | entry-month (5 folds x 5 seeds, mean) | pooled | 5 | base + stretch + Hawkes | 1895 | 478 | 0.252 | 95.0 | 63.8 | 0.672 | 0.584 | 0.133 | 0.005 |
| NY AM | entry-month (5 folds x 5 seeds, mean) | pooled | 5 | state-only table (book, side) | 1895 | 478 | 0.252 | 95.0 | 54.4 | 0.573 | 0.506 | 0.114 | 0.000 |
| NY AM | entry-month (5 folds x 5 seeds, mean) | pooled | 5 | random (pass-through) | 1895 | 478 | 0.252 | 95.0 | 22.2 | 0.234 | 0.238 | 0.046 | 0.052 |
| NY AM | entry-month (5 folds x 5 seeds, mean) | pooled | 10 | base inputs | 1895 | 478 | 0.252 | 190.0 | 116.0 | 0.611 | 0.569 | 0.243 | 0.019 |
| NY AM | entry-month (5 folds x 5 seeds, mean) | pooled | 10 | base + stretch + Hawkes | 1895 | 478 | 0.252 | 190.0 | 117.4 | 0.618 | 0.575 | 0.246 | 0.018 |
| NY AM | entry-month (5 folds x 5 seeds, mean) | pooled | 10 | state-only table (book, side) | 1895 | 478 | 0.252 | 190.0 | 98.2 | 0.517 | 0.486 | 0.205 | 0.000 |
| NY AM | entry-month (5 folds x 5 seeds, mean) | pooled | 10 | random (pass-through) | 1895 | 478 | 0.252 | 190.0 | 48.2 | 0.254 | 0.254 | 0.101 | 0.101 |
| NY PM | temporal (3 cuts x 5 seeds, mean) | last six months | 5 | base inputs | 52 | 4 | 0.077 | 3.0 | 1.8 | 0.600 | 0.133 | 0.450 | 0.000 |
| NY PM | temporal (3 cuts x 5 seeds, mean) | last six months | 5 | base + stretch + Hawkes | 52 | 4 | 0.077 | 3.0 | 1.4 | 0.467 | 0.119 | 0.350 | 0.000 |
| NY PM | temporal (3 cuts x 5 seeds, mean) | last six months | 5 | state-only table (book, side) | 52 | 4 | 0.077 | 3.0 | 0.4 | 0.133 | 0.083 | 0.100 | 0.000 |
| NY PM | temporal (3 cuts x 5 seeds, mean) | last six months | 5 | random (pass-through) | 52 | 4 | 0.077 | 3.0 | 0.1 | 0.044 | 0.073 | 0.033 | 0.000 |
| NY PM | temporal (3 cuts x 5 seeds, mean) | last six months | 10 | base inputs | 52 | 4 | 0.077 | 5.0 | 3.0 | 0.600 | 0.164 | 0.750 | 0.000 |
| NY PM | temporal (3 cuts x 5 seeds, mean) | last six months | 10 | base + stretch + Hawkes | 52 | 4 | 0.077 | 5.0 | 2.9 | 0.587 | 0.162 | 0.733 | 0.000 |
| NY PM | temporal (3 cuts x 5 seeds, mean) | last six months | 10 | state-only table (book, side) | 52 | 4 | 0.077 | 5.0 | 0.5 | 0.107 | 0.082 | 0.133 | 0.000 |
| NY PM | temporal (3 cuts x 5 seeds, mean) | last six months | 10 | random (pass-through) | 52 | 4 | 0.077 | 5.0 | 0.3 | 0.053 | 0.073 | 0.067 | 0.000 |
| NY PM | temporal (3 cuts x 5 seeds, mean) | test pooled | 5 | base inputs | 108 | 14 | 0.131 | 5.7 | 2.9 | 0.507 | 0.201 | 0.203 | 0.000 |
| NY PM | temporal (3 cuts x 5 seeds, mean) | test pooled | 5 | base + stretch + Hawkes | 108 | 14 | 0.131 | 5.7 | 2.7 | 0.440 | 0.192 | 0.174 | 0.000 |
| NY PM | temporal (3 cuts x 5 seeds, mean) | test pooled | 5 | state-only table (book, side) | 108 | 14 | 0.131 | 5.7 | 1.4 | 0.252 | 0.152 | 0.101 | 0.000 |
| NY PM | temporal (3 cuts x 5 seeds, mean) | test pooled | 5 | random (pass-through) | 108 | 14 | 0.131 | 5.7 | 0.7 | 0.113 | 0.128 | 0.045 | 0.000 |
| NY PM | temporal (3 cuts x 5 seeds, mean) | test pooled | 10 | base inputs | 108 | 14 | 0.131 | 10.7 | 4.9 | 0.480 | 0.230 | 0.377 | 0.000 |
| NY PM | temporal (3 cuts x 5 seeds, mean) | test pooled | 10 | base + stretch + Hawkes | 108 | 14 | 0.131 | 10.7 | 4.9 | 0.473 | 0.228 | 0.372 | 0.000 |
| NY PM | temporal (3 cuts x 5 seeds, mean) | test pooled | 10 | state-only table (book, side) | 108 | 14 | 0.131 | 10.7 | 2.4 | 0.220 | 0.158 | 0.163 | 0.000 |
| NY PM | temporal (3 cuts x 5 seeds, mean) | test pooled | 10 | random (pass-through) | 108 | 14 | 0.131 | 10.7 | 0.9 | 0.084 | 0.117 | 0.064 | 0.000 |
| NY PM | entry-month (5 folds x 5 seeds, mean) | last six months | 5 | base inputs | 52 | 4 | 0.077 | 3.0 | 1.6 | 0.533 | 0.126 | 0.400 | 0.000 |
| NY PM | entry-month (5 folds x 5 seeds, mean) | last six months | 5 | base + stretch + Hawkes | 52 | 4 | 0.077 | 3.0 | 1.0 | 0.333 | 0.104 | 0.250 | 0.000 |
| NY PM | entry-month (5 folds x 5 seeds, mean) | last six months | 5 | state-only table (book, side) | 52 | 4 | 0.077 | 3.0 | 0.0 | 0.000 | 0.069 | 0.000 | 0.000 |
| NY PM | entry-month (5 folds x 5 seeds, mean) | last six months | 5 | random (pass-through) | 52 | 4 | 0.077 | 3.0 | 0.4 | 0.133 | 0.083 | 0.100 | 0.000 |
| NY PM | entry-month (5 folds x 5 seeds, mean) | last six months | 10 | base inputs | 52 | 4 | 0.077 | 5.0 | 2.8 | 0.560 | 0.157 | 0.700 | 0.000 |
| NY PM | entry-month (5 folds x 5 seeds, mean) | last six months | 10 | base + stretch + Hawkes | 52 | 4 | 0.077 | 5.0 | 3.0 | 0.600 | 0.164 | 0.750 | 0.000 |
| NY PM | entry-month (5 folds x 5 seeds, mean) | last six months | 10 | state-only table (book, side) | 52 | 4 | 0.077 | 5.0 | 0.0 | 0.000 | 0.064 | 0.000 | 0.000 |
| NY PM | entry-month (5 folds x 5 seeds, mean) | last six months | 10 | random (pass-through) | 52 | 4 | 0.077 | 5.0 | 0.4 | 0.080 | 0.077 | 0.100 | 0.000 |
| NY PM | entry-month (5 folds x 5 seeds, mean) | pooled | 5 | base inputs | 351 | 33 | 0.094 | 18.0 | 8.4 | 0.467 | 0.250 | 0.255 | 0.000 |
| NY PM | entry-month (5 folds x 5 seeds, mean) | pooled | 5 | base + stretch + Hawkes | 351 | 33 | 0.094 | 18.0 | 9.2 | 0.511 | 0.269 | 0.279 | 0.000 |
| NY PM | entry-month (5 folds x 5 seeds, mean) | pooled | 5 | state-only table (book, side) | 351 | 33 | 0.094 | 18.0 | 3.0 | 0.167 | 0.124 | 0.091 | 0.000 |
| NY PM | entry-month (5 folds x 5 seeds, mean) | pooled | 5 | random (pass-through) | 351 | 33 | 0.094 | 18.0 | 2.0 | 0.111 | 0.101 | 0.061 | 0.000 |
| NY PM | entry-month (5 folds x 5 seeds, mean) | pooled | 10 | base inputs | 351 | 33 | 0.094 | 35.0 | 15.4 | 0.440 | 0.296 | 0.467 | 0.000 |
| NY PM | entry-month (5 folds x 5 seeds, mean) | pooled | 10 | base + stretch + Hawkes | 351 | 33 | 0.094 | 35.0 | 16.0 | 0.457 | 0.306 | 0.485 | 0.000 |
| NY PM | entry-month (5 folds x 5 seeds, mean) | pooled | 10 | state-only table (book, side) | 351 | 33 | 0.094 | 35.0 | 5.6 | 0.160 | 0.133 | 0.170 | 0.000 |
| NY PM | entry-month (5 folds x 5 seeds, mean) | pooled | 10 | random (pass-through) | 351 | 33 | 0.094 | 35.0 | 3.6 | 0.103 | 0.099 | 0.109 | 0.000 |
| London | temporal (3 cuts x 5 seeds, mean) | last six months | 5 | base inputs | 393 | 40 | 0.102 | 20.0 | 4.2 | 0.210 | 0.150 | 0.105 | 0.149 |
| London | temporal (3 cuts x 5 seeds, mean) | last six months | 5 | base + stretch + Hawkes | 393 | 40 | 0.102 | 20.0 | 7.1 | 0.357 | 0.215 | 0.178 | 0.119 |
| London | temporal (3 cuts x 5 seeds, mean) | last six months | 5 | state-only table (book, side) | 393 | 40 | 0.102 | 20.0 | 6.6 | 0.330 | 0.203 | 0.165 | 0.108 |
| London | temporal (3 cuts x 5 seeds, mean) | last six months | 5 | random (pass-through) | 393 | 40 | 0.102 | 20.0 | 2.7 | 0.137 | 0.117 | 0.068 | 0.050 |
| London | temporal (3 cuts x 5 seeds, mean) | last six months | 10 | base inputs | 393 | 40 | 0.102 | 39.0 | 8.7 | 0.222 | 0.175 | 0.217 | 0.260 |
| London | temporal (3 cuts x 5 seeds, mean) | last six months | 10 | base + stretch + Hawkes | 393 | 40 | 0.102 | 39.0 | 10.5 | 0.270 | 0.204 | 0.263 | 0.243 |
| London | temporal (3 cuts x 5 seeds, mean) | last six months | 10 | state-only table (book, side) | 393 | 40 | 0.102 | 39.0 | 12.4 | 0.318 | 0.234 | 0.310 | 0.212 |
| London | temporal (3 cuts x 5 seeds, mean) | last six months | 10 | random (pass-through) | 393 | 40 | 0.102 | 39.0 | 4.5 | 0.115 | 0.110 | 0.112 | 0.102 |
| London | temporal (3 cuts x 5 seeds, mean) | test pooled | 5 | base inputs | 733 | 66 | 0.091 | 36.7 | 6.9 | 0.188 | 0.148 | 0.104 | 0.157 |
| London | temporal (3 cuts x 5 seeds, mean) | test pooled | 5 | base + stretch + Hawkes | 733 | 66 | 0.091 | 36.7 | 9.0 | 0.247 | 0.182 | 0.136 | 0.147 |
| London | temporal (3 cuts x 5 seeds, mean) | test pooled | 5 | state-only table (book, side) | 733 | 66 | 0.091 | 36.7 | 10.8 | 0.298 | 0.212 | 0.164 | 0.115 |
| London | temporal (3 cuts x 5 seeds, mean) | test pooled | 5 | random (pass-through) | 733 | 66 | 0.091 | 36.7 | 3.5 | 0.100 | 0.095 | 0.055 | 0.045 |
| London | temporal (3 cuts x 5 seeds, mean) | test pooled | 10 | base inputs | 733 | 66 | 0.091 | 73.3 | 14.9 | 0.201 | 0.173 | 0.222 | 0.276 |
| London | temporal (3 cuts x 5 seeds, mean) | test pooled | 10 | base + stretch + Hawkes | 733 | 66 | 0.091 | 73.3 | 17.9 | 0.245 | 0.205 | 0.270 | 0.264 |
| London | temporal (3 cuts x 5 seeds, mean) | test pooled | 10 | state-only table (book, side) | 733 | 66 | 0.091 | 73.3 | 21.7 | 0.297 | 0.244 | 0.329 | 0.226 |
| London | temporal (3 cuts x 5 seeds, mean) | test pooled | 10 | random (pass-through) | 733 | 66 | 0.091 | 73.3 | 6.3 | 0.087 | 0.088 | 0.097 | 0.103 |
| London | entry-month (5 folds x 5 seeds, mean) | last six months | 5 | base inputs | 393 | 40 | 0.102 | 20.0 | 5.4 | 0.270 | 0.177 | 0.135 | 0.143 |
| London | entry-month (5 folds x 5 seeds, mean) | last six months | 5 | base + stretch + Hawkes | 393 | 40 | 0.102 | 20.0 | 6.6 | 0.330 | 0.203 | 0.165 | 0.128 |
| London | entry-month (5 folds x 5 seeds, mean) | last six months | 5 | state-only table (book, side) | 393 | 40 | 0.102 | 20.0 | 7.2 | 0.360 | 0.217 | 0.180 | 0.114 |
| London | entry-month (5 folds x 5 seeds, mean) | last six months | 5 | random (pass-through) | 393 | 40 | 0.102 | 20.0 | 2.8 | 0.140 | 0.119 | 0.070 | 0.051 |
| London | entry-month (5 folds x 5 seeds, mean) | last six months | 10 | base inputs | 393 | 40 | 0.102 | 39.0 | 12.8 | 0.328 | 0.240 | 0.320 | 0.253 |
| London | entry-month (5 folds x 5 seeds, mean) | last six months | 10 | base + stretch + Hawkes | 393 | 40 | 0.102 | 39.0 | 14.2 | 0.364 | 0.262 | 0.355 | 0.229 |
| London | entry-month (5 folds x 5 seeds, mean) | last six months | 10 | state-only table (book, side) | 393 | 40 | 0.102 | 39.0 | 11.2 | 0.287 | 0.215 | 0.280 | 0.229 |
| London | entry-month (5 folds x 5 seeds, mean) | last six months | 10 | random (pass-through) | 393 | 40 | 0.102 | 39.0 | 5.2 | 0.133 | 0.121 | 0.130 | 0.088 |
| London | entry-month (5 folds x 5 seeds, mean) | pooled | 5 | base inputs | 1643 | 137 | 0.083 | 82.0 | 21.0 | 0.256 | 0.216 | 0.153 | 0.161 |
| London | entry-month (5 folds x 5 seeds, mean) | pooled | 5 | base + stretch + Hawkes | 1643 | 137 | 0.083 | 82.0 | 22.0 | 0.268 | 0.225 | 0.161 | 0.155 |
| London | entry-month (5 folds x 5 seeds, mean) | pooled | 5 | state-only table (book, side) | 1643 | 137 | 0.083 | 82.0 | 14.6 | 0.178 | 0.156 | 0.107 | 0.118 |
| London | entry-month (5 folds x 5 seeds, mean) | pooled | 5 | random (pass-through) | 1643 | 137 | 0.083 | 82.0 | 7.8 | 0.095 | 0.092 | 0.057 | 0.053 |
| London | entry-month (5 folds x 5 seeds, mean) | pooled | 10 | base inputs | 1643 | 137 | 0.083 | 164.0 | 40.4 | 0.246 | 0.225 | 0.295 | 0.293 |
| London | entry-month (5 folds x 5 seeds, mean) | pooled | 10 | base + stretch + Hawkes | 1643 | 137 | 0.083 | 164.0 | 43.2 | 0.263 | 0.240 | 0.315 | 0.292 |
| London | entry-month (5 folds x 5 seeds, mean) | pooled | 10 | state-only table (book, side) | 1643 | 137 | 0.083 | 164.0 | 34.4 | 0.210 | 0.193 | 0.251 | 0.220 |
| London | entry-month (5 folds x 5 seeds, mean) | pooled | 10 | random (pass-through) | 1643 | 137 | 0.083 | 164.0 | 15.2 | 0.093 | 0.091 | 0.111 | 0.099 |
| Asia | temporal (3 cuts x 5 seeds, mean) | last six months | 5 | base inputs | 50 | 14 | 0.280 | 2.0 | 0.0 | 0.000 | 0.259 | 0.000 | 0.105 |
| Asia | temporal (3 cuts x 5 seeds, mean) | last six months | 5 | base + stretch + Hawkes | 50 | 14 | 0.280 | 2.0 | 0.0 | 0.000 | 0.259 | 0.000 | 0.105 |
| Asia | temporal (3 cuts x 5 seeds, mean) | last six months | 5 | state-only table (book, side) | 50 | 14 | 0.280 | 2.0 | 0.5 | 0.267 | 0.279 | 0.038 | 0.056 |
| Asia | temporal (3 cuts x 5 seeds, mean) | last six months | 5 | random (pass-through) | 50 | 14 | 0.280 | 2.0 | 0.1 | 0.067 | 0.264 | 0.010 | 0.049 |
| Asia | temporal (3 cuts x 5 seeds, mean) | last six months | 10 | base inputs | 50 | 14 | 0.280 | 5.0 | 0.7 | 0.133 | 0.256 | 0.048 | 0.225 |
| Asia | temporal (3 cuts x 5 seeds, mean) | last six months | 10 | base + stretch + Hawkes | 50 | 14 | 0.280 | 5.0 | 0.7 | 0.133 | 0.256 | 0.048 | 0.214 |
| Asia | temporal (3 cuts x 5 seeds, mean) | last six months | 10 | state-only table (book, side) | 50 | 14 | 0.280 | 5.0 | 1.3 | 0.253 | 0.276 | 0.090 | 0.126 |
| Asia | temporal (3 cuts x 5 seeds, mean) | last six months | 10 | random (pass-through) | 50 | 14 | 0.280 | 5.0 | 0.9 | 0.187 | 0.264 | 0.067 | 0.112 |
| Asia | temporal (3 cuts x 5 seeds, mean) | test pooled | 5 | base inputs | 93 | 23 | 0.253 | 4.7 | 1.0 | 0.222 | 0.248 | 0.044 | 0.118 |
| Asia | temporal (3 cuts x 5 seeds, mean) | test pooled | 5 | base + stretch + Hawkes | 93 | 23 | 0.253 | 4.7 | 1.7 | 0.378 | 0.272 | 0.074 | 0.095 |
| Asia | temporal (3 cuts x 5 seeds, mean) | test pooled | 5 | state-only table (book, side) | 93 | 23 | 0.253 | 4.7 | 1.3 | 0.283 | 0.258 | 0.057 | 0.065 |
| Asia | temporal (3 cuts x 5 seeds, mean) | test pooled | 5 | random (pass-through) | 93 | 23 | 0.253 | 4.7 | 0.8 | 0.167 | 0.240 | 0.034 | 0.056 |
| Asia | temporal (3 cuts x 5 seeds, mean) | test pooled | 10 | base inputs | 93 | 23 | 0.253 | 9.3 | 2.9 | 0.299 | 0.269 | 0.123 | 0.209 |
| Asia | temporal (3 cuts x 5 seeds, mean) | test pooled | 10 | base + stretch + Hawkes | 93 | 23 | 0.253 | 9.3 | 3.2 | 0.330 | 0.277 | 0.135 | 0.193 |
| Asia | temporal (3 cuts x 5 seeds, mean) | test pooled | 10 | state-only table (book, side) | 93 | 23 | 0.253 | 9.3 | 2.8 | 0.291 | 0.266 | 0.119 | 0.133 |
| Asia | temporal (3 cuts x 5 seeds, mean) | test pooled | 10 | random (pass-through) | 93 | 23 | 0.253 | 9.3 | 2.0 | 0.217 | 0.244 | 0.086 | 0.109 |
| Asia | entry-month (5 folds x 5 seeds, mean) | last six months | 5 | base inputs | 50 | 14 | 0.280 | 2.0 | 0.0 | 0.000 | 0.259 | 0.000 | 0.105 |
| Asia | entry-month (5 folds x 5 seeds, mean) | last six months | 5 | base + stretch + Hawkes | 50 | 14 | 0.280 | 2.0 | 0.2 | 0.100 | 0.267 | 0.014 | 0.095 |
| Asia | entry-month (5 folds x 5 seeds, mean) | last six months | 5 | state-only table (book, side) | 50 | 14 | 0.280 | 2.0 | 0.4 | 0.200 | 0.274 | 0.029 | 0.042 |
| Asia | entry-month (5 folds x 5 seeds, mean) | last six months | 5 | random (pass-through) | 50 | 14 | 0.280 | 2.0 | 0.8 | 0.400 | 0.289 | 0.057 | 0.042 |
| Asia | entry-month (5 folds x 5 seeds, mean) | last six months | 10 | base inputs | 50 | 14 | 0.280 | 5.0 | 2.0 | 0.400 | 0.300 | 0.143 | 0.158 |
| Asia | entry-month (5 folds x 5 seeds, mean) | last six months | 10 | base + stretch + Hawkes | 50 | 14 | 0.280 | 5.0 | 1.0 | 0.200 | 0.267 | 0.071 | 0.211 |
| Asia | entry-month (5 folds x 5 seeds, mean) | last six months | 10 | state-only table (book, side) | 50 | 14 | 0.280 | 5.0 | 1.8 | 0.360 | 0.293 | 0.129 | 0.116 |
| Asia | entry-month (5 folds x 5 seeds, mean) | last six months | 10 | random (pass-through) | 50 | 14 | 0.280 | 5.0 | 1.8 | 0.360 | 0.293 | 0.129 | 0.084 |
| Asia | entry-month (5 folds x 5 seeds, mean) | pooled | 5 | base inputs | 310 | 39 | 0.126 | 16.0 | 5.2 | 0.325 | 0.204 | 0.133 | 0.146 |
| Asia | entry-month (5 folds x 5 seeds, mean) | pooled | 5 | base + stretch + Hawkes | 310 | 39 | 0.126 | 16.0 | 5.0 | 0.312 | 0.199 | 0.128 | 0.149 |
| Asia | entry-month (5 folds x 5 seeds, mean) | pooled | 5 | state-only table (book, side) | 310 | 39 | 0.126 | 16.0 | 1.2 | 0.075 | 0.106 | 0.031 | 0.060 |
| Asia | entry-month (5 folds x 5 seeds, mean) | pooled | 5 | random (pass-through) | 310 | 39 | 0.126 | 16.0 | 1.6 | 0.100 | 0.116 | 0.041 | 0.054 |
| Asia | entry-month (5 folds x 5 seeds, mean) | pooled | 10 | base inputs | 310 | 39 | 0.126 | 31.0 | 8.4 | 0.271 | 0.206 | 0.215 | 0.281 |
| Asia | entry-month (5 folds x 5 seeds, mean) | pooled | 10 | base + stretch + Hawkes | 310 | 39 | 0.126 | 31.0 | 8.8 | 0.284 | 0.213 | 0.226 | 0.281 |
| Asia | entry-month (5 folds x 5 seeds, mean) | pooled | 10 | state-only table (book, side) | 310 | 39 | 0.126 | 31.0 | 2.8 | 0.090 | 0.106 | 0.072 | 0.149 |
| Asia | entry-month (5 folds x 5 seeds, mean) | pooled | 10 | random (pass-through) | 310 | 39 | 0.126 | 31.0 | 4.8 | 0.155 | 0.142 | 0.123 | 0.084 |
