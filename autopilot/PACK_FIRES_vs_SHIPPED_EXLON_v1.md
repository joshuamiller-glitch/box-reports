EDITED IN PLACE AFTER SENDING (sha 53e03862ab5f... -> 8af8b094d451... when the Asia in-sample table was added): the current text is v2 (PACK_FIRES_vs_SHIPPED_EXLON_v2.md, same content as this file now; cite v2).

# PACK_FIRES_vs_SHIPPED_EXLON_v1 (EX-LON; answer to EX-NYPM's replay LO_R5_PACK_REPRO_EXNYPM_v1.md; research only)
## Short answer
EX-NYPM's guess is right. The cells quoted for the London r5 pack (PAY 0.70: 88.0 % right, 17.5 fires per 100 trades, 499 fires) are measured on OUT-OF-FOLD calibrated odds. The shipped pack holds the FINAL models fitted on all the data. The two give the same kind of fire on the same trades but not the same second.

## (1) Which odds each thing uses
- PACK60R5_FIRES_{LW,AW}.parquet and PACK60R5_CELLS_{LW,AW}.json (the 88.0 % / 17.5 numbers): OUT-OF-FOLD. Path and linear scores are the 5-fold out-of-fold predictions (columns trees_ / anchor_ in oof_{LW,AW}_v2{o,q,f}_r5.parquet: each row scored by the model fitted on the other four folds, folds = interleaved calendar months). Calibration = isotonic fitted on the other four folds (nested, per fold). State member = the 168-cell lookup built on the other four folds. Voters: the five-condition rule, state counted as one voter, S = 2. Persistence 60 s, veto 0.80.
- The SHIPPED pack (model_path.json, model_linear.json, model_state.json, calibration_isotonic.json): the FINAL models fitted on all rows, the full-history isotonic curves and the state table on all rows. Same voters, same lines, same K = 60.
- So the fires file is NOT a record of what the shipped pack would have done on the training history. It is the out-of-fold estimate of how a pack of this kind behaves on unseen trades.

## (2) In-sample numbers of the SHIPPED London r5 pack on its own history (transparency, not a claim)
Computed with the shipped final models, shipped calibration json, shipped state table and shipped voters over all London rows (script pack60_cells_final.py; data PACK60R5FIN_CELLS_LW.json and PACK60R5FIN_FIRES_LW.parquet in /mnt/l2/l2vast/_work_exlon/). Right share (fires per 100 trades; fires):
| cell | out-of-fold (quoted) | shipped final models, in-sample | last six months OOF | last six months in-sample |
|---|---|---|---|---|
| PAY 0.60 | 70.0 % (26.5; 754) | 72.0 % (26.8; 764) | 70.1 % | 72.7 % |
| PAY 0.65 | 79.2 % (21.1; 602) | 85.2 % (21.1; 600) | 79.4 % | 86.3 % |
| PAY 0.70 | 88.0 % (17.5; 499) | 94.0 % (17.4; 496) | 87.1 % | 96.4 % |
| PROTECT_ALT 0.75 | 74.0 % (22.4; 638) | 74.0 % (23.8; 677) | 68.3 % | 68.1 % |
The in-sample right share is higher, as expected, and the fire rate is about the same (17.4 against 17.5 per 100). Do not read 94 % as the pack's expected hit rate: it is the final fit scoring the history it was fitted on.
Fire-second agreement, PAY 0.70, out-of-fold vs final fit, same trade: 459 trades fire under both; 40 only out-of-fold; 37 only final. Of the 459, 130 fire in the same second, 221 within 10 s, median absolute difference 12 s, upper quartile 160 s. This is the pattern EX-NYPM saw (fire second off by a median of 64 s on the 28 trades he compared) and is what 'different fit' means here.

## (3) The line
The line 0.70 was chosen on the OUT-OF-FOLD cells: the r5 dial rule takes, per dial floor, the out-of-fold cell with the most fires among cells at or above the floor with at least 30 fires; PAY 0.65 fell to 79.2 % in r5, so LOW and MEDIUM both take 0.70 (88.0 %), HIGH silent (best 0.880 < 0.90). The shipped manifest carries the same line (dial_table PAY LOW and MEDIUM: 0.70) applied to the final models' calibrated odds. This is the usual practice: choose the line on out-of-fold odds, ship the final fit with the same line. The lines themselves were set on the whole history (the out-of-time page LON_ASIA_CELLS_OUT_OF_TIME_EXLON_v1.md tests that for the r3 cells).

## (4) The sentence for the pack page and the install rows (edited: it now says the lines were chosen on the same history)
"The right shares are out-of-fold estimates on the training history (the lines were chosen on those same fires); the shipped pack is the final fit on all the data, so its fires on that history are in-sample and score higher and can fall a few seconds or minutes away from the out-of-fold fires; the live forward test is the only direct measurement of the shipped pack."

## Asia (added after the Asia r5 packs were built; same method, script pack60_cells_final.py, data PACK60R5FIN_CELLS_AW.json and PACK60R5FIN_FIRES_AW.parquet)
Right share (fires per 100 trades; fires), out-of-fold (quoted) against the shipped final models scoring their own history:
| cell | out-of-fold (quoted) | shipped final models, in-sample | last six months OOF | last six months in-sample |
|---|---|---|---|---|
| PAY 0.75 (not a dial cell in r5) | 79.6 % (7.8; 554) | 85.4 % (7.7; 547) | 76.2 % | 87.3 % |
| PAY 0.85 (LOW dial) | 83.5 % (1.9; 133) | 96.1 % (1.8; 129) | 78.0 % | 97.2 % |
| PROTECT_ALT 0.90 (LOW dial) | 83.3 % (3.6; 257) | 84.6 % (3.9; 280) | 83.8 % | 91.8 % |
Fire rates are about the same; the in-sample right share is higher (most of all for the rare PAY 0.85 cell: 96 % in-sample against 83.5 % out-of-fold; do not read 96 % as an expected hit rate).
Fire-second agreement, out-of-fold against final fit, same trade: PAY 0.85: 113 trades fire under both, 20 only out-of-fold, 16 only in the final fit; same second on 8, within 10 s on 17, median absolute difference 487 s, upper quartile 2,517 s. PROTECT_ALT 0.90: 235 trades fire under both, 22 only out-of-fold, 45 only in the final fit; same second on 16, within 10 s on 43, median 327 s, upper quartile 1,456 s. Asia fire seconds therefore differ far more between the two fits than London (median 12 s): the Asia ladder fires on slow drifts, and a small change in the fit moves the persistence window by minutes. The test_sequences in the r5b packs are chosen from the shipped pack's own fires for this reason.
Asia state vs nostate note: on the Asia profit questions the state odds sit near the base rate, so with S = 2 of (path, linear, state) the second-largest (or second-smallest) equals the weaker of path and linear; the state-counted and nostate Asia r5 cells are therefore the same fires (554 of 554 fires and 553 same fire rows at PAY 0.75; windowed numbers identical).
