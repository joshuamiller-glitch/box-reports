# STATUS_NOW (written 2026-11-29 00:15Z by status_now.py; judgment sections from STATUS_NOTES.md)

LATEST CORES.md LINE: 2026-11-29 00:15Z | box1: busy 99%, load1 103.84, workers 8, MemAvail 38 GB | server2: busy 100%, load1 102.51, workers 40, MemAvail 814 GB | pending box1-eligible 490944 / server2-eligible 23159 (shared queues count in both; unleased, not DONE) | serverA: busy 100%, load1 181.69, workers 105 (grid) + 99 (engine), 128 threads, MemAvail 935 GB | serverB: busy 100%, load1 172.50, workers 105 (grid) + 96 (engine), 128 threads, MemAvail 899 GB | serverC: busy 100%, load1 177.48, workers 1 (grid) + 139 (engine), 128 threads, MemAvail 1177 GB | serverD: busy 100%, load1 145.85, workers 1 (grid) + 145 (engine), 64 threads, MemAvail 1353 GB

## UTC TIME WRITTEN
2026-11-29 00:15Z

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
Server 1 (this box): MemAvail 36.9 GB; live reservations 6 (6 GB); workers 8, of which TP-adopted 6 (RSS 8.8 GB) vs others 2 (RSS 4.4 GB)
  caps: WORKER_CAP=24 LOAD_CAP=40 | load1/5/15: 104.65, 105.98, 106.13
  by tag: NYR quota 12 running 5 hungry True RSS 7.3 GB PSS 6.5 GB; NYE quota 16 running 1 hungry False RSS 1.5 GB PSS 1.4 GB; REST quota 0 running 2 hungry False RSS 4.4 GB PSS 4.3 GB
  cell-months finished last hour (DONE markers): 
  top running jobs: TL3_NYE_Le37561d1_ALNCT77m (x10);TL3_NYE_Le37561d1_ALNCT84m (x8);TL3_NYE_Le37561d1_ALNCT70m (x8);
Server 2 (rs4 metal): load / disk / tp_launch procs: 99.84, 100.95, 100.66|/dev/md2         28T  2.8T   26T  10% /mnt/l2|78|
  state: A inventory (done) B mount md0 RAID0 of 4 NVMe as /mnt/l2, packages C rsync code+data, venv D identity (JL2 202610=642/27,487.58; JN05W2 202610 598/25,943.82) E

## NEXT DEADLINES
- 19:00Z RA M7 cap-3 page; 20:30Z Step 2 engine rows (controls will not all finish: ENGINE ONLY rows); 21:00Z DS3_BRACKET_DD_BUILD.md (W-D10) + profit-line leave-one-out both worlds (W-JV) + base-mismatch size (W-RP): on time so far.
- 21:00Z quota switch: EV 4 (FLAT vs BOOK), JV 14 (T-JOINT-EXIT); server 2 ready for real jobs ~19:15Z (cap 16 ramp).
- 12:00Z 11-17: DS3_FLAT_VS_BOOK.md, DS3_JOINT_EXIT.md first table, DS3_REBUILD_S1.md first table.

## INBOX (last 5 received)
20261128_2313Z_Josh-IR-by-target-size.md 20261128_2318Z_Josh-IR-rank-by-income-per-drawdown.md 20261128_2321Z_Josh-IR-protection-on-ranked-books.md 20261128_2326Z_Josh-D8-mix-IR-vs-current-books.md 20261128_2325Z_Josh-IR-other-instruments-own-triggers.md
