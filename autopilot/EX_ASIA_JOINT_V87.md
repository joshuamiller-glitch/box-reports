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

## 5. GATES on AJ3 / AJ4 (3 Dec; order: nested held-out, perturbation, own bracket grids + keys, luck 'cell x k', boundary sensitivity)
### 5a. NESTED held-out (the pick is re-done inside the training blocks only; 254 candidates, greedy 3 books, 1-4 lots; exact 1-lot series added to the exact base; linear screen basis)
| test blocks (0 = oldest) | pick made on the other 3 blocks | train score | train base | TEST score | test base | test DD k | test base DD k | win on score | win on DD |
|---|---|---|---|---|---|---|---|---|---|
| (0, 1) | V3B03 x3 + V3A23 x2 + V3A04 x2 | 133.6 | 101.3 | 33.6 | 36.6 | 35.5 | 31.6 | False | False |
| (0, 2) | V3C18 x4 + V3C50 x2 + V3C66 x1 | 125.0 | 92.1 | 44.2 | 46.4 | 35.8 | 31.6 | False | False |
| (0, 3) | V3A23 x3 + V3C22 x2 + V3B17 x1 | 112.9 | 88.4 | 46.8 | 49.1 | 37.5 | 33.9 | False | False |
| (0, 4) | V3A05 x3 + V3A09 x2 + V3C76 x1 | 103.5 | 79.1 | 55.4 | 57.7 | 35.3 | 33.0 | False | False |
| (1, 2) | V3C19 x4 + V3B11 x4 + V3C09 x1 | 116.3 | 89.6 | 44.7 | 55.5 | 38.6 | 28.0 | False | False |
| (1, 3) | RDO2 x2 + V3B17 x2 + V3C18 x1 | 108.9 | 85.9 | 60.5 | 51.6 | 31.2 | 33.9 | True | True |
| (1, 4) | V3B17 x4 + V3C112 x1 + MX50 x2 | 106.8 | 76.7 | 49.5 | 60.3 | 44.6 | 33.0 | False | False |
| (2, 3) | V3B09 x3 + V3C146 x1 + V3B11 x2 | 92.1 | 76.5 | 64.8 | 60.8 | 33.7 | 33.9 | True | True |
| (2, 4) | V3C19 x2 + V3B11 x1 + V3A24 x1 | 86.6 | 67.5 | 73.2 | 69.7 | 32.6 | 33.0 | True | True |
| (3, 4) | V3C121 x2 + V3C07 x1 + V3A05 x1 | 80.7 | 66.0 | 68.9 | 73.8 | 38.6 | 33.9 | False | False |

RESULT: nested held-out 3 of 10 on score and 3 of 10 on DD. The plain held-out of AJ3 (10 of 10) uses a pick made on all five blocks (selection bias): when the whole pick procedure (254 candidates, greedy joint) is repeated inside the training blocks, the picked joint beats the base on the test blocks in only 3 of 10 splits and the picks differ every time. So the procedure is NOT validated out of sample; AJ3 is an in-sample pick. (Caveat: the test blocks are 2 of 5 non-contiguous blocks, base on the same blocks.)

### 5b. PERTURBATION on exact sets (lots +-1 per book, V3C18 delay 45 / 75; whole-book v87)
| set | income k | max DD k | worst week k | score | L13 DD k | L26 DD k |
|---|---|---|---|---|---|---|
| AJ3p_B09m | 4818 | 30.1 | -24.9 | 159.8 | 28.6 | 28.6 |
| AJ3p_B09p | 4897 | 31.0 | -24.5 | 158.0 | 28.2 | 28.2 |
| AJ3p_B16m | 4814 | 31.1 | -24.4 | 154.7 | 30.2 | 30.2 |
| AJ3p_B16p | 4896 | 31.3 | -25.0 | 156.3 | 27.7 | 27.7 |
| AJ3p_C18d45 | 4835 | 30.6 | -24.7 | 158.2 | 28.1 | 28.1 |
| AJ3p_C18d75 | 4830 | 31.1 | -24.4 | 155.2 | 28.1 | 28.1 |
| AJ3p_C18m | 4815 | 30.7 | -25.1 | 156.6 | 27.9 | 27.9 |
| AJ3p_C18p | 4903 | 30.0 | -25.2 | 163.2 | 30.0 | 30.0 |
| AJ4p_R2m | 4923 | 29.8 | -24.1 | 165.1 | 28.7 | 28.7 |
| AJ4p_R2p | 5034 | 30.1 | -24.7 | 167.1 | 29.5 | 29.5 |

Reference AJ3 +4,840k / 30.6k / -24.7k / 158.3; AJ4 164.4. All perturbations stay at 154.7-163.2 (AJ3) and 165.1 / 167.1 (AJ4), DD 29.8-31.3k vs the base 33.9k: the joint is NOT fragile to lots +-1 or to the V3C18 delay.

### 5c. Own 72-bracket grids (tape, 15-min delay) and exit keys
V3B09 (vsess_120 tape_speed_follow, e_t40_s60_T0): rank 4 of 72 by net (+65.5k, 87% of the best e_t60_s30_T0 +75.8k), net / DD rank 8 (5.52 vs best 9.47 at e_t40_s30_T0), 39 brackets with >= 4 positive periods, 56 positive. V3B16 (vsess_30 bands_vwap_break, e_t60_s60_T0): rank 2 by net (+61.5k, 93% of best e_t120_s60_T0), net / DD rank 2 (11.09), 47 brackets with >= 4 positive periods. RDO2 (tm240 bollinger_walk, e_t120_s30_T0): rank 1 by net (+78.0k), net / DD rank 4 (4.46 vs best e_t60_s15 5.43), 29 brackets with >= 4 positive periods. V3C18: rank 6 / 2 (earlier note). EXACT KEYS (one book keyed at a time, G75_30 / TR50_1 / TR75_1 / CUT15_50, whole-book score vs AJ3 158.3 / AJ4 164.4): no key helps the score: give-back G75_30 lowers it (148.7 B09, 152.7 B16, 155.8 C18, 156.1 RDO2); trail and cut keys are neutral (157.2-158.4 / 163.5-164.5); only V3C18 with TR75_1 shows a lower last-13-week DD (24.8k vs 28.4k) at 158.4. Keys on these books are therefore not needed.

### 5d. Luck 'cell x k on base v87' (tape series added to the exact base, 27 of 30)
V3B09 x2 30 / 30 (score 151.6), V3C18 x2 30 / 30 (144.9), V3B16 x2 29 / 30 (142.6), RDO2 x2 30 / 30 (156.8, DD 30.4k), joint AJ3 30 / 30 (161.2), joint AJ4 30 / 30 (163.0); RDO2 plain tape luck 30 / 30.

### 5e. Boundary sensitivity of the volume-clock rows (exact-split threshold +-1 contract, tape, 15-min delay)
| book | bars | 5-period net $ | P0 | P1 | P2 | P3 | P4 | periods + | trades |
|---|---|---|---|---|---|---|---|---|---|
| V3B09 | as built | 65545 | 12809 | 17919 | 12147 | 10546 | 12124 | 5 | 675 |
| V3B09 | threshold +1 contract | 30792 | -9328 | 21952 | 5431 | 6559 | 6178 | 4 | 675 |
| V3B09 | threshold -1 contract | 38565 | 10632 | 5178 | 10246 | -3924 | 16433 | 4 | 658 |
| V3B16 | as built | 61510 | 9584 | 20889 | 15234 | 8134 | 7669 | 5 | 428 |
| V3B16 | threshold +1 contract | 60865 | 13620 | 18402 | 17266 | 5033 | 6544 | 5 | 417 |
| V3B16 | threshold -1 contract | 62544 | 14214 | 18255 | 13221 | 8196 | 8658 | 5 | 425 |

V3B09 (vsess_120) is BOUNDARY-FRAGILE: +-1 contract halves its net (+65.5k -> +30.8k / +38.6k) and makes one period negative each way (P0 -9.3k at +1, P3 -3.9k at -1); V3B16 (vsess_30) is robust (+60.9k / +62.5k, 5 of 5 periods). Because V3B09 is the largest contributor to AJ3, a form WITHOUT it was scored on the linear screen: V3C18 x2 + V3B16 x2: +4,812k / DD 30.6k / ww -26.1k / score 157.1, held-out 10 / 10, WF(a) 82%, L13 DD 28.1k; with RDO2 x2: +4,995k / 31.1k / -24.8k / 160.8, 10 / 10, WF(a) 72%. So the joint does not depend on V3B09.

### 5f. READ
AJ3 / AJ4 pass: perturbation, own brackets (plateaus), luck 'cell x k', plain held-out and WF(a). They FAIL / are unproven on: nested held-out (3 of 10) and, for V3B09, boundary sensitivity. Recommended form: V3C18 x2 + V3B16 x2 (+ RDO2 x2), without V3B09 (exact sets for that form are not built yet).

## 6. FORM WITHOUT V3B09 (exact, v87) and SINGLE-CELL NESTED TEST (3 Dec)
### 6a. Exact sets: AJ2 = Asia v84 + V3C18 x2 + V3B16 x2; AJ2R = AJ2 + RDO2 x2 (15-min delay; perturbation: lots +-1, V3C18 delay 45 / 75)
| set | income k | max DD k | worst week k | score | L13 k | L13 DD k | L26 k | L26 DD k |
|---|---|---|---|---|---|---|---|---|
| base AS84 | 4587 | 33.9 | -24.3 | 135.5 | 494 | 29.1 | 1134 | 31.6 |
| AJ3 | 4840 | 30.6 | -24.7 | 158.3 | 513 | 28.4 | 1169 | 28.4 |
| AJ2 | 4756 | 31.7 | -25.1 | 149.9 | 507 | 28.8 | 1157 | 28.8 |
| AJ2R | 4868 | 29.9 | -24.1 | 162.9 | 527 | 29.6 | 1197 | 29.6 |
| AJ2Rp_R2m | 4839 | 29.6 | -24.5 | 163.6 | 522 | 29.0 | 1189 | 29.0 |
| AJ2Rp_R2p | 4951 | 30.0 | -23.4 | 165.3 | 542 | 29.9 | 1229 | 29.9 |
| AJ2p_B16m | 4731 | 31.7 | -24.8 | 149.0 | 502 | 30.6 | 1155 | 30.6 |
| AJ2p_B16p | 4812 | 31.7 | -25.5 | 151.7 | 515 | 28.1 | 1163 | 28.1 |
| AJ2p_C18d45 | 4752 | 31.7 | -25.1 | 149.7 | 508 | 28.5 | 1158 | 28.5 |
| AJ2p_C18d75 | 4747 | 31.7 | -24.8 | 149.6 | 508 | 28.5 | 1159 | 28.5 |
| AJ2p_C18m | 4732 | 31.4 | -25.5 | 150.6 | 505 | 28.2 | 1153 | 28.2 |
| AJ2p_C18p | 4819 | 30.5 | -25.6 | 157.9 | 506 | 30.4 | 1168 | 30.4 |

AJ2: +4,756k / DD 31.7k / ww -25.1k / score 149.9 (vs base 135.5; AJ3 with V3B09 158.3); held-out 10 / 10, WF(a) 75% (pick on all data: selection-biased, see 5a). AJ2R: +4,868k / DD 29.9k / ww -24.1k / score 162.9, held-out 10 / 10, WF(a) 72% (the best exact form without V3B09: DD -4.0k, worst week -0.2k better than base). Perturbation: AJ2 149.0-157.9, AJ2R 163.6-165.3: stable. LADDER of AJ2, all caps scaled: x2 DD 82.4k (base ladder 81.6k), x3 106.6k (106.3k), x5 178.1k (177.6k), income +3.6-3.7%: unlike AJ3 (which lowered the ladder DD 1.7-3.5%), AJ2 leaves the ladder DD unchanged and only adds income; the ladder of AJ2R is not built.
Ladder table (AJ2):
| row | income k | max DD k | worst week k | score | DD / (k x x1) |
|---|---|---|---|---|---|
| AS84 x2 (all caps scaled) | 9224 | 81.6 | -45.6 | 113.1 | 1.2 |
| AS84 x3 (all caps scaled) | 13882 | 106.3 | -70.2 | 130.6 | 1.05 |
| AS84 x5 (all caps scaled) | 22696 | 177.6 | -115.9 | 127.8 | 1.05 |
| AJ2 x2 (all caps scaled) | 9562 | 82.4 | -47.3 | 116.1 | 1.3 |
| AJ2 x3 (all caps scaled) | 14390 | 106.6 | -72.6 | 135.0 | 1.12 |
| AJ2 x5 (all caps scaled) | 23508 | 178.1 | -119.9 | 132.0 | 1.12 |

### 6b. SINGLE-CELL NESTED TEST (leave-blocks-out; 10 splits = 3 blocks train / 2 blocks test; lots 1..6 chosen on the training blocks only; read on the test blocks vs the base on the same blocks)
| cell | series | test wins on score /10 | test wins on DD /10 | splits with no pick | lots picked per split |
|---|---|---|---|---|---|
| V3C18 | 1-lot exact, no delay | 7 | 5 | 0 | 6 6 6 6 3 3 3 3 3 1 |
| V3B16 | 1-lot exact, no delay | 7 | 6 | 1 | 6 3 3 3 1 1 2 1 2 0 |
| RDO2 | 1-lot exact, no delay | 9 | 8 | 0 | 2 2 2 2 2 2 3 2 2 1 |
| V3B09 | 1-lot exact, no delay | 9 | 8 | 0 | 2 3 2 2 4 2 2 3 2 1 |
| NPA04 | 1-lot exact, no delay | 7 | 6 | 1 | 6 6 6 6 4 4 3 4 3 0 |
| NPC02 | 1-lot exact, no delay | 10 | 7 | 0 | 5 5 5 5 5 5 3 5 3 3 |
| NPA02 | 1-lot exact, no delay | 5 | 5 | 1 | 6 4 4 4 2 2 2 2 2 0 |
| V3C18d60 | 1-lot exact, with open delay | 7 | 5 | 0 | 5 6 6 5 3 3 3 3 3 1 |
| V3C18d15 | 1-lot exact, with open delay | 7 | 5 | 0 | 6 6 6 6 3 3 3 3 3 1 |
| V3B16d15 | 1-lot exact, with open delay | 7 | 6 | 1 | 6 3 3 3 1 1 2 1 2 0 |
| RDO2d15 | 1-lot exact, with open delay | 9 | 9 | 0 | 2 2 2 2 2 2 3 2 2 2 |

Context, all 170 managed no-dlt Asia candidates of the screen with the same test (undelayed series): wins on score >= 7 of 10 for 16 cells, >= 8 for 11, >= 9 for 7; wins on DD >= 7 for 4; the MEDIAN cell wins 0 of 10 (no pick or loses on the test blocks).
READING: single Asia cells that generalise on this test: RDO2 (9 of 10 on score, 8-9 of 10 on DD, lots 2-3 stable in every split) and V3B09 (9 / 8, but boundary-fragile); V3C18 and V3B16 reach 7 of 10 on score (5-6 on DD) and need 3-6 lots in training (unstable lots). Only 7 of 170 candidates reach 9 of 10, so RDO2 and V3B09 are in the top 4%; but these names were picked on all data, so the test is optimistic; the benchmark above is the honest comparison. NY PM candidates (same test, exact 1-lot series TL3_HF_NPxx, base v87): NPC02 10 of 10 on score (7 on DD, lots 3-5), NPA04 7 / 6 (lots 3-6, one no-pick), NPA02 5 / 5 (one no-pick): NPC02 generalises, NPA04 marginally, NPA02 not.
