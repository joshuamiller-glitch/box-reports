# SUNDAY R3 ROWS (W-SUNDAY-MX) 28 Nov 18:01Z

**BOTTOM LINE (phase A)**
- NY AM caps: best by (max DD <= -128k, then income) = v40c C (no cap): max DD -$124,011, income $2,338,192 (v40c C -$124,011 / $2,338,192).
- London: highest income with max DD <= -128k = CRUDE tr100_kt: income $610,482, max DD -$116,175 (as sent 727k / -128k).
- Asia late50: OFF max DD -$70,967 income $1,085,929 losers 0; ON max DD -$63,531 income $1,029,841 losers 0.

Exact engine, 42 months, p484, layer dollar caps NOT re-fitted. All rows inside the v40c candidate mixes (SUNDAY_V40C_ROWS.md). Cap = at most N ACTUAL FILLS per book per ET day (fixed counter).

## (1) Per-day fill caps

### NY AM (reference = v40c C: FIB g75a30)
| row | income | max DD | worst week | L6M inc / DD | give-back losers n / $ | largest give-back $ | full stops |
|---|---|---|---|---|---|---|---|
| v40c C (no cap) | $2,338,192 | -$124,011 | -$70,496 | $840,514 / -$81,522 | 1 / -$1,605 | $18,710 | 2763 |
| FIB g75a30 cap 2 | $1,894,240 | -$119,056 | -$80,812 | $728,593 / -$64,925 | 0 / $0 | $18,595 | 2496 |
| FIB g75a30 cap 3 | $2,141,348 | -$132,465 | -$70,869 | $777,078 / -$55,137 | 1 / -$1,605 | $18,595 | 2550 |
| FIB g75a30 cap 4 | $2,276,871 | -$140,337 | -$69,516 | $773,311 / -$61,881 | 1 / -$1,605 | $18,595 | 2601 |
| FIB g75a50 cap 2 | $2,013,482 | -$127,966 | -$75,432 | $737,918 / -$60,306 | 47 / -$281,875 | $21,235 | 2542 |
| FIB g75a50 cap 3 | $2,260,982 | -$127,726 | -$70,462 | $712,467 / -$65,729 | 59 / -$355,325 | $21,235 | 2601 |
| FIB g75a50 cap 4 | $2,321,868 | -$152,348 | -$86,071 | $702,602 / -$70,026 | 63 / -$378,195 | $21,235 | 2644 |
| FIB cap3 + VALUE cap3 + OFI cap3 | $1,946,780 | -$119,230 | -$78,102 | $676,103 / -$68,072 | 1 / -$1,605 | $18,595 | 2070 |
| (old attempt-counter cap3 row) | $1,906,749 | -$104,174 | -$77,952 | $674,992 / -$52,321 | 0 / $0 | $18,510 | 2458 |

### Asia (reference = v40c C: NR7 tr100_kt, RSI g67a50_kt)
| row | income | max DD | worst week | L6M inc / DD | give-back losers n / $ | largest give-back $ | full stops |
|---|---|---|---|---|---|---|---|
| v40c C | $1,085,929 | -$70,967 | -$38,455 | $508,384 / -$29,545 | 0 / $0 | $10,735 | 1272 |
| NR7 cap 2 | $986,792 | -$81,934 | -$38,483 | $379,250 / -$50,001 | 0 / $0 | $10,735 | 1008 |
| NR7 cap 3 | $979,161 | -$62,485 | -$45,555 | $385,947 / -$53,193 | 0 / $0 | $10,735 | 1148 |
| RSI cap 3 | $1,084,271 | -$64,683 | -$38,455 | $503,782 / -$29,545 | 0 / $0 | $10,735 | 1270 |

### (2) London CRUDE cheaper rules (MF2 g67a70, ZB tr50, drift at 1 lot + late75); as sent 727k / -128k; v40c C 311k / -106k; v40c ALT (CRUDE pl70k50) 471k / -119k
| row | income | max DD | worst week | L6M inc / DD | give-back losers n / $ | largest give-back $ | full stops |
|---|---|---|---|---|---|---|---|
| v40c C (CRUDE g67a50) | $311,352 | -$105,731 | -$36,340 | $208,394 / -$53,677 | 73 / -$10,035 | $16,880 | 1227 |
| v40c ALT (CRUDE pl70k50 nt, MF2 g67a70) | $470,831 | -$118,798 | -$67,635 | $312,595 / -$41,797 | 73 / -$10,035 | $20,255 | 1351 |
| CRUDE pl60k50 | $452,816 | -$86,053 | -$68,305 | $221,926 / -$50,572 | 73 / -$10,035 | $20,255 | 1343 |
| CRUDE pl80k50 | $373,193 | -$185,180 | -$68,806 | $318,418 / -$41,881 | 73 / -$10,035 | $20,255 | 1361 |
| CRUDE pl90k50 | $525,640 | -$148,311 | -$68,806 | $340,871 / -$41,631 | 73 / -$10,035 | $20,255 | 1359 |
| CRUDE tr100_kt | $610,482 | -$116,175 | -$45,160 | $294,876 / -$45,195 | 73 / -$10,035 | $16,880 | 1323 |
| CRUDE g67a30_kt | $203,400 | -$118,831 | -$38,276 | $158,196 / -$57,099 | 73 / -$10,035 | $16,185 | 1312 |
| CRUDE pl70k50_kt | $395,851 | -$111,866 | -$63,875 | $239,663 / -$45,111 | 73 / -$10,035 | $17,785 | 1355 |

### (4) Asia v40c C with late50 OFF vs ON
| row | income | max DD | worst week | L6M inc / DD | give-back losers n / $ | largest give-back $ | full stops |
|---|---|---|---|---|---|---|---|
| late50 OFF (v40c C) | $1,085,929 | -$70,967 | -$38,455 | $508,384 / -$29,545 | 0 / $0 | $10,735 | 1272 |
| late50 ON | $1,029,841 | -$63,531 | -$37,793 | $449,683 / -$35,089 | 0 / $0 | $10,735 | 1279 |

## (3) Loss-key subsets: cuts in full stops per $ of income lost (greedy by book, singles on v40c C)

### NY AM (v40c C: full stops 2763, income $2,338,192, max DD -$124,011)

| book | loss key | full stops change | income change | max DD change | stops cut per $10k lost |
|---|---|---|---|---|---|
| NY-FIB MF1 | {"rec": {"stuck": [30, 0.25]}} | -116 | -$176,824 | -$11,916 | 6.6 |
| NY-VALUE MF2 | {"rec": {"cutat": [15, 0.5]}} | -61 | -$50,095 | -$4,669 | 12.2 |
| NY-NODE MF4 | {"rules": [{"kind": "flat", "p": {"d": 36.0}, "ctx": ["fresh"]}]} | -31 | -$69,776 | -$9,183 | 4.4 |
| NY-OFI MF5 | {"rec": {"cutat": [15, 0.5]}} | -101 | -$31,028 | -$1,766 | 32.6 |

Greedy order (best stops cut per $ first, only books that cut stops): NY-OFI, NY-VALUE, NY-FIB, NY-NODE

### Asia (v40c C: full stops 1272, income $1,085,929, max DD -$70,967)

| book | loss key | full stops change | income change | max DD change | stops cut per $10k lost |
|---|---|---|---|---|---|
| AS-NR7 MF1 | {"rules": [{"kind": "flat", "p": {"d": 24.0}, "ctx": ["fresh"]}]} | -257 | -$45,440 | $5,521 | 56.6 |
| AS-RSI MF2 | {"rules": [{"kind": "flat", "p": {"d": 24.0}}]} | -92 | -$138,515 | $6,709 | 6.6 |
| AS-VWAPBRK MF3 | {"rec": {"stuck": [30, 0.25]}} | -121 | -$123,058 | -$19,325 | 9.8 |

Greedy order (best stops cut per $ first, only books that cut stops): AS-NR7, AS-VWAPBRK, AS-RSI

### NY PM (v40c C: full stops 197, income $854,472, max DD -$59,225)

| book | loss key | full stops change | income change | max DD change | stops cut per $10k lost |
|---|---|---|---|---|---|
| NP-ZN MF2 | {"rec": {"cutat": [15, 0.5]}} | +0 | $13,321 | $2,832 | 0.0 |
| NP-YM MF3 | {"rules": [{"kind": "nft", "p": {"X": 8.0, "N": 20}}]} | -123 | -$209,929 | -$5,393 | 5.9 |

Greedy order (best stops cut per $ first, only books that cut stops): NP-YM

### London (v40c C: full stops 1227, income $311,352, max DD -$105,731)

| book | loss key | full stops change | income change | max DD change | stops cut per $10k lost |
|---|---|---|---|---|---|
| LO-CRUDE MF1 | {"rec": {"stuck": [30, 0.25]}} | -54 | -$82,186 | $25,988 | 6.6 |
| LO MF2 MF2 | {"rec": {"stuck": [30, 0.25]}} | -197 | -$1,795 | $2,429 | 1097.5 |
| LO-ZB MF3 | {"rules": [{"kind": "flat", "p": {"d": 96.0}, "ctx": ["fresh"]}]} | -52 | -$26,492 | $8,246 | 19.6 |

Greedy order (best stops cut per $ first, only books that cut stops): LO MF2, LO-ZB, LO-CRUDE

