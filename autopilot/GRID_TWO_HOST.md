# GRID ON TWO HOSTS (box1 + serverC), W-OPS, 10 Dec 2026

## Who runs which rows (exactly once)
- Rows = bar rows (bars dirs) seen by gloop (`rows_available`, GL_MANIFEST=1). Box1 sees 495, serverC 469 (26 box1-only rows: 15 of them would have fallen into serverC's crc32 part, serverC has no bars for them).
- Rule: a row is owned by **serverC** iff crc32(row) % 8 in {3,4,5,6,7} AND the row exists on serverC (284 rows, list `/mnt/l2/l2vast/_grid/rows_owned_by_C.txt`); every other row (211) is owned by **box1** (box1 runs with GL_ROWS_EXCLUDE = that list, PART empty; serverC runs GL_PART=3,4,5,6,7/8).
- Proof (10 Dec 02:45Z): box1 rows 211 + serverC rows 284 = 495 = union of both hosts' row lists; overlap 0; uncovered 0; serverC-owned rows missing on serverC 0.
- Module list: both hosts now accept the same 147 modules (identical `module` lists, checked with rows_dump). Cause of the earlier 131 vs 147: box1's accepted.json held 16 stale REJECT entries (stored under load / a transient error; check_trigger returns 0 for them now; "SLOW" is only a warning). The 16 entries were removed from box1's accepted.json and re-checked. The trigger code is byte-identical on both hosts (only the grid path strings differ in the serverC copy).
- serverC's res/ started as a full copy of box1's res/ (35.4 GB, 84,395 / 84,439 files), so finished (row, module, tag) jobs are not repeated.

## Where things live
- box1: code `code/th_grid`, res `/mnt/l2/l2vast/_grid/res`, scoring out `/mnt/l2/l2vast/_grid/out`, loops via `code/th_gridops/launch_all.sh`.
- serverC: everything under `/mnt/l2/l2vast/_grid_c/` (own code copy with the grid path patched; own `res/`, `out/`, `logs/`, `_deliver/`, isolated `outputs/autopilot/`).

## Scoring
- Each host scores ITS OWN res store (gscore / gtop via gcycle.py): box1 `nice 8`, serverC `nice 5`, started from the host's own code copy. The 35 GB res is never copied back.
- serverC's scored outputs (small CSV/JSON in `_grid_c/out`) are pulled by `code/th_gridops/grid_merge.py` (rsync of `*top20*.csv`, `*info*.json` only).

## Merge (built once, documented)
`python3 -I code/th_gridops/grid_merge.py` on box1: for each pass (p1, p2) and session, take box1's top20 rows whose `row` is NOT in rows_owned_by_C.txt, serverC's top20 rows whose `row` IS in it, drop duplicates on (row, trigger, params, bracket, mode), rank by cell_pctile desc then L6M_pts desc, keep 20. Output: `/mnt/l2/l2vast/_grid/out/merged/<pre>top20_<Session>.csv` and `autopilot/GRID_TOP_MERGED.md`. Limitation: each host's top-20 is a top-20 of its own scored table, so a row's rank is by the score table of the host that owns it; null-calibration percentiles (cell_pctile) come from the host that scored the cell.

## Relaunch commands (gloop is NOT in the supervisor watch list: relaunch by hand)
- box1: `touch <tmp>`; stop gloop by explicit pid and the orphan gjob2 workers; `PART= EXCL=/mnt/l2/l2vast/_grid/rows_owned_by_C.txt W1=18 W2=4 W12=2 W35=1 setsid nohup bash code/th_gridops/launch_all.sh`; `python3 code/th_night/supervise.py --record`; `rm <tmp>`.
- serverC: `PART=3,4,5,6,7/8 W1=40 W2=12 W12=10 W35=8 bash /mnt/l2/l2vast/_grid_c/launch_c.sh` (nice 6 / 8 / 10 / 12; engine rows keep nice 0). Scoring: `cd /mnt/l2/l2vast/_grid_c/outputs; setsid nohup nice -n 5 .venv python3 -I code/th_grid/gcycle.py`.
- Disk guard on box1: `code/th_gridops/disk_guard_grid.sh` (touches `_grid/STOP` below 10 GB free). Rate log: `code/th_gridops/grid_rate_log.sh` -> <tmp>

## Re-score of the 10 sets on 202611 (see W_OPS_RESCORE_RESULT_202611.txt)
Identical to the 22 Nov numbers on the corrected tape. NOT proven whether the defects did not touch these entries / exits, or the old run already read the same days.

## UPDATE 10 Dec 03:11Z (lead decision: move the bulk to serverC)
- The 26 box1-only bar rows (2,260 files, 1,023 MB incl. feat_c / feat_d) were copied ADD-ONLY (rsync --ignore-existing, count and size verified equal) into serverC /mnt/l2/l2vast/_bars (the grid code reads bars from that fixed path; no existing dir was touched). box1's res (new files since the first copy) was synced to serverC with --ignore-existing.
- NEW SPLIT: box1 owns 92 rows (list _grid/rows_owned_by_box1.txt: the smallest-bar rows among box1's original rows, 17.3% of the 43,383 remaining p1real jobs), serverC owns the other 403 (_grid/rows_owned_by_C.txt, copy in _grid_c). Proof: both hosts list 495 rows and the same 147 modules; box1-owned 92 + C-owned 403 = 495, overlap 0, uncovered 0, none missing on its owner. (Old C list: rows_owned_by_C.txt.old_0245.)
- Workers: serverC 62 real p1 (nice 6) + 12 pass 2 (nice 8) + 12 null 1-2 (nice 10) + 10 null 3-5 (nice 12) = 96; box1 10 + 2 + 1 + 1 = 14 (box1 load must stay < 40).
- serverC relaunch: `PART= EXCL=/mnt/l2/l2vast/_grid_c/rows_owned_by_box1.txt W1=62 W2=12 W12=12 W35=10 bash /mnt/l2/l2vast/_grid_c/launch_c.sh`; box1 relaunch: `PART= EXCL=/mnt/l2/l2vast/_grid/rows_owned_by_C.txt W1=10 W2=2 W12=1 W35=1 bash code/th_gridops/launch_all.sh` (supervisor procedure as above).
- Merge cron on box1: 12,42 * * * * nice 10 flock grid_merge.py (log <tmp>); crontab backup autopilot/crontab.bak_wops_0312.

## UPDATE 10 Dec 04:10Z (lead order after /mnt/l2 on box1 hit 100%): serverC is the ONLY grid host
- Cause: box1's grid cache (_grid/cache, 47,713 trig_*.npz, 36.8 GB) filled the lead disk; the lead deleted that regenerable cache (autopilot/freed_lead_20261210.txt). box1 grid stays OFF (STOP file present: do not remove); no grid process runs on box1.
- Split now: serverC owns ALL 495 rows (rows_owned_by_C.txt = 495 rows, rows_owned_by_box1.txt empty): 495 of 495, overlap 0, uncovered 0. box1's finished results were synced to serverC (res, --ignore-existing). serverC relaunch: `PART= W1=62 W2=12 W12=12 W35=10 bash /mnt/l2/l2vast/_grid_c/launch_c.sh` (no exclusion; stop the old loops by explicit pid first, separate ssh calls).
- grid_merge.py (cron 12,42 on box1) now only contributes serverC tables.
- Disk guard v2 (code/th_gridops/disk_guard_grid.sh, every 30 s): touches _grid/STOP if free < 40 GB, or the cache grows > 3 GB in 90 s, or cache > 20 GB; it never deletes and never removes STOP.
- serverC 0-results incident (02:41-04:00Z): the isolated serverC autopilot/ folder I made lacked BAR_SLIPPAGE_TABLE.csv (gjob2 reads it per row after loading the bars): every job read its bars (48 GB read per worker) and then failed without writing a result. Fixed by copying the 20 autopilot files the grid code references into _grid_c/outputs/autopilot; results landed again from 04:00Z.

## UPDATE 10 Dec 05:56Z (lead decision: cap the engine on serverC, grid gets about 38 threads)
- ENGINE CAP KNOB: `/mnt/l2/l2vast/_s3_C/CAP.txt` (one number = max concurrent engine workers dispatched to serverC; read live by s3_dispatch every cycle, no restart). Set 140 -> 90 at 05:55Z (backup `CAP.txt.bak_wops_0600`). Running engine jobs are not killed; the dispatcher just launches no new ones until fewer than 90 run. RAISE: `echo 120 > /mnt/l2/l2vast/_s3_C/CAP.txt` (more engine, less grid); LOWER: `echo 70 > ...` (more grid). Watch: `ssh serverC uptime`, grid rate in <tmp> engine rows in /mnt/l2/l2vast/_fwd1207 and _s3_C/dispatch.log. (slot_heal / guard warnings 'engine slots below cap' compare against this file.)
- serverC grid workers 96 -> 40 (24 real p1 nice 6, 6 pass 2 nice 8, 6 null 1-2 nice 10, 4 null 3-5 nice 12): `PART= W1=24 W2=6 W12=6 W35=4 bash /mnt/l2/l2vast/_grid_c/launch_c.sh` after stopping the old loops by explicit pid.
- State writers now atomic (tmp + rename): lx_prog.py, ny_ladder.py, asia_ladder.py, th_dedup/replace_only_park.py (backups *.bak_wops_0600).
