# EX_NYPM SIZE-NEUTRAL WHOLE-BOOK TABLE (2311Z)

Exact sets with the EX-STOP size-neutral hook (every market fill at the 1-lot price; layers at real lots); sums of exact daily series; 37 months 2023-09..2026-10 minus 2025-11; engine numbers; in-sample. Last 13 / 26 weeks = sum of the last 13 / 26 weekly P&L.

| row | months complete (AS/LO/NY/NP) | income | max DD | worst week | income per DD | last 26 weeks | last 13 weeks |
|---|---|---|---|---|---|---|---|
| v82 d1 (SN x1) | 42/37/37/37 | +3935k | 43.4k | -28.4k | 90.7 | +865k | +381k |
| v83 (d1 + Asia delay 15) | 42/37/37/37 | +3908k | 38.0k | -27.2k | 102.8 | +850k | +384k |
| v84 base x1 (MX16 15 + N0122 60) | 42/37/37/37 | +3925k | 38.2k | -24.1k | 102.8 | +860k | +391k |
| v84 x2 | 42/37/37/37 | +7637k | 77.8k | -50.7k | 98.2 | +1653k | +732k |
| v84 x3 | 42/37/37/37 | +11314k | 115.2k | -74.9k | 98.2 | +2488k | +1122k |
| v84 x5 | 42/37/37/37 | +18585k | 192.3k | -125.6k | 96.6 | +4090k | +1829k |
| label only (non-size-neutral, v84 base, earlier engine) | | +3,803k | 38.8k | -24.3k | 98.0 | | |

Size-neutral x1 is within 0.5% of the charged numbers; the ladder is linear: income per DD 102.8 at x1, 98.2 at x2 and x3, 96.6 at x5 (layers, lot rounding; stack caps in the ladder sets follow the older builders, see below). Sums differ from EX-STOP's SN1 line by 12k (+3,935k vs +3,923k for d1) because I take each session's exact daily series on its own month list restricted to 2023-09..2026-10; DD and worst week match (43.4k, -28.4k).

## 2325Z items: fixed dollar constants left in the sets (read from the set JSONs; agrees with EX-STOP section 16.3)

| session | constant | value in set | scales with lots? | note |
|---|---|---|---|---|
| NY AM | stack loss cap (lay_hooks stack_caps, sum of 5 books) | 28,800 in R2_NY_cap | no, static dollars | ladder sets differ: R5_NY20 70,400 = 28,800 x 44/18, R11_NY3 105,600 = 28,800 x 66/18 (older builder: x total lots / 18; EX-STOP exact_build3 fixed to x k) |
| NY AM | per-stream day caps [72,000, 21,600] on all 5 streams | same pair copied on every stream, in every ladder set | no | stays fixed at x2/x3/x5 in R5/R11 sets |
| NY PM | stack profit cap | 11,200 in R2_NPd (d1), in live TL3_DX_NP_SBK2_F2 | no | R5_NP20 11,200 (fixed, not scaled), R9_NP3 33,600 (3x), R9_NP5 56,000 (5x): R5_NP20 is the odd one |
| NY PM | per-stream day caps [84,000, 25,200] | same pair on both streams, all ladder sets | no | fixed at every scale |
| NY PM | stack halt Y 6,000 | dl_hooks stack | already per lot per book (threshold = -Y x the book's base lots) | scales automatically; do not multiply again |
| Asia | stack loss cap | 28,800 (R2_AS), 86,400 in R9_AS3 | no; builders recompute 6R (R = stop x $20 x lots, median over books) | 28,800 = 6 x 4,800 at d1 lots |
| London | stack loss cap | 21,600 (R2_LO_cap), 64,800 in R11_LO3 | no; 6R rule | 21,600 = 6 x 3,600 |
| Asia / London | per-stream caps | 3e12 = off | | |

## Item 2: were 11,200 and 28,800 the d1 values at 4+6 and 22 lots?

No, they are both live-set leftovers. NY PM: R2_NPd has lots MF2 2/4 and MF3 3/6, peak 4+6 = 10; the 11,200 is identical to the live set TL3_DX_NP_SBK2_F2, which has lots 3/6 and 3/6 (peak 6+6 = 12). So 11,200 was tuned at the live 12 lots and was not rescaled to the d1 10 lots (proportional would be 9,333). NY AM: R2_NY_cap lots 4/4/1/5/8 = 22; the 28,800 equals the live NY AM J1G cap at lots 6/2/2/4/4 = 18 (proportional 35,200; 6 x median book R at d1 lots = 36,000). EX-STOP's size-neutral variants (NY AM 35,200 / off; NY PM 9,333 / off) all give d1 +3,923k / DD 43.4k / worst week -28.4k unchanged to the dollar: neither stop binds on d1, so v85's scaling is cost-free at d1 lots.

## Item 3: does a multiple-of-R form test better?

Not on the d1 history: because the stops do not bind, any form (fixed, x lots, 6R) gives identical results, so there is nothing to choose between on performance; choose on principle. 6R (6 x median over the ON books of stop x $20 x lots in force) is the form already used by the Asia and London builders and reproduces their values exactly (28,800 and 21,600); at d1 lots NY AM 6R = 36,000. It is invariant to adding or removing a small book and scales with a lots ladder when the median book lots scales. The x-total-lots/18 form in the older R5/R11 builders over-scales when books of different sizes are added. Recommended build: NY AM stack loss = 6R, NY PM profit stop = 11,200 x lots in force / 12, stream caps = pair x stream lots / tested stream lots.

NOT YET DONE: the size-neutral risk-parity weight re-search (needs the round-2 weight grid re-run on SN sets); next.
