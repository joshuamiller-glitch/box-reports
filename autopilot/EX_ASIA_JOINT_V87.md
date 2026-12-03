# EX_ASIA_JOINT_V87: Asia books that lower whole-book DD on the new base v87 (EX-GATE, order 0552Z (a); research only; tables first)

LABELS: base v87 = TL3_EXS_SN1_AS84 + TL3_EXS_SN1_LO + TL3_EXF_R22_NY_joint_cap_SN + TL3_EXS_SN1_NP, EXACT engine, size-neutral, 2023-09..2026-10, in-sample: +4,587k / DD 33.9k / worst week -24.3k / score (income per whole-book max DD) 135.5. Screen = exact 1-lot MF1 series of Asia sets added at w lots to the base (linear, no layers), managed brackets only (median event stop <= 60 pts), 254 candidates, aggressor-delta filters (dlt) excluded from the joint. Joint rows = exact sets (added streams MF6..., 15-min open delay, v84 layers: stack cap, DLC N=3, sizer). Walk-forward = score at equal DD (rolling pick on trailing 183 days, 14-day periods, 58% rule); held-out = 10 splits of 5 blocks (score above base). Luck test on tape series.

## 1. Answer first
* EXACT JOINT (Asia v84 + V3B09 x2 + V3C18 x2 + V3B16 x2 = TL3_EXG_AJ3): +4,840k / DD 30.6k / worst week -24.7k / score 158.3 vs the base 135.5 (+16.8%): DD -3.3k (-9.8%) with income +5.5%; last 13 weeks +513k / DD 28.4k (base +494k / 29.1k), last 26 weeks +1,169k / DD 28.4k (base +1,134k / 31.6k); held-out 10 of 10, WF(a) 74% (passes 58%). With RDO2 x2 (AJ4): +4,951k / DD 30.1k / -23.8k / 164.4, held-out 10 of 10, WF(a) 72%. The worst week does not improve with AJ3 (-24.7k vs -24.3k); AJ4 -23.8k.
* LUCK (tape series x lots on the exact base, 30 date shifts, 27 of 30): V3B09 x2 30 of 30, V3C18 x2 30 of 30, V3B16 x2 29 of 30, joint x2 each 30 of 30 on score and on income (shifted copies of the books mostly lower the base: median score 128.7 vs 135.5).
* LADDER (all caps scaled: events x k, stream caps x k, stack cap x k, dl stack per lot; London R24_LO{k}, NY R30x_NY{k}, NY PM SN{k}_NP): the joint lowers the whole-book DD at every step against the base ladder: x2 80.2k vs 81.6k, x3 102.6k vs 106.3k, x5 171.5k vs 177.6k, with income +5.4% / +5.4% / +5.3% and score 121.2 / 142.6 / 139.3 vs 113.1 / 130.6 / 127.8. CAUTION: the v87 base ladder itself is not proportional at x2 (DD 81.6k = 1.20 x 2 x 33.9k; 1.05 at x3 and x5): the x2 episode is in the NP / London ladders (see the earlier ladder note), not in the Asia joint.
* MANAGED: V3B09 stop 60 / target 40, V3B16 stop 60 / target 60, V3C18 stop 15 / target 120 (the plain bracket) and its trail form (TR75_1, whole-book score 155.2 vs 141.6 plain, WF(a) 20%: a lead). Two of the three are volume-clock rows (exact-split builder, N +-2% held in the gate): boundary-sensitive.

## 2. Exact whole-book table (rows recent windows first: L13 / L26 columns)
| row | income k | max DD k | worst week k | score | L13 k | L13 DD k | L26 k | L26 DD k | held-out /10 | WF(a) % | DD / (k x x1 DD) | income / (k x x1) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| v87 base (AS84) | 4587 | 33.9 | -24.3 | 135.5 | 494 | 29.1 | 1134 | 31.6 |  |  |  |  |
| AJ3 | 4840 | 30.6 | -24.7 | 158.3 | 513 | 28.4 | 1169 | 28.4 | 10.0 | 74.0 |  |  |
| AJ4 | 4951 | 30.1 | -23.8 | 164.4 | 533 | 29.3 | 1209 | 29.3 | 10.0 | 72.0 |  |  |
| AS84 x2 (all caps scaled) | 9224 | 81.6 | -45.6 | 113.1 | 1015 | 53.5 | 2333 | 58.8 |  |  | 1.2 | 1.006 |
| AS84 x3 (all caps scaled) | 13882 | 106.3 | -70.2 | 130.6 | 1573 | 78.5 | 3579 | 105.5 |  |  | 1.05 | 1.009 |
| AS84 x5 (all caps scaled) | 22696 | 177.6 | -115.9 | 127.8 | 2521 | 132.0 | 5840 | 174.3 |  |  | 1.05 | 0.99 |
| AJ3 x2 (all caps scaled) | 9725 | 80.2 | -46.4 | 121.2 | 1052 | 52.1 | 2402 | 52.4 |  |  | 1.31 | 1.005 |
| AJ3 x3 (all caps scaled) | 14634 | 102.6 | -71.4 | 142.6 | 1628 | 76.5 | 3682 | 96.3 |  |  | 1.12 | 1.008 |
| AJ3 x5 (all caps scaled) | 23905 | 171.5 | -117.8 | 139.3 | 2590 | 128.6 | 5981 | 155.8 |  |  | 1.12 | 0.988 |

## 3. Linear screen: top 12 singles on v87 (w lots; recent windows first)
| set | stop pts | lots | income k | DD k | worst week k | score | L13 k | L13 DD k | L26 k | L26 DD k | held-out | WF(a) % | WF(b) % |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| V3B09 | 60.0 | 2 | 4730 | 31.2 | -24.1 | 151.8 | 504 | 28.0 | 1159 | 31.1 | 9 | 61 | 57 |
| RDO2 | 30.0 | 2 | 4769 | 31.4 | -24.1 | 151.7 | 526 | 27.8 | 1215 | 27.8 | 9 | 59 | 45 |
| V3B03 | 60.0 | 4 | 5005 | 33.1 | -23.6 | 151.2 | 537 | 24.8 | 1292 | 30.9 | 8 | 54 | 46 |
| V3C19 | 60.0 | 2 | 4731 | 31.7 | -24.1 | 149.3 | 508 | 28.0 | 1163 | 29.5 | 9 | 57 | 51 |
| V3C18 | 15.0 | 3 | 4769 | 31.9 | -25.9 | 149.3 | 504 | 29.7 | 1173 | 29.7 | 10 | 78 | 58 |
| V3A18 | 15.0 | 3 | 4741 | 31.9 | -25.9 | 148.6 | 494 | 29.7 | 1155 | 29.7 | 10 | 81 | 59 |
| V3C120 | 30.0 | 3 | 4818 | 32.6 | -28.3 | 147.9 | 509 | 27.1 | 1180 | 31.7 | 9 | 48 | 51 |
| V3C61 | 60.0 | 1 | 4701 | 31.9 | -24.3 | 147.5 | 505 | 29.2 | 1164 | 31.5 | 9 | 70 | 59 |
| V3C39 | 60.0 | 3 | 4849 | 33.0 | -26.6 | 146.7 | 532 | 23.8 | 1179 | 30.9 | 9 | 61 | 59 |
| RDO1 | 60.0 | 1 | 4685 | 32.4 | -24.2 | 144.4 | 499 | 26.2 | 1163 | 31.3 | 7 | 62 | 58 |
| V3B11 | 15.0 | 2 | 4689 | 32.5 | -26.1 | 144.3 | 499 | 26.1 | 1154 | 32.2 | 8 | 58 | 49 |
| V3C50 | 60.0 | 1 | 4690 | 32.6 | -24.4 | 144.0 | 498 | 27.9 | 1165 | 29.6 | 7 | 59 | 57 |

Greedy joint without dlt filters: step 1 V3B09 x2 -> 4730 k / DD 31.2 k / 151.8 / ho 9 / WF(a) 61%; step 2 V3C18 x2 -> 4852 k / DD 29.8 k / 162.7 / ho 10 / WF(a) 68%; step 3 V3B16 x2 -> 4956 k / DD 29.9 k / 166.0 / ho 10 / WF(a) 71%; step 4 RDO2 x2 -> 5138 k / DD 30.4 k / 169.1 / ho 10 / WF(a) 71%; step 5 V3B17 x1 -> 5220 k / DD 30.3 k / 172.0 / ho 10 / WF(a) 70%; step 6 V3B11 x1 -> 5271 k / DD 30.5 k / 172.6 / ho 10 / WF(a) 72%.

## 4. Caveats
Exact numbers are 1-lot-series sums and exact joint sets on the SAME 37 months used to pick (in-sample); 254 candidates were screened, so the top rows carry selection; walk-forward and held-out are the guard (10 of 10, 74%). V3A18 (same trigger family as V3C18, filter with dlt) is excluded for aggressor reproducibility. The books' own luck is on tape (shift-0 tape P0..P4 all positive for the three). Not done: exact luck (shifted exact sets), managed-key variants of V3B09 / V3B16, the same screen for London and NY PM (the order asks for them; other teams hold London).
