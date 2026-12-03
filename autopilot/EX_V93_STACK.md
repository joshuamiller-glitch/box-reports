# EX_V93_STACK (EX-FIT, 3 Dec 2026): V2_pnf_7_1 x3 (+ V3B16 x3) + LNA10 x1 + NPA02 x4 on v93 TG; exact whole-book rows

Base v93 (see EX_V93_BASE.md): +3,832k / DD 30.9k / ww -22.8k / 124.1. Sets: Asia V2_pnf_7_1 x3 = TL3_EXF_R98_AS_V2_pnf_7_1_x3_TG; joint Asia V2 x3 + V3B16 x3 = TL3_EXF_R105_AS_V2pnf_V3B16_x3x3_TG (stack loss cap 18,000 x 24 / 18); London LNA10 x1 = TL3_EXF_R99_LO_LNA10_x1_TG; NP NPA02 x4 = TL3_EXF_R99_NP_NPA02_x4_TG; NY AM v93. Whole book = sum of the independent exact session sets (cross-session stack = one row). Add streams: plain bracket + the event's own time exit = the cells' registry manager (fidelity vs the HF 1-lot trades in MORNING.md: V3B16 96% same exits, corr 0.96; V2_pnf_7_1 corr 0.83 with 192 of 279 trades kept by the Asia stack cap / consec-3 halt). In-sample cell definitions. Code code/ex_fit/r105_sets.py, r107_stack.py, r106_wf.py.
```
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| NPA02 | +3948k | 103.0% | 29.2k | -20.8k | -25.4k | 21.4k / 29.2k | 135.2 | 9/10, 8/10 | 29/30 |
| LNA10 | +3908k | 102.0% | 29.4k | -20.9k | -27.1k | 19.3k / 29.4k | 132.8 | 10/10, 10/10 | 28/30 |
| LNA10 + NPA02 | +4023k | 105.0% | 27.7k | -19.4k | -24.2k | 17.7k / 27.7k | 145.0 | 9/10, 9/10 | 30/30 |
| V2 | +3954k | 103.2% | 28.3k | -20.3k | -28.3k | 23.1k / 28.3k | 139.6 | 10/10, 10/10 | 30/30 |
| V2 + NPA02 | +4069k | 106.2% | 28.1k | -20.8k | -25.4k | 21.4k / 25.4k | 144.8 | 9/10, 9/10 | 30/30 |
| V2 + LNA10 | +4029k | 105.1% | 28.4k | -18.3k | -27.1k | 19.3k / 27.1k | 141.7 | 10/10, 10/10 | 29/30 |
| V2 + LNA10 + NPA02 | +4145k | 108.2% | 27.6k | -18.3k | -24.2k | 19.0k / 24.2k | 150.3 | 10/10, 9/10 | 30/30 |
| V2+V3B16 | +4091k | 106.7% | 27.8k | -17.5k | -25.9k | 21.4k / 25.9k | 147.1 | 9/10, 8/10 | 30/30 |
| V2+V3B16 + NPA02 | +4207k | 109.8% | 28.9k | -21.3k | -25.0k | 21.4k / 23.3k | 145.8 | 10/10, 9/10 | 29/30 |
| V2+V3B16 + LNA10 | +4166k | 108.7% | 29.3k | -17.3k | -24.7k | 19.0k / 24.7k | 142.3 | 10/10, 9/10 | 30/30 |
| V2+V3B16 + LNA10 + NPA02 | +4282k | 111.7% | 27.1k | -19.2k | -24.6k | 19.0k / 22.0k | 157.8 | 10/10, 9/10 | 30/30 |

NESTED over the 11 subsets (lowest training DD at income >= 97%)
picked 10/10; test DD<=v93 9, income>=97% 10, score>v93 10, mean test DD -5.7%; picks ['V2 + LNA10 + NPA02', 'V2+V3B16 + LNA10 + NPA02', 'V2 + LNA10 + NPA02', 'V2+V3B16 + LNA10', 'V2 + LNA10 + NPA02', 'V2+V3B16 + NPA02', 'V2+V3B16 + LNA10 + NPA02', 'V2 + LNA10 + NPA02', 'V2+V3B16 + NPA02', 'LNA10']

LADDER of the stack V2 x3 + LNA10 x1 + NPA02 x4 (all sessions x k, caps scaled)
x1 +4145k DD 27.6k (x1.00) ww -18.3k wd -24.2k score 150.3
x2 +7994k DD 55.4k (x2.01) ww -40.4k wd -47.4k score 144.4
x3 +12143k DD 82.1k (x2.98) ww -58.8k wd -71.6k score 147.9
x5 +20086k DD 136.7k (x4.95) ww -99.2k wd -119.0k score 147.0

```
## Equal-DD walk-forward (67 periods) per row
| row | income | max DD | score | held-out score>base | held-out DD<=base | (a) L13 | (a) L26 | (a) all | (a-strict) all | (b) L13 | (b) L26 | (b) all | periods |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NPA02 | +3948k | 29.2k | 135.2 | 9/10 | 8/10 | 77% | 81% | 57% | 34% | 77% | 77% | 58% | 67 |
| LNA10 | +3908k | 29.4k | 132.8 | 10/10 | 10/10 | 92% | 81% | 73% | 28% | 62% | 54% | 49% | 67 |
| LNA10 + NPA02 | +4023k | 27.7k | 145.0 | 9/10 | 9/10 | 92% | 88% | 72% | 33% | 69% | 65% | 58% | 67 |
| V2 | +3954k | 28.3k | 139.6 | 10/10 | 10/10 | 92% | 85% | 64% | 34% | 62% | 69% | 55% | 67 |
| V2 + NPA02 | +4069k | 28.1k | 144.8 | 9/10 | 9/10 | 85% | 81% | 63% | 25% | 62% | 73% | 52% | 67 |
| V2 + LNA10 | +4029k | 28.4k | 141.7 | 10/10 | 10/10 | 92% | 81% | 72% | 30% | 69% | 62% | 52% | 67 |
| V2 + LNA10 + NPA02 | +4145k | 27.6k | 150.3 | 10/10 | 9/10 | 100% | 88% | 72% | 31% | 77% | 73% | 58% | 67 |
| V2+V3B16 | +4091k | 27.8k | 147.1 | 9/10 | 8/10 | 92% | 85% | 73% | 42% | 54% | 65% | 60% | 67 |
| V2+V3B16 + NPA02 | +4207k | 28.9k | 145.8 | 10/10 | 9/10 | 85% | 85% | 67% | 45% | 54% | 65% | 61% | 67 |
| V2+V3B16 + LNA10 | +4166k | 29.3k | 142.3 | 10/10 | 9/10 | 85% | 85% | 73% | 33% | 54% | 62% | 57% | 67 |
| V2+V3B16 + LNA10 + NPA02 | +4282k | 27.1k | 157.8 | 10/10 | 9/10 | 100% | 92% | 73% | 33% | 62% | 73% | 63% | 67 |


## Reading
* The exact cross-session stack V2 x3 + LNA10 x1 + NPA02 x4: +4,145k (108.2% of v93) / DD 27.6k (-10.7%) / ww -18.3k (4.5k BETTER) / wd -24.2k / L13 DD 19.0k (v93 23.1k) / L26 DD 24.2k / score 150.3; held-out 10/10 score and 9/10 DD; exact luck 30/30; WF(a) 72% all / 88% L26 / 100% L13; nested over the 11 subsets: picked 10/10, test DD <= v93 9/10, income >= 97% 10/10, score > v93 10/10, mean test DD -5.7%; ladder x2 55.4k (x2.01) / x3 82.1k (x2.98) / x5 136.7k (x4.95), scores 144.4 / 147.9 / 147.0 (v93 ladder 117-127). EX-GATE's additive estimate (+4,144k / 27.6k) is reproduced exactly.
* With the joint Asia V2 + V3B16: +4,282k (111.7%) / DD 27.1k / ww -19.2k / score 157.8, held-out 10/10 and 9/10, luck 30/30, WF 73% all / 92% L26 / 100% L13. V2 + V3B16 alone: 27.8k, ww -17.5k, WF 73%.
* Verdict: validated as a stack on the exact engine at the cell level (held-out, luck, WF(a) all >= 57%, nested 9/10 at DD, ladder holds at x2..x5): DD 27.6k / 27.1k vs v93 30.9k at income +8% / +12%. Still in-sample cell definitions picked from a 988-set screen (selection effect not removed; the nested and held-out are the guards); the V2_pnf_7_1 trigger's full gate (neighbours, drift, bracket) remains open for EX-GATE.
