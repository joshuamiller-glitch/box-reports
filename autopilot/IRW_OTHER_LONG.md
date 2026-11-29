# IRW_OTHER_LONG: RTY, GC, CL over 45 months 2023-02..2026-10, backward + forward tests (IRW_ agent, 29 Nov 13:17Z; research only)

Labels: **TT-RAW** = tick-tape estimator on trade prints (IR4T method, 1 lot, 150 ms delay, trade-through fills, 30-min time exit, $4.84 RT; not the L2 engine); **IN-SAMPLE 18M** = 2025-05..2026-10 (where the books were first picked); **BACKWARD** = 2023-02..2025-04, never seen when picked; **FORWARD** = picked on months up to the cut, scored on later months; **EXACT-ENGINE (IR5)** = build and IR_NY09 daily P&L. Same 40,824-cell grid as before, re-run per month (RTY 27 new months, GC and CL all 45).

## PLAIN-WORDS TABLE

| instrument | 18-month finalists on the 27 earlier months (BACKWARD) | share of ALL 18-month qualifiers positive BACKWARD (all cells: baseline) | forward picks at cuts 2024-12 / 2025-06 / 2025-09: top-10 positive in test | survivors positive in every period 2023-2026 | verdict |
|---|---|---|---|---|---|
| RTY | 0 of 10 positive | 7% of 42 (baseline 1%) | 0 of 10 / 5 of 10 / 0 of 10 | 2 (dlt20 structure_level/on_reject#2 fade T16 S157 stplim2: 9,272, DD 2,521; dlt20 structure_level/on_reject#2 fade T16 S157 stpmkt: 9,057, DD 2,521) | the 18-month finalists all fail backward; a DIFFERENT book (delta-20 overnight-level reject fade 16/157) is positive in every period and diversifies; most picks fail forward |
| GC | 6 of 10 positive | 31% of 270 (baseline 6%) | 4 of 10 / 1 of 10 / 2 of 10 | 2 (vol139 structure_level/pd_reject#2 fade T34 S336 lim0: 16,154, DD 2,958; vol139 structure_level/pd_reject#1 fade T22 S336 stplim2: 18,106, DD 4,600) | best of the three: several vol-139 prior-day-reject fade books hold in every period; most other picks (keltner / avwap) lose heavily forward |
| CL | 0 of 10 positive | 0% of 11 (baseline 1%) | 4 of 10 / 4 of 10 / 3 of 7 | 1 (dlt68 structure_level/pd_reject#2 fade T8 S115 stpmkt: 3,229, DD 1,184) | nothing worth a spec: 11 qualifiers, ratios about 1, the single all-period survivor makes $3.2k in 45 months |

**YM, ZB, 6E, 6J, NKD: no long-history test is possible.** Their tick data (tbbo) exist only from 2025-05, so every YM/ZB/6E/6J/NKD number stays IN-SAMPLE over 18 months and cannot be backward-tested. The earlier tbbo purchase (YM 2023-04..2025-04 quoted $97.13 in QUESTIONS_FOR_JOSH.md; NOT bought) would settle exactly one question for YM: whether the YM prior-day-level reject books (10 of 10 date-shift p 0.05, ratio up to 7.6 in 18 months) also hold on the 25 earlier months, as GC/RTY partly do and ES does not. It would not add a forward test of anything else. Nothing was bought.

## 1. BACKWARD: the 10 finalists of IRW_OTHER_INSTR (TT-RAW) on 2023-02..2025-04

| instrument | book | IN-SAMPLE 18M net $ | BACKWARD 27M net $ | BACKWARD DD $ | months positive |
|---|---|---|---|---|---|
| RTY | cr6 structure_level/on_reject#2 fade T16 S157 stplim2 | 4,018 | -1,468 | 3,909 | 15/27 |
| RTY | cr6 structure_level/on_reject#2 fade T16 S157 stpmkt | 3,983 | -1,493 | 3,909 | 15/27 |
| RTY | cr6 structure_level/on_reject#2 fade T10 S157 stplim2 | 2,963 | -1,418 | 3,393 | 18/27 |
| RTY | cr6 structure_level/pd_reject#2 with T10 S157 lim0 | 2,920 | -3,336 | 4,226 | 11/27 |
| RTY | dlt20 structure_level/pd_reject#2 with T16 S157 stplim2 | 5,366 | -6,485 | 7,654 | 11/27 |
| RTY | cr6 structure_level/on_reject#2 fade T10 S157 stpmkt | 2,918 | -1,233 | 3,393 | 18/27 |
| RTY | cr6 structure_level/pd_reject#2 with T6 S157 lim0 | 1,905 | -3,546 | 3,995 | 14/27 |
| RTY | cr6 structure_level/on_reject#2 fade T6 S157 stpmkt | 1,543 | -2,243 | 3,295 | 20/27 |
| RTY | cr6 structure_level/on_reject#2 fade T6 S157 stplim2 | 1,493 | -2,408 | 3,295 | 19/27 |
| RTY | dlt20 structure_level/pd_reject#2 with T10 S157 stplim2 | 3,561 | -3,770 | 4,454 | 12/27 |
| GC | cr22 structure_level/pd_reject#1 with T13 S336 stpmkt | 8,682 | 1,502 | 0 | 7/27 |
| GC | dlt62 structure_level/on_reject#1 fade T34 S336 stpmkt | 15,887 | 1,128 | 6,609 | 15/27 |
| GC | cr22 structure_level/pd_reject#1 with T13 S336 stplim2 | 7,991 | 1,502 | 0 | 7/27 |
| GC | dlt62 structure_level/on_reject#1 fade T34 S336 stplim2 | 15,612 | 1,128 | 6,609 | 15/27 |
| GC | ur22 structure_level/on_reject#0 with T34 S102 stplim2 | 17,476 | -1,229 | 3,841 | 8/27 |
| GC | dlt18 structure_level/pd_reject#2 with T34 S336 lim0 | 18,177 | -15,128 | 18,971 | 10/27 |
| GC | ur22 structure_level/on_reject#0 with T34 S102 stpmkt | 16,327 | -894 | 3,506 | 8/27 |
| GC | cr22 structure_level/pd_reject#1 with T13 S202 stpmkt | 7,922 | 1,502 | 0 | 7/27 |
| GC | rg13 structure_level/on_reject#0 fade T13 S202 stpmkt | 22,530 | 1,415 | 4,281 | 16/27 |
| GC | dlt18 structure_level/on_reject#0 fade T22 S336 stplim2 | 33,626 | -15,348 | 21,904 | 8/27 |
| CL | dlt21 structure_level/pd_reject#2 with T5 S69 stplim2 | 2,236 | -1,252 | 2,698 | 16/27 |
| CL | vol51 structure_level/pd_reject#1 with T11 S115 stplim2 | 3,815 | -5,982 | 7,137 | 12/27 |
| CL | ur8 bands_avwap0930/fade_0930#7 with T8 S69 stpmkt | 4,783 | -21,067 | 21,634 | 7/27 |
| CL | dlt21 structure_level/pd_reject#2 with T5 S69 stpmkt | 1,501 | -1,252 | 2,743 | 16/27 |
| CL | dlt21 structure_level/pd_reject#2 with T8 S69 stplim2 | 1,455 | -403 | 2,426 | 14/27 |
| CL | ur8 bands_avwap0930/fade_0930#7 with T8 S69 stplim2 | 4,127 | -21,217 | 21,784 | 7/27 |
| CL | dlt21 structure_level/pd_reject#2 with T5 S115 stplim2 | 1,126 | -1,152 | 2,508 | 16/27 |
| CL | dlt21 structure_level/pd_reject#2 with T8 S115 stplim2 | 1,075 | -643 | 2,766 | 15/27 |
| CL | dlt21 structure_level/pd_reject#2 with T5 S34 stplim2 | 751 | -1,417 | 2,118 | 15/27 |
| CL | rg8 structure_level/on_reject#2 with T8 S115 lim0 | 889 | -1,263 | 3,199 | 15/27 |

## 2. FORWARD picks (training months up to the cut from 2023-02; gates on training only as in IRW_ES_FORWARD.md; top 10, test = later months; 1 lot)

| instrument | cut | training | top-10 positive in test | all gate passers: share positive in test, median test ratio |
|---|---|---|---|---|
| RTY | 202412 | 23 training months | 0 of 10 | ALL GATE PASSERS (60): share positive in test 20%, median test ratio -0.78; top-10 share positive 0% |
| RTY | 202506 | 29 training months | 5 of 10 | ALL GATE PASSERS (56): share positive in test 16%, median test ratio -0.58; top-10 share positive 50% |
| RTY | 202509 | 32 training months | 0 of 10 | ALL GATE PASSERS (57): share positive in test 23%, median test ratio -0.59; top-10 share positive 0% |
| GC | 202412 | 23 training months | 4 of 10 | ALL GATE PASSERS (273): share positive in test 11%, median test ratio -0.90; top-10 share positive 40% |
| GC | 202506 | 29 training months | 1 of 10 | ALL GATE PASSERS (269): share positive in test 6%, median test ratio -0.87; top-10 share positive 10% |
| GC | 202509 | 32 training months | 2 of 10 | ALL GATE PASSERS (219): share positive in test 8%, median test ratio -0.89; top-10 share positive 20% |
| CL | 202412 | 23 training months | 4 of 10 | ALL GATE PASSERS (22): share positive in test 27%, median test ratio -0.83; top-10 share positive 40% |
| CL | 202506 | 29 training months | 4 of 10 | ALL GATE PASSERS (16): share positive in test 38%, median test ratio -0.14; top-10 share positive 40% |
| CL | 202509 | 32 training months | 3 of 7 | ALL GATE PASSERS (7): share positive in test 43%, median test ratio -0.84; top-10 share positive 43% |

Per-pick rows: irw/IRW4_fwd_RTY.csv, _GC.csv, _CL.csv.

## 3. Joint row: build + IR_NY09 + the surviving book (EXACT-ENGINE build and NY09 at stored 2 lots from IR5; the extra book TT-RAW at the lots shown; 2023-04..2026-10, weekly = Friday-ending)

| instrument | row | net $ | daily max DD $ | weekly max DD $ | worst day $ | worst week $ | P&L on build 20 worst days $ |
|---|---|---|---|---|---|---|---|
| RTY | build | 4,745,617 | 112,255 | 94,227 | -64,631 | -72,317 | -768,251 |
| RTY | build + NY09 (2 lots) | 4,781,991 | 111,814 | 93,630 | -64,325 | -71,260 | -771,485 |
| RTY | + 1 RTY lot | 4,790,586 | 111,212 | 92,804 | -64,650 | -71,109 | -771,818 |
| RTY | + 2 RTY lots | 4,799,180 | 110,994 | 91,977 | -64,975 | -70,959 | -772,151 |
| RTY | + 4 RTY lots | 4,816,369 | 111,232 | 90,483 | -65,625 | -70,658 | -772,818 |
| RTY | EQUAL weekly DD: + 20.0 RTY lots | 4,953,878 | 113,129 | 85,164 | -70,822 | -74,227 | -778,147 |
| RTY | corr daily with build 0.03, with NY09 -0.03; RTY P&L on the build 20 worst days -333 |||||||
| GC | build | 4,745,617 | 112,255 | 94,227 | -64,631 | -72,317 | -768,251 |
| GC | build + NY09 (2 lots) | 4,781,991 | 111,814 | 93,630 | -64,325 | -71,260 | -771,485 |
| GC | + 1 GC lot | 4,798,534 | 112,006 | 92,726 | -64,325 | -70,924 | -770,289 |
| GC | + 2 GC lots | 4,815,076 | 113,255 | 93,640 | -64,325 | -70,589 | -769,094 |
| GC | + 4 GC lots | 4,848,160 | 115,754 | 95,468 | -64,325 | -70,209 | -766,702 |
| GC | EQUAL weekly DD: + 1.5 GC lots | 4,806,805 | 112,631 | 93,183 | -64,325 | -70,757 | -769,692 |
| GC | corr daily with build -0.03, with NY09 -0.02; GC P&L on the build 20 worst days 1,196 |||||||

RTY equal-DD row hits the 20-lot search cap (RTY lowers weekly DD at every size, 94.2k to 90.5k at 4 lots, but the worst day deepens), so read the 1-4 lot rows. The surviving books were found by looking at which forward picks held in all five periods (2023, 2024, 2025-01..04, 2025-05..12, 2026), so the survivor label is itself a selection among many: they are leads that passed a backward and a forward look, not proven books; they are small against the build (build net $4.7M).

