# PACK_REFIT_RECENCY_EXGATE_v1 (EX-GATE, 22:50Z; candidate v2 of the Asia and NY AM entry packs: refit on the extended tables with recent entries weighted more; the shipped v1r stays; research only)
Design: the pack's pair (LightGBM 250x8 + logistic, 79 / 77 inputs), five variants: no weights (the v1r recipe refitted on the data to the refit date) and recency weights 0.5^(age in days / half-life) with half-lives 180, 90 and 45 days; 3 seeds each. Held-out windows that exist: (i) lab June-October: fit on entries to 2026-06-14, test 2026-06-15 to 2026-10-29; (ii) NEVER-SEEN 2026-10-30 to 2026-12-09: fit on entries to 2026-10-29, test on the added rows. A refit on ALL the extended data (to 12-09) has NO held-out window after it: none exists, so it is not scored here. At the rule's flag count; (a) full-stop share of flagged, (b) share of all full stops caught, (c) target trades flagged; the plain (book, side) table of EX-NYPM's kind (rebuilt on my tables) and the 3-minute rule alongside; key share = KO-FIB (Asia) / NY-OFI (NY AM) share of the flagged. Means over 3 seeds. Non-fade NY AM books; Asia all books.
| session | window | model | n | flags | (a) | (b) | (c) | KO-FIB / NY-OFI share of flagged |
|---|---|---|---|---|---|---|---|---|
| ASIA | lab June-Oct (train to 2026-06-14) | 3-minute rule | 1437 | 182 | 0.308 | 0.118 | 0.135 | 0.15 |
| ASIA | lab June-Oct (train to 2026-06-14) | (book, side) table | 1437 | 182 | 0.725 | 0.279 | 0.079 | 1.00 |
| ASIA | lab June-Oct (train to 2026-06-14) | refit, no weights (v1r recipe) | 1437 | 182 | 0.747 | 0.288 | 0.110 | 0.89 |
| ASIA | lab June-Oct (train to 2026-06-14) | refit, recency half-life 180 d | 1437 | 182 | 0.742 | 0.285 | 0.107 | 0.88 |
| ASIA | lab June-Oct (train to 2026-06-14) | refit, recency half-life 90 d | 1437 | 182 | 0.742 | 0.285 | 0.110 | 0.86 |
| ASIA | lab June-Oct (train to 2026-06-14) | refit, recency half-life 45 d | 1437 | 182 | 0.736 | 0.283 | 0.114 | 0.83 |
| ASIA | NEVER-SEEN 10-30..12-09 (train to 2026-10-29) | 3-minute rule | 381 | 75 | 0.480 | 0.231 | 0.150 | 0.16 |
| ASIA | NEVER-SEEN 10-30..12-09 (train to 2026-10-29) | (book, side) table | 381 | 75 | 0.693 | 0.333 | 0.130 | 0.88 |
| ASIA | NEVER-SEEN 10-30..12-09 (train to 2026-10-29) | refit, no weights (v1r recipe) | 381 | 75 | 0.689 | 0.331 | 0.177 | 0.79 |
| ASIA | NEVER-SEEN 10-30..12-09 (train to 2026-10-29) | refit, recency half-life 180 d | 381 | 75 | 0.693 | 0.333 | 0.180 | 0.79 |
| ASIA | NEVER-SEEN 10-30..12-09 (train to 2026-10-29) | refit, recency half-life 90 d | 381 | 75 | 0.676 | 0.325 | 0.183 | 0.79 |
| ASIA | NEVER-SEEN 10-30..12-09 (train to 2026-10-29) | refit, recency half-life 45 d | 381 | 75 | 0.662 | 0.318 | 0.183 | 0.77 |
| NYAM | lab June-Oct (train to 2026-06-14) | 3-minute rule | 540 | 160 | 0.369 | 0.333 | 0.278 | 0.25 |
| NYAM | lab June-Oct (train to 2026-06-14) | (book, side) table | 540 | 160 | 0.475 | 0.429 | 0.148 | 0.57 |
| NYAM | lab June-Oct (train to 2026-06-14) | refit, no weights (v1r recipe) | 540 | 160 | 0.485 | 0.439 | 0.182 | 0.54 |
| NYAM | lab June-Oct (train to 2026-06-14) | refit, recency half-life 180 d | 540 | 160 | 0.496 | 0.448 | 0.174 | 0.54 |
| NYAM | lab June-Oct (train to 2026-06-14) | refit, recency half-life 90 d | 540 | 160 | 0.500 | 0.452 | 0.165 | 0.55 |
| NYAM | lab June-Oct (train to 2026-06-14) | refit, recency half-life 45 d | 540 | 160 | 0.485 | 0.439 | 0.170 | 0.55 |
| NYAM | NEVER-SEEN 10-30..12-09 (train to 2026-10-29) | 3-minute rule | 86 | 26 | 0.346 | 0.391 | 0.259 | 0.23 |
| NYAM | NEVER-SEEN 10-30..12-09 (train to 2026-10-29) | (book, side) table | 86 | 26 | 0.462 | 0.522 | 0.190 | 0.31 |
| NYAM | NEVER-SEEN 10-30..12-09 (train to 2026-10-29) | refit, no weights (v1r recipe) | 86 | 26 | 0.359 | 0.406 | 0.236 | 0.31 |
| NYAM | NEVER-SEEN 10-30..12-09 (train to 2026-10-29) | refit, recency half-life 180 d | 86 | 26 | 0.436 | 0.493 | 0.201 | 0.31 |
| NYAM | NEVER-SEEN 10-30..12-09 (train to 2026-10-29) | refit, recency half-life 90 d | 86 | 26 | 0.385 | 0.435 | 0.224 | 0.31 |
| NYAM | NEVER-SEEN 10-30..12-09 (train to 2026-10-29) | refit, recency half-life 45 d | 86 | 26 | 0.385 | 0.435 | 0.224 | 0.29 |

READING: recency weighting does NOT help consistently. Asia lab June-October: unweighted 0.747 against 0.742 / 0.742 / 0.736 for half-lives 180 / 90 / 45; never-seen: unweighted 0.689, 180 d 0.693, 90 d 0.676, 45 d 0.662, and the plain (book, side) table 0.693 (equal to the best refit; the table flags fewer target trades: 0.130 against 0.177-0.183). NY AM lab June-October: unweighted 0.485, 180 d 0.496, 90 d 0.500, 45 d 0.485 against the table 0.475 (+0.00 to +0.03 over the table); never-seen (86 entries, 26 flags): unweighted 0.359 (the shipped result), 180 d 0.436, 90 d 0.385, 45 d 0.385 against the table 0.462: no refit beats the table, 180 d is the least bad; n is tiny. So candidate v2 is NOT better than v1r in any way that survives the held-out windows; no v2 is proposed. Not measured: refits on the full extended data (no window after it), other half-lives per book, the hyperparameters.
