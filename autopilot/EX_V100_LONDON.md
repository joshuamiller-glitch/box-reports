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

## ADDENDUM: exact rows (London per-book grid, chop (a) caps; the NP-BOND EarlyCut rows had not landed at this point)
```
v100 +4353k DD 24.4k ww -15.9k wd -23.6k L13 DD 20.7k
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
--- London (LO set replaced) ---
| London LNB07 G50_75 | +4290k | 98.5% | 24.4k | -18.5k | -23.6k | 21.6k / 21.6k | 175.7 | 0/10, 5/10 | 29/30 |
| London LNB07 G75_90 | +4317k | 99.2% | 24.4k | -16.6k | -23.6k | 22.2k / 22.2k | 176.8 | 0/10, 6/10 | 26/30 |
| London LNB07 TR50_10 | +4322k | 99.3% | 24.4k | -18.6k | -23.6k | 19.1k / 20.1k | 177.0 | 0/10, 5/10 | 28/30 |
| London LNB07 C15_50 | +4347k | 99.9% | 26.5k | -15.9k | -23.5k | 20.7k / 20.7k | 164.1 | 1/10, 5/10 | 4/30 |
| London LNB07 C30_50 | +4357k | 100.1% | 24.4k | -15.9k | -23.6k | 20.3k / 20.3k | 178.4 | 7/10, 9/10 | 21/30 |
| London LNB07 C60_50 | +4357k | 100.1% | 24.4k | -19.0k | -23.6k | 20.7k / 20.7k | 178.4 | 9/10, 10/10 | 9/30 |
| London LNB07 dcap1 | +4275k | 98.2% | 32.6k | -22.8k | -22.0k | 26.2k / 26.2k | 131.0 | 0/10, 3/10 | 1/30 |
| London LNB07 dcap2 | +4343k | 99.8% | 26.1k | -15.9k | -22.4k | 26.1k / 26.1k | 166.1 | 3/10, 6/10 | 13/30 |
| London LNB09 G50_75 | +4296k | 98.7% | 24.4k | -15.2k | -23.6k | 22.2k / 22.2k | 175.9 | 0/10, 5/10 | 21/30 |
| London LNB09 G75_90 | +4324k | 99.3% | 24.4k | -15.4k | -23.6k | 21.0k / 21.0k | 177.1 | 0/10, 5/10 | 12/30 |
| London LNB09 TR50_10 | +4357k | 100.1% | 24.4k | -15.7k | -23.6k | 21.4k / 21.4k | 178.4 | 5/10, 6/10 | 15/30 |
| London LNB09 C15_50 | +4337k | 99.6% | 24.4k | -15.9k | -23.1k | 20.7k / 20.7k | 177.6 | 2/10, 9/10 | 5/30 |
| London LNB09 C30_50 | +4344k | 99.8% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 177.9 | 1/10, 10/10 | 15/30 |
| London LNB09 C60_50 | +4355k | 100.1% | 24.4k | -15.9k | -23.6k | 20.4k / 20.4k | 178.3 | 6/10, 10/10 | 14/30 |
| London LNB09 dcap1 | +4353k | 100.0% | 24.4k | -14.1k | -22.4k | 23.4k / 23.4k | 178.3 | 7/10, 6/10 | 15/30 |
| London LNB09 dcap2 | +4349k | 99.9% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.1 | 3/10, 9/10 | 2/30 |
| London LNB07 3 -> 2 lots | +4295k | 98.7% | 25.7k | -15.1k | -22.0k | 22.5k / 22.5k | 166.8 | 1/10, 3/10 | 14/30 |
| London LNB09 2 -> 1 lot | +4338k | 99.7% | 24.4k | -14.7k | -23.6k | 21.2k / 21.2k | 177.6 | 2/10, 7/10 | 17/30 |
| London same-book stop-run halve after >= 1 full stop of the book | +4315k | 99.1% | 26.9k | -16.2k | -22.5k | 24.2k / 24.2k | 160.2 | 0/10, 3/10 | 3/30 |
| London same-book stop-run halve after >= 2 | +4341k | 99.7% | 24.4k | -15.9k | -23.0k | 23.7k / 23.7k | 177.8 | 0/10, 5/10 | 12/30 |
--- NP-BOND EarlyCut distance (base 96 pts) ---
| NP-BOND EarlyCut at 64 pts | not landed |
| NP-BOND EarlyCut at 80 pts | not landed |
| NP-BOND EarlyCut at 112 pts | not landed |
| NP-BOND EarlyCut at 128 pts | not landed |
| NP-BOND EarlyCut at 160 pts | not landed |
--- chop (a) caps (NY AM) ---
| chop (a): halve only the first 2 entries after the stop | +4375k | 100.5% | 24.4k | -17.7k | -23.6k | 21.6k / 21.6k | 179.1 | 7/10, 7/10 | 20/30 |
| chop (a): first 3 entries | +4357k | 100.1% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.4 | 6/10, 7/10 | 17/30 |
| chop (a): books that did NOT stop themselves | +4391k | 100.9% | 24.4k | -15.9k | -23.6k | 21.9k / 21.9k | 179.8 | 9/10, 9/10 | 8/30 |

```
Reading London: NOTHING lowers DD below v100's 24.4k: every London key / cap row is 24.4k or higher (same-book stop-run halve after >= 1 own stop 26.9k at 99.1%; after >= 2 24.4k flat; LNB07 day cap 1 32.6k, day cap 2 26.1k; LNB07 3 -> 2 lots 25.7k). Four rows only improve the worst week at income >= 97%, all failing WF: LNB09 day cap 1 (ww -14.1k, income 100.0%, held-out 7/10 and 6/10, WF 40%), LNB09 2 -> 1 lot (-14.7k, 99.7%, WF 31%), LNB09 give-back 50 / 75 (-15.2k at 98.7%, WF 25%), LNB07 3 -> 2 lots (-15.1k but DD 25.7k): no London lever passes the gates; the LNB07 stop-run days (135 days with >= 2 own stops, -146k) are the loss but a halve after the first own stop also removes the winners that follow (26.9k).
## chop (a) CAPS (exact; the worst-week caveat of the second half)
```
| row | full: income / DD / ww / wd | first half DD / ww | second half income / DD / ww |
|---|---|---|---|
| v98 (no chop) | +4347k / 26.0k / -17.6k / -25.8k | 26.0k / -17.6k | +2472k / 25.8k / -10.5k |
| v100 chop (a) | +4353k / 24.4k / -15.9k / -23.6k | 24.4k / -15.9k | +2451k / 23.6k / -14.3k |
| chop: first 2 halved entries | +4375k / 24.4k / -17.7k / -23.6k | 24.4k / -17.7k | +2467k / 23.6k / -11.0k |
| chop: first 3 | +4357k / 24.4k / -15.9k / -23.6k | 24.4k / -15.9k | +2459k / 23.6k / -11.2k |
| chop: books that did not stop themselves | +4391k / 24.4k / -15.9k / -23.6k | 24.4k / -15.9k | +2483k / 23.6k / -14.3k |

```
* Capping chop (a) to the FIRST 3 halved entries per session keeps the full-history row (+4,357k / DD 24.4k / ww -15.9k / wd -23.6k, income +0.1% vs v100) and cuts the second-half worst week from -14.3k to -11.2k (v98 -10.5k): it removes most of the caveat at equal DD. The cap at 2 entries: second-half ww -11.0k but the full-history ww worsens to -17.7k (v98 -17.6k): the rule then fails in the first half. 'Books that did not stop themselves': +4,391k (+0.9%), DD 24.4k, second-half ww unchanged -14.3k (it adds income, not the worst week). Recommendation: max_halved = 3 per session (hook parameter 'max_halved'; the relay's code: count the halved entries of the session and stop halving after the third).

## NP-BOND EarlyCut distance (exact, v100 NP set; base 96 points): all five settings leave DD at 24.4k
| distance | income | DD | ww | held-out s/d | luck | WF all / L26 / L13 |
|---|---|---|---|---|---|---|
| 64 | +4,254k (97.7%) | 24.4k | -16.8k | 0/10, 5/10 | 30 | 48% / 58% / 54% |
| 80 | +4,320k (99.2%) | 24.4k | -15.9k | 4/10, 8/10 | 29 | 64% / 58% / 69% |
| 112 | +4,339k (99.7%) | 24.4k | -15.9k | 4/10, 7/10 | 25 | 31% / 38% / 15% |
| 128 / 160 | +4,328k (99.4%) | 24.4k | -15.9k | 2/10, 5/10 | 30 | 46% / 35% / 8% |
The 96-point distance keeps the highest income (100%): the EarlyCut distance is not a DD lever on v100 (the 2025-08 episode is two cuts of -3.9k at -97 / -96 points: an earlier cut would also fire on the winners).
