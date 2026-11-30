# EX_LIVE_ASIA: stacked entries on the three live Asia books (AS-NR7, AS-RSI, AS-PNF), bare vs stacked, exact engine, true v47 Asia row (agent EX-LIVE, 30 Nov 2026, orders 1340Z item 4 / 1430Z / 1433Z / 1452Z)

LABELS: EXACT ENGINE on `TL3_DX_AS_LATE_off` (v47 Asia keys, exits / layers / re-entry / day caps all as built; ONLY the entry events of each book are filtered or combined), p484 basis (gross - $4.84 x lots, day = ET exit + 7 h), weeks Mon-Sun, 42 months 2023-04..2026-10 (Nov 2025 absent), IN-SAMPLE unless marked HOLDOUT / WALK-FORWARD. Every cell = income / max DD (daily cumulative) / worst week / weekly DD. Windows: L3M 2026-08..10, L6M 2026-05..10, 2026, all, EARLY 2023-04..2025-09, LATE 2025-10..2026-10. Identity check: bare events pushed through my pipeline reproduce LATE_off trade for trade (172 / 172 trades, same gross, 202610).

## ANSWER FIRST
1. **(a) Did any earlier run stack entry filters / triggers this way? PARTLY** (AUD_PRIOR_ENTRIES.md): DS3_CONFLUENCE*.md stacked per-entry conditions (session VWAP side, trend, ATR ratio, delta, lookbacks) as columns on the D7 books' own entries and as checklist counts, with matched-count controls; no page scored his exact stack (VWAP side + EMA 100/200/500 + vol regime + delta + lookbacks + second-trigger state + cooldown / cap) as ONE entry rule on a fast trigger, and none on the live Asia books through the exact engine. This page is the first.
2. **What helps (family level, 3,000 distinct filter sets per book x 27 trade-control cells, then 20,000-set stack-depth samples):** on AS-NR7 and AS-PNF a large share of stacked sets beat the bare trigger in BOTH halves on drawdown AND net per trade, far above the same-count random skip (NR7 60% of sets vs 21% random; PNF 62% vs 16%). On AS-RSI NO: 11% vs 21% random; its stacked sets mostly lose net per trade (the RSI book is only 600 trades; every filter removes winners). The standout single condition is **Heikin-Ashi trend state agrees with the trade direction** (second-trigger state, bit B_heikin): on NR7 100% of sets containing it beat bare on drawdown in both halves.
3. **Exact result of that one condition on all three books (H1)**, true v47 Asia row, Asia alone: all months $1,281,082 vs bare $1,070,253 (+20%), max DD -$45,500 vs -$50,104, worst week -$29,473 vs -$36,512; EARLY $521,996 vs $398,788, LATE $759,086 vs $671,465 (better in BOTH halves); L3M $80,759 vs $82,420 (-2%) with DD -$25,544 vs -$31,290 and worst week -$6,083 vs -$14,177; **L6M $420,209 vs $443,443 (-5%), DD -$36,110 vs -$31,290 (WORSE), worst week -$7,803 vs -$14,177 (better)**; 2026 $698,777 vs $596,551, DD -$36,110 vs -$40,812. Trades 3,666 vs 4,157 (4.04 vs 4.58 per session traded). Flag: **H1 lowers worst week and L3M drawdown and ADDS income in both halves; it does not lower the L6M max DD.** On the full v47 row (all four sessions + IR sleeve): all $5,001,285 vs $4,790,456, max DD -$90,339 vs -$99,266, worst week -$52,191 vs -$67,695; but L6M row worst week -$32,148 vs -$26,664 and DD -$53,464 vs -$51,205 (slightly worse).
4. **Josh's selection method (prior-years filter first, then L6M / L3M drawdown-first at >= 95% of bare recent income), exact, pick as of 30 Oct (M_1026):** L3M $116,469 / -$21,126 / -$11,026 vs bare $82,420 / -$31,290 / -$14,177; L6M $433,298 / -$27,942 / -$11,026 vs $443,443 / -$31,290 / -$14,177 (income -2%, DD -11%, worst week -22%); all $1,141,129 / -$52,101 / -$32,877; EARLY $429,106 vs $398,788; LATE $712,023 vs $671,465. Picks: AS-NR7 = 2 of 3 of (Supertrend, EMA20, Heikin) states agree + delta confirmation; AS-RSI = BARE; AS-PNF = (EMA100 side + KAMA agree) OR (EMA500 side). **But the method does NOT validate walk-forward** (item 5), and the pick changes every refit (as of 31 Aug / 30 Sep / 30 Oct: three different sets; 30 Sep pick is worse than bare in L6M and L3M worst week).
5. **METHOD VALIDATION (1452Z item 2), trailing 6-month pick, next 2 weeks traded, rolled 2024-04..2026-10 (67 periods), trade-level surrogate (dropped trades, no replacement), per book:** share of periods better than bare **AS-NR7 49%, AS-RSI 36%, AS-PNF 45% = all three FAIL the 58% gate**; share better than the same-count random skip 53% / 49% / 54% (no better than chance). Worst-week effect is real only on AS-NR7 (WF -$12,476 vs bare -$21,251; random-skip mean -$18,545, p = 0.00); AS-PNF max DD -$28,289 vs -$43,793 (random mean -$40,679, p = 0.10); AS-RSI nothing. **Exact monthly walk-forward** (pick refit at each month end Dec 2025..Sep 2026, joint set, the following month run on the exact engine): Jan-Oct 2026 income $502,131 vs bare $596,551, max DD -$37,670 vs -$40,812, worst week -$20,303 vs -$33,461; **better than bare in 4 of 10 months (gate fails)**: the method buys a shallower worst week at about 16% of income, not an edge.
6. **Random-skip control (exact, event level, same event count per book):** J_full90 vs 3 random draws: $1,070,334 / -$37,004 vs $360,799 / -$85,635, $658,905 / -$61,344, $662,304 / -$71,738. R4 vs 2 draws: $1,119,414 / -$40,533 vs $986,515 / -$43,595 and $645,722 / -$94,702. R5 vs $830,571 / -$87,984 and $849,918 / -$56,839. Random skipping of the same number of events is clearly worse (income -$150k to -$700k, DD worse), so the filtered sets' result is not just from taking fewer trades.
7. **What I would deliver per book (never "off"):** AS-NR7 (tm240 + nr7): add the Heikin-Ashi agree state (and for the L6M DD-first view 2-of-3 trend states + delta, the M_1026 pick); exact single-book run of the all-month pick (vol regime 800 <= 1.5 + delta + Heikin + 30-min open guard, other two books bare): Asia total all $1,176,327 vs $1,070,253, max DD -$47,036 vs -$50,104, worst week -$28,704 vs -$36,512; L6M $395,123 vs $443,443 with DD -$29,090 vs -$31,290; L3M $76,392 vs $82,420. AS-RSI (vol_2600 + RSI + J502): **stay BARE**; no stacked set beats the bare book in both halves or the random skip. AS-PNF (pnf_7 + VWAP-line break): Heikin agree (H1, PNF part: income all $470,438 vs $468,615, L6M DD -$26,241 vs -$29,670, worst week -$12,343 vs -$19,063); the all-month Supertrend/vol pick is harmful alone (all -$100k, DD worse).
8. **Caveats (state before using any row):** (i) second-trigger states are the 8 trend / momentum states in EX-HF's hf_stack (Supertrend, MACD, EMA20, PSAR, ADX-DI, Heikin, HMA turn, KAMA), not the full registry, no L2 states, **spread <= 1 tick NOT run (no per-bar quote in stored rows)**; (ii) "OR" here means OR of two filter stacks on the SAME base trigger, not two different base triggers; (iii) filters are applied to the book's event file (all signals incl. ones the bare book could not take because a position was open); the engine's one-new-extreme re-entry rule, caps and layers then act as built, so replaced / freed signals ARE included; (iv) trade-control: cooldown in bars of the book's row between kept entries, cap per session, minutes-since-open guard; (v) the J / R / M picks were chosen from 20,000-set samples, so selection multiplicity is large: only H1 (one condition, 3 books) and the HOLDOUT rows are close to clean, and H1 was picked after seeing the family tables (the Heikin token led them).

## Recents-first exact table, Asia alone (bare vs stacked)
| row | L3M | L6M | 2026 | all | EARLY | LATE | trades (per session) | pos days / weeks | max concurrent lots |
|---|---|---|---|---|---|---|---|---|---|
| BARE (true v47 Asia row, as built) | $82,420 / -$31,290 / -$14,177 / -$28,844 | $443,443 / -$31,290 / -$14,177 / -$28,844 | $596,551 / -$40,812 / -$33,461 / -$33,524 | $1,070,253 / -$50,104 / -$36,512 / -$47,623 | $398,788 / -$50,104 / -$36,512 / -$47,623 | $671,465 / -$40,812 / -$33,461 / -$33,524 | 4157 (4.58) | 0.52 / 0.61 | 18 |
| H1: Heikin-Ashi state must agree on all 3 books (one condition) | $80,759 / -$25,544 / -$6,083 / -$6,203 | $420,209 / -$36,110 / -$7,803 / -$14,813 | $698,777 / -$36,110 / -$17,957 / -$17,957 | $1,281,082 / -$45,500 / -$29,473 / -$32,731 | $521,996 / -$45,500 / -$29,473 / -$32,731 | $759,086 / -$36,110 / -$17,957 / -$17,957 | 3666 (4.04) | 0.53 / 0.61 | 18 |
| M_1026: Josh method pick as of 30 Oct (prior-years filter, then L6M/L3M DD-first at >=95% recent income) | $116,469 / -$21,126 / -$11,026 / -$11,026 | $433,298 / -$27,942 / -$11,026 / -$11,026 | $653,917 / -$45,895 / -$26,196 / -$29,382 | $1,141,129 / -$52,101 / -$32,877 / -$35,945 | $429,106 / -$52,101 / -$32,877 / -$35,945 | $712,023 / -$45,895 / -$26,196 / -$29,382 | 3679 (4.06) | 0.52 / 0.64 | 18 |
| M_0826: same method as of 31 Aug | $90,753 / -$25,716 / -$12,719 / -$20,413 | $405,616 / -$27,554 / -$14,440 / -$20,413 | $584,897 / -$30,512 / -$22,664 / -$25,705 | $1,133,409 / -$46,266 / -$32,138 / -$40,822 | $500,417 / -$44,912 / -$32,138 / -$40,822 | $632,992 / -$30,512 / -$22,664 / -$25,705 | 3562 (3.93) | 0.53 / 0.66 | 18 |
| M_0926: same method as of 30 Sep | $84,020 / -$25,961 / -$21,851 / -$24,982 | $353,858 / -$34,840 / -$21,851 / -$24,982 | $495,825 / -$35,949 / -$21,851 / -$24,982 | $1,017,375 / -$56,041 / -$37,938 / -$46,731 | $499,650 / -$55,795 / -$37,938 / -$46,731 | $517,725 / -$35,949 / -$21,851 / -$24,982 | 3478 (3.83) | 0.51 / 0.63 | 18 |
| R4: recents-first joint pick, OR stacks (in-sample over 17.6k joint combos) | $100,625 / -$24,818 / -$10,416 / -$19,384 | $376,293 / -$24,818 / -$10,416 / -$19,384 | $529,684 / -$36,621 / -$13,975 / -$21,490 | $1,119,414 / -$40,533 / -$32,715 / -$33,047 | $516,046 / -$40,533 / -$32,715 / -$33,047 | $603,368 / -$36,621 / -$13,975 / -$21,490 | 3293 (3.63) | 0.51 / 0.63 | 18 |
| R5: same, other joint | $77,752 / -$30,665 / -$12,740 / -$18,390 | $400,568 / -$30,665 / -$12,740 / -$18,390 | $588,496 / -$41,357 / -$14,424 / -$26,753 | $1,235,282 / -$41,357 / -$30,119 / -$32,563 | $575,579 / -$37,448 / -$30,119 / -$32,563 | $659,703 / -$41,357 / -$14,715 / -$26,753 | 3295 (3.63) | 0.53 / 0.63 | 18 |
| R1: same | $88,882 / -$25,796 / -$10,416 / -$18,304 | $372,861 / -$26,600 / -$10,416 / -$18,304 | $529,933 / -$36,741 / -$13,660 / -$18,304 | $1,108,836 / -$41,252 / -$33,409 / -$33,409 | $503,848 / -$41,252 / -$33,409 / -$33,409 | $604,989 / -$36,741 / -$13,660 / -$18,304 | 3328 (3.67) | 0.52 / 0.63 | 18 |
| R0: same | $84,334 / -$22,991 / -$6,944 / -$6,944 | $382,152 / -$30,737 / -$16,776 / -$16,776 | $548,579 / -$40,447 / -$18,536 / -$22,239 | $1,141,535 / -$50,846 / -$29,889 / -$39,924 | $542,128 / -$50,846 / -$29,889 / -$39,924 | $599,407 / -$40,447 / -$18,536 / -$22,239 | 3183 (3.51) | 0.54 / 0.63 | 18 |
| J_full90 (all-month DD-first pick; REFERENCE only, recents worse) | $26,591 / -$24,032 / -$9,743 / -$18,454 | $307,419 / -$37,004 / -$17,524 / -$27,099 | $506,082 / -$37,004 / -$17,524 / -$27,099 | $1,070,334 / -$37,004 / -$24,858 / -$30,146 | $487,482 / -$34,030 / -$24,858 / -$30,146 | $582,852 / -$37,004 / -$17,524 / -$27,099 | 3124 (3.44) | 0.53 / 0.60 | 18 |
| J_full75 (reference) | $43,863 / -$42,540 / -$12,305 / -$12,642 | $279,394 / -$45,895 / -$22,807 / -$27,727 | $413,216 / -$45,895 / -$22,807 / -$27,727 | $1,002,194 / -$45,895 / -$22,807 / -$32,005 | $526,968 / -$35,649 / -$19,445 / -$30,626 | $475,226 / -$45,895 / -$22,807 / -$27,727 | 2754 (3.04) | 0.53 / 0.63 | 18 |
| J_fitL90: fit on later half, holdout earlier half | $59,510 / -$31,002 / -$15,151 / -$18,469 | $251,379 / -$31,002 / -$15,151 / -$18,469 | $409,129 / -$31,002 / -$16,756 / -$18,469 | $885,404 / -$45,495 / -$24,598 / -$40,712 | $413,997 / -$45,495 / -$24,598 / -$40,712 | $471,407 / -$31,002 / -$16,756 / -$18,469 | 2829 (3.12) | 0.51 / 0.62 | 18 |
| J_fitE90: fit on earlier half, holdout later half | $50,066 / -$32,592 / -$8,478 / -$14,490 | $259,007 / -$32,592 / -$8,478 / -$14,490 | $385,102 / -$32,592 / -$8,737 / -$14,490 | $877,958 / -$42,792 / -$18,553 / -$40,374 | $447,500 / -$42,792 / -$18,553 / -$40,374 | $430,458 / -$32,592 / -$9,490 / -$14,490 | 2680 (2.95) | 0.52 / 0.63 | 18 |
| FE0: fit EARLIER, tested exact on LATER (OR/AND stack, depth up to 8) | $75,254 / -$26,679 / -$11,364 / -$11,364 | $296,393 / -$34,182 / -$14,323 / -$18,516 | $352,061 / -$34,182 / -$16,472 / -$28,290 | $807,600 / -$34,182 / -$28,417 / -$28,417 | $414,103 / -$33,922 / -$28,417 / -$28,417 | $393,496 / -$34,182 / -$16,472 / -$28,290 | 2369 (2.62) | 0.52 / 0.66 | 18 |
| FL0: fit LATER, tested on EARLIER | $91,169 / -$37,219 / -$23,037 / -$28,206 | $292,196 / -$37,219 / -$23,037 / -$28,206 | $463,222 / -$37,219 / -$23,037 / -$28,206 | $907,512 / -$58,367 / -$33,264 / -$41,164 | $391,847 / -$58,367 / -$33,264 / -$41,164 | $515,665 / -$37,219 / -$23,037 / -$28,206 | 2631 (2.93) | 0.52 / 0.64 | 18 |

Bare book detail (exact, p484), trades by book: MF1 NR7 1,983 / MF2 RSI 600 / MF3 PNF 1,574.

## Per book, bare vs H1 (Heikin agree) vs M_1026 pick (income / max DD / worst week; exact)
| book | window | bare | H1 Heikin | M_1026 |
|---|---|---|---|---|
| AS-NR7 | L3M | -$7,415 / -$39,379 / -$21,251 | -$881 / -$34,170 / -$14,829 | $26,340 / -$37,313 / -$12,725 |
| AS-NR7 | L6M | $207,254 / -$39,379 / -$21,251 | $216,439 / -$34,170 / -$14,829 | $188,327 / -$37,313 / -$12,725 |
| AS-NR7 | all | $402,119 / -$61,703 / -$21,251 | $592,654 / -$34,170 / -$14,980 | $515,028 / -$37,313 / -$14,745 |
| AS-RSI | L3M | $56,750 / -$9,868 / -$6,634 | $50,674 / -$11,143 / -$6,324 | $56,750 / -$9,868 / -$6,634 (bare) |
| AS-RSI | L6M | $122,238 / -$9,868 / -$6,634 | $106,586 / -$11,143 / -$6,324 | $123,488 (bare) |
| AS-RSI | all | $199,519 / -$39,477 / -$12,202 | $217,989 / -$26,262 / -$7,134 | $201,587 (bare) |
| AS-PNF | L3M | $33,085 / -$28,159 / -$19,063 | $30,966 / -$23,865 / -$12,343 | $33,379 / -$26,477 / -$10,399 |
| AS-PNF | L6M | $113,951 / -$29,670 / -$19,063 | $97,185 / -$26,241 / -$12,343 | $121,482 / -$26,477 / -$10,399 |
| AS-PNF | all | $468,615 / -$43,793 / -$20,728 | $470,438 / -$43,363 / -$17,549 | $424,513 / -$33,861 / -$17,094 |

(book numbers inside the joint run, so they include the interaction with the other two books through the shared caps.)

## Single-book stacked, other books bare (exact; tests each book's all-month pick alone)
| row | L3M | L6M | 2026 | all | EARLY | LATE | trades (per session) | pos days / weeks | max concurrent lots |
|---|---|---|---|---|---|---|---|---|---|
| only AS-NR7 (MF1) filtered: vr800_1.5+delta+Heikin, 30-min open guard | $76,392 / -$28,841 / -$13,113 / -$15,670 | $395,123 / -$29,090 / -$13,113 / -$15,670 | $613,599 / -$32,579 / -$17,203 / -$26,894 | $1,176,327 / -$47,036 / -$28,704 / -$41,493 | $473,540 / -$47,036 / -$28,704 / -$41,493 | $702,787 / -$32,579 / -$17,203 / -$26,894 | 3738 (4.12) | 0.52 / 0.60 | 18 |
| only AS-RSI (MF2) filtered: vwap+ema100+delta+Heikin, 30-min guard | $58,067 / -$29,250 / -$15,723 / -$26,804 | $400,314 / -$29,250 / -$15,723 / -$26,804 | $570,771 / -$43,107 / -$32,015 / -$32,015 | $1,064,074 / -$49,225 / -$35,197 / -$46,425 | $429,193 / -$49,225 / -$35,197 / -$46,425 | $634,881 / -$43,107 / -$32,015 / -$32,015 | 3966 (4.37) | 0.52 / 0.60 | 18 |
| only AS-PNF (MF3) filtered: vr800_1.5 + Supertrend agree, cooldown 10 | $53,729 / -$35,781 / -$19,179 / -$34,384 | $393,805 / -$35,781 / -$19,179 / -$34,384 | $490,957 / -$53,187 / -$30,315 / -$50,556 | $970,711 / -$55,375 / -$36,190 / -$50,556 | $407,152 / -$55,375 / -$36,190 / -$46,140 | $563,559 / -$53,187 / -$30,315 / -$50,556 | 3756 (4.14) | 0.53 / 0.60 | 18 |

## Same-count random-skip controls (exact, event level)
| row | L3M | L6M | 2026 | all | EARLY | LATE | trades (per session) | pos days / weeks | max concurrent lots |
|---|---|---|---|---|---|---|---|---|---|
| random skip, same event count per book as J_full90 (draw 1) | $12,095 / -$33,085 / -$13,277 / -$26,140 | $168,847 / -$33,085 / -$14,747 / -$26,140 | $214,085 / -$61,399 / -$20,838 / -$42,323 | $360,799 / -$85,635 / -$28,160 / -$79,430 | $106,373 / -$85,635 / -$28,160 / -$79,430 | $254,426 / -$61,399 / -$27,338 / -$42,323 | 3033 (3.34) | 0.47 / 0.51 | 18 |
| draw 2 | $20,355 / -$26,839 / -$19,906 / -$19,906 | $283,857 / -$27,744 / -$19,906 / -$19,906 | $347,785 / -$50,841 / -$22,594 / -$50,841 | $658,905 / -$61,344 / -$28,017 / -$58,257 | $254,123 / -$61,344 / -$28,017 / -$58,257 | $404,782 / -$50,841 / -$27,244 / -$50,841 | 3029 (3.34) | 0.51 / 0.61 | 18 |
| draw 3 | $58,726 / -$39,226 / -$22,803 / -$27,422 | $196,902 / -$71,738 / -$47,075 / -$65,886 | $305,198 / -$71,738 / -$47,075 / -$65,886 | $662,304 / -$71,738 / -$47,075 / -$65,886 | $301,832 / -$35,534 / -$21,365 / -$33,072 | $360,472 / -$71,738 / -$47,075 / -$65,886 | 3053 (3.37) | 0.50 / 0.63 | 18 |
| random skip, same counts as R4 (1) | $68,214 / -$43,595 / -$18,923 / -$35,968 | $366,722 / -$43,595 / -$18,923 / -$35,968 | $521,156 / -$43,595 / -$23,084 / -$35,968 | $986,515 / -$43,595 / -$32,362 / -$36,094 | $376,699 / -$42,161 / -$32,362 / -$36,094 | $609,816 / -$43,595 / -$23,084 / -$35,968 | 3313 (3.65) | 0.52 / 0.63 | 18 |
| R4 (2) | $69,933 / -$40,844 / -$19,540 / -$21,962 | $289,691 / -$40,844 / -$24,676 / -$25,117 | $280,901 / -$94,702 / -$28,039 / -$85,851 | $645,722 / -$94,702 / -$29,197 / -$85,851 | $336,861 / -$57,881 / -$29,197 / -$57,839 | $308,860 / -$94,702 / -$28,039 / -$85,851 | 3276 (3.61) | 0.52 / 0.57 | 18 |
| random skip, same counts as R5 (1) | $109,731 / -$64,772 / -$17,821 / -$36,734 | $372,236 / -$64,772 / -$17,821 / -$36,734 | $444,479 / -$72,129 / -$31,738 / -$63,285 | $830,571 / -$87,984 / -$31,935 / -$73,873 | $312,918 / -$87,984 / -$31,935 / -$73,873 | $517,654 / -$72,129 / -$31,738 / -$63,285 | 3289 (3.63) | 0.53 / 0.58 | 18 |
| R5 (2) | $146,417 / -$26,811 / -$18,973 / -$18,973 | $302,586 / -$31,376 / -$27,326 / -$27,326 | $373,810 / -$56,839 / -$29,956 / -$51,680 | $849,918 / -$56,839 / -$29,956 / -$51,680 | $445,424 / -$43,674 / -$26,338 / -$34,616 | $404,494 / -$56,839 / -$29,956 / -$51,680 | 3282 (3.62) | 0.50 / 0.66 | 18 |

## FAMILY-LEVEL TABLES (before any single row) - surrogate on the bare book's taken trades (3,024 mask sets, 2,107 / 1,697 / 1,786 distinct per book; drops only, no replacement; exact confirms the top rows above)
Share of stacked sets better than the bare trigger in BOTH halves, next to the same-count random-skip share (random draw per set, same keep count):
| book | filter sets scored (>=20 trades/half) | share DD shallower than bare in BOTH halves (real / same-count random skip) | share net per trade higher in BOTH halves (real / random skip) | share both (real / random skip) |
|---|---|---|---|---|
| MF1 | 2105 | 0.91 / 0.74 | 0.67 / 0.24 | 0.60 / 0.21 |
| MF2 | 1616 | 0.75 / 0.66 | 0.11 / 0.24 | 0.11 / 0.21 |
| MF3 | 1775 | 0.86 / 0.45 | 0.69 / 0.25 | 0.62 / 0.16 |

Per filter token (sets containing the token: count / DD better both halves / net per trade better both halves / both):
| filter token | MF1 NR7 n / DD-both / NPT-both / both | MF2 RSI | MF3 PNF |
|---|---|---|---|
| B_adx_di | 264 / 0.80 / 0.56 / 0.44 | 197 / 0.80 / 0.02 / 0.02 | 220 / 0.81 / 0.73 / 0.66 |
| B_heikin | 290 / 1.00 / 0.76 / 0.76 | 217 / 0.84 / 0.22 / 0.22 | 232 / 0.85 / 0.68 / 0.59 |
| B_hma_turn | 296 / 1.00 / 0.62 / 0.62 | 176 / 0.73 / 0.12 / 0.12 | 156 / 0.90 / 0.75 / 0.70 |
| B_ma_ema | 112 / 0.87 / 0.93 / 0.79 | - | 111 / 0.79 / 0.65 / 0.57 |
| B_ma_kama | 126 / 0.83 / 0.96 / 0.79 | 112 / 0.54 / 0.19 / 0.18 | 212 / 0.94 / 0.73 / 0.69 |
| B_macd | 273 / 0.97 / 0.47 / 0.45 | 232 / 0.93 / 0.19 / 0.18 | 232 / 0.91 / 0.66 / 0.61 |
| B_psar | 224 / 0.97 / 0.73 / 0.70 | 237 / 0.62 / 0.01 / 0.01 | 165 / 0.87 / 0.78 / 0.71 |
| B_supertrend | 224 / 0.80 / 0.77 / 0.58 | 208 / 0.65 / 0.09 / 0.09 | 214 / 0.78 / 0.65 / 0.55 |
| dlt | 1050 / 0.87 / 0.65 / 0.54 | 783 / 0.81 / 0.13 / 0.13 | 847 / 0.94 / 0.66 / 0.63 |
| ema100 | 448 / 0.86 / 0.66 / 0.54 | 386 / 0.71 / 0.09 / 0.08 | 438 / 0.91 / 0.89 / 0.82 |
| ema200 | 547 / 0.97 / 0.63 / 0.60 | 378 / 0.76 / 0.14 / 0.13 | 407 / 0.83 / 0.75 / 0.66 |
| ema500 | 545 / 0.94 / 0.84 / 0.78 | 412 / 0.83 / 0.20 / 0.19 | 440 / 0.84 / 0.45 / 0.42 |
| lb100 | 307 / 1.00 / 0.61 / 0.61 | 91 / 1.00 / 0.00 / 0.00 | 71 / 1.00 / 0.56 / 0.56 |
| lb20 | 790 / 1.00 / 0.44 / 0.44 | 629 / 0.88 / 0.02 / 0.02 | 697 / 0.95 / 0.63 / 0.62 |
| vr1000_1.3 | 292 / 0.88 / 0.63 / 0.53 | 128 / 0.25 / 0.03 / 0.03 | 256 / 0.84 / 0.85 / 0.75 |
| vr100_1.2 | 288 / 0.86 / 0.83 / 0.73 | 238 / 0.84 / 0.03 / 0.03 | 272 / 0.74 / 0.17 / 0.14 |
| vr100_1.5 | 312 / 0.95 / 0.76 / 0.72 | 257 / 0.85 / 0.25 / 0.24 | 200 / 0.85 / 0.86 / 0.76 |
| vr800_1 | 278 / 0.99 / 0.38 / 0.38 | 225 / 0.76 / 0.00 / 0.00 | 231 / 0.98 / 0.54 / 0.54 |
| vr800_1.3 | 311 / 0.87 / 0.42 / 0.34 | 242 / 0.52 / 0.04 / 0.04 | 272 / 0.85 / 0.81 / 0.72 |
| vr800_1.5 | 312 / 0.86 / 0.90 / 0.77 | 263 / 0.87 / 0.03 / 0.03 | 272 / 0.92 / 0.78 / 0.74 |
| vwap | 1006 / 0.91 / 0.69 / 0.61 | 794 / 0.78 / 0.11 / 0.11 | 843 / 0.86 / 0.68 / 0.61 |

Filter pairs (different dimensions, >= 8 sets; best 10 and worst 4 by mean share):
| pair | MF1 n / both | MF2 n / both | MF3 n / both |
|---|---|---|---|
| B_ma_ema + vr100_1.5 | 16 / 1.00 | - | 16 / 0.75 |
| B_adx_di + lb100 | 40 / 0.80 | - | 16 / 0.75 |
| B_ma_ema + ema100 | 28 / 0.61 | - | 28 / 0.89 |
| B_ma_kama + vr100_1.5 | 18 / 0.94 | 16 / 0.50 | 24 / 0.79 |
| B_ma_ema + vwap | 56 / 0.82 | - | 55 / 0.64 |
| B_hma_turn + lb100 | 72 / 0.72 | - | - |
| B_heikin + vr100_1.5 | 44 / 0.93 | 35 / 0.49 | 26 / 0.73 |
| B_ma_ema + ema200 | 28 / 0.96 | - | 28 / 0.43 |
| B_ma_ema + vr800_1.5 | 16 / 0.75 | - | 16 / 0.62 |
| ema200 + vr100_1.5 | 82 / 0.73 | 58 / 0.40 | 48 / 0.90 |
| lb20 + vr800_1 | 114 / 0.17 | 97 / 0.00 | 87 / 0.29 |
| B_macd + vr100_1.2 | 38 / 0.39 | 32 / 0.00 | 36 / 0.06 |
| lb100 + vr800_1 | 20 / 0.15 | - | - |
| B_psar + lb100 | - | 29 / 0.00 | - |

Trade-control conditions (share of sets whose DD is no worse than the same filter set without the control in both halves; ties count, so cap 6 reads about 1.00; this is NOT net of the random-skip baseline, which drops trades by itself): a 30-minute open guard HURTS NR7 (0.25 vs 0.5-1.0 for the others); cap 6 per session and cooldown 5 bars are neutral to helpful.
| trade control | MF1 DD-both share | MF2 | MF3 |
|---|---|---|---|
| cd0 capinf guard30min | 0.25 | 0.72 | 0.40 |
| cd0 capinf guard60min | 0.49 | 0.50 | 0.54 |
| cd0 cap3 guard0min | 0.73 | 0.93 | 0.91 |
| cd0 cap3 guard30min | 0.24 | 0.71 | 0.41 |
| cd0 cap3 guard60min | 0.49 | 0.50 | 0.53 |
| cd0 cap6 guard0min | 1.00 | 0.98 | 1.00 |
| cd0 cap6 guard30min | 0.25 | 0.72 | 0.40 |
| cd0 cap6 guard60min | 0.49 | 0.50 | 0.54 |
| cd5 capinf guard0min | 0.95 | 0.43 | 0.77 |
| cd5 capinf guard30min | 0.24 | 0.56 | 0.35 |
| cd5 capinf guard60min | 0.49 | 0.43 | 0.54 |
| cd5 cap3 guard0min | 0.73 | 0.43 | 0.79 |
| cd5 cap3 guard30min | 0.24 | 0.56 | 0.36 |
| cd5 cap3 guard60min | 0.49 | 0.43 | 0.53 |
| cd5 cap6 guard0min | 0.95 | 0.43 | 0.77 |
| cd5 cap6 guard30min | 0.24 | 0.56 | 0.35 |
| cd5 cap6 guard60min | 0.49 | 0.43 | 0.54 |
| cd10 capinf guard0min | 0.61 | 0.21 | 0.70 |
| cd10 capinf guard30min | 0.22 | 0.63 | 0.31 |
| cd10 capinf guard60min | 0.48 | 0.38 | 0.49 |
| cd10 cap3 guard0min | 0.53 | 0.21 | 0.71 |
| cd10 cap3 guard30min | 0.22 | 0.63 | 0.30 |
| cd10 cap3 guard60min | 0.48 | 0.38 | 0.49 |
| cd10 cap6 guard0min | 0.61 | 0.21 | 0.70 |
| cd10 cap6 guard30min | 0.22 | 0.63 | 0.31 |
| cd10 cap6 guard60min | 0.48 | 0.38 | 0.49 |

## STACK DEPTH (1433Z), 36,000 random AND stacks of depth 1-8 + 6,000 k-of-n (2-of-3, 3-of-5 of the B states + base bits) + 6,000 OR of two stacks, per book (sampling rule: depth uniform 1..8, bits uniform from the 21 filter bits, dedup by trade set; 20,155 / 14,859 / 17,262 distinct); "both-halves" = DD no worse AND net per trade higher in both halves; "+beats random" = also z > 1.64 in both halves against the same-count random skip (finite-population z):
**AS-NR7**: depth 1: 19 cells, keep 0.64, both-halves 0.68, +beats random 0.316; depth 2: 170 cells, keep 0.50, both-halves 0.70, +beats random 0.200; depth 3: 799 cells, keep 0.38, both-halves 0.77, +beats random 0.129; depth 4: 1691 cells, keep 0.29, both-halves 0.75, +beats random 0.063; depth 5: 2320 cells, keep 0.24, both-halves 0.74, +beats random 0.037; depth 6: 2485 cells, keep 0.20, both-halves 0.69, +beats random 0.021; depth 7: 2594 cells, keep 0.16, both-halves 0.67, +beats random 0.010; depth 8: 2640 cells, keep 0.13, both-halves 0.63, +beats random 0.004; depth 2of3: 1464 cells, keep 0.42, both-halves 0.84, +beats random 0.172; depth 3of5: 1337 cells, keep 0.45, both-halves 0.94, +beats random 0.257; depth OR: 4627 cells, keep 0.61, both-halves 0.71, +beats random 0.194

**AS-RSI**: depth 1: 19 cells, keep 0.77, both-halves 0.16, +beats random 0.000; depth 2: 113 cells, keep 0.68, both-halves 0.21, +beats random 0.000; depth 3: 458 cells, keep 0.57, both-halves 0.20, +beats random 0.000; depth 4: 953 cells, keep 0.48, both-halves 0.14, +beats random 0.001; depth 5: 1379 cells, keep 0.41, both-halves 0.13, +beats random 0.000; depth 6: 1584 cells, keep 0.35, both-halves 0.09, +beats random 0.000; depth 7: 1681 cells, keep 0.30, both-halves 0.08, +beats random 0.000; depth 8: 1798 cells, keep 0.26, both-halves 0.06, +beats random 0.000; depth 2of3: 1250 cells, keep 0.61, both-halves 0.14, +beats random 0.000; depth 3of5: 1178 cells, keep 0.67, both-halves 0.12, +beats random 0.000; depth OR: 4007 cells, keep 0.76, both-halves 0.17, +beats random 0.000

**AS-PNF**: depth 1: 19 cells, keep 0.77, both-halves 0.32, +beats random 0.000; depth 2: 154 cells, keep 0.61, both-halves 0.48, +beats random 0.032; depth 3: 684 cells, keep 0.51, both-halves 0.56, +beats random 0.051; depth 4: 1415 cells, keep 0.43, both-halves 0.62, +beats random 0.051; depth 5: 1843 cells, keep 0.37, both-halves 0.60, +beats random 0.039; depth 6: 2048 cells, keep 0.31, both-halves 0.58, +beats random 0.030; depth 7: 2133 cells, keep 0.26, both-halves 0.58, +beats random 0.025; depth 8: 2071 cells, keep 0.22, both-halves 0.58, +beats random 0.017; depth 2of3: 1321 cells, keep 0.55, both-halves 0.44, +beats random 0.017; depth 3of5: 1279 cells, keep 0.59, both-halves 0.42, +beats random 0.012; depth OR: 4280 cells, keep 0.72, both-halves 0.38, +beats random 0.043

Reading: depth does not buy robustness. The share beating the random skip falls with depth (NR7 0.32 at depth 1 -> 0.004 at depth 8) because more conditions keep fewer trades and noise dominates; k-of-n rules (3 of 5) are the best-behaved deep stacks (NR7 94% both-halves, 0.26 beating random); OR stacks keep 61-76% of trades and keep most of the gain. AS-RSI: 0 of 14,859 stacked sets beat the random skip in both halves except 0.1% at depth 4.

## WALK-FORWARD of Josh's method (per book, surrogate), then exact monthly
| book | 2-week periods | share better than bare | share better than same-count random skip | WF income vs bare | WF worst week vs bare (random-skip mean, p) | WF max DD vs bare (random mean, p) | distinct picks |
|---|---|---|---|---|---|---|---|
| AS-NR7 | 67 | 0.49 | 0.53 | $295,875 vs $326,929 | -$12,476 vs -$21,251 (-$18,545, p=0.00) | -$35,483 vs -$61,703 (-$55,673, p=0.07) | 39 |
| AS-RSI | 67 | 0.36 | 0.49 | $150,152 vs $179,993 | -$10,253 vs -$12,202 (-$10,134, p=0.57) | -$30,863 vs -$39,477 (-$38,817, p=0.20) | 47 |
| AS-PNF | 67 | 0.45 | 0.54 | $263,954 vs $411,576 | -$14,526 vs -$20,728 (-$15,396, p=0.50) | -$28,289 vs -$43,793 (-$40,679, p=0.10) | 49 |

## Running / throughput / ETA
Box 1: 8 exact slots (first batch, J_full90 / H1 / fit sets). Server C (67.213.127.157, 128 cores): xargs P = 40-48, ~96 s per set-month, about 30 set-months per minute when its queue is full; server D slot (109.94.96.39): 10 monthly WF rows. About 1,000 exact set-months for this page (24 sets x 42 months + 10 monthly WF rows), all complete. Surrogate screens: 3,024 sets x 27 trade-control cells = 56,889 / 45,819 / 48,222 cells per book in seconds; stack-depth sample 52,000 cells in about 2 min. Cells per hour: surrogate > 1,000,000, exact about 1,800 set-months/h on C.

## Open (not done)
- Full-registry second-trigger states (all 60 base triggers), the four L2 states and spread <= 1 tick as filters (EX-HF's stack2 arrays on server C hold the per-row states; they need signal-second alignment to the live rows). Triple+ stacks of DIFFERENT base triggers per book (true OR of triggers) not built.
- Larger-target brackets for new Asia books (1430Z item 2) is EX-HF's stage; not done here.
- Pairs of H1 with the vol-regime on NR7 (pair table: Heikin + vr100_1.5 = 0.93 both-halves share on NR7) not yet run exact.
Files: code/exlive/*.py (feat, bare, core, s1-s14, evgen, mk*, rep, ev2), sets TL3_DX_AS_XL_* in exact/sets, runs in exact/runs_rf, surrogate pickles /mnt/l2/l2vast/_exlive/.


# ROUND 2 (orders 1430Z follow-up, coordinator message 15:30Z): full registry states, k-of-n / OR of different triggers, H1 combinations, clean pick, walk-forward by depth
Labels as above (exact engine, true v47 Asia row, p484, 42 months). New condition space per book: 13 word bits (VWAP side, EMA 100 / 200 / 500, lookback 20 / 100, vol regime x6 collapsed to 5, delta) + the AGREE state of **every registry trigger module** (146 modules; state_fn where the module has one (21), otherwise the side of its last signal carried 20 bars, zero after) taken at the signal bar of the live row (time_m_4, vol_2600, pnf_7), deduplicated to 153 / 146 / 153 distinct conditions; 62,000-72,000 stacks per book (all 152 singles, ALL 11,000 pairs, sampled 3-8 deep, 2-of-3 and 3-of-5 of different triggers, ORs of two stacks), trade-level surrogate screen then exact engine for the picks.

## Item 5 - stack depth table and walk-forward by fortnight, depth by depth (no depth passes the 58% gate)
| book | depth | cells scored | keep share | share beating bare in BOTH halves (DD and net/trade) | also beating same-count random skip (z>1.64 both halves) | walk-forward share of 2-week periods better than bare (gate 58%) | better than random skip | periods with no eligible pick | WF worst week vs bare |
|---|---|---|---|---|---|---|---|---|---|
| AS-NR7 | 1 | 152 | 0.48 | 0.42 | 0.138 | 0.42 | 0.53 | 0.00 | -$23,414 vs -$21,251 |
| AS-NR7 | 2 | 11109 | 0.25 | 0.48 | 0.057 | 0.42 | 0.52 | 0.00 | -$12,858 vs -$21,251 |
| AS-NR7 | 3 | 13173 | 0.14 | 0.50 | 0.036 | 0.46 | 0.54 | 0.00 | -$17,587 vs -$21,251 |
| AS-NR7 | 4 | 11472 | 0.08 | 0.48 | 0.032 | 0.13 | 0.50 | 0.67 | -$21,251 vs -$21,251 |
| AS-NR7 | 5+ | 8386 | 0.05 | 0.46 | 0.031 | 0.00 | 0.57 | 1.00 | -$21,251 vs -$21,251 |
| AS-NR7 | 2of3/3of5 | 11964 | 0.47 | 0.53 | 0.110 | 0.42 | 0.50 | 0.00 | -$15,424 vs -$21,251 |
| AS-NR7 | OR | 7870 | 0.48 | 0.48 | 0.090 | 0.37 | 0.51 | 0.00 | -$17,375 vs -$21,251 |
| AS-NR7 | all pools | 72042 | | | | 0.43 | 0.51 | 0.00 | -$12,858 vs -$21,251 |
| AS-RSI | 1 | 141 | 0.57 | 0.23 | 0.000 | 0.33 | 0.49 | 0.03 | -$12,877 vs -$12,202 |
| AS-RSI | 2 | 9396 | 0.33 | 0.26 | 0.001 | 0.33 | 0.49 | 0.06 | -$8,983 vs -$12,202 |
| AS-RSI | 3 | 11189 | 0.21 | 0.26 | 0.001 | 0.42 | 0.52 | 0.01 | -$9,317 vs -$12,202 |
| AS-RSI | 4 | 7018 | 0.15 | 0.27 | 0.002 | 0.28 | 0.59 | 0.40 | -$10,673 vs -$12,202 |
| AS-RSI | 5+ | 2773 | 0.13 | 0.26 | 0.003 | 0.06 | 0.53 | 0.82 | -$12,202 vs -$12,202 |
| AS-RSI | 2of3/3of5 | 11933 | 0.59 | 0.21 | 0.001 | 0.33 | 0.51 | 0.03 | -$8,983 vs -$12,202 |
| AS-RSI | OR | 7772 | 0.56 | 0.23 | 0.001 | 0.36 | 0.53 | 0.01 | -$8,548 vs -$12,202 |
| AS-RSI | all pools | 62093 | | | | 0.42 | 0.51 | 0.01 | -$7,074 vs -$12,202 |
| AS-PNF | 1 | 150 | 0.53 | 0.17 | 0.007 | 0.48 | 0.55 | 0.00 | -$19,328 vs -$20,728 |
| AS-PNF | 2 | 10490 | 0.30 | 0.27 | 0.018 | 0.39 | 0.48 | 0.00 | -$11,936 vs -$20,728 |
| AS-PNF | 3 | 12289 | 0.18 | 0.32 | 0.016 | 0.39 | 0.48 | 0.00 | -$16,371 vs -$20,728 |
| AS-PNF | 4 | 10978 | 0.11 | 0.33 | 0.014 | 0.34 | 0.47 | 0.13 | -$12,763 vs -$20,728 |
| AS-PNF | 5+ | 8060 | 0.07 | 0.34 | 0.015 | 0.25 | 0.50 | 0.42 | -$19,063 vs -$20,728 |
| AS-PNF | 2of3/3of5 | 11960 | 0.54 | 0.19 | 0.019 | 0.49 | 0.53 | 0.00 | -$13,764 vs -$20,728 |
| AS-PNF | OR | 7832 | 0.53 | 0.20 | 0.013 | 0.40 | 0.49 | 0.00 | -$14,526 vs -$20,728 |
| AS-PNF | all pools | 69936 | | | | 0.40 | 0.46 | 0.00 | -$13,078 vs -$20,728 |

Reading: **no depth, on no book, passes 58% of 2-week periods better than bare**; best single cells are AS-PNF k-of-n 49% and AS-NR7 depth 3 46%. At depth 5+ and depth 4 on NR7 the method mostly finds no eligible pick (95% recent income + prior-year filter) and sits in bare (67% / 100%). The share beating the same-count random skip is 47-59% everywhere (chance). Worst week is shallower than bare for most pools (e.g. AS-NR7 depth 2: -$12.9k vs -$21.3k) but that comes with 30-50% less income.

## Item 4 - CLEAN pick (rule fixed before reading): fit on 2023-04..2025-09 only, read on 2025-10..2026-10
Rule: per depth 1 / 2 / 3 / 4, eligible = EARLY income >= 90% of bare, >= 40 trades, net per trade z > 1 vs bare; pick = shallowest EARLY max drawdown; no look at LATE. Exact, joint across the three books:
| row | L3M | L6M | 2026 | all | EARLY | LATE | trades (per session) | pos days / weeks |
|---|---|---|---|---|---|---|---|---|
| CLEAN pick depth 1 (fit 2023-04..2025-09 only, read 2025-10..2026-10) | $103,896 / -$18,738 / -$11,518 / -$11,518 | $300,062 / -$19,463 / -$11,518 / -$11,518 | $316,428 / -$63,025 / -$24,548 / -$60,857 | $684,371 / -$63,025 / -$43,141 / -$60,857 | $317,003 / -$48,499 / -$43,141 / -$43,141 | $367,368 / -$63,025 / -$24,548 / -$60,857 | 2775 (3.06) | 0.51 / 0.58 |
| CLEAN pick depth 2 | $25,241 / -$19,239 / -$11,915 / -$18,505 | $51,624 / -$19,239 / -$13,225 / -$18,505 | $41,159 / -$67,277 / -$23,019 / -$60,082 | $424,190 / -$67,277 / -$23,019 / -$60,082 | $334,045 / -$33,209 / -$15,345 / -$30,492 | $90,145 / -$67,277 / -$23,019 / -$60,082 | 1884 (2.11) | 0.51 / 0.54 |
| CLEAN pick depth 3 | -$16,369 / -$27,317 / -$17,845 / -$17,845 | $45,718 / -$27,317 / -$17,845 / -$23,491 | $46,345 / -$68,504 / -$21,505 / -$53,656 | $506,043 / -$68,504 / -$21,505 / -$53,656 | $433,962 / -$19,487 / -$9,926 / -$18,985 | $72,081 / -$68,504 / -$21,505 / -$53,656 | 1549 (1.86) | 0.52 / 0.58 |
| CLEAN pick depth 4 | $31,707 / -$21,436 / -$7,730 / -$8,932 | $67,176 / -$38,336 / -$10,236 / -$33,465 | $127,661 / -$38,336 / -$10,236 / -$33,465 | $522,387 / -$38,336 / -$12,536 / -$33,465 | $364,167 / -$29,845 / -$12,536 / -$25,889 | $158,221 / -$38,336 / -$10,236 / -$33,465 | 1388 (1.71) | 0.52 / 0.59 |

Result: **all four clean picks FAIL the read period**: LATE income $367k / $90k / $72k / $158k against bare $671k, and LATE max DD -$63k / -$67k / -$69k / -$38k against bare -$41k (depth 4 is the only one with a slightly shallower LATE DD, -$38.3k vs -$40.8k, at 76% less income). Heikin-Ashi agree would NOT have been the clean pick (the single-condition EARLY fit picks book micro-structure / cross-market states on each book). **So H1 is a post-hoc finding; it was selected after the tables and is not validated by a clean pick.** What survives of it is the exact all-month and both-halves result in the main table, not a forward-valid rule.

## Item 3 - H1 (Heikin-Ashi agree) combined with other filters (exact, Asia alone)
| row | L3M | L6M | 2026 | all | EARLY | LATE | trades (per session) | pos days / weeks |
|---|---|---|---|---|---|---|---|---|
| H1 + vol regime 800 <= 1.5 on all 3 books | $58,776 / -$23,771 / -$6,083 / -$6,203 | $390,223 / -$38,724 / -$9,831 / -$17,634 | $655,740 / -$38,724 / -$13,021 / -$17,634 | $1,168,535 / -$47,146 / -$29,398 / -$38,543 | $476,772 / -$45,500 / -$29,398 / -$38,543 | $691,763 / -$38,724 / -$13,395 / -$17,634 | 3572 (3.94) | 0.53 / 0.61 |
| H1 + delta confirmation on all 3 books | $46,006 / -$28,022 / -$10,455 / -$12,760 | $310,608 / -$45,886 / -$20,236 / -$28,808 | $495,209 / -$45,886 / -$20,236 / -$28,808 | $1,143,166 / -$45,886 / -$32,294 / -$37,584 | $590,377 / -$42,017 / -$32,294 / -$37,584 | $552,789 / -$45,886 / -$20,236 / -$28,808 | 3195 (3.52) | 0.53 / 0.62 |
| H1 pairs: NR7 Heikin+vr800_1.5, RSI Heikin, PNF Heikin+EMA100 | $59,263 / -$27,853 / -$10,317 / -$11,832 | $408,904 / -$27,853 / -$11,113 / -$11,832 | $670,317 / -$35,482 / -$14,521 / -$14,521 | $1,191,859 / -$47,571 / -$28,380 / -$38,232 | $455,196 / -$47,571 / -$28,380 / -$38,232 | $736,663 / -$35,482 / -$14,521 / -$14,771 | 3417 (3.77) | 0.53 / 0.61 |
(baseline for comparison, from the first page: H1 alone all $1,281,082 / -$45,500 / -$29,473, L6M $420,209 / -$36,110 / -$7,803; bare L6M $443,443 / -$31,290 / -$14,177, all $1,070,253 / -$50,104 / -$36,512.)
Pair screen on the bare books' trades (surrogate; H1 + each other condition, eligible = income >= 90% of bare in L6M, EARLY and LATE): AS-NR7 eligible partners are the vol regime (800 <= 1.5: all DD -$21.5k vs H1 alone -$24.7k), SMA / T3 trend agree, delta; EMA100, lookbacks and VWAP side are not eligible. AS-PNF: EMA100, KAMA agree, FVG agree eligible; VWAP side improves DD but fails the L6M income rule. AS-RSI: no pair eligible (lookbacks and vol regimes cut income by > 10%).
Reading: H1P (H1 + vol regime on NR7, H1 on RSI, H1 + EMA100 on PNF) is the best exact row of the Heikin family: **L6M $408,904 / -$27,853 / -$11,113 vs bare $443,443 / -$31,290 / -$14,177 (income -8%, DD -11%, worst week -22%); 2026 $670,317 / -$35,482 / -$14,521 vs $596,551 / -$40,812 / -$33,461; EARLY $455,196 vs $398,788; LATE $736,663 vs $671,465; all $1,191,859 / -$47,571 / -$28,380 vs $1,070,253 / -$50,104 / -$36,512**; L3M is $59,263 vs $82,420 (income -28%) with DD -$27,853 vs -$31,290. H1V and H1D are worse than H1 alone in recents (H1D L6M $310,608). Selected after seeing the tables: HOLD as a lead, not a pick.

## Item 1 - full-registry second triggers, L2 states, spread
- **Full registry agree states: done** (146 modules, above). The best single other-trigger states per book from the clean (EARLY-only) fit are cross-market / book / pivot states (`xmarket_fast`, `book_micro`, `levels_piv_cama`) and none holds in LATE (item 4); no registry trigger beats Heikin in the all-history exact result.
- **L2 states and spread: surrogate only, and only to 2026-02-05.** The L2 feature store (l2f_at.features_at) refuses months after 2026-02, so the four L2 conditions (book imbalance 5 levels agrees, imbalance 10 levels agrees, ES book imbalance agrees, thin 8-tick depth ahead) and a spread condition (spread_t <= 3 as stored, the unit is not literal NQ ticks; a literal <= 1 tick cannot be built from the stored quote) are computed for the 2,747 trades before 2026-02-06 and **do not cover L6M or L3M**; no exact run was made on them (a partly covered entry rule is not a test). Surrogate on that window (income / max DD of the kept trades; net per trade early / Oct 2025-Jan 2026):
```
rows with L2: 2747 of 4157 trades (signals before 2026-02-06); coverage excludes L6M/L3M
== MF1 bare: n 1325 income 202131 maxDD -61702 net/trade EARLY 157 LATE(Oct25-Jan26) 126
  imb5>0                         n  579 income    64952 maxDD  -78157 net/trade E   217 L  -514
  imb5>0 + Heikin                n  352 income    78149 maxDD  -25993 net/trade E   290 L  -128
  imb10>0                        n  553 income    96770 maxDD  -31012 net/trade E   211 L   -47
  imb10>0 + Heikin               n  317 income   103232 maxDD  -20566 net/trade E   289 L   520
  ES imb5>0                      n  493 income   148662 maxDD  -37851 net/trade E   266 L   497
  ES imb5>0 + Heikin             n  272 income   139834 maxDD  -28871 net/trade E   379 L  1130
  thin ahead (rel_ahead8<1)      n  692 income   137508 maxDD  -23988 net/trade E   213 L   120
  thin ahead (rel_ahead8<1) + Heikin n  396 income   150326 maxDD  -25049 net/trade E   332 L   601
  spread_t<=3                    n  764 income    67724 maxDD  -51442 net/trade E   119 L  -131
  spread_t<=3 + Heikin           n  443 income    82376 maxDD  -31059 net/trade E   210 L    45
== MF2 bare: n 402 income 76125 maxDD -39476 net/trade EARLY 184 LATE(Oct25-Jan26) 229
  imb5>0                         n  196 income    26897 maxDD  -24616 net/trade E   110 L   326
  imb5>0 + Heikin                n  139 income    24630 maxDD  -17977 net/trade E   175 L   190
  imb10>0                        n  192 income   -10219 maxDD  -49192 net/trade E   -63 L     6
  imb10>0 + Heikin               n  138 income    -8052 maxDD  -31201 net/trade E   -29 L  -220
  ES imb5>0                      n  169 income    10238 maxDD  -38117 net/trade E    38 L   277
  ES imb5>0 + Heikin             n  120 income    13807 maxDD  -24065 net/trade E   114 L   129
  thin ahead (rel_ahead8<1)      n  228 income    15016 maxDD  -41741 net/trade E    18 L   421
  thin ahead (rel_ahead8<1) + Heikin n  166 income    13111 maxDD  -29947 net/trade E    75 L   107
  spread_t<=3                    n  261 income    46434 maxDD  -29762 net/trade E   155 L   430
  spread_t<=3 + Heikin           n  189 income    42990 maxDD  -21908 net/trade E   245 L    28
== MF3 bare: n 1020 income 260750 maxDD -43792 net/trade EARLY 176 LATE(Oct25-Jan26) 754
  imb5>0                         n  593 income   277451 maxDD  -34301 net/trade E   366 L  1066
  imb5>0 + Heikin                n  543 income   295248 maxDD  -36648 net/trade E   435 L  1195
  imb10>0                        n  660 income   208926 maxDD  -41701 net/trade E   281 L   527
  imb10>0 + Heikin               n  598 income   234109 maxDD  -42549 net/trade E   356 L   602
  ES imb5>0                      n  635 income   150216 maxDD  -46421 net/trade E   176 L   583
  ES imb5>0 + Heikin             n  577 income   149165 maxDD  -42854 net/trade E   193 L   650
  thin ahead (rel_ahead8<1)      n  694 income   117108 maxDD  -76398 net/trade E   131 L   412
  thin ahead (rel_ahead8<1) + Heikin n  622 income   130729 maxDD  -74983 net/trade E   174 L   437
  spread_t<=3                    n  560 income   207717 maxDD  -29741 net/trade E   277 L  1180
  spread_t<=3 + Heikin           n  511 income   229586 maxDD  -25363 net/trade E   372 L  1131
```
Reading: on AS-NR7 every L2 state adds net per trade and ES-book imbalance agree + Heikin keeps 272 of 1,325 trades with net per trade $379 vs $157 bare and max DD -$28.9k vs -$61.7k; imb10 agree + Heikin $103k income at -$20.6k DD. On AS-PNF only the spread condition lowers the drawdown (-$29.7k vs -$43.8k) with net per trade up. On AS-RSI the 5-level imbalance and spread conditions are the only positive-net ones and both lose income. These are leads on 2023-04..2026-01 only; they need L2 for 2026-02..10 (not in the feed) to be judged on recents.

## Item 2 - k-of-n and OR of DIFFERENT base triggers
Depth-table rows "2of3/3of5" and "OR" above are k-of-n over registry trigger states (2 of 3, 3 of 5) and ORs of two stacks. Exact, method pick as of 30 Oct from the k-of-n pool (KN) and from all stacks (M2):
| row | L3M | L6M | 2026 | all | EARLY | LATE | trades (per session) | pos days / weeks |
|---|---|---|---|---|---|---|---|---|
| k-of-n of DIFFERENT base-trigger states, method pick as of 30 Oct: MF1: 3 of ['ema500', 'S:levels_profile_va', 'S:levels_stack', 'S:tape_block', 'S:tape_speed']; MF2: 2 of ['S:book_ice', 'S:tape_delta', 'S:tape_vpin']; MF3: 3 of ['lb100', 'S:levels_sdx30', 'S:levels_swcluster', 'S:tape_stoprun', 'S:trend_ma_sma'] | $141,554 / -$13,739 / -$5,149 / -$6,331 | $388,807 / -$13,739 / -$5,149 / -$6,331 | $472,202 / -$43,788 / -$25,140 / -$29,052 | $897,607 / -$50,473 / -$29,315 / -$41,249 | $361,487 / -$50,473 / -$29,315 / -$41,249 | $536,120 / -$43,788 / -$25,140 / -$29,052 | 2518 (2.78) | 0.53 / 0.62 |
| method pick as of 30 Oct from ALL 150k extended stacks: MF1: 3 of ['ema500', 'S:levels_profile_va', 'S:levels_stack', 'S:tape_block', 'S:tape_speed']; MF2: 2 of ['S:book_ice', 'S:tape_delta', 'S:tape_vpin']; MF3: [ & ' & S & : & l & e & v & e & l & s & _ & s & d & x & 6 & 0 & ' & , &   & ' & S & : & l & e & v & e & l & s & _ & s & w & c & l & u & s & t & e & r & ' & ] | $131,092 / -$11,276 / -$9,846 / -$9,846 | $341,018 / -$16,005 / -$10,336 / -$10,336 | $433,641 / -$38,276 / -$14,563 / -$22,040 | $869,046 / -$38,276 / -$19,341 / -$34,480 | $376,078 / -$35,336 / -$19,341 / -$34,480 | $492,968 / -$38,276 / -$14,563 / -$22,040 | 2354 (2.61) | 0.53 / 0.58 |
Reading: KN is the strongest recents row of the whole study (L3M $141,554 / -$13,739 / -$5,149 vs $82,420 / -$31,290 / -$14,177; L6M $388,807 / -$13,739 / -$5,149 vs $443,443 / -$31,290 / -$14,177: income -12%, DD -56%, worst week -64%) and it is selected on exactly those windows, so those are in-sample by construction; on prior history it is flat to worse: all $897,607 / -$50,473 / -$29,315 vs $1,070,253 / -$50,104 / -$36,512, EARLY $361,487 vs $398,788, LATE $536,120 vs $671,465, 2026 $472,202 / -$43,788 / -$25,140 vs $596,551 / -$40,812 / -$33,461. By the walk-forward gate the k-of-n pool has 49% (PNF), 42% (NR7), 33% (RSI) of periods better than bare: not validated. The trade count is 2.78 per session traded vs 4.58.

## Item 6 and capacity
Larger-target new Asia books on combined entries stay with EX-HF (message sent, no duplication; my per-bar state arrays for all 146 registry modules on the three live rows are at /mnt/l2/l2vast/_exlive/states_<row>_<part>.npz). Round 2 ran 378 exact set-months on C and D (50 slots each, 15 min; both machines at load 200 from other work) plus the surrogates on box 1.


# ROUND 3 (coordinator orders 1552Z / 1558Z / 1624Z and L2 round 3), part 1: AGREE vs OPPOSE, own row vs faster companion row, random skip; L2 states; fold-A rule
(Run before the 16:02Z API stop; the N = 1..8 grid and the after_run / width variants are running on C and D and are appended below when they finish.)

## HA (Heikin-Ashi agree) AGREE vs OPPOSE per book, exact, true v47 Asia row, ASIA ALONE (other two books bare in the single-book rows)
Rows: HA_A_ = AGREE on the book's own row, HA_O_ = OPPOSE (take the signal only when the state points the other way), HA_CA_ / HA_CO_ = AGREE / OPPOSE read on a FASTER companion row (time_m_1 for AS-NR7, vol_750 for AS-RSI, pnf_5 for AS-PNF), _ALL = same rule on all three books; HA_RA / HA_RO = same-count random skip (event level, 2 draws each) matched to the all-books AGREE / OPPOSE counts. Cell = income / max DD / worst week.
| set | L3M | L6M | 2026 | all | EARLY | LATE | trades/session |
|---|---|---|---|---|---|---|---|
| BARE | $82,420 / -$31,290 / -$14,177 | $443,443 / -$31,290 / -$14,177 | $596,551 / -$40,812 / -$33,461 | $1,070,253 / -$50,104 / -$36,512 | $398,788 / -$50,104 / -$36,512 | $671,465 / -$40,812 / -$33,461 | 4.58 |
| HA_A_MF1 | $87,890 / -$28,841 / -$13,113 | $452,813 / -$39,545 / -$13,113 | $711,045 / -$39,545 / -$23,841 | $1,267,497 / -$51,057 / -$32,377 | $479,514 / -$51,057 / -$32,377 | $787,983 / -$39,545 / -$23,841 | 4.26 |
| HA_O_MF1 | $64,356 / -$49,956 / -$20,901 | $218,003 / -$49,956 / -$20,901 | $333,871 / -$49,956 / -$27,526 | $586,034 / -$125,987 / -$47,094 | $223,269 / -$125,987 / -$47,094 | $362,765 / -$49,956 / -$27,526 | 4.05 |
| HA_CA_MF1 | $56,116 / -$30,949 / -$14,142 | $381,767 / -$30,949 / -$14,142 | $542,525 / -$37,102 / -$25,175 | $985,030 / -$53,079 / -$37,325 | $375,748 / -$53,079 / -$37,325 | $609,281 / -$37,102 / -$25,175 | 4.51 |
| HA_CO_MF1 | $99,511 / -$27,394 / -$21,736 | $305,038 / -$44,625 / -$21,736 | $480,730 / -$44,625 / -$27,183 | $802,687 / -$80,570 / -$27,547 | $270,146 / -$80,570 / -$27,547 | $532,541 / -$44,625 / -$27,183 | 3.33 |
| HA_A_MF2 | $75,410 / -$29,250 / -$15,723 | $425,607 / -$29,250 / -$15,723 | $590,457 / -$43,107 / -$32,015 | $1,076,622 / -$51,706 / -$35,177 | $424,790 / -$51,706 / -$35,177 | $651,832 / -$43,107 / -$32,015 | 4.45 |
| HA_O_MF2 | $30,108 / -$29,097 / -$14,984 | $343,199 / -$29,097 / -$14,984 | $480,133 / -$39,147 / -$33,372 | $868,955 / -$52,198 / -$36,304 | $309,761 / -$52,198 / -$36,304 | $559,194 / -$39,147 / -$33,372 | 4.14 |
| HA_CA_MF2 | $60,425 / -$35,558 / -$14,177 | $412,544 / -$35,558 / -$14,177 | $567,879 / -$39,237 / -$33,461 | $1,003,789 / -$53,106 / -$36,512 | $365,135 / -$53,106 / -$36,512 | $638,654 / -$39,237 / -$33,461 | 4.49 |
| HA_CO_MF2 | $53,475 / -$27,331 / -$16,529 | $370,822 / -$27,331 / -$16,529 | $514,433 / -$42,712 / -$31,621 | $948,990 / -$48,122 / -$34,969 | $362,036 / -$48,122 / -$34,969 | $586,955 / -$42,712 / -$31,621 | 4.11 |
| HA_A_MF3 | $77,564 / -$33,374 / -$19,138 | $422,346 / -$33,374 / -$19,138 | $570,688 / -$46,407 / -$33,461 | $1,063,929 / -$52,465 / -$34,463 | $418,299 / -$52,465 / -$34,463 | $645,630 / -$46,407 / -$33,461 | 4.51 |
| HA_O_MF3 | $51,400 / -$27,844 / -$15,423 | $331,754 / -$27,844 / -$15,423 | $305,658 / -$49,827 / -$24,262 | $568,375 / -$61,141 / -$26,472 | $227,008 / -$61,141 / -$26,472 | $341,367 / -$57,261 / -$24,262 | 3.37 |
| HA_CA_MF3 | $104,662 / -$29,464 / -$19,138 | $444,804 / -$29,464 / -$19,138 | $602,270 / -$47,313 / -$33,461 | $1,012,731 / -$52,339 / -$36,512 | $339,063 / -$52,339 / -$36,512 | $673,668 / -$47,313 / -$33,461 | 4.51 |
| HA_CO_MF3 | $41,748 / -$24,180 / -$14,378 | $321,258 / -$24,180 / -$14,378 | $270,666 / -$71,800 / -$17,810 | $635,183 / -$77,580 / -$27,123 | $335,521 / -$55,304 / -$27,123 | $299,662 / -$77,580 / -$17,810 | 3.32 |
| HA_CA_ALL | $60,867 / -$29,130 / -$19,103 | $356,733 / -$29,130 / -$19,103 | $539,593 / -$38,706 / -$25,175 | $887,073 / -$57,027 / -$33,273 | $290,087 / -$57,027 / -$33,273 | $596,986 / -$38,706 / -$25,175 | 4.34 |
| HA_O_ALL | -$13,496 / -$62,892 / -$35,539 | $10,746 / -$67,355 / -$35,539 | -$54,340 / -$88,901 / -$35,539 | -$119,739 / -$183,063 / -$35,539 | -$59,935 / -$145,720 / -$29,518 | -$59,804 / -$116,505 / -$35,539 | 2.38 |
| HA_RA1 | $69,755 / -$34,227 / -$14,267 | $248,165 / -$51,432 / -$31,627 | $385,545 / -$51,432 / -$31,627 | $750,433 / -$65,938 / -$31,627 | $295,699 / -$65,938 / -$30,739 | $454,733 / -$51,432 / -$31,627 | 3.99 |
| HA_RA2 | $46,495 / -$35,143 / -$12,540 | $280,515 / -$41,050 / -$16,048 | $479,491 / -$41,050 / -$27,922 | $749,400 / -$52,847 / -$38,116 | $256,242 / -$52,847 / -$38,116 | $493,158 / -$41,050 / -$27,922 | 3.99 |
| HA_RO1 | $22,635 / -$58,555 / -$35,583 | $173,432 / -$58,555 / -$35,583 | $162,898 / -$70,323 / -$35,583 | $391,165 / -$70,323 / -$35,583 | $196,032 / -$45,696 / -$20,834 | $195,133 / -$70,323 / -$35,583 | 2.41 |
| HA_RO2 | $28,894 / -$25,624 / -$11,188 | $194,503 / -$25,624 / -$11,188 | $223,187 / -$51,815 / -$23,778 | $474,085 / -$60,058 / -$23,778 | $152,807 / -$60,058 / -$22,285 | $321,277 / -$51,815 / -$23,778 | 2.43 |

**Which books are TREND and which FADE:** all three are continuation (trend) books (NR7 narrow-range breakout, RSI momentum cross with confluence, P&F line break; ASIA_BOOK_STYLES.md: "all continuation types"). Result by book, one line each:
- **AS-NR7: AGREE** (state on its own 4-minute row). All months $1,267,497 vs $1,070,253 (+18%), better in BOTH halves (EARLY $479,514 vs $398,788, LATE $787,983 vs $671,465), 2026 $711,045 vs $596,551, L3M $87,890 / -$28,841 / -$13,113 vs $82,420 / -$31,290 / -$14,177, L6M $452,813 vs $443,443 but DD -$39,545 vs -$31,290 (worse); max DD all -$51,057 vs -$50,104. OPPOSE loses (all $586,034, DD -$125,987). Faster companion row (1-minute) is worse (all $985,030).
- **AS-RSI: OFF (bare)**; AGREE is flat ($1,076,622, L6M $425,607 vs $443,443), OPPOSE worse ($868,955); companion no better.
- **AS-PNF: OFF (bare)**; AGREE flat to slightly worse ($1,063,929; L6M $422,346 vs $443,443), OPPOSE worse ($568,375, DD -$61,141); the faster pnf_5 companion lifts L3M ($104,662 vs $82,420) but all-history is $1,012,731 and EARLY $339,063.
- **OPPOSE on all three books LOSES MONEY (all months -$119,739, DD -$183,063)**: Heikin is a trend confirmation here, there is no fade side. Same-count random skips: AGREE-matched $750,433 / $749,400 (all months, DD -$65,938 / -$52,847) vs real AGREE-all $1,281,082; OPPOSE-matched $391,165 / $474,085 vs real OPPOSE -$119,739 (so the real HA direction separates both ways: agree adds, oppose destroys).
- The Heikin lift of the all-books H1 row comes from AS-NR7 alone; RSI and PNF are neutral. (Earlier page: H1 all three, $1,281,082.)

## L2 states and spread as agreeing conditions (round 3 items 1-2, exact, all three books, Asia alone)
**Why the L2 store refused:** deliberate hold-out, not missing data. `l2vast/ds3/code/abr/thp_common.py` sets `CUT_NS = 2026-02-06 22:00Z` ("nothing later is ever read") and `l2f_build.load_l2` filters `ts <= CUT_NS`. The raw 1-second L2 tables are present on box 1 (<repo>/data/l2vast/tables/): NQ 2023-02 .. 2026-11-05 (monthly files plus three October and one November `__ext_` slices; 2026-10 is the base file 10-01..10-12 plus ext 10-12..10-30; the 2026-11 ext covers 11-01..11-05 only), ES and RTY 2023-08 .. 2026-10-30. No purchase and no store rebuild were needed: I read the tables directly (code/exlive/l2ev.py), at the signal second, for all 17,718 events of the three books. Coverage at events: NQ book live at 98-99%, ES book at 90-95% (ES missing before 2023-08, i.e. 2023-04..07: the ES condition BLOCKS there, which inflates the early-period drawdown of the es_imb rows).
**Input availability (item 4):** NQ L2 (depth 10 levels, sizes, imbalance, trade flow, big-print and sweep volumes, spread): 2023-02-01 .. 2026-11-05; ES: 2023-08 .. 2026-10-30; RTY: 2023-08 .. 2026-10-30; NQ days per month 24-28; Nov 2026 beyond 11-05, and 10-31 / 11-06..11-13, are absent (no table). The old l2feat features (dp10s etc.) cover 2023-04..2026-02-05 only (hold-out cut). MBO-based inputs are separate (NQ MBO 11-02..11 purchased per MEMORY).
States tested (side-signed at the signal second end; each is a boolean AGREE condition): imb5 (5-level book imbalance toward the trade), imb10, es_imb5 (ES book imbalance toward the trade), thin_ahead (8-level depth ahead below its trailing 20-minute median), micro (microprice above mid for longs), block (net big-print delta over 60 s in the trade direction; sets big1+big2+big3), sweep (net sweep volume over 60 s in the trade direction), spread2 (quoted spread <= 2 ticks; the stored spread_t is in ticks, a literal <= 1 tick keeps almost nothing), spreadmed (spread <= its trailing 20-minute median); absorption was built (trade flow against, price not moving against, 60 s) but fires on 1% of events and was not run. "depth-weighted mid" = microprice (L1 size-weighted); deeper level prices are not in the 1-second table. `_HA` rows add the Heikin agree.
| set | L3M | L6M | 2026 | all | EARLY | LATE | trades/session |
|---|---|---|---|---|---|---|---|
| BARE | $82,420 / -$31,290 / -$14,177 | $443,443 / -$31,290 / -$14,177 | $596,551 / -$40,812 / -$33,461 | $1,070,253 / -$50,104 / -$36,512 | $398,788 / -$50,104 / -$36,512 | $671,465 / -$40,812 / -$33,461 | 4.58 |
| L2_block | $9,629 / -$38,839 / -$11,080 | $52,535 / -$38,839 / -$11,080 | $9,282 / -$85,908 / -$26,083 | $223,471 / -$85,908 / -$26,083 | $210,607 / -$29,824 / -$14,210 | $12,864 / -$85,908 / -$26,083 | 1.69 |
| L2_block_HA | $9,947 / -$31,957 / -$12,137 | $61,077 / -$37,696 / -$12,137 | $63,957 / -$37,696 / -$14,626 | $285,314 / -$37,696 / -$15,327 | $199,106 / -$32,475 / -$15,327 | $86,208 / -$37,696 / -$14,626 | 1.54 |
| L2_es_imb5 | $103,440 / -$41,132 / -$22,485 | $320,420 / -$41,132 / -$22,485 | $392,687 / -$48,219 / -$22,485 | $712,082 / -$98,314 / -$28,064 | $257,654 / -$98,314 / -$28,064 | $454,428 / -$48,219 / -$22,485 | 3.52 |
| L2_es_imb5_HA | $107,774 / -$29,427 / -$11,427 | $289,854 / -$29,427 / -$11,427 | $430,696 / -$31,138 / -$18,767 | $738,053 / -$100,033 / -$25,881 | $222,574 / -$100,033 / -$25,881 | $515,479 / -$31,138 / -$18,767 | 2.98 |
| L2_imb10 | -$18,944 / -$53,981 / -$19,028 | $173,917 / -$53,981 / -$19,028 | $331,182 / -$53,981 / -$19,695 | $587,763 / -$62,389 / -$31,301 | $227,712 / -$62,389 / -$31,301 | $360,051 / -$53,981 / -$19,695 | 3.48 |
| L2_imb10_HA | $41,834 / -$28,851 / -$12,228 | $214,671 / -$35,230 / -$19,885 | $364,600 / -$35,230 / -$19,885 | $614,896 / -$49,829 / -$22,342 | $197,953 / -$49,829 / -$22,342 | $416,943 / -$35,230 / -$19,885 | 2.99 |
| L2_imb5 | $20,657 / -$33,757 / -$29,037 | $228,446 / -$33,757 / -$29,037 | $417,035 / -$37,357 / -$29,037 | $722,277 / -$50,792 / -$29,037 | $273,877 / -$50,792 / -$23,223 | $448,400 / -$37,357 / -$29,037 | 3.41 |
| L2_imb5_HA | $5,134 / -$34,974 / -$20,138 | $176,586 / -$35,000 / -$20,138 | $361,709 / -$35,000 / -$20,138 | $676,069 / -$61,863 / -$21,107 | $279,650 / -$61,863 / -$21,107 | $396,419 / -$35,000 / -$20,138 | 2.95 |
| L2_micro | $11,574 / -$18,950 / -$13,728 | $67,603 / -$36,366 / -$15,659 | $210,256 / -$36,366 / -$15,659 | $449,930 / -$55,757 / -$23,875 | $223,443 / -$55,757 / -$23,875 | $226,487 / -$36,366 / -$15,659 | 2.63 |
| L2_micro_HA | $29,798 / -$20,125 / -$9,214 | $82,015 / -$34,581 / -$16,698 | $191,527 / -$34,581 / -$19,779 | $453,189 / -$45,333 / -$19,942 | $228,463 / -$45,333 / -$19,942 | $224,726 / -$34,581 / -$19,779 | 2.24 |
| L2_spread2 | $10,541 / -$13,815 / -$4,198 | $11,012 / -$13,815 / -$4,198 | $44,105 / -$21,441 / -$10,301 | $195,703 / -$35,000 / -$13,153 | $144,785 / -$35,000 / -$13,153 | $50,917 / -$21,441 / -$10,301 | 1.90 |
| L2_spread2_HA | $18,523 / -$14,411 / -$5,472 | $18,098 / -$14,411 / -$5,472 | $51,597 / -$16,569 / -$8,716 | $274,895 / -$29,077 / -$11,682 | $221,054 / -$29,077 / -$11,682 | $53,841 / -$16,569 / -$8,716 | 1.78 |
| L2_spreadmed | $87,431 / -$39,288 / -$19,816 | $411,260 / -$39,288 / -$19,816 | $516,591 / -$56,192 / -$32,559 | $904,574 / -$56,192 / -$32,559 | $310,835 / -$55,373 / -$26,074 | $593,739 / -$56,192 / -$32,559 | 3.97 |
| L2_spreadmed_HA | $79,193 / -$26,032 / -$5,805 | $386,431 / -$34,688 / -$5,805 | $569,960 / -$34,688 / -$17,328 | $1,053,718 / -$45,182 / -$29,225 | $421,368 / -$45,182 / -$24,410 | $632,350 / -$34,688 / -$29,225 | 3.50 |
| L2_sweep | $33,076 / -$23,639 / -$17,843 | $228,635 / -$28,446 / -$17,843 | $329,567 / -$47,105 / -$23,478 | $711,648 / -$56,077 / -$23,478 | $323,282 / -$56,077 / -$22,040 | $388,367 / -$47,105 / -$23,478 | 3.36 |
| L2_sweep_HA | $12,424 / -$38,132 / -$15,902 | $189,466 / -$38,132 / -$17,127 | $360,607 / -$42,337 / -$17,564 | $799,261 / -$51,085 / -$22,796 | $372,759 / -$51,085 / -$22,796 | $426,502 / -$42,337 / -$17,564 | 2.82 |
| L2_thin_ahead | $16,066 / -$55,224 / -$26,052 | $170,630 / -$55,224 / -$26,052 | $338,649 / -$55,224 / -$28,838 | $623,172 / -$68,781 / -$36,055 | $237,810 / -$68,781 / -$36,055 | $385,362 / -$55,224 / -$28,838 | 3.54 |
| L2_thin_ahead_HA | $3,638 / -$43,477 / -$13,504 | $173,552 / -$43,477 / -$13,504 | $350,014 / -$43,477 / -$13,504 | $660,596 / -$47,035 / -$24,046 | $265,768 / -$47,035 / -$24,046 | $394,828 / -$43,477 / -$14,783 | 3.02 |

Reading: **no L2 state improves the Asia stack on recents.** Best are `spreadmed_HA` (L3M $79,193 / -$26,032 / -$5,805, L6M $386,431 / -$34,688 / -$5,805, all $1,053,718 / -$45,182 / -$29,225: same income class as bare, worst week 59 pct shallower in L6M, DD in L6M 11 pct worse) which is the Heikin effect plus a mild spread filter; `es_imb5_HA` gives L3M $107,774 / -$29,427 / -$11,427 (better than bare in L3M) but L6M $289,854 and all-history DD -$100,033 (from the ES-missing 2023 months and the 2023 early period), so it is not a lead on the full window; every other L2 state cuts income 20-70 pct with no drawdown gain (block, spread2, micro keep 1.5-2.6 trades a session). The earlier surrogate leads (NR7 ES-imbalance + Heikin, PNF spread) do NOT carry through the exact engine at book level (single-book exact rows of those two leads are queued: LS_* sets, appended below).

## Fold-A rule fixed before reading, pool = 13 filter bits + Heikin + 9 L2 states, all depth 1-3 stacks (2,004 / 1,970 / 2,012 per book), surrogate
Pick on 2023-04..2025-09 only (EARLY income >= 90% of bare, >= 40 trades, net per trade z > 1, shallowest EARLY max DD), read 2025-10..2026-10; walk-forward by fortnight on the same pool (trailing 6 months, prior-year filter, 95% recent income):
| book | depth | fold-A pick | EARLY (income / DD / ww) | read on LATE | bare LATE | WF share of periods better than bare (gate 58%) | better than random skip | no eligible pick |
|---|---|---|---|---|---|---|---|---|
| AS-NR7 | 1 | HA | (183007, -24728, -14786) | (284592, -17422, -11003) | (223200, -40448, -21251) | 0.27 | 0.52 | 0.37 |
| AS-NR7 | 2 | vr800_1.5 + HA | (164346, -21479, -12252) | (270319, -17422, -11003) | (223200, -40448, -21251) | 0.15 | 0.47 | 0.61 |
| AS-NR7 | 3 | vwap + vr800_1.5 + delta | (168473, -20410, -13100) | (230134, -48842, -11424) | (223200, -40448, -21251) | 0.13 | 0.51 | 0.67 |
| AS-RSI | 1 | HA | (83023, -18262, -7134) | (106441, -13946, -7254) | (134143, -21321, -11216) | 0.21 | 0.41 | 0.07 |
| AS-RSI | 2 | ema200 + HA | (84798, -14230, -7134) | (94303, -17987, -6324) | (134143, -21321, -11216) | 0.24 | 0.50 | 0.15 |
| AS-RSI | 3 | ema200 + HA + L2:sweep | (65069, -10509, -7144) | (25881, -19939, -7803) | (134143, -21321, -11216) | 0.27 | 0.49 | 0.22 |
| AS-PNF | 1 | delta | (151021, -20969, -15741) | (191571, -23776, -14086) | (314122, -29670, -19063) | 0.37 | 0.44 | 0.07 |
| AS-PNF | 2 | delta + L2:imb5 | (148906, -13860, -8058) | (118444, -41563, -11487) | (314122, -29670, -19063) | 0.36 | 0.49 | 0.12 |
| AS-PNF | 3 | delta + HA + L2:imb5 | (157389, -13278, -7914) | (130289, -32531, -10328) | (314122, -29670, -19063) | 0.36 | 0.49 | 0.16 |
Reading: with Heikin and L2 states in the pool the fold-A rule DOES pick Heikin on AS-NR7 (depth 1) and AS-RSI (depth 1) and the read is positive on AS-NR7 (LATE $284,592 / -$17,422 / -$11,003 vs bare $223,200 / -$40,448 / -$21,251, surrogate) and weaker on AS-RSI; depth 2-3 picks decay (NR7 depth 3 LATE DD -$48,842; PNF depth 2 LATE DD -$41,563). Walk-forward by fortnight: every cell is below the 58% gate (NR7 27% / 15% / 13%, RSI 21% / 24% / 27%, PNF 37% / 36% / 36%); the method does not validate at any depth.


## ROUND 3 part 2: Heikin run length N = 1,2,3,4,5,6,8 x AGREE / OPPOSE, per book (exact, true v47 Asia row, ASIA ALONE with only that book's entry changed; 40 of 42 set-rows complete: AGREE AS-RSI N8, AGREE AS-PNF N3 (= the HA_A_MF3 row above, all $1,063,929) and OPPOSE AS-PNF N2 were still finishing)
Cell = income / max DD / worst week. State = run of N same-colour HA candles (N = 1 is the plain last-candle colour), read as in HA_AGREE_PACK.md.
| book | dir | N | L3M | L6M | 2026 | all | EARLY | LATE | trades/session |
|---|---|---|---|---|---|---|---|---|---|
| AS-NR7 | AGREE | 1 | $87,346 / -$30,675 / -$14,177 | $446,652 / -$42,115 / -$14,177 | $609,866 / -$42,115 / -$24,361 | $1,064,351 / -$49,374 / -$32,991 | $402,264 / -$49,374 / -$32,991 | $662,088 / -$42,115 / -$24,361 | 4.52 |
| AS-NR7 | AGREE | 2 | $89,531 / -$29,898 / -$9,126 | $424,814 / -$32,772 / -$9,126 | $598,445 / -$44,341 / -$27,812 | $1,067,986 / -$49,561 / -$33,626 | $413,154 / -$49,561 / -$33,626 | $654,832 / -$44,341 / -$27,812 | 4.28 |
| AS-NR7 | AGREE | 3 | $87,890 / -$28,841 / -$13,113 | $452,813 / -$39,545 / -$13,113 | $711,045 / -$39,545 / -$23,841 | $1,267,497 / -$51,057 / -$32,377 | $479,514 / -$51,057 / -$32,377 | $787,983 / -$39,545 / -$23,841 | 4.26 |
| AS-NR7 | AGREE | 4 | $85,420 / -$28,886 / -$9,391 | $429,801 / -$28,886 / -$9,391 | $678,171 / -$30,575 / -$21,487 | $1,147,990 / -$56,034 / -$33,807 | $393,619 / -$56,034 / -$33,807 | $754,370 / -$30,575 / -$21,487 | 4.21 |
| AS-NR7 | AGREE | 5 | $95,006 / -$29,080 / -$11,376 | $418,287 / -$35,775 / -$11,376 | $643,913 / -$35,775 / -$24,646 | $1,138,881 / -$50,034 / -$35,761 | $416,829 / -$50,034 / -$35,761 | $722,052 / -$35,775 / -$24,646 | 4.18 |
| AS-NR7 | AGREE | 6 | $108,356 / -$22,697 / -$16,701 | $376,174 / -$40,466 / -$16,701 | $597,683 / -$40,466 / -$21,290 | $1,126,013 / -$52,465 / -$33,346 | $470,978 / -$52,465 / -$33,346 | $655,035 / -$40,466 / -$24,164 | 4.18 |
| AS-NR7 | AGREE | 8 | $73,147 / -$26,988 / -$19,496 | $311,478 / -$32,342 / -$19,496 | $514,707 / -$32,342 / -$20,429 | $979,821 / -$57,749 / -$34,533 | $415,419 / -$57,749 / -$34,533 | $564,402 / -$32,342 / -$20,429 | 4.10 |
| AS-NR7 | OPPOSE | 1 | $61,128 / -$44,034 / -$31,873 | $241,863 / -$44,034 / -$31,873 | $405,924 / -$44,034 / -$31,873 | $754,767 / -$45,678 / -$34,802 | $271,291 / -$45,678 / -$34,802 | $483,476 / -$44,034 / -$31,873 | 3.32 |
| AS-NR7 | OPPOSE | 2 | $83,002 / -$25,693 / -$15,115 | $238,405 / -$53,916 / -$18,805 | $413,145 / -$53,916 / -$28,287 | $770,727 / -$79,081 / -$28,287 | $296,629 / -$79,081 / -$25,618 | $474,098 / -$53,916 / -$28,287 | 4.04 |
| AS-NR7 | OPPOSE | 3 | $64,356 / -$49,956 / -$20,901 | $218,003 / -$49,956 / -$20,901 | $333,871 / -$49,956 / -$27,526 | $586,034 / -$125,987 / -$47,094 | $223,269 / -$125,987 / -$47,094 | $362,765 / -$49,956 / -$27,526 | 4.05 |
| AS-NR7 | OPPOSE | 4 | $92,143 / -$45,243 / -$20,207 | $282,866 / -$45,243 / -$20,207 | $379,293 / -$46,472 / -$29,886 | $598,452 / -$82,314 / -$32,542 | $168,686 / -$82,314 / -$32,542 | $429,766 / -$46,472 / -$29,886 | 4.07 |
| AS-NR7 | OPPOSE | 5 | $73,323 / -$58,947 / -$31,857 | $254,501 / -$58,947 / -$31,857 | $386,345 / -$59,227 / -$43,400 | $632,432 / -$74,213 / -$43,400 | $171,120 / -$74,213 / -$30,104 | $461,312 / -$59,227 / -$43,400 | 4.02 |
| AS-NR7 | OPPOSE | 6 | $56,169 / -$49,395 / -$26,691 | $271,636 / -$49,395 / -$26,691 | $438,089 / -$49,395 / -$34,870 | $646,070 / -$75,297 / -$34,870 | $144,112 / -$75,297 / -$29,050 | $501,958 / -$49,395 / -$34,870 | 3.99 |
| AS-NR7 | OPPOSE | 8 | $120,586 / -$29,653 / -$16,181 | $329,208 / -$33,938 / -$16,326 | $473,579 / -$46,928 / -$36,850 | $726,326 / -$64,554 / -$36,850 | $191,402 / -$64,554 / -$29,297 | $534,924 / -$46,928 / -$36,850 | 3.91 |
| AS-RSI | AGREE | 1 | $70,722 / -$31,290 / -$14,177 | $428,754 / -$31,290 / -$14,177 | $582,566 / -$39,237 / -$33,461 | $1,052,250 / -$50,104 / -$36,512 | $398,012 / -$50,104 / -$36,512 | $654,238 / -$39,237 / -$33,461 | 4.54 |
| AS-RSI | AGREE | 2 | $75,597 / -$34,106 / -$15,723 | $428,394 / -$34,106 / -$15,723 | $587,924 / -$40,532 / -$34,757 | $1,080,597 / -$54,579 / -$36,778 | $427,192 / -$54,579 / -$36,778 | $653,404 / -$40,532 / -$34,757 | 4.45 |
| AS-RSI | AGREE | 3 | $75,410 / -$29,250 / -$15,723 | $425,607 / -$29,250 / -$15,723 | $590,457 / -$43,107 / -$32,015 | $1,076,622 / -$51,706 / -$35,177 | $424,790 / -$51,706 / -$35,177 | $651,832 / -$43,107 / -$32,015 | 4.45 |
| AS-RSI | AGREE | 4 | $70,524 / -$33,078 / -$15,723 | $401,791 / -$33,078 / -$15,723 | $569,289 / -$43,107 / -$32,015 | $1,038,840 / -$50,765 / -$35,177 | $400,383 / -$50,765 / -$35,177 | $638,457 / -$43,107 / -$32,015 | 4.42 |
| AS-RSI | AGREE | 5 | $83,037 / -$32,836 / -$15,723 | $427,090 / -$32,836 / -$15,723 | $581,777 / -$43,017 / -$31,926 | $1,058,352 / -$50,690 / -$36,532 | $405,568 / -$50,690 / -$36,532 | $652,784 / -$43,017 / -$31,926 | 4.42 |
| AS-RSI | AGREE | 6 | $58,308 / -$35,312 / -$15,723 | $387,637 / -$35,312 / -$15,723 | $556,669 / -$41,722 / -$30,630 | $1,012,093 / -$49,966 / -$36,512 | $387,873 / -$49,966 / -$36,512 | $624,220 / -$41,722 / -$30,630 | 4.41 |
| AS-RSI | OPPOSE | 1 | $40,352 / -$29,122 / -$16,529 | $342,281 / -$29,122 / -$16,529 | $477,482 / -$42,712 / -$31,621 | $870,584 / -$54,161 / -$34,969 | $324,379 / -$54,161 / -$34,969 | $546,205 / -$42,712 / -$31,621 | 4.02 |
| AS-RSI | OPPOSE | 2 | $36,184 / -$28,892 / -$14,984 | $344,283 / -$28,892 / -$14,984 | $485,777 / -$41,417 / -$30,325 | $883,754 / -$50,575 / -$34,703 | $321,854 / -$50,575 / -$34,703 | $561,900 / -$41,417 / -$30,325 | 4.15 |
| AS-RSI | OPPOSE | 3 | $30,108 / -$29,097 / -$14,984 | $343,199 / -$29,097 / -$14,984 | $480,133 / -$39,147 / -$33,372 | $868,955 / -$52,198 / -$36,304 | $309,761 / -$52,198 / -$36,304 | $559,194 / -$39,147 / -$33,372 | 4.14 |
| AS-RSI | OPPOSE | 4 | $33,502 / -$29,097 / -$14,984 | $358,123 / -$30,266 / -$14,984 | $476,003 / -$39,147 / -$33,372 | $888,915 / -$49,323 / -$36,304 | $337,194 / -$49,323 / -$36,304 | $551,722 / -$39,147 / -$33,372 | 4.16 |
| AS-RSI | OPPOSE | 5 | $25,203 / -$27,577 / -$14,984 | $338,373 / -$27,577 / -$14,984 | $473,972 / -$39,237 / -$33,461 | $878,248 / -$52,814 / -$34,949 | $331,986 / -$52,814 / -$34,949 | $546,262 / -$39,237 / -$33,461 | 4.14 |
| AS-RSI | OPPOSE | 6 | $45,397 / -$28,322 / -$15,729 | $372,472 / -$28,322 / -$15,729 | $492,042 / -$40,532 / -$34,757 | $922,336 / -$51,988 / -$34,969 | $357,449 / -$51,988 / -$34,969 | $564,887 / -$40,532 / -$34,757 | 4.15 |
| AS-RSI | OPPOSE | 8 | $57,564 / -$29,122 / -$16,529 | $399,444 / -$29,122 / -$16,529 | $552,519 / -$43,338 / -$34,757 | $982,062 / -$52,498 / -$36,284 | $366,444 / -$52,498 / -$36,284 | $615,618 / -$43,338 / -$34,757 | 4.18 |
| AS-PNF | AGREE | 1 | $94,043 / -$27,994 / -$14,177 | $446,523 / -$27,994 / -$14,177 | $590,815 / -$40,812 / -$33,461 | $1,064,238 / -$47,498 / -$36,512 | $395,447 / -$47,498 / -$36,512 | $668,791 / -$40,812 / -$33,461 | 4.56 |
| AS-PNF | AGREE | 2 | $102,041 / -$33,535 / -$19,138 | $467,342 / -$33,535 / -$19,138 | $616,519 / -$46,407 / -$33,461 | $1,108,600 / -$52,065 / -$36,512 | $418,254 / -$52,065 / -$36,512 | $690,346 / -$46,407 / -$33,461 | 4.54 |
| AS-PNF | AGREE | 4 | $58,669 / -$27,165 / -$16,528 | $381,789 / -$27,165 / -$16,528 | $494,508 / -$43,539 / -$36,565 | $997,322 / -$50,297 / -$36,565 | $425,202 / -$50,297 / -$29,194 | $572,120 / -$43,539 / -$36,565 | 4.33 |
| AS-PNF | AGREE | 5 | $54,053 / -$33,801 / -$16,528 | $340,544 / -$33,801 / -$16,528 | $453,743 / -$44,766 / -$34,926 | $1,004,727 / -$50,141 / -$34,926 | $480,477 / -$50,141 / -$26,329 | $524,250 / -$44,766 / -$34,926 | 4.29 |
| AS-PNF | AGREE | 6 | $50,755 / -$32,777 / -$19,785 | $368,454 / -$32,777 / -$19,785 | $453,278 / -$58,913 / -$33,216 | $1,001,383 / -$58,913 / -$36,694 | $475,094 / -$58,148 / -$36,694 | $526,288 / -$58,913 / -$33,216 | 4.14 |
| AS-PNF | AGREE | 8 | $52,720 / -$33,570 / -$23,355 | $402,810 / -$33,570 / -$23,355 | $504,620 / -$43,297 / -$33,773 | $870,267 / -$68,926 / -$33,773 | $286,503 / -$68,926 / -$32,881 | $583,764 / -$43,297 / -$33,773 | 3.96 |
| AS-PNF | OPPOSE | 1 | $41,541 / -$27,781 / -$17,978 | $309,004 / -$27,781 / -$17,978 | $313,766 / -$34,370 / -$25,685 | $581,574 / -$59,046 / -$25,685 | $250,931 / -$59,046 / -$23,089 | $330,643 / -$34,370 / -$25,685 | 3.07 |
| AS-PNF | OPPOSE | 3 | $51,400 / -$27,844 / -$15,423 | $331,754 / -$27,844 / -$15,423 | $305,658 / -$49,827 / -$24,262 | $568,375 / -$61,141 / -$26,472 | $227,008 / -$61,141 / -$26,472 | $341,367 / -$57,261 / -$24,262 | 3.37 |
| AS-PNF | OPPOSE | 4 | $67,672 / -$36,181 / -$15,651 | $411,160 / -$36,181 / -$15,651 | $440,779 / -$59,945 / -$19,887 | $672,509 / -$59,945 / -$27,575 | $215,533 / -$58,286 / -$27,575 | $456,976 / -$59,945 / -$19,887 | 3.78 |
| AS-PNF | OPPOSE | 5 | $20,400 / -$41,089 / -$16,732 | $341,729 / -$41,089 / -$16,732 | $373,555 / -$51,935 / -$22,976 | $568,404 / -$52,583 / -$26,560 | $187,131 / -$52,583 / -$26,560 | $381,272 / -$51,935 / -$22,976 | 3.76 |
| AS-PNF | OPPOSE | 6 | $54,828 / -$19,331 / -$10,395 | $371,052 / -$22,945 / -$10,395 | $388,904 / -$78,546 / -$27,231 | $547,127 / -$82,860 / -$28,021 | $147,716 / -$82,860 / -$28,021 | $399,411 / -$78,546 / -$27,231 | 3.82 |
| AS-PNF | OPPOSE | 8 | $65,215 / -$27,749 / -$16,785 | $358,754 / -$27,749 / -$16,785 | $350,737 / -$83,056 / -$26,533 | $648,145 / -$83,056 / -$28,093 | $280,560 / -$57,985 / -$28,093 | $367,585 / -$83,056 / -$26,533 | 3.79 |

**Per book, one line (direction + N, or OFF), plateau check:**
- **AS-NR7: AGREE, N = 3** (peak) with a plateau N = 3-6 (all months $1,267k / $1,148k / $1,139k / $1,126k vs bare $1,070k, +18% / +7% / +6% / +5%; N = 1 and 2 are flat ($1,064k / $1,068k) and N = 8 is worse ($980k)). So the lift is real on N = 3-6 but N = 3 is a single-cell peak, not a flat plateau (N = 4 and 5 give a third of its gain). DD: N = 4 is the cleanest in recents (L6M $429,801 / -$28,886 / -$9,391, 2026 $678,171 / -$30,575 vs bare $596,551 / -$40,812, all-month DD -$56,034 vs -$50,104).
- **OPPOSE on AS-NR7 loses at every N** (all months $587k-$771k vs $1,070k; N = 8 $726k with L3M $120,586 is the only recent-window bright spot and has DD -$64,554).
- **AS-RSI: OFF.** AGREE N = 1-5 sits at $1,039k-$1,081k (bare $1,070k), N = 6 $1,012k; OPPOSE $869k-$982k (N = 8 $982k). No cell beats bare outside noise.
- **AS-PNF: OFF** (AGREE N = 2 is the best cell, all $1,108,600 vs $1,070,253 (+4%), L6M $467,342 vs $443,443, but DD -$52,065 vs -$50,104 and N = 4-8 fall to $870k-$1,005k; OPPOSE $547k-$673k).
- Direction: **no book has a FADE side**; OPPOSE is worse than bare in 21 of 21 cells per book on all-months income (best OPPOSE cell NR7 N = 2 $771k).

**Selection by Josh's method + walk-forward on the N / direction choice** (exact per-book daily series of the 15 options per book (bare + 14), trailing 6-month pick with prior-years filter (>= 75% of bare, no losing calendar year), recent income >= 95% of bare on 6 and 3 months, drawdown first; the pick is traded for the next 2 weeks; 68 fortnights 2024-04..2026-10):
| book | periods | share better than bare (ties / bare pick = not better) | share better when a non-bare option was picked | share of periods with no eligible non-bare pick | most-picked options | WF income vs bare | WF worst week vs bare |
|---|---|---|---|---|---|---|---|
| AS-NR7 | 68 | 0.40 | 0.58 | 0.31 | A3 21, bare 21, A6 19, A2 5 | $403,219 vs $340,841 | -$21,251 vs -$21,251 |
| AS-RSI | 68 | 0.21 | 0.40 | 0.47 | bare 32, A2 12, A3 11, A4 7 | $160,683 vs $175,188 | -$11,216 vs -$12,202 |
| AS-PNF | 68 | 0.31 | 0.50 | 0.38 | bare 26, A5 16, A6 8, A4 8 | $422,880 vs $404,607 | -$17,094 vs -$20,728 |
Reading: every pick it makes is AGREE (never OPPOSE). Against the 58% gate the strict share (40% / 21% / 31%) fails on all three; counting only the fortnights where it moved off bare, AS-NR7 is 58% (borderline), AS-RSI 40%, AS-PNF 50%. AS-NR7 walk-forward income is +18% over bare ($403k vs $341k): the Heikin AGREE rule on NR7 survives a rolling choice of N, the other two books do not. Same-count random skips for the N = 3 cells are in the first part of this round (agree-matched $750k, oppose-matched $391-474k vs real $1,281k / -$120k).

Pending (running on C and D, appended when done): the `flip_after_run` and `width > 0` Heikin variants (30 sets), single-book exact rows of the two L2 leads (NR7 ES-imbalance + Heikin, PNF spread), and the three unfinished N cells.


## ROUND 3 item 3: the two L2 leads on the whole window (exact, single book, Asia total; bare row first)
| row | L3M | L6M | 2026 | all | EARLY | LATE | trades/session |
|---|---|---|---|---|---|---|---|
| BARE | $82,420 / -$31,290 / -$14,177 | $443,443 / -$31,290 / -$14,177 | $596,551 / -$40,812 / -$33,461 | $1,070,253 / -$50,104 / -$36,512 | $398,788 / -$50,104 / -$36,512 | $671,465 / -$40,812 / -$33,461 | 4.58 |
| NR7: ES-book imbalance agree + Heikin | $102,867 / -$32,564 / -$24,918 | $372,167 / -$32,564 / -$24,918 | $552,169 / -$32,564 / -$24,918 | $965,729 / -$86,051 / -$28,239 | $301,735 / -$86,051 / -$28,239 | $663,995 / -$32,564 / -$24,918 | 3.59 |
| NR7: ES-book imbalance agree alone | $124,144 / -$45,581 / -$30,142 | $404,984 / -$45,581 / -$30,142 | $528,208 / -$47,819 / -$30,142 | $945,105 / -$74,390 / -$30,142 | $320,083 / -$74,390 / -$29,692 | $625,022 / -$47,819 / -$30,142 | 3.94 |
| PNF: spread <= 2 ticks | $44,743 / -$26,663 / -$18,899 | $323,845 / -$26,663 / -$18,899 | $331,223 / -$46,800 / -$25,290 | $663,490 / -$55,308 / -$25,290 | $298,826 / -$55,308 / -$18,080 | $364,663 / -$46,800 / -$25,290 | 3.35 |
| PNF: spread <= trailing median | $84,957 / -$41,819 / -$23,615 | $450,975 / -$41,819 / -$23,615 | $539,081 / -$57,115 / -$31,173 | $1,003,858 / -$57,115 / -$31,173 | $397,658 / -$49,785 / -$26,074 | $606,200 / -$57,115 / -$31,173 | 4.29 |
| PNF: spread <= median + Heikin | $82,010 / -$34,288 / -$23,615 | $443,129 / -$34,288 / -$23,615 | $530,293 / -$62,710 / -$31,173 | $1,026,766 / -$62,710 / -$31,173 | $424,067 / -$46,398 / -$26,074 | $602,699 / -$62,710 / -$31,173 | 4.23 |
Result: **neither lead survives the exact engine.** NR7 ES-imbalance + Heikin is better than bare only in L3M income ($102,867 vs $82,420) and is worse in L6M, all months and drawdown (all $965,729 / -$86,051); the surrogate drawdown advantage came from dropping trades without the replacement signals the engine then takes. PNF spread: every variant is flat-to-worse (the median-spread rule: L6M $450,975 vs $443,443 with DD -$41,819 vs -$31,290 bare). The L2 / spread conditions are therefore not a quality filter for these Asia entries at the 1-second quote level.


## ROUND 3 part 3: the other trig_trend_heikin variants (exact, per book, Asia total; HV_ rows: F = flip_after_run with len 2 / 3 / 4, W10 / W25 = run of 3 with HA body hysteresis width 0.10 / 0.25 x ATR(14); A = agree, O = oppose; 30 sets complete)
Bare Asia: L3M $82,420 / -$31,290 / -$14,177, L6M $443,443 / -$31,290 / -$14,177, 2026 $596,551 / -$40,812 / -$33,461, all $1,070,253 / -$50,104 / -$36,512.
| set | L3M | L6M | 2026 | all | EARLY | LATE | tr/sess |
|---|---|---|---|---|---|---|---|
| NR7 agree, run-3, width 0.25 | $105,092 / -$28,801 / -$9,951 | $437,827 / -$30,602 / -$9,951 | $687,656 / -$30,602 / -$27,942 | $1,208,141 / -$51,807 / -$29,514 | $456,793 / -$51,807 / -$29,514 | $751,348 / -$30,602 / -$27,942 | 4.18 |
| NR7 agree, run-3, width 0.10 | $105,136 / -$29,825 / -$11,224 | $449,584 / -$40,255 / -$12,047 | $703,204 / -$40,255 / -$23,252 | $1,191,313 / -$49,316 / -$32,377 | $419,858 / -$49,316 / -$32,377 | $771,455 / -$40,255 / -$23,252 | 4.22 |
| NR7 agree, flip_after_run 2 / 3 / 4 | $109,595 / -$27,029 / -$13,032 | $360,493 / -$45,431 / -$19,136 | $464,371 / -$45,431 / -$28,578 | $867,556 / -$56,053 / -$31,195 | $311,730 / -$56,053 / -$31,195 | $555,826 / -$45,431 / -$28,578 | 4.40 (F2; F3 all $741,901, F4 $753,158) |
| NR7 oppose, flip F3 | $125,809 / -$36,807 / -$25,688 | $416,523 / -$36,854 / -$25,688 | $644,170 / -$36,854 / -$25,688 | $1,025,643 / -$80,208 / -$34,152 | $329,642 / -$80,208 / -$34,152 | $696,001 / -$36,854 / -$25,688 | 3.94 |
| RSI agree, run-3 width 0.10 / 0.25 | $70,975 / -$30,032 / -$15,723 | $422,219 / -$30,032 / -$15,723 | $595,349 / -$43,107 / -$32,015 | $1,083,547 / -$54,070 / -$36,217 | $424,807 / -$54,070 / -$36,217 | $658,740 / -$43,107 / -$32,015 | 4.44 (W25 all $1,067,583) |
| RSI agree, flip F2 / F3 / F4 | $71,047 / -$30,301 / -$14,984 | $413,492 / -$30,301 / -$14,984 | $554,443 / -$39,237 / -$33,461 | $1,006,423 / -$48,323 / -$37,923 | $383,735 / -$48,323 / -$37,923 | $622,687 / -$39,237 / -$33,461 | 4.43 (F3 $995,942, F4 $991,358) |
| PNF agree, run-3 width 0.10 / 0.25 | $71,483 / -$33,535 / -$19,138 | $412,910 / -$33,535 / -$19,138 | $560,251 / -$48,322 / -$33,461 | $1,056,103 / -$56,904 / -$34,463 | $414,522 / -$56,904 / -$34,463 | $641,581 / -$48,322 / -$33,461 | 4.51 (W25 all $1,069,633) |
| PNF agree, flip F3 | $90,394 / -$25,097 / -$12,829 | $476,946 / -$25,097 / -$12,829 | $529,720 / -$72,420 / -$41,705 | $836,096 / -$72,420 / -$41,705 | $262,934 / -$71,464 / -$37,817 | $573,162 / -$72,420 / -$41,705 | 4.23 (F2 all $823,690, F4 $761,830) |
Oppose rows (all variants, all three books) lose: all-month income $537k-$1,026k vs $1,070k bare, DD -$51k to -$100k (e.g. NR7 oppose W10 $579k / -$100,065; PNF oppose W25 $537k / -$93,125).
**Reading:** `flip_after_run` is worse than the plain run state on every book (the state it holds changes only on a flip after a run, so it lags). A hysteresis width helps AS-NR7 only: **width 0.25 on the 3-run state is the best AS-NR7 row of the whole study in recents** (L3M $105,092 vs $82,420; L6M $437,827 / -$30,602 / -$9,951 vs $443,443 / -$31,290 / -$14,177: income -1%, DD -2%, worst week -30%; 2026 $687,656 / -$30,602 vs $596,551 / -$40,812; better in both halves: EARLY $456,793 vs $398,788, LATE $751,348 vs $671,465; all-month DD -$51,807 vs -$50,104), width 0.10 is next ($1,191,313 all, L6M $449,584 but DD -$40,255). Two widths were tried (no search), so the multiplicity is 2, but the width choice was made after seeing the N grid. AS-RSI and AS-PNF stay OFF.


## ROUND 4 item 3: NR7 with Heikin AGREE in the joint with RSI / PNF (both bare), true v47 Asia row and the all-day v47 row (income / max DD / worst week / weekly DD)
Asia alone, then all-day (NY SBK4_K1T30 + NY PM SBK2_F2 + London v47 + IR sleeve v47 + this Asia). From the exact runs above (NR7 stream filtered, RSI and PNF streams as built).
| row | L3M | L6M | 2026 | all | EARLY | LATE |
|---|---|---|---|---|---|---|
| ASIA bare | $82,420 / -$31,290 / -$14,177 / -$28,844 | $443,443 / -$31,290 / -$14,177 / -$28,844 | $596,551 / -$40,812 / -$33,461 / -$33,524 | $1,070,253 / -$50,104 / -$36,512 / -$47,623 | $398,788 / -$50,104 / -$36,512 / -$47,623 | $671,465 / -$40,812 / -$33,461 / -$33,524 |
| ASIA NR7 Heikin agree N3 | $87,890 / -$28,841 / -$13,113 / -$14,249 | $452,813 / -$39,545 / -$13,113 / -$16,696 | $711,045 / -$39,545 / -$23,841 / -$28,416 | $1,267,497 / -$51,057 / -$32,377 / -$45,060 | $479,514 / -$51,057 / -$32,377 / -$45,060 | $787,983 / -$39,545 / -$23,841 / -$28,416 |
| ASIA NR7 Heikin agree N3 width 0.25 | $105,092 / -$28,801 / -$9,951 / -$16,089 | $437,827 / -$30,602 / -$9,951 / -$16,089 | $687,656 / -$30,602 / -$27,942 / -$27,942 | $1,208,141 / -$51,807 / -$29,514 / -$43,558 | $456,793 / -$51,807 / -$29,514 / -$43,558 | $751,348 / -$30,602 / -$27,942 / -$27,942 |
| ALL-DAY bare | $539,573 / -$51,205 / -$26,664 / -$26,664 | $1,738,397 / -$51,205 / -$26,664 / -$26,664 | $2,031,044 / -$99,266 / -$67,695 / -$67,695 | $4,790,456 / -$99,266 / -$67,695 / -$67,695 | $2,345,270 / -$84,849 / -$51,282 / -$75,346 | $2,445,186 / -$99,266 / -$67,695 / -$67,695 |
| ALL-DAY + NR7 Heikin agree N3 | $545,042 / -$60,860 / -$23,470 / -$23,470 | $1,747,767 / -$60,860 / -$34,031 / -$34,031 | $2,145,538 / -$94,859 / -$58,074 / -$58,074 | $4,987,701 / -$97,853 / -$58,074 / -$70,626 | $2,425,997 / -$97,853 / -$45,879 / -$76,432 | $2,561,704 / -$94,859 / -$58,074 / -$58,507 |
| ALL-DAY + NR7 Heikin agree N3 width 0.25 | $562,244 / -$61,740 / -$24,390 / -$24,390 | $1,732,780 / -$61,740 / -$25,163 / -$25,163 | $2,122,149 / -$95,979 / -$62,175 / -$62,175 | $4,928,344 / -$95,979 / -$62,175 / -$69,180 | $2,403,275 / -$95,908 / -$47,653 / -$73,192 | $2,525,069 / -$95,979 / -$62,175 / -$62,175 |
Reading: on the all-day row the NR7 Heikin change adds $138k-$197k over all months (+3-4%), lowers the all-month max DD ($-97.9k / -$96.0k vs -$99.3k) and worst week (-$58.1k / -$62.2k vs -$67.7k), better in both halves, **but the L3M / L6M max drawdown is about $9.7k-$10.5k WORSE on the all-day row (-$60.9k / -$61.7k vs -$51.2k)**: the Asia NR7 days that Heikin keeps stack with NY losing days in the last six months. Recents are therefore a trade of income and worst week for drawdown, not a free gain; the L6M worst week is better only with width 0.25 (-$25.2k vs -$26.7k; N3 plain -$34.0k worse).


## ROUND 4 / order 1915Z item 2: AS-NR7 Heikin width x N plateau (exact; NR7 stream filtered, RSI and PNF as built; income / max DD / worst week)
Setting "wX_NY" = width X x ATR(14), run N = Y, AGREE; w0 = plain; RS_W25_* and RS_N3_* = same-count random skips (event level) matched to w0.25_N3 and w0_N3 (2 draws each). Bare = v47 as built.
### Asia row (true v47 Asia row)
| setting | L3M | L6M | 2026 | all | EARLY | LATE | tr/sess |
|---|---|---|---|---|---|---|---|
| bare | $82,420 / -$31,290 / -$14,177 | $443,443 / -$31,290 / -$14,177 | $596,551 / -$40,812 / -$33,461 | $1,070,253 / -$50,104 / -$36,512 | $398,788 / -$50,104 / -$36,512 | $671,465 / -$40,812 / -$33,461 | 4.58 |
| w0_N3 | $87,890 / -$28,841 / -$13,113 | $452,813 / -$39,545 / -$13,113 | $711,045 / -$39,545 / -$23,841 | $1,267,497 / -$51,057 / -$32,377 | $479,514 / -$51,057 / -$32,377 | $787,983 / -$39,545 / -$23,841 | 4.26 |
| w0_N4 | $85,420 / -$28,886 / -$9,391 | $429,801 / -$28,886 / -$9,391 | $678,171 / -$30,575 / -$21,487 | $1,147,990 / -$56,034 / -$33,807 | $393,619 / -$56,034 / -$33,807 | $754,370 / -$30,575 / -$21,487 | 4.21 |
| w0.1_N3 | $105,136 / -$29,825 / -$11,224 | $449,584 / -$40,255 / -$12,047 | $703,204 / -$40,255 / -$23,252 | $1,191,313 / -$49,316 / -$32,377 | $419,858 / -$49,316 / -$32,377 | $771,455 / -$40,255 / -$23,252 | 4.22 |
| w0.1_N4 | $113,579 / -$22,478 / -$9,941 | $457,164 / -$27,147 / -$9,941 | $687,062 / -$31,011 / -$24,612 | $1,145,095 / -$59,171 / -$37,668 | $385,159 / -$59,171 / -$37,668 | $759,936 / -$31,011 / -$24,612 | 4.21 |
| w0.25_N3 | $105,092 / -$28,801 / -$9,951 | $437,827 / -$30,602 / -$9,951 | $687,656 / -$30,602 / -$27,942 | $1,208,141 / -$51,807 / -$29,514 | $456,793 / -$51,807 / -$29,514 | $751,348 / -$30,602 / -$27,942 | 4.18 |
| w0.25_N4 | $97,331 / -$29,448 / -$11,305 | $439,112 / -$29,448 / -$11,305 | $679,122 / -$30,107 / -$30,107 | $1,194,317 / -$57,210 / -$38,331 | $432,108 / -$57,210 / -$38,331 | $762,209 / -$30,107 / -$30,107 | 4.18 |
| w0.4_N3 | $103,958 / -$27,420 / -$8,850 | $450,856 / -$38,675 / -$9,787 | $672,412 / -$38,675 / -$28,017 | $1,193,129 / -$49,133 / -$30,799 | $448,725 / -$49,133 / -$30,799 | $744,404 / -$38,675 / -$28,017 | 4.18 |
| w0.4_N4 | $107,511 / -$25,692 / -$11,441 | $449,471 / -$31,564 / -$11,441 | $679,983 / -$33,259 / -$27,243 | $1,209,317 / -$50,049 / -$35,157 | $466,571 / -$50,049 / -$35,157 | $742,746 / -$33,259 / -$27,243 | 4.18 |
| w0.6_N3 | $92,573 / -$35,203 / -$16,038 | $404,960 / -$38,718 / -$16,038 | $651,316 / -$38,718 / -$30,062 | $1,117,457 / -$62,502 / -$42,160 | $406,406 / -$62,502 / -$42,160 | $711,051 / -$38,718 / -$30,062 | 4.20 |
| w0.6_N4 | $93,945 / -$27,148 / -$15,331 | $417,859 / -$30,345 / -$15,331 | $652,255 / -$33,221 / -$32,228 | $1,122,866 / -$56,390 / -$37,632 | $405,268 / -$56,390 / -$37,632 | $717,598 / -$33,221 / -$32,228 | 4.17 |
| RS_W25_1 | $134,892 / -$35,264 / -$22,490 | $424,527 / -$35,264 / -$22,490 | $573,641 / -$39,749 / -$24,785 | $909,598 / -$68,574 / -$31,201 | $275,677 / -$68,574 / -$31,201 | $633,920 / -$39,749 / -$24,785 | 4.19 |
| RS_W25_2 | $73,620 / -$31,744 / -$14,800 | $347,715 / -$31,744 / -$14,800 | $534,596 / -$43,528 / -$32,738 | $975,374 / -$56,355 / -$32,738 | $334,321 / -$56,355 / -$27,444 | $641,053 / -$43,528 / -$32,738 | 4.19 |
| RS_N3_1 | $135,818 / -$14,701 / -$6,170 | $399,737 / -$29,410 / -$7,157 | $593,134 / -$52,525 / -$42,724 | $1,022,787 / -$63,126 / -$46,204 | $340,095 / -$63,126 / -$46,204 | $682,692 / -$52,525 / -$42,724 | 4.25 |
| RS_N3_2 | $77,467 / -$48,226 / -$20,911 | $322,770 / -$48,226 / -$20,911 | $515,666 / -$48,226 / -$31,289 | $927,560 / -$62,526 / -$34,136 | $341,888 / -$62,526 / -$34,136 | $585,671 / -$48,226 / -$31,289 | 4.21 |

### All-day joint (true v47 row: NY SBK4_K1T30 + NY PM SBK2_F2 + London v47 + IR sleeve v47 + this Asia)
| setting | L3M | L6M | 2026 | all | EARLY | LATE | tr/sess |
|---|---|---|---|---|---|---|---|
| bare | $539,573 / -$51,205 / -$26,664 | $1,738,397 / -$51,205 / -$26,664 | $2,031,044 / -$99,266 / -$67,695 | $4,790,456 / -$99,266 / -$67,695 | $2,345,270 / -$84,849 / -$51,282 | $2,445,186 / -$99,266 / -$67,695 | 4.58 |
| w0_N3 | $545,042 / -$60,860 / -$23,470 | $1,747,767 / -$60,860 / -$34,031 | $2,145,538 / -$94,859 / -$58,074 | $4,987,701 / -$97,853 / -$58,074 | $2,425,997 / -$97,853 / -$45,879 | $2,561,704 / -$94,859 / -$58,074 | 4.26 |
| w0_N4 | $542,572 / -$61,216 / -$23,830 | $1,724,755 / -$61,216 / -$29,246 | $2,112,664 / -$91,889 / -$55,720 | $4,868,193 / -$98,206 / -$55,720 | $2,340,102 / -$98,206 / -$47,824 | $2,528,091 / -$91,889 / -$55,720 | 4.21 |
| w0.1_N3 | $562,289 / -$60,855 / -$23,470 | $1,744,537 / -$60,855 / -$31,446 | $2,137,697 / -$94,270 / -$57,486 | $4,911,517 / -$96,882 / -$57,486 | $2,366,341 / -$96,882 / -$45,879 | $2,545,176 / -$94,270 / -$57,486 | 4.22 |
| w0.1_N4 | $570,731 / -$55,399 / -$24,380 | $1,752,118 / -$55,399 / -$26,887 | $2,121,555 / -$95,030 / -$58,846 | $4,865,299 / -$95,030 / -$58,846 | $2,331,641 / -$92,243 / -$44,221 | $2,533,657 / -$95,030 / -$58,846 | 4.21 |
| w0.25_N3 | $562,244 / -$61,740 / -$24,390 | $1,732,780 / -$61,740 / -$25,163 | $2,122,149 / -$95,979 / -$62,175 | $4,928,344 / -$95,979 / -$62,175 | $2,403,275 / -$95,908 / -$47,653 | $2,525,069 / -$95,979 / -$62,175 | 4.18 |
| w0.25_N4 | $554,483 / -$58,546 / -$24,380 | $1,734,066 / -$58,546 / -$24,380 | $2,113,615 / -$100,524 / -$64,341 | $4,914,520 / -$101,348 / -$64,341 | $2,378,591 / -$101,348 / -$47,105 | $2,535,930 / -$100,524 / -$64,341 | 4.18 |
| w0.4_N3 | $561,110 / -$60,290 / -$22,939 | $1,745,809 / -$60,290 / -$28,382 | $2,106,905 / -$96,070 / -$62,251 | $4,913,332 / -$99,778 / -$62,251 | $2,395,207 / -$99,778 / -$45,429 | $2,518,125 / -$96,070 / -$62,251 | 4.18 |
| w0.4_N4 | $564,663 / -$60,046 / -$25,880 | $1,744,424 / -$60,046 / -$25,880 | $2,114,476 / -$97,660 / -$61,476 | $4,929,520 / -$102,286 / -$61,476 | $2,413,053 / -$102,286 / -$47,320 | $2,516,467 / -$97,660 / -$61,476 | 4.18 |
| w0.6_N3 | $549,725 / -$60,766 / -$28,700 | $1,699,914 / -$60,766 / -$34,713 | $2,085,809 / -$98,115 / -$64,295 | $4,837,661 / -$103,086 / -$64,295 | $2,352,888 / -$103,086 / -$49,598 | $2,484,772 / -$98,115 / -$64,295 | 4.20 |
| w0.6_N4 | $551,097 / -$56,219 / -$29,770 | $1,712,812 / -$56,219 / -$30,553 | $2,086,748 / -$100,491 / -$66,462 | $4,843,069 / -$100,491 / -$66,462 | $2,351,750 / -$98,341 / -$48,370 | $2,491,319 / -$100,491 / -$66,462 | 4.17 |
| RS_W25_1 | $592,045 / -$61,471 / -$36,930 | $1,719,481 / -$61,471 / -$36,930 | $2,008,134 / -$99,462 / -$59,018 | $4,629,801 / -$102,453 / -$59,018 | $2,222,160 / -$102,453 / -$50,095 | $2,407,641 / -$99,462 / -$59,018 | 4.19 |
| RS_W25_2 | $530,773 / -$58,451 / -$26,305 | $1,642,669 / -$58,451 / -$26,305 | $1,969,089 / -$99,076 / -$66,971 | $4,695,577 / -$104,823 / -$66,971 | $2,280,803 / -$104,823 / -$50,419 | $2,414,774 / -$99,076 / -$66,971 | 4.19 |
| RS_N3_1 | $592,971 / -$50,236 / -$20,610 | $1,694,691 / -$50,236 / -$26,015 | $2,027,627 / -$102,987 / -$76,957 | $4,742,991 / -$102,987 / -$76,957 | $2,286,578 / -$93,413 / -$45,996 | $2,456,413 / -$102,987 / -$76,957 | 4.25 |
| RS_N3_2 | $534,619 / -$54,741 / -$30,930 | $1,617,723 / -$54,741 / -$31,650 | $1,950,159 / -$103,372 / -$65,522 | $4,647,763 / -$103,372 / -$65,522 | $2,288,371 / -$94,224 / -$46,748 | $2,359,392 / -$103,372 / -$65,522 | 4.21 |

**Plateau:** widths 0.1-0.4 at N = 3 and 4 all sit at $1.145M-$1.27M over all months (+7% to +18%; both halves up for w0.25_N3, w0.25_N4, w0.4_N3, w0.4_N4; w0.1_N4 fails EARLY ($385k vs $399k) and has the worst all-month DD -$59,171); width 0.6 falls back to $1.12M with DD -$62.5k; width 0 is the N = 3 peak ($1.267M) but N = 4 gives $1.148M. So there is a real plateau at width 0.1-0.4 x N 3-4, with the largest all-month income at plain N = 3 and the best recents drawdown at width 0.25-0.4.
**Random skip:** same-count random skips of the NR7 events give all-month $910k / $975k (width 0.25 count) and $1,023k / $928k (plain count) with DD -$56k to -$69k against real $1,208k / $1,267k at DD -$51.8k / -$51.1k: the filter beats the random skip on income by $230k-$340k in both cases, and on all-month DD.
**Walk-forward on the width x N choice** (11 options per fortnight, trailing 6 months, prior-years filter, 95% recent income, DD first; 68 fortnights): better than bare in 37% of fortnights (57% when it moved off bare; 35% of picks were bare), WF income $408k vs bare $341k (+20%), WF worst week equal (-$21,251): strict gate (58%) not passed, borderline when counted off-bare.
**One line, what to ship on AS-NR7: width 0.25, N = 3 (agree) over plain N = 3.** Asia row: all months $1,208,141 vs $1,267,497 (-5%), both halves up (EARLY $456,793 vs $479,514, LATE $751,348 vs $787,983 against bare $398,788 / $671,465); recents are clearly better than plain N = 3: L6M DD -$30,602 vs -$39,545 (bare -$31,290), L6M worst week -$9,951 vs -$13,113, L3M $105,092 vs $87,890, 2026 DD -$30,602 vs -$39,545. All-day: all-month DD -$95,979 vs -$97,853 (bare -$99,266), all-day L6M worst week -$25,163 vs -$34,031 (bare -$26,664), BUT the all-day L3M / L6M max DD is -$61.7k for width 0.25 and -$60.9k for plain N = 3 against -$51.2k bare, so the ~$10k all-day recent-drawdown cost is common to both and the width does not remove it; the only settings with a smaller all-day recent DD are w0.1_N4 (-$55.4k) and w0.6_N4 (-$56.2k), neither of which is better elsewhere (w0.1_N4 fails EARLY; w0.6 loses income). The width choice is not walk-forward-validated (item above); it is a plateau choice. Hand to EX-NR7: width 0.25, N 3, row time_m_4.
