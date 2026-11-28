# SUNDAY V40D ROWS (W-SUNDAY-MX) 28 Nov 18:12Z

**BOTTOM LINE**
- NY AM v40d): max DD -$128,162 (as sent -$137,104, live -$200,647), income $2,257,069 ($2,450,021, $3,498,291), worst week -$69,741, give-back losers 395 -> 1, largest give-back $18,710, full stops 2729 -> 2601. Per book: NY-FIB key (price -$19,470 of book income, give-back losers 227 -> 1, full stops 367 -> 475); NY-VALUE key (price -$178,043 of book income, give-back losers 69 -> 0, full stops 783 -> 679); NY-NODE key (price -$57,157 of book income, give-back losers 0 -> 0, full stops 584 -> 585); NY-OFI key (price $61,718 of book income, give-back losers 99 -> 0, full stops 995 -> 862).
- Asia v40d): max DD -$62,008 (as sent -$60,946, live -$67,941), income $954,759 ($1,157,521, $914,998), worst week -$35,572, give-back losers 78 -> 0, largest give-back $10,735, full stops 1308 -> 1025. Per book: AS-NR7 key (price -$135,938 of book income, give-back losers 61 -> 0, full stops 737 -> 467); AS-RSI key (price -$54,916 of book income, give-back losers 17 -> 0, full stops 109 -> 94); AS-VWAPBRK key (price -$11,907 of book income, give-back losers 0 -> 0, full stops 462 -> 464).
- NY PM v40d): max DD -$59,225 (as sent -$54,114, live -$134,363), income $854,472 ($894,829, $1,129,115), worst week -$32,738, give-back losers 66 -> 19, largest give-back $18,351, full stops 221 -> 197. Per book: NP-ZN key (price -$56,463 of book income, give-back losers 66 -> 19, full stops 1 -> 4); NP-YM key (price $16,106 of book income, give-back losers 0 -> 0, full stops 220 -> 193).
- London v40d): max DD -$132,055 (as sent -$128,414, live -$224,333), income $580,359 ($727,063, $913,621), worst week -$51,961, give-back losers 48 -> 75, largest give-back $16,880, full stops 1477 -> 1072. Per book: LO-CRUDE key (price -$12,388 of book income, give-back losers 0 -> 0, full stops 114 -> 72); LO MF2 key (price -$27,707 of book income, give-back losers 0 -> 0, full stops 1124 -> 888); LO-ZB key (price -$106,610 of book income, give-back losers 48 -> 75, full stops 239 -> 112).

Exact engine, 42 months, p484, layer dollar caps NOT re-fitted. v40d = combination of the best of round 3: NY AM v40c C + OFI and VALUE loss keys (frontier knee); Asia v40c C with late50 ON + NR7 loss key; London CRUDE tr100 (target kept) + MF2 g67a70 + ZB tr50 + loss keys on MF2 and ZB; NY PM = v40c C (no loss key pays). Full stop = realised loss >= 90% of the stop.

## NY AM

### Loss-key frontier (cumulative, greedy by stops cut per $; on v40c C)

| row | full stops | stops cut | income | income price | max DD | DD change | worst week |
|---|---|---|---|---|---|---|---|
| v40c C (no loss key) | 2763 | +0 | $2,338,192 | $0 | -$124,011 | $0 | -$70,496 |
| + OFI | 2662 | -101 | $2,307,165 | -$31,028 | -$125,777 | -$1,766 | -$69,866 |
| + OFI + VALUE | 2601 | -162 | $2,257,069 | -$81,123 | -$128,162 | -$4,151 | -$69,741 |
| + OFI + VALUE + FIB | 2484 | -279 | $2,097,195 | -$240,997 | -$141,939 | -$17,928 | -$92,970 |
| all four (v40c CL) | 2452 | -311 | $2,014,132 | -$324,060 | -$134,529 | -$10,518 | -$76,261 |

### v40d candidate

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | up >= 50 pts then LOSS n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $3,498,291 | -$200,647 | -$110,130 | $49,934 | $506,856 / -$54,493 | $1,463,415 / -$69,974 | $1,348,100 | n/a (old rows have no best_px) | n/a | 3855 / -$20,565,485 |
| chosen as sent | $2,450,021 | -$137,104 | -$93,021 | $40,204 | $409,158 / -$43,563 | $1,015,384 / -$95,317 | $1,130,503 | 395 / -$1,924,600 | $28,645 | 2729 / -$13,821,165 |
| v40c C | $2,338,192 | -$124,011 | -$70,496 | $35,310 | $232,825 / -$81,522 | $840,514 / -$81,522 | $1,244,024 | 1 / -$1,605 | $18,710 | 2763 / -$14,492,895 |
| v40d candidate | $2,257,069 | -$128,162 | -$69,741 | $35,150 | $213,777 / -$80,637 | $819,949 / -$80,637 | $1,190,626 | 1 / -$1,605 | $18,710 | 2601 / -$13,925,110 |

## Asia

### Loss-key frontier (cumulative, greedy by stops cut per $; on v40c C)

| row | full stops | stops cut | income | income price | max DD | DD change | worst week |
|---|---|---|---|---|---|---|---|
| v40c C (no loss key) | 1272 | +0 | $1,085,929 | $0 | -$70,967 | $0 | -$38,455 |
| + NR7 | 1015 | -257 | $1,040,488 | -$45,440 | -$65,446 | $5,521 | -$35,659 |
| + NR7 + VWAPBRK | 896 | -376 | $903,999 | -$181,930 | -$94,361 | -$23,394 | -$34,478 |
| all three (v40c CL) | 808 | -464 | $752,188 | -$333,741 | -$100,130 | -$29,163 | -$38,616 |

### v40d candidate

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | up >= 50 pts then LOSS n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $914,998 | -$67,941 | -$37,409 | $17,867 | $154,302 / -$36,934 | $462,565 / -$36,934 | $378,957 | n/a (old rows have no best_px) | n/a | 1534 / -$4,478,034 |
| chosen as sent | $1,157,521 | -$60,946 | -$36,691 | $18,820 | $161,182 / -$31,542 | $495,719 / -$31,542 | $467,377 | 78 / -$148,605 | $12,000 | 1308 / -$3,739,660 |
| v40c C | $1,085,929 | -$70,967 | -$38,455 | $18,173 | $130,140 / -$29,545 | $508,384 / -$29,545 | $452,742 | 0 / $0 | $10,735 | 1272 / -$3,608,655 |
| v40d candidate | $954,759 | -$62,008 | -$35,572 | $16,473 | $116,017 / -$33,358 | $393,222 / -$33,358 | $384,095 | 0 / $0 | $10,735 | 1025 / -$2,708,191 |

## NY PM

### Loss-key frontier (cumulative, greedy by stops cut per $; on v40c C)

| row | full stops | stops cut | income | income price | max DD | DD change | worst week |
|---|---|---|---|---|---|---|---|
| v40c C (no loss key) | 197 | +0 | $854,472 | $0 | -$59,225 | $0 | -$32,738 |
| + YM | 74 | -123 | $644,543 | -$209,929 | -$64,619 | -$5,393 | -$28,128 |
| both (v40c CL) | 74 | -123 | $657,864 | -$196,608 | -$61,786 | -$2,561 | -$28,128 |

### v40d candidate

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | up >= 50 pts then LOSS n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $1,129,115 | -$134,363 | -$44,139 | $17,638 | $199,258 / -$20,350 | $386,078 / -$30,613 | $535,893 | n/a (old rows have no best_px) | n/a | 2044 / -$5,714,094 |
| chosen as sent | $894,829 | -$54,114 | -$31,009 | $11,355 | $130,192 / -$11,657 | $251,457 / -$34,604 | $430,917 | 66 / -$250,413 | $24,126 | 221 / -$1,202,441 |
| v40c C | $854,472 | -$59,225 | -$32,738 | $11,578 | $145,814 / -$10,961 | $195,869 / -$51,740 | $390,998 | 19 / -$92,200 | $18,351 | 197 / -$1,083,307 |
| v40d candidate | $854,472 | -$59,225 | -$32,738 | $11,578 | $145,814 / -$10,961 | $195,869 / -$51,740 | $390,998 | 19 / -$92,200 | $18,351 | 197 / -$1,083,307 |

## London

### Loss-key frontier (cumulative, greedy by stops cut per $; on v40c C)

| row | full stops | stops cut | income | income price | max DD | DD change | worst week |
|---|---|---|---|---|---|---|---|
| v40c C (no loss key) | 1227 | +0 | $311,352 | $0 | -$105,731 | $0 | -$36,340 |
| + MF2 | 1030 | -197 | $309,557 | -$1,795 | -$103,302 | $2,429 | -$34,964 |
| + MF2 + ZB | 978 | -249 | $283,065 | -$28,287 | -$97,466 | $8,265 | -$33,260 |
| all three (v40c CL) | 924 | -303 | $200,879 | -$110,473 | -$83,481 | $22,250 | -$30,745 |

### v40d candidate

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | up >= 50 pts then LOSS n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $913,621 | -$224,333 | -$107,350 | $22,877 | $234,166 / -$39,760 | $528,187 / -$39,760 | $6,885 | n/a (old rows have no best_px) | n/a | 1478 / -$6,762,055 |
| chosen as sent | $727,063 | -$128,414 | -$59,316 | $16,920 | $191,895 / -$38,910 | $419,327 / -$38,910 | $238,739 | 48 / -$91,930 | $19,140 | 1477 / -$3,297,800 |
| v40c C | $311,352 | -$105,731 | -$36,340 | $12,789 | $168,689 / -$44,056 | $208,394 / -$53,677 | $77,831 | 73 / -$10,035 | $16,880 | 1227 / -$2,474,160 |
| v40d candidate | $580,359 | -$132,055 | -$51,961 | $15,350 | $159,052 / -$48,807 | $278,632 / -$48,807 | $180,834 | 75 / -$10,280 | $16,880 | 1072 / -$2,057,870 |

