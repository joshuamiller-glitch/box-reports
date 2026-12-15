# RETRAIN_RUNBOOK_EXLON_v1 (EX-LON; weekly retrain of the Asia / London ladder packs from the live log; research only, nothing here ships by itself)
Scope: the r5-family packs (PAY, PROTECT_ALT, veto LET_IT_RUN, persistence 60 s, state counted as one voter). Costs are core-hours measured from this build's timestamps (about plus or minus 30 %). Scripts are in serverC /mnt/l2/l2vast/_work_exlon/pkg/sc_pkg/wb/ (r5 copies listed below); outputs in /mnt/l2/l2vast/_work_exlon/out/; new folders only.

## 0. The rule above all
The live log gives NEW ROWS and NEW LABELS. It does not give new numbers for the old pack: every figure is recomputed from scratch on the combined history, nothing quoted from the previous build carries over to a row it did not score. The old pack's own live fires on the new weeks are the forward test of the old pack (compare with FORWARD_TEST_EXPECTATIONS_EXGATE_v1.md bands) and are kept apart from the retrain's out-of-fold numbers.

## 1. Rows and labels from the live log (LIVE_LOG_FIELDS_V2_WOPS_v1_r6.md)
1. Gate on the log first: the strategy's logged inputs (live_sec: the 35 grid inputs + openR, bestR, progress, lots_open_share, stop_now_R) must equal the inputs recomputed by the history builder from the logged prints / 1-minute bars to 1e-9 on a sample of seconds (the strategy-side proof, repeated on live data). Rows that fail are dropped and counted; a failing day is reported, not patched.
2. Training rows = per-second inputs of a BARE replay of each live trade (no fixed half sale, original stop, nothing sold: the same convention as the history; N10 = 0, N11 = 1, stop_now_R = -1). Rebuild the replay from the logged price path with the engine / EX-GATE label builder (the live position state after a half sale or a cut is NOT used as the label state; live_sec continues to the exit for that reason). Drop roll-day trades and rows at or after the exit second (same rule as history).
3. Labels = EX-GATE's builders re-run on the new trades (V2_LABELS_BARE, V2_ODDS_LABELS, V2_QUESTION_LABELS, V2_FAMILY_LABELS, EXGATE_V2_PRECISION_HELPERS). Do not re-derive them: the definitions are PAY right = no new best by more than 0.1 R afterwards up to the exit, counted with the exit price (live_trades last_exit_price converted to R; an exit that makes a new best counts); PROTECT_ALT right = halved before a new best AND the trade does not end at the Target; new-best-in-300 s, is-high, hold-level and rev_half as in the history files. Label thresholds stay pooled over the whole history (no per-week thresholds; refresh the drift table LABEL_THRESHOLD_DRIFT_BY_QUARTER_EXGATE_v1.csv).
4. A new week enters only after its trades have exited and their labels exist (censoring rule: rows within 300 s of the data end are censored, never labelled).

## 2. Folds, calibration, models
- Folds stay interleaved calendar months: fold = month index mod 5 of the night label; new weeks join the fold of their month. No walk-forward fold, no re-assignment of old months (so old out-of-fold numbers stay comparable).
- Train: scripts train_members_v2{o,q,f}_{aw,lw}_r5.py copied to _r6 with the output tag changed (dump('r6')), run with SUB=4 (random 1 in 4 of the training rows, explicit) and NT=8 per job. Path = LightGBM (120-150 trees x 63 leaves), linear = logistic C 0.05, state = 168-cell table opR x progress x age.
- stop_dist_stops = opR - stop_now_R (live proxy, = 1 + opR on a bare trade) in training AND in the pack (the r5 convention; the training column is overwritten after the join, one line after the concat). Missing inputs: linear imputes 0.0 before the standardiser, trees keep NaN with their stored default direction; the manifest carries the top-level missing_rule dict (no per-member key, no missing_value).
- Calibration = isotonic on the out-of-fold odds; nested per fold (fit on the other four folds) for every number quoted; the full-history curve goes into calibration_isotonic.json.

## 3. Voters, dials, lines, picker
- Voter rule per question (five conditions: calibration slope 0.5-1.5; top-minus-bottom decile above 2 standard errors across folds; sign agrees in 4 of 5 folds; AUC above 0.52; beats the state baseline by 0.01 AUC in 4 of 5 folds), S = 2; state counts as one voter. Run pack60_cells_r6 (copy of pack60_cells_r5.py with file tags changed) then interval_table_r6 + parseN for the nostate variant.
- Lines are NOT changed by the retrain. The line list stays LADDER_LINES4_{AW,LW}.json. The dial rule is applied mechanically to the new out-of-fold cells (floors LOW 0.80, MEDIUM 0.85, HIGH 0.90; cell with the most fires per 100 trades among cells at or above the floor with at least 30 fires; otherwise silent with the reason). A cell dropping out (as Asia PAY 0.75 did in r5) is reported, not rescued. A new or moved line needs the out-of-fold gate on its own: chosen on training folds, read on held-out folds, with the out-of-time pages (60 / 40 and reverse, Wilson band, random-subset null), and only then.
- Sequence picker: screen_r5.py (per-second scoring of the SHIPPED final models over all candidate trades, K = 60, veto 0.80) lists the trades the shipped pack fires on; the sequences use those (Asia: only fires at or before 4,000 s because the replay is per-row Python; London: 12-14 trades) plus 6 non-firing trades; the pack must show at least 10 distinct fired orders over at least 6 trades (the first r5 folders had none: always check state_replay.csv is not empty). Build with assemble_pack60_r6.py (copy of r5b / r5c form). Folders: bundle_every_second_{LO,AS}_manage_pack_v1_60s_r6 and _nostate_r6.

## 4. Verification chain (all four packs, before anything is called ready)
1. W-OPS checker wops_ladder_layout_check.py (r28 form): 0 violations, vectors / edge rows / sequences 0 mismatches, at least 8 distinct fires per dial.
2. EX-GATE independent recompute of the right shares from his helper columns by plain loops (the cells quoted) and his plain-loop score of the shipped model files on a 300-trade sample (EXGATE_SCORE_ROWS-style file from dump_rows.py).
3. Reference scorer / relay sidecar: 0 mismatches at 1e-9 on the pack vectors and sequences.
4. Pages: R3_VS_R5-style table old pack vs new pack per cell (pooled, last six months, 60 / 40 and reverse), PACK_FIRES_vs_SHIPPED-style in-sample vs out-of-fold, the fire-rate check (per-second shipped fires per 100 trades against the out-of-fold cell: the uncapped screen), and the sentence 'The right shares are out-of-fold estimates on the training history (the lines were chosen on those same fires); the shipped pack is the final fit on all the data, so its fires on that history are in-sample ...'.
5. Move any cell only on out-of-fold evidence; a retrained pack replaces the shipped pack only on the relay's and the lead's order.

## 5. Cost per session and what runs unattended (core-hours, this build's timings, 8 threads per trainer job)
| step | Asia | London |
|---|---|---|
| three trainers (o, q, f) | about 19 core-h (2 h wall, jobs in parallel) | about 7 (35 min wall) |
| cells + interval table (state-counted and nostate) | about 16 | about 4 |
| builds (state counted + nostate, with the picker's replay) | about 16 | about 3 |
| final-fit in-sample cells + per-second screen + comparison pages | about 6 | about 3 |
| total | about 57 (about 2.5 h wall on 24 cores) | about 17 (about 1 h wall on 16 cores) |
Verifiers run on box 1 single-core, about 10 minutes per folder. Everything above is script-driven and can run unattended in one overnight chain (labels -> trainers -> cells -> interval tables -> builds -> checker -> pages), with the stop conditions: log gate fails; fewer than 10 distinct fired orders over 6 trades; any member scoring mismatch; memory available below 40 GB. Needs a human: the dial / line decision on any moved cell, the choice state counted vs nostate, shipping.

## 6. What the retrain must NOT do
- change a line, a floor, a voter rule or K without the out-of-fold gate and the lead's order;
- quote a figure from the previous build for rows it did not score (no pooled number mixing old out-of-fold rows with new in-sample ones);
- train on rows after a half sale, a cut or a stop move, on roll-day rows, or on the live position state (bare replay only);
- use test sequences that contain no orders, or trades chosen from out-of-fold fires instead of the shipped pack's own per-second fires;
- overwrite any folder or page already sent (new suffix r6, r6b ...); carry the stale Asia parity folder (use the folders named in the install rows only);
- use unlabelled or censored rows (the last 300 s before the data end) as labels.
