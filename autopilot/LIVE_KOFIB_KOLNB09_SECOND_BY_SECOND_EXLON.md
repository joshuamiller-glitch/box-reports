# LIVE KO-FIB (8 AND 10 DEC, plus 11 Dec) AND kolnb09 (9 DEC), SECOND BY SECOND FROM THE NQ TICK PRINTS (EX-LON, 12 Dec 2026; prints with side != 0 from the nightly trades_all files, price/4; entry fill and exit fill from EXGATE_LIVEWEEK_PERFECT_MANAGER_v3.csv; engine schedule from EXGATE_ENGINE_LOCK_AFTER_HALF_v3.csv: KO-FIB R 30, T 120, half at 0.5 T = 60 pts, arm 0.33 T (40 pts) -> stop to entry (+0), stop right after the half +51 pts (arm 0.50 T -> +20 pts); kolnb09 R 60, T 40, half at 0.5 T = 20 pts, arm 0.33 T -> -0.5 R (-30 pts), arm 0.67 T -> entry; stop after the half -30 pts)

- KO-FIB 2026-12-08 lots 12 side -1 entry fill 26490.25 at 07 Dec 23:31:06Z / 16:31:06 MT; stop 30 pts, T 120; live exit 08 Dec 00:37:27Z / 17:37:27 MT at 26521.50 (Stop), per-lot result -31.2 pts, usd -7403; held 3981 s
  first print at or after the entry second: 26491.00 (fill vs print -0.75 pts); best excursion on PRINTS 78.50 pts at 08 Dec 00:00:02Z / 17:00:02 MT (live-fill file best_points 77.00: print best minus file best = +1.50)
  first print at or beyond 0.33 T (40.0 pts): 07 Dec 23:36:09Z / 16:36:09 MT at 26450.00, 303 s after entry
  first print at or beyond 0.5 T (the half) (60.0 pts): 07 Dec 23:48:11Z / 16:48:11 MT at 26430.25, 1025 s after entry
  first print at or beyond 0.67 T (80.0 pts): NEVER (best 78.5)
  ENGINE after the half: stop at +51.0 pts from entry; first print at or below it after the half: 07 Dec 23:49:23Z / 16:49:23 MT (price 26440.00, excursion +50.2); the engine runner leg would exit there (0.5 half at +60, rest at +51.0)
  LIVE: exit printed 08 Dec 00:37:27Z / 17:37:27 MT at -31.2 pts per lot after the half level was touched at 07 Dec 23:48:11Z / 16:48:11 MT; the live path did not show the engine half/lock if the result equals the full stop -30.0
  ENGINE lock at 0.33 T (+0.0 pts): first print at or below it after 0.33 T: 08 Dec 00:10:17Z / 17:10:17 MT

- KO-FIB 2026-12-08 lots 12 side -1 entry fill 26466.96 at 08 Dec 01:11:23Z / 18:11:23 MT; stop 30 pts, T 120; live exit 08 Dec 01:13:40Z / 18:13:40 MT at 26499.75 (Stop), per-lot result -32.8 pts, usd -7668; held 137 s
  first print at or after the entry second: 26469.25 (fill vs print -2.29 pts); best excursion on PRINTS 1.21 pts at 08 Dec 01:11:23Z / 18:11:23 MT (live-fill file best_points -3.29: print best minus file best = +4.50)
  first print at or beyond 0.33 T (40.0 pts): NEVER (best 1.2)
  first print at or beyond 0.5 T (the half) (60.0 pts): NEVER (best 1.2)
  first print at or beyond 0.67 T (80.0 pts): NEVER (best 1.2)
  half level NOT touched on prints

- KO-FIB 2026-12-08 lots 12 side +1 entry fill 26631.35 at 08 Dec 03:52:10Z / 20:52:10 MT; stop 30 pts, T 120; live exit 08 Dec 04:18:27Z / 21:18:27 MT at 26600.00 (Stop), per-lot result -31.4 pts, usd -7423; held 1577 s
  first print at or after the entry second: 26630.25 (fill vs print -1.10 pts); best excursion on PRINTS 23.15 pts at 08 Dec 04:04:18Z / 21:04:18 MT (live-fill file best_points 18.40: print best minus file best = +4.75)
  first print at or beyond 0.33 T (40.0 pts): NEVER (best 23.2)
  first print at or beyond 0.5 T (the half) (60.0 pts): NEVER (best 23.2)
  first print at or beyond 0.67 T (80.0 pts): NEVER (best 23.2)
  half level NOT touched on prints

- KO-FIB 2026-12-10 lots 24 side +1 entry fill 26589.33 at 10 Dec 02:33:23Z / 19:33:23 MT; stop 30 pts, T 120; live exit 10 Dec 02:34:26Z / 19:34:26 MT at 26555.00 (Stop), per-lot result -34.3 pts, usd -15641; held 63 s
  first print at or after the entry second: 26577.00 (fill vs print -12.33 pts); best excursion on PRINTS -2.33 pts at 10 Dec 02:34:06Z / 19:34:06 MT (live-fill file best_points -3.83: print best minus file best = +1.50)
  first print at or beyond 0.33 T (40.0 pts): NEVER (best -2.3)
  first print at or beyond 0.5 T (the half) (60.0 pts): NEVER (best -2.3)
  first print at or beyond 0.67 T (80.0 pts): NEVER (best -2.3)
  half level NOT touched on prints

- KO-FIB 2026-12-10 lots 12 side +1 entry fill 26625.42 at 10 Dec 04:14:45Z / 21:14:45 MT; stop 30 pts, T 120; live exit 10 Dec 05:07:40Z / 22:07:40 MT at 26592.25 (Stop), per-lot result -33.2 pts, usd -7703; held 3175 s
  first print at or after the entry second: 26625.00 (fill vs print -0.42 pts); best excursion on PRINTS 81.58 pts at 10 Dec 04:42:26Z / 21:42:26 MT (live-fill file best_points 78.33: print best minus file best = +3.25)
  first print at or beyond 0.33 T (40.0 pts): 10 Dec 04:28:33Z / 21:28:33 MT at 26665.50, 828 s after entry
  first print at or beyond 0.5 T (the half) (60.0 pts): 10 Dec 04:40:25Z / 21:40:25 MT at 26686.00, 1540 s after entry
  first print at or beyond 0.67 T (80.0 pts): 10 Dec 04:41:48Z / 21:41:48 MT at 26705.50, 1623 s after entry
  ENGINE after the half: stop at +51.0 pts from entry; first print at or below it after the half: 10 Dec 04:51:20Z / 21:51:20 MT (price 26676.25, excursion +50.8); the engine runner leg would exit there (0.5 half at +60, rest at +51.0)
  LIVE: exit printed 10 Dec 05:07:40Z / 22:07:40 MT at -33.2 pts per lot after the half level was touched at 10 Dec 04:40:25Z / 21:40:25 MT; the live path did not show the engine half/lock if the result equals the full stop -30.0
  ENGINE lock at 0.33 T (+0.0 pts): first print at or below it after 0.33 T: 10 Dec 05:00:10Z / 22:00:10 MT

- KO-FIB 2026-12-10 lots 12 side -1 entry fill 26571.79 at 10 Dec 06:14:52Z / 23:14:52 MT; stop 30 pts, T 120; live exit 10 Dec 06:52:11Z / 23:52:11 MT at 26604.75 (Stop), per-lot result -33.0 pts, usd -7683; held 2239 s
  first print at or after the entry second: 26573.75 (fill vs print -1.96 pts); best excursion on PRINTS 46.54 pts at 10 Dec 06:31:08Z / 23:31:08 MT (live-fill file best_points 46.04: print best minus file best = +0.50)
  first print at or beyond 0.33 T (40.0 pts): 10 Dec 06:31:01Z / 23:31:01 MT at 26531.50, 969 s after entry
  first print at or beyond 0.5 T (the half) (60.0 pts): NEVER (best 46.5)
  first print at or beyond 0.67 T (80.0 pts): NEVER (best 46.5)
  half level NOT touched on prints
  ENGINE lock at 0.33 T (+0.0 pts): first print at or below it after 0.33 T: 10 Dec 06:46:18Z / 23:46:18 MT

- KO-FIB 2026-12-11 lots 9 side -1 entry fill 25852.78 at 11 Dec 01:31:26Z / 18:31:26 MT; stop 30 pts, T 120; live exit 11 Dec 01:41:53Z / 18:41:53 MT at 25792.75 (Stop), per-lot result +60.0 pts, usd +11206; held 627 s
  first print at or after the entry second: 25855.00 (fill vs print -2.22 pts); best excursion on PRINTS 71.28 pts at 11 Dec 01:41:45Z / 18:41:45 MT (live-fill file best_points 66.03: print best minus file best = +5.25)
  first print at or beyond 0.33 T (40.0 pts): 11 Dec 01:35:10Z / 18:35:10 MT at 25812.25, 224 s after entry
  first print at or beyond 0.5 T (the half) (60.0 pts): 11 Dec 01:41:45Z / 18:41:45 MT at 25792.50, 619 s after entry
  first print at or beyond 0.67 T (80.0 pts): NEVER (best 71.3)
  ENGINE after the half: stop at +51.0 pts from entry; first print at or below it after the half: NEVER before the live exit (price nan, excursion +nan); the engine runner leg would exit there (0.5 half at +60, rest at +51.0)
  LIVE: exit printed 11 Dec 01:41:53Z / 18:41:53 MT at +60.0 pts per lot after the half level was touched at 11 Dec 01:41:45Z / 18:41:45 MT; the live path did not show the engine half/lock if the result equals the full stop -30.0
  ENGINE lock at 0.33 T (+0.0 pts): first print at or below it after 0.33 T: NEVER before the live exit

- KO-FIB 2026-12-11 lots 9 side -1 entry fill 25785.58 at 11 Dec 02:11:03Z / 19:11:03 MT; stop 30 pts, T 120; live exit 11 Dec 02:45:58Z / 19:45:58 MT at 25778.75 (Stop), per-lot result +6.8 pts, usd +1246; held 2095 s
  first print at or after the entry second: 25787.25 (fill vs print -1.67 pts); best excursion on PRINTS 50.83 pts at 11 Dec 02:34:32Z / 19:34:32 MT (live-fill file best_points 49.33: print best minus file best = +1.50)
  first print at or beyond 0.33 T (40.0 pts): 11 Dec 02:33:57Z / 19:33:57 MT at 25745.50, 1374 s after entry
  first print at or beyond 0.5 T (the half) (60.0 pts): NEVER (best 50.8)
  first print at or beyond 0.67 T (80.0 pts): NEVER (best 50.8)
  half level NOT touched on prints
  ENGINE lock at 0.33 T (+0.0 pts): first print at or below it after 0.33 T: NEVER before the live exit

- KO-FIB 2026-12-11 lots 9 side +1 entry fill 25875.33 at 11 Dec 03:29:55Z / 20:29:55 MT; stop 30 pts, T 120; live exit 11 Dec 03:39:51Z / 20:39:51 MT at 25873.50 (Stop), per-lot result -1.8 pts, usd -269; held 596 s
  first print at or after the entry second: 25869.00 (fill vs print -6.33 pts); best excursion on PRINTS 42.92 pts at 11 Dec 03:37:52Z / 20:37:52 MT (live-fill file best_points 38.17: print best minus file best = +4.75)
  first print at or beyond 0.33 T (40.0 pts): 11 Dec 03:37:51Z / 20:37:51 MT at 25915.75, 476 s after entry
  first print at or beyond 0.5 T (the half) (60.0 pts): NEVER (best 42.9)
  first print at or beyond 0.67 T (80.0 pts): NEVER (best 42.9)
  half level NOT touched on prints
  ENGINE lock at 0.33 T (+0.0 pts): first print at or below it after 0.33 T: 11 Dec 03:39:49Z / 20:39:49 MT

- kolnb09 2026-12-09 lots 4 side -1 entry fill 26450.56 at 09 Dec 11:45:49Z / 04:45:49 MT; stop 60 pts, T 40; live exit 09 Dec 12:37:01Z / 05:37:01 MT at 26511.25 (Stop), per-lot result -60.7 pts, usd -4859; held 3072 s
  first print at or after the entry second: 26450.75 (fill vs print -0.19 pts); best excursion on PRINTS 24.06 pts at 09 Dec 12:00:20Z / 05:00:20 MT (live-fill file best_points 22.81: print best minus file best = +1.25)
  first print at or beyond 0.33 T (13.3 pts): 09 Dec 11:57:42Z / 04:57:42 MT at 26437.00, 713 s after entry
  first print at or beyond 0.5 T (the half) (20.0 pts): 09 Dec 12:00:03Z / 05:00:03 MT at 26430.00, 854 s after entry
  first print at or beyond 0.67 T (26.7 pts): NEVER (best 24.1)
  ENGINE after the half: stop at -30.0 pts from entry; first print at or below it after the half: 09 Dec 12:35:18Z / 05:35:18 MT (price 26480.75, excursion -30.2); the engine runner leg would exit there (0.5 half at +20, rest at -30.0)
  LIVE: exit printed 09 Dec 12:37:01Z / 05:37:01 MT at -60.7 pts per lot after the half level was touched at 09 Dec 12:00:03Z / 05:00:03 MT; the live path did not show the engine half/lock if the result equals the full stop -60.0
  ENGINE lock at 0.33 T (-30.0 pts): first print at or below it after 0.33 T: 09 Dec 12:35:18Z / 05:35:18 MT

## SUMMARY (EX-LON, description from prints and the live trade file)
- On prints the half level (0.5 T = +60 pts on KO-FIB, +20 on kolnb09) WAS touched on the trades that reached it, 0.5-5 pts higher than the live-fill best (prints best minus file best +0.5 to +5.3 pts): the tick file confirms the excursion, not a fill artefact. KO-FIB 8 Dec (entered 7 Dec 23:31Z / 16:31 MT): half level printed 23:48:11Z / 16:48:11 MT, an engine stop at +51 would have printed 23:49:23Z / 16:49:23 MT (+50.2), a lock at entry at 0.33 T printed 00:10:17Z; the live exit printed at 00:37:27Z / 17:37:27 MT at -31.2 pts per lot (-7.4k). KO-FIB 10 Dec (entered 04:14Z / 21:14 MT): half level 04:40:25Z, engine +51 stop 04:51:20Z, entry-lock 05:00:10Z, live exit 05:07:40Z at -33.2 (-7.7k). kolnb09 9 Dec (entered 11:45Z / 04:45 MT, 4 lots): half level printed 12:00:03Z / 05:00:03 MT, engine stop after the half (-30) printed 12:35:18Z, live exit 12:37:01Z at -60.7 (-4.9k).
- BUILD: the trades that look unmanaged are on the OLD builds in the live file (build column): KO-FIB v114 (7-8 Dec), v116 (9 Dec), v119 (10 Dec); kolnb09 v116; KO-FADE v114. Every KO-FIB winner on those builds exited ALL lots at the target (+120 per lot, no half) and every loser that had reached 0.5 T went to the full stop (-31 to -33). The v142 KO-FIB trades of 11 Dec behave like the engine (+60.0 after the half, +6.8, -1.8: stop at or above entry after the half). So the engine manager structure is live only on the v142 builds (AS-FADE, AS-PNF, AS-RSI, KO-RVWB, LO-CRUDE all v142) and NOT on the v114 / v116 / v119 builds of KO-FIB, KO-FADE, kolnb09 that traded 7-10 Dec. Question for the relay: which build carries which book at the Sunday open (v160 for all?).
