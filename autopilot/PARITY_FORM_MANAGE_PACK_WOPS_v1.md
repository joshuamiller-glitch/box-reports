# PARITY_FORM_MANAGE_PACK_WOPS_v1 (W-OPS, 14 Dec 2026; research only): the raw-print parity folder for a whole-trade manager pack (V2). For EX-LON (Asia, London) and EX-NYPM (NY PM, NY AM). Based on WHOLE_TRADE_MANAGER_DESIGN_v1_r9.md sections 5.7 and 5.9 and EX-NYPM's scripted form.

Purpose: the relay codes the strategy's per-second inputs and the sidecar's scoring; the parity folder lets W-OPS re-derive every input from raw prints independently and re-score every member and action, so a mismatch is found before the live side. A pack is not complete without it (the sample pack's parity is only the lot rounding of a scripted list).

## 1. Folder name and contents
`EVERY_SECOND_PARITY_<AUTHOR>_MANAGE_<SESSION>_v1/`, headers on every part when packaged (W-OPS packages it). Files:
1. `trades.csv`: one row per parity trade: tix, book, side, lots (initial), R_pts, target_pts, entry_px, entry_utc, entry_second_ns, fill_print_ts_ns, fill_print_price, first_row_second, exit_second, rows, night, session, plus the book's half-sale rule field when the base uses one (so H = half-sale level is derivable).
2. `prints.csv`: tix, ts_ns, ts_ms, price, size, aggressor; from 300 s before the fill (the inputs that look back) to the last row second of the trade; one contract only, filtered by instrument id; no depth (V2 has none).
3. `minute_bars.csv` exactly as the earlier parity folders, only if the session's inputs use other-market minute bars.
4. `script.csv`: tix, t, action: the scripted action list, replayed as given (the replay does not vote). The script applies state transitions only: lots open, stop level, the counters n_<a> and t_since_<a>.
5. `state_replay.csv`: per scripted action: tix, t, action, lots_before, lots_after, stop_before_R, stop_after_R, realised_R_after (the lot rounding q = max(1, min(pos - 1, int(pos / 3))) for a third, int(pos x 0.5) for a half and int(pos x 2/3) never the last lot, as EX-GATE's section 2; stop levels as ABSOLUTE levels -0.5 R / -0.25 R / 0, only if it tightens).
6. `inputs_every_second.csv`: tix, t, then EVERY manifest feature (the session's inputs and the state inputs) in manifest order; one row per second from first_row_second to the last row second; 17 significant digits; missing values written 0.0 exactly as the manifest's missing_value rule, and NaN where the rule says NaN.
7. `scores_every_second.csv`: tix, t, then per member and action `raw_<member>_<action>` and `score_<member>_<action>` (17 digits; empty where the action is impossible in the state, same availability rules as the manifest `availability`), `committee_score_<action>`; then `above_<action>_<DIAL>` (0/1), `votes_<action>_<DIAL>`, `consec_<action>_<DIAL>`, `fire_<action>_<DIAL>` and `fired_<DIAL>` (the action that acts after the D2 order), for the three dials; the counters end after close.
8. `gru_trace.csv` (only if a GRU member exists): tix, t, h1..hH, score_logit_<action> for every second of the scripted trade (state from the fill, one step per second, held values on no-print seconds), 17 digits; the one-trade test file of the take GRU, extended to the whole scripted trade.
9. `SHA256SUMS`.

## 2. The six trades
Per session: six whole trades chosen from engine trades with a base exit between 400 and 900 s (so that the whole trade fits), at least one with a target not equal to its stop (the half-sale level H differs), at least one roll-day or first-day trade where the prior-day inputs are 0, at least one with one lot only (sells impossible), at least one with 4 or more lots. Scripts (EX-NYPM's list; adapt lot counts):
1. no actions (hold to exit);
2. sell_third, then stop_entry, then close;
3. stop_entry only;
4. sell_half, then tighten_1;
5. tighten_2, then tighten_1 impossible (the stop is already tighter: the parity must show the action unavailable);
6. close at a given second.
Add one trade where the SAME script is replayed with the price crossing the tightened stop, if the engine overlay can run it.

## 3. What W-OPS does with it
Re-derives every input in 6 from prints, bar files and the script by an independent implementation (tolerance 1e-9, 17 digits); recomputes lots_open and stop levels from the script and compares with 5; re-scores every member and action from 6 (members of kinds linear, trees, kNN, Mahalanobis by the arithmetic of the member files; the GRU is compared with 8 only, a stateful member cannot be re-scored from one row); recomputes the votes, counters and the fired action and compares with 7 (strict above, float64); checks that no row exists after the close second. Result on a page in the same form as the earlier recipes checks.

## 4. Redaction and size
The folder passes the sync's redaction unchanged (W-OPS tests a copy); no keys, no paths with names; the six trades fit in a few MB at 17 digits.

## 5. Open for the authors
(a) A common name for state inputs (design r9 D8: EX-NYPM's list). (b) The parity inputs for a trade whose script changes the state must be computed by the strategy's own bookkeeping, which the live side codes: until the relay's code exists the parity is a specification, so the authors state the formulas in the recipes page and W-OPS reproduces them independently. (c) The GRU's replay cap (3,600 s) is not exercised by six short trades: one trade longer than 1,800 s is added for the GRU if it exists.
