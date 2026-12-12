# NODE WINDOW RULE: LIVE CHECK (EX-NYPM, 12 Dec 2026; the 36 live NODE trades of 7-11 Dec (EXGATE_LIVEWEEK_PERFECT_MANAGER_v3.csv entry_utc, ET = UTC-5); the rule asked about: NODE entries only 09:30-10:00 ET and at most 5 a session)

| day (ET) | NODE entries | before 10:00 ET | at or after 10:00 ET | first entry | last entry | builds |
|---|---|---|---|---|---|---|
| Fri 2026-12-11 | 7 | 5 | 2 | 09:30:24 | 11:50:10 | v142,v152t |
| Thu 2026-12-10 | 29 | 7 | 22 | 09:30:47 | 11:56:59 | v124 |

RESULT: THE WINDOW RULE WAS NOT LIVE in the builds that traded. THURSDAY 10 Dec (v124): 29 NODE entries, 7 before 10:00 ET and 22 at or after 10:00 ET, the last at 11:56:59 ET. FRIDAY 11 Dec (v142 / v152t): 7 NODE entries, 5 before 10:00 ET and 2 after, the last at 11:50:10 ET. More than 5 entries on both days (29 and 7). Monday to Wednesday: no NODE trades in the live file. The 32-week legs show NODE entries to about 11:12 ET (90th percentile) with 1-9 entries a day: the live builds behave like the legs, NOT like a 09:30-10:00 window with a cap of 5. If the window rule is a v160+ item it did not exist in v124 / v142 / v152t. A 10:00 ET time exit DOES exist (exit word Bell: trade 170 on Thursday, entry 16:56:59Z + 188 s = 17:00:07Z = 10:00:07 ET): the Bell is a window-close EXIT, not an entry block.

## NY PM books: which trade in the NY PM window (live week and legs)
| book | live entries 7-11 Dec (ET) | legs: entry hours ET 10th-90th pct | clock-like entries? |
|---|---|---|---|
| NP-DELTA | 13:01, 14:01, 14:37, 14:55, 15:39, 15:48 (Thu); 13:15, 14:01, 15:15, 15:31, 15:39 (Fri) | 12.2 - 15.7 | most common entry minutes in the legs: 15:59 (12), 12:01 (4), 15:51 (4), 12:09 (4) |
| NP-DOW | 12:00, 15:00 (Tue); 12:00, 14:30 (Wed); 12:00, 13:30 (Thu); 14:30 (Fri) | 12.0 - 15.3 | most common entry minutes in the legs: 12:00 (31), 12:30 (29), 13:30 (28), 13:00 (22) |
| KO-NPA04 | 13:09 (Mon), 15:33 (Thu) | 12.4 - 15.4 | most common entry minutes in the legs: 15:03 (8), 13:42 (7), 14:27 (6), 15:51 (6) |
| NP-BOND | none live this week | 12.1 - 14.7 | most common entry minutes in the legs: 12:02 (6), 12:49 (4), 14:22 (3), 12:32 (3) |

READ: NP-DOW trades on the clock (12:00, 12:30?, 14:30, 15:00 ET: the live week shows 12:00 ET three days out of four and 14:30 / 15:00 / 13:30): a fixed-time book; NP-DELTA and KO-NPA04 enter on signals (13:01 - 15:48 ET); NP-BOND did not trade live. The NY PM window is 12:00 - 16:00 ET = 17:00 - 21:00 UTC = 10:00 - 14:00 MST in December.