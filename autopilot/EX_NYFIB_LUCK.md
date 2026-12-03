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
