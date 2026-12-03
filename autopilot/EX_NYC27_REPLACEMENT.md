# EX_NYC27_REPLACEMENT: is there a replacement for NYC27 from a family that holds? (EX-GATE, order 0722Z item 2; research only; tables first; first pass, linear screen)

LABELS: EXACT engine, size-neutral, 2023-09..2026-10, in-sample. v87 = TL3_EXS_SN1_AS84 + SN1_LO + TL3_EXF_R22_NY_joint_cap_SN (v84 NY + NME03 x2 + NMC10 x2 + NYC27 x3) + SN1_NP: +4,587k / DD 33.9k / score 135.5 (DD window 2026-02-16..19). B2 = the two-book row = the same without NYC27: NY AM set TL3_EXG_NY2_SN (R22 joint minus MF22, stack cap 28,800 x 26 / 22 = 34,036): +4,380k / DD 41.8k (window 2026-03-10..25) / worst week -35.3k / score 104.7 (the order says 45.2k from another build; mine is the exact set above). Candidates = every exact 1-lot TL3_HF_* set whose entries are NY AM (>= 70% of event times 09:30-12:00 ET, >= 36 months, 190 sets); each added at 1..6 lots to B2 (linear, exact 1-lot MF1 series); held-out (10 splits, score above B2), WF(a) equal-DD, nested single-cell (lots chosen on 3 training blocks, 2 test blocks, wins of 10).

## 1. Answer first
* NO NY AM CELL REPLACES NYC27 on this screen. The best single cell lifts B2 from 104.7 to 114.1 (NMU33 x6) and none brings the DD below 41.2k, against 33.9k with NYC27 (score 135.5). The best PAIR (NMB09 x4 + NMC05 x4, NMU03 x3 + NMU21 x2) reaches 121.6 / DD 41.2-41.3k. The two-book weights do not hold the DD either: NME03 x3 + NMC10 x2 108.6 / DD 42.1k; NME03 x2 + NMC10 x2 (B2) 104.7 / 41.8k; more NMC10 raises the DD (44.5k at x3).
* WHAT NYC27 DOES: it earns exactly in the weeks where the other NY AM books lose together. B2's five deepest drawdowns and NYC27 x3 inside them: 2026-03-10..25 (B2 DD 41.8k) NYC27 +19.6k; 2026-09-06..10 (40.8k) +11.7k (the week 2026-09-07/13: NY AM part -31.6k, NYC27 +21.0k); 2026-02-15..20 (35.3k) +13.8k; 2024-03-17..04-01 (33.3k) +1.7k; 2026-06-30..07-06 (32.8k) +1.2k. In v87 the same windows lose -22.3k / -29.1k / -21.6k instead of -41.8k / -40.8k / -35.3k. A replacement has to earn about +10-20k in each of the 2026-03, 2026-09 and 2026-02 windows (about 15k per lot-equivalent of NYC27 inside the row; as a standalone 1-lot set NYC27 earns only 6.7k there: the row's layers and stack interplay add to it).
* The nearest single cells inside those three windows (1-lot P&L, k): LAD3_pnf_14_3 +10.0 (Mar +4.5, Sep -2.4, Feb +7.9), NMB05 +7.5, NMD05 +7.1, NMU03 +6.9, PCA04_m2 +6.4, NYK4_L4_renko_14 +6.4 (+8.0 in Mar, +4.8 Sep, -6.4 Feb), NMU15 +6.3; none matches NYC27's 15.0 per lot in the row.
* Survivors for exact rows (held-out >= 8 and nested >= 7 of 10): see table 3: PCD03_m4 / m2 / m1 (stop 15 / target 40, the 3 bar rows of one cell: held-out 10 / 10, WF 71%, nested 10 / 10 and 8 / 10, +4,648k, DD 41.2k, score 112.8 at x6): a better score than B2 through income, not a DD cure. The order's remaining gates (neighbours, luck 'x k', drift percentile, own bracket + keys) were NOT run for any cell because none passes the first requirement (replace the DD effect).

## 2. Rows (v87 reference, B2, best replacements; recent windows first)
| row | income k | max DD k | worst week k | score | L13 k / DD | L26 k / DD |
|---|---|---|---|---|---|---|
| v87 = B2 + NYC27 x3 | 4,587 | 33.9 | -24.3 | 135.5 | 494 / 29.1 | 1,134 / 31.6 |
| B2 (two-book row, no third book) | 4,380 | 41.8 | -35.3 | 104.7 | 442 / 40.8 | 1,013 / 40.8 |
| B2 + NMU33 x6 | 4,699 | 41.2 | -32.8 | 114.1 | 472 / 40.9 | 1084 / 40.9 |
| B2 + NMU03 x3 | 4,732 | 41.7 | -37.4 | 113.4 | 505 / 38.0 | 1106 / 38.0 |
| B2 + PCD03_m4 x6 | 4,648 | 41.2 | -32.3 | 112.8 | 475 / 36.0 | 1069 / 36.0 |
| B2 + PCD03_m2 x6 | 4,643 | 41.2 | -32.3 | 112.7 | 472 / 36.0 | 1073 / 36.0 |
| B2 + PCD03_m1 x6 | 4,634 | 41.2 | -32.3 | 112.5 | 472 / 36.0 | 1073 / 36.0 |
| B2 + NMB09 x2 | 4,603 | 41.2 | -40.0 | 111.8 | 462 / 39.4 | 1064 / 39.4 |

## 3. Screen: best 12 singles by score and the ones that hold out (held-out of 10, WF(a) %, nested wins score / DD of 10)
| cell | stop | target | lots | income k | DD k | worst week k | score | held-out /10 | WF(a) % | nested score /10 | nested DD /10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| NMU33 | 15.0 | 120.0 | 6 | 4699 | 41.2 | -32.8 | 114.1 | 7 | 49 | 7 | 5 |
| NMU03 | 120.0 | 60.0 | 3 | 4732 | 41.7 | -37.4 | 113.4 | 5 | 54 | 5 | 4 |
| PCD03_m4 | 15.0 | 40.0 | 6 | 4648 | 41.2 | -32.3 | 112.8 | 10 | 71 | 10 | 8 |
| PCD03_m2 | 15.0 | 40.0 | 6 | 4643 | 41.2 | -32.3 | 112.7 | 10 | 71 | 10 | 8 |
| PCD03_m1 | 15.0 | 40.0 | 6 | 4634 | 41.2 | -32.3 | 112.5 | 10 | 68 | 10 | 8 |
| NMB09 | 60.0 | 60.0 | 2 | 4603 | 41.2 | -40.0 | 111.8 | 4 | 58 | 0 | 0 |
| NMC05 | 30.0 | 120.0 | 6 | 4667 | 41.8 | -32.3 | 111.5 | 6 | 51 | 6 | 5 |
| NMB06 | 30.0 | 60.0 | 3 | 4584 | 41.2 | -33.6 | 111.3 | 5 | 48 | 4 | 4 |
| NYC26 | 120.0 | 120.0 | 1 | 4567 | 41.3 | -37.9 | 110.5 | 5 | 55 | 1 | 1 |
| PCA04_p4 | 60.0 | 40.0 | 2 | 4551 | 41.2 | -28.2 | 110.5 | 8 | 55 | 7 | 3 |
| NYB11_tick_500 | 25.0 | 25.0 | 4 | 4538 | 41.2 | -40.9 | 110.2 | 4 | 42 | 0 | 0 |
| NYB12_tick_500 | 25.0 | 25.0 | 4 | 4540 | 41.2 | -40.9 | 110.2 | 4 | 43 | 0 | 0 |

Holding out (held-out >= 8 and nested score >= 7):
| cell | lots | income k | DD k | score | held-out | WF(a) | nested score | nested DD |
|---|---|---|---|---|---|---|---|---|
| PCD03_m4 | 6 | 4648 | 41.2 | 112.8 | 10 | 71 | 10 | 8 |
| PCD03_m2 | 6 | 4643 | 41.2 | 112.7 | 10 | 71 | 10 | 8 |
| PCD03_m1 | 6 | 4634 | 41.2 | 112.5 | 10 | 68 | 10 | 8 |
| PCA04_p4 | 2 | 4551 | 41.2 | 110.5 | 8 | 55 | 7 | 3 |
| NMU20 | 6 | 4763 | 43.9 | 108.4 | 9 | 51 | 9 | 2 |

## 4. Inside the episodes NYC27 offsets (1-lot P&L, k): top 10
| cell | 2026-03-10..25 | 2026-09-06..10 | 2026-02-15..20 | sum of the 3 | 5-period total |
|---|---|---|---|---|---|
| NYC27 (x3 in R22) | 6.5 | 3.9 | 4.6 | 15.0 | 69 |
| LAD3_pnf_14_3 | 4.5 | -2.4 | 7.9 | 10.0 | 106 |
| NMB05 | 4.8 | -2.1 | 4.8 | 7.5 | 85 |
| NMD05 | -0.7 | 1.0 | 6.8 | 7.1 | 76 |
| NMU03 | 1.2 | 0.9 | 4.8 | 6.9 | 117 |
| NYC27 | -0.1 | 1.0 | 5.7 | 6.7 | 65 |
| PCA04_m2 | 1.2 | 1.6 | 3.7 | 6.4 | 85 |
| PCA04_m1 | 1.2 | 1.6 | 3.7 | 6.4 | 89 |
| NYK4_L4_renko_14 | 8.0 | 4.8 | -6.4 | 6.4 | 300 |
| NMU15 | 4.8 | -0.7 | 2.3 | 6.3 | 90 |

## 5. Two-book weights (linear; B2 holds NME03 x2 + NMC10 x2)
| NME03 lots | NMC10 lots | income k | DD k | worst week k | score |
|---|---|---|---|---|---|
| 3 | 2 | 4574 | 42.1 | -40.2 | 108.6 |
| 3 | 3 | 4696 | 44.5 | -40.9 | 105.5 |
| 2 | 2 | 4380 | 41.8 | -35.3 | 104.7 |
| 2 | 3 | 4503 | 43.1 | -36.0 | 104.4 |
| 3 | 4 | 4819 | 46.9 | -41.5 | 102.7 |
| 2 | 4 | 4625 | 45.5 | -36.6 | 101.6 |

## 6. Caveats and what is NOT done
Linear screen on 1-lot standalone series (no layers, no stack cap): NYC27 itself is worth more inside the row (15.0k per lot in the three episodes vs 6.7k standalone), so a candidate with a standalone value near NYC27's can be better inside the row: EX-FIT exact rows decide. Not done: neighbours one step either side, luck 'x k on base', drift percentile, own bracket + keys for candidates (no candidate passes the replacement test, the gates were not spent on them); the NYK / NYT renko_14 families (L3-L6 lookback sets) have standalone totals of 270-1,025k per lot (multi-lot sets), their 1-lot meaning is unclear and I excluded them from the lots search by their score. Counter-trend classification: names only (INV / reject / fade), no labels for unnamed sets.
