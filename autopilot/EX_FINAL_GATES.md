# EX_FINAL_GATES: gates on the new books of the final row (EX-GATE, order 3 Dec 02:06Z item 2; research only; tables first)

LABELS: TAPE estimator, 1 lot, fee $4.84/trade in, corrected scale, each book on its own session (Asia / London / NY AM), P0..P4 as KNOCKOUT (P0 2026-05-13..11-13 ... P4 2024-05-13..11-12), 5-period sums, ALL IN-SAMPLE. Not the exact engine (the exact sets of these books are in EX-FIT's final row).

## 1. (a) Date-shift luck test, 27 of 30 rule
Method: same pipeline as the population nulls (redo_bulk_l2x, HF_DAYSHIFT): the base-signal bars move by the shift (+-3, 5, 7 ... 31 calendar days = 30 shifted copies), the filters and the bracket are evaluated at the shifted bars inside the same session window; the real book must beat at least 27 of the 30 copies on its 5-period net. Shift 0 reproduces the real cell.
| book | session | row | bracket | real 5-period net $ | worst period $ | max period DD $ | periods + | real beats (of 30 shifts) on net / worst period / net per DD | shifted net median $ | 27 of 30 |
|---|---|---|---|---|---|---|---|---|---|---|
| BOTH14 | AS | cusum_28 | c_t8_s150_cd1 | 28097 | -11230 | 20573 | 4/5 | 30 / 13 / 27 | -8664 | PASS |
| LNG01 | LO | time_m_7 | e_t60_s60_T0_cd5 | 26898 | 585 | 14046 | 5/5 | 24 / 30 / 25 | 9680 | FAIL |
| LNF09 | LO | time_m_2 | e_t60_s30_T0_cd5 | 31876 | 4871 | 7708 | 5/5 | 30 / 30 / 30 | -5690 | PASS |
| LND07 | LO | tm10 | e_t120_s120_T60_cd5 | 182440 | 23953 | 19479 | 5/5 | 30 / 30 / 30 | -44971 | PASS |
| NME03 | NY | rng_56 | e_t120_s120_T60_cd5 | 227819 | 18927 | 20674 | 5/5 | 30 / 30 / 30 | 35436 | PASS |
| NMC10 | NY | renko_40 | e_t120_s120_T0_cd5 | 85276 | 5090 | 19309 | 5/5 | 29 / 29 / 28 | 13904 | PASS |
| NYC27 | NY | mrenko_20 | e_t60_s120_T60_cd5 | 75937 | -43406 | 51030 | 3/5 | 27 / 2 / 27 | 5207 | PASS |
| NMB02 | NY | tm30 | e_t60_s120_T60_cd5 | 106230 | 10112 | 18939 | 5/5 | 30 / 30 / 30 | 6152 | PASS |

Reading: PASS NME03, NMC10 (29 of 30), LNF09, LND07, NMB02 and BOTH14_cusum_28 on net; NYC27 passes at the limit (27 of 30 on net, but the real book has two negative tape periods, worst period -43.4k, and beats only 2 of 30 copies on worst period: the luck test passes, the period consistency does not); LNG01 FAILS (24 of 30 on net; it beats all 30 on worst period, so its edge is more regular than large). BOTH14 has one negative tape period (-11.2k) and median shifted net -8.7k.

## 2. (b) Bracket search check (the full e / c / d grid, 72 brackets per book, same cell otherwise, shift 0)
| book | chosen bracket | rank by net (of 72) | chosen net $ | best-net bracket | best net $ | chosen as % of best | rank by net/DD | best net/DD bracket | flag |
|---|---|---|---|---|---|---|---|---|---|
| BOTH14 | c_t8_s150_cd1 | 10 | 28097 | e_t60_s120_T60_cd5 | 47362 | 59% | 14 | e_t40_s60_T0_cd5 | FLAG |
| LND07 | e_t120_s120_T60_cd5 | 1 | 182440 | e_t120_s120_T60_cd5 | 182440 | 100% | 1 | e_t120_s120_T60_cd5 | ok |
| LNF09 | e_t60_s30_T0_cd5 | 3 | 31876 | e_t60_s60_T0_cd5 | 34319 | 93% | 1 | e_t60_s30_T0_cd5 | ok |
| LNG01 | e_t60_s60_T0_cd5 | 4 | 26898 | e_t120_s120_T0_cd5 | 36328 | 74% | 4 | e_t120_s30_T0_cd5 | FLAG |
| NMB02 | e_t60_s120_T60_cd5 | 2 | 106230 | e_t60_s120_T0_cd5 | 117903 | 90% | 4 | e_t40_s120_T60_cd5 | ok |
| NMC10 | e_t120_s120_T0_cd5 | 1 | 85276 | e_t120_s120_T0_cd5 | 85276 | 100% | 1 | e_t120_s120_T0_cd5 | ok |
| NME03 | e_t120_s120_T60_cd5 | 2 | 227819 | e_t120_s120_T0_cd5 | 267650 | 85% | 2 | e_t120_s120_T0_cd5 | FLAG |
| NYC27 | e_t60_s120_T60_cd5 | 3 | 75937 | e_t120_s120_T60_cd5 | 76671 | 99% | 3 | e_t120_s120_T0_cd5 | ok |

FLAG = chosen bracket outside the top 5 by net or below 90% of the best bracket's net. Flagged: BOTH14_cusum_28 (c_t8_s150 is rank 10 of 72 and 59% of the best e_t60_s120_T60, but the Asia bracket was chosen for DD and survived the gate's neighbour test; best by net per DD is e_t40_s60_T0 at 2.96 vs 1.37), LNG01 (rank 4, 74% of e_t120_s120_T0), NME03 (rank 2, 85%: e_t120_s120_T0 without the 60-minute stop earns more). NMB02 and LNF09 are within 10% of the best, NYC27 within 1%, NMC10 and LND07 are the best on both measures. The give-back / trail / cut / stuck KEY search on these books is not covered here: it needs the book inside its session algo set (see the exit re-fit page for the existing books); I list which of the eight carry keys when EX-FIT names the final-row sets.

## 3. (c) Score with Mar 2025 and Apr 2024 removed (exact, size-neutral, 2023-09..2026-10, in-sample)
Row composition I scored (set names): Asia TL3_EXF_V84_BOTH14_15_SN (v84 Asia + BOTH14_cusum_28 15) + London TL3_EXF_R22_LO_joint_SN + NY AM TL3_EXF_R22_NY_joint_SN (NME03 x2 + NMC10 x2 + NYC27 x3) + NY PM TL3_EXS_SN1_NP; base = v84 TL3_EXS_SN1_AS84 + _LO + _NY + _NP. The two calendar months are zeroed in the row and in the base. NOTE: this is my reading of EX-FIT's / EX-NYPM's final row from the set names; it is NOT bit-identical to EX-NYPM's F (+4,899k / worst week -24.2k / score 130.4 in their note): my London part (R22_LO_joint_SN) gives a higher income and a worse worst week (-31.1k); rerun with the exact set names if they differ.
| episodes zeroed (both rows) | row income k | row max DD k | row worst week k | row score | v84 base income k | base max DD k | base score | score gain | income gain |
|---|---|---|---|---|---|---|---|---|---|
| none | 5055 | 37.6 | -31.1 | 134.4 | 3925 | 38.2 | 102.8 | +30.8% | +28.8% |
| Mar 2025 | 4815 | 37.6 | -31.1 | 128.1 | 3762 | 36.6 | 102.8 | +24.5% | +28.0% |
| Apr 2024 | 4982 | 37.6 | -31.1 | 132.5 | 3833 | 38.2 | 100.4 | +32.0% | +30.0% |
| both | 4742 | 37.6 | -31.1 | 126.1 | 3670 | 35.6 | 103.1 | +22.3% | +29.2% |

Reading: removing Mar 2025 and Apr 2024 lowers both rows, but the row keeps its lead: score gain +30.8% with everything, +22.3% with both episodes zeroed (126.1 vs 103.1); income gain +28.8% / +29.2%. The row's max DD (37.6k) is not in either episode. So the gain is not only the two episodes; the score lift shrinks by about 8 points of gain. Worst week of this composition (-31.1k) is worse than the base (-24.1k): the lift is income at about equal DD, not a lower worst week.

## 4. Caveats
Tape numbers are 1-lot, in-sample; the date-shift copies keep the session window but change which days carry signals, so a copy can have fewer trades (it is a luck control, not an out-of-sample test); beats-on-net is the stated rule, the net-per-DD column is the stricter read. Files: autopilot/session_proc/EX_FINAL_GATES_luck.csv, EX_FINAL_GATES_bracket_grid.csv; code code/gate/luck_agg.py; raw outputs on server C under _gate/luck (out_<S>_ds<DS>, outg_<S>).
