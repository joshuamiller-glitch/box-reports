# EX_V105_FADES - fade-in-every-session audit on v105 (+ LNG03 x2 ext15tr50) (EX-FIT, 2026-12-04 16:14Z; research only)

**FIRST LINE: fades are in the mix in three of the four sessions but small: Asia 2.2% of session-mix income (N0122), London 1.0% (LNH07; LNG03 would add 1.2% by trigger definition), NY PM 10.6% (NP-DOW, NPA10); NY AM has NO fade. Best NY AM fade candidate on v105 = NFA x1 (the inverted renko momentum-vote cell): +110k (+2.6%), DD 24.65k (v105 26.03k, -1.4k), ww -18.19k, held-out 7 / 6, luck 30, WF 72 / 88 / 92%; it fails Josh's knock-out on its delta (H1 = 23-32% of H0, both boundaries) and the first-half fit, so no NY AM fade passes the full gate stack yet.**
Method (code/ex_fit/r496_fade.py): class by behaviour, not by name: every in-sample trade of the v105 books (Asia R454 key set, London R490 with LNG03 ext15tr50 x2, NY AM R437, NY PM R263) is labelled by the NQ move in the 5 minutes before the signal (1-second box feed): FADE = mean prior move WITH the trade below zero and more than 55% of the trades against the prior move; with-trend = mean above zero and under 45% against; else mixed. P&L = gross minus $4.84 per lot; "60 worst days" = the 60 worst trading days of the whole book.
| book | session | trades | mean prior 5-min move with the trade (pts) | share against | class | income k | share of income | P&L on the 60 worst book days k | share of the 60-day loss |
|---|---|---|---|---|---|---|---|---|---|
| N0122 | Asia | 429 | -7.9 | 89% | FADE | 94 | 2.2% | -3.3 | 0.4% |
| MX16 | Asia | 1154 | +9.6 | 33% | with-trend | 391 | 9.2% | -117.6 | 15.7% |
| N0083 | Asia | 738 | +6.4 | 23% | with-trend | 309 | 7.3% | -52.4 | 7.0% |
| MX02 | Asia | 1109 | +2.7 | 39% | with-trend | 141 | 3.3% | -29.6 | 3.9% |
| V3C18d15 | Asia | 793 | +16.9 | 0% | with-trend | 171 | 4.0% | -9.9 | 1.3% |
| V3B16 | Asia | 504 | +9.1 | 19% | with-trend | 119 | 2.8% | -16.0 | 2.1% |
| LNH07 | London | 1013 | -5.9 | 82% | FADE | 43 | 1.0% | -8.1 | 1.1% |
| LNG03 (ext15tr50 x2) | London | 709 | +3.0 | 36% | with-trend by this proxy; FADE by trigger (tape-run fade) | 53 | 1.2% | -5.3 | 0.7% |
| LNB07 / LNB09 / LNC08 / LNB04 / LNA03 | London | 473-1102 | +4 to +18 | 3-35% | with-trend | 73-111 each | 1.7-2.6% each | -2.4 to -37.6 | |
| NMD03 | NY AM | 454 | +53.8 | 0% | with-trend | 571 | 13.5% | -64.3 | 8.6% |
| NMC01 / NMA06 / NY-FIB / NMA04 | NY AM | 564 / 572 / 2455 / 1337 | +17 to +42 | 3-26% | with-trend | 51-339 | 1.2-8.0% | -31 to -63 | 4-8% each |
| NP-DOW | NY PM | 1115 | -20.2 | 92% | FADE | 382 | 9.0% | -91.9 | 12.2% |
| NPA10 | NY PM | 498 | -12.8 | 81% | FADE | 69 | 1.6% | +3.6 | -0.5% |
| NP-BOND | NY PM | 597 | -1.5 | 47% | mixed | 285 | 6.7% | -49.3 | 6.6% |
| NPA02 | NY PM | 1132 | +14.4 | 17% | with-trend | 94 | 2.2% | +0.2 | 0.0% |
Per session (fade-class books): Asia: N0122, 2.2% of the whole-book income, 0.4% of the 60-worst-day loss (the other five Asia books carry 30% of that loss); London: LNH07 (1.0% income, 1.1% of the loss), plus LNG03 by trigger; NY AM: none; NY PM: NP-DOW + NPA10, 10.6% of income and 11.8% of the loss (against 18% for the whole session). The fades are a low-loss, low-income part of the mix: they do not appear in the worst days (their share of the 60-worst-day loss is below their share of income), which is what a diversifier is for, but they are too small to change the whole-book DD.

## Best fade candidate per session where none exists
- NY AM: NFA x1 (R396 / R443C clone with the corrected NY-FIB, on v105): income +110k (102.6%), DD 24.65k (-1.4k), ww -18.19k, wd -23.60k, held-out 7 / 6, luck 30, WF 72 / 88 / 92% (passes the 58% bar); the R395 form NFA x1 (+141k, DD 24.65k, ww -20.43k, WF 63 / 69 / 69%). Gates it fails: knock-out on its delta series (H0..H4 = 22 / 5 / 21 / 37 / 12k: H1 is 23% of H0 with H0 from 05-01, 32% with H0 from 04-30), first-half fit picks none, nested ratio 1.029 (on v102c; on v102 with the old NY-FIB it is +0.2k worse on DD). Nothing else in the NY AM search space is a classified fade that passes (NK2 and NMU32 are squeeze / momentum cells).
- Asia, London, NY PM already have a fade: the audit asks whether a better one exists; none is searched here (the KG6 grids are EX-GATE's).
## KG6 survivors
The 116 TL3_EXG_KG6_* sets exist (EX-GATE's key grids for NFA x1 and neighbours); no survivor list has been posted yet: the full gate stack on v105 for the top 3 runs when EX-GATE posts them (I will take the NFA x1 forms first, since they are the NY AM fade candidates).

## KG6 survivors on v105 (EX-GATE page 1, 30 of 116 sets gated; the top 3 + the strongest knock-out failure; NY AM session replaced, v105 base +4,296k / DD 26.03k / ww -18.03k / wd -23.64k; code r497_kg6.py; 16:45Z)
| row (NFA NY x1 form) | income vs v105 | DD | ww | wd | 10 deepest episodes b / w / s | P(DD lower) | held-out | luck | WF | knock-out of the delta (H0 05-01 / 04-30) | first-half fit | planning DD 12m x1 p50 / p90 / p99 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| plain (no key, R443C) | 102.6% | 24.65k | -18.19k | -23.60k | 8 / 2 / 0 | 66% | 7 / 6 | 30 | 72 / 88 / 92 | FAIL / FAIL (22 / 5 / 21 / 37 / 12) | no | 30.4 / 40.3 / 51.0k |
| cut15r25 | 102.3% | 24.81k | -16.41k | -24.81k | 8 / 2 / 0 | 64% | 7 / 6 | 30 | 66 / 77 / 77 | PASS / PASS (12 / 19 / 14 / 32 / 5) | picked: 2nd half 24.8k vs 26.0k | 30.7 / 40.6 / 51.4k |
| tr50k50 | 100.6% | 24.24k | -18.19k | -23.28k | 8 / 2 / 0 | 63% | 7 / 7 | 30 | 64 / 85 / 92 | PASS / PASS (5 / 7 / 27 / -6 / -14) | picked: 2nd half 23.7k vs 26.0k | 31.2 / 41.0 / 52.2k |
| gA50K90 | 100.2% | 24.44k | -18.19k | -22.51k | 7 / 3 / 0 | 61% | 8 / 8 | 30 | 63 / 73 / 77 | PASS / PASS (4 / 7 / 16 / -3 / -25) | picked: 2nd half 24.4k vs 26.0k | 31.4 / 41.7 / 53.5k |
| cut45r25 (not a survivor: KO fails) | 102.8% | 23.70k | -18.18k | -23.60k | 9 / 1 / 0 | 69% | 8 / 7 | 30 | 75 / 92 / 100 | FAIL / FAIL (30 / 12 / 21 / 24 / 16) | picked: 2nd half 23.7k vs 26.0k | 30.2 / 40.0 / 50.6k |
Nested over the five rows plus none (10 splits): picks plain 2, cut15r25 3, gA50K90 4, none 1; mean test DD ratio 1.005 (no out-of-sample DD gain from selecting among them). Placebo and forward not run: the NFA event file ends 11-13 (no forward NFA events), so the forward weeks cover only 11-05..11-13 for these cells.
Reading by Josh's gates: gA50K90 is the only row with held-out 8 / 8, luck 30 and knock-out PASS on both boundaries and the first-half fit: DD -1.6k (24.44k), income +0.2%, wd +1.1k better; cut15r25 passes the knock-out and gives the best ww (+1.6k) at +2.3% income but held-out 7 / 6; tr50k50 passes every gate except held-out 7 / 7. Caveats: the knock-out passes because H1 and H2 are at least 60% of H0 while the delta is NEGATIVE in the oldest half-years for tr50k50 (-6, -14k) and gA50K90 (-3, -25k): these keys add value only in the recent two years (in-sample, one regime), the nested pick does not carry them out of sample (ratio 1.005), and the key forms are neighbours of a family where several forms hit the same DD level (24.2-24.8k). A fade candidate for NY AM with a half-way pass: nothing passes held-out >= 8 / 8 and knock-out and the nested test together.
