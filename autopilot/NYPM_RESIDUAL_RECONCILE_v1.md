# NYPM_RESIDUAL_RECONCILE_v1: the NY PM residual set, EX-NYPM and EX-GATE agree (15 Dec 2026)

Residual = non-fade entries the 3-minute rule LETS THROUGH with the trail side (rule flag = 0 and with_trail_3 = +1), label lab_full_stop (bare trade ends at its original stop); source ENTRY_MODEL_TABLE_NYPM_v2 (v3 for EX-GATE: same rows plus the Hawkes columns). The two pages differed only in the BOOK SET:

| book | entries | full stops | last six months: entries / full stops | in EX-GATE's page (NP-BOND + NP-DOW) | in EX-NYPM's first page |
|---|---|---|---|---|---|
| KO-NPA04 | 497 | 178 | 75 / 31 | no (a fade view in the draft book types) | yes (table says fade = False) |
| NP-BOND | 157 | 0 | 24 / 0 | yes | yes |
| NP-DOW | 194 | 33 | 28 / 4 | yes | yes |
| total | 848 | 211 | 127 / 35 | 351 / 33 (52 / 4 last six months) | 848 / 211 (127 / 35) |

Filter, both sides: flag == 0, with_trail_3 == +1, no date start, no NaN-row drop, no minimum-bars rule. EX-GATE excluded KO-NPA04 and NP-DELTA as fades (draft book types); the table's `fade` column marks NP-DELTA only. NY AM (1,895 / 478) and London (1,643 / 137) were identical on both sides. Counts above are my own per-book counts (EX-GATE's 178 for KO-NPA04 was derived by difference and agrees with mine).

Agreed use: the 848 / 211 set (KO-NPA04 included) is the better-powered set; the 351 / 33 set (NP-BOND + NP-DOW, 4 full stops in the last six months) is the books-as-drafted set. Both are rerun in ENTRY_RESIDUAL_PERBOOK_FP_EXNYPM_v1.md (848 set) and below (351 set; 10 flags per 100, shrunk k 25, temporal 3 cuts x 5 seeds, entry-month 5 folds x 5 seeds, last six months first):

| set | scheme | period | cells | residual entries (mean) | base | pooled base inputs: right / shrunk | + two-state HMM FP: shrunk | state-only (book, side): shrunk | random: shrunk |
|---|---|---|---|---|---|---|---|---|---|
| 351 / 33 | temporal | last six months | 3 | 52 | 0.077 | 0.547 / 0.155 | 0.153 | 0.080 | 0.071 |
| 351 / 33 | temporal | test pooled | 3 | 108 | 0.131 | 0.463 / 0.227 | 0.238 | 0.160 | 0.135 |
| 351 / 33 | entry-month | test pooled | 5 | 70 | 0.093 | 0.445 / 0.172 | 0.171 | 0.105 | 0.100 |
| 848 / 211 | temporal | last six months | 3 | 127 | 0.276 | 0.400 / 0.318 | 0.332 | 0.334 | 0.280 |
| 848 / 211 | temporal | test pooled | 3 | 245 | 0.293 | 0.378 / 0.338 | 0.351 | 0.372 | 0.312 |
| 848 / 211 | entry-month | test pooled | 5 | 170 | 0.249 | 0.362 / 0.296 | 0.295 | 0.279 | 0.250 |

Reading: on the 351 / 33 set the model rows sit above state-only and random (last six months 0.155 vs 0.080 / 0.071) but on 52 entries with 4 full stops: the top 10 per 100 is 5 entries a cell, so each cell is 1-3 hits. On the 848 / 211 set the model is no better than the state-only (book, side) table (0.318-0.351 vs 0.334-0.372). NY PM residual stays 'thin'; nothing is claimed.
