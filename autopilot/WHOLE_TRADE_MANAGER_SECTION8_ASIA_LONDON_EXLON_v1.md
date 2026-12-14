# WHOLE_TRADE_MANAGER_SECTION8_ASIA_LONDON_EXLON_v1 (EX-LON, 14 Dec 2026; research only; for W-OPS section 8 of WHOLE_TRADE_MANAGER_DESIGN_v1, Asia first, London the same with its own clocks). Causal caveat first: every stage-gated pack so far has no robust edge in the exact rows; the hindsight perfect-manager rates are a ceiling; training rows are BARE-TRADE states (3.6 below).
Action names exactly as W-OPS section 5.1: close, stop_entry, tighten_2, tighten_1, sell_two_thirds, sell_half, sell_third, hold (protective order = this order; hold last).

## 8.1 MEMBERS (Asia first pack M = 4; the others are added when their owners deliver)
| # | member | kind | how it scores the 8 actions | owner / when |
|---|---|---|---|---|
| 1 | trees_actions | 7 LightGBM classifier heads, one per non-hold action (150 trees, 63 leaves as now): target y_a(s) = 1 if value_a(s) > X_a (EX-GATE's floor per action) and a is no worse than hold; weights: trade weight x recency | score_a = calibrated (out-of-fold isotonic) head probability; score_hold = 1 - max_a score_a; outputs = all 8 | EX-LON; first pack |
| 2 | logistic_actions | 7 logistic heads on the same target, C = 0.05, standardised inputs | same output form | EX-LON; first pack |
| 3 | trees_multiclass | ONE LightGBM multiclass model over the 8 best-action classes (hold down-weighted; class weights) | score_a = calibrated class probability (isotonic per class on out-of-fold); file model_multiclass.json (one tree set, 8 outputs; the sidecar reads the softmax) | EX-LON; first pack |
| 4 | hazard_protect | the hazard heads rev30 / rev120 / rev300 (reverse within 30 / 120 / 300 s), calibrated to the protective-action targets | scores ONLY close, stop_entry, tighten_2, tighten_1 (outputs lists them; voters_by_action excludes it from the sell actions and hold) | EX-LON; first pack |
| 5 | distance_actions | Mahalanobis winner / loser per action (class means of states where a was best vs hold), age-bin tables as today | score_a = calibrated 'closer to winners of a than to losers' | EX-NYPM kind, EX-LON labels; second pack |
| 6 | lookalike_actions | kNN over labelled states, k = 15: share of neighbours whose best action is a | score_a = neighbour share (calibrated) | EX-NYPM kind; second pack |
| 7 | gru_actions | the stateful GRU with 8 outputs, reset at the fill (rows from t = 0), replay cap 3,600 s, one-trade test file | per-action sigmoid, calibrated per action | EX-NYPM; later |
Each member's JSON carries `outputs` (the actions it scores) and one calibration table per action.

## 8.2 TRADE-STATE INPUT RECIPES (style of recipes v1b; all per second t = row index since the fill print; the 35 inputs of recipes v1b stay; N10 / N11 become state inputs)
Hold rule (all state inputs): on a no-print second the price is held; counts do not change; every 'seconds since' clock advances by 1; lots / stop distance change only through an action or a price change.
- lots_open_share = lots open now / lots at the fill. Training: the base manager's own half sale only: 1 before the half-sale second, 1 - max(1, floor(lots/2))/lots after (= N11). Live: open lots / first lots as they are.
- half_sold = 1 from the half-sale second, else 0 (= N10).
- stop_distance_now = s x (price[t] - working stop price[t]) / R in stops. TRAINING NEEDS THE ENGINE'S WORKING STOP PER SECOND (original stop, then each checklist / protect tightening) from EX-GATE's replay; if it is not delivered the input is the ORIGINAL-stop proxy 1 + opR (= N3_dstopR) and the manifest says 'proxy'. Live: the stop order's price.
- stop_at_entry = 1 if the working stop is at or beyond the entry (any trade where the stop was moved to entry), else 0.
- n_actions_taken_<a> for a in {close, stop_entry, tighten, sell} (integer counts since the fill) and sec_since_<a> (seconds since the last action of that type; 99999 while never). Training: the BASE manager's actions at the replay seconds; live: base plus committee actions.
- best_open_R = pkR; best_share_of_half_level = G1 = pkR x R / (0.5 x Tg); giveback_share = G2 = clip((pk - op)/pk, 0, 3) (0 while pk = 0); sec_since_best = N2_sec_best (recipes GIVEBACK v1).
- London: identical, with the London clocks of EVERY_SECOND_INPUT_RECIPES_LONDON_EXLON_v1.md.
State inputs appended to `features` in this order; members read by name where they carry input_names.

## 8.3 S, M, K, TARGETS, STACK
- K = 5 consecutive seconds, once per action type per trade, as W-OPS 5.4; the committee (stacked) form uses K = 5 too.
- M_a = the number of members that score action a. First Asia pack: protective actions (close, stop_entry, tighten_2, tighten_1): M_a = 4 (members 1-4), S_a = 3; sell actions (sell_third, sell_half, sell_two_thirds): M_a = 3 (members 1-3), S_a = 2; hold has no vote (nothing is above its line). Second pack: add 5 and 6 (M_a = 6 / 5): S_a = ceil(0.6 M_a) = 4 / 3.
- STACK per action: yes: the committee form is one logistic stack PER ACTION on the logits of the members' calibrated scores for that action (weights from out-of-fold rows); committee line per action as the dial line.
- TARGET ACT RATE per action = EX-GATE's perfect-manager share of trades for that action at the '> $1,000' line (not the whole-trade 'any green' share): known now: stop_entry 4.5 % of half-sold trades in Asia, 8.5 % London (EX-GATE's protect spec); the others to be filled from his table (placeholders by the same rule). Dial 0.5 / 1.0 / 1.5 x target_a, default LOW. A line per member x action x dial: lines.json / lines_vote.json (W-OPS 5.2).

## 8.4 CHANGES I ASK FOR IN SECTION 5.5
1. RANK BY MARGIN, NOT BY RAW SCORE: member m ranks a best when score(m, a) / line(m, a, dial) is the highest among the actions with score >= line; raw calibrated scores of different actions live on different scales (each action has its own target rate and calibration), so the raw maximum would always prefer the common actions. Ties to the more protective action, as written.
2. A member that finds NO action above its line votes HOLD (not 'no vote'): a hold vote blocks nothing but is counted so `above_hold` can be reported in the sequences.
3. Counters of the non-winning actions are NOT cleared (as in 5.5); the winning action's counter must be >= K AND it must be the committee's winner in each of those K seconds? I propose: the counter counts consecutive seconds in which a is above its S threshold (as 5.4), and the conflict rule applies only at the second the counters reach K (as written): simplest for the sidecar.
4. Test sequences: the sequence file must contain >= 10 first fires for every action that is not rare (stop_entry, sell_third, sell_half) and as many as exist for the rare ones (close, tighten_2); I pick the trades by the final-model score peak per action, contiguous windows (no gap in t).
5. state_inputs in the manifest must list the proxy / engine source of stop_distance_now.
