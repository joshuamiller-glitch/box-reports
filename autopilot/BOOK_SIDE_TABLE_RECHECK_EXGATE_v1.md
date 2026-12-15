# BOOK_SIDE_TABLE_RECHECK_EXGATE_v1 (EX-GATE, 22:35Z; independent rebuild of EX-NYPM's plain (book, side) table against the entry model, plus the within-book read; research only)
## Match with EX-NYPM (ENTRY_MODEL_VS_STATE_TABLE_EXNYPM_v1)
My own code, my own tables (ENTRY_MODEL_TABLE v2 and the scored forward csvs): the plain table = full-stop rate by (book, side) from the training entries, smoothed with 5 pseudo-entries toward the overall rate; the table and the model each flag the same number of entries as the 3-minute rule (the top-k by score). It MATCHES: NY AM temporal test pooled table 0.497 vs model 0.503 (EX-NYPM 0.494 vs 0.507), six months 0.454 vs 0.509 (0.462 vs 0.515); Asia temporal pooled 0.669 vs 0.693 (0.677 vs 0.696); never-seen Asia 0.712 vs 0.685 (0.712 vs 0.699 with the range ratios NaN: the model figure moves with that input, the table does not); never-seen NY AM table 0.478 vs model 0.304 (his 0.457: a one-entry difference of 11 against 10 of 23; the table's smoothing or training set differs slightly). Differences are within one or two entries or 0.01-0.02.
## Headline, from the tables below
At the rule's count the model beats the 3-minute rule (a) by a wide margin and the plain table also does: the model's extra over the table in (a) is +0.04 to +0.05 pooled and in the last six months out-of-fold (Asia 0.601 vs 0.549, 0.750 vs 0.712; NY AM 0.499 vs 0.456, 0.503 vs 0.460), +0.02 to +0.06 on the temporal fold (Asia 0.693 vs 0.669 and 0.750 vs 0.728; NY AM 0.503 vs 0.497 and 0.509 vs 0.454), and on the never-seen window it is NEGATIVE (Asia 0.685 vs 0.712; NY AM 0.304 vs 0.478, 81 entries). The table also flags fewer target trades (c) in every block. So most of the model's gain over the rule is which book and which side: a plain table captures it.
## Within book (lab months, out-of-fold, first dial line): the model separates inside the two books that carry its flags
KO-FIB: flagged entries are full stops 0.756 (386 of 1,005 entries flagged) against 0.418 unflagged (book base 0.548); the rule: 0.631 flagged against 0.532 unflagged. NY-OFI (NY AM): flagged 0.652 (316 of 557) against 0.419 unflagged (base 0.551); the rule 0.586 against 0.525. Every other book has 0-30 flagged entries (AS-PNF 17: 0.647 vs 0.241; konma04 30: 0.533 vs 0.235; AS-FADE 10: 0.300 vs 0.207; the rest none or one): too few flags to read. So the model's own skill sits inside KO-FIB and NY-OFI, about +0.34 and +0.23 over the unflagged entries of the same book; on the never-seen window inside KO-FIB it was 0.822 against 0.556 (45 and 18 entries) [FORWARD_TEST_ENTRY_PACKS_EXGATE_v2].
## Tables
## ASIA
**ENTRY-MONTH out-of-fold, pooled: n = 5691, full stops 1323 (0.232), rule flags 922**
| row | flags | (a) full-stop share of flagged | (b) share of full stops caught | (c) target trades flagged |
|---|---|---|---|---|
| 3-minute rule | 922 | 0.269 | 0.187 | 0.167 |
| model at the rule count | 922 | 0.601 | 0.419 | 0.178 |
| (book, side) table at the rule count | 922 | 0.549 | 0.382 | 0.124 |
**ENTRY-MONTH out-of-fold, last six months: n = 1446, full stops 475 (0.328), rule flags 184**
| row | flags | (a) full-stop share of flagged | (b) share of full stops caught | (c) target trades flagged |
|---|---|---|---|---|
| 3-minute rule | 184 | 0.304 | 0.118 | 0.136 |
| model at the rule count | 184 | 0.750 | 0.291 | 0.113 |
| (book, side) table at the rule count | 184 | 0.712 | 0.276 | 0.082 |
**TEMPORAL (train < session cut), test pooled: n = 2094, full stops 649 (0.310), rule flags 296**
| row | flags | (a) full-stop share of flagged | (b) share of full stops caught | (c) target trades flagged |
|---|---|---|---|---|
| 3-minute rule | 296 | 0.345 | 0.157 | 0.150 |
| model at the rule count | 296 | 0.693 | 0.316 | 0.134 |
| (book, side) table at the rule count | 296 | 0.669 | 0.305 | 0.108 |
**TEMPORAL (train < session cut), last six months: n = 1446, full stops 475 (0.328), rule flags 184**
| row | flags | (a) full-stop share of flagged | (b) share of full stops caught | (c) target trades flagged |
|---|---|---|---|---|
| 3-minute rule | 184 | 0.304 | 0.118 | 0.136 |
| model at the rule count | 184 | 0.750 | 0.291 | 0.109 |
| (book, side) table at the rule count | 184 | 0.728 | 0.282 | 0.078 |
**NEVER-SEEN 2026-10-30..12-09 (state table fitted on all lab entries; model = shipped pack): n = 372, full stops 154 (0.414), rule flags 73**
| row | flags | (a) full-stop share of flagged | (b) share of full stops caught | (c) target trades flagged |
|---|---|---|---|---|
| 3-minute rule | 73 | 0.493 | 0.234 | 0.147 |
| model at the rule count | 73 | 0.685 | 0.325 | 0.168 |
| (book, side) table at the rule count | 73 | 0.712 | 0.338 | 0.126 |
**WITHIN BOOK, lab months (out-of-fold odds; flag = odds >= 0.600, the first dial line): flagged vs unflagged full-stop share**
| book | n | base | flagged n | flagged full-stop share | unflagged n | unflagged share | rule: flagged share | rule: unflagged share |
|---|---|---|---|---|---|---|---|---|
| AS-FADE | 1677 | 0.208 | 10 | 0.300 | 1667 | 0.207 | 0.231 | 0.202 |
| AS-PNF | 837 | 0.250 | 17 | 0.647 | 820 | 0.241 | 0.264 | 0.247 |
| AS-RSI | 419 | 0.093 | 0 | - | 419 | 0.093 | 0.132 | 0.089 |
| KO-FADE | 318 | 0.201 | 2 | 0.500 | 316 | 0.199 | 0.216 | 0.199 |
| KO-FIB | 1005 | 0.548 | 386 | 0.756 | 619 | 0.418 | 0.631 | 0.532 |
| KO-RVWB | 1077 | 0.059 | 0 | - | 1077 | 0.059 | 0.058 | 0.060 |
| KO-V3B16 | 358 | 0.134 | 0 | - | 358 | 0.134 | 0.188 | 0.126 |

## NYAM
**ENTRY-MONTH out-of-fold, pooled: n = 2697, full stops 720 (0.267), rule flags 802**
| row | flags | (a) full-stop share of flagged | (b) share of full stops caught | (c) target trades flagged |
|---|---|---|---|---|
| 3-minute rule | 802 | 0.302 | 0.336 | 0.273 |
| model at the rule count | 802 | 0.499 | 0.556 | 0.161 |
| (book, side) table at the rule count | 802 | 0.456 | 0.508 | 0.112 |
**ENTRY-MONTH out-of-fold, last six months: n = 545, full stops 179 (0.328), rule flags 163**
| row | flags | (a) full-stop share of flagged | (b) share of full stops caught | (c) target trades flagged |
|---|---|---|---|---|
| 3-minute rule | 163 | 0.368 | 0.335 | 0.282 |
| model at the rule count | 163 | 0.503 | 0.458 | 0.175 |
| (book, side) table at the rule count | 163 | 0.460 | 0.419 | 0.164 |
**TEMPORAL (train < session cut), test pooled: n = 993, full stops 311 (0.313), rule flags 290**
| row | flags | (a) full-stop share of flagged | (b) share of full stops caught | (c) target trades flagged |
|---|---|---|---|---|
| 3-minute rule | 290 | 0.334 | 0.312 | 0.275 |
| model at the rule count | 290 | 0.503 | 0.469 | 0.176 |
| (book, side) table at the rule count | 290 | 0.497 | 0.463 | 0.141 |
**TEMPORAL (train < session cut), last six months: n = 545, full stops 179 (0.328), rule flags 163**
| row | flags | (a) full-stop share of flagged | (b) share of full stops caught | (c) target trades flagged |
|---|---|---|---|---|
| 3-minute rule | 163 | 0.368 | 0.335 | 0.282 |
| model at the rule count | 163 | 0.509 | 0.464 | 0.182 |
| (book, side) table at the rule count | 163 | 0.454 | 0.413 | 0.175 |
**NEVER-SEEN 2026-10-30..12-09 (state table fitted on all lab entries; model = shipped pack): n = 81, full stops 21 (0.259), rule flags 23**
| row | flags | (a) full-stop share of flagged | (b) share of full stops caught | (c) target trades flagged |
|---|---|---|---|---|
| 3-minute rule | 23 | 0.348 | 0.381 | 0.236 |
| model at the rule count | 23 | 0.304 | 0.333 | 0.236 |
| (book, side) table at the rule count | 23 | 0.478 | 0.524 | 0.164 |
**WITHIN BOOK, lab months (out-of-fold odds; flag = odds >= 0.458, the first dial line): flagged vs unflagged full-stop share**
| book | n | base | flagged n | flagged full-stop share | unflagged n | unflagged share | rule: flagged share | rule: unflagged share |
|---|---|---|---|---|---|---|---|---|
| KO-NK2 | 432 | 0.081 | 0 | - | 432 | 0.081 | 0.086 | 0.080 |
| NY-EMA | 229 | 0.271 | 1 | 0.000 | 228 | 0.272 | 0.310 | 0.265 |
| NY-OFI | 557 | 0.551 | 316 | 0.652 | 241 | 0.419 | 0.586 | 0.525 |
| konma04 | 1064 | 0.243 | 30 | 0.533 | 1034 | 0.235 | 0.228 | 0.248 |
| konmc01 | 415 | 0.137 | 0 | - | 415 | 0.137 | 0.143 | 0.132 |
