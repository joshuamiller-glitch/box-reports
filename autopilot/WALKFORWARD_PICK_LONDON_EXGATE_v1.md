# WALKFORWARD_PICK_LONDON_EXGATE_v1 (EX-GATE; the London picks on EX-LON's finished cells, catalogue 0735Z)
Same fixed rule as WALKFORWARD_PICK_EXGATE_v1 to v7: every two weeks (37 periods, 2025-07-03 to 2026-11-19) the pick uses only runs that ended before the period: loser = negative against the reference in any earlier half-year, pick = best average of the non-losers, else the reference; "sensitivity" = previous half-year only. Engine R = gross / (stop x 20 x lots) on the listed books, 2026-11-25 excluded, drawdown in exit order. Code: walkforward.py (copy walkforward_v2.py = same code, except that an empty trades file, which means zero trades that month, counts as no trades; needed for three GR2 NH runs whose December file is empty).
Data: EX-LON's runs (mirror /mnt/l2/l2vast/_exgate_box1/runs_mirror/exlon): near-target rules NH copy (15 sets, 29 months), London KO bare copy gates (4 GLMAIN + 8 GR2) and per-book brakes (18 GBR), London lab no-halt gates (4 GLMAIN + 8 GR2) and per-book brakes (9 GBR). The NHSCR screens (EX-LON's) are not part of this pick.
## Results (total R / worst drawdown R over the 37 periods; the "reference" row is what the chain is compared with)
| pick | chain (main rule) | reference | best fixed set in hindsight (not a pick) | switches / periods on reference |
|---|---|---|---|---|
| near-target rules, lab NH copy (15 sets) | 41.73 R / 9.21 | no rule 42.49 / 9.44 | XG8 42.75 / 9.12 | 4 switches, 0 on reference |
| KO bare copy, gates (12 sets) | 217.89 / 15.67 (= no gate in all 37 periods) | no gate 217.89 / 15.67; live gate ST70 3m fixed 14.89 / 12.96 | GLMAIN ZLEMA8 5m 37.57 / 11.48 | 0 switches, 37 of 37 on reference |
| KO bare copy, per-book brakes (18) | 14.50 / 12.96 | live gate 14.89 / 12.96 | kolnb07 with L50flow240 24.61 / 13.24 | 13 switches |
| lab NH copy, gates incl GR2 (12 sets) | 42.49 / 9.44 (= no gate in all 37 periods) | no gate 42.49 / 9.44; live gate fixed 15.01 / 6.41 | GR2 RSI2 10m 38.75 / 8.14; GR2 ATRX3m 35.85 / 6.14 | 0 switches, 37 of 37 on reference |
| lab NH copy, per-book brakes (9) | 12.51 / 6.78 | live gate 14.85 / 6.41 | kolnb09 with RSI7 20.74 / 7.47 | 3 switches |
## Reading (facts only)
- None of the five picks beats its reference by the rule: the near-target chain loses 0.76 R and has 0.23 R less drawdown than no rule; both gate picks stay on the reference in every period (no gate is never beaten by an earlier-period non-loser); the brake picks lose 0.39 R (KO) and 2.34 R (lab NH) against the live gate.
- In the two gate picks the live gate (ST70 3m) costs a lot against no gate over these 37 periods: KO bare copy 14.89 R against 217.89 R, lab NH 15.01 against 42.49 (the live-gate drawdown is lower: 12.96 against 15.67 and 6.41 against 9.44). The KO difference (203 R) is large; I have not verified that the KO2 reference run and the GLMAIN gate runs share every setting other than the gate (EX-LON to confirm).
- The best fixed sets in hindsight are shown for scale only; they were not available to the chain.
Files (relay_export, new names): PICKWF_LONDON_{NT_NH,KO2_GATES,KO_BRAKES,LAB_NH2_GATES,LAB_NH_BRAKES}_{periods,summary,fixed_top8}_v1.csv.
