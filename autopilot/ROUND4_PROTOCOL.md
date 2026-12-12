# ROUND 4 PROTOCOL: BREAK THE POLICY (W-OPS, 12 Dec 2026; research only; runs the minute a policy exists)

Policy under test = P: for each book type, a table of STATES (every state defined only from data the live strategy holds at the decision second: NQ prints with aggressor side, ES and YM minute data, the four internals, its own orders and results) and the ACTION for each state. Attacker = the agent that did NOT build P. Baselines on every table: bare bracket, v156 manager, P.

INPUT DATA: EX-FIT per-trade path files (hist + current, about 35 months, 1-second rows to 600 s then 5 s), the tested v119 per-trade series at x4 (EX-GATE), the 550 live trades (public file, tape best / worst: LIVE550_TRADES_TAPE_BEST_WORST.csv). Windows: all history, last 12 months, last 6 months, 1 Nov - 11 Dec 2026 (never the window the states were fitted on alone).

## 0. POINT-IN-TIME AUDIT (fail = stop here)
For 200 random decisions per state, recompute the state using only prints up to the decision second; it must equal the policy's stored value. Any look-ahead (a minute bar closing after the decision, a best-so-far that includes the action second) fails the policy.

## 1. DATE-SHIFT TEST
Apply the SAME state definitions with the state values read at a shifted clock: (a) another day, same time of day: shifts of +-1, +-2, +-5, +-20 trading days (40 shifts); (b) the same day, shifted +-15 / 30 / 60 minutes. Recompute the P action on each trade from the shifted state, replay the trades, record income, drawdown, worst day, full-stop dollars. PASS: P's gain over bare is above the 95th percentile of the shifted gains and the sign agrees in both halves of the sample. Report the shifted distribution (mean, sd, max) and P's rank.

## 2. NEIGHBOURING-STATE TEST
For every threshold in P (every cut-off, window length, level, clip): perturb one at a time by -50 / -20 / +20 / +50 %. For categorical states move one rung. PASS: in at least 80% of neighbours the gain keeps its sign and at least half its size. List every threshold where the gain flips sign inside +-20% (these are 'lucky cells') and every state whose removal leaves P unchanged (dead rules).

## 3. MONTH-BY-MONTH DEPENDENCE
Gain by month. Then: drop the best month, drop the best two, drop each month in turn, first half against second half, each half-year. PASS: the gain without the best month is still at least 50% of the full gain and its sign does not change in any half-year. Report the share of the total gain that comes from the five best days.

## 4. THE DAYS IT MAKES WORSE
List every day where P < bare by more than 5k (at x4): date, session, the state that fired, the action, the dollars; the 20 worst such days and their total; the count of days improved against worsened; the net by session and by day type (trend / chop / the 20 worst days / 9, 10, 11 Dec). Day shape: days ending below half of their intraday peak before / after; worst day, worst week, 20 worst days total, largest single loss before / after.

## 5. RANDOMISATION TEST
Keep P's action rate per book, session and time-since-entry bucket, but fire it on random states (1,000 draws; random trades, same count and the same seconds since entry). PASS: P's gain above the 95th percentile of the random gains (report p). Also the action-type control: replace each action by its opposite (hold instead of exit, exit instead of hold) at the same states: the opposite must be worse.

## 6. ATTRIBUTION AND COST
Gain by state (remove one state at a time; add one at a time): marginal income, drawdown, full-stop dollars, give-back from the best. State that pays for itself on none of the four = cut. Income given up per dollar of drawdown saved (the earlier pieces cost 1.4-3 points of income per point of drawdown).

## 7. EXECUTION REALISM
Replay with 1 s and 5 s decision delay, 1 tick adverse slippage on every manager exit, the engine's fill rule, no re-entry advantage that the live book would not have (a manager exit frees the book: count the re-entries). PASS: gain survives a 5 s delay at least 60%.

## 8. WALK-FORWARD AND LIVE
(a) Month by month: states and thresholds formed on the trailing 12 months, applied to the next month (Josh's rule), against P formed on all data. (b) The 550 live trades one by one: list the 20 trades P changes most, for and against, with the state that fired. (c) 9, 10, 11 Dec hour by hour under P.

## OUTPUT
One table per test (pass / fail, the numbers) in MORNING.md plus autopilot/ROUND4_<policy>.csv; a one-line verdict per state: KEEP / CUT / CHECK; the single biggest way P can hurt (the day type and the dollars). A policy with any fail in 0, 1, 5 or 7 is returned to the builder; fails in 2 / 3 mean the state is cut or widened, not the policy.

## AMENDMENT (amendment 0020Z of the weekend order): THE HARM LIST AND THE OBJECTIVE COLUMNS (the most important part of Round 4)

REPORT COLUMNS, in this order, for P against bare and against v156 (income is LAST, as the price, never as the verdict): (1) largest single loss (USD, trade and date); (2) full-stop dollars (sum of the losses of Stop exits with a loss) and their count; (3) dollars given back from each trade's best (sum of best minus final, times lots, times 20, over all trades that ended below their best by a quarter of the target or more); (4) share of days ending below half of their own intraday peak; (5) worst day, worst week, the 20 worst days' total; (6) longest losing run in dollars (consecutive losing trades of the whole book, and consecutive losing days); (7) income and income per unit of the largest loss, last. Windows: each book's AFTER-SELECTION period first (autopilot/AFTER_SELECTION_DATE_PER_BOOK.csv), then last 12 months, then all.

THE HARM LIST (section 4 widened): every day and every trade where the design does something a professional would call wrong. A trade is on the list if P: (a) exits a trade that then reached its target without ever being below entry again (a winner cut short); (b) adds or holds into a loss (an add after the trade was already against the entry by a third of the stop, or a stop moved wider); (c) re-enters the same side within the time the previous trade was stopped (revenge entry) or opens a third same-side unit while two are open and losing; (d) keeps a position through the last tenth of the session when the book's usual resolution time is longer than the time left; (e) acts on a state whose reading is older than 60 s or comes from a bar not yet closed; (f) holds a loser the book's own history says is dead (under water longer than 3 x the book's usual resolution time, never above entry); (g) takes a profit the book would otherwise have run to the target on a trend day (the 20 worst days do not count: use the 20 best days). Per item: count, dollars, 10 worst examples with date, book, state at the decision second, action, what happened after (tape), and who would call it wrong (the trader rule, one line). The list is posted before any income figure.

THE TESTS (unchanged): point-in-time audit; date-shift test; neighbouring-state test; ONE-MONTH DEPENDENCE (drop the best month and the best two; the objective columns must keep their direction without it); the largest single loss before / after; the randomisation test at the same action rate and the opposite action; execution realism; walk-forward and the live 550.
