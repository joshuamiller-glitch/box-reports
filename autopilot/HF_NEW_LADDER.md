# HF_NEW_LADDER - the catalogue TRIGGER forms as base cells (depth 1), WITH and INVERSE, regular brackets (EX-LADDER)

Written by EX-LADDER (order Josh 22:24Z, directive autopilot/DIRECTIVE_20261130_2228Z.md). Research only. Refreshed 07:30Z 01 Dec (auto-refresh every 30 min while EX-CAT keeps landing rows; tables below are regenerated into autopilot/HF_NEW_LADDER_TABLES.txt). Every number is TAPE estimator (measured fills, fee 0.242 pt/trade, 1 lot, trade-for-trade the hf_core walks) and IN-SAMPLE unless it says ENGINE; exact-engine runs for 16 finalists are queued (section 6).

## ANSWER FIRST
1. Yes, the catalogue triggers are now tested as BASE cells (one bar row + one trigger, no filter), not as a second layer: every kept EX-CAT column of trigger form (cross, turn, divergence, trig, rise/fall, breakout brk_q10/20/30, re-entry rev_q10/20/30 = rising edge of the state bit; zone forms req_q / strong_q / hi_q / lo_q = zone ENTRY and zone EXIT events; own row, slower rows slow1/slow2, faster row, other instruments ES/RTY/CL/GC/ZN, registry-module events), bit0 LONG / bit1 SHORT, WITH and INVERSE, each x 72 regular brackets (e larger-target 20-120 x 15-120 with/without 60-min time exit = 32, d equal target = stop 6-25 + time exits = 24, c wide 4-12 x 40-150 = 16), same tape estimator, fee and gate as hf_regtrack's depth-1 'bare' rule (n >= 100 in the earlier half and in the later half, net > 0 after fees in E, L, L6M, L3M), same shifted-label null (signal positions moved by a random offset, same count and sides), run on the SAME columns beside every real run.
2. COUNT TRIED (07:30Z 01 Dec): see the table; multiplicity is real: Asia alone is 4,016,216 base cells x 72 brackets = 289,167,552 cell-brackets on 49 of 187 ladder rows. Coverage is limited by EX-CAT (states exist for 49 Asia rows, 3 London, 4 NY AM, 2 NY PM rows only: the live books' rows and the rows of the first survivors); every further row/role file EX-CAT lands is picked up by a relaunch loop.
3. PASS SHARE REAL vs NULL at depth 1 (cell x bracket): Asia 3.02% vs 1.89% (1.59x), London 2.01% vs 2.04%, NY AM 2.74% vs 2.54%, NY PM 4.40% vs 4.14%. The original ladder's 11.2% vs 4.2% is NOT comparable as a number: those cells were selected on the real data (4,341 survivors out of 2.67M Asia cells = 0.16%), whereas this is the UNSELECTED catalogue population. Read: as a population the catalogue triggers show a small real excess over the null in Asia only (about 1.5x), and none in London / NY AM / NY PM; most raw 'survivors' are what the null also produces (positive-in-four-windows for long-hold larger-target cells is largely structural drift).
4. BEST-OF-MANY: no single cell separates from the null's best-of-N (Asia best real score 18.65 pt/trade vs null best 18.27); the usable excess sits in a band: Asia strict + all four later buckets positive + score >= 2.5 pt/trade: see section C of the tables (real vs null-expected count, estimated FDR). Estimated FDR in that band is about 40% (so ~60% of those cells are above the null expectation), NOT 10%: they are LEADS to be confirmed in the layered search and the engine, not survivors in the sense of the 4,341. Unique trade series after removing twin columns (req_q = strong_q INV, same events): Asia 90,579, NY PM 11 (est FDR 0.13 at score >= 8.5 on 45 cells: 21 unique series, all on time_m_30 / anch_PDN_B25, with the Jan-Apr 2026 bucket mostly negative), NY AM 2460, London 0 (none: real count below null).
5. FAMILIES: Asia excess over the null by catalogue family (section D2): momentum, overlap, trend, ehlers, volume, statistic, price lead; registry_module (the old 146-module registry's events) adds almost nothing (+31 cells): the survivors the old registry did not have come from the indicator-library families (momentum / overlap / ehlers / statistic / tsfresh / l2flow / x-instrument), as zone-entry/exit and re-entry/breakout-quantile forms rather than plain crosses.

## 1. Table per session (tape, in-sample)
| session | rows with states | base cells tried (WITH + INV) | cell-brackets tried | pass share REAL | pass share NULL | ratio | base cells with >= 1 passing bracket (real) | same, null (scaled) | unique series above the FDR threshold |
|---|---|---|---|---|---|---|---|---|---|
| Asia | 49 of 187 (26.2%) | 4,016,216 | 289,167,552 | 3.02% | 1.89% | 1.59x | 1,484,552 | 1,316,898 | 90,579 |
| London | 3 of 472 (0.6%) | 286,046 | 20,595,312 | 2.01% | 2.04% | 0.99x | 103,229 | 104,172 | 0 |
| NY AM | 4 of 480 (0.8%) | 403,308 | 29,038,176 | 2.74% | 2.54% | 1.08x | 148,580 | 143,674 | 2,460 |
| NY PM | 2 of 480 (0.4%) | 236,684 | 17,041,248 | 4.40% | 4.14% | 1.06x | 75,977 | 77,899 | 11 |

## 1b. Pass share real / null BY TRIGGER FORM (cell x bracket, ordered by Asia ratio; groups with enough cells only)
| group | Asia real / null (ratio) | NY AM real / null (ratio) | NY PM real / null (ratio) | London real / null (ratio) |
|---|---|---|---|---|
| div ev | 6.40% / 1.68% (3.81x) | 3.01% / 2.50% (1.20x) | 3.11% / 5.28% (0.59x) | 1.52% / 1.75% (0.87x) |
| req_q ent | 3.62% / 1.82% (1.99x) | 2.58% / 2.44% (1.06x) | 7.01% / 4.88% (1.43x) | 1.81% / 1.85% (0.98x) |
| strong_q ent | 3.61% / 1.83% (1.97x) | 2.58% / 2.47% (1.04x) | 7.00% / 4.89% (1.43x) | 1.80% / 1.85% (0.97x) |
| brk_q ev | 3.37% / 1.95% (1.73x) | 2.90% / 2.61% (1.11x) | 4.05% / 3.69% (1.10x) | 1.88% / 2.09% (0.90x) |
| strong_q exi | 2.65% / 1.81% (1.47x) | 2.74% / 2.44% (1.12x) | 3.11% / 4.32% (0.72x) | 1.89% / 1.90% (1.00x) |
| req_q exi | 2.65% / 1.84% (1.44x) | 2.74% / 2.44% (1.12x) | 3.10% / 4.19% (0.74x) | 1.89% / 1.92% (0.98x) |
| rev_q ev | 2.61% / 1.98% (1.32x) | 2.61% / 2.59% (1.01x) | 3.68% / 4.03% (0.91x) | 2.22% / 2.13% (1.04x) |
| cross ev | 2.30% / 1.75% (1.31x) | 2.63% / 2.56% (1.03x) | 3.58% / 3.36% (1.07x) | 1.94% / 1.95% (1.00x) |
| trig ev | 2.60% / 2.16% (1.20x) | 3.18% / 3.01% (1.06x) | - | 2.82% / 2.72% (1.04x) |
| hi_q ent | 3.02% / 2.63% (1.15x) | 3.61% / 3.56% (1.01x) | 3.15% / 2.77% (1.14x) | 3.19% / 2.91% (1.10x) |
| lo_q ent | 2.51% / 2.37% (1.06x) | 3.24% / 2.97% (1.09x) | 1.98% / 2.02% (0.98x) | 3.06% / 3.25% (0.94x) |
| turn ev | 1.31% / 1.26% (1.04x) | 1.65% / 1.69% (0.98x) | 3.70% / 4.07% (0.91x) | 1.36% / 1.29% (1.06x) |
| lo_q exi | 2.12% / 2.29% (0.92x) | 3.34% / 2.68% (1.25x) | 1.25% / 1.36% (0.92x) | 2.72% / 3.02% (0.90x) |
| rise ev | 1.67% / 1.83% (0.91x) | 2.44% / 2.51% (0.97x) | 3.10% / 3.97% (0.78x) | 2.05% / 2.08% (0.99x) |
| fall ev | 1.60% / 1.81% (0.89x) | 2.84% / 2.68% (1.06x) | 3.60% / 4.08% (0.88x) | 2.07% / 2.04% (1.01x) |
| hi_q exi | 2.00% / 2.45% (0.82x) | 3.47% / 3.15% (1.10x) | 1.50% / 1.62% (0.93x) | 3.27% / 2.85% (1.15x) |

By row role (own row / slower rows slow1, slow2 / faster row / other instruments):
| group | Asia real / null (ratio) | NY AM real / null (ratio) | NY PM real / null (ratio) | London real / null (ratio) |
|---|---|---|---|---|
| slow2 | 3.77% / 2.30% (1.64x) | 3.44% / 3.64% (0.94x) | 4.04% / 4.00% (1.01x) | 2.51% / 2.66% (0.94x) |
| own | 2.71% / 1.70% (1.60x) | 2.10% / 1.96% (1.07x) | 4.42% / 4.26% (1.04x) | 1.88% / 1.79% (1.05x) |
| slow1 | 3.03% / 1.92% (1.58x) | 3.33% / 2.86% (1.16x) | 3.90% / 3.74% (1.04x) | 1.77% / 1.97% (0.90x) |
| fast | 2.52% / 1.64% (1.53x) | 2.28% / 1.84% (1.24x) | 5.04% / 4.47% (1.13x) | 1.81% / 1.67% (1.08x) |
| x_other | 1.90% / 1.69% (1.12x) | 2.14% / 2.37% (0.90x) | 3.96% / 3.72% (1.06x) | 2.47% / 2.11% (1.17x) |

By catalogue family (top 30 by Asia ratio):
| group | Asia real / null (ratio) | NY AM real / null (ratio) | NY PM real / null (ratio) | London real / null (ratio) |
|---|---|---|---|---|
| price | 4.01% / 1.73% (2.31x) | 2.57% / 2.48% (1.04x) | 4.87% / 4.62% (1.05x) | 1.64% / 1.72% (0.95x) |
| overlap | 3.45% / 1.73% (1.99x) | 2.62% / 2.35% (1.11x) | 4.70% / 4.72% (1.00x) | 1.62% / 1.76% (0.92x) |
| performance | 3.50% / 1.76% (1.99x) | 2.45% / 2.40% (1.02x) | 4.62% / 4.07% (1.13x) | 1.97% / 1.96% (1.01x) |
| momentum | 3.32% / 1.85% (1.80x) | 2.73% / 2.52% (1.08x) | 4.73% / 4.25% (1.11x) | 1.97% / 1.93% (1.02x) |
| trend | 3.20% / 1.80% (1.78x) | 2.76% / 2.53% (1.09x) | 4.74% / 4.06% (1.17x) | 1.95% / 1.91% (1.02x) |
| statespace | 3.76% / 2.14% (1.76x) | 2.75% / 2.62% (1.05x) | 5.06% / 4.19% (1.21x) | 2.15% / 2.29% (0.94x) |
| ehlers | 3.35% / 1.97% (1.71x) | 2.75% / 2.66% (1.03x) | 4.47% / 4.10% (1.09x) | 1.90% / 2.01% (0.94x) |
| connors | 2.25% / 1.39% (1.61x) | 2.26% / 1.79% (1.26x) | 5.04% / 4.72% (1.07x) | 1.40% / 1.34% (1.05x) |
| structure | 2.89% / 1.80% (1.60x) | 2.49% / 2.65% (0.94x) | 4.51% / 4.81% (0.94x) | 1.49% / 2.00% (0.74x) |
| statistic | 3.18% / 2.02% (1.57x) | 3.01% / 2.74% (1.10x) | 4.17% / 4.01% (1.04x) | 2.35% / 2.24% (1.05x) |
| cycle | 2.64% / 1.70% (1.56x) | 2.46% / 2.40% (1.02x) | 5.56% / 4.77% (1.17x) | 1.61% / 1.68% (0.96x) |
| volume | 2.99% / 1.97% (1.52x) | 2.63% / 2.42% (1.08x) | 4.53% / 4.18% (1.08x) | 1.91% / 2.02% (0.95x) |
| profile | 3.71% / 2.49% (1.49x) | 3.96% / 3.20% (1.24x) | 3.30% / 3.03% (1.09x) | 2.38% / 2.73% (0.87x) |
| math | 2.01% / 1.37% (1.47x) | - | - | - |
| demark | 2.44% / 1.68% (1.45x) | 2.72% / 2.55% (1.07x) | 5.02% / 4.64% (1.08x) | 1.76% / 1.91% (0.92x) |
| levels | 4.25% / 2.93% (1.45x) | 4.72% / 4.23% (1.12x) | 3.21% / 2.44% (1.31x) | 3.41% / 3.49% (0.98x) |
| volatility | 3.05% / 2.10% (1.45x) | 3.14% / 2.74% (1.15x) | 4.12% / 3.86% (1.07x) | 2.23% / 2.30% (0.97x) |
| registry_module | 2.13% / 1.68% (1.26x) | - | - | - |
| wavelet | 2.37% / 1.90% (1.25x) | 2.49% / 2.28% (1.09x) | 4.23% / 3.87% (1.09x) | 2.15% / 2.17% (0.99x) |
| changepoint | 2.57% / 2.10% (1.22x) | 2.77% / 2.40% (1.15x) | - | - |
| stat | 2.79% / 2.34% (1.19x) | 3.14% / 2.95% (1.07x) | 3.90% / 4.19% (0.93x) | 2.90% / 2.82% (1.03x) |
| tsfresh | 2.50% / 2.16% (1.16x) | 3.18% / 2.97% (1.07x) | 3.04% / 3.00% (1.01x) | 2.50% / 2.50% (1.00x) |
| l2flow | 1.95% / 1.69% (1.15x) | 1.41% / 1.47% (0.96x) | 4.67% / 4.69% (0.99x) | 1.59% / 1.82% (0.87x) |
| candle | 2.60% / 2.29% (1.13x) | 2.98% / 2.92% (1.02x) | - | 2.93% / 2.68% (1.10x) |
| orderflow | 2.16% / 1.92% (1.12x) | 2.66% / 2.67% (0.99x) | 3.55% / 4.01% (0.89x) | 1.90% / 2.14% (0.89x) |
| cross | 1.90% / 1.69% (1.12x) | 2.14% / 2.37% (0.90x) | 3.96% / 3.72% (1.06x) | 2.47% / 2.11% (1.17x) |
| l2state | 1.35% / 1.24% (1.09x) | 1.45% / 1.49% (0.97x) | 5.32% / 4.66% (1.14x) | 1.04% / 1.29% (0.81x) |
| regime | 1.38% / 1.30% (1.06x) | 1.99% / 1.97% (1.01x) | 2.48% / 4.37% (0.57x) | 1.38% / 1.42% (0.97x) |

## 2. Full tables (regenerated)
```
## A. coverage and counts tried
        rows  state_files  base_cols_tested  base_cells_withINV  cell_brackets_tested  cols_skipped_lt150sig  cols_duplicate
Asia      49         3696           2008108             4016216             289167552                 137278             393
London     3          285            143023              286046              20595312                   1586              14
NY AM      4          412            201654              403308              29038176                   5568              23
NY PM      2          204            118342              236684              17041248                  34309              64

## B. depth-1 pass share (regtrack bare gate: nE,nL>=100, net>0 E,L,L6M,L3M after fee), cell x bracket
        tested_real  pass_real  share_real  tested_null  pass_null  share_null  ratio  surv_real  surv_null  base_cells_real
Asia      289167552    8724135       3.017    289631952    5487889       1.895  1.592    1484552    1319013          2008108
London     20595312     414953       2.015     20600640     421221       2.045  0.985     103229     104199           143023
NY AM      29038176     794425       2.736     29043504     736672       2.536  1.079     148580     143701           201654
NY PM      17041248     749464       4.398     17236368     713800       4.141  1.062      75977      78791           118342

## C. survivors (base cell = column x kind x WITH/INV with >= 1 passing bracket); strict = n_L6M>=100; allpos = all four later buckets > 0
session                   gate  score_ge       real  null_scaled  est_FDR
   Asia                 strict       0.0 1254788.00   1200065.00     0.96
   Asia                 strict       2.0  279613.00    172079.00     0.62
   Asia                 strict       4.0   36646.00     21438.00     0.58
   Asia                 strict       6.0    3890.00      2892.00     0.74
   Asia                 strict       8.0     504.00       443.00     0.88
   Asia        strict BEST-FDR       3.0  107416.00     61385.00     0.57
   Asia          strict+allpos       0.0  307655.00    209297.00     0.68
   Asia          strict+allpos       2.0   83741.00     34231.00     0.41
   Asia          strict+allpos       4.0   10570.00      4509.00     0.43
   Asia          strict+allpos       6.0    1133.00       649.00     0.57
   Asia          strict+allpos       8.0     144.00       118.00     0.82
   Asia strict+allpos BEST-FDR       2.5   53121.00     20890.00     0.39
   Asia    max score real/null       0.0      18.65        18.27      NaN
 London                 strict       0.0  107641.00    107390.00     1.00
 London                 strict       2.0    9790.00     13452.00     1.00
 London                 strict       4.0     783.00      1495.00     1.00
 London                 strict       6.0      72.00       119.00     1.00
 London                 strict       8.0      11.00         6.00     0.55
 London        strict BEST-FDR       0.0  107641.00    107390.00     1.00
 London          strict+allpos       0.0   19109.00     19507.00     1.00
 London          strict+allpos       2.0    2041.00      2713.00     1.00
 London          strict+allpos       4.0     156.00       289.00     1.00
 London          strict+allpos       6.0      20.00        21.00     1.00
 London          strict+allpos       8.0       0.00         3.00     1.00
 London strict+allpos BEST-FDR       0.0   19109.00     19507.00     1.02
 London    max score real/null       0.0      10.99        12.14      NaN
  NY AM                 strict       0.0  149022.00    139866.00     0.94
  NY AM                 strict       2.0   32857.00     26123.00     0.80
  NY AM                 strict       4.0    5271.00      4617.00     0.88
  NY AM                 strict       6.0     642.00       708.00     1.00
  NY AM                 strict       8.0      71.00       100.00     1.00
  NY AM        strict BEST-FDR       2.5   21573.00     17008.00     0.79
  NY AM          strict+allpos       0.0   24630.00     21405.00     0.87
  NY AM          strict+allpos       2.0    7621.00      4707.00     0.62
  NY AM          strict+allpos       4.0    1451.00       940.00     0.65
  NY AM          strict+allpos       6.0     173.00       136.00     0.79
  NY AM          strict+allpos       8.0      14.00        18.00     1.00
  NY AM strict+allpos BEST-FDR       3.0    3552.00      2092.00     0.59
  NY AM    max score real/null       0.0      16.53        19.36      NaN
  NY PM                 strict       0.0   21396.00     27400.00     1.00
  NY PM                 strict       2.0    4736.00      7808.00     1.00
  NY PM                 strict       4.0     835.00      1309.00     1.00
  NY PM                 strict       6.0     173.00       171.00     0.99
  NY PM                 strict       8.0      59.00        26.00     0.44
  NY PM        strict BEST-FDR       8.5      45.00        14.00     0.31
  NY PM          strict+allpos       0.0    5120.00      4787.00     0.93
  NY PM          strict+allpos       2.0    1419.00      1559.00     1.00
  NY PM          strict+allpos       4.0     223.00       279.00     1.00
  NY PM          strict+allpos       6.0      45.00        41.00     0.90
  NY PM          strict+allpos       8.0      10.00         6.00     0.59
  NY PM strict+allpos BEST-FDR       6.5      31.00        19.00     0.61
  NY PM    max score real/null       0.0      18.23        17.12      NaN

unique trade series among good survivors (twins removed) per session: {'Asia': 90579, 'NY AM': 2460, 'NY PM': 11} vs good incl. twins {'Asia': 128715, 'NY AM': 3552, 'NY PM': 45}

## D. NEW survivors above the null-FDR threshold (see C) per session and catalogue family / role / form
sname     Asia  NY AM  NY PM  total
role                               
own      31901    587      1  32489
slow1    23428    690      6  24124
slow2    22581    406      4  22991
fast     11923    736      0  12659
x_other    746     41      0    787

sname             Asia  NY AM  NY PM  total
catfam                                     
momentum         23361    659      5  24025
overlap          12620    431      1  13052
statistic         6731    170      3   6904
tsfresh           6256    208      0   6464
volume            6208    181      1   6390
volatility        6269    112      0   6381
trend             5906    162      1   6069
l2flow            3538     57      0   3595
orderflow         2809     44      0   2853
ehlers            2664     78      0   2742
wavelet           2485     45      0   2530
price             2013     58      0   2071
demark            1284     37      0   1321
statespace        1057     18      0   1075
connors           1008     46      0   1054
cycle              982     24      0   1006
stat               817      9      0    826
cross              746     41      0    787
profile            743     23      0    766
performance        589     10      0    599
levels             549     20      0    569
l2state            535      6      0    541
structure          379     11      0    390
regime             354      4      0    358
changepoint        280      2      0    282
candle             185      1      0    186
math               129      3      0    132
registry_module     82      0      0     82

sname      Asia  NY AM  NY PM  total
form                                
brk_q     17401    446      1  17848
strong_q  16436    493      6  16935
req_q     16411    506      4  16921
div       14168    261      0  14429
rev_q      8868    346      0   9214
hi_q       5983     89      0   6072
lo_q       4433     95      0   4528
cross      3481    137      0   3618
turn       1600     65      0   1665
rise        844      8      0    852
fall        614     10      0    624
trig        340      4      0    344


## D2. same by raw (strict, all tested) survivors minus null-rate expectation, by family (Asia)
                   real      null   excess
catfam                                    
momentum         360104  336498.0  23606.0
overlap          207124  190358.0  16766.0
trend             86252   80554.0   5698.0
volume           104534   99073.0   5461.0
price             30595   26762.0   3833.0
ehlers            40727   37795.0   2932.0
statistic        106196  104168.0   2028.0
cycle             19517   18561.0    956.0
performance        9323    8529.0    794.0
statespace        14740   14189.0    551.0
levels            11622   11110.0    512.0
volatility        75132   74753.0    379.0
connors           18722   18571.0    151.0
structure          5987    5875.0    112.0
demark            24211   24114.0     97.0
profile           11597   11554.0     43.0
registry_module    1121    1089.0     32.0
math               2359    2396.0    -37.0
wavelet           42347   42468.0   -121.0
candle             2458    2674.0   -216.0
changepoint        2601    2881.0   -280.0
regime             6332    6992.0   -660.0
cross             13414   14155.0   -741.0
stat              10301   11083.0   -782.0
l2state            8804   10891.0  -2087.0

## E. best 30 per session by min(netE, net L6M, net L3M) among the null-FDR survivors (n_L3M>=30)
--- Asia
sname            row             tag                                           name kind  inv       cellname    n3    n6    nE    nL    m3    m6    mB2    mL    mE  wrL  npass  twins  rows_same_col  param_nbrs
 Asia         pnf_10   slow1__volume                         slow1|EFI|n=2||brk_q10   ev    0 e_t120_s120_T0  77.0 165.0 229.0 281.0 19.66 13.72   9.76 10.76 13.71 0.54     13      1             15           6
 Asia        rv_10_8     own__l2flow                 own|L2_CAN_IMB23|w=30||req_q10  exi    1 e_t120_s120_T0  65.0 200.0 187.0 321.0 25.77 13.40   1.96 10.04 13.56 0.54     10      2             14           3
 Asia        rv_5_13     own__l2flow             own|L2_CAN_IMB23|w=120||strong_q10  ent    0  e_t120_s60_T0  83.0 243.0 181.0 361.0 17.76 13.34  -4.30  9.06 16.07 0.42      9      2             27           3
 Asia        rv_25_5  own__orderflow              own|OF_VPIN_KYLE|n=50|kyle|hi_q10  ent    0 e_t120_s120_T0  43.0 111.0 107.0 163.0 19.18 15.58  -3.55 11.07 12.73 0.56     19      1              2          16
 Asia        rv_10_8     own__l2flow                 own|L2_CAN_IMB23|w=30||rev_q10   ev    1 e_t120_s120_T0  65.0 199.0 190.0 320.0 25.21 12.69   1.96 10.34 16.77 0.54      7      1             13           2
 Asia         pnf_10  fast__momentum            fast|MACD|f=5,s=13,g=5|macd|brk_q10   ev    0 e_t120_s120_T0  53.0 119.0 216.0 239.0 14.94 17.08   0.43  5.84 12.60 0.55      2      1              4          24
 Asia         rng_40     own__demark own|TD_SEQUENTIAL|k=2,n=9|countdown|strong_q20  exi    0 e_t120_s120_T0  53.0 110.0 187.0 208.0 14.11 12.56 -15.07  2.85 13.66 0.51     21      2              1           4
 Asia        rv_5_13     own__l2flow                own|L2_CAN_IMB23|w=120||brk_q10   ev    0  e_t120_s60_T0  83.0 242.0 181.0 360.0 17.76 12.44  -4.30  8.38 15.35 0.41      8      1             25           4
 Asia       rv_12_20    own__tsfresh                own|TSF_ABS_ENERGY|n=30||hi_q10  exi    0 e_t120_s120_T0  62.0 100.0 106.0 163.0 12.73 17.86  -8.67 10.49 12.07 0.55     22      1              1           1
 Asia      time_m_13     own__volume                           own|EFI|n=2||rev_q10   ev    1 e_t120_s120_T0  64.0 132.0 183.0 207.0 18.91 15.88   7.30 10.82 12.04 0.56     18      1              5           7
 Asia      mrenko_20     own__l2flow                    own|L2_BIGD1|w=120||req_q10  exi    0 e_t120_s120_T0  41.0 111.0 212.0 209.0 24.45 12.01 -12.18  2.39 12.74 0.47     10      2             16           1
 Asia         pnf_10   slow1__volume                      slow1|EFI|n=2||strong_q10  ent    0 e_t120_s120_T0  81.0 179.0 249.0 300.0 16.02 11.97   6.60  7.92 12.11 0.53     13      2             11           2
 Asia        rv_10_8  own__orderflow             own|OF_INTENSITY|n=20|speed|hi_q10  ent    0  e_t60_s120_T0  54.0 108.0 138.0 176.0 13.90 19.93  -1.95 12.87 11.96 0.72     20      1              4           9
 Asia      tick_2000    own__l2state                  own|L2_TRD_VOL|w=120||brk_q20   ev    1 e_t120_s120_T0  47.0 113.0 131.0 191.0 17.18 11.93   3.37  8.54 14.21 0.57     20      1              4           5
 Asia        rv_25_5     own__l2flow                  own|L2_ADD_IMB1|w=30||rev_q10   ev    0 e_t120_s120_T0  33.0 142.0 156.0 239.0 26.50 11.82 -17.46  4.80 15.80 0.54      5      1             11           2
 Asia        rv_5_14     own__l2flow                 own|L2_CAN_IMB23|w=30||rev_q10   ev    1 e_t120_s120_T0  71.0 224.0 210.0 356.0 18.90 15.86   3.13 11.00 11.75 0.54     10      1             13           3
 Asia        vol_500 slow1__momentum                slow1|PPO|f=20,s=50|ppo|brk_q10   ev    0 e_t120_s120_T0  58.0 114.0 155.0 206.0 14.74 11.69   3.42  8.27 16.06 0.53     19      1              8          17
 Asia       time_m_7  fast__momentum            fast|MACD|f=8,s=21,g=5|macd|brk_q10   ev    0 e_t120_s120_T0  48.0 106.0 176.0 190.0 26.12 18.90  -0.03 10.19 11.55 0.58      9      2              4          11
 Asia       rv_12_20    own__wavelet     own|WAVELET_DETAIL|w=db4,j=3|energy|lo_q30  exi    0 e_t120_s120_T0  56.0 115.0 126.0 170.0 11.93 11.50   1.30 10.36 13.41 0.58     27      1              2           7
 Asia       rv_12_20 own__statespace   own|KALMAN_TREND|qr=0.001|slope_z|strong_q30  exi    1 e_t120_s120_T0  58.0 120.0 118.0 182.0 14.68 14.16 -24.97  5.26 11.50 0.56     28      2              3           2
 Asia        rv_25_5     own__l2flow                 own|L2_BIGD1|w=120||strong_q10  exi    1 e_t120_s120_T0  49.0 120.0 130.0 193.0 25.45 23.27 -12.53  9.64 11.48 0.53     16      2             16           2
 Asia swing_atr_0.15 own__volatility                own|ATR|n=200|ratio_slow|hi_q10  exi    0 e_t120_s120_T0  48.0 104.0 184.0 183.0 17.08 19.16  12.77 17.15 11.38 0.60     21      1              3           8
 Asia      time_m_45    fast__volume                          fast|EFI|n=2||req_q20  ent    1 e_t120_s120_T0  76.0 150.0 322.0 259.0 18.99 11.57 -10.76  7.84 11.37 0.56      9      2              7           2
 Asia      tick_2000     own__l2flow               own|L2_TAPE_DELTA|w=120||brk_q20   ev    0  e_t60_s120_T0  42.0 118.0 166.0 227.0 17.28 11.36   0.56  7.73 11.44 0.65     10      1              4           2
 Asia          pnf_7   slow1__volume                        slow1|PVT|n=20||brk_q10   ev    0  e_t60_s120_T0  54.0 107.0 147.0 193.0 15.05 14.31   3.48  8.13 11.36 0.67     11      1              5           7
 Asia         rng_40    slow1__trend                      slow1|QSTICK|n=8||brk_q10   ev    0 e_t120_s120_T0  96.0 213.0 353.0 376.0 17.52 19.31   4.55 10.77 11.33 0.54     13      1             22           3
 Asia       tick_500     own__l2flow                   own|L2_CAN_IMB1|w=1||rev_q10   ev    1 e_t120_s120_T0  38.0 100.0 136.0 169.0 46.12 14.45 -12.99  7.30 11.24 0.56     14      1              7           3
 Asia        rv_25_5   slow2__volume                 slow2|NVI_PVI|n=50|nvi|rev_q10   ev    1 e_t120_s120_T0  48.0 115.0 155.0 191.0 12.98 13.74  -0.84  9.93 11.24 0.53     10      1              5           4
 Asia      vsess_200     own__volume                        own|EFI|n=2||strong_q10  exi    0  e_t120_s60_T0 164.0 333.0 140.0 384.0 16.72 11.15  12.61  9.65 14.92 0.43     11      2              6           2
 Asia swing_atr_0.15   slow2__volume                        slow2|EFI|n=13||brk_q10   ev    0 e_t120_s120_T0  60.0 136.0 159.0 229.0 15.95 12.16  -0.45  6.25 11.14 0.53      3      1              6           4
--- London
Empty DataFrame
Columns: [sname, row, tag, name, kind, inv, cellname, n3, n6, nE, nL, m3, m6, mB2, mL, mE, wrL, npass, twins, rows_same_col, param_nbrs]
Index: []
--- NY AM
sname           row              tag                                                      name kind  inv        cellname    n3    n6     nE    nL    m3    m6   mB2    mL    mE  wrL  npass  twins  rows_same_col  param_nbrs
NY AM        pnf_14    slow1__ehlers         slow1|EHL_REFLEX_TRENDFLEX|n=20|trendflex|brk_q30   ev    0  e_t120_s120_T0  55.0 113.0  428.0 237.0 23.95 12.98 21.43 13.13 10.07 0.56     27      1              3           3
NY AM      renko_20  own__volatility                            own|ATR|n=50|ratio_slow|hi_q10  exi    0  e_t120_s120_T0  43.0 109.0  347.0 234.0 26.65 20.76 18.05 18.59  9.77 0.60     25      1              5           2
NY AM swing_atr_0.4  fast__orderflow                        fast|OF_VPIN_KYLE|n=50|kyle|hi_q30  exi    0   e_t60_s120_T0  44.0 101.0  159.0 173.0 23.22 13.31  6.68 11.62  9.74 0.71     16      1              2           2
NY AM        pnf_14    own__momentum                                     own|BOP|n=14||brk_q10   ev    0 e_t120_s120_T60  55.0 105.0  454.0 205.0 21.28 14.30  9.41 12.82  9.62 0.56      9      1              3           2
NY AM      dib_6000     fast__levels                   fast|PIVOTS_DAILY|k=0|floor_pos|rev_q30   ev    1   e_t120_s60_T0  55.0 120.0  341.0 234.0 15.71 14.71  0.63  8.75  9.43 0.43     28      1              1           3
NY AM swing_atr_0.4   slow2__wavelet                slow2|WAVELET_DETAIL|w=db2,j=2|energy|fall   ev    0  e_t120_s120_T0  50.0 103.0  258.0 190.0  9.15 20.43 14.47 17.31  8.88 0.57      8      1              1           4
NY AM        pnf_14  slow1__momentum slow1|ELDER_IMPULSE_ZLMACD_VWMACD|f=8,s=21|vwmacd|rev_q30   ev    0  e_t120_s120_T0  67.0 135.0  418.0 244.0 14.69 11.65 11.01  9.35  8.80 0.55      8      1              2           3
NY AM        pnf_14    own__momentum                                       own|BOP|n=14||cross   ev    0 e_t120_s120_T60  55.0 105.0  466.0 205.0 21.28 14.30  9.41 12.82  8.69 0.56      9      1              2           2
NY AM        pnf_14    slow1__volume                  slow1|ADL_CUMDELTA_VOL|n=20|cd_slope|div   ev    1   e_t120_s60_T0  86.0 162.0  542.0 312.0 13.97  8.32  7.42  9.93  8.19 0.45     16      1             11           3
NY AM swing_atr_0.4  slow2__momentum                         slow2|ULTOSC|a=7,b=14,c=28||cross   ev    0  e_t120_s120_T0  73.0 142.0  518.0 287.0 11.14 10.51  8.89  7.95  8.19 0.53     15      1              2           2
NY AM swing_atr_0.4    own__momentum                        own|MACD|f=5,s=13,g=5|hist|req_q30  exi    1  e_t120_s120_T0 213.0 476.0 1126.0 853.0 20.44 16.61  6.44 11.75  8.14 0.55      4      2              1           1
NY AM      dib_6000    slow2__volume                                   slow2|PVT|n=50||brk_q20   ev    0  e_t120_s120_T0  99.0 210.0  638.0 386.0 10.26  8.40  7.77  9.22  8.11 0.55     12      1              3           5
NY AM        pnf_14  slow1__momentum                                     slow1|CCI|n=50||cross   ev    0   e_t60_s120_T0  52.0 109.0  423.0 210.0 13.45  8.43  2.34  6.28  8.03 0.65     30      1              8           3
NY AM        pnf_14      x_ZN__cross                          x_ZN|X_RATIO_Z|n=400||strong_q30  exi    0  e_t120_s120_T0  52.0 129.0  440.0 269.0 22.60 13.16  5.08 10.68  7.95 0.55     18      2              1           1
NY AM      renko_20   slow2__overlap                              slow2|VWAP_SESS|k=1.0||cross   ev    0  e_t120_s120_T0  68.0 131.0  503.0 244.0  8.56  7.88 17.64 10.94  9.72 0.55     17      1              1           1
NY AM      renko_20   slow2__tsfresh                    slow2|TSF_VARIATION_COEFF|n=30||hi_q20  ent    0  e_t120_s120_T0  64.0 128.0  454.0 238.0  7.87 11.67 12.49 12.26  7.91 0.55     11      1              1           3
NY AM        pnf_14   fast__momentum                                  fast|DMI|n=14|adx|lo_q10  exi    0  e_t120_s120_T0  55.0 110.0  368.0 211.0  7.77 13.57  3.60 10.63  7.97 0.56     15      1              2           5
NY AM        pnf_14   slow1__tsfresh                         slow1|TSF_C3_L1|n=100||strong_q30  exi    0   e_t120_s60_T0  53.0 110.0  462.0 229.0 13.10  9.24  1.71  6.50  7.77 0.43     17      2              2           1
NY AM swing_atr_0.4      fast__trend                   fast|CHANDE_KROLL|p=10,x=3.0,q=20||turn   ev    1  e_t120_s120_T0 176.0 378.0 1000.0 712.0 20.00  9.49  3.52  7.41  7.63 0.53     19      1              1           3
NY AM      dib_6000   slow2__overlap                slow2|HWMA|a=0.1,b=0.05,g=0.05||strong_q10  exi    0  e_t120_s60_T60  70.0 132.0  411.0 243.0 14.88  8.50  5.21  6.57  7.60 0.46     30      2              1           1
NY AM      dib_6000    slow1__volume                             slow1|OBV|n=50|vs_ema|brk_q20   ev    0  e_t120_s120_T0 130.0 274.0  830.0 508.0  7.50  7.61  3.67  8.02  7.93 0.53     10      1              2           4
NY AM      dib_6000    slow2__levels                     slow2|OPENING_RANGE_IB|k=12|orpos|div   ev    1   e_t120_s60_T0  56.0 115.0  447.0 227.0 12.63  9.72 12.12  9.52  7.50 0.43     19      1              1           5
NY AM      dib_6000    fast__overlap                               fast|MIDPOINT|n=10||req_q10  ent    1  e_t120_s120_T0 241.0 487.0 1142.0 866.0 12.37  9.17  5.33  7.28  7.48 0.53      8      2              4           1
NY AM        pnf_14  slow2__momentum                          slow2|PFE_RIND_RSS|n=20|pfe|turn   ev    0  e_t120_s120_T0  58.0 126.0  476.0 247.0 11.53 13.91  0.11  9.01  7.48 0.54      9      1              1           2
NY AM        pnf_14 slow1__orderflow                 slow1|OF_CUMDELTA_SESSION|n=20|cvd_hi|div   ev    1   e_t120_s60_T0  81.0 146.0  485.0 282.0 14.08  8.79  7.95  8.48  7.42 0.44     12      1              9           2
NY AM      renko_20   slow1__tsfresh                         slow1|TSF_NUM_PEAKS|n=100||hi_q20  exi    0   e_t120_s60_T0  61.0 118.0  338.0 213.0 12.05 11.86 13.00 11.63  7.40 0.48      6      1              1           1
NY AM swing_atr_0.4    fast__overlap                               fast|RMA_SMMA|n=50||rev_q30   ev    1  e_t120_s120_T0 145.0 317.0  892.0 599.0 13.34  8.75  3.52  7.33  7.34 0.52     11      1              1           1
NY AM        pnf_14  slow1__momentum                                     slow1|RSI|n=28||cross   ev    0   e_t120_s60_T0  64.0 130.0  494.0 255.0 14.02  8.10  8.30  9.66  7.33 0.41     15      1              3           3
NY AM swing_atr_0.4    own__momentum                            own|KDJ|n=14,s=3|kd|strong_q30  exi    0  e_t120_s120_T0 203.0 447.0 1120.0 822.0  7.93  8.81  1.42  6.03  7.23 0.52      4      2              2           2
NY AM swing_atr_0.4   fast__momentum                            fast|PPO|f=20,s=50|apo|rev_q20   ev    1  e_t120_s120_T0  91.0 193.0  621.0 399.0 20.86 11.28  2.90  8.47  7.21 0.53     15      2              3           5
--- NY PM
sname          row              tag                                          name kind  inv       cellname   n3    n6    nE    nL    m3    m6    mB2    mL    mE  wrL  npass  twins  rows_same_col  param_nbrs
NY PM    time_m_30     slow2__trend slow2|ICHIMOKU|a=9,b=26,c=52|cloud|strong_q20  ent    0 e_t120_s120_T0 53.0 101.0 347.0 197.0 29.92 22.63  -6.31 13.57 10.91 0.55     20      4              6           1
NY PM anch_PDN_B25      own__volume       own|ADL_CUMDELTA_VOL|n=20|dlt_z|brk_q30   ev    1  e_t60_s120_T0 52.0 103.0 315.0 218.0 26.83 12.14 -12.20  3.86 10.53 0.63      9      1              1           1
NY PM    time_m_30   slow1__overlap      slow1|MAMA|fl=0.5,sl=0.05|spread|req_q20  ent    1 e_t120_s120_T0 53.0 102.0 313.0 190.0 37.14 25.43 -14.00 14.38  9.56 0.59     22      4             16           1
NY PM    time_m_30 slow1__statistic           slow1|LINREG|n=100|slope|strong_q20  ent    0 e_t120_s120_T0 57.0 103.0 283.0 184.0 25.99 19.90 -11.29 11.63  9.19 0.60     15      4             14           1
NY PM    time_m_30 slow2__statistic                slow2|MINMAX|n=100|pos|req_q30  ent    1 e_t120_s120_T0 52.0 102.0 441.0 210.0 30.13 23.09   0.12 14.06  9.06 0.55     23      4              9           2
NY PM    time_m_30  slow1__momentum            slow1|PPO|f=20,s=50|apo|strong_q20  ent    0 e_t120_s120_T0 54.0 101.0 310.0 188.0 37.87 24.04  -3.35 13.77  8.98 0.57     25      8             16           1
NY PM    time_m_30 slow1__statistic        slow1|MINMAX|n=100|since_lo|strong_q30  ent    1 e_t120_s120_T0 57.0 106.0 369.0 206.0 29.61 19.11  -7.04  6.06  8.98 0.54     20      4              9           2
NY PM    time_m_30  slow2__momentum                  slow2|KST|s=1|kst|strong_q30  ent    0 e_t120_s120_T0 63.0 116.0 384.0 221.0 23.99 18.46   4.66 11.42  8.89 0.54     14      4             11           1
NY PM    time_m_30  slow2__momentum                   slow2|TRIX|n=15||strong_q30  ent    0 e_t120_s120_T0 63.0 116.0 379.0 222.0 18.44 19.37  -5.33  8.52  8.87 0.54     15      4              8           1
NY PM    time_m_30  slow1__momentum               slow1|PPO|f=20,s=50|ppo|req_q30  ent    1 e_t120_s120_T0 59.0 109.0 380.0 211.0 29.98 20.26  -4.70 11.27  8.87 0.55     20      4             11           1
NY PM    time_m_30  slow1__momentum        slow1|MACD|f=24,s=52,g=18|macd|req_q20  ent    1 e_t120_s120_T0 55.0 107.0 302.0 196.0 31.95 19.00 -11.92  9.89  8.58 0.57     24      4             20           1

```

## 3. Method and fairness notes
* Gate = hf_regtrack depth-1 'bare' rule (EX-HF confirmed). The original ladder's own rungs (weekly persistence > 0.60, prior-year R per week within 30%, R = points/stop) need weekly sums that the tape bucket statistics do not carry; they are applied to the finalists on the exact engine. So 'new survivors' here = cells with >= 1 bracket passing the depth-1 gate AND a score above the null-FDR threshold (score = min(net E, net L6M, net L3M) in pt/trade), a tape lead, not a replacement for the 4,341.
* Events: one signal per rising edge (cross/turn/divergence/trig/rise/fall/brk/rev) or per zone entry / exit; columns with < 150 signals are counted as tried but cannot pass (the 'skipped' column); identical event sets inside a state file are counted once ('dup').
* Null: the same columns, each column's signal positions moved by one random offset in [300, n/3] (compact session-bar index), same count and sides; ONE draw per column (counts are large enough that sampling noise is under 2%; a second draw is cheap and queued if the numbers decide something).
* Session clock: states for London / NY AM / NY PM exist only for the 9 live non-Asia books' rows (rng_20, trend_20, vsess_200; dib_6000, pnf_14, renko_20, swing_atr_0.4; anch_PDN_B25, time_m_30).
* Multiplicity: all cells counted in the table were tried; the null runs the identical procedure, so 'null-expected' counts are the best-of-many correction.

## 4. Plateau
Per cell: bracket neighbours (npass = number of the 72 brackets that pass for that base cell), same indicator/parameter neighbours on the same row (param_nbrs), the same column passing on other bar rows (rows_same_col) are in the best-30 tables below (columns npass, param_nbrs, rows_same_col). Cells with npass 1-3 and rows_same_col 1 are single-point peaks.

## 5. Handover
Finalists (unique series) go to the layered search (EX-HF: greedy depth to 10 with catalogue conditions) and replacement value (EX-SLEEVE). Candidate CSV for both: autopilot/HF_NEW_LADDER_FINALISTS.csv (sess,row,tag,col,kind,inv,cell; state file path /mnt/l2/l2vast/_hf/<states|states_s1|states_s3|states_s4>/<row>/<tag>.npy column col; trade lists reproducible with code/hf/ladder_trades.py).

## 6. Exact engine
16 finalists (Asia 6, NY AM 5, NY PM 5; names TL3_HF_LAD<session code>_<row>_<n>, list autopilot/HF_NEW_LADDER_ENGINE_SETS.csv) x 43 months = 688 rows queued at class -4 (rows_c000_top + reorder); results to be read with the usual per-trade method when DONE (a follow-up section is added here).

Code: code/hf/ladder_new.py (the ladder), ladder_agg.py / ladder_report2.py / ladder_page.py (tables), ladder_trades.py (trade lists), ladder_refresh.sh. Raw per-file results on servers C and D under /mnt/l2/l2vast/_hf/ladder_new2 (first run in ladder_new without bucket detail kept, superseded).
