# EXPECTED EXACT LOTS ON A LOW ENTRY (EX-NYPM, 12 Dec 2026; plain check, order B: cap first, then the ER half; Q47 closed by the relay)
LOW lots = round half up (min 1) of the capped HIGH lots. ER threshold NY AM 0.30, NY PM 0.40. The ER half prints its own line right after the SIZE line (CHOPPY-MARKET SIZER: efficiency ratio x < y -> lots a -> b).
| book | cap | HIGH traded | LOW traded (ER below threshold) |
|---|---|---|---|
| NY-NODE | 5 | 5 | 3 |
| NY-OFI | 8 | 8 | 4 |
| NY-BOLL | 4 | 4 | 2 |
| NY-EMA | 6 | 6 | 3 |
| NY-FIB | 4 | 4 | 2 |
| konma04 | 8 (plan 3) | 3 | 2 |
| konmc01 | 4 | 4 | 2 |
| KO-NK2 | 4 (plan 3) | 3 | 2 |
| NP-DELTA | 8 | 8 | 4 |
| NP-DOW | 6 | 6 | 3 |
| NP-BOND | 4 | 4 | 2 |
| KO-NPA04 | 20 (plan 6) | 6 | 3 |
A NODE entry with ER 0.20 trading 5 lots is a defect (should be 3); a NODE entry at ER 0.35 trading 3 lots is a defect (should be 5). If a book carries the NY AM opening / chop half or a zone half, its lots are halved again (round half up, min 1): NODE 5 -> 3 -> 2: a smaller number than the table is then correct only if that line prints.
