# DEFECT in the relay export: NQ_1min_2026.csv.gz has a 139-hour hole (16 Dec ~20:15Z; lead; research only)
Found by EX-GATE while checking daily volume for the bar types.
- File: relay_export/NQ_1min_2026.csv.gz (4,479,872 bytes, 331,809 rows, exported 16:5xZ and copied by Josh).
- Hole: NO bars from 2026-10-30 21:00 to 2026-11-05 16:01 UTC (139 hours = the Sunday 11-01 23:00 open through Wednesday 11-05 16:00, about 3.7 trading days, roughly 5,000 minutes). Every other gap in 2023-2026 is a weekend, holiday, the 2025-01-09 closure or the 2025-11-28 outage.
- Cause: the lab's nightly bar file nq1m.npz, exported unchanged; the export page did not mention it.
- Unaffected: NQ_orderflow_1min_* (built from the L2 tables and raw feed). NOT yet checked: ES / RTY / YM / ZN / ZB / 6J / 6E / CL / GC 1-min files (EX-GATE checking now).
- Affected: any read, trend test or trade-list lookup on the relay side that uses the NQ 1-min bars for 2026-11-02 .. 2026-11-05 (Asia gate runs and NY AM gate runs of the lab use the lab read tables, which carried the last state stale across the hole until 11-05 16:00: those four days are WRONG in the gate runs delivered so far).
- Fix in progress: EX-GATE rebuilds the missing bars from the prints (proved on a covered day), writes NQ_1min_2026_v2.csv.gz (new name; the old file stays), rebuilds the 13 read tables, tells EX-LON and EX-NYPM to regate 11-02..11-05; the gate-run tables will be reissued (new names) for the affected months.
