# EX_V100_NEXT (EX-FIT, 4 Dec 2026): anatomy of v100, re-tests, chop neighbours, first-half fit

v100 = v98 (= v97F) + chop rule (a) [NY AM stop-run halve, research hook sess_stop.py] + NPA10 x2 (exact TG: TL3_EXF_R182_AS_B16_EXG_TG + TL3_EXS_SN1_LO_TG + TL3_EXF_R260_NY_all_opp1_TG + TL3_EXF_R263_NP97F_NPA10_TG): +4,353k / DD 24.4k / ww -15.9k / wd -23.6k / L13 DD 20.7k / 178.2. Code code/ex_fit/sess_stop.py (v2: modes opp / tot / pnl, reset_on_win, shift_h), r290_sets.py, r291_read.py. The v2 hook reproduces the v1 row exactly (control row below).
## 1. Anatomy of v100 (exact trade lists)
```
v100 whole-book DD 24.4k; five deepest distinct episodes

EP#1 DD 24.4k 2025-01-18..2025-01-21 total -24.4k  | sessions {'AS': -6.3, 'LO': -5.1, 'NP': -2.7, 'NY': -10.2} | long -13.0k short -11.5k | prior-day range state [0.63]
            net  trades  stops  lost
sess bk                             
NY   NMC01 -5.5       2      1     2
AS   MX16  -5.4       3      3     3
NY   NMA06 -3.6       1      1     1
LO   LNB04 -2.4       1      0     1
NP   NPA02 -1.9       2      2     2
LO   LNC08 -1.8       1      0     1

EP#2 DD 23.6k 2025-05-30..2025-05-30 total -23.6k  | sessions {'AS': 2.8, 'LO': -3.4, 'NP': -13.6, 'NY': -9.4} | long -17.7k short -5.9k | prior-day range state [1.42]
              net  trades  stops  lost
sess bk                               
NP   NP-DOW -13.6       2      1     2
NY   NMC01   -4.7       1      1     1
LO   LNB07   -3.5       3      3     3
     LNB09   -2.4       2      2     2
NY   NY-FIB  -2.4       1      1     1
     NMA06   -2.4       1      1     1

EP#3 DD 22.6k 2025-08-08..2025-08-12 total -22.6k  | sessions {'AS': -10.1, 'LO': -5.4, 'NP': -11.0, 'NY': 4.0} | long -9.5k short -13.1k | prior-day range state [1.54, 0.88, 1.0]
               net  trades  stops  lost
sess bk                                
NP   NP-BOND  -9.0       3      0     3
NY   NMA06    -4.2       1      0     1
     NMD03    -3.9       3      2     2
AS   MX16     -2.7       6      3     5
     V3C18d15 -2.6       4      4     4
LO   LNA03    -1.9       2      0     2

EP#4 DD 22.5k 2026-03-24..2026-03-25 total -22.5k  | sessions {'AS': -5.9, 'LO': -1.9, 'NP': -5.3, 'NY': -9.3} | long -31.2k short +8.7k | prior-day range state [1.02, 0.7]
             net  trades  stops  lost
sess bk                              
AS   N0083  -7.0       2      2     2
NP   NP-DOW -4.9       2      1     2
NY   NY-FIB -4.8       4      4     2
     NMD03  -3.6       2      2     2
AS   N0122  -2.4       1      1     1
NP   NPA02  -1.6       5      5     3

EP#5 DD 22.3k 2024-06-22..2024-06-25 total -22.3k  | sessions {'AS': -9.6, 'LO': -1.1, 'NP': -0.4, 'NY': -11.1} | long -14.7k short -7.6k | prior-day range state [0.84, 1.35]
              net  trades  stops  lost
sess bk                               
AS   MX16    -5.4       2      2     2
NY   NMC01   -4.8       1      1     1
NP   NP-BOND -3.9       1      0     1
AS   V3B16   -3.0       2      1     1
NY   NMA06   -2.8       2      1     1
     NY-FIB  -1.8       7      7     2

WORST WEEK -15.9k 2024-02-05..2024-02-11 total -15.9k  | sessions {'AS': -4.6, 'LO': -10.0, 'NP': 2.8, 'NY': -4.1} | long +3.2k short -19.1k | prior-day range state [1.64, 1.0, 1.09, 0.83, 0.47]
             net  trades  stops  lost
sess bk                              
LO   LNH07  -4.1       6      3     5
NP   NPA02  -3.9      16      8    10
LO   LNB09  -3.1       6      3     4
AS   N0083  -3.0       3      1     1
NY   NMD03  -2.4       1      1     1
     NY-FIB -2.3      13      9     5

WORST DAY -23.6k 2025-05-30..2025-05-30 total -23.6k  | sessions {'AS': 2.8, 'LO': -3.4, 'NP': -13.6, 'NY': -9.4} | long -17.7k short -5.9k | prior-day range state [1.42]
              net  trades  stops  lost
sess bk                               
NP   NP-DOW -13.6       2      1     2
NY   NMC01   -4.7       1      1     1
LO   LNB07   -3.5       3      3     3
     LNB09   -2.4       2      2     2
NY   NY-FIB  -2.4       1      1     1
     NMA06   -2.4       1      1     1

```
Reading: the five deepest v100 episodes (24.4k, 23.6k, 22.6k, 22.5k, 22.3k) are the same days as v98 (Jan 2025, 2025-05-30, Mar 2026, Jun 2024) plus a new one (2025-08-08..12: NP-BOND -9.0k with 3 losing trades and 0 full stops (EarlyCut), MX16 -2.7k, V3C18d15 -2.6k, NMD03 / NMA06), because chop (a) cut the NY AM share (NY -10.2k in the Jan 2025 episode vs -11.8k). The worst day (2025-05-30 -23.6k, ratio 1.42 high-range day) is NP-DOW -13.6k (2 trades, 1 full stop) with NMC01 -4.7k, LNB07 / LNB09 -5.9k; the worst week (2024-02-05 -15.9k): London (LNH07 -4.1k, LNB09 -3.1k) -10.0k, NPA02 -3.9k (16 trades, 8 stops), NY-FIB -2.3k (13 trades, 9 stops), short side -19.1k.
## 2 and 3. Re-tests on v100 and chop (a) neighbours (exact rows; vs v100: DD 24.4k, ww -15.9k)
```
v100 +4353k DD 24.4k ww -15.9k wd -23.6k L13 DD 20.7k L26 DD 20.7k score 178.2
| row | income | % v93 | DD | worst week | worst day | L13 DD / L26 DD | score | held-out score / DD | luck |
|---|---|---|---|---|---|---|---|---|---|
| NP-DOW also halved when ratio >= 1.25 | +4259k | 97.8% | 25.1k | -15.9k | -22.0k | 20.7k / 20.7k | 170.0 | 2/10, 4/10 | 28/30 |
| NP-DOW also halved when ratio >= 1.40 | +4273k | 98.2% | 24.4k | -15.9k | -22.0k | 20.7k / 20.7k | 175.0 | 2/10, 6/10 | 28/30 |
| chop (a) control (hook v2) | +4353k | 100.0% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.2 | 0/10, 10/10 | 0/30 |
| chop (a), count restarts at the last winner | +4373k | 100.5% | 26.0k | -17.1k | -23.6k | 21.6k / 22.4k | 168.4 | 4/10, 2/10 | 13/30 |
| chop (a), size 0.34 | +4323k | 99.3% | 24.4k | -15.9k | -22.4k | 20.4k / 20.8k | 177.0 | 4/10, 6/10 | 18/30 |
| chop (a), restart at winner + size 0.34 | +4360k | 100.2% | 26.0k | -17.1k | -23.2k | 21.3k / 23.2k | 167.9 | 4/10, 3/10 | 13/30 |
| chop (a) neighbour: >= 2 opposite | +4395k | 101.0% | 26.0k | -17.6k | -23.6k | 21.6k / 21.6k | 169.2 | 1/10, 1/10 | 14/30 |
| chop neighbour: >= 1 total | +4266k | 98.0% | 25.8k | -15.9k | -23.6k | 19.1k / 20.1k | 165.2 | 1/10, 4/10 | 16/30 |
| chop neighbour: >= 2 total | +4351k | 100.0% | 24.4k | -15.4k | -23.6k | 21.6k / 21.6k | 178.2 | 2/10, 4/10 | 28/30 |
| chop neighbour: >= 3 total | +4380k | 100.6% | 24.8k | -17.6k | -24.8k | 21.6k / 21.6k | 176.4 | 2/10, 2/10 | 23/30 |
| chop (a) + NY-FIB halved when NY AM booked P&L <= -2.5k | +4346k | 99.8% | 24.4k | -15.9k | -23.6k | 19.1k / 20.1k | 178.0 | 0/10, 9/10 | 8/30 |
| chop (a) + NY-FIB halved when NY AM booked P&L <= -5k | +4347k | 99.9% | 24.4k | -15.9k | -23.6k | 20.7k / 20.7k | 178.0 | 0/10, 9/10 | 18/30 |
| MX16 6 -> 5 | +4331k | 99.5% | 24.4k | -15.9k | -23.6k | 20.1k / 20.1k | 177.3 | 2/10, 8/10 | 15/30 |
| MX16 6 -> 4 | +4222k | 97.0% | 23.6k | -16.8k | -23.6k | 20.5k / 20.5k | 178.6 | 4/10, 8/10 | 30/30 |
| MX16 removed | +3961k | 91.0% | 28.8k | -18.5k | -23.6k | 28.8k / 28.8k | 137.3 | 1/10, 5/10 | 30/30 |
WF vs v100 (all / L26 / L13)
  NP-DOW also halved when ratio >= 1.25                          28% / 27% / 15%
  NP-DOW also halved when ratio >= 1.40                          36% / 42% / 31%
  chop (a) control (hook v2)                                     4% / 0% / 0%
  chop (a), count restarts at the last winner                    34% / 54% / 46%
  chop (a), size 0.34                                            54% / 58% / 77%
  chop (a), restart at winner + size 0.34                        33% / 42% / 31%
  chop (a) neighbour: >= 2 opposite                              25% / 23% / 8%
  chop neighbour: >= 1 total                                     30% / 54% / 77%
  chop neighbour: >= 2 total                                     24% / 12% / 15%
  chop neighbour: >= 3 total                                     31% / 31% / 31%
  chop (a) + NY-FIB halved when NY AM booked P&L <= -2.5k        10% / 15% / 23%
  chop (a) + NY-FIB halved when NY AM booked P&L <= -5k          6% / 0% / 0%
  MX16 6 -> 5                                                    45% / 31% / 46%
  MX16 6 -> 4                                                    39% / 38% / 23%
  MX16 removed                                                   33% / 35% / 15%

```
RESULT: nothing improves v100 at income >= 97% with held-out / WF: (2) NP-DOW also halved on high-range days (ratio >= 1.4 / >= 1.25) leaves DD 24.4k / 25.1k and costs 1.8% / 2.2% income (held-out 2/10) and the worst day improves (-23.6k -> -22.0k) only; NY-FIB halved on the NY AM session booked P&L <= -2.5k / -5k changes nothing (DD 24.4k, income -0.1..-0.2%); MX16 6 -> 5 DD 24.4k (99.5%), 6 -> 4 23.6k at 97.0% (held-out 4/10, 8/10, WF 39%, ww -16.8k), MX16 removed 28.8k at 91.0%. (3) neighbours of chop (a): count restarting at the last winner RAISES DD to 26.0k (the halving must persist for the session); >= 2 opposite 26.0k; >= 1 total 25.8k at 98.0%; >= 2 total 24.4k (the same DD, ww -15.4k, held-out 2/10, WF 24%); >= 3 total 24.8k; size 0.34: DD 24.4k at 99.3% (worst day -22.4k, WF 54%, held-out 4/10 and 6/10): no better than 0.5; the window 'NY AM + Asia / London same ET day' cannot be run exactly (separate engine runs). The held-out / WF columns here are against v100 itself (a candidate that only equals v100 reads 0% / 4%).
## 4. Robustness: chop (a) and NP-DOW 0.75 FITTED ON THE FIRST HALF ONLY (2023-09..2025-04-29), judged on the SECOND HALF (2025-04-30..2026-10-31), exact rows
```
first half (2023-09..2025-04-29) picks (DD first at income >= 97%): NY AM = chop opp>=1 (a) ; NY PM = DOW .75 + BOND skip (v98)
SECOND HALF (2025-04-30..2026-10-31) exact rows, income / DD / ww:
  v97 (no rules)                                                         +2474k (100.0% of v97) DD 27.9k ww -10.2k
  stack fitted on the FIRST half only: chop opp>=1 (a) + DOW .75 + BOND skip (v98) +2428k (98.1% of v97) DD 24.7k ww -13.2k
  v98 (DOW .75 + BOND skip)                                              +2472k (99.9% of v97) DD 25.8k ww -10.5k
  v100 = v98 + chop (a) + NPA10                                          +2451k (99.1% of v97) DD 23.6k ww -14.3k
FIRST half for reference (in-sample):
  v97        +1891k DD 27.1k
  fitted     +1871k DD 24.4k
  v98        +1875k DD 26.0k
  v100       +1901k DD 24.4k

```
The first-half fit (DD first at income >= 97%) selects exactly chop (a) and DOW 0.75 + BOND skip from their families (8 NY AM variants, 8 NP variants), and on the unseen second half the fitted stack is DD 24.7k vs 27.9k for v97 (-11.5%) at 98.1% of v97's income; v98 alone 25.8k (-7.5%) and v100 (chop (a) + NPA10) 23.6k (-15.4% vs v97, -8.5% vs v98) at 99.1% income. The caveat: the worst week of the second half is WORSE with chop (a): -14.3k (week of 2025-06-01: v98 -8.9k, a -5.5k difference) vs v97 -10.2k, i.e. the rule halves entries after opposite-side stops and gives back rebound days (36 of 166 weeks are worse than v98 by more than 3k; the five biggest weekly give-ups are 8-16k on best weeks):
```
second-half worst weeks of v100:
             v98  v100  diff
2025-06-01  -8.9 -14.3  -5.5
2026-03-29 -10.2  -9.3   0.9
2026-02-22 -10.5  -8.6   1.9
2026-03-15  -2.1  -4.6  -2.5
biggest weekly losses of the chop+NPA10 stack vs v98 (second half):
             v98  v100  diff
2026-06-14  53.7  38.0 -15.7
2025-10-12  22.6  13.7  -8.8
2026-09-27  68.8  60.5  -8.2
2026-01-25  58.2  51.7  -6.5
weeks in the full history where the stack is worse than v98 by > 3k: 36 of 166

```
Conclusion: v100 still beats v98 out of sample on DD (second half 23.6k vs 25.8k) and the fit on the first half alone picks the same two rules, so the DD cut is not a full-sample artefact; the price is that the second-half worst week is -14.3k vs -8.9k (one week) and a continuing give-back of rebound days (income 99.1-99.9%).
