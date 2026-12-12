# 16:00Z TABLE (W-OPS, 12 Dec 2026): which family / mix reads the perfect manager best, per decision, per session, scored on days it did not train on. CANONICAL SIMULATOR ONLY (autopilot/POLICY_SIM_CANONICAL.md; code code/wops_policy_sim_v2.py + code/wops_table_1600.py; raw /mnt/l2/l2vast/_wops_scratch/table1600.txt).
READ THIS FIRST. (1) ROW-LEVEL numbers (AUC, F1, precision/recall, the "+15.4k a day", the scoreboard gains) are flattered by the label construction and are SUPERSEDED for any dollar statement; all earlier policy numbers from the three older simulators are superseded. (2) The dollars below are POLICY-SIMULATED on the live path (CHAIN / PATH level, not the exact engine). EX-LON's gap diagnosis (MORNING.md 16:00Z) shows chain-level dollars are only about 0.2-0.3 of exact (KO-FIB HC60 chain +79.9k vs exact +17.8k; KO-RVWB A chain +67.4k vs exact -20.8k): USE SIGNS AND RANKS ONLY, never the size. (3) One week (7-11 Dec), five test days, leave-one-day-out, thresholds from the other four days (known small leak). Gain = policy minus the live manager's own result, dollars a day, mean of five days; "worst" = worst day of the five. Threshold rules T05 / T2 = top 0.5% / 2% of in-profit training seconds (precision-target rules never fire on EX-LON's probabilities; dollar-best grid is optimistic and omitted here: see POLICY_SIM_CANONICAL.md). Decision BOOK = book_part signal, half the lots (a 1-lot trade books it); decision EXIT_ALL = exit_all signal, all lots; TIGHTEN is unpriced (cannot be scored in dollars).

## BY SESSION AND FIT (T2 / T05 gain a day; sign agreement in bold words)
| session | decision | fit all-252 (EX-LON, 4 models) | fit 180 in-table (EX-LON, 5 models) | EX-NYPM (NY, 3 models) | verdict |
|---|---|---|---|---|---|
| London | BOOK | +7.6k to +10.4k a day, 4 of 4 models, both rules | +4.8k to +9.3k, 5 of 5 | n/a | POSITIVE on every model and both fits (a LEAD) |
| Asia | BOOK | -1.8k to -5.8k, 8 of 8 cells | -3.2k to -7.5k, 10 of 10 | n/a | NEGATIVE on every model and fit: leave Asia as is |
| NY AM | BOOK | n/a | n/a | +3.1k to +8.1k, 6 of 6 cells | POSITIVE (a LEAD; NY only 3 models, one fit) |
| NY PM | BOOK | n/a | n/a | -1.8k to +1.4k (about zero; 5 of 6 cells slightly negative) | NO GAIN: leave NY PM book as is |
| London | EXIT_ALL | +2.7k to +14.6k, 8 of 8 positive | -1.5k to +14.9k, 9 of 10 positive | n/a | positive on mean, but the same models lose big on single days (see worst) |
| Asia | EXIT_ALL | -17.5k to +7.8k, 6 of 8 negative | -14.2k to +2.3k, 9 of 10 negative | n/a | mostly NEGATIVE |
| NY AM | EXIT_ALL | n/a | n/a | +0.5k to +10.4k, 6 of 6 positive | positive on mean (LEAD) |
| NY PM | EXIT_ALL | n/a | n/a | -4.2k to -0.3k, 6 of 6 negative | NEGATIVE: leave NY PM as is |

Exit_all by session has the same pattern as BOOK (London and NY AM positive, Asia and NY PM negative) but its WEEK total flips sign with the model and rule, because on 10 and 11 Dec single exit_all fires on 18-24-lot trades cost -26k to -37k a day (worst day of five -2k to -37k; BOOK worst -0.2k to -13k). So exit_all = NOT A RESULT at the day level; BOOK = lead.

## BY MODEL: gain a day (T05 / T2), worst day of the five (BOOK decision, half lots)
| fit | model | T05 mean (worst) | T2 mean (worst) | Asia | London / NY |
|---|---|---|---|---|---|
| all-252 | lgb_nq (NQ path only) | +4.0k (-3.8k) | +3.6k (-2.4k) | -5.3k / -4.0k | London +9.2k / +7.6k |
| all-252 | lgb_nq_xmkt (+1-minute cross-market) | +6.1k (-5.3k) | +5.0k (-2.2k) | -3.4k / -3.9k | London +9.5k / +8.9k |
| all-252 | logistic_xmkt | +5.7k (-2.4k) | +3.4k (-2.1k) | -4.7k / -5.8k | London +10.4k / +9.2k |
| all-252 | mix (lgb, xgb, logistic) | +7.6k (+0.3k) | +3.6k (-2.2k) | -1.8k / -5.3k | London +9.4k / +8.9k |
| 180 | lgb_nq | +4.6k (-3.8k) | +1.5k (-3.0k) | -4.4k / -5.7k | London +9.0k / +7.1k |
| 180 | lgb_nq_xmkt | +3.9k (-6.5k) | +2.8k (-2.2k) | -5.1k / -5.9k | London +9.0k / +8.6k |
| 180 | logistic_xmkt | +1.6k (-13.1k) | +0.8k (-6.9k) | -3.2k / -7.3k | London +4.8k / +8.1k |
| 180 | xgb_xmkt | +1.5k (-9.0k) | +2.6k (-3.0k) | -5.4k / -5.4k | London +6.9k / +8.0k |
| 180 | mix | +5.0k (-4.0k) | +1.4k (-2.0k) | -4.3k / -7.5k | London +9.3k / +8.9k |
| EX-NYPM | LGBM state | +5.0k (-1.1k) | +4.9k (-2.1k) | NY AM +3.6k / +5.8k | NY PM +1.4k / -0.9k |
| EX-NYPM | RF state | +6.0k (-3.3k) | +7.2k (-4.5k) | NY AM +6.0k / +7.3k | NY PM -0.1k / -0.1k |
| EX-NYPM | logistic state | +1.8k (-2.7k) | +6.3k (-6.0k) | NY AM +3.1k / +8.1k | NY PM -1.3k / -1.8k |
Per day (T2, BOOK, all-252 mix): +6.2k, +3.3k, +8.5k, -2.2k, +2.4k (Mon..Fri); every model has 1 or 2 negative days of five, 10 Dec the usual one; the worst day of the five under the policy is -2k to -13k (live worst day -59k on the same 252 trades; the policy does not touch the large-lot losses). Per-session per-day lines: raw file above.

## WHICH FAMILY READS BEST (plain)
- No family wins: on the BOOK decision the ranking by dollars changes with the threshold rule and the fit (all-252 best T05: mix +7.6k, lgb_xmkt +6.1k; 180 best T05: lgb_nq +4.6k; NY best T2: RF +7.2k). Differences between families are inside the day-to-day noise of five days. The 1-minute cross-market inputs do not separate the families (lgb_nq vs lgb_nq_xmkt: +4.0k vs +6.1k T05 on 252, +4.6k vs +3.9k on 180).
- The robust pattern is by SESSION, not by model: book part of the position when in profit helps in London and NY AM, hurts in Asia, does nothing in NY PM. EXIT_ALL carries the same session pattern but its total flips with model/rule and it has -26k to -37k single days on large lots.
- TIGHTEN: not priced here. Fit 252 vs 180: the 180 fit is lower and noisier on logistic/xgb (worst day -13.1k), the settings for Sunday come from the 180.
- All of this is a LEAD at chain level (signs and ranks). Nothing here is exact-confirmed; the spec does not take a setting from it.
