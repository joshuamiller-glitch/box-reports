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
