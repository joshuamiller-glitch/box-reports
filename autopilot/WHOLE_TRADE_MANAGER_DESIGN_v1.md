# WHOLE_TRADE_MANAGER_DESIGN_v1 (V2 as redefined by Josh, 14 Dec 2026, order 1950Zb; research only; written by W-OPS)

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

## 8. MEMBERS, INPUTS AND STATE RECIPES, VOTE ARITHMETIC (owner: EX-LON for Asia / London, EX-NYPM for NY) OPEN
To be written: members per session (4 to 7, kinds), what each scores (the 8 actions) and how a member kind scores a multi-action label (one head per action, or one multi-output head); input recipes for the state inputs in the style of EVERY_SECOND_INPUT_RECIPES_EXLON_v1b (per second, hold rules on no-print seconds, 17-digit parity); S, M, K and the target act rate per action; NY specifics (AM / PM clocks, first_row_second, depth pollution note); first parity form from each.

## 9. ORDER OF WORK AND DUE
ASIA and NY PM first, then NY AM and London. First complete version of this page: due within about 2 hours of 19:50Z (the relay's order). Version names: this file is v1; later fills are written as _r2, _r3 (a path once sent is never edited).
