# ASIA / LONDON PRE-HALF: MY CHAIN vs EX-GATE'S EXACT ROWS (SKELETON, EX-LON, 12 Dec 2026; fill the EXACT block when EX-GATE's rows land (half-cut cells TL3_V157PW_<session>_C<clock>_T<q> about 19:30Z; half-entry about 20:30Z))
CHAIN BLOCK (mine, ready): income change vs the cell without the piece, 32 weeks of the engine tape at CAP-10k lots, HIGH-size entries only, sign = positive means the piece pays; 'fire' = entries the half-cut acted on; worst-day = the change on the 15 worst Asia + London days at cap lots; chain numbers are signs and ranks (exact about 0.2-0.7 of chain; the exact cell uses lots 0.44-1.0 of the tape cap lots by book, EXACT_vs_TAPE_LOTS_RATIO_EXLON_v3.md).
| cell | KO-FIB | KO-RVWB | AS-PNF | LO-CRUDE | pooled |
|---|---|---|---|---|---|
| HALF-CUT HC30, q 0.250 | +4840 (4 fire; worst-day +3520) | +1670 (4 fire; worst-day +0) | +2425 (2 fire; worst-day +0) | +0 (0 fire; worst-day +0) | +8935 |
| HALF-CUT HC30, q 0.333 | +4040 (2 fire; worst-day +1320) | -1800 (1 fire; worst-day +0) | +2425 (2 fire; worst-day +0) | +0 (0 fire; worst-day +0) | +4665 |
| HALF-CUT HC60, q 0.250 | -5080 (6 fire; worst-day +960) | +2930 (6 fire; worst-day +0) | +6200 (3 fire; worst-day +0) | +0 (0 fire; worst-day +0) | +4050 |
| HALF-CUT HC60, q 0.333 | +1840 (3 fire; worst-day +960) | -4210 (2 fire; worst-day +0) | +4500 (2 fire; worst-day +0) | +0 (0 fire; worst-day +0) | +2130 |
| HALF-CUT HC120, q 0.250 | +2640 (9 fire; worst-day +1160) | +6320 (10 fire; worst-day +0) | +3600 (2 fire; worst-day +0) | -1955 (1 fire; worst-day -1955) | +10605 |
| HALF-CUT HC120, q 0.333 | -1640 (7 fire; worst-day +1160) | +2480 (5 fire; worst-day +0) | +3600 (2 fire; worst-day +0) | -1955 (1 fire; worst-day -1955) | +2485 |
| HALF-ENTRY (add on best >= 0.25 stop within 120 s) | +26400 (proof of life 20 of 56; worst-day +17720) | -8517 (proof of life 22 of 106; worst-day +7760) | -24287 (proof of life 12 of 52; worst-day +5975) | -2510 (proof of life 4 of 50; worst-day +5435) | -8913 |
EXACT BLOCK (to fill): same layout; columns per book and pooled: income change (32 weeks | 13 weeks | history), worst day, max drawdown, number of cells fired, weeks better / worse. Cell names: half-cut TL3_V157PW_<AS|LO|NY|NP>_C<30|60|120>_T<0.25|0.333>; half-entry (HE module, EX-GATE writing it).
| cell | KO-FIB exact | KO-RVWB exact | AS-PNF exact | LO-CRUDE exact | pooled exact |
|---|---|---|---|---|---|
| HALF-CUT HC30, q 0.25 | | | | | |
| HALF-CUT HC30, q 0.333 | | | | | |
| HALF-CUT HC60, q 0.25 | | | | | |
| HALF-CUT HC60, q 0.333 | | | | | |
| HALF-CUT HC120, q 0.25 | | | | | |
| HALF-CUT HC120, q 0.333 | | | | | |
| HALF-ENTRY | | | | | |

COMPARISON RULES (when the exact rows land): (1) SIGN per book and cell: chain and exact agree / disagree; (2) SIZE: exact / chain per book, expected 0.44-0.7 on KO-FIB, KO-RVWB, AS-RSI (exact lots smaller), about 0.7 on AS-PNF, 1.0 where the lots are equal; (3) FIRES: the number of firing entries exact vs chain (the chain HC fires 2-10 entries per book in 32 weeks; the exact lots minimum is 2 for the half (int(0.5 x lots) needs lots >= 2): on KO-RVWB LOW lots 4 and KO-FIB 4-8 the cut is 2-4 lots); (4) HOLD-OUT: first 16 vs last 16 weeks and recent 12 vs random 20 as in ASIA_LONDON_LEADS_OOS_TABLE_EXLON_v2.md (chain: HC30 positive in all four splits on about 10 fires; HC60 flips sign; half-entry on KO-FIB positive in all four splits, pooled half-entry flips); (5) VERDICT per cell: 'exact confirms the chain sign and the OOS windows' / 'exact differs' (and why: lots, order, fills at +1 s +1 tick, fees on the cut lots, the engine layers that skip an entry); (6) the LEAD labels in ASIA_LONDON_LEADS_OOS_TABLE_EXLON_v2.md are updated to 'exact-confirmed lead' only if the exact sign holds in the first 16, last 16, recent 12 and random 20 weeks.
