# WALKBACK SCHEMA (W-OPS, one canonical results format; every agent writes it; research only; v1, 12 Dec 2026)
Written by W-OPS as the scoreboard owner (relay orders 1920Z and 1925Z). One row = one (manager, week it was trained on, week it was run on, session) result. Files: autopilot/WALKBACK_RESULTS_<AGENT>_<FAMILY>_<SESSION>_v<n>.csv (AGENT = EXLON, EXNYPM, EXGATE, WOPS; add a new version number, never overwrite). The scoreboard builders read every file with that name pattern. First line = the header below, comma separated, no quotes except around a notes field; missing value = empty (never 0 for a missing number).

## COLUMNS (the first twelve are REQUIRED; the rest are required where marked)
| column | meaning |
|---|---|
| family | model family: LGBM, XGB, CATB, RF, ET, LOGIT, ENET, MLP, SEQ, HAZARD, QUANT, KNN, FQI (policy learner), TREE, RULES; mixes: MIX_AVG, MIX_VOTE_k_of_n, MIX_STACK, MIX_ONEPERDEC, MIX_MODEL_AND_RULE; the plain readout: SETTINGS_<family>; the consensus: CONSENSUS; the long-history fits: LONG6M_<family>, LONG12M_<family>; references: PERFECT (the labels themselves), ENGINE (no manager, the Sunday cap lots) |
| trained_on_week | the Monday date (YYYY-MM-DD) of the single week the manager was fitted on (per-week method); for long-history fits: TRAIN_<first>_<last> (the first and last day of the training span); for the rolling check: ROLL_TO_<YYYY-MM> (train to the end of that month) |
| run_on_week | the Monday date of the week it was run on; for the rolling check: the month MONTH_<YYYY-MM>; for last week held out: 2026-12-07 |
| session | AS (Asia), LO (London), NYAM, NYPM, or ALL (the whole book of the sessions the agent holds; say which in notes) |
| capture | (manager income - engine income) / (perfect-manager income - engine income) over the run_on_week trades of that session; the share of the perfect-manager gap it closes; can be negative; empty if the gap is below 1,000 dollars (then fill perfect_gap_dollars and leave capture empty) |
| worst_day | the worst day net in dollars over the run_on_week (the week's five or six sessions); negative number |
| largest_loss | the lowest single-trade net in dollars; negative |
| days_below_half | days that end below half the day's peak on the CLOSED-TRADE basis (cumulative net by exit time, peak at least 0), as a count, and the number of days in the notes; for a week of 5 days a count 0-5 |
| plus50_to_full_stop | the count of trades that reached 0.5 x the target (or 0.5 x the reference target) and then ended at a full stop by the stop order (average exit at or below -0.9 R); an integer |
| income | the week's total net dollars of the manager's trades at the Sunday cap lots, fees included (4.84 per lot per round turn, as the canonical simulator) |
| dollars_vs_engine | income minus the engine income of the same trades (the Sunday cap lots, no manager); ONE COLUMN, NOT THE VERDICT |
| tag | BEST_OF_FOUND (the best manager found for that family and session, whatever it captures), LEAD, CONFIRMED (carries on unseen weeks by the tests of the schema notes below); never 'no model piece' |
| perfect_gap_dollars | REQUIRED: perfect-manager income minus engine income for that week and session |
| n_trades | REQUIRED: trades in the cell |
| label_version | REQUIRED: the labels file and its version (for example EXGATE_LASTWEEK_PERFECT_MANAGER_v3 or the 12-month label file name) |
| action_set | REQUIRED: the actions the manager may take (HOLD, CUT_PART, CUT_ALL, TIGHTEN, TAKE_PART, TAKE_ALL, TARGET_LIFT, TARGET_REMOVE, SCALE_IN) as a plus-separated list |
| decision_clock | REQUIRED: 5S_NEXT_PRINT (the realistic one) or other (then say what) |
| feature_set_id | REQUIRED: the feature list id registered in the leakage check (see WALKBACK_LEAK_CHECK_WOPS.md) |
| leak_check | REQUIRED: PASS or FAIL or PENDING (the scoreboard excludes FAIL rows and prints PENDING rows with a flag) |
| seed | optional: the random seed |
| notes | optional: free text, quoted |

## DEFINITIONS (one meaning for every agent)
- ENGINE = the Sunday build trades at the cap lots with no manager actions beyond the engine's own exit structure (the exact base lists: EXGATE_KC10_BASE_TRADES_69N_v2.csv Asia, EXGATE_LONDON_K10_trades_v1.csv London, EXGATE_NYAM_K10_item2_ON_trades.csv NY AM, EXGATE_NYPM_K10_trades_v1.csv NY PM); the trades are the CURRENT MIX of books.
- PERFECT = the realistic perfect manager: 5-second decisions, next print, the full action set; income of the same trades under the labels.
- CAPTURE and the four numbers lead every post; income and dollars_vs_engine are columns, not the verdict.
- WEEK = Monday to Sunday of the engine's night labels: the Asia night belongs to the week of its night_label (the session starts the evening before); NY and London to the ET date of the entry.
- WALK BACK (step D) = run the week-W manager UNCHANGED on week V (V not equal W); the diagonal (V = W) is in-sample and is marked in_sample = 1 in notes and excluded from every summary.
- ROLLING (the 1925Z check): fit to the end of month M, run on month M+1; each month is scored unseen once. LAST WEEK HELD OUT: fit up to 4 Dec, run on 7-11 Dec (and the 4 weeks before it held out of one fit as the final unseen check); the shipped bundle is refitted on everything.

## WHAT THE SCOREBOARD BUILDS FROM THESE FILES (W-OPS; script code/walkback_scoreboard_wops.py, output autopilot/WALKBACK_BOARD_WOPS_<n>.md and .csv)
1. WEEK-BY-WEEK MATRIX per family and session (rows trained on, columns run on; cells = capture; last week's row first).
2. OVERLAP TABLE (step E): per setting the value across the week-managers: STABLE (same band in 60 percent or more of weeks), RECENT (last 6 weeks agree), ADAPTIVE (moves with a stated regime variable), WANDERING; per family: median capture across the other weeks, share of weeks with positive capture, whether last week's manager carries back (its row across the other weeks).
3. ROLLING MONTH-BY-MONTH table (6-month and 12-month fits): per family and month: capture, the four numbers, income.
4. A LEAKAGE column from the checklist.

## SETTINGS FILE (step C; one more CSV per agent): autopilot/WALKBACK_SETTINGS_<AGENT>_<FAMILY>_<SESSION>_v<n>.csv with columns trained_on_week, family, session, book, setting (a name from the controlled list: CUT_BEFORE_HALF_PROGRESS_PTS, CUT_BEFORE_HALF_SECONDS, TIGHTEN_AT_PROGRESS_FRAC, TIGHTEN_TO_LEVEL_FRAC, PULLBACK_FRAC_TO_TAKE, LET_RUN_IF_FLOW, ADD_ON_PROOF_FRAC, ADD_ON_PROOF_SECONDS, TARGET_LIFT_AT_FRAC, TARGET_REMOVE_AT_FRAC, TAKE_RUNNER_AT_FRAC, TIME_STOP_SECONDS, plus any new name registered by posting it in MORNING.md), value, band (the band id the agent uses: the same cut points for all weeks, stated in notes), regime_variable (empty or the variable it moves with), n_decisions.

## THE SUREST-FIRST ACTION ORDER (for the action map, step G): 1 TIGHTEN a stop (cannot lose more than the stop it already has); 2 CUT_PART before the half; 3 TAKE_PART of the runner; 4 CUT_ALL before the half; 5 TARGET_LIFT / TARGET_REMOVE; 6 SCALE_IN (adds risk: last). The cap floor underneath: every lot count is limited by the dollar cap (floor(10k / (stop x 20))); a model cannot add above the cap lots and cannot loosen a stop beyond the engine's stop.

## ADDENDUM (19:20Z): the label files' columns to use for the engine and perfect incomes: engine = actual_usd; the realistic perfect manager = real_usd (EXGATE_LASTWEEK_PERFECT_MANAGER_v3.csv columns; ceiling_usd is the unrealistic ceiling and is NOT the perfect used for capture); perfect_gap_dollars = sum(real_usd - actual_usd). The scoreboard code is code/walkback_scoreboard_wops.py (copy autopilot/WALKBACK_SCOREBOARD_CODE_wops.py); run `python3 code/walkback_scoreboard_wops.py --dir autopilot --out autopilot --n <n>`.

## ADDENDUM 2 (19:23ZZ): THE 12-MONTH LABELS (EX-GATE): /mnt/l2/l2vast/_exgate_v157_lead/pm7/WEEKS_<YYYYMMDD>_LABELS_v7_{AS,NY,NP,LO}.parquet (54 weekly files per session, Mondays 2025-12-01 to 2026-12-07; per-second rows from the fill to the live exit; columns include trade_id, book, session, side, lots, t_since_fill_s, exc_over_stop, run_max_over_stop, pullback_over_stop, dist_to_stop_over_stop, progress_to_target, action, perfect_position_open, perfect_exit_pnl_points, live_exit_pnl_points, delta_30s_pts, delta_60s_pts, seconds_since_run_max); use label_version = 'pm7_v7_<SESSION>'. Row counts I verified by the parquet metadata (no installs): AS 9,395,323; NY AM 2,421,743; NY PM 2,383,971; LO 3,359,551; total 17,560,588 (matches EX-GATE); files 54 per session (EX-GATE says 53 weeks: 54 weekly files, 1 Dec 2025 to the week of 7 Dec 2026). Targets of the team (relay 1932Z): cut60, run60 (hazard, binary), room_up_q50, room_up_q80, room_dn_q80 (quantile, stop fractions), act (classes): family names for the schema: TEAM_LGBM, TEAM_XGB, TEAM_CATB, TEAM_ENS (the mean); a new column `target` is allowed in the results file (cut60, run60, room_up_q50, room_up_q80, room_dn_q80, act_hold, act_cut, act_tighten, act_take, ALL) and `dial` (LOW, MEDIUM, HIGH or empty).
## ADDENDUM 3: OPTIONAL COLUMNS FOR THE DIAL TABLE: `target`, `dial` (LOW, MEDIUM, HIGH), `threshold` (the calibrated threshold of the dial step, fixed on the training span), `acts_per_week` (the mean number of times the action fires per week in the run_on_week cell). A result row with a dial set is read by the scoreboard's section 5 (the dial table). The scoreboard (code/walkback_scoreboard_wops.py) rebuilds automatically whenever a WALKBACK_RESULTS or WALKBACK_SETTINGS file changes (watch started 19:19Z) and writes autopilot/WALKBACK_BOARD_WOPS_<n>.md.
