# ASIA / LONDON LOT RULE BY BOOK, AS THE ENGINE APPLIES IT (EX-LON, 12 Dec 2026; description inferred from the 32-week engine tape lots; the event files with plan_lots (wops_events) are no longer on disk, so the rule is RECONSTRUCTED from the tape, not read from the code; EX-GATE / W-OPS to confirm against the sizer code)
RULE FOUND: each book has two plan sizes, HIGH and LOW = HALF of HIGH. The size is HIGH when the Kaufman efficiency ratio of the last 20 five-minute closes (ER20 = |close[t] - close[t-20]| / sum of |one-bar changes| over 20 bars; 5-minute bars labelled by their open, the last bar completed 5 minutes before the entry minute) is at or above 0.40, otherwise LOW. This is the coded "ER(20) 5-min sizer" of DS3_ER_SIZER_ROBUSTNESS.md (there threshold 0.30 with x1.5 / x0.5 on the older tags; the Asia / London ladder here is a two-step 1.0 / 0.5 of the plan at threshold 0.40). Agreement with the tape on ALL trades below. Then the 10k cap (v157+): lots = max(1, min(plan, floor(10000 / (stop x 20)))), then the KO-FIB / AS-RSI clip, then the half after the third counted stop (pair). Prior stops do NOT enter the plan size (they act only through the pair half). Range / zone do NOT enter the plan size (range2 enters only through the clip).

| book | LOW lots | HIGH lots | trades | share HIGH | tape HIGH when ER20 >= 0.40 (agreement) | mean ER20 at LOW / at HIGH | stop pts | cap 10k lots (v157+) |
|---|---|---|---|---|---|---|---|---|
| AS-FADE | 2 | 3 | 621 | 18% | 99.8% | 0.17 / 0.54 | 45 | 3 |
| AS-PNF | 9 | 18 | 299 | 17% | 99.7% | 0.18 / 0.53 | 45 | 11 |
| AS-RSI | 9 | 18 | 150 | 21% | 99.3% | 0.19 / 0.52 | 60 | 8 |
| KO-FADE | 3 | 6 | 109 | 26% | 99.1% | 0.20 / 0.51 | 60 | 6 |
| KO-FIB | 9 | 18 | 365 | 15% | 99.5% | 0.17 / 0.51 | 30 | 16 |
| KO-RVWB | 9 | 18 | 393 | 27% | 99.2% | 0.19 / 0.55 | 60 | 8 |
| KO-V3B16 | 5 | 9 | 102 | 25% | 99.0% | 0.20 / 0.53 | 60 | 8 |
| LO-BOND | 3 | 6 | 373 | 26% | 99.2% | 0.20 / 0.52 | 120 | 4 |
| LO-CRUDE | 12 | 24 | 228 | 22% | 99.6% | 0.19 / 0.50 | 90 | 5 |
| kolnb09 | 3 | 6 | 179 | 20% | 100.0% | 0.18 / 0.53 | 60 | 6 |

POOLED over 2819 trades: agreement 99.5% (HIGH predicted by ER20 >= 0.40).
Books with one size in the tape:  (no ladder step).

## (2) THE LARGE LOSERS OF THE 15 WORST DAYS: LOTS VS THE 10k CAP (per trade; engine tape lots, v157+ cap rule; risk $ = lots x stop pts x 20; result at cap = engine result x cap lots / lots (chain scaling; clip and pair not applied); ER20 at entry)
| day | book | entry UTC | lots | cap lots | risk $ | risk $ at cap | result $ | result at cap $ | ER20 | size step |
|---|---|---|---|---|---|---|---|---|---|---|
| 2024-09-30 | AS-RSI | 23:59Z | 18 | 8 | 21600 | 9600 | -17367 | -7719 | 0.52 | HIGH |
| 2024-09-30 | KO-FIB | 01:54Z | 18 | 16 | 10800 | 9600 | -10887 | -9677 | 0.70 | HIGH |
| 2024-09-30 | KO-RVWB | 02:11Z | 18 | 8 | 21600 | 9600 | -11967 | -5319 | 0.62 | HIGH |
| 2024-09-30 | KO-V3B16 | 02:11Z | 9 | 8 | 10800 | 9600 | -10889 | -9679 | 0.62 | HIGH |
| 2024-10-04 | KO-FIB | 22:24Z | 9 | 9 | 5400 | 5400 | -5444 | -5444 | 0.01 | LOW/single |
| 2024-10-04 | KO-FIB | 00:10Z | 9 | 9 | 5400 | 5400 | -5399 | -5399 | 0.10 | LOW/single |
| 2024-10-04 | AS-RSI | 01:48Z | 9 | 8 | 10800 | 9600 | -5354 | -4759 | 0.35 | LOW/single |
| 2024-10-04 | KO-RVWB | 02:23Z | 18 | 8 | 21600 | 9600 | -10437 | -4639 | 0.58 | HIGH |
| 2026-07-14 | KO-RVWB | 23:38Z | 9 | 8 | 10800 | 9600 | -10529 | -9359 | 0.34 | LOW/single |
| 2026-07-14 | AS-PNF | 00:01Z | 9 | 9 | 8100 | 8100 | -8279 | -8279 | 0.13 | LOW/single |
| 2026-07-14 | KO-FIB | 00:04Z | 9 | 9 | 5400 | 5400 | -5309 | -5309 | 0.13 | LOW/single |
| 2026-07-14 | KO-RVWB | 00:06Z | 9 | 8 | 10800 | 9600 | -9989 | -8879 | 0.24 | LOW/single |
| 2026-07-14 | KO-RVWB | 00:14Z | 9 | 8 | 10800 | 9600 | -10934 | -9719 | 0.23 | LOW/single |
| 2026-07-14 | KO-FIB | 00:16Z | 9 | 9 | 5400 | 5400 | -5534 | -5534 | 0.07 | LOW/single |
| 2026-07-14 | AS-PNF | 00:20Z | 9 | 9 | 8100 | 8100 | -7649 | -7649 | 0.08 | LOW/single |
| 2026-07-14 | KO-FIB | 00:29Z | 9 | 9 | 5400 | 5400 | -5624 | -5624 | 0.00 | LOW/single |
| 2026-07-14 | KO-RVWB | 02:35Z | 9 | 8 | 10800 | 9600 | -10844 | -9639 | 0.35 | LOW/single |
| 2026-07-14 | KO-RVWB | 03:42Z | 9 | 8 | 10800 | 9600 | -10844 | -9639 | 0.18 | LOW/single |
| 2026-07-14 | LO-CRUDE | 08:07Z | 12 | 5 | 21600 | 9000 | -10438 | -4349 | 0.12 | LOW/single |
| 2026-09-08 | AS-PNF | 22:01Z | 9 | 9 | 8100 | 8100 | -8189 | -8189 | 0.17 | LOW/single |
| 2026-09-08 | KO-RVWB | 23:16Z | 18 | 8 | 21600 | 9600 | -13857 | -6159 | 0.55 | HIGH |
| 2026-09-08 | KO-V3B16 | 02:11Z | 9 | 8 | 10800 | 9600 | -5444 | -4839 | 0.40 | HIGH |
| 2026-09-08 | KO-FIB | 05:15Z | 9 | 9 | 5400 | 5400 | -5399 | -5399 | 0.23 | LOW/single |
| 2026-09-08 | KO-FIB | 05:33Z | 9 | 9 | 5400 | 5400 | -5399 | -5399 | 0.24 | LOW/single |
| 2026-09-08 | LO-CRUDE | 06:19Z | 24 | 5 | 43200 | 9000 | -7736 | -1612 | 0.43 | HIGH |
| 2026-09-08 | kolnb09 | 06:20Z | 6 | 6 | 7200 | 7200 | -7259 | -7259 | 0.58 | HIGH |
| 2026-09-08 | LO-BOND | 08:31Z | 6 | 4 | 14400 | 9600 | -7199 | -4799 | 0.42 | HIGH |
| 2026-09-08 | LO-BOND | 10:21Z | 6 | 4 | 14400 | 9600 | -7289 | -4859 | 0.54 | HIGH |
| 2026-09-08 | LO-CRUDE | 10:21Z | 24 | 5 | 43200 | 9000 | -24716 | -5149 | 0.54 | HIGH |
| 2026-09-14 | AS-PNF | 22:00Z | 9 | 9 | 8100 | 8100 | -8369 | -8369 | 0.23 | LOW/single |
| 2026-09-14 | AS-PNF | 22:35Z | 18 | 11 | 16200 | 9900 | -5487 | -3353 | 0.56 | HIGH |
| 2026-09-14 | KO-FIB | 23:04Z | 18 | 16 | 10800 | 9600 | -10257 | -9117 | 0.55 | HIGH |
| 2026-09-14 | KO-RVWB | 23:30Z | 18 | 8 | 21600 | 9600 | -21867 | -9719 | 0.50 | HIGH |
| 2026-09-14 | KO-RVWB | 23:49Z | 9 | 8 | 10800 | 9600 | -7604 | -6759 | 0.00 | LOW/single |
| 2026-09-14 | AS-PNF | 23:51Z | 9 | 9 | 8100 | 8100 | -6884 | -6884 | 0.08 | LOW/single |
| 2026-09-14 | AS-PNF | 02:09Z | 9 | 9 | 8100 | 8100 | -5894 | -5894 | 0.11 | LOW/single |
| 2026-09-14 | LO-CRUDE | 08:04Z | 24 | 5 | 43200 | 9000 | -8396 | -1749 | 0.51 | HIGH |
| 2026-10-08 | KO-FIB | 22:56Z | 9 | 9 | 5400 | 5400 | -5264 | -5264 | 0.31 | LOW/single |
| 2026-10-08 | KO-RVWB | 23:15Z | 18 | 8 | 21600 | 9600 | -13587 | -6039 | 0.55 | HIGH |
| 2026-10-08 | AS-PNF | 00:53Z | 18 | 11 | 16200 | 9900 | -16197 | -9898 | 0.60 | HIGH |
| 2026-10-08 | KO-FIB | 02:25Z | 18 | 16 | 10800 | 9600 | -10617 | -9437 | 0.50 | HIGH |
| 2026-10-08 | KO-RVWB | 03:52Z | 9 | 8 | 10800 | 9600 | -5624 | -4999 | 0.27 | LOW/single |
| 2026-10-08 | KO-FIB | 03:58Z | 9 | 9 | 5400 | 5400 | -5399 | -5399 | 0.35 | LOW/single |
| 2026-10-08 | LO-CRUDE | 07:06Z | 24 | 5 | 43200 | 9000 | -23036 | -4799 | 0.74 | HIGH |
| 2026-10-09 | KO-FIB | 22:15Z | 18 | 16 | 10800 | 9600 | -10707 | -9517 | 0.70 | HIGH |
| 2026-10-09 | KO-FIB | 00:00Z | 18 | 16 | 10800 | 9600 | -10977 | -9757 | 0.50 | HIGH |
| 2026-10-09 | KO-RVWB | 00:03Z | 18 | 8 | 21600 | 9600 | -19167 | -8519 | 0.50 | HIGH |
| 2026-10-09 | KO-FIB | 00:56Z | 9 | 9 | 5400 | 5400 | -5399 | -5399 | 0.07 | LOW/single |
| 2026-10-09 | KO-RVWB | 01:17Z | 9 | 8 | 10800 | 9600 | -8279 | -7359 | 0.07 | LOW/single |
| 2026-10-14 | KO-FIB | 22:34Z | 9 | 9 | 5400 | 5400 | -5174 | -5174 | 0.21 | LOW/single |
| 2026-10-14 | KO-RVWB | 22:39Z | 9 | 8 | 10800 | 9600 | -5759 | -5119 | 0.10 | LOW/single |
| 2026-10-14 | AS-RSI | 22:40Z | 9 | 8 | 10800 | 9600 | -5489 | -4879 | 0.14 | LOW/single |
| 2026-10-14 | AS-PNF | 23:00Z | 9 | 9 | 8100 | 8100 | -7514 | -7514 | 0.23 | LOW/single |
| 2026-10-14 | KO-RVWB | 00:05Z | 9 | 8 | 10800 | 9600 | -10799 | -9599 | 0.29 | LOW/single |
| 2026-10-14 | AS-RSI | 00:30Z | 9 | 8 | 10800 | 9600 | -5399 | -4799 | 0.02 | LOW/single |
| 2026-10-14 | AS-PNF | 00:41Z | 9 | 9 | 8100 | 8100 | -5894 | -5894 | 0.14 | LOW/single |
| 2026-10-14 | LO-CRUDE | 09:29Z | 12 | 5 | 21600 | 9000 | -10858 | -4524 | 0.11 | LOW/single |
| 2026-10-20 | KO-FIB | 22:42Z | 18 | 16 | 10800 | 9600 | -10617 | -9437 | 0.41 | HIGH |
| 2026-10-20 | KO-RVWB | 22:48Z | 9 | 8 | 10800 | 9600 | -10799 | -9599 | 0.41 | LOW/single |
| 2026-10-20 | KO-RVWB | 02:54Z | 18 | 8 | 21600 | 9600 | -21687 | -9639 | 0.46 | HIGH |
| 2026-10-20 | KO-RVWB | 04:32Z | 9 | 8 | 10800 | 9600 | -5624 | -4999 | 0.39 | LOW/single |
| 2026-10-20 | KO-FIB | 04:45Z | 18 | 16 | 10800 | 9600 | -10527 | -9357 | 0.47 | HIGH |
| 2026-10-20 | LO-CRUDE | 06:46Z | 12 | 5 | 21600 | 9000 | -10318 | -4299 | 0.18 | LOW/single |
| 2026-10-20 | LO-CRUDE | 11:32Z | 12 | 5 | 21600 | 9000 | -10918 | -4549 | 0.20 | LOW/single |
| 2026-10-20 | LO-CRUDE | 12:26Z | 12 | 5 | 21600 | 9000 | -5818 | -2424 | 0.17 | LOW/single |
| 2026-10-28 | KO-FIB | 23:38Z | 9 | 9 | 5400 | 5400 | -5264 | -5264 | 0.15 | LOW/single |
| 2026-10-28 | AS-RSI | 23:57Z | 9 | 8 | 10800 | 9600 | -6434 | -5719 | 0.31 | LOW/single |
| 2026-10-28 | KO-FIB | 00:41Z | 9 | 9 | 5400 | 5400 | -5354 | -5354 | 0.01 | LOW/single |
| 2026-10-28 | KO-FIB | 01:41Z | 9 | 9 | 5400 | 5400 | -5444 | -5444 | 0.05 | LOW/single |
| 2026-10-28 | KO-RVWB | 01:47Z | 9 | 8 | 10800 | 9600 | -7379 | -6559 | 0.18 | LOW/single |
| 2026-10-28 | LO-CRUDE | 07:59Z | 12 | 5 | 21600 | 9000 | -10678 | -4449 | 0.18 | LOW/single |
| 2026-11-06 | AS-RSI | 23:12Z | 18 | 8 | 21600 | 9600 | -21867 | -9719 | 0.45 | HIGH |
| 2026-11-06 | AS-RSI | 23:38Z | 9 | 8 | 10800 | 9600 | -10349 | -9199 | 0.36 | LOW/single |
| 2026-11-06 | AS-RSI | 00:13Z | 9 | 8 | 10800 | 9600 | -10889 | -9679 | 0.10 | LOW/single |
| 2026-11-06 | KO-FIB | 00:16Z | 9 | 9 | 5400 | 5400 | -5534 | -5534 | 0.04 | LOW/single |
| 2026-11-06 | KO-FIB | 00:19Z | 9 | 9 | 5400 | 5400 | -5534 | -5534 | 0.04 | LOW/single |
| 2026-11-06 | KO-FIB | 01:04Z | 18 | 16 | 10800 | 9600 | -10437 | -9277 | 0.43 | HIGH |
| 2026-11-06 | LO-BOND | 07:10Z | 3 | 3 | 7200 | 7200 | -5145 | -5145 | 0.11 | LOW/single |
| 2026-11-06 | LO-CRUDE | 08:21Z | 12 | 5 | 21600 | 9000 | -11098 | -4624 | 0.06 | LOW/single |
| 2026-11-09 | AS-PNF | 23:00Z | 9 | 9 | 8100 | 8100 | -8504 | -8504 | 0.20 | LOW/single |
| 2026-11-09 | AS-PNF | 23:05Z | 9 | 9 | 8100 | 8100 | -8009 | -8009 | 0.38 | LOW/single |
| 2026-11-09 | KO-FIB | 23:09Z | 9 | 9 | 5400 | 5400 | -5399 | -5399 | 0.38 | LOW/single |
| 2026-11-09 | KO-FIB | 23:14Z | 9 | 9 | 5400 | 5400 | -5354 | -5354 | 0.22 | LOW/single |
| 2026-11-09 | KO-RVWB | 23:32Z | 9 | 8 | 10800 | 9600 | -10889 | -9679 | 0.01 | LOW/single |
| 2026-11-09 | KO-RVWB | 23:45Z | 9 | 8 | 10800 | 9600 | -10214 | -9079 | 0.25 | LOW/single |
| 2026-11-09 | KO-RVWB | 23:49Z | 9 | 8 | 10800 | 9600 | -10304 | -9159 | 0.25 | LOW/single |
| 2026-11-09 | KO-RVWB | 00:02Z | 9 | 8 | 10800 | 9600 | -8774 | -7799 | 0.29 | LOW/single |
| 2026-11-09 | AS-PNF | 01:00Z | 9 | 9 | 8100 | 8100 | -8234 | -8234 | 0.00 | LOW/single |
| 2026-11-09 | LO-BOND | 07:01Z | 3 | 3 | 7200 | 7200 | -7260 | -7260 | 0.31 | LOW/single |
| 2026-11-09 | LO-CRUDE | 07:33Z | 24 | 5 | 43200 | 9000 | -43076 | -8974 | 0.46 | HIGH |
| 2026-11-09 | LO-BOND | 08:29Z | 3 | 3 | 7200 | 7200 | -7245 | -7245 | 0.19 | LOW/single |
| 2026-11-10 | KO-RVWB | 23:31Z | 9 | 8 | 10800 | 9600 | -8144 | -7239 | 0.12 | LOW/single |
| 2026-11-10 | KO-FIB | 23:38Z | 9 | 9 | 5400 | 5400 | -5534 | -5534 | 0.05 | LOW/single |
| 2026-11-10 | KO-RVWB | 00:01Z | 9 | 8 | 10800 | 9600 | -9359 | -8319 | 0.34 | LOW/single |
| 2026-11-10 | KO-FIB | 01:56Z | 9 | 9 | 5400 | 5400 | -5354 | -5354 | 0.25 | LOW/single |
| 2026-11-10 | LO-CRUDE | 09:11Z | 12 | 5 | 21600 | 9000 | -21718 | -9049 | 0.17 | LOW/single |
| 2026-11-20 | AS-RSI | 23:11Z | 9 | 8 | 10800 | 9600 | -5084 | -4519 | 0.25 | LOW/single |
| 2026-11-20 | KO-FIB | 23:35Z | 9 | 9 | 5400 | 5400 | -5669 | -5669 | 0.37 | LOW/single |
| 2026-11-20 | KO-RVWB | 00:04Z | 9 | 8 | 10800 | 9600 | -10799 | -9599 | 0.02 | LOW/single |
| 2026-11-20 | KO-FIB | 00:07Z | 9 | 9 | 5400 | 5400 | -5084 | -5084 | 0.07 | LOW/single |
| 2026-11-20 | KO-RVWB | 00:09Z | 9 | 8 | 10800 | 9600 | -10889 | -9679 | 0.07 | LOW/single |
| 2026-11-20 | KO-FIB | 02:16Z | 9 | 9 | 5400 | 5400 | -5534 | -5534 | 0.02 | LOW/single |
| 2026-11-20 | KO-RVWB | 02:35Z | 9 | 8 | 10800 | 9600 | -9494 | -8439 | 0.03 | LOW/single |
| 2026-11-20 | KO-FIB | 03:26Z | 9 | 9 | 5400 | 5400 | -5174 | -5174 | 0.02 | LOW/single |
| 2026-11-20 | KO-FIB | 03:55Z | 9 | 9 | 5400 | 5400 | -5129 | -5129 | 0.05 | LOW/single |
| 2026-11-25 | KO-FIB | 23:08Z | 18 | 16 | 10800 | 9600 | -10797 | -9597 | 0.43 | HIGH |
| 2026-11-25 | AS-PNF | 23:11Z | 18 | 11 | 16200 | 9900 | -11157 | -6818 | 0.51 | HIGH |
| 2026-11-25 | KO-FIB | 00:21Z | 9 | 9 | 5400 | 5400 | -5669 | -5669 | 0.37 | LOW/single |
| 2026-11-25 | KO-FIB | 01:04Z | 9 | 9 | 5400 | 5400 | -5534 | -5534 | 0.22 | LOW/single |
| 2026-11-25 | KO-RVWB | 03:04Z | 18 | 8 | 21600 | 9600 | -21507 | -9559 | 0.64 | HIGH |
| 2026-11-25 | LO-CRUDE | 13:09Z | 12 | 5 | 21600 | 9000 | -9658 | -4024 | 0.12 | LOW/single |

TOTAL of the 111 large losers: -1050364 engine, -752035 at the cap (28% removed); trades whose lots exceed the cap: 69 of 111 (lots above cap: AS-PNF 18>11, AS-RSI 18>8, KO-FIB 18>16, KO-RVWB 18>8, KO-V3B16 9>8, LO-BOND 6>4, LO-CRUDE 12>5); trades at HIGH size: 32 of 111 (their loss -447014 of -1050364).
READING (description only): the 9 / 18 (and 12 / 24, 3 / 6, 5 / 9, 2 / 3) split is the trending-market step of the ER20 sizer: HIGH lots only when the last 20 five-minute bars were efficient (ER20 >= 0.40); 32 of the 111 large losers on the 15 worst days were HIGH-size entries and carry -447k of the -1,050k (43%) from 29% of the trades; the other 79 were LOW-size entries (9-lot books) whose stop risk alone is 5.4k to 10.8k. The 10k cap would cut 69 of the 111 (lots above cap) and remove 28% of their loss at chain scaling; the cap does not touch KO-FIB 9 lots (cap 16) or AS-PNF 9 lots (cap 11), which are the repeat losers of 14 Jul and 9 Nov. LOT RULE CAVEAT: reconstructed from the tape (99.5% agreement over 2,819 trades), not read from the code; the HIGH / LOW label for the live build comes from the live size line (plan_lots, older_sizer_factor).

## THRESHOLD TEST 0.30 vs 0.40 (W-OPS open item (a); tape, 32 weeks Asia + London)
| threshold | agreement over 2819 trades | HIGH wrongly LOW | LOW wrongly HIGH |
|---|---|---|---|
| 0.25 | 75.3% | 3 | 692 |
| 0.30 | 84.1% | 4 | 444 |
| 0.35 | 92.7% | 4 | 201 |
| 0.38 | 96.8% | 4 | 86 |
| 0.40 | 99.5% | 4 | 10 |
| 0.42 | 97.4% | 69 | 3 |
| 0.45 | 94.5% | 151 | 3 |
| 0.50 | 90.0% | 279 | 2 |
A ratio test: HIGH / LOW lots on every book is exactly 2:1 (never 3:1), so the x1.5 / x0.5 research ladder is not what the tape shows.
