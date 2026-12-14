# INVENTORY_OWNED_DATA_EXGATE_v1 (22:00Z): what box 1 and serverC OWN today (read-only audit; nothing bought, nothing written outside this page)
Method: file listings and names under /mnt/l2/l2vast/raw (dates from the file names, gaps = weekdays with no file) checked TODAY; rows marked [W-DYNX8] come from ALGO_INVENTORY.md (2026-11-27) and were not re-verified today. Box 1 = this machine; serverC has its own disk (V2 labels, engine runs, copies).

## A. Raw depth and book (box 1, /mnt/l2/l2vast/raw)
| instrument | feed | resolution | first day | last day | gaps | size |
|---|---|---|---|---|---|---|
| NQ | GLBX.MDP3 mbp-10 (10 price levels, every book event) in raw/NQ (monthly files + back/ext folders) | event (ns) | 2023-02-01 | 2026-11-12 | none (every weekday has a file) | 368 GB |
| NQ | mbp-10, 4-hour chunks (raw/NQ_mbp10_extra, NQ_mbp10_nightly, NQ_blind) | event | 2026-11-01 (blind), 2026-11-12 | 2026-12-09 | 2026-11-06 .. 11-10 is only in raw/NQ ext; 2026-12-03 .. 12-07 NOT on the box | 22 GB |
| NQ | MBO (order by order, L3: add / cancel / modify / trade) raw/NQ_mbo (Y2023_04.., Y2024_05.., Y2025_05.., L3M, TAIL, blind) | order event | 2023-04-02 | 2026-11-13 | 2026-11-02 .. 11-04 (the 11-01 .. 11-05 NQZ6 blind files hold them) | 265 GB |
| ES | mbp-10, 10 levels | event | 2023-03-06 | 2026-10-30 | 2023-03-15 .. 06-02 and 2023-06-14 .. 07-31 (92 weekdays); NOTHING after 2026-10-30 | 198 GB |
| RTY | mbp-10, 10 levels | event | 2023-08-01 | 2026-10-30 | none; NOTHING after 2026-10-30 | 86 GB |
| ES, RTY, YM, 6E, 6J, CL, GC, ZN | OHLCV 1-second (raw/ext_1s_1210x) | 1 s bars (trade based, no quote) | 2026-10-12 | 2026-12-10 | none known (sparse where no trade) | 92 MB |
| ES, RTY, NQ, YM, NKD, 6E, 6J, CL, GC, ZB, ZN | OHLCV 1-minute (ext_1210x, ext_20261123, ext_nightly, tail_20261114, intermarket_zn_zb_6e) | 1 min | 2026-11-12 (ext_1210x), earlier bars in the xmkt tables | 2026-12-10 | see [W-DYNX8] row below | small |
| NQ options | raw/NQ_opts (GLBX folders 20261112) | per chain | see UW / options pages | | | |
Quote (bid / ask) for ES and RTY after 2026-10-30, and NQ depth Dec 3-7: not owned. A real quote needs the vendor key (not touched; on Josh's list).

## B. Derived per-second tables (box 1) [W-DYNX8, not re-verified]
- tables/NQ, tables/ES, tables/RTY (100 ms, 1 s, 1 min, sweeps, tape, vpin, events_L13): the per-second NQ 10-level book / flow (nq10_) 2023-02 .. 2026-11-05; ES and RTY per-second quote mids with age (tab10, age_ES_mid, age_RTY_mid) 2023-08 .. 2026-10-30 (quote age <= 2 s in 99% of Asia seconds for ES, 93% for RTY); l3sec_ (MBO per-second walls) all 1,134 days 2023-04-02 .. 2026-11-13.
- instr_1s (box 1 and serverC): 1-second trade open / high / low / close / size / volume arrays (npy) for CL, ES, GC, NQ, RTY, ZN, 2023-02 .. 2026-10-12 (ES, RTY to 10-16): sparse (ES trades in 60% of Asia seconds, RTY 19%, CL 30%, GC 41%, ZN 9%): use the age column.
- 1-min bars YM, NKD, 6J, 6E, ZB, 6B, 6C, GC, CL, ZN plus NQ / ES / RTY (xmkt_, age_*_c): 2023-01 .. 2026-11-13 (6E, 6J, NKD, ZB, ZN to 11-10; 6B, 6C to 10-16); the nightly pull (nightly_daily) adds 1-min bars through the current day but the NQ file ends at 2026-12-11.
- Feeds on serverC (/mnt/l2/l2vast/_dynexit/feeds): age_YYYY-MM (46 months), levels, levels2, liq10, internals, calendar, l3sec (88 files), ir_l2 (43), etf_tide_QQQ / SPY.
- serverC tape for the labels: /mnt/l2/l2vast/_fwd1207/store3/days_root/<year>/NQ_<date>.npz (NQ prints: time, price, instrument), 2024-01-02 .. 2026-12-09 (2026-12-10 .. 14 not on the box).

## C. What a member can be trained on (months of overlap with the V2 labels, which cover 2024-07 .. 2026-12 without 2025-11)
- BOOK member (NQ 10 levels, per second): the per-second tables run to 2026-11-05 => training months 2024-07 .. 2026-11-05 (about 28 months). 2026-11-06 .. 12-09 exist only as raw mbp-10 (to 12-02 and 12-08 .. 09, gaps 11-06..11-10 as 4 h chunks only, 12-03 .. 12-07 missing): a per-second build from raw is a few hours of cores (the per-second table builder exists). The MBO member (walls beyond 10 levels): 2024-07 .. 2026-11-13.
- CROSS-MARKET member (ES, RTY and the others): ES / RTY QUOTES per second 2024-07 .. 2026-10-30 (28 months); 2026-10-31 .. 12-10 only 1-second trade bars (sparse) and 1-minute bars; so the member trains on 2024-07 .. 2026-10-30 and sees stale quotes after (use the age column; no update for N seconds is flagged).
- The labels (bare replays) exist for all four sessions on the same period; 2026-11 and 2026-12 rows therefore have book inputs only where per-second tables exist (to 11-05) unless rebuilt.
