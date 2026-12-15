# ENTRY_STATE_TABLE_PACK_EXGATE_v1 (EX-GATE; the plain (book, side) table as a shippable pack, built first; research only; no profit tables)
Base: ENTRY_STATE_TABLE_EXNYPM_v1 (EX-NYPM) and BOOK_SIDE_TABLE_RECHECK_EXGATE_v1. Data: ENTRY_MODEL_TABLE_{ASIA,NYAM,NYPM}_v4 (extended to 2026-12-09 / 12-08; ENTRY_TABLES_EXTENDED_EXGATE_v1.md). Parity folder: ENTRY_STATE_TABLE_PARITY_EXGATE_v1/ (box 1: /mnt/l2/l2vast/_exgate_box1/par/ENTRY_STATE_TABLE_PARITY_EXGATE_v1/, also serverC /mnt/l2/l2vast/_exgate_v157/): per session lookup_ALL.csv, lookup_FROZEN.csv, test_vectors.csv (every cell, expected flag, both versions), parity_40.csv (40 real entries: 20 flagged-cell, 20 not; trade-log fields), and manifest.json (X and N per session).
## THE RULE (one sentence per session)
- CELL = (book, side): `book` exactly as in the trade log's `book` column (e.g. KO-FIB, NY-OFI, KO-NPA04), side LONG or SHORT (log `side`). Nothing else: no time, no price, no state. The strategy's internal book id (the log's book_id hash) is NOT used here; the relay maps its ids to these names.
- FLAG the entry if its cell has at least N = 30 entries in the table and its full-stop share (share of the cell's entries that end at the original stop) is at least X. Cells with fewer than 30 entries (a new book or side): no flag.
- X is chosen per session as the LOOSEST line that flags 5 to 15 per 100 of ALL entries (the same range as the model dials); the written X is the midpoint between the lowest flagged cell's share and the next cell below it. Asia X = 0.560 (ALL) / 0.548 (FROZEN) flags KO-FIB LONG only (8.9 per 100); KO-FIB SHORT sits just under the line (0.558 / 0.542): with a looser X both KO-FIB cells flag, 17.6 per 100, above the range; this one is a hair's breadth and the pack should say so. NY AM X = 0.477 / 0.473 flags NY-OFI LONG and SHORT (12.9 / 13.1 per 100). NY PM X = 0.353 / 0.348 flags KO-NPA04 LONG (14.7 / 14.8 per 100).
- London: THE TABLE NEVER ACTS. The highest cell is kolnb09 SHORT at 0.224 (317 entries; LONG 0.194), LO-CRUDE 0.049 / 0.045, LO-BOND 0.026 / 0.037 (all 2,850 entries, base 0.082): no cell stops out as often as 3 in 10, and skipping one throws away target trades; the 3-minute rule is worse than nothing there too (ENTRY_TREND_VS_RULE_OTHER_SESSIONS_EXGATE_v1).
- ACTION at flag: the same as the model packs' first dial: the relay's choice of skip or halve; the table itself changes no size. Both lookups are given: ALL (to 12-09, ship this) and FROZEN (lab only, to 10-30 / 11-03: the one the never-seen read used).
## REFRESH (monthly)
(1) First trading day of the month, outside session hours: rebuild lookup_ALL from every bare-replay entry up to the last complete day (cell definition unchanged). (2) Re-pick X by the rule above. (3) Keep the flagged-cell set of the previous month unless the new set differs by a cell whose share is more than 0.02 away from X (cells within 0.02 of X are the ones that flip). (4) Rate check: flags per 100 of the last 60 days of entries must stay within 0.5 to 1.5 times the set rate (Asia 8.9, NY AM 12.9, NY PM 14.7); outside it, re-pick X. NOT tested for tables: EX-NYPM's 60-day rate-targeted line was tested on model scores (ENTRY_DIAL_RATE_DRIFT_EXNYPM_v1); for the table the month-by-month stability below is the only measurement.
## HOW TO READ THE NUMBERS BOX (per session below)
(a) = full-stop share of the flagged entries; (b) = share of all full-stop entries flagged; (c) = share of target trades flagged. 'lab test' = trained before the session's cut date (Asia 2026-03-30, NY AM 2026-02-19, NY PM 2025-12-16) with X chosen on the training part, tested after; 'NEVER-SEEN' = the frozen table applied to the entries added after the lab ended; 'model pair at the table's count' = the pack recipe (LightGBM + logistic, all books of the session) refit on the same training data, taking the same number of flags by score. The numbers differ a little from BOOK_SIDE_TABLE_RECHECK_EXGATE_v1 because that page used the rule's flag count and a (book, side) table smoothed with 5 pseudo-entries; here the flag count is the table's own and the cell shares are raw. Headline of the box: the table acts 8 to 16 times per 100 in the lab test; its right share is 0.66 (Asia, 0.72 last six months), 0.64 (NY AM) and 0.40 (NY PM); on the never-seen window 0.690 (Asia, 29 flags), 0.571 (NY AM, 7 flags), 0.600 (NY PM, 5 flags): the model pair at the same count was 0.793 / 0.714 / 0.600; the 3-minute rule's flagged were 0.493 / 0.371 / 0.419. The never-seen cells are 5 to 29 flags: they cannot separate the table from the model. Stability over the last 14 months (table refit each month on earlier entries): the flagged cell set changed 0 times in Asia, 3 times in NY AM (it started acting in 2026-06; before that no cell reached the range) and 2 times in NY PM (off in 2026-03 and 04, back in 05): 0.00-0.21 changes a month.

## ASIA (trade-log session name ASIA)
Entries: all 6063 (to 2026-12-09 04:26), lab/frozen 5691 (to 2026-10-30 04:22), added 372. Cell = (book name as in the trade log `book` column, side LONG / SHORT). No other state field. Full-stop share = share of the cell's entries that end at the original stop (bare replay).
RULE: flag the entry if its cell has >= 30 entries and train full-stop share >= X. X chosen = the loosest line that holds 5-15 flags per 100 of all entries: ALL-data version X = 0.560 (8.9 per 100 over all entries), FROZEN (lab only) version X = 0.548 (8.9 per 100).
Next cells below the line (a looser X would add them): KO-FIB SHORT share 0.558 n 530; AS-PNF SHORT share 0.275 n 425.
LOOKUP (ALL data to 12-09 | FROZEN before the added rows) -- flagged cells in bold:
| book | side | n ALL | share ALL | flag ALL | n FROZEN | share FROZEN | flag FROZEN |
|---|---|---|---|---|---|---|---|
| KO-FIB | LONG | 538 | 0.561 | **FLAG** | 509 | 0.554 | **FLAG** |
| KO-FIB | SHORT | 530 | 0.558 | no | 496 | 0.542 | no |
| AS-PNF | SHORT | 425 | 0.275 | no | 415 | 0.270 | no |
| AS-FADE | LONG | 888 | 0.239 | no | 821 | 0.223 | no |
| AS-PNF | LONG | 438 | 0.235 | no | 422 | 0.230 | no |
| KO-FADE | LONG | 160 | 0.219 | no | 155 | 0.213 | no |
| AS-FADE | SHORT | 946 | 0.214 | no | 856 | 0.193 | no |
| KO-FADE | SHORT | 170 | 0.206 | no | 163 | 0.190 | no |
| KO-V3B16 | SHORT | 161 | 0.193 | no | 155 | 0.194 | no |
| AS-RSI | SHORT | 199 | 0.146 | no | 181 | 0.116 | no |
| KO-V3B16 | LONG | 211 | 0.100 | no | 203 | 0.089 | no |
| AS-RSI | LONG | 251 | 0.080 | no | 238 | 0.076 | no |
| KO-RVWB | SHORT | 575 | 0.077 | no | 538 | 0.069 | no |
| KO-RVWB | LONG | 571 | 0.053 | no | 539 | 0.050 | no |
Cells with fewer than 30 entries: NO flag (treated as unknown; a new book or side has no history).
HONEST NUMBERS (n = entries; (a) full-stop share of flagged; (b) share of all full stops caught; (c) target trades flagged):
| window | row | entries | flags (per 100) | (a) | (b) | (c) |
|---|---|---|---|---|---|---|
| lab test (train before the session cut, X from train = 0.485) | state table | 2094 | 164 (7.8) | 0.659 | 0.166 | 0.045 |
| lab test (train before the session cut, X from train = 0.485) | 3-minute rule | 2094 | 296 (14.1) | 0.345 | 0.157 | 0.150 |
| lab test (train before the session cut, X from train = 0.485) | model pair at the table's count | 2094 | 164 (7.8) | 0.774 | 0.196 | 0.068 |
| lab test, last six months | state table | 1446 | 116 (8.0) | 0.716 | 0.175 | 0.039 |
| lab test, last six months | 3-minute rule | 1446 | 184 (12.7) | 0.304 | 0.118 | 0.136 |
| lab test, last six months | model pair at the table's count | 1446 | 116 (8.0) | 0.793 | 0.194 | 0.074 |
| NEVER-SEEN 2026-10-30 to 2026-12-09 (frozen table, X = 0.548) | state table | 372 | 29 (7.8) | 0.690 | 0.130 | 0.084 |
| NEVER-SEEN | 3-minute rule | 372 | 73 (19.6) | 0.493 | 0.234 | 0.147 |
| NEVER-SEEN | model pair (refit on lab, same recipe) at the table's count | 372 | 29 (7.8) | 0.793 | 0.149 | 0.053 |
STABILITY BY MONTH (table refit each month on all earlier entries, X re-chosen by the same rule): flagged cells, actual flag rate in the month, cells that changed status vs the month before, right share in the month
| month | entries | flagged cells | flags per 100 | cells that flipped | right |
|---|---|---|---|---|---|
| 2025-10 | 218 | KO-FIB L | 10.1 | 0 | 0.636 |
| 2025-12 | 155 | KO-FIB L | 7.7 | 0 | 0.417 |
| 2026-01 | 196 | KO-FIB L | 9.7 | 0 | 0.474 |
| 2026-02 | 206 | KO-FIB L | 9.2 | 0 | 0.684 |
| 2026-03 | 328 | KO-FIB L | 7.3 | 0 | 0.708 |
| 2026-04 | 192 | KO-FIB L | 8.9 | 0 | 0.412 |
| 2026-05 | 252 | KO-FIB L | 7.5 | 0 | 0.474 |
| 2026-06 | 366 | KO-FIB L | 5.5 | 0 | 0.800 |
| 2026-07 | 436 | KO-FIB L | 5.5 | 0 | 0.750 |
| 2026-08 | 250 | KO-FIB L | 11.2 | 0 | 0.643 |
| 2026-09 | 253 | KO-FIB L | 9.5 | 0 | 0.708 |
| 2026-10 | 319 | KO-FIB L | 9.4 | 0 | 0.767 |
| 2026-11 | 280 | KO-FIB L | 8.6 | 0 | 0.667 |
| 2026-12 | 91 | KO-FIB L | 5.5 | 0 | 0.800 |
Over the last 14 months 0 cell status changes in total (0.00 per month).
PARITY (file in the folder): ASIA/parity_40.csv (40 real entries: 20 in flagged cells, 20 in unflagged; raw trade-log fields: entry time, book, side, entry / exit price, exit word, lots).

## NYAM (trade-log session name NY_AM)
Entries: all 4389 (to 2026-12-08 15:02), lab/frozen 4246 (to 2026-10-30 14:02), added 143. Cell = (book name as in the trade log `book` column, side LONG / SHORT). No other state field. Full-stop share = share of the cell's entries that end at the original stop (bare replay).
RULE: flag the entry if its cell has >= 30 entries and train full-stop share >= X. X chosen = the loosest line that holds 5-15 flags per 100 of all entries: ALL-data version X = 0.477 (12.9 per 100 over all entries), FROZEN (lab only) version X = 0.473 (13.1 per 100).
Next cells below the line (a looser X would add them): NY-NODE LONG share 0.442 n 206; NY-NODE SHORT share 0.436 n 266.
LOOKUP (ALL data to 12-09 | FROZEN before the added rows) -- flagged cells in bold:
| book | side | n ALL | share ALL | flag ALL | n FROZEN | share FROZEN | flag FROZEN |
|---|---|---|---|---|---|---|---|
| NY-OFI | SHORT | 197 | 0.624 | **FLAG** | 194 | 0.629 | **FLAG** |
| NY-OFI | LONG | 367 | 0.512 | **FLAG** | 363 | 0.510 | **FLAG** |
| NY-NODE | LONG | 206 | 0.442 | no | 199 | 0.437 | no |
| NY-NODE | SHORT | 266 | 0.436 | no | 258 | 0.426 | no |
| NY-EMA | SHORT | 116 | 0.310 | no | 113 | 0.301 | no |
| NY-FIB | SHORT | 486 | 0.305 | no | 464 | 0.300 | no |
| NY-FIB | LONG | 405 | 0.284 | no | 388 | 0.276 | no |
| konma04 | LONG | 510 | 0.255 | no | 492 | 0.252 | no |
| NY-EMA | LONG | 118 | 0.237 | no | 116 | 0.241 | no |
| konma04 | SHORT | 591 | 0.230 | no | 572 | 0.236 | no |
| konmc01 | LONG | 228 | 0.158 | no | 223 | 0.148 | no |
| NY-BOLL | LONG | 248 | 0.129 | no | 240 | 0.129 | no |
| konmc01 | SHORT | 200 | 0.125 | no | 192 | 0.125 | no |
| KO-NK2 | LONG | 237 | 0.093 | no | 229 | 0.087 | no |
| KO-NK2 | SHORT | 214 | 0.079 | no | 203 | 0.074 | no |
Cells with fewer than 30 entries: NO flag (treated as unknown; a new book or side has no history).
HONEST NUMBERS (n = entries; (a) full-stop share of flagged; (b) share of all full stops caught; (c) target trades flagged):
| window | row | entries | flags (per 100) | (a) | (b) | (c) |
|---|---|---|---|---|---|---|
| lab test (train before the session cut, X from train = 0.431) | state table | 1611 | 174 (10.8) | 0.638 | 0.219 | 0.000 |
| lab test (train before the session cut, X from train = 0.431) | 3-minute rule | 1611 | 385 (23.9) | 0.369 | 0.280 | 0.233 |
| lab test (train before the session cut, X from train = 0.431) | model pair at the table's count | 1611 | 174 (10.8) | 0.603 | 0.207 | 0.053 |
| lab test, last six months | state table | 881 | 93 (10.6) | 0.624 | 0.203 | 0.000 |
| lab test, last six months | 3-minute rule | 881 | 211 (24.0) | 0.412 | 0.304 | 0.228 |
| lab test, last six months | model pair at the table's count | 881 | 93 (10.6) | 0.559 | 0.182 | 0.060 |
| NEVER-SEEN 2026-11-05 to 2026-12-08 (frozen table, X = 0.473) | state table | 143 | 7 (4.9) | 0.571 | 0.082 | 0.000 |
| NEVER-SEEN | 3-minute rule | 143 | 35 (24.5) | 0.371 | 0.265 | 0.237 |
| NEVER-SEEN | model pair (refit on lab, same recipe) at the table's count | 143 | 7 (4.9) | 0.714 | 0.102 | 0.000 |
STABILITY BY MONTH (table refit each month on all earlier entries, X re-chosen by the same rule): flagged cells, actual flag rate in the month, cells that changed status vs the month before, right share in the month
| month | entries | flagged cells | flags per 100 | cells that flipped | right |
|---|---|---|---|---|---|
| 2025-10 | 140 | NY-OFI S | 2.9 | 0 | 0.750 |
| 2025-12 | 177 | NY-OFI S | 1.7 | 0 | 0.667 |
| 2026-01 | 177 | - | 0.0 | 1 | - |
| 2026-02 | 198 | NY-OFI L, NY-OFI S | 9.6 | 2 | 0.737 |
| 2026-03 | 194 | NY-OFI L, NY-OFI S | 11.3 | 0 | 0.682 |
| 2026-04 | 177 | NY-OFI L, NY-OFI S | 11.9 | 0 | 0.619 |
| 2026-05 | 194 | NY-OFI L, NY-OFI S | 10.8 | 0 | 0.667 |
| 2026-06 | 226 | NY-OFI L, NY-OFI S | 9.3 | 0 | 0.714 |
| 2026-07 | 220 | NY-OFI L, NY-OFI S | 8.2 | 0 | 0.500 |
| 2026-08 | 188 | NY-OFI L, NY-OFI S | 11.2 | 0 | 0.667 |
| 2026-09 | 177 | NY-OFI L, NY-OFI S | 11.9 | 0 | 0.619 |
| 2026-10 | 176 | NY-OFI L, NY-OFI S | 12.5 | 0 | 0.636 |
| 2026-11 | 110 | NY-OFI L, NY-OFI S | 6.4 | 0 | 0.571 |
| 2026-12 | 33 | NY-OFI L, NY-OFI S | 0.0 | 0 | - |
Over the last 14 months 3 cell status changes in total (0.21 per month).
PARITY (file in the folder): NYAM/parity_40.csv (40 real entries: 20 in flagged cells, 20 in unflagged; raw trade-log fields: entry time, book, side, entry / exit price, exit word, lots).

## NYPM (trade-log session name NY_PM)
Entries: all 2679 (to 2026-12-08 17:56), lab/frozen 2614 (to 2026-11-03 17:49), added 65. Cell = (book name as in the trade log `book` column, side LONG / SHORT). No other state field. Full-stop share = share of the cell's entries that end at the original stop (bare replay).
RULE: flag the entry if its cell has >= 30 entries and train full-stop share >= X. X chosen = the loosest line that holds 5-15 flags per 100 of all entries: ALL-data version X = 0.353 (14.7 per 100 over all entries), FROZEN (lab only) version X = 0.348 (14.8 per 100).
Next cells below the line (a looser X would add them): KO-NPA04 SHORT share 0.332 n 397; NP-DELTA LONG share 0.321 n 539.
LOOKUP (ALL data to 12-09 | FROZEN before the added rows) -- flagged cells in bold:
| book | side | n ALL | share ALL | flag ALL | n FROZEN | share FROZEN | flag FROZEN |
|---|---|---|---|---|---|---|---|
| KO-NPA04 | LONG | 393 | 0.374 | **FLAG** | 388 | 0.371 | **FLAG** |
| KO-NPA04 | SHORT | 397 | 0.332 | no | 390 | 0.326 | no |
| NP-DELTA | LONG | 539 | 0.321 | no | 508 | 0.319 | no |
| NP-DELTA | SHORT | 402 | 0.318 | no | 383 | 0.311 | no |
| NP-DOW | LONG | 319 | 0.260 | no | 318 | 0.261 | no |
| NP-DOW | SHORT | 291 | 0.189 | no | 289 | 0.187 | no |
| NP-BOND | LONG | 171 | 0.000 | no | 171 | 0.000 | no |
| NP-BOND | SHORT | 167 | 0.000 | no | 167 | 0.000 | no |
Cells with fewer than 30 entries: NO flag (treated as unknown; a new book or side has no history).
HONEST NUMBERS (n = entries; (a) full-stop share of flagged; (b) share of all full stops caught; (c) target trades flagged):
| window | row | entries | flags (per 100) | (a) | (b) | (c) |
|---|---|---|---|---|---|---|
| lab test (train before the session cut, X from train = 0.328) | state table | 1009 | 157 (15.6) | 0.401 | 0.208 | 0.247 |
| lab test (train before the session cut, X from train = 0.328) | 3-minute rule | 1009 | 504 (50.0) | 0.276 | 0.459 | 0.458 |
| lab test (train before the session cut, X from train = 0.328) | model pair at the table's count | 1009 | 157 (15.6) | 0.484 | 0.251 | 0.234 |
| lab test, last six months | state table | 457 | 69 (15.1) | 0.406 | 0.209 | 0.245 |
| lab test, last six months | 3-minute rule | 457 | 240 (52.5) | 0.263 | 0.470 | 0.477 |
| lab test, last six months | model pair at the table's count | 457 | 69 (15.1) | 0.507 | 0.261 | 0.199 |
| NEVER-SEEN 2026-11-05 to 2026-12-08 (frozen table, X = 0.348) | state table | 65 | 5 (7.7) | 0.600 | 0.103 | 0.061 |
| NEVER-SEEN | 3-minute rule | 65 | 31 (47.7) | 0.419 | 0.448 | 0.455 |
| NEVER-SEEN | model pair (refit on lab, same recipe) at the table's count | 65 | 5 (7.7) | 0.600 | 0.103 | 0.061 |
STABILITY BY MONTH (table refit each month on all earlier entries, X re-chosen by the same rule): flagged cells, actual flag rate in the month, cells that changed status vs the month before, right share in the month
| month | entries | flagged cells | flags per 100 | cells that flipped | right |
|---|---|---|---|---|---|
| 2025-10 | 100 | KO-NPA04 L | 15.0 | 0 | 0.333 |
| 2025-12 | 90 | KO-NPA04 L | 16.7 | 0 | 0.133 |
| 2026-01 | 100 | KO-NPA04 L | 22.0 | 0 | 0.364 |
| 2026-02 | 89 | KO-NPA04 L | 16.9 | 0 | 0.400 |
| 2026-03 | 100 | - | 0.0 | 1 | - |
| 2026-04 | 87 | - | 0.0 | 0 | - |
| 2026-05 | 94 | KO-NPA04 L | 9.6 | 1 | 0.444 |
| 2026-06 | 103 | KO-NPA04 L | 11.7 | 0 | 0.417 |
| 2026-07 | 102 | KO-NPA04 L | 13.7 | 0 | 0.429 |
| 2026-08 | 83 | KO-NPA04 L | 20.5 | 0 | 0.353 |
| 2026-09 | 104 | KO-NPA04 L | 18.3 | 0 | 0.368 |
| 2026-10 | 106 | KO-NPA04 L | 14.2 | 0 | 0.533 |
| 2026-11 | 52 | KO-NPA04 L | 9.6 | 0 | 0.600 |
| 2026-12 | 15 | KO-NPA04 L | 0.0 | 0 | - |
Over the last 14 months 2 cell status changes in total (0.14 per month).
PARITY (file in the folder): NYPM/parity_40.csv (40 real entries: 20 in flagged cells, 20 in unflagged; raw trade-log fields: entry time, book, side, entry / exit price, exit word, lots).

