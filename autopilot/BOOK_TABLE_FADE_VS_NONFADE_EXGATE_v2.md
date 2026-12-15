# BOOK_TABLE_FADE_VS_NONFADE_EXGATE_v2 (EX-GATE, v2 of 1730Zb: NY PM delta-divergence book classed as FADE by its trigger name; DRAFT book types, for Josh to correct; v1 unchanged)
Basis: the Asia cluster list in the AL pages (KO-FIB, KO-RVWB, AS-PNF, AS-RSI, KO-FADE, AS-FADE are counted together as the fade / level cluster); everything else is a GUESS FROM THE BOOK NAME and is marked '?'. Entries are the bare-replay rows of the V2b tables (roll days out).
| session | book | entries | draft type | confidence | trail rule applies? |
|---|---|---|---|---|---|
| NY AM | NY-FIB | 891 | level (Fibonacci) | name | no (Question B) |
| NY AM | NY-NODE | 473 | level (volume node) | name | no (Question B) |
| NY AM | NY-BOLL | 248 | fade / band | name | no (Question B) |
| NY AM | NY-OFI | 564 | non-fade (order-flow imbalance) | ? | yes |
| NY AM | NY-EMA | 234 | non-fade (EMA trend / pullback; could be dip-buy) | ? | yes (flag if dip-buy) |
| NY AM | konma04 | 1,104 | non-fade (moving-average) | ? | yes |
| NY AM | konmc01 | 429 | non-fade | ? | yes |
| NY AM | KO-NK2 | 451 | non-fade | ? (unknown) | yes |
| NY PM | NP-DELTA | 942 | FADE (delta-divergence trigger; relay 1730Zb) | relay (trigger name) | no (Question B) |
| NY PM | KO-NPA04 | 789 | non-fade | ? | yes |
| NY PM | NP-DOW | 612 | non-fade | ? | yes |
| NY PM | NP-BOND | 338 | non-fade (rates cross-market) | ? | yes |
| London | LO-BOND | 1,311 | non-fade (rates cross-market) | ? | yes |
| London | LO-CRUDE | 795 | non-fade (crude cross-market) | ? | yes |
| London | kolnb09 | 748 | non-fade | ? (unknown) | yes |
| Asia | AS-FADE | 2,184 | fade | AL cluster | no |
| Asia | KO-FADE | 371 | fade | AL cluster | no |
| Asia | KO-FIB | 1,265 | level | AL cluster | no |
| Asia | AS-PNF | 1,072 | level (point-and-figure) | AL cluster | no |
| Asia | AS-RSI | 502 | fade (RSI) | AL cluster | no |
| Asia | KO-RVWB | 1,356 | level / VWAP band | AL cluster | no |
| Asia | KO-V3B16 | 397 | non-fade | ? (unknown) | yes |
My earlier draft in the plan page listed KO-RVWB as non-fade; the AL cluster puts it with the fades, and I follow the cluster. Please correct the '?' rows; the rule tables are by book, so a correction only moves rows between the two baselines.
v2 change: NP-DELTA is now fade (NY PM); the other rows are as in v1. Entry-model tables from the next run treat NP-DELTA as a fade: its non-fade baseline is the 3-minute trail rule, its fade baseline the state-only table.
