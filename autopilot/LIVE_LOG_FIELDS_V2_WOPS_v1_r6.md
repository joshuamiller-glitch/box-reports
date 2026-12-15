# LIVE_LOG_FIELDS_V2_WOPS_v1_r6 (adds section 10: the exact columns of live_orders, live_trades and the join keys, for EX-GATE's DAILY_FORWARD_CHECK; section 2e: the relay ask list R1 to R4 for the book / cross / trader members; relay 2235Z statuses added; EX-LON Asia / London additions merged as 2d; EX-NYPM desk-state, range and print additions merged as 2b, 2c; W-OPS, 14 Dec 2026; research only; relay order 2220Z item 5): what the strategy should log per second while a trade is open, so a later retrain uses data identical to what the model saw live. Base: DAILY_PAGE_REPLAY_FORMAT_WOPS_v1.md (prints_YYYYMMDD.csv). One page. Owners EX-LON (Asia, London) and EX-NYPM (NY) add their own field lists; my open questions are at the end.

## STATUS OF EACH LOG ITEM (relay answers 2235Z: statements of what the relay WILL code in the next strategy build; not yet proven on the live machine)
| item | status |
|---|---|
| 1-s NQ, ES, RTY blocks through EVERY session window (not only from an hour before an entry) | RELAY WILL LOG |
| 1-minute bars of the other instruments and NQ, all day | RELAY WILL LOG |
| ES and RTY prints with aggressor in session windows (aggressor = print price against the best bid / ask held at receive time; a print between them is flagged UNKNOWN: field `aggr` = 0) | RELAY WILL LOG |
| two sweep fields per second (nq_bid_min_s, nq_ask_max_s) | RELAY WILL LOG |
| session running sums (signed NQ volume, volume, session high / low since the open, previous-day high / low / last) | RELAY WILL LOG |
| ZB and NQ 1-minute history | 35 days loaded at start (RELAY WILL LOAD); older history not in the live process |
| ES and RTY quotes | live, no 30 Oct limit (the training quotes end 2026-10-30; the retrain must use the logged live quotes after that) |
| book levels | stamped at RECEIVE time (nq_book_age_ms logged); the COUNT of levels received per side is logged (`nq_nbid_levels`, `nq_nask_levels`, added to section 2) so the real depth is visible |
| forward-filled last prints with an age field | RELAY WILL LOG (field `<inst>_last_age_ms`) |
| unknown-aggressor flag | RELAY WILL LOG |
| desk state at the second for Asia and London | PENDING (the relay checks the code; next note); NY desk state per section 2b |
| logging before the fill, disk volume and rotation | the relay decides; the page's size estimate is W-OPS's (not measured) |
| dropped input: "size standing between price and stop / target" | DROPPED (10 levels cover about 2.25 points; the stop and target are 25 to 120 points away); the COVERAGE input replaces it: log `nq_book_cover_bid_pts`, `nq_book_cover_ask_pts` (price distance from the best to the 10th level on each side) per second |
STILL OWED BY THE RELAY (2235Z): half-sale time per live trade, panel R / target per live book, the live half-sale level, the ER sizer's bar and period, and the Asia / London desk-state answer.

## 0. Rules for every field
- ONE log per UTC day per session of trades: files `live_sec_YYYYMMDD.csv.gz` (one row per second while at least one trade is open; the row carries the trade state of EVERY open trade in a compact form, or one file per trade if the relay prefers: see section 7), `live_prints_YYYYMMDD.csv.gz` (every NQ and ES print since the last logged second), `live_orders_YYYYMMDD.csv` (every order the strategy sent, with sidecar answers and fallback seconds).
- Times: UTC. Integer nanoseconds since the epoch (int64) for event and receive times; the row's second `t_utc_s` (integer) is the second the row stands for; `t_fill` = whole seconds since the fill print (the same grid as the 35 inputs).
- Prices: decimal with the instrument's tick precision (NQ 2 decimals, 0.25 tick; ES 2; YM 0; RTY 1; 6J 7; ZN 3 (1/64 steps: write the decimal); ZB 3; CL 2). Sizes: integers (contracts). Computed values (inputs, outputs): float64 with 17 significant digits; if the sync's digit gate objects, the writer shortens ONE token per file and lists it in the file header comment (as EX-NYPM does).
- Null rule: an unavailable value is an EMPTY cell, never 0 and never NaN text, EXCEPT where the model's own missing rule is 0.0 (then the input column holds 0.0 AND a `miss_<name>` flag column holds 1). A book level that does not exist (thin book) is empty; its size is empty.
- Staleness: every instrument block carries `age_ms` = receive time of the row minus the instrument's last update time; the model reads the held value with that age, so a retrain can reproduce the hold rule.
- Instrument identity: every instrument block carries `iid` (the exchange instrument id) and `sym` (the contract symbol). A roll changes iid; section 5.

## 1. Row identity and trade state (per second, per open trade)
| field | type / precision | meaning | null rule |
|---|---|---|---|
| t_utc_s | int | second of the row (UTC epoch seconds) | never null |
| recv_ns | int64 | the strategy's receive time of the last update used in this row | never null |
| trade_id | text | the strategy's trade id (= entry_utc + book) | never null |
| book, side, session | text, +1/-1, text | as the public log | never null |
| t_fill | int | seconds since the fill print (0 at the fill) | never null |
| lots_initial, lots_open | int | lots at the fill, lots held now | never null |
| entry_px, fill_px | price | entry price, fill print price | never null |
| stop_px, stop_level_R | price, float | working stop price now; level in R from the entry (-1 original, 0 entry, -0.25, -0.5) | never null |
| target_px, R_pts, target_pts | price, float | the Target, stop distance, target distance | never null |
| open_R, best_R, worst_R | float | open result, best, worst so far in R (hi/lo grid) | never null |
| actions_taken | text | list of `<action>@<t_fill>` in order (committee and fixed rules; origin letter C or F) | empty when none |
| n_<action>, t_since_<action> | int | counters and seconds since each action type | t_since = 99999 while never (the model's convention) |
| fixed_rules_on | text | the fixed rules still active this second (stop, risk cap, time limit, half sale ...) | never null |
| bare_state | 0/1 | 1 while no action has changed the position (a retrain trains on bare-state rows) | never null |

## 2. NQ market data (per second; the last values at or before the second)
| field | type | meaning |
|---|---|---|
| nq_last, nq_last_size, nq_last_ts_ns | price, int, int64 | last print |
| nq_bid, nq_ask, nq_bid_sz, nq_ask_sz | price, int | best bid / ask (top of book) |
| nq_b1p..nq_b10p, nq_b1s..nq_b10s | price, int | 10 bid levels, price and size, best first |
| nq_a1p..nq_a10p, nq_a1s..nq_a10s | price, int | 10 ask levels |
| nq_nbid_levels, nq_nask_levels | int | the number of levels received per side (the feed may carry fewer than 10) |
| nq_book_cover_bid_pts, nq_book_cover_ask_pts | float | price distance from the best bid / ask to the last level received (the coverage of the book in points) |
| nq_bid_min_s, nq_ask_max_s | price | lowest best bid and highest best ask among book updates inside the second (sweeps) |
| nq_book_ts_ns | int64 | time of the last book update used |
| nq_book_age_ms | int | receive time minus nq_book_ts_ns |
| nq_nprints_s, nq_vol_s, nq_buy_vol_s, nq_sell_vol_s | int | prints, volume, aggressor-buy and aggressor-sell volume in the second (the sums the 35 inputs use) |
| nq_hi_s, nq_lo_s | price | high and low print of the second |
Levels deeper than the book provides are empty. The 10 levels are those of the feed the strategy receives, at the receive time (NOT the exchange time); the retrain uses them with age_ms, never re-aligns them to exchange time.

## 2b. DESK-STATE AND RANGE INPUTS FROZEN AT THE FILL (EX-NYPM; per trade, written once at the fill row and repeated in the trade-state file)
Desk state (6 values): `DS_n_before` (NY-book trades taken earlier the same ET day before this fill), `DS_stops_before` (how many of them ended at the original stop), `DS_min_since_stop` (minutes since the last such stop; 999 if none), `DS_pnl_before` (their summed result in R of this book), `DS_open_same`, `DS_open_opp` (trades open at the fill on the same / opposite side). Behind them a DAILY DESK LEDGER file `desk_ledger_YYYYMMDD.csv`: per trade entry time, book, side, lots, exit time, result in R, `ended_at_original_stop` (0/1).
Range inputs (7 values): the day's high, low and VWAP from the session open (NY: print store day from 09:30 ET; others: from the 18:00 ET Globex open), the opening-range high and low (first 30 minutes of RTH), and the PRIOR trading day's RTH high, low and close (09:30 to 16:00 ET) in today's contract basis; `roll_day` flag = 1 if the traded contract differs from yesterday's printing contract, in which case the three prior-day values are 0 (as in training). Derived inputs `RG_pos`, `RG_range_R`, `RG_vwap_R`, `RG_or_R` are computed from the first group; the prior-day inputs from the second. Definitions: code/feat4.py (EX-NYPM). All logged as the values the strategy used.
Prints required: NQ every print with price, size, aggressor side (+1 / -1 / 0); ES every print with aggressor side (ES aggressor imbalance). RTY, YM, 6J, ZN, ZB, CL: best bid and ask per second with the receive time is enough (mids and age); their prints are not needed (section 3 is therefore NQ and ES prints only; sections 4 blocks stay as listed).
## 2c. WRITER RULE FOR MIRRORED FILES (EX-NYPM; applies to any csv or json that goes through the sync gate)
Live logs stay private (not mirrored). For a mirrored file: after writing, scan for any numeric token that contains an account-id or sim-name string; round that single token to 8 significant digits (%.8g) and repeat until none is left; record the number of shortened tokens per file in the manifest key `digit_notes`; every other token keeps full precision; the matching string is never printed in a report.

## 2d. ASIA / LONDON ADDITIONS (EX-LON; text of LIVE_LOG_NEEDS_EXLON_v1.md condensed; W-OPS answers marked [A])
1. WINDOWS BEFORE THE FILL: log, during the Asia and London session windows (or at least from 4 h before a possible fill), continuously: the 1-s block of NQ, ES and RTY (from 1 h before a possible entry) and the 1-minute bar close and volume of ALL SEVEN instruments plus NQ all day (1,440 rows), so sigma windows (3,600 s of 1-s returns; 240 completed 1-min bars) and flow windows (300 s) can be rebuilt. New file `live_pre_YYYYMMDD.csv.gz` (same fields as sections 2 and 4, one row per second, no trade-state fields) and `live_min_YYYYMMDD.csv.gz` (bar_start_s, inst, iid, close, volume). [A: a logging rule outside trade-open seconds; disk size about 1.2 KB per second x 3,600 s = 4 MB per entry hour raw; the relay decides.]
2. ES and RTY prints WITH aggressor are REQUIRED in the session windows (section 3 lists NQ and ES; add RTY); YM, 6J, ZN, ZB, CL need top of book and 1-min bars only.
3. SWEEP FIELDS: per second `nq_bid_min_s` (lowest best bid among book updates inside the second) and `nq_ask_max_s` (highest best ask). Not derivable from prints.
4. SESSION RUNNING SUMS (per second): `nq_signed_vol_cum` and `nq_vol_cum` since the session open (Asia 18:00 ET, London 02:00 ET; unknown-aggressor volume counted in volume but not in the signed sum); `nq_sess_hi`, `nq_sess_lo` since the open; previous trading day's high, low and last (settlement-time print), the same ones training uses.
5. DESK STATE: open trades by book and the day's realised result in R by book at the second, if the strategy holds them; the page's section 2b ledger covers NY; [A: whether the strategy holds the Asia / London desk state is for the relay to say; if not, the regime member uses time of day and session range only].
6. CLOCKS: `fill_print_ts_ns` and `entry_utc_s` (the entry second E) logged separately; the per-second grid is anchored on the fill print, the clocks on E.
7. 1-MIN BAR CONVENTION: the minute inputs read the last COMPLETED bar at bar start floor((D - 61)/60) x 60; log the bar start second with the close, for all seven instruments including NQ (field `<inst>_min_bar_start_s` next to `<inst>_min_close_60`).
8. THINGS THE STRATEGY MAY NOT HAVE AT THE SECOND (relay to answer): (a) a last-print price per second forward-filled when a second has no print; (b) the aggressor flag when unknown (same rule live: counted in volume, not in the signed sum); (c) ZB and NQ 1-min bars exist in the Asia training only from 2026-11-12, so live ZB inputs are NaN until the member is retrained with them; (d) ES and RTY quotes in training end 2026-10-30: later values come from trade bars, and the `since_update` input carries it; (e) the live book is at RECEIVE time while training used exchange-time snapshots at the end of each second: `nq_book_age_ms` is logged and EX-LON compares the live log with the retrain on the first logged week.
9. PRECISION: prices exactly as received, sizes integers, times ns; computed input fields at 17 significant digits (section 0; mirrored files use the section 2c rule).

## 2e. ADDITIONS FOR THE BOOK / CROSS-MARKET / TRADER MEMBERS (order 0240Z; THE RELAY'S ASK LIST; each needs a YES / NO from the relay)
| # | field (per second) | type | why | status |
|---|---|---|---|---|
| R1 | es_hi_s, es_lo_s | price | the highest and lowest ES mid / last inside the second (as nq_hi_s / nq_lo_s): the 'nobody is following' member needs ES's own running best | ASKED |
| R2 | rty_hi_s, rty_lo_s | price | the same for RTY | ASKED |
| R3 | nq_need_touch_min_s | int | the MINIMUM size of the NEED-side touch (best bid for a long, best ask for a short) among the book updates inside the second: 'absorbed at the high' needs refill at the touch; if the relay cannot log a within-second minimum, say so | ASKED |
| R4 | nq_touch_traded_s | int | contracts traded AT the best price of the trade inside the second (print volume at nq_hi_s for a long, nq_lo_s for a short) | ASKED |
| R5 | the true per-level prices stay logged | price | for a later retrain; live inputs of the book member use the TRAINING arithmetic (sizes only for the approximated inputs) | ALREADY IN r4 |
Recipes using them: TRADER_MEMBERS_LIVE_LOG_FIELDS_WOPS_v1.md, BOOK_CROSS_MEMBER_MANIFEST_AND_PARITY_WOPS_v1.md.

## 3. Prints since the last logged second (`live_prints_YYYYMMDD.csv.gz`)
`ts_ns` (event time, ns), `recv_ns`, `iid`, `px`, `sz`, `aggr` (+1 aggressor buy, -1 aggressor sell, 0 unknown), `seq` (the feed's sequence number if available; blank otherwise). Time to the millisecond is the minimum; ns if the feed gives it. NQ prints always; ES / YM / RTY prints optional (large). One row per print, no aggregation, all prints since the previous logged second, so the 35 inputs and the order-flow inputs can be recomputed from this file alone.

## 4. Other instruments (per second, one block each)
For `inst` in ES, YM, RTY, 6J, ZN, ZB, CL: `<inst>_last`, `<inst>_last_sz`, `<inst>_bid`, `<inst>_ask`, `<inst>_bid_sz`, `<inst>_ask_sz`, `<inst>_recv_ns` (receive time of the last update used), `<inst>_age_ms`, `<inst>_iid`, `<inst>_sym`. Also `<inst>_min_close_60` (the last completed 60-second bar close the strategy's minute-bar inputs use, with its bar start second) so the F-inputs reproduce exactly. Null rule: empty if the instrument has not updated since the strategy started the day or the feed is down (the age field says how stale).
Cross-market inputs of order 2220Z (returns over own-range 5 / 30 / 120 / 600 s, NQ minus implied move, agreement, who moved first) are COMPUTED from these fields; the strategy logs the INPUTS it computed (section 6) as well as the raw fields so a retrain can check them.

## 5. Daily rollover handling
- Every instrument block carries `iid` and `sym`; the strategy logs a roll event row in `live_orders_YYYYMMDD.csv` (`event=roll, inst, iid_old, iid_new, sym_new, recv_ns`) at the second it switches contracts.
- Returns and ranges are computed WITHIN one iid only; the first row after a roll has the rolling windows reset to what the new contract has (the model's own convention, stated by EX-LON / EX-NYPM in the recipes) and carries `roll_flag_<inst> = 1` for as long as a window spans the roll.
- Open trades across a roll: the strategy logs both iids if it holds the old contract; the retrain filters by the trade's iid (the training tape is filtered by instrument id; the live tape must be too).
- Quarterly rolls (NQ, ES, YM, RTY, 6J, ZN, ZB) and monthly CL: no special field beyond the above.

## 6. Committee and decision fields (per second, per open trade)
| field | type | meaning |
|---|---|---|
| model_pack, model_sha | text | the pack name and the first 12 hex of its tar.gz sha256 in use (so a retrain knows which model produced the row) |
| in_<feature> | float64 | EVERY manifest feature value the strategy fed the sidecar this second (the 36 / 42 inputs and the state inputs); this is the exact model input |
| out_<member>_<output> | float64 | the ten outputs per member (p_stop, p_target, p_back, p_new_best_300, m_rest, v_rest, p_sn_as_is, p_sn_tighten_1, p_sn_tighten_2, p_sn_entry), calibrated values |
| keep_<member>, stopchoice_<member> | float, text | each member's keep and stop choice |
| committee_keep, committee_stop, urgent | float, text, 0/1 | the committee values this second |
| run_sell, run_close, run_close_urgent, run_stop | int | the run lengths |
| fired | text | the order the committee fired this second ('' if none) |
| order_sent_ns, order_ack_ns | int64 | strategy send time and exchange acknowledgement (empty if none) |
| sidecar_ms | int | sidecar round-trip for this second's score (empty if the sidecar did not answer) |
| fallback | 0/1 and text | 1 if the fallback rule acted this second; reason (timeout N s, error) |
| lambda, q, S_keep, S_stop, K | float / int | the live dial values in force (so a change of dial is visible) |
`in_<feature>` and `out_...` make the live log a true replay of the model: a retrain can re-score the logged inputs with the old pack and must get the logged outputs (W-OPS parity check of the log, as for the parity folders).

## 7. Size estimate per day (bytes per second x seconds open; ESTIMATES, not measured)
Raw CSV row sizes: trade state about 250 B; NQ block (10 levels x 4 numbers x ~7 chars + 20 fields) about 420 B; seven instrument blocks (10 fields x ~9 chars each) about 630 B; committee fields (in_ about 40 x 20 chars + out 4 members x 10 x 20 chars + 30 others) about 1,700 B. Total about 3.0 KB per second per open trade as a row (if the market blocks are repeated per trade); about 1.8 KB per second if the market blocks are written ONCE per second in a shared file and the trade-state / committee fields per trade in a second file (RECOMMENDED: `live_sec_market_YYYYMMDD.csv.gz` once per second, `live_sec_trade_YYYYMMDD.csv.gz` per trade). Prints: NQ about 2 to 10 per second at about 45 B each: 100 to 450 B per second.
Seconds open per day: unknown to W-OPS (depends on the strategy's trade list: the sum of exit seconds; the Asia bare trades average about 2,200 s, NY PM about 3,500 s per trade on the training tape). Per 10,000 seconds with at least one trade open: about 18 MB market + 27 MB per-trade state + 3 MB prints raw CSV, about 8 to 12 MB gzipped (CSV of repeated levels compresses 4 to 6 x). A full 23-hour day with a trade open all the time (83,000 s): about 150 MB raw, 30 to 40 MB gz per day; 20 trading days a month: under 1 GB gz per month. The box disk /mnt/l2 is 100% full: the log needs its own volume or a rotation rule (the relay's decision; W-OPS flags it).

## 8. How a retrain joins the log to labels
- Key: (trade_id, t_fill). EX-GATE's label files are keyed by (entry_ns, book, s) with s = seconds from the fill: `trade_id` = entry_utc + book maps to entry_ns; `t_fill` = s.
- Labels are on the BARE trade (fixed rules off, no action): a live trade managed by the committee leaves the bare state at the first action. A retrain therefore (a) trains on rows with bare_state = 1 and the labels computed from the logged prints and book for the REST of the trade up to the first action; (b) rows after the first action are used only for pack 2 (state-conditioned labels) once EX-GATE's counterfactual labels exist.
- Inputs: the retrain takes `in_<feature>` as logged (the strategy's real inputs) and compares them with the inputs rebuilt from the logged prints / book / minute-bar fields by the recipes: a mismatch is a live-log defect and is reported before any training.
- Prints (section 3) rebuild every print-based input; the book fields (section 2) are the only source for any book input (V3), at the logged receive time.
- Roll days and holes: rows with roll_flag or a feed hole are labelled `miss_*` and dropped by the same rule as in training.
- Evidence rows stay causal: first lines 2026, last 8 weeks, worst day; the log is NOT a backtest data set by itself (no income line comes from it).

## 9. Open questions
1. EX-NYPM: answered (2b, 2c). EX-LON: answered (2d).
2. Relay: one file per trade or the shared market file plus per-trade state file (recommended); disk volume and rotation.
3. Relay: whether the strategy has the book levels beyond 5 at all times (the live feed's depth); the page assumes 10.
4. EX-GATE: label table key and the bare-state retrain rule above.
5. Privacy / redaction: the log contains account or sim names? NO: no account, sim or key field is written; any such field is dropped by the writer (the sync's gate counts raw substrings of ids).

## 10. EXACT COLUMNS FOR THE DAILY FORWARD CHECK (r6; ask list item R5 for the relay; EX-GATE's code/daily_forward_check.py reads these names)
KEY everywhere: `trade_id` (the strategy's trade id = entry_utc + book) and `t_utc_s` (integer UTC second); within a trade the second is also `t_fill` (whole seconds since the fill print). A row is unique by (trade_id, t_utc_s) in live_sec and by (trade_id, order_seq) in live_orders.
**live_sec_YYYYMMDD.csv[.gz]** (section 1 columns; the checker reads): t_utc_s, trade_id, book, session, side, t_fill, lots_initial, lots_open, entry_px, R_pts, open_R, best_R. MUST CONTINUE EVERY SECOND UNTIL THE TRADE'S EXIT, also when the ladder is silent or not asked (after the half sale, a cut, a stop move): the right-share test needs open_R and best_R after the fire up to the exit.
**live_orders_YYYYMMDD.csv[.gz]** (one row per order the strategy sends; this is the file the checker calls the order file). Columns, in this order: event (order | roll | fallback), order_seq (int, per trade), trade_id, book, session, t_utc_s, t_fill, action (pay_third | protect_third | close | stop_entry | tighten_1 | tighten_2 ...), dial (LOW | MEDIUM | HIGH), model_pack, model_sha, lots_before, lots_after, fired (the order text as in section 6), order_sent_ns, order_ack_ns, sidecar_ms, fallback (0/1), fallback_reason, lambda, q, S_keep, S_stop, K, rung_line_hi, rung_line_lo (the lines in force for the cell), run_len (the run length that fired it). Sale quantity = lots_before - lots_after.
**live_trades_YYYYMMDD.csv** (NEW; one row per trade, written at the exit; the checker's optional trades.csv): trade_id, book, session, side, lots_initial, entry_utc, entry_price, exit_utc, exit (Target | Stop | Cut | UWTime | Eod ... as the public log), last_exit_price (the price of the LAST exit fill of the trade: the exit price the right-share and capture tests need), exit_lots_by_fill (text: price x lots list), half_sale_utc (empty if none), half_sale_price, rules_touched (text list of the fixed rules that acted before the ladder fired, empty = bare).
**What the checker derives and does NOT need logged separately:** pay_right ("no new best by more than 0.1 R after the fire, up to the exit") = computed from live_sec best_R / open_R after the fire second plus the exit price from live_trades (exit counted); PROTECT_ALT right (halved before a new best AND no Target) from the same series and `exit`; the capture figures from the same plus lots. So the only exit information needed is `last_exit_price` and `exit`: they come from the relay's trade record written at the exit (live_trades), NOT from the sidecar.
**Gaps found in r5 (what the checker needs that r5 did not define):** (1) the live_orders column list (event, order_seq, action, dial, lots_before, lots_after, t_fill were not on the page) now defined above; (2) no trade-exit record with the exit price: live_trades above; (3) live_sec must continue to the exit when the ladder is silent (r5 said 'while a trade is open': confirmed explicitly); (4) bare-state evidence per order: rules_touched in live_trades and bare_state (section 1) per second.
