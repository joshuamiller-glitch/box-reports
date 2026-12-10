# GLOBAL_MULTIPLICITY - box-wide multiplicity accounting (S4a, 2026-11-06; new file; research only, Shadow only, no PASS claim, no purchase, no new data)
Everything below is computed from saved artefacts (M.npy null vectors, cell tables, frames, ledger) and from pages cited as file:line. Code l2vast/ds3/code/t2s4a/global_mult.py, global_mult2.py, global_mult_write.py. **Scales:** the T-INSTR-2 and learned-rule (LRS) rows use the ALLINST scale, z of min(z_L6M, z_HOLD) of the cell against 200 random-side hash worlds of the SAME cell; the daily rows use the z of the 13-year net against the cell's own 1,000 random-side worlds; the tick-scale rows use the gross-structure z against a shuffled-day null. Scales differ, but each is standardised against its own null, which is what the extreme-value reading needs.

## 1. What was counted
* Registry /mnt/l2/l2vast/instr2/n_tested.jsonl: 65 lines, total **2,044,903** cells (lines 5, 2, 3 = ES / RTY / YM own grids at 502,740 each; 7 = GC 141,120; 4, 6, 8 = CL 66,024, 6E 65,835, 6J 82,152; 63 = GC discretionary 105,000; 47 = ES+RTY+NQ 1b-c 30,542; 21-35, 41-49 = LRS ~9,700; 50-52 = 1b-a 3 x 2,784; 36-40 map books 1,812; 57-59, 62 RV books 1,572; 61 = FIND_DAILY 408; 65 = DAILY-R6 612; withdrawn block-B lines 13-15 net out -12,888). It does NOT contain the S4b grids (BTCM / MBT / BTC / NKD, 144,648 cells each, T2BTC_NTESTED.md / DS3_INSTR2_NKD.md:4) nor ZN / ZB stage A (5,426 each) nor the earlier programs.
* Earlier programs: l2vast/ds3/out/uf/DEAD_CELLS.csv holds 2,088,352 ledger rows in 448 programs; excluding the T-INSTR-2 / T-FIND program names, 1,570,557 rows in 324 earlier programs (largest: RISKOFF_NTE2 483,488; NTZ1 131,026; BARSCAND2 96,131; RISKOFF_RO2 75,264; RC1_RA2 52,957; CFSUBMIN2 52,690).
* Box-wide cells (not de-duplicated, ledger and registry overlap in places): about 2.04M (registry) + 0.58M (S4b grids) + 1.57M (earlier programs) = **about 4.2 million**.

## 2. Program families on the same scale: best observed z against the program's own family null
T-INSTR-2 own grids (ALLINST scale; n = eligible cells; best z over ALL eligible cells; own p = share of 200 worlds whose per-world maximum is at least the best z; N_eff = effective number of independent tests implied by the null: the N for which the median / 95th-percentile maximum of N iid normals equals the null's own median / 95th percentile):
| instrument | eligible cells | tolerant | best z | best tolerant z | null max median / p95 | own p of best | N_eff (median method / p95 method) | source |
|--|--|--|--|--|--|--|--|--|
| ES | 456,498 | 8,149 | 4.26 | 3.47 | 3.57 / 4.01 | 0.020 | 3,818 / 1,721 | DS3_INSTR2_ES.md:5 |
| RTY | 457,338 | 8,490 | 3.62 | 3.40 | 3.60 / 4.08 | 0.478 | 4,331 / 2,314 | DS3_INSTR2_RTY.md:6 |
| YM | 457,674 | 11,605 | 3.92 | 3.36 | 3.57 / 4.07 | 0.124 | 3,873 / 2,145 | DS3_INSTR2_YM.md:6 |
| CL | 64,230 | 7,883 | 3.49 | 3.24 | 3.28 / 3.81 | 0.229 | 1,343 / 724 | DS3_INSTR2_ALLINST.md:38,95 |
| 6E | 63,888 | 2,676 | 3.04 | 2.63 | 3.20 / 3.68 | 0.741 | 1,007 / 445 | DS3_INSTR2_ALLINST.md:39,96 |
| 6J | 64,323 | 310 | 2.53 | 1.12 | 3.13 / 3.66 | 1.000 | 786 / 405 | DS3_INSTR2_ALLINST.md:40,97 |
| GC | 132,304 | 2,111 | 3.76 | 3.09 | 3.49 / 3.99 | 0.194 | 2,830 / 1,540 | DS3_INSTR2_ALLINST.md:98 |
| BTC | 142,121 | 1,723 | 3.92 | 3.15 | 3.48 / 3.94 | 0.060 | 2,736 / 1,272 | DS3_INSTR2_ALLINST.md:107 |
| MBT | 141,449 | 2,120 | 3.86 | 3.50 | 3.51 / 4.00 | 0.119 | 3,127 / 1,596 | DS3_INSTR2_ALLINST.md:108 |
| NKD | 140,961 | 102 | 3.71 | 2.39 | 3.41 / 4.03 | 0.229 | 2,147 / 1,836 | DS3_INSTR2_ALLINST.md:109 |
| ZN | 4,536 | 13 | 1.83 | 1.07 | 2.08 / 2.89 | 0.791 | 36 / 26 | DS3_INSTR2_ALLINST.md:110 |
| ZB | 3,696 | 0 | 1.59 | - | 2.08 / 2.86 | 0.876 | 37 / 24 | DS3_INSTR2_ALLINST.md:111 |
| **12-instrument joint** | 2,129,018 | 45,182 | 4.26 | 3.50 | 3.94 / 4.37 | **0.100** | 16,805 / 8,151 | DS3_INSTR2_ALLINST.md:104 (median 3.94, p95 4.37) |
So the 2.13 million cells of the 1-minute grids behave like about 8,000-17,000 independent tests (compression 125-260x), and the best cell of all 12 instruments (ES, z 4.26) is at the edge of what the joint null produces at random (p 0.10).
Learned-rule search (ZL-1 lrs_lib, same scale, 648 candidates per instrument, /mnt/l2/l2vast/find_lrs/<SYM>/cells.pkl and M.npy; MORNING.md:2607, DS3_FIND.md:6,53):
| instrument | candidates | best z | null max median / p95 | own p | N_eff (median) |
|--|--|--|--|--|--|
| 6E | 648 | 2.38 | 2.40 / 3.01 | 0.522 | 84 |
| 6J | 648 | 2.52 | 2.37 / 3.17 | 0.348 | 78 |
| BTC_CAPBREACH | 486 | 2.37 | 2.19 / 2.91 | 0.318 | 48 |
| CL | 648 | 2.51 | 2.41 / 3.10 | 0.383 | 88 |
| ES | 648 | 2.48 | 2.42 / 3.03 | 0.463 | 90 |
| GC | 648 | 2.59 | 2.33 / 3.01 | 0.264 | 69 |
| MBT | 648 | 1.97 | 2.29 / 2.87 | 0.836 | 63 |
| NKD_CAPBREACH | 484 | 2.14 | 2.18 / 2.98 | 0.542 | 47 |
| NQ | 648 | 2.48 | 2.47 / 3.20 | 0.502 | 101 |
| RTY | 648 | 2.90 | 2.42 / 3.09 | 0.114 | 90 |
| YM | 648 | 2.75 | 2.46 / 3.17 | 0.224 | 100 |
| ZB | 648 | 2.65 | 2.42 / 3.07 | 0.274 | 90 |
| ZN | 648 | 2.58 | 2.36 / 3.11 | 0.279 | 76 |
The best learned rule is RTY at z 2.90 (own p 0.114; the cross-instrument joint p is 0.72, MORNING.md:2607); BTC and NKD standard are degenerate (max lots 0). CHAR-B / CHAR-C restricted learned-rule searches (2,268 + 1,164 candidates, best family p .18-.38; DECISION_PACK_20261106.md:163) add no new maximum.
Tick-scale 1b-a (ES, RTY, NQ; 2,784 scored cells each; gross-structure z against shuffled days; DS3_FIND_CHARACTER.md:2783, 2817, 2851): null maximum median / p95 = 3.28 / 4.01 (ES), 3.19 / 3.96 (RTY), 3.25 / 3.89 (NQ); cells with family p <= .10: 370 / 265 / 29 of 2,784 (10% would be 278 per instrument), cells with net > 0: **0 / 0 / 0** (the structure is real in gross terms and smaller than the 1.4 / 3.0 / 4.0-tick taker cost).
Daily programs: FIND_DAILY 408 cells: best z 2.84 (200 worlds), null maximum 2.69 / 3.41; at 1,000 fresh worlds 2.73 / 3.46 and the best tolerant cell has family p .593 (DS3_REPLICATION.md:32; DS3_FIND_DAILY.md:27-36). DAILY-R6 578 cells: tolerant best z 2.66, null maximum 2.90 / 3.53, family p .78; joint 1,020-cell family null 3.03 / 3.68, p .92 (DS3_FIND_DAILY.md:514). The unconditional overnight legs reach z 5.0 (LE) and 4.3 (ZS) with family p < .001 (DS3_FIND_DAILY.md:548).
Programs with no z-scale null (their own family tests are cited): map books (CHAR-B 2,142 cells: best family p GC .59, CL .38, ZB .61, ZN 1.00; CHAR-C 1,812 cells: min .50; DECISION_PACK_20261106.md:163, MORNING.md:2610), relative-value spreads (1,554-1,572 cells: 0 clear, median cell loses $730-$1,508 a week in HOLD; DECISION_PACK_20261106.md:163), event windows (25 tests, Bonferroni 1.00; same line), block B (CL, YM, 6E, 6J run; 0 family-surviving: DS3_INSTR2_6E_B.md:6), native books (ZN/ZB, GC, BTC/MBT/NKD: no cell clears; DS3_INSTR2_NATIVE.md).

## 3. Effective N from cell-cluster correlation (three or more programs)
Participation ratio PR = (sum of eigenvalues)^2 / sum of squared eigenvalues of the correlation matrix of weekly P&L of the TOLERANT cells (an effective number of independent bets among those cells; k90 = eigenvalues needed for 90% of the variance; 2023-04..2026-10 weekly P&L for frames, 2013-2026 for the daily cells):
| set | cells | PR | k90 | mean pairwise corr |
|--|--|--|--|--|
| T-INSTR-2 GC tolerant frames | 77 | 18.2 | 25 | 0.07 |
| T-INSTR-2 YM tolerant frames | 29 | 8.0 | 9 | 0.12 |
| T-INSTR-2 RTY tolerant frames | 44 | 9.0 | 15 | 0.16 |
| T-INSTR-2 ES tolerant frames | 17 | 8.6 | 9 | 0.10 |
| T-INSTR-2 CL tolerant frames | 5 | 4.7 | 5 | 0.06 |
| FIND_DAILY tolerant cells | 30 | 12.3 | 15 | 0.08 |
| DAILY-R6 tolerant cells | 13 | 9.6 | 10 | 0.03 |
| R6 night legs ZS LE HE 6C | 4 | 3.7 | 4 | 0.01 |
| Monday excess ES NQ RTY YM | 4 | 1.3 | 2 | 0.83 |
Reading: the tolerant finalists of the 1-minute grids are not highly redundant with each other (PR 8-18 for 17-77 cells, mean correlation 0.07-0.16) because they come from different sessions and signal families; the real redundancy is in the FULL cell set, where the null-calibrated compression is 125-260x (section 2). The cluster that is strongly collinear is the equity Mo