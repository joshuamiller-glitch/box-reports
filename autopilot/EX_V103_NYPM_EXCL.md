# EX_V103_NYPM_EXCL (EX-NYPM, 4 Dec 2026): NY PM rules with the deep windows excluded, and a NY PM-only week-block bootstrap

Method. WITH vs WITHOUT each rule as exact daily series (v102 = a; the without rows are the exact sets TL3_EXF_R390_LOO_NP_noDOW75_TG, TL3_EXN_RM_NP_noMF31_TG (NPA10 x2 off), TL3_EXF_R390_LOO_NP_noBONDskip_TG; NPA04 key pair = TL3_EXN_KA4J_ext15tr50_cut15r38_TG vs v102; NPA02 lots 2 = TL3_EXN_NPA02V_lots2_TG vs as built). Excluded days (65 of 1,157, removed from the series, DD / score on the remaining 1,092 days concatenated): all of Jan 2025, 2025-05-30, all of Aug 2025, 2026-03-24 and 03-25. Score = income / max DD. Whole book = Asia R182 EXG + London SN1_LO + NY AM R300 + the NY PM set; 'NY PM set only' = the NP set series alone. Bootstrap: 2,000 resamples of calendar WEEKS (Mon-Sun blocks, with replacement) of the NY PM-only series; the same resampled weeks for WITH and WITHOUT; P = share of resamples in which WITH has the lower max DD / the higher score. Code code/nypm/excl_boot.py (seed 20261204).

excluded days: 65 of 1157 (Jan 2025, 2025-05-30, Aug 2025, 2026-03-24..25); remaining history 1092 days

| rule (WITH vs WITHOUT) | scope | full history: DD with / without | score with / without | EXCLUDING the deep windows: DD with / without | score with / without | still helps outside (DD lower)? | bootstrap P(DD lower), P(score higher) (2000 week-block resamples of the NY PM-only series) |
|---|---|---|---|---|---|---|---|
| NP-DOW 0.75 target scale | whole book | 24.4k / 25.5k | 178.4 / 171.0 | 22.6k / 25.1k | 183.4 / 165.6 | YES |  |
| NP-DOW 0.75 target scale | NY PM set only | 41.4k / 41.5k | 20.1 / 20.2 | 28.9k / 29.6k | 28.6 / 28.2 | YES | 68% / 63% |
| NPA10 x2 pair (book with its plain key) on v102 | whole book | 24.4k / 24.7k | 178.4 / 174.5 | 22.6k / 24.0k | 183.4 / 170.7 | YES |  |
| NPA10 x2 pair (book with its plain key) on v102 | NY PM set only | 41.4k / 40.5k | 20.1 / 19.2 | 28.9k / 32.1k | 28.6 / 24.3 | YES | 44% / 66% |
| NPA04 x2 key pair (on v102 NP set) | whole book | 23.7k / 24.4k | 186.3 / 178.4 | 23.0k / 22.6k | 182.1 / 183.4 | no |  |
| NPA04 x2 key pair (on v102 NP set) | NY PM set only | 39.5k / 41.4k | 22.3 / 20.1 | 30.3k / 28.9k | 28.8 / 28.6 | no | 74% / 93% |
| BOND skip: with (v102) vs without | whole book | 24.4k / 24.4k | 178.4 / 178.7 | 22.6k / 24.0k | 183.4 / 172.9 | YES |  |
| BOND skip: with (v102) vs without | NY PM set only | 41.4k / 42.2k | 20.1 / 19.8 | 28.9k / 30.6k | 28.6 / 27.0 | YES | 60% / 54% |
| NPA02 lots 2 + key vs lots 4 as built | whole book | 23.7k / 24.4k | 181.5 / 178.4 | 23.7k / 22.6k | 172.7 / 183.4 | no |  |
| NPA02 lots 2 + key vs lots 4 as built | NY PM set only | 42.1k / 41.4k | 18.5 / 20.1 | 30.1k / 28.9k | 26.0 / 28.6 | no | 37% / 11% |

## Reading (plain)
- NP-DOW 0.75 helps outside the windows: whole-book DD 22.6k vs 25.1k without (-2.5k), score 183 vs 166; NY PM-only DD 28.9k vs 29.6k; bootstrap P(DD lower) 68%, P(score higher) 63%. It is not just the deep windows.
- NPA10 x2 (the pair of NPA10 with its plain key) helps outside the windows: whole-book DD 22.6k vs 24.0k, NY PM-only DD 28.9k vs 32.1k, score 28.6 vs 24.3; but bootstrap P(DD lower) is only 44% (it adds income more than it lowers DD: P(score higher) 66%). Value: income, partly DD.
- NPA04 x2 key pair does NOT lower DD outside the windows: whole-book DD 23.0k with vs 22.6k without; score 182 vs 183. Its in-sample DD gain (23.7k vs 24.4k) sits in the excluded windows. Its bootstrap on the NY PM-only series: P(DD lower) 74%, P(score higher) 93% - a real income add (P 93%), but the DD claim is not supported outside the windows.
- BOND skip helps outside the windows (22.6k vs 24.0k whole book) and on the NY PM series (28.9k vs 30.6k), bootstrap 60% / 54%: weak but consistent in direction (it fails the half-year knock-out, held-out DD 9/10).
- NPA02 lots 2 does not help outside the windows (whole-book DD 23.7k vs 22.6k as built; bootstrap 37% / 11%): the worst-week / DD gain of lots 2 lives inside the deep windows (consistent with the failed forward check).
- Placebo reading: of the five rules, DOW 0.75, NPA10, BOND skip pass 'helps outside the windows'; NPA04 pair (income yes, DD no) and NPA02 lots 2 (neither) do not.
