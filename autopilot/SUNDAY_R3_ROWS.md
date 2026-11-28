# SUNDAY R3 ROWS (W-SUNDAY-MX) 28 Nov 17:46Z

**BOTTOM LINE (phase A)**
- NY AM caps: best by (max DD <= -128k, then income) = v40c C (no cap): max DD -$124,011, income $2,338,192 (v40c C -$124,011 / $2,338,192).
- London: highest income with max DD <= -128k = v40c ALT (CRUDE pl70k50 nt, MF2 g67a70): income $470,831, max DD -$118,798 (as sent 727k / -128k).

Exact engine, 42 months, p484, layer dollar caps NOT re-fitted. All rows inside the v40c candidate mixes (SUNDAY_V40C_ROWS.md). Cap = at most N ACTUAL FILLS per book per ET day (fixed counter).

## (1) Per-day fill caps

### NY AM (reference = v40c C: FIB g75a30)
| row | income | max DD | worst week | L6M inc / DD | give-back losers n / $ | largest give-back $ | full stops |
|---|---|---|---|---|---|---|---|
| v40c C (no cap) | $2,338,192 | -$124,011 | -$70,496 | $840,514 / -$81,522 | 1 / -$1,605 | $18,710 | 2763 |
| FIB g75a30 cap 2 | pending |||||||
| FIB g75a30 cap 3 | pending |||||||
| FIB g75a30 cap 4 | pending |||||||
| FIB g75a50 cap 2 | pending |||||||
| FIB g75a50 cap 3 | pending |||||||
| FIB g75a50 cap 4 | pending |||||||
| FIB cap3 + VALUE cap3 + OFI cap3 | pending |||||||
| (old attempt-counter cap3 row) | $1,906,749 | -$104,174 | -$77,952 | $674,992 / -$52,321 | 0 / $0 | $18,510 | 2458 |

### Asia (reference = v40c C: NR7 tr100_kt, RSI g67a50_kt)
| row | income | max DD | worst week | L6M inc / DD | give-back losers n / $ | largest give-back $ | full stops |
|---|---|---|---|---|---|---|---|
| v40c C | $1,085,929 | -$70,967 | -$38,455 | $508,384 / -$29,545 | 0 / $0 | $10,735 | 1272 |
| NR7 cap 2 | pending |||||||
| NR7 cap 3 | pending |||||||
| RSI cap 3 | pending |||||||

### (2) London CRUDE cheaper rules (MF2 g67a70, ZB tr50, drift at 1 lot + late75); as sent 727k / -128k; v40c C 311k / -106k; v40c ALT (CRUDE pl70k50) 471k / -119k
| row | income | max DD | worst week | L6M inc / DD | give-back losers n / $ | largest give-back $ | full stops |
|---|---|---|---|---|---|---|---|
| v40c C (CRUDE g67a50) | $311,352 | -$105,731 | -$36,340 | $208,394 / -$53,677 | 73 / -$10,035 | $16,880 | 1227 |
| v40c ALT (CRUDE pl70k50 nt, MF2 g67a70) | $470,831 | -$118,798 | -$67,635 | $312,595 / -$41,797 | 73 / -$10,035 | $20,255 | 1351 |
| CRUDE pl60k50 | pending |||||||
| CRUDE pl80k50 | pending |||||||
| CRUDE pl90k50 | pending |||||||
| CRUDE tr100_kt | pending |||||||
| CRUDE g67a30_kt | pending |||||||
| CRUDE pl70k50_kt | pending |||||||

### (4) Asia v40c C with late50 OFF vs ON
| row | income | max DD | worst week | L6M inc / DD | give-back losers n / $ | largest give-back $ | full stops |
|---|---|---|---|---|---|---|---|
| late50 OFF (v40c C) | $1,085,929 | -$70,967 | -$38,455 | $508,384 / -$29,545 | 0 / $0 | $10,735 | 1272 |
| late50 ON | pending |||||||

## (3) Loss-key subsets: cuts in full stops per $ of income lost (greedy by book, singles on v40c C)

### NY AM (v40c C: full stops 2763, income $2,338,192, max DD -$124,011)

| book | loss key | full stops change | income change | max DD change | stops cut per $10k lost |
|---|---|---|---|---|---|

Greedy order (best stops cut per $ first, only books that cut stops): 

### Asia (v40c C: full stops 1272, income $1,085,929, max DD -$70,967)

| book | loss key | full stops change | income change | max DD change | stops cut per $10k lost |
|---|---|---|---|---|---|

Greedy order (best stops cut per $ first, only books that cut stops): 

### NY PM (v40c C: full stops 197, income $854,472, max DD -$59,225)

| book | loss key | full stops change | income change | max DD change | stops cut per $10k lost |
|---|---|---|---|---|---|

Greedy order (best stops cut per $ first, only books that cut stops): 

### London (v40c C: full stops 1227, income $311,352, max DD -$105,731)

| book | loss key | full stops change | income change | max DD change | stops cut per $10k lost |
|---|---|---|---|---|---|

Greedy order (best stops cut per $ first, only books that cut stops): 

