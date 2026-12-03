# EX_V93_FINALSTACK (EX-FIT, 3 Dec 2026): final fade stack on v93 TG with the chosen exits; no-London, no-L2, V3B16 + V3C18d15 only; robustness on v84

v93 TG base: +3,832k / DD 30.9k / ww -22.8k / wd -28.3k / L13 DD 23.1k / L26 DD 30.9k / 124.1 (exact, caps lots-scaled). Chosen exits (EX-GATE, confirmed by my managed-form rows below): V2_pnf_7_1 x3 G keep 75% arm 50% + cut 15 / 0.5 (my own best single form G50_75 gives the same DD 28.3k, ww -19.6k, luck 29); V3C18d15 x4 G50_67 (DD 29.4k -> 28.3k, L13 DD 27.5k -> 22.7k, luck 30); V3B16 x3 and NPA02 x4 plain (managed forms worsen DD / luck: V3B16 G50_75 luck 23, NPA02 G50_75 DD 30.5k). Asia joint A4 = V2 (G50_75C15_50) + V3B16 plain + V3C18d15 (G50_67), shared stack loss cap 18,000 x (18 + 3 + 3 + 4) / 18 = 28,000 (TL3_EXF_R116_AS_A4_TG); A5 = V3B16 + V3C18d15 (cap 23,000; TL3_EXF_R116_AS_A5_TG). London LNA10 x1 = TL3_EXF_R99_LO_LNA10_x1_TG; LNA10 WITHOUT its L2 filter = TL3_EXF_R113_LO_LNA10noL2_x1_TG (events HF_LNA10_noL2); NPA02 x4 = TL3_EXF_R99_NP_NPA02_x4_TG. Whole book = sum of the independent exact session sets. Code code/ex_fit/r112_sets.py, r116_sets.py, r118_final.py, r117_wf.py, r114_forms.py.

## 1. Managed-exit forms, each add alone on v93 TG (stack cap lots-scaled; forms: G = give-back [arm, keep], C = cut at [minutes, fraction], T = time exit in minutes cut from the event's exit_ts)
```
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| V2_pnf_7_1 plain | +3954k | 103.2% | 28.3k | -20.3k | -28.3k | 23.1k / 28.3k | 139.6 | 10/10, 10/10 | 30/30 |
| V2_pnf_7_1 G50_75 | +3942k | 102.9% | 28.3k | -19.6k | -28.3k | 23.1k / 28.3k | 139.1 | 10/10, 10/10 | 29/30 |
| V2_pnf_7_1 G50_67 | +3939k | 102.8% | 28.3k | -19.9k | -28.3k | 23.1k / 28.3k | 139.0 | 10/10, 10/10 | 28/30 |
| V2_pnf_7_1 G30_75 | +3894k | 101.6% | 29.7k | -19.6k | -28.3k | 23.1k / 29.7k | 131.3 | 10/10, 10/10 | 28/30 |
| V2_pnf_7_1 C15_50 | +3955k | 103.2% | 28.3k | -20.3k | -28.3k | 23.1k / 28.3k | 139.6 | 10/10, 10/10 | 30/30 |
| V2_pnf_7_1 C30_50 | +3943k | 102.9% | 28.3k | -20.3k | -28.3k | 23.1k / 28.3k | 139.2 | 10/10, 10/10 | 30/30 |
| V2_pnf_7_1 G50_75C15_50 | +3944k | 102.9% | 28.3k | -19.6k | -28.3k | 23.1k / 28.3k | 139.2 | 10/10, 10/10 | 28/30 |
| V2_pnf_7_1 T60 | +3882k | 101.3% | 28.7k | -19.7k | -28.3k | 23.1k / 28.3k | 135.4 | 10/10, 10/10 | 29/30 |
| V2_pnf_7_1 T120 | +3904k | 101.9% | 28.3k | -19.5k | -28.3k | 23.1k / 28.3k | 137.8 | 10/10, 10/10 | 29/30 |
| V3B16 plain | +3969k | 103.6% | 29.7k | -18.7k | -25.9k | 21.3k / 28.5k | 133.6 | 9/10, 9/10 | 30/30 |
| V3B16 G50_75 | +3954k | 103.2% | 29.9k | -18.9k | -27.3k | 21.7k / 29.9k | 132.1 | 9/10, 9/10 | 23/30 |
| V3B16 G50_67 | +3945k | 102.9% | 30.0k | -19.4k | -27.4k | 22.0k / 30.0k | 131.4 | 9/10, 9/10 | 23/30 |
| V3B16 G30_75 | +3921k | 102.3% | 30.4k | -20.9k | -27.9k | 22.5k / 30.4k | 129.1 | 9/10, 9/10 | 23/30 |
| V3B16 C15_50 | +3966k | 103.5% | 29.7k | -18.7k | -25.9k | 21.3k / 28.5k | 133.5 | 9/10, 9/10 | 30/30 |
| V3B16 C30_50 | +3967k | 103.5% | 29.7k | -18.7k | -25.9k | 21.3k / 28.5k | 133.5 | 9/10, 9/10 | 30/30 |
| V3B16 G50_75C15_50 | +3952k | 103.1% | 29.9k | -18.9k | -27.3k | 21.7k / 29.9k | 132.0 | 9/10, 9/10 | 23/30 |
| V3B16 T60 | +3902k | 101.8% | 29.0k | -21.4k | -25.9k | 22.8k / 28.5k | 134.8 | 8/10, 8/10 | 30/30 |
| V3B16 T120 | +3935k | 102.7% | 32.8k | -19.0k | -25.9k | 21.3k / 28.5k | 119.9 | 5/10, 5/10 | 10/30 |
| V3C18d15 plain | +4010k | 104.6% | 29.4k | -20.7k | -28.3k | 27.5k / 29.4k | 136.5 | 8/10, 8/10 | 29/30 |
| V3C18d15 G50_75 | +3991k | 104.1% | 28.3k | -21.4k | -28.3k | 22.2k / 28.3k | 140.9 | 9/10, 8/10 | 30/30 |
| V3C18d15 G50_67 | +4003k | 104.5% | 28.3k | -21.5k | -28.3k | 22.7k / 28.3k | 141.3 | 9/10, 8/10 | 30/30 |
| V3C18d15 G30_75 | +3948k | 103.0% | 28.6k | -20.8k | -28.3k | 22.2k / 28.3k | 138.0 | 8/10, 8/10 | 30/30 |
| V3C18d15 C15_50 | +3993k | 104.2% | 29.4k | -20.7k | -28.3k | 27.3k / 29.4k | 135.9 | 9/10, 8/10 | 30/30 |
| V3C18d15 C30_50 | +4006k | 104.5% | 29.4k | -20.6k | -28.3k | 27.5k / 29.4k | 136.4 | 9/10, 8/10 | 29/30 |
| V3C18d15 G50_75C15_50 | +3976k | 103.7% | 28.3k | -21.4k | -28.3k | 22.0k / 28.3k | 140.3 | 9/10, 8/10 | 30/30 |
| V3C18d15 T60 | +3927k | 102.5% | 29.4k | -19.7k | -28.3k | 22.2k / 29.4k | 133.7 | 8/10, 8/10 | 29/30 |
| V3C18d15 T120 | +3956k | 103.2% | 29.4k | -19.7k | -28.3k | 23.0k / 29.4k | 134.7 | 8/10, 8/10 | 29/30 |
| NPA02 plain | +3948k | 103.0% | 29.2k | -20.8k | -25.4k | 21.4k / 29.2k | 135.2 | 9/10, 8/10 | 29/30 |
| NPA02 G50_75 | +3900k | 101.8% | 30.5k | -20.8k | -26.4k | 22.7k / 30.5k | 127.8 | 8/10, 5/10 | 24/30 |
| NPA02 G50_67 | +3908k | 102.0% | 30.7k | -20.9k | -26.6k | 22.9k / 30.7k | 127.4 | 8/10, 5/10 | 24/30 |
| NPA02 G30_75 | +3889k | 101.5% | 30.9k | -20.9k | -27.7k | 21.7k / 30.9k | 125.9 | 10/10, 3/10 | 21/30 |
| NPA02 C15_50 | +3943k | 102.9% | 29.2k | -20.9k | -25.4k | 21.4k / 29.2k | 135.0 | 8/10, 8/10 | 29/30 |
| NPA02 C30_50 | +3945k | 102.9% | 29.2k | -20.5k | -25.4k | 21.4k / 29.2k | 135.1 | 9/10, 8/10 | 29/30 |
| NPA02 G50_75C15_50 | +3901k | 101.8% | 30.5k | -21.7k | -26.4k | 22.7k / 30.5k | 127.8 | 8/10, 5/10 | 24/30 |
| NPA02 T60 | +3948k | 103.0% | 29.2k | -20.8k | -25.4k | 21.4k / 29.2k | 135.2 | 9/10, 8/10 | 29/30 |
| NPA02 T120 | +3948k | 103.0% | 29.2k | -20.8k | -25.4k | 21.4k / 29.2k | 135.2 | 9/10, 8/10 | 29/30 |

```
## 2. Final rows, ladder, luck, robustness
```
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| (a) A4 + LNA10 + NPA02 | +4443k | 115.9% | 27.4k | -19.4k | -24.7k | 19.6k / 21.8k | 162.4 | 10/10, 9/10 | 30/30 |
| (b) A4 + NPA02 (no London) | +4368k | 114.0% | 28.5k | -17.4k | -24.8k | 21.9k / 23.0k | 153.2 | 10/10, 7/10 | 30/30 |
| (c) A4 + LNA10 noL2 + NPA02 | +4405k | 114.9% | 29.8k | -20.4k | -24.7k | 19.6k / 24.2k | 147.9 | 9/10, 7/10 | 30/30 |
| (d) V3B16 + V3C18d15 only | +4140k | 108.0% | 28.5k | -18.7k | -25.9k | 24.5k / 25.9k | 145.1 | 9/10, 8/10 | 30/30 |
| (d2) V3B16 + V3C18d15 + NPA02 | +4256k | 111.1% | 28.5k | -20.0k | -24.8k | 22.8k / 23.3k | 149.2 | 10/10, 7/10 | 30/30 |
| A4 alone | +4252k | 111.0% | 28.5k | -16.1k | -25.9k | 22.0k / 25.9k | 149.0 | 10/10, 7/10 | 30/30 |
| A4 + LNA10 | +4327k | 112.9% | 27.3k | -15.8k | -24.7k | 21.3k / 24.7k | 158.6 | 10/10, 10/10 | 30/30 |
| A4 + LNA10 noL2 | +4289k | 111.9% | 28.6k | -16.7k | -27.2k | 21.3k / 27.2k | 149.9 | 10/10, 9/10 | 30/30 |
| LNA10 noL2 | +3870k | 101.0% | 34.4k | -20.0k | -29.5k | 20.3k / 34.4k | 112.4 | 2/10, 2/10 | 2/30 |

NESTED over these 9 rows (lowest training DD at income >= 97%)
picked 10/10; test DD<=v93 7, income>=97% 10, mean test DD -7.1%; picks ['(a) A4 + LNA10 + NPA02', 'A4 + LNA10', '(b) A4 + NPA02 (no London)', 'A4 + LNA10', '(c) A4 + LNA10 noL2 + NPA02', '(d) V3B16 + V3C18d15 only', 'A4 + LNA10', '(a) A4 + LNA10 + NPA02', 'A4 + LNA10', 'A4 + LNA10']

LUCK of the Asia joint inside each stack (stack minus stack with v93 Asia):
(a) A4 + LNA10 + NPA02 Asia joint luck 29/30
(b) A4 + NPA02 (no London) Asia joint luck 27/30
(c) A4 + LNA10 noL2 + NPA02 Asia joint luck 29/30
(d) V3B16 + V3C18d15 only Asia joint luck 30/30

LADDER x1/x2/x3/x5 (all sessions x k, caps scaled)
(a) x1 +4443k DD 27.4k (x1.00) ww -19.4k wd -24.7k score 162.4
(a) x2 +8568k DD 56.3k (x2.06) ww -32.8k wd -47.7k score 152.1
(a) x3 +13015k DD 83.6k (x3.06) ww -51.9k wd -71.6k score 155.7
(a) x5 +21533k DD 139.9k (x5.12) ww -84.5k wd -119.3k score 153.9
(b) x1 +4368k DD 28.5k (x1.00) ww -17.4k wd -24.8k score 153.2
(b) x2 +8455k DD 57.6k (x2.02) ww -34.1k wd -48.0k score 146.8
(b) x3 +12857k DD 86.1k (x3.02) ww -50.9k wd -72.2k score 149.3
(b) x5 +21291k DD 143.7k (x5.04) ww -84.8k wd -120.3k score 148.2
(c) x1 +4405k DD 29.8k (x1.00) ww -20.4k wd -24.7k score 147.9
(c) x2 +8514k DD 56.0k (x1.88) ww -33.5k wd -48.0k score 152.1
(c) x3 +12923k DD 84.5k (x2.84) ww -53.8k wd -72.3k score 152.9
(c) x5 +21387k DD 139.2k (x4.67) ww -87.3k wd -120.3k score 153.6
(d) x1 +4140k DD 28.5k (x1.00) ww -18.7k wd -25.9k score 145.1
(d) x2 +8077k DD 57.6k (x2.02) ww -32.9k wd -51.0k score 140.2
(d) x3 +12177k DD 90.1k (x3.16) ww -57.6k wd -76.9k score 135.2
(d) x5 +20139k DD 150.3k (x5.27) ww -97.8k wd -127.9k score 134.0
(d2) x1 +4256k DD 28.5k (x1.00) ww -20.0k wd -24.8k score 149.2
(d2) x2 +8262k DD 57.6k (x2.02) ww -35.6k wd -48.0k score 143.5
(d2) x3 +12552k DD 86.1k (x3.02) ww -55.6k wd -72.2k score 145.8
(d2) x5 +20793k DD 143.7k (x5.04) ww -91.1k wd -120.3k score 144.7

ROBUSTNESS on the v84 TG base (AS m4n4x3 + LO + NY f4d8 + NP): add rows, plain brackets
v84 base: +3971k DD 38.2k ww -24.1k score 104.0
| add on v84 | income | % v84 | DD | ww | score | held-out | luck |
|---|---|---|---|---|---|---|---|
| ASIA V2_pnf_7_1 x3 plain | +4092k | 103.1% | 38.5k | -24.2k | 106.4 | 10/10, 6/10 | luck 10/30 |
| ASIA V3B16 x3 plain | +4108k | 103.5% | 38.2k | -24.6k | 107.6 | 5/10, 5/10 | luck 13/30 |
| ASIA V3C18d15 x4 plain | +4148k | 104.5% | 37.1k | -19.7k | 111.8 | 8/10, 8/10 | luck 22/30 |
| ASIA MX25 x3 plain | +3987k | 100.4% | 38.2k | -24.7k | 104.4 | 4/10, 7/10 | luck 26/30 |
| ASIA RDO10 x5 plain | +4006k | 100.9% | 42.6k | -24.5k | 94.0 | 1/10, 1/10 | luck 11/30 |
| ASIA BOTH7_vol_500 x6 plain | +4027k | 101.4% | 42.8k | -25.2k | 94.0 | 4/10, 4/10 | luck 11/30 |
| LON LNA10 x1 | +4046k | 101.9% | 37.2k | -24.4k | 108.8 | 7/10, 5/10 | luck 23/30 |
| LON LNA10 noL2 x1 | +4008k | 100.9% | 41.8k | -24.9k | 96.0 | 3/10, 3/10 | luck 10/30 |
| NP NPA02 x4 | +4086k | 102.9% | 39.9k | -28.0k | 102.4 | 4/10, 4/10 | luck 12/30 |

```
## Equal-DD walk-forward (67 periods)
| row | income | max DD | score | held-out score>base | held-out DD<=base | (a) L13 | (a) L26 | (a) all | (a-strict) all | (b) L13 | (b) L26 | (b) all | periods |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| (a) A4 + LNA10 + NPA02 | +4443k | 27.4k | 162.4 | 10/10 | 9/10 | 100% | 92% | 82% | 33% | 62% | 73% | 63% | 67 |
| (b) A4 + NPA02 (no London) | +4368k | 28.5k | 153.2 | 10/10 | 7/10 | 100% | 96% | 82% | 43% | 69% | 77% | 69% | 67 |
| (c) A4 + LNA10 noL2 + NPA02 | +4405k | 29.8k | 147.9 | 9/10 | 7/10 | 92% | 88% | 70% | 45% | 69% | 73% | 66% | 67 |
| (d) V3B16 + V3C18d15 only | +4140k | 28.5k | 145.1 | 9/10 | 8/10 | 92% | 77% | 70% | 34% | 77% | 69% | 58% | 67 |
| (d2) V3B16 + V3C18d15 + NPA02 | +4256k | 28.5k | 149.2 | 10/10 | 7/10 | 92% | 88% | 79% | 39% | 69% | 73% | 64% | 67 |
| A4 alone | +4252k | 28.5k | 149.0 | 10/10 | 7/10 | 100% | 96% | 78% | 34% | 69% | 73% | 63% | 67 |
| A4 + LNA10 | +4327k | 27.3k | 158.6 | 10/10 | 10/10 | 100% | 92% | 82% | 36% | 62% | 65% | 60% | 67 |
| A4 + LNA10 noL2 | +4289k | 28.6k | 149.9 | 10/10 | 9/10 | 100% | 85% | 70% | 40% | 69% | 65% | 61% | 67 |
| LNA10 noL2 | +3870k | 34.4k | 112.4 | 2/10 | 2/10 | 15% | 12% | 36% | 10% | 62% | 50% | 45% | 67 |


## Which manager each exact add used (for the packs)
* ASIA adds (V2_pnf_7_1, V3B16, V3C18d15, MX25 ...): the Asia session ls_mgr (class LS, sess AS, mxre one_new_extreme from 18:00) = the SAME manager class the live Asia books MX02 / MX16 / N0122 / N0083 use, with rr = median target / stop of the cell (V2 1.0, V3B16 1.0, V3C18d15 8.0) and the keys above (gb, cutat) in params; NO session IR manager; the entry comes from the injected event file (15-minute open delay rule applied), exit = bracket or the event's time exit exit_ts (UWTime).
* NPA02: ls_mgr (LS, sess NP) plain bracket rr 1.0, entries from HF_NPA02 events filtered to 12:00-16:00 ET; the live NP books (NP-BOND, NP-DOW) use the IR manager (ir_mgr with lvf level file and keys gb [0.5, 0.75] + cutat [15, 0.75]); the NPA02 add used the plain LS bracket, NOT the IR manager (a build must reproduce the plain bracket).
* LNA10: ls_mgr (LS, sess LO) plain bracket rr 1.0 (the London base books carry gb keys; the add has none).
## Reading
* (a) FULL STACK with LNA10 (L2): +4,443k (115.9% of v93) / DD 27.4k (-11.3%) / ww -19.4k / wd -24.7k / L13 DD 19.6k / L26 DD 21.8k / score 162.4; held-out 10/10, 9/10; luck 30/30 (Asia joint 29/30); WF(a) 82% all / 92% L26 / 100% L13; ladder x2 56.3k (x2.06), x3 83.6k (x3.06), x5 139.9k (x5.12), scores 152 / 156 / 154.
* (b) NO LONDON ADD (A4 + NPA02): +4,368k (114.0%) / DD 28.5k (-7.8%) / ww -17.4k (5.4k better) / wd -24.8k / L13 DD 21.9k / score 153.2; held-out 10/10, 7/10; luck 30 (Asia joint 27/30); WF 82% all / 96% L26 / 100% L13; ladder x2.02 / x3.02 / x5.04.
* (c) LNA10 WITHOUT its L2 filter: +4,405k / DD 29.8k / ww -20.4k / 147.9; held-out 9/10, 7/10; WF 70%; LNA10 noL2 ALONE is a loser on v93 (DD 34.4k, held-out 2/10, luck 2/30): without the L2 filter LNA10 is not the same book; it adds nothing to the Asia + NP stack (DD 29.8k vs 28.5k without London): the DD benefit of LNA10 is L2-dependent.
* (d) V3B16 + V3C18d15 only (the two cells that pass the full gate): +4,140k (108.0%) / DD 28.5k (-7.8%) / ww -18.7k / 145.1; held-out 9/10, 8/10; luck 30; WF 70% all / 77% L26; ladder x2.02 / x3.16 / x5.27 (DD grows faster than lots at x3, x5: weaker). (d2) + NPA02: +4,256k / 28.5k / ww -20.0k / 149.2.
* Asia joint A4 alone: +4,252k (111.0%) / DD 28.5k / ww -16.1k (6.7k better than v93) / 149.0, WF 78%: the Asia joint (V2 + V3B16 + V3C18d15) carries most of the worst-week improvement; LNA10 (L2) adds DD -1.2k, NPA02 adds income.
* Nested over the 9 rows: picked 10/10, test DD <= v93 7/10, income >= 97% 10/10, mean test DD -7.1%.
## v84 ROBUSTNESS LINE (exact rows on the v84 TG base, plain brackets, same adds)
v84 base +3,971k / 38.2k / -24.1k / 104.0. On v84 the adds mostly do NOT hold: V3C18d15 x4 passes partly (DD 37.1k, ww -19.7k, score 111.8, held-out 8/10, 8/10, luck 22/30 (below 27)); LNA10 x1 (L2) DD 37.2k, luck 23/30; MX25 x3 luck 26/30 but held-out 4/10 on score; V2_pnf_7_1 x3 (DD 38.5k, luck 10/30), V3B16 x3 (luck 13/30, held-out 5/10), NPA02 x4 (luck 12/30, DD 39.9k, held-out 4/10), RDO10 / BOTH7 (DD 42.6k / 42.8k) all FAIL. None passes luck >= 27 on v84: the fade adds are specific to the v93 mix (the v90 weights, NYC27 out): they work as a complement to that book, not as stand-alone diversifiers, and the stack is partly an interaction effect with this exact Asia / NY mix. Treat the v93 stack numbers as base-dependent.
