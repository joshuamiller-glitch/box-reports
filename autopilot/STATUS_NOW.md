# STATUS_NOW (written 2026-11-30 00:00Z by status_now.py; judgment sections from STATUS_NOTES.md)

LATEST CORES.md LINE: 2026-11-30 00:00Z | box1: busy 100%, load1 71.42, workers 15, MemAvail 59 GB | server2: busy 100%, load1 103.58, workers 41, MemAvail 689 GB | pending box1-eligible 483560 / server2-eligible 9600 (shared queues count in both; unleased, not DONE) | serverA: busy 100%, load1 177.56, workers 105 (grid) + 101 (engine), 128 threads, MemAvail 994 GB | serverB: busy 100%, load1 189.04, workers 105 (grid) + 87 (engine), 128 threads, MemAvail 915 GB | serverC: busy 100%, load1 137.59, workers 1 (grid) + 136 (engine), 128 threads, MemAvail 1430 GB | serverD: busy 100%, load1 139.30, workers 1 (grid) + 144 (engine), 64 threads, MemAvail 1437 GB

## UTC TIME WRITTEN
2026-11-30 00:00Z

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
Server 1 (this box): MemAvail 58.1 GB; live reservations 2 (2 GB); workers 15, of which TP-adopted 15 (RSS 21.3 GB) vs others 0 (RSS 0.0 GB)
  caps: WORKER_CAP=24 LOAD_CAP=40 | load1/5/15: 71.42, 78.29, 78.15
  by tag: NYR quota 12 running 14 hungry False RSS 19.2 GB PSS 15.7 GB; NYE quota 16 running 1 hungry False RSS 2.1 GB PSS 1.9 GB
  cell-months finished last hour (DONE markers): 
  top running jobs: TL3_NYE_L5f066646_ALNCT98p (x12);TL3_NYE_L5f066646_ALNCT105p (x12);TL3_NYE_L5f066646_ALNCT7m (x6);
Server 2 (rs4 metal): load / disk / tp_launch procs: 104.95, 101.64, 99.31|/dev/md2         28T  2.8T   26T  10% /mnt/l2|84|
  state: A inventory (done) B mount md0 RAID0 of 4 NVMe as /mnt/l2, packages C rsync code+data, venv D identity (JL2 202610=642/27,487.58; JN05W2 202610 598/25,943.82) E

## NEXT DEADLINES
- 19:00Z RA M7 cap-3 page; 20:30Z Step 2 engine rows (controls will not all finish: ENGINE ONLY rows); 21:00Z DS3_BRACKET_DD_BUILD.md (W-D10) + profit-line leave-one-out both worlds (W-JV) + base-mismatch size (W-RP): on time so far.
- 21:00Z quota switch: EV 4 (FLAT vs BOOK), JV 14 (T-JOINT-EXIT); server 2 ready for real jobs ~19:15Z (cap 16 ramp).
- 12:00Z 11-17: DS3_FLAT_VS_BOOK.md, DS3_JOINT_EXIT.md first table, DS3_REBUILD_S1.md first table.

## INBOX (last 5 received)
20261129_1712Z_Josh-variable-stops.md 20261129_1703Z_Josh-L2-structure-stops.md 20261129_1706Z_Josh-PRIORITY-ten-books-by-open.md 20261129_1812Z_Josh-pack-questions.md 20261129_2018Z_Josh-stops-causal-rerun.md
