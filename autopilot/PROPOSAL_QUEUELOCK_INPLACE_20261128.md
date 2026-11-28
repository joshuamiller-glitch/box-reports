# Proposal (W-GRIDOPS 2026-11-28 19:4xZ, LEAD order): close the os.replace vs file-flock append race (NOT applied to engine-side code)

## Race
Appenders of the gating queue files (barefit_run.py GATING=nyam|asia, W-LAYERS2 followers, other agents) do `open(q,'a'); flock(LOCK_EX)` on the queue FILE. Rewriters take only the `ql_<TAG>` locks + `<dir>/.pend_lock` (th_s3/queuelock.Locks) and replace the file with `os.replace(tmp, q)`. The two locks never exclude each other: rows appended between a rewriter's read and its replace are lost; an appender that opened the old inode before the replace writes to the unlinked file.

## Rewriters found (grep of code/ for os.replace/os.rename + queue file names; 82 candidate scripts scanned, those that touch the gating/fade/tail files listed)
| script | owner area | file(s) | status |
|---|---|---|---|
| th_s3/queuelock.py `drop()` (called by s3_pull.py / s2_pull.py `drop_line` for EVERY pulled row) | engine side | the row's queue file (gating files included) | DIFF BELOW, not applied |
| th_dynexit/park_proof.py, park_nofeed.py, queue_nyas_first_wdynh.py | dynexit | pending_nyam_gating.txt | same pattern: replace the tmp+os.replace pair by qsafe.rewrite (not applied) |
| th_planas/park_superseded.py | planas | queue Q | same |
| lead_watchdog/park_non2lot.py (cron */5, globs _split/pending_*.txt) | W-GRIDOPS | gating files | PATCHED 19:3xZ (backup .bak_20261128_1935) |
| lead_watchdog/prune_sources.py (cron */10) | W-GRIDOPS | _brkt pending_step2*/item6/item7 | PATCHED (backup .bak_20261128_1935) |
Other os.replace users in the 82 (ny_mix3, ny_park*, ny_build, brkt_*, p2_*, ...) write other files (pending_l, pending_r5, pending_mix3, ...) whose appenders use append_queue under the SAME ql tag lock: consistent, not verified one by one.

## New helper (applied): lead_watchdog/qsafe.py
rewrite(path, fn): ql locks, then flock(LOCK_EX) on the file itself ('r+') for the whole read-compute-write; new content written IN PLACE: os.pwrite(offset 0) then ftruncate (same inode; a reader never sees an empty file). Test: 150 rewrites while a thread appends with flock: 66 appended, 0 lost, inode unchanged.

## Diff proposed for th_s3/queuelock.py (engine-side scheduler code: needs the lead's word)
```
-def drop(q, s, m, paths=None):
-    with Locks(paths if paths is not None else lock_paths(q)):
-        L = open(q).read().split('\n'); tmp = q + '.s2tmp'
-        open(tmp, 'w').write('\n'.join(x for x in L if x.split() != [s, m])); os.replace(tmp, q)
+def drop(q, s, m, paths=None):
+    with Locks(paths if paths is not None else lock_paths(q)):
+        with open(q, 'r+') as g:
+            fcntl.flock(g, fcntl.LOCK_EX)           # same lock the appenders take on the file itself
+            L = g.read().split('\n'); new = [x for x in L if x.split() != [s, m]]
+            if len(new) != len(L):
+                data = '\n'.join(new).encode(); os.pwrite(g.fileno(), data, 0); os.ftruncate(g.fileno(), len(data))   # in place, same inode
+            fcntl.flock(g, fcntl.LOCK_UN)
```
Risk: the pullers drop each pulled row (one rewrite per row): the in-place write keeps the same cost as now (one full-file write); readers (dispatchers) may see a short-lived mix of new prefix and old tail (rows duplicated, never lost: a lease blocks the duplicate). Test plan: toy queue + 100 rows dropped by 4 threads while 2 threads append with flock; expect 0 lost; then apply in a quiet window with the pullers restarted by explicit pid.
