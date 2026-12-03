# EX_V97_QA (EX-FIT, 4 Dec 2026; order 2352Z): scope of S, per-print trail, forward value incl. the survivors, losing books

## 1. Scope of package S (answer)
S changed ONLY the Asia stack: sizer_hooks thr 0.4 -> 0.5 (lo 0.5, tags '*') and dl_hooks consec N 3 -> 4 on the seven Asia books (MX02, MX16, N0122, N0083, V2, V3B16, V3C18d15; TL3_EXF_R183_AS_t5_N4_c4_EXG_TG). London stays thr 0.4 / N 3, NY AM thr 0.3 (c_gov skip, no consec), NY PM thr 0.4 with book X 3 close and stack Y 6,000. With ONE threshold and ONE halt N for both Asia and London, S changes (London at 0.5 / N 4, sets TL3_EXF_R200_LO_t5_N4_TG, TL3_EXF_R200_LOJ18_t5_N4_TG):
```
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| NPA02 EXG (6 changes / min) | +4370k | 100.1% | 27.9k | -17.2k | -25.5k | 22.5k / 25.5k | 156.5 | 6/10, 7/10 | 26/30 |
| NPA02 EXG (cap removed) | +4370k | 100.1% | 27.9k | -17.2k | -25.5k | 22.5k / 25.5k | 156.5 | 6/10, 7/10 | 26/30 |
S with London at thr .5 / N 4:
| S (London .4/3, as tested) | +4280k | 98.0% | 27.4k | -17.7k | -25.6k | 21.2k / 22.3k | 156.3 | 7/10, 8/10 | 30/30 |
| S + London thr .5 N 4 | +4225k | 96.7% | 27.4k | -18.4k | -26.1k | 20.3k / 20.3k | 154.4 | 4/10, 7/10 | 30/30 |
| S + surv (London .4/3) | +4339k | 99.3% | 25.6k | -17.4k | -25.6k | 21.2k / 22.3k | 169.4 | 9/10, 10/10 | 30/30 |
| S + surv + London thr .5 N 4 | +4284k | 98.1% | 26.1k | -17.4k | -26.1k | 20.4k / 21.7k | 164.1 | 7/10, 8/10 | 30/30 |

```
S with London also at 0.5 / N 4: +4,225k (96.7% of v96: below 97%) / DD 27.4k (same) / ww -18.4k (worse); S + survivors with London at 0.5 / N 4: DD 26.1k (vs 25.6k with London at 0.4 / 3), income 98.1%, held-out 7/8 (vs 9/10): a single threshold for both stacks loses about 0.5k of the S + survivors DD and its held-out; if the build can only set one value, drop the sizer / halt change (see section 3).
## 2. NPA02 trail per print
The engine runs the manager at most once per second and caps trail changes at 6 per minute. Re-run with the cap removed (TL3_EXF_R200_NP_EXG_perprint_TG): IDENTICAL result to the capped set (same income, DD 27.9k, same held-out and luck): the 6-per-minute cap never binds. A true per-print stop update cannot be run in this engine; the difference vs once per second is bounded by one second of tightening on a trail with 1.0 R (25 pt) distance and a 25-pt stop: unmeasured (engine cannot), expected to be small; label.
## 3. Pseudo-forward INCLUDING the survivors, and the first-half fit
```
A. PSEUDO-FORWARD incl. the survivors (64 combos: Asia key x sizer x N, London LNJ18 on/off, NP key + NPA10 on/off); pick inside training, read after vs v96
| cut | rule | pick | window | DD / v96 | income / v96 |
|---|---|---|---|---|---|
| 2024-10-30 | refit DD-first | ('plain', 0.5, 3)/LO/EXG+A10 | next 6m | 0.99 | 102.3% |
| 2024-10-30 | refit DD-first | ('plain', 0.5, 3)/LO/EXG+A10 | to end | 0.94 | 99.6% |
| 2024-10-30 | refit score | ('plain', 0.4, 4)/LO/EXG+A10 | next 6m | 0.80 | 104.0% |
| 2024-10-30 | refit score | ('plain', 0.4, 4)/LO/EXG+A10 | to end | 0.93 | 101.1% |
| 2024-10-30 | S+surv as given | ('EXG', 0.5, 4)/LNJ18/EXG+A10 | next 6m | 0.81 | 105.2% |
| 2024-10-30 | S+surv as given | ('EXG', 0.5, 4)/LNJ18/EXG+A10 | to end | 0.90 | 100.2% |
| 2025-04-30 | refit DD-first | ('plain', 0.5, 4)/LNJ18/EXG | next 6m | 0.92 | 101.2% |
| 2025-04-30 | refit DD-first | ('plain', 0.5, 4)/LNJ18/EXG | to end | 0.92 | 98.0% |
| 2025-04-30 | refit score | ('EXG', 0.4, 4)/LO/EXG+A10 | next 6m | 0.93 | 100.8% |
| 2025-04-30 | refit score | ('EXG', 0.4, 4)/LO/EXG+A10 | to end | 0.93 | 100.0% |
| 2025-04-30 | S+surv as given | ('EXG', 0.5, 4)/LNJ18/EXG+A10 | next 6m | 0.90 | 101.4% |
| 2025-04-30 | S+surv as given | ('EXG', 0.5, 4)/LNJ18/EXG+A10 | to end | 0.90 | 98.9% |
| 2025-10-30 | refit DD-first | ('plain', 0.5, 4)/LNJ18/plain+A10 | next 6m | 0.84 | 97.5% |
| 2025-10-30 | refit DD-first | ('plain', 0.5, 4)/LNJ18/plain+A10 | to end | 0.93 | 98.7% |
| 2025-10-30 | refit score | ('plain', 0.4, 4)/LNJ18/EXG+A10 | next 6m | 1.01 | 102.9% |
| 2025-10-30 | refit score | ('plain', 0.4, 4)/LNJ18/EXG+A10 | to end | 1.02 | 100.1% |
| 2025-10-30 | S+surv as given | ('EXG', 0.5, 4)/LNJ18/EXG+A10 | next 6m | 0.97 | 97.8% |
| 2025-10-30 | S+surv as given | ('EXG', 0.5, 4)/LNJ18/EXG+A10 | to end | 0.97 | 97.8% |
| 2026-04-30 | refit DD-first | ('plain', 0.5, 4)/LNJ18/plain+A10 | next 6m | 0.97 | 99.5% |
| 2026-04-30 | refit DD-first | ('plain', 0.5, 4)/LNJ18/plain+A10 | to end | 0.97 | 99.2% |
| 2026-04-30 | refit score | ('plain', 0.4, 4)/LNJ18/EXG+A10 | next 6m | 1.07 | 97.6% |
| 2026-04-30 | refit score | ('plain', 0.4, 4)/LNJ18/EXG+A10 | to end | 1.07 | 97.7% |
| 2026-04-30 | S+surv as given | ('EXG', 0.5, 4)/LNJ18/EXG+A10 | next 6m | 0.97 | 97.8% |
| 2026-04-30 | S+surv as given | ('EXG', 0.5, 4)/LNJ18/EXG+A10 | to end | 0.97 | 97.5% |
MEAN refit DD-first   next 6m  DD/v96 0.93 (min 0.84 max 0.99, 4/4 < 1) income 100.1%
MEAN refit DD-first   to end   DD/v96 0.94 (min 0.92 max 0.97, 4/4 < 1) income 98.9%
MEAN refit score      next 6m  DD/v96 0.95 (min 0.80 max 1.07, 2/4 < 1) income 101.3%
MEAN refit score      to end   DD/v96 0.99 (min 0.93 max 1.07, 2/4 < 1) income 99.7%
MEAN S+surv as given  next 6m  DD/v96 0.91 (min 0.81 max 0.97, 4/4 < 1) income 100.5%
MEAN S+surv as given  to end   DD/v96 0.94 (min 0.90 max 0.97, 4/4 < 1) income 98.6%

A2. sizer / halt fitted on the FIRST HALF only (2023-09..2025-04-29), judged on the SECOND HALF (2025-04-30..2026-10-31); survivors + keys fixed (EXG keys, LNJ18, NPA10): 4 Asia (thr, N) options
thr 0.4 N 3 | first half DD 27.1k income +1908k | second half DD 25.5k income +2517k
thr 0.4 N 4 | first half DD 26.0k income +1933k | second half DD 25.3k income +2510k
thr 0.5 N 3 | first half DD 26.8k income +1851k | second half DD 25.6k income +2474k
thr 0.5 N 4 | first half DD 25.3k income +1876k | second half DD 25.6k income +2463k
first-half pick (DD first at income >= 97% of (0.4, 3)): (0.5, 4) -> second half DD 25.6k vs (0.4,3) 25.5k (ratio 1.00), income 97.9%


```
Reading: S + survivors as given: after-window DD / v96 0.81 / 0.90 / 0.97 / 0.97 (mean 0.91, 4 of 4 below 1, income 100.5%); full re-fit of the 64 combos inside training (DD first, income >= 97%) gives mean 0.93 (4 of 4 below 1, income 100.1%), a re-fit on training score 0.95 (2 of 4). The picks inside training favour the survivors in 3 of 4 cuts (LNJ18 plus NPA10) and mostly plain B16 keys; the sizer / halt choice changes from cut to cut. First-half-only fit of the sizer / halt with survivors and keys fixed: picks thr 0.5 / N 4 (first-half DD 25.3k vs 27.1k) but the second half gives DD 25.6k vs 25.5k for (0.4, 3), ratio 1.00 at income 97.9%: the sizer 0.5 / N 4 gain does NOT survive out of sample once the survivors are in; the forward value comes from LNJ18 and NPA10 (v96 + survivors with plain keys forward 0.95; EX_V96_PACKAGES.md), not from the sizer / halt.
## 4. Books whose stops define the 28.5k episode and the worst week (exact trade lists, per book net after fees, number of trades / full stops)
```
v96 deepest episode 2025-05-15..16 (28.5k DD from the 05-14 peak) total -28.5k:
              net  trades  stops
sess bk                         
NP   NP-DOW  -7.1       3      3
AS   MX16    -7.0       4      3
NP   NP-BOND -6.1       4      1
NY   NMC01   -4.8       1      1
     NY-FIB  -2.5       5      4
     NMD03   -2.4       1      1
AS   MX02    -2.3       2      2
NY   NMA04   -1.5       5      4
v97 deepest episode 2025-05-15..16 (28.5k DD from the 05-14 peak) total -27.9k:
              net  trades  stops
sess bk                         
NP   NP-DOW  -7.1       3      3
AS   MX16    -7.0       4      3
NP   NP-BOND -6.1       4      1
NY   NMC01   -4.8       1      1
     NY-FIB  -2.5       5      4
     NMD03   -2.4       1      1
AS   MX02    -2.3       2      2
NY   NMA04   -1.5       5      4

```
Deepest episode (2025-05-15..16, from the 05-14 peak, v96 -28.5k, v97 -27.9k): NP-DOW -7.1k (3 of 3 trades full stops), MX16 -7.0k (3 of 4), NP-BOND -6.1k, NMC01 -4.8k (1 stop), NY-FIB -2.5k, NMD03 -2.4k, MX02 -2.3k, NMA04 -1.5k: the NY PM books and MX16 define it (together -20k), then NMC01. Worst week (2024-11-11..17, v96 -17.4k, v97 -17.0k): NP-DOW -9.3k (6 of 6 trades stopped), NMA04 -5.0k, MX16 -5.0k, LNB07 -4.0k, N0083 -2.9k, NMD03 -2.3k, V3C18d15 -1.8k, NMA06 -1.4k. v97's keys change nothing in these two windows (V3B16 and NPA02 are not among the losers): time-decay tightening research should aim at NP-DOW, MX16, NP-BOND, NMC01, NMA04 and the NY-FIB stop cluster.
