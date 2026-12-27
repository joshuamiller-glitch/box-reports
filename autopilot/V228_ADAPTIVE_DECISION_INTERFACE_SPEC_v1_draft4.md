omitted: 12 of the 33 ON books without a per-signal ledger (the engine is first built on the 21 reconstructed books); this specification is words and field lists only, no source code; points and contracts only, no monetary columns; research-only; no live change.

# D8 ADAPTIVE TRADE MANAGEMENT: VERSIONED DECISION INTERFACE, VERSION 1.0 (DRAFT 4)

Status: draft for the relay to shape the NT8 skeleton (modes OFF, SHADOW, SIM; default OFF). The relay answers with the live field names and timings of the existing sidecar exchange; where this draft and the live exchange differ, the live names win and this document is amended (version 1.1). Nothing here changes any live order.

## 0. Principles
1. The strategy thread is never blocked: the sidecar is asked and answers asynchronously; a missing, late or invalid answer means "no action".
2. The adaptive engine can only reduce risk or protect an existing gain (partial, full exit, stop tightened, stop to entry). It can never add contracts, loosen a stop, remove a mandatory protective order, hold a position past the session boundary, or average down. A target may be retained, or moved FARTHER only if the stop is not loosened and the original authorised risk is not increased (action TARGET_EXTEND, off by default, listed separately in section 5).
3. Every decision is reproducible: the request carries the point-in-time state; the response carries the model and feature-manifest versions; both are logged; a replay file can reproduce them (section 9).
4. Integer contracts only, whole ticks only, points only.

## 1. Modes
- OFF (default): no request is sent, nothing is computed on the strategy side beyond the state tracker; the existing v227 management is unchanged.
- SHADOW: requests are sent and responses are received and logged; the response has NO authority: no order, modification or cancellation is created from it, under any circumstances, including any fallback path. The log records what the existing management actually did in the same second so the two can be compared.
- SIM: the response can act, ONLY if the strategy is attached to a verified simulation environment (the strategy checks the connection type at start and every five minutes; if it is not a simulation environment the mode is forced to SHADOW and a warning is logged). SIM actions go through the same order functions as the existing management and obey every rule of section 6.
- Mode changes: the mode is read once at strategy start; at run time it can only be LOWERED (SIM to SHADOW to OFF), never raised. A lowering is logged with the time and the reason.

## 2. Exchange pattern and timing
- One request per open trade per second at a fixed point of the second (default: the second boundary plus 200 ms, so that the second just completed is the last known data), plus extra event-driven requests for: a partial fill of any order, a stop or target modification being confirmed, a new best or worst excursion exceeding a configured threshold, the trade passing 25, 50, 75 percent of the target, a one-minute bar completing, and a change of the sidecar's own health state.
- The request is built on the strategy side from data known at the observation timestamp only; it is handed to a queue and sent by a separate thread.
- Queue rule: at most one outstanding request per trade; if a response has not arrived when the next second is due, the next request is still sent but the earlier one is marked superseded (its response will be rejected as obsolete when it arrives).
- Response deadline (proposed; the relay confirms from the live exchange): a response is usable only if it arrives within 1.5 seconds of the request being sent AND before its own expiration timestamp; otherwise it is logged as late and discarded.
- Heartbeat: a heartbeat message every second in both directions carrying the interface version, the model version and a health flag; three missed heartbeats = disconnected (section 8).

## 3. REQUEST fields (strategy side to sidecar)
Units: points and contracts; timestamps are UTC epoch milliseconds plus the 18:00 ET trading-day label; prices are in points on the front contract.

A. Header
- interface version; message identifier; request sequence number; strategy build identifier; mode (SHADOW or SIM); sent timestamp; observation timestamp (the last second whose data are complete); feature-manifest version the strategy supports.

B. Trade state (one block per open trade)
- trade identifier (unique, stable for the life of the trade); book; session (Asia, London, NY AM, NY PM); side; entry timestamp; entry price; entry quantity; remaining position (contracts); original stop price and original target price (as set at the fill); current stop price and current target price (as working at the exchange, with their quantities); current executable liquidation price (the price a market order to flatten the remaining position would likely receive: best bid for a long, best ask for a short, plus the depth walk for the remaining quantity); current best bid, best ask and sizes; tick size.
- realised partial result (points x contracts) and the list of partials taken (time, quantity, price); current unrealised result; remaining risk (current stop distance x remaining contracts); maximum favourable excursion and maximum adverse excursion since the fill (points) with their timestamps; percentage of the target reached; percentage of the peak gain surrendered; time in trade; time since the peak; time since meaningful progress (definition id in the manifest); the previous management actions of the existing manager and of the adaptive engine (each: time, type, quantity, price, source); the existing manager state flags (floors armed, lock armed, scratch armed, checklist state, committee flags); the books' keys in force (list); time remaining to the session end and to the book's entry cut-off; whether the position is inside the mandatory liquidation window.

C. Portfolio state
- concurrent open positions (count and list of book, side, remaining contracts); same-direction exposure and opposing exposure (contracts and risk in points x contracts); current portfolio unrealised result; realised result of the trading day and of the session; drawdown from the day equity peak; remaining session risk budget and day-stop distances (as defined by the production controls); recent stop-outs (count and time in the last hour and in the session); correlated exposure across books (the strategy's own grouping); voter agreement (number of agreeing voters, independent agreement groups, books-agree state); gated-admission state; NY AM directional restriction state.

D. Market-state snapshot (point-in-time) OR references to the sidecar's own feed
- Either the strategy sends a compact snapshot of features computed at the observation second (the feature list is in the feature manifest, each with its definition identifier and timestamp of last update), or it sends only references (symbol, observation timestamp, manifest version) and the sidecar reads its own synchronised feed. The mode of the sidecar (snapshot or own feed) is fixed per model version and announced in the response header.
- Feature groups: trade path (speed and acceleration of favourable and adverse excursion, pullbacks, path efficiency); volatility and regime (realised and local volatility, expected remaining range, trend efficiency, range expansion); time of day; market profile from prints (developing and prior value area, point of control, nodes, distance to the next node, volume density between price and target and between price and stop, acceptance or rejection, initial balance, overnight and prior-session extremes, VWAP and deviations); order flow from prints and level-1 (aggressor-classified volume, cumulative delta at several horizons, delta divergence, trade intensity, spread); level-2 depth where the live feed provides it (depth imbalance, microprice, liquidity between price and target and behind the trade); cross-market (ES, YM, RTY, Treasury futures, TICK, ADD, TRIN: only when subscribed and synchronised). Each feature carries its manifest identifier, lookback, last-update time and a missing flag.

E. Available-action set (computed by the strategy, not by the sidecar)
- the actions that are legal now at this position size and state: for each action type the minimum and maximum quantity, the allowed stop range (lowest and highest stop price that does not loosen risk and satisfies the minimum distance to the market), the allowed target range, and a position-state hash that identifies the state the answer must still match when it is applied.

F. Latency stamps
- time the observation was complete, time the request was queued, time it was sent; the strategy's clock offset estimate.

## 4. RESPONSE fields (sidecar to strategy side)
- interface version; model version; feature-manifest version; model mode (snapshot or own feed); trade identifier; the message identifier of the request it answers (echo); the observation timestamp it used (echo); response sequence number; position-state hash echo.
- current position state as the model saw it (remaining contracts, current stop, current target).
- recommended action: one of HOLD, EXIT_ALL, PARTIAL (with quantity), STOP_TO_ENTRY, STOP_PROTECT_FRACTION (with the price), STOP_TIGHTEN (with the price), TARGET_RETAIN, TARGET_EXTEND (with the price; off by default).
- recommended quantity (whole contracts; zero for HOLD, stop and target actions); proposed stop price or proposed target price (tick-aligned).
- expected continuation value of the recommended action and of HOLD (points per remaining contract and total points x contracts, net of the modelled execution cost); expected downside (expected shortfall of the remaining path, points); probability of reaching the target before the stop; probability of finishing positive; probability of surrendering 50 percent of the current open gain; expected time to resolution.
- confidence or uncertainty: a calibrated score between 0 and 1 and an interval for the continuation value difference (recommended minus HOLD); an out-of-distribution flag.
- reason codes: one or more codes from a fixed table (for example: GIVEBACK_RISK, OBSTACLE_AHEAD, EXHAUSTION, DETERIORATION, EMPTY_AUCTION, CONFIRMED_TREND, VOLATILITY_CONTRACTION, PORTFOLIO_EXPOSURE, NO_EDGE_TO_ACT); the table is part of the model release.
- response computed timestamp; score expiration timestamp (no later than the next request time plus 1 second); compute time in milliseconds; model health flag.

## 5. Action semantics and authority limits (both modes)
- HOLD: no change. It is the default; any response that cannot be validated is treated as HOLD.
- EXIT_ALL: flatten the remaining position at market (a market discretionary exit; the resting stop and target are cancelled only after the strategy confirms the flat state or in the same order-protection sequence the existing manager uses).
- PARTIAL(q): market sale of q contracts, 1 <= q <= remaining - 1; the resting stop and target are reduced to the remainder (as the existing partial does).
- STOP_TO_ENTRY, STOP_PROTECT_FRACTION(price), STOP_TIGHTEN(price): the new stop must be at least as protective as the current stop, at least the minimum distance from the market, aligned to the tick, and on the correct side; the same rule as the existing floors: if the new stop would sit within two ticks behind the last price it is moved there, otherwise the position is closed at market, following the production floor semantics (not an arbitrary choice of the sidecar).
- TARGET_RETAIN: no change. TARGET_EXTEND(price): allowed only if enabled in the build, the stop is not loosened, the new target is farther than the current one, the remaining position is unchanged, and the session boundary is respected; off by default.
- Never: a quantity above the remaining position; any order that increases the position; any widening of the stop; cancelling a protective order without a replacement in force; any action while the position is in the mandatory liquidation window other than reducing it; any action when the strategy state is not "in position" for that trade identifier.

## 6. Rejection rules (every rejected response is logged with its code; none can block the strategy thread)
Checked in this order; the first failure rejects:
1. mode is OFF, or SHADOW (SHADOW responses are never applied: they are logged as SHADOW_NO_AUTHORITY);
2. malformed response (missing field, unknown action, wrong types, interface version mismatch);
3. stale: the response arrived after its deadline, or its observation timestamp is older than 3 seconds, or its expiration timestamp has passed;
4. obsolete trade state: the trade is closed, the trade identifier is unknown, or the position-state hash does not match the current one (a fill, partial, stop change or exit happened since the observation);
5. duplicate: the same (trade identifier, response sequence number) or the same action with the same parameters as an action already applied or pending in this second;
6. quantity above the current position, or a partial that would leave zero contracts;
7. unauthorised risk increase (any loosening of the stop, any increase of position, any target change not allowed by section 5);
8. a mandatory protective order would be removed or left without replacement;
9. a session safeguard would be violated (inside the mandatory liquidation window, after a day or session stop, in a halted state);
10. conflict with the existing management in the same second (section 7);
11. model health flag not OK, confidence below the configured minimum, or out-of-distribution flag set (configured; default: reject);
12. the strategy has more than one adaptive action pending for the trade.
- A rejected response is treated as HOLD for the adaptive engine; the existing management continues unchanged.

## 7. Conflicts with the existing model committees and management
Precedence (highest first): (1) mandatory protective orders and the session liquidation; (2) portfolio-level and day safeguards of the strategy (day stops, halts); (3) the existing manager's floors, keys, partials, time rules and checklist actions; (4) the existing model committees' decisions; (5) the adaptive engine (SIM only).
- If an existing mechanism acted in the same second, or has an action pending for the trade, the adaptive response is rejected with CONFLICT and logged; the adaptive engine does not override or undo an existing action.
- In SHADOW, every second logs the existing mechanisms' actual action next to the adaptive recommendation ("would-have" comparison).
- In SIM, the adaptive engine is allowed to act only on states where the existing management has no action in the same second; it never cancels a committee decision.
- The existing partial rule (floor of half the position) and the adaptive PARTIAL are both partials: a second partial within the same trade is allowed only if the remainder is at least 2 contracts and the adaptive partial does not exceed the quantity the section 5 limits allow.

## 8. Disconnection and failure handling
- Three missed heartbeats, a send failure or a late response rate above a configured limit: the sidecar link is marked DOWN; all pending adaptive actions are cancelled in the logic (not in the market: orders already working stay as they are); the strategy continues on the existing management; no new adaptive request is acted on until the link has been healthy for 30 consecutive seconds and the model version has been re-announced.
- Sidecar crash or restart: the strategy treats every response from before the restart as obsolete.
- The sidecar never receives authority to place or cancel an order directly; only the strategy applies a validated response.
- Time sync: the strategy compares its clock with the response timestamps; an offset above 500 ms raises a warning and rejects as stale.

## 9. Logging
One record per request and one per response, plus one per decision, joined by message identifier and trade identifier; fields: the full request (or a hash plus a pointer to the stored request), the full response, the validation result (accepted, rejected with code), the action actually taken (or none), the orders created (identifiers), the fills and their times, the result of the trade at close (realised points and contracts), the existing management actions in the same second, latencies (observation to sent, sent to received, received to applied), and the mode. At trade close an outcome record is written: realised result, the result the benchmark (existing management alone) would have given on the replayed path where available, and the maximum open gain surrendered. Logs are daily files in a per-day folder, one file per kind, append-only, with a checksum line at day end. The log must allow the owner to reconstruct every second of every trade.

## 10. Deterministic playback harness: replay file layout (draft 4, concrete)
One replay file per trading day and session, in two partitions joined on (decision_epoch, trade_id).
A. REQUEST partition, one row per open trade per second of its life, groups in this order: identification (replay_row_id, trade_id, book, decision_epoch, dsec, request_known_at_epoch, replay_clock_ms, seed); trade state; portfolio state (simultaneous positions, net and gross contracts, same-direction and opposing contracts, open and realised day result in points x contracts); the existing manager's actual action at that second or "none"; the model response (version, manifest version, action, quantity, proposed stop and target, expected continuation value, expected downside, confidence, reason codes, expiration); the available-action set; the position-state hash; HINDSIGHT labels (research side only, prefixed label_, never sent to the sidecar).
B. MARKET SLICE partition, one row per print and per level-2 snapshot with the columns: epoch_ms, kind (print / quote / depth / cross-market / breadth), price, size, aggressor side, depth levels, source feed, known_at_ms (the time the value became known; a value with known_at_ms later than the request's decision time is a leak and fails the self-test), last_update_age_ms for cross-market and breadth values. Research-only MBO events stay in a separate partition.
Available-action semantics (from the exit analyst's counterfactual engine, twelve actions): A continue (bare bracket); B exit all; C sell one third; D sell one half; E stop to entry; F protect 25 / 50 / 75 percent of the open gain; G volatility tighten (2 x the 60-second volatility from the last print); H structure tighten (lowest low of the last 300 seconds); I extend the target to 1.25 T; J cut the target to 0.75 T. Integer rules: C = floor(L/3 + 0.5), D = floor(L/2), minimum 1 and at most L-1, only for L >= 2. A stop action is available only when the new stop is tighter than the original, not already marketable, and in gain where required. The set at each second is listed in the A partition.
Execution model (relative-value analyst, four files: specification 72e9ed479ddc2e925d72a79bbc48d64e4079a8907905eef37fbc4805d184f744; functions ee6b41d0e5adc4dbd7aa103c724656c14e05932ad799ca10279fb19926dbd807; verification checklist e71d83e6a26b2a72ba2f0833003d924814e4eb6a9aeb6f1136f2cb9579e55067; parameters 1257b29f4d44624f8ffe1f222af8c94b43536d31d88048d2500089fef67bbba0): a decision using second t is stamped at the end of second t; the order arrives after the total delay (default 1.0 s: 0.25 compute, 0.25 communication, 0.5 submission; a stop replacement adds 0.25 s); market actions fill at the first print at or after arrival plus the session extra per contract at the order's size and the fee of 0.25 per lot-trade; resting stops fill at the level minus the session shortfall at size; targets fill in full only on a print one tick through; the old stop and target stay live until a replacement is effective; cancellation races are resolved on the tape; partials round down (minimum 1, never the whole position). Stress set S0 to S10 as in that specification.
Playback procedure: feed each request to the research model and to the sidecar under test; compare the response fields second by second within stated tolerances; pass the sequence through the strategy-side validation (section 6) and compare accepted and rejected actions; then compare simulated outcomes under the execution model with the research outcome on the same path.
Required self-tests: identical output on two runs; no value known after the observation; research and sidecar decisions agree on 100 percent of seconds of the golden day; a corrupted or late message is rejected and the trade continues on the existing management.
Golden-day example (built, one NY AM day, 2026-09-25): replay file V227_PORT_GOLDEN_DAY_20260925_NYAM_REPLAY_v1.csv.gz, trade manifest V227_PORT_GOLDEN_DAY_20260925_NYAM_TRADE_MANIFEST_v1.csv, readme V227_PORT_GOLDEN_DAY_README_v1.md. It covers 7 books and 28 trades (the 21 reconstructed books had 7 trading in that session), partition A only, with a reference HOLD policy as the model; the market slice partition is not yet built.

## 11. Feature manifest (version 2)
The manifest is V227_ADAPT_FEATURE_MANIFEST_20261227_v2 (sha256 5d0ef21bf583345d6f49c63a24906fcf7f58a6faf3c87534a70ec23595d88e7b), which replaces version 1 (90dbba2f..., superseded) and adds a store_name column. Each row carries: identifier and group, name, definition, sign and timestamp convention, lookback, missing-data behaviour, latency, availability label, source feed, level-2 equivalent, audit status. Column trees that populate it: the NY PM analyst's feature-column tree (dictionary ef495bd0d51bb06ca732f7739828282e9a8cc3b99c8adba771debe56f4121395, partition manifest a6405752a287384971e4274a075050c26a3337a2e914612d36a37a3dc9053854, ablation lists 237ac79c7dfc0371ea13aaeb3db3a02cf2391ba4403a4c92b9d2d0763cbf53b9), the cross-market analyst's tree (group F of the ablation lists) and the exit analyst's decision database (version 2, keys book, entry_epoch, dsec, decision_epoch). Classification counts of version 1 (183 deployable now, 130 after new sidecar code, 53 when feeds are connected, remainder research-only) are to be re-read from version 2 by the relay before use.

## 12. Versioning
Interface version string major.minor: a minor change adds optional fields only; a major change changes meaning or removes fields. The model version, the feature-manifest version and the interface version are in every request, response and log record. The strategy supports a list of interface versions and answers HOLD to an unsupported one. A model release is accepted by the strategy only if its manifest version is on the strategy's supported list.

## 13. Open questions for the relay (answers in prose)
1. The live field names, types and timings of the existing sidecar exchange (per-second scoring, committees): which of the fields above already exist, under which names.
2. How the strategy thread and the sidecar exchange are decoupled today (queues, timeouts, heartbeat); the existing response deadline.
3. The strategy's current identifiers for trades and for the position-state; whether a state hash exists or has to be built.
4. Which order functions the existing manager uses for a partial, a stop move and a full exit, so that adaptive actions in SIM use the same ones.
5. How the strategy detects a simulation environment at start.
6. What the existing committees decide, at which times, and with which fields, so the conflict rules can be tested.
7. Which data feeds the platform subscribes to (level-2 depth levels, ES, YM, RTY, Treasury futures, TICK, ADD, TRIN) and their update frequency.
8. The mandatory liquidation window and the session safeguards in the form the build uses them.
9. OPEN, stop-move rule. The relative-value analyst's execution model reads the two-tick rule as: a new stop must be at least two ticks from the last print on the protective side, otherwise clamp to two ticks beyond the last print and flag the row (reject-and-keep-old as a stress variant). The production floor rule as the research side has used it: if the new floor is more than two ticks behind the last price the resting stop moves, otherwise a market close. These differ; the relay must state the exact production rule, and the replay uses the production rule once confirmed.
10. OPEN, time stamps: the confirmed live timings of compute, communication, submission and replace acknowledgement (placeholders in the execution model until then).
