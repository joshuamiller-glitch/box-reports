# LON_ASIA_CELLS_OUT_OF_TIME_EXLON_v1 (EX-LON, lead order; descriptive; no new lines, no tuning, no pack changes)
## What was done
The four forward-test cells (London PAY 0.65 and 0.70, Asia PAY 0.75, Asia PROTECT_ALT 0.90; persistence 60 s, state counted) have lines that were chosen on the whole history. Their fires (one per trade, the first 60-second run; file PACK60_FIRES_{LW,AW}.parquet) are sorted by night label and split by ORDER at 60 / 40 (and the reverse 40 / 60) with the split nights given per cell. Right = the same per-trade definition as the pack page (PAY: no new best by more than 0.1 R afterwards; PROTECT_ALT: halved before a new best AND the trade does not end at the Target). Pooled shares reproduce the pack page exactly (London 0.65 = 80.5, 0.70 = 87.0; Asia PAY 0.75 = 80.3, PROTECT 0.90 = 84.5; last six months 81.0 / 86.7 / 76.9 / 84.5 percent).
Band = Wilson 80 % interval for a binomial share (z = 1.2816) on that part alone. Null = 1,000 random subsets of the same size drawn without replacement from the same cell fires (seed 20261215): p(>=) is the share of draws with a right share at or above the observed part share, p(<=) the share at or below it. A part with p(<=) near 0.05 or lower is unusually weak for its own cell; p(>=) near 0.05 unusually strong.
Reading rule (stated before the numbers): HOLDS = the part share is at or above 0.80; WITHIN NOISE = share below 0.80 but the 80 % band still reaches 0.80; DOES NOT HOLD = the upper band edge is below 0.80. No part is subsampled except by this split.

## LONDON PAY 0.65 (604 fires, pooled 80.5 %); 60/40 split at night 2025-12-30, 40/60 split at night 2025-06-19
| part | nights | fires | right | share | 80 % band | p(null >=) | p(null <=) | verdict |
|---|---|---|---|---|---|---|---|---|
| first 60% | 2024-07-01..2025-12-30 | 362 | 288 | 79.6 % | 76.7 to 82.1 % | 0.805 | 0.257 | within noise (80% band reaches 0.80) |
| last 40% | 2025-12-30..2026-12-04 | 242 | 198 | 81.8 % | 78.4 to 84.8 % | 0.283 | 0.781 | holds |
| first 40% | 2024-07-01..2025-06-16 | 242 | 189 | 78.1 % | 74.5 to 81.3 % | 0.899 | 0.148 | within noise (80% band reaches 0.80) |
| last 60% | 2025-06-19..2026-12-04 | 362 | 297 | 82.0 % | 79.3 to 84.5 % | 0.137 | 0.901 | holds |
| last six months (night >= 2026-07-01) | 2026-07-01..2026-12-04 | 100 | 81 | 81.0 % | 75.5 to 85.5 % | 0.516 | 0.592 | holds |

## LONDON PAY 0.7 (494 fires, pooled 87.0 %); 60/40 split at night 2025-12-19, 40/60 split at night 2025-06-13
| part | nights | fires | right | share | 80 % band | p(null >=) | p(null <=) | verdict |
|---|---|---|---|---|---|---|---|---|
| first 60% | 2024-07-01..2025-12-18 | 296 | 255 | 86.1 % | 83.4 to 88.5 % | 0.816 | 0.257 | holds |
| last 40% | 2025-12-19..2026-12-04 | 198 | 175 | 88.4 % | 85.1 to 91.0 % | 0.264 | 0.817 | holds |
| first 40% | 2024-07-01..2025-06-10 | 198 | 168 | 84.8 % | 81.3 to 87.8 % | 0.899 | 0.152 | holds |
| last 60% | 2025-06-13..2026-12-04 | 296 | 262 | 88.5 % | 85.9 to 90.7 % | 0.124 | 0.917 | holds |
| last six months (night >= 2026-07-01) | 2026-07-01..2026-12-04 | 83 | 72 | 86.7 % | 81.3 to 90.8 % | 0.622 | 0.533 | holds |

## ASIA PAY 0.75 (725 fires, pooled 80.3 %); 60/40 split at night 2026-02-13, 40/60 split at night 2025-07-07
| part | nights | fires | right | share | 80 % band | p(null >=) | p(null <=) | verdict |
|---|---|---|---|---|---|---|---|---|
| first 60% | 2024-07-02..2026-02-12 | 435 | 357 | 82.1 % | 79.6 to 84.3 % | 0.070 | 0.957 | holds |
| last 40% | 2026-02-13..2026-12-01 | 290 | 225 | 77.6 % | 74.3 to 80.6 % | 0.952 | 0.068 | within noise (80% band reaches 0.80) |
| first 40% | 2024-07-02..2025-07-02 | 290 | 235 | 81.0 % | 77.9 to 83.8 % | 0.388 | 0.689 | holds |
| last 60% | 2025-07-07..2026-12-01 | 435 | 347 | 79.8 % | 77.2 to 82.1 % | 0.696 | 0.384 | within noise (80% band reaches 0.80) |
| last six months (night >= 2026-07-01) | 2026-07-01..2026-12-01 | 121 | 93 | 76.9 % | 71.6 to 81.4 % | 0.876 | 0.183 | within noise (80% band reaches 0.80) |

## ASIA PROTECT 0.9 (349 fires, pooled 84.5 %); 60/40 split at night 2026-03-31, 40/60 split at night 2025-10-07
| part | nights | fires | right | share | 80 % band | p(null >=) | p(null <=) | verdict |
|---|---|---|---|---|---|---|---|---|
| first 60% | 2024-07-02..2026-03-26 | 209 | 176 | 84.2 % | 80.7 to 87.2 % | 0.646 | 0.470 | holds |
| last 40% | 2026-03-31..2026-11-30 | 140 | 119 | 85.0 % | 80.7 to 88.5 % | 0.499 | 0.614 | holds |
| first 40% | 2024-07-02..2025-09-26 | 140 | 119 | 85.0 % | 80.7 to 88.5 % | 0.481 | 0.634 | holds |
| last 60% | 2025-10-07..2026-11-30 | 209 | 176 | 84.2 % | 80.7 to 87.2 % | 0.635 | 0.489 | holds |
| last six months (night >= 2026-07-01) | 2026-07-01..2026-11-30 | 84 | 71 | 84.5 % | 78.8 to 88.9 % | 0.573 | 0.559 | holds |

## Plain verdict per cell
- London PAY 0.70: HOLDS out of time. Every part 84.8 to 88.5 %, every band above 0.80, last six months 86.7 %.
- London PAY 0.65: HOLDS out of time as a pooled 80 % cell, with no margin. The later parts are 81.8 / 82.0 / 81.0 %; the earlier parts are 79.6 % (first 60 %) and 78.1 % (first 40 %), each WITHIN NOISE (bands reach 0.80). The cell is a little better recently, not worse.
- Asia PAY 0.75: DOES NOT HOLD out of time in the later data, and is the one to watch. First 60 % = 82.1 %, last 40 % (from 2026-02-13) = 77.6 %, last six months = 76.9 %; the later parts sit below 0.80 and their bands (74.3 to 80.6 %, 71.6 to 81.4 %) only just reach it, so a failure is not proven (a random same-size cut is that low only 6.8 % of the time for the last 40 %, 18 % for the last six months). The first 40 % (81.0 %) and last 60 % (79.8 %) split is mixed. Treat Asia PAY 0.75 as a cell near 0.77 to 0.80 going forward, not 0.80 certain.
- Asia PROTECT_ALT 0.90: HOLDS out of time. Every part 84.2 to 85.0 %, every band lower edge 0.79 to 0.81; last six months 84.5 %. The stable Asia cell.

Descriptive only; the lines were chosen on this same history, so even a part that holds is not a clean out-of-sample test; the forward test is the live vote log. Bands and tripwires for the live count: FORWARD_TEST_EXPECTATIONS_EXGATE_v1.md. Code: serverC /mnt/l2/l2vast/_work_exlon/oot_cells.py; data OOT_CELLS.json.
