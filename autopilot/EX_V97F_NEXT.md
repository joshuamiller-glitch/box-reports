# EX_V97F_NEXT (EX-FIT, 4 Dec 2026): v97F = v97 + NP-DOW half size when the prior-day range ratio <= 0.75 + NP-BOND no entries from 15:00 ET

v97F (exact TG, sets Asia TL3_EXF_R182_AS_B16_EXG_TG + London TL3_EXS_SN1_LO_TG + NY AM TL3_EXF_R90_NY_f2d16n0_SN_TG + NP TL3_EXF_R220_NP_DOW75_BONDskip_TG): +4,347k / DD 26.0k / ww -17.6k / wd -25.8k (EX_V97_NEXT.md). Code code/ex_fit/r230_replay.py.
## 1. Why halving NP-BOND from 15:00 ET gave an identical row
The BOND event file (R2_NPBOND4.parquet) is not a flat 4-lot file: 1,000 of its 1,861 events are ALREADY 2-lot (the R2 build sizes the late-session entries at half) and only 861 are 4-lot. All 200 BOND trades from 15:00 ET in v97 are 2-lot events (1 lot after the sizer's 0.5 factor on weak days: 161 trades at 1 lot, 39 at 2 lots). My 'halve' rule set the late events to round(first-event lots / 2) = 2, so it changed only 59 late 4-lot events, and those 59 produce no trade (day halts / stack caps / BOOK X = 3 close: the events are not traded), hence the identical row. The engine DOES honour per-event lots (NP-DOW 6 -> 3 changed the row, and the trades show 1 / 2 / 4 lots): a live half-size on BOND would work; it is just already half-size after 15:00 ET. The only untested form is a quarter-size / skip: skip (done) is the rule.
## 2. The prior-day-range state (low <= 0.75 and its inverse high >= 1.25 / 1.4) and the day-state dials as SIZE dials on every book, replayed on the v97F trade lists
Dials per book (20 books of the four sessions): low-range <= 0.75 (21% of days), high-range >= 1.25 (27%) and >= 1.4 (20%), whole-book day P&L before the entry <= -5k, >= +5k, >= +10k, book day P&L before entry <= -1.5k / -3k; half (weight 0.5) or skip, 268 variants. Replay, label: trade net x weight (not an exact engine run; the ones that pass would be re-run exactly). The two DD windows of v97 (2025-05-15..16, 2024-11-11..17) are the ones the NP-DOW low-range rule already cut.
```
v97F base +4347k DD 26.0k ww -17.6k wd -25.8k
state: share <=0.75 21%, >=1.25 27%, >=1.4 20%
15 of 268 dial variants lower DD at income >= 97%
| book | dial | action | n | income | % | DD | ww | wd | held-out | luck | WF |
|---|---|---|---|---|---|---|---|---|---|---|---|

0 pass held-out >= 7/8, WF >= 58%, luck >= 27

ALL 15 dial variants that lower DD at income >= 97% (replay on v97F), with gates:
AS MX02 | low<=0.75 half | n 223 | +4335k (99.7%) | DD 25.8k | ww -17.5k | held-out 6/10, 10/10 | luck 29/30 | WF 54% / 81% / 85%
AS MX02 | low<=0.75 skip | n 223 | +4322k (99.4%) | DD 25.8k | ww -17.5k | held-out 3/10, 10/10 | luck 30/30 | WF 52% / 81% / 85%
AS N0122 | low<=0.75 half | n 93 | +4343k (99.9%) | DD 25.8k | ww -17.6k | held-out 8/10, 10/10 | luck 30/30 | WF 46% / 62% / 85%
AS N0122 | low<=0.75 skip | n 93 | +4339k (99.8%) | DD 25.8k | ww -17.6k | held-out 7/10, 10/10 | luck 30/30 | WF 46% / 62% / 85%
AS N0122 | day-P&L-so-far<=-5k half | n 30 | +4336k (99.7%) | DD 25.8k | ww -17.6k | held-out 5/10, 9/10 | luck 29/30 | WF 31% / 19% / 31%
AS N0122 | day-P&L-so-far<=-5k skip | n 30 | +4325k (99.5%) | DD 25.8k | ww -17.6k | held-out 4/10, 9/10 | luck 29/30 | WF 28% / 15% / 23%
NP NP-DOW | low<=0.75 half | n 258 | +4337k (99.8%) | DD 25.8k | ww -17.6k | held-out 8/10, 10/10 | luck 29/30 | WF 51% / 62% / 85%
NP NP-DOW | low<=0.75 skip | n 258 | +4326k (99.5%) | DD 25.8k | ww -17.6k | held-out 7/10, 10/10 | luck 30/30 | WF 49% / 58% / 85%
NP NPA02 | low<=0.75 half | n 235 | +4339k (99.8%) | DD 25.8k | ww -17.1k | held-out 6/10, 8/10 | luck 29/30 | WF 30% / 12% / 15%
NY NMA04 | low<=0.75 half | n 311 | +4335k (99.7%) | DD 25.8k | ww -17.0k | held-out 4/10, 8/10 | luck 29/30 | WF 34% / 35% / 15%
NY NMA06 | low<=0.75 half | n 154 | +4298k (98.9%) | DD 25.8k | ww -19.0k | held-out 3/10, 10/10 | luck 30/30 | WF 48% / 62% / 54%
NY NMC01 | low<=0.75 half | n 119 | +4315k (99.3%) | DD 25.8k | ww -18.8k | held-out 1/10, 9/10 | luck 30/30 | WF 31% / 27% / 31%
NY NMC01 | day-P&L-so-far<=-5k half | n 66 | +4348k (100.0%) | DD 25.8k | ww -17.6k | held-out 6/10, 8/10 | luck 30/30 | WF 46% / 50% / 38%
NY NY-FIB | low<=0.75 half | n 516 | +4286k (98.6%) | DD 25.8k | ww -16.7k | held-out 2/10, 10/10 | luck 29/30 | WF 36% / 35% / 38%
NY NY-FIB | day-P&L-so-far<=-5k half | n 246 | +4344k (99.9%) | DD 25.8k | ww -15.5k | held-out 9/10, 10/10 | luck 29/30 | WF 43% / 58% / 92%

```
RESULT: NOTHING passes. 15 of the 268 dial variants lower DD at income >= 97% and each lowers it only from 26.0k to 25.8k (-0.2k, the same single day-window shift) and none passes held-out >= 7 and 8, equal-DD WF >= 58% and luck >= 27 together (best: NP-DOW low-range half again 8/10, 10/10 but WF 51%; the NP-DOW rule is already in v97F). The size dials on the high-range days (the inverse state) lower nothing at income >= 97%. The only visible effect is on the worst week: NY-FIB halved when the whole-book day P&L before entry <= -5k: ww -17.6k -> -15.5k, held-out 9/10, 10/10, luck 29, but DD 25.8k and WF 43% (L26 58%, L13 92%): a lead for the worst week, not validated.
## 3. Second and third deepest episodes of v97F (anatomy by book, exact trade lists)
```
v97F: whole-book DD 26.0k; five deepest distinct episodes:

#1  2025-01-17 .. 2025-01-21  DD 26.0k | sessions {'AS': -6.3, 'LO': -5.1, 'NP': -2.7, 'NY': -11.8} | long -13.0k short -13.0k | loss hours ET {9: -9.5, 19: -7.2, 2: -6.0} | prior-day range state on those days [0.63]
             net  trades  stops  losers
sess bk                                
NY   NMC01  -5.5       2      1       2
AS   MX16   -5.4       3      3       3
NY   NMA06  -3.6       1      1       1
     NY-FIB -2.6       5      4       2
LO   LNB04  -2.4       1      0       1
NP   NPA02  -1.9       2      2       2
LO   LNC08  -1.8       1      0       1

#2  2025-05-29 .. 2025-05-30  DD 25.8k | sessions {'AS': 2.8, 'LO': -3.4, 'NP': -14.6, 'NY': -10.6} | long -18.7k short -7.1k | loss hours ET {9: -10.6, 12: -8.8, 13: -5.8} | prior-day range state on those days [1.42]
              net  trades  stops  losers
sess bk                                 
NP   NP-DOW -13.6       2      1       2
NY   NMC01   -4.7       1      1       1
     NMA06   -3.6       1      1       1
LO   LNB07   -3.5       3      3       3
     LNB09   -2.4       2      2       2
NY   NY-FIB  -2.4       1      1       1
NP   NPA02   -1.0       1      1       1

#3  2026-03-23 .. 2026-03-25  DD 25.4k | sessions {'AS': -5.9, 'LO': -1.9, 'NP': -6.5, 'NY': -11.0} | long -31.2k short +5.8k | loss hours ET {9: -10.7, 19: -8.2, 20: -5.5} | prior-day range state on those days [1.02, 0.7]
             net  trades  stops  losers
sess bk                                
AS   N0083  -7.0       2      2       2
NP   NP-DOW -4.9       2      1       2
NY   NMD03  -4.8       2      2       2
     NY-FIB -4.8       4      4       2
AS   N0122  -2.4       1      1       1
NP   NPA02  -1.6       5      5       3
LO   LNH07  -1.2       3      2       2

#4  2024-06-21 .. 2024-06-25  DD 24.2k | sessions {'AS': -9.6, 'LO': -1.1, 'NP': -1.2, 'NY': -12.2} | long -15.5k short -8.8k | loss hours ET {9: -10.7, 21: -8.8, 10: -5.8} | prior-day range state on those days [0.84, 1.35]
              net  trades  stops  losers
sess bk                                 
AS   MX16    -5.4       2      2       2
NY   NMC01   -4.8       1      1       1
NP   NP-BOND -3.9       1      0       1
AS   V3B16   -3.0       2      1       1
NY   NMA06   -2.8       2      1       1
     NMD03   -2.2       1      1       1
     NY-FIB  -1.8       7      7       2

#5  2024-03-15 .. 2024-04-01  DD 24.1k | sessions {'AS': -2.1, 'LO': -3.3, 'NP': -6.8, 'NY': -11.9} | long -7.5k short -16.6k | loss hours ET {9: -30.2, 19: -13.5, 12: -10.0} | prior-day range state on those days [0.8, 0.79, 1.15, 1.2, 0.76, 0.66]
              net  trades  stops  losers
sess bk                                 
NY   NMC01  -12.5       6      1       6
NP   NP-DOW -11.2      12      7       7
LO   LNA03   -5.7       4      0       4
AS   MX02    -3.6      10      1       7
NY   NY-FIB  -3.0      20      8      10
     NMA06   -2.2      10      2       6
AS   N0122   -1.6       4      1       3

```
Reading: v97F's deepest episode is now 2025-01-17..21 (26.0k; NY AM NMC01 -5.5k, MX16 -5.4k, NMA06 -3.6k, NY-FIB -2.6k; two-way chop at ratio 0.63, a low-range state): the NP-DOW rule already removed the 2025-05 NP episode (now #2 at 25.8k: NP-DOW -13.6k on 2025-05-30 at ratio 1.42, a HIGH-range day, so the low-range rule cannot catch it; NMC01 -4.7k, NMA06 -3.6k, LNB07 -3.5k, LNB09 -2.4k on the same day); #3 2026-03-23..25 (25.4k; long side -31.2k: N0083 -7.0k, NP-DOW -4.9k, NMD03 -4.8k, NY-FIB -4.8k after a gap day). The tests above cover these books (all 20 x the 8 dials): none lowers the episodes at income >= 97% with held-out / WF; MX16 / NMC01 / NMA06 appear in three of the five episodes without a state that separates the bad days (the BAD-rate anatomy in EX_V97_NEXT.md: flat).
## Conclusion
v97F is at a local optimum for entry-state size dials: DD 26.0k; further dials by prior-day range, day P&L or book P&L give at most -0.2k and fail the gates. What remains are the NMC01 / MX16 / NMA06 clusters (Jan 2025, Mar 2024, Jun 2024) that no day-state separates; the next levers would have to be new books or exit-side rules (EX-GATE's time-decay tightening), not entry-state sizing.
