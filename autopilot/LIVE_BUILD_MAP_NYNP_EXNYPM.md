# LIVE BUILD MAP, NY / NP BOOKS (EX-NYPM, 12 Dec 2026; fills: WOPS_LIVE_CROSS_TRADES.csv 24 Nov - 4 Dec (74 trades) + EXGATE_LIVEWEEK_PERFECT_MANAGER_v3.csv 7-11 Dec (105 trades); 12 books; structure INFERRED from per-lot results and exit words: armed = fill best >= 0.33 T; armed-then-full-stop = armed and result <= -0.9 R (the engine would have stopped at -0.5 R at the latest); stop at profit = exit word Stop with a positive per-lot result (a lock / ratchet / give-back resting stop acting))

## By era
| era | trades | builds | armed 0.33 T | armed then full stop | Stop at a profit | ExitRatchet | Target |
|---|---|---|---|---|---|---|---|
| v22-v53 | 42 | v22,v31,v34,v35,v39,v47,v49,v50,v53 | 33 | 6 | 17 | 0 | 12 |
| v74-v91 | 18 | v74,v79,v89,v91 | 14 | 1 | 12 | 0 | 0 |
| v114-v124 | 84 | v92,v105,v106,v108,v114,v116,v117,v124 | 66 | 2 | 51 | 9 | 11 |
| v125-v153 | 35 | v126,v127,v135,v142,v147,v151,v152t,v153 | 22 | 0 | 7 | 3 | 5 |

## By build
| build | trades | armed 0.33 T | armed then full stop | Stop at a profit | ExitRatchet | Target | books |
|---|---|---|---|---|---|---|---|
| v22 | 4 | 3 | 1 | 0 | 0 | 2 | NP-DELTA,NP-DOW |
| v31 | 1 | 0 | 0 | 0 | 0 | 0 | NY-FIB |
| v34 | 1 | 1 | 1 | 0 | 0 | 0 | NY-FIB |
| v35 | 2 | 2 | 0 | 1 | 0 | 1 | NP-DOW |
| v39 | 13 | 10 | 2 | 0 | 0 | 8 | NY-BOLL,NY-EMA,NY-FIB,NY-NODE,NY-OFI |
| v47 | 14 | 10 | 2 | 10 | 0 | 0 | NP-DOW,NY-FIB,NY-OFI |
| v49 | 1 | 1 | 0 | 1 | 0 | 0 | NP-DOW |
| v50 | 4 | 4 | 0 | 3 | 0 | 1 | NY-FIB |
| v53 | 2 | 2 | 0 | 2 | 0 | 0 | NP-DOW |
| v74 | 12 | 10 | 0 | 9 | 0 | 0 | NP-DOW,NY-FIB,NY-NODE |
| v79 | 1 | 1 | 0 | 1 | 0 | 0 | NP-DOW |
| v89 | 4 | 2 | 0 | 2 | 0 | 0 | NY-FIB,konma04 |
| v91 | 1 | 1 | 1 | 0 | 0 | 0 | NP-DOW |
| v92 | 2 | 2 | 0 | 2 | 0 | 0 | NP-BOND |
| v105 | 9 | 9 | 1 | 5 | 1 | 2 | NY-FIB,konma04,konmc01 |
| v106 | 2 | 1 | 0 | 1 | 1 | 0 | NY-FIB,konma04 |
| v108 | 1 | 1 | 0 | 0 | 0 | 1 | KO-NPA04 |
| v114 | 16 | 9 | 0 | 9 | 1 | 2 | KO-NK2,KO-NPA04,NP-DOW,NY-FIB,konma04 |
| v116 | 8 | 6 | 0 | 6 | 0 | 1 | KO-NK2,NP-DOW,NY-FIB,konma04,konmc01 |
| v117 | 1 | 1 | 0 | 0 | 1 | 0 | NP-DOW |
| v124 | 45 | 37 | 1 | 28 | 5 | 5 | KO-NK2,NP-DOW,NY-BOLL,NY-EMA,NY-FIB,NY-NODE,NY-OFI,konma04,konmc01 |
| v126 | 2 | 2 | 0 | 1 | 0 | 1 | NP-DELTA,NP-DOW |
| v127 | 3 | 3 | 0 | 2 | 0 | 0 | NP-DELTA |
| v135 | 3 | 2 | 0 | 0 | 0 | 0 | KO-NPA04,NP-DELTA |
| v142 | 14 | 9 | 0 | 3 | 3 | 1 | KO-NK2,NY-BOLL,NY-EMA,NY-FIB,NY-NODE,konma04,konmc01 |
| v147 | 2 | 2 | 0 | 0 | 0 | 1 | NY-BOLL |
| v151 | 1 | 0 | 0 | 0 | 0 | 0 | NY-OFI |
| v152t | 5 | 2 | 0 | 1 | 0 | 0 | NP-DELTA,NY-FIB,NY-NODE,NY-OFI |
| v153 | 5 | 2 | 0 | 0 | 0 | 2 | NP-DELTA,NP-DOW |

## NY-NODE trades in time order (fills)
| entry UTC | build | lots | exit word | per lot | best (fill) | armed | armed then full stop |
|---|---|---|---|---|---|---|---|
| 2026-11-27 14:30:47 | v39 | 3 | Target | +30.0 | 32.8 | True | False |
| 2026-11-27 14:35:06 | v39 | 6 | Target | +30.1 | 30.1 | True | False |
| 2026-11-27 15:40:37 | v39 | 3 | Target | +30.0 | 30.0 | True | False |
| 2026-11-27 16:20:51 | v39 | 6 | Stop | -90.8 | 21.6 | True | True |
| 2026-12-02 14:41:03 | v74 | 3 | Stop | +14.5 | 22.2 | True | False |
| 2026-12-02 14:53:06 | v74 | 3 | Stop | +16.8 | 25.6 | True | False |
| 2026-12-02 15:02:26 | v74 | 3 | Stop | +24.2 | 37.2 | True | False |
| 2026-12-02 15:19:55 | v74 | 3 | Stop | +28.5 | 43.6 | True | False |
| 2026-12-02 16:00:26 | v74 | 3 | Stop | +16.2 | 24.8 | True | False |
| 2026-12-02 16:08:19 | v74 | 3 | Stop | +32.9 | 49.4 | True | False |
| 2026-12-02 16:28:11 | v74 | 3 | Bell | -53.8 | 15.5 | True | False |
| 2026-12-10 14:30:47 | v124 | 9 | ExitRatchet | +17.0 | 15.7 | True | False |
| 2026-12-10 14:31:34 | v124 | 9 | Stop | +16.8 | 18.8 | True | False |
| 2026-12-10 14:32:54 | v124 | 9 | Stop | +32.6 | 36.6 | True | False |
| 2026-12-10 14:33:15 | v124 | 9 | Stop | +13.3 | 13.0 | True | False |
| 2026-12-10 14:33:53 | v124 | 9 | Stop | +14.3 | 25.1 | True | False |
| 2026-12-10 14:35:44 | v124 | 9 | Stop | +30.7 | 42.9 | True | False |
| 2026-12-10 14:36:13 | v124 | 9 | Stop | +18.2 | 19.7 | True | False |
| 2026-12-10 15:02:28 | v124 | 5 | Stop | +38.1 | 51.9 | True | False |
| 2026-12-10 15:03:07 | v124 | 5 | Stop | +19.9 | 27.4 | True | False |
| 2026-12-10 15:04:43 | v124 | 9 | Stop | +15.5 | 21.8 | True | False |
| 2026-12-10 15:05:39 | v124 | 9 | Stop | -91.7 | 13.8 | True | True |
| 2026-12-10 15:09:18 | v124 | 9 | Stop | +33.8 | 48.5 | True | False |
| 2026-12-10 15:11:12 | v124 | 9 | Stop | -90.1 | 5.6 | False | False |
| 2026-12-10 15:13:44 | v124 | 9 | Stop | -91.2 | -0.5 | False | False |
| 2026-12-10 15:16:39 | v124 | 9 | Stop | +15.0 | 14.0 | True | False |
| 2026-12-10 15:19:09 | v124 | 9 | Stop | +17.8 | 22.8 | True | False |
| 2026-12-10 15:25:34 | v124 | 9 | Stop | +18.4 | 22.9 | True | False |
| 2026-12-10 15:31:53 | v124 | 9 | Stop | +15.5 | 16.2 | True | False |
| 2026-12-10 15:34:13 | v124 | 9 | Stop | +12.4 | 16.7 | True | False |
| 2026-12-10 15:36:19 | v124 | 9 | Stop | +16.9 | 22.6 | True | False |
| 2026-12-10 15:39:08 | v124 | 9 | Stop | -91.1 | -5.6 | False | False |
| 2026-12-10 16:00:21 | v124 | 9 | ExitRatchet | +18.1 | 16.6 | True | False |
| 2026-12-10 16:02:02 | v124 | 9 | Stop | +14.6 | 16.6 | True | False |
| 2026-12-10 16:04:29 | v124 | 9 | Stop | +15.2 | 20.4 | True | False |
| 2026-12-10 16:07:57 | v124 | 9 | Stop | +14.4 | 19.6 | True | False |
| 2026-12-10 16:10:26 | v124 | 9 | Stop | +13.2 | 18.8 | True | False |
| 2026-12-10 16:33:45 | v124 | 18 | Stop | +36.8 | 50.0 | True | False |
| 2026-12-10 16:37:22 | v124 | 18 | Stop | +21.2 | 29.5 | True | False |
| 2026-12-10 16:56:59 | v124 | 18 | Bell | -44.0 | 14.2 | True | False |
| 2026-12-11 14:30:24 | v142 | 9 | ExitRatchet | -5.8 | 9.9 | True | False |
| 2026-12-11 14:34:39 | v142 | 9 | Stop | -90.9 | -1.2 | False | False |
| 2026-12-11 14:35:50 | v142 | 5 | Stop | +20.9 | 17.9 | True | False |
| 2026-12-11 14:38:21 | v142 | 5 | Stop | +13.2 | 16.4 | True | False |
| 2026-12-11 14:39:55 | v142 | 9 | ExitRatchet | +7.6 | 12.6 | True | False |
| 2026-12-11 16:35:01 | v152t | 18 | ReadsOut | -36.1 | 3.2 | False | False |
| 2026-12-11 16:50:10 | v152t | 18 | Stop | +18.2 | 25.5 | True | False |
## READING (EX-NYPM, 18:35Z)
1. ERAS (all 12 NY / NP books, fills 24 Nov - 11 Dec, 179 trades): v22-v53: 42 trades, 33 armed at 0.33 T, 6 armed then a full stop, 17 stops at a profit, 12 targets, 0 ExitRatchet: the 0.33 T lock is NOT reliably there (6 of 33); v74-v91: 18 trades, 14 armed, 1 full stop, 12 stops at a profit, no targets: the ratchet / give-back structure appears; v92-v124: 84 trades, 66 armed, 2 full stops (both NODE v124: 141 and 170), 51 stops at a profit, 9 ExitRatchet words (first on v105), 11 targets; v126-v153: 35 trades, 22 armed, 0 full stops, 7 stops at a profit, 3 ExitRatchet, 5 targets. So the engine's structure (half unobserved; locks / give-back as Stop at a profit and ExitRatchet) is present from v74 on and the early failures (v22-v53) are gone; the recent builds show no armed-then-full-stop trade on the NY / NP books apart from NODE v124.
2. NODE FAILURES 141 AND 170 ARE BOTH ON v124 (verified: EXGATE_LIVEWEEK_PERFECT_MANAGER_v3.csv build column). NODE trades by build last week: v124 29 trades (26 armed at 10 pts on the fill mark), v142 5 (3 armed), v152t 2 (1 armed), v74 7 (24 Nov - 4 Dec file), v39 4. On v124 24 of the 26 armed NODE trades exited at or above the engine floor (stops at a profit, give-back); the two failures are the only armed trades that peaked BELOW 15 pts (fill best 13.8 and 14.2) and then fell back through -45 without a stop. HYPOTHESIS (testable): the live NODE lock / give-back arms at 0.5 T = 15 pts (the half level), not at 0.33 T = 10 pts: every v124 NODE trade with a fill best of 15 pts or more that fell back was protected (151: best 22.9, exit +18.4; 164: 18.8, +13.2; 168: 29.5, +21.2; 143: 48.5, +33.8), and the only unprotected ones peaked at 13.8 and 14.2; v142 / v152t show no failure (3 and 1 armed). It is NOT a clean 'build lacks the lock': it is either the arm level (15 vs 10 pts) or a state-dependent miss on v124.
3. CONSEQUENCE FOR WL05 ON NODE (important): WL05 arms at 0.5 T = 15 pts. On the FILL mark trades 141 (best 13.78) and 170 (best 14.25) NEVER reached 15 pts: WL05 would not have armed on them either: the '+20.5k NODE string' saved by WL05 on 10 Dec is a PRINT-mark result (print best 16.8 and 18.0) and does not stand on the fill mark: only a lock at 0.33 T (10 pts, keep 0 or -0.5 R) would have caught them: the exact WL05 rows are on the engine mark; ask EX-GATE which mark the live arm reads; on the fill mark the last-week WL05 NODE gain is about 0 and the failures are a 0.33 T-lock issue.
4. FIB: 3 of 17 trades 'fell through the raised floor' (trades 50, 53, 59 of the live week): live exits +40.1 (floor 39.0), +26.6 (floor 28.4) and +29.4 (floor 29.7) per lot, exit word Stop: the give-back stop (keep 0.75, arm 0.30 T) acted at or within 2 pts of its level: NOT failures.
