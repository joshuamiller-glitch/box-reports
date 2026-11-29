# IR_CAUSAL_RERUN (W-PLAN-AS, relay IRX_ENGINE_VS_TAPE, 29 Nov 2026; research only): the ladder picks re-scored with the CAUSAL entry (event timestamps +1 s)

**BANNER: engine net = UPPER BOUND (entry-timing bias of the event replay, IRX_ENGINE_VS_TAPE.md). This page is the causal re-run: same signals, event time +1 s so the market order is priced at the start of the second AFTER the bar-close second (sets `TL3_DX_<S>_IRX_Z01..Z12_A` from IRX and `TL3_DX_<S>_IRZ_<code>_<T>_<S>_A` from me, 17 cells). LABEL: exact engine, 2 lots, alone, hold to the bell, engine fee $2.36 per 2-lot trade (tick tape $4.84 per lot = $7.32 per trade more), IN-SAMPLE for the choice of cell, EARLIER 2023-04..2025-09, LATER 2025-10..2026-10. ENG = the original event replay (as in all my earlier pages), CAU = causal.**

## 1. Do the shipped brackets survive? (net / weekly DD / full stops; EARLIER net, LATER net)
| book | cell | ENG ALL net / DD / stops | CAU ALL net / DD / stops | CAU EARLIER net | CAU LATER net | CAU worst week | entry advantage of ENG, mean / median pt | survives? |
|---|---|---|---|---|---|---|---|---|
| IRX_AS02 | 6 / 150 | 434 / +38701 / -4992 / 1 | 432 / +38745 / -5542 / 1 | +22996 | +15749 | -5254 | 0.39 / 0.00 | YES: 38.7k, 1 stop |
| IRX_AS02 | 10 / 150 | 419 / +31976 / -11656 / 4 | 416 / +19298 / -14096 / 5 | +11978 | +7321 | -7084 | 0.40 / 0.00 |  |
| IRX_AS06 (continuous) | 12 / 120 | 789 / +75833 / -12311 / 24 | 785 / +30137 / -23682 / 31 | +28132 | +2006 | -6264 | 1.13 / 0.38 |  |
| IRX_AS06 (continuous) | 20 / 120 | 770 / +119213 / -13508 / 36 | 765 / +33695 / -40395 / 46 | +24350 | +9345 | -13216 | 1.15 / 0.38 | **NO**: 33.7k, DD -40.4k, 46 stops |
| IRX_AS06 (continuous) | 4 / 150 | 830 / +48366 / -9477 / 4 | 828 / +29741 / -16275 / 6 | +26133 | +3608 | -10749 | 1.11 / 0.38 | weak: 29.7k, DD -16.3k, LATER +3.6k |
| IRX_AS06 (continuous) | 6 / 150 | 821 / +68842 / -12824 / 7 | 815 / +16747 / -20727 / 11 | +20074 | -3327 | -10109 | 1.12 / 0.38 | **NO**: 16.7k, LATER negative |
| NY06-D | 4 / 120 | 346 / +38973 / -4610 / 1 | 345 / +38541 / -3766 / 0 | +27764 | +10776 | -3427 | 1.61 / 0.88 |  |
| NY06-D | 4 / 150 | 346 / +43888 / -3736 / 0 | 345 / +38541 / -3766 / 0 | +27764 | +10776 | -3427 | 1.61 / 0.88 | YES: 38.5k, 0 stops |
| NY06-D | 25 / 150 | 307 / +76025 / -10799 / 8 | 306 / +44518 / -17642 / 11 | +30670 | +13848 | -7997 | 1.65 / 0.94 | no: 44.5k vs 76.0k, 11 stops |
| IRR_NY09 | 4 / 120 | 646 / +46300 / -6672 / 7 | 645 / +37263 / -8032 / 8 | +20806 | +16457 | -5357 | 2.05 / 1.38 |  |
| IRR_NY09 | 12 / 120 | 594 / +102063 / -9002 / 20 | 604 / +60750 / -16071 / 28 | +66756 | -6006 | -8117 | 2.00 / 1.38 |  |
| IRR_NY09 | 15 / 120 | 576 / +125986 / -7538 / 21 | 586 / +42407 / -23585 / 37 | +48126 | -5719 | -13077 | 2.00 / 1.38 | **NO**: 42.4k, DD -23.6k, 37 stops, LATER NEGATIVE |
| IRR_NY09 | 20 / 120 | 561 / +145056 / -13456 / 29 | 566 / +102334 / -13249 / 35 | +86454 | +15880 | -12677 | 2.02 / 1.38 | partly: 102.3k, DD -13.2k, 35 stops |
| IRR_NY09 | 4 / 150 | 644 / +38945 / -9057 / 6 | 643 / +34953 / -9152 / 6 | +15086 | +19867 | -6452 | 2.05 / 1.38 | YES (tonight): 35.0k, DD unchanged, 6 stops |
| IRR_NY09 | 6 / 150 | 635 / +63031 / -7617 / 8 | 633 / +62206 / -9844 / 7 | +36617 | +25589 | -6272 | 2.03 / 1.38 | YES: 62.2k, DD -9.8k, 7 stops (the causal pick) |
| IRR_NY09 | 8 / 150 | 620 / +68652 / -7820 / 10 | 624 / +79192 / -12517 / 9 | +44108 | +35084 | -5952 | 2.03 / 1.38 | YES: 79.2k, DD -12.5k, 9 stops |
| IRR_NY09 | 10 / 150 | 609 / +83018 / -10787 / 13 | 612 / +75001 / -13580 / 14 | +57401 | +17599 | -5632 | 2.02 / 1.38 |  |
| IRR_NY09 | 12 / 150 | 592 / +96158 / -9427 / 14 | 600 / +55469 / -14155 / 19 | +54088 | +1381 | -11197 | 1.99 / 1.38 |  |
| IRR_NY09 | 15 / 150 | 574 / +118860 / -12106 / 15 | 581 / +39044 / -19117 / 25 | +34541 | +4503 | -11077 | 2.01 / 1.50 |  |
| IRR_NY09 | 20 / 150 | 558 / +136408 / -15386 / 21 | 561 / +105931 / -13419 / 23 | +75469 | +30462 | -10877 | 2.00 / 1.38 | partly: 105.9k, DD -13.4k, 23 stops |
| IRR_NY09 | 25 / 150 | 540 / +125906 / -22794 / 28 | 542 / +100286 / -22504 / 29 | +81682 | +18604 | -10682 | 1.97 / 1.25 |  |
| IRX_NP01 | 20 / 120 | 158 / +26902 / -10009 / 10 | 158 / +32917 / -10304 / 9 | +16206 | +16711 | -4802 | -0.65 / -0.25 |  |
| IRX_NP01 | 25 / 120 | 156 / +20932 / -16543 / 12 | 156 / +32797 / -12081 / 10 | +16310 | +16486 | -4802 | -0.66 / -0.25 |  |
| IRX_NP01 | 4 / 150 | 174 / +15519 / -4352 / 0 | 174 / +22959 / -2827 / 0 | +15285 | +7675 | -2827 | -0.70 / -0.25 | YES (no bias) |
| IRX_NP01 | 6 / 150 | 172 / +26059 / -4192 / 0 | 171 / +31576 / -2827 / 0 | +22962 | +8614 | -2827 | -0.71 / -0.25 | YES: 31.6k, 0 stops, DD -2.8k |

## 2. Re-scored picks (pick on CAUSAL EARLIER net / DD, read CAUSAL LATER)
- **NY09: the 15 / 120 recommendation does NOT hold. Causal: 15 / 120 = 42.4k (engine 126.0k), weekly DD -23.6k (engine -7.5k), 37 full stops, LATER -5.7k.** Its neighbours 12 / 120 (60.8k, LATER -6.0k) and 12 / 150 (55.5k, LATER +1.4k) also fail LATER. The causal ladder at the 150 stop is NOT monotone: T 4 35.0k / T 6 62.2k / T 8 79.2k / T 10 75.0k / T 12 55.5k / T 15 39.0k / T 20 105.9k / T 25 100.3k, weekly DD -9.2k / -9.8k / -12.5k / -13.6k / -14.2k / -19.1k / -13.4k / -22.5k. **The one robust improvement is a modest target: 6 / 150 (causal 62.2k vs 35.0k at 4 / 150, weekly DD -9.8k vs -9.2k, 7 stops vs 6, EARLIER 36.6k, LATER 25.6k, DD -9.3k) and 8 / 150 (79.2k, DD -12.5k, 9 stops, LATER 35.1k): IRX's clean 6 / 150 pick is confirmed.** 20 / 150 (105.9k, LATER 30.5k, DD -13.4k, 23 stops) is the large-target cell that survives, with the 150 stop; I do not recommend it without a second look (the neighbours T 12-15 are weak, so it reads as a spike).
- **NY09 4 / 150 vs 15 / 120: 4 / 150 survives (35.0k causal vs 38.9k engine), 15 / 120 does not.** Ship 6 / 150 (or keep 4 / 150).
- **NP01: 6 / 150 survives and improves on 4 / 150 (causal 31.6k vs 23.0k, DD -2.8k both, 0 full stops).** NP01 shows no entry bias (the engine enters 0.7 pt WORSE than the causal fill): its engine nets are not inflated; the causal nets are higher.
- **AS06: 20 / 120 does NOT hold (33.7k vs 119.2k, DD -40.4k, 46 stops); 4 / 150 holds weakly (29.7k causal vs 48.4k engine, weekly DD -16.3k vs -9.5k, LATER only +3.6k).** 6 / 150 fails LATER (-3.3k). Keep 4 / 150 if the book is built at all; its causal DD is 1.7x.
- **AS02 6 / 150 holds (38.7k causal vs 38.7k engine, 1 stop); 10 / 150 does not (19.3k, DD -14.1k).** **NY06-D 4 / 150 holds (38.5k causal vs 43.9k engine, 0 stops, DD -3.8k).**

## 3. Does the bias hit larger targets less? NO (NY09, 150 stop)
Engine minus causal ALL-months net, per trade, and as a share of the engine net: T 4: +$6 per trade (-10%); T 6: +$1 (-1%); T 8: -$17 (causal HIGHER, +15%); T 10: +$13 (-10%); T 12: +$68 (-42%); T 15: +$138 (-67%); T 20: +$54 (-22%); T 25: +$47 (-20%). **The mean entry advantage of the engine is the same ~2.0 pt at every target (median 1.4 pt), i.e. 50% of a 4 pt target and 13% of a 15 pt target, yet the net lost per trade is SMALL at 4-10 pt and LARGE at 12-15 pt.** The size of the loss is not set by the entry price shift relative to the target: the early entry (before the bar-close signal exists) catches the immediate move in the signal direction, and what that move is worth depends on how the bracket interacts with it (the 4-8 pt targets are reached in seconds either way; the 12-15 pt targets need the move that the early entry was positioned for). AS06 (mean advantage 1.1 pt): 4 / 150 -38%, 6 / 150 -76%, 12 / 120 -60%, 20 / 120 -72%. NY06-D (1.65 pt): 25 / 150 -41% against 4 / 150 -12%. So larger targets are MORE exposed to the bias in dollars and in share of net on NY09, AS06 and NY06-D: the hypothesis "1 pt matters less on 15 pt than on 4 pt" is false for net, because the bias works through trade selection and the bracket path, not only through the entry price. NP01 and AS02 (advantage <= 0.4 pt or negative) show no effect at any target.

## 4. What changes in the earlier pages
- IR_TARGET_LADDER.md and IRX_NY09_T15_PACK.md: the 15 / 120 recommendation and the AS06 20 / 120 recommendation are WITHDRAWN; their engine nets are upper bounds and the causal rows above replace them. The joint five-book row must be recomputed with causal cells (tonight: NY09 4 / 150 35.0k, NY06-D 4 / 150 38.5k, AS02 6 / 150 38.7k, AS06 4 / 150 29.7k, NP01 4 / 150 23.0k = 164.9k causal (sum of five alone runs) vs 185.4k engine; with NY09 6 / 150 and NP01 6 / 150 instead of 4 / 150: 200.8k causal. Weekly DD of the causal joint row not yet computed).
- The ten-book plan: only NY09 6 / 150 and NP01 6 / 150 are clean income improvements on the causal basis; the 10-25 pt NY09 / AS06 cells are not.
