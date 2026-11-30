# SBK_ASIA_TRAIL (agent SBK, order 0007Z item 5) 30 Nov 00:27Z

## What TR=100 does (read from the engine code, not from memory)
- Key TR=100 on AS-VWAPBRK is manager params tr = [0.5, 1.0] (ls_mgr / ir_mgr, rule "tr": arm a = 0.5, distance k = 1.0 R). The book has stop 45 pt, no bracket target (stop only), rr = 1.0, so "old target distance" = 1 R = 45 pt. The rule fires once per trade at the first decision second where best open profit >= a x rr = 0.5 x 45 = 22.5 pt (best R >= 0.5), and sets a persistent trail of k = 1.0 R = 45 pt (100% of the stop) behind the best price (dx_algo: stop = entry + (best - 1.0 R) x risk, ratcheted at every print, tighten only, never loosened).
- The live example (+27 pt best, exit near -18 pt): +27 pt >= 22.5 pt so the trail armed; the stop then sits 27 - 45 = -18 pt from entry, i.e. -0.4 R. That is TR=100 working exactly as built: it replaces the original -45 pt stop by -18 pt the moment 22.5 pt of profit is reached, and only rises above entry once the best exceeds +45 pt. So a trade that peaks between +22.5 and +45 pt can only exit between -22 pt and entry: this is a TIGHTENED STOP, not a profit lock. It is the intended give-back design (arm 50% / distance 100% of the stop) and it behaved correctly on the live trade.

VERDICT (joint Asia row, exact engine, screen only): KEEP TR=100 (arm 22.5 pt, distance 1.0 x the 45 pt stop). Nothing in the grid beats it on net AND drawdown in both folds and L6M.
- Tighter trails (distance 0.3-0.7 R, any arm 10-30 pt) lose $85k-$366k of net over all months (TR=100 nets $1,073,686) for a small or negative DD gain; e.g. arm 22.5 / 0.5 R: -$199k net, max DD -$1.9k worse, worst week +$4.8k. The loss is real in both folds (fold B -$95k to -$258k).
- Distance 1.0 R with an earlier arm (10 / 15 pt) is worse on every number (arm 15: -$85.7k net, max DD -$3.2k, worst week -$4.1k). The only cell that is not worse than TR=100 anywhere in the all-months table is arm 20 pt / 1.0 R (+$9.2k net, DD +$1.6k, worst week $0, weekly DD +$1.6k), but it is mixed across windows (fold A +$26.1k net, fold B -$16.9k, L6M -$3.9k net with DD +$1.4k): inside noise, not a reason to move the live key.
- Break-even step at the arm point: -$114.6k net all months, max DD -$16.1k worse (fold A -$17.9k worse, fold B -$9.1k, L6M +$3.5k better). Time-step stop 30 min: -$429k net, DD -$28.5k worse; 60 min: -$270k net, DD -$24.8k worse. Neither passes.
- Why the tighter trails fail: Asia VWAPBRK winners are given room; the 1.0 R distance only tightens the stop to -0.4 R at +22.5 pt, so a trail tighter than that cuts the trend trades that carry the book. The live -18 pt exit is the cost of that design (a trade that peaks between +22.5 and +45 pt exits below entry), shown by the data to be cheaper than the alternatives.
- Answer on the live trade: TR=100 worked as built (see the semantics above); no change recommended. Net, max DD, worst week and weekly DD are all in the grids below; the "gap" cell is set minus TR=100.

Test: exact engine, JOINT Asia = TL3_DX_AS_SBK3_b (AS-NR7 live keys + tr 0.5/1.0 with target kept; AS-RSI live scratch / lock / take / zone + gb 0.5/0.67; AS-VWAPBRK TR=100 + CUT=15/0.75; one re-entry rule; no xs on NR7 / RSI = row b of SBK_FINAL_SET_JOINT_V2), only the AS-VWAPBRK trail changed. Months 2023-10..2026-10, folds A 2023-10..2025-03 / B 2025-04..2026-10. Cell of every table = set minus TR=100: income (net) / max DD (daily-cumulative) / worst week / weekly DD (max drawdown of the weekly-sum curve). Positive DD / worst week / weekly DD = better than TR=100. Arm in points of the 45 pt stop; distance in R of the stop (1.0 = 45 pt).

TR=100 reference (income / max DD / worst week / weekly DD): all months: $1,073,686 / -$50,104 / -$36,512 / -$47,623 ; fold A: $285,642 / -$48,323 / -$30,665 / -$40,471 ; fold B: $788,044 / -$50,104 / -$36,512 / -$47,623 ; L6M: $443,443 / -$31,290 / -$14,177 / -$28,844 ; L3M: $82,420 / -$31,290 / -$14,177 / -$28,844

## all months: trail grid (rows arm pt, columns distance in R of the stop)

| arm pt \ distance | 0.3 R | 0.5 R | 0.7 R | 1.0 R |
|---|---|---|---|---|
| 10 | -$347,650 / -$32,703 / $10,449 / -$21,170 | -$309,094 / -$22,153 / $8,255 / -$13,810 | -$237,318 / -$14,050 / $2,300 / $3,315 | -$132,148 / -$17,109 / -$8,470 / -$19,589 |
| 15 | -$365,842 / -$26,904 / $9,399 / -$14,696 | -$332,921 / -$17,799 / $8,414 / -$8,024 | -$239,090 / -$10,881 / $5,129 / $4,872 | -$85,725 / -$3,193 / -$4,079 / -$4,399 |
| 20 | -$277,022 / -$5,192 / $4,814 / $8,600 | -$251,087 / -$99 / $3,894 / $6,080 | -$135,718 / -$259 / $6,191 / $7,043 | $9,203 / $1,605 / $0 / $1,605 |
| 22.5 | -$227,831 / -$4,147 / $5,964 / $9,369 | -$199,260 / -$1,947 / $4,824 / -$4,395 | -$128,523 / -$4,040 / $1,676 / $2,528 | TR=100 (build) |
| 30 | -$253,500 / -$11,135 / $6,519 / $1,020 | -$198,967 / -$1,460 / $9,499 / $9,188 | -$138,209 / -$2,915 / $2,801 / $3,653 | -$53,729 / -$4,256 / $3,051 / $8,652 |

Other keys on the TR=100 build (set minus TR=100, same four numbers):

| key | gap |
|---|---|
| break-even step: stop to entry once best >= 22.5 pt (0.5 R), trail unchanged | -$114,552 / -$16,113 / $3,710 / -$18,593 |
| time-step stop 30 min (ir ts: at 30 min a winner or flat trade gets its stop at entry; a loser leaves at market when back at entry) | -$429,170 / -$28,473 / $3,548 / -$17,746 |
| time-step stop 60 min | -$269,775 / -$24,843 / $2,482 / -$27,323 |

## fold A: trail grid (rows arm pt, columns distance in R of the stop)

| arm pt \ distance | 0.3 R | 0.5 R | 0.7 R | 1.0 R |
|---|---|---|---|---|
| 10 | -$92,673 / -$34,484 / $4,602 / -$28,322 | -$69,944 / -$23,934 / $3,147 / -$20,962 | -$67,448 / -$15,831 / $2,421 / -$3,578 | -$6,493 / -$5,743 / $3,125 / -$139 |
| 15 | -$107,757 / -$28,685 / $3,552 / -$21,848 | -$99,424 / -$19,580 / $4,337 / -$15,176 | -$76,241 / -$12,662 / $5,131 / -$2,280 | -$6,511 / -$4,974 / $3,125 / -$139 |
| 20 | -$42,449 / -$6,972 / -$1,033 / $2,799 | -$41,770 / -$1,880 / -$1,953 / -$1,072 | -$22,536 / $1,471 / $8,207 / $6,776 | $26,080 / $0 / $8,457 / $4,834 |
| 22.5 | -$39,587 / -$5,927 / $117 / $3,419 | -$43,507 / -$3,728 / -$1,023 / -$11,547 | -$33,827 / $2,579 / $5,590 / -$3,541 | TR=100 (build) |
| 30 | -$44,200 / -$12,916 / $672 / -$6,131 | -$33,456 / -$3,241 / $3,652 / $2,036 | -$35,175 / -$3,357 / $5,824 / -$569 | -$17,379 / -$6,037 / $5,799 / $1,514 |

Other keys on the TR=100 build (set minus TR=100, same four numbers):

| key | gap |
|---|---|
| break-even step: stop to entry once best >= 22.5 pt (0.5 R), trail unchanged | -$32,883 / -$17,894 / $1,255 / -$25,745 |
| time-step stop 30 min (ir ts: at 30 min a winner or flat trade gets its stop at entry; a loser leaves at market when back at entry) | -$132,802 / -$30,254 / $7,450 / -$19,869 |
| time-step stop 60 min | -$119,276 / -$18,723 / $3,240 / -$6,070 |

## fold B: trail grid (rows arm pt, columns distance in R of the stop)

| arm pt \ distance | 0.3 R | 0.5 R | 0.7 R | 1.0 R |
|---|---|---|---|---|
| 10 | -$254,977 / $8,773 / $11,415 / $15,722 | -$239,150 / $8,168 / $8,255 / $11,722 | -$169,870 / -$2,542 / $2,300 / $3,315 | -$125,655 / -$17,109 / -$8,470 / -$19,589 |
| 15 | -$258,085 / $5,416 / $9,781 / $11,779 | -$233,498 / $7,366 / $8,414 / $15,381 | -$162,849 / -$474 / $5,129 / $8,440 | -$79,213 / -$1,918 / -$4,079 / -$4,399 |
| 20 | -$234,573 / $3,502 / $9,971 / $8,600 | -$209,317 / $5,891 / $8,496 / $14,844 | -$113,182 / -$259 / $6,191 / $7,043 | -$16,878 / $1,605 / $0 / $1,605 |
| 22.5 | -$188,244 / $2,311 / $8,011 / $9,369 | -$155,753 / $2,620 / $7,121 / $11,159 | -$94,696 / -$4,040 / $1,676 / $2,528 | TR=100 (build) |
| 30 | -$209,300 / $5,103 / $11,871 / $13,364 | -$165,512 / $7,365 / $9,951 / $13,023 | -$103,034 / -$2,915 / $2,801 / $3,653 | -$36,349 / $1,940 / $3,051 / $8,652 |

Other keys on the TR=100 build (set minus TR=100, same four numbers):

| key | gap |
|---|---|
| break-even step: stop to entry once best >= 22.5 pt (0.5 R), trail unchanged | -$81,669 / -$9,090 / $3,710 / -$4,731 |
| time-step stop 30 min (ir ts: at 30 min a winner or flat trade gets its stop at entry; a loser leaves at market when back at entry) | -$296,368 / -$21,042 / $3,548 / -$17,746 |
| time-step stop 60 min | -$150,499 / -$24,843 / $2,482 / -$27,323 |

## L6M: trail grid (rows arm pt, columns distance in R of the stop)

| arm pt \ distance | 0.3 R | 0.5 R | 0.7 R | 1.0 R |
|---|---|---|---|---|
| 10 | -$69,168 / $4,469 / $733 / $2,023 | -$72,870 / $8,954 / $2,453 / $6,508 | -$68,033 / $8,665 / -$312 / $7,828 | -$39,738 / $7,021 / $2,005 / $4,593 |
| 15 | -$73,237 / $7,289 / $2,003 / $4,843 | -$62,937 / $6,244 / $1,013 / $3,798 | -$70,995 / $7,884 / -$1,267 / $5,438 | -$31,031 / $4,413 / $1,952 / $3,015 |
| 20 | -$53,210 / $5,869 / $930 / $3,423 | -$60,630 / $2,426 / $95 / -$20 | -$37,441 / $5,109 / -$1,267 / $2,663 | -$3,884 / $1,397 / $0 / $0 |
| 22.5 | -$45,339 / $9,570 / $2,003 / $8,598 | -$52,440 / $7,518 / $1,013 / $5,625 | -$45,456 / $4,086 / -$1,267 / $2,663 | TR=100 (build) |
| 30 | -$62,359 / $9,708 / $355 / $7,262 | -$76,065 / $6,458 / -$315 / $4,240 | -$54,456 / $4,446 / -$1,650 / $2,162 | -$14,275 / $405 / -$3,420 / -$978 |

Other keys on the TR=100 build (set minus TR=100, same four numbers):

| key | gap |
|---|---|
| break-even step: stop to entry once best >= 22.5 pt (0.5 R), trail unchanged | -$7,513 / $3,533 / $108 / $2,938 |
| time-step stop 30 min (ir ts: at 30 min a winner or flat trade gets its stop at entry; a loser leaves at market when back at entry) | -$88,865 / -$6,880 / -$1,098 / -$4,063 |
| time-step stop 60 min | -$43,467 / -$13,671 / -$6,553 / -$7,603 |

## L3M: trail grid (rows arm pt, columns distance in R of the stop)

| arm pt \ distance | 0.3 R | 0.5 R | 0.7 R | 1.0 R |
|---|---|---|---|---|
| 10 | -$29,863 / $4,469 / $733 / $2,023 | -$10,608 / $8,954 / $2,453 / $6,508 | -$11,455 / $8,665 / -$312 / $7,828 | -$24,409 / $7,021 / $2,005 / $4,593 |
| 15 | -$25,185 / $7,289 / $2,003 / $4,843 | $5,690 / $6,244 / $1,013 / $3,798 | -$6,247 / $7,884 / -$1,267 / $5,438 | -$16,180 / $4,413 / $1,952 / $3,015 |
| 20 | -$4,246 / $5,869 / $930 / $3,423 | $13,814 / $2,426 / $95 / -$20 | $1,483 / $5,109 / -$1,267 / $2,663 | -$8,135 / $1,397 / $0 / $0 |
| 22.5 | $8,787 / $9,570 / $2,003 / $8,598 | $14,171 / $8,059 / $1,013 / $5,625 | -$4,821 / $4,086 / -$1,267 / $2,663 | TR=100 (build) |
| 30 | $599 / $9,708 / $355 / $7,262 | -$2,597 / $6,458 / -$315 / $4,240 | -$10,364 / $4,446 / -$1,650 / $2,162 | -$3,447 / $405 / -$3,420 / -$978 |

Other keys on the TR=100 build (set minus TR=100, same four numbers):

| key | gap |
|---|---|
| break-even step: stop to entry once best >= 22.5 pt (0.5 R), trail unchanged | -$1,583 / $5,036 / $108 / $2,938 |
| time-step stop 30 min (ir ts: at 30 min a winner or flat trade gets its stop at entry; a loser leaves at market when back at entry) | -$30,768 / -$6,880 / -$1,098 / -$4,063 |
| time-step stop 60 min | -$36,423 / -$13,671 / -$6,553 / -$7,603 |

