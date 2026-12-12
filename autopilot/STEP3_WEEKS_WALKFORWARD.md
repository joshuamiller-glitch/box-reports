# EX-LON MANY WEEKS: WALK-FORWARD, ASIA AND LONDON (12 recent weeks 14 Sep - 4 Dec 2026; settings learned on the 4 weeks before (in time order among the 32 weeks EX-GATE replayed; for the first recent weeks the 4 previous weeks include non-adjacent random weeks) run on week N; book-now policy simulation, my simulator (NOT yet the canonical one): half of the lots booked at the next print less a tick on the first model signal above the threshold chosen on the training weeks; the engine's own result per trade is the live reference; NQ-only inputs (the week files have no cross-market columns); EX-GATE weeks = the CURRENT 22-book mix replayed on each week's tape, no cap)

### GAIN OVER THE ENGINE'S OWN RESULT, by week (half lots booked), dollars | Asia / London
| week | lightgbm Asia | lightgbm London | logistic Asia | logistic London |
|---|---|---|---|---|
| 20260914 | -6981 | +1322 | +23310 | -758 |
| 20260921 | -30120 | +9318 | +5325 | +694 |
| 20260928 | -38940 | -13359 | -6735 | -4347 |
| 20261005 | +43110 | -10014 | -2210 | +1432 |
| 20261012 | -6876 | +6974 | -5081 | +1085 |
| 20261019 | -870 | +60 | -1396 | -773 |
| 20261026 | -14783 | +631 | -2297 | +1099 |
| 20261102 | -6921 | +0 | +5113 | +4898 |
| 20261109 | +16978 | -1633 | +13364 | -2280 |
| 20261116 | -2445 | +50 | +29664 | -901 |
| 20261123 | +2878 | -2073 | -51498 | +5445 |
| 20261130 | -6553 | -486 | -6757 | -3337 |
TOTAL lightgbm half: Asia -51522, London -9209; weeks with a gain in Asia: 3 of 12
TOTAL logistic half: Asia +800, London +2256; weeks with a gain in Asia: 5 of 12

### GAIN OVER THE ENGINE'S OWN RESULT, by week (all lots booked), dollars | Asia / London
| week | lightgbm Asia | lightgbm London | logistic Asia | logistic London |
|---|---|---|---|---|
| 20260914 | -13148 | -30 | +48076 | -2275 |
| 20260921 | -65439 | +17395 | +11929 | +2891 |
| 20260928 | -84684 | -28788 | -14859 | -11337 |
| 20261005 | +89778 | -23036 | -4420 | +3335 |
| 20261012 | -14362 | +14772 | -10055 | +1245 |
| 20261019 | -1740 | +120 | -4695 | -2349 |
| 20261026 | -32995 | +77 | -4434 | +3986 |
| 20261102 | -13278 | +0 | +13473 | +8034 |
| 20261109 | +38488 | -1239 | +29558 | -4560 |
| 20261116 | -6903 | +150 | +64716 | -2703 |
| 20261123 | +6160 | -3805 | -118040 | +11182 |
| 20261130 | -12266 | -1458 | -17742 | -6696 |
TOTAL lightgbm all: Asia -110389, London -25841; weeks with a gain in Asia: 3 of 12
TOTAL logistic all: Asia -6492, London +754; weeks with a gain in Asia: 5 of 12

### BY BOOK, gain over the engine, 12 weeks total (half lots)
| book | trades | lightgbm | logistic | weeks lightgbm gains | weeks logistic gains |
|---|---|---|---|---|---|
| KO-FIB | 151 | -33702 | -1228 | 4 of 12 | 6 of 12 |
| KO-RVWB | 174 | +485 | -13620 | 5 of 12 | 7 of 12 |
| AS-FADE | 320 | +2464 | +6669 | 8 of 12 | 7 of 12 |
| AS-PNF | 115 | +8079 | +14617 | 4 of 11 | 6 of 11 |
| LO-CRUDE | 76 | +6208 | +9719 | 5 of 11 | 4 of 11 |
| kolnb09 | 57 | -1555 | -1975 | 3 of 11 | 1 of 11 |
| LO-BOND | 143 | -13863 | -5489 | 3 of 11 | 3 of 11 |
| LO-IMB | 0 | +0 | +0 | 0 of 0 | 0 of 0 |

### THE FOUR NUMBERS per week for the engine vs the lightgbm policy (half): worst day | largest loss | days below half the peak | +50%-of-target to full stop
20260914: engine -67008 | -21867 | 0/2 | 0 of 50 ; policy -54347 | -21867 | 0/2 | 0 of 50
20260921: engine -23595 | -21358 | 2/4 | 0 of 44 ; policy -8992 | -21358 | 2/4 | 0 of 44
20260928: engine -32122 | -10799 | 1/3 | 0 of 67 ; policy -26092 | -10799 | 1/3 | 0 of 67
20261005: engine -56971 | -23036 | 1/2 | 0 of 43 ; policy -44003 | -23036 | 2/4 | 0 of 43
20261012: engine -34369 | -20787 | 2/5 | 0 of 59 ; policy -25482 | -20787 | 2/5 | 0 of 59
20261019: engine -42557 | -21687 | 1/4 | 0 of 72 ; policy -42557 | -21687 | 1/4 | 0 of 72
20261026: engine -46779 | -19617 | 2/5 | 0 of 74 ; policy -46729 | -19617 | 2/5 | 0 of 74
20261102: engine -37929 | -21867 | 1/1 | 0 of 28 ; policy -44850 | -21867 | 1/1 | 0 of 28
20261109: engine -105443 | -43076 | 1/3 | 0 of 53 ; policy -96333 | -43076 | 1/3 | 0 of 53
20261116: engine -56308 | -21057 | 4/4 | 0 of 45 ; policy -50747 | -21057 | 3/4 | 0 of 45
20261123: engine -42041 | -21507 | 2/5 | 0 of 60 ; policy -34602 | -21507 | 2/5 | 0 of 60
20261130: engine -24326 | -21507 | 1/4 | 0 of 58 ; policy -16568 | -21507 | 1/4 | 0 of 58