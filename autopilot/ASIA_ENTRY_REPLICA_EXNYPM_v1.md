# ASIA_ENTRY_REPLICA_EXNYPM_v1: independent replication of EX-GATE's Asia entry like-with-like table (EX-NYPM, 15 Dec 2026)


## MATCHES / DIFFERENCES vs EX-GATE ENTRY_TREND_VS_RULE_ASIA_EXGATE_v1.md

MATCH on every figure of the rule and model-at-rule-count rows, pooled and last six months, both populations (own code, own refit on the same month folds): all Asia books pooled: rule 922 flags, (a) 0.269, (b) 0.187, 128 of 765 targets; model at the rule count (a) 0.601, (b) 0.419, 136 targets (his 0.601 / 0.419 / 136): identical. Last six months: rule 184 flags (a) 0.304, (b) 0.118, 35 targets; model 0.750 / 0.291 / 29 (his 0.750 / 0.291 / 29): identical. Non-fade KO-V3B16: pooled rule 48 flags 0.188, 10 targets; model 0.375 / 0.375 / 27; last six months 11 flags: rule 0.273 / 0.176 / 4, model 0.273 / 0.176 / 7: identical. The KO-FIB share of the model flags: 0.73 pooled and 0.90 in the last six months (rule: 0.18 / 0.15). DIFFERENCES: none in the counts and shares; my temporal refit (B, train before 2026-03-30; his page cites the same split) gives on the test period all-books (a) 0.696, (b) 0.317 against the rule 0.345 / 0.157 (last six months 0.739 / 0.286 vs 0.304 / 0.118), KO-V3B16 test period 0.429 vs 0.357 (14 flags: too small), and the shipped members scored on the table (C, fit sample) are higher (0.679 pooled, KO-V3B16 0.521) as expected of in-sample scoring. Dial-line rows (his dial1 0.600 / dial2 0.6857) were not replicated here.

Own code (/mnt/l2/l2vast/_exnypm_box1/asia_entry_replica.py), EX-GATE's ENTRY_MODEL_TABLE_ASIA_v2 (5,691 entries, 79 inputs of the pack, label lab_full_stop, rule flag = the 3-minute trail), the pack's own recipe for the members: LightGBM (250 trees, leaf 8, rate 0.03, min child 40) + logistic (C 0.05, median fill, standardised, clip 5), mean of the two. (A) refit on 5 entry-month folds (pooled out-of-fold), (B) refit on the temporal split (train before 2026-03-30, test after), (C) the SHIPPED pack members (model_path / model_linear / isotonic) scored on the table: fit sample, for the counts only. Rows at the rule's exact count (top-k of the raw scores); (a) full-stop share of flagged + 80% Wilson lower, (b) share of all full stops caught, (c) target trades flagged, KO-FIB share of the model flags.

## A: own refit, 5 entry-month folds (pooled out-of-fold)

### pooled | all Asia books

| row | entries | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | KO-FIB share of flags |
|---|---|---|---|---|---|---|---|
| RULE | 5691 | 922 (16.2) | 0.269 | 0.251 | 0.187 | 128 / 765 | 0.18 |
| MODEL at rule count (top-922) | 5691 | 922 (16.2) | 0.601 | 0.580 | 0.419 | 136 / 765 | 0.73 |

### pooled | non-fade KO-V3B16

| row | entries | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | KO-FIB share of flags |
|---|---|---|---|---|---|---|---|
| RULE | 358 | 48 (13.4) | 0.188 | 0.126 | 0.188 | 10 / 77 | 0.00 |
| MODEL at rule count (top-48) | 358 | 48 (13.4) | 0.375 | 0.291 | 0.375 | 27 / 77 | 0.00 |

### last six months | all Asia books

| row | entries | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | KO-FIB share of flags |
|---|---|---|---|---|---|---|---|
| RULE | 1446 | 184 (12.7) | 0.304 | 0.263 | 0.118 | 35 / 257 | 0.15 |
| MODEL at rule count (top-184) | 1446 | 184 (12.7) | 0.750 | 0.707 | 0.291 | 29 / 257 | 0.90 |

### last six months | non-fade KO-V3B16

| row | entries | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | KO-FIB share of flags |
|---|---|---|---|---|---|---|---|
| RULE | 61 | 11 (18.0) | 0.273 | 0.139 | 0.176 | 4 / 23 | 0.00 |
| MODEL at rule count (top-11) | 61 | 11 (18.0) | 0.273 | 0.139 | 0.176 | 7 / 23 | 0.00 |

## B: own refit, temporal (train before 2026-03-30, test after)

### test period | all Asia books

| row | entries | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | KO-FIB share of flags |
|---|---|---|---|---|---|---|---|
| RULE | 2094 | 296 (14.1) | 0.345 | 0.310 | 0.157 | 57 / 381 | 0.15 |
| MODEL at rule count (top-296) | 2094 | 296 (14.1) | 0.696 | 0.661 | 0.317 | 54 / 381 | 0.85 |

### test period | non-fade KO-V3B16

| row | entries | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | KO-FIB share of flags |
|---|---|---|---|---|---|---|---|
| RULE | 88 | 14 (15.9) | 0.357 | 0.216 | 0.200 | 5 / 32 | 0.00 |
| MODEL at rule count (top-14) | 88 | 14 (15.9) | 0.429 | 0.276 | 0.240 | 8 / 32 | 0.00 |

### test period, last six months | all Asia books

| row | entries | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | KO-FIB share of flags |
|---|---|---|---|---|---|---|---|
| RULE | 1446 | 184 (12.7) | 0.304 | 0.263 | 0.118 | 35 / 257 | 0.15 |
| MODEL at rule count (top-184) | 1446 | 184 (12.7) | 0.739 | 0.696 | 0.286 | 30 / 257 | 0.93 |

### test period, last six months | non-fade KO-V3B16

| row | entries | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | KO-FIB share of flags |
|---|---|---|---|---|---|---|---|
| RULE | 61 | 11 (18.0) | 0.273 | 0.139 | 0.176 | 4 / 23 | 0.00 |
| MODEL at rule count (top-11) | 61 | 11 (18.0) | 0.364 | 0.207 | 0.235 | 7 / 23 | 0.00 |

## C: the shipped pack members scored on the table (FIT SAMPLE: trained on these rows)

### pooled | all Asia books

| row | entries | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | KO-FIB share of flags |
|---|---|---|---|---|---|---|---|
| RULE | 5691 | 922 (16.2) | 0.269 | 0.251 | 0.187 | 128 / 765 | 0.18 |
| MODEL at rule count (top-922) | 5691 | 922 (16.2) | 0.679 | 0.659 | 0.473 | 119 / 765 | 0.72 |

### pooled | non-fade KO-V3B16

| row | entries | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | KO-FIB share of flags |
|---|---|---|---|---|---|---|---|
| RULE | 358 | 48 (13.4) | 0.188 | 0.126 | 0.188 | 10 / 77 | 0.00 |
| MODEL at rule count (top-48) | 358 | 48 (13.4) | 0.521 | 0.429 | 0.521 | 22 / 77 | 0.00 |

### last six months | all Asia books

| row | entries | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | KO-FIB share of flags |
|---|---|---|---|---|---|---|---|
| RULE | 1446 | 184 (12.7) | 0.304 | 0.263 | 0.118 | 35 / 257 | 0.15 |
| MODEL at rule count (top-184) | 1446 | 184 (12.7) | 0.788 | 0.747 | 0.305 | 22 / 257 | 0.93 |

### last six months | non-fade KO-V3B16

| row | entries | flagged (per 100) | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | KO-FIB share of flags |
|---|---|---|---|---|---|---|---|
| RULE | 61 | 11 (18.0) | 0.273 | 0.139 | 0.176 | 4 / 23 | 0.00 |
| MODEL at rule count (top-11) | 61 | 11 (18.0) | 0.545 | 0.360 | 0.353 | 5 / 23 | 0.00 |

