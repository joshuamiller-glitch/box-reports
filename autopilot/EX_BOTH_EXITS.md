# EX_BOTH_EXITS - non-fixed exits, shifted-null baskets, tape-to-exact gap, other sessions, for the both-sided knock-out cells (EX-OOS2, 2026-12-01 ~03:58Z)
Research and shadow only. Exact engine 1 lot per cell, fee 4.84 per trade, books MF1, 42 months 2023-04..2026-10 (2025-11 does not exist in any of these exact sets and is left out of the bare reference too, so every comparison is on the same 42 months). P0 = 2026-05-13..2026-11-14 (exact runs end 2026-10-30), P1 = 2025-11-13..2026-05-13, P2 = 2025-05-13..2025-11-13, P3 / P4 = the two periods before (read-only). Worst NQ quarters: Aug-Oct 2023, Jan-Mar 2025.

## 1. HEADLINES
1. Non-fixed exits do NOT improve the both-sided cells as a class. 80 exact cell-exit sets (10 cells x 8 exits, plus 2 inert identity sets): the median change in P0+P1+P2 net is NEGATIVE for every exit (-8k to -40k per cell); only 7 of 80 meet the strict test (P0, P1, P2 all still positive, return / max period DD up, P0+P1+P2 net >= 90% of the bare bracket, max period DD <= bare). Those 7 are in five cells: BOTH25 wrenko_10 (LT30), BOTH20 vol_500 (CH4), BOTH19 time_m_7 (LT50), BOTH10 tm15 (LT50, LT30), BOTH3 vsess_80 (CH4, LT50). The give-back lock after 30-50% of the target (LT30 / LT50) helps 4 of the 10 cells (25, 19, 10, 3); the chandelier trail CH4 helps 2 (20, 3); time stops T60 / T180, chandelier 2, bricks 3 and chandelier 3 + T180 improve none.
2. Where an exit helps it mostly cuts drawdown, not adds income: BOTH25 LT30 max period DD 9,971 vs 17,281 (-42%) for -3% P0..P2 net; BOTH10 tm15 LT30 DD 6,660 vs 9,562 (-30%) and net +10% (and P3+P4 +47%). Five of the 7 improvers also beat the bare bracket on return / DD in P3+P4 (read only) - against 12 of all 80 sets - so the signal is better than chance level but the sample is 7 and the recipes were tried on the same P0..P2 they are judged on.
3. PLATEAU: the cells sit on a broad but NOT flat plateau (table 1a): 6-13 of 32 e-family brackets (2-8 of 16 c-family) positive in all five periods; the immediate neighbours hold in all five in 1-5 of about 5 cases (tm15 5 of 5, tick_300 4 of 5, trend_20 1 of 3). The 120-point target is on the grid edge, so the target side is one-sided.
4. SHIFTED-NULL BASKET (cell-specific day-shift null, 21 shifts of +1..+21 days of the same 30 cells): 0 of 21 null baskets reach the real basket in fold B, L6M and L3M, for N = 5, 10 and 20, equal and inverse-DD lots (table 2). Resolution is 1/21 = 5%. The null is NOT worthless: null baskets earn in fold A (median +72k to +178k) and fold B (+36k to +131k) = the shifted signals still pick up part of the 2023-26 NQ drift; the real fold-B net is 4.7x to 8.8x the null median (N = 5 equal +280k vs +45k; N = 10 equal +598k vs +128k; N = 20 equal +1,153k vs +131k), and the null L3M median is negative (-12k to -31k) or near zero where the real basket earns +49k to +203k.
5. TAPE-TO-EXACT GAP: the engine takes fewer trades than the tape (25 / 55 / 236 skipped, net winners +11k / +6k / +20k) and its own exits (BookLock, UWTime) close 20-30% of the trades that both take, cutting the 120-point runners (table 3).
6. OTHER SESSIONS (item 4): both-sided tables for NY AM, London and NY PM built from EX-HF stats: KNOCKOUT_BOTH_SIDED_SESSIONS.md (counts below).

## 2. TABLE 1b: NON-FIXED EXITS ON THE EXACT ENGINE, 10 cells x 8 exits (bare fixed bracket = reference row)
Exits (all on top of the cell's own bracket unless stated): T60 / T180 = time stop 60 / 180 minutes after the signal (the event exit_ts, bracket kept); CH2 / CH4 = chandelier trail (ratchet only, stop = best price - k x ATR14 of the cell's own bar row, k = 2 / 4; initial stop and target kept); LT50 = give-back lock: once price has gone 50% of the way to the target, stop ratchets to best - 25% of the target distance; LT30 = once 30% of the way, stop at best - 20% of the target distance; BR3 = market exit after 3 consecutive adverse bars of the cell's row; CH3T180 = chandelier 3 plus time stop 180. Engine hook ex_inject (frozen code th_exiteng); IDENTITY: an inert recipe (chandelier 1e6) on BOTH3 and BOTH12 reproduces the bare sets trade for trade (2,948 trades, 0 mismatched entries / exits / P&L).

Summary per exit (cells = 10):

| recipe | cells read | cells that IMPROVE (strict: P0-P2 all positive, R/DD up, P0+P1+P2 net >= 90% of bare AND max period DD <= bare) | cells that keep P0-P2 all positive | median change in P0+P1+P2 net $ | median change in max period DD $ |
|---|---|---|---|---|---|
| T60 | 10 | 0 () | 4 | -22,268 | -761 |
| T180 | 10 | 0 () | 9 | -8,202 | 0 |
| CH2 | 10 | 0 () | 4 | -39,531 | -4,718 |
| CH4 | 10 | 2 (20,3) | 7 | -8,716 | -2,037 |
| LT50 | 10 | 3 (19,10,3) | 9 | -13,983 | -1,091 |
| LT30 | 10 | 2 (25,10) | 7 | -26,585 | -518 |
| BR3 | 10 | 0 () | 2 | -38,068 | -1,173 |
| CH3T180 | 10 | 0 () | 2 | -22,716 | -4,061 |


Strict improvers (all seven), with the read-only P3 + P4 and the worst quarters next to the bare bracket:

| BOTH # | row | recipe | P0+P1+P2 net: exit / bare | max period DD: exit / bare | R/DD exit / bare | P3+P4 net (read-only): exit / bare | P3+P4 DD: exit / bare | Q 2023-08..10: exit / bare | Q 2025-01..03: exit / bare | all 42 months net / DD: exit | bare |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 25 | wrenko_10 | LT30 | 75,318 / 77,897 | 9,971 / 17,281 | 7.6 / 4.5 | 39,594 / 42,051 | 7,048 / 9,888 | 2,121 / 3,981 | 9,166 / 8,305 | 126,339 / 9,971 | 137,550 / 17,281 |
| 20 | vol_500 | CH4 | 81,463 / 72,703 | 11,301 / 13,081 | 7.2 / 5.6 | 23,029 / 24,884 | 9,173 / 9,220 | 506 / 981 | 563 / 3,743 | 104,351 / 11,301 | 103,745 / 13,081 |
| 19 | time_m_7 | LT50 | 66,075 / 66,342 | 12,245 / 12,370 | 5.4 / 5.4 | 20,065 / 18,870 | 7,736 / 7,122 | 1,337 / 1,267 | 2,885 / 4,975 | 93,109 / 12,245 | 92,130 / 12,370 |
| 10 | tm15 | LT50 | 46,523 / 44,061 | 8,782 / 9,562 | 5.3 / 4.6 | 15,086 / 16,464 | 9,050 / 10,816 | 2,789 / 3,589 | 3,701 / 8,591 | 70,159 / 9,050 | 70,020 / 10,816 |
| 10 | tm15 | LT30 | 48,348 / 44,061 | 6,660 / 9,562 | 7.3 / 4.6 | 24,191 / 16,464 | 9,289 / 10,816 | 1,664 / 3,589 | 7,166 / 8,591 | 82,015 / 9,289 | 70,020 / 10,816 |
| 3 | vsess_80 | CH4 | 53,191 / 48,149 | 12,509 / 14,755 | 4.3 / 3.3 | 13,675 / 15,169 | 10,489 / 12,878 | -1,507 / 4,148 | 1,829 / 1,143 | 66,952 / 12,509 | 82,079 / 14,755 |
| 3 | vsess_80 | LT50 | 48,518 / 48,149 | 12,593 / 14,755 | 3.9 / 3.3 | 17,357 / 15,169 | 13,733 / 12,878 | 4,063 / 4,148 | 1,565 / 1,143 | 83,271 / 13,845 | 82,079 / 14,755 |


Best exit per cell on all 42 months return / max DD (the bare bracket is the reference):

| BOTH # | row | bare all-42-month net / max DD / R/DD | best recipe on all-42-month R/DD | its net / max DD / R/DD | P0..P2 all positive | strict improver |
|---|---|---|---|---|---|---|
| 25 | wrenko_10 | 137,550 / 17,281 / 8.0 | LT30 | 126,339 / 9,971 / 12.7 | yes | yes |
| 12 | tick_300 | 66,008 / 5,771 / 11.4 | CH4 | 52,688 / 5,202 / 10.1 | yes | no |
| 4 | dchg_10 | 53,790 / 6,896 / 7.8 | BR3 | 53,790 / 6,896 / 7.8 | yes | no |
| 20 | vol_500 | 103,745 / 13,081 / 7.9 | CH4 | 104,351 / 11,301 / 9.2 | yes | yes |
| 19 | time_m_7 | 92,130 / 12,370 / 7.4 | LT50 | 93,109 / 12,245 / 7.6 | yes | yes |
| 10 | tm15 | 70,020 / 10,816 / 6.5 | LT30 | 82,015 / 9,289 / 8.8 | yes | yes |
| 8 | tm30 | 155,199 / 17,796 / 8.7 | LT30 | 104,948 / 12,370 / 8.5 | yes | no |
| 3 | vsess_80 | 82,079 / 14,755 / 5.6 | LT50 | 83,271 / 13,845 / 6.0 | yes | yes |
| 17 | vsess_600 | 133,902 / 28,143 / 4.8 | LT30 | 81,883 / 18,996 / 4.3 | yes | no |
| 27 | trend_20 | 27,995 / 13,022 / 2.1 | CH4 | 30,938 / 9,343 / 3.3 | no | no |


### Per-cell tables (bare row first; verdict is against the bare bracket on the same months)
#### BOTH25 wrenko_10 | levels_vwap_bands_break_native_55298_both_WITH | ema100+B_supertrend | e_t120_s60_T0_cd5

| variant | months | P0 net / DD | P1 net / DD | P2 net / DD | P0+P1+P2 net | max period DD | R/DD | P3 net | P4 net | Q 2023-08..10 | Q 2025-01..03 | P0-P2 all > 0 | verdict vs bare |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BARE fixed (reference) | 42 | 29,018 / 14,340 | 26,115 / 17,281 | 22,764 / 7,112 | 77,897 | 17,281 | 4.5 | 20,633 | 21,418 | 3,981 | 8,305 | yes | reference |
| T60 | 42 | 1,965 / 24,784 | 18,566 / 12,461 | 2,719 / 5,160 | 23,250 | 24,784 | 0.9 | 17,003 | 6,788 | -2,064 | 8,540 | yes | worse |
| T180 | 42 | 23,948 / 16,860 | 20,230 / 18,367 | 20,439 / 7,257 | 64,617 | 18,367 | 3.5 | 13,728 | 11,943 | -2,009 | 4,510 | yes | worse |
| CH2 | 42 | 6,672 / 11,649 | 17,738 / 4,260 | 525 / 3,333 | 24,935 | 11,649 | 2.1 | 13,271 | -2,606 | 1,616 | 4,216 | yes | worse |
| CH4 | 42 | 34,117 / 9,839 | 32,768 / 6,321 | 2,625 / 6,262 | 69,509 | 9,839 | 7.1 | 9,791 | 11,164 | -1,029 | 6,561 | yes | no gain |
| LT50 | 42 | 9,755 / 20,459 | 36,731 / 13,342 | 23,559 / 6,402 | 70,045 | 20,459 | 3.4 | 22,326 | 26,488 | 1,786 | 14,596 | yes | worse |
| LT30 | 42 | 24,747 / 8,145 | 32,662 / 9,971 | 17,909 / 4,592 | 75,318 | 9,971 | 7.6 | 17,680 | 21,914 | 2,121 | 9,166 | yes | IMPROVES |
| BR3 | 42 | 4,477 / 12,185 | 13,743 / 4,237 | -5,245 / 5,654 | 12,974 | 12,185 | 1.1 | 2,691 | -36 | -974 | -1,244 | no | loses a P0-P2 positive |
| CH3T180 | 42 | 29,767 / 9,309 | 20,838 / 3,566 | -2,405 / 4,579 | 48,199 | 9,309 | 5.2 | 13,256 | 3,054 | -1,079 | 4,691 | no | loses a P0-P2 positive |

#### BOTH12 tick_300 | bands_vwap_break_native_35136_both_WITH | ema500+vr800_1.5+B_psar | c_t12_s60_cd1

| variant | months | P0 net / DD | P1 net / DD | P2 net / DD | P0+P1+P2 net | max period DD | R/DD | P3 net | P4 net | Q 2023-08..10 | Q 2025-01..03 | P0-P2 all > 0 | verdict vs bare |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BARE fixed (reference) | 42 | 13,295 / 5,213 | 14,145 / 5,647 | 9,944 / 5,771 | 37,384 | 5,771 | 6.5 | 13,982 | 5,985 | 7,018 | 7,339 | yes | reference |
| T60 | 42 | 13,565 / 5,875 | 16,480 / 2,812 | -781 / 5,062 | 29,264 | 5,875 | 5.0 | 6,857 | 2,905 | 1,583 | 4,694 | no | loses a P0-P2 positive |
| T180 | 42 | 12,560 / 5,230 | 14,375 / 5,647 | 5,399 / 7,457 | 32,334 | 7,457 | 4.3 | 10,712 | 6,660 | 6,283 | 5,834 | yes | worse |
| CH2 | 42 | 10,810 / 3,775 | 10,725 / 2,897 | -361 / 4,253 | 21,174 | 4,253 | 5.0 | 1,848 | 2,835 | 43 | 1,539 | no | loses a P0-P2 positive |
| CH4 | 42 | 10,690 / 4,753 | 12,025 / 5,202 | 2,344 / 5,162 | 25,059 | 5,202 | 4.8 | 14,052 | 7,600 | 7,613 | 7,724 | yes | worse |
| LT50 | 42 | 3,224 / 4,756 | 4,945 / 4,890 | 10,174 / 2,230 | 18,344 | 4,890 | 3.8 | 7,723 | 2,610 | 4,618 | 4,089 | yes | worse |
| LT30 | 42 | 8,714 / 3,729 | -1,590 / 5,018 | 5,289 / 1,986 | 12,413 | 5,018 | 2.5 | 2,503 | -2,160 | 2,778 | 1,499 | no | loses a P0-P2 positive |
| BR3 | 42 | 8,035 / 6,564 | 9,395 / 3,759 | -2,646 / 4,648 | 14,784 | 6,564 | 2.3 | 3,167 | 4,190 | -82 | 1,794 | no | loses a P0-P2 positive |
| CH3T180 | 42 | 11,890 / 4,465 | 12,830 / 3,756 | 1,084 / 3,516 | 25,804 | 4,465 | 5.8 | 8,557 | 4,975 | 1,818 | 4,364 | yes | worse |

#### BOTH4 dchg_10 | levels_stack_reject_96666_both_INV | ema500+vr800_1+B_supertrend | c_t12_s60_cd1

| variant | months | P0 net / DD | P1 net / DD | P2 net / DD | P0+P1+P2 net | max period DD | R/DD | P3 net | P4 net | Q 2023-08..10 | Q 2025-01..03 | P0-P2 all > 0 | verdict vs bare |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BARE fixed (reference) | 42 | 13,977 / 3,384 | 7,018 / 6,896 | 11,987 / 4,347 | 32,983 | 6,896 | 4.8 | 5,238 | 8,389 | 779 | 2,840 | yes | reference |
| T60 | 42 | 12,562 / 2,964 | 6,744 / 4,948 | 7,583 / 2,877 | 26,889 | 4,948 | 5.4 | 523 | 3,419 | -716 | -1,035 | yes | no gain |
| T180 | 42 | 13,382 / 3,384 | 5,958 / 7,209 | 10,367 / 4,477 | 29,708 | 7,209 | 4.1 | 4,793 | 7,384 | -1,041 | 1,280 | yes | worse |
| CH2 | 42 | 8,902 / 2,584 | 2,379 / 2,026 | 1,378 / 2,834 | 12,659 | 2,834 | 4.5 | -3,122 | 2,679 | 1,664 | -2,540 | yes | worse |
| CH4 | 42 | 14,247 / 1,968 | 4,189 / 2,662 | 5,502 / 2,235 | 23,939 | 2,662 | 9.0 | -2,722 | 6,934 | 2,229 | -3,785 | yes | no gain |
| LT50 | 42 | 7,928 / 2,652 | 6,349 / 2,963 | 848 / 4,528 | 15,125 | 4,528 | 3.3 | 2,733 | -1,086 | 1,144 | 2,330 | yes | worse |
| LT30 | 42 | 4,597 / 2,527 | -2,861 / 4,453 | -3,962 / 6,611 | -2,226 | 6,611 | -0.3 | -582 | -1,166 | 639 | -1,290 | no | loses a P0-P2 positive |
| BR3 | 42 | 13,977 / 3,384 | 7,018 / 6,896 | 11,987 / 4,347 | 32,983 | 6,896 | 4.8 | 5,238 | 8,389 | 779 | 2,840 | yes | no gain |
| CH3T180 | 42 | 12,097 / 3,392 | -141 / 3,927 | 5,548 / 3,335 | 17,504 | 3,927 | 4.5 | -5,547 | 5,014 | 1,989 | -5,575 | no | loses a P0-P2 positive |

#### BOTH20 vol_500 | barnative_avwap_break_39044_both_WITH | B_supertrend&B_adx_di | e_t120_s30_T0_cd5

| variant | months | P0 net / DD | P1 net / DD | P2 net / DD | P0+P1+P2 net | max period DD | R/DD | P3 net | P4 net | Q 2023-08..10 | Q 2025-01..03 | P0-P2 all > 0 | verdict vs bare |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BARE fixed (reference) | 42 | 35,861 / 11,255 | 26,532 / 13,081 | 10,310 / 8,240 | 72,703 | 13,081 | 5.6 | 17,321 | 7,564 | 981 | 3,743 | yes | reference |
| T60 | 42 | 20,137 / 11,794 | 9,913 / 9,071 | -12,300 / 13,074 | 17,750 | 13,074 | 1.4 | 9,916 | -986 | -2,859 | 4,608 | no | loses a P0-P2 positive |
| T180 | 42 | 36,721 / 12,308 | 24,732 / 13,226 | 1,530 / 10,560 | 62,983 | 13,226 | 4.8 | 15,051 | 7,634 | -1,249 | 4,248 | yes | worse |
| CH2 | 42 | 12,749 / 13,254 | 7,348 / 8,660 | -465 / 5,301 | 19,632 | 13,254 | 1.5 | 12,942 | 1,444 | -3,879 | 8,398 | no | loses a P0-P2 positive |
| CH4 | 42 | 39,521 / 11,228 | 28,752 / 11,301 | 13,190 / 6,070 | 81,463 | 11,301 | 7.2 | 13,281 | 9,749 | 506 | 563 | yes | IMPROVES |
| LT50 | 42 | 18,058 / 11,779 | 26,858 / 10,581 | 9,700 / 9,340 | 54,617 | 11,779 | 4.6 | 16,487 | 4,834 | 581 | 4,318 | yes | worse |
| LT30 | 42 | 3,410 / 13,494 | 22,948 / 7,433 | 4,255 / 13,475 | 30,614 | 13,494 | 2.3 | 13,903 | 5,179 | 181 | 1,818 | yes | worse |
| BR3 | 42 | 17,622 / 12,988 | 17,332 / 7,081 | -245 / 5,621 | 34,710 | 12,988 | 2.7 | 6,081 | 6,144 | -4,634 | -227 | no | loses a P0-P2 positive |
| CH3T180 | 42 | 29,032 / 11,163 | 22,902 / 9,251 | -6,295 / 8,752 | 45,639 | 11,163 | 4.1 | 11,326 | 8,199 | -2,734 | 2,283 | no | loses a P0-P2 positive |

#### BOTH19 time_m_7 | barnative_delta_run_19764_both_WITH | bare | e_t120_s30_T0_cd5

| variant | months | P0 net / DD | P1 net / DD | P2 net / DD | P0+P1+P2 net | max period DD | R/DD | P3 net | P4 net | Q 2023-08..10 | Q 2025-01..03 | P0-P2 all > 0 | verdict vs bare |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BARE fixed (reference) | 42 | 24,439 / 12,370 | 21,708 / 4,809 | 20,195 / 4,368 | 66,342 | 12,370 | 5.4 | 5,704 | 13,166 | 1,267 | 4,975 | yes | reference |
| T60 | 42 | 20,580 / 10,855 | 24,608 / 3,319 | 2,570 / 6,464 | 47,758 | 10,855 | 4.4 | -2,041 | 9,146 | -1,718 | 1,015 | yes | worse |
| T180 | 42 | 24,914 / 12,370 | 19,958 / 4,809 | 14,310 / 3,927 | 59,182 | 12,370 | 4.8 | 3,934 | 11,456 | 1,967 | 4,755 | yes | worse |
| CH2 | 42 | 15,704 / 11,174 | 20,308 / 3,714 | 4,815 / 5,910 | 40,827 | 11,174 | 3.7 | -2,411 | 13,411 | -2,683 | -650 | yes | worse |
| CH4 | 42 | 25,154 / 12,370 | 20,383 / 4,809 | 19,685 / 3,698 | 65,222 | 12,370 | 5.3 | 4,569 | 15,261 | 2,097 | 3,670 | yes | worse |
| LT50 | 42 | 26,065 / 12,245 | 20,519 / 4,809 | 19,490 / 4,623 | 66,075 | 12,245 | 5.4 | 3,974 | 16,091 | 1,337 | 2,885 | yes | IMPROVES |
| LT30 | 42 | 21,971 / 12,355 | 17,839 / 3,910 | 16,185 / 3,575 | 55,995 | 12,355 | 4.5 | -1,896 | 10,771 | 52 | -2,560 | yes | worse |
| BR3 | 42 | 23,274 / 11,980 | 22,158 / 4,664 | 7,000 / 2,990 | 52,432 | 11,980 | 4.4 | 1,359 | 9,061 | 3,097 | 4,930 | yes | worse |
| CH3T180 | 42 | 26,629 / 12,130 | 19,343 / 4,809 | 12,175 / 3,732 | 58,147 | 12,130 | 4.8 | 6,659 | 11,566 | 1,102 | 6,695 | yes | worse |

#### BOTH10 tm15 | levels_book_walls_loose_break_native_25839_both_INV | vwap+ema200+vr800_1.5+B_adx_di | e_t120_s30_T0_cd5

| variant | months | P0 net / DD | P1 net / DD | P2 net / DD | P0+P1+P2 net | max period DD | R/DD | P3 net | P4 net | Q 2023-08..10 | Q 2025-01..03 | P0-P2 all > 0 | verdict vs bare |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BARE fixed (reference) | 42 | 12,929 / 6,702 | 19,187 / 9,562 | 11,944 / 5,746 | 44,061 | 9,562 | 4.6 | 10,591 | 5,873 | 3,589 | 8,591 | yes | reference |
| T60 | 42 | 17,540 / 5,802 | 3,932 / 10,446 | 99 / 4,185 | 21,572 | 10,446 | 2.1 | -2,788 | 1,033 | -2,591 | 206 | yes | worse |
| T180 | 42 | 8,359 / 6,702 | 18,527 / 9,141 | 10,829 / 4,608 | 37,716 | 9,141 | 4.1 | 476 | 5,408 | 1,524 | -44 | yes | worse |
| CH2 | 42 | 292 / 2,068 | -2,558 / 2,761 | -1,531 / 3,064 | -3,796 | 3,064 | -1.2 | -3,023 | -3,451 | -1,371 | -2,553 | no | loses a P0-P2 positive |
| CH4 | 42 | 6,917 / 1,722 | -3,218 / 5,931 | -631 / 2,994 | 3,069 | 5,931 | 0.5 | -5,838 | -646 | -501 | -3,068 | no | loses a P0-P2 positive |
| LT50 | 42 | 20,311 / 6,722 | 14,917 / 8,782 | 11,294 / 5,892 | 46,523 | 8,782 | 5.3 | 7,007 | 8,079 | 2,789 | 3,701 | yes | IMPROVES |
| LT30 | 42 | 19,817 / 3,342 | 17,937 / 6,377 | 10,594 / 6,660 | 48,348 | 6,660 | 7.3 | 14,482 | 9,709 | 1,664 | 7,166 | yes | IMPROVES |
| BR3 | 42 | -903 / 4,107 | -4,203 / 5,171 | -3,601 / 4,484 | -8,706 | 5,171 | -1.7 | -7,393 | -3,966 | -1,666 | -3,958 | no | loses a P0-P2 positive |
| CH3T180 | 42 | 6,122 / 1,387 | -3,938 / 5,169 | -1,686 / 3,134 | 499 | 5,169 | 0.1 | -3,903 | -1,921 | -1,231 | -2,248 | no | loses a P0-P2 positive |

#### BOTH8 tm30 | bands_vwap_break_55586_both_WITH | ema100+vr800_1+B_macd | e_t120_s60_T0_cd5

| variant | months | P0 net / DD | P1 net / DD | P2 net / DD | P0+P1+P2 net | max period DD | R/DD | P3 net | P4 net | Q 2023-08..10 | Q 2025-01..03 | P0-P2 all > 0 | verdict vs bare |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BARE fixed (reference) | 42 | 34,783 / 11,251 | 38,384 / 9,187 | 17,998 / 9,751 | 91,166 | 11,251 | 8.1 | 5,320 | 30,131 | 321 | 5,579 | yes | reference |
| T60 | 42 | -6,780 / 18,801 | 21,689 / 6,316 | 3,069 / 5,545 | 17,978 | 18,801 | 1.0 | -12,455 | 7,132 | -784 | -3,446 | no | loses a P0-P2 positive |
| T180 | 42 | 20,819 / 11,251 | 37,624 / 10,308 | 3,743 / 9,350 | 62,186 | 11,251 | 5.5 | -1,565 | 15,287 | 851 | -1,681 | yes | worse |
| CH2 | 42 | 906 / 5,031 | -535 / 3,520 | -2,401 / 3,679 | -2,030 | 5,031 | -0.4 | -4,040 | -4,058 | -864 | -2,181 | no | loses a P0-P2 positive |
| CH4 | 42 | 3,686 / 9,423 | 2,570 / 4,750 | 1,524 / 2,511 | 7,779 | 9,423 | 0.8 | -9,285 | -918 | -2,619 | -2,811 | yes | worse |
| LT50 | 42 | 31,720 / 12,501 | 31,260 / 9,202 | 16,613 / 9,651 | 79,593 | 12,501 | 6.4 | 9,330 | 25,427 | -1,474 | 10,209 | yes | worse |
| LT30 | 42 | 10,021 / 10,579 | 31,065 / 6,503 | 8,228 / 12,312 | 49,314 | 12,312 | 4.0 | 11,005 | 21,292 | -1,214 | 7,529 | yes | worse |
| BR3 | 42 | -4,224 / 9,295 | 1,330 / 4,381 | -3,126 / 6,076 | -6,021 | 9,295 | -0.6 | -13,390 | -6,328 | -1,864 | -4,251 | no | loses a P0-P2 positive |
| CH3T180 | 42 | 6,936 / 5,313 | -200 / 3,927 | 164 / 2,306 | 6,899 | 5,313 | 1.3 | -8,860 | -3,343 | -1,964 | -3,016 | no | loses a P0-P2 positive |

#### BOTH3 vsess_80 | trend_libstack_ema_hold_86224_both_WITH | vr100_1.2+B_supertrend | e_t120_s30_T0_cd5

| variant | months | P0 net / DD | P1 net / DD | P2 net / DD | P0+P1+P2 net | max period DD | R/DD | P3 net | P4 net | Q 2023-08..10 | Q 2025-01..03 | P0-P2 all > 0 | verdict vs bare |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BARE fixed (reference) | 42 | 14,765 / 10,993 | 29,028 / 13,190 | 4,356 / 14,755 | 48,149 | 14,755 | 3.3 | 10,751 | 4,418 | 4,148 | 1,143 | yes | reference |
| T60 | 42 | 9,736 / 7,988 | 17,644 / 9,963 | -1,279 / 9,343 | 26,101 | 9,963 | 2.6 | 5,776 | -6,646 | -652 | -381 | no | loses a P0-P2 positive |
| T180 | 42 | 9,285 / 11,028 | 27,773 / 13,585 | 1,846 / 9,945 | 38,904 | 13,585 | 2.9 | 4,766 | -3,637 | 2,543 | -1,167 | yes | worse |
| CH2 | 42 | 7,981 / 9,182 | 7,706 / 9,382 | 1,257 / 3,657 | 16,944 | 9,382 | 1.8 | 2,662 | -4,736 | -562 | 1,675 | yes | worse |
| CH4 | 42 | 15,935 / 10,263 | 29,100 / 12,509 | 8,156 / 9,964 | 53,191 | 12,509 | 4.3 | 9,441 | 4,234 | -1,507 | 1,829 | yes | IMPROVES |
| LT50 | 42 | 17,612 / 5,978 | 23,880 / 12,593 | 7,027 / 11,775 | 48,518 | 12,593 | 3.9 | 8,853 | 8,504 | 4,063 | 1,565 | yes | IMPROVES |
| LT30 | 42 | 12,057 / 5,632 | 22,260 / 9,848 | 1,612 / 10,673 | 35,929 | 10,673 | 3.4 | 6,634 | 494 | 2,453 | 1,630 | yes | no gain |
| BR3 | 42 | 8,876 / 9,148 | 1,235 / 14,557 | -104 / 7,698 | 10,007 | 14,557 | 0.7 | 4,241 | -9,886 | -2,392 | 699 | no | loses a P0-P2 positive |
| CH3T180 | 42 | 8,761 / 10,364 | 22,395 / 10,481 | -1,374 / 6,243 | 29,782 | 10,481 | 2.8 | 5,176 | -8,996 | -167 | -606 | no | loses a P0-P2 positive |

#### BOTH17 vsess_600 | structure_inside_inside_5553_both_WITH | ema500 | e_t120_s60_T0_cd5

| variant | months | P0 net / DD | P1 net / DD | P2 net / DD | P0+P1+P2 net | max period DD | R/DD | P3 net | P4 net | Q 2023-08..10 | Q 2025-01..03 | P0-P2 all > 0 | verdict vs bare |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BARE fixed (reference) | 42 | 44,844 / 15,623 | 33,736 / 17,834 | 18,803 / 4,909 | 97,384 | 17,834 | 5.5 | 17,180 | 659 | 3,627 | 4,197 | yes | reference |
| T60 | 42 | 27,416 / 13,703 | 20,148 / 13,915 | -2,965 / 8,789 | 44,599 | 13,915 | 3.2 | -6,140 | -10,234 | -2,808 | -4,413 | no | loses a P0-P2 positive |
| T180 | 42 | 45,070 / 14,973 | 33,277 / 17,697 | 3,524 / 9,656 | 81,870 | 17,697 | 4.6 | 7,305 | 5,035 | -2,673 | 2,732 | yes | worse |
| CH2 | 42 | 11,108 / 5,907 | 6,241 / 3,759 | -4,170 / 5,280 | 13,179 | 5,907 | 2.2 | 2,743 | -4,704 | 352 | 6,517 | no | loses a P0-P2 positive |
| CH4 | 42 | 27,163 / 8,687 | 3,751 / 9,355 | -1,680 / 5,225 | 29,234 | 9,355 | 3.1 | 12 | -1,494 | 1,542 | 3,877 | no | loses a P0-P2 positive |
| LT50 | 42 | 35,432 / 11,857 | 28,670 / 13,261 | 16,889 / 7,759 | 80,991 | 13,261 | 6.1 | -5,774 | 2,560 | 2,812 | -7,468 | yes | no gain |
| LT30 | 42 | 25,592 / 8,404 | 20,715 / 12,158 | 14,819 / 9,136 | 61,127 | 12,158 | 5.0 | 7,097 | 165 | 2,077 | -2,288 | yes | worse |
| BR3 | 42 | 4,732 / 5,240 | -904 / 7,338 | -9,520 / 10,394 | -5,691 | 10,394 | -0.5 | -5,952 | -10,109 | -443 | 4,197 | no | loses a P0-P2 positive |
| CH3T180 | 42 | 11,398 / 7,753 | 4,046 / 5,580 | -1,585 / 6,957 | 13,859 | 7,753 | 1.8 | 1,102 | -5,179 | 1,737 | 5,097 | no | loses a P0-P2 positive |

#### BOTH27 trend_20 | barnative_delta_run_19764_both_WITH | ema100+B_ma_ema | c_t12_s150_cd1

| variant | months | P0 net / DD | P1 net / DD | P2 net / DD | P0+P1+P2 net | max period DD | R/DD | P3 net | P4 net | Q 2023-08..10 | Q 2025-01..03 | P0-P2 all > 0 | verdict vs bare |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BARE fixed (reference) | 42 | 10,289 / 9,902 | 17,436 / 6,729 | -1,107 / 6,424 | 26,618 | 9,902 | 2.7 | 2,525 | 2,890 | -195 | -4,793 | no | reference |
| T60 | 42 | 14,474 / 5,119 | 6,507 / 5,083 | -1,811 / 3,694 | 19,169 | 5,119 | 3.7 | -5,770 | -2,450 | -3,140 | -5,153 | no | loses a P0-P2 positive |
| T180 | 42 | 10,409 / 9,782 | 12,636 / 8,184 | -1,361 / 5,413 | 21,683 | 9,782 | 2.2 | 3,480 | 350 | -1,330 | -1,298 | no | loses a P0-P2 positive |
| CH2 | 42 | 9,644 / 3,612 | -1,158 / 10,186 | -3,161 / 5,885 | 5,325 | 10,186 | 0.5 | -8,050 | 1,461 | -2,825 | -5,627 | no | loses a P0-P2 positive |
| CH4 | 42 | 14,829 / 6,982 | 13,577 / 6,308 | -2,526 / 8,317 | 25,880 | 8,317 | 3.1 | 1,005 | 8,596 | -1,755 | -1,897 | no | loses a P0-P2 positive |
| LT50 | 42 | -3,137 / 6,191 | 1,061 / 7,905 | -661 / 3,952 | -2,736 | 7,905 | -0.3 | 2,146 | -2,460 | -445 | -1,582 | no | loses a P0-P2 positive |
| LT30 | 42 | -1,807 / 5,603 | -953 / 10,546 | 1,179 / 3,170 | -1,581 | 10,546 | -0.1 | -8,525 | -1,694 | -760 | -6,257 | no | loses a P0-P2 positive |
| BR3 | 42 | 10,204 / 4,766 | 7,432 / 5,141 | -6,256 / 6,582 | 11,380 | 6,582 | 1.7 | -10,415 | 1,191 | -2,635 | -7,852 | no | loses a P0-P2 positive |
| CH3T180 | 42 | 16,269 / 4,611 | 8,297 / 5,248 | -4,936 / 6,054 | 19,630 | 6,054 | 3.2 | -6,550 | 2,576 | -2,565 | -6,527 | no | loses a P0-P2 positive |


## 3. TABLE 2: SHIFTED-NULL BASKET (cell-specific day shift, tape, 1 lot, fee in)
Real basket = the first N of the 20 distinct bar rows ranked on fold-A return / DD (ranking of EX_BOTH30_BASKETS.txt: BOTH12, 25, 19, 4, 8, 10, 20, 3, 13, 2, 17, 28, 1, 11, 9, 14, 24, 30, 5, 27). Null basket k = the same N cells with the signals shifted by +k calendar days (k = 1..21), same lots as the real basket (inverse-DD lots use the REAL fold-A drawdown; not re-fitted on the null). Fold A* = 2023-04..2025-09 (the selection window: not a test, shown for the null level), fold B = 2025-10..2026-11-13, L6M = 2026-05-13.., L3M = 2026-08-13...

| N | lots | real net fold A* / fold B / L6M / L3M tape $ | null median fold A* / fold B / L6M / L3M | share of null baskets >= real: fold A* / fold B / L6M / L3M | share on fold-B net per weekly DD | null baskets |
|---|---|---|---|---|---|---|
| 5 | equal | +268027 / +279973 / +137430 / +58177 | +118555 / +44873 / +3453 / -18225 | 0% / 0% / 0% / 0% | 0% | 21 |
| 5 | invDD | +228943 / +238002 / +117185 / +49343 | +72222 / +35959 / +2496 / -11971 | 0% / 0% / 0% / 0% | 0% | 21 |
| 10 | equal | +494670 / +597505 / +288980 / +109759 | +168096 / +128309 / +35135 / -11944 | 0% / 0% / 0% / 0% | 0% | 21 |
| 10 | invDD | +455852 / +539379 / +262207 / +103240 | +135383 / +114162 / +39532 / -1671 | 0% / 0% / 0% / 0% | 0% | 21 |
| 20 | equal | +708187 / +1152870 / +551354 / +202869 | +177642 / +131279 / -622 / -30662 | 0% / 0% / 0% / 0% | 0% | 21 |
| 20 | invDD | +689719 / +1032176 / +495662 / +190390 | +165165 / +124694 / +21880 / -10234 | 0% / 0% / 0% / 0% | 0% | 21 |

Drawdowns (fold B max DD / weekly DD): real vs null median: N=5 equal 39.7k / 33.7k vs 48.7k / 45.1k; N=5 inverse-DD 20.5k / 16.0k vs 38.8k / 33.1k; N=10 equal 75.2k / 61.4k vs 85.8k / 70.1k; N=10 inverse 51.9k / 39.7k vs 69.8k / 58.6k; N=20 equal 108.5k / 78.2k vs 162.8k / 147.5k; N=20 inverse 73.1k / 46.5k vs 133.8k / 111.2k. The earlier population-shifted null (bar shift, 8-11 distinct passers, N = 5 and 10 only) is in KNOCKOUT_BOTH_SIDED_ASIA.md.

## 4. TABLE 3: TAPE-TO-EXACT GAP (BOTH6 tick_300, BOTH13 renko_40, BOTH30 tm45; P0 to 2026-10-30)
### Tape-to-exact gap (item 3, carried from KNOCKOUT_BOTH_SIDED_ASIA.md; not re-run) on BOTH6 (tick_300), BOTH13 (renko_40), BOTH30 (tm45), P0 up to 2026-10-30 (EX-OOS 2026-12-01)
| cell | exact n / net | tape n / net (same dates) | matched trades (same entry within 10 s, same side) | tape trades NOT taken by the engine | exact on the matched vs tape on the matched |
|---|---|---|---|---|---|
| BOTH6 tick_300 | 228 / $16.6k | 249 / $29.1k | 224 | 25 trades, +$11.4k | $16.0k vs $17.7k |
| BOTH13 renko_40 | 202 / -$4.7k | 257 / +$16.2k | 202 | 55 trades, +$6.1k | -$4.7k vs +$10.1k |
| BOTH30 tm45 | 338 / $3.2k | 574 / $31.8k | 338 | 236 trades, +$20.4k | $3.2k vs $11.4k |
Why exact P0 is lower: (1) the 2-week shorter P0 is NOT the reason (tape 10-31..11-13 adds only +$0.5k to +$5.3k); (2) the bar row and the signals are the same (every exact trade matches a tape trade); (3) the exact engine TAKES FEWER TRADES: it skips tape signals that the tape estimator takes (engine gates / position state: 25, 55 and 236 trades), and those skipped trades are net winners (+$11k, +$6k, +$20k); (4) on the trades both take, the exact engine closes 20-30% of them early with its own exits (BookLock 31 / 45 / 77 trades, UWTime 27 / 8 / 10): for the 120-point runner brackets these cut the runners the tape lets run to the target (matched pairs differ by more than $40 in 31-39% of cases; BOTH13 matched net -$4.7k exact vs +$10.1k tape); (5) fills (slippage) are a minor part. So the P0 tape edge of these larger-target cells depends on letting runners run, and the live-engine exits (BookLock / UWTime) remove part of it.

## 5. TABLE 4: PLATEAU
### Plateau (item 1a, carried from KNOCKOUT_BOTH_SIDED_ASIA.md, EX-OOS earlier today; not re-run) for the best 10 both-sided cells (tape, 1 lot, fee in; EX-OOS 2026-12-01; the full family grid of each cell's base + filter set run through hf_bulk2: e family 32 brackets = targets 20/40/60/120 x stops 15/30/60/120 x time exit 0/60 min; c family 16 = targets 4/6/8/12 x stops 40/60/100/150)
'all five' = net > 0 in P0..P4; 'P0-P2' = net > 0 in P0, P1, P2. Neighbours = one grid step in target and in stop (up to 8, here those on the grid with the same time exit).

| BOTH # | row | cell | family brackets | positive all five | positive P0-P2 | neighbours | neighbours all five | neighbours P0-P2 | centre all five | median neighbour net P0 / P3 / P4 $ |
|---|---|---|---|---|---|---|---|---|---|---|
| 25 | wrenko_10 | e_t120_s60_T0_cd5 | 32 | 11 | 12 | 5 | 3 | 3 | yes | 14,079 / 21,170 / 18,676 |
| 12 | tick_300 | c_t12_s60_cd1 | 16 | 6 | 6 | 5 | 4 | 4 | yes | 2,323 / 9,707 / 3,981 |
| 4 | dchg_10 | c_t12_s60_cd1 | 16 | 8 | 10 | 5 | 3 | 5 | yes | 13,282 / 2,737 / 1,994 |
| 20 | vol_500 | e_t120_s30_T0_cd5 | 32 | 13 | 15 | 5 | 3 | 3 | no | 6,756 / 14,973 / 6,043 |
| 19 | time_m_7 | e_t120_s30_T0_cd5 | 32 | 7 | 13 | 5 | 3 | 4 | yes | 14,278 / 941 / 11,856 |
| 10 | tm15 | e_t120_s30_T0_cd5 | 32 | 12 | 12 | 5 | 5 | 5 | yes | 21,099 / 13,622 / 10,194 |
| 8 | tm30 | e_t120_s60_T0_cd5 | 32 | 6 | 13 | 5 | 3 | 5 | yes | 16,064 / 13,945 / 23,665 |
| 3 | vsess_80 | e_t120_s30_T0_cd5 | 32 | 6 | 14 | 5 | 3 | 3 | yes | 18,546 / 13,229 / 1,220 |
| 17 | vsess_600 | e_t120_s60_T0_cd5 | 32 | 9 | 18 | 5 | 2 | 4 | yes | 29,744 / 1,757 / 6,408 |
| 27 | trend_20 | c_t12_s150_cd1 | 16 | 2 | 4 | 3 | 1 | 3 | yes | 6,488 / -2,607 / 314 |

Reading: the cells sit on a broad but not flat plateau: 6 to 13 of 32 e-family brackets (2 to 8 of 16 in the c family) are positive in all five periods; the immediate neighbours hold in all five in 1 to 5 of about 5 cases (tm15 5 of 5, tick_300 4 of 5, wrenko_10 / dchg_10 / time_m_7 / tm30 / vsess_80 / vol_500 3 of 5, vsess_600 2 of 5, trend_20 1 of 3). The 120-point target is on the edge of the grid (no larger targets tested), so the plateau on the target side is one-sided. Exact engine on the neighbours not run (engine exits cut runners: see tape-to-exact gap).


## 6. OTHER SESSIONS (item 4)
| session | cells covered | balanced both-mode pass-60 at >= 0.5 / 1 / 2 / 4 per session | best P0 return / DD at >= 1 per session | shorts lose in all 3 periods |
|---|---|---|---|---|
| NY AM | top ~1,000 cells per server (C + D, side pass) | 1,849 / 1,462 / 1,080 / 576 | tm20 12.5 (P0 +12.5k, DD 1.0k); rng_56 10.8; dol_350 8.8; renko_14 8.4 (P0 +60.8k, DD 7.2k, 47% long, P1 +47.2k, P2 +44.0k) | 7 of 1,849 |
| London | server D only (226,898 cells) | 375 / 43 / 13 / 4 | see KNOCKOUT_BOTH_SIDED_SESSIONS.md | 5 of 375 |
| NY PM | server D only (148,164 cells) | 1,316 / 465 / 130 / 35 | see KNOCKOUT_BOTH_SIDED_SESSIONS.md | 5 of 1,316 |

Full top-15 / 10 / 8 tables with long / short net per period and the Jan-Mar 2025 and Apr-Jun 2026 quarters: autopilot/KNOCKOUT_BOTH_SIDED_SESSIONS.md.

## 7. CAVEATS
1. The exits were tried on the same P0..P2 they are judged on (7 of 80 pass: the expected count from 80 tries at a modest pass rate is not zero), P3 / P4 and the two worst quarters are the only out-of-window evidence and five of the seven hold P3+P4. Nothing here is a build recommendation; the strict improvers are candidates for a walk-forward exit pick (re-pick on the schedule), not fixed settings. BOTH3 CH4 loses the Aug-Oct 2023 quarter (-1.5k vs +4.1k bare) and BOTH20 CH4 gives up most of the Jan-Mar 2025 quarter (+0.6k vs +3.7k).
2. Exit parameters are one coarse grid (2 time stops, 2 chandelier k, 2 give-back locks, bricks 3, one combination); no per-cell tuning, no breakeven or staged exits (xb families not run), no trail without the target. BR3 on BOTH4 gives exactly the bare result (the three-bar rule never fires before the 12-point target or the 60-point stop on that row).
3. The chandelier uses ATR14 of the cell's own bar row; on big-bar rows (tm240, vsess_600) the same k is a very different distance in points.
4. Null baskets: the day shift keeps the entry time of day and the trigger code; it removes the signal-to-price timing but keeps the drift, so the null earns in fold A. Fold A* null levels include the selection of the cells on the real data (the cells were picked for the real series, not the null). 21 shifts (+1..+21 days only: the negative shifts on server D cover 22 of the 30 cells (no bars there for dchg_10, time_s_5, tm15, tm240, tm30, tm45, vsess_600) and were not used). Shifts of 1-2 days are strongly overlapping.
5. Tape numbers use the tape estimator (1 lot, measured fills); exact differs by the gap in table 3. The exact table covers 42 months (2025-11 missing in every exact set).
6. Sessions: NY AM side data exists only for the ~1,000 top cells per server that EX-HF ran with the side pass; London and NY PM only for server D's cells (server C London / NY PM stats not finished). Sessions per period assumed 130 / 126 / 132 for the floors. See KNOCKOUT_BOTH_SIDED_SESSIONS.md.
7. Disk: the 82 exit sets were queued as class -3 (3,444 rows); box 1 received about 205 MB (2.5 MB per set) and nothing else; no other bulk writes on box 1. Scripts: code/ex_oos2/ (build_exits.py, exits_read.py, exits_page.py, null_basket.py, sess_both.py, sess_table.py).
