# WHOLE_TRADE_MANAGER_DESIGN_v1_r2 (EX-LON section merged; V2 as redefined by Josh, 14 Dec 2026, order 1950Zb; research only; written by W-OPS)

STATUS: SKELETON plus the package-layout section (sections 5, 6, 7 are W-OPS's and complete as a first version). Sections 1 to 4 and 8 are placeholders that EX-GATE, EX-LON and EX-NYPM fill; each section names its owner. A section that is not filled says "OPEN". Nothing here is a result; no number on this page is a measured effect. Where this page says "frozen layout" it means the v0b bundle layout used by every shipped pack (manifest.json, model_*.json, calibration_isotonic.json, stacking.json, lines.json, lines_vote.json, test_vectors.csv, test_sequences.csv, train_scores_first_fire.csv, SHA256SUMS; optional lines_final.json, score_quantiles.json, exit_seconds.csv).

## 0. What Josh asked (19:36Z and 19:38Z, as relayed)
"why do these models only act after it reaches half way?" then option 2: no stages at all, one voting committee from fill to exit choosing each second among doing nothing, cutting, booking, stop to entry, closing. V2 = this. The NQ 10-level book and ES/RTY per second move to V3.

## 1. LABELS (owner: EX-GATE) OPEN
To be written: the label arithmetic. Per second t and per action a, value(a, t) = the engine's result of taking a at t and then holding on the BARE trade (entry, original safety stop, target) minus the result of holding from t (same tape, engine as the scale); the per-second hindsight-perfect action = the best value (hold when no action beats hold); which actions the engine overlay can run; how a part-sale then continues (the rest follows the bare trade); cost and slippage in the scale. State which numbers are exact engine replays and which are tape proxies.

## 2. ACTION MENU (owner: EX-GATE with the relay's list) 
Josh's list: HOLD; SELL a part (SELL_THIRD, SELL_HALF, SELL_TWO_THIRDS of what is open; never the last lot unless the action is CLOSE; rounding rule for lots: OPEN); STOP_TO_ENTRY; TIGHTEN_1 and TIGHTEN_2 (one or two fixed steps in stops; the step size: OPEN); CLOSE (everything). Action names used in the package layout (section 5), fixed so the files do not change: `hold, sell_third, sell_half, sell_two_thirds, stop_entry, tighten_1, tighten_2, close`. An action that is impossible in the state (one lot open and a part sale; stop already at or past entry) has no score and no line: the file carries the column but the value is empty and `above` is 0.

## 3. REPEAT RULE (owner: EX-GATE) OPEN
The manifest key `repeats` states it (section 5.4). W-OPS proposal, for EX-GATE to accept or change: each action type may fire at most ONCE per trade, EXCEPT sells (a third, a half, a two-thirds sale each may fire once, and a sale can follow a sale while at least one lot stays open) and TIGHTEN (each step once); CLOSE ends the trade; after any action the K counter of THAT action resets and the other actions' counters continue; a state input (lots open, stop distance) changes the next second's inputs. Reason: the relay's own once-per-trade rule is the frozen behaviour of every shipped pack; a manager that fires the same action every second would turn the vote into a stream of orders.

## 4. FIXED PROTECTIONS (owner: EX-GATE) OPEN; Josh decides from this table
For each of: original safety stop, the risk cap, the session budget, the time limit, the half-sale at 0.5 x target, the profit checklist, the V1 committees (cut, take, protect): state ON (stays underneath as a safety net) or REPLACED by the manager, with the reason. W-OPS recommendation to put in front of Josh: stop, risk cap, session budget and time limit stay ON in V2 (they bound the loss if the model fails); the fixed half-sale and the checklist are what the manager may learn or beat, so they are ON in the shadow comparison and OFF only when Josh decides after the evidence rows; no V1 committee acts where the manager has the same action in the same session.

## 5. PACKAGE LAYOUT FOR A MULTI-ACTION COMMITTEE (owner: W-OPS) 
The frozen layout carries ONE action per bundle (`manifest.action`). The V2 bundle is the same folder with the same file names, the same hash file, and the same header-on-every-part packaging; these are the additions. Nothing in the frozen layout is renamed or dropped; the verifier's LAYOUT check passes the new bundle against v0b plus the keys below.

### 5.1 manifest.json
Keep every v0b key. `action` becomes `"manage"` (string) and a new key `actions` lists the action names of section 2 in the PROTECTIVE ORDER (first = most protective, section 5.5). New keys:
- `bundle_kind`: `"whole_trade_manager"` (a reader that does not know it must refuse, not guess).
- `actions`: ["close","stop_entry","tighten_2","tighten_1","sell_two_thirds","sell_half","sell_third","hold"] (the order is the tie-break; `hold` is last, the least protective).
- `members`: list as now; each member entry adds `outputs`: the action names it scores (all of them, or a subset where a member kind cannot score an action, in which case it does not vote on the missing ones and S counts only members that score the action: stated in 5.5).
- `lines`: per dial, per action, per member (see 5.2); `vote`: {"S": 4, "of": M, "K": 5, "voters_by_action": {action: [members]}, "order": "<the 5.5 rule as text>", "rank_rule": "..."}.
- `state_inputs`: the trade-state features appended to `features` (lots open as a share, stop distance now in stops, stop moved to entry flag, each action taken count, seconds since each; names and recipes in section 8). The order of `features` is the order the members read, as now (by name where the member has `input_names`).
- `repeats`: the rule of section 3 as machine text, for example {"once_per_action": true, "sell_may_follow_sell": true, "close_ends": true}.
- `label`: the one-line label definition of section 1 and `label_horizon_s`.
- `fixed_protections_on`: the list of section 4 (strings).
- `replay_seconds`, `gru_replay`, `row_set`: as v0b; `row_set` lists the first and last second the committee is asked (here: t = 0 to the exit; no stage gate).

### 5.2 lines.json and lines_vote.json
Same file names and the same dial names (LOW / MEDIUM / HIGH = 0.5 / 1.0 / 1.5 x the dial target). One line per (dial, action, member) and one committee line per (dial, action):
`{"LOW": {"target_act_rate": x, "actions": {"close": {"target_act_rate": x1, "member_lines": {member: v}, "committee_line": v, "vote_first_fire_rate_out_of_fold": r}, ...}}}`. The target act rate per action: stated by EX-GATE / EX-LON (OPEN), and recorded per action. The line is on the member's CALIBRATED value (isotonic), as now; `above` is strict (`>`), float64, as now.

### 5.3 test_vectors.csv (1,000 random rows plus the fixed rows, as now)
Same leading columns as v0b (`tix,t,is_random`, then the inputs in manifest order, now INCLUDING the state inputs). Per member and action: `raw_<member>_<action>` and `p_<member>_<action>` (stateful members: the stored raw from the full replay, as now). Then for the committee and each action: `score_<member>_<action>` (the calibrated value the vote reads; equals `p_` unless the stack is used), `rank_<member>_<action>` (1 = this member's best action among those it scores; ties broken by the protective order), `above_<member>_<action>_<DIAL>` (0/1, strict above the member line for that action), `committee_p_<action>`, `committee_above_<action>_<DIAL>`, `votes_<action>_<DIAL>` (the number of members that rank this action best AND above its line). A column that cannot exist for an action in a state is written empty.

### 5.4 test_sequences.csv (contiguous rows of whole trades, for the relay-style counter)
`tix,t,dial,` then the state at that second (`lots_open_share, stop_dist_R, actions_taken_bitmap`) and, per action: `above_<action>` (the vote condition holds at this second: at least S members rank the action best and above its line), `consec_<action>` (the run length of `above_<action>`; reset to 0 on a not-above second AND on a gap in t, as the relay does now; the counter keeps counting while the action is not allowed), `fire_<action>` (1 at the second the run reaches K, once per trade for an action that is once-per-trade, and the repeats rule otherwise), and one final column `fired` (the action that acts this second after the conflict rule, empty if none). The state columns follow the engine's own sequence (a sale at t changes `lots_open_share` at t+1): the file is generated by the replay with the actions applied, so a sequence is only valid together with the actions that were taken in it; the file says so in a `taken_in_replay` column.

### 5.5 The vote and the conflict rule (the arithmetic the sidecar codes)
At each second t and for each allowed action a: the member m "ranks a best" when a has the highest calibrated score among the actions m scores, ties to the more protective action; the vote for a counts members that rank a best AND have score(m, a) strictly above line(m, a, dial). `above_<a>` = (votes >= S). The run counter per action as in 5.4. Several actions may reach K at the same second: the MORE PROTECTIVE action wins (order in `actions`); the others' counters are NOT cleared (they may fire later). The committee form (stacked score) uses the same rule with the stacked score per action and the committee line. A member that does not score an action is removed from both numerator and denominator for that action only if the manifest says so in `voters_by_action`; otherwise S of M is over all members. OPEN for EX-LON: S per action, and whether the stack is per action.

### 5.6 train_scores_first_fire.csv
Columns `tix,dial,rule,action,first_fire_t` (one row per trade, dial, rule, action: the first second the action would fire if it were the only action; the conflict rule is applied in a second file `train_scores_fired.csv` with `tix,dial,rule,t,action` in the order fired, because the repeats rule makes the fired list longer than one row per trade). Optional files as now (lines_final.json, score_quantiles.json, exit_seconds.csv); `exit_seconds.csv` also lists, per trade, the second of the exit so the row-set check runs on the whole trade.

### 5.7 Parity package (`EVERY_SECOND_PARITY_<AUTHOR>_MANAGER_v1/`)
trades.csv (as now plus `lots`, `R_pts`, `target_pts`, `half_sale_rule`), prints.csv, minute_bars.csv, `inputs_every_second.csv` (the 35 or more inputs PLUS the state inputs, 17 digits; the state inputs are computed from the replay with the actions applied, so the file also carries `taken_in_replay`), `actions_replay.csv` (`tix,t,action,lots_before,lots_after,stop_before,stop_after`), SHA256SUMS. W-OPS checks: the state inputs are re-derived from the actions file and the prints by an independent implementation at 1e-9; actions are applied exactly as the label page says.

### 5.8 Verifier changes W-OPS will make (when a first bundle exists)
Per-action LAYOUT check against this section; by-name scoring per member and action; rank and above recomputed; relay-style counter per action with the conflict rule; row set from t = 0 to the exit; first-fire and fired CSV recompute; rates per action against dial x target (tolerance 0.03); the opposite-risk evidence is NOT part of the verifier.

## 6. WHAT THE PACKAGE CANNOT SHOW (W-OPS, standing)
No label value on this page is an exact replay until EX-GATE's engine runs the action overlay; an act rate is a rate of the vote, not an income; every income line carries the entry-set effect note (the acted sum and per-act column are the action's own effect; the total is a statement about the engine's rules); selection or fixed-second controls are in a block "hindsight ceiling, not causal".

## 7. EVIDENCE FORM (W-OPS; to be filled when numbers exist)
Causal rows first: 2026, last 8 weeks, worst day, then all months; per action and per dial; opposite-risk rows (the same action when the manager is wrong: the stopped-out remainder after a part sale, the re-entry after a close) beside every gain row.

## 8. MEMBERS, INPUTS AND STATE RECIPES, VOTE ARITHMETIC
### 8.0 Reconciliation notes by W-OPS (read before 8.1; the owners decide)
1. RANK RULE differs. Section 5.5 (W-OPS draft): a member ranks the action with the highest calibrated score. EX-LON 3.2: the highest score/line among actions above their line; no action above its line = the member votes HOLD. Package consequence: either works with the layout of section 5 (the `rank_` column is defined by the rule chosen); the manifest key `vote.rank_rule` must name it. W-OPS recommends EX-LON's rule (it makes lines comparable across actions) and adds `vote_hold_<member>` to test_vectors so HOLD votes are explicit.
2. K counter differs. 5.4 (W-OPS): per-action run length, reset on not-above. EX-LON 3.3: one counter on the WINNING action, reset when the winner changes. Package consequence: test_sequences carries `winner`, `winner_votes` and `consec_winner` instead of per-action consec; the relay (sidecar) must implement the same. The lead decides; the layout in 5.4 changes accordingly in _r3.
3. REPEATS differ. 3 (W-OPS proposal) and EX-LON 3.5: once per type plus a 60 s cooling. EX-LON 3.6: the first slice is ONE ACTION PER TRADE because labels are on the bare trade and a state after an action was never seen in training. W-OPS adds this to the package: manifest `repeats` = {"max_actions_per_trade": 1, "cooling_s": 60, "once_per_type": true}; the multi-action form waits for counterfactual labels (EX-GATE).
4. `stop_distance_now` needs the engine's working stop per second from EX-GATE (until then the original-stop proxy N3_dstopR, and the manifest says `stop_distance: "proxy"`).
5. Per 1955Z (no evaluation-only work): this page carries no income or holdout numbers; section 7 is a form only.
### 8.1 EX-LON (Asia / London), text of autopilot/WHOLE_TRADE_MANAGER_DESIGN_EXLON_SECTION_v1.md verbatim

#### 1. TRADE-STATE INPUTS (added to the 35; N10 / N11 become state inputs, not gates). All per second t (row index since the fill print), hold rule as recipes v1b: a no-print second carries the held price, clocks advance.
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

#### 2. MEMBERS: how each scores EVERY action (A = the menu: hold, sell 1/3, sell 1/2, sell 2/3, stop-to-entry, tighten 1, tighten 2, close = 8 actions)
(a) PER-ACTION BINARY HEADS (trees + logistic): one head per action a (7 non-hold): target y_a(s) = 1 if value_a(s) > X_a (X_a = a dollar floor per action, e.g. $250 / 1 lot-equivalent; EX-GATE sets it) and a is no worse than hold. Output p_a(s) = calibrated (isotonic, out-of-fold) probability; the member's SCORE VECTOR is (p_a)_a; hold score = 1 - max_a p_a. Trees: 7 LightGBM heads (same 150-tree settings); logistic anchor: 7 heads (fast). Value variant: one regression head per action on value_a / (lots x 20 x R): output is the expected value in stops; rank by it.
(b) ONE MULTI-OUTPUT MODEL: LightGBM multiclass (softmax over the 8 BEST-ACTION classes; hold weighted down) or an MLP with 7 value outputs: one file, scores every action; rank by the class probability.
(c) DISTANCE / LOOK-ALIKE: Mahalanobis winner-loser per action (class means of states where a was best versus hold) and kNN over labelled states: output the share of the k neighbours whose best action is a (EX-NYPM's kinds, with the action as an extra label); score vector = neighbour shares.
(d) HAZARD HEADS: rev30 / rev120 / rev300 (reverse from here) map to the PROTECTIVE actions (stop-to-entry, tighten, close): score_a = calibrated hazard x a fixed action weight: they vote only for protective actions.
(e) SEQUENCE (GRU): same inputs, 8 outputs (softmax or per-action sigmoid), state reset at the fill; replay cap 3,600 s; scored only through a one-trade test file (as take v4).
Every member emits (score_a) and rank_a = rank of score_a / line_a among the actions above their own line (see 3).

#### 3. VOTE ARITHMETIC
3.1 Per-action line: line_a is the calibrated score (out-of-fold isotonic of that member's score for action a) at which the first-fire share per trade equals dial x target_a, where target_a = EX-GATE's perfect-manager share for action a (the '> $1,000' line per action, small: protect 4.5 % Asia; the others from his table) and dial 0.5 / 1.0 / 1.5 (default LOW). Midpoint lines, tie-break real lines, as the existing packs.
3.2 RANK BEST: a member votes for action a at second s if score_a / line_a is the maximum over the actions with score_a >= line_a; if no action is above its line, the member votes HOLD.
3.3 S of M: an action is taken when >= S of the M members vote for the SAME action at s, for K = 5 consecutive seconds (the counter resets when the winning action changes or no action wins); M = 4-7, S = ceil(0.6 M); a member whose score is flat (above its line on > 95 % of rows) is dropped from the vote and named (as today).
3.4 Tie / conflict order (a stated order, protective wins): close > stop_to_entry > tighten 2 > tighten 1 > sell 2/3 > sell 1/2 > sell 1/3 > hold; two actions with S votes each: the more protective is taken.
3.5 Repeat rule (EX-GATE proposes): each action type at most once per trade; after any action a cooling of N seconds (N = 60 proposed) during which no committee action is taken; close ends the trade.
3.6 STATE AFTER A COMMITTEE ACTION: the training rows are BARE-TRADE states (labels on the bare trade); a committee action creates a state the model never saw (lots_open, stop distance, n_actions): the first slice must be ONE action per trade (the committee stops asking after its first action, as every stage-gated pack does now) or the labels must come from counterfactual engine replays after each action (EX-GATE's pilots). Until then the repeat rule is 'once per trade'.
3.7 TRAINING ROWS: every second of every trade from the fill to the exit with t < exit_second (Asia about 25.4 M rows, London about 8.7 M); 5 out-of-fold month blocks as now; recency half-life 6 months; trade weight 1 / rows per trade (each trade counts once), roll rows and the 3 trade defects excluded. HOLD CLASS: hold (nothing beats the base by the floor) is > 95 % of seconds: per-action heads use all rows of the trade-weighted set but hold rows are subsampled 1 in 20 with weight 20 per head so the head is not swamped and the compute drops 10 x; multiclass uses class weights; calibration is fitted on the full (not subsampled) out-of-fold rows.
3.8 Causal evidence form: every flag file out-of-fold AND a cut-off 2025-12-31 view; exact rows through EX-GATE with the random-timing and fixed-offset controls; first lines 2026 / last 8 weeks / worst day.

#### 4. COMPUTE AND TIME PLAN (Asia; London about one third)
- Labels: EX-GATE's per-second, per-action value table on the bare trade (about 25 M rows x 7 actions) and the working-stop path: his lead time; I cannot start without it.
- Training: per head on the full rows about 1-3 h at 6 cores for trees (cut-pack heads took 1-3 h each); with the hold subsample (about 2.5 M rows per head) about 10-15 min per head: 7 trees heads about 1.5-2 h, 7 logistic heads about 10 min, multiclass about 40 min, hazard heads (existing definition) about 1 h; EX-NYPM's distance / look-alike / GRU on the 8-action labels: his time (GRU about 6 h in the earlier runs).
- FIRST ASIA PACK ETA: labels in hand + about 6-8 h to a pack of (a) + (b) + (d) + EX-NYPM (c) (no GRU): realistically the morning after the labels land; the GRU member 1 day later. London: about 2-3 h after Asia. Verification (relay-style check, test files, verifier) about 1 h per pack.
- The GIVEBACK pack (first slice, one action menu of 2) goes first as the stopgap: same machinery, 38 inputs; its exact rows tell whether per-action heads can find any edge before the whole manager is built.

### 8.2 EX-NYPM (NY): OPEN, asked 19:41Z.

## 9. ORDER OF WORK AND DUE
ASIA and NY PM first, then NY AM and London. First complete version of this page: due within about 2 hours of 19:50Z (the relay's order). Version names: this file is v1; later fills are written as _r2, _r3 (a path once sent is never edited).
