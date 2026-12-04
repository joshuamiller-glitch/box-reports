# EX_V100_LONDON (EX-FIT, 4 Dec 2026): the London week of 2024-02-05, the NP-BOND EarlyCut episode of 2025-08, the chop (a) week of 2025-06-01

v100 = +4,353k / DD 24.4k / ww -15.9k (EX_V100_NEXT.md). Code code/ex_fit/r301_anat.py (anatomy), r300b_sets.py, r302_read.py (exact rows), sess_stop.py v3 (modes opp / tot / pnl, same_book, max_halved, exclude_stopped_book).
## 1. London anatomy (exact trade lists of TL3_EXS_SN1_LO_TG) and 2. NP-BOND EarlyCut anatomy (v100 NP set)
```

WORST WEEK 2024-02-05..2024-02-11 London total -10.0k; prior-day state [1.64, 1.0, 1.09, 0.83, 0.47]
       net  trades  full  lots  side_long
bk                                       
LNH07 -4.1       6     3     6          4
LNB09 -3.1       6     2     7          5
LNB04 -1.8       5     0     5          3
LNB07 -1.6       6     2    12          4
LNC08 -0.2       2     0     3          2
LNA03  0.8       7     0    16          1
        bk  side    hr      net exit_name  lots  state
603  LNA03    -1  7.38 -2789.68    UWTime     2   1.09
594  LNB09    -1  6.75 -2409.68      Stop     2   1.00
598  LNB04    -1  2.57 -2054.84    UWTime     1   1.09
588  LNB07     1  2.25 -1209.68      Stop     2   1.00
580  LNB07    -1  2.10 -1199.68      Stop     2   1.64
606  LNH07     1  2.35 -1189.84      Stop     1   0.83
589  LNH07     1  3.75 -1179.84      Stop     1   1.00
587  LNB09     1  2.25 -1179.84      Stop     1   1.00

2025-05-30 2025-05-30..2025-05-30 London total -3.4k; prior-day state [1.42]
       net  trades  full  lots  side_long
bk                                       
LNB07 -3.5       3     3     6          1
LNB09 -2.4       2     2     2          1
LNA03  0.3       3     0     6          3
LNC08  1.0       1     0     1          0
LNB04  1.2       1     0     1          0

2025-08 episode 2025-08-08..2025-08-12 London total -5.4k; prior-day state [1.54, 0.88, 1.0]
       net  trades  full  lots  side_long
bk                                       
LNA03 -1.9       2     0     6          0
LNB04 -1.5       2     0     2          2
LNH07 -1.1       2     0     2          1
LNC08 -1.0       3     0     4          2

2024-06 episode 2024-06-22..2024-06-25 London total -1.1k; prior-day state [0.84, 1.35]
       net  trades  full  lots  side_long
bk                                       
LNH07 -1.5       3     1     3          2
LNB07 -1.3       2     1     4          1
LNC08 -0.8       1     0     1          1
LNB09 -0.5       2     1     2          1
LNB04  0.4       2     0     2          0
LNA03  2.6       2     0     4          1

LONDON books over the whole history: net / trades / full-stop rate / same-book full stop streaks (stops in a row same day) / entry hour of full stops
  LNA03  net   +111k trades   773 full stops    2 (0%) | days with >=2 same-book full stops 0 (those days net +0k) | full-stop mean entry hour 5.3 vs others 5.2
  LNB04  net    +73k trades   592 full stops   36 (6%) | days with >=2 same-book full stops 0 (those days net +0k) | full-stop mean entry hour 3.4 vs others 4.2
  LNB07  net   +105k trades  1102 full stops  564 (51%) | days with >=2 same-book full stops 135 (those days net -146k) | full-stop mean entry hour 4.4 vs others 5.1
  LNB09  net    +96k trades   901 full stops  198 (22%) | days with >=2 same-book full stops 30 (those days net -49k) | full-stop mean entry hour 4.3 vs others 4.9
  LNC08  net   +104k trades   473 full stops   40 (8%) | days with >=2 same-book full stops 0 (those days net +0k) | full-stop mean entry hour 3.4 vs others 4.1
  LNH07  net    +43k trades  1013 full stops  287 (28%) | days with >=2 same-book full stops 29 (those days net -59k) | full-stop mean entry hour 4.2 vs others 4.8

LOSING-WEEK-ish: London bad days by state: mean net by prior-day range state bucket (all books):
              size       sum   mean
sb                                 
(0.0, 0.75]   1088   90206.0   83.0
(0.75, 1.25]  2404  201143.0   84.0
(1.25, 9.0]   1222  249947.0  205.0

NP-BOND: 597 trades, 123 EarlyCut exits (net -529k), other exits net +814k
EarlyCut: held min median 43 (P25 21 P75 90); pnl at the cut median -97 pts; price move after the cut in the TRADE direction (pts): median +15 min 10, +30 5, +60 6, +120 -6; share of cuts where price returned to the entry level within 60 / 120 min: 11% / 15%
2025-08-08..12 EarlyCut trades:
  side +1 held 117 min, pnl at cut -97 pts, net -3882, later move +30/+60/+120: [11, -4, -41]
  side +1 held 79 min, pnl at cut -96 pts, net -3857, later move +30/+60/+120: [27, 30, 43]

```
Reading London: the worst week 2024-02-05..11 (London -10.0k): LNH07 -4.1k (3 of 6 trades full stops), LNB09 -3.1k, LNB04 -1.8k, LNB07 -1.6k (2 of 6): entries 02:00-07:30 ET, state ratios 0.5-1.6 (no state separates it); 2025-05-30 (London -3.4k): LNB07 -3.5k with 3 of 3 trades full stops and LNB09 -2.4k (2 of 2): the London losses cluster in the stop-run books: LNB07 has a 51% full-stop rate (564 of 1,102 trades), 135 days with >= 2 SAME-BOOK full stops (those days net -146k against +105k for the whole book), LNB09 22% (30 such days, -49k), LNH07 28% (29 days, -59k); LNA03 / LNB04 / LNC08 rarely stop (0-8%). So the London analogue of NY AM chop (a) is a SAME-BOOK stop-run halve (count only the book's own stops), not the cross-book session rule that failed. London days with a high prior-day range (ratio > 1.25) earn the most (mean +205 per trade vs +83 on low-range days): no case for a state dial.
Reading NP-BOND (123 EarlyCut exits, net -529k, against +814k for the other exits of the book): the EarlyCut is a 96-point adverse-distance cut, median hold 43 minutes (P25 21, P75 90) at a median -97 points; after the cut the price moves in the trade direction by a median +10 / +5 / +6 / -6 points at +15 / +30 / +60 / +120 minutes (about no reversal on average): the cut is not firing at the bottom of a reversal, it sits on a continuing adverse move; on 2025-08-08..12 the two EarlyCuts were -3.9k each (held 117 and 79 minutes, cut at -97 / -96 points): one continued against the trade by 41 points within two hours, the other reversed +43 after the cut. The EarlyCut distance grid (64-160 points) is queued as exact rows (below).
## 3. The chop (a) week of 2025-05-26..06-01 (v98 -8.9k vs v100 -14.3k; diff -5.5k)
```
NY AM week 2025-05-26..06-01: v98 NY +0.4k (26 trades) | chop (a) NY -3.9k (26 trades)
trades whose P&L differs (chop minus v98), by day/book:
           day   bk_98  side_98  lots_98  lots_ch  net_98  net_ch    dnet exit_name_98 exit_name_ch
19  2025-05-29   NMD03       -1        8        4  6361.0  3181.0 -3181.0       Target       Target
18  2025-05-29  NY-FIB       -1        2        1  1960.0   980.0  -980.0         Stop         Stop
16  2025-05-29   NMA06       -1        3        2  2385.0  1590.0  -795.0       Target       Target
5   2025-05-27  NY-FIB        1        2        1  1140.0   570.0  -570.0         Stop         Stop
24  2025-05-30   NMA06       -1        3        2 -3570.0 -2380.0  1190.0         Stop         Stop
NY PM v98 -21.9k vs v98+NPA10 -23.1k; NPA10 trades in the week:
      side  lots     net exit_name
1898     1     1 -1915.0    UWTime
1905    -1     1  -235.0    UWTime

```
Reading: the difference is the halving of WINNING NY AM trades after an opposite-side stop on 2025-05-29 (NMD03 short 8 -> 4 lots: -3.2k of a +6.4k target; NY-FIB -1.0k, NMA06 -0.8k, NY-FIB 05-27 -0.6k), partly offset by +1.2k on the 05-30 NMA06 loser, plus NPA10 -1.2k that week (two NPA10 trades); the rule cost the week 4.3k + 1.2k = 5.5k. A cap on the number of halved entries cannot help here: the lost 3.2k is the FIRST entry after the stop (NMD03 16 -> 8, then 8 -> 4 after the ER sizer).
## EXACT rows (queued, see below / addendum when landed): London per-book key grid for LNB07 and LNB09 (G50_75, G75_90, TR50_10, C15_50, C30_50, C60_50), per-book day caps (dcap 1 / 2), lots (LNB07 3 -> 2, LNB09 2 -> 1), the same-book stop-run halve (>= 1 / >= 2 own stops), NP-BOND EarlyCut distance 64 / 80 / 112 / 128 / 160 points, chop (a) caps (first 2 / 3 halved entries, books that did not stop). Sets TL3_EXF_R300_{LO_LNB07_*, LO_LNB09_*, LO_LNB07x2, LO_LNB09x1, LO_samebook{1,2}, NP_BONDec{64,80,112,128,160}, NY_chop_{max2,max3,exclstop}}_TG (1,036 rows queued at the front).
