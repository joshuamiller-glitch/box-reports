# ASIA_LONDON_PREHALF_RATIO_CAPLOTS_EXLON_v2 (EX-LON, 12 Dec 2026; NEW NAME for the corrected file per the add-only rule: identical to the in-place corrected ASIA_LONDON_PREHALF_RATIO_CAPLOTS_EXLON.md; the cap row's saved dollars are +193,687 (ratio 1.20), not -193,687; use this file name)
# ASIA / LONDON PRE-HALF RATIO AT CAP-10k LOTS (EX-LON, 12 Dec 2026; CHAIN LEVEL, 32 weeks Asia + London weeks-replay trades scaled to the cap-10k lots: lots = min(replay lots, cap table); result per lot unchanged; ratio = income lost / worst-day dollars saved (EX-NYPM basis: NY / NP cap 409k lost / 289.7k saved = 1.4); worst days = the 15 worst Asia + London days AT CAP LOTS (and the 15 uncapped worst days for the cap row); signs and ranks only, exact about 0.2-0.7 of chain)

| piece | income lost (32 weeks) | worst-day dollars saved (15 worst days) | ratio lost / saved | note |
|---|---|---|---|---|
| the CAP itself (all books, vs replay lots) | 231689 | 193687 | 1.20 | on the 15 worst days of the uncapped replay; income +915022 -> +683333 |
| half-cut A: T=30 s, q=0.250 (HIGH-size KO-RVWB, AS-PNF, LO-CRUDE, KO-FIB) | -8935 | 3520 | n/a: income GAIN | fires on HIGH entries only |
| half-cut A: T=30 s, q=0.333 (HIGH-size KO-RVWB, AS-PNF, LO-CRUDE, KO-FIB) | -4665 | 1320 | n/a: income GAIN | fires on HIGH entries only |
| half-cut A: T=60 s, q=0.250 (HIGH-size KO-RVWB, AS-PNF, LO-CRUDE, KO-FIB) | -4050 | 960 | n/a: income GAIN | fires on HIGH entries only |
| half-cut A: T=60 s, q=0.333 (HIGH-size KO-RVWB, AS-PNF, LO-CRUDE, KO-FIB) | -2130 | 960 | n/a: income GAIN | fires on HIGH entries only |
| half-cut A: T=120 s, q=0.250 (HIGH-size KO-RVWB, AS-PNF, LO-CRUDE, KO-FIB) | -10605 | -795 | n/a: income GAIN | fires on HIGH entries only |
| half-cut A: T=120 s, q=0.333 (HIGH-size KO-RVWB, AS-PNF, LO-CRUDE, KO-FIB) | -2485 | -795 | n/a: income GAIN | fires on HIGH entries only |
| half-entry B (HIGH-size, add on best >= 0.25 stop within 120 s) | 8913 | 36890 | 0.24 | second half = cap lots - round half up(cap lots / 2) |
| &nbsp;&nbsp;B on KO-RVWB only | 8517 | 7760 | 1.10 | cap lots 8 |
| &nbsp;&nbsp;B on AS-PNF only | 24287 | 5975 | 4.06 | cap lots 11 |
| &nbsp;&nbsp;B on LO-CRUDE only | 2510 | 5435 | 0.46 | cap lots 5 |
| &nbsp;&nbsp;B on KO-FIB only | -26400 | 17720 | n/a | cap lots 16 |

CONTEXT: HIGH-size entries of the four books at cap lots: 264 trades, result +120043; the four books LOW-size at cap lots +302931; 15 worst Asia / London days at cap lots: day totals -590399 (uncapped -764827).
READING: a ratio below 1 means the piece saves more worst-day dollars than the income it costs (the cap on NY / NP is 1.4); above 1 the opposite. Where the income lost is negative the piece gains income (ratio not defined). At cap lots most high-size entries are already cut (KO-RVWB HIGH 18 -> 8, LO-CRUDE 24 -> 5, AS-PNF 18 -> 11, KO-FIB 18 -> 16), so the half-entry and half-cut act on smaller tickets than the replay-lot file.
SUMMARY (EX-LON, chain, cap-10k lots, 32 weeks Asia + London): the CAP itself costs 231.7k of income (+915.0k -> +683.3k) and saves 193.7k on the 15 worst uncapped days: ratio 1.20 (EX-NYPM NY / NP: 1.4). HALF-ENTRY B on HIGH-size entries costs only 8.9k of income at cap lots and saves 36.9k on the 15 worst days at cap lots: ratio 0.24 pooled; by book KO-FIB GAINS income (+26.4k) and saves 17.7k, LO-CRUDE 0.46, KO-RVWB 1.10, AS-PNF 4.06 (AS-PNF is the expensive book). HALF-CUT A GAINS income at cap lots on every clock tested (+2.1k to +10.6k) and saves +1.0k to +3.5k on the worst days at 30 / 60 s (-0.8k at 120 s): no ratio, it pays for itself. The table row for the cap in the first version of this file shows the saved dollars with the wrong sign (-193,687); the correct figure is +193,687 (ratio 1.20): this note supersedes that cell.
