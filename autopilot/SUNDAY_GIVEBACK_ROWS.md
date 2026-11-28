# SUNDAY GIVE-BACK ROWS (W-SUNDAY-MX) 28 Nov 16:12Z

## ANSWER FIRST (Josh: "in any book i can't give back huge profits and stop out any more? are full stop outs less likely now too?")
- NY AM: pending
- Asia: pending
- NY PM: pending
- London: pending

Rows: chosen mix as sent = NY AM drift removed + NODE g67a70; Asia drift removed + VWAPBRK tr100 (no late50, no BE70; assumption: the relay left late50 open); NY PM drift removed + late50; London drift at 1 lot + late75. ALL = every remaining book on its own best g/tr give-back code (no target), ALLSD = ALL + stand-down after a ratchet exit (no same-direction re-entry until price trades back through the exit level or 15 minutes pass), GUARD = bracket target kept on every book + pl70k50. Code rule (mx_gb_pick.py): removes at least 90% of the bracket's trades that reached 90% of target then lost, whole-mix income cost within 10% of live session income, best whole-mix max-DD gap; else the cheapest remover. London MF2 (1 lot, no landscape rows) stays on its bracket in ALL / ALLSD. Peak = engine best_px (MFE); give-back = (peak - realised points) x 20 x lots; "full stop" = realised loss >= 90% of the book stop distance. Exact engine, 42 months, p484, layer dollar caps NOT re-fitted. The loss-side row is W-SUNDAY-LS.

## NY AM
Books: NY-FIB MF1 -> g75a30, NY-VALUE MF2 -> g75a50, NY-NODE MF4 -> g67a70, NY-OFI MF5 -> g75a70. (ALL / ALLSD codes; GUARD = bracket + pl70k50 on every book)

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | trades | up >= 50% of target at peak then LOSS: n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| chosen mix as sent | $2,450,021 | -$137,104 | -$93,021 | $40,204 | $409,158 / -$43,563 | $1,015,384 / -$95,317 | $1,130,503 | 10622 | 1012 / -$4,093,600 | $28,645 | 2729 / -$13,821,165 |
| ALL | pending |||||||||||
| ALLSD | pending |||||||||||
| GUARD | pending |||||||||||

Per book (trades; up >= 50% of target at peak then loss n / $; largest give-back $; full stops n / $):

| book | chosen mix as sent | ALL | ALLSD | GUARD |
|---|---|---|---|---|
| NY-FIB MF1 | 1677; 168 / -$1,082,720; $28,645; 367 / -$3,516,650 | pending | pending | pending |
| NY-VALUE MF2 | 2019; 274 / -$1,062,705; $14,270; 783 / -$3,568,790 | pending | pending | pending |
| NY-NODE MF4 | 4272; 198 / -$1,076,880; $13,245; 584 / -$4,007,480 | pending | pending | pending |
| NY-OFI MF5 | 2654; 372 / -$871,295; $7,135; 995 / -$2,728,245 | pending | pending | pending |

## Asia
Books: AS-NR7 MF1 -> tr100, AS-RSI MF2 -> g75a70, AS-VWAPBRK MF3 -> tr100. (ALL / ALLSD codes; GUARD = bracket + pl70k50 on every book)

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | trades | up >= 50% of target at peak then LOSS: n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| chosen mix as sent | $1,157,521 | -$60,946 | -$36,691 | $18,820 | $161,182 / -$31,542 | $495,719 / -$31,542 | $467,377 | 4551 | 514 / -$625,023 | $12,000 | 1308 / -$3,739,660 |
| ALL | pending |||||||||||
| ALLSD | pending |||||||||||
| GUARD | pending |||||||||||

Per book (trades; up >= 50% of target at peak then loss n / $; largest give-back $; full stops n / $):

| book | chosen mix as sent | ALL | ALLSD | GUARD |
|---|---|---|---|---|
| AS-NR7 MF1 | 1969; 113 / -$250,720; $12,000; 737 / -$1,900,555 | pending | pending | pending |
| AS-RSI MF2 | 639; 69 / -$101,123; $11,595; 109 / -$412,570 | pending | pending | pending |
| AS-VWAPBRK MF3 | 1943; 332 / -$273,180; $8,105; 462 / -$1,426,535 | pending | pending | pending |

## NY PM
Books: NP-ZN MF2 -> g75a50, NP-YM MF3 -> g67a70. (ALL / ALLSD codes; GUARD = bracket + pl70k50 on every book)

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | trades | up >= 50% of target at peak then LOSS: n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| chosen mix as sent | $894,829 | -$54,114 | -$31,009 | $11,355 | $130,192 / -$11,657 | $251,457 / -$34,604 | $430,917 | 1816 | 214 / -$692,553 | $24,126 | 221 / -$1,202,441 |
| ALL | pending |||||||||||
| ALLSD | pending |||||||||||
| GUARD | pending |||||||||||

Per book (trades; up >= 50% of target at peak then loss n / $; largest give-back $; full stops n / $):

| book | chosen mix as sent | ALL | ALLSD | GUARD |
|---|---|---|---|---|
| NP-ZN MF2 | 626; 52 / -$180,998; $24,126; 1 / -$13,161 | pending | pending | pending |
| NP-YM MF3 | 1190; 162 / -$511,555; $13,390; 220 / -$1,189,280 | pending | pending | pending |

## London
Books: LO-CRUDE MF1 -> g67a70, LO MF2 (1 lot) MF2 -> bracket, LO-ZB MF3 -> g75a50. (ALL / ALLSD codes; GUARD = bracket + pl70k50 on every book)

| row | income | max DD | worst week | weekly st.dev | L3M inc / DD | L6M inc / DD | NQ-down wks income | trades | up >= 50% of target at peak then LOSS: n / $ | largest give-back $ | full stops n / $ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| chosen mix as sent | $727,063 | -$128,414 | -$59,316 | $16,920 | $191,895 / -$38,910 | $419,327 / -$38,910 | $238,739 | 6120 | 757 / -$1,500,790 | $19,140 | 1477 / -$3,297,800 |
| ALL | pending |||||||||||
| ALLSD | pending |||||||||||
| GUARD | pending |||||||||||

Per book (trades; up >= 50% of target at peak then loss n / $; largest give-back $; full stops n / $):

| book | chosen mix as sent | ALL | ALLSD | GUARD |
|---|---|---|---|---|
| LO-CRUDE MF1 | 1133; 117 / -$836,115; $19,140; 114 / -$1,500,880 | pending | pending | pending |
| LO MF2 (1 lot) MF2 | 3119; 431 / -$315,610; $1,800; 1124 / -$994,390 | pending | pending | pending |
| LO-ZB MF3 | 1868; 209 / -$349,065; $7,155; 239 / -$802,530 | pending | pending | pending |

