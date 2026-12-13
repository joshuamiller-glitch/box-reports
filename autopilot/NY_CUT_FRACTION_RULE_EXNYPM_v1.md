# NY cut a third / cut two thirds before the half: the exact rule and the bundle design note (EX-NYPM, 13 Dec 2026; rule facts from EX-GATE's overlay and manager code)
## The action (the replayed one)
- When: at the pre-half steps 60, 180 and 600 s after the fill (the model is scored only there; first step whose score is at or above the dial threshold; once per trade), only while the half-target sale has NOT happened (N10_half_done = 0) and the trade has 2 or more open lots (a 1-lot trade is never touched).
- How many lots are sold, from n open lots, at the next print, market:
  - cut a third: max(1, min(n-1, floor(n/3)))
  - cut two thirds: max(1, min(n-1, floor(n x 2/3)))
  A floor, at least 1, never all n. Examples (cut a third / cut two thirds): n=2 sells 1 / 1; n=3 sells 1 / 2; n=4 sells 1 / 2; n=6 sells 2 / 4; n=9 sells 3 / 6.
- The remainder (n minus sold lots) stays open with the SAME stop and the SAME final target: the manager does not change either price. The half-target sale is untouched by the cut: it still fires once, when best open profit reaches 0.5 T, on the lots open at that moment, quantity max(1, floor(0.5 x open lots)), only if open lots >= 2 (so a 1-lot remainder has no half-target sale). The stop to entry after that sale follows the existing rule.
- Caveat (EX-GATE): he did not audit how the engine resizes the resting stop and target orders to the smaller quantity; the replays are consistent with it.
- Never widens a stop; never above the capped lots (it only sells).
## The model that picks the moment (NYPM)
Boosted full-stop classifier ("will this trade end in a full stop") on the 30 in-trade inputs + the 13 desk-state / session-range inputs (NY_DESK_RANGE_RECIPE_EXNYPM_v1.md); LOW dial (top 5 percent of the training scores). EX-GATE K15: cut two thirds LOW worst day -24.6k / -17.9k / -12.6k (base -25.3k / -18.4k / -12.6k), income +53.5k / +58.2k / +27.5k / +4.8k.
## Bundle design note (no bundle yet)
- The relay's strategy knows the actions tighten_post, take, tighten_pre, tighten_pre_025 and cut_half. cut_third and cut_two_thirds need NEW action names and a new executor: sell the computed lots at the next print, once per trade, before the half only.
- Folder names by the layout rule: NYPM_cut_two_thirds and NYPM_cut_third (target = folder name; the builder's ACTIONS table needs the two names, stage 'before the half (N10_half_done = 0)', half_done_required 0; a 'min_lots_at_entry 2' condition and the lot-count formula in the manifest 'action' block).
- Members: the 3-seed average as ONE tree ensemble with leaf/3 and three identical members (the v7 form), 43 inputs = 30 + 13, early stopping off with fixed seeds; manifest names the 13 inputs with their windows and missing rules (the recipe) and 'requires_live_desk_range_inputs'; dial_default LOW; evidence = EX-GATE K15 rows on the rolling-month flags; the final fit has no row of its own.
- Build only after: (1) the relay says the strategy can compute the 13 inputs (recipe), (2) EX-GATE replays the three-training-end files, (3) the relay adds the two action names.
