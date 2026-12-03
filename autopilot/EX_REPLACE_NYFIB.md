# EX_REPLACE_NYFIB (EX-FIT, 3 Dec 2026; order 1336Z; research only)

**FIRST LINE: YES in-sample, NO as a validated row.** NY AM without NY-FIB CAN match v84's income within 3% at a lower whole-book max DD: row B0 (NY-FIB 0; NMC01 4 + NMA04 1 + NMA06 5 + NMD03 8 as v84 + NMC10 1 + NMU03 1 + NMB09 2 + PCD03_m4 3 + NYB14_renko_10 1): +3,831k (97.6% of v84's +3,925k) / DD 34.1k (v84 38.2k, -11%) / worst week -22.8k / score 112.3. CAVEAT: the cells and lots of B0 were SELECTED IN-SAMPLE (linear search over 10 cells to minimise DD at income >= 97%); EX-GATE finds no single B0 book clears the exact luck test (NMC10 x1 6 of 30, NMU03 22, NMB09 x2 22, PCD03_m4 x3 5, NYB14 22), and the nested held-out with the WHOLE selection redone inside the training blocks reads DD <= v84 in only 5/10 splits (mean test DD +9.2%, income >= 97% in 4/10, mean income -3.3%). Plain held-out of the fixed row 9/10 and 9/10, equal-DD WF (a) 46 / 38 / 52% (below 58%).
If no (validated): the books that DO clear luck (NME03, NMC10) cannot replace NY-FIB: NME03 1 + NMC10 4 (A0) +3,781k / DD 45.6k; NME03 2 + NMC10 2 (E0) +3,655k / DD 47.0k. Best income at DD <= 34k: A2 (NY-FIB 2 + NMC10 2) +3,742k (95.3%) / DD 33.9k. Best DD at income >= 97%: B0 34.1k (in-sample selection). With the Asia weights-down part (AS84_F2) the NY-FIB-kept rows reach 30.2k to 30.7k (NY-FIB x3 + F2: +3,736k / 30.7k / score 121.5).

Method: exact, size-neutral, caps lots-scaled (stream cap [72,000, 21,600] x L / 22, stack cap 28,800 x L / 22, L total NY AM lots; dcap on NMC01 and NY-FIB when present). Whole book = Asia v84 (TL3_EXS_SN1_AS84) + London d1 + NY PM SN1 + the NY AM set; '+ Asia F2' swaps AS84 for EX-NYPM's weights-down Asia set (MX02 2 / N0122 2 / MX16 6). v84 = +3,925k / DD 38.2k / ww -24.1k / L26 +860k (29.7k) / L13 +391k (29.7k) / score 102.8. Held-out plain = pick 3 of 5 blocks, read on 2 (score / DD of 10); WF (a) equal-DD, (b) plain, last 13 / last 26 / all. Table source autopilot/ex_fit_work/r60_wf.md.

## 1. NY-FIB's bill (v84 with NY-FIB at x lots, nothing else changed)
NY-FIB's own income +725k = 18% of v84; its P&L in the anatomy windows: the worst books in 6 of the ten deepest episodes (2025-03 -22.4k, 2025-07 -11.5k, 2026-09 -10.5k, 2024-06 -13.2k, 2023-12 -16.6k ...).
| NY-FIB | income | DD | held-out (score / DD) | WF (a) L13 / L26 / all | score |
|---|---|---|---|---|---|
| x4 (v84) | +3,925k | 38.2k | | | 102.8 |
| x3 | +3,812k | 36.4k | 7 / 9 | 38 / 54 / 55% | 104.7 |
| x2 | +3,562k | 33.7k | 4 / 9 | 31 / 38 / 54% | 105.8 |
| x1 | +3,450k | 32.7k | 4 / 9 | 23 / 38 / 54% | 105.4 |
| x0 | +3,200k | 40.3k | 1 / 6 | 15 / 27 / 40% | 79.4 |
Removing NY-FIB alone RAISES DD (40.3k): the other NY books lose their offset; cutting it to x1-x2 lowers DD (32.7k-33.7k) at 88-91% income.
## 2. Replacement rows (exact)
| row | income | DD | ww | score | held-out | WF (a) | WF (b) | L13 / L26 DD |
|---|---|---|---|---|---|---|---|---|
| A0 NY-FIB 0, NME03 1 + NMC10 4 | +3,781k | 45.6k | | 82.9 | 0 / 1 | 31 / 27 / 37% | 62 / 50 / 48% | |
| E0 NY-FIB 0, NME03 2 + NMC10 2 | +3,655k | 47.0k | | 77.7 | 2 / 4 | 31 / 31 / 48% | 62 / 54 / 48% | |
| B0 NY-FIB 0 + 5 cells (see top) | +3,831k | 34.1k | -22.8k | 112.3 | 9 / 9 | 46 / 38 / 52% | 69 / 62 / 55% | |
| B0 + Asia F2 | +3,754k | 36.4k | | 103.0 | 3 / 8 | 46 / 38 / 52% | | |
| C0 NY-FIB 0 + NME03 2 + NMU33 1 + NYB14 1 + NYC27 3 (NYC27 labelled) | +3,787k | 39.2k | | 96.6 | 5 / 6 | 62 / 65 / 58% | 77 / 65 / 54% | |
| A1 NY-FIB 1, NME03 1 + NMC10 2 | +3,852k | 38.9k | | 99.1 | 4 / 4 | 38 / 38 / 58% | | |
| A1 + Asia F2 | +3,775k | 36.9k | | 102.2 | 4 / 5 | 38 / 42 / 61% | | |
| B1 NY-FIB 1, NME03 1 + NMB02 1 + NMC05 3 + PCD03_m4 2 | +4,030k | 45.7k | | 88.2 | 5 / 4 | 31 / 38 / 55% | | |
| A2 NY-FIB 2, NMC10 2 | +3,742k | 33.9k | | 110.2 | 5 / 8 | 46 / 42 / 60% | 62 / 58 / 55% | |
The linear screen over-promised for every row except B0 (A0 linear DD 41.2k vs exact 45.6k; B1 linear 28.9k vs exact 45.7k; C0 linear 29.7k vs exact 39.2k): the layers re-order the episodes. Rows not landed at 15:30Z: B2, E2, C1n27, and my R58 variants (B0 without PCD03_m4, B0 without PCD03_m4 and NMC10, B0 + OFS1 x2 copied stream, B0 x2 / x3 / x5 ladder sets: 222 rows queued).
## 3. Nested, ladder, stack (pending)
- NESTED, whole selection of the cells redone inside training: 5/10 (above). Nested over the lots only: not run.
- B0 stack with OFS1 x2 (EX-GATE open-fail reversal) and with the Asia F2: '+ Asia F2' read above (36.4k, worse: the Asia cut and the B0 cut do not add; B0's DD episode moves). OFS1 stack set TL3_EXF_R58_NY_B0_OFS1_SN (the copied stream reverses v84's first-hour NY stop-outs, which with B0 no longer match B0's own stops: LABEL) pending.
- Ladder x2 / x3 / x5 of B0 with caps lots-scaled: TL3_EXF_R58_NY_B0x2 / x3 / x5_SN pending.
## 4. Build keys (B0, if it were adopted despite the caveat)
NY AM set TL3_EXF_R57_NY_B0_SN: streams NMC01 x4 (G keep=30% arm=80%), NMA04 x1 (G keep=85% arm=70%), NMA06 x5, NMD03 x8 as v84; ADDED NMC10 x1 (tag MF20), NMU03 x1 (MF21), NMB09 x2 (MF22), PCD03_m4 x3 (MF23), NYB14_renko_10 x1 (MF24), each ls_mgr sess NY, no profit key; NY-FIB removed; stack cap 28,800 x 21 / 22 = 27,491... as built (L = 4 + 1 + 5 + 8 + 1 + 1 + 2 + 3 + 1 = 26: stack cap 28,800 x 26 / 22 = 34,036, stream cap [72,000, 21,600] x 26 / 22); sizer thr 0.3 lo 0.5; c_gov skip after 2 same-side losses; day cap one full stop per day on NMC01 only.
