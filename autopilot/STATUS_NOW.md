# STATUS_NOW (written 2026-11-30 08:45Z by status_now.py; judgment sections from STATUS_NOTES.md)

LATEST CORES.md LINE: 2026-11-30 08:45Z | box1: busy 100%, load1 72.84, workers 16, MemAvail 50 GB | server2: busy 84%, load1 67.83, workers 44, MemAvail 719 GB | pending box1-eligible 479693 / server2-eligible 1329 (shared queues count in both; unleased, not DONE) | serverA: busy 69%, load1 84.57, workers 105 (grid) + 102 (engine), 128 threads, MemAvail 1012 GB | serverB: busy 67%, load1 109.09, workers 105 (grid) + 102 (engine), 128 threads, MemAvail 950 GB | serverC: busy 89%, load1 167.43, workers 1 (grid) + 140 (engine), 128 threads, MemAvail 1340 GB | serverD: busy 87%, load1 87.82, workers 1 (grid) + 32 (engine), 64 threads, MemAvail 1424 GB

## UTC TIME WRITTEN
2026-11-30 08:45Z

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
Server 1 (this box): MemAvail 50.5 GB; live reservations 4 (4 GB); workers 16, of which TP-adopted 16 (RSS 22.7 GB) vs others 0 (RSS 0.0 GB)
  caps: WORKER_CAP=24 LOAD_CAP=40 | load1/5/15: 72.84, 71.74, 69.51
  by tag: NYE quota 16 running 16 hungry False RSS 22.7 GB PSS 20.9 GB
  cell-months finished last hour (DONE markers): 
  top running jobs: TL3_NYE_L2311d6e0_ALN (x26);TL3_NYE_L99660424_ALN (x1);
Server 2 (rs4 metal): load / disk / tp_launch procs: 83.47, 77.37, 73.85|/dev/md2         28T  2.8T   26T  10% /mnt/l2|32|
  state: A inventory (done) B mount md0 RAID0 of 4 NVMe as /mnt/l2, packages C rsync code+data, venv D identity (JL2 202610=642/27,487.58; JN05W2 202610 598/25,943.82) E

## NEXT DEADLINES
- 19:00Z RA M7 cap-3 page; 20:30Z Step 2 engine rows (controls will not all finish: ENGINE ONLY rows); 21:00Z DS3_BRACKET_DD_BUILD.md (W-D10) + profit-line leave-one-out both worlds (W-JV) + base-mismatch size (W-RP): on time so far.
- 21:00Z quota switch: EV 4 (FLAT vs BOOK), JV 14 (T-JOINT-EXIT); server 2 ready for real jobs ~19:15Z (cap 16 ramp).
- 12:00Z 11-17: DS3_FLAT_VS_BOOK.md, DS3_JOINT_EXIT.md first table, DS3_REBUILD_S1.md first table.

## INBOX (last 5 received)
20261130_0151Z_Josh-vectors-inline.md 20261130_0434Z_Josh-lookahead-live-books.md 20261130_0712Z_Josh-nyam-disciplined-factory.md 20261130_0806Z_Josh-fill-exact-fleet.md 20261130_0847Z_Josh-stop-random-factory.md
- lead 08:45Z INBOX 20261130_0847Z_Josh-stop-random-factory.md received (auto-ack by inbox_watch.sh; the lead reads it next and logs the action)
