# ASIA / LONDON PRE-HALF CHAIN: HALF-CUT FAMILY ON HIGH-SIZE ENTRIES AND THE HIGH-SIZE HALF-ENTRY FORM (EX-LON, 12 Dec 2026; CHAIN LEVEL on the weeks-replay engine trades (32 weeks, replay lots = uncapped), per-trade deltas from the per-second labels; signs and ranks only (exact is about 0.2-0.7 of chain); description of definitions for EX-GATE)

DEFINITIONS PER BOOK (tape): HIGH-size = the larger plan size = lots KO-FIB 18, KO-RVWB 18, AS-PNF 18, LO-CRUDE 24 (LOW 9 / 9 / 9 / 12); stop pts: KO-FIB 30, KO-RVWB 60, AS-PNF 45, LO-CRUDE 90; cap lots (v157+) KO-FIB 16, KO-RVWB 8, AS-PNF 11, LO-CRUDE 5. HIGH iff ER20 (5-min closes) >= 0.40 on the tape (relay: Asia 0.40, London 0.30 live; my London fit says 0.40, see ASIA_LONDON_LOT_RULE_BY_BOOK_EXLON_v2.md).
FAMILY A (half-cut): at clock T in {30, 60, 120} s after the fill, at the first decision second at or after T, once: if the best open profit so far < 0.10 x stop (never up) AND the open loss at the last price >= q x stop, q in {0.25, 0.333}: sell max(1, int(0.5 x lots)) lots at market (+1 s +1 tick); the rest unchanged (stop, target, half at 0.5 T). Chain delta = cut lots x (open points at T - the trade final per-lot points) x $20 (fees equal: the cut lots would pay the exit fee anyway; slippage of +1 tick not charged).
FAMILY B (HIGH-size entry form): enter at half the HIGH lots (whole lots, round half up, min 1); add the second half ONLY if the best open profit reaches 0.25 x stop within 120 s (add at that print: the added lots earn final per-lot points minus the excursion at the add); no add = the trade stays at half size. Chain delta: no proof of life: -(second half) x final points x $20; proof of life: -(second half) x excursion at the add x $20 (the add is worse than entry by the excursion).

## FAMILY A on HIGH-size entries of KO-RVWB, AS-PNF, LO-CRUDE, KO-FIB (pooled)
| rule | HIGH trades | fired | chain delta $ (replay lots) 32 weeks | on the 15 worst days | trades better / worse | delta scaled to cap lots |
|---|---|---|---|---|---|---|
| A: T=30 s, down >= 0.25 stop | 264 | 10 | +13567 | +11430 | 7 / 3 | +9177 |
| A: T=30 s, down >= 0.33 stop | 264 | 5 | +4860 | +3915 | 4 / 1 | +4908 |
| A: T=60 s, down >= 0.25 stop | 264 | 15 | +12037 | +4140 | 11 / 4 | +4670 |
| A: T=60 s, down >= 0.33 stop | 264 | 7 | +697 | +1080 | 4 / 3 | +2580 |
| A: T=120 s, down >= 0.25 stop | 264 | 22 | +11939 | -6241 | 16 / 6 | +10476 |
| A: T=120 s, down >= 0.33 stop | 264 | 15 | -1516 | -6241 | 10 / 5 | +2356 |

## FAMILY A by book (T=60 s, q = 0.25; the HC60 form)
| book | HIGH trades | fired | chain delta $ | 15 worst days | better / worse |
|---|---|---|---|---|---|
| KO-RVWB | 106 | 6 | +6592 | +0 | 4 / 2 |
| AS-PNF | 52 | 3 | +11160 | +3060 | 3 / 0 |
| LO-CRUDE | 50 | 0 | +0 | +0 | 0 / 0 |
| KO-FIB | 56 | 6 | -5715 | +1080 | 4 / 2 |

## FAMILY B (HIGH-size half-entry, add on proof of life best >= 0.25 stop within 120 s), pooled HIGH trades: 264 trades, proof of life on 58 (22%); chain delta -48237 (32 weeks); on the 15 worst days +106567; trades better / worse 103 / 160; scaled to cap lots -11969
| book | HIGH trades | proof of life | chain delta $ | 15 worst days | better / worse |
|---|---|---|---|---|---|
| KO-RVWB | 106 | 22 | -19163 | +36472 | 44 / 62 |
| AS-PNF | 52 | 12 | -43717 | +11970 | 18 / 34 |
| LO-CRUDE | 50 | 4 | -15058 | +37920 | 16 / 34 |
| KO-FIB | 56 | 20 | +29700 | +20205 | 25 / 30 |

CONTEXT: HIGH-size entries of the four books: 264 trades, engine result +235727 (replay lots), the same books LOW-size +374569; the 15 worst days: HIGH-size result -264376 of the four books.
READING (chain, sign and rank; description for EX-GATE's exact cells):
- FAMILY A fires on only 5-22 of the 264 HIGH-size entries (2-8%): most big losers are stopped before the clock or were up at some point (best open profit >= 0.10 stop). Where it fires it is net positive at 30 s and 60 s (q = 0.25: +13.6k and +12.0k replay lots; +9.2k and +4.7k at cap lots), mixed at 120 s (+11.9k overall but -6.2k on the 15 worst days) and thin at q = 0.333. AS-PNF carries most of the 60 s gain (+11.2k, 3 of 3 better), KO-RVWB +6.6k, KO-FIB -5.7k (2 of 6 worse), LO-CRUDE never fires (its HIGH entries are up first). Small and recent-heavy, same character as KO-FIB HC60 (+17.8k exact, +4.9k last 6 weeks).
- FAMILY B (half-entry, add on proof of life) COSTS income (-48.2k chain, -12.0k at cap lots; only 22% of HIGH entries show proof of life, 103 trades better / 160 worse) but cuts the 15 worst days by +106.6k chain: the HIGH-size entries are net PROFITABLE overall (+235.7k) yet carry -264.4k of the four books' result on the 15 worst days. Per book: KO-FIB is the only book where B pays overall (+29.7k; 20 of 56 show proof of life), AS-PNF the most expensive (-43.7k), KO-RVWB -19.2k, LO-CRUDE -15.1k.
- Compare the thirds step-in that lost 65% of income: B here costs about 20% of the HIGH-size result (+235.7k -> about +187k) on chain, a worst-day trade-off, not free.
EXACT CELLS REQUESTED OF EX-GATE (definitions above): (A) half-cut HC30 / HC60 / HC120 x q 0.25 / 0.333 on HIGH-size entries (KO-RVWB, AS-PNF, LO-CRUDE, KO-FIB; live lots at or above the book's high size: 18 / 18 / 24 / 18 before the cap, or ER20 >= threshold) and (B) half-entry plus add on best >= 0.25 stop within 120 s (add at that print, market +1 tick), cap 10k cell, 32 weeks / 13 / history, with worst day and max drawdown. My chain numbers are signs and ranks only.
