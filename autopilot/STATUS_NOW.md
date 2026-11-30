# STATUS_NOW (written 2026-11-30 16:45Z by status_now.py; judgment sections from STATUS_NOTES.md)

LATEST CORES.md LINE: 2026-11-30 16:45Z | box1: busy 100%, load1 66.64, workers 16, MemAvail 64 GB | server2: busy 100%, load1 102.14, workers 42, MemAvail 622 GB | pending box1-eligible 476886 / server2-eligible 9178 (shared queues count in both; unleased, not DONE) | serverA: busy 100%, load1 164.55, workers 105 (grid) + 102 (engine), 128 threads, MemAvail 931 GB | serverB: busy 100%, load1 194.45, workers 105 (grid) + 97 (engine), 128 threads, MemAvail 869 GB | serverC: busy 100%, load1 190.07, workers 1 (grid) + 139 (engine), 128 threads, MemAvail 998 GB | serverD: busy 100%, load1 211.02, workers 1 (grid) + 149 (engine), 64 threads, MemAvail 1286 GB

## UTC TIME WRITTEN
2026-11-30 16:45Z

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
Server 1 (this box): MemAvail 62.8 GB; live reservations 2 (2 GB); workers 16, of which TP-adopted 16 (RSS 20.7 GB) vs others 0 (RSS 0.0 GB)
  caps: WORKER_CAP=24 LOAD_CAP=40 | load1/5/15: 69.23, 69.23, 68.89
  by tag: NYR quota 12 running 14 hungry False RSS 17.6 GB PSS 15.2 GB; NYE quota 16 running 1 hungry False RSS 2.1 GB PSS 2.0 GB; TOOLS quota 0 running 1 hungry False RSS 1.0 GB PSS 0.8 GB
  cell-months finished last hour (DONE markers): 
  top running jobs: TL3_NYE_Lfc294710_ALNCT49m (x12);TL3_NYE_Lfc294710_ALNCT42m (x10);TL3_NYE_Lfc294710_ALNCT56m (x7);
Server 2 (rs4 metal): load / disk / tp_launch procs: 102.05, 101.08, 91.74|/dev/md2         28T  2.8T   26T  10% /mnt/l2|84|
  state: A inventory (done) B mount md0 RAID0 of 4 NVMe as /mnt/l2, packages C rsync code+data, venv D identity (JL2 202610=642/27,487.58; JN05W2 202610 598/25,943.82) E

## NEXT DEADLINES
- 19:00Z RA M7 cap-3 page; 20:30Z Step 2 engine rows (controls will not all finish: ENGINE ONLY rows); 21:00Z DS3_BRACKET_DD_BUILD.md (W-D10) + profit-line leave-one-out both worlds (W-JV) + base-mismatch size (W-RP): on time so far.
- 21:00Z quota switch: EV 4 (FLAT vs BOOK), JV 14 (T-JOINT-EXIT); server 2 ready for real jobs ~19:15Z (cap 16 ramp).
- 12:00Z 11-17: DS3_FLAT_VS_BOOK.md, DS3_JOINT_EXIT.md first table, DS3_REBUILD_S1.md first table.

## INBOX (last 5 received)
20261130_1628Z_Josh-ny-am-per-book-table.md 20261130_1635Z_Josh-tight-loss-guard-with-re-entry.md 20261130_1640Z_Josh-loss-side-is-landscape-not-tighter-stop.md 20261130_1643Z_Josh-nr7-help-and-priorities.md 20261130_1645Z_Josh-access-fixed-relaunch-agents.md
