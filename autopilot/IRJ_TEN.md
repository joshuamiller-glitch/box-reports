# IRJ_TEN (W-IRJ, order 1708Z): ten inverted-R books, targets 10-25 pt, chosen on the JOINT sleeve

**Label: EXACT ENGINE** (engine trades p484 = gross - $4.84 x lots, 2 lots, trading date ET+7h, 42 months, Nov 2025 absent from the engine and excluded from week / month counts). EARLIER = 2023-04..2025-09, LATER = 2025-10..2026-10 (forward). Weekly = Monday-based. Selection = IN SAMPLE on all months (the SELECTION CHECK below picks on EARLIER only and reads LATER). Pool: 86 completed exact sets with manifest target 10-25 pt; 76 pass the gates (>= 100 trades, positive EARLIER and LATER at 2 lots alone). "run-merged confirmed" = an IRX_ / IRC_ set (IRX built it on run-merged prints); the other sets (IRN_ sized variants of the IR2 manifest, IR_ / IRR_ books) are NOT confirmed buildable on a trades-with-side feed and are marked. The clean pick at 2025-06 / 2025-09 is NOT applied here (it exists for the IRX Asia / NY PM books only); full stops are reported, not a gate.

**ANSWER FIRST (exact engine, 2 lots per book; EARLIER 2023-04..2025-09, LATER 2025-10..2026-10; auto-generated each run).** (1) CONFIRMED pool (IRX / IRC / ladder IRL sets, run-merged): 8 books selected: IRL_N9_15_120, IRL_A2_10_150, IRX_AS07, IRL_N6_20_150, IRX_NP02, IRX_LO02, IRL_NP_25_120, IRL_A6_12_120. Together net $499,368 (EARLIER $312,631, LATER $186,737), weekly max DD -$17,144, worst week -$16,425; sessions Asia 3, London 1, NY AM 2, NY PM 2. (2) WHOLE pool (adds IRN_ sets whose run-merged buildability is NOT confirmed): 10 books: IRN_AS008, IRL_N9_15_120, IRL_NP_10_120, IRN_NP016, IRN_NY009, IRN_NP003, IRX_NP02, IRN_LO004, IRL_A2_10_150, IRL_N6_10_150. Together net $659,781 (EARLIER $432,675, LATER $227,106), weekly max DD -$10,616, worst week -$9,047; sessions Asia 2, London 1, NY AM 3, NY PM 4. NY AM sets scored at T 10-25 in the pool: 23. (3) Selection check: the whole-pool pick made on EARLIER only reads LATER $292,169 with weekly DD -$32,953; the all-months pick reads LATER $227,106 with DD -$7,110 (section 3). (4) 4-pt comparison, section 1 and 2 tables (only cells with a 4-pt exact twin): see the last columns; sums are printed under each table. A step marked NO in the greedy log did not satisfy "weekly max DD and worst week not worse" and used best income / DD. Re-run: python3 code/irj/IRJ_ten.py (new exact sets: manifest rows in /mnt/l2/l2vast/_dynexit/IR_manifest_*.tsv, or ladder names TL3_DX_<NY|AS|NP>_IRL_<code>_<T>_<S>_A and the catalog).

## 1. The ten, run-merged-CONFIRMED pool only (IRX / IRC sets): 43 books available

### Greedy on the joint sleeve (confirmed pool)

| book | trades | net | per month (41 months with data) | weekly max DD | worst week | worst day | full stops | bell-exit losses | largest loss | positive weeks / months (all) | positive weeks EARLIER/LATER | EARLIER net | LATER net | weekly DD EARLIER | weekly DD LATER |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. IRL_N9_15_120 [NY AM med_dltor 15/120 bands_keltner] | 576 | $121,769 | $2,970 | -$7,765 | -$5,354 | -$4,815 | 21 | 56 | -$4,815 | 70% / 74% | 70%/72% | $93,732 | $28,037 | -$7,013 | -$7,349 |
| 2. IRL_A2_10_150 [Asia IRX_AS02 T10 S 10/150 ?] | 419 | $28,909 | $705 | -$12,263 | -$7,029 | -$5,965 | 4 | 71 | -$5,965 | 66% / 67% | 62%/74% | $17,851 | $11,058 | -$12,263 | -$10,605 |
| 3. IRX_AS07 [Asia dib 15/150 levels_fib60] | 440 | $70,606 | $1,722 | -$9,431 | -$6,025 | -$6,025 | 8 | 69 | -$6,025 | 63% / 74% | 62%/66% | $36,422 | $34,184 | -$7,760 | -$9,120 |
| 4. IRL_N6_20_150 [NY AM dol 20/150 bands_atrchan] | 309 | $51,319 | $1,252 | -$11,457 | -$8,179 | -$6,000 | 8 | 50 | -$6,000 | 62% / 57% | 63%/58% | $42,064 | $9,255 | -$10,367 | -$11,457 |
| 5. IRX_NP02 [NY PM tik 25/150 bands_keltner] | 190 | $49,576 | $1,209 | -$8,908 | -$6,010 | -$6,045 | 4 | 42 | -$6,045 | 43% / 62% | 41%/45% | $31,697 | $17,879 | -$8,908 | -$5,958 |
| 6. IRX_LO02 [London vol 15/150 barnative_profile] | 693 | $87,342 | $2,130 | -$12,423 | -$5,169 | -$6,015 | 9 | 136 | -$6,015 | 63% / 64% | 61%/66% | $52,823 | $34,519 | -$7,845 | -$12,423 |
| 7. IRL_NP_25_120 [NY PM dol 25/120 structure_on_reject] | 156 | $19,790 | $483 | -$16,631 | -$4,810 | -$4,810 | 12 | 27 | -$4,810 | 41% / 50% | 41%/40% | $3,960 | $15,830 | -$16,631 | -$6,423 |
| 8. IRL_A6_12_120 [Asia IRX_AS11 T12 S 12/120 ?] | 789 | $70,057 | $1,709 | -$12,502 | -$6,074 | -$5,794 | 24 | 107 | -$4,815 | 63% / 69% | 64%/62% | $34,082 | $35,976 | -$12,502 | -$12,113 |
| **THE 8 SELECTED (sum, 2 lots each)** | 3572 | $499,368 | $12,180 | -$17,144 | -$16,425 | -$10,003 | 90 | 558 | -$6,045 | 74% / 88% | 73%/75% | $312,631 | $186,737 | -$17,144 | -$17,042 |

Greedy log (book, joint income, joint weekly max DD, joint worst week, met the "no worse DD / worst week" rule): IRL_N9_15_120 $121,769 / -$7,765 / -$5,354 / yes; IRL_A2_10_150 $150,678 / -$7,198 / -$7,198 / NO; IRX_AS07 $221,284 / -$10,803 / -$8,171 / NO; IRL_N6_20_150 $272,603 / -$10,006 / -$10,006 / NO; IRX_NP02 $322,179 / -$12,029 / -$9,195 / NO; IRX_LO02 $409,521 / -$13,545 / -$10,482 / NO; IRL_NP_25_120 $429,311 / -$14,122 / -$13,251 / NO; IRL_A6_12_120 $499,368 / -$17,144 / -$16,425 / NO

Pairwise daily-P&L correlation among the ten: mean -0.010, max 0.096, min -0.065. Same-day full stops: 82 days with >=1 stop, 7 days with 2+ books stopped, max 3 at once. **Worst-case simultaneous opens: 3 of the ten books (6 lots) at the same time.** Correlation of the ten with the build: 0.027. Per session: Asia 3, London 1, NY AM 2, NY PM 2.

| book (target T) vs same cell at 4 pt | net at T | weekly DD at T | net / DD at T | net at 4 pt | weekly DD at 4 pt | net / DD at 4 pt |
|---|---|---|---|---|---|---|
| IRL_N9_15_120 15/120 -> TL3_DX_NY_IRX_P200_4_120_A | $121,769 | -$7,765 | 15.7 | $41,572 | -$6,819 | 6.1 |
| IRL_A2_10_150 10/150 -> TL3_DX_AS_IRL_A2_4_150_A | $28,909 | -$12,263 | 2.4 | $18,036 | -$5,348 | 3.4 |
| IRX_AS07 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRL_N6_20_150 20/150 -> TL3_DX_NY_IRX_N6G2_A | $51,319 | -$11,457 | 4.5 | $41,356 | -$3,802 | 10.9 |
| IRX_NP02 25/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_LO02 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRL_NP_25_120 25/120 -> TL3_DX_NP_IRL_NP_4_120_A | $19,790 | -$16,631 | 1.2 | $12,076 | -$4,697 | 2.6 |
| IRL_A6_12_120 12/120 -> TL3_DX_AS_IRL_A6_4_120_A | $70,057 | -$12,502 | 5.6 | $37,481 | -$7,890 | 4.8 |

Pairs with a 4-pt twin: 5. Net at T / net at 4 pt: median 1.6x. Dollar weekly DD at T larger than at 4 pt in 5 of 5 (median 2.3x); net / DD better at T in 2 of 5. (Exact engine, 2 lots, all 42 months.)

## 2. The ten, whole pool (adds IRN_ / IR_ sets whose run-merged buildability is not confirmed)

### Greedy on the joint sleeve (whole pool)

| book | trades | net | per month (41 months with data) | weekly max DD | worst week | worst day | full stops | bell-exit losses | largest loss | positive weeks / months (all) | positive weeks EARLIER/LATER | EARLIER net | LATER net | weekly DD EARLIER | weekly DD LATER |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. IRN_AS008 [Asia tsf 10/150 barnative_avwap, run-merged NOT confirmed] | 403 | $75,224 | $1,835 | -$4,162 | -$3,663 | -$5,614 | 2 | 51 | -$6,000 | 66% / 81% | 60%/81% | $33,578 | $41,646 | -$3,427 | -$4,162 |
| 2. IRL_N9_15_120 [NY AM med_dltor 15/120 bands_keltner] | 576 | $121,769 | $2,970 | -$7,765 | -$5,354 | -$4,815 | 21 | 56 | -$4,815 | 70% / 74% | 70%/72% | $93,732 | $28,037 | -$7,013 | -$7,349 |
| 3. IRL_NP_10_120 [NY PM dol 10/120 structure_on_reject] | 165 | $3,873 | $94 | -$8,520 | -$4,810 | -$4,810 | 7 | 14 | -$4,810 | 48% / 67% | 50%/42% | $2,128 | $1,745 | -$8,520 | -$8,223 |
| 4. IRN_NP016 [NY PM nbtop_NYPM 10/150 drb_2000, run-merged NOT confirmed] | 544 | $43,219 | $1,054 | -$19,679 | -$5,619 | -$6,005 | 11 | 54 | -$6,015 | 70% / 64% | 73%/64% | $27,645 | $15,574 | -$16,784 | -$11,140 |
| 5. IRN_NY009 [NY AM t3_bmsgq 10/150 structure_libpattern, run-merged NOT confirmed] | 735 | $74,190 | $1,810 | -$19,814 | -$5,689 | -$6,010 | 13 | 62 | -$6,015 | 75% / 74% | 73%/79% | $50,959 | $23,232 | -$19,814 | -$9,507 |
| 6. IRN_NP003 [NY PM pnf 12/150 levels_vwap, run-merged NOT confirmed] | 657 | $95,900 | $2,339 | -$14,034 | -$6,714 | -$7,091 | 13 | 68 | -$6,125 | 64% / 79% | 63%/68% | $50,610 | $45,291 | -$14,034 | -$6,376 |
| 7. IRX_NP02 [NY PM tik 25/150 bands_keltner] | 190 | $49,576 | $1,209 | -$8,908 | -$6,010 | -$6,045 | 4 | 42 | -$6,045 | 43% / 62% | 41%/45% | $31,697 | $17,879 | -$8,908 | -$5,958 |
| 8. IRN_LO004 [London tsf 20/150 levels_ob5, run-merged NOT confirmed] | 973 | $123,271 | $3,007 | -$29,515 | -$7,778 | -$8,683 | 21 | 216 | -$6,030 | 61% / 62% | 63%/57% | $99,013 | $24,259 | -$11,529 | -$25,427 |
| 9. IRL_A2_10_150 [Asia IRX_AS02 T10 S 10/150 ?] | 419 | $28,909 | $705 | -$12,263 | -$7,029 | -$5,965 | 4 | 71 | -$5,965 | 66% / 67% | 62%/74% | $17,851 | $11,058 | -$12,263 | -$10,605 |
| 10. IRL_N6_10_150 [NY AM dol 10/150 bands_atrchan] | 325 | $43,849 | $1,069 | -$12,279 | -$8,579 | -$5,990 | 3 | 26 | -$5,990 | 69% / 74% | 69%/70% | $25,463 | $18,386 | -$12,279 | -$5,188 |
| **THE 10 SELECTED (sum, 2 lots each)** | 4987 | $659,781 | $16,092 | -$10,616 | -$9,047 | -$14,376 | 99 | 660 | -$6,125 | 74% / 98% | 74%/72% | $432,675 | $227,106 | -$10,616 | -$7,110 |

Greedy log (book, joint income, joint weekly max DD, joint worst week, met the "no worse DD / worst week" rule): IRN_AS008 $75,224 / -$4,162 / -$3,663 / yes; IRL_N9_15_120 $196,993 / -$6,930 / -$4,653 / NO; IRL_NP_10_120 $200,866 / -$7,586 / -$6,933 / NO; IRN_NP016 $244,085 / -$9,466 / -$6,543 / NO; IRN_NY009 $318,275 / -$9,305 / -$8,550 / NO; IRN_NP003 $414,176 / -$10,308 / -$9,535 / NO; IRX_NP02 $463,751 / -$9,936 / -$9,535 / yes; IRN_LO004 $587,023 / -$10,753 / -$10,604 / NO; IRL_A2_10_150 $615,932 / -$9,438 / -$9,438 / yes; IRL_N6_10_150 $659,781 / -$10,616 / -$9,047 / NO

Pairwise daily-P&L correlation among the ten: mean -0.001, max 0.097, min -0.063. Same-day full stops: 87 days with >=1 stop, 9 days with 2+ books stopped, max 3 at once. **Worst-case simultaneous opens: 3 of the ten books (6 lots) at the same time.** Correlation of the ten with the build: 0.046. Per session: Asia 2, London 1, NY AM 3, NY PM 4.

| book (target T) vs same cell at 4 pt | net at T | weekly DD at T | net / DD at T | net at 4 pt | weekly DD at 4 pt | net / DD at 4 pt |
|---|---|---|---|---|---|---|
| IRN_AS008 10/150 -> IR_AS07 4/150 | $75,224 | -$4,162 | 18.1 | $23,774 | -$6,861 | 3.5 |
| IRL_N9_15_120 15/120 -> TL3_DX_NY_IRX_P200_4_120_A | $121,769 | -$7,765 | 15.7 | $41,572 | -$6,819 | 6.1 |
| IRL_NP_10_120 10/120 -> TL3_DX_NP_IRL_NP_4_120_A | $3,873 | -$8,520 | 0.5 | $12,076 | -$4,697 | 2.6 |
| IRN_NP016 10/150 -> IR_NP02 4/150 | $43,219 | -$19,679 | 2.2 | $15,557 | -$16,090 | 1.0 |
| IRN_NY009 10/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRN_NP003 12/150 -> IR_NP08 4/150 | $95,900 | -$14,034 | 6.8 | $65,543 | -$8,193 | 8.0 |
| IRX_NP02 25/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRN_LO004 20/150 -> IR_LO06 4/150 | $123,271 | -$29,515 | 4.2 | $27,285 | -$21,198 | 1.3 |
| IRL_A2_10_150 10/150 -> TL3_DX_AS_IRL_A2_4_150_A | $28,909 | -$12,263 | 2.4 | $18,036 | -$5,348 | 3.4 |
| IRL_N6_10_150 10/150 -> TL3_DX_NY_IRX_N6G2_A | $43,849 | -$12,279 | 3.6 | $41,356 | -$3,802 | 10.9 |

Pairs with a 4-pt twin: 8. Net at T / net at 4 pt: median 2.2x. Dollar weekly DD at T larger than at 4 pt in 7 of 8 (median 1.6x); net / DD better at T in 4 of 8. (Exact engine, 2 lots, all 42 months.)

## 3. SELECTION CHECK: greedy on EARLIER months only (to 2025-09), then read LATER

**confirmed pool** (overlap of the two tens: 7 books)

| pick | books | EARLIER net | EARLIER weekly DD | LATER net | LATER weekly DD | LATER worst week |
|---|---|---|---|---|---|---|
| pick on EARLIER only | IRL_N9_15_120, IRL_A2_10_150, IRL_A6_20_150, IRX_LO02, IRL_N6_20_150, IRX_AS07, IRX_NP02, IRL_NP_25_120 | $337,777 | -$20,229 | $196,892 | -$25,053 | -$11,629 |
| pick on ALL months | IRL_N9_15_120, IRL_A2_10_150, IRX_AS07, IRL_N6_20_150, IRX_NP02, IRX_LO02, IRL_NP_25_120, IRL_A6_12_120 | $312,631 | -$17,144 | $186,737 | -$17,042 | -$12,383 |

**whole pool** (overlap of the two tens: 6 books)

| pick | books | EARLIER net | EARLIER weekly DD | LATER net | LATER weekly DD | LATER worst week |
|---|---|---|---|---|---|---|
| pick on EARLIER only | IRL_N9_15_120, IRN_AS008, IRL_A2_15_120, IRN_AS041, IRL_N6_10_150, IRN_AS032, IRN_AS040, IRN_LO004, IRN_NP016, IRN_NY009 | $468,146 | -$10,363 | $292,169 | -$32,953 | -$21,769 |
| pick on ALL months | IRN_AS008, IRL_N9_15_120, IRL_NP_10_120, IRN_NP016, IRN_NY009, IRN_NP003, IRX_NP02, IRN_LO004, IRL_A2_10_150, IRL_N6_10_150 | $432,675 | -$10,616 | $227,106 | -$7,110 | -$7,110 |

## 4. Candidates (all 76 eligible, EARLIER / LATER net at 2 lots)

| set | session | bar | trigger | T/S | trades | EARLIER | LATER | run-merged confirmed |
|---|---|---|---|---|---|---|---|---|
| IRL_N9_20_120 | NY AM | med_dltor | trig_bands_keltner | 20/120 | 561 | $110,845 | $30,105 | yes |
| IRL_N9_20_150 | NY AM | med_dltor | trig_bands_keltner | 20/150 | 558 | $102,620 | $29,704 | yes |
| IRL_N9_25_120 | NY AM | med_dltor | trig_bands_keltner | 25/120 | 543 | $107,435 | $17,673 | yes |
| IRN_LO004 | London | tsf | trig_levels_ob5 | 20/150 | 973 | $99,013 | $24,259 | no |
| IRL_N9_25_150 | NY AM | med_dltor | trig_bands_keltner | 25/150 | 540 | $105,225 | $16,728 | yes |
| IRL_N9_15_120 | NY AM | med_dltor | trig_bands_keltner | 15/120 | 576 | $93,732 | $28,037 | yes |
| IRL_N9_15_150 | NY AM | med_dltor | trig_bands_keltner | 15/150 | 574 | $82,892 | $31,767 | yes |
| IRN_AS031 | Asia | cusum | trig_levels_opens | 15/120 | 723 | $37,600 | $68,316 | no |
| IRL_A6_20_150 | Asia | IRX_AS11 T20 S | ? | 20/150 | 762 | $59,228 | $46,131 | yes |
| IRN_AS019 | Asia | cusum | trig_levels_opens | 15/120 | 722 | $37,015 | $68,316 | no |
| IRN_AS029 | Asia | cusum | trig_levels_opens | 12/120 | 775 | $34,079 | $68,149 | no |
| IRN_AS017 | Asia | cusum | trig_levels_opens | 12/120 | 774 | $33,614 | $68,149 | no |
| IRL_N9_12_120 | NY AM | med_dltor | trig_bands_keltner | 12/120 | 594 | $77,042 | $20,673 | yes |
| IRN_NP003 | NY PM | pnf | trig_levels_vwap | 12/150 | 657 | $50,610 | $45,291 | no |
| IRN_NY011 | NY AM | t3_bmsgq | trig_structure_libpattern | 15/150 | 722 | $66,830 | $28,491 | no |
| IRN_AS032 | Asia | cusum | trig_levels_opens | 15/150 | 721 | $39,774 | $54,071 | no |
| IRN_AS020 | Asia | cusum | trig_levels_opens | 15/150 | 720 | $39,189 | $54,071 | no |
| IRN_AS030 | Asia | cusum | trig_levels_opens | 12/150 | 773 | $34,814 | $57,654 | no |
| IRN_AS018 | Asia | cusum | trig_levels_opens | 12/150 | 772 | $34,348 | $57,654 | no |
| IRL_N9_12_150 | NY AM | med_dltor | trig_bands_keltner | 12/150 | 592 | $66,341 | $25,483 | yes |
| IRX_LO02 | London | vol | trig_barnative_profile | 15/150 | 693 | $52,823 | $34,519 | yes |
| IRL_A6_15_120 | Asia | IRX_AS11 T15 S | ? | 15/120 | 779 | $45,756 | $40,284 | yes |
| IRN_NY010 | NY AM | t3_bmsgq | trig_structure_libpattern | 12/150 | 731 | $63,238 | $21,621 | no |
| IRL_N9_10_120 | NY AM | med_dltor | trig_bands_keltner | 10/120 | 611 | $67,036 | $15,830 | yes |
| IRN_AS027 | Asia | cusum | trig_levels_opens | 10/120 | 791 | $29,007 | $50,896 | no |
| IRN_AS015 | Asia | cusum | trig_levels_opens | 10/120 | 790 | $28,622 | $50,896 | no |
| IRN_AS041 | Asia | tsf | trig_bands_atrchan | 25/150 | 307 | $41,962 | $37,316 | no |
| IRL_N9_10_150 | NY AM | med_dltor | trig_bands_keltner | 10/150 | 609 | $57,655 | $20,904 | yes |
| IRN_AS040 | Asia | tsf | trig_bands_atrchan | 20/150 | 309 | $35,572 | $42,107 | no |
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
| IRN_NP025 | NY PM | time_m | trig_trend_ma_ema | 12/150 | 497 | $42,098 | $20,181 | no |
| IRN_NP033 | NY PM | time_m | trig_trend_ma_ema | 12/150 | 497 | $42,098 | $20,181 | no |
| IRN_AS038 | Asia | tsf | trig_bands_atrchan | 15/150 | 310 | $24,502 | $34,827 | no |
| IRL_N6_20_120 | NY AM | dol | trig_bands_atrchan | 20/120 | 309 | $39,039 | $13,295 | yes |
| IRN_AS037 | Asia | tsf | trig_bands_atrchan | 15/120 | 310 | $19,267 | $32,592 | no |
| IRL_A6_10_150 | Asia | IRX_AS11 T10 S | ? | 10/150 | 792 | $30,918 | $20,585 | yes |
| IRL_N6_20_150 | NY AM | dol | trig_bands_atrchan | 20/150 | 309 | $42,064 | $9,255 | yes |
| IRL_A6_10_120 | Asia | IRX_AS11 T10 S | ? | 10/120 | 796 | $23,888 | $25,861 | yes |
| IRX_NP02 | NY PM | tik | trig_bands_keltner | 25/150 | 190 | $31,697 | $17,879 | yes |
| IRN_NP023 | NY PM | time_m | trig_trend_ma_ema | 10/120 | 497 | $28,178 | $18,731 | no |
| IRN_NP031 | NY PM | time_m | trig_trend_ma_ema | 10/120 | 497 | $28,178 | $18,731 | no |
| IRN_AS036 | Asia | tsf | trig_bands_atrchan | 12/150 | 310 | $13,262 | $31,457 | no |
| IRL_A2_25_150 | Asia | IRX_AS02 T25 S | ? | 25/150 | 389 | $35,585 | $8,465 | yes |
| IRL_N6_10_150 | NY AM | dol | trig_bands_atrchan | 10/150 | 325 | $25,463 | $18,386 | yes |
| IRL_N6_12_150 | NY AM | dol | trig_bands_atrchan | 12/150 | 316 | $24,321 | $19,070 | yes |
| IRN_NP016 | NY PM | nbtop_NYPM | drb_2000 | 10/150 | 544 | $27,645 | $15,574 | no |
| IRL_N6_10_120 | NY AM | dol | trig_bands_atrchan | 10/120 | 325 | $23,763 | $14,381 | yes |
| IRN_NP024 | NY PM | time_m | trig_trend_ma_ema | 10/150 | 497 | $22,783 | $14,481 | no |
| IRN_NP032 | NY PM | time_m | trig_trend_ma_ema | 10/150 | 497 | $22,783 | $14,481 | no |
| IRL_A2_25_120 | Asia | IRX_AS02 T25 S | ? | 25/120 | 393 | $32,710 | $2,366 | yes |
| IRL_N6_12_120 | NY AM | dol | trig_bands_atrchan | 12/120 | 316 | $18,616 | $15,565 | yes |
| IRL_A2_10_150 | Asia | IRX_AS02 T10 S | ? | 10/150 | 419 | $17,851 | $11,058 | yes |
| IRL_A2_15_120 | Asia | IRX_AS02 T15 S | ? | 15/120 | 405 | $20,448 | $7,542 | yes |
| IRL_A2_10_120 | Asia | IRX_AS02 T10 S | ? | 10/120 | 420 | $15,356 | $11,878 | yes |
| IRL_NP_20_150 | NY PM | dol | trig_structure_on_reject | 20/150 | 158 | $2,436 | $23,710 | yes |
| IRL_NP_20_120 | NY PM | dol | trig_structure_on_reject | 20/120 | 158 | $9,721 | $16,025 | yes |
| IRL_NP_25_120 | NY PM | dol | trig_structure_on_reject | 25/120 | 156 | $3,960 | $15,830 | yes |
| IRL_N6_15_150 | NY AM | dol | trig_bands_atrchan | 15/150 | 312 | $9,670 | $9,385 | yes |
| IRL_A2_12_120 | Asia | IRX_AS02 T12 S | ? | 12/120 | 413 | $6,955 | $9,332 | yes |
| IRL_A2_12_150 | Asia | IRX_AS02 T12 S | ? | 12/150 | 412 | $9,449 | $6,092 | yes |
| IRN_LO018 | London | vol | trig_trend_ma_ema | 15/150 | 991 | $11,450 | $3,122 | no |
| IRL_N6_15_120 | NY AM | dol | trig_bands_atrchan | 15/120 | 312 | $6,845 | $6,930 | yes |
| IRL_NP_15_120 | NY PM | dol | trig_structure_on_reject | 15/120 | 160 | $1,626 | $8,815 | yes |
| IRL_NP_12_120 | NY PM | dol | trig_structure_on_reject | 12/120 | 163 | $3,442 | $5,025 | yes |
| IRL_NP_10_120 | NY PM | dol | trig_structure_on_reject | 10/120 | 165 | $2,128 | $1,745 | yes |