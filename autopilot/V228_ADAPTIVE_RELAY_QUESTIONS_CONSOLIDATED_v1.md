omitted: 12 of the 33 ON books without a per-signal ledger; benchmark B incomplete (no model components, no checklist); off-book voters kolnb07 / kolnh07 / kolnb04 missing

# CONSOLIDATED QUESTIONS FOR THE RELAY, version 1 (answers in prose; points and contracts only)

Ordered by how much work each one blocks. Each line: the question, why it is needed, who is blocked.

## Block 1: blocks the replay, the execution model and the exit-engine results

1. Which stop does production equal-risk sizing use for KO-NK2, KO-NPA04 and NP-BOND: the ledger sizing stop (30/40, 15/25, 65/65 as the ledger holds them) or the bracket stop of the v226 table (120, 25, 120)? Why: every size, risk and drawdown table depends on it; the databases now use the bracket. Blocked: portfolio, exit, income-first analysts.
2. Stop-move rule, four questions (relative-value analyst's note RV_TWO_TICK_RULE_NOTE_v1.txt, sha256 7592ed55...): (a) the exact condition: two ticks behind the last trade, the bid, the ask or the mark; is a stop AT two ticks allowed? (b) what does the platform do with a replacement that violates it: reject, clamp or cancel the order; the production floor rule as the research side has used it is: more than two ticks behind the last price, the resting stop moves, otherwise a market close; (c) does the old stop remain live while a replacement is in flight; (d) on a partial, is the resting stop reduced by a replacement or by an exchange-side quantity change? Why: the rule matters on well under one stop move in a hundred, but the replay and the execution model must use the production rule. Blocked: relative-value and exit analysts, the playback harness.
3. Live fill cost by size and session: the measured live slippage per contract at order size 1, 2, 3, 5, 8 contracts for market entries, partials, discretionary exits and stop fills, by session. Why: the research cost stack is built from the tape; the live table decides which cost version is right. Blocked: portfolio, relative-value, income-first analysts.
4. The London live-versus-rebuilt table: the live London trades against the research rebuild, trade by trade. Why: London rows of every table remain unverified until it is seen. Blocked: exit analyst and the auditor.
5. The checklist half-sale rate and the KO-NPA04 chop-halving rate: how often in live trading, and in which sessions. Why: the checklist and the chop-halving are components of the production manager that the exit rows reproduce only approximately. Blocked: exit analyst, portfolio analyst (production reconstruction row).
6. Live timings of the sidecar exchange: compute, communication, submission and the exchange acknowledgement of a replace (current placeholders: 0.25, 0.25, 0.5 and 0.25 seconds). Why: the whole replay chronology uses them. Blocked: relative-value analyst, playback harness.

## Block 2: blocks the model-committee and conflict rules

7. The model committees, the extreme-flow partial, the momentum fade, the structural trail and the context early-cut key: what each decides, at which times, with which fields, under which keys, and the precedence between a committee action and a manager action in the same second. Why: the adaptive model must not duplicate or contradict them; the conflict rules and the benchmark manager need them. Blocked: model builders, exit analyst, auditor.
8. The dormant books' entry rules (the dormant ten and the lab books): exact entry conditions, brackets and keys. Why: dormant-book rows are priced from approximations. Blocked: portfolio and book analysts.

## Block 3: blocks the feature deployability and the interface build (the ten interface questions)

9. Existing sidecar exchange: live field names, types, units and timings of the per-second scoring exchange; which interface fields already exist.
10. Thread model: how the strategy thread and the sidecar are decoupled today (queues, timeouts, heartbeat, current response deadline, treatment of a late or missing answer).
11. Identifiers: the identifier kept for a trade and for its position state; does a state hash or version counter exist.
12. Order functions: which functions the manager uses for a market partial, a stop move and a full exit, and the order of cancel and replace of the resting stop and target.
13. Simulation check: how the strategy detects a simulation environment at start and while running.
14. Committees in the same second: precedence today (see item 7).
15. Feeds: live level-2 depth levels (how many), update frequency; state of the breadth feed (TICK, TICKQ, ADD, TRIN), ES, RTY, YM, Treasury futures, event calendar: which are subscribed and synchronised with the traded contract. Why: 63 of the feature columns need depth or other feeds; the deployability table marks them "when the feed is connected". Blocked: NY PM, cross-market and model analysts.
16. Safeguards: the mandatory liquidation window, session safeguards, day and session stops and halt rules in the form the build uses them.
17. Rounding and limits: tick alignment of stops and targets, minimum stop distance to the market, the largest quantity change per second.
18. Logging: where logs are written, format, clock, and how an outcome record is matched to a request record.

Related files: V227_PORT_DECISION_INTERFACE_SPEC_v1_draft4.md (643f08d7...), V227_PORT_DECISION_INTERFACE_OPEN_QUESTIONS_v1.md (f3d58226...), V227_PORT_FEATURE_DEPLOYABILITY_CHECK_v1.csv.
