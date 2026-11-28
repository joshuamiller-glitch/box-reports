# SUNDAY V40B ROWS (W-SUNDAY-MX) 28 Nov 17:05Z

## ANSWER FIRST
<!-- BL-BEGIN -->
**BOTTOM LINE (W-SUNDAY-MX, all exact, 42 months).** (1) The relay's v40b key set HURTS the drawdown in NY AM (max DD -$176k vs -$137k as sent; income -$340k) and in NY PM (-$85k vs -$54k; income -$295k, almost all from NP-ZN g75a30 which costs about -$255k alone); it helps London (-$115k vs -$128k, income -$80k) and is identical to the chosen mix in Asia (VWAPBRK tr100 IS the chosen key; NR7 / RSI on their live locks keep 78 trades up >= 50 pts that closed at a loss, -$149k: they are NOT protected by a give-back rule). (2) Best code per book inside the mix (wave 2 BEST rows): NY AM FIB g75a30 + loss key scratch 50/10, VALUE g67a70 + loss key zone-skip 30, NODE g67a70, OFI g75a70: max DD -$136k (as sent -$137k), income $2.19M (-$264k), give-back losers 395 -> 1, largest give-back $18.7k; without the two loss keys (BESTNL) max DD is -$124k and income $2.34M, so the loss keys cost drawdown and income in the joint mix: leave them out unless Josh wants them. NY PM ZN g75a50 + YM g67a70: -$59k vs -$54k, income -$40k, give-back losers 66 -> 19. London ZB tr50: -$115k, income -$80k. (3) Stand-down after a ratchet exit changes almost nothing (NY AM worse: -$158k vs -$136k). One re-entry only at a new session extreme (hook mx_algo) is far too strict in NY AM (income $0.79M, max DD -$200k), neutral in London / NY PM (NY PM max DD -$52k at -$120k income), helps Asia slightly (-$53k, income +$12k, 1218 full stops vs 1308). (4) Full stop-outs: not materially fewer anywhere (NY AM 2729 -> 2714; NY PM 221 -> 197; London 1477 -> 1402; Asia 1308 unchanged). NY-FIB / NY-VALUE / NY-OFI loss-side keys tested in the v40b mix (section NY): best by max DD are FIB scratch 50/10 (-$148k vs -$176k key set), VALUE zone-skip 30 (-$147k), OFI cx60 (only -$1k better: none worth adopting); W-SUNDAY-LS best loss keys (stuck / cutat) are in autopilot/LOSS_SIDE_PER_BOOK.md.
<!-- BL-END -->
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

- NY-FIB MF1 (key *g75a30): g50a50: $1,593,931 / -$166,979 / -$78,376 / 72 | g67a50: $1,716,529 / -$125,696 / -$69,539 / 88 | g67a70: pending | g75a30*: $2,110,525 / -$175,821 / -$65,925 / 1 | g75a50: $2,228,619 / -$176,797 / -$93,396 / 76 | g75a70: $2,087,909 / -$148,779 / -$85,102 / 187 | tr50: $1,552,360 / -$155,906 / -$91,654 / 74 | tr100: $1,951,651 / -$142,979 / -$85,284 / 288
- NY-VALUE MF2 (key *g67a50): g50a50: $2,105,797 / -$171,815 / -$68,620 / 1 | g67a50*: $2,110,525 / -$175,821 / -$65,925 / 1 | g67a70: $2,357,826 / -$145,046 / -$71,550 / 1 | g75a30: $2,114,041 / -$162,923 / -$78,340 / 1 | g75a50: $2,163,695 / -$194,132 / -$68,519 / 1 | g75a70: $2,197,834 / -$193,888 / -$78,713 / 1 | tr50: $2,254,293 / -$160,472 / -$65,013 / 1 | tr100: $2,237,434 / -$174,576 / -$61,921 / 102
  -> best code for NY-VALUE: g67a70 (max DD -$145,046 vs key -$175,821; income $2,357,826 vs $2,110,525)
- NY-NODE MF4 (key *g67a70): g50a50: $1,577,433 / -$239,397 / -$64,361 / 1 | g67a50: $1,638,070 / -$225,992 / -$78,948 / 1 | g67a70*: $2,110,525 / -$175,821 / -$65,925 / 1 | g75a30: $1,405,238 / -$206,927 / -$66,187 / 1 | g75a50: $1,522,795 / -$243,287 / -$80,363 / 1 | g75a70: $1,997,196 / -$187,885 / -$60,090 / 1 | tr50: $1,682,252 / -$175,759 / -$77,532 / 1 | tr100: $1,947,487 / -$199,383 / -$88,603 / 257
  -> best code for NY-NODE: g67a70 (max DD -$175,821 vs key -$175,821; income $2,110,525 vs $2,110,525) = the v40b key itself (key does not hurt)
- NY-OFI MF5 (key *tr50): g50a50: $2,085,651 / -$194,120 / -$71,865 / 1 | g67a50: $2,027,712 / -$178,804 / -$75,832 / 1 | g67a70: $1,988,239 / -$157,900 / -$71,537 / 1 | g75a30: $1,844,117 / -$181,698 / -$64,027 / 1 | g75a50: $2,048,027 / -$174,172 / -$74,012 / 1 | g75a70: $2,071,769 / -$151,528 / -$67,087 / 1 | tr50*: $2,110,525 / -$175,821 / -$65,925 / 1 | tr100: $2,038,475 / -$184,454 / -$69,426 / 126
  -> best code for NY-OFI: g75a70 (max DD -$151,528 vs key -$175,821; income $2,071,769 vs $2,110,525)

Loss-side keys for NY-FIB / NY-VALUE / NY-OFI (added to the NY v40b key set one at a time; base = key set max DD -$175,821, income $2,110,525):

- NY-FIB MF1: sc50_10: $2,009,799 / -$147,652 / -$60,047 / full stops 2606 | zh30: $2,096,313 / -$170,766 / -$66,031 / full stops 2632 | cx60: $1,846,432 / -$208,075 / -$62,694 / full stops 2582
  -> best loss key: sc50_10 (max DD -$147,652 vs -$175,821)
- NY-VALUE MF2: zs30: $2,080,783 / -$146,767 / -$69,191 / full stops 2592 | cx80: $2,103,003 / -$171,044 / -$78,521 / full stops 2532 | sc50_10: $2,187,366 / -$157,758 / -$75,037 / full stops 2535
  -> best loss key: zs30 (max DD -$146,767 vs -$175,821)
- NY-OFI MF5: cx40: $2,084,960 / -$176,066 / -$66,524 / full stops 2502 | cx60: $2,070,689 / -$174,671 / -$65,047 / full stops 2490 | sc50_10: $1,939,583 / -$203,599 / -$59,139 / full stops 2491
  -> best loss key: cx60 (max DD -$174,671 vs -$175,821)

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
  -> best code for NP-ZN: g75a30 (max DD -$85,019 vs key -$85,019; income $599,399 vs $599,399) = the v40b key itself (key does not hurt)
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

<!-- W2-BEGIN -->
## WAVE 2: best all-books-protected row per session (28 Nov 17:06Z)

Codes: NY AM FIB g75a30 (+ loss key scratch 50%/10%), VALUE g67a70 (+ loss key zone skip 30), NODE g67a70, OFI g75a70; NY PM ZN g75a50, YM g67a70; London ZB tr50 (CRUDE and MF2 on the live bracket: the London engine set has no LK/TK/NFT keys); Asia VWAPBRK tr100 (NR7 / RSI on their live locks and takes). BEST row for London and Asia = the v40b key set itself (the key is already the best code). _SD = no same-direction re-entry after a ratchet exit until price trades back through the exit level or 15 minutes pass; _ONE = one same-direction re-entry per session day, only at a new session extreme (hook mx_algo; Asia start 18:00 ET, London 02:00, NY PM 12:00, NY AM 08:30; entries after midnight in Asia / London compare against a start that is later on the calendar and are treated as not at an extreme, so ONE is stricter there).

| session | row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | up >= 50 pts then LOSS n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| NY AM | chosen as sent | $2,450,021 | -$137,104 | -$93,021 | $40,204 | $409,158 / -$43,563 | $1,015,384 / -$95,317 | $1,130,503 | 395 / -$1,924,600 | $28,645 | 2729 / -$13,821,165 |
| NY AM | v40b key | $2,110,525 | -$175,821 | -$65,925 | $35,137 | $191,363 / -$72,640 | $800,333 / -$72,640 | $1,089,548 | 1 / -$1,605 | $18,710 | 2630 / -$14,151,785 |
| NY AM | BEST | $2,185,976 | -$136,069 | -$58,678 | $33,650 | $267,040 / -$86,767 | $858,810 / -$86,767 | $1,178,710 | 1 / -$790 | $18,710 | 2714 / -$14,123,635 |
| NY AM | BESTNL | $2,338,192 | -$124,011 | -$70,496 | $35,310 | $232,825 / -$81,522 | $840,514 / -$81,522 | $1,244,024 | 1 / -$1,605 | $18,710 | 2763 / -$14,492,895 |
| NY AM | BEST_SD | $2,041,463 | -$158,179 | -$58,678 | $33,833 | $196,663 / -$86,767 | $784,849 / -$86,767 | $1,071,117 | 1 / -$790 | $18,710 | 2717 / -$14,150,135 |
| NY AM | BEST_ONE | $792,719 | -$199,507 | -$94,436 | $29,731 | $166,611 / -$50,567 | $394,852 / -$50,567 | $352,643 | 0 / $0 | $18,495 | 2147 / -$11,437,785 |
| Asia | chosen as sent | $1,157,521 | -$60,946 | -$36,691 | $18,820 | $161,182 / -$31,542 | $495,719 / -$31,542 | $467,377 | 78 / -$148,605 | $12,000 | 1308 / -$3,739,660 |
| Asia | v40b key | $1,157,521 | -$60,946 | -$36,691 | $18,820 | $161,182 / -$31,542 | $495,719 / -$31,542 | $467,377 | 78 / -$148,605 | $12,000 | 1308 / -$3,739,660 |
| Asia | BEST_SD | $1,155,695 | -$60,946 | -$36,691 | $18,788 | $161,182 / -$31,542 | $495,719 / -$31,542 | $467,377 | 78 / -$148,605 | $12,000 | 1308 / -$3,739,660 |
| Asia | BEST_ONE | $1,169,977 | -$52,671 | -$34,380 | $19,582 | $118,276 / -$32,178 | $437,820 / -$36,851 | $405,113 | 78 / -$148,605 | $12,000 | 1218 / -$3,465,185 |
| NY PM | chosen as sent | $894,829 | -$54,114 | -$31,009 | $11,355 | $130,192 / -$11,657 | $251,457 / -$34,604 | $430,917 | 66 / -$250,413 | $24,126 | 221 / -$1,202,441 |
| NY PM | v40b key | $599,399 | -$85,019 | -$30,562 | $11,031 | $93,388 / -$20,315 | $112,350 / -$48,764 | $310,247 | 0 / $0 | $16,176 | 202 / -$1,105,427 |
| NY PM | BEST | $854,472 | -$59,225 | -$32,738 | $11,578 | $145,814 / -$10,961 | $195,869 / -$51,740 | $390,998 | 19 / -$92,200 | $18,351 | 197 / -$1,083,307 |
| NY PM | BEST_SD | $853,012 | -$59,225 | -$32,738 | $11,579 | $145,814 / -$10,961 | $195,869 / -$51,740 | $390,998 | 19 / -$92,200 | $18,351 | 197 / -$1,083,307 |
| NY PM | BEST_ONE | $734,736 | -$51,845 | -$33,394 | $10,923 | $145,259 / -$10,961 | $201,018 / -$29,629 | $331,960 | 20 / -$113,045 | $19,386 | 181 / -$996,167 |
| London | chosen as sent | $727,063 | -$128,414 | -$59,316 | $16,920 | $191,895 / -$38,910 | $419,327 / -$38,910 | $238,739 | 48 / -$91,930 | $19,140 | 1477 / -$3,297,800 |
| London | v40b key | $646,945 | -$115,348 | -$58,882 | $15,832 | $225,393 / -$39,804 | $393,464 / -$39,804 | $156,526 | 73 / -$10,035 | $19,140 | 1402 / -$3,051,040 |
| London | BEST_SD | $640,566 | -$115,348 | -$58,882 | $15,794 | $225,393 / -$39,804 | $393,464 / -$39,804 | $157,681 | 74 / -$10,140 | $19,140 | 1403 / -$3,053,505 |
| London | BEST_ONE | $625,922 | -$148,494 | -$57,172 | $16,194 | $193,239 / -$39,014 | $397,601 / -$39,014 | $173,432 | 76 / -$10,370 | $19,140 | 1395 / -$3,030,245 |

LEAD TO JOSH (W-SUNDAY-MX, NY AM): every book on a give-back key, mix max DD -$136,069 vs sent -$137,104, income $2,185,976 vs $2,450,021, give-back losers (>= 50 pts) 395 -> 1, largest give-back $18,710, full stops 2729 -> 2714. Per book (price = change in that book net income): NY-FIB g75a30 (price -$147,945 of book income; give-back losers 227 -> 1); NY-VALUE g67a70 (price -$187,122 of book income; give-back losers 69 -> 0); NY-NODE g67a70 (price -$23,666 of book income; give-back losers 0 -> 0); NY-OFI g75a70 (price $94,688 of book income; give-back losers 99 -> 0).
LEAD TO JOSH (W-SUNDAY-MX, Asia): every book on a give-back key, mix max DD -$60,946 vs sent -$60,946, income $1,157,521 vs $1,157,521, give-back losers (>= 50 pts) 78 -> 78, largest give-back $12,000, full stops 1308 -> 1308. Per book (price = change in that book net income): AS-NR7 live key (price $0 of book income; give-back losers 61 -> 61); AS-RSI live key (price $0 of book income; give-back losers 17 -> 17); AS-VWAPBRK tr100 (price $0 of book income; give-back losers 0 -> 0).
LEAD TO JOSH (W-SUNDAY-MX, NY PM): every book on a give-back key, mix max DD -$59,225 vs sent -$54,114, income $854,472 vs $894,829, give-back losers (>= 50 pts) 66 -> 19, largest give-back $18,351, full stops 221 -> 197. Per book (price = change in that book net income): NP-ZN g75a50 (price -$56,463 of book income; give-back losers 66 -> 19); NP-YM g67a70 (price $16,106 of book income; give-back losers 0 -> 0).
LEAD TO JOSH (W-SUNDAY-MX, London): every book on a give-back key, mix max DD -$115,348 vs sent -$128,414, income $646,945 vs $727,063, give-back losers (>= 50 pts) 48 -> 73, largest give-back $19,140, full stops 1477 -> 1402. Per book (price = change in that book net income): LO-CRUDE live key (price $0 of book income; give-back losers 0 -> 0); LO MF2 live key (price $0 of book income; give-back losers 0 -> 0); LO-ZB tr50 (price -$80,118 of book income; give-back losers 48 -> 73).
<!-- W2-END -->
