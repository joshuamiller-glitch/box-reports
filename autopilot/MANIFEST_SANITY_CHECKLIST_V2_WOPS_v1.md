# MANIFEST_SANITY_CHECKLIST_V2_WOPS_v1 (W-OPS, 14 Dec 2026; research only): what the author checks BEFORE sending a V2 odds-form pack, the keys the relay codes against, and what W-OPS's verifier (code/wops_odds_layout_check.py) fails on. One page. Authority: WHOLE_TRADE_MANAGER_DESIGN_v1_r16.md section 5.10 and addenda.

## A. Files in the folder
manifest.json, lines are NOT used in the odds form; model_<member>.json per member, calibration_isotonic.json, test_vectors.csv, test_sequences.csv, state_replay.csv, exit_seconds.csv, reliability_<question>.csv per decision question (with `baseline_realised_rate`), SHA256SUMS (hashes of every other file; the folder is not complete until it exists: do not move or rebuild a folder in place, write a NEW folder name), optional parity folder separately.

## B. Manifest keys the relay codes against (exact names; a missing key is a FAIL)
- `bundle_kind` = whole_trade_manager_odds; `actions` (list order = the D2 order: close, keep_1_3, keep_1_2, keep_2_3, stop_entry, tighten_2, tighten_1, hold last); `features` (inputs in order; state inputs lots_open_share and stop_now_R included); `input_precision` (float64); `state_inputs` (names + stop-distance source).
- `outputs` and `questions` (name, role decision|info, kind, horizon_s, family, stage, definition); every member output is a question name; the arithmetic reads only `m_rest`, `v_rest`, `p_sn_<level>` for the stop levels in `stop.stop_menu` (not `p_sn_as_is`).
- `members[]`: name, kind (linear_odds | trees_odds | state_lookup | knn | mahalanobis | stack | gru), file (or heads), outputs, link per output, stage (2 for the stack). Member files: linear_odds {input_names, mean, scale, clip, intercept, coef, outputs_head, link}; trees_odds {input_names, heads {output: V1 trees model}, link}; state_lookup {axes with edges, table, default, input_names}; stack {inputs [{member, output}], mean, scale, clip, coef, intercept, outputs, link}; class-derived outputs {derived: {output: {rule class5, stat mean|std, from_outputs, mids, normalize, floor, features}}} with the five exact mid formulas.
- `calibration` key format `member|output` (class heads: identity); `keep` {formula, keep_menu, lambda0 (session), lambda0_by_book, book_feature, book_codes, lambda_multiplier (LOW 0.75, MEDIUM 1.0, HIGH 1.5), lambda_rule, half_levels_R}; `stop` {stop_menu (tightest first), levels_R, q, rule}.
- `vote`: S_keep, S_stop, voters_by_question {keep, stop}, abstainers {question: [{member, reason}]} (the reason names the failed clause or 'does not beat the state baseline'), K = 5, K_close_urgent = 3, keep_acts, stop_acts, questions {keep: {enabled, voters, S, reason}, stop: {...}}, order_rule, sell_target.
- `stack_rule` {lines {keep_less_now {line, base_rate, label}, stop_to_entry_now {...}}} when a stack votes.
- `availability`, `repeats`, `row_set`, `fixed_protections_on`, `reject_outside_menu`, `THROWAWAY` (sample only).

## C. The author's pre-send checks (each fails the verifier otherwise)
1. SHA256SUMS exists and matches (a folder under construction fails at once; send the path only when it is final).
2. Voters: for each decision question, voters >= S if `acts` is true; if fewer, acts = false with a reason. With keep disabled, the committee keep is fixed at 1.0 (no sell / close orders, urgent 0) and the sequences contain NO keep_* or close orders; with stop disabled the stop is as_is and no stop orders.
3. The state member is a voter wherever it passes the rule (it counts toward S); a pack must NOT lower S to let the state alone act (S_keep = 1 is a documentation case, not shippable).
4. Every member output in test_vectors as `<member>__<question>` (calibrated, 17 digits) including derived m_rest / v_rest and the stack; keep_<member>_<DIAL> and stopchoice_<member>_<DIAL> per dial; committee_keep_<DIAL>, committee_stop_<DIAL>.
5. test_sequences: whole contiguous trades, the policy applied (state carried: lots_open_share and stop_now_R at each row equal the previous row's lots_after and stop_after), ONE window per (dial, trade), no rows after a close, run lengths recorded BEFORE the reset by a fire, fire_<action> per action, fired, lots_before/after, stop_before/after.
6. state_replay.csv: one row per fired order; its count equals the number of fired rows in the sequences.
7. Per-book lambda: lambda0_by_book keyed by the book code of the `book_feature`; a book without an entry uses lambda0; the anchor rule of design r15.
8. Class-derived members: the five class heads normalised, mids exactly as in the verified list (renamed features allowed), floor stated; calibration of class heads = identity.
9. exit_seconds.csv covers every trade in the sequences (first_row_second, last_row_second, exit_second).
10. float64 scoring: the test files hold the values the sidecar must reproduce when it scores the features as float64.
11. No account, sim or key strings; digit shortening (one token per file to 8 significant digits) only after the gate count, listed in `digit_notes`.

## D. What W-OPS fails on (code/wops_odds_layout_check.py)
Hash mismatch; any key of B missing; actions order different from D2; an output the arithmetic needs missing; member output not in `questions`; abstainer that is also a voter; acts true with fewer than S voters; an order from a disabled question; keep / stop arithmetic differing from the rescored values in the vectors or sequences; counters, one-order-per-second, D2 order, position-down-only, last-lot rule, state carry-over; state_replay count; row set outside exit_seconds; a reliability file without the baseline column; mid formulas other than the five verified.
