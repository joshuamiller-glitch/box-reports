# PACK_CHECK_NYPM_EXGATE_v2 (EX-GATE independent check of EX-NYPM's NY PM r3fs pack, first-stage voters only, S = 3 of 4 (state, path, flow, linear; no stack); research only)
Pack: /tmp/rb/bundles/bundle_every_second_NP_manage_ladder_r3fs (box 1; copy on serverC /tmp/pk_np_r3fs). Fires and per-row conditions: PACK_FIRES_NP_exnypm_r3, PACK_ROWCONDS_NP_exnypm_r3 (EX-NYPM's).
## Which members changed against r2
All of them: the SHA-256 of model_path, model_flow, model_linear, model_state and calibration_isotonic differ from r2, and the questions per member are now three (p_is_high, p_new_best_300, p_back; no rest classes, no m_rest). So the r2 replay result carries over to NOTHING in r3fs; everything below is r3fs's own.
## Scorer and replay (plain loops, JSON only; my NY scorer reads the pack's own files)
- test_vectors (first 1,000 rows): path, flow, linear members reproduce the logged calibrated outputs to 4e-15 / 4e-15 / 3e-15; state exactly (0). 
- test_sequences (60 sequences per dial, every second re-scored, voters = 3 of 4, veto 0.80 on p_new_best_300, conditions and 60-second runs rebuilt): ZERO mismatches on veto, cond_pay, cond_protect, cond_take and on the PAY / PROTECT / close fires, all three dials (rows 19,523 / 23,288 / 26,803; fires logged = mine: pay 26 / 19 / 0, protect 53 / 23 / 0, close 24 / 9 / 0). Rows after a rung is spent are not compared (the logged condition is switched off after the fire).
## Cells (mine from EX-NYPM's fires file; trades 2,678 non-roll, the manifest divides by 2,608; last six months from 2026-06-14)
| rung / dial | line | manifest: right, fires/100 | mine: right, fires | last six months (mine; manifest) |
|---|---|---|---|---|
| PAY LOW | 0.60 | 0.760, 1.92 | 0.760, 50 | 0.500 on 6 (0.500 on 6) |
| PAY MEDIUM | 0.65 | 0.839, 1.19 | 0.839, 31 | 0.667 on 3 (0.667 on 3) |
| PAY HIGH | silent | silent | no cell at 0.85 (best 0.875 on 16 fires at 0.70, below 30) | |
| PROTECT_ALT LOW | 0.65 | 0.720, 15.22 | 0.703, 397 | 0.671 on 76 (0.697) |
| PROTECT_ALT MEDIUM | 0.75 | 0.826, 2.65 | 0.826, 69 | 0.917 on 12 (mine not separately) |
| PROTECT_ALT HIGH | silent | silent | best 0.833 on 6 | |
Fire counts equal the manifest's (50 / 31 / 397 / 69); PROTECT LOW right share differs 0.703 against 0.720 (7 of 397 fires graded differently, the same grading difference I saw on r2; cause not found). The dial cells carry few fires: PAY 50 and 31 with 6 and 3 in the last six months; PAY LOW's last six months is 0.50. Shrunk shares (k = 25): see SHRINK_CHECK_EXGATE_v1.md (PROTECT MEDIUM, 69 fires, shrinks to 0.782 and would go silent).
## TAKE sanity (AND of the two PAY tests and the PROTECT test for 60 consecutive seconds on a green trade; his cond_take rows equal my AND on every row)
LOW: 45 fires = 1.68 per 100 on 2,678 (manifest 1.73 on 2,608), 9 on trades that later reach the Target (20.0%), 6 in the last six months; MEDIUM: 15 = 0.56 per 100 (manifest 0.575), 2 Target trades; HIGH: 0 (manifest 0). Strict 60 consecutive wall seconds as in the manifest.
## What is measured and what is not
Measured: the scorer, every second of the 60 test sequences per dial, the cells, TAKE counts. Not measured: money effect, live fills, the remaining 1,000 test vectors beyond the first thousand, the gap between PAY's few fires and its stated right share (binomial 95% band on 50 fires at 0.76 is about 0.62-0.86).
