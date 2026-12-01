# STATUS_NOW (written 2026-12-01 06:00Z by status_now.py; judgment sections from STATUS_NOTES.md)

LATEST CORES.md LINE: 2026-12-01 06:00Z | box1: busy 94%, load1 32.82, workers 13, MemAvail 67 GB | server2: busy 93%, load1 65.01, workers 3, MemAvail 860 GB | pending box1-eligible 472277 / server2-eligible 196 (shared queues count in both; unleased, not DONE) | serverA: busy 99%, load1 141.56, workers 105 (grid) + 50 (engine), 128 threads, MemAvail 954 GB | serverB: busy 95%, load1 131.36, workers 105 (grid) + 55 (engine), 128 threads, MemAvail 902 GB | serverC: busy 99%, load1 281.37, workers 1 (grid) + 63 (engine), 128 threads, MemAvail 1289 GB | serverD: busy 99%, load1 127.10, workers 1 (grid) + 23 (engine), 64 threads, MemAvail 1438 GB

## UTC TIME WRITTEN
2026-12-01 06:00Z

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
Server 1 (this box): MemAvail 65.5 GB; live reservations 4 (4 GB); workers 13, of which TP-adopted 13 (RSS 18.8 GB) vs others 0 (RSS 0.0 GB)
  caps: WORKER_CAP=24 LOAD_CAP=40 | load1/5/15: 32.82, 47.16, 59.96
  by tag: NYR quota 12 running 12 hungry False RSS 16.8 GB PSS 14.0 GB; NYE quota 16 running 1 hungry False RSS 2.0 GB PSS 1.8 GB
  cell-months finished last hour (DONE markers): 
  top running jobs: TL3_NYE_Lc3078a68_ALNCT28m (x12);TL3_NYE_Lc3078a68_ALNCT21m (x10);TL3_NYE_Lc3078a68_ALNCT35m (x9);
Server 2 (rs4 metal): load / disk / tp_launch procs: 60.64, 78.78, 73.24|/dev/md2         28T  2.8T   26T  10% /mnt/l2|3|
  state: A inventory (done) B mount md0 RAID0 of 4 NVMe as /mnt/l2, packages C rsync code+data, venv D identity (JL2 202610=642/27,487.58; JN05W2 202610 598/25,943.82) E

## NEXT DEADLINES
- 19:00Z RA M7 cap-3 page; 20:30Z Step 2 engine rows (controls will not all finish: ENGINE ONLY rows); 21:00Z DS3_BRACKET_DD_BUILD.md (W-D10) + profit-line leave-one-out both worlds (W-JV) + base-mismatch size (W-RP): on time so far.
- 21:00Z quota switch: EV 4 (FLAT vs BOOK), JV 14 (T-JOINT-EXIT); server 2 ready for real jobs ~19:15Z (cap 16 ramp).
- 12:00Z 11-17: DS3_FLAT_VS_BOOK.md, DS3_JOINT_EXIT.md first table, DS3_REBUILD_S1.md first table.

## INBOX (last 5 received)
20261130_2302Z_Josh-knockout-table-full-population.md 20261201_0108Z_Josh-knockouts-both-sided-next.md 20261201_0242Z_Josh-read-both-sided-exact-and-packs.md 20261201_0318Z_Josh-ko-packs-need-code-level-definitions.md 20261201_0358Z_Josh-ko-packs-scale-and-print-count-questions.md
