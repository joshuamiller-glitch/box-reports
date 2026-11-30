# STATUS_NOW (written 2026-11-30 01:45Z by status_now.py; judgment sections from STATUS_NOTES.md)

LATEST CORES.md LINE: 2026-11-30 01:45Z | box1: busy 99%, load1 101.36, workers 15, MemAvail 52 GB | server2: busy 100%, load1 93.02, workers 12, MemAvail 684 GB | pending box1-eligible 482026 / server2-eligible 159 (shared queues count in both; unleased, not DONE) | serverA: busy 100%, load1 169.04, workers 105 (grid) + 67 (engine), 128 threads, MemAvail 1004 GB | serverB: busy 95%, load1 157.09, workers 105 (grid) + 43 (engine), 128 threads, MemAvail 955 GB | serverC: busy 89%, load1 118.11, workers 1 (grid) + 67 (engine), 128 threads, MemAvail 1459 GB | serverD: busy 88%, load1 99.03, workers 1 (grid) + 18 (engine), 64 threads, MemAvail 1479 GB

## UTC TIME WRITTEN
2026-11-30 01:45Z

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
Server 1 (this box): MemAvail 50.2 GB; live reservations 4 (4 GB); workers 15, of which TP-adopted 15 (RSS 20.2 GB) vs others 0 (RSS 0.0 GB)
  caps: WORKER_CAP=24 LOAD_CAP=40 | load1/5/15: 101.36, 91.46, 84.09
  by tag: NYR quota 12 running 1 hungry True RSS 1.7 GB PSS 1.6 GB; NYE quota 16 running 14 hungry False RSS 18.5 GB PSS 16.9 GB
  cell-months finished last hour (DONE markers): 
  top running jobs: TL3_NYE_L7ff22746_ALN (x22);TL3_NYE_L7bf49fb0_ALN (x4);TL3_NYE_La715ed51_ALNCT105m (x1);
Server 2 (rs4 metal): load / disk / tp_launch procs: 76.06, 80.36, 66.46|/dev/md2         28T  2.8T   26T  10% /mnt/l2|0|
  state: A inventory (done) B mount md0 RAID0 of 4 NVMe as /mnt/l2, packages C rsync code+data, venv D identity (JL2 202610=642/27,487.58; JN05W2 202610 598/25,943.82) E

## NEXT DEADLINES
- 19:00Z RA M7 cap-3 page; 20:30Z Step 2 engine rows (controls will not all finish: ENGINE ONLY rows); 21:00Z DS3_BRACKET_DD_BUILD.md (W-D10) + profit-line leave-one-out both worlds (W-JV) + base-mismatch size (W-RP): on time so far.
- 21:00Z quota switch: EV 4 (FLAT vs BOOK), JV 14 (T-JOINT-EXIT); server 2 ready for real jobs ~19:15Z (cap 16 ramp).
- 12:00Z 11-17: DS3_FLAT_VS_BOOK.md, DS3_JOINT_EXIT.md first table, DS3_REBUILD_S1.md first table.

## INBOX (last 5 received)
20261129_1706Z_Josh-PRIORITY-ten-books-by-open.md 20261129_1812Z_Josh-pack-questions.md 20261129_2018Z_Josh-stops-causal-rerun.md 20261130_0007Z_Josh-next-queue.md 20261130_0151Z_Josh-vectors-inline.md
