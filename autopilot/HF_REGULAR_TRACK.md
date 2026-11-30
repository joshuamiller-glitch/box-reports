# HF_REGULAR_TRACK - regular-bracket layered search on the registry population, Asia first (EX-HF; 21:5xZ, first table)

TAPE estimator, causal, measured fills, fee 0.242 pt/trade, 1 lot, in-sample on both halves; exact engine NOT yet run on the cells below. Population = the Asia ladder cells (pass_bare_Asia.csv: 2,992 survivors on 187 bar rows, each on its OWN row with its OWN found trigger and parameters, WITH and INVERSE = 5,984 base files; 154 rows / 3,702 base files aggregated so far). Brackets: family e = larger-target 20-120 x 15-120 (with and without 60-min time exit, 32 cells), d = equal target = stop 6-25 + 10-60 min time exits, c = wide 4-12 x 40-150 (bell exit). Menu: the 3,400 main filter sets + 1,110 deep sets (second-trigger all-of-2, k-of-n, OR, L2 states), depth up to 10 (a k-of-n counts all its members). NOT in this table: the EX-CAT catalogue states (zone VETO/REQUIRE, slope, divergence, slower/faster rows, other instruments), which are being materialised; near-miss cells; greedy deeper search.

BOOK by the tape proxy of Josh's method: >= 100 trades in each half, net > 0 after fees in the earlier half (2023-04..2025-09), later half, L6M and L3M, and (for stacked variants) win-rate z > 2 vs the cell's own bare trigger (binomial, later half) = the same-count random-skip control. Counted: base files with at least one such variant per depth band; and the share of ALL tested variants (cell x variant) that pass, real vs a SHIFTED-LABEL NULL (signal bars moved by a random offset; same pass, 22 rows / 362 base files each; true number of variants tried = the 'tested' column).

## Larger-target family e (20-120 x 15-120), Asia ladder population
| depth | base files with >= 1 book (of 3,702) | real: pass share of tested variants (22-row subset) | NULL share (same rows) |
|---|---|---|---|
| 1 (the ladder cell itself) | 1,641 | 11.2% (1,299 / 11,584) | 4.2% (483 / 11,584) |
| 2 | 1,600 | 0.52% (1,142 / 218,432) | 0.56% (1,548 / 277,888) |
| 3 | 2,744 | 1.09% (17,587 / 1,606,624) | 1.29% (27,772 / 2,151,456) |
| 4-5 | 2,789 | 2.24% (190,399 / 8,503,008) | 2.06% (297,981 / 14,459,360) |
| 6-7 | 2,193 | 3.23% (102,779 / 3,184,800) | 2.35% (160,875 / 6,832,480) |
| 8-10 | 1,331 | 1.80% (2,232 / 124,224) | 2.15% (22,757 / 1,057,888) |

Equal target = stop (d) and wide IR (c): same picture (depth 2: real 0.07% / 0.10% vs null 0.04% / 0.12%; depth 6-7: 0.21% / 0.57% vs 0.23% / 0.49%). Full counts per family in the pickles on servers C and D (regtrack_*.pkl, regnull_*.pkl).

## Reading
* The bare ladder cells (depth 1) beat the null at their found brackets (11.2% of cell x larger-target bracket combinations pass vs 4.2% under the null): the registry survivors carry real, selected information at larger targets (and they were selected on their real data).
* Adding conditions / second and third triggers (depth 2-10) does NOT raise the pass rate above the shifted-label null: 0.5% vs 0.6% (depth 2), 1.1% vs 1.3% (3), 2.2% vs 2.1% (4-5), 1.8% vs 2.2% (8-10); the only band above null is depth 6-7 (3.2% vs 2.4%). The share of base files with any passing variant is LOWER on real data than on the null at depth >= 3 (0.80 vs 0.89 at depth 3; 0.42 vs 0.71 at 8-10): depth does not keep adding; it stops adding after the bare cell with the menu used so far.
* Best stacked cells (still in-sample, best of ~10^7 tested per cell family): vsess_120 round-level break (long WITH) + lookback-100 + ADX/DI agree, target 120 / stop 60: 110 / 101 trades, net per trade +17.0 earlier / +17.5 later, L6M +19.9, L3M +17.1, z 2.2 (bare win rate 40.7% -> 51.5%); lbrk_3_20 round-level false-break (long WITH) + VWAP + EMA200 + lookback + ADX agree 120/60: +15.5 / +14.2 / +15.6 / +17.1 (120 / 140 trades); dib_240 pullback EMA (count) + EMA500 + lookback + vol 120/60: +14.9 / +15.2 / +15.9 / +21.1. All ~1 trade per 2-3 sessions: they are the long-biased larger-target shape; exact engine and EX-SLEEVE replacement value pending.
* Census: base cells from the grid rule parquet (all evaluated cells): Asia 2,667,178 cells (4,341 with a passing bracket), London 3,262,380 (2,428), NY AM 3,579,533 (14,357), NY PM 3,581,498 (1,230). Near-misses (fail one rung: trades < 100, L3M <= 0, persistence <= 0.60) are in these counts and are NOT yet stacked.

## FIRST CATALOGUE RESULT (22:0xZ): Asia survivors x EX-CAT states, depth 2 (cell + ONE catalogue column), larger-target / equal / wide brackets
Rows with finished EX-CAT states: pnf_7 (26 survivor cells, 52 WITH/INV base files, server C) and time_m_4 (45 cells, 90 files, server D). Each base file = one ladder cell on its own row and trigger, x ~13,600 kept catalogue columns (own + slower/faster companions + L2 + instrument + registry-module forms: agree, zone REQUIRE/VETO, slope, divergence), x brackets e (32), d (24), c (16); same BOOK rule as above (>= 100 trades per half, net > 0 in E, L, L6M, L3M, z > 2 vs the cell's bare trigger). Tested variants: e 91.6M, d 68.7M, c 45.8M (true count of things tried).
| family | pass share real (pnf_7 + time_m_4) | pass share real, pnf_7 only | SHIFTED-LABEL NULL, pnf_7 only (same cells) |
|---|---|---|---|
| e larger-target | 0.47% (433,614) | 0.41% (162,686 / 40.1M) | 0.28% (132,886 / 47.2M) |
| d equal target = stop | 0.05% (36,979) | 0.06% | 0.06% |
| c wide IR | 0.13% (59,400) | 0.11% (21,714 / 20.0M) | 0.07% (17,678 / 23.6M) |
Reading: with the full catalogue as ONE added condition the pass rate is 1.5x the null for the larger-target and wide families and equal to it for target = stop: a small edge over the null, not a separation; every cell has some passing pair (so 'cells with a pass' cannot be used as the statistic). Best pairs (in-sample, one in ~10^8): pnf_7 Bollinger-break long + Elder-ray bear strong (120/60): 126 / 104 trades, net +19.6 E / +17.6 L / +18.5 L6M / +19.3 L3M, win 52.9% vs bare 41.1%, z 2.4; prior-day-level break long + fast-row TRIMA(50) strong (120/120) +18.2 / +13.2 / +21.4 / +19.9, win 60.8% vs 50.5%; ATR-channel break long + fast-row DeMarker REI breakout (120/120) +16.6 / +18.9 / +18.7 / +19.9, z 2.4. Next: greedy depth 3-10 on the best columns, plateau across neighbouring rows, exact engine for finalists, then the rest of the 187 rows as EX-CAT materialises them.

## GREEDY LAYERED PASS (22:3xZ): pnf_7 survivors (26 cells, 52 WITH/INV files) vs shifted-label null
Procedure per base file: catalogue pair screen -> top 8 distinct catalogue columns by the book score (min of earlier / L6M / L3M net, z > 1.5 vs bare) -> ALL AND subsets of those 8 (depth 2-9 counting the base), k-of-8 agreement (k = 2..7), OR pairs of the top 6; brackets e / d / c; same BOOK rule. The null repeats the WHOLE procedure (pair screen, top-8 selection, greedy) on signal bars shifted by a random offset (same cells), so selection bias is inside the comparison. Books / variants tested:
| family | depth | real | shifted-label NULL |
|---|---|---|---|
| e larger-target | 2 (one column) | 10.2% (1,362 / 13,312) | 4.8% (635 / 13,312) |
| e | 3 (two columns AND) | 6.5% (3,419 / 52,512) | 3.1% (1,592 / 51,584) |
| e | 4-5 | 0.12% (56 / 45,824) | 0.12% (31 / 26,336) |
| e | 8-10 (k-of-8, 5-8 columns AND) | 12.4% (866 / 7,008) | 6.5% (416 / 6,400) |
| d equal | 2 / 3 / 8-10 | 1.6% / 0.70% / 1.7% | 0.51% / 0.31% / 0.77% |
| c wide IR | 2 / 3 / 8-10 | 2.9% / 1.55% / 3.1% | 1.25% / 0.90% / 2.9% |
Reading: after the top-8 selection the real data pass at about 2x the null rate at depth 2-3 and 8-10 for the larger-target and equal brackets (c only at depth 2-3); depth 4-7 is nearly empty for both (few signals survive 4-6 ANDs). A real but modest excess over the null on pnf_7; still in-sample, one row only. NOT yet: more rows (time_m_4 and time_m_10 running), exact engine on the finalists (hf_bulk does not yet write trade lists for the greedy variant names), EX-SLEEVE replacement value, plateau across rows.

## RECONCILIATION with EX-STACK's exact stack (22:2xZ)
EX-STACK's 14 picks (TL3_HF_V2K0..13_L1, 1 lot) read with my per-trade method: earlier half +8 to +25 pt/trade in all 14; L6M positive in 5, negative in 9 (the two wide-IR cells worst). Same engine, same method: the two pipelines AGREE. The difference is cell SELECTION: EX-STACK picks on fold A and reads fold B (they decay), my 12 cells (pnf_7, time_m_240, vol_2600) were chosen with the later half inside the criterion, so their positive L6M/L3M is in-sample. They need an out-of-sample re-pick before they count; the 2- and 4-lot rows I queued only test sizing.
