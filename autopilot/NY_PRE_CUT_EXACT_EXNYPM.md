# NY pre-half exits, exact-trained on EX-GATE v3 (EX-NYPM, 13 Dec 2026; exact K10 yardstick, not path)
Tables: EXGATE_STEPS_NY_{AM,PM}_v3, steps 60/180/600 s. Our labelled history is 2024-07-01 on (EX-GATE's v3 trade lists reach 2023-04 for some books; 2023-04..2024-06 labels are not built on my side yet). Rolling unseen months (expanding fit, HL6, vote 2 of 3, first step that votes) and the last 8 weeks held out; entries are acts / exact gain in dollars at K10.
| set | rolling LOW | rolling MEDIUM | rolling HIGH | last8 LOW | last8 MEDIUM |
|---|---|---|---|---|---|
| NYAM tighten_pre -0.5R | 248 / +23,975 | 616 / -48,175 | 1,361 / +3,285 | 7 / -7,780 | 18 / +1,495 |
| NYAM tighten_pre -0.25R | 216 / -54,480 | 555 / -68,515 | 1,396 / -154,020 | 3 / -9,530 | 12 / -11,570 |
| NYAM cut_half | 271 / -25,220 | 662 / -54,560 | 1,444 / -92,835 | 6 / -5,945 | 10 / -3,070 |
| NYPM tighten_pre -0.5R | 149 / +11,790 | 363 / -11,491 | 785 / +7,336 | 10 / -8,140 | 17 / -12,605 |
| NYPM tighten_pre -0.25R | 136 / -9,835 | 308 / +31,865 | 748 / +10,559 | 11 / -27,040 | 26 / -20,378 |
| NYPM cut_half | 135 / -9,985 | 332 / -48,646 | 777 / -102,614 | 13 / -20,140 | 31 / -16,605 |
Reading: no pre-half set is positive in both the rolling and the last-8-weeks window at any dial; the mean exact target is negative (acting at every step loses). The six sets ship at LOW with the note "reads about like nothing: LOW" (default dial LOW; the relay can leave them OFF). Folder: bundle_allsession_ny_v3.
