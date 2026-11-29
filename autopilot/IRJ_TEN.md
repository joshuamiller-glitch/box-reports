# IRJ_TEN (W-IRJ, order 1708Z): ten inverted-R books, targets 10-25 pt, chosen on the JOINT sleeve

**Label: EXACT ENGINE** (engine trades p484 = gross - $4.84 x lots, 2 lots, trading date ET+7h, 42 months, Nov 2025 absent from the engine and excluded from week / month counts). EARLIER = 2023-04..2025-09, LATER = 2025-10..2026-10 (forward). Weekly = Monday-based. Selection = IN SAMPLE on all months (the SELECTION CHECK below picks on EARLIER only and reads LATER). Pool: 162 completed exact sets with manifest target 10-25 pt; 133 pass the gates (>= 100 trades, positive EARLIER and LATER at 2 lots alone). "run-merged confirmed" = an IRX_ / IRC_ set (IRX built it on run-merged prints); the other sets (IRN_ sized variants of the IR2 manifest, IR_ / IRR_ books) are NOT confirmed buildable on a trades-with-side feed and are marked. The clean pick at 2025-06 / 2025-09 is NOT applied here (it exists for the IRX Asia / NY PM books only); full stops are reported, not a gate.

**ANSWER FIRST (exact engine, 2 lots per book; EARLIER 2023-04..2025-09, LATER 2025-10..2026-10; auto-generated each run).** (1) CONFIRMED pool (IRX / IRC / ladder IRL sets, run-merged): 10 books selected: IRX_H011, IRX_F019, IRL_N9_10_120, IRL_A6_12_200, IRL_N6_10_100, IRL_NP_20_200, IRL_A2_10_150, IRX_NP02, IRX_H003, IRX_AS07. Together net $1,480,186 (EARLIER $911,829, LATER $568,357), weekly max DD -$14,702, worst week -$14,527; sessions Asia 5, London 0, NY AM 3, NY PM 2. (2) WHOLE pool (adds IRN_ sets whose run-merged buildability is NOT confirmed): 10 books: IRX_H011, IRN_NP003, IRN_AS039, IRX_H005, IRX_H016, IRL_A6_15_200, IRL_N9_15_120, IRX_LO02, IRX_F019, IRX_H019. Together net $2,070,613 (EARLIER $1,290,415, LATER $780,199), weekly max DD -$17,948, worst week -$17,948; sessions Asia 5, London 1, NY AM 3, NY PM 1. NY AM sets scored at T 10-25 in the pool: 55. (3) Selection check: the whole-pool pick made on EARLIER only reads LATER $267,843 with weekly DD -$18,729; the all-months pick reads LATER $780,199 with DD -$19,475 (section 3). (4) 4-pt comparison, section 1 and 2 tables (only cells with a 4-pt exact twin): see the last columns; sums are printed under each table. A step marked NO in the greedy log did not satisfy "weekly max DD and worst week not worse" and used best income / DD. Re-run: python3 code/irj/IRJ_ten.py (new exact sets: manifest rows in /mnt/l2/l2vast/_dynexit/IR_manifest_*.tsv, or ladder names TL3_DX_<NY|AS|NP>_IRL_<code>_<T>_<S>_A and the catalog).

## 1. The ten, run-merged-CONFIRMED pool only (IRX / IRC sets): 100 books available

### Greedy on the joint sleeve (confirmed pool)

| book | trades | net | per month (41 months with data) | weekly max DD | worst week | worst day | full stops | bell-exit losses | largest loss | positive weeks / months (all) | positive weeks EARLIER/LATER | EARLIER net | LATER net | weekly DD EARLIER | weekly DD LATER |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. IRX_H011 [Asia wrenko 25/90 wrenko_20] | 2880 | $363,912 | $8,876 | -$14,823 | -$11,016 | -$13,177 | 307 | 485 | -$3,730 | 63% / 76% | 62%/66% | $155,829 | $208,083 | -$14,563 | -$13,417 |
| 2. IRX_F019 [NY AM dlt 20/60 dlt_70] | 8679 | $534,867 | $13,046 | -$33,749 | -$20,753 | -$14,008 | 1769 | 421 | -$2,480 | 66% / 71% | 68%/60% | $424,838 | $110,030 | -$29,327 | -$33,749 |
| 3. IRL_N9_10_120 [NY AM med_dltor 10/120 bands_keltner] | 611 | $82,866 | $2,021 | -$10,349 | -$4,815 | -$4,815 | 18 | 39 | -$4,815 | 74% / 79% | 74%/75% | $67,036 | $15,830 | -$7,574 | -$10,349 |
| 4. IRL_A6_12_200 [Asia IRX_AS11 T12 S 12/200 ?] | 780 | $79,195 | $1,932 | -$14,634 | -$6,584 | -$8,015 | 9 | 117 | -$8,015 | 66% / 76% | 67%/64% | $51,196 | $27,999 | -$12,907 | -$14,634 |
| 5. IRL_N6_10_100 [NY AM dol 10/100 bands_atrchan] | 326 | $41,299 | $1,007 | -$9,201 | -$7,479 | -$4,010 | 11 | 19 | -$4,010 | 69% / 69% | 69%/68% | $25,488 | $15,811 | -$9,201 | -$3,624 |
| 6. IRL_NP_20_200 [NY PM dol 20/200 structure_on_reject] | 157 | $28,420 | $693 | -$13,739 | -$7,985 | -$7,995 | 3 | 27 | -$7,995 | 45% / 62% | 45%/43% | $4,711 | $23,710 | -$13,739 | -$2,494 |
| 7. IRL_A2_10_150 [Asia IRX_AS02 T10 S 10/150 ?] | 419 | $28,909 | $705 | -$12,263 | -$7,029 | -$5,965 | 4 | 71 | -$5,965 | 66% / 67% | 62%/74% | $17,851 | $11,058 | -$12,263 | -$10,605 |
| 8. IRX_NP02 [NY PM tik 25/150 bands_keltner] | 190 | $49,576 | $1,209 | -$8,908 | -$6,010 | -$6,045 | 4 | 42 | -$6,045 | 43% / 62% | 41%/45% | $31,697 | $17,879 | -$8,908 | -$5,958 |
| 9. IRX_H003 [Asia vsess 25/150 vsess_200] | 1661 | $200,537 | $4,891 | -$22,997 | -$15,947 | -$11,967 | 71 | 356 | -$6,075 | 61% / 62% | 59%/64% | $96,762 | $103,775 | -$20,705 | -$22,997 |
| 10. IRX_AS07 [Asia dib 15/150 levels_fib60] | 440 | $70,606 | $1,722 | -$9,431 | -$6,025 | -$6,025 | 8 | 69 | -$6,025 | 63% / 74% | 62%/66% | $36,422 | $34,184 | -$7,760 | -$9,120 |
| **THE 10 SELECTED (sum, 2 lots each)** | 16143 | $1,480,186 | $36,102 | -$14,702 | -$14,527 | -$17,496 | 2204 | 1646 | -$8,015 | 76% / 100% | 73%/83% | $911,829 | $568,357 | -$14,702 | -$14,527 |

Greedy log (book, joint income, joint weekly max DD, joint worst week, met the "no worse DD / worst week" rule): IRX_H011 $363,912 / -$14,823 / -$11,016 / yes; IRX_F019 $898,779 / -$21,354 / -$12,339 / NO; IRL_N9_10_120 $981,644 / -$18,627 / -$12,214 / yes; IRL_A6_12_200 $1,060,839 / -$17,851 / -$11,273 / yes; IRL_N6_10_100 $1,102,138 / -$17,225 / -$11,061 / yes; IRL_NP_20_200 $1,130,559 / -$16,454 / -$10,780 / yes; IRL_A2_10_150 $1,159,468 / -$15,468 / -$10,767 / yes; IRX_NP02 $1,209,043 / -$14,892 / -$12,716 / NO; IRX_H003 $1,409,580 / -$14,743 / -$14,743 / NO; IRX_AS07 $1,480,186 / -$14,702 / -$14,527 / yes

Pairwise daily-P&L correlation among the ten: mean -0.000, max 0.132, min -0.145. Same-day full stops: 734 days with >=1 stop, 241 days with 2+ books stopped, max 5 at once. **Worst-case simultaneous opens: 5 of the ten books (10 lots) at the same time.** Correlation of the ten with the build: 0.094. Per session: Asia 5, London 0, NY AM 3, NY PM 2.

| book (target T) vs same cell at 4 pt | net at T | weekly DD at T | net / DD at T | net at 4 pt | weekly DD at 4 pt | net / DD at 4 pt |
|---|---|---|---|---|---|---|
| IRX_H011 25/90 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_F019 20/60 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRL_N9_10_120 10/120 -> TL3_DX_NY_IRX_P200_4_120_A | $82,866 | -$10,349 | 8.0 | $41,572 | -$6,819 | 6.1 |
| IRL_A6_12_200 12/200 -> TL3_DX_AS_IRL_A6_4_200_A | $79,195 | -$14,634 | 5.4 | $42,355 | -$13,584 | 3.1 |
| IRL_N6_10_100 10/100 -> TL3_DX_NY_IRL_N6_4_100_A | $41,299 | -$9,201 | 4.5 | $37,201 | -$3,864 | 9.6 |
| IRL_NP_20_200 20/200 -> TL3_DX_NP_IRL_NP_4_200_A | $28,420 | -$13,739 | 2.1 | $14,246 | -$4,374 | 3.3 |
| IRL_A2_10_150 10/150 -> TL3_DX_AS_IRL_A2_4_150_A | $28,909 | -$12,263 | 2.4 | $18,036 | -$5,348 | 3.4 |
| IRX_NP02 25/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_H003 25/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_AS07 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |

Pairs with a 4-pt twin: 5. Net at T / net at 4 pt: median 1.9x. Dollar weekly DD at T larger than at 4 pt in 5 of 5 (median 2.3x); net / DD better at T in 2 of 5. (Exact engine, 2 lots, all 42 months.)

## 2. The ten, whole pool (adds IRN_ / IR_ sets whose run-merged buildability is not confirmed)

### Greedy on the joint sleeve (whole pool)

| book | trades | net | per month (41 months with data) | weekly max DD | worst week | worst day | full stops | bell-exit losses | largest loss | positive weeks / months (all) | positive weeks EARLIER/LATER | EARLIER net | LATER net | weekly DD EARLIER | weekly DD LATER |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. IRX_H011 [Asia wrenko 25/90 wrenko_20] | 2880 | $363,912 | $8,876 | -$14,823 | -$11,016 | -$13,177 | 307 | 485 | -$3,730 | 63% / 76% | 62%/66% | $155,829 | $208,083 | -$14,563 | -$13,417 |
| 2. IRN_NP003 [NY PM pnf 12/150 levels_vwap, run-merged NOT confirmed] | 657 | $95,900 | $2,339 | -$14,034 | -$6,714 | -$7,091 | 13 | 68 | -$6,125 | 64% / 79% | 63%/68% | $50,610 | $45,291 | -$14,034 | -$6,376 |
| 3. IRN_AS039 [Asia tsf 20/120 bands_atrchan, run-merged NOT confirmed] | 309 | $65,564 | $1,599 | -$10,973 | -$4,775 | -$4,790 | 7 | 77 | -$4,790 | 57% / 62% | 53%/68% | $30,137 | $35,427 | -$8,115 | -$7,964 |
| 4. IRX_H005 [NY AM trend 25/120 trend_20] | 3188 | $509,065 | $12,416 | -$38,950 | -$16,331 | -$14,124 | 311 | 313 | -$4,845 | 67% / 71% | 67%/66% | $281,909 | $227,156 | -$38,950 | -$33,029 |
| 5. IRX_H016 [Asia cusum 20/120 cusum_28] | 878 | $123,971 | $3,024 | -$22,000 | -$13,163 | -$9,259 | 37 | 182 | -$4,840 | 63% / 69% | 63%/60% | $91,860 | $32,111 | -$12,806 | -$22,000 |
| 6. IRL_A6_15_200 [Asia IRX_AS11 T15 S 15/200 ?] | 768 | $92,566 | $2,258 | -$17,243 | -$11,584 | -$8,015 | 9 | 138 | -$8,015 | 63% / 67% | 61%/68% | $60,090 | $32,476 | -$14,182 | -$17,243 |
| 7. IRL_N9_15_120 [NY AM med_dltor 15/120 bands_keltner] | 576 | $121,769 | $2,970 | -$7,765 | -$5,354 | -$4,815 | 21 | 56 | -$4,815 | 70% / 74% | 70%/72% | $93,732 | $28,037 | -$7,013 | -$7,349 |
| 8. IRX_LO02 [London vol 15/150 barnative_profile] | 693 | $87,342 | $2,130 | -$12,423 | -$5,169 | -$6,015 | 9 | 136 | -$6,015 | 63% / 64% | 61%/66% | $52,823 | $34,519 | -$7,845 | -$12,423 |
| 9. IRX_F019 [NY AM dlt 20/60 dlt_70] | 8679 | $534,867 | $13,046 | -$33,749 | -$20,753 | -$14,008 | 1769 | 421 | -$2,480 | 66% / 71% | 68%/60% | $424,838 | $110,030 | -$29,327 | -$33,749 |
| 10. IRX_H019 [Asia cdr 20/90 cdr_160] | 461 | $75,658 | $1,845 | -$12,881 | -$8,393 | -$6,689 | 35 | 79 | -$3,670 | 65% / 71% | 62%/74% | $48,587 | $27,070 | -$11,234 | -$12,881 |
| **THE 10 SELECTED (sum, 2 lots each)** | 19089 | $2,070,613 | $50,503 | -$17,948 | -$17,948 | -$22,849 | 2518 | 1955 | -$8,015 | 79% / 98% | 79%/79% | $1,290,415 | $780,199 | -$17,948 | -$19,475 |

Greedy log (book, joint income, joint weekly max DD, joint worst week, met the "no worse DD / worst week" rule): IRX_H011 $363,912 / -$14,823 / -$11,016 / yes; IRN_NP003 $459,812 / -$12,248 / -$11,016 / yes; IRN_AS039 $525,376 / -$11,393 / -$11,016 / yes; IRX_H005 $1,034,441 / -$20,473 / -$20,150 / NO; IRX_H016 $1,158,412 / -$19,431 / -$18,423 / yes; IRL_A6_15_200 $1,250,978 / -$18,705 / -$16,317 / yes; IRL_N9_15_120 $1,372,747 / -$18,662 / -$14,331 / yes; IRX_LO02 $1,460,089 / -$17,894 / -$13,508 / yes; IRX_F019 $1,994,956 / -$19,634 / -$19,634 / NO; IRX_H019 $2,070,613 / -$17,948 / -$17,948 / yes

Pairwise daily-P&L correlation among the ten: mean 0.019, max 0.139, min -0.077. Same-day full stops: 751 days with >=1 stop, 357 days with 2+ books stopped, max 6 at once. **Worst-case simultaneous opens: 5 of the ten books (10 lots) at the same time.** Correlation of the ten with the build: 0.167. Per session: Asia 5, London 1, NY AM 3, NY PM 1.

| book (target T) vs same cell at 4 pt | net at T | weekly DD at T | net / DD at T | net at 4 pt | weekly DD at 4 pt | net / DD at 4 pt |
|---|---|---|---|---|---|---|
| IRX_H011 25/90 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRN_NP003 12/150 -> IR_NP08 4/150 | $95,900 | -$14,034 | 6.8 | $65,543 | -$8,193 | 8.0 |
| IRN_AS039 20/120 -> IRN_AS035 4/120 | $65,564 | -$10,973 | 6.0 | $24,055 | -$5,535 | 4.3 |
| IRX_H005 25/120 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_H016 20/120 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRL_A6_15_200 15/200 -> TL3_DX_AS_IRL_A6_4_200_A | $92,566 | -$17,243 | 5.4 | $42,355 | -$13,584 | 3.1 |
| IRL_N9_15_120 15/120 -> TL3_DX_NY_IRX_P200_4_120_A | $121,769 | -$7,765 | 15.7 | $41,572 | -$6,819 | 6.1 |
| IRX_LO02 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_F019 20/60 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_H019 20/90 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |

Pairs with a 4-pt twin: 4. Net at T / net at 4 pt: median 2.5x. Dollar weekly DD at T larger than at 4 pt in 4 of 4 (median 1.5x); net / DD better at T in 3 of 4. (Exact engine, 2 lots, all 42 months.)

## 3. SELECTION CHECK: greedy on EARLIER months only (to 2025-09), then read LATER

**confirmed pool** (overlap of the two tens: 3 books)

| pick | books | EARLIER net | EARLIER weekly DD | LATER net | LATER weekly DD | LATER worst week |
|---|---|---|---|---|---|---|
| pick on EARLIER only | IRL_N9_12_100, IRX_H002, IRL_A6_20_200, IRX_F019, IRX_F001, IRX_H016, IRX_AS07, IRL_A2_15_120, IRL_N6_25_100, IRX_H011 | $1,329,015 | -$13,831 | $584,167 | -$41,762 | -$31,218 |
| pick on ALL months | IRX_H011, IRX_F019, IRL_N9_10_120, IRL_A6_12_200, IRL_N6_10_100, IRL_NP_20_200, IRL_A2_10_150, IRX_NP02, IRX_H003, IRX_AS07 | $911,829 | -$14,702 | $568,357 | -$14,527 | -$14,527 |

**whole pool** (overlap of the two tens: 3 books)

| pick | books | EARLIER net | EARLIER weekly DD | LATER net | LATER weekly DD | LATER worst week |
|---|---|---|---|---|---|---|
| pick on EARLIER only | IRL_N9_12_100, IRN_AS008, IRL_A2_25_150, IRX_H016, IRN_NP016, IRN_AS041, IRX_H019, IRL_A6_15_200, IRN_AS040, IRL_N6_20_150 | $491,469 | -$6,449 | $267,843 | -$18,729 | -$10,308 |
| pick on ALL months | IRX_H011, IRN_NP003, IRN_AS039, IRX_H005, IRX_H016, IRL_A6_15_200, IRL_N9_15_120, IRX_LO02, IRX_F019, IRX_H019 | $1,290,415 | -$17,948 | $780,199 | -$19,475 | -$17,263 |

## 4. Candidates (all 133 eligible, EARLIER / LATER net at 2 lots)

| set | session | bar | trigger | T/S | trades | EARLIER | LATER | run-merged confirmed |
|---|---|---|---|---|---|---|---|---|
| IRX_F019 | NY AM | dlt | dlt_70 | 20/60 | 8679 | $424,838 | $110,030 | yes |
| IRX_H005 | NY AM | trend | trend_20 | 25/120 | 3188 | $281,909 | $227,156 | yes |
| IRX_H018 | NY AM | cusum | cusum_28 | 25/120 | 2300 | $294,174 | $119,962 | yes |
| IRX_H011 | Asia | wrenko | wrenko_20 | 25/90 | 2880 | $155,829 | $208,083 | yes |
| IRX_H012 | Asia | trend | trend_20 | 25/90 | 2881 | $154,918 | $197,869 | yes |
| IRX_F001 | NY AM | vsess | vsess_30 | 25/90 | 2353 | $263,178 | $31,465 | yes |
| IRX_F028 | NY AM | dib | dib_70000 | 25/90 | 1612 | $152,647 | $80,368 | yes |
| IRX_H002 | Asia | mom | mom_20 | 25/150 | 2115 | $156,747 | $65,340 | yes |
| IRX_H003 | Asia | vsess | vsess_200 | 25/150 | 1661 | $96,762 | $103,775 | yes |
| IRX_H008 | NY AM | vsess | vsess_80 | 20/90 | 1324 | $157,451 | $33,043 | yes |
| IRX_F024 | NY AM | vsess | vsess_80 | 25/90 | 1368 | $128,071 | $50,152 | yes |
| IRX_H014 | NY AM | mom | mom_20 | 25/150 | 3753 | $135,859 | $38,482 | yes |
| IRX_H017 | Asia | mom | mom_20 | 15/90 | 3097 | $114,538 | $34,213 | yes |
| IRL_N9_20_100 | NY AM | med_dltor | trig_bands_keltner | 20/100 | 562 | $112,405 | $32,655 | yes |
| IRX_H009 | Asia | vol | vol_750 | 20/120 | 1578 | $102,281 | $42,494 | yes |
| IRL_N9_20_120 | NY AM | med_dltor | trig_bands_keltner | 20/120 | 561 | $110,845 | $30,105 | yes |
| IRL_N9_20_200 | NY AM | med_dltor | trig_bands_keltner | 20/200 | 558 | $102,005 | $31,169 | yes |
| IRL_N9_25_200 | NY AM | med_dltor | trig_bands_keltner | 25/200 | 539 | $109,790 | $22,617 | yes |
| IRL_N9_20_150 | NY AM | med_dltor | trig_bands_keltner | 20/150 | 558 | $102,620 | $29,704 | yes |
| IRL_N9_25_100 | NY AM | med_dltor | trig_bands_keltner | 25/100 | 544 | $111,671 | $19,658 | yes |
| IRL_N9_25_120 | NY AM | med_dltor | trig_bands_keltner | 25/120 | 543 | $107,435 | $17,673 | yes |
| IRX_H016 | Asia | cusum | cusum_28 | 20/120 | 878 | $91,860 | $32,111 | yes |
| IRN_LO004 | London | tsf | trig_levels_ob5 | 20/150 | 973 | $99,013 | $24,259 | no |
| IRL_N9_15_200 | NY AM | med_dltor | trig_bands_keltner | 15/200 | 573 | $92,427 | $30,707 | yes |
| IRL_N9_25_150 | NY AM | med_dltor | trig_bands_keltner | 25/150 | 540 | $105,225 | $16,728 | yes |
| IRL_N9_15_120 | NY AM | med_dltor | trig_bands_keltner | 15/120 | 576 | $93,732 | $28,037 | yes |
| IRL_N9_15_100 | NY AM | med_dltor | trig_bands_keltner | 15/100 | 576 | $90,812 | $28,577 | yes |
| IRL_A6_20_200 | Asia | IRX_AS11 T20 S | ? | 20/200 | 757 | $73,502 | $43,915 | yes |
| IRL_N9_15_150 | NY AM | med_dltor | trig_bands_keltner | 15/150 | 574 | $82,892 | $31,767 | yes |
| IRL_A6_20_100 | Asia | IRX_AS11 T20 S | ? | 20/100 | 777 | $57,394 | $54,654 | yes |
| IRX_F030 | Asia | vsess | vsess_30 | 12/60 | 2517 | $87,333 | $24,688 | yes |
| IRN_AS031 | Asia | cusum | trig_levels_opens | 15/120 | 723 | $37,600 | $68,316 | no |
| IRL_A6_20_150 | Asia | IRX_AS11 T20 S | ? | 20/150 | 762 | $59,228 | $46,131 | yes |
| IRN_AS019 | Asia | cusum | trig_levels_opens | 15/120 | 722 | $37,015 | $68,316 | no |
| IRN_AS029 | Asia | cusum | trig_levels_opens | 12/120 | 775 | $34,079 | $68,149 | no |
| IRN_AS017 | Asia | cusum | trig_levels_opens | 12/120 | 774 | $33,614 | $68,149 | no |
| IRL_N9_12_120 | NY AM | med_dltor | trig_bands_keltner | 12/120 | 594 | $77,042 | $20,673 | yes |
| IRL_N9_12_100 | NY AM | med_dltor | trig_bands_keltner | 12/100 | 594 | $74,527 | $21,823 | yes |
| IRN_NP003 | NY PM | pnf | trig_levels_vwap | 12/150 | 657 | $50,610 | $45,291 | no |
| IRN_NY011 | NY AM | t3_bmsgq | trig_structure_libpattern | 15/150 | 722 | $66,830 | $28,491 | no |
| IRL_N9_12_200 | NY AM | med_dltor | trig_bands_keltner | 12/200 | 591 | $68,786 | $25,953 | yes |
| IRN_AS032 | Asia | cusum | trig_levels_opens | 15/150 | 721 | $39,774 | $54,071 | no |
| IRN_AS020 | Asia | cusum | trig_levels_opens | 15/150 | 720 | $39,189 | $54,071 | no |
| IRL_A6_15_200 | Asia | IRX_AS11 T15 S | ? | 15/200 | 768 | $60,090 | $32,476 | yes |
| IRN_AS030 | Asia | cusum | trig_levels_opens | 12/150 | 773 | $34,814 | $57,654 | no |
| IRN_AS018 | Asia | cusum | trig_levels_opens | 12/150 | 772 | $34,348 | $57,654 | no |
| IRL_N9_12_150 | NY AM | med_dltor | trig_bands_keltner | 12/150 | 592 | $66,341 | $25,483 | yes |
| IRL_A6_25_200 | Asia | IRX_AS11 T25 S | ? | 25/200 | 730 | $62,259 | $26,000 | yes |
| IRX_LO02 | London | vol | trig_barnative_profile | 15/150 | 693 | $52,823 | $34,519 | yes |
| IRL_A6_15_120 | Asia | IRX_AS11 T15 S | ? | 15/120 | 779 | $45,756 | $40,284 | yes |
| IRN_NY010 | NY AM | t3_bmsgq | trig_structure_libpattern | 12/150 | 731 | $63,238 | $21,621 | no |
| IRL_N9_10_120 | NY AM | med_dltor | trig_bands_keltner | 10/120 | 611 | $67,036 | $15,830 | yes |
| IRL_N9_10_200 | NY AM | med_dltor | trig_bands_keltner | 10/200 | 608 | $60,610 | $21,264 | yes |
| IRX_G002 | London | vol | trig_barnative_profile | 15/150 | 730 | $45,491 | $35,728 | yes |
| IRL_N6_25_200 | NY AM | dol | trig_bands_atrchan | 25/200 | 307 | $42,139 | $38,765 | yes |
| IRL_N9_10_100 | NY AM | med_dltor | trig_bands_keltner | 10/100 | 611 | $63,766 | $16,160 | yes |
| IRN_AS027 | Asia | cusum | trig_levels_opens | 10/120 | 791 | $29,007 | $50,896 | no |
| IRN_AS015 | Asia | cusum | trig_levels_opens | 10/120 | 790 | $28,622 | $50,896 | no |
| IRN_AS041 | Asia | tsf | trig_bands_atrchan | 25/150 | 307 | $41,962 | $37,316 | no |
| IRL_A6_12_200 | Asia | IRX_AS11 T12 S | ? | 12/200 | 780 | $51,196 | $27,999 | yes |
| IRL_N9_10_150 | NY AM | med_dltor | trig_bands_keltner | 10/150 | 609 | $57,655 | $20,904 | yes |
| IRL_A6_15_100 | Asia | IRX_AS11 T15 S | ? | 15/100 | 786 | $41,406 | $36,990 | yes |
| IRN_AS040 | Asia | tsf | trig_bands_atrchan | 20/150 | 309 | $35,572 | $42,107 | no |
| IRL_A6_25_100 | Asia | IRX_AS11 T25 S | ? | 25/100 | 756 | $47,596 | $28,066 | yes |
| IRX_H019 | Asia | cdr | cdr_160 | 20/90 | 461 | $48,587 | $27,070 | yes |
| IRN_AS008 | Asia | tsf | trig_barnative_avwap | 10/150 | 403 | $33,578 | $41,646 | no |
| IRL_N6_25_120 | NY AM | dol | trig_bands_atrchan | 25/120 | 307 | $43,894 | $30,680 | yes |
| IRN_NY009 | NY AM | t3_bmsgq | trig_structure_libpattern | 10/150 | 735 | $50,959 | $23,232 | no |
| IRL_N6_25_150 | NY AM | dol | trig_bands_atrchan | 25/150 | 307 | $45,989 | $27,790 | yes |
| IRN_AS028 | Asia | cusum | trig_levels_opens | 10/150 | 789 | $29,821 | $42,316 | no |
| IRN_AS016 | Asia | cusum | trig_levels_opens | 10/150 | 788 | $29,436 | $42,316 | no |
| IRX_AS07 | Asia | dib | trig_levels_fib60 | 15/150 | 440 | $36,422 | $34,184 | yes |
| IRL_A6_12_120 | Asia | IRX_AS11 T12 S | ? | 12/120 | 789 | $34,082 | $35,976 | yes |
| IRL_A6_12_150 | Asia | IRX_AS11 T12 S | ? | 12/150 | 785 | $41,227 | $28,055 | yes |
| IRN_AS039 | Asia | tsf | trig_bands_atrchan | 20/120 | 309 | $30,137 | $35,427 | no |
| IRL_A6_25_120 | Asia | IRX_AS11 T25 S | ? | 25/120 | 748 | $48,280 | $17,034 | yes |
| IRN_NP017 | NY PM | nbtop_NYPM | drb_2000 | 15/150 | 518 | $38,053 | $27,203 | no |
| IRX_H010 | Asia | vsess | vsess_120 | 20/120 | 2446 | $24,025 | $38,778 | yes |
| IRN_NP025 | NY PM | time_m | trig_trend_ma_ema | 12/150 | 497 | $42,098 | $20,181 | no |
| IRN_NP033 | NY PM | time_m | trig_trend_ma_ema | 12/150 | 497 | $42,098 | $20,181 | no |
| IRL_N6_25_100 | NY AM | dol | trig_bands_atrchan | 25/100 | 310 | $31,665 | $29,675 | yes |
| IRN_AS038 | Asia | tsf | trig_bands_atrchan | 15/150 | 310 | $24,502 | $34,827 | no |
| IRL_A6_10_200 | Asia | IRX_AS11 T10 S | ? | 10/200 | 788 | $40,888 | $18,245 | yes |
| IRL_N6_20_200 | NY AM | dol | trig_bands_atrchan | 20/200 | 309 | $37,654 | $21,230 | yes |
| IRL_N6_20_120 | NY AM | dol | trig_bands_atrchan | 20/120 | 309 | $39,039 | $13,295 | yes |
| IRN_AS037 | Asia | tsf | trig_bands_atrchan | 15/120 | 310 | $19,267 | $32,592 | no |
| IRL_A6_10_150 | Asia | IRX_AS11 T10 S | ? | 10/150 | 792 | $30,918 | $20,585 | yes |
| IRL_N6_20_150 | NY AM | dol | trig_bands_atrchan | 20/150 | 309 | $42,064 | $9,255 | yes |
| IRL_A6_10_120 | Asia | IRX_AS11 T10 S | ? | 10/120 | 796 | $23,888 | $25,861 | yes |
| IRX_NP02 | NY PM | tik | trig_bands_keltner | 25/150 | 190 | $31,697 | $17,879 | yes |
| IRN_NP023 | NY PM | time_m | trig_trend_ma_ema | 10/120 | 497 | $28,178 | $18,731 | no |
| IRN_NP031 | NY PM | time_m | trig_trend_ma_ema | 10/120 | 497 | $28,178 | $18,731 | no |
| IRN_AS036 | Asia | tsf | trig_bands_atrchan | 12/150 | 310 | $13,262 | $31,457 | no |
| IRL_N6_20_100 | NY AM | dol | trig_bands_atrchan | 20/100 | 312 | $31,510 | $13,070 | yes |
| IRL_A2_25_150 | Asia | IRX_AS02 T25 S | ? | 25/150 | 389 | $35,585 | $8,465 | yes |
| IRX_F031 | Asia | vsess | vsess_30 | 25/150 | 389 | $35,585 | $8,465 | yes |
| IRL_N6_10_150 | NY AM | dol | trig_bands_atrchan | 10/150 | 325 | $25,463 | $18,386 | yes |
| IRL_N6_12_150 | NY AM | dol | trig_bands_atrchan | 12/150 | 316 | $24,321 | $19,070 | yes |
| IRX_H013 | NY AM | swing_atr | swing_atr_0.25 | 12/90 | 465 | $43,158 | $166 | yes |
| IRN_NP016 | NY PM | nbtop_NYPM | drb_2000 | 10/150 | 544 | $27,645 | $15,574 | no |
| IRL_N6_10_200 | NY AM | dol | trig_bands_atrchan | 10/200 | 325 | $22,908 | $19,586 | yes |
| IRL_N6_10_100 | NY AM | dol | trig_bands_atrchan | 10/100 | 326 | $25,488 | $15,811 | yes |
| IRL_N6_12_200 | NY AM | dol | trig_bands_atrchan | 12/200 | 316 | $19,851 | $20,270 | yes |
| IRL_N6_10_120 | NY AM | dol | trig_bands_atrchan | 10/120 | 325 | $23,763 | $14,381 | yes |
| IRN_NP024 | NY PM | time_m | trig_trend_ma_ema | 10/150 | 497 | $22,783 | $14,481 | no |
| IRN_NP032 | NY PM | time_m | trig_trend_ma_ema | 10/150 | 497 | $22,783 | $14,481 | no |
| IRL_N6_12_100 | NY AM | dol | trig_bands_atrchan | 12/100 | 319 | $17,362 | $17,930 | yes |
| IRL_A2_25_120 | Asia | IRX_AS02 T25 S | ? | 25/120 | 393 | $32,710 | $2,366 | yes |
| IRL_N6_12_120 | NY AM | dol | trig_bands_atrchan | 12/120 | 316 | $18,616 | $15,565 | yes |
| IRL_A2_10_150 | Asia | IRX_AS02 T10 S | ? | 10/150 | 419 | $17,851 | $11,058 | yes |
| IRL_NP_20_200 | NY PM | dol | trig_structure_on_reject | 20/200 | 157 | $4,711 | $23,710 | yes |
| IRL_A2_15_120 | Asia | IRX_AS02 T15 S | ? | 15/120 | 405 | $20,448 | $7,542 | yes |
| IRL_A2_10_120 | Asia | IRX_AS02 T10 S | ? | 10/120 | 420 | $15,356 | $11,878 | yes |
| IRL_NP_20_150 | NY PM | dol | trig_structure_on_reject | 20/150 | 158 | $2,436 | $23,710 | yes |
| IRL_NP_20_120 | NY PM | dol | trig_structure_on_reject | 20/120 | 158 | $9,721 | $16,025 | yes |
| IRL_NP_20_100 | NY PM | dol | trig_structure_on_reject | 20/100 | 158 | $8,951 | $16,740 | yes |
| IRL_A2_10_200 | Asia | IRX_AS02 T10 S | ? | 10/200 | 418 | $13,481 | $9,728 | yes |
| IRL_N6_15_200 | NY AM | dol | trig_bands_atrchan | 15/200 | 312 | $5,260 | $17,155 | yes |
| IRL_NP_25_120 | NY PM | dol | trig_structure_on_reject | 25/120 | 156 | $3,960 | $15,830 | yes |
| IRL_N6_15_150 | NY AM | dol | trig_bands_atrchan | 15/150 | 312 | $9,670 | $9,385 | yes |
| IRL_A2_15_200 | Asia | IRX_AS02 T15 S | ? | 15/200 | 401 | $18,372 | $201 | yes |
| IRL_NP_12_200 | NY PM | dol | trig_structure_on_reject | 12/200 | 163 | $5,432 | $12,390 | yes |
| IRL_A2_12_120 | Asia | IRX_AS02 T12 S | ? | 12/120 | 413 | $6,955 | $9,332 | yes |
| IRL_NP_10_200 | NY PM | dol | trig_structure_on_reject | 10/200 | 165 | $7,213 | $9,030 | yes |
| IRL_N6_15_100 | NY AM | dol | trig_bands_atrchan | 15/100 | 315 | $8,296 | $7,710 | yes |
| IRL_A2_12_150 | Asia | IRX_AS02 T12 S | ? | 12/150 | 412 | $9,449 | $6,092 | yes |
| IRL_NP_25_100 | NY PM | dol | trig_structure_on_reject | 25/100 | 156 | $440 | $14,600 | yes |
| IRN_LO018 | London | vol | trig_trend_ma_ema | 15/150 | 991 | $11,450 | $3,122 | no |
| IRL_N6_15_120 | NY AM | dol | trig_bands_atrchan | 15/120 | 312 | $6,845 | $6,930 | yes |
| IRL_NP_15_120 | NY PM | dol | trig_structure_on_reject | 15/120 | 160 | $1,626 | $8,815 | yes |
| IRL_NP_12_120 | NY PM | dol | trig_structure_on_reject | 12/120 | 163 | $3,442 | $5,025 | yes |
| IRL_A2_12_200 | Asia | IRX_AS02 T12 S | ? | 12/200 | 410 | $4,999 | $447 | yes |
| IRL_NP_10_120 | NY PM | dol | trig_structure_on_reject | 10/120 | 165 | $2,128 | $1,745 | yes |