# EX_V105_DISCIPLINE - discipline screens on NY-FIB lots 2 -> 1 and NMA04 off, base v102c (INTERIM 2026-12-04)

Base v102c = +4,308k / DD 27.82k / ww -19.20k (R437). Variants replace the NY AM session only (exact R440 rows); code code/ex_fit/r446_discipline.py. Combos (row with NY-FIB 1 + NMA04 off, chop cap 3 on) and the ladder / bootstrap of the combo: sets TL3_EXF_R440_COMBO_FIB1_offNMA04_TG and TL3_EXF_R445_COMBO_L{2,3,5}_TG are QUEUED (not landed). The v102c ladder rows R441 are landing.

## Verdict (interim): NY-FIB 2 -> 1 is NOT validated as a DD cut; NMA04 off is the better-supported of the two
| screen | NY-FIB lots 1 | NMA04 off |
|---|---|---|
| (1) the 10 deepest v102c episodes: better / worse / same | 4 / 3 / 3 (per episode change in k: -2.1, -1.9, -8.5, 0, 0, -0.3, +2.2, +0.6, +0.7, 0). Most of the gain is the single episode 2026-02-15..24 (-8.5k); the deepest episode (2026-03-23..30, 27.8k) changes by only +0.2k total with one day +2.4k = 36% | 9 / 1 / 0 (-1.8, -0.6, -0.2, -0.1, +0.1, -0.8, -0.5, -3.5, -1.4, -0.7): broad, small gains in nine of ten; deepest episode: total +6.4k but one day = 44% |
| (2) windows excluded: DD v102c -> variant | all 27.8 -> 25.7; excluding the deepest episode 26.0 -> 24.8; excluding the deepest two 25.1 -> 24.8 (gain shrinks from 2.1k to 0.3k) | all 27.8 -> 26.0; excl 1: 26.0 -> 25.4; excl 2: 25.1 -> 25.2 (gain gone) |
| (2) week-block bootstrap P(DD lower than v102c), 3,000 resamples | 60% | 71% |
| (3) first-half fit (2023-09..2025-04-29, lowest DD at income >= 97%) read on the second half | picks lots 1: second-half DD 25.7k vs 27.8k, income 97.4% (passes) | picks ON (no change): the first half does not pick it; |
| (3) nested over the 10 splits | lots 1 picked in 3 of 10 splits, lots 2 in 7; mean test DD ratio 1.005 (no gain out of sample) | off picked in 10 of 10; mean test DD ratio 0.969 (-3.1%) |
| (4) placebo: exact -1 / -2 lot reductions of OTHER books on v102c (R397_RED rows, 12 rows on AS / LO / NP books) | dDD -1.74 ... +1.93k; none reaches -2.1k, two reach -1.7k (AS N0122 -1, NP-DOW -1: -1.8k): lots 1 = -2.14k is at the extreme of 13 draws (1 of 13); not a random-lot result, but the same size as the best of the others | NMA04 off -1.8k is comparable to the same extreme (not placebo-separated from NP-DOW -1 / N0122 -1) |
| (6) is NY-FIB's problem only 2025-11..2026-05? | NY-FIB (corrected events): 2025-11..2026-05 = 445 trades, win rate 76.6%, net +49k (8.2k per month) vs the rest 2,040 trades, win rate 73.4%, +297k (9.3k per month): the edge did NOT disappear in that stretch (win rate higher); the DD is a lots / clustering effect: three of the five deepest v102c episodes sit in that stretch (2025-12-08..10, 2026-02-15..24, 2026-03-23..30) and NY-FIB is in all of them at 2 lots | n/a |

Own-series H0..H4 of NY-FIB (its contribution to the stack, corrected events): 40 / 72 / 35 / 129 / -11k, knock-out passes.

## Reading
- NY-FIB lots 1: the gain is carried by one episode (2026-02-15..24, -8.5k) and vanishes when the two deepest episodes are excluded (DD gain 0.3k); nested picks lots 1 in 3 of 10 splits and gives no out-of-sample DD improvement (ratio 1.005); the first-half fit does pick 1; P(DD lower) 60%. Verdict: weak / single-episode, NOT validated; the 25.7k figure is the best-case reading. Josh's question stays: removing NY-FIB makes DD worse; reducing helps only in the sample's worst weeks.
- NMA04 off: nine of ten episodes better, nested picks it in 10 of 10 (ratio 0.969), bootstrap P 71%, but the gain is gone when the two deepest episodes are excluded, it costs -1.4% income, ww worsens (-20.6k), and the first-half fit does not pick it. Verdict: better supported than the NY-FIB cut, still not a validated cut (a NY AM breadth gain of about 3%).
- Placebo: a random one-lot cut of another book gives -1.7k at best; -2.1k is the extreme but not outside the spread of the others (-1.7k, -1.8k).
- Combos / ladder / bootstrap planning of the combined row: pending rows R440_COMBO / R445_COMBO_L*.
