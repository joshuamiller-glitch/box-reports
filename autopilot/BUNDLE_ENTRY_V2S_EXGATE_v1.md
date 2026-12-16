# BUNDLE_ENTRY_V2S_EXGATE_v1 (EX-GATE; entry packs WITH sweeps, ready next to v2n / v3n; research only)
Folder: /mnt/l2/l2vast/_exgate_box1/par/bundle_entry_v2s/ (NYAM/, ASIA/, NYAM_extra/, ASIA_extra/ with test_entries.csv + inputs_asof_by_entry.csv, README.md, SHA256SUMS.txt; test_vectors.csv 1,000 rows in each pack). NY AM 71 inputs (v2n + tape300_sweep_adv / fav), Asia 73 (v3n clean-mid inputs + the two sweeps); same order as the v1r pack for the shared inputs, sweeps after tape300_big20_share. Use ONLY if the relay's NinjaTrader print timestamps are us / ns (SweepsExact = true); at ms resolution the sweeps are wrong (71% of seconds, EX-NYPM): use v2n / v3n.
Like-with-like (out of fold, month folds; flag rates fixed to the v1r rates; right = full-stop share of flagged):
| pack | inputs | AUC all | AUC last 6m | right at LOW / DIAL1 | at MEDIUM / DIAL2 | at HIGH |
|---|---|---|---|---|---|---|
| NY AM v1r | 77 | 0.766 | 0.696 | 0.593 | 0.611 | 0.675 |
| NY AM v2n | 69 | 0.7636 | 0.6968 | 0.596 | 0.592 | 0.675 |
| NY AM v2s | 71 | 0.7632 | 0.6921 | 0.584 | 0.600 | 0.701 |
| Asia v1r | 79 | 0.8152 | 0.7613 | 0.740 | 0.760 | |
| Asia v2n | 71 | 0.8107 | 0.7573 | 0.728 | 0.742 | |
| Asia v3n | 71 | 0.8113 | 0.7586 | 0.720 | 0.748 | |
| Asia v2s | 73 | 0.8118 | 0.7586 | 0.716 | 0.742 | |
Reading: keeping the sweeps changes nothing measurable (AUC within 0.001; right shares within noise of 0.01-0.03 on 100-400 flags). So the choice of pack does not depend on the sweeps' value: the timestamp answer only decides whether the extra two inputs are safe; the default stays v2n / v3n. Not measured: a temporal split of v2s; Asia v2s uses the clean mid (as v3n), so its comparison base is v3n.
