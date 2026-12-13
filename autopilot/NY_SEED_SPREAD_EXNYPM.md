# NY seed-spread pass (EX-NYPM, 13 Dec 2026; relay SEED RULE): seeds 0 / 1 / 2, exact K10 rolling 2026 incl. Dec, LOW and MEDIUM gain; months+ ; last 8 weeks. kNN cells have no seed (deterministic) and are not listed.

| cell | LOW s0 / s1 / s2 | MEDIUM s0 / s1 / s2 | last8 LOW / MEDIUM (seed0) | verdict |
|---|---|---|---|---|
| NYPM tighten_pre -0.25R + tape classifier | 20927 / 15347 / 20927 | 47986 / 47986 / 47986 | 2862 / -30623 | positive in all 3 seeds |
| NYPM tighten_pre -0.5R + tape classifier | 10675 / 4755 / 4795 | 28983 / 28983 / 28983 | -20533 / -24498 | positive in all 3 seeds |
| NYPM tighten_pre -0.25R per-book classifier | 31826 / 31826 / 31826 | 30874 / 30874 / 30874 | -17925 / -33853 | positive in all 3 seeds |
| NYPM cut_half per-book classifier | 18334 / 18334 / 18334 | 4348 / 4348 / 4348 | -12995 / -13977 | positive in all 3 seeds |
| NYPM tighten_pre -0.5R per-book classifier | 13128 / 13128 / 13128 | 6755 / 6755 / 6755 | -21175 / -30403 | positive in all 3 seeds |
| NYAM tighten_post (team refit) | 1425 / 5155 / 5700 | 16605 / 11905 / 9425 | 300 / 1920 | positive in all 3 seeds |
| NYPM tighten_post (team refit) | 6770 / 4450 / 6530 | 730 / 5705 / 9645 | 0 / 0 | positive in all 3 seeds |
| NYAM tighten_pre -0.25R (team refit, v5) | -20285 / -6395 / 950 | -20195 / -10360 / 13305 | -10615 / -19415 | sign changes across seeds: single-seed rows not offered |
| NYPM cut_half (team refit, v5) | -2431 / -3783 / 2337 | 9387 / 2132 / 26425 | -13675 / -19770 | MEDIUM positive in all 3 seeds |

Notes (EX-NYPM):
- The per-book classifier cells are identical across seeds BY CONSTRUCTION: HistGradientBoosting uses its seed only for early stopping / subsampling, and the per-book groups have fewer than 10,000 rows with early stopping effectively off. Their seed spread is zero but the rows are one realisation; they stay leads (K15 replay: no seat). The tape classifiers (cut_half, -0.25R, -0.5R) use the seed through early stopping on the larger set and do spread: cut_half LOW +25.4k / +20.8k / +29.8k; -0.25R LOW +20.9k / +15.3k / +20.9k; -0.5R LOW +10.7k / +4.8k / +4.8k (MEDIUM does not move).
- Correction to my v4-to-v5 comparison: the refit of NYAM_tighten_pre_025 (2026 LOW -5.2k vs v4 -56.3k) and of NYPM_cut_half (team, LOW +9.3k vs -8.6k) were single-seed rows. With 3 seeds the NYAM tighten_pre_025 refit reads -20.3k / -6.4k / +1.0k at LOW and the NYPM cut_half team reads -2.4k / -3.8k / +2.3k at LOW: both read about nothing, so the "refit better" verdict for those two was seed luck and neither is offered. Both ship LOW / OFF as 'reads nothing' sets; the NYPM cut_half slot is taken in ny_v7 by the 3-seed tape classifier. The refits that hold: NYAM_take, NYAM_tighten_post, NYPM_tighten_post (positive at LOW and MEDIUM in all 3 seeds), and the take sets (see the take seed check).

Seed mechanics (EX-NYPM, checked after EX-GATE's replay): HistGradientBoosting uses its seed only through early stopping, which switches on above 10,000 training rows. The NYPM before-the-half rolling fits stay below that until the December fit, so the seeds are identical in every earlier month; the observed spread (e.g. tighten_pre -0.25R tape LOW +20.9k / +15.3k / +20.9k) comes from ONE December act. The 3-seed average therefore equals the single-seed flags at the act level (diff empty), and the replay of the single-seed file is the replay of the 3-seed file. The v7 FINAL fit (10,184 rows) is the one place where seeds and early stopping matter: it is built with early stopping off and fixed seeds 0, 1, 2.
