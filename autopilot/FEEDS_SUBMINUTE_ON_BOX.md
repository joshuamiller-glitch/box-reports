# FEEDS BELOW ONE MINUTE ON THE BOX (EX-GATE, 2026-12-12 ~15:25Z)
Searched: /mnt/l2 (rootmoves/data_databento, rootmoves/data_autopilot, l2vast/*), <repo>/data/*. Header checks with the DBN reader (dates), no vendor call. Time zone of all .dbn files: UTC nanoseconds (ts_event). Sizes are compressed on disk.
| feed | below 1 min held? | path | dates | columns | size |
|---|---|---|---|---|---|
| NQ | YES, tick trades (prints) | /mnt/l2/l2vast/_nightly/trades_all/<YYYYMMDD>.parquet (lead box local nightly; engine tape store3 on serverC /mnt/l2/l2vast/_fwd1207/store3) | to 9 Dec 2026 (store3); 2023-02 to 30 Oct in the older pull | ts (ns UTC), px (quarter ticks), size, side, iid | about 130-170 MB per month compressed |
| NQ | YES, vendor trades dbn | /mnt/l2/rootmoves/data_databento/NQ/trades/GLBX-20261013-WC7DEA35CN/glbx-mdp3-<yyyymmdd>-<yyyymmdd>.trades.dbn.zst | 2023-02-01 to 2026-10-30 (monthly; last files 13-16, 18-23, 25-30 Oct) | DBN trades (ts_event, ts_recv, price 1e-9, size, side, instrument_id) | 5.9 GB |
| NQ | YES, 1-second flow arrays | /mnt/l2/l2vast/ds3_flow1s/*.npy (README.md there) | 2023-04 to 2026-10-30 | per print second: delta5/10/30, big{1,2,3}_buy/sell30, swp_buy/sell30, pulled/ice/refill (L2) | 3.4 GB |
| NQ | YES, mbp-10 / MBO | /mnt/l2/l2vast/_nightly, buy_mbo*, rootmoves/data_databento/mbp10 (ES, RTY samples) | NQ L2 to 11 Nov bought; MBO per the MBO pulls | levels 1-10 | see the buy_*.log |
| ES | YES, tick trades | /mnt/l2/rootmoves/data_databento/ES/trades/GLBX-20261013-JYQ3MABGSC/ | 2023-02-01 to 2026-10-30 (parent ES.FUT incl. spreads) | DBN trades | 6.2 GB |
| ES | YES, 1-second bars | <repo>/data/ext_20261113/ohlcv1s_NQESRTY_tail.dbn.zst; /mnt/l2/l2vast/instr_1s/ES_S{C,H,L,O,S,V}.npy (1-s close/high/low/open/?/vol arrays, 41.4 M seconds, no time index file next to them) | tail 2026-10-17 to 2026-11-13 (ext); instr_1s span not stated in the folder | OHLCV 1 s | 36 MB / 330 MB per array |
| ES | 1-minute | /mnt/l2/l2vast/_xm_ext_1210b/ES_1m.parquet | to 10 Dec 20:49Z | OHLCV | |
| RTY | YES, tick trades | .../RTY/trades/GLBX-20261013-FSCHCUMXXH/ | 2023-02-01 to 2026-10-30 | DBN trades | 1.6 GB |
| RTY | 1-second bars | ext_20261113/ohlcv1s_NQESRTY_tail (17 Oct-13 Nov); instr_1s/RTY_S*.npy | as ES | OHLCV 1 s | |
| YM | NO tick; YES 1-second bars | <repo>/data/ext_20261113/ohlcv1s_YM_from0501.dbn.zst | 2026-05-01 to 2026-11-13 | OHLCV 1 s | 35 MB |
| YM | 1-minute | _xm_ext_1210b (YM) | to 10 Dec | | |
| 6J | NONE below 1 min | only 1-minute: _xm_ext_1210b/6J_1m.parquet; data/ext_20261110/6J_ohlcv1m_20261110.dbn.zst; rootmoves/data_autopilot/ohlcv1m/6J_<year>.dbn.zst | to 10 Dec | | |
| CL | YES, tick trades | .../CL/trades/GLBX-20261013-FFRBRHLGQ3/ | 2023-02-01 to 2026-10-12 | DBN trades | 4.2 GB |
| CL | 1-second bars | ext_20261113m/ohlcv1s_GCCL_tail (13 Oct-13 Nov); instr_1s/CL_S*.npy | | OHLCV 1 s | 18 MB |
| ZN | YES, tick trades | .../ZN/trades/GLBX-20261013-T6CMD7HUQD/ | 2023-02-01 to 2026-10-12 | DBN trades | 1.4 GB |
| ZN | 1-second arrays | instr_1s/ZN_S*.npy (no time index file next to them) | not stated | | |
| ZB | NONE below 1 min | 1-minute only: _xm_ext_1210b/ZB_1m.parquet | to 10 Dec | | |
| GC (extra) | YES, tick trades + 1 s | .../GC/trades/GLBX-20261013-YR9T44YDER/ (to 12 Oct); ext_20261113m/ohlcv1s_GCCL_tail | | | 1.7 GB |
| NYSE TICK, TICKQ, ADD, TRIN, VIX | NONE below 1 minute | /mnt/l2/l2vast/ext_internals_drop/^TICK.Last.txt etc: 1-minute `yyyyMMdd HHmmss;open;high;low;close;vol` | 2023-01-03 to 2026-11-27 21:06Z; VIX also 1-minute | UTC (3 Jan 2023 first bar 14:31 = 09:31 ET) | 118 MB |
Check requested: tick or second data for 6J, ZB, YM (tick), the internals, VIX: NONE anywhere on the box or /mnt/l2 (searched file names for 6j, zb, ym, tick, trin, vix, mbp, trades, 1s). The NQ tick tape is the only one in the NIGHTLY folder; the older pulls (13 Oct 2026) hold ES, RTY, CL, ZN, GC tick trades but only to 30 Oct (ES, RTY, NQ) or 12 Oct (CL, ZN, GC). Nothing for 28 Nov - 11 Dec below 1 minute except NQ.
NKD, 6E, MBT/ crypto, SI: 1-minute only (data/ext_*), SI has 1-second to 13 Nov.
Coverage consequences: the 32-week and the live-week labels can get 5-second readings for ES, RTY now only where the tick tape or the 1-second bars cover the week (weeks to 30 Oct for ES/RTY tick; CL/ZN to 12 Oct); the live week 7-11 Dec has NQ at tick only.
