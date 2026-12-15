# JOB 2 (order 1748Z / 1753Z): NY committee questions, retrains with the momentum / first-passage inputs and the sweep families (EX-NYPM, 15 Dec 2026)

One family x session x question per worker (queue + dispatcher, explicit pids). Questions: TAKE (take_v1 table, label ygb), GIVE-BACK (giveback_v1 table, ygb), STOP-TO-ENTRY (protect_v0c table, ygb as the live set was trained), EARLY CUT (cut3_v0b table, hazard label h300). Inputs: the live path inputs + DS_/RG_ ("control"), + EX-GATE momentum G1-G6, + first-passage / regime F (all new inputs where stated; momentum rows exist to 2026-11-05, missing = NaN). Folds: month index mod 5, out-of-fold, trained on every 25th (50th for the slow families) row of the training folds; AUC on every 5th row (fast families: every row); "live" = the stored out-of-fold committee scores of the live set on the same rows. FIRES: the member score is cut so the first-fire share of trades equals the live set's own LOW rate (or 0.10 where that is lower), K = 5 consecutive seconds, once per trade; right = EX-GATE V1 right column (take: take_right; give-back: the set's own label rest < 0; stop-to-entry: protect_right (asked above entry only); early cut: cut_right), exit counted. Shrunk k = 25 = (right x n + live right x 25) / (n + 25). Last six months = trade nights from 2026-06-14. No profit tables. A set is replaced only if the new one beats the live one on right AND is not worse on AUC (last six months row).

### TAKE, NY PM (live set at the same rate: 15.9 fires per 100 trades, right 0.435, last six months 0.44; AUC 0.61 / last six months 0.663)

| family | AUC | AUC last six months | fires per 100 trades | right | shrunk (k 25) | right last six months | median fire second |
|---|---|---|---|---|---|---|---|
| LightGBM, control inputs | 0.613 | 0.595 | 15.9 | 0.451 | 0.449 | 0.308 | 824 |
| LightGBM + momentum G1-G6 | 0.609 | 0.622 | 15.9 | 0.475 | 0.471 | 0.358 | 756 |
| GRU (24 steps x 5 rows, no momentum inputs) | 0.557 | 0.524 |  |  |  |  |  |

### TAKE, NY AM (live set at the same rate: 11.0 fires per 100 trades, right 0.487, last six months 0.508; AUC 0.617 / last six months 0.615)

| family | AUC | AUC last six months | fires per 100 trades | right | shrunk (k 25) | right last six months | median fire second |
|---|---|---|---|---|---|---|---|
| LightGBM + first-passage / regime | 0.612 | 0.590 | 11.0 | 0.464 | 0.466 | 0.433 | 487 |
| LightGBM, control inputs | 0.609 | 0.597 | 11.0 | 0.522 | 0.518 | 0.500 | 499 |
| LightGBM + momentum G1-G6 | 0.596 | 0.584 | 11.0 | 0.485 | 0.485 | 0.509 | 482 |
| GRU (24 steps x 5 rows, no momentum inputs) | 0.567 | 0.573 |  |  |  |  |  |

### STOP-TO-ENTRY, NY PM (live set at the same rate: 10.0 fires per 100 trades, right -0.060, last six months -0.069; AUC 0.882 / last six months 0.908)

| family | AUC | AUC last six months | fires per 100 trades | right | shrunk (k 25) | right last six months | median fire second |
|---|---|---|---|---|---|---|---|
| LightGBM, control inputs | 0.877 | 0.887 | 10.0 | 0.117 | 0.086 | 0.133 | 488 |
| LightGBM + momentum G1-G6 | 0.868 | 0.884 | 10.0 | 0.127 | 0.094 | 0.100 | 414 |

### STOP-TO-ENTRY, NY AM (live set at the same rate: 10.0 fires per 100 trades, right -0.064, last six months -0.189; AUC 0.878 / last six months 0.879)

| family | AUC | AUC last six months | fires per 100 trades | right | shrunk (k 25) | right last six months | median fire second |
|---|---|---|---|---|---|---|---|
| LightGBM + momentum G1-G6 | 0.875 | 0.852 | 10.0 | 0.051 | 0.044 | 0.019 | 149 |
| LightGBM, control inputs | 0.873 | 0.856 | 10.0 | 0.042 | 0.035 | 0.018 | 140 |

Families tried on the committee questions so far: 4. Sequence nets (GRU, no momentum inputs, AUC only): NP take AUC 0.557 / 0.524; NY take AUC 0.567 / 0.573.
