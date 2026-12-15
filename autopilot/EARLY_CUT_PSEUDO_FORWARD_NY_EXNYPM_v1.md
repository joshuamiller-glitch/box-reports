# EARLY_CUT_PSEUDO_FORWARD_NY_EXNYPM_v1: NY AM and NY PM early cut, pseudo-forward (train before 2026-11-05, test 2026-11-05..12-09) (EX-NYPM, 15 Dec 2026; relay order 2220Z / lead; unweighted control only)

Design as EX-LON's Asia / London page: stop-within-N heads (trees + logistic mean, trained on every 25th second of trades before 2026-11-05; 5 seeds) scored on the trades entered 2026-11-05..12-09, K = 5 consecutive seconds, once per trade, at the live set's own first-fire rate (NY AM 10.1, NY PM 15.3 per 100 trades); live set = the stored scores of the live cut set on the same trades; random second = 5 draws at the same rate. Right = cut_right where defined. SAMPLE SIZES (read first): NY AM 260 test trades, 26 fires, of which cut_right is defined for only 9-15 (the right column and the full-stop / target labels are not extended after 2026-11-05 in the tables I read: 'right' is defined on 40% of rows and the full-stop / target counts are 0 in this window); NY PM 83 test trades, 12 fires, right defined on 9-11. These are 10-15 fires per row: nothing here can establish or refute a difference of 0.1.

| session | row | test trades | fires per 100 | n with right defined | right (min-max over seeds / draws) | median fire second |
|---|---|---|---|---|---|---|
| NY AM | live early-cut set (stored out-of-fold) | 260 | 10.0 | 15 | 0.867 (0.87-0.87) | 118 |
| NY AM | random second | 260 | 10.0 | 10 | 0.495 (0.36-0.67) | 154 |
| NY AM | stop-120 head (trees + logistic mean) | 260 | 10.0 | 14 | 0.958 (0.93-1.00) | 148 |
| NY AM | stop-300 head (trees + logistic mean) | 260 | 10.0 | 12 | 0.953 (0.92-1.00) | 170 |
| NY AM | stop-600 head (trees + logistic mean) | 260 | 10.0 | 11 | 0.800 (0.73-1.00) | 146 |
| NY PM | live early-cut set (stored out-of-fold) | 83 | 14.5 | 9 | 1.000 (1.00-1.00) | 107 |
| NY PM | random second | 83 | 14.5 | 10 | 0.495 (0.27-0.60) | 348 |
| NY PM | stop-120 head (trees + logistic mean) | 83 | 14.5 | 10 | 1.000 (1.00-1.00) | 120 |
| NY PM | stop-300 head (trees + logistic mean) | 83 | 14.5 | 10 | 1.000 (1.00-1.00) | 184 |
| NY PM | stop-600 head (trees + logistic mean) | 83 | 14.5 | 11 | 0.983 (0.92-1.00) | 111 |

## Reading

Right shares: NY AM live 0.867 (15 with right), stop-120 head 0.958, stop-300 head 0.953 (12), stop-600 head 0.80 (11), random second 0.495; NY PM live 1.000 (9), heads 0.98-1.00 (10-11), random 0.495. The heads are at or above the live set and far above random, but on 9-15 asked cuts: one miss changes a share by 7-11 points; the NY pseudo-forward does NOT reproduce a gain over the live set that could be called a result (it says only that the heads are not worse out of time). Medians: heads fire at 148-170 s (NY AM) vs the live set's 118 s: later again, as in the walk-forward page. Counts of target trades touched and full stops cut are not available in this window (labels not extended). Replication of EX-LON's Asia head: ASIA_CUT_PSEUDO_FORWARD_REPLICA_EXNYPM_v1.md.
