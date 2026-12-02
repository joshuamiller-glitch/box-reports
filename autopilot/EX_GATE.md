# EX_GATE: the perturbation gate for Asia cells (EX-GATE, 2026-12-01; research only; tables first, caveats last)

LABELS (every number): TAPE ESTIMATOR (ko_eval / ko_sf.evalrow code path), 1 lot, fee $4.84/trade in, corrected scale (fix2), NQ, Asia session; periods P0 2026-05-13..11-13, P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12, ALL IN-SAMPLE. EXACT columns (MX, FP) = exact engine 1 lot, book MF1, 42 months, Nov 2025 zeroed. Code: code/gate/ (gate.py = the tool; mk_cells.py, mk_pass.py, mk_v3.py, report.py, corr_rank.py, exact_fp.py, fade_lineup.py, lineup_fp.py, build_fp.py); server work dirs /mnt/l2/l2vast/_gate (not copied to box 1).

## 1. Answer first
* THE GATE (gate.py): every cell is re-scored P0..P4 (+ Q Aug-Oct 2023, Jan-Mar 2025) as built and under (a) bar boundary: volume / session-volume / dollar / delta rows = EXACT-SPLIT build, N x0.98 / x1.02; tick-count / imbalance / cdr rows size x0.98 / x1.02 (stored rule); price rows brick or size x0.97 / x1.03 (s_rng rule); time rows epoch +1 s / -1 s and merged prints bucketed at first-record time; (b) trigger main parameter one ladder step either side (lad_map; none = n/a); (c) bracket target and stop one grid step either side (family d: x and T). Perturbation PASS = all five periods > 0, or four of five with the fifth > -10% of the cell's own mean period net. Tiers per cell: A = as built + bar; AB = + trigger; FULL-1 = + at most one of the bracket neighbours fails; FULL = literal (every perturbation).
* CONTROLS (13 cells): the as-built and bar-perturbation numbers reproduce EX_RM to the dollar. RDO2, RDO4, RDO6 pass A, AB, FULL-1; RDO5, 12, 15, 18, 22, 25 fail A; FD_M28 / M28N fail brick x0.97; FD_V22R / V50AR fail N x0.98. The literal FULL gate passes none of the 13 (RDO4 fails only s120 in P3, RDO6 only s120 in P0: a bracket grid step is x2). Recommended gate = FULL-1.
* MX cells (50): literal 5 PASS (MX02, MX05, MX14, MX16, MX43), FULL-1 8, AB 10, A 16 of the 29 positive in all five exact periods; 6 NOT_GATED (catalogue masks).
* 650-LIST (tape, 653 rows incl. the 74 shared with the MX / fade file; 637 gated): literal PASS 46, FULL-1 153, AB 207, A 302 (table 2).
* V3 T2 time (NARROW balanced 5-period leads): 460 gated, 118 literal PASS, FULL-1 261, AB 327, A 454 (table 3); T1 price/volume and T3 cdr/imb in progress.
* FADES: no pure-bar both-sided fade passes among FD_V22R / V50AR / M28 / M28N; the long-only stop-run fades FP45 / FP49 / FP50 pass on tape and are exact-positive in 5 of 5 periods but negative in Aug-Oct 2023; 15 both-sided time-bar fade / inverse V3 passers exist on tape (exact sets V3A00..V3A14 queued, class -3).

## 2. 650-list tranche (tape; literal PASS / FULL-1 / AB / A by bar family)
| family | cells gated | literal PASS | FULL-1 | AB | A (bar) |
|---|---|---|---|---|---|
| delta | 21 | 0 | 0 | 2 | 7 |
| price | 355 | 20 | 95 | 107 | 146 |
| tick | 29 | 0 | 1 | 3 | 7 |
| time | 167 | 26 | 57 | 93 | 136 |
| volume | 65 | 0 | 0 | 2 | 6 |
| ALL | 637 | 46 | 153 | 207 | 302 |

## 3. V3 batch 1: T2 time rows (460 gated of 489)
| family | cells gated | literal PASS | FULL-1 | AB | A |
|---|---|---|---|---|---|
| time | 460 | 118 | 261 | 327 | 454 |

Files: autopilot/session_proc/Asia_GATE_PASS.csv (MX + fades + controls, with exact P0..P4 / DD / QA / QB for MX), Asia_GATE_PASS_650.csv, Asia_GATE_PASS_V3.csv (per batch), Asia_GATE_V3_T2_corr.csv (118 passers ranked by correlation with the four-book mix, columns per book).


## 3b. V3 batches T1 and T3 (tape, NARROW balanced 5-period cluster leads; file Asia_GATE_PASS_V3.csv, column batch)
| batch | leads | gated | literal PASS | FULL-1 | AB | A (bar) | passers by family |
|---|---|---|---|---|---|---|---|
| T2 time | 489 | 460 | 118 | 261 | 327 | 454 | time 118 |
| T1 price / volume (exact-split volume rows) | 554 | 508 | 98 | 159 | 181 | 266 | volume 59, price 15, delta 13, tick/imbalance 11 |
| T3 cdr / imbalance | 544 | 517 | 43 | 89 | 111 | 207 | cdr_100 24, dib/vrb/drb 19 (imbalance rows are NON-PORTABLE) |

## 3c. V3A exact (1 lot, MF1, 42 months): 35 sets = the 15 fade/inverse T2 passers + 20 low-correlation cluster leads (Asia_GATE_V3A_exact.csv)
25 of 35 positive in all five exact periods; 13 also positive in both worst quarters; fade/inverse: 10 of 15 five-period positive, 6 with both quarters (V3A02, A01, A13, A14, A11, A10; numbers in the MORNING LEAD NOTE and the CSV). V3B00..V3B19 (3 fades + 17 leads from T1) queued class -3.

## 4. London and other sessions (step 2b)
code/session_proc/run_session.py runs step 2b = this gate after step 2 (both-sided filter + clusters) and before step 3 (exact top-30) / step 5 (lineup). Input: SESSION_GATE_CELLS.csv (cid,row,base,variant,cell). gate.py reads GATE_SESS (0 Asia, 1 London) for the evaluator and needs the session's corrected bar root; London: stub until its step-1 population is final. Nothing else in the gate is Asia specific: neighbour ladders come from lad_map.csv and the exit grid from S.exits().

## 5. Caveats
* The tape estimator is the gate; exact engine confirmation exists only for MX (50) and FP45/49/50 so far. Exact / tape P0 ranged 0.26-0.80 for the fades.
* A bracket step is a factor 2 in stop or target; the literal gate is therefore far stricter than the bar-boundary tests of EX_RM. FULL-1 allows one failure of four.
* Volume / session-volume / delta bases use the gate's own exact-split T-record build (xT = xR per EX_RM); price / tick bases are the stored scale-built rows; time bases are rebuilt T-record epoch bars (as EX_RM tmT).
* Catalogue-mask variants (G&..., K-of, OR) are keyed to the stored bar index and cannot be bar-perturbed: NOT_GATED (MX03, 11, 13, 22, 36; 15 of the 650 list; 29 of V3 T2).
* Everything is in-sample; passing the gate removes boundary-fragile cells, it does not make a cell out-of-sample.
