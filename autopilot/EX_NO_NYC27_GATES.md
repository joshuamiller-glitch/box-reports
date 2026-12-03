# EX-GATE: gates on the no-NYC27 stack books (order 1126Z item 3)

Labels: tape estimator (ko_sf / hf_core), 1 lot, fee $4.84 per lot, corrected scale; P0..P4 = five 6-month periods 2024-05-13..2026-11-13. Bases are exact size-neutral engine series (daily, ET exit + 7 h, Nov 2025 zeroed): A = v84 alone (+3,924k, DD 38.2k, score 102.8); B = v84 with NME03 x2 + NMC10 x2 = B2 (+4,380k, DD 41.8k, score 104.7). Score = income / whole-book max DD. Book series are tape series x k added to the exact base (an estimate, not an exact engine row). Luck = real vs 30 date-shifted copies (+-3..31 d), n of 30 in which the real beats the copy; bar 27 of 30. Luck-income is 30/30 everywhere (any positive book adds income), so score luck is the informative column. In-sample throughout.

## Table (score luck, lots used)
| Book (lots) | Base A v84: score / luck | Base B (B2): score / luck | Bracket (rank of 72 by net, % of best) | Neighbours (bracket / trigger+row) | Drift pct (A / C) | Needs |
|---|---|---|---|---|---|---|
| LNA10 x1 | 107.3 / 27 | 102.6 / 21 | e_t60_s60_T0: 4th, 74% | 4/4 hold; 2/2 hold | 99 / 100 | L2 depth (L2_ofi5) |
| LNA10 x2 | 105.1 / 27 | 100.7 / 21 | same | same | same | L2 depth |
| LNC10 x1 | 103.3 / 15 | 105.0 / 26 | e_t120_s60_T0: 1st (best net), 100% | 3/3; 2/3 | 97 / 100 | none |
| NPA04 x4 | 111.5 / 30 | 109.2 / 29 | d_x25_T35: 32nd, 34% | n/a (delta exit); 1/1 | drift run errored (see below) | bar delta (aggressor) |
| NPC02 x3 | 102.7 / 28 | 109.6 / 26 | e_t40_s60_T60: 4th, 83% | 4/4; 1/2 | 100 / 100 | bar delta |
| NPA02 x2 | 99.7 / 15 | 110.6 / 30 | d_x25_T35: 14th, 44% | n/a; 1/3 | 100 / 100 | bar delta |
| RDO2 x2 | 94.4 / 11 | 92.7 / 9 | e_t120_s30_T0: 1st, 100% | 3/3; 1/1 | 100 / 100 | none |
| V3C18 60-min x2 | 108.4 / 30 | 101.5 / 3 | e_t120_s15_T0: 6th, 68% | 2/2; 3/4 | 100 / 100 | none |
| V3C18 60-min x4 | 112.8 / 30 | 96.4 / 1 | same | same | same | none |
| NME03 x2 (base book, added to v84) | 81.5 / 15 | n/a | e_t120_s120_T60: 2nd, 85% | 2/2; 3/3 | 100 / 100 | none |
| NMC10 x2 (base book, added to v84) | 107.1 / 29 | n/a | e_t120_s120_T0: 1st, 100% | 2/2; 2/3 | 100 / 100 | none |

"Neighbours ok" = a one-step neighbour is positive in >= 4 of 5 periods. Full per-row numbers (income, DD, grid rank by net and by net/DD, number of brackets positive in >= 4 periods) are in autopilot/session_proc/EX_NO_NYC27_GATES_table.csv.

## Reading
- Passes luck on both bases (>= 27 of 30): none of the nine on B2 (closest NPA04 29, NPC02 26, LNC10 26, NPA02 30 pass; LNA10 21, V3C18 1-3, RDO2 9 fail). Correction: NPA04 (29) and NPA02 (30) do pass on B2; NPC02 (26) and LNC10 (26) miss by one.
- On v84: LNA10 27, NPA04 30, NPC02 28, V3C18 30, NMC10 29 pass; LNC10 15, NPA02 15, RDO2 11, NME03 15 fail.
- Pass both bases: NPA04 x4 only (30 / 29). NPA02 and V3C18 flip sign of verdict between bases (NPA02 fails A, passes B; V3C18 passes A, fails B hard: on B2 it is a net drag, 101.5 and 96.4 vs 104.7).
- RDO2 x2 fails luck on both bases and its score is below the base (94.4 vs 102.8; 92.7 vs 104.7): as a stack book it dilutes score. Its bracket is the best of the grid and holds, so it is a real positive cell that does not help the whole-book score.
- NME03 x2 added to v84 lowers score (81.5) because DD rises to 53.5k; it is a base book for B2 only because B2 also carries NMC10 and the NY stack rework, not on its own merit on v84.
- Island vs hold: every bracket neighbour test holds (all >= 2 of 2 or 3 of 3 where applicable); trigger/row neighbours hold for most, with one fail each for LNC10, NMC10, NPC02, NPA02 (2/3, 2/3, 1/2, 1/3). NPA02 (1/3) is the weakest, NPA04 1/1.
- Drift: percentile of real vs random-trigger draws matched on time of day, bracket, count and side: 97-100 everywhere it ran (LNA10 99, LNC10 97). NPA04 drift errored (AttributeError in the delta-exit path, 'NoneType' has no 'drop'); not read, to be fixed.
- Grid: 72-bracket search: the used bracket is the best-net cell for LNC10, RDO2 and NMC10, top 4 for LNA10 and NPC02, 32nd/72 for NPA04 and 14th/72 for NPA02 (delta-exit books, exit grid is the e_ family run for reference; their own delta exit is what is used).
- Needs L2: only LNA10 (L2_ofi5 depth filter; reproduces [18161, 11954, 11366, 15825, 8801] only with the L2 reader patched in). NPA04, NPC02, NPA02 use bar aggressor delta (dlt), not L2 depth. L2-dependent list: LNA10.

## Not done / open
- Exit-key search for these books: only RDO2 (AJ4k) and V3C18 (K keys) were done earlier; LNA10 key sets (TL3_EXG_LO_LNA10[_G75_30/_TR50_1/_TR75_1/_CUT15_50]) were queued as exact rows and not read here; LNC10, NME03, NMC10 and NP books keys not rebuilt in this pass. Open.
- Exact RDO2-only set: TL3_EXG_AJR2 (Asia v84 + RDO2 x2) was queued earlier; completion not verified in this pass.
- NPA04 drift to re-run.

## Update: ONE method, exact daily series (supersedes the tape luck columns above)
Method (same as EX-NYPM): exact 1-lot MF1 daily series of the set TL3_HF_<cell> (exact engine, size-neutral bases, 2023-09..2026-10, Nov 2025 zeroed) x lots, added to the exact base, circularly shifted by +-1..15 positions (30 copies), whole-book score = income / max DD; n = copies beaten by the real. Bar 27 of 30. In-sample. Code: code/exit_refit/exact_luck.py; CSV: session_proc/EX_NO_NYC27_GATES_exact_luck.csv.

| Book x lots | v84 score (base 102.8) / beats of 30 | B2 score (base 104.7) / beats of 30 |
|---|---|---|
| LNA10 x1 (HF_LNA10, with L2) | 103.3 / 11 | 102.5 / 8 |
| LNA10 x2 | 103.8 / 15 | 100.4 / 14 |
| LNC10 x1 | 105.8 / 23 | 107.8 / 22 |
| NPA04 x4 | 102.6 / 19 | 103.5 / 11 |
| NPC02 x3 | 103.1 / 19 | 109.1 / 15 |
| NPA02 x2 | 104.4 / 21 | 105.7 / 25 |
| NME03 x2 | 121.6 / 30 | (base book) |
| NMC10 x2 | 117.6 / 29 | (base book) |
| V3C18 60 x2 (HF_V3C18d60) | 107.8 / 23 | 109.7 / 27 |
| V3C18 60 x4 | 111.0 / 26 | 111.9 / 27 |

Conflict resolved: the exact method reproduces EX-NYPM (NPA04 x4 19, NPC02 x3 19 on v84). The tape estimator was wrong for these books: the tape series overstated them (e.g. NPA04 x4 on v84 score 111.5 tape vs 102.6 exact), so the tape luck table above (30 / 28 etc.) is void for ranking; use this table. Under the exact method no LN or NP book passes 27 of 30 on v84; only the base books NME03 (30) and NMC10 (29) pass on v84 and only V3C18 60 on B2 (27, at 2 and 4 lots; 23 and 26 on v84, so it is a B2-only pass). LNA10 is the weakest (8-15 of 30). Caveat: shifted copies roll over the base trading-day index; the exact 1-lot set is not re-run per shift.

## Update 2: decided rule, 'cell x k on base: n of 30 (exact | tape)'
Shifts +-3..31 step 2 (30 copies), zero-fill (no wrap), exact 1-lot MF1 series of TL3_HF_<cell> x k added to the same exact base; beats = whole-book score strictly greater. Tape count shown only as pre-screen. Bases: v84 (102.8), B2 (104.7), v87 (135.5). In-sample. Code code/exit_refit/exact_luck2.py, CSV session_proc/EX_NO_NYC27_GATES_luck_rule2.csv. NME03/NMC10 on B2 and v87 are already inside those bases (double counted: not meaningful).

| Book x k | v84 | B2 | v87 |
|---|---|---|---|
| LNA10 x1 | 17 (23) | 13 (12) | 30 (30) |
| LNA10 x2 | 21 (22) | 15 (16) | 30 (30) |
| LNC10 x1 | 19 (16) | 27 (19) | 26 (13) |
| NPA04 x4 | 21 (28) | 14 (25) | 29 (29) |
| NPC02 x3 | 13 (11) | 23 (22) | 26 (30) |
| NPA02 x2 | 14 (10) | 17 (28) | 28 (24) |
| RDO2 x2 | 7 (9) | 7 (9) | 30 (30) |
| V3C18 60 x2 | 23 (24) | 28 (11) | 30 (29) |
| V3C18 60 x4 | 26 (30) | 28 (11) | 29 (20) |
| NME03 x2 | 30 (5) | in base | in base |
| NMC10 x2 | 30 (24) | in base | in base |

Exact count is the gate (bar 27). Passing: v84: NME03, NMC10 only. B2: LNC10 x1 (27), V3C18 60 x2/x4 (28). v87: LNA10, RDO2 (30), NPA04 (29), NPA02 (28), V3C18 (30/29); NPC02 26 and LNC10 26 miss by one. v87 is a weak base for this test (it holds NYC27 x3 and scores 135.5, so adds to it count as gains in income/DD terms); RDO2 passes v87 only (7/30 on v84 and B2) and its exact add LOWERS score on v84/B2 (93.2 vs 102.8/104.7). Exact vs tape: tape overstates NPA04, NPA02 (B2), V3C18 on v84 x4, NME03-style signs differ. Small differences from EX-NYPM's quoted numbers (B2 NPC02 23 vs 20, v87 26 vs 28) come from my exact series/base alignment (index 2023-09..2026-10, Nov 2025 zeroed); NPA04 21/14/29 and NPC02 v84 13 match.
