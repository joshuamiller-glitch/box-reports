# EX_V102_DIVERS: diversifier score against the seven recurring v102 books (EX-GATE, 4 Dec 2026, in-sample)

Windows: the five deepest v102 drawdown episodes (trough days: 2025-01-21 [window 2025-01-19..01-22], 2024-06-25 [06-21..06-25], 2025-05-30, 2025-08-12 [08-08..08-12], 2026-03-25 [03-24..03-25]; v102 loses -5.0k / -22.6k / -23.6k / -22.6k / -22.5k there) and the 20 worst v102 weeks (sum -143.2k). Seven books = AS MX16 (MF2) + NY AM NY-FIB/NMC01/NMA06/NMD03 (MF1/6/8/11) + NP NP-BOND (MF2) + NP-DOW (MF3) exact daily series on v102; together -70.6k inside the windows. Score = 1-lot exact P&L (MF1, lot variants _Ln divided by n) on the union of window days and worst-20-week days.
Screened 1037 cells (988 registry + landed generated sets + others with >= 36 months; the 243 EX-FIT new-trigger cells are not on disk as exact series, so not scored: send names). Prefilter: net > 0, window hit >= 2 of 5, worst-week hit >= 9 of 20, correlation with the seven books inside the windows < 0.30 -> 290 cells; dedupe by family (<= 2 per alpha prefix) and by series correlation > 0.97; NYC27 excluded (OUT). 29 cells selected (top 30 minus NYC27).

| cell | session | P&L windows+w20 (k$/lot) | windows | worst20 | windows hit /5 | w20 hit /20 | corr all | corr windows | net k$/lot | L2 flag |
|---|---|---|---|---|---|---|---|---|---|---|
| NPA06 | NP | 28.9 | 2.3 | 28.2 | 2 | 14 | 0.01 | 0.02 | 78 | ? (not in KO92 list) |
| NMU22 | NY | 28.7 | 5.1 | 23.0 | 2 | 13 | 0.07 | 0.07 | 93 | ? (not in KO92 list) |
| NMU08 | NY | 27.9 | -4.3 | 29.8 | 2 | 14 | 0.08 | 0.11 | 142 | ? (not in KO92 list) |
| NFA | NY | 24.0 | 4.7 | 20.7 | 3 | 12 | -0.18 | -0.16 | 92 | ? (not in KO92 list) |
| OOS8_mrenko_14 | AS | 22.7 | 2.8 | 22.4 | 4 | 13 | 0.04 | 0.06 | 99 | ? (not in KO92 list) |
| NPA09 | NP | 22.3 | 1.7 | 19.5 | 2 | 11 | 0.04 | 0.14 | 65 | ? (not in KO92 list) |
| NME02 | NY | 18.4 | 0.9 | 19.6 | 2 | 12 | 0.05 | 0.10 | 43 | ? (not in KO92 list) |
| NME01 | NY | 17.9 | 1.1 | 18.5 | 2 | 14 | 0.06 | 0.16 | 48 | ? (not in KO92 list) |
| LNH03 | LO | 17.7 | 0.9 | 15.5 | 3 | 13 | -0.01 | 0.03 | 27 | ? (not in KO92 list) |
| NYT6_L4_renko_14 | NY | 17.7 | -2.1 | 20.1 | 2 | 11 | 0.12 | 0.19 | 173 | ? (not in KO92 list) |
| LNH02 | LO | 17.7 | 5.5 | 14.5 | 4 | 13 | -0.03 | 0.12 | 70 | ? (not in KO92 list) |
| LNE07 | LO | 17.4 | 10.2 | 12.9 | 5 | 10 | -0.01 | -0.28 | 93 | ? (not in KO92 list) |
| NPD01 | NP | 16.9 | 3.1 | 14.6 | 2 | 14 | 0.00 | 0.10 | 29 | ? (not in KO92 list) |
| LND10 | LO | 16.5 | -1.5 | 16.1 | 2 | 14 | 0.06 | 0.20 | 76 | ? (not in KO92 list) |
| V3C48 | AS | 16.2 | -1.8 | 17.6 | 2 | 11 | 0.11 | -0.06 | 105 | N |
| LNF10 | LO | 15.8 | 0.1 | 19.8 | 3 | 11 | 0.01 | 0.07 | 37 | ? (not in KO92 list) |
| OOS7_kagi_20 | AS | 15.0 | -0.0 | 14.8 | 3 | 13 | 0.00 | 0.14 | 76 | ? (not in KO92 list) |
| LNB02 | LO | 14.7 | 1.7 | 15.9 | 4 | 14 | -0.04 | -0.03 | 46 | ? (not in KO92 list) |
| LAD3_pnf_14_3 | NY | 14.6 | 2.6 | 12.1 | 3 | 11 | 0.05 | -0.11 | 106 | ? (not in KO92 list) |
| LNI07 | LO | 13.9 | -0.8 | 14.8 | 3 | 10 | -0.00 | 0.04 | 49 | N |
| NK2 | NY | 13.8 | 1.6 | 11.5 | 3 | 10 | 0.01 | 0.15 | 56 | ? (not in KO92 list) |
| LNG04 | LO | 13.2 | 5.9 | 12.1 | 4 | 9 | 0.03 | -0.06 | 118 | ? (not in KO92 list) |
| NPD12 | NP | 12.7 | 3.7 | 9.9 | 3 | 15 | 0.05 | -0.16 | 46 | ? (not in KO92 list) |
| LNJ05 | LO | 12.6 | 1.5 | 13.3 | 2 | 12 | -0.02 | -0.02 | 66 | N |
| LNC05 | LO | 12.5 | 10.9 | 9.6 | 5 | 9 | 0.02 | -0.14 | 97 | ? (not in KO92 list) |
| MX48 | AS | 12.4 | 9.9 | 11.7 | 5 | 11 | 0.05 | -0.20 | 71 | ? (not in KO92 list) |
| LNE02 | LO | 12.1 | -1.5 | 11.8 | 2 | 12 | -0.02 | 0.11 | 47 | ? (not in KO92 list) |
| NYB17_pnf_10 | NY | 12.0 | 0.9 | 9.6 | 3 | 12 | 0.14 | 0.15 | 124 | ? (not in KO92 list) |
| MX26 | AS | 12.0 | 2.3 | 11.9 | 3 | 14 | -0.00 | -0.14 | 34 | ? (not in KO92 list) |

Exact adds queued at the queue head (rows after the R390 leave-one-out block): TL3_EXF_R395_DIV_<sess>_<cell>_x1_TG / _x2_TG, plain bracket, own-session stream with the session stack caps scaled by lots (add_stream builder); 58 sets, 2,146 rows. Best profit/loss setting is run only for cells that pass the plain-bracket gates.

## Buildability of the 29 selected cells (a = definition source found, b = L2 token, c = event file)

| cell | session | (a) def found | (b) L2 token | (c) event file | source | class |
|---|---|---|---|---|---|---|
| NPA06 | NP | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_NPA06.parquet | NYPM_cells_labels.csv: B_adx_di | buildable |
| NMU22 | NY | no | ? | /mnt/l2/l2vast/_major_f/ev/HF_NMU22.parquet | nan | NOT BUILDABLE (no definition) pending EX-LON/EX-NYPM answer |
| NMU08 | NY | no | ? | /mnt/l2/l2vast/_major_f/ev/HF_NMU08.parquet | nan | NOT BUILDABLE (no definition) pending EX-LON/EX-NYPM answer |
| NFA | NY | no | ? | /mnt/l2/l2vast/_major_f/ev/HF_NFA.parquet | nan | NOT BUILDABLE (no definition) pending EX-LON/EX-NYPM answer |
| OOS8_mrenko_14 | AS | no | ? | /mnt/l2/l2vast/_major_f/ev/HF_OOS8_mrenko_14.parquet | nan | NOT BUILDABLE (no definition) pending EX-LON/EX-NYPM answer |
| NPA09 | NP | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_NPA09.parquet | NYPM_cells_labels.csv: bare | buildable |
| NME02 | NY | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_NME02.parquet | NYAM_NME_sel.csv: vwap+ema100+vr100_1.5+B_psar | buildable |
| NME01 | NY | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_NME01.parquet | NYAM_NME_sel.csv: vwap+vr100_1.5 | buildable |
| LNH03 | LO | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_LNH03.parquet | London_LNH_sel.csv: vr100_1.2+B_adx_di | buildable |
| NYT6_L4_renko_14 | NY | no | ? | /mnt/l2/l2vast/_major_f/ev/HF_NYT6_L4_renko_14.parquet | nan | NOT BUILDABLE (no definition) pending EX-LON/EX-NYPM answer |
| LNH02 | LO | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_LNH02.parquet | London_LNH_sel.csv: vr1000_1.3+B_adx_di | buildable |
| LNE07 | LO | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_LNE07.parquet | London_LNE_sel.csv: vr800_1.5 | buildable |
| NPD01 | NP | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_NPD01.parquet | NYPM_REMAINING_LEADS.csv: dlt+B_adx_di | buildable |
| LND10 | LO | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_LND10.parquet | London_ABCD_cells.csv: B_psar&B_adx_di | buildable |
| V3C48 | AS | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_V3C48.parquet | Asia_GATE_PASS_V3.csv cid V3T3N0639: vr800_1.5+B_supertrend, bracket e_t60_s60_T0_cd5 | buildable |
| LNF10 | LO | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_LNF10.parquet | London_LNF_sel.csv: vwap+ema100+vr100_1.2+dlt+B_heikin | buildable |
| OOS7_kagi_20 | AS | no | ? | /mnt/l2/l2vast/_major_f/ev/HF_OOS7_kagi_20.parquet | nan | NOT BUILDABLE (no definition) pending EX-LON/EX-NYPM answer |
| LNB02 | LO | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_LNB02.parquet | London_LNB_sel.csv: ema500+vr100_1.2+B_supertrend | buildable |
| LAD3_pnf_14_3 | NY | no | ? | /mnt/l2/l2vast/_major_f/ev/HF_LAD3_pnf_14_3.parquet | nan | NOT BUILDABLE (no definition) pending EX-LON/EX-NYPM answer |
| LNI07 | LO | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_LNI07.parquet | LNI07 = LF106 time_m_7 levels_fib5_reject_20990 WITH, vr800_1.3+dlt+B_ma_ema, e_t120_s120_T0_cd5 (KO_PACK_83.m | buildable |
| NK2 | NY | no | ? | /mnt/l2/l2vast/_major_f/ev/HF_NK2.parquet | nan | NOT BUILDABLE (no definition) pending EX-LON/EX-NYPM answer |
| LNG04 | LO | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_LNG04.parquet | London_LNG_sel.csv: vr800_1 | buildable |
| NPD12 | NP | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_NPD12.parquet | NYPM_REMAINING_LEADS.csv: lb20+dlt+B_macd | buildable |
| LNJ05 | LO | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_LNJ05.parquet | London_LNJ_cells.csv: ema500+vr800_1.5+B_psar | buildable |
| LNC05 | LO | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_LNC05.parquet | London_ABCD_cells.csv: vr800_1.3 | buildable |
| MX48 | AS | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_MX48.parquet | EX_MIX_cells.csv: bare | buildable |
| LNE02 | LO | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_LNE02.parquet | London_LNE_sel.csv: B_adx_di&B_heikin | buildable |
| NYB17_pnf_10 | NY | no | ? | /mnt/l2/l2vast/_major_f/ev/HF_NYB17_pnf_10.parquet | nan | NOT BUILDABLE (no definition) pending EX-LON/EX-NYPM answer |
| MX26 | AS | yes | N | /mnt/l2/l2vast/_major_f/ev/HF_MX26.parquet | EX_MIX_cells.csv: bare | buildable |

NOT BUILDABLE until a definition is found: NMU22, NMU08, NFA, OOS8_mrenko_14, NYT6_L4_renko_14, OOS7_kagi_20, LAD3_pnf_14_3, NK2, NYB17_pnf_10. EX-LON (NMU, NFA, NYT, OOS) and EX-NYPM (NPA, NYT) have been asked; the table is updated when they answer.

## EX-FIT new-trigger cells (replay series, NOT exact engine; EX_FIT_newfam_replay_daily.csv.gz, entry-day dates)
225 of the 243 families x brackets have >= 100 trading days; 10 pass the prefilter; best window score +6.3k per lot (NEWFAM_AS_PD_e0_a0.2_r1, net +32.8k), +5.3k, +4.6k, +3.8k; the top-29 exact-add cut-off is +12.0k, so none enters the top 30. The ten TL3_EXF_R367_ADD_NEW* cells exist as exact rows and are read separately.

## Exact add results on v102 (EX-GATE, 06:03 UTC; 46 rows landed, 29 cells; x1 = R396 sets, x2 = R395 sets; plain bracket, own-session stream)

Gate columns: gain = DD or ww better by >= 0.5k at income >= 97%; KO = knock-out (H0 > 0, H1 / H2 > 0 and >= 60% of H0) on own 1-lot series and on the delta (add set minus v102 session set), H0 from 04-30 and from 05-01 (all four must hold); luck on v102 / v96 / v93 of 30 (bar 27); held-out score / DD of 10; WF vs v102 base 155.4.

| cell | sess | lots | buildable | income % | DD k (change) | ww k (change) | gain | KO own/delta 04-30,05-01 | luck v102/v96/v93 | held-out s/d | WF | pass |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NPA06 | NP | 1 | yes | 101.4 | 25.4 (+0.9) | -14.2 (+1.7) | Y | YYYY | 29/26/6 | 3/3 | 152.8 | no |
| NPA06 | NP | 2 | yes | 103.5 | 25.6 (+1.1) | -16.1 (-0.2) | n | YYYY | 29/28/22 | 6/6 | 160.1 | no |
| NMU22 | NY | 1 | no | 102.9 | 35.7 (+11.3) | -17.8 (-1.9) | n | nnnn | 1/13/11 | 3/2 | 122.9 | no |
| NMU22 | NY | 2 | no | 103.7 | 38.1 (+13.7) | -20.9 (-5.0) | n | nnnn | 0/7/11 | 1/0 | 117.6 | no |
| NMU08 | NY | 1 | no | 102.9 | 27.9 (+3.5) | -15.9 (+0.1) | n | YYYY | 9/5/13 | 1/0 | 139.9 | no |
| NMU08 | NY | 2 | no | 103.5 | 31.0 (+6.6) | -17.1 (-1.2) | n | YYYY | 9/16/13 | 0/0 | 129.6 | no |
| NFA | NY | 1 | no | 102.5 | 24.6 (+0.2) | -17.2 (-1.3) | n | nnnn | 30/30/19 | 7/6 | 157.0 | no |
| NFA | NY | 2 | no | 103.2 | 25.7 (+1.3) | -19.4 (-3.5) | n | nnnn | 30/30/24 | 6/4 | 157.9 | no |
| OOS8_mrenko_14 | AS | 1 | no | 101.4 | 25.9 (+1.5) | -15.8 (+0.1) | n | nnnn | 13/10/9 | 6/5 | 162.3 | no |
| OOS8_mrenko_14 | AS | 2 | no | 101.7 | 27.1 (+2.6) | -15.8 (+0.1) | n | nYnY | 13/11/8 | 6/5 | 156.1 | no |
| NPA09 | NP | 1 | yes | 100.7 | 31.0 (+6.6) | -17.6 (-1.7) | n | nnnn | 16/25/29 | 3/3 | 148.1 | no |
| NPA09 | NP | 2 | yes | 102.5 | 26.8 (+2.4) | -17.6 (-1.7) | n | nnnn | 22/10/20 | 2/2 | 148.8 | no |
| NME02 | NY | 1 | yes | 100.9 | 25.9 (+1.5) | -16.2 (-0.3) | n | YYYY | 21/0/6 | 3/3 | 155.5 | no |
| NME02 | NY | 2 | yes | 101.2 | 27.0 (+2.6) | -16.2 (-0.3) | n | nnnn | 15/4/15 | 1/2 | 155.5 | no |
| NME01 | NY | 1 | yes | 101.2 | 27.7 (+3.2) | -16.9 (-1.0) | n | YYYY | 13/1/9 | 0/0 | 145.7 | no |
| NME01 | NY | 2 | yes | 101.1 | 27.4 (+3.0) | -16.9 (-1.0) | n | nYnY | 22/5/20 | 0/0 | 149.6 | no |
| LNH03 | LO | 1 | yes | 100.7 | 25.5 (+1.1) | -15.0 (+0.9) | Y | nYnY | 3/21/9 | 5/2 | 149.3 | no |
| LNH03 | LO | 2 | yes | 101.1 | 26.7 (+2.3) | -15.1 (+0.8) | Y | YYYY | 0/25/6 | 5/2 | 143.2 | no |
| NYT6_L4_renko_14 | NY | 1 | no | 104.5 | 34.4 (+10.0) | -24.5 (-8.6) | n | YYYY | 0/21/1 | 3/0 | 132.2 | no |
| NYT6_L4_renko_14 | NY | 2 | no | 105.8 | 38.8 (+14.3) | -30.5 (-14.6) | n | nnnn | 2/18/1 | 2/0 | 144.1 | no |
| LNH02 | LO | 1 | yes | 101.6 | 25.3 (+0.9) | -15.1 (+0.8) | Y | YYYY | 12/12/7 | 6/6 | 151.6 | no |
| LNH02 | LO | 2 | yes | 102.3 | 26.5 (+2.0) | -15.2 (+0.7) | Y | YYYY | 10/16/7 | 6/6 | 161.8 | no |
| LNE07 | LO | 1 | yes | 102.2 | 27.9 (+3.4) | -18.6 (-2.6) | n | nnnn | 13/26/13 | 6/6 | 138.2 | no |
| LNE07 | LO | 2 | yes | 102.7 | 30.2 (+5.8) | -17.7 (-1.8) | n | YYYY | 16/23/3 | 6/5 | 151.3 | no |
| NPD01 | NP | 1 | yes | 99.8 | 30.7 (+6.2) | -16.4 (-0.5) | n | nnnn | 19/23/18 | 1/1 | 130.4 | no |
| LND10 | LO | 1 | yes | 102.2 | 25.8 (+1.4) | -18.4 (-2.5) | n | YYYY | 14/29/23 | 3/3 | 147.7 | no |
| LND10 | LO | 2 | yes | 102.5 | 26.1 (+1.7) | -18.4 (-2.5) | n | YYYY | 15/30/13 | 2/2 | 147.0 | no |
| V3C48 | AS | 1 | yes | 102.7 | 24.9 (+0.5) | -16.4 (-0.5) | n | YYYY | 13/23/1 | 5/3 | 154.3 | no |
| V3C48 | AS | 2 | yes | 103.1 | 27.4 (+2.9) | -16.4 (-0.5) | n | YYYY | 2/24/2 | 4/2 | 154.3 | no |
| LNF10 | LO | 1 | yes | 100.6 | 25.3 (+0.9) | -15.9 (+0.0) | n | nYnY | 23/29/16 | 3/2 | 155.1 | no |
| LNF10 | LO | 2 | yes | 100.7 | 26.7 (+2.3) | -15.9 (+0.0) | n | YYYY | 19/29/19 | 2/1 | 155.1 | no |
| OOS7_kagi_20 | AS | 1 | no | 100.2 | 25.4 (+1.0) | -16.6 (-0.7) | n | nnnn | 30/30/30 | 3/3 | 149.9 | no |
| OOS7_kagi_20 | AS | 2 | no | 100.3 | 25.4 (+1.0) | -16.5 (-0.6) | n | nnnn | 30/30/29 | 3/3 | 150.3 | no |
| LNB02 | LO | 1 | yes | 101.2 | 25.3 (+0.9) | -19.6 (-3.7) | n | nnnn | 12/25/7 | 3/3 | 150.9 | no |
| LNB02 | LO | 2 | yes | 100.6 | 26.2 (+1.7) | -19.6 (-3.7) | n | nnnn | 10/16/7 | 3/3 | 145.9 | no |
| LAD3_pnf_14_3 | NY | 1 | no | 102.4 | 24.7 (+0.3) | -15.0 (+0.9) | Y | nnnn | 27/25/13 | 3/1 | 154.4 | no |
| LNI07 | LO | 1 | yes | 101.4 | 27.3 (+2.9) | -20.2 (-4.3) | n | nYnY | 17/28/1 | 0/0 | 148.7 | no |
| NK2 | NY | 1 | no | 101.5 | 24.6 (+0.2) | -18.8 (-2.9) | n | YYYY | 23/2/3 | 6/6 | 162.8 | no |
| LNG04 | LO | 1 | yes | 103.0 | 26.0 (+1.6) | -16.2 (-0.3) | n | nnnn | 30/30/25 | 6/5 | 147.2 | no |
| NPD12 | NP | 1 | yes | 99.7 | 24.5 (+0.1) | -17.4 (-1.5) | n | nnnn | 30/30/22 | 6/6 | 162.0 | no |
| LNJ05 | LO | 1 | yes | 101.8 | 24.4 (+0.0) | -18.1 (-2.2) | n | YYYY | 28/29/26 | 8/8 | 157.4 | no |
| LNC05 | LO | 1 | yes | 102.7 | 29.4 (+5.0) | -18.1 (-2.2) | n | nnnn | 13/21/11 | 5/4 | 155.7 | no |
| MX48 | AS | 1 | yes | 101.8 | 24.7 (+0.3) | -18.4 (-2.4) | n | YYYY | 23/12/22 | 4/3 | 154.8 | no |
| LNE02 | LO | 1 | yes | 101.4 | 25.7 (+1.3) | -17.8 (-1.9) | n | YYYY | 16/26/12 | 3/3 | 147.7 | no |
| NYB17_pnf_10 | NY | 1 | no | 102.8 | 29.1 (+4.6) | -20.2 (-4.3) | n | YnYn | 18/22/7 | 2/1 | 141.4 | no |
| MX26 | AS | 1 | yes | 101.0 | 26.7 (+2.3) | -14.9 (+1.0) | Y | YYYY | 2/5/3 | 3/3 | 155.7 | no |

Verdict: no cell lowers whole-book DD below v102 (best change +0.0k); 7 rows reach a ww gain >= 0.5k but each fails luck on v102 or held-out. Buildable passes: 0; not-buildable passes: 0.

## ADDENDUM: swap at equal risk (add a cell AND take lots off the books; EX-GATE, in-sample, exact session sets)

Method: v102 + (exact add set minus v102 session set) + (exact reduction set minus v102 session set). Reduction sets TL3_EXF_R397_RED_* (23 sets: the stream lots lowered by 1 or 2, or the book removed, event file lots rewritten, stack caps rescaled for the remaining lots; MX16 / N0122 / V2_pnf_7_1 / NY-FIB / NMC01 / NMA04 / NMA06 / NMD03 / NP-BOND / NP-DOW / LNC08 / LNA03 / LNH07). The add sets are the R396 (x1) / R395 (x2) exact adds. Cross-session pairs are exact because the sessions are separate sets; in-session pairs would need a combined build (shared caps, chop hook), none of the top five is in-session.
1334 combinations scored (58 adds x 23 reductions) plus the reductions alone; selection: income >= 97%, DD down >= 0.5k, ww and wd not worse by > 0.5k: 5 swaps (the pick is from ~1,300 pairs, so the gates below matter more than the rank).

### Lots down alone (exact, income >= 97%)

| reduction | income % | DD k | ww k | wd k | DD change | ww change | wd change |
|---|---|---|---|---|---|---|---|
| NMA06 -2 | 97.2 | 23.2 | -17.1 | -22.4 | -1.20 | -1.24 | +1.19 |
| NMA06 -1 | 98.3 | 23.2 | -17.1 | -22.4 | -1.20 | -1.24 | +1.19 |
| MX16 -2 | 97.0 | 23.6 | -16.8 | -23.6 | -0.78 | -0.87 | +0.00 |
| LNC08 -1 | 99.7 | 23.6 | -15.9 | -23.6 | -0.78 | +0.04 | +0.00 |
| NP-DOW -1 | 99.3 | 23.9 | -15.9 | -22.2 | -0.49 | +0.00 | +1.47 |
| N0122 off | 97.8 | 24.2 | -15.4 | -23.6 | -0.23 | +0.49 | +0.00 |
| NMC01 -1 | 98.9 | 24.2 | -15.9 | -23.6 | -0.19 | +0.00 | +0.00 |
| MX16 -1 | 99.5 | 24.4 | -15.9 | -23.6 | +0.00 | +0.00 | +0.00 |
| NMD03 -2 | 98.3 | 24.4 | -15.6 | -23.6 | +0.00 | +0.30 | +0.00 |
| NMD03 -1 | 99.6 | 24.4 | -15.9 | -23.6 | +0.00 | +0.00 | +0.00 |
| V2_pnf_7_1 -1 | 98.9 | 24.4 | -15.8 | -23.6 | +0.00 | +0.10 | +0.00 |
| N0122 -1 | 99.5 | 24.4 | -15.9 | -23.6 | +0.00 | +0.00 | +0.00 |
| LNA03 -1 | 99.8 | 24.4 | -16.9 | -23.6 | +0.00 | -0.99 | +0.00 |
| V2_pnf_7_1 -2 | 98.5 | 24.5 | -15.8 | -23.6 | +0.04 | +0.10 | +0.00 |
| NP-BOND -1 | 99.1 | 24.5 | -15.8 | -23.6 | +0.06 | +0.15 | +0.00 |
| NY-FIB -1 | 97.2 | 24.8 | -17.2 | -23.6 | +0.35 | -1.31 | +0.00 |
| NMA04 off | 98.5 | 25.2 | -14.6 | -23.7 | +0.80 | +1.26 | -0.06 |
| LNA03 -2 | 98.7 | 25.9 | -16.3 | -23.8 | +1.45 | -0.39 | -0.17 |
| LNC08 off | 97.6 | 26.3 | -19.6 | -24.6 | +1.91 | -3.69 | -0.98 |
| LNH07 off | 99.0 | 27.4 | -16.5 | -23.6 | +2.96 | -0.57 | +0.00 |

### Best five swaps and their gates

| add + reduction | buildable | income % | DD k (chg) | ww k (chg) | wd k (chg) | luck v102 | held-out s/d | nested s/d | WF (base 155.4) | KO delta 04-30 / 05-01 | KO add own 04-30 / 05-01 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LNH02 x1 + NP-DOW -1 | yes | 100.9 | 23.1 (-1.28) | -14.9 (+1.03) | -21.4 (+2.27) | 30 | 8/8 | 7/7 | 165.1 | Y / Y | Y / Y |
| NPD12 x1 + NMA04 off | yes | 98.2 | 23.3 (-1.12) | -16.2 (-0.25) | -21.2 (+2.42) | 30 | 8/8 | 7/7 | 158.3 | n / n | n / n |
| NFA x1 + MX16 -2 | no | 99.5 | 23.6 (-0.82) | -15.5 (+0.40) | -23.6 (+0.04) | 30 | 5/8 | 1/4 | 153.9 | n / n | n / n |
| LNJ05 x2 + LNH07 off | yes | 101.3 | 23.8 (-0.63) | -13.9 (+1.99) | -23.6 (+0.00) | 30 | 7/6 | 6/5 | 157.3 | n / n | Y / Y |
| LNH02 x1 + NY-FIB -1 | yes | 98.8 | 23.8 (-0.60) | -15.9 (-0.03) | -22.8 (+0.80) | 30 | 6/7 | 2/3 | 155.2 | n / n | Y / Y |

### The one swap that passes every gate: LNH02 x1 (London) + NP-DOW lots -1 (NP)
- LNH02 = London cell, row from London_LNH_sel.csv, filter vr1000_1.3+B_adx_di, no L2 token (buildable); 1-lot own net +70.1k. NP-DOW from 6 to 5 lots (halved rows 3 -> 2).
- Whole book: income 100.9%, DD 23.1k (-1.3k), worst week -14.9k (+1.0k), worst day -21.4k (+2.3k).
- Luck of the pair on v102 / v93 / v96: 30 / 28 / 29. Held-out 8 / 8, nested 7 / 7, WF 165.1 vs 155.4. Knock-out passes on the delta and on the add own series from both 04-30 and 05-01.
- Ladder: LNH02 x1 + NP-DOW -2: income 98.6%, DD 24.2k, ww -15.9k, luck 30 (DD gain mostly gone); LNH02 x2 + NP-DOW -1: DD 25.6k, luck 25; LNH02 x2 + NP-DOW -2: DD 25.3k. So x1 with -1 is the point.
- Caution: the DD gain is shared: NP-DOW -1 alone is DD -0.5k, wd +1.5k, ww 0.0; LNH02 x1 alone is DD +0.9k, ww +0.8k. The pair was found among ~1,300 combinations, so a held-out check on later data (the next weeks) is the real test.

Other top swaps: NPD12 x1 + NMA04 off: DD -1.1k, wd +2.4k, income 98.2%, luck 30 (v93 / v96 29 / 30), held-out 8/8, WF 158.3, but KO fails (the delta and the add own series: NPD12 own 1-lot net -14.3k); LNJ05 x2 + LNH07 off: DD -0.6k, ww +2.0k, income 101.3%, held-out 7/6, luck 30 / 29 / 30, KO delta fails; NFA + MX16 -2 not buildable (NFA); LNH02 x1 + NY-FIB -1: DD -0.6k, held-out 6/7.

## ADDENDUM 2: discipline checks on the swap LNH02 x1 + NP-DOW -1 (EX-GATE, in-sample)

1. PLACEBO (1,000 draws): each add's daily P&L shuffled within half-year blocks, same grid (58 adds + none) x (23 reductions + none), best pair by the same gates (income >= 97%, ww and wd not worse, DD gain). Observed best: DD gain 1.28k (this pair; next NFA x1 + MX16 -2 0.82k). Placebo best-pair DD gain: median 1.11k, p90 1.67k, p99 2.03k, max 2.57k. P(placebo best >= 1.28k) = 0.29. A best of ~1,300 pairs lowering DD by 1.3k is NOT unusual.
2. DEEP WINDOWS EXCLUDED (the five episodes, days removed): v102 DD 22.04k, pair DD 22.99k (WORSE by 0.95k); worst week -15.91k vs -14.88k (pair better by 1.0k); worst day -22.04k vs -21.24k; income 100.7%. Excluding the windows +-7 days: v102 DD 27.81k, pair 26.92k (better 0.9k). The pair earns +7.4k inside the five windows (LNH02 +4.3k, NP-DOW -1 +3.1k): the DD gain is made inside the windows it was selected on.
3. WEEK-BLOCK BOOTSTRAP (2,000 draws): 1-week blocks P(pair DD < v102 DD) = 0.66, mean DD change -0.95k (p10 -4.3k, p90 +2.7k); 4-week blocks P = 0.66, mean -0.58k (p10 -3.2k, p90 +2.7k). Weak: about two in three.
4. FIRST-HALF-FIT FORWARD (grid fitted on 2023-09..2025-04-29, judged on 2025-04-30..2026-10): the top fitted picks (OOS8_mrenko_14 x2 + N0122 off, OOS8 + MX16 -1, NPD12 x2 + LNH07 off, LNH03 x1 + MX16 -2) all RAISE DD on the second half (+2.1k to +3.4k); NFA x1 + MX16 -2: -0.04k. Reverse (fit second half, judge first): picks fail too (+1.4k, -0.2k, +1.1k, +0.3k, +3.2k). LNH02 x1 + NP-DOW -1 itself is not a top fitted pick in either half, but lowers DD in BOTH halves (-1.28k first half, -0.81k second half; second-half ww +4.9k, wd +2.3k): the only consistent pair, but it was not chosen by the fit.
Reading: the pair's gain is within selection luck (placebo p 0.29), made inside the windows it was selected on, and the fit-first-half procedure does not find it. Treat as a lead for a later live-forward check, not a rule change.

5. LNH02 DOSSIER: London cell (cid LT1254), row lbrk_3_40 (London-open range break, 3-bar lookback, 40), trigger LAD_manual_macd_sigcross_native_64413_both_WITH, filter vr1000_1.3 + B_adx_di (no L2 token: L2 = N, volume ratio and ADX from bars), bracket e_t40_s60_T0_cd5 (target 40, stop 60, no time stop, cooldown 5), session London (entries 02:00-08:29 ET), 1,150 events (long share 52.5%), event file /mnt/l2/l2vast/_major_f/ev/HF_LNH02.parquet, exact 1-lot set TL3_HF_LNH02 (19,922 trades, win rate 46.1%, net +69.7k); add set TL3_EXF_R396_DIV_LO_LNH02_x1_TG (London stack loss cap scaled to 15 lots, 21,600 x 15 / 14). November events from the event file: 2026-11-06: 02:21:53 short, 04:50:53 short; 2026-11-09: 02:17:22 short, 03:38:25 long, 07:47:30 long; 2026-11-10: none (exact engine fills end 2026-10-31). Knock-out (own exact 1-lot, k$ H0..H4): 04-30 boundaries 2.1 / 14.0 / 14.7 / 28.3 / 1.2 (H1/H0 669%, H2/H0 698%); 05-01 boundaries 4.4 / 11.7 / 13.9 / 27.9 / 3.0 (267%, 315%): PASS both, but H0 (the last half-year) is only +2.1k to +4.4k against H3 +28k: the cell has faded recently.

6. ALL-BOOK REMOVAL TABLE (exact session sets with one book removed from v102, income / DD / ww / wd without it; "book worth" = v102 minus without: negative DD = the book lowers DD; luck of the book as a series on the without book, bar 27 of 30). Sources: EX-NYPM TL3_EXN_RM_* (NY AM five books, NP NPA02 / NPA10) and my TL3_EXF_R397_RED_* book-off sets; the EX-NYPM RM_AS_* / RM_LO_* sets are still running (queue head) and are added when they land.

| session | book | income k without | DD k without | ww k without | wd k without | book worth: DD | ww | wd | income | luck |
|---|---|---|---|---|---|---|---|---|---|---|
| AS | N0122 | 4263 | 24.2 | -15.4 | -23.6 | +0.23 | -0.49 | +0.00 | +94 | 20 |
| LO | LNC08 | 4253 | 26.3 | -19.6 | -24.6 | -1.91 | +3.69 | +0.98 | +104 | 29 |
| LO | LNH07 | 4314 | 27.4 | -16.5 | -23.6 | -2.96 | +0.57 | +0.00 | +43 | 30 |
| NP | NPA02 x4 | 4253 | 24.9 | -17.2 | -23.6 | -0.51 | +1.27 | +0.00 | +104 | 29 |
| NP | NPA10 x2 | 4304 | 24.7 | -16.4 | -24.7 | -0.24 | +0.45 | +1.02 | +54 | 29 |
| NY | NMA04 | 4292 | 25.2 | -14.6 | -23.7 | -0.80 | -1.26 | +0.06 | +66 | 29 |
| NY | NMA04 | 4292 | 25.2 | -14.6 | -23.7 | -0.80 | -1.26 | +0.06 | +66 | 29 |
| NY | NMA06 | 4040 | 30.1 | -19.6 | -21.6 | -5.67 | +3.71 | -1.99 | +318 | 30 |
| NY | NMC01 | 4010 | 28.9 | -20.5 | -22.3 | -4.44 | +4.62 | -1.34 | +347 | 30 |
| NY | NMD03 | 3786 | 29.5 | -23.9 | -23.6 | -5.08 | +7.97 | +0.00 | +572 | 30 |
| NY | NY-FIB | 4026 | 28.9 | -17.8 | -23.9 | -4.46 | +1.88 | +0.24 | +331 | 30 |

Reading: removing NMA04 lowers worst week by 1.3k (ww -14.65k) but costs 0.8k DD and 66k income (NMA04 is the one NY AM book whose removal helps ww); NMA06, NMC01, NMD03 and NY-FIB are each worth 4.4-5.7k DD; LNH07 3.0k DD; LNC08 1.9k DD and 3.7k ww; NPA02 x4 only 0.5k DD for 104k income; NPA10 x2 0.2k DD for 54k; N0122 is worth -0.2k DD (without it DD is 24.20k vs 24.42k, ww +0.5k) for 94k income.
