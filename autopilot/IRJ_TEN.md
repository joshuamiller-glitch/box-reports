# IRJ_TEN (W-IRJ, order 1708Z): ten inverted-R books, targets 10-25 pt, chosen on the JOINT sleeve

**Label: EXACT ENGINE** (engine trades p484 = gross - $4.84 x lots, 2 lots, trading date ET+7h, 42 months, Nov 2025 absent from the engine and excluded from week / month counts). EARLIER = 2023-04..2025-09, LATER = 2025-10..2026-10 (forward). Weekly = Monday-based. Selection = IN SAMPLE on all months (the SELECTION CHECK below picks on EARLIER only and reads LATER). Pool: 162 completed exact sets with manifest target 10-25 pt; 41 pass the gates (>= 100 trades, positive EARLIER and LATER at 2 lots alone). "run-merged confirmed" = an IRX_ / IRC_ set (IRX built it on run-merged prints); the other sets (IRN_ sized variants of the IR2 manifest, IR_ / IRR_ books) are NOT confirmed buildable on a trades-with-side feed and are marked. The clean pick at 2025-06 / 2025-09 is NOT applied here (it exists for the IRX Asia / NY PM books only); full stops are reported, not a gate.

**HEADLINE = the ten WITHOUT unaudited sets (F* sets and the ladder IRL cells are with AUD until AUD_FSETS.md); IRX_F019 is cleared but REJECTED by IRX and is listed beside the ten, not in it; H011 is a flagged lead beside the ten. Ten WITH the unaudited sets (flagged, not for the relay): confirmed pool IRL_N9_15_120, IRX_H019, IRX_F028, IRL_NP_10_200, IRX_AS07, IRL_N6_10_150, IRL_A2_10_150, IRX_LO02, IRL_A6_12_200, IRX_NP02; whole pool IRN_AS008, IRL_N9_15_120, IRX_H019, IRX_AS07, IRN_NP016, IRN_AS038, IRL_A2_10_150, IRL_N6_10_200, IRX_NP02, IRL_NP_10_200 (section 2b).**

**ANSWER FIRST (exact engine, 2 lots per book; EARLIER 2023-04..2025-09, LATER 2025-10..2026-10; auto-generated each run).** (1) CONFIRMED pool (IRX / IRC / ladder IRL sets, run-merged): 8 books selected: IRX_H003, IRX_LO02, IRX_H017, IRX_NP02, IRX_H019, IRX_H016, IRX_AS07, IRX_H002. Together net $978,526 (EARLIER $629,436, LATER $349,090), weekly max DD -$51,419, worst week -$46,803; sessions Asia 6, London 1, NY AM 0, NY PM 1. (2) WHOLE pool (adds IRN_ sets whose run-merged buildability is NOT confirmed): 10 books: IRN_AS008, IRX_AS07, IRX_H019, IRN_LO004, IRX_NP02, IRN_AS038, IRN_NP016, IRN_NY009, IRN_NP003, IRX_H003. Together net $867,510 (EARLIER $499,775, LATER $367,735), weekly max DD -$11,661, worst week -$11,661; sessions Asia 5, London 1, NY AM 1, NY PM 3. NY AM sets scored at T 10-25 in the pool: 55. (3) Selection check: the whole-pool pick made on EARLIER only reads LATER $369,504 with weekly DD -$24,159; the all-months pick reads LATER $367,735 with DD -$11,608 (section 3). (4) 4-pt comparison, section 1 and 2 tables (only cells with a 4-pt exact twin): see the last columns; sums are printed under each table. A step marked NO in the greedy log did not satisfy "weekly max DD and worst week not worse" and used best income / DD. Re-run: python3 code/irj/IRJ_ten.py (new exact sets: manifest rows in /mnt/l2/l2vast/_dynexit/IR_manifest_*.tsv, or ladder names TL3_DX_<NY|AS|NP>_IRL_<code>_<T>_<S>_A and the catalog).

**AUDIT STATUS of every H* / F* set in the pool (AUD_ROUND2.md verdicts; a trade-by-trade DD column is in every ten table):** IRL_A2_10_120 = UNAUDITED ladder cell (AUD pending); IRL_A2_10_150 = UNAUDITED ladder cell (AUD pending); IRL_A2_10_200 = UNAUDITED ladder cell (AUD pending); IRL_A2_12_120 = UNAUDITED ladder cell (AUD pending); IRL_A2_12_150 = UNAUDITED ladder cell (AUD pending); IRL_A2_12_200 = UNAUDITED ladder cell (AUD pending); IRL_A2_15_120 = UNAUDITED ladder cell (AUD pending); IRL_A2_15_200 = UNAUDITED ladder cell (AUD pending); IRL_A2_25_120 = UNAUDITED ladder cell (AUD pending); IRL_A2_25_150 = UNAUDITED ladder cell (AUD pending); IRL_A6_10_120 = UNAUDITED ladder cell (AUD pending); IRL_A6_10_150 = UNAUDITED ladder cell (AUD pending); IRL_A6_10_200 = UNAUDITED ladder cell (AUD pending); IRL_A6_12_120 = UNAUDITED ladder cell (AUD pending); IRL_A6_12_150 = UNAUDITED ladder cell (AUD pending); IRL_A6_12_200 = UNAUDITED ladder cell (AUD pending); IRL_A6_15_100 = UNAUDITED ladder cell (AUD pending); IRL_A6_15_120 = UNAUDITED ladder cell (AUD pending); IRL_A6_15_200 = UNAUDITED ladder cell (AUD pending); IRL_A6_20_100 = UNAUDITED ladder cell (AUD pending); IRL_A6_20_150 = UNAUDITED ladder cell (AUD pending); IRL_A6_20_200 = UNAUDITED ladder cell (AUD pending); IRL_A6_25_100 = UNAUDITED ladder cell (AUD pending); IRL_A6_25_120 = UNAUDITED ladder cell (AUD pending); IRL_A6_25_200 = UNAUDITED ladder cell (AUD pending); IRL_N6_10_100 = UNAUDITED ladder cell (AUD pending); IRL_N6_10_120 = UNAUDITED ladder cell (AUD pending); IRL_N6_10_150 = UNAUDITED ladder cell (AUD pending); IRL_N6_10_200 = UNAUDITED ladder cell (AUD pending); IRL_N6_12_100 = UNAUDITED ladder cell (AUD pending); IRL_N6_12_120 = UNAUDITED ladder cell (AUD pending); IRL_N6_12_150 = UNAUDITED ladder cell (AUD pending); IRL_N6_12_200 = UNAUDITED ladder cell (AUD pending); IRL_N6_15_100 = UNAUDITED ladder cell (AUD pending); IRL_N6_15_120 = UNAUDITED ladder cell (AUD pending); IRL_N6_15_150 = UNAUDITED ladder cell (AUD pending); IRL_N6_15_200 = UNAUDITED ladder cell (AUD pending); IRL_N6_20_100 = UNAUDITED ladder cell (AUD pending); IRL_N6_20_120 = UNAUDITED ladder cell (AUD pending); IRL_N6_20_150 = UNAUDITED ladder cell (AUD pending); IRL_N6_20_200 = UNAUDITED ladder cell (AUD pending); IRL_N6_25_100 = UNAUDITED ladder cell (AUD pending); IRL_N6_25_120 = UNAUDITED ladder cell (AUD pending); IRL_N6_25_150 = UNAUDITED ladder cell (AUD pending); IRL_N6_25_200 = UNAUDITED ladder cell (AUD pending); IRL_N9_10_100 = UNAUDITED ladder cell (AUD pending); IRL_N9_10_120 = UNAUDITED ladder cell (AUD pending); IRL_N9_10_150 = UNAUDITED ladder cell (AUD pending); IRL_N9_10_200 = UNAUDITED ladder cell (AUD pending); IRL_N9_12_100 = UNAUDITED ladder cell (AUD pending); IRL_N9_12_120 = UNAUDITED ladder cell (AUD pending); IRL_N9_12_150 = UNAUDITED ladder cell (AUD pending); IRL_N9_12_200 = UNAUDITED ladder cell (AUD pending); IRL_N9_15_100 = UNAUDITED ladder cell (AUD pending); IRL_N9_15_120 = UNAUDITED ladder cell (AUD pending); IRL_N9_15_150 = UNAUDITED ladder cell (AUD pending); IRL_N9_15_200 = UNAUDITED ladder cell (AUD pending); IRL_N9_20_100 = UNAUDITED ladder cell (AUD pending); IRL_N9_20_120 = UNAUDITED ladder cell (AUD pending); IRL_N9_20_150 = UNAUDITED ladder cell (AUD pending); IRL_N9_20_200 = UNAUDITED ladder cell (AUD pending); IRL_N9_25_100 = UNAUDITED ladder cell (AUD pending); IRL_N9_25_120 = UNAUDITED ladder cell (AUD pending); IRL_N9_25_150 = UNAUDITED ladder cell (AUD pending); IRL_N9_25_200 = UNAUDITED ladder cell (AUD pending); IRL_NP_10_120 = UNAUDITED ladder cell (AUD pending); IRL_NP_10_200 = UNAUDITED ladder cell (AUD pending); IRL_NP_12_120 = UNAUDITED ladder cell (AUD pending); IRL_NP_12_200 = UNAUDITED ladder cell (AUD pending); IRL_NP_15_120 = UNAUDITED ladder cell (AUD pending); IRL_NP_20_100 = UNAUDITED ladder cell (AUD pending); IRL_NP_20_120 = UNAUDITED ladder cell (AUD pending); IRL_NP_20_150 = UNAUDITED ladder cell (AUD pending); IRL_NP_20_200 = UNAUDITED ladder cell (AUD pending); IRL_NP_25_100 = UNAUDITED ladder cell (AUD pending); IRL_NP_25_120 = UNAUDITED ladder cell (AUD pending); IRX_F001 = UNAUDITED (AUD_FSETS pending); IRX_F019 = AUD clean but REJECTED by IRX for the ten (NY AM ~210 trades/month, near chance above ~10 pt, sleeve weekly DD $11.5k -> $26.8k, 1,770 stops); IRX_F024 = UNAUDITED (AUD_FSETS pending); IRX_F028 = UNAUDITED (AUD_FSETS pending); IRX_F030 = UNAUDITED (AUD_FSETS pending); IRX_F031 = UNAUDITED (AUD_FSETS pending); IRX_G002 = UNAUDITED (AUD_FSETS pending); IRX_H002 = AUD: clean (released); IRX_H003 = AUD: clean (released); IRX_H005 = not audited: excluded; IRX_H008 = not audited: excluded; IRX_H009 = not audited: excluded; IRX_H010 = not audited: excluded; IRX_H011 = AUD: bookkeeping-clean LEAD only, kept OUT of the ten; IRX_H012 = AUD: WITHDRAWN (duplicate of H011); IRX_H013 = not audited: excluded; IRX_H014 = not audited: excluded; IRX_H016 = AUD: clean (released); IRX_H017 = AUD: clean (released); IRX_H018 = not audited: excluded; IRX_H019 = AUD: clean (released). Rule applied: CLEAN sets are eligible; H012 is withdrawn (counted once with H011); **H011 is a flagged LEAD, NOT in the ten** (engine net $385k vs tick-tape about $182k at 2 lots, trade-by-trade DD $24.5k, 52% of net in 2026); other H* are not audited and stay excluded; other F* are not audited and are included but flagged. Ten WITH H011, F019 and every unaudited H* (do NOT use): confirmed pool IRX_H011, IRX_F019, IRL_N9_10_120, IRL_A6_12_200, IRL_N6_10_100, IRL_NP_20_200, IRL_A2_10_150, IRX_NP02, IRX_H003, IRX_AS07; whole pool IRX_H011, IRN_NP003, IRN_AS039, IRX_H005, IRX_H016, IRL_A6_15_200, IRL_N9_15_120, IRX_LO02, IRX_F019, IRX_H019.

**Flagged LEAD beside the ten, IRX_H011** (Asia, exact engine 2 lots): 2880 trades, net $363,912 (EARLIER $155,829, LATER $208,083), weekly max DD -$14,823, trade-by-trade DD -$25,023, full stops 307.

## 1. The ten, run-merged-CONFIRMED pool only (IRX / IRC sets): 8 books available

### Greedy on the joint sleeve (confirmed pool)

| book | trades | net | per month (41 months with data) | weekly max DD | worst week | worst day | full stops | bell-exit losses | largest loss | positive weeks / months (all) | positive weeks EARLIER/LATER | EARLIER net | LATER net | weekly DD EARLIER | weekly DD LATER | trade-by-trade DD (realized, by exit time) | share of net in 2026 | net share by year 2023/24/25/26 | trades per month |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. IRX_H003 [Asia vsess 25/150 vsess_200, AUD: clean (released)] | 1661 | $200,537 | $4,891 | -$22,997 | -$15,947 | -$11,967 | 71 | 356 | -$6,075 | 61% / 62% | 59%/64% | $96,762 | $103,775 | -$20,705 | -$22,997 | -$32,933 | 39% | 16/4/41/39% | 40.5 |
| 2. IRX_LO02 [London vol 15/150 barnative_profile] | 693 | $87,342 | $2,130 | -$12,423 | -$5,169 | -$6,015 | 9 | 136 | -$6,015 | 63% / 64% | 61%/66% | $52,823 | $34,519 | -$7,845 | -$12,423 | -$13,942 | 34% | 4/29/34/34% | 16.9 |
| 3. IRX_H017 [Asia mom 15/90 mom_20, AUD: clean (released)] | 3097 | $148,751 | $3,628 | -$38,626 | -$22,834 | -$13,128 | 232 | 425 | -$3,695 | 62% / 62% | 64%/57% | $114,538 | $34,213 | -$20,064 | -$38,626 | -$48,662 | 20% | -1/34/47/20% | 75.5 |
| 4. IRX_NP02 [NY PM tik 25/150 bands_keltner] | 190 | $49,576 | $1,209 | -$8,908 | -$6,010 | -$6,045 | 4 | 42 | -$6,045 | 43% / 62% | 41%/45% | $31,697 | $17,879 | -$8,908 | -$5,958 | -$9,539 | 18% | -1/17/66/18% | 4.6 |
| 5. IRX_H019 [Asia cdr 20/90 cdr_160, AUD: clean (released)] | 461 | $75,658 | $1,845 | -$12,881 | -$8,393 | -$6,689 | 35 | 79 | -$3,670 | 65% / 71% | 62%/74% | $48,587 | $27,070 | -$11,234 | -$12,881 | -$14,472 | 35% | 14/13/38/35% | 11.2 |
| 6. IRX_H016 [Asia cusum 20/120 cusum_28, AUD: clean (released)] | 878 | $123,971 | $3,024 | -$22,000 | -$13,163 | -$9,259 | 37 | 182 | -$4,840 | 63% / 69% | 63%/60% | $91,860 | $32,111 | -$12,806 | -$22,000 | -$24,532 | 29% | 12/27/32/29% | 21.4 |
| 7. IRX_AS07 [Asia dib 15/150 levels_fib60] | 440 | $70,606 | $1,722 | -$9,431 | -$6,025 | -$6,025 | 8 | 69 | -$6,025 | 63% / 74% | 62%/66% | $36,422 | $34,184 | -$7,760 | -$9,120 | -$12,089 | 48% | 6/19/28/48% | 10.7 |
| 8. IRX_H002 [Asia mom 25/150 mom_20, AUD: clean (released)] | 2115 | $222,087 | $5,417 | -$51,559 | -$21,195 | -$16,211 | 96 | 480 | -$6,085 | 63% / 76% | 66%/57% | $156,747 | $65,340 | -$11,002 | -$51,559 | -$58,548 | 21% | 6/22/51/21% | 51.6 |
| **THE 8 SELECTED (sum, 2 lots each)** | 9535 | $978,526 | $23,866 | -$51,419 | -$46,803 | -$25,219 | 492 | 1769 | -$6,085 | 69% / 86% | 71%/64% | $629,436 | $349,090 | -$22,315 | -$51,419 | -$75,045 | 30% | 8/20/42/30% | 232.6 |

Greedy log (book, joint income, joint weekly max DD, joint worst week, met the "no worse DD / worst week" rule): IRX_H003 $200,537 / -$22,997 / -$15,947 / yes; IRX_LO02 $287,878 / -$21,170 / -$15,691 / yes; IRX_H017 $436,629 / -$23,136 / -$23,136 / NO; IRX_NP02 $486,205 / -$23,136 / -$23,136 / yes; IRX_H019 $561,863 / -$23,373 / -$23,373 / NO; IRX_H016 $685,834 / -$24,215 / -$23,758 / NO; IRX_AS07 $756,439 / -$27,972 / -$27,972 / NO; IRX_H002 $978,526 / -$51,419 / -$46,803 / NO

Pairwise daily-P&L correlation among the ten: mean 0.038, max 0.411, min -0.115. Same-day full stops: 232 days with >=1 stop, 111 days with 2+ books stopped, max 5 at once. **Worst-case simultaneous opens: 6 of the ten books (12 lots) at the same time.** Correlation of the ten with the build: 0.013. Per session: Asia 6, London 1, NY AM 0, NY PM 1.

| book (target T) vs same cell at 4 pt | net at T | weekly DD at T | net / DD at T | net at 4 pt | weekly DD at 4 pt | net / DD at 4 pt |
|---|---|---|---|---|---|---|
| IRX_H003 25/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_LO02 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_H017 15/90 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_NP02 25/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_H019 20/90 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_H016 20/120 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_AS07 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_H002 25/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |

## 2. The ten, whole pool (adds IRN_ / IR_ sets whose run-merged buildability is not confirmed)

### Greedy on the joint sleeve (whole pool)

| book | trades | net | per month (41 months with data) | weekly max DD | worst week | worst day | full stops | bell-exit losses | largest loss | positive weeks / months (all) | positive weeks EARLIER/LATER | EARLIER net | LATER net | weekly DD EARLIER | weekly DD LATER | trade-by-trade DD (realized, by exit time) | share of net in 2026 | net share by year 2023/24/25/26 | trades per month |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. IRN_AS008 [Asia tsf 10/150 barnative_avwap, run-merged NOT confirmed] | 403 | $75,224 | $1,835 | -$4,162 | -$3,663 | -$5,614 | 2 | 51 | -$6,000 | 66% / 81% | 60%/81% | $33,578 | $41,646 | -$3,427 | -$4,162 | -$6,043 | 49% | 1/20/30/49% | 9.8 |
| 2. IRX_AS07 [Asia dib 15/150 levels_fib60] | 440 | $70,606 | $1,722 | -$9,431 | -$6,025 | -$6,025 | 8 | 69 | -$6,025 | 63% / 74% | 62%/66% | $36,422 | $34,184 | -$7,760 | -$9,120 | -$12,089 | 48% | 6/19/28/48% | 10.7 |
| 3. IRX_H019 [Asia cdr 20/90 cdr_160, AUD: clean (released)] | 461 | $75,658 | $1,845 | -$12,881 | -$8,393 | -$6,689 | 35 | 79 | -$3,670 | 65% / 71% | 62%/74% | $48,587 | $27,070 | -$11,234 | -$12,881 | -$14,472 | 35% | 14/13/38/35% | 11.2 |
| 4. IRN_LO004 [London tsf 20/150 levels_ob5, run-merged NOT confirmed] | 973 | $123,271 | $3,007 | -$29,515 | -$7,778 | -$8,683 | 21 | 216 | -$6,030 | 61% / 62% | 63%/57% | $99,013 | $24,259 | -$11,529 | -$25,427 | -$31,578 | 25% | 27/37/11/25% | 23.7 |
| 5. IRX_NP02 [NY PM tik 25/150 bands_keltner] | 190 | $49,576 | $1,209 | -$8,908 | -$6,010 | -$6,045 | 4 | 42 | -$6,045 | 43% / 62% | 41%/45% | $31,697 | $17,879 | -$8,908 | -$5,958 | -$9,539 | 18% | -1/17/66/18% | 4.6 |
| 6. IRN_AS038 [Asia tsf 15/150 bands_atrchan, run-merged NOT confirmed] | 310 | $59,329 | $1,447 | -$8,977 | -$5,799 | -$5,950 | 2 | 70 | -$5,950 | 61% / 67% | 55%/74% | $24,502 | $34,827 | -$8,977 | -$5,878 | -$9,071 | 56% | -10/24/30/56% | 7.6 |
| 7. IRN_NP016 [NY PM nbtop_NYPM 10/150 drb_2000, run-merged NOT confirmed] | 544 | $43,219 | $1,054 | -$19,679 | -$5,619 | -$6,005 | 11 | 54 | -$6,015 | 70% / 64% | 73%/64% | $27,645 | $15,574 | -$16,784 | -$11,140 | -$20,845 | 57% | 42/25/-24/57% | 13.3 |
| 8. IRN_NY009 [NY AM t3_bmsgq 10/150 structure_libpattern, run-merged NOT confirmed] | 735 | $74,190 | $1,810 | -$19,814 | -$5,689 | -$6,010 | 13 | 62 | -$6,015 | 75% / 74% | 73%/79% | $50,959 | $23,232 | -$19,814 | -$9,507 | -$21,846 | 29% | -8/35/44/29% | 17.9 |
| 9. IRN_NP003 [NY PM pnf 12/150 levels_vwap, run-merged NOT confirmed] | 657 | $95,900 | $2,339 | -$14,034 | -$6,714 | -$7,091 | 13 | 68 | -$6,125 | 64% / 79% | 63%/68% | $50,610 | $45,291 | -$14,034 | -$6,376 | -$14,970 | 32% | -2/15/55/32% | 16.0 |
| 10. IRX_H003 [Asia vsess 25/150 vsess_200, AUD: clean (released)] | 1661 | $200,537 | $4,891 | -$22,997 | -$15,947 | -$11,967 | 71 | 356 | -$6,075 | 61% / 62% | 59%/64% | $96,762 | $103,775 | -$20,705 | -$22,997 | -$32,933 | 39% | 16/4/41/39% | 40.5 |
| **THE 10 SELECTED (sum, 2 lots each)** | 6374 | $867,510 | $21,159 | -$11,661 | -$11,661 | -$15,179 | 180 | 1067 | -$6,125 | 76% / 86% | 76%/77% | $499,775 | $367,735 | -$11,661 | -$11,608 | -$24,350 | 38% | 10/19/34/38% | 155.5 |

Greedy log (book, joint income, joint weekly max DD, joint worst week, met the "no worse DD / worst week" rule): IRN_AS008 $75,224 / -$4,162 / -$3,663 / yes; IRX_AS07 $145,830 / -$6,730 / -$6,730 / NO; IRX_H019 $221,487 / -$8,532 / -$5,628 / NO; IRN_LO004 $344,759 / -$10,287 / -$10,287 / NO; IRX_NP02 $394,334 / -$9,922 / -$8,052 / yes; IRN_AS038 $453,664 / -$9,765 / -$9,252 / NO; IRN_NP016 $496,883 / -$10,995 / -$10,791 / NO; IRN_NY009 $571,073 / -$10,911 / -$10,850 / NO; IRN_NP003 $666,973 / -$13,063 / -$9,994 / NO; IRX_H003 $867,510 / -$11,661 / -$11,661 / NO

Pairwise daily-P&L correlation among the ten: mean 0.016, max 0.181, min -0.063. Same-day full stops: 140 days with >=1 stop, 27 days with 2+ books stopped, max 3 at once. **Worst-case simultaneous opens: 4 of the ten books (8 lots) at the same time.** Correlation of the ten with the build: 0.026. Per session: Asia 5, London 1, NY AM 1, NY PM 3.

| book (target T) vs same cell at 4 pt | net at T | weekly DD at T | net / DD at T | net at 4 pt | weekly DD at 4 pt | net / DD at 4 pt |
|---|---|---|---|---|---|---|
| IRN_AS008 10/150 -> IR_AS07 4/150 | $75,224 | -$4,162 | 18.1 | $23,774 | -$6,861 | 3.5 |
| IRX_AS07 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_H019 20/90 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRN_LO004 20/150 -> IR_LO06 4/150 | $123,271 | -$29,515 | 4.2 | $27,285 | -$21,198 | 1.3 |
| IRX_NP02 25/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRN_AS038 15/150 -> IR_AS01 4/150 | $59,329 | -$8,977 | 6.6 | $28,850 | -$1,797 | 16.1 |
| IRN_NP016 10/150 -> IR_NP02 4/150 | $43,219 | -$19,679 | 2.2 | $15,557 | -$16,090 | 1.0 |
| IRN_NY009 10/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRN_NP003 12/150 -> IR_NP08 4/150 | $95,900 | -$14,034 | 6.8 | $65,543 | -$8,193 | 8.0 |
| IRX_H003 25/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |

Pairs with a 4-pt twin: 5. Net at T / net at 4 pt: median 2.8x. Dollar weekly DD at T larger than at 4 pt in 4 of 5 (median 1.4x); net / DD better at T in 3 of 5. (Exact engine, 2 lots, all 42 months.)

## 2b. FLAGGED variants that include UNAUDITED sets (F* sets and ladder IRL cells are with AUD; do NOT ship until cleared)

Ladder cells allowed, unaudited F-sets out: confirmed IRL_N9_15_120, IRX_H019, IRL_A2_10_150, IRL_A6_20_100, IRX_AS07, IRL_NP_20_200, IRX_NP02, IRX_H016, IRL_N6_25_200, IRX_H003; whole pool IRN_AS008, IRL_N9_15_120, IRX_H019, IRX_AS07, IRN_NP016, IRN_AS038, IRL_A2_10_150, IRL_N6_10_200, IRX_NP02, IRL_NP_10_200.

### With every unaudited set, confirmed pool

### All unaudited allowed (confirmed pool)

| book | trades | net | per month (41 months with data) | weekly max DD | worst week | worst day | full stops | bell-exit losses | largest loss | positive weeks / months (all) | positive weeks EARLIER/LATER | EARLIER net | LATER net | weekly DD EARLIER | weekly DD LATER | trade-by-trade DD (realized, by exit time) | share of net in 2026 | net share by year 2023/24/25/26 | trades per month |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. IRL_N9_15_120 [NY AM med_dltor 15/120 bands_keltner, UNAUDITED ladder cell (AUD pending)] | 576 | $121,769 | $2,970 | -$7,765 | -$5,354 | -$4,815 | 21 | 56 | -$4,815 | 70% / 74% | 70%/72% | $93,732 | $28,037 | -$7,013 | -$7,349 | -$10,300 | 23% | 29/27/21/23% | 14.0 |
| 2. IRX_H019 [Asia cdr 20/90 cdr_160, AUD: clean (released)] | 461 | $75,658 | $1,845 | -$12,881 | -$8,393 | -$6,689 | 35 | 79 | -$3,670 | 65% / 71% | 62%/74% | $48,587 | $27,070 | -$11,234 | -$12,881 | -$14,472 | 35% | 14/13/38/35% | 11.2 |
| 3. IRX_F028 [NY AM dib 25/90 dib_70000, UNAUDITED (AUD_FSETS pending)] | 1612 | $233,016 | $5,683 | -$17,175 | -$16,845 | -$10,242 | 211 | 164 | -$3,650 | 63% / 67% | 65%/58% | $152,647 | $80,368 | -$17,175 | -$16,845 | -$20,171 | 30% | 18/32/21/30% | 39.3 |
| 4. IRL_NP_10_200 [NY PM dol 10/200 structure_on_reject, UNAUDITED ladder cell (AUD pending)] | 165 | $16,243 | $396 | -$5,891 | -$5,635 | -$5,635 | 0 | 19 | -$5,635 | 49% / 71% | 50%/43% | $7,213 | $9,030 | -$5,891 | -$2,894 | -$6,672 | 35% | 11/28/26/35% | 4.0 |
| 5. IRX_AS07 [Asia dib 15/150 levels_fib60] | 440 | $70,606 | $1,722 | -$9,431 | -$6,025 | -$6,025 | 8 | 69 | -$6,025 | 63% / 74% | 62%/66% | $36,422 | $34,184 | -$7,760 | -$9,120 | -$12,089 | 48% | 6/19/28/48% | 10.7 |
| 6. IRL_N6_10_150 [NY AM dol 10/150 bands_atrchan, UNAUDITED ladder cell (AUD pending)] | 325 | $43,849 | $1,069 | -$12,279 | -$8,579 | -$5,990 | 3 | 26 | -$5,990 | 69% / 74% | 69%/70% | $25,463 | $18,386 | -$12,279 | -$5,188 | -$13,060 | 42% | 16/2/40/42% | 7.9 |
| 7. IRL_A2_10_150 [Asia IRX_AS02 T10 S 10/150 ?, UNAUDITED ladder cell (AUD pending)] | 419 | $28,909 | $705 | -$12,263 | -$7,029 | -$5,965 | 4 | 71 | -$5,965 | 66% / 67% | 62%/74% | $17,851 | $11,058 | -$12,263 | -$10,605 | -$14,215 | 30% | 27/15/28/30% | 10.2 |
| 8. IRX_LO02 [London vol 15/150 barnative_profile] | 693 | $87,342 | $2,130 | -$12,423 | -$5,169 | -$6,015 | 9 | 136 | -$6,015 | 63% / 64% | 61%/66% | $52,823 | $34,519 | -$7,845 | -$12,423 | -$13,942 | 34% | 4/29/34/34% | 16.9 |
| 9. IRL_A6_12_200 [Asia IRX_AS11 T12 S 12/200 ?, UNAUDITED ladder cell (AUD pending)] | 780 | $79,195 | $1,932 | -$14,634 | -$6,584 | -$8,015 | 9 | 117 | -$8,015 | 66% / 76% | 67%/64% | $51,196 | $27,999 | -$12,907 | -$14,634 | -$17,913 | 22% | 14/14/50/22% | 19.0 |
| 10. IRX_NP02 [NY PM tik 25/150 bands_keltner] | 190 | $49,576 | $1,209 | -$8,908 | -$6,010 | -$6,045 | 4 | 42 | -$6,045 | 43% / 62% | 41%/45% | $31,697 | $17,879 | -$8,908 | -$5,958 | -$9,539 | 18% | -1/17/66/18% | 4.6 |
| **THE 10 SELECTED (sum, 2 lots each)** | 5661 | $806,162 | $19,662 | -$16,487 | -$14,952 | -$14,398 | 304 | 779 | -$8,015 | 75% / 88% | 76%/74% | $517,632 | $288,530 | -$14,952 | -$16,487 | -$27,385 | 31% | 15/23/32/31% | 138.1 |

Greedy log (book, joint income, joint weekly max DD, joint worst week, met the "no worse DD / worst week" rule): IRL_N9_15_120 $121,769 / -$7,765 / -$5,354 / yes; IRX_H019 $197,427 / -$8,754 / -$6,973 / NO; IRX_F028 $430,443 / -$15,512 / -$12,155 / NO; IRL_NP_10_200 $446,685 / -$14,972 / -$11,760 / yes; IRX_AS07 $517,291 / -$13,904 / -$11,760 / yes; IRL_N6_10_150 $561,140 / -$13,123 / -$10,979 / yes; IRL_A2_10_150 $590,049 / -$13,395 / -$13,395 / NO; IRX_LO02 $677,391 / -$14,142 / -$14,142 / NO; IRL_A6_12_200 $756,586 / -$14,801 / -$14,801 / NO; IRX_NP02 $806,162 / -$16,487 / -$14,952 / NO

Pairwise daily-P&L correlation among the ten: mean -0.002, max 0.073, min -0.083. Same-day full stops: 230 days with >=1 stop, 37 days with 2+ books stopped, max 3 at once. **Worst-case simultaneous opens: 4 of the ten books (8 lots) at the same time.** Correlation of the ten with the build: 0.045. Per session: Asia 4, London 1, NY AM 3, NY PM 2.

| book (target T) vs same cell at 4 pt | net at T | weekly DD at T | net / DD at T | net at 4 pt | weekly DD at 4 pt | net / DD at 4 pt |
|---|---|---|---|---|---|---|
| IRL_N9_15_120 15/120 -> TL3_DX_NY_IRX_P200_4_120_A | $121,769 | -$7,765 | 15.7 | $41,572 | -$6,819 | 6.1 |
| IRX_H019 20/90 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_F028 25/90 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRL_NP_10_200 10/200 -> TL3_DX_NP_IRL_NP_4_200_A | $16,243 | -$5,891 | 2.8 | $14,246 | -$4,374 | 3.3 |
| IRX_AS07 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRL_N6_10_150 10/150 -> TL3_DX_NY_IRX_N6G2_A | $43,849 | -$12,279 | 3.6 | $41,356 | -$3,802 | 10.9 |
| IRL_A2_10_150 10/150 -> TL3_DX_AS_IRL_A2_4_150_A | $28,909 | -$12,263 | 2.4 | $18,036 | -$5,348 | 3.4 |
| IRX_LO02 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRL_A6_12_200 12/200 -> TL3_DX_AS_IRL_A6_4_200_A | $79,195 | -$14,634 | 5.4 | $42,355 | -$13,584 | 3.1 |
| IRX_NP02 25/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |

Pairs with a 4-pt twin: 5. Net at T / net at 4 pt: median 1.6x. Dollar weekly DD at T larger than at 4 pt in 5 of 5 (median 1.3x); net / DD better at T in 2 of 5. (Exact engine, 2 lots, all 42 months.)

### With every unaudited set, whole pool

### All unaudited allowed (whole pool)

| book | trades | net | per month (41 months with data) | weekly max DD | worst week | worst day | full stops | bell-exit losses | largest loss | positive weeks / months (all) | positive weeks EARLIER/LATER | EARLIER net | LATER net | weekly DD EARLIER | weekly DD LATER | trade-by-trade DD (realized, by exit time) | share of net in 2026 | net share by year 2023/24/25/26 | trades per month |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. IRN_AS008 [Asia tsf 10/150 barnative_avwap, run-merged NOT confirmed] | 403 | $75,224 | $1,835 | -$4,162 | -$3,663 | -$5,614 | 2 | 51 | -$6,000 | 66% / 81% | 60%/81% | $33,578 | $41,646 | -$3,427 | -$4,162 | -$6,043 | 49% | 1/20/30/49% | 9.8 |
| 2. IRL_N9_15_120 [NY AM med_dltor 15/120 bands_keltner, UNAUDITED ladder cell (AUD pending)] | 576 | $121,769 | $2,970 | -$7,765 | -$5,354 | -$4,815 | 21 | 56 | -$4,815 | 70% / 74% | 70%/72% | $93,732 | $28,037 | -$7,013 | -$7,349 | -$10,300 | 23% | 29/27/21/23% | 14.0 |
| 3. IRX_H019 [Asia cdr 20/90 cdr_160, AUD: clean (released)] | 461 | $75,658 | $1,845 | -$12,881 | -$8,393 | -$6,689 | 35 | 79 | -$3,670 | 65% / 71% | 62%/74% | $48,587 | $27,070 | -$11,234 | -$12,881 | -$14,472 | 35% | 14/13/38/35% | 11.2 |
| 4. IRX_AS07 [Asia dib 15/150 levels_fib60] | 440 | $70,606 | $1,722 | -$9,431 | -$6,025 | -$6,025 | 8 | 69 | -$6,025 | 63% / 74% | 62%/66% | $36,422 | $34,184 | -$7,760 | -$9,120 | -$12,089 | 48% | 6/19/28/48% | 10.7 |
| 5. IRN_NP016 [NY PM nbtop_NYPM 10/150 drb_2000, run-merged NOT confirmed] | 544 | $43,219 | $1,054 | -$19,679 | -$5,619 | -$6,005 | 11 | 54 | -$6,015 | 70% / 64% | 73%/64% | $27,645 | $15,574 | -$16,784 | -$11,140 | -$20,845 | 57% | 42/25/-24/57% | 13.3 |
| 6. IRN_AS038 [Asia tsf 15/150 bands_atrchan, run-merged NOT confirmed] | 310 | $59,329 | $1,447 | -$8,977 | -$5,799 | -$5,950 | 2 | 70 | -$5,950 | 61% / 67% | 55%/74% | $24,502 | $34,827 | -$8,977 | -$5,878 | -$9,071 | 56% | -10/24/30/56% | 7.6 |
| 7. IRL_A2_10_150 [Asia IRX_AS02 T10 S 10/150 ?, UNAUDITED ladder cell (AUD pending)] | 419 | $28,909 | $705 | -$12,263 | -$7,029 | -$5,965 | 4 | 71 | -$5,965 | 66% / 67% | 62%/74% | $17,851 | $11,058 | -$12,263 | -$10,605 | -$14,215 | 30% | 27/15/28/30% | 10.2 |
| 8. IRL_N6_10_200 [NY AM dol 10/200 bands_atrchan, UNAUDITED ladder cell (AUD pending)] | 325 | $42,494 | $1,036 | -$14,834 | -$8,579 | -$7,970 | 1 | 28 | -$7,970 | 69% / 74% | 69%/70% | $22,908 | $19,586 | -$14,834 | -$3,988 | -$15,615 | 43% | 16/1/39/43% | 7.9 |
| 9. IRX_NP02 [NY PM tik 25/150 bands_keltner] | 190 | $49,576 | $1,209 | -$8,908 | -$6,010 | -$6,045 | 4 | 42 | -$6,045 | 43% / 62% | 41%/45% | $31,697 | $17,879 | -$8,908 | -$5,958 | -$9,539 | 18% | -1/17/66/18% | 4.6 |
| 10. IRL_NP_10_200 [NY PM dol 10/200 structure_on_reject, UNAUDITED ladder cell (AUD pending)] | 165 | $16,243 | $396 | -$5,891 | -$5,635 | -$5,635 | 0 | 19 | -$5,635 | 49% / 71% | 50%/43% | $7,213 | $9,030 | -$5,891 | -$2,894 | -$6,672 | 35% | 11/28/26/35% | 4.0 |
| **THE 10 SELECTED (sum, 2 lots each)** | 3833 | $583,027 | $14,220 | -$9,366 | -$7,591 | -$9,488 | 88 | 539 | -$7,970 | 79% / 93% | 79%/77% | $344,136 | $238,890 | -$9,366 | -$7,991 | -$15,099 | 39% | 14/19/28/39% | 93.5 |

Greedy log (book, joint income, joint weekly max DD, joint worst week, met the "no worse DD / worst week" rule): IRN_AS008 $75,224 / -$4,162 / -$3,663 / yes; IRL_N9_15_120 $196,993 / -$6,930 / -$4,653 / NO; IRX_H019 $272,651 / -$9,652 / -$6,553 / NO; IRX_AS07 $343,257 / -$9,564 / -$5,652 / yes; IRN_NP016 $386,476 / -$9,356 / -$8,926 / NO; IRN_AS038 $445,805 / -$8,336 / -$8,336 / yes; IRL_A2_10_150 $474,714 / -$8,230 / -$7,551 / yes; IRL_N6_10_200 $517,208 / -$8,464 / -$7,160 / NO; IRX_NP02 $566,784 / -$9,366 / -$8,710 / NO; IRL_NP_10_200 $583,027 / -$9,366 / -$7,591 / yes

Pairwise daily-P&L correlation among the ten: mean 0.010, max 0.133, min -0.060. Same-day full stops: 79 days with >=1 stop, 9 days with 2+ books stopped, max 2 at once. **Worst-case simultaneous opens: 4 of the ten books (8 lots) at the same time.** Correlation of the ten with the build: 0.089. Per session: Asia 5, London 0, NY AM 2, NY PM 3.

| book (target T) vs same cell at 4 pt | net at T | weekly DD at T | net / DD at T | net at 4 pt | weekly DD at 4 pt | net / DD at 4 pt |
|---|---|---|---|---|---|---|
| IRN_AS008 10/150 -> IR_AS07 4/150 | $75,224 | -$4,162 | 18.1 | $23,774 | -$6,861 | 3.5 |
| IRL_N9_15_120 15/120 -> TL3_DX_NY_IRX_P200_4_120_A | $121,769 | -$7,765 | 15.7 | $41,572 | -$6,819 | 6.1 |
| IRX_H019 20/90 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRX_AS07 15/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRN_NP016 10/150 -> IR_NP02 4/150 | $43,219 | -$19,679 | 2.2 | $15,557 | -$16,090 | 1.0 |
| IRN_AS038 15/150 -> IR_AS01 4/150 | $59,329 | -$8,977 | 6.6 | $28,850 | -$1,797 | 16.1 |
| IRL_A2_10_150 10/150 -> TL3_DX_AS_IRL_A2_4_150_A | $28,909 | -$12,263 | 2.4 | $18,036 | -$5,348 | 3.4 |
| IRL_N6_10_200 10/200 -> TL3_DX_NY_IRL_N6_4_200_A | $42,494 | -$14,834 | 2.9 | $41,356 | -$3,802 | 10.9 |
| IRX_NP02 25/150 | no 4-pt exact set with the same bar / trigger / stop |  |  |  |  |  |
| IRL_NP_10_200 10/200 -> TL3_DX_NP_IRL_NP_4_200_A | $16,243 | -$5,891 | 2.8 | $14,246 | -$4,374 | 3.3 |

Pairs with a 4-pt twin: 7. Net at T / net at 4 pt: median 2.1x. Dollar weekly DD at T larger than at 4 pt in 6 of 7 (median 1.3x); net / DD better at T in 3 of 7. (Exact engine, 2 lots, all 42 months.)

## 3. SELECTION CHECK: greedy on EARLIER months only (to 2025-09), then read LATER

**confirmed pool** (overlap of the two tens: 8 books)

| pick | books | EARLIER net | EARLIER weekly DD | LATER net | LATER weekly DD | LATER worst week |
|---|---|---|---|---|---|---|
| pick on EARLIER only | IRX_H002, IRX_AS07, IRX_H016, IRX_LO02, IRX_H019, IRX_H003, IRX_H017, IRX_NP02 | $629,436 | -$22,315 | $349,090 | -$51,419 | -$46,803 |
| pick on ALL months | IRX_H003, IRX_LO02, IRX_H017, IRX_NP02, IRX_H019, IRX_H016, IRX_AS07, IRX_H002 | $629,436 | -$22,315 | $349,090 | -$51,419 | -$46,803 |

**whole pool** (overlap of the two tens: 5 books)

| pick | books | EARLIER net | EARLIER weekly DD | LATER net | LATER weekly DD | LATER worst week |
|---|---|---|---|---|---|---|
| pick on EARLIER only | IRX_H002, IRX_AS07, IRN_LO004, IRN_AS041, IRX_H016, IRX_H019, IRN_NP025, IRN_AS040, IRN_AS008, IRN_NP003 | $636,449 | -$11,274 | $369,504 | -$24,159 | -$23,290 |
| pick on ALL months | IRN_AS008, IRX_AS07, IRX_H019, IRN_LO004, IRX_NP02, IRN_AS038, IRN_NP016, IRN_NY009, IRN_NP003, IRX_H003 | $499,775 | -$11,661 | $367,735 | -$11,608 | -$10,790 |

## 4. Candidates (all 41 eligible, EARLIER / LATER net at 2 lots)

| set | session | bar | trigger | T/S | trades | EARLIER | LATER | run-merged confirmed |
|---|---|---|---|---|---|---|---|---|
| IRX_H002 | Asia | mom | mom_20 | 25/150 | 2115 | $156,747 | $65,340 | yes |
| IRX_H003 | Asia | vsess | vsess_200 | 25/150 | 1661 | $96,762 | $103,775 | yes |
| IRX_H017 | Asia | mom | mom_20 | 15/90 | 3097 | $114,538 | $34,213 | yes |
| IRX_H016 | Asia | cusum | cusum_28 | 20/120 | 878 | $91,860 | $32,111 | yes |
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
| IRX_H019 | Asia | cdr | cdr_160 | 20/90 | 461 | $48,587 | $27,070 | yes |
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