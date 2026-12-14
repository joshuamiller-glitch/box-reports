# WHOLE_TRADE_MANAGER_DESIGN_v1: EX-LON SECTION (Asia / London; 14 Dec 2026; research only; for W-OPS to assemble). Causal first: every stage-gated pack so far (take, cut, protect, giveback) shows no robust edge in EX-GATE's exact rows (best 2026 gains come with negative per-act value; the only forward row, v3a cut-off 2025-12-31, was +21.5k LOW / flipped at MEDIUM). The whole manager is a larger search over the same weak signals; the hindsight perfect-manager rates are a ceiling, not an act rate.

## 1. TRADE-STATE INPUTS (added to the 35; N10 / N11 become state inputs, not gates). All per second t (row index since the fill print), hold rule as recipes v1b: a no-print second carries the held price, clocks advance.
| input | exact arithmetic |
|---|---|
| lots_open_share | lots open now / lots at the fill, as the strategy holds them (training: the base manager's own half sale: 1 before it, 1 - max(1, floor(lots/2))/lots after: = N11 today). A live committee action (sell a third ...) changes it: see 3.6. |
| half_sold | 1 from the half-sale second (= N10 today), else 0 |
| stop_distance_now | s x (price now - working stop price) / R, in stops (>= 0 while the trade is open). Training needs the ENGINE's working stop per second (original stop, then each checklist / protect tightening): I do not hold it per second (N3_dstopR = 1 + open result is the ORIGINAL-stop proxy): EX-GATE's replay must supply `working_stop_price` by second, else the input is the proxy and says so. |
| n_actions_taken[type] | counts per type since the fill: partial sales, stop-to-entry, tighten steps (1-2), closes (type list fixed by EX-GATE's action menu); training = the BASE manager's own actions at the replay seconds (so almost always 0 or 1); live = base actions + committee actions |
| sec_since_action[type] | seconds since the last action of each type; a large constant (e.g. 99,999, never-before) while none; advances every second |
| best_open_R | pkR (running best open result in stops, hi/lo grid) |
| giveback_share | G2 = clip((pk - op)/pk, 0, 3), 0 while pk = 0 |
| sec_since_best | N2_sec_best |
| best_share_of_half_level | G1 = pk x R / (0.5 x target) |
| the existing 35 | unchanged, same clocks; F inputs 0 / NaN as today |
Total about 35 + 4 x (types) + 2 = 55-60 inputs; trees and logistic take them all, the GRU gets them as additional columns.

## 2. MEMBERS: how each scores EVERY action (A = the menu: hold, sell 1/3, sell 1/2, sell 2/3, stop-to-entry, tighten 1, tighten 2, close = 8 actions)
(a) PER-ACTION BINARY HEADS (trees + logistic): one head per action a (7 non-hold): target y_a(s) = 1 if value_a(s) > X_a (X_a = a dollar floor per action, e.g. $250 / 1 lot-equivalent; EX-GATE sets it) and a is no worse than hold. Output p_a(s) = calibrated (isotonic, out-of-fold) probability; the member's SCORE VECTOR is (p_a)_a; hold score = 1 - max_a p_a. Trees: 7 LightGBM heads (same 150-tree settings); logistic anchor: 7 heads (fast). Value variant: one regression head per action on value_a / (lots x 20 x R): output is the expected value in stops; rank by it.
(b) ONE MULTI-OUTPUT MODEL: LightGBM multiclass (softmax over the 8 BEST-ACTION classes; hold weighted down) or an MLP with 7 value outputs: one file, scores every action; rank by the class probability.
(c) DISTANCE / LOOK-ALIKE: Mahalanobis winner-loser per action (class means of states where a was best versus hold) and kNN over labelled states: output the share of the k neighbours whose best action is a (EX-NYPM's kinds, with the action as an extra label); score vector = neighbour shares.
(d) HAZARD HEADS: rev30 / rev120 / rev300 (reverse from here) map to the PROTECTIVE actions (stop-to-entry, tighten, close): score_a = calibrated hazard x a fixed action weight: they vote only for protective actions.
(e) SEQUENCE (GRU): same inputs, 8 outputs (softmax or per-action sigmoid), state reset at the fill; replay cap 3,600 s; scored only through a one-trade test file (as take v4).
Every member emits (score_a) and rank_a = rank of score_a / line_a among the actions above their own line (see 3).

## 3. VOTE ARITHMETIC
3.1 Per-action line: line_a is the calibrated score (out-of-fold isotonic of that member's score for action a) at which the first-fire share per trade equals dial x target_a, where target_a = EX-GATE's perfect-manager share for action a (the '> $1,000' line per action, small: protect 4.5 % Asia; the others from his table) and dial 0.5 / 1.0 / 1.5 (default LOW). Midpoint lines, tie-break real lines, as the existing packs.
3.2 RANK BEST: a member votes for action a at second s if score_a / line_a is the maximum over the actions with score_a >= line_a; if no action is above its line, the member votes HOLD.
3.3 S of M: an action is taken when >= S of the M members vote for the SAME action at s, for K = 5 consecutive seconds (the counter resets when the winning action changes or no action wins); M = 4-7, S = ceil(0.6 M); a member whose score is flat (above its line on > 95 % of rows) is dropped from the vote and named (as today).
3.4 Tie / conflict order (a stated order, protective wins): close > stop_to_entry > tighten 2 > tighten 1 > sell 2/3 > sell 1/2 > sell 1/3 > hold; two actions with S votes each: the more protective is taken.
3.5 Repeat rule (EX-GATE proposes): each action type at most once per trade; after any action a cooling of N seconds (N = 60 proposed) during which no committee action is taken; close ends the trade.
3.6 STATE AFTER A COMMITTEE ACTION: the training rows are BARE-TRADE states (labels on the bare trade); a committee action creates a state the model never saw (lots_open, stop distance, n_actions): the first slice must be ONE action per trade (the committee stops asking after its first action, as every stage-gated pack does now) or the labels must come from counterfactual engine replays after each action (EX-GATE's pilots). Until then the repeat rule is 'once per trade'.
3.7 TRAINING ROWS: every second of every trade from the fill to the exit with t < exit_second (Asia about 25.4 M rows, London about 8.7 M); 5 out-of-fold month blocks as now; recency half-life 6 months; trade weight 1 / rows per trade (each trade counts once), roll rows and the 3 trade defects excluded. HOLD CLASS: hold (nothing beats the base by the floor) is > 95 % of seconds: per-action heads use all rows of the trade-weighted set but hold rows are subsampled 1 in 20 with weight 20 per head so the head is not swamped and the compute drops 10 x; multiclass uses class weights; calibration is fitted on the full (not subsampled) out-of-fold rows.
3.8 Causal evidence form: every flag file out-of-fold AND a cut-off 2025-12-31 view; exact rows through EX-GATE with the random-timing and fixed-offset controls; first lines 2026 / last 8 weeks / worst day.

## 4. COMPUTE AND TIME PLAN (Asia; London about one third)
- Labels: EX-GATE's per-second, per-action value table on the bare trade (about 25 M rows x 7 actions) and the working-stop path: his lead time; I cannot start without it.
- Training: per head on the full rows about 1-3 h at 6 cores for trees (cut-pack heads took 1-3 h each); with the hold subsample (about 2.5 M rows per head) about 10-15 min per head: 7 trees heads about 1.5-2 h, 7 logistic heads about 10 min, multiclass about 40 min, hazard heads (existing definition) about 1 h; EX-NYPM's distance / look-alike / GRU on the 8-action labels: his time (GRU about 6 h in the earlier runs).
- FIRST ASIA PACK ETA: labels in hand + about 6-8 h to a pack of (a) + (b) + (d) + EX-NYPM (c) (no GRU): realistically the morning after the labels land; the GRU member 1 day later. London: about 2-3 h after Asia. Verification (relay-style check, test files, verifier) about 1 h per pack.
- The GIVEBACK pack (first slice, one action menu of 2) goes first as the stopgap: same machinery, 38 inputs; its exact rows tell whether per-action heads can find any edge before the whole manager is built.
