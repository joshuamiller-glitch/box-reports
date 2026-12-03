# EX_V96_PACKAGES (EX-FIT, 4 Dec 2026): forward value of the key packages K and S, and the survivors stack; which package for tonight

v96 = +4,368k / DD 28.5k / ww -17.4k (EX_V96_BASE.md). Package K = V3B16 key (G keep 70% arm 90% + cut 15 / 0.5R) + NPA02 key (target x1.5 + trail armed 50% + cut 15 / 0.75R) [sets R182]; package S = K + sizer threshold 0.5 + halt N = 4 [R183]; survivors = LNJ18 (LJ090) x1 (London, R170) + NPA10 x2 (NY PM, R170; on top of NPA02 EXG in R190_NP_EXG_NPA10). All exact TG, caps lots-scaled. Pseudo-forward = at the four cuts re-pick inside training among 16 combos (B16 key plain / EXG x sizer 0.4 / 0.5 x halt N 3 / 4 x NPA02 key plain / EXG; DD first at income >= 97% of v96's training income, or best training score) and read the after-window DD / income vs v96; 'as given' = K and S applied unchanged. Code code/ex_fit/r190_sets.py, r191_pk.py.
```
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| v96 | +4368k | 100.0% | 28.5k | -17.4k | -24.8k | 21.9k / 23.0k | 153.2 | 0/10, 10/10 | 0/30 |
| K = B16 key + NPA02 key | +4365k | 99.9% | 27.9k | -17.2k | -25.5k | 21.9k / 25.5k | 156.3 | 5/10, 6/10 | 26/30 |
| S = K + thr 0.5 + N 4 | +4280k | 98.0% | 27.4k | -17.7k | -25.6k | 21.2k / 22.3k | 156.3 | 7/10, 8/10 | 30/30 |
| K + LNJ18 x1 + NPA10 x2 | +4425k | 101.3% | 27.1k | -17.0k | -25.5k | 22.8k / 25.5k | 163.3 | 7/10, 6/10 | 30/30 |
| S + LNJ18 x1 + NPA10 x2 | +4339k | 99.3% | 25.6k | -17.4k | -25.6k | 21.2k / 22.3k | 169.4 | 9/10, 10/10 | 30/30 |
| v96 + LNJ18 x1 + NPA10 x2 (plain keys) | +4422k | 101.2% | 27.1k | -17.4k | -24.8k | 22.8k / 23.0k | 163.2 | 10/10, 9/10 | 30/30 |
WF(a) vs v96 K 48% / 23% / 0%
WF(a) vs v96 S 57% / 27% / 8%
WF(a) vs v96 K+surv 60% / 42% / 15%
WF(a) vs v96 S+surv 72% / 62% / 46%

PSEUDO-FORWARD (refit inside training: 16 combos = B16 key plain/EXG x sizer .4/.5 x halt N 3/4 x NPA02 key plain/EXG); after-window vs v96
| cut | rule | pick | window | DD / v96 | income / v96 |
|---|---|---|---|---|---|
| 2024-10-30 | refit DD-first | plain/0.4/3 EXG | next 6m | 1.00 | 99.9% |
| 2024-10-30 | refit DD-first | plain/0.4/3 EXG | to end | 0.98 | 99.6% |
| 2024-10-30 | refit score | plain/0.4/4 EXG | next 6m | 0.94 | 102.7% |
| 2024-10-30 | refit score | plain/0.4/4 EXG | to end | 0.98 | 100.0% |
| 2024-10-30 | K as given | EXG/0.4/3 EXG | next 6m | 1.00 | 100.2% |
| 2024-10-30 | K as given | EXG/0.4/3 EXG | to end | 0.98 | 99.5% |
| 2024-10-30 | S as given | EXG/0.5/4 EXG | next 6m | 0.88 | 104.0% |
| 2024-10-30 | S as given | EXG/0.5/4 EXG | to end | 0.96 | 98.7% |
| 2025-04-30 | refit DD-first | plain/0.5/4 plain | next 6m | 0.98 | 99.1% |
| 2025-04-30 | refit DD-first | plain/0.5/4 plain | to end | 0.98 | 97.8% |
| 2025-04-30 | refit score | EXG/0.4/4 EXG | next 6m | 0.98 | 99.6% |
| 2025-04-30 | refit score | EXG/0.4/4 EXG | to end | 0.98 | 99.0% |
| 2025-04-30 | K as given | EXG/0.4/3 EXG | next 6m | 0.98 | 99.6% |
| 2025-04-30 | K as given | EXG/0.4/3 EXG | to end | 0.98 | 99.3% |
| 2025-04-30 | S as given | EXG/0.5/4 EXG | next 6m | 0.96 | 98.8% |
| 2025-04-30 | S as given | EXG/0.5/4 EXG | to end | 0.96 | 97.1% |
| 2025-10-30 | refit DD-first | plain/0.5/3 EXG | next 6m | 1.04 | 95.4% |
| 2025-10-30 | refit DD-first | plain/0.5/3 EXG | to end | 1.04 | 97.0% |
| 2025-10-30 | refit score | plain/0.4/4 EXG | next 6m | 1.11 | 101.3% |
| 2025-10-30 | refit score | plain/0.4/4 EXG | to end | 1.11 | 98.7% |
| 2025-10-30 | K as given | EXG/0.4/3 EXG | next 6m | 1.15 | 100.1% |
| 2025-10-30 | K as given | EXG/0.4/3 EXG | to end | 1.15 | 99.1% |
| 2025-10-30 | S as given | EXG/0.5/4 EXG | next 6m | 1.07 | 96.2% |
| 2025-10-30 | S as given | EXG/0.5/4 EXG | to end | 1.07 | 96.4% |
| 2026-04-30 | refit DD-first | plain/0.5/3 EXG | next 6m | 1.01 | 98.2% |
| 2026-04-30 | refit DD-first | plain/0.5/3 EXG | to end | 1.01 | 98.0% |
| 2026-04-30 | refit score | plain/0.4/4 EXG | next 6m | 1.08 | 96.4% |
| 2026-04-30 | refit score | plain/0.4/4 EXG | to end | 1.08 | 96.4% |
| 2026-04-30 | K as given | EXG/0.4/3 EXG | next 6m | 1.11 | 98.3% |
| 2026-04-30 | K as given | EXG/0.4/3 EXG | to end | 1.11 | 98.3% |
| 2026-04-30 | S as given | EXG/0.5/4 EXG | next 6m | 0.97 | 96.5% |
| 2026-04-30 | S as given | EXG/0.5/4 EXG | to end | 0.97 | 96.3% |
MEAN refit DD-first  next 6m  DD/v96 1.01 (min 0.98 max 1.04, 1/4 < 1) income 98.2%
MEAN refit DD-first  to end   DD/v96 1.00 (min 0.98 max 1.04, 2/4 < 1) income 98.1%
MEAN refit score     next 6m  DD/v96 1.02 (min 0.94 max 1.11, 2/4 < 1) income 100.0%
MEAN refit score     to end   DD/v96 1.03 (min 0.98 max 1.11, 2/4 < 1) income 98.5%
MEAN K as given      next 6m  DD/v96 1.06 (min 0.98 max 1.15, 1/4 < 1) income 99.6%
MEAN K as given      to end   DD/v96 1.06 (min 0.98 max 1.15, 2/4 < 1) income 99.0%
MEAN S as given      next 6m  DD/v96 0.97 (min 0.88 max 1.07, 3/4 < 1) income 98.9%
MEAN S as given      to end   DD/v96 0.99 (min 0.96 max 1.07, 3/4 < 1) income 97.1%

LADDERS
S x1 +4280k DD 27.4k (x1.00) ww -17.7k wd -25.6k score 156.3
S x2 +8272k DD 55.3k (x2.02) ww -35.5k wd -48.4k score 149.5
S x3 +12594k DD 82.7k (x3.02) ww -53.1k wd -74.0k score 152.3
S x5 +20858k DD 138.0k (x5.04) ww -88.6k wd -122.3k score 151.1
K x1 +4365k DD 27.9k (x1.00) ww -17.2k wd -25.5k score 156.3
K x2 +8457k DD 56.4k (x2.02) ww -33.4k wd -50.2k score 150.0
K x3 +12866k DD 84.3k (x3.02) ww -49.4k wd -75.7k score 152.6
K x5 +21315k DD 140.7k (x5.04) ww -82.3k wd -125.9k score 151.5
K + LNJ18 + NPA10 x1 +4425k DD 27.1k (x1.00) ww -17.0k wd -25.5k score 163.3
K + LNJ18 + NPA10 x2 +8584k DD 54.7k (x2.02) ww -31.7k wd -50.2k score 157.0
K + LNJ18 + NPA10 x3 +12985k DD 80.6k (x2.98) ww -48.6k wd -75.7k score 161.1
K + LNJ18 + NPA10 x5 +21573k DD 135.2k (x4.99) ww -80.1k wd -125.9k score 159.6

S + LNJ18 + NPA10 x1 +4339k DD 25.6k (x1.00) ww -17.4k wd -25.6k score 169.4
S + LNJ18 + NPA10 x2 +8398k DD 53.4k (x2.09) ww -33.1k wd -48.4k score 157.1
S + LNJ18 + NPA10 x3 +12714k DD 78.8k (x3.07) ww -50.1k wd -74.0k score 161.4
S + LNJ18 + NPA10 x5 +21116k DD 132.1k (x5.16) ww -83.2k wd -122.3k score 159.8
FORWARD as given v96 + surv (plain keys) DD/v96 next 6m 1.00 / 0.91 / 0.90 / 1.00 mean 0.95; income 101.5%
FORWARD as given K + surv DD/v96 next 6m 1.00 / 0.89 / 1.05 / 1.11 mean 1.01; income 101.2%
FORWARD as given S + surv DD/v96 next 6m 0.81 / 0.90 / 0.97 / 0.97 mean 0.91; income 100.5%

```
## One line
Out of sample K does NOT cut DD vs v96: the 28.5k -> 27.9k in-sample cut disappears (after-window DD / v96 = 1.00 / 0.98 / 1.15 / 1.11 over the next 6 months at the four cuts, mean 1.06; income 99.6%) and re-fitting the 16 combos inside training gives mean 1.00-1.03; S (K + sizer 0.5 + N 4) cuts about 3% (0.88 / 0.96 / 1.07 / 0.97, mean 0.97, 3 of 4 below 1, income 98.9% over the next 6 months, 97.1% to the end): expect K about 0% to +6% DD vs v96 (no cut), S about -1% to -3% at -1% to -3% income.
## Survivors (LNJ18 x1 + NPA10 x2), no-L2
* v96 + survivors (plain keys): +4,422k (101.2%) / DD 27.1k (-4.9%) / ww -17.4k / wd -24.8k / 163.2; held-out 10/10, 9/10; luck 30; forward as given 1.00 / 0.91 / 0.90 / 1.00 (mean 0.95, income 101.5%): the only package with a positive forward value that costs no income.
* K + survivors: +4,425k / DD 27.1k / ww -17.0k / 163.3; held-out 7/10, 6/10; luck 30; WF 60% / 42% / 15%; forward 1.00 / 0.89 / 1.05 / 1.11 (mean 1.01): the K keys erase the survivors' forward benefit; ladder DD x2.02 / x2.98 / x4.99, scores 157-161.
* S + survivors: +4,339k (99.3%) / DD 25.6k (-10.2%) / ww -17.4k / wd -25.6k / 169.4; held-out 9/10, 10/10; luck 30; WF 72% / 62% / 46%; forward 0.81 / 0.90 / 0.97 / 0.97 (mean 0.91, income 100.5%); ladder DD x2.09 / x3.07 / x5.16, scores 157-161.
## Recommendation for the tonight build
Build S + survivors (v96 + LNJ18 x1 + NPA10 x2 + sizer 0.5 + halt N 4 + the K keys on V3B16 and NPA02 so every new book carries a profit-side and a loss-side rule): best in-sample (DD 25.6k, 169.4, held-out 9/10 and 10/10, WF 72% / 62% / 46%) and best forward (mean 0.91 vs v96, -9%). K alone is NOT worth shipping for DD (forward 1.06): ship the keys only because every book needs one (cost: none). If the sizer / halt change is unwanted, the no-risk package is v96 + survivors with plain keys (DD 27.1k, held-out 10/10, 9/10, forward 0.95, income 101.5%). Caveats: S's sizer 0.5 / N 4 and the K keys were fitted on the same 37 months; the pseudo-forward re-pick of the full package family (including the survivors) is not run; the K / S ladders show proportional DD growth (x2.02-2.09 at x2).
