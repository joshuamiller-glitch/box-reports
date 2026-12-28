omitted: 12 of the 33 ON books without a per-signal ledger; benchmark B incomplete (no model components, no checklist); off-book voters kolnb07 / kolnh07 / kolnb04 missing

# SHADOW LOG SCHEMA, version 2 (research only; SHADOW; no live activation; points and contracts only; definitions of the day rules and of the spread lead are the exit analyst's, from the D8BENCH_v2 engine; no source code)
Replaces the proposal of section 6 of the sidecar status page (version 1). All rows are text lines of key=value, one row per line, written by the strategy side in shadow mode and joined to the answer lines of draft 10 on trade id (tid) and observation second (obs). Clock: platform seconds since year 1 UTC, as in draft 10 (Unix second plus 62,135,596,800); the 2-second clock of the day rules is the EVEN platform seconds, the minute clock is the platform second divisible by 60. Every row carries: row type, time (platform second), mode (SHADOW or SIM), rule version, research benchmark id (D8BENCH_v2).
Common definitions: R of a book = its base contracts x its bracket stop in points (contract-points); in-layer books only (Asia, NY AM, NY PM books that are inside their session layers; the bare books are out); London layers are off.

## 1. Rows already fixed by draft 10 section L
ANSWER (one per answer) and OUTCOME (one per exit of any trade that was asked about: exit kind, best, worst, counts asked, answered, refused, acted), matched on book plus entry time. Unchanged.

## 2. DAYRULE row (one per rule evaluation of interest)
Fields: row=DAYRULE time mode rulever bench book session rule (1 to 7) quantity_compared reading (closed or marked) threshold_in_force value_compared result (true or false) action (none, halt_session, halt_week, close_and_halt, halt_entries_only, standdown_book, side_block) contracts_open fill_second_of_the_close (platform second at which the closing order filled; NA if none).
Rules (the exit analyst's definitions):
1. Book lock give-back: reads the book's DAY (closed plus open) and its day peak (running maximum of the marked day); MARKED, last print, 2-second clock; fires when the peak is at or above arm x R and the day is at or below keep x peak; NY AM arm 2.0 R keep 0.33; NY PM arm 3.0 R keep 0.67; Asia none; action: halt for the session and close the open trade at market.
2. Day loss stop: reads the marked day; MARKED, 2-second clock; Asia at or below -2.5 R, NY PM at or below -3.0 R; action: close and halt for the session.
3. Weekly floor: reads the marked week (closed plus open) of the book; MARKED, 2-second clock; at or below -12 R (NY AM, NY PM); action: halt for the week and close.
4. Day cap pair: reads the CLOSED day result of the book only; once per new minute; loss and gain caps NY AM 720 / 2,400 and NY PM 420 / 1,400 contract-points x base contracts / fit contracts (only books with fit contracts); action: halt for the session and close the open trade.
5. Fixed stack stop (session): reads the CLOSED sum over the in-layer books of the session; Asia loss 680, NY AM loss 1,440 x session contracts / 22, NY PM gain 560 x session contracts / 10; action: halt all in-layer books and close all open in-layer trades.
6. NY PM per-contract stack stop: reads the MARKED session sum of the day (closed plus open) against 300 x the contracts of the smallest not-yet-halted in-layer book; minute clock; the loss side halts NEW entries only (open trades keep running).
7. NY AM straight-to-stop guard: evaluated only when a trade closes by its stop; reads that trade's realised loss per contract (at or above 75 percent of the bracket stop) and its best excursion (below one sixth of the target); action: stand-down of the book for the session and a 30-minute side block in NY AM.
Logging policy: rules 1 to 3 log a row only when the state changes (armed, fired, halted) plus one row at each exit of a trade of that book; rules 4 to 7 log at each evaluation that changes a result or fires.

## 3. STATE row (one per book at each state change and at each exit)
Fields: row=STATE time mode rulever bench book session R_of_the_book day_closed day_marked day_peak week_marked session_closed_sum session_marked_sum open_contracts_book open_contracts_session halted_flags (session, week, entries_only) budget_room. The day peak, the week result and the R of the book are included because rules 1 to 3 read them.

## 4. SPREAD row (selective wide-spread lead T3S: a lead only, NOT recommended to build)
Rule in words: at the arrival second of an entry read the pre-trade spread (ask minus bid of the first print at or after arrival, in ticks); the threshold is the 90th percentile of all earlier days' arrival-second spreads (expanding; nothing is delayed in the first 60 trading days); if the spread is at or above the threshold wait ONE second and send the market order at the later touch, otherwise send immediately. In the replay it selected 23 percent of orders (the spread distribution widened over time) at a mean spread of 1.4 points.
Fields: row=SPREAD time mode rulever bench book bid ask spread_ticks threshold_in_force threshold_fixed_date decision_taken (send_now) decision_rule_would_take (wait_one_second or send_now) reason_code; then, one second later: bid_after ask_after touch_the_delayed_order_would_have_paid actual_fill_price; plus the OUTCOME row per trade (exit kind, best, worst) so paired order-level analysis is possible. At the order also log the book source (level-1 or 10-level) and its staleness in milliseconds (the relay's open question).

## 5. Version fields
rulever (rule version, integer, starts at 1) and bench (research benchmark id: D8BENCH_v2) are carried in every row so that logs of different rule versions are never mixed.

## 6. Not specified here
Field widths, file rotation and the transport; the relay owns them. Rules not in the list (committees, keys, the production manager's own floors) are logged by the existing strategy logs and are not part of this schema.
