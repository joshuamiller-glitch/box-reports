# Tables extended to 2026-12-09 (EX-LON v2, replaces v1)

**New end date: 2026-12-09** for the NQ per-second tables, print tape and book (replica-built; NY PM labels end 2026-12-08). The 2026-12-09 NQ day is partial (39,600 s, 79,660 prints, ends about 09:20Z). Inputs that stay NaN or approximate after the old end dates are listed under "NaN / approximate" below.

## Validation on 2026-11-02..05 (replica build against the real tables, exact-match share)
Per-second columns, bin-end label (ts = ceil of the print time), source `_hist_replica` for 11-02..13: trd_vol 0.994-0.996, buy_vol 0.997-0.998, sell_vol 0.997-0.998, n_prints 0.994-0.996; bid_px, ask_px 0.986-0.994, mid 0.978-0.990; B1 0.988-0.992, B3/B5/B10 0.978-0.989, A side the same. Levels columns (ts, bid_px, ask_px, last, hi, lo, vol) against `_dynexit/tab10`: bid_px / ask_px 0.998-0.9995, last 0.998-0.999, hi / lo 0.999-0.9996, vol 0.994-0.996. 5-minute windows: volumes median and p95 relative error 0.0; book sums B1 0.2-0.3 % median (p95 1.2-1.8 %), B5 0.04-0.1 %, B10 0.02-0.04 %. Detail: `/mnt/l2/l2vast/_work_exlon/VAL_FWD_ARRAYS_1102_1105.json`, `VAL_REPLICA_1s.json`, `VAL_REPLICA_TAB10.json`.
The 18 days from 11-16 to 12-09 come from the fixed store `_fwd1207/store3/days_fixed(2)`; on the four days where I could compare it with the real tables it matched less well than `_hist_replica` (trade volume 0.979-0.986 exact, 5-minute volume median relative error 0.1-0.2 %, p95 0.5-1 %). Expect that quality after 11-13. EX-GATE's check: 13 of 13 first dial flags reproduced.

## Exact paths, with the end date of the trade / label rows and the state of the INPUT columns
"Rows end" = last label / trade row. "INPUTS" = what the table's input columns are for 2026-11-05..12-09. Read "tables to today" as: labels and bare trades run to 12-09, but INPUT columns are real only to 2026-11-05 unless the row says otherwise.

| table | path | rows end | INPUT columns |
|---|---|---|---|
| NQ per-second table (28 days, dense, bin-end) | `/mnt/l2/l2vast/_work_exlon/fwd_arrays_1105_1209/sec1/NQ_sec1_<YYYYMMDD>.parquet` (serverC) | 12-09 | real tables to 11-05; replica-built 11-05..12-09 (validated 0.978-0.998 exact on 11-02..05; 18 days after 11-13 from the fixed store, slightly weaker); rowlag / stateage approximate; sweep counters 0 / absent |
| levels feed (7 columns, tab10 layout) | `.../fwd_arrays_1105_1209/levels/NQ_levels_<day>.parquet` | 12-09 | replica-built (validated 0.994-0.9996); hi / lo NaN in seconds with no trade |
| print tape (ts, px_t, sz, side 66 / 65, instr) | `.../fwd_arrays_1105_1209/tape/NQ_tape_<day>.parquet` | 12-09 | replica-built; seq, dtr_us, flags, pre_* absent |
| label tables, all four sessions | `/mnt/l2/l2vast/_exgate_v157/V2_FAMILY_LABELS_{ASIA,LONDON,NYAM,NYPM}_v1.parquet` | 12-09 / 12-09 / 12-09 / 12-08 | labels only (no inputs) |
| right helpers | `/mnt/l2/l2vast/_exgate_v157/EXGATE_V1_RIGHT_HELPERS_AND_WINDOWS_{ASIA,LONDON,NYAM,NYPM}_v1.parquet` | 12-09 / 12-09 / 12-09 / 12-08 | helper columns (price-path based) only |
| V2B entry tables | `/mnt/l2/l2vast/_exgate_v157/EXGATE_V2B_ENTRY_TABLE_{ASIA,LONDON,NYAM,NYPM}_v1.parquet` | 12-09 / 12-09 / 12-09 / 12-08 | entry INPUT columns real to ~11-05; after that NaN where the real feeds end: ES / RTY per-second inputs after 10-30, range ratio after 11-12, sweep counters 0 (EX-GATE's forward entry table is the one rebuilt on the replica) |
| bare engine trades | `/mnt/l2/l2vast/_th_sz/ijk/exact/runs_rf/TL3_V157K_{AS,NY}_K1_N/{202611,202612}/trades.parquet` (EX-GATE's path) | 12-09 | trades only |
| per-second trade inputs, Asia / London (mine) | `/mnt/l2/l2vast/_exlon_kofade/ff/secin/{AS,LO}_<day>.parquet`, `secin_meta_{AS,LO}.parquet` | 12-09 (AS 465, LO 60 trades since 11-05) | 35 inputs populated through 12-09; the cross-market inputs F1-F6 read the 1-minute xm files (share NaN in Nov-Dec is 0-0.27, F5_j65 the highest), flow300 and uw_s present. I did not rebuild these from the replica and did not independently check how the NQ per-second inputs after 11-05 were produced |
| per-second trade inputs, Asia / London v2 label rows | `.../ff/secin/{AW,LW}_<day>.parquet`, `secin_meta_{AW,LW}.parquet` | 12-09 (AW 440, LW 52 since 11-05) | as above |
| entry model tables (the old build) | `/mnt/l2/l2vast/_exgate_v157/ENTRY_MODEL_TABLE_{ASIA,LONDON,NYAM,NYPM}_v{2,3}.parquet` | 10-30 (NY PM 11-03) | NOT extended; EX-GATE's forward entry table replaces it |
NY AM and NY PM per-second trade tables (secin-type) are not mine: EX-NYPM holds them.
I did not rebuild the label, helper or V2B tables: I read their end dates and they already run to 2026-12-09 (NY PM 12-08), including the Nov-Dec weeks.

## NaN / approximate after the old ends
- ES and RTY per-second tables (`tables/ES/1s`, `tables/RTY/1s`) end 2026-10-30; the per-second ES/RTY inputs (xm_ lp_es / lp_rty, C1, C2) are NaN for 10-31..12-09 unless built from the 1-minute xm files (`_nightly_daily/<run>/xm_1m/ES_1m.parquet`, which run later): not built by me.
- NQ tape and 1s tables end 2026-11-05 (the real tables); everything after it is replica-built.
- Range feed forecast ratios (rg_ratioU / rg_ratioB): the forecast file `_dynexit/uw_range_forecast.parquet` ends 2026-11-12, so the ratios are NaN after 11-12 (EX-GATE: the Asia dial rate is 14.2 per 100 with or without them to 11-12).
- rowlag and stateage in my per-second tables are approximate (replica events, not raw records); flagged by `approx_rowlag_stateage = 1`. Book sums are close, not exact (event-compressed snapshots). The tape lacks seq, dtr_us, flags and pre_* columns.

Open on this page: NQ per-second tables for NY AM and NY PM are the same NQ tables (one per day); the per-second ES/RTY gap and the range forecast gap above are the only holes I know of.
