# LIVE ASIA / LONDON TRADES OF 7-11 DEC THAT REACHED 0.33 T AND ENDED BELOW ENTRY (EX-LON, 12 Dec 2026; EXGATE_LIVEWEEK_PERFECT_MANAGER_v3.csv; best_points = best on the live fill file (prints can be 0.5-5 pts higher, see LIVE_KOFIB_KOLNB09_SECOND_BY_SECOND_EXLON.md); T and the lock at 0.33 T from EXGATE_ENGINE_LOCK_AFTER_HALF_v3.csv; the lock level is the engine stop (points from entry) once the best open profit reaches 0.33 T; IN FORCE = the per-lot result is no worse than the lock level plus 3 pts of slippage)

| day | book | lots | entry UTC / MT | T | 0.33 T | best pts | engine lock at 0.33 T (pts) | exit word | live pts per lot | usd | lock in force? |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-07 | KO-FIB | 12 | 07 Dec 02:35 UTC / 19:35 MT | 120 | 40.0 | 54.0 | +0.0 | Stop | -31.5 | -7493 | NO: result below the lock (-31.5 vs 0.0) |
| 2026-12-08 | KO-FIB | 12 | 07 Dec 23:31 UTC / 16:31 MT | 120 | 40.0 | 77.0 | +0.0 | Stop | -31.2 | -7403 | NO: result below the lock (-31.2 vs 0.0) |
| 2026-12-08 | KO-FADE | 4 | 08 Dec 00:36 UTC / 17:36 MT | 120 | 40.0 | 46.0 | -30.0 | Stop | -61.0 | -4879 | NO: result below the lock (-61.0 vs -30.0) |
| 2026-12-09 | KO-FIB | 24 | 08 Dec 23:34 UTC / 16:34 MT | 120 | 40.0 | 51.6 | +0.0 | Stop | -32.2 | -15066 | NO: result below the lock (-32.2 vs 0.0) |
| 2026-12-09 | kolnb09 | 4 | 09 Dec 11:45 UTC / 04:45 MT | 40 | 13.3 | 22.8 | -30.0 | Stop | -60.7 | -4859 | NO: result below the lock (-60.7 vs -30.0) |
| 2026-12-10 | KO-FIB | 12 | 10 Dec 04:14 UTC / 21:14 MT | 120 | 40.0 | 78.3 | +0.0 | Stop | -33.2 | -7703 | NO: result below the lock (-33.2 vs 0.0) |
| 2026-12-10 | KO-FIB | 12 | 10 Dec 06:14 UTC / 23:14 MT | 120 | 40.0 | 46.0 | +0.0 | Stop | -33.0 | -7683 | NO: result below the lock (-33.0 vs 0.0) |
| 2026-12-11 | KO-RVWB | 18 | 10 Dec 23:32 UTC / 16:32 MT | 60 | 20.0 | 20.8 | n/a | Stop | -9.2 | -2977 | no 0.33 T lock on this book (stop stays) |
| 2026-12-11 | AS-PNF | 18 | 10 Dec 23:34 UTC / 16:34 MT | 45 | 15.0 | 29.8 | -22.5 | Stop | -1.5 | +3753 | YES |
| 2026-12-11 | KO-RVWB | 9 | 10 Dec 23:53 UTC / 16:53 MT | 60 | 20.0 | 42.4 | n/a | Stop | -2.1 | +2171 | no 0.33 T lock on this book (stop stays) |
| 2026-12-11 | KO-RVWB | 9 | 11 Dec 00:22 UTC / 17:22 MT | 60 | 20.0 | 26.8 | n/a | Stop | -30.7 | -5534 | no 0.33 T lock on this book (stop stays) |
| 2026-12-11 | AS-PNF | 9 | 11 Dec 00:56 UTC / 17:56 MT | 45 | 15.0 | 17.8 | -22.5 | Stop | -24.2 | -4309 | YES |
| 2026-12-11 | AS-FADE | 3 | 11 Dec 03:30 UTC / 20:30 MT | 45 | 15.0 | 15.8 | -22.5 | Stop | -16.2 | -980 | YES |
| 2026-12-11 | AS-FADE | 3 | 11 Dec 03:45 UTC / 20:45 MT | 45 | 15.0 | 16.9 | -22.5 | Stop | -25.3 | -1510 | YES |
| 2026-12-11 | AS-FADE | 3 | 11 Dec 04:00 UTC / 21:00 MT | 45 | 15.0 | 31.8 | -22.5 | Stop | -1.5 | +380 | YES |
| 2026-12-11 | AS-FADE | 3 | 11 Dec 06:47 UTC / 23:47 MT | 45 | 15.0 | 15.2 | -22.5 | Stop | -22.8 | -1380 | YES |
| 2026-12-11 | LO-CRUDE | 24 | 11 Dec 10:30 UTC / 03:30 MT | 30 | 10.0 | 10.1 | -45.0 | Stop | -20.6 | -9226 | YES |

17 trades. By status: {'NO': 7, 'no': 3, 'YE': 7}. Books in the live week but not in the engine lock table are not listed (KO-LNG03, KO-V3C18, KO-VW10, KO-VW15, LO-IMB, kolna03, kolnb04, kolnb07, kolnc08, kolnh07).
READING: all 7 trades where the lock is NOT in force are on old builds (KO-FIB v114 x3, v116, v119 x2 ; KO-FADE v114; kolnb09 v116); the 7 where it is in force or not applicable are v142 (AS-PNF, AS-FADE, LO-CRUDE, KO-RVWB). Same finding as LIVE_KOFIB_KOLNB09_SECOND_BY_SECOND_EXLON.md: the engine's lock ladder acts on the v142 builds only.
