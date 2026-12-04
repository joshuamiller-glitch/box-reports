# EX_V104_REPLICA - replica check of the exact engine vs the live build (EX-FIT, 2026-12-04, read-only)

**ANSWER IN ONE LINE: NO live trade log of the v102 / v104 books (the 22 D8 books: MX02 ... NPA10) exists on the box for 2026-11-05..12-03, so the replica check against the live build cannot be done; the only live trade logs end on 2026-11-05 and belong to the OLD D7 books (K7 / P7 / M7 / A7 / U7 / H7 / X3-X5 / O7), not to the tested set.**

What exists (searched ~/inbox, /mnt/l2/l2vast and outputs for live / nt8 / replica / export / fills / executions files):
- /mnt/l2/l2vast/_th_state/score/live_trades.parquet: 187 live trades, 2026-11-01 18:36 to 2026-11-05 11:04 (columns account, strategy, entryName, exitName, side, qty, entryTime, exitTime, entryPx, exitPx, pnlGross, commission, pnlNet, book, lots, session); books K7 64, P7 53, M7 28, A7 23, U7 6, H7 3, X3 / X4 / X5 / O7 (the D7 build). Only 11-05 overlaps the forward window, with D7 books that are not in v102.
- /mnt/l2/l2vast/_th_p7cut/live_trades.parquet: 53 P7 trades, entry 11-01 to 11-05.
- /mnt/l2/l2vast/instr_o7/NQ_O7_live_trades.csv: O7 NQ-NY, old history. T-REPLICA / GATE0_REPLICA labels (Feb-Oct 2026) are the D7 live labels, not the D8 books.
- NT8 tick export <home>/... market ticks 11-09 23:00Z .. 11-10 17:00Z (print alignment only, not trades).
- No relay trade log, NT8 execution export or daily P&L post for 11-06 .. 12-03 was found; the relay's "live logs 11-06 / 09 / 10" quoted in the orders are not on the box.

Consequence: per book per day comparison (trade count, entry time, side, lots, exit type, P&L) of the engine rows (11-05..11-13 exact; 11-16..12-02 extended store) against the live build is NOT possible now; the known differences (K10J keys on NPA10 [now plain], NY AM sizer 0.4 vs 0.3 [confirmed 0.30 by the relay], EarlyCuts [match], restart rebuild of counters) cannot be tested against live trades.

## File the relay would need to drop in ~/inbox for the replica check
One CSV (or parquet), one row per CLOSED live trade of the v104 build, 2026-11-05 through 2026-12-03, columns:
date (trading day), book / tag (e.g. NMD03 or MF11 with the session), side (+1 / -1), lots (as traded, after sizer / chop), entry ts (UTC seconds or ET with seconds), exit ts, exit type (Target / Stop / UWTime / peaklock / give-back / cut / halt / manual), entry price, exit price, net P&L after fees. Plus, if available: the list of signals the live build SKIPPED (date, book, ts, reason: day cap / halt / sizer / chop) and the chop counter state per NY AM session. With that file I compare per book per day against TL3_FW2_R450_* (11-05..12-02 on the extended store) and rank each deviation against the known differences.
