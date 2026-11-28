# IR4_DATA_BY_INSTRUMENT (W-IR4, inverted-R track, order 2004Z item 1; first version 20:25Z, read-only inventory, nothing bought, nothing downloaded)
Josh's question: "and we can only test this on NQ right?"  Answer: NO. NQ is the only market with order-by-order (L3) and a full depth history, but the core of the track (bars from prints, limit orders filled only when price trades THROUGH by a tick, bracket and delay tests) needs only trades (+ top of book is a bonus), and nine other markets have that. What changes is the QUEUE-POSITION and BOOK-KEY work: NQ only (ES/RTY partly, depth only).

Legend: (a) order-by-order MBO (L3); (b) depth, 10 levels (mbp-10, L2); (c) trades (prints with aggressor side), with top of book where marked "tbbo"; (d) 1-second bars only; (e) 1-minute bars only (13 y).

| instrument | (a) L3 | (b) L2 depth | (c) prints / top of book | (d) 1-s bars | (e) 1-min bars | inverted-R parts it can run |
|---|---|---|---|---|---|---|
| NQ | 2023-04-02 .. 2026-11-13 (yearly files + L3M + TAIL; 247 GB; gap check by the MBO owners) | 2023-02 .. 2026-11-12 raw mbp-10 (+ extra windows to 2026-11-27) and per-second tables (liq10_ / nq10_ / l3sec_) 2023-02/04 .. 2026-10/11 | trades 2023-02-01 .. 2026-10-30 (every contract) | to 2026-10-30 | 2013-01 .. 2026-10-30 | EVERYTHING: bars, brackets, trade-through fills, delays, queue position (L3), every book key (entry, placement, loser exit, target) |
| ES | none | mbp-10 2023-08 .. 2026-10-30 (185 GB) + per-second tables 2023-08 .. 2026-10 | trades 2023-02-01 .. 2026-10-30 (to 10-23 paid trades, then derived from mbp-10) with side; top of book from mbp-10 from 2023-08 | to 2026-10-16 | 2013-01 .. 2026-10-30 | bars + brackets + trade-through + delays + depth keys (L2 only, no queue position from L3); about 45 months |
| RTY | none | mbp-10 2023-08 .. 2026-10-30 (81 GB) + tables | trades 2023-02-01 .. 2026-10-30 | to 2026-10-16 | 2017-07 .. 2026-10-30 | same as ES |
| CL | none | none | trades (no quotes) 2023-02-01 .. 2026-10-12 (45 monthly files, parent symbology, every contract) | to 2026-10-16 | 2013 .. 2026-10-16 (+11-27 top-up for some) | bars + brackets + trade-through + delays; spread/slippage from print aggressor side only (no bid/ask); no book keys |
| GC | none | none | trades 2023-02-01 .. 2026-10-12 | to 2026-10-16 | 2013 .. 2026-10-16 | as CL |
| ZN | none | none | trades 2023-02-01 .. 2026-10-12 | to 2026-10-16 | 2013 .. 2026-10-16 (+11-27) | as CL |
| YM | none | none | tbbo (trade + best bid/ask at each trade) 2025-05-01 .. 2026-11-13 (bought $18.00) | 2025-05-01 .. 2026-11-13 | 2013 .. 2026-10-16 | bars + brackets + trade-through + delays, measured spread; no depth keys; 18.5 months only |
| ZB | none | none | tbbo 2025-05-01 .. 2026-11-13 ($11.64) | same | 2013 .. 2026-10-16 | as YM |
| 6E | none | none | tbbo 2025-05-01 .. 2026-11-13 ($12.74) | same | 2013 .. 2026-10-16 | as YM |
| 6J | none | none | tbbo 2025-05-01 .. 2026-11-13 ($9.26) | same | 2013 .. 2026-10-16 (+11-27) | as YM |
| NKD | none | none | tbbo 2025-05-01 .. 2026-11-13 ($0.94) | same | 2013 .. 2026-10-16 | as YM |
| 6A, HG, BTC (CME) | none | none | NONE | 2025-05-01 .. 2026-11-13 ($0.00 each) | 6A 6B 6C HG ... 2013 .. 2026; BTC 2022-01 .. 2026-10-16 | bars at 1 s ONLY: cannot test limit orders (trade-through) or tiny targets honestly; context screens only. Not run. |
| MNQ / MES / M2K / MYM | none | none | none separately held | none | none (use the parent outright: same price, 1/10 the multiplier) | micro versions are a sizing choice of the parent test; micro liquidity/slippage is a proxy |
| other 1-min outrights (6B 6C SI PL NG HO RB ZC ZF ZS ZT ZW HE LE) | none | none | none | none | 2013 .. 2026 | no tick tape: cannot run the track |

Where it sits: box 1 /mnt/l2/l2vast (raw/NQ, raw/ES, raw/RTY, raw/NQ_mbo, ext_20261128 for the five tbbo and the 1-s files, tables/, _dynexit/feeds/), trades under data/databento/<SYM>/trades; copies of the tbbo files and 1-s tables on server C per the data agents.
Notes: (1) tbbo exists only from 2025-05, so YM ZB 6E 6J NKD have 18.5 months, not 45: fold A = first half, fold B = second half of the months held (stated in every table). (2) ES/RTY/CL/GC/ZN trades: early inventories said "1-min only" for CL GC ZN and "one month" of ticks: wrong, corrected by DS3_DIV_0_INVENTORY.md section 0; the 45 monthly files are on disk. (3) Aggressor side is in every trades/tbbo record; quotes at trade time only in tbbo and mbp-10, so CL/GC/ZN slippage is estimated from the aggressor side (a buyer pays the print, or one tick more when the print was a sell), the same estimator the NQ track uses. (4) Fees: FEES.md STANDARD $4.84 round trip for ES/NQ (RTY, YM, CL, GC, ZN, ZB, 6J, NKD use the same $4.84 as a PROXY, flagged; 6E $5.30 per the 6E addendum); exchange fees for CL/GC/ZB/NKD are likely higher, so every table carries a "fees x2" column.

WAVE 1 on the other instruments: see IR4_WAVE1.md (written as it lands).
