# ENTRY_TREND_NYPM_TRAIL_EXNYPM_v1: NY PM entry fit on the 5- and 15-minute trail inputs (EX-NYPM, 15 Dec 2026)

Inputs: with_trail_5/15, dist_5/15, flip_5/15 + side + book ("trail only"), and the same + S3_sess_min, weekday ("+ clock"). Table: ENTRY_MODEL_TABLE_NYPM_v2. Families tried: 3 (LightGBM, extra trees, logistic; logistic omitted below, it was never the best). Labels: A1 (straight to the stop), A2 (full stop below +0.5 R). Out-of-fold by entry month (5 folds). Flags = top 5 / 10 / 20 per 100 entries (the 5-per-100 floor). "Baseline" = EX-GATE's oof score at the same flag rate: the 3-minute rule score for non-fade views, the state-only model for fade views. Right = share of flagged entries with the label. Views: non-fade (KO-NPA04, NP-BOND, NP-DOW); fade NP-DELTA; KO-NPA04 alone (fade view); NP-DOW alone.

| label | view | inputs | family | entries | base rate | AUC (baseline AUC) | right at 5 / 10 / 20 per 100 (flags) | baseline right |
|---|---|---|---|---|---|---|---|---|
| y_A1 | non-fade (KO-NPA04, NP-BOND, NP-DOW) | trail 5/15 only | lgbm | 1723 | 0.10 | 0.686 (0.658) | 0.11 / 0.17 / 0.18 (87 / 173 / 345) | 0.11 / 0.13 / 0.15 |
| y_A1 | non-fade (KO-NPA04, NP-BOND, NP-DOW) | trail 5/15 only | extra_trees | 1723 | 0.10 | 0.651 (0.658) | 0.13 / 0.12 / 0.12 (87 / 173 / 345) | 0.11 / 0.13 / 0.15 |
| y_A1 | non-fade (KO-NPA04, NP-BOND, NP-DOW) | trail 5/15 + state clock (S3_sess_min, weekday) | lgbm | 1723 | 0.10 | 0.684 (0.658) | 0.20 / 0.18 / 0.17 (87 / 173 / 345) | 0.11 / 0.13 / 0.15 |
| y_A1 | non-fade (KO-NPA04, NP-BOND, NP-DOW) | trail 5/15 + state clock (S3_sess_min, weekday) | extra_trees | 1723 | 0.10 | 0.670 (0.658) | 0.16 / 0.13 / 0.15 (87 / 173 / 345) | 0.11 / 0.13 / 0.15 |
| y_A1 | FADE NP-DELTA | trail 5/15 only | lgbm | 891 | 0.13 | 0.545 (0.468) | 0.16 / 0.18 / 0.20 (45 / 90 / 179) | 0.06 / 0.07 / 0.08 |
| y_A1 | FADE NP-DELTA | trail 5/15 only | extra_trees | 891 | 0.13 | 0.544 (0.468) | 0.16 / 0.14 / 0.17 (45 / 90 / 179) | 0.06 / 0.07 / 0.08 |
| y_A1 | FADE NP-DELTA | trail 5/15 + state clock (S3_sess_min, weekday) | lgbm | 891 | 0.13 | 0.581 (0.468) | 0.22 / 0.21 / 0.20 (45 / 90 / 179) | 0.06 / 0.07 / 0.08 |
| y_A1 | FADE NP-DELTA | trail 5/15 + state clock (S3_sess_min, weekday) | extra_trees | 891 | 0.13 | 0.589 (0.468) | 0.09 / 0.12 / 0.18 (45 / 90 / 179) | 0.06 / 0.07 / 0.08 |
| y_A1 | fade view, KO-NPA04 alone | trail 5/15 only | lgbm | 778 | 0.15 | 0.546 (0.478) | 0.13 / 0.15 / 0.17 (39 / 78 / 156) | 0.11 / 0.11 / 0.13 |
| y_A1 | fade view, KO-NPA04 alone | trail 5/15 only | extra_trees | 778 | 0.15 | 0.476 (0.478) | 0.08 / 0.14 / 0.13 (39 / 78 / 156) | 0.11 / 0.11 / 0.13 |
| y_A1 | fade view, KO-NPA04 alone | trail 5/15 + state clock (S3_sess_min, weekday) | lgbm | 778 | 0.15 | 0.567 (0.478) | 0.15 / 0.18 / 0.17 (39 / 78 / 156) | 0.11 / 0.11 / 0.13 |
| y_A1 | fade view, KO-NPA04 alone | trail 5/15 + state clock (S3_sess_min, weekday) | extra_trees | 778 | 0.15 | 0.533 (0.478) | 0.15 / 0.15 / 0.14 (39 / 78 / 156) | 0.11 / 0.11 / 0.13 |
| y_A1 | NP-DOW alone | trail 5/15 only | lgbm | 607 | 0.09 | 0.584 (0.469) | 0.16 / 0.13 / 0.12 (31 / 61 / 122) | 0.07 / 0.07 / 0.07 |
| y_A1 | NP-DOW alone | trail 5/15 only | extra_trees | 607 | 0.09 | 0.565 (0.469) | 0.10 / 0.10 / 0.08 (31 / 61 / 122) | 0.07 / 0.07 / 0.07 |
| y_A1 | NP-DOW alone | trail 5/15 + state clock (S3_sess_min, weekday) | lgbm | 607 | 0.09 | 0.607 (0.469) | 0.13 / 0.16 / 0.15 (31 / 61 / 122) | 0.07 / 0.07 / 0.07 |
| y_A1 | NP-DOW alone | trail 5/15 + state clock (S3_sess_min, weekday) | extra_trees | 607 | 0.09 | 0.569 (0.469) | 0.10 / 0.07 / 0.11 (31 / 61 / 122) | 0.07 / 0.07 / 0.07 |
| y_A2 | non-fade (KO-NPA04, NP-BOND, NP-DOW) | trail 5/15 only | lgbm | 1723 | 0.16 | 0.711 (0.687) | 0.30 / 0.29 / 0.26 (87 / 173 / 345) | 0.23 / 0.24 / 0.25 |
| y_A2 | non-fade (KO-NPA04, NP-BOND, NP-DOW) | trail 5/15 only | extra_trees | 1723 | 0.16 | 0.698 (0.687) | 0.24 / 0.25 / 0.25 (87 / 173 / 345) | 0.23 / 0.24 / 0.25 |
| y_A2 | non-fade (KO-NPA04, NP-BOND, NP-DOW) | trail 5/15 + state clock (S3_sess_min, weekday) | lgbm | 1723 | 0.16 | 0.709 (0.687) | 0.26 / 0.27 / 0.27 (87 / 173 / 345) | 0.23 / 0.24 / 0.25 |
| y_A2 | non-fade (KO-NPA04, NP-BOND, NP-DOW) | trail 5/15 + state clock (S3_sess_min, weekday) | extra_trees | 1723 | 0.16 | 0.685 (0.687) | 0.28 / 0.23 / 0.21 (87 / 173 / 345) | 0.23 / 0.24 / 0.25 |
| y_A2 | FADE NP-DELTA | trail 5/15 only | lgbm | 891 | 0.25 | 0.582 (0.516) | 0.36 / 0.36 / 0.32 (45 / 90 / 179) | 0.28 / 0.30 / 0.27 |
| y_A2 | FADE NP-DELTA | trail 5/15 only | extra_trees | 891 | 0.25 | 0.576 (0.516) | 0.31 / 0.36 / 0.33 (45 / 90 / 179) | 0.28 / 0.30 / 0.27 |
| y_A2 | FADE NP-DELTA | trail 5/15 + state clock (S3_sess_min, weekday) | lgbm | 891 | 0.25 | 0.621 (0.516) | 0.44 / 0.38 / 0.36 (45 / 90 / 179) | 0.28 / 0.30 / 0.27 |
| y_A2 | FADE NP-DELTA | trail 5/15 + state clock (S3_sess_min, weekday) | extra_trees | 891 | 0.25 | 0.615 (0.516) | 0.36 / 0.32 / 0.32 (45 / 90 / 179) | 0.28 / 0.30 / 0.27 |
| y_A2 | fade view, KO-NPA04 alone | trail 5/15 only | lgbm | 778 | 0.25 | 0.539 (0.499) | 0.23 / 0.23 / 0.26 (39 / 78 / 156) | 0.23 / 0.23 / 0.24 |
| y_A2 | fade view, KO-NPA04 alone | trail 5/15 only | extra_trees | 778 | 0.25 | 0.510 (0.499) | 0.21 / 0.28 / 0.25 (39 / 78 / 156) | 0.23 / 0.23 / 0.24 |
| y_A2 | fade view, KO-NPA04 alone | trail 5/15 + state clock (S3_sess_min, weekday) | lgbm | 778 | 0.25 | 0.521 (0.499) | 0.13 / 0.23 / 0.26 (39 / 78 / 156) | 0.23 / 0.23 / 0.24 |
| y_A2 | fade view, KO-NPA04 alone | trail 5/15 + state clock (S3_sess_min, weekday) | extra_trees | 778 | 0.25 | 0.483 (0.499) | 0.33 / 0.28 / 0.27 (39 / 78 / 156) | 0.23 / 0.23 / 0.24 |
| y_A2 | NP-DOW alone | trail 5/15 only | lgbm | 607 | 0.13 | 0.629 (0.484) | 0.16 / 0.20 / 0.21 (31 / 61 / 122) | 0.11 / 0.11 / 0.11 |
| y_A2 | NP-DOW alone | trail 5/15 only | extra_trees | 607 | 0.13 | 0.641 (0.484) | 0.10 / 0.13 / 0.18 (31 / 61 / 122) | 0.11 / 0.11 / 0.11 |
| y_A2 | NP-DOW alone | trail 5/15 + state clock (S3_sess_min, weekday) | lgbm | 607 | 0.13 | 0.640 (0.484) | 0.10 / 0.21 / 0.23 (31 / 61 / 122) | 0.11 / 0.11 / 0.11 |
| y_A2 | NP-DOW alone | trail 5/15 + state clock (S3_sess_min, weekday) | extra_trees | 607 | 0.13 | 0.629 (0.484) | 0.00 / 0.13 / 0.17 (31 / 61 / 122) | 0.11 / 0.11 / 0.11 |

Reading: non-fade A2 gains 0.03-0.07 right over the rule score at 5-10 per 100 (0.26-0.30 vs 0.23-0.25), A1 0.00-0.09; fade NP-DELTA A2 right 0.36-0.44 (state baseline 0.27-0.30) on 45-179 flags; KO-NPA04 alone: no lift; NP-DOW alone: A2 0.16-0.23 vs 0.11 on 31-122 flags. All samples are small and no cell is near a 0.70 dial floor.

**VERDICT: no NY PM entry pack.**

Script nypm_trail_fit.py and nypm_trail_fit.json: /mnt/l2/l2vast/_exnypm_box1/ (box 1).
