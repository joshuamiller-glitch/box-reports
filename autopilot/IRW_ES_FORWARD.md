# IRW_ES_FORWARD: ES level-reject books on the LONG history (IRW_ agent, 29 Nov; research only)

Labels: **TT-RAW** = tick-tape estimator on ES trade prints (IR4T method: bar families of the NQ books, 150 ms delay, trade-through fills, 30-min time exit, 1 lot, $4.84 RT; NOT the L2 exact engine); **BACKWARD** = months before the 18-month sample; **FORWARD** = picked on earlier months only, scored on later untouched months; **IN-SAMPLE** = picked and scored on the same months; **EXACT-ENGINE (IR5)** = the daily P&L of the build and IR_NY09 from IR5_data.pkl.

**ANSWER.** The original ES run used 18 months (2025-05..2026-10) only because I chose that window (the IR4 tbbo window); ES trade prints exist 2023-02..2026-10, so I re-ran the SAME IR4T grid (12 bar configs x 62 trigger sets x with/fade x 9 brackets x 3 entry orders = 40,824 cells) over all 45 months. The 18-month ES books do NOT survive the longer history: (1) BACKWARD: the 10 finalists of IRW_OTHER_INSTR lose on the 27 earlier months (2023-02..2025-04): 9 of 10 net negative (median about -$4.6k, DD $2-10k), 8% of the 117 qualifiers are positive there (baseline: 1% of all cells). (2) FORWARD with the long history: picks through 2025-06 / 2025-09 (29 / 32 training months, 10 picks each) lose in the test: top-10 positive in test 10% / 30%; of all gate passers 19% / 28% positive, median test ratio -0.57 / -0.35. (3) The 18-month sample is short: a pick through 2025-09 inside it would train on 5 months only (2025-05..2025-09). So the ES level-reject books are a feature of 2025-05..2025-09 and earlier, not a stable book: **do not spec an ES level-reject book from this evidence** (the corroboration of the family across YM/RTY/GC/ES in IRW_OTHER_INSTR.md applies to the same 18 months and has the same limit; YM/RTY/GC/CL long-history re-runs are the next check).

## 1. Forward picks (training = months up to the cut from 2023-02, gates on training only: fills >= 100, net > 0, both training halves > 0, last 6 and 3 training months > 0, >= 55% months positive; ranked by net / daily-close max DD; duplicates removed; test = all later months to 2026-10)

| cut | rank | book (ES, TT-RAW) | train fills | train net $ (IN-SAMPLE) | train DD $ | train ratio | test net $ (FORWARD) | test DD $ | test ratio | test months positive |
|---|---|---|---|---|---|---|---|---|---|---|
| 202506 | 1 | ur4 structure_level/pd_reject#1 fade T7 S67 stpmkt | 176 | 3,886 | 1,331 | 2.9 | -173 | 2,198 | -0.1 | 6/16 |
| 202506 | 2 | dol131180077 structure_level/pd_reject#2 fade T4 S111 stpmkt | 247 | 3,855 | 1,361 | 2.8 | -3,409 | 4,870 | -0.7 | 8/16 |
| 202506 | 3 | dol131180077 structure_level/pd_reject#2 fade T4 S111 stplim2 | 246 | 3,809 | 1,361 | 2.8 | -3,500 | 4,915 | -0.7 | 8/16 |
| 202506 | 4 | dol131180077 structure_level/pd_reject#2 fade T4 S67 stpmkt | 247 | 3,705 | 1,361 | 2.7 | -2,097 | 3,220 | -0.7 | 7/16 |
| 202506 | 5 | dol131180077 structure_level/pd_reject#2 fade T4 S67 stplim2 | 246 | 3,659 | 1,361 | 2.7 | -2,187 | 3,265 | -0.7 | 7/16 |
| 202506 | 6 | cr7 structure_level/on_reject#2 fade T11 S33 lim0 | 176 | 3,148 | 1,725 | 1.8 | -5,368 | 6,501 | -0.8 | 7/16 |
| 202506 | 7 | ur4 structure_level/pd_reject#1 fade T11 S111 stpmkt | 164 | 4,256 | 2,404 | 1.8 | 839 | 2,888 | 0.3 | 7/16 |
| 202506 | 8 | ur4 structure_level/pd_reject#1 fade T4 S111 stpmkt | 182 | 1,794 | 1,212 | 1.5 | -779 | 2,945 | -0.3 | 10/16 |
| 202506 | 9 | dol131180077 structure_level/pd_reject#2 fade T7 S111 lim0 | 244 | 2,019 | 1,901 | 1.1 | -4,130 | 5,542 | -0.7 | 7/16 |
| 202506 | 10 | ur4 structure_level/pd_reject#1 fade T4 S67 stpmkt | 182 | 1,507 | 1,497 | 1.0 | -954 | 2,283 | -0.4 | 8/16 |
| 202509 | 1 | ur4 structure_level/pd_reject#1 fade T7 S67 stpmkt | 186 | 4,112 | 1,331 | 3.1 | -400 | 2,198 | -0.2 | 4/13 |
| 202509 | 2 | cr7 structure_level/on_reject#2 fade T11 S67 lim0 | 191 | 4,426 | 1,848 | 2.4 | -8,132 | 8,841 | -0.9 | 5/13 |
| 202509 | 3 | vol1146 structure_level/pd_reject#2 fade T11 S33 lim0 | 223 | 3,671 | 1,606 | 2.3 | -2,119 | 3,509 | -0.6 | 6/13 |
| 202509 | 4 | ur7 structure_level/on_reject#2 with T7 S111 lim0 | 102 | 1,806 | 932 | 1.9 | 78 | 1,392 | 0.1 | 10/13 |
| 202509 | 5 | cr7 structure_level/on_reject#2 fade T11 S33 lim0 | 191 | 3,288 | 1,725 | 1.9 | -5,507 | 6,225 | -0.9 | 5/13 |
| 202509 | 6 | ur4 structure_level/pd_reject#1 fade T11 S111 stpmkt | 174 | 4,533 | 2,404 | 1.9 | 562 | 2,888 | 0.2 | 5/13 |
| 202509 | 7 | ur4 structure_level/pd_reject#1 fade T11 S111 stplim2 | 171 | 4,135 | 2,404 | 1.7 | 562 | 2,888 | 0.2 | 5/13 |
| 202509 | 8 | ur4 structure_level/pd_reject#1 fade T4 S111 stpmkt | 194 | 1,811 | 1,212 | 1.5 | -796 | 2,945 | -0.3 | 9/13 |
| 202509 | 9 | vol382 structure_level/pd_reject#2 fade T4 S33 stplim2 | 187 | 1,495 | 1,318 | 1.1 | -586 | 1,304 | -0.4 | 6/13 |
| 202509 | 10 | ur4 structure_level/pd_reject#1 fade T4 S67 stpmkt | 194 | 1,524 | 1,497 | 1.0 | -971 | 2,283 | -0.4 | 7/13 |

Baselines (same gates, all passers): cut 202506: ALL GATE PASSERS (27): share positive in test 19%, median test ratio -0.57; top-10 share positive 10% ; cut 202509: ALL GATE PASSERS (18): share positive in test 28%, median test ratio -0.35; top-10 share positive 30% ; cut 202412: ALL GATE PASSERS (55): share positive in test 5%, median test ratio -0.83; top-10 share positive 0% ; cut 202508: ALL GATE PASSERS (27): share positive in test 37%, median test ratio -0.17; top-10 share positive 20%.

## 2. BACKWARD test of the 10 finalists of the 18-month run (IRW_OTHER_INSTR ES table): net on 2023-02..2025-04 (27 months, never seen when they were picked) vs the 18 months they were picked on

| book (ES, TT-RAW) | IN-SAMPLE 18 months net $ | DD $ | BACKWARD 27 months net $ | DD $ | months positive | 2023 net $ | 2024 net $ |
|---|---|---|---|---|---|---|---|
| rg4 structure_level/on_reject#2 with T11 S111 stplim2 | 8,318 | 1,687 | -6,198 | 7,968 | 11/27 | -3,023 | -3,836 |
| vol382 structure_level/pd_reject#2 fade T11 S111 lim0 | 7,038 | 1,532 | -504 | 5,679 | 14/27 | 608 | -3,517 |
| cr7 structure_level/on_reject#1 with T11 S67 stplim2 | 6,525 | 1,635 | -7,870 | 8,947 | 9/27 | -4,231 | 699 |
| cr7 structure_level/on_reject#1 with T11 S67 stpmkt | 6,607 | 1,685 | -7,870 | 8,947 | 9/27 | -4,231 | 699 |
| dol393540234 structure_level/pd_reject#2 fade T11 S111 stpmkt | 5,355 | 1,517 | -2,267 | 5,750 | 15/27 | 366 | -1,554 |
| vol382 structure_level/pd_reject#2 fade T4 S111 stpmkt | 1,917 | 569 | 530 | 1,936 | 20/27 | 1,142 | -1,449 |
| rg4 structure_level/on_reject#2 with T7 S111 stplim2 | 4,808 | 1,465 | -9,170 | 10,410 | 11/27 | -4,535 | -3,815 |
| cr7 structure_level/on_reject#1 with T7 S67 stpmkt | 4,573 | 1,420 | -4,575 | 5,284 | 12/27 | -968 | -1,763 |
| cr7 structure_level/on_reject#1 with T7 S67 stplim2 | 4,540 | 1,420 | -4,575 | 5,284 | 12/27 | -968 | -1,763 |
| dol393540234 structure_level/pd_reject#2 fade T11 S33 stplim2 | 5,330 | 1,759 | -4,584 | 6,884 | 11/27 | -471 | -3,447 |

## 3. ONE JOINT ROW: build + IR_NY09 + the best ES book (the forward pick at 2025-09: ur4 structure_level/pd_reject#1 fade T7 S67 stop-market)

Daily P&L: build and NY09 = EXACT-ENGINE (IR5_data.pkl, NY09 at its stored 2 lots), ES = TT-RAW 1 lot per row (ES 1 lot = $50/pt). Weekly = Friday-ending weeks; max DD from the cumulative curve. The ES pick is IN-SAMPLE to 2025-09 and FORWARD after; the second block is the forward months only. The ES book is tiny against the build (build net $4.7M; one ES lot about +$3k in-sample, -$0.4k forward): at EQUAL weekly DD the largest ES size that does not deepen the weekly DD is 2.0 lots, which adds $6k over 3.5 years. Daily corr of the ES book with the build -0.07, with NY09 0.02; its P&L on the build 20 worst days +$67.

| period | row | net $ | daily max DD $ | weekly max DD $ | worst day $ | worst week $ | P&L on build worst 20 days $ |
|---|---|---|---|---|---|---|---|
| 2023-04..2026-10 (ES book pi | build | 4,745,617 | 112,255 | 94,227 | -64,631 | -72,317 | -768,251 |
| 2023-04..2026-10 (ES book pi | build + NY09 (2 lots) | 4,781,991 | 111,814 | 93,630 | -64,325 | -71,260 | -771,485 |
| 2023-04..2026-10 (ES book pi | build + NY09 + 1 ES lot(s) (ur4 structure_level/pd_reject#1 fade T7 S67 stpmkt) | 4,785,029 | 111,434 | 93,217 | -64,243 | -71,854 | -771,418 |
| 2023-04..2026-10 (ES book pi | build + NY09 + 2 ES lot(s) (ur4 structure_level/pd_reject#1 fade T7 S67 stpmkt) | 4,788,067 | 112,111 | 93,445 | -64,160 | -72,448 | -771,351 |
| 2023-04..2026-10 (ES book pi | build + NY09 + 4 ES lot(s) (ur4 structure_level/pd_reject#1 fade T7 S67 stpmkt) | 4,794,143 | 113,465 | 95,078 | -63,995 | -73,637 | -771,218 |
| 2023-04..2026-10 (ES book pi | EQUAL weekly DD: build + NY09 + 2.0 ES lots | 4,788,067 | 112,111 | 93,445 | -64,160 | -72,448 | -771,351 |
| 2025-10..2026-10 FORWARD for | build | 2,207,769 | 112,255 | 94,227 | -56,321 | -72,317 | -648,053 |
| 2025-10..2026-10 FORWARD for | build + NY09 (2 lots) | 2,211,892 | 111,814 | 93,630 | -55,865 | -71,260 | -646,104 |
| 2025-10..2026-10 FORWARD for | build + NY09 + 1 ES lot(s) (ur4 structure_level/pd_reject#1 fade T7 S67 stpmkt) | 2,211,492 | 111,434 | 93,217 | -55,865 | -71,854 | -646,870 |
| 2025-10..2026-10 FORWARD for | build + NY09 + 2 ES lot(s) (ur4 structure_level/pd_reject#1 fade T7 S67 stpmkt) | 2,211,093 | 112,111 | 93,445 | -55,865 | -72,448 | -647,637 |
| 2025-10..2026-10 FORWARD for | build + NY09 + 4 ES lot(s) (ur4 structure_level/pd_reject#1 fade T7 S67 stpmkt) | 2,210,293 | 113,465 | 95,078 | -55,865 | -73,637 | -649,170 |
| 2025-10..2026-10 FORWARD for | EQUAL weekly DD: build + NY09 + 2.0 ES lots | 2,211,093 | 112,111 | 93,445 | -55,865 | -72,448 | -647,637 |

Reading: NY09 on top of the build lowers weekly max DD by about 0.6% (94,227 -> 93,630) and adds $36k (EXACT-ENGINE); the ES book changes weekly max DD by -0.4% at 1 lot and +1.5% at 4 lots, i.e. nothing, and lost money in the forward months. Coordination: only server C was used (27 month-processes for ES, about 35 min, finished); no NQ forward job of IRX_ was touched or duplicated.
