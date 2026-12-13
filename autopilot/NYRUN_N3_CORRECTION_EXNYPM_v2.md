# NYRUN_N3_CORRECTION_EXNYPM_v2: the exact N3_dstopR definition for the live code (EX-NYPM, 13 Dec 2026; replaces the definition in NYRUN_INPUTS_FINAL.md row 14)
## Definition
N3_dstopR = (excursion + R_original) / R_original = 1 + side x (P_D - P_fill) / R_original.
- R_original: the ORIGINAL stop distance of the trade in index POINTS (not ticks), fixed at entry; it never changes when the stop moves. Book table (points): NY AM NY-NODE 90, NY-OFI 60, NY-FIB 120, NY-BOLL 120, NY-EMA 80, KO-NK2 120, konmc01 120, konma04 60; NY PM NP-DELTA 60, NP-DOW 80, NP-BOND 120, KO-NPA04 25.
- side: +1 long, -1 short.
- P_D: the last print price at or before D (the same price the opR input uses); P_fill: the fill price of the position (the fill print).
- NOT the working stop: a stop moved to entry, to -0.5R, -0.25R, the 0.33 T lock or WL05 changes nothing in N3. Missing / zero R: never occurs in training (R > 0 for every book); if R is missing or 0 send 1.0.
- N3 is a plain function of opR: N3 = 1 + opR when opR is computed with the same fill price and the same P_D. Send 1 + opR directly (the sidecar's own opR).
## Exactly or approximately equal to 1 + opR?
In the TRAINING table N3 = 1 + exc_over_stop exactly (max difference 2.4e-7, float32), where exc_over_stop is the label-file excursion (the engine's fill price and the price at that second). The training opR comes from the prints (fill = first print at or after the entry time, P_D = last print at or before D), so N3 vs 1 + opR(prints) differs a little: median -0.003, 77 percent of rows within 0.02, 3.6 percent beyond 0.05. The differences are the engine fill price against the first print after the entry time (slippage by a few ticks) and the label's price at the second against the last print: one tick is 0.0028 R at R = 90 points but 0.01 R at R = 25 (KO-NPA04), and fast moves in long holds give larger gaps. A live sidecar computing both from the same fill and the same P_D has no such gap; the residual train-live noise (under 0.02 R typically) is of the order of the other inputs' noise.
## Ten parity cases (raw prices from the print store; expected N3 = the training label; the difference column is the small label-versus-print gap above)
| # | session book | day | t (s) | side | R_original (points) | fill print price | price at D (last print <= D) | half sale done | N3 training label | N3 = 1 + s(P_D - P_fill)/R | difference | working-stop distance if the stop is at entry |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | NY NY-FIB | 20240523 | 1375 | 1 | 120 | 18883.00 | 18894.75 | 0 | 1.0833 | 1.0979 | -0.0146 | - |
| 2 | NY NY-FIB | 20241018 | 45 | -1 | 120 | 20454.25 | 20463.00 | 0 | 0.9104 | 0.9271 | -0.0167 | - |
| 3 | NY NY-FIB | 20230623 | 5360 | 1 | 120 | 15058.00 | 15042.50 | 0 | 0.8875 | 0.8708 | +0.0167 | - |
| 4 | NY NY-FIB | 20231212 | 1350 | -1 | 120 | 16210.50 | 16250.50 | 0 | 0.6479 | 0.6667 | -0.0187 | - |
| 5 | NY KO-NK2 | 20230512 | 1020 | -1 | 120 | 13443.00 | 13407.75 | 1 | 1.2896 | 1.2937 | -0.0042 | 0.2938 |
| 6 | NY NY-NODE | 20240708 | 2850 | -1 | 90 | 20607.25 | 20604.25 | 1 | 1.0278 | 1.0333 | -0.0056 | 0.0333 |
| 7 | NY NY-OFI | 20250425 | 835 | 1 | 60 | 19334.50 | 19358.25 | 1 | 1.3750 | 1.3958 | -0.0208 | 0.3958 |
| 8 | NP NP-BOND | 20231030 | 2880 | 1 | 120 | 14422.50 | 14431.75 | 0 | 1.0771 | 1.0771 | +0.0000 | - |
| 9 | NP NP-DOW | 20231023 | 4045 | 1 | 80 | 14794.25 | 14792.00 | 1 | 0.9187 | 0.9719 | -0.0531 | -0.0281 |
| 10 | NP NP-DELTA | 20241118 | 1875 | -1 | 60 | 20656.50 | 20615.50 | 1 | 1.6667 | 1.6833 | -0.0167 | 0.6833 |

Cases 5, 6, 7, 9, 10 are after the half sale (half_sale_done 1): there the stop is at or near entry, so the working-stop distance (last column) is about 1 smaller than N3. Tolerance for the live code against column 'N3 = 1 + s(P_D - P_fill)/R': 1e-9 (same prices); against the training label: 0.06 R.
