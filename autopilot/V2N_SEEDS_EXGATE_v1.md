# V2N_SEEDS_EXGATE_v1 (EX-GATE; spread of the v2n packs over 5 seeds x 3 temporal cuts, NY AM and Asia; research only)
Measured: for each cut date the pair (LightGBM 250 trees x 8 leaves, seed varied 1-5 = subsample / column sampling; plus the logistic member, which has no seed) is trained on ALL entries before the cut and scored on ALL entries after it (same inputs as bundle_entry_*_v2n: NY AM 69 inputs non-fade books, Asia 71). Cuts 2026-04-15 / 2026-06-15 / 2026-08-15 (my choice; not the earlier a / b / c cells). Reported: AUC on the test part, and the share of "full stop" among the top 5 / 7.3 / 10 per 100 of the test entries by score (the flag count is fixed at the share, so no calibration is involved). The sizes of the test parts are small at the later cuts (Asia 711, NY AM 278): the right shares there rest on 52 and 20 flags.
Not measured: the dial lines frozen from training out-of-fold scores, the calibration, a cut earlier than April, the state-table comparison.
| session | cut | train | test | base | AUC mean (sd, min-max) | right top 7.3 mean (sd, min-max) | right top 5 mean (sd) | right top 10 mean (sd) |
|---|---|---|---|---|---|---|---|---|
| ASIA | 2026-04-15 | 3696 | 1995 | 0.314 | 0.757 (0.0003, 0.757-0.758) | 0.773 (0.015, 0.760-0.795) | 0.818 (0.008) | 0.731 (0.008) |
| ASIA | 2026-06-15 | 4245 | 1446 | 0.328 | 0.754 (0.0008, 0.753-0.755) | 0.792 (0.000, 0.792-0.792) | 0.817 (0.006) | 0.777 (0.009) |
| ASIA | 2026-08-15 | 4980 | 711 | 0.315 | 0.763 (0.0006, 0.762-0.764) | 0.827 (0.014, 0.808-0.846) | 0.822 (0.015) | 0.803 (0.010) |
| NYAM | 2026-04-15 | 1905 | 792 | 0.313 | 0.687 (0.0008, 0.686-0.687) | 0.710 (0.022, 0.672-0.724) | 0.735 (0.029) | 0.651 (0.014) |
| NYAM | 2026-06-15 | 2152 | 545 | 0.328 | 0.688 (0.0036, 0.682-0.690) | 0.735 (0.029, 0.700-0.775) | 0.726 (0.033) | 0.674 (0.010) |
| NYAM | 2026-08-15 | 2419 | 278 | 0.302 | 0.742 (0.0027, 0.737-0.744) | 0.660 (0.042, 0.600-0.700) | 0.729 (0.060) | 0.686 (0.030) |

Reading: the seed spread of the AUC is tiny (sd 0.0003-0.004) because only the subsampling changes; the spread of the right share among the top 7.3 per 100 is 0.00-0.04 (sd), i.e. up to +-0.08 between seeds at the NY AM later cuts, which is smaller than the difference between cuts (NY AM 0.66 to 0.74 across the cuts, driven by the small test parts). The seeds do not change a conclusion that the cut itself would not: Asia AUC 0.75-0.76 and right 0.77-0.83 against a base of 0.31-0.33; NY AM AUC 0.69-0.74, right 0.66-0.74 against a base of 0.30-0.33. All rows in V2N_SEEDS_EXGATE_v1_all.csv.
