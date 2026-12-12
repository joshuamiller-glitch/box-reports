# QUOTE: futures tick data (trades) for ES, YM, RTY, 6J, CL, ZN, ZB
**A QUOTE, NOT AN ORDER: NO PURCHASE MADE; ONLY JOSH'S OWN PASTED APPROVAL TO THE LEAD CAN AUTHORISE A PURCHASE.**
EX-GATE, 2026-12-12 ~15:20Z. Method: only the vendor's read-only metadata calls (metadata.get_cost, get_billable_size, get_record_count, list_datasets, get_dataset_range). No timeseries.get_range, no batch job, no subscription, nothing downloaded or billed. Key only through the environment variable inside the client; not printed or written. Request carried dataset, symbols, schema, dates only.
Dataset / schema: GLBX.MDP3 (CME Globex), schema `trades` (one record per print). Symbols = front contract with the rolls by volume (continuous `<X>.v.0`). Quoted dollars are the vendor's metadata cost for the request as asked; a different plan or a rounding of dates can move it by cents, not by tens.
Ranges: (a) 28 Nov - 11 Dec 2026 (2026-11-28 to 2026-12-12); (b) the 13 recent weeks (2026-09-14 to 2026-12-12); (c) full history of the many-weeks job: 2024-07-01 to 2026-12-12 (the 32 weeks draw from 2024-07 on; 'all weeks since 2024-07' is the same range).

## 1. Trades (tick), per product: dollars / download GB / records (millions)
| product | (a) 28 Nov-11 Dec | (b) 13 recent weeks | (c) 2024-07 to 2026-12 |
|---|---|---|---|
| ES | $7.39 / 0.28 GB / 5.90 M | $45.61 / 1.75 GB / 36.44 M | $374.88 / 14.38 GB / 299.50 M |
| YM | $0.72 / 0.03 GB / 0.58 M | $5.12 / 0.20 GB / 4.09 M | $55.56 / 2.13 GB / 44.39 M |
| RTY | $1.24 / 0.05 GB / 0.99 M | $8.36 / 0.32 GB / 6.68 M | $77.84 / 2.98 GB / 62.19 M |
| 6J | $0.31 / 0.01 GB / 0.24 M | $2.16 / 0.08 GB / 1.73 M | $27.29 / 1.05 GB / 21.80 M |
| CL | $1.00 / 0.04 GB / 0.80 M | $8.33 / 0.32 GB / 6.65 M | $78.89 / 3.02 GB / 63.03 M |
| ZN | $1.35 / 0.05 GB / 1.08 M | $10.00 / 0.38 GB / 7.99 M | $81.78 / 3.14 GB / 65.33 M |
| ZB | $0.64 / 0.02 GB / 0.51 M | $4.35 / 0.17 GB / 3.47 M | $35.18 / 1.35 GB / 28.11 M |
| **TOTAL (7)** | **$12.65 / 0.48 GB / 10.1 M** | **$83.93 / 3.22 GB / 67.1 M** | **$731.42 / 28.05 GB / 584.3 M** |
Hours to build the 5-second readings on this box (last value, change over 15/30/60 s, extremes over 60/300 s, divergence vs NQ): measured here on a held ES month (9.5 M prints): read 3.0 s + 5-second binning 0.2 s = about 3 M prints per second per core. With the rolling windows and the NQ divergence added I use 2 M prints per second per core: (a) 5 seconds, (b) 35 seconds, (c) 5 minutes of one core (about 0.1 hour even with the file handling). Download time is the vendor's and is not measured here. DISK: /mnt/l2 is 100% full (20 GB free): (a) and (b) fit; (c) at 28 GB does NOT fit and would need space made first (a decision for the lead; nothing is deleted by me).
Parent-symbol (all contracts incl. spreads) quotes are a little higher than the front-only quotes: e.g. ES (a) $7.79 / 6.23 M records, (c) $392.50 / 313.6 M; the full seven-product parent total is not needed.

## 2. Already on the box (check first, see FEEDS_SUBMINUTE_ON_BOX.md): tick trades are held for ES, RTY, NQ (2023-02 to 30 Oct 2026), CL, ZN, GC (2023-02 to 12 Oct 2026); NOT held: YM, 6J, ZB. So the NET amount to buy for (b) is the gap only, parent quotes:
ES 31 Oct-11 Dec $26.27 (1.01 GB); RTY $4.39 (0.17 GB); CL 13 Oct-11 Dec $16.22 (0.62 GB); ZN $7.10 (0.27 GB); YM full (b) $5.31; 6J $2.29; ZB $4.57. Net (b) for the 7 products = about $66 (the (a) fortnight is inside the gap). For (c): the held months cover ES, RTY, CL, ZN from 2024-07; the net is YM, 6J, ZB full ($57.51 + $29.36 + $37.57 = $124.44, parent) plus the gaps above ($54 for ES/RTY/CL/ZN after the held end) = about $180 and about 8 GB.

## 3. Top-of-book quotes: tbbo (every trade with the best bid and offer at that moment), same record counts
| size | tbbo 7 products total | vs trades |
|---|---|---|
| (a) | $21.08 / 0.81 GB | +$8.4 |
| (b) | $139.88 / 5.36 GB | +$56 |
| (c) | $1,219.05 / 46.75 GB | +$488 |
Per product (a / b / c): ES $12.32 / $76.01 / $624.81; YM $1.20 / $8.54 / $92.61; RTY $2.07 / $13.93 / $129.73; 6J $0.51 / $3.61 / $45.48; CL $1.66 / $13.88 / $131.49; ZN $2.26 / $16.67 / $136.29; ZB $1.06 / $7.24 / $58.64. Worth it? For the 5-second readings listed (last value, changes, extremes, divergence) NO: trades give them. tbbo adds only the spread at the print and a side flag; worth it for ES and CL in (a)/(b) at most (about $13 + $5 for (a)). A continuous quote stream (bbo-1s: one quote record per second): (a) $113.71 (84.8 M records), (b) $147.55, (c) $448.60: dearer because every second is a record; not recommended.
CHEAPER ALTERNATIVE FOR THE READINGS ONLY: 1-second bars (schema ohlcv-1s; last / high / low / volume per second, no signed volume): (a) $6.26 / 0.10 GB, (b) $40.51 / 0.62 GB, (c) $358.25 / 5.49 GB, about half the price of trades for the same 5-second last/changes/extremes/divergence; it gives no delta, pace of prints or large prints (those need trades). 

## 4. NYSE TICK / Nasdaq TICK / ADD / TRIN
The vendor's dataset list (metadata.list_datasets) has no index series for these: GLBX.MDP3 is futures; the equity feeds (XNYS.PILLAR, XNYS.TRADES, XNAS.ITCH, DBEQ.BASIC, EQUS.*) are stock prints, from which a TICK-like count could be rebuilt by us from about 2,800 symbols but that is heavy and not an exact copy of the index, and is NOT quoted here. Answer: NONE as a ready series. The internals the box holds are 1-minute (TICK/TICKQ/ADD/TRIN to 27 Nov 21:06Z). Josh's platform export is the only source for 28 Nov - 11 Dec.
Stand-ins from futures data alone at 5 s (no purchase): breadth across ES / YM / RTY / NQ: each one's signed return over 15/30/60 s, the dispersion of the four (how many are up, the spread of ES minus NQ, RTY minus ES, YM minus ES), and each one's aggressor delta over 15/30/60 s. TESTABLE NOW from held data: ES, RTY, NQ tick trades through 30 Oct 2026 (all the 32 weeks except the weeks starting 2 Nov to 30 Nov for ES/RTY tick; those weeks have 1-second bars for NQ/ES/RTY from 17 Oct to 13 Nov and YM 1-second bars from 1 May to 13 Nov); CL/ZN to 12 Oct. Not testable now: YM / 6J / ZB at tick, anything for 28 Nov - 11 Dec below 1 minute.

## 5. File layout read for Josh's export: see FEED_EXPORT_FORM.md (same folder): one file per symbol, timestamp with fractional seconds, price, size, optional bid/ask, separator ; , or tab, time zone stated and checked against the NQ tape. Same layout for 1-minute.
