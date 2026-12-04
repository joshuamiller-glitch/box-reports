# EX_V105_HOURS: hours of the 23-hour day with no book, and the search in them (EX-LON, order 1545Z 3A; research only)

## 1. Which hours the live set never enters (answer first)
**Only TWO hours are empty: 08:30-09:30 ET (pre-open: the 08:30 data releases) and 16:00-17:00 ET (the last hour of the cash day after the NY PM books stop at 16:00). 17:00-18:00 ET is the CME halt (no trading at all).** Every other half-hour of 18:00-17:00 has entries: the lowest are 18:00-19:00 (132 / 145 entries in 37 months, the 15-minute-delay open), 00:30-01:00 (166), 23:30-00:00 (173), 00:00-00:30 (202); 11:30-12:00 has 440 entries and +57.6k (it is the tail of NY AM), late Asia 01:30-02:00 has 249; 15:30-16:00 has 316. The order's examples '11:30-12:00' and 'late Asia' are therefore covered by the live books, thin but not empty; 08:30-09:30 and 16:00-17:00 are the two real gaps.
LABELS: exact engine, TG, 2023-09..2026-10 (918 trading days), entry time ET from the exact trade files of the v102c session sets (Asia TL3_EXF_R182_AS_B16_EXG_TG, London TL3_EXS_SN1_LO_TG, NY AM TL3_EXF_R437_NY_FIBcorr_TG, NY PM TL3_EXF_R263_NP97F_NPA10_TG); v105 differs from v102c only by keys / dials on existing books (V3B16 key G50/75 + cut, NPA10 plain, chop cap 3, NP-BOND 15:00 skip, NP-DOW dial, NPA04 off), none of which adds an entry hour. Net $ = gross - $4.84 per lot at the real lots (all books together); code code/london_wd/hours_hist.py.

| ET half-hour | entries | net $k | books entering (session:tags) | median hold min | worst trade $ |
|---|---|---|---|---|---|
| 18:00-18:30 | 132 | +40.7 | AS:MF10/MF12/MF2(132) | 88 | -4790 |
| 18:30-19:00 | 145 | +48.7 | AS:MF10/MF12/MF2(145) | 83 | -4080 |
| 19:00-19:30 | 817 | +364.2 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(817) | 77 | -4879 |
| 19:30-20:00 | 511 | +131.4 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(511) | 68 | -4839 |
| 20:00-20:30 | 515 | +141.6 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(515) | 60 | -4790 |
| 20:30-21:00 | 413 | +126.7 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(413) | 97 | -5505 |
| 21:00-21:30 | 336 | +111.1 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(336) | 74 | -7170 |
| 21:30-22:00 | 279 | +41.7 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(279) | 134 | -4290 |
| 22:00-22:30 | 308 | +81.3 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(308) | 108 | -7230 |
| 22:30-23:00 | 243 | +41.3 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(243) | 118 | -4830 |
| 23:00-23:30 | 247 | +59.7 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(247) | 133 | -3689 |
| 23:30-00:00 | 173 | +42.0 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(173) | 122 | -3600 |
| 00:00-00:30 | 202 | +25.1 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(202) | 94 | -4799 |
| 00:30-01:00 | 166 | +32.5 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(166) | 63 | -3659 |
| 01:00-01:30 | 236 | +46.9 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(236) | 40 | -3770 |
| 01:30-02:00 | 249 | +17.9 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(249) | 16 | -4799 |
| 02:00-02:30 | 776 | +135.9 | LO:MF11/MF13/MF14/MF5/MF7/MF9(776) | 104 | -4830 |
| 02:30-03:00 | 432 | +98.5 | LO:MF11/MF13/MF14/MF5/MF7/MF9(432) | 98 | -4820 |
| 03:00-03:30 | 625 | +62.4 | LO:MF11/MF13/MF14/MF5/MF7/MF9(625) | 103 | -4780 |
| 03:30-04:00 | 405 | +10.1 | LO:MF11/MF13/MF14/MF5/MF7/MF9(405) | 84 | -5439 |
| 04:00-04:30 | 378 | +24.0 | LO:MF11/MF13/MF14/MF5/MF7/MF9(378) | 60 | -4820 |
| 04:30-05:00 | 304 | +33.9 | LO:MF11/MF13/MF14/MF5/MF7/MF9(304) | 60 | -4830 |
| 05:00-05:30 | 305 | +20.5 | LO:MF11/MF13/MF14/MF5/MF7/MF9(305) | 94 | -5519 |
| 05:30-06:00 | 241 | +63.6 | LO:MF11/MF13/MF14/MF5/MF7/MF9(241) | 77 | -3510 |
| 06:00-06:30 | 273 | -0.1 | LO:MF11/MF13/MF14/MF5/MF7/MF9(273) | 61 | -6999 |
| 06:30-07:00 | 263 | +39.6 | LO:MF11/MF13/MF14/MF5/MF7/MF9(263) | 60 | -3779 |
| 07:00-07:30 | 301 | +22.9 | LO:MF11/MF13/MF14/MF5/MF7/MF9(301) | 60 | -3770 |
| 07:30-08:00 | 271 | +14.0 | LO:MF11/MF13/MF14/MF5/MF7/MF9(271) | 38 | -7599 |
| 08:00-08:30 | 318 | +7.2 | LO:MF11/MF13/MF14/MF5/MF7/MF9(318) | 14 | -2440 |
| 08:30-09:00 | 0 | +0.0 | NONE |  |  |
| 09:00-09:30 | 0 | +0.0 | NONE |  |  |
| 09:30-10:00 | 2719 | +982.5 | NY:MF1/MF11/MF6/MF7/MF8(2719) | 8 | -9639 |
| 10:00-10:30 | 1065 | +372.9 | NY:MF1/MF11/MF6/MF7/MF8(1065) | 10 | -9579 |
| 10:30-11:00 | 697 | +183.9 | NY:MF1/MF11/MF6/MF7/MF8(697) | 13 | -9279 |
| 11:00-11:30 | 511 | +48.4 | NY:MF1/MF11/MF6/MF7/MF8(511) | 20 | -6049 |
| 11:30-12:00 | 440 | +57.6 | NY:MF1/MF11/MF6/MF7/MF8(440) | 9 | -6179 |
| 12:00-12:30 | 628 | +278.7 | NP:MF2/MF3/MF30/MF31(628) | 35 | -9659 |
| 12:30-13:00 | 543 | +202.1 | NP:MF2/MF3/MF30/MF31(543) | 28 | -9599 |
| 13:00-13:30 | 439 | +83.4 | NP:MF2/MF3/MF30/MF31(439) | 25 | -9569 |
| 13:30-14:00 | 445 | +113.3 | NP:MF2/MF3/MF30/MF31(445) | 28 | -9419 |
| 14:00-14:30 | 361 | +84.1 | NP:MF2/MF3/MF30/MF31(361) | 25 | -4860 |
| 14:30-15:00 | 322 | -23.8 | NP:MF2/MF3/MF30/MF31(322) | 27 | -9479 |
| 15:00-15:30 | 288 | +70.0 | NP:MF3/MF30/MF31(288) | 21 | -4830 |
| 15:30-16:00 | 316 | +22.4 | NP:MF3/MF30/MF31(316) | 10 | -4755 |
| 16:00-16:30 | 0 | +0.0 | NONE |  |  |
| 16:30-17:00 | 0 | +0.0 | NONE |  |  |


(entries and net per half-hour bucket; 'books entering' = session set : book tags (entries); the NY AM books enter 09:30-12:00, NP books 12:00-16:00 (NP-BOND 15:00 skip), London books 02:00-08:30, Asia books 18:00-02:00.)
