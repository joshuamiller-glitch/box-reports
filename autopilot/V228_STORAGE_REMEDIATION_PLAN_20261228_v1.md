# Storage remediation plan (the owner's 15:24Z section 8 and 15:31Z priority 1), 28 December 2026, 15:50Z. Research only. Nothing in this page is authorised by this page; no purchase, no deletion, no resize and no move has been made. The headings are the owner's, in his order. Sizes were read at 15:35Z with read-only commands (df, du); where a figure was not re-measured it says so.

FIRST LINE: the 24 remaining planted validation sets need about 0.8 GB of the RAM disk; it has 0.5 GB free: THEY CANNOT RUN until step A below (or a larger step) is authorised.

## 1. Current free space by volume
| Volume | Size | Free | Bar or floor | Status |
|---|---|---|---|---|
| Root volume | 439 GiB | 859 MB (100% used) | 1.5 GB bar | BELOW the bar |
| RAM disk (memory-backed, volatile) | 94 GiB | 511 MB (100% used) | 1.2 GiB stop line for state-engine builds; 0.3 GiB stop line for the blind runs | BELOW both |
| Large disk | 3.5 TiB | 7.6 GiB = 8.126 GB (100% used) | 8 GB floor | 0.126 GB ABOVE the floor |

## 2. Forecast time until work stops
Work that needs more than the free RAM disk has ALREADY stopped: the 24 planted validation sets (about 0.8 GB), the new action-space planted sets (design in progress; the same order of size) and any state-engine build (stop line 1.2 GiB). Compact analyses (a few MB each, about 20 files an hour in the last 12 hours) continue: at that rate the 0.5 GB of free RAM disk lasts roughly 8 to 16 hours (an estimate: it has been flat at 0.5 GB for about 5 hours because analysts compress what they write). The root volume is not being filled quickly (dashboards and logs are under 1 MB an hour) but it is below its bar; the large disk has 0.126 GB of headroom above the owner's floor and is not written to. The RAM disk is volatile: a restart of the machine would lose everything on it that has not been copied.

## 3. Exact recoverable space
By step, on the volume named, from this programme's own files unless stated (sizes read at 15:35Z):
- Root volume: the package download cache, 1.79 GiB (regenerable by download); this session's scratch folder, 4.32 GiB (builders, published-copy duplicates of dashboards, tool outputs; the published copies and hashes exist elsewhere); the session transcripts, 4.26 GiB (not offered for removal: they are the programme's record); the mirror sync folder, 1.145 GiB today (the mirror repository's pack files were measured at 11.8 GB earlier in the day: not re-measured: the repack is the owner's decision).
- RAM disk (this programme's folders): two folders of the earlier blind-recovery runs, 3.68 GiB and 2.53 GiB (6.2 GiB); two runner folders, 1.27 GiB and 0.81 GiB (their per-row outputs are xz-compressed with logged content hashes); the analysts' working folders, 14.1 GiB in all (the largest: 3.54, 2.93, 2.76, 1.80, 1.31, 0.95 GiB). Folders that are NOT shown to be this programme's (same machine user; owner unconfirmed): 33.9, 11.4, 7.0, 2.8, 2.5, 1.4, 1.4, 1.25, 1.0 and 0.9 GiB: NOT offered for any step.
- Large disk: nothing offered; it is the destination of verified moves only.

## 4. Exact files eligible for removal (none is removed; this is a list for the owner to accept or reject)
1. The package download cache on the root volume (1.79 GiB).
2. The two earlier blind-recovery case folders on the RAM disk (3.68 GiB and 2.53 GiB): the 84-case and 120-case experiments; their frozen designs, result tables and sealed keys are small and logged; the case folders themselves hold the generated cases.
3. Superseded duplicates inside this session's scratch folder (dashboard build copies; the published dashboards and their hashes are in the mirror folder).
Nothing else is offered. Moving instead of removing: the runner folders (2.1 GiB) and some analyst folders can be MOVED to the large disk with hash verification if the floor is lowered (step A).

## 5. Regeneration or verified backup status
1 (pip cache): regenerable by download; no backup needed. 2 (case folders): NOT backed up; regenerable only by re-running the blind experiments (hours of runner time; the designs and keys are preserved); their result tables and the hashes of their outputs are logged and paged; the generated cases themselves are not independently verified elsewhere. 3 (scratch duplicates): the published copies are hash-identical to the sources (verified at each publication). The runner folders: per-row outputs have logged content hashes; regenerable by re-running the frozen pipeline (about 5 minutes per set). The analysts' folders: some contents were verified-moved to the large disk earlier (manifests with hashes); the rest is not backed up.

## 6. Recommended permanent storage expansion (a recommendation only; no order placed)
All three volumes are 100% used and the working store is memory-backed (volatile). Recommend ONE additional persistent volume (a fast SSD volume) of 1 TB, mounted for this programme's working data only, to hold what now lives on the RAM disk (the analysts' folders, 14 GiB; the planted-set sets and the validation ladders, about 7 GiB now and the same again for the action-space sets; the stored portfolio dataset and ledgers, 0.12 GiB; the case folders, 6.2 GiB) with room for four times that growth, plus verified backups of the sealed keys and result tables. Why 1 TB: the working set is about 35 GiB today; the next phases (action-space planted sets, the agreement study, the E4 build) add under 50 GiB; the rest is headroom so that the 8 GB floor on the large disk and the 1.5 GB bar on the root volume are never again the limiting resource. It would replace the RAM disk as the working store; nothing on the large disk or the root volume would be touched.

## 7. Exact owner authorization required (the literal sentences to paste; smallest first; nothing is authorised until the owner pastes them)
A. "I authorise the research programme to lower the large-disk free-space floor from 8 GB to 6.5 GB, for verified moves only (copy, compare the hashes, remove the source only after they match) of files the programme itself created from the RAM disk to the large disk, up to 1.5 GB in total." Frees about 1.5 GiB of RAM disk (to about 2.0 GiB free: above the 1.2 GiB stop line); touches only the programme's own files; reversible (copy back); unblocks the 24 planted sets and the action-space builds.
B. "I authorise deleting the package download cache on the root volume (about 1.8 GiB); it can be downloaded again." Frees 1.8 GiB (root to about 2.6 GB free: above the 1.5 GB bar); touches nothing but the cache; reversible by download; unblocks nothing in research but removes the root-volume warning.
C. "I authorise deleting the two earlier blind-recovery case folders on the RAM disk (about 6.2 GiB), provided their designs, result tables and sealed keys have first been copied to the large disk and hash-verified (a few MB)." Frees 6.2 GiB of RAM disk; not reversible except by re-running those experiments; unblocks all planned planted-set builds at once.
D. (Recommendation, not an order) "I will arrange one additional persistent volume of 1 TB for this programme's working data." Nothing is purchased or resized by the research programme.
Recommended order: A first (smallest; reversible; unblocks the validation), then B, then C only if more room is needed.
