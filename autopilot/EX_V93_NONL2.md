# EX_V93_NONL2 (EX-FIT, 3 Dec 2026): the no-L2 stack on v93 TG, luck inside the stack, nested over the SELECTION

Base v93 +3,832k / DD 30.9k / ww -22.8k / 124.1 (exact TG, caps scaled). No-L2 = no London add (LNA10 is the L2-aware London book): Asia V2_pnf_7_1 x3 (TL3_EXF_R98_AS_V2_pnf_7_1_x3_TG), + V3B16 x3 joint (TL3_EXF_R105_AS_V2pnf_V3B16_x3x3_TG), + MX25 x3 (TL3_EXF_R108_AS_V2_MX25_TG, TL3_EXF_R108_AS_V2_V3B16_MX25_TG, stack cap 18,000 x (18 + lots) / 18), NP NPA02 x4 (TL3_EXF_R99_NP_NPA02_x4_TG). Code code/ex_fit/r108_sets.py, r110_wf.py, r111_nonl2.py, r109_selnest.py.
```
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| V2 | +3954k | 103.2% | 28.3k | -20.3k | -28.3k | 23.1k / 28.3k | 139.6 | 10/10, 10/10 | 30/30 |
| V2 + NPA02 | +4069k | 106.2% | 28.1k | -20.8k | -25.4k | 21.4k / 25.4k | 144.8 | 9/10, 9/10 | 30/30 |
| V2+MX25 | +3970k | 103.6% | 28.6k | -19.9k | -28.6k | 25.3k / 28.6k | 138.6 | 9/10, 9/10 | 30/30 |
| V2+MX25 + NPA02 | +4085k | 106.6% | 29.8k | -21.4k | -25.7k | 23.7k / 25.7k | 137.1 | 9/10, 7/10 | 28/30 |
| V2+V3B16 | +4091k | 106.7% | 27.8k | -17.5k | -25.9k | 21.4k / 25.9k | 147.1 | 9/10, 8/10 | 30/30 |
| V2+V3B16 + NPA02 | +4207k | 109.8% | 28.9k | -21.3k | -25.0k | 21.4k / 23.3k | 145.8 | 10/10, 9/10 | 29/30 |
| V2+V3B16+MX25 | +4107k | 107.2% | 28.6k | -18.0k | -26.2k | 22.1k / 26.2k | 143.4 | 9/10, 8/10 | 30/30 |
| V2+V3B16+MX25 + NPA02 | +4222k | 110.2% | 29.9k | -21.9k | -26.1k | 21.9k / 23.3k | 141.4 | 9/10, 8/10 | 28/30 |
| MX25 | +3848k | 100.4% | 29.2k | -22.4k | -28.6k | 25.3k / 29.1k | 131.7 | 9/10, 9/10 | 28/30 |
| MX25 + NPA02 | +3964k | 103.4% | 29.8k | -21.3k | -25.7k | 23.7k / 27.4k | 133.1 | 8/10, 7/10 | 28/30 |
| V3B16 | +3969k | 103.6% | 29.7k | -18.7k | -25.9k | 21.3k / 28.5k | 133.6 | 9/10, 9/10 | 30/30 |
| V3B16 + NPA02 | +4085k | 106.6% | 28.8k | -21.3k | -25.0k | 21.3k / 28.1k | 142.0 | 10/10, 8/10 | 30/30 |
| NPA02 | +3948k | 103.0% | 29.2k | -20.8k | -25.4k | 21.4k / 29.2k | 135.2 | 9/10, 8/10 | 29/30 |

NESTED over these 13 non-L2 subsets (lowest training DD at income >= 97%)
picked 10/10; test DD<=v93 8, income>=97% 10, score>v93 9, mean test DD -4.3%; picks ['V2+MX25 + NPA02', 'V2+V3B16 + NPA02', 'V2+MX25 + NPA02', 'V2+V3B16', 'V2 + NPA02', 'V2+V3B16 + NPA02', 'V2+V3B16 + NPA02', 'V2+MX25 + NPA02', 'V2+V3B16 + NPA02', 'V2']

LUCK of V2 INSIDE the stack (increment = stack minus the same stack without V2, i.e. halt / Asia stack cap interplay in the exact sets, shifted +-3..31)
V2 on v93+NPA02 (non-L2 stack): luck 30/30 (stack score 144.8 vs without 135.2)
V2 on v93+LNA10+NPA02: luck 24/30 (score 150.3 vs 145.0)
V2+V3B16 on v93+NPA02: luck 27/30

LADDER non-L2 stacks (Asia add + NPA02 x4 only; London / NY as v93 ladder)
V2 + NPA02 x1 +4069k DD 28.1k (x1.00) ww -20.8k wd -25.4k score 144.8
V2 + NPA02 x2 +7881k DD 57.5k (x2.04) ww -43.1k wd -48.6k score 137.1
V2 + NPA02 x3 +11984k DD 85.5k (x3.04) ww -63.9k wd -74.0k score 140.1
V2 + NPA02 x5 +19844k DD 142.2k (x5.06) ww -107.0k wd -122.6k score 139.5
V2+V3B16 + NPA02 x1 +4207k DD 28.9k (x1.00) ww -21.3k wd -25.0k score 145.8
V2+V3B16 + NPA02 x2 +8125k DD 57.8k (x2.00) ww -42.7k wd -49.5k score 140.6
V2+V3B16 + NPA02 x3 +12365k DD 86.7k (x3.00) ww -64.1k wd -74.5k score 142.7
V2+V3B16 + NPA02 x5 +20469k DD 143.7k (x4.98) ww -106.8k wd -124.0k score 142.4
V2+V3B16+MX25 + NPA02 x1 +4222k DD 29.9k (x1.00) ww -21.9k wd -26.1k score 141.4
V2+V3B16+MX25 + NPA02 x2 +8137k DD 59.3k (x1.99) ww -43.5k wd -51.2k score 137.1
V2+V3B16+MX25 + NPA02 x3 +12393k DD 89.2k (x2.99) ww -65.4k wd -77.3k score 138.9
V2+V3B16+MX25 + NPA02 x5 +20509k DD 147.8k (x4.95) ww -108.9k wd -128.5k score 138.8

```
## Equal-DD walk-forward (67 periods)
| row | income | max DD | score | held-out score>base | held-out DD<=base | (a) L13 | (a) L26 | (a) all | (a-strict) all | (b) L13 | (b) L26 | (b) all | periods |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| V2 | +3954k | 28.3k | 139.6 | 10/10 | 10/10 | 92% | 85% | 64% | 34% | 62% | 69% | 55% | 67 |
| V2 + NPA02 | +4069k | 28.1k | 144.8 | 9/10 | 9/10 | 85% | 81% | 63% | 25% | 62% | 73% | 52% | 67 |
| V2+MX25 | +3970k | 28.6k | 138.6 | 9/10 | 9/10 | 92% | 81% | 51% | 25% | 54% | 62% | 52% | 67 |
| V2+MX25 + NPA02 | +4085k | 29.8k | 137.1 | 9/10 | 7/10 | 92% | 85% | 57% | 24% | 62% | 73% | 55% | 67 |
| V2+V3B16 | +4091k | 27.8k | 147.1 | 9/10 | 8/10 | 92% | 85% | 73% | 42% | 54% | 65% | 60% | 67 |
| V2+V3B16 + NPA02 | +4207k | 28.9k | 145.8 | 10/10 | 9/10 | 85% | 85% | 67% | 45% | 54% | 65% | 61% | 67 |
| V2+V3B16+MX25 | +4107k | 28.6k | 143.4 | 9/10 | 8/10 | 92% | 88% | 66% | 34% | 54% | 65% | 60% | 67 |
| V2+V3B16+MX25 + NPA02 | +4222k | 29.9k | 141.4 | 9/10 | 8/10 | 92% | 88% | 61% | 33% | 54% | 65% | 63% | 67 |
| MX25 | +3848k | 29.2k | 131.7 | 9/10 | 9/10 | 77% | 65% | 42% | 22% | 54% | 58% | 46% | 67 |
| MX25 + NPA02 | +3964k | 29.8k | 133.1 | 8/10 | 7/10 | 92% | 88% | 51% | 28% | 77% | 81% | 60% | 67 |
| V3B16 | +3969k | 29.7k | 133.6 | 9/10 | 9/10 | 69% | 62% | 60% | 33% | 46% | 50% | 55% | 67 |
| V3B16 + NPA02 | +4085k | 28.8k | 142.0 | 10/10 | 8/10 | 85% | 81% | 61% | 36% | 69% | 69% | 58% | 67 |
| NPA02 | +3948k | 29.2k | 135.2 | 9/10 | 8/10 | 77% | 81% | 57% | 34% | 77% | 77% | 58% | 67 |


## (3) NESTED OVER THE SELECTION (linear, additive on the exact 1-lot series of the 988-set matrix; LABEL: not exact rows)
Inside each of the 10 training splits (3 of 5 blocks): every Asia / London / NP cell (575 / 149 / 59 by event hours) that is net positive in EACH training block, lots 1..6, greedy Asia -> London -> NP, choose the cell and lots with the lowest training DD at training income >= 97% of v93 and DD below v93; read the stack on the 2 test blocks. Result: test DD <= v93 in 3 of 10 splits, mean test DD change +14.8% (worst +80.5%), income >= 97% 10 of 10; with 'best training score' as the rule: 0 of 10, mean +63.8%. The three cells fixed from the full sample (V2 x3 + LNA10 x1 + NPA02 x4), read on the same test pairs: DD <= v93 8 of 10, mean -3.3% (linear; the full-sample linear DD is 29.5k vs 27.6k exact).
## Reading
* NO-L2 stack: V2 x3 + NPA02 x4 = +4,069k (106.2%) / DD 28.1k (-9.1%) / ww -20.8k (2.0k better) / wd -25.4k / L13 DD 21.4k / L26 25.4k / score 144.8; held-out 9/10 and 9/10; luck 30/30; WF(a) 63% all / 81% L26 / 85% L13; ladder x2 57.5k (x2.04), x3 85.5k (x3.04), x5 142.2k (x5.06), scores 137 to 140. Nested over the 13 no-L2 subsets: picked 10/10, test DD <= v93 8/10, income >= 97% 10/10, mean test DD -4.3%.
* V2 + V3B16 + NPA02: +4,207k (109.8%) / 28.9k / ww -21.3k / 145.8, held-out 10/10, 9/10, luck 29, WF 67%, ladder x2.00 / 2.99 / 4.98. V2 + V3B16 alone: 27.8k / ww -17.5k / 147.1 (the best no-L2 DD and worst week), WF 73%, luck 30. MX25 x3 ADDS nothing: V2 + MX25 28.6k, + NPA02 29.8k, V2 + V3B16 + MX25 28.6k / 29.9k (WF 57-66%, held-out DD 7-8/10).
* (2) LUCK of V2 inside the stack (increment = exact stack minus the exact stack without V2, i.e. consec-3 halt and Asia stack cap interplay included): non-L2 (v93 + NPA02): 30/30; with LNA10 and NPA02: 24/30 (below the 27 bar: LNA10 already takes part of the same days); V2 + V3B16 on v93 + NPA02: 27/30.
* (3) HOW MUCH OF -10.7% DD SURVIVES: re-picking the cells inside training does not reproduce the stack (3/10 splits, mean +14.8%), so the cell CHOICE carries the whole cut; the three chosen cells held fixed give about -3% to -4% on the test pairs (linear -3.3%, nested over the subsets -4.3%). Plan on roughly a third of the in-sample cut (-3% to -4% DD) and treat V2_pnf_7_1 / LNA10 / NPA02 as picked by selection until the cells' own gates (neighbours, drift) pass.
