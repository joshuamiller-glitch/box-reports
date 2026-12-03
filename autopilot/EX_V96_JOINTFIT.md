# EX_V96_JOINTFIT (EX-FIT, 3-4 Dec 2026): one joint fit of the whole v96 book, exact TG

FIRST LINE (the keys for tonight's build, whole-book row): V3B16 x3 = G keep=70% arm=90% (give-back [arm 0.9, keep 0.7], target kept) + cut at 15 min if open R <= -0.5; NPA02 x4 = target x1.5 (37.5 pt, stop 25) + trail armed at 50% of target (k = 1.0 R) + cut at 15 min if open R <= -0.75 (EX-GATE's EXG forms): whole book (Asia / London / NY AM as v96) +4,365k (99.9% of v96) / DD 27.9k (v96 28.5k, -2.1%) / ww -17.2k / wd -25.5k / L13 +469k (DD 21.9k) / L26 +915k (DD 25.5k) / score 156.3; held-out 5/10 on score and 6/10 on DD; luck 26/30; equal-DD WF 48% / 23% / 0% (all / L26 / L13): WEAK. The NPA02 key carries all of that (DD 28.5k -> 27.9k alone, held-out 6/10 and 7/10, luck 26/30); the V3B16 key is NEUTRAL on whole-book DD (28.5k either way, income -0.1%): ship it as a key (a profit-side and a loss-side rule) at no cost, not because it helps. Honest reading: the keys do not move the book; the evidence is weak.
JOINT FIT (fitted together, DD first at income >= 97% of v96): sizer threshold 0.5 (v96 0.4) and halt N = 4 (v96 3) with NPA02 EXG: +4,284k (98.1%) / DD 27.4k (-3.9%) / ww -17.7k / wd -25.6k / L13 DD 21.2k / L26 DD 22.3k / score 156.4; held-out 7/10, 8/10; luck 30/30; WF 60% / 31% / 15%; nested over the 28 fitted combos: picked 9/10, test DD <= v96 in 7/10, income >= 97% in 7/10, mean test DD -3.8%. The extra 0.5k comes from the sizer (thr 0.5 trims sizing on weak days; it costs 1.9% income and a worse worst week -17.7k vs -17.4k and L26 WF 31%), not from the keys.

Set names: Asia R180 (cube, lots, B16 keys): TL3_EXF_R180_AS_c{18,24,28,36}_N{2,3,4}_t{3,4,5}_TG, TL3_EXF_R180_AS_{V2,B16,C18}lots{n}_TG, TL3_EXF_R180_AS_B16key_<form>_TG; NP: TL3_EXF_R180_NP_NPA02key_<form>_TG, TL3_EXF_R180_NP_NPA02lots{3,5}_TG; EX-GATE forms TL3_EXF_R182_AS_B16_EXG_TG, TL3_EXF_R182_NP_NPA02_EXG_TG; joints TL3_EXF_R183_AS_t5_N4_c{4,3}_{plain,EXG}_TG. Build = A4 base (R116: 28 lots, MX02 2, MX16 6, N0122 2, N0083 8, V2 3, V3B16 3, V3C18d15 4) with the stack cap 1,000 x lots (the cap is FLAT, see below), sizer thr / halt N / lots per the table.
Interaction table (whole-book DD and income vs v96 28.5k / +4,368k, exact; keys, lots and the cube were fitted on the same 37 months):
| parameter | settings | effect | verdict |
|---|---|---|---|
| Asia stack cap 18,000 / 24,000 / 28,000 / 36,000 (scaled by lots) | all four | IDENTICAL rows (same DD, income, ww at every cell of the cube) | FLAT: the cap never binds at the day level; any value works, keep 28,000 = 1,000 x lots |
| halt N | 2 / 3 / 4 | N = 2: income 95.9-98.5%, DD 28.0-28.5k; N = 3 vs 4: DD equal, income +0.4% for 4 | N = 2 hurts income; 3 vs 4 flat (4 slightly better) |
| sizer threshold | 0.3 / 0.4 / 0.5 | thr 0.3: income +2%, DD 28.5-31.1k, ww -17.4k; 0.5: income -1.9%, DD 28.0k, ww -18.2k | the only real knob: it trades 2% income for 0.5-1.0k DD; thr 0.3 with N = 2 is bad (31.1k) |
| V2 lots 2 / 4 | | 2: income -1.1%, held-out 1/10; 4: DD equal, income +0.4%, held-out 10/10, luck 0 | flat at 3 |
| V3B16 lots 2 / 4 | | 2: 28.4k, income -1.3%; 4: 28.7k, held-out 6/4 | flat / worse; keep 3 |
| V3C18d15 lots 3 / 5 | | 3: 28.2k at 99.5% income, held-out 4/10 and 10/10, WF 54%; 5: 29.0k | 3 is a -0.3k DD option (weak WF 54%, L26 19%) |
| NPA02 lots 3 / 5 | | 3: 28.5k; 5: 28.5k, ww -19.0k | flat; keep 4 |
| V3B16 keys (12 forms: gb keep 50/75/90 x arm 50/75/95, TR 50 / 75, cut 15 / 30, combos; plus the EXG key) | | every form 28.5k, income 99.4-100.0%, luck 0-21/30 | FLAT: V3B16's stops are not in the DD-defining episodes |
| NPA02 keys | | G forms RAISE DD to 29.0-29.1k (keep 50-90% with arm 50-75% cut the winners); C15_50 28.4k at 99.9%; EXG (target x1.5 + trail + cut 0.75) 27.9k at 100.1% | EXG best, G forms bad: NPA02's edge is the 25-pt target |
## Full table of the grid (exact rows, v96 base)
```
landed rows: 68 of 67 sets
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| cube 18000 2 0.5 | +4190k | 95.9% | 28.0k | -18.2k | -25.6k | 24.4k / 24.4k | 149.7 | 4/10, 7/10 | 30/30 |
| cube 18000 3 0.5 | +4268k | 97.7% | 28.0k | -18.2k | -25.6k | 21.2k / 21.2k | 152.5 | 5/10, 8/10 | 30/30 |
| cube 18000 4 0.5 | +4282k | 98.0% | 28.0k | -18.2k | -25.6k | 21.2k / 21.2k | 153.0 | 7/10, 8/10 | 30/30 |
| cube 24000 2 0.5 | +4190k | 95.9% | 28.0k | -18.2k | -25.6k | 24.4k / 24.4k | 149.7 | 4/10, 7/10 | 30/30 |
| cube 24000 3 0.5 | +4268k | 97.7% | 28.0k | -18.2k | -25.6k | 21.2k / 21.2k | 152.5 | 5/10, 8/10 | 30/30 |
| cube 24000 4 0.5 | +4282k | 98.0% | 28.0k | -18.2k | -25.6k | 21.2k / 21.2k | 153.0 | 7/10, 8/10 | 30/30 |
| cube 28000 2 0.5 | +4190k | 95.9% | 28.0k | -18.2k | -25.6k | 24.4k / 24.4k | 149.7 | 4/10, 7/10 | 30/30 |
| cube 28000 3 0.5 | +4268k | 97.7% | 28.0k | -18.2k | -25.6k | 21.2k / 21.2k | 152.5 | 5/10, 8/10 | 30/30 |
| cube 28000 4 0.5 | +4282k | 98.0% | 28.0k | -18.2k | -25.6k | 21.2k / 21.2k | 153.0 | 7/10, 8/10 | 30/30 |
| cube 36000 2 0.5 | +4190k | 95.9% | 28.0k | -18.2k | -25.6k | 24.4k / 24.4k | 149.7 | 4/10, 7/10 | 30/30 |
| cube 36000 3 0.5 | +4268k | 97.7% | 28.0k | -18.2k | -25.6k | 21.2k / 21.2k | 152.5 | 5/10, 8/10 | 30/30 |
| cube 36000 4 0.5 | +4282k | 98.0% | 28.0k | -18.2k | -25.6k | 21.2k / 21.2k | 153.0 | 7/10, 8/10 | 30/30 |
| lots C18 3 | +4348k | 99.5% | 28.2k | -17.7k | -24.8k | 21.9k / 23.0k | 154.1 | 4/10, 10/10 | 30/30 |
| lots B16 2 | +4312k | 98.7% | 28.4k | -18.5k | -24.8k | 21.9k / 24.2k | 152.0 | 2/10, 6/10 | 28/30 |
| NPAkey C15_50 | +4363k | 99.9% | 28.4k | -18.1k | -24.8k | 21.9k / 23.0k | 153.5 | 4/10, 10/10 | 29/30 |
| cube 18000 4 0.3 | +4465k | 102.2% | 28.5k | -17.4k | -25.8k | 24.2k / 25.0k | 156.8 | 6/10, 6/10 | 24/30 |
| cube 24000 4 0.3 | +4465k | 102.2% | 28.5k | -17.4k | -25.8k | 24.2k / 25.0k | 156.8 | 6/10, 6/10 | 24/30 |
| cube 28000 4 0.3 | +4465k | 102.2% | 28.5k | -17.4k | -25.8k | 24.2k / 25.0k | 156.8 | 6/10, 6/10 | 24/30 |
| cube 36000 4 0.3 | +4465k | 102.2% | 28.5k | -17.4k | -25.8k | 24.2k / 25.0k | 156.8 | 6/10, 6/10 | 24/30 |
| NPAlots 5 | +4414k | 101.1% | 28.5k | -19.0k | -24.8k | 21.9k / 21.9k | 154.8 | 7/10, 7/10 | 20/30 |
| cube 18000 2 0.4 | +4301k | 98.5% | 28.5k | -17.4k | -24.8k | 26.3k / 26.3k | 150.8 | 3/10, 7/10 | 21/30 |
| cube 18000 3 0.4 | +4368k | 100.0% | 28.5k | -17.4k | -24.8k | 21.9k / 23.0k | 153.2 | 0/10, 10/10 | 0/30 |
| cube 18000 4 0.4 | +4386k | 100.4% | 28.5k | -17.4k | -24.8k | 21.9k / 22.1k | 153.8 | 7/10, 10/10 | 1/30 |
| cube 24000 2 0.4 | +4301k | 98.5% | 28.5k | -17.4k | -24.8k | 26.3k / 26.3k | 150.8 | 3/10, 7/10 | 21/30 |
| cube 24000 3 0.4 | +4368k | 100.0% | 28.5k | -17.4k | -24.8k | 21.9k / 23.0k | 153.2 | 0/10, 10/10 | 0/30 |
| cube 24000 4 0.4 | +4386k | 100.4% | 28.5k | -17.4k | -24.8k | 21.9k / 22.1k | 153.8 | 7/10, 10/10 | 1/30 |
| cube 28000 2 0.4 | +4301k | 98.5% | 28.5k | -17.4k | -24.8k | 26.3k / 26.3k | 150.8 | 3/10, 7/10 | 21/30 |
| cube 28000 3 0.4 | +4368k | 100.0% | 28.5k | -17.4k | -24.8k | 21.9k / 23.0k | 153.2 | 0/10, 10/10 | 0/30 |
| cube 28000 4 0.4 | +4386k | 100.4% | 28.5k | -17.4k | -24.8k | 21.9k / 22.1k | 153.8 | 7/10, 10/10 | 1/30 |
| cube 36000 2 0.4 | +4301k | 98.5% | 28.5k | -17.4k | -24.8k | 26.3k / 26.3k | 150.8 | 3/10, 7/10 | 21/30 |
| cube 36000 3 0.4 | +4368k | 100.0% | 28.5k | -17.4k | -24.8k | 21.9k / 23.0k | 153.2 | 0/10, 10/10 | 0/30 |
| cube 36000 4 0.4 | +4386k | 100.4% | 28.5k | -17.4k | -24.8k | 21.9k / 22.1k | 153.8 | 7/10, 10/10 | 1/30 |
| lots V2 2 | +4320k | 98.9% | 28.5k | -18.7k | -24.8k | 21.9k / 23.0k | 151.5 | 1/10, 8/10 | 27/30 |
| lots V2 4 | +4385k | 100.4% | 28.5k | -17.4k | -24.8k | 21.9k / 23.0k | 153.7 | 10/10, 10/10 | 0/30 |
| B16key G50_90 | +4344k | 99.4% | 28.5k | -18.1k | -24.8k | 22.9k / 24.3k | 152.3 | 0/10, 9/10 | 15/30 |
| B16key G50_75 | +4353k | 99.7% | 28.5k | -18.4k | -24.8k | 21.9k / 24.4k | 152.6 | 0/10, 9/10 | 15/30 |
| B16key G50_50 | +4345k | 99.5% | 28.5k | -17.3k | -24.8k | 22.0k / 24.7k | 152.3 | 1/10, 8/10 | 15/30 |
| NPAkey G50_50 | +4332k | 99.2% | 28.5k | -18.5k | -24.8k | 22.6k / 23.7k | 151.9 | 3/10, 7/10 | 24/30 |
| B16key G75_90 | +4348k | 99.5% | 28.5k | -17.4k | -24.8k | 21.9k / 23.7k | 152.4 | 5/10, 10/10 | 7/30 |
| B16key G75_75 | +4353k | 99.7% | 28.5k | -17.4k | -24.8k | 21.9k / 23.0k | 152.6 | 5/10, 10/10 | 7/30 |
| B16key G95_90 | +4364k | 99.9% | 28.5k | -17.4k | -24.8k | 21.9k / 23.0k | 153.0 | 2/10, 9/10 | 4/30 |
| NPAkey G95_90 | +4363k | 99.9% | 28.5k | -17.4k | -24.8k | 22.0k / 23.0k | 153.0 | 2/10, 7/10 | 14/30 |
| B16key TR50_10 | +4364k | 99.9% | 28.5k | -17.4k | -24.8k | 21.9k / 23.0k | 153.0 | 2/10, 8/10 | 3/30 |
| NPAkey TR50_10 | +4359k | 99.8% | 28.5k | -18.4k | -24.8k | 21.9k / 23.0k | 152.9 | 4/10, 7/10 | 20/30 |
| B16key TR75_10 | +4367k | 100.0% | 28.5k | -17.4k | -24.8k | 21.9k / 23.0k | 153.1 | 4/10, 8/10 | 0/30 |
| NPAkey TR75_10 | +4373k | 100.1% | 28.5k | -17.4k | -24.8k | 21.9k / 23.0k | 153.3 | 7/10, 8/10 | 10/30 |
| B16key C15_50 | +4365k | 99.9% | 28.5k | -17.4k | -24.8k | 21.9k / 23.0k | 153.0 | 4/10, 10/10 | 3/30 |
| B16key C30_50 | +4366k | 100.0% | 28.5k | -17.4k | -24.8k | 21.9k / 23.0k | 153.1 | 3/10, 10/10 | 2/30 |
| NPAkey C30_50 | +4365k | 99.9% | 28.5k | -17.4k | -24.8k | 21.9k / 23.0k | 153.1 | 7/10, 10/10 | 7/30 |
| B16key G50_75C15 | +4350k | 99.6% | 28.5k | -18.4k | -24.8k | 21.9k / 24.4k | 152.5 | 0/10, 9/10 | 21/30 |
| B16key G75_90C30 | +4347k | 99.5% | 28.5k | -17.4k | -24.8k | 21.9k / 23.7k | 152.4 | 3/10, 10/10 | 8/30 |
| NPAlots 3 | +4362k | 99.9% | 28.5k | -17.4k | -24.8k | 21.9k / 23.0k | 152.9 | 2/10, 10/10 | 11/30 |
| lots B16 4 | +4393k | 100.6% | 28.7k | -17.6k | -25.4k | 21.9k / 23.0k | 153.2 | 6/10, 4/10 | 2/30 |
| cube 18000 3 0.3 | +4448k | 101.8% | 28.8k | -17.4k | -25.8k | 24.2k / 24.3k | 154.3 | 4/10, 2/10 | 20/30 |
| cube 24000 3 0.3 | +4448k | 101.8% | 28.8k | -17.4k | -25.8k | 24.2k / 24.3k | 154.3 | 4/10, 2/10 | 20/30 |
| cube 28000 3 0.3 | +4448k | 101.8% | 28.8k | -17.4k | -25.8k | 24.2k / 24.3k | 154.3 | 4/10, 2/10 | 20/30 |
| cube 36000 3 0.3 | +4448k | 101.8% | 28.8k | -17.4k | -25.8k | 24.2k / 24.3k | 154.3 | 4/10, 2/10 | 20/30 |
| lots C18 5 | +4433k | 101.5% | 29.0k | -18.3k | -25.1k | 22.1k / 23.0k | 153.0 | 8/10, 6/10 | 10/30 |
| NPAkey G50_75C15 | +4321k | 98.9% | 29.0k | -18.9k | -24.8k | 22.5k / 24.0k | 149.0 | 3/10, 3/10 | 21/30 |
| NPAkey G50_90 | +4301k | 98.5% | 29.1k | -17.7k | -24.8k | 22.5k / 24.5k | 147.8 | 3/10, 3/10 | 24/30 |
| NPAkey G50_75 | +4320k | 98.9% | 29.1k | -18.0k | -24.8k | 22.5k / 24.0k | 148.4 | 3/10, 3/10 | 20/30 |
| NPAkey G75_90 | +4358k | 99.8% | 29.1k | -18.2k | -24.8k | 22.2k / 23.5k | 149.7 | 1/10, 3/10 | 13/30 |
| NPAkey G75_75 | +4359k | 99.8% | 29.1k | -18.5k | -24.8k | 22.3k / 23.4k | 149.8 | 1/10, 3/10 | 13/30 |
| NPAkey G75_90C30 | +4355k | 99.7% | 29.1k | -18.1k | -24.8k | 22.2k / 23.5k | 149.7 | 1/10, 3/10 | 13/30 |
| cube 18000 2 0.3 | +4361k | 99.8% | 31.1k | -17.4k | -25.2k | 28.6k / 28.6k | 140.4 | 2/10, 2/10 | 18/30 |
| cube 24000 2 0.3 | +4361k | 99.8% | 31.1k | -17.4k | -25.2k | 28.6k / 28.6k | 140.4 | 1/10, 2/10 | 21/30 |
| cube 28000 2 0.3 | +4361k | 99.8% | 31.1k | -17.4k | -25.2k | 28.6k / 28.6k | 140.4 | 1/10, 2/10 | 21/30 |
| cube 36000 2 0.3 | +4361k | 99.8% | 31.1k | -17.4k | -25.2k | 28.6k / 28.6k | 140.4 | 1/10, 2/10 | 21/30 |

CUBE MAIN EFFECTS on whole-book DD (mean over the other two axes) and on income:
stack cap 18000  DD 28.7k  income +4341k  ww -17.7k (n=9)
stack cap 24000  DD 28.7k  income +4341k  ww -17.7k (n=9)
stack cap 28000  DD 28.7k  income +4341k  ww -17.7k (n=9)
stack cap 36000  DD 28.7k  income +4341k  ww -17.7k (n=9)
halt N    2      DD 29.2k  income +4284k  ww -17.7k (n=12)
halt N    3      DD 28.4k  income +4361k  ww -17.7k (n=12)
halt N    4      DD 28.3k  income +4378k  ww -17.7k (n=12)
sizer thr 0.3    DD 29.5k  income +4425k  ww -17.4k (n=12)
sizer thr 0.4    DD 28.5k  income +4351k  ww -17.4k (n=12)
sizer thr 0.5    DD 28.0k  income +4247k  ww -18.2k (n=12)

```
## Final combinations (Asia options x NP options), nested, WF
```
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| thr .5 N4 | NPA02 EXG (tgt x1.5, tr 50%, cut 15/0.75) | +4284k | 98.1% | 27.4k | -17.7k | -25.6k | 21.2k / 22.3k | 156.4 | 7/10, 8/10 | 30/30 |
| thr .5 N4 C18x4 B16 plain | NPA02 EXG (tgt x1.5, tr 50%, cut 15/0.75) | +4284k | 98.1% | 27.4k | -17.7k | -25.6k | 21.2k / 22.3k | 156.4 | 7/10, 8/10 | 30/30 |
| thr .5 N4 + B16 EXG | NPA02 EXG (tgt x1.5, tr 50%, cut 15/0.75) | +4280k | 98.0% | 27.4k | -17.7k | -25.6k | 21.2k / 22.3k | 156.3 | 7/10, 8/10 | 30/30 |
| thr .5 N4 C18x3 | NPA02 EXG (tgt x1.5, tr 50%, cut 15/0.75) | +4276k | 97.9% | 27.4k | -18.5k | -25.6k | 21.2k / 22.3k | 156.2 | 7/10, 8/10 | 30/30 |
| thr .5 N4 C18x3 + B16 EXG | NPA02 EXG (tgt x1.5, tr 50%, cut 15/0.75) | +4272k | 97.8% | 27.4k | -18.5k | -25.6k | 21.2k / 22.3k | 156.0 | 7/10, 8/10 | 30/30 |
| C18x3 only | NPA02 EXG (tgt x1.5, tr 50%, cut 15/0.75) | +4350k | 99.6% | 27.6k | -17.5k | -25.5k | 22.2k / 25.5k | 157.5 | 5/10, 7/10 | 28/30 |
| thr .5 N4 | NPA02 C15_50 | +4277k | 97.9% | 27.9k | -18.5k | -25.6k | 21.2k / 21.2k | 153.4 | 7/10, 8/10 | 30/30 |
| thr .5 N4 C18x4 B16 plain | NPA02 C15_50 | +4277k | 97.9% | 27.9k | -18.5k | -25.6k | 21.2k / 21.2k | 153.4 | 7/10, 8/10 | 30/30 |
| thr .5 N4 + B16 EXG | NPA02 C15_50 | +4272k | 97.8% | 27.9k | -18.5k | -25.6k | 21.2k / 21.2k | 153.2 | 6/10, 8/10 | 30/30 |
| thr .5 N4 C18x3 | NPA02 C15_50 | +4269k | 97.7% | 27.9k | -18.8k | -25.6k | 21.2k / 21.2k | 153.1 | 7/10, 8/10 | 30/30 |
| thr .5 N4 C18x3 + B16 EXG | NPA02 C15_50 | +4264k | 97.6% | 27.9k | -18.8k | -25.6k | 21.2k / 21.2k | 152.9 | 5/10, 8/10 | 30/30 |
| A4 (thr .4 N3) | NPA02 EXG (tgt x1.5, tr 50%, cut 15/0.75) | +4370k | 100.1% | 27.9k | -17.2k | -25.5k | 22.5k / 25.5k | 156.5 | 6/10, 7/10 | 26/30 |
| thr .5 N4 | NPA02 plain (25/25 + 35 min) | +4282k | 98.0% | 28.0k | -18.2k | -25.6k | 21.2k / 21.2k | 153.0 | 7/10, 8/10 | 30/30 |
| thr .5 N4 | NPA02 C30_50 | +4279k | 98.0% | 28.0k | -18.0k | -25.6k | 21.2k / 21.2k | 152.9 | 7/10, 8/10 | 30/30 |
| thr .5 N4 C18x4 B16 plain | NPA02 plain (25/25 + 35 min) | +4282k | 98.0% | 28.0k | -18.2k | -25.6k | 21.2k / 21.2k | 153.0 | 7/10, 8/10 | 30/30 |
| thr .5 N4 C18x4 B16 plain | NPA02 C30_50 | +4279k | 98.0% | 28.0k | -18.0k | -25.6k | 21.2k / 21.2k | 152.9 | 7/10, 8/10 | 30/30 |

NESTED over the 28 fitted combos: picked 9/10; test DD<=v96 7, income>=97% 7, mean test DD -3.8%
[('thr .5 N4', 'NPA02 EXG (t'), ('thr .5 N4 C18x3', 'NPA02 C30_50'), None, ('thr .5 N4', 'NPA02 EXG (t'), ('thr .5 N4', 'NPA02 EXG (t'), ('thr .5 N4', 'NPA02 EXG (t'), ('thr .5 N4', 'NPA02 EXG (t'), ('thr .5 N4', 'NPA02 EXG (t'), ('thr .5 N4 C18x3', 'NPA02 plain '), ('thr .5 N4', 'NPA02 EXG (t')]
WF(a) all/L26/L13 of the top rows:
thr .5 N4 | NPA02 EXG (tgt x1.5, tr 50%, cut 15/0.75) 60% / 31% / 15%
thr .5 N4 C18x4 B16 plain | NPA02 EXG (tgt x1.5, tr 50%, cut 15/0.75) 60% / 31% / 15%
thr .5 N4 + B16 EXG | NPA02 EXG (tgt x1.5, tr 50%, cut 15/0.75) 57% / 27% / 8%
thr .5 N4 C18x3 | NPA02 EXG (tgt x1.5, tr 50%, cut 15/0.75) 60% / 27% / 15%
thr .5 N4 C18x3 + B16 EXG | NPA02 EXG (tgt x1.5, tr 50%, cut 15/0.75) 57% / 23% / 8%
C18x3 only | NPA02 EXG (tgt x1.5, tr 50%, cut 15/0.75) 54% / 19% / 0%

```
## Tonight's row
```
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| TONIGHT: B16 EXG + NPA02 EXG (thr .4 N3 as v96) | +4365k | 99.9% | 27.9k | -17.2k | -25.5k | 21.9k / 25.5k | 156.3 | 5/10, 6/10 | 26/30 |
WF(a) all/L26/L13 48% / 23% / 0%
L13 +469k DD 21.9k | L26 +915k DD 25.5k | v96 base L13 +482k L26 +931k
| JOINT: thr .5 N4 + B16 EXG + NPA02 EXG | +4280k | 98.0% | 27.4k | -17.7k | -25.6k | 21.2k / 22.3k | 156.3 | 7/10, 8/10 | 30/30 |
WF 57% / 27% / 8%

```
