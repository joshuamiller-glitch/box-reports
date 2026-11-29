# IRJ_TEN (W-IRJ, order 1708Z): ten inverted-R books, targets 10-25 pt, chosen on the JOINT sleeve

**Label: EXACT ENGINE** (engine trades p484 = gross - $4.84 x lots, 2 lots, trading date ET+7h, 42 months, Nov 2025 absent from the engine and excluded from week / month counts). EARLIER = 2023-04..2025-09, LATER = 2025-10..2026-10 (forward). Weekly = Monday-based. Selection = IN SAMPLE on all months (the SELECTION CHECK below picks on EARLIER only and reads LATER). Pool: 132 completed exact sets with manifest target 10-25 pt; 112 pass the gates (>= 100 trades, positive EARLIER and LATER at 2 lots alone). "run-merged confirmed" = an IRX_ / IRC_ set (IRX built it on run-merged prints); the other sets (IRN_ sized variants of the IR2 manifest, IR_ / IRR_ books) are NOT confirmed buildable on a trades-with-side feed and are marked. The clean pick at 2025-06 / 2025-09 is NOT applied here (it exists for the IRX Asia / NY PM books only); full stops are reported, not a gate.

**ANSWER FIRST (exact engine, 2 lots per book; EARLIER 2023-04..2025-09, LATER 2025-10..2026-10; auto-generated each run).** (1) CONFIRMED pool (IRX / IRC / ladder IRL sets, run-merged): 8 books selected: IRL_N9_15_120, IRL_A2_10_150, IRX_AS07, IRL_N6_20_150, IRL_NP_10_200, IRX_NP02, IRX_LO02, IRL_A6_12_120. Together net $495,821 (EARLIER $315,884, LATER $179,937), weekly max DD -$17,642, worst week -$12,983; sessions Asia 3, London 1, NY AM 2, NY PM 2. (2) WHOLE pool (adds IRN_ sets whose run-merged buildability is NOT confirmed): 10 books: IRN_AS008, IRL_N9_15_120, IRL_NP_10_200, IRN_AS040, IRN_NP016, IRL_A6_15_100, IRN_NY009, IRN_AS031, IRN_NP003, IRX_NP02. Together net $738,113 (EARLIER $410,012, LATER $328,101), weekly max DD -$10,929, worst week -$8,284; sessions Asia 4, London 0, NY AM 2, NY PM 4. NY AM sets scored at T 10-25 in the pool: 43. (3) Selection check: the whole-pool pick made on EARLIER only reads LATER $303,121 with weekly DD -$31,109; the all-months pick reads LATER $328,101 with DD -$10,929 (section 3). (4) 4-pt comparison, section 1 and 2 tables (only cells with a 4-pt exact twin): see the last columns; sums are printed under each table. A step marked NO in the greedy log did not satisfy "weekly max DD and worst week not worse" and used best income / DD. Re-run: python3 code/irj/IRJ_ten.py (new exact sets: manifest rows in /mnt/l2/l2vast/_dynexit/IR_manifest_*.tsv, or ladder names TL3_DX_<NY|AS|NP>_IRL_<code>_<T>_<S>_A and the catalog).

## 1. The ten, run-merged-CONFIRMED pool only (IRX / IRC sets): 79 books available

### Greedy on the joint sleeve (confirmed pool)

| book | trades | net | per month (41 months with data) | weekly max DD | worst week | worst day | full stops | bell-exit losses | largest loss | positive weeks / months (all) | positive weeks EARLIER/LATER | EARLIER net | LATER net | weekly DD EARLIER | weekly DD LATER |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. IRL_N9_15_120 [NY AM med_dltor 15/120 bands_keltner] | 576 | $121,769 | $2,970 | -$7,765 | -$5,354 | -$4,815 | 21 | 56 | -$4,815 | 70% / 74% | 70%/72% | $93,732 | $28,037 | -$7,013 | -$7,349 |
| 2. IRL_A2_10_150 [Asia IRX_AS02 T10 S 10/150 ?] | 419 | $28,909 | $705 | -$12,263 | -$7,029 | -$5,965 | 4 | 71 | -$5,965 | 66% / 67% | 62%/74% | $17,851 | $11,058 | -$12,263 | -$10,605 |
| 3. IRX_AS07 [Asia dib 15/150 levels_fib60] | 440 | $70,606 | $1,722 | -$9,431 | -$6,025 | -$6,025 | 8 | 69 | -$6,025 | 63% / 74% | 62%/66% | $36,422 | $34,184 | -$7,760 | -$9,120 |
| 4. IRL_N6_20_150 [NY AM dol 20/150 bands_atrchan] | 309 | $51,319 | $1,252 | -$11,457 | -$8,179 | -$6,000 | 8 | 50 | -$6,000 | 62% / 57% | 63%/58% | $42,064 | $9,255 | -$10,367 | -$11,457 |
| 5. IRL_NP_10_200 [NY PM dol 10/200 structure_on_reject] | 165 | $16,243 | $396 | -$5,891 | -$5,635 | -$5,635 | 0 | 19 | -$5,635 | 49% / 71% | 50%/43% | $7,213 | $9,030 | -$5,891 | -$2,894 |
| 6. IRX_NP02 [NY PM tik 25/150 bands_keltner] | 190 | $49,576 | $1,209 | -$8,908 | -$6,010 | -$6,045 | 4 | 42 | -$6,045 | 43% / 62% | 41%/45% | $31,697 | $17,879 | -$8,908 | -$5,958 |
| 7. IRX_LO02 [London vol 15/150 barnative_profile] | 693 | $87,342 | $2,130 | -$12,423 | -$5,169 | -$6,015 | 9 | 136 | -$6,015 | 63% / 64% | 61%/66% | $52,823 | $34,519 | -$7,845 | -$12,423 |
| 8. IRL_A6_12_120 [Asia IRX_AS11 T12 S 12/120 ?] | 789 | $70,057 | $1,709 | -$12,502 | -$6,074 | -$5,794 | 24 | 107 | -$4,815 | 63% / 69% | 64%/62% | $34,082 | $35,976 | -$12,502 | -$12,113 |
| **THE 8 SELECTED (sum, 2 lots each)** | 3581 | $495,821 | $12,093 | -$17,642 | -$12,983 | -$9,369 | 78 | 550 | -$6,045 | 75% / 86% | 74%/75% | $315,884 | $179,937 | -$17,007 | -$17,642 |

Greedy log (book, joint income, joint weekly max DD, joint worst week, met the "no worse DD / worst week" rule): IRL_N9_15_120 $121,769 / -$7,765 / -$5,354 / yes; IRL_A2_10_150 $150,678 / -$7,198 / -$7,198 / NO; IRX_AS07 $221,284 / -$10,803 / -$8,171 / NO; IRL_N6_20_150 $272,603 / -$10,006 / -$10,006 / NO; IRL_NP_10_200 $288,846 / -$9,616 / -$9,616 / yes; IRX_NP02 $338,422 / -$12,029 / -$9,195 / NO; IRX_LO02 $425,763 / -$13,155 / -$10,545 / NO; IRL_A6_12_120 $495,821 / -$17,642 / -$12,983 / NO

Pairwise daily-P&L correlation among the ten: mean -0.009, max 0.096, min -0.063. Same-day full stops: 71 days with >=1 stop, 6 days with 2+ books stopped, max 3 at once. **Worst-case simultaneous opens: 3 of the ten books (6 lots) at the same time.** Correlation of the ten with the build: 0.035. Per session: Asia 3, London 1, NY AM 2, NY PM 2.

| book (target T) vs same cell at 4 pt | net at T | weekly DD at T | net / DD at T | net at 4 pt | weekly DD at 4 pt | net / DD at 4 pt |
|---|---|---|---|---|---|---|
| IRL_N9_15_120 15/120 -> TL3_DX_NY_IRX_P200_4_120_A | $121,769 | -$7,765 | 15.7 | $41,572 | -$6,819 | 6.1 |
| IRL_A2_10_150 10/150 -> TL3_DX_AS_IRL_A2_4_150_A | $28,909 | -$12,263 | 2.4 | $18,036 | -$5,348 | 3.4 |
| IRX_AS07 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRL_N6_20_150 20/150 -> TL3_DX_NY_IRX_N6G2_A | $51,319 | -$11,457 | 4.5 | $41,356 | -$3,802 | 10.9 |
| IRL_NP_10_200 10/200 -> TL3_DX_NP_IRL_NP_4_200_A | $16,243 | -$5,891 | 2.8 | $14,246 | -$4,374 | 3.3 |
| IRX_NP02 25/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_LO02 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRL_A6_12_120 12/120 -> TL3_DX_AS_IRL_A6_4_120_A | $70,057 | -$12,502 | 5.6 | $37,481 | -$7,890 | 4.8 |

Pairs with a 4-pt twin: 5. Net at T / net at 4 pt: median 1.6x. Dollar weekly DD at T larger than at 4 pt in 5 of 5 (median 1.6x); net / DD better at T in 2 of 5. (Exact engine, 2 lots, all 42 months.)

## 2. The ten, whole pool (adds IRN_ / IR_ sets whose run-merged buildability is not confirmed)

### Greedy on the joint sleeve (whole pool)

| book | trades | net | per month (41 months with data) | weekly max DD | worst week | worst day | full stops | bell-exit losses | largest loss | positive weeks / months (all) | positive weeks EARLIER/LATER | EARLIER net | LATER net | weekly DD EARLIER | weekly DD LATER |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. IRN_AS008 [Asia tsf 10/150 barnative_avwap, run-merged NOT confirmed] | 403 | $75,224 | $1,835 | -$4,162 | -$3,663 | -$5,614 | 2 | 51 | -$6,000 | 66% / 81% | 60%/81% | $33,578 | $41,646 | -$3,427 | -$4,162 |
| 2. IRL_N9_15_120 [NY AM med_dltor 15/120 bands_keltner] | 576 | $121,769 | $2,970 | -$7,765 | -$5,354 | -$4,815 | 21 | 56 | -$4,815 | 70% / 74% | 70%/72% | $93,732 | $28,037 | -$7,013 | -$7,349 |
| 3. IRL_NP_10_200 [NY PM dol 10/200 structure_on_reject] | 165 | $16,243 | $396 | -$5,891 | -$5,635 | -$5,635 | 0 | 19 | -$5,635 | 49% / 71% | 50%/43% | $7,213 | $9,030 | -$5,891 | -$2,894 |
| 4. IRN_AS040 [Asia tsf 20/150 bands_atrchan, run-merged NOT confirmed] | 309 | $77,679 | $1,895 | -$9,873 | -$5,399 | -$5,995 | 3 | 78 | -$5,995 | 59% / 69% | 53%/72% | $35,572 | $42,107 | -$8,115 | -$9,873 |
| 5. IRN_NP016 [NY PM nbtop_NYPM 10/150 drb_2000, run-merged NOT confirmed] | 544 | $43,219 | $1,054 | -$19,679 | -$5,619 | -$6,005 | 11 | 54 | -$6,015 | 70% / 64% | 73%/64% | $27,645 | $15,574 | -$16,784 | -$11,140 |
| 6. IRL_A6_15_100 [Asia IRX_AS11 T15 S 15/100 ?] | 786 | $78,397 | $1,912 | -$16,686 | -$8,542 | -$7,474 | 38 | 122 | -$4,050 | 58% / 60% | 56%/62% | $41,406 | $36,990 | -$11,476 | -$16,686 |
| 7. IRN_NY009 [NY AM t3_bmsgq 10/150 structure_libpattern, run-merged NOT confirmed] | 735 | $74,190 | $1,810 | -$19,814 | -$5,689 | -$6,010 | 13 | 62 | -$6,015 | 75% / 74% | 73%/79% | $50,959 | $23,232 | -$19,814 | -$9,507 |
| 8. IRN_AS031 [Asia cusum 15/120 levels_opens, run-merged NOT confirmed] | 723 | $105,916 | $2,583 | -$24,189 | -$7,014 | -$8,489 | 21 | 118 | -$4,850 | 61% / 76% | 60%/64% | $37,600 | $68,316 | -$12,739 | -$24,189 |
| 9. IRN_NP003 [NY PM pnf 12/150 levels_vwap, run-merged NOT confirmed] | 657 | $95,900 | $2,339 | -$14,034 | -$6,714 | -$7,091 | 13 | 68 | -$6,125 | 64% / 79% | 63%/68% | $50,610 | $45,291 | -$14,034 | -$6,376 |
| 10. IRX_NP02 [NY PM tik 25/150 bands_keltner] | 190 | $49,576 | $1,209 | -$8,908 | -$6,010 | -$6,045 | 4 | 42 | -$6,045 | 43% / 62% | 41%/45% | $31,697 | $17,879 | -$8,908 | -$5,958 |
| **THE 10 SELECTED (sum, 2 lots each)** | 5088 | $738,113 | $18,003 | -$10,929 | -$8,284 | -$14,226 | 126 | 670 | -$6,125 | 74% / 95% | 72%/79% | $410,012 | $328,101 | -$10,015 | -$10,929 |

Greedy log (book, joint income, joint weekly max DD, joint worst week, met the "no worse DD / worst week" rule): IRN_AS008 $75,224 / -$4,162 / -$3,663 / yes; IRL_N9_15_120 $196,993 / -$6,930 / -$4,653 / NO; IRL_NP_10_200 $213,236 / -$7,586 / -$6,933 / NO; IRN_AS040 $290,915 / -$10,413 / -$7,427 / NO; IRN_NP016 $334,134 / -$10,486 / -$7,476 / NO; IRL_A6_15_100 $412,531 / -$11,391 / -$11,391 / NO; IRN_NY009 $486,721 / -$10,444 / -$10,049 / yes; IRN_AS031 $592,637 / -$9,730 / -$9,695 / yes; IRN_NP003 $688,537 / -$11,924 / -$8,284 / NO; IRX_NP02 $738,113 / -$10,929 / -$8,284 / yes

Pairwise daily-P&L correlation among the ten: mean 0.007, max 0.119, min -0.070. Same-day full stops: 104 days with >=1 stop, 16 days with 2+ books stopped, max 3 at once. **Worst-case simultaneous opens: 3 of the ten books (6 lots) at the same time.** Correlation of the ten with the build: 0.078. Per session: Asia 4, London 0, NY AM 2, NY PM 4.

| book (target T) vs same cell at 4 pt | net at T | weekly DD at T | net / DD at T | net at 4 pt | weekly DD at 4 pt | net / DD at 4 pt |
|---|---|---|---|---|---|---|
| IRN_AS008 10/150 -> IR_AS07 4/150 | $75,224 | -$4,162 | 18.1 | $23,774 | -$6,861 | 3.5 |
| IRL_N9_15_120 15/120 -> TL3_DX_NY_IRX_P200_4_120_A | $121,769 | -$7,765 | 15.7 | $41,572 | -$6,819 | 6.1 |
| IRL_NP_10_200 10/200 -> TL3_DX_NP_IRL_NP_4_200_A | $16,243 | -$5,891 | 2.8 | $14,246 | -$4,374 | 3.3 |
| IRN_AS040 20/150 -> IR_AS01 4/150 | $77,679 | -$9,873 | 7.9 | $28,850 | -$1,797 | 16.1 |
| IRN_NP016 10/150 -> IR_NP02 4/150 | $43,219 | -$19,679 | 2.2 | $15,557 | -$16,090 | 1.0 |
| IRL_A6_15_100 15/100 -> TL3_DX_AS_IRL_A6_4_100_A | $78,397 | -$16,686 | 4.7 | $40,187 | -$8,178 | 4.9 |
| IRN_NY009 10/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRN_AS031 15/120 -> IRN_AS021 4/120 | $105,916 | -$24,189 | 4.4 | $43,089 | -$8,748 | 4.9 |
| IRN_NP003 12/150 -> IR_NP08 4/150 | $95,900 | -$14,034 | 6.8 | $65,543 | -$8,193 | 8.0 |
| IRX_NP02 25/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |

Pairs with a 4-pt twin: 8. Net at T / net at 4 pt: median 2.6x. Dollar weekly DD at T larger than at 4 pt in 7 of 8 (median 1.5x); net / DD better at T in 3 of 8. (Exact engine, 2 lots, all 42 months.)

## 3. SELECTION CHECK: greedy on EARLIER months only (to 2025-09), then read LATER

**confirmed pool** (overlap of the two tens: 5 books)

| pick | books | EARLIER net | EARLIER weekly DD | LATER net | LATER weekly DD | LATER worst week |
|---|---|---|---|---|---|---|
| pick on EARLIER only | IRL_N9_12_100, IRL_A2_25_150, IRL_A6_20_100, IRX_NP02, IRL_NP_10_200, IRX_LO02, IRL_N6_20_150, IRX_AS07 | $337,724 | -$14,432 | $189,809 | -$22,643 | -$19,843 |
| pick on ALL months | IRL_N9_15_120, IRL_A2_10_150, IRX_AS07, IRL_N6_20_150, IRL_NP_10_200, IRX_NP02, IRX_LO02, IRL_A6_12_120 | $315,884 | -$17,007 | $179,937 | -$17,642 | -$12,983 |

**whole pool** (overlap of the two tens: 5 books)

| pick | books | EARLIER net | EARLIER weekly DD | LATER net | LATER weekly DD | LATER worst week |
|---|---|---|---|---|---|---|
| pick on EARLIER only | IRL_N9_12_100, IRN_AS008, IRL_A2_25_150, IRN_AS040, IRN_NP016, IRX_NP02, IRN_AS031, IRL_N6_10_100, IRN_AS041, IRX_AS07 | $380,076 | -$8,426 | $303,121 | -$31,109 | -$11,834 |
| pick on ALL months | IRN_AS008, IRL_N9_15_120, IRL_NP_10_200, IRN_AS040, IRN_NP016, IRL_A6_15_100, IRN_NY009, IRN_AS031, IRN_NP003, IRX_NP02 | $410,012 | -$10,015 | $328,101 | -$10,929 | -$8,284 |

## 4. Candidates (all 112 eligible, EARLIER / LATER net at 2 lots)

| set | session | bar | trigger | T/S | trades | EARLIER | LATER | run-merged confirmed |
|---|---|---|---|---|---|---|---|---|
| IRL_N9_20_100 | NY AM | med_dltor | trig_bands_keltner | 20/100 | 562 | $112,405 | $32,655 | yes |
| IRL_N9_20_120 | NY AM | med_dltor | trig_bands_keltner | 20/120 | 561 | $110,845 | $30,105 | yes |
| IRL_N9_20_200 | NY AM | med_dltor | trig_bands_keltner | 20/200 | 558 | $102,005 | $31,169 | yes |
| IRL_N9_25_200 | NY AM | med_dltor | trig_bands_keltner | 25/200 | 539 | $109,790 | $22,617 | yes |
| IRL_N9_20_150 | NY AM | med_dltor | trig_bands_keltner | 20/150 | 558 | $102,620 | $29,704 | yes |
| IRL_N9_25_100 | NY AM | med_dltor | trig_bands_keltner | 25/100 | 544 | $111,671 | $19,658 | yes |
| IRL_N9_25_120 | NY AM | med_dltor | trig_bands_keltner | 25/120 | 543 | $107,435 | $17,673 | yes |
| IRN_LO004 | London | tsf | trig_levels_ob5 | 20/150 | 973 | $99,013 | $24,259 | no |
| IRL_N9_15_200 | NY AM | med_dltor | trig_bands_keltner | 15/200 | 573 | $92,427 | $30,707 | yes |
| IRL_N9_25_150 | NY AM | med_dltor | trig_bands_keltner | 25/150 | 540 | $105,225 | $16,728 | yes |
| IRL_N9_15_120 | NY AM | med_dltor | trig_bands_keltner | 15/120 | 576 | $93,732 | $28,037 | yes |
| IRL_N9_15_100 | NY AM | med_dltor | trig_bands_keltner | 15/100 | 576 | $90,812 | $28,577 | yes |
| IRL_A6_20_200 | Asia | IRX_AS11 T20 S | ? | 20/200 | 757 | $73,502 | $43,915 | yes |
| IRL_N9_15_150 | NY AM | med_dltor | trig_bands_keltner | 15/150 | 574 | $82,892 | $31,767 | yes |
| IRL_A6_20_100 | Asia | IRX_AS11 T20 S | ? | 20/100 | 777 | $57,394 | $54,654 | yes |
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
| IRL_N6_10_150 | NY AM | dol | trig_bands_atrchan | 10/150 | 325 | $25,463 | $18,386 | yes |
| IRL_N6_12_150 | NY AM | dol | trig_bands_atrchan | 12/150 | 316 | $24,321 | $19,070 | yes |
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