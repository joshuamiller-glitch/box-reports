# EX_NYK4 - NY AM cell k4 (renko_14 FVG retest, e_t60_s120) and twin k6: exact at live lots, corrected-scale re-score, plateau, exits, nulls (EX-NYK4, 2026-12-01)
Research only. Exact engine, fee 4.84 per lot per trade, books MF1 stream of the JL3 clone, 42 months 2023-04..2026-10 (2025-11 absent everywhere and left out of every comparison). Tape = hf_bulk2 / ko_sf estimator, 1 lot. P0 = 2026-05-13.. (exact to 10-30), P1 = 2025-11-13..2026-05-13, P2 = 2025-05-13..11-13, P3 = 2024-11-13..2025-05-13, P4 = 2024-05-13..11-13. Worst NQ quarters QA = Aug-Oct 2023, QB = Jan-Mar 2025. Code and CSVs: code/ex_nyk4/.

## 0. ANSWER FIRST
1. **Scale fix (LEAD order 05:45Z).** k4 / k6 sit on renko_14, a scale-built row, so the stored P1 and parts of P0 / P2 used frozen brick sizes. Re-scored on the corrected bars (EX-SCALEFIX rows, same ko_sf path, NY AM): k4 tape P0 / P1 / P2 / P3 / P4 = 54,419 / 69,541 / 40,173 / 9,598 / 37,185 (was 60,777 / 47,154 / 44,029 / 9,598 / 37,185; P3 and P4 are untouched dates, identical to the dollar = control). P0 max DD 13,082 (was 7,237), R/DD 4.2 (was 8.4). **k4 still passes pass-60 and all-five-positive, P1 gets BIGGER, P0 gets smaller and its drawdown nearly doubles.** All lot-scaled exact runs below were rebuilt on the corrected events (sets TL3_HF_NYS*, TL3_HF_NYT*); the runs on stored-row events are shown only as the old column.
2. **Linear approximation vs exact.** Old claim k4 x2.3: +$407k, DD $66k (stored scale). Exact, corrected scale: 2 lots +$411k / DD $52.7k, 3 lots +$591k / $83.1k; interpolated to 2.3 lots +$465k / $61.8k (stored-scale exact: 2 lots +$348k / $52.7k, 3 lots +$498k / $83.1k, 2.3 lots +$393k / $61.7k). Against MF5 alone (+$372k / DD $95.5k) k4 alone looks better on both counts. The linear scaling was good (income within 2-4%, DD about 7% high) once the engine's give-back lock is scaled with the lots (see caveat 1); with the stock mf_inject the exact run at 2-6 lots is wrong (BookLock fired on 13-17% of trades; VOID, not used).
3. **As REPLACEMENT in the live NY AM row it does not cut drawdown at any size** (drawdown first): replacing MF5 by k4 at 2 / 3 / 4 lots changes the NY AM row 42m max DD +$2.2k / +$2.2k / +$10.9k (113.0k -> 115.2k / 115.2k / 123.9k) and L6M DD +$2.2k / +$3.1k / +$1.5k, for L6M income +$35k / +$74k / +$96k and 42m income +$39k / +$219k / +$384k. Replacing MF2 (NY-VA) is worse: 42m DD +$58k..+$74k (the row's 2023-24 diversification is lost). In the all-day joint replacing MF5 adds +$11k / +$13k / +$21k to the 42m max DD. **Replacement fails the drawdown-first rule.**
4. **As an ADDED book** k4 at 2 lots: NY AM row L6M +$100k at max DD -$0.8k (no change), 2026 +$188k, 42m +$411k at DD +$6.7k; on the all-day joint at 2 lots: 42m +$411k, max DD +$2.1k (98.3k -> 100.5k), L6M +$100k, L6M DD +$3.5k, 2026 worst week 48.8k vs 56.4k. At 3 / 4 lots the joint 42m DD rises +$5.1k / +$12.9k. **2 lots is the only size that is nearly drawdown-neutral; it is an add, not a replacement.**
5. **Plateau (tests re-run on corrected bars): thin.** 5 of 32 e brackets positive in all five periods (was 7); the t120 neighbours that looked good now lose P0 (-5.6k / -4.4k); only t60_s120 T0 / T60, t40_s120_T60 and t60_s60 hold; stop 120 is the grid edge. Trigger parameters are inert (look 10 / 20 / 40 identical; w 1.0 switches the trigger off). Filter-set neighbours hold the sign in all five periods but with P0 DD 17-20k vs 13.1k for the full set (corrected).
6. **Non-fixed exits: none passes.** 8 exits on corrected events: best strict result LT50 (P0+P1+P2 net 83.3k vs bare 149.5k = 56%, below the 90% test); T60 cuts the 42m DD 28.8k -> 22.9k for -4% 42m net but keeps only 84% of P0+P1+P2 net; T180 is inert. Walk-forward pick (6-month lookback, 2-week refit, gate 58%): share of periods better than bare 18-41% for every rule; **gate failed, bare fixed bracket stays.**
7. **Nulls and the other robustness tests.** Prefix (no look-ahead): PASS. Cell day-shift null and population null were run on STORED-scale rows by the sibling fork; they are NOT redone on corrected scale (re-selection on shifted data is not affordable on the loaded servers): they show k4 beats 21 of 21 shifts in P0, P1, P2, P4 (P3 not distinguished: 8 of 21), best R/DD 8.4 vs null max 6.9, but the number of passers at >= 1/session is not distinguished from the null (real 666 vs median 285, 4 of 21 shifts above). Corrected-scale P0 R/DD is 4.2, below the stored 8.4: the population-null R/DD margin quoted is therefore for the old number and should be read as void for the headline.
8. **Where k4 fails or is weak (plain):** (a) fails the drawdown-first replacement test at every lot size; (b) P0 R/DD halves on corrected bars; (c) P3 is weak and concentrated (tape +9.6k, -15.9k without its 5 best days; P4 87% from July 2024); (d) the bracket plateau is one-sided (edge of grid) and thin; (e) the L2_ofi5 filter uses `tables/NQ/1s` files only up to 2026-10-11, so the P0 signals stop on 2026-10-09 (with the ext files, stored-scale P0 would be 411 trades +$76.8k) and every P0 / L3M / L6M number here omits 3.5 weeks of signals; (f) pick contamination: chosen on P0..P2 out of about 6.35M cells.

## 1. LOTS, REPLACEMENT, ADD (corrected scale; exact engine; mfq_inject: lock R follows lots; live MF tag cap 72000/21600; no live sizer)
### 1.1 EXACT RUNS AT LIVE LOT SIZES: k4 and k6 alone (exact engine, MF1 stream of the JL3 clone, p484 fee, 42 months 2023-04..2026-10 without 2025-11; net $ / max DD $ of the entry-ordered trade series per period; L = nominal lots, no sizer)

| cell | lots | trades | P0 net / DD | P1 net | P2 net | P3 net | P4 net | Q 2023-08..10 | Q 2025-01..03 | 42m net / DD | worst week 42m | L3M | L6M | 2026 | all positive P0..P4 | both Q > 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| k4 | 1 | 1718 | 42,966 / 7,583 | 63,345 | 42,920 | 13,537 | 37,840 | 3,468 | 5,444 | 198,195 / 28,817 | 11,047 | 15,918 | 49,849 | 89,869 | yes | yes |
| k4 | 2 | 1698 | 87,191 / 20,051 | 130,567 | 91,040 | 29,240 | 68,895 | 9,140 | 11,881 | 410,733 / 52,736 | 21,130 | 40,180 | 99,741 | 187,994 | yes | yes |
| k4 | 3 | 1678 | 119,620 / 29,510 | 194,413 | 117,743 | 46,179 | 113,899 | 12,318 | 22,223 | 590,923 / 83,068 | 28,139 | 48,217 | 138,993 | 274,178 | yes | yes |
| k4 | 4 | 1669 | 135,956 / 37,945 | 253,934 | 160,768 | 59,920 | 141,981 | 17,814 | 31,658 | 756,013 / 107,307 | 37,567 | 45,593 | 160,977 | 339,369 | yes | yes |
| k4 | 6 | 1615 | 170,585 / 58,099 | 297,532 | 229,756 | 114,056 | 214,462 | 34,903 | 58,231 | 1,048,066 / 146,972 | 51,240 | 60,763 | 183,243 | 400,785 | yes | yes |
| k6 | 2 | 1967 | 81,083 / 18,536 | 106,540 | 79,483 | 34,425 | 60,248 | -2,395 | 14,288 | 369,250 / 44,805 | 18,855 | 34,442 | 93,634 | 170,849 | yes | no |
| k6 | 3 | 1945 | 112,813 / 27,249 | 157,139 | 105,447 | 49,911 | 89,169 | -4,782 | 20,911 | 521,482 / 69,478 | 25,779 | 41,984 | 132,186 | 251,550 | yes | no |
| k6 | 4 | 1936 | 127,665 / 37,567 | 215,336 | 138,243 | 64,779 | 120,807 | -5,611 | 30,037 | 676,221 / 91,275 | 34,427 | 38,080 | 152,686 | 313,862 | yes | no |
| k6 | 6 | 1878 | 158,096 / 56,498 | 238,500 | 193,837 | 107,246 | 167,385 | -6,938 | 41,822 | 882,117 / 138,725 | 51,904 | 49,441 | 170,754 | 360,920 | yes | no |

Live books for reference (true v47 row TL3_DX_NY_SBK4_K1T30, 4 books MF1..MF5): MF5 = NY-OFI (events 3 lots nominal, mean 2.3 after the live sizer in 2026), MF2 = NY-VA (events 6 lots nominal, mean 3.8 in 2026 rows / 3.4 in 2026-06), MF1 = NY-FIB (6 nominal), MF4 = NY-NODE (6 nominal). Book-alone income / max DD (daily) / worst week:

| book | L3M | L6M | 2026 | 42m (2023-04..) | 42m worst week |
|---|---|---|---|---|---|
| MF5 NY-OFI | 18,967 | 65,300 | 23,565 | 371,636 / 95,524 | 40,636 |
| MF2 NY-VA | 18,381 | 125,957 | 107,202 | 218,857 / 109,856 | 53,642 |
| NY AM row (4 books) | 209,442 | 865,164 | 863,167 | 2,280,660 / 113,020 | 57,330 |
| v47 all-day joint (NY+AS+NP+LO) | 565,387 | 1,731,194 | 1,978,700 | 4,578,874 / 98,342 | 56,445 |

### 1.2 REPLACEMENT AND ADD, EXACT (daily series of the exact cell run added to / swapped into the true v47 rows; income / max daily DD / worst week; windows L6M, 2026, 42m)

**Replace MF5 (NY-OFI) in the NY AM row** (live row first)

| set | L3M | L6M | 2026 | 42m | 42m dDD vs live | L6M dDD | L6M d worst week |
|---|---|---|---|---|---|---|---|
| live | 209,442 / 78,756 / 42,577 | 865,164 / 78,756 / 42,625 | 863,167 / 101,819 / 53,947 | 2,280,660 / 113,020 / 57,330 | 0 | 0 | 0 |
| k4 2 lots | 230,655 / 80,966 / 46,446 | 899,606 / 80,966 / 51,087 | 1,027,596 / 92,341 / 59,339 | 2,319,756 / 115,173 / 59,339 | 2,153 | 2,210 | 8,462 |
| k4 3 lots | 238,691 / 81,813 / 48,019 | 938,858 / 81,813 / 49,494 | 1,113,780 / 94,772 / 61,458 | 2,499,946 / 115,244 / 61,458 | 2,224 | 3,057 | 6,869 |
| k4 4 lots | 236,067 / 80,291 / 47,232 | 960,842 / 80,291 / 49,157 | 1,178,971 / 103,244 / 68,392 | 2,665,036 / 123,910 / 68,392 | 10,890 | 1,535 | 6,532 |
| k4 6 lots | 251,237 / 79,545 / 47,927 | 983,108 / 103,296 / 75,577 | 1,240,387 / 120,420 / 81,405 | 2,957,090 / 152,430 / 81,405 | 39,410 | 24,540 | 32,952 |
| k6 2 lots | 224,916 / 79,446 / 44,926 | 893,498 / 79,446 / 48,757 | 1,010,451 / 94,070 / 59,289 | 2,278,274 / 122,946 / 59,289 | 9,926 | 690 | 6,132 |
| k6 3 lots | 232,458 / 78,803 / 45,009 | 932,051 / 78,803 / 46,009 | 1,091,152 / 95,329 / 61,383 | 2,430,505 / 133,451 / 61,383 | 20,431 | 47 | 3,384 |
| k6 4 lots | 228,554 / 77,246 / 44,187 | 952,551 / 77,246 / 44,511 | 1,153,465 / 98,114 / 63,262 | 2,585,244 / 149,395 / 63,262 | 36,375 | -1,510 | 1,886 |
| k6 6 lots | 239,916 / 74,975 / 43,357 | 970,619 / 96,300 / 68,581 | 1,200,522 / 112,725 / 79,485 | 2,791,140 / 188,313 / 79,485 | 75,293 | 17,544 | 25,956 |

**Replace MF2 (NY-VA) in the NY AM row** (live row first)

| set | L3M | L6M | 2026 | 42m | 42m dDD vs live | L6M dDD | L6M d worst week |
|---|---|---|---|---|---|---|---|
| live | 209,442 / 78,756 / 42,577 | 865,164 / 78,756 / 42,625 | 863,167 / 101,819 / 53,947 | 2,280,660 / 113,020 / 57,330 | 0 | 0 | 0 |
| k4 2 lots | 231,241 / 82,567 / 41,092 | 838,949 / 82,567 / 58,780 | 943,959 / 97,885 / 58,780 | 2,472,535 / 171,203 / 58,780 | 58,183 | 3,811 | 16,155 |
| k4 3 lots | 239,277 / 83,414 / 42,665 | 878,201 / 83,414 / 56,677 | 1,030,143 / 107,472 / 58,673 | 2,652,725 / 178,906 / 58,673 | 65,886 | 4,658 | 14,052 |
| k4 4 lots | 236,653 / 81,892 / 41,879 | 900,184 / 81,892 / 59,396 | 1,095,334 / 117,104 / 65,607 | 2,817,815 / 186,680 / 65,607 | 73,660 | 3,136 | 16,771 |
| k4 6 lots | 251,823 / 81,146 / 42,573 | 922,450 / 100,780 / 57,667 | 1,156,750 / 136,428 / 78,619 | 3,109,868 / 204,335 / 78,619 | 91,315 | 22,024 | 15,042 |
| k6 2 lots | 225,503 / 81,047 / 39,572 | 832,841 / 81,047 / 60,664 | 926,814 / 97,955 / 60,664 | 2,431,052 / 167,940 / 60,664 | 54,920 | 2,291 | 18,039 |
| k6 3 lots | 233,044 / 80,404 / 39,655 | 871,394 / 80,404 / 59,512 | 1,007,515 / 107,587 / 59,512 | 2,583,284 / 173,183 / 59,512 | 60,163 | 1,648 | 16,887 |
| k6 4 lots | 229,141 / 78,847 / 38,834 | 891,894 / 78,847 / 63,180 | 1,069,828 / 117,288 / 63,180 | 2,738,023 / 180,423 / 63,180 | 67,403 | 91 | 20,555 |
| k6 6 lots | 240,502 / 76,576 / 38,003 | 909,962 / 93,784 / 63,356 | 1,116,885 / 136,737 / 70,924 | 2,943,920 / 195,239 / 70,924 | 82,219 | 15,028 | 20,731 |

**Add as a fifth NY AM book** (live row first)

| set | L3M | L6M | 2026 | 42m | 42m dDD vs live | L6M dDD | L6M d worst week |
|---|---|---|---|---|---|---|---|
| live | 209,442 / 78,756 / 42,577 | 865,164 / 78,756 / 42,625 | 863,167 / 101,819 / 53,947 | 2,280,660 / 113,020 / 57,330 | 0 | 0 | 0 |
| k4 2 lots | 249,622 / 77,977 / 43,259 | 964,906 / 77,977 / 43,259 | 1,051,161 / 85,712 / 61,287 | 2,691,393 / 119,704 / 61,287 | 6,684 | -779 | 634 |
| k4 3 lots | 257,659 / 78,825 / 44,832 | 1,004,158 / 78,825 / 44,832 | 1,137,345 / 89,891 / 63,406 | 2,871,582 / 127,368 / 63,406 | 14,348 | 69 | 2,207 |
| k4 4 lots | 255,034 / 77,303 / 44,045 | 1,026,141 / 77,302 / 44,045 | 1,202,536 / 98,904 / 70,340 | 3,036,673 / 136,050 / 70,340 | 23,030 | -1,454 | 1,420 |
| k4 6 lots | 270,204 / 76,556 / 44,740 | 1,048,407 / 99,461 / 65,060 | 1,263,952 / 123,660 / 83,352 | 3,328,726 / 154,850 / 83,352 | 41,830 | 20,705 | 22,435 |
| k6 2 lots | 243,884 / 76,457 / 41,739 | 958,798 / 76,457 / 41,739 | 1,034,016 / 85,662 / 61,237 | 2,649,910 / 118,043 / 61,237 | 5,023 | -2,299 | -886 |
| k6 3 lots | 251,425 / 75,815 / 41,822 | 997,351 / 75,815 / 41,822 | 1,114,717 / 89,815 / 63,331 | 2,802,142 / 124,150 / 63,331 | 11,130 | -2,941 | -803 |
| k6 4 lots | 247,522 / 74,258 / 41,000 | 1,017,850 / 74,257 / 41,000 | 1,177,029 / 93,774 / 65,210 | 2,956,880 / 133,022 / 65,210 | 20,002 | -4,499 | -1,625 |
| k6 6 lots | 258,883 / 71,986 / 40,170 | 1,035,919 / 92,465 / 58,064 | 1,224,087 / 123,644 / 78,681 | 3,162,776 / 153,724 / 78,681 | 40,704 | 13,709 | 15,439 |

**Add to the v47 all-day joint** (live row first)

| set | L3M | L6M | 2026 | 42m | 42m dDD vs live | L6M dDD | L6M d worst week |
|---|---|---|---|---|---|---|---|
| live | 565,387 / 53,509 / 31,517 | 1,731,194 / 53,509 / 31,517 | 1,978,700 / 98,342 / 56,445 | 4,578,874 / 98,342 / 56,445 | 0 | 0 | 0 |
| k4 2 lots | 605,568 / 57,053 / 33,870 | 1,830,936 / 57,053 / 33,870 | 2,166,694 / 100,486 / 48,773 | 4,989,608 / 100,486 / 54,302 | 2,144 | 3,544 | 2,353 |
| k4 3 lots | 613,604 / 58,832 / 35,064 | 1,870,188 / 58,832 / 35,064 | 2,252,878 / 103,450 / 48,933 | 5,169,797 / 103,450 / 63,650 | 5,108 | 5,323 | 3,547 |
| k4 4 lots | 610,980 / 60,617 / 36,248 | 1,892,171 / 60,617 / 36,248 | 2,318,069 / 111,239 / 49,107 | 5,334,888 / 111,239 / 70,188 | 12,897 | 7,108 | 4,731 |
| k4 6 lots | 626,150 / 64,210 / 38,682 | 1,914,438 / 64,211 / 38,682 | 2,379,484 / 126,597 / 66,601 | 5,626,940 / 126,596 / 89,726 | 28,254 | 10,702 | 7,165 |
| k6 2 lots | 599,829 / 56,853 / 33,670 | 1,824,828 / 56,853 / 33,670 | 2,149,548 / 100,436 / 48,468 | 4,948,124 / 100,436 / 52,152 | 2,094 | 3,344 | 2,153 |
| k6 3 lots | 607,371 / 58,537 / 34,769 | 1,863,381 / 58,537 / 34,769 | 2,230,250 / 103,375 / 48,478 | 5,100,356 / 103,374 / 56,574 | 5,032 | 5,028 | 3,252 |
| k6 4 lots | 603,467 / 60,222 / 35,854 | 1,883,880 / 60,222 / 35,854 | 2,292,562 / 106,109 / 48,497 | 5,255,096 / 106,109 / 60,777 | 7,767 | 6,713 | 4,337 |
| k6 6 lots | 614,828 / 63,616 / 38,087 | 1,901,949 / 63,616 / 38,087 | 2,339,620 / 126,272 / 66,601 | 5,460,991 / 126,272 / 90,390 | 27,930 | 10,107 | 6,570 |

**Replace MF5 in the all-day joint** (live row first)

| set | L3M | L6M | 2026 | 42m | 42m dDD vs live | L6M dDD | L6M d worst week |
|---|---|---|---|---|---|---|---|
| live | 565,387 / 53,509 / 31,517 | 1,731,194 / 53,509 / 31,517 | 1,978,700 / 98,342 / 56,445 | 4,578,874 / 98,342 / 56,445 | 0 | 0 | 0 |
| k4 2 lots | 586,600 / 57,962 / 32,265 | 1,765,636 / 57,962 / 32,265 | 2,143,129 / 109,141 / 54,229 | 4,617,971 / 109,141 / 62,562 | 10,799 | 4,453 | 748 |
| k4 3 lots | 594,637 / 59,741 / 33,459 | 1,804,888 / 59,741 / 33,459 | 2,229,313 / 111,488 / 47,792 | 4,798,160 / 111,488 / 71,910 | 13,146 | 6,232 | 1,942 |
| k4 4 lots | 592,013 / 61,526 / 34,643 | 1,826,872 / 61,526 / 34,643 | 2,294,504 / 119,276 / 47,452 | 4,963,251 / 119,276 / 78,448 | 20,934 | 8,017 | 3,126 |
| k4 6 lots | 607,183 / 65,119 / 37,076 | 1,849,138 / 65,119 / 37,076 | 2,355,920 / 134,029 / 67,405 | 5,255,304 / 134,029 / 97,986 | 35,687 | 11,610 | 5,559 |
| k6 2 lots | 580,862 / 57,762 / 32,065 | 1,759,528 / 57,762 / 32,065 | 2,125,984 / 110,870 / 55,284 | 4,576,488 / 110,870 / 60,384 | 12,528 | 4,253 | 548 |
| k6 3 lots | 588,404 / 59,446 / 33,164 | 1,798,081 / 59,446 / 33,164 | 2,206,685 / 112,129 / 49,377 | 4,728,720 / 112,128 / 64,834 | 13,786 | 5,937 | 1,647 |
| k6 4 lots | 584,500 / 61,131 / 34,248 | 1,818,581 / 61,131 / 34,248 | 2,268,998 / 114,146 / 46,842 | 4,883,459 / 114,146 / 69,037 | 15,804 | 7,622 | 2,731 |
| k6 6 lots | 595,861 / 64,524 / 36,481 | 1,836,649 / 64,524 / 36,481 | 2,316,056 / 126,334 / 67,405 | 5,089,355 / 126,334 / 98,650 | 27,992 | 11,015 | 4,964 |

**Replace MF2 in the all-day joint** (live row first)

| set | L3M | L6M | 2026 | 42m | 42m dDD vs live | L6M dDD | L6M d worst week |
|---|---|---|---|---|---|---|---|
| live | 565,387 / 53,509 / 31,517 | 1,731,194 / 53,509 / 31,517 | 1,978,700 / 98,342 / 56,445 | 4,578,874 / 98,342 / 56,445 | 0 | 0 | 0 |
| k4 2 lots | 587,186 / 62,934 / 19,698 | 1,704,979 / 62,934 / 48,967 | 2,059,492 / 91,616 / 51,627 | 4,770,750 / 102,316 / 58,250 | 3,974 | 9,425 | 17,450 |
| k4 3 lots | 595,223 / 66,093 / 20,892 | 1,744,230 / 66,093 / 46,865 | 2,145,676 / 92,644 / 51,330 | 4,950,940 / 108,340 / 67,598 | 9,998 | 12,584 | 15,348 |
| k4 4 lots | 592,599 / 66,881 / 22,076 | 1,766,214 / 66,881 / 49,583 | 2,210,867 / 101,657 / 51,505 | 5,116,030 / 114,429 / 74,136 | 16,087 | 13,372 | 18,066 |
| k4 6 lots | 607,769 / 70,826 / 24,509 | 1,788,480 / 70,856 / 47,854 | 2,272,283 / 118,834 / 51,854 | 5,408,084 / 126,777 / 93,674 | 28,435 | 17,347 | 16,337 |
| k6 2 lots | 581,448 / 61,414 / 19,498 | 1,698,871 / 61,414 / 50,852 | 2,042,347 / 91,935 / 52,682 | 4,729,267 / 94,403 / 55,307 | -3,939 | 7,905 | 19,335 |
| k6 3 lots | 588,990 / 63,083 / 20,597 | 1,737,424 / 63,083 / 49,700 | 2,123,048 / 94,024 / 50,875 | 4,881,499 / 95,046 / 61,772 | -3,296 | 9,574 | 18,183 |
| k6 4 lots | 585,086 / 63,836 / 21,681 | 1,757,923 / 66,144 / 53,368 | 2,185,360 / 96,527 / 53,368 | 5,036,238 / 98,663 / 70,419 | 321 | 12,635 | 21,851 |
| k6 6 lots | 596,447 / 66,256 / 23,914 | 1,775,992 / 70,856 / 53,543 | 2,232,418 / 111,139 / 53,543 | 5,242,134 / 124,847 / 94,338 | 26,505 | 17,347 | 22,026 |


### 1.3 OLD vs NEW (scale fix), k4 and k6, P0..P4

| cell | basis | P0 net / DD | P1 net / DD | P2 net | P3 net | P4 net | Q 2023 | Q 2025 | 42m net / DD |
|---|---|---|---|---|---|---|---|---|---|
| k4 | tape old (stored rows) | 60,777 / 7,237 | 47,154 / 28,350 | 44,029 | 9,598 | 37,185 | | | |
| k4 | tape corrected | 54,419 / 13,082 | 69,541 / 19,898 | 40,173 | 9,598 | 37,185 | | | |
| k6 | tape old (stored rows) | 58,982 / 7,886 | 35,617 / 27,538 | 43,483 | 9,128 | 29,190 | | | |
| k6 | tape corrected | 50,803 / 11,761 | 53,882 / 21,072 | 40,312 | 9,128 | 29,190 | | | |
| k4 | k4 exact old (NYB4, 1 lot) | 47,526 / 6,009 | 37,377 / 16,486 | 42,920 | 13,537 | 37,840 | 3,468 | 5,444 | 176,786 / 28,817 |
| k4 | k4 exact corrected (NYS4, 1 lot) | 43,936 / 7,583 | 62,655 / 16,297 | 42,920 | 13,537 | 37,840 | 3,468 | 5,444 | 198,474 / 28,817 |
| k6 | k6 exact old (NYB6, 1 lot) | 46,847 / 5,994 | 28,968 / 14,986 | 41,931 | 14,270 | 31,758 | -906 | 4,655 | 167,523 / 24,420 |
| k6 | k6 exact corrected (NYS6, 1 lot) | 41,477 / 6,823 | 49,652 / 16,770 | 41,931 | 14,270 | 31,758 | -906 | 4,655 | 182,837 / 24,420 |

The exact 1-lot sets above use the NYB cap [12000, 4800]; the lots table uses the live cap [72000, 21600] (1 lot with live cap: 42m +$198.2k vs +$198.5k, P0 +43.0k vs +43.9k). Exact P2 / P3 / P4 are identical old vs corrected because those dates are unchanged (the tape P2 differs only on 2025-11-07..12, a month outside the exact sets).

### 1.4 MF5 / MF2 true lots
Live row TL3_DX_NY_SBK4_K1T30: MF1 NY-FIB, MF2 NY-VA, MF4 NY-NODE (events 6 lots each), MF5 NY-OFI (events 3 lots); mean lots after the live sizer in 2026: MF1 3.98, MF2 3.78, MF4 3.91, MF5 2.33 (AUD_NYAM_BOOKS.md, EX_OOS3.md 2.3). Matched runs: MF5 = 2 and 3 lots, MF2 = 3, 4 and 6 lots (the 6-lot rows are the nominal event size without the sizer halving).

## 2. NON-FIXED EXITS (k4, exact 1 lot, corrected events, bare = TL3_HF_NYS4)

| exit | P0 net / DD | P1 net | P2 net | P3 net | P4 net | Q 2023 | Q 2025 | 42m net / DD | P0+P1+P2 vs bare | strict improver |
|---|---|---|---|---|---|---|---|---|---|---|
| bare | 43,936 / 7,583 | 62,655 | 42,920 | 13,537 | 37,840 | 3,468 | 5,444 | 198,474 / 28,817 | 100% | no |
| T60 | 41,646 / 7,333 | 48,335 | 35,020 | 22,427 | 40,950 | 1,598 | 10,314 | 190,269 / 22,910 | 84% | no |
| T180 | 43,936 / 7,583 | 62,655 | 42,920 | 13,537 | 37,840 | 3,468 | 5,444 | 198,474 / 28,817 | 100% | inert (= bare) |
| CH2 | -10,229 / 17,475 | -1,259 | 8,705 | -8,998 | 10,361 | 549 | -3,736 | -4,107 / 17,475 | -2% | no |
| CH4 | 7,437 / 11,375 | -8,124 | -1,030 | -6,143 | 17,591 | -3,236 | -4,186 | 6,569 / 26,623 | -1% | no |
| LT50 | 47,561 / 7,078 | 28,155 | 7,570 | 5,749 | 29,900 | -5,541 | 2,729 | 123,018 / 20,216 | 56% | no |
| LT30 | 30,617 / 6,081 | 21,230 | 10,545 | -11,406 | 15,046 | -13,196 | -4,111 | 62,410 / 25,408 | 42% | no |
| BR3 | -2,528 / 12,558 | -5,119 | -3,535 | -13,888 | 16,201 | -1,691 | -6,426 | -15,351 / 34,535 | -7% | no |
| CH3T180 | -1,004 / 10,870 | 946 | 1,765 | -818 | 16,361 | -2,586 | 874 | 8,789 / 13,092 | 1% | no |

Exits: T60 / T180 = time stop 60 / 180 min (T180 is inert: session end comes first); CH2 / CH4 chandelier 2 / 4 ATR14 of the renko_14 row; LT50 / LT30 give-back lock after 50% / 30% of the 60-pt target; BR3 market exit after 3 adverse bricks; CH3T180 chandelier 3 + T180. Chandelier / brick exits read the STORED renko_14 bars (frozen bricks in P1): they are not scale-corrected, a caveat that cannot help them (they already lose).

### 2.2 Walk-forward pick (exact trades; 6-month lookback; refit 2 weeks or monthly; evaluation 2023-10-02..2026-10-30; gate 58% of periods better than bare)

| rule | periods | better / worse / tie | share better (corrected) | share better (stored) | share L6M | WF net / bare net | WF max DD / bare | shifted-null share median / max | switches | gate |
|---|---|---|---|---|---|---|---|---|---|---|
| R/DD pick 2-wk | 78 | 14 / 27 / 37 | 18% | 23% | 0% | 140,858 / 200,423 | 30,028 / 28,817 | 26% / 29% | 21 | NO |
| net pick 2-wk | 78 | 19 / 21 / 38 | 24% | 26% | 0% | 158,353 / 200,423 | 21,584 / 28,817 | 26% / 32% | 11 | NO |
| min-DD pick 2-wk | 78 | 32 / 46 / 0 | 41% | 38% | 30% | -1,018 / 200,423 | 19,981 / 28,817 | 40% / 44% | 7 | NO |
| R/DD pick monthly | 37 | 6 / 15 / 16 | 16% | 24% | 0% | 132,328 / 200,423 | 26,289 / 28,817 | 22% / 32% | 16 | NO |
| net pick monthly | 37 | 8 / 10 / 19 | 22% | 22% | 0% | 153,733 / 200,423 | 26,316 / 28,817 | 22% / 35% | 10 | NO |
| always LT30 2-wk | 78 | 30 / 48 / 0 | 38% | 36% | 40% | 58,774 / 200,423 | 24,143 / 28,817 | n/a | 0 | NO |
| always LT50 2-wk | 78 | 31 / 47 / 0 | 40% | 35% | 30% | 114,917 / 200,423 | 20,216 / 28,817 | n/a | 0 | NO |
| always CH4 2-wk | 78 | 27 / 51 / 0 | 35% | 31% | 20% | 3,358 / 200,423 | 26,623 / 28,817 | n/a | 0 | NO |

No rule reaches 58% on the strict share (best 41%, min-DD pick, whose net is about zero); on the share among periods that differ the best is 48% (net pick). The exits do not help k4; the bare fixed bracket stays.

## 3. PLATEAU RE-RUN ON CORRECTED BARS (tape; k4 trigger and filter set; old = stored rows)

| bracket | basis | P0 net / DD | P1 net | P2 net | P3 net | P4 net | all5 |
|---|---|---|---|---|---|---|---|
| e_t60_s120_T0 | old | 60,777 / 7,237 | 47,154 | 44,029 | 9,598 | 37,185 | yes |
| e_t60_s120_T0 | new | 54,419 / 13,082 | 69,541 | 40,173 | 9,598 | 37,185 | yes |
| e_t60_s120_T60 | old | 58,982 / 7,886 | 35,617 | 43,483 | 9,128 | 28,955 | yes |
| e_t60_s120_T60 | new | 50,803 / 11,761 | 53,882 | 40,312 | 9,128 | 28,955 | yes |
| e_t40_s120_T0 | old | 37,337 / 13,502 | 50,274 | 40,890 | -1,280 | 20,294 | no |
| e_t40_s120_T0 | new | 29,494 / 13,502 | 59,831 | 37,915 | -1,280 | 20,294 | no |
| e_t40_s120_T60 | old | 30,460 / 16,948 | 48,133 | 41,154 | 4,448 | 25,794 | yes |
| e_t40_s120_T60 | new | 22,763 / 16,948 | 59,776 | 38,434 | 4,448 | 25,794 | yes |
| e_t120_s120_T0 | old | 874 / 38,135 | 77,896 | 55,508 | 26,127 | 34,521 | yes |
| e_t120_s120_T0 | new | -5,634 / 38,135 | 45,674 | 54,813 | 26,127 | 34,521 | no |
| e_t120_s120_T60 | old | 612 / 32,933 | 70,387 | 49,776 | 27,160 | 24,560 | yes |
| e_t120_s120_T60 | new | -4,407 / 32,933 | 33,464 | 47,897 | 27,160 | 24,560 | no |
| e_t60_s60_T0 | old | 4,906 / 28,071 | 1,515 | 28,707 | 7,879 | 39,632 | yes |
| e_t60_s60_T0 | new | 2,302 / 28,071 | 29,536 | 26,061 | 7,879 | 39,632 | yes |
| e_t60_s60_T60 | old | 6,515 / 27,941 | 1,448 | 26,535 | 10,040 | 35,813 | yes |
| e_t60_s60_T60 | new | 3,911 / 27,941 | 21,145 | 22,969 | 10,040 | 35,813 | yes |
| e_t40_s60_T0 | old | -24,818 / 45,403 | 4,275 | 29,525 | -5,368 | 7,639 | no |
| e_t40_s60_T0 | new | -23,276 / 45,399 | 18,401 | 29,610 | -5,368 | 7,639 | no |
| e_t120_s60_T0 | old | -20,538 / 42,876 | 35,123 | 37,745 | 6,538 | 33,393 | no |
| e_t120_s60_T0 | new | -22,807 / 49,370 | 37,500 | 37,951 | 6,538 | 33,393 | no |
| e_t60_s30_T0 | old | 2,985 / 25,015 | -20,615 | 19,770 | -13,175 | 43,200 | no |
| e_t60_s30_T0 | new | -3,903 / 25,015 | -15,853 | 18,244 | -13,175 | 43,200 | no |
| e_t60_s15_T0 | old | -10,829 / 25,156 | -38,819 | -13,146 | -3,153 | 8,350 | no |
| e_t60_s15_T0 | new | -14,091 / 25,156 | -8,248 | -11,648 | -3,153 | 8,350 | no |

Positive in all five periods among the 32 e cells: 7 (stored) -> 5 (corrected); c cells 0 of 16 and d cells 0 of 24 in both. Filter-set neighbours at e_t60_s120_T0 (corrected): drop L2_ofi5 P0 51.0k / P1 80.1k / P2 33.9k / P3 21.2k / P4 40.3k, DD 17.1k; drop vwap 55.0k / 73.4k / 32.6k / 59.7k / 22.9k, DD 20.5k; the full set has P0 DD 13.1k (stored 7.2k). The two filter sets with the L2 and vwap bits are the lowest-DD points, the drop-one sets are not better.

## 4. TESTS RUN BY THE SIBLING FORK ON THE STORED-SCALE ROWS (pre-fix numbers; read the banner)
**Banner: every tape number in this section 4 (B1..B6) is on the STORED scale (P0 60,777, P1 47,154). The corrected values for k4 are in sections 0, 1.3 and 3. Prefix test, P3 / P4 months, P3 / P4 concentration and the counts of the 30 cells are not affected (P3 / P4 dates unchanged; the prefix test does not exercise the bricks). The cell and population shift nulls and the long / short split of P0..P2 would change in level and were not redone.** Corrected long / short (tape): P0 L +18,951 / S +35,468; P1 L +47,214 / S +22,326; P2 L +8,787 / S +31,386 (old P0 +23,333 / +37,444, P1 +29,239 / +17,915, P2 +11,198 / +32,831): both sides positive in every period on corrected bars as well.

### PART B (EX-NYK4 item 2, tape level): k4 plateau, shifted nulls, prefix, long/short, P3/P4
Cell k4 = renko_14, structure_fvg_retest {look 10, w 0.25} (tag crc 61905), WITH, filter set B_ma_ema & B_heikin + vwap + L2_ofi5, bracket e_t60_s120_T0_cd5, NY AM (HF_SESSION=3). Twin k6 = same row, {look 40, w 0.5} (crc 91582), + vr800_1.3, e_t60_s120_T60_cd5. Tape = hf_bulk2 estimator, 1 lot, fee 4.84, td = sess_id // 10. P0 2026-05-13..11-13, P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12. The tape P0 reproduces the knock-out table to the dollar (60,776.67). Exact-engine numbers are labelled "exact" (1 lot, NYB4 / NYB6 sets, 42 months, entry-based windows). Code and data: code/ex_nyk4/ (nullcell.py, popsummary.py, pop_pass.py, nyk4_bulk.py, plateau_read.py, prefix_k4.py, l2_front_check.py, sigcount.py, exact_ls.py; CSVs null_cell_k4.csv, null_cell_k6.csv, popsummary.csv, plateau_all.csv, longshort_tape.csv, longshort_exact.csv; logs nullcell.log, plateau_read.log).

#### B1. VERDICT TABLE (k4)
| test | result | verdict |
|---|---|---|
| Prefix (no look-ahead), signals + all 26 filter bits + PASS list, cuts at 10 / 30 / 50 / 70 / 90 / 91.4% of the 810,026 bars | identical in all 6 cuts (signals 5,989 .. 54,128 prefix = full; PASS 766 .. 6,509 prefix = full; 0 filter-word mismatches) | PASS |
| L2 front-instrument rule (uses the whole-day trade count) | on the 891 k4 trade days a causal cumulative-count rule picks the same instrument at the first and last signal of every day (0 differing days) | PASS |
| Cell-specific day-shift null (same cell, signal bars moved +1..+21 days) | P0 real +60,777 vs null median -10,858 (max +16,918), P(null >= real) 0/21 in P0, P1, P2 and in P4; P3 8/21 (38%); all of P0, P1, P2 positive in 3 of 21 null shifts; real P0 R/DD 8.4 vs null median -0.36, max 1.14 | PASS (P3 is not distinguished from null) |
| Population null (the cells k4 was chosen from: renko_14 NY AM both-mode population, 21,504 cells, same selection, ranked on P0 R/DD), 21 day shifts | best R/DD among balanced >= 1/session streams: real 8.40 (k4), null median 2.6, max 6.9, 0/21 reach 8.4; best P0 net real 66.2k vs null max 57.0k; best P0+P1+P2 real 186.4k vs null max 186.5k (1 of 21 shifts equals it, different cell); count of cells that pass: real 666 vs null median 285 (max 909, 4 of 21 shifts above 666 at >= 1/session; 1 of 21 at >= 2/session: real 276 vs median 59, max 308) | PASS on R/DD, NOT distinguished on the number of passers at >= 1/session (see caveats) |
| Plateau, bracket neighbours | thin: only the t60 target gives a strong P0; see B2 | PARTIAL FAIL |
| Plateau, trigger parameters | look inert, w 0.25 = w 0.5 stream, w 1.0 switches the trigger off (1 trade) | flat inside w <= 0.5, cliff at 1.0 |
| Plateau, filter set neighbours | all drop-one and add-vr800 sets positive in all five periods; but P0 DD 7.2k -> 10.8k..36k | PASS (return), the low P0 DD is the best point of the set |
| P3 / P4 | positive in both (P3 +9.6k, P4 +37.2k tape), but P3 is weak and concentrated: net without the best 5 days -15.9k, P3 DD 19.9k | PASS the sign test, FAIL the robustness read for P3 |
| Long / short | both sides positive in P0, P1, P2, P4; longs negative in P3 (tape -3.1k, exact +0.5k) and in Q 2025-01..03 (tape -8.3k, exact -7.7k); shorts negative in Q 2023-08..10 (exact -0.5k) | mixed |

#### B2. PLATEAU
**B2a. Bracket neighbours** (k4 trigger and filter set; tape net $ per period, max period DD $; "all5" = P0..P4 all positive). The e family is the stock grid (target 20/40/60/120 x stop 15/30/60/120 x time exit 0/60, cooldown 5); stop 120 is the EDGE of the grid, the target axis has points on both sides.
| cell | P0 n | P0 net | P0 DD | P1 net | P2 net | P3 net | P4 net | max DD over P0..P4 | all5 |
|---|---|---|---|---|---|---|---|---|---|
| **e_t60_s120_T0 (k4)** | 357 | 60,777 | 7,237 | 47,154 | 44,029 | 9,598 | 37,185 | 28,350 | yes |
| e_t60_s120_T60 (k6 bracket) | 364 | 58,982 | 7,886 | 35,617 | 43,483 | 9,128 | 28,955 | 27,538 | yes |
| e_t40_s120_T0 | 406 | 37,337 | 13,502 | 50,274 | 40,890 | -1,280 | 20,294 | 25,809 | no (P3) |
| e_t40_s120_T60 | 412 | 30,460 | 16,948 | 48,133 | 41,154 | 4,448 | 25,794 | 23,947 | yes |
| e_t120_s120_T0 | 259 | 874 | 38,135 | 77,896 | 55,508 | 26,127 | 34,521 | 38,135 | yes (P0 about zero) |
| e_t120_s120_T60 | 280 | 612 | 32,933 | 70,387 | 49,776 | 27,160 | 24,560 | 32,933 | yes (P0 about zero) |
| e_t60_s60_T0 | 448 | 4,906 | 28,071 | 1,515 | 28,707 | 7,879 | 39,632 | 31,963 | yes (P0, P1 small) |
| e_t60_s60_T60 | 449 | 6,515 | 27,941 | 1,448 | 26,535 | 10,040 | 35,813 | 28,498 | yes (P0, P1 small) |
| e_t40_s60_T0 | 486 | -24,818 | 45,403 | 4,275 | 29,525 | -5,368 | 7,639 | 45,403 | no |
| e_t120_s60_T0 | 356 | -20,538 | 42,876 | 35,123 | 37,745 | 6,538 | 33,393 | 42,876 | no |
| e_t60_s30_T0 | 534 | 2,985 | 25,015 | -20,615 | 19,770 | -13,175 | 43,200 | 34,656 | no |
| e_t60_s15_T0 | 582 | -10,829 | 25,156 | -38,819 | -13,146 | -3,153 | 8,350 | 46,195 | no |
Counts at this trigger and filter set: 7 of 32 e cells positive in all five periods (t60_s120 x2, t40_s120_T60, t120_s120 x2, t60_s60 x2), 0 of 16 c cells, 0 of 24 d cells (every c / d cell loses P3 or P1). Over the 9 trigger-parameter grid points x 32 e cells (288 cells, k4 filter set): 15% positive in all five periods; with the other 6 filter sets 3-17%; bare trigger 3%.
Reading: the target axis is a sharp peak in P0 (t40 +37k, t60 +61k, t120 +0.9k), while P1..P4 are much better at t120 (P1 +78k). The stop axis is one-sided: stop 60 gives P0 +4.9k, stop 120 +60.8k, and there is no stop above 120 in the e family to test the other side (c cells with stop 150 have targets <= 12 and lose P3). So k4 sits on the edge of its grid and on the best P0 point of the target axis; the neighbour that keeps the sign in all five periods and the P0 level is the T60 version (k6's bracket), not a different target or stop. This is a thin plateau, not a broad one.

**B2b. Trigger parameter neighbours** (look x w, k4 filter set, bracket e_t60_s120_T0 / T60). Identical-stream groups: look 10 / 20 / 40 at w 0.25 give the SAME 59,271 raw signals (look is inert on this row: the 3-bar gap on renko bricks is retested at once), w 0.5 gives 59,231-59,235 signals (40 fewer) and the identical trade list after the filters; w 1.0 gives only 242 / 277 / 298 signals and 1 trade in the NY AM PASS set.
| look | w | raw signals | P0 n | P0 net | P0 DD | P1 net | P2 net | P3 net | P4 net |
|---|---|---|---|---|---|---|---|---|---|
| 10 / 20 / 40 | 0.25 | 59,271 | 357 | 60,777 | 7,237 | 47,154 | 44,029 | 9,598 | 37,185 |
| 10 / 20 / 40 | 0.5 | 59,231 / 59,235 / 59,235 | 357 | 60,777 | 7,237 | 47,154 | 44,029 | 9,598 | 37,241 |
| 10 / 20 / 40 | 1.0 | 242 / 277 / 298 | 1 | 1,195 | 0 | 0 | 0 | 0 | 59 |
So the trigger parameters give no information (flat at the tested values, off at 1.0): the cell is a pattern-shaped filter on the renko-gap retest, not a tuned parameter set. k4 and k6 differ only through the 5th filter and the time exit.

**B2c. Filter set neighbours** (trigger crc 61905, bracket e_t60_s120_T0 / T60; tape net $).
| filter set | bracket | P0 n | P0 net | P0 DD | P1 | P2 | P3 | P4 | max DD P0..P4 | all5 |
|---|---|---|---|---|---|---|---|---|---|---|
| **k4: ma_ema & heikin + vwap + L2_ofi5** | T0 | 357 | 60,777 | 7,237 | 47,154 | 44,029 | 9,598 | 37,185 | 28,350 | yes |
| + vr800_1.3 (k6 set) | T0 | 357 | 60,777 | 7,237 | 47,154 | 44,029 | 9,598 | 37,241 | 28,350 | yes |
| drop L2_ofi5 | T0 | 520 | 43,517 | 20,216 | 38,154 | 41,869 | 21,238 | 40,330 | 20,785 | yes |
| drop vwap | T0 | 470 | 58,018 | 23,640 | 40,456 | 38,531 | 59,651 | 22,866 | 25,473 | yes |
| drop B_ma_ema | T0 | 360 | 58,115 | 10,777 | 52,199 | 39,067 | 9,497 | 36,174 | 29,090 | yes |
| drop B_heikin | T0 | 384 | 49,963 | 16,363 | 40,188 | 36,126 | 9,376 | 45,276 | 23,143 | yes |
| ma_ema & heikin only | T0 | 654 | 8,587 | 36,245 | 56,140 | 38,414 | 40,414 | 39,905 | 36,245 | yes |
| bare trigger | T0 | 726 | 41,778 | 26,598 | 23,487 | 22,748 | -18,975 | 59,323 | 42,288 | no (P3) |
Reading: all 6 neighbours that keep the pair and one of the others are positive in all five periods; so the return edge does not hinge on one filter. The drawdown does: P0 max DD is 7.2k for the full set against 10.8k-36k for every neighbour, and vwap + L2_ofi5 are the two filters that cut it (P0 R/DD 8.4 vs 2.1-5.4). The bare trigger already earns in P0..P2 and P4 but loses P3 (-19.0k).

#### B3. SHIFTED-SIGNAL NULLS
**B3a. Cell-specific day-shift null for k4** (same cell, signal bars moved by +1..+21 calendar days, filters and bracket re-evaluated at the shifted bars; files from EX-HF null_day_ny30; k6 in code/ex_nyk4/null_cell_k6.csv).
| period | real net / DD | null median net | null max net | null shifts >= real |
|---|---|---|---|---|
| P0 | 60,777 / 7,237 | -10,858 | +16,918 | 0 of 21 |
| P1 | 47,154 / 28,350 | +16,340 | +33,986 | 0 of 21 |
| P2 | 44,029 / 12,458 | +9,144 | +26,462 | 0 of 21 |
| P3 | 9,598 / 19,854 | +3,717 | +37,806 | 8 of 21 (38%) |
| P4 | 37,185 / 15,686 | +753 | +20,834 | 0 of 21 |
| P0+P1+P2 | 151,959 | +18,151 | +54,394 | 0 of 21 |
Shifts with P0, P1, P2 all positive: 3 of 21 (+4, +6, +8). k6: the same, P0+P1+P2 138,081 vs null median 11,649, max 54,111, 0 of 21; P3 7 of 21 at or above.

**B3b. Population null** (the population k4 was picked from, renko_14 NY AM both-mode cells that EX-HF's pick kept: 21,504 cells = 32 trigger bases x 2,085 variants x brackets; real stats from reg_stats5_nyam, shifted stats regenerated with hf_bulk2 HF_SESSION=3 HF_DAYSHIFT=+1..+21; selection as KNOCKOUT_BOTH_SIDED_SESSIONS: P0, P1, P2 > 0, P1 and P2 >= 60% of P0, long share 35-65% in P0, P1, P2, trades per session >= 1 (or >= 2), ranked on P0 net / max DD; streams deduplicated on P0 n, P0 net, P1 net, P2 net).
| | real | null median (21 shifts) | null min .. max | shifts >= real |
|---|---|---|---|---|
| passers at >= 1/session (cells) | 666 | 285 | 66 .. 909 | 4 of 21 (19%) |
| distinct streams | 220 | 155 | 36 .. 341 | 6 of 21 |
| best P0 R/DD | 8.40 (k4) | 2.6 | 1.1 .. 6.9 | 0 of 21 |
| best P0 net | 66,247 | 31,988 | 17,553 .. 57,047 | 0 of 21 |
| best P0+P1+P2 net | 186,383 | 101,371 | 64,462 .. 186,524 | 1 of 21 (shift +21) |
| streams positive in P3 and P4 | 94 | 37 | 6 .. 154 | 2 of 21 |
| passers at >= 2/session (cells) | 276 | 59 | 9 .. 308 | 1 of 21 |
| best P0 R/DD at >= 2/session | 8.40 | 2.0 | 0.3 .. 6.9 | 0 of 21 |
| streams positive in P3 and P4 at >= 2/session | 46 | 3 | 0 .. 15 | 0 of 21 |
Per-shift table: code/ex_nyk4/popsummary.csv (null k4 own cell P0 max +16.9k, R/DD max 1.14). k4 is rank 1 of the real population by R/DD (666 passers, 220 distinct streams) and its R/DD is 1.2x the best null cell (6.9, shift +8) and 3.2x the null median best.

#### B4. PREFIX TEST DETAIL (row renko_14, 810,026 bars, 6,878 NY AM PASS signals in the full row)
| cut (bars) | raw signals prefix / full below the cut | identical | filter-word mismatches (26 bits, both sides) | NY AM PASS prefix / full | identical |
|---|---|---|---|---|---|
| 10% (81,002) | 5,989 / 5,989 | yes | 0 | 766 / 766 | yes |
| 30% (243,007) | 17,926 / 17,926 | yes | 0 | 2,288 / 2,288 | yes |
| 50% (405,013) | 29,794 / 29,794 | yes | 0 | 3,804 / 3,804 | yes |
| 70% (567,018) | 41,623 / 41,623 | yes | 0 | 5,080 / 5,080 | yes |
| 90% (729,023) | 53,323 / 53,323 | yes | 0 | 6,416 / 6,416 | yes |
| 91.4% (740,120) | 54,128 / 54,128 | yes | 0 | 6,509 / 6,509 | yes |
The prefix run recomputes the full build_words (vwap, EMA 100/200/500, lookbacks, vr, delta, the eight B states, the five L2 bits) and the FVG-retest signal on the cut frame. Scale causality by code reading: the renko brick B = round(14 x s_rng) uses s_rng = trailing median of the PRIOR 20 stats_day rows (w = x[max(0, i-20):i], strictly before day i); EMA continuous from bar 0; vwap resets per trading day; the one non-causal constant is R0 = median of the first 60 trading days of stats_day (a fixed divisor for s_rng, set from April-June 2023 data; it rescales all bricks by one constant and is not a per-date look-ahead).

#### B5. LONG / SHORT SPLIT (net $, k4)
| period | tape n | tape net / DD | tape longs | tape shorts | exact n | exact net / DD | exact longs | exact shorts |
|---|---|---|---|---|---|---|---|---|
| P0 | 357 | 60,777 / 7,237 | +23,333 (167) | +37,444 (190) | 222 | 47,526 / 6,009 | +19,095 (91) | +28,431 (131) |
| P1 | 398 | 47,154 / 28,350 | +29,239 (201) | +17,915 (197) | 260 | 37,377 / 16,486 | +24,283 (142) | +13,094 (118) |
| P2 | 281 | 44,029 / 12,458 | +11,198 (135) | +32,831 (146) | 247 | 42,920 / 11,435 | +14,074 (121) | +28,845 (126) |
| P3 | 391 | 9,598 / 19,854 | -3,135 (184) | +12,733 (207) | 293 | 13,537 / 19,639 | +464 (120) | +13,073 (173) |
| P4 | 291 | 37,185 / 15,686 | +25,139 (133) | +12,046 (158) | 252 | 37,840 / 12,123 | +29,194 (118) | +8,646 (134) |
| Q 2023-08..10 | 116 | 3,625 / 11,380 | +3,548 (46) | +77 (70) | 114 | 3,468 / 11,197 | +3,927 (45) | -459 (69) |
| Q 2025-01..03 | 173 | 105 / 19,854 | -8,250 (65) | +8,355 (108) | 149 | 5,444 / 14,318 | -7,666 (56) | +13,110 (93) |
| all (exact, 42 months) | | | | | 1,724 | 176,786 / 28,817 | +94,666 (817) | +82,120 (907) |
Reading: neither side carries it alone (long share 47-51% of trades in P0..P2). Shorts earn in every period and both worst quarters on tape; longs lose in P3 and Q 2025-01..03 (the Jan-Mar 2025 long book -8.3k tape / -7.7k exact is the weak spot, and the Q 2025-01..03 tape total is +0.1k). Exact keeps the signs except P3 longs (+0.5k) and Q 2025 total (+5.4k). k6 in code/ex_nyk4/longshort_tape.csv and longshort_exact.csv (k6 Q 2023 total -4.1k tape / -0.9k exact, Q 2025 -1.1k tape / +4.7k exact).

#### B6. P3 / P4 BEHAVIOUR
Of the 30 NY AM cells of EX_OOS3 section 2, 24 lose in P3 or P4 on the exact engine (all except cells 2, 3, 4, 6, 10, 29; list in nullcell.log), 11 lose in BOTH; on tape 19 of 30. k4 and k6 do not lose in either (k4 exact P3 +13.5k, P4 +37.8k).
| k4 tape | n | net | longs | shorts | notes |
|---|---|---|---|---|---|
| P3 2024-11 | 31 | -5,427 | -4,583 | -844 | |
| P3 2024-12 | 56 | +3,154 | +5,771 | -2,617 | |
| P3 2025-01 | 51 | -12,137 | -10,142 | -1,994 | worst month of P3 and the Q 2025-01..03 trough |
| P3 2025-02 | 45 | +16,055 | +9,226 | +6,829 | |
| P3 2025-03 | 77 | -3,814 | -7,333 | +3,520 | |
| P3 2025-04 | 120 | +12,015 | +4,324 | +7,692 | |
| P3 2025-05 (to 05-12) | 11 | -249 | -398 | +148 | |
| P4 2024-05 (from 05-13) | 21 | -924 | +200 | -1,124 | |
| P4 2024-06 | 33 | -1,087 | +5,150 | -6,237 | |
| P4 2024-07 | 60 | +32,391 | +12,749 | +19,642 | 87% of P4 net in one month |
| P4 2024-08 | 59 | -984 | +3,894 | -4,878 | |
| P4 2024-09 | 54 | -2,679 | -2,221 | -458 | |
| P4 2024-10 | 48 | +1,237 | +354 | +883 | |
| P4 2024-11 (to 11-12) | 16 | +9,230 | +5,011 | +4,219 | |
Concentration (tape): the top-5 trades are all full targets (about +1,195 each, +5,976 in total) and cannot show concentration with a capped target; use the days: P3 net 9,598 falls to -15,909 without its 5 best days (125 trading days, 51% positive days, win rate 64%); P4 37,185 falls to 14,364 without its 5 best days (129 days, 56% positive); for comparison P0 60,777 -> 34,161, P1 47,154 -> 15,051, P2 44,029 -> 17,507 (all positive). P3 months: 4 of 7 negative, longs lose in 4 of 7; P4 months: 5 of 7 negative, one month (July 2024, +32.4k) is 87% of the period. k6 is the same shape (P3 +9.1k, -16.4k without best 5 days; P4 +29.2k, +5.8k without them).

#### Caveats of this section
1. Pick contamination: k4 was chosen on P0..P2 tape (ranking window starts 19 days before P0) out of a population of about 6.35M cells (renko_14 row: 21,504 both-mode cells in the stats that EX-HF's pick kept). P0..P2 are in-sample for the pick; P3, P4 and fold A are the untouched years; the null tests above remove chance as a source of the in-sample level but not the selection from 6.35M.
2. The population null re-runs the SAME cells (picked on real data) on shifted signals; it is a conservative-or-fair comparison for "do these cells survive the shift" but it is NOT a re-selection on shifted data (that would need the full 6.35M-cell population per shift, not affordable on the loaded servers). The population here is renko_14 only (21,504 cells), not the whole NY AM population; the pass counts at >= 1/session are not distinguished from null (19%), so the population-level evidence rests on the best-R/DD statistic and the >= 2/session count.
3. Day-shifted nulls keep the NQ drift of 2023-26 (null cells still earn in some shifts: 3 of 21 shifts have P0..P2 all positive for the k4 cell).
4. Plateau: the e grid is the stock EX-HF grid (stop <= 120, targets 20-120); no bracket neighbours exist beyond stop 120, so the plateau cannot be called two-sided. P1 DD on tape (28.4k) is 1.7x exact (16.5k): the tape counts about 30% more signals than the engine takes.
5. All numbers are tape (estimator) unless marked exact; exact P0 is 78% of tape P0 for k4 (222 of 357 trades).
6. The prefix test covers signals, filters and the PASS list; it does not exercise the brick construction itself (renko bars are read from the stored row); the scale rule was checked by code reading (B4).
7. The mask for the FVG retest with look 10 or 20 or 40 is the same stream: do not count the 6 FVG bases as independent evidence (the 6 crc bases of this trigger in the real population are 6 copies of the same cell).


## 5. CAVEATS
1. **Lock scaling artifact (found and fixed in this run).** th_majorf/mf_inject.py creates the injected book with base_qty 1 and never updates it, so the engine's BookLock R = base_qty x size_mult x stop x $20 stays at $2,400 at any lot size while P&L scales with the lots: at 2 lots the give-back lock closed 53 of 408 P0..2026 trades and at 4 lots 242 of 1,462 (live NY AM books: about 1%). The first lots run (TL3_HF_NYK*, 357 rows done) is therefore VOID for 2+ lots (it showed P0 DD $33k at 2 lots, 42m $275k at 2 lots, $269k at 4 lots, non-monotone). Replaced by code/ex_nyk4/mfq_inject.py (identical to mf_inject except base_qty = event lots); at 1 lot the two are identical. The earlier TL3_HF_NYB*/BOTH* 1-lot results are not affected. The live-sized sets in other pages that used mf_inject at lots > 1 should be checked for the same artifact.
2. No live sizer in the runs (index 7 outside every book mask): lots are the nominal event lots; live MF5 averages 2.3 and MF2 3.8 lots after the sizer, so the matched sizes are 2-3 lots for MF5 and 3-4 for MF2; the 6-lot rows are the nominal MF2 size.
3. Independent runs of the cell on the JL3 clone (K7, P7, M7... books running beside it) added to the live row's daily series; not an in-mix engine run: stack caps / StackCut / the live c_gov do not see k4. Fees p484 on all series, day = exit ET + 7 h.
4. L2 coverage: the stored l2_arrays opens only `tables/NQ/1s/<YYYY-MM>.parquet`; the 2026-10 file ends 2026-10-11, the __ext files are not read, so k4 / k6 signals stop on 2026-10-09 (see KO_PACK_8.md). Exact P0 / L3M / L6M therefore omit 2026-10-12..30 for k4 while the live books trade through it. Stored-scale tape with the ext files: P0 411 trades +$76.8k, DD $8.0k (not re-run on corrected bars).
5. Pick contamination (P0..P2 are in-sample for the pick out of ~6.35M cells) and drift-keeping day-shift nulls (3 of 21 shifts have P0..P2 all positive).
6. Corrected rows exist for 2025-11..2026-05 and 2026-11 (2026-11-02..05 bars not rebuilt; exact sets end 2026-10-30). Chandelier / brick exits read stored bars.
7. Files: code/ex_nyk4/ (build_sets.py, build_sf.py, mfq_inject.py, nyk4_read.py, nyk4_read_sf.py, nyk4_sf.py, plateau_sf.py, wf_exits_k4*.py, exits_table*.py, assemble.py; nyk4sf_cells.csv, nyk4sf_repl.csv, nyk4q_* = stored-scale lots with the fixed lock, plateau_sf.csv, wf_sf/), pack in autopilot/KO_PACK_8.md (stored-scale tape; its last PASS signals and the 60-bar vector are on 2026-10 dates that the scale fix does not change).
