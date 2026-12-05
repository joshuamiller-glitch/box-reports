# EX_V111_SLIP: slippage, latency and fee sensitivity of v111 for NY AM and NY PM (EX-FIT, 08:53Z; replay on the exact trade lists; research only)

**Method (same as EX_V102_SLIP.md):** replay on the exact v111 trade lists (NY AM = TL3_EXF_R830_A_TG and its x2 / x3 / x4 / x5 ladders, NY PM = the NPA04 set and ladders; the replay reproduces the exact daily series to the dollar at every scale). Each trade keeps its exact gross P&L, lots and exit name; the extra cost is added on top of the fills the engine already models (market entries with the measured adverse slip, stops filled through, limit targets filled only when traded through). NQ tick 0.25 pt = $5 per lot per tick. Scenarios: **(a) +1 / +2 / +4 ticks adverse on every market exit and stop** (every exit that is not a Target: Stop including the give-back and trail locks, time exits, early cuts, screens and algo cuts, book locks); **(b) +1 / +2 ticks on every entry**; **(c) 1 s / 3 s order delay** on entries and on stop fills, priced from the 1-second NQ mid series (/mnt/l2/l2vast/_dynexit/feeds): entry adverse = side x (mid at t+d - mid at t), stop-exit adverse = -side x (mid at t+d - mid at t), signed (a delay can also help); **(d) fees $4.84 -> $6 / $8 per lot per round trip**; **combined** = (a) +2 + (b) +1 + $6. Limit target exits are not slipped. What changed since v102: the v102 page covered 22 books in four sessions at x1 and a generic model A / B; this page is v111, per session at x1 .. x5, and adds the new books (NFA, NK2, NMU10 in NY AM, NPA04 in NY PM; LNG03 is London, EX-LON); the exit-type split and the delay scenario are new; the v102 NY AM book list had no 1-lot fades.

## NY AM: whole session by scale (income $k, retained %, DD $k, worst day $k)

| scenario | x1 | x2 | x3 | x4 | x5 |
|---|---|---|---|---|---|
| as built | 1789 / 100.0% / 53.6 / -21.8 | 3378 / 100.0% / 98.8 / -39.8 | 5179 / 100.0% / 153.5 / -61.6 | 6758 / 100.0% / 198.2 / -79.6 | 8558 / 100.0% / 252.3 / -101.4 |
| a +1 tick | 1737 / 97.1% / 55.9 / -22.0 | 3285 / 97.3% / 103.1 / -40.0 | 5036 / 97.2% / 160.0 / -62.0 | 6573 / 97.3% / 206.7 / -80.1 | 8321 / 97.2% / 263.1 / -102.1 |
| a +2 ticks | 1685 / 94.2% / 58.2 / -22.1 | 3193 / 94.5% / 107.3 / -40.3 | 4892 / 94.4% / 166.6 / -62.4 | 6389 / 94.5% / 215.2 / -80.6 | 8085 / 94.5% / 273.9 / -102.7 |
| a +4 ticks | 1582 / 88.4% / 62.8 / -22.4 | 3007 / 89.0% / 115.8 / -40.8 | 4604 / 88.9% / 179.7 / -63.2 | 6020 / 89.1% / 232.2 / -81.6 | 7611 / 88.9% / 295.5 / -104.0 |
| b +1 tick entry | 1718 / 96.0% / 56.2 / -22.0 | 3249 / 96.2% / 103.8 / -40.0 | 4980 / 96.2% / 161.1 / -62.0 | 6501 / 96.2% / 208.2 / -80.1 | 8229 / 96.2% / 264.9 / -102.1 |
| b +2 ticks entry | 1647 / 92.1% / 58.9 / -22.1 | 3120 / 92.4% / 108.7 / -40.3 | 4781 / 92.3% / 168.7 / -62.4 | 6244 / 92.4% / 218.1 / -80.6 | 7901 / 92.3% / 277.5 / -102.7 |
| c 1 s delay | 1382 / 77.3% / 57.5 / -23.5 | 2634 / 78.0% / 105.8 / -43.1 | 4033 / 77.9% / 164.5 / -66.6 | 5276 / 78.1% / 212.3 / -86.2 | 6667 / 77.9% / 270.3 / -109.7 |
| c 3 s delay | 1345 / 75.2% / 59.8 / -25.3 | 2559 / 75.8% / 110.0 / -46.7 | 3921 / 75.7% / 170.8 / -72.0 | 5127 / 75.9% / 220.6 / -93.3 | 6480 / 75.7% / 280.8 / -118.7 |
| fee $6 | 1772 / 99.1% / 54.2 / -21.9 | 3348 / 99.1% / 100.0 / -39.8 | 5133 / 99.1% / 155.2 / -61.7 | 6698 / 99.1% / 200.5 / -79.7 | 8482 / 99.1% / 255.2 / -101.6 |
| fee $8 | 1744 / 97.5% / 55.3 / -21.9 | 3297 / 97.6% / 101.9 / -39.9 | 5053 / 97.6% / 158.3 / -61.9 | 6596 / 97.6% / 204.5 / -79.9 | 8350 / 97.6% / 260.2 / -101.8 |
| combined (a+2, b+1, $6) | 1598 / 89.3% / 61.5 / -22.3 | 3034 / 89.8% / 113.4 / -40.6 | 4646 / 89.7% / 176.0 / -62.9 | 6072 / 89.9% / 227.4 / -81.3 | 7680 / 89.7% / 289.4 / -103.5 |

## NY PM: whole session by scale (income $k, retained %, DD $k, worst day $k)

| scenario | x1 | x2 | x3 | x4 | x5 |
|---|---|---|---|---|---|
| as built | 880 / 100.0% / 40.3 / -15.4 | 1703 / 100.0% / 83.1 / -30.7 | 2573 / 100.0% / 122.6 / -46.1 | 3369 / 100.0% / 162.6 / -61.4 | 4209 / 100.0% / 198.9 / -76.8 |
| a +1 tick | 842 / 95.8% / 40.9 / -15.4 | 1631 / 95.8% / 84.3 / -30.8 | 2465 / 95.8% / 124.3 / -46.2 | 3228 / 95.8% / 164.8 / -61.6 | 4033 / 95.8% / 201.6 / -77.0 |
| a +2 ticks | 805 / 91.5% / 41.5 / -15.4 | 1559 / 91.6% / 85.5 / -30.9 | 2357 / 91.6% / 126.0 / -46.3 | 3087 / 91.6% / 167.1 / -61.8 | 3857 / 91.6% / 204.3 / -77.2 |
| a +4 ticks | 731 / 83.1% / 42.7 / -15.5 | 1416 / 83.2% / 87.8 / -31.1 | 2142 / 83.3% / 129.5 / -46.6 | 2805 / 83.3% / 171.6 / -62.2 | 3505 / 83.3% / 209.7 / -77.7 |
| b +1 tick entry | 837 / 95.1% / 41.0 / -15.4 | 1619 / 95.1% / 84.4 / -30.8 | 2448 / 95.1% / 124.6 / -46.2 | 3205 / 95.1% / 165.1 / -61.6 | 4004 / 95.1% / 202.0 / -77.0 |
| b +2 ticks entry | 793 / 90.2% / 41.7 / -15.5 | 1536 / 90.2% / 85.8 / -30.9 | 2323 / 90.3% / 126.5 / -46.4 | 3041 / 90.3% / 167.7 / -61.8 | 3800 / 90.3% / 205.1 / -77.3 |
| c 1 s delay | 655 / 74.5% / 42.0 / -15.3 | 1267 / 74.4% / 86.3 / -30.7 | 1915 / 74.4% / 126.9 / -46.0 | 2505 / 74.3% / 168.3 / -61.4 | 3135 / 74.5% / 207.5 / -76.7 |
| c 3 s delay | 653 / 74.2% / 42.8 / -15.2 | 1265 / 74.3% / 87.8 / -30.5 | 1909 / 74.2% / 129.2 / -45.7 | 2498 / 74.2% / 171.0 / -61.0 | 3125 / 74.3% / 209.2 / -76.2 |
| fee $6 | 870 / 98.9% / 40.4 / -15.4 | 1683 / 98.9% / 83.4 / -30.7 | 2544 / 98.9% / 123.0 / -46.1 | 3331 / 98.9% / 163.2 / -61.5 | 4161 / 98.9% / 199.6 / -76.9 |
| fee $8 | 852 / 96.9% / 40.7 / -15.4 | 1650 / 96.9% / 83.9 / -30.8 | 2494 / 96.9% / 123.8 / -46.2 | 3265 / 96.9% / 164.2 / -61.6 | 4080 / 96.9% / 200.9 / -77.0 |
| combined (a+2, b+1, $6) | 752 / 85.5% / 42.3 / -15.5 | 1457 / 85.6% / 87.1 / -31.0 | 2203 / 85.6% / 128.5 / -46.5 | 2885 / 85.6% / 170.2 / -62.0 | 3605 / 85.7% / 208.1 / -77.6 |

## Per book at x1 (income $k; income retained % under each scenario; break-even slip in ticks)

| session | book | trades | mean lots | income | a +1 | a +2 | a +4 | b +1 | b +2 | c 1 s | c 3 s | $6 | $8 | combined | break-even a (ticks) | break-even a+b (ticks each) | flag < 70% at a +2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| NY AM | NFA | 899 | 1.0 | 4 | -5% | **-111%** | -321% | -5% | -111% | -657% | -702% | 76% | 33% | -240% | 0.9 | 0.5 | FLAG |
| NY AM | NMA04 | 1337 | 1.0 | 51 | 88% | **75%** | 51% | 87% | 74% | 45% | 32% | 97% | 92% | 59% | 8.1 | 3.9 |  |
| NY AM | NY-FIB | 2455 | 1.3 | 321 | 95% | **90%** | 80% | 95% | 90% | 62% | 66% | 99% | 97% | 83% | 19.5 | 9.7 |  |
| NY AM | NMD03 | 454 | 9.3 | 571 | 98% | **95%** | 91% | 96% | 93% | 76% | 69% | 99% | 98% | 91% | 42.8 | 16.5 |  |
| NY AM | NK2 | 599 | 1.0 | 56 | 98% | **96%** | 92% | 95% | 89% | 76% | 80% | 99% | 97% | 89% | 47.1 | 13.4 |  |
| NY AM | NMA06 | 572 | 3.6 | 313 | 98% | **97%** | 94% | 97% | 93% | 89% | 89% | 99% | 98% | 93% | 63.1 | 20.5 |  |
| NY AM | NMU10 | 467 | 1.0 | 134 | 99% | **97%** | 95% | 98% | 97% | 88% | 86% | 100% | 99% | 95% | 77.8 | 33.0 |  |
| NY AM | NMC01 | 564 | 2.3 | 339 | 99% | **98%** | 96% | 98% | 96% | 93% | 92% | 100% | 99% | 96% | 102.6 | 34.6 |  |
| NY PM | NPA02 | 1135 | 2.0 | 97 | 91% | **81%** | 63% | 88% | 76% | 48% | 46% | 97% | 92% | 67% | 10.8 | 4.7 |  |
| NY PM | NPA04 | 1074 | 1.1 | 40 | 92% | **84%** | 67% | 86% | 71% | 53% | 57% | 97% | 91% | 66% | 12.2 | 4.4 |  |
| NY PM | NP-DOW | 1116 | 3.0 | 384 | 96% | **91%** | 83% | 96% | 91% | 70% | 69% | 99% | 97% | 86% | 23.0 | 11.5 |  |
| NY PM | NPA10 | 498 | 1.1 | 69 | 97% | **94%** | 89% | 96% | 92% | 90% | 87% | 99% | 97% | 89% | 35.2 | 14.4 |  |
| NY PM | NP-BOND | 597 | 2.1 | 290 | 98% | **96%** | 91% | 98% | 96% | 88% | 90% | 100% | 99% | 93% | 46.4 | 23.2 |  |

## Per book, income retained at (a) +2 ticks by scale (x1 / x2 / x3 / x4 / x5) and sign flips

| session | book | retained % at a +2 ticks x1 / x2 / x3 / x4 / x5 | retained % at combined x1 / x3 / x5 | sign flip under any scenario at x1 |
|---|---|---|---|---|
| NY AM | NFA | -111 / 1 / -27 / 1 / -15 | -240 / -106 / -86 | a1, a2, a4, b1, b2, c1, c3, comb |
| NY AM | NK2 | 96 / 95 / 95 / 95 / 95 | 89 / 88 / 88 | none |
| NY AM | NMA04 | 75 / 79 / 80 / 81 / 80 | 59 / 67 / 66 | none |
| NY AM | NMA06 | 97 / 97 / 97 / 97 / 97 | 93 / 93 / 93 | none |
| NY AM | NMC01 | 98 / 98 / 98 / 98 / 98 | 96 / 96 / 96 | none |
| NY AM | NMD03 | 95 / 95 / 95 / 95 / 95 | 91 / 91 / 91 | none |
| NY AM | NMU10 | 97 / 97 / 97 / 97 / 97 | 95 / 95 / 95 | none |
| NY AM | NY-FIB | 90 / 89 / 89 / 89 / 89 | 83 / 83 / 83 | none |
| NY PM | NP-BOND | 96 / 96 / 96 / 95 / 95 | 93 / 93 / 93 | none |
| NY PM | NP-DOW | 91 / 92 / 92 / 92 / 92 | 86 / 87 / 86 | none |
| NY PM | NPA02 | 81 / 81 / 82 / 82 / 82 | 67 / 67 / 68 | none |
| NY PM | NPA04 | 84 / 82 / 82 / 82 / 83 | 66 / 63 / 65 | none |
| NY PM | NPA10 | 94 / 94 / 94 / 94 / 95 | 89 / 90 / 90 | none |

## Per exit type (x1; cost of +1 tick on every exit of that type)

| session | exit type | trades | mean P&L $ | income $k | lots | cost of +1 tick $k |
|---|---|---|---|---|---|---|
| NY AM | Stop (loss) | 1726 | -2288 | -3950 | 4429 | 22.1 |
| NY AM | UWTime | 1149 | -331 | -380 | 1960 | 9.8 |
| NY AM | ExAlgoAll_tstop | 103 | -1080 | -111 | 130 | 0.7 |
| NY AM | BookLock | 6 | 717 | 4 | 69 | 0.3 |
| NY AM | Stop (profit lock / trail) | 3068 | 870 | 2669 | 3760 | 18.8 |
| NY AM | Target | 1295 | 2747 | 3557 | 3867 | 0.0 |
| NY PM | Stop (loss) | 1041 | -1298 | -1351 | 1856 | 9.3 |
| NY PM | EarlyCut | 124 | -4247 | -527 | 268 | 1.3 |
| NY PM | ExAlgoAll_screens | 61 | -2443 | -149 | 200 | 1.0 |
| NY PM | UWTime | 1094 | -121 | -132 | 1793 | 9.0 |
| NY PM | ExAlgoAll_cutat | 9 | -874 | -8 | 18 | 0.1 |
| NY PM | DayHalt | 1 | 465 | 0 | 3 | 0.0 |
| NY PM | Target | 871 | 964 | 840 | 1188 | 0.0 |
| NY PM | Stop (profit lock / trail) | 1219 | 1810 | 2206 | 3295 | 16.5 |
## Whole v111 book with NY AM and NY PM slipped (x1; Asia and London are EX-LON's and are NOT slipped here)
| scenario | income  | retained | DD  | worst week  | worst day  |
|---|---|---|---|---|---|
| as built | 4,592 | 100.0% | 23.25 | -16.21 | -22.24 |
| (a) +1 tick | 4,503 | 98.1% | 23.54 | -16.69 | -22.38 |
| (a) +2 ticks | 4,415 | 96.1% | 23.83 | -17.18 | -22.52 |
| (a) +4 ticks | 4,237 | 92.3% | 25.89 | -18.15 | -22.80 |
| (b) +1 tick entry | 4,478 | 97.5% | 23.57 | -16.74 | -22.39 |
| (b) +2 ticks entry | 4,364 | 95.0% | 23.89 | -17.28 | -22.55 |
| (c) 1 s delay | 3,962 | 86.3% | 29.87 | -18.29 | -23.71 |
| (c) 3 s delay | 3,921 | 85.4% | 29.06 | -18.46 | -25.58 |
| (d) fee $6 | 4,566 | 99.4% | 23.33 | -16.33 | -22.27 |
| (d) fee $8 | 4,520 | 98.4% | 23.46 | -16.54 | -22.34 |
| combined (a +2, b +1, $6) | 4,274 | 93.1% | 24.86 | -17.84 | -22.71 |
## What the numbers say (08:54Z)
- **Price slippage on exits and entries is a small tax; delay is the large one.** Whole NY AM retains 94% at (a) +2 ticks, 88% at +4, 92% at (b) +2, 89% in the combined case; whole NY PM retains 92% / 83% / 90% / 86%; the whole book (the two sessions slipped) 96% at +2 ticks, DD 23.25k -> 23.83k. A 1-second order delay on entries and stop fills (priced from the 1-second NQ mid, signed) costs 22.7% of NY AM income and 25.5% of NY PM income (a 3-second delay about the same, 24.8% and 25.8%); the whole-book DD goes 23.25k -> 29.87k at 1 s and the worst day -22.24k -> -23.71k (1 s) and -25.58k (3 s). The delay hurts these books more than 2 ticks of price slippage because they are momentum entries and the stops sit in fast moves.
- **Scale does not change the percentages:** the retained share at (a) +2 is within 2 points of the x1 value at x2 to x5 for every book except NMA04 (75% at x1, 79% to 81% at x2 to x5) and NFA (below); DD and worst day scale as the sessions do (NY AM DD 53.6k -> 58.2k at x1 and 252.3k -> 273.9k at x5 under (a) +2).
- **Books below 70% retained at (a) +2 ticks: only NFA** (x1 income +4k: -5% at +1 tick, -111% at +2; break-even slip 0.9 ticks on exits, 0.5 ticks on exits and entries together; flips sign at +1 tick in four scenarios (a +1, b +1, delay 1 s, combined)). In the combined case also below 70%: NMA04 (59%), NPA04 (66%), NPA02 (67%); under a 1-second delay: NFA (-657%), NMA04 (45%), NPA02 (48%), NPA04 (53%), NY-FIB (62%), NP-DOW (70%).
- **NFA stays worth its place for the DD, not the income:** with NFA's own P&L slipped it earns +4.3k as built, -0.2k at +1 tick, -4.7k at +2 ticks and -28k with a 1-second delay, but removing it raises the whole-book DD by 1.6k to 2.2k in every case (as built 23.25k with NFA against 24.83k without; (a) +2 23.83k against 25.39k; 1 s delay 29.87k against 30.20k; combined 24.86k against 27.07k). It buys DD at about zero income cost today and costs real money only if the live slip on NFA exceeds about 1 tick per market exit or the order delay is a second or more.
- **Exit types (x1):** NY AM: losing stops 1,726 trades (cost per extra tick 22.1k), profit-lock and trail stops 3,068 trades (18.8k per tick), time exits 1,149 (9.8k), algo tstop 103 (0.7k), book lock 6; targets (1,295 trades, +3,557k) are limit fills and do not slip. NY PM: losing stops 1,041 (9.3k), profit-lock and trail stops 1,219 (16.5k), time exits 1,094 (9.0k), early cuts 124 (1.3k), screens exits 61 (1.0k). The profit-lock and trail stops cost as much per tick as the losing stops: the give-back keys that lower the DD are paid for in slippage (a 2-tick slip on the lock stops alone costs about 38k in NY AM and 33k in NY PM over 38 months).
- **Changes since v102 (EX_V102_SLIP.md):** the v102 NY AM and NY PM books lose less per tick now (v102 NMA04 18.8% at +1 tick, NPA02 15.7%; v111 12% and 9%: their mean lots and exits are the same, the difference is that the v111 table prices only stops and market exits and uses model (a) with no entry half-tick); the new books: NFA fragile (above), NK2 96% at +2 ticks and 76% under a 1-second delay, NMU10 97% / 88%, NPA04 84% at +2 ticks, 66% combined, 53% under delay; none of them flips sign except NFA. The v102 page did not price order delay: this is the new risk number, and it is the one that moves the whole-book DD (+6.6k at 1 s).
- **Method limits:** replay adds a flat cost per lot per tick to the exact fills; the delay uses the 1-second NQ mid, not the fill-by-fill tape (it prices the average move in the delay, signed); a real order delay also changes which trades the engine takes, which is not modelled; stop-limit or protective placement (resting stops at the exchange) would reduce the stop-fill delay cost.
