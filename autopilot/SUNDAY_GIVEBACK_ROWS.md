# SUNDAY GIVE-BACK ROWS (W-SUNDAY-MX) 28 Nov 16:24Z

## ANSWER FIRST (Josh: "in any book i can't give back huge profits and stop out any more? are full stop outs less likely now too?")
- PLAIN NY AM: with every book on a give-back rule (ALL) the trades that were up >= 50% of target and closed at a loss go 1012 -> 390 and the largest give-back is $18,710; income $2,450,021 -> $2,121,625; max DD -$137,104 -> -$157,358; FULL STOPS 2729 -> 2801 (unchanged), so full stop-outs are NOT less likely.
- PLAIN Asia: with every book on a give-back rule (ALL) the trades that were up >= 50% of target and closed at a loss go 514 -> 368 and the largest give-back is $11,595; income $1,157,521 -> $1,113,051; max DD -$60,946 -> -$73,198; FULL STOPS 1308 -> 1255 (fewer), so full stop-outs are less likely.
- PLAIN NY PM: with every book on a give-back rule (ALL) the trades that were up >= 50% of target and closed at a loss go 214 -> 91 and the largest give-back is $18,351; income $894,829 -> $854,472; max DD -$54,114 -> -$59,225; FULL STOPS 221 -> 197 (fewer), so full stop-outs are less likely.
- PLAIN London: with every book on a give-back rule (ALL) the trades that were up >= 50% of target and closed at a loss go 757 -> 489 and the largest give-back is $17,785; income $727,063 -> $506,402; max DD -$128,414 -> -$123,172; FULL STOPS 1477 -> 1464 (unchanged), so full stop-outs are NOT less likely.
- DETAIL NY AM: sent row max DD -$137,104, give-back losers 1012 (-$4,093,600), full stops 2729 (-$13,821,165). ALL: max DD -$157,358, income $2,121,625, worst week -$74,878, losers 390 (-$1,535,090), largest give-back $18,710, full stops 2801 (-$14,696,325); ALLSD: max DD -$195,198, income $2,047,959, worst week -$72,322, losers 390 (-$1,535,870), largest give-back $18,710, full stops 2802 (-$14,717,740); GUARD: max DD -$277,698, income $1,602,350, worst week -$95,339, losers 667 (-$2,951,860), largest give-back $24,345, full stops 2733 (-$14,169,545) => lowest max DD: ALL.
- DETAIL Asia: sent row max DD -$60,946, give-back losers 514 (-$625,023), full stops 1308 (-$3,739,660). ALL: max DD -$73,198, income $1,113,051, worst week -$40,105, losers 368 (-$344,731), largest give-back $11,595, full stops 1255 (-$3,548,230); ALLSD: max DD -$73,198, income $1,111,225, worst week -$40,105, losers 368 (-$344,731), largest give-back $11,595, full stops 1255 (-$3,548,230); GUARD: max DD -$79,876, income $859,606, worst week -$44,101, losers 263 (-$635,071), largest give-back $11,595, full stops 1542 (-$4,513,350) => lowest max DD: ALL.
- DETAIL NY PM: sent row max DD -$54,114, give-back losers 214 (-$692,553), full stops 221 (-$1,202,441). ALL: max DD -$59,225, income $854,472, worst week -$32,738, losers 91 (-$272,430), largest give-back $18,351, full stops 197 (-$1,083,307); ALLSD: max DD -$59,225, income $853,012, worst week -$32,738, losers 91 (-$272,430), largest give-back $18,351, full stops 197 (-$1,083,307); GUARD: max DD -$55,115, income $742,808, worst week -$32,564, losers 122 (-$381,797), largest give-back $19,491, full stops 202 (-$1,109,399) => lowest max DD: GUARD.
- DETAIL London: sent row max DD -$128,414, give-back losers 757 (-$1,500,790), full stops 1477 (-$3,297,800). ALL: max DD -$123,172, income $506,402, worst week -$71,619, losers 489 (-$736,845), largest give-back $17,785, full stops 1464 (-$3,112,795); ALLSD: max DD -$122,998, income $485,598, worst week -$71,619, losers 489 (-$736,845), largest give-back $17,785, full stops 1463 (-$3,110,425); GUARD: max DD -$175,917, income $370,601, worst week -$70,429, losers 442 (-$821,735), largest give-back $17,785, full stops 1445 (-$3,130,530) => lowest max DD: ALLSD.

Rows: chosen mix as sent = NY AM drift removed + NODE g67a70; Asia drift removed + VWAPBRK tr100 (no late50, no BE70; assumption: the relay left late50 open); NY PM drift removed + late50; London drift at 1 lot + late75. ALL = every remaining book on its own best g/tr give-back code (no target), ALLSD = ALL + stand-down after a ratchet exit (no same-direction re-entry until price trades back through the exit level or 15 minutes pass), GUARD = bracket target kept on every book + pl70k50. Code rule (mx_gb_pick.py): removes at least 90% of the bracket's trades that reached 90% of target then lost, whole-mix income cost within 10% of live session income, best whole-mix max-DD gap; else the cheapest remover. London MF2 (1 lot, no landscape rows) stays on its bracket in ALL / ALLSD. Peak = engine best_px (MFE); give-back = (peak - realised points) x 20 x lots; "full stop" = realised loss >= 90% of the book stop distance. Exact engine, 42 months, p484, layer dollar caps NOT re-fitted. The loss-side row is W-SUNDAY-LS.

## NY AM
Books: NY-FIB MF1 -> g75a30, NY-VALUE MF2 -> g75a50, NY-NODE MF4 -> g67a70, NY-OFI MF5 -> g75a70. (ALL / ALLSD codes; GUARD = bracket + pl70k50 on every book)

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | trades | up >= 50% of target at peak then LOSS: n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| chosen mix as sent | $2,450,021 | -$137,104 | -$93,021 | $40,204 | $409,158 / -$43,563 | $1,015,384 / -$95,317 | $1,130,503 | 10622 | 1012 / -$4,093,600 | $28,645 | 2729 / -$13,821,165 |
| ALL | $2,121,625 | -$157,358 | -$74,878 | $35,615 | $205,298 / -$67,008 | $796,806 / -$80,699 | $1,076,621 | 13789 | 390 / -$1,535,090 | $18,710 | 2801 / -$14,696,325 |
| ALLSD | $2,047,959 | -$195,198 | -$72,322 | $35,797 | $141,458 / -$71,438 | $747,585 / -$71,438 | $979,970 | 13740 | 390 / -$1,535,870 | $18,710 | 2802 / -$14,717,740 |
| GUARD | $1,602,350 | -$277,698 | -$95,339 | $37,208 | $297,279 / -$49,405 | $958,596 / -$51,220 | $670,565 | 11627 | 667 / -$2,951,860 | $24,345 | 2733 / -$14,169,545 |

Per book (trades; up >= 50% of target at peak then loss n / $; largest give-back $; full stops n / $):

| book | chosen mix as sent | ALL | ALLSD | GUARD |
|---|---|---|---|---|
| NY-FIB MF1 | 1677; 168 / -$1,082,720; $28,645; 367 / -$3,516,650 | 3730; 0 / $0; $18,710; 476 / -$4,470,515 | 3719; 0 / $0; $18,710; 472 / -$4,442,845 | 1969; 109 / -$738,520; $24,345; 401 / -$3,823,190 |
| NY-VALUE MF2 | 2019; 274 / -$1,062,705; $14,270; 783 / -$3,568,790 | 2762; 0 / $0; $10,695; 780 / -$3,585,770 | 2761; 0 / $0; $10,695; 779 / -$3,582,205 | 2322; 156 / -$619,420; $12,230; 769 / -$3,542,860 |
| NY-NODE MF4 | 4272; 198 / -$1,076,880; $13,245; 584 / -$4,007,480 | 4251; 197 / -$1,063,685; $13,245; 583 / -$4,002,765 | 4221; 198 / -$1,066,845; $13,245; 591 / -$4,060,110 | 4337; 203 / -$1,104,415; $13,245; 610 / -$4,188,790 |
| NY-OFI MF5 | 2654; 372 / -$871,295; $7,135; 995 / -$2,728,245 | 3046; 193 / -$471,405; $6,085; 962 / -$2,637,275 | 3039; 192 / -$469,025; $6,085; 960 / -$2,632,580 | 2999; 199 / -$489,505; $6,085; 953 / -$2,614,705 |

## Asia
Books: AS-NR7 MF1 -> tr100, AS-RSI MF2 -> g75a70, AS-VWAPBRK MF3 -> tr100. (ALL / ALLSD codes; GUARD = bracket + pl70k50 on every book)

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | trades | up >= 50% of target at peak then LOSS: n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| chosen mix as sent | $1,157,521 | -$60,946 | -$36,691 | $18,820 | $161,182 / -$31,542 | $495,719 / -$31,542 | $467,377 | 4551 | 514 / -$625,023 | $12,000 | 1308 / -$3,739,660 |
| ALL | $1,113,051 | -$73,198 | -$40,105 | $19,126 | $130,786 / -$29,660 | $513,155 / -$29,660 | $432,837 | 4682 | 368 / -$344,731 | $11,595 | 1255 / -$3,548,230 |
| ALLSD | $1,111,225 | -$73,198 | -$40,105 | $19,107 | $130,786 / -$29,660 | $513,155 / -$29,660 | $432,837 | 4681 | 368 / -$344,731 | $11,595 | 1255 / -$3,548,230 |
| GUARD | $859,606 | -$79,876 | -$44,101 | $18,049 | $129,392 / -$36,045 | $433,778 / -$49,375 | $343,943 | 5048 | 263 / -$635,071 | $11,595 | 1542 / -$4,513,350 |

Per book (trades; up >= 50% of target at peak then loss n / $; largest give-back $; full stops n / $):

| book | chosen mix as sent | ALL | ALLSD | GUARD |
|---|---|---|---|---|
| AS-NR7 MF1 | 1969; 113 / -$250,720; $12,000; 737 / -$1,900,555 | 2082; 2 / -$140; $9,200; 690 / -$1,730,320 | 2082; 2 / -$140; $9,200; 690 / -$1,730,320 | 2074; 86 / -$195,875; $11,490; 769 / -$1,975,485 |
| AS-RSI MF2 | 639; 69 / -$101,123; $11,595; 109 / -$412,570 | 655; 34 / -$70,701; $11,595; 103 / -$391,605 | 655; 34 / -$70,701; $11,595; 103 / -$391,605 | 651; 34 / -$70,701; $11,595; 102 / -$388,000 |
| AS-VWAPBRK MF3 | 1943; 332 / -$273,180; $8,105; 462 / -$1,426,535 | 1945; 332 / -$273,890; $8,105; 462 / -$1,426,305 | 1944; 332 / -$273,890; $8,105; 462 / -$1,426,305 | 2323; 143 / -$368,495; $9,270; 671 / -$2,149,865 |

## NY PM
Books: NP-ZN MF2 -> g75a50, NP-YM MF3 -> g67a70. (ALL / ALLSD codes; GUARD = bracket + pl70k50 on every book)

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | trades | up >= 50% of target at peak then LOSS: n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| chosen mix as sent | $894,829 | -$54,114 | -$31,009 | $11,355 | $130,192 / -$11,657 | $251,457 / -$34,604 | $430,917 | 1816 | 214 / -$692,553 | $24,126 | 221 / -$1,202,441 |
| ALL | $854,472 | -$59,225 | -$32,738 | $11,578 | $145,814 / -$10,961 | $195,869 / -$51,740 | $390,998 | 2075 | 91 / -$272,430 | $18,351 | 197 / -$1,083,307 |
| ALLSD | $853,012 | -$59,225 | -$32,738 | $11,579 | $145,814 / -$10,961 | $195,869 / -$51,740 | $390,998 | 2074 | 91 / -$272,430 | $18,351 | 197 / -$1,083,307 |
| GUARD | $742,808 | -$55,115 | -$32,564 | $11,578 | $135,159 / -$10,371 | $191,624 / -$51,333 | $361,533 | 1955 | 122 / -$381,797 | $19,491 | 202 / -$1,109,399 |

Per book (trades; up >= 50% of target at peak then loss n / $; largest give-back $; full stops n / $):

| book | chosen mix as sent | ALL | ALLSD | GUARD |
|---|---|---|---|---|
| NP-ZN MF2 | 626; 52 / -$180,998; $24,126; 1 / -$13,161 | 821; 0 / $0; $18,351; 4 / -$37,247 | 821; 0 / $0; $18,351; 4 / -$37,247 | 698; 33 / -$113,442; $19,491; 3 / -$30,644 |
| NP-YM MF3 | 1190; 162 / -$511,555; $13,390; 220 / -$1,189,280 | 1254; 91 / -$272,430; $12,645; 193 / -$1,046,060 | 1253; 91 / -$272,430; $12,645; 193 / -$1,046,060 | 1257; 89 / -$268,355; $12,645; 199 / -$1,078,755 |

## London
Books: LO-CRUDE MF1 -> g67a70, LO MF2 (1 lot) MF2 -> bracket, LO-ZB MF3 -> g75a50. (ALL / ALLSD codes; GUARD = bracket + pl70k50 on every book)

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | trades | up >= 50% of target at peak then LOSS: n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| chosen mix as sent | $727,063 | -$128,414 | -$59,316 | $16,920 | $191,895 / -$38,910 | $419,327 / -$38,910 | $238,739 | 6120 | 757 / -$1,500,790 | $19,140 | 1477 / -$3,297,800 |
| ALL | $506,402 | -$123,172 | -$71,619 | $15,914 | $153,930 / -$35,657 | $265,864 / -$35,657 | $186,075 | 7183 | 489 / -$736,845 | $17,785 | 1464 / -$3,112,795 |
| ALLSD | $485,598 | -$122,998 | -$71,619 | $16,073 | $155,215 / -$35,657 | $266,018 / -$35,657 | $184,433 | 7171 | 489 / -$736,845 | $17,785 | 1463 / -$3,110,425 |
| GUARD | $370,601 | -$175,917 | -$70,429 | $15,902 | $146,873 / -$44,970 | $275,047 / -$44,970 | $115,029 | 6981 | 442 / -$821,735 | $17,785 | 1445 / -$3,130,530 |

Per book (trades; up >= 50% of target at peak then loss n / $; largest give-back $; full stops n / $):

| book | chosen mix as sent | ALL | ALLSD | GUARD |
|---|---|---|---|---|
| LO-CRUDE MF1 | 1133; 117 / -$836,115; $19,140; 114 / -$1,500,880 | 1219; 55 / -$420,950; $17,785; 102 / -$1,350,680 | 1217; 55 / -$420,950; $17,785; 102 / -$1,350,680 | 1234; 54 / -$414,855; $17,785; 104 / -$1,371,870 |
| LO MF2 (1 lot) MF2 | 3119; 431 / -$315,610; $1,800; 1124 / -$994,390 | 3119; 431 / -$315,610; $1,800; 1124 / -$994,390 | 3119; 431 / -$315,610; $1,800; 1124 / -$994,390 | 3557; 242 / -$179,450; $1,640; 1103 / -$975,335 |
| LO-ZB MF3 | 1868; 209 / -$349,065; $7,155; 239 / -$802,530 | 2845; 3 / -$285; $5,985; 238 / -$767,725 | 2835; 3 / -$285; $5,985; 237 / -$765,355 | 2190; 146 / -$227,430; $6,395; 238 / -$783,325 |

