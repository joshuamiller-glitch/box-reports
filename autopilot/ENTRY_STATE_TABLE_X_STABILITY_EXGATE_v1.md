# ENTRY_STATE_TABLE_X_STABILITY_EXGATE_v1 (EX-GATE; addendum to ENTRY_STATE_TABLE_PACK_EXGATE_v1: is the chosen line X, and the set of flagged cells, stable? research only)
Method: the pack's rule with the 'loosest line at most R flags per 100 of all entries (and at least 3)' for R = 5, 10 and 15, from all lab entries; 300 bootstrap resamples of the lab entries (R = 15) for how often each cell is flagged; three temporal cuts (2025-12-16, 2026-02-19, 2026-04-15: train before, X chosen on the train part, test after). Right = full-stop share of flagged. The lab ends 2026-10-30 (Asia, NY AM) / 2026-11-03 (NY PM); never-seen = the entries added after (ENTRY_TABLES_EXTENDED_EXGATE_v1.md).
## Reading
- NY AM: STABLE. NY-OFI SHORT alone at R = 5 and 10 (4.6 per 100); NY-OFI SHORT + LONG at R = 15 (13.1); bootstrap: NY-OFI SHORT flagged in 100% of resamples, NY-OFI LONG 94%, any other cell 3%. Temporal cuts: the same cells (SHORT only at the earliest cut), right 0.63-0.71.
- ASIA: the CELL is KO-FIB, but the SIDE is a coin flip. No cell holds 5 per 100 (R = 5 gives no flag); R = 10 and 15 give KO-FIB LONG only (8.9 per 100), and in the bootstrap KO-FIB LONG is flagged in 66% of resamples and KO-FIB SHORT in 34% (their full-stop shares are 0.561 and 0.558). Choosing 'KO-FIB, both sides' would flag 17.6 per 100, above the range. The test right share is 0.65-0.68 at the three cuts. So for Asia the pack is really 'the KO-FIB book' with a half-sized flag rate, and the relay should know that the LONG-only choice is arbitrary.
- NY PM: NOT STABLE. No cell reaches the range at R = 5 or 10; at R = 15 KO-NPA04 LONG (14.8 per 100) is the only cell, the rule acts in only 165 of 300 resamples and flags KO-NPA04 LONG in 47% of them; at the 2026-04-15 cut no cell qualifies. Right share 0.40-0.43 (base 0.264-0.446 in the windows). The NY PM table should not be built.
- Never-seen with each R: Asia 29 flags right 0.690; NY AM 3 flags right 0.333 (R = 5 / 10, SHORT only) or 7 flags 0.571 (R = 15); NY PM 5 flags 0.600: all tiny.
## Tables
## ASIA
Flagged cell set chosen with the loosest line at most R flags per 100 (lower bound 3 per 100), from ALL lab entries, and what the frozen table did on the lab temporal test and on the never-seen window:
| R | X | flagged cells | flags per 100 (lab) | lab test: flags, right | never-seen: flags, right |
|---|---|---|---|---|---|
| 5 | none | - | - | - | - |
| 10 | 0.548 | KO-FIB L | 8.9 | 164, 0.659 | 29, 0.690 |
| 15 | 0.548 | KO-FIB L | 8.9 | 164, 0.659 | 29, 0.690 |
Bootstrap (300 resamples of the lab entries, R = 15): the rule acts in 300; share of resamples in which each cell is flagged: KO-FIB L 0.66; KO-FIB S 0.34.
Three temporal cuts (train before the cut, X by the R = 15 rule on train, test after): flagged cells and test result
| cut | flagged cells (train) | test flags | test right | test entries |
|---|---|---|---|---|
| 2025-12-16 | KO-FIB L | 231 | 0.645 | 2876 |
| 2026-02-19 | KO-FIB L | 194 | 0.665 | 2460 |
| 2026-04-15 | KO-FIB L | 155 | 0.677 | 1995 |

## NYAM
Flagged cell set chosen with the loosest line at most R flags per 100 (lower bound 3 per 100), from ALL lab entries, and what the frozen table did on the lab temporal test and on the never-seen window:
| R | X | flagged cells | flags per 100 (lab) | lab test: flags, right | never-seen: flags, right |
|---|---|---|---|---|---|
| 5 | 0.569 | NY-OFI S | 4.6 | 68, 0.676 | 3, 0.333 |
| 10 | 0.569 | NY-OFI S | 4.6 | 68, 0.676 | 3, 0.333 |
| 15 | 0.473 | NY-OFI S, NY-OFI L | 13.1 | 174, 0.638 | 7, 0.571 |
Bootstrap (300 resamples of the lab entries, R = 15): the rule acts in 300; share of resamples in which each cell is flagged: NY-OFI S 1.00; NY-OFI L 0.94; NY-NODE L 0.03; NY-NODE S 0.03.
Three temporal cuts (train before the cut, X by the R = 15 rule on train, test after): flagged cells and test result
| cut | flagged cells (train) | test flags | test right | test entries |
|---|---|---|---|---|
| 2025-12-16 | NY-OFI S | 83 | 0.711 | 2015 |
| 2026-02-19 | NY-OFI S, NY-OFI L | 174 | 0.638 | 1612 |
| 2026-04-15 | NY-OFI S, NY-OFI L | 136 | 0.632 | 1288 |

## NYPM
Flagged cell set chosen with the loosest line at most R flags per 100 (lower bound 3 per 100), from ALL lab entries, and what the frozen table did on the lab temporal test and on the never-seen window:
| R | X | flagged cells | flags per 100 (lab) | lab test: flags, right | never-seen: flags, right |
|---|---|---|---|---|---|
| 5 | none | - | - | - | - |
| 10 | none | - | - | - | - |
| 15 | 0.348 | KO-NPA04 L | 14.8 | 157, 0.401 | 5, 0.600 |
Bootstrap (300 resamples of the lab entries, R = 15): the rule acts in 165; share of resamples in which each cell is flagged: KO-NPA04 L 0.47; KO-NPA04 S 0.05; NP-DELTA S 0.03.
Three temporal cuts (train before the cut, X by the R = 15 rule on train, test after): flagged cells and test result
| cut | flagged cells (train) | test flags | test right | test entries |
|---|---|---|---|---|
| 2025-12-16 | KO-NPA04 L | 157 | 0.401 | 1011 |
| 2026-02-19 | KO-NPA04 L | 120 | 0.425 | 812 |
| 2026-04-15 | none | - | - | 644 |
