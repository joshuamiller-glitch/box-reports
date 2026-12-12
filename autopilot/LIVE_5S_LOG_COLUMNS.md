# LIVE 5-SECOND LOG: columns (EX-GATE confirms the relay draft, with 6 corrections), 2026-12-12
One row per 5-second bar per instrument (long format: columns below + `symbol_root`), or one wide row per bar: either is readable. File per day, UTC.
## Clock and time zone
- ALL stamps UTC. Bar boundaries on multiples of 5 s of the epoch (…:00, :05, :10…). `bar_start_utc` inclusive, `bar_end_utc` exclusive; write the row at/after bar end. The readings use only bars with bar_end <= the decision second (no look-ahead).
- Stamp each print with the EXCHANGE time (`ts_event`) if the feed gives it; else the platform receive time: say which in `clock_source` (exchange / platform_receive) and add `max_receive_lag_ms` per bar (worst receive minus exchange time). One clock for all instruments.
- `dropped_ticks_count` per bar: prints the platform reported as lost/out of sequence (0 if the feed does not report).
## Per instrument, futures NQ ES YM RTY 6J CL ZN ZB (confirmed list + corrections in CAPS)
`last, high, low, volume, n_prints, buy_volume, sell_volume, seconds_since_last_print, contract_symbol`
CORRECTIONS / ADDITIONS:
1. ADD `open` (first print of the bar): the 5-s readings need open to carry a bar with one print.
2. Aggressor side: needed for NQ, ES, RTY (delta). Held NQ/ES/RTY tick tapes carry it (side A/B from the exchange). If the live NT8 feed does not give the aggressor flag, say so and write buy_volume/sell_volume by last vs bid/ask (flag `side_method` = exchange | quote_rule | tick_rule); do not mix methods inside a day.
3. ADD bid/ask at bar END for all eight futures (top of book): `bid, ask, bid_size, ask_size` (cheap: one snapshot per bar); `spread_ticks` is derived: not needed.
4. ADD `big_volume` = volume of prints of size >= 10 lots for NQ only (sum, not a derived reading; prints >= 10 are the tier the held flow arrays use) and `n_big` count.
5. `contract_symbol` must change when the front month rolls, and add `roll_flag` (1 on the first bar after a roll).
6. A bar with NO print: write the row anyway with n_prints 0 and last carried (`last_carried` = 1), not a missing row.
## Internals TICK TICKQ ADD TRIN (+ TRINQ ADV DVOL if loaded)
`open, high, low, last, n_updates, seconds_since_last_update, cash_session_flag` (confirmed, ADD `open`). They update about once per second; keep the highest and lowest value in the bar (the extremes are the signal). Same UTC clock; also write `update_lag_s` if the platform delays them (a delayed-feed check was needed for them in the earlier work).
## Global per bar
`bar_start_utc, bar_end_utc, dropped_ticks_count, clock_source, max_receive_lag_ms` (confirmed + lag). No derived readings in the log: I compute returns, windows, divergences, delta over windows from these.
## Not needed
Trade-by-trade tick file (the 5-s log is enough for the readings), the L2 book beyond top of book, VIX at 5 s (1 minute is enough).
