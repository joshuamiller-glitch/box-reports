# EX-GATE: exact-series luck on the NY-FIB-free base (order 1336Z), FIRST PASS = LINEAR base

Labels: exact 1-lot MF1 daily series (TL3_HF_<cell>) x k added to a base; luck = 'cell x k on base B: n of 30' with the decided rule (+-3..31 step 2, zero-fill, strict beat, whole-book score = income / max DD, bar 27). In-sample, Nov 2025 zeroed, size-neutral. IMPORTANT: base B here = v84 daily minus the exact MF1 daily of TL3_EXS_SN1_NY (NY-FIB taken as MF1, 2,485 trades, +724k): a LINEAR removal (caps and stack rules not re-run). It is a placeholder; the exact NY-FIB-free rows from EX-FIT replace it and I redo this table on them.

NY-FIB bill (linear scaling of its daily): v84 x4 = +3,924k / DD 38.2k / 102.8; x3 = 3,743k / 35.1k / 106.7; x2 = 3,562k / 33.7k / 105.8; x1 = 3,381k / 35.2k / 96.0; x0 = 3,200k / 40.3k / 79.4. So removing NY-FIB outright RAISES DD on the linear base (40.3k vs 38.2k); the DD minimum is NY-FIB at x2 (33.7k). The linear scale of the daily series is an estimate.

Base without NY-FIB: 79.4 (3,200k, DD 40.3k). Luck and score of replacement NY AM cells at 1-4 lots (best row shown; full CSV session_proc/EX_NYFIB_LUCK_linear.csv):
| Cell | best k | score / DD k | luck of 30 | 1-lot income |
|---|---|---|---|---|
| NMC10 | x4 | 94.2 / 39.2 (x3 97.1 / 36.7, luck 23) | 28 | +123k |
| NMB09 | x3 | 102.9 / 34.3 | 24 | +112k |
| NMU03 | x1 | 95.2 / 34.9 | 27 | +117k |
| NMD03 (in v84) | x4 | 93.1 / 36.2 | 25 | +42k |
| NMU33 | x4 | 89.3 / 38.2 | 26 | +53k |
| NMA06 (in v84) | x4 | 91.1 / 38.6 | 11 | +79k |
| NME03 | x1 | 92.9 / 36.5 | 11 | +194k |
| NYB14_renko_10 | x3 | 84.7 / 38.8 | 21 | +29k |
| PCD03_m4 | x4 | 83.8 / 40.3 | 14 | +45k |
| NMC05 | x4 | 81.3 / 41.7 | 9 | +48k |
| NMB02 | x4 | 63.5 / 54.6 | 11 | +67k |
| NYC27 | x4 | 58.9 / 58.7 | 20 | +65k |
(NMC01, NMA04, NMA06, NMD03 are already inside v84 so their rows double count and are shown only for reference.)

Reading (linear base): no single replacement book lifts the NY-FIB-free base to the v84 score (102.8) except NMB09 x3 (102.9, DD 34.3k, luck 24, below the 27 bar); luck >= 27 passes only for NMC10 x4 (28) and NMU03 x1 (27). NME03 fails luck without NY-FIB (11-12 of 30), which differs from its 30 on v84. The exact rows replace this: nested held-out and equal-DD WF follow on the best exact rows.

## UPDATE 3 Dec ~16:00Z: luck on EX-FIT's exact NY-FIB-free rows (TL3_EXF_R57_NY_*_SN)
Whole book = AS84 + LO + NP + the NY set (exact, size-neutral, 37 months, in-sample). Luck per replacement book = 'cell x k on the row without it': row daily minus k x the exact 1-lot MF1 daily of TL3_HF_<cell> (LINEAR removal; caps / stack interaction not re-run), k x shifted copies added back, rule +-3..31 step 2, zero-fill, strict beat, bar 27. Rows landed so far: A0, B0, E0 (A2 / E2 / A1 / B1 / C0n27 / B2 / C1n27 still running). Script code/exit_refit/r57_luck.py; CSV session_proc/EX_NYFIB_LUCK_R57_exact.csv. v84: +3,924k / DD 38.2k / ww -24.1k / score 102.8.
| Row (NY-FIB x0) | Books | Income | DD | Worst week | Score | L26 / L13 | Luck of each book on the row without it |
|---|---|---|---|---|---|---|---|
| A0 | NMC01 x4, NMA04, NMA06 x5, NMD03 x8 + NME03 x1 + NMC10 x4 | +3,780k (96.3%) | 45.6k | -36.3k | 82.9 | +870k / +417k | NME03 20, NMC10 x4 29 |
| B0 | same four + NMC10 x1, NMU03 x1, NMB09 x2, PCD03_m4 x3, NYB14_renko_10 x1 | +3,830k (97.6%) | 34.1k | -22.8k | 112.3 | +854k / +427k | NMC10 6, NMU03 22, NMB09 22, PCD03_m4 5, NYB14 22 |
| E0 | same four + NME03 x2 + NMC10 x2 | +3,655k (93.1%) | 47.0k | -35.5k | 77.7 | +851k / +411k | NME03 26, NMC10 23 |
Reading: B0 is the only row so far that matches v84's income within 3% (97.6%) at a lower whole-book DD (34.1k vs 38.2k) and a better worst week (-22.8k vs -24.1k); A0 and E0 (NME03 + NMC10) raise DD to 45-47k, so the NME03 / NMC10 pair does NOT replace NY-FIB on v84 (it passes luck on v84 but not here). B0's individual books are weak under the luck test: none reaches 27 of 30 (NMU03 22, NMB09 22, NYB14 22, NMC10 6, PCD03_m4 5; removing PCD03_m4 x3 would RAISE the row score to 114.9 at DD 32.2k, so it is a drag on the exact score). B0's whole-row gain comes from the set as a whole (dcap and stack rules) rather than from any one book passing the single-book gate. Nested held-out and equal-DD walk-forward on B0 and the remaining rows follow when they land.
