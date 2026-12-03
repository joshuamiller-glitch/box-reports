# EX_V93_BASE (EX-FIT, 3 Dec 2026): exact v93 TG base, ladder, re-reads and new-book rows; order 1940Z

v93 (exact, TG = size-neutral fills + target, caps lots-scaled) = TL3_EXS_SN1_AS84_F2_TG + TL3_EXS_SN1_LO_TG + TL3_EXF_R90_NY_f2d16n0_SN_TG (NY-FIB 2, NMC01 4, NMA04 1, NMA06 5, NMD03 16; NYC27 / NME03 / NMC10 off) + TL3_EXS_SN1_NP_TG. (Stock-fill twin = EX-GATE's R50_NY_F2D16 version: +3,773k / 30.9k.) Add rows: new stream MF10 (Asia), MF30 (London / NP) in the session set, plain bracket manager copied from the V3C18 / V3C69 add precedent with rr = median target / stop of the cell (LABEL), caps lots-scaled: Asia stack loss cap 18,000 x (18 + w) / 18, London 21,600 x (14 + w) / 14, NP stack profit 11,200 x (10 + w) / 10, NP add stream cap [84,000, 25,200] x w / 6, add joins the stack-cap and consec-3 halt tag lists, Asia 15-min delay rule. Whole book = sum of independent session sets. Scripts code/ex_fit/r95_sets.py, r97/r98_asia_adds.py, r99_lo_np_adds.py, r100_v93.py, r101_wf.py. In-sample cell definitions.

## 0. Base and ladder, then every row
```
v93 base: +3832k DD 30.9k ww -22.8k wd -28.3k L13 +424k DD 23.1k L26 +830k DD 30.9k score 124.1

LADDER
x1 +3832k DD 30.9k (x1.00) ww -22.8k wd -28.3k score 124.1
x2 +7491k DD 64.0k (x2.07) ww -35.2k wd -54.6k score 117.1
x3 +11283k DD 89.0k (x2.88) ww -73.2k wd -82.9k score 126.8
x5 +18659k DD 149.2k (x4.83) ww -123.6k wd -137.5k score 125.0
| LON LNA10 x1 | not landed |
| LON LNB10 x2 | not landed |
| LON LND03 x5 | not landed |
| LON LNG07 x1 | not landed |
| NP NPC04 x3 | not landed |
| NP NPA02 x4 | not landed |

| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| NMC10 x1 | +3980k | 103.9% | 32.4k | -25.8k | -25.9k | 27.8k / 30.1k | 122.9 | 6/10, 5/10 | 5/30 |
| NMC10 x2 | +4011k | 104.7% | 37.1k | -28.2k | -25.9k | 32.6k / 32.6k | 108.1 | 4/10, 2/10 | 3/30 |
| LNA03 3 (a) | +3821k | 99.7% | 30.9k | -22.0k | -27.0k | 23.1k / 30.9k | 123.8 | 1/10, 9/10 | 18/30 |
| BOND x0.75 (b) | +3822k | 99.7% | 29.7k | -22.8k | -28.3k | 23.1k / 28.3k | 128.5 | 7/10, 9/10 | 27/30 |
| (a)+(b) | +3811k | 99.4% | 29.7k | -22.0k | -27.0k | 23.1k / 27.0k | 128.1 | 7/10, 9/10 | 27/30 |
| (a)+(b)+NMC10 x1 | +3959k | 103.3% | 31.6k | -25.0k | -24.6k | 27.8k / 28.2k | 125.4 | 7/10, 6/10 | 14/30 |
| (a)+NMC10 x1 | +3969k | 103.6% | 31.6k | -25.0k | -24.6k | 27.8k / 30.1k | 125.7 | 7/10, 5/10 | 10/30 |
| (b)+NMC10 x1 | +3969k | 103.6% | 32.4k | -25.8k | -25.9k | 27.8k / 28.2k | 122.6 | 6/10, 6/10 | 7/30 |
| ASIA V3C18d15 x4 | +4010k | 104.6% | 29.4k | -20.7k | -28.3k | 27.5k / 29.4k | 136.5 | 8/10, 8/10 | 29/30 |
| ASIA V3B16 x3 | +3969k | 103.6% | 29.7k | -18.7k | -25.9k | 21.3k / 28.5k | 133.6 | 9/10, 9/10 | 30/30 |
| ASIA V2_pnf_7_1 x3 | +3954k | 103.2% | 28.3k | -20.3k | -28.3k | 23.1k / 28.3k | 139.6 | 10/10, 10/10 | 30/30 |
| ASIA MX25 x3 | +3848k | 100.4% | 29.2k | -22.4k | -28.6k | 25.3k / 29.1k | 131.7 | 9/10, 9/10 | 28/30 |
| ASIA V3C21 x6 | +3994k | 104.2% | 30.6k | -26.5k | -29.5k | 22.8k / 29.5k | 130.5 | 8/10, 5/10 | 23/30 |
| ASIA BOTH7_vol_500 x6 | +3888k | 101.5% | 28.9k | -25.7k | -27.9k | 28.3k / 28.9k | 134.8 | 10/10, 10/10 | 29/30 |
| ASIA RDO10 x5 | +3867k | 100.9% | 28.9k | -19.5k | -27.9k | 28.3k / 28.9k | 133.7 | 10/10, 10/10 | 29/30 |
| ASIA V3B16 x3 | +3969k | 103.6% | 29.7k | -18.7k | -25.9k | 21.3k / 28.5k | 133.6 | 9/10, 9/10 | 30/30 |
| ASIA V2_pnf_7_1 x3 | +3954k | 103.2% | 28.3k | -20.3k | -28.3k | 23.1k / 28.3k | 139.6 | 10/10, 10/10 | 30/30 |
| ASIA MX25 x3 | +3848k | 100.4% | 29.2k | -22.4k | -28.6k | 25.3k / 29.1k | 131.7 | 9/10, 9/10 | 28/30 |
| ASIA V3C21 x6 | +3994k | 104.2% | 30.6k | -26.5k | -29.5k | 22.8k / 29.5k | 130.5 | 8/10, 5/10 | 23/30 |
| ASIA BOTH7_vol_500 x6 | +3888k | 101.5% | 28.9k | -25.7k | -27.9k | 28.3k / 28.9k | 134.8 | 10/10, 10/10 | 29/30 |
| ASIA RDO10 x5 | +3867k | 100.9% | 28.9k | -19.5k | -27.9k | 28.3k / 28.9k | 133.7 | 10/10, 10/10 | 29/30 |
| LON LNA10 x1 | +3908k | 102.0% | 29.4k | -20.9k | -27.1k | 19.3k / 29.4k | 132.8 | 10/10, 10/10 | 28/30 |
| LON LNB10 x2 | +3898k | 101.7% | 31.5k | -24.5k | -29.0k | 22.2k / 31.5k | 123.8 | 6/10, 5/10 | 18/30 |
| LON LND03 x5 | +4129k | 107.7% | 36.9k | -21.1k | -30.2k | 22.3k / 36.9k | 111.8 | 6/10, 3/10 | 18/30 |
| LON LNG07 x1 | +3937k | 102.7% | 32.1k | -22.7k | -25.0k | 27.5k / 27.7k | 122.5 | 5/10, 4/10 | 19/30 |
| NP NPC04 x3 | +3930k | 102.5% | 36.4k | -22.4k | -25.9k | 23.3k / 36.4k | 107.8 | 4/10, 4/10 | 12/30 |
| NP NPA02 x4 | +3948k | 103.0% | 29.2k | -20.8k | -25.4k | 21.4k / 29.2k | 135.2 | 9/10, 8/10 | 29/30 |

```
Held-out = 3 train / 2 test of 5 periods (score above v93 / DD <= v93); luck = exact increment (row minus v93) shifted +-3..31 step 2 (30 copies, zero-fill), beats.

## WF (equal-DD rolling, 67 periods) per row
| row | income | max DD | score | held-out score>base | held-out DD<=base | (a) L13 | (a) L26 | (a) all | (a-strict) all | (b) L13 | (b) L26 | (b) all | periods |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ASIA V3C18d15 x4 | +4010k | 29.4k | 136.5 | 8/10 | 8/10 | 92% | 81% | 63% | 30% | 54% | 58% | 51% | 67 |
| ASIA V3B16 x3 | +3969k | 29.7k | 133.6 | 9/10 | 9/10 | 69% | 62% | 60% | 33% | 46% | 50% | 55% | 67 |
| ASIA V2_pnf_7_1 x3 | +3954k | 28.3k | 139.6 | 10/10 | 10/10 | 92% | 85% | 64% | 34% | 62% | 69% | 55% | 67 |
| ASIA MX25 x3 | +3848k | 29.2k | 131.7 | 9/10 | 9/10 | 77% | 65% | 42% | 22% | 54% | 58% | 46% | 67 |
| ASIA V3C21 x6 | +3994k | 30.6k | 130.5 | 8/10 | 5/10 | 69% | 62% | 49% | 25% | 69% | 62% | 52% | 67 |
| ASIA BOTH7_vol_500 x6 | +3888k | 28.9k | 134.8 | 10/10 | 10/10 | 92% | 77% | 67% | 36% | 77% | 73% | 66% | 67 |
| ASIA RDO10 x5 | +3867k | 28.9k | 133.7 | 10/10 | 10/10 | 92% | 77% | 66% | 37% | 69% | 73% | 66% | 67 |
| LON LNA10 x1 | +3908k | 29.4k | 132.8 | 10/10 | 10/10 | 92% | 81% | 73% | 28% | 62% | 54% | 49% | 67 |
| LON LNB10 x2 | +3898k | 31.5k | 123.8 | 6/10 | 5/10 | 46% | 54% | 52% | 27% | 46% | 54% | 48% | 67 |
| LON LND03 x5 | +4129k | 36.9k | 111.8 | 6/10 | 3/10 | 38% | 50% | 60% | 30% | 46% | 50% | 51% | 67 |
| LON LNG07 x1 | +3937k | 32.1k | 122.5 | 5/10 | 4/10 | 54% | 50% | 63% | 21% | 46% | 46% | 45% | 67 |
| NP NPC04 x3 | +3930k | 36.4k | 107.8 | 4/10 | 4/10 | 46% | 42% | 54% | 27% | 46% | 46% | 45% | 67 |
| NP NPA02 x4 | +3948k | 29.2k | 135.2 | 9/10 | 8/10 | 77% | 81% | 57% | 34% | 77% | 77% | 58% | 67 |
| LNA03 3 | +3821k | 30.9k | 123.8 | 1/10 | 9/10 | 31% | 27% | 43% | 18% | 31% | 27% | 33% | 67 |
| BOND x0.75 | +3822k | 29.7k | 128.5 | 7/10 | 9/10 | 85% | 54% | 37% | 24% | 31% | 27% | 25% | 67 |


Rolling pick across all rows: 54 of 67 wins at equal DD (81%), strict 12%; picks LNG07 x27, V3C18d15 x14, NPC04 x9, V2_pnf_7_1 x9, NPA02 x5.
NESTED over the 17 single adds (pick = lowest training DD at income >= 97%): test DD <= v93 8/10, income >= 97% 10/10, mean test DD -1.4%; picks V2_pnf_7_1 x3 in 7 of 10.

## Reading
* v93 ladder is proportional enough: x2 DD x2.07 (score 117.1), x3 x2.88 (126.8), x5 x4.83 (125.0); NMD03 16 / NY-FIB 2 as in v90.
* NMC10 on v93 FAILS (x1 DD 32.4k, held-out 6/10 and 5/10, luck 5/30, x2 37.1k): without NYC27 it is not a DD cut. LNA03 3 alone: DD flat 30.9k, held-out 1/10 score; BOND x0.75: 29.7k, 7/9, luck 27; (a)+(b): 29.7k, ww -22.0k, luck 27 (WF all 37-43%): small.
* Asia adds, exact: V2_pnf_7_1 x3 +3,954k (103.2%) / DD 28.3k / ww -20.3k / L13 23.1k / 139.6, held-out 10/10 and 10/10, luck 30/30, WF 64% all / 85% L26 / 92% L13; BOTH7_vol_500 x6 28.9k, 10/10 10/10, luck 29, WF 67% (L13 DD 28.3k worse); RDO10 x5 28.9k, ww -19.5k, 10/10, 29/30, WF 66%; V3C18d15 x4 29.4k, ww -20.7k, 8/8, 29/30, WF 63%; V3B16 x3 29.7k, ww -18.7k, 9/9, 30/30, WF 60%; MX25 x3 29.2k, 28/30, WF 42% (fails); V3C21 x6 30.6k, 5/10 DD (fails).
* London: LNA10 x1 +3,908k (102.0%) / DD 29.4k / ww -20.9k / L13 DD 19.3k (best recent) / 132.8, 10/10 10/10, luck 28/30, WF 73% all / 81% L26; LNB10 x2, LND03 x5 (DD 36.9k), LNG07 x1 (32.1k) fail. NP: NPA02 x4 29.2k, 9/8, 29/30, WF 57%, L13 DD 21.4k; NPC04 x3 36.4k fails.
* Validated singles at income >= 97%, DD below v93 (held-out >= 8/10 both, luck >= 27, WF all >= 57%): V2_pnf_7_1 x3 (-2.6k), BOTH7_vol_500 x6, RDO10 x5 (-2.0k), V3C18d15 x4 (-1.5k), LNA10 x1 (-1.5k, with L13 better), V3B16 x3 (-1.2k, ww -18.7k), NPA02 x4 (-1.7k, nested not run per cell). Combinations of them and ladders for the adds are NOT yet run (next).
