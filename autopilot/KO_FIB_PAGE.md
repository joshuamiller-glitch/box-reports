*** STALE-CHECK BANNER (EX-LON, 12 Dec ~04:20Z): numbers and rules below are the OLD derivation and are SUPERSEDED where they differ from the final recipe in AL_BUILD_SPEC.md (top block) / AL_ONE_PAGE_FOR_JOSH.md: S3 (8k smaller next entry) is STRUCK; the first clip with floor is WITHDRAWN (exact engine: drawdown 1.5-2.4 x the flat cap); the AS-PNF base was stop-only (live is a take rule, arm ~24 / exit best-5, INFERRED); LO-BOND is 120/60 live; the clip definition (two completed 1-minute bars, > R/2, x0.5) is UNCONFIRMED vs live v157; the clip list is KO-FIB, KO-RVWB, AS-RSI, AS-FADE and the T1 list (-R/2) LO-BOND, KO-RVWB, AS-RSI, LO-CRUDE (not 'all books'); the CURRENT install bundle is bundle_v005b_small (20,390,827 bytes, 114 files, SHA-256 of SHA256SUMS 402e2e8b96a5969a1b1826caa8e0c392e1a8293a09d4e4b6845768372479c84d; v005 and the 03:34Z line are superseded), not bundle_v003 (46/42 inputs). ***

# KO-FIB BOOK PAGE (EX-LON, Sat 12 Dec; research only; tape / chain-level, not exact engine): KO-FIB (MX16 in my files; stop 30, target 120; table plan 18 lots; full stop 10.8k at 18 lots)

## THE KO-FIB DECISION TABLE: TRADE IT SMALLER vs SELL EARLY, AT THE SAME INCOME (tape, 12 months, KO-FIB alone, no other rule; plain 18 lots unless the row says; M1 = small 14-input d at 20 s >= 0.3, month-by-month walk-forward; "equal-income lots" = the lots ladder interpolated at the row's income; the verdict compares worst day and max drawdown with a plain lots cut at that income)

| row | largest loss | worst day | max DD | income | KO-FIB runner $ | equal-income lots | vs the lots frontier |
|---|---|---|---|---|---|---|---|
| LOTS 18 (stop 30 x 20 x 18 = 10.8k full stop) | -10.9k | -169.2k | 609k | +505k | +5346k | 18.0 | the frontier itself (reference) |
| LOTS 12 (stop 30 x 20 x 12 = 7.2k full stop) | -7.3k | -112.8k | 406k | +337k | +3564k | 12.0 | the frontier itself (reference) |
| LOTS 9 (stop 30 x 20 x 9 = 5.4k full stop) | -5.4k | -84.6k | 305k | +253k | +2673k | 9.0 | the frontier itself (reference) |
| LOTS 6 (stop 30 x 20 x 6 = 3.6k full stop) | -3.6k | -56.4k | 203k | +168k | +1782k | 6.0 | the frontier itself (reference) |
| M1 CLOSE ALL at 20 s (18 lots) | -10.9k | -106.2k | 346k | +364k | +2479k | 13.0 | ABOVE the lots frontier |
| M1 SELL HALF at 20 s (18 lots) | -10.9k | -137.7k | 463k | +434k | +3913k | 15.5 | ABOVE the lots frontier |
| M1 SELL A THIRD at 20 s (18 lots) | -10.9k | -148.2k | 506k | +458k | +4390k | 16.3 | ABOVE the lots frontier |
| M1 CLOSE ALL with the open <= -R/6 state (18 lots) | -10.9k | -140.0k | 404k | +579k | +4604k | - | outside the ladder (income above the 18-lot book) |
| M1 SELL HALF with the open <= -R/6 state (18 lots) | -10.9k | -154.6k | 495k | +542k | +4975k | - | outside the ladder (income above the 18-lot book) |
| plain fast cut at 20 s (best < 1 pt, open <= -R/6) (18 lots) | -10.9k | -157.8k | 486k | +583k | +5109k | - | outside the ladder (income above the 18-lot book) |
| plain fast-market clip (2-min range > R/2 -> half entry) (18 lots) | -10.9k | -84.6k | 407k | +602k | +3751k | - | outside the ladder (income above the 18-lot book) |

LIVE 19 DAYS, KO-FIB rows only (32 trades, 7 of them +120 winners; live lots as recorded, then a lots cut on top; no other rule):

| row | largest loss | worst day | max DD | income | KO-FIB runner $ |
|---|---|---|---|---|---|
| as traded lots, cut to at most 18 lots | -11.7k | -7.7k | 38k | +55.2k | +148.6k |
| as traded lots, cut to at most 12 lots | -7.8k | -7.7k | 38k | +48.5k | +134.2k |
| as traded lots, cut to at most 9 lots | -5.9k | -5.8k | 28k | +42.5k | +105.4k |
| as traded lots, cut to at most 6 lots | -3.9k | -3.9k | 19k | +29.8k | +76.7k |
| M1 close all at 20 s, d >= 0.3, small 14-input d (trained to 22 Nov) | -15.6k | -25.4k | 25k | +54.4k | +91.5k |
| M1 sell half at 20 s, d >= 0.3, small 14-input d (trained to 22 Nov) | -15.6k | -13.8k | 28k | +59.1k | +128.5k |
| M1 sell a third at 20 s, d >= 0.3, small 14-input d (trained to 22 Nov) | -15.6k | -10.0k | 30k | +60.7k | +140.8k |
| M1 close all at 20 s, d >= 0.3, 46-input bundle d (final) | -7.5k | -10.5k | 25k | +71.8k | +91.5k |
| M1 sell half at 20 s, d >= 0.3, 46-input bundle d (final) | -7.7k | -3.7k | 28k | +67.8k | +128.5k |
| M1 sell a third at 20 s, d >= 0.3, 46-input bundle d (final) | -10.2k | -5.0k | 30k | +66.5k | +140.8k |

READ OF THE TABLE: the three M1 sells and the plain clips are compared with simply trading fewer lots at the SAME income. M1 CLOSE ALL at 20 s earns what 13 lots earn (+364k) with a worst day of -106k and a max drawdown of 346k, against -122k and about 440k for 13 plain lots: ABOVE the lots frontier (about +16k on the worst day, +94k on the drawdown), paid with 2.9M of the 5.3M of runner dollars (the runners the lots cut keeps in proportion). M1 SELL HALF earns what 15.5 lots earn (+434k): worst day -138k vs about -146k, max DD 463k vs about 523k: above, by less; SELL A THIRD (16.3 lots equivalent): above, by a little. The plain fast-market clip and the plain fast cut earn MORE than 18 lots (+602k / +583k) with a lower worst day (-85k / -158k) and drawdown (407k / 486k): they sit outside the ladder, i.e. above it. The live 19 days (32 KO-FIB trades, 7 +120 winners) are a window where cutting lots costs income in proportion (+55k at the as-traded lots, +30k at 6 lots) and every M1 sell gives about the same income as the as-traded rows (+54k to +72k) with a worse worst day for close all (-25.4k with the small model, -10.5k with the 46-input model vs -7.7k as traded: the 8 Dec winner): one live row is a draw. The relay's question 'is it above the cap-only frontier?': tape: yes for all three sells (close all most); live: no for the worst day (the winner), yes for the drawdown only at the half / third.


## 1. How it makes money (tape, Dec 2025 - Nov 2026, 849 trades, bare bracket, one position at a time)
- Outcomes: +120 target 124 trades (14.6%), -30 stop 583 (68.7%), other (bell / session end) 142 (16.7%). Exit points: target winners +120, stops -30, others median +24 (10th / 50th / 90th percentile -10 / 3 / 24 / 52 / 81 / 107). Win rate 1 in 6.8, payoff 4 to 1 before costs (0.242 pt round turn).
- BEST open profit before the exit (points; percentiles 10 / 25 / 50 / 75 / 90 / 99): all trades 3 / 10 / 29 / 76 / 120 / 120; the stops 2 / 6 / 18 / 39 / 67 / 111 (a stop that had been up first: 79% reached +5 pts, 56% reached +15 pts: the straight stops dominate: 53% never reached T/6 = 20 pts); the runners 120 / 120 / 120 / 120 / 120 / 122.
- WORST open profit before the exit (points): all -30 / -30 / -30 / -23 / -8 / -0; the runners -25 / -20 / -10 / -5 / -2 / -0 (the median runner went 10 pts against first; 38% of the runners were more than 15 pts under water on the way: a stop to price - R/4 or a sell half at -R/3 = -10 pts would have hit them).
- Hold time (minutes; percentiles): all 3 / 9 / 31 / 101 / 203 / 447; runners 17 / 34 / 71 / 143 / 197 / 359; stops 3 / 6 / 20 / 55 / 121 / 310.
- Dollars at the plan 18 lots: income +505k = runners +5346k + stops -6347k + others +1506k; the 10 best trades are 85% of the income and the 20 worst days of the book cost -1291k; worst day -169.2k; max drawdown (closed trades) 609k; longest losing run (trade sequence) -212.8k.
- Income by month (k, plan lots): 25-12 +33 26-01 +183 26-02 -218 26-03 +148 26-04 +295 26-05 +57 26-06 +32 26-07 -8 26-08 +44 26-09 -58 26-10 -115 26-11 +113; months negative: 4 of 12.

## 2. WHAT EACH PIECE DOES TO KO-FIB ALONE (KO-FIB-only runs: the S3 / S4 states are KO-FIB's own closed trades, weaker than the whole-book states; EQ = equal-income delta vs the KO-FIB-only lots ladder 2 ... 18 lots; + = better than simply trading fewer lots)
| piece (cap 10k = 16 lots unless said) | largest | full-stop$ | worst day | run | max DD | income | equal-income standard |
|---|---|---|---|---|---|---|---|
| bare, 18 lots | -10.9k | -6.35M | -169.2k | -212.8k | 609k | +505k | EQ worst day +0.0k, max DD -0.0k, fs +0.00M, run +0.0k |
| CAP 10k (16 lots) | -9.7k | -5.64M | -150.4k | -189.1k | 541k | +449k | EQ worst day +0.0k, max DD -0.0k, fs +0.00M, run +0.0k |
| CAP 6k (10 lots) | -6.0k | -3.53M | -94.0k | -118.2k | 338k | +281k | EQ worst day +0.0k, max DD -0.0k, fs +0.00M, run +0.0k |
| CAP 15k (18 lots: no change) | -10.9k | -6.35M | -169.2k | -212.8k | 609k | +505k | EQ worst day +0.0k, max DD -0.0k, fs +0.00M, run +0.0k |
| S3 8k (loss half), cap 10k | -9.7k | -5.06M | -109.1k | -138.1k | 483k | +541k | (outside the lots ladder) |
| S4 +50k (day half), cap 10k | -9.7k | -5.56M | -150.4k | -189.1k | 540k | +484k | EQ worst day +11.6k, max DD +43.5k, fs +0.52M, run +14.6k |
| T1 sell half at -R/3 (T3 off), cap 10k | -7.0k | -3.80M | -102.8k | -129.1k | 363k | +355k | EQ worst day +16.3k, max DD +65.5k, fs +0.66M, run +20.6k |
| T1 sell half at -R/2 (T3 off), cap 10k | -8.0k | -4.26M | -115.2k | -144.5k | 503k | +297k | EQ worst day -15.6k, max DD -145.0k, fs -0.53M, run -19.4k |
| M1 small d >= 0.3 close all, cap 10k | -9.7k | -2.13M | -105.1k | -106.4k | 448k | +304k | EQ worst day -3.2k, max DD -81.1k, fs +1.69M, run +21.7k |
| M1 small d >= 0.3 sell half, cap 10k | -9.7k | -4.11M | -127.8k | -162.1k | 471k | +377k | EQ worst day -1.6k, max DD -17.3k, fs +0.62M, run -3.4k |
| M1 small d >= 0.3 sell half + open <= -R/6, cap 10k | -9.7k | -5.21M | -137.4k | -176.1k | 440k | +502k | EQ worst day +30.7k, max DD +165.4k, fs +1.10M, run +35.3k |
| M1 plain fast cut at 20 s (best < 1 pt, open <= -R/6), cap 10k | -9.7k | -5.06M | -140.3k | -179.0k | 432k | +518k | (outside the lots ladder) |
| M2 plain fast-market clip (2-min range > R/2 -> half entry), cap 10k | -9.7k | -3.97M | -75.2k | -94.6k | 362k | +535k | (outside the lots ladder) |
| R1-core on KO-FIB alone (cap 10k, S3, S4; T1 off by T3) | -9.7k | -4.98M | -109.1k | -138.1k | 486k | +552k | (outside the lots ladder) |

## 3. THE PER-BOOK CALL (read off the table above; KO-FIB-only runs; the relay and Josh decide; whole-book numbers are in MORNING.md)
- Shape of the book: 4:1 payoff, 14.6 percent of the trades reach +120 and earn +5.3M against -6.3M of stops at the plan lots; 53 percent of the stops never reached 20 points (straight stops), but 38 percent of the runners were more than 15 points under water first and the median runner went 10 points against: any rule that acts on the open trade in the first minutes (T1 at -R/3 or -R/2, M1) sits on the runners' path. The 10 best trades are 85 percent of the income; 4 of 12 months are negative (Feb -218k, Sep -58k, Oct -115k).
- ABOVE the lots frontier (better than trading fewer lots, KO-FIB alone): M1 small d >= 0.3 sell half with the open <= -R/6 state (+30.7k worst day, +165k max drawdown, +1.10M full-stop dollars, +35k run, income +502k); T1 sell half at -R/3 (+16.3k, +65.5k, +0.66M, +20.6k, income +355k); S4 (+11.6k, +43.5k, +0.52M; the KO-FIB-only state, weaker than the whole-book one: in the whole-book run S4 does nothing for KO-FIB); M1 close all (full-stop dollars +1.69M, run +21.7k, but worst day -3.2k and max drawdown -81k vs the frontier). OUTSIDE the ladder range (income above any lots choice): the PLAIN fast-market clip (2-minute range above half the stop -> half entry): income +535k, worst day -75.2k, max drawdown 362k, run -94.6k (the best row of the table) and the plain fast cut at 20 s (income +518k, worst day -140k, max drawdown 432k) and S3 (income +541k, worst day -109k, max drawdown 483k; in the whole-book run S3 gives KO-FIB +41k of worst day for +3k of income). BELOW the frontier: T1 at -R/2 (-15.6k worst day, -145k max drawdown), M1 sell half without the state (-1.6k, -17k).
- So for KO-FIB the data's ranking (this window): fast-market clip, S3, plain fast cut, then the M1 half-size with the state, T1 at -R/3; the cap alone is a size choice (18 plan lots vs 16 lots at 10k vs 10 lots at 6k: the worst day moves -169k / -150k / -94k with income +505k / +449k / +281k).
- The relay's a-priori line (target >= 2 x stop: no T1 on KO-FIB) agrees with this page on T1 at -R/2 (below the frontier) and disagrees on T1 at -R/3 (above it on the 12 months for KO-FIB alone); the 19 live days (a run of +120 winners) are not enough to settle it.
