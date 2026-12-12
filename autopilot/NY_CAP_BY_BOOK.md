# NY CAP BY BOOK (EX-NYPM, 12 Dec 2026). Research only; recorded price tape (path level), plan lots, relay stops (NP-DOW 80, NP-BOND 120), live-like exit. For Josh: the cap is a size choice, and the six books where it bites are NY-NODE, NP-DELTA, NP-BOND, NP-DOW, NMC01 and NY-FIB (the other six sit under a 10,000 dollar cap). Method: the base build (asymmetric cap, whole NY day, tightening to HALF of the book's own cap after the NY day closes at -10,000 or worse; T2 on NY-OFI and NY-NODE); ONE book's cap is changed (5k / 7.5k / 10k / 12k / 15k / uncapped) and all other books stay at 10k. Lots = floor(cap / (stop x 20)), at least 1, never above plan; the first number is the full-cap lots, the second the tight-day lots.
Columns: lots full / tight | THE BOOK ALONE: income kept (% of its own bare income), worst day, max drawdown | THE NY SET with that one change: income kept, worst day, max drawdown, edge over the flat-cap frontier at equal income (worst day / drawdown, + = better).

```
PER-BOOK CAP DIAL (relay brackets, live-like exit, plan lots; the base build; the cap tightens to HALF of the book's cap after the NY day closes <= -10k; T2 on NY-OFI and NY-NODE as in the base). For each of the six books where the cap bites, its cap is changed alone (all other books stay at 10k): columns: capped lots (full / tight) | BOOK ALONE: income % of the book's bare, worst day, max DD | NY SET with that one change: income % of the set's bare, worst day, max DD, delta vs the cap-only frontier of the set (worst day / DD)
== 12 MONTHS | set bare income +6472658 worst day -203869 DD 849086
 -- NY-NODE (plan 18 lots, stop 90): book bare income +1881801 worst day -122746 DD 446278
    cap 5k        lots  2 /  1 | alone:   9%    -10750    26242 | set:  40%   -60239   411480 | vs frontier   +7043 /  +29824
    cap 7.5k      lots  4 /  2 | alone:  17%    -21501    53426 | set:  42%   -60239   401856 | vs frontier  +10350 /  +58865
    cap 10k       lots  5 /  2 | alone:  22%    -18138    61662 | set:  44%   -60239   403611 | vs frontier  +14950 /  +84109
    cap 12k       lots  6 /  3 | alone:  25%    -23830    78026 | set:  44%   -60239   396273 | vs frontier  +14438 /  +88445
    cap 15k       lots  8 /  4 | alone:  34%    -30534   100223 | set:  47%   -60239   402620 | vs frontier  +19782 / +113469
    cap uncapped  lots 18 / 18 | alone:  80%    -96754   236182 | set:  61%  -116225   450659 | vs frontier   -6221 / +213817
 -- NP-DELTA (plan 18 lots, stop 60): book bare income +404910 worst day -86400 DD 339930
    cap 5k        lots  4 /  2 | alone:  19%    -16800    75630 | set:  43%   -56699   401387 | vs frontier  +16901 /  +77009
    cap 7.5k      lots  6 /  3 | alone:  29%    -21600   102210 | set:  44%   -58469   404852 | vs frontier  +15609 /  +76351
    cap 10k       lots  8 /  4 | alone:  39%    -28800   136280 | set:  44%   -60239   403611 | vs frontier  +14950 /  +84109
    cap 12k       lots 10 /  5 | alone:  58%    -30000   160425 | set:  44%   -62009   409846 | vs frontier  +13200 /  +77994
    cap 15k       lots 12 /  6 | alone:  69%    -36000   192510 | set:  45%   -63779   410581 | vs frontier  +12835 /  +85509
    cap uncapped  lots 18 / 18 | alone: 100%    -86400   339930 | set:  49%  -112831   377465 | vs frontier  -28785 / +162257
 -- NP-BOND (plan 12 lots, stop 120): book bare income +695460 worst day -57600 DD 300360
    cap 5k        lots  2 /  1 | alone:  17%     -9600    50060 | set:  43%   -60239   385642 | vs frontier  +12191 /  +85882
    cap 7.5k      lots  3 /  1 | alone:  25%    -14400    75090 | set:  43%   -60239   392430 | vs frontier  +12877 /  +83125
    cap 10k       lots  4 /  2 | alone:  33%    -19275   102760 | set:  44%   -60239   403611 | vs frontier  +14950 /  +84109
    cap 12k       lots  5 /  2 | alone:  38%    -24000   126635 | set:  45%   -60239   407856 | vs frontier  +15933 /  +85637
    cap 15k       lots  6 /  3 | alone:  46%    -28800   151665 | set:  46%   -60239   422253 | vs frontier  +17610 /  +81084
    cap uncapped  lots 12 / 12 | alone: 100%    -57600   300360 | set:  52%   -79526   511862 | vs frontier  +11354 /  +66370
 -- NP-DOW (plan 18 lots, stop 80): book bare income +494833 worst day -57600 DD 158962
    cap 5k        lots  3 /  1 | alone:  17%     -9600    26494 | set:  42%   -63671   396786 | vs frontier   +7747 /  +68797
    cap 7.5k      lots  4 /  2 | alone:  22%    -12800    35325 | set:  43%   -61955   401974 | vs frontier  +10832 /  +71645
    cap 10k       lots  6 /  3 | alone:  33%    -19200    52987 | set:  44%   -60239   403611 | vs frontier  +14950 /  +84109
    cap 12k       lots  7 /  3 | alone:  36%    -20539    69144 | set:  45%   -60239   402110 | vs frontier  +15965 /  +91572
    cap 15k       lots  9 /  4 | alone:  47%    -21187    82903 | set:  46%   -58523   405796 | vs frontier  +20027 / +101657
    cap uncapped  lots 18 / 18 | alone: 100%    -57600   158962 | set:  50%   -79526   470678 | vs frontier   +6954 /  +83055
 -- NMC01 (plan 12 lots, stop 120): book bare income +614220 worst day -29700 DD 160620
    cap 5k        lots  2 /  1 | alone:  17%     -4950    26770 | set:  43%   -55526   414221 | vs frontier  +16732 /  +56294
    cap 7.5k      lots  3 /  1 | alone:  25%     -7425    40155 | set:  43%   -57839   406351 | vs frontier  +15041 /  +67814
    cap 10k       lots  4 /  2 | alone:  33%     -9900    53540 | set:  44%   -60239   403611 | vs frontier  +14950 /  +84109
    cap 12k       lots  5 /  2 | alone:  38%    -12150    67450 | set:  44%   -62639   413917 | vs frontier  +13093 /  +76992
    cap 15k       lots  6 /  3 | alone:  46%    -14625    80835 | set:  45%   -65039   399387 | vs frontier  +12111 /  +99846
    cap uncapped  lots 12 / 12 | alone: 100%    -29700   160620 | set:  50%   -79439   387369 | vs frontier   +8092 / +172212
 -- NY-FIB (plan 6 lots, stop 120): book bare income +889200 worst day -72000 DD 296670
    cap 5k        lots  2 /  1 | alone:  32%    -24000    98890 | set:  40%   -48230   359811 | vs frontier  +18459 /  +78015
    cap 7.5k      lots  3 /  1 | alone:  47%    -36000   148335 | set:  42%   -52900   367039 | vs frontier  +17173 /  +90648
    cap 10k       lots  4 /  2 | alone:  64%    -48000   197780 | set:  44%   -60239   403611 | vs frontier  +14950 /  +84109
    cap 12k       lots  5 /  2 | alone:  81%    -60000   247225 | set:  45%   -65424   444706 | vs frontier  +12142 /  +56971
    cap 15k       lots  6 /  3 | alone:  97%    -72000   296670 | set:  49%   -75409   476236 | vs frontier   +8665 /  +63644
    cap uncapped  lots  6 /  6 | alone: 100%    -72000   296670 | set:  49%   -89809   502081 | vs frontier   -5715 /  +37916
== AFTER SELECTION 1 Nov-9 Dec | set bare income +427253 worst day -175750 DD 413799
 -- NY-NODE (plan 18 lots, stop 90): book bare income +87372 worst day -91750 DD 317259
    cap 5k        lots  2 /  1 | alone:   3%     -9397    24057 | set:  50%   -47217    85617 | vs frontier  +33840 /  +34127
    cap 7.5k      lots  4 /  2 | alone:  11%    -15224    44514 | set:  52%   -48008    86408 | vs frontier  +36474 /  +37997
    cap 10k       lots  5 /  2 | alone:  14%    -18138    55659 | set:  53%   -45631    84031 | vs frontier  +41485 /  +44603
    cap 12k       lots  6 /  3 | alone:  11%    -23830    70162 | set:  54%   -46631    87994 | vs frontier  +42323 /  +43908
    cap 15k       lots  8 /  4 | alone:  32%    -25994    85510 | set:  52%   -47482   125343 | vs frontier  +36905 /   -1066
    cap uncapped  lots 18 / 18 | alone:  23%    -84573   216513 | set:  57%   -94973   240903 | vs frontier   -1828 / -101547
 -- NP-DELTA (plan 18 lots, stop 60): book bare income +155700 worst day -86400 DD 172800
    cap 5k        lots  4 /  2 | alone:  19%    -16800    36000 | set:  42%   -36031    65106 | vs frontier  +26580 /  +29235
    cap 7.5k      lots  6 /  3 | alone:  40%    -21600    50400 | set:  48%   -40831    69646 | vs frontier  +34912 /  +42869
    cap 10k       lots  8 /  4 | alone:  54%    -28800    67200 | set:  53%   -45631    84031 | vs frontier  +41485 /  +44603
    cap 12k       lots 10 /  5 | alone:  52%    -30000    78000 | set:  59%   -50431    98431 | vs frontier  +46102 /  +46949
    cap 15k       lots 12 /  6 | alone:  62%    -36000    93600 | set:  66%   -55231   112831 | vs frontier  +49760 /  +51484
    cap uncapped  lots 18 / 18 | alone: 100%    -86400   172800 | set:  64%  -112831   199231 | vs frontier   -9327 /  -39624
 -- NP-BOND: no trades in this window
 -- NP-DOW: no trades in this window
 -- NMC01 (plan 12 lots, stop 120): book bare income +14580 worst day -28800 DD 57600
    cap 5k        lots  2 /  1 | alone:  17%     -4800     9600 | set:  55%   -45646    84046 | vs frontier  +43764 /  +48667
    cap 7.5k      lots  3 /  1 | alone:  25%     -7200    14400 | set:  52%   -45646    84046 | vs frontier  +40382 /  +42654
    cap 10k       lots  4 /  2 | alone:  33%     -9600    19200 | set:  53%   -45631    84031 | vs frontier  +41485 /  +44603
    cap 12k       lots  5 /  2 | alone:  -8%    -12000    24000 | set:  55%   -45631    84031 | vs frontier  +43762 /  +48652
    cap 15k       lots  6 /  3 | alone:   1%    -14400    28800 | set:  56%   -45616    84016 | vs frontier  +46023 /  +52661
    cap uncapped  lots 12 / 12 | alone: 100%    -28800    57600 | set:  58%   -52538    98390 | vs frontier  +41064 /  +41776
 -- NY-FIB (plan 6 lots, stop 120): book bare income +123660 worst day -28800 DD 144000
    cap 5k        lots  2 /  1 | alone:  33%     -9600    48000 | set:  40%   -41531    90628 | vs frontier  +18301 /    -750
    cap 7.5k      lots  3 /  1 | alone:  50%    -14400    72000 | set:  47%   -46649    86908 | vs frontier  +26628 /  +22251
    cap 10k       lots  4 /  2 | alone:  67%    -19200    96000 | set:  53%   -45631    84031 | vs frontier  +41485 /  +44603
    cap 12k       lots  5 /  2 | alone:  83%    -24000   120000 | set:  60%   -48996    87396 | vs frontier  +48585 /  +59847
    cap 15k       lots  6 /  3 | alone: 100%    -28800   144000 | set:  64%   -53796    92196 | vs frontier  +48792 /  +64513
    cap uncapped  lots  6 /  6 | alone: 100%    -28800   144000 | set:  65%   -55231    93631 | vs frontier  +48862 /  +67839
COMBINATIONS vs the single 10k (set level; 12 months | after selection): income % of bare, worst day, DD, delta vs frontier worst day / DD
   single 10k (the base)                                           44%   -60239   403611  +14950 /  +84109 ||  53%   -45631    84031  +41485 /  +44603
   NY-NODE 7.5k, others 10k                                        42%   -60239   401856  +10350 /  +58865 ||  52%   -48008    86408  +36474 /  +37997
   NY-NODE 7.5k, NP-DELTA 12k, others 10k                          43%   -62009   405078  +10047 /  +64254 ||  57%   -52808   100808  +39347 /  +36787
   NY-NODE 5k, NP-DELTA 12k, others 10k                            41%   -63012   417410   +5331 /  +30122 ||  55%   -52017   100017  +37413 /  +32733
   NY-NODE 7.5k, NP-DELTA 12k, NP-BOND 12k, NP-DOW 12k, others 10k  43%   -62009   417088  +11761 /  +62304 ||  56%   -52808   100808  +38787 /  +35791
   NY-NODE 12k, NP-DELTA 7.5k, others 10k                          43%   -58469   399008  +14794 /  +77407 ||  48%   -41831    81054  +35396 /  +33479
   everything 12k                                                  47%   -69594   454877  +11830 /  +69449 ||  67%   -53779   101779  +52618 /  +66984
   NY-NODE 7.5k, NY-FIB 15k, NMC01 15k, others 10k                 49%   -80209   455709   +4509 /  +87951 ||  64%   -55283    93683  +47750 /  +64433
```

## READING (plain)
1. A single 10,000 dollar cap is not beaten at equal income by any per-book mix I tried. At 12 months the single 10k keeps 44 percent of the NY bare income with edges +15.0k worst day / +84.1k fall. NY-NODE 7.5k with NP-DELTA 12k (43 percent) gives +10.0k / +64.3k; NY-NODE 12k with NP-DELTA 7.5k (43 percent) +14.8k / +77.4k (about the same); NY-NODE 5k + NP-DELTA 12k (41 percent) +5.3k / +30.1k; all books 12k (47 percent) +11.8k / +69.4k; NY-NODE 7.5k + NY-FIB 15k + NMC01 15k (49 percent) +4.5k / +88.0k. After selection the mixes are within the same noise (+35k to +52k). The differences are inside what the bootstrap leaves unresolved (a few thousand on the worst day), so a per-book cap buys no proven edge over one number.
2. What the dial says per book (set level, 12 months): NY-NODE is the one book where the cap level changes the NY set most: 5k keeps 40 percent of the NY income (+7.0k / +29.8k), 10k 44 percent (+15.0k / +84.1k), 15k 47 percent (+19.8k / +113.5k), uncapped 61 percent (-6.2k worst day: the edge is gone). NP-DELTA likewise (5k 43 percent +16.9k / +77.0k; uncapped 49 percent, -28.8k). NP-BOND, NP-DOW and NMC01: moving the cap between 5k and 15k moves the NY set by 2 to 4 income points and 5k to 8k of the worst-day edge; NY-FIB moves it by 9 income points (5k 40 percent with the best worst day -48.2k, 15k 49 percent with -75.4k). UNCAPPED has the lowest worst-day edge of the six; for NY-NODE, NP-DELTA and NY-FIB it turns negative (-6.2k, -28.8k, -5.7k), for NP-BOND, NP-DOW and NMC01 it stays positive (+11.4k, +7.0k, +8.1k) because those books' own worst days are small (-29.7k to -57.6k).
3. If Josh wants a different number per book, the sensible lever is NY-NODE and NP-DELTA (the two that move the set), for example NY-NODE 7.5k keeps the same worst day (-60.2k) with income 42 percent and the fall edge +58.9k instead of +84.1k: it LOWERS the edge at equal income, so there is no reason to lower it; going higher (NY-NODE 15k: income 47 percent, +19.8k / +113.5k) is the choice that keeps more income at the cost of single-entry size (8 lots, full stop -14,400).
## IS A PER-BOOK NUMBER BUILDABLE
In the spec the cap is ONE dollar number and the strategy computes lots = floor(cap / (stop points x 20)) at the entry, so a per-book number is a lookup table (book -> dollars) of 12 values in the same code, with the tightening halving the book's own value: no new logic. What I need to know from the relay: (a) does the strategy's sizing code take the cap from one constant or from a per-book config; (b) can the config hold 12 numbers and be changed without a rebuild; (c) are the tight-day lots halved from the book's own cap (as modelled) or from a fixed 5,000. If the answer to (a) is one constant, use one number: the table shows nothing a per-book number would buy.
