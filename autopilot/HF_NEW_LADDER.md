# HF_NEW_LADDER - the catalogue TRIGGER forms as base cells (depth 1), WITH and INVERSE, regular brackets (EX-LADDER)

Written by EX-LADDER (order Josh 22:24Z, directive autopilot/DIRECTIVE_20261130_2228Z.md). Research only. Refreshed 00:14Z 01 Dec (auto-refresh every 30 min while EX-CAT keeps landing rows; tables below are regenerated into autopilot/HF_NEW_LADDER_TABLES.txt). Every number is TAPE estimator (measured fills, fee 0.242 pt/trade, 1 lot, trade-for-trade the hf_core walks) and IN-SAMPLE unless it says ENGINE; exact-engine runs for 16 finalists are queued (section 6).

## ANSWER FIRST
1. Yes, the catalogue triggers are now tested as BASE cells (one bar row + one trigger, no filter), not as a second layer: every kept EX-CAT column of trigger form (cross, turn, divergence, trig, rise/fall, breakout brk_q10/20/30, re-entry rev_q10/20/30 = rising edge of the state bit; zone forms req_q / strong_q / hi_q / lo_q = zone ENTRY and zone EXIT events; own row, slower rows slow1/slow2, faster row, other instruments ES/RTY/CL/GC/ZN, registry-module events), bit0 LONG / bit1 SHORT, WITH and INVERSE, each x 72 regular brackets (e larger-target 20-120 x 15-120 with/without 60-min time exit = 32, d equal target = stop 6-25 + time exits = 24, c wide 4-12 x 40-150 = 16), same tape estimator, fee and gate as hf_regtrack's depth-1 'bare' rule (n >= 100 in the earlier half and in the later half, net > 0 after fees in E, L, L6M, L3M), same shifted-label null (signal positions moved by a random offset, same count and sides), run on the SAME columns beside every real run.
2. COUNT TRIED (00:14Z 01 Dec): see the table; multiplicity is real: Asia alone is 1,038,484 base cells x 72 brackets = 74,770,848 cell-brackets on 22 of 187 ladder rows. Coverage is limited by EX-CAT (states exist for 22 Asia rows, 3 London, 4 NY AM, 2 NY PM rows only: the live books' rows and the rows of the first survivors); every further row/role file EX-CAT lands is picked up by a relaunch loop.
3. PASS SHARE REAL vs NULL at depth 1 (cell x bracket): Asia 3.07% vs 1.93% (1.59x), London 2.16% vs 2.22%, NY AM 2.98% vs 2.80%, NY PM 4.16% vs 3.88%. The original ladder's 11.2% vs 4.2% is NOT comparable as a number: those cells were selected on the real data (4,341 survivors out of 2.67M Asia cells = 0.16%), whereas this is the UNSELECTED catalogue population. Read: as a population the catalogue triggers show a small real excess over the null in Asia only (about 1.5x), and none in London / NY AM / NY PM; most raw 'survivors' are what the null also produces (positive-in-four-windows for long-hold larger-target cells is largely structural drift).
4. BEST-OF-MANY: no single cell separates from the null's best-of-N (Asia best real score 18.65 pt/trade vs null best 18.27); the usable excess sits in a band: Asia strict + all four later buckets positive + score >= 2.5 pt/trade: see section C of the tables (real vs null-expected count, estimated FDR). Estimated FDR in that band is about 40% (so ~60% of those cells are above the null expectation), NOT 10%: they are LEADS to be confirmed in the layered search and the engine, not survivors in the sense of the 4,341. Unique trade series after removing twin columns (req_q = strong_q INV, same events): Asia 29,128, NY PM 21 (est FDR 0.13 at score >= 8.5 on 45 cells: 21 unique series, all on time_m_30 / anch_PDN_B25, with the Jan-Apr 2026 bucket mostly negative), NY AM 0, London 0 (none: real count below null).
5. FAMILIES: Asia excess over the null by catalogue family (section D2): momentum, overlap, trend, ehlers, volume, statistic, price lead; registry_module (the old 146-module registry's events) adds almost nothing (+51 cells): the survivors the old registry did not have come from the indicator-library families (momentum / overlap / ehlers / statistic / tsfresh / l2flow / x-instrument), as zone-entry/exit and re-entry/breakout-quantile forms rather than plain crosses.

## 1. Table per session (tape, in-sample)
| session | rows with states | base cells tried (WITH + INV) | cell-brackets tried | pass share REAL | pass share NULL | ratio | base cells with >= 1 passing bracket (real) | same, null (scaled) | unique series above the FDR threshold |
|---|---|---|---|---|---|---|---|---|---|
| Asia | 22 of 187 (11.8%) | 1,038,484 | 74,770,848 | 3.07% | 1.93% | 1.59x | 394,262 | 347,913 | 29,128 |
| London | 3 of 472 (0.6%) | 169,536 | 12,206,592 | 2.16% | 2.22% | 0.97x | 61,427 | 62,169 | 0 |
| NY AM | 4 of 480 (0.8%) | 306,366 | 22,058,352 | 2.98% | 2.80% | 1.06x | 114,417 | 110,889 | 0 |
| NY PM | 2 of 480 (0.4%) | 143,270 | 10,315,440 | 4.16% | 3.88% | 1.07x | 44,260 | 44,947 | 21 |

## 1b. Pass share real / null BY TRIGGER FORM (cell x bracket, ordered by Asia ratio; groups with enough cells only)
| group | Asia real / null (ratio) | NY AM real / null (ratio) | NY PM real / null (ratio) | London real / null (ratio) |
|---|---|---|---|---|
| div ev | 6.94% / 1.70% (4.09x) | 3.58% / 2.84% (1.26x) | 2.66% / 4.95% (0.54x) | 1.40% / 1.93% (0.73x) |
| req_q ent | 3.58% / 1.83% (1.96x) | 2.86% / 2.71% (1.06x) | 6.48% / 4.59% (1.41x) | 1.92% / 2.05% (0.94x) |
| strong_q ent | 3.57% / 1.83% (1.95x) | 2.86% / 2.75% (1.04x) | 6.47% / 4.57% (1.42x) | 1.91% / 2.05% (0.93x) |
| brk_q ev | 3.40% / 1.99% (1.71x) | 3.25% / 2.89% (1.12x) | 3.80% / 3.43% (1.11x) | 1.99% / 2.24% (0.89x) |
| strong_q exi | 2.70% / 1.87% (1.44x) | 2.94% / 2.74% (1.07x) | 3.14% / 4.20% (0.75x) | 2.18% / 2.10% (1.04x) |
| req_q exi | 2.69% / 1.91% (1.41x) | 2.94% / 2.73% (1.08x) | 3.14% / 4.03% (0.78x) | 2.18% / 2.13% (1.02x) |
| cross ev | 2.43% / 1.81% (1.34x) | 2.84% / 2.83% (1.01x) | 3.32% / 3.07% (1.08x) | 2.11% / 2.09% (1.01x) |
| rev_q ev | 2.64% / 2.02% (1.31x) | 2.76% / 2.86% (0.96x) | 3.66% / 3.76% (0.97x) | 2.39% / 2.25% (1.06x) |
| trig ev | 2.49% / 1.99% (1.25x) | - | - | - |
| hi_q ent | 3.16% / 2.72% (1.16x) | 3.90% / 3.81% (1.02x) | 2.72% / 2.36% (1.15x) | 3.20% / 3.07% (1.04x) |
| lo_q ent | 2.84% / 2.54% (1.12x) | 3.43% / 3.13% (1.09x) | 1.81% / 1.82% (0.99x) | 3.18% / 3.44% (0.92x) |
| turn ev | 1.32% / 1.21% (1.09x) | 1.75% / 1.82% (0.96x) | 3.54% / 3.90% (0.91x) | 1.34% / 1.36% (0.98x) |
| rise ev | 1.75% / 1.79% (0.98x) | 2.71% / 2.77% (0.98x) | 3.06% / 3.87% (0.79x) | 2.12% / 2.28% (0.93x) |
| fall ev | 1.63% / 1.72% (0.94x) | 3.17% / 2.92% (1.08x) | 3.48% / 3.68% (0.95x) | 2.03% / 2.24% (0.90x) |
| lo_q exi | 2.22% / 2.38% (0.93x) | 3.48% / 2.79% (1.25x) | 1.25% / 1.24% (1.01x) | 2.87% / 3.09% (0.93x) |
| hi_q exi | 2.12% / 2.53% (0.84x) | 3.42% / 3.26% (1.05x) | 1.41% / 1.43% (0.98x) | 3.29% / 2.90% (1.13x) |

By row role (own row / slower rows slow1, slow2 / faster row / other instruments):
| group | Asia real / null (ratio) | NY AM real / null (ratio) | NY PM real / null (ratio) | London real / null (ratio) |
|---|---|---|---|---|
| slow2 | 4.19% / 2.50% (1.67x) | 3.44% / 3.64% (0.94x) | 3.74% / 3.61% (1.03x) | 2.72% / 2.91% (0.94x) |
| slow1 | 3.63% / 2.22% (1.64x) | 3.33% / 2.86% (1.16x) | 3.58% / 3.36% (1.07x) | 1.96% / 2.18% (0.90x) |
| own | 2.76% / 1.75% (1.58x) | 2.19% / 2.03% (1.08x) | 4.19% / 4.02% (1.04x) | 1.93% / 1.80% (1.07x) |
| fast | 2.33% / 1.52% (1.53x) | 2.98% / 2.46% (1.21x) | 4.82% / 4.32% (1.11x) | - |
| x_other | 1.89% / 1.68% (1.13x) | - | - | - |

By catalogue family (top 30 by Asia ratio):
| group | Asia real / null (ratio) | NY AM real / null (ratio) | NY PM real / null (ratio) | London real / null (ratio) |
|---|---|---|---|---|
| price | 4.16% / 1.82% (2.28x) | 2.65% / 2.74% (0.96x) | 4.63% / 4.37% (1.06x) | 1.78% / 1.88% (0.95x) |
| overlap | 3.58% / 1.78% (2.01x) | 2.74% / 2.56% (1.07x) | 4.43% / 4.38% (1.01x) | 1.75% / 1.92% (0.91x) |
| performance | 3.50% / 1.81% (1.93x) | 2.59% / 2.65% (0.97x) | 4.32% / 3.96% (1.09x) | 1.93% / 2.06% (0.93x) |
| momentum | 3.48% / 1.92% (1.81x) | 2.92% / 2.77% (1.05x) | 4.46% / 4.00% (1.11x) | 2.16% / 2.12% (1.02x) |
| trend | 3.24% / 1.83% (1.78x) | 2.93% / 2.75% (1.06x) | 4.52% / 3.81% (1.18x) | 2.14% / 2.06% (1.04x) |
| ehlers | 3.52% / 2.02% (1.75x) | 2.97% / 2.92% (1.02x) | 4.18% / 3.87% (1.08x) | 2.09% / 2.26% (0.93x) |
| statespace | 3.86% / 2.24% (1.72x) | 2.87% / 2.85% (1.01x) | 4.73% / 3.98% (1.19x) | 2.40% / 2.49% (0.96x) |
| connors | 2.23% / 1.34% (1.66x) | 2.44% / 1.92% (1.27x) | 4.97% / 4.54% (1.09x) | 1.36% / 1.41% (0.97x) |
| structure | 2.83% / 1.75% (1.61x) | 2.63% / 2.85% (0.92x) | 4.38% / 4.53% (0.97x) | 1.54% / 2.23% (0.69x) |
| profile | 4.13% / 2.60% (1.59x) | 4.26% / 3.43% (1.24x) | 3.02% / 2.88% (1.05x) | 2.48% / 3.12% (0.80x) |
| statistic | 3.37% / 2.13% (1.58x) | 3.25% / 3.00% (1.08x) | 3.84% / 3.73% (1.03x) | 2.52% / 2.42% (1.04x) |
| levels | 4.61% / 2.92% (1.58x) | 4.79% / 4.29% (1.12x) | 2.84% / 2.30% (1.24x) | 3.73% / 3.60% (1.04x) |
| volume | 3.20% / 2.03% (1.57x) | 2.79% / 2.66% (1.05x) | 4.31% / 4.00% (1.08x) | 2.07% / 2.19% (0.94x) |
| cycle | 2.69% / 1.71% (1.57x) | 2.64% / 2.67% (0.99x) | 5.30% / 4.38% (1.21x) | 1.65% / 1.83% (0.90x) |
| demark | 2.49% / 1.70% (1.47x) | 2.88% / 2.78% (1.04x) | 4.89% / 4.59% (1.06x) | 1.90% / 2.07% (0.92x) |
| volatility | 3.12% / 2.16% (1.45x) | 3.30% / 2.91% (1.13x) | 3.80% / 3.51% (1.08x) | 2.22% / 2.34% (0.95x) |
| wavelet | 2.36% / 1.91% (1.24x) | 2.60% / 2.42% (1.07x) | 4.02% / 3.70% (1.09x) | 2.04% / 2.19% (0.93x) |
| orderflow | 2.32% / 1.94% (1.20x) | 2.79% / 2.82% (0.99x) | 3.60% / 3.87% (0.93x) | 1.98% / 2.28% (0.87x) |
| tsfresh | 2.72% / 2.29% (1.19x) | 3.48% / 3.23% (1.08x) | 2.86% / 2.77% (1.03x) | 2.73% / 2.75% (0.99x) |
| stat | 2.72% / 2.34% (1.16x) | 3.09% / 2.98% (1.04x) | 3.69% / 4.01% (0.92x) | 2.93% / 2.86% (1.02x) |
| l2flow | 1.81% / 1.60% (1.13x) | - | - | - |
| cross | 1.89% / 1.68% (1.13x) | - | - | - |
| regime | 1.44% / 1.29% (1.12x) | 2.22% / 2.16% (1.03x) | - | 1.45% / 1.56% (0.93x) |
| l2state | 1.16% / 1.12% (1.04x) | - | - | - |

## 2. Full tables (regenerated)
```
## A. coverage and counts tried
        rows  state_files  base_cols_tested  base_cells_withINV  cell_brackets_tested  cols_skipped_lt150sig  cols_duplicate
Asia      22         1071            519242             1038484              74770848                  15443              54
London     3          168             84768              169536              12206592                   1211               9
NY AM      4          312            153183              306366              22058352                   5193              23
NY PM      2          190             71635              143270              10315440                  25819              37

## B. depth-1 pass share (regtrack bare gate: nE,nL>=100, net>0 E,L,L6M,L3M after fee), cell x bracket
        tested_real  pass_real  share_real  tested_null  pass_null  share_null  ratio  surv_real  surv_null  base_cells_real
Asia       74770848    2298245       3.074     74940048    1448194       1.932  1.591     394262     348701           519242
London     12206592     264014       2.163     12210336     271075       2.220  0.974      61427      62189            84768
NY AM      22058352     657084       2.979     22063248     618174       2.802  1.063     114417     110914           153183
NY PM      10315440     428976       4.159     10408896     404364       3.885  1.070      44260      45355            71635

## C. survivors (base cell = column x kind x WITH/INV with >= 1 passing bracket); strict = n_L6M>=100; allpos = all four later buckets > 0
session                   gate  score_ge      real  null_scaled  est_FDR
   Asia                 strict       0.0 389948.00    346192.00     0.89
   Asia                 strict       2.0  88515.00     47901.00     0.54
   Asia                 strict       4.0  11844.00      6416.00     0.54
   Asia                 strict       6.0   1360.00      1034.00     0.76
   Asia                 strict       8.0    211.00       215.00     1.00
   Asia        strict BEST-FDR       3.0  34328.00     17289.00     0.50
   Asia          strict+allpos       0.0  91137.00     61137.00     0.67
   Asia          strict+allpos       2.0  24901.00      9383.00     0.38
   Asia          strict+allpos       4.0   3255.00      1323.00     0.41
   Asia          strict+allpos       6.0    401.00       227.00     0.57
   Asia          strict+allpos       8.0     60.00        47.00     0.78
   Asia strict+allpos BEST-FDR       2.5  15915.00      5698.00     0.36
   Asia    max score real/null       0.0     18.65        18.27      NaN
 London                 strict       0.0  63396.00     63010.00     0.99
 London                 strict       2.0   5531.00      8198.00     1.00
 London                 strict       4.0    410.00       934.00     1.00
 London                 strict       6.0     39.00        75.00     1.00
 London                 strict       8.0      7.00         4.00     0.57
 London        strict BEST-FDR       0.0  63396.00     63010.00     0.99
 London          strict+allpos       0.0  10810.00     11261.00     1.00
 London          strict+allpos       2.0   1102.00      1653.00     1.00
 London          strict+allpos       4.0     76.00       181.00     1.00
 London          strict+allpos       6.0     12.00        14.00     1.00
 London          strict+allpos       8.0      0.00         2.00     1.00
 London strict+allpos BEST-FDR       0.0  10810.00     11261.00     1.04
 London    max score real/null       0.0     10.55        12.14      NaN
  NY AM                 strict       0.0 113452.00    105402.00     0.93
  NY AM                 strict       2.0  25195.00     21126.00     0.84
  NY AM                 strict       4.0   3960.00      3964.00     1.00
  NY AM                 strict       6.0    494.00       633.00     1.00
  NY AM                 strict       8.0     63.00        94.00     1.00
  NY AM        strict BEST-FDR       2.0  25195.00     21126.00     0.84
  NY AM          strict+allpos       0.0  18330.00     16395.00     0.89
  NY AM          strict+allpos       2.0   5593.00      3816.00     0.68
  NY AM          strict+allpos       4.0   1087.00       814.00     0.75
  NY AM          strict+allpos       6.0    138.00       123.00     0.89
  NY AM          strict+allpos       8.0     12.00        18.00     1.00
  NY AM strict+allpos BEST-FDR       3.0   2669.00      1751.00     0.66
  NY AM    max score real/null       0.0     16.53        19.36      NaN
  NY PM                 strict       0.0  19061.00     18114.00     0.95
  NY PM                 strict       2.0   4144.00      3974.00     0.96
  NY PM                 strict       4.0    746.00       612.00     0.82
  NY PM                 strict       6.0    147.00        83.00     0.57
  NY PM                 strict       8.0     57.00         8.00     0.14
  NY PM        strict BEST-FDR       8.5     45.00         6.00     0.13
  NY PM          strict+allpos       0.0   4746.00      3139.00     0.66
  NY PM          strict+allpos       2.0   1317.00       777.00     0.59
  NY PM          strict+allpos       4.0    206.00       134.00     0.65
  NY PM          strict+allpos       6.0     36.00        19.00     0.52
  NY PM          strict+allpos       8.0      8.00         3.00     0.37
  NY PM strict+allpos BEST-FDR       6.0     36.00        19.00     0.52
  NY PM    max score real/null       0.0     18.23        17.12      NaN

unique trade series among good survivors (twins removed) per session: {'Asia': 29128, 'NY PM': 21} vs good incl. twins {'Asia': 40732, 'NY PM': 73}

## D. NEW survivors above the null-FDR threshold (see C) per session and catalogue family / role / form
sname     Asia  NY PM  total
role                        
own      12721      7  12728
slow1     7219      8   7227
slow2     4390      6   4396
fast      4052      0   4052
x_other    746      0    746

sname            Asia  NY PM  total
catfam                             
momentum         7070      8   7078
overlap          3981      1   3982
tsfresh          2071      0   2071
statistic        2026      5   2031
volume           1931      2   1933
volatility       1862      1   1863
trend            1790      3   1793
l2flow           1615      0   1615
orderflow         939      0    939
ehlers            837      0    837
cross             746      0    746
wavelet           689      1    690
price             626      0    626
demark            417      0    417
statespace        395      0    395
connors           327      0    327
profile           268      0    268
cycle             247      0    247
l2state           243      0    243
stat              210      0    210
levels            178      0    178
performance       163      0    163
structure         109      0    109
regime            104      0    104
registry_module    82      0     82
changepoint        80      0     80
candle             80      0     80
math               42      0     42

sname     Asia  NY PM  total
form                        
brk_q     5631      1   5632
strong_q  5414      9   5423
req_q     5227      9   5236
div       4285      0   4285
rev_q     2988      0   2988
hi_q      1910      0   1910
lo_q      1401      0   1401
cross     1181      0   1181
turn       428      2    430
rise       265      0    265
fall       215      0    215
trig       183      0    183


## D2. same by raw (strict, all tested) survivors minus null-rate expectation, by family (Asia)
                   real     null   excess
catfam                                   
momentum         101933  87969.0  13964.0
overlap           59425  49955.0   9470.0
volume            29501  26062.0   3439.0
trend             24145  20794.0   3351.0
statistic         30198  27412.0   2786.0
ehlers            11966  10162.0   1804.0
volatility        21452  19710.0   1742.0
price              8806   7147.0   1659.0
wavelet           11976  10912.0   1064.0
tsfresh           36111  35141.0    970.0
cycle              5645   4922.0    723.0
l2flow            21374  20742.0    632.0
orderflow         13703  13090.0    613.0
demark             7022   6421.0    601.0
connors            5361   4849.0    512.0
statespace         4936   4507.0    429.0
performance        2622   2261.0    361.0
profile            3379   3054.0    325.0
levels             3243   2934.0    309.0
structure          1635   1448.0    187.0
math                706    617.0     89.0
regime             1967   1898.0     69.0
registry_module    1077   1026.0     51.0
candle              722    711.0     11.0
changepoint         795    810.0    -15.0

## E. best 30 per session by min(netE, net L6M, net L3M) among the null-FDR survivors (n_L3M>=30)
--- Asia
sname      row             tag                                         name kind  inv       cellname    n3    n6    nE    nL    m3    m6    mB2    mL    mE  wrL  npass  twins  rows_same_col  param_nbrs
 Asia  rv_10_8     own__l2flow            own|L2_CAN_IMB23|w=30||strong_q10  exi    0 e_t120_s120_T0  65.0 200.0 187.0 321.0 25.77 13.40   1.96 10.04 13.56 0.54     10      2              9           1
 Asia  rv_5_13     own__l2flow              own|L2_CAN_IMB23|w=120||req_q10  ent    1  e_t120_s60_T0  83.0 243.0 181.0 361.0 17.76 13.34  -4.30  9.06 16.07 0.42      9      2             14           3
 Asia  rv_25_5  own__orderflow            own|OF_VPIN_KYLE|n=50|kyle|hi_q10  ent    0 e_t120_s120_T0  43.0 111.0 107.0 163.0 19.18 15.58  -3.55 11.07 12.73 0.56     19      1              2          16
 Asia  rv_10_8     own__l2flow               own|L2_CAN_IMB23|w=30||rev_q10   ev    1 e_t120_s120_T0  65.0 199.0 190.0 320.0 25.21 12.69   1.96 10.34 16.77 0.54      7      1              8           2
 Asia  rv_5_13     own__l2flow              own|L2_CAN_IMB23|w=120||brk_q10   ev    0  e_t120_s60_T0  83.0 242.0 181.0 360.0 17.76 12.44  -4.30  8.38 15.35 0.41      8      1             13           4
 Asia rv_12_20    own__tsfresh              own|TSF_ABS_ENERGY|n=30||hi_q10  exi    0 e_t120_s120_T0  62.0 100.0 106.0 163.0 12.73 17.86  -8.67 10.49 12.07 0.55     22      1              1           1
 Asia  rv_10_8  own__orderflow           own|OF_INTENSITY|n=20|speed|hi_q10  ent    0  e_t60_s120_T0  54.0 108.0 138.0 176.0 13.90 19.93  -1.95 12.87 11.96 0.72     20      1              2           9
 Asia  rv_25_5     own__l2flow                own|L2_ADD_IMB1|w=30||rev_q10   ev    0 e_t120_s120_T0  33.0 142.0 156.0 239.0 26.50 11.82 -17.46  4.80 15.80 0.54      5      1              7           2
 Asia  rv_5_14     own__l2flow               own|L2_CAN_IMB23|w=30||rev_q10   ev    1 e_t120_s120_T0  71.0 224.0 210.0 356.0 18.90 15.86   3.13 11.00 11.75 0.54     10      1              8           3
 Asia time_m_7  fast__momentum          fast|MACD|f=8,s=21,g=5|macd|brk_q10   ev    0 e_t120_s120_T0  48.0 106.0 176.0 190.0 26.12 18.90  -0.03 10.19 11.55 0.58      9      2              2           7
 Asia rv_12_20    own__wavelet   own|WAVELET_DETAIL|w=db4,j=3|energy|lo_q30  exi    0 e_t120_s120_T0  56.0 115.0 126.0 170.0 11.93 11.50   1.30 10.36 13.41 0.58     27      1              2           7
 Asia rv_12_20 own__statespace own|KALMAN_TREND|qr=0.001|slope_z|strong_q30  exi    1 e_t120_s120_T0  58.0 120.0 118.0 182.0 14.68 14.16 -24.97  5.26 11.50 0.56     28      2              1           4
 Asia  rv_25_5     own__l2flow               own|L2_BIGD1|w=120||strong_q10  exi    1 e_t120_s120_T0  49.0 120.0 130.0 193.0 25.45 23.27 -12.53  9.64 11.48 0.53     16      2              9           1
 Asia  rv_25_5   slow2__volume               slow2|NVI_PVI|n=50|nvi|rev_q10   ev    1 e_t120_s120_T0  48.0 115.0 155.0 191.0 12.98 13.74  -0.84  9.93 11.24 0.53     10      1              2           4
 Asia  vol_350     own__l2flow                own|L2_OFI5|w=120||strong_q10  ent    0  e_t60_s120_T0  56.0 165.0 161.0 249.0 21.49 11.46  -5.32  6.66 11.02 0.66     12      3              3           1
 Asia time_m_7   fast__wavelet    fast|WAVELET_DETAIL|w=db4,j=3|det|brk_q10   ev    1 e_t120_s120_T0  90.0 197.0 428.0 349.0 24.12 23.00  -1.44 14.84 11.02 0.58      8      1              2          22
 Asia  rv_25_5     own__l2flow                  own|L2_BIGD1|w=120||rev_q10   ev    0 e_t120_s120_T0  52.0 123.0 143.0 200.0 21.33 17.67  -9.72  8.12 10.84 0.53     15      1             10           3
 Asia  rv_5_15     own__l2flow               own|L2_CAN_IMB23|w=30||brk_q10   ev    0  e_t120_s60_T0  88.0 284.0 238.0 463.0 11.12 10.77   1.18  7.47 11.91 0.42     13      1              7           3
 Asia  rv_5_15     own__l2flow           own|L2_CAN_IMB23|w=120||strong_q10  ent    0  e_t120_s60_T0  84.0 239.0 174.0 356.0 18.15 10.70   0.45  7.97 11.05 0.40      5      2             14           2
 Asia  rv_5_14     own__l2flow               own|L2_CAN_IMB23|w=30||brk_q10   ev    0  e_t120_s60_T0  93.0 296.0 244.0 478.0 12.65 10.92  -1.59  6.15 10.63 0.41     11      1              7           3
 Asia tick_800  fast__momentum          fast|DMI|n=28|pdm_minus_mdm|rev_q10   ev    1  e_t120_s60_T0  67.0 133.0 201.0 233.0 14.25 12.22  21.25 11.01 10.61 0.45     19      1              3           8
 Asia  rv_25_5    own__tsfresh                 own|TSF_CID_CE|n=100||lo_q10  ent    0  e_t120_s60_T0  61.0 121.0 178.0 209.0 10.63 11.28  -6.53  5.96 10.55 0.43     21      1              2           8
 Asia  rv_5_15     own__l2flow               own|L2_CAN_IMB23|w=30||rev_q10   ev    1 e_t120_s120_T0  69.0 217.0 204.0 346.0 10.46 10.66   4.49  9.21 14.76 0.54     12      1              8           3
 Asia  rv_5_15     own__l2flow              own|L2_CAN_IMB23|w=120||brk_q10   ev    0  e_t120_s60_T0  84.0 239.0 173.0 355.0 18.15 10.70  -0.07  7.88 10.42 0.40      5      1             13           3
 Asia  vol_750   slow1__volume                      slow1|PVT|n=20||brk_q10   ev    0  e_t60_s120_T0  57.0 117.0 143.0 198.0 13.66 10.39   3.60  6.93 12.40 0.67     11      1              1           6
 Asia tick_800     own__l2flow                 own|L2_ADD_IMB1|w=1||req_q10  ent    0 e_t120_s120_T0  33.0 126.0 197.0 210.0 35.94 18.92   4.40 10.19 10.38 0.52     19      2              2           2
 Asia  rv_10_8    x_RTY__cross         x_RTY|X_COINT_RESID_Z|n=800||brk_q20   ev    0  e_t120_s60_T0  43.0 112.0 111.0 185.0 15.22 22.49 -16.55  8.04 10.35 0.45      3      1              1           5
 Asia rv_12_20     own__volume                own|NVI_PVI|n=255|nvi|req_q20  exi    0  e_t120_s30_T0  72.0 159.0 149.0 240.0 11.78 10.53   3.44  8.52 10.33 0.30     20      2              1           2
 Asia  vol_750   slow1__volume                      slow1|PVT|n=20||brk_q20   ev    0 e_t120_s120_T0 110.0 226.0 351.0 373.0 10.45 10.28 -16.15  4.57 10.49 0.55     17      1              4           6
 Asia tick_800    fast__volume                        fast|EFI|n=2||brk_q10   ev    0 e_t120_s120_T0 113.0 217.0 313.0 356.0 15.33 14.14  10.89 12.54 10.26 0.58      8      1              3          13
--- London
Empty DataFrame
Columns: [sname, row, tag, name, kind, inv, cellname, n3, n6, nE, nL, m3, m6, mB2, mL, mE, wrL, npass, twins, rows_same_col, param_nbrs]
Index: []
--- NY AM
Empty DataFrame
Columns: [sname, row, tag, name, kind, inv, cellname, n3, n6, nE, nL, m3, m6, mB2, mL, mE, wrL, npass, twins, rows_same_col, param_nbrs]
Index: []
--- NY PM
sname          row               tag                                                name kind  inv       cellname   n3    n6    nE    nL    m3    m6    mB2    mL    mE  wrL  npass  twins  rows_same_col  param_nbrs
NY PM    time_m_30      slow1__trend          slow1|ICHIMOKU|a=9,b=26,c=52|cloud|req_q20  ent    1 e_t120_s120_T0 53.0 101.0 347.0 197.0 29.92 22.63  -6.31 13.57 10.91 0.55     20      4              5           1
NY PM anch_PDN_B25       own__volume             own|ADL_CUMDELTA_VOL|n=20|dlt_z|brk_q30   ev    1  e_t60_s120_T0 52.0 103.0 315.0 218.0 26.83 12.14 -12.20  3.86 10.53 0.63      9      1              1           1
NY PM    time_m_30    slow1__overlap            slow1|MAMA|fl=0.5,sl=0.05|spread|req_q20  ent    1 e_t120_s120_T0 53.0 102.0 313.0 190.0 37.14 25.43 -14.00 14.38  9.56 0.59     22      4              4           1
NY PM    time_m_30  slow2__statistic                 slow2|LINREG|n=100|slope|strong_q20  ent    0 e_t120_s120_T0 57.0 103.0 283.0 184.0 25.99 19.90 -11.29 11.63  9.19 0.60     15      4              3           1
NY PM    time_m_30  slow1__statistic                      slow1|MINMAX|n=100|pos|req_q30  ent    1 e_t120_s120_T0 52.0 102.0 441.0 210.0 30.13 23.09   0.12 14.06  9.06 0.55     23      4              3           1
NY PM    time_m_30      slow2__trend      slow2|AMAT_TTM_TREND|f=20,s=50|amat|strong_q20  ent    0 e_t120_s120_T0 54.0 101.0 310.0 188.0 37.87 24.04  -3.35 13.77  8.98 0.57     25      8              5           1
NY PM    time_m_30  slow2__statistic                 slow2|MINMAX|n=100|since_lo|req_q30  ent    0 e_t120_s120_T0 57.0 106.0 369.0 206.0 29.61 19.11  -7.04  6.06  8.98 0.54     20      4              4           1
NY PM    time_m_30   slow2__momentum                        slow2|KST|s=1|kst|strong_q30  ent    0 e_t120_s120_T0 63.0 116.0 384.0 221.0 23.99 18.46   4.66 11.42  8.89 0.54     14      4              2           1
NY PM    time_m_30   slow1__momentum                         slow1|TRIX|n=15||strong_q30  ent    0 e_t120_s120_T0 63.0 116.0 379.0 222.0 18.44 19.37  -5.33  8.52  8.87 0.54     15      4              3           1
NY PM    time_m_30   slow2__momentum                  slow2|PPO|f=20,s=50|ppo|strong_q30  ent    0 e_t120_s120_T0 59.0 109.0 380.0 211.0 29.98 20.26  -4.70 11.27  8.87 0.55     20      4              4           1
NY PM    time_m_30   slow1__momentum           slow1|MACD|f=24,s=52,g=18|macd|strong_q20  ent    0 e_t120_s120_T0 55.0 107.0 302.0 196.0 31.95 19.00 -11.92  9.89  8.58 0.57     24      4              7           1
NY PM    time_m_30     own__momentum                       own|PPO|f=20,s=50|ppo|req_q30  ent    1 e_t120_s120_T0 62.0 113.0 426.0 226.0 24.56 20.42   1.27 12.60  7.82 0.54     22      2              4           1
NY PM    time_m_30   slow1__momentum                        slow1|AROON|n=25|osc|req_q30  ent    0 e_t120_s120_T0 59.0 110.0 418.0 224.0 17.71  9.88   2.40  6.38  7.57 0.53     13      4              1           1
NY PM    time_m_30 slow1__volatility slow1|SQUEEZE_TTM|n=14,bb=2.0,kc=1.5|mom|strong_q10  ent    0 e_t120_s120_T0 53.0 102.0 312.0 198.0 10.52  7.48   7.99  6.63  7.18 0.52     20      4              3           1
NY PM    time_m_30        own__trend           own|AMAT_TTM_TREND|f=20,s=50|amat|req_q20  ent    1 e_t120_s120_T0 59.0 110.0 351.0 210.0 29.15 22.46   2.56 15.61  6.82 0.56     21      4              8           1
NY PM anch_PDN_B25      own__wavelet            own|WAVELET_DETAIL|w=db4,j=1|det|req_q30  exi    1   e_t60_s60_T0 52.0 106.0 339.0 230.0  6.96  7.48  10.38  7.55  6.52 0.57     12      2              1           1
NY PM    time_m_30   slow1__momentum                slow1|ERI_ELDER|n=13|bull|strong_q10  ent    0 e_t120_s120_T0 56.0 115.0 400.0 221.0  7.80  6.78   1.84  7.11  6.37 0.53     23      4              5           1
NY PM    time_m_30  slow2__statistic                     slow2|LINREG|n=14|slope|req_q10  ent    1  e_t40_s120_T0 57.0 104.0 333.0 205.0 12.19 11.22  10.31  9.62  6.23 0.75     18      4              1           1
NY PM    time_m_30     own__momentum                own|WAVETREND|c=14,a=30|wt_diff|turn   ev    0 e_t120_s120_T0 64.0 116.0 549.0 230.0  7.17  6.22  12.85  7.50  6.36 0.52      4      1              1           1
NY PM    time_m_30    own__statistic                  own|CORREL_BETA|n=50|corr_vol|turn   ev    0 e_t120_s120_T0 79.0 146.0 631.0 291.0 11.83  6.92  11.65  7.33  6.21 0.51     15      1              1           1
NY PM    time_m_30       own__volume                            own|EOM|n=14||strong_q10  ent    0  e_t40_s120_T0 50.0 100.0 299.0 201.0 10.37  6.26  12.97  8.30  6.09 0.74     12      2              5           1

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
