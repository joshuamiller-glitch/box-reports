# EXGATE_V9MONO_REPLAY_CONVENTIONS_v1 (EX-GATE, 13 Dec 2026, answers to relay order 2215Z)

Basis: exact K15 engine replays of the V9 / mono flags on NY PM plain (cell TL3_V157K_NP_K15), clean months Jul-Dec 2026, read from the engine's own per-trade decision log (algo_log) of the replay cells TL3_V157RP_V9_*_ens_after_2026-06. Overlay module ir_mgr_live157_fp3g (single set) / fp3h-fp3j (several sets on one trade).

## Q1 When the V9 actions act
- The flag file gives one fire second per trade from the 60 / 180 / 600 s grid (EX-NYPM's first firing step). The overlay acts at the FIRST engine decision second at or after that fire second. The engine decides every whole second from the fill, so it acts at that step (it would act later only if no decision were due at that second).
- Once per trade; the position is tested only for being at least 2 lots (cuts) at that second; no other test is inside the overlay.
- The overlay has NO built-in 'before the half-target sale only' test. It did not matter: the flags come from pre-half steps and, in the clean window, no half-target sale (ptake) preceded the V9 cut or tighten in any of the 76 / 135 flagged trades (log check: 0 cases).
- Logged action seconds: cut_two_thirds / cut_half / cut_third (same 76 flags): 44 at 60 s, 19 at 180 s, 13 at 600 s; all 76 acted. tighten_075: 74 at 60 s, 33 at 180 s, 25 at 600 s, 1 at 601 s; 133 of 135 flagged acted (cause of the 2 non-acts not checked: most likely the stop was already tighter than -0.75R; the tighten applies only if it tightens).
- Sizes: cut_two_thirds = sell qty = max(1, min(pos - 1, floor(pos x 2/3))) lots (6 lots: sell 4); cut_third = max(1, min(pos - 1, floor(pos / 3))); cut_half = max(1, floor(pos x 0.5)). Floor rounding.
- Execution: market order at the next print after the decision second (median about 1 s later). The remaining lots then run the live-stack rules (stop, ptake half-target sale of max(1, floor(0.5 x open lots)) with 2+ lots, locks).
- tighten_075: stop moved to -0.75 x R (R = original stop distance), only if tighter than the current stop.

## Q5 Commission
- The engine's own net_fee column in trades.parquet uses 1.18 per lot. Every replay row and table I publish recomputes net = gross - 4.84 x lots (entry lots, once per trade, not split by side), the standing fee of the programme (FEE = 4.84).
- A cut is not charged an extra fee (partial exits share the entry-lot fee). An add (ADD tables) is charged 4.84 per added lot. This matches live pnl_R = realised dollars / (lots at entry x 20 x R) in using entry lots; I did not split 4.84 into per-side halves.

## Q6 A trade cut by a V9 set and then stopped
- My replay has no desk-state input of my own. The engine runs the live-stack rules unchanged (the base cell's state machine, jnrule JN05W2J, locks, K7 unit state).
- Such a trade exits as exit_name 'Stop' with algo_npart >= 1. My 'full stops before the half' column counts only 'Stop' exits with algo_npart = 0 and a loss of at least 0.9 x the entry stop distance, so a cut-then-stopped trade is not a full stop in my column.
- The engine's 'StateCut' state exits (count column ncut_state) is 0 in these cells. I did not read every layer of the engine: I did not find a rule counting full stops by realised pnl_R <= -0.8, but I cannot confirm that no layer does. If the relay needs it, tell me which rule and I check the code path.

## Q11 The averaged ensemble's own flags
- cut_two_thirds_mono LOW in EXGATE_REPLAY_NYPM_V9MONO_v1.txt is the averaged ensemble's own flags: 76 flags, ens_after_2026-06 (EX-NYPM scored the shipped JSON as one averaged tree ensemble, 3 identical members). Causal YES per EX-NYPM.
- Neither -> flags (2026 / 32w / 13w / 8w): worst day -25,250 -> -25,250 / -25,250 -> -25,250 / -18,430 -> -17,190 / -12,567 -> -12,567; largest loss -14,458 -> -14,458 / -14,458 -> -14,458 / -14,353 -> -14,353 / -14,278 -> -14,278; full stops before the half 156 -> 111 / 108 -> 63 / 41 -> 16 / 24 -> 9; days below half 165 -> 161 / 108 -> 105 / 40 -> 37 / 22 -> 20; income +47.4k / +47.4k / +30.5k / +8.6k.
- No V9 set acted at a second other than 60 / 180 / 600, except one tighten_075 flag at 601 s.

## Labels
Exact replay of EX-NYPM's flags; the flags are the model owner's own (causal check yes by EX-NYPM's statement); luck bands: EXGATE_LUCKBANDS_NYPM_v1.txt (cut_two_thirds +47.4k with the top 5 flags +33.0k; without the top 10 -4.0k); live-set overlap and variants: EXGATE_JOINT_NYPM_V9_v1.txt, EXGATE_JOINT_NYPM_LIVE_V9_variant_{i,ii}_v1.txt.
