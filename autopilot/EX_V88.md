# EX_V88 (EX-FIT, 3 Dec 2026; order 1405Z; research only)

**FIRST LINE: v88 as built is WORSE than the weights-down row alone on drawdown (DD 35.9k vs 30.9k) though it earns +652k more (+4,425k vs +3,773k); score is level (123.4 vs 122.2). The ONE change that gives the best row: take NME03 x2 and NMC10 x2 OUT of v88 (keep NYC27 and the weights-down): weights-down + NYC27 x3 = +3,974k (income >= v84) / DD 29.9k / score 133.1, nested 10/10 and 10/10; NYC27 x2 gives +3,884k (98.9% of v84) / DD 28.5k / score 136.3. If income matters more than DD: raise NY-FIB from 2 to 3 in v88: +4,675k / DD 33.8k / score 138.4.**

Exact, size-neutral, every cap lots-scaled (stream cap [72,000, 21,600] x L / 22, stack cap 28,800 x L / 22: v88 L = 35 -> 45,818; day cap NY-FIB + NMC01 only); whole book = Asia + London d1 + NY AM set + NY PM SN1. Asia = TL3_EXS_SN1_AS84_F2 = EX-NYPM's v88 Asia (AS88: MX02 2, MX16 6 at 15 min, N0122 2 at 60 min, N0083 8; the 15-min filter removes no MX02 / N0083 event, so AS88 = F2 event for event). v84 = +3,925k / DD 38.2k / ww -24.1k / L26 +860k (29.7k) / L13 +391k (29.7k) / score 102.8. Held-out plain: pick 3 of 5 blocks, read on 2; nested: the row is picked vs v84 on 3 blocks, read on 2 (score>v84 / DD<=v84 of 10); WF (a) equal-DD, (b) plain, last 13 / last 26 / all. Source autopilot/ex_fit_work/r62_wf.md.

## 1. v88 vs the references
| row | income | DD | worst week | worst day | L26 (DD) | L13 (DD) | score | held-out | nested | WF (a) | WF (b) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| v84 | +3,925k | 38.2k | -24.1k | -29.2k | +860k (29.7k) | +391k (29.7k) | 102.8 | | | | |
| **v88** (NY-FIB 2, NMD03 16, trio) | +4,425k | 35.9k | -22.0k | -25.6k | +1,101k (35.9k) | +524k (24.1k) | 123.4 | 9 / 7 | 9 / 7 | 85 / 73 / 70% | 85 / 69 / 57% |
| weights-down alone (NY-FIB 2, NMD03 16, Asia F2) | +3,773k | 30.9k | -22.8k | -28.3k | +826k (30.9k) | +420k (23.1k) | 122.2 | 9 / 9 | 9 / 10 | 62 / 54 / 70% | 46 / 50 / 52% |
| v87 (AS84 + NY-FIB 4, NMD03 8, trio) | +4,587k | 33.9k | -24.3k | -25.4k | +1,134k (31.6k) | +494k (29.1k) | 135.5 | 10 / 9 | 9 / 9 | 100 / 81 / 72% | 69 / 58 / 52% |
Worst month: 0 (no losing month) in every row. v88 ladder (NY v88 x k exact; Asia F2 SN k, London SN k, NY PM SN k exact): x1 +4,425k / 35.9k / ww -22.0k / 123.4; x2 +8,633k / 63.9k / -35.3k / 135.1 (DD ratio 1.78); x3 +12,655k / 102.8k / -70.7k / 123.2 (2.86); x5 +21,136k / 174.6k / -119.3k / 121.0 (4.87). (x5 NY set: 35 of 37 months.) Why v88 is worse than the weights-down on DD: adding the trio (NME03 + NMC10 + NYC27) to the weights-down row raises DD 30.9k -> 35.9k (the two income books carry the DD back: the same pattern as 'no third book' and NME03 + NMC10 on v84); NYC27 alone does not.
## 2. Variants (income / DD / worst week / L13 DD / score / held-out / nested / WF (a))
| variant | income | DD | ww | L13 DD | score | held-out | nested | WF (a) |
|---|---|---|---|---|---|---|---|---|
| (a) trio, NMD03 8, NY-FIB 2 | +4,142k | 33.6k | -22.8k | 22.1k | 123.4 | 9 / 8 | | 85 / 77 / 72% |
| (a) NMD03 8, NY-FIB 3 | +4,392k | 33.8k | -21.6k | 24.2k | 130.0 | 10 / 9 | | 100 / 81 / 75% |
| (a) NMD03 12, NY-FIB 2 | +4,289k | 34.7k | -22.4k | 22.3k | 123.5 | 10 / 8 | | 85 / 77 / 72% |
| (a) NMD03 12, NY-FIB 3 | +4,534k | 33.8k | -21.4k | 24.5k | 134.2 | 10 / 9 | | 100 / 81 / 76% |
| (a) NMD03 16, NY-FIB 3 | +4,675k | 33.8k | -22.0k | 24.7k | 138.4 | 10 / 8 | 9 / 9 | 100 / 81 / 73% |
| (b) weights-down + NYC27 x1 only | +3,850k | 32.1k | -19.9k | 18.5k | 120.0 | 9 / 8 | 10 / 10 | 69 / 69 / 67% |
| **(b) weights-down + NYC27 x2 only** | +3,884k | **28.5k** | -20.4k | 16.2k | **136.3** | 10 / 10 | 10 / 10 | 85 / 77 / 70% |
| **(b) weights-down + NYC27 x3 only** | **+3,974k** | **29.9k** | -21.4k | 14.2k | 133.1 | 10 / 9 | 10 / 10 | 77 / 77 / 72% |
| (c) weights-down + NME03 1 + NMC10 1 + NYC27 3 | +4,272k | 35.9k | -20.9k | 20.7k | 119.1 | 9 / 7 | 10 / 7 | 85 / 81 / 70% |
| (d) Asia F2 + v87 NY row unchanged | +4,510k | 35.6k | -22.8k | 27.3k | 126.8 | 10 / 8 | 9 / 9 | 85 / 73 / 73% |
BEST on max DD at income >= v84 (+3,925k): (b) weights-down + NYC27 x3 only: +3,974k / DD 29.9k (-22% vs v84); nested vs v84 10/10 and 10/10; equal-DD WF 77 / 77 / 72%. NYC27 x2 reaches 28.5k at 98.9% of v84's income. Nested over the family of ten rows (pick inside training): score>v84 9/10, DD<=v84 7/10 (the picks go to (a) NMD03 16 / NY-FIB 3 in 6 of 10 splits). CAVEATS: NYC27 is the labelled island (luck 27 of 30 at x3 on v87, 19-22 on a base without the trio); the weights-down part is an in-sample choice of five weights (nested over the book choice 8/10); row (a) NY-FIB 3 raises income without changing DD.
## 3. Answer
v88 as built is worse than the weights-down row alone on DD (35.9k vs 30.9k, +5.0k) and on L26 DD (35.9k vs 30.9k), better on income (+652k) and L13 DD (24.1k vs 23.1k, equal), worst week (-22.0k vs -22.8k). THE ONE CHANGE: remove NME03 x2 and NMC10 x2 (the NY AM income books that carry DD) and keep NYC27 at x2 or x3 on the weights-down row: NY AM = NY-FIB 2, NMC01 4, NMA04 1, NMA06 5, NMD03 16, NYC27 3 (L = 31, stack cap 28,800 x 31 / 22 = 40,582), Asia F2, London d1, NY PM as v84: +3,974k / DD 29.9k (-22%) / ww -21.4k / score 133.1. The highest-income validated-style alternative is v88 with NY-FIB 3: +4,675k / 33.8k / score 138.4 (DD 2.1k lower than v88, income +250k), nested 9/10 and 9/10.
