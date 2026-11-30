# STATUS_NOW (written 2026-11-30 10:30Z by status_now.py; judgment sections from STATUS_NOTES.md)

LATEST CORES.md LINE: 2026-11-30 10:30Z | box1: busy 99%, load1 60.86, workers 16, MemAvail 61 GB | server2: busy 100%, load1 102.52, workers 44, MemAvail 866 GB | pending box1-eligible 479047 / server2-eligible 3873 (shared queues count in both; unleased, not DONE) | serverA: busy 100%, load1 184.11, workers 105 (grid) + 102 (engine), 128 threads, MemAvail 927 GB | serverB: busy 100%, load1 195.13, workers 105 (grid) + 100 (engine), 128 threads, MemAvail 879 GB | serverC: busy 100%, load1 140.37, workers 1 (grid) + 139 (engine), 128 threads, MemAvail 1349 GB | serverD: busy 100%, load1 148.49, workers 1 (grid) + 149 (engine), 64 threads, MemAvail 1343 GB

## UTC TIME WRITTEN
2026-11-30 10:30Z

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
Server 1 (this box): MemAvail 59.2 GB; live reservations 2 (2 GB); workers 16, of which TP-adopted 16 (RSS 20.0 GB) vs others 0 (RSS 0.0 GB)
  caps: WORKER_CAP=24 LOAD_CAP=40 | load1/5/15: 87.21, 71.63, 67.01
  by tag: NYE quota 16 running 16 hungry False RSS 20.0 GB PSS 18.2 GB
  cell-months finished last hour (DONE markers): 
  top running jobs: TL3_NYE_Lca6a6080_ALN (x26);TL3_NYE_L09724e36_ALN (x2);TL3_NYE_Lf4f4c786_ALN (x1);
Server 2 (rs4 metal): load / disk / tp_launch procs: 105.28, 99.37, 87.11|/dev/md2         28T  2.8T   26T  10% /mnt/l2|84|
  state: A inventory (done) B mount md0 RAID0 of 4 NVMe as /mnt/l2, packages C rsync code+data, venv D identity (JL2 202610=642/27,487.58; JN05W2 202610 598/25,943.82) E

## NEXT DEADLINES
- 19:00Z RA M7 cap-3 page; 20:30Z Step 2 engine rows (controls will not all finish: ENGINE ONLY rows); 21:00Z DS3_BRACKET_DD_BUILD.md (W-D10) + profit-line leave-one-out both worlds (W-JV) + base-mismatch size (W-RP): on time so far.
- 21:00Z quota switch: EV 4 (FLAT vs BOOK), JV 14 (T-JOINT-EXIT); server 2 ready for real jobs ~19:15Z (cap 16 ramp).
- 12:00Z 11-17: DS3_FLAT_VS_BOOK.md, DS3_JOINT_EXIT.md first table, DS3_REBUILD_S1.md first table.

## INBOX (last 5 received)
20261130_0712Z_Josh-nyam-disciplined-factory.md 20261130_0806Z_Josh-fill-exact-fleet.md 20261130_0847Z_Josh-stop-random-factory.md 20261130_0932Z_Josh-london-worst-week-and-next.md 20261130_1022Z_Josh-keys-for-build-and-joint-searches.md
