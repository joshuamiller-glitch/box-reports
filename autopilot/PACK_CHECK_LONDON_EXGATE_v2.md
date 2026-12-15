# PACK_CHECK_LONDON_EXGATE_v2 (EX-GATE; supersedes v1; pack folder <home>/... = LO r6, floor 0.70, PAY / PROTECT_ALT / TAKE; order 1415Z)
## (1) Manifest cells against my recomputed cells (my helper columns, exit counted, roll days out; EX-LON's PACK60R5G fires)
| dial | rung, line (manifest) | manifest: right share, fires per 100 | mine: right pooled (last six months), fires per 100 | agree? |
|---|---|---|---|---|
| LOW | PAY 0.60 (new best <= 0.40) | 0.7003, 26.47 | 0.7003 (0.7008 on 127 fires), 26.44 | yes |
| MEDIUM, HIGH | PAY 0.70 (new best <= 0.30) | 0.8798, 17.52 | 0.8798 (0.8706 on 85), 17.50 | yes |
| LOW | PROTECT_ALT 0.70 | 0.7121, 28.05 | 0.7121 (0.6739 on 138), 28.02 | yes |
| MEDIUM, HIGH | PROTECT_ALT | silent (best cell 0.746 at 0.85) | silent | yes |
The dial floors in the manifest (LOW 0.70 / MEDIUM 0.80 / HIGH 0.85) are consistent with the cells: LOW PAY 0.700 and LOW PROTECT 0.712 clear 0.70 only just; the last six months of LOW PROTECT is 0.674 (below the 0.70 floor) and LOW PAY 0.701.
## (2) TAKE sanity count (the AND of PAY 0.60 / 0.40 and PROTECT 0.70 for 60 s on a green trade, no veto)
Manifest 19.38 fires per 100 trades (LOW only; MEDIUM and HIGH silent because PROTECT is silent there: correct). Mine, from OOF_CALIBRATED_ODDS_LW_r6 by plain loops: 559 fires = 19.6 per 100 trades (EX-LON's file 552 = 19.4), 93 of them in the last six months; 88 of the 559 (15.7%, 3.1 per 100 trades) are on trades that later reached the Target in the bare replay. TAKE has no right-share measurement; the count agrees with the manifest within 1.1%.
## (3) JSON-only scorer (code/pack_plain_scorer.py) on the folder's files
- test_vectors.csv, 1,000 rows: the path, linear and state calibrated odds reproduce the logged ones to 9e-15, and the S = 2 statistics (stat_hi, stat_lo) to 8e-15.
- test_sequences.csv, 20 trades, 51,021 per-second rows (LOW dial): veto 0 mismatches; PAY and PROTECT_ALT fires 20 of 20 recomputed at the same second (0 mismatches in the fire flags); TAKE (cond_take and the fire_close flag): 0 mismatches in 51,021 rows, 6 of 6 TAKE fires reproduced. The logged cond_pay / cond_protect differ from my recomputed values on 1,950 / 1,085 rows, ALL of them after the rung has already fired in that trade (the logged condition goes to 0 once the rung is spent, my recompute does not model the spent state for the condition itself): before the fire the condition mismatches are 0 and 0.
## Verdict
London r6 manifest cells, TAKE count, models and test files are all independently confirmed. Two honest notes for the relay, both already in the numbers: LOW PROTECT_ALT is 0.674 right in the last six months (floor 0.70) on 138 fires, and TAKE closes the trade on about 19 of 100 London trades at the LOW dial, 3.1 per 100 of them on trades that later reach the Target.
