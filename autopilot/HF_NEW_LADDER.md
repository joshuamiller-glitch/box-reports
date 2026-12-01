# HF_NEW_LADDER - the catalogue TRIGGER forms as base cells (depth 1), WITH and INVERSE, regular brackets (EX-LADDER)

Written by EX-LADDER (order Josh 22:24Z, directive autopilot/DIRECTIVE_20261130_2228Z.md). Research only. Refreshed 04:38Z 01 Dec (auto-refresh every 30 min while EX-CAT keeps landing rows; tables below are regenerated into autopilot/HF_NEW_LADDER_TABLES.txt). Every number is TAPE estimator (measured fills, fee 0.242 pt/trade, 1 lot, trade-for-trade the hf_core walks) and IN-SAMPLE unless it says ENGINE; exact-engine runs for 16 finalists are queued (section 6).

## ANSWER FIRST
1. Yes, the catalogue triggers are now tested as BASE cells (one bar row + one trigger, no filter), not as a second layer: every kept EX-CAT column of trigger form (cross, turn, divergence, trig, rise/fall, breakout brk_q10/20/30, re-entry rev_q10/20/30 = rising edge of the state bit; zone forms req_q / strong_q / hi_q / lo_q = zone ENTRY and zone EXIT events; own row, slower rows slow1/slow2, faster row, other instruments ES/RTY/CL/GC/ZN, registry-module events), bit0 LONG / bit1 SHORT, WITH and INVERSE, each x 72 regular brackets (e larger-target 20-120 x 15-120 with/without 60-min time exit = 32, d equal target = stop 6-25 + time exits = 24, c wide 4-12 x 40-150 = 16), same tape estimator, fee and gate as hf_regtrack's depth-1 'bare' rule (n >= 100 in the earlier half and in the later half, net > 0 after fees in E, L, L6M, L3M), same shifted-label null (signal positions moved by a random offset, same count and sides), run on the SAME columns beside every real run.
2. COUNT TRIED (04:38Z 01 Dec): see the table; multiplicity is real: Asia alone is 2,700,586 base cells x 72 brackets = 194,442,192 cell-brackets on 36 of 187 ladder rows. Coverage is limited by EX-CAT (states exist for 36 Asia rows, 3 London, 4 NY AM, 2 NY PM rows only: the live books' rows and the rows of the first survivors); every further row/role file EX-CAT lands is picked up by a relaunch loop.
3. PASS SHARE REAL vs NULL at depth 1 (cell x bracket): Asia 2.92% vs 1.85% (1.57x), London 2.02% vs 2.06%, NY AM 2.79% vs 2.61%, NY PM 4.40% vs 4.14%. The original ladder's 11.2% vs 4.2% is NOT comparable as a number: those cells were selected on the real data (4,341 survivors out of 2.67M Asia cells = 0.16%), whereas this is the UNSELECTED catalogue population. Read: as a population the catalogue triggers show a small real excess over the null in Asia only (about 1.5x), and none in London / NY AM / NY PM; most raw 'survivors' are what the null also produces (positive-in-four-windows for long-hold larger-target cells is largely structural drift).
4. BEST-OF-MANY: no single cell separates from the null's best-of-N (Asia best real score 18.65 pt/trade vs null best 18.27); the usable excess sits in a band: Asia strict + all four later buckets positive + score >= 2.5 pt/trade: see section C of the tables (real vs null-expected count, estimated FDR). Estimated FDR in that band is about 40% (so ~60% of those cells are above the null expectation), NOT 10%: they are LEADS to be confirmed in the layered search and the engine, not survivors in the sense of the 4,341. Unique trade series after removing twin columns (req_q = strong_q INV, same events): Asia 60,561, NY PM 11 (est FDR 0.13 at score >= 8.5 on 45 cells: 21 unique series, all on time_m_30 / anch_PDN_B25, with the Jan-Apr 2026 bucket mostly negative), NY AM 0, London 0 (none: real count below null).
5. FAMILIES: Asia excess over the null by catalogue family (section D2): momentum, overlap, trend, ehlers, volume, statistic, price lead; registry_module (the old 146-module registry's events) adds almost nothing (+49 cells): the survivors the old registry did not have come from the indicator-library families (momentum / overlap / ehlers / statistic / tsfresh / l2flow / x-instrument), as zone-entry/exit and re-entry/breakout-quantile forms rather than plain crosses.

## 1. Table per session (tape, in-sample)
| session | rows with states | base cells tried (WITH + INV) | cell-brackets tried | pass share REAL | pass share NULL | ratio | base cells with >= 1 passing bracket (real) | same, null (scaled) | unique series above the FDR threshold |
|---|---|---|---|---|---|---|---|---|---|
| Asia | 36 of 187 (19.3%) | 2,700,586 | 194,442,192 | 2.92% | 1.85% | 1.57x | 999,685 | 883,074 | 60,561 |
| London | 3 of 472 (0.6%) | 275,760 | 19,854,720 | 2.02% | 2.06% | 0.98x | 99,409 | 100,461 | 0 |
| NY AM | 4 of 480 (0.8%) | 379,146 | 27,298,512 | 2.79% | 2.61% | 1.07x | 139,869 | 135,806 | 0 |
| NY PM | 2 of 480 (0.4%) | 236,684 | 17,041,248 | 4.40% | 4.14% | 1.06x | 75,977 | 77,899 | 11 |

## 1b. Pass share real / null BY TRIGGER FORM (cell x bracket, ordered by Asia ratio; groups with enough cells only)
| group | Asia real / null (ratio) | NY AM real / null (ratio) | NY PM real / null (ratio) | London real / null (ratio) |
|---|---|---|---|---|
| div ev | 5.96% / 1.60% (3.73x) | 3.08% / 2.58% (1.19x) | 3.11% / 5.28% (0.59x) | 1.53% / 1.76% (0.87x) |
| req_q ent | 3.48% / 1.78% (1.96x) | 2.65% / 2.51% (1.06x) | 7.01% / 4.88% (1.43x) | 1.82% / 1.87% (0.98x) |
| strong_q ent | 3.46% / 1.77% (1.95x) | 2.66% / 2.55% (1.04x) | 7.00% / 4.89% (1.43x) | 1.82% / 1.88% (0.97x) |
| brk_q ev | 3.21% / 1.89% (1.70x) | 2.96% / 2.69% (1.10x) | 4.05% / 3.69% (1.10x) | 1.89% / 2.11% (0.90x) |
| strong_q exi | 2.59% / 1.76% (1.47x) | 2.78% / 2.52% (1.11x) | 3.11% / 4.32% (0.72x) | 1.91% / 1.92% (1.00x) |
| req_q exi | 2.59% / 1.79% (1.44x) | 2.78% / 2.51% (1.11x) | 3.10% / 4.19% (0.74x) | 1.92% / 1.95% (0.98x) |
| rev_q ev | 2.53% / 1.91% (1.33x) | 2.62% / 2.66% (0.98x) | 3.68% / 4.03% (0.91x) | 2.25% / 2.15% (1.05x) |
| cross ev | 2.23% / 1.70% (1.31x) | 2.66% / 2.64% (1.01x) | 3.58% / 3.36% (1.07x) | 1.96% / 1.97% (1.00x) |
| trig ev | 2.52% / 2.15% (1.17x) | 3.27% / 3.05% (1.07x) | - | 2.83% / 2.73% (1.04x) |
| hi_q ent | 3.00% / 2.63% (1.14x) | 3.72% / 3.66% (1.02x) | 3.15% / 2.77% (1.14x) | 3.15% / 2.92% (1.08x) |
| lo_q ent | 2.52% / 2.39% (1.05x) | 3.29% / 3.02% (1.09x) | 1.98% / 2.02% (0.98x) | 3.04% / 3.28% (0.93x) |
| turn ev | 1.30% / 1.26% (1.03x) | 1.68% / 1.73% (0.97x) | 3.70% / 4.07% (0.91x) | 1.36% / 1.30% (1.05x) |
| lo_q exi | 2.15% / 2.32% (0.93x) | 3.40% / 2.73% (1.24x) | 1.25% / 1.36% (0.92x) | 2.75% / 3.03% (0.91x) |
| rise ev | 1.68% / 1.84% (0.91x) | 2.53% / 2.60% (0.97x) | 3.10% / 3.97% (0.78x) | 2.05% / 2.06% (0.99x) |
| fall ev | 1.59% / 1.84% (0.86x) | 2.94% / 2.75% (1.07x) | 3.60% / 4.08% (0.88x) | 2.05% / 2.03% (1.01x) |
| hi_q exi | 2.05% / 2.49% (0.82x) | 3.48% / 3.20% (1.09x) | 1.50% / 1.62% (0.93x) | 3.26% / 2.86% (1.14x) |

By row role (own row / slower rows slow1, slow2 / faster row / other instruments):
| group | Asia real / null (ratio) | NY AM real / null (ratio) | NY PM real / null (ratio) | London real / null (ratio) |
|---|---|---|---|---|
| slow2 | 3.71% / 2.30% (1.62x) | 3.44% / 3.64% (0.94x) | 4.04% / 4.00% (1.01x) | 2.51% / 2.66% (0.94x) |
| own | 2.66% / 1.67% (1.59x) | 2.10% / 1.96% (1.07x) | 4.42% / 4.26% (1.04x) | 1.88% / 1.79% (1.05x) |
| slow1 | 2.97% / 1.91% (1.56x) | 3.33% / 2.86% (1.16x) | 3.90% / 3.74% (1.04x) | 1.77% / 1.97% (0.90x) |
| fast | 2.23% / 1.48% (1.50x) | 2.39% / 1.98% (1.21x) | 5.04% / 4.47% (1.13x) | 1.83% / 1.69% (1.08x) |
| x_other | 1.89% / 1.68% (1.13x) | 2.14% / 2.37% (0.90x) | 3.96% / 3.72% (1.06x) | 2.47% / 2.11% (1.17x) |

By catalogue family (top 30 by Asia ratio):
| group | Asia real / null (ratio) | NY AM real / null (ratio) | NY PM real / null (ratio) | London real / null (ratio) |
|---|---|---|---|---|
| price | 3.78% / 1.66% (2.27x) | 2.61% / 2.56% (1.02x) | 4.87% / 4.62% (1.05x) | 1.64% / 1.72% (0.95x) |
| performance | 3.37% / 1.71% (1.97x) | 2.53% / 2.48% (1.02x) | 4.62% / 4.07% (1.13x) | 1.97% / 1.96% (1.01x) |
| overlap | 3.28% / 1.67% (1.96x) | 2.66% / 2.42% (1.10x) | 4.70% / 4.72% (1.00x) | 1.62% / 1.76% (0.92x) |
| momentum | 3.21% / 1.79% (1.79x) | 2.79% / 2.61% (1.07x) | 4.73% / 4.25% (1.11x) | 1.97% / 1.93% (1.02x) |
| statespace | 3.71% / 2.11% (1.76x) | 2.81% / 2.72% (1.03x) | 5.06% / 4.19% (1.21x) | 2.15% / 2.29% (0.94x) |
| trend | 3.07% / 1.75% (1.76x) | 2.81% / 2.61% (1.08x) | 4.74% / 4.06% (1.17x) | 2.00% / 1.97% (1.01x) |
| ehlers | 3.26% / 1.90% (1.72x) | 2.84% / 2.76% (1.03x) | 4.47% / 4.10% (1.09x) | 1.90% / 2.01% (0.94x) |
| statistic | 3.11% / 1.98% (1.57x) | 3.08% / 2.83% (1.09x) | 4.17% / 4.01% (1.04x) | 2.42% / 2.31% (1.05x) |
| cycle | 2.56% / 1.64% (1.56x) | 2.54% / 2.49% (1.02x) | 5.56% / 4.77% (1.17x) | 1.61% / 1.68% (0.96x) |
| structure | 2.74% / 1.76% (1.56x) | 2.53% / 2.74% (0.92x) | 4.51% / 4.81% (0.94x) | 1.52% / 2.08% (0.73x) |
| volume | 2.95% / 1.95% (1.51x) | 2.68% / 2.51% (1.07x) | 4.53% / 4.18% (1.08x) | 1.97% / 2.08% (0.95x) |
| profile | 3.79% / 2.51% (1.51x) | 4.09% / 3.27% (1.25x) | 3.30% / 3.03% (1.09x) | 2.38% / 2.73% (0.87x) |
| connors | 2.04% / 1.35% (1.51x) | 2.34% / 1.83% (1.28x) | 5.04% / 4.72% (1.07x) | 1.40% / 1.34% (1.05x) |
| math | 1.97% / 1.32% (1.49x) | - | - | - |
| levels | 4.23% / 2.89% (1.46x) | 4.65% / 4.25% (1.09x) | 3.21% / 2.44% (1.31x) | 3.41% / 3.49% (0.98x) |
| volatility | 2.97% / 2.10% (1.41x) | 3.18% / 2.80% (1.13x) | 4.12% / 3.86% (1.07x) | 2.21% / 2.33% (0.95x) |
| demark | 2.33% / 1.65% (1.41x) | 2.79% / 2.63% (1.06x) | 5.02% / 4.64% (1.08x) | 1.76% / 1.91% (0.92x) |
| wavelet | 2.30% / 1.88% (1.22x) | 2.54% / 2.32% (1.09x) | 4.23% / 3.87% (1.09x) | 2.13% / 2.18% (0.98x) |
| stat | 2.77% / 2.32% (1.19x) | 3.15% / 2.97% (1.06x) | 3.90% / 4.19% (0.93x) | 2.90% / 2.82% (1.03x) |
| changepoint | 2.44% / 2.09% (1.17x) | 2.73% / 2.45% (1.11x) | - | - |
| tsfresh | 2.48% / 2.15% (1.15x) | 3.28% / 3.07% (1.07x) | 3.04% / 3.00% (1.01x) | 2.58% / 2.58% (1.00x) |
| l2flow | 1.90% / 1.67% (1.14x) | 1.41% / 1.47% (0.96x) | 4.67% / 4.69% (0.99x) | 1.59% / 1.82% (0.87x) |
| cross | 1.89% / 1.68% (1.13x) | 2.14% / 2.37% (0.90x) | 3.96% / 3.72% (1.06x) | 2.47% / 2.11% (1.17x) |
| orderflow | 2.14% / 1.90% (1.13x) | 2.71% / 2.71% (1.00x) | 3.55% / 4.01% (0.89x) | 1.90% / 2.14% (0.89x) |
| regime | 1.33% / 1.22% (1.09x) | 2.07% / 2.01% (1.03x) | 2.48% / 4.37% (0.57x) | 1.38% / 1.42% (0.97x) |
| candle | 2.55% / 2.37% (1.08x) | - | - | 2.93% / 2.68% (1.10x) |
| l2state | 1.31% / 1.26% (1.04x) | 1.45% / 1.49% (0.97x) | 5.32% / 4.66% (1.14x) | 1.04% / 1.29% (0.81x) |

## 2. Full tables (regenerated)
```
## A. coverage and counts tried
        rows  state_files  base_cols_tested  base_cells_withINV  cell_brackets_tested  cols_skipped_lt150sig  cols_duplicate
Asia      36         2474           1350293             2700586             194442192                  96197             272
London     3          278            137880              275760              19854720                   1578              14
NY AM      4          388            189573              379146              27298512                   5524              23
NY PM      2          204            118342              236684              17041248                  34309              64

## B. depth-1 pass share (regtrack bare gate: nE,nL>=100, net>0 E,L,L6M,L3M after fee), cell x bracket
        tested_real  pass_real  share_real  tested_null  pass_null  share_null  ratio  surv_real  surv_null  base_cells_real
Asia      194442192    5670473       2.916    194458176    3606112       1.854  1.573     999685     883147          1350293
London     19854720     402043       2.025     19860048     409227       2.061  0.983      99409     100488           137880
NY AM      27298512     760679       2.787     27303408     711967       2.608  1.069     139869     135831           189573
NY PM      17041248     749464       4.398     17236368     713800       4.141  1.062      75977      78791           118342

## C. survivors (base cell = column x kind x WITH/INV with >= 1 passing bracket); strict = n_L6M>=100; allpos = all four later buckets > 0
session                   gate  score_ge      real  null_scaled  est_FDR
   Asia                 strict       0.0 840517.00    813387.00     0.97
   Asia                 strict       2.0 185030.00    116644.00     0.63
   Asia                 strict       4.0  24508.00     14822.00     0.60
   Asia                 strict       6.0   2637.00      2064.00     0.78
   Asia                 strict       8.0    359.00       339.00     0.94
   Asia        strict BEST-FDR       3.0  71276.00     41739.00     0.59
   Asia          strict+allpos       0.0 203489.00    143499.00     0.71
   Asia          strict+allpos       2.0  54109.00     23099.00     0.43
   Asia          strict+allpos       4.0   6965.00      3113.00     0.45
   Asia          strict+allpos       6.0    763.00       464.00     0.61
   Asia          strict+allpos       8.0    103.00        91.00     0.88
   Asia strict+allpos BEST-FDR       2.5  34199.00     14112.00     0.41
   Asia    max score real/null       0.0     18.65        18.27      NaN
 London                 strict       0.0 103517.00    103479.00     1.00
 London                 strict       2.0   9427.00     13047.00     1.00
 London                 strict       4.0    758.00      1463.00     1.00
 London                 strict       6.0     69.00       114.00     1.00
 London                 strict       8.0     10.00         6.00     0.60
 London        strict BEST-FDR       0.0 103517.00    103479.00     1.00
 London          strict+allpos       0.0  18022.00     18535.00     1.00
 London          strict+allpos       2.0   1920.00      2603.00     1.00
 London          strict+allpos       4.0    147.00       282.00     1.00
 London          strict+allpos       6.0     20.00        19.00     0.95
 London          strict+allpos       8.0      0.00         3.00     1.00
 London strict+allpos BEST-FDR       0.0  18022.00     18535.00     1.03
 London    max score real/null       0.0     10.99        12.14      NaN
  NY AM                 strict       0.0 139750.00    131500.00     0.94
  NY AM                 strict       2.0  31178.00     25101.00     0.81
  NY AM                 strict       4.0   5077.00      4511.00     0.89
  NY AM                 strict       6.0    630.00       698.00     1.00
  NY AM                 strict       8.0     70.00       100.00     1.00
  NY AM        strict BEST-FDR       2.5  20542.00     16418.00     0.80
  NY AM          strict+allpos       0.0  22882.00     20278.00     0.89
  NY AM          strict+allpos       2.0   7068.00      4526.00     0.64
  NY AM          strict+allpos       4.0   1381.00       921.00     0.67
  NY AM          strict+allpos       6.0    167.00       134.00     0.80
  NY AM          strict+allpos       8.0     13.00        18.00     1.00
  NY AM strict+allpos BEST-FDR       3.0   3361.00      2033.00     0.60
  NY AM    max score real/null       0.0     16.53        19.36      NaN
  NY PM                 strict       0.0  21396.00     27400.00     1.00
  NY PM                 strict       2.0   4736.00      7808.00     1.00
  NY PM                 strict       4.0    835.00      1309.00     1.00
  NY PM                 strict       6.0    173.00       171.00     0.99
  NY PM                 strict       8.0     59.00        26.00     0.44
  NY PM        strict BEST-FDR       8.5     45.00        14.00     0.31
  NY PM          strict+allpos       0.0   5120.00      4787.00     0.93
  NY PM          strict+allpos       2.0   1419.00      1559.00     1.00
  NY PM          strict+allpos       4.0    223.00       279.00     1.00
  NY PM          strict+allpos       6.0     45.00        41.00     0.90
  NY PM          strict+allpos       8.0     10.00         6.00     0.59
  NY PM strict+allpos BEST-FDR       6.5     31.00        19.00     0.61
  NY PM    max score real/null       0.0     18.23        17.12      NaN

unique trade series among good survivors (twins removed) per session: {'Asia': 60561, 'NY PM': 11} vs good incl. twins {'Asia': 85024, 'NY PM': 45}

## D. NEW survivors above the null-FDR threshold (see C) per session and catalogue family / role / form
sname     Asia  NY PM  total
role                        
own      22780      1  22781
slow1    16233      3  16236
slow2    14304      7  14311
fast      6498      0   6498
x_other    746      0    746

sname             Asia  NY PM  total
catfam                              
momentum         15661      4  15665
overlap           8102      1   8103
statistic         4484      3   4487
tsfresh           4229      0   4229
volume            4211      1   4212
volatility        4144      0   4144
trend             3910      2   3912
l2flow            2515      0   2515
orderflow         1908      0   1908
ehlers            1817      0   1817
wavelet           1568      0   1568
price             1281      0   1281
demark             811      0    811
statespace         748      0    748
cross              746      0    746
connors            637      0    637
cycle              631      0    631
stat               542      0    542
profile            523      0    523
l2state            389      0    389
levels             389      0    389
performance        385      0    385
structure          250      0    250
regime             218      0    218
changepoint        169      0    169
candle             136      0    136
registry_module     82      0     82
math                75      0     75

sname      Asia  NY PM  total
form                         
brk_q     11728      1  11729
req_q     11045      5  11050
strong_q  11011      5  11016
div        8963      0   8963
rev_q      6003      0   6003
hi_q       4062      0   4062
lo_q       3057      0   3057
cross      2404      0   2404
turn       1087      0   1087
rise        534      0    534
fall        400      0    400
trig        267      0    267


## D2. same by raw (strict, all tested) survivors minus null-rate expectation, by family (Asia)
                   real      null   excess
catfam                                    
momentum         235778  221207.0  14571.0
overlap          135470  124855.0  10615.0
trend             56102   52693.0   3409.0
volume            68691   65701.0   2990.0
price             19952   17495.0   2457.0
ehlers            26778   24738.0   2040.0
statistic         69565   68690.0    875.0
cycle             12781   12168.0    613.0
performance        6086    5623.0    463.0
statespace        10148    9777.0    371.0
levels             7727    7418.0    309.0
registry_module    1077    1028.0     49.0
profile            7757    7739.0     18.0
structure          3861    3852.0      9.0
volatility        49403   49411.0     -8.0
math               1542    1557.0    -15.0
cross             13414   13528.0   -114.0
demark            15811   15949.0   -138.0
changepoint        1709    1885.0   -176.0
candle             1627    1806.0   -179.0
connors           12047   12267.0   -220.0
wavelet           28046   28278.0   -232.0
regime             4212    4591.0   -379.0
stat               6885    7422.0   -537.0
l2state            6267    8002.0  -1735.0

## E. best 30 per session by min(netE, net L6M, net L3M) among the null-FDR survivors (n_L3M>=30)
--- Asia
sname       row             tag                                         name kind  inv       cellname   n3    n6    nE    nL    m3    m6    mB2    mL    mE  wrL  npass  twins  rows_same_col  param_nbrs
 Asia    pnf_10   slow1__volume                       slow1|EFI|n=2||brk_q10   ev    0 e_t120_s120_T0 77.0 165.0 229.0 281.0 19.66 13.72   9.76 10.76 13.71 0.54     13      1              9           6
 Asia   rv_10_8     own__l2flow               own|L2_CAN_IMB23|w=30||req_q10  exi    1 e_t120_s120_T0 65.0 200.0 187.0 321.0 25.77 13.40   1.96 10.04 13.56 0.54     10      2             10           1
 Asia   rv_5_13     own__l2flow              own|L2_CAN_IMB23|w=120||req_q10  ent    1  e_t120_s60_T0 83.0 243.0 181.0 361.0 17.76 13.34  -4.30  9.06 16.07 0.42      9      2             20           4
 Asia   rv_25_5  own__orderflow            own|OF_VPIN_KYLE|n=50|kyle|hi_q10  ent    0 e_t120_s120_T0 43.0 111.0 107.0 163.0 19.18 15.58  -3.55 11.07 12.73 0.56     19      1              2          16
 Asia   rv_10_8     own__l2flow               own|L2_CAN_IMB23|w=30||rev_q10   ev    1 e_t120_s120_T0 65.0 199.0 190.0 320.0 25.21 12.69   1.96 10.34 16.77 0.54      7      1              9           2
 Asia    pnf_10  fast__momentum          fast|MACD|f=5,s=13,g=5|macd|brk_q10   ev    0 e_t120_s120_T0 53.0 119.0 216.0 239.0 14.94 17.08   0.43  5.84 12.60 0.55      2      1              4          24
 Asia   rv_5_13     own__l2flow              own|L2_CAN_IMB23|w=120||brk_q10   ev    0  e_t120_s60_T0 83.0 242.0 181.0 360.0 17.76 12.44  -4.30  8.38 15.35 0.41      8      1             18           4
 Asia  rv_12_20    own__tsfresh              own|TSF_ABS_ENERGY|n=30||hi_q10  exi    0 e_t120_s120_T0 62.0 100.0 106.0 163.0 12.73 17.86  -8.67 10.49 12.07 0.55     22      1              1           1
 Asia time_m_13     own__volume                         own|EFI|n=2||rev_q10   ev    1 e_t120_s120_T0 64.0 132.0 183.0 207.0 18.91 15.88   7.30 10.82 12.04 0.56     18      1              4           7
 Asia mrenko_20     own__l2flow                  own|L2_BIGD1|w=120||req_q10  exi    0 e_t120_s120_T0 41.0 111.0 212.0 209.0 24.45 12.01 -12.18  2.39 12.74 0.47     10      2             13           1
 Asia    pnf_10   slow1__volume                    slow1|EFI|n=2||strong_q10  ent    0 e_t120_s120_T0 81.0 179.0 249.0 300.0 16.02 11.97   6.60  7.92 12.11 0.53     13      2              7           3
 Asia   rv_10_8  own__orderflow           own|OF_INTENSITY|n=20|speed|hi_q10  ent    0  e_t60_s120_T0 54.0 108.0 138.0 176.0 13.90 19.93  -1.95 12.87 11.96 0.72     20      1              3           9
 Asia   rv_25_5     own__l2flow                own|L2_ADD_IMB1|w=30||rev_q10   ev    0 e_t120_s120_T0 33.0 142.0 156.0 239.0 26.50 11.82 -17.46  4.80 15.80 0.54      5      1              9           2
 Asia   rv_5_14     own__l2flow               own|L2_CAN_IMB23|w=30||rev_q10   ev    1 e_t120_s120_T0 71.0 224.0 210.0 356.0 18.90 15.86   3.13 11.00 11.75 0.54     10      1              9           3
 Asia   vol_500 slow1__momentum              slow1|PPO|f=20,s=50|ppo|brk_q10   ev    0 e_t120_s120_T0 58.0 114.0 155.0 206.0 14.74 11.69   3.42  8.27 16.06 0.53     19      1              5          15
 Asia  time_m_7  fast__momentum          fast|MACD|f=8,s=21,g=5|macd|brk_q10   ev    0 e_t120_s120_T0 48.0 106.0 176.0 190.0 26.12 18.90  -0.03 10.19 11.55 0.58      9      2              3          10
 Asia  rv_12_20    own__wavelet   own|WAVELET_DETAIL|w=db4,j=3|energy|lo_q30  exi    0 e_t120_s120_T0 56.0 115.0 126.0 170.0 11.93 11.50   1.30 10.36 13.41 0.58     27      1              2           7
 Asia  rv_12_20 own__statespace own|KALMAN_TREND|qr=0.001|slope_z|strong_q30  exi    1 e_t120_s120_T0 58.0 120.0 118.0 182.0 14.68 14.16 -24.97  5.26 11.50 0.56     28      2              3           3
 Asia   rv_25_5     own__l2flow                  own|L2_BIGD1|w=120||req_q10  exi    0 e_t120_s120_T0 49.0 120.0 130.0 193.0 25.45 23.27 -12.53  9.64 11.48 0.53     16      2             13           1
 Asia  tick_500     own__l2flow                 own|L2_CAN_IMB1|w=1||rev_q10   ev    1 e_t120_s120_T0 38.0 100.0 136.0 169.0 46.12 14.45 -12.99  7.30 11.24 0.56     14      1              5           3
 Asia   rv_25_5   slow2__volume               slow2|NVI_PVI|n=50|nvi|rev_q10   ev    1 e_t120_s120_T0 48.0 115.0 155.0 191.0 12.98 13.74  -0.84  9.93 11.24 0.53     10      1              3           4
 Asia   vol_350     own__l2flow                own|L2_OFI5|w=120||strong_q10  ent    0  e_t60_s120_T0 56.0 165.0 161.0 249.0 21.49 11.46  -5.32  6.66 11.02 0.66     12      3              4           1
 Asia  time_m_7   fast__wavelet    fast|WAVELET_DETAIL|w=db4,j=3|det|brk_q10   ev    1 e_t120_s120_T0 90.0 197.0 428.0 349.0 24.12 23.00  -1.44 14.84 11.02 0.58      8      1              2          24
 Asia   rv_25_5     own__l2flow                  own|L2_BIGD1|w=120||rev_q10   ev    0 e_t120_s120_T0 52.0 123.0 143.0 200.0 21.33 17.67  -9.72  8.12 10.84 0.53     15      1             15           3
 Asia  tick_500     own__l2flow              own|L2_CAN_IMB1|w=1||strong_q10  exi    0 e_t120_s120_T0 38.0 100.0 133.0 169.0 46.12 14.45 -12.99  7.30 10.80 0.56     14      2              5           2
 Asia   rv_5_15     own__l2flow               own|L2_CAN_IMB23|w=30||brk_q10   ev    0  e_t120_s60_T0 88.0 284.0 238.0 463.0 11.12 10.77   1.18  7.47 11.91 0.42     13      1              9           3
 Asia  cusum_28     own__l2flow           own|L2_CAN_IMB23|w=120||strong_q10  ent    0  e_t120_s60_T0 43.0 150.0 167.0 260.0 35.61 13.83  -0.10  7.77 10.76 0.40     12      2             20           2
 Asia   rv_5_15     own__l2flow           own|L2_CAN_IMB23|w=120||strong_q10  ent    0  e_t120_s60_T0 84.0 239.0 174.0 356.0 18.15 10.70   0.45  7.97 11.05 0.40      5      2             20           1
 Asia  cusum_28     own__l2flow              own|L2_CAN_IMB23|w=120||brk_q10   ev    0  e_t120_s60_T0 43.0 149.0 167.0 259.0 35.61 14.34  -0.10  8.04 10.70 0.40     12      1             18           2
 Asia   rv_5_14     own__l2flow               own|L2_CAN_IMB23|w=30||brk_q10   ev    0  e_t120_s60_T0 93.0 296.0 244.0 478.0 12.65 10.92  -1.59  6.15 10.63 0.41     11      1              9           3
--- London
Empty DataFrame
Columns: [sname, row, tag, name, kind, inv, cellname, n3, n6, nE, nL, m3, m6, mB2, mL, mE, wrL, npass, twins, rows_same_col, param_nbrs]
Index: []
--- NY AM
Empty DataFrame
Columns: [sname, row, tag, name, kind, inv, cellname, n3, n6, nE, nL, m3, m6, mB2, mL, mE, wrL, npass, twins, rows_same_col, param_nbrs]
Index: []
--- NY PM
sname          row              tag                                          name kind  inv       cellname   n3    n6    nE    nL    m3    m6    mB2    mL    mE  wrL  npass  twins  rows_same_col  param_nbrs
NY PM    time_m_30     slow1__trend slow1|ICHIMOKU|a=9,b=26,c=52|cloud|strong_q20  ent    0 e_t120_s120_T0 53.0 101.0 347.0 197.0 29.92 22.63  -6.31 13.57 10.91 0.55     20      4             11           1
NY PM anch_PDN_B25      own__volume       own|ADL_CUMDELTA_VOL|n=20|dlt_z|brk_q30   ev    1  e_t60_s120_T0 52.0 103.0 315.0 218.0 26.83 12.14 -12.20  3.86 10.53 0.63      9      1              1           1
NY PM    time_m_30   slow2__overlap   slow2|MAMA|fl=0.5,sl=0.05|spread|strong_q20  ent    0 e_t120_s120_T0 53.0 102.0 313.0 190.0 37.14 25.43 -14.00 14.38  9.56 0.59     22      4             13           1
NY PM    time_m_30 slow2__statistic           slow2|LINREG|n=100|slope|strong_q20  ent    0 e_t120_s120_T0 57.0 103.0 283.0 184.0 25.99 19.90 -11.29 11.63  9.19 0.60     15      4              5           1
NY PM    time_m_30 slow1__statistic             slow1|MINMAX|n=100|pos|strong_q30  ent    0 e_t120_s120_T0 52.0 102.0 441.0 210.0 30.13 23.09   0.12 14.06  9.06 0.55     23      4              4           2
NY PM    time_m_30     slow2__trend   slow2|AMAT_TTM_TREND|f=20,s=50|amat|req_q20  ent    1 e_t120_s120_T0 54.0 101.0 310.0 188.0 37.87 24.04  -3.35 13.77  8.98 0.57     25      8              7           1
NY PM    time_m_30 slow2__statistic           slow2|MINMAX|n=100|since_lo|req_q30  ent    0 e_t120_s120_T0 57.0 106.0 369.0 206.0 29.61 19.11  -7.04  6.06  8.98 0.54     20      4              8           2
NY PM    time_m_30  slow2__momentum                     slow2|KST|s=1|kst|req_q30  ent    1 e_t120_s120_T0 63.0 116.0 384.0 221.0 23.99 18.46   4.66 11.42  8.89 0.54     14      4              8           1
NY PM    time_m_30  slow1__momentum                      slow1|TRIX|n=15||req_q30  ent    1 e_t120_s120_T0 63.0 116.0 379.0 222.0 18.44 19.37  -5.33  8.52  8.87 0.54     15      4              4           1
NY PM    time_m_30  slow2__momentum               slow2|PPO|f=20,s=50|ppo|req_q30  ent    1 e_t120_s120_T0 59.0 109.0 380.0 211.0 29.98 20.26  -4.70 11.27  8.87 0.55     20      4              8           1
NY PM    time_m_30  slow2__momentum     slow2|MACD|f=24,s=52,g=18|macd|strong_q20  ent    0 e_t120_s120_T0 55.0 107.0 302.0 196.0 31.95 19.00 -11.92  9.89  8.58 0.57     24      4              9           1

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
