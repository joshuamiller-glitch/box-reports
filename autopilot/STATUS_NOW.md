# STATUS_NOW (written 2026-12-02 15:15Z by status_now.py; judgment sections from STATUS_NOTES.md)

LATEST CORES.md LINE: 2026-12-02 15:15Z | box1 AUTO-FILL: SIGCONT of 0 stopped admission/launch/driver procs []; admit.log silent 1 s; ql_drivers alive before=30 restarted=[]; workers 0

## UTC TIME WRITTEN
2026-12-02 15:15Z

## NEEDS HELP
- Server 2: identity PASSED; first real jobs finished 18:48Z (T-REBUILD stage 0 raw books, K7 202610 92 s); ramp to knee running (cap 16 now); copy ~150/305 GB.
- Per-second MBO tables for 2026-11-01..11-05 are missing (W-CF2 checking raw files / quote only).

## NEEDS THE USER
- DS7.cs LINE 1790 BUG (v2.0): persist counter cleared on every winning second: the K7/U7/M7 book-reading profit lines (persist >= 2) can never fire live. You said keep them inert until the engine says whether firing helps: the 21:00Z page gives both worlds. (One-line fix in autopilot/DS7_PROFIT_LINES_SPEC.md.)
- JL2 does NOT model the persist=1 profit lines that DO fire live: size (replay): mean -3%, whole-stack max DD -74.4k -> -79.6k (L6M -22.6k -> -29.5k); P7 hit most. So live is ~5k DD worse than JL2 from these lines: engine build JL3 queued (W-EV).

## PASSED SINCE LAST FILE
- none (no candidate has beaten all its persistent-draw controls yet)

## FAILED / WITHDRAWN SINCE LAST FILE
- London range skip (LS1/LS125): no HOLD DD cut at any k; old random controls invalid; Off/Shadow.
- Profit lines K7 lock / U7 tighten / M7 step: 43-month replay net negative and dead live by the line 1790 bug.

## EACH SERVER
Server 1 (this box): MemAvail 174.8 GB; live reservations 80 (80 GB); workers 0, of which TP-adopted 0 (RSS 0.0 GB) vs others 0 (RSS 0.0 GB)
  caps: WORKER_CAP=24 LOAD_CAP=40 | load1/5/15: 5.54, 6.17, 5.96
  by tag: 
  cell-months finished last hour (DONE markers): 
  top running jobs: 
Server 2 (rs4 metal): load / disk / tp_launch procs: 98.00, 97.94, 95.87|/dev/md2         28T  2.9T   26T  11% /mnt/l2|83|
  state: A inventory (done) B mount md0 RAID0 of 4 NVMe as /mnt/l2, packages C rsync code+data, venv D identity (JL2 202610=642/27,487.58; JN05W2 202610 598/25,943.82) E

## NEXT DEADLINES
- 19:00Z RA M7 cap-3 page; 20:30Z Step 2 engine rows (controls will not all finish: ENGINE ONLY rows); 21:00Z DS3_BRACKET_DD_BUILD.md (W-D10) + profit-line leave-one-out both worlds (W-JV) + base-mismatch size (W-RP): on time so far.
- 21:00Z quota switch: EV 4 (FLAT vs BOOK), JV 14 (T-JOINT-EXIT); server 2 ready for real jobs ~19:15Z (cap 16 ramp).
- 12:00Z 11-17: DS3_FLAT_VS_BOOK.md, DS3_JOINT_EXIT.md first table, DS3_REBUILD_S1.md first table.

## INBOX (last 5 received)
20261202_1340Z_Josh-nyam-fit-with-nyfib.md 20261202_1430Z_Josh-nyam-search-done-and-pack79-lines.md 20261202_1447Z_Josh-ny-layers-on-new-cells.md 20261202_1500Z_Josh-nyam-fib-plus-new-fitted-trails.md 20261202_1535Z_Josh-prior-close-rule-and-fit-eta.md
- lead 15:11Z INBOX 20261202_1535Z_Josh-prior-close-rule-and-fit-eta.md received (auto-ack by inbox_watch.sh; the lead reads it next and logs the action)
INBOX ack 15:11Z 1535Z prior-close-rule-and-fit-eta: Josh waiting on fully fitted NY AM row ('i want the fully fit version of this - i'll wait'): ETA + partial
