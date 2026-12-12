# LIVE BUILD MAP BY BOOK, 7-11 DEC 2026 (EX-LON, 12 Dec 2026; source EXGATE_LIVEWEEK_PERFECT_MANAGER_v3.csv, 252 live trades, build column; structure INFERRED from points per lot and exit words, no leg-level fills; T = engine target from EXGATE_ENGINE_LOCK_AFTER_HALF_v3.csv where the book is in it, else the file target; "old builds" = v114-v135, "v142+" = v142 v147 v151 v152t v153)

BUILDS BY SESSION: Asia 69 trades: old builds 39, v142+ 30; London 45 trades: old builds 33, v142+ 12; NY AM 104 trades: old builds 82, v142+ 22; NY PM 34 trades: old builds 28, v142+ 6

| session | book | build | trades | lots | reached 0.5 T | exit classes (count) | full stops among reach-0.5T | structure shown |
|---|---|---|---|---|---|---|---|---|
| Asia | AS-FADE | v142 | 13 | 3-3 | 4 | {'stop below entry, inside the stop (lock/half)': 7, 'full stop (<= -0.9 R)': 3, 'target all lots': 2, 'stop above entry (ratchet/lock)': 1} | 0 | target on all lots (no half); lock / ratchet stop exits |
| Asia | AS-PNF | v142 | 5 | 9-18 | 4 | {'other word: ReadsTake': 3, 'stop below entry, inside the stop (lock/half)': 2} | 0 | lock / ratchet stop exits |
| Asia | AS-RSI | v142 | 1 | 18-18 | 1 | {'stop above entry (ratchet/lock)': 1} | 0 | lock / ratchet stop exits |
| Asia | KO-FADE | v114 | 3 | 4-4 | 1 | {'full stop (<= -0.9 R)': 2, 'target all lots': 1} | 0 | target on all lots (no half) |
| Asia | KO-FADE | v119 | 1 | 8-8 | 1 | {'target all lots': 1} | 0 | target on all lots (no half) |
| Asia | KO-FADE | v142 | 1 | 3-3 | 0 | {'other word: ReadsOut': 1} | 0 | n/a |
| Asia | KO-FIB | v114 | 10 | 12-24 | 3 | {'full stop (<= -0.9 R)': 8, 'target all lots': 2} | 1 | target on all lots (no half); reached 0.5 T then FULL STOP (no lock) |
| Asia | KO-FIB | v116 | 2 | 12-24 | 1 | {'full stop (<= -0.9 R)': 1, 'target all lots': 1} | 0 | target on all lots (no half) |
| Asia | KO-FIB | v119 | 4 | 12-24 | 2 | {'full stop (<= -0.9 R)': 3, 'target all lots': 1} | 1 | target on all lots (no half); reached 0.5 T then FULL STOP (no lock) |
| Asia | KO-FIB | v142 | 4 | 9-9 | 1 | {'stop above entry (ratchet/lock)': 2, 'stop below entry, inside the stop (lock/half)': 1, 'other word: ReadsTake': 1} | 0 | lock / ratchet stop exits |
| Asia | KO-RVWB | v142 | 6 | 9-18 | 2 | {'stop below entry, inside the stop (lock/half)': 3, 'target all lots': 1, 'other word: ReadsOut': 1, 'other word: NeverWorked': 1} | 0 | target on all lots (no half); lock / ratchet stop exits |
| Asia | KO-V3B16 | v114 | 1 | 6-6 | 1 | {'bell/window': 1} | 0 | n/a |
| Asia | KO-V3B16 | v116 | 1 | 6-6 | 1 | {'bell/window': 1} | 0 | n/a |
| Asia | KO-V3C18 | v114 | 3 | 8-8 | 0 | {'stop below entry, inside the stop (lock/half)': 3} | 0 | lock / ratchet stop exits |
| Asia | KO-V3C18 | v116 | 2 | 8-8 | 1 | {'stop below entry, inside the stop (lock/half)': 1, 'bell/window': 1} | 0 | lock / ratchet stop exits |
| Asia | KO-V3C18 | v119 | 2 | 8-8 | 0 | {'stop below entry, inside the stop (lock/half)': 2} | 0 | lock / ratchet stop exits |
| Asia | KO-VW10 | v114 | 5 | 4-4 | 3 | {'full stop (<= -0.9 R)': 3, 'target after a partial (0.5-0.93 T)': 2} | 1 | half then target; reached 0.5 T then FULL STOP (no lock) |
| Asia | KO-VW10 | v116 | 2 | 4-4 | 1 | {'full stop (<= -0.9 R)': 1, 'target after a partial (0.5-0.93 T)': 1} | 0 | half then target |
| Asia | KO-VW10 | v119 | 1 | 4-4 | 1 | {'target after a partial (0.5-0.93 T)': 1} | 0 | half then target |
| Asia | KO-VW15 | v114 | 1 | 16-16 | 0 | {'full stop (<= -0.9 R)': 1} | 0 | n/a |
| Asia | KO-VW15 | v116 | 1 | 16-16 | 0 | {'full stop (<= -0.9 R)': 1} | 0 | n/a |
| London | KO-LNG03 | v114 | 2 | 4-4 | 1 | {'full stop (<= -0.9 R)': 2} | 1 | reached 0.5 T then FULL STOP (no lock) |
| London | KO-LNG03 | v116 | 3 | 4-4 | 0 | {'full stop (<= -0.9 R)': 3} | 0 | n/a |
| London | KO-LNG03 | v119 | 1 | 4-4 | 0 | {'full stop (<= -0.9 R)': 1} | 0 | n/a |
| London | LO-CRUDE | v142 | 8 | 12-24 | 0 | {'trail': 5, 'stop below entry, inside the stop (lock/half)': 3} | 0 | lock / ratchet stop exits; trail |
| London | LO-IMB | v142 | 4 | 1-3 | 3 | {'stop above entry (ratchet/lock)': 3, 'full stop (<= -0.9 R)': 1} | 0 | lock / ratchet stop exits |
| London | kolna03 | v114 | 1 | 8-8 | 0 | {'full stop (<= -0.9 R)': 1} | 0 | n/a |
| London | kolna03 | v116 | 1 | 8-8 | 1 | {'bell/window': 1} | 0 | n/a |
| London | kolna03 | v119 | 1 | 8-8 | 1 | {'full stop (<= -0.9 R)': 1} | 1 | reached 0.5 T then FULL STOP (no lock) |
| London | kolnb04 | v114 | 1 | 4-4 | 0 | {'full stop (<= -0.9 R)': 1} | 0 | n/a |
| London | kolnb04 | v116 | 1 | 4-4 | 1 | {'target all lots': 1} | 0 | target on all lots (no half) |
| London | kolnb07 | v114 | 4 | 6-6 | 3 | {'full stop (<= -0.9 R)': 2, 'target all lots': 2} | 1 | target on all lots (no half); reached 0.5 T then FULL STOP (no lock) |
| London | kolnb07 | v116 | 2 | 6-6 | 0 | {'full stop (<= -0.9 R)': 2} | 0 | n/a |
| London | kolnb07 | v119 | 1 | 6-6 | 0 | {'full stop (<= -0.9 R)': 1} | 0 | n/a |
| London | kolnb09 | v114 | 2 | 4-4 | 2 | {'target all lots': 2} | 0 | target on all lots (no half) |
| London | kolnb09 | v116 | 1 | 4-4 | 1 | {'full stop (<= -0.9 R)': 1} | 1 | reached 0.5 T then FULL STOP (no lock) |
| London | kolnb09 | v119 | 2 | 4-4 | 1 | {'target all lots': 1, 'full stop (<= -0.9 R)': 1} | 0 | target on all lots (no half) |
| London | kolnb09 | v122 | 1 | 3-3 | 1 | {'target all lots': 1} | 0 | target on all lots (no half) |
| London | kolnc08 | v114 | 1 | 4-4 | 1 | {'bell/window': 1} | 0 | n/a |
| London | kolnc08 | v119 | 1 | 4-4 | 0 | {'full stop (<= -0.9 R)': 1} | 0 | n/a |
| London | kolnh07 | v114 | 5 | 2-2 | 1 | {'full stop (<= -0.9 R)': 3, 'bell/window': 2} | 0 | n/a |
| London | kolnh07 | v116 | 1 | 2-2 | 0 | {'full stop (<= -0.9 R)': 1} | 0 | n/a |
| London | kolnh07 | v119 | 1 | 2-2 | 1 | {'target all lots': 1} | 0 | target on all lots (no half) |
| NY AM | KO-NFA | v114 | 2 | 2-4 | 1 | {'full stop (<= -0.9 R)': 1, 'other word: ExitRatchet': 1} | 0 | n/a |
| NY AM | KO-NFA | v116 | 1 | 2-2 | 1 | {'full stop (<= -0.9 R)': 1} | 1 | reached 0.5 T then FULL STOP (no lock) |
| NY AM | KO-NK2 | v114 | 1 | 2-2 | 1 | {'stop below entry, inside the stop (lock/half)': 1} | 0 | lock / ratchet stop exits |
| NY AM | KO-NK2 | v116 | 1 | 4-4 | 1 | {'target all lots': 1} | 0 | target on all lots (no half) |
| NY AM | KO-NK2 | v124 | 1 | 2-2 | 1 | {'target all lots': 1} | 0 | target on all lots (no half) |
| NY AM | KO-NK2 | v142 | 1 | 2-2 | 1 | {'target all lots': 1} | 0 | target on all lots (no half) |
| NY AM | KO-NMU10 | v114 | 1 | 2-2 | 1 | {'target all lots': 1} | 0 | target on all lots (no half) |
| NY AM | KO-NMU10 | v116 | 1 | 4-4 | 1 | {'full stop (<= -0.9 R)': 1} | 1 | reached 0.5 T then FULL STOP (no lock) |
| NY AM | NY-BLOCK | v124 | 5 | 9-9 | 0 | {'target after a partial (0.5-0.93 T)': 3, 'full stop (<= -0.9 R)': 2} | 0 | half then target |
| NY AM | NY-BOLL | v124 | 1 | 3-3 | 1 | {'target all lots': 1} | 0 | target on all lots (no half) |
| NY AM | NY-BOLL | v142 | 1 | 3-3 | 1 | {'stop below entry, inside the stop (lock/half)': 1} | 0 | lock / ratchet stop exits |
| NY AM | NY-BOLL | v147 | 2 | 3-3 | 2 | {'other word: ReadsTake': 1, 'target all lots': 1} | 0 | target on all lots (no half) |
| NY AM | NY-EMA | v124 | 1 | 3-3 | 1 | {'target all lots': 1} | 0 | target on all lots (no half) |
| NY AM | NY-EMA | v142 | 2 | 3-3 | 1 | {'full stop (<= -0.9 R)': 1, 'other word: Take': 1} | 0 | n/a |
| NY AM | NY-FIB | v114 | 9 | 2-8 | 2 | {'stop above entry (ratchet/lock)': 6, 'bell/window': 2, 'target all lots': 1} | 0 | target on all lots (no half); lock / ratchet stop exits |
| NY AM | NY-FIB | v116 | 2 | 4-8 | 0 | {'stop above entry (ratchet/lock)': 1, 'full stop (<= -0.9 R)': 1} | 0 | lock / ratchet stop exits |
| NY AM | NY-FIB | v124 | 4 | 2-3 | 0 | {'stop above entry (ratchet/lock)': 3, 'full stop (<= -0.9 R)': 1} | 0 | lock / ratchet stop exits |
| NY AM | NY-FIB | v142 | 1 | 3-3 | 0 | {'full stop (<= -0.9 R)': 1} | 0 | n/a |
| NY AM | NY-FIB | v152t | 1 | 6-6 | 0 | {'other word: ReadsOut': 1} | 0 | n/a |
| NY AM | NY-NODE | v124 | 29 | 5-18 | 22 | {'stop above entry (ratchet/lock)': 22, 'full stop (<= -0.9 R)': 4, 'other word: ExitRatchet': 2, 'bell/window': 1} | 0 | lock / ratchet stop exits |
| NY AM | NY-NODE | v142 | 5 | 5-9 | 2 | {'other word: ExitRatchet': 2, 'stop above entry (ratchet/lock)': 2, 'full stop (<= -0.9 R)': 1} | 0 | lock / ratchet stop exits |
| NY AM | NY-NODE | v152t | 2 | 18-18 | 1 | {'other word: ReadsOut': 1, 'stop above entry (ratchet/lock)': 1} | 0 | lock / ratchet stop exits |
| NY AM | NY-OFI | v124 | 3 | 5-9 | 2 | {'stop above entry (ratchet/lock)': 2, 'full stop (<= -0.9 R)': 1} | 0 | lock / ratchet stop exits |
| NY AM | NY-OFI | v151 | 1 | 5-5 | 0 | {'full stop (<= -0.9 R)': 1} | 0 | n/a |
| NY AM | NY-OFI | v152t | 1 | 9-9 | 0 | {'full stop (<= -0.9 R)': 1} | 0 | n/a |
| NY AM | NY-RSI | v124 | 4 | 2-4 | 1 | {'stop above entry (ratchet/lock)': 3, 'full stop (<= -0.9 R)': 1} | 0 | lock / ratchet stop exits |
| NY AM | NY-RSI | v147 | 1 | 1-1 | 0 | {'full stop (<= -0.9 R)': 1} | 0 | n/a |
| NY AM | konma04 | v114 | 3 | 2-2 | 2 | {'stop above entry (ratchet/lock)': 1, 'other word: ExitRatchet': 1, 'full stop (<= -0.9 R)': 1} | 0 | lock / ratchet stop exits |
| NY AM | konma04 | v116 | 3 | 1-2 | 2 | {'stop above entry (ratchet/lock)': 3} | 0 | lock / ratchet stop exits |
| NY AM | konma04 | v124 | 4 | 2-3 | 3 | {'other word: ExitRatchet': 3, 'target all lots': 1} | 0 | target on all lots (no half) |
| NY AM | konma04 | v142 | 3 | 1-2 | 2 | {'stop above entry (ratchet/lock)': 1, 'stop below entry, inside the stop (lock/half)': 1, 'other word: ExitRatchet': 1} | 0 | lock / ratchet stop exits |
| NY AM | konma06 | v114 | 2 | 10-20 | 1 | {'stop below entry, inside the stop (lock/half)': 1, 'full stop (<= -0.9 R)': 1} | 1 | reached 0.5 T then FULL STOP (no lock); lock / ratchet stop exits |
| NY AM | konma06 | v116 | 1 | 20-20 | 0 | {'full stop (<= -0.9 R)': 1} | 0 | n/a |
| NY AM | konmc01 | v116 | 1 | 8-8 | 1 | {'stop above entry (ratchet/lock)': 1} | 0 | lock / ratchet stop exits |
| NY AM | konmc01 | v124 | 1 | 6-6 | 1 | {'target all lots': 1} | 0 | target on all lots (no half) |
| NY AM | konmc01 | v142 | 1 | 6-6 | 0 | {'full stop (<= -0.9 R)': 1} | 0 | n/a |
| NY AM | konmd03 | v116 | 1 | 32-32 | 0 | {'stop below entry, inside the stop (lock/half)': 1} | 0 | lock / ratchet stop exits |
| NY PM | KO-NPA02 | v114 | 6 | 8-8 | 0 | {'stop below entry, inside the stop (lock/half)': 4, 'stop above entry (ratchet/lock)': 1, 'full stop (<= -0.9 R)': 1} | 0 | lock / ratchet stop exits |
| NY PM | KO-NPA02 | v116 | 1 | 8-8 | 1 | {'target after a partial (0.5-0.93 T)': 1} | 0 | half then target |
| NY PM | KO-NPA02 | v117 | 1 | 8-8 | 0 | {'full stop (<= -0.9 R)': 1} | 0 | n/a |
| NY PM | KO-NPA02 | v118 | 2 | 8-8 | 1 | {'stop below entry, inside the stop (lock/half)': 1, 'target after a partial (0.5-0.93 T)': 1} | 0 | half then target; lock / ratchet stop exits |
| NY PM | KO-NPA04 | v114 | 1 | 4-4 | 1 | {'target all lots': 1} | 0 | target on all lots (no half) |
| NY PM | KO-NPA04 | v135 | 1 | 3-3 | 0 | {'stop below entry, inside the stop (lock/half)': 1} | 0 | lock / ratchet stop exits |
| NY PM | KO-NPA10 | v114 | 1 | 4-4 | 0 | {'other word: ExitTimeStop': 1} | 0 | n/a |
| NY PM | KO-NPA10 | v117 | 1 | 8-8 | 1 | {'target all lots': 1} | 0 | target on all lots (no half) |
| NY PM | NP-ATR | v124 | 2 | 9-9 | 0 | {'full stop (<= -0.9 R)': 2} | 0 | n/a |
| NY PM | NP-DELTA | v126 | 1 | 18-18 | 1 | {'target all lots': 1} | 0 | target on all lots (no half) |
| NY PM | NP-DELTA | v127 | 3 | 3-9 | 2 | {'stop above entry (ratchet/lock)': 2, 'stop below entry, inside the stop (lock/half)': 1} | 0 | lock / ratchet stop exits |
| NY PM | NP-DELTA | v135 | 2 | 5-5 | 0 | {'other word: ReadsOut': 1, 'stop below entry, inside the stop (lock/half)': 1} | 0 | lock / ratchet stop exits |
| NY PM | NP-DELTA | v152t | 1 | 9-9 | 1 | {'other word: ReadsTake': 1} | 0 | n/a |
| NY PM | NP-DELTA | v153 | 4 | 3-9 | 2 | {'target all lots': 2, 'other word: Exittighten': 1, 'stop below entry, inside the stop (lock/half)': 1} | 0 | target on all lots (no half); lock / ratchet stop exits |
| NY PM | NP-DOW | v114 | 2 | 6-6 | 2 | {'stop above entry (ratchet/lock)': 2} | 0 | lock / ratchet stop exits |
| NY PM | NP-DOW | v116 | 1 | 6-6 | 1 | {'stop above entry (ratchet/lock)': 1} | 0 | lock / ratchet stop exits |
| NY PM | NP-DOW | v117 | 1 | 12-12 | 1 | {'other word: ExitRatchet': 1} | 0 | n/a |
| NY PM | NP-DOW | v124 | 1 | 9-9 | 1 | {'stop above entry (ratchet/lock)': 1} | 0 | lock / ratchet stop exits |
| NY PM | NP-DOW | v126 | 1 | 9-9 | 1 | {'stop above entry (ratchet/lock)': 1} | 0 | lock / ratchet stop exits |
| NY PM | NP-DOW | v153 | 1 | 6-6 | 0 | {'other word: ReadsOut': 1} | 0 | n/a |

SUNDAY OPEN (the build list, SUNDAY_BUILD_LIST_FINAL_v10u.md, check (e)): "nothing else changed: the exit words of every book unchanged from the v153 mix" and the cap / clip / pair are added on top (the checklist expects build v160 on the load line). The list does NOT say which build each book runs now; a book still on an old build (v114-v135) shows plain bracket exits (stop at -R, target at +T on all lots, bell) unless the v160 install replaces its exit structure. QUESTION FOR THE RELAY (35b): is every book at the Sunday open on the v142+ exit structure (half at 0.5 T, lock, ratchet / trail)? If the old builds stay on KO-FIB, KO-FADE, kolnb09 and the NY books, the exact engine rows (WL05, HC60, pair) are NOT the live structure for them.