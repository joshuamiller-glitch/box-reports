# DESK_DESIGNS_COMPARED (generated 2026-11-28 16:21Z by code/th_algo/ar_designs.py; order 1408Z; research only)

One table of manager designs, same windows, same like-with-like references. Window per session = the months the DK22 sets have (Asia / London 37 months 2023-09..2026-10, NY AM / NY PM 24 months 2024-10..2026-10, Nov 2025 out); every design is cut to those months and the reference (the live mix as run for the mix rows, the book on its fixed bracket for alone rows) is cut to the same months and weeks. SESSION MIX row = live mix + sum of the per-book deltas of the books that design has finished (post-hoc additive, interaction neglected); books a design has not finished for the whole window are listed as not complete and left out. Floors: ACCEPTABLE = smoother (worst week not worse AND weekly st.dev. not larger) in >= 2/3 of quarters overall AND in NQ-up AND in NQ-down weeks, and income not more than 10 / 20 / 30% below the bracket; shown as YES / no (smooth = smoothness passed, income failed) / no. Give-backs: peak open profit from best_px in the trade rows (tape where the column is absent, marked), $ minus realised p484; largest single trade and the count of trades that gave back more than half of a peak of at least $500; managed = the managed books' own trades, bracket = the same books on the fixed bracket (fix_A, tape). Designs are read from code/th_algo/desk_designs.json (first tag with rows wins) and rows appear as the sets finish; the best single landscape code per book is the _M set named in autopilot/SUNDAY_LANDSCAPE.md.

DK4..DK9 set families found in runs_rf: DK4MAIN, DK4REF, DK5, DK6, DK7, DK8, DK9; NOT in desk_designs.json (add them): 

DESIGNS DONE (books with every window month DONE, per session): v0.2.2 Asia 3/3 books; v0.3 Asia 3/3 books; v0.4 ratchet-only Asia 3/3 books; v0.4-ceiling Asia 3/3 books; v0.5 bank half, run half Asia 3/3 books; v0.6 ratchet + ABORT Asia 3/3 books; v0.7 bracket + near-target guard Asia 3/3 books; v0.8 Asia 3/3 books; v0.9 Asia 3/3 books; v0.10 Asia 3/3 books; v0.11 Asia 3/3 books; v0.12 Asia 3/3 books; v0.13 Asia 3/3 books; v0.14 Asia 3/3 books; v0.15 Asia 3/3 books; A1 volatility stop at entry Asia 3/3 books; A2 structure stop at entry Asia 3/3 books; A3 chandelier trail Asia 3/3 books; A4 EMA21 trail once up 1 unit Asia 3/3 books; A5 parabolic-SAR trail Asia 3/3 books; B1 R-multiple ladder Asia 3/3 books; B2 exhaustion take Asia 3/3 books; B3 VWAP-band take Asia 3/3 books; C1 halve-and-hold Asia 3/3 books; C2 adverse-speed cut Asia 3/3 books; D1 pyramid into a winner Asia 2/3 books; D2 scale-in entry Asia 0/3 books; E1 continuation re-entry after a ratchet stop-out in profit Asia 0/3 books; E2 no same-direction re-entry 15 min after a full stop Asia 0/3 books; F1 calendar-aware Asia 0/3 books; F2 volatility regime Asia 0/3 books; F3 day-of-week / opex / month-end Asia 0/3 books; G1 DAY PROFIT RATCHET Asia 0/3 books; G2 same-direction crowd Asia 0/3 books; G3 opposite books may not add Asia 0/3 books; G4 loss-streak brake Asia 0/3 books; v0.16 Asia 3/3 books; v0.17 Asia 3/3 books; v0.18 Asia 3/3 books; v0.16b Asia 0/3 books; v0.18b Asia 0/3 books; v0.16b PRE Asia 0/3 books; v0.19 Asia 0/3 books; v0.20 Asia 0/3 books; v0.19 PRE Asia 0/3 books; v0.20 PRE Asia 0/3 books; v0.2.2 NY AM 4/4 books; v0.3 NY AM 4/4 books; v0.4 ratchet-only NY AM 4/4 books; v0.4-ceiling NY AM 4/4 books; v0.5 bank half, run half NY AM 4/4 books; v0.6 ratchet + ABORT NY AM 4/4 books; v0.7 bracket + near-target guard NY AM 4/4 books; v0.8 NY AM 4/4 books; v0.9 NY AM 4/4 books; v0.10 NY AM 4/4 books; v0.11 NY AM 4/4 books; v0.12 NY AM 4/4 books; v0.13 NY AM 0/4 books; v0.14 NY AM 4/4 books; v0.15 NY AM 4/4 books; A1 volatility stop at entry NY AM 4/4 books; A2 structure stop at entry NY AM 4/4 books; A3 chandelier trail NY AM 3/4 books; A4 EMA21 trail once up 1 unit NY AM 4/4 books; A5 parabolic-SAR trail NY AM 4/4 books; B1 R-multiple ladder NY AM 4/4 books; B2 exhaustion take NY AM 4/4 books; B3 VWAP-band take NY AM 4/4 books; C1 halve-and-hold NY AM 4/4 books; C2 adverse-speed cut NY AM 4/4 books; D1 pyramid into a winner NY AM 4/4 books; D2 scale-in entry NY AM 0/4 books; E1 continuation re-entry after a ratchet stop-out in profit NY AM 0/4 books; E2 no same-direction re-entry 15 min after a full stop NY AM 0/4 books; F1 calendar-aware NY AM 0/4 books; F2 volatility regime NY AM 0/4 books; F3 day-of-week / opex / month-end NY AM 0/4 books; G1 DAY PROFIT RATCHET NY AM 0/4 books; G2 same-direction crowd NY AM 0/4 books; G3 opposite books may not add NY AM 0/4 books; G4 loss-streak brake NY AM 0/4 books; v0.16 NY AM 4/4 books; v0.17 NY AM 4/4 books; v0.18 NY AM 4/4 books; v0.16b NY AM 0/4 books; v0.18b NY AM 0/4 books; v0.16b PRE NY AM 0/4 books; v0.19 NY AM 0/4 books; v0.20 NY AM 0/4 books; v0.19 PRE NY AM 0/4 books; v0.20 PRE NY AM 0/4 books; v0.2.2 London 2/2 books; v0.3 London 2/2 books; v0.4 ratchet-only London 2/2 books; v0.4-ceiling London 2/2 books; v0.5 bank half, run half London 2/2 books; v0.6 ratchet + ABORT London 2/2 books; v0.7 bracket + near-target guard London 2/2 books; v0.8 London 1/2 books; v0.9 London 0/2 books; v0.10 London 0/2 books; v0.11 London 0/2 books; v0.12 London 0/2 books; v0.13 London 0/2 books; v0.14 London 0/2 books; v0.15 London 0/2 books; A1 volatility stop at entry London 0/2 books; A2 structure stop at entry London 0/2 books; A3 chandelier trail London 0/2 books; A4 EMA21 trail once up 1 unit London 0/2 books; A5 parabolic-SAR trail London 0/2 books; B1 R-multiple ladder London 0/2 books; B2 exhaustion take London 0/2 books; B3 VWAP-band take London 0/2 books; C1 halve-and-hold London 0/2 books; C2 adverse-speed cut London 0/2 books; D1 pyramid into a winner London 0/2 books; D2 scale-in entry London 0/2 books; E1 continuation re-entry after a ratchet stop-out in profit London 0/2 books; E2 no same-direction re-entry 15 min after a full stop London 0/2 books; F1 calendar-aware London 0/2 books; F2 volatility regime London 0/2 books; F3 day-of-week / opex / month-end London 0/2 books; G1 DAY PROFIT RATCHET London 0/2 books; G2 same-direction crowd London 0/2 books; G3 opposite books may not add London 0/2 books; G4 loss-streak brake London 0/2 books; v0.16 London 0/2 books; v0.17 London 0/2 books; v0.18 London 0/2 books; v0.16b London 0/2 books; v0.18b London 0/2 books; v0.16b PRE London 0/2 books; v0.19 London 0/2 books; v0.20 London 0/2 books; v0.19 PRE London 0/2 books; v0.20 PRE London 0/2 books; v0.2.2 NY PM 2/2 books; v0.3 NY PM 2/2 books; v0.4 ratchet-only NY PM 2/2 books; v0.4-ceiling NY PM 2/2 books; v0.5 bank half, run half NY PM 2/2 books; v0.6 ratchet + ABORT NY PM 2/2 books; v0.7 bracket + near-target guard NY PM 2/2 books; v0.8 NY PM 0/2 books; v0.9 NY PM 0/2 books; v0.10 NY PM 0/2 books; v0.11 NY PM 0/2 books; v0.12 NY PM 0/2 books; v0.13 NY PM 0/2 books; v0.14 NY PM 0/2 books; v0.15 NY PM 0/2 books; A1 volatility stop at entry NY PM 0/2 books; A2 structure stop at entry NY PM 0/2 books; A3 chandelier trail NY PM 0/2 books; A4 EMA21 trail once up 1 unit NY PM 0/2 books; A5 parabolic-SAR trail NY PM 0/2 books; B1 R-multiple ladder NY PM 0/2 books; B2 exhaustion take NY PM 0/2 books; B3 VWAP-band take NY PM 0/2 books; C1 halve-and-hold NY PM 0/2 books; C2 adverse-speed cut NY PM 0/2 books; D1 pyramid into a winner NY PM 0/2 books; D2 scale-in entry NY PM 0/2 books; E1 continuation re-entry after a ratchet stop-out in profit NY PM 0/2 books; E2 no same-direction re-entry 15 min after a full stop NY PM 0/2 books; F1 calendar-aware NY PM 0/2 books; F2 volatility regime NY PM 0/2 books; F3 day-of-week / opex / month-end NY PM 0/2 books; G1 DAY PROFIT RATCHET NY PM 0/2 books; G2 same-direction crowd NY PM 0/2 books; G3 opposite books may not add NY PM 0/2 books; G4 loss-streak brake NY PM 0/2 books; v0.16 NY PM 0/2 books; v0.17 NY PM 0/2 books; v0.18 NY PM 0/2 books; v0.16b NY PM 0/2 books; v0.18b NY PM 0/2 books; v0.16b PRE NY PM 0/2 books; v0.19 NY PM 0/2 books; v0.20 NY PM 0/2 books; v0.19 PRE NY PM 0/2 books; v0.20 PRE NY PM 0/2 books

# Asia: window 202309-202610 (37 months)

## Asia: SESSION MIX

| design | books in the mix / not complete | income managed (vs bracket) | max DD managed / bracket | worst week managed / bracket | weekly st.dev. managed / bracket | largest single give-back $ managed / bracket | trades giving back > 50% of a peak >= $500, managed / bracket | smoother quarters all, up, down | floors 10 / 20 / 30% |
|---|---|---|---|---|---|---|---|---|---|
| v0.2.2 (DK22 main) | MF1, MF2, MF3 | -233,607 (-126%) | -308,325 / -67,941 | -44,293 / -37,409 | 10,045 / 18,895 | 35,774 / 15,529 | 1649 / 2345 | 11/14, 8/11, 6/12 | no / no / no |
| v0.3 (DK3 main) | MF1, MF2, MF3 | 399,861 (-55%) | -120,551 / -67,941 | -35,127 / -37,409 | 13,100 / 18,895 | 14,099 / 15,529 | 1976 / 2345 | 11/14, 9/11, 6/12 | no / no / no |
| v0.4 ratchet-only | MF1, MF2, MF3 | 394,913 (-56%) | -140,182 / -67,941 | -48,560 / -37,409 | 14,702 / 18,895 | 33,439 / 15,529 | 2337 / 2345 | 9/14, 8/11, 5/12 | no / no / no |
| v0.4-ceiling (own target as ceiling) | MF1, MF2, MF3 | 373,637 (-58%) | -160,074 / -67,941 | -39,958 / -37,409 | 13,112 / 18,895 | 13,269 / 15,529 | 2235 / 2345 | 10/14, 8/11, 6/12 | no / no / no |
| v0.5 bank half, run half | MF1, MF2, MF3 | 394,310 (-56%) | -147,721 / -67,941 | -46,360 / -37,409 | 13,947 / 18,895 | 33,439 / 15,529 | 2223 / 2345 | 9/14, 8/11, 6/12 | no / no / no |
| v0.6 ratchet + ABORT | MF1, MF2, MF3 | 388,183 (-57%) | -139,402 / -67,941 | -48,560 / -37,409 | 14,706 / 18,895 | 33,439 / 15,529 | 2337 / 2345 | 9/14, 8/11, 4/12 | no / no / no |
| v0.7 bracket + near-target guard (pl70k50) | MF1, MF2, MF3 | 544,555 (-39%) | -100,130 / -67,941 | -40,563 / -37,409 | 14,742 / 18,895 | 13,269 / 15,529 | 2106 / 2345 | 9/14, 6/11, 6/12 | no / no / no |
| v0.8 (scale out in thirds) | MF1, MF2, MF3 | 371,477 (-58%) | -135,875 / -67,941 | -44,054 / -37,409 | 13,346 / 18,895 | 34,834 / 15,529 | 1843 / 2345 | 9/14, 9/11, 7/12 | no / no / no |
| v0.9 (volatility-sized give-back) | MF1, MF2, MF3 | 328,396 (-63%) | -183,139 / -67,941 | -47,750 / -37,409 | 15,026 / 18,895 | 37,509 / 15,529 | 3121 / 2345 | 8/14, 7/11, 5/12 | no / no / no |
| v0.10 (level-anchored stop) | MF1, MF2, MF3 | 439,558 (-51%) | -108,729 / -67,941 | -44,641 / -37,409 | 14,355 / 18,895 | 33,439 / 15,529 | 1833 / 2345 | 9/14, 8/11, 5/12 | no / no / no |
| v0.11 (trend day vs range day) | MF1, MF2, MF3 | 586,848 (-34%) | -105,941 / -67,941 | -40,563 / -37,409 | 15,151 / 18,895 | 14,469 / 15,529 | 1809 / 2345 | 9/14, 6/11, 5/12 | no / no / no |
| v0.12 (momentum roll-over) | MF1, MF2, MF3 | 189,183 (-79%) | -145,447 / -67,941 | -40,143 / -37,409 | 12,315 / 18,895 | 14,264 / 15,529 | 2432 / 2345 | 9/14, 8/11, 5/12 | no / no / no |
| v0.13 (tape-led defence (Asia, London only)) | MF1, MF2, MF3 | 634,293 (-29%) | -96,100 / -67,941 | -40,563 / -37,409 | 15,389 / 18,895 | 14,469 / 15,529 | 1644 / 2345 | 9/14, 6/11, 7/12 | no / no / no |
| v0.14 (time of session) | MF1, MF2, MF3 | 428,296 (-52%) | -124,003 / -67,941 | -41,113 / -37,409 | 13,389 / 18,895 | 16,079 / 15,529 | 2234 / 2345 | 9/14, 8/11, 6/12 | no / no / no |
| v0.15 (per-book winner profile) | MF1, MF2, MF3 | 376,910 (-58%) | -140,365 / -67,941 | -44,989 / -37,409 | 13,246 / 18,895 | 33,439 / 15,529 | 1949 / 2345 | 9/14, 9/11, 6/12 | no / no / no |
| A1 volatility stop at entry (2 x s5, same lots-risk, own target; compare in $ and DD, lots differ); post-result change 22 | MF1, MF2, MF3 | 171,848 (-81%) | -383,980 / -67,941 | -64,718 / -37,409 | 25,909 / 18,895 | 47,635 / 15,529 | 2308 / 2345 | 1/14, 1/11, 0/12 | no / no / no |
| A2 structure stop at entry (capped at own stop, own lots); post-result change 23 | MF1, MF2, MF3 | 186,231 (-79%) | -148,551 / -67,941 | -43,320 / -37,409 | 12,429 / 18,895 | 14,264 / 15,529 | 2185 / 2345 | 9/14, 8/11, 6/12 | no / no / no |
| A3 chandelier trail (3 x ATR5, no target); post-result change 24 | MF1, MF2, MF3 | 524,100 (-41%) | -145,026 / -67,941 | -47,074 / -37,409 | 20,792 / 18,895 | 33,789 / 15,529 | 2693 / 2345 | 4/14, 5/11, 4/12 | no / no / no |
| A4 EMA21 trail once up 1 unit (no target); post-result change 25 | MF1, MF2, MF3 | 20,382 (-98%) | -205,324 / -67,941 | -45,816 / -37,409 | 12,369 / 18,895 | 33,439 / 15,529 | 2776 / 2345 | 9/14, 8/11, 6/12 | no / no / no |
| A5 parabolic-SAR trail (no target); post-result change 26 | MF1, MF2, MF3 | -188,960 (-121%) | -291,893 / -67,941 | -39,846 / -37,409 | 10,582 / 18,895 | 33,439 / 15,529 | 3232 / 2345 | 9/14, 8/11, 5/12 | no / no / no |
| B1 R-multiple ladder (thirds at 1R/2R, ratchet runner); post-result change 27 | MF1, MF2, MF3 | 394,214 (-56%) | -149,892 / -67,941 | -47,055 / -37,409 | 14,109 / 18,895 | 39,044 / 15,529 | 2167 / 2345 | 9/14, 8/11, 6/12 | no / no / no |
| B2 exhaustion take (RSI14 80/20 turn, half); post-result change 28 | MF1, MF2, MF3 | 264,352 (-70%) | -138,333 / -67,941 | -48,560 / -37,409 | 14,122 / 18,895 | 33,439 / 15,529 | 2382 / 2345 | 9/14, 8/11, 7/12 | no / no / no |
| B3 VWAP-band take (+/-2 sd, half); post-result change 29 | MF1, MF2, MF3 | 266,533 (-70%) | -137,882 / -67,941 | -41,974 / -37,409 | 12,690 / 18,895 | 33,439 / 15,529 | 2635 / 2345 | 8/14, 7/11, 6/12 | no / no / no |
| C1 halve-and-hold (cut half at -50% of stop); post-result change 30 | MF1, MF2, MF3 | 412,103 (-54%) | -86,112 / -67,941 | -36,651 / -37,409 | 12,400 / 18,895 | 13,474 / 15,529 | 2042 / 2345 | 11/14, 7/11, 7/12 | no / no / no |
| C2 adverse-speed cut (1 unit in 60 s); post-result change 31 | MF1, MF2, MF3 | 509,180 (-43%) | -141,349 / -67,941 | -37,390 / -37,409 | 14,688 / 18,895 | 14,469 / 15,529 | 1538 / 2345 | 8/14, 2/11, 7/12 | no / no / no |
| D1 pyramid into a winner (+1R add half once, stop to entry, ratchet) | MF1, MF2 / missing MF3 | 415,649 (-53%) | -138,287 / -67,941 | -37,262 / -37,409 | 13,526 / 18,895 | 21,739 / 15,529 | 1041 / 1334 | 11/14, 7/11, 7/12 | no / no / no |
| D2 scale-in entry (half first, add half if up 0.5 unit in median time) | none complete (MF2 not complete) | not run yet |||||||| 
| E1 continuation re-entry after a ratchet stop-out in profit | none complete | not run yet |||||||| 
| E2 no same-direction re-entry 15 min after a full stop | none complete | not run yet |||||||| 
| F1 calendar-aware (ratchet 2 min before top-tier release, no entries -5/+5 min) | none complete | not run yet |||||||| 
| F2 volatility regime (high -> no target + ratchet; low -> bracket) | none complete | not run yet |||||||| 
| F3 day-of-week / opex / month-end (table first, one design only if it shows something) | none complete | not run yet |||||||| 
| G1 DAY PROFIT RATCHET (never give back half the session peak above 1.0x median winning day) | none complete | not run yet |||||||| 
| G2 same-direction crowd (3+ books in profit: bank the oldest, ratchet the rest) | none complete | not run yet |||||||| 
| G3 opposite books may not add | none complete | not run yet |||||||| 
| G4 loss-streak brake (after 3 full stops, half lots) | none complete | not run yet |||||||| 
| v0.16 (the screens set the leash; post-result change 19) | MF1, MF2, MF3 | 406,940 (-54%) | -140,285 / -67,941 | -48,555 / -37,409 | 14,831 / 18,895 | 33,439 / 15,529 | 2327 / 2345 | 9/14, 8/11, 5/12 | no / no / no |
| v0.17 (the screens choose the day; post-result change 20) | MF1, MF2, MF3 | 593,205 (-34%) | -104,570 / -67,941 | -40,563 / -37,409 | 15,301 / 18,895 | 14,469 / 15,529 | 1707 / 2345 | 7/14, 5/11, 6/12 | no / no / no |
| v0.18 (slow divergence at the highs; post-result change 21) | MF1, MF2, MF3 | 579,918 (-35%) | -93,519 / -67,941 | -40,563 / -37,409 | 15,155 / 18,895 | 14,469 / 15,529 | 1707 / 2345 | 8/14, 6/11, 7/12 | no / no / no |
| v0.16b (screens set the leash + breadth; post-result change 32; rule LP) | none complete | not run yet |||||||| 
| v0.18b (slow divergence + breadth; post-result change 33; rule DB) | none complete | not run yet |||||||| 
| v0.16b PRE (NY 2023-09..2024-09 pre-window, separate row; only if built) | none complete | not run yet |||||||| 
| v0.19 (trend-day read; post-result change 34; rule TD) | none complete | not run yet |||||||| 
| v0.20 (confirmation at entry; post-result change 35) | none complete | not run yet |||||||| 
| v0.19 PRE (NY 2023-04..2024-09, separate row; only if built) | none complete | not run yet |||||||| 
| v0.20 PRE (NY 2023-04..2024-09, separate row; only if built) | none complete | not run yet |||||||| 
| best single landscape code per book (MF1 tr100, MF2 so0, MF3 x7) | MF1, MF2, MF3 | 912,321 (+2%) | -89,603 / -67,941 | -39,207 / -37,409 | 20,610 / 18,895 | 19,244 / 15,529 | 2116 / 2345 | 5/14, 4/11, 4/12 | no / no / no |

## Asia: PER BOOK

| design | book (row type) | income managed (vs bracket) | max DD managed / bracket | worst week managed / bracket | weekly st.dev. managed / bracket | largest single give-back $ managed / bracket | trades giving back > 50% of a peak >= $500, managed / bracket | smoother quarters all, up, down | floors 10 / 20 / 30% |
|---|---|---|---|---|---|---|---|---|---|
| v0.2.2 (DK22 main) | MF1 (alone) | -198,618 (-123%) | -222,803 / -111,441 | -31,530 / -50,206 | 8,689 / 20,523 | 16,079 / 14,634 | 473 / 1054 | 11/14, 8/11, 7/12 | no / no / no |
| v0.2.2 (DK22 main) | MF2 (alone) | 74,687 (-82%) | -93,385 / -92,225 | -26,783 / -30,707 | 5,950 / 10,772 | 18,079 / 15,529 | 165 / 280 | 9/14, 7/11, 6/12 | no / no / no |
| v0.2.2 (DK22 main) | MF3 (alone) | -89,438 (-114%) | -239,545 / -103,232 | -41,929 / -39,659 | 11,983 / 16,561 | 35,774 / 12,119 | 1011 / 1011 | 10/14, 7/11, 10/12 | no / no / no |
| v0.3 (DK3 main) | MF1 (alone) | 460,151 (-48%) | -101,818 / -111,441 | -51,433 / -50,206 | 16,042 / 20,523 | 13,839 / 14,634 | 588 / 1054 | 10/14, 7/11, 6/12 | no / no / no |
| v0.3 (DK3 main) | MF2 (alone) | 210,720 (-49%) | -112,632 / -92,225 | -32,864 / -30,707 | 9,433 / 10,772 | 14,099 / 15,529 | 254 / 280 | 9/14, 6/11, 7/12 | no / no / no |
| v0.3 (DK3 main) | MF3 (alone) | 332,919 (-48%) | -115,728 / -103,232 | -37,207 / -39,659 | 15,138 / 16,561 | 10,899 / 12,119 | 1134 / 1011 | 9/14, 6/11, 8/12 | no / no / no |
| v0.4 ratchet-only | MF1 (alone) | 89,234 (-90%) | -97,032 / -111,441 | -33,340 / -50,206 | 11,055 / 20,523 | 16,079 / 14,634 | 734 / 1054 | 11/14, 8/11, 8/12 | no (smooth) / no (smooth) / no (smooth) |
| v0.4 ratchet-only | MF2 (alone) | 237,506 (-42%) | -95,808 / -92,225 | -26,596 / -30,707 | 8,327 / 10,772 | 13,269 / 15,529 | 255 / 280 | 9/14, 7/11, 5/12 | no / no / no |
| v0.4 ratchet-only | MF3 (alone) | 503,631 (-21%) | -113,282 / -103,232 | -55,780 / -39,659 | 17,416 / 16,561 | 33,439 / 12,119 | 1348 / 1011 | 6/14, 2/11, 6/12 | no / no / no |
| v0.4-ceiling (own target as ceiling) | MF1 (alone) | 83,415 (-91%) | -106,582 / -111,441 | -33,340 / -50,206 | 11,384 / 20,523 | 8,329 / 14,634 | 727 / 1054 | 11/14, 8/11, 8/12 | no (smooth) / no (smooth) / no (smooth) |
| v0.4-ceiling (own target as ceiling) | MF2 (alone) | 281,152 (-31%) | -83,578 / -92,225 | -26,596 / -30,707 | 8,237 / 10,772 | 13,269 / 15,529 | 224 / 280 | 10/14, 6/11, 7/12 | no / no / no |
| v0.4-ceiling (own target as ceiling) | MF3 (alone) | 400,477 (-37%) | -101,338 / -103,232 | -48,974 / -39,659 | 15,376 / 16,561 | 10,474 / 12,119 | 1284 / 1011 | 8/14, 3/11, 7/12 | no / no / no |
| v0.5 bank half, run half | MF1 (alone) | 89,129 (-90%) | -101,012 / -111,441 | -33,340 / -50,206 | 11,142 / 20,523 | 18,394 / 14,634 | 729 / 1054 | 11/14, 8/11, 8/12 | no (smooth) / no (smooth) / no (smooth) |
| v0.5 bank half, run half | MF2 (alone) | 263,941 (-36%) | -86,623 / -92,225 | -26,596 / -30,707 | 8,183 / 10,772 | 18,614 / 15,529 | 231 / 280 | 10/14, 7/11, 6/12 | no / no / no |
| v0.5 bank half, run half | MF3 (alone) | 469,827 (-26%) | -92,707 / -103,232 | -53,735 / -39,659 | 16,596 / 16,561 | 33,439 / 12,119 | 1263 / 1011 | 7/14, 3/11, 7/12 | no / no / no |
| v0.6 ratchet + ABORT | MF1 (alone) | 85,709 (-90%) | -94,717 / -111,441 | -33,340 / -50,206 | 11,042 / 20,523 | 16,079 / 14,634 | 734 / 1054 | 11/14, 8/11, 8/12 | no (smooth) / no (smooth) / no (smooth) |
| v0.6 ratchet + ABORT | MF2 (alone) | 234,166 (-43%) | -95,808 / -92,225 | -26,596 / -30,707 | 8,330 / 10,772 | 13,269 / 15,529 | 255 / 280 | 8/14, 7/11, 5/12 | no / no / no |
| v0.6 ratchet + ABORT | MF3 (alone) | 503,631 (-21%) | -113,282 / -103,232 | -55,780 / -39,659 | 17,416 / 16,561 | 33,439 / 12,119 | 1348 / 1011 | 6/14, 2/11, 6/12 | no / no / no |
| v0.7 bracket + near-target guard (pl70k50) | MF1 (alone) | 340,241 (-61%) | -90,967 / -111,441 | -41,917 / -50,206 | 16,054 / 20,523 | 12,034 / 14,634 | 621 / 1054 | 11/14, 5/11, 8/12 | no / no / no |
| v0.7 bracket + near-target guard (pl70k50) | MF2 (alone) | 236,523 (-42%) | -122,965 / -92,225 | -30,404 / -30,707 | 9,463 / 10,772 | 13,269 / 15,529 | 264 / 280 | 8/14, 5/11, 5/12 | no / no / no |
| v0.7 bracket + near-target guard (pl70k50) | MF3 (alone) | 476,015 (-25%) | -94,930 / -103,232 | -46,561 / -39,659 | 16,421 / 16,561 | 10,474 / 12,119 | 1221 / 1011 | 8/14, 5/11, 7/12 | no / no / no |
| v0.8 (scale out in thirds) | MF1 (alone) | 64,569 (-93%) | -104,602 / -111,441 | -33,130 / -50,206 | 11,006 / 20,523 | 22,369 / 14,634 | 679 / 1054 | 11/14, 8/11, 8/12 | no (smooth) / no (smooth) / no (smooth) |
| v0.8 (scale out in thirds) | MF2 (alone) | 228,681 (-44%) | -96,718 / -92,225 | -26,596 / -30,707 | 7,866 / 10,772 | 22,329 / 15,529 | 194 / 280 | 10/14, 7/11, 7/12 | no / no / no |
| v0.8 (scale out in thirds) | MF3 (alone) | 473,570 (-25%) | -104,337 / -103,232 | -47,555 / -39,659 | 15,854 / 16,561 | 34,834 / 12,119 | 970 / 1011 | 7/14, 5/11, 5/12 | no / no / no |
| v0.9 (volatility-sized give-back) | MF1 (alone) | 81,809 (-91%) | -143,428 / -111,441 | -36,221 / -50,206 | 13,763 / 20,523 | 19,409 / 14,634 | 892 / 1054 | 11/14, 8/11, 8/12 | no (smooth) / no (smooth) / no (smooth) |
| v0.9 (volatility-sized give-back) | MF2 (alone) | 316,749 (-23%) | -122,840 / -92,225 | -27,333 / -30,707 | 9,543 / 10,772 | 14,099 / 15,529 | 362 / 280 | 9/14, 5/11, 6/12 | no / no / no |
| v0.9 (volatility-sized give-back) | MF3 (alone) | 175,495 (-72%) | -204,906 / -103,232 | -57,266 / -39,659 | 16,203 / 16,561 | 37,509 / 12,119 | 1867 / 1011 | 8/14, 6/11, 8/12 | no / no / no |
| v0.10 (level-anchored stop) | MF1 (alone) | 114,851 (-87%) | -84,769 / -111,441 | -28,319 / -50,206 | 10,881 / 20,523 | 19,409 / 14,634 | 563 / 1054 | 12/14, 8/11, 8/12 | no (smooth) / no (smooth) / no (smooth) |
| v0.10 (level-anchored stop) | MF2 (alone) | 247,083 (-40%) | -88,777 / -92,225 | -26,596 / -30,707 | 8,186 / 10,772 | 13,269 / 15,529 | 203 / 280 | 10/14, 7/11, 6/12 | no / no / no |
| v0.10 (level-anchored stop) | MF3 (alone) | 569,028 (-10%) | -79,654 / -103,232 | -57,876 / -39,659 | 17,589 / 16,561 | 33,439 / 12,119 | 1067 / 1011 | 7/14, 5/11, 5/12 | no / no / no |
| v0.11 (trend day vs range day) | MF1 (alone) | 328,268 (-63%) | -115,176 / -111,441 | -47,153 / -50,206 | 16,374 / 20,523 | 14,469 / 14,634 | 577 / 1054 | 10/14, 5/11, 7/12 | no / no / no |
| v0.11 (trend day vs range day) | MF2 (alone) | 237,323 (-42%) | -114,191 / -92,225 | -31,714 / -30,707 | 9,862 / 10,772 | 14,099 / 15,529 | 242 / 280 | 7/14, 4/11, 4/12 | no / no / no |
| v0.11 (trend day vs range day) | MF3 (alone) | 672,362 (+6%) | -77,426 / -103,232 | -35,657 / -39,659 | 16,394 / 16,561 | 11,744 / 12,119 | 990 / 1011 | 5/14, 3/11, 6/12 | no / no / no |
| v0.12 (momentum roll-over) | MF1 (alone) | 96,445 (-89%) | -107,382 / -111,441 | -38,073 / -50,206 | 12,305 / 20,523 | 10,829 / 14,634 | 780 / 1054 | 11/14, 7/11, 8/12 | no / no / no |
| v0.12 (momentum roll-over) | MF2 (alone) | 100,295 (-76%) | -125,644 / -92,225 | -26,493 / -30,707 | 7,152 / 10,772 | 14,264 / 15,529 | 259 / 280 | 11/14, 6/11, 8/12 | no / no / no |
| v0.12 (momentum roll-over) | MF3 (alone) | 83,227 (-87%) | -156,560 / -103,232 | -44,272 / -39,659 | 14,900 / 16,561 | 10,474 / 12,119 | 1393 / 1011 | 10/14, 4/11, 5/12 | no / no / no |
| v0.13 (tape-led defence (Asia, London only)) | MF1 (alone) | 484,406 (-45%) | -109,591 / -111,441 | -47,153 / -50,206 | 17,343 / 20,523 | 14,469 / 14,634 | 534 / 1054 | 11/14, 4/11, 7/12 | no / no / no |
| v0.13 (tape-led defence (Asia, London only)) | MF2 (alone) | 287,062 (-30%) | -116,499 / -92,225 | -31,714 / -30,707 | 10,261 / 10,772 | 14,264 / 15,529 | 213 / 280 | 7/14, 6/11, 6/12 | no / no / no |
| v0.13 (tape-led defence (Asia, London only)) | MF3 (alone) | 648,634 (+2%) | -89,611 / -103,232 | -36,171 / -39,659 | 16,394 / 16,561 | 10,919 / 12,119 | 897 / 1011 | 6/14, 2/11, 9/12 | no / no / no |
| v0.14 (time of session) | MF1 (alone) | 64,859 (-93%) | -100,574 / -111,441 | -38,857 / -50,206 | 11,657 / 20,523 | 16,079 / 14,634 | 728 / 1054 | 10/14, 7/11, 8/12 | no / no / no |
| v0.14 (time of session) | MF2 (alone) | 274,267 (-33%) | -80,671 / -92,225 | -26,596 / -30,707 | 8,647 / 10,772 | 13,269 / 15,529 | 246 / 280 | 9/14, 7/11, 6/12 | no / no / no |
| v0.14 (time of session) | MF3 (alone) | 568,662 (-10%) | -99,482 / -103,232 | -50,005 / -39,659 | 16,283 / 16,561 | 12,569 / 12,119 | 1260 / 1011 | 8/14, 3/11, 6/12 | no / no / no |
| v0.15 (per-book winner profile) | MF1 (alone) | 63,994 (-93%) | -106,552 / -111,441 | -32,085 / -50,206 | 10,887 / 20,523 | 20,799 / 14,634 | 717 / 1054 | 11/14, 8/11, 8/12 | no (smooth) / no (smooth) / no (smooth) |
| v0.15 (per-book winner profile) | MF2 (alone) | 244,912 (-40%) | -84,328 / -92,225 | -26,596 / -30,707 | 8,078 / 10,772 | 20,704 / 15,529 | 223 / 280 | 10/14, 7/11, 6/12 | no / no / no |
| v0.15 (per-book winner profile) | MF3 (alone) | 445,539 (-30%) | -101,907 / -103,232 | -52,309 / -39,659 | 15,744 / 16,561 | 33,439 / 12,119 | 1009 / 1011 | 7/14, 3/11, 6/12 | no / no / no |
| A1 volatility stop at entry (2 x s5, same lots-risk, own target; compare in $ and DD, lots differ); post-result change 22 | MF1 (alone) | 615,182 (-30%) | -153,602 / -111,441 | -82,557 / -50,206 | 27,474 / 20,523 | 47,635 / 14,634 | 641 / 1054 | 2/14, 1/11, 3/12 | no / no / no |
| A1 volatility stop at entry (2 x s5, same lots-risk, own target; compare in $ and DD, lots differ); post-result change 22 | MF2 (alone) | -16,626 (-104%) | -465,323 / -92,225 | -43,961 / -30,707 | 21,736 / 10,772 | 32,237 / 15,529 | 284 / 280 | 0/14, 0/11, 1/12 | no / no / no |
| A1 volatility stop at entry (2 x s5, same lots-risk, own target; compare in $ and DD, lots differ); post-result change 22 | MF3 (alone) | -423,328 (-167%) | -893,802 / -103,232 | -119,562 / -39,659 | 32,178 / 16,561 | 35,222 / 12,119 | 1383 / 1011 | 0/14, 0/11, 1/12 | no / no / no |
| A2 structure stop at entry (capped at own stop, own lots); post-result change 23 | MF1 (alone) | 375,912 (-57%) | -99,823 / -111,441 | -45,034 / -50,206 | 16,525 / 20,523 | 13,439 / 14,634 | 685 / 1054 | 10/14, 7/11, 9/12 | no / no / no |
| A2 structure stop at entry (capped at own stop, own lots); post-result change 23 | MF2 (alone) | 205,617 (-50%) | -80,993 / -92,225 | -20,509 / -30,707 | 7,926 / 10,772 | 14,264 / 15,529 | 225 / 280 | 9/14, 6/11, 8/12 | no / no / no |
| A2 structure stop at entry (capped at own stop, own lots); post-result change 23 | MF3 (alone) | 140,259 (-78%) | -151,593 / -103,232 | -62,377 / -39,659 | 14,807 / 16,561 | 10,919 / 12,119 | 1275 / 1011 | 8/14, 5/11, 7/12 | no / no / no |
| A3 chandelier trail (3 x ATR5, no target); post-result change 24 | MF1 (alone) | 162,220 (-82%) | -134,081 / -111,441 | -50,591 / -50,206 | 13,031 / 20,523 | 18,549 / 14,634 | 767 / 1054 | 11/14, 8/11, 7/12 | no / no / no |
| A3 chandelier trail (3 x ATR5, no target); post-result change 24 | MF2 (alone) | 321,678 (-21%) | -106,879 / -92,225 | -27,939 / -30,707 | 11,140 / 10,772 | 18,269 / 15,529 | 353 / 280 | 7/14, 5/11, 7/12 | no / no / no |
| A3 chandelier trail (3 x ATR5, no target); post-result change 24 | MF3 (alone) | 556,825 (-12%) | -196,738 / -103,232 | -66,213 / -39,659 | 22,829 / 16,561 | 33,789 / 12,119 | 1573 / 1011 | 5/14, 4/11, 6/12 | no / no / no |
| A4 EMA21 trail once up 1 unit (no target); post-result change 25 | MF1 (alone) | -98,149 (-111%) | -127,296 / -111,441 | -30,075 / -50,206 | 9,648 / 20,523 | 22,369 / 14,634 | 888 / 1054 | 11/14, 7/11, 8/12 | no / no / no |
| A4 EMA21 trail once up 1 unit (no target); post-result change 25 | MF2 (alone) | 135,183 (-67%) | -116,778 / -92,225 | -28,929 / -30,707 | 8,922 / 10,772 | 22,124 / 15,529 | 309 / 280 | 9/14, 6/11, 6/12 | no / no / no |
| A4 EMA21 trail once up 1 unit (no target); post-result change 25 | MF3 (alone) | 23,599 (-96%) | -146,750 / -103,232 | -48,198 / -39,659 | 15,031 / 16,561 | 33,439 / 12,119 | 1579 / 1011 | 8/14, 7/11, 5/12 | no / no / no |
| A5 parabolic-SAR trail (no target); post-result change 26 | MF1 (alone) | 19,187 (-98%) | -101,508 / -111,441 | -43,970 / -50,206 | 11,396 / 20,523 | 17,324 / 14,634 | 939 / 1054 | 11/14, 7/11, 9/12 | no / no / no |
| A5 parabolic-SAR trail (no target); post-result change 26 | MF2 (alone) | -20,617 (-105%) | -179,317 / -92,225 | -23,918 / -30,707 | 7,079 / 10,772 | 17,934 / 15,529 | 318 / 280 | 7/14, 7/11, 6/12 | no / no / no |
| A5 parabolic-SAR trail (no target); post-result change 26 | MF3 (alone) | -253,121 (-140%) | -395,930 / -103,232 | -54,137 / -39,659 | 14,257 / 16,561 | 33,439 / 12,119 | 1975 / 1011 | 8/14, 6/11, 7/12 | no / no / no |
| B1 R-multiple ladder (thirds at 1R/2R, ratchet runner); post-result change 27 | MF1 (alone) | 58,009 (-93%) | -108,282 / -111,441 | -33,130 / -50,206 | 10,997 / 20,523 | 22,369 / 14,634 | 680 / 1054 | 11/14, 8/11, 8/12 | no (smooth) / no (smooth) / no (smooth) |
| B1 R-multiple ladder (thirds at 1R/2R, ratchet runner); post-result change 27 | MF2 (alone) | 266,906 (-35%) | -84,788 / -92,225 | -26,596 / -30,707 | 8,196 / 10,772 | 18,694 / 15,529 | 229 / 280 | 10/14, 7/11, 6/12 | no / no / no |
| B1 R-multiple ladder (thirds at 1R/2R, ratchet runner); post-result change 27 | MF3 (alone) | 464,085 (-27%) | -92,867 / -103,232 | -53,355 / -39,659 | 16,483 / 16,561 | 39,044 / 12,119 | 1258 / 1011 | 6/14, 2/11, 5/12 | no / no / no |
| B2 exhaustion take (RSI14 80/20 turn, half); post-result change 28 | MF1 (alone) | 27,957 (-97%) | -108,411 / -111,441 | -33,340 / -50,206 | 10,789 / 20,523 | 16,079 / 14,634 | 725 / 1054 | 11/14, 8/11, 8/12 | no (smooth) / no (smooth) / no (smooth) |
| B2 exhaustion take (RSI14 80/20 turn, half); post-result change 28 | MF2 (alone) | 207,658 (-49%) | -97,244 / -92,225 | -26,596 / -30,707 | 7,607 / 10,772 | 13,269 / 15,529 | 275 / 280 | 10/14, 8/11, 6/12 | no / no / no |
| B2 exhaustion take (RSI14 80/20 turn, half); post-result change 28 | MF3 (alone) | 397,395 (-37%) | -110,456 / -103,232 | -54,860 / -39,659 | 16,931 / 16,561 | 33,439 / 12,119 | 1382 / 1011 | 7/14, 4/11, 8/12 | no / no / no |
| B3 VWAP-band take (+/-2 sd, half); post-result change 29 | MF1 (alone) | 20,291 (-98%) | -111,913 / -111,441 | -35,384 / -50,206 | 10,570 / 20,523 | 29,179 / 14,634 | 772 / 1054 | 11/14, 7/11, 8/12 | no / no / no |
| B3 VWAP-band take (+/-2 sd, half); post-result change 29 | MF2 (alone) | 185,889 (-55%) | -97,969 / -92,225 | -25,559 / -30,707 | 6,562 / 10,772 | 22,229 / 15,529 | 300 / 280 | 12/14, 8/11, 8/12 | no (smooth) / no (smooth) / no (smooth) |
| B3 VWAP-band take (+/-2 sd, half); post-result change 29 | MF3 (alone) | 214,415 (-66%) | -102,522 / -103,232 | -51,485 / -39,659 | 14,854 / 16,561 | 33,439 / 12,119 | 1563 / 1011 | 8/14, 8/11, 7/12 | no / no / no |
| C1 halve-and-hold (cut half at -50% of stop); post-result change 30 | MF1 (alone) | 350,073 (-60%) | -99,403 / -111,441 | -36,433 / -50,206 | 14,022 / 20,523 | 13,474 / 14,634 | 641 / 1054 | 11/14, 7/11, 8/12 | no / no / no |
| C1 halve-and-hold (cut half at -50% of stop); post-result change 30 | MF2 (alone) | 256,672 (-37%) | -86,390 / -92,225 | -24,349 / -30,707 | 8,901 / 10,772 | 13,254 / 15,529 | 252 / 280 | 7/14, 3/11, 8/12 | no / no / no |
| C1 halve-and-hold (cut half at -50% of stop); post-result change 30 | MF3 (alone) | 427,065 (-33%) | -72,399 / -103,232 | -28,446 / -39,659 | 13,518 / 16,561 | 10,309 / 12,119 | 1149 / 1011 | 10/14, 5/11, 9/12 | no / no / no |
| C2 adverse-speed cut (1 unit in 60 s); post-result change 31 | MF1 (alone) | 473,937 (-46%) | -119,321 / -111,441 | -42,954 / -50,206 | 17,581 / 20,523 | 14,469 / 14,634 | 519 / 1054 | 11/14, 4/11, 7/12 | no / no / no |
| C2 adverse-speed cut (1 unit in 60 s); post-result change 31 | MF2 (alone) | 324,088 (-21%) | -97,616 / -92,225 | -28,024 / -30,707 | 9,955 / 10,772 | 14,264 / 15,529 | 209 / 280 | 7/14, 6/11, 7/12 | no / no / no |
| C2 adverse-speed cut (1 unit in 60 s); post-result change 31 | MF3 (alone) | 423,171 (-33%) | -99,171 / -103,232 | -40,869 / -39,659 | 15,414 / 16,561 | 10,889 / 12,119 | 810 / 1011 | 7/14, 4/11, 9/12 | no / no / no |
| D1 pyramid into a winner (+1R add half once, stop to entry, ratchet) | MF1 (alone) | 105,705 (-88%) | -96,940 / -111,441 | -34,113 / -50,206 | 11,570 / 20,523 | 21,739 / 14,634 | 778 / 1054 | 11/14, 8/11, 8/12 | no (smooth) / no (smooth) / no (smooth) |
| D1 pyramid into a winner (+1R add half once, stop to entry, ratchet) | MF2 (alone) | 207,784 (-49%) | -113,453 / -92,225 | -26,596 / -30,707 | 8,703 / 10,772 | 18,889 / 15,529 | 263 / 280 | 7/14, 7/11, 5/12 | no / no / no |
| v0.16 (the screens set the leash; post-result change 19) | MF1 (alone) | 110,447 (-87%) | -90,163 / -111,441 | -31,895 / -50,206 | 10,956 / 20,523 | 19,069 / 14,634 | 726 / 1054 | 11/14, 8/11, 8/12 | no (smooth) / no (smooth) / no (smooth) |
| v0.16 (the screens set the leash; post-result change 19) | MF2 (alone) | 238,306 (-42%) | -102,260 / -92,225 | -26,596 / -30,707 | 8,442 / 10,772 | 13,269 / 15,529 | 253 / 280 | 9/14, 7/11, 5/12 | no / no / no |
| v0.16 (the screens set the leash; post-result change 19) | MF3 (alone) | 464,001 (-27%) | -115,824 / -103,232 | -55,780 / -39,659 | 17,344 / 16,561 | 33,439 / 12,119 | 1348 / 1011 | 7/14, 2/11, 6/12 | no / no / no |
| v0.17 (the screens choose the day; post-result change 20) | MF1 (alone) | 436,731 (-51%) | -91,980 / -111,441 | -39,472 / -50,206 | 16,375 / 20,523 | 14,469 / 14,634 | 550 / 1054 | 11/14, 4/11, 7/12 | no / no / no |
| v0.17 (the screens choose the day; post-result change 20) | MF2 (alone) | 260,219 (-36%) | -117,932 / -92,225 | -31,714 / -30,707 | 9,848 / 10,772 | 14,264 / 15,529 | 219 / 280 | 8/14, 5/11, 6/12 | no / no / no |
| v0.17 (the screens choose the day; post-result change 20) | MF3 (alone) | 572,604 (-10%) | -80,255 / -103,232 | -37,442 / -39,659 | 16,397 / 16,561 | 10,919 / 12,119 | 938 / 1011 | 6/14, 4/11, 6/12 | no / no / no |
| v0.18 (slow divergence at the highs; post-result change 21) | MF1 (alone) | 399,945 (-55%) | -112,861 / -111,441 | -47,153 / -50,206 | 16,519 / 20,523 | 14,469 / 14,634 | 566 / 1054 | 11/14, 5/11, 7/12 | no / no / no |
| v0.18 (slow divergence at the highs; post-result change 21) | MF2 (alone) | 275,048 (-33%) | -132,054 / -92,225 | -31,714 / -30,707 | 10,246 / 10,772 | 14,264 / 15,529 | 216 / 280 | 7/14, 6/11, 5/12 | no / no / no |
| v0.18 (slow divergence at the highs; post-result change 21) | MF3 (alone) | 575,574 (-9%) | -88,154 / -103,232 | -36,171 / -39,659 | 16,195 / 16,561 | 10,919 / 12,119 | 925 / 1011 | 7/14, 4/11, 8/12 | no / no / no |
| best single landscape code per book (MF1 tr100, MF2 so0, MF3 x7) | MF1 (in mix) | 848,019 (-5%) | -79,568 / -67,941 | -39,838 / -37,409 | 18,453 / 18,895 | 9,229 / 14,634 | 990 / 1054 | 6/14, 4/11, 4/12 | no / no / no |
| best single landscape code per book (MF1 tr100, MF2 so0, MF3 x7) | MF2 (in mix) | 858,715 (-4%) | -71,310 / -67,941 | -37,409 / -37,409 | 19,562 / 18,895 | 19,244 / 15,529 | 286 / 280 | 6/14, 4/11, 8/12 | no / no / no |
| best single landscape code per book (MF1 tr100, MF2 so0, MF3 x7) | MF3 (in mix) | 992,929 (+11%) | -65,426 / -67,941 | -36,778 / -37,409 | 20,533 / 18,895 | 11,440 / 12,119 | 840 / 1011 | 7/14, 4/11, 7/12 | no / no / no |

# NY AM: window 202410-202610 (24 months)

## NY AM: SESSION MIX

| design | books in the mix / not complete | income managed (vs bracket) | max DD managed / bracket | worst week managed / bracket | weekly st.dev. managed / bracket | largest single give-back $ managed / bracket | trades giving back > 50% of a peak >= $500, managed / bracket | smoother quarters all, up, down | floors 10 / 20 / 30% |
|---|---|---|---|---|---|---|---|---|---|
| v0.2.2 (DK22 main) | MF1, MF2, MF4, MF5 | 1,683,301 (-41%) | -130,615 / -163,622 | -64,328 / -110,130 | 37,994 / 54,746 | 29,234 / 29,179 | 3019 / 2433 | 4/9, 3/7, 4/7 | no / no / no |
| v0.3 (DK3 main) | MF1, MF2, MF4, MF5 | 2,177,072 (-24%) | -166,714 / -163,622 | -88,687 / -110,130 | 44,961 / 54,746 | 27,254 / 29,179 | 3039 / 2433 | 6/9, 2/7, 5/7 | no / no / no |
| v0.4 ratchet-only | MF1, MF2, MF4, MF5 | 1,627,105 (-43%) | -173,260 / -163,622 | -86,466 / -110,130 | 41,983 / 54,746 | 98,349 / 29,179 | 4094 / 2433 | 4/9, 2/7, 3/7 | no / no / no |
| v0.4-ceiling (own target as ceiling) | MF1, MF2, MF4, MF5 | 1,943,713 (-32%) | -151,921 / -163,622 | -126,600 / -110,130 | 48,377 / 54,746 | 23,004 / 29,179 | 3205 / 2433 | 3/9, 2/7, 3/7 | no / no / no |
| v0.5 bank half, run half | MF1, MF2, MF4, MF5 | 1,547,570 (-46%) | -185,105 / -163,622 | -88,521 / -110,130 | 41,112 / 54,746 | 139,489 / 29,179 | 3937 / 2433 | 5/9, 2/7, 3/7 | no / no / no |
| v0.6 ratchet + ABORT | MF1, MF2, MF4, MF5 | 1,620,381 (-43%) | -173,260 / -163,622 | -86,466 / -110,130 | 41,929 / 54,746 | 98,349 / 29,179 | 4095 / 2433 | 4/9, 2/7, 3/7 | no / no / no |
| v0.7 bracket + near-target guard (pl70k50) | MF1, MF2, MF4, MF5 | 2,297,634 (-19%) | -354,064 / -163,622 | -112,604 / -110,130 | 52,243 / 54,746 | 26,679 / 29,179 | 2980 / 2433 | 5/9, 4/7, 4/7 | no / no / no |
| v0.8 (scale out in thirds) | MF1, MF2, MF4, MF5 | 1,159,629 (-59%) | -276,205 / -163,622 | -99,534 / -110,130 | 43,081 / 54,746 | 155,774 / 29,179 | 4268 / 2433 | 4/9, 2/7, 3/7 | no / no / no |
| v0.9 (volatility-sized give-back) | MF1, MF2, MF4, MF5 | 1,107,316 (-61%) | -271,378 / -163,622 | -112,242 / -110,130 | 52,446 / 54,746 | 39,769 / 29,179 | 4476 / 2433 | 3/9, 1/7, 4/7 | no / no / no |
| v0.10 (level-anchored stop) | MF1, MF2, MF4, MF5 | 2,193,432 (-23%) | -195,183 / -163,622 | -110,183 / -110,130 | 46,496 / 54,746 | 24,649 / 29,179 | 2753 / 2433 | 4/9, 2/7, 6/7 | no / no / no |
| v0.11 (trend day vs range day) | MF1, MF2, MF4, MF5 | 2,033,181 (-29%) | -192,849 / -163,622 | -131,551 / -110,130 | 48,594 / 54,746 | 41,089 / 29,179 | 2721 / 2433 | 3/9, 2/7, 4/7 | no / no / no |
| v0.12 (momentum roll-over) | MF1, MF2, MF4, MF5 | 2,291,645 (-20%) | -185,033 / -163,622 | -99,245 / -110,130 | 45,883 / 54,746 | 25,054 / 29,179 | 3141 / 2433 | 4/9, 3/7, 5/7 | no / no / no |
| v0.13 (tape-led defence (Asia, London only)) | none complete | not run yet |||||||| 
| v0.14 (time of session) | MF1, MF2, MF4, MF5 | 1,867,105 (-34%) | -195,150 / -163,622 | -74,634 / -110,130 | 43,012 / 54,746 | 98,349 / 29,179 | 3211 / 2433 | 5/9, 3/7, 4/7 | no / no / no |
| v0.15 (per-book winner profile) | MF1, MF2, MF4, MF5 | 1,518,670 (-47%) | -187,260 / -163,622 | -87,151 / -110,130 | 41,373 / 54,746 | 140,834 / 29,179 | 3875 / 2433 | 5/9, 2/7, 3/7 | no / no / no |
| A1 volatility stop at entry (2 x s5, same lots-risk, own target; compare in $ and DD, lots differ); post-result change 22 | MF1, MF2, MF4, MF5 | 1,306,672 (-54%) | -703,075 / -163,622 | -204,106 / -110,130 | 87,177 / 54,746 | 101,357 / 29,179 | 3203 / 2433 | 0/9, 0/7, 1/7 | no / no / no |
| A2 structure stop at entry (capped at own stop, own lots); post-result change 23 | MF1, MF2, MF4, MF5 | 1,174,378 (-59%) | -389,332 / -163,622 | -92,049 / -110,130 | 44,255 / 54,746 | 28,454 / 29,179 | 3476 / 2433 | 5/9, 2/7, 4/7 | no / no / no |
| A3 chandelier trail (3 x ATR5, no target); post-result change 24 | MF1, MF2, MF5 / missing MF4 | 1,726,112 (-39%) | -237,379 / -163,622 | -102,946 / -110,130 | 53,765 / 54,746 | 71,104 / 29,179 | 2261 / 1884 | 2/9, 1/7, 3/7 | no / no / no |
| A4 EMA21 trail once up 1 unit (no target); post-result change 25 | MF1, MF2, MF4, MF5 | 1,339,797 (-53%) | -184,190 / -163,622 | -106,188 / -110,130 | 43,308 / 54,746 | 84,529 / 29,179 | 3858 / 2433 | 6/9, 3/7, 5/7 | no / no / no |
| A5 parabolic-SAR trail (no target); post-result change 26 | MF1, MF2, MF4, MF5 | 800,804 (-72%) | -298,647 / -163,622 | -142,089 / -110,130 | 45,886 / 54,746 | 53,929 / 29,179 | 4862 / 2433 | 3/9, 1/7, 2/7 | no / no / no |
| B1 R-multiple ladder (thirds at 1R/2R, ratchet runner); post-result change 27 | MF1, MF2, MF4, MF5 | 1,588,204 (-44%) | -191,585 / -163,622 | -85,111 / -110,130 | 41,108 / 54,746 | 148,494 / 29,179 | 3745 / 2433 | 5/9, 2/7, 4/7 | no / no / no |
| B2 exhaustion take (RSI14 80/20 turn, half); post-result change 28 | MF1, MF2, MF4, MF5 | 1,732,145 (-39%) | -142,198 / -163,622 | -86,720 / -110,130 | 42,170 / 54,746 | 115,539 / 29,179 | 4102 / 2433 | 4/9, 2/7, 3/7 | no / no / no |
| B3 VWAP-band take (+/-2 sd, half); post-result change 29 | MF1, MF2, MF4, MF5 | 1,422,514 (-50%) | -176,619 / -163,622 | -105,109 / -110,130 | 40,364 / 54,746 | 120,479 / 29,179 | 4296 / 2433 | 5/9, 3/7, 5/7 | no / no / no |
| C1 halve-and-hold (cut half at -50% of stop); post-result change 30 | MF1, MF2, MF4, MF5 | 2,270,628 (-20%) | -122,414 / -163,622 | -93,058 / -110,130 | 46,927 / 54,746 | 25,334 / 29,179 | 3009 / 2433 | 4/9, 2/7, 5/7 | no / no / no |
| C2 adverse-speed cut (1 unit in 60 s); post-result change 31 | MF1, MF2, MF4, MF5 | 2,320,164 (-19%) | -124,085 / -163,622 | -82,545 / -110,130 | 44,551 / 54,746 | 28,674 / 29,179 | 1919 / 2433 | 4/9, 2/7, 5/7 | no / no / no |
| D1 pyramid into a winner (+1R add half once, stop to entry, ratchet) | MF1, MF2, MF4, MF5 | 1,675,667 (-41%) | -164,629 / -163,622 | -87,230 / -110,130 | 43,861 / 54,746 | 147,584 / 29,179 | 4307 / 2433 | 4/9, 2/7, 3/7 | no / no / no |
| D2 scale-in entry (half first, add half if up 0.5 unit in median time) | none complete | not run yet |||||||| 
| E1 continuation re-entry after a ratchet stop-out in profit | none complete | not run yet |||||||| 
| E2 no same-direction re-entry 15 min after a full stop | none complete | not run yet |||||||| 
| F1 calendar-aware (ratchet 2 min before top-tier release, no entries -5/+5 min) | none complete | not run yet |||||||| 
| F2 volatility regime (high -> no target + ratchet; low -> bracket) | none complete | not run yet |||||||| 
| F3 day-of-week / opex / month-end (table first, one design only if it shows something) | none complete | not run yet |||||||| 
| G1 DAY PROFIT RATCHET (never give back half the session peak above 1.0x median winning day) | none complete | not run yet |||||||| 
| G2 same-direction crowd (3+ books in profit: bank the oldest, ratchet the rest) | none complete | not run yet |||||||| 
| G3 opposite books may not add | none complete | not run yet |||||||| 
| G4 loss-streak brake (after 3 full stops, half lots) | none complete | not run yet |||||||| 
| v0.16 (the screens set the leash; post-result change 19) | MF1, MF2, MF4, MF5 | 1,524,426 (-46%) | -178,495 / -163,622 | -76,117 / -110,130 | 42,580 / 54,746 | 104,744 / 29,179 | 4074 / 2433 | 5/9, 2/7, 4/7 | no / no / no |
| v0.17 (the screens choose the day; post-result change 20) | MF1, MF2, MF4, MF5 | 2,757,760 (-3%) | -143,263 / -163,622 | -108,931 / -110,130 | 53,978 / 54,746 | 28,674 / 29,179 | 2311 / 2433 | 4/9, 3/7, 2/7 | no / no / no |
| v0.18 (slow divergence at the highs; post-result change 21) | MF1, MF2, MF4, MF5 | 2,743,066 (-4%) | -138,313 / -163,622 | -110,871 / -110,130 | 53,227 / 54,746 | 27,824 / 29,179 | 2309 / 2433 | 2/9, 2/7, 0/7 | no / no / no |
| v0.16b (screens set the leash + breadth; post-result change 32; rule LP) | none complete | not run yet |||||||| 
| v0.18b (slow divergence + breadth; post-result change 33; rule DB) | none complete | not run yet |||||||| 
| v0.16b PRE (NY 2023-09..2024-09 pre-window, separate row; only if built) | none complete (MF2 not complete) | not run yet |||||||| 
| v0.19 (trend-day read; post-result change 34; rule TD) | none complete | not run yet |||||||| 
| v0.20 (confirmation at entry; post-result change 35) | none complete | not run yet |||||||| 
| v0.19 PRE (NY 2023-04..2024-09, separate row; only if built) | none complete | not run yet |||||||| 
| v0.20 PRE (NY 2023-04..2024-09, separate row; only if built) | none complete | not run yet |||||||| 
| best single landscape code per book (MF1 g75a30, MF2 tr50, MF4 g67a70, MF5 x7) | MF1, MF2, MF4, MF5 | 2,634,979 (-7%) | -160,142 / -163,622 | -107,874 / -110,130 | 46,092 / 54,746 | 18,624 / 29,179 | 2485 / 2433 | 5/9, 4/7, 4/7 | no / no / no |

## NY AM: PER BOOK

| design | book (row type) | income managed (vs bracket) | max DD managed / bracket | worst week managed / bracket | weekly st.dev. managed / bracket | largest single give-back $ managed / bracket | trades giving back > 50% of a peak >= $500, managed / bracket | smoother quarters all, up, down | floors 10 / 20 / 30% |
|---|---|---|---|---|---|---|---|---|---|
| v0.2.2 (DK22 main) | MF1 (alone) | 622,071 (-51%) | -113,982 / -158,282 | -46,763 / -81,412 | 26,565 / 38,170 | 26,764 / 29,179 | 779 / 543 | 7/9, 5/7, 5/7 | no (smooth) / no (smooth) / no (smooth) |
| v0.2.2 (DK22 main) | MF2 (alone) | 6,145 (-96%) | -177,004 / -263,422 | -60,375 / -59,825 | 17,091 / 23,724 | 25,944 / 15,369 | 713 / 629 | 6/9, 5/7, 5/7 | no (smooth) / no (smooth) / no (smooth) |
| v0.2.2 (DK22 main) | MF4 (alone) | 242,885 (-44%) | -145,799 / -199,315 | -89,332 / -73,124 | 24,565 / 28,083 | 29,234 / 16,454 | 843 / 549 | 5/9, 4/7, 4/7 | no / no / no |
| v0.2.2 (DK22 main) | MF5 (alone) | 45,191 (-82%) | -84,752 / -103,673 | -21,271 / -50,861 | 8,705 / 13,987 | 12,960 / 8,125 | 684 / 712 | 6/9, 3/7, 4/7 | no / no / no |
| v0.3 (DK3 main) | MF1 (alone) | 758,672 (-40%) | -136,263 / -158,282 | -64,062 / -81,412 | 28,463 / 38,170 | 27,254 / 29,179 | 640 / 543 | 5/9, 5/7, 3/7 | no / no / no |
| v0.3 (DK3 main) | MF2 (alone) | 6,153 (-96%) | -252,359 / -263,422 | -49,914 / -59,825 | 21,275 / 23,724 | 14,354 / 15,369 | 745 / 629 | 4/9, 3/7, 3/7 | no / no / no |
| v0.3 (DK3 main) | MF4 (alone) | 204,524 (-53%) | -202,867 / -199,315 | -62,974 / -73,124 | 24,182 / 28,083 | 14,544 / 16,454 | 814 / 549 | 5/9, 2/7, 6/7 | no / no / no |
| v0.3 (DK3 main) | MF5 (alone) | 166,326 (-35%) | -91,139 / -103,673 | -34,616 / -50,861 | 11,744 / 13,987 | 7,125 / 8,125 | 840 / 712 | 7/9, 3/7, 4/7 | no / no / no |
| v0.4 ratchet-only | MF1 (alone) | 864,251 (-32%) | -178,982 / -158,282 | -68,385 / -81,412 | 32,504 / 38,170 | 98,349 / 29,179 | 638 / 543 | 4/9, 4/7, 2/7 | no / no / no |
| v0.4 ratchet-only | MF2 (alone) | -301,186 (-277%) | -353,806 / -263,422 | -70,723 / -59,825 | 22,839 / 23,724 | 42,274 / 15,369 | 1075 / 629 | 1/9, 1/7, 2/7 | no / no / no |
| v0.4 ratchet-only | MF4 (alone) | 253,380 (-41%) | -171,492 / -199,315 | -61,995 / -73,124 | 29,638 / 28,083 | 39,134 / 16,454 | 1227 / 549 | 2/9, 1/7, 4/7 | no / no / no |
| v0.4 ratchet-only | MF5 (alone) | 204,975 (-20%) | -140,141 / -103,673 | -43,523 / -50,861 | 12,234 / 13,987 | 20,385 / 8,125 | 1154 / 712 | 4/9, 3/7, 4/7 | no / no / no |
| v0.4-ceiling (own target as ceiling) | MF1 (alone) | 971,599 (-23%) | -164,535 / -158,282 | -68,385 / -81,412 | 35,963 / 38,170 | 23,004 / 29,179 | 663 / 543 | 5/9, 4/7, 3/7 | no / no / no |
| v0.4-ceiling (own target as ceiling) | MF2 (alone) | -118,782 (-170%) | -251,555 / -263,422 | -56,195 / -59,825 | 21,510 / 23,724 | 14,339 / 15,369 | 945 / 629 | 3/9, 3/7, 3/7 | no / no / no |
| v0.4-ceiling (own target as ceiling) | MF4 (alone) | 295,470 (-32%) | -200,157 / -199,315 | -70,645 / -73,124 | 27,271 / 28,083 | 14,544 / 16,454 | 570 / 549 | 4/9, 1/7, 3/7 | no / no / no |
| v0.4-ceiling (own target as ceiling) | MF5 (alone) | 218,871 (-15%) | -143,969 / -103,673 | -41,523 / -50,861 | 11,972 / 13,987 | 7,030 / 8,125 | 1027 / 712 | 8/9, 3/7, 5/7 | no / no / no |
| v0.5 bank half, run half | MF1 (alone) | 768,319 (-39%) | -169,627 / -158,282 | -68,385 / -81,412 | 31,186 / 38,170 | 139,489 / 29,179 | 616 / 543 | 4/9, 4/7, 2/7 | no / no / no |
| v0.5 bank half, run half | MF2 (alone) | -321,214 (-289%) | -343,624 / -263,422 | -68,033 / -59,825 | 21,373 / 23,724 | 52,554 / 15,369 | 965 / 629 | 2/9, 3/7, 2/7 | no / no / no |
| v0.5 bank half, run half | MF4 (alone) | 291,816 (-33%) | -157,740 / -199,315 | -54,481 / -73,124 | 25,793 / 28,083 | 64,734 / 16,454 | 1325 / 549 | 4/9, 2/7, 3/7 | no / no / no |
| v0.5 bank half, run half | MF5 (alone) | 199,841 (-22%) | -132,406 / -103,673 | -43,523 / -50,861 | 11,445 / 13,987 | 32,755 / 8,125 | 1031 / 712 | 5/9, 3/7, 4/7 | no / no / no |
| v0.6 ratchet + ABORT | MF1 (alone) | 850,757 (-33%) | -178,982 / -158,282 | -68,385 / -81,412 | 32,671 / 38,170 | 98,349 / 29,179 | 639 / 543 | 4/9, 4/7, 2/7 | no / no / no |
| v0.6 ratchet + ABORT | MF2 (alone) | -301,186 (-277%) | -353,806 / -263,422 | -70,723 / -59,825 | 22,839 / 23,724 | 42,274 / 15,369 | 1075 / 629 | 1/9, 1/7, 2/7 | no / no / no |
| v0.6 ratchet + ABORT | MF4 (alone) | 253,380 (-41%) | -171,492 / -199,315 | -61,995 / -73,124 | 29,638 / 28,083 | 39,134 / 16,454 | 1227 / 549 | 2/9, 1/7, 4/7 | no / no / no |
| v0.6 ratchet + ABORT | MF5 (alone) | 204,975 (-20%) | -140,141 / -103,673 | -43,523 / -50,861 | 12,234 / 13,987 | 20,385 / 8,125 | 1154 / 712 | 4/9, 3/7, 4/7 | no / no / no |
| v0.7 bracket + near-target guard (pl70k50) | MF1 (alone) | 759,841 (-40%) | -204,279 / -158,282 | -63,486 / -81,412 | 35,771 / 38,170 | 26,679 / 29,179 | 579 / 543 | 4/9, 2/7, 2/7 | no / no / no |
| v0.7 bracket + near-target guard (pl70k50) | MF2 (alone) | 85,197 (-50%) | -287,371 / -263,422 | -63,777 / -59,825 | 22,480 / 23,724 | 14,354 / 15,369 | 741 / 629 | 3/9, 4/7, 3/7 | no / no / no |
| v0.7 bracket + near-target guard (pl70k50) | MF4 (alone) | 408,239 (-6%) | -218,081 / -199,315 | -64,591 / -73,124 | 27,773 / 28,083 | 14,544 / 16,454 | 827 / 549 | 3/9, 0/7, 4/7 | no / no / no |
| v0.7 bracket + near-target guard (pl70k50) | MF5 (alone) | 297,756 (+16%) | -102,212 / -103,673 | -47,174 / -50,861 | 12,622 / 13,987 | 7,145 / 8,125 | 833 / 712 | 5/9, 2/7, 4/7 | no / no / no |
| v0.8 (scale out in thirds) | MF1 (alone) | 481,900 (-62%) | -138,951 / -158,282 | -62,415 / -81,412 | 31,620 / 38,170 | 155,774 / 29,179 | 477 / 543 | 3/9, 4/7, 1/7 | no / no / no |
| v0.8 (scale out in thirds) | MF2 (alone) | -380,085 (-324%) | -396,662 / -263,422 | -48,308 / -59,825 | 19,508 / 23,724 | 55,979 / 15,369 | 799 / 629 | 3/9, 1/7, 3/7 | no / no / no |
| v0.8 (scale out in thirds) | MF4 (alone) | 98,041 (-77%) | -198,695 / -199,315 | -53,536 / -73,124 | 22,744 / 28,083 | 72,999 / 16,454 | 2227 / 549 | 3/9, 2/7, 5/7 | no / no / no |
| v0.8 (scale out in thirds) | MF5 (alone) | 199,144 (-22%) | -97,380 / -103,673 | -32,548 / -50,861 | 10,089 / 13,987 | 32,630 / 8,125 | 765 / 712 | 7/9, 4/7, 5/7 | no / no / no |
| v0.9 (volatility-sized give-back) | MF1 (alone) | 121,006 (-90%) | -202,693 / -158,282 | -95,430 / -81,412 | 33,066 / 38,170 | 30,989 / 29,179 | 1148 / 543 | 2/9, 5/7, 2/7 | no / no / no |
| v0.9 (volatility-sized give-back) | MF2 (alone) | -330,885 (-295%) | -511,957 / -263,422 | -62,622 / -59,825 | 27,198 / 23,724 | 39,769 / 15,369 | 1071 / 629 | 1/9, 1/7, 2/7 | no / no / no |
| v0.9 (volatility-sized give-back) | MF4 (alone) | -50,856 (-112%) | -269,212 / -199,315 | -79,490 / -73,124 | 26,552 / 28,083 | 34,849 / 16,454 | 1168 / 549 | 1/9, 0/7, 5/7 | no / no / no |
| v0.9 (volatility-sized give-back) | MF5 (alone) | 81,116 (-68%) | -100,320 / -103,673 | -39,699 / -50,861 | 13,608 / 13,987 | 21,555 / 8,125 | 1089 / 712 | 3/9, 2/7, 1/7 | no / no / no |
| v0.10 (level-anchored stop) | MF1 (alone) | 1,182,449 (-6%) | -150,937 / -158,282 | -50,126 / -81,412 | 31,409 / 38,170 | 24,649 / 29,179 | 484 / 543 | 6/9, 5/7, 5/7 | YES / YES / YES |
| v0.10 (level-anchored stop) | MF2 (alone) | -147,115 (-187%) | -306,361 / -263,422 | -61,447 / -59,825 | 21,630 / 23,724 | 22,434 / 15,369 | 773 / 629 | 4/9, 5/7, 2/7 | no / no / no |
| v0.10 (level-anchored stop) | MF4 (alone) | 255,599 (-41%) | -210,343 / -199,315 | -82,064 / -73,124 | 28,366 / 28,083 | 17,949 / 16,454 | 662 / 549 | 3/9, 1/7, 2/7 | no / no / no |
| v0.10 (level-anchored stop) | MF5 (alone) | 188,047 (-27%) | -117,961 / -103,673 | -42,298 / -50,861 | 12,770 / 13,987 | 11,375 / 8,125 | 834 / 712 | 4/9, 2/7, 4/7 | no / no / no |
| v0.11 (trend day vs range day) | MF1 (alone) | 895,698 (-29%) | -144,769 / -158,282 | -64,913 / -81,412 | 34,148 / 38,170 | 41,089 / 29,179 | 502 / 543 | 4/9, 4/7, 2/7 | no / no / no |
| v0.11 (trend day vs range day) | MF2 (alone) | -100,077 (-159%) | -216,804 / -263,422 | -70,847 / -59,825 | 24,874 / 23,724 | 15,509 / 15,369 | 732 / 629 | 1/9, 4/7, 2/7 | no / no / no |
| v0.11 (trend day vs range day) | MF4 (alone) | 267,116 (-38%) | -230,235 / -199,315 | -91,576 / -73,124 | 28,237 / 28,083 | 16,779 / 16,454 | 677 / 549 | 5/9, 1/7, 3/7 | no / no / no |
| v0.11 (trend day vs range day) | MF5 (alone) | 195,203 (-24%) | -111,144 / -103,673 | -48,239 / -50,861 | 12,859 / 13,987 | 8,130 / 8,125 | 810 / 712 | 4/9, 3/7, 3/7 | no / no / no |
| v0.12 (momentum roll-over) | MF1 (alone) | 945,582 (-25%) | -156,817 / -158,282 | -67,899 / -81,412 | 31,300 / 38,170 | 25,054 / 29,179 | 774 / 543 | 5/9, 5/7, 3/7 | no / no / no |
| v0.12 (momentum roll-over) | MF2 (alone) | 110,252 (-35%) | -171,564 / -263,422 | -49,689 / -59,825 | 20,533 / 23,724 | 14,354 / 15,369 | 822 / 629 | 7/9, 4/7, 4/7 | no / no / no |
| v0.12 (momentum roll-over) | MF4 (alone) | 472,623 (+9%) | -158,060 / -199,315 | -64,940 / -73,124 | 27,645 / 28,083 | 14,544 / 16,454 | 599 / 549 | 3/9, 2/7, 3/7 | no / no / no |
| v0.12 (momentum roll-over) | MF5 (alone) | 219,390 (-14%) | -79,320 / -103,673 | -32,824 / -50,861 | 10,565 / 13,987 | 7,030 / 8,125 | 946 / 712 | 6/9, 4/7, 4/7 | no / no / no |
| v0.14 (time of session) | MF1 (alone) | 835,156 (-34%) | -160,570 / -158,282 | -67,205 / -81,412 | 34,188 / 38,170 | 98,349 / 29,179 | 609 / 543 | 4/9, 4/7, 2/7 | no / no / no |
| v0.14 (time of session) | MF2 (alone) | -131,579 (-177%) | -212,851 / -263,422 | -62,712 / -59,825 | 23,414 / 23,724 | 14,339 / 15,369 | 845 / 629 | 3/9, 2/7, 2/7 | no / no / no |
| v0.14 (time of session) | MF4 (alone) | 278,645 (-36%) | -258,105 / -199,315 | -91,576 / -73,124 | 29,740 / 28,083 | 16,779 / 16,454 | 884 / 549 | 2/9, 0/7, 3/7 | no / no / no |
| v0.14 (time of session) | MF5 (alone) | 234,251 (-9%) | -99,209 / -103,673 | -39,106 / -50,861 | 12,301 / 13,987 | 7,125 / 8,125 | 873 / 712 | 6/9, 3/7, 3/7 | no / no / no |
| v0.15 (per-book winner profile) | MF1 (alone) | 711,716 (-44%) | -165,662 / -158,282 | -66,670 / -81,412 | 30,660 / 38,170 | 140,834 / 29,179 | 602 / 543 | 4/9, 4/7, 2/7 | no / no / no |
| v0.15 (per-book winner profile) | MF2 (alone) | -343,655 (-302%) | -366,955 / -263,422 | -67,948 / -59,825 | 21,576 / 23,724 | 52,554 / 15,369 | 966 / 629 | 1/9, 2/7, 2/7 | no / no / no |
| v0.15 (per-book winner profile) | MF4 (alone) | 291,222 (-33%) | -143,810 / -199,315 | -52,976 / -73,124 | 25,854 / 28,083 | 64,734 / 16,454 | 1271 / 549 | 4/9, 2/7, 4/7 | no / no / no |
| v0.15 (per-book winner profile) | MF5 (alone) | 194,586 (-24%) | -134,171 / -103,673 | -43,523 / -50,861 | 11,446 / 13,987 | 32,755 / 8,125 | 1036 / 712 | 5/9, 3/7, 4/7 | no / no / no |
| A1 volatility stop at entry (2 x s5, same lots-risk, own target; compare in $ and DD, lots differ); post-result change 22 | MF1 (alone) | 234,813 (-81%) | -950,510 / -158,282 | -144,820 / -81,412 | 84,650 / 38,170 | 101,357 / 29,179 | 774 / 543 | 0/9, 0/7, 0/7 | no / no / no |
| A1 volatility stop at entry (2 x s5, same lots-risk, own target; compare in $ and DD, lots differ); post-result change 22 | MF2 (alone) | -210,342 (-224%) | -480,768 / -263,422 | -93,524 / -59,825 | 33,658 / 23,724 | 30,337 / 15,369 | 761 / 629 | 1/9, 1/7, 2/7 | no / no / no |
| A1 volatility stop at entry (2 x s5, same lots-risk, own target; compare in $ and DD, lots differ); post-result change 22 | MF4 (alone) | -83,998 (-119%) | -554,281 / -199,315 | -94,942 / -73,124 | 48,583 / 28,083 | 32,004 / 16,454 | 936 / 549 | 0/9, 0/7, 2/7 | no / no / no |
| A1 volatility stop at entry (2 x s5, same lots-risk, own target; compare in $ and DD, lots differ); post-result change 22 | MF5 (alone) | 341,651 (+33%) | -84,625 / -103,673 | -45,470 / -50,861 | 16,068 / 13,987 | 16,918 / 8,125 | 732 / 712 | 4/9, 2/7, 2/7 | no / no / no |
| A2 structure stop at entry (capped at own stop, own lots); post-result change 23 | MF1 (alone) | 361,177 (-71%) | -255,948 / -158,282 | -81,623 / -81,412 | 37,488 / 38,170 | 28,454 / 29,179 | 850 / 543 | 2/9, 2/7, 1/7 | no / no / no |
| A2 structure stop at entry (capped at own stop, own lots); post-result change 23 | MF2 (alone) | -20,561 (-112%) | -235,155 / -263,422 | -60,300 / -59,825 | 22,100 / 23,724 | 14,379 / 15,369 | 814 / 629 | 5/9, 3/7, 4/7 | no / no / no |
| A2 structure stop at entry (capped at own stop, own lots); post-result change 23 | MF4 (alone) | -170,717 (-139%) | -400,103 / -199,315 | -72,405 / -73,124 | 27,034 / 28,083 | 14,544 / 16,454 | 994 / 549 | 2/9, 1/7, 4/7 | no / no / no |
| A2 structure stop at entry (capped at own stop, own lots); post-result change 23 | MF5 (alone) | 176,239 (-31%) | -122,389 / -103,673 | -32,380 / -50,861 | 12,409 / 13,987 | 7,115 / 8,125 | 818 / 712 | 4/9, 3/7, 3/7 | no / no / no |
| A3 chandelier trail (3 x ATR5, no target); post-result change 24 | MF1 (alone) | 282,360 (-78%) | -246,932 / -158,282 | -95,082 / -81,412 | 34,500 / 38,170 | 43,169 / 29,179 | 788 / 543 | 2/9, 2/7, 2/7 | no / no / no |
| A3 chandelier trail (3 x ATR5, no target); post-result change 24 | MF2 (alone) | -232,047 (-237%) | -332,823 / -263,422 | -71,239 / -59,825 | 28,070 / 23,724 | 71,104 / 15,369 | 742 / 629 | 0/9, 1/7, 2/7 | no / no / no |
| A3 chandelier trail (3 x ATR5, no target); post-result change 24 | MF5 (alone) | -103,377 (-140%) | -231,143 / -103,673 | -78,281 / -50,861 | 17,236 / 13,987 | 19,460 / 8,125 | 731 / 712 | 2/9, 1/7, 0/7 | no / no / no |
| A4 EMA21 trail once up 1 unit (no target); post-result change 25 | MF1 (alone) | 361,394 (-71%) | -141,162 / -158,282 | -76,234 / -81,412 | 32,040 / 38,170 | 29,824 / 29,179 | 901 / 543 | 4/9, 5/7, 2/7 | no / no / no |
| A4 EMA21 trail once up 1 unit (no target); post-result change 25 | MF2 (alone) | -128,491 (-176%) | -250,638 / -263,422 | -73,090 / -59,825 | 22,334 / 23,724 | 84,529 / 15,369 | 952 / 629 | 4/9, 3/7, 3/7 | no / no / no |
| A4 EMA21 trail once up 1 unit (no target); post-result change 25 | MF4 (alone) | 131,204 (-70%) | -383,533 / -199,315 | -85,863 / -73,124 | 28,576 / 28,083 | 76,584 / 16,454 | 960 / 549 | 2/9, 1/7, 6/7 | no / no / no |
| A4 EMA21 trail once up 1 unit (no target); post-result change 25 | MF5 (alone) | -191,365 (-175%) | -290,090 / -103,673 | -34,419 / -50,861 | 11,766 / 13,987 | 14,895 / 8,125 | 1045 / 712 | 4/9, 3/7, 4/7 | no / no / no |
| A5 parabolic-SAR trail (no target); post-result change 26 | MF1 (alone) | 70,120 (-94%) | -301,881 / -158,282 | -75,011 / -81,412 | 30,320 / 38,170 | 53,929 / 29,179 | 1106 / 543 | 4/9, 2/7, 3/7 | no / no / no |
| A5 parabolic-SAR trail (no target); post-result change 26 | MF2 (alone) | -87,154 (-151%) | -285,997 / -263,422 | -57,786 / -59,825 | 25,875 / 23,724 | 53,664 / 15,369 | 1238 / 629 | 3/9, 2/7, 3/7 | no / no / no |
| A5 parabolic-SAR trail (no target); post-result change 26 | MF4 (alone) | -94,499 (-122%) | -268,958 / -199,315 | -77,593 / -73,124 | 30,014 / 28,083 | 48,149 / 16,454 | 1261 / 549 | 2/9, 0/7, 3/7 | no / no / no |
| A5 parabolic-SAR trail (no target); post-result change 26 | MF5 (alone) | -25,950 (-110%) | -99,899 / -103,673 | -39,638 / -50,861 | 10,951 / 13,987 | 12,820 / 8,125 | 1257 / 712 | 5/9, 3/7, 3/7 | no / no / no |
| B1 R-multiple ladder (thirds at 1R/2R, ratchet runner); post-result change 27 | MF1 (alone) | 783,164 (-38%) | -172,807 / -158,282 | -68,385 / -81,412 | 30,846 / 38,170 | 148,494 / 29,179 | 616 / 543 | 4/9, 4/7, 2/7 | no / no / no |
| B1 R-multiple ladder (thirds at 1R/2R, ratchet runner); post-result change 27 | MF2 (alone) | -302,256 (-278%) | -340,828 / -263,422 | -68,548 / -59,825 | 21,572 / 23,724 | 57,659 / 15,369 | 953 / 629 | 1/9, 2/7, 2/7 | no / no / no |
| B1 R-multiple ladder (thirds at 1R/2R, ratchet runner); post-result change 27 | MF4 (alone) | 213,222 (-51%) | -169,600 / -199,315 | -58,960 / -73,124 | 28,142 / 28,083 | 71,934 / 16,454 | 1181 / 549 | 3/9, 2/7, 4/7 | no / no / no |
| B1 R-multiple ladder (thirds at 1R/2R, ratchet runner); post-result change 27 | MF5 (alone) | 194,747 (-24%) | -133,766 / -103,673 | -43,523 / -50,861 | 11,859 / 13,987 | 33,220 / 8,125 | 995 / 712 | 5/9, 3/7, 4/7 | no / no / no |
| B2 exhaustion take (RSI14 80/20 turn, half); post-result change 28 | MF1 (alone) | 948,729 (-25%) | -175,431 / -158,282 | -68,385 / -81,412 | 30,893 / 38,170 | 115,539 / 29,179 | 654 / 543 | 4/9, 5/7, 2/7 | no / no / no |
| B2 exhaustion take (RSI14 80/20 turn, half); post-result change 28 | MF2 (alone) | -325,568 (-292%) | -350,211 / -263,422 | -69,938 / -59,825 | 22,971 / 23,724 | 45,519 / 15,369 | 1062 / 629 | 1/9, 1/7, 2/7 | no / no / no |
| B2 exhaustion take (RSI14 80/20 turn, half); post-result change 28 | MF4 (alone) | 307,669 (-29%) | -133,396 / -199,315 | -61,995 / -73,124 | 30,012 / 28,083 | 39,134 / 16,454 | 1227 / 549 | 2/9, 1/7, 4/7 | no / no / no |
| B2 exhaustion take (RSI14 80/20 turn, half); post-result change 28 | MF5 (alone) | 211,089 (-18%) | -136,526 / -103,673 | -43,523 / -50,861 | 12,182 / 13,987 | 20,385 / 8,125 | 1159 / 712 | 4/9, 3/7, 4/7 | no / no / no |
| B3 VWAP-band take (+/-2 sd, half); post-result change 29 | MF1 (alone) | 582,445 (-54%) | -139,605 / -158,282 | -82,838 / -81,412 | 30,064 / 38,170 | 120,479 / 29,179 | 734 / 543 | 5/9, 5/7, 4/7 | no / no / no |
| B3 VWAP-band take (+/-2 sd, half); post-result change 29 | MF2 (alone) | -227,644 (-234%) | -252,362 / -263,422 | -70,067 / -59,825 | 21,354 / 23,724 | 42,274 / 15,369 | 1107 / 629 | 5/9, 4/7, 4/7 | no / no / no |
| B3 VWAP-band take (+/-2 sd, half); post-result change 29 | MF4 (alone) | 121,727 (-72%) | -157,399 / -199,315 | -53,245 / -73,124 | 27,256 / 28,083 | 47,189 / 16,454 | 1311 / 549 | 3/9, 1/7, 4/7 | no / no / no |
| B3 VWAP-band take (+/-2 sd, half); post-result change 29 | MF5 (alone) | 221,814 (-13%) | -104,249 / -103,673 | -42,963 / -50,861 | 11,599 / 13,987 | 20,385 / 8,125 | 1144 / 712 | 5/9, 4/7, 5/7 | no / no / no |
| C1 halve-and-hold (cut half at -50% of stop); post-result change 30 | MF1 (alone) | 960,088 (-24%) | -120,375 / -158,282 | -71,261 / -81,412 | 33,081 / 38,170 | 25,334 / 29,179 | 549 / 543 | 6/9, 5/7, 4/7 | no / no / no |
| C1 halve-and-hold (cut half at -50% of stop); post-result change 30 | MF2 (alone) | -16,895 (-110%) | -258,133 / -263,422 | -44,045 / -59,825 | 19,106 / 23,724 | 14,339 / 15,369 | 773 / 629 | 6/9, 6/7, 4/7 | no / no / no |
| C1 halve-and-hold (cut half at -50% of stop); post-result change 30 | MF4 (alone) | 211,854 (-51%) | -233,913 / -199,315 | -61,507 / -73,124 | 23,765 / 28,083 | 12,949 / 16,454 | 807 / 549 | 8/9, 4/7, 6/7 | no / no / no |
| C1 halve-and-hold (cut half at -50% of stop); post-result change 30 | MF5 (alone) | 123,218 (-52%) | -105,707 / -103,673 | -38,556 / -50,861 | 11,180 / 13,987 | 6,530 / 8,125 | 880 / 712 | 7/9, 5/7, 4/7 | no / no / no |
| C2 adverse-speed cut (1 unit in 60 s); post-result change 31 | MF1 (alone) | 1,083,066 (-14%) | -179,975 / -158,282 | -84,257 / -81,412 | 36,535 / 38,170 | 28,674 / 29,179 | 468 / 543 | 3/9, 2/7, 3/7 | no / no / no |
| C2 adverse-speed cut (1 unit in 60 s); post-result change 31 | MF2 (alone) | 74,254 (-56%) | -168,932 / -263,422 | -35,857 / -59,825 | 16,792 / 23,724 | 14,339 / 15,369 | 466 / 629 | 6/9, 4/7, 5/7 | no / no / no |
| C2 adverse-speed cut (1 unit in 60 s); post-result change 31 | MF4 (alone) | 255,516 (-41%) | -189,562 / -199,315 | -46,372 / -73,124 | 21,855 / 28,083 | 14,319 / 16,454 | 517 / 549 | 7/9, 4/7, 4/7 | no / no / no |
| C2 adverse-speed cut (1 unit in 60 s); post-result change 31 | MF5 (alone) | 61,283 (-76%) | -89,685 / -103,673 | -23,474 / -50,861 | 10,260 / 13,987 | 7,090 / 8,125 | 468 / 712 | 6/9, 4/7, 3/7 | no / no / no |
| D1 pyramid into a winner (+1R add half once, stop to entry, ratchet) | MF1 (alone) | 894,284 (-29%) | -188,456 / -158,282 | -68,510 / -81,412 | 35,650 / 38,170 | 147,584 / 29,179 | 671 / 543 | 4/9, 3/7, 2/7 | no / no / no |
| D1 pyramid into a winner (+1R add half once, stop to entry, ratchet) | MF2 (alone) | -284,761 (-268%) | -391,435 / -263,422 | -72,320 / -59,825 | 25,233 / 23,724 | 63,449 / 15,369 | 1125 / 629 | 1/9, 1/7, 2/7 | no / no / no |
| D1 pyramid into a winner (+1R add half once, stop to entry, ratchet) | MF4 (alone) | 332,904 (-23%) | -182,403 / -199,315 | -68,498 / -73,124 | 32,385 / 28,083 | 58,749 / 16,454 | 1265 / 549 | 2/9, 1/7, 3/7 | no / no / no |
| D1 pyramid into a winner (+1R add half once, stop to entry, ratchet) | MF5 (alone) | 183,032 (-29%) | -156,110 / -103,673 | -43,523 / -50,861 | 13,646 / 13,987 | 33,984 / 8,125 | 1246 / 712 | 3/9, 1/7, 2/7 | no / no / no |
| v0.16 (the screens set the leash; post-result change 19) | MF1 (alone) | 720,718 (-43%) | -185,149 / -158,282 | -69,360 / -81,412 | 32,356 / 38,170 | 104,744 / 29,179 | 649 / 543 | 4/9, 4/7, 2/7 | no / no / no |
| v0.16 (the screens set the leash; post-result change 19) | MF2 (alone) | -344,419 (-303%) | -367,486 / -263,422 | -66,424 / -59,825 | 23,633 / 23,724 | 54,674 / 15,369 | 1053 / 629 | 1/9, 1/7, 2/7 | no / no / no |
| v0.16 (the screens set the leash; post-result change 19) | MF4 (alone) | 170,277 (-61%) | -173,670 / -199,315 | -66,325 / -73,124 | 29,208 / 28,083 | 27,039 / 16,454 | 1224 / 549 | 2/9, 1/7, 4/7 | no / no / no |
| v0.16 (the screens set the leash; post-result change 19) | MF5 (alone) | 206,307 (-19%) | -137,452 / -103,673 | -42,958 / -50,861 | 12,436 / 13,987 | 14,520 / 8,125 | 1148 / 712 | 4/9, 2/7, 3/7 | no / no / no |
| v0.17 (the screens choose the day; post-result change 20) | MF1 (alone) | 1,317,345 (+4%) | -134,650 / -158,282 | -58,461 / -81,412 | 37,229 / 38,170 | 28,674 / 29,179 | 457 / 543 | 3/9, 3/7, 2/7 | no / no / no |
| v0.17 (the screens choose the day; post-result change 20) | MF2 (alone) | 182,092 (+7%) | -238,461 / -263,422 | -52,225 / -59,825 | 22,869 / 23,724 | 14,354 / 15,369 | 605 / 629 | 3/9, 5/7, 2/7 | no / no / no |
| v0.17 (the screens choose the day; post-result change 20) | MF4 (alone) | 374,812 (-13%) | -192,333 / -199,315 | -65,315 / -73,124 | 26,928 / 28,083 | 14,544 / 16,454 | 564 / 549 | 5/9, 3/7, 4/7 | no / no / no |
| v0.17 (the screens choose the day; post-result change 20) | MF5 (alone) | 213,744 (-17%) | -117,447 / -103,673 | -50,861 / -50,861 | 13,408 / 13,987 | 7,125 / 8,125 | 685 / 712 | 6/9, 3/7, 2/7 | no / no / no |
| v0.18 (slow divergence at the highs; post-result change 21) | MF1 (alone) | 1,170,382 (-7%) | -127,403 / -158,282 | -70,306 / -81,412 | 35,149 / 38,170 | 27,824 / 29,179 | 490 / 543 | 5/9, 5/7, 2/7 | no / no / no |
| v0.18 (slow divergence at the highs; post-result change 21) | MF2 (alone) | 154,615 (-9%) | -274,991 / -263,422 | -54,690 / -59,825 | 23,630 / 23,724 | 14,354 / 15,369 | 618 / 629 | 5/9, 2/7, 5/7 | no / no / no |
| v0.18 (slow divergence at the highs; post-result change 21) | MF4 (alone) | 406,356 (-6%) | -193,341 / -199,315 | -70,645 / -73,124 | 28,062 / 28,083 | 14,544 / 16,454 | 524 / 549 | 3/9, 4/7, 4/7 | no / no / no |
| v0.18 (slow divergence at the highs; post-result change 21) | MF5 (alone) | 244,687 (-4%) | -97,138 / -103,673 | -48,456 / -50,861 | 13,402 / 13,987 | 7,125 / 8,125 | 677 / 712 | 5/9, 4/7, 1/7 | no / no / no |
| best single landscape code per book (MF1 g75a30, MF2 tr50, MF4 g67a70, MF5 x7) | MF1 (in mix) | 2,920,493 (+3%) | -148,601 / -163,622 | -103,227 / -110,130 | 51,954 / 54,746 | 18,624 / 29,179 | 504 / 543 | 6/9, 3/7, 4/7 | no / no / no |
| best single landscape code per book (MF1 g75a30, MF2 tr50, MF4 g67a70, MF5 x7) | MF2 (in mix) | 2,554,880 (-10%) | -167,136 / -163,622 | -104,639 / -110,130 | 50,928 / 54,746 | 10,724 / 15,369 | 1053 / 629 | 3/9, 1/7, 2/7 | no / no / no |
| best single landscape code per book (MF1 g75a30, MF2 tr50, MF4 g67a70, MF5 x7) | MF4 (in mix) | 2,850,996 (+0%) | -158,564 / -163,622 | -118,756 / -110,130 | 52,064 / 54,746 | 13,189 / 16,454 | 389 / 549 | 4/9, 3/7, 5/7 | no / no / no |
| best single landscape code per book (MF1 g75a30, MF2 tr50, MF4 g67a70, MF5 x7) | MF5 (in mix) | 2,850,593 (+0%) | -167,262 / -163,622 | -100,355 / -110,130 | 54,321 / 54,746 | 6,100 / 8,125 | 539 / 712 | 3/9, 2/7, 5/7 | no / no / no |

# London: window 202309-202610 (37 months)

## London: SESSION MIX

| design | books in the mix / not complete | income managed (vs bracket) | max DD managed / bracket | worst week managed / bracket | weekly st.dev. managed / bracket | largest single give-back $ managed / bracket | trades giving back > 50% of a peak >= $500, managed / bracket | smoother quarters all, up, down | floors 10 / 20 / 30% |
|---|---|---|---|---|---|---|---|---|---|
| v0.2.2 (DK22 main) | MF1, MF3 | 284,800 (-68%) | -336,126 / -224,333 | -82,790 / -107,350 | 19,661 / 23,472 | 22,529 / 19,919 | 1484 / 923 | 6/14, 5/11, 4/12 | no / no / no |
| v0.3 (DK3 main) | MF1, MF3 | 449,142 (-49%) | -274,932 / -224,333 | -67,484 / -107,350 | 19,410 / 23,472 | 17,239 / 19,919 | 1398 / 923 | 6/14, 2/11, 4/12 | no / no / no |
| v0.4 ratchet-only | MF1, MF3 | 639,210 (-27%) | -333,975 / -224,333 | -127,907 / -107,350 | 25,654 / 23,472 | 26,819 / 19,919 | 1306 / 923 | 1/14, 2/11, 0/12 | no / no / no |
| v0.4-ceiling (own target as ceiling) | MF1, MF3 | 883,652 (+0%) | -244,175 / -224,333 | -106,687 / -107,350 | 23,197 / 23,472 | 19,179 / 19,919 | 966 / 923 | 8/14, 5/11, 8/12 | no / no / no |
| v0.5 bank half, run half | MF1, MF3 | 727,136 (-17%) | -267,977 / -224,333 | -111,256 / -107,350 | 23,365 / 23,472 | 30,414 / 19,919 | 1215 / 923 | 1/14, 3/11, 0/12 | no / no / no |
| v0.6 ratchet + ABORT | MF1, MF3 | 625,315 (-29%) | -348,763 / -224,333 | -117,276 / -107,350 | 25,413 / 23,472 | 26,819 / 19,919 | 1316 / 923 | 2/14, 2/11, 1/12 | no / no / no |
| v0.7 bracket + near-target guard (pl70k50) | MF1, MF3 | 575,916 (-35%) | -272,902 / -224,333 | -104,866 / -107,350 | 23,409 / 23,472 | 18,039 / 19,919 | 1411 / 923 | 6/14, 2/11, 3/12 | no / no / no |
| v0.8 (scale out in thirds) | none complete | not run yet |||||||| 
| v0.9 (volatility-sized give-back) | none complete | not run yet |||||||| 
| v0.10 (level-anchored stop) | none complete | not run yet |||||||| 
| v0.11 (trend day vs range day) | none complete | not run yet |||||||| 
| v0.12 (momentum roll-over) | none complete | not run yet |||||||| 
| v0.13 (tape-led defence (Asia, London only)) | none complete | not run yet |||||||| 
| v0.14 (time of session) | none complete | not run yet |||||||| 
| v0.15 (per-book winner profile) | none complete | not run yet |||||||| 
| A1 volatility stop at entry (2 x s5, same lots-risk, own target; compare in $ and DD, lots differ); post-result change 22 | none complete | not run yet |||||||| 
| A2 structure stop at entry (capped at own stop, own lots); post-result change 23 | none complete | not run yet |||||||| 
| A3 chandelier trail (3 x ATR5, no target); post-result change 24 | none complete | not run yet |||||||| 
| A4 EMA21 trail once up 1 unit (no target); post-result change 25 | none complete | not run yet |||||||| 
| A5 parabolic-SAR trail (no target); post-result change 26 | none complete | not run yet |||||||| 
| B1 R-multiple ladder (thirds at 1R/2R, ratchet runner); post-result change 27 | none complete | not run yet |||||||| 
| B2 exhaustion take (RSI14 80/20 turn, half); post-result change 28 | none complete | not run yet |||||||| 
| B3 VWAP-band take (+/-2 sd, half); post-result change 29 | none complete | not run yet |||||||| 
| C1 halve-and-hold (cut half at -50% of stop); post-result change 30 | none complete | not run yet |||||||| 
| C2 adverse-speed cut (1 unit in 60 s); post-result change 31 | none complete | not run yet |||||||| 
| D1 pyramid into a winner (+1R add half once, stop to entry, ratchet) | none complete | not run yet |||||||| 
| D2 scale-in entry (half first, add half if up 0.5 unit in median time) | none complete | not run yet |||||||| 
| E1 continuation re-entry after a ratchet stop-out in profit | none complete | not run yet |||||||| 
| E2 no same-direction re-entry 15 min after a full stop | none complete | not run yet |||||||| 
| F1 calendar-aware (ratchet 2 min before top-tier release, no entries -5/+5 min) | none complete | not run yet |||||||| 
| F2 volatility regime (high -> no target + ratchet; low -> bracket) | none complete | not run yet |||||||| 
| F3 day-of-week / opex / month-end (table first, one design only if it shows something) | none complete | not run yet |||||||| 
| G1 DAY PROFIT RATCHET (never give back half the session peak above 1.0x median winning day) | none complete | not run yet |||||||| 
| G2 same-direction crowd (3+ books in profit: bank the oldest, ratchet the rest) | none complete | not run yet |||||||| 
| G3 opposite books may not add | none complete | not run yet |||||||| 
| G4 loss-streak brake (after 3 full stops, half lots) | none complete | not run yet |||||||| 
| v0.16 (the screens set the leash; post-result change 19) | none complete | not run yet |||||||| 
| v0.17 (the screens choose the day; post-result change 20) | none complete | not run yet |||||||| 
| v0.18 (slow divergence at the highs; post-result change 21) | none complete | not run yet |||||||| 
| v0.16b (screens set the leash + breadth; post-result change 32; rule LP) | none complete | not run yet |||||||| 
| v0.18b (slow divergence + breadth; post-result change 33; rule DB) | none complete | not run yet |||||||| 
| v0.16b PRE (NY 2023-09..2024-09 pre-window, separate row; only if built) | none complete | not run yet |||||||| 
| v0.19 (trend-day read; post-result change 34; rule TD) | none complete | not run yet |||||||| 
| v0.20 (confirmation at entry; post-result change 35) | none complete | not run yet |||||||| 
| v0.19 PRE (NY 2023-04..2024-09, separate row; only if built) | none complete | not run yet |||||||| 
| v0.20 PRE (NY 2023-04..2024-09, separate row; only if built) | none complete | not run yet |||||||| 
| best single landscape code per book (MF1 tr100, MF3 so0) | MF1, MF3 | 778,909 (-12%) | -319,212 / -224,333 | -76,627 / -107,350 | 25,852 / 23,472 | 20,265 / 19,919 | 999 / 923 | 3/14, 2/11, 3/12 | no / no / no |

## London: PER BOOK

| design | book (row type) | income managed (vs bracket) | max DD managed / bracket | worst week managed / bracket | weekly st.dev. managed / bracket | largest single give-back $ managed / bracket | trades giving back > 50% of a peak >= $500, managed / bracket | smoother quarters all, up, down | floors 10 / 20 / 30% |
|---|---|---|---|---|---|---|---|---|---|
| v0.2.2 (DK22 main) | MF1 (alone) | 198,554 (-61%) | -213,104 / -107,192 | -40,155 / -52,798 | 12,176 / 16,123 | 22,529 / 19,919 | 548 / 321 | 9/14, 7/11, 7/12 | no / no / no |
| v0.2.2 (DK22 main) | MF3 (alone) | -98,813 (-153%) | -153,491 / -47,177 | -13,866 / -23,120 | 4,755 / 6,993 | 8,310 / 7,190 | 936 / 602 | 8/14, 6/11, 7/12 | no / no / no |
| v0.3 (DK3 main) | MF1 (alone) | 222,264 (-56%) | -156,679 / -107,192 | -36,382 / -52,798 | 11,948 / 16,123 | 17,239 / 19,919 | 531 / 321 | 9/14, 7/11, 7/12 | no / no / no |
| v0.3 (DK3 main) | MF3 (alone) | 41,819 (-77%) | -47,513 / -47,177 | -16,070 / -23,120 | 5,809 / 6,993 | 6,755 / 7,190 | 867 / 602 | 7/14, 4/11, 4/12 | no / no / no |
| v0.4 ratchet-only | MF1 (alone) | 336,401 (-34%) | -238,574 / -107,192 | -61,368 / -52,798 | 17,726 / 16,123 | 26,819 / 19,919 | 590 / 321 | 1/14, 3/11, 2/12 | no / no / no |
| v0.4 ratchet-only | MF3 (alone) | 117,749 (-36%) | -68,905 / -47,177 | -27,550 / -23,120 | 6,784 / 6,993 | 9,010 / 7,190 | 716 / 602 | 6/14, 6/11, 3/12 | no / no / no |
| v0.4-ceiling (own target as ceiling) | MF1 (alone) | 505,442 (-1%) | -103,322 / -107,192 | -46,887 / -52,798 | 16,210 / 16,123 | 19,179 / 19,919 | 341 / 321 | 8/14, 8/11, 8/12 | no / no / no |
| v0.4-ceiling (own target as ceiling) | MF3 (alone) | 193,150 (+4%) | -54,519 / -47,177 | -23,030 / -23,120 | 7,160 / 6,993 | 7,155 / 7,190 | 625 / 602 | 9/14, 6/11, 10/12 | no / no / no |
| v0.5 bank half, run half | MF1 (alone) | 424,262 (-17%) | -150,243 / -107,192 | -55,033 / -52,798 | 15,705 / 16,123 | 30,414 / 19,919 | 594 / 321 | 4/14, 5/11, 2/12 | no / no / no |
| v0.5 bank half, run half | MF3 (alone) | 117,814 (-36%) | -64,812 / -47,177 | -27,395 / -23,120 | 6,528 / 6,993 | 19,690 / 7,190 | 621 / 602 | 9/14, 6/11, 4/12 | no / no / no |
| v0.6 ratchet + ABORT | MF1 (alone) | 319,553 (-37%) | -255,421 / -107,192 | -61,368 / -52,798 | 17,789 / 16,123 | 26,819 / 19,919 | 591 / 321 | 1/14, 3/11, 2/12 | no / no / no |
| v0.6 ratchet + ABORT | MF3 (alone) | 120,702 (-35%) | -68,727 / -47,177 | -27,550 / -23,120 | 6,733 / 6,993 | 9,010 / 7,190 | 725 / 602 | 8/14, 6/11, 4/12 | no / no / no |
| v0.7 bracket + near-target guard (pl70k50) | MF1 (alone) | 350,922 (-31%) | -176,966 / -107,192 | -51,855 / -52,798 | 15,954 / 16,123 | 18,039 / 19,919 | 539 / 321 | 5/14, 4/11, 6/12 | no / no / no |
| v0.7 bracket + near-target guard (pl70k50) | MF3 (alone) | 39,935 (-78%) | -90,945 / -47,177 | -27,950 / -23,120 | 7,272 / 6,993 | 6,640 / 7,190 | 872 / 602 | 2/14, 2/11, 4/12 | no / no / no |
| v0.8 (scale out in thirds) | MF1 (alone) | 256,718 (-50%) | -157,289 / -107,192 | -56,292 / -52,798 | 13,321 / 16,123 | 49,599 / 19,919 | 861 / 321 | 9/14, 6/11, 6/12 | no / no / no |
| best single landscape code per book (MF1 tr100, MF3 so0) | MF1 (in mix) | 784,656 (-11%) | -371,371 / -224,333 | -71,741 / -107,350 | 26,303 / 23,472 | 16,919 / 19,919 | 504 / 321 | 5/14, 1/11, 4/12 | no / no / no |
| best single landscape code per book (MF1 tr100, MF3 so0) | MF3 (in mix) | 875,308 (-1%) | -193,751 / -224,333 | -111,154 / -107,350 | 23,561 / 23,472 | 20,265 / 7,190 | 495 / 602 | 3/14, 6/11, 2/12 | no / no / no |

# NY PM: window 202410-202610 (24 months)

## NY PM: SESSION MIX

| design | books in the mix / not complete | income managed (vs bracket) | max DD managed / bracket | worst week managed / bracket | weekly st.dev. managed / bracket | largest single give-back $ managed / bracket | trades giving back > 50% of a peak >= $500, managed / bracket | smoother quarters all, up, down | floors 10 / 20 / 30% |
|---|---|---|---|---|---|---|---|---|---|
| v0.2.2 (DK22 main) | MF2, MF3 | 158,436 (-76%) | -110,164 / -134,363 | -42,993 / -44,139 | 16,414 / 20,021 | 24,499 / 28,539 | 744 / 454 | 6/9, 6/7, 1/7 | no / no / no |
| v0.3 (DK3 main) | MF2, MF3 | 422,023 (-36%) | -112,257 / -134,363 | -35,926 / -44,139 | 18,062 / 20,021 | 25,779 / 28,539 | 678 / 454 | 6/9, 5/7, 2/7 | no / no / no |
| v0.4 ratchet-only | MF2, MF3 | 726,210 (+10%) | -99,650 / -134,363 | -44,469 / -44,139 | 21,881 / 20,021 | 21,829 / 28,539 | 629 / 454 | 2/9, 1/7, 3/7 | no / no / no |
| v0.4-ceiling (own target as ceiling) | MF2, MF3 | 605,915 (-8%) | -109,320 / -134,363 | -44,139 / -44,139 | 19,947 / 20,021 | 21,829 / 28,539 | 458 / 454 | 2/9, 0/7, 5/7 | no / no / no |
| v0.5 bank half, run half | MF2, MF3 | 681,839 (+4%) | -101,387 / -134,363 | -43,934 / -44,139 | 21,500 / 20,021 | 22,819 / 28,539 | 488 / 454 | 1/9, 0/7, 3/7 | no / no / no |
| v0.6 ratchet + ABORT | MF2, MF3 | 727,261 (+11%) | -99,650 / -134,363 | -44,469 / -44,139 | 21,905 / 20,021 | 21,829 / 28,539 | 630 / 454 | 2/9, 1/7, 3/7 | no / no / no |
| v0.7 bracket + near-target guard (pl70k50) | MF2, MF3 | 553,095 (-16%) | -133,019 / -134,363 | -45,519 / -44,139 | 19,285 / 20,021 | 25,309 / 28,539 | 558 / 454 | 1/9, 0/7, 3/7 | no / no / no |
| v0.8 (scale out in thirds) | none complete (MF3 not complete) | not run yet |||||||| 
| v0.9 (volatility-sized give-back) | none complete | not run yet |||||||| 
| v0.10 (level-anchored stop) | none complete | not run yet |||||||| 
| v0.11 (trend day vs range day) | none complete | not run yet |||||||| 
| v0.12 (momentum roll-over) | none complete | not run yet |||||||| 
| v0.13 (tape-led defence (Asia, London only)) | none complete | not run yet |||||||| 
| v0.14 (time of session) | none complete | not run yet |||||||| 
| v0.15 (per-book winner profile) | none complete (MF2 not complete) | not run yet |||||||| 
| A1 volatility stop at entry (2 x s5, same lots-risk, own target; compare in $ and DD, lots differ); post-result change 22 | none complete | not run yet |||||||| 
| A2 structure stop at entry (capped at own stop, own lots); post-result change 23 | none complete | not run yet |||||||| 
| A3 chandelier trail (3 x ATR5, no target); post-result change 24 | none complete | not run yet |||||||| 
| A4 EMA21 trail once up 1 unit (no target); post-result change 25 | none complete | not run yet |||||||| 
| A5 parabolic-SAR trail (no target); post-result change 26 | none complete | not run yet |||||||| 
| B1 R-multiple ladder (thirds at 1R/2R, ratchet runner); post-result change 27 | none complete | not run yet |||||||| 
| B2 exhaustion take (RSI14 80/20 turn, half); post-result change 28 | MF3 | 728,411 (+11%) | -115,203 / -134,363 | -44,469 / -44,139 | 20,455 / 20,021 | 13,899 / 14,494 | 307 / 215 | 0/9, 1/7, 2/7 | no / no / no |
| B3 VWAP-band take (+/-2 sd, half); post-result change 29 | none complete (MF3 not complete) | not run yet |||||||| 
| C1 halve-and-hold (cut half at -50% of stop); post-result change 30 | none complete | not run yet |||||||| 
| C2 adverse-speed cut (1 unit in 60 s); post-result change 31 | none complete | not run yet |||||||| 
| D1 pyramid into a winner (+1R add half once, stop to entry, ratchet) | none complete | not run yet |||||||| 
| D2 scale-in entry (half first, add half if up 0.5 unit in median time) | none complete | not run yet |||||||| 
| E1 continuation re-entry after a ratchet stop-out in profit | none complete | not run yet |||||||| 
| E2 no same-direction re-entry 15 min after a full stop | none complete | not run yet |||||||| 
| F1 calendar-aware (ratchet 2 min before top-tier release, no entries -5/+5 min) | none complete | not run yet |||||||| 
| F2 volatility regime (high -> no target + ratchet; low -> bracket) | none complete | not run yet |||||||| 
| F3 day-of-week / opex / month-end (table first, one design only if it shows something) | none complete | not run yet |||||||| 
| G1 DAY PROFIT RATCHET (never give back half the session peak above 1.0x median winning day) | none complete | not run yet |||||||| 
| G2 same-direction crowd (3+ books in profit: bank the oldest, ratchet the rest) | none complete | not run yet |||||||| 
| G3 opposite books may not add | none complete | not run yet |||||||| 
| G4 loss-streak brake (after 3 full stops, half lots) | none complete | not run yet |||||||| 
| v0.16 (the screens set the leash; post-result change 19) | none complete | not run yet |||||||| 
| v0.17 (the screens choose the day; post-result change 20) | none complete | not run yet |||||||| 
| v0.18 (slow divergence at the highs; post-result change 21) | none complete | not run yet |||||||| 
| v0.16b (screens set the leash + breadth; post-result change 32; rule LP) | none complete | not run yet |||||||| 
| v0.18b (slow divergence + breadth; post-result change 33; rule DB) | none complete | not run yet |||||||| 
| v0.16b PRE (NY 2023-09..2024-09 pre-window, separate row; only if built) | none complete (MF2 not complete) | not run yet |||||||| 
| v0.19 (trend-day read; post-result change 34; rule TD) | none complete | not run yet |||||||| 
| v0.20 (confirmation at entry; post-result change 35) | none complete | not run yet |||||||| 
| v0.19 PRE (NY 2023-04..2024-09, separate row; only if built) | none complete | not run yet |||||||| 
| v0.20 PRE (NY 2023-04..2024-09, separate row; only if built) | none complete | not run yet |||||||| 
| best single landscape code per book (MF2 xi15all, MF3 x7) | MF2, MF3 | 543,807 (-17%) | -79,217 / -134,363 | -47,044 / -44,139 | 19,579 / 20,021 | 18,575 / 28,539 | 336 / 454 | 3/9, 0/7, 3/7 | no / no / no |

## NY PM: PER BOOK

| design | book (row type) | income managed (vs bracket) | max DD managed / bracket | worst week managed / bracket | weekly st.dev. managed / bracket | largest single give-back $ managed / bracket | trades giving back > 50% of a peak >= $500, managed / bracket | smoother quarters all, up, down | floors 10 / 20 / 30% |
|---|---|---|---|---|---|---|---|---|---|
| v0.2.2 (DK22 main) | MF2 (alone) | -36,355 (-115%) | -113,521 / -165,629 | -23,729 / -41,926 | 8,485 / 18,229 | 24,499 / 28,539 | 357 / 239 | 8/9, 7/7, 6/7 | no (smooth) / no (smooth) / no (smooth) |
| v0.2.2 (DK22 main) | MF3 (alone) | 52,793 (-87%) | -106,151 / -75,125 | -28,499 / -28,888 | 8,526 / 14,432 | 18,829 / 14,494 | 387 / 215 | 6/9, 4/7, 3/7 | no / no / no |
| v0.3 (DK3 main) | MF2 (alone) | 70,585 (-70%) | -86,179 / -165,629 | -29,665 / -41,926 | 12,631 / 18,229 | 25,779 / 28,539 | 309 / 239 | 7/9, 6/7, 5/7 | no (smooth) / no (smooth) / no (smooth) |
| v0.3 (DK3 main) | MF3 (alone) | 221,462 (-47%) | -70,389 / -75,125 | -29,739 / -28,888 | 10,095 / 14,432 | 14,044 / 14,494 | 369 / 215 | 6/9, 4/7, 3/7 | no / no / no |
| v0.4 ratchet-only | MF2 (alone) | 392,175 (+67%) | -134,559 / -165,629 | -43,148 / -41,926 | 20,046 / 18,229 | 21,829 / 28,539 | 240 / 239 | 2/9, 4/7, 1/7 | no / no / no |
| v0.4 ratchet-only | MF3 (alone) | 512,234 (+23%) | -75,185 / -75,125 | -30,643 / -28,888 | 16,126 / 14,432 | 16,889 / 14,494 | 389 / 215 | 2/9, 1/7, 1/7 | no / no / no |
| v0.4-ceiling (own target as ceiling) | MF2 (alone) | 274,861 (+17%) | -156,572 / -165,629 | -43,148 / -41,926 | 19,145 / 18,229 | 21,829 / 28,539 | 235 / 239 | 6/9, 4/7, 4/7 | no / no / no |
| v0.4-ceiling (own target as ceiling) | MF3 (alone) | 412,114 (-1%) | -67,280 / -75,125 | -30,263 / -28,888 | 14,457 / 14,432 | 14,084 / 14,494 | 223 / 215 | 4/9, 3/7, 2/7 | no / no / no |
| v0.5 bank half, run half | MF2 (alone) | 353,325 (+50%) | -140,869 / -165,629 | -43,148 / -41,926 | 19,151 / 18,229 | 22,029 / 28,539 | 232 / 239 | 4/9, 4/7, 2/7 | no / no / no |
| v0.5 bank half, run half | MF3 (alone) | 460,498 (+11%) | -67,275 / -75,125 | -31,734 / -28,888 | 14,682 / 14,432 | 22,819 / 14,494 | 256 / 215 | 2/9, 1/7, 1/7 | no / no / no |
| v0.6 ratchet + ABORT | MF2 (alone) | 386,555 (+64%) | -134,559 / -165,629 | -43,148 / -41,926 | 19,967 / 18,229 | 21,829 / 28,539 | 241 / 239 | 2/9, 4/7, 1/7 | no / no / no |
| v0.6 ratchet + ABORT | MF3 (alone) | 512,234 (+23%) | -75,185 / -75,125 | -30,643 / -28,888 | 16,126 / 14,432 | 16,889 / 14,494 | 389 / 215 | 2/9, 1/7, 1/7 | no / no / no |
| v0.7 bracket + near-target guard (pl70k50) | MF2 (alone) | 113,645 (-52%) | -167,293 / -165,629 | -41,926 / -41,926 | 17,979 / 18,229 | 25,309 / 28,539 | 252 / 239 | 7/9, 5/7, 4/7 | no / no / no |
| v0.7 bracket + near-target guard (pl70k50) | MF3 (alone) | 364,881 (-12%) | -67,969 / -75,125 | -30,263 / -28,888 | 13,325 / 14,432 | 14,084 / 14,494 | 306 / 215 | 3/9, 2/7, 3/7 | no / no / no |
| B2 exhaustion take (RSI14 80/20 turn, half); post-result change 28 | MF3 (in mix) | 728,411 (+11%) | -115,203 / -134,363 | -44,469 / -44,139 | 20,455 / 20,021 | 13,899 / 14,494 | 307 / 215 | 0/9, 1/7, 2/7 | no / no / no |
| best single landscape code per book (MF2 xi15all, MF3 x7) | MF2 (in mix) | 633,457 (-4%) | -94,366 / -134,363 | -44,139 / -44,139 | 19,669 / 20,021 | 18,575 / 28,539 | 191 / 239 | 1/9, 1/7, 3/7 | no / no / no |
| best single landscape code per book (MF2 xi15all, MF3 x7) | MF3 (in mix) | 568,406 (-14%) | -103,870 / -134,363 | -47,239 / -44,139 | 20,271 / 20,021 | 12,119 / 14,494 | 145 / 215 | 1/9, 0/7, 3/7 | no / no / no |

## G. DESK-LEVEL ROWS (whole-mix sets TL3_DX_<S>_G<n>_M vs the live mix as run, same windows; G1 first)

| row | session | window | income managed / live (change) | max DD managed / live | worst DAY managed / live | worst week managed / live | weekly st.dev. | largest single DAY give-back (peak minus end of day, managed) | rule fired (days / entries) | floors 10 / 20 / 30% |
|---|---|---|---|---|---|---|---|---|---|---|
| G1 | Asia | 202309-202610 (37 months) | 202,004 / 893,671 (-77%) | -124,132 / -67,941 | -18,351 / -18,351 | -29,664 / -37,409 | 11,158 / 18,895 | 19,929 | g1halt 443, crowdbanks 0, g3blocks 0, fullstops>=3 118, entry:g1 443 of 798 days | no / no / no |
| G1 | NY AM | 202410-202610 (24 months) | 1,812,484 / 2,847,328 (-36%) | -159,401 / -163,622 | -49,899 / -49,899 | -67,602 / -110,130 | 34,750 / 54,746 | 57,615 | g1halt 253, crowdbanks 0, g3blocks 0, fullstops>=3 254, entry:g1 253 of 519 days | no (smooth) / no (smooth) / no (smooth) |
| G1 | London | 202309-202610 (37 months) | 452,712 / 881,056 (-49%) | -181,590 / -224,333 | -46,565 / -81,817 | -56,467 / -107,350 | 16,548 / 23,472 | 49,638 | entry:g1 319, g1halt 319, crowdbanks 0, g3blocks 0, fullstops>=3 101 of 798 days | no / no / no |
| G1 | NY PM | 202410-202610 (24 months) | 456,142 / 658,056 (-31%) | -102,281 / -134,363 | -52,096 / -52,096 | -43,719 / -44,139 | 16,912 / 20,021 | 52,192 | entry:g1 183, g1halt 183, crowdbanks 0, g3blocks 0, fullstops>=3 174 of 519 days | no / no / no |
| G2 | Asia | 202309-202610 (37 months) | 632,026 / 893,671 (-29%) | -109,531 / -67,941 | -18,329 / -18,351 | -37,847 / -37,409 | 17,477 / 18,895 | 0 | g1halt 0, crowdbanks 424, g3blocks 0, fullstops>=3 276, entry:g2 424 of 798 days | no / no / no |
| G2 | NY AM | 202410-202610 (24 months) | 1,043,226 / 2,847,328 (-63%) | -154,118 / -163,622 | -45,277 / -49,899 | -72,873 / -110,130 | 36,901 / 54,746 | 0 | entry:g2 2488, g1halt 0, crowdbanks 2488, g3blocks 0, fullstops>=3 395 of 519 days | no (smooth) / no (smooth) / no (smooth) |
| G2 | London | 202309-202610 (37 months) | 382,039 / 881,056 (-57%) | -311,162 / -224,333 | -81,817 / -81,817 | -102,422 / -107,350 | 22,232 / 23,472 | 0 | g1halt 0, crowdbanks 173, g3blocks 0, fullstops>=3 192, entry:g2 173 of 798 days | no / no / no |
| G2 | NY PM | 202410-202610 (24 months) | 511,330 / 658,056 (-22%) | -112,531 / -134,363 | -52,096 / -52,096 | -44,139 / -44,139 | 18,974 / 20,021 | 0 | entry:g2 156, g1halt 0, crowdbanks 156, g3blocks 0, fullstops>=3 252 of 519 days | no / no / no |
| G3 | Asia | 202309-202610 (37 months) | 887,922 / 893,671 (-1%) | -71,273 / -67,941 | -17,883 / -18,351 | -36,645 / -37,409 | 18,513 / 18,895 | 0 | entry:g3 14522, g1halt 0, crowdbanks 0, g3blocks 14522, fullstops>=3 245 of 798 days | no / no / no |
| G3 | NY AM | 202410-202610 (24 months) | 2,209,885 / 2,847,328 (-22%) | -168,152 / -163,622 | -51,680 / -49,899 | -106,861 / -110,130 | 47,208 / 54,746 | 0 | entry:g3 55031, g1halt 0, crowdbanks 0, g3blocks 55031, fullstops>=3 300 of 519 days | no / no / no |
| G3 | London | 202309-202610 (37 months) | 616,701 / 881,056 (-30%) | -191,147 / -224,333 | -62,096 / -81,817 | -96,161 / -107,350 | 21,373 / 23,472 | 0 | g1halt 0, crowdbanks 0, g3blocks 39290, fullstops>=3 175, entry:g3 39290 of 798 days | no / no / no |
| G3 | NY PM | 202410-202610 (24 months) | 589,565 / 658,056 (-10%) | -136,206 / -134,363 | -39,326 / -52,096 | -50,597 / -44,139 | 20,189 / 20,021 | 0 | entry:g3 13428, g1halt 0, crowdbanks 0, g3blocks 13428, fullstops>=3 216 of 519 days | no / no / no |
| G4 | Asia | 202309-202610 (37 months) | 797,931 / 893,671 (-11%) | -65,749 / -67,941 | -17,616 / -18,351 | -35,758 / -37,409 | 17,260 / 18,895 | 0 | g1halt 0, crowdbanks 0, g3blocks 0, fullstops>=3 248 of 798 days | no / no / no |
| G4 | NY AM | 202410-202610 (24 months) | 2,657,666 / 2,847,328 (-7%) | -148,237 / -163,622 | -50,740 / -49,899 | -91,959 / -110,130 | 47,317 / 54,746 | 0 | g1halt 0, crowdbanks 0, g3blocks 0, fullstops>=3 365 of 519 days | YES / YES / YES |
| G4 | London | 202309-202610 (37 months) | 817,811 / 881,056 (-7%) | -191,047 / -224,333 | -47,625 / -81,817 | -61,455 / -107,350 | 20,786 / 23,472 | 0 | g1halt 0, crowdbanks 0, g3blocks 0, fullstops>=3 184 of 798 days | no / no / no |
| G4 | NY PM | 202410-202610 (24 months) | 670,466 / 658,056 (+2%) | -132,103 / -134,363 | -37,527 / -52,096 | -41,496 / -44,139 | 18,832 / 20,021 | 0 | g1halt 0, crowdbanks 0, g3blocks 0, fullstops>=3 255 of 519 days | no / no / no |

G3 (opposite books may not add): the cost / saving is the net of the live mix trades at the blocked entry times (kind g3 records: t, tag, side); matched list to be added when the first G3 rows exist (this generator reports the whole-mix result and the block counts). Rows are shown per session as the sets finish; ZZDEFG* smoke sets are not scored.

## CONTEXT DESIGNS v0.16 - v0.18 (post-result changes 19-21): availability and how often the context changed the action

Availability file: present, first lines: book,window,n,v16_avail,v16_loose,v16_mixed,v16_tight,v16_na,v17_avail,v17_UP,v17_DOWN,v17_MIXED,v17_NA,v18_avail / Asia MF1,window,150,0.92,0.11333333333333333,0.8,0.006666666666666667,0.08,0.9466666666666667,0.02,0.013333333333333334,0.9133333333333333,0.05333333333333334,0.41333333333333333 / Asia MF2,window,150,0.92,0.31333333333333335,0.6,0.006666666666666667,0.08,0.8266666666666667,0.006666666666666667,0.013333333333333334,0.8066666666666666,0.17333333333333334,0.16666666666666666 / Asia MF3,window,150,0.8533333333333334,0.16,0.6266666666666667,0.06666666666666667,0.14666666666666667,0.88,0.013333333333333334,0.013333333333333334,0.8533333333333334,0.12,0.15333333333333332 / NY AM MF1,window,150,1.0,0.2,0.6866666666666666,0.11333333333333333,0.0,0.9933333333333333,0.02,0.02,0.9533333333333334,0.006666666666666667,0.9866666666666667 / NY AM MF1,pre-2024-10,150,1.0,0.14,0.68,0.18,0.0,0.74,0.0,0.0,0.74,0.26,0.0

Breadth availability (v16b / v18b members, tick / add valid share): see autopilot/DESK_CTX_AVAILABILITY_B.csv (per book, window and pre-window rows); v0.19 / v0.20 availability: autopilot/DESK_CTX_AVAILABILITY_C.csv (NY AM read 71-89% because internals have no bar before 09:31 ET; halved-lot trades from the events file, not parsed here yet)
| design | session | context AVAILABILITY share (mean over books, DESK_CTX_AVAILABILITY.csv) | trades with a context rule id (TR / HL / DV / LP / DB) or AGR:L/M/T in the log, share (of trades, books complete) |
|---|---|---|---|
| v0.16 (the screens set the leash; post-result change 19) | Asia | 90% | 4303 of 4316 trades = 99.7% (3 of 3 books complete) |
| v0.16 (the screens set the leash; post-result change 19) | NY AM | 100% | 6209 of 6212 trades = 100.0% (4 of 4 books complete) |
| v0.16 (the screens set the leash; post-result change 19) | London | 47% | no complete rows yet |
| v0.16 (the screens set the leash; post-result change 19) | NY PM | 100% | no complete rows yet |
| v0.17 (the screens choose the day; post-result change 20) | Asia | 88% | 340 of 3736 trades = 9.1% (3 of 3 books complete) |
| v0.17 (the screens choose the day; post-result change 20) | NY AM | 87% | 400 of 6303 trades = 6.3% (4 of 4 books complete) |
| v0.17 (the screens choose the day; post-result change 20) | London | 62% | no complete rows yet |
| v0.17 (the screens choose the day; post-result change 20) | NY PM | 69% | no complete rows yet |
| v0.18 (slow divergence at the highs; post-result change 21) | Asia | 24% | 201 of 3776 trades = 5.3% (3 of 3 books complete) |
| v0.18 (slow divergence at the highs; post-result change 21) | NY AM | 50% | 544 of 6394 trades = 8.5% (4 of 4 books complete) |
| v0.18 (slow divergence at the highs; post-result change 21) | London | 37% | no complete rows yet |
| v0.18 (slow divergence at the highs; post-result change 21) | NY PM | 49% | no complete rows yet |
| v0.16b (screens set the leash + breadth; post-result change 32; rule LP) | Asia | 90% | no complete rows yet |
| v0.16b (screens set the leash + breadth; post-result change 32; rule LP) | NY AM | 100% | no complete rows yet |
| v0.16b (screens set the leash + breadth; post-result change 32; rule LP) | London | 47% | no complete rows yet |
| v0.16b (screens set the leash + breadth; post-result change 32; rule LP) | NY PM | 100% | no complete rows yet |
| v0.18b (slow divergence + breadth; post-result change 33; rule DB) | Asia | 24% | no complete rows yet |
| v0.18b (slow divergence + breadth; post-result change 33; rule DB) | NY AM | 50% | no complete rows yet |
| v0.18b (slow divergence + breadth; post-result change 33; rule DB) | London | 37% | no complete rows yet |
| v0.18b (slow divergence + breadth; post-result change 33; rule DB) | NY PM | 49% | no complete rows yet |
| v0.19 (trend-day read; post-result change 34; rule TD) | Asia | n/a | no complete rows yet |
| v0.19 (trend-day read; post-result change 34; rule TD) | NY AM | n/a | no complete rows yet |
| v0.19 (trend-day read; post-result change 34; rule TD) | London | n/a | no complete rows yet |
| v0.19 (trend-day read; post-result change 34; rule TD) | NY PM | n/a | no complete rows yet |
| v0.20 (confirmation at entry; post-result change 35) | Asia | n/a | no complete rows yet |
| v0.20 (confirmation at entry; post-result change 35) | NY AM | n/a | no complete rows yet |
| v0.20 (confirmation at entry; post-result change 35) | London | n/a | no complete rows yet |
| v0.20 (confirmation at entry; post-result change 35) | NY PM | n/a | no complete rows yet |
