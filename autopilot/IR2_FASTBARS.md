# IR2_FASTBARS: execution realism for inverted-R books on fast and slow non-time bars (W-IR2, started 19:10Z 28 Nov; research only)

**INTERIM (21:25Z): the VOLUME-bar rows on this page (vol_*) are INVALID (brick-geometry bug, fixed, re-run in progress); this banner disappears when the auto-rebuild (IR2_autofinish.sh) rewrites the page after the re-run, the placebo, the IR3-library wave and the W-PLAN-AS manifest re-score finish. Non-volume rows are valid.**


Window of this first pass: L6M = 2026-05-01 .. 2026-10-30, NQ, 1 lot, $4.84 round-trip commission, signals from bars built from the GLBX trade-print tape exactly as a live feed (a bar exists only from the print that completes it). PILOT QUALITY: positive after slippage and commission in both half-windows (May-Jul and Aug-Oct) and in >= 4 of 6 months, >= 150 trades; NO walk-forward persistence gate, NO date-shift luck test, so every line below is a candidate, not a verified book. W-PLAN-AS owns the verified league table.

## ANSWER FIRST

- Scored 52,164 cells (48 bar configs x 3 triggers x 9 brackets x 7 entry order types x 6 order delays 0/50/150/300/500/1000 ms). At 0 ms 240 cells qualify under the pilot rule (203 with >= 300 trades) = 2.8% of cells; with 8,694 hypotheses at 0 ms a share of these is luck (see placebo below).
- How long the qualifiers (>= 300 trades) survive added order delay: survive 0 ms only: 39 | up to 50 ms: 15 | 150 ms: 13 | 300 ms: 17 | 500 ms: 22 | 1000 ms (all delays tested): 97 books.
- By bar speed: range fast (<=8 pt): 3 qualifiers, 1 survive the full 1,000 ms ladder; range slow (>=10 pt): 51 qualifiers, 31 survive the full 1,000 ms ladder; renko fast (<=8 pt): 12 qualifiers, 3 survive the full 1,000 ms ladder; renko slow (>=10 pt): 119 qualifiers, 57 survive the full 1,000 ms ladder; volume (50-2000 contracts): 18 qualifiers, 5 survive the full 1,000 ms ladder.
- PLAIN READING: the books that survive delays are the SLOW bars (renko 15-30 pt, range 20-30 pt, medium renko 20-30 pt): a brick lasts minutes, the signal is still valid a second later, so the order delay hardly matters and market order at the bar close is as good as anything. The FAST bars (2-8 pt) almost never qualify at all, and those that do (see books below) rely on stop / stop-limit entries whose result decays with delay.
- ORDER TYPE (same signals, all four types): per-trade shortfall of the real fill against the ideal backtest fill is smallest for LIMIT entries by slippage but they MISS trades (filled trades are the losers: adverse selection, shown as missed-value columns); stop-limit with offset 0 inherits the same adverse selection (fills only if price comes back to the trigger); stop-market always fills and pays 1.3 ticks average at 0 ms, rising with delay; market at the close pays about 0.3 ticks at 0 ms. Details per book below and the aggregate slippage table.
- L3 (order-by-order) vs without: see section L3. On 12 sampled days the queue-aware limit fill is about 2 percentage points MORE fills and about $3 per fill better than the print-tape "through by one tick" rule (L3 beats the conservative rule, and is close to the optimistic touch bound); step-in placement and pull-cancel changed almost nothing; L2-depth-only queue = L3 queue to the dollar for these orders. So: L3 is needed to PROVE the queue position, L2 depth is enough to USE it.

## BOOKS (top candidates by net at 0 ms per bar group; best entry order type per book; all $ over the 6-month window, 1 lot)

| bar | trigger | target/stop pt | best entry order | trades | fill rate | win% | full stops/100 | INCOME before slippage (ideal backtest) | slippage $: entry|target|managed|full stop | slippage total | % of before | slippage conservative stress (+1 tick on market/stop legs) | commission | INCOME after slippage and commission | max DD | months + of 6 | survives up to | speed bucket where it stops (at 150 ms) | stand-aside rule | price of the rule |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| rg_3 | fade3 | 15/90 | stop-market at next-brick level | 14,511 | 43% | 77% | 7.0 | 179,915 | 126,630|0|5,260|2,655 | 134,545 | 75% | 225,290 | 70,233 | 57,062 | 54,503 | 5 | 0 ms ONLY | normal | none needed | 0 |
| rg_8 | fade3 | 15/150 | stop-market at next-brick level | 6,998 | 31% | 80% | 2.7 | 89,645 | 47,335|0|2,575|505 | 50,415 | 56% | 92,775 | 33,870 | 26,505 | 52,009 | 4 | 1000 ms | slow | none needed | 0 |
| rg_30 | fade4 | 15/150 | market at bar close | 1,985 | 100% | 83% | 3.2 | 51,620 | -17,480|0|585|145 | -16,750 | -32% | -4,965 | 9,607 | 52,293 | 19,200 | 5 | 50 ms | very fast | no entry when bricks/min >= 15 | 2,415 |
| rg_30 | fade4 | 15/90 | market at bar close | 2,072 | 100% | 81% | 8.3 | 38,260 | -18,075|0|420|400 | -17,255 | -45% | -4,800 | 10,028 | 46,832 | 27,597 | 4 | 300 ms | very fast | no entry when bricks/min >= 15 | 934 |
| rg_30 | fade3 | 15/90 | limit pull-back 1/2 brick | 1,302 | 31% | 85% | 10.9 | 41,625 | 0|0|90|375 | 465 | 1% | 1,450 | 6,302 | 34,858 | 18,955 | 4 | 1000 ms | none | no entry when bricks/min >= 15 | 924 |
| rg_20 | fade4 | 15/150 | stop-limit offset 2 ticks | 747 | 17% | 87% | 4.7 | 35,685 | 2,160|0|135|65 | 2,360 | 7% | 2,870 | 3,615 | 29,900 | 11,623 | 5 | 1000 ms | slow | none needed | 0 |
| ur_8 | fade4 | 15/150 | stop-limit offset 0 | 4,510 | 41% | 82% | 3.0 | 124,170 | 0|0|1,590|285 | 1,875 | 2% | 6,230 | 21,828 | 69,422 | 32,754 | 4 | 1000 ms | none | no entry when bricks/min >= 15 | 5,924 |
| mr_2 | fade4 | 15/150 | stop-limit offset 4 ticks | 12,973 | 57% | 77% | 2.2 | 206,140 | 71,795|0|6,550|745 | 79,090 | 38% | 95,790 | 62,789 | 65,216 | 48,888 | 4 | 500 ms | none | none needed | 0 |
| ur_6 | cont3 | 10/150 | stop-market at next-brick level | 11,409 | 52% | 86% | 1.9 | 123,495 | 38,665|0|3,115|640 | 42,420 | 34% | 108,110 | 55,220 | 56,665 | 76,955 | 4 | 150 ms | normal | no entry when bricks/min >= 15 | 17,458 |
| ur_5 | cont3 | 15/150 | market at bar close | 12,365 | 100% | 77% | 2.2 | 99,340 | 56,055|0|6,310|665 | 63,030 | 63% | 140,710 | 59,847 | 36,333 | 99,466 | 4 | 0 ms ONLY | slow | no entry when bricks/min >= 6 | 53,776 |
| cr_20 | fade3 | 15/90 | market at bar close | 3,052 | 100% | 81% | 8.1 | 85,400 | 3,990|0|780|620 | 5,390 | 6% | 23,820 | 14,772 | 70,013 | 30,397 | 4 | 1000 ms | fast | none needed | 0 |
| ur_20 | fade4 | 15/150 | market at bar close | 2,370 | 100% | 83% | 3.2 | 71,625 | 1,100|0|780|355 | 2,235 | 3% | 16,285 | 11,471 | 62,579 | 29,995 | 5 | 1000 ms | very fast | no entry when bricks/min >= 6 | 8,150 |
| ur_20 | fade4 | 15/90 | market at bar close | 2,481 | 100% | 82% | 8.1 | 70,135 | 1,550|0|575|480 | 2,605 | 4% | 17,460 | 12,008 | 62,292 | 24,273 | 5 | 1000 ms | very fast | no entry when bricks/min >= 15 | 49 |
| cr_20 | fade3 | 10/90 | market at bar close | 3,070 | 100% | 87% | 6.2 | 70,645 | 4,030|0|475|490 | 4,995 | 7% | 22,395 | 14,859 | 47,811 | 29,925 | 4 | 1000 ms | fast | no entry when bricks/min >= 6 | 1,590 |
| vol_100 | cont3 | 15/150 | stop-market at next-brick level | 354 | 0% | 86% | 3.7 | 25,830 | 2,095|0|80|30 | 2,205 | 9% | 4,235 | 1,713 | 19,922 | 10,352 | 4 | 1000 ms | none | none needed | 0 |
| vol_100 | cont3 | 10/150 | stop-market at next-brick level | 359 | 0% | 90% | 2.5 | 16,695 | 2,120|0|60|30 | 2,210 | 13% | 4,185 | 1,738 | 14,722 | 9,457 | 5 | 150 ms | slow | none needed | 0 |
| vol_100 | cont3 | 15/90 | stop-market at next-brick level | 357 | 0% | 83% | 8.7 | 17,505 | 2,120|0|70|225 | 2,415 | 14% | 4,510 | 1,728 | 12,947 | 12,490 | 4 | 500 ms | none | none needed | 0 |
| vol_100 | cont3 | 6/150 | stop-market at next-brick level | 367 | 0% | 94% | 1.9 | 9,430 | 2,145|0|30|20 | 2,195 | 23% | 4,135 | 1,776 | 6,314 | 8,570 | 5 | 0 ms ONLY | slow | no entry when bricks/min >= 15 | 6,496 |

Columns: INCOME before slippage = the same cell scored with every fill at its intended price and no delay (the backtest-style number; commission excluded). Slippage legs are measured on the tape: market and stop fills pay the spread (a buyer pays the ask, estimated from the aggressor side of the fill print), stop-limit fills are bounded by the offset, resting limit and target fills are at their own price (target leg = 0 by construction, shown). The remainder between before-slippage income and after-slippage income that is NOT a leg is path/selection (which trades fill at all; what a delayed bracket sees); it is inside the "after" number and shown in the per-order-type table. Months + of 6 and survives-up-to use the pilot qualifier rule.

## PER SESSION (income after slippage and commission at 0 ms and at the slowest delay the book survives; no fold check per session)

| bar | trigger | T/S pt | entry | Asia | London | NYAM | NYPM | delay used for 2nd number |
|---|---|---|---|---|---|---|---|---|
| rg_3 | fade3 | 15/90 | stpmkt | -8,726 / -8,726 | 1,813 / 1,813 | 61,829 / 61,829 | 2,146 / 2,146 | 0 ms |
| rg_8 | fade3 | 15/150 | stpmkt | -16,434 / -17,717 | -11,597 / -16,454 | 64,868 / 77,980 | -10,331 / -5,497 | 1000 ms |
| rg_30 | fade4 | 15/150 | mkt | 5,796 / -1,179 | 4,077 / 422 | 9,336 / 3,881 | 33,083 / 28,303 | 50 ms |
| rg_30 | fade4 | 15/90 | mkt | 4,977 / 832 | 7,333 / 11,618 | 8,924 / -2,316 | 25,598 / 18,037 | 300 ms |
| rg_30 | fade3 | 15/90 | lim05 | 6,021 / 4,350 | -1,279 / -4,195 | 32,463 / 31,078 | -2,347 / -4,358 | 1000 ms |
| rg_20 | fade4 | 15/150 | stplim2 | -15,244 / -15,689 | 209 / -76 | 30,352 / 29,721 | 14,582 / 14,447 | 1000 ms |
| ur_8 | fade4 | 15/150 | stplim0 | 1,931 / 4,679 | 7,469 / 6,473 | 32,569 / 26,560 | 27,452 / 19,318 | 1000 ms |
| mr_2 | fade4 | 15/150 | stplim4 | -51,099 / -40,561 | 40,837 / 43,898 | 84,363 / 85,321 | -8,886 / 539 | 500 ms |
| ur_6 | cont3 | 10/150 | stpmkt | -27,789 / -33,320 | 29,725 / 30,769 | 33,031 / 25,458 | 21,698 / 21,545 | 150 ms |
| ur_5 | cont3 | 15/150 | mkt | -8,506 / -8,506 | 1,254 / 1,254 | 20,235 / 20,235 | 23,350 / 23,350 | 0 ms |
| cr_20 | fade3 | 15/90 | mkt | 17,562 / 18,271 | 18,554 / 11,434 | 16,973 / 27,912 | 16,924 / 9,284 | 1000 ms |
| ur_20 | fade4 | 15/150 | mkt | 21,497 / 16,766 | -640 / -8,300 | 25,340 / 41,844 | 16,382 / 5,696 | 1000 ms |
| ur_20 | fade4 | 15/90 | mkt | 17,184 / 12,708 | 3,386 / -3,424 | 20,341 / 22,090 | 21,381 / 8,171 | 1000 ms |
| cr_20 | fade3 | 10/90 | mkt | 15,777 / 9,032 | 14,759 / 10,254 | 15,200 / 4,634 | 2,074 / -260 | 1000 ms |
| vol_100 | cont3 | 15/150 | stpmkt | 9,288 / 8,141 | 1,866 / -675 | 6,979 / 6,277 | 1,790 / -2,047 | 1000 ms |
| vol_100 | cont3 | 10/150 | stpmkt | 5,873 / 3,927 | 3,096 / 2,635 | 6,464 / 4,534 | -710 / -1,100 | 150 ms |
| vol_100 | cont3 | 15/90 | stpmkt | 8,093 / 6,817 | -1,334 / -2,125 | 4,814 / 3,338 | 1,375 / -986 | 500 ms |
| vol_100 | cont3 | 6/150 | stpmkt | 2,643 / 2,643 | 4,341 / 4,341 | -1,570 / -1,570 | 900 / 900 | 0 ms |

## ORDER TYPE COMPARISON on the same signals (all 7 entry variants; sums over qualifiers-bearing books at their own bracket; $ per trade)

| delay ms | entry order | books | trades | fill rate | ideal gross $/trade | slip entry $/tr | slip target $/tr | slip managed $/tr | slip full stop $/tr | slip total $/tr (measured) | extra if conservative $/tr | commission $/tr | NET after all $/tr | missed signals: what a market entry at 0 ms would have made per missed signal $ | NET $ total |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | limit at signal-bar close | 88 | 408,896 | 96.6% | -7.73 | 0.00 | 0.00 | 0.29 | 0.19 | 0.48 | 1.01 | 4.84 | -13.05 | 147.3 | -5,338,007 |
| 0 | limit pull-back 1/2 brick | 88 | 213,082 | 32.7% | 0.64 | 0.00 | 0.00 | 0.25 | 0.21 | 0.46 | 0.92 | 4.84 | -4.66 | 55.6 | -993,677 |
| 0 | market at bar close | 88 | 422,099 | 100.0% | 0.42 | -0.23 | 0.00 | 0.28 | 0.20 | 0.26 | 5.98 | 4.84 | -4.82 | 0.0 | -2,036,024 |
| 0 | stop-limit offset 0 | 85 | 118,916 | 15.0% | 14.31 | 0.00 | 0.00 | 0.27 | 0.21 | 0.47 | 0.96 | 4.84 | -0.52 | -28.1 | -61,653 |
| 0 | stop-limit offset 2 ticks | 85 | 122,400 | 15.6% | 13.90 | 3.12 | 0.00 | 0.27 | 0.21 | 3.59 | 0.94 | 4.84 | 2.61 | -29.7 | 319,214 |
| 0 | stop-limit offset 4 ticks | 85 | 123,475 | 15.8% | 13.78 | 4.23 | 0.00 | 0.26 | 0.21 | 4.71 | 0.94 | 4.84 | 3.32 | -30.3 | 409,481 |
| 0 | stop-market at next-brick level | 85 | 124,141 | 15.9% | 13.70 | 6.22 | 0.00 | 0.26 | 0.23 | 6.71 | 5.94 | 4.84 | 3.11 | -30.7 | 385,643 |
| 150 | limit at signal-bar close | 88 | 394,786 | 92.1% | -8.01 | 0.00 | 0.00 | 0.29 | 0.21 | 0.50 | 1.05 | 4.84 | -23.52 | 144.8 | -9,285,009 |
| 150 | limit pull-back 1/2 brick | 88 | 211,065 | 32.1% | 0.64 | 0.00 | 0.00 | 0.24 | 0.21 | 0.45 | 0.93 | 4.84 | -7.11 | 55.4 | -1,499,725 |
| 150 | market at bar close | 88 | 421,887 | 100.0% | 0.42 | 0.46 | 0.00 | 0.29 | 0.19 | 0.94 | 5.98 | 4.84 | -5.81 | 20.2 | -2,452,478 |
| 150 | stop-limit offset 0 | 85 | 118,009 | 14.8% | 14.42 | 0.00 | 0.00 | 0.27 | 0.19 | 0.45 | 0.96 | 4.84 | -0.32 | -27.9 | -37,919 |
| 150 | stop-limit offset 2 ticks | 85 | 121,580 | 15.4% | 13.99 | 3.16 | 0.00 | 0.28 | 0.19 | 3.62 | 0.95 | 4.84 | 1.86 | -29.4 | 225,783 |
| 150 | stop-limit offset 4 ticks | 85 | 122,691 | 15.6% | 13.87 | 4.31 | 0.00 | 0.27 | 0.19 | 4.77 | 0.95 | 4.84 | 2.75 | -30.1 | 337,321 |
| 150 | stop-market at next-brick level | 85 | 123,484 | 15.8% | 13.78 | 6.26 | 0.00 | 0.27 | 0.20 | 6.72 | 5.94 | 4.84 | 2.99 | -30.6 | 369,182 |
| 500 | limit at signal-bar close | 88 | 387,963 | 89.3% | -8.15 | 0.00 | 0.00 | 0.29 | 0.25 | 0.54 | 1.07 | 4.84 | -28.57 | 130.0 | -11,083,626 |
| 500 | limit pull-back 1/2 brick | 88 | 209,859 | 31.6% | 0.65 | 0.00 | 0.00 | 0.21 | 0.23 | 0.44 | 0.94 | 4.84 | -8.52 | 54.9 | -1,787,513 |
| 500 | market at bar close | 88 | 421,173 | 100.0% | 0.42 | -0.08 | 0.00 | 0.30 | 0.20 | 0.41 | 5.98 | 4.84 | -5.13 | 20.4 | -2,161,607 |
| 500 | stop-limit offset 0 | 85 | 116,920 | 14.5% | 14.55 | 0.00 | 0.00 | 0.28 | 0.19 | 0.47 | 0.96 | 4.84 | -1.90 | -27.0 | -221,933 |
| 500 | stop-limit offset 2 ticks | 85 | 120,572 | 15.1% | 14.11 | 3.22 | 0.00 | 0.27 | 0.19 | 3.68 | 0.95 | 4.84 | 1.09 | -28.6 | 130,872 |
| 500 | stop-limit offset 4 ticks | 85 | 121,687 | 15.3% | 13.98 | 4.44 | 0.00 | 0.25 | 0.19 | 4.88 | 0.95 | 4.84 | 2.49 | -29.3 | 303,195 |
| 500 | stop-market at next-brick level | 85 | 122,769 | 15.6% | 13.86 | 6.99 | 0.00 | 0.25 | 0.20 | 7.43 | 5.95 | 4.84 | 2.51 | -30.0 | 308,573 |
| 1000 | limit at signal-bar close | 88 | 381,190 | 85.8% | -8.29 | 0.00 | 0.00 | 0.29 | 0.27 | 0.57 | 1.09 | 4.84 | -33.39 | 115.0 | -12,727,190 |
| 1000 | limit pull-back 1/2 brick | 88 | 208,232 | 30.8% | 0.65 | 0.00 | 0.00 | 0.22 | 0.26 | 0.48 | 0.94 | 4.84 | -10.11 | 54.6 | -2,104,738 |
| 1000 | market at bar close | 88 | 420,350 | 100.0% | 0.42 | -0.48 | 0.00 | 0.28 | 0.22 | 0.01 | 5.99 | 4.84 | -5.73 | 27.5 | -2,406,559 |
| 1000 | stop-limit offset 0 | 85 | 115,453 | 14.1% | 14.74 | 0.00 | 0.00 | 0.27 | 0.19 | 0.46 | 0.97 | 4.84 | -4.60 | -26.3 | -530,998 |
| 1000 | stop-limit offset 2 ticks | 85 | 119,044 | 14.7% | 14.29 | 3.29 | 0.00 | 0.27 | 0.19 | 3.76 | 0.96 | 4.84 | -2.23 | -28.6 | -265,263 |
| 1000 | stop-limit offset 4 ticks | 85 | 120,266 | 15.0% | 14.15 | 4.62 | 0.00 | 0.25 | 0.19 | 5.06 | 0.96 | 4.84 | -0.94 | -29.2 | -112,572 |
| 1000 | stop-market at next-brick level | 85 | 121,501 | 15.2% | 14.00 | 7.85 | 0.00 | 0.24 | 0.22 | 8.31 | 5.96 | 4.84 | -0.29 | -29.9 | -35,465 |

Reading: books = the 88 candidate books above. "missed" = signals the order never filled; the last-but-one column is what a delay-0 market entry would have made on them (positive = the order type misses winners; negative = it avoids losers).

### Best order type per book (net $) and what the stop-limit costs or saves against it

| bar | trigger | T/S pt | 0 ms | 150 ms | 500 ms |
|---|---|---|---|---|---|
| rg_3 | fade3 | 15/90 | stpmkt 57,062 | stop-limit best stplim4 636 (-56,426) | stpmkt 2,634 | stop-limit best stplim4 -91,044 (-93,678) | stpmkt 41,738 | stop-limit best stplim4 -39,885 (-81,623) |
| rg_8 | fade3 | 15/150 | stpmkt 26,505 | stop-limit best stplim4 26,366 (-138) | stpmkt 33,397 | stop-limit best stplim4 25,517 (-7,880) | stpmkt 44,591 | stop-limit best stplim4 33,516 (-11,075) |
| rg_30 | fade4 | 15/150 | mkt 52,293 | stop-limit best stplim4 3,538 (-48,755) | mkt 24,746 | stop-limit best stplim4 3,628 (-21,118) | mkt 38,047 | stop-limit best stplim4 3,343 (-34,704) |
| rg_30 | fade4 | 15/90 | mkt 46,832 | stop-limit best stplim4 2,499 (-44,332) | mkt 20,271 | stop-limit best stplim4 2,509 (-17,762) | mkt 31,411 | stop-limit best stplim4 2,214 (-29,197) |
| rg_30 | fade3 | 15/90 | lim05 34,858 | stop-limit best stplim4 21,604 (-13,254) | lim05 32,217 | stop-limit best stplim4 21,279 (-10,938) | lim05 29,151 | stop-limit best stplim4 18,553 (-10,598) |
| rg_20 | fade4 | 15/150 | stplim2 29,900 | stop-limit best stplim2 29,900 (+0) | stplim2 29,679 | stop-limit best stplim2 29,679 (+0) | stplim0 26,316 | stop-limit best stplim0 26,316 (+0) |
| ur_8 | fade4 | 15/150 | stplim0 69,422 | stop-limit best stplim0 69,422 (+0) | stplim0 66,089 | stop-limit best stplim0 66,089 (+0) | stplim4 66,181 | stop-limit best stplim4 66,181 (+0) |
| mr_2 | fade4 | 15/150 | stplim4 65,216 | stop-limit best stplim4 65,216 (+0) | stplim4 114,605 | stop-limit best stplim4 114,605 (+0) | stplim4 89,198 | stop-limit best stplim4 89,198 (+0) |
| ur_6 | cont3 | 10/150 | stpmkt 56,665 | stop-limit best stplim2 53,822 (-2,843) | stpmkt 44,453 | stop-limit best stplim2 41,706 (-2,747) | stpmkt 57,031 | stop-limit best stplim2 54,462 (-2,569) |
| ur_5 | cont3 | 15/150 | mkt 36,333 | stop-limit best stplim0 -187,856 (-224,189) | mkt -102,018 | stop-limit best stplim0 -194,187 (-92,170) | mkt -105,456 | stop-limit best stplim0 -200,703 (-95,247) |
| cr_20 | fade3 | 15/90 | mkt 70,013 | stop-limit best stplim4 592 (-69,421) | mkt 45,232 | stop-limit best stplim4 157 (-45,075) | mkt 63,046 | stop-limit best stplim4 252 (-62,794) |
| ur_20 | fade4 | 15/150 | mkt 62,579 | stop-limit best stplim0 3,450 (-59,129) | mkt 50,468 | stop-limit best stplim0 3,285 (-47,183) | mkt 63,943 | stop-limit best stplim0 3,260 (-60,683) |
| ur_20 | fade4 | 15/90 | mkt 62,292 | stop-limit best stplim0 11,613 (-50,679) | mkt 46,535 | stop-limit best stplim0 11,463 (-35,072) | mkt 59,506 | stop-limit best stplim0 11,468 (-48,038) |
| cr_20 | fade3 | 10/90 | mkt 47,811 | stop-limit best stplim4 43 (-47,768) | mkt 19,680 | stop-limit best stplim4 -2,173 (-21,853) | mkt 43,925 | stop-limit best stplim4 -2,078 (-46,003) |
| vol_100 | cont3 | 15/150 | stpmkt 19,922 | stop-limit best stplim4 19,631 (-290) | stpmkt 15,240 | stop-limit best stplim4 14,064 (-1,176) | stpmkt 15,933 | stop-limit best stplim4 15,053 (-880) |
| vol_100 | cont3 | 10/150 | stpmkt 14,722 | stop-limit best stplim4 14,532 (-190) | stpmkt 9,996 | stop-limit best stplim4 9,220 (-776) | stpmkt 7,334 | stop-limit best stplim4 6,753 (-580) |
| vol_100 | cont3 | 15/90 | stpmkt 12,947 | stop-limit best stplim4 12,647 (-300) | stpmkt 7,831 | stop-limit best stplim0 6,896 (-934) | stpmkt 7,044 | stop-limit best stplim4 6,153 (-890) |
| vol_100 | cont3 | 6/150 | stpmkt 6,314 | stop-limit best stplim4 6,204 (-110) | stplim2 741 | stop-limit best stplim2 741 (+0) | stplim2 -762 | stop-limit best stplim2 -762 (+0) |

## MARKET-SPEED BUCKETS (prints/s over the 5 s before the signal: slow < 5.2, normal 5.2-25.0, fast 25.0-60.2, very fast > 60.2; print-weighted quartiles 25/75/95 of the tape; bricks per minute buckets <6, 6-15, 15-30, >30)

| bar | trigger | T/S | entry | delay ms | net slow | net normal | net fast | net very fast | first bucket negative | stand-aside rule | what the rule adds $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| rg_3 | fade3 | 15/90 | stpmkt | 150 | 10,840 (5,407 tr) | -41,802 (5,610 tr) | 12,852 (2,577 tr) | 20,744 (835 tr) | normal | none needed | 0 |
| rg_3 | fade3 | 15/90 | stpmkt | 500 | 18,573 (5,425 tr) | -38,039 (5,601 tr) | 16,310 (2,532 tr) | 44,894 (648 tr) | normal | none needed | 0 |
| rg_8 | fade3 | 15/150 | stpmkt | 150 | -33,863 (1,982 tr) | 50,875 (3,217 tr) | 14,816 (1,413 tr) | 1,569 (370 tr) | slow | none needed | 0 |
| rg_8 | fade3 | 15/150 | stpmkt | 500 | -37,048 (1,980 tr) | 63,114 (3,210 tr) | 22,987 (1,418 tr) | -4,462 (364 tr) | slow | none needed | 0 |
| rg_30 | fade4 | 15/150 | mkt | 150 | 5,019 (398 tr) | 29,779 (900 tr) | 3,759 (559 tr) | -13,811 (121 tr) | very fast | no entry when bricks/min >= 15 | 2,415 |
| rg_30 | fade4 | 15/150 | mkt | 500 | 6,354 (398 tr) | 32,504 (900 tr) | 15,580 (562 tr) | -16,391 (121 tr) | very fast | no entry when bricks/min >= 15 | 3,005 |
| rg_30 | fade4 | 15/90 | mkt | 150 | 614 (401 tr) | 22,964 (934 tr) | 5,987 (607 tr) | -9,295 (127 tr) | very fast | no entry when bricks/min >= 15 | 934 |
| rg_30 | fade4 | 15/90 | mkt | 500 | 2,264 (402 tr) | 28,644 (934 tr) | 7,677 (608 tr) | -7,175 (126 tr) | very fast | no entry when bricks/min >= 15 | 1,530 |
| rg_30 | fade3 | 15/90 | lim05 | 150 | 882 (105 tr) | 23,866 (537 tr) | 5,216 (538 tr) | 2,253 (113 tr) | none | no entry when bricks/min >= 15 | 924 |
| rg_30 | fade3 | 15/90 | lim05 | 500 | 882 (105 tr) | 21,176 (535 tr) | 4,831 (537 tr) | 2,263 (113 tr) | none | no entry when bricks/min >= 15 | 924 |
| rg_20 | fade4 | 15/150 | stplim2 | 150 | -6,295 (33 tr) | 8,266 (317 tr) | 22,134 (309 tr) | 5,574 (87 tr) | slow | none needed | 0 |
| rg_20 | fade4 | 15/150 | stplim2 | 500 | -6,340 (33 tr) | 7,901 (316 tr) | 18,984 (309 tr) | 5,739 (86 tr) | slow | none needed | 0 |
| ur_8 | fade4 | 15/150 | stplim0 | 150 | 14,589 (837 tr) | 12,078 (2,052 tr) | 25,817 (1,260 tr) | 13,605 (343 tr) | none | no entry when bricks/min >= 15 | 5,924 |
| ur_8 | fade4 | 15/150 | stplim0 | 500 | 15,614 (840 tr) | 18,548 (2,052 tr) | 25,516 (1,254 tr) | 4,917 (325 tr) | none | no entry when bricks/min >= 15 | 13,382 |
| mr_2 | fade4 | 15/150 | stplim4 | 150 | 8,486 (5,507 tr) | 49,279 (4,899 tr) | 50,049 (1,931 tr) | 6,791 (630 tr) | none | none needed | 0 |
| mr_2 | fade4 | 15/150 | stplim4 | 500 | 33,476 (5,539 tr) | 26,926 (4,817 tr) | 20,718 (1,831 tr) | 8,078 (487 tr) | none | none needed | 0 |
| ur_6 | cont3 | 10/150 | stpmkt | 150 | 20,682 (3,359 tr) | -25,410 (5,032 tr) | 32,720 (2,372 tr) | 16,460 (503 tr) | normal | no entry when bricks/min >= 15 | 17,458 |
| ur_6 | cont3 | 10/150 | stpmkt | 500 | 25,813 (3,364 tr) | -40,669 (5,066 tr) | 55,714 (2,339 tr) | 16,173 (486 tr) | normal | no entry when bricks/min >= 15 | 3,778 |
| ur_5 | cont3 | 15/150 | mkt | 150 | -32,115 (4,625 tr) | -41,424 (4,943 tr) | -42,456 (1,901 tr) | 13,977 (639 tr) | slow | no entry when bricks/min >= 6 | 53,776 |
| ur_5 | cont3 | 15/150 | mkt | 500 | -15,835 (4,624 tr) | -28,591 (4,996 tr) | -48,524 (1,946 tr) | -12,507 (581 tr) | slow | no entry when bricks/min >= 6 | 70,280 |
| cr_20 | fade3 | 15/90 | mkt | 150 | 15,947 (606 tr) | 37,071 (1,383 tr) | -18,258 (854 tr) | 10,472 (198 tr) | fast | none needed | 0 |
| cr_20 | fade3 | 15/90 | mkt | 500 | 16,177 (605 tr) | 44,876 (1,380 tr) | -15,399 (853 tr) | 17,392 (197 tr) | fast | no entry when bricks/min >= 15 | 969 |
| ur_20 | fade4 | 15/150 | mkt | 150 | 17,361 (443 tr) | 20,054 (1,055 tr) | 33,560 (685 tr) | -20,507 (178 tr) | very fast | no entry when bricks/min >= 6 | 8,150 |
| ur_20 | fade4 | 15/150 | mkt | 500 | 16,321 (442 tr) | 23,795 (1,060 tr) | 36,644 (681 tr) | -12,817 (178 tr) | very fast | no entry when bricks/min >= 15 | 1,239 |
| ur_20 | fade4 | 15/90 | mkt | 150 | 14,352 (447 tr) | 23,811 (1,100 tr) | 12,048 (736 tr) | -3,675 (187 tr) | very fast | no entry when bricks/min >= 15 | 49 |
| ur_20 | fade4 | 15/90 | mkt | 500 | 13,056 (446 tr) | 25,842 (1,104 tr) | 21,593 (737 tr) | -985 (186 tr) | very fast | no entry when bricks/min >= 15 | 34 |
| cr_20 | fade3 | 10/90 | mkt | 150 | 15,232 (606 tr) | 24,618 (1,392 tr) | -24,561 (868 tr) | 4,392 (199 tr) | fast | no entry when bricks/min >= 6 | 1,590 |
| cr_20 | fade3 | 10/90 | mkt | 500 | 18,997 (607 tr) | 33,198 (1,394 tr) | -17,407 (864 tr) | 9,137 (198 tr) | fast | no entry when bricks/min >= 15 | 1,269 |
| vol_100 | cont3 | 15/150 | stpmkt | 150 | 1,510 (92 tr) | 10,014 (148 tr) | 5,168 (81 tr) | -1,451 (23 tr) | none | none needed | 0 |
| vol_100 | cont3 | 15/150 | stpmkt | 500 | 1,080 (91 tr) | 8,258 (141 tr) | 5,048 (79 tr) | 1,549 (22 tr) | none | none needed | 0 |
| vol_100 | cont3 | 10/150 | stpmkt | 150 | -1,150 (93 tr) | 11,024 (149 tr) | -17 (82 tr) | 139 (25 tr) | slow | none needed | 0 |
| vol_100 | cont3 | 10/150 | stpmkt | 500 | -1,450 (92 tr) | 9,643 (142 tr) | -602 (79 tr) | -256 (23 tr) | slow | none needed | 0 |
| vol_100 | cont3 | 15/90 | stpmkt | 150 | 2,305 (92 tr) | 3,824 (149 tr) | 3,313 (83 tr) | -1,611 (23 tr) | none | none needed | 0 |
| vol_100 | cont3 | 15/90 | stpmkt | 500 | 1,875 (91 tr) | 2,078 (142 tr) | 2,898 (80 tr) | 194 (22 tr) | none | none needed | 0 |
| vol_100 | cont3 | 6/150 | stpmkt | 150 | -475 (94 tr) | 8,730 (154 tr) | -6,062 (83 tr) | -1,586 (26 tr) | slow | no entry when bricks/min >= 15 | 6,496 |
| vol_100 | cont3 | 6/150 | stpmkt | 500 | -590 (93 tr) | 7,924 (147 tr) | -6,407 (80 tr) | -1,936 (23 tr) | slow | no entry when bricks/min >= 15 | 7,192 |

## HOW LONG A SIGNAL STAYS INFORMATIVE (mean NQ move in points IN THE TRADE DIRECTION after the signal print; positive = signal right; all sessions, L6M; the first 8 sizes shown)

| bar | trigger | signals | 1 s | 2 s | 5 s | 10 s | 30 s | 60 s |
|---|---|---|---|---|---|---|---|---|
| ur_3 | fade3 | 216,035 | -0.03 (47%) | 0.01 (49%) | 0.08 (51%) | 0.12 (51%) | 0.15 (51%) | 0.14 (51%) |
| ur_3 | cont3 | 216,035 | 0.03 (45%) | -0.01 (45%) | -0.08 (46%) | -0.12 (47%) | -0.15 (48%) | -0.14 (49%) |
| ur_5 | fade3 | 80,512 | -0.01 (48%) | 0.04 (50%) | 0.10 (51%) | 0.14 (52%) | 0.19 (51%) | 0.18 (51%) |
| ur_5 | cont3 | 80,512 | 0.01 (44%) | -0.04 (45%) | -0.10 (46%) | -0.14 (47%) | -0.19 (48%) | -0.18 (48%) |
| rg_6 | fade3 | 86,829 | -0.08 (47%) | -0.03 (49%) | 0.05 (51%) | 0.10 (51%) | 0.17 (51%) | 0.14 (51%) |
| rg_6 | cont3 | 86,829 | 0.08 (45%) | 0.03 (45%) | -0.05 (46%) | -0.10 (47%) | -0.17 (48%) | -0.14 (48%) |
| ur_8 | fade3 | 32,045 | 0.06 (50%) | 0.12 (51%) | 0.23 (52%) | 0.27 (52%) | 0.34 (52%) | 0.41 (51%) |
| ur_8 | cont3 | 32,045 | -0.06 (44%) | -0.12 (44%) | -0.23 (45%) | -0.27 (46%) | -0.34 (47%) | -0.41 (48%) |
| ur_20 | fade3 | 4,989 | 0.09 (51%) | 0.20 (53%) | 0.35 (53%) | 0.20 (52%) | 0.27 (52%) | 0.02 (51%) |
| ur_20 | cont3 | 4,989 | -0.09 (44%) | -0.20 (43%) | -0.35 (44%) | -0.20 (46%) | -0.27 (47%) | -0.02 (48%) |
| cr_20 | fade3 | 3,099 | 0.03 (51%) | -0.02 (52%) | 0.17 (54%) | 0.14 (53%) | 0.28 (52%) | 0.29 (51%) |
| cr_20 | cont3 | 3,099 | -0.03 (44%) | 0.02 (45%) | -0.17 (44%) | -0.14 (45%) | -0.28 (46%) | -0.29 (48%) |
| rg_30 | fade3 | 4,305 | -0.07 (51%) | -0.01 (51%) | 0.08 (53%) | 0.12 (52%) | 0.53 (53%) | 0.50 (51%) |
| rg_30 | cont3 | 4,305 | 0.07 (44%) | 0.01 (45%) | -0.08 (45%) | -0.12 (46%) | -0.53 (46%) | -0.50 (48%) |
| vol_100 | fade3 | 81,964 | -0.05 (46%) | -0.02 (48%) | 0.03 (50%) | 0.04 (50%) | 0.12 (51%) | 0.13 (50%) |
| vol_100 | cont3 | 81,964 | 0.05 (44%) | 0.02 (45%) | -0.03 (47%) | -0.04 (47%) | -0.12 (48%) | -0.13 (48%) |
| vol_500 | fade3 | 16,931 | -0.03 (46%) | -0.02 (47%) | 0.01 (49%) | 0.03 (49%) | 0.08 (50%) | 0.09 (50%) |
| vol_500 | cont3 | 16,931 | 0.03 (44%) | 0.02 (46%) | -0.01 (48%) | -0.03 (48%) | -0.08 (48%) | -0.09 (49%) |

(in brackets: share of signals with a positive move at that horizon). Full table: ir2/IR2_info.csv.


## L3 (ORDER BY ORDER) vs WITHOUT: limit entries replayed into the real MBO book (12 sampled days: 2 per month May-Oct 2026, 6 bar configs ur_3 ur_5 ur_20 rg_6 vol_100 vol_300, fade after 3 bars, targets 6/10/15 with stop 90 pt, limit at the signal close and 1/2-brick pull-back, delays 0/150/500 ms)

Method: each limit order is placed at its arrival time into the exact book rebuilt from the MBO records (code/mbo_book), size ahead = every order resting at our price at that moment; cancels, fills and priority-losing modifies of those orders move us forward; we fill when the queue ahead is empty and a trade prints at our price against our side, or price trades through, or an order that joined after us is filled; an order marketable on arrival fills at its limit price (conservative). Cancel after 60 s or 3 bars. Exits are then played on the print tape with the same delays. The stop-market and stop-limit TRIGGER fills are not queue problems (they take liquidity) and are not replayed here.

| order | delay ms | fill model | signals | fill rate | missed | income after slippage and commission $ (12 days, all cells) | $/fill | missed signal value if entered at market 0 ms $/signal | orders cancelled by pull rule |
|---|---|---|---|---|---|---|---|---|---|
| lim0 | 0 | WITHOUT L3: print tape, fills when price trades THROUGH by 1 tick | 30,541 | 96.0% | 1,212 | -902,732 | -30.78 | 115.4 | 0 |
| lim0 | 0 | optimistic bound: fills when price touches | 30,426 | 97.5% | 758 | -855,038 | -28.82 | 106.6 | 0 |
| lim0 | 0 | WITH L3: queue position from order-by-order book | 30,655 | 97.7% | 717 | -811,905 | -27.12 | 81.7 | 0 |
| lim0 | 0 | WITH L3 + step in 1 tick when >= 30 lots queue | 30,654 | 97.7% | 714 | -811,655 | -27.11 | 81.8 | 0 |
| lim0 | 0 | WITH L3 + cancel when >= 50% of the size ahead is pulled | 30,655 | 97.7% | 717 | -811,905 | -27.12 | 81.7 | 30 |
| lim0 | 0 | L2-depth only: queue = displayed size, cancels ahead NOT seen (needs only depth) | 30,655 | 97.7% | 717 | -811,905 | -27.12 | 81.7 | 0 |
| lim0 | 150 | WITHOUT L3: print tape, fills when price trades THROUGH by 1 tick | 31,156 | 90.1% | 3,069 | -1,101,846 | -39.23 | 84.3 | 0 |
| lim0 | 150 | optimistic bound: fills when price touches | 31,001 | 91.7% | 2,561 | -1,029,245 | -36.19 | 83.7 | 0 |
| lim0 | 150 | WITH L3: queue position from order-by-order book | 31,203 | 90.8% | 2,861 | -1,047,055 | -36.94 | 78.3 | 0 |
| lim0 | 150 | WITH L3 + step in 1 tick when >= 30 lots queue | 31,203 | 90.8% | 2,861 | -1,047,060 | -36.94 | 78.3 | 0 |
| lim0 | 150 | WITH L3 + cancel when >= 50% of the size ahead is pulled | 31,223 | 90.8% | 2,884 | -1,048,971 | -37.02 | 77.6 | 189 |
| lim0 | 150 | L2-depth only: queue = displayed size, cancels ahead NOT seen (needs only depth) | 31,203 | 90.8% | 2,861 | -1,047,055 | -36.94 | 78.3 | 0 |
| lim0 | 500 | WITHOUT L3: print tape, fills when price trades THROUGH by 1 tick | 32,024 | 85.5% | 4,647 | -1,133,800 | -41.41 | 42.6 | 0 |
| lim0 | 500 | optimistic bound: fills when price touches | 31,893 | 86.9% | 4,178 | -1,079,836 | -38.96 | 33.0 | 0 |
| lim0 | 500 | WITH L3: queue position from order-by-order book | 32,037 | 86.1% | 4,453 | -1,110,137 | -40.25 | 34.2 | 0 |
| lim0 | 500 | WITH L3 + step in 1 tick when >= 30 lots queue | 32,037 | 86.1% | 4,453 | -1,110,142 | -40.25 | 34.2 | 0 |
| lim0 | 500 | WITH L3 + cancel when >= 50% of the size ahead is pulled | 32,067 | 85.9% | 4,506 | -1,110,380 | -40.29 | 34.5 | 267 |
| lim0 | 500 | L2-depth only: queue = displayed size, cancels ahead NOT seen (needs only depth) | 32,037 | 86.1% | 4,453 | -1,110,137 | -40.25 | 34.2 | 0 |
| lim05 | 0 | WITHOUT L3: print tape, fills when price trades THROUGH by 1 tick | 51,678 | 38.1% | 31,979 | -572,033 | -29.04 | 24.4 | 0 |
| lim05 | 0 | optimistic bound: fills when price touches | 51,362 | 39.4% | 31,125 | -473,047 | -23.38 | 23.1 | 0 |
| lim05 | 0 | WITH L3: queue position from order-by-order book | 52,076 | 38.4% | 32,090 | -497,172 | -24.88 | 23.0 | 0 |
| lim05 | 0 | WITH L3 + step in 1 tick when >= 30 lots queue | 52,076 | 38.4% | 32,090 | -497,172 | -24.88 | 23.0 | 0 |
| lim05 | 0 | WITH L3 + cancel when >= 50% of the size ahead is pulled | 52,201 | 38.3% | 32,221 | -479,083 | -23.98 | 22.7 | 1,389 |
| lim05 | 0 | L2-depth only: queue = displayed size, cancels ahead NOT seen (needs only depth) | 52,078 | 38.4% | 32,096 | -497,813 | -24.91 | 23.0 | 0 |
| lim05 | 150 | WITHOUT L3: print tape, fills when price trades THROUGH by 1 tick | 52,222 | 36.9% | 32,974 | -627,190 | -32.58 | 23.0 | 0 |
| lim05 | 150 | optimistic bound: fills when price touches | 51,935 | 38.1% | 32,159 | -539,186 | -27.26 | 22.7 | 0 |
| lim05 | 150 | WITH L3: queue position from order-by-order book | 52,616 | 37.1% | 33,098 | -552,617 | -28.31 | 22.5 | 0 |
| lim05 | 150 | WITH L3 + step in 1 tick when >= 30 lots queue | 52,622 | 37.1% | 33,103 | -552,502 | -28.31 | 22.5 | 0 |
| lim05 | 150 | WITH L3 + cancel when >= 50% of the size ahead is pulled | 52,657 | 37.0% | 33,197 | -558,566 | -28.70 | 22.3 | 1,290 |
| lim05 | 150 | L2-depth only: queue = displayed size, cancels ahead NOT seen (needs only depth) | 52,618 | 37.1% | 33,102 | -553,027 | -28.34 | 22.5 | 0 |
| lim05 | 500 | WITHOUT L3: print tape, fills when price trades THROUGH by 1 tick | 53,357 | 35.6% | 34,345 | -596,153 | -31.36 | 19.1 | 0 |
| lim05 | 500 | optimistic bound: fills when price touches | 53,120 | 36.8% | 33,571 | -503,677 | -25.76 | 19.2 | 0 |
| lim05 | 500 | WITH L3: queue position from order-by-order book | 53,642 | 35.8% | 34,436 | -533,172 | -27.76 | 17.6 | 0 |
| lim05 | 500 | WITH L3 + step in 1 tick when >= 30 lots queue | 53,648 | 35.8% | 34,441 | -533,057 | -27.75 | 17.7 | 0 |
| lim05 | 500 | WITH L3 + cancel when >= 50% of the size ahead is pulled | 53,670 | 35.7% | 34,524 | -542,877 | -28.35 | 17.8 | 1,278 |
| lim05 | 500 | L2-depth only: queue = displayed size, cancels ahead NOT seen (needs only depth) | 53,644 | 35.8% | 34,440 | -533,582 | -27.78 | 17.7 | 0 |

Both folds (May-Jul vs Aug-Oct sample days), same table by fold and by market speed:

| fold | fill model | signals | fill rate | income $ | $/fill |
|---|---|---|---|---|---|
| A (May-Jul days) | L2-depth only: queue = displayed size, cancels ahead NOT seen (needs only depth) | 158,854 | 62.0% | -3,661,458 | -37.18 |
| A (May-Jul days) | WITH L3: queue position from order-by-order book | 158,854 | 62.0% | -3,661,228 | -37.18 |
| A (May-Jul days) | WITHOUT L3: print tape, fills when price trades THROUGH by 1 tick | 157,778 | 61.7% | -3,898,585 | -40.02 |
| A (May-Jul days) | optimistic bound: fills when price touches | 156,916 | 63.1% | -3,607,226 | -36.45 |
| B (Aug-Oct days) | L2-depth only: queue = displayed size, cancels ahead NOT seen (needs only depth) | 93,381 | 49.4% | -892,061 | -19.36 |
| B (Aug-Oct days) | WITH L3: queue position from order-by-order book | 93,375 | 49.4% | -890,830 | -19.33 |
| B (Aug-Oct days) | WITHOUT L3: print tape, fills when price trades THROUGH by 1 tick | 93,200 | 48.7% | -1,035,169 | -22.83 |
| B (Aug-Oct days) | optimistic bound: fills when price touches | 92,821 | 50.0% | -872,802 | -18.80 |

| speed bucket | fill model | signals | fill rate | income $ | $/fill |
|---|---|---|---|---|---|
| slow | WITH L3: queue position from order-by-order book | 72,758 | 62.8% | -783,351 | -17.15 |
| slow | WITHOUT L3: print tape, fills when price trades THROUGH by 1 tick | 72,738 | 62.2% | -861,977 | -19.07 |
| normal | WITH L3: queue position from order-by-order book | 110,228 | 55.8% | -2,577,318 | -41.92 |
| normal | WITHOUT L3: print tape, fills when price trades THROUGH by 1 tick | 109,581 | 55.2% | -2,680,865 | -44.29 |
| fast | WITH L3: queue position from order-by-order book | 56,788 | 55.2% | -1,154,427 | -36.81 |
| fast | WITHOUT L3: print tape, fills when price trades THROUGH by 1 tick | 56,462 | 55.0% | -1,344,744 | -43.33 |
| very fast | WITH L3: queue position from order-by-order book | 12,455 | 48.6% | -36,962 | -6.11 |
| very fast | WITHOUT L3: print tape, fills when price trades THROUGH by 1 tick | 12,197 | 49.0% | -46,169 | -7.73 |

READING (L3): the print-tape rule "fills only when price trades through our price by one tick" is the conservative one. Against the queue-aware replay it understates the fill rate of the at-the-close limit by about 2 percentage points (96% vs 98% at 0 ms) and of the 1/2-brick pull-back limit by about 0.3 points, and understates income by about $3.7 (close) to $4.2 (pull-back) per fill; fold A and fold B both improve. The replay lands between the through-by-one-tick rule and the optimistic touch bound (touch is better again by about $2 per fill), so for these short-lived limits the queue is rarely the binding thing: an order is either marketable at once or fills only when price goes through. Placement behind or in front of size (step-in at >= 30 lots) changed the result by under $300 over 12 days. Cancel-when-the-size-we-lean-on-is-pulled (>= 50% of the size ahead cancelled) is NOT a consistent gain: +$18k on the pull-back limit at 0 ms (+3.6%), -$6k at 150 ms and -$10k at 500 ms. The L2-only variant (queue = displayed depth at arrival, cancels ahead not seen) matches the L3 replay to within about $650 on the pull-back limit (0.1%) over the 12 days: what needs L3 (order by order) is only PROVING which cancels were ahead of us and the pull-cancel rule; what the live order needs is L2 depth at the moment of placement. MBO queue position is held 2026-05..2026-10 in this pass (12 sampled days only; older MBO months not replayed).

## LUCK CHECK (placebo): same cells, trade direction of every signal replaced by a coin flip (seeded)

| bar config | cells (real) | qualifiers real | real rate | cells placebo | qualifiers placebo | placebo rate |
|---|---|---|---|---|---|---|
| cr_20 | 1134 | 231 | 20.4% | 1134 | 113 | 10.0% |
| rg_30 | 1134 | 142 | 12.5% | 1134 | 174 | 15.3% |
| ur_20 | 1134 | 77 | 6.8% | 1134 | 79 | 7.0% |
| ur_8 | 1134 | 18 | 1.6% | 1134 | 0 | 0.0% |

A placebo rate well below the real rate means the qualifiers are not just the effect of the target / stop geometry alone; a placebo rate close to the real rate means that config's qualifiers are luck / geometry. Judge per config.

## WHAT THE BUILD'S EXECUTION NEEDS (plain words, for the relay)

Fast-bar qualifiers of this pass (bars of 2-8 points, or volume bars), with the order type and reaction time each one needs. Net is the 6-month income after slippage and commission at 0 ms, 1 lot.

| bar | trigger | target/stop pt | order type | net $ | survives up to | what the execution must do | fill rate |
|---|---|---|---|---|---|---|---|
| ur_8 | fade4 | 15/150 | STOP-LIMIT offset 0 | 69,422 | 1000 ms | insensitive up to 1,000 ms | 41% |
| mr_2 | fade4 | 15/150 | STOP-LIMIT offset 4 ticks (pre-staged) | 65,216 | 500 ms | order in the book within 500 ms of the completing print | 57% |
| rg_3 | fade3 | 15/90 | STOP-MARKET resting at the next-brick level (pre-staged) | 57,062 | 0 ms ONLY | order must be in the book at the instant the bar completes (pre-staged); no reaction time available | 43% |
| ur_6 | cont3 | 10/150 | STOP-MARKET resting at the next-brick level (pre-staged) | 56,665 | 150 ms | order in the book within 150 ms of the completing print | 52% |
| ur_5 | cont3 | 15/150 | MARKET at the bar close | 36,333 | 0 ms ONLY | order must be in the book at the instant the bar completes (pre-staged); no reaction time available | 100% |
| ur_6 | fade4 | 15/150 | STOP-LIMIT offset 2 ticks (pre-staged) | 28,978 | 500 ms | order in the book within 500 ms of the completing print | 48% |
| rg_8 | fade3 | 15/150 | STOP-MARKET resting at the next-brick level (pre-staged) | 26,505 | 1000 ms | insensitive up to 1,000 ms | 31% |
| vol_100 | cont3 | 15/150 | STOP-MARKET resting at the next-brick level (pre-staged) | 19,922 | 1000 ms | insensitive up to 1,000 ms | 0% |
| vol_100 | cont3 | 10/150 | STOP-MARKET resting at the next-brick level (pre-staged) | 14,722 | 150 ms | order in the book within 150 ms of the completing print | 0% |
| vol_100 | cont3 | 15/90 | STOP-MARKET resting at the next-brick level (pre-staged) | 12,947 | 500 ms | order in the book within 500 ms of the completing print | 0% |
| vol_100 | cont3 | 6/150 | STOP-MARKET resting at the next-brick level (pre-staged) | 6,314 | 0 ms ONLY | order must be in the book at the instant the bar completes (pre-staged); no reaction time available | 0% |
| vol_100 | cont3 | 6/90 | STOP-MARKET resting at the next-brick level (pre-staged) | 5,279 | 0 ms ONLY | order must be in the book at the instant the bar completes (pre-staged); no reaction time available | 0% |

- SLOW bars (renko 15-30 pt, range 20-30 pt, medium renko 20-30 pt): any order type works, a market order within 1 second of the bar close is as good as a pre-staged one; ordinary on-bar-close processing in NT8 is enough. These carry most of the qualifiers and nearly all the books that survive the full 1,000 ms ladder.
- FAST bars: the only qualifiers use STOP or STOP-LIMIT entries resting at the next-brick level. The level is known as soon as the previous brick closes, so the order should be PRE-STAGED (placed before the signal brick completes, as a resting stop with its limit offset 2-4 ticks) with the target and stop attached as an OCO that activates on the fill; on-tick processing is needed only to move that resting order when the previous brick completes. A book marked "0 ms ONLY" cannot be traded with a reaction time at all: it exists only as a resting order that is already in the exchange book when the brick completes.
- A delay of 150-500 ms after the completing print cuts the fast-bar books above by the amounts in the order-type table; the speed-bucket table says in which market-speed bucket they stop and the stand-aside rule (no entry when bricks per minute reaches K) gives the price of standing aside.
- MaxAlgo's stop-limit: on the same signals the stop-limit with offset 0 fills only when price comes back to the trigger (adverse selection: missed signals are mostly the winners); an offset of 2-4 ticks recovers most of the fills for a few dollars of slippage per trade. See "Best order type per book" for the book-by-book answer, including what the stop-limit costs or saves against the best type.

## DATA USED AND WHAT THE TAPE CAN AND CANNOT SUPPORT

- NQ PRINTS: Databento GLBX.MDP3 trades (ts_event / ts_recv in ns, price, size, aggressor side), every contract, 2023-02-01 .. 2026-10-30, on box 1 (data/databento/NQ/trades). Used: front-contract outright prints per day, 2026-05-01 .. 2026-10-30, sessions from the ET clock (Asia 18:00-02:00, London 02:00-08:30, NY AM 09:30-12:00, NY PM 12:00-16:00; 08:30-09:30 and 16:00-18:00 dropped in this pass).
- MBO (order by order, L3): 2026-05-01 .. 2026-10-30 daily files plus 2023-04 .. 2026-04 yearly files, box 1 only (247 GB). Queue position can be claimed only for the months actually replayed: 12 sampled days, 2026-05 .. 2026-10 (L3 section). Nothing is claimed for 2023-04 .. 2026-04: MBO is held but was not replayed in this pass.
- 10-level book tables (liq10_ / nq10_): not used.
- Delays: measured from the print that completes the signal bar (its exchange timestamp); there is no model of our own network latency beyond the delay ladder itself.
- Fill model: MARKET = the first print at or after arrival, priced at the ask (buyer) or bid (seller) estimated from the aggressor side of that print and a one-tick spread; STOP-MARKET = first print through the trigger, same pricing; LIMIT / TARGET = fills only when price trades THROUGH by one tick (measured basis; the touch rule is shown as a label in the L3 section); queue position from L3 only in the L3 section. 1 lot, so no size impact; at 2 lots income and slippage scale linearly here: that is an assumption this tape cannot test (depth at the touch would have to be walked per fill).
- Protective orders (target + stop) arrive one delay after the entry fill; a stop fills at the first print through it (gap risk included); a time exit at 30 minutes (hard) leaves at market one delay after the decision; unfilled entries are cancelled after 60 s or 3 further bars. One position at a time per cell.
- The signal set of this pass is generic (fade after 3 or 4 same-direction bars, continuation after 3), NOT the books' own triggers: the books' own triggers are scored from the W-PLAN-AS manifest (section above when present).
- Qualifier rule is the pilot rule only: no walk-forward persistence gate, no date-shift luck test; see the placebo table. The bars are our own prints-built bars (renko classic / median / uni, range, volume); the IR3 library bars are scored in the wave-2 section when present.

## FILES
code/ir2/IR2_loadtape.py, IR2_core.py, IR2_run.py, IR2_run_ideal.py, IR2_run_ir3.py, IR2_run_placebo.py, IR2_events.py, IR2_l3.py, IR2_l3run.py, IR2_l3report.py, IR2_info.py, IR2_summary.py, IR2_page.py, IR2_assemble.py; results ir2/IR2_cells.csv (52,164 cells x 6 delays), ir2/IR2_groups.parquet (session x speed x bricks/min per cell), ir2/IR2_l3_pilot.csv, ir2/IR2_info.csv.
