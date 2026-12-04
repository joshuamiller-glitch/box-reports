# EX_V106_BEST24 - discipline on the best-of-24 joint row and the V3B16 key change (v102c, 2026-12-04)

**FIRST LINE: by gate, the best-of-24 row (NY AM triple off + BOND skip ON + NPA04 plain + V3B16 x2) PASSES held-out (10 / 10), luck (29 / 30) and equal-DD WF (67 / 69 / 85%), but the part that comes from V3B16 x2 FAILS the one-day screen and the first-half / nested selection: the validated component is NPA04 plain (held-out 9 / 9, WF 69 / 88 / 100, first-half fit and nested pick it in 10 of 10 splits), not the V3B16 reduction. The V3B16 key change G50 / 75 + cut15 R0.5 alone FAILS held-out (4 / 10) and WF (49%); with NPA04 plain it passes (held-out 9 / 9, luck 30, WF 64 / 73 / 92%), and its DD benefit again rests on one day.**
Base v102c = +4,308k / DD 27.82k / ww -19.20k / wd -23.64k. All rows exact (sessions summed). Code code/ex_fit/r460_best24.py.

| row | income % | DD k | ww k | wd k | 10 deepest episodes b / w / s | bootstrap P(DD lower) | held-out | luck | WF all / L26 / L13 |
|---|---|---|---|---|---|---|---|---|---|
| V3B16 x2 + NPA04 plain (best of 24) | 99.9 | 25.89 | -19.15 | -22.65 | 10 / 0 / 0 | 77% | 10 / 10 | 29 | 67 / 69 / 85 |
| V3B16 x2 alone | 98.7 | 26.26 | -20.16 | -23.64 | 7 / 1 / 2 | 60% | 6 / 7 | 29 | 51 / 58 / 85 |
| V3B16 G50 / 75 + cut15 alone (x3) | 99.7 | 26.03 | -18.03 | -23.64 | 3 / 0 / 7 | 42% | 4 / 10 | 30 | 49 / 62 / 85 |
| NPA04 plain alone | 101.1 | 26.79 | -18.18 | -22.65 | 8 / 2 / 0 | 72% | 9 / 9 | 24 | 69 / 88 / 100 |
| V3B16 G50 / 75 + cut15 + NPA04 plain | 100.9 | 25.89 | -17.02 | -22.65 | 8 / 2 / 0 | 72% | 9 / 9 | 30 | 64 / 73 / 92 |
| V3B16 x2 + G50 / 75 + cut15 (R459 rows) | queued | | | | | | | | |

## (1) single day / episode breadth
- The best row is better in all 10 of the deepest v102c episodes and has P(DD lower) 77%: broad. But its gain is two parts. NPA04 plain alone gives 26.79k (-1.0k, 8 better / 2 worse); V3B16 x3 -> x2 adds the rest (25.89k, -0.9k more). With the single day 2026-03-25 set to its v102c value the best row's DD is 26.53k (against 25.89k): about 0.6k of the V3B16 part depends on that one day; V3B16 x2 alone falls from 26.26k to 27.44k (v102c 27.82k): 1.2k of its 1.6k gain is that one day. The sign flip of EX_V106 section C is the same day.
- Day deltas of the V3B16 x3 -> x2 change: many +/-1.2k days spread through 2024-2026 (a lot reduction is a proportional trade scaling), so the row is not a single-day artefact as a whole; the DD effect is concentrated on 2026-03-24..26 (+2.5k, -3.6k, -2.4k at x3).
## (2) windows excluded
All: DD v102c 27.8k -> best row 25.9k; excluding the deepest episode: 26.0k -> 25.9k (gain 0.1k); excluding the deepest two: 25.1k -> 24.3k (0.8k): the gain is mostly in the deepest episode.
## (3) placebo (same additive structure: a one- / two-lot reduction of ANOTHER Asia / London book + NPA04 plain)
dDD vs v102c: N0122 -1 lot -1.93k (100.7%), MX16 -2 -1.41k, LNA03 -2 -1.37k, MX16 -1 -1.03k, LNA03 -1 -1.03k, V2 -1 -0.07k, V2 -2 +0.90k, LNC08 -1 +0.30k. The best row's -1.93k is matched by one of eight random-book moves (N0122 -1): not outside the placebo (1 of 8 reach it). Caveat: eight draws only; not a full best-of-24 random grid (that needs exact rows for every random move).
## (4) first-half forward / nested over the grid V3B16 {off, x1, x2, x3} x NPA04 {off, plain}
Fit on 2023-09..2025-04-29 (lowest DD at income >= 97%): picks V3B16 x3 + NPA04 plain (not x2): first half DD 23.9k (v102c 24.4k), second half DD 26.8k vs 27.8k at income 101.5%: PASS for NPA04 plain, the V3B16 reduction is not picked. Nested over 10 splits: picks (off, plain) six times, (x3, plain) four times, never x2; NPA04 plain in 10 of 10; mean test DD ratio 0.978. So the data select NPA04 plain, and a V3B16 cut only as "off" in training: x2 is not selected out of sample.
## (6) knock-out of the V3B16 own series (set minus V3B16 off), H0..H4 k, both boundaries (H0 from 05-01 / 04-30)
x3 as built: 13 / 44 / 23 / 22 / 13 and 20 / 41 / 18 / 20 / 15: PASS; x2: 7 / 27 / 13 / 12 / 7 and 12 / 24 / 10 / 11 / 8: PASS; x1: 6 / 17 / 10 / 10 / 6 and 8 / 17 / 8 / 9 / 7: PASS; x3 with G50 / 75 + cut15: 19 / 36 / 21 / 15 / 13 and 22 / 36 / 18 / 12 / 15: PASS. V3B16 earns in every half-year at every lot level and key: reducing it is a pure income give-up for a one-day DD effect.

## Pass / fail by gate
| change | held-out | luck | WF 58% | nested / first-half | one-day / episode | placebo | verdict |
|---|---|---|---|---|---|---|---|
| best-of-24 row (V3B16 x2 + NPA04 plain) | pass 10 / 10 | pass 29 | pass 67% | V3B16 x2 not picked (NPA04 plain picked 10 / 10) | V3B16 part is one day (2026-03-25) | 1 of 8 random moves matches | PASS as a row; the V3B16 x2 element FAILS; NPA04 plain is the validated part |
| V3B16 key G50 / 75 + cut15 alone | fail 4 / 10 | pass 30 | fail 49% | n/a | 3 better / 0 worse / 7 same: one day (DD 26.03k = the off level) | | FAIL alone |
| key G50 / 75 + cut15 + NPA04 plain | pass 9 / 9 | pass 30 | pass 64% | NPA04 picked | key's extra DD (-0.9k vs NPA04 alone) is the same day | | PASS by gates; cost-free protection (income 100.9%, ww -17.0k); DD benefit not independent of NPA04 plain and one day |
The relay can change a key more easily than lots: G50 / 75 + cut15 on V3B16 costs 0.3-0.4% income and does not worsen any gate, and with NPA04 plain gives the best ww of the table (-17.0k); its DD benefit stays an episode effect.
