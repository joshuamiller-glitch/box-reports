# INVENTORY_ADDENDUM_HISTORY_EXGATE_v1 (22:14Z): answers to the 2220Z questions (history of the cross-market feeds; what NQ tape / book data join per decision row)
## (1) HISTORY CHECK: 1-minute bars have YEARS of history (verified today by reading the files)
The bars the Asia / London F1..F6 inputs use are in /mnt/l2/l2vast/_xm_ext_1210/<INSTR>_1m.parquet (box 1; columns ts_event, open, high, low, close, volume, instrument_id; front-month continuous; one file per instrument, 55-78 MB; I copied them to serverC /tmp for the check, not kept). Per instrument (first day, last day, bars, weekdays without any bar):
| instrument | first | last | 1-min bars | weekdays with no bar |
|---|---|---|---|---|
| ES | 2013-01-02 | 2026-12-10 | 4.87 M | 24 (holidays) |
| NQ | 2013-01-02 | 2026-12-10 | 4.78 M | 24 |
| YM | 2013-01-02 | 2026-12-10 | 4.76 M | 18 |
| 6J | 2013-01-02 | 2026-12-10 | 4.76 M | 24 |
| 6E | 2013-01-02 | 2026-12-10 | 4.78 M | 24 |
| ZN | 2013-01-02 | 2026-12-10 | 4.50 M | 19 |
| ZB | 2013-01-02 | 2026-12-10 | 4.18 M | 19 |
| CL | 2013-01-01 | 2026-12-10 | 4.84 M | 23 |
| GC | 2013-01-01 | 2026-12-10 | 4.84 M | 24 |
| NKD | 2013-01-02 | 2026-12-10 | 3.32 M | 24 (thinner overnight) |
| RTY | 2017-07-09 | 2026-12-10 | 3.12 M | 10 |
So YM, 6J, ZN, ZB, CL, GC, 6E (and ES, NQ, NKD) have 13.9 years of 1-minute bars to 2026-12-10, RTY 9.4 years; about 310 trading days a year, 2026 has 294 days (to 12-10). That covers the whole span of the V2 labels (2024-07 .. 2026-12) and 11 years before it; the older xmkt_YYYY-MM tables in _dynexit/feeds (47 files, 2023-01 .. 2026-11-13, 68 columns: <INSTR>_c and returns r1 / r5 / r15 / r60 for NQ, ES, RTY, YM, ZN, ZB, 6E, 6J, 6B, 6C, GC, CL; engine-ready with the +60 s bar lag) are the form the retrain used until now; the 1-min source above runs 4 weeks longer (to 12-10).
Finer than 1 minute: 1-second OHLCV only 2026-10-12 .. 12-10 for ES, RTY, YM, 6E, 6J, CL, GC, ZN (raw/ext_1s_1210x; trade-based, sparse); instr_1s (1-s OHLCV npy: CL, ES, GC, NQ, RTY, ZN) 2023-02 .. 2026-10-12 (ES, RTY to 10-16); per-second QUOTE mids (mbp-10) for ES and RTY 2023-08 .. 2026-10-30 (W-DYNX8: quote age <= 2 s in 99% of Asia seconds ES, 93% RTY); nothing sub-minute for YM, 6J, ZN, ZB (except the 1-s bars above for 2026-10-12 .. 12-10), no CL depth, no YM / ZB / 6E / 6J sub-minute history. Lag: 1-min bars are usable at bar end + 5 s (+60 s if stamped by bar start).
## (2) NQ-OWN TAPE / BOOK per decision row: what exists, what I can build, when
Join key: the bare trades' fill (entry_ns, side) and each decision row's t_wall = epoch second - entry second, the same keys as the V2 label files; all instruments below are NQ.
- NQ trade tape (every print: time, price, size, aggressor side, pre-trade BBO): box 1 tables/NQ/tape + ds3_tape_dedup/NQ_dropin, 2023-02 .. 2026-11-05 (about 5.8 M prints a month). NQ ticks with price only (no size) are in the serverC store3 days_root npz 2024-01-02 .. 2026-12-09.
- NQ 1-s book / flow table (levels 1-10 sizes, add / cancel / trade flow, big prints, sweeps, imbalance, iceberg refill, trade hi / lo / first / last; also 100 ms and 1 min versions): tables/NQ/{1s,100ms,1min,sweeps,vpin,events_L13}, 2023-02 .. 2026-10 (plus ext 2026-10-12 .. 10-30, 11-01 .. 11-05); pre-built 1-s flow arrays ds3_flow1s/*.npy (pulled / ice / delta / big / refill / sweeps) 2023-04 .. 2026-10-30; MBO per-second walls l3sec 2023-04-02 .. 2026-11-13. After 2026-11-05 only raw mbp-10 (11-12 .. 12-02 chunks, 12-08 .. 09) and MBO to 11-13 exist.
What I can build per decision row (causal, per second, scale-free):
| question | source | cost | when (after the question labels, cores 96-127) |
|---|---|---|---|
| CUMULATIVE DELTA since the fill and since the session open (aggressor-signed size, and the same normalised by the session's own typical 30-minute volume) | the 1-s flow table delta column / ds3_flow1s delta array, cumulated from the session open (18:00 ET) and from entry_ns | cheap, vectorised | about 45 minutes for the four sessions, months to 2026-10-30 (to 11-05 where the 1-s table exists) |
| TRADE-SIZE MIX (share of volume in prints >= 5 and >= 20 contracts over the last 30 / 120 s, mean print size, big-print count) | tape (size, aggressor) aggregated per second then rolled | moderate: one pass over about 5.8 M prints x 46 months, then a rolling join | about 1.5-2 hours, months to 2026-11-05 |
| TIME BETWEEN PRINTS (median and last gap over the last 30 s, prints per second) | tape, per second counts | moderate, same pass as the size mix | with the size mix (same pass) |
| BOOK RESILIENCE AFTER A SWEEP (levels consumed in a sweep, then size at the touch / level 1-3 relative to its pre-sweep value after 5 / 10 / 30 s; time to refill half) | tables/NQ/sweeps (sweep events) + the 1-s book (levels 1-10 sizes) | heavier: needs the sweep list joined to the 1-s book around each sweep | about 2-3 hours, months to 2026-10 (to 11-05 for the sweeps table) |
What cannot be built before 2026-11-05 + a raw rebuild: any of the above for 2026-11-06 .. 12-10 (the rows exist in the V2 labels; the tables do not); a raw rebuild from mbp-10 chunks is hours of cores (the per-second builder exists) and 12-03 .. 12-07 is missing entirely. Everything above is joined on the bare trades' own fills (the bare replay places every entry at a real second of the tape, so the join is exact, not an approximation). The decision grid caveat stands: the labels sit at engine decision rows (about 2.1 s), the tape inputs are per second, so each decision row takes the value of its own wall second (carry forward within a gap).
