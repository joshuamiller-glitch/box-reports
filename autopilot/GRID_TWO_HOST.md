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
