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

## UPDATE 17:10Z: NFA x1 gA50K90 on v105 with the forward weeks; LNG03 x1 / x3 and the joint row with NPA04 plain
NFA x1 forward (EX-GATE, exact engine on the extended store, 11-16..12-02, 23 NFA events, one regime; NY AM forward base R450 = 88 trades, -12,863, DD 24.9k): plain +10.8k better, cut15r25 +11.4k, tr50k50 +12.3k, gA50K90 +13.6k (net +731, DD 15.0k). Whole-book forward with the v105 composition (Asia key G50 / 75 + cut15, London, NY PM partial; $4.84 per lot; trading day = exit date + 6 h):
| composition | window 11-05..12-02 | weeks (11-02 / 11-09 / 11-16 / 11-23 / 11-30) | 11-16..12-02 | DD | worst day |
|---|---|---|---|---|---|
| v105 | +65.2k | +15.3 / +54.3 / +2.9 / +13.1 / -20.4k | -4.4k | 20.7k | -16.9k |
| + NFA x1 plain | +79.1k | +22.5 / +50.2 / +3.2 / +11.6 / -8.4k | +6.4k | 17.0k | -12.1k |
| + NFA x1 gA50K90 | +74.1k | +19.0 / +45.9 / +7.6 / +16.0 / -14.4k | +9.2k | 14.7k | -14.5k |
| + NFA x1 cut15r25 | +80.6k | +22.5 / +51.2 / +3.2 / +12.2 / -8.4k | +6.9k | 17.0k | -12.1k |
| + NFA x1 tr50k50 | +72.8k | +18.5 / +46.3 / +7.0 / +12.5 / -11.6k | +7.9k | 15.8k | -12.1k |
In-sample full stack on v105 for NFA x1 gA50K90 (table above): income +0.2%, DD 24.44k (-1.6k), ww -18.19k, wd -22.51k (+1.1k), held-out 8 / 8, luck 30, WF 63 / 73 / 77%, knock-out PASS both boundaries, first-half fit picks it, nested ratio 1.005 over the family; forward: the 12-01 spike day (-16.9k) becomes -14.5k and the 11-16..12-02 result goes from -4.4k to +9.2k with DD 14.7k against 20.7k. Caveats: 13 days, 23 NFA events, one regime; the NFA history of 2025-11..2026-10 cannot be re-verified (the corrected-scale renko bar directory is gone from the box: EX-GATE), the key is negative in the oldest half-years in-sample. Ladder rows (R510 NFAg ladder x2 / x3 / x5, exact) queued.
LNG03 on v105 (exact; London session replaced; NPA04 off / plain): 
| LNG03 form | NPA04 | income vs v105 | DD | ww | wd | held-out | luck | WF |
|---|---|---|---|---|---|---|---|---|
| plain x1 | off | +31k | 25.00k | -18.11k | -22.84k | 9 / 8 | 29 | 67 / 73 / 77 |
| plain x2 | off | +44k | 25.00k | -18.71k | -22.84k | 9 / 8 | 29 | 64 / 73 / 69 |
| plain x3 | off | +75k | 24.58k | -18.79k | -23.27k | 8 / 5 | 30 | 57 / 65 / 62 (below 58%) |
| ext15tr50 x2 | off | +53k | 25.12k | -17.39k | -23.19k | 9 / 8 | 28 | 66 / 85 / 77 |
| plain x1 | plain | +81k | 24.87k | -17.09k | -23.11k | 9 / 9 | 29 | 70 / 85 / 77 |
| plain x2 | plain | +93k | 24.87k | -17.70k | -23.11k | 9 / 9 | 29 | 70 / 85 / 77 |
| plain x3 | plain | +124k | 24.75k | -17.77k | -23.72k | 9 / 6 | 29 | 67 / 81 / 69 |
| ext15tr50 x2 | plain | +102k | 24.98k | -16.37k | -23.11k | 9 / 9 | 29 | 69 / 85 / 77 |
| (v105 + NPA04 plain alone) | plain | +49k | 25.89k | -17.02k | -22.65k | 9 / 9 | 24 | 67 / 85 / 92 |
ext15tr50 x1 and x3 (R501) are queued. Reading: the joint row v105 + LNG03 x2 (ext15tr50) + NPA04 plain is the best row so far on income and ww: +102k, DD 24.98k, ww -16.37k (+1.7k better than v105), held-out 9 / 9, luck 29, WF 69 / 85 / 77; LNG03 plain x3 is the largest income (+75k alone, +124k with NPA04) but its held-out falls to 8 / 5 (alone) and WF to 57%; x1 and x2 are the validated sizes.

## UPDATE 18:12Z: V2 x2 gA50K90 and the ladders; LNG03 ext15tr50 x1 / x3 (R510 and R501 all landed, 37 / 37 months; code r511_v2nfa.py)
In-sample on v105 (exact, sessions replaced; v105 +4,296k / DD 26.03k / ww -18.03k / wd -23.64k):
| row | income vs v105 | DD | ww | wd | episodes b / w / s | P(DD lower) | held-out | luck | WF | knock-out delta (H0..H4; both boundaries) | first-half fit |
|---|---|---|---|---|---|---|---|---|---|---|---|
| + V2_pnf_7_1 x2 gA50K90 (extra book, Asia) | +66k (101.5%) | 25.94k | -16.01k | -23.64k | 3 / 1 / 6 | 49% | 9 / 8 | 28 | 57 / 81 / 85 | 14 / 27 / 8 / 17 / 1: PASS / PASS | no |
| + NFA x1 gA50K90 (NY AM) | +9k (100.2%) | 24.44k | -18.19k | -22.51k | 7 / 3 / 0 | 59% | 8 / 8 | 30 | 63 / 73 / 77 | PASS / PASS | picked |
| + both | +75k (101.7%) | 26.17k | -16.67k | -22.51k | 7 / 3 / 0 | 61% | 6 / 6 | 26 | 60 / 81 / 85 | PASS / PASS | no |
| + LNG03 ext15tr50 x1 | +40k (100.9%) | 25.12k | -17.48k | -23.19k | 6 / 3 / 1 | 51% | 9 / 8 | 29 | 69 / 85 / 77 | PASS / PASS | no |
| + LNG03 ext15tr50 x1 + NPA04 plain | +89k (102.1%) | 24.98k | -16.46k | -23.11k | 6 / 4 / 0 | 66% | 9 / 9 | 29 | 70 / 88 / 85 | (NPA04 delta: FAIL) | picked |
| + LNG03 ext15tr50 x3 | +92k (102.1%) | 24.87k | -16.83k | -23.27k | 5 / 4 / 1 | 42% | 7 / 5 | 29 | 61 / 81 / 69 | PASS / PASS | no |
| + LNG03 ext15tr50 x3 + NPA04 plain | +142k (103.3%) | 25.04k | -15.82k | -23.72k | 6 / 4 / 0 | 52% | 9 / 6 | 29 | 61 / 81 / 69 | PASS / PASS | no |
Reading: V2 x2 gA50K90 is an INCOME and worst-week add, not a DD cut: +66k and ww +2.0k at DD -0.1k; it passes held-out (9 / 8), luck (28), WF (57%: just under the 58% bar on the all-period number, 81 / 85 on the recent windows) and the knock-out; it does not combine with NFA (both: DD 26.17k, held-out 6 / 6, luck 26): the two adds are NOT additive in DD. LNG03 ext15tr50 x1 passes everything except the first-half fit and it is the smallest size; x3 falls to held-out 7 / 5.
Ladders (exact; AS ladder R510 with V2 x2 gA50K90; NY ladder R510 with NFA x1 gA50K90; others v105 ladders): DD / ww:
| ladder | v105 | + V2 x2 gA50K90 | + NFA x1 gA50K90 | + both |
|---|---|---|---|---|
| x2 | 50.1k / -39.3k (+8,271k) | 48.0k / -34.3k (+8,402k) | 46.8k / -34.5k (+8,291k) | 46.6k / -30.0k (+8,423k) |
| x3 | 75.6k / -58.3k (+12,588k) | 75.3k / -50.8k (+12,786k) | 72.4k / -51.3k (+12,618k) | 72.2k / -46.0k (+12,815k) |
| x5 | 123.8k / -97.6k (+20,830k) | 123.3k / -85.1k (+21,159k) | 119.0k / -85.8k (+20,880k) | 118.6k / -76.1k (+21,209k) |
On the ladder the two adds do combine (the 36 months of exact ladder rows): at x2 the worst week goes from -39.3k to -30.0k and DD from 50.1k to 46.6k; at x5 DD -5.2k and ww +21.5k. Forward (EX-GATE, 11-16..12-02, partial composition): v105 Asia +17,004 (DD 16.6k); with V2 x2 gA50K90 +17,890 (DD 15.5k; the 7 V2 trades are modelled / approximate: +886); whole book (v105 composition) -4.4k with V2 x2 gA50K90 -3.5k, DD 20.7k unchanged; with NFA x1 gA50K90 as well +10.1k, DD 14.8k, worst day -14.5k.
