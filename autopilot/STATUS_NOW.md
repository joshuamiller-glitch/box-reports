# STATUS_NOW (written 2026-11-30 18:45Z by status_now.py; judgment sections from STATUS_NOTES.md)

LATEST CORES.md LINE: 2026-11-30 18:45Z | box1: busy 100%, load1 79.08, workers 12, MemAvail 57 GB | server2: busy 100%, load1 107.08, workers 44, MemAvail 639 GB | pending box1-eligible 476191 / server2-eligible 19526 (shared queues count in both; unleased, not DONE) | serverA: busy 100%, load1 207.22, workers 105 (grid) + 112 (engine), 128 threads, MemAvail 902 GB | serverB: busy 100%, load1 194.95, workers 105 (grid) + 99 (engine), 128 threads, MemAvail 859 GB | serverC: busy 100%, load1 246.09, workers 1 (grid) + 209 (engine), 128 threads, MemAvail 1043 GB | serverD: busy 100%, load1 241.04, workers 1 (grid) + 149 (engine), 64 threads, MemAvail 1195 GB

## UTC TIME WRITTEN
2026-11-30 18:45Z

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
Server 1 (this box): MemAvail 56.8 GB; live reservations 8 (8 GB); workers 12, of which TP-adopted 11 (RSS 15.7 GB) vs others 1 (RSS 0.6 GB)
  caps: WORKER_CAP=24 LOAD_CAP=40 | load1/5/15: 79.08, 79.98, 75.87
  by tag: NYR quota 12 running 10 hungry True RSS 14.1 GB PSS 12.2 GB; NYE quota 16 running 1 hungry False RSS 1.6 GB PSS 1.5 GB; REST quota 0 running 1 hungry False RSS 0.6 GB PSS 0.5 GB
  cell-months finished last hour (DONE markers): 
  top running jobs: TL3_NYE_L198aff5b_ALNCT98p (x12);TL3_NYE_L198aff5b_ALNCT91p (x8);TL3_NYE_L198aff5b_ALNCT105p (x7);
Server 2 (rs4 metal): load / disk / tp_launch procs: 106.29, 103.01, 102.05|/dev/md2         28T  2.8T   26T  10% /mnt/l2|88|
  state: A inventory (done) B mount md0 RAID0 of 4 NVMe as /mnt/l2, packages C rsync code+data, venv D identity (JL2 202610=642/27,487.58; JN05W2 202610 598/25,943.82) E

## NEXT DEADLINES
- 19:00Z RA M7 cap-3 page; 20:30Z Step 2 engine rows (controls will not all finish: ENGINE ONLY rows); 21:00Z DS3_BRACKET_DD_BUILD.md (W-D10) + profit-line leave-one-out both worlds (W-JV) + base-mismatch size (W-RP): on time so far.
- 21:00Z quota switch: EV 4 (FLAT vs BOOK), JV 14 (T-JOINT-EXIT); server 2 ready for real jobs ~19:15Z (cap 16 ramp).
- 12:00Z 11-17: DS3_FLAT_VS_BOOK.md, DS3_JOINT_EXIT.md first table, DS3_REBUILD_S1.md first table.

## INBOX (last 5 received)
20261130_1740Z_Josh-follow-ups-loss-side-and-hf.md 20261130_1810Z_Josh-stack-on-every-found-book.md 20261130_1818Z_Josh-stack-every-cell-up-to-ten.md 20261130_1825Z_Josh-widen-the-condition-menu.md 20261130_1830Z_Josh-cover-everything-catalogue.md
