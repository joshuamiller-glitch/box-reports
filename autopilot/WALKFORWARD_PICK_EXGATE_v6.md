# WALKFORWARD_PICK_EXGATE_v6 (EX-GATE; NY AM NEAR-TARGET rules: full-span table and the walk-forward of the pick; same rule and definitions as v1 to v5: 183-day window, loser = negative R against no rule in ANY earlier calendar half-year, sensitivity = previous half-year only, 14-day decisions 2025-07-03 to 2026-11-19, 37 periods, no rule never a pick; fixed before any result was looked at)
Data: EX-NYPM's NY AM engine (S1B-COMB_NY_LL5, 17 books, ONE history of 30 months 2024-07..2026-12, R0 = S1B-COMB_NY_LL5_EXNYPM = no rule); the 15 near-target rule runs G1..G9 (give-back exit), L1..L3 (late locks), W1, W2 (winner-lock keeps), K1 (take at 0.95 of target), all 30 months done (450 month-jobs, all run by my two launchers on serverC threads of the 64-127 and 104-127 pools). R = gross / (stop x 20 x lots) with nt_tables.py's stops; entries on 2026-11-25 excluded (ex1125: the engine tape hole 14:40-17:00). Windows: last 6 months = tape end minus 183 days. Files (relay_export): NY_AM_neartarget_table_fullspan_ex1125_v1.csv and NY_AM_neartarget_perbook_fullspan_ex1125_v1.csv; PICKWF_NEARTARGET_NYAM_<periods|summary|fixed_top8>_v1.csv.
## Full span (30 months): R0 = 17,977 trades, +966.39 R, worst drawdown 33.52 R, worst week -16.57 R. Change against R0 on the same months
| rule | total R | change R | worst drawdown R | change dd | worst week R | net cost on target exits R | net gain on losers R | last 6 months: change R / change dd |
|---|---|---|---|---|---|---|---|---|
| G1 | 812.99 | -153.40 | 24.87 | -8.65 | -18.87 | 578.70 | 320.86 | -8.58 / +1.58 |
| G2 | 831.45 | -134.94 | 26.07 | -7.45 | -18.82 | 523.59 | 306.57 | -1.76 / +2.98 |
| G3 | 843.92 | -122.47 | 25.28 | -8.24 | -19.06 | 469.55 | 290.00 | -6.09 / +2.80 |
| G4 | 872.53 | -93.86 | 24.73 | -8.79 | -17.58 | 285.11 | 136.14 | -10.24 / +2.50 |
| G5 | 884.70 | -81.69 | 25.16 | -8.36 | -17.76 | 251.44 | 130.98 | -7.43 / +2.27 |
| G6 | 897.18 | -69.21 | 25.63 | -7.89 | -17.99 | 223.39 | 125.08 | -5.13 / +2.23 |
| G7 | 916.35 | -50.04 | 25.96 | -7.56 | -16.02 | 146.45 | 68.58 | -3.89 / +1.28 |
| G8 | 917.97 | -48.42 | 27.37 | -6.15 | -15.90 | 131.67 | 65.89 | -1.92 / +0.62 |
| G9 | 925.86 | -40.53 | 28.24 | -5.28 | -15.92 | 118.24 | 63.21 | -0.39 / +0.31 |
| L1 | 912.73 | -53.66 | 25.17 | -8.35 | -17.96 | 207.00 | 22.16 | -1.72 / +2.20 |
| L2 | 883.42 | -82.97 | 25.34 | -8.18 | -19.40 | 412.89 | 46.70 | +2.44 / +2.51 |
| L3 | 877.06 | -89.33 | 24.26 | -9.26 | -17.20 | 669.28 | 83.72 | -1.78 / -0.74 |
| W1 | 961.54 | -4.85 | 33.98 | +0.46 | -16.76 | 13.39 | 0.00 | -0.33 / -0.05 |
| W2 | 962.42 | -3.97 | 33.94 | +0.42 | -16.70 | 18.94 | 0.25 | +0.62 / +0.11 |
| K1 | 936.16 | -30.23 | 26.61 | -6.91 | -16.12 | 77.36 | 32.71 | -6.89 / +0.10 |
('net cost' = the R of R0 on the trades where R0 exited at Target and the rule did not, minus the rule's R on them; 'net gain' = the rule's R minus R0's on the trades where the rule exited and R0's trade was a loser; as nt_tables.py defines them.) Window caveat: the six-month column is the 2026-06-09 .. 12-09 window; the earlier four-month first block (Sep-Dec) looked favourable and does not hold on the whole span: every rule is below R0 on total R over the 30 months.
## Walk-forward of the pick
| row | trades | total R | worst drawdown R | worst week R | switches | fallback periods |
|---|---|---|---|---|---|---|
| CHAIN, main definition | 10,782 | +595.46 | 34.29 | -16.57 | 0 | 37 of 37 (no rule held throughout) |
| CHAIN, sensitivity (previous half-year only) | 10,855 | +595.06 | 34.29 | -16.57 | 1 | 27 of 37 |
| NO RULE (R0), same periods | 10,782 | +595.46 | 34.29 | -16.57 | | |
Hindsight-fixed over the same 37 periods (scale only): W2 +594.00 / 34.83, W1 +592.56 / 34.88, K1 +582.94 / 27.56, G9 +577.84 / 29.01, L1 +573.39 / 26.46, G7 +572.35 / 27.39, G8 +572.17 / 28.15, G6 +562.17 / 27.15.
WHY NO RULE QUALIFIED: change in total R against no rule by half-year (2024H2 / 2025H1 / 2025H2 / 2026H1 / 2026H2): W2 -0.76 / -1.35 / -0.12 / -1.89 / +0.15; W1 -0.42 / -1.09 / -0.33 / -2.87 / -0.14; K1 -15.03 / -1.80 / -4.59 / -3.14 / -5.67; G9 -12.23 / -11.31 / -8.75 / -11.51 / +3.27; L3 -19.40 / -24.81 / +2.15 / -50.84 / +3.57; L2 -20.08 / -29.01 / -10.01 / -27.24 / +3.37; G7 -16.55 / -12.03 / -10.67 / -11.16 / +0.38; G8 -15.67 / -10.80 / -11.08 / -12.39 / +1.51. Every rule lost against no rule in the first three half-years (L3 won only 2025H2), so under the main definition every rule is a loser at every decision date (the earlier half-years always include 2024H2 and 2025H1) and the chain holds no rule. The closest to qualifying are W1 and W2: their losses are small (-0.1 to -2.9 R per half-year) and they change almost nothing (net cost 13 to 19 R against 0 to 0.25 R gain, drawdown +0.4). The drawdown reductions (G, L, K: -5 to -9 R of worst drawdown) are paid for with 30 to 153 R of total R.
CONTEXT: NO random-block control exists for the near-target rules (EX-NYPM's NY_randblock table covers the gates F1, F2, F4 and PM2 with 5 seeds, not the rules). On the near-target, a rule that drops no signals (the engine rules act on open lots), a random-signal drop is not the right control; a control for them would be a random exit-time shift, not run.
Not run yet: NY PM near-target / gates (EX-NYPM's older months are still running), London near-target and the London KO copy on the no-halt runs (EX-LON).
