# HF_NEW_LADDER - the catalogue TRIGGER forms as base cells (depth 1), WITH and INVERSE, regular brackets (EX-LADDER)

Written by EX-LADDER (order Josh 22:24Z, directive autopilot/DIRECTIVE_20261130_2228Z.md). Research only. Refreshed 23:08Z 30 Nov (auto-refresh every 30 min while EX-CAT keeps landing rows; tables below are regenerated into autopilot/HF_NEW_LADDER_TABLES.txt). Every number is TAPE estimator (measured fills, fee 0.242 pt/trade, 1 lot, trade-for-trade the hf_core walks) and IN-SAMPLE unless it says ENGINE; exact-engine runs for 16 finalists are queued (section 6).

## ANSWER FIRST
1. Yes, the catalogue triggers are now tested as BASE cells (one bar row + one trigger, no filter), not as a second layer: every kept EX-CAT column of trigger form (cross, turn, divergence, trig, rise/fall, breakout brk_q10/20/30, re-entry rev_q10/20/30 = rising edge of the state bit; zone forms req_q / strong_q / hi_q / lo_q = zone ENTRY and zone EXIT events; own row, slower rows slow1/slow2, faster row, other instruments ES/RTY/CL/GC/ZN, registry-module events), bit0 LONG / bit1 SHORT, WITH and INVERSE, each x 72 regular brackets (e larger-target 20-120 x 15-120 with/without 60-min time exit = 32, d equal target = stop 6-25 + time exits = 24, c wide 4-12 x 40-150 = 16), same tape estimator, fee and gate as hf_regtrack's depth-1 'bare' rule (n >= 100 in the earlier half and in the later half, net > 0 after fees in E, L, L6M, L3M), same shifted-label null (signal positions moved by a random offset, same count and sides), run on the SAME columns beside every real run.
2. COUNT TRIED (23:08Z 30 Nov): see the table; multiplicity is real: Asia alone is 779,442 base cells x 72 brackets = 56,119,824 cell-brackets on 19 of 187 ladder rows. Coverage is limited by EX-CAT (states exist for 19 Asia rows, 3 London, 4 NY AM, 2 NY PM rows only: the live books' rows and the rows of the first survivors); every further row/role file EX-CAT lands is picked up by a relaunch loop.
3. PASS SHARE REAL vs NULL at depth 1 (cell x bracket): Asia 3.11% vs 2.03% (1.53x), London 2.32% vs 2.38%, NY AM 2.99% vs 2.87%, NY PM 4.16% vs 3.88%. The original ladder's 11.2% vs 4.2% is NOT comparable as a number: those cells were selected on the real data (4,341 survivors out of 2.67M Asia cells = 0.16%), whereas this is the UNSELECTED catalogue population. Read: as a population the catalogue triggers show a small real excess over the null in Asia only (about 1.5x), and none in London / NY AM / NY PM; most raw 'survivors' are what the null also produces (positive-in-four-windows for long-hold larger-target cells is largely structural drift).
4. BEST-OF-MANY: no single cell separates from the null's best-of-N (Asia best real score 18.65 pt/trade vs null best n/a); the usable excess sits in a band: Asia strict + all four later buckets positive + score >= 2.5 pt/trade: see section C of the tables (real vs null-expected count, estimated FDR). Estimated FDR in that band is about 40% (so ~60% of those cells are above the null expectation), NOT 10%: they are LEADS to be confirmed in the layered search and the engine, not survivors in the sense of the 4,341. Unique trade series after removing twin columns (req_q = strong_q INV, same events): Asia 30,752, NY PM 21 (est FDR 0.13 at score >= 8.5 on 45 cells: 21 unique series, all on time_m_30 / anch_PDN_B25, with the Jan-Apr 2026 bucket mostly negative), NY AM 0, London 0 (none: real count below null).
5. FAMILIES: Asia excess over the null by catalogue family (section D2): momentum, overlap, trend, ehlers, volume, statistic, price lead; registry_module (the old 146-module registry's events) adds almost nothing (+see D2): the survivors the old registry did not have come from the indicator-library families (momentum / overlap / ehlers / statistic / tsfresh / l2flow / x-instrument), as zone-entry/exit and re-entry/breakout-quantile forms rather than plain crosses.

## 1. Table per session (tape, in-sample)
| session | rows with states | base cells tried (WITH + INV) | cell-brackets tried | pass share REAL | pass share NULL | ratio | base cells with >= 1 passing bracket (real) | same, null (scaled) | unique series above the FDR threshold |
|---|---|---|---|---|---|---|---|---|---|
| Asia | 19 of 187 (10.2%) | 779,442 | 56,119,824 | 3.11% | 2.03% | 1.53x | 295,429 | 263,877 | 30,752 |
| London | 3 of 472 (0.6%) | 90,718 | 6,531,696 | 2.32% | 2.38% | 0.97x | 33,929 | 34,240 | 0 |
| NY AM | 4 of 480 (0.8%) | 230,286 | 16,580,592 | 2.99% | 2.87% | 1.04x | 85,136 | 82,959 | 0 |
| NY PM | 2 of 480 (0.4%) | 143,270 | 10,315,440 | 4.16% | 3.88% | 1.07x | 44,260 | 44,947 | 21 |

## 2. Full tables (regenerated)
```
## A. coverage and counts tried
        rows  state_files  base_cols_tested  base_cells_withINV  cell_brackets_tested  cols_skipped_lt150sig  cols_duplicate
Asia      19          813            389721              779442              56119824                  13068              43
London     3           92             45359               90718               6531696                    726               3
NY AM      4          237            115143              230286              16580592                   4459              23
NY PM      2          190             71635              143270              10315440                  25819              37

## B. depth-1 pass share (regtrack bare gate: nE,nL>=100, net>0 E,L,L6M,L3M after fee), cell x bracket
        tested_real  pass_real  share_real  tested_null  pass_null  share_null  ratio  surv_real  surv_null  base_cells_real
Asia       56119824    1743754       3.107     56271744    1140993       2.028  1.532     295429     264592           389721
London      6531696     151728       2.323      6532272     155709       2.384  0.975      33929      34244            45359
NY AM      16580592     495336       2.987     16583904     476260       2.872  1.040      85136      82976           115143
NY PM      10315440     428976       4.159     10408896     404364       3.885  1.070      44260      45355            71635

## C. survivors (base cell = column x kind x WITH/INV with >= 1 passing bracket); strict = n_L6M>=100; allpos = all four later buckets > 0
session                   gate  score_ge      real  null_scaled  est_FDR
   Asia                 strict       0.0 291085.00    261647.00     0.90
   Asia                 strict       2.0  67043.00     38763.00     0.58
   Asia                 strict       4.0   8917.00      5687.00     0.64
   Asia                 strict       6.0    975.00       985.00     1.00
   Asia                 strict       8.0    154.00       208.00     1.00
   Asia        strict BEST-FDR       2.5  42761.00     23775.00     0.56
   Asia          strict+allpos       0.0  65182.00     45501.00     0.70
   Asia          strict+allpos       2.0  18262.00      7573.00     0.41
   Asia          strict+allpos       4.0   2413.00      1161.00     0.48
   Asia          strict+allpos       6.0    296.00       214.00     0.72
   Asia          strict+allpos       8.0     46.00        44.00     0.95
   Asia strict+allpos BEST-FDR       2.5  11810.00      4713.00     0.40
   Asia    max score real/null       0.0     18.65        18.27      NaN
 London                 strict       0.0  34955.00     34517.00     0.99
 London                 strict       2.0   3208.00      4862.00     1.00
 London                 strict       4.0    234.00       608.00     1.00
 London                 strict       6.0     24.00        54.00     1.00
 London                 strict       8.0      4.00         3.00     0.75
 London        strict BEST-FDR       0.0  34955.00     34517.00     0.99
 London          strict+allpos       0.0   5602.00      5995.00     1.00
 London          strict+allpos       2.0    573.00       974.00     1.00
 London          strict+allpos       4.0     44.00       121.00     1.00
 London          strict+allpos       6.0      8.00         9.00     1.00
 London          strict+allpos       8.0      0.00         1.00     1.00
 London strict+allpos BEST-FDR       0.0   5602.00      5995.00     1.07
 London    max score real/null       0.0     10.55        12.14      NaN
  NY AM                 strict       0.0  82754.00     76089.00     0.92
  NY AM                 strict       2.0  18603.00     15674.00     0.84
  NY AM                 strict       4.0   2935.00      3110.00     1.00
  NY AM                 strict       6.0    351.00       507.00     1.00
  NY AM                 strict       8.0     54.00        77.00     1.00
  NY AM        strict BEST-FDR       2.0  18603.00     15674.00     0.84
  NY AM          strict+allpos       0.0  13031.00     12078.00     0.93
  NY AM          strict+allpos       2.0   3852.00      2887.00     0.75
  NY AM          strict+allpos       4.0    762.00       650.00     0.85
  NY AM          strict+allpos       6.0     91.00       100.00     1.00
  NY AM          strict+allpos       8.0     11.00        15.00     1.00
  NY AM strict+allpos BEST-FDR       2.5   2703.00      1980.00     0.73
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

unique trade series among good survivors (twins removed) per session: {'Asia': 30752, 'NY PM': 21} vs good incl. twins {'Asia': 42761, 'NY PM': 73}

## D. NEW survivors above the null-FDR threshold (see C) per session and catalogue family / role / form
sname     Asia  NY PM  total
role                        
own      14900      7  14907
slow1     7894      4   7898
slow2     4054     10   4064
fast      2843      0   2843
x_other   1061      0   1061

sname            Asia  NY PM  total
catfam                             
momentum         7146      8   7154
overlap          4168      1   4169
tsfresh          2353      0   2353
statistic        2070      5   2075
volatility       1966      1   1967
volume           1926      2   1928
l2flow           1848      0   1848
trend            1806      3   1809
cross            1061      0   1061
orderflow        1034      0   1034
ehlers            861      0    861
wavelet           752      1    753
price             666      0    666
demark            413      0    413
statespace        402      0    402
connors           356      0    356
l2state           290      0    290
cycle             285      0    285
profile           282      0    282
stat              227      0    227
levels            171      0    171
performance       148      0    148
structure         122      0    122
registry_module   112      0    112
regime            106      0    106
changepoint        75      0     75
candle             71      0     71
math               35      0     35

sname     Asia  NY PM  total
form                        
brk_q     5854      1   5855
req_q     5574      7   5581
strong_q  5537     11   5548
div       4299      0   4299
rev_q     3451      0   3451
hi_q      1885      0   1885
lo_q      1534      0   1534
cross     1268      0   1268
turn       514      2    516
rise       330      0    330
fall       303      0    303
trig       203      0    203


## D2. same by raw (strict, all tested) survivors minus null-rate expectation, by family (Asia)
                  real     null  excess
catfam                                 
momentum         75495  65790.0  9705.0
overlap          44273  37557.0  6716.0
trend            17956  15588.0  2368.0
volume           21126  19054.0  2072.0
statistic        22357  20618.0  1739.0
volatility       15942  14703.0  1239.0
ehlers            8669   7441.0  1228.0
price             6542   5367.0  1175.0
wavelet           8491   7835.0   656.0
tsfresh          27022  26509.0   513.0
cycle             4119   3640.0   479.0
demark            5144   4675.0   469.0
connors           3942   3532.0   410.0
l2flow           17430  17022.0   408.0
orderflow        10179   9818.0   361.0
statespace        3889   3608.0   281.0
levels            2348   2099.0   249.0
performance       1934   1691.0   243.0
profile           2483   2302.0   181.0
structure         1210   1090.0   120.0
math               526    462.0    64.0
regime            1469   1412.0    57.0
registry_module   1077   1025.0    52.0
candle             505    497.0     8.0
changepoint        564    599.0   -35.0

## E. best 30 per session by min(netE, net L6M, net L3M) among the null-FDR survivors (n_L3M>=30)
--- Asia
sname       row             tag                                          name kind  inv       cellname   n3    n6    nE    nL    m3    m6    mB2    mL    mE  wrL  npass  twins  rows_same_col  param_nbrs
 Asia   rv_10_8     own__l2flow             own|L2_CAN_IMB23|w=30||strong_q10  exi    0 e_t120_s120_T0 65.0 200.0 187.0 321.0 25.77 13.40   1.96 10.04 13.56 0.54     10      2              6           1
 Asia   rv_5_13     own__l2flow               own|L2_CAN_IMB23|w=120||req_q10  ent    1  e_t120_s60_T0 83.0 243.0 181.0 361.0 17.76 13.34  -4.30  9.06 16.07 0.42      9      2             12           2
 Asia   rv_25_5  own__orderflow             own|OF_VPIN_KYLE|n=50|kyle|hi_q10  ent    0 e_t120_s120_T0 43.0 111.0 107.0 163.0 19.18 15.58  -3.55 11.07 12.73 0.56     19      1              2          19
 Asia   rv_10_8     own__l2flow                own|L2_CAN_IMB23|w=30||rev_q10   ev    1 e_t120_s120_T0 65.0 199.0 190.0 320.0 25.21 12.69   1.96 10.34 16.77 0.54      7      1              7           3
 Asia   rv_5_13     own__l2flow               own|L2_CAN_IMB23|w=120||brk_q10   ev    0  e_t120_s60_T0 83.0 242.0 181.0 360.0 17.76 12.44  -4.30  8.38 15.35 0.41      8      1             11           4
 Asia  rv_12_20    own__tsfresh               own|TSF_ABS_ENERGY|n=30||hi_q10  exi    0 e_t120_s120_T0 62.0 100.0 106.0 163.0 12.73 17.86  -8.67 10.49 12.07 0.55     22      1              1           1
 Asia   rv_10_8  own__orderflow            own|OF_INTENSITY|n=20|speed|hi_q10  ent    0  e_t60_s120_T0 54.0 108.0 138.0 176.0 13.90 19.93  -1.95 12.87 11.96 0.72     20      1              2           9
 Asia   rv_25_5     own__l2flow                 own|L2_ADD_IMB1|w=30||rev_q10   ev    0 e_t120_s120_T0 33.0 142.0 156.0 239.0 26.50 11.82 -17.46  4.80 15.80 0.54      5      1              7           3
 Asia   rv_5_14     own__l2flow                own|L2_CAN_IMB23|w=30||rev_q10   ev    1 e_t120_s120_T0 71.0 224.0 210.0 356.0 18.90 15.86   3.13 11.00 11.75 0.54     10      1              7           3
 Asia  rv_12_20    own__wavelet    own|WAVELET_DETAIL|w=db4,j=3|energy|lo_q30  exi    0 e_t120_s120_T0 56.0 115.0 126.0 170.0 11.93 11.50   1.30 10.36 13.41 0.58     27      1              2           8
 Asia  rv_12_20 own__statespace     own|KALMAN_TREND|qr=0.001|slope_z|req_q30  exi    0 e_t120_s120_T0 58.0 120.0 118.0 182.0 14.68 14.16 -24.97  5.26 11.50 0.56     28      2              1           5
 Asia   rv_25_5     own__l2flow                own|L2_BIGD1|w=120||strong_q10  exi    1 e_t120_s120_T0 49.0 120.0 130.0 193.0 25.45 23.27 -12.53  9.64 11.48 0.53     16      2              9           3
 Asia   rv_25_5   slow2__volume                slow2|NVI_PVI|n=50|nvi|rev_q10   ev    1 e_t120_s120_T0 48.0 115.0 155.0 191.0 12.98 13.74  -0.84  9.93 11.24 0.53     10      1              2           6
 Asia   rv_25_5     own__l2flow                   own|L2_BIGD1|w=120||rev_q10   ev    0 e_t120_s120_T0 52.0 123.0 143.0 200.0 21.33 17.67  -9.72  8.12 10.84 0.53     15      1             10           3
 Asia   rv_5_15     own__l2flow                own|L2_CAN_IMB23|w=30||brk_q10   ev    0  e_t120_s60_T0 88.0 284.0 238.0 463.0 11.12 10.77   1.18  7.47 11.91 0.42     13      1              5           4
 Asia   rv_5_15     own__l2flow            own|L2_CAN_IMB23|w=120||strong_q10  ent    0  e_t120_s60_T0 84.0 239.0 174.0 356.0 18.15 10.70   0.45  7.97 11.05 0.40      5      2             12           2
 Asia   rv_5_14     own__l2flow                own|L2_CAN_IMB23|w=30||brk_q10   ev    0  e_t120_s60_T0 93.0 296.0 244.0 478.0 12.65 10.92  -1.59  6.15 10.63 0.41     11      1              5           4
 Asia   rv_25_5    own__tsfresh                  own|TSF_CID_CE|n=100||lo_q10  ent    0  e_t120_s60_T0 61.0 121.0 178.0 209.0 10.63 11.28  -6.53  5.96 10.55 0.43     21      1              3           9
 Asia   rv_5_15     own__l2flow                own|L2_CAN_IMB23|w=30||rev_q10   ev    1 e_t120_s120_T0 69.0 217.0 204.0 346.0 10.46 10.66   4.49  9.21 14.76 0.54     12      1              7           4
 Asia   rv_5_15     own__l2flow               own|L2_CAN_IMB23|w=120||brk_q10   ev    0  e_t120_s60_T0 84.0 239.0 173.0 355.0 18.15 10.70  -0.07  7.88 10.42 0.40      5      1             11           4
 Asia  tick_800     own__l2flow                  own|L2_ADD_IMB1|w=1||req_q10  ent    0 e_t120_s120_T0 33.0 126.0 197.0 210.0 35.94 18.92   4.40 10.19 10.38 0.52     19      2              2           2
 Asia   rv_10_8    x_RTY__cross          x_RTY|X_COINT_RESID_Z|n=800||brk_q20   ev    0  e_t120_s60_T0 43.0 112.0 111.0 185.0 15.22 22.49 -16.55  8.04 10.35 0.45      3      1              1           4
 Asia  rv_12_20     own__volume              own|NVI_PVI|n=255|nvi|strong_q20  exi    1  e_t120_s30_T0 72.0 159.0 149.0 240.0 11.78 10.53   3.44  8.52 10.33 0.30     20      2              1           2
 Asia  rv_12_20     own__l2flow                   own|L2_REFILLFAIL|w=5||turn   ev    0 e_t120_s120_T0 36.0 116.0 118.0 185.0 23.50 10.22 -15.62  5.88 10.24 0.55      8      1              7           9
 Asia   rv_25_5 slow1__momentum                    slow1|KST|s=2|hist|brk_q10   ev    0 e_t120_s120_T0 48.0 104.0 119.0 179.0 16.26 13.85  17.14  8.44 10.21 0.53     23      1              1           8
 Asia  time_m_7     own__volume                       own|EFI|n=2||strong_q10  ent    0 e_t120_s120_T0 79.0 181.0 264.0 293.0 15.24 11.02  13.07  9.09 10.13 0.55     11      2              6           2
 Asia  time_m_4    fast__volume                   fast|OBV|n=10|slope|req_q10  exi    1 e_t120_s120_T0 89.0 161.0 207.0 265.0 10.13 10.13   2.39  4.90 10.35 0.53     14      2              1           7
 Asia   rv_5_14     own__l2flow               own|L2_CAN_IMB23|w=120||brk_q10   ev    0  e_t120_s60_T0 83.0 240.0 178.0 356.0 14.92 11.37  -5.46  6.88 10.03 0.40      5      1             11           4
 Asia   rv_5_14     own__l2flow            own|L2_CAN_IMB23|w=120||strong_q10  ent    0  e_t120_s60_T0 83.0 239.0 178.0 356.0 14.92 11.67  -6.19  6.88  9.98 0.40      4      2             12           3
 Asia time_m_10  slow1__overlap slow1|FWMA_PWMA_SWMA_SINWMA|n=10|swma|req_q10  ent    1 e_t120_s120_T0 65.0 129.0 219.0 212.0 16.40  9.97  14.51 11.89 10.51 0.56     31      2              3           7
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
NY PM    time_m_30      slow1__trend       slow1|ICHIMOKU|a=9,b=26,c=52|cloud|strong_q20  ent    0 e_t120_s120_T0 53.0 101.0 347.0 197.0 29.92 22.63  -6.31 13.57 10.91 0.55     20      4              4           1
NY PM anch_PDN_B25       own__volume             own|ADL_CUMDELTA_VOL|n=20|dlt_z|brk_q30   ev    1  e_t60_s120_T0 52.0 103.0 315.0 218.0 26.83 12.14 -12.20  3.86 10.53 0.63      9      1              1           1
NY PM    time_m_30    slow2__overlap         slow2|MAMA|fl=0.5,sl=0.05|spread|strong_q20  ent    0 e_t120_s120_T0 53.0 102.0 313.0 190.0 37.14 25.43 -14.00 14.38  9.56 0.59     22      4              5           1
NY PM    time_m_30  slow2__statistic                    slow2|LINREG|n=100|slope|req_q20  ent    1 e_t120_s120_T0 57.0 103.0 283.0 184.0 25.99 19.90 -11.29 11.63  9.19 0.60     15      4              3           1
NY PM    time_m_30  slow2__statistic                      slow2|MINMAX|n=100|pos|req_q30  ent    1 e_t120_s120_T0 52.0 102.0 441.0 210.0 30.13 23.09   0.12 14.06  9.06 0.55     23      4              2           2
NY PM    time_m_30      slow2__trend         slow2|AMAT_TTM_TREND|f=20,s=50|amat|req_q20  ent    1 e_t120_s120_T0 54.0 101.0 310.0 188.0 37.87 24.04  -3.35 13.77  8.98 0.57     25      8              4           1
NY PM    time_m_30  slow1__statistic              slow1|MINMAX|n=100|since_lo|strong_q30  ent    1 e_t120_s120_T0 57.0 106.0 369.0 206.0 29.61 19.11  -7.04  6.06  8.98 0.54     20      4              4           2
NY PM    time_m_30   slow2__momentum                           slow2|KST|s=1|kst|req_q30  ent    1 e_t120_s120_T0 63.0 116.0 384.0 221.0 23.99 18.46   4.66 11.42  8.89 0.54     14      4              2           1
NY PM    time_m_30   slow2__momentum                         slow2|TRIX|n=15||strong_q30  ent    0 e_t120_s120_T0 63.0 116.0 379.0 222.0 18.44 19.37  -5.33  8.52  8.87 0.54     15      4              2           1
NY PM    time_m_30   slow2__momentum                  slow2|PPO|f=20,s=50|ppo|strong_q30  ent    0 e_t120_s120_T0 59.0 109.0 380.0 211.0 29.98 20.26  -4.70 11.27  8.87 0.55     20      4              3           1
NY PM    time_m_30   slow1__momentum              slow1|MACD|f=24,s=52,g=18|macd|req_q20  ent    1 e_t120_s120_T0 55.0 107.0 302.0 196.0 31.95 19.00 -11.92  9.89  8.58 0.57     24      4              6           1
NY PM    time_m_30     own__momentum                       own|PPO|f=20,s=50|ppo|req_q30  ent    1 e_t120_s120_T0 62.0 113.0 426.0 226.0 24.56 20.42   1.27 12.60  7.82 0.54     22      2              5           1
NY PM    time_m_30   slow2__momentum                     slow2|AROON|n=25|osc|strong_q30  ent    1 e_t120_s120_T0 59.0 110.0 418.0 224.0 17.71  9.88   2.40  6.38  7.57 0.53     13      4              2           1
NY PM    time_m_30 slow1__volatility slow1|SQUEEZE_TTM|n=14,bb=2.0,kc=1.5|mom|strong_q10  ent    0 e_t120_s120_T0 53.0 102.0 312.0 198.0 10.52  7.48   7.99  6.63  7.18 0.52     20      4              1           1
NY PM    time_m_30        own__trend        own|AMAT_TTM_TREND|f=20,s=50|amat|strong_q20  ent    0 e_t120_s120_T0 59.0 110.0 351.0 210.0 29.15 22.46   2.56 15.61  6.82 0.56     21      4              6           1
NY PM anch_PDN_B25      own__wavelet         own|WAVELET_DETAIL|w=db4,j=1|det|strong_q30  exi    0   e_t60_s60_T0 52.0 106.0 339.0 230.0  6.96  7.48  10.38  7.55  6.52 0.57     12      2              1           1
NY PM    time_m_30   slow2__momentum                   slow2|ERI_ELDER|n=13|bull|req_q10  ent    1 e_t120_s120_T0 56.0 115.0 400.0 221.0  7.80  6.78   1.84  7.11  6.37 0.53     23      4              3           1
NY PM    time_m_30  slow2__statistic                  slow2|LINREG|n=14|slope|strong_q10  ent    0  e_t40_s120_T0 57.0 104.0 333.0 205.0 12.19 11.22  10.31  9.62  6.23 0.75     18      4              1           1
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
