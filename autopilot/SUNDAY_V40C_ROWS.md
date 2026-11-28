# SUNDAY V40C ROWS (W-SUNDAY-MX) 28 Nov 17:43Z

**BOTTOM LINE**
- NY AM: v40c C max DD -$124,011 (as sent -$137,104, live -$200,647), income $2,338,192 ($2,450,021, $3,498,291), worst week -$70,496, give-back losers 395 -> 1, full stops 2729 -> 2763. With loss keys CL: max DD -$134,529, income $2,014,132, full stops 2452 (price of the loss keys: -$324,060 income, -$10,518 max DD).
- Asia: v40c C max DD -$70,967 (as sent -$60,946, live -$67,941), income $1,085,929 ($1,157,521, $914,998), worst week -$38,455, give-back losers 78 -> 0, full stops 1308 -> 1272. With loss keys CL: max DD -$100,130, income $752,188, full stops 808 (price of the loss keys: -$333,741 income, -$29,163 max DD).
- NY PM: v40c C max DD -$59,225 (as sent -$54,114, live -$134,363), income $854,472 ($894,829, $1,129,115), worst week -$32,738, give-back losers 66 -> 19, full stops 221 -> 197. With loss keys CL: max DD -$61,786, income $657,864, full stops 74 (price of the loss keys: -$196,608 income, -$2,561 max DD).
- London: v40c C max DD -$105,731 (as sent -$128,414, live -$224,333), income $311,352 ($727,063, $913,621), worst week -$36,340, give-back losers 48 -> 73, full stops 1477 -> 1227. With loss keys CL: max DD -$83,481, income $200,879, full stops 924 (price of the loss keys: -$110,473 income, $22,250 max DD).

Exact engine, 42 months, p484, layer dollar caps NOT re-fitted. C = candidate v40c (best code per book from the tests), CL = C + best loss-side key per book (W-SUNDAY-LS LOSS_SIDE_PER_BOOK.md). Facts as in SUNDAY_V40B_ROWS.md (up >= 50 pts then loss uses engine best_px; full stop = realised loss >= 90% of stop).

Codes: NY AM FIB g75a30 VALUE g67a70 NODE g67a70 OFI g75a70 (no loss keys in C); NY PM (drift removed, late50) ZN g75a50 YM g67a70; London (drift at 1 lot, late75) ZB tr50 CRUDE g67a50 MF2 tr50; Asia (drift removed) VWAPBRK tr100 NR7 tr100_kt RSI g67a50_kt (_kt = bracket target and live lock / take kept). Loss keys CL: NY AM NY-FIB {"rec": {"stuck": [30, 0.25]}}, NY-VALUE {"rec": {"cutat": [15, 0.5]}}, NY-NODE {"rules": [{"kind": "flat", "p": {"d": 36.0}, "ctx": ["fresh"]}]}, NY-OFI {"rec": {"cutat": [15, 0.5]}}; Asia AS-NR7 {"rules": [{"kind": "flat", "p": {"d": 24.0}, "ctx": ["fresh"]}]}, AS-RSI {"rules": [{"kind": "flat", "p": {"d": 24.0}}]}, AS-VWAPBRK {"rec": {"stuck": [30, 0.25]}}; NY PM NP-ZN {"rec": {"cutat": [15, 0.5]}}, NP-YM {"rules": [{"kind": "nft", "p": {"X": 8.0, "N": 20}}]}; London LO-CRUDE {"rec": {"stuck": [30, 0.25]}}, LO MF2 {"rec": {"stuck": [30, 0.25]}}, LO-ZB {"rules": [{"kind": "flat", "p": {"d": 96.0}, "ctx": ["fresh"]}]}

## NY AM

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | up >= 50 pts then LOSS n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $3,498,291 | -$200,647 | -$110,130 | $49,934 | $506,856 / -$54,493 | $1,463,415 / -$69,974 | $1,348,100 | n/a (old rows have no best_px) | n/a | 3855 / -$20,565,485 |
| chosen as sent | $2,450,021 | -$137,104 | -$93,021 | $40,204 | $409,158 / -$43,563 | $1,015,384 / -$95,317 | $1,130,503 | 395 / -$1,924,600 | $28,645 | 2729 / -$13,821,165 |
| v40b best row | $2,338,192 | -$124,011 | -$70,496 | $35,310 | $232,825 / -$81,522 | $840,514 / -$81,522 | $1,244,024 | 1 / -$1,605 | $18,710 | 2763 / -$14,492,895 |
| v40c C | $2,338,192 | -$124,011 | -$70,496 | $35,310 | $232,825 / -$81,522 | $840,514 / -$81,522 | $1,244,024 | 1 / -$1,605 | $18,710 | 2763 / -$14,492,895 |
| v40c CL (+ loss keys) | $2,014,132 | -$134,529 | -$76,261 | $32,863 | $154,060 / -$87,498 | $782,796 / -$87,498 | $991,109 | 1 / -$1,605 | $18,710 | 2452 / -$12,497,940 |
| v40c C + FIB max 3 entries/day | $1,906,749 | -$104,174 | -$77,952 | $26,892 | $252,841 / -$52,321 | $674,992 / -$52,321 | $826,100 | 0 / $0 | $18,510 | 2458 / -$11,497,650 |

Per book (chosen as sent -> v40c C -> v40c CL): book net / give-back losers / largest give-back / full stops

| book | key C | loss key CL | net $ | give-back losers n | largest give-back $ | full stops n |
|---|---|---|---|---|---|---|
| NY-FIB MF1 | g75a30 | {"rec": {"stuck": [30, 0.25]}} | $1,097,033 -> $1,082,372 -> $901,622 | 227 -> 1 -> 1 | $28,645 -> $18,710 -> $18,710 | 367 -> 475 -> 360 |
| NY-VALUE MF2 | g67a70 | {"rec": {"cutat": [15, 0.5]}} | $401,285 -> $269,767 -> $237,102 | 69 -> 0 -> 0 | $14,270 -> $12,230 -> $12,230 | 783 -> 742 -> 680 |
| NY-NODE MF4 | g67a70 | {"rules": [{"kind": "flat", "p": {"d": 36.0}, "ctx": ["fresh"]}]} | $702,898 -> $644,022 -> $568,009 | 0 -> 0 -> 0 | $13,245 -> $13,245 -> $13,245 | 584 -> 584 -> 549 |
| NY-OFI MF5 | g75a70 | {"rec": {"cutat": [15, 0.5]}} | $248,806 -> $342,030 -> $307,399 | 99 -> 0 -> 0 | $7,135 -> $6,085 -> $6,085 | 995 -> 962 -> 863 |

## Asia

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | up >= 50 pts then LOSS n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $914,998 | -$67,941 | -$37,409 | $17,867 | $154,302 / -$36,934 | $462,565 / -$36,934 | $378,957 | n/a (old rows have no best_px) | n/a | 1534 / -$4,478,034 |
| chosen as sent | $1,157,521 | -$60,946 | -$36,691 | $18,820 | $161,182 / -$31,542 | $495,719 / -$31,542 | $467,377 | 78 / -$148,605 | $12,000 | 1308 / -$3,739,660 |
| v40b best row | $1,157,521 | -$60,946 | -$36,691 | $18,820 | $161,182 / -$31,542 | $495,719 / -$31,542 | $467,377 | 78 / -$148,605 | $12,000 | 1308 / -$3,739,660 |
| v40c C | $1,085,929 | -$70,967 | -$38,455 | $18,173 | $130,140 / -$29,545 | $508,384 / -$29,545 | $452,742 | 0 / $0 | $10,735 | 1272 / -$3,608,655 |
| v40c CL (+ loss keys) | $752,188 | -$100,130 | -$38,616 | $17,702 | $88,171 / -$30,199 | $359,932 / -$39,711 | $360,709 | 0 / $0 | $8,940 | 808 / -$2,300,471 |

Per book (chosen as sent -> v40c C -> v40c CL): book net / give-back losers / largest give-back / full stops

| book | key C | loss key CL | net $ | give-back losers n | largest give-back $ | full stops n |
|---|---|---|---|---|---|---|
| AS-NR7 MF1 | tr100_kt | {"rules": [{"kind": "flat", "p": {"d": 24.0}, "ctx": ["fresh"]}]} | $452,908 -> $406,769 -> $361,046 | 61 -> 0 -> 0 | $12,000 -> $9,200 -> $8,940 | 737 -> 716 -> 470 |
| AS-RSI MF2 | g67a50_kt | {"rules": [{"kind": "flat", "p": {"d": 24.0}}]} | $252,145 -> $228,722 -> $93,672 | 17 -> 0 -> 0 | $11,595 -> $10,735 -> $6,516 | 109 -> 94 -> 0 |
| AS-VWAPBRK MF3 | tr100 | {"rec": {"stuck": [30, 0.25]}} | $452,468 -> $450,438 -> $297,470 | 0 -> 0 -> 0 | $8,105 -> $8,105 -> $8,105 | 462 -> 462 -> 338 |

## NY PM

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | up >= 50 pts then LOSS n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $1,129,115 | -$134,363 | -$44,139 | $17,638 | $199,258 / -$20,350 | $386,078 / -$30,613 | $535,893 | n/a (old rows have no best_px) | n/a | 2044 / -$5,714,094 |
| chosen as sent | $894,829 | -$54,114 | -$31,009 | $11,355 | $130,192 / -$11,657 | $251,457 / -$34,604 | $430,917 | 66 / -$250,413 | $24,126 | 221 / -$1,202,441 |
| v40b best row | $854,472 | -$59,225 | -$32,738 | $11,578 | $145,814 / -$10,961 | $195,869 / -$51,740 | $390,998 | 19 / -$92,200 | $18,351 | 197 / -$1,083,307 |
| v40c C | $854,472 | -$59,225 | -$32,738 | $11,578 | $145,814 / -$10,961 | $195,869 / -$51,740 | $390,998 | 19 / -$92,200 | $18,351 | 197 / -$1,083,307 |
| v40c CL (+ loss keys) | $657,864 | -$61,786 | -$28,128 | $10,149 | $130,358 / -$12,296 | $196,944 / -$36,956 | $265,300 | 20 / -$96,235 | $18,351 | 74 / -$403,867 |

Per book (chosen as sent -> v40c C -> v40c CL): book net / give-back losers / largest give-back / full stops

| book | key C | loss key CL | net $ | give-back losers n | largest give-back $ | full stops n |
|---|---|---|---|---|---|---|
| NP-ZN MF2 | g75a50 | {"rec": {"cutat": [15, 0.5]}} | $497,462 -> $440,998 -> $461,994 | 66 -> 19 -> 20 | $24,126 -> $18,351 -> $18,351 | 1 -> 4 -> 4 |
| NP-YM MF3 | g67a70 | {"rules": [{"kind": "nft", "p": {"X": 8.0, "N": 20}}]} | $397,367 -> $413,474 -> $195,870 | 0 -> 0 -> 0 | $13,390 -> $12,645 -> $12,220 | 220 -> 193 -> 70 |

## London

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | up >= 50 pts then LOSS n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $913,621 | -$224,333 | -$107,350 | $22,877 | $234,166 / -$39,760 | $528,187 / -$39,760 | $6,885 | n/a (old rows have no best_px) | n/a | 1478 / -$6,762,055 |
| chosen as sent | $727,063 | -$128,414 | -$59,316 | $16,920 | $191,895 / -$38,910 | $419,327 / -$38,910 | $238,739 | 48 / -$91,930 | $19,140 | 1477 / -$3,297,800 |
| v40b best row | $646,945 | -$115,348 | -$58,882 | $15,832 | $225,393 / -$39,804 | $393,464 / -$39,804 | $156,526 | 73 / -$10,035 | $19,140 | 1402 / -$3,051,040 |
| v40c C | $311,352 | -$105,731 | -$36,340 | $12,789 | $168,689 / -$44,056 | $208,394 / -$53,677 | $77,831 | 73 / -$10,035 | $16,880 | 1227 / -$2,474,160 |
| v40c CL (+ loss keys) | $200,879 | -$83,481 | -$30,745 | $11,222 | $107,021 / -$83,481 | $95,993 / -$83,481 | -$68,958 | 75 / -$10,280 | $16,880 | 924 / -$1,319,230 |
| v40c ALT (CRUDE pl70k50, MF2 g67a70) | $470,831 | -$118,798 | -$67,635 | $15,740 | $240,579 / -$38,577 | $312,595 / -$41,797 | $143,778 | 73 / -$10,035 | $20,255 | 1351 / -$2,839,585 |

Per book (chosen as sent -> v40c C -> v40c CL): book net / give-back losers / largest give-back / full stops

| book | key C | loss key CL | net $ | give-back losers n | largest give-back $ | full stops n |
|---|---|---|---|---|---|---|
| LO-CRUDE MF1 | g67a50 | {"rec": {"stuck": [30, 0.25]}} | $483,746 -> $181,639 -> $99,453 | 0 -> 0 -> 0 | $19,140 -> $16,880 -> $16,880 | 114 -> 79 -> 25 |
| LO MF2 MF2 | tr50 | {"rec": {"stuck": [30, 0.25]}} | $84,534 -> $51,048 -> $49,253 | 0 -> 0 -> 0 | $1,800 -> $1,355 -> $1,355 | 1124 -> 984 -> 787 |
| LO-ZB MF3 | tr50 | {"rules": [{"kind": "flat", "p": {"d": 96.0}, "ctx": ["fresh"]}]} | $158,783 -> $78,665 -> $52,173 | 48 -> 73 -> 75 | $7,155 -> $5,985 -> $5,985 | 239 -> 164 -> 112 |

