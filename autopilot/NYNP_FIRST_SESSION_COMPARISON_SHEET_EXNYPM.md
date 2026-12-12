# NY / NP FIRST-SESSION COMPARISON SHEET (EX-NYPM, 12 Dec 2026; for the first live NY AM (Mon 14 Dec) and NY PM sessions; sources: 32 weeks of engine legs (path, live lots: counts and shares), the live week 7-11 Dec (exit words), the relay answers of 1815Z (sizer thresholds, print mark, WL05 form); chain level: dollars not quoted)

## SESSION CLOCKS (Dec = standard time: ET = UTC-5, Mountain MST = UTC-7)
- NY AM window and NY-NODE window: 09:30-10:00 ET = 14:30-15:00 UTC = 07:30-08:00 MST (NODE entries only in that half hour, at most 5 a session); other NY AM books enter from the 09:30 ET open (14:30Z / 07:30 MST) to about 11:30 ET (16:30Z / 09:30 MST); the Friday 10:00 ET bell = 15:00Z = 08:00 MST closes the NODE window (exit word Bell).
- NY PM books (NP-DELTA, NP-DOW, NP-BOND, KO-NPA04): entries 12:00 - 16:00 ET = 17:00 - 21:00 UTC = 10:00 - 14:00 MST.
- Sizer: ER(20) on the last closed 5-minute NQ bar: NY AM threshold 0.30, NY PM 0.40: HIGH if ER >= threshold, else LOW = half (round half up, min 1); then the dollar cap 10k (v158+): lots = max(1, min(plan, floor(10000 / (stop x 20)))).

## PER BOOK (32 weeks of legs; entries per day = per trading day on which the book traded; p10-p90 across those days)
| book | session | entry hours ET (10th-90th pct) | trades per active day: mean (p10-p90) | active days of 160 | HIGH share | lots HIGH / LOW (plan) | cap-10k lots | exit words, engine legs (share) | live week 7-11 Dec exit words |
|---|---|---|---|---|---|---|---|---|---|
| NY-NODE | NY AM | 9.5 - 11.2 | 5.0 (1-9) | 115 | 33% | 18 / 9 | 5 | Stop 97%, UWTime 2%, ExAlgoAll_tstop 1% | Stop 30, ExitRatchet 4, Bell 1, ReadsOut 1 |
| NY-OFI | NY AM | 9.6 - 11.5 | 2.3 (1-4) | 132 | 37% | 9 / 5 | 8 | Stop 90%, UWTime 7%, ExAlgoAll_neverworked 3%, ExAlgoAll_uwclock 0% | Stop 5 |
| NY-BOLL | NY AM | 9.6 - 11.7 | 1.4 (1-2) | 61 | 28% | 6 / 3 | 4 | Stop 40%, Target 38%, UWTime 18%, ExAlgoAll_neverworked 2% | Target 2, Stop 1, ReadsTake 1 |
| NY-EMA | NY AM | 9.6 - 11.3 | 1.8 (1-3) | 64 | 10% | 6 / 3 | 6 | Stop 50%, Target 47%, UWTime 4% | Target 1, Stop 1, Take 1 |
| NY-FIB | NY AM | 9.6 - 10.8 | 3.2 (1-6) | 150 | 36% | 6 / 2 | 4 | Stop 90%, UWTime 9%, ExAlgoAll_tstop 1%, Target 1% | Stop 13, Bell 2, Target 1, ReadsOut 1 |
| konma04 | NY AM | 9.6 - 11.5 | 2.5 (1-5) | 111 | 20% | 3 / 1 | 3 | Stop 82%, Target 7%, ExAlgoAll_neverworked 5%, UWTime 3% | Stop 7, ExitRatchet 5, Target 1 |
| konmc01 | NY AM | 9.5 - 11.3 | 1.3 (1-2) | 81 | 25% | 12 / 3 | 4 | Stop 51%, Target 36%, UWTime 7%, ExAlgoAll_neverworked 5% | Stop 2, Target 1 |
| KO-NK2 | NY AM | 9.6 - 10.3 | 1.1 (1-1) | 105 | 33% | 3 / 2 | 3 | Target 52%, Stop 38%, ExAlgoAll_uwclock 6%, ExAlgoAll_neverworked 4% | Target 3, Stop 1 |
| NP-DELTA | NY PM | 12.2 - 15.7 | 2.2 (1-4) | 153 | 16% | 18 / 9 | 8 | Stop 47%, Target 32%, UWTime 10%, ExAlgoAll_neverworked 8% | Stop 5, Target 3, ReadsOut 1, ReadsTake 1, Exittighten 1 |
| NP-DOW | NY PM | 12.0 - 15.3 | 1.7 (1-3) | 103 | 15% | 18 / 5 | 6 | Stop 86%, ExAlgoAll_uwclock 6%, ExAlgoAll_neverworked 4%, ExAlgoAll_noprog 2% | Stop 5, ExitRatchet 1, ReadsOut 1 |
| NP-BOND | NY PM | 12.1 - 14.7 | 1.8 (1-3) | 63 | 21% | 12 / 3 | 4 | Stop 57%, UWTime 18%, EarlyCut 13%, ExAlgoAll_neverworked 8% | - |
| KO-NPA04 | NY PM | 12.4 - 15.4 | 1.9 (1-3) | 103 | 8% | 6 / 3 | 6 | Stop 65%, Target 27%, ExAlgoAll_neverworked 5%, ExAlgoAll_uwclock 3% | Target 1, Stop 1 |

## WL05 (the winner lock arm moved 0.667 T -> 0.5 T, keep 0: stop to ENTRY once the PRINT best reaches 0.5 x reference T): ON BOOKS and what an event looks like
| book | reference T (pts) | arm (pts of print best) | stop moves to | share of trades where WL05 matters (touched entry after arming) | median seconds from the fill to the touch | exact 32-week gain (confidence) |
|---|---|---|---|---|---|---|
| NY-NODE | 30 | 15.0 | entry | 13% (75 of 574) | not computed | +30.8k (firm) |
| NY-OFI | 60 | 30.0 | entry | 13% (39 of 306) | not computed | +25.8k (firm) |
| NY-BOLL | 60 | 30.0 | entry | 28% (24 of 85) | not computed | +12.1k (low) |
| NP-DOW | 40 | 20.0 | entry | 15% (26 of 175) | not computed | +10.9k (low) |
| NP-DELTA | 60 | 30.0 | entry | 20% (70 of 343) | not computed | +6.8k (low) |
| kolnb09 (London, EX-LON) | see his sheet | 0.5 T | entry | - | - | +12.3k exact (history negative) |

## WHAT A WL05 EVENT LOOKS LIKE IN THE LOG: (1) the trade prints a profit of at least the arm (NODE +15 pts, OFI +30, BOLL +30, DOW +20, DELTA +30) on a print; the half is sold on that first print at or above 0.5 x reference T (v143+: checked every print); (2) at the next one-second manager pass the working stop order is moved to the average entry price (tick-rounded) if it is below it; (3) later a STOP exit at about the entry price (per-lot result about 0 to -0.5 pts after the half is in the average): exit word Stop at a per-lot result near zero or slightly negative (-0.25 pt slippage in the replay) after a best of at least the arm; the half sold earlier makes the trade average positive.

## NORMAL vs ABNORMAL (from the 32 weeks of legs and the live week; chain level)
- NORMAL: NODE: the engine legs show 1-9 entries a day (mean 5.0) from 09:30 to about 11:10 ET (10th-90th percentile 09:30-11:12); the live window rule (09:30-10:00 ET only, at most 5 a session; relay question 23) is NOT in the legs: if it is live, expect at most 5 NODE entries before 10:00 ET; lots mostly at 9 (LOW) or 18 (HIGH) lots before the cap and 5 lots with the cap; the HIGH share on NODE 33%, OFI 37%, DELTA 16%; a WL05 event on roughly 1 trade in 10-15 on NODE and 1 in 8 on OFI (shares above); exit words mostly Stop (the engine legs show 80-90 percent Stop on most books), a few Target (NY-BOLL, NY-EMA, konma04, KO-NK2 have targets), Bell on the NODE window close, ExitRatchet on NODE / DOW / konma04, UWTime and the ExAlgoAll_* clock exits on the books with a clock.
- ABNORMAL: (a) a trade that prints at least the arm and then closes at or below -0.5 R with exit word Stop: the lock did not act (v124 had this; a current-build occurrence is a defect); (b) a NODE trade with the half missing after a print of 15 pts (build v143+ should show it); (c) lots that do not match ER: HIGH lots with ER below the threshold (NY AM 0.30, NY PM 0.40) or the reverse, other than the rare x0.5 third size; (d) lots above the cap-10k table (NODE 5, OFI 8, BOLL 4, DOW 6, DELTA 8, BOND 4) on a v158+ build; (e) IF the NODE window rule is live: more than 5 NODE entries in a session or an entry outside 09:30-10:00 ET (the engine legs would not show this: they run to about 11:10 ET); (g) a day with three or more full stops on the NY books (the pooled worst days; see 0b2d).
- LOG LINES TO CHECK on the first sessions: the SIZE line (plan, ER half, other cuts, cap, final lots; from v158), the working stop level per second (not logged today: question 36 / 0b4f), the half sale price and second, the WL05 move second and price.