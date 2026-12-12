# LIVE LOTS (CAP FIRST: plan -> cap -> clip -> ER half (round half up) -> pair half) AND THE PER-SESSION CAP TABLE, CHAIN SIDE (EX-LON, 12 Dec 2026; relay order 1915Z: question 47 CLOSED = cap first; thresholds: Asia layered books AS-PNF / AS-RSI 0.40, KO books KO-FIB / KO-RVWB / KO-FADE / KO-V3B16 / kolnb09 0.40 in Asia and London, LO-CRUDE / LO-BOND 0.30, AS-FADE BARE (3 lots always, no ER half); clip KO-FIB range2 > 15, AS-RSI > 30; chain: per-lot results of the 32-week engine tape x these lots; ER20 convention of the tape fit; questions 37 / 46 / 47 / 48 CLOSED in this file)

## 1. EXPECTED lots_traded ON THE SIZE LINE AT CAP 10k (before the pair half; the pair half from the third counted stop = round half up, min 1)
| book | plan | cap lots | threshold | HIGH (ER >= thr) | LOW (ER < thr) | with clip: HIGH / LOW | log line for the ER half |
|---|---|---|---|---|---|---|---|
| KO-FIB | 18 | 16 | 0.40 | 16 | 8 | 8 / 4 | CHOPPY-MARKET SIZER: efficiency ratio x < 0.40 -> lots 16 -> 8 |
| KO-RVWB | 18 | 8 | 0.40 | 8 | 4 | no clip | CHOPPY-MARKET SIZER: efficiency ratio x < 0.40 -> lots 8 -> 4 |
| AS-PNF | 18 | 11 | 0.40 | 11 | 6 | no clip | CHOPPY-MARKET SIZER: efficiency ratio x < 0.40 -> lots 11 -> 6 |
| AS-RSI | 18 | 8 | 0.40 | 8 | 4 | 4 / 2 | CHOPPY-MARKET SIZER: efficiency ratio x < 0.40 -> lots 8 -> 4 |
| AS-FADE | 3 | 11 | bare: no ER half | 3 | 3 | no clip | none (bare book: 3 lots on every entry) |
| KO-FADE | 6 | 8 | 0.40 | 6 | 3 | no clip | CHOPPY-MARKET SIZER: efficiency ratio x < 0.40 -> lots 6 -> 3 |
| KO-V3B16 | 9 | 8 | 0.40 | 8 | 4 | no clip | CHOPPY-MARKET SIZER: efficiency ratio x < 0.40 -> lots 8 -> 4 |
| LO-CRUDE | 24 | 5 | 0.30 | 5 | 3 | no clip | CHOPPY-MARKET SIZER: efficiency ratio x < 0.30 -> lots 5 -> 3 |
| LO-BOND | 6 | 4 | 0.30 | 4 | 2 | no clip | CHOPPY-MARKET SIZER: efficiency ratio x < 0.30 -> lots 4 -> 2 |
| kolnb09 | 6 | 8 | 0.40 | 6 | 3 | no clip | CHOPPY-MARKET SIZER: efficiency ratio x < 0.40 -> lots 6 -> 3 |

DIFFERENCES vs the EXACT KC10 cell (EX-GATE lots): (a) AS-FADE: live 3 lots on every entry (bare), exact cell has ER half (2 lots on about 82 percent of entries): LIVE AS-FADE TICKETS ARE 1.5x THE EXACT CELL'S on LOW-ER entries; (b) LO-CRUDE / LO-BOND thresholds 0.30 live vs 0.40 in the exact cell (more HIGH-size London entries live); (c) the clip-before-ER-half order equals the exact order on these sizes: caps 16 and 8 are powers of two, so halving twice gives the same lots in either order (KO-FIB 16 -> 8 -> 4; AS-RSI 8 -> 4 -> 2); the odd sizes AS-PNF cap 11 (LOW 6 = round half up), LO-CRUDE cap 5 (LOW 3) are single halvings: no order effect; EX-GATE to confirm the KC10 cell clips before the ER half (the observed lots 4 / 8 / 16 on KO-FIB and 2 / 4 / 8 on AS-RSI are consistent with both orders).

## 2. CHAIN EFFECT OF THE LIVE RULES vs THE EXACT CELL'S RULES (cap 10k; difference = AS-FADE bare and the London 0.30 thresholds)
| window | book / group | income exact-cell lots | income live lots | live - exact | worst day exact | worst day live | max DD exact | max DD live |
|---|---|---|---|---|---|---|---|---|
| last 25 sessions | AS-FADE | -28070 | -38135 | -10065 | -10040 | -15060 | 36850 | 50135 |
| last 25 sessions | LO-CRUDE | -10736 | -10510 | +225 | -7111 | -7111 | 16986 | 16986 |
| last 25 sessions | LO-BOND | -4701 | -1608 | +3093 | -5119 | -9959 | 13265 | 13779 |
| last 25 sessions | ALL TEN | -23198 | -29944 | -6746 | -44531 | -54391 | 114147 | 125004 |
| 32 weeks | AS-FADE | -18260 | -21972 | -3712 | -10040 | -15060 | 36850 | 50135 |
| 32 weeks | LO-CRUDE | +23679 | +27189 | +3511 | -7111 | -8361 | 28758 | 27922 |
| 32 weeks | LO-BOND | +37193 | +36423 | -770 | -18991 | -21571 | 41117 | 47503 |
| 32 weeks | ALL TEN | +503398 | +502426 | -972 | -44531 | -54391 | 114147 | 125004 |

## 3. PER-SESSION CAP TABLE, CHAIN SIDE (live lot rules at each cap; Asia = seven Asia books, London = three London books; chain dollars at the tape per-lot results (signs and ranks; exact is about 0.2-0.7 of chain)); 32 weeks and last 25 sessions
| session | cap | income 32w | worst day 32w | max DD 32w | largest loss 32w | income last 25 | worst day last 25 | max DD last 25 | largest loss last 25 |
|---|---|---|---|---|---|---|---|---|---|
| Asia | 8k | +365889 | -35217 | 94827 | -7928 | -24615 | -35217 | 94516 | -7928 |
| Asia | 10k | +475319 | -40998 | 120440 | -10008 | -26292 | -40998 | 107135 | -10008 |
| Asia | 12k | +560808 | -47273 | 144753 | -12148 | -31891 | -47273 | 131485 | -11948 |
| Asia | 15k | +637608 | -52447 | 160366 | -14578 | -38081 | -52447 | 151697 | -14557 |
| Asia | no cap | +794891 | -65590 | 211017 | -21867 | -52373 | -65590 | 211017 | -21507 |
| London | 8k | +9499 | -21465 | 57629 | -7319 | -4225 | -10689 | 23219 | -7260 |
| London | 10k | +27107 | -25547 | 64822 | -9680 | -3652 | -13394 | 25755 | -9680 |
| London | 12k | +37562 | -29628 | 81630 | -12100 | -8775 | -18513 | 33984 | -12100 |
| London | 15k | +57536 | -34177 | 90344 | -14520 | -8929 | -22639 | 37943 | -14520 |
| London | no cap | +136351 | -49603 | 120409 | -43076 | -38894 | -45394 | 84364 | -43076 |