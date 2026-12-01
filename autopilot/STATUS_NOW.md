# STATUS_NOW (written 2026-12-01 14:15Z by status_now.py; judgment sections from STATUS_NOTES.md)

LATEST CORES.md LINE: 2026-12-01 14:15Z | box1 AUTO-FILL: SIGCONT of 0 stopped admission/launch/driver procs []; admit.log silent 2 s; ql_drivers alive before=28 restarted=[]; workers 0

## UTC TIME WRITTEN
2026-12-01 14:15Z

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
Server 1 (this box): MemAvail 177.4 GB; live reservations 80 (80 GB); workers 0, of which TP-adopted 0 (RSS 0.0 GB) vs others 0 (RSS 0.0 GB)
  caps: WORKER_CAP=24 LOAD_CAP=40 | load1/5/15: 3.81, 5.02, 4.75
  by tag: 
  cell-months finished last hour (DONE markers): 3713
  top running jobs: 
Server 2 (rs4 metal): load / disk / tp_launch procs: 100.91, 102.24, 97.66|/dev/md2         28T  2.9T   26T  11% /mnt/l2|82|
  state: A inventory (done) B mount md0 RAID0 of 4 NVMe as /mnt/l2, packages C rsync code+data, venv D identity (JL2 202610=642/27,487.58; JN05W2 202610 598/25,943.82) E

## NEXT DEADLINES
- 19:00Z RA M7 cap-3 page; 20:30Z Step 2 engine rows (controls will not all finish: ENGINE ONLY rows); 21:00Z DS3_BRACKET_DD_BUILD.md (W-D10) + profit-line leave-one-out both worlds (W-JV) + base-mismatch size (W-RP): on time so far.
- 21:00Z quota switch: EV 4 (FLAT vs BOOK), JV 14 (T-JOINT-EXIT); server 2 ready for real jobs ~19:15Z (cap 16 ramp).
- 12:00Z 11-17: DS3_FLAT_VS_BOOK.md, DS3_JOINT_EXIT.md first table, DS3_REBUILD_S1.md first table.

## INBOX (last 5 received)
20261201_1333Z_Josh-knockout-mix-drawdown-offset.md 20261201_1336Z_Josh-session-procedure-ny-am-then-london.md 20261201_1339Z_Josh-procedure-step-fit-the-lineup.md 20261201_1400Z_Josh-asia-replace-then-fit.md 20261201_1416Z_Josh-one-lot-scaled-is-fine.md
- lead 14:15Z INBOX 20261201_1416Z_Josh-one-lot-scaled-is-fine.md received (auto-ack by inbox_watch.sh; the lead reads it next and logs the action)
- INBOX ack 14:15Z: 20261201_1416Z Josh 'ok 1 lot scaled up is fine': part A of 1400Z is no longer a gate; build lineups (B) and start the joint fit (C) NOW on
