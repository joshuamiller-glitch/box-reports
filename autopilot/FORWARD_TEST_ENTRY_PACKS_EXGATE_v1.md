# FORWARD_TEST_ENTRY_PACKS_EXGATE_v1 (EX-GATE; the SHIPPED Asia and NY AM entry packs scored on entries they never saw, no refit; research only)
## Plain result
- ASIA (shipped bundle_entry_AS_v1r, frozen dial lines): HOLDS in part. 372 new entries (2026-10-30 to 2026-12-09), 154 full stops (0.414). At the 3-minute rule's count (73 flags) the model's flagged are full stops 0.699 against the rule's 0.493, catching 0.331 against 0.234 of all full stops, with target trades flagged 15 of 95 against 14 of 95 (equal). At its own dial lines it flags 14.2 / 12.6 per 100 (53 / 47 entries), right 0.792 / 0.809 (n = 53 / 47). BUT 78-87% of its flags are KO-FIB, whose own full-stop rate in this window is 47 of 63 = 0.746: the model's 0.79 right share is only slightly above its book's base, so the gain over 'KO-FIB is mostly stopped' is small. Outside KO-FIB the dials flag 7 entries (AS-FADE 6, AS-PNF 1) of 309.
- NY AM (shipped bundle_entry_NYAM_v1r, non-fade books): does NOT hold on this window, with a tiny sample. 81 entries (2026-11-05 to 2026-12-08), 21 full stops (0.259). At the rule's count (23 flags) the model is WORSE than the rule on (a) 0.304 against 0.348 and on (b) 0.333 against 0.381, equal on (c) 13 of 55. At its dial lines it flags 6 / 5 / 4 entries (LOW / MEDIUM / HIGH), full stops 3 of 6, 3 of 5, 2 of 4 (0.50-0.60), 0 target trades flagged, all NY-OFI (NY-OFI had only 7 entries in the window). 4-6 flags cannot establish or refute a 0.6-0.7 right share.
## What was built, and what is different from the training tables (state this before trusting the numbers)
- Entries: the engine's bare-replay trades (TL3_V157BARE) after the tables' last entry (Asia 2026-10-30 04:22Z, NY AM 2026-10-30 14:02Z) through 2026-12-09; only entries with a 3-minute trail reading (Asia 372, NY AM non-fade 81; NY AM has no entry between 10-31 and 11-04 in these runs). Labels from the trade exit (full stop = exit 'Stop'; target = exit 'Target'); stop and target sizes per book as in the table. The builder is entry_table.py unchanged except the data source (tested: on 2026-10 entries it reproduced every per-second, level and bar input of the shipped table exactly).
- Data after 2026-11-05: the 1-second NQ tables and the tape end 2026-11-05, ES / RTY end 2026-10-30. For 2026-11-05 16:05Z to 2026-12-09 the per-second table, the book sums and the print tape were REBUILT from the replica day files by EX-LON (validated against the real tables on 2026-11-02..05: trade volume 0.98-0.996 exact, buy / sell 0.99-0.998, mid 0.98-0.99, book sums 0.98-0.99; rowlag / stateage approximate). Input-level check on the 13 Asia entries of 2026-11-02..05 built both ways: 60 inputs, median share equal 1.000; the 15-minute trail distance differs (median 0.023 stop distances), 5-minute 0.002; the pack's odds correlate 0.9988 (mean absolute difference 0.0033) and the first dial's flag agrees on 13 of 13 (the NY AM check has only 2 entries: nothing to read).
- NaN inputs (flagged honestly): ES / RTY z-scores NaN for all new entries (99.7% Asia, 100% NY AM; the NaN-cost test earlier found them small); range ratios NaN for 99.7% of Asia and 98.8% of NY AM entries (no forecast feed after 2026-11-05; in training they were NaN 44%); sweep counts are 0 after 11-05 (the replica has no sweep counters), not NaN; S6-S9 built 'as trained' (side if any buyer print, else 0); levels feed rebuilt from the replica (pdh etc. valid). The range-ratio NaN share is far above training and moved the dial flag rate: with the stale 11-05 range rows left in, Asia dial 1 flagged 7.3 per 100; with the rows older than 2 h set to NaN it flags 14.2 per 100. The relay's live value for these inputs decides which holds; I report the NaN version.
## Tables (a = full-stop share of flagged; b = share of all full stops caught; c = target trades flagged; n = entries)
### ASIA (shipped bundle_entry_AS_v1r, all seven books): entries from 2026-10-30 to 2026-12-09
**all new entries: 372 entries (full stops 154 = 0.414, target trades 95)**
| row | flags | per 100 | (a) full-stop share of flagged | (b) share of all full stops caught | (c) target trades flagged | KO-FIB share of flagged |
| 3-minute rule | 73 | 19.6 | 0.493 | 0.234 | 0.147 (14 of 95) | 0.16 |
| MODEL at the rule count (73) | 73 | 19.6 | 0.699 | 0.331 | 0.158 (15 of 95) | 0.78 |
| MODEL at DIAL1 line 0.600 | 53 | 14.2 | 0.792 | 0.273 | 0.095 (9 of 95) | 0.87 |
| MODEL at DIAL2 line 0.686 | 47 | 12.6 | 0.809 | 0.247 | 0.074 (7 of 95) | 0.85 |

**2026-11-06 onward (replica-built tape and book inputs): 358 entries (full stops 147 = 0.411, target trades 91)**
| row | flags | per 100 | (a) full-stop share of flagged | (b) share of all full stops caught | (c) target trades flagged | KO-FIB share of flagged |
| 3-minute rule | 65 | 18.2 | 0.492 | 0.218 | 0.121 (11 of 91) | 0.17 |
| MODEL at the rule count (65) | 65 | 18.2 | 0.723 | 0.320 | 0.143 (13 of 91) | 0.89 |
| MODEL at DIAL1 line 0.600 | 45 | 12.6 | 0.844 | 0.259 | 0.077 (7 of 91) | 1.00 |
| MODEL at DIAL2 line 0.686 | 39 | 10.9 | 0.872 | 0.231 | 0.055 (5 of 91) | 1.00 |

**2026-12 only: 91 entries (full stops 35 = 0.385, target trades 22)**
| row | flags | per 100 | (a) full-stop share of flagged | (b) share of all full stops caught | (c) target trades flagged | KO-FIB share of flagged |
| 3-minute rule | 9 | 9.9 | 0.333 | 0.086 | 0.045 (1 of 22) | 0.11 |
| MODEL at the rule count (9) | 9 | 9.9 | 0.778 | 0.200 | 0.091 (2 of 22) | 1.00 |
| MODEL at DIAL1 line 0.600 | 7 | 7.7 | 0.857 | 0.171 | 0.045 (1 of 22) | 1.00 |
| MODEL at DIAL2 line 0.686 | 6 | 6.6 | 1.000 | 0.171 | 0.000 (0 of 22) | 1.00 |


### NY AM non-fade books (shipped bundle_entry_NYAM_v1r): entries from 2026-11-05 to 2026-12-08
**all new entries: 81 entries (full stops 21 = 0.259, target trades 55)**
| row | flags | per 100 | (a) full-stop share of flagged | (b) share of all full stops caught | (c) target trades flagged | NY-OFI share of flagged |
| 3-minute rule | 23 | 28.4 | 0.348 | 0.381 | 0.236 (13 of 55) | 0.22 |
| MODEL at the rule count (23) | 23 | 28.4 | 0.304 | 0.333 | 0.236 (13 of 55) | 0.30 |
| MODEL at LOW line 0.458 | 6 | 7.4 | 0.500 | 0.143 | 0.000 (0 of 55) | 1.00 |
| MODEL at MEDIUM line 0.533 | 5 | 6.2 | 0.600 | 0.143 | 0.000 (0 of 55) | 1.00 |
| MODEL at HIGH line 0.630 | 4 | 4.9 | 0.500 | 0.095 | 0.000 (0 of 55) | 1.00 |

**2026-11-06 onward (replica-built tape and book inputs): 80 entries (full stops 21 = 0.263, target trades 55)**
| row | flags | per 100 | (a) full-stop share of flagged | (b) share of all full stops caught | (c) target trades flagged | NY-OFI share of flagged |
| 3-minute rule | 22 | 27.5 | 0.364 | 0.381 | 0.236 (13 of 55) | 0.18 |
| MODEL at the rule count (22) | 22 | 27.5 | 0.318 | 0.333 | 0.236 (13 of 55) | 0.27 |
| MODEL at LOW line 0.458 | 5 | 6.2 | 0.600 | 0.143 | 0.000 (0 of 55) | 1.00 |
| MODEL at MEDIUM line 0.533 | 5 | 6.2 | 0.600 | 0.143 | 0.000 (0 of 55) | 1.00 |
| MODEL at HIGH line 0.630 | 4 | 5.0 | 0.500 | 0.095 | 0.000 (0 of 55) | 1.00 |

**2026-12 only: 18 entries (full stops 6 = 0.333, target trades 12)**
| row | flags | per 100 | (a) full-stop share of flagged | (b) share of all full stops caught | (c) target trades flagged | NY-OFI share of flagged |
| 3-minute rule | 4 | 22.2 | 0.500 | 0.333 | 0.167 (2 of 12) | 0.00 |
| MODEL at the rule count (4) | 4 | 22.2 | 0.500 | 0.333 | 0.167 (2 of 12) | 0.00 |
| MODEL at LOW line 0.458 | 0 | 0.0 | - | 0.000 | 0.000 (0 of 12) |  |
| MODEL at MEDIUM line 0.533 | 0 | 0.0 | - | 0.000 | 0.000 (0 of 12) |  |
| MODEL at HIGH line 0.630 | 0 | 0.0 | - | 0.000 | 0.000 (0 of 12) |  |


## Limits
Five weeks: Asia 372 entries (154 full stops), NY AM 81 (21): a few dozen flagged entries per cell. The pack is the shipped FINAL fit on entries to 2026-10-30, so this is the first genuinely unseen period; the replica-built inputs are close to but not identical to the live-feed inputs; range ratios, ES / RTY and sweeps are NaN or zero here. Money is not measured. Per-entry scored rows: FORWARD_TEST_SCORED_ASIA_EXGATE_v1.csv and FORWARD_TEST_SCORED_NYAM_EXGATE_v1.csv (entry time, book, side, label, rule flag, odds).
