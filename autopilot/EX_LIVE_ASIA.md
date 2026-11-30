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
