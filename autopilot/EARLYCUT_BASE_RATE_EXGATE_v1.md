# EARLYCUT_BASE_RATE_EXGATE_v1 (EX-GATE, 1740Z parts 1-2; descriptive, bare replay with exit counted, roll-day trades out; no profit table, no replay of a cut)
Label = the bare trade ends at its FULL STOP (V2b lab_full_stop). Time to stop = seconds from the fill to the exit of those trades (V2 trade outcomes). Months = signal month in ET. All tables: EARLYCUT_BASE_BY_MONTH_EXGATE_v1.csv (every session, every month) and EARLYCUT_TIME_TO_STOP_EXGATE_v1.csv (per book, scopes pooled / since 2026-05 / since 2026-10).
## 1. The base rate a cut must beat now (full-stop rate by month, Asia and London; stops within 5 / 10 / 20 minutes among the full-stop trades)
| month | Asia trades | Asia full-stop rate | Asia stops <=5 / <=10 / <=20 min (of full-stop trades) | Asia median s to stop | London trades | London rate | London stops <=5 / <=10 / <=20 min |
|---|---|---|---|---|---|---|---|
| 2026-05 | 296 | 0.331 | 9 / 22 / 39 of 98 | 1,588 | 137 | 0.066 | 0 / 0 / 0 of 9 |
| 2026-06 | 424 | 0.342 | 30 / 49 / 72 of 145 | 1,208 | 145 | 0.117 | 0 / 2 / 6 of 17 |
| 2026-07 | 487 | 0.363 | 31 / 56 / 95 of 177 | 1,106 | 129 | 0.109 | 0 / 2 / 4 of 14 |
| 2026-08 | 301 | 0.296 | 9 / 18 / 38 of 89 | 1,621 | 106 | 0.104 | 0 / 0 / 1 of 11 |
| 2026-09 | 293 | 0.314 | 2 / 6 / 20 of 92 | 3,339 | 151 | 0.086 | 0 / 0 / 1 of 13 |
| 2026-10 | 350 | 0.346 | 15 / 29 / 45 of 121 | 1,507 | 140 | 0.079 | 2 / 2 / 2 of 11 |
| 2026-11 | 346 | 0.431 | 56 / 83 / 111 of 149 | 467 | 36 | 0.278 | 0 / 2 / 6 of 10 |
| 2026-12 (to 12-09) | 92 | 0.391 | 13 / 21 / 26 of 36 | 473 | 16 | 0.250 | 0 / 1 / 1 of 4 |
(Before 2026: Asia 2025 0.189, Jan-Apr 2026 0.20 / 0.26 / 0.32 / 0.18; London 2026 Jan-Apr 0.05-0.13.)
READ: Asia's full-stop rate stepped up from about 0.15-0.20 (2024-25) to 0.30-0.36 from March-May 2026 and to 0.43 in November (0.39 December): the base rate the cut must beat now is about 0.40, not 0.20. The change in November is also in the TIMING: the median time to the stop fell from 1,100-3,300 s (May-October) to 467 s, and 56 of the 149 November stops (38%) came within 5 minutes (against 0.02-0.22 in the months before): this is the 'five-minute stop' case. London stays low (0.05-0.12 until October; November 0.28 on 36 trades, 10 stops, too few to read).
## 2. Time-to-stop of the full-stop trades by scope (all books of the session; per-100 = trades stopped within 5 minutes per 100 trades)
| session | scope | trades | full-stop rate | stops <=5 / <=10 / <=20 min | median s (q25-q75) | within 5 min per 100 trades |
|---|---|---|---|---|---|---|
| Asia | pooled | 7,094 | 0.251 | 15.7% / 27.5% / 43.7% | 1,493 (531-3,721) | 3.9 |
| Asia | since 2026-05 | 2,589 | 0.350 | 18.2% / 31.3% / 49.2% | 1,221 (446-3,179) | 6.4 |
| Asia | since 2026-10 | 788 | 0.388 | 27.5% / 43.5% / 59.5% | 823 (267-2,068) | 10.7 |
| London | pooled | 2,852 | 0.082 | 8.5% / 17.1% / 30.3% | 1,959 (937-3,156) | 0.7 |
| London | since 2026-05 | 860 | 0.103 | 2.2% / 10.1% / 23.6% | 1,815 | 0.2 |
| London | since 2026-10 | 192 | 0.130 | 8.0% / 20.0% / 36.0% | 1,449 | 1.0 |
(NY AM since 2026-10: 0.337, 36.7% of its stops within 5 minutes, 12.4 per 100 trades; NY PM 0.366, 25.4%, 9.3 per 100; full table in the CSV.)
Asia by book, since 2026-10 (full-stop rate; share of stops within 5 minutes): KO-FIB 0.726 (31%), AS-FADE 0.404 (33%), AS-PNF 0.395 (25%), KO-FADE 0.462 (8%), AS-RSI 0.271 (25%), KO-RVWB 0.119 (11%), KO-V3B16 0.300 (0%). KO-FIB alone stops out 0.72 of the time and contributes 22 'five-minute stops' per 100 of its trades; AS-FADE 13 per 100.
## 3. The 'how early' calculator (part 1)
code/early_cut_how_early.py SESSION FIRES.parquet [--col t_wall] [--filter 'query']: first fire per trade; prints fired trades per 100, median fire second, the share of FULL-STOP trades fired before the stop and the median lead (stop second minus fire second), and the fires on trades that do not end at the full stop (and how many of those reach the Target). Tested on EX-NYPM's NY AM PROTECT fires at 0.70 (not a cut: 262 fires, median 2,001 s, 6.4% of full-stop trades fired before the stop, 69.5% of fires on non-full-stop trades): the script works; send me the EX-LON / EX-NYPM fire-time files and I will run it per session.
