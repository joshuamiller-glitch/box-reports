# Lines per time bucket for the early cut, all four sessions (EX-LON v1, research only)

**Plain answer: they do not hold beyond noise, so no pack is delivered; the multipliers are an option file only.** Method: the live dial line is multiplied by a factor m_b >= 1 in each time bucket (seconds since the fill: 0-30, 30-60, 60-300, later). On the trades BEFORE the cut the factors are chosen in time order as the smallest factor (grid 1.0 to 3.0, or "inf" = no fire in that bucket) at which the right share of the fires that fall in the bucket is at least the pooled right share R* of the shipped line over the same training trades (at least 15 fires with a defined right); then the factors are applied unchanged to the later window. The scores are stored out-of-fold scores (Asia h300s trainscores with the vote lines, London v1b, NY from EX-NYPM's live_p caches), so the later window is out-of-time for the lines but not for the models. "Asked / defined" on every row; right = cut_right (NY: right_row, defined only to about 2026-11-05, hence the NY test window 09-01..11-06).

| session | cut | R* (training pooled right) | factors for 0-30 / 30-60 / 60-300 / later s | test window | right shipped lines -> bucket lines | fires per 100 trades shipped -> bucket lines | fires asked / defined (bucket lines) |
|---|---|---|---|---|---|---|---|
| Asia h300s vote (LOW) | train < 2026-11-05 | 0.698 | 1.00 / 1.75 / 1.00 / 1.10 | from 2026-11-05 (325 trades) | 0.747 -> 0.753 | 56.0 -> 54.8 | 178 / 178 |
| Asia h300s vote (LOW) | train < 2026-06-15 | 0.683 | 1.00 / 1.75 / 1.00 / 1.10 | from 2026-06-15 (1681 trades) | 0.735 -> 0.740 | 46.0 -> 43.9 | 738 / 738 |
| London v1b | train < 2026-06-15 | 0.547 | 1.00 / 1.00 / 1.00 / 1.00 | from 2026-06-15 (684 trades) | 0.516 -> 0.516 | 9.2 -> 9.2 | 63 / 62 |
| NY AM LOW | train < 2026-09-01 | 0.813 | inf / 1.30 / 1.05 / 1.00 | from 2026-09-01 (606 trades) | 0.838 -> 0.848 | 10.6 -> 9.6 | 58 / 33 |
| NY PM LOW | train < 2026-09-01 | 0.711 | inf / 1.30 / 1.00 / 1.00 | from 2026-09-01 (266 trades) | 0.667 -> 0.675 | 19.9 -> 16.9 | 45 / 40 |

## By bucket on the later (never-seen) window: asked / defined, per 100 trades, right, shipped lines -> bucket lines

| session | bucket | shipped | bucket lines |
|---|---|---|---|
| Asia h300s vote (LOW) (train < 2026-11-05) | 0-30 s | 73 / 73, 22.5, 0.767 | 73 / 73, 22.5, 0.767 |
| Asia h300s vote (LOW) (train < 2026-11-05) | 30-60 s | 23 / 23, 7.1, 0.652 | 9 / 9, 2.8, 0.778 |
| Asia h300s vote (LOW) (train < 2026-11-05) | 60-300 s | 59 / 59, 18.2, 0.746 | 70 / 70, 21.5, 0.714 |
| Asia h300s vote (LOW) (train < 2026-11-05) | later | 27 / 27, 8.3, 0.778 | 26 / 26, 8.0, 0.808 |
| Asia h300s vote (LOW) (train < 2026-06-15) | 0-30 s | 238 / 238, 14.2, 0.739 | 238 / 238, 14.2, 0.739 |
| Asia h300s vote (LOW) (train < 2026-06-15) | 30-60 s | 65 / 65, 3.9, 0.738 | 22 / 22, 1.3, 0.727 |
| Asia h300s vote (LOW) (train < 2026-06-15) | 60-300 s | 209 / 209, 12.4, 0.742 | 245 / 245, 14.6, 0.739 |
| Asia h300s vote (LOW) (train < 2026-06-15) | later | 261 / 261, 15.5, 0.724 | 233 / 233, 13.9, 0.742 |
| London v1b (train < 2026-06-15) | 0-30 s | 0 / 0, 0.0, - | 0 / 0, 0.0, - |
| London v1b (train < 2026-06-15) | 30-60 s | 0 / 0, 0.0, - | 0 / 0, 0.0, - |
| London v1b (train < 2026-06-15) | 60-300 s | 0 / 0, 0.0, - | 0 / 0, 0.0, - |
| London v1b (train < 2026-06-15) | later | 63 / 62, 9.2, 0.516 | 63 / 62, 9.2, 0.516 |
| NY AM LOW (train < 2026-09-01) | 0-30 s | 4 / 2, 0.7, 1.000 | 0 / 0, 0.0, - |
| NY AM LOW (train < 2026-09-01) | 30-60 s | 9 / 4, 1.5, 0.750 | 0 / 0, 0.0, - |
| NY AM LOW (train < 2026-09-01) | 60-300 s | 28 / 19, 4.6, 0.842 | 34 / 20, 5.6, 0.850 |
| NY AM LOW (train < 2026-09-01) | later | 23 / 12, 3.8, 0.833 | 24 / 13, 4.0, 0.846 |
| NY PM LOW (train < 2026-09-01) | 0-30 s | 14 / 14, 5.3, 0.571 | 0 / 0, 0.0, - |
| NY PM LOW (train < 2026-09-01) | 30-60 s | 6 / 6, 2.3, 0.667 | 3 / 3, 1.1, 0.333 |
| NY PM LOW (train < 2026-09-01) | 60-300 s | 16 / 12, 6.0, 0.750 | 25 / 21, 9.4, 0.714 |
| NY PM LOW (train < 2026-09-01) | later | 17 / 16, 6.4, 0.688 | 17 / 16, 6.4, 0.688 |

## Reading

- Asia (h300s): the 0-30 s bucket already meets R* (0.70) and keeps factor 1.0; only 30-60 s (factor 1.75) and later (1.1) are tightened. On the never-seen windows the pooled right share moves 0.747 -> 0.753 (from 11-05; 182 fires) and 0.735 -> 0.740 (from 06-15; 773 fires) while the fires fall by 1 to 2 per 100 trades: a change inside the noise (one standard error about 0.03 to 0.04).
- London v1b: no first fire before 300 s, nothing to tighten (factors 1.0).
- NY AM: block 0-30 s, 30-60 s x1.3, 60-300 s x1.05: right 0.838 -> 0.848 on 37 -> 33 defined fires: no demonstrated gain.
- NY PM: the only bucket clearly below R* is 0-30 s (training right 0.495 on 111 defined fires; test 0.571 on 14); the rule blocks it and tightens 30-60 s x1.3: pooled training right 0.711 -> 0.763, but on the later window 0.667 -> 0.675 (48 -> 40 defined fires), and the 30-60 s bucket reads 0.333 on 3 fires after the change: not demonstrated. A simple 30-second minimum for the NY PM LOW dial is the supported part (the first 30 s are near a coin in training and test); that is a guard like the Asia 60-s one, not a new pack.
- No pack for any session: the gains are inside the noise on never-seen windows. Option file: bucket_lines_option_EXLON_v1.json (factors per session; apply as: a second counts as above only if score >= factor(bucket(t)) x the shipped line; factor inf = never in that bucket).

Files: /mnt/l2/l2vast/_work_exlon/BUCKET_LINES_RESULTS.json; script bucket_lines.py.
