# STATUS_NOW (written 2026-12-04 04:15Z by status_now.py; judgment sections from STATUS_NOTES.md)

LATEST CORES.md LINE: 2026-12-04 04:15Z | box1: busy 80%, load1 26.15, workers 19, MemAvail 149 GB | server2: busy 99%, load1 95.88, workers 44, MemAvail 630 GB | pending box1-eligible 5516 / server2-eligible 6815 (shared queues count in both; unleased, not DONE) | serverA: busy 100%, load1 174.63, workers 105 (grid) + 95 (engine), 128 threads, MemAvail 932 GB | serverB: busy 100%, load1 184.15, workers 105 (grid) + 101 (engine), 128 threads, MemAvail 882 GB | serverC: busy 100%, load1 253.28, workers 1 (grid) + 137 (engine), 128 threads, MemAvail 1307 GB | serverD: busy 100%, load1 147.29, workers 1 (grid) + 147 (engine), 64 threads, MemAvail 1355 GB

## UTC TIME WRITTEN
2026-12-04 04:15Z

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
Server 1 (this box): MemAvail 148.1 GB; live reservations 5 (5 GB); workers 19, of which TP-adopted 19 (RSS 32.5 GB) vs others 0 (RSS 0.0 GB)
  caps: WORKER_CAP=24 LOAD_CAP=40 | load1/5/15: 26.15, 26.77, 27.07
  by tag: NYE quota 16 running 1 hungry False RSS 1.7 GB PSS 1.5 GB; TOOLS quota 0 running 18 hungry False RSS 30.9 GB PSS 28.2 G
  cell-months finished last hour (DONE markers): 
  top running jobs: TL3_HF_G326 (x16);TL3_HF_G325 (x8);TL3_HF_G317 (x6);
Server 2 (rs4 metal): load / disk / tp_launch procs: 95.73, 94.45, 94.36|/dev/md2         28T  2.9T   26T  11% /mnt/l2|80|
  state: A inventory (done) B mount md0 RAID0 of 4 NVMe as /mnt/l2, packages C rsync code+data, venv D identity (JL2 202610=642/27,487.58; JN05W2 202610 598/25,943.82) E

## NEXT DEADLINES
- 19:00Z RA M7 cap-3 page; 20:30Z Step 2 engine rows (controls will not all finish: ENGINE ONLY rows); 21:00Z DS3_BRACKET_DD_BUILD.md (W-D10) + profit-line leave-one-out both worlds (W-JV) + base-mismatch size (W-RP): on time so far.
- 21:00Z quota switch: EV 4 (FLAT vs BOOK), JV 14 (T-JOINT-EXIT); server 2 ready for real jobs ~19:15Z (cap 16 ramp).
- 12:00Z 11-17: DS3_FLAT_VS_BOOK.md, DS3_JOINT_EXIT.md first table, DS3_REBUILD_S1.md first table.

## INBOX (last 5 received)
20261204_0055Z_Josh-v98-two-NYPM-rules-coded-checks.md 20261204_0130Z_Josh-v99-LNJ18-NPA10-coded-checks.md 20261204_0205Z_Josh-v100-chop-rule-coded-next.md 20261204_0320Z_Josh-NPA04-NPC04-packs-missing-trigger-source.md 20261204_0435Z_Josh-v103-NPA04-coded-off-next-work.md
- lead 04:13Z INBOX 20261204_0435Z_Josh-v103-NPA04-coded-off-next-work.md received (auto-ack by inbox_watch.sh; the lead reads it next and logs the action)
- 04:13Z INBOX ack 04:35Z order (v103 = v102 + NPA04 x2 coded but OFF (Josh decides) with the key pair target 37.5 / stop 25, trail 1.0 R armed at 50% of target
