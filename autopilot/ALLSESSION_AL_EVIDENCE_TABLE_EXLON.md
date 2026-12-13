# ALLSESSION ASIA AND LONDON EVIDENCE TABLE (EX-LON, 13 Dec 2026; bundle_allsession_al_v2; chain-free: exact K10 per-step tables from EX-GATE v3)

One row per set. Rolling 2026 = fit on the months before each month, scored on that month, one act per trade at the earliest flagged step (60 / 180 / 600 s pre-half, 60-3600 s post-half), exact dollars of acting on the flagged trades only (K10 lots; at K15 the dollars are about 1.5x). Last 8 weeks = fit before 19 Oct 2026. Exact flag row = EX-GATE has replayed the vote flags on the engine (none yet except start_half). Recommendation: DEFAULT = ship at the stated dial; SHIP LOW (BY ORDER) = reads nothing and costs money at LOW (the relay ordered a set per session; remove if Josh prefers OFF); OMIT = recommended.

| set | rolling 2026 LOW | months positive | acted trades | held-out 8w LOW (all rows) | exact flag row | recommendation |
|---|---|---|---|---|---|---|
| ASIA_tighten_pre | -47635 | 4 of 12 | 171 | +8025 (-65510) | n | OMIT recommended (costs -47635 at LOW); ships at LOW only by order |
| ASIA_tighten_pre_025 | -19115 | 7 of 12 | 134 | +4725 (-76080) | n | OMIT recommended (costs -19115 at LOW); ships at LOW only by order |
| ASIA_take | -1500 | 3 of 12 | 13 | -150 (-3425) | n | SHIP LOW (BY ORDER): costs -1500 at LOW over 2026 |
| ASIA_tighten_post | +465 | 6 of 12 | 24 | +220 (+13885) | n | SHIP LOW: no cost shown, reads nothing |
| ASIA_cut_half | -4615 | 6 of 12 | 177 | -4125 (-80295) | n | SHIP LOW (BY ORDER): costs -4615 at LOW over 2026 |
| LONDON_tighten_pre | -8830 | 4 of 9 | 26 | -1805 (+9285) | n | SHIP LOW (BY ORDER): costs -8830 at LOW over 2026 |
| LONDON_tighten_pre_025 | -13775 | 2 of 9 | 22 | +840 (+1285) | n | OMIT recommended (costs -13775 at LOW); ships at LOW only by order |
| LONDON_take | +1710 | 1 of 2 | 1 | -920 (-1225) | n | SHIP LOW: no cost shown, reads nothing |
| LONDON_tighten_post | +0 | 0 of 2 | 0 | -2025 (-2630) | n | SHIP LOW: no cost shown, reads nothing |
| LONDON_cut_half | -9420 | 4 of 9 | 39 | -590 (+8600) | n | SHIP LOW (BY ORDER): costs -9420 at LOW over 2026 |
| ASIA_start_half | +9.3k (2026, on top of the pair, research flags; K15 +10.6k) | positive in all five windows | 118 flagged entries (5%) | +8.0k | y (K10 and K15) | DEFAULT LOW (rank >= 0.95); the one set with an exact row |
| LONDON_start_half | n/a | n/a | n/a | n/a | n | OFF by default (London off on Sunday) |
