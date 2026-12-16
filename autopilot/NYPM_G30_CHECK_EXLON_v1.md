# NY PM LOW, 30-second minimum guard: the same check as Asia g60 (EX-LON v1, research only)

Guard rule: a second counts as above the line only if t >= 30 (earliest fire t = 34 at K = 5); same live committee odds (EX-NYPM's stored out-of-fold live_p), same LOW line (NY PM 0.339), K = 5 consecutive seconds, first fire per trade. Rows: no guard, 30 s, 60 s (for comparison). "Asked / defined" on every row (defined = cut_right defined; in the NY tables it is defined only to about 2026-11-05, so the middle window stops at 11-06). Per 100 = per 100 trades of the window.

| session | guard | window | fires asked / defined | per 100 trades | right | median first-fire second |
|---|---|---|---|---|---|---|
| NY PM LOW | 0 s | since 2026-06-10 (last six months) | 149 / 125 | 22.3 | 0.664 | 120 |
| NY PM LOW | 0 s | since 2026-06-10, to 2026-11-06 (right defined) | 118 / 99 | 20.1 | 0.657 | 142 |
| NY PM LOW | 0 s | all history | 571 / 458 | 16.1 | 0.705 | 141 |
| NY PM LOW | 30 s | since 2026-06-10 (last six months) | 134 / 111 | 20.1 | 0.703 | 162 |
| NY PM LOW | 30 s | since 2026-06-10, to 2026-11-06 (right defined) | 105 / 86 | 17.9 | 0.698 | 189 |
| NY PM LOW | 30 s | all history | 515 / 410 | 14.5 | 0.744 | 192 |
| NY PM LOW | 60 s | since 2026-06-10 (last six months) | 122 / 100 | 18.3 | 0.740 | 194 |
| NY PM LOW | 60 s | since 2026-06-10, to 2026-11-06 (right defined) | 97 / 79 | 16.5 | 0.734 | 208 |
| NY PM LOW | 60 s | all history | 481 / 380 | 13.6 | 0.755 | 221 |

**Plain answer.** On the last six months the 30-second guard takes NY PM LOW from 22.3 to 20.1 fires per 100 trades (149 to 134 asked; 125 to 111 defined) and the right share from 0.664 to 0.703 (+0.04); the same on the window where the right is defined (0.657 to 0.698) and on all history (0.705 to 0.744, 571 to 515 asked). A 60-second guard goes on to 0.740. The right share rises because the fires removed (the first 30 s) were the weakest; with 14 to 40 fires per bucket the difference of 0.04 is about one standard error (0.05) of one window, but it points the same way in all three windows and in the earlier bucket table (0-30 s right 0.495 in training). The guard costs about 2 fires per 100 trades (10 % of the fires). Same check for NY AM LOW for orientation: no guard 0.792 (154 defined), 30 s 0.797, 60 s 0.803: no effect.

Not checked: the guard in R (see EARLY_CUT_R_BY_BUCKET_EXLON_v1.md: the cut is R-neutral to slightly negative in NY PM: -1.35 R per 100 trades, of which the first 30 s are -0.45 R per 100 trades); live scorer rule: one line, t >= 30.

Files: /mnt/l2/l2vast/_work_exlon/NY_G30_CHECK.csv; script nypm_g30.py.
