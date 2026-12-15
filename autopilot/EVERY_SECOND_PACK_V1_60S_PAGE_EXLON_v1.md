# EVERY_SECOND_PACK_V1_60S_PAGE_EXLON_v1 (EX-LON, relay order 0310Z; first real V2 packs for the live forward test; research only)
## What the pack is
Profit-taking rungs PAY ('this is the high' >= line AND 'new best in 300 s' <= 1 - line, only while green) and PROTECT (PROTECT_ALT: 'halved before a new best AND the trade does not reach the Target' odds >= line, only while green; the p_back output = EX-GATE rev_half) with the LET IT RUN veto ('holding the level' or 'new best in 300 s' >= 0.80 blocks the sale that second). Sale of a third of the ORIGINAL lots each, PAY once and PROTECT once per trade. The condition must hold for K = 60 consecutive WALL seconds (a gap in t, a not-true second or the veto resets the run). NO OUT, NO TIGHTEN, NO stop orders (vote.stop_acts = false, stop.stop_free = false: the unconditional 3B stop side moved the stop on 100 of 100 trades in the out-of-fold replay, an opening posture; stops are not touched by these packs).
Folders (serverC /mnt/l2/l2vast/_work_exlon/out/ and box 1 <home>/...): bundle_every_second_LO_manage_pack_v1_60s and _nostate, bundle_every_second_AS_manage_pack_v1_60s and _nostate. Each has SHA256SUMS, manifest.json, interval_table.csv (+ sha in the manifest), three model files (path = LightGBM per output; linear = logistic per output in raw-input form; state = 168-cell lookup open result x progress x seconds), calibration_isotonic.json, test_vectors.csv, test_vectors_edge.csv, test_sequences.csv (contiguous wall seconds up to 4,000 s: trades that fire in the out-of-fold replay plus random ones), state_replay.csv, exit_seconds.csv.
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

## Install table (which folders; r1 vs r2)
r1 -> r2: the ONLY change is the precision of the dial numbers in manifest.json (right_share 6 digits, target_touched_per_100 and fires_per_100_trades 4 digits, the same as interval_table.csv); test_sequences.csv, test_vectors.csv, test_vectors_edge.csv and interval_table.csv are byte-identical between r1 and r2 (checked with cmp), same lines, voters, models, K = 60 logic. W-OPS's verifier on r1: everything passed (test vectors, edge rows, 90,876 / 74,745 sequence rows: 0 mismatches) except the manifest-vs-interval-table number match, which r2 fixes; r2 verdict: W-OPS's report.
| folder (bundle_every_second_...) | what it is | version | install? |
|---|---|---|---|
| LO_manage_pack_v1_60s_r2 | London PAY (LOW line 0.65 right 80.5 %, MEDIUM line 0.70 right 87.0 %), PROTECT silent, veto, K = 60, state counted as one voter (relay rule) | r2 | INSTALL (London) |
| AS_manage_pack_v1_60s_r2 | Asia PAY LOW line 0.75 (80.3 % pooled; last six months 76.9 %) + PROTECT_ALT LOW line 0.90 (84.5 %), MEDIUM / HIGH silent, veto, K = 60, state counted as one voter | r2 | INSTALL (Asia); note: the PAY cell clears 0.80 only pooled |
| LO_manage_pack_v1_60s_nostate_r2 | the same London pack with the state NOT voting (PAY line 0.60 right 85.2 % at LOW and MEDIUM) | r2 | ALTERNATIVE (its cells clear 0.80): the relay chooses; do not install both London folders |
| AS_manage_pack_v1_60s_nostate_r2 | the same Asia pack with the state NOT voting (PAY LOW 0.75 = 80.2 %, PROTECT LOW 0.90 = 84.5 %) | r2 | ALTERNATIVE (cells clear 0.80); do not install both Asia folders |
| LO_manage_pack_v1_60s, AS_manage_pack_v1_60s, LO_..._v1_60s_nostate, AS_..._v1_60s_nostate (no _r2) | the same packs with the manifest dial numbers rounded to 4 / 2 / 2 digits | r1 | SUPERSEDED, DO NOT INSTALL (W-OPS check on the manifest numbers failed) |
| every other EX-LON folder (..._manage_pack1_v*, pack1c, ..._odds_v*, ..._odds_s1, ..._ladder_v1 .. v7) | earlier forms: multi-action vote, class-derived keep (closes almost every trade), unconditional 3B stop side (moves the stop on 100 of 100 trades), plain-line ladders | older | SUPERSEDED, DO NOT INSTALL (documentation only) |

## Verification result (W-OPS layout verifier wops_ladder_layout_check.py, run by EX-LON on box 1; W-OPS verifies independently)
All four r2 folders: PASS, 0 violations. Interval table cells rechecked against the floors / most-fires rule: 0 violations; test vectors (1,000 rows): 0 mismatching cells; edge rows (15 rows x 3 dials): 0 mismatching cells; test sequences: London 90,876 rows (0 mismatches; PAY fired 6 times, PROTECT 0), Asia 74,745 rows (0 mismatches; PAY 1, PROTECT 2); sanity per 100 trades: London state-counted LOW 21.2 / MEDIUM 17.3 / HIGH 0, nostate 21.3 / 21.3 / 0; Asia LOW PAY 10.2 + PROTECT 4.9 / MEDIUM 0 / HIGH 0. (Sequence fire counts are windows chosen around fires, NOT trade rates.)
