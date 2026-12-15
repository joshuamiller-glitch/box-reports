# ENTRY_TREND_VS_RULE_NY_EXNYPM_v1: entry model against the 3-minute trail rule, NY AM and NY PM, non-fade books (EX-NYPM, 15 Dec 2026; layout of ENTRY_TREND_VS_RULE_ASIA_EXGATE_v1.md)

Scope: NON-FADE books only (NY-FIB, NY-NODE, NY-BOLL, NP-DELTA out). Source: ENTRY_MODEL_TABLE_{NYAM,NYPM}_v2. LABEL = lab_full_stop (bare trade ends at its original -1 R stop); A2 not used. Rule = EX-GATE 3-minute trail (flag = entry against the trail side), settings not searched. Model = out-of-fold raw scores (month index mod 5) of the better of 2 families by pooled AUC (boosted trees leaf 20; extremely randomised trees; 2 families tried, mild selection effect). Rows: RULE; MODEL at the rule's exact count (top-k of raw scores per scope); STATE-ONLY (book x side full-stop rate, out of fold) at the same count as a reference; MODEL at dial lines 5/10/20 flags per 100, each line = that quantile of the pooled out-of-fold scores (a rate chosen up front, not tuned; floor is 5 per 100), applied to both scopes. Figures: (a) full-stop share of flagged + 80% Wilson lower; (b) share of ALL full stops flagged; (c) target trades flagged, count and share. Model beats rule only if (a) and (b) better and (c) not worse, pooled AND last six months (entries from 2026-06-14).

## NY AM: 2,697 non-fade entries; AUC on full stop: boosted trees 0.758, extremely randomised trees 0.765, state_only 0.700; model = extremely randomised trees

### NY AM, pooled

| row | entries | flagged | per 100 | full stops flagged / all | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|---|---|---|
| RULE (3-minute trail, entry against the trail side = flagged) | 2697 | 802 | 29.7 | 242 / 720 | 0.302 | 0.281 | 0.336 | 348 / 1276 | 0.273 |
| MODEL (extremely randomised trees) at the rule's count (top-802 of the scope) | 2697 | 802 | 29.7 | 401 / 720 | 0.500 | 0.477 | 0.557 | 179 / 1276 | 0.140 |
| STATE-ONLY (book x side rate, out of fold) at the rule's count (top-802; ties by book) | 2697 | 802 | 29.7 | 362 / 720 | 0.451 | 0.429 | 0.503 | 143 / 1276 | 0.112 |
| MODEL (extremely randomised trees) dial line 5 per 100 (score >= 0.657, set on the pooled out-of-fold scores) | 2697 | 135 | 5.0 | 106 / 720 | 0.785 | 0.737 | 0.147 | 0 / 1276 | 0.000 |
| MODEL (extremely randomised trees) dial line 10 per 100 (score >= 0.554, set on the pooled out-of-fold scores) | 2697 | 270 | 10.0 | 180 / 720 | 0.667 | 0.629 | 0.250 | 0 / 1276 | 0.000 |
| MODEL (extremely randomised trees) dial line 20 per 100 (score >= 0.393, set on the pooled out-of-fold scores) | 2697 | 540 | 20.0 | 310 / 720 | 0.574 | 0.547 | 0.431 | 38 / 1276 | 0.030 |

Test (pooled): (a) 0.500 vs 0.302; (b) 0.557 vs 0.336; (c) 0.140 vs 0.273: model BEATS the rule.

### NY AM, last six months (entry from 2026-06-14)

| row | entries | flagged | per 100 | full stops flagged / all | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|---|---|---|
| RULE (3-minute trail, entry against the trail side = flagged) | 545 | 163 | 29.9 | 60 / 179 | 0.368 | 0.321 | 0.335 | 79 / 280 | 0.282 |
| MODEL (extremely randomised trees) at the rule's count (top-163 of the scope) | 545 | 163 | 29.9 | 89 / 179 | 0.546 | 0.496 | 0.497 | 43 / 280 | 0.154 |
| STATE-ONLY (book x side rate, out of fold) at the rule's count (top-163; ties by book) | 545 | 163 | 29.9 | 76 / 179 | 0.466 | 0.417 | 0.425 | 45 / 280 | 0.161 |
| MODEL (extremely randomised trees) dial line 5 per 100 (score >= 0.657, set on the pooled out-of-fold scores) | 545 | 41 | 7.5 | 31 / 179 | 0.756 | 0.661 | 0.173 | 0 / 280 | 0.000 |
| MODEL (extremely randomised trees) dial line 10 per 100 (score >= 0.554, set on the pooled out-of-fold scores) | 545 | 56 | 10.3 | 40 / 179 | 0.714 | 0.632 | 0.223 | 0 / 280 | 0.000 |
| MODEL (extremely randomised trees) dial line 20 per 100 (score >= 0.393, set on the pooled out-of-fold scores) | 545 | 98 | 18.0 | 59 / 179 | 0.602 | 0.537 | 0.330 | 11 / 280 | 0.039 |

Test (last six months (entry from 2026-06-14)): (a) 0.546 vs 0.368; (b) 0.497 vs 0.335; (c) 0.154 vs 0.282: model BEATS the rule.

## NY PM: 1,723 non-fade entries; AUC on full stop: boosted trees 0.762, extremely randomised trees 0.767, state_only 0.686; model = extremely randomised trees

### NY PM, pooled

| row | entries | flagged | per 100 | full stops flagged / all | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|---|---|---|
| RULE (3-minute trail, entry against the trail side = flagged) | 1723 | 875 | 50.8 | 197 / 408 | 0.225 | 0.208 | 0.483 | 117 / 357 | 0.328 |
| MODEL (extremely randomised trees) at the rule's count (top-875 of the scope) | 1723 | 875 | 50.8 | 343 / 408 | 0.392 | 0.371 | 0.841 | 314 / 357 | 0.880 |
| STATE-ONLY (book x side rate, out of fold) at the rule's count (top-875; ties by book) | 1723 | 875 | 50.8 | 290 / 408 | 0.331 | 0.311 | 0.711 | 357 / 357 | 1.000 |
| MODEL (extremely randomised trees) dial line 5 per 100 (score >= 0.475, set on the pooled out-of-fold scores) | 1723 | 87 | 5.0 | 34 / 408 | 0.391 | 0.326 | 0.083 | 35 / 357 | 0.098 |
| MODEL (extremely randomised trees) dial line 10 per 100 (score >= 0.449, set on the pooled out-of-fold scores) | 1723 | 173 | 10.0 | 69 / 408 | 0.399 | 0.352 | 0.169 | 72 / 357 | 0.202 |
| MODEL (extremely randomised trees) dial line 20 per 100 (score >= 0.403, set on the pooled out-of-fold scores) | 1723 | 345 | 20.0 | 149 / 408 | 0.432 | 0.398 | 0.365 | 143 / 357 | 0.401 |

Test (pooled): (a) 0.392 vs 0.225; (b) 0.841 vs 0.483; (c) 0.880 vs 0.328: model does NOT beat the rule. It fails only on (c): it flags more target trades because it flags more entries of the books that are mostly target winners / the full-stop-prone books are also the high-variance ones; read with the state-only row, which fails (c) the same way.

### NY PM, last six months (entry from 2026-06-14)

| row | entries | flagged | per 100 | full stops flagged / all | (a) right | Wilson 80% low | (b) caught | (c) target flagged / all | (c) share |
|---|---|---|---|---|---|---|---|---|---|
| RULE (3-minute trail, entry against the trail side = flagged) | 285 | 158 | 55.4 | 41 / 76 | 0.259 | 0.217 | 0.539 | 35 / 75 | 0.467 |
| MODEL (extremely randomised trees) at the rule's count (top-158 of the scope) | 285 | 158 | 55.4 | 65 / 76 | 0.411 | 0.362 | 0.855 | 65 / 75 | 0.867 |
| STATE-ONLY (book x side rate, out of fold) at the rule's count (top-158; ties by book) | 285 | 158 | 55.4 | 58 / 76 | 0.367 | 0.320 | 0.763 | 75 / 75 | 1.000 |
| MODEL (extremely randomised trees) dial line 5 per 100 (score >= 0.475, set on the pooled out-of-fold scores) | 285 | 23 | 8.1 | 5 / 76 | 0.217 | 0.128 | 0.066 | 14 / 75 | 0.187 |
| MODEL (extremely randomised trees) dial line 10 per 100 (score >= 0.449, set on the pooled out-of-fold scores) | 285 | 45 | 15.8 | 19 / 76 | 0.422 | 0.332 | 0.250 | 22 / 75 | 0.293 |
| MODEL (extremely randomised trees) dial line 20 per 100 (score >= 0.403, set on the pooled out-of-fold scores) | 285 | 90 | 31.6 | 41 / 76 | 0.456 | 0.390 | 0.539 | 39 / 75 | 0.520 |

Test (last six months (entry from 2026-06-14)): (a) 0.411 vs 0.259; (b) 0.855 vs 0.539; (c) 0.867 vs 0.467: model does NOT beat the rule. It fails only on (c): it flags more target trades because it flags more entries of the books that are mostly target winners / the full-stop-prone books are also the high-variance ones; read with the state-only row, which fails (c) the same way.

No profit tables, no with/without. Scripts: /tmp/rb/wb/entry_vs_rule.py; json beside it (serverC and box 1).
