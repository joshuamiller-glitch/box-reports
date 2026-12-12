# ASIA / LONDON LIVE REPLAY UNDER THE FINAL BUILD (EX-LON, Sat 12 Dec; research only; tape / chain-level, not exact engine)

BUILD = cap 10,000 per entry + the smaller next entry (x 0.5 after a same-side closed loss >= 8,000 in the last hour, same session, any book of the table; the loss is the build's own result) + one sell-half at a third of the stop against (KO-FIB and KO-FADE exempt; 1 lot: stop to price - R/4); no S4. Applied to the 149 live fills of the 11 table books (23 Nov - 11 Dec; the other Asia / London books are not in the table and not replayed); live_usd = the gross dollars of the fill in the public file; build_usd = live_usd + (the build's result - the live result recomputed at the live lots on the tape path) so the live manager's actual exit is kept for the part of the trade the build does not touch. The sell half is priced at the tape print of the trigger. "what" = the reason for the change. Full list of all fills: autopilot/AL_LIVE_REPLAY.csv. Days are the ET date of the exit.

## 2026-12-07: live -3.2k -> build -3.2k (change +0.0k; 6 fills, 0 changed)

| entry ET | book | side | live lots | live $ | build lots | build $ | change $ | result pts/lot | what |
|---|---|---|---|---|---|---|---|---|---|
| 07 Dec 18:31:06 | KO-FIB | S | 12 | -7345 | 12 | -7345 | +0 | -30.6 | unchanged |
| 07 Dec 19:36:05 | KO-FADE | L | 4 | -4860 | 4 | -4860 | +0 | -60.8 | unchanged |
| 07 Dec 20:11:23 | KO-FIB | S | 12 | -7610 | 12 | -7610 | +0 | -31.7 | unchanged |
| 07 Dec 20:28:05 | KO-FADE | S | 4 | -4880 | 4 | -4880 | +0 | -61.0 | unchanged |
| 07 Dec 21:00:32 | KO-FIB | L | 12 | +28810 | 12 | +28810 | +0 | +120.0 | unchanged |
| 07 Dec 22:52:10 | KO-FIB | L | 12 | -7365 | 12 | -7365 | +0 | -30.7 | unchanged |

## 2026-12-08: live +33.8k -> build +24.4k (change -9.4k; 6 fills, 2 changed)

| entry ET | book | side | live lots | live $ | build lots | build $ | change $ | result pts/lot | what |
|---|---|---|---|---|---|---|---|---|---|
| 07 Dec 21:24:01 | KO-FADE | L | 4 | +9595 | 4 | +9595 | +0 | +119.9 | unchanged |
| 08 Dec 00:11:03 | KO-V3B16 | L | 6 | +3930 | 6 | +3930 | +0 | +32.8 | unchanged |
| 08 Dec 04:00:47 | kolnb09 | L | 4 | +3210 | 4 | +3210 | +0 | +40.1 | unchanged |
| 08 Dec 06:12:24 | kolnb09 | L | 4 | +3205 | 4 | +3205 | +0 | +40.1 | unchanged |
| 08 Dec 18:34:56 | KO-FIB | S | 24 | -14950 | 16 | -9927 | +5023 | -31.1 | cap 10k |
| 08 Dec 20:01:09 | KO-FIB | S | 12 | +28810 | 6 | +14434 | -14376 | +120.0 | S3 half after a same-side loss >= 8k |

## 2026-12-09: live +27.9k -> build +33.4k (change +5.5k; 5 fills, 3 changed)

| entry ET | book | side | live lots | live $ | build lots | build $ | change $ | result pts/lot | what |
|---|---|---|---|---|---|---|---|---|---|
| 08 Dec 23:24:38 | KO-V3B16 | S | 6 | +195 | 6 | -1103 | -1298 | +1.6 | unchanged |
| 09 Dec 06:45:49 | kolnb09 | S | 4 | -4840 | 4 | -3230 | +1610 | -60.5 | unchanged |
| 09 Dec 19:37:22 | KO-FIB | S | 12 | +28825 | 12 | +28825 | +0 | +120.1 | unchanged |
| 09 Dec 20:08:02 | KO-FADE | S | 8 | +19200 | 8 | +19200 | +0 | +120.0 | unchanged |
| 09 Dec 21:33:23 | KO-FIB | L | 24 | -15525 | 16 | -10312 | +5213 | -32.3 | cap 10k |

## 2026-12-10: live +4.5k -> build -4.7k (change -9.2k; 28 fills, 19 changed)

| entry ET | book | side | live lots | live $ | build lots | build $ | change $ | result pts/lot | what |
|---|---|---|---|---|---|---|---|---|---|
| 09 Dec 23:14:45 | KO-FIB | L | 12 | -7645 | 12 | -7645 | +0 | -31.9 | unchanged |
| 10 Dec 01:14:52 | KO-FIB | S | 12 | -7625 | 12 | -7625 | +0 | -31.8 | unchanged |
| 10 Dec 02:55:59 | kolnb09 | S | 4 | +3195 | 4 | +777 | -2418 | +39.9 | unchanged |
| 10 Dec 04:09:55 | kolnb09 | S | 4 | -4910 | 4 | -3285 | +1625 | -61.4 | unchanged |
| 10 Dec 08:10:24 | kolnb09 | L | 3 | +2400 | 3 | +2400 | +0 | +40.0 | unchanged |
| 10 Dec 18:15:24 | AS-FADE | L | 3 | -2740 | 3 | -2127 | +613 | -45.7 | unchanged |
| 10 Dec 18:22:58 | AS-FADE | S | 3 | +430 | 3 | -18 | -448 | +7.2 | unchanged |
| 10 Dec 18:29:52 | AS-RSI | S | 18 | +10975 | 8 | +4925 | -6050 | +30.5 | cap 10k |
| 10 Dec 18:32:11 | KO-RVWB | S | 18 | -2890 | 8 | -2193 | +697 | -8.0 | cap 10k |
| 10 Dec 18:34:08 | AS-PNF | S | 18 | +3840 | 11 | -187 | -4027 | +10.7 | cap 10k |
| 10 Dec 18:53:35 | KO-RVWB | S | 9 | +2215 | 8 | +1974 | -241 | +12.3 | cap 10k |
| 10 Dec 19:22:42 | KO-RVWB | S | 9 | -5490 | 8 | -4055 | +1435 | -30.5 | cap 10k |
| 10 Dec 19:48:35 | AS-FADE | L | 3 | +2320 | 3 | +2320 | +0 | +38.7 | unchanged |
| 10 Dec 19:53:34 | AS-FADE | L | 3 | -215 | 3 | -453 | -238 | -3.6 | unchanged |
| 10 Dec 19:56:27 | AS-PNF | L | 9 | -4265 | 9 | -3570 | +695 | -23.7 | unchanged |
| 10 Dec 20:02:15 | AS-FADE | S | 3 | +2335 | 3 | +1252 | -1083 | +38.9 | unchanged |
| 10 Dec 20:08:00 | AS-FADE | S | 3 | +220 | 3 | +220 | +0 | +3.7 | unchanged |
| 10 Dec 20:20:13 | AS-PNF | S | 9 | +2185 | 9 | +2185 | +0 | +12.1 | unchanged |
| 10 Dec 20:31:26 | KO-FIB | S | 9 | +11250 | 9 | +11250 | +0 | +62.5 | unchanged |
| 10 Dec 20:34:59 | KO-RVWB | S | 9 | +8325 | 8 | +7405 | -920 | +46.2 | cap 10k |
| 10 Dec 21:11:03 | KO-FIB | S | 9 | +1290 | 9 | +1290 | +0 | +7.2 | unchanged |
| 10 Dec 22:00:22 | KO-RVWB | S | 9 | -9910 | 8 | -6079 | +3831 | -55.1 | cap 10k |
| 10 Dec 22:29:55 | KO-FIB | L | 9 | -225 | 9 | -225 | +0 | -1.2 | unchanged |
| 10 Dec 22:30:58 | AS-FADE | L | 3 | -965 | 3 | -948 | +17 | -16.1 | unchanged |
| 10 Dec 22:38:44 | AS-FADE | L | 3 | -2770 | 3 | -2147 | +623 | -46.2 | unchanged |
| 10 Dec 22:45:29 | AS-FADE | S | 3 | -1495 | 3 | -1297 | +198 | -24.9 | unchanged |
| 10 Dec 23:00:00 | AS-FADE | L | 3 | +395 | 3 | -37 | -432 | +6.6 | unchanged |
| 10 Dec 23:10:31 | AS-PNF | S | 9 | +4280 | 9 | +1158 | -3122 | +23.8 | unchanged |

## 2026-12-11: live +10.4k -> build +2.8k (change -7.5k; 19 fills, 15 changed)

| entry ET | book | side | live lots | live $ | build lots | build $ | change $ | result pts/lot | what |
|---|---|---|---|---|---|---|---|---|---|
| 10 Dec 22:42:00 | KO-FADE | L | 3 | -2695 | 3 | -2695 | +0 | -44.9 | unchanged |
| 10 Dec 23:55:44 | AS-FADE | S | 3 | -1395 | 3 | -1235 | +160 | -23.2 | unchanged |
| 11 Dec 00:00:12 | AS-PNF | S | 9 | +4200 | 9 | +1134 | -3066 | +23.3 | unchanged |
| 11 Dec 00:00:34 | KO-FIB | S | 9 | +7625 | 9 | +7625 | +0 | +42.4 | unchanged |
| 11 Dec 00:01:25 | AS-FADE | L | 3 | -2790 | 3 | -2165 | +625 | -46.5 | unchanged |
| 11 Dec 01:11:59 | KO-RVWB | S | 18 | -13945 | 8 | -4709 | +9236 | -38.7 | cap 10k |
| 11 Dec 01:47:18 | AS-FADE | L | 3 | -1365 | 3 | -1215 | +150 | -22.8 | unchanged |
| 11 Dec 02:14:50 | LO-IMB | L | 3 | +835 | 3 | +835 | +0 | +13.9 | unchanged |
| 11 Dec 03:18:11 | LO-CRUDE | L | 24 | -3215 | 5 | -577 | +2638 | -6.7 | cap 10k |
| 11 Dec 03:33:24 | LO-CRUDE | L | 24 | +7440 | 5 | +1642 | -5798 | +15.5 | cap 10k |
| 11 Dec 03:58:37 | LO-CRUDE | S | 24 | +230 | 5 | +140 | -90 | +0.5 | cap 10k |
| 11 Dec 04:15:52 | LO-CRUDE | L | 24 | +6950 | 5 | +1540 | -5410 | +14.5 | cap 10k |
| 11 Dec 04:51:12 | LO-IMB | L | 3 | +1540 | 3 | +1540 | +0 | +25.7 | unchanged |
| 11 Dec 05:30:55 | LO-CRUDE | L | 24 | -9110 | 5 | -1806 | +7304 | -19.0 | cap 10k |
| 11 Dec 05:36:20 | LO-IMB | L | 3 | +1800 | 3 | +895 | -905 | +30.0 | unchanged |
| 11 Dec 06:19:57 | LO-CRUDE | S | 24 | +6415 | 5 | +1430 | -4985 | +13.4 | cap 10k |
| 11 Dec 06:40:59 | LO-CRUDE | L | 24 | +5395 | 5 | -434 | -5829 | +11.2 | cap 10k |
| 11 Dec 06:55:36 | LO-IMB | L | 1 | -905 | 1 | -525 | +380 | -45.2 | unchanged |
| 11 Dec 07:42:07 | LO-CRUDE | S | 12 | +3350 | 5 | +1429 | -1921 | +14.0 | cap 10k |

TOTAL over all 149 fills: live +148.6k -> build +103.0k (change -45.6k); the five days above: live +73.3k -> build +52.7k.