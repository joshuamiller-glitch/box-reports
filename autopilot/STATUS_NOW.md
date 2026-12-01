# STATUS_NOW (written 2026-12-01 03:45Z by status_now.py; judgment sections from STATUS_NOTES.md)

LATEST CORES.md LINE: 2026-12-01 03:45Z | box1: busy 100%, load1 70.30, workers 5, MemAvail 68 GB | server2: busy 100%, load1 96.05, workers 42, MemAvail 916 GB | pending box1-eligible 473090 / server2-eligible 196 (shared queues count in both; unleased, not DONE) | serverA: busy 100%, load1 185.75, workers 105 (grid) + 100 (engine), 128 threads, MemAvail 885 GB | serverB: busy 100%, load1 195.79, workers 105 (grid) + 100 (engine), 128 threads, MemAvail 836 GB | serverC: busy 100%, load1 499.40, workers 1 (grid) + 138 (engine), 128 threads, MemAvail 1150 GB | serverD: busy 100%, load1 232.14, workers 1 (grid) + 144 (engine), 64 threads, MemAvail 1263 GB

## UTC TIME WRITTEN
2026-12-01 03:45Z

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
Server 1 (this box): MemAvail 67.8 GB; live reservations 4 (4 GB); workers 5, of which TP-adopted 5 (RSS 7.0 GB) vs others 0 (RSS 0.0 GB)
  caps: WORKER_CAP=24 LOAD_CAP=40 | load1/5/15: 70.30, 71.17, 67.24
  by tag: NYR quota 12 running 1 hungry True RSS 1.7 GB PSS 1.6 GB; NYE quota 16 running 4 hungry False RSS 5.3 GB PSS 4.8 GB
  cell-months finished last hour (DONE markers): 
  top running jobs: TL3_NYE_L0056b4a4_ALN (x32);
Server 2 (rs4 metal): load / disk / tp_launch procs: 98.48, 97.61, 97.10|/dev/md2         28T  2.8T   26T  10% /mnt/l2|67|
  state: A inventory (done) B mount md0 RAID0 of 4 NVMe as /mnt/l2, packages C rsync code+data, venv D identity (JL2 202610=642/27,487.58; JN05W2 202610 598/25,943.82) E

## NEXT DEADLINES
- 19:00Z RA M7 cap-3 page; 20:30Z Step 2 engine rows (controls will not all finish: ENGINE ONLY rows); 21:00Z DS3_BRACKET_DD_BUILD.md (W-D10) + profit-line leave-one-out both worlds (W-JV) + base-mismatch size (W-RP): on time so far.
- 21:00Z quota switch: EV 4 (FLAT vs BOOK), JV 14 (T-JOINT-EXIT); server 2 ready for real jobs ~19:15Z (cap 16 ramp).
- 12:00Z 11-17: DS3_FLAT_VS_BOOK.md, DS3_JOINT_EXIT.md first table, DS3_REBUILD_S1.md first table.

## INBOX (last 5 received)
20261130_2240Z_Josh-top-100-trade-floor.md 20261130_2302Z_Josh-knockout-table-full-population.md 20261201_0108Z_Josh-knockouts-both-sided-next.md 20261201_0242Z_Josh-read-both-sided-exact-and-packs.md 20261201_0318Z_Josh-ko-packs-need-code-level-definitions.md
