# EX_V111_SCALING: the stake guide for v111 (EX-FIT, 05:07Z; exact engine, 38 months 2023-09 .. 2026-10, research only, nothing live)

## In plain words
v111 = v108 + NK2 + NMU10 + the NFA chop fix (NFA out of the chop (a) lots list). "xk" means k times the v111 lots in every book (x1 = 1 contract-sized book as built). Everything below is the per-contract P&L of the exact engine after fees (4.84 per lot), in dollars, from the history; nothing is forward-looking.

**What a stake costs in drawdown per extra 100k of expected yearly income (exact in-sample DD; income per year = 38-month total / 3.17 years):**

| system | x1 -> x2 | x2 -> x3 | x3 -> x4 | x4 -> x5 | x5 -> x6 | x1 -> x6 average |
|---|---|---|---|---|---|---|
| v111 | 1.8k DD per 100k | 1.6k DD per 100k | 1.8k DD per 100k | 1.5k DD per 100k | 1.9k DD per 100k | 1.7k |
| v110 | 1.8k DD per 100k | 1.5k DD per 100k | 1.8k DD per 100k | 1.6k DD per 100k | 1.8k DD per 100k | 1.7k |
| v105 | 1.9k DD per 100k | 1.9k DD per 100k | 1.9k DD per 100k | 1.8k DD per 100k | 2.1k DD per 100k | 1.9k |

Reading: for v111 every extra 100k of expected yearly income costs about 1.7k of in-sample drawdown on average (x1 -> x6); the marginal cost moves between 1.8k (x1 -> x2) and 1.9k (x5 -> x6) per 100k (it is not monotone: the chop halving and the sizer act at 2+ lots). v105 costs more per 100k at every step (1.9k on average against 1.7k), v110 is the same as v111 within 0.1k.

## 1. v111, v110 and v105 side by side

### v111

| scale | income / year | DD (exact) | worst week | worst day | boot 6m p50 / p90 / p99 | boot 12m p50 / p90 / p99 | boot 24m p50 / p90 / p99 | P(12m DD > 25% / 50% / 100% of 100k) | P(12m DD > 25% / 50% / 100% of 250k) |
|---|---|---|---|---|---|---|---|---|---|
| x1 | 1450 k | 23.3 k | -16.2 k | -22.2 k | 25.7 / 36.1 / 44.6 | 30.0 / 39.8 / 48.6 | 34.3 / 43.7 / 55.1 | 79% / 1% / 0% | 0% / 0% / 0% |
| x2 | 2766 k | 46.5 k | -31.9 k | -43.8 k | 50.7 / 70.5 / 90.7 | 59.3 / 78.5 / 99.6 | 67.6 / 85.8 / 106.9 | 100% / 76% / 1% | 41% / 0% / 0% |
| x3 | 4217 k | 69.0 k | -48.3 k | -66.6 k | 76.1 / 105.5 / 135.3 | 89.1 / 117.5 / 146.1 | 100.8 / 127.7 / 161.1 | 100% / 100% / 29% | 98% / 6% / 0% |
| x4 | 5520 k | 93.0 k | -64.0 k | -88.1 k | 100.6 / 140.9 / 180.4 | 118.2 / 155.8 / 199.2 | 134.3 / 170.5 / 212.8 | 100% / 100% / 76% | 100% / 40% / 0% |
| x5 | 6961 k | 114.8 k | -80.2 k | -110.4 k | 126.3 / 175.1 / 224.6 | 148.0 / 195.8 / 245.8 | 167.5 / 212.4 / 267.8 | 100% / 100% / 98% | 100% / 77% / 1% |
| x6 | 8275 k | 139.5 k | -95.9 k | -131.9 k | 151.2 / 211.8 / 271.0 | 177.3 / 234.0 / 298.4 | 201.2 / 256.1 / 320.1 | 100% / 100% / 100% | 100% / 97% / 6% |

### v110

| scale | income / year | DD (exact) | worst week | worst day | boot 6m p50 / p90 / p99 | boot 12m p50 / p90 / p99 | boot 24m p50 / p90 / p99 | P(12m DD > 25% / 50% / 100% of 100k) | P(12m DD > 25% / 50% / 100% of 250k) |
|---|---|---|---|---|---|---|---|---|---|
| x1 | 1450 k | 23.3 k | -16.2 k | -22.2 k | 25.7 / 36.1 / 44.6 | 30.0 / 39.8 / 48.6 | 34.3 / 43.7 / 55.1 | 79% / 1% / 0% | 0% / 0% / 0% |
| x2 | 2774 k | 47.5 k | -31.9 k | -47.5 k | 50.9 / 71.8 / 91.6 | 59.8 / 79.5 / 100.8 | 67.9 / 87.5 / 108.0 | 100% / 78% / 1% | 42% / 0% / 0% |
| x3 | 4233 k | 69.0 k | -48.3 k | -68.9 k | 76.3 / 107.0 / 136.6 | 89.6 / 118.6 / 148.6 | 101.6 / 128.7 / 163.0 | 100% / 100% / 31% | 98% / 7% / 0% |
| x4 | 5540 k | 93.0 k | -64.0 k | -92.3 k | 100.9 / 142.4 / 181.8 | 119.0 / 157.4 / 201.6 | 134.7 / 173.9 / 213.8 | 100% / 100% / 77% | 100% / 40% / 0% |
| x5 | 6986 k | 116.4 k | -80.2 k | -116.4 k | 126.6 / 176.9 / 227.7 | 148.9 / 197.2 / 249.1 | 168.4 / 215.6 / 271.2 | 100% / 100% / 99% | 100% / 77% / 1% |
| x6 | 8303 k | 139.8 k | -95.9 k | -139.8 k | 152.0 / 212.7 / 276.0 | 178.6 / 235.5 / 301.2 | 202.4 / 261.2 / 322.9 | 100% / 100% / 100% | 100% / 97% / 6% |

### v105

| scale | income / year | DD (exact) | worst week | worst day | boot 6m p50 / p90 / p99 | boot 12m p50 / p90 / p99 | boot 24m p50 / p90 / p99 | P(12m DD > 25% / 50% / 100% of 100k) | P(12m DD > 25% / 50% / 100% of 250k) |
|---|---|---|---|---|---|---|---|---|---|
| x1 | 1357 k | 26.0 k | -18.0 k | -23.6 k | 26.7 / 38.2 / 49.4 | 31.4 / 41.9 / 52.4 | 35.7 / 45.3 / 56.4 | 87% / 2% / 0% | 0% / 0% / 0% |
| x2 | 2612 k | 50.1 k | -39.3 k | -44.4 k | 52.4 / 74.5 / 98.2 | 61.2 / 82.7 / 105.6 | 70.4 / 89.0 / 111.4 | 100% / 81% / 2% | 47% / 0% / 0% |
| x3 | 3975 k | 75.6 k | -58.3 k | -66.3 k | 78.5 / 112.4 / 143.8 | 92.1 / 125.2 / 157.8 | 105.5 / 134.2 / 168.2 | 100% / 100% / 37% | 99% / 10% / 0% |
| x4 | 5226 k | 99.4 k | -79.6 k | -87.3 k | 104.8 / 149.6 / 194.5 | 122.3 / 165.0 / 212.2 | 139.9 / 178.1 / 223.0 | 100% / 100% / 81% | 100% / 47% / 0% |
| x5 | 6578 k | 123.8 k | -97.6 k | -110.7 k | 130.7 / 186.8 / 241.8 | 153.1 / 207.2 / 264.2 | 175.7 / 222.8 / 280.2 | 100% / 100% / 99% | 100% / 81% / 2% |
| x6 | 7827 k | 149.5 k | -118.9 k | -131.4 k | 157.7 / 225.3 / 291.4 | 183.7 / 248.2 / 318.9 | 209.9 / 267.0 / 334.1 | 100% / 100% / 100% | 100% / 99% / 10% |

**Size warning:** the income column is in thousands of dollars per year of the whole book: x1 earns about 1.45 million a year in the history at an exact DD of 23k, because the x1 book trades up to about 100 NQ lots at once (Asia, London, NY AM and NY PM books together). So the 100k and 250k account probabilities below are statements about drawdown in dollars against an account size, not about whether such an account could carry the margin for x1 (it could not; this guide ignores margin).

**Assumptions for the bootstrap and the probabilities:** the history is cut into week blocks (Sunday to Sunday, the 38 months without Nov 2025, about 0 weeks); a 6 / 12 / 24 month path is 26 / 52 / 104 weeks drawn with replacement (2,000 draws, fixed seed) and the planning DD is the largest peak-to-trough fall of the cumulative dollar P&L inside the path (peak floored at zero, i.e. measured from the start); p50 / p90 / p99 are percentiles over the draws. "P(12m DD > 25 / 50 / 100% of the account)" is the share of 12-month draws whose DD exceeds 25% / 50% / 100% of a 100k or 250k account, in dollars, with the account size fixed (no compounding, no re-sizing after losses, no margin or broker check, fees in). It resamples the same weeks that were used to choose the books, so it is optimistic for any real future; the forward 13 days (+16.6k, DD 14.9k at x1) are not part of it.

## 2. Sensitivity of v111 to the open choices (exact; change against v111 per scale)

Open choices: LNG03 London book at 2 lots (as built) / 1 lot / off; NFA key gA50K90 (as built) / gA60K90; NPA02 +1 lot (NY PM, 4 -> 5 lots); NMD03 x16 (as built) / x12 (freed lots not re-spent). Each cell is: change in income per year, change in DD, change in worst day, change in 12-month bootstrap p90, then the absolute DD in brackets.

| variant | x1 | x2 | x3 | x4 | x5 | x6 |
|---|---|---|---|---|---|---|
| v111 LNG03 1 lot | -4k / +0.00k / +0.00k / -0.1k (DD 23.3k) | -17k / +1.69k / +0.60k / +0.4k (DD 48.2k) | -21k / +0.71k / +0.60k / -0.2k (DD 69.7k) | -33k / +0.13k / +1.21k / +0.7k (DD 93.2k) | -37k / +0.10k / +1.21k / -1.3k (DD 114.9k) | -50k / +0.19k / +1.81k / +0.1k (DD 139.7k) |
| v111 LNG03 off | -17k / +0.91k / +0.32k / +0.2k (DD 24.2k) | -43k / +3.82k / +1.21k / +1.2k (DD 50.3k) | -50k / +2.61k / +1.81k / +1.0k (DD 71.6k) | -67k / +3.37k / +2.42k / +3.4k (DD 96.4k) | -83k / +4.48k / +3.02k / +1.5k (DD 119.2k) | -100k / +6.07k / +3.63k / +3.2k (DD 145.6k) |
| v111 NFA gA60K90 | +8k / -0.10k / +0.19k / +0.0k (DD 23.2k) | +8k / +0.05k / +0.37k / -0.5k (DD 46.5k) | +16k / +0.09k / +0.56k / -1.0k (DD 69.1k) | +15k / +0.09k / +0.74k / -1.7k (DD 93.1k) | +23k / +0.14k / +0.92k / -2.1k (DD 114.9k) | +23k / +0.14k / +1.11k / -2.6k (DD 139.7k) |
| v111 NPA02 +1 | +15k / +0.68k / +0.58k / +0.4k (DD 23.9k) | +15k / +0.25k / +0.66k / -0.2k (DD 46.8k) | +23k / +1.38k / +1.32k / +0.9k (DD 70.4k) | +29k / +0.51k / +1.32k / -0.1k (DD 93.5k) | +38k / +2.13k / +1.98k / -0.8k (DD 116.9k) | +41k / +0.76k / +1.98k / -0.8k (DD 140.3k) |
| v111 NMD03 x12 | -45k / -1.01k / +0.00k / -0.9k (DD 22.2k) | -91k / +0.84k / +0.00k / -1.9k (DD 47.3k) | -137k / +1.26k / +0.00k / -3.3k (DD 70.3k) | -183k / +1.68k / +0.00k / -3.6k (DD 94.7k) | -228k / +2.10k / +0.00k / -5.7k (DD 116.9k) | -274k / +2.53k / +0.00k / -5.4k (DD 142.1k) |

Reading of the sensitivity table: LNG03 off costs about 17k of yearly income (x1: 53k / 3.17) and raises the DD at every scale (about +0.9k at x1 to +4.5k at x5) while it improves the worst day; LNG03 at 1 lot gives up 4k of yearly income for a slightly better worst day and a DD that is 1.7k higher at x2 and about equal at x5. NFA gA60K90 changes DD by less than 0.2k at every scale and the worst day by 0.1k to 1.0k (not demonstrated out of sample, see EX_V111_SPEC.md). NPA02 +1 adds income (+15k to +41k per year) but on the v111 base it RAISES the DD at every scale (+0.68k at x1, +2.1k at x5) and deepens nothing else; its forward was -2.6k net. NMD03 x12 lowers the DD at x1 only (-1.0k) and raises it from x2 up (+0.8k to +2.5k) while cutting income by 45k per year at x1 (274k per year at x6) and leaving the worst day unchanged

## 3. Per-scale one-line summary for choosing a stake (v111)

| scale | income / year | exact DD | worst day | boot 12m p90 DD | boot 12m p99 DD | P(12m DD > 50% of 100k) | P(12m DD > 25% of 250k) |
|---|---|---|---|---|---|---|---|
| x1 | 1450 k | 23.3 k | -22.2 k | 39.8 k | 48.6 k | 1% | 0% |
| x2 | 2766 k | 46.5 k | -43.8 k | 78.5 k | 99.6 k | 76% | 41% |
| x3 | 4217 k | 69.0 k | -66.6 k | 117.5 k | 146.1 k | 100% | 98% |
| x4 | 5520 k | 93.0 k | -88.1 k | 155.8 k | 199.2 k | 100% | 100% |
| x5 | 6961 k | 114.8 k | -110.4 k | 195.8 k | 245.8 k | 100% | 100% |
| x6 | 8275 k | 139.5 k | -131.9 k | 234.0 k | 298.4 k | 100% | 100% |

Notes: x4 and x6 rows use ladder sets built for this page (R870: events x k, caps x k, the stack stop x k) and were validated: the same scaling reproduces the old v105 NY AM and NY PM x2 ladders to the dollar. Every row is exact-engine P&L on the same 38 months; the sizer, chop halving, governor and book lock all act at 2+ lots, so scale rows are not linear (see the NY AM budget audit in EX_V108_CANDIDATE.md).