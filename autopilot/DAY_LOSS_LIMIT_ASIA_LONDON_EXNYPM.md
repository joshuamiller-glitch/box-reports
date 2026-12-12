# DAY-LOSS LIMIT PER SESSION: ASIA-ONLY AND LONDON-ONLY (EX-NYPM, 12 Dec 2026; DESCRIPTION; path; observed legs of the 22 books (same legs as EX-LON's engine-tape lists, day = start-date label), cap-10k lots; no new entries in the session once ITS OWN closed P/L of the day (the session's trades only) reaches -X; open trades run; A = closed trades only, B = + banked halves; the live build may not have a day limit: relay question 39; in-sample 32 weeks)

| session | variant | limit | worst day | 15 worst days sum | session income | income change | days that fire |
|---|---|---|---|---|---|---|---|
| Asia | none | - | -62515 | -569202 | +713544 | 0 | 0 |
| Asia | A | 20k | -28045 | -379806 | +677499 | -36045 | 32 |
| Asia | A | 30k | -40505 | -513839 | +686644 | -26901 | 13 |
| Asia | A | 40k | -49080 | -565583 | +717163 | +3619 | 6 |
| Asia | B | 20k | -28045 | -380612 | +674789 | -38755 | 31 |
| Asia | B | 30k | -40505 | -513839 | +686644 | -26901 | 13 |
| Asia | B | 40k | -49080 | -565583 | +717163 | +3619 | 6 |
| London | none | - | -24138 | -155260 | +49328 | 0 | 0 |
| London | A | 20k | -24138 | -155260 | +49328 | +0 | 0 |
| London | A | 30k | -24138 | -155260 | +49328 | +0 | 0 |
| London | A | 40k | -24138 | -155260 | +49328 | +0 | 0 |
| London | B | 20k | -24138 | -155260 | +49328 | +0 | 0 |
| London | B | 30k | -24138 | -155260 | +49328 | +0 | 0 |
| London | B | 40k | -24138 | -155260 | +49328 | +0 | 0 |
| NY AM | none | - | -30875 | -285268 | +267194 | 0 | 0 |
| NY AM | A | 20k | -32260 | -303124 | +247859 | -19335 | 6 |
| NY AM | A | 30k | -30875 | -285268 | +267194 | +0 | 0 |
| NY AM | A | 40k | -30875 | -285268 | +267194 | +0 | 0 |
| NY AM | B | 20k | -32260 | -303124 | +247859 | -19335 | 6 |
| NY AM | B | 30k | -30875 | -285268 | +267194 | +0 | 0 |
| NY AM | B | 40k | -30875 | -285268 | +267194 | +0 | 0 |
| NY PM | none | - | -28989 | -281847 | +239833 | 0 | 0 |
| NY PM | A | 20k | -24861 | -277209 | +244471 | +4638 | 2 |
| NY PM | A | 30k | -28989 | -281847 | +239833 | +0 | 0 |
| NY PM | A | 40k | -28989 | -281847 | +239833 | +0 | 0 |
| NY PM | B | 20k | -24861 | -277209 | +244471 | +4638 | 2 |
| NY PM | B | 30k | -28989 | -281847 | +239833 | +0 | 0 |
| NY PM | B | 40k | -28989 | -281847 | +239833 | +0 | 0 |

## (2) WHAT THE NY-ONLY 20k LIMIT REMOVES (variant A, NY AM + NY PM pooled, cap 10k): 75 trades removed on 17 days: total -14080 (the limit saves +14080 by removing them: they were net losers); winners removed 44 (+118996), losers removed 31 (-133076)

| book | removed trades | their $ | winners | losers |
|---|---|---|---|---|
| KO-NK2 | 1 | +1105 | 1 | 0 |
| KO-NPA04 | 20 | -3705 | 12 | 8 |
| NP-BOND | 5 | +4436 | 2 | 3 |
| NP-DELTA | 25 | -14856 | 12 | 13 |
| NP-DOW | 12 | -19290 | 6 | 6 |
| NY-BOLL | 2 | +5905 | 2 | 0 |
| NY-EMA | 1 | +2035 | 1 | 0 |
| konma04 | 7 | +3830 | 6 | 1 |
| konmc01 | 2 | +6460 | 2 | 0 |

by session: NP 62 trades -33415; NY 13 trades +19335; the removed trades after the first -20k include 0 trades at the HIGH size lots (>= the book max)

five largest removed losers: 2025-05-30 NP-DOW -9660; 2025-05-30 NP-DELTA -9640; 2026-10-26 NP-DELTA -9560; 2025-05-30 NP-DOW -9540; 2026-01-14 NP-DELTA -9520; five largest removed winners: 2026-10-01 NP-BOND +9930; 2026-06-26 NP-DELTA +7484; 2026-06-26 NP-DELTA +7467; 2026-10-01 NP-DELTA +7467; 2025-05-30 NP-DELTA +7449