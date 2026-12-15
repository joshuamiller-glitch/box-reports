# PACK_CHECK_NYAM_EXGATE_v2 (EX-GATE independent check of EX-NYPM's NY AM r3fs pack, first-stage voters only, S = 3 of 4; research only)
Pack: /tmp/rb/bundles/bundle_every_second_NY_manage_ladder_r3fs (data files last written 16:48:40-16:52:14, manifest rewritten once 16:52:38 per EX-NYPM; copy on serverC /tmp/pk_ny_r3fs). Fires / conditions: PACK_FIRES_NY_exnypm_r3, PACK_ROWCONDS_NY_exnypm_r3.
## Members: all five model / calibration files differ from r2 (SHA-256), so nothing carries over from the r2 replay.
## Scorer and replay
- test_vectors (first 1,000 rows): path 5e-15, flow 3e-15, linear 4e-15, state exactly 0.
- test_sequences (60 per dial, every second): ZERO mismatches on veto, cond_pay, cond_protect, cond_take and on PAY / PROTECT / close fires, all three dials, when the one-lot rule is applied (rows 30,580 / 32,869 / 38,434; fires logged = mine: pay 31 / 32 / 7, protect 44 / 29 / 23, close 21 / 17 / 4).
- THE ONE-LOT RULE (cause of the NY AM r2 gap I reported, 287 / 252 / 111 PROTECT rows, plus a few PAY fires): the logged PAY and PROTECT conditions are false whenever only one lot is open (the manifest's 'never the last lot; no sale when lots_open = 1'; NY AM trades have few lots, NY PM rarely hits it). A scorer without that gate mismatched (r3fs without the gate: 196 PAY rows on LOW, 171 PROTECT rows on MEDIUM, one fire each); with it, none. It is NOT a label difference and not the roll-day drop. The gate is in the manifest text, not as a column; the relay's code must apply it (open lots = lots_open_share x lots_initial, at least 2) to PAY and PROTECT but not to TAKE.
## Cells (mine from EX-NYPM's fires file, 4,393 non-roll trades; manifest divides by 4,245; last six months from 2026-06-14)
| rung / dial | line | manifest right, fires/100 | mine right, fires | last six months (mine; manifest) |
|---|---|---|---|---|
| PAY LOW and MEDIUM | 0.60 | 0.808, 3.56 | 0.808, 151 | 0.806 on 31 (0.806 on 31) |
| PAY HIGH | 0.70 | 0.971, 0.82 | 0.971, 35 | 0.889 on 9 (0.889 on 9) |
| PROTECT_ALT LOW | 0.60 | 0.749, 13.22 | 0.733, 561 | 0.697 on 99 (0.707) |
| PROTECT_ALT MEDIUM | 0.70 | 0.840, 6.17 | 0.832, 262 | 0.725 on 51 (0.745) |
| PROTECT_ALT HIGH | 0.75 | 0.859, 3.84 | 0.853, 163 | 0.784 on 37 (0.784) |
Fire counts equal the manifest's (151 / 35 / 561 / 262 / 163); the PROTECT right shares are 0.6-1.6 points lower in my grading (9 of 561, 2 of 262 and 1 of 163 fires: the same small grading difference as in NY PM; cause not found). PAY LOW and MEDIUM are one cell (0.60) for both dials; the PAY HIGH cell has only 35 fires (9 recent). Shrunk shares (k = 25): PROTECT HIGH 0.75 shrinks to 0.844 and would move to 0.80 (0.877 raw, 106 fires, 0.853 shrunk): SHRINK_CHECK_EXGATE_v1.md.
## TAKE sanity
LOW 80 fires = 1.82 per 100 on 4,393 (manifest 1.88 on 4,245), 17 on trades that later reach the Target (21.2%), 17 in the last six months; MEDIUM 47 = 1.07 (manifest 1.11), 10 Target trades (21.3%); HIGH 9 = 0.20 (manifest 0.21), 3 Target trades. His cond_take equals my AND of the PAY and PROTECT conditions on every row; strict 60 consecutive seconds.
## Not measured
Money effect, live fills, test vectors beyond the first thousand, the exact cause of the 1-2 point PROTECT grading difference.
