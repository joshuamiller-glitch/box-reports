# IRJ_TEN (W-IRJ, order 1708Z): ten inverted-R books, targets 10-25 pt, chosen on the JOINT sleeve

**Label: EXACT ENGINE** (engine trades p484 = gross - $4.84 x lots, 2 lots, trading date ET+7h, 42 months, Nov 2025 absent from the engine and excluded from week / month counts). EARLIER = 2023-04..2025-09, LATER = 2025-10..2026-10 (forward). Weekly = Monday-based. Selection = IN SAMPLE on all months (the SELECTION CHECK below picks on EARLIER only and reads LATER). Pool: 51 completed exact sets with manifest target 10-25 pt; 44 pass the gates (>= 100 trades, positive EARLIER and LATER at 2 lots alone). "run-merged confirmed" = an IRX_ / IRC_ set (IRX built it on run-merged prints); the other sets (IRN_ sized variants of the IR2 manifest, IR_ / IRR_ books) are NOT confirmed buildable on a trades-with-side feed and are marked. The clean pick at 2025-06 / 2025-09 is NOT applied here (it exists for the IRX Asia / NY PM books only); full stops are reported, not a gate.

**ANSWER FIRST (exact engine, 2 lots per book; EARLIER 2023-04..2025-09, LATER 2025-10..2026-10; auto-generated each run).** (1) CONFIRMED pool (IRX / IRC / ladder IRL sets, run-merged): 7 books selected: IRL_N9_12_150, IRX_AS07, IRL_A2_10_150, IRX_NP02, IRX_LO02, IRL_N6_10_150, IRL_A6_12_150. Together net $441,387 (EARLIER $271,824, LATER $169,563), weekly max DD -$17,324, worst week -$15,011; sessions Asia 3, London 1, NY AM 2, NY PM 1. (2) WHOLE pool (adds IRN_ sets whose run-merged buildability is NOT confirmed): 10 books: IRN_AS008, IRL_N9_12_150, IRX_AS07, IRL_A2_10_150, IRX_NP02, IRN_AS038, IRL_N6_10_150, IRX_LO02, IRN_NP017, IRN_NP025. Together net $634,194 (EARLIER $368,829, LATER $265,364), weekly max DD -$12,578, worst week -$11,368; sessions Asia 4, London 1, NY AM 2, NY PM 3. NY AM sets scored at T 10-25 in the pool: 7. (3) Selection check: the whole-pool pick made on EARLIER only reads LATER $271,718 with weekly DD -$28,963; the all-months pick reads LATER $265,364 with DD -$9,982 (section 3). (4) 4-pt comparison, section 1 and 2 tables (only cells with a 4-pt exact twin): see the last columns; sums are printed under each table. A step marked NO in the greedy log did not satisfy "weekly max DD and worst week not worse" and used best income / DD. Re-run: python3 code/irj/IRJ_ten.py (new exact sets: manifest rows in /mnt/l2/l2vast/_dynexit/IR_manifest_*.tsv, or ladder names TL3_DX_<NY|AS|NP>_IRL_<code>_<T>_<S>_A and the catalog).

## 1. The ten, run-merged-CONFIRMED pool only (IRX / IRC sets): 11 books available

### Greedy on the joint sleeve (confirmed pool)

| book | trades | net | per month (41 months with data) | weekly max DD | worst week | worst day | full stops | bell-exit losses | largest loss | positive weeks / months (all) | positive weeks EARLIER/LATER | EARLIER net | LATER net | weekly DD EARLIER | weekly DD LATER |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. IRL_N9_12_150 [NY AM med_dltor 12/150 bands_keltner] | 592 | $91,824 | $2,240 | -$9,574 | -$5,958 | -$6,000 | 14 | 49 | -$6,020 | 73% / 79% | 73%/75% | $66,341 | $25,483 | -$9,574 | -$9,514 |
| 2. IRX_AS07 [Asia dib 15/150 levels_fib60] | 440 | $70,606 | $1,722 | -$9,431 | -$6,025 | -$6,025 | 8 | 69 | -$6,025 | 63% / 74% | 62%/66% | $36,422 | $34,184 | -$7,760 | -$9,120 |
| 3. IRL_A2_10_150 [Asia IRX_AS02 T10 S 10/150 ?] | 419 | $28,909 | $705 | -$12,263 | -$7,029 | -$5,965 | 4 | 71 | -$5,965 | 66% / 67% | 62%/74% | $17,851 | $11,058 | -$12,263 | -$10,605 |
| 4. IRX_NP02 [NY PM tik 25/150 bands_keltner] | 190 | $49,576 | $1,209 | -$8,908 | -$6,010 | -$6,045 | 4 | 42 | -$6,045 | 43% / 62% | 41%/45% | $31,697 | $17,879 | -$8,908 | -$5,958 |
| 5. IRX_LO02 [London vol 15/150 barnative_profile] | 693 | $87,342 | $2,130 | -$12,423 | -$5,169 | -$6,015 | 9 | 136 | -$6,015 | 63% / 64% | 61%/66% | $52,823 | $34,519 | -$7,845 | -$12,423 |
| 6. IRL_N6_10_150 [NY AM dol 10/150 bands_atrchan] | 325 | $43,849 | $1,069 | -$12,279 | -$8,579 | -$5,990 | 3 | 26 | -$5,990 | 69% / 74% | 69%/70% | $25,463 | $18,386 | -$12,279 | -$5,188 |
| 7. IRL_A6_12_150 [Asia IRX_AS11 T12 S 12/150 ?] | 785 | $69,281 | $1,690 | -$17,103 | -$8,272 | -$6,015 | 15 | 114 | -$6,080 | 64% / 69% | 66%/62% | $41,227 | $28,055 | -$12,907 | -$17,103 |
| **THE 7 SELECTED (sum, 2 lots each)** | 3444 | $441,387 | $10,766 | -$17,324 | -$15,011 | -$10,709 | 57 | 507 | -$6,080 | 74% / 93% | 73%/75% | $271,824 | $169,563 | -$16,435 | -$17,324 |

Greedy log (book, joint income, joint weekly max DD, joint worst week, met the "no worse DD / worst week" rule): IRL_N9_12_150 $91,824 / -$9,574 / -$5,958 / yes; IRX_AS07 $162,430 / -$10,767 / -$9,608 / NO; IRL_A2_10_150 $191,339 / -$9,517 / -$9,517 / yes; IRX_NP02 $240,915 / -$10,232 / -$8,490 / NO; IRX_LO02 $328,257 / -$11,354 / -$11,254 / NO; IRL_N6_10_150 $372,106 / -$11,708 / -$10,864 / NO; IRL_A6_12_150 $441,387 / -$17,324 / -$15,011 / NO

Pairwise daily-P&L correlation among the ten: mean -0.011, max 0.083, min -0.047. Same-day full stops: 54 days with >=1 stop, 2 days with 2+ books stopped, max 3 at once. **Worst-case simultaneous opens: 3 of the ten books (6 lots) at the same time.** Correlation of the ten with the build: 0.061. Per session: Asia 3, London 1, NY AM 2, NY PM 1.

| book (target T) vs same cell at 4 pt | net at T | weekly DD at T | net / DD at T | net at 4 pt | weekly DD at 4 pt | net / DD at 4 pt |
|---|---|---|---|---|---|---|
| IRL_N9_12_150 12/150 -> TL3_DX_NY_IRR_NY09_A | $91,824 | -$9,574 | 9.6 | $34,231 | -$9,204 | 3.7 |
| IRX_AS07 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRL_A2_10_150 10/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_NP02 25/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_LO02 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRL_N6_10_150 10/150 -> TL3_DX_NY_IRX_N6G2_A | $43,849 | -$12,279 | 3.6 | $41,356 | -$3,802 | 10.9 |
| IRL_A6_12_150 12/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |

Pairs with a 4-pt twin: 2. Net at T / net at 4 pt: median 1.9x. Dollar weekly DD at T larger than at 4 pt in 2 of 2 (median 2.1x); net / DD better at T in 1 of 2. (Exact engine, 2 lots, all 42 months.)

## 2. The ten, whole pool (adds IRN_ / IR_ sets whose run-merged buildability is not confirmed)

### Greedy on the joint sleeve (whole pool)

| book | trades | net | per month (41 months with data) | weekly max DD | worst week | worst day | full stops | bell-exit losses | largest loss | positive weeks / months (all) | positive weeks EARLIER/LATER | EARLIER net | LATER net | weekly DD EARLIER | weekly DD LATER |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. IRN_AS008 [Asia tsf 10/150 barnative_avwap, run-merged NOT confirmed] | 403 | $75,224 | $1,835 | -$4,162 | -$3,663 | -$5,614 | 2 | 51 | -$6,000 | 66% / 81% | 60%/81% | $33,578 | $41,646 | -$3,427 | -$4,162 |
| 2. IRL_N9_12_150 [NY AM med_dltor 12/150 bands_keltner] | 592 | $91,824 | $2,240 | -$9,574 | -$5,958 | -$6,000 | 14 | 49 | -$6,020 | 73% / 79% | 73%/75% | $66,341 | $25,483 | -$9,574 | -$9,514 |
| 3. IRX_AS07 [Asia dib 15/150 levels_fib60] | 440 | $70,606 | $1,722 | -$9,431 | -$6,025 | -$6,025 | 8 | 69 | -$6,025 | 63% / 74% | 62%/66% | $36,422 | $34,184 | -$7,760 | -$9,120 |
| 4. IRL_A2_10_150 [Asia IRX_AS02 T10 S 10/150 ?] | 419 | $28,909 | $705 | -$12,263 | -$7,029 | -$5,965 | 4 | 71 | -$5,965 | 66% / 67% | 62%/74% | $17,851 | $11,058 | -$12,263 | -$10,605 |
| 5. IRX_NP02 [NY PM tik 25/150 bands_keltner] | 190 | $49,576 | $1,209 | -$8,908 | -$6,010 | -$6,045 | 4 | 42 | -$6,045 | 43% / 62% | 41%/45% | $31,697 | $17,879 | -$8,908 | -$5,958 |
| 6. IRN_AS038 [Asia tsf 15/150 bands_atrchan, run-merged NOT confirmed] | 310 | $59,329 | $1,447 | -$8,977 | -$5,799 | -$5,950 | 2 | 70 | -$5,950 | 61% / 67% | 55%/74% | $24,502 | $34,827 | -$8,977 | -$5,878 |
| 7. IRL_N6_10_150 [NY AM dol 10/150 bands_atrchan] | 325 | $43,849 | $1,069 | -$12,279 | -$8,579 | -$5,990 | 3 | 26 | -$5,990 | 69% / 74% | 69%/70% | $25,463 | $18,386 | -$12,279 | -$5,188 |
| 8. IRX_LO02 [London vol 15/150 barnative_profile] | 693 | $87,342 | $2,130 | -$12,423 | -$5,169 | -$6,015 | 9 | 136 | -$6,015 | 63% / 64% | 61%/66% | $52,823 | $34,519 | -$7,845 | -$12,423 |
| 9. IRN_NP017 [NY PM nbtop_NYPM 15/150 drb_2000, run-merged NOT confirmed] | 518 | $65,256 | $1,592 | -$21,793 | -$5,985 | -$6,005 | 15 | 69 | -$6,015 | 68% / 64% | 69%/62% | $38,053 | $27,203 | -$21,793 | -$11,533 |
| 10. IRN_NP025 [NY PM time_m 12/150 trend_ma_ema, run-merged NOT confirmed] | 497 | $62,279 | $1,519 | -$8,509 | -$8,509 | -$6,010 | 10 | 47 | -$6,010 | 67% / 69% | 67%/64% | $42,098 | $20,181 | -$7,623 | -$8,079 |
| **THE 10 SELECTED (sum, 2 lots each)** | 4387 | $634,194 | $15,468 | -$12,578 | -$11,368 | -$11,466 | 71 | 630 | -$6,045 | 78% / 93% | 78%/79% | $368,829 | $265,364 | -$12,578 | -$9,982 |

Greedy log (book, joint income, joint weekly max DD, joint worst week, met the "no worse DD / worst week" rule): IRN_AS008 $75,224 / -$4,162 / -$3,663 / yes; IRL_N9_12_150 $167,048 / -$7,155 / -$5,903 / NO; IRX_AS07 $237,654 / -$9,222 / -$9,222 / NO; IRL_A2_10_150 $266,563 / -$9,131 / -$9,131 / yes; IRX_NP02 $316,139 / -$7,895 / -$7,819 / yes; IRN_AS038 $375,468 / -$7,955 / -$6,639 / NO; IRL_N6_10_150 $419,317 / -$9,154 / -$7,664 / NO; IRX_LO02 $506,659 / -$10,674 / -$9,293 / NO; IRN_NP017 $571,915 / -$11,275 / -$9,293 / NO; IRN_NP025 $634,194 / -$12,578 / -$11,368 / NO

Pairwise daily-P&L correlation among the ten: mean 0.002, max 0.092, min -0.057. Same-day full stops: 67 days with >=1 stop, 4 days with 2+ books stopped, max 2 at once. **Worst-case simultaneous opens: 4 of the ten books (8 lots) at the same time.** Correlation of the ten with the build: 0.054. Per session: Asia 4, London 1, NY AM 2, NY PM 3.

| book (target T) vs same cell at 4 pt | net at T | weekly DD at T | net / DD at T | net at 4 pt | weekly DD at 4 pt | net / DD at 4 pt |
|---|---|---|---|---|---|---|
| IRN_AS008 10/150 -> IR_AS07 4/150 | $75,224 | -$4,162 | 18.1 | $23,774 | -$6,861 | 3.5 |
| IRL_N9_12_150 12/150 -> TL3_DX_NY_IRR_NY09_A | $91,824 | -$9,574 | 9.6 | $34,231 | -$9,204 | 3.7 |
| IRX_AS07 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRL_A2_10_150 10/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_NP02 25/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRN_AS038 15/150 -> IR_AS01 4/150 | $59,329 | -$8,977 | 6.6 | $28,850 | -$1,797 | 16.1 |
| IRL_N6_10_150 10/150 -> TL3_DX_NY_IRX_N6G2_A | $43,849 | -$12,279 | 3.6 | $41,356 | -$3,802 | 10.9 |
| IRX_LO02 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRN_NP017 15/150 -> IR_NP02 4/150 | $65,256 | -$21,793 | 3.0 | $15,557 | -$16,090 | 1.0 |
| IRN_NP025 12/150 -> IR_NP03 4/150 | $62,279 | -$8,509 | 7.3 | $5,914 | -$11,257 | 0.5 |

Pairs with a 4-pt twin: 6. Net at T / net at 4 pt: median 2.9x. Dollar weekly DD at T larger than at 4 pt in 4 of 6 (median 1.2x); net / DD better at T in 4 of 6. (Exact engine, 2 lots, all 42 months.)

## 3. SELECTION CHECK: greedy on EARLIER months only (to 2025-09), then read LATER

**confirmed pool** (overlap of the two tens: 7 books)

| pick | books | EARLIER net | EARLIER weekly DD | LATER net | LATER weekly DD | LATER worst week |
|---|---|---|---|---|---|---|
| pick on EARLIER only | IRL_N9_12_150, IRX_AS07, IRX_LO02, IRL_N6_10_150, IRL_A2_10_150, IRX_NP02, IRL_A6_12_150 | $271,824 | -$16,435 | $169,563 | -$17,324 | -$10,702 |
| pick on ALL months | IRL_N9_12_150, IRX_AS07, IRL_A2_10_150, IRX_NP02, IRX_LO02, IRL_N6_10_150, IRL_A6_12_150 | $271,824 | -$16,435 | $169,563 | -$17,324 | -$10,702 |

**whole pool** (overlap of the two tens: 5 books)

| pick | books | EARLIER net | EARLIER weekly DD | LATER net | LATER weekly DD | LATER worst week |
|---|---|---|---|---|---|---|
| pick on EARLIER only | IRN_AS008, IRL_N9_12_150, IRX_AS07, IRN_LO004, IRN_NY010, IRN_NP016, IRN_NP023, IRN_AS041, IRX_LO02, IRL_N6_10_150 | $474,663 | -$9,832 | $271,718 | -$28,963 | -$28,963 |
| pick on ALL months | IRN_AS008, IRL_N9_12_150, IRX_AS07, IRL_A2_10_150, IRX_NP02, IRN_AS038, IRL_N6_10_150, IRX_LO02, IRN_NP017, IRN_NP025 | $368,829 | -$12,578 | $265,364 | -$9,982 | -$9,982 |

## 4. Candidates (all 44 eligible, EARLIER / LATER net at 2 lots)

| set | session | bar | trigger | T/S | trades | EARLIER | LATER | run-merged confirmed |
|---|---|---|---|---|---|---|---|---|
| IRN_LO004 | London | tsf | trig_levels_ob5 | 20/150 | 973 | $99,013 | $24,259 | no |
| IRN_AS031 | Asia | cusum | trig_levels_opens | 15/120 | 723 | $37,600 | $68,316 | no |
| IRN_AS019 | Asia | cusum | trig_levels_opens | 15/120 | 722 | $37,015 | $68,316 | no |
| IRN_AS029 | Asia | cusum | trig_levels_opens | 12/120 | 775 | $34,079 | $68,149 | no |
| IRN_AS017 | Asia | cusum | trig_levels_opens | 12/120 | 774 | $33,614 | $68,149 | no |
| IRN_NP003 | NY PM | pnf | trig_levels_vwap | 12/150 | 657 | $50,610 | $45,291 | no |
| IRN_NY011 | NY AM | t3_bmsgq | trig_structure_libpattern | 15/150 | 722 | $66,830 | $28,491 | no |
| IRN_AS032 | Asia | cusum | trig_levels_opens | 15/150 | 721 | $39,774 | $54,071 | no |
| IRN_AS020 | Asia | cusum | trig_levels_opens | 15/150 | 720 | $39,189 | $54,071 | no |
| IRN_AS030 | Asia | cusum | trig_levels_opens | 12/150 | 773 | $34,814 | $57,654 | no |
| IRN_AS018 | Asia | cusum | trig_levels_opens | 12/150 | 772 | $34,348 | $57,654 | no |
| IRL_N9_12_150 | NY AM | med_dltor | trig_bands_keltner | 12/150 | 592 | $66,341 | $25,483 | yes |
| IRX_LO02 | London | vol | trig_barnative_profile | 15/150 | 693 | $52,823 | $34,519 | yes |
| IRN_NY010 | NY AM | t3_bmsgq | trig_structure_libpattern | 12/150 | 731 | $63,238 | $21,621 | no |
| IRN_AS027 | Asia | cusum | trig_levels_opens | 10/120 | 791 | $29,007 | $50,896 | no |
| IRN_AS015 | Asia | cusum | trig_levels_opens | 10/120 | 790 | $28,622 | $50,896 | no |
| IRN_AS041 | Asia | tsf | trig_bands_atrchan | 25/150 | 307 | $41,962 | $37,316 | no |
| IRL_N9_10_150 | NY AM | med_dltor | trig_bands_keltner | 10/150 | 609 | $57,655 | $20,904 | yes |
| IRN_AS040 | Asia | tsf | trig_bands_atrchan | 20/150 | 309 | $35,572 | $42,107 | no |
| IRN_AS008 | Asia | tsf | trig_barnative_avwap | 10/150 | 403 | $33,578 | $41,646 | no |
| IRN_NY009 | NY AM | t3_bmsgq | trig_structure_libpattern | 10/150 | 735 | $50,959 | $23,232 | no |
| IRN_AS028 | Asia | cusum | trig_levels_opens | 10/150 | 789 | $29,821 | $42,316 | no |
| IRN_AS016 | Asia | cusum | trig_levels_opens | 10/150 | 788 | $29,436 | $42,316 | no |
| IRX_AS07 | Asia | dib | trig_levels_fib60 | 15/150 | 440 | $36,422 | $34,184 | yes |
| IRL_A6_12_150 | Asia | IRX_AS11 T12 S | ? | 12/150 | 785 | $41,227 | $28,055 | yes |
| IRN_AS039 | Asia | tsf | trig_bands_atrchan | 20/120 | 309 | $30,137 | $35,427 | no |
| IRN_NP017 | NY PM | nbtop_NYPM | drb_2000 | 15/150 | 518 | $38,053 | $27,203 | no |
| IRN_NP025 | NY PM | time_m | trig_trend_ma_ema | 12/150 | 497 | $42,098 | $20,181 | no |
| IRN_NP033 | NY PM | time_m | trig_trend_ma_ema | 12/150 | 497 | $42,098 | $20,181 | no |
| IRN_AS038 | Asia | tsf | trig_bands_atrchan | 15/150 | 310 | $24,502 | $34,827 | no |
| IRN_AS037 | Asia | tsf | trig_bands_atrchan | 15/120 | 310 | $19,267 | $32,592 | no |
| IRL_A6_10_150 | Asia | IRX_AS11 T10 S | ? | 10/150 | 792 | $30,918 | $20,585 | yes |
| IRX_NP02 | NY PM | tik | trig_bands_keltner | 25/150 | 190 | $31,697 | $17,879 | yes |
| IRN_NP023 | NY PM | time_m | trig_trend_ma_ema | 10/120 | 497 | $28,178 | $18,731 | no |
| IRN_NP031 | NY PM | time_m | trig_trend_ma_ema | 10/120 | 497 | $28,178 | $18,731 | no |
| IRN_AS036 | Asia | tsf | trig_bands_atrchan | 12/150 | 310 | $13,262 | $31,457 | no |
| IRL_N6_10_150 | NY AM | dol | trig_bands_atrchan | 10/150 | 325 | $25,463 | $18,386 | yes |
| IRL_N6_12_150 | NY AM | dol | trig_bands_atrchan | 12/150 | 316 | $24,321 | $19,070 | yes |
| IRN_NP016 | NY PM | nbtop_NYPM | drb_2000 | 10/150 | 544 | $27,645 | $15,574 | no |
| IRN_NP024 | NY PM | time_m | trig_trend_ma_ema | 10/150 | 497 | $22,783 | $14,481 | no |
| IRN_NP032 | NY PM | time_m | trig_trend_ma_ema | 10/150 | 497 | $22,783 | $14,481 | no |
| IRL_A2_10_150 | Asia | IRX_AS02 T10 S | ? | 10/150 | 419 | $17,851 | $11,058 | yes |
| IRL_A2_12_150 | Asia | IRX_AS02 T12 S | ? | 12/150 | 412 | $9,449 | $6,092 | yes |
| IRN_LO018 | London | vol | trig_trend_ma_ema | 15/150 | 991 | $11,450 | $3,122 | no |