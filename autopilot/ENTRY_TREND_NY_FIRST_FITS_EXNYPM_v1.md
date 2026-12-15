# JOB 1 (order 1748Z): NY AM and NY PM entry trend fits beside the 3-minute trail rule (EX-NYPM, 15 Dec 2026; first fits, no pack)

Rows: EX-GATE's ENTRY_MODEL_TABLE_{NYAM,NYPM}_v2 (one row per bare trade, inputs at the signal second: V2b inputs, the 1 / 3 / 5 / 15-minute trail readings, side-signed moves over 5 / 15 / 60 minutes and since the open; EX-GATE's sweep dropped the HMM / Kalman / EWMA regime and stretch inputs for no gain, and a NY entry-level robust-speed input was not built). 104 to 105 inputs. Labels: A1 = the trade ends at its full stop and never reached +0.2 R (straight to stop); A2 = ends at its full stop with best excursion below 0.5 R. Folds: month index mod 5, out-of-fold. Groups (EX-GATE's DRAFT book types, relay to confirm): non-fade books vs the 3-minute trail rule (flag = the entry is against the 3-minute trail side); fade / level books vs the state-only rate. Last six months = entry from 2026-06-14. 4 families tried per label and group (extremely randomised trees, random forest, additive spline logistic, boosted trees with min leaf 20), one setting each. FLAGS: the model flags the top 5 / 10 / 20 per 100 entries of its group (the firing floor is 5 per 100); right = the flagged entry did end as the label says; the baseline row is the trail rule (binary flag, its own rate) and, for matched rates, the rule's / state-only out-of-fold score cut at the same rate. Shrunk right (k = 25) = (right x n + p0 x 25) / (n + 25) with p0 = the baseline's right at the same flag rate, n = number of flags.

### NY AM, non-fade books (baseline: the 3-minute trail rule), A1 straight to stop (2,697 entries; base rate 0.118, last six months 0.154)

Trail rule (3 minutes): flags 29.7 per 100 entries, right 0.111 (last six months 0.135 at 29.9 per 100); target trades flagged per 100 entries 12.9. Rule out-of-fold score AUC 0.566 (last six months 0.503).

| family | AUC / last six months | right at 5 / 10 / 20 flags per 100 | shrunk right (k 25) at 5 / 10 / 20 | last six months right at the same lines | baseline right at 5 / 10 / 20 |
|---|---|---|---|---|---|
| extremely randomised trees | 0.627 / 0.527 | 0.17 / 0.19 / 0.17 (n 134 / 269 / 539) | 0.17 / 0.19 / 0.17 | 0.28 / 0.22 / 0.16 | 0.17 / 0.19 / 0.15 |
| random forest | 0.639 / 0.540 | 0.17 / 0.20 / 0.17 (n 134 / 269 / 539) | 0.17 / 0.20 / 0.17 | 0.17 / 0.21 / 0.15 | 0.17 / 0.19 / 0.15 |
| additive (spline) logistic | 0.635 / 0.553 | 0.19 / 0.19 / 0.17 (n 134 / 269 / 539) | 0.18 / 0.19 / 0.17 | 0.16 / 0.18 / 0.18 | 0.17 / 0.19 / 0.15 |
| boosted trees (LightGBM, min leaf 20) | 0.645 / 0.560 | 0.21 / 0.21 / 0.19 (n 134 / 269 / 539) | 0.20 / 0.21 / 0.18 | 0.14 / 0.20 / 0.18 | 0.17 / 0.19 / 0.15 |

### NY AM, non-fade books (baseline: the 3-minute trail rule), A2 full stop below +0.5 R (2,697 entries; base rate 0.209, last six months 0.268)

Trail rule (3 minutes): flags 29.7 per 100 entries, right 0.216 (last six months 0.276 at 29.9 per 100); target trades flagged per 100 entries 12.9. Rule out-of-fold score AUC 0.609 (last six months 0.524).

| family | AUC / last six months | right at 5 / 10 / 20 flags per 100 | shrunk right (k 25) at 5 / 10 / 20 | last six months right at the same lines | baseline right at 5 / 10 / 20 |
|---|---|---|---|---|---|
| extremely randomised trees | 0.688 / 0.605 | 0.38 / 0.35 / 0.35 (n 134 / 269 / 539) | 0.36 / 0.34 / 0.35 | 0.34 / 0.37 / 0.35 | 0.24 / 0.26 / 0.29 |
| random forest | 0.679 / 0.579 | 0.38 / 0.34 / 0.33 (n 134 / 269 / 539) | 0.36 / 0.34 / 0.33 | 0.36 / 0.33 / 0.30 | 0.24 / 0.26 / 0.29 |
| additive (spline) logistic | 0.683 / 0.605 | 0.37 / 0.37 / 0.35 (n 134 / 269 / 539) | 0.35 / 0.36 / 0.35 | 0.36 / 0.36 / 0.34 | 0.24 / 0.26 / 0.29 |
| boosted trees (LightGBM, min leaf 20) | 0.685 / 0.607 | 0.36 / 0.36 / 0.34 (n 134 / 269 / 539) | 0.34 / 0.35 / 0.33 | 0.33 / 0.37 / 0.31 | 0.24 / 0.26 / 0.29 |

### NY AM, fade / level books, draft (baseline: state-only rate), A1 straight to stop (1,549 entries; base rate 0.125, last six months 0.119)

State-only baseline AUC 0.524 (last six months 0.536).

| family | AUC / last six months | right at 5 / 10 / 20 flags per 100 | shrunk right (k 25) at 5 / 10 / 20 | last six months right at the same lines | baseline right at 5 / 10 / 20 |
|---|---|---|---|---|---|
| extremely randomised trees | 0.522 / 0.562 | 0.10 / 0.12 / 0.13 (n 77 / 154 / 309) | 0.11 / 0.13 / 0.13 | 0.11 / 0.18 / 0.18 | 0.13 / 0.19 / 0.13 |
| random forest | 0.492 / 0.496 | 0.10 / 0.13 / 0.10 (n 77 / 154 / 309) | 0.11 / 0.14 / 0.10 | 0.07 / 0.16 / 0.09 | 0.13 / 0.19 / 0.13 |
| additive (spline) logistic | 0.515 / 0.556 | 0.08 / 0.10 / 0.11 (n 77 / 154 / 309) | 0.09 / 0.12 / 0.11 | 0.14 / 0.12 / 0.10 | 0.13 / 0.19 / 0.13 |
| boosted trees (LightGBM, min leaf 20) | 0.495 / 0.541 | 0.05 / 0.12 / 0.12 (n 77 / 154 / 309) | 0.07 / 0.13 / 0.12 | 0.05 / 0.18 / 0.14 | 0.13 / 0.19 / 0.13 |

### NY AM, fade / level books, draft (baseline: state-only rate), A2 full stop below +0.5 R (1,549 entries; base rate 0.218, last six months 0.214)

State-only baseline AUC 0.557 (last six months 0.594).

| family | AUC / last six months | right at 5 / 10 / 20 flags per 100 | shrunk right (k 25) at 5 / 10 / 20 | last six months right at the same lines | baseline right at 5 / 10 / 20 |
|---|---|---|---|---|---|
| extremely randomised trees | 0.589 / 0.611 | 0.22 / 0.24 / 0.25 (n 77 / 154 / 309) | 0.22 / 0.24 / 0.25 | 0.26 / 0.29 / 0.28 | 0.23 / 0.24 / 0.26 |
| random forest | 0.572 / 0.596 | 0.23 / 0.23 / 0.23 (n 77 / 154 / 309) | 0.23 / 0.23 / 0.23 | 0.21 / 0.25 / 0.26 | 0.23 / 0.24 / 0.26 |
| additive (spline) logistic | 0.590 / 0.626 | 0.18 / 0.25 / 0.26 (n 77 / 154 / 309) | 0.19 / 0.24 / 0.26 | 0.17 / 0.27 / 0.28 | 0.23 / 0.24 / 0.26 |
| boosted trees (LightGBM, min leaf 20) | 0.564 / 0.544 | 0.19 / 0.22 / 0.25 (n 77 / 154 / 309) | 0.20 / 0.22 / 0.25 | 0.14 / 0.24 / 0.24 | 0.23 / 0.24 / 0.26 |

### NY PM, non-fade books (baseline: the 3-minute trail rule), A1 straight to stop (1,723 entries; base rate 0.099, last six months 0.102)

Trail rule (3 minutes): flags 50.8 per 100 entries, right 0.087 (last six months 0.095 at 55.4 per 100); target trades flagged per 100 entries 6.8. Rule out-of-fold score AUC 0.658 (last six months 0.643).

| family | AUC / last six months | right at 5 / 10 / 20 flags per 100 | shrunk right (k 25) at 5 / 10 / 20 | last six months right at the same lines | baseline right at 5 / 10 / 20 |
|---|---|---|---|---|---|
| extremely randomised trees | 0.702 / 0.658 | 0.15 / 0.14 / 0.17 (n 86 / 172 / 344) | 0.14 / 0.14 / 0.16 | 0.16 / 0.13 / 0.15 | 0.11 / 0.13 / 0.15 |
| random forest | 0.696 / 0.650 | 0.15 / 0.16 / 0.19 (n 86 / 172 / 344) | 0.14 / 0.15 / 0.19 | 0.18 / 0.18 / 0.17 | 0.11 / 0.13 / 0.15 |
| additive (spline) logistic | 0.684 / 0.638 | 0.13 / 0.15 / 0.17 (n 86 / 172 / 344) | 0.12 / 0.15 / 0.17 | 0.14 / 0.13 / 0.14 | 0.11 / 0.13 / 0.15 |
| boosted trees (LightGBM, min leaf 20) | 0.697 / 0.676 | 0.17 / 0.18 / 0.18 (n 86 / 172 / 344) | 0.16 / 0.17 / 0.18 | 0.19 / 0.18 / 0.16 | 0.11 / 0.13 / 0.15 |

### NY PM, non-fade books (baseline: the 3-minute trail rule), A2 full stop below +0.5 R (1,723 entries; base rate 0.158, last six months 0.175)

Trail rule (3 minutes): flags 50.8 per 100 entries, right 0.139 (last six months 0.165 at 55.4 per 100); target trades flagged per 100 entries 6.8. Rule out-of-fold score AUC 0.687 (last six months 0.699).

| family | AUC / last six months | right at 5 / 10 / 20 flags per 100 | shrunk right (k 25) at 5 / 10 / 20 | last six months right at the same lines | baseline right at 5 / 10 / 20 |
|---|---|---|---|---|---|
| extremely randomised trees | 0.713 / 0.707 | 0.25 / 0.25 / 0.26 (n 86 / 172 / 344) | 0.25 / 0.25 / 0.26 | 0.27 / 0.25 / 0.27 | 0.23 / 0.24 / 0.25 |
| random forest | 0.710 / 0.711 | 0.24 / 0.28 / 0.27 (n 86 / 172 / 344) | 0.24 / 0.27 / 0.27 | 0.39 / 0.27 / 0.30 | 0.23 / 0.24 / 0.25 |
| additive (spline) logistic | 0.702 / 0.691 | 0.16 / 0.23 / 0.26 (n 86 / 172 / 344) | 0.18 / 0.23 / 0.26 | 0.20 / 0.23 / 0.26 | 0.23 / 0.24 / 0.25 |
| boosted trees (LightGBM, min leaf 20) | 0.715 / 0.689 | 0.25 / 0.22 / 0.26 (n 86 / 172 / 344) | 0.25 / 0.22 / 0.26 | 0.25 / 0.24 / 0.26 | 0.23 / 0.24 / 0.25 |

### NY PM, fade / level books, draft (baseline: state-only rate), A1 straight to stop (891 entries; base rate 0.135, last six months 0.128)

State-only baseline AUC 0.468 (last six months 0.397).

| family | AUC / last six months | right at 5 / 10 / 20 flags per 100 | shrunk right (k 25) at 5 / 10 / 20 | last six months right at the same lines | baseline right at 5 / 10 / 20 |
|---|---|---|---|---|---|
| extremely randomised trees | 0.562 / 0.470 | 0.27 / 0.20 / 0.19 (n 44 / 89 / 178) | 0.19 / 0.17 / 0.18 | 0.18 / 0.17 / 0.17 | 0.06 / 0.07 / 0.08 |
| random forest | 0.532 / 0.469 | 0.18 / 0.19 / 0.15 (n 44 / 89 / 178) | 0.14 / 0.16 / 0.14 | 0.27 / 0.25 / 0.11 | 0.06 / 0.07 / 0.08 |
| additive (spline) logistic | 0.587 / 0.524 | 0.33 / 0.28 / 0.20 (n 44 / 89 / 178) | 0.24 / 0.23 / 0.18 | 0.30 / 0.24 / 0.17 | 0.06 / 0.07 / 0.08 |
| boosted trees (LightGBM, min leaf 20) | 0.521 / 0.398 | 0.16 / 0.12 / 0.13 (n 44 / 89 / 178) | 0.12 / 0.11 / 0.12 | 0.08 / 0.05 / 0.11 | 0.06 / 0.07 / 0.08 |

### NY PM, fade / level books, draft (baseline: state-only rate), A2 full stop below +0.5 R (891 entries; base rate 0.247, last six months 0.267)

State-only baseline AUC 0.516 (last six months 0.525).

| family | AUC / last six months | right at 5 / 10 / 20 flags per 100 | shrunk right (k 25) at 5 / 10 / 20 | last six months right at the same lines | baseline right at 5 / 10 / 20 |
|---|---|---|---|---|---|
| extremely randomised trees | 0.642 / 0.583 | 0.40 / 0.37 / 0.34 (n 44 / 89 / 178) | 0.36 / 0.35 / 0.33 | 0.33 / 0.38 / 0.30 | 0.28 / 0.30 / 0.27 |
| random forest | 0.623 / 0.595 | 0.36 / 0.42 / 0.36 (n 44 / 89 / 178) | 0.33 / 0.40 / 0.35 | 0.40 / 0.42 / 0.37 | 0.28 / 0.30 / 0.27 |
| additive (spline) logistic | 0.638 / 0.599 | 0.51 / 0.46 / 0.39 (n 44 / 89 / 178) | 0.43 / 0.42 / 0.37 | 0.43 / 0.42 / 0.38 | 0.28 / 0.30 / 0.27 |
| boosted trees (LightGBM, min leaf 20) | 0.611 / 0.568 | 0.36 / 0.30 / 0.35 (n 44 / 89 / 178) | 0.33 / 0.30 / 0.34 | 0.32 / 0.31 / 0.34 | 0.28 / 0.30 / 0.27 |

## Reading (4 families tried per cell; the live NY record is the judge)
- NY AM non-fade books, A2: all four families beat the 3-minute trail rule on ranking (AUC 0.68 to 0.69 against 0.61; last six months 0.58 to 0.61 against 0.52) and at 5 to 20 flags per 100 the right share is 0.34 to 0.38 against a base rate of 0.21 and 0.24 to 0.29 for the rule-score baseline at the same rates: a real but modest edge (about +10 points of right share over the baseline, shrunk 0.30 to 0.35), well under any 0.70 dial; the rule itself flags 30 per 100 with right 0.22 (no better than the base rate). A1 (straight to stop) is weak: right 0.17 to 0.21 against 0.12 base.
- NY PM non-fade books: the model barely beats the rule score on A2 (right 0.22 to 0.28 against 0.23 to 0.25 for the matched baseline) and on A1 (0.13 to 0.19 against 0.11 to 0.15): nothing to carry. The rule flags 51 per 100 of the entries here with right 0.14 against base 0.16: no information.
- Fade / level books: NY AM no gain (right at the base rate or below); NY PM (891 entries, 4 to 8 flags per 100 means 40 to 180 flags) A2 shows right 0.36 to 0.51 against a 0.25 base and a state-only 0.27 to 0.30 (spline logistic 0.51 at 5 per 100 on n = 45; extremely randomised trees 0.40 / 0.37 / 0.34): small samples; the draft fade list is one book (NP-DELTA); read as a candidate only.
- Not built: the entry pack (odds, dials, vectors, recipes, parity): the right shares are 0.17 to 0.51, so no cell could reach the 0.70 / 0.80 / 0.85 dial floors; under the 1748Z rule (flags >= 5 per 100 and right shown beside) the NY AM non-fade A2 trees are the only cell that could ship as an information-only number: say whether the relay wants a pack at right 0.35. Source: /tmp/rb/wb/job1_entry_ny.py, job1_entry_NYAM.json, job1_entry_NYPM.json.
