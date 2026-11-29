# IRJ_TEN (W-IRJ, order 1708Z): ten inverted-R books, targets 10-25 pt, chosen on the JOINT sleeve

**Label: EXACT ENGINE** (engine trades p484 = gross - $4.84 x lots, 2 lots, trading date ET+7h, 42 months, Nov 2025 absent from the engine and excluded from week / month counts). EARLIER = 2023-04..2025-09, LATER = 2025-10..2026-10 (forward). Weekly = Monday-based. Selection = IN SAMPLE on all months (the SELECTION CHECK below picks on EARLIER only and reads LATER). Pool: 42 completed exact sets with manifest target 10-25 pt; 36 pass the gates (>= 100 trades, positive EARLIER and LATER at 2 lots alone). "run-merged confirmed" = an IRX_ / IRC_ set (IRX built it on run-merged prints); the other sets (IRN_ sized variants of the IR2 manifest, IR_ / IRR_ books) are NOT confirmed buildable on a trades-with-side feed and are marked. The clean pick at 2025-06 / 2025-09 is NOT applied here (it exists for the IRX Asia / NY PM books only); full stops are reported, not a gate.

**ANSWER FIRST (exact engine, 2 lots per book, EARLIER 2023-04..2025-09, LATER 2025-10..2026-10).** **Only 3 books are both run-merged-confirmed and positive EARLIER and LATER at a 10-25 pt target today: IRX_AS07, IRX_LO02, IRX_NP02.** Together: net $207,523 over 42 months (EARLIER $120,942, LATER $86,581), weekly max DD -$9,016, worst week -$8,772, daily correlation among them 0.00, mostly never open at the same time. The ten cannot be reached from confirmed books yet. The WHOLE-pool ten (adds IRN_ sized variants of the IR2 manifest, whose run-merged buildability is NOT confirmed) is: IRN_AS008, IRX_AS07, IRX_NP02, IRX_LO02, IRN_NP017, IRN_AS038, IRN_LO004, IRN_AS036, IRN_NP025, IRN_AS028. Together: net $709,739 (EARLIER $401,270, LATER $308,469), weekly max DD -$14,381, worst week -$14,381; sessions Asia 5 / London 2 / NY PM 3 / **NY AM 0**: no NY AM book at a 10-25 pt target passes the gates in the pool I have (3 NY AM sets at T 10-25 scored; W-PLAN-AS NY books at 10-25 are not in yet). Selection check: the whole-pool ten picked on EARLIER only overlaps the all-months pick in 7 books and reads LATER $310,967 with weekly DD -$20,922 (all-months pick: LATER $308,469, DD -$14,381): the pick holds forward, its LATER drawdown is worse. 4-pt comparison (section 2, only where the same cell exists at 4 pt): income at T is 2.4-4.5x the 4-pt income in 6 of 7 pairs; the dollar weekly DD is mixed: ratio is better at T for the Asia IRN_AS008 / IRN_AS028 and NY PM IRN_NP017 / NP025 pairs and worse for Asia AS036 / AS038 vs IR_AS01 (4 pt DD only $1.8k); dollar DD is 1.0-1.4x at T for the NY PM and London pairs (LO004 $29.5k vs $21.2k, NP017 $21.8k vs $16.1k), SMALLER at T for IRN_AS008 and NP025. So: more money, and dollar DD is NOT 2-3x larger for these cells, except the Asia AS01 pair. Greedy "no worse DD / worst week" could not be met after the first 1-2 books (dollar DD rises as books are added): such steps are marked NO and use best income / DD. Re-run: python3 code/irj/IRJ_ten.py (picks up new exact sets when their manifest row is in /mnt/l2/l2vast/_dynexit/IR_manifest_*.tsv).

## 1. The ten, run-merged-CONFIRMED pool only (IRX / IRC sets): 3 books available

### Greedy on the joint sleeve (confirmed pool)

| book | trades | net | per month (41 months with data) | weekly max DD | worst week | worst day | full stops | bell-exit losses | largest loss | positive weeks / months (all) | positive weeks EARLIER/LATER | EARLIER net | LATER net | weekly DD EARLIER | weekly DD LATER |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. IRX_AS07 [Asia dib 15/150 levels_fib60] | 440 | $70,606 | $1,722 | -$9,431 | -$6,025 | -$6,025 | 8 | 69 | -$6,025 | 63% / 74% | 62%/66% | $36,422 | $34,184 | -$7,760 | -$9,120 |
| 2. IRX_LO02 [London vol 15/150 barnative_profile] | 693 | $87,342 | $2,130 | -$12,423 | -$5,169 | -$6,015 | 9 | 136 | -$6,015 | 63% / 64% | 61%/66% | $52,823 | $34,519 | -$7,845 | -$12,423 |
| 3. IRX_NP02 [NY PM tik 25/150 bands_keltner] | 190 | $49,576 | $1,209 | -$8,908 | -$6,010 | -$6,045 | 4 | 42 | -$6,045 | 43% / 62% | 41%/45% | $31,697 | $17,879 | -$8,908 | -$5,958 |
| **THE 3 SELECTED (sum, 2 lots each)** | 1323 | $207,523 | $5,062 | -$9,016 | -$8,772 | -$7,472 | 21 | 247 | -$6,045 | 67% / 71% | 67%/68% | $120,942 | $86,581 | -$9,016 | -$8,772 |

Greedy log (book, joint income, joint weekly max DD, joint worst week, met the "no worse DD / worst week" rule): IRX_AS07 $70,606 / -$9,431 / -$6,025 / yes; IRX_LO02 $157,948 / -$13,426 / -$10,539 / NO; IRX_NP02 $207,523 / -$9,016 / -$8,772 / yes

Pairwise daily-P&L correlation among the ten: mean 0.000, max 0.018, min -0.027. Same-day full stops: 20 days with >=1 stop, 1 days with 2+ books stopped, max 2 at once. **Worst-case simultaneous opens: 1 of the ten books (2 lots) at the same time.** Correlation of the ten with the build: 0.010. Per session: Asia 1, London 1, NY AM 0, NY PM 1.

| book (target T) vs same cell at 4 pt | net at T | weekly DD at T | net / DD at T | net at 4 pt | weekly DD at 4 pt | net / DD at 4 pt |
|---|---|---|---|---|---|---|
| IRX_AS07 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_LO02 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_NP02 25/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |

## 2. The ten, whole pool (adds IRN_ / IR_ sets whose run-merged buildability is not confirmed)

### Greedy on the joint sleeve (whole pool)

| book | trades | net | per month (41 months with data) | weekly max DD | worst week | worst day | full stops | bell-exit losses | largest loss | positive weeks / months (all) | positive weeks EARLIER/LATER | EARLIER net | LATER net | weekly DD EARLIER | weekly DD LATER |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. IRN_AS008 [Asia tsf 10/150 barnative_avwap, run-merged NOT confirmed] | 403 | $75,224 | $1,835 | -$4,162 | -$3,663 | -$5,614 | 2 | 51 | -$6,000 | 66% / 81% | 60%/81% | $33,578 | $41,646 | -$3,427 | -$4,162 |
| 2. IRX_AS07 [Asia dib 15/150 levels_fib60] | 440 | $70,606 | $1,722 | -$9,431 | -$6,025 | -$6,025 | 8 | 69 | -$6,025 | 63% / 74% | 62%/66% | $36,422 | $34,184 | -$7,760 | -$9,120 |
| 3. IRX_NP02 [NY PM tik 25/150 bands_keltner] | 190 | $49,576 | $1,209 | -$8,908 | -$6,010 | -$6,045 | 4 | 42 | -$6,045 | 43% / 62% | 41%/45% | $31,697 | $17,879 | -$8,908 | -$5,958 |
| 4. IRX_LO02 [London vol 15/150 barnative_profile] | 693 | $87,342 | $2,130 | -$12,423 | -$5,169 | -$6,015 | 9 | 136 | -$6,015 | 63% / 64% | 61%/66% | $52,823 | $34,519 | -$7,845 | -$12,423 |
| 5. IRN_NP017 [NY PM nbtop_NYPM 15/150 drb_2000, run-merged NOT confirmed] | 518 | $65,256 | $1,592 | -$21,793 | -$5,985 | -$6,005 | 15 | 69 | -$6,015 | 68% / 64% | 69%/62% | $38,053 | $27,203 | -$21,793 | -$11,533 |
| 6. IRN_AS038 [Asia tsf 15/150 bands_atrchan, run-merged NOT confirmed] | 310 | $59,329 | $1,447 | -$8,977 | -$5,799 | -$5,950 | 2 | 70 | -$5,950 | 61% / 67% | 55%/74% | $24,502 | $34,827 | -$8,977 | -$5,878 |
| 7. IRN_LO004 [London tsf 20/150 levels_ob5, run-merged NOT confirmed] | 973 | $123,271 | $3,007 | -$29,515 | -$7,778 | -$8,683 | 21 | 216 | -$6,030 | 61% / 62% | 63%/57% | $99,013 | $24,259 | -$11,529 | -$25,427 |
| 8. IRN_AS036 [Asia tsf 12/150 bands_atrchan, run-merged NOT confirmed] | 310 | $44,719 | $1,091 | -$9,407 | -$6,039 | -$5,950 | 1 | 67 | -$5,950 | 62% / 64% | 56%/75% | $13,262 | $31,457 | -$9,407 | -$6,358 |
| 9. IRN_NP025 [NY PM time_m 12/150 trend_ma_ema, run-merged NOT confirmed] | 497 | $62,279 | $1,519 | -$8,509 | -$8,509 | -$6,010 | 10 | 47 | -$6,010 | 67% / 69% | 67%/64% | $42,098 | $20,181 | -$7,623 | -$8,079 |
| 10. IRN_AS028 [Asia cusum 10/150 levels_opens, run-merged NOT confirmed] | 789 | $72,137 | $1,759 | -$17,052 | -$6,854 | -$6,040 | 9 | 104 | -$6,040 | 64% / 60% | 64%/66% | $29,821 | $42,316 | -$11,993 | -$17,052 |
| **THE 10 SELECTED (sum, 2 lots each)** | 5123 | $709,739 | $17,311 | -$14,381 | -$14,381 | -$12,963 | 81 | 871 | -$6,045 | 74% / 86% | 74%/74% | $401,270 | $308,469 | -$12,830 | -$14,381 |

Greedy log (book, joint income, joint weekly max DD, joint worst week, met the "no worse DD / worst week" rule): IRN_AS008 $75,224 / -$4,162 / -$3,663 / yes; IRX_AS07 $145,830 / -$6,730 / -$6,730 / NO; IRX_NP02 $195,406 / -$8,849 / -$6,730 / NO; IRX_LO02 $282,747 / -$9,261 / -$8,420 / NO; IRN_NP017 $348,003 / -$8,823 / -$8,823 / NO; IRN_AS038 $407,332 / -$9,730 / -$9,222 / NO; IRN_LO004 $530,604 / -$13,215 / -$13,215 / NO; IRN_AS036 $575,323 / -$12,924 / -$12,391 / yes; IRN_NP025 $637,602 / -$14,334 / -$12,868 / NO; IRN_AS028 $709,739 / -$14,381 / -$14,381 / NO

Pairwise daily-P&L correlation among the ten: mean 0.022, max 0.891, min -0.063. Same-day full stops: 76 days with >=1 stop, 4 days with 2+ books stopped, max 2 at once. **Worst-case simultaneous opens: 4 of the ten books (8 lots) at the same time.** Correlation of the ten with the build: 0.033. Per session: Asia 5, London 2, NY AM 0, NY PM 3.

| book (target T) vs same cell at 4 pt | net at T | weekly DD at T | net / DD at T | net at 4 pt | weekly DD at 4 pt | net / DD at 4 pt |
|---|---|---|---|---|---|---|
| IRN_AS008 10/150 -> IR_AS07 4/150 | $75,224 | -$4,162 | 18.1 | $23,774 | -$6,861 | 3.5 |
| IRX_AS07 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_NP02 25/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_LO02 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRN_NP017 15/150 -> IR_NP02 4/150 | $65,256 | -$21,793 | 3.0 | $15,557 | -$16,090 | 1.0 |
| IRN_AS038 15/150 -> IR_AS01 4/150 | $59,329 | -$8,977 | 6.6 | $28,850 | -$1,797 | 16.1 |
| IRN_LO004 20/150 -> IR_LO06 4/150 | $123,271 | -$29,515 | 4.2 | $27,285 | -$21,198 | 1.3 |
| IRN_AS036 12/150 -> IR_AS01 4/150 | $44,719 | -$9,407 | 4.8 | $28,850 | -$1,797 | 16.1 |
| IRN_NP025 12/150 -> IR_NP03 4/150 | $62,279 | -$8,509 | 7.3 | $5,914 | -$11,257 | 0.5 |
| IRN_AS028 10/150 -> IR_AS09 4/150 | $72,137 | -$17,052 | 4.2 | $45,909 | -$6,981 | 6.6 |

## 3. SELECTION CHECK: greedy on EARLIER months only (to 2025-09), then read LATER

**confirmed pool** (overlap of the two tens: 3 books)

| pick | books | EARLIER net | EARLIER weekly DD | LATER net | LATER weekly DD | LATER worst week |
|---|---|---|---|---|---|---|
| pick on EARLIER only | IRX_LO02, IRX_AS07, IRX_NP02 | $120,942 | -$9,016 | $86,581 | -$8,772 | -$8,772 |
| pick on ALL months | IRX_AS07, IRX_LO02, IRX_NP02 | $120,942 | -$9,016 | $86,581 | -$8,772 | -$8,772 |

**whole pool** (overlap of the two tens: 7 books)

| pick | books | EARLIER net | EARLIER weekly DD | LATER net | LATER weekly DD | LATER worst week |
|---|---|---|---|---|---|---|
| pick on EARLIER only | IRN_AS008, IRN_LO004, IRN_NP025, IRN_NY011, IRN_NP003, IRX_AS07, IRX_LO02, IRX_NP02, IRN_AS041, IRN_NP017 | $493,086 | -$11,744 | $310,967 | -$20,922 | -$20,922 |
| pick on ALL months | IRN_AS008, IRX_AS07, IRX_NP02, IRX_LO02, IRN_NP017, IRN_AS038, IRN_LO004, IRN_AS036, IRN_NP025, IRN_AS028 | $401,270 | -$12,830 | $308,469 | -$14,381 | -$14,381 |

## 4. Candidates (all 36 eligible, EARLIER / LATER net at 2 lots)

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
| IRX_LO02 | London | vol | trig_barnative_profile | 15/150 | 693 | $52,823 | $34,519 | yes |
| IRN_NY010 | NY AM | t3_bmsgq | trig_structure_libpattern | 12/150 | 731 | $63,238 | $21,621 | no |
| IRN_AS027 | Asia | cusum | trig_levels_opens | 10/120 | 791 | $29,007 | $50,896 | no |
| IRN_AS015 | Asia | cusum | trig_levels_opens | 10/120 | 790 | $28,622 | $50,896 | no |
| IRN_AS041 | Asia | tsf | trig_bands_atrchan | 25/150 | 307 | $41,962 | $37,316 | no |
| IRN_AS040 | Asia | tsf | trig_bands_atrchan | 20/150 | 309 | $35,572 | $42,107 | no |
| IRN_AS008 | Asia | tsf | trig_barnative_avwap | 10/150 | 403 | $33,578 | $41,646 | no |
| IRN_NY009 | NY AM | t3_bmsgq | trig_structure_libpattern | 10/150 | 735 | $50,959 | $23,232 | no |
| IRN_AS028 | Asia | cusum | trig_levels_opens | 10/150 | 789 | $29,821 | $42,316 | no |
| IRN_AS016 | Asia | cusum | trig_levels_opens | 10/150 | 788 | $29,436 | $42,316 | no |
| IRX_AS07 | Asia | dib | trig_levels_fib60 | 15/150 | 440 | $36,422 | $34,184 | yes |
| IRN_AS039 | Asia | tsf | trig_bands_atrchan | 20/120 | 309 | $30,137 | $35,427 | no |
| IRN_NP017 | NY PM | nbtop_NYPM | drb_2000 | 15/150 | 518 | $38,053 | $27,203 | no |
| IRN_NP025 | NY PM | time_m | trig_trend_ma_ema | 12/150 | 497 | $42,098 | $20,181 | no |
| IRN_NP033 | NY PM | time_m | trig_trend_ma_ema | 12/150 | 497 | $42,098 | $20,181 | no |
| IRN_AS038 | Asia | tsf | trig_bands_atrchan | 15/150 | 310 | $24,502 | $34,827 | no |
| IRN_AS037 | Asia | tsf | trig_bands_atrchan | 15/120 | 310 | $19,267 | $32,592 | no |
| IRX_NP02 | NY PM | tik | trig_bands_keltner | 25/150 | 190 | $31,697 | $17,879 | yes |
| IRN_NP023 | NY PM | time_m | trig_trend_ma_ema | 10/120 | 497 | $28,178 | $18,731 | no |
| IRN_NP031 | NY PM | time_m | trig_trend_ma_ema | 10/120 | 497 | $28,178 | $18,731 | no |
| IRN_AS036 | Asia | tsf | trig_bands_atrchan | 12/150 | 310 | $13,262 | $31,457 | no |
| IRN_NP016 | NY PM | nbtop_NYPM | drb_2000 | 10/150 | 544 | $27,645 | $15,574 | no |
| IRN_NP024 | NY PM | time_m | trig_trend_ma_ema | 10/150 | 497 | $22,783 | $14,481 | no |
| IRN_NP032 | NY PM | time_m | trig_trend_ma_ema | 10/150 | 497 | $22,783 | $14,481 | no |
| IRN_LO018 | London | vol | trig_trend_ma_ema | 15/150 | 991 | $11,450 | $3,122 | no |