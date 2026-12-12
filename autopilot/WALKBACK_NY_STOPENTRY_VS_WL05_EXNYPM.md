# STOP TO ENTRY: MODEL-GATED vs WL05 ALWAYS-ON, SPLIT BY BOOK (EX-NYPM, 12 Dec 2026; NY AM, value-regression ensemble LGBM + XGB + CatBoost, expanding fit, Feb-Dec 2026 months each unseen; path replay on EXGATE v7 labels, Sunday cap lots; NOT exact)
WL05 ALWAYS-ON here = the stop moves to the entry price at the first step after the half is reached, on every book, on every trade (the replay of WL05; it reproduces EX-GATE's exact weekly WL05 delta: NODE path 44.0k vs exact 43.7k over the 54 weeks, OFI 22.9k vs 18.4k, weekly correlation 0.81 / 0.88). v161 codes WL05 on NODE and OFI only.

## Dial MEDIUM: model-gated stop to entry vs WL05 always-on, months 2026-02 to 2026-11 (dollars vs engine)
| book | model acts | model gain | always-on trades | always-on gain |
|---|---|---|---|---|
| KO-NK2 | 2 | -1,640 | 135 | -7,721 |
| NY-BOLL | 14 | +17,785 | 154 | +8,779 |
| NY-EMA | 13 | +1,745 | 183 | -11,371 |
| NY-NODE | 35 | +45,774 | 658 | +31,412 |
| NY-OFI | 17 | +25,689 | 261 | +26,526 |
| konma04 | 10 | +3,905 | 241 | -3,980 |
| konmc01 | 5 | +4,829 | 119 | +2,343 |
TOTAL model +98,087 (96 acts); WL05 always-on on all books +45,988; WL05 as coded (NODE + OFI only) +57,938. NODE + OFI: model +71,463 vs WL05 +57,938; other books: model +26,624 vs always-on -11,950.
ANSWER (MEDIUM): the model's gain is mostly INSTEAD OF WL05 on NODE and OFI (it picks the trades to protect: +71,463 against +57,938 for blanket WL05, +13,525 better), and ON TOP of WL05 on the other books (+26,624, led by NY-BOLL). If WL05 stays on NODE / OFI as v161 codes it, the model can only add on the OTHER books: +26,624 over 10 unseen months (acts: 44). Model replacing WL05 on NODE / OFI and adding the others: +98,087, which is +40,149 better than WL05 as coded.

## Dial HIGH: model-gated stop to entry vs WL05 always-on, months 2026-02 to 2026-11 (dollars vs engine)
| book | model acts | model gain | always-on trades | always-on gain |
|---|---|---|---|---|
| KO-NK2 | 50 | -3,155 | 137 | -7,781 |
| NY-BOLL | 80 | +13,646 | 154 | +8,779 |
| NY-EMA | 61 | +2,598 | 183 | -11,371 |
| NY-FIB | 15 | +0 | 45 | +0 |
| NY-NODE | 252 | +42,927 | 660 | +31,412 |
| NY-OFI | 129 | +28,396 | 261 | +26,526 |
| konma04 | 75 | +2,830 | 244 | -4,360 |
| konmc01 | 67 | +1,018 | 120 | +2,343 |
TOTAL model +88,260 (729 acts); WL05 always-on on all books +45,548; WL05 as coded (NODE + OFI only) +57,938. NODE + OFI: model +71,323 vs WL05 +57,938; other books: model +16,937 vs always-on -12,390.
ANSWER (HIGH): the model's gain is mostly INSTEAD OF WL05 on NODE and OFI (it picks the trades to protect: +71,323 against +57,938 for blanket WL05, +13,385 better), and ON TOP of WL05 on the other books (+16,937, led by NY-BOLL). If WL05 stays on NODE / OFI as v161 codes it, the model can only add on the OTHER books: +16,937 over 10 unseen months (acts: 348). Model replacing WL05 on NODE / OFI and adding the others: +88,260, which is +30,323 better than WL05 as coded.

CAUTION: blanket WL05 on the other books LOSES (always-on: EMA -11.4k, NK2 -7.7k, konma04 -4.0k over the same months; BOLL +8.8k): WL05 as coded on NODE and OFI only is the right list; the model finds the few trades on BOLL / konmc01 / konma04 where stop-to-entry pays. The month-by-month and weakest months are in WALKBACK_NY_ROLLING_EXNYPM_v1.md (weakest tighten months: NY AM Apr 2026 -5.7k HIGH, Feb 2026 -1.6k MEDIUM).
