# IRW_WAVE: NQ run-merged print bars x trigger families x brackets, both exits (IRW_ agent, refreshed 29 Nov 12:49Z)

Research only; nothing bought; ran on server C (nice 10). **Print-level (run-merged) bars only** (D8 print rule: consecutive records with the same price, side and session merge; first record time): the only bar types buildable live. 26 bar configs (uni-renko 4, classic renko 3, range 3, volume 5, dollar 3, tick-count 4, delta 4; NQ native sizes) x ~230 trigger parameter sets (23 trigger modules incl. native variants, 2x the IR4T sub-sample) x with / fade x 21 brackets (targets 4,6,8,10,15,20,25 x stops 60,100,150 pt) x 3 entry orders (market at bar close, stop-market +1 pt, stop-limit +2 ticks) x 2 exits (hold to the session bell, 60-minute time exit); fills by trade-through (one tick), 150 ms delay on entry and on protective orders, slippage its own column; 2023-04..2026-10 (43 months), fold A 2023-04..2025-03, fold B 2025-04..2026-10; 1 lot, $4.84 RT fee; one book = one session (Asia 18-02, London 02-08:30, NY AM 09:30-12, NY PM 12-16 ET, IR2 session codes) with its own bar reset; ALL = the four sessions summed.
**ANSWER FIRST.** NYAM: 6 finalist rows (3 distinct books) beat the session benchmark on both exits; best exact ratio 24.2; NYPM: 38 finalist rows (19 distinct books) beat the session benchmark on both exits; best exact ratio 18.4; Asia: 0 finalist rows (0 distinct books) beat the session benchmark on both exits; best exact ratio n/a; London: 96 finalist rows (48 distinct books) beat the session benchmark on both exits; best exact ratio 13.2. Selection bias: finalists are the best 120 per session and exit out of about 720k cells each (5.8M book tests), so the headline ratios are best-of-many; the date-shift p floors at 0.048 for every finalist and does not rank them; real net is about 3x the best of 20 shifted placements (median). The same trigger family (structure_level prior-day / overnight level rejects, with or fade) also tops YM, RTY, GC and ES in IRW_OTHER_INSTR.md, but that rests on the 18-month non-NQ window and is UNCONFIRMED (the ES long-history re-run fails backward and forward, IRW_ES_FORWARD.md); it is not corroboration of the family. Beating the benchmark here means ratio at 150 ms, 1 lot, exact trade-level max DD, print-level bars; benchmarks are record-level or tick-tape numbers from IR2_FASTBARS (see section 2).

Gates (stage 1, every cell): fills >= 150, net after slippage and fees > 0, fold A > 0, fold B > 0, L6M > 0, L3M > 0, walk-forward (trailing 4 quarters positive -> next quarter positive) >= 0.58 on >= 4 picks. Stage 2 (finalists = top by net / max DD per session and exit): exact trade-level max DD, delays 0 / 150 / 500 ms, date-shift luck test (same signals moved -10..-1, +1..+10 days, p = (1+k)/21 so the floor is 0.048). Ranked by net / max DD. Daily-close max DD is used in stage 1 and replaced by the exact trade-level DD in the finalist tables.

## 1. Cells scored and gate counts

| session | exit | cells | cells with >= 150 fills | net > 0 | pass all gates |
|---|---|---|---|---|---|
| ALL | bell | 720,720 | 678,704 | 56,040 | 5616 |
| ALL | m60 | 720,720 | 678,788 | 52,667 | 4890 |
| Asia | bell | 720,720 | 603,638 | 77,234 | 10272 |
| Asia | m60 | 720,720 | 604,109 | 74,355 | 8233 |
| London | bell | 720,720 | 601,707 | 152,273 | 21647 |
| London | m60 | 720,720 | 602,143 | 129,349 | 18398 |
| NYAM | bell | 720,720 | 667,882 | 83,066 | 7730 |
| NYAM | m60 | 720,720 | 667,900 | 90,365 | 8355 |
| NYPM | bell | 720,720 | 657,470 | 149,136 | 15190 |
| NYPM | m60 | 720,720 | 657,577 | 110,251 | 10947 |

Duplicates: trigger parameter sets that fire on the same bars give identical rows; the tables below keep one row per identical (net, fills, fold A, fold B).

## 2. Benchmarks used (current ranked books, income / max DD at 1 lot)

| session | exit | benchmark | ratio |
|---|---|---|---|
| NYAM | m60 | IR_NY09 run-merged 4/150 stop-market | 11.8 |
| NYAM | bell | IR_NY09 run-merged 4/150 stop-market | 11.8 |
| NYPM | m60 | IR_NP03 (time bars) 20/60 R2 | 7.9 |
| NYPM | bell | IR_NP03 (time bars) 25/90 R2 | 7.5 |
| Asia | m60 | none buildable print-level (AS02 fails 60 min; AS04/AS01 record-level only) | fails |
| Asia | bell | IR_AS02 run-merged bell 3.1 (record-level 5.8) | 3.1 |
| London | m60 | IR_LO07 R2 10/60 lim1pt (record-level; xmarket) | 4.0 |
| London | bell | IR_LO07 R2 10/60 lim1pt (record-level) | 6.4 |

## 3. NEW CELLS THAT BEAT THE RANKED BOOK ON BOTH EXITS (same bar, trigger, direction, bracket, entry order; exact ratio above the session benchmark on bell AND 60 min, luck p <= 0.10 AND real net >= 2x the best of the 20 shifted placements, net > 0 at 500 ms; NOTE every finalist reaches the floor p = 0.048, so the date-shift p alone cannot rank them)

| session | exit | bar | trigger | ver | entry | T/S pt | fills | win % | full stops /100 | before slip $ | slippage $ | fees $ | NET $ | exact max DD $ | NET / DD | A $ | B $ | L6M $ | net 0 ms | net 500 ms | luck p | real / best of 20 shifts | ratio vs benchmark |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NYAM | m60 | ur_64 | structure_level/pd_reject#1 | fade | stpmkt | 4/100 | 221 | 98 | 0.0 | 17,060 | 1,815 | 1,070 | 14,175 | 585 | 24.2 | 5,540 | 8,635 | 3,833 | 14,556 | 14,005 | 0.05 | 3.5x | 2.1x |
| NYAM | m60 | ur_64 | structure_level/pd_reject#1 | fade | stplim2 | 4/100 | 218 | 98 | 0.0 | 15,820 | 815 | 1,055 | 13,950 | 585 | 23.9 | 5,465 | 8,485 | 3,758 | 14,331 | 13,329 | 0.05 | 3.4x | 2.0x |
| NYAM | bell | ur_64 | structure_level/pd_reject#1 | fade | stpmkt | 4/100 | 221 | 98 | 0.0 | 16,820 | 1,815 | 1,070 | 13,935 | 695 | 20.1 | 5,300 | 8,635 | 3,833 | 14,316 | 13,770 | 0.05 | 2.9x | 1.7x |
| NYAM | bell | ur_64 | structure_level/pd_reject#1 | fade | stplim2 | 4/100 | 218 | 98 | 0.0 | 15,580 | 815 | 1,055 | 13,710 | 695 | 19.7 | 5,225 | 8,485 | 3,758 | 14,091 | 13,094 | 0.05 | 2.9x | 1.7x |
| NYPM | m60 | dol_800 | structure_level/on_reject#2 | fade | mkt | 4/150 | 179 | 96 | 0.0 | 11,370 | -190 | 866 | 10,694 | 580 | 18.4 | 5,311 | 5,383 | 1,769 | 10,679 | 9,539 | 0.05 | 6.5x | 2.3x |
| London | bell | vol_450 | bands_keltner/break#2 | with | stpmkt | 4/100 | 152 | 98 | 0.0 | 13,930 | 3,350 | 736 | 9,844 | 745 | 13.2 | 5,284 | 4,560 | 1,353 | 10,375 | 3,349 | 0.05 | 2.5x | 2.1x |
| London | bell | tik_4000 | trend_ma_ema/price#7 | fade | stpmkt | 8/100 | 309 | 91 | 1.0 | 29,855 | 2,045 | 1,496 | 26,314 | 2,005 | 13.1 | 9,558 | 16,757 | 6,444 | 26,625 | 26,314 | 0.05 | 5.1x | 2.1x |
| London | m60 | tik_4000 | trend_ma_ema/price#7 | fade | mkt | 8/100 | 375 | 85 | 0.5 | 30,085 | 2,010 | 1,815 | 26,260 | 2,005 | 13.1 | 6,078 | 20,182 | 7,160 | 26,415 | 26,290 | 0.05 | 5.2x | 3.3x |
| London | m60 | vol_2500 | barnative_profile/va_break#0 | fade | stplim2 | 15/100 | 558 | 76 | 1.4 | 53,615 | 1,875 | 2,701 | 49,039 | 3,781 | 13.0 | 20,355 | 28,684 | 8,173 | 46,941 | 47,343 | 0.05 | 4.2x | 3.2x |
| London | m60 | tik_4000 | trend_ma_ema/price#7 | fade | stpmkt | 8/150 | 309 | 87 | 0.0 | 26,835 | 2,110 | 1,496 | 23,229 | 1,795 | 12.9 | 7,043 | 16,187 | 6,524 | 22,900 | 23,179 | 0.05 | 4.2x | 3.2x |
| NYAM | m60 | ur_64 | structure_level/pd_reject#1 | fade | mkt | 8/100 | 236 | 96 | 1.3 | 27,080 | 15 | 1,142 | 25,923 | 2,005 | 12.9 | 8,336 | 17,587 | 6,454 | 23,843 | 25,808 | 0.05 | 6.4x | 1.1x |
| London | m60 | vol_2500 | barnative_profile/va_break#0 | fade | stpmkt | 15/100 | 569 | 76 | 1.4 | 54,975 | 3,390 | 2,754 | 48,831 | 3,781 | 12.9 | 21,771 | 27,060 | 6,308 | 47,927 | 47,456 | 0.05 | 4.9x | 3.2x |
| NYAM | bell | ur_64 | structure_level/pd_reject#1 | fade | mkt | 8/100 | 236 | 96 | 1.3 | 26,820 | -10 | 1,142 | 25,688 | 2,005 | 12.8 | 8,101 | 17,587 | 6,454 | 23,593 | 25,563 | 0.05 | 4.3x | 1.1x |
| London | bell | tik_4000 | trend_ma_ema/price#7 | fade | stplim2 | 8/100 | 300 | 91 | 1.0 | 27,640 | 965 | 1,452 | 25,223 | 2,005 | 12.6 | 9,092 | 16,131 | 6,289 | 25,844 | 25,223 | 0.05 | 5.2x | 2.0x |
| London | bell | vol_2500 | barnative_profile/va_break#0 | fade | stpmkt | 15/150 | 556 | 83 | 1.4 | 56,060 | 3,065 | 2,691 | 50,304 | 4,034 | 12.5 | 24,269 | 26,035 | 9,073 | 49,330 | 49,214 | 0.05 | 3.0x | 1.9x |
| NYPM | m60 | cr_48 | levels_ob15/break_native#8 | fade | mkt | 10/150 | 722 | 91 | 1.1 | 68,425 | 4,845 | 3,494 | 60,086 | 4,864 | 12.4 | 26,656 | 33,430 | 11,776 | 54,180 | 60,216 | 0.05 | 3.5x | 1.6x |
| London | bell | vol_2500 | barnative_profile/va_break#0 | fade | stpmkt | 15/100 | 556 | 82 | 3.8 | 53,750 | 3,100 | 2,691 | 47,959 | 3,943 | 12.2 | 23,984 | 23,975 | 9,258 | 46,985 | 46,869 | 0.05 | 5.0x | 1.9x |
| London | bell | vol_2500 | barnative_profile/va_break#0 | fade | stplim2 | 15/150 | 546 | 83 | 1.5 | 52,355 | 1,625 | 2,643 | 48,087 | 4,034 | 11.9 | 22,793 | 25,294 | 8,193 | 48,599 | 46,602 | 0.05 | 3.3x | 1.9x |
| London | m60 | vol_450 | bands_keltner/break#2 | with | stpmkt | 4/100 | 152 | 96 | 0.0 | 12,580 | 3,330 | 736 | 8,514 | 720 | 11.8 | 3,954 | 4,560 | 1,353 | 8,085 | 3,034 | 0.05 | 3.4x | 3.0x |
| London | bell | vol_2500 | barnative_profile/va_break#0 | fade | stpmkt | 20/100 | 540 | 78 | 4.8 | 65,360 | 3,105 | 2,614 | 59,641 | 5,111 | 11.7 | 29,182 | 30,459 | 11,078 | 59,623 | 58,181 | 0.05 | 12.1x | 1.8x |
| London | bell | vol_2500 | barnative_profile/va_break#0 | fade | stplim2 | 15/100 | 546 | 82 | 3.8 | 50,045 | 1,660 | 2,643 | 45,742 | 3,943 | 11.6 | 22,508 | 23,234 | 8,378 | 46,254 | 44,257 | 0.05 | 4.0x | 1.8x |
| London | bell | vol_2500 | barnative_profile/va_break#0 | fade | stplim2 | 20/100 | 530 | 78 | 4.7 | 63,510 | 1,660 | 2,565 | 59,285 | 5,111 | 11.6 | 27,746 | 31,539 | 9,898 | 60,707 | 57,284 | 0.05 | 9.3x | 1.8x |
| London | m60 | vol_2500 | barnative_profile/va_break#0 | fade | stplim2 | 15/150 | 558 | 76 | 0.5 | 56,125 | 1,830 | 2,701 | 51,594 | 4,483 | 11.5 | 21,890 | 29,704 | 8,548 | 49,451 | 49,828 | 0.05 | 5.2x | 2.9x |
| London | m60 | tik_4000 | trend_ma_ema/price#7 | fade | stpmkt | 8/100 | 309 | 87 | 0.3 | 26,625 | 2,110 | 1,496 | 23,019 | 2,005 | 11.5 | 7,043 | 15,977 | 6,314 | 22,690 | 22,969 | 0.05 | 4.3x | 2.9x |
| London | m60 | vol_2500 | barnative_profile/va_break#0 | fade | stpmkt | 15/150 | 569 | 76 | 0.5 | 57,485 | 3,345 | 2,754 | 51,386 | 4,483 | 11.5 | 23,306 | 28,080 | 6,683 | 50,437 | 49,941 | 0.05 | 5.0x | 2.9x |
| NYPM | m60 | cr_48 | levels_ob15/break_native#8 | fade | mkt | 8/150 | 724 | 93 | 0.8 | 57,935 | 4,935 | 3,504 | 49,496 | 4,344 | 11.4 | 22,901 | 26,595 | 6,941 | 50,196 | 53,246 | 0.05 | 3.8x | 1.4x |
| London | m60 | dlt_200 | levels_ob5/break_native#5 | fade | stpmkt | 20/150 | 803 | 66 | 0.4 | 70,925 | 6,750 | 3,887 | 60,288 | 5,349 | 11.3 | 23,349 | 36,940 | 8,497 | 59,800 | 62,658 | 0.05 | 3.7x | 2.8x |
| NYPM | m60 | dol_800 | structure_level/on_reject#2 | fade | mkt | 6/150 | 179 | 92 | 0.0 | 14,195 | -190 | 866 | 13,519 | 1,200 | 11.3 | 6,721 | 6,798 | 2,464 | 13,494 | 13,489 | 0.05 | 2.4x | 1.4x |
| NYPM | bell | dol_800 | structure_level/on_reject#2 | fade | mkt | 6/150 | 176 | 97 | 0.0 | 16,270 | -230 | 852 | 15,648 | 1,390 | 11.3 | 8,660 | 6,988 | 2,654 | 15,628 | 15,638 | 0.05 | 2.9x | 1.5x |
| London | m60 | tik_4000 | trend_ma_ema/price#7 | fade | stplim2 | 8/100 | 300 | 87 | 0.3 | 24,545 | 1,030 | 1,452 | 22,063 | 2,005 | 11.0 | 6,582 | 15,481 | 6,159 | 22,044 | 22,008 | 0.05 | 4.5x | 2.8x |

## 4.NYAM NYAM, exit bell: finalists by exact net / max DD (benchmark IR_NY09 run-merged 4/150 stop-market 11.8)

| session | exit | bar | trigger | ver | entry | T/S pt | fills | win % | full stops /100 | before slip $ | slippage $ | fees $ | NET $ | exact max DD $ | NET / DD | A $ | B $ | L6M $ | net 0 ms | net 500 ms | luck p | real / best of 20 shifts | ratio vs benchmark |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NYAM | bell | ur_64 | structure_level/pd_reject#1 | fade | stpmkt | 4/100 | 221 | 98 | 0.0 | 16,820 | 1,815 | 1,070 | 13,935 | 695 | 20.1 | 5,300 | 8,635 | 3,833 | 14,316 | 13,770 | 0.05 | 2.9x | 1.7x |
| NYAM | bell | ur_64 | structure_level/pd_reject#1 | fade | stplim2 | 4/100 | 218 | 98 | 0.0 | 15,580 | 815 | 1,055 | 13,710 | 695 | 19.7 | 5,225 | 8,485 | 3,758 | 14,091 | 13,094 | 0.05 | 2.9x | 1.7x |
| NYAM | bell | rg_32 | structure_level/pd_reject#2 | fade | stplim2 | 4/150 | 194 | 97 | 0.0 | 14,130 | 765 | 939 | 12,426 | 730 | 17.0 | 4,627 | 7,799 | 2,878 | 12,802 | 8,785 | 0.05 | 1.4x | 1.4x |
| NYAM | bell | tik_600 | structure_level/on_reject#2 | fade | stpmkt | 4/150 | 156 | 98 | 0.0 | 12,020 | 1,210 | 755 | 10,055 | 635 | 15.8 | 4,948 | 5,107 | 1,800 | 10,055 | 10,040 | 0.05 | 2.1x | 1.3x |
| NYAM | bell | tik_600 | structure_level/on_reject#2 | fade | stplim2 | 4/150 | 155 | 98 | 0.0 | 11,235 | 505 | 750 | 9,980 | 635 | 15.7 | 4,873 | 5,107 | 1,800 | 10,055 | 9,819 | 0.05 | 2.2x | 1.3x |
| NYAM | bell | ur_64 | structure_level/pd_reject#1 | fade | mkt | 8/100 | 236 | 96 | 1.3 | 26,820 | -10 | 1,142 | 25,688 | 2,005 | 12.8 | 8,101 | 17,587 | 6,454 | 23,593 | 25,563 | 0.05 | 4.3x | 1.1x |
| NYAM | bell | dol_800 | levels_sdx3/retest#0 | with | stpmkt | 25/150 | 1649 | 82 | 6.4 | 164,545 | 9,205 | 7,981 | 147,359 | 12,857 | 11.5 | 70,753 | 76,606 | 25,959 | 150,485 | 149,976 | 0.05 | 4.1x | 1.0x |
| NYAM | bell | ur_64 | structure_level/pd_reject#1 | fade | mkt | 4/150 | 236 | 97 | 0.0 | 14,955 | -10 | 1,142 | 13,823 | 1,210 | 11.4 | 5,696 | 8,127 | 3,074 | 14,088 | 13,788 | 0.05 | 4.3x | 1.0x |
| NYAM | bell | ur_64 | structure_level/pd_reject#1 | fade | stpmkt | 10/100 | 221 | 93 | 2.3 | 28,185 | 1,815 | 1,070 | 25,300 | 2,259 | 11.2 | 6,620 | 18,680 | 5,118 | 24,076 | 20,495 | 0.05 | 2.9x | 0.9x |
| NYAM | bell | ur_64 | structure_level/pd_reject#1 | fade | stplim2 | 10/100 | 218 | 93 | 2.3 | 26,585 | 815 | 1,055 | 24,715 | 2,259 | 10.9 | 6,425 | 18,290 | 4,923 | 25,691 | 20,939 | 0.05 | 3.6x | 0.9x |
| NYAM | bell | dol_800 | levels_sdx3/retest#0 | with | stplim2 | 25/150 | 1635 | 82 | 6.5 | 152,685 | 4,055 | 7,913 | 140,717 | 13,842 | 10.2 | 68,852 | 71,864 | 24,614 | 150,005 | 144,108 | 0.05 | 3.8x | 0.9x |
| NYAM | bell | dol_800 | levels_sdx3/retest#0 | with | mkt | 25/100 | 1812 | 79 | 13.0 | 135,230 | 4,355 | 8,770 | 122,105 | 12,062 | 10.1 | 65,421 | 56,684 | 9,420 | 122,491 | 136,116 | 0.05 | 3.6x | 0.9x |

## 4.NYAM NYAM, exit m60: finalists by exact net / max DD (benchmark IR_NY09 run-merged 4/150 stop-market 11.8)

| session | exit | bar | trigger | ver | entry | T/S pt | fills | win % | full stops /100 | before slip $ | slippage $ | fees $ | NET $ | exact max DD $ | NET / DD | A $ | B $ | L6M $ | net 0 ms | net 500 ms | luck p | real / best of 20 shifts | ratio vs benchmark |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NYAM | m60 | ur_64 | structure_level/pd_reject#1 | fade | stpmkt | 4/100 | 221 | 98 | 0.0 | 17,060 | 1,815 | 1,070 | 14,175 | 585 | 24.2 | 5,540 | 8,635 | 3,833 | 14,556 | 14,005 | 0.05 | 3.5x | 2.1x |
| NYAM | m60 | ur_64 | structure_level/pd_reject#1 | fade | stplim2 | 4/100 | 218 | 98 | 0.0 | 15,820 | 815 | 1,055 | 13,950 | 585 | 23.9 | 5,465 | 8,485 | 3,758 | 14,331 | 13,329 | 0.05 | 3.4x | 2.0x |
| NYAM | m60 | tik_600 | structure_level/on_reject#2 | fade | stpmkt | 4/150 | 156 | 98 | 0.0 | 11,735 | 1,225 | 755 | 9,755 | 675 | 14.5 | 4,648 | 5,107 | 1,800 | 9,770 | 9,740 | 0.05 | 1.8x | 1.2x |
| NYAM | m60 | tik_600 | structure_level/on_reject#2 | fade | stplim2 | 4/150 | 155 | 98 | 0.0 | 10,950 | 520 | 750 | 9,680 | 675 | 14.3 | 4,573 | 5,107 | 1,800 | 9,770 | 9,519 | 0.05 | 1.8x | 1.2x |
| NYAM | m60 | ur_64 | structure_level/pd_reject#1 | fade | mkt | 8/100 | 236 | 96 | 1.3 | 27,080 | 15 | 1,142 | 25,923 | 2,005 | 12.9 | 8,336 | 17,587 | 6,454 | 23,843 | 25,808 | 0.05 | 6.4x | 1.1x |
| NYAM | m60 | ur_64 | structure_level/pd_reject#1 | fade | stpmkt | 10/100 | 221 | 93 | 2.3 | 28,625 | 1,815 | 1,070 | 25,740 | 2,199 | 11.7 | 7,060 | 18,680 | 5,118 | 24,511 | 20,930 | 0.05 | 2.4x | 1.0x |
| NYAM | m60 | ur_64 | structure_level/pd_reject#1 | fade | stplim2 | 10/100 | 218 | 93 | 2.3 | 27,025 | 815 | 1,055 | 25,155 | 2,199 | 11.4 | 6,865 | 18,290 | 4,923 | 26,126 | 21,374 | 0.05 | 3.0x | 1.0x |
| NYAM | m60 | vol_6000 | confluence_user/cci_lvl#0 | fade | stpmkt | 15/60 | 395 | 83 | 10.6 | 38,995 | 1,770 | 1,912 | 35,313 | 3,108 | 11.4 | 19,989 | 15,325 | 2,733 | 35,298 | 34,207 | 0.05 | 3.3x | 1.0x |
| NYAM | m60 | vol_6000 | confluence_user/cci_lvl#0 | fade | stplim2 | 15/60 | 394 | 82 | 10.7 | 37,900 | 975 | 1,907 | 35,018 | 3,108 | 11.3 | 19,989 | 15,029 | 2,437 | 35,298 | 35,462 | 0.05 | 3.1x | 1.0x |
| NYAM | m60 | vol_1100 | levels_sdx3/rej#3 | fade | stpmkt | 25/150 | 1436 | 76 | 3.7 | 141,860 | 7,735 | 6,950 | 127,175 | 11,711 | 10.9 | 44,297 | 82,878 | 38,580 | 117,876 | 140,634 | 0.05 | 3.7x | 0.9x |
| NYAM | m60 | dol_800 | levels_sdx3/retest#0 | with | mkt | 25/100 | 1856 | 76 | 11.0 | 139,915 | 5,090 | 8,983 | 125,842 | 11,592 | 10.9 | 72,992 | 52,850 | 9,475 | 123,923 | 141,192 | 0.05 | 3.5x | 0.9x |
| NYAM | m60 | vol_450 | levels_sdx3/rej#3 | fade | stpmkt | 25/150 | 1574 | 77 | 3.6 | 169,095 | 8,575 | 7,618 | 152,902 | 14,427 | 10.6 | 82,462 | 70,439 | 22,887 | 150,483 | 142,146 | 0.05 | 3.8x | 0.9x |

## 4.NYPM NYPM, exit bell: finalists by exact net / max DD (benchmark IR_NP03 (time bars) 25/90 R2 7.5)

| session | exit | bar | trigger | ver | entry | T/S pt | fills | win % | full stops /100 | before slip $ | slippage $ | fees $ | NET $ | exact max DD $ | NET / DD | A $ | B $ | L6M $ | net 0 ms | net 500 ms | luck p | real / best of 20 shifts | ratio vs benchmark |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NYPM | bell | cr_48 | levels_ob15/break_native#8 | fade | mkt | 15/150 | 707 | 88 | 2.4 | 87,560 | 4,630 | 3,422 | 79,508 | 6,827 | 11.6 | 39,039 | 40,469 | 15,141 | 73,923 | 72,417 | 0.05 | 4.4x | 1.6x |
| NYPM | bell | dol_800 | structure_level/on_reject#2 | fade | mkt | 6/150 | 176 | 97 | 0.0 | 16,270 | -230 | 852 | 15,648 | 1,390 | 11.3 | 8,660 | 6,988 | 2,654 | 15,628 | 15,638 | 0.05 | 2.9x | 1.5x |
| NYPM | bell | tik_1500 | levels_sdx3/rej#5 | fade | mkt | 15/100 | 4706 | 83 | 7.4 | 189,880 | 13,475 | 22,777 | 153,628 | 13,964 | 11.0 | 84,503 | 69,125 | 24,439 | 146,497 | 155,030 | 0.05 | 3.5x | 1.5x |
| NYPM | bell | cr_48 | levels_ob15/break_native#8 | fade | mkt | 10/150 | 722 | 93 | 1.7 | 69,495 | 4,840 | 3,494 | 61,161 | 5,622 | 10.9 | 30,506 | 30,655 | 10,481 | 55,085 | 61,186 | 0.05 | 3.3x | 1.5x |
| NYPM | bell | dlt_60 | confluence_user/sq_lvl#2 | with | mkt | 4/150 | 213 | 95 | 0.0 | 11,405 | -715 | 1,031 | 11,089 | 1,085 | 10.2 | 5,755 | 5,334 | 1,535 | 10,764 | 6,139 | 0.05 | 2.6x | 1.4x |
| NYPM | bell | cr_48 | levels_ob15/break_native#8 | fade | mkt | 6/150 | 728 | 95 | 0.8 | 44,955 | 4,970 | 3,524 | 36,461 | 3,732 | 9.8 | 18,191 | 18,270 | 4,252 | 42,137 | 36,807 | 0.05 | 1.7x | 1.3x |
| NYPM | bell | tik_600 | levels_ob15/break_native#5 | with | stpmkt | 15/150 | 835 | 87 | 2.4 | 86,990 | 3,860 | 4,041 | 79,089 | 8,117 | 9.7 | 37,888 | 41,200 | 20,304 | 77,344 | 78,637 | 0.05 | 2.5x | 1.3x |
| NYPM | bell | tik_200 | structure_level/on_reject#0 | with | stpmkt | 10/100 | 1542 | 89 | 4.1 | 85,470 | 7,400 | 7,463 | 70,607 | 7,405 | 9.5 | 29,791 | 40,816 | 8,991 | 62,878 | 63,185 | 0.05 | 11.2x | 1.3x |
| NYPM | bell | cr_48 | structure_level/on_reject#1 | fade | stplim2 | 15/100 | 211 | 88 | 2.8 | 33,770 | 575 | 1,021 | 32,174 | 3,415 | 9.4 | 12,147 | 20,027 | 8,990 | 28,774 | 31,523 | 0.05 | 3.8x | 1.3x |
| NYPM | bell | tik_600 | levels_ob15/break_native#5 | with | stplim2 | 15/150 | 825 | 87 | 2.4 | 81,865 | 1,870 | 3,993 | 76,002 | 8,117 | 9.4 | 37,098 | 38,904 | 17,943 | 75,958 | 75,731 | 0.05 | 2.4x | 1.2x |
| NYPM | bell | vol_150 | structure_level/on_reject#0 | with | stpmkt | 15/100 | 1415 | 84 | 6.1 | 105,260 | 5,875 | 6,849 | 92,536 | 9,890 | 9.4 | 41,129 | 51,407 | 16,811 | 91,162 | 84,104 | 0.05 | 5.8x | 1.2x |
| NYPM | bell | tik_200 | structure_level/on_reject#0 | with | stplim2 | 10/100 | 1534 | 89 | 4.1 | 80,155 | 3,570 | 7,425 | 69,160 | 7,585 | 9.1 | 29,616 | 39,545 | 8,816 | 62,488 | 65,023 | 0.05 | 11.6x | 1.2x |

## 4.NYPM NYPM, exit m60: finalists by exact net / max DD (benchmark IR_NP03 (time bars) 20/60 R2 7.9)

| session | exit | bar | trigger | ver | entry | T/S pt | fills | win % | full stops /100 | before slip $ | slippage $ | fees $ | NET $ | exact max DD $ | NET / DD | A $ | B $ | L6M $ | net 0 ms | net 500 ms | luck p | real / best of 20 shifts | ratio vs benchmark |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NYPM | m60 | dol_800 | structure_level/on_reject#2 | fade | mkt | 4/150 | 179 | 96 | 0.0 | 11,370 | -190 | 866 | 10,694 | 580 | 18.4 | 5,311 | 5,383 | 1,769 | 10,679 | 9,539 | 0.05 | 6.5x | 2.3x |
| NYPM | m60 | tik_200 | bands_keltner/break_native#2 | fade | stpmkt | 20/150 | 180 | 78 | 0.0 | 31,865 | 705 | 871 | 30,289 | 2,069 | 14.6 | 10,653 | 19,636 | 2,873 | 29,615 | 30,153 | 0.05 | 5.4x | 1.9x |
| NYPM | m60 | tik_200 | bands_keltner/break_native#2 | fade | stplim2 | 20/150 | 177 | 79 | 0.0 | 31,125 | 405 | 857 | 29,863 | 2,069 | 14.4 | 10,983 | 18,881 | 2,873 | 29,625 | 28,047 | 0.05 | 3.5x | 1.8x |
| NYPM | m60 | cr_48 | levels_ob15/break_native#8 | fade | mkt | 10/150 | 722 | 91 | 1.1 | 68,425 | 4,845 | 3,494 | 60,086 | 4,864 | 12.4 | 26,656 | 33,430 | 11,776 | 54,180 | 60,216 | 0.05 | 3.5x | 1.6x |
| NYPM | m60 | tik_200 | bands_keltner/break_native#2 | fade | stpmkt | 20/100 | 180 | 77 | 2.2 | 26,460 | 700 | 871 | 24,889 | 2,145 | 11.6 | 7,998 | 16,891 | 2,873 | 25,200 | 24,743 | 0.05 | 4.8x | 1.5x |
| NYPM | m60 | tik_200 | bands_keltner/break_native#2 | fade | stplim2 | 20/100 | 177 | 77 | 2.3 | 25,720 | 400 | 857 | 24,463 | 2,145 | 11.4 | 8,328 | 16,136 | 2,873 | 25,215 | 22,637 | 0.05 | 4.1x | 1.4x |
| NYPM | m60 | cr_48 | levels_ob15/break_native#8 | fade | mkt | 8/150 | 724 | 93 | 0.8 | 57,935 | 4,935 | 3,504 | 49,496 | 4,344 | 11.4 | 22,901 | 26,595 | 6,941 | 50,196 | 53,246 | 0.05 | 3.8x | 1.4x |
| NYPM | m60 | dol_800 | structure_level/on_reject#2 | fade | mkt | 6/150 | 179 | 92 | 0.0 | 14,195 | -190 | 866 | 13,519 | 1,200 | 11.3 | 6,721 | 6,798 | 2,464 | 13,494 | 13,489 | 0.05 | 2.4x | 1.4x |
| NYPM | m60 | cr_48 | structure_level/on_reject#1 | fade | stpmkt | 15/150 | 215 | 86 | 0.5 | 34,770 | 1,295 | 1,041 | 32,434 | 3,005 | 10.8 | 10,822 | 21,612 | 8,945 | 28,735 | 29,129 | 0.05 | 4.1x | 1.4x |
| NYPM | m60 | cr_48 | structure_level/on_reject#1 | fade | stpmkt | 15/100 | 215 | 85 | 2.8 | 31,835 | 1,280 | 1,041 | 29,514 | 2,744 | 10.8 | 11,492 | 18,022 | 6,645 | 29,110 | 27,189 | 0.05 | 4.3x | 1.4x |
| NYPM | m60 | cr_48 | structure_level/on_reject#1 | fade | stplim2 | 15/100 | 212 | 86 | 2.4 | 33,625 | 605 | 1,026 | 31,994 | 3,040 | 10.5 | 12,217 | 19,777 | 8,990 | 28,600 | 31,333 | 0.05 | 4.8x | 1.3x |
| NYPM | m60 | cr_48 | structure_level/on_reject#1 | fade | stplim2 | 15/150 | 212 | 86 | 0.5 | 34,260 | 620 | 1,026 | 32,614 | 3,100 | 10.5 | 11,547 | 21,067 | 8,990 | 28,230 | 31,973 | 0.05 | 4.2x | 1.3x |

## 4.Asia Asia, exit bell: finalists by exact net / max DD (benchmark IR_AS02 run-merged bell 3.1 (record-level 5.8) 3.1)

| session | exit | bar | trigger | ver | entry | T/S pt | fills | win % | full stops /100 | before slip $ | slippage $ | fees $ | NET $ | exact max DD $ | NET / DD | A $ | B $ | L6M $ | net 0 ms | net 500 ms | luck p | real / best of 20 shifts | ratio vs benchmark |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Asia | bell | dol_350 | structure_libpattern/pin#2 | with | stpmkt | 25/60 | 2507 | 69 | 16.8 | 185,445 | 26,340 | 12,134 | 146,971 | 12,147 | 12.1 | 31,779 | 115,192 | 64,243 | 138,654 | 142,985 | 0.05 | 8.0x | 3.9x |
| Asia | bell | dol_350 | structure_libpattern/pin#2 | with | stplim2 | 25/60 | 2459 | 69 | 16.8 | 169,170 | 16,600 | 11,902 | 140,668 | 11,786 | 11.9 | 35,343 | 105,326 | 56,299 | 137,320 | 131,305 | 0.05 | 6.9x | 3.8x |
| Asia | bell | vol_150 | bands_keltner/break_native#7 | with | stplim2 | 8/150 | 183 | 92 | 0.0 | 21,230 | 745 | 886 | 19,599 | 1,649 | 11.9 | 5,601 | 13,998 | 3,879 | 21,816 | 18,673 | 0.05 | 3.1x | 3.8x |
| Asia | bell | dlt_600 | levels_zones/retest#5 | with | mkt | 15/150 | 156 | 84 | 0.0 | 24,095 | 1,180 | 755 | 22,160 | 1,925 | 11.5 | 6,315 | 15,845 | 8,336 | 20,615 | 21,590 | 0.05 | 2.7x | 3.7x |
| Asia | bell | vol_6000 | bands_keltner/fade#11 | with | stplim2 | 4/150 | 195 | 96 | 0.0 | 13,390 | 730 | 944 | 11,716 | 1,030 | 11.4 | 3,926 | 7,790 | 3,405 | 12,092 | 11,641 | 0.05 | 6.4x | 3.7x |
| Asia | bell | dol_350 | structure_libpattern/pin#2 | with | stplim2 | 20/60 | 2657 | 72 | 14.7 | 156,900 | 10,285 | 12,860 | 133,755 | 12,040 | 11.1 | 31,636 | 102,119 | 52,439 | 126,747 | 127,001 | 0.05 | 5.7x | 3.6x |
| Asia | bell | dol_350 | structure_libpattern/pin#2 | with | stpmkt | 20/60 | 2708 | 72 | 14.7 | 171,915 | 20,870 | 13,107 | 137,938 | 13,189 | 10.5 | 28,768 | 109,170 | 60,449 | 130,146 | 133,621 | 0.05 | 6.7x | 3.4x |
| Asia | bell | tik_1500 | trend_ma_ema/cross_native#7 | with | stpmkt | 6/100 | 360 | 93 | 0.8 | 25,300 | 2,070 | 1,742 | 21,488 | 2,115 | 10.2 | 2,875 | 18,612 | 8,352 | 21,488 | 19,252 | 0.05 | 4.0x | 3.3x |
| Asia | bell | dlt_60 | trend_ma_ema/cross_native#11 | with | stpmkt | 4/150 | 169 | 97 | 0.0 | 11,570 | 1,165 | 818 | 9,587 | 950 | 10.1 | 3,196 | 6,391 | 2,931 | 7,183 | 7,772 | 0.05 | 2.4x | 3.3x |
| Asia | bell | vol_1100 | trend_ma_ema/cross_native#7 | with | stpmkt | 15/60 | 364 | 80 | 9.6 | 34,690 | 2,855 | 1,762 | 30,073 | 3,136 | 9.6 | 10,821 | 19,253 | 9,467 | 31,254 | 26,483 | 0.05 | 2.2x | 3.1x |
| Asia | bell | dlt_600 | barnative_profile/va_fade#3 | with | mkt | 15/100 | 153 | 81 | 2.0 | 21,350 | 1,110 | 741 | 19,499 | 2,050 | 9.5 | 3,384 | 16,115 | 12,357 | 18,449 | 19,349 | 0.05 | 2.9x | 3.1x |
| Asia | bell | dol_350 | structure_libpattern/pin#2 | with | stplim2 | 15/60 | 2882 | 77 | 11.9 | 137,185 | 10,775 | 13,949 | 112,461 | 11,888 | 9.5 | 27,752 | 84,709 | 48,978 | 113,084 | 105,956 | 0.05 | 10.3x | 3.1x |

## 4.Asia Asia, exit m60: finalists by exact net / max DD (benchmark none buildable print-level (AS02 fails 60 min; AS04/AS01 record-level only) None)

| session | exit | bar | trigger | ver | entry | T/S pt | fills | win % | full stops /100 | before slip $ | slippage $ | fees $ | NET $ | exact max DD $ | NET / DD | A $ | B $ | L6M $ | net 0 ms | net 500 ms | luck p | real / best of 20 shifts | ratio vs benchmark |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Asia | m60 | tik_1500 | bands_keltner/fade#2 | fade | mkt | 10/60 | 225 | 83 | 2.7 | 22,065 | 825 | 1,089 | 20,151 | 1,445 | 13.9 | 5,610 | 14,541 | 2,873 | 17,656 | 16,836 | 0.05 | 3.1x | n/a (no benchmark)x |
| Asia | m60 | vol_6000 | levels_ob15/false_break_native#5 | with | mkt | 20/150 | 215 | 67 | 0.0 | 26,165 | 385 | 1,041 | 24,739 | 1,889 | 13.1 | 4,582 | 20,158 | 11,724 | 21,519 | 21,299 | 0.05 | 1.6x | n/a (no benchmark)x |
| Asia | m60 | dlt_600 | bands_atrchan/break_ext#5 | fade | mkt | 15/150 | 174 | 73 | 0.0 | 19,770 | -925 | 842 | 19,853 | 1,724 | 11.5 | 3,978 | 15,875 | 9,406 | 17,808 | 20,243 | 0.05 | 5.2x | n/a (no benchmark)x |
| Asia | m60 | tik_1500 | bands_keltner/fade#2 | fade | stpmkt | 10/60 | 181 | 85 | 2.8 | 18,910 | 1,285 | 876 | 16,749 | 1,475 | 11.4 | 5,420 | 11,329 | 3,167 | 15,489 | 14,664 | 0.05 | 3.5x | n/a (no benchmark)x |
| Asia | m60 | tik_4000 | barnative_profile/va_break#2 | fade | stplim2 | 20/150 | 340 | 71 | 0.0 | 42,950 | 1,635 | 1,646 | 39,669 | 3,528 | 11.2 | 9,979 | 29,690 | 12,052 | 39,640 | 38,564 | 0.05 | 4.3x | n/a (no benchmark)x |
| Asia | m60 | tik_1500 | bands_keltner/fade#2 | fade | stplim2 | 10/60 | 177 | 85 | 2.8 | 17,535 | 670 | 857 | 16,008 | 1,475 | 10.9 | 5,450 | 10,558 | 2,776 | 14,919 | 15,128 | 0.05 | 3.7x | n/a (no benchmark)x |
| Asia | m60 | dlt_600 | levels_zones/retest#5 | with | mkt | 15/150 | 157 | 75 | 0.0 | 21,105 | 1,205 | 760 | 19,140 | 1,800 | 10.6 | 4,780 | 14,360 | 6,476 | 18,000 | 18,725 | 0.05 | 2.7x | n/a (no benchmark)x |
| Asia | m60 | tik_4000 | trend_supertrend/plain#8 | fade | mkt | 25/100 | 164 | 74 | 3.0 | 28,270 | -250 | 794 | 27,726 | 2,673 | 10.4 | 7,065 | 20,661 | 11,347 | 25,226 | 27,696 | 0.05 | 3.3x | n/a (no benchmark)x |
| Asia | m60 | dlt_600 | bands_atrchan/break_ext#5 | fade | mkt | 20/150 | 174 | 67 | 0.0 | 18,560 | -885 | 842 | 18,603 | 1,804 | 10.3 | 3,783 | 14,820 | 10,081 | 20,883 | 21,933 | 0.05 | 3.1x | n/a (no benchmark)x |
| Asia | m60 | tik_4000 | barnative_profile/va_break#3 | fade | stpmkt | 25/150 | 343 | 67 | 0.6 | 49,820 | 2,990 | 1,660 | 45,170 | 4,504 | 10.0 | 9,545 | 35,625 | 21,112 | 45,280 | 43,569 | 0.05 | 5.4x | n/a (no benchmark)x |
| Asia | m60 | vol_6000 | levels_ob15/false_break_native#3 | with | mkt | 20/150 | 203 | 67 | 0.0 | 23,230 | 265 | 983 | 21,982 | 2,199 | 10.0 | 4,351 | 17,631 | 9,748 | 18,772 | 18,527 | 0.05 | 1.4x | n/a (no benchmark)x |
| Asia | m60 | tik_4000 | trend_supertrend/plain#8 | fade | mkt | 20/100 | 164 | 77 | 3.0 | 23,870 | -210 | 794 | 23,286 | 2,345 | 9.9 | 6,220 | 17,066 | 7,872 | 23,366 | 23,251 | 0.05 | 2.2x | n/a (no benchmark)x |

## 4.London London, exit bell: finalists by exact net / max DD (benchmark IR_LO07 R2 10/60 lim1pt (record-level) 6.4)

| session | exit | bar | trigger | ver | entry | T/S pt | fills | win % | full stops /100 | before slip $ | slippage $ | fees $ | NET $ | exact max DD $ | NET / DD | A $ | B $ | L6M $ | net 0 ms | net 500 ms | luck p | real / best of 20 shifts | ratio vs benchmark |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| London | bell | vol_450 | bands_keltner/break#2 | with | stpmkt | 4/100 | 152 | 98 | 0.0 | 13,930 | 3,350 | 736 | 9,844 | 745 | 13.2 | 5,284 | 4,560 | 1,353 | 10,375 | 3,349 | 0.05 | 2.5x | 2.1x |
| London | bell | tik_4000 | trend_ma_ema/price#7 | fade | stpmkt | 8/100 | 309 | 91 | 1.0 | 29,855 | 2,045 | 1,496 | 26,314 | 2,005 | 13.1 | 9,558 | 16,757 | 6,444 | 26,625 | 26,314 | 0.05 | 5.1x | 2.1x |
| London | bell | tik_4000 | trend_ma_ema/price#7 | fade | stplim2 | 8/100 | 300 | 91 | 1.0 | 27,640 | 965 | 1,452 | 25,223 | 2,005 | 12.6 | 9,092 | 16,131 | 6,289 | 25,844 | 25,223 | 0.05 | 5.2x | 2.0x |
| London | bell | vol_2500 | barnative_profile/va_break#0 | fade | stpmkt | 15/150 | 556 | 83 | 1.4 | 56,060 | 3,065 | 2,691 | 50,304 | 4,034 | 12.5 | 24,269 | 26,035 | 9,073 | 49,330 | 49,214 | 0.05 | 3.0x | 1.9x |
| London | bell | vol_2500 | barnative_profile/va_break#0 | fade | stpmkt | 15/100 | 556 | 82 | 3.8 | 53,750 | 3,100 | 2,691 | 47,959 | 3,943 | 12.2 | 23,984 | 23,975 | 9,258 | 46,985 | 46,869 | 0.05 | 5.0x | 1.9x |
| London | bell | vol_2500 | barnative_profile/va_break#0 | fade | stplim2 | 15/150 | 546 | 83 | 1.5 | 52,355 | 1,625 | 2,643 | 48,087 | 4,034 | 11.9 | 22,793 | 25,294 | 8,193 | 48,599 | 46,602 | 0.05 | 3.3x | 1.9x |
| London | bell | vol_2500 | barnative_profile/va_break#0 | fade | stpmkt | 20/100 | 540 | 78 | 4.8 | 65,360 | 3,105 | 2,614 | 59,641 | 5,111 | 11.7 | 29,182 | 30,459 | 11,078 | 59,623 | 58,181 | 0.05 | 12.1x | 1.8x |
| London | bell | vol_2500 | barnative_profile/va_break#0 | fade | stplim2 | 15/100 | 546 | 82 | 3.8 | 50,045 | 1,660 | 2,643 | 45,742 | 3,943 | 11.6 | 22,508 | 23,234 | 8,378 | 46,254 | 44,257 | 0.05 | 4.0x | 1.8x |
| London | bell | vol_2500 | barnative_profile/va_break#0 | fade | stplim2 | 20/100 | 530 | 78 | 4.7 | 63,510 | 1,660 | 2,565 | 59,285 | 5,111 | 11.6 | 27,746 | 31,539 | 9,898 | 60,707 | 57,284 | 0.05 | 9.3x | 1.8x |
| London | bell | tik_1500 | trend_ma_ema/cross_native#7 | fade | stpmkt | 4/150 | 439 | 95 | 0.0 | 23,655 | 2,235 | 2,125 | 19,295 | 1,715 | 11.3 | 7,724 | 11,571 | 4,278 | 20,175 | 18,850 | 0.05 | 1.6x | 1.8x |
| London | bell | tik_1500 | trend_ma_ema/cross#0 | with | mkt | 20/150 | 1054 | 74 | 2.1 | 79,690 | 2,715 | 5,101 | 71,874 | 6,413 | 11.2 | 19,388 | 52,486 | 25,106 | 75,684 | 66,308 | 0.05 | 2.3x | 1.8x |
| London | bell | dlt_200 | levels_ob15/break_native#5 | fade | stplim2 | 6/100 | 417 | 94 | 0.5 | 31,075 | 1,245 | 2,018 | 27,812 | 2,584 | 10.8 | 12,559 | 15,252 | 5,988 | 28,248 | 26,666 | 0.05 | 2.6x | 1.7x |

## 4.London London, exit m60: finalists by exact net / max DD (benchmark IR_LO07 R2 10/60 lim1pt (record-level; xmarket) 4.0)

| session | exit | bar | trigger | ver | entry | T/S pt | fills | win % | full stops /100 | before slip $ | slippage $ | fees $ | NET $ | exact max DD $ | NET / DD | A $ | B $ | L6M $ | net 0 ms | net 500 ms | luck p | real / best of 20 shifts | ratio vs benchmark |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| London | m60 | tik_4000 | trend_ma_ema/price#7 | fade | mkt | 8/100 | 375 | 85 | 0.5 | 30,085 | 2,010 | 1,815 | 26,260 | 2,005 | 13.1 | 6,078 | 20,182 | 7,160 | 26,415 | 26,290 | 0.05 | 5.2x | 3.3x |
| London | m60 | vol_2500 | barnative_profile/va_break#0 | fade | stplim2 | 15/100 | 558 | 76 | 1.4 | 53,615 | 1,875 | 2,701 | 49,039 | 3,781 | 13.0 | 20,355 | 28,684 | 8,173 | 46,941 | 47,343 | 0.05 | 4.2x | 3.2x |
| London | m60 | tik_4000 | trend_ma_ema/price#7 | fade | stpmkt | 8/150 | 309 | 87 | 0.0 | 26,835 | 2,110 | 1,496 | 23,229 | 1,795 | 12.9 | 7,043 | 16,187 | 6,524 | 22,900 | 23,179 | 0.05 | 4.2x | 3.2x |
| London | m60 | vol_2500 | barnative_profile/va_break#0 | fade | stpmkt | 15/100 | 569 | 76 | 1.4 | 54,975 | 3,390 | 2,754 | 48,831 | 3,781 | 12.9 | 21,771 | 27,060 | 6,308 | 47,927 | 47,456 | 0.05 | 4.9x | 3.2x |
| London | m60 | tik_4000 | trend_ma_ema/price#7 | fade | stplim2 | 8/150 | 300 | 87 | 0.0 | 24,755 | 1,030 | 1,452 | 22,273 | 1,795 | 12.4 | 6,582 | 15,691 | 6,369 | 22,254 | 22,218 | 0.05 | 4.4x | 3.1x |
| London | m60 | vol_450 | bands_keltner/break#2 | with | stpmkt | 4/100 | 152 | 96 | 0.0 | 12,580 | 3,330 | 736 | 8,514 | 720 | 11.8 | 3,954 | 4,560 | 1,353 | 8,085 | 3,034 | 0.05 | 3.4x | 3.0x |
| London | m60 | vol_2500 | barnative_profile/va_break#0 | fade | stplim2 | 15/150 | 558 | 76 | 0.5 | 56,125 | 1,830 | 2,701 | 51,594 | 4,483 | 11.5 | 21,890 | 29,704 | 8,548 | 49,451 | 49,828 | 0.05 | 5.2x | 2.9x |
| London | m60 | tik_4000 | trend_ma_ema/price#7 | fade | stpmkt | 8/100 | 309 | 87 | 0.3 | 26,625 | 2,110 | 1,496 | 23,019 | 2,005 | 11.5 | 7,043 | 15,977 | 6,314 | 22,690 | 22,969 | 0.05 | 4.3x | 2.9x |
| London | m60 | vol_2500 | barnative_profile/va_break#0 | fade | stpmkt | 15/150 | 569 | 76 | 0.5 | 57,485 | 3,345 | 2,754 | 51,386 | 4,483 | 11.5 | 23,306 | 28,080 | 6,683 | 50,437 | 49,941 | 0.05 | 5.0x | 2.9x |
| London | m60 | dlt_200 | levels_ob5/break_native#5 | fade | stpmkt | 20/150 | 803 | 66 | 0.4 | 70,925 | 6,750 | 3,887 | 60,288 | 5,349 | 11.3 | 23,349 | 36,940 | 8,497 | 59,800 | 62,658 | 0.05 | 3.7x | 2.8x |
| London | m60 | tik_4000 | trend_ma_ema/price#7 | fade | stplim2 | 8/100 | 300 | 87 | 0.3 | 24,545 | 1,030 | 1,452 | 22,063 | 2,005 | 11.0 | 6,582 | 15,481 | 6,159 | 22,044 | 22,008 | 0.05 | 4.5x | 2.8x |
| London | m60 | tik_4000 | trend_ma_ema/price#7 | fade | stpmkt | 10/150 | 309 | 83 | 0.0 | 27,965 | 2,140 | 1,496 | 24,329 | 2,211 | 11.0 | 5,413 | 18,917 | 8,684 | 24,035 | 24,289 | 0.05 | 4.3x | 2.8x |
