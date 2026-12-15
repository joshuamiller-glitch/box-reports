# ENTRY_DIAL_RATE_DRIFT_EXNYPM_v1: do the frozen dial lines of the shipped entry packs hold their set flag rate? (EX-NYPM, 15 Dec 2026; an OPTION for the relay: live lines stay frozen, no pack change)

Packs: bundle_entry_NYAM_v1r (dials LOW / MEDIUM / HIGH set at 14 / 10 / 6 flags per 100 entries) and the Asia pack ASIA_ENTRY_PACK_v1 / bundle_entry_AS_v1r (dial 1 = 7.3, dial 2 = 5.9 flags per 100). Scores here: own refit of the pack's recipe (mean of LightGBM and logistic, raw scores, same ranking as the pack's isotonic odds): world A = pooled 5-fold out-of-fold scores with the line = the pooled quantile at the set rate (the pack's own way: the rate holds by construction over all months); world B = temporal (model refit on the training period, lines frozen from the TRAINING out-of-fold scores, read on the test months: NY AM test from 2026-02-19, Asia from 2026-03-30). Rate-targeted option: for each month the line = the quantile at the set rate of all scores of entries in the 60 days BEFORE the month (no look at the month itself), flags per 100 and right share (= full-stop share of flagged) then compared with the frozen line. Non-fade books for NY AM (the pack's books); all Asia books. 2 packs, 1 model pair tried. No profit tables.

## NY AM

### NY AM, world A: pooled out-of-fold (lines from the same pooled scores)

Summary by set rate over the months shown: actual flags per 100 with the frozen line (mean over months, min-max), with the 60-day rate-targeted line; right share pooled over all flags of the months; months where the frozen line flagged more than 1.5x the set rate.

| set rate | months | frozen: flags per 100 (min-max) | frozen: right | rolling-60-day: flags per 100 (min-max) | rolling: right | frozen months above 1.5x |
|---|---|---|---|---|---|---|
| 6.0 | 27 | 6.0 (0.0-20.8) | 0.654 (162 flags) | 6.8 (0.0-20.8) | 0.642 (179 flags) | 4 |
| 10.0 | 27 | 10.0 (2.2-26.0) | 0.626 (270 flags) | 10.8 (2.3-26.0) | 0.615 (286 flags) | 2 |
| 14.0 | 27 | 14.0 (4.4-32.3) | 0.603 (378 flags) | 14.5 (4.5-32.3) | 0.605 (387 flags) | 2 |

### NY AM, world B: temporal (lines from the training OOF, scores of the model refit on the training period)

Summary by set rate over the months shown: actual flags per 100 with the frozen line (mean over months, min-max), with the 60-day rate-targeted line; right share pooled over all flags of the months; months where the frozen line flagged more than 1.5x the set rate.

| set rate | months | frozen: flags per 100 (min-max) | frozen: right | rolling-60-day: flags per 100 (min-max) | rolling: right | frozen months above 1.5x |
|---|---|---|---|---|---|---|
| 6.0 | 9 | 9.5 (5.9-14.2) | 0.691 (94 flags) | 7.3 (0.8-14.2) | 0.681 (69 flags) | 5 |
| 10.0 | 9 | 15.9 (9.3-27.0) | 0.608 (158 flags) | 11.6 (5.1-20.6) | 0.658 (114 flags) | 4 |
| 14.0 | 9 | 21.6 (14.0-35.5) | 0.561 (214 flags) | 15.7 (8.5-24.1) | 0.641 (156 flags) | 4 |

Monthly, set rate 6.0: 

| month | entries | frozen flags per 100 | frozen right | rolling flags per 100 | rolling right |
|---|---|---|---|---|---|
| 2026-02 | 34 | 11.8 | 0.75 | 11.8 | 0.75 |
| 2026-03 | 126 | 11.1 | 0.71 | 7.1 | 0.56 |
| 2026-04 | 107 | 6.5 | 0.71 | 5.6 | 0.67 |
| 2026-05 | 113 | 7.1 | 0.88 | 5.3 | 0.83 |
| 2026-06 | 141 | 14.2 | 0.75 | 14.2 | 0.75 |
| 2026-07 | 137 | 8.0 | 0.45 | 2.9 | 0.50 |
| 2026-08 | 118 | 5.9 | 0.57 | 0.8 | 1.00 |
| 2026-09 | 108 | 9.3 | 0.70 | 7.4 | 0.62 |
| 2026-10 | 109 | 11.9 | 0.69 | 10.1 | 0.64 |

Monthly, set rate 10.0: 

| month | entries | frozen flags per 100 | frozen right | rolling flags per 100 | rolling right |
|---|---|---|---|---|---|
| 2026-02 | 34 | 14.7 | 0.80 | 14.7 | 0.80 |
| 2026-03 | 126 | 16.7 | 0.76 | 13.5 | 0.71 |
| 2026-04 | 107 | 12.1 | 0.77 | 6.5 | 0.71 |
| 2026-05 | 113 | 18.6 | 0.52 | 8.0 | 0.78 |
| 2026-06 | 141 | 27.0 | 0.53 | 20.6 | 0.62 |
| 2026-07 | 137 | 12.4 | 0.41 | 8.0 | 0.45 |
| 2026-08 | 118 | 9.3 | 0.64 | 5.1 | 0.50 |
| 2026-09 | 108 | 12.0 | 0.62 | 10.2 | 0.73 |
| 2026-10 | 109 | 17.4 | 0.68 | 17.4 | 0.68 |

Monthly, set rate 14.0: 

| month | entries | frozen flags per 100 | frozen right | rolling flags per 100 | rolling right |
|---|---|---|---|---|---|
| 2026-02 | 34 | 17.6 | 0.67 | 17.6 | 0.67 |
| 2026-03 | 126 | 21.4 | 0.67 | 17.5 | 0.77 |
| 2026-04 | 107 | 14.0 | 0.73 | 12.1 | 0.77 |
| 2026-05 | 113 | 23.9 | 0.48 | 17.7 | 0.55 |
| 2026-06 | 141 | 35.5 | 0.50 | 24.1 | 0.59 |
| 2026-07 | 137 | 19.7 | 0.44 | 11.7 | 0.44 |
| 2026-08 | 118 | 17.8 | 0.62 | 8.5 | 0.70 |
| 2026-09 | 108 | 16.7 | 0.61 | 14.8 | 0.69 |
| 2026-10 | 109 | 21.1 | 0.57 | 17.4 | 0.68 |

## Asia

### Asia, world A: pooled out-of-fold (lines from the same pooled scores)

Summary by set rate over the months shown: actual flags per 100 with the frozen line (mean over months, min-max), with the 60-day rate-targeted line; right share pooled over all flags of the months; months where the frozen line flagged more than 1.5x the set rate.

| set rate | months | frozen: flags per 100 (min-max) | frozen: right | rolling-60-day: flags per 100 (min-max) | rolling: right | frozen months above 1.5x |
|---|---|---|---|---|---|---|
| 5.9 | 27 | 5.9 (0.0-17.0) | 0.756 (336 flags) | 7.1 (0.0-15.2) | 0.701 (412 flags) | 4 |
| 7.3 | 27 | 7.3 (0.0-20.1) | 0.738 (416 flags) | 8.4 (0.6-20.1) | 0.675 (493 flags) | 5 |

### Asia, world B: temporal (lines from the training OOF, scores of the model refit on the training period)

Summary by set rate over the months shown: actual flags per 100 with the frozen line (mean over months, min-max), with the 60-day rate-targeted line; right share pooled over all flags of the months; months where the frozen line flagged more than 1.5x the set rate.

| set rate | months | frozen: flags per 100 (min-max) | frozen: right | rolling-60-day: flags per 100 (min-max) | rolling: right | frozen months above 1.5x |
|---|---|---|---|---|---|---|
| 5.9 | 8 | 8.5 (3.6-12.6) | 0.746 (177 flags) | 5.8 (1.2-11.2) | 0.769 (134 flags) | 3 |
| 7.3 | 8 | 10.3 (5.1-15.3) | 0.731 (216 flags) | 7.0 (2.0-13.9) | 0.773 (163 flags) | 3 |

Monthly, set rate 5.9: 

| month | entries | frozen flags per 100 | frozen right | rolling flags per 100 | rolling right |
|---|---|---|---|---|---|
| 2026-03 | 27 | 7.4 | 0.00 | 7.4 | 0.00 |
| 2026-04 | 192 | 4.7 | 0.44 | 2.1 | 0.50 |
| 2026-05 | 252 | 7.5 | 0.84 | 4.4 | 0.91 |
| 2026-06 | 366 | 12.6 | 0.72 | 11.2 | 0.73 |
| 2026-07 | 436 | 11.5 | 0.74 | 7.8 | 0.76 |
| 2026-08 | 250 | 5.2 | 0.85 | 1.2 | 1.00 |
| 2026-09 | 253 | 3.6 | 0.89 | 1.6 | 1.00 |
| 2026-10 | 318 | 9.1 | 0.79 | 11.0 | 0.80 |

Monthly, set rate 7.3: 

| month | entries | frozen flags per 100 | frozen right | rolling flags per 100 | rolling right |
|---|---|---|---|---|---|
| 2026-03 | 27 | 7.4 | 0.00 | 7.4 | 0.00 |
| 2026-04 | 192 | 5.2 | 0.40 | 3.1 | 0.67 |
| 2026-05 | 252 | 9.5 | 0.75 | 7.1 | 0.83 |
| 2026-06 | 366 | 15.3 | 0.73 | 13.9 | 0.71 |
| 2026-07 | 436 | 12.2 | 0.74 | 8.9 | 0.79 |
| 2026-08 | 250 | 8.8 | 0.77 | 2.0 | 1.00 |
| 2026-09 | 253 | 5.1 | 0.77 | 2.0 | 1.00 |
| 2026-10 | 318 | 11.3 | 0.81 | 11.6 | 0.81 |

