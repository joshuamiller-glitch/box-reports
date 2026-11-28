# SUNDAY V40C ROWS (W-SUNDAY-MX) 28 Nov 17:28Z

**BOTTOM LINE**
- NY AM: v40c C max DD -$124,011 (as sent -$137,104, live -$200,647), income $2,338,192 ($2,450,021, $3,498,291), worst week -$70,496, give-back losers 395 -> 1, full stops 2729 -> 2763.
- NY PM: v40c C max DD -$59,225 (as sent -$54,114, live -$134,363), income $854,472 ($894,829, $1,129,115), worst week -$32,738, give-back losers 66 -> 19, full stops 221 -> 197. With loss keys CL: max DD -$61,786, income $657,864, full stops 74 (price of the loss keys: -$196,608 income, -$2,561 max DD).

Exact engine, 42 months, p484, layer dollar caps NOT re-fitted. C = candidate v40c (best code per book from the tests), CL = C + best loss-side key per book (W-SUNDAY-LS LOSS_SIDE_PER_BOOK.md). Facts as in SUNDAY_V40B_ROWS.md (up >= 50 pts then loss uses engine best_px; full stop = realised loss >= 90% of stop).

Codes: NY AM FIB g75a30 VALUE g67a70 NODE g67a70 OFI g75a70 (no loss keys in C); NY PM (drift removed, late50) ZN g75a50 YM g67a70; London (drift at 1 lot, late75) ZB tr50 CRUDE g67a50 MF2 tr50; Asia (drift removed) VWAPBRK tr100 NR7 tr100_kt RSI g67a50_kt (_kt = bracket target and live lock / take kept). Loss keys CL: NY AM NY-FIB {"rec": {"stuck": [30, 0.25]}}, NY-VALUE {"rec": {"cutat": [15, 0.5]}}, NY-NODE {"rules": [{"kind": "flat", "p": {"d": 36.0}, "ctx": ["fresh"]}]}, NY-OFI {"rec": {"cutat": [15, 0.5]}}; Asia AS-NR7 {"rules": [{"kind": "flat", "p": {"d": 24.0}, "ctx": ["fresh"]}]}, AS-RSI {"rules": [{"kind": "flat", "p": {"d": 24.0}}]}, AS-VWAPBRK {"rec": {"stuck": [30, 0.25]}}; NY PM NP-ZN {"rec": {"cutat": [15, 0.5]}}, NP-YM {"rules": [{"kind": "nft", "p": {"X": 8.0, "N": 20}}]}; London LO-CRUDE {"rec": {"stuck": [30, 0.25]}}, LO MF2 {"rec": {"stuck": [30, 0.25]}}, LO-ZB {"rules": [{"kind": "flat", "p": {"d": 96.0}, "ctx": ["fresh"]}]}

## NY AM

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | up >= 50 pts then LOSS n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $3,498,291 | -$200,647 | -$110,130 | $49,934 | $506,856 / -$54,493 | $1,463,415 / -$69,974 | $1,348,100 | n/a (old rows have no best_px) | n/a | 3855 / -$20,565,485 |
| chosen as sent | $2,450,021 | -$137,104 | -$93,021 | $40,204 | $409,158 / -$43,563 | $1,015,384 / -$95,317 | $1,130,503 | 395 / -$1,924,600 | $28,645 | 2729 / -$13,821,165 |
| v40b best row | $2,338,192 | -$124,011 | -$70,496 | $35,310 | $232,825 / -$81,522 | $840,514 / -$81,522 | $1,244,024 | 1 / -$1,605 | $18,710 | 2763 / -$14,492,895 |
| v40c C | $2,338,192 | -$124,011 | -$70,496 | $35,310 | $232,825 / -$81,522 | $840,514 / -$81,522 | $1,244,024 | 1 / -$1,605 | $18,710 | 2763 / -$14,492,895 |
| pending |||||||||||
| pending |||||||||||

Per book (chosen as sent -> v40c C -> v40c CL): book net / give-back losers / largest give-back / full stops

| book | key C | loss key CL | net $ | give-back losers n | largest give-back $ | full stops n |
|---|---|---|---|---|---|---|
| NY-FIB MF1 | g75a30 | {"rec": {"stuck": [30, 0.25]}} | $1,097,033 -> $1,082,372 -> pending | 227 -> 1 -> pending | $28,645 -> $18,710 -> pending | 367 -> 475 -> pending |
| NY-VALUE MF2 | g67a70 | {"rec": {"cutat": [15, 0.5]}} | $401,285 -> $269,767 -> pending | 69 -> 0 -> pending | $14,270 -> $12,230 -> pending | 783 -> 742 -> pending |
| NY-NODE MF4 | g67a70 | {"rules": [{"kind": "flat", "p": {"d": 36.0}, "ctx": ["fresh"]}]} | $702,898 -> $644,022 -> pending | 0 -> 0 -> pending | $13,245 -> $13,245 -> pending | 584 -> 584 -> pending |
| NY-OFI MF5 | g75a70 | {"rec": {"cutat": [15, 0.5]}} | $248,806 -> $342,030 -> pending | 99 -> 0 -> pending | $7,135 -> $6,085 -> pending | 995 -> 962 -> pending |

## Asia

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | up >= 50 pts then LOSS n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|
| live mix as run | $914,998 | -$67,941 | -$37,409 | $17,867 | $154,302 / -$36,934 | $462,565 / -$36,934 | $378,957 | n/a (old rows have no best_px) | n/a | 1534 / -$4,478,034 |
| chosen as sent | $1,157,521 | -$60,946 | -$36,691 | $18,820 | $161,182 / -$31,542 | $495,719 / -$31,542 | $467,377 | 78 / -$148,605 | $12,000 | 1308 / -$3,739,660 |
| v40b best row | $1,157,521 | -$60,946 | -$36,691 | $18,820 | $161,182 / -$31,542 | $495,719 / -$31,542 | $467,377 | 78 / -$148,605 | $12,000 | 1308 / -$3,739,660 |
| pending |||||||||||
| pending |||||||||||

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
| pending |||||||||||
| pending |||||||||||

