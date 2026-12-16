# ENTRY_STATE_TABLE_REBUILD_EXNYPM_v1: independent rebuild of EX-GATE's state-table pack (EX-NYPM, 16 Dec 2026; research only)

Own code (/mnt/l2/l2vast/_exnypm_box1/state_pack_rebuild.py). Source: the bare-replay trade outcomes V2_TRADE_OUTCOMES_{ASIA,NYAM,NYPM}_v1 (every entry with its exit class: full stop = exit class 1 "Stop") and the v3 entry tables for the rows that carry a 3-minute trail reading (the pack counts only those); ALL = to the manifest all_end (2026-12-09 / 12-08), FROZEN = to frozen_end (2026-10-30 / 11-03). Rule re-derived from the pack text: cell = (book, side), N >= 30, X = the loosest line that flags 5-15 per 100 of all entries, written as the midpoint between the lowest flagged cell and the next one. Compared with his lookup_ALL / lookup_FROZEN, X in manifest.json, and the 40-entry parity_40.csv of each session.

## Cell tables

| session | version | cells | entries (his / mine) | cells with equal n | cells with equal share (1e-9) | max share difference | X his | X mine by the rule | flagged cells equal | flagged cells (his) |
|---|---|---|---|---|---|---|---|---|---|---|
| ASIA | ALL | 14 | 6063 / 6128 | 1 | 1 | 0.0058 | 0.56 | 0.5611 (8.86% flags) | False | KO-FIB L |
| ASIA | FROZEN | 14 | 5691 / 5690 | 13 | 13 | 0.0009 | 0.548 | 0.5477 (8.93% flags) | True | KO-FIB L |
| NYAM | ALL | 15 | 4389 / 4387 | 13 | 13 | 0.0004 | 0.477 | 0.477 (12.86% flags) | True | NY-OFI S, NY-OFI L |
| NYAM | FROZEN | 15 | 4246 / 4245 | 14 | 14 | 0.0019 | 0.473 | 0.4734 (13.12% flags) | True | NY-OFI S, NY-OFI L |
| NYPM | ALL | 8 | 2679 / 2677 | 6 | 6 | 0.0013 | 0.353 | 0.3537 (14.64% flags) | True | KO-NPA04 L |
| NYPM | FROZEN | 8 | 2614 / 2613 | 7 | 8 | 0.0000 | 0.348 | 0.3484 (14.85% flags) | True | KO-NPA04 L |

## parity_40.csv (40 real entries per session)

| session | entries | found in the raw outcomes (book + entry second) | full_stop_label equal | cell n (ALL) within 1 | flag (ALL) equal | flagged in the file |
|---|---|---|---|---|---|---|
| ASIA | 40 | 40 | 40 | 6 | 38 | 20 |
| NYAM | 40 | 40 | 40 | 40 | 40 | 20 |
| NYPM | 40 | 39 | 39 | 40 | 40 | 20 |

## Match / differences
- MATCH: NY AM and NY PM cell tables (ALL and FROZEN): all cells equal to within one entry; the shares equal to 1e-9 on 13 of 15 (NY AM ALL) / 6 of 8 (NY PM ALL) cells, the others differ by 0.0001-0.0019 (one entry); X re-derived by the rule = his X to 0.001 (NY AM 0.4770 / 0.4734 vs 0.477 / 0.473; NY PM 0.3537 / 0.3484 vs 0.353 / 0.348; Asia FROZEN 0.5477 vs 0.548) and the same flagged cells at the same rates (NY AM NY-OFI LONG + SHORT 12.9 / 13.1 per 100, NY PM KO-NPA04 LONG 14.6 / 14.9, Asia KO-FIB LONG 8.9). parity_40: NY AM 40 of 40 entries found in the raw outcomes, full-stop labels 40 of 40, flags 40 of 40; NY PM the same except ONE entry (2026-11-13 20:51:02 KO-NPA04 LONG) that I cannot find in the V2 outcomes (book + entry second, +-2 s): flag of the other 39 equal, 40 of 40 flags equal by cell.
- DIFFERENCE (Asia ALL): my cell counts differ by 1-14 entries per cell (entries 6,128 vs his 6,063): the 65 extra are added entries (from 2026-11-05) in the raw outcomes that the pack leaves out (it counts only the 372 added entries that carry a 3-minute trail reading; my rebuild takes every non-roll-day outcome). With them KO-FIB SHORT is 0.5605 and passes X = 0.560: the hair's-breadth flip the pack text warns about is real: under my count BOTH KO-FIB cells flag (17.6 per 100) or the X must be re-picked to 0.561; in parity_40 two KO-FIB SHORT entries (2026-06-04, 2026-06-19) are expected 0 and my count gives 1; flags equal 38 of 40, cell n within 1 only 6 of 40 for that reason. FROZEN Asia equal (13 of 14 cells exactly, one cell one entry off: KO-FIB LONG 508 vs 509).
- Recommendation: Asia's X should be written with a margin (0.5605-0.561 for the ALL version, or state the rule to include trail-reading entries only: the live strategy cannot know whether an entry has a trail reading at the time of the next monthly refresh, so the simpler "every non-roll-day entry" count is the one to freeze); NY AM / NY PM as posted.

Caveat: same raw family as the pack (V2 outcomes and the v3 tables from EX-GATE's builder), independent code; the trade-log fields of parity_40 (entry price, exit price, lots) were not re-derived (the raw outcomes carry exit class and R, not prices).
