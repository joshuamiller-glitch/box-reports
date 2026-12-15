# PACK_CHECK_LONDON_EXGATE_v1 (EX-GATE; order 1415Z item 1-3; the r6 pack folder is not on disk yet: cells and TAKE are checked from EX-LON's files, the test-vector scorer run follows when the folder lands)
Method: my helper columns (exit counted, roll days out) on EX-LON's PACK60R5G_FIRES_LW (first fire per trade per line, K = 60, state counted) and the TAKE count from his OOF_CALIBRATED_ODDS_LW_r6 (S = 2 calibrated odds): the AND of the tests by my own plain loops (green on the decision row, veto p_hold_level >= 0.80 or p_new_best_300_hi >= 0.80, 60 consecutive wall seconds with the odds carried forward, first fire per trade).
## (1) Dial cells (right share pooled / last six months = night from 2026-07-01; fires per 100 trades; his quoted right share)
| dial | rung, line | mine: fires, right pooled, last six months, per 100 | EX-LON |
|---|---|---|---|
| LOW | PAY 0.60 | 754, 0.700, 0.701 (127 fires), 26.4 per 100 | 70.0% |
| MEDIUM and HIGH | PAY 0.70 | 499, 0.880, 0.871 (85), 17.5 | 88.0% |
| LOW | PROTECT_ALT 0.70 | 799, 0.712, 0.674 (138), 28.0 | 71.2% |
| MEDIUM, HIGH | PROTECT_ALT | silent (no cell at the floor) | silent |
All four cells reproduce (differences below 0.001 on the right share). Fires per 100 on 2,852 trades (roll days out).
## (2) TAKE (close the whole trade when the PAY tests AND the PROTECT_ALT test hold together for 60 s on a green trade)
| dial pair (PAY line, PROTECT line) | my count | EX-LON's count | on trades that later reached the Target |
|---|---|---|---|
| LOW (0.60, 0.70) | 559 fires = 19.6 per 100 trades (last six months 93) | 552 = 19.4 | 88 of 559 (15.7%) |
| MEDIUM / HIGH (0.70, silent PROTECT) | TAKE has no PROTECT test: inactive (for reference the AND with the 0.70 PROTECT line would be 378 = 13.3 per 100, 59 on Target trades) | n/a | n/a |
TAKE has no right-share measurement; its count reproduces within 1.3% of his; the cost as a number: 88 of its 559 fires (about 3.1 per 100 trades) close a trade that later reaches the Target in the bare replay.
## (3) JSON-only scorer on the pack's test vectors
Pending the r6 folder (code/pack_plain_scorer.py; the r5 folder gave 1e-14 on the vectors).
