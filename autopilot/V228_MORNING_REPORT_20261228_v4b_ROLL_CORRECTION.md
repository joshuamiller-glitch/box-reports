# Morning report 28 December 2026: version 4b, ROLL-EVENING CORRECTION (written about 22:20Z; research only; points and contracts only)
This page corrects sections 3 and 4 of version 4 (which stays as posted). It replaces the post-hoc roll estimate ("about 712 points, 0.31 percent of E4 net at production lots") by the REBUILT corrected benchmark D8BENCH v3.2-roll, which an independent reader reproduced from the per-trade ledgers (intraday drawdown, worst-20 days and last-12-month drawdown were not reproduced: engine-internal marks).

## What the defect is
In the benchmark engines' Asia per-second arrays (built from one tick file per UTC day) the contract switches at 00:00 UTC inside the Asia session that starts on each of 14 roll evenings: a phantom jump of +183.5 to +326.75 points equal to the calendar spread (confirmed by two independent readers on the arrays and the monthly trade files; the first-print quote table and the micro-lane event packs carry the same switch). Differences against the published ledgers occur only on six trading days (2023-09-13, 2024-03-13, 2025-09-18, 2026-03-18, 2026-06-17, 2026-09-16) and nowhere else, in all 12 cells.

## Corrected benchmark rows (full window; published -> v3.2-roll; net / closing drawdown; worst week unchanged in all 12 cells)
| Row | Net | Closing DD |
|---|---|---|
| E4 at production lots | 229,868 -> 228,519 (-1,349, -0.59%) | 8,627 -> 8,673 |
| E4 at 50% | 134,807 -> 134,102 | 5,125 -> 5,178 |
| E4 capped at 3 | 120,880 -> 119,649 | 5,311 -> 5,654 |
| E4 equal-risk 25% | 76,505 -> 75,274 | 4,008 -> 4,241 |
| Bare at production lots | 230,531 -> 229,003 | 10,881 unchanged |
| Bare at 50% / capped 3 / equal-risk 25 | 131,795 -> 131,090 / 119,820 -> 118,589 / 76,458 -> 75,226 | capped 3 6,286 -> 6,629; equal-risk 25 4,503 -> 4,684 |
| Production reconstruction at production lots / 50% / capped 3 / equal-risk 25 | 63,200 -> 63,061 / 39,859 -> 39,669 / 41,020 -> 40,881 / 21,502 -> 21,363 | unchanged |
Why the effect is about twice the first estimate (-625 to -712): chain effects on the roll day. For E4 at production lots: four phantom target exits replaced by real session-end exits -709; seven AS-FLOW trades no longer taken because the book was still open -463; lot changes on later AS-PNF and AS-RSI trades -176. The ranking of E4, bare and the production reconstruction does not change in any cell. E4's closing drawdown rises by 233 to 343 at capped 3 and equal-risk 25, so its drawdown advantage over bare at those allocations is smaller.

## Micro lane (gross, without micro costs)
The lane results were priced from the same switched tape: 150 straddling lane trades (118 phantom targets, 31 phantom stops, 1 open). Rebuilt on the patched arrays: gross NQ-equivalent net 100,568 -> 97,744 (-2.8%); closing drawdown 4,674 -> 4,973; worst week -1,428 -> -1,494. Combined with E4 at production lots: 330,436 -> 326,264; with E4 at 50%: 235,376 -> 231,847.

## Other tables re-derived on v3.2-roll (preliminary; not audited)
Matched income (four families, both pools): structure unchanged (4 bracketed, 12 cannot be matched on each pool); E4 capped at 3 on the full history is still better than both bracketing bare rows on all four measures; every other bracketed cell stays mixed; one per-measure flip (worst 20 days for E4 equal-risk 25). 506-day table and Phase 9: nets and drawdown percentiles move slightly (E4 half size 95th-percentile closing drawdown 6,111 -> 6,159; capped 3 5,759 -> 5,947; equal-risk 25 4,503 -> 4,653); no ranking changes. Combined with the corrected lane: E4 half size losing-month probability 0.097 (all days) and 0.031 (506 days), lane gross.

## What is NOT yet corrected
The decision database, the counterfactual and action-value tables, the milestone and retention rows, the execution-alpha tables, the loss-budget and discovery tables that read the Asia arrays, the stored portfolio dataset's minute states, level features that join contracts across a roll, and the intraday per-book minute files for the second research tool (rebuild running). Until recomputed, results from those tables that include the 14 roll evenings are treated as contaminated (the effect on any table is bounded by the 14 sessions).

## Other corrections carried by this page
The first-draft 'about 712 points, 0.31%' (v4 sections 3 and 4, and the 21:45Z dashboard) is superseded by the figures above. The 'roll evening Asia entries gap-driven' suspicion is mostly refuted (only the listed trades changed).
