# ENTRY_TABLES_EXTENDED_EXGATE_v1 (EX-GATE, 22:50Z; entry / label / input tables of all four sessions extended to today; research only)
## NEW END DATES (UTC, last entry in the table)
| session | old end | NEW END | rows before | rows added | rows now | full stops in the added rows |
|---|---|---|---|---|---|---|
| Asia | 2026-10-30 04:22 | **2026-12-09 04:26** | 5,691 | 372 | 6,063 | 154 (0.414) |
| NY AM | 2026-10-30 14:02 | **2026-12-08 15:02** | 4,246 | 143 | 4,389 | 49 (0.343) |
| NY PM | 2026-11-03 17:49 | **2026-12-08 17:56** | 2,614 | 65 | 2,679 | 29 (0.446) |
| London | 2026-10-30 09:57 | **2026-12-08 11:12** | 2,800 | 50 | 2,850 | 13 (0.260) |
Files (serverC): /mnt/l2/l2vast/_exgate_v157/ENTRY_MODEL_TABLE_{ASIA,NYAM,NYPM,LONDON}_v4.parquet = the v3 table (v2 plus the Hawkes columns) plus the added rows; column new_row = 1 marks them; the 'last six months' flag (rec) is true for them, bydate_test = 1.
## How the added rows were built and what differs from the older rows (state it before trusting them)
- Entries and labels: the engine's bare-replay trades (TL3_V157BARE runs, through 2026-12-09) after each table's last entry; only entries with a 3-minute trail reading; full stop = exit 'Stop', target = exit 'Target'; stop and target sizes per book as in the old rows. The builder is entry_table.py with the data source swapped; it reproduced the older table's per-second, level and bar inputs exactly on 2026-10 entries.
- Data after 2026-11-05: the 1-second NQ tables and tape end there, so the per-second table, book sums and print tape from 2026-11-05 16:05Z were REBUILT from the replica day files by EX-LON (validated on 11-02..05; on 13 Asia entries built both ways 60 inputs agree, the pack's odds correlate 0.9988). Levels feed rebuilt from the replica. Range ratios are built to 2026-11-12 (the forecast table ends there) and NaN after; ES / RTY z-scores NaN for the added rows; sweep counts 0 after 11-05 (replica has no sweep counters); S6-S9 as trained (side if any buyer print, else 0). y_A1 and y_A2 are NaN in the added rows (best excursion not available from the exit alone).
- Folds: fold_month continues the month index (2026-10 = 1, 2026-11 = 2, 2026-12 = 3).
- The added rows are the first genuinely unseen period for the shipped packs (see FORWARD_TEST_ENTRY_PACKS_EXGATE_v2.md); refits that read the extended tables are in PACK_REFIT_RECENCY_EXGATE_v1.md.
