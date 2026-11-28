# DESK_JUDGE (generated 2026-11-28 16:20Z by code/th_algo/ar_judge.py; order 1418Z; research only)

LABELS: sections marked IN-SAMPLE choose with the whole window and then score on the same window (optimistic, fitting visible). Sections marked WALKED-FORWARD choose each book's design at every quarter start from the TRAILING 12 MONTHS ONLY and apply it to the next quarter; only that table can be used to decide what goes live. Rule (fixed before looking, same at floors 10 / 20 / 30%): among eligible designs whose income over the evaluation period is >= (1 - floor) x the bracket, take the shallowest max DD; the book's own bracket (fix_A) is always eligible, so with nothing clearing the floor the bracket is picked. Eligible designs = alone-bare _A rows of the registered designs (code/th_algo/desk_designs.json) that have every window month DONE for that book; designs with only in-mix _M rows (v0.7 sun_pl70k50, landscape codes) are NOT eligible here (no _A rows). Mix = live mix + sum over books of (chosen design - the book's own bracket), reference = live mix as run, same days. Windows: Asia / London 2023-09..2026-10, NY AM / NY PM 2024-10..2026-10, Nov 2025 out.

# Asia: window 202309-202610 (37 months); eligible designs: A1 volatility stop at entry DKA1, A2 structure stop at entry DKA2, A3 chandelier trail DKA3, A4 EMA21 trail once up 1 unit DKA4, A5 parabolic-SAR trail DKA5, B1 R-multiple ladder DKB1, B2 exhaustion take DKB2, B3 VWAP-band take DKB3, C1 halve-and-hold DKC1, C2 adverse-speed cut DKC2, D1 pyramid into a winner D1, v0.10 DK10, v0.11 DK11, v0.12 DK12, v0.13 DK13, v0.14 DK14, v0.15 DK15, v0.16 DK16, v0.17 DK17, v0.18 DK18, v0.2.2 DK22MAIN, v0.3 DK3MAIN, v0.4 ratchet-only DK4MAIN, v0.4-ceiling DK4REF, v0.5 bank half, run half DK5, v0.6 ratchet + ABORT DK6, v0.7 bracket + near-target guard DK7, v0.8 DK8, v0.9 DK9; walkable quarters (trailing 12 months with >= 9 window months): 10 of 14 quarters (2024Q3, 2024Q4, 2025Q1, 2025Q2, 2025Q3, 2025Q4, 2026Q1, 2026Q2, 2026Q3, 2026Q4)

## Asia: per-book whole-window table, IN-SAMPLE (each eligible design alone vs the book's own bracket)

| book | design | income (vs bracket) | max DD managed / bracket | worst week managed / bracket | floors 10 / 20 / 30% |
|---|---|---|---|---|---|
| MF1 | v0.2.2 DK22MAIN | -198,618 (-123%) | -222,803 / -111,441 | -31,530 / -50,206 | no / no / no |
| MF1 | v0.3 DK3MAIN | 460,151 (-48%) | -101,818 / -111,441 | -51,433 / -50,206 | no / no / no |
| MF1 | v0.4 ratchet-only DK4MAIN | 89,234 (-90%) | -97,032 / -111,441 | -33,340 / -50,206 | no (smooth) / no (smooth) / no (smooth) |
| MF1 | v0.4-ceiling DK4REF | 83,415 (-91%) | -106,582 / -111,441 | -33,340 / -50,206 | no (smooth) / no (smooth) / no (smooth) |
| MF1 | v0.5 bank half, run half DK5 | 89,129 (-90%) | -101,012 / -111,441 | -33,340 / -50,206 | no (smooth) / no (smooth) / no (smooth) |
| MF1 | v0.6 ratchet + ABORT DK6 | 85,709 (-90%) | -94,717 / -111,441 | -33,340 / -50,206 | no (smooth) / no (smooth) / no (smooth) |
| MF1 | v0.7 bracket + near-target guard DK7 | 340,241 (-61%) | -90,967 / -111,441 | -41,917 / -50,206 | no / no / no |
| MF1 | v0.8 DK8 | 64,569 (-93%) | -104,602 / -111,441 | -33,130 / -50,206 | no (smooth) / no (smooth) / no (smooth) |
| MF1 | v0.9 DK9 | 81,809 (-91%) | -143,428 / -111,441 | -36,221 / -50,206 | no (smooth) / no (smooth) / no (smooth) |
| MF1 | v0.10 DK10 | 114,851 (-87%) | -84,769 / -111,441 | -28,319 / -50,206 | no (smooth) / no (smooth) / no (smooth) |
| MF1 | v0.11 DK11 | 328,268 (-63%) | -115,176 / -111,441 | -47,153 / -50,206 | no / no / no |
| MF1 | v0.12 DK12 | 96,445 (-89%) | -107,382 / -111,441 | -38,073 / -50,206 | no / no / no |
| MF1 | v0.13 DK13 | 484,406 (-45%) | -109,591 / -111,441 | -47,153 / -50,206 | no / no / no |
| MF1 | v0.14 DK14 | 64,859 (-93%) | -100,574 / -111,441 | -38,857 / -50,206 | no / no / no |
| MF1 | v0.15 DK15 | 63,994 (-93%) | -106,552 / -111,441 | -32,085 / -50,206 | no (smooth) / no (smooth) / no (smooth) |
| MF1 | A1 volatility stop at entry DKA1 | 615,182 (-30%) | -153,602 / -111,441 | -82,557 / -50,206 | no / no / no |
| MF1 | A2 structure stop at entry DKA2 | 375,912 (-57%) | -99,823 / -111,441 | -45,034 / -50,206 | no / no / no |
| MF1 | A3 chandelier trail DKA3 | 162,220 (-82%) | -134,081 / -111,441 | -50,591 / -50,206 | no / no / no |
| MF1 | A4 EMA21 trail once up 1 unit DKA4 | -98,149 (-111%) | -127,296 / -111,441 | -30,075 / -50,206 | no / no / no |
| MF1 | A5 parabolic-SAR trail DKA5 | 19,187 (-98%) | -101,508 / -111,441 | -43,970 / -50,206 | no / no / no |
| MF1 | B1 R-multiple ladder DKB1 | 58,009 (-93%) | -108,282 / -111,441 | -33,130 / -50,206 | no (smooth) / no (smooth) / no (smooth) |
| MF1 | B2 exhaustion take DKB2 | 27,957 (-97%) | -108,411 / -111,441 | -33,340 / -50,206 | no (smooth) / no (smooth) / no (smooth) |
| MF1 | B3 VWAP-band take DKB3 | 20,291 (-98%) | -111,913 / -111,441 | -35,384 / -50,206 | no / no / no |
| MF1 | C1 halve-and-hold DKC1 | 350,073 (-60%) | -99,403 / -111,441 | -36,433 / -50,206 | no / no / no |
| MF1 | C2 adverse-speed cut DKC2 | 473,937 (-46%) | -119,321 / -111,441 | -42,954 / -50,206 | no / no / no |
| MF1 | D1 pyramid into a winner D1 | 105,705 (-88%) | -96,940 / -111,441 | -34,113 / -50,206 | no (smooth) / no (smooth) / no (smooth) |
| MF1 | v0.16 DK16 | 110,447 (-87%) | -90,163 / -111,441 | -31,895 / -50,206 | no (smooth) / no (smooth) / no (smooth) |
| MF1 | v0.17 DK17 | 436,731 (-51%) | -91,980 / -111,441 | -39,472 / -50,206 | no / no / no |
| MF1 | v0.18 DK18 | 399,945 (-55%) | -112,861 / -111,441 | -47,153 / -50,206 | no / no / no |
| MF2 | v0.2.2 DK22MAIN | 74,687 (-82%) | -93,385 / -92,225 | -26,783 / -30,707 | no / no / no |
| MF2 | v0.3 DK3MAIN | 210,720 (-49%) | -112,632 / -92,225 | -32,864 / -30,707 | no / no / no |
| MF2 | v0.4 ratchet-only DK4MAIN | 237,506 (-42%) | -95,808 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | v0.4-ceiling DK4REF | 281,152 (-31%) | -83,578 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | v0.5 bank half, run half DK5 | 263,941 (-36%) | -86,623 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | v0.6 ratchet + ABORT DK6 | 234,166 (-43%) | -95,808 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | v0.7 bracket + near-target guard DK7 | 236,523 (-42%) | -122,965 / -92,225 | -30,404 / -30,707 | no / no / no |
| MF2 | v0.8 DK8 | 228,681 (-44%) | -96,718 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | v0.9 DK9 | 316,749 (-23%) | -122,840 / -92,225 | -27,333 / -30,707 | no / no / no |
| MF2 | v0.10 DK10 | 247,083 (-40%) | -88,777 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | v0.11 DK11 | 237,323 (-42%) | -114,191 / -92,225 | -31,714 / -30,707 | no / no / no |
| MF2 | v0.12 DK12 | 100,295 (-76%) | -125,644 / -92,225 | -26,493 / -30,707 | no / no / no |
| MF2 | v0.13 DK13 | 287,062 (-30%) | -116,499 / -92,225 | -31,714 / -30,707 | no / no / no |
| MF2 | v0.14 DK14 | 274,267 (-33%) | -80,671 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | v0.15 DK15 | 244,912 (-40%) | -84,328 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | A1 volatility stop at entry DKA1 | -16,626 (-104%) | -465,323 / -92,225 | -43,961 / -30,707 | no / no / no |
| MF2 | A2 structure stop at entry DKA2 | 205,617 (-50%) | -80,993 / -92,225 | -20,509 / -30,707 | no / no / no |
| MF2 | A3 chandelier trail DKA3 | 321,678 (-21%) | -106,879 / -92,225 | -27,939 / -30,707 | no / no / no |
| MF2 | A4 EMA21 trail once up 1 unit DKA4 | 135,183 (-67%) | -116,778 / -92,225 | -28,929 / -30,707 | no / no / no |
| MF2 | A5 parabolic-SAR trail DKA5 | -20,617 (-105%) | -179,317 / -92,225 | -23,918 / -30,707 | no / no / no |
| MF2 | B1 R-multiple ladder DKB1 | 266,906 (-35%) | -84,788 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | B2 exhaustion take DKB2 | 207,658 (-49%) | -97,244 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | B3 VWAP-band take DKB3 | 185,889 (-55%) | -97,969 / -92,225 | -25,559 / -30,707 | no (smooth) / no (smooth) / no (smooth) |
| MF2 | C1 halve-and-hold DKC1 | 256,672 (-37%) | -86,390 / -92,225 | -24,349 / -30,707 | no / no / no |
| MF2 | C2 adverse-speed cut DKC2 | 324,088 (-21%) | -97,616 / -92,225 | -28,024 / -30,707 | no / no / no |
| MF2 | D1 pyramid into a winner D1 | 207,784 (-49%) | -113,453 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | v0.16 DK16 | 238,306 (-42%) | -102,260 / -92,225 | -26,596 / -30,707 | no / no / no |
| MF2 | v0.17 DK17 | 260,219 (-36%) | -117,932 / -92,225 | -31,714 / -30,707 | no / no / no |
| MF2 | v0.18 DK18 | 275,048 (-33%) | -132,054 / -92,225 | -31,714 / -30,707 | no / no / no |
| MF3 | v0.2.2 DK22MAIN | -89,438 (-114%) | -239,545 / -103,232 | -41,929 / -39,659 | no / no / no |
| MF3 | v0.3 DK3MAIN | 332,919 (-48%) | -115,728 / -103,232 | -37,207 / -39,659 | no / no / no |
| MF3 | v0.4 ratchet-only DK4MAIN | 503,631 (-21%) | -113,282 / -103,232 | -55,780 / -39,659 | no / no / no |
| MF3 | v0.4-ceiling DK4REF | 400,477 (-37%) | -101,338 / -103,232 | -48,974 / -39,659 | no / no / no |
| MF3 | v0.5 bank half, run half DK5 | 469,827 (-26%) | -92,707 / -103,232 | -53,735 / -39,659 | no / no / no |
| MF3 | v0.6 ratchet + ABORT DK6 | 503,631 (-21%) | -113,282 / -103,232 | -55,780 / -39,659 | no / no / no |
| MF3 | v0.7 bracket + near-target guard DK7 | 476,015 (-25%) | -94,930 / -103,232 | -46,561 / -39,659 | no / no / no |
| MF3 | v0.8 DK8 | 473,570 (-25%) | -104,337 / -103,232 | -47,555 / -39,659 | no / no / no |
| MF3 | v0.9 DK9 | 175,495 (-72%) | -204,906 / -103,232 | -57,266 / -39,659 | no / no / no |
| MF3 | v0.10 DK10 | 569,028 (-10%) | -79,654 / -103,232 | -57,876 / -39,659 | no / no / no |
| MF3 | v0.11 DK11 | 672,362 (+6%) | -77,426 / -103,232 | -35,657 / -39,659 | no / no / no |
| MF3 | v0.12 DK12 | 83,227 (-87%) | -156,560 / -103,232 | -44,272 / -39,659 | no / no / no |
| MF3 | v0.13 DK13 | 648,634 (+2%) | -89,611 / -103,232 | -36,171 / -39,659 | no / no / no |
| MF3 | v0.14 DK14 | 568,662 (-10%) | -99,482 / -103,232 | -50,005 / -39,659 | no / no / no |
| MF3 | v0.15 DK15 | 445,539 (-30%) | -101,907 / -103,232 | -52,309 / -39,659 | no / no / no |
| MF3 | A1 volatility stop at entry DKA1 | -423,328 (-167%) | -893,802 / -103,232 | -119,562 / -39,659 | no / no / no |
| MF3 | A2 structure stop at entry DKA2 | 140,259 (-78%) | -151,593 / -103,232 | -62,377 / -39,659 | no / no / no |
| MF3 | A3 chandelier trail DKA3 | 556,825 (-12%) | -196,738 / -103,232 | -66,213 / -39,659 | no / no / no |
| MF3 | A4 EMA21 trail once up 1 unit DKA4 | 23,599 (-96%) | -146,750 / -103,232 | -48,198 / -39,659 | no / no / no |
| MF3 | A5 parabolic-SAR trail DKA5 | -253,121 (-140%) | -395,930 / -103,232 | -54,137 / -39,659 | no / no / no |
| MF3 | B1 R-multiple ladder DKB1 | 464,085 (-27%) | -92,867 / -103,232 | -53,355 / -39,659 | no / no / no |
| MF3 | B2 exhaustion take DKB2 | 397,395 (-37%) | -110,456 / -103,232 | -54,860 / -39,659 | no / no / no |
| MF3 | B3 VWAP-band take DKB3 | 214,415 (-66%) | -102,522 / -103,232 | -51,485 / -39,659 | no / no / no |
| MF3 | C1 halve-and-hold DKC1 | 427,065 (-33%) | -72,399 / -103,232 | -28,446 / -39,659 | no / no / no |
| MF3 | C2 adverse-speed cut DKC2 | 423,171 (-33%) | -99,171 / -103,232 | -40,869 / -39,659 | no / no / no |
| MF3 | v0.16 DK16 | 464,001 (-27%) | -115,824 / -103,232 | -55,780 / -39,659 | no / no / no |
| MF3 | v0.17 DK17 | 572,604 (-10%) | -80,255 / -103,232 | -37,442 / -39,659 | no / no / no |
| MF3 | v0.18 DK18 | 575,574 (-9%) | -88,154 / -103,232 | -36,171 / -39,659 | no / no / no |

## Asia, floor 50%: WALKED-FORWARD session mix (trailing-12-month picks) vs live mix as run, on the 10 walked quarters (202407-202610 (27 months))

| view | income managed / live (change) | max DD managed / live | worst week managed / live | weekly st.dev. managed / live | largest single give-back (picked designs / bracket books) | quarters better: smoother / shallower DD / more income (of 10) | floors 10 / 20 / 30% |
|---|---|---|---|---|---|---|---|
| **WALKED-FORWARD** | -128,507 / 728,364 (-118%) | -247,427 / -67,941 | -62,171 / -37,409 | 22,984 / 21,253 | 31,154 / 15,529 | 1 / 0 / 1 | no / no / no |
| IN-SAMPLE best-per-book (same days) | 6,221 / 728,364 (-99%) | -219,602 / -67,941 | -56,847 / -37,409 | 20,299 / 21,253 | not computed | not computed | no / no / no |

Picks per book (walked, quarters picked): MF1: BRACKET x4, A2 structure stop at entry DKA2 x3, C1 halve-and-hold DKC1 x1, v0.9 DK9 x1, v0.17 DK17 x1; MF2: BRACKET x3, v0.9 DK9 x2, A2 structure stop at entry DKA2 x1, A3 chandelier trail DKA3 x1, B2 exhaustion take DKB2 x1, B3 VWAP-band take DKB3 x1, C2 adverse-speed cut DKC2 x1; MF3: C1 halve-and-hold DKC1 x6, v0.10 DK10 x2, A3 chandelier trail DKA3 x1, v0.5 bank half, run half DK5 x1
IN-SAMPLE whole-window picks: MF1: v0.17 DK17, MF2: v0.14 DK14, MF3: C1 halve-and-hold DKC1

# NY AM: window 202410-202610 (24 months); eligible designs: A1 volatility stop at entry DKA1, A2 structure stop at entry DKA2, A3 chandelier trail DKA3, A4 EMA21 trail once up 1 unit DKA4, A5 parabolic-SAR trail DKA5, B1 R-multiple ladder DKB1, B2 exhaustion take DKB2, B3 VWAP-band take DKB3, C1 halve-and-hold DKC1, C2 adverse-speed cut DKC2, D1 pyramid into a winner D1, v0.10 DK10, v0.11 DK11, v0.12 DK12, v0.14 DK14, v0.15 DK15, v0.16 DK16, v0.17 DK17, v0.18 DK18, v0.2.2 DK22MAIN, v0.3 DK3MAIN, v0.4 ratchet-only DK4MAIN, v0.4-ceiling DK4REF, v0.5 bank half, run half DK5, v0.6 ratchet + ABORT DK6, v0.7 bracket + near-target guard DK7, v0.8 DK8, v0.9 DK9; walkable quarters (trailing 12 months with >= 9 window months): 6 of 9 quarters (2025Q3, 2025Q4, 2026Q1, 2026Q2, 2026Q3, 2026Q4)

## NY AM: per-book whole-window table, IN-SAMPLE (each eligible design alone vs the book's own bracket)

| book | design | income (vs bracket) | max DD managed / bracket | worst week managed / bracket | floors 10 / 20 / 30% |
|---|---|---|---|---|---|
| MF1 | v0.2.2 DK22MAIN | 622,071 (-51%) | -113,982 / -158,282 | -46,763 / -81,412 | no (smooth) / no (smooth) / no (smooth) |
| MF1 | v0.3 DK3MAIN | 758,672 (-40%) | -136,263 / -158,282 | -64,062 / -81,412 | no / no / no |
| MF1 | v0.4 ratchet-only DK4MAIN | 864,251 (-32%) | -178,982 / -158,282 | -68,385 / -81,412 | no / no / no |
| MF1 | v0.4-ceiling DK4REF | 971,599 (-23%) | -164,535 / -158,282 | -68,385 / -81,412 | no / no / no |
| MF1 | v0.5 bank half, run half DK5 | 768,319 (-39%) | -169,627 / -158,282 | -68,385 / -81,412 | no / no / no |
| MF1 | v0.6 ratchet + ABORT DK6 | 850,757 (-33%) | -178,982 / -158,282 | -68,385 / -81,412 | no / no / no |
| MF1 | v0.7 bracket + near-target guard DK7 | 759,841 (-40%) | -204,279 / -158,282 | -63,486 / -81,412 | no / no / no |
| MF1 | v0.8 DK8 | 481,900 (-62%) | -138,951 / -158,282 | -62,415 / -81,412 | no / no / no |
| MF1 | v0.9 DK9 | 121,006 (-90%) | -202,693 / -158,282 | -95,430 / -81,412 | no / no / no |
| MF1 | v0.10 DK10 | 1,182,449 (-6%) | -150,937 / -158,282 | -50,126 / -81,412 | YES / YES / YES |
| MF1 | v0.11 DK11 | 895,698 (-29%) | -144,769 / -158,282 | -64,913 / -81,412 | no / no / no |
| MF1 | v0.12 DK12 | 945,582 (-25%) | -156,817 / -158,282 | -67,899 / -81,412 | no / no / no |
| MF1 | v0.14 DK14 | 835,156 (-34%) | -160,570 / -158,282 | -67,205 / -81,412 | no / no / no |
| MF1 | v0.15 DK15 | 711,716 (-44%) | -165,662 / -158,282 | -66,670 / -81,412 | no / no / no |
| MF1 | A1 volatility stop at entry DKA1 | 234,813 (-81%) | -950,510 / -158,282 | -144,820 / -81,412 | no / no / no |
| MF1 | A2 structure stop at entry DKA2 | 361,177 (-71%) | -255,948 / -158,282 | -81,623 / -81,412 | no / no / no |
| MF1 | A3 chandelier trail DKA3 | 282,360 (-78%) | -246,932 / -158,282 | -95,082 / -81,412 | no / no / no |
| MF1 | A4 EMA21 trail once up 1 unit DKA4 | 361,394 (-71%) | -141,162 / -158,282 | -76,234 / -81,412 | no / no / no |
| MF1 | A5 parabolic-SAR trail DKA5 | 70,120 (-94%) | -301,881 / -158,282 | -75,011 / -81,412 | no / no / no |
| MF1 | B1 R-multiple ladder DKB1 | 783,164 (-38%) | -172,807 / -158,282 | -68,385 / -81,412 | no / no / no |
| MF1 | B2 exhaustion take DKB2 | 948,729 (-25%) | -175,431 / -158,282 | -68,385 / -81,412 | no / no / no |
| MF1 | B3 VWAP-band take DKB3 | 582,445 (-54%) | -139,605 / -158,282 | -82,838 / -81,412 | no / no / no |
| MF1 | C1 halve-and-hold DKC1 | 960,088 (-24%) | -120,375 / -158,282 | -71,261 / -81,412 | no / no / no |
| MF1 | C2 adverse-speed cut DKC2 | 1,083,066 (-14%) | -179,975 / -158,282 | -84,257 / -81,412 | no / no / no |
| MF1 | D1 pyramid into a winner D1 | 894,284 (-29%) | -188,456 / -158,282 | -68,510 / -81,412 | no / no / no |
| MF1 | v0.16 DK16 | 720,718 (-43%) | -185,149 / -158,282 | -69,360 / -81,412 | no / no / no |
| MF1 | v0.17 DK17 | 1,317,345 (+4%) | -134,650 / -158,282 | -58,461 / -81,412 | no / no / no |
| MF1 | v0.18 DK18 | 1,170,382 (-7%) | -127,403 / -158,282 | -70,306 / -81,412 | no / no / no |
| MF2 | v0.2.2 DK22MAIN | 6,145 (-96%) | -177,004 / -263,422 | -60,375 / -59,825 | no (smooth) / no (smooth) / no (smooth) |
| MF2 | v0.3 DK3MAIN | 6,153 (-96%) | -252,359 / -263,422 | -49,914 / -59,825 | no / no / no |
| MF2 | v0.4 ratchet-only DK4MAIN | -301,186 (-277%) | -353,806 / -263,422 | -70,723 / -59,825 | no / no / no |
| MF2 | v0.4-ceiling DK4REF | -118,782 (-170%) | -251,555 / -263,422 | -56,195 / -59,825 | no / no / no |
| MF2 | v0.5 bank half, run half DK5 | -321,214 (-289%) | -343,624 / -263,422 | -68,033 / -59,825 | no / no / no |
| MF2 | v0.6 ratchet + ABORT DK6 | -301,186 (-277%) | -353,806 / -263,422 | -70,723 / -59,825 | no / no / no |
| MF2 | v0.7 bracket + near-target guard DK7 | 85,197 (-50%) | -287,371 / -263,422 | -63,777 / -59,825 | no / no / no |
| MF2 | v0.8 DK8 | -380,085 (-324%) | -396,662 / -263,422 | -48,308 / -59,825 | no / no / no |
| MF2 | v0.9 DK9 | -330,885 (-295%) | -511,957 / -263,422 | -62,622 / -59,825 | no / no / no |
| MF2 | v0.10 DK10 | -147,115 (-187%) | -306,361 / -263,422 | -61,447 / -59,825 | no / no / no |
| MF2 | v0.11 DK11 | -100,077 (-159%) | -216,804 / -263,422 | -70,847 / -59,825 | no / no / no |
| MF2 | v0.12 DK12 | 110,252 (-35%) | -171,564 / -263,422 | -49,689 / -59,825 | no / no / no |
| MF2 | v0.14 DK14 | -131,579 (-177%) | -212,851 / -263,422 | -62,712 / -59,825 | no / no / no |
| MF2 | v0.15 DK15 | -343,655 (-302%) | -366,955 / -263,422 | -67,948 / -59,825 | no / no / no |
| MF2 | A1 volatility stop at entry DKA1 | -210,342 (-224%) | -480,768 / -263,422 | -93,524 / -59,825 | no / no / no |
| MF2 | A2 structure stop at entry DKA2 | -20,561 (-112%) | -235,155 / -263,422 | -60,300 / -59,825 | no / no / no |
| MF2 | A3 chandelier trail DKA3 | -232,047 (-237%) | -332,823 / -263,422 | -71,239 / -59,825 | no / no / no |
| MF2 | A4 EMA21 trail once up 1 unit DKA4 | -128,491 (-176%) | -250,638 / -263,422 | -73,090 / -59,825 | no / no / no |
| MF2 | A5 parabolic-SAR trail DKA5 | -87,154 (-151%) | -285,997 / -263,422 | -57,786 / -59,825 | no / no / no |
| MF2 | B1 R-multiple ladder DKB1 | -302,256 (-278%) | -340,828 / -263,422 | -68,548 / -59,825 | no / no / no |
| MF2 | B2 exhaustion take DKB2 | -325,568 (-292%) | -350,211 / -263,422 | -69,938 / -59,825 | no / no / no |
| MF2 | B3 VWAP-band take DKB3 | -227,644 (-234%) | -252,362 / -263,422 | -70,067 / -59,825 | no / no / no |
| MF2 | C1 halve-and-hold DKC1 | -16,895 (-110%) | -258,133 / -263,422 | -44,045 / -59,825 | no / no / no |
| MF2 | C2 adverse-speed cut DKC2 | 74,254 (-56%) | -168,932 / -263,422 | -35,857 / -59,825 | no / no / no |
| MF2 | D1 pyramid into a winner D1 | -284,761 (-268%) | -391,435 / -263,422 | -72,320 / -59,825 | no / no / no |
| MF2 | v0.16 DK16 | -344,419 (-303%) | -367,486 / -263,422 | -66,424 / -59,825 | no / no / no |
| MF2 | v0.17 DK17 | 182,092 (+7%) | -238,461 / -263,422 | -52,225 / -59,825 | no / no / no |
| MF2 | v0.18 DK18 | 154,615 (-9%) | -274,991 / -263,422 | -54,690 / -59,825 | no / no / no |
| MF4 | v0.2.2 DK22MAIN | 242,885 (-44%) | -145,799 / -199,315 | -89,332 / -73,124 | no / no / no |
| MF4 | v0.3 DK3MAIN | 204,524 (-53%) | -202,867 / -199,315 | -62,974 / -73,124 | no / no / no |
| MF4 | v0.4 ratchet-only DK4MAIN | 253,380 (-41%) | -171,492 / -199,315 | -61,995 / -73,124 | no / no / no |
| MF4 | v0.4-ceiling DK4REF | 295,470 (-32%) | -200,157 / -199,315 | -70,645 / -73,124 | no / no / no |
| MF4 | v0.5 bank half, run half DK5 | 291,816 (-33%) | -157,740 / -199,315 | -54,481 / -73,124 | no / no / no |
| MF4 | v0.6 ratchet + ABORT DK6 | 253,380 (-41%) | -171,492 / -199,315 | -61,995 / -73,124 | no / no / no |
| MF4 | v0.7 bracket + near-target guard DK7 | 408,239 (-6%) | -218,081 / -199,315 | -64,591 / -73,124 | no / no / no |
| MF4 | v0.8 DK8 | 98,041 (-77%) | -198,695 / -199,315 | -53,536 / -73,124 | no / no / no |
| MF4 | v0.9 DK9 | -50,856 (-112%) | -269,212 / -199,315 | -79,490 / -73,124 | no / no / no |
| MF4 | v0.10 DK10 | 255,599 (-41%) | -210,343 / -199,315 | -82,064 / -73,124 | no / no / no |
| MF4 | v0.11 DK11 | 267,116 (-38%) | -230,235 / -199,315 | -91,576 / -73,124 | no / no / no |
| MF4 | v0.12 DK12 | 472,623 (+9%) | -158,060 / -199,315 | -64,940 / -73,124 | no / no / no |
| MF4 | v0.14 DK14 | 278,645 (-36%) | -258,105 / -199,315 | -91,576 / -73,124 | no / no / no |
| MF4 | v0.15 DK15 | 291,222 (-33%) | -143,810 / -199,315 | -52,976 / -73,124 | no / no / no |
| MF4 | A1 volatility stop at entry DKA1 | -83,998 (-119%) | -554,281 / -199,315 | -94,942 / -73,124 | no / no / no |
| MF4 | A2 structure stop at entry DKA2 | -170,717 (-139%) | -400,103 / -199,315 | -72,405 / -73,124 | no / no / no |
| MF4 | A4 EMA21 trail once up 1 unit DKA4 | 131,204 (-70%) | -383,533 / -199,315 | -85,863 / -73,124 | no / no / no |
| MF4 | A5 parabolic-SAR trail DKA5 | -94,499 (-122%) | -268,958 / -199,315 | -77,593 / -73,124 | no / no / no |
| MF4 | B1 R-multiple ladder DKB1 | 213,222 (-51%) | -169,600 / -199,315 | -58,960 / -73,124 | no / no / no |
| MF4 | B2 exhaustion take DKB2 | 307,669 (-29%) | -133,396 / -199,315 | -61,995 / -73,124 | no / no / no |
| MF4 | B3 VWAP-band take DKB3 | 121,727 (-72%) | -157,399 / -199,315 | -53,245 / -73,124 | no / no / no |
| MF4 | C1 halve-and-hold DKC1 | 211,854 (-51%) | -233,913 / -199,315 | -61,507 / -73,124 | no / no / no |
| MF4 | C2 adverse-speed cut DKC2 | 255,516 (-41%) | -189,562 / -199,315 | -46,372 / -73,124 | no / no / no |
| MF4 | D1 pyramid into a winner D1 | 332,904 (-23%) | -182,403 / -199,315 | -68,498 / -73,124 | no / no / no |
| MF4 | v0.16 DK16 | 170,277 (-61%) | -173,670 / -199,315 | -66,325 / -73,124 | no / no / no |
| MF4 | v0.17 DK17 | 374,812 (-13%) | -192,333 / -199,315 | -65,315 / -73,124 | no / no / no |
| MF4 | v0.18 DK18 | 406,356 (-6%) | -193,341 / -199,315 | -70,645 / -73,124 | no / no / no |
| MF5 | v0.2.2 DK22MAIN | 45,191 (-82%) | -84,752 / -103,673 | -21,271 / -50,861 | no / no / no |
| MF5 | v0.3 DK3MAIN | 166,326 (-35%) | -91,139 / -103,673 | -34,616 / -50,861 | no / no / no |
| MF5 | v0.4 ratchet-only DK4MAIN | 204,975 (-20%) | -140,141 / -103,673 | -43,523 / -50,861 | no / no / no |
| MF5 | v0.4-ceiling DK4REF | 218,871 (-15%) | -143,969 / -103,673 | -41,523 / -50,861 | no / no / no |
| MF5 | v0.5 bank half, run half DK5 | 199,841 (-22%) | -132,406 / -103,673 | -43,523 / -50,861 | no / no / no |
| MF5 | v0.6 ratchet + ABORT DK6 | 204,975 (-20%) | -140,141 / -103,673 | -43,523 / -50,861 | no / no / no |
| MF5 | v0.7 bracket + near-target guard DK7 | 297,756 (+16%) | -102,212 / -103,673 | -47,174 / -50,861 | no / no / no |
| MF5 | v0.8 DK8 | 199,144 (-22%) | -97,380 / -103,673 | -32,548 / -50,861 | no / no / no |
| MF5 | v0.9 DK9 | 81,116 (-68%) | -100,320 / -103,673 | -39,699 / -50,861 | no / no / no |
| MF5 | v0.10 DK10 | 188,047 (-27%) | -117,961 / -103,673 | -42,298 / -50,861 | no / no / no |
| MF5 | v0.11 DK11 | 195,203 (-24%) | -111,144 / -103,673 | -48,239 / -50,861 | no / no / no |
| MF5 | v0.12 DK12 | 219,390 (-14%) | -79,320 / -103,673 | -32,824 / -50,861 | no / no / no |
| MF5 | v0.14 DK14 | 234,251 (-9%) | -99,209 / -103,673 | -39,106 / -50,861 | no / no / no |
| MF5 | v0.15 DK15 | 194,586 (-24%) | -134,171 / -103,673 | -43,523 / -50,861 | no / no / no |
| MF5 | A1 volatility stop at entry DKA1 | 341,651 (+33%) | -84,625 / -103,673 | -45,470 / -50,861 | no / no / no |
| MF5 | A2 structure stop at entry DKA2 | 176,239 (-31%) | -122,389 / -103,673 | -32,380 / -50,861 | no / no / no |
| MF5 | A3 chandelier trail DKA3 | -103,377 (-140%) | -231,143 / -103,673 | -78,281 / -50,861 | no / no / no |
| MF5 | A4 EMA21 trail once up 1 unit DKA4 | -191,365 (-175%) | -290,090 / -103,673 | -34,419 / -50,861 | no / no / no |
| MF5 | A5 parabolic-SAR trail DKA5 | -25,950 (-110%) | -99,899 / -103,673 | -39,638 / -50,861 | no / no / no |
| MF5 | B1 R-multiple ladder DKB1 | 194,747 (-24%) | -133,766 / -103,673 | -43,523 / -50,861 | no / no / no |
| MF5 | B2 exhaustion take DKB2 | 211,089 (-18%) | -136,526 / -103,673 | -43,523 / -50,861 | no / no / no |
| MF5 | B3 VWAP-band take DKB3 | 221,814 (-13%) | -104,249 / -103,673 | -42,963 / -50,861 | no / no / no |
| MF5 | C1 halve-and-hold DKC1 | 123,218 (-52%) | -105,707 / -103,673 | -38,556 / -50,861 | no / no / no |
| MF5 | C2 adverse-speed cut DKC2 | 61,283 (-76%) | -89,685 / -103,673 | -23,474 / -50,861 | no / no / no |
| MF5 | D1 pyramid into a winner D1 | 183,032 (-29%) | -156,110 / -103,673 | -43,523 / -50,861 | no / no / no |
| MF5 | v0.16 DK16 | 206,307 (-19%) | -137,452 / -103,673 | -42,958 / -50,861 | no / no / no |
| MF5 | v0.17 DK17 | 213,744 (-17%) | -117,447 / -103,673 | -50,861 / -50,861 | no / no / no |
| MF5 | v0.18 DK18 | 244,687 (-4%) | -97,138 / -103,673 | -48,456 / -50,861 | no / no / no |

## NY AM, floor 50%: WALKED-FORWARD session mix (trailing-12-month picks) vs live mix as run, on the 6 walked quarters (202507-202610 (15 months))

| view | income managed / live (change) | max DD managed / live | worst week managed / live | weekly st.dev. managed / live | largest single give-back (picked designs / bracket books) | quarters better: smoother / shallower DD / more income (of 6) | floors 10 / 20 / 30% |
|---|---|---|---|---|---|---|---|
| **WALKED-FORWARD** | 868,825 / 1,959,030 (-56%) | -246,034 / -163,622 | -101,602 / -97,182 | 47,606 / 57,307 | 48,854 / 28,899 | 1 / 2 / 2 | no / no / no |
| IN-SAMPLE best-per-book (same days) | 1,634,185 / 1,959,030 (-17%) | -115,316 / -163,622 | -81,623 / -97,182 | 48,734 / 57,307 | not computed | not computed | no / no / no |

Picks per book (walked, quarters picked): MF1: v0.10 DK10 x2, v0.12 DK12 x2, v0.11 DK11 x1, v0.18 DK18 x1; MF2: C2 adverse-speed cut DKC2 x2, v0.11 DK11 x1, v0.14 DK14 x1, A2 structure stop at entry DKA2 x1, v0.2.2 DK22MAIN x1; MF4: C1 halve-and-hold DKC1 x1, v0.12 DK12 x1, C2 adverse-speed cut DKC2 x1, v0.5 bank half, run half DK5 x1, v0.15 DK15 x1, v0.3 DK3MAIN x1; MF5: v0.4-ceiling DK4REF x2, v0.12 DK12 x2, C1 halve-and-hold DKC1 x1, A5 parabolic-SAR trail DKA5 x1
IN-SAMPLE whole-window picks: MF1: C1 halve-and-hold DKC1, MF2: v0.12 DK12, MF4: B2 exhaustion take DKB2, MF5: v0.12 DK12

# London: window 202309-202610 (37 months); eligible designs: v0.2.2 DK22MAIN, v0.3 DK3MAIN, v0.4 ratchet-only DK4MAIN, v0.4-ceiling DK4REF, v0.5 bank half, run half DK5, v0.6 ratchet + ABORT DK6, v0.7 bracket + near-target guard DK7, v0.8 DK8; walkable quarters (trailing 12 months with >= 9 window months): 10 of 14 quarters (2024Q3, 2024Q4, 2025Q1, 2025Q2, 2025Q3, 2025Q4, 2026Q1, 2026Q2, 2026Q3, 2026Q4)

## London: per-book whole-window table, IN-SAMPLE (each eligible design alone vs the book's own bracket)

| book | design | income (vs bracket) | max DD managed / bracket | worst week managed / bracket | floors 10 / 20 / 30% |
|---|---|---|---|---|---|
| MF1 | v0.2.2 DK22MAIN | 198,554 (-61%) | -213,104 / -107,192 | -40,155 / -52,798 | no / no / no |
| MF1 | v0.3 DK3MAIN | 222,264 (-56%) | -156,679 / -107,192 | -36,382 / -52,798 | no / no / no |
| MF1 | v0.4 ratchet-only DK4MAIN | 336,401 (-34%) | -238,574 / -107,192 | -61,368 / -52,798 | no / no / no |
| MF1 | v0.4-ceiling DK4REF | 505,442 (-1%) | -103,322 / -107,192 | -46,887 / -52,798 | no / no / no |
| MF1 | v0.5 bank half, run half DK5 | 424,262 (-17%) | -150,243 / -107,192 | -55,033 / -52,798 | no / no / no |
| MF1 | v0.6 ratchet + ABORT DK6 | 319,553 (-37%) | -255,421 / -107,192 | -61,368 / -52,798 | no / no / no |
| MF1 | v0.7 bracket + near-target guard DK7 | 350,922 (-31%) | -176,966 / -107,192 | -51,855 / -52,798 | no / no / no |
| MF1 | v0.8 DK8 | 256,718 (-50%) | -157,289 / -107,192 | -56,292 / -52,798 | no / no / no |
| MF3 | v0.2.2 DK22MAIN | -98,813 (-153%) | -153,491 / -47,177 | -13,866 / -23,120 | no / no / no |
| MF3 | v0.3 DK3MAIN | 41,819 (-77%) | -47,513 / -47,177 | -16,070 / -23,120 | no / no / no |
| MF3 | v0.4 ratchet-only DK4MAIN | 117,749 (-36%) | -68,905 / -47,177 | -27,550 / -23,120 | no / no / no |
| MF3 | v0.4-ceiling DK4REF | 193,150 (+4%) | -54,519 / -47,177 | -23,030 / -23,120 | no / no / no |
| MF3 | v0.5 bank half, run half DK5 | 117,814 (-36%) | -64,812 / -47,177 | -27,395 / -23,120 | no / no / no |
| MF3 | v0.6 ratchet + ABORT DK6 | 120,702 (-35%) | -68,727 / -47,177 | -27,550 / -23,120 | no / no / no |
| MF3 | v0.7 bracket + near-target guard DK7 | 39,935 (-78%) | -90,945 / -47,177 | -27,950 / -23,120 | no / no / no |

## London, floor 50%: WALKED-FORWARD session mix (trailing-12-month picks) vs live mix as run, on the 10 walked quarters (202407-202610 (27 months))

| view | income managed / live (change) | max DD managed / live | worst week managed / live | weekly st.dev. managed / live | largest single give-back (picked designs / bracket books) | quarters better: smoother / shallower DD / more income (of 10) | floors 10 / 20 / 30% |
|---|---|---|---|---|---|---|---|
| **WALKED-FORWARD** | 306,222 / 586,760 (-48%) | -304,232 / -224,333 | -105,288 / -107,350 | 24,153 / 26,066 | 49,599 / 19,919 | 5 / 5 / 4 | no / no / no |
| IN-SAMPLE best-per-book (same days) | 595,751 / 586,760 (+2%) | -226,508 / -224,333 | -102,647 / -107,350 | 25,904 / 26,066 | not computed | not computed | no / no / no |

Picks per book (walked, quarters picked): MF1: v0.8 DK8 x4, v0.4-ceiling DK4REF x2, BRACKET x1, v0.3 DK3MAIN x1, v0.5 bank half, run half DK5 x1, v0.2.2 DK22MAIN x1; MF3: BRACKET x7, v0.4-ceiling DK4REF x2, v0.3 DK3MAIN x1
IN-SAMPLE whole-window picks: MF1: v0.4-ceiling DK4REF, MF3: BRACKET

# NY PM: window 202410-202610 (24 months); eligible designs: v0.2.2 DK22MAIN, v0.3 DK3MAIN, v0.4 ratchet-only DK4MAIN, v0.4-ceiling DK4REF, v0.5 bank half, run half DK5, v0.6 ratchet + ABORT DK6, v0.7 bracket + near-target guard DK7; walkable quarters (trailing 12 months with >= 9 window months): 6 of 9 quarters (2025Q3, 2025Q4, 2026Q1, 2026Q2, 2026Q3, 2026Q4)

## NY PM: per-book whole-window table, IN-SAMPLE (each eligible design alone vs the book's own bracket)

| book | design | income (vs bracket) | max DD managed / bracket | worst week managed / bracket | floors 10 / 20 / 30% |
|---|---|---|---|---|---|
| MF2 | v0.2.2 DK22MAIN | -36,355 (-115%) | -113,521 / -165,629 | -23,729 / -41,926 | no (smooth) / no (smooth) / no (smooth) |
| MF2 | v0.3 DK3MAIN | 70,585 (-70%) | -86,179 / -165,629 | -29,665 / -41,926 | no (smooth) / no (smooth) / no (smooth) |
| MF2 | v0.4 ratchet-only DK4MAIN | 392,175 (+67%) | -134,559 / -165,629 | -43,148 / -41,926 | no / no / no |
| MF2 | v0.4-ceiling DK4REF | 274,861 (+17%) | -156,572 / -165,629 | -43,148 / -41,926 | no / no / no |
| MF2 | v0.5 bank half, run half DK5 | 353,325 (+50%) | -140,869 / -165,629 | -43,148 / -41,926 | no / no / no |
| MF2 | v0.6 ratchet + ABORT DK6 | 386,555 (+64%) | -134,559 / -165,629 | -43,148 / -41,926 | no / no / no |
| MF2 | v0.7 bracket + near-target guard DK7 | 113,645 (-52%) | -167,293 / -165,629 | -41,926 / -41,926 | no / no / no |
| MF3 | v0.2.2 DK22MAIN | 52,793 (-87%) | -106,151 / -75,125 | -28,499 / -28,888 | no / no / no |
| MF3 | v0.3 DK3MAIN | 221,462 (-47%) | -70,389 / -75,125 | -29,739 / -28,888 | no / no / no |
| MF3 | v0.4 ratchet-only DK4MAIN | 512,234 (+23%) | -75,185 / -75,125 | -30,643 / -28,888 | no / no / no |
| MF3 | v0.4-ceiling DK4REF | 412,114 (-1%) | -67,280 / -75,125 | -30,263 / -28,888 | no / no / no |
| MF3 | v0.5 bank half, run half DK5 | 460,498 (+11%) | -67,275 / -75,125 | -31,734 / -28,888 | no / no / no |
| MF3 | v0.6 ratchet + ABORT DK6 | 512,234 (+23%) | -75,185 / -75,125 | -30,643 / -28,888 | no / no / no |
| MF3 | v0.7 bracket + near-target guard DK7 | 364,881 (-12%) | -67,969 / -75,125 | -30,263 / -28,888 | no / no / no |

## NY PM, floor 50%: WALKED-FORWARD session mix (trailing-12-month picks) vs live mix as run, on the 6 walked quarters (202507-202610 (15 months))

| view | income managed / live (change) | max DD managed / live | worst week managed / live | weekly st.dev. managed / live | largest single give-back (picked designs / bracket books) | quarters better: smoother / shallower DD / more income (of 6) | floors 10 / 20 / 30% |
|---|---|---|---|---|---|---|---|
| **WALKED-FORWARD** | 330,732 / 429,095 (-23%) | -66,212 / -88,173 | -60,135 / -44,139 | 22,798 / 18,237 | 27,954 / 27,954 | 0 / 2 / 3 | no / no / no |
| IN-SAMPLE best-per-book (same days) | 623,708 / 429,095 (+45%) | -63,739 / -88,173 | -54,285 / -44,139 | 26,486 / 18,237 | not computed | not computed | no / no / no |

Picks per book (walked, quarters picked): MF2: v0.3 DK3MAIN x3, v0.4-ceiling DK4REF x1, v0.5 bank half, run half DK5 x1, BRACKET x1; MF3: v0.7 bracket + near-target guard DK7 x2, v0.3 DK3MAIN x2, BRACKET x1, v0.4-ceiling DK4REF x1
IN-SAMPLE whole-window picks: MF2: v0.4 ratchet-only DK4MAIN, MF3: v0.5 bank half, run half DK5

