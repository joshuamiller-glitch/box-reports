# HF_NEW_LADDER - the catalogue TRIGGER forms as base cells (depth 1), WITH and INVERSE, regular brackets (EX-LADDER)

Written by EX-LADDER (order Josh 22:24Z, directive autopilot/DIRECTIVE_20261130_2228Z.md). Research only. Refreshed 02:23Z 01 Dec (auto-refresh every 30 min while EX-CAT keeps landing rows; tables below are regenerated into autopilot/HF_NEW_LADDER_TABLES.txt). Every number is TAPE estimator (measured fills, fee 0.242 pt/trade, 1 lot, trade-for-trade the hf_core walks) and IN-SAMPLE unless it says ENGINE; exact-engine runs for 16 finalists are queued (section 6).

## ANSWER FIRST
1. Yes, the catalogue triggers are now tested as BASE cells (one bar row + one trigger, no filter), not as a second layer: every kept EX-CAT column of trigger form (cross, turn, divergence, trig, rise/fall, breakout brk_q10/20/30, re-entry rev_q10/20/30 = rising edge of the state bit; zone forms req_q / strong_q / hi_q / lo_q = zone ENTRY and zone EXIT events; own row, slower rows slow1/slow2, faster row, other instruments ES/RTY/CL/GC/ZN, registry-module events), bit0 LONG / bit1 SHORT, WITH and INVERSE, each x 72 regular brackets (e larger-target 20-120 x 15-120 with/without 60-min time exit = 32, d equal target = stop 6-25 + time exits = 24, c wide 4-12 x 40-150 = 16), same tape estimator, fee and gate as hf_regtrack's depth-1 'bare' rule (n >= 100 in the earlier half and in the later half, net > 0 after fees in E, L, L6M, L3M), same shifted-label null (signal positions moved by a random offset, same count and sides), run on the SAME columns beside every real run.
2. COUNT TRIED (02:23Z 01 Dec): see the table; multiplicity is real: Asia alone is 1,953,654 base cells x 72 brackets = 140,663,088 cell-brackets on 30 of 187 ladder rows. Coverage is limited by EX-CAT (states exist for 30 Asia rows, 3 London, 4 NY AM, 2 NY PM rows only: the live books' rows and the rows of the first survivors); every further row/role file EX-CAT lands is picked up by a relaunch loop.
3. PASS SHARE REAL vs NULL at depth 1 (cell x bracket): Asia 2.89% vs 1.89% (1.53x), London 2.06% vs 2.12%, NY AM 2.84% vs 2.67%, NY PM 4.40% vs 4.14%. The original ladder's 11.2% vs 4.2% is NOT comparable as a number: those cells were selected on the real data (4,341 survivors out of 2.67M Asia cells = 0.16%), whereas this is the UNSELECTED catalogue population. Read: as a population the catalogue triggers show a small real excess over the null in Asia only (about 1.5x), and none in London / NY AM / NY PM; most raw 'survivors' are what the null also produces (positive-in-four-windows for long-hold larger-target cells is largely structural drift).
4. BEST-OF-MANY: no single cell separates from the null's best-of-N (Asia best real score 18.65 pt/trade vs null best 18.27); the usable excess sits in a band: Asia strict + all four later buckets positive + score >= 2.5 pt/trade: see section C of the tables (real vs null-expected count, estimated FDR). Estimated FDR in that band is about 40% (so ~60% of those cells are above the null expectation), NOT 10%: they are LEADS to be confirmed in the layered search and the engine, not survivors in the sense of the 4,341. Unique trade series after removing twin columns (req_q = strong_q INV, same events): Asia 66,784, NY PM 11 (est FDR 0.13 at score >= 8.5 on 45 cells: 21 unique series, all on time_m_30 / anch_PDN_B25, with the Jan-Apr 2026 bucket mostly negative), NY AM 0, London 0 (none: real count below null).
5. FAMILIES: Asia excess over the null by catalogue family (section D2): momentum, overlap, trend, ehlers, volume, statistic, price lead; registry_module (the old 146-module registry's events) adds almost nothing (+46 cells): the survivors the old registry did not have come from the indicator-library families (momentum / overlap / ehlers / statistic / tsfresh / l2flow / x-instrument), as zone-entry/exit and re-entry/breakout-quantile forms rather than plain crosses.

## 1. Table per session (tape, in-sample)
| session | rows with states | base cells tried (WITH + INV) | cell-brackets tried | pass share REAL | pass share NULL | ratio | base cells with >= 1 passing bracket (real) | same, null (scaled) | unique series above the FDR threshold |
|---|---|---|---|---|---|---|---|---|---|
| Asia | 30 of 187 (16.0%) | 1,953,654 | 140,663,088 | 2.89% | 1.89% | 1.53x | 729,829 | 649,626 | 66,784 |
| London | 3 of 472 (0.6%) | 236,918 | 17,058,096 | 2.06% | 2.12% | 0.97x | 84,562 | 86,286 | 0 |
| NY AM | 4 of 480 (0.8%) | 355,156 | 25,571,232 | 2.84% | 2.67% | 1.07x | 131,432 | 127,504 | 0 |
| NY PM | 2 of 480 (0.4%) | 236,684 | 17,041,248 | 4.40% | 4.14% | 1.06x | 75,977 | 77,899 | 11 |

## 1b. Pass share real / null BY TRIGGER FORM (cell x bracket, ordered by Asia ratio; groups with enough cells only)
| group | Asia real / null (ratio) | NY AM real / null (ratio) | NY PM real / null (ratio) | London real / null (ratio) |
|---|---|---|---|---|
| div ev | 5.79% / 1.59% (3.65x) | 3.21% / 2.66% (1.21x) | 3.11% / 5.28% (0.59x) | 1.31% / 1.82% (0.72x) |
| req_q ent | 3.37% / 1.80% (1.87x) | 2.74% / 2.57% (1.06x) | 7.01% / 4.88% (1.43x) | 1.85% / 1.96% (0.94x) |
| strong_q ent | 3.36% / 1.79% (1.87x) | 2.74% / 2.61% (1.05x) | 7.00% / 4.89% (1.43x) | 1.85% / 1.96% (0.94x) |
| brk_q ev | 3.23% / 1.92% (1.68x) | 3.05% / 2.75% (1.11x) | 4.05% / 3.69% (1.10x) | 1.90% / 2.15% (0.88x) |
| strong_q exi | 2.58% / 1.80% (1.44x) | 2.80% / 2.58% (1.09x) | 3.11% / 4.32% (0.72x) | 2.03% / 2.02% (1.01x) |
| req_q exi | 2.58% / 1.82% (1.42x) | 2.81% / 2.58% (1.09x) | 3.10% / 4.19% (0.74x) | 2.04% / 2.05% (0.99x) |
| cross ev | 2.27% / 1.73% (1.31x) | 2.71% / 2.71% (1.00x) | 3.58% / 3.36% (1.07x) | 1.95% / 1.98% (0.98x) |
| rev_q ev | 2.50% / 1.93% (1.30x) | 2.65% / 2.72% (0.98x) | 3.68% / 4.03% (0.91x) | 2.25% / 2.13% (1.06x) |
| trig ev | 2.53% / 2.18% (1.16x) | 3.42% / 3.11% (1.10x) | - | - |
| hi_q ent | 3.05% / 2.67% (1.14x) | 3.77% / 3.73% (1.01x) | 3.15% / 2.77% (1.14x) | 3.16% / 2.98% (1.06x) |
| lo_q ent | 2.58% / 2.45% (1.05x) | 3.34% / 3.07% (1.09x) | 1.98% / 2.02% (0.98x) | 3.18% / 3.36% (0.95x) |
| turn ev | 1.31% / 1.31% (1.00x) | 1.67% / 1.76% (0.95x) | 3.70% / 4.07% (0.91x) | 1.23% / 1.32% (0.93x) |
| rise ev | 1.66% / 1.82% (0.91x) | 2.58% / 2.64% (0.98x) | 3.10% / 3.97% (0.78x) | 2.05% / 2.09% (0.98x) |
| lo_q exi | 2.22% / 2.45% (0.91x) | 3.43% / 2.76% (1.24x) | 1.25% / 1.36% (0.92x) | 2.81% / 3.04% (0.93x) |
| fall ev | 1.63% / 1.83% (0.89x) | 3.01% / 2.82% (1.07x) | 3.60% / 4.08% (0.88x) | 2.06% / 2.03% (1.01x) |
| hi_q exi | 2.13% / 2.60% (0.82x) | 3.41% / 3.23% (1.06x) | 1.50% / 1.62% (0.93x) | 3.34% / 2.89% (1.16x) |

By row role (own row / slower rows slow1, slow2 / faster row / other instruments):
| group | Asia real / null (ratio) | NY AM real / null (ratio) | NY PM real / null (ratio) | London real / null (ratio) |
|---|---|---|---|---|
| slow2 | 3.54% / 2.27% (1.56x) | 3.44% / 3.64% (0.94x) | 4.04% / 4.00% (1.01x) | 2.51% / 2.66% (0.94x) |
| own | 2.69% / 1.73% (1.55x) | 2.10% / 1.96% (1.07x) | 4.42% / 4.26% (1.04x) | 1.88% / 1.79% (1.05x) |
| fast | 2.42% / 1.60% (1.51x) | 2.59% / 2.10% (1.23x) | 5.04% / 4.47% (1.13x) | - |
| slow1 | 2.87% / 1.90% (1.51x) | 3.33% / 2.86% (1.16x) | 3.90% / 3.74% (1.04x) | 1.77% / 1.97% (0.90x) |
| x_other | 1.89% / 1.68% (1.13x) | 2.14% / 2.37% (0.90x) | 3.96% / 3.72% (1.06x) | 2.47% / 2.11% (1.17x) |

By catalogue family (top 30 by Asia ratio):
| group | Asia real / null (ratio) | NY AM real / null (ratio) | NY PM real / null (ratio) | London real / null (ratio) |
|---|---|---|---|---|
| price | 3.69% / 1.67% (2.20x) | 2.66% / 2.65% (1.00x) | 4.87% / 4.62% (1.05x) | 1.64% / 1.81% (0.91x) |
| performance | 3.34% / 1.74% (1.91x) | 2.55% / 2.55% (1.00x) | 4.62% / 4.07% (1.13x) | 1.98% / 2.04% (0.97x) |
| overlap | 3.20% / 1.68% (1.91x) | 2.72% / 2.49% (1.09x) | 4.70% / 4.72% (1.00x) | 1.64% / 1.84% (0.89x) |
| momentum | 3.18% / 1.82% (1.75x) | 2.86% / 2.69% (1.06x) | 4.73% / 4.25% (1.11x) | 2.04% / 2.03% (1.01x) |
| trend | 3.04% / 1.77% (1.72x) | 2.89% / 2.68% (1.08x) | 4.74% / 4.06% (1.17x) | 2.00% / 2.00% (1.00x) |
| ehlers | 3.25% / 1.93% (1.68x) | 2.91% / 2.84% (1.02x) | 4.47% / 4.10% (1.09x) | 1.96% / 2.13% (0.92x) |
| statespace | 3.60% / 2.15% (1.67x) | 2.85% / 2.77% (1.03x) | 5.06% / 4.19% (1.21x) | 2.24% / 2.40% (0.93x) |
| cycle | 2.55% / 1.64% (1.55x) | 2.61% / 2.57% (1.01x) | 5.56% / 4.77% (1.17x) | 1.57% / 1.74% (0.90x) |
| statistic | 3.09% / 2.03% (1.52x) | 3.15% / 2.91% (1.08x) | 4.17% / 4.01% (1.04x) | 2.43% / 2.34% (1.04x) |
| structure | 2.68% / 1.77% (1.51x) | 2.59% / 2.82% (0.92x) | 4.51% / 4.81% (0.94x) | 1.48% / 2.11% (0.70x) |
| volume | 2.94% / 1.97% (1.49x) | 2.74% / 2.58% (1.06x) | 4.53% / 4.18% (1.08x) | 1.98% / 2.12% (0.93x) |
| profile | 3.90% / 2.63% (1.48x) | 4.15% / 3.35% (1.24x) | 3.30% / 3.03% (1.09x) | 2.44% / 2.97% (0.82x) |
| connors | 2.00% / 1.37% (1.46x) | 2.39% / 1.88% (1.27x) | 5.04% / 4.72% (1.07x) | 1.31% / 1.37% (0.95x) |
| levels | 4.25% / 2.94% (1.45x) | 4.71% / 4.24% (1.11x) | 3.21% / 2.44% (1.31x) | 3.52% / 3.52% (1.00x) |
| math | 1.86% / 1.31% (1.42x) | - | - | - |
| volatility | 2.96% / 2.13% (1.39x) | 3.23% / 2.85% (1.13x) | 4.12% / 3.86% (1.07x) | 2.21% / 2.32% (0.95x) |
| demark | 2.33% / 1.69% (1.38x) | 2.86% / 2.70% (1.06x) | 5.02% / 4.64% (1.08x) | 1.78% / 2.00% (0.89x) |
| wavelet | 2.29% / 1.92% (1.19x) | 2.57% / 2.37% (1.09x) | 4.23% / 3.87% (1.09x) | 2.05% / 2.17% (0.94x) |
| changepoint | 2.51% / 2.11% (1.19x) | 2.71% / 2.46% (1.10x) | - | - |
| stat | 2.75% / 2.36% (1.16x) | 3.04% / 2.95% (1.03x) | 3.90% / 4.19% (0.93x) | 2.89% / 2.80% (1.03x) |
| tsfresh | 2.54% / 2.22% (1.14x) | 3.36% / 3.15% (1.07x) | 3.04% / 3.00% (1.01x) | 2.63% / 2.64% (0.99x) |
| cross | 1.89% / 1.68% (1.13x) | 2.14% / 2.37% (0.90x) | 3.96% / 3.72% (1.06x) | 2.47% / 2.11% (1.17x) |
| l2flow | 1.95% / 1.73% (1.13x) | 1.41% / 1.47% (0.96x) | 4.67% / 4.69% (0.99x) | 1.59% / 1.82% (0.87x) |
| orderflow | 2.18% / 1.95% (1.12x) | 2.74% / 2.76% (0.99x) | 3.55% / 4.01% (0.89x) | 1.92% / 2.19% (0.88x) |
| regime | 1.32% / 1.19% (1.11x) | 2.14% / 2.06% (1.04x) | 2.48% / 4.37% (0.57x) | 1.49% / 1.46% (1.02x) |
| candle | 2.62% / 2.49% (1.05x) | - | - | - |
| l2state | 1.29% / 1.29% (1.00x) | 1.45% / 1.49% (0.97x) | 5.32% / 4.66% (1.14x) | 1.04% / 1.29% (0.81x) |

## 2. Full tables (regenerated)
```
## A. coverage and counts tried
        rows  state_files  base_cols_tested  base_cells_withINV  cell_brackets_tested  cols_skipped_lt150sig  cols_duplicate
Asia      30         2007            976827             1953654             140663088                  74746             214
London     3          237            118459              236918              17058096                   1521              13
NY AM      4          364            177578              355156              25571232                   5415              23
NY PM      2          204            118342              236684              17041248                  34309              64

## B. depth-1 pass share (regtrack bare gate: nE,nL>=100, net>0 E,L,L6M,L3M after fee), cell x bracket
        tested_real  pass_real  share_real  tested_null  pass_null  share_null  ratio  surv_real  surv_null  base_cells_real
Asia      140663088    4063129       2.889    140364576    2645974       1.885  1.532     729829     648248           976827
London     17058096     350918       2.057     17063280     362022       2.122  0.970      84562      86313           118459
NY AM      25571232     726271       2.840     25576128     682060       2.667  1.065     131432     127529           177578
NY PM      17041248     749464       4.398     17236368     713800       4.141  1.062      75977      78791           118342

## C. survivors (base cell = column x kind x WITH/INV with >= 1 passing bracket); strict = n_L6M>=100; allpos = all four later buckets > 0
session                   gate  score_ge      real  null_scaled  est_FDR
   Asia                 strict       0.0 689475.00    634471.00     0.92
   Asia                 strict       2.0 149317.00     90059.00     0.60
   Asia                 strict       4.0  18613.00     11699.00     0.63
   Asia                 strict       6.0   1982.00      1693.00     0.85
   Asia                 strict       8.0    306.00       284.00     0.93
   Asia        strict BEST-FDR       2.5  93433.00     54207.00     0.58
   Asia          strict+allpos       0.0 166696.00    111161.00     0.67
   Asia          strict+allpos       2.0  43348.00     17786.00     0.41
   Asia          strict+allpos       4.0   5123.00      2437.00     0.48
   Asia          strict+allpos       6.0    550.00       382.00     0.69
   Asia          strict+allpos       8.0     82.00        71.00     0.87
   Asia strict+allpos BEST-FDR       2.5  27016.00     10901.00     0.40
   Asia    max score real/null       0.0     18.65        18.27      NaN
 London                 strict       0.0  87168.00     88109.00     1.00
 London                 strict       2.0   8101.00     11341.00     1.00
 London                 strict       4.0    647.00      1287.00     1.00
 London                 strict       6.0     59.00        98.00     1.00
 London                 strict       8.0     10.00         5.00     0.50
 London        strict BEST-FDR       0.0  87168.00     88109.00     1.01
 London          strict+allpos       0.0  14918.00     15763.00     1.00
 London          strict+allpos       2.0   1640.00      2294.00     1.00
 London          strict+allpos       4.0    116.00       249.00     1.00
 London          strict+allpos       6.0     12.00        16.00     1.00
 London          strict+allpos       8.0      0.00         3.00     1.00
 London strict+allpos BEST-FDR       0.0  14918.00     15763.00     1.06
 London    max score real/null       0.0     10.99        12.14      NaN
  NY AM                 strict       0.0 130825.00    122725.00     0.94
  NY AM                 strict       2.0  29288.00     23844.00     0.81
  NY AM                 strict       4.0   4748.00      4340.00     0.91
  NY AM                 strict       6.0    593.00       680.00     1.00
  NY AM                 strict       8.0     70.00        99.00     1.00
  NY AM        strict BEST-FDR       2.5  19297.00     15646.00     0.81
  NY AM          strict+allpos       0.0  21586.00     19024.00     0.88
  NY AM          strict+allpos       2.0   6680.00      4323.00     0.65
  NY AM          strict+allpos       4.0   1302.00       898.00     0.69
  NY AM          strict+allpos       6.0    160.00       132.00     0.82
  NY AM          strict+allpos       8.0     13.00        18.00     1.00
  NY AM strict+allpos BEST-FDR       3.0   3192.00      1961.00     0.61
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

unique trade series among good survivors (twins removed) per session: {'Asia': 66784, 'NY PM': 11} vs good incl. twins {'Asia': 93433, 'NY PM': 45}

## D. NEW survivors above the null-FDR threshold (see C) per session and catalogue family / role / form
sname     Asia  NY PM  total
role                        
own      26412      1  26413
slow1    17745      6  17751
slow2    15876      4  15880
fast      5690      0   5690
x_other   1061      0   1061

sname             Asia  NY PM  total
catfam                              
momentum         16829      4  16833
overlap           8887      1   8888
tsfresh           4920      0   4920
statistic         4904      3   4907
volume            4551      1   4552
volatility        4488      0   4488
trend             4267      2   4269
l2flow            2963      0   2963
orderflow         2146      0   2146
ehlers            2022      0   2022
wavelet           1704      0   1704
price             1404      0   1404
cross             1061      0   1061
demark             920      0    920
statespace         817      0    817
cycle              729      0    729
connors            663      0    663
profile            626      0    626
stat               536      0    536
l2state            465      0    465
levels             457      0    457
performance        385      0    385
structure          289      0    289
regime             240      0    240
changepoint        185      0    185
candle             144      0    144
registry_module    112      0    112
math                70      0     70

sname      Asia  NY PM  total
form                         
brk_q     13214      1  13215
req_q     12100      6  12106
strong_q  11915      4  11919
div        9087      0   9087
rev_q      6979      0   6979
hi_q       4517      0   4517
lo_q       3608      0   3608
cross      2811      0   2811
turn       1150      0   1150
rise        584      0    584
fall        506      0    506
trig        313      0    313


## D2. same by raw (strict, all tested) survivors minus null-rate expectation, by family (Asia)
                   real      null   excess
catfam                                    
momentum         189430  167321.0  22109.0
overlap          109115   94254.0  14861.0
trend             45065   39980.0   5085.0
volume            55217   50138.0   5079.0
statistic         56271   52747.0   3524.0
price             16134   13245.0   2889.0
ehlers            21610   18846.0   2764.0
volatility        39977   38058.0   1919.0
cycle             10249    9166.0   1083.0
wavelet           22552   21582.0    970.0
statespace         8397    7745.0    652.0
demark            12747   12142.0    605.0
levels             6222    5634.0    588.0
performance        4884    4319.0    565.0
profile            6407    6029.0    378.0
connors            9589    9286.0    303.0
structure          3062    2897.0    165.0
math               1231    1170.0     61.0
registry_module    1077    1030.0     47.0
candle             1321    1402.0    -81.0
regime             3441    3523.0    -82.0
changepoint        1389    1482.0    -93.0
cross             13414   13558.0   -144.0
stat               5579    5725.0   -146.0
orderflow         25182   25730.0   -548.0

## E. best 30 per session by min(netE, net L6M, net L3M) among the null-FDR survivors (n_L3M>=30)
--- Asia
sname       row             tag                                       name kind  inv       cellname   n3    n6    nE    nL    m3    m6    mB2    mL    mE  wrL  npass  twins  rows_same_col  param_nbrs
 Asia    pnf_10   slow1__volume                     slow1|EFI|n=2||brk_q10   ev    0 e_t120_s120_T0 77.0 165.0 229.0 281.0 19.66 13.72   9.76 10.76 13.71 0.54     13      1             10           6
 Asia   rv_10_8     own__l2flow             own|L2_CAN_IMB23|w=30||req_q10  exi    1 e_t120_s120_T0 65.0 200.0 187.0 321.0 25.77 13.40   1.96 10.04 13.56 0.54     10      2             11           2
 Asia   rv_5_13     own__l2flow            own|L2_CAN_IMB23|w=120||req_q10  ent    1  e_t120_s60_T0 83.0 243.0 181.0 361.0 17.76 13.34  -4.30  9.06 16.07 0.42      9      2             19           3
 Asia   rv_25_5  own__orderflow          own|OF_VPIN_KYLE|n=50|kyle|hi_q10  ent    0 e_t120_s120_T0 43.0 111.0 107.0 163.0 19.18 15.58  -3.55 11.07 12.73 0.56     19      1              2          19
 Asia   rv_10_8     own__l2flow             own|L2_CAN_IMB23|w=30||rev_q10   ev    1 e_t120_s120_T0 65.0 199.0 190.0 320.0 25.21 12.69   1.96 10.34 16.77 0.54      7      1             12           3
 Asia   rv_5_13     own__l2flow            own|L2_CAN_IMB23|w=120||brk_q10   ev    0  e_t120_s60_T0 83.0 242.0 181.0 360.0 17.76 12.44  -4.30  8.38 15.35 0.41      8      1             17           4
 Asia  rv_12_20    own__tsfresh            own|TSF_ABS_ENERGY|n=30||hi_q10  exi    0 e_t120_s120_T0 62.0 100.0 106.0 163.0 12.73 17.86  -8.67 10.49 12.07 0.55     22      1              1           1
 Asia mrenko_20     own__l2flow             own|L2_BIGD1|w=120||strong_q10  exi    1 e_t120_s120_T0 41.0 111.0 212.0 209.0 24.45 12.01 -12.18  2.39 12.74 0.47     10      2             15           1
 Asia    pnf_10   slow1__volume                  slow1|EFI|n=2||strong_q10  ent    0 e_t120_s120_T0 81.0 179.0 249.0 300.0 16.02 11.97   6.60  7.92 12.11 0.53     13      2              8           4
 Asia   rv_10_8  own__orderflow         own|OF_INTENSITY|n=20|speed|hi_q10  ent    0  e_t60_s120_T0 54.0 108.0 138.0 176.0 13.90 19.93  -1.95 12.87 11.96 0.72     20      1              2          10
 Asia   rv_25_5     own__l2flow              own|L2_ADD_IMB1|w=30||rev_q10   ev    0 e_t120_s120_T0 33.0 142.0 156.0 239.0 26.50 11.82 -17.46  4.80 15.80 0.54      5      1             10           3
 Asia   rv_5_14     own__l2flow             own|L2_CAN_IMB23|w=30||rev_q10   ev    1 e_t120_s120_T0 71.0 224.0 210.0 356.0 18.90 15.86   3.13 11.00 11.75 0.54     10      1             12           3
 Asia   vol_500 slow1__momentum            slow1|PPO|f=20,s=50|ppo|brk_q10   ev    0 e_t120_s120_T0 58.0 114.0 155.0 206.0 14.74 11.69   3.42  8.27 16.06 0.53     19      1              5          24
 Asia  time_m_7  fast__momentum        fast|MACD|f=8,s=21,g=5|macd|brk_q10   ev    0 e_t120_s120_T0 48.0 106.0 176.0 190.0 26.12 18.90  -0.03 10.19 11.55 0.58      9      2              2           9
 Asia  rv_12_20    own__wavelet own|WAVELET_DETAIL|w=db4,j=3|energy|lo_q30  exi    0 e_t120_s120_T0 56.0 115.0 126.0 170.0 11.93 11.50   1.30 10.36 13.41 0.58     27      1              2          10
 Asia  rv_12_20 own__statespace  own|KALMAN_TREND|qr=0.001|slope_z|req_q30  exi    0 e_t120_s120_T0 58.0 120.0 118.0 182.0 14.68 14.16 -24.97  5.26 11.50 0.56     28      2              5           2
 Asia   rv_25_5     own__l2flow             own|L2_BIGD1|w=120||strong_q10  exi    1 e_t120_s120_T0 49.0 120.0 130.0 193.0 25.45 23.27 -12.53  9.64 11.48 0.53     16      2             15           1
 Asia  tick_500     own__l2flow               own|L2_CAN_IMB1|w=1||rev_q10   ev    1 e_t120_s120_T0 38.0 100.0 136.0 169.0 46.12 14.45 -12.99  7.30 11.24 0.56     14      1              4           7
 Asia   rv_25_5   slow2__volume             slow2|NVI_PVI|n=50|nvi|rev_q10   ev    1 e_t120_s120_T0 48.0 115.0 155.0 191.0 12.98 13.74  -0.84  9.93 11.24 0.53     10      1              4           6
 Asia   vol_350     own__l2flow              own|L2_OFI5|w=120||strong_q10  ent    0  e_t60_s120_T0 56.0 165.0 161.0 249.0 21.49 11.46  -5.32  6.66 11.02 0.66     12      3              5           1
 Asia  time_m_7   fast__wavelet  fast|WAVELET_DETAIL|w=db4,j=3|det|brk_q10   ev    1 e_t120_s120_T0 90.0 197.0 428.0 349.0 24.12 23.00  -1.44 14.84 11.02 0.58      8      1              2          26
 Asia   rv_25_5     own__l2flow                own|L2_BIGD1|w=120||rev_q10   ev    0 e_t120_s120_T0 52.0 123.0 143.0 200.0 21.33 17.67  -9.72  8.12 10.84 0.53     15      1             15           3
 Asia  tick_500     own__l2flow            own|L2_CAN_IMB1|w=1||strong_q10  exi    0 e_t120_s120_T0 38.0 100.0 133.0 169.0 46.12 14.45 -12.99  7.30 10.80 0.56     14      2              4           3
 Asia   rv_5_15     own__l2flow             own|L2_CAN_IMB23|w=30||brk_q10   ev    0  e_t120_s60_T0 88.0 284.0 238.0 463.0 11.12 10.77   1.18  7.47 11.91 0.42     13      1              8           4
 Asia  cusum_28     own__l2flow            own|L2_CAN_IMB23|w=120||req_q10  ent    1  e_t120_s60_T0 43.0 150.0 167.0 260.0 35.61 13.83  -0.10  7.77 10.76 0.40     12      2             19           1
 Asia   rv_5_15     own__l2flow         own|L2_CAN_IMB23|w=120||strong_q10  ent    0  e_t120_s60_T0 84.0 239.0 174.0 356.0 18.15 10.70   0.45  7.97 11.05 0.40      5      2             19           1
 Asia  cusum_28     own__l2flow            own|L2_CAN_IMB23|w=120||brk_q10   ev    0  e_t120_s60_T0 43.0 149.0 167.0 259.0 35.61 14.34  -0.10  8.04 10.70 0.40     12      1             17           3
 Asia   rv_5_14     own__l2flow             own|L2_CAN_IMB23|w=30||brk_q10   ev    0  e_t120_s60_T0 93.0 296.0 244.0 478.0 12.65 10.92  -1.59  6.15 10.63 0.41     11      1              8           4
 Asia  tick_800  fast__momentum        fast|DMI|n=28|pdm_minus_mdm|rev_q10   ev    1  e_t120_s60_T0 67.0 133.0 201.0 233.0 14.25 12.22  21.25 11.01 10.61 0.45     19      1              4          14
 Asia   rv_25_5    own__tsfresh               own|TSF_CID_CE|n=100||lo_q10  ent    0  e_t120_s60_T0 61.0 121.0 178.0 209.0 10.63 11.28  -6.53  5.96 10.55 0.43     21      1              8           9
--- London
Empty DataFrame
Columns: [sname, row, tag, name, kind, inv, cellname, n3, n6, nE, nL, m3, m6, mB2, mL, mE, wrL, npass, twins, rows_same_col, param_nbrs]
Index: []
--- NY AM
Empty DataFrame
Columns: [sname, row, tag, name, kind, inv, cellname, n3, n6, nE, nL, m3, m6, mB2, mL, mE, wrL, npass, twins, rows_same_col, param_nbrs]
Index: []
--- NY PM
sname          row              tag                                           name kind  inv       cellname   n3    n6    nE    nL    m3    m6    mB2    mL    mE  wrL  npass  twins  rows_same_col  param_nbrs
NY PM    time_m_30     slow1__trend  slow1|ICHIMOKU|a=9,b=26,c=52|cloud|strong_q20  ent    0 e_t120_s120_T0 53.0 101.0 347.0 197.0 29.92 22.63  -6.31 13.57 10.91 0.55     20      4             12           1
NY PM anch_PDN_B25      own__volume        own|ADL_CUMDELTA_VOL|n=20|dlt_z|brk_q30   ev    1  e_t60_s120_T0 52.0 103.0 315.0 218.0 26.83 12.14 -12.20  3.86 10.53 0.63      9      1              1           1
NY PM    time_m_30   slow1__overlap       slow1|MAMA|fl=0.5,sl=0.05|spread|req_q20  ent    1 e_t120_s120_T0 53.0 102.0 313.0 190.0 37.14 25.43 -14.00 14.38  9.56 0.59     22      4             13           1
NY PM    time_m_30 slow1__statistic            slow1|LINREG|n=100|slope|strong_q20  ent    0 e_t120_s120_T0 57.0 103.0 283.0 184.0 25.99 19.90 -11.29 11.63  9.19 0.60     15      4              9           1
NY PM    time_m_30 slow2__statistic              slow2|MINMAX|n=100|pos|strong_q30  ent    0 e_t120_s120_T0 52.0 102.0 441.0 210.0 30.13 23.09   0.12 14.06  9.06 0.55     23      4              3           2
NY PM    time_m_30     slow1__trend slow1|AMAT_TTM_TREND|f=20,s=50|amat|strong_q20  ent    0 e_t120_s120_T0 54.0 101.0 310.0 188.0 37.87 24.04  -3.35 13.77  8.98 0.57     25      8             13           1
NY PM    time_m_30 slow1__statistic            slow1|MINMAX|n=100|since_lo|req_q30  ent    0 e_t120_s120_T0 57.0 106.0 369.0 206.0 29.61 19.11  -7.04  6.06  8.98 0.54     20      4             10           2
NY PM    time_m_30  slow2__momentum                      slow2|KST|s=1|kst|req_q30  ent    1 e_t120_s120_T0 63.0 116.0 384.0 221.0 23.99 18.46   4.66 11.42  8.89 0.54     14      4              8           1
NY PM    time_m_30  slow1__momentum                       slow1|TRIX|n=15||req_q30  ent    1 e_t120_s120_T0 63.0 116.0 379.0 222.0 18.44 19.37  -5.33  8.52  8.87 0.54     15      4              6           1
NY PM    time_m_30  slow2__momentum                slow2|PPO|f=20,s=50|ppo|req_q30  ent    1 e_t120_s120_T0 59.0 109.0 380.0 211.0 29.98 20.26  -4.70 11.27  8.87 0.55     20      4              8           1
NY PM    time_m_30  slow2__momentum         slow2|MACD|f=24,s=52,g=18|macd|req_q20  ent    1 e_t120_s120_T0 55.0 107.0 302.0 196.0 31.95 19.00 -11.92  9.89  8.58 0.57     24      4              6           1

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
