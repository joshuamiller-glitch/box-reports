# BOOK_TIME_TABLE_REPLICA_EXNYPM_v1: my replication of EX-GATE's book x time-of-session table against the model (EX-NYPM, 16 Dec 2026; research only; counts and shares)

Own code (/mnt/l2/l2vast/_exnypm_box1/book_time_replica.py). Same design as his page: cells (book, side) | (book, 15-min bucket of S3_sess_min) | (book, 30-min bucket) | (book, side, 30-min bucket); score = the RAW training full-stop share of the cell (no smoothing here: my earlier quick run used k = 5 smoothing), cells with n < 30 never flag; flags = the k = rate x N highest scores, the last cell filled at random (20 draws averaged); model = LightGBM + logistic pair refit (pack recipe; ENTRY_MODEL_TABLE v2; v2n / v3n themselves were not available to me, so the pair is the v1r-type recipe, out of fold in the fold windows); S3_sess_min = minutes since 08:30 ET (NY AM) / since 18:00 ET (Asia) as in the tables. Windows: 5 entry-month folds (pooled out-of-fold scores) all entries and last six months; temporal cut 2026-04-15 (train before) last six months; NEVER-SEEN = the 372 Asia / 81 NY AM entries of EX-GATE's scored csv (table frozen on the lab entries before 11-05; the model row = the pack odds in his csv, i.e. the pack he scored). Right = full-stop share of flagged; also caught / target flagged at 7.3. Rates 3 / 5 / 7.3 / 10 / 15 per 100.

### Asia: folds, all entries (N = 5691)

| method | 3 | 5 | 7.3 | 10 | 15 | at 7.3: caught / target flagged |
|---|---|---|---|---|---|---|
| book x side | 0.50 | 0.49 | 0.51 | 0.52 | 0.54 | 0.16 / 0.04 |
| book x bucket15 | 0.59 | 0.59 | 0.56 | 0.50 | 0.40 | 0.17 / 0.07 |
| book x bucket30 | 0.55 | 0.59 | 0.60 | 0.60 | 0.56 | 0.19 / 0.07 |
| book x side x bucket30 | 0.55 | 0.58 | 0.62 | 0.53 | 0.43 | 0.19 / 0.07 |
| model pair | 0.76 | 0.77 | 0.74 | 0.69 | 0.62 | 0.23 / 0.09 |

### Asia: folds, last six months (N = 1446)

| method | 3 | 5 | 7.3 | 10 | 15 | at 7.3: caught / target flagged |
|---|---|---|---|---|---|---|
| book x side | 0.71 | 0.75 | 0.76 | 0.73 | 0.71 | 0.17 / 0.04 |
| book x bucket15 | 0.78 | 0.81 | 0.69 | 0.58 | 0.48 | 0.15 / 0.07 |
| book x bucket30 | 0.73 | 0.77 | 0.78 | 0.78 | 0.71 | 0.17 / 0.07 |
| book x side x bucket30 | 0.71 | 0.78 | 0.70 | 0.63 | 0.50 | 0.16 / 0.07 |
| model pair | 0.84 | 0.78 | 0.77 | 0.77 | 0.73 | 0.17 / 0.07 |

### Asia: temporal 04-15, last six months (N = 1446)

| method | 3 | 5 | 7.3 | 10 | 15 | at 7.3: caught / target flagged |
|---|---|---|---|---|---|---|
| book x side | 0.73 | 0.72 | 0.72 | 0.72 | 0.72 | 0.16 / 0.04 |
| book x bucket15 | 0.82 | 0.82 | 0.67 | 0.58 | 0.49 | 0.15 / 0.06 |
| book x bucket30 | 0.78 | 0.80 | 0.79 | 0.77 | 0.69 | 0.18 / 0.07 |
| book x side x bucket30 | 0.76 | 0.79 | 0.72 | 0.61 | 0.51 | 0.16 / 0.06 |
| model pair | 0.79 | 0.81 | 0.77 | 0.76 | 0.72 | 0.17 / 0.07 |

### Asia: NEVER-SEEN 11-05..12-09 (model = the pack odds in the scored csv) (N = 372)

| method | 3 | 5 | 7.3 | 10 | 15 | at 7.3: caught / target flagged |
|---|---|---|---|---|---|---|
| book x side | 0.74 | 0.69 | 0.69 | 0.71 | 0.74 | 0.12 / 0.08 |
| book x bucket15 | 0.34 | 0.54 | 0.63 | 0.70 | 0.67 | 0.11 / 0.10 |
| book x bucket30 | 0.49 | 0.59 | 0.67 | 0.70 | 0.75 | 0.12 / 0.10 |
| book x side x bucket30 | 0.64 | 0.72 | 0.67 | 0.73 | 0.64 | 0.12 / 0.10 |
| model pair | 0.82 | 0.79 | 0.89 | 0.84 | 0.75 | 0.16 / 0.03 |

### NY AM: folds, all entries (N = 2697)

| method | 3 | 5 | 7.3 | 10 | 15 | at 7.3: caught / target flagged |
|---|---|---|---|---|---|---|
| book x side | 0.57 | 0.60 | 0.63 | 0.59 | 0.55 | 0.17 / 0.00 |
| book x bucket15 | 0.60 | 0.62 | 0.62 | 0.63 | 0.60 | 0.17 / 0.00 |
| book x bucket30 | 0.56 | 0.57 | 0.59 | 0.59 | 0.61 | 0.16 / 0.00 |
| book x side x bucket30 | 0.67 | 0.69 | 0.66 | 0.63 | 0.61 | 0.18 / 0.00 |
| model pair | 0.69 | 0.66 | 0.67 | 0.63 | 0.59 | 0.18 / 0.01 |

### NY AM: folds, last six months (N = 545)

| method | 3 | 5 | 7.3 | 10 | 15 | at 7.3: caught / target flagged |
|---|---|---|---|---|---|---|
| book x side | 0.48 | 0.56 | 0.62 | 0.64 | 0.62 | 0.14 / 0.00 |
| book x bucket15 | 0.81 | 0.75 | 0.74 | 0.72 | 0.64 | 0.17 / 0.00 |
| book x bucket30 | 0.81 | 0.74 | 0.75 | 0.75 | 0.62 | 0.17 / 0.00 |
| book x side x bucket30 | 0.88 | 0.80 | 0.76 | 0.74 | 0.60 | 0.17 / 0.00 |
| model pair | 0.62 | 0.67 | 0.68 | 0.69 | 0.60 | 0.15 / 0.00 |

### NY AM: temporal 04-15, last six months (N = 545)

| method | 3 | 5 | 7.3 | 10 | 15 | at 7.3: caught / target flagged |
|---|---|---|---|---|---|---|
| book x side | 0.61 | 0.62 | 0.63 | 0.63 | 0.62 | 0.14 / 0.00 |
| book x bucket15 | 0.72 | 0.69 | 0.72 | 0.65 | 0.65 | 0.16 / 0.00 |
| book x bucket30 | 0.79 | 0.74 | 0.76 | 0.75 | 0.62 | 0.17 / 0.00 |
| book x side x bucket30 | 0.80 | 0.81 | 0.77 | 0.74 | 0.65 | 0.17 / 0.00 |
| model pair | 0.56 | 0.67 | 0.70 | 0.63 | 0.60 | 0.16 / 0.00 |

### NY AM: NEVER-SEEN 11-05..12-09 (model = the pack odds in the scored csv) (N = 81)

| method | 3 | 5 | 7.3 | 10 | 15 | at 7.3: caught / target flagged |
|---|---|---|---|---|---|---|
| book x side | 0.23 | 0.42 | 0.53 | 0.60 | 0.55 | 0.15 / 0.00 |
| book x bucket15 | 1.00 | 0.75 | 0.54 | 0.47 | 0.40 | 0.15 / 0.01 |
| book x bucket30 | 1.00 | 0.75 | 0.67 | 0.62 | 0.54 | 0.19 / 0.00 |
| book x side x bucket30 | 1.00 | 0.75 | 0.73 | 0.66 | 0.52 | 0.21 / 0.01 |
| model pair | 0.50 | 0.50 | 0.50 | 0.38 | 0.42 | 0.14 / 0.00 |

### Bootstrap stability of the (book, 30-min bucket) cells (300 resamples of the entries, cells re-scored, flagged set re-picked at 7.3 per 100 of all entries)

- NYAM: flagged cells in the full data: NY-OFI:2 (bucket index = 30-minute step since the session open); mean Jaccard overlap of the resampled flagged set with it = 0.99; share of resamples in which the weakest flagged cell drops out = {'NY-OFI:2': 0.0}
- ASIA: flagged cells in the full data: KO-FIB:0, KO-FIB:3, KO-FIB:4, KO-FIB:7 (bucket index = 30-minute step since the session open); mean Jaccard overlap of the resampled flagged set with it = 0.67; share of resamples in which the weakest flagged cell drops out = {'KO-FIB:7': 0.42}

## Where I agree with EX-GATE and where not (and why)
AGREE: (1) last six months (folds and temporal): the bucket tables are equal to or above the model at the tight dials in NY AM (right at 7.3: book x bucket30 0.75 and book x side x bucket30 0.76-0.77 vs model 0.675-0.70) and equal in Asia (0.78 vs 0.77); (2) ALL entries (folds): the model is clearly better in Asia (0.74 at 7.3 vs 0.60-0.62 for the best bucket table; his 0.72 vs 0.60), the tables lose their edge outside the last six months; in NY AM all entries the model 0.67 vs book x side x bucket30 0.66 (equal); (3) NEVER-SEEN Asia (372): the model pack odds read 0.79 / 0.82-0.89 (3 to 7.3 per 100; his 0.73-0.84) against 0.35-0.73 for the bucket tables (his 0.35-0.73): the clock cells are unstable out of time, the model is not; NEVER-SEEN NY AM (81 entries, 6 flags at 7.3): table cells 0.54-1.0 vs model 0.50: too few flags to say anything.
DISAGREE (small): the bootstrap: I get the weakest Asia flagged cell (KO-FIB bucket 7) out of the set in 42% of resamples and a mean overlap of 0.67 (his 62% and 0.55). Reasons I can see: my flagged set has 4 cells (KO-FIB buckets 0, 3, 4, 7) picked by the cumulative-share rule at 7.3 per 100 of ALL entries, his has 3; I resample entries (not trades by day) and count a cell as flagged only when n >= 30 after resampling. NY AM is stable on mine: one flagged cell (NY-OFI bucket 2), 0.99 overlap. The random fill of the last cell is the same in both (20 draws); smoothing was NOT used here (the quick run with k = 5 flagged the same top cells and gave right 0.72-0.74 at 8 per 100).
Reading: the clock-bucket table is a last-six-months phenomenon (the clock x book pattern of the recent months); out of fold over the whole history and on the never-seen window the model wins in Asia; in NY AM the table is the simple competitor to build first and the model adds nothing visible beyond it.
