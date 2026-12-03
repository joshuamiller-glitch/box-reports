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

## 3. (c) Score with Mar 2025 and Apr 2024 removed (exact, size-neutral, 2023-09..2026-10, in-sample) - CORRECTED 3 Dec
Final row F = Asia TL3_EXF_V84_BOTH14_15_SN + London TL3_EXF_R21_LO_joint_SN + NY AM TL3_EXF_R22_NY_joint_SN + NY PM TL3_EXS_SN1_NP (reproduces EX-NYPM's +4,899k / DD 37.6k / worst week -24.2k / score 130.4). The two calendar months are zeroed in the row and in the v84 base (TL3_EXS_SN1_AS84 + _LO + _NY + _NP). My first version of this table used London R22_LO_joint_SN, which is not the final row's London part; it is withdrawn.
| episodes zeroed (row and base) | row income k | row max DD k | row worst week k | row score | base income k | base DD k | base score | score gain | income gain |
|---|---|---|---|---|---|---|---|---|---|
| none | 4899 | 37.6 | -24.2 | 130.4 | 3925 | 38.2 | 102.8 | +26.9% | +24.8% |
| Mar 2025 | 4680 | 37.6 | -24.2 | 124.6 | 3762 | 36.6 | 102.8 | +21.2% | +24.4% |
| Apr 2024 | 4823 | 37.6 | -24.2 | 128.4 | 3833 | 38.2 | 100.4 | +27.9% | +25.8% |
| both | 4604 | 37.6 | -24.2 | 122.5 | 3670 | 35.6 | 103.1 | +18.8% | +25.4% |

Reading: with both episodes zeroed the final row keeps +18.8% on the score (122.5 vs 103.1) and +25.4% income; without removal +26.9%. So about 8 points of the score gain come from the two episodes, the rest does not. The row's max DD (37.6k, 2026-06-30..07-06) is in neither; worst week -24.2k equals the base's -24.1k: the lift is income at equal DD.

### 3b. Same row with BOTH14 at e_t60_s120_T60 (swap, TL3_EXF_V84_BOTH14N_SN, 15-min delay, x3 lots)
| episodes zeroed (row and base) | row income k | row max DD k | row worst week k | row score | base income k | base DD k | base score | score gain | income gain |
|---|---|---|---|---|---|---|---|---|---|
| none | 4948 | 45.4 | -22.8 | 109.1 | 3925 | 38.2 | 102.8 | +6.1% | +26.1% |
| Mar 2025 | 4730 | 45.4 | -22.8 | 104.3 | 3762 | 36.6 | 102.8 | +1.4% | +25.7% |
| Apr 2024 | 4865 | 45.4 | -22.8 | 107.2 | 3833 | 38.2 | 100.4 | +6.8% | +26.9% |
| both | 4647 | 45.4 | -22.8 | 102.4 | 3670 | 35.6 | 103.1 | -0.6% | +26.6% |

Asia part alone improves (income 1,106k vs 1,057k, Asia max DD 36.0k vs 42.0k) but the whole-book max DD rises from 37.6k to 45.4k (the new BOTH14 trades add to the 2026 DD episode of the other parts), so the row score falls to 109.1 and with both episodes removed it is -0.6% vs the base: the swap is NOT adopted on the whole-book score (worst week -22.8k vs -24.2k is its one gain).

## 4. Caveats
Tape numbers are 1-lot, in-sample; the date-shift copies keep the session window but change which days carry signals, so a copy can have fewer trades (it is a luck control, not an out-of-sample test); beats-on-net is the stated rule, the net-per-DD column is the stricter read. Files: autopilot/session_proc/EX_FINAL_GATES_luck.csv, EX_FINAL_GATES_bracket_grid.csv; code code/gate/luck_agg.py; raw outputs on server C under _gate/luck (out_<S>_ds<DS>, outg_<S>).

## 5. BOTH14_cusum_28 managed-exit search (order 0458Z item 3; exact, size-neutral Asia v84 with the 15-min delay, x3 lots, swapped into the final row F = R21 LO + R22 NY + NP d1; 37 months, in-sample)
Current BOTH14 (target 8 / stop 150, no key): row +4,899k / DD 37.6k / worst week -24.2k / score 130.4; the row WITHOUT BOTH14 scores 135.5 (EX-FIT). Searched: 10 tight-stop brackets from the 72-bracket tape grid (stop <= 60), then give-back (G), trail (TR), cut (CUT), stuck (STK) keys on the three best brackets and time exits 30 / 45 / 60 / 90 min on e_t40_s60: 37 exact sets. Top 12 by row score:
| set (TL3_EXG_B14K_* / B14_*) | Asia part income k | Asia max DD k | row income k | row max DD k | row worst week k | row score | last 26 wk DD k | held-out of 10 | WF(a) % |
|---|---|---|---|---|---|---|---|---|---|
| B14K_et40s60_Tm90 | 1098 | 32.0 | 4940 | 36.2 | -23.0 | 136.5 | 34.7 | 9 | 41 |
| B14K_et40s60_Tm45 | 1053 | 36.5 | 4895 | 35.9 | -23.9 | 136.2 | 35.6 | 9 | 25 |
| B14K_ct8s60_TR50_1 | 1046 | 34.8 | 4888 | 36.1 | -24.2 | 135.2 | 36.1 | 8 | 38 |
| B14K_ct8s60_CUT30_50 | 1046 | 34.8 | 4887 | 36.1 | -24.2 | 135.2 | 36.1 | 9 | 36 |
| B14K_et40s60_T60_TR75_1 | 1061 | 31.0 | 4903 | 36.5 | -23.1 | 134.4 | 34.4 | 7 | 28 |
| B14K_et40s60_T60_TR50_1 | 1054 | 30.4 | 4895 | 36.5 | -23.1 | 134.2 | 34.4 | 7 | 28 |
| B14K_et40s60_T60_CUT30_50 | 1050 | 33.1 | 4892 | 36.5 | -23.1 | 134.1 | 35.6 | 7 | 28 |
| et40s60_T60 | 1052 | 33.1 | 4894 | 36.5 | -23.1 | 134.1 | 35.6 | 7 | 28 |
| et40s60_T60 | 1052 | 33.1 | 4894 | 36.5 | -23.1 | 134.1 | 35.6 | 7 | 28 |
| ct8s60 | 1045 | 34.8 | 4887 | 36.5 | -24.2 | 133.8 | 36.1 | 7 | 35 |
| B14K_ct8s60_TR75_1 | 1045 | 34.8 | 4887 | 36.5 | -24.2 | 133.8 | 36.1 | 7 | 36 |
| ct8s60 | 1045 | 34.8 | 4887 | 36.5 | -24.2 | 133.8 | 36.1 | 7 | 35 |

Reading: a 60-point stop (instead of 150) with a time exit or a trail keeps the row ahead of the 150-stop row: best e_t40_s60 with a 90-min time exit (stop 60, target 40, no key): row +4,940k / DD 36.2k / worst week -23.0k / score 136.5 (+4.7% vs 130.4; Asia part DD 32.0k vs 42.0k, income 1,098k vs 1,058k), held-out 9 of 10, WF(a) 41% (below the 58% rule); e_t40_s60 with a 45-min exit 136.2 (9/10); c_t8_s60 with the 30-min cut key (cutat 30 / 0.5) 135.2 (9/10, WF 36%), with trail 0.5/1.0 135.2 (8/10, 38%). Give-back keys (G75_30, G90_30, G67_50) all LOWER the score (126.7-130.7): they cut the winners of a target-40 book. Versus the row without BOTH14 (135.5) the best managed BOTH14 adds +1 score point (+~0.5k DD saved, +income): marginal. Date-shift luck (tape, 30 shifts +-3..31 days; the tape evaluator has T0 / T60 only, so the 90-min exit itself is exact-only): e_t40_s60_T0 beats 30 of 30 on net (28 of 30 on net/DD), e_t40_s60_T60 29 of 30, c_t8_s60 30 of 30 (c_t8_s150 30 of 30); real worst period -4.9k / -3.3k / -2.4k vs -11.2k for the 150-stop. Caveat: about 40 variants were scored in-sample on the same 37 months; held-out 9/10 is plain (3-of-5 splits), WF(a) is 41% at best, so the managed BOTH14 is a lead for the score, a firm gain only in DD per stop (stop 60 vs 150) and Asia part DD.
