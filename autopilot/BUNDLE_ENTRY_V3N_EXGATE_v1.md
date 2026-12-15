# BUNDLE_ENTRY_V3N_EXGATE_v1 (EX-GATE; Asia entry pack on CLEAN mid inputs; research only)
Folder: /mnt/l2/l2vast/_exgate_box1/par/bundle_entry_v3n/ (ASIA/ pack with manifest, model_path.json, model_linear.json, calibration_isotonic.json (smooth 2,001-point table), test_vectors.csv (1,000 rows), line_grid.csv; ASIA_extra/ test_entries.csv + inputs_asof_by_entry.csv; compare_v1r_v2n_v3n.csv; README.md; SHA256SUMS.txt). Same 71 inputs and same order as bundle_entry_v2n/ASIA.
What changed: mid_ret30 / 60 / 300_R, mid_range300_R, mid_sd1s300_R and mv_sp5 / 15 / 60 rebuilt from the per-second mid carried forward through quiet seconds (formulas = the calculator's; share of entries with mid_range300_R above 20 R: 78.6% -> 0.0%). avg_with / dist_* (zero mid at the signal second on about 1 in 32 entries) are NOT rebuilt. Dials at the v1r flag rates (7.29 / 5.85 per 100): DIAL1 line 0.6360, DIAL2 line 0.6687 (DIAL3 = DIAL2).
NY AM and London: not retrained. NY AM has only 2.2% artifacts (and the shipped pack barely reacted: TRAINING_MID_ZERO_SECONDS_EXGATE_v1.md). London has no entry pack in this set.
Like-with-like (5-fold by entry month out-of-fold, same 5,691 entries, top 7.29 per 100 by score; csv compare_v1r_v2n_v3n.csv):
| pack | AUC all | AUC last 6m | right all | right last 6m (flags 9.1-9.3 per 100) |
|---|---|---|---|---|
| v1r | 0.8152 | 0.7613 | 0.740 | 0.785 |
| v2n | 0.8107 | 0.7573 | 0.728 | 0.773 |
| v3n | 0.8113 | 0.7586 | 0.720 | 0.756 |
So the clean-mid retrain scores the same as v2n within noise (AUC +0.0006; last-6m right 0.756 against 0.773 on about 130 flags: not a difference). It costs nothing and its inputs are what the calculator delivers live, so the train/live mismatch is removed. Not measured here: a comparison with the (book, side) state table, and a temporal split (the seeds page V2N_SEEDS_EXGATE_v1.md has the temporal cuts for v2n; v3n was not put through them). The OUT-OF-FOLD file is month-fold, not a temporal split.
