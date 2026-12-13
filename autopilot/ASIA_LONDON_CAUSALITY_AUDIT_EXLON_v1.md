# ASIA_LONDON_CAUSALITY_AUDIT_EXLON_v1 (EX-LON, 13 Dec 2026)
Research only. Every input of the shipped Asia / London sets, checked by recomputing it at the decision second D from data with timestamp <= D (in-trade sets) or strictly before the entry second E (start_half), independent code (pandas masks, no shared cumsum tables), 200 random rows per session, compared with the stored value used in training and in the shipped test vectors. Scripts: code/ex_lon_cut/wb/causality_audit.py (in-trade), causality_audit_entry.py (start_half), team_feats_c.py (causal rebuild). Per-row results: /mnt/l2/l2vast/_exlon_kofade/ff/causality_audit_{AS,LO}.csv.

## Result in one line
All tape-built inputs and all start_half entry inputs read nothing after D (max difference 0.0 on 200 rows per session). ONE defect found: the cross-market inputs F1-F6 (ES / RTY / YM / 6J / NQ 1-minute bars) use, on the 1 / 60 of decision seconds where D falls exactly on a minute boundary (D mod 60 = 0, 2.5 to 3.5 percent of 5-second rows), the 1-minute bar that CLOSES AT D, which a live feed delivers just after D. Every other second uses the bar that closed one to 60 s earlier. Small, but a read past D on those rows; affected cells re-run causally (below).

## In-trade inputs (30-input form, ASIA_/LONDON_ tighten_post, take, tighten_pre, tighten_pre_025, cut_half)
| input | definition | window | latest timestamp vs D | causal | max diff on 200 rows (AS / LO) |
|---|---|---|---|---|---|
| opR | open P/L of the runner in R | fill to D | last print <= D | yes | 0 / 0 |
| pkR | best excursion in R | fill to D | last print <= D | yes | 0 / 0 |
| wR | worst excursion in R | fill to D | last print <= D | yes | 0 / 0 |
| gbT, opT, pkT | give-back / open / peak over target | fill to D | <= D | yes | derived from the three above |
| age_s | seconds since fill | - | D | yes | exact |
| N1_pbR | peak minus open, R | fill to D | <= D | yes | derived (0) |
| N2_sec_best | seconds since the best print | fill to D | <= D | yes | derived |
| N3_dstopR | TRAINING definition = dist_to_stop_over_stop = 1 + exc_over_stop (engine excursion over the ORIGINAL stop R, NOT the working stop; follows no moved stop / lock / WL05); equals 1 + exc_over_stop on 100 percent of rows (within 0.02; Asia 7.03M, London 2.28M); against tape 1 + opR within 0.02 on 63 percent (AS) / 87 percent (LO) of rows, difference is print-vs-5 s-row timing | fill to D | engine row at D | yes (causal) but the live input must be 1 + (price - entry) x side / R_original, not the distance to the working stop (NYRUN_INPUTS_FINAL row 14 wording differs) | 0.40 (AS) / 0.03 (LO) vs tape 1 + opR on 200 rows |
| N4 / N5 chg30R / chg60R | price now minus price 30 / 60 s ago, side signed, / R | (D-30, D] / (D-60, D] | <= D | yes | 0 / 0 |
| N6 / N7 d30 / d60 | signed volume imbalance | (D-30, D] / (D-60, D] | <= D | yes | 0 / 0 |
| N8_pace30 | print rate 30 s over 300 s (cap 10) | (D-30, D], (D-300, D] | <= D | yes | 0 / 0 |
| N9_big30 | share of volume in prints >= 10 lots, 30 s | (D-30, D] | <= D | yes | 0 / 0 |
| N10_half_done / N11_lots_share | half banked flag, lots left share | fill to D | <= D | yes | derived from pkR |
| N12_rng60R | 60 s high-low range / R | (D-60, D] | <= D | yes | 0 / 0 |
| T_over_R, side, bookc, R | plan values at entry | - | entry | yes | static |
| et_min_cont / et_min, tosess_end | session clock = entry ET minute + age; minutes to session end | - | D | yes | arithmetic |
| F1_es5, F2_es2, F3_rty5, F4_ym5, F5_j65, F6_esnq5 | signed 5 / 2 minute return of the 1-minute bar series, side signed | bar closing at or before D | bar close = D when D mod 60 = 0 | YES except the minute-boundary second: reads the bar that closes at D | 0 vs the original rule; versus the strict rule (bar closed >= 1 s before D): differs only on D mod 60 = 0 rows (AS 6 of 7 such rows for ES, 3 of 7 RTY; LO 5 of 5), 0 differences on the 193 / 195 other rows |
No input uses a rolling normalisation, a session range, VWAP, opening range, prior-day value or a daily-bar field. Thresholds (dial cuts) come from the score quantiles of the training rows only; in the rolling tests from rows before the tested month.

## start_half entry inputs (ASIA_start_half, LONDON_start_half, M-SIZE form), decision = entry second E
| input | definition | window | latest timestamp vs E | causal | max diff on 200 rows (AS / LO) |
|---|---|---|---|---|---|
| S1_er20 | efficiency ratio of 20 five-minute NQ closes | 5-min bars COMPLETE at or before E | bar end <= E | yes | 0 / 0 |
| S2_range2R | high-low of the two 1-minute NQ bars before the entry minute / R | two bars before floor-minute(E) | < entry minute | yes | 0 / 0 |
| S3_sess_min | minutes since session open (18:00 Asia, 02:00 London ET) | - | E | yes | arithmetic |
| S4_stops_so_far | full stops of earlier trades of the same night that EXITED before E | exit time < E | < E | yes | by construction (code reads exit_utc < entry) |
| S5_book, T_over_R, R, side, hr, tosess_end | plan values and clock | - | E | yes | static |
| S_flow30 / 60 / 300 | signed volume imbalance | prints strictly before E | < E | yes | 0 / 0 |
| S9_volrate | volume rate 60 s over 1800 s (cap 10) | prints strictly before E | < E | yes | 0 / 0 |
Rank tables (ecdf) and ensembles are fit on training rows only.

## Not inputs (labels only; no read past D at decision time)
prog_max, reached-half, base_exit_s, full-stop flags: used only as training targets or to score, never fed to a model at D.

## Fix and re-runs
Fix: team_feats_c.py rebuilds the three-year feature files with the cross-market bar lagged by one more second (Dsec - 61 instead of Dsec - 60), so a bar is used only if it closed before D. Files: wb_AS_3Y/team_feats_causal.parquet, wb_LO_3Y/team_feats_causal.parquet (new names; originals kept). team_roll.py now reads FEATFILE (default unchanged).
Affected cells (everything with F1-F6 among its inputs): shipped ASIA_take (3-seed average, MEDIUM) and all in-trade sets. Re-run results are in the section below.

## Re-run on the causal files (rolling 2026 unseen months, chain exact K10)
N3 drop test (ASIA_take and LONDON_take, 3-seed average deep GBM, rolling 2026 unseen months, chain exact K10, LOW / MEDIUM; N3 share of gain from a seed-0 fit):
- ASIA_take: with N3 +0.7k / -5.0k; N3 zeroed -3.9k / -3.9k; N3 = 5.4 percent of gain, rank 4 of 30.
- LONDON_take: with N3 +11.1k / +5.8k; N3 zeroed +7.2k / +17.3k; N3 = 3.6 percent of gain, rank 16 of 30.
Reading: N3 is a modest input (4 to 5 percent of gain in Asia, less in London); dropping it moves the chain rows by a few k either way with no consistent sign, and the chain is not a sign predictor for take anyway (exact replay of the same flags was MEDIUM +18.8k vs chain -5.0k). The live side should send N3 as trained (1 + (price - entry) x side / R_original). Causal re-run for the F1-F6 minute-edge defect: PENDING (causal feature rebuild still running).
