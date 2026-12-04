# EX_V102_BOOTSTRAP (EX-FIT, 4 Dec 2026): forward drawdown expectation, jackknife, paired improvement path v84 -> v102
Exact daily book P&L (sum of the four exact session sets), 2023-09-01..2026-10-31 without November 2025 (1,127 trading days, 162 weeks; the sets have no November 2025: excluded from the resampling pool, not zero-filled). v102 = +4,357k / DD 24.4k / ww -15.9k / wd -23.6k. x2 / x3 / x5 = the exact lots-scaled ladder sets (Asia R190_AS_K_Lk, London SNk_LO_TG, NY AM R320_NYcap3_Lk, NY PM v102 ladder R361_LAD_NPv102_Lk, caps scaled). v84 = the size-neutral sets TL3_EXS_SN1_AS84 + LO + NY + NP (NOT the TG fills; fills differ), v93 / v98 / v100 = the TG rows named in EX_STATE_OF_SEARCH.md; older books only at x1. Code code/ex_fit/r377_boot.py (seed 7).
Method: week blocks (Mon-Sun, 5 trading days) resampled with replacement to a horizon of 26 / 52 / 104 weeks (6 / 12 / 24 months), 2,000 resamples, equity from 0, max DD = largest peak-to-trough on the running cumulative (peak floored at 0, as everywhere in these pages). Stationary variant: geometric block lengths with mean 4 weeks. 'Paired' = the same resampled weeks applied to two books.

## 1. Forward drawdown distribution

### block bootstrap (2,000 resamples; weeks resampled with replacement)

| horizon | book | DD median | DD p90 | DD p99 | worst week median / p1 | worst day median / p1 | P(DD > own historical max) | income median | income / DD (medians) |
|---|---|---|---|---|---|---|---|---|---|
| 6m | v84 (SN, not TG) | 35.5k | 50.9k | 70.9k | -22.4k / -40.1k | -21.7k / -29.2k | 35% (hist max 38.2k) | +629k | 17.7 |
| 6m | v93 | 29.7k | 42.6k | 57.9k | -18.1k / -35.2k | -20.9k / -28.3k | 43% (hist max 30.9k) | +610k | 20.5 |
| 6m | v98 | 27.9k | 40.3k | 52.0k | -17.1k / -35.0k | -20.3k / -25.8k | 62% (hist max 26.0k) | +692k | 24.8 |
| 6m | v100 | 25.9k | 37.0k | 47.3k | -14.9k / -32.6k | -19.1k / -23.6k | 60% (hist max 24.4k) | +695k | 26.8 |
| 6m | v102 | 26.1k | 37.1k | 47.6k | -15.1k / -32.9k | -19.1k / -23.6k | 61% (hist max 24.4k) | +695k | 26.6 |
| 6m | v102 x2 | 50.9k | 72.6k | 92.0k | -28.9k / -62.7k | -33.3k / -44.4k | 64% (hist max 46.0k) | +1335k | 26.2 |
| 6m | v102 x3 | 77.0k | 108.9k | 140.5k | -43.2k / -94.9k | -50.5k / -66.3k | 62% (hist max 70.8k) | +2031k | 26.4 |
| 6m | v102 x5 | 127.4k | 181.4k | 232.9k | -72.9k / -157.6k | -83.9k / -110.7k | 65% (hist max 116.7k) | +3363k | 26.4 |
| 12m | v84 (SN, not TG) | 40.7k | 56.7k | 75.4k | -25.5k / -42.8k | -24.9k / -29.2k | 60% (hist max 38.2k) | +1260k | 30.9 |
| 12m | v93 | 35.2k | 47.4k | 61.8k | -21.1k / -38.7k | -21.8k / -28.3k | 70% (hist max 30.9k) | +1228k | 34.9 |
| 12m | v98 | 33.1k | 44.5k | 54.9k | -18.9k / -37.0k | -21.6k / -25.8k | 86% (hist max 26.0k) | +1390k | 42.0 |
| 12m | v100 | 30.8k | 40.5k | 50.0k | -17.7k / -34.8k | -20.1k / -23.6k | 85% (hist max 24.4k) | +1393k | 45.2 |
| 12m | v102 | 30.9k | 40.8k | 50.0k | -17.2k / -34.8k | -20.1k / -23.6k | 85% (hist max 24.4k) | +1393k | 45.1 |
| 12m | v102 x2 | 60.0k | 79.4k | 100.5k | -34.1k / -66.2k | -39.2k / -44.4k | 87% (hist max 46.0k) | +2687k | 44.8 |
| 12m | v102 x3 | 90.7k | 120.6k | 150.5k | -51.0k / -101.1k | -58.9k / -66.3k | 85% (hist max 70.8k) | +4085k | 45.0 |
| 12m | v102 x5 | 150.3k | 200.3k | 252.1k | -85.6k / -167.3k | -98.1k / -110.7k | 87% (hist max 116.7k) | +6754k | 44.9 |
| 24m | v84 (SN, not TG) | 46.6k | 60.6k | 76.6k | -29.2k / -43.5k | -25.4k / -29.2k | 83% (hist max 38.2k) | +2529k | 54.3 |
| 24m | v93 | 40.0k | 51.4k | 65.3k | -25.7k / -40.8k | -24.3k / -28.3k | 91% (hist max 30.9k) | +2459k | 61.5 |
| 24m | v98 | 37.0k | 47.8k | 60.5k | -21.5k / -41.3k | -22.9k / -25.8k | 98% (hist max 26.0k) | +2792k | 75.4 |
| 24m | v100 | 34.8k | 43.5k | 55.6k | -20.0k / -38.7k | -22.0k / -23.6k | 98% (hist max 24.4k) | +2797k | 80.5 |
| 24m | v102 | 34.9k | 43.8k | 55.6k | -20.0k / -38.7k | -22.0k / -23.6k | 98% (hist max 24.4k) | +2797k | 80.1 |
| 24m | v102 x2 | 68.0k | 85.9k | 108.6k | -39.1k / -74.2k | -43.4k / -44.4k | 98% (hist max 46.0k) | +5385k | 79.2 |
| 24m | v102 x3 | 102.3k | 129.5k | 164.0k | -58.7k / -113.4k | -66.0k / -66.3k | 98% (hist max 70.8k) | +8201k | 80.2 |
| 24m | v102 x5 | 170.0k | 215.0k | 272.8k | -97.8k / -187.6k | -109.4k / -110.7k | 98% (hist max 116.7k) | +13570k | 79.8 |

### stationary bootstrap (2,000 resamples; weeks resampled with replacement, geometric blocks of mean 4 weeks)

| horizon | book | DD median | DD p90 | DD p99 | worst week median / p1 | worst day median / p1 | P(DD > own historical max) | income median | income / DD (medians) |
|---|---|---|---|---|---|---|---|---|---|
| 6m | v84 (SN, not TG) | 31.9k | 39.5k | 53.8k | -21.9k / -32.1k | -21.7k / -29.2k | 12% (hist max 38.2k) | +624k | 19.6 |
| 6m | v93 | 26.8k | 33.3k | 47.9k | -16.9k / -28.3k | -20.9k / -28.3k | 14% (hist max 30.9k) | +612k | 22.9 |
| 6m | v98 | 25.4k | 32.2k | 44.0k | -16.1k / -26.6k | -20.3k / -25.8k | 32% (hist max 26.0k) | +697k | 27.5 |
| 6m | v100 | 22.6k | 29.8k | 40.6k | -14.3k / -25.0k | -19.1k / -23.6k | 27% (hist max 24.4k) | +697k | 30.9 |
| 6m | v102 | 22.6k | 29.8k | 41.0k | -14.2k / -25.0k | -19.1k / -23.6k | 27% (hist max 24.4k) | +695k | 30.8 |
| 6m | v102 x2 | 44.7k | 58.1k | 78.9k | -27.3k / -46.6k | -33.3k / -44.4k | 25% (hist max 46.0k) | +1338k | 29.9 |
| 6m | v102 x3 | 66.4k | 87.5k | 120.0k | -41.5k / -71.0k | -50.5k / -66.3k | 23% (hist max 70.8k) | +2034k | 30.6 |
| 6m | v102 x5 | 110.7k | 144.5k | 198.2k | -68.7k / -117.7k | -83.9k / -110.7k | 33% (hist max 116.7k) | +3365k | 30.4 |
| 12m | v84 (SN, not TG) | 36.6k | 44.4k | 57.6k | -24.2k / -35.0k | -24.9k / -29.2k | 23% (hist max 38.2k) | +1256k | 34.3 |
| 12m | v93 | 29.7k | 38.1k | 49.6k | -20.9k / -32.7k | -21.8k / -28.3k | 27% (hist max 30.9k) | +1227k | 41.2 |
| 12m | v98 | 26.0k | 35.8k | 47.3k | -18.4k / -31.6k | -21.6k / -25.8k | 50% (hist max 26.0k) | +1394k | 53.7 |
| 12m | v100 | 24.4k | 33.5k | 43.0k | -17.0k / -28.9k | -20.1k / -23.6k | 43% (hist max 24.4k) | +1398k | 57.2 |
| 12m | v102 | 24.4k | 33.6k | 43.1k | -16.8k / -29.0k | -20.1k / -23.6k | 43% (hist max 24.4k) | +1400k | 57.3 |
| 12m | v102 x2 | 46.0k | 65.3k | 83.0k | -32.9k / -55.9k | -39.2k / -44.4k | 44% (hist max 46.0k) | +2698k | 58.7 |
| 12m | v102 x3 | 70.8k | 98.4k | 124.9k | -49.3k / -83.8k | -58.9k / -66.3k | 42% (hist max 70.8k) | +4106k | 58.0 |
| 12m | v102 x5 | 116.7k | 163.4k | 207.5k | -82.3k / -139.6k | -98.1k / -110.7k | 51% (hist max 116.7k) | +6791k | 58.2 |
| 24m | v84 (SN, not TG) | 38.2k | 49.0k | 62.0k | -28.5k / -37.8k | -25.4k / -29.2k | 39% (hist max 38.2k) | +2521k | 66.0 |
| 24m | v93 | 30.9k | 42.3k | 52.2k | -23.1k / -34.8k | -24.3k / -28.3k | 48% (hist max 30.9k) | +2458k | 79.6 |
| 24m | v98 | 29.1k | 40.1k | 50.0k | -19.4k / -33.0k | -22.9k / -25.8k | 72% (hist max 26.0k) | +2791k | 95.8 |
| 24m | v100 | 27.1k | 36.8k | 44.7k | -20.0k / -30.3k | -22.0k / -23.6k | 72% (hist max 24.4k) | +2797k | 103.1 |
| 24m | v102 | 27.3k | 37.1k | 44.5k | -19.2k / -30.3k | -22.0k / -23.6k | 72% (hist max 24.4k) | +2797k | 102.6 |
| 24m | v102 x2 | 53.1k | 71.3k | 87.4k | -38.5k / -62.3k | -43.4k / -44.4k | 69% (hist max 46.0k) | +5394k | 101.6 |
| 24m | v102 x3 | 79.5k | 108.1k | 128.9k | -58.7k / -94.6k | -66.0k / -66.3k | 67% (hist max 70.8k) | +8197k | 103.1 |
| 24m | v102 x5 | 131.9k | 179.0k | 216.4k | -97.8k / -157.5k | -109.4k / -110.7k | 78% (hist max 116.7k) | +13570k | 102.9 |

Reading: over a 12-month horizon the median max DD of v102 is 30.9k (block) / 24.4k (stationary), p90 40.8k / 33.6k, p99 50.0k / 43.1k; over 24 months median 34.9k / 27.3k, p99 55.6k / 44.5k; the worst week median -17.2k (12 m) with a 1% tail of -34.8k; the worst day 1% tail -23.6k (the historical worst day is already the tail, 99% of the resampled paths have a milder or equal worst day because days are resampled whole). DD / income: 12-month median income +1,394k vs median DD 30.9k (ratio 45). Scaling: x2 / x3 / x5 give median 12-month DD 60.0 / 90.7 / 150.3k (block) with the same ratio of income to DD; the 1% tail of the worst week at x5 is -167k. P(DD > the historical max of 24.4k) over 12 months is 85% (block) / 43% (stationary): the 37-month history is a single path with a DD at the lower end of what the same weeks produce when reshuffled. Plan scaling on the resampled median / p90, not on the historical 24.4k.

## 2. Paired by block: is v102's lower DD distinguishable from luck? (same resampled weeks)
| horizon | mode | v102 vs v84 | vs v93 | vs v98 | vs v100 |
|---|---|---|---|---|---|
| 6 m | block | DD lower in 90% (median DD ratio 0.76), income x1.10 | 77% (0.89), x1.14 | 85% (0.93), x1.00 | 11% (1.00: the same book plus the capped halve) |
| 12 m | block | 93% (0.75), x1.11 | 80% (0.87), x1.13 | 86% (0.93), x1.00 | 14% (1.00) |
| 24 m | block | 95% (0.75), x1.11 | 82% (0.87), x1.14 | 87% (0.93), x1.00 | 14% (1.00) |
| 6 m | stationary | 93% (0.74), x1.12 | 82% (0.89), x1.14 | 90% (0.93), x1.00 | 10% (1.00) |
| 12 m | stationary | 96% (0.70), x1.12 | 88% (0.84), x1.14 | 89% (0.92), x1.00 | 10% (1.00) |
| 24 m | stationary | 97% (0.70), x1.11 | 86% (0.84), x1.14 | 88% (0.93), x1.00 | 11% (1.00) |
Reading: the DD reduction v84 -> v102 (38.2k -> 24.4k historical; median resampled ratio 0.70-0.76) is lower in 90-97% of paired resamples, i.e. well outside luck for the whole chain; v93 -> v102 (80-88%) and v98 -> v102 (85-90%, the chop (a) + NPA10 step: ratio 0.93) are lower in most resamples but at 77-90% the evidence is moderate; v100 -> v102 is the same book (cap 3 changes almost no resampled week). All of this is IN-SAMPLE for the choices made on the same 37 months: the paired test shows the reduction is not a single-window artifact, not that it is out of sample (the out-of-sample evidence is the held-out / WF / luck gates in EX_STATE_OF_SEARCH.md).

## 3. Jackknife on v102 (leave out one piece, recompute DD and score on the rest)
full DD 24.4k score 178.4; leave-one-month-out DD range 23.6..31.7k, score 134.4..179.4
month removed      DD  score       wd
      2025-01 23638.0  179.0 -23638.0
      2023-09 24420.0  173.0 -23638.0
      2023-11 24420.0  177.0 -23638.0
      2023-10 24420.0  175.0 -23638.0
      2024-03 24420.0  176.0 -23638.0
      2024-02 24420.0  176.0 -23638.0
month removed      DD  score       wd
      2026-08 24420.0  172.0 -23638.0
      2023-12 25202.0  171.0 -23638.0
      2024-10 31733.0  134.0 -23638.0
leave out H0 2026-05-01..10-30         DD 24.4k score 140.9 wd -23.6k
leave out H1 2025-10-31..2026-04-30    DD 24.4k score 145.6 wd -23.6k
leave out H2 2025-05-01..10-30         DD 24.4k score 148.3 wd -22.0k
leave out H3 2024-10-31..2025-04-30    DD 25.4k score 142.0 wd -23.6k
leave out H4 2024-05-01..10-30         DD 24.4k score 153.6 wd -23.6k
leave out before 2024-05-01            DD 24.4k score 155.7 wd -23.6k
remove Jan 2025 17-21   DD 23.6k score 185.3
remove 30 May 2025      DD 24.4k score 179.4
remove Jun 2024 21-25   DD 24.4k score 179.4
remove Aug 2025 8-12    DD 24.4k score 179.4
remove all four windows DD 22.5k score 197.5 wd -22.0k
  v84 (SN, not TG): full DD 38.2k, without the four windows 38.2k
  v93: full DD 30.9k, without the four windows 30.9k
  v100: full DD 24.4k, without the four windows 22.5k

Reading: the headline 24.4k is the Jan 2025 episode (17-21 Jan plus the days before it): removing those five days gives DD 23.6k (the next deepest, the 30 May 2025 single day, -23.6k); removing 30 May 2025, Jun 2024 or Aug 2025 alone does not change 24.4k (they are not the limiting episode); removing all four windows gives DD 22.5k and score 197.5. Leave-one-month-out: DD 23.6k (Jan 2025 out) to 31.7k (Oct 2024 out: removing that month, probably a recovery month, leaves a deeper drawdown: 31.7k) with 2 months raising DD (2023-12 25.2k, 2024-10 31.7k); score 134-179. Leave-one-half-year-out: DD 24.4k in five of six cases (25.4k with H3 out), score 141-156 (income falls with the half-year removed; DD does not depend on one half-year). The older books keep their DD without the four windows (v84 38.2k, v93 30.9k): their deepest episodes are other windows; v100 22.5k as v102.

## 4. Weaknesses (state them to Josh)
- 37 months and 162 weeks: one regime sample (2023-2026), no 2020-style shock, no regime of low-range drift; the bootstrap reshuffles those weeks and cannot create a week worse than the worst week seen (-15.9k at x1) beyond sums of bad weeks.
- Week blocks break the ordering across weeks: this book earns by mean reversion after drawdown (EX_V102_EQUITY.md), so reshuffling removes some of the recoveries that follow losing weeks: absolute DD from the block bootstrap is biased up (P(DD > hist max) 85% at 12 months); the stationary variant keeps 4-week runs and gives lower DD (median 24.4k at 12 months, probability 43%). Treat the truth as between the two; use the paired comparisons and the ladder ratios, which are less sensitive.
- The seven recurring books (MX16, NMC01, NP-DOW, NP-BOND, NMA06, NMD03, NY-FIB: 61% of income) lose together in the deep windows; the bootstrap resamples weeks (all books together), so the correlation is kept, but the selection of the books and every dial (v84 -> v102) was made on these same weeks: forward DD is likely worse than the resampled median by the in-sample selection effect (the held-out blocks / WF in EX_STATE_OF_SEARCH.md are the out-of-sample evidence; the size of the selection effect is not measured here).
- v84 uses non-TG fills (size-neutral stock fills), so the v84 -> v102 comparison mixes a fill convention with the strategy changes; v93 onward are TG.
- Nov 2025 is missing in the sets (excluded); lots-scaled ladders are exact sets, caps scaled by lots; no financing, margin or fill-capacity effect at x3 / x5 (the NQ contracts at 16-lot entries on NMD03 x5 would be 80 lots: slippage not modelled beyond the size-neutral fills).

---
# ADDENDUM (4 Dec 2026, order 0535Z item C): p90 / p99 DD at x2 / x3 / x5 for v102 and v102 + NPA04 x2 key pair; paired comparison
Same method (week blocks, 2,000 resamples per horizon, seed 11; stationary variant mean block 4 weeks). v102 + NPA04 key pair = Asia R182 + London + NY AM cap-3 + EX-NYPM TL3_EXN_KA4J_ext15tr50_cut15r38 (x1) and its exact ladder sets _L2 / _L3 / _L5 (key pair: target 37.5 / stop 25, trail 1.0R armed at 50%, cut 15 min R 0.38, 35-min exit). Code code/ex_fit/r385_boot2.py.

### block

| horizon | book | DD median | DD p90 | DD p99 | worst-week p1 | P(DD > own historical max) | income median |
|---|---|---|---|---|---|---|---|
| 6m | v102 x1 | 26.2k | 37.0k | 47.2k | -31.2k | 61% | +699k |
| 6m | v102 + NPA04 pair x1 | 25.8k | 36.5k | 46.5k | -31.1k | 61% | +707k |
| 6m | v102 x2 | 51.2k | 73.1k | 94.6k | -61.3k | 64% | +1346k |
| 6m | v102 + NPA04 pair x2 | 50.6k | 71.1k | 90.3k | -61.9k | 60% | +1358k |
| 6m | v102 x3 | 77.1k | 109.1k | 139.7k | -93.9k | 62% | +2047k |
| 6m | v102 + NPA04 pair x3 | 76.2k | 108.1k | 136.9k | -94.8k | 60% | +2068k |
| 6m | v102 x5 | 128.3k | 181.2k | 234.1k | -155.2k | 66% | +3393k |
| 6m | v102 + NPA04 pair x5 | 126.0k | 178.0k | 226.6k | -156.7k | 60% | +3421k |
| 12m | v102 x1 | 30.9k | 40.9k | 51.2k | -35.8k | 85% | +1392k |
| 12m | v102 + NPA04 pair x1 | 30.3k | 39.9k | 49.6k | -36.5k | 86% | +1408k |
| 12m | v102 x2 | 60.1k | 79.4k | 100.9k | -67.6k | 87% | +2676k |
| 12m | v102 + NPA04 pair x2 | 59.0k | 78.7k | 98.9k | -69.0k | 85% | +2705k |
| 12m | v102 x3 | 90.5k | 120.2k | 151.6k | -102.5k | 85% | +4074k |
| 12m | v102 + NPA04 pair x3 | 89.4k | 118.2k | 148.1k | -104.7k | 85% | +4119k |
| 12m | v102 x5 | 149.9k | 199.3k | 252.0k | -170.1k | 87% | +6735k |
| 12m | v102 + NPA04 pair x5 | 147.6k | 195.0k | 244.3k | -173.7k | 85% | +6816k |
| 24m | v102 x1 | 34.8k | 44.0k | 54.6k | -40.9k | 98% | +2796k |
| 24m | v102 + NPA04 pair x1 | 34.2k | 42.7k | 52.9k | -40.7k | 98% | +2830k |
| 24m | v102 x2 | 68.5k | 85.1k | 105.9k | -77.3k | 99% | +5388k |
| 24m | v102 + NPA04 pair x2 | 67.0k | 83.6k | 105.9k | -75.8k | 98% | +5444k |
| 24m | v102 x3 | 102.4k | 128.9k | 160.8k | -118.0k | 98% | +8195k |
| 24m | v102 + NPA04 pair x3 | 100.8k | 125.2k | 156.4k | -115.8k | 98% | +8293k |
| 24m | v102 x5 | 170.5k | 214.8k | 264.7k | -195.3k | 99% | +13561k |
| 24m | v102 + NPA04 pair x5 | 166.8k | 207.6k | 258.3k | -191.6k | 98% | +13716k |

### stationary

| horizon | book | DD median | DD p90 | DD p99 | worst-week p1 | P(DD > own historical max) | income median |
|---|---|---|---|---|---|---|---|
| 6m | v102 x1 | 22.6k | 29.7k | 41.1k | -25.4k | 26% | +700k |
| 6m | v102 + NPA04 pair x1 | 22.8k | 29.2k | 39.6k | -24.8k | 23% | +710k |
| 6m | v102 x2 | 44.7k | 57.5k | 79.1k | -51.2k | 24% | +1350k |
| 6m | v102 + NPA04 pair x2 | 44.4k | 57.3k | 79.7k | -50.8k | 25% | +1362k |
| 6m | v102 x3 | 66.3k | 86.4k | 118.8k | -77.4k | 22% | +2049k |
| 6m | v102 + NPA04 pair x3 | 67.0k | 85.7k | 118.1k | -72.8k | 26% | +2074k |
| 6m | v102 x5 | 110.7k | 143.5k | 197.3k | -129.0k | 33% | +3388k |
| 6m | v102 + NPA04 pair x5 | 111.0k | 142.0k | 193.4k | -123.7k | 26% | +3426k |
| 12m | v102 x1 | 24.4k | 33.8k | 42.4k | -29.2k | 44% | +1401k |
| 12m | v102 + NPA04 pair x1 | 23.7k | 33.3k | 41.6k | -28.3k | 43% | +1417k |
| 12m | v102 x2 | 46.0k | 65.9k | 82.5k | -56.8k | 45% | +2697k |
| 12m | v102 + NPA04 pair x2 | 46.6k | 65.2k | 81.1k | -57.0k | 48% | +2724k |
| 12m | v102 x3 | 70.8k | 99.2k | 122.3k | -86.7k | 43% | +4103k |
| 12m | v102 + NPA04 pair x3 | 70.4k | 98.2k | 122.1k | -87.0k | 48% | +4147k |
| 12m | v102 x5 | 116.7k | 164.7k | 204.9k | -143.5k | 52% | +6778k |
| 12m | v102 + NPA04 pair x5 | 116.5k | 162.6k | 201.0k | -144.0k | 48% | +6857k |
| 24m | v102 x1 | 26.5k | 36.3k | 44.2k | -34.3k | 68% | +2802k |
| 24m | v102 + NPA04 pair x1 | 26.1k | 35.9k | 43.3k | -33.0k | 63% | +2837k |
| 24m | v102 x2 | 51.8k | 71.0k | 88.0k | -67.7k | 66% | +5394k |
| 24m | v102 + NPA04 pair x2 | 51.0k | 69.8k | 85.9k | -65.8k | 71% | +5457k |
| 24m | v102 x3 | 78.1k | 107.3k | 132.2k | -102.4k | 63% | +8205k |
| 24m | v102 + NPA04 pair x3 | 76.9k | 105.3k | 130.1k | -100.1k | 71% | +8311k |
| 24m | v102 x5 | 129.0k | 178.0k | 219.4k | -170.1k | 75% | +13590k |
| 24m | v102 + NPA04 pair x5 | 126.8k | 174.6k | 215.5k | -165.9k | 70% | +13741k |

### Paired by block: v102 + NPA04 key pair vs v102 (same resampled weeks)

| mode | horizon | scale | P(pair DD < v102 DD) | median DD ratio | DD difference p10 / p90 | median income gain |
|---|---|---|---|---|---|---|
| block | 6m | x1 | 64% | 0.98 | -1.7k / +0.7k | +8k |
| block | 6m | x2 | 59% | 0.99 | -3.2k / +1.6k | +13k |
| block | 6m | x3 | 60% | 0.99 | -4.8k / +2.3k | +23k |
| block | 6m | x5 | 64% | 0.98 | -8.6k / +3.7k | +35k |
| block | 12m | x1 | 67% | 0.98 | -2.0k / +0.8k | +17k |
| block | 12m | x2 | 60% | 0.99 | -3.8k / +1.8k | +28k |
| block | 12m | x3 | 62% | 0.99 | -5.7k / +2.6k | +48k |
| block | 12m | x5 | 67% | 0.98 | -10.5k / +3.8k | +74k |
| block | 24m | x1 | 69% | 0.98 | -2.2k / +0.8k | +34k |
| block | 24m | x2 | 63% | 0.99 | -4.3k / +1.9k | +57k |
| block | 24m | x3 | 65% | 0.99 | -6.4k / +2.7k | +97k |
| block | 24m | x5 | 69% | 0.98 | -11.2k / +3.8k | +150k |
| stationary | 6m | x1 | 58% | 0.98 | -1.5k / +0.6k | +9k |
| stationary | 6m | x2 | 48% | 1.00 | -2.6k / +1.6k | +14k |
| stationary | 6m | x3 | 51% | 1.00 | -3.8k / +1.7k | +24k |
| stationary | 6m | x5 | 56% | 0.99 | -7.5k / +2.5k | +38k |
| stationary | 12m | x1 | 62% | 0.98 | -1.5k / +0.7k | +17k |
| stationary | 12m | x2 | 45% | 1.00 | -2.8k / +1.9k | +29k |
| stationary | 12m | x3 | 52% | 1.00 | -4.0k / +1.9k | +49k |
| stationary | 12m | x5 | 56% | 1.00 | -7.5k / +3.2k | +74k |
| stationary | 24m | x1 | 70% | 0.98 | -1.7k / +0.6k | +34k |
| stationary | 24m | x2 | 47% | 1.00 | -2.9k / +1.9k | +57k |
| stationary | 24m | x3 | 57% | 0.99 | -4.5k / +2.1k | +98k |
| stationary | 24m | x5 | 60% | 1.00 | -8.1k / +3.1k | +148k |

Reading: the key pair lowers the median 12-month DD by 0.6k at x1 (block 30.9k -> 30.3k, stationary 24.4k -> 23.7k), p90 by 1.0k (40.9k -> 39.9k) and p99 by 1.6k (51.2k -> 49.6k); at x5 the p90 falls 4.3k (199.3k -> 195.0k) and p99 7.7k (252.0k -> 244.3k). In the paired resamples the pair has the lower DD in 59-69% (block) and 45-70% (stationary) of the draws: the median DD ratio is 0.98-1.00 and the 10-90% range of the DD difference straddles zero (x1 12 months: -2.0k to +0.8k). Income gain: +17k per 12 months at x1 (+75k at x5). Verdict: the NPA04 key pair is an income add (+1.2% in every scenario) with a small, not clearly distinguishable DD benefit; the DD evidence (paired 59-69% block, 45-62% stationary at 12 months) is far weaker than the v84 -> v102 chain (90-97%). Its historical max DD at x2 (46.8k) is slightly above v102's (46.0k), x3 70.4k vs 70.8k, x5 about equal to v102's 116.7k. Same weaknesses as above.
