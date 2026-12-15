EDITED IN PLACE AFTER SENDING (the r2 install / verification sections were rewritten to r3 on the lead order; sha after the edit 14f0b801dee7...; the earlier sha was not recorded): the current text is v2 (EVERY_SECOND_PACK_V1_60S_PAGE_EXLON_v2.md, same content as this file now; cite v2).

# EVERY_SECOND_PACK_V1_60S_PAGE_EXLON_v1 (EX-LON, relay order 0310Z; first real V2 packs for the live forward test; research only)
## What the pack is
Profit-taking rungs PAY ('this is the high' >= line AND 'new best in 300 s' <= 1 - line, only while green) and PROTECT (PROTECT_ALT: 'halved before a new best AND the trade does not reach the Target' odds >= line, only while green; the p_back output = EX-GATE rev_half) with the LET IT RUN veto ('holding the level' or 'new best in 300 s' >= 0.80 blocks the sale that second). Sale of a third of the ORIGINAL lots each, PAY once and PROTECT once per trade. The condition must hold for K = 60 consecutive WALL seconds (a gap in t, a not-true second or the veto resets the run). NO OUT, NO TIGHTEN, NO stop orders (vote.stop_acts = false, stop.stop_free = false: the unconditional 3B stop side moved the stop on 100 of 100 trades in the out-of-fold replay, an opening posture; stops are not touched by these packs).
Folders (serverC /mnt/l2/l2vast/_work_exlon/out/ and box 1 <home>/...): the r3 folders listed in the install table below (r3 is the only installable revision). Each has SHA256SUMS, manifest.json, interval_table.csv (+ sha in the manifest), three model files (path = LightGBM per output; linear = logistic per output in raw-input form; state = 168-cell lookup open result x progress x seconds), calibration_isotonic.json, test_vectors.csv, test_vectors_edge.csv, test_sequences.csv (contiguous wall seconds up to 4,000 s: trades that fire in the out-of-fold replay plus random ones), state_replay.csv, exit_seconds.csv.
## How it was built and verified
Members trained on engine decision rows of the bare trades (Asia 7,115 / London 2,848, 2024-07 .. 2026-12), a random 1 in 4 of the training rows per fit (EXPLICIT subsample; calibration, state tables and all numbers below use ALL rows); out-of-fold calibrated odds from 5 folds = interleaved calendar months (night label, month index mod 5; NOT walk-forward; label thresholds pooled over the history: drift table LABEL_THRESHOLD_DRIFT_BY_QUARTER_EXGATE_v1.csv). The cells below are measured on the saved out-of-fold odds expanded to wall seconds (the last engine decision row carried forward), runs of 60 consecutive wall seconds; per-trade right shares use EX-GATE's helper columns (PAY right = no new best by more than 0.1 R afterwards; PROTECT right = halved before a new best AND the trade does not end at the Target). EX-GATE's independent check (PACK_RIGHT_SHARE_CHECK_EXGATE_v1.md) reproduces London PAY 0.65 / 0.70 and Asia PROTECT_ALT 0.90. W-OPS's layout verifier (wops_ladder_layout_check.py): his report (London first). NQ-own tape inputs, the 10-level book (2024-07 .. 2026-11-05) and the cross-market inputs (ES / RTY seconds to 2026-10-30; other instruments 1-minute bars to 12-10) add nothing to these questions (Asia read-outs): not in these packs. No income, no dollars, no R.
## Voters per question (five-condition rule vs the state baseline; S = 2)
- STATE-COUNTED packs (the relay rule 0310Z): p_is_high, p_new_best_300, p_hold_level, p_back: path, linear, state (the state counts as ONE voter; S = 2 of 3). Stop questions: path, linear (the state does not vote); no order uses them here.
- _nostate packs: p_is_high, p_new_best_300, p_hold_level, p_back: path, linear only (S = 2 of 2).
## Dial table
The dial = the per-trade RIGHT-SHARE floor LOW 0.80 / MEDIUM 0.85 / HIGH 0.90 (not a line dial). TIE RULE / choice rule: per rung the chosen cell = the cell with the MOST fires per 100 trades among the cells at or above the floor that have at least 30 fires (equal fires: the stricter line); no such cell = SILENT, the reason is in the manifest. Cells are the lines already on the precision pages (no new line search).

### LONDON: all cells (persistence 60 s)
| rung | line | right share, state COUNTED (all) | fires per 100 trades | Target trades touched (percent of Target trades) | right share, last six months | fires per 100, last six months | right share, state EXCLUDED (all) | fires per 100 (excluded) |
|---|---|---|---|---|---|---|---|---|
| PAY | 0.6 | 72.1% | 25.6 | 21.6% | 71.9% | 20.9 | 85.2% | 21.3 |
| PAY | 0.65 | 80.5% | 21.2 | 18.7% | 81.0% | 17.3 | 85.7% | 19.6 |
| PAY | 0.7 | 87.0% | 17.3 | 14.9% | 86.7% | 14.4 | 87.8% | 17.2 |
| PROTECT_ALT | 0.6 | 66.7% | 39.5 | 31.6% | 62.7% | 34.8 | 67.8% | 35.1 |
| PROTECT_ALT | 0.75 | 75.0% | 21.2 | 16.1% | 66.0% | 17.3 | 74.5% | 18.3 |
| PROTECT_ALT | 0.9 | 83.3% | 0.2 | 0.2% | 100.0% | 0.2 | 83.3% | 0.2 |

### ASIA: all cells (persistence 60 s)
| rung | line | right share, state COUNTED (all) | fires per 100 trades | Target trades touched (percent of Target trades) | right share, last six months | fires per 100, last six months | right share, state EXCLUDED (all) | fires per 100 (excluded) |
|---|---|---|---|---|---|---|---|---|
| PAY | 0.65 | 70.8% | 21.1 | 10.4% | 67.9% | 14.3 | 71.0% | 21.0 |
| PAY | 0.75 | 80.3% | 10.2 | 2.5% | 76.9% | 6.5 | 80.2% | 10.2 |
| PAY | 0.85 | 83.4% | 2.2 | 0.3% | 79.5% | 2.4 | 83.4% | 2.2 |
| PROTECT_ALT | 0.6 | 65.2% | 57.6 | 56.7% | 60.1% | 47.7 | 66.4% | 50.9 |
| PROTECT_ALT | 0.75 | 73.8% | 40.8 | 31.9% | 68.5% | 29.4 | 73.9% | 32.0 |
| PROTECT_ALT | 0.9 | 84.5% | 4.9 | 1.3% | 84.5% | 4.5 | 84.5% | 4.9 |

### Dials of the packs (from the manifests)
| pack | rung | LOW (>= 0.80) | MEDIUM (>= 0.85) | HIGH (>= 0.90) |
|---|---|---|---|---|
| London state-counted | PAY | line 0.65: right 80.5 %, 21.2 fires per 100 trades | line 0.70: 87.0 %, 17.3 per 100 | silent (best 0.870 < 0.90) |
| London state-counted | PROTECT | silent (best cell 0.750 at 0.75; the 0.90 cell is 83.3 % on only 6 fires: below the 30-fire minimum) | silent | silent |
| London nostate | PAY | line 0.60: 85.2 %, 21.3 per 100 | line 0.60: 85.2 % (same cell) | silent |
| London nostate | PROTECT | silent | silent | silent |
| Asia state-counted | PAY | line 0.75: 80.3 %, 10.2 per 100 | silent (best 0.834 at 0.85) | silent |
| Asia state-counted | PROTECT | line 0.90: 84.5 %, 4.9 per 100 | silent (best 0.845) | silent |
| Asia nostate | PAY | line 0.75: 80.2 %, 10.2 per 100 | silent | silent |
| Asia nostate | PROTECT | line 0.90: 84.5 %, 4.9 per 100 | silent | silent |

Sanity line (fires per 100 TRADES, any order, out-of-fold replay of all trades; more than 60 = dial disabled): London state-counted LOW 21.2 / MEDIUM 17.3 / HIGH 0; London nostate 21.3 / 21.3 (upper bound) / 0; Asia state-counted LOW 10.5 / 0 / 0; Asia nostate LOW 15.1 (upper bound) / 0 / 0.

## Read this plainly
- LONDON PAY is the STRONG cell: right 80.5 % (line 0.65) to 87.0 % (line 0.70) pooled and about 81 % and 87 % in the last six months (state counted), on 17 to 21 of 100 trades, touching 15 to 19 % of Target trades (about 3 to 4 per 100 trades); London PROTECT is silent at every dial.
- The ASIA PAY cells clear 0.80 ONLY POOLED: last six months 76.9 % (line 0.75) and 79.5 % (line 0.85); EX-GATE's check gives 76.7 % and 79.1 %. Asia PROTECT_ALT 0.90 (84.5 % pooled and 84.5 % in the last six months) is the stable Asia cell: 4.9 fires per 100 trades, touching 1.3 % of Target trades.
- Right share is a per-trade statement about the saved out-of-fold odds. It is not income and not a backtest; the forward test is the live vote log.

## Install table (REVISION r3; this page replaces the r2 text)
r1 -> r2 -> r3: r2 only changed the manifest dial-number precision. r3 changes the MISSING-INPUT behaviour: r2 test sequences did not follow training for missing inputs (the linear member gave no answer on a missing input and the vectors were zero-filled); r3 imputes exactly as in training and keeps NaN for the trees. Same lines, voters, models, K = 60.
| folder (bundle_every_second_...) | what it is | install? |
|---|---|---|
| LO_manage_pack_v1_60s_r3 | London PAY (LOW line 0.65 right 80.5 %, MEDIUM line 0.70 right 87.0 %), PROTECT silent, veto, K = 60, state counted as one voter | INSTALL (London, DEFAULT) |
| AS_manage_pack_v1_60s_r3 | Asia PAY LOW line 0.75 (80.3 % pooled; last six months 76.9 %) + PROTECT_ALT LOW line 0.90 (84.5 %), MEDIUM / HIGH silent | INSTALL (Asia, DEFAULT) |
| LO_manage_pack_v1_60s_nostate_r3 | London with the state NOT voting (PAY line 0.60 right 85.2 % at LOW and MEDIUM) | ALTERNATIVE (cells clear 0.80); never both London folders |
| AS_manage_pack_v1_60s_nostate_r3 | Asia with the state NOT voting (PAY LOW 0.75 = 80.2 %, PROTECT LOW 0.90 = 84.5 %) | ALTERNATIVE; never both Asia folders |
| every other folder: all r1 and r2 folders, the withdrawn r4 copies, ..._manage_pack1_v*, pack1c, ..._odds_*, ..._ladder_v1 .. v7 | earlier forms | SUPERSEDED, DO NOT INSTALL |

## Training missing-input rule (what the r3 packs do)
Linear member: a missing RAW input is replaced by 0.0 BEFORE the standardiser (manifest: impute key, zeros). Path (tree) member: the input stays NaN and each tree follows its stored default direction. State member: never missing. The manifest carries one top-level missing_rule dict {member: sentence} (no per-member key, no missing_value). Per-book list of undefined inputs and all 41 recipes: EVERY_SECOND_INPUT_RECIPES_PACK41_{ASIA,LONDON}_EXLON_v1.md.

## Strategy-side requirements (what the live code must reproduce)
- LO-BOND with no target: the target-distance input is NaN (training left it NaN).
- AS-PNF: the target is filled with stop points (T_over_R = 1) as in training. London and Asia differ here; this is stated, not harmonised.
- F1..F6 (minute-bar features) are NaN when a bar is missing; they are not forward-filled.
- stop_dist_stops: the live proxy differs from the training value. Mean absolute difference London 0.0064 (0.63 % of rows above 0.05), Asia 0.0124 (4.6 % of rows above 0.05). Question to the relay: accept the proxy or retrain on it; pending.

## Verification result (r3; W-OPS layout verifier wops_ladder_layout_check.py, run by EX-LON on box 1; W-OPS verifies independently)
All four r3 folders PASS, 0 violations (interval tables rechecked, test vectors 1,000 rows, edge rows, sequences: 0 mismatches). Order counts in the test sequences (windows chosen around fires, NOT trade rates): London state-counted PAY 8 / PROTECT 0; London nostate PAY 10 / PROTECT 0; Asia PAY 1 / PROTECT 2 (both variants). London 8 equals the relay's own count with 0 imputed. Sanity per 100 trades: London LOW 21.2 / MEDIUM 17.3 / HIGH 0 (nostate 21.3 / 21.3 / 0); Asia LOW PAY 10.2 + PROTECT 4.9 / MEDIUM 0 / HIGH 0.

## Forward test
Binomial bands and tripwires for these cells: FORWARD_TEST_EXPECTATIONS_EXGATE_v1.md (EX-GATE). The forward test is the live vote log.
