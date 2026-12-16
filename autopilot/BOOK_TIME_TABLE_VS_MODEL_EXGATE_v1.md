# BOOK_TIME_TABLE_VS_MODEL_EXGATE_v1 (EX-GATE; the table with a clock bucket against the model; research only)
Measured: cells = (book, side) | (book, 15-minute bucket of S3_sess_min) | (book, 30-minute bucket) | (book, side, 30-minute bucket); table score = the training full-stop share of the cell, cells with n < 30 never flag; flags = the k highest scores for k = rate x test size, the last cell filled at random (20 draws averaged); model = the v2n (NY AM) / v3n (Asia) recipe (LightGBM + logistic), same k. Sets: temporal cut 2026-04-15 (train before; last six months = the test entries flagged recent-6m; cut dates 06-15 / 08-15 in the csv), 5 entry-month folds (all entries, and last six months), NEVER-SEEN = the 372 Asia / 81 NY AM entries added 2026-11-05..12-09 (train on all lab entries; the new rows' inputs come from the v4 extended table: Asia mid inputs of the new rows are not rebuilt clean; sweeps not used). Right = share of full stops among the flags; caught = share of all full stops flagged; target flagged = share of the entries that end at the target ('defined': lab_target = 1 in the bare replay) that are flagged. NY PM and London: tables only (no model run), in the csv. Tables TIME_TABLE_ALL csv: every row.
## Right share by flag rate per 100 (3 | 5 | 7.3 | 10 | 15)

**Asia (model v3n), temporal 04-15, last six months** (test n = 1446)
| method | 3 | 5 | 7.3 | 10 | 15 | at 7.3: caught / target flagged |
|---|---|---|---|---|---|---|
| book x side | 0.71 | 0.71 | 0.72 | 0.72 | 0.71 | 0.16 / 0.04 |
| book x bucket15 | 0.82 | 0.82 | 0.67 | 0.58 | 0.49 | 0.15 / 0.06 |
| book x bucket30 | 0.78 | 0.80 | 0.79 | 0.77 | 0.70 | 0.18 / 0.07 |
| book x side x bucket30 | 0.76 | 0.79 | 0.72 | 0.61 | 0.51 | 0.16 / 0.06 |
| model (v2n/v3n) | 0.81 | 0.79 | 0.79 | 0.76 | 0.72 | 0.18 / 0.07 |
| desk rule flag (its own count 184, 12.7 per 100) | right 0.30 | caught 0.12 | target flagged 0.14 |

**Asia (model v3n), folds, last six months** (test n = 1446)
| method | 3 | 5 | 7.3 | 10 | 15 | at 7.3: caught / target flagged |
|---|---|---|---|---|---|---|
| book x side | 0.72 | 0.75 | 0.75 | 0.74 | 0.71 | 0.17 / 0.04 |
| book x bucket15 | 0.78 | 0.81 | 0.69 | 0.58 | 0.49 | 0.15 / 0.07 |
| book x bucket30 | 0.73 | 0.77 | 0.78 | 0.78 | 0.71 | 0.17 / 0.07 |
| book x side x bucket30 | 0.72 | 0.78 | 0.70 | 0.63 | 0.51 | 0.16 / 0.07 |
| model (v2n/v3n) | 0.81 | 0.76 | 0.76 | 0.77 | 0.74 | 0.17 / 0.07 |
| desk rule flag (its own count 184, 12.7 per 100) | right 0.30 | caught 0.12 | target flagged 0.14 |

**Asia (model v3n), folds, all entries** (test n = 5691)
| method | 3 | 5 | 7.3 | 10 | 15 | at 7.3: caught / target flagged |
|---|---|---|---|---|---|---|
| book x side | 0.51 | 0.49 | 0.51 | 0.52 | 0.54 | 0.16 / 0.05 |
| book x bucket15 | 0.59 | 0.59 | 0.56 | 0.50 | 0.40 | 0.17 / 0.07 |
| book x bucket30 | 0.55 | 0.59 | 0.60 | 0.60 | 0.56 | 0.19 / 0.07 |
| book x side x bucket30 | 0.55 | 0.59 | 0.62 | 0.53 | 0.43 | 0.19 / 0.07 |
| model (v2n/v3n) | 0.77 | 0.76 | 0.72 | 0.68 | 0.63 | 0.23 / 0.09 |
| desk rule flag (its own count 922, 16.2 per 100) | right 0.27 | caught 0.19 | target flagged 0.17 |

**Asia (model v3n), NEVER-SEEN 11-05..12-09** (test n = 372)
| method | 3 | 5 | 7.3 | 10 | 15 | at 7.3: caught / target flagged |
|---|---|---|---|---|---|---|
| book x side | 0.69 | 0.69 | 0.69 | 0.71 | 0.74 | 0.12 / 0.08 |
| book x bucket15 | 0.35 | 0.54 | 0.63 | 0.70 | 0.67 | 0.11 / 0.11 |
| book x bucket30 | 0.50 | 0.57 | 0.67 | 0.73 | 0.76 | 0.12 / 0.09 |
| book x side x bucket30 | 0.64 | 0.73 | 0.67 | 0.73 | 0.63 | 0.12 / 0.09 |
| model (v2n/v3n) | 0.73 | 0.84 | 0.81 | 0.78 | 0.73 | 0.14 / 0.05 |
| desk rule flag (its own count 73, 19.6 per 100) | right 0.49 | caught 0.23 | target flagged 0.15 |

**NY AM (model v2n), temporal 04-15, last six months** (test n = 545)
| method | 3 | 5 | 7.3 | 10 | 15 | at 7.3: caught / target flagged |
|---|---|---|---|---|---|---|
| book x side | 0.62 | 0.63 | 0.63 | 0.63 | 0.63 | 0.14 / 0.00 |
| book x bucket15 | 0.73 | 0.74 | 0.73 | 0.65 | 0.65 | 0.16 / 0.00 |
| book x bucket30 | 0.75 | 0.75 | 0.76 | 0.75 | 0.62 | 0.17 / 0.00 |
| book x side x bucket30 | 0.81 | 0.80 | 0.77 | 0.75 | 0.64 | 0.17 / 0.00 |
| model (v2n/v3n) | 0.75 | 0.74 | 0.70 | 0.63 | 0.61 | 0.16 / 0.00 |
| desk rule flag (its own count 163, 29.9 per 100) | right 0.37 | caught 0.34 | target flagged 0.28 |

**NY AM (model v2n), folds, last six months** (test n = 545)
| method | 3 | 5 | 7.3 | 10 | 15 | at 7.3: caught / target flagged |
|---|---|---|---|---|---|---|
| book x side | 0.47 | 0.57 | 0.63 | 0.64 | 0.61 | 0.14 / 0.00 |
| book x bucket15 | 0.81 | 0.75 | 0.73 | 0.72 | 0.64 | 0.16 / 0.00 |
| book x bucket30 | 0.81 | 0.74 | 0.75 | 0.75 | 0.62 | 0.17 / 0.00 |
| book x side x bucket30 | 0.89 | 0.81 | 0.75 | 0.75 | 0.60 | 0.17 / 0.00 |
| model (v2n/v3n) | 0.75 | 0.67 | 0.65 | 0.70 | 0.56 | 0.15 / 0.00 |
| desk rule flag (its own count 163, 29.9 per 100) | right 0.37 | caught 0.34 | target flagged 0.28 |

**NY AM (model v2n), folds, all entries** (test n = 2697)
| method | 3 | 5 | 7.3 | 10 | 15 | at 7.3: caught / target flagged |
|---|---|---|---|---|---|---|
| book x side | 0.57 | 0.61 | 0.63 | 0.59 | 0.55 | 0.17 / 0.00 |
| book x bucket15 | 0.61 | 0.62 | 0.62 | 0.63 | 0.60 | 0.17 / 0.00 |
| book x bucket30 | 0.57 | 0.58 | 0.59 | 0.59 | 0.61 | 0.16 / 0.00 |
| book x side x bucket30 | 0.67 | 0.69 | 0.66 | 0.63 | 0.61 | 0.18 / 0.00 |
| model (v2n/v3n) | 0.73 | 0.70 | 0.69 | 0.65 | 0.59 | 0.19 / 0.01 |
| desk rule flag (its own count 802, 29.7 per 100) | right 0.30 | caught 0.34 | target flagged 0.27 |

**NY AM (model v2n), NEVER-SEEN 11-05..12-09** (test n = 81)
| method | 3 | 5 | 7.3 | 10 | 15 | at 7.3: caught / target flagged |
|---|---|---|---|---|---|---|
| book x side | 0.33 | 0.44 | 0.57 | 0.59 | 0.55 | 0.16 / 0.00 |
| book x bucket15 | 1.00 | 0.75 | 0.55 | 0.49 | 0.37 | 0.16 / 0.01 |
| book x bucket30 | 1.00 | 0.75 | 0.67 | 0.63 | 0.54 | 0.19 / 0.00 |
| book x side x bucket30 | 1.00 | 0.75 | 0.72 | 0.65 | 0.55 | 0.21 / 0.01 |
| model (v2n/v3n) | 0.50 | 0.50 | 0.50 | 0.50 | 0.42 | 0.14 / 0.02 |
| desk rule flag (its own count 23, 28.4 per 100) | right 0.35 | caught 0.38 | target flagged 0.24 |

## Stability (bootstrap, 200 resamples of the lab entries; the cells flagged at 7.3 per 100 on the full fit, and how often they stay flagged)
| session | table | cells flagged | min / median share of resamples a cell stays | cells staying in >= 80% | mean Jaccard of the flagged sets |
|---|---|---|---|---|---|
| ASIA | book x side | 0 | - / - | 0.00 | 0.00 |
| ASIA | book x bucket30 | 3 | 0.62 / 0.81 | 0.67 | 0.55 |
| NYAM | book x side | 1 | 0.60 / 0.60 | 0.00 | 0.60 |
| NYAM | book x bucket30 | 0 | - / - | 0.00 | 0.00 |
| NYPM | book x side | 0 | - / - | 0.00 | 0.00 |
| NYPM | book x bucket30 | 1 | 0.27 / 0.27 | 0.00 | 0.19 |
| LONDON | book x side | 0 | - / - | 0.00 | 0.00 |
| LONDON | book x bucket30 | 2 | 0.34 / 0.53 | 0.00 | 0.37 |
(A table that flags no whole cell at the rate shows 0 cells: the cell is larger than the rate.)

## Reading, plainly
- Does a clock-bucket table match the model? On the LAST SIX MONTHS, at 5-10 flags per 100: Asia yes (book x 30-minute bucket 0.77-0.80 against the model 0.76-0.79; the (book, side) table is 0.71-0.72); NY AM the bucket tables are at or above the model (0.75-0.80 against 0.63-0.74) on the 04-15 cut and the folds. Over ALL entries (entry-month folds) the model is better on Asia (0.72 against 0.60 at 7.3 per 100, 0.77 against 0.55-0.59 at 3-5) and slightly better on NY AM (0.685 against 0.62-0.66). On the NEVER-SEEN Asia entries (372) the model is clearly ahead (0.81-0.84 at 5-7.3 against 0.67-0.73 for the best bucket table); NY AM never-seen has 81 entries and is noise.
- So: for the recent months the clock matters as much as the 69 inputs, as your reading of the BOOK_LEVEL page said; as a whole-history or forward answer the model keeps an edge on Asia (+0.05 to +0.12 at 5-10 per 100) and a small one on NY AM. The relay CAN build a clock-bucket table as a fallback (book x 30-minute bucket, n >= 30, flag the highest shares; no inputs needed), but it is NOT shown to replace the model: the bucket cells are unstable (bootstrap: Asia 3 flagged cells, the weakest stays in 62% of resamples and the mean overlap of the flagged sets is 0.55; London 0.37; NY PM 0.19) and the recent strength rests on 545 (NY AM) and 1,446 (Asia) entries in one regime.
- Caught and target flagged at 7.3 per 100 are the same for table and model (Asia caught 0.18, target flagged 0.07; NY AM caught 0.16-0.17, target flagged about 0): the flagged entries are full stops, not targets.
- Not measured: tables cut at the exact X values written as a rule (here the rate is the target, the last cell random); the (book x bucket) rule on NY PM and London beyond the csv; smoothing of thin cells.
