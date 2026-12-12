EX-LON BRACKET AUDIT (12 Dec; my ten books vs the relay table, and vs the live exit points of the public file)

| book | relay table (stop / target / lots) | mine (stop / target / plan lots) | live exits seen (stop pts; target pts; n) | verdict |
|---|---|---|---|---|
| AS-RSI | 60/60/18 | 60 / 60 / 18 | stop 21 (3); target 60/60 (4); words {'Target': 4, 'Stop': 3, 'GiveBack': 1, 'Bell': 1, 'Take': 1} | same |
| LO-CRUDE | 90/30/24 | 90 / 30 / 24 | stop -91 (5); target 30/30 (6); words {'Target': 6, 'Stop': 5, 'Trail': 5} | same |
| AS-PNF | 45/none(45 ref)/18 | 45 / none (45 ref), stop-only / 18 | stop -45 (7); target - (0); words {'Take': 13, 'Stop': 7, 'ReadsTake': 3, 'Cut': 1} | DIFFERS: live has no target order but 16 of 24 exits are "Take"/"ReadsTake" at +19..+40 (median +23) after best >= ~24: a manager take; stop -45 matches. My stop-only (and trailing 45) is NOT the live exit: re-run below with a take rule (arm best >= 24, exit at best - 5) |
| AS-FADE | 45/45/3 | 45 / 45 / 3 | stop -46 (14); target 39/45 (7); words {'Stop': 14, 'Target': 7} | same |
| LO-BOND | 120/none(60 ref)/6 | 120 / 60 / 6 | stop -121 (2); target 60/60 (2); words {'Target': 2, 'Stop': 2, 'Bell': 2} | DIFFERS: live has +60 Target and -120 stop: MY 120/60 IS RIGHT, the table "none (60 ref)" is wrong or a manager target |
| KO-RVWB | 60/60/18 | 60 / 60 / 18 | stop -30 (3); target 46/60 (2); words {'Stop': 3, 'Target': 2, 'ReadsOut': 1, 'NeverWorked': 1} | same |
| KO-FIB | 30/120/18 | 30 / 120 / 18 | stop -32 (23); target 120/120 (7); words {'Stop': 23, 'Target': 7, 'Bell': 1, 'ReadsTake': 1} | same |
| KO-FADE | 60/120/6 | 60 / 120 / 6 | stop -62 (3); target 120/120 (2); words {'Stop': 3, 'Target': 2, 'ReadsOut': 1} | same |
| kolnb09 | 60/40/6 | 60 / 40 / 6 | stop -61 (4); target 40/40 (8); words {'Target': 8, 'Stop': 4} | same |
| KO-V3B16 | 60/60/9 | 60 / 60 / 9 | stop - (0); target - (0); words {'Bell': 2} | same |
| LO-IMB | 45/none/3 | not in my ten (no tape list) | stop -45; target +45 (2 fills); 13 fills | DIFFERS: live has a +45 Target: table "none" is wrong or a manager target |
RE-RUN OF THE RECIPE ROWS WITH THE AS-PNF EXIT CHANGED (tape, ten books together, 12 months; cells largest / full-stop$ / worst day / max DD / income, k; AS-PNF rows = the book inside the ten-book run):

stop-only (OLD base)                           cap alone                    ALL TEN -10.0 / -18771 / -158.8 / 694 / +3748 | AS-PNF -10.0 / -3832 / -75.1 / 212 / +504 (n=612)
stop-only (OLD base)                           recipe cap+clip+S3+T1(-R/2)  ALL TEN -10.0 / -12672 / -102.5 / 334 / +3194 | AS-PNF -10.0 / -2394 / -44.7 / 147 / +399 (n=612)
trailing 45                                    cap alone                    ALL TEN -10.0 / -15178 / -209.8 / 604 / +3973 | AS-PNF -10.0 / -239 / -73.0 / 156 / +729 (n=1232)
trailing 45                                    recipe cap+clip+S3+T1(-R/2)  ALL TEN -10.0 / -10433 / -124.9 / 312 / +3361 | AS-PNF -10.0 / -153 / -46.1 / 96 / +557 (n=1232)
take: arm 24, exit best-5 (NEW, fits live)     cap alone                    ALL TEN -10.0 / -16770 / -131.3 / 539 / +3523 | AS-PNF -10.0 / -1831 / -39.8 / 110 / +279 (n=612)
take: arm 24, exit best-5 (NEW, fits live)     recipe cap+clip+S3+T1(-R/2)  ALL TEN -10.0 / -11479 / -75.8 / 294 / +2861 | AS-PNF -10.0 / -1199 / -31.0 / 100 / +67 (n=612)
