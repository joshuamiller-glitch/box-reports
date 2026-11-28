# SUNDAY V40B ROWS (W-SUNDAY-MX) 28 Nov 16:33Z

## ANSWER FIRST
- NY AM: v40b key set max DD -$175,821 vs as-sent -$137,104 vs live -$200,647; income $2,110,525 vs $2,450,021 vs $3,498,291; worst week -$65,925 vs -$93,021; give-back losers (>= 50 pts) 1 (-$1,605) vs 395 (-$1,924,600); full stops 2630 vs 2729.
- Asia: v40b key set max DD -$60,946 vs as-sent -$60,946 vs live -$67,941; income $1,157,521 vs $1,157,521 vs $914,998; worst week -$36,691 vs -$36,691; give-back losers (>= 50 pts) 78 (-$148,605) vs 78 (-$148,605); full stops 1308 vs 1308.
- NY PM: v40b key set max DD -$85,019 vs as-sent -$54,114 vs live -$134,363; income $599,399 vs $894,829 vs $1,129,115; worst week -$30,562 vs -$31,009; give-back losers (>= 50 pts) 0 ($0) vs 66 (-$250,413); full stops 202 vs 221.
- London: v40b key set max DD -$115,348 vs as-sent -$128,414 vs live -$224,333; income $646,945 vs $727,063 vs $913,621; worst week -$58,882 vs -$59,316; give-back losers (>= 50 pts) 73 (-$10,035) vs 48 (-$91,930); full stops 1402 vs 1477.

Exact engine, 42 months (Nov 2025 excluded), p484, layer dollar caps NOT re-fitted. v40b key set on the chosen Sunday mixes (NY AM drift removed; Asia drift removed, no late50; London drift at 1 lot + late75; NY PM drift removed + late50). "up >= 50 pts at peak, closed at loss" uses the engine best_px (MFE) and is n/a on the live rows (older rows have no best_px). Full stop = realised loss >= 90% of the book stop distance. London engine set has no LK / TK / NFT keys on any book, so LO-ZB tr50 replaces its bracket target only.

## NY AM

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | up >= 50 pts at peak then LOSS: n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $3,498,291 | -$200,647 | -$110,130 | $49,934 | $506,856 / -$54,493 | $1,463,415 / -$69,974 | $1,348,100 | n/a (old rows have no best_px) | n/a | 3855 / -$20,565,485 |
| (a) chosen mix as in v40 | $2,450,021 | -$137,104 | -$93,021 | $40,204 | $409,158 / -$43,563 | $1,015,384 / -$95,317 | $1,130,503 | 395 / -$1,924,600 | $28,645 | 2729 / -$13,821,165 |
| (b) v40b KEY SET | $2,110,525 | -$175,821 | -$65,925 | $35,137 | $191,363 / -$72,640 | $800,333 / -$72,640 | $1,089,548 | 1 / -$1,605 | $18,710 | 2630 / -$14,151,785 |

Per book (v40b key set vs (a) as sent): book key | trades | net $ (a -> key) | up >= 50 pts then loss n / $ (a -> key) | largest give-back $ (a -> key) | full stops n / $ (a -> key)

| book | key | trades a / key | book net a -> key | give-back losers a -> key | largest give-back a -> key | full stops a -> key |
|---|---|---|---|---|---|---|
| NY-FIB MF1 | g75a30 | 1677 / 3731 | $1,097,033 -> $1,081,596 | 227 (-$1,436,595) -> 1 (-$1,605) | $28,645 -> $18,710 | 367 (-$3,516,650) -> 476 (-$4,470,425) |
| NY-VALUE MF2 | g67a50 | 2019 / 2684 | $401,285 -> $10,890 | 69 (-$266,500) -> 0 ($0) | $14,270 -> $10,695 | 783 (-$3,568,790) -> 760 (-$3,475,700) |
| NY-NODE MF4 | g67a70 | 4272 / 4264 | $702,898 -> $690,651 | 0 ($0) -> 0 ($0) | $13,245 -> $13,245 | 584 (-$4,007,480) -> 582 (-$3,992,120) |
| NY-OFI MF5 | tr50 | 2654 / 3078 | $248,806 -> $327,388 | 99 (-$221,505) -> 0 ($0) | $7,135 -> $5,385 | 995 (-$2,728,245) -> 812 (-$2,213,540) |

Replacement grid (ONE book code replaced inside the v40b mix; whole-session figures): income / max DD / worst week / give-back losers n.

- NY-FIB MF1 (key *g75a30): g50a50: pending | g67a50: pending | g67a70: pending | g75a30*: $2,110,525 / -$175,821 / -$65,925 / 1 | g75a50: pending | g75a70: pending | tr50: pending | tr100: pending
- NY-VALUE MF2 (key *g67a50): g50a50: pending | g67a50*: $2,110,525 / -$175,821 / -$65,925 / 1 | g67a70: pending | g75a30: pending | g75a50: pending | g75a70: pending | tr50: pending | tr100: pending
- NY-NODE MF4 (key *g67a70): g50a50: pending | g67a50: pending | g67a70*: $2,110,525 / -$175,821 / -$65,925 / 1 | g75a30: pending | g75a50: pending | g75a70: pending | tr50: pending | tr100: pending
- NY-OFI MF5 (key *tr50): g50a50: pending | g67a50: pending | g67a70: pending | g75a30: pending | g75a50: pending | g75a70: pending | tr50*: $2,110,525 / -$175,821 / -$65,925 / 1 | tr100: pending

Loss-side keys for NY-FIB / NY-VALUE / NY-OFI (added to the NY v40b key set one at a time; base = key set max DD -$175,821, income $2,110,525):

- NY-FIB MF1: sc50_10: pending | zh30: pending | cx60: pending
- NY-VALUE MF2: zs30: pending | cx80: pending | sc50_10: pending
- NY-OFI MF5: cx40: pending | cx60: pending | sc50_10: pending

## Asia

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | up >= 50 pts at peak then LOSS: n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $914,998 | -$67,941 | -$37,409 | $17,867 | $154,302 / -$36,934 | $462,565 / -$36,934 | $378,957 | n/a (old rows have no best_px) | n/a | 1534 / -$4,478,034 |
| (a) chosen mix as in v40 | $1,157,521 | -$60,946 | -$36,691 | $18,820 | $161,182 / -$31,542 | $495,719 / -$31,542 | $467,377 | 78 / -$148,605 | $12,000 | 1308 / -$3,739,660 |
| (b) v40b KEY SET | $1,157,521 | -$60,946 | -$36,691 | $18,820 | $161,182 / -$31,542 | $495,719 / -$31,542 | $467,377 | 78 / -$148,605 | $12,000 | 1308 / -$3,739,660 |

Per book (v40b key set vs (a) as sent): book key | trades | net $ (a -> key) | up >= 50 pts then loss n / $ (a -> key) | largest give-back $ (a -> key) | full stops n / $ (a -> key)

| book | key | trades a / key | book net a -> key | give-back losers a -> key | largest give-back a -> key | full stops a -> key |
|---|---|---|---|---|---|---|
| AS-NR7 MF1 | live key | 1969 / 1969 | $452,908 -> $452,908 | 61 (-$145,830) -> 61 (-$145,830) | $12,000 -> $12,000 | 737 (-$1,900,555) -> 737 (-$1,900,555) |
| AS-RSI MF2 | live key | 639 / 639 | $252,145 -> $252,145 | 17 (-$2,775) -> 17 (-$2,775) | $11,595 -> $11,595 | 109 (-$412,570) -> 109 (-$412,570) |
| AS-VWAPBRK MF3 | tr100 | 1943 / 1943 | $452,468 -> $452,468 | 0 ($0) -> 0 ($0) | $8,105 -> $8,105 | 462 (-$1,426,535) -> 462 (-$1,426,535) |

Replacement grid (ONE book code replaced inside the v40b mix; whole-session figures): income / max DD / worst week / give-back losers n.

- AS-VWAPBRK MF3 (key *tr100): g50a50: $1,121,613 / -$63,998 / -$40,875 / 78 | g67a50: $1,102,118 / -$62,426 / -$41,609 / 78 | g67a70: $1,103,033 / -$72,611 / -$35,166 / 79 | g75a30: $871,954 / -$98,622 / -$32,054 / 78 | g75a50: $1,031,165 / -$69,034 / -$40,769 / 78 | g75a70: $1,036,567 / -$79,674 / -$34,347 / 79 | tr50: $1,019,403 / -$62,589 / -$42,340 / 76 | tr100*: $1,157,521 / -$60,946 / -$36,691 / 78
  -> best code for AS-VWAPBRK: tr100 (max DD -$60,946 vs key -$60,946; income $1,157,521 vs $1,157,521) = the v40b key itself (key does not hurt)

## NY PM

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | up >= 50 pts at peak then LOSS: n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $1,129,115 | -$134,363 | -$44,139 | $17,638 | $199,258 / -$20,350 | $386,078 / -$30,613 | $535,893 | n/a (old rows have no best_px) | n/a | 2044 / -$5,714,094 |
| (a) chosen mix as in v40 | $894,829 | -$54,114 | -$31,009 | $11,355 | $130,192 / -$11,657 | $251,457 / -$34,604 | $430,917 | 66 / -$250,413 | $24,126 | 221 / -$1,202,441 |
| (b) v40b KEY SET | $599,399 | -$85,019 | -$30,562 | $11,031 | $93,388 / -$20,315 | $112,350 / -$48,764 | $310,247 | 0 / $0 | $16,176 | 202 / -$1,105,427 |

Per book (v40b key set vs (a) as sent): book key | trades | net $ (a -> key) | up >= 50 pts then loss n / $ (a -> key) | largest give-back $ (a -> key) | full stops n / $ (a -> key)

| book | key | trades a / key | book net a -> key | give-back losers a -> key | largest give-back a -> key | full stops a -> key |
|---|---|---|---|---|---|---|
| NP-ZN MF2 | g75a30 | 626 / 1044 | $497,462 -> $194,243 | 66 (-$250,413) -> 0 ($0) | $24,126 -> $16,176 | 1 (-$13,161) -> 4 (-$37,247) |
| NP-YM MF3 | g67a70 | 1190 / 1258 | $397,367 -> $405,156 | 0 ($0) -> 0 ($0) | $13,390 -> $12,645 | 220 (-$1,189,280) -> 198 (-$1,068,180) |

Replacement grid (ONE book code replaced inside the v40b mix; whole-session figures): income / max DD / worst week / give-back losers n.

- NP-ZN MF2 (key *g75a30): g50a50: $731,653 / -$68,900 / -$33,344 / 19 | g67a50: $784,261 / -$73,820 / -$32,639 / 20 | g67a70: $816,623 / -$55,625 / -$32,489 / 51 | g75a30*: $599,399 / -$85,019 / -$30,562 / 0 | g75a50: $854,472 / -$59,225 / -$32,738 / 19 | g75a70: $888,728 / -$55,175 / -$32,489 / 49 | tr50: $836,752 / -$56,124 / -$34,744 / 18 | tr100: $732,687 / -$58,390 / -$32,489 / 85
  -> best code for NP-ZN: g75a70 (max DD -$55,175 vs key -$85,019; income $888,728 vs $599,399)
- NP-YM MF3 (key *g67a70): g50a50: $492,736 / -$55,977 / -$31,182 / 0 | g67a50: $434,062 / -$73,527 / -$30,727 / 0 | g67a70*: $599,399 / -$85,019 / -$30,562 / 0 | g75a30: $354,856 / -$119,355 / -$24,877 / 0 | g75a50: $424,892 / -$70,492 / -$31,317 / 0 | g75a70: $561,815 / -$97,674 / -$30,822 / 0 | tr50: $585,344 / -$122,318 / -$31,942 / 0 | tr100: $670,107 / -$102,310 / -$30,876 / 106
  -> best code for NP-YM: g67a70 (max DD -$85,019 vs key -$85,019; income $599,399 vs $599,399) = the v40b key itself (key does not hurt)

## London

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | up >= 50 pts at peak then LOSS: n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $913,621 | -$224,333 | -$107,350 | $22,877 | $234,166 / -$39,760 | $528,187 / -$39,760 | $6,885 | n/a (old rows have no best_px) | n/a | 1478 / -$6,762,055 |
| (a) chosen mix as in v40 | $727,063 | -$128,414 | -$59,316 | $16,920 | $191,895 / -$38,910 | $419,327 / -$38,910 | $238,739 | 48 / -$91,930 | $19,140 | 1477 / -$3,297,800 |
| (b) v40b KEY SET | $646,945 | -$115,348 | -$58,882 | $15,832 | $225,393 / -$39,804 | $393,464 / -$39,804 | $156,526 | 73 / -$10,035 | $19,140 | 1402 / -$3,051,040 |

Per book (v40b key set vs (a) as sent): book key | trades | net $ (a -> key) | up >= 50 pts then loss n / $ (a -> key) | largest give-back $ (a -> key) | full stops n / $ (a -> key)

| book | key | trades a / key | book net a -> key | give-back losers a -> key | largest give-back a -> key | full stops a -> key |
|---|---|---|---|---|---|---|
| LO-CRUDE MF1 | live key | 1133 / 1133 | $483,746 -> $483,746 | 0 ($0) -> 0 ($0) | $19,140 -> $19,140 | 114 (-$1,500,880) -> 114 (-$1,500,880) |
| LO MF2 MF2 | live key | 3119 / 3119 | $84,534 -> $84,534 | 0 ($0) -> 0 ($0) | $1,800 -> $1,800 | 1124 (-$994,390) -> 1124 (-$994,390) |
| LO-ZB MF3 | tr50 | 1868 / 1809 | $158,783 -> $78,665 | 48 (-$91,930) -> 73 (-$10,035) | $7,155 -> $5,985 | 239 (-$802,530) -> 164 (-$555,770) |

Replacement grid (ONE book code replaced inside the v40b mix; whole-session figures): income / max DD / worst week / give-back losers n.

- LO-ZB MF3 (key *tr50): g50a50: $573,685 / -$127,248 / -$66,881 / 0 | g67a50: $616,353 / -$136,138 / -$66,120 / 0 | g67a70: $603,829 / -$135,487 / -$65,786 / 0 | g75a30: $595,907 / -$134,856 / -$61,464 / 0 | g75a50: $690,141 / -$125,147 / -$65,810 / 0 | g75a70: $634,365 / -$129,787 / -$65,116 / 0 | tr50*: $646,945 / -$115,348 / -$58,882 / 73 | tr100: $689,999 / -$130,040 / -$57,737 / 155
  -> best code for LO-ZB: tr50 (max DD -$115,348 vs key -$115,348; income $646,945 vs $646,945) = the v40b key itself (key does not hurt)

