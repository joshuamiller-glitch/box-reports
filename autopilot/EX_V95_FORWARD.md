# EX_V95_FORWARD (EX-FIT, 3 Dec 2026): honest forward value of the chain v84 -> v93 -> v95; leave-one-out of each add; NY-FIB 1 on v95

v95 = v93 + Asia adds V2_pnf_7_1 x3 (G50_75 + C15_50), V3B16 x3 plain, V3C18d15 x4 (G50_67) + NPA02 x4 (exact set rows: TL3_EXF_R116_AS_A4_TG + R99_NP_NPA02_x4 + v93 LO / NY): +4,368k / DD 28.5k / ww -17.4k / 153.2. Family: Asia weights (MX02 2/4, N0122 2/4, MX16 3/6), NY weights (NY-FIB 2/4, NMD03 8/16, NYC27 off/3), Asia add subsets (8: none, V2, B16, C18, V2+B16, V2+C18, B16+C18, all three: exact sets on the F2 Asia weights, their increment over F2 added to the other Asia weights = additive approximation, LABEL; identity at v84 / v93 / v95 reproduces exactly), NPA02 on / off: 1,024 combos. Cuts H3..H0 = 2024-10-30, 2025-04-30, 2025-10-30, 2026-04-30; pick on the training data before the cut only (score rule = best training income per DD; DD-first = lowest training DD at training income >= 97% of v84's); window DD / income computed after the cut. Code code/ex_fit/r135_sets.py, r136_fwd95.py.
```
identity (additive increment for the exact F2 case): v84 +3971k/38.2k  v93 +3832k/30.9k  v95 +4368k/28.5k (exact v95 4,368k / 28.5k)

(1) LEAVE-ONE-OUT of each add on v95 (exact rows)
| row | income | % v95 | DD | ww | wd | score |
|---|---|---|---|---|---|---|
| v95 (all) | +4368k | 100.0% | 28.5k | -17.4k | -24.8k | 153.2 |
| without V2 | +4256k | 97.4% | 28.5k | -20.0k | -24.8k | 149.2 |
| without V3B16 | +4231k | 96.9% | 28.1k | -19.4k | -25.4k | 150.5 |
| without V3C18d15 | +4197k | 96.1% | 28.9k | -21.3k | -25.0k | 145.5 |
| without NPA02 | +4252k | 97.4% | 28.5k | -16.1k | -25.9k | 149.0 |

(2) PSEUDO-FORWARD: 1,024-combo family = Asia weights (8) x NY weights incl NYC27 (8) x Asia add subsets (8) x NPA02 on/off; Asia add increments from the exact F2 sets added to the other Asia weights (additive, LABEL)
| cut | rule | picked (Asia w; adds; NY w; NPA02) | window | DD | DD v84 | DD v93 | DD / v84 | DD / v93 | income / v84 |
|---|---|---|---|---|---|---|---|---|---|
| 2024-10-30 | re-pick score | 2/2/6 B16+C18 2/16/3 1 | next 6m | 25.4k | 38.2k | 26.2k | 0.66 | 0.97 | 77.3% |
| 2024-10-30 | re-pick score | 2/2/6 B16+C18 2/16/3 1 | to end | 30.5k | 38.2k | 30.9k | 0.80 | 0.99 | 111.6% |
| 2024-10-30 | re-pick DD-first | 2/2/6 C18 2/8/3 0 | next 6m | 25.7k | 38.2k | 26.2k | 0.67 | 0.98 | 67.8% |
| 2024-10-30 | re-pick DD-first | 2/2/6 C18 2/8/3 0 | to end | 28.8k | 38.2k | 30.9k | 0.75 | 0.93 | 97.3% |
| 2024-10-30 | v93 as given | 2/2/6 - 2/16/0 0 | next 6m | 26.2k | 38.2k | 26.2k | 0.69 | 1.00 | 86.4% |
| 2024-10-30 | v93 as given | 2/2/6 - 2/16/0 0 | to end | 30.9k | 38.2k | 30.9k | 0.81 | 1.00 | 93.4% |
| 2024-10-30 | v95 as given | 2/2/6 V2+B16+C18 2/16/0 1 | next 6m | 27.1k | 38.2k | 26.2k | 0.71 | 1.03 | 95.4% |
| 2024-10-30 | v95 as given | 2/2/6 V2+B16+C18 2/16/0 1 | to end | 28.5k | 38.2k | 30.9k | 0.75 | 0.92 | 108.1% |
| 2025-04-30 | re-pick score | 2/2/6 B16+C18 2/16/0 0 | next 6m | 28.5k | 31.9k | 26.5k | 0.89 | 1.08 | 105.0% |
| 2025-04-30 | re-pick score | 2/2/6 B16+C18 2/16/0 0 | to end | 28.5k | 35.5k | 30.9k | 0.80 | 0.92 | 105.0% |
| 2025-04-30 | re-pick DD-first | 2/2/3 C18 2/16/0 0 | next 6m | 25.1k | 31.9k | 26.5k | 0.79 | 0.95 | 96.3% |
| 2025-04-30 | re-pick DD-first | 2/2/3 C18 2/16/0 0 | to end | 28.1k | 35.5k | 30.9k | 0.79 | 0.91 | 96.9% |
| 2025-04-30 | v93 as given | 2/2/6 - 2/16/0 0 | next 6m | 26.5k | 31.9k | 26.5k | 0.83 | 1.00 | 97.2% |
| 2025-04-30 | v93 as given | 2/2/6 - 2/16/0 0 | to end | 30.9k | 35.5k | 30.9k | 0.87 | 1.00 | 96.0% |
| 2025-04-30 | v95 as given | 2/2/6 V2+B16+C18 2/16/0 1 | next 6m | 28.5k | 31.9k | 26.5k | 0.89 | 1.07 | 111.2% |
| 2025-04-30 | v95 as given | 2/2/6 V2+B16+C18 2/16/0 1 | to end | 28.5k | 35.5k | 30.9k | 0.80 | 0.92 | 112.7% |
| 2025-10-30 | re-pick score | 2/4/6 V2+B16+C18 2/16/0 1 | next 6m | 26.4k | 35.5k | 29.7k | 0.75 | 0.89 | 125.1% |
| 2025-10-30 | re-pick score | 2/4/6 V2+B16+C18 2/16/0 1 | to end | 26.4k | 35.5k | 30.9k | 0.75 | 0.86 | 117.2% |
| 2025-10-30 | re-pick DD-first | 2/2/3 V2+C18 2/16/0 0 | next 6m | 25.2k | 35.5k | 29.7k | 0.71 | 0.85 | 103.3% |
| 2025-10-30 | re-pick DD-first | 2/2/3 V2+C18 2/16/0 0 | to end | 26.0k | 35.5k | 30.9k | 0.73 | 0.84 | 101.0% |
| 2025-10-30 | v93 as given | 2/2/6 - 2/16/0 0 | next 6m | 29.7k | 35.5k | 29.7k | 0.84 | 1.00 | 95.0% |
| 2025-10-30 | v93 as given | 2/2/6 - 2/16/0 0 | to end | 30.9k | 35.5k | 30.9k | 0.87 | 1.00 | 95.5% |
| 2025-10-30 | v95 as given | 2/2/6 V2+B16+C18 2/16/0 1 | next 6m | 24.0k | 35.5k | 29.7k | 0.68 | 0.81 | 120.9% |
| 2025-10-30 | v95 as given | 2/2/6 V2+B16+C18 2/16/0 1 | to end | 24.0k | 35.5k | 30.9k | 0.68 | 0.78 | 113.3% |
| 2026-04-30 | re-pick score | 2/4/3 V2+B16+C18 2/16/3 1 | next 6m | 20.8k | 29.7k | 30.9k | 0.70 | 0.67 | 121.6% |
| 2026-04-30 | re-pick score | 2/4/3 V2+B16+C18 2/16/3 1 | to end | 20.8k | 29.7k | 30.9k | 0.70 | 0.67 | 121.9% |
| 2026-04-30 | re-pick DD-first | 2/2/3 V2+C18 2/16/0 0 | next 6m | 26.0k | 29.7k | 30.9k | 0.88 | 0.84 | 99.2% |
| 2026-04-30 | re-pick DD-first | 2/2/3 V2+C18 2/16/0 0 | to end | 26.0k | 29.7k | 30.9k | 0.88 | 0.84 | 98.8% |
| 2026-04-30 | v93 as given | 2/2/6 - 2/16/0 0 | next 6m | 30.9k | 29.7k | 30.9k | 1.04 | 1.00 | 95.8% |
| 2026-04-30 | v93 as given | 2/2/6 - 2/16/0 0 | to end | 30.9k | 29.7k | 30.9k | 1.04 | 1.00 | 96.1% |
| 2026-04-30 | v95 as given | 2/2/6 V2+B16+C18 2/16/0 1 | next 6m | 23.0k | 29.7k | 30.9k | 0.77 | 0.74 | 107.6% |
| 2026-04-30 | v95 as given | 2/2/6 V2+B16+C18 2/16/0 1 | to end | 23.0k | 29.7k | 30.9k | 0.77 | 0.74 | 107.5% |
MEAN re-pick score     next 6m  DD/v84 0.75 (min 0.66 max 0.89, 4/4 < 1) | DD/v93 0.90 | income/v84 107.2%
MEAN re-pick score     to end   DD/v84 0.76 (min 0.70 max 0.80, 4/4 < 1) | DD/v93 0.86 | income/v84 113.9%
MEAN re-pick DD-first  next 6m  DD/v84 0.76 (min 0.67 max 0.88, 4/4 < 1) | DD/v93 0.90 | income/v84 91.7%
MEAN re-pick DD-first  to end   DD/v84 0.79 (min 0.73 max 0.88, 4/4 < 1) | DD/v93 0.88 | income/v84 98.5%
MEAN v93 as given      next 6m  DD/v84 0.85 (min 0.69 max 1.04, 3/4 < 1) | DD/v93 1.00 | income/v84 93.6%
MEAN v93 as given      to end   DD/v84 0.90 (min 0.81 max 1.04, 3/4 < 1) | DD/v93 1.00 | income/v84 95.2%
MEAN v95 as given      next 6m  DD/v84 0.76 (min 0.68 max 0.89, 4/4 < 1) | DD/v93 0.91 | income/v84 108.8%
MEAN v95 as given      to end   DD/v84 0.75 (min 0.68 max 0.80, 4/4 < 1) | DD/v93 0.84 | income/v84 110.4%

(3) NY-FIB 2 -> 1 on v95 (exact)
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| v95 NY-FIB 1 | +4255k | 97.4% | 27.9k | -18.3k | -24.9k | 21.9k / 23.0k | 152.7 | vs v95: 4/10, 7/10 | luck vs v95 30/30 |
| v95 NY-FIB 2 | +4368k | 100.0% | 28.5k | -17.4k | -24.8k | 21.9k / 23.0k | 153.2 | vs v95: 0/10, 10/10 | luck vs v95 0/30 |
| v95 NY-FIB 3 | +4618k | 105.7% | 30.3k | -20.6k | -27.2k | 23.4k / 25.4k | 152.3 | vs v95: 4/10, 0/10 | luck vs v95 20/30 |
NESTED over NY-FIB lots {1,3} vs 2 (v95): picked 0/10, test DD<=v95 0, income>=97% 0, mean test DD +0.0%; picks [None, None, None, None, None, None, None, None, None, None]
LADDER v95 with NY-FIB 1 (all sessions x k)
x1 +4255k DD 27.9k (x1.00) ww -18.3k wd -24.9k score 152.7
x2 +8093k DD 55.1k (x1.98) ww -31.6k wd -49.9k score 146.8
x3 +12382k DD 83.0k (x2.98) ww -49.9k wd -74.8k score 149.2
x5 +20454k DD 138.1k (x4.96) ww -81.5k wd -124.7k score 148.1

```
## Verdict (one line)
Out of sample expect v95 about -20% to -25% max DD against v84 (re-picked every time from past data: DD ratio vs v84 0.75-0.79 over the next 6 months, 4 of 4 cuts below 1, income 92%-107% of v84 depending on the rule; v95 as given 0.76 over the next 6 months and 0.75 to the end, income about +9% to +10%): v93 alone would give about -10% to -15% (0.85 / 0.90 as given, 3 of 4 cuts) and the adds contribute the rest, mostly via income (+10-14%) and worst week; the weakest cut (2024-10) still gives 0.71-0.80 and the newest (2026-04) the best for v95 (0.77) where v93 alone gave nothing (1.04). Selection caveat (EX_V93_NONL2.md): the adds were picked on the same 37 months and fail the v84 robustness luck test; the pseudo-forward re-pick above re-chooses the adds inside training and still lands 0.75-0.79, which is the honest number, i.e. roughly half to two-thirds of the in-sample 28.5k vs 38.2k (-25%) may be expected.
## Leave-one-out on v95 (read from the table)
No single add carries the DD: removing V2 / V3B16 / V3C18d15 / NPA02 moves max DD by 0.0 / -0.4 / +0.4 / 0.0 k (28.5k / 28.1k / 28.9k / 28.5k) and income by -2.6% / -3.1% / -3.9% / -2.6%; the adds mostly buy income and worst week (ww -17.4k vs -20.0k without V2, -19.4k without V3B16, -21.3k without V3C18d15, -16.1k better without NPA02).
## NY-FIB 2 -> 1 on v95
NY-FIB 1 on v95: +4,255k (97.4%) / DD 27.9k (-0.6k, vs 1.9k on v93) / ww -18.3k / 152.7; luck 30/30 but held-out vs v95 4/10 on score and 7/10 on DD; nested over NY-FIB lots {1, 3} vs 2 picks nothing in 10 of 10 splits (the training rule finds no row with lower DD at >= 97% income); ladder x2 55.1k (x1.98), x3 83.0k (x2.98), x5 138.1k (x4.96), scores 147-149 (v95 ladder 147-149). Does NOT hold as a validated cut on v95: -0.6k at -2.6% income, held-out 4/10 and 7/10.
