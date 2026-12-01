# EX_BARE: live Asia trio TRULY BARE vs the EX_LINEUP2 lineups, bare vs bare, 18 lots (EX-BARE, 1 Dec 2026; research only)

Josh 1 Dec: "are you comparing fit current books vs unfit new ones again for DD?" (rule 20 Nov: "D7 bare books current to D8 bare books"). This page is the fair row. Every lineup table from now on carries BOTH live rows: BARE and AS BUILT.

BASIS (identical to EX_LINEUP2): exact engine, p484 fee ($4.84 x lots), day = ET exit + 7 h, weeks Mon-Sun, 42 months 2023-04..2026-10, Nov 2025 zeroed, P0..P4 = six-month periods back from 2026-11-08 (P0 only to 2026-10-30), 18 Asia lots. Code code/ex_bare/bare.py (reuses code/ex_lineup2/lu2.py); numbers in data_ex_lineup/ex_bare.pkl. All IN-SAMPLE (lineups picked on P0..P4; the bare trio is not picked).

## 1. Answer first
* At equal 18 lots, bare vs bare, the all-new lineups have the LOWER drawdown and the smaller worst week; the live trio bare has the higher income and a higher worst period. Live trio BARE: max DD 116.1k, worst week -76.0k, worst period +181.0k, 5/5 periods positive, DD inside a period 74-116k, income +1,918k. Best all-new (1-lot scaled): DD 70.2k (-40%), worst week -34.2k (-55%), worst period +157.4k (-13%), 5/5, DD inside a period 49-67k, income +1,292k (-33%). Real-size all-new (4b): DD 67.7k (-42%), worst week -49.9k, worst period +149.0k, 5/5, period DD 39-68k, income +1,146k.
* "Steadier periods": on drawdown yes (every period's DD is lower: bare trio P0..P4 108.0k / 93.0k / 74.4k / 116.1k / 78.6k vs all-new 53.2k / 66.6k / 49.5k / 48.6k / 50.0k); on worst period net no (bare trio +181.0k vs +157.4k / +149.0k); on periods positive it is a tie (5 of 5 each). The bare trio's weak spot is AS-RSI (P1 -27.5k, 4 of 5 periods positive alone; DD 82.9k alone).
* Mixed keep-AS-PNF with AS-PNF BARE does NOT cut drawdown: DD 104.2k (1-lot scaled), 85.1k (4a), 114.2k (4b) vs bare trio 116.1k; it is better than the same mix with PNF as built only on income and worst period (+1,498k vs +1,262k; worst period +177k vs +125k) and gives the DD back (104.2k vs 78.8k). The earlier "mixed" DD advantage was a fit-PNF vs bare-cells artefact, exactly Josh's point.
* The fitted trio vs bare cells (EX_LINEUP2) was the unfair comparison: AS BUILT 51.1k DD is the layered live trio. Against that row the all-new lineups carry MORE DD (70.2k / 67.7k); against the bare trio they carry LESS (-40%). Fitted vs fitted waits for EX-FIT (EX_FIT.md: FL1 51.1k, L6M 27.0k).
* No new run was needed: the three bare books are the three `book` tags (MF1 AS-NR7, MF2 AS-RSI, MF3 AS-PNF) of the existing exact set TL3_EXF_AL_BARE (42 of 42 months, 4,616 trades). Nothing queued.

## 2. Live trio, bare vs as built (18 lots; per lot x6 is the same as the real 6-lot row for BARE, see 4)
| row | P0 | P1 | P2 | P3 | P4 | worst period | max DD within P0 / P1 / P2 / P3 / P4 | worst-period DD | worst week | % weeks + | periods + | ALL net | ALL max DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **TRIO BARE (6+6+6 lots)** | +837.4k | +293.4k | +181.0k | +184.7k | +194.9k | +181.0k | 108.0k / 93.0k / 74.4k / 116.1k / 78.6k | 116.1k | -76.0k | 64% | 5 / 5 | +1918.3k | 116.1k |
| **TRIO AS BUILT (v47 layers, lots as built)** | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +77.1k | 31.3k / 40.8k / 40.2k / 42.4k / 48.3k | 48.3k | -36.5k | 61% | 5 / 5 | +1070.3k | 51.1k |
| TRIO AS BUILT per lot x6 each (EX_LINEUP2 row) | +829.9k | +255.9k | +145.7k | +222.5k | +129.1k | +129.1k | 68.6k / 79.6k / 78.3k / 80.2k / 66.7k | 80.2k | -70.9k | 61% | 5 / 5 | +1806.7k | 81.7k |
| BARE AS-NR7 alone (6 lots) | +382.7k | +154.6k | +70.0k | +101.0k | +93.3k | +70.0k | 59.4k / 58.5k / 56.4k / 45.4k / 56.3k | 59.4k | -43.4k | 61% | 5 / 5 | +902.7k | 65.1k |
| BARE AS-RSI alone (6 lots) | +235.6k | -27.5k | +29.7k | +8.4k | +18.1k | -27.5k | 19.7k / 59.3k / 62.8k / 37.0k / 59.3k | 62.8k | -23.7k | 61% | 4 / 5 | +310.5k | 82.9k |
| BARE AS-PNF alone (6 lots) | +219.1k | +166.2k | +81.3k | +75.2k | +83.5k | +75.2k | 74.4k / 54.9k / 38.6k / 65.5k / 42.6k | 74.4k | -37.4k | 63% | 5 / 5 | +705.1k | 74.4k |
| AS BUILT AS-NR7 alone (as built lots) | +206.0k | +6.1k | +22.7k | +59.4k | +31.7k | +6.1k | 39.4k / 40.4k / 41.6k / 22.8k / 17.7k | 41.6k | -21.3k | 56% | 5 / 5 | +402.1k | 61.7k |
| AS BUILT AS-RSI alone (as built lots) | +120.7k | +2.5k | +17.5k | +15.0k | +11.3k | +2.5k | 9.9k / 21.3k / 25.4k / 15.9k / 34.9k | 34.9k | -12.2k | 65% | 5 / 5 | +199.5k | 39.5k |
| AS BUILT AS-PNF alone (as built lots) | +128.3k | +157.8k | +91.0k | +4.6k | +34.1k | +4.6k | 29.7k / 20.1k / 26.5k / 43.8k / 27.3k | 43.8k | -20.7k | 60% | 5 / 5 | +468.6k | 43.8k |
Per-book DDs do not add (the trio DD 116.1k is below 65.1k + 82.9k + 74.4k = 222k: the books partly offset). Bare matches EX_FIT: +1,918k / 116.1k / -76.0k.

## 3. Lineups beside it (all-new = bare cells; MIXED shown twice: PNF AS BUILT as in EX_LINEUP2, and PNF BARE)
| row | P0 | P1 | P2 | P3 | P4 | worst period | max DD within P0 / P1 / P2 / P3 / P4 | worst-period DD | worst week | % weeks + | periods + | ALL net | ALL max DD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **TRIO BARE (18 lots)** | +837.4k | +293.4k | +181.0k | +184.7k | +194.9k | +181.0k | 108.0k / 93.0k / 74.4k / 116.1k / 78.6k | 116.1k | -76.0k | 64% | 5 / 5 | +1918.3k | 116.1k |
| **TRIO AS BUILT (lots as built)** | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +77.1k | 31.3k / 40.8k / 40.2k / 42.4k / 48.3k | 48.3k | -36.5k | 61% | 5 / 5 | +1070.3k | 51.1k |
| 1-lot scaled ALL-NEW (RDO5 x3; RDO6 x3; RDO9 x3; RDO12 x3; RDO22 x3; RDO25 x3) | +369.8k | +275.8k | +191.1k | +157.4k | +195.5k | +157.4k | 53.2k / 66.6k / 49.5k / 48.6k / 50.0k | 66.6k | -34.2k | 61% | 5 / 5 | +1291.9k | 70.2k |
| 1-lot scaled MIXED, PNF AS BUILT (RDO5 x3; RDO6 x3; RDO9 x3; RDO18 x3) | +363.8k | +330.7k | +210.8k | +124.7k | +128.0k | +124.7k | 55.0k / 51.7k / 44.7k / 41.3k / 57.0k | 57.0k | -32.0k | 60% | 5 / 5 | +1262.0k | 78.8k |
| 1-lot scaled MIXED, PNF BARE (same 12 lots + AS-PNF bare 6) | +454.6k | +339.2k | +201.1k | +195.4k | +177.4k | +177.4k | 104.2k / 86.2k / 58.8k / 67.4k / 63.0k | 104.2k | -47.9k | 60% | 5 / 5 | +1498.5k | 104.2k |
| real-6 (4a) ALL-NEW (RDO5 x3; RDO6 x2; RDO9 x3; RDO18 x5; RDO21 x2; RDO25 x3) | +253.3k | +181.2k | +137.6k | +107.4k | +115.5k | +107.4k | 36.4k / 49.6k / 35.9k / 38.5k / 55.5k | 55.5k | -34.5k | 64% | 5 / 5 | +861.7k | 58.4k |
| real-6 (4a) MIXED, PNF AS BUILT (RDO4 x2; RDO5 x3; RDO18 x5; RDO21 x2) | +317.9k | +351.5k | +231.2k | +86.4k | +155.5k | +86.4k | 45.5k / 37.6k / 36.7k / 53.8k / 56.5k | 56.5k | -31.2k | 58% | 5 / 5 | +1282.2k | 71.4k |
| real-6 (4a) MIXED, PNF BARE | +408.7k | +359.9k | +221.5k | +157.1k | +204.8k | +157.1k | 81.0k / 72.0k / 52.2k / 81.1k / 63.6k | 81.1k | -45.6k | 61% | 5 / 5 | +1518.7k | 85.1k |
| real-size re-pick (4b) ALL-NEW (RDO4 x2; RDO5 x4; RDO6 x2; RDO18 x6; RDO25 x4) | +288.8k | +242.1k | +172.8k | +149.0k | +150.5k | +149.0k | 39.1k / 66.0k / 41.0k / 46.7k / 67.7k | 67.7k | -49.9k | 61% | 5 / 5 | +1145.9k | 67.7k |
| real-size re-pick (4b) MIXED, PNF AS BUILT (RDO4 x3; RDO5 x3; RDO6 x3; RDO18 x3) | +379.7k | +398.6k | +244.5k | +119.6k | +154.8k | +119.6k | 61.8k / 67.3k / 45.0k / 54.1k / 66.5k | 67.3k | -45.7k | 62% | 5 / 5 | +1492.3k | 75.2k |
| real-size re-pick (4b) MIXED, PNF BARE | +470.5k | +407.1k | +234.8k | +190.3k | +204.1k | +190.3k | 114.2k / 86.4k / 57.0k / 77.1k / 73.5k | 114.2k | -57.6k | 61% | 5 / 5 | +1728.8k | 114.2k |
The lineup rows reproduce EX_LINEUP2 to the decimal (1,291.9k / 70.2k; 861.7k / 58.4k; 1,145.9k / 67.7k; mixed as built 1,262.0k / 78.8k, 1,282.2k / 71.4k, 1,492.3k / 75.2k). Lineups: "best all-new" and "best mixed" are the BEST rows of the EX_LINEUP2 equal-DD tables (1-lot scaled and real-6 4a) and the 4b real-size pool row; 4b all-new = N=5 invdd rank-1, 4b mixed = N=4 eq.

## 4. What "bare" keeps, from the set JSON (TL3_EXF_AL_BARE)
Per Josh (plain brackets, no Trade Health keys, no Heikin filter, no sizer, no locks, no day rules):
* NO Trade Health keys: ec_hooks rules [] (the as-built MF2 scratch removed), ev_profit takes / locks / tgt {} (the as-built 95%/30 s take, LK locks removed), wnt_hooks shave {}. NO sizer (sizer thr 0 / lo 1 / hi 1; sizer_hooks removed; every trade is exactly 6 lots: min = max = 6 on all 4,616 trades). NO zone, stack-cap, BookLock, same-side governor, day-loss halts (lay_hooks, c_gov, dl_hooks removed; stack caps 3e12 = off).
* NO Heikin filter: the AS-NR7 event file is the plain trigger (Lb0e6dfa3_R0_F40_80_x2_ff6), not the as-built Heikin-filtered file (TL3_DX_AS_XL_HW_A_MF1_N4_W40_MF1); AS-RSI and AS-PNF event files are the as-built ones (no filter in either).
* KEPT (the books' own exits, as asked): plain bracket (stop / target baked in each event file) and the LS exit manager of each book (MF1: trail 0.5/1.0 rr 2; MF2: giveback 0.5/0.67 rr 1; MF3: trail 0.5/1.0 + cut-at 15 min/0.75 rr 1) with the re-entry rule one_new_extreme from 18:00. These are the exit techniques, not layers. They sit in the bare set, not removable without changing the book.
* Inert items still present in the JSON but not acting on Asia: the seven swb_inject2 swap-off shells (the NY/London books zeroed), the 'state' table (keys K7/P7/M7/U7/A7/H7/O7 only, none for MF1-3), jnrule (day lot dial 0.5 on 577 dates) and 'works' JN05W2J (P7 skip rule only), cde same_side_lots_cap code (sess_london). Evidence they do not act on the three Asia books: all trades are 6 lots.
* So: truly bare in Josh's sense, with one thing to say plainly: the LS exit managers are inside "bare" for all three books (as in the EX_FIT TRULY BARE row), and per-book DD is the DD of bracket + LS manager.
* Per lot x6 for BARE equals the real row: every bare trade is 6 lots, so gross/lots x 6 = real. The "per lot x6" and "as built lots" BARE rows are the same series (the as-built trio differs, 1,070k vs 1,807k, because the layers and sizers cut lots below 6).

## 5. Caveats
In sample; the lineups were picked on P0..P4 and chosen for consistency and low DD (that selection helps their DD; EX_LINEUP2 has the controls and the walk-forward: lineups' last half-year DD 78-113k). The bare trio is not picked, and is the live books' own triggers, so it is a fair "current" row but its drawdown is large because nothing limits stacking at 18 lots with no layers (the as-built layers cut DD 116k -> 51k, the fit page covers that). Bare cells of new lineups use the fixed bracket without LS managers; the live trio bare uses its LS managers, so brackets are not identical in kind. The mixed rows join 12 lots of linear 1-lot / per-6 scaled cells to 6 real lots of AS-PNF. Weights as in EX_LINEUP2 (whole contracts). EX-FIT fitted-vs-fitted comparison is a separate page.
