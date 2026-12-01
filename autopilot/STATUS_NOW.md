# STATUS_NOW (written 2026-12-01 00:00Z by status_now.py; judgment sections from STATUS_NOTES.md)

LATEST CORES.md LINE: 2026-12-01 00:00Z | box1: busy 100%, load1 65.34, workers 17, MemAvail 57 GB | server2: busy 100%, load1 102.66, workers 44, MemAvail 870 GB | pending box1-eligible 474426 / server2-eligible 373 (shared queues count in both; unleased, not DONE) | serverA: busy 100%, load1 185.75, workers 105 (grid) + 101 (engine), 128 threads, MemAvail 899 GB | serverB: busy 100%, load1 191.09, workers 105 (grid) + 101 (engine), 128 threads, MemAvail 863 GB | serverC: busy 100%, load1 433.40, workers 1 (grid) + 140 (engine), 128 threads, MemAvail 1184 GB | serverD: busy 100%, load1 359.29, workers 1 (grid) + 149 (engine), 64 threads, MemAvail 1226 GB

## UTC TIME WRITTEN
2026-12-01 00:00Z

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
Server 1 (this box): MemAvail 56.5 GB; live reservations 2 (2 GB); workers 17, of which TP-adopted 16 (RSS 19.0 GB) vs others 1 (RSS 1.4 GB)
  caps: WORKER_CAP=24 LOAD_CAP=40 | load1/5/15: 65.34, 61.60, 62.81
  by tag: NYE quota 16 running 16 hungry False RSS 19.0 GB PSS 17.2 GB; REST quota 0 running 1 hungry False RSS 1.4 GB PSS 1.3 GB
  cell-months finished last hour (DONE markers): 
  top running jobs: TL3_NYE_Lcf58ebd2_ALN (x26);TL3_NYE_Le75fbf40_ALN (x4);TL3_NYE_L81cfb5f5_ALN (x1);
Server 2 (rs4 metal): load / disk / tp_launch procs: 103.34, 100.35, 87.56|/dev/md2         28T  2.8T   26T  10% /mnt/l2|84|
  state: A inventory (done) B mount md0 RAID0 of 4 NVMe as /mnt/l2, packages C rsync code+data, venv D identity (JL2 202610=642/27,487.58; JN05W2 202610 598/25,943.82) E

## NEXT DEADLINES
- 19:00Z RA M7 cap-3 page; 20:30Z Step 2 engine rows (controls will not all finish: ENGINE ONLY rows); 21:00Z DS3_BRACKET_DD_BUILD.md (W-D10) + profit-line leave-one-out both worlds (W-JV) + base-mismatch size (W-RP): on time so far.
- 21:00Z quota switch: EV 4 (FLAT vs BOOK), JV 14 (T-JOINT-EXIT); server 2 ready for real jobs ~19:15Z (cap 16 ramp).
- 12:00Z 11-17: DS3_FLAT_VS_BOOK.md, DS3_JOINT_EXIT.md first table, DS3_REBUILD_S1.md first table.

## INBOX (last 5 received)
20261130_2232Z_Josh-knockout-cells-out-of-sample.md 20261130_2234Z_Josh-knockouts-oos-on-prior-blocks.md 20261130_2238Z_Josh-top-100-knockout-table.md 20261130_2240Z_Josh-top-100-trade-floor.md 20261130_2302Z_Josh-knockout-table-full-population.md
