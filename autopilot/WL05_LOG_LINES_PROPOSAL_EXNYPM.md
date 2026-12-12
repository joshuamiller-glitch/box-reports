# WL05 LOG LINES: A PROPOSAL (EX-NYPM, 12 Dec 2026; research-only; the relay decides names and formats; question 42)
Style: the same key=value fields as the PARTIAL line (rule, open, best, held, target, stop in force, lots, dollars) plus the linking fields of the exit line (signal_id, first entry price, session key). Times are absolute UTC timestamps to the second. Prices are NQ points to the tick.

## Line 1: WINNER-LOCK ARM (one per rule per trade, when the print best first reaches the arm)
`LOCKARM ts_utc=<ts> signal_id=<id> book=<book> side=<L|S> rule=<WL05|lock033|lock067|lock100|gb|trail> arm_frac=<0.5> T=<30> arm_pts=<15.0> best=<print best, pts> best_px=<print price> open=<open pts at last print> held=<lots still open> lots=<lots total at entry> stop_in_force=<level before> second_from_fill=<s>`
First-night grep: `grep LOCKARM | grep rule=WL05`. Read: best >= arm_pts (NODE 15.0, OFI 30.0, BOLL 30.0, DOW 20.0, DELTA 30.0); second_from_fill is the arm second; one WL05 line per trade at most; no WL05 line on a book that is OFF (EMA, FIB, konma04, NK2, konmc01, BOND, NPA04).

## Line 2: STOP MOVE (every move of the working stop order, any rule; WL05 is the one to entry)
`STOPMOVE ts_utc=<ts> signal_id=<id> book=<book> rule=<WL05|...> old_stop=<px> new_stop=<px> entry_px=<px> new_minus_entry_pts=<n> best=<pts> open=<pts> held=<lots> order_ack_ts=<ts of the broker modify ack> dollars_locked_per_lot=<new_minus_entry x 20>`
Read: for WL05 new_stop = entry_px (new_minus_entry_pts 0.00) and new_stop is above old_stop for a long (below for a short); a move that loosens the stop is a defect; order_ack_ts should be within a second of ts_utc (the move is made on the once-a-second pass; the print that armed it comes up to a second earlier, so ts_utc minus the LOCKARM ts is 0 to 1 s). Missing STOPMOVE after a LOCKARM = the lock armed but the order was not moved (check 10).
First-night grep: `grep STOPMOVE | grep rule=WL05`, compare to LOCKARM count: equal.

## Line 3: WORKING STOP PER SECOND (a column, not a new line, on the 5-second or the once-a-second manager log for every open trade)
`working_stop=<px> stop_rule=<initial|lock033|WL05|lock067|gb|trail> held=<lots> best=<pts>` appended to the per-second pass line (or every 5 s if the log is 5-second). Read: working_stop is constant between STOPMOVE lines and equals new_stop of the last one; at the exit, exit px is at the working_stop (or worse, with slippage) when the exit word is Stop.

## How the first-night grep reads it (NODE, one trade): LOCKARM rule=lock033 (best 10) -> STOPMOVE -45 pts below entry... see NODE_WORKED_TRADE_WL05_EXNYPM.md for the ordered sequence. A trade that prints the arm (best_px at or above entry + arm_pts) with no LOCKARM / STOPMOVE line and ends exit word Stop at -0.5 R or worse = WL05 did not act (failure).


SUPERSEDED NOTE (EX-NYPM, 12 Dec 19:02Z): relay directive 1915Z closed question 47: the live order is cap first (order B = the exact order). Order-A (relay order) columns in this file are retired; the exact-order columns stand. See the _v3 / _v2 files named in MORNING.md.
