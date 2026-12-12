# K15 BANDS ON EX-GATE'S EXACT K15 BASE (EX-LON, v2, 12 Dec 2026; v1 chain bands stay): Asia WITHOUT the clip and WITHOUT the pair, London K15 base
Source: EXGATE_K15_BASE_pernight_{AS,LO}_v1.csv (exact engine, night = exit time in ET + 6 h, 2024-07..2026-12). The lots table of K15_LOTS_AND_BANDS_EXLON.md (v1) stands. Asia KC15 (with the clip) and the KC15 + pair row are still running at EX-GATE: this table is the base cell, bigger than the live Asia (clip halves KO-FIB and AS-RSI on wide-range entries; the pair halves from the third counted stop).
| session / window | nights | entries a night (median, 10-90 %) | night net p10 / median / p90 | 5th percentile night (fail-line candidate) | worst night | max drawdown | largest single trade |
|---|---|---|---|---|---|---|---|
| ASIA K15 base, since 14 Sep 2026 | 60 | 14 (10-25) | -34.5k / -1.6k / +41.5k | -44.7k | -58.9k | 182.8k | -14.6k |
| ASIA K15 base, last 25 nights | 25 | 19 (10-27) | -36.8k / -5.3k / +32.8k | -46.7k | -58.9k | 170.4k | -14.6k |
| ASIA K15 base, all history 2024-07..2026-12 | 610 | 10 (5-19) | -20.2k / +1.0k / +33.7k | -31.0k | -69.8k | 187.6k | -14.8k |
| LONDON K15, since 14 Sep 2026 | 53 | 5 (1-9) | -5.7k / +1.2k / +8.6k | -9.9k | -22.6k | 62.2k | -14.5k |
| LONDON K15, last 25 sessions | 25 | 3 (1-9) | -4.9k / -0.6k / +3.9k | -5.3k | -22.6k | 45.4k | -14.5k |
| LONDON K15, all history | 603 | 4 (2-9) | -6.6k / -0.0k / +8.6k | -10.2k | -41.4k | 155.8k | -16.5k |
FAIL LINES for night 1 (a night at or beyond the worst of the recent window is a defect until shown otherwise): Asia base K15: worse than -58.9k (worst of the last 60 nights; all history -69.8k); with the live clip and pair the Asia night is smaller (K10 pair row: worst night -33.3k with M-SIZE+pair at K10): wait for the KC15 + pair row. London K15: worse than -22.6k (last 53 sessions; all history -41.4k).
CHAIN (v1) vs EXACT: Asia chain K15 (clip-less base scaled from the K10 KC10 list, with the clip) said worst night -52.2k and drawdown 150k; the exact K15 base without the clip is -58.9k / 183k since 14 Sep (the extra comes from the missing clip); London chain -42.8k all history vs exact -41.4k (close), last 25 sessions chain -15.2k vs exact -22.6k (the chain list ended earlier).
