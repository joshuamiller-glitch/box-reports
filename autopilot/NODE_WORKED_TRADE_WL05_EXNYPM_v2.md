# NODE WORKED TRADE v2 (EX-NYPM, 12 Dec 2026; question 46 resolved by the relay: half sold = floor(lots x 0.5), min 1, never the whole position: 5 lots sells 2, holds 3)
Book NY-NODE: R 90 pts, reference T 30 pts, no target order. Schedule: 0.33 T (10 pts) -> stop -45 pts below entry; WL05 at 0.5 T (15 pts) -> stop = entry; the old 0.667 T arm (20 pts) is the same level, no new move; give-back arm at 0.70 T (21 pts) keep 0.67 of the peak; 1.0 T (30 pts) lock +15 pts. The half sells on the first print at or above 15 pts (every print from v143), market, +1 s, one tick.
Long, 5 lots (cap), fill 21,000.00, stop 20,910.00.
| step | print | event | stop after | lines |
|---|---|---|---|---|
| 1 | 21,000.00 | fill | 20,910.00 | SIZE (plan 18, cap 5, ER step: HIGH 5 / LOW 3), entry |
| 2 | 21,010.00 (+10) | 0.33 T lock | 20,955.00 | stop-change old 20,910 new 20,955 |
| 3 | 21,015.00 (+15) | half: sell 2, hold 3 (about +600: 15 x $20 x 2, before tick and fees); WL05 arms on the same print | 21,000.00 on the next one-second pass | PARTIAL (lots 2, held 3); "WINNER LOCK armed: NY-NODE, rule arm 0.5 T, best 15.0, held seconds <s>, old stop 20,955, new stop 21,000"; stop-change old 20,955 new 21,000 |
| 4 | 21,020.00 (+20) | old 0.667 T arm: same level, no move | 21,000.00 | no stop-change line (one here = a defect) |
| 5 | 21,021.00 (+21) | give-back arms: 0.67 x 21 = 14.07 | about 21,014.00 | stop-change |
| 6 | 21,030.00 (+30) | 1.0 T lock +15; give-back 0.67 x 30 = 20.1 | about 21,020.00 | stop-change |
Exits: (a) fall-back to entry after step 3: the 3 held lots close at about 21,000: 0 on them, trade about +600 minus fees (without WL05 the stop sat at 20,955: 3 lots x -45 x $20 = -2,700, trade -2,100); (b) run to step 6 then reverse: 3 held lots at about 21,020: +20 x $20 x 3 = +1,200, trade about +1,800.
Rows 5-6 are the EX-GATE engine schedule; the live build carries the winner lock at 0.667 T and the checks on every print per the relay's answer 38, the give-back rows are not confirmed live by me.
