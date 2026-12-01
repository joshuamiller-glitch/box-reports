# EX_LINEUP: do the knock-outs replace, add to, or rebuild the Asia lineup; do they mix; will the live books "die" (EX-LINEUP, 2026-12-01; research only, no addresses)

LABELS: EXACT engine (sets TL3_HF_RDO1..30 for the cells, 1 lot, MF1; TL3_DX_AS_LATE_off for the live Asia books; v47 sets for the other sessions) unless marked TAPE. Per lot = gross/lots - $4.84. Lots above 1 are LINEAR scalings of the 1-lot runs (not exact 6-lot runs). Nov 2025 zeroed in every series (absent from the v47 sets); exact runs end 2026-10-30, so P0 is 5.5 months. Code: code/ex_lineup/ (common.py, concern.py, data.py, main1..4.py, build_lots6.py). Data copied from servers C/D tape lists: data_ex_lineup/ (about 70 MB).

## 1. Answer first
* HIS CONCERN (will the current books die): section 2. 11 of 16 live books / IR books have an earlier 6-month period below 25% of the last 6 months. AS-NR7 (P0 +61.7k per lot; P1 +2.1k, P2 +5.1k, P4 +12.7k) and AS-RSI (P0 +37.5k; P1 -2.8k, P2 +3.8k) earn 50% / 71% of their whole-history income in the last 6 months; AS-PNF is the spread-out Asia book (P1 +43.3k, P2 +15.4k, P3 +13.5k, P4 +3.9k vs P0 +39.1k). NY AM VA and NODE and London MF3 are even more recent-only.
* THE KNOCK-OUTS ARE MORE CONSISTENT, as he saw: the four named cells (tm30, tm15 inverse, wrenko_10, rng_20) are positive in P0..P2 each; the exact-positive pool (14 cells) is positive in all five periods. They mix well: SUM of the four cells' own max DDs 66.1k vs MIX 23.5k (64% offset); top-10 169.5k vs 61.8k; top-20 289.8k vs 59.6k (79%). Daily correlation 0.23-0.45 among the four, 0.11-0.29 against the live Asia books. But the offset is in the week-to-week pattern: on a cell's worst 20 days the other knock-outs made money only 15-40% of days (live books 35-55%).
* PER LOT the live books earn more than the knock-outs in the last 6 months (AS-NR7 +61.7k vs best knock-out +40.8k) and the knock-outs earn more in the earlier periods. At equal lots the knock-outs therefore carry MORE drawdown: one swap at 6 lots (linear) replaces AS-NR7 by tm30: Asia ALL +1,599k / DD 99.3k vs live as built +1,070k / 51.1k; L6M +471k / 41.8k vs +443k / 31.3k. Cells that beat a live book on BOTH income and max DD: 0 of 14 in ALL / foldA / foldB for every swap; 0-3 of 14 only in L3M / L6M. So: not a clean REPLACE on drawdown-first.
* ALL-NEW LINEUP at 18 total lots (linear): the best equal-DD result is the 4-cell inverse-DD lineup RDO4 + RDO12 + RDO17(fade) + RDO25: ALL +1,153.7k / DD 52.1k / worst week -37.6k vs live trio as built +1,070.3k / 51.1k / -36.5k (+8% income, same DD); L6M +412.9k / 32.6k vs +443.4k / 31.3k (-7%). It is an in-sample pick (cells chosen on P0..P2). Equal-weight 3-5 cell lineups earn more (+1,139k to +1,696k ALL) at DD 65-84k. Walk-forward (18 months out of sample, 3 half-year picks): lineups +0.95M to +1.10M vs live as built +0.75M, but with block DD 79-162k vs 41k, worst week -57k to -96k vs -34k; the latest half-year (2026-05..10) lineups +374k to +434k with DD 44-88k vs live +455k / 31k: they did NOT beat live there. Random lineups from the same pool (same N, >= 1 fade cell, same weights rule, 400 draws): the walk-forward pick beat the random median on OOS return/DD in only 6 of 18 pick-rows (share of random lineups >= the pick 20%-97%): the pick rule adds no demonstrated skill over a random lineup from this exact-positive pool. The pick out-earned the live trio as built in 12 of 18 pick-rows but 0 of 6 in the latest half-year.
* ADD (not replace): the four named cells at 6 lots total on top of live Asia: ALL +1,070k -> +1,737k, DD 51.1k -> 69.4k, worst week -36.5k -> -54.0k; on the all-day joint ALL +4,579k -> +5,246k, DD 98.3k -> 95.5k (joint DD does not rise), worst week -56.4k -> -61.8k, L6M joint DD 53.5k -> 66.6k.
* DO THEY EARN MORE: in all history at equal lots yes (more income, but only with more drawdown); per unit of drawdown no: mix R/DD 18.9 (four cells) vs live trio 20.9 as built. Mixed lineup (AS-PNF kept + 4 knock-outs at 12 lots): ALL +1,237.7k / 61.9k (invdd RDO4/12/17/25) or +1,599.6k / 75.3k (equal) vs live 1,070.3k / 51.1k.
* Capacity (item 5): NOT measured. Exact 6-lot twins are prepared (code/ex_lineup/build_lots6.py wrote TL3_HF_RDO{4,5,6,1,15,21}_L6 with mfq_inject, 252 rows in code/ex_lineup/rows_lots6.txt, class -5) but not queued (dispatchers down; queue tool not found by me). Known risk from EX_STACK: linear scaling was optimistic for small-target IR books (AS02 +87% at 6 lots); wide 120/30..120/60 brackets are expected to be less affected, unmeasured.

## 2. His concern: per lot, last five 6-month periods (net / max DD), every live session and the IR books
| session | book | P0 (last 6m) net / DD | P1 | P2 | P3 | P4 | P0 share of whole-history income | earlier periods vs P0 (P1,P2,P3,P4) | flag (any earlier < 25% of P0) |
|---|---|---|---|---|---|---|---|---|---|
| Asia | AS-NR7 | +61.7k / 11.2k | +2.1k / 13.9k | +5.1k / 7.9k | +21.1k / 5.2k | +12.7k / 5.5k | 50% | [0.03, 0.08, 0.34, 0.21] | **FLAG** |
| Asia | AS-RSI | +37.5k / 2.2k | -2.8k / 8.1k | +3.8k / 9.2k | +2.5k / 4.9k | +4.9k / 9.7k | 71% | [-0.07, 0.1, 0.07, 0.13] | **FLAG** |
| Asia | AS-PNF | +39.1k / 8.8k | +43.3k / 6.0k | +15.4k / 8.4k | +13.5k / 8.3k | +3.9k / 8.9k | 31% | [1.11, 0.39, 0.34, 0.1] | **FLAG** |
| NY AM | NY-FIB | +56.4k / 15.9k | +54.6k / 14.5k | +28.7k / 16.9k | +63.8k / 12.1k | +32.1k / 13.2k | 23% | [0.97, 0.51, 1.13, 0.57] |  |
| NY AM | NY-VA | +35.2k / 11.9k | +1.4k / 20.8k | -7.4k / 23.7k | +14.1k / 10.3k | -14.1k / 20.6k | 76% | [0.04, -0.21, 0.4, -0.4] | **FLAG** |
| NY AM | NY-NODE | +81.5k / 9.5k | -18.3k / 34.6k | +15.2k / 20.1k | +10.6k / 10.5k | +23.5k / 11.1k | 65% | [-0.22, 0.19, 0.13, 0.29] | **FLAG** |
| NY AM | NY-OFI | +29.3k / 8.8k | +8.4k / 40.4k | +32.8k / 5.6k | +24.1k / 12.5k | +38.0k / 8.1k | 19% | [0.29, 1.12, 0.82, 1.3] |  |
| London | MF1 | +13.8k / 4.4k | +17.1k / 5.0k | -6.8k / 11.1k | -2.7k / 10.2k | +4.6k / 6.1k | 39% | [1.24, -0.5, -0.19, 0.34] | **FLAG** |
| London | MF2 | +26.0k / 7.1k | +12.7k / 10.9k | +5.2k / 14.5k | -4.3k / 26.1k | +10.4k / 11.5k | 50% | [0.49, 0.2, -0.17, 0.4] | **FLAG** |
| London | MF3 | +17.0k / 19.4k | -33.3k / 33.3k | +12.5k / 9.1k | +22.7k / 16.8k | -24.4k / 28.6k | n/a (history net <= 0) | [-1.97, 0.74, 1.34, -1.44] | **FLAG** |
| NY PM | MF2 | +38.9k / 14.6k | +12.8k / 15.2k | +1.5k / 11.4k | +27.9k / 7.7k | +12.7k / 9.0k | 30% | [0.33, 0.04, 0.72, 0.33] | **FLAG** |
| NY PM | MF3 | +22.6k / 4.5k | +3.8k / 9.3k | +10.9k / 6.7k | +19.7k / 5.1k | +21.3k / 7.3k | 21% | [0.17, 0.48, 0.87, 0.94] | **FLAG** |
| IR NY09 | RPL | +6.6k / 0.8k | +8.6k / 1.3k | +1.5k / 2.6k | -0.0k / 4.3k | +7.6k / 1.6k | 19% | [1.3, 0.22, -0.0, 1.15] | **FLAG** |
| IR NY06-D | RPL | +3.8k / 0.0k | +2.0k / 1.0k | +4.8k / 0.4k | +3.6k / 0.8k | +2.8k / 1.8k | 16% | [0.53, 1.27, 0.95, 0.74] |  |
| IR AS02 | RPL | +2.9k / 2.9k | +3.5k / 1.6k | +2.9k / 0.8k | +5.0k / 1.2k | +0.7k / 3.0k | 16% | [1.21, 1.02, 1.76, 0.25] |  |
| IR NP01 | RPL | +2.7k / 0.0k | +1.1k / 1.2k | +2.0k / 0.5k | +2.0k / 0.8k | +1.9k / 1.4k | 18% | [0.42, 0.74, 0.75, 0.72] |  |

## 3. Per-lot table: live Asia books vs the top 20 corrected both-sided passers + KO packs (exact, 1 lot)
| book (1 lot, exact) | P0 net | P1 | P2 | P3 | P4 | max DD (all) | R/DD (all) | worst week | trades / session (P0-P2) | long share | Q Aug-Oct 2023 | Q Jan-Mar 2025 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| LIVE AS-NR7 (per lot, as built layers) | +61.7k | +2.1k | +5.1k | +21.1k | +12.7k | 13.9k | 8.9 | -6.6k | 2.9 | 51% | +9.0k | +0.7k |
| LIVE AS-RSI (per lot, as built layers) | +37.5k | -2.8k | +3.8k | +2.5k | +4.9k | 12.0k | 4.4 | -3.8k | 0.9 | 56% | -2.5k | -1.4k |
| LIVE AS-PNF (per lot, as built layers) | +39.1k | +43.3k | +15.4k | +13.5k | +3.9k | 9.4k | 13.3 | -5.3k | 2.3 | 52% | +4.1k | -1.5k |
| RDO1 rng_20 | +30.5k | +43.0k | +19.6k | -0.6k | -3.7k | 26.9k | 3.6 | -8.1k | 2.1 | 49% | +1.5k | -9.9k |
| RDO2 tm240 (exact-positive) | +40.8k | +24.6k | +9.1k | +2.3k | +5.2k | 20.5k | 4.3 | -4.5k | 1.5 | 53% | -2.6k | -7.8k |
| RDO3 time_s_5 | +18.5k | +21.7k | +12.0k | -0.7k | +17.2k | 16.2k | 4.8 | -6.0k | 1.9 | 54% | -1.1k | -1.4k |
| RDO4 tm30 (exact-positive) | +34.9k | +38.2k | +19.4k | +4.7k | +30.5k | 17.8k | 8.7 | -6.4k | 1.6 | 52% | +0.2k | +7.9k |
| RDO5 tm15 (exact-positive) | +13.6k | +18.5k | +10.8k | +12.6k | +6.2k | 10.0k | 7.0 | -3.8k | 1.4 | 55% | +3.6k | +8.6k |
| RDO6 wrenko_10 (exact-positive) | +35.5k | +20.7k | +15.8k | +19.6k | +11.9k | 11.4k | 10.8 | -7.8k | 2.4 | 50% | +7.0k | +11.4k |
| RDO7 pasl_10 | +5.2k | +9.9k | +4.3k | -2.8k | -9.2k | 27.5k | -0.1 | -3.8k | 2.2 | 55% | -5.3k | -3.8k |
| RDO8 dchg_10 | +8.8k | +19.6k | +4.0k | -0.6k | -7.8k | 15.8k | 1.3 | -4.9k | 2.1 | 56% | -2.2k | +0.1k |
| RDO9 renko_10 (exact-positive) | +16.6k | +5.2k | +6.3k | +0.9k | +3.4k | 10.1k | 2.3 | -3.8k | 1.9 | 54% | -2.7k | +2.7k |
| RDO10 vol_500 | -0.3k | +3.9k | +5.7k | -6.7k | -0.2k | 13.3k | 0.2 | -2.8k | 1.5 | 58% | +0.6k | -2.4k |
| RDO11 dlt_100 | +5.5k | +12.5k | +9.4k | -3.2k | +5.0k | 7.4k | 4.5 | -2.8k | 2.1 | 53% | -1.6k | +5.9k |
| RDO12 dlt_100 (exact-positive) | +12.3k | +23.8k | +5.3k | +1.5k | +3.9k | 8.4k | 6.0 | -3.2k | 1.9 | 54% | -1.8k | +9.6k |
| RDO13 cusum_28 | +8.0k | +5.1k | +3.6k | +8.1k | -1.1k | 4.0k | 5.9 | -2.2k | 1.4 | 57% | -0.2k | +3.2k |
| RDO14 vol_500 | +14.8k | +22.7k | +11.7k | +4.0k | -5.7k | 26.7k | 1.8 | -5.8k | 3.3 | 51% | +0.7k | +5.3k |
| RDO15 vol_500 (exact-positive) | +32.5k | +23.2k | +9.3k | +11.1k | +11.6k | 9.0k | 10.6 | -4.9k | 1.4 | 51% | +0.7k | +1.1k |
| RDO16 time_s_5 (exact-positive) | +26.1k | +19.7k | +13.6k | +3.3k | +17.9k | 16.1k | 5.2 | -9.6k | 2.0 | 55% | -6.7k | -0.1k |
| RDO17 dol_350 (exact-positive) | +20.1k | +8.6k | +8.1k | +0.3k | +0.1k | 7.3k | 4.6 | -2.5k | 1.6 | 57% | -0.0k | +0.8k |
| RDO18 vol_2600 (exact-positive) | +12.8k | +13.3k | +7.0k | +6.9k | +9.8k | 6.3k | 7.7 | -2.0k | 1.8 | 53% | +0.4k | +2.2k |
| RDO19 pasl_10 | +10.3k | +10.1k | +5.3k | -8.4k | +3.9k | 12.6k | 2.1 | -3.0k | 2.0 | 53% | -1.6k | -4.1k |
| RDO20 tick_300 | +32.0k | +31.3k | +14.5k | -27.8k | +13.8k | 38.3k | 2.0 | -15.9k | 1.9 | 50% | +5.7k | -21.7k |
| RDO21 time_m_7 (exact-positive) | +24.4k | +21.7k | +19.7k | +6.2k | +13.2k | 11.8k | 7.8 | -5.7k | 1.3 | 54% | +1.3k | +5.0k |
| KO_PACK_1 BOTH25 wrenko_10 (stored frozen-scale set: STALE, EX_SCALEFIX corrected tape P0/P1/P2 = 34.3k/30.6k/25.4k) | +28.9k | +26.2k | +24.0k | +19.4k | +21.4k | 16.3k | 8.5 | -11.1k | 1.9 | 55% | +4.1k | +8.6k |
| KO_PACK_4 = BOTH8 tm30 = RDO4; KO_PACK_5 = BOTH19 time_m_7 = RDO21; KO_PACK_6 = BOTH1 tm240 = RDO2 (same cells, rows above) | | | | | | | | | | | | |

## 4. How they mix (four cells, top 10, top 20)
### 4. FOUR (RDO4 tm30 / RDO5 tm15 INV / RDO6 wrenko_10 / RDO1 rng_20)
| set | P0 net | P1 | P2 | P3 | P4 | ALL net | ALL maxDD | R/DD | worst wk | worst day | % wks + | wk Sharpe | P0 maxDD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RDO4 tm30 1 lot | +34.9k | +38.2k | +19.4k | +4.7k | +30.5k | +155.2k | 17.8k | 8.7 | -6.4k | -5.6k | 61% | 2.15 | 9.9k |
| RDO5 tm15 1 lot | +13.6k | +18.5k | +10.8k | +12.6k | +6.2k | +70.0k | 10.0k | 7.0 | -3.8k | -3.3k | 62% | 1.50 | 6.7k |
| RDO6 wrenko_10 1 lot | +35.5k | +20.7k | +15.8k | +19.6k | +11.9k | +122.3k | 11.4k | 10.8 | -7.8k | -5.9k | 59% | 1.94 | 11.4k |
| RDO1 rng_20 1 lot | +30.5k | +43.0k | +19.6k | -0.6k | -3.7k | +97.0k | 26.9k | 3.6 | -8.1k | -5.0k | 59% | 1.57 | 9.4k |
| MIX 4 cells, 1 lot each | +114.6k | +120.4k | +65.6k | +36.3k | +44.9k | +444.6k | 23.5k | 18.9 | -19.8k | -12.6k | 62% | 2.47 | 18.3k |
| MIX at 18 total lots (4.5 each) | +515.8k | +541.9k | +295.0k | +163.2k | +202.0k | +2000.6k | 105.6k | 18.9 | -89.2k | -56.7k | 62% | 2.47 | 82.2k |
| LIVE Asia trio as built (AS-NR7+RSI+PNF) | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +1070.3k | 51.1k | 20.9 | -36.5k | -17.6k | 61% | 2.40 | 31.3k |
| LIVE trio 6 lots each, per-lot basis | +829.9k | +255.9k | +145.7k | +222.5k | +129.1k | +1806.7k | 81.7k | 22.1 | -70.9k | -32.2k | 61% | 2.39 | 68.6k |

HEADLINE offset (ALL window, 1 lot each): SUM of own max DDs 66.1k vs MIX max DD 23.5k (offset 64%); mix R/DD 18.9 vs cells 8.7/7.0/10.8/3.6; mix net +444.6k. Per period SUM own DD -> MIX DD: P0 37.3k -> 18.3k; P1 32.7k -> 23.5k; P2 30.4k -> 21.1k; P3 49.6k -> 19.5k; P4 41.3k -> 21.7k

### 4. TOP10 one per bar row
| set | P0 net | P1 | P2 | P3 | P4 | ALL net | ALL maxDD | R/DD | worst wk | worst day | % wks + | wk Sharpe | P0 maxDD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RDO1 rng_20 1 lot | +30.5k | +43.0k | +19.6k | -0.6k | -3.7k | +97.0k | 26.9k | 3.6 | -8.1k | -5.0k | 59% | 1.57 | 9.4k |
| RDO2 tm240 1 lot | +40.8k | +24.6k | +9.1k | +2.3k | +5.2k | +89.0k | 20.5k | 4.3 | -4.5k | -2.1k | 55% | 1.75 | 5.7k |
| RDO3 time_s_5 1 lot | +18.5k | +21.7k | +12.0k | -0.7k | +17.2k | +77.4k | 16.2k | 4.8 | -6.0k | -3.7k | 58% | 1.44 | 9.6k |
| RDO4 tm30 1 lot | +34.9k | +38.2k | +19.4k | +4.7k | +30.5k | +155.2k | 17.8k | 8.7 | -6.4k | -5.6k | 61% | 2.15 | 9.9k |
| RDO5 tm15 1 lot | +13.6k | +18.5k | +10.8k | +12.6k | +6.2k | +70.0k | 10.0k | 7.0 | -3.8k | -3.3k | 62% | 1.50 | 6.7k |
| RDO6 wrenko_10 1 lot | +35.5k | +20.7k | +15.8k | +19.6k | +11.9k | +122.3k | 11.4k | 10.8 | -7.8k | -5.9k | 59% | 1.94 | 11.4k |
| RDO7 pasl_10 1 lot | +5.2k | +9.9k | +4.3k | -2.8k | -9.2k | -1.5k | 27.5k | -0.1 | -3.8k | -2.5k | 47% | -0.05 | 6.4k |
| RDO8 dchg_10 1 lot | +8.8k | +19.6k | +4.0k | -0.6k | -7.8k | +20.9k | 15.8k | 1.3 | -4.9k | -3.4k | 60% | 0.62 | 6.2k |
| RDO9 renko_10 1 lot | +16.6k | +5.2k | +6.3k | +0.9k | +3.4k | +23.0k | 10.1k | 2.3 | -3.8k | -2.0k | 53% | 0.89 | 5.1k |
| RDO10 vol_500 1 lot | -0.3k | +3.9k | +5.7k | -6.7k | -0.2k | +3.3k | 13.3k | 0.2 | -2.8k | -2.0k | 69% | 0.17 | 3.4k |
| MIX 10 cells, 1 lot each | +204.3k | +205.3k | +107.0k | +28.8k | +53.4k | +656.7k | 61.8k | 10.6 | -25.5k | -14.7k | 60% | 2.44 | 26.6k |
| MIX at 18 total lots (1.8 each) | +367.7k | +369.5k | +192.7k | +51.9k | +96.1k | +1182.1k | 111.3k | 10.6 | -45.9k | -26.4k | 60% | 2.44 | 47.9k |
| LIVE Asia trio as built (AS-NR7+RSI+PNF) | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +1070.3k | 51.1k | 20.9 | -36.5k | -17.6k | 61% | 2.40 | 31.3k |
| LIVE trio 6 lots each, per-lot basis | +829.9k | +255.9k | +145.7k | +222.5k | +129.1k | +1806.7k | 81.7k | 22.1 | -70.9k | -32.2k | 61% | 2.39 | 68.6k |

HEADLINE offset (ALL window, 1 lot each): SUM of own max DDs 169.5k vs MIX max DD 61.8k (offset 64%); mix R/DD 10.6 vs cells 3.6/4.3/4.8/8.7/7.0/10.8/-0.1/1.3/2.3/0.2; mix net +656.7k. Per period SUM own DD -> MIX DD: P0 73.8k -> 26.6k; P1 67.5k -> 36.6k; P2 62.9k -> 31.7k; P3 107.9k -> 39.1k; P4 90.5k -> 46.3k

### 4. TOP20 one per bar row
| set | P0 net | P1 | P2 | P3 | P4 | ALL net | ALL maxDD | R/DD | worst wk | worst day | % wks + | wk Sharpe | P0 maxDD |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RDO1 rng_20 1 lot | +30.5k | +43.0k | +19.6k | -0.6k | -3.7k | +97.0k | 26.9k | 3.6 | -8.1k | -5.0k | 59% | 1.57 | 9.4k |
| RDO2 tm240 1 lot | +40.8k | +24.6k | +9.1k | +2.3k | +5.2k | +89.0k | 20.5k | 4.3 | -4.5k | -2.1k | 55% | 1.75 | 5.7k |
| RDO3 time_s_5 1 lot | +18.5k | +21.7k | +12.0k | -0.7k | +17.2k | +77.4k | 16.2k | 4.8 | -6.0k | -3.7k | 58% | 1.44 | 9.6k |
| RDO4 tm30 1 lot | +34.9k | +38.2k | +19.4k | +4.7k | +30.5k | +155.2k | 17.8k | 8.7 | -6.4k | -5.6k | 61% | 2.15 | 9.9k |
| RDO5 tm15 1 lot | +13.6k | +18.5k | +10.8k | +12.6k | +6.2k | +70.0k | 10.0k | 7.0 | -3.8k | -3.3k | 62% | 1.50 | 6.7k |
| RDO6 wrenko_10 1 lot | +35.5k | +20.7k | +15.8k | +19.6k | +11.9k | +122.3k | 11.4k | 10.8 | -7.8k | -5.9k | 59% | 1.94 | 11.4k |
| RDO7 pasl_10 1 lot | +5.2k | +9.9k | +4.3k | -2.8k | -9.2k | -1.5k | 27.5k | -0.1 | -3.8k | -2.5k | 47% | -0.05 | 6.4k |
| RDO8 dchg_10 1 lot | +8.8k | +19.6k | +4.0k | -0.6k | -7.8k | +20.9k | 15.8k | 1.3 | -4.9k | -3.4k | 60% | 0.62 | 6.2k |
| RDO9 renko_10 1 lot | +16.6k | +5.2k | +6.3k | +0.9k | +3.4k | +23.0k | 10.1k | 2.3 | -3.8k | -2.0k | 53% | 0.89 | 5.1k |
| RDO10 vol_500 1 lot | -0.3k | +3.9k | +5.7k | -6.7k | -0.2k | +3.3k | 13.3k | 0.2 | -2.8k | -2.0k | 69% | 0.17 | 3.4k |
| RDO11 dlt_100 1 lot | +5.5k | +12.5k | +9.4k | -3.2k | +5.0k | +33.3k | 7.4k | 4.5 | -2.8k | -2.1k | 52% | 0.96 | 6.4k |
| RDO13 cusum_28 1 lot | +8.0k | +5.1k | +3.6k | +8.1k | -1.1k | +23.6k | 4.0k | 5.9 | -2.2k | -1.9k | 54% | 1.26 | 2.2k |
| RDO17 dol_350 1 lot | +20.1k | +8.6k | +8.1k | +0.3k | +0.1k | +33.7k | 7.3k | 4.6 | -2.5k | -2.5k | 53% | 1.32 | 4.0k |
| RDO18 vol_2600 1 lot | +12.8k | +13.3k | +7.0k | +6.9k | +9.8k | +49.0k | 6.3k | 7.7 | -2.0k | -1.2k | 57% | 1.67 | 5.8k |
| RDO20 tick_300 1 lot | +32.0k | +31.3k | +14.5k | -27.8k | +13.8k | +75.3k | 38.3k | 2.0 | -15.9k | -5.9k | 59% | 0.99 | 10.7k |
| RDO21 time_m_7 1 lot | +24.4k | +21.7k | +19.7k | +6.2k | +13.2k | +92.1k | 11.8k | 7.8 | -5.7k | -2.4k | 56% | 1.81 | 11.8k |
| RDO22 vsess_50 1 lot | +22.9k | +15.7k | +17.2k | +8.9k | +27.9k | +93.9k | 12.2k | 7.7 | -5.1k | -3.0k | 54% | 1.69 | 6.7k |
| RDO25 vsess_30 1 lot | +22.3k | +8.1k | +8.3k | +9.0k | +11.8k | +70.8k | 10.2k | 7.0 | -5.2k | -3.6k | 57% | 1.57 | 5.0k |
| RDO28 swing_atr_0.25 1 lot | +5.6k | +1.8k | +3.7k | -5.5k | +1.0k | +5.3k | 8.1k | 0.7 | -1.6k | -1.2k | 48% | 0.41 | 2.1k |
| RDO29 renko_40 1 lot | -4.3k | -0.9k | +5.6k | +2.0k | +1.0k | +6.9k | 14.7k | 0.5 | -2.6k | -2.3k | 45% | 0.24 | 8.0k |
| MIX 20 cells, 1 lot each | +353.7k | +322.2k | +204.2k | +33.7k | +136.0k | +1140.8k | 59.6k | 19.1 | -36.6k | -19.2k | 63% | 2.87 | 40.0k |
| MIX at 18 total lots (0.9 each) | +318.3k | +290.0k | +183.8k | +30.3k | +122.4k | +1026.7k | 53.6k | 19.1 | -33.0k | -17.3k | 63% | 2.87 | 36.0k |
| LIVE Asia trio as built (AS-NR7+RSI+PNF) | +455.0k | +166.4k | +131.1k | +79.0k | +77.1k | +1070.3k | 51.1k | 20.9 | -36.5k | -17.6k | 61% | 2.40 | 31.3k |
| LIVE trio 6 lots each, per-lot basis | +829.9k | +255.9k | +145.7k | +222.5k | +129.1k | +1806.7k | 81.7k | 22.1 | -70.9k | -32.2k | 61% | 2.39 | 68.6k |

HEADLINE offset (ALL window, 1 lot each): SUM of own max DDs 289.8k vs MIX max DD 59.6k (offset 79%); mix R/DD 19.1 vs cells 3.6/4.3/4.8/8.7/7.0/10.8/-0.1/1.3/2.3/0.2/4.5/5.9/4.6/7.7/2.0/7.8/7.7/7.0/0.7/0.5; mix net +1140.8k. Per period SUM own DD -> MIX DD: P0 136.4k -> 40.0k; P1 132.0k -> 45.6k; P2 115.5k -> 40.4k; P3 197.9k -> 53.3k; P4 145.6k -> 52.1k

### 4. Correlation DAILY P&L (exact, per lot, 2023-04..2026-10, Nov 2025 zeroed)
| | RDO4 tm30 | RDO5 tm15 | RDO6 wrenko_10 | RDO1 rng_20 | AS-NR7 | AS-RSI | AS-PNF |
|---|---|---|---|---|---|---|---|
| RDO4 tm30 | 1.00 | 0.31 | 0.45 | 0.35 | 0.22 | 0.17 | 0.19 |
| RDO5 tm15 | 0.31 | 1.00 | 0.36 | 0.23 | 0.20 | 0.18 | 0.29 |
| RDO6 wrenko_10 | 0.45 | 0.36 | 1.00 | 0.35 | 0.25 | 0.23 | 0.19 |
| RDO1 rng_20 | 0.35 | 0.23 | 0.35 | 1.00 | 0.11 | 0.17 | 0.29 |
| AS-NR7 | 0.22 | 0.20 | 0.25 | 0.11 | 1.00 | 0.13 | 0.22 |
| AS-RSI | 0.17 | 0.18 | 0.23 | 0.17 | 0.13 | 1.00 | 0.22 |
| AS-PNF | 0.19 | 0.29 | 0.19 | 0.29 | 0.22 | 0.22 | 1.00 |

### 4. Correlation WEEKLY P&L (exact, per lot, 2023-04..2026-10, Nov 2025 zeroed)
| | RDO4 tm30 | RDO5 tm15 | RDO6 wrenko_10 | RDO1 rng_20 | AS-NR7 | AS-RSI | AS-PNF |
|---|---|---|---|---|---|---|---|
| RDO4 tm30 | 1.00 | 0.33 | 0.51 | 0.40 | 0.10 | 0.14 | 0.14 |
| RDO5 tm15 | 0.33 | 1.00 | 0.32 | 0.26 | 0.15 | 0.12 | 0.34 |
| RDO6 wrenko_10 | 0.51 | 0.32 | 1.00 | 0.41 | 0.13 | 0.34 | 0.25 |
| RDO1 rng_20 | 0.40 | 0.26 | 0.41 | 1.00 | 0.09 | 0.28 | 0.29 |
| AS-NR7 | 0.10 | 0.15 | 0.13 | 0.09 | 1.00 | 0.15 | 0.29 |
| AS-RSI | 0.14 | 0.12 | 0.34 | 0.28 | 0.15 | 1.00 | 0.26 |
| AS-PNF | 0.14 | 0.34 | 0.25 | 0.29 | 0.29 | 0.26 | 1.00 |

### 4. Worst 20 days of each cell: share of those days on which each other cell / live book made money, and the mean of the others on those days (per lot, daily)
| cell | RDO4 tm30 | RDO5 tm15 | RDO6 wrenko_10 | RDO1 rng_20 | AS-NR7 | AS-RSI | AS-PNF |
|---|---|---|---|---|---|---|---|
| RDO4 tm30 (worst 20 sum -62.2k) | - | 20% (-0.4k) | 20% (-1.7k) | 30% (-0.2k) | 30% (-0.9k) | 50% (+0.2k) | 55% (+0.4k) |
| RDO5 tm15 (worst 20 sum -37.2k) | 25% (-0.7k) | - | 25% (-0.7k) | 15% (-0.4k) | 40% (-0.4k) | 35% (-0.2k) | 50% (-0.3k) |
| RDO6 wrenko_10 (worst 20 sum -77.2k) | 15% (-1.8k) | 30% (-0.2k) | - | 25% (-0.4k) | 40% (+0.1k) | 45% (+0.1k) | 40% (+0.3k) |
| RDO1 rng_20 (worst 20 sum -55.0k) | 15% (-1.1k) | 40% (-0.2k) | 40% (-1.2k) | - | 45% (-0.2k) | 35% (-0.1k) | 40% (-0.5k) |

### 4. Open-position overlap (1 lot per cell trade, exact entry/exit times; time-weighted over the time at least one position is open)
| set | peak open lots | 95th pct open lots | share of open time with >= 2 lots |
|---|---|---|---|
| FOUR | 4 | 4 | 83% |
| TOP10 | 10 | 7 | 90% |
| TOP20 | 17 | 12 | 95% |

## 5. Replacement at equal lots, all-new / mixed lineups, walk-forward, frontier
### Equal-lot replacement: candidate x 6 lots (linear from the 1-lot exact run) in place of one live Asia book as built (AS-NR7 / RSI / PNF), other two as built
| scope | swap out | cells (of 14 exact-positive) with higher income AND lower max DD, L3M / L6M / 2026 / ALL / foldA / foldB | best cell by L6M income-change (cell: change in income, change in max DD, in L6M and ALL) |
|---|---|---|---|
| Asia | AS-NR7 | 0 / 0 / 1 / 0 / 0 / 0 | RDO2 tm240: L6M +28.0k / +10.0k, ALL +131.9k / +113.6k |
| Asia | AS-RSI | 1 / 0 / 0 / 0 / 0 / 0 | RDO2 tm240: L6M +113.0k / +10.8k, ALL +334.5k / +46.8k |
| Asia | AS-PNF | 3 / 2 / 0 / 0 / 0 / 0 | RDO2 tm240: L6M +121.3k / +4.8k, ALL +65.4k / +65.0k |
| joint | AS-NR7 | 3 / 0 / 2 / 0 / 0 / 2 | RDO2 tm240: L6M +28.0k / +6.4k, ALL +131.9k / +19.7k |
| joint | AS-RSI | 2 / 2 / 2 / 1 / 0 / 2 | RDO2 tm240: L6M +113.0k / +4.4k, ALL +334.5k / +9.4k |
| joint | AS-PNF | 2 / 2 / 0 / 0 / 0 / 0 | RDO2 tm240: L6M +121.3k / +0.8k, ALL +65.4k / +32.2k |

Live baseline (as built) income / maxDD / worst week: Asia +82.4k / 31.3k / -14.2k | +443.4k / 31.3k / -14.2k | +596.6k / 40.8k / -33.5k | +1070.3k / 51.1k / -36.5k | +398.8k / 51.1k / -36.5k | +671.5k / 40.8k / -33.5k ;;; joint +565.4k / 53.5k / -31.5k | +1731.2k / 53.5k / -31.5k | +1978.7k / 98.3k / -56.4k | +4578.9k / 98.3k / -56.4k | +2171.5k / 83.8k / -54.9k | +2407.4k / 98.3k / -56.4k

### The four named cells at 6 lots, one swap at a time
| cell x 6 lots replaces | scope | L3M inc/DD/ww | L6M | 2026 | ALL | foldA | foldB |
|---|---|---|---|---|---|---|---|
| RDO4 tm30 replaces AS-NR7 | Asia | +113.0k / 41.8k / -25.7k | +471.3k / 41.8k / -25.7k | +831.9k / 57.1k / -30.6k | +1599.3k / 99.3k / -36.8k | +689.4k / 99.3k / -36.8k | +909.9k / 57.1k / -30.6k |
| RDO4 tm30 replaces AS-NR7 | joint | +596.0k / 61.8k / -29.3k | +1759.0k / 61.8k / -29.3k | +2214.0k / 92.5k / -50.4k | +5107.9k / 130.9k / -67.8k | +2462.1k / 130.9k / -67.8k | +2645.8k / 92.5k / -50.4k |
| RDO4 tm30 replaces AS-RSI | Asia | +48.9k / 41.9k / -22.6k | +556.3k / 41.9k / -23.1k | +910.4k / 55.5k / -28.2k | +1801.9k / 87.4k / -41.0k | +803.0k / 87.4k / -41.0k | +998.9k / 55.5k / -28.2k |
| RDO4 tm30 replaces AS-RSI | joint | +531.8k / 59.8k / -31.2k | +1844.0k / 59.8k / -31.2k | +2292.5k / 100.4k / -48.1k | +5310.5k / 104.5k / -48.9k | +2575.7k / 104.5k / -47.8k | +2734.9k / 100.4k / -48.9k |
| RDO4 tm30 replaces AS-PNF | Asia | +72.5k / 39.9k / -20.9k | +564.6k / 39.9k / -20.9k | +766.5k / 60.4k / -29.0k | +1532.8k / 84.8k / -34.3k | +713.9k / 84.8k / -34.3k | +819.0k / 60.4k / -29.0k |
| RDO4 tm30 replaces AS-PNF | joint | +555.5k / 56.2k / -28.3k | +1852.3k / 56.2k / -28.3k | +2148.6k / 126.1k / -48.9k | +5041.5k / 126.1k / -50.3k | +2486.6k / 112.9k / -50.3k | +2554.9k / 126.1k / -48.9k |
| RDO5 tm15 replaces AS-NR7 | Asia | +94.3k / 41.6k / -21.5k | +300.2k / 41.6k / -26.1k | +543.9k / 54.3k / -26.1k | +1088.3k / 87.8k / -45.6k | +447.4k / 87.8k / -45.6k | +640.8k / 54.3k / -26.1k |
| RDO5 tm15 replaces AS-NR7 | joint | +577.3k / 59.0k / -36.1k | +1588.0k / 59.0k / -36.1k | +1926.0k / 111.2k / -45.0k | +4596.9k / 111.2k / -64.0k | +2220.1k / 101.8k / -64.0k | +2376.8k / 111.2k / -45.0k |
| RDO5 tm15 replaces AS-RSI | Asia | +30.1k / 43.6k / -23.4k | +385.2k / 43.6k / -24.9k | +622.4k / 50.3k / -30.8k | +1290.9k / 83.2k / -31.2k | +561.0k / 83.2k / -31.2k | +729.9k / 50.3k / -30.8k |
| RDO5 tm15 replaces AS-RSI | joint | +513.1k / 58.2k / -38.0k | +1673.0k / 58.2k / -38.0k | +2004.5k / 109.5k / -53.7k | +4799.5k / 109.5k / -70.8k | +2333.7k / 93.3k / -70.8k | +2465.8k / 109.5k / -53.7k |
| RDO5 tm15 replaces AS-PNF | Asia | +53.8k / 41.6k / -25.8k | +393.5k / 41.6k / -25.8k | +478.5k / 74.2k / -32.5k | +1021.8k / 74.2k / -32.5k | +471.8k / 64.0k / -29.3k | +549.9k / 74.2k / -32.5k |
| RDO5 tm15 replaces AS-PNF | joint | +536.8k / 57.2k / -35.1k | +1681.3k / 57.2k / -35.1k | +1860.6k / 124.0k / -47.0k | +4530.4k / 124.0k / -73.8k | +2244.5k / 95.7k / -73.8k | +2285.8k / 124.0k / -47.0k |
| RDO6 wrenko_10 replaces AS-NR7 | Asia | +120.0k / 83.1k / -34.1k | +434.0k / 83.1k / -34.1k | +742.4k / 83.1k / -39.1k | +1402.2k / 83.1k / -54.3k | +565.7k / 82.5k / -54.3k | +836.5k / 83.1k / -39.1k |
| RDO6 wrenko_10 replaces AS-NR7 | joint | +603.0k / 74.5k / -49.4k | +1721.8k / 74.5k / -49.4k | +2124.6k / 110.6k / -59.0k | +4910.8k / 110.6k / -62.2k | +2338.4k / 96.1k / -62.2k | +2572.4k / 110.6k / -59.0k |
| RDO6 wrenko_10 replaces AS-RSI | Asia | +55.8k / 91.8k / -32.0k | +519.1k / 91.8k / -32.0k | +820.9k / 91.8k / -36.7k | +1604.8k / 91.8k / -55.5k | +679.2k / 66.6k / -55.5k | +925.5k / 91.8k / -41.2k |
| RDO6 wrenko_10 replaces AS-RSI | joint | +538.8k / 72.5k / -51.3k | +1806.8k / 72.5k / -51.3k | +2203.1k / 110.0k / -56.6k | +5113.4k / 110.0k / -65.6k | +2451.9k / 98.0k / -65.6k | +2661.5k / 110.0k / -56.6k |
| RDO6 wrenko_10 replaces AS-PNF | Asia | +79.5k / 65.3k / -29.0k | +527.3k / 65.3k / -29.0k | +677.0k / 85.3k / -37.6k | +1335.7k / 85.3k / -47.2k | +590.1k / 82.8k / -47.2k | +745.6k / 85.3k / -37.6k |
| RDO6 wrenko_10 replaces AS-PNF | joint | +562.5k / 68.9k / -48.3k | +1815.1k / 68.9k / -48.3k | +2059.2k / 132.8k / -57.4k | +4844.3k / 135.4k / -67.1k | +2362.8k / 93.3k / -67.1k | +2481.5k / 135.4k / -57.4k |
| RDO1 rng_20 replaces AS-NR7 | Asia | +116.5k / 80.0k / -43.0k | +404.9k / 80.0k / -43.0k | +846.0k / 80.0k / -43.0k | +1250.2k / 215.3k / -70.9k | +352.8k / 215.3k / -70.9k | +897.4k / 80.0k / -43.0k |
| RDO1 rng_20 replaces AS-NR7 | joint | +599.5k / 72.4k / -45.6k | +1692.7k / 72.4k / -45.6k | +2228.2k / 93.6k / -60.4k | +4758.8k / 149.7k / -78.7k | +2125.5k / 149.7k / -78.7k | +2633.4k / 93.6k / -60.4k |
| RDO1 rng_20 replaces AS-RSI | Asia | +52.4k / 69.5k / -28.2k | +489.9k / 69.5k / -28.2k | +924.5k / 69.5k / -28.2k | +1452.8k / 144.8k / -72.0k | +466.3k / 144.8k / -72.0k | +986.5k / 69.5k / -28.2k |
| RDO1 rng_20 replaces AS-RSI | joint | +535.3k / 70.3k / -47.5k | +1777.7k / 70.3k / -47.5k | +2306.7k / 96.9k / -47.5k | +4961.4k / 121.6k / -79.8k | +2239.0k / 121.6k / -79.8k | +2722.4k / 96.9k / -47.5k |
| RDO1 rng_20 replaces AS-PNF | Asia | +76.0k / 49.2k / -25.3k | +498.2k / 49.2k / -25.3k | +780.6k / 64.8k / -25.3k | +1183.7k / 151.1k / -63.7k | +377.2k / 151.1k / -63.7k | +806.5k / 64.8k / -25.3k |
| RDO1 rng_20 replaces AS-PNF | joint | +559.0k / 66.7k / -44.6k | +1786.0k / 66.7k / -44.6k | +2162.8k / 139.0k / -55.4k | +4692.4k / 139.0k / -71.5k | +2149.9k / 132.2k / -71.5k | +2542.4k / 139.0k / -55.4k |

### WALK-FORWARD half-year lineups (pick on data to the cut by prior-blocks filter [every earlier 6-month block > 0 and >= 60% of the last] + recents rank [last-6m net / max DD to cut], trade the next 6 months; pool = the 14 exact-positive cells, one per bar row; >= 1 fade (INV) cell: RDO5 or RDO17)
| N | weights | cut (pick on data to) | lineup picked (fade cell in every set) | filter | OOS net / maxDD / worst wk (18 lots, linear) | live trio as built same OOS | live trio 6 lots each (per lot) | random lineups same N median R/DD; share of random >= pick (R/DD) | tape of pick | shifted-null median net / DD (n shifts) |
|---|---|---|---|---|---|---|---|---|---|---|
| 3 | eq | 2025-05-13 | RDO4 tm30; RDO17 dol_350; RDO30 tick_300 | filter (1 pass) | +246.5k / 161.7k / -51.2k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | 3.2; 95% | +296.0k / 158.4k / -53.6k | +12.9k / 95.1k (21) |
| 3 | eq | 2025-11-13 | RDO5 tm15; RDO6 wrenko_10; RDO21 time_m_7 | filter (54 pass) | +365.3k / 92.1k / -72.4k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | 4.0; 55% | +431.5k / 138.8k / -99.2k | +163.6k / 120.8k (21) |
| 3 | eq | 2026-05-13 | RDO5 tm15; RDO6 wrenko_10; RDO22 vsess_50 | filter (15 pass) | +432.4k / 87.8k / -54.6k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | 6.5; 84% | +586.3k / 130.9k / -53.1k | +135.0k / 157.5k (21) |
| 3 | invdd | 2025-05-13 | RDO5 tm15; RDO6 wrenko_10; RDO25 vsess_30 | no-fil (144 pass) | +204.3k / 92.9k / -40.2k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | 3.3; 88% | +218.9k / 92.0k / -41.6k | -43.9k / 128.0k (21) |
| 3 | invdd | 2025-11-13 | RDO4 tm30; RDO5 tm15; RDO6 wrenko_10 | filter (49 pass) | +427.3k / 115.6k / -96.0k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | 4.1; 69% | +448.4k / 200.1k / -134.0k | +219.6k / 126.7k (21) |
| 3 | invdd | 2026-05-13 | RDO5 tm15; RDO6 wrenko_10; RDO22 vsess_50 | filter (9 pass) | +426.0k / 86.4k / -53.1k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | 5.9; 70% | +588.0k / 130.0k / -50.6k | +148.0k / 154.4k (21) |
| 4 | eq | 2025-05-13 | RDO4 tm30; RDO17 dol_350; RDO25 vsess_30; RDO30 tick_300 | filter (1 pass) | +222.0k / 141.1k / -45.2k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | 3.4; 97% | +256.7k / 135.3k / -49.0k | +20.3k / 95.4k (21) |
| 4 | eq | 2025-11-13 | RDO4 tm30; RDO5 tm15; RDO6 wrenko_10; RDO21 time_m_7 | filter (229 pass) | +446.1k / 93.2k / -82.9k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | 4.2; 30% | +479.7k / 155.8k / -111.4k | +183.8k / 115.7k (21) |
| 4 | eq | 2026-05-13 | RDO5 tm15; RDO6 wrenko_10; RDO21 time_m_7; RDO22 vsess_50 | filter (42 pass) | +434.3k / 74.8k / -51.7k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | 7.1; 75% | +579.9k / 91.8k / -43.0k | +132.1k / 125.9k (21) |
| 4 | invdd | 2025-05-13 | RDO4 tm30; RDO5 tm15; RDO6 wrenko_10; RDO25 vsess_30 | no-fil (506 pass) | +226.2k / 79.5k / -42.4k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | 3.8; 80% | +260.9k / 70.6k / -39.8k | -21.1k / 104.6k (21) |
| 4 | invdd | 2025-11-13 | RDO4 tm30; RDO5 tm15; RDO6 wrenko_10; RDO21 time_m_7 | filter (180 pass) | +414.2k / 82.4k / -73.5k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | 4.9; 49% | +465.5k / 133.0k / -98.2k | +150.7k / 114.7k (21) |
| 4 | invdd | 2026-05-13 | RDO5 tm15; RDO6 wrenko_10; RDO21 time_m_7; RDO25 vsess_30 | filter (32 pass) | +427.6k / 61.4k / -34.5k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | 6.7; 46% | +523.7k / 80.9k / -30.0k | +107.7k / 107.5k (21) |
| 5 | eq | 2025-05-13 | RDO5 tm15; RDO6 wrenko_10; RDO9 renko_10; RDO21 time_m_7; RDO30 tick_300 | no-fil (1210 pass) | +238.7k / 47.4k / -32.6k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | 3.8; 23% | +267.9k / 44.5k / -31.5k | -2.7k / 79.9k (21) |
| 5 | eq | 2025-11-13 | RDO2 tm240; RDO4 tm30; RDO5 tm15; RDO6 wrenko_10; RDO21 time_m_7 | filter (554 pass) | +445.4k / 98.1k / -71.8k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | 4.4; 46% | +488.0k / 152.0k / -91.9k | +147.1k / 113.5k (21) |
| 5 | eq | 2026-05-13 | RDO5 tm15; RDO6 wrenko_10; RDO18 vol_2600; RDO21 time_m_7; RDO25 vsess_30 | filter (72 pass) | +391.4k / 43.8k / -25.0k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | 7.2; 20% | +460.9k / 67.1k / -21.1k | +105.0k / 95.6k (21) |
| 5 | invdd | 2025-05-13 | RDO5 tm15; RDO6 wrenko_10; RDO18 vol_2600; RDO25 vsess_30; RDO30 tick_300 | no-fil (1210 pass) | +185.7k / 66.0k / -29.0k | +131.1k / 40.2k / -33.0k | +145.7k / 78.3k / -48.2k | 4.2; 81% | +194.2k / 70.1k / -30.8k | -47.1k / 93.2k (21) |
| 5 | invdd | 2025-11-13 | RDO4 tm30; RDO5 tm15; RDO6 wrenko_10; RDO21 time_m_7; RDO22 vsess_50 | filter (494 pass) | +391.4k / 78.8k / -56.9k | +166.4k / 40.8k / -33.5k | +255.9k / 79.6k / -70.9k | 5.4; 58% | +448.8k / 123.0k / -78.9k | +119.9k / 103.3k (21) |
| 5 | invdd | 2026-05-13 | RDO5 tm15; RDO6 wrenko_10; RDO18 vol_2600; RDO21 time_m_7; RDO25 vsess_30 | filter (54 pass) | +374.5k / 50.7k / -21.9k | +455.0k / 31.3k / -14.2k | +829.9k / 68.6k / -32.5k | 7.5; 51% | +438.7k / 65.6k / -20.0k | +94.6k / 88.4k (21) |

WF 18 months stitched, N=3 eq: lineup net +1044.2k, worst block DD 161.7k, worst week -72.4k | live as built +752.5k, 40.8k, -33.5k | live 6 lots/each per-lot +1231.5k, 79.6k, -70.9k

WF 18 months stitched, N=3 invdd: lineup net +1057.5k, worst block DD 115.6k, worst week -96.0k | live as built +752.5k, 40.8k, -33.5k | live 6 lots/each per-lot +1231.5k, 79.6k, -70.9k

WF 18 months stitched, N=4 eq: lineup net +1102.4k, worst block DD 141.1k, worst week -82.9k | live as built +752.5k, 40.8k, -33.5k | live 6 lots/each per-lot +1231.5k, 79.6k, -70.9k

WF 18 months stitched, N=4 invdd: lineup net +1068.1k, worst block DD 82.4k, worst week -73.5k | live as built +752.5k, 40.8k, -33.5k | live 6 lots/each per-lot +1231.5k, 79.6k, -70.9k

WF 18 months stitched, N=5 eq: lineup net +1075.5k, worst block DD 98.1k, worst week -71.8k | live as built +752.5k, 40.8k, -33.5k | live 6 lots/each per-lot +1231.5k, 79.6k, -70.9k

WF 18 months stitched, N=5 invdd: lineup net +951.6k, worst block DD 78.8k, worst week -56.9k | live as built +752.5k, 40.8k, -33.5k | live 6 lots/each per-lot +1231.5k, 79.6k, -70.9k

### ALL-NEW Asia lineups at 18 total lots (in-sample pick incl. the periods the cells were chosen on; linear lots; Asia only)
| N | weights | lineup (in-sample pick to 2026-10-30) | vs live trio | Asia: L3M | L6M | 2026 | ALL | foldA | foldB |
|---|---|---|---|---|---|---|---|---|---|
| 3 | eq | RDO5 tm15 x6.0; RDO18 vol_2600 x6.0; RDO25 vsess_30 x6.0 [filter, 1 pass] | lineup | +139.8k / 33.5k / -11.6k | +274.7k / 38.9k / -28.8k | +472.0k / 69.5k / -29.2k | +1139.3k / 83.8k / -39.3k | +596.7k / 83.8k / -39.3k | +542.5k / 69.5k / -29.2k |
| 3 | invdd | RDO4 tm30 x3.3; RDO15 vol_500 x6.6; RDO17 dol_350 x8.1 [no-fil, 144 pass] | lineup | +131.6k / 64.5k / -42.1k | +537.9k / 64.5k / -42.1k | +866.7k / 64.5k / -42.1k | +1418.9k / 82.6k / -49.5k | +504.8k / 82.6k / -49.5k | +914.1k / 64.5k / -42.1k |
| 4 | eq | RDO4 tm30 x4.5; RDO15 vol_500 x4.5; RDO17 dol_350 x4.5; RDO21 time_m_7 x4.5 [no-fil, 506 pass] | lineup | +125.3k / 58.3k / -42.7k | +559.0k / 58.3k / -42.7k | +924.7k / 61.2k / -44.7k | +1696.4k / 65.6k / -50.6k | +717.2k / 65.6k / -50.6k | +979.3k / 61.2k / -44.7k |
| 4 | invdd | RDO4 tm30 x2.5; RDO12 dlt_100 x5.2; RDO17 dol_350 x6.0; RDO25 vsess_30 x4.3 [no-fil, 506 pass] | lineup | +178.1k / 32.2k / -12.4k | +412.9k / 32.6k / -15.5k | +682.5k / 49.2k / -27.0k | +1153.7k / 52.1k / -37.6k | +458.1k / 52.1k / -37.6k | +695.6k / 49.2k / -27.0k |
| 5 | eq | RDO2 tm240 x3.6; RDO4 tm30 x3.6; RDO15 vol_500 x3.6; RDO17 dol_350 x3.6; RDO21 time_m_7 x3.6 [no-fil, 1210 pass] | lineup | +157.0k / 65.2k / -50.2k | +588.4k / 65.2k / -50.2k | +962.5k / 65.2k / -50.2k | +1677.5k / 67.2k / -50.2k | +647.3k / 67.2k / -47.0k | +1030.3k / 65.2k / -50.2k |
| 5 | invdd | RDO2 tm240 x2.1; RDO4 tm30 x2.4; RDO9 renko_10 x4.2; RDO17 dol_350 x5.8; RDO21 time_m_7 x3.6 [no-fil, 1210 pass] | lineup | +169.5k / 41.3k / -23.2k | +469.8k / 41.3k / -31.8k | +749.6k / 41.3k / -31.8k | +1174.1k / 50.2k / -31.8k | +390.2k / 50.2k / -29.5k | +783.9k / 41.3k / -31.8k |
| - | - | LIVE trio as built | - | +82.4k / 31.3k / -14.2k | +443.4k / 31.3k / -14.2k | +596.6k / 40.8k / -33.5k | +1070.3k / 51.1k / -36.5k | +398.8k / 51.1k / -36.5k | +671.5k / 40.8k / -33.5k |
| - | - | LIVE trio 6 lots each (per lot) | - | +176.8k / 68.6k / -32.5k | +831.1k / 68.6k / -32.5k | +1098.2k / 79.6k / -70.9k | +1806.7k / 81.7k / -70.9k | +653.7k / 81.7k / -61.2k | +1153.0k / 79.6k / -70.9k |

### All-day joint (v47, Nov 2025 zeroed), Asia replaced by the lineup
| N | weights | joint (all-day) with Asia replaced by the lineup: L3M | L6M | 2026 | ALL | foldA | foldB |
|---|---|---|---|---|---|---|---|
| 3 | eq | +622.7k / 40.6k / -24.3k | +1562.5k / 60.8k / -24.3k | +1854.2k / 128.9k / -53.1k | +4647.9k / 128.9k / -72.5k | +2369.4k / 115.2k / -72.5k | +2278.4k / 128.9k / -53.1k |
| 3 | invdd | +614.5k / 63.7k / -25.2k | +1825.7k / 63.7k / -25.2k | +2248.9k / 115.2k / -49.7k | +4927.5k / 127.1k / -70.7k | +2277.5k / 127.1k / -70.7k | +2650.0k / 115.2k / -49.7k |
| 4 | eq | +608.2k / 71.4k / -34.5k | +1846.8k / 71.4k / -34.5k | +2306.9k / 107.3k / -64.5k | +5205.0k / 131.3k / -71.4k | +2489.9k / 131.3k / -71.4k | +2715.2k / 107.3k / -64.5k |
| 4 | invdd | +661.1k / 58.7k / -31.7k | +1700.7k / 58.7k / -31.7k | +2064.6k / 114.8k / -51.6k | +4662.3k / 123.5k / -69.5k | +2230.8k / 123.5k / -69.5k | +2431.5k / 114.8k / -51.6k |
| 5 | eq | +640.0k / 71.9k / -34.3k | +1876.1k / 71.9k / -34.3k | +2344.6k / 116.5k / -61.0k | +5186.2k / 122.7k / -70.5k | +2420.0k / 122.7k / -70.5k | +2766.2k / 116.5k / -61.0k |
| 5 | invdd | +652.5k / 64.2k / -34.8k | +1757.5k / 64.2k / -34.8k | +2131.7k / 105.7k / -34.8k | +4682.7k / 105.7k / -54.3k | +2162.9k / 99.9k / -54.3k | +2519.9k / 105.7k / -34.8k |
| live joint | - | +565.4k / 53.5k / -31.5k | +1731.2k / 53.5k / -31.5k | +1978.7k / 98.3k / -56.4k | +4578.9k / 98.3k / -56.4k | +2171.5k / 83.8k / -54.9k | +2407.4k / 98.3k / -56.4k |

### MIXED lineups: AS-PNF kept as built + best 2-4 knock-outs (12 lots) replacing AS-NR7 and AS-RSI (in-sample pick)
| N cells | weights | lineup (12 lots) + AS-PNF as built | Asia: L3M | L6M | 2026 | ALL | foldA | foldB |
|---|---|---|---|---|---|---|---|---|
| 2 | eq | RDO5 tm15 x6.0; RDO25 vsess_30 x6.0 [filter] | +157.9k / 43.0k / -25.2k | +310.9k / 43.0k / -29.8k | +573.4k / 56.2k / -29.8k | +1313.6k / 97.4k / -51.7k | +625.6k / 97.4k / -51.7k | +688.0k / 56.2k / -29.8k |
| 2 | invdd | RDO5 tm15 x6.1; RDO25 vsess_30 x5.9 [filter] | +157.0k / 42.9k / -25.1k | +310.3k / 42.9k / -30.0k | +573.4k / 56.0k / -30.0k | +1313.6k / 97.3k / -51.4k | +625.5k / 97.3k / -51.4k | +688.1k / 56.0k / -30.0k |
| 3 | eq | RDO5 tm15 x4.0; RDO18 vol_2600 x4.0; RDO25 vsess_30 x4.0 [filter] | +126.3k / 36.3k / -26.8k | +297.1k / 37.4k / -30.3k | +583.3k / 39.0k / -30.3k | +1228.1k / 83.1k / -41.6k | +552.3k / 83.1k / -41.6k | +675.8k / 39.0k / -30.3k |
| 3 | invdd | RDO4 tm30 x2.2; RDO15 vol_500 x4.4; RDO17 dol_350 x5.4 [no-fil] | +120.8k / 44.7k / -33.3k | +472.6k / 44.7k / -33.3k | +846.5k / 44.7k / -33.3k | +1414.5k / 87.9k / -48.4k | +491.0k / 87.9k / -48.4k | +923.5k / 44.7k / -33.3k |
| 4 | eq | RDO4 tm30 x3.0; RDO15 vol_500 x3.0; RDO17 dol_350 x3.0; RDO21 time_m_7 x3.0 [no-fil] | +116.6k / 49.2k / -33.6k | +486.6k / 49.2k / -33.6k | +885.1k / 49.2k / -33.6k | +1599.6k / 75.3k / -49.1k | +632.6k / 75.3k / -49.1k | +967.0k / 49.2k / -33.6k |
| 4 | invdd | RDO4 tm30 x1.6; RDO12 dlt_100 x3.5; RDO17 dol_350 x4.0; RDO25 vsess_30 x2.9 [no-fil] | +151.8k / 33.0k / -13.7k | +389.2k / 33.0k / -16.8k | +723.6k / 36.0k / -16.8k | +1237.7k / 61.9k / -40.5k | +459.9k / 61.9k / -40.5k | +777.8k / 36.0k / -16.8k |

### FRONTIER (all 3-6 cell sets from the 14 exact-positive cells, equal lots, 18 total, ALL window, linear lots)
| max DD budget (ALL, 18 lots) | best ALL income lineup (N cells, eq lots, any) | net / DD | L6M net / DD |
|---|---|---|---|
| 30k | none under this DD at 18 lots | | |
| 40k | none under this DD at 18 lots | | |
| 50k | RDO4 tm30; RDO9 renko_10; RDO12 dlt_100; RDO18 vol_2600; RDO21 time_m_7; RDO25 vsess_30 | +1322.4k / 49.7k | +407.5k / 43.7k |
| 60k | RDO4 tm30; RDO12 dlt_100; RDO15 vol_500; RDO18 vol_2600; RDO21 time_m_7; RDO25 vsess_30 | +1541.2k / 59.4k | +463.7k / 41.2k |
| 80k | RDO4 tm30; RDO6 wrenko_10; RDO18 vol_2600; RDO21 time_m_7; RDO22 vsess_50 | +1845.2k / 76.1k | +505.4k / 72.3k |
| live trio as built | - | +1070.3k / 51.1k | |
| live trio 6 lots each per lot | - | +1806.7k / 81.7k | |
min DD over all 6370 lineups (N=3..6, 18 lots): 45.7k with net +801.5k

## 6. Caveats
* Exact 1-lot runs scaled LINEARLY to 6 / 12 / 18 lots (fill slip, book walk and BookLock R at lots are not measured; mfq_inject twins prepared, not run). The live Asia books are compared as built (mean 3.2-3.7 lots per trade, layered) and per lot x 6; Josh's 'equal lots' needs the live build confirmed at 6 lots each.
* The cells were picked on P0..P2 (and exact-positive on P3/P4): every in-sample lineup number, and the walk-forward cuts before 2026-05 (the filter sees data the cells were selected on), are optimistic. Nov 2025 is missing everywhere. P0 is 5.5 months. Tape-vs-exact: lineup tables use exact; the shifted-null control uses tape series (null median shown beside the tape of the same pick).
* My per-lot live Asia numbers differ by 1-3k from the KNOCKOUT_TOP100 reference rows (AS-NR7 P1 2.1k vs 5.1k; day key). The pool for lineups is the 14 exact-positive cells (EX_RDO2 pos5), not a top 50 (only 30 corrected cells exist). Fade = the two INV cells RDO5, RDO17 only.
* Concern table: London and NY PM books are labelled MF1.. (names not mapped); 'flag' uses per-lot net, not as-built lots.
