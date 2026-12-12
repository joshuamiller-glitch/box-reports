# NY n_locks SIDE-EFFECT ESTIMATE (EX-NYPM, 12 Dec 2026; observed legs, 32 weeks, path lots; question: if the ADDED lockbe item (BE0) sets n_locks >= 1 at the arm second it could disable exits that need n_locks = 0, whereas WL05 (the existing winner lock re-armed at 0.5 T) leaves n_locks unchanged: WL05 vs BE0 should differ by about the dollars of the disabled exits). Counterfactual after a disabled exit is NOT observable in the legs (rows end at the live exit): the table gives the exposed trades and their live dollars; the sign of the side effect = minus the dollars if the trade would then have been held to a flat result; read as an exposure bound.

Exit words in the observed legs whose rule is a clock / progress exit: ExAlgoAll_{noprog, neverworked, uwclock, stall, tstop, cutat}, UWTime. n_locks column of the legs = number of winner locks armed at the exit.

| book | trades | reach 0.5 T | exits clock/progress among half-reachers (n, live $) | of which n_locks=0 (n, live $) | UWTime among half-reachers (n, $) | clock/progress exits among never-reachers (n, $) | exposure if disabled after 0.5 T |
|---|---|---|---|---|---|---|---|
| KO-NK2 | 114 | 91 | 0, +0 | 0, +0 | 0, +0 | 12, -28045 | none |
| KO-NPA04 | 194 | 91 | 0, +0 | 0, +0 | 0, +0 | 15, -14925 | none |
| NP-BOND | 115 | 65 | 7, +62355 | 0, +0 | 7, +62355 | 27, -103110 | losing exits disabled would remove -0 |
| NP-DELTA | 343 | 193 | 13, +89995 | 0, +0 | 13, +89995 | 58, -248625 | losing exits disabled would remove -0 |
| NP-DOW | 175 | 119 | 4, +18080 | 0, +0 | 3, +19480 | 21, -110085 | losing exits disabled would remove +1400 |
| NY-BOLL | 85 | 57 | 1, +2915 | 0, +0 | 0, +0 | 18, -27225 | losing exits disabled would remove -0 |
| NY-EMA | 113 | 88 | 2, +1685 | 0, +0 | 2, +1685 | 2, -885 | losing exits disabled would remove -0 |
| NY-FIB | 487 | 43 | 0, +0 | 0, +0 | 0, +0 | 46, -63695 | none |
| NY-NODE | 574 | 469 | 5, +9735 | 0, +0 | 4, +10325 | 12, -73350 | losing exits disabled would remove +590 |
| NY-OFI | 306 | 172 | 5, +16490 | 0, +0 | 5, +16490 | 27, -56530 | losing exits disabled would remove -0 |
| konma04 | 282 | 151 | 2, +1730 | 0, +0 | 2, +1730 | 28, -26075 | losing exits disabled would remove -0 |
| konmc01 | 102 | 71 | 4, +13215 | 0, +0 | 4, +13215 | 9, -49770 | losing exits disabled would remove -0 |

Exit-name by n_locks over all NY/NP half-reachers: {('ExAlgoAll_stall', 2): 1, ('ExAlgoAll_tstop', 1): 1, ('ExAlgoAll_uwclock', 1): 1, ('UWTime', 1): 16, ('UWTime', 2): 24}

READ: books where half-reachers end by a clock / progress exit are the ones where an added lock could change exits: see the (n, $) columns; where the count is 0 or tiny (NODE, OFI, BOLL, DOW, DELTA: check the table) the n_locks route cannot explain more than the dollars shown. EX-GATE WL05 vs BE0 difference should be bounded by these dollars (path lots; exact dollars are 0.2-0.7 of path).